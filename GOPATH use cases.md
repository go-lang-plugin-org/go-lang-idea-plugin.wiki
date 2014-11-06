# This document is an attempt to reflect the GOPATH use cases.

- [Workspaces](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-use-cases#workspaces)
- [GOPATH](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-use-cases#gopath)
- [IntelliJ IDEA Platform and Go Workspaces/GOPATH](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-use-cases#intellij-idea-platform-and-go-workspacesgopath)

## Workspaces

Workspaces are a fundamental concept for a Go program.

_Extract from the [go manual about workspaces](https://golang.org/doc/code.html#Workspaces)_

Go code must be kept inside a workspace. A workspace is a directory hierarchy with three directories at its root:

- **src** contains Go source files organized into packages (one package per directory),
- **pkg** contains package objects, and
- **bin** contains executable commands.

The ```go tool``` builds source packages and installs the resulting binaries to the **pkg** and **bin** directories.

The **src** subdirectory typically contains multiple version control repositories (such as for Git or Mercurial) that track the development of one or more source packages.

To give you an idea of how a workspace looks in practice, here's an example:

```
bin/
    streak                         # command executable
    todo                           # command executable
pkg/
    linux_amd64/
        code.google.com/p/goauth2/
            oauth.a                # package object
        github.com/nf/todo/
            task.a                 # package object
src/
    code.google.com/p/goauth2/
        .hg/                       # mercurial repository metadata
        oauth/
            oauth.go               # package source
            oauth_test.go          # test source
    github.com/nf/
        streak/
            .git/                  # git repository metadata
            oauth.go               # command source
            streak.go              # command source
        todo/
            .git/                  # git repository metadata
            task/
                task.go            # package source
            todo.go                # command source
```

## GOPATH

```GOPATH``` is an environment variable used by Go in order to store third party packages as well as user projects. Directories inside the ```GOPATH``` will have this structure always.

Setting this affects the way the ``` go ``` tool, as well as third party tools, are working with the go sources. 

There are currently three major cases which could reflect in it's configuration:

- [a. global single path](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#a-global-single-path)
- [b. global multiple paths](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#b-global-multiple-paths)
- [c. individual setting per project](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#c-individual-setting-per-project)

Regardless of the way ```GOPATH``` is configured, a package found in ```GOROOT``` will always take precedence over one that is similarly named and found under ```GOPATH```.



Below is a description of each of the possible variants.

### a. Global single path

This can be used in the following way:

```bash
$ export GOPATH=/home/florin/go
```

This is the most frequent setting encountered by the Go users as well as the one that seems to be preferred by the Go team.

### b. Global multiple paths

This can be used in the following way:

```bash
$ export GOPATH=/home/florin/go:/home/florin/project/go/projectA:/home/florin/projects/go/projectB (...)
```

### c. Individual setting per project

This setting can be chosen by users who want an even more fine grained separation for their projects.
It basically consists in either [a.](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#a-global-single-path) or [b.](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#b-global-multiple-paths) but set for each individual project the user is working on.


## IntelliJ IDEA Platform and Go Workspaces/GOPATH

TBD.