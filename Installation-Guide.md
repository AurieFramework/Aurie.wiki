Welcome to the Aurie wiki, here's how you get started:
## Installation Guide (end-user)
[Click here for an image](https://files.catbox.moe/tyv8ci.png)
## Visual Studio project setup guide
[Click here for an image](https://files.catbox.moe/vb0yc1.png)

Note: You can zoom into the images, they're high resolution.

---
## Setting up on Linux under Wine
While Aurie is designed as a Windows-only framework, getting it to run under a Linux distribution of your choice is possible, provided you have access to [Wine](https://www.winehq.org/) - there are however multiple caveats and gotchas in such environments:
- AurieInstaller fails to proxy game executables correctly
  - While the registry is properly set-up, Wine environments seem to ignore [Image File Execution Options](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/xperf/image-file-execution-options) for any given executable. 

In order for Aurie to initialize correctly, use the following command line:
```sh
$ pwd
/home/user/Desktop/example_game
$ wine ./mods/AurieLoader.exe game.exe --debug
```
Providing the ``--debug`` flag to GameMaker is necessary as of writing. Not including it will cause Aurie to indefinitely wait for the game window, halting any execution.

These steps are derived from ``@ramennnoodle``'s endeavor documented on the Arch Wizards Discord server.

