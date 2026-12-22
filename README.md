# lwojcik.restic

[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/V1dwBRtheV4cbV1fcyMadH/6sSQRBoqmDgXkG4EtHrwDx/tree/main.svg?style=shield)](https://dl.circleci.com/status-badge/redirect/circleci/V1dwBRtheV4cbV1fcyMadH/6sSQRBoqmDgXkG4EtHrwDx/tree/main)

Backs up a Debian server to any [restic](https://restic.net) repository on a daily systemd timer, with retention and failure alerts. It works with S3 (AWS, Cloudflare R2, MinIO), Backblaze B2, SFTP, a local directory, and anything else restic supports.

Supported and tested: Debian 13 (trixie), ansible-core 2.21 or newer.

## Install

In `requirements.yml`:

```yaml
roles:
  - name: lwojcik.restic
    version: v0.2.1
```

Then `ansible-galaxy install -r requirements.yml`.

## Use

Run it with `become: true`. This backs up to a Cloudflare R2 bucket; the keys are the S3 ones, and R2's address has your account ID in it.

```yaml
- hosts: servers
  become: true
  tasks:
    - ansible.builtin.include_role:
        name: lwojcik.restic
      vars:
        restic_repository: "s3:https://{{ r2_account_id }}.r2.cloudflarestorage.com/backups/{{ inventory_hostname }}"
        restic_password: "{{ vault_restic_password }}"
        restic_env:
          AWS_ACCESS_KEY_ID: "{{ vault_r2_key_id }}"
          AWS_SECRET_ACCESS_KEY: "{{ vault_r2_secret }}"
          AWS_DEFAULT_REGION: auto
        restic_paths: [/etc, /home, /srv]
```

On the first run the role creates the repository, takes a backup and restores one file to prove it works. From then on the timer backs up every night.

## Variables

| Variable                 | Default                                   | What it does                                                                                                                                 |
| ------------------------ | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `restic_enabled`         | `true`                                    | Set to `false` for servers that should not be backed up. The role then does nothing on them.                                                |
| `restic_repository`      |                                           | Required. Where the backups go, in any form restic takes, such as `s3:https://host/bucket/path` or `sftp:user@host:/path`.                  |
| `restic_password`        |                                           | Required. The password that encrypts the repository, at least 12 characters. Without it the backups cannot be read: keep a copy elsewhere. |
| `restic_env`             | `{}`                                      | More environment settings for restic, such as the keys of an S3 bucket. They are kept with the password in a file only root can read.       |
| `restic_paths`           | `/etc`, `/home`, `/root`, `/srv`, `/var/backups` | What is backed up. Paths that do not exist are skipped.                                                                              |
| `restic_exclude`         | `[]`                                      | Patterns of what is left out of those paths, such as `/home/*/.cache`.                                                                       |
| `restic_one_file_system` | `true`                                    | Stays on the file system of each path, so mounts below it are left out.                                                                      |
| `restic_tag`             | `scheduled`                               | The tag of the snapshots the timer takes. Retention only applies to snapshots with it, so ones you take by hand are never deleted.           |
| `restic_calendar`        | `*-*-* 03:30:00`                          | When the backup runs, as a systemd `OnCalendar` value. The server's time zone is used (UTC by default).                                     |
| `restic_random_delay`    | `30m`                                     | How long the backup may be delayed at random, so servers sharing a repository host do not start together.                                   |
| `restic_prune`           | `false`                                   | Deletes old snapshots as the keep settings say. Off by default, because a bucket with a lock refuses deletes and the snapshots pile up.      |
| `restic_prune_weekday`   | `7`                                       | The day of the weekly clean-up that frees space (1 is Monday). Old snapshots are forgotten after every backup, but their data goes only then. |
| `restic_keep_daily`      | `7`                                       | Daily snapshots to keep.                                                                                                                     |
| `restic_keep_weekly`     | `4`                                       | Weekly snapshots to keep.                                                                                                                    |
| `restic_keep_monthly`    | `6`                                       | Monthly snapshots to keep.                                                                                                                   |
| `restic_init`            | `true`                                    | Creates the repository when there is none, then takes a first backup and restores one file. With `false` a missing repository is an error.  |
| `restic_alert_command`   | `""`                                      | Shell command that gets the failure details on its input, such as `mail -s "Backup failed" me@example.com`. Empty only writes to the journal. |
| `restic_success_command` | `""`                                      | Shell command that runs after a successful backup.                                                                                          |
| `restic_check_enabled` | `false` | Runs `restic check` on a timer of its own, `restic-check.timer`, to find damage before a restore is needed. The result goes to the journal under `restic-check`. |
| `restic_check_calendar` | `*-*-01 05:00:00` | When the check runs. Keep it away from the backup: a backup that starts while the check holds the repository fails. |
| `restic_check_read_data_subset` | `5%` | How much of the stored data each check downloads and verifies, such as `1/10` or `2G`. `""` checks only the structure. |
| `restic_check_alert_command` | `""` | Shell command that gets a failed check's details on its input. |
| `restic_check_success_command` | `""` | Shell command that runs after a successful check. |

## How it works

`/usr/local/sbin/restic-backup` runs the backup, and `restic-backup.timer` starts it. Results are in the journal: `journalctl -t restic-backup`. A failed backup also fails the service.

The password and keys are in `/etc/restic.env`, readable by root only. To restore on a new machine, install restic, load that file and run `restic restore latest --target /restore`.

restic keeps snapshots per set of paths. When you change `restic_paths`, the snapshots of the old set stay until you remove them with `restic forget`.

## License

MIT
