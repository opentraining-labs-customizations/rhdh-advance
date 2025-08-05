# rhdh-advance

## Description

Ansible role to set up advanced security tools (`cosign`, `gitsign`, and `syft`) for Red Hat Developer Hub (RHDH) labs.

## Tasks Performed

- Clones the `security-roadshow` GitHub repo.
- Installs `cosign` and `gitsign` if not already present.
- Installs `syft` from Anchore.
- Ensures `/usr/local/bin` is available in the PATH for all users.

## Requirements

- Internet access to clone GitHub repositories and download binaries
- RHEL/CentOS/Rocky-based system

## Role Variables

_None currently required._

## Example Playbook

```yaml
- name: Install security tools
  hosts: localhost
  become: true
  roles:
    - rhdh-advance

