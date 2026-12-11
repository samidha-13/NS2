# Experiment No. 10 – TELNET

## Aim
To install Telnet and perform operations using Telnet.

## What is Telnet?
Telnet is a protocol used to access a remote computer through a text-based terminal.

- Protocol: TCP
- Default port: 23
- Use: Remote login and command execution.
- Note: Telnet is unencrypted. Use it only in a controlled lab; SSH is preferred for secure access.

## Commands to Perform

Use two terminals on the same Ubuntu computer.

### Terminal 1 – Install and start the Telnet server

```bash
sudo apt update
sudo apt install telnetd telnet openbsd-inetd
sudo systemctl enable --now openbsd-inetd
sudo ss -ltnp | grep ':23'
```

Expected result: A `LISTEN` entry on port `23` means the Telnet server is listening.

If the service command fails, check the available service name:

```bash
systemctl list-units --type=service | grep inetd
```

### Terminal 2 – Connect to the server

```bash
telnet 127.0.0.1
```

Log in using your Ubuntu username and password.

Expected result: `Connected to 127.0.0.1` followed by a login prompt means the connection was established.

### Run these commands after login

| Command | Meaning |
|---|---|
| `whoami` | Shows the logged-in username |
| `hostname` | Shows the computer name |
| `date` | Shows date and time |
| `uptime` | Shows how long the system has been running |
| `uname -a` | Shows system and kernel information |
| `ip addr` | Shows network interface IP addresses |
| `ip route` | Shows the routing table |
| `df -h` | Shows disk space |
| `free -h` | Shows memory usage |
| `who` | Shows logged-in users |
| `ls` | Lists files and folders |

## Telnet Control Functions

While connected, press `Ctrl + ]` to open the `telnet>` prompt. Enter:

| Command | Function |
|---|---|
| `send ip` | Sends Interrupt Process |
| `send ao` | Sends Abort Output |
| `send ayt` | Sends Are You There |
| `send ec` | Sends Erase Character |
| `send el` | Sends Erase Line |

These send Telnet protocol control signals. The visible response depends on the client and server. For a simple demonstration, run `ping 127.0.0.1` in the remote session and press `Ctrl + C` to interrupt it.

To return to the session, type `quit` only when you want to close the Telnet client. (Use `Ctrl + ]` to reach the `telnet>` prompt first.)

## Exit the session

At the remote shell:

```bash
exit
```

Expected result: `Connection closed` means the Telnet session has ended.

## AI Use Case
In a controlled network lab, a technician can use remote terminal access to inspect a device's network status. An AI system could analyse the collected status information to help identify connectivity problems. Telnet provides access; it does not itself perform AI analysis.

## Conclusion
Telnet was installed and a connection was established using TCP port 23. Remote terminal commands were executed, Telnet control functions were explored, and the connection was closed.
