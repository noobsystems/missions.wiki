Like [missions](https://github.com/noobsystems/missions/wiki/Mission), there are multiple different composite tasks, which are higher-level tasks consisting of sub-tasks.

### CompositeTask
A CompositeTask is the most simple higher-level task that requires the player to execute all sub-tasks once in order they are defined.

```lua
local CompositeTask <const> = missions.require("tasks/CompositeTask")

CompositeTask:new(data)
    :withEquipment(equipment)
    :withRewards(rewards)
```
* data: `table`
    * tasks: [`Task[]`](https://github.com/noobsystems/missions/wiki/Task)
    * description?: `string`
* equipment: [`Equipment[]`](https://github.com/noobsystems/missions/wiki/Equipment)
* rewards: [`Rewards[]`](https://github.com/noobsystems/missions/wiki/Reward)

Return: instance of [`CompositeTask`](#CompositeTask) extends [`Task`](https://github.com/noobsystems/missions/wiki/Task)


### TaskRepeater
A TaskRepeater is a task that requires the player to execute all sub-tasks count times. If no count is defined, the sub-tasks are assigned endlessly until the task is cancelled (e.g. by interacting with the npc).

```lua
local TaskRepeater <const> = missions.require("tasks/TaskRepeater")

TaskRepeater:new(data)
    :withEquipment(equipment)
    :withRewards(rewards)
```
* data: `table`
    * tasks: [`Task[]`](https://github.com/noobsystems/missions/wiki/Task)
    * count?: `number`
    * description?: `string`
* equipment: [`Equipment[]`](https://github.com/noobsystems/missions/wiki/Equipment)
* rewards: [`Rewards[]`](https://github.com/noobsystems/missions/wiki/Reward)

Return: instance of [`TaskRepeater`](#TaskRepeater) extends [`CompositeTask`](#CompositeTask), [`Task`](https://github.com/noobsystems/missions/wiki/Task)


### TaskDispatcher
A TaskDispatcher is a task that starts a random one of its sub-tasks for each session without an active sub-task. Each sub-task can be executed only once at the same time. If there are no availible tasks, the session has to wait for the next Task to be completed by another session.  
Sub-tasks are dispatched endlessly until the TaskDispatcher is cancelled or all sub-tasks are completed once.

```lua
local TaskDispatcher <const> = missions.require("tasks/TaskDispatcher")

TaskDispatcher:new(data)
    :withEquipment(equipment)
    :withRewards(rewards)
```
* data: `table`
    * tasks: [`Task[]`](https://github.com/noobsystems/missions/wiki/Task)
    * description?: `string`
* equipment: [`Equipment[]`](https://github.com/noobsystems/missions/wiki/Equipment)
* rewards: [`Rewards[]`](https://github.com/noobsystems/missions/wiki/Reward)

Return: instance of [`TaskDispatcher`](#TaskDispatcher) extends [`CompositeTask`](#CompositeTask), [`Task`](https://github.com/noobsystems/missions/wiki/Task)


### ParallelTaskStarter
All sub-tasks of a ParallelTaskStarter task are getting started at the same time. The ParallelTaskStarter gets completed if all sub-tasks are completed.

```lua
local ParallelTaskStarter <const> = missions.require("tasks/ParallelTaskStarter")

ParallelTaskStarter:new(data)
    :withEquipment(equipment)
    :withRewards(rewards)
```
* data: `table`
    * tasks: [`Task[]`](https://github.com/noobsystems/missions/wiki/Task)
    * description?: `string`
* equipment: [`Equipment[]`](https://github.com/noobsystems/missions/wiki/Equipment)
* rewards: [`Rewards[]`](https://github.com/noobsystems/missions/wiki/Reward)

Return: instance of [`ParallelTaskStarter`](#ParallelTaskStarter) extends [`CompositeTask`](#CompositeTask), [`Task`](https://github.com/noobsystems/missions/wiki/Task)