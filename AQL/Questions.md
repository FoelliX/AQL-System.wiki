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



# Analysis target

- `App`: specifies the name of the app 
- `Statement`: specifies the name of statement 
- `Method`: specifies the name of method
- `Class`: specifies the name of class 

Tags `Flows IN` specifies flows in analysis target
Flow `FROM TO` specifies flows from one target to another possible target(e.g. from app to app)

Example
Query below specifies the transfer of information from application SIMApp.apk to application SMSApp.apk
```
Flows FROM App('SIMApp.apk')TO App('SMSApp.apk')?
```



# AQL Operators

- `FILTER`: outputs the input set, but beforehand it removes all permissions, intent-sinks and -sources whose reference does not appear in any flow paths. Intents and intent-filters from the input set are kept in the output set.
The filter operator can also be used together with a subject of interest in order to filter out all elements of the selected subject of interest
- `UNIFY`: collects all information from two different AQL-Answers and puts it into one
- `CONNECT`: can be used to create a set of flows by connecting intent-sinks with intent-sources. Works similar to UNIFY.

To identify boundaries of operators, `[` and `]` are used.

Example
Query below specifies the connection between sinks in application SIMApp.apk and sources in application SMSApp.apk
 ```
 CONNECT [
			IntentSinks IN App('SIMApp.apk') ?,
			IntentSources IN App('SMSApp.apk') ?
			]
```



# Asking questions & Loading answers

Question `?` indirectly refers to an answer. More precisely, to the answer which is received by asking this question . The question mark at the end highlights the end of such a question.

Answer `!` directly refers to a previously computed answer. The exclamation mark at the end distinguishes directly addressed answers from indirectly addressed answers. 



# Examples

### Example 1
Combines and filters flows and permissions in SIMApp.apk and SMSApp.apk
``` 
FILTER [
	UNIFY [
		Flows IN App('SIMApp.apk SMSApp.apk' | 'COMBINE') ?,
		Permissions IN App('SIMApp.apk SMSApp.apk' | 'COMBINE') ?
	]
]
```

### Example 2
Connects sinks of SIMApp.apk with sources of SMSApp.apk
```
FILTER [
	CONNECT [
		Flows IN App('SIMApp.apk')?,
		Flows IN App('SMSApp.apk')?,
		CONNECT [
			IntentSinks IN App('SIMApp.apk') ?,
			IntentSources IN App('SMSApp.apk') ?
		]
	]
]
```
