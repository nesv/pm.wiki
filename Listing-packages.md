The `pm list` command allows you to list packages, based on a provided filter.

As of version 0.1.0, the following filters can be passed to `pm list`:

- linked
- unpacked
- cached

A "linked" package can be thought of as an "installed" package.

"Unpacked" packages are those that have been fetched, and extracted, but are not linked.

"Cached" packages are packages that have been fetched, and are locally cached.