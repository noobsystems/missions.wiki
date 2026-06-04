1. Set up your own script and prepare the following folder structure:
   
   resources/  
   ├── [missions/](https://github.com/noobsystems/missions)  
   └── your-script/  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── client  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── server  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── shared.lua  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── [fxmanifest.lua](#fxmanifestlua)  
2. Register a [`Mission`](https://github.com/noobsystems/missions/wiki/Mission) in `shared.lua`
3. Create custom [`Tasks`](https://github.com/noobsystems/missions/wiki/Task) and adding them as sub-tasks to the [`Mission`](https://github.com/noobsystems/missions/wiki/Mission) or any [`CompositeTask`](https://github.com/noobsystems/missions/wiki/Higher%E2%80%90level-task) inside the Mission
    - [Define your Task on the client](https://github.com/noobsystems/missions/wiki/Client-definition)
    - [Define your Task on the server](https://github.com/noobsystems/missions/wiki/Server-definition)


### fxmanifest.lua
```lua
fx_version 'cerulean'
game 'gta5'
lua54 'yes'

author 'your name'
version '1.0.0'

dependencies {
    'missions'
}

shared_scripts {
    '@ox_lib/init.lua',
    '@missions/init.lua',
    'shared.lua'
}

files {
    '**.lua'
}
```