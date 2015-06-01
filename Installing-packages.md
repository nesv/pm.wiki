`pm` version 0.1.0 supports installing (and fetching) packages from:

- a local filesystem
- HTTP(S)

It is important to note that the `install` command is equivalent to the following commands:

    $ pm fetch [http://]path/to/package-0.1.0-linux-amd64.tar.gz
    $ pm unpack package-0.1.0
    $ pm link package-0.1.0

To install a package from a local filesystem, run:

    $ pm install /path/to/app-1.0.0-linux-amd64.tar.gz
    
    - or -
    
    $ pm install file://path/to/app-1.0.0-linux-amd64.tar.gz

To install a package from an HTTP, or HTTPS server, run:

    $ pm install https://my-pm-package-host.example.com/a/app-1.0.0-linux-amd64.tar.gz

More URL schemes will be supported in the future, but they will only be added on an as-needed, or as-requested basis.