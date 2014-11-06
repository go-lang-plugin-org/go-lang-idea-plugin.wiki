# This document is an attempt to reflect the GOPATH use cases.

```GOPATH``` is an environment variable used by Go in order to store third party packages as well as user projects.

Setting this affects the way the ``` go ``` tool, as well as third party tools, are working with the go sources. 

There are currently three major cases which could reflect in it's configuration:

- [a. global single path](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#a-global-single-path)
- [b. global multiple paths](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#b-global-multiple-paths)
- [c. individual setting per project](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#c-individual-setting-per-project)

Below is a description of each of the possible variants.

## a. Global single path

This can be used in the following way:

```bash
$ export GOPATH=/home/florin/go
```

This is the most frequent setting encountered by the Go users as well as the one that seems to be preferred by the Go team.

## b. Global multiple paths

This can be used in the following way:

```bash
$ export GOPATH=/home/florin/go:/home/florin/project/go/projectA:/home/florin/projects/go/projectB (...)
```

## c. Individual setting per project

This setting can be chosen by users who want an even more fine grained separation for their projects.
It basically consists in either [a.](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#a-global-single-path) or [b.](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#b-global-multiple-paths) but set for each individual project the user is working on.