# Quick Start

1. Start the client:

   ```sh
   rustorrent
   ```

2. Press `a`, paste a magnet link (or type or drag in the path of a `.torrent` file) and press Enter.
3. Watch the progress. A magnet link shows **Finding** until the torrent's details have arrived from other peers.
4. Press `q` to quit. Start `rustorrent` again and the torrent continues where it stopped.

Files are saved to your Downloads folder. To save somewhere else:

```sh
rustorrent -o /path/to/folder
```

A torrent given on the command line is added when the client opens:

```sh
rustorrent file.torrent
```

Next: [Interactive Client](Interactive-Client) and [Configuration File](Configuration-File).
