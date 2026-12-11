# Lab Procedure — Nmap Network Scanning

**Status:** Template for a future verified lab run. No scan results are claimed here.

## 1. Scope and authorization
Record which machine(s) you own or are authorized to scan. Do not scan external systems without permission.

## 2. Environment
- Testing machine / OS:
- Target machine / OS:
- Virtualization platform:
- Network mode (NAT / bridged / host-only):
- Target IP or subnet (redact if needed):
- Date:

## 3. Connectivity checks
```bash
ip addr
ip route
nmap --version
```

## 4. Example scanning workflow
Replace the documentation-only IP addresses below with **your own authorized lab addresses**.

```bash
nmap -sn 192.0.2.0/28
nmap -sT -p 21,22,80,443 192.0.2.10
```

## 5. Record and interpret
For each command, note its purpose, relevant output, and limitations. Explain which services are exposed and whether the exposure is expected.

## 6. Defensive review
Consider disabling unnecessary services, restricting access with firewall rules, patching services, and using network segmentation.

## 7. Evidence checklist
- [ ] Authorized target confirmed
- [ ] Network setup recorded
- [ ] Commands and tool version recorded
- [ ] Results verified
- [ ] Screenshots checked for sensitive information
- [ ] Defensive lessons summarized
