# (Maybe) Common Use-Cases

## Go Application
I am a software engineer who works for a bigger company and want to develop a JSON-RPC web service. My first steps to bootstrap the application are as follows:

* Start IDEA
* Install the Go Plugin
* Create a new project "Go Application"
* IDEA will create the new project folder and provides a simple "Hello, World!" structure.
* Clicking on the Play button ontop of IDEA will start the hello world application and my console will greet the world.
* After some programming the application behaves wrong and I want to click on the "Debug" Icon to start the application in debug mode which gives me the power of having breakpoints, variable inspections etc. (see gdb)
* Now I write some test cases to prevent those bugs to reappear. Right clicking on a test case provides a "Run test" command which pops up the test-case window where I can watch the test cases to succeed with a green lamp at the end.
* After fixing all bugs I want to build a deployment package of my project containing the executable and all required static files (e.g. config files)
* My boss tells me to deploy that to our cool new windows server but we are working on linux, so I need to build the deployment package with a windows executable instead of the linux one.

## Go Library
I am an open source software engineer and want to build a library with some common functions I use everytime in a new go project.

* Start IDEA
* Create a new project "Go Library"
* IDEA will create the new project folder and provides a simple structure with a public function "GetGreeting" which returns "Hello, World!".
* Clicking on the "Make" Icon will build the library.
* After endless hours of debugging and testing I want to package the library in a way which is easy reusable in other go projects.
* To give other people the opportunity to provide patches to my library, I want to have a Makefile in my library project so that people without IDEA can build the library. (or godag instead of Makefile)

## Go Appengine Application
I am a startup developer and want to hack on a new prototype for my ideas directly in the appengine and chose go as my prefered language.

* Start IDEA
* Create a new project "Go Appengine Application"
* IDEA will create the new project folder and provides a simple appengine structure with a "Hello, World!" index page and a default app.yaml.
* Hitting the "Play" button will open a console which shows the dev_appserver.py output.
* Clicking on a "Open in default browser" button opens my chrome with "http://localhost:8080" and displays "Hello, World!"
* After having hammered in some initial code, I want to deploy it to the real appengine. So I click on the "Upload" button, enter my credentials and the application will be uploaded with a new version number. After upload is completed, my chrome automatically opens the new, unpublished live URL.

## Go Appengine Hybridapplication
I am a software engineer and work for a small company. We have a GWT application with java backend running on the appengine but have many problems with the java backend so we decided to give go a chance.

* Start IDEA
* Open the existing GWT project
* Install the Go Plugin
* I create a new folder "gobackend" and create an "app.yaml" file with a "runtime: go" entry
* A green message pops up and asks if I want "Go Appengine Support" in this directory
* I click on yes and can now create go files within this directory with full appengine support (imports, highlicht, ...)
* After building some initial JSON-RPC functions, I create a new Build Configuration "Go Appengine Server" and am able to start it within my IDEA.
* At the end, after all my migrated testcases go green for the backend, I want to deploy the new backend to the appengine. Building the appengine package includes compiling the gwt sources so that they are included in the upload.
* After the upload, my chrome pops up with the new page, loading the gwt frontend which communicates with the new go backend.