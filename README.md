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

## Documented scan results
- [UDP port scan — 2026-11-04](docs/udp-scan-2026-11-04.md): UDP ports 1–1000, observed states, and interpretation.
- [Vulnerability scan review](docs/vulnerability-scan-review.md): selected Nmap NSE findings, validation limits, and defensive priorities.

## Documentation
- [Lab procedure](docs/lab-procedure.md)
- [Findings template](docs/findings.md)

## Planned next steps
- Add sanitized screenshots and further verification of the uploaded scan logs
- Document the exact network setup and scan options
- Compare behavior with different firewall rules
- Add traffic analysis observations when available

## Responsible use
All experiments must be limited to systems I own or have explicit permission to test. Never publish credentials, private keys, password hashes, or identifying information from a lab.


---

## 日本語 — プロジェクト概要

このリポジトリは、Nmapを使ったネットワーク調査と脆弱性調査の学習記録です。仮想環境でのUDPポートスキャンやサービスの確認を通して、ネットワークセキュリティの基礎を学びました。

### 学習した内容
- UDPポートの状態（`open`、`closed`、`open|filtered`）の違い
- Nmapを使ったサービスの確認
- 自動スキャンによる脆弱性の検出結果の読み方
- ファイアウォール、ソフトウェア更新などの基本的な対策

### 実際のスキャン結果から分かったこと
2026年11月4日のUDPスキャンでは、137/udpと161/udpが`open`、138/udpと500/udpが`open|filtered`と表示されました。また、別の脆弱性スキャンでは、SMBのMS17-010について`VULNERABLE`という結果が記録されました。ただし、自動ツールの結果だけで、すべての脆弱性が実際に悪用可能だと断定することはできません。

### 今後の課題
スキャン結果の追加確認、ネットワーク構成の記録、セキュリティ対策の比較を進めたいと考えています。

### 注意事項
この記録は学習目的のものです。スキャンは、自分が所有する機器、または明確な許可を得た機器に限定する必要があります。公開資料では、対象のIPアドレスなどの識別情報を省略しています。
