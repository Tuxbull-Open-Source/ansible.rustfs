# RustFS Ansible Role

Installs a pinned RustFS server and the official `rc` client, manages a systemd
service, provisions buckets and users idempotently, and publishes S3 and Console
through Nginx TLS SNI virtual hosts by default.

Galaxy role: `tuxbull.rustfs`

## Installation with ansible-galaxy

Install the role:

```bash
ansible-galaxy role install tuxbull.rustfs
```

For repeatable automation, pin the role in `requirements.yml`:

```yaml
---
roles:
  - name: tuxbull.rustfs
```

Install the role and its declared Ansible collections:

```bash
ansible-galaxy role install -r requirements.yml
ansible-galaxy collection install -r collections/requirements.yml
```

## Requirements

The role requires Ansible `2.15` or newer and supports:

- Rocky, AlmaLinux, and RHEL 8, 9, and 10.
- Debian-family systems exposing `ansible_os_family: Debian`.

The target needs network access to download the pinned RustFS server and
official `rc` client releases unless the release URLs are overridden. Nginx
TLS configuration requires the `community.crypto` collection:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

## Role dependencies

This role has no dependencies on other Ansible roles.

## Role variables

Defaults are documented inline in [`defaults/main.yml`](defaults/main.yml).
The main configurable areas are:

- RustFS server and `rc` client versions/checksums.
- Service account, data/configuration paths, and listeners.
- Root credentials and additional access users.
- Bucket provisioning.
- Optional Nginx reverse proxy and TLS/SNI settings.
- Independent package, installation, configuration, service, provisioning,
  and Nginx management controls.

Credentials and private keys must come from Ansible Vault or another approved
secret store; do not commit them to the role.

## Install with Git

Use Git when testing an unreleased revision:

```bash
ansible-galaxy role install \\
  -p ./roles \\
  git+https://github.com/Tuxbull-Open-Source/ansible.rustfs.git,main
```

## Scope and security model

RustFS always binds to the configured local **plain HTTP** addresses. TLS is
never configured in RustFS by this role. Nginx terminates TLS on one HTTPS port
with separate SNI names for S3 and Console. The S3 proxy preserves the original
`Host` and request path, disables request buffering, and uses HTTP/1.1; Console
proxying includes WebSocket upgrade headers.

Credentials must be supplied from Ansible Vault or another secret store. They
are written only to a root-owned mode `0600` environment file. Tasks handling
credentials use `no_log: true`. Do not commit private keys, secret variables,
rendered environment files, or real infrastructure values.

## Quick-start example

```yaml
- hosts: rustfs
  become: true
  vars:
    rustfs_version: "1.0.0-rc.5"
    rustfs_checksum: "<64-hex-sha256-from-the-release>"
    rustfs_root_user: rustfsadmin
    rustfs_root_password: "{{ vault_rustfs_root_password }}"
    rustfs_nginx_s3_server_name: s3.example.com
    rustfs_nginx_console_server_name: console.example.com
    rustfs_buckets:
      - name: backups
      - name: artifacts
    rustfs_users:
      - access_key: backup-writer
        secret_key: "{{ vault_backup_writer_secret }}"
  roles:
    - tuxbull.rustfs
```

Pin both server/client versions and SHA-256 checksums in production. The role
ensures listed buckets and users exist; it does not delete objects, buckets, or
users when they are removed from variables.

## RPM installation on RHEL-family systems

The default remains `rustfs_install_method: archive`, preserving existing
installations and the pinned archive version. Opt into the native package
manager with `rpm` and select a release that actually publishes the requested
RPM. For example, the upstream **1.0.7 MUSL x86_64** package works on Rocky Linux
8, 9 and 10:

```yaml
rustfs_install_method: rpm
rustfs_version: "1.0.7"
rustfs_arch: x86_64
rustfs_libc: musl
rustfs_rpm_checksum: "e4a3a9adf4399f1594ab08a73f8baadfd710e1c14bae223becbd3086c40c144a"
# Explicit acceptance of this upstream release's unsigned package:
rustfs_rpm_disable_gpg_check: true
```

