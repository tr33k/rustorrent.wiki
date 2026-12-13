# Display and Output

These options choose how the command line shows progress. Giving `--ui` with any mode other than `auto`, `--quiet` or
`--no-input` also means the interactive client is not opened.

| Option | Default | Description |
|---|---|---|
| `--ui MODE` | `auto` | `auto`, `dash`, `plain` or `json` |
| `--dash`, `--plain`, `--json` | | Shorthand for `--ui` |
| `--no-color` | colours on | No colours (the `NO_COLOR` variable works too). Also applies to the interactive client |
| `--width N` | `$COLUMNS`, else 100 | Dashboard width, at least 40 |
| `--peers N` | `8` | Peer rows in the dashboard; `0` hides the table |
| `--map-rows N` | `2` | Rows of the piece map; `0` hides it |
| `--no-input` | off | Do not read commands from standard input |
| `-q`, `--quiet` | off | Print errors only |

## Modes

| Mode | Output |
|---|---|
| `dash` | Live dashboard with speed history, piece map, peer table and diagnosis |
| `plain` | A status line, plus events as they happen |
| `json` | One JSON object per line on standard output |

## JSON records

Every record has `t` (seconds since start) and `event`: `listening`, `added`, `stats` (once a second per torrent),
`peer`, `note`, `finished`, `stopped`, `error`, `command` and `summary`.

```sh
rustorrent --ui json file.torrent | jq 'select(.event == "stats") | .download_rate'
```
