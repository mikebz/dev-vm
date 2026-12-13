# Setup Guide: Auto-Expiring GCP Dev Environment

This repository contains helper scripts to provision a Debian-based Google Cloud Compute Engine instance that automatically shuts down after **12 hours** and comes pre-configured with Go, gcloud SDK, `make`, and other core tools.

## Repository Contents

* `1_step.sh`: Command to create the VM instance.
* `startup.sh`: Startup script installed on boot to configure the VM's tools.
* `2_step.sh`: Command to connect to the VM via SSH.

---

## Step 1: Create the Instance

Run the script to provision the VM:
```bash
./1_step.sh
```

`1_step.sh` automatically attempts creation across candidate zones (`us-west1-a`, `us-west1-b`, `us-west1-c`, `us-central1-a`, etc.) in case a specific zone is affected by resource pool exhaustion (`ZONE_RESOURCE_POOL_EXHAUSTED`). You can also override the target zone or specify an account explicitly:
```bash
ZONE="us-west1-b" ./1_step.sh
ACCOUNT="user@example.com" ./1_step.sh
```

This attempts `gcloud compute instances create`:
```bash
gcloud compute instances create dev-vm-12h \
    --project=dev-tools-369504 \
    --zone=<zone> \
    --machine-type=e2-standard-2 \
    --boot-disk-size=50GB \
    --boot-disk-type=pd-balanced \
    --image-family=debian-12 \
    --image-project=debian-cloud \
    --max-run-duration=12h \
    --instance-termination-action=stop \
    --metadata-from-file=startup-script=startup.sh
```

The VM's startup script ([`startup.sh`](startup.sh)) automatically runs on boot to configure package repositories, Go, tools, system-wide environment PATH, and Antigravity. It uses a sentinel file check (`/var/log/startup_script_done`) to ensure heavy setup runs only on the first boot.


---

## Step 2: Establish Local SSH Connection

Once the VM creation finishes (or if the VM was stopped after 12 hours), run the script to connect to the VM over SSH:
```bash
./2_step.sh
```

You can also pass `ACCOUNT` or `ZONE` explicitly if needed:
```bash
ACCOUNT="user@example.com" ./2_step.sh
ZONE="us-west1-a" ./2_step.sh
```

`2_step.sh` dynamically locates the zone where `dev-vm-12h` was created (or uses the `$ZONE` override if provided). If the instance is stopped, it automatically attempts to restart it in that zone before connecting via SSH and launching or re-attaching to a persistent **Byobu** (`tmux` wrapper) session.

### Useful Byobu Shortcuts
* **`F2`**: Create a new window / tab
* **`F3` / `F4`**: Move to previous / next window
* **`F6`**: **Detach** from session (keeps all background processes running)
* **`F7`**: Scrollback / search terminal history
* **Reconnecting**: Simply run `./2_step.sh` again to resume your session.

---

## CI and Automated Code Review

Pull requests targeting `main` and pushes to `main` are checked by the [`.github/workflows/ci.yml`](.github/workflows/ci.yml) GitHub Actions workflow in two sequential stages:
* **Static Checks**: Runs `bash -n` syntax checks, verifies executable permissions and `#!/bin/bash` shebangs, and lints all `*.sh` scripts with `shellcheck`.
* **Code Review**: Runs after **Static Checks** passes on non-draft pull requests from branches in this repository with non-markdown changes (skipping markdown-only, fork, and bot PRs) using `anthropics/claude-code-action` pointed at Meta's `muse-ember-1.1` model (`https://api.meta.ai`). Requires a `MUSE_API_KEY` repository secret under **Settings → Secrets and variables → Actions**; if the secret is missing, the review job fails.

