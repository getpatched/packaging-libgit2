# GetPatched libgit2 recipe

This repository contains public recipes for backporting selected libgit2 fixes to Ubuntu 20.04 Focal and Ubuntu 22.04 Jammy. Each target pins an Ubuntu public source package and records its patches, tests, and licensing evidence.

Package CI tests the target distribution and architecture in Linux containers. The containers share the runner kernel. This recipe has no kernel-specific test matrix. [GetPatched support scope](https://github.com/getpatched/platform/blob/main/docs/project-policies.md#support-scope)

[Package manifest](package-manifest.json) · [Patch metadata](patches/metadata.json)

## Supported targets

| Distribution | Architecture | Source version | Candidate version | Status |
| --- | --- | --- | --- | --- |
| Ubuntu 20.04 Focal | amd64 | `0.28.4+dfsg.1-2ubuntu0.1` | `0.28.4+dfsg.1-2ubuntu0.1+getpatched1` | [Public, signed APT install and source retrieval verified](https://github.com/getpatched/platform/actions/runs/48944823633) |
| Ubuntu 22.04 Jammy | amd64 | `1.1.0+dfsg.1-4.1ubuntu0.1` | `1.1.0+dfsg.1-4.1ubuntu0.1+getpatched1` | [Public, signed APT install and source retrieval verified](https://github.com/getpatched/platform/actions/runs/48944829721) |

The configured architecture is amd64. Both recipes use the public Ubuntu archive. Ubuntu Pro and ESM compatibility is outside the documented scope.

The [Focal target](targets/ubuntu/focal-amd64.json) and the [Jammy target on its maintained branch](https://github.com/getpatched/packaging-libgit2/blob/getpatched/jammy/targets/ubuntu/jammy-amd64.json) pin the source descriptor and archives by SHA-256. The signed Ubuntu source index authenticates the checksums. Individual `.dsc` uploader signatures have not been separately verified.

## Backports

- **CVE-2026-53584:** rejects submodule paths that traverse outside the repository. The patch validates paths during enumeration, lookup/reload, and configuration loading.
- **CVE-2026-53585:** limits declared object sizes while unpacking untrusted pack data. The limit is checked before applying a pack delta; ordinary binary patch application remains independent of the pack limit.
- **CVE-2026-53586:** passes the current redirected server URL to the credentials callback so applications can make the credential decision for the actual endpoint.

Each patch is scoped to its pinned target and records its upstream commit and CVE in DEP-3 metadata. The target recipes link the associated regression checks. CVE-2026-53587 is excluded from Focal because the audited implementation does not contain the affected object-format code.

The package version appends `+getpatched1` to the Ubuntu version. Additional patches on the same source increment the GetPatched serial; a different distro source version requires a separately pinned target and fresh verification.

## Verification and release

[Package CI](https://github.com/getpatched/packaging-libgit2/actions/workflows/package-ci.yml) builds every configured target in the exact commit pushed to `main`, `getpatched/focal`, and `getpatched/jammy`. The workflow verifies installation through a temporary signed APT repository, runs the configured installed checks, and retains build inputs and paired scan evidence. Release verification and publication use the separate Platform workflow.

The [Jammy verification request](requests/ubuntu-jammy-amd64.json) pins a successful [Package CI run](https://github.com/getpatched/packaging-libgit2/actions/runs/49010709220) on `getpatched/jammy`. Platform reads requests from this repository's default branch. The `verify` operation asks for a fresh independent build and cannot stage or publish packages. For a new request, use the exact target ID as the filename and update the version, commit and CI attempt together in a reviewed pull request.

The Platform release workflow requires baseline and patched regression evidence, paired scans, and a clean signed APT client check. Both published versions use the immediate-public policy. See the [public APT guide](https://github.com/getpatched/platform/blob/main/docs/public-apt.md) for supported binary names, installation, and source retrieval.

## Licensing

The MIT license in `LICENSE` covers only GetPatched-authored recipe metadata, tests, and documentation. libgit2 and the adapted security patches retain upstream copyright and GPL licensing with the libgit2 linking exception, recorded in `LICENSES/upstream-COPYING`; Ubuntu packaging notices are preserved in `LICENSES/ubuntu-source-copyright`. Binary and source releases must preserve all upstream and distro license notices.

[![advertisement](https://ads.servead.net/i/e5651fc6-4acd-4255-884b-4a95af03d376.svg)](https://ads.servead.net/c/e5651fc6-4acd-4255-884b-4a95af03d376)
