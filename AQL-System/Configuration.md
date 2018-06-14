# Configuration

In AQLSystem, configuration files are written in xml format. Any tool can be configured through next parameters:

- `<tools>` or `<preprocessors>`: elements tools and preprocessors can hold arbitrary many tool-elements
- `<tool name=“NameOfTheTool” version=“1”>` : tool-element describes one analysis tool or preprocessor respectively. A tool is identified by the values assigned to the two attributes name (NameOfTheTool) and version (1)
- `<questions>`: The content of this tag describes which AQL-Questions can be answered with the associated tool
- `<priority>`: If there are two or more tools available which are capable of answering the same AQL-Questions the priority decides which tool is executed
- `<instances>`: This subelement defines the number of instances of the associated tool can be executed concurrently
- `<memoryPerInstance>`: This tag defines how much memory is required and provided to each instance of the associated tool

How to execute an analysis tool or a preprocessor is specified through the following tags:
- `<path>`: This describes a path to the directory where the tool shall be executed
- `<run>`: The run tag describes how to call a certain tool by defining the location of a bash script, for example
- `<result>`: This describes where the result can be found, once a tool finishes successfully. (A *-symbol can be used inside this tag to reference an arbitrary substring.)

Variables, which can be used in last 3 tags are described in the table below

| Variable | Meaning |
| ------ | ------ |
| %APP APK%: | The .apk file referenced in an AQL-Question |
| %APP APK FILENAME%: | The filename of the .apk file without path and ending |
| %APP NAME%: | The app’s name specified in its manifest |
| %APP PACKAGE%: | The app’s package specified in its manifest |
| %ANDROID PLATFORMS%: | The Android platforms folder (Specified through <androidPlatforms>) |
| %MEMORY%: | The memory available to an instance of a tool (Specified through <memoryPerInstance>) |

Example:
```xml
<tools>
	<tool name=”Analysistool1” version=”1”>
		<questions> IntraAppFlows , InterAppFlows </questions>
		<priority>1</priority>
		<instances>0</instances>
		<memoryPerInstance>4</memoryPerInstance>
		<path>/execution/environment/of/this/tool</path>
		<run>/execution/environment/of/this/tool/run.sh %MEMORY% %APP APK% </run>
		<result> /execution/environment/of/this/tool/ %APP APK FILENAME% result </result>
	</tool>
</tools>
```
