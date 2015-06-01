## Packaging pm

All you need to do is run:

        $ make clean package version=x.y.z

The `package` target in the Makefile, will create a `pm-bootstrap` binary
(which is just `pm` with a different name, and compiled for your local
machine), it will then compile `bin/pm` again, generate a metadata file from
the `metadata.json` template, and use `pm-bootstrap` to package things up.

After the `package` target is done, you will have
`pm-x.y.z-${GOOS}-${GOARCH}.tar.gz` in your current directory.

## Packaging pm for other systems

This requires that you have Go built, and installed, with cross-compilers.

On OS X, you can do this by running:

        $ brew install --with-cc-all go

On Linux and the BSDs, installing Go from source will give you all of the
cross-compilers.

Now to the good stuff. To package pm for another operating system and/or
architecture, you will need to set the `platform` and/or `arch` Makefile
variables, respectively.

For example, if you are on OS X, and you want to build and package pm for
64-bit Linux systems, all you need to run is:

        $ make clean package version=x.y.z platform=linux arch=amd64

And all will be right with the world.