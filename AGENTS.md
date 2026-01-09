# AGENTS.md

This repository contains `check_mikrotik.pl`, a Nagios/Icinga-compatible monitoring plugin for MikroTik devices using SNMP.

## Project map

- `check_mikrotik.pl`: The plugin implementation (Perl). Exits with standard Nagios states and prints a one-line status plus optional long output/perfdata.
- `conf/icinga2_check_mikrotik.conf`: Example Icinga2 `CheckCommand` definition for deploying the plugin.
- `README.md`: Very short usage/installation notes and module requirements.
- `CHANGELOG.md`: Human-maintained release notes.

## Development environment

- **Runtime**: Perl 5
- **Required Perl modules**:
  - `Net::SNMP`
  - `Monitoring::Plugin` (preferred) or `Nagios::Plugin` (fallback)

On many Linux distros these are available as packages (see `README.md` for RHEL/CentOS naming hints).

## How to run locally

### Syntax check

Run a Perl compile check (fast and dependency-free aside from `use`d modules):

```bash
perl -c ./check_mikrotik.pl
```

If required Perl modules are missing, install them via your distro packages or CPAN and retry.

### Execute the plugin (examples)

SNMPv2c:

```bash
./check_mikrotik.pl -H 192.0.2.10 --snmp-version 2 --community public
```

Enable a subset of sensors (repeat `--sensor`):

```bash
./check_mikrotik.pl -H 192.0.2.10 --sensor fan --sensor power
```

Temperature thresholds:

```bash
./check_mikrotik.pl -H 192.0.2.10 --temperature-warn 70 --temperature-crit 80
```

Per-sensor temperature thresholds use `--temperature-thresholds "<name>;<warn>;<crit>"` (repeatable), where `<name>` matches the plugin’s internal labels (for example `cpu`, `board`, `sensor`, `env`, `processor`).

SNMPv3 (example; adjust for your environment):

```bash
./check_mikrotik.pl -H 192.0.2.10 --snmp-version 3 --seclevel authPriv --secname myuser --authproto SHA1 --authpass '...' --privproto AES --privpass '...'
```

## Change guidelines (keep compatibility)

This plugin is typically deployed into existing monitoring systems; small output/argument changes can be breaking.

- **CLI stability**:
  - Preserve existing flags and their semantics (including short options like `-H` and `--community|-C`).
  - If you must change behavior, prefer adding a new option rather than altering the default.
- **Output stability**:
  - Keep the first line short and Nagios/Icinga friendly.
  - Keep perfdata label names stable where possible (dash/underscore differences can break graphs).
  - When adding new sensors/perfdata, avoid changing existing labels/units.
- **Error handling**:
  - Prefer `UNKNOWN` for unexpected states (missing OIDs, SNMP failures, invalid args).
  - Don’t turn missing optional OIDs into hard failures; the script already treats `noSuchObject` as “not available”.
- **Docs/config alignment**:
  - If you add/rename arguments, update both `conf/icinga2_check_mikrotik.conf` and `README.md` accordingly.
  - Update `CHANGELOG.md` for user-visible behavior changes.

## Quick checklist before shipping changes

- `perl -c ./check_mikrotik.pl` passes.
- Manual sanity run against a test device (or at least confirm option parsing paths).
- If options/perfdata changed: `conf/icinga2_check_mikrotik.conf` and `README.md` updated.
- `CHANGELOG.md` updated for user-visible changes (new sensors, thresholds, output/perfdata changes, bug fixes).

