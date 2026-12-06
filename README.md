# tunnel-ssh

A lightweight macOS command-line utility for managing persistent SSH local port forwards and optionally launching a client application. Version: **0.2.1** (development release).

## Features

- Persistent, independently managed OpenSSH tunnels.
- Automatic local port selection starting at 65534 and counting down.
- Loopback-only listeners on `127.0.0.1`.
- Reuse of matching active tunnels, independent of client application.
- Native SSH configuration, host aliases, jump hosts and interactive authentication.
- Saved connection profiles and runtime overrides.
- Browser, TigerVNC and macOS Screen Sharing integration.
- Tunnel listing, stopping and stale metadata cleanup.

## Requirements

macOS with Bash, OpenSSH (`ssh` with multiplexing and `-G` support), `lsof`, `shasum`, `mktemp`, and standard macOS utilities. Named GUI clients must be installed; TigerVNC must be in `/Applications` or `~/Applications` under a name matching `TigerVNC*.app`. The script targets macOS's Bash 3.2 but native compatibility and live integration testing are not yet independently verified.

The remote SSH server must permit local TCP forwarding and be able to reach the target service. Root access is not required to run the utility.

## Installation

```sh
git clone git@github.com:awurthmann/tunnel-ssh.git
cd tunnel-ssh
sudo install -m 755 tunnel-ssh /usr/local/bin/tunnel-ssh
tunnel-ssh --version
tunnel-ssh --help
```

For a user-only installation, use `mkdir -p ~/.local/bin` and `install -m 755 tunnel-ssh ~/.local/bin/tunnel-ssh`, and ensure that directory is on your PATH. Repeat the install command after updating the checkout.

## Quick start

```sh
# TigerVNC, default remote port 5900
tunnel-ssh -host user@192.168.1.1 -app vnc

# SSH config alias and default browser
tunnel-ssh -host myserver -app browser -port 8080

# PostgreSQL without launching an app
tunnel-ssh -host myserver -port 5432

# Reach a service behind a bastion
tunnel-ssh -host bastion -target 192.168.1.50 -port 8080 -app chrome

# HTTPS with a custom path
tunnel-ssh -host myserver -app safari -protocol https -port 8443 -path /admin
```

Typical output (port depends on availability):

```text
Tunnel: 127.0.0.1:65534 -> localhost:5900 via user@192.168.1.1
Stop: tunnel-ssh stop 65534
```

## How it works

```text
Client application -> 127.0.0.1:LOCAL_PORT
                          |
                     SSH connection
                          |
                    Remote SSH server -> TARGET:REMOTE_PORT
```

The script resolves the effective SSH configuration, fingerprints the destination and remote endpoint, and searches its managed tunnels for a matching active control socket. If no match exists, it checks available ports and starts an isolated SSH master, then requests local forwarding. SSH remains running after the script exits. The target is resolved from the remote SSH server, not from the Mac. SSH encrypts traffic between the Mac and the SSH server; a separate connection from that server to a third-party target is not automatically encrypted.

## Command reference

```text
tunnel-ssh -host HOST [-app APP] [-port PORT] [options]
tunnel-ssh PROFILE [options]
tunnel-ssh list | status | stop PORT | stop-all | cleanup
tunnel-ssh profile save NAME -host HOST [options]
tunnel-ssh profile list | show NAME | delete NAME
```

Single and double dash forms of connection options are accepted.

| Option | Description | Default |
|---|---|---|
| `-host HOST` | SSH hostname, IP, config alias or `USER@HOST` | Required |
| `-user USER` | SSH username; must match embedded username if supplied | SSH config |
| `-ssh-port PORT` | SSH server port | SSH config or 22 |
| `-target HOST` | Service destination from remote SSH server | localhost |
| `-port PORT` | Remote service port | Application-specific |
| `-app APP` | Client application | none |
| `-protocol http\|https` | Browser URL protocol | http |
| `-path /PATH` | Browser URL path | / |
| `-start-port PORT` | Starting point for descending port search | 65534 |
| `-local-port PORT` | Require a specific local port | Automatic |
| `-identity FILE` | SSH identity file | SSH config |
| `-timeout SEC` | SSH connection timeout in seconds | 10 |
| `-verbose` | Enable SSH diagnostics | Off |
| `-help`, `-h` | Show help | |
| `-version` | Show version | |

Local port selection is restricted to ports 1024 through 65535. Remote and SSH ports may be 1 through 65535.

### Applications

| App | Client | Default remote port |
|---|---|---|
| none | No application | Explicit port required |
| vnc | TigerVNC | 5900 |
| screen-sharing | macOS Screen Sharing | 5900 |
| browser | Default macOS browser | 80 or 443 |
| chrome | Google Chrome | 80 or 443 |
| safari | Safari | 80 or 443 |
| firefox | Firefox | 80 or 443 |
| edge | Microsoft Edge | 80 or 443 |
| brave | Brave | 80 or 443 |

Browser defaults depend on `-protocol`. Use `-port` to override. TigerVNC receives `127.0.0.1::LOCAL_PORT` (double colon indicates an explicit TCP port).

### SSH configuration

For example, in `~/.ssh/config`:

