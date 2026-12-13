# Command Line

```text
rustorrent [OPTIONS] <FILE.torrent | magnet:?...>...
```

With piped output, or with `--ui`, `--quiet` or `--no-input`, rustorrent downloads what it is given and exits.
Several torrents may be given; they share the speed limits.

## Examples

```sh
rustorrent --ui plain -o downloads file.torrent        # download, then exit
rustorrent --ui plain "magnet:?xt=urn:btih:HASH"       # quote magnet links
rustorrent --ui plain --seed file.torrent              # keep seeding until interrupted
rustorrent --ui plain --seed-ratio 2 file.torrent      # seed to a ratio of 2, then exit
rustorrent --list-files file.torrent                   # show a torrent's files
rustorrent --ui json file.torrent                      # machine-readable progress
```

## Commands while running

Outside the interactive client, type a command and press Enter, or pipe commands to standard input.
`--no-input` turns this off.

| Command | Action |
|---|---|
| `help` | List the commands |
| `status` | One line about each torrent |
| `pause [N\|all]`, `resume [N\|all]` | Stop or start torrent number N, or all |
| `down RATE\|off`, `up RATE\|off` | Total speed limits |
| `peer-down RATE\|off`, `peer-up RATE\|off` | Limits for each peer |
| `add FILE\|magnet:?...` | Start another torrent |
| `peer IP:PORT` | Connect to a peer |
| `view N` | Show torrent N in the dashboard |
| `peers N\|off`, `map N\|off` | Size of the peer table and piece map |
| `files` | List the files of the torrent on screen |
| `priority LIST skip\|normal\|high` | Set file priorities, for example `priority 1,3-5 skip` |
| `sequential on\|off` | Fetch pieces in order |
| `seed ratio\|time\|idle VALUE\|off`, `seed on`, `seed off` | Change the seeding rules |
| `quit` | Stop |

## Exit status

| Code | Meaning |
|---|---|
| 0 | Everything completed |
| 1 | Something failed |
| 2 | Wrong usage |
| 128 + n | Stopped by signal n (130 for Ctrl-C, 143 for SIGTERM, 129 for SIGHUP) |

Ctrl-C stops cleanly and tells trackers that the client is leaving. A second Ctrl-C quits at once. Closing a Windows
console window, logging off or shutting down ends the process without this step.
