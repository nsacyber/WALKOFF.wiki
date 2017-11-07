# Workflow Components

## Steps 
Steps are the fundamental units of execution. They encompass a specific action which is taken as well as containing the information about what should happen, if anything, one that step is completed. Each app has a set of defined actions, all of which can be made into a step. If some error occurs during the execution of the action, a step can contain a list of steps to to recover or otherwise handle the error.

To execute a step, the workflow must provide any required inputs the app's action. On the successful conclusion of the step's execution, it selects the next step to take, by determining the first Next Step element in which all of the Next Step's conditionals evaluate to be true. If no suitable Next Steps are found, then no further action is taken.

## Next Steps
A Next Step object combines the name of the next Step to be executed with a list of Flags which must all evaluate to be true for a Step to progress to the step named in the Next Step. If no flags are provided, then the step named will act as a default or catch-all Step, and the step will always progress to the named Step. A step can result in a variety of status codes. These can be custom created,but the default statuses are "Success", "UnhandledException", and "InvalidInput". These status codes can be used with next steps to control execution flow.

## Flags
Flags are conditions which much be met before a step progresses to another. The condition which must be met is selected from a list functions defined in the core/flags directory. Each flag takes zero or more arguments and an input. When executing a workflow, the input to a flag is the output from the previous step. Additionally, data can be filtered or otherwise transformed through a Filter before being evaluated. Each flag can have its own list of filters, the output of the first being used as the input to the second and so on.

## Filters
Filters allow data to be transformed before being passed into a Flag condition. The filter must be selected from a list of filters currently implemented in the core/filters directory.
