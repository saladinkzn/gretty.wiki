When you insert `apply plugin: 'gretty-farm'` to "build.gradle", Gretty plugin facilitates the project with the following gradle tasks:

[cols="3,3,1,1,1", options="header"]
|===
| Tasks
| Purpose
| Stopped by 
| Uses WAR 
| Debug

| link:farmRun-task[farmRun], link:run-task[run]
| Starts web-apps of default farm
| keypress
| no
| no

| link:farmRunDebug-task[farmRunDebug], link:debug-task[debug]
| Starts web-apps of default farm
| keypress 
| no
| yes

| link:farmRunWar-task[farmRunWar]
| Starts web-apps of default farm
| keypress 
| yes
| no

| link:farmRunWarDebug-task[farmRunWarDebug]
| Starts web-apps of default farm
| keypress 
| yes
| yes

| link:farmStart-task[farmStart]
| Starts web-apps of default farm
| farmStop
| no
| no

| link:farmStartDebug-task[farmStartDebug]
| Starts web-apps of default farm
| farmStop
| no
| yes

| link:farmStartWar-task[farmStartWar]
| Starts web-apps of default farm
| farmStop
| yes
| no

| link:farmStartWarDebug-task[farmStartWarDebug]
| Starts web-apps of default farm
| farmStop
| yes
| yes

| link:farmStop-task[farmStop]
| Stops web-apps of default farm
| -
| -
| -

| link:farmRestart-task[farmRestart]
| Restarts web-apps of default farm
| -
| -
| -

| link:farmBeforeIntegrationTest-task[farmBeforeIntegrationTest]
| Starts web-apps of default farm before integration tests
| farmAfterIntegrationTest
| no
| no

| link:farmAfterIntegrationTest-task[farmAfterIntegrationTest]
| Stops web-apps of default farm after integration tests
| -
| -
| -
|===
