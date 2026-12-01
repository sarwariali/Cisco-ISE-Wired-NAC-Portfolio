# Backup, recovery and rollback procedure

## Capture and integrity

1. Use console or authenticated management access. Record software family and platform compatibility privately.
2. Capture native running/startup configuration through the platform-supported method, plus any required VLAN database or additional persistent files. Inventory additional dependencies such as SSH keys; regenerate credentials/keys where appropriate rather than copy them into public examples.
3. Store files outside public Git, encrypt sensitive recovery archives using an approved method, and hold the decryption secret independently. Preserve previous known-good versions. Never export real secrets into this portfolio.
4. Generate a SHA-256 manifest from the original files, validate the encrypted archive after retrieval, extract into a protected workspace, then verify per-file hashes. Example integrity command: `Get-FileHash -Algorithm SHA256 <approved-file-path>`.

## Isolated reconstruction and verification

1. Retain the original device and working workstation adapter. Prepare a compatible independent virtual switch with an isolated link; avoid duplicate management addresses on any shared segment.
2. Recover the intended configuration through the supported platform method; check compatibility and missing persistent data. Use a unique local administrator secret and newly generated host keys as needed.
3. Verify VLAN membership, SVI, links, STP, reachability and SSH login. Save configuration only after validation, then perform an approved isolated restart and repeat tests.
4. Compare the original management path against the baseline. Confirm it remains operational throughout the recovery test.
5. Stop and disconnect the recovery device when complete, retain it for evidence, and disable its temporary workstation test adapter. Do not remove or change the original management connection.

## Rollback and acceptance

If verification fails, stop on the isolated device. Preserve logs, disconnect the test path, and return to the original management path. Restore only from a verified compatible backup on an approved target. Never erase or reload the original working device merely to prove recovery.

The actual A01-LAB-01 was accepted after independent reconstruction, restart, connectivity and SSH validation, and closure isolation. These procedures describe the approach; they are not a reproduction of sensitive commands, paths or archive contents. Automatic private backup synchronization is a separate future task, not claimed complete here.
