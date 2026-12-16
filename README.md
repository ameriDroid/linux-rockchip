# Mainline test kernel: RK3588 eMMC HS400 fix

Builds the latest mainline (torvalds/linux master) for arm64 with the patches in
`patches/` applied, and uploads the linux-image/linux-headers .debs as a workflow
artifact. Nothing is published to the apt repo.

Install on a test board with `sudo apt install ./linux-image-*.deb`.

Context: https://github.com/ameriDroid/images/issues/9
