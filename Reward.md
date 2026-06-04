Rewards are granted to all players inside the current Session on the completion of a Task, including CompositeTasks and Missions.
You can also dynamically adapt the amount of the individual rewards one should get by using [`Session#modifyReward`](https://github.com/noobsystems/missions/wiki/Session#sessionmodifyreward).

You can define the Rewards for a Task when constructing it. Make sure to specify only one Reward element for each type of Reward, otherwise they will be overwritten.
```lua
local Mission <const> = missions.require("Mission")
local YourTask <const> = require(lib.context .. "/YourTask")

Mission:new(
    tasks = {
        YourTask:new():withReward(reward1, reward2, ...)
    }
):withReward(reward3)
```

The following Reward types are available:

### Item

```lua
local Item <const> = missions.require("rewards/Item")
Item:new(data)
```
* data: `table`
    * itemName: `string`
    * amount: `number`

### Items

Rewards of type `Items` allow you to give multiple items to the players in a Session by specifying an array of [`Item`](#item) rewards.

```lua
local Items <const> = missions.require("rewards/Items")
Items:new(items)
```
* items: [`Item[]`](#item)

Example usage:
```lua
Items:new({
    Item:new({
        itemName = "pizza_box",
        amount = 2
    }),
    Item:new({
        -- ...
    })
})
```

### Cash

```lua
local Items <const> = missions.require("rewards/Cash")
Cash:new(amount)
```
* amount: `number`