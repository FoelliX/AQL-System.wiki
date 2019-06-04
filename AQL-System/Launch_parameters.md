# Launch Parameters
The AQL-System can be launched with the parameters mentioned in the table below.

| Parameter									| Meaning |
| ----------------------------------------- | ------- |
| `-help`, `-h`, `-?`, `-man`, `-manpage`	| Outputs a very brief manual, which contains a list of all available parameters. |
| `-query "X"`, `-q "X"`					| This parameter is used to assign an AQL-Query. `X` refers to this query. |
| `-config "X"`, `-cfg "X"`, `-c "X"`		| By default the `config.xml` file in the tool’s directory is used as configuration. With this parameter a different configuration file can be chosen. `X` has to reference the path to and the configuration file itself. |
| `-output "X"`, `-out "X"`, `-o "X"`		| The answer to a query is automatically saved in the `answers` directory. This parameter can be used to store it in a second file. `X` has to define this file by path and filename. |
| `-preferexecute`, `-pe`					| This parameter is used to force the execution of analysis tools even if a similar question has been asked before. |
| `-timeout "X"s/m/h`, `-t "X"s/m/h`		| With this parameter the maximum execution time of each tool can be set. If it expires a tool’s execution is aborted. `X` refers to this time in seconds (e.g. 10s), minutes or hours. |
| `-debug "X"`, `-d "X"`					| The output generated during the execution of this tool can be set to different levels. `X` may be set to: `error`, `warning`, `normal`, `debug`, `detailed` (ascending precision from left to right). Additionally it can be set to `short`, the output will then be equal to `normal` but shorter at some points. By default it is set to `normal`. |
| `-configwizard`, `-cw`					| If this parameter is applied the Config Wizard will be started at the beginning. |
| `-gui`									| If this or no parameters at all are provided the graphical user interface is started. It allows to formulate queries and display answers in a handy way. |
| `-backup`, `-b` | When this launch parameter is provided, the current storage of the AQL-System is backed up on start. |
| `-reset`, `-r` | By this parameter the storage of the AQL-System is resetted on start. Whenever a backup is scheduled as well, it will be generated before the reset. |