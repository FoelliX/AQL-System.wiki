# Configuration Upgrades
Along with the release of version 1.2.0 the structure of configurations has changed (see [XML Schema Definition file](https://github.com/FoelliX/AQL-System/blob/master/schemas/config.xsd)).

The AQL-System now allows to configure external tools:
```xml
<tool name="AwesomeDroidExternal" version="1.3.3.7" external="true">
	<priority>1</priority>
	<execute>
		<url>http://awesome.droid.com:1337/AQL-WebService/ask</url>
		<username>droid</username>
		<password>****</password>
	</execute>
	<path>/path/to/directory/for/temporary/files</path>
	<questions>IntraAppFlows</questions>
</tool>
```

For internal tools the following is required:
```xml
<tool name="AwesomeDroidInternal" version="1.3.3.7" external="false">
	<priority>1</priority>
	<execute>
		<run>/path/to/AwesomeDroid/run.sh %MEMORY% %ANDROID_PLATFORMS% %APP_APK%</run>
		<result>/path/to/AwesomeDroid/results/%APP_APK_FILENAME%_result.txt</result>
		<instances>0</instances>
		<memoryPerInstance>4</memoryPerInstance>
	</execute>
	<path>/path/to/AwesomeDroid</path>
	<questions>IntraAppFlow</questions>
</tool>
```
Thus, the attribute `external="false"` has to be set and the element `<execute>` must be specified.

---

*Remark*: Old configurations had no `<execute>` element. However, all subelements for internal tools should already be existent.