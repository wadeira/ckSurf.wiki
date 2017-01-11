## Requirements
* [SourceMod](http://www.sourcemod.net/downloads.php?branch=stable)
* [DHooks](https://forums.alliedmods.net/showthread.php?t=180114)
* [Stripper:Source](http://www.bailopan.net/stripper/) (Optional)
* [Cleaner](https://forums.alliedmods.net/showthread.php?t=195008) (Optional)

## Installation
* Upload the contents of the _/csgo/_ folder to your _/csgo/_ folder.
* Edit the _/csgo/addons/sourcemod/config/databases.cfg_ file, add the following section to the file and add your database information.
```
"cksurf"
{
	"driver"			"mysql"
	"host"				"0.0.0.0"
	"database"			"your_database"
	"user"				"your_username"
	"pass"				"your_password"
}
```
* Add all of your surf maps (one per line) to the _/csgo/mapcycle.txt_ file (This is required even if your map chooser doesn't use this file).
* Connect to the server with an account that has root access (Z flag) and type **!insertmaptiers** and **!insertmapzones**. (This is optional, but it will save you time).
