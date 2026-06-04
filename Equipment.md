Equipment is granted to all players inside the current Session (or only its leader) on the start of a Task, including CompositeTasks and Missions. If the Task is ending, the Equipment gets removed from the equiped players automatically. If the Equipment isn't `consumable` but cannot be removed from the players, they don't receive a [`Reward`](https://github.com/noobsystems/missions/wiki/Reward) for the affected Task.

You can define the Equipment for a Task when constructing it. Make sure to specify only one Equipment element for each type of Equipment, otherwise they will be overwritten.
```lua
local Mission <const> = missions.require("Mission")
local YourTask <const> = require(lib.context .. "/YourTask")

Mission:new(
    tasks = {
        YourTask:new():withEquipment(equipment1, equipment2, ...)
    }
):withEquipment(equipment3)
```

The following Equipment types are available:

### Item

```lua
local Item <const> = missions.require("equipment/Item")

Item:new(data)
```
* data: `table`
    * itemName: `string`
    * amount: `number`
    * consumable?: `boolean` (default: `false`)
    * leaderOnly?: `boolean` (default: `false`)

### Items

Equipment of type `Items` allow you to give multiple items to the players in a Session by specifying an array of [Item](#item) equipments.

```lua
local Items <const> = missions.require("equipment/Items")

Items:new(items)
```
* items: [`Item[]`](#item)

Example usage:
```lua
Items:new({
    Item:new({
        itemName = "pizza_box",
        amount = 2,
        consumable = true,
        leaderOnly = true
    }),
    Item:new({
        -- ...
    })
})
```

### Vehicle

When a vehicle spawns, the session leader is teleported to the driver's seat. To prevent the spawn point from being blocked, vehicles within a certain radius have no collision.

```lua
local Vehicle <const> = missions.require("equipment/Vehicle")

Vehicle:new(data)
```
* data: `table`
    * model: `string` the [vehicle model](https://docs.fivem.net/docs/game-references/vehicle-references/vehicle-models/)
    * vehicleType: `string` the vehicle type of the model, can be one of `automobile`, `bike`, `boat`, `heli`, `plane`, `submarine`, `trailer` or `train`
    * coords: `vec4` the spawn location