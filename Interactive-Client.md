# Interactive Client

Running `rustorrent` in a terminal opens a full-window list of your torrents.

## The screen

| Area | Shows |
|---|---|
| Title bar | Version, and total download and upload speed |
| List | Name, size, progress, download speed, upload speed, time left and status |
| Details | The selected torrent: peers, amount downloaded, ratio, folder and any tracker error |
| Message line | What just happened, the add prompt or the remove question |
| Key bar | The keys |

Narrow windows hide the less important columns. Widen the window to see them.

## Keys

| Key | Action |
|---|---|
| `a` or Enter | Add a torrent. Paste a magnet link or the path of a `.torrent`, then press Enter. Esc cancels |
| `↑` `↓`, or `k` `j` | Select a torrent |
| `p` or Space | Pause or resume. On a failed torrent, try again |
| `d` or Delete | Remove. Then `y` keeps the files, `f` deletes them, any other key cancels |
| `q` | Quit |

Ctrl-C also quits.

## Status

| Status | Meaning |
|---|---|
| Finding | Getting a magnet link's details from other peers |
| Checking | Verifying files already on disk |
| Downloading | Receiving pieces |
| Seeding | Complete, and available to other peers |
| Paused | Stopped by you |
| Finished | Stopped by a [seeding rule](Speed-and-Seeding) |
| Error / Failed | See the details area; press `p` to try again |

## What is remembered

Each torrent, its download folder, whether it is paused, and the file selection it was added with are stored in
`~/.rustorrent/session`. A `.torrent` file is copied there, so you may delete the original.

Set the `RUSTORRENT_HOME` environment variable to use a different folder instead of `~/.rustorrent`. One client can run
per folder; a second one says that rustorrent is already running.

## Behaviour

- Downloads continue while the window is open. Closing the client stops them.
- Completed torrents keep seeding, unless a seeding rule says otherwise.
- If port 6881 is busy, another free port is chosen.
- Quit with `q` rather than closing the window, so that the next start does not need to check every file.

## Options

All [settings](Home) apply in the client, except the [display options](Display-and-Output), which belong to the
command-line modes. `--files`, `--skip`, `--first` and `--sequential` apply to the torrents added in that run.

The client opens only when both input and output are a terminal and none of `--ui` (other than `auto`), `--quiet` or
`--no-input` is given.
