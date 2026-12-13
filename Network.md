# Network

## Incoming connections

| Option | Default | Description |
|---|---|---|
| `-p`, `--port PORT` | `6881` | Port to accept peers on. `0` picks any free port |
| `--no-listen` | off | Accept no incoming connections |
| `--announce-port P` | the listening port | Port told to trackers, when your router forwards a different one |
| `--upnp` | off | Ask the router to forward the ports while running, and remove the mapping on exit |

Accepting connections usually gives more peers. If your firewall asks, allow it.

## Finding peers

| Option | Default | Description |
|---|---|---|
| `--no-dht` | DHT on | Do not use the distributed hash table |
| `--no-pex` | on | Do not exchange peer lists with peers |
| `--lsd` | off | Announce on your local network to find peers there |
| `--peer IP:PORT` | none | Also connect to this peer (repeatable) |
| `--no-web-seeds` | on | Do not download from web servers listed by a torrent |

Private torrents never use the DHT, peer exchange or local discovery.

## Transports

| Option | Default | Description |
|---|---|---|
| `--no-utp` | TCP and uTP | Use TCP only |
| `--utp-only` | TCP and uTP | Use uTP only |
| `--no-ipv6` | IPv6 on | Use IPv4 only |

## Limits

| Option | Default | Description |
|---|---|---|
| `--max-peers N` | `50` | Connections per torrent |
| `--max-connections N` | `200` | Connections in total |

Trackers, DHT timing and timeouts are on [Advanced Tuning](Advanced-Tuning).
