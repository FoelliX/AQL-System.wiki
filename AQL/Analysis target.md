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
