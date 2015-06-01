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
	"resources": {},
	"checksums": []
}
```

`name` and `version` are pretty self-explanatory.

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

> **NOTE**
> 
> Although `windows` is supported by Go, `pm` hasn't been tested on Windows, at all, and is not included
> in the above list, because the various paths used by `pm` need to be sorted out.
> 
> Also, `pm` has not been tested on dragonfly, freebsd, netbsd, openbsd, plan9, or solaris; only linux, 
> and darwin.