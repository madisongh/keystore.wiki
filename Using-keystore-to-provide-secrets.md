# Preparing the trusted application

Start by forking this repository and changing the header files in
`app/keystore/include/app/keystore`:
* `uuids.h` - generate a new UUID for your version of the application.
* `vectors.h` - generate new 16-byte sequences for the FV and IV.

Make any other changes to the application you may need - more or
fewer secrets, different purposes, etc.  Make corresponding changes
to the sources in the `tools` directory.

# Generating the keyblob

Use the `eksgen` tool from the `tools` directory to create the keyblob with your
secrets encrypted:

    $ eksgen --keyfile <pathname> [-o <filename>] <passhphrase1> [<passphrase2>]

The pathname for the `--keyfile` option is for the file containing the KEK2 key that you programmed into your Jetson.  You can specify the name of the output file with the `-o` option.  If omitted, the file `eks.img` is written. The two passphrases can contain any characters and can be arbitrarily long, as long as the combined
lengths do not exceed 2KiB, minus a few bytes of overhead.

# Retrieving the secrets from keystore

The `keystoretool` program in the `tools` directory retrieves secrets from the keystore.  (It is meant to 
built for the target system.)

    $ keystoretool -p

returns the "dm-crypt" passphrase.

    $ keystoretool -f

returns the "file" passphrase.

    $ keystoretool -b

just signals to the keystore TA that booting has progressed far enough that access to the dm-crypt passphrase should be disabled (if it hasn't already been retrieved).

Note that the keystore does not return the secrets exactly as entered via `eksgen`, but instead
creates a SHA-256 hash of the original plaintext with a 16-byte unique device ID. 

# Using the keystore for dm-crypt/LUKS

If you want to encrypt your rootfs partition, you can add the commands for extracting the passphrase and
unlocking the rootfs to your initrd (assuming you're using cboot as your bootloader).  See [here](https://github.com/madisongh/test-distro/tree/master/layers/meta-testdistro/recipes-core/initrdscripts) for an example implementation.