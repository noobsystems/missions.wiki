### Constructing missions

A mission is the top-level job, heist or scenario a player (or team) starts, which groups one or more tasks into a single structured activity with optional NPC start/stop interaction, equipment, and rewards. It completes when all of its sub-tasks are completed.

Missions must be declared inside `shared.lua` because the api needs access to them on both the client and server.


```lua
local Mission <const> = missions.require("Mission")

Mission:new(data)
    :withEquipment(rewards)
    :withRewards(equipment)
```

* data: `table`
    * name: `string`
    * tasks: [`Task[]`](https://github.com/noobsystems/missions/wiki/Task)
    The list of sub-tasks, i.e. the actual steps/activities a player has to perform to complete the mission
    * icon?: `string`
    https://fontawesome.com/search
    * description?: `string`
    * npc?: [`Npc`](https://)
    Options for starting and ending this Mission will be added to the passed Npc instance. If one Npc object is used for multiple Missions, the options to start the Missions will be grouped together to this Npc. When a Mission is startet all other Npcs will disapear and the Npc of the active Mission will receive an option to end the Mission.
    
* rewards?: [`Reward[]`](https://)
* equipment?: [`Equipment[]`](https://)

Returns: instance of `Mission` extends [`CompositeTask`](), [`Task`]()

### Manually starting missions
If you don’t want to use the built-in npc for starting and canceling missions, you can also start and cancel missions manually. To do this, store the mission in a global variable and call the `start()` or `cancel()` function on your mission instance in a client-side-only file:
```lua
-- shared.lua
MyMission = Mission:new(data)

-- client.lua
MyMission:start()
MyMission:cancel()
```