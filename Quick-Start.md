# Quick Start

1. Download a torrent. Use a `.torrent` file or a magnet link in quotes:

   ```sh
   rustorrent file.torrent
   rustorrent "magnet:?xt=urn:btih:..."
   ```

2. Watch the dashboard: progress, speeds, peers, and an explanation when something is slow or stuck.
3. When the download completes, rustorrent keeps seeding. Press Ctrl-C to stop.

Files are saved to the current folder. To save somewhere else:

```sh
rustorrent -o /path/to/folder file.torrent
```

To exit as soon as the download completes:

```sh
rustorrent --no-seed file.torrent
```

To continue a stopped download, run the same command again.

Next: [Command Line](Command-Line) and [Configuration File](Configuration-File).
