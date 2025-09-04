# batocera-configuration-notes
Some notes about my x86_64 batocera installation

MangoHud configuration:
Start MangoHub hidden and bind to F10 to show/hide (using evmapy)
```
global.hud_custom=no_display\n\ntoggle_hud=F10\nposition=bottom-right\nbackground_alpha=0.9\nlegacy_layout=false\ncustom_text=%GAMENAME%\ncustom_text=%SYSTEMNAME%\ncustom_text=%EMULATORCORE%\nfps\ngpu_name\nengine_version\nvulkan_driver\nresolution\nram\ngpu_stats\ngpu_temp\ncpu_stats\ncpu_temp\ncore_load\ncpu_list=0
```

EVMAPY Hotkeys combination launched on game start (some emulators don't use evmapy)

File
'/userdata/system/configs/evmapy/any.keys'

Hotkey + L3 : Show/Hide Mangohud

Hotket + R3 (2 seconds hold): Reboots batocera (when some emulators hangs on exit)

Hotkey + right stick up/down: Volume UP / Volume Down

```
{
    "actions_player1": [
        {
            "trigger": ["hotkey", "l3"],
            "type": "key",
            "target": ["KEY_F10"],
            "description": "Show / Hide MangoHud"
        },
        {
            "trigger": ["hotkey","r3"],
            "type": "exec",
            "hold": 2,
            "target": ["unclutter-remote -h && reboot"]
        },
        {
            "trigger": ["hotkey","ABS1Y:max"],
            "type": "exec",
            "target": ["amixer sset Master 5%-"]
        },
        {
            "trigger": ["hotkey","ABS1Y:min"],
            "type": "exec",
            "target": ["amixer sset Master 5%+"]
        }
        ]
}
```
