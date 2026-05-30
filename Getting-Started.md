# Getting Started

To create your own missions, you first need to set up your own script. This wiki will guide you through the entire process step by step. Start by creating your script and preparing the following folder structure:


resources/  
├── [missions/](https://github.com/noobsystems/missions)  
└── your-script/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── client/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── server/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── [shared.lua](#)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── [fxmanifest.lua](#fxmanifest.lua)  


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