A task represents an action or an assignment the player has to complete.
There are multiple different composite tasks, which are higher-level tasks consisting of sub-tasks.

<details>
<summary>TaskRepeater</summary>
A TaskRepeater is a Task that requires the player to execute all sub-tasks count times
If no count is defined, the sub-tasks are assigned endlessly until the Task is cancelled (e.g. by interacting with the Npc)

```lua
local TaskRepeater <const> = core.require("tasks/TaskRepeater")
TaskRepeater:new({
    count = 3,
    tasks = {
        ...
    }
})
```
</details>

<details>
<summary>TaskDispatcher</summary>
A TaskDispatcher is a Task that starts a random one of its sub-tasks for each Session without an active sub-task.
Each sub-task can be executed only once at the same time.
If there are no availible tasks, the Session has to wait for the next Task to be completed by another Session.
Sub-tasks are dispatched endlessly until the TaskDispatcher is cancelled or all sub-tasks are completed once.

```lua
local TaskDispatcher <const> = core.require("tasks/TaskDispatcher")
TaskDispatcher:new({
    tasks = {
        ...
    }
})
```
</details>

<details>
<summary>ParallelTaskStarter</summary>
All sub-tasks of a ParallelTaskStarter Task are getting started at the same time.
The ParallelTaskStarter gets completed if all sub-tasks are completed.

```lua
local ParallelTaskStarter <const> = core.require("tasks/ParallelTaskStarter")
ParallelTaskStarter:new({
    tasks = {
        ...
    }
})
```
</details>