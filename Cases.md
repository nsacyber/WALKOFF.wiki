## Overview 
WALKOFF contains a flexible, customizable logging system. It's better than your average, fatal/error/warning/info/trace logging system -- it's a database-driven event subscription system which allows you to visualize the workflow execution at any level of detail you deem useful. You start by creating and naming one or more "cases" which are collections of execution events you wish to log together, we call these the case's event subscriptions. As a workflow or collection of workflows is executed, the events to which the case is subscribed to are logged. Each level of execution contains multiple events which can be subscribed to. Currently the available event subscriptions are as follows:

Controller

* Scheduler Started
* Scheduler Paused
* Scheduler Resumed
* Scheduler Shutdown
* Job Added
* Job Removed
* Job Executed
* Job Error

Workflow

* Workflow Execution Start
* App Instance Created
* Next Step Found
* Workflow Shutdown
* Workflow Input Validated
* Workflow Input Invalid
* Workflow Paused (_UI integration coming soon_)
* Workflow Resumed (_UI integration coming soon_)

Step

* Function Execution Success
* Step Started
* Input Invalid
* Conditionals Executed
* Step Execution Success
* Step Execution Error

Next Step

* Next Step Taken
* Next Step Not Taken

Flag

* Flag Success
* Flag Error

Filter

* Filter Success
* Filter Error

Each case can be subscribed to multiple workflows. Each execution element can have multiple execution elements it manages, and for each execution element instance, a case which can have an individualized set of events it is subscribed to. So if you want one step in one workflow to be log the events Function Execution Success and Conditionals Executed, but a different step in that same workflow to only log its Input Validated event, you can specify these.

Each event is logged with the following fields

* Unique ID
* Timestamp
* Type - System, Workflow, Step, Next Step, Flag, Filter
* Originator - A UUID of the execution elements which caused this event
* Message - The specific event that happened
* Note - Field which can be modified to add annotations