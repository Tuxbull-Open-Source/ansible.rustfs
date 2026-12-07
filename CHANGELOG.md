# Changelog

All notable changes to this role are recorded here.

## Unreleased

- Document manual RPM upgrades, pin reconciliation, protected client setup,
  bucket/user creation and editing, secret rotation and explicit IAM policies.
- Explain which manual changes subsequent role runs overwrite, preserve,
  recreate or ignore; separate archive upgrades from RPM upgrades. No role
  behavior changes or cross-version upgrade validation in this documentation update.

## v0.3.0 - pending publication

- Add opt-in native RPM installation with a mandatory SHA-256 pin, package
  identity validation, signature checking by default, and explicit unsigned-RPM
  acceptance. Preserve archive installation as the compatible default.
- Keep role-managed configuration and service paths while running the package's
  `/usr/bin/rustfs`; reject implicit downgrades and unsupported target families.
- Restrict RHEL task candidates to the matching OS family, preventing RPM tasks
  from being selected for Debian derivatives.
- Validate upstream RustFS 1.0.7 MUSL RPMs on Rocky Linux 8, 9 and 10: package and
  service state, readiness, S3 write/read/delete through Nginx with certificate
  and hostname verification, rejected unauthenticated/invalid-signature requests,
  Console login-page rendering, and zero-change repeat runs. Verify same-version
  archive-to-RPM migration on Rocky 10.
- Add local RPM contract and negative tests; document unsigned upstream packages,
  asset naming, EL8 controller compatibility and existing check-mode limitations.

## v0.2.2 - 2026-10-27

- Add a human-readable manual Galaxy import recipe with protected token input,
  task polling, download-source correction, and actual installation checks.
- Explain documentation-only imports without creating a new release.
- Restart RustFS before client provisioning when the rendered service environment
  or unit changes, so bucket/user reconciliation uses the newly configured root
  credentials.

## v0.2.1

- Document the ordered release workflow: changelog, review, immutable SemVer
  tag, GitHub Release, Galaxy import, and installation verification.
- Include the Galaxy re-import and source-owner repair instructions in the
  next release archive.
- Include the retrospective v0.2.0 changelog entry in the next release archive.
- No RustFS runtime behavior changes.

## v0.2.0

- Adopt three-component semantic versioning for Galaxy publication.
- Publish the existing role and documentation from commit
  `30c9ba23d3cb6c07056e281c587f47534f35367a` without runtime changes.
- Verify both unpinned and version-pinned Galaxy installation of `tuxbull.rustfs`.

This entry was added after publication. The immutable `v0.2.0` tag predates
this changelog correction. Earlier two-component tags are retained below as
historical labels, not as Galaxy semantic versions.

## v0.11
- Documentation cleanup
- Prepare Releases

## v0.10

- Initial RustFS Ansible role release.
- Installs the RustFS server and official `rc` client.
- Manages the systemd service, buckets, and access users.
- Supports optional Nginx TLS termination with separate S3 and Console SNI
  virtual hosts.
- Tested on Rocky Linux 10 with installation, upgrade, bucket/user
  provisioning, HTTPS endpoints, and idempotent convergence.
