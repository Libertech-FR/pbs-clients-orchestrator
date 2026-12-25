# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`pbs_backup_orchestrator.py` is the whole application: a single-file Python script that runs Proxmox Backup Server backups on remote machines. For each job file it generates a bash script, pushes it over SSH, runs it on the target and removes it. The job file format is documented in `README.md`.

## Commands

There is no build step, linter config or test suite. `--dry-run` is the way to check a change: it prints the generated script without any SSH or notification.

```bash
pip install -r requirements.txt   # PyYAML, only needed for YAML jobs

# *.sample files are not picked up by the job glob, so copy one first
mkdir -p /tmp/conf.d && cp conf.d/example.json.sample /tmp/conf.d/test.json

# --lock-file avoids the default in /var/run, which needs root (the lock is taken even in dry-run)
python3 pbs_backup_orchestrator.py --conf-dir /tmp/conf.d --lock-file /tmp/pbs.lock --job test --dry-run
```

Dry-run output contains the PBS password in clear text. Without `--dry-run`, the script really connects to the hosts and starts backups.

Releases: pushing a `v*.*.*` tag triggers `.github/workflows/release.yml`, which fetches `proxmox-backup-client-static` from the Proxmox APT repository (trixie suite), builds a `.deb` and uploads it to the GitHub release.

## Architecture

Flow: `main` (lock, job discovery) → `run_job` → `load_job_config` → `generate_remote_script` → `push_and_run` → `send_notification`.

**What runs where** is the key distinction:
- On the orchestrator: config parsing, reading `password_file`, notifications.
- On the target, inside the generated bash: hooks, the `.nobackup` marker search, and `proxmox-backup-client` (which must be installed there unless `backup.static_client` is set).

With `backup.static_client`, `push_static_client` first copies the static binary to `<remote_tmp_dir>/proxmox-backup-client-static-<sha256 prefix>`, and the generated script calls that path. The copy is kept between runs, so it is skipped when the checksum already matches. The binary comes from `bin/proxmox-backup-client` next to the script (git-ignored, to be placed there by hand), or `/usr/local/bin/proxmox-backup-client-static` when installed from the `.deb`; the `-static` name avoids overwriting an installed client. Never fall back to the installed client on failure.

Constraints to preserve in the generated script:
- Config values are escaped with `shlex.quote`, except `backup.extra_opts`, which is deliberately inserted raw: an entry such as `"--exclude /tmp"` relies on shell word splitting.
- It runs under `set -euo pipefail`. `post_backup` is an `EXIT` trap, so it always runs and must keep the original exit code; it is set up before `pre_backup` for that reason.
- `${EXCLUDE_ARGS[@]+"${EXCLUDE_ARGS[@]}"}` handles an empty array under `set -u` on older bash versions.

Error handling: one job failing must not stop the others; the process exits 1 if any job failed. `run_job` only catches `ConfigError`, so invalid config must raise that type; anything else aborts the whole run. Notification failures are logged and never fail a job. Config errors are logged but do not trigger a notification.

## Conventions

- Standard library only. PyYAML is the sole exception, imported lazily so JSON jobs work without it.
- Comments, log messages and CLI help are in French.
- A new config key touches several places: the `JobConfig` or `NotifyConfig` dataclass, `load_job_config`, `README.md`, `README.fr.md`, and both samples in `conf.d/`.
- The notification key is `when`, not `on`, because YAML 1.1 parses a bare `on:` as `true`.

## Known inconsistencies

The config directory differs between places: the code defaults to `/etc/pbs-backup-orchestrator/conf.d`, the `.deb` installs to `/etc/pbs_backup_orchestrator/conf.d`, and the READMEs say `/etc/pbs-backup/conf.d`. The READMEs also call the command `pbs-backup-orchestrator`, but the package installs `/usr/bin/pbs_backup_orchestrator.py`.
