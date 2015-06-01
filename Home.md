Welcome to the pm wiki!

## Table of contents

- [Building your first package](Building your first package)
- [Installing packages](Installing packages)
- [Listing packages](Listing packages)
- [Package hosting](Package hosting)
- [Packaging pm with pm](Packaging pm with pm)

## Overview

`pm` aims to be a very simple way for you to package your statically-linked, binaries so that they can be installed on systems with as little overhead as possible. `pm` does not require fancy repository files (like apt, or yum do), and it does not maintain "known" state on your local system. Every time you run `pm`, it scans the directories it is pointed to, and figures out what to do from there.

Additionally, `pm` does not have a configuration file! 

By default, `pm` uses the following directories:

- `/usr/local/var/pm/cache` is the `CACHE_DIR`, where `pm` caches fetched packages. You can change the location of the `CACHE_DIR` with the `-C` flag.
- `/usr/local/lib` is the `BASE_DIR`, where `pm` unpacks downloaded packages to. This directory is changeable with the `-D` flag.
- `/usr/local/bin` is referred to as your `BIN_DIR`, and is set with the `-B` flag; this is where `pm` creates symbolic links to binaries in the packages in `BASE_DIR`.

## Command-line help

One thing that should never stand between you and the documentation for a command is network access. All of `pm`'s commands are documented, and the documentation/help messages for each command can be viewed with:

    $ pm help COMMAND

Here is an example:

```
$ pm help install
When a package URL is provided, the install command will fetch the remote
package (unless the URL starts with "file://"), cache it, then extract the
archive to $BASE_DIR/$NAME-$VERSION.

After the package has been retrieved, and unpacked, the install command will
create symbolic links in $BIN_DIR that point to the binaries provided in the
package.

Calling "pm install ..." is equivalent to running the following commands:

    $ pm fetch <url>...
    $ pm unpack <package>
    $ pm link <package>

where <package> is of the format "name-version" (e.g. "foo-1.0.0").

Usage:
  pm install [url|path] [flags]
Flags:
  -h, --help=false: help for install

Global Flags:
  -D, --base-dir="/usr/local/lib": Base working directory
  -B, --bin-dir="/usr/local/bin": Directory where symlinks will be created for installed packages
  -C, --cache-dir="/usr/local/var/pm/cache": Location where pm will cache downloaded packages
  -v, --verbose=false: Print more output
```