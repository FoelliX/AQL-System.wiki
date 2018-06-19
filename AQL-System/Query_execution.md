# Query Execution

An AQL-Query can be executed using the AQL-System via
- a command line interface  
OR
- a graphical user interface

Anyway it has to be configured first (see the [configuration tutorial](Configuration)).

## Command Line Interface (CLI)
To execute a query via command line, launch the AQL-System `java -jar AQL-System-1.1.1.jar` with the `-query` parameter and provide a query.
The following example issues a query that asks for Flows inside one app (`A.apk`):

```bash
java -jar /path/to/AQL-System-1.1.1.jar -query ”Flows IN App('A.apk') ?”
```

## Graphical User Interface (GUI)
- To execute a query via the GUI, launch it first:
```bash
java -jar /path/to/AQL-System-1.1.1.jar -gui
```
- Then switch to the editor tab:  
![editor](https://raw.githubusercontent.com/wiki/FoelliX/AQL-System/images/editor.png)
- Type in an AQL-Query inside the editor window:
```bash
Flows IN App('A.apk') ?
```
- Click "Run" *(Green play button at the right in the toolbar)*.
- Wait for the AQL-System to compute the answer
- To view AQL answer, switch to viewer tab  
![viewer](https://raw.githubusercontent.com/wiki/FoelliX/AQL-System/images/viewer.png)
- AQL answers are provided in two views:
	- textual view: Allows to view and edit the .xml file representing the AQL-Answer.
	- graphical view: Shows the flows, permissions, intent-sources and -sinks in a single graph.