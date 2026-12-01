# Troubleshooting — A01-LAB-01

## Case history and evidence boundary

My recovery work validated a separate switch while preserving the original management path. Historical notes record temporary loss of link/STP visibility after a restart followed by recovery; the exact cause and duration were not established. I do not attribute this to a specific platform defect without evidence. The following diagnostic paths are reproducible examples, not claims that each fault occurred in the accepted LAB.

## 1. SVI is down or management ping fails

1. Inspect virtual cable/NIC mapping and power state using the PNETLab console.
2. Check `show interfaces status`, `show vlan brief`, `show ip interface brief`, and `show spanning-tree vlan 105` (sample VLAN).
3. Verify at least one eligible Layer 2 port is up and forwarding in the intended VLAN; confirm SVI is not administratively shut. Check access/trunk membership and allowed VLANs before altering anything.
4. Check workstation adapter state, IP/mask and routing with `Get-NetAdapter`, `Get-NetIPAddress`, and `Get-NetRoute`. Avoid adding a competing default gateway.
5. Inspect MAC learning and ARP. If link is up but no MAC is learned, check actual attachment and source traffic. Correct only the confirmed isolated test-side fault and repeat ICMP.

## 2. ICMP succeeds but SSH fails

1. Run `Test-NetConnection 192.0.2.2 -Port 22`. If false, inspect SSH service state, VTY transport, ACLs and return path.
2. Check `show ip ssh`, RSA key state using the supported platform command, and VTY configuration. Confirm SSHv2, local login or the intended AAA method, and valid local credentials.
3. If TCP succeeds but authentication fails, review the actual client error and server console. Do not disable security or expose passwords to diagnose it.
4. For host-key changes after reconstruction, verify the new fingerprint out-of-band before accepting it. Do not delete known-host entries indiscriminately.
5. Authenticate and verify privilege, not just the port probe.

## 3. Configuration disappears after restart

Compare running and startup configurations and verify storage availability. Inspect console logs for boot errors and interface convergence. On the isolated recovery device only, save after successful verification, restart under an approved maintenance action, and retest. If persistence fails, stop and rebuild from the protected known-good archive on the isolated device; do not change the working switch.

## 4. Backup integrity check fails

Quarantine the suspect archive; do not restore from it. Compare the retrieved file hash with the trusted manifest, confirm binary-safe transfer and correct archive password held separately, then retrieve a known-good version. Validate extraction and each file hash before use. Hash equality proves byte integrity, not configuration validity, so perform a separate recovery test.

## References

- [Cisco: Configure SSH on Routers](https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html)
- [Cisco: SVI and interface characteristics](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750/software/release/12-2_52_se/configuration/guide/3750scg/swint.html)
- [RFC 5737: Documentation IPv4 address blocks](https://www.rfc-editor.org/rfc/rfc5737)
