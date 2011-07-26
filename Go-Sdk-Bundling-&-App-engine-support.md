# Introduction
We want to easily support bundling of Go Sdk and Go App Engine Sdk with full support for syntax highlighting, error handling and other various completions. 

## Restrictions

* The completion and type resolution needs the sources (and it will also provide more information)
* The Go App Engine Sdk is distributed without sources (not for basic packages and not for the app engine packages)
* In order to have a proper setup the user will have to go thru a lot of hoops (download Go App engine SDk, download go app engine sdk sources, download go sdk R.5.81 sources, define the sdk and proper paths and start developing). This is not acceptable

## Proposed solutions
There are a couple of solutions that we can use in order to provide help to the user:

* (easiest) Clear instructions on how to configure a proper Go App Engine SDK (hosted on go-ide.com and linked to from the relevant plugin UI screens). This is the easiest for us but it will put the burden on the user. 
* (harder) Prepackaged sdk archives available for download from the go-ide.com containing the relevant packaged files: Go App engine SDK + Go SDK (r.58.1) sources + Go  App Engine SDK sources (we should take OS version into account too). The same for a normal go sdk. The plugin should be able to be pointed to an unpacked archive downloaded from there and it should be able to read it and use it properly. We might have issues related to licensing and repackaging (we need to look into this probably). 
* (a little harder) Automatically download a prepackaged version from go-ide.com and use it.
* (a little harder) Automatically download the bits required to completely build an usable Go App Engine SDK. 
* Create a downloadable build of IntelliJ IDEA community bundled with both a proper Go App Engine SDK (sources and what not) and also bundled with the go plugin. The plugin can hook the application startup and make sure that the bundled SDK (if they are available for example inside the {idea.home}/bundled-go/go-app-engine) is automatically defined as a Project library available for any project. It will also need support to make sure that when a project is mis-configured it's very easy to the user to choose the problem resolution (use the bundled Go Sdk, download a prepackage archive and use that, build it's own archive and use that, etc). 

Each of the proposed solutions is an improvement over the last one so we should probably try to make sure we finish them in order. 

There are three items that needs to be implemented inside the plugin at this moment in order to properly support a complete Go App Engine SDK:

* new GoAppEngineSdkType (it has different layout than the normal Go SDK)
* dialog to properly link a sdk to a project/module when it's missing
* making sure that most of the code paths that need go sdk support are using the new dialog. 

Apart from that once we have decided how a "complete" Go App Engine Sdk looks like on disk we can also create the auto hook component to allow transparent support for bundled SDK's.






