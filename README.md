# matchmaker

Game codes and a relay for peer-to-peer games, in one program.

A host opens a room for its game and gets a code of six signs, like
`DX67A3`, to say on a call or send in a chat. Guests find the room by
its code, in the list of open rooms of their game, or by asking for any
room with a free seat; the matchmaker answers with what they need to
reach the host. Machines whose routers will not let them reach each other
directly talk through the relay. There are no accounts and no database:
a room lives exactly as long as its host stays connected.

It was made for [Voxcade](https://voxca.de)'s network games and is meant
for any peer-to-peer game, in any engine: games reach it over iroh, or
over a WebSocket from a browser, Unity, Godot or anything else. Status:
0.3 ([docs/design.md](docs/design.md) has what comes next).

## How it fits together

```
           443 (TLS)                      plain HTTP
Internet ───────────> reverse proxy ──────────────────> matchmaker
                      (Caddy, ...)   127.0.0.1:7340   ├── relay (iroh)
                                                      ├── iroh door (an endpoint reached
                                                      │   through the relay)
                                     127.0.0.1:7341   └── WebSocket door (/matchmaker/1)
```

- **The relay** is [iroh](https://iroh.computer)'s. Every machine meets the
  others there first, and stays on it where no direct path can be found.
  Only machines that show the token are relayed.
- **The rooms** are reached through two doors that lead to the same
  rooms. The iroh door is an endpoint with a key of its own; games know
  the key's public half and reach it through the relay. The WebSocket
  door is for every other engine: `wss://.../matchmaker/1?token=TOKEN`.
  A game on one door finds a room opened through the other.
- **The ticket** a host leaves in its room is opaque to the matchmaker
  (up to 1,024 bytes): an iroh address, an IP and port, whatever the game
  joins by. Only a guest who joins the room is given it.

## Running it

```
matchmaker                   # config: data/matchmaker.toml beside the program
matchmaker --config FILE
matchmaker --new [--config FILE]
```

The first start (or `--new`) writes the config with a new token and key
and prints what the games need:

```
for the games (the relay's token, the codes' public key):
  token: 6c1f...
  codes: 8886b3d3...
```

and the server line, the one thing a game's players need to use this
matchmaker (below).

The secret key stays in the config file. Keep that file on the server and
out of every repository. A new key or token means new builds of every
game that uses it.

The config:

```toml
relay = "127.0.0.1:7340"       # where the relay listens, behind the reverse proxy
websocket = "127.0.0.1:7341"   # where the WebSocket door listens, behind it too
token = "..."                  # the token games show the relay and the WebSocket door
key = "..."                    # the iroh door's secret key
public = "https://relay.example.com"  # optional: where games reach the relay, for the server line
```

### The server line

Every start prints one line that holds all a game needs:

```
https://relay.example.com#token=TOKEN&codes=PUBLIC-KEY
```

The relay's public address (the reverse proxy's), then after `#` the
relay's token and the codes' public key, the half of `key` the games
know. With `public` unset the address is `https://YOUR-ADDRESS`, to
write in by hand. Whoever runs a matchmaker shares this line with the
people who play over it; a game that takes it (Voxcade: SERVER on the
NETWORK page, and in a GAME JAM) uses this relay and these codes in
place of its own. The token is an access gate, not a secret: share the
line with those who should play over it.

### Behind a reverse proxy

The proxy holds the certificate and passes everything on, upgrades
included. With Caddy:

```
relay.example.com {
    handle /matchmaker/* {
        reverse_proxy 127.0.0.1:7341
    }
    handle {
        reverse_proxy 127.0.0.1:7340
    }
}
```

Games then use `https://relay.example.com` as their relay, and
`wss://relay.example.com/matchmaker/1?token=TOKEN` as the WebSocket
door.

### Under Husky

[Husky](https://github.com/SACRVM/husky) can run it on a server, restart
it and install new releases. `husky.config.json` in this repository tells
Husky where the releases are.

**Windows.** Save this as `run.ps1` in an empty folder, for example
`C:\Apps\matchmaker`, and run it with
`powershell -ExecutionPolicy Bypass -File run.ps1`. The first run
downloads Husky; Husky then installs the newest matchmaker and every
release after it. Running the script again just starts Husky again.

```powershell
$ErrorActionPreference = 'Stop'
$dir = $PSScriptRoot
$exe = Join-Path $dir 'Husky.exe'

if (-not (Test-Path $exe)) {
    $zip = Join-Path $env:TEMP 'husky.zip'
    Invoke-WebRequest 'https://github.com/SACRVM/husky/releases/latest/download/husky-win-x64.zip' -OutFile $zip -UseBasicParsing
    Expand-Archive $zip $dir -Force
    Remove-Item $zip
}

# Detached so this window can close without stopping Husky, which opens
# its own window for its log. Ctrl+C there stops it and the matchmaker.
$proc = Start-Process -FilePath $exe -PassThru `
    -ArgumentList @('--repo','SACRVM/matchmaker','--asset','matchmaker-{version}-windows-x86_64.zip','--dir',$dir)
Write-Host "Husky started (PID $($proc.Id)). You can close this window." -ForegroundColor Green
```

Husky started this way stops when you sign out. To keep it running
across sign-outs and restarts, stop it and make it a service with NSSM,
in the same folder:

```powershell
nssm install Husky-Matchmaker "C:\Apps\matchmaker\Husky.exe" "--repo SACRVM/matchmaker"
nssm set Husky-Matchmaker AppDirectory "C:\Apps\matchmaker"
nssm set Husky-Matchmaker AppStdout    "C:\Apps\matchmaker\logs\husky.out.log"
nssm set Husky-Matchmaker AppStderr    "C:\Apps\matchmaker\logs\husky.err.log"
nssm start Husky-Matchmaker
```

**Linux** works the same way with Husky 0.5.3 or later: its
`husky-linux-x64.tar.gz`, `--asset 'matchmaker-{version}-linux-x86_64.zip'`,
and a local `husky.config.json` beside Husky, since the repository's names
the Windows program: `{ "executable": "app/matchmaker" }`.

Husky lays each release's zip over its folder, so the zips hold the
program in `app/`. The config then lives in `app/data/`, which Husky
never touches. When Husky asks the matchmaker to stop for an update, it
stops at once; open games lose their codes, and guests already in play
on.

## The protocol

`matchmaker-protocol` (in [protocol/](protocol/)) holds the words both
sides share, in Rust. Each ask is one JSON value and so is its answer:
over iroh, on the ALPN `matchmaker/1`, one a stream; over the WebSocket,
one a text message, answered in turn.
[examples/browser/lobby.html](examples/browser/lobby.html) is a page that
speaks it from a browser.


| Who | Asks | Answer |
|---|---|---|
| a host | `{"open": {"app": "voxcade/pulsar", "version": "7f3a", "title": "Anna", "seats": 2, "taken": 1, "attributes": {"mode": "coop"}, "ticket": "..."}}` | `{"code": "DX67A3"}` |
| the host | `{"update": {"taken": 2}}` (any of title, seats, taken, attributes, listed) | `{"ok": {}}` |
| a guest | `{"join": {"code": "dx6-7a3", "app": "voxcade/pulsar", "version": "7f3a"}}` | `{"found": {"code": "DX67A3", "title": "Anna", "ticket": "..."}}` |
| a guest | `{"list": {"app": "voxcade/pulsar", "version": "7f3a", "attributes": {"mode": "coop"}, "page": 0}}` | `{"rooms": {"rooms": [{"code", "title", "seats", "taken", "attributes", "age"}], "more": false}}` |
| a guest | `{"quick": {"app": "voxcade/pulsar", "version": "7f3a"}}` | `{"found": {...}}` |

Any ask may be answered `{"no": "unknown-code"}`; the refusals are
words for the game to say in its own: `unknown-code`, `other-app`,
`other-version`, `no-room-free`, `has-room`, `no-room`, `invalid`,
`not-understood`, `too-fast`, `full`.

- A room belongs to the connection that opened it (one a connection) and
  goes when it closes. `"listed": false` keeps it out of the list and
  quick joins: found by its code only.
- Only rooms of the same app and version meet. The list holds the listed
  rooms with all the attributes asked for, newest first, 20 a page; a
  quick join takes the fullest room with a free seat, the oldest of
  equals.
- Codes are six of 32 signs (no 0, O, 1 or I); a guest may type them in
  small letters, with a space or a dash; app and version in a join are
  optional (given, another game's code is refused as such).
- A WebSocket silent for a minute (no answer to the pings every 20
  seconds) is closed, and its room with it.
- Limits: 10,000 rooms; a connection asks 20 at once, then 2 a second;
  an app 64 bytes, a version 128, a title 64, a ticket 1,024, 64 seats,
  16 attributes of 32-byte keys and 64-byte values.

## Building

```
cargo build --release
```

Releases for Linux and Windows are built by the `Release` workflow when a
version tag (`v0.1.0`) is pushed.

## Licence

MIT, see [LICENSE](LICENSE).
