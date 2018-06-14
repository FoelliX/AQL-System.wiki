# Examples

Example 1

Combines and filters flows and permissions in SIMApp.apk and SMSApp.apk
``` 
FILTER [
	UNIFY [
		Flows IN App('SIMApp.apk SMSApp.apk' | 'COMBINE') ?,
		Permissions IN App('SIMApp.apk SMSApp.apk' | 'COMBINE') ?
	]
]
```
Example 2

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
