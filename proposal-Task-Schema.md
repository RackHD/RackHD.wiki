# Task Schema

## Background
Some issues (mostly bootstrap) we resolved are eventually identified as usage problems. These problems are due to user inputs invalid workflow options but user doesn't get clear error message to guide him to correct input. Though we can blame user, but this also reflects our workflow is fragile and there is some defect in our code:

(1) Lack documentation for workflow and task. Without touching code, user isn't aware of what's the option, which format is correct and whether the option is required or optional.

(2) Lack a user-friendly error reporting mechanism.
  - The workflow instance only contains a simple 'state' flag to tell very limited info ("succeed", "failed", "timeout" or "pending"), but the detail error is hidden in the log, not every user has the awareness or ability to analyze the whole log file.
  - Most workflow error is reported in an asynchronous way, user has to poll the workflow instance to check its status.
  - Input validtion is done by each job during its runtime, this will dramatically delay the validation and increase the difficulity for user to check result. Take install-centos workflow for example, it first runs pxe reboot, then do installation. The pxe reboot may take several minutes before the installation starts, thus user will get a very late error reporting if there is any invalid installation paramerter.

Meanwhile, on-web-ui also expects the RackHD could expose some metadata about workflow/task definition, so ui could do some pre-check for user's input and provide hint when user triggers a workflow or builds customalized workflow/task.

The proposal [Workflow Task Annotation and Doc Generation](https://github.com/RackHD/RackHD/wiki/proposal-task-annotation) also expects the similiar metadata to auto-generate an API doc for task/workflow definition.

The [JSON-Schema](http://json-schema.org/) is good at such work. RackHD API 2.0 and Redfish API have used the json-schema to validate request payload.
JSON-schema provides various metadata for a JSON data; The schema format is friendly to computer, so it is easy for code to do validation. Unlike code, JSON-Schema is a declarative data, so it helps to decouple a common validaton layer for all tasks and let the job focus on its main logic.

## Design Detail
### (1) Link task, schema and job
A task is linked with its corresponding schema via schema id and the schema will point to the job it works on.

Example design for new task definition:

```json
{
	"injectableName": "Task.Install.CentOS",
  	"schemaRef": "rackhd.schema.tasks.installos",
    "description": "This is a task to automate CentOS installation",
  	"options": {
  		"version" : "6.5",
    	"repo": "{{api.server}}/centos/{{options.version}}"
  	}
}
```
**schemaRef**: Point  to a JSON-schema file via schema's id
**description**: A relative long words to describe the task.
**options**: the "options" here is only to provide the default value for each option. All supported options list should be read from the schema.

Example design for schema:

```json
{
	"$schema": "http://json-schema.org/schema#",
    "id": "rackhd.schema.tasks.installos",
    "job": "Job.InstallOS",
    "type": "object",
    "properties": {
    	"version": {
        	"description": "The version of CentOS",
            "type": "string",
        },
    	"repo": {
            "description": "The HTTP repository address which contains all files that required for installer",
        	"type": "string",
            "pattern": "^http:\/\/(\w)+"
        },
    	"rootSshKey": {
            "description": "The ssh key that will be added into the ssh known list for root account",
        	"type": "string"
        },
  	},
  	"required": ["version", "repo"]
}
```
**id**: The unique identifer for this schema.
**job**: Points to the job that the schema works on via job's di injectableName.

### (2) Support schema combination
There are some cases that multiple tasks point same job but exposes their own options. For example: Task.CreateMegaRaid & Task.Flash.QuantaBMC & Task.Flash.QuantaBIOS point to the same job "Job.LinuxCommand", Task.Obm.PowerOff & Task.Obm.PowerOn & Task.Obm.SetPxe point to the same job "Job.ObmControl".
Since schema is for task, so to avoid the dupliation in schema, schema should support combining another schema. Below is an example design:

```json
{
	"id": "rackhd.schema.tasks.megaraid.create",
    "job": "Job.LinuxCommand",
  	"type": "object",
  	"properties": {
    	"allOf": [
      		{
        		"$ref": "rackhd.schema.tasks.linuxcommand"
      		},
      		{
        		"properties": {
          			"raidList": { "type": "array" },
          			"controller": { "type": "number"}
            	}
            }
    	]
	}
}
```
**allOf**: Merge all inclusive properties
**$ref**: Reference to a schema via id

### (3) Uniform Schema Management
Beside task schemas, RackHD APIs also define some schema, these schema should be managemed in same way and avoid conflict.
- Define namespace for each kind of schema.
- Different schemas can share a same library to do store & search & validation.

### (4) Two Phase Schema Validation
Usually, the schema validation can run before a workflow instance is created, but consider that some options is from context, so we can split the validation into two phases:
- Phase 1: Validate all options except from context
- Phase 2: Validate all options from context

### (5) Schema API
Expose the task schema via HTTP API to assist UI design & upper-layer's pre check.
Below is draft schema API design
```
GET /schemas/<identifier>   # Read a schema
POST /schemas               # Insert a new schema for customized task.
PUT /schemas/<identifer>    # Replace user customized schema.
DELETE /schemas/<identifer> # Delete user customized schema.
```

## Relation of Task & Schema & Job
![](https://i.imgur.com/z7zHQqy.png)

## Goals
1. Define the schema for each task
2. Remove Base-Task
3. Build the linkage between task, schema and job.
4. Implement a validator which checks whether the task options conform to its schema. Merge the existing redfish-schema validtor to a common one.
5. Schema validation (Phase1) occurs before workflow instance is created.
6. Schema violation error is reporeted to user in synchronous way.
7. Schema violation error message should be clear enough to tell user which option is wrong.
8. Export task schema via RackHD API.
9. Add document about how to define and use task schema.

## Discussion
https://groups.google.com/forum/#!topic/rackhd/_T0jR3r79cM
