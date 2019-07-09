# Settings Dialog
![AppImageLauncher Settings](https://user-images.githubusercontent.com/1138094/60907876-1a1f4200-a26a-11e9-9225-2cb290807bc1.png)

# Settings File

Location: `~/.config/appimagelauncher.cfg`
Example:
```
[AppImageLauncher]
# destination = ~/Applications
# enable_daemon = true
```

## Options

destination: default place where the "integrated" applications should be placed.

enable_daemon: whether to automatically integrate applications on `destination` or not. If enabled a daemon will run on the backend to monitor file changes. 