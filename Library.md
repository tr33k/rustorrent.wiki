# Library

```toml
[dependencies]
rustorrent = { git = "https://github.com/tr33k/rustorrent" }
tokio = { version = "1", features = ["full"] }
```

```rust
use rustorrent::engine::{Engine, EngineConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let engine = Engine::start(EngineConfig {
        listen: Some("0.0.0.0:6881".parse()?),
        download_limit: Some(2 << 20),
        ..Default::default()
    })
    .await?;

    let torrent = engine.add_torrent_file("file.torrent", "downloads").await?;
    torrent.wait_complete().await;
    engine.shutdown_graceful(std::time::Duration::from_secs(5)).await;
    Ok(())
}
```

`EngineConfig::default()` differs from the program: it does not listen and does not use the DHT, fast resume or local
discovery until you set `listen`, `dht`, `fast_resume` or `lsd`.

The [library guide](https://github.com/tr33k/rustorrent/blob/main/docs/LIBRARY.md) covers file selection and seeding
policies, and `cargo doc --open` builds the API reference.
