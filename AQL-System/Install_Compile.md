# Install
To simply install the AQL-System you must
- download the current release: [here](https://github.com/FoelliX/AQL-System/releases)
- and unzip it
- done!

For a *hello world* like tutorial follow the [runthrough tutorial](Runthrough).

# Compile
To compile the AQL-System by yourself follow these steps:
- Clone the repository
- Build the Maven project by:
```bash
cd /path/to/project/AQL-System
mvn
```

# Build your own tool
Include the AQL-System as a library.  
Therefore download the current release: [here](https://github.com/FoelliX/AQL-System/releases)  
Or add it as Maven dependency:
```xml
<dependency>
	<groupId>de.foellix</groupId>
	<artifactId>AQL-System</artifactId>
	<version>1.1.1</version>
</dependency>
```

## Developing with the AQL
The following code shows a very simple example.
One AQL-Answer is parsed, edited and returned as an Java object.

```java
import java.io.File;

import de.foellix.aql.datastructure.Answer;
import de.foellix.aql.datastructure.Flow;
import de.foellix.aql.datastructure.handler.AnswerHandler;

public class AQLUser {
	public static Answer use(File answerFile) {
		// Parse an AQL-Answer
		Answer answer = AnswerHandler.parseXML(answerFile);

		// Create a new flow
		Flow flow = new Flow();
		...

		// Add it to the answer
		answer.getFlows().getFlow().add(flow);

		return answer;
	}
}

```

## Developing with the AQL-System
Another simple example.
An AQL-System is initialized.
A query is issued and the AQL-Answer produced upon is returned.

```java
import java.io.File;
import java.util.Collection;

import de.foellix.aql.datastructure.Answer;
import de.foellix.aql.datastructure.Flow;
import de.foellix.aql.datastructure.handler.AnswerHandler;
import de.foellix.aql.system.System;

public class AQLUser {
	public static Collection<Answer> query(File appFile) {
		// Initialize aqlSystem
		System aqlSystem = new System();

		// Execute a query
		return aqlSystem.queryAndWait("Flows IN App('" + appFile.getAbsolutePath() + "')");
	}
}
```