# Releasing kernel images

This repo builds the host and zone kernel images that Edera Protect pins. The kernel source is one commit of the `edera/6.18-lts` branch in [edera-dev/linux](https://github.com/edera-dev/linux). Edera's kernel changes are commits on that branch, not patches here. `config.yaml` lists the branches, flavors, architectures and NVIDIA drivers to build, and `configs/` holds the kconfig fragments.

Only the Kernel Build workflow (`build.yml`) publishes. It runs every Monday at 00:00 UTC and builds anything not yet published. A merge that changes `configs/**` rebuilds and republishes every flavor. Anyone with write access can also dispatch it. A new kernel commit, an NVIDIA driver bump or a build environment bump publishes nothing on its own until the next Monday or a dispatch.

Each build publishes images such as `ghcr.io/edera-dev/zone-kernel` with an exact tag (`<version>-g<commit>`) and moving tags (`6.18`, `<version>`, `latest`). Images are signed with cosign, carry an SBOM, and include `kernel/metadata` naming the source commit. A dispatch from a branch other than `main` publishes tags with the branch name appended, so it never touches what Protect uses.

## How it reaches Edera Protect

A kernel image is not released until Protect pins it. Two Protect bots open the pin PRs daily. The image digest bot pins `host-kernel:6.18` and `zone-kernel:6.18` by digest. The zone kernel variant bot moves the NVIDIA, AMD GPU and TPU variant tags in Protect's `manifest`. Every kernel pin change, including the variants, is a high-risk change in Protect. The merge queue runs the Xen and KVM e2e rigs, and the nightly QA run boots the default zone kernel after merge.

## Decisions a person makes

- Whether a kernel commit, kconfig change or driver bump is ready to publish from `main`. Publishing moves `6.18` and `latest` for every consumer, and only another build moves them back.
- Whether a kconfig change has been built for every flavor it reaches. The PR build only covers `host`, `zone` and `zone-nvidiagpu`, and the branch protection does not require green checks.
- Whether each pin PR is acceptable. Check the image was built from the Edera branch and is signed, and note any Xen or KVM pin the same PR moves.
- Whether to backport a kernel pin to a Protect release branch. Only when a fix needs it. The next Tuesday patch ships it.

No check boots a variant kernel before its pin merges. One variant was once published without Edera's kernel changes and zones panicked, so the provenance check on each pinned digest matters.

## Common failures

| Symptom | What to do |
| --- | --- |
| The build finishes in a minute or two and builds nothing | Nothing new was found. A config or build environment change needs a `rebuild`, not `new`. |
| The build stays queued or is cancelled before starting | Another publish holds the lock. Wait for it. Do not dispatch again. |
| A `zone-nvidiagpu` job fails to compile | The driver does not build against this kernel. Do not merge the driver bump. |
| Image metadata names the wrong repo or ref, or `cosign verify` fails | Do not pin it. Raise it in #engineering. |
| Zones panic on a newly pinned kernel | Revert the Protect pin for host or zone kernels. For a variant, republish a good image here and pin the new digest. |

To run a release step by step, ask Claude to use the `release` skill in this repository (`.claude/skills/release/SKILL.md`).
