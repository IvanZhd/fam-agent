# fam-agent releases

Signed releases of a small family device agent. Devices fetch `latest.json`, check its
`ssh-keygen -Y` signature (namespace `fam-release`) against a key they were enrolled with,
then check the sha256 of the archive it names. The download host is not trusted; the signature is.

Release signer:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAID6Ih6cd4NocQcStPEfYtNRUhrQ0tc6jThn4NTcrR7aR fam-release
```
