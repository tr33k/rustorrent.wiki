# Files and Downloads

## Where files go

| Option | Default | Description |
|---|---|---|
| `-o`, `--output DIR` | Interactive client: your Downloads folder. Command line: the current folder | Folder to save to. Created if missing |

A torrent writes the file names it declares inside this folder and replaces existing files of the same name.

## Choosing files

First list the files and their numbers:

```sh
rustorrent --list-files file.torrent
```

| Option | Description |
|---|---|
| `--list-files` | Print the numbered files of each `.torrent` and exit |
| `--files LIST` | Download only these files, for example `1,3-5` |
| `--skip LIST` | Download everything except these |
| `--first LIST` | Fetch these before the other files |
| `--sequential` | Fetch pieces from start to end, to play or read a file while it arrives |

`--files`, `--skip` and `--first` need a single torrent or magnet link.

Pieces do not line up with files. When a piece holds part of a wanted file and part of a skipped one, the skipped part is
kept in a hidden `.<info hash>.parts` file, so the skipped file is not created.

Sequential order is slower for the swarm than the default (rarest first). Use it only when you need it.

## Resuming

A clean stop writes `.<info hash>.resume` beside the download. The next start trusts it if every file still has the same
size and modification time, so nothing needs to be checked again. The record is used once. After a crash or a kill,
every file is checked and only verified pieces are kept.

| Option | Description |
|---|---|
| `--no-resume` | Check every file at start-up |
| `--recheck-threads N` | Threads used to check files (default 4) |
