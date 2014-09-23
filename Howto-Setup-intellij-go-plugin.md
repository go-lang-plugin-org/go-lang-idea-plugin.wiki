## How to use it

* Download and install Intellij IDEA (Ultimate or Community edition) or any other IntelliJ IDE that is build on the IDEA 133.326+ platform
* Open the Plugins installation page: File -> Settings -> Plugins -> Browse Repositories...
* Search for "golang"
* Right click on the proper plugin and install
* Download [latest release of the Google Go language](http://golang.org/dl/).
* Build and install it.
* Open IDEA and create an empty Go project.
* Go to File -> Project Structure and select SDKs entry in the left column of the new window
* Add a new Google Go SDK by clicking the plus sign an choosing the appropriate SDK type. Select the GOROOT as the SDK folder. (See [NOTE2](https://github.com/go-lang-plugin-org/go-lang-idea-plugin/wiki/Howto-Setup-intellij-go-plugin#note2) below about "[The selected directory is not a valid home](http://stackoverflow.com/questions/19108421/the-selected-directory-is-not-a-valid-home-for-go-sdk)") 
* After the SDK is defined, select "SDKs" under "Platform Settings", select the Go SDK, then adjust Classpath and Sourcepath entries. There should be a source path to each of GOROOT and GOPATH "src" directories (such as /usr/lib/go/src and /home/user/gocode/src). There should be a Classpath entry to each pkg directory (such as /usr/lib/go/pkg/linux_amd64 and /home/user/gocode/pkg)

### NOTE1

If you have only one directory in the GOPATH and you are creating a project inside that path when you are working with packages that are part of the project you must still specify the whole import path for them, not the relative one. Example:
GOPATH is: /home/florin/go
the correct way to setup a project called demogo is: /home/florin/go/src/github.com/dlsniper/demogo/
new package is: /home/florin/go/src/github.com/dlsniper/demogo/newpack
the correct import statement is: github.com/dlsniper/demogo/newpack not newpack

Now you are ready to play with golang.

### NOTE2 

Some common reasons for the error "[The selected directory is not a valid home for Go SDK](http://stackoverflow.com/questions/19108421/the-selected-directory-is-not-a-valid-home-for-go-sdk)"...

Your installed Go SDK must be new enough to support the "go env" command. If you see an error about this in IntelliJ, upgrade to a newer version of Go.

In Linux, some apt-get packages place binaries only in /usr/bin, but Intellij plugin requires them in /usr/lib/go/bin. Create /usr/lib/go/bin and link binaries there (go, godoc, gofmt). 

In MacOS you may need to press ⌘+⇧+G in Finder dialog and enter /usr/local/go if Go in installed using package installer)

# Tutorials

[Philip Andrew's Intellij Go Plugin tutorial](http://webapp.org.ua/dev/intellij-idea-and-go-plugin/)