# Releases and Docker images

Files in this directory record individual releases. Historical release notes
do not imply that matching Docker Hub images were published. Check the
[GitHub release](https://github.com/emorgan33/worldforge/releases) and its
**Release Docker image** workflow before choosing an image version.

## Image naming

| Reference | Meaning |
| --- | --- |
| `emorgan33/worldforge:X.Y.Z` | GitHub release tag `vX.Y.Z` |
| `emorgan33/worldforge:X.Y.Z-rc.1` | Example prerelease tag `vX.Y.Z-rc.1`; does not advance `latest` |
| `emorgan33/worldforge:sha-<full-commit>` | Full source commit reference |
| `emorgan33/worldforge:latest` | GitHub's current stable release, excluding prerelease-suffixed versions |
| `emorgan33/worldforge@sha256:...` | Exact registry digest recorded after publication |

`X.Y.Z`, `<full-commit>`, and `sha256:...` are placeholders, not published
versions. New releases from the multi-platform workflow publish `linux/amd64`
and `linux/arm64` under the same version and SHA tags; historical releases may
be AMD64-only. Docker selects the host platform, and the multi-platform index
digest is the portable pin across architectures. Version tags must never be
moved or reused for a different commit; use a new patch release.

## Maintainer release checklist

1. Finish CI and review for the release commit. Include
   `docs/releases/vX.Y.Z.md` with user-visible changes, migrations, configuration
   changes, any backfills, limitations, and upgrade/rollback instructions.
   Do not rewrite old release notes to attribute new packaging to old code.
2. Ensure Docker Hub repository `emorgan33/worldforge` is public and GitHub
   secrets `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` grant write access. Keep
   credentials outside the repository and release notes.
3. Create tag `vX.Y.Z` at the reviewed commit. Publish its GitHub release using
   the matching Markdown notes. Mark prereleases appropriately. A draft or
   tag push alone does not publish an image.
4. Watch `.github/workflows/docker-publish.yml` complete. It builds and
   verifies both platforms natively, scans vulnerabilities and gates fixable
   HIGH/CRITICAL findings, smoke-tests fresh isolated storage, publishes the
   verified child images, and creates the version and full-SHA tags only when
   both resolve to the same validated multi-platform index. A platform push may
   publish an OCI index that wraps the platform manifest with build
   attestations; the workflow records the platform manifest digest that the
   release index references, so the first attempt is verifiable without a
   rerun. Existing same-content tags are no-ops; conflicting tags fail closed.
   `latest` and release-note updates are separate finalization steps.
5. After both published children pass re-verification, the workflow updates the
   release notes with an idempotent image section and, only when this is
   GitHub's current stable release with a stable version tag, advances `latest`
   to the same validated index. Verify the version/index digest in the release
   notes and perform a clean-machine `docker pull emorgan33/worldforge:X.Y.Z`,
   followed by the pull-only Compose install in the
   [deployment guide](../deployment-configuration.md). Require a healthy
   container and `/login` response before declaring delivery complete.
6. Publish the reviewed tracked wiki pages after merge using
   [Wiki Maintenance](../../wiki/Wiki-Maintenance.md). Keep the README, operator
   instructions, and any advertised architecture support synchronized.

Version and full-SHA tags are references to one multi-platform index; neither
may point at a single architecture. A partially completed publication is
recovered by rerunning the unchanged release: matching tags are left untouched,
only missing tags are created, and any conflicting reference fails closed.
Staging images and indexes are run-scoped and are not operator release tags.

Published children are re-pulled and re-verified on both platforms before
`latest` or release notes are updated. If a post-publication step fails, the
version and SHA tags may already exist; rerun the unchanged release to
revalidate them and finish finalization. Release notes use a marked image block
that is replaced in place, and `latest` is rechecked against GitHub's current
stable release immediately before advancing.

Promotion of an existing prerelease and retries reuse an already-published
version only after the release preflight resolves the complete multi-platform
index, verifies every fetched index, child manifest, and config blob against its
claimed SHA-256 digest, and confirms one unambiguous `linux/amd64` and
`linux/arm64` child, each with the release commit's revision label. Only a
definite version-not-found permits a new build; single-platform historical
versions, mismatched revisions, malformed registries, and
authentication/rate-limit/server errors fail closed. A failure can leave the
version pushed but notes or `latest` not updated. Investigate the failed step
and rerun the unchanged release; verify the final digest. Do not retag a
different commit to repair a failed release.

Verify each real registry publication/pull; local builds and packaging CI are
not substitutes for that release evidence. The `0.4.4` publication was verified
as **AMD64-only**. The `0.4.5` multi-platform publication was verified by its
**Release Docker image** workflow: index
`sha256:4c0aa39b000626d87d77c8e35ac95fe79a3e34259a8c5f10907b98eceabf0f74`,
`linux/amd64` child
`sha256:a589fbfeeeaad33a87f88bf4e075fe84d2c165166162270c460049bf0b463a0e`,
and `linux/arm64` child
`sha256:d40a154145e28d3035bb3d93c8f03d3230a8483656863f750d945727998f7efe`.
The `0.4.5` publication was verified by its workflow, including a clean
pull-only install that passed login and account setup. The `0.4.6` image
publication was blocked by a fixable HIGH dependency finding, and `0.4.7`
failed its publish step on a non-native image-ID check; neither version
published an image. [v0.4.8](v0.4.8.md) and [v0.4.9](v0.4.9.md) published only
after reruns of the recorded-digest failure described above; `0.4.9` is the
verified multi-platform release (`sha256:8fefc0d9…`) that those reruns
finalized. [v0.4.10](v0.4.10.md) is the first release to publish with the
corrected step, so check its workflow before relying on an image.
[v0.4.11](v0.4.11.md) publishes the interface themes, the D&D character-sheet
layout, and the admin build label.

The `0.4.11` publication was verified by its **Release Docker image** workflow
and by inspecting the registry: the version tag, full-SHA tag, and `latest` all
resolve to the multi-platform index
`sha256:7f6cbb26213a31281783063defdc401c17b8a609ef78f03d0f7df8d0ac3c3e1d`,
with `linux/amd64` child
`sha256:600c76ea6343a5efcddc214c86a1776866805200430073af565367b71c4d7d6d`
and `linux/arm64` child
`sha256:14b6a4160217889fb9efa20205f07a12ad460c64da67eb22b5291e0d561824d9`.
The workflow appended that image section to the GitHub release after
re-verifying both published children.

[v0.4.12](v0.4.12.md) publishes shared player maps, What's new, bookmarks, the
player notebook, the security-hardening pass, pnpm 11.29.0, and the sidebar
World contents fix. Its **Release Docker image** workflow succeeded, and the
registry confirms that `0.4.12`, its full-SHA tag, and `latest` resolve to the
multi-platform index
`sha256:e5e6b72d49fd9ca0e7ac439aebb9798b56fea41fbb8224897dfae542ab64d221`,
with `linux/amd64` child
`sha256:82db6fbf48eb5035f39e8e6b1cac01936bd825b8a57bf4de43f198d5819b9ad3`
and `linux/arm64` child
`sha256:d46186610654f05cf5c4d40db8ea5409d3552b1c3bffe0cfeae5db3c0b1d9783`.
The workflow appended that image section to the GitHub release after
re-verifying both children. A fresh Trivy 0.76.2 scan of the release image
reports 0 fixable findings; residual unfixed findings are recorded in
`docs/security-scan-triage.md`.

[v0.4.13](v0.4.13.md) moves World contents out of the workspace rail into a
contextual, pinnable explorer with a focus-managed mobile drawer and a
keyboard-accessible template picker. It contains no migrations or configuration
changes and leaves reader navigation untouched. Its **Release Docker image**
workflow failed the fixable HIGH/CRITICAL gate before publishing, so no image
version or digest should be attributed to it.

[v0.4.14](v0.4.14.md) is the packaging-only correction: the image installs the
Debian security `libzstd1` fix for CVE-2026-124851, restoring a passing scan
gate. It carries the v0.4.13 application changes. Check the v0.4.14 **Release
Docker image** workflow and its release-note image block before relying on a
published image version.

[v0.4.15](v0.4.15.md) refreshes pnpm and scoped dependencies, including the
HTML parser chain, to address the scheduled container scan failure. No schema
or configuration changes are introduced. Check the GitHub release workflow and
recorded image digest before relying on a published image version.
