# Configuration File

Options you always want can be kept in a file.

## Location

In a terminal, `~/.rustorrent/config` is read automatically if it exists (`%USERPROFILE%\.rustorrent\config` on
Windows). Scripts and pipes do not read it. Name any file explicitly with `--config FILE`, which works everywhere.

## Format

- One setting per line: `name` for a switch, `name = value` for a setting with a value
- The names are the option names without the leading dashes
- `#` starts a comment
- A value may be wrapped in double quotes
- `torrent = file.torrent` adds a torrent

Options on the command line come after the file and take precedence.

Because `#` starts a comment, a value cannot contain `#`. This matters for proxy passwords.

## Example

```ini
# folder for downloads
output = D:\Torrents

# speed limits (bytes per second; k, m, g)
down-limit = 8m
up-limit = 1m

# seeding
seed-ratio = 2

# privacy
encryption = require
no-dht
```

`config`, `help` and `version` cannot be set in a file.
