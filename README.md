# Network Scanning Lab 🔍

Hands-on notes on **network discovery, TCP ports, and basic security analysis with Nmap** in an authorized lab environment.

## About this project
I'm a Computer Science student in Japan learning cybersecurity and networking. This repository documents concepts, commands, observations, and defensive lessons as I practice. It is a **learning portfolio**, not a claim of a completed professional penetration test.

## Learning objectives
- Understand host discovery and TCP port scanning
- Distinguish open, closed, and filtered ports
- Explore how virtual networking (NAT vs. bridged) affects connectivity
- Understand the role of firewalls and network services
- Document reproducible, authorized security experiments

## Lab setup
- **Testing system:** Kali Linux
- **Targets:** My own or explicitly authorized lab systems
- **Tools:** Nmap, Linux terminal
- **Virtualization/network configuration:** To be documented for each experiment

## Example commands (run only against authorized lab targets)

```bash
# Check the Nmap version
nmap --version

# Discover hosts in a lab subnet (replace with your authorized range)
nmap -sn 192.0.2.0/28

# Scan a specific authorized lab host
nmap -sT -p 21,22,80,443 192.0.2.10
```

The IPs above are **documentation-only examples** (TEST-NET addresses), not actual scan results or reachable lab targets.

## Understanding results
| State | Meaning |
| --- | --- |
| Open | A service is accepting connections on the port |
| Closed | The host responds, but no service is listening on that port |
| Filtered | A firewall or network filter may prevent Nmap from determining the port state |

An open port is **not automatically a vulnerability**. Findings require context, service identification, and careful validation.

## Documentation
- [Lab procedure](docs/lab-procedure.md)
- [Findings template](docs/findings.md)

## Planned next steps
- Add verified, sanitized output from my own lab
- Document the exact network setup and scan options
- Compare behavior with different firewall rules
- Add traffic analysis observations when available

## Responsible use
All experiments must be limited to systems I own or have explicit permission to test. Never publish credentials, private keys, password hashes, or identifying information from a lab.
