# proxmox-templates

Custom Proxmox VE LXC base templates built declaratively from Dockerfiles via GitHub Actions.

## Included (`alpine`)

- **Base**: `alpine:3.24` (`amd64`)
- **Init**: OpenRC configured for LXC (`rc_sys="lxc"`, `inittab` matching Proxmox's official Alpine template)
- **Networking**: `dhcpcd`, `iproute2-minimal`
- **SSH**: `openssh-server` enabled in `default` runlevel, key-only root login (`PermitRootLogin prohibit-password`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`), no pre-generated host keys
- **Ansible-ready**: `python3`, `ca-certificates`, `tzdata`, `doas`, `logrotate`

## SSH Key Injection

This template contains no SSH keys or secrets. Inject your public key when creating the container in Proxmox or Pulumi (`initialization.user_account.keys`):

```python
import pulumi_proxmoxve as proxmoxve

template = proxmoxve.download.File(
    "alpine-lxc-template",
    content_type="vztmpl",
    datastore_id="local",
    node_name="lora",
    url="https://github.com/nexeck/proxmox-templates/releases/download/<tag>/alpine-3.24-base_amd64.tar.zst",
    checksum="<sha256-from-SHA256SUMS>",
    checksum_algorithm="sha256",
)
```
