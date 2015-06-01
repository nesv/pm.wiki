One of the goals of `pm`, is to provide a flexible way for you to host your `pm`-created packages. The way this is done, is that `pm` requires absolutely no knowledge of a package manifest, or a special repository structure; it's not like apt, yum, pacman, etc. All you really need to serve your packages is a network filesystem (i.e. NFS, CIFS), or simpler yet, an HTTP server.

As of release 0.1.0, `pm` supports fetching packages from:

- local filesystems (pathnames, or `file://...` URLs)
- HTTP/HTTPS

