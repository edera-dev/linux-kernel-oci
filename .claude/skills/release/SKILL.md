---
name: release
description: Publish host and zone kernel images from edera-dev/linux-kernel-oci and pin them into Edera Protect. Use when asked to release, publish, rebuild or pin a kernel image, ship a kconfig or build environment change, or ship an NVIDIA driver bump.
---

# Releasing kernel images

You drive this procedure and the person approves. Run read-only commands yourself. Before any step marked "Ask the person to confirm before running this.", show the exact command and wait for a clear yes. Never start a step until the one above it is done. Move on only when a step's **Verify** line is true; otherwise go to [If a step fails](#if-a-step-fails). If the cause is not listed, stop and tell the person. Post evidence (run link, digest, PR) in the protect release tracking issue if one is open, or in the pin PR, after the person confirms.

This repo builds the host and zone kernel OCI images that Edera Protect pins. A kernel image is not released until protect pins it. Protect treats every kernel pin change, including the GPU and TPU zone kernel variants, as a high-risk change. Protect's release process is in [protect's RELEASE.md](https://github.com/edera-dev/protect/blob/main/RELEASE.md).

The commands need `gh`, `jq`, `curl`, `crane` and `cosign`, a clone of this repo at `~/src/linux-kernel-oci`, and a clone of edera-dev/protect at `~/src/protect`. If one is missing, tell the person rather than installing it. Dispatching `build.yml` needs write access (`gh api repos/edera-dev/linux-kernel-oci --jq .permissions.push` prints `true`). Merging to `main` needs one approving review from a code owner in `.github/CODEOWNERS`.

## Which checklist

| The person needs to ship | Do |
| --- | --- |
| A kernel source change (an Edera fix or a new upstream patch level) that is already on `edera/6.18-lts` in [edera-dev/linux](https://github.com/edera-dev/linux) | Checklist K, then P |
| A kconfig change in `configs/`, or a new build environment (toolchain) | Checklist C, then P |
| A new NVIDIA driver version | Checklist N, then P |

Kernel source changes are made in edera-dev/linux, not here. That repo's own automation rebases `edera/6.18-lts` onto upstream stable nightly. This procedure starts once the wanted commit is on that branch.

**Placeholders.** Substitute these exactly.

| Placeholder | Meaning | Example |
| --- | --- | --- |
| `<full-commit>` | The full 40-character `edera/6.18-lts` commit being built | `a87a3b97af0fcb68c10a84029a7650224a6f7e0b` |
| `<commit>` | Its first 12 characters | `a87a3b97af0f` |
| `<version>` | Kernel version from that commit's `Makefile` | `6.18.60` |
| `<image>` | One of `host-kernel`, `zone-kernel`, `zone-amdgpu-kernel`, `zone-tpu-kernel`, `zone-nvidiagpu-kernel` | `zone-tpu-kernel` |
| `<digest>` | An image digest, `sha256:` included | from K4 |
| `<driver>` | An NVIDIA driver version from `config.yaml` | `620.70.06` |
| `<run-id>` | A workflow run's number, from `gh run list` | `46371204547` |
| `<pr>` | A pull request number | `305` |
| `X.Y` | A protect release line | `1.13` |

## What gets built and published

`config.yaml` decides everything. Each entry under `branches` is a branch of edera-dev/linux; today only `6.18-lts` (ref `edera/6.18-lts`) is enabled. The build reads that branch's current commit and its `Makefile` version, downloads that exact commit, applies the kconfig fragments in `configs/<arch>/`, and builds one image per flavor and architecture. There is no patch series in this repo; Edera's kernel changes are commits on the branch. The only patch here is `patches-nvidia/`, applied to NVIDIA's open GPU kernel modules.

These are the images protect consumes, all under `ghcr.io/edera-dev/`.

| Image | Architectures | Protect pins it in |
| --- | --- | --- |
| `host-kernel` | x86_64, aarch64 | `images/Dockerfile.host-kernel` (tag plus digest) |
| `zone-kernel` | x86_64, aarch64 | `images/Dockerfile.zone` (tag plus digest) |
| `zone-nvidiagpu-kernel` | x86_64, aarch64, one image per driver in `local_tags` | `manifest` `REPO_ZONE_KERNEL_NVIDIA` (tag only) |
| `zone-amdgpu-kernel` | x86_64 | `manifest` `REPO_ZONE_KERNEL_AMD` (tag only) |
| `zone-tpu-kernel` | x86_64 | `manifest` `REPO_ZONE_KERNEL_TPU` (tag only) |

The build also publishes `zone-kvm-kernel`, `zone-tiny-kernel`, `host-dom0-kernel` and a `-sdk` image for every flavor. Protect does not pin those.

A build of `edera/6.18-lts` at `<version>`, commit `<commit>`, publishes these tags.

| Tag | Moves? |
| --- | --- |
| `<version>-g<commit>` | Only when a kconfig or build change republishes the same commit (see Checklist C) |
| `<version>`, `6.18`, `6.18-lts`, `latest` | Yes, to every new build |

NVIDIA images append the driver to every tag, for example `6.18.60-gaab8db4df0e4-nvidia-620.70.06` and `6.18.60-nvidia-620.70.06`.

The merge job signs every tag with cosign keyless signing (identity `https://github.com/edera-dev/linux-kernel-oci/.github/workflows/matrix.yml@refs/heads/main`) and attaches a CycloneDX SBOM attestation. Every kernel image carries `kernel/metadata`, which names the source repo, ref and full commit it was built from.

**What starts a publish.** Only `build.yml` (Kernel Build) publishes, and only in these three cases.

- The weekly cron, Mondays 00:00 UTC, with spec `new`. It builds only images whose tags are missing, which means "the branch moved since the last build".
- A merge to `main` that touches `configs/**`. This runs spec `rebuild` and republishes every flavor.
- A manual dispatch.

A new commit on `edera/6.18-lts`, a merged `config.yaml` change (including NVIDIA bumps) and a merged buildenv bump do not publish anything by themselves. Until someone dispatches a build, they wait for the next Monday.

Dispatching from a branch other than `main` publishes every tag with the branch name appended (for example `6.18-my_branch`), so it never touches the tags protect uses.

## Steps that cannot be undone

Each of these needs the person's confirmation before it runs.

| Step | What it does | Why it cannot be taken back |
| --- | --- | --- |
| K2, C3, N3 | Publishes from `main` | Moves `<version>`, `6.18` and `latest` for every consumer. Only another build moves them again. |
| Merging anything under `configs/**` | Republishes every flavor automatically | Overwrites even the `<version>-g<commit>` tag with a different kernel |
| P4 | Merges a pin into protect `main` | Every protect build and the next release take it |
| P6 backport | Puts the pin on `release/X.Y` | Auto-patch ships it to customers the next Tuesday |

## Checklist K: publish a new kernel build

- [ ] **K1 Find the commit to build and check whether it is already published.**

  ```bash
  git ls-remote https://github.com/edera-dev/linux refs/heads/edera/6.18-lts
  curl -fsSL https://raw.githubusercontent.com/edera-dev/linux/<full-commit>/Makefile | head -5
  crane ls ghcr.io/edera-dev/zone-kernel | grep -- "-g<commit>$"
  ```

  Verify: the first command prints the commit (record it as `<full-commit>` and its first 12 characters as `<commit>`), and the `Makefile` lines give `<version>` (`VERSION.PATCHLEVEL.SUBLEVEL`). If the last command prints `<version>-g<commit>`, that commit is already published, so skip to K4.
- [ ] **K2 Start the build.** Ask the person to confirm before running this.

  ```bash
  gh workflow run build.yml --repo edera-dev/linux-kernel-oci --ref main -f spec=new -f publish=true
  gh run list --repo edera-dev/linux-kernel-oci --workflow build.yml --limit 1
  ```

  Verify: a Kernel Build run with event `workflow_dispatch` is listed. Record its ID as `<run-id>`. Dispatch once; a second dispatch while one is waiting cancels the waiting one.
- [ ] **K3 Watch it** (about 45 minutes, up to 1 h 45 min).

  ```bash
  gh run watch <run-id> --repo edera-dev/linux-kernel-oci
  gh run view <run-id> --repo edera-dev/linux-kernel-oci --json jobs \
    --jq '[.jobs[] | select(.name | startswith("build / merge"))] | length'
  ```

  Verify: the run is green and the second command prints `10` for a full build (one merge per flavor and NVIDIA driver, from 17 build jobs). A narrower spec prints fewer. If it prints `0`, nothing was built, so see [If a step fails](#if-a-step-fails).
- [ ] **K4 Record the digests.** Run this for the images protect pins.

  ```bash
  for img in host-kernel zone-kernel zone-amdgpu-kernel zone-tpu-kernel; do
    echo "$img $(crane digest ghcr.io/edera-dev/$img:<version>-g<commit>) $(crane digest ghcr.io/edera-dev/$img:6.18)"
  done
  crane ls ghcr.io/edera-dev/zone-nvidiagpu-kernel | grep -- "^<version>-g<commit>-nvidia-"
  ```

  Verify: on each line the two digests are equal, so the `6.18` tag protect follows now points at this build. The last command lists one tag per driver in `config.yaml`; get each one's digest with `crane digest ghcr.io/edera-dev/zone-nvidiagpu-kernel:<version>-g<commit>-nvidia-<driver>`. Show the person the digests.
- [ ] **K5 Check provenance and signature** for every digest protect will pin. `crane export` downloads the whole image (the NVIDIA one is several hundred MB).

  ```bash
  crane export --platform linux/amd64 ghcr.io/edera-dev/<image>@<digest> - | tar -xOf - kernel/metadata
  gh api repos/edera-dev/linux/compare/edera/6.18-lts...<full-commit> --jq .status
  cosign verify ghcr.io/edera-dev/<image>@<digest> \
    --certificate-identity https://github.com/edera-dev/linux-kernel-oci/.github/workflows/matrix.yml@refs/heads/main \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com > /dev/null
  ```

  Verify: `KERNEL_SRC_REPO=https://github.com/edera-dev/linux`, `KERNEL_SRC_REF=edera/6.18-lts`, `KERNEL_SRC_COMMIT=<full-commit>`, `KERNEL_VERSION=<version>`, and `KERNEL_FLAVOR` matches the image. The compare prints `identical` or `behind`, which means the commit is on the branch. `cosign` reports the signature verified. The `-edera-zone` or `-edera-host` suffix in `KERNEL_UNAME_R` comes from kconfig, so it does not prove the Edera changes are present; the commit does.
- [ ] **K6 Go to Checklist P.**

## Checklist C: kconfig or build environment change

- [ ] **C1 Open the PR and check what the PR build covers.** `test.yml` builds only the `host`, `zone` and `zone-nvidiagpu` flavors, and does not publish. A change to `configs/<arch>/zone.config` also changes `zone-amdgpu`, `zone-tpu` and `zone-kvm`, because those flavors are `zone.config` plus their own fragment. If the change reaches a flavor outside the PR build, build it from the PR branch (this does not publish).

  ```bash
  gh workflow run build.yml --repo edera-dev/linux-kernel-oci --ref <your-branch> \
    -f spec='rebuild:flavor=zone-amdgpu,zone-tpu' -f publish=false
  ```

  Verify: the PR's Test Kernel Build and Lint checks are green (`gh pr checks <pr> --repo edera-dev/linux-kernel-oci`), and the branch run is green for every flavor the change reaches. The ruleset requires no status checks, so a red check will not stop the merge button; check them explicitly.
- [ ] **C2 Record the current digests**, to show the merge changed them. Use the K4 loop with `6.18` only.

  Verify: four digests are recorded.
- [ ] **C3 Merge.** A `configs/**` change starts a `rebuild` of everything on its own. A `Dockerfile` (buildenv pin) change does not; after merging it, dispatch a rebuild. Both the merge and the dispatch publish from `main`. Ask the person to confirm before running this.

  ```bash
  gh run list --repo edera-dev/linux-kernel-oci --workflow build.yml --event push --limit 1
  # buildenv change only:
  gh workflow run build.yml --repo edera-dev/linux-kernel-oci --ref main -f spec=rebuild -f publish=true
  ```

  Verify: a Kernel Build run started from the merge. Watch it as in K3.
- [ ] **C4 Check the new kernels carry the new config.** Run K4 and K5.

  Verify: every digest differs from C2, and `KERNEL_CONFIG` in the metadata differs from the previous build's. The commit is unchanged, so the `<version>-g<commit>` tag now points at a different image. Then go to Checklist P.

## Checklist N: NVIDIA driver bump

`refresh-nvidia.yml` checks NVIDIA's driver page every Monday at 14:00 UTC and opens or updates the PR `chore: bump NVIDIA driver versions` from branch `auto/refresh-nvidia`. It replaces versions in place, so each merge stops builds for the driver it replaced.

- [ ] **N1 Review the bot PR.**

  ```bash
  gh pr list --repo edera-dev/linux-kernel-oci --head auto/refresh-nvidia
  gh pr diff <pr> --repo edera-dev/linux-kernel-oci
  gh pr checks <pr> --repo edera-dev/linux-kernel-oci
  ```

  Verify: the diff changes only version numbers on the `local_tags` lines of `zone-nvidiagpu`, the comment labels are unchanged (the script finds lines by them), and every Test Kernel Build job for the new `<driver>` passed on x86_64 and aarch64. If the checks show "action required", a maintainer must approve the workflow runs on the PR page first.
- [ ] **N2 Get a code owner's approval and merge.** Ask the person to confirm before merging.

  Verify: `gh pr view <pr> --repo edera-dev/linux-kernel-oci --json state --jq .state` prints `MERGED`.
- [ ] **N3 Publish the new driver images.** The merge does not publish. Ask the person to confirm before running this.

  ```bash
  gh workflow run build.yml --repo edera-dev/linux-kernel-oci --ref main -f spec='new:flavor=zone-nvidiagpu' -f publish=true
  ```

  Verify: the run is green (watch it as in K3; it has one merge per new driver), and `crane ls ghcr.io/edera-dev/zone-nvidiagpu-kernel | grep -- '-nvidia-<driver>$'` lists `<version>-g<commit>-nvidia-<driver>` and `<version>-nvidia-<driver>`. Run K5 on the new digest, then go to Checklist P.

## Checklist P: pin the images in protect

Two bots in protect open the pin PRs. Neither waits for a publish, so after one they can be dispatched by hand.

| Bot | Schedule | PR | Changes |
| --- | --- | --- | --- |
| `digestabot.yml` | Daily 00:00 UTC | `chore(deps): update images digests (main)`, branch `update-digests-main` | Moves every `tag@sha256` pin, including `host-kernel:6.18` and `zone-kernel:6.18` and also Xen, KVM and other images, to what its tag points at now. Also updates the Nix hashes and `version` in `nix/packages/host-kernel.nix`. |
| `refresh-zone-kernel-variants.yml` | Daily 06:00 UTC | `chore: bump zone kernel variant tags`, branch `auto/refresh-zone-kernel-variants` | Moves the three `REPO_ZONE_KERNEL_*` tags in `manifest` to the newest published kernel in the same series (and, for NVIDIA, the newest driver at that kernel). Updates the digests and hashes in `nix/modules/services/registry-mirror.nix`. |

Changing kernel series (6.18 to a newer LTS) is a manual edit that neither bot makes, and it is not covered here.

- [ ] **P1 Get the digest PR.** Dispatching the bot force-pushes its PR. Ask the person to confirm before running this.

  ```bash
  gh workflow run digestabot.yml --repo edera-dev/protect --ref main
  gh pr list --repo edera-dev/protect --head update-digests-main
  gh pr diff <pr> --repo edera-dev/protect | grep -E '^\+.*(host-kernel|zone-kernel)'
  ```

  Verify: the `+` lines pin `host-kernel:6.18@<digest>` and `zone-kernel:6.18@<digest>` with the digests from K4, and `nix/packages/host-kernel.nix` has `version = "<version>"`.
- [ ] **P2 Get the variant PR.** Ask the person to confirm before dispatching.

  ```bash
  gh workflow run refresh-zone-kernel-variants.yml --repo edera-dev/protect --ref main
  gh pr list --repo edera-dev/protect --head auto/refresh-zone-kernel-variants
  gh pr diff <pr> --repo edera-dev/protect
  ```

  Verify: each new `digest` in `registry-mirror.nix` equals `crane digest` of the matching `REPO_ZONE_KERNEL_*` value in the PR's `manifest`. A PR that changes only `registry-mirror.nix` means a tag was republished at the same version; review it as a new kernel.
- [ ] **P3 Review each PR as a high-risk change.** Do all four for every kernel digest the PR changes.

  - run K5 on it;
  - list every other image the PR moves (digestabot often moves Xen and KVM in the same PR) and say so in the PR, because each one is high risk too;
  - for NVIDIA, check the driver did not change branch unexpectedly. The variant job prints `warning: driver moves backwards` when it picks an older driver (`gh run view <run-id> --repo edera-dev/protect --log | grep 'driver moves backwards'`);
  - comment the old and new kernel version and commit on the PR, so the high-risk list in the next protect release is readable.

  The PR comment is posted under the person's name. Ask the person to confirm before running this.

  Verify: every K5 check passed for every changed kernel digest, and the comment is posted.
- [ ] **P4 Approve and merge through the merge queue.** The queue runs the Xen and KVM e2e rigs and merges only when they pass. A human approves. Ask the person to confirm before running this.

  Verify: `gh pr view <pr> --repo edera-dev/protect --json state --jq .state` prints `MERGED`.
- [ ] **P5 Check the next nightly QA run.** It runs at 13:00 UTC on `main` and includes the scenario that boots the default zone kernel and checks it carries Edera's changes.

  ```bash
  gh run list --repo edera-dev/protect --workflow nightly-qa.yml --limit 1
  ```

  Verify: the first run after the merge is green. If it is red, tell the person to ask the Infra on-call whether the zone kernel scenario is among the failures before anything ships.
- [ ] **P6 Release branches.** A new minor takes the pins on `main` when its branch is cut. Do not backport a kernel pin to `release/X.Y` unless a fix needs it; if one does, comment `cherry-pick to release/X.Y` on the merged pin PR and follow protect's patch release process. Ask the person to confirm before posting the comment.

  Before any protect release build on a line, check the variant tags still point at what was reviewed.

  ```bash
  git -C ~/src/protect fetch origin
  git -C ~/src/protect show origin/release/X.Y:manifest | grep REPO_ZONE_KERNEL
  git -C ~/src/protect show origin/release/X.Y:nix/modules/services/registry-mirror.nix | grep -A2 'zone-.*-kernel:\${' | grep digest
  crane digest <each REPO_ZONE_KERNEL_* value>
  ```

  Verify: each `crane digest` equals one of the `registry-mirror.nix` digests. If not, the tag moved after review, and the release build would ship the unreviewed image. Stop and tell the person to raise it in #engineering.

## Known hazard, a kernel without Edera's changes

A zone kernel variant image was once published without Edera's kernel changes. Zones booting it panicked, and the fix was a corrected image and a new digest pin in protect.

These are the safeguards today.

- **In this repo.** The kernel source is one commit of edera-dev/linux, and `kernel/metadata` records which. The build fails if a zone image's addons exceed 50 MB (host 400 MB) and checks the `zone-tiny` config against its required and forbidden lists. Nothing boots an image or checks that a published image contains Edera's changes, and the PR build skips every flavor except `host`, `zone` and `zone-nvidiagpu`.
- **In protect.** The nightly QA bot boots the default zone kernel from `main` and checks its release string and kernel symbols that only Edera's changes add. It does not check the variants. One nightly SPIRE scenario boots the AMD variant. Nothing in protect's automation boots the NVIDIA or TPU variants. All of these run after the pin has merged.

So K5 and P3 are the only checks that run before a variant reaches a release. Do not skip them.

## If a step fails

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| The run finishes in a minute or two with no build or merge jobs | Spec `new` found every tag already published, because the branch has not moved or the change needed `rebuild` | Re-check K1. For a config or buildenv change, use spec `rebuild`. |
| The run stays queued, or shows as cancelled before starting | Another publishing run holds the shared publish lock; GitHub keeps one waiting run and cancels older waiting ones | Wait for the running one to finish, then check the latest run. Do not dispatch again. |
| A build job fails with "squashfs is >50MB" or ">400MB" | The config adds too much to a zone or host image | Fix the fragment. Do not raise the limit to get a release out. |
| A build job fails with `verify-config: FAIL` | A `zone-tiny` symbol did not resolve as its lists require | Fix `configs/x86_64/zone-tiny.*`. |
| A `zone-nvidiagpu` job fails to compile | The driver does not build against this kernel | Do not merge the driver bump. Tell the person to ask a code owner. |
| A build job fails fetching the source archive, firmware or NVIDIA modules | Network or GitHub error | `gh run rerun <run-id> --failed --repo edera-dev/linux-kernel-oci` (a `main` rerun publishes; confirm first) |
| A merge job fails with "no digests found" | A build job for that flavor failed | `gh run rerun <run-id> --failed --repo edera-dev/linux-kernel-oci` (confirm first). If the build job fails again, fix its cause first. |
| K4 finds no `<version>-g<commit>` tag after a green run | The run had `publish=false`, or ran from a branch (tags end in the branch name) | Dispatch from `main` with `publish=true` (confirm first). |
| K5 metadata names another repo or ref, or the compare prints `diverged` or `ahead` | The image was not built from the Edera branch tip | Do not pin it. Tell the person to raise it in #engineering. If protect already pins it, see the last row. |
| `cosign verify` finds no matching signature | Built from a branch (identity ends in that branch's ref), or an old cosign that cannot read the newer signature format | Do not pin a branch build. Ask the person to update cosign and retry. |
| A bot PR's checks say "action required" | The workflow runs need approval | A maintainer approves the runs on the PR page. |
| P6 digests differ | The variant tag was republished after review | Stop. The release must not build until the new image is reviewed (P2, P3). |
| Zones panic on a newly pinned kernel, or the nightly zone kernel scenario fails | Bad kernel image | For `host-kernel` or `zone-kernel`, open a revert of the protect pin PR. For a variant, the tag must point at a good image again, so fix and republish here (Checklist C or K), then take the new digest through P2. Treat it as an incident if a release shipped it. Confirm each action with the person. |

## Reference

| Workflow | Started by | What it does | Typical time |
| --- | --- | --- | --- |
| [Kernel Build](https://github.com/edera-dev/linux-kernel-oci/actions/workflows/build.yml) (`build.yml`) | Mondays 00:00 UTC (`new`), merges touching `configs/**` (`rebuild`), dispatch | Builds, signs, attests and publishes images through `matrix.yml` | 42 to 47 min, up to 1 h 45 min; 1 to 2 min when nothing is new |
| Build Kernel Matrix (`matrix.yml`) | Called by `build.yml` and `test.yml` only | Generates the matrix, builds each flavor and architecture, merges and signs | Part of its caller |
| [Test Kernel Build](https://github.com/edera-dev/linux-kernel-oci/actions/workflows/test.yml) (`test.yml`) | Every PR, and pushes to `main` that do not touch `configs/**` | Builds `host`, `zone` and `zone-nvidiagpu` without publishing | 38 to 69 min |
| [Lint](https://github.com/edera-dev/linux-kernel-oci/actions/workflows/lint.yml) (`lint.yml`) | Every PR and push to `main` | `shfmt`, `black` and `shellcheck` | Under 1 min |
| [Build Environment Image](https://github.com/edera-dev/linux-kernel-oci/actions/workflows/buildenv.yml) (`buildenv.yml`) | 1st and 15th of each month, pushes changing `Dockerfile.buildenv`, dispatch | Publishes `kernel-buildenv`, the toolchain image | 2 to 6 min |
| [Buildenv Package Diff](https://github.com/edera-dev/linux-kernel-oci/actions/workflows/buildenv-diff.yml) (`buildenv-diff.yml`) | PRs changing `Dockerfile` | Posts the package changes between the old and new buildenv | Under 1 min |
| [Image digest update](https://github.com/edera-dev/linux-kernel-oci/actions/workflows/digestabot.yml) (`digestabot.yml`) | Daily 00:00 UTC | Opens a PR moving the buildenv and other `Dockerfile*` digest pins | Under 1 min |
| [Update NVIDIA driver versions](https://github.com/edera-dev/linux-kernel-oci/actions/workflows/refresh-nvidia.yml) (`refresh-nvidia.yml`) | Mondays 14:00 UTC, dispatch | Opens a PR bumping `local_tags` in `config.yaml` | Under 1 min |
| [PR review](https://github.com/edera-dev/linux-kernel-oci/actions/workflows/pr-review.yml) (`pr-review.yml`) | PRs to `main` | Advisory review comments; never blocks a merge | Under 1 min |
| [Image digest update](https://github.com/edera-dev/protect/actions/workflows/digestabot.yml) (protect) | Daily 00:00 UTC, dispatch | Opens the host and zone kernel pin PR (P1) | 1 to 3 min |
| [Update zone kernel variant tags](https://github.com/edera-dev/protect/actions/workflows/refresh-zone-kernel-variants.yml) (protect) | Daily 06:00 UTC, dispatch | Opens the variant pin PR (P2) | 1 to 2 min |

| To find | Look in |
| --- | --- |
| Which branches, flavors, architectures and NVIDIA drivers build | `config.yaml` |
| Kconfig fragments | `configs/<arch>/`, explained in `configs/README.md` |
| Tag and matrix logic | `hack/build/matrix.py` and `hack/build/generate-matrix.py` |
| Kernel source and its automation | [edera-dev/linux](https://github.com/edera-dev/linux), branch `edera/6.18-lts` |
| Protect's kernel pins | `images/Dockerfile.host-kernel`, `images/Dockerfile.zone`, `manifest` and `nix/modules/services/registry-mirror.nix` in protect |
| How protect picks variant tags | `hack/ci/published_tags.py` in protect |
| The protect release process | [protect RELEASE.md](https://github.com/edera-dev/protect/blob/main/RELEASE.md) |
