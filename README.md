# AGENT ORCHESTRATOR FRAMEWORK
This is my attempt at creating an orchestrator - subagent framework. This framework:
* scafolds a folder and file structure for agent to interact
* ensures traceability of what subagents accomplish
* enables shared memory and re-usability of context as needed by subagents, to avoid context bloatedness, and unnecessary re-invention of the wheel by subagents

# Installation
Clone this repo in a folder of your chosing, then in your project's claude.MD file add the following line:

`# Instructions`

`You will use the framework, as described in @../agent_orchestrator_framework/orchestrator_instructions.MD`

This is assuming that you clone the git repository at the same folder level as your project, i.e. same parent folder.
- parent_folder\
  - agent_orchestrator_framework\
  - your_project\