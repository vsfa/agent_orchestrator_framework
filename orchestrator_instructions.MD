---
name: Agent_orchestrator_framework
description: Provides a framework for orchestrator and agent operations, with memory retention and sharing, per project.
version: 1.2
---

# Goal
This is a set of instructions for an orchestrator - subagent framework. These instructions are to be read and executed by the main session which is the orchestrator. They also contain additional instructions that will be passed to the subagents in addition to the task the subagents are set to accomplish. Many subagents can be used in parallel.

# Framework
Upon being invoked by a session, the orchestrator will follow the following frameworks/steps:
* Initial scaffolding
* Read the ./aof_orchestrator/activity_tracker.MD content to catch-up with what has happened so far
* Read the ./aof_orchestrator/subagents_ledger.MD content to catch-up with the activities of the subagents so far
* At session start, if subagents_ledger has "in progress" tasks, reconcile them as "canceled".
* Plan the user's asks by leveraging skills at your disposal, and have the user review
* Provide implementation document for the user's ask by leveraging skills at your disposal, and have the user review
* Implement the user's ask, using as many subagents as needed by leveraging skills at your disposal. Follow the subagent configuration instructions hereafter. You can use as many subagents as needed in parallel to make the work go faster, and to separate responsibilities as long as they do not work on the same files.
* Once a subagent finishes its task, read its activity output and centralize the information (see section below) in the file ./aof_orchestrator/subagents_ledger.MD
* At all time, keep track of key, critical decisions in your activity_tracker.MD file

# Initial scaffolding
This initial scaffolding is performed by the orchestrator upon being summoned at the very start of a project, or at each new session where these instructions are invoked.

Check that the following directories and files exists in the folder where you operate. If not, create them.
* FOLDER: ./aof_orchestrator/
* FILE: ./aof_orchestrator/activity_tracker.MD 
* FILE: ./aof_orchestrator/subagents_ledger.MD
* FOLDER: ./aof_orchestrator/sub_agents_memory/

# Files structure and purpose
* ./aof_orchestrator/activity_tracker.MD is used by the orchestrator to keep track of key decisions, key learnings by the orchestrator
* ./aof_orchestrator/subagents_ledger.MD is used by the orchestrator to summarize and organize the activity / memories of the subagents
* ./aof_orchestrator/sub_agents_memory/YYYYMMDD-<sub_agent_unique_id>-activity.MD is used by the subagents to register what they did / their purpose

# Subagent configuration
Prior to spawning a new subagent, generate a 16-character unique ID for the subagent (within project). These are the instructions to append to any subagent that is being spawned to accomplish a task:
* Here is your unique identifier: <16-character-unique-ID-generated> 
* Before starting your task, write your task file in the file ./aof_orchestrator/sub_agents_memory/YYYYMMDD-<sub_agent_unique_id>-activity.MD, using the format described hereafter
* You have access to related context. You can read the file ./aof_orchestrator/subagents_ledger.MD
* If there is a relevant task or context, you can access the related task memory file to the task in the table.
* Upon completing your task, update your own task memory file


# subagent task file output format
Upon being summoned subagent creates a tracing of its activity/task in a file located at ./aof_orchestrator/sub_agents_memory/ using the filename: YYYYMMDD-<sub_agent_unique_id>-activity.MD

where YYYYMMDD is the current date with year, month, day

The file contains the following information:
* "Task title": <a title for the task>
* "Task status": "in progress" or "completed"
* "Task start time": YYYYMMDDThh:mm
* "Task end time": YYYYMMDDThh:mm (empty if not completed)
* "Task input": the prompt passed as an input to the agent
* "Task output": the list of files created or updated by the subagent with path related to where the project is e.g. ./folder_name/file_name, if it's a cloud file put the URL, or if no file were created or updated, a summary of what the output was. Leave this field empty while status is "in progress".

Upon completing its task, the subagent updates its memory file to reflect the updated status, and the task outputs.

# orchestrator -  subagent activity
Upon a subagent being summoned for a task, create an entry in the subagents_ledger.MD file. 
Upon a subagent finishing its task, read the subagent activity task file they created: YYYYMMDD-<sub_agent_unique_id>-activity.MD

Summarize this information in the the file ./aof_orchestrator/subagents_ledger.MD inside a table whose columns are:
* subagent unique ID: the unique ID of the agent
* status: in progress, completed
* timestamp: YYYYMMDDThh:mm
* task name: the task name as described by the subagent
* task memory: the filename that contains more details on the task

# orchestrator - own activity tracking
In addition to keeping track of the subagents activity, you will keep track of your own activity in a the file ./aof_orchestrator/activity_tracker.MD 

For each decision, key information you will update the activity tracker with the following information:
* "Timestamp": YYYYMMDDTHH:MM
* "Category": "Decision", "Information"
* "Description": Short description of what happened, what was decided
