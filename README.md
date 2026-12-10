# usagi &nbsp; [![bluebuild build badge](https://github.com/fuwaflow/usagi/actions/workflows/build.yml/badge.svg)](https://github.com/fuwaflow/usagi/actions/workflows/build.yml)

a fedora atomic image with pantheon and batteries included

made with [BlueBuild](https://blue-build.org/) 

thanks to https://github.com/garaevdi/prosto/

## current bugs
- ~~screen recording portal non functional~~ fixed as of 10 July 2026
- ~~some icons (symbolics?) are missing and idk why~~ fixed as of 10 July 2026
- trying to switch desktops with super left right switches ttys but only sometimes idk what causes it, as of 10 july this is still an issue
- wingpanel and the dock take a few seconds to show up, still an issue as of 10 July 2026

## recent changes
- bumped the base image to Fedora 45 (from 44) as of 10 December 2026
- added `io.elementary.initial-setup` (new user setup wizard) as of 10 July 2026 — packaged and merged into garaevdi's pantheon-rpm copr

## Installation

> [!WARNING]  
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

To rebase an existing atomic Fedora installation to the latest build:

- First rebase to the unsigned image, to get the proper signing keys and policies installed:
  ```
  rpm-ostree rebase ostree-unverified-registry:ghcr.io/fuwaflow/usagi:latest
  ```
- Reboot to complete the rebase:
  ```
  systemctl reboot
  ```
- Then rebase to the signed image, like so:
  ```
  rpm-ostree rebase ostree-image-signed:docker://ghcr.io/fuwaflow/usagi:latest
  ```
- Reboot again to complete the installation
  ```
  systemctl reboot
  ```

The `latest` tag automatically points to the latest build, which always uses the Fedora version specified in `recipe.yml`.

> [!NOTE]
> **Fedora 45:** as of 10 December 2026, `latest` tracks Fedora 45 (previously 44). Installations following `latest` will move to Fedora 45 on their next upgrade, crossing a major Fedora version in the process — no extra rebase step is needed if you already track `latest`, but please be aware of the jump. To stay on Fedora 44 instead, rebase to the `latest-44` tag (for Asahi, use `ghcr.io/fuwaflow/usagi-asahi:latest-44`):
>
> ```
> rpm-ostree rebase ostree-image-signed:docker://ghcr.io/fuwaflow/usagi:latest-44
> ```

## ISO

If build on Fedora Atomic, you can generate an offline ISO with the instructions available [here](https://blue-build.org/how-to/generate-iso/#_top). These ISOs cannot unfortunately be distributed on GitHub for free due to large sizes, so for public projects something else has to be used for hosting.

`sudo bluebuild generate-iso --iso-name usagi.iso image ghcr.io/fuwaflow/usagi:latest` 

## Verification

These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running the following command:

```bash
cosign verify --key cosign.pub ghcr.io/fuwaflow/usagi
```