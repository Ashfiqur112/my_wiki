# Linux Networking Stack

Linux networking knowledge is useful for deploying applications, debugging connectivity, exposing services, configuring firewalls, and understanding how traffic moves through a server.

## Request Path

```text
Client
  -> DNS lookup
  -> TCP or UDP connection
  -> server network interface
  -> kernel networking stack
  -> firewall and routing rules
  -> listening process
  -> application response
```

## Core Concepts

| Concept | Purpose |
|---|---|
| Interface | Network device such as `eth0`, `wlan0`, loopback, bridge, or virtual adapter. |
| IP address | Identifies a host or interface on a network. |
| Port | Identifies a process-level service on a host. |
| Socket | Runtime endpoint used by applications to send and receive data. |
| Route | Rule that decides where packets go next. |
| DNS | Translates names into addresses. |
| Firewall | Allows, blocks, or transforms traffic based on policy. |

## Debugging Commands

```bash
ip addr
ip route
ss -tulpn
dig example.com
curl -v http://localhost:8080
traceroute example.com
```

These commands answer different questions: whether the machine has an address, where traffic will route, which process is listening, whether DNS resolves, whether an HTTP service responds, and where packets travel.

## Common Failure Patterns

- Service is running but bound only to `127.0.0.1`.
- Port is not open in the firewall or cloud security group.
- DNS points to an old address.
- Reverse proxy forwards to the wrong upstream.
- Container port is exposed internally but not published on the host.
- TLS certificate or hostname does not match.

## Server Exposure Checklist

1. Confirm the process is listening on the expected interface and port.
2. Confirm host firewall rules allow the traffic.
3. Confirm cloud or router-level security rules allow the traffic.
4. Confirm DNS points to the correct public address.
5. Confirm the reverse proxy route matches the domain and path.
6. Confirm application logs show the request.

## Portfolio Relevance

Linux networking shows practical deployment skill. It connects application development to real production behavior: ports, sockets, reverse proxies, DNS, TLS, containers, and cloud firewall rules.
