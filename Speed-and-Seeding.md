# Speed and Seeding

## Speed limits

| Option | Default | Description |
|---|---|---|
| `-d`, `--down-limit N` | unlimited | Total download speed |
| `-u`, `--up-limit N` | unlimited | Total upload speed |
| `--peer-down-limit N` | unlimited | Download speed from each single peer |
| `--peer-up-limit N` | unlimited | Upload speed to each single peer |

`N` is bytes per second, with an optional `k`, `m` or `g` suffix (1024-based): `500k`, `2m`, `1.5m`. `0` means unlimited.

A very low upload limit can also slow downloads, because peers favour those who upload to them.

## Seeding

| Option | Default | Description |
|---|---|---|
| `--seed` | off | Command line only: keep seeding after completion until interrupted |
| `--seed-ratio R` | none | Stop after uploading R times the size of the wanted files, for example `2` or `1.5` |
| `--seed-time T` | none | Stop after seeding for this long |
| `--seed-idle T` | none | Stop after nothing has been uploaded for this long |
| `--seed-check-interval T` | `1s` | How often the rules are checked |

`T` is a time such as `30s`, `45m`, `12h`, `2d` or `1h30m`.

- The first rule that is met stops the torrent.
- On the command line any `--seed-*` rule implies `--seed`, and the program exits when every torrent has stopped.
- The interactive client seeds until you quit. A torrent stopped by a rule shows **Finished**; press `p` to start it again.
- The clocks stand still while a torrent is paused.
