# Regular Settings
At the top of [`config.yml`](https://github.com/Purple-Palm/Universal-Discord-Rich-Presence/blob/433b66595f6c38ae3be0bbc3ad07ba758db636ff/config.yml) you can find two (for now) settings.
***
***

### `default_app_id`
```yaml
default_app_id: ""
```
This setting is responsible to contain an Application Id to use it in two circumstances: 
1. As a fallback application ID to carry RPC status if there's no specific application id specified for particular program
2. As a main application ID to use in case of `force_default_id` set to `true`

### `force_default_id`
```yaml
force_default_id: false
```
Set to `false` by default
When set to `true`, it forces all RPC statuses to use `default_app_id` regardless.

# Add New Status
### Template
```yaml
template:
   TheProgram: # Like a short program name or ID (e. steam: , SPOTIFY: , VSCode: , EpicGamesLauncher)
    name: The Program # Name that will be displayed in the console 
    enable: true # Enable/Disable detection and display of this program
    executable: Program.exe # Program Executable process that is detected when focused
    app_id: 111111111111111111 # Discord Application Id to display Rich Presence
    discord_rpc: 
      details: Very good program # First line (May serve as about info)
      state: Enjoying using Program # Second line (May serve as action in program)
      large_image: large_image # id specified in dev portal for big image
      large_text: Large Image # Description text that pop up on mouse hover
      small_image: small_image # id specified in dev portal for corner image
      small_text: Small Image # Description text that pop up on mouse hover
    custom_rpc_executable_path: "your\\path\\to\\script\\TheProgramRPCScript.py" # custom_rpc_exe
```
## Setup
Copy the template to a new spot somewhere under the `programs:` key

Then come up with id and rename `TheProgram:` into it. It can be like a shot name of the program (e. steam: , SPOTIFY: , VSCode: , EpicGamesLauncher)

Set the display name of the program in `name:` key

If you want it to work right away then don't touch `enable: true`

Now let's set your `executable`. In this key you should put the name of the executable file of the process you want to detect and display status of.
You can find it in the task manager while running the program. Put it with the `.exe` file type at the end.

`app_id` You can get it on [Discord Developer Portal](https://discord.com/developers/applications/) by creating an application and copying it's id.

***

### 🎨 `discord_rpc` Part
Under this key you can remove some of the keys to leave only ones that needed.

`details:` and `state:` are for the text in the status. If both used, `details` text will be first line and `state` - second.

`large_image:` and `small_image:` are for displaying image in the status. 
* `large_image` will be also displayed by the nickname in the voice chat.
* `small_image` will be displayed at the bottom right corner of the large image.
To set these images you can use direct link to the image (like imgur: https://i.imgur.com/eWDtRim.png)

But for convenience and stability you can upload images on [Discord Developer Portal](https://discord.com/developers/applications/) in **Rich Presence** tab -> **Art Assets** (It takes a while to upload). Then you put that short name into the key to display it in small or large image

`large_text` and `small_text` are for the text that is displayed when you hover over the image respectively.

***

### 🛸 `custom_rpc_executable_path` Part
If you have your own script that displays RPC, you can put execution path for that script. It will be launched when specified program will be detected in focus. Also use executable commands like `python` to run python scripts.

If you use this method you don't have to specify `discord_rpc` stuff.