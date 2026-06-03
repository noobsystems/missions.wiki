Create a new file inside the `server/` dictionary, e.g. `YourTask.lua`

```lua
-- server/YourTask.lua
local Task <const> = missions.require("tasks/Task")
local YourTask = lib.class("YourTask", Task)

function YourTask:constructor(data)
    data = data or {}
    self:super(data)
    self.coords = data.coords -- example for reading own parameters
    
    -- Here comes your code to be executed when a new instance of YourTask
    -- is getting created at the server (usually when your shared.lua
    -- file is getting loaded server-side on resource start)

    -- Add hooks to execute actions at specific events of a Task
    -- Valid events are "start", "complete", "cancel" or "end"
    self:addHook("start", function(session)
        -- Code in here gets executed if YourTask is started on the server
        -- Do only affect the current Session

        -- Furthermore, here might be the right spot to start a loop or
        -- register a listener that checks if the local player has completed
        -- all required steps to complete YourTask, e.g. when the player
        -- moved an item into an inventory (in this case you could use the
        -- swapItemsHook from ox_inventory, for example). In this case, call 
        -- self:complete() to mark the Task as finished.
        self:complete(session)
    end)
    
    self:addHook("end", function(session)
        -- Code in here gets executed if YourTask is completed or cancelled
        -- Do only affect the current Session
    end)
end

-- This function gets triggered when a Task is completed on the client
-- For safety's purpose, check here to make sure the given player can
-- actually complete the task. In this case return true. Otherwise,
-- return false to prevent the task from completing.
function YourTask:validate(source)
    -- e.g. add a distance check to validate Task completion
    local ped <const> = GetPlayerPed(source)
    local coords <const> = GetEntityCoords(ped)
    return #(coords - self.coords) < 5
end

return YourTask
```


### Task#addHook()
Use hooks to execute actions at specific events of a Task, e.g. removing things like blips, props etc. that were created on `start` when the `end` event is triggered.
```lua
Task#addHook(event, payload)
```
* event: `string` built-in events: "start", "complete", "cancel" or "end", you can also use your own events
* payload: `function(session, ...)`
    * session: [`Session`](https://github.com/noobsystems/missions/wiki/Session)
    * ...?: `any` optional additional arguments (only relevant when using custom hooks)

In addition to the default hooks, you can also add hooks for your own events. Here's how to trigger events:
```lua
Task#emit(event, session, ...)
```
* event: `string`
* session: [`Session`](https://github.com/noobsystems/missions/wiki/Session) the Session to trigger the event for
* ...?: `any` optional additional arguments to pass to the hooks


### Task#complete()
When you're certain the player has completed all required steps, call `self:complete()` to mark the task as finished. This will remove the equipment and grant rewards.
```lua
Task#complete(session)
```
* session: [`Session`](https://github.com/noobsystems/missions/wiki/Session) the Session associated to the task to be completed


### Task#cancel()
When you want to abort a running task, call `self:cancel()`. This cancels the task and removes the equipment. No rewards are granted.
```lua
Task#cancel(session)
```
* session: [`Session`](https://github.com/noobsystems/missions/wiki/Session) the Session associated to the task to be cancelled