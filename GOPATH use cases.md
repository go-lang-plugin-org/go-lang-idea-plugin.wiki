# This document tries to reflect the GOPATH use cases.

- [Workspaces](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-use-cases#workspaces)
- [GOPATH](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-use-cases#gopath)
    - [a. global single path](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#a-global-single-path)
    - [b. global multiple paths](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#b-global-multiple-paths)
    - [c. individual setting per project](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#c-individual-setting-per-project)
- [IntelliJ IDEA Platform and Go Workspaces/GOPATH](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-use-cases#intellij-idea-platform-and-go-workspacesgopath)
- [GOPATH sharing between Go and Go AppEngine](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-use-cases#gopath-sharing-between-go-and-go-appengine)


## Workspaces

Workspaces are a fundamental concept for a Go program.

_Extract from the [go manual about workspaces](https://golang.org/doc/code.html#Workspaces)_

Go code must be kept inside a workspace. A workspace is a directory hierarchy with
three directories at its root:

- **src** contains Go source files organized into packages (one package per directory),
- **pkg** contains package objects, and
- **bin** contains executable commands.

The ```go tool``` builds source packages and installs the resulting binaries to the
**pkg** and **bin** directories.

The **src** subdirectory typically contains multiple version control repositories
(such as for Git or Mercurial) that track the development of one or more source packages.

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

```GOPATH``` is an environment variable used by Go in order to store third party
packages as well as user projects. Directories inside the ```GOPATH``` will have
this structure always.

Setting this affects the way the ```go tool```, as well as third party tools
are working with the go sources.

There are currently three major cases which could reflect in it's configuration:

- [a. global single path](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#a-global-single-path)
- [b. global multiple paths](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#b-global-multiple-paths)
- [c. individual setting per project](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#c-individual-setting-per-project)

Regardless of the way ```GOPATH``` is configured, a package found in ```GOROOT```
will always take precedence over one that is similarly named and found under ```GOPATH```.

Below is a description of each of the possible variants.

### a. Global single path

This can be used in the following way:

```bash
$ export GOPATH=/home/florin/go
```

When this setting is used the following things will happen:
- packages will be downloaded into ```$GOPATH/src/```
- packages will be built into ```$GOPATH/pkg/_target_plaftorm_/```
- packages that contains a command will be built into ```$GOPATH/bin/```

Example:

Running the following command will have the results bellow. (note, the
```GOPATH``` directory must exist and be writable by the user, Ubuntu
is used in this example)
```bash
$ export GOPATH=/home/florin/go
$ go get code.google.com/p/go.tools/cmd/goimports
```

```
$GOPATH/src/code.google.com/p/go.tools/ #the directory is being created and sources are cloned there

$GOPATH/pkg/linux_amd64/code.google.com/p/go.tools/imports.a # the directory as well as the .a file are created

$GOPATH/bin/goimports # the directory and executable are created
```

Now, if one would want to create a project and start working on ```goimports```,
the root directory for the project would be ```$GOPATH/src/code.google.com/p/go.tools/imports```

In file ```imports.go``` there's a dependency on another package,
```code.google.com/p/go.tools/astutil```. This package can be found under ```$GOPATH/src/code.google.com/p/go.tools/astutil```.

If ```code.google.com/p/go.tools/imports``` package would be dependent on
another package, then that package would be automatically retrieved by the
 ```go tool``` during the get operation and the sources would be under ```$GOPATH/src```.

The lookup for sources in this case is: ```GOROOT``` then ```GOPATH```.

It is considered a good practice to add ```$GOPATH/bin``` to the system path,
like this: ``` export PATH=$PATH:$GOPATH/bin```.

NOTE: This _seems_ to be the most frequent setting encountered by the Go users
as well as the one that seems to be preferred by the Go team. (assumption is
made based on observation on previous tickets as well as studying the community)

### b. Global multiple paths

Another way to set up ```GOPATH``` is like this:

```bash
$ export GOPATH=/home/florin/go:/home/florin/project/go/projectA:/home/florin/projects/go/projectB (...)
```

When this setting is used the following things will happen:

- packages will be downloaded into ```$GOPATH[0]/src/```
- packages will be built into ```$GOPATH[0]/pkg/_target_plaftorm_/```
- packages that contains a command will be built into ```$GOPATH[0]/bin/```

```GOPATH[0]``` means the first directory from the value of ```GOPATH```
which in the example would be ```/home/florin/go```

Example:

Running the following command will have the results bellow. (note, the
```GOPATH[0]``` directory must exist and be writable by the user, Ubuntu
is used in this example)

```bash
$ export GOPATH=/home/florin/go:/home/florin/project/go/projectA
$ go get code.google.com/p/go.tools/cmd/goimports
```

```
$GOPATH[0]/src/code.google.com/p/go.tools/ #the directory is being created and sources are cloned there

$GOPATH[0]/pkg/linux_amd64/code.google.com/p/go.tools/imports.a # the directory as well as the .a file are created

$GOPATH[0]/bin/goimports # the directory and executable are created
```

This can be translated as:

```
/home/florin/go/src/code.google.com/p/go.tools/ #the directory is being created and sources are cloned there

/home/florin/go/pkg/linux_amd64/code.google.com/p/go.tools/imports.a # the directory as well as the .a file are created

/home/florin/go/bin/goimports # the directory and executable are created
```

Now, if one would want to create a project and start working on goimports,
the root directory for the project would be ```$GOPATH[0]/src/code.google.com/p/go.tools/imports```.

But if one would want to create a project called ```projectA```, then the
root directory for it would be ```/home/florin/projects/go/projectA```.

If a project called ```projectB``` would be created in ```/home/florin/projects/go/projectB```
then the ```GOPATH``` would need to be changed like this:

```bash
$ export GOPATH=/home/florin/go:/home/florin/project/go/projectA:/home/florin/projects/go/projectB
```

This would be necesary to be done in order to cover the case when ```projectA```
would reuse packages from ```projectB``` but it's not needed when ```projectB```
needs to use a package from ```projectA``` as that is already in the ```GOPATH```.

The lookup for sources in this case is: ```GOROOT``` then ```GOPATH[0],GOPATH[1],(...)```.

It is considered a good practice to add ```$(GOPATH[0])/bin``` to the system path,
like this: ``` export PATH=$PATH:$(GOPATH[0])/bin```.

Note: this is recommanded as a good practice if the user wants to keep third
party sources separated from the project sources. However it makes things
harder to use / understand by the users initially as they are not setting
the correct workspace directory layout for the subsequent directories in ```GOPATH```.

### c. Individual setting per project

This setting can be chosen by users who want an even more fine grained separation
for their projects. It basically consists in either [a.](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#a-global-single-path)
or [b.](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/GOPATH-usecases#b-global-multiple-paths)
but set for each individual project the user is working on.

Note: _some_ users prefer to have this as it can lead to better isolation for
dependencies.

## IntelliJ IDEA Platform and Go Workspaces/GOPATH

Preferably, IDEA should be able to import the ```GOPATH``` from the system.

As this is not always possible, we can also allow the user to chose 
the ```GOPATH``` directory (or at least the first one in the settings).

Also, a common use case would be to allow projects to override the value
individually / project so that the user has a high degree of control
over it.

## GOPATH sharing between Go and Go AppEngine

Another interesting case is when a user will have both Go and GO for AppEngine SDKs installed on his/her machine and wants to share the same ```GOPATH``` setting for packages.

Go for AppEngine SDK and Go SDK are be able to share the packages between each-other without problems in their toolchains when they use the same ```GOPATH``` setting and as such, the IDE should be able to apply the same working principle.