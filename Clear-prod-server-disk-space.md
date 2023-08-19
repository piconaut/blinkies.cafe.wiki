## docker containers prune ?

/var/lib/docker is big :(

## Remove old versions of snap packages
The following script ([source](https://superuser.com/questions/1310825/how-to-remove-old-version-of-installed-snaps/1330590#1330590)) deletes old snaps. It is on the prod server at `~/snaprune.sh`.
```bash
#!/bin/bash
# Removes old revisions of snaps
# CLOSE ALL SNAPS BEFORE RUNNING THIS
set -eu

LANG=C snap list --all | awk '/disabled/{print $1, $3}' |
    while read snapname revision; do
        snap remove "$snapname" --revision="$revision"
    done
```
Note -- `snapd` is only used for `certbot`. I think it should be moved to dev machine to avoid clutter on prod. See: [Manually install or renew TLS certs using Certbot](Manually-install-or-renew-TLS-certs-using-Certbot)

## Remove old apt packages
* `sudo apt autoremove` removes old apt packages.

## Manage system logs
* System logs are in `/var/log`. The `systemd` journals in `/var/log/journal` can get pretty big.
* To check the total journalctl disk usage: `sudo journalctl --disk-usage`
* To vacuum all but the most recent 50 MB of data: `sudo journalctl --vacuum-size=50M`.
* To limit the journal to 50 MB of disk space:
    1. Edit `/etc/systemd/journald.conf` to add `SystemMaxUse=50M`
    2. Restart the service: `sudo systemctl restart systemd-journald.service`

## Clear app logs
* [Download logs from prod server & clear space](./Download-logs-from-prod-server-&-clear-space)
