# Subject of interest

Information that belongs to certain subject of interest can be specified in the following tags:
- `Flows`: A flow symbolizes the transfer of information from one program location to another. To describe such a flow, these two locations have to be specified
- `Intents`: Intents are used for inter-component communication, where one component sends an intent to another component. In case of an explicit intent the receiver can be identified by a component reference. But in case of an implicit intent the receiver needs to be recognized through the information triple action, category and data
- `IntentFilters`: Specifies the types of intents that an activity, service, or broadcast receiver can respond to; declares the capabilities of its parent component — what an activity or service can do and what types of broadcasts a receiver can handle.
- `IntentSinks`: Intent-sinks are special intents, so they can be described in the same way intents can be described. Tag is used with reference to program location. Can be used with CONNECT operator.
- `IntentSources`: Intent-sources represent the counterpart of intent-sinks. An intent-source might be the starting location of an information flow path. They can be described just like intent-sinks and intents with one small but important difference: The reference has to refer to a statement that, for instance, extracts information from an intent.
- `Permissions`: shows which permissions are used by a reference

EXAMPLE
Query below specifies permissions for application SMSApp.apk
```
Permissions IN App('SMSApp.apk')?
```
