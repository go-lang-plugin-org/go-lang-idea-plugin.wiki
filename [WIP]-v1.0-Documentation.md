This tutorial reflects the features of the v1.0 of the plugin.

The instructions and screenshots from this document are made using IntelliJ IDEA Ultimate 14.1.2 but similar steps can be taken to replicate the functionality on other supported IDEs as well. The theme used is named Darcula and it's part of the default IDE installation. The code color scheme is a custom made one, you can learn how to do it by visiting [this section](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#changing-default-color-scheme)

Some assumptions are made about your working environment:
- the IDE is launched from command line (or your environment can properly pass existing environment values to the IDE)
- GOPATH is set to a single directory (e.g. ```/home/florinp/golang```)
- GOROOT is ```/usr/local/go```
- GOPATH/bin and GOROOT/bin are present in you PATH


## Table of Contents
- [Installing the plugin](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#installing-the-plugin)
- [Setting up the Go SDK](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#setting-up-the-go-sdk)
- [Setting up a project from existing sources](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#setting-up-a-project-from-existing-sources)
- [Setting up a project from scratch](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#setting-up-a-project-from-scratch)
- [Running your application](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#running-your-application)
  - [Running using ```go run```](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#running-using-go-run)
  - [Running using ```go build```](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#running-using-go-build)
- [Running tests](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#running-tests)
  - [Running all the tests in a directory](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#running-all-the-tests-in-a-directory)
  - [Running all the tests in a package](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#running-all-the-tests-in-a-package)
  - [Running tests using a filter](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#running-tests-using-a-filter)
- [Changing the Go Libraries (GOPATH libraries)](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#changing-the-go-libraries-gopath-libraries)
- [Structure view of the project](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#structure-view-of-the-project)
- [Using code completion](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#using-code-completion)
- [Using core navigation](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#using-core-navigation)
- [Using renaming refactoring functionality](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#using-renaming-refactoring-functionality)
- [Formatting the source code](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#formatting-the-source-code)
  - [Invoking code formatting manually](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#invoking-code-formatting-manually)
  - [Running go fmt on GIT commit](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#running-go-fmt-on-git-commit)
- [Finding usage occurrences](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#finding-usage-occurrences)
- [Changing default color scheme](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#changing-default-color-scheme)
- [Creating your Go file template](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#creating-your-go-file-template)
- [Creating / using Go Live templates](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/%5BWIP%5D-v1.0-Documentation#creating--using-go-live-templates)

##Installing the plugin

Pre-release builds can be installed on IntelliJ platform 141.2 or greater. It corresponds to IntelliJ IDEA 14.1, WebStorm 10, PhpStorm 9.

Pre-release builds are available in two forms: nightly and alphas. At the time
of writing, alpha builds are released usually at the start of every week while
nightly builds are released every night, using the latest buildable source.

To use them, you'll need to follow these steps:

1. Follow [the instructions](https://www.jetbrains.com/idea/help/managing-enterprise-plugin-repositories.html)
1. Paste the url for the version you desire:
 - alpha: https://plugins.jetbrains.com/plugins/alpha/list
 - nightly: https://plugins.jetbrains.com/plugins/nightly/list

As always, please remember that this is an alpha release and while efforts are
made to ensure the best possible experience, sometimes things might be broken.

**NOTE**
The above links are not meant to be used in browsers. As such, don't report issues
about them not working or being inaccessible unless you are getting an error from
the IDE itself.

##Setting up a project from existing sources

After installing the plugin, you can proceed to setup a go project from existing sources.



##Setting up the Go SDK

##Setting up a project from scratch

##Running your application

###Running using ```go run```

###Running using ```go build```

##Running tests

###Running all the tests in a directory

###Running all the tests in a package

###Running tests using a filter

##Changing the Go Libraries (GOPATH libraries)

##Structure view of the project

##Using code completion

##Using core navigation

##Using renaming refactoring functionality

##Formatting the source code

###Invoking code formatting manually

###Running go fmt on GIT commit

##Finding usage occurrences

##Changing default color scheme

##Creating your Go file template

##Creating / using Go Live templates
