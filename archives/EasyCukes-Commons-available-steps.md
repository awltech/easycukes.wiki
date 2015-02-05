EasyCukes comes with a bunch of predefined steps in order to deal with resources to be used for your tests. Commonly, we're talking about files, zip archives, XML files, etc.

Let's have a closer look at the steps we're providing you in order to deal with those directly from your features files:

#Downloading a zip file and unzipping it
__Syntax__: `I unzip into directory \"([^\"]*)\" a zip file from \"([^\"]*)\"`

__Example__: `I unzip into directory "c:/tmp/" a zip file from "http://somewhere/test.zip"`

This will allow downloading the zip file, and unzipping it in the directory you specified.

#Unzipping a zip file retrieved from the classpath
__Syntax__: `I unzip into directory \"([^\"]*)\" a zip file from classpath named \"([^\"]*)\"`

__Example__: `I unzip into directory "c:/tmp/" a zip file from classpath named "test.zip"`

This will allow you to embed in your application some zip files you'd like to use later on during the tests, and unzip them somewhere you defined.

#Deleting a directory
__Syntax__: `delete directory \"([^\"]*)\"`

__Example__: `delete directory "c:/tmp/"`

This allows to clean up some temporary directories you could have created for the tests.

#Modifying an XML file content
__Syntax__: `I change the value of element \"(.*?)\" in xml file \"([^\"]*)\" to \"(.*?)\"`

__Example__: `I change the value of element "name" in xml file "test.xml" to "example"`

This simply allows to modify quickly an XML file content directly from your features files.

#Storing values from an XML file
__Syntax__: `I set the parameter \"(.*?)\" to value of element \"(.*?)\" in xml file \"([^\"]*)\"`

__Example__: `I set the parameter "namexml" to value of element "name" in xml file "test.xml"`

This allows to store in the `ExecutionContext` a particular information coming from an XML file. It can later be retrieved using the key `namexml` as mentionned in the example (for sure you can specify the key you want ;))