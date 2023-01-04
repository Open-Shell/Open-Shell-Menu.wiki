## General
#### How do I install just Open-Shell Menu or just Classic Explorer?
After you agree to the license terms, the installer will ask which features you want to be installed. Simply uncheck the components you don't want to install.

#### What is the safest way to uninstall Open-Shell?
To safely uninstall Open-Shell, follow these steps:
1. Stop the Start menu process if it is installed (right-click on the Start button and select “Exit”).
2. Open a new File Explorer window
3. Make sure the toolbar is hidden (if you uninstall while the toolbar is visible, the menu bar in Explorer will get stuck in the visible state and you won’t be able to hide it).
4. Close all Explorer windows.
5. Open Control Panel -> Programs and Features (Settings -> Apps -> Apps & features in Windows 10) and uninstall Open-Shell. Then follow the instructions. The uninstaller may require you to restart your computer in order to complete the process.
6. If you installed any additional skins for the Start menu, you can delete them manually.

#### How do I disable auto-update?
The Open-Shell update component regularly checks if there is a new version of Open-Shell and will show a notification.

To disable the automatic check first run Open-Shell Update from the Open-Shell folder in the Start menu Programs list. Then uncheck "Automatically check for new versions".

You can also completely uninstall the update feature. Run the Open-Shell installer, select Change, then remove the Open-Shell Update component.

#### Why does my antivirus claim that the download is not safe?
Many antiviruses and browsers show warnings or block newly released files for having a low reputation, meaning that the file is too new to be able to confirm its safety. Open-Shell is malware-free and recent changes to code can be seen [here](https://github.com/Open-Shell/Open-Shell-Menu/commits/master).


## Start Menu
#### How do I disable Open-Shell Menu per-user?
Open the **General Behavior** tab in the Open-Shell Menu Settings dialog and uncheck "Start automatically for this user".

#### How do I enable or disable the menu animations?
You can change the Main menu animation, Main menu animation speed, Sub-menu animation and Sub-menu animation speed settings in the **General Behavior** tab of the Settings dialog.
Another way is to change the global system setting. Search for "View advanced system settings" in the Start menu, click on the Performance Settings button, and check or uncheck the option "Fade or slide menus into view".

#### How do I create skins for the Start menu?
Check out the [Skinning Tutorial](https://coddec.github.io/Classic-Shell/www.classicshell.net/tutorials/skintutorial.html).

#### How do I customize items in the Start menu?
You can customize and rearrange Start menu items in the **Customize Start Menu** tab of the Open-Shell Menu Settings dialog. Drag and drop menu items to change their order or create any new items you want.

#### How do I remove the Start Screen shortcut from the main menu?
In the Start menu, right-click and select "Unpin from Start menu (Open-Shell)". You can also find the setting "Show Start screen shortcut" in the **Main Menu** tab and uncheck it.


## Classic Explorer
#### How do I customize the toolbar?
You can customize the Explorer toolbar from the **Toolbar Buttons** tab in the Classic Explorer Settings dialog. Drag and drop buttons to customize the toolbar as you wish.

#### How do I show/hide the status bar in Windows Explorer?

**Windows 7:** Go to the View menu and check/uncheck the Status Bar item.

**Windows 8/10:** The status bar is implemented by Open-Shell. Enable/disable it from the Status Bar tab in the Classic Explorer settings.
You may want to disable the built-in status bar from Explorer's Folder Options dialog. The setting is in the View tab of the File Explorer ribbon.

#### Does Open-Shell add the Up button to the system SaveAs or Open dialogs?
No. The SaveAs and Open dialogs are controlled by their respective applications - Notepad, Word, Photoshop, etc. Here's just a few of the problems with implementing this feature:
 - Every application is unique. There is no way to ensure stable work for arbitrary applications. Often applications take steps to customize their dialogs, and this could conflict with Open-Shell's code.
 - Doing anything like this is a guaranteed way to get an endless list of compatibility bugs, and Open-Shell cannot test compatibility with every existing program.
 - Injecting code into external applications in this way is likely to be flagged by antivirus software as malicious. This could also negatively impact performance.