```sshconfig
Host myserver
    HostName server.example.com
    User myuser
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

Then use `tunnel-ssh -host myserver -app vnc`. Existing authentication and host key settings are honored. The utility supplies its own connection timeout, keepalive, control socket, session and forwarding settings. It does not intentionally weaken host key verification, but it inherits the user's SSH policy. `USER@HOST` and separate matching `-user` arguments are normalized; conflicting usernames are rejected.

### Manage tunnels

| Command | Behavior |
|---|---|
| `tunnel-ssh list` | List active managed tunnels |
| `tunnel-ssh status` | Same active tunnel listing |
| `tunnel-ssh stop 65534` | Stop the managed tunnel on local port 65534 |
| `tunnel-ssh stop-all` | Stop all managed tunnels |
| `tunnel-ssh cleanup` | Remove metadata and sockets for inactive masters |

Stopping a tunnel can interrupt all applications sharing it. Closing an application does not stop a tunnel. A reboot or broken SSH connection does not trigger automatic reconnection. Re-run the original command to reconnect.

### Reuse and fixed ports

```sh
tunnel-ssh -host myserver -port 8080 -app chrome
tunnel-ssh -host myserver -port 8080 -app safari
```

These requests can share a tunnel if the SSH configuration and endpoint fingerprints match. `-local-port` additionally requires a matching local port. Changing SSH options or aliases may prevent reuse even if they ultimately reach the same server. The list displays the app recorded at initial creation, not every client currently using the forward.

### Saved profiles

```sh
tunnel-ssh profile save vnc-home -host user@myserver -app vnc
tunnel-ssh profile save web -host myserver -app browser -port 8080
tunnel-ssh profile list
tunnel-ssh profile show web
tunnel-ssh web
tunnel-ssh web -app chrome
tunnel-ssh profile delete web
```

Saving an existing name replaces it. Runtime options override saved options without editing the profile. An implicit remote port is recalculated when an app is overridden; an explicit saved port stays in effect. Profiles store arguments as separate lines rather than executable shell code. Profiles can be saved without the application installed; application availability is checked when connecting. Deleting a profile does not stop its tunnels. If changing a saved SSH username, ensure it does not conflict with an embedded username in a new host argument.

## Security and state

Runtime files are stored under `~/.tunnel-ssh/`:

```text
profiles/          Saved connection arguments
65534.sock         SSH control socket (example)
65534.info         Tunnel metadata (example)
.lock/             Transient concurrency lock
```

The script uses a restrictive umask and private state directory, binds forwarding to IPv4 loopback, uses SSH control sockets instead of indiscriminately killing processes, and never intentionally stores passwords or private key contents. Profile arguments and metadata may contain infrastructure names, usernames, identity paths and URL paths; do not commit them or include credentials in URLs. Local processes on the Mac can potentially connect to loopback listeners. The script does not enforce remote service authentication, certificate validity or the security of the user's SSH configuration.

## Troubleshooting

| Symptom | Action |
|---|---|
| SSH connection fails | Try `ssh HOST` directly, verify connectivity and credentials, then use `-verbose`. |
| SSH forwarding fails | Check server forwarding policy (`AllowTcpForwarding`, `PermitOpen`) and local port availability. |
| Tunnel exists but service fails | Verify the service is listening and reachable from the SSH server; a successful local bind does not establish service reachability. |
| Local port unavailable | Remove `-local-port`, choose another port or stop the existing managed tunnel. |
| TigerVNC not found | Install the viewer in one of the supported Applications directories. |
| Browser certificate warning | The loopback address may not match the certificate hostname. Use an appropriately configured hostname/certificate; do not bypass TLS verification. |
| Browser application redirects | Absolute URLs, virtual host routing, cookies and origin checks may require application-specific configuration. |
| State locked | Confirm no invocation is running (inspect `~/.tunnel-ssh/.lock/pid`) before removing the stale lock directory. |
| Control socket path too long | The home directory path may exceed the script's control socket length limit. |
| Application launch fails | The tunnel remains active; use the printed port or stop it explicitly. |

## Validation

Run these non-network smoke tests from the checkout:

```sh
bash -n tunnel-ssh
bash tunnel-ssh --version
bash tunnel-ssh --help
```

For isolated profile tests:

```sh
TEST_HOME=$(mktemp -d)
HOME="$TEST_HOME" bash tunnel-ssh profile save demo -host user@example.com -port 8080
HOME="$TEST_HOME" bash tunnel-ssh profile show demo
HOME="$TEST_HOME" bash tunnel-ssh profile list
HOME="$TEST_HOME" bash tunnel-ssh profile delete demo
rm -rf "$TEST_HOME"
```

On macOS, test a real SSH server with an authorized reachable service: create a tunnel, verify the listener with `lsof`, test the application, repeat the same command and confirm reuse, stop the local port and confirm the listener is gone. Test fixed port collisions, interactive authentication, jump hosts and GUI launches before considering the project production-ready.

## Development status

- **0.2.1:** Added `USER@HOST` syntax, conflicting username checks and expanded management help.
- **0.2.0:** Added persistent managed tunnels, reuse, saved profiles and cleanup.
- **0.1:** Initial managed SSH tunneling prototype.

Potential future work: automated macOS tests, configurable expiration, reconnect behavior, additional application discovery, shell completions and machine-readable status.

## License

This project is released into the public domain under
[The Unlicense](LICENSE).

You are free to use, copy, modify, distribute, and sell this software for any purpose, commercial or non-commercial.
