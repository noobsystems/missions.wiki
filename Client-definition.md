Create a new file inside the `client/` dictionary, e.g. `YourTask.lua`

```lua
-- client/YourTask.lua
local Task <const> = missions.require("tasks/Task")
local YourTask = lib.class("YourTask", Task)

function YourTask:constructor(data)
    data = data or {}
    self:super(data)
    self.coords = data.coords -- example for reading own parameters
    
    -- Here comes your code to be executed when a new instance of YourTask
    -- is getting created at any client (usually when your shared.lua
    -- file is getting loaded client-side on resource start)

    -- Add hooks to execute actions at specific events of a Task
    -- Valid events are "start", "complete", "cancel" or "end"
    self:addHook("start", function()
        -- Code in here gets executed if YourTask is started on the client
        -- Use this hook to create blips, props etc.

        -- Furthermore, here might be the right spot to start a loop or
        -- register a listener that checks if the local player has completed
        -- all required steps to complete YourTask. In this case, call 
        -- self:complete() to mark the Task as finished.
        self:complete()
    end)
    
    self:addHook("end", function()
        -- Code in here gets executed if YourTask is completed or cancelled
        -- Use this hook to remove blips, props etc. and stop completion-
        -- check loops created inside the start hook.
    end)
end

return YourTask
```


### Task#addHook()
Use hooks to execute actions at specific events of a Task, e.g. removing things like blips, props etc. that were created on `start` when the `end` event is triggered.
```lua
Task#addHook(event, payload)
```
* event: `string` built-in events: "start", "complete", "cancel" or "end", you can also use your own events
* payload: `function(...)`
    * ...?: `any` optional additional arguments (only relevant when using custom hooks)

In addition to the default hooks, you can also add hooks for your own events. Here's how to trigger events:
```lua
Task#emit(event, ...)
```
* event: `string`
* ...?: `any` optional additional arguments to pass to the hooks


### Task#complete()
When you're certain the player has completed all required steps, call `self:complete()` which marks the task as finished if [server-side validation](https://github.com/noobsystems/missions/wiki/Server-definition) succeeds.


### Task#cancel()
When you want to abort a running task, call `self:cancel()`. This cancels the task and removes the equipment. No rewards are granted.