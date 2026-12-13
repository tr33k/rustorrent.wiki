# Troubleshooting

| Problem | What to try |
|---|---|
| A magnet link stays on **Finding** | No peer has sent the details yet. Check the link has seeders, allow UDP (for the DHT), or use the `.torrent` file. It gives up after `--metadata-timeout` (2 minutes) |
| No peers | Check the details area for a tracker error. Check that a VPN or firewall is not blocking UDP |
| Slow download | Few seeders is the usual cause. Allow incoming connections (`--upnp` or a port forward), and do not set a very low upload limit |
| Speed goes up and down | Peers join, leave and throttle; some variation is normal |
| The port is in use | Use `-p 0` |
| Files are checked again at every start | Stop with Ctrl-C or `quit` instead of closing the window |
| Colours look wrong | Use `--no-color` |

To see why a download is slow, run it with the dashboard, which explains what it observes:

```sh
rustorrent --ui dash file.torrent
```

Report problems at [Issues](https://github.com/tr33k/rustorrent/issues).
