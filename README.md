# unix-basic-selfheal-bot

Ansible-based health checks and policy-driven self-healing for Ubuntu and
CentOS/RHEL hosts using systemd.

## Project layout

- `ansible.cfg` - local Ansible configuration.
- `inventory/` - host inventory and host/group variables.
- `playbooks/` - executable Ansible playbooks.
- `roles/heal_common/` - platform validation and pre-heal snapshot.
- `roles/heal_linux/` - health checks and opt-in recovery/maintenance.
- `roles/heal_service_basic/` - targeted service restart playbook.

## Usage

1. Install Ansible and add managed servers to `inventory/hosts.yml`.
2. Configure host/group variables in `inventory/group_vars/`. Run the health
   checks (mutating maintenance is disabled unless requested):

   ```bash
   ansible-playbook -i inventory/hosts.yml playbooks/site.yml
   ```

Use `--check` to preview changes:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/site.yml --check
```

The same playbook supports a targeted service restart:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/site.yml \
  -e heal_action=restart_service -e target_service=chronyd --check
```

Remove `--check` and set `basic_heal_dry_run=false` to perform the restart.
The target must be included in `basic_allowed_services`.

## Recovery policy

The default playbook is diagnostic-first. Select services explicitly in the
applicable inventory group variables (for example `all.yml` or
`basic_heal_linux.yml`); only names in
`heal_service_allowlist` may be restarted, reloaded, or reset. Services are
restarted only when stopped unless listed in `heal_services_to_force_restart`.
Set `heal_services_to_reload` to reload configuration. Set
`heal_services_to_recover` to start/restart selected stopped or failed units;
systemd clears the failed state during recovery. The targeted restart path uses
`service_facts` to capture pre/post state and `systemd_service` to restart.
For unresponsive services or HTTP exporters, configure `heal_service_probes`
with an allowlisted service name and a health URL that must return HTTP 200;
the service is restarted on probe failure and the probe is repeated.

Cleanup and cache operations are opt-in. Set `heal_cleanup_paths` to specific
approved directories; matching files must also match `heal_cleanup_patterns`
and be older than `heal_cleanup_age`. Use `heal_stale_paths` only for exact
old paths under `/run`, `/var/run`, `/var/lock`, `/tmp`, `/var/tmp`, or
`/var/spool`. Set `heal_log_cleanup_paths` explicitly before enabling aged log
trimming. APT cache cleanup uses the apt module; DNF/YUM cleanup uses `find`
and `file` on explicitly selected cache directories. Name-cache and time-sync
service restarts are allowlisted and disabled by default.

Health checks use Ansible facts, `stat`, `slurp`, `service_facts`, and
`community.general.listen_ports_facts`, plus read-only commands for inode
usage and process-state inspection. Install the declared collections with
Ansible Galaxy before running the playbook. Mount capacity, inode usage,
listening ports, interfaces, the default route, service state, process limits,
zombie processes, and reboot marker files are reported. Failures capture recent
journal errors. Firewall rules, routes, process limits, and reboot state are
not modified; zombie processes are reported but not killed or automatically
restarted through their parent.

Configure timer unit names in `heal_timer_units` to inspect their systemd
state. DNF/YUM cache cleanup requires explicit paths under `/var/cache/dnf` or
`/var/cache/yum`; files older than `heal_package_cache_age` are removed.

Journald vacuuming (`heal_vacuum_journal`) and page-cache dropping
(`heal_drop_caches`) are disabled by default. Package-lock cleanup
(`heal_clean_package_locks`) is also disabled by default; it requires exact
known lock paths, a minimum age, and no detected package-manager process.
Coordinate lock cleanup with other package automation because a new package
operation could begin after the process check.

Example group variables:

```yaml
heal_service_allowlist:
  - chronyd
  - rsyslog
heal_services_to_recover:
  - rsyslog
heal_cleanup_paths:
  - /var/tmp
heal_cleanup_patterns:
  - "*.tmp"
heal_cleanup_age: 7d
```

Run privileged changes only against hosts you administer. Start with `--check`
and review the selected paths and service allowlist before enabling cleanup or
restart flags.
SMF/illumos is outside this playbook's supported platform scope; it targets
Ubuntu and CentOS/RHEL hosts using systemd.
