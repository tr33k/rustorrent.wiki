# Troubleshooting

| Problem | What to try |
|---|---|
| A magnet link stays on **Finding** | No peer has sent the details yet. Check the link has seeders, allow UDP (for the DHT), or use the `.torrent` file. It gives up after `--metadata-timeout` (2 minutes) |
| No peers | Check the details area for a tracker error. Check that a VPN or firewall is not blocking UDP |
| Slow download | Few seeders is the usual cause. Allow incoming connections (`--upnp` or a port forward), and do not set a very low upload limit |
| Speed goes up and down | Peers join, leave and throttle; some variation is normal |
| Keys do nothing | Use Windows Terminal, PowerShell or a Unix terminal. Git Bash's own window does not pass single keys |
| "another rustorrent is already running" | Close the other one, or set `RUSTORRENT_HOME` to a different folder |
| The port is in use | Use `-p 0`. The interactive client does this by itself |
| Files are checked again at every start | Quit with `q` or Ctrl-C instead of closing the window |
| Colours look wrong | Use `--no-color` |

To see why a download is slow, run it with the dashboard, which explains what it observes:

```sh
rustorrent --ui dash file.torrent
```

Report problems at [Issues](https://github.com/tr33k/rustorrent/issues).