The checksum above is for that exact RPM, not its ZIP archive. Independently
verify the digest from the [upstream release](https://github.com/rustfs/rustfs/releases/tag/1.0.7)
before deployment. Keep credentials and the rest of the configuration as in the
quick-start example.

| Variable | Default | Description |
|---|---|---|
| `rustfs_install_method` | `archive` | `archive` or `rpm`; RPM is restricted to RHEL-family dispatch. |
| `rustfs_rpm_url` | Versioned GitHub release URL | HTTPS URL of the RPM; built from version, architecture and libc. Override for a trusted mirror or older asset naming. |
| `rustfs_rpm_checksum` | empty | **Required** 64-hex SHA-256 pin in RPM mode. |
| `rustfs_rpm_disable_gpg_check` | `false` | Explicit opt-in for unsigned packages. Never enabled automatically. |

The role downloads into a root-only cache, verifies SHA-256, checks the RPM
name/version/architecture, installs through `dnf`, and verifies the installed
package identity. Package signature checking remains enabled by default; import
your trusted signing key separately when using signed packages. The upstream
1.0.7 RPM is unsigned, so the example explicitly accepts checksum-based integrity
instead of a package signature. A checksum delivered by the same upstream is not
an independent publisher signature.

No official YUM/DNF repository and signing-key configuration was verified in the
upstream installation documentation. Therefore the role does **not** invent or
configure a repository: it uses the upstream versioned RPM asset. Older releases
use different filenames; the 1.0.0-rc.5 GNU RPM also requires glibc >= 2.31 and is
not suitable for Rocky 8. Prefer the newer MUSL RPM for that platform. Debian-family
systems retain archive installation.

In RPM mode `rustfs_server_bin` defaults to, and must remain, `/usr/bin/rustfs`.
The role continues to own `/etc/systemd/system/rustfs.service` and its configured
environment/data paths; its unit takes precedence over the vendor unit. Package
scriptlets can manage the vendor account/directories and restart an active
service during upgrades. Switching from an archive does not remove the old
`/usr/local/bin/rustfs`; use the absolute package path for verification and remove
old binaries separately only after reviewing ownership. Back up data before any
upgrade or install-method change. Implicit package downgrades are not allowed.

Change `rustfs_version`, `rustfs_rpm_checksum` and any overridden RPM URL together
for upgrades. Check mode does not execute the RPM inspection or transaction and
is not an installation proof. Existing health/provisioning tasks also have
check-mode limitations; use a real canary run followed by an unchanged repeat.
On EL8, use an Ansible/controller version compatible with its system Python and
DNF bindings (the live RPM test used ansible-core 2.16); current ansible-core
cannot respawn into EL8's Python 3.6 DNF bindings.

For RustFS 1.0.7, open the Console at
`https://<rustfs_nginx_console_server_name>/rustfs/console/` (not `/`).

## Complete variable reference

All role defaults are also documented inline in [`defaults/main.yml`](defaults/main.yml).
The following table is the authoritative user-facing summary. Values shown are
the defaults unless stated otherwise.

### RustFS server and client

| Variable | Type | Default | Description |
|---|---|---|---|
| `rustfs_version` | string | `1.0.0-rc.5` | Server release version; accepts the release version without `v`. |
| `rustfs_arch` | string | `x86_64` | Release architecture. |
| `rustfs_libc` | string | `musl` | Release libc variant; `musl` or `gnu` where published. |
| `rustfs_download_base_url` | string/URL | RustFS releases URL | Base URL for server archives. |
| `rustfs_checksum` | string | empty | Optional 64-hex SHA-256 checksum for the server archive; recommended. |
| `rustfs_manage_packages` | boolean | `true` | Install OS package prerequisites. |
| `rustfs_manage_install` | boolean | `true` | Download and install RustFS binaries. |
| `rustfs_manage_configuration` | boolean | `true` | Manage the account, directories, environment, and unit. |
| `rustfs_manage_service` | boolean | `true` | Enable, start, and health-check RustFS. |
| `rustfs_manage_provisioning` | boolean | `true` | Reconcile declared buckets and users when the client is installed. |
| `rustfs_manage_nginx` | boolean | `true` | Manage Nginx packages, certificates, configuration, and service. |
| `rustfs_install_client` | boolean | `true` | Install the official `rc` client. Required for bucket/user provisioning. |
| `rustfs_cli_version` | string | `v0.1.32` | `rc` client release tag. |
| `rustfs_cli_download_base_url` | string/URL | RustFS CLI releases URL | Base URL for client archives. |
| `rustfs_cli_checksum` | string | empty | Optional SHA-256 checksum for the client archive; recommended. |

### Service account, paths, and listeners

| Variable | Type | Default | Description |
|---|---|---|---|
| `rustfs_user` | string | `rustfs` | Unprivileged system service account. |
| `rustfs_group` | string | `rustfs` | Primary group for the service account. |
| `rustfs_uid` | integer | `10001` | Numeric UID; change if already allocated. |
| `rustfs_gid` | integer | `10001` | Numeric GID; change if already allocated. |
| `rustfs_config_dir` | path | `/etc/rustfs` | Configuration directory. |
| `rustfs_data_dir` | path | `/var/lib/rustfs` | Persistent object-storage data directory. Back it up before upgrades. |
| `rustfs_log_dir` | path | `/var/log/rustfs` | RustFS log directory. |
| `rustfs_server_bin` | path | `/usr/local/bin/rustfs` (archive), `/usr/bin/rustfs` (RPM) | Installed server binary; RPM mode requires the package-owned path. |
| `rustfs_client_bin` | path | `/usr/local/bin/rc` | Installed `rc` binary. |
| `rustfs_env_file` | path | `{{ rustfs_config_dir }}/rustfs.env` | Root-owned mode-0600 environment file. |
| `rustfs_api_address` | `host:port` | `127.0.0.1:9000` | S3/admin API bind address. Keep loopback when using Nginx. |
| `rustfs_console_address` | `host:port` | `127.0.0.1:9001` | Console bind address. |
| `rustfs_region` | string | `us-east-1` | S3 signing region. |
| `rustfs_console_enabled` | boolean | `true` | Enable the browser console. |
| `rustfs_logger_level` | string | `info` | Log level, for example `debug`, `info`, `warn`, or `error`. |

Example for a directly exposed API without the proxy:

```yaml
rustfs_nginx_enabled: false
rustfs_api_address: "0.0.0.0:9000"
rustfs_console_enabled: false
```

### Credentials and RustFS settings

| Variable | Type | Default | Description |
|---|---|---|---|
| `rustfs_root_user` | string/secret | empty | Root/admin access key; minimum three characters. |
| `rustfs_root_password` | string/secret | empty | Root/admin secret key; minimum twelve characters. Use Vault. |
| `rustfs_extra_env` | mapping | `{}` | Additional RustFS environment variables. |
| `rustfs_server_args` | list[string] | `[]` | Additional arguments appended to `ExecStart`. |

Example:

```yaml
rustfs_root_user: "{{ vault_rustfs_root_user }}"
rustfs_root_password: "{{ vault_rustfs_root_password }}"
rustfs_extra_env:
  RUSTFS_HEALTH_ENDPOINT_ENABLE: "true"
rustfs_server_args: []
```

### Buckets and additional users

| Variable | Type | Default | Description |
|---|---|---|---|
| `rustfs_buckets` | list[mapping] | `[]` | Buckets to ensure exist; each item requires `name`. No deletion is performed. |
| `rustfs_users` | list[mapping] | `[]` | Users to ensure exist; each item requires `access_key` and `secret_key`. No deletion or rotation is performed. |
| `rustfs_cli_alias` | string | `local` | Alias name in the `rc` configuration. |
| `rustfs_cli_validate_certs` | boolean | `true` | Client certificate-validation setting reserved for client operations. |
| `rustfs_api_url` | URL | `http://127.0.0.1:9000` | Endpoint used by `rc` provisioning commands. |
| `rustfs_client_retries` | integer | `30` | Health-check retry count. |
| `rustfs_client_delay` | integer/seconds | `2` | Delay between health-check attempts. |
| `rustfs_health_path` | path | `/health` | Health endpoint on the API listener. |

Example:

```yaml
rustfs_buckets:
  - name: backup-data
  - name: application-artifacts
rustfs_users:
  - access_key: backup-writer
    secret_key: "{{ vault_backup_writer_secret }}"
  - access_key: readonly-monitor
    secret_key: "{{ vault_readonly_monitor_secret }}"
```

The current role only reconciles presence. It deliberately does **not** delete
users/buckets or rotate secrets based on list changes. Policies and fine-grained
access permissions must currently be managed separately with RustFS `rc` or the
Admin API.

### Nginx and TLS

| Variable | Type | Default | Description |
|---|---|---|---|
| `rustfs_nginx_enabled` | boolean | `true` | Install/configure Nginx reverse proxy. |
| `rustfs_nginx_package` | string | `nginx` | Nginx package name. |
| `rustfs_nginx_s3_server_name` | hostname | `s3.example.invalid` | SNI hostname routed to port 9000. |
| `rustfs_nginx_console_server_name` | hostname | `console.example.invalid` | SNI hostname routed to port 9001. |
| `rustfs_nginx_listen_port` | integer | `443` | Shared HTTPS port for both SNI virtual hosts. |
| `rustfs_nginx_ssl_mode` | enum | `self_signed` | `self_signed`, `existing_target`, or `controller`. |
| `rustfs_nginx_ssl_certificate` | path | self-signed CRT path | Target certificate path. |
| `rustfs_nginx_ssl_certificate_key` | path | self-signed key path | Target private-key path; mode `0600`. |
| `rustfs_nginx_ssl_certificate_source` | controller path | empty | Source certificate, used in `controller` mode. |
| `rustfs_nginx_ssl_certificate_key_source` | controller path | empty | Source private key, used in `controller` mode. |
| `rustfs_nginx_self_signed_days` | integer/days | `365` | Self-signed validity period. |
| `rustfs_nginx_self_signed_key_size` | integer/bits | `4096` | Self-signed RSA key size. |
| `rustfs_nginx_config_path` | path | `/etc/nginx/conf.d/rustfs.conf` | Nginx virtual-host configuration path. |

Self-signed certificates include both SNI names as SANs, use an RSA 4096-bit
key, are SHA-256 signed, and are valid for 365 days by default. They are not
trusted automatically by browsers or S3 clients.

Use an existing certificate already present on the target:

```yaml
rustfs_nginx_ssl_mode: existing_target
rustfs_nginx_ssl_certificate: /etc/pki/tls/certs/rustfs-fullchain.pem
rustfs_nginx_ssl_certificate_key: /etc/pki/tls/private/rustfs.key
```

Or copy a certificate from the controller:

```yaml
rustfs_nginx_ssl_mode: controller
rustfs_nginx_ssl_certificate: /etc/pki/tls/certs/rustfs-fullchain.pem
rustfs_nginx_ssl_certificate_key: /etc/pki/tls/private/rustfs.key
rustfs_nginx_ssl_certificate_source: files/rustfs-fullchain.pem
rustfs_nginx_ssl_certificate_key_source: files/rustfs.key
```

The certificate must cover both SNI hostnames. Never commit the private key;
use Vault or an approved protected file distribution mechanism.

## Day-2 operations and limitations

Health and service checks:

```bash
systemctl status rustfs nginx
curl -fsS http://127.0.0.1:9000/health
curl -fsS http://127.0.0.1:9000/health/ready
curl -fsS http://127.0.0.1:9001/rustfs/console/health
journalctl -u rustfs -u nginx --since today
rc admin info cluster local --json
```

### Upgrades and manual resource management

For **RPM installations**, use the dedicated
[RPM upgrade runbook](docs/manual-operations.md#rpm-upgrade-runbook): preferred
inventory pin updates, verified manual DNF installation, signature policy,
service/application checks, pin reconciliation and rollback guards.

For **archive installations only**:

1. Take a consistent backup of data/metadata and configuration, retain the old
   binary and record its version/checksum. Review release compatibility.
2. Change `rustfs_version` and the archive `rustfs_checksum` together.
3. Run the role on an approved canary; verify readiness, application S3 access
   and an unchanged repeat before wider rollout.
4. Restore the matching old binary/configuration/data only if the release-specific
   rollback procedure permits it. Archive mode has no RPM downgrade guard.

The [manual operations guide](docs/manual-operations.md) provides self-contained
instructions for alias setup, bucket creation/versioning/quota/policy editing,
user creation, safe secret rotation, policy attachment/replacement and deletion.
Its [reconciliation matrix](docs/manual-operations.md#what-the-next-role-run-does)
explains exactly what subsequent role runs overwrite, preserve, recreate or
ignore. In particular, user names grant no permissions; attach an explicit
policy. Existing user secrets and bucket settings are not reconciled by this role.

Certificate operations:

- Replace/renew the certificate and key using the selected certificate mode.
- Validate with `nginx -t`.
- Reload Nginx with `systemctl reload nginx`.
- Verify both SNI endpoints and certificate SANs.

## Task dispatch and supported platforms

This role is based on the [Enterprise Ansible Role Template](https://github.com/joe-speedboat/ansible.template).

| Family | Package implementation | Coverage |
|---|---|---|
| Debian-family | `apt` | Debian and derivatives exposing `ansible_os_family: Debian` |
| RHEL-family | `dnf` | Rocky, AlmaLinux, Red Hat (`rhelAll`) |

## Sources

- [RustFS Docker installation](https://docs.rustfs.com/en/installation/container/docker)
- [RustFS S3 protocol](https://docs.rustfs.com/en/administration/protocols/s3)
- [RustFS CLI (`rc`)](https://docs.rustfs.com/en/operations/rc)
- [RustFS status checks](https://docs.rustfs.com/en/operations/status-check)
- [RustFS Nginx reverse proxy](https://docs.rustfs.com/en/developer/integration/reverse-proxy/nginx)
- [RustFS releases](https://github.com/rustfs/rustfs/releases)
- [Reference public role](https://github.com/ricsanfre/ansible-role-rustfs) (MIT), reviewed
  for release asset naming, `rc` installation, and role layout; no code was copied.
