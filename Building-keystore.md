Information on how to build a binary combining the ARM Trusted Firmware and the Trusty secure OS
with the keystore TA.

# Building keystore with OpenEmbedded/Yocto Project Tools
You can find example recipes for building keystore and keystore-tools [here](https://github.com/madisongh/test-distro/tree/master/layers/meta-testdistro/recipes-bsp/trusty). There is also a recipe for combining keystore and ATF into a TOS image for flashing onto a Jetson device.

See [here](https://github.com/madisongh/meta-tegra/recipes-bsp/arm-trusted-firmware) for a recipe for
building the ARM Trusted Firmware from L4T sources.

# Building keystore manually
The Trusty build instructions in the `atf_and_trusty_README.txt` file, in the `trusty_src.tbz2` package
included in the [L4T public sources tarball](https://developer.nvidia.com/embedded/dlc/r32-3-1_Release_v1.0/Sources/T186/public_sources.tbz2) can also be used for keystore.  Note that you will need
both a 64-bit and a 32-bit toolchain, as the version of Trusty included in L4T runs 32-bit applications.