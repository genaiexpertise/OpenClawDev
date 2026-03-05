# OpenClaw Deployment Guide (Tailscale SSH)

This guide provides instructions on how to deploy OpenClaw to a production server (`toraaglobalmaster`) using its official Ansible installer via Tailscale SSH.

## Prerequisites

- Target Host: `toraaglobalmaster`
- SSH User: `root`
- Connection Method: Tailscale SSH (Ansible connects via the Tailscale mesh).
- Requirements: Local machine authenticated to the Tailnet. `ansible` and `git` installed on your local machine.

## Configuration Files

The following configuration files have been customized for this deployment:

1. **`hosts.ini`**: The Ansible inventory targeting the Tailscale node as root.
2. **`ansible.cfg`**: Configured to bypass strict host key checking (`StrictHostKeyChecking=no`), relying natively on Tailscale for node identity and authentication.
3. **`vars.yml`**: Defines the deployment mode as `release`.

## Deployment Steps

Run the following commands sequentially from the deployment directory:

### 1. Clone the OpenClaw Ansible Repository
```bash
git clone https://github.com/openclaw/openclaw-ansible.git
cd openclaw-ansible
```

### 2. Install Dependencies
Install the required Ansible collections:
```bash
ansible-galaxy collection install -r requirements.yml
```

### 3. Execute the Playbook
Run the playbook, referencing the inventory and variables files from the parent directory.
*Note: Since we are deploying directly as `root`, the `--ask-become-pass` flag is omitted to prevent unnecessary prompts.*

```bash
ansible-playbook -i ../hosts.ini playbook.yml -e @../vars.yml
```

---

## Troubleshooting & Idempotency
- **Idempotency**: The OpenClaw Ansible playbook is idempotent. If your SSH connection drops or you experience a partial installation, you can safely rerun the `ansible-playbook` command above to enforce the desired deployment state.
- **Tailscale Authentication**: Standard SSH keys are not required. Authentication and key exchange are handled internally by Tailscale. If you encounter connection issues, ensure your local Tailscale agent is running, and your ACLs allow direct SSH access to `root@toraaglobalmaster`.
