Currently settings menu is not implemented, but [scheduled](https://github.com/JustLian/osu-python/issues/9) for the [first major update](https://github.com/JustLian/osu-python/milestone/2). To edit settings of your game right now follow this guide:

1. Navigate to folder `C:\osu-python\` (windows) or `/osu-pytho/` (linux)
2. Open file `config.json` with any file editor
3. Use scheme below to edit this file
```json
{
    "songs-folders": [
        "C:\\osu-python\\songs",
        "path-to-songs-folder-from-osu!-client"
    ],
    "keys": {
        "key1": 120, // id of a key
        "key2": 122
    },
    "skin": "skin-name", // for default skin use "default"
    "fps": 60,
    "mouse_buttons": true // true - enable mouse buttons; false - disable mouse buttons
    "bg_dim": 0.8 // background dim (value from 0 (no dim) to 1 (black background)
}
```

[Table of key ids](https://www.tcl.tk/man/tcl8.4/TkCmd/keysyms.html). Use value from second column (for letters use only lower register)