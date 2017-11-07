## Example Workflow

WALKOFF workflows are defined in JSON and are composed of a number of different objects.  

Below is an example workflow: 

```json
{
    "name": "MyPlaybookName",
    "workflows": [
        {
            "name": "MyWorkflow",
            "start": "start",
            "steps": [
                {
                    "action": "repeatBackToMe",
                    "app": "HelloWorld",
                    "device": "hwTest",
                    "inputs": [
                        {
                            "name": "call",
                            "value": "Hello World"
                        }
                    ],
                    "name": "1",
                    "next": [],
                    "position":
                        {
                            "x": 250,
                            "y": 300
                        },
                    "uid": "01204c1451c44f99b828b2367690801b",
                },
                {
                    "action": "helloWorld",
                    "app": "HelloWorld",
                    "device": "hwTest",
                    "inputs": [],
                    "name": "start",
                    "next": [
                        {
                            "flags": [
                                {
                                    "action": "regMatch",
                                    "args": [
                                        {
                                            "name": "regex",
                                            "value": "(.*)"
                                        }
                                    ],
                                    "filters": [
                                        {
                                            "action": "length",
                                            "args": [],
                                            "uid": "fead248eba064defbf25b33cccc734fc"
                                        }
                                    ],
                                    "uid": "8f698454d6a74978a730f9f4e429e1f6"
                                }
                            ],
                            "name": "1",
                            "status": "Success",
                            "uid": "f54edf0644ae4bd4878de898bf3997a7"
                        }
                    ],
                    "position": {},
                    "uid": "704c94c112fa49c3a4a3b30cf1586fc2",
                }
            ],
            "uid": "81f0ae4aaf4b4eda905d35cbab0cd36d"
        }
    ]
}
```
### Workflow Tags

* `workflows` - container for workflows 
* `start` - name of the first step
* `steps` - container for step objects
* `uid` - uuid of an element
* `app` - app name
* `name` - name of the playbook, workflow, or step
* `action` - action name to be taken
* `device` - device name (configuration profile) to be used
* `inputs` - container for arguments;  Tags contained within are specific to each app
* `next` - container for conditional;  step=Step to jump to next if conditional is true
* `flags` - conditional statement object;  action=function to verify output against
* `args` - container for conditional arguments;  elements contained within are specific to function called
* `filters` - container for filter objects
* `status` - status to use for the next step.  Steps can return multiple success codes (default is "Success").
* `position` - position of the step node on the workflow editor
