# Advanced Tuning

The defaults suit most users. Times are written `500ms`, `30s`, `45m`, `12h` or `2d`.

## Connections

| Option | Default | Description |
|---|---|---|
| `--connect-timeout T` | `10s` | Time allowed to connect to a peer |
| `--handshake-timeout T` | `10s` | Time allowed for the handshake |
| `--request-timeout T` | `30s` | A peer that does not deliver a request in this time is dropped |
| `--keepalive T` | `1m` | How often keep-alive messages are sent |
| `--idle-timeout T` | `2m` | A silent connection is closed after this time |
| `--socket-buffer N` | `1m` | Operating system socket buffers; `0` uses its default |

## Trackers

| Option | Default | Description |
|---|---|---|
| `--tracker-timeout T` | `15s` | Time allowed for an announce |
| `--tracker-min-interval T` | `30s` | Shortest time between announces |
| `--tracker-retry T` | `30s` | First retry after a failure |
| `--tracker-max-retry T` | `15m` | Longest retry delay |
| `--num-want N` | `50` | Peers asked for in an announce |

## DHT

| Option | Default | Description |
|---|---|---|
| `--dht-bind ADDR:PORT` | `0.0.0.0:6881` | UDP address of the DHT node |
| `--dht-bootstrap HOST:PORT` | three public routers | Bootstrap node (repeatable); replaces the built-in list |
| `--dht-timeout T` | `3s` | Time allowed for a query |
| `--dht-interval T` | `15m` | How often each torrent is looked up |
| `--dht-retry T` | `20s` | Retry delay when a lookup finds nothing |

## Magnet links

| Option | Default | Description |
|---|---|---|
| `--metadata-timeout T` | `2m` | Time allowed to fetch a torrent's details |
| `--metadata-fetchers N` | `4` | Peers asked at the same time |

## Transfer

| Option | Default | Description |
|---|---|---|
| `--pipeline N` | `32` | Block requests kept in flight per peer, to start with |
| `--pipeline-max N` | `512` | The most requests in flight; must not be below `--pipeline` |
| `--active-pieces N` | `4` | Pieces downloaded from one peer at once |
| `--snub-timeout T` | `15s` | A peer that stops delivering is set aside after this time |
| `--max-hash-failures N` | `3` | Ban a peer after this many bad pieces |

## Choking (who is uploaded to)

| Option | Default | Description |
|---|---|---|
| `--unchoke-slots N` | `4` | Peers uploaded to at once |
| `--rechoke-interval T` | `10s` | How often the choice is made again |
| `--optimistic-rounds N` | `3` | Rounds between trying a new peer; `0` never does |

## Endgame and peer exchange

| Option | Default | Description |
|---|---|---|
| `--no-endgame` | endgame on | Do not request the last pieces from several peers |
| `--endgame-pieces N` | `2` | Extra pieces a peer may duplicate |
| `--endgame-copies N` | `3` | Most peers fetching one piece |
| `--pex-interval T` | `1m` | Time between peer exchange messages |
