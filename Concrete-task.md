A Task represents a single action to be executed by the player (e.g. driving to a location).

### To create a custom Task, you have to create new classes extending the Task definition provided by the API for the [client](https://github.com/noobsystems/missions/wiki/Client-definition) and [server](https://github.com/noobsystems/missions/wiki/Server-definition).

After you defined your Task, you can create a new instance of it and pass it as a sub-task to, for example, your [`Mission`](https://github.com/noobsystems/missions/wiki/Mission) or any other [`CompositeTask`](https://github.com/noobsystems/missions/wiki/Higher%E2%80%90level-task).

```lua
-- shared.lua
local Mission <const> = missions.require("Mission")
local TaskRepeater <const> = missions.require("tasks/TaskRepeater")

-- require your task (lib.context points to the client/server dictionary)
local YourTask <const> = require(lib.context .. "/YourTask")

Mission:new({
    name = "Your Mission",
    tasks = {
        TaskRepeater:new({
            count = 3,
            tasks = {
                
                -- You can use your Task inside any CompositeTask
                -- In this example your Task gets executed for three times
                YourTask:new(data)
                    :withEquipment(equipment)
                    :withRewards(rewards)
                
            }
        }),
        
        YourTask:new({
            description = "Execute YourTask one last time",
            coords = vec3(x, y, z)
        })
        
    }
})
```
* data: `table`
    * description?: `string`
    * ... (your own parameters)
* equipment: [`Equipment[]`](https://github.com/noobsystems/missions/wiki/Equipment)
* rewards: [`Rewards[]`](https://github.com/noobsystems/missions/wiki/Reward)

Return: instance of `YourTask` extends [`Task`](https://github.com/noobsystems/missions/wiki/Task)