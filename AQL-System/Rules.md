# (Transformation) Rules
Rules were introduced along with [BREW (1.2.0)](https://github.com/FoelliX/BREW/tree/5d403a118ea69b477dff0e8ffce966bfa038eda6). With AQL-System (2.0.0) they got improved and moved into the AQL-System.
The [XML Schema Definition file](https://github.com/FoelliX/AQL-System/blob/master/schemas/rules.xsd) defines how rules can be structured.
Any `rules.xml` file adhering to this XSD may hold arbitrarily many rules to implement various analysis strategies.
Two different types of rules may be defined - both types are introduced below.

## Type 1: Simple Rules
Two types of rules can be specified. The so-called simple rules are defined by only one element (`<query>`).
All variables that can be used in queries are also available for simple rules (see [Variables](Variables)).
In addition, the variables listed in the table below can be used:

| Variable 		| Meaning		 																										|
| ------------- | --------------------------------------------------------------------------------------------------------------------- |
| %QUERY% 		| The original query before applying the rule without question mark, if the original query ends with a question mark	|
| %FILE_i% 		| File number i (i in [1, n]) from the original query 																	|
| %FEATURE_i% 	| Feature number i (i in [1, n]) from the original query 																|
| %FEATURES% 	| All features from the original query 																					|

*Example*: Let us consider the following query `Flows IN App('AwesomeApp.apk') FEATURING 'Awesome' ?`.  
With the rule-set below in place, it gets transformed to `FILTER [ Flows IN App('AwesomeApp.apk') FEATURING 'Awesome' ? ]` since only the rule with the highest priority is applied.

```xml
<rules>
	<rule name="SimpleRule1">
		<priority>1</priority>
		<query>UNIFY [ %QUERY% ?, Permissions IN App('%FILE_1%') ? ]</query>
	</rule>
	<rule name="SimpleRule2">
		<priority feature="Awesome">2</priority>
		<query>FILTER [ %QUERY% ? ]</query>
	</rule>
</rules>
```

The first rule included is always applied (see attribute `always="true"`) independently of the features mentioned in the query.
However, since its priority is only `1` the sencond rule gets applied with a priority of `2` for this query.


## Type 2: Input-Output Rules
Input-output rules are defined by only two elements: `<inputQuery>`, `<outputQuery>`.

*Example*: Let us consider the rule-set below:

```xml
<rule name="InOutRule1">
	<priority>0</priority>
	<priority feature="Combiner">1</priority>
	<inputQuery>Flows FROM App('%FILE_1%') TO App('%FILE_2%') *3*</inputQuery>
	<outputQuery>Flows IN App('%FILE_1%, %FILE_2%' | 'COMBINE')*3*</outputQuery>
</rule>
```

With this set of rules the query `Flows FROM App('A.apk') TO App('B.apk') FEATURING 'Combiner' ?` would be transformed into `Flows IN App('A.apk, B.apk' | 'COMBINE') ?`.

## Further Examples
More examples can be found here:  
[examples/rules.xml](https://github.com/FoelliX/AQL-System/blob/master/examples/rules.xml)

The rules defined there come into play when executing the following Test:
[testsrc/de/foellix/aql/transformations/QuestionTransformerTest.java](https://github.com/FoelliX/AQL-System/blob/master/testsrc/de/foellix/aql/transformations/QuestionTransformerTest.java)
