# Before Installation

Make sure that you're using **v1.3 speed.exe** (5,75 MB (6.029.312 bytes)).
If not, just search "NFS Most Wanted NO DVD Crack RELOADED" on Google, Bing or any search engine you like.

It's also recommended to patch your speed.exe using [4GB Patch by NTCore](https://ntcore.com/?page_id=371) so the game can utilize up to 4 GB of virtual memory instead of 2 on x64 systems.

After you're all set up, you can install the NFSMW Unlimiter. Just follow the steps below.

# Installation Steps

1. Download the [latest version of NFSMW Unlimiter](https://github.com/nlgxzef/NFSMWUnlimiter/releases) and extract it anywhere.  
> Download the first file listed in the Assets section. Other files are not necessary for a regular user and they do not have the essential components to install the mod.

2. Install the script which contains essential car parts, string and texture data for the new menu options using [Binary](https://github.com/NFSCO/Binary/releases): _(Compatible with v2.8.3 and up)_

	1. Download and install the latest version of Binary.
	2. Run Binary as **administrator**.
	3. Select **User Mode**. _(Tap/click the icon on left.)_
	4. Select the **_NFSMW-Unlimiter-Part1-Binary.end** from the dialog and tap/click OK.
	5. Select your **game installation directory**.
	6. Binary should show you a prompt to choose what to do. The options are explained below:
		* **New Installation:** Starts a fresh installation of NFSMW Unlimiter. This option will add everything into the game **except** default neon and tire parts.
		* **Continue Installation:** Lets you continue with the installation. This option will add the default **neon and tire parts**.
		* **New Installation (No Profiles):** This option combines the first 2 into a single one. If you have no save profiles or you don't care about them getting corrupted customization records, choose this option.
		* **Upgrade / Dirty Installation:** If you have used Unlimiter before and keep your existing configuration intact, choose this option. Note that this option will keep your existing config files intact. If you want to customize the new settings, you'll have to add them into your config files manually. Default files can be found in **Binary\\scripts\\UnlimiterData** to compare them with yours.
			> If you're unsure, choose **New Installation**.
	7. Binary will ask if you want to install **vanilla wheels with NFSC-Style UV mapping**. They are required for tire customization.
		* If you have another rims/tires mod installed, uncheck the box and tap/click OK.
			> If you're unsure, keep the box **checked**.
	8. Binary will ask if you have installed [Limit Adjuster](https://zolika1351.pages.dev/mods/nfsmwlimitadjuster) mod by Zolika1351.
		* If you have it installed, keep the box checked to copy dummy skins up to 256 times. 
		* If you don't, uncheck the box to copy dummy skins up to 20 times.
			> * Dummy skins are used as a canvas for paint and vinyls and not having enough of them will result in miscolored or ghost cars/wheels.
			> * If you're unsure, **uncheck** the box.
	9. Binary will ask if you have installed a license plate mod before.
		* If you have another license plate mod (or a mod that contains custom license plates) installed, uncheck the box and tap/click OK.
			> If you're unsure, **uncheck** the box.
	10. Binary will ask if you have installed a neon mod before.
		* If you have another neon mod (or a mod that contains custom neons) installed, uncheck the box and tap/click OK.
			> If you're unsure, keep the box **checked**.
	11. Wait while Unlimiter is getting installed. When the installation is done, Binary will inform you about the installation. 
		> If there are any **errors**, please check the **log file** for details. They are usually **safe** to ignore. If you're unsure, you can always **ask for help** in the [Unlimiter Discord server](https://discord.gg/A9bdrK3MBQ).
	12. If you have chosen **New Installation** at **step 2.vi**, Unlimiter is installed **partially** and you need to follow the steps below to **complete** the installation.
		> If you have chosen any of the other options, you're good to continue with **step 3** below.
	13. Run your game and save all your profiles at least once. This step is required to create **Presitter** data to prevent your customization records getting corrupted after adding parts.
		> * To be on the safe side, restart the game for each profile. Loading more than one profile in the same session may cause bugs with game's progression.
		> * If you're having trouble while loading the profiles, use [NFSMW Extra Options](https://github.com/ExOptsTeam/NFSMWExOpts/releases) to disable the checksum verification.
	14. **Re-run** the Binary script installer as explained in steps **2.ii-vi** and choose **Continue Installation** to complete the installation.
	15. Quit the tool.

3. Install the script which contains essential camera angles and other tweaks using [NFS-VltEd](https://nfs-tools.blogspot.com/2019/02/nfs-vlted-v46-released.html).
	1. Download and install the latest version of NFS-VltEd.
	2. Run NFS-VltEd as **administrator**.
	3. When the main window appears, select **File > Open** from the menu bar or press **Ctrl + O**.
	4. Select your **game installation directory**.
	5. Select **File > Import > ModScript** from the menu bar or press **Ctrl + I**.
	6. Select the **_NFSMW-Unlimiter-Part2-VltEd.nfsms** from the dialog and tap/click OK.
	7. Mod script installation dialog will appear. Tap/click **Install** to install the mod.
		> * If you see a dialog with errors listed, just press **Continue** to close it. 
		> * You can safely ignore those errors. NFS Mod Script (nfsms) format doesn't have a command to check if something aleady exists.
	8. Select **File > Save** from menu bar or press **Ctrl + S** to save the changes.
	9. Quit the tool.

4. (Optional) Edit the configuration files (NFSMWUnlimiterSettings.ini, \\UnlimiterData\\*.ini) as you like.
	> If you have used the **Upgrade / Dirty Installation** option, it's a good time to **compare** your files with the **default** ones to add any missing option.

5. You're good to go!

# Notes

* Please delete any instances of Mod Loader (d3d9.dll, modloader.ini, etc.). This script isn't compatible with Mod Loader. Having both ModLoader and Unlimiter **WILL cause issues**.
* If your game is installed in a restricted directory (For example: C:\\Program Files (x86)\\EA GAMES\\Need for Speed Most Wanted), Unlimiter may have hard time to read the configuration files. Please consider one of the options below so Unlimiter (and probably other script mods you have) will work properly:
	> * Run your game as **administrator**.
	> * **Move** your whole game installation to somewhere **unrestricted**. (Like, E:\\Games\\NFSMW)
	> * **Take ownership** of your game directory. (Check out: https://www.intowindows.com/add-take-ownership-to-right-click-menu-in-windows-10/ )
	> * Copy the configuration (*.ini) files into the **Virtual Store**. (%LOCALAPPDATA%\\VirtualStore\\Program Files (x86)\\EA GAMES\\Need for Speed Most Wanted\\scripts(\\UnlimiterData))