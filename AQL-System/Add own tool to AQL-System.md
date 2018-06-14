# Add own tool to AQL-System

List of existing converters:
- PAndA2
- FlowDroid
- FlowDroid2
- IccTA
- IC3
- DidFail
- Amandroid
- DIALDroid
- DroidSafe

## Add to configuration

To add the tools to AQLSystem, configuration file should be modified. All tags are described [here](Configuration).

Example of setup (DIALDroid):
To setup converters that require access to database, configuration file with parameters should be modified.
To setup DIALDroid, first go to `data/converter/dialdroid_config.txt`
Then change data in the file according to your data.

## Implement and add the converter
- in AQL-System's source code

To add another converter to AQL, go to `de.foellix.aql.converter`
Open `ConvertreRegistry.java`
Add your converter in the constructor in the following form
```java
this.map.put("name of target tool".toLowerCase(), new NameOfTheConverter());
```

- external converter

Click "Help" -> "ConfigWizard"

Click "Add" and specify type of tool to add
In tab "Overview" you can specify parameters of tool such as name, version etc. 
Otherwise, you can specify them in "XML" tab manually. Parameters are described [here](Configuration).

