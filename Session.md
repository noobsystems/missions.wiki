A session represents an active execution of a [Mission](https://github.com/noobsystems/missions/wiki/Mission) by a player and possible team mates.
Therefore, every mission has an associated session.
The only way to access a session is by using any of the [built-in server-side hooks](https://github.com/noobsystems/missions/wiki/Server-definition#taskaddhook) in a concrete task implementation.

### Adding team mates
To add a team mate to a session, you have to execute `missions.addTeamMate` (server-side only) before the mission is actually started (which is usually done by interacting with an NPC).

```lua
missions.addTeamMate(player, teamMate)
```
* player: `number` the player id of the leader, i.e. the protagonist of the mission who is then supposed to start the mission
* teamMate: `number` the player id of the team mate

### Session#storeData
You can use the session to store data in it and retrieve it at a later point in a task.

```lua
Session#storeData(task, key, value)
```
* task: `number` the task id the data item should be associated to
* key: `any` the key of the data item
* value: `any` the value of the data item

### Session#retrieveData
```lua
Session#getData(task, key)
```
* task: `number` the task id of the associated data item
* key: `any` the key of the data item
Return: the value associated to the key for the given task

### Session#addHook
You can also add hooks to a session.

```lua
Session#addHook(task, event, payload)
```
* task: the id of the task the hook should be associated to
* event: built-in events: "start", "complete", "cancel" or "end", you can also use your own events
* payload: function(session, ...)
    * session: [`Session`](https://github.com/noobsystems/missions/wiki/Session)
    * ...?: `any` optional additional arguments (only relevant when using custom hooks)

### Session#modifyReward
This function allows you to dynamically edit the amount of a reward that is specified for a task.
For example, for a pizza delivery job, you could use this to decrease the amount of cash a player gets in case the pizza was delivered too late.

```lua
Session#modifyReward(task, reward, itemName?, amount, reason)
```
* task: `number` the id of the task whose reward you want to edit
* reward: `string` the type of the reward you want to edit, i.e. "Cash", "Item" or "Items"
* itemName?: `string` in case you want to edit a reward with type "Items", you have to specify the name of the concrete item whose amount you want to edit
* amount: `number` the relative amount that should be added or removed from the original amount
* reason?: `string` the (optional) reason for the increase or decrease of the amount, will be displayed on the bottom screen of the player