# Executing query

AQL Query can be executed via
- CLI
- GUI

## CLI

To execute qury via command line, launch AQL-System `java -jar AQLSystem.jar` with tags `-query` or `-q` that assigns query, `-output` or `-o` that  specifies the file with answer.

```sh
 java -jar /path/to/AQLSystem.jar -query ”Flows IN App('DirectLeak1.apk')?” -output ”result.xml”
```

## GUI
To execute Query via GUI, launch AQL -> switch to editor tab
Create AQL query and click "Run"

```
Flows IN App('DirectLeak1.apk')?
```

To view AQL answer, switch to editor tab

AQL answers are provided in two views:
- textual view: allows to view and edit .xml file representing AQL answer
- graphical view: shows the flows, permissions, intent-sources and -sinks in a single graph

### Textual view (xml)

Tag `<reference type="from">` specifies the start of the flow (getDeviceId())

Tag `<reference type="to">` specifies the end of the flow (sendTextMessage())

```xml 
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<answer>
    <flows>
        <flow>
            <reference type="from">
                <statement>
                    <statementfull>$r5 = virtualinvoke $r3.&lt;android.telephony.TelephonyManager: java.lang.String getDeviceId()&gt;()</statementfull>
                    <statementgeneric>android.telephony.TelephonyManager: java.lang.String getDeviceId()</statementgeneric>
                </statement>
                <method>&lt;de.ecspride.MainActivity: void onCreate(android.os.Bundle)&gt;</method>
                <classname>de.ecspride.MainActivity</classname>
                <app>
                    <file>/home/DroidBench30/benchmark/apks/AndroidSpecific/DirectLeak1.apk</file>
                    <hashes>
                        ...
                    </hashes>
                </app>
            </reference>
            <reference type="to">
                <statement>
                    <statementfull>virtualinvoke $r4.&lt;android.telephony.SmsManager: void sendTextMessage(java.lang.String,java.lang.String,java.lang.String,android.app.PendingIntent,android.app.PendingIntent)&gt;("+49 1234", null, $r5, null, null)</statementfull>
                    <statementgeneric>android.telephony.SmsManager: void sendTextMessage(java.lang.String,java.lang.String,java.lang.String,android.app.PendingIntent,android.app.PendingIntent)</statementgeneric>
                    <parameters>
                        <parameter>
                            ...
                        </parameter>
                    </parameters>
                </statement>
                <method>&lt;de.ecspride.MainActivity: void onCreate(android.os.Bundle)&gt;</method>
                <classname>de.ecspride.MainActivity</classname>
                <app>
                    <file>/home/DroidBench30/benchmark/apks/AndroidSpecific/DirectLeak1.apk</file>
                    <hashes>
                        ...
                    </hashes>
                </app>
            </reference>
        </flow>
    </flows>
</answer>
```
### Graphical view
AQL-Answers can be represented in form of a graph, where arrow specifies the flow from source to sink.

![Graphical view](../images/graphView.png)

