A task represents a concrete single action to be executed by the player (e.g. driving to a location).

To create such a Task, you have to extend the Task definition provided by the API on the client and/or server like shown below.

```lua
-- client/YourTask.lua
local Task <const> = missions.require("tasks/Task")
local YourTask = lib.class("YourTask", Task)

function YourTask:constructor(data)
    data = data or {}
    self:super(data)
    self.coords = data.coords -- example for reading own parameters
    
    -- ... (your code to be executed on task creation on client or server)
    
    self:addHook("complete", function(session)
    end)
    
    self:complete()
end

function YourTask:validate()
end
```

```lua
-- server/YourTask.lua
local Task <const> = missions.require("tasks/Task")
local YourTask = lib.class("YourTask", Task)

function YourTask:constructor(data)
    data = data or {}
    self:super(data)
    self.coords = data.coords -- example for reading own parameters
    
    -- ... (your code to be executed on task creation on client or server)
    
    self:addHook("complete", function(session)
    end)
end

function YourTask:validate()
end
```

After you defined your task, you can create a new instance of it and, for example, pass it to your mission.

```lua
-- shared.lua
local YourTask <const> = require(lib.context .. "/YourTask")

YourTask:new(data)
    :withEquipment(equipment)
    :withRewards(rewards)
```
* data: `table`
    * description?: `string`
    * ... (your own parameters)
* equipment: [`Equipment[]`](#)
* rewards: [`Rewards[]`](#)

Return: instance of [`YourTask`](#) extends [`Task`](#)