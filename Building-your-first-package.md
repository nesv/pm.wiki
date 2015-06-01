# Before we start

One thing that must remain absolutely clear, is that `pm` is meant strictly as a tool to package your application. It does not, nor will it ever, build your application. For that, you should probably use a Makefile, or something very similar.

Now, while `pm` was written with [Go](http://golang.org) programs in mind, if you can produce a statically-linked binary if your programming language, with all of the necessary build tools at your disposal, then there is absolutely no reason why you should not be able to use `pm`.

> **NOTE**
> 
> I have not attempted to use `pm` to package dynamically-linked binaries, but I feel like this would
> be a bad idea, as they would not necessarily be transferrable between systems, even if it is the
> same operating system, or architecture.

While `pm` is not really ideal for interpreted languages, like Python, Ruby, or Node.js, there is nothing stopping you from packaging applications written in those languages (or any other interpreted language, for that matter). What you could do, is use `pm`'s `link` command to your advantage, and have it "install" a script that runs your application. But, that will be left as an exercise for you, dear reader.

With that out of the way, let's get into packaging up an application.

# Step 1: Getting everything you need into place

For the purpose of these examples, we are going to package up [nsq](http://nsq.io).

Let's create a directory to work in:

    $ mkdir -p pkgs/nsq
    $ cd pkgs/nsq

Download the latest release, and extract it:

    $ wget https://s3.amazonaws.com/bitly-downloads/nsq/nsq-0.3.5.darwin-amd64.go1.4.2.tar.gz
    $ tar zxf nsq-0.3.6.darwin-amd64.go1.4.2.tar.gz

In our current directory, we should have the following structure:

```
.
├── contrib
│   ├── nsqadmin.conf.example
│   ├── nsqd.conf.example
│   └── nsqlookupd.conf.example
├── nsq-0.3.5.darwin-amd64.go1.4.2
│   └── bin
│       ├── nsq_pubsub
│       ├── nsq_stat
│       ├── nsq_tail
│       ├── nsq_to_file
│       ├── nsq_to_http
│       ├── nsq_to_nsq
│       ├── nsqadmin
│       ├── nsqd
│       ├── nsqlookupd
│       └── to_nsq
└── nsq-0.3.5.darwin-amd64.go1.4.2.tar.gz
```

Note that the `contrib` directory, and all of the files in it, are not a part of the binary distribution of NSQ; they are just files put here to illustrate the use of the `resources` option in the `metadata.json` file, described below.

# Step 2: Writing a metadata file

To build a package with the `pm build` command, we need to create a `metadata.json` file:

```json
{
	"name": "nsq",
	"version": "0.3.5",
	"architecture": "amd64",
	"platform": "darwin",
	"description": "a realtime distributed messaging platform",
	"maintainer": "Nick Saika <nicksaika@gmail.com>",
	"source_url": "https://github.com/bitly/nsq",
	"binaries": [
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/nsq_pubsub",
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/nsq_stat",
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/nsq_tail",
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/nsq_to_file",
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/nsq_to_http",
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/nsq_to_nsq",
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/nsqadmin",
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/nsqd",
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/nsqlookupd",
		"nsq-0.3.5.darwin-amd64.go1.4.2/bin/to_nsq"
	],
	"resources": {
		"contrib": ["*.conf.example"]
	}
}
```

`name`, `version`, and `description` are pretty self-explanatory.

`architecture` is the CPU architecture the binaries in the package are intended for.

`platform` is the operating system the binaries are intended for. Since `pm` is written in Go, the following values are allowed for `platform` (with supported values for `architecture` in parentheses):

- darwin (amd64, 386)
- dragonfly (amd64, 386)
- freebsd (amd64, 386, arm)
- linux (amd64, 386, arm)
- netbsd (amd64, 386, arm)
- openbsd (amd64, 386)
- plan9 (amd64, 386)
- solaris (amd64)

`maintainer` should hold the name of the package maintainer.

`source_url` holds the URL to the sources of the application(s) in the package.

`binaries` is a list of paths to the binary files for the package, relative to the `metadata.json` file.

`resources` is a JSON object where each key is a directory, and the value is a list of globbing patterns. In the above example, all of the files that match `*.conf.json` in the `contrib` directory will be added to the package.

> **NOTE**
> 
> Although `windows` is supported by Go, `pm` hasn't been tested on Windows, at all, and is not included
> in the above list, because the various paths used by `pm` need to be sorted out.
> 
> Also, `pm` has not been tested on dragonfly, freebsd, netbsd, openbsd, plan9, or solaris; only linux, 
> and darwin.

# Step 3: Build!

All that you need to do now, is run `pm build`:

    $ pm build

If everything went well, `pm` will not print any information to the screen. If you look at the contents of your directory now, you should see `nsq-0.3.5-darwin-amd64.tar.gz`!

Should you want to specify the path to the `metadata.json` file - for whatever reason - you can do so with the `-m, --metadata` flag:

    $ pm build --metadata=/path/to/my-metadata.json

At this point, you can put your package on a networked filesystem (NFS, CIFS, etc.) or on an HTTP server, so it can be installed with the `pm install` command.