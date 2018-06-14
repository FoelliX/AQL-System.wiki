# Runthrough

1.Download AQLSystem

2.Download Amandroid

3.Setup configurations

To setup configurations:
- Open config_amandroid.xml located in the directory of the AQL-System
- Adjust the path to the Android SDK’s platforms directory (`<androidPlatforms>/path/to/platforms/</androidPlatforms>`)
- Adjust the path for Amandroid (`<path>/path/to/Amandroid</path>`) (The directory should contain the previously downloaded .jar file.)
- Use the same path in `<run>` and `<result>`
- Adjust the path to flushMemory.sh and killpid.sh to the path of the AQL-System in `<runOnExit>` and `<runOnAbort>`.
- Lastly adjust `<maxMemory>` and `<memoryPerInstance>`. The latter has to be less than or equal to the first value. Both values are given in gigabytes. (If sufficient memory is provided a tool might be executed multiple times in parallel.)
- Make flushMemory.sh and killpid.sh executeable `chmod u+x flushMemory.sh killpid.sh`

4.Create launch script

```
cd /path/to/Amandroid
nano aqlRun.sh
```
- Paste the following

```
#!/bin/bash
rm -R outputPath
java -Xmx${2}g -jar argus-saf_2.12-3.1.2-assembly.jar t -o outputPath ${1}
```
- Save (Ctrl+o) and exit (Ctrl+x) nano
- Make the script executable
```
chmod u+x aqlRun.sh
```

5.Use

- Launch AQLSystem ([Launch parameters](Launch parameters))

```
java -jar AQLSystem.jar
```

- Create and run AQL query in "Editor" tab
- View AQL Answers in "Viewer" tab