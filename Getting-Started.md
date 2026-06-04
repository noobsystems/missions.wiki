To create your own Mission, you first need to set up your own script. This wiki will guide you through the entire process step by step. Start by creating your script and preparing the following folder structure:

1. Create your script and prepare the following folder structure
2. Register a Mission in `shared.lua` with sub-tasks
3. Create custom Tasks
    - Define your Task on the client
    - Define your Task on the server
    - Add your Task to the Mission or any CompositeTask inside the Mission

resources/  
├── [missions/](https://github.com/noobsystems/missions)  
└── your-script/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── [client/](https://github.com/noobsystems/missions/wiki/Client-definition)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── [server/](https://github.com/noobsystems/missions/wiki/Server-definition)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── [shared.lua](https://github.com/noobsystems/missions/wiki/Mission)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── [fxmanifest.lua](#fxmanifestlua)  


## fxmanifest.lua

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