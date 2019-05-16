# Welcome to AppImageLauncher

**Hello and welcome to AppImageLauncher!**

This little tool is designed to improve your AppImage experience on your computer.

When you run AppImageLauncher for the first time, AppImageLauncher will ask you a few questions on your preferences so you can custom tailor the user experience to your own needs. Previously AppImageLauncher had just made assumptions on what is most useful for users, but the tool has evolved quite a bit since, and users often asked whether they could modify some bits. Therefore, we added this little first-run assistant.

Of course, you can always change the settings again. Please refer to [Configuration](Configuration).

## Available settings

### Ask me whether to move new AppImages into a central location

**Default: yes**

AppImageLauncher's default integration scheme is to move AppImages into a central location, by default `~/Applications`. This way, your AppImages don't get lost in huge Downloads directories or other places where you won't find them again.

Since AppImageLauncher sets up everything so that you can e.g., delete your AppImages from your desktop's apps launcher, this might not seem like a big deal. But it's still cleaner to move them into a dedicated directory. There, you can find all your AppImages then, and take advantage of them being *one app = one file*. You can copy them from one computer to another, you can copy them to USB disks and share them with friends or use them at a school, university or workplace computer, ...

We chose `~/Applications` as the location (i.e., a directory called `Applications` in your home directory) since the fact they're AppImages is just an implementation detail to the user. Other projects are welcome to use this place, too. In fact, we have plans to propose this as a standard some time.


### Integration target destination

**Default: `~/Applications`**

If you enable (or leave enabled) the above setting to ask whether to move your AppImages to a central location, this setting allows you to set a custom destination location where AppImageLauncher should store your AppImages.

Press "Customize" in order to pick a new destination. To reset to the default value, just use the "Restore Defaults" button on the bottom of the dialog, and AppImageLauncher will display (and use) the default value again (indicated by `(default)`).

**Note: The directory might change over time, and it's recommended to leave the default setting.**