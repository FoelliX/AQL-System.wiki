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
