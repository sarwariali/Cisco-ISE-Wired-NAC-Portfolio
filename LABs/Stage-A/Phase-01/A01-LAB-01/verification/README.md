# Verification procedure — sanitized example

The commands below are a reusable test checklist, not captured CLI output. Execute only in an isolated example LAB after confirming platform support. Keep original device access available.

## Switch-side discovery and checks

```text
show version
show interfaces status
show ip interface brief
show vlan brief
show spanning-tree vlan 105
show interfaces Ethernet0/0 switchport
show mac address-table dynamic
show ip ssh
show running-config | section line vty
show startup-config
```

Some historical IOS virtual images use alternate command syntax. Confirm with CLI help. Inspect all VTY ranges, not merely 0–4. Never publish unredacted running/startup output.

## Windows example endpoint

Use a dedicated isolated interface with example address 192.0.2.10/24 and no default gateway for this directly connected test. Do not change existing adapters or routes. Confirm target and source before testing.

```powershell
Get-NetAdapter
Get-NetIPAddress -AddressFamily IPv4
Get-NetRoute -AddressFamily IPv4
ping -n 20 192.0.2.2
Test-NetConnection 192.0.2.2 -Port 22
ssh <LOCAL_ADMIN>@192.0.2.2
```

Verify the expected host-key fingerprint via console before trusting the SSH server. TCP/22 success is not proof of authentication: complete the SSH login and run `show privilege` on the switch. Compare running/startup state and repeat connectivity tests after an approved restart of the isolated device only.

## Acceptance record (actual LAB)

- Management switch inventory and recovery LAB accepted.
- Native configuration backup and integrity checks verified; protected archive retained separately.
- Independent reconstruction, restart, ICMP and authenticated SSH verified.
- Original management path remained operational; recovery switch stopped, disconnected and retained; temporary recovery adapter disabled; unique recovery administrator credential confirmed.

No raw command outputs, exact device identifiers, hashes, passwords, or live addressing are published. The example IPs and VLAN above are not the actual LAB values.
