# Quark Database

Quark is a high-performance, distributed key-value storage engine engineered in Rust. It is designed for low-latency data ingestion and high-concurrency read operations, leveraging a custom binary protocol and an optimized LSM-Tree architecture.

## Architecture Overview

The system is built upon a Log-Structured Merge-Tree (LSM-Tree) architecture, ensuring high throughput for write-intensive workloads while maintaining efficient read performance through tiered storage and advanced indexing.

### Core Components

*   **LSM-Tree Storage**: Optimized persistence layer with tiered SSTables.
*   **Memtable**: In-memory write buffer for sub-microsecond ingestion.
*   **Write-Ahead Log (WAL)**: Ensures data durability and crash recovery.
*   **Bloom Filters**: Probabilistic data structures to minimize unnecessary disk I/O.
*   **Quark Protocol**: A custom binary protocol designed for minimal overhead and maximum security.

## Quark Protocol Specification

The Quark Protocol (V-Proto) is a proprietary binary specification for secure communication over TCP/TLS.

### Message Structure
Messages are serialized in little-endian format with the following header:
*   **Magic Number (4 bytes)**: 0x56454C4F ("VELO")
*   **Version (1 byte)**: Protocol version identifier.
*   **Message Type (1 byte)**: Command or response classification.
*   **Payload Length (4 bytes)**: Size of the following data segment.
*   **Payload (Variable)**: Command-specific data.
*   **Checksum (4 bytes)**: Integrity verification segment.

### Authentication
The protocol implements a secure handshake incorporating server fingerprint verification and Argon2id-hashed credential transmission, preventing man-in-the-middle attacks and ensuring credential safety.

## Operational Performance

Quark is optimized for enterprise-scale performance:
*   **Read Latency**: Sub-millisecond response times for cached data.
*   **Write Throughput**: Engineered to exceed 100,000 operations per second.
*   **Security**: TLS 1.3 transport encryption and per-user rate limiting.

## Deployment and Usage

The server can be initialized via the command-line interface:

```bash
# Initialize storage engine
cargo run --bin Quark -- db server --bind 127.0.0.1:2005 --data-dir ./data

# Provision administrative user
cargo run --bin Quark -- admin create-user --username admin --password [secure_password]
```

### SDK Integration

The official Rust SDK provides a thread-safe connection pool for high-concurrency applications:

```rust
use Quark::client::QuarkPool;

let pool = QuarkPool::new(
    "127.0.0.1:2005".to_string(),
    "username".to_string(),
    "password".to_string(),
    20 
);

let mut connection = pool.get_connection().await?;
connection.insert("key", "value").await?;
```

## Governance and License

This project is licensed under the MIT License. For further information or enterprise support, please refer to the official documentation.

## Operational Observability & Reliability

### Monitoring
Quark ships with the Studio operational console (`src/studio.rs`), which exposes `/api/analysis` for configuration and sanity checks plus `/api/stats` for aggregate `QuarkStats`. Studio will launch on the bound address (e.g., `http://127.0.0.1:2005` if you call `cargo run -- studio`) and highlights risks such as missing `Quark.toml` settings, disabled backup addons, and SSTable pressure so you can alert on those conditions from your monitoring stack.

### Metrics
Low-level instrumentation lives in `src/performance.rs`. `PerformanceMetrics` counts reads/writes, cache hits/misses, errors/timeouts, and records latency percentiles; the adaptive cache manager consults that data to tune cache sizing automatically. Enable the collector in `Quark.toml` under `[performance]` (`enable_metrics = true`, `metrics_interval = 60` seconds, `target_cache_hit_rate`) to emit snapshots, and wire those snapshots into whatever exporter you prefer.

### Backup strategy
Quark exposes a backup addon (`crate::addon::BackupAddonConfig`) that can be enabled via `Quark.toml` under `[addons.backup]`. Configure `backup_path`, `interval_minutes`, and whether to snapshot every managed database (or a whitelist via `target_databases`). When the addon is active the manager periodically calls `backup_all_databases()` to copy each database directory into timestamped subdirectories; you can also trigger the same logic from the Studio interface or CLI commands for on-demand restores.

### Upgrade story
To upgrade, drain traffic, stop the running binary, `git pull` the latest changes, and rebuild with the Makefile or Cargo: `make release` / `cargo build --release` (or `cargo install --path .` for systems installs). The Makefile already packages `Quark.toml`, the README, and the stored binary, and there are `docker`/`docker-compose` recipes for containerized rollouts. Once the new binary is in place, restart the server against the existing data directory; WAL replay and SSTable compaction will bring nodes up to date without extra migrations.

### Corruption detection
Every WAL entry records an 8-byte checksum computed by `Quark::calculate_checksum`; recovery (`wal::recover`) replays only entries whose stored checksum matches the recomputed hash, so transient corruptions are dropped before they affect the LSM. SSTables and Bloom filters are similarly guarded by the underlying crate (`src/lib.rs`), and the Studio analysis step warns if any configured path is missing or exhibits an unexpected SSTable count. Combine these safeguards with the backup addon so you have safe fallbacks when corruption is detected.
## Background service & desktop tray controls

Quark can run as a background service on Linux and Windows:

1. `Quark ops service run` launches the database loop the same way `Quark db server` does, but it also writes `Quark.pid` next to the working directory so external tooling can monitor the service.
2. `Quark ops service install` populates `service_templates/Quark.service` and `service_templates/install-Quark.ps1` with ready-to-use systemd and Windows Service installation recipes that point back to the current executable, config, and data directory. `Quark ops service uninstall` removes those templates if you need to reset the configuration.
3. `Quark setup install` installs binaries to platform defaults (`Program Files\\Quark\\bin` on Windows, `/opt/Quark/bin` on Linux) and writes default service installers (`/etc/systemd/system/Quark.service` on Linux).

For desktops you now have small tray helpers that sit in the notification area (hidden icons on Windows) and call `Quark ops service run` on demand:

- **Windows tray helper**: run `scripts/tray/tray-windows.ps1` from PowerShell�the script uses `System.Windows.Forms.NotifyIcon`, shows a context menu with Start/Stop/Open Studio/Exit, and leaves a `Quark` icon inside the hidden icon area so you can keep the daemon running while your main session is minimized.
- **Linux tray helper**: `scripts/tray/tray-linux.py` (requires `pystray` and `pillow`) spawns a `pystray` icon with the same actions and fires up the service via `subprocess`. Install the Python dependencies with `pip install pystray pillow` and run the script when you want a lightweight desktop controller on GNOME/KDE.

Both helpers default to `Quark ops service run --config ./Quark.toml --data-dir ./Quarkdb --verbose`, but you can pass `QuarkExe`, `Config`, and `DataDir` parameters if your layout differs.

## Combined Linux + Windows builds

`build-all.bat` builds both platforms in one go. On a machine with Rust and `cross` installed just run:

```
build-all.bat
```

It first produces the local Windows release (`target/release/Quark`) and then invokes `cross build --target x86_64-unknown-linux-gnu --release`. The resulting binaries land in `dist/Quark-windows.exe` and `dist/Quark-linux-x64`, so you can ship both artifacts from a single invocation. Update the script if you target additional architectures or want to call Docker/musl directly.
