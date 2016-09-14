The **Resource-Static-Analysis Executor** is a simple little sample application that enables you to validate software resources. The sample is very similar to a workflow that Microsoft Office team is actually using to validate that sufficient context have been added to resources by the developers in Word, Excel, OneNote, etc. 

The sample configures the engine, with a data source, and a data adaptor, and then runs a set of rules that checks for "localizability" issues on a set of resource files, so that one can ensure clean data even before code and resources are checked into a source control system. 

###Usage
``ResourceStaticAnalysisExecutor.exe <Rules Path directory> <Path to file to be scanned>``

Example
``ResourceStaticAnalysisExecutor.exe C:\ResourceStaticAnalysis\Rules C:\MySoftwareResourceFiles\*.resx``


###How it works

See more about the engine here...

See more about rules here...


###Class diagram
Class diagram

