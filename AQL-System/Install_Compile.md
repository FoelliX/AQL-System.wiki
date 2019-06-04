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
(Test might not be completely up-to-date, consider skipping: `mvn -DskipTests`)

# Develop
Include the AQL-System as a library.  
Therefore download the current release: [here](https://github.com/FoelliX/AQL-System/releases)  
Or add it as Maven dependency:
```xml
<dependency>
	<groupId>de.foellix</groupId>
	<artifactId>AQL-System</artifactId>
	<version>1.2.0</version>
</dependency>
```

## Using the AQL
The following code shows a very simple example.
One AQL-Answer is parsed, edited and returned as an Java object.

```java
import java.io.File;

import de.foellix.aql.datastructure.Answer;
import de.foellix.aql.datastructure.Flow;
import de.foellix.aql.datastructure.handler.AnswerHandler;

public class AQLUser {
	public Answer use(File answerFile) {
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

## Using the AQL-System
Another simple example.
An AQL-System is initialized.
A query is issued and the AQL-Answer produced upon is returned.

```java
import java.io.File;
import java.util.Collection;

import de.foellix.aql.datastructure.Answer;
import de.foellix.aql.system.System;

public class AQLUser {
	public Collection<Answer> query(File appFile) {
		// Initialize aqlSystem
		System aqlSystem = new System();

		// Execute a query
		return aqlSystem.queryAndWait("Flows IN App('" + appFile.getAbsolutePath() + "')");
	}
}
```

### Important Classes
The following table hightlights some important classes that may become useful while developing with the AQL-System.
#### Helpers & Handlers
| Class			| Capabilities	|
| ------------- | ------------- |
| AnswerHandler	| Parsing and dealing with AQL-Answers |
| ConfigHandler	| Parsing and using configurations |
| Helper		| Contains, for example, all toString() methods for generated classes such as AQL-Answers |
| HashHelper	| For generating hashes |
| EqualsHelper, EqualsOptions | For equals operations on generated classes such as AQL-Answers |

#### Hooks
Along with version 1.2.0 hooks are introduced.
You can execute your own code before and after a task (e.g. analysis tool or preprocessor execution) is completed:
```java
import java.io.File;
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;

import de.foellix.aql.Log;
import de.foellix.aql.config.ConfigHandler;
import de.foellix.aql.config.Tool;
import de.foellix.aql.datastructure.Answer;
import de.foellix.aql.system.System;
import de.foellix.aql.system.task.ITaskHook;
import de.foellix.aql.system.task.TaskInfo;

public class HookExample {
	public Collection<Answer> query(File appFile) {
		// Initialize aqlSystem
		System aqlSystem = new System();

		// Apply hook
		Tool awesomeDroid = ConfigHandler.getInstance().getToolByName("AwesomeDroid");
		ITaskHook hook = new AwesomeHook();
		List<ITaskHook> hooks = new ArrayList<>();
		hooks.add(hook);
		aqlSystem.getTaskHooksBefore().getHooks().put(awesomeDroid, hooks);

		// Execute a query
		return aqlSystem.queryAndWait("Flows IN App('" + appFile.getAbsolutePath() + "')");
	}

	private class AwesomeHook implements ITaskHook {
		@Override
		public void execute(TaskInfo taskinfo) {
			Log.msg("Awesome!", Log.DEBUG);
		}
	}
}
```