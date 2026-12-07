# Manual operations and reconciliation

These procedures apply to this role's RPM installation and the official RustFS
`rc` **v0.1.32** client. Run administrative commands on the RustFS host from a
trusted root Bash session, with shell tracing and session recording disabled.
Adjust paths, alias, endpoint and bucket names to your inventory. Use HTTPS with
a trusted CA remotely; plain HTTP is appropriate only on the local loopback
listener. Do not use `--insecure` to work around certificate errors.

Command syntax was checked against the tagged upstream client source:
[user](https://github.com/rustfs/cli/blob/v0.1.32/crates/cli/src/commands/admin/user.rs),
[policy](https://github.com/rustfs/cli/blob/v0.1.32/crates/cli/src/commands/admin/policy.rs),
[alias](https://github.com/rustfs/cli/blob/v0.1.32/crates/cli/src/commands/alias.rs),
[bucket](https://github.com/rustfs/cli/blob/v0.1.32/crates/cli/src/commands/bucket.rs),
[versioning](https://github.com/rustfs/cli/blob/v0.1.32/crates/cli/src/commands/version.rs),
[quota](https://github.com/rustfs/cli/blob/v0.1.32/crates/cli/src/commands/quota.rs),
and [anonymous access](https://github.com/rustfs/cli/blob/v0.1.32/crates/cli/src/commands/anonymous.rs).
CLI support does not prove that every server release supports an operation.
Check `rc --version` and the relevant `--help`; stop on unsupported-capability
errors rather than bypassing detection or deleting/recreating a resource.

## What the next role run does

This is presence reconciliation, not full IAM/bucket desired-state management.
The table assumes the relevant management switches are enabled and the run
reaches those tasks successfully.

| Manual change | Next role run |
|---|---|
| Add a bucket/user not declared in inventory | **Preserves/ignores** it; there is no pruning of undeclared entries. |
| Remove an entry from `rustfs_buckets` or `rustfs_users` | **Preserves** the server resource; removing a variable is not deletion. |
| Delete a still-declared bucket | **Recreates** an empty bucket if missing. Does not recover objects, versions, policy or settings. |
| Delete a still-declared user | **Recreates** it with the inventory secret when its info check fails. Does not restore policy attachments/group memberships. Any nonzero info result triggers an add attempt, including errors other than not-found. |
| Change an existing user's secret (or change `secret_key` in inventory) | **Preserves** the existing secret when user info succeeds; the role never rotates it. Keep Vault current for future recreation. |
| Disable a user or change IAM policies/group membership | **Ignores** these properties for an existing user whose info check succeeds; it does not re-enable or attach policies. |
| Change bucket versioning, quota, anonymous/bucket policy, lifecycle, CORS, encryption, retention or replication | **Ignores** these settings; it only creates missing names. Extra keys in bucket/user variable entries do not implement these operations. |
| Edit the environment file, including root credentials/listeners/extra environment | **Overwrites** the whole file from variables when `rustfs_manage_configuration: true`, and notifies a restart. Change the inventory/Vault source instead. Root credentials are not additional `rustfs_users`. |
| Edit `/etc/systemd/system/rustfs.service` | **Overwrites** the managed unit and notifies a restart. Pending changes are flushed before health/provisioning. |
| Stop/disable RustFS | **Starts/enables** it when `rustfs_manage_service: true`. That switch alone does **not** suppress restart handlers from installation/configuration: the handler is unconditional. |
| Edit the role's `rc` alias | **Overwrites** the configured alias in `{{ rustfs_config_dir }}/rc` with inventory endpoint/root credentials when provisioning runs with either resource list nonempty. Other aliases are not pruned. |
| Install a newer RPM manually but keep an older role pin | Does **not** authorize a downgrade: DNF uses `state: present`, `allow_downgrade: false`, then the role asserts exact installed name/version/architecture/release against the downloaded RPM. A newer installed package can remain and cause the run to **fail**, rather than converge. Reconcile pins first. |
| Replace an archive-installed binary with another version | Archive mode copies its pinned binary if the installed version output does not contain the expected version string. Unlike RPM mode it has no downgrade guard. Same-version binary tampering is not detected by that version check. |
| Edit the role-managed Nginx configuration | Re-rendered when Nginx management and Nginx enablement are on; certificate behavior follows the selected certificate mode. |

`rustfs_manage_provisioning: false` or `rustfs_install_client: false` skips
bucket/user reconciliation and alias setup. Empty lists also skip these tasks.
`rustfs_manage_install: false` skips server installation, but is not a blanket
configuration/service/provisioning opt-out. Disabling configuration management
leaves its files alone, not necessarily the service. Coordinate switches rather
than using them to conceal drift.

Implementation references: [provisioning](../tasks/shared/60_provision.yml),
[configuration](../tasks/shared/50_configure.yml), [handlers](../handlers/main.yml),
[RPM installation](../tasks/rhelAll/30_server.yml), and
[archive installation](../tasks/shared/30_server.yml).

## RPM upgrade runbook

### Preparation and preferred role-driven upgrade

1. Pause scheduled role runs and application writes; schedule downtime or follow
   the release-specific rolling-upgrade procedure for a distributed deployment.
   Review both current and target release notes and storage-format compatibility.
2. Record `rpm -q rustfs`, `/usr/bin/rustfs --version`, the inventory revision,
   unit and environment paths, data paths and current RPM checksum. Keep the
   old verified RPM. Take a consistent, restorable backup/snapshot of **all** data
   and metadata, plus the environment/unit and IAM/policy configuration. Protect
   backups containing credentials. Do not treat a live directory copy as a
   consistent backup. Test restore before a production upgrade.
3. Prefer changing `rustfs_version` and `rustfs_rpm_checksum` together in the
   inventory; update an overridden `rustfs_rpm_url` as well. Keep
   `rustfs_install_method: rpm`. Use the target RPM digest, not a ZIP digest.
   Retain `rustfs_rpm_disable_gpg_check: false` for signed packages and provision
   the publisher key through a separately verified trust process.
4. Run your existing playbook against one approved canary (for example
   `ansible-playbook -i inventory site.yml --limit rustfs-canary --ask-vault-pass`,
   replacing these filenames/host with your deployment). Verify below, then run
   unchanged again and require no unexpected changes before expanding rollout.

### Manual DNF upgrade (exception path)

Use this only after the same preparation and backup. This is an upgrade of an
existing RPM installation, not an archive-to-RPM migration. Obtain the exact
asset URL, architecture, RPM release and SHA-256 from the approved release at
[upstream releases](https://github.com/rustfs/rustfs/releases). Independently
validate provenance; a checksum from the same download origin is not a publisher
signature. Do not use a `latest` URL or an unpinned `dnf upgrade rustfs`.

The following Bash subshell downloads and verifies only; it does not install.
It prompts for non-secret release metadata and fails closed on placeholders or
mismatched identity. The private cache is retained for the reviewed transaction.

```bash
(
  set -euo pipefail
  umask 077
  read -rp 'Approved HTTPS RPM URL: ' RPM_URL
  read -rp 'Approved SHA-256 (64 hex): ' RPM_SHA256
  read -rp 'Expected RPM version (RPM spelling, e.g. 1.0.7): ' RPM_VERSION
  read -rp 'Expected RPM release: ' RPM_RELEASE
  [[ "$RPM_URL" == https://* ]]
  [[ "$RPM_SHA256" =~ ^[[:xdigit:]]{64}$ ]]
  install -d -m 0700 /var/cache/rustfs-manual
  RPM_FILE="/var/cache/rustfs-manual/${RPM_SHA256,,}.rpm"
  curl --fail --show-error --location --proto '=https' --proto-redir '=https' \
    "$RPM_URL" --output "$RPM_FILE"
  printf '%s  %s\n' "$RPM_SHA256" "$RPM_FILE" | sha256sum --check -
  test "$(rpm -qp --queryformat '%{NAME} %{VERSION} %{ARCH} %{RELEASE}' "$RPM_FILE")" \
    = "rustfs $RPM_VERSION $(uname -m) $RPM_RELEASE"
  rpm -q rustfs
  rpm -qp --queryformat '%{NAME} %{VERSION} %{ARCH} %{RELEASE}\n' "$RPM_FILE"
  rpmkeys --checksig "$RPM_FILE"
  printf 'Verified download for review: %s\n' "$RPM_FILE"
)
```

Review the signature output: digest-only success is **not** a valid signature.
For signed packages, require a valid signature from the independently trusted
publisher key. The 1.0.7 upstream RPM used in the role example is unsigned; the
normal signature-enforcing transaction below must reject it. Only with explicit
acceptance of that unsigned artifact, after SHA-256/identity verification, change
`localpkg_gpgcheck=1` to `localpkg_gpgcheck=0` in **both** commands below. This is a
per-transaction exception, not a persistent DNF setting. Do not add `--nogpgcheck`
or disable signature checks for unrelated repository dependencies. A stricter
system RPM signature policy may still reject unsigned packages; do not weaken
that system policy to force installation. See the upstream
[DNF configuration reference](https://dnf.readthedocs.io/en/latest/conf_ref.html#localpkg-gpgcheck-label)
for `localpkg_gpgcheck` and its interaction with RPM policy.

Set `RPM_FILE` to the verified absolute cache path printed above. Preview the
transaction; `--assumeno` intentionally declines it. Inspect the proposed version,
dependencies and scriptlet impact before executing the second block:

```bash
read -rp 'Verified absolute RPM path: ' RPM_FILE
test -f "$RPM_FILE" && \
  dnf --setopt=gpgcheck=1 --setopt=localpkg_gpgcheck=1 --assumeno install "$RPM_FILE"
```

After approval, stop writes and the service (package scriptlets may otherwise
restart an active service during installation). Do not use `dnf downgrade`,
`rpm --oldpackage` or `--allowerasing` as an upgrade workaround.

```bash
systemctl stop rustfs && \
  dnf --setopt=gpgcheck=1 --setopt=localpkg_gpgcheck=1 install "$RPM_FILE" && \
  systemctl daemon-reload && \
  systemctl start rustfs
```

If the transaction fails, investigate before restarting; do not blindly run the
remaining steps. The role-owned unit under `/etc/systemd/system` still overrides
the vendor unit. Do not replace it with the package unit or remove the data path.

### Verify, reconcile and recover

```bash
rpm -q --queryformat '%{NAME} %{VERSION} %{ARCH} %{RELEASE}\n' rustfs
/usr/bin/rustfs --version
systemctl is-active rustfs
systemctl is-enabled rustfs
systemctl show rustfs -p ExecStart -p MainPID
readlink -f "/proc/$(systemctl show rustfs -p MainPID --value)/exe"
curl -fsS http://127.0.0.1:9000/health
curl -fsS http://127.0.0.1:9000/health/ready
journalctl -u rustfs --since '15 minutes ago' --no-pager
```

Compare installed identity with the verified RPM, confirm `/usr/bin/rustfs` is
running, and inspect logs privately. Adjust health URL for your listener. With
the administrative alias below, run `rc admin info cluster local --json`.
Verify Nginx/TLS and perform application-authenticated S3 PUT/GET/readback/DELETE
on a disposable test object, not production data. Test expected access denials
too; root-only health checks do not prove application permissions.

**Before resuming automation**, commit matching version/checksum/URL pins to the
inventory and update any signature exception explicitly. Run the role on the
canary and repeat unchanged. Leaving an older RPM pin can fail the exact-identity
assertion; switching back to archive mode can replace the binary with an older
one. Check mode is not proof of installation or upgrade compatibility.

Rollback is release-specific: stop writes, preserve failure evidence and consult
the upstream compatibility instructions. Restore the matching data/metadata,
configuration and verified old package only when that procedure permits it.
`dnf history undo` or reinstalling an old executable alone is not a safe
storage-format rollback. These instructions were source-checked; **cross-version
upgrade and data rollback have not been tested by this documentation change**.

## Administrative client setup

The role stores its alias outside the invoking user's default client directory.
Use that directory deliberately; it contains plaintext credentials and must not
be exported to logs or source control. The role only creates its alias when
provisioning is enabled and at least one resource list is nonempty.

```bash
set +x
umask 077
export RC_CONFIG_DIR=/etc/rustfs/rc
rc --version
rc alias list
```

If `local` is absent, create it using protected interactive input below. This
client version accepts alias secrets and new-user secrets as positional arguments:
they can briefly be visible to local process inspection/auditing even when read
silently. Use only a restricted administrative host/session without command
argument recording; otherwise use the authenticated HTTPS Console or an approved
Admin API integration that does not put secrets in argv. Do not paste secrets
as command literals, use `--json` for user creation, or record the terminal.

```bash
(
  set -eu
  set +x
  read -rp 'Root access key: ' ROOT_ACCESS
  read -rsp 'Root secret from Vault: ' ROOT_SECRET; printf '\n'
  trap 'unset ROOT_ACCESS ROOT_SECRET' EXIT
  rc alias set local http://127.0.0.1:9000 "$ROOT_ACCESS" "$ROOT_SECRET"
)
```

Remote aliases must use the S3 HTTPS endpoint, not the Console URL. For a private
CA, `rc alias set` supports `--ca-bundle /path/to/ca.pem`; do not turn off TLS
verification. Keep independent operator aliases in a separate protected
`RC_CONFIG_DIR` if they must not be overwritten by provisioning.

## Create and edit buckets

```bash
rc bucket list local/
rc bucket create local/application-artifacts
rc object list local/application-artifacts
rc bucket version info local/application-artifacts
rc bucket quota info local/application-artifacts
rc bucket anonymous get local/application-artifacts
```

Examples of **intentional settings changes**, only where supported by the server:

```bash
rc bucket version enable local/application-artifacts
rc bucket version info local/application-artifacts
rc bucket quota set local/application-artifacts 10G
rc bucket quota info local/application-artifacts
```

Versioning increases storage use. `rc bucket version suspend
local/application-artifacts` suspends future versioning; it does not delete old
versions or return a bucket to never-versioned state. `rc bucket quota clear
local/application-artifacts` removes the quota, so assess capacity first. Read
back with the corresponding `info` command after any change. No restart is
required for these API operations. The role leaves these settings untouched.

For an intentional bucket-policy edit, first save and review the current policy:

```bash
rc bucket anonymous get-json local/application-artifacts > bucket-policy.before.json
```

This backup requires a successful command and valid policy JSON; if no policy
exists, record that fact rather than using an error response as a restore file.
Make a reviewed copy named `bucket-policy.reviewed.json`, then apply and read back:

```bash
rc bucket anonymous set-json bucket-policy.reviewed.json local/application-artifacts
rc bucket anonymous get-json local/application-artifacts
```

Bucket policies and IAM user policies are different. Do not grant anonymous
public/upload/download access merely to fix a user's missing IAM policy.
`rc bucket anonymous set private local/application-artifacts` changes bucket
access policy; review existing custom statements before using it. Preserve the
original policy for an explicit rollback. Lifecycle, CORS, encryption, retention
and replication are also outside this role; inspect their `rc bucket ... --help`
and your server's capabilities before editing them. Do not assume a generic
`rc bucket info` or `rc bucket edit` command exists in v0.1.32.

**Deletion is destructive and separate from editing.** Stop clients, verify
backups and remove the bucket from inventory first if it must remain absent.
Only after confirming it is empty, use `rc bucket remove
local/application-artifacts`. Do not add `--force` casually: it deletes contents,
including version history. Retention and unfinished multipart uploads may also
prevent removal. The role cannot restore deleted data.

## Create and edit users, secrets and access policies

Inspect first; do not use `add` to rotate an existing user's secret:

```bash
rc admin user list local
rc admin user info local backup-writer
```

Create a **new** user only after establishing that it does not exist (an auth or
network error is not proof of absence). The same argv caveat as alias setup
applies; prefer the HTTPS Console/API if process arguments cannot be protected.
Store the generated secret in Vault before distributing it to the application.

```bash
(
  set -eu
  set +x
  read -rsp 'New user secret from Vault: ' NEW_SECRET; printf '\n'
  trap 'unset NEW_SECRET' EXIT
  rc admin user add local backup-writer "$NEW_SECRET"
)
rc admin user info local backup-writer
```

A username such as `backup-writer` or `readonly-monitor` grants **no implicit
permissions**. This role attaches no policy. Supply a least-privilege IAM policy
and test using the user's own credentials, not the root alias. For example, save
this JSON as `artifacts-reader.json` in your protected working directory:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": ["arn:aws:s3:::application-artifacts"]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": ["arn:aws:s3:::application-artifacts/*"]
    }
  ]
}
```

This intentionally permits only listing and reading that bucket; it is **not** a
backup-write policy or a Console administration policy. Adapt actions/resources
to the application's actual requirements; do not default to broad admin access.

```bash
rc admin policy list local
rc admin policy create local artifacts-reader artifacts-reader.json
rc admin policy attach local artifacts-reader --user backup-writer
rc admin policy info local artifacts-reader
rc admin user info local backup-writer
```

To edit access safely, preserve the old policy JSON and user/group mappings,
create a reviewed policy under a new name (for example `artifacts-reader-v2`),
attach it, then detach the old policy and verify the resulting access:

```bash
rc admin policy create local artifacts-reader-v2 artifacts-reader-v2.json
rc admin policy attach local artifacts-reader-v2 --user backup-writer
rc admin policy detach local artifacts-reader --user backup-writer
rc admin user info local backup-writer
```

Prepare `artifacts-reader-v2.json` by editing a copy of the JSON above before
running this sequence. Attaching first creates a temporary union of permissions;
for urgent revocation disable the user first instead. Group policies and bucket
policies can still grant access after detaching a direct user policy. Detach is
capability-dependent: stop and inspect on failure, do not delete the user as a
workaround. Roll back by restoring the prior attachments, then removing the new
attachment; do not delete a policy still used by other users/groups.

For **secret rotation**, v0.1.32 provides a dedicated password reset that leaves
status, policies and group memberships alone. In a real interactive terminal it
prompts without echo; do not pass a secret literal:

```bash
rc admin user passwd local backup-writer
rc admin user info local backup-writer
```

For approved noninteractive secret distribution, `passwd` also accepts
`--password-file /protected/path/new-secret` (first line, owner-only permissions)
or `--password-from-env VARIABLE_NAME`. Secure and remove temporary secret files;
do not commit them. The server must support this API. If it does not, use its
supported Console/Admin API workflow; do not silently fall back to `user add`.
Update Vault and applications, verify new credentials work and old credentials
fail. A successful info check does not verify a secret. The role will **not**
undo this rotation for an existing user, but a future recreation uses the secret
still stored in inventory/Vault. Root rotation instead belongs in
`rustfs_root_user`/`rustfs_root_password`, followed by the managed restart.

To suspend access deliberately: `rc admin user disable local backup-writer`;
to restore it: `rc admin user enable local backup-writer`. Read back user info
and test application access. For permanent removal, first remove the declaration
from inventory, preserve policy/group information and stop dependent clients;
then explicitly run `rc admin user rm local backup-writer`. This is destructive,
not a password-edit operation; verify absence and credential rejection afterward.
