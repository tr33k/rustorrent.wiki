# Privacy and Security

Other peers, trackers and the DHT can see your IP address unless you use a proxy.

## Protocol encryption

```sh
rustorrent --encryption require
```

| Mode | Behaviour |
|---|---|
| `off` | Never encrypt |
| `allow` (default) | Accept both; connect unencrypted first, then encrypted if refused |
| `prefer` | Connect encrypted first |
| `require` | Talk only to encrypted peers |

This hides the protocol from simple filtering. It does not hide your identity, and tracker and DHT traffic are not
covered.

## SOCKS5 proxy

```sh
rustorrent --proxy socks5://host:1080
rustorrent --proxy socks5://user:password@host:1080
```

Peers, HTTP(S) trackers and web seeds are reached through the proxy, which also resolves their names. Whatever cannot go
through it is switched off, never sent directly: incoming connections, uTP, the DHT, UDP trackers, local discovery and
UPnP. A magnet link therefore needs an HTTP(S) tracker.

A password on the command line is visible to other programs on your computer. Put it in the
[configuration file](Configuration-File) instead.

## IP filter

```sh
rustorrent --ip-filter blocklist.txt
```

One entry per line: an address, `address/bits`, `from-to`, or a PeerGuardian or eMule blocklist line. Lines starting
with `#` are comments. The client does not start if a line cannot be read. The filter applies to peers, not to trackers,
DHT nodes or web seeds.

## Tracker certificates

HTTPS trackers are always verified. For a private tracker with its own certificate authority, add it with
`--ca-cert FILE` (PEM or DER, repeatable).

## Safe use

- Use a dedicated download folder: a torrent can replace files with the same names.
- Removing a torrent with `f` deletes its files.
- Check downloaded programs before running them; Windows will not warn you.
- The code has not been independently audited. Report vulnerabilities as described in
  [SECURITY.md](https://github.com/tr33k/rustorrent/blob/main/SECURITY.md).
