<details>
<summary> My configs </summary>
<br>

### Installation
1. Download the configs: https://github.com/eirisocherry/cs2-editing/releases  
2. Extract them to `..\Counter-Strike Global Offensive\game\csgo\cfg`  
3. Adjust `_reset.cfg` to your needs, so you can reset the game settings at any time  

### Launch options
`-insecure -console -language english`  

> `-insecure` disables VAC  
> `-console` enables console  
> `-language english` sets game language to english  
>  
>![image](https://github.com/user-attachments/assets/a9cf730e-2680-4c60-879e-b6f36be25d0c)  


### Usage
1. Join the game  
2. Type `exec _core`, `reset` and `fake` in the console  
3. Join a map  
4. Type `fake` or press `[F1]` to enable custom gamemode  
5. Read the pop-up menu to learn more about the config  

### Usage for CS2 versions after July 29 2025 (this patch broke configs on workshop maps)
1. Join the game  
2. Type `exec _core`, `reset` and `fake` in the console  
3. Join a map  
4. Type `exec_async _fake` to enable custom gamemode  
5. Read the pop-up menu to learn more about the config  

If you want to adjust the config, edit `_fake.cfg`  



<br>
</details>



<details>
<summary> Sharing </summary>
<br>

When sharing demos:
1. Use the following naming format: `<kills>_<weapon>_<kill_type>_<map>` (ex: 1k_r8_jumpshot_mirage)  
2. Don't forget to attach links to workshop maps you were using (ex: https://steamcommunity.com/sharedfiles/filedetails/?id=3082340867)  

Workshop maps can be found here:  
![image](https://github.com/user-attachments/assets/7aa9c513-d0ea-47b6-a722-88c29d6a9910)  
![image](https://github.com/user-attachments/assets/031ad949-362d-4442-8f21-1ef9bdf5202c)  

<br>
</details>



<details>
<summary> Main cores (required for plugins to work) </summary>
<br>

### Download
CounterStrikeSharp and MetaMod installation guide: https://docs.cssharp.dev/docs/guides/getting-started.html  

### Grant your account admin perms, otherwise some plugins won't work
Offical guide: https://docs.cssharp.dev/docs/admin-framework/defining-admins.html
1. Get your steamID (just paste your steam url on this site and it will show your steamID): https://steamid.io/
2. Create empty `admins.json` file in this directory "...Counter-Strike Global Offensive\game\csgo\addons\counterstrikesharp\configs"
3. Open `admins.json`, paste the code below and replace `Rikki` and `STEAM_0:0:162909995` with your `<nickname>` and `<steamID>`
```
{
	"Rikki": {
		"identity": "STEAM_0:0:162909995",
		"flags": ["@css/changemap", "@css/generic"]
	}
}
```
4. Don't forget to save the changes

### Set FollowCS2ServerGuidelines to False, otherwise skin changer won't work
Edit `..\Counter-Strike Global Offensive\game\csgo\addons\counterstrikesharp\configs\core.json` and set `FollowCS2ServerGuidelines` to `false`  

<br>
</details>



<details>
<summary> Plugins </summary>
<br>

Plugins list: https://www.ghostcap.com/cs2-plugins-list/  


<details>
<summary> >>> CS2 Inventory Simulator Plugin (skin changer, easy to setup) </summary>
<br>

### Download
https://github.com/ianlucas/cs2-inventory-simulator-plugin  

### Installation
Extract `addons` folder to `..\Counter-Strike Global Offensive\game\csgo`  

### Usage
1. Sign in https://inventory.cstrike.app/ with a steam account you play on, craft any skins you like and equip them:  
![image](https://github.com/user-attachments/assets/48637768-773c-4655-bd78-61775903df95)  
2. Depends on what server do you use:  
a) Local server: rejoin the game (close cs2.exe and open it again) to apply the skins from the site  
b) Dedicated server: type `!ws` in a chat to apply the skins from the site  

If you want to use a custom graffity, get close to the wall and type `!spray` in a chat  

<br>
</details>


<details>
<summary> >>> Weapon Paints (skin changer, harder to setup) </summary>
<br>

### Installation
1. Download `WeaponPaints.zip`: https://github.com/Nereziel/cs2-WeaponPaints  
Extract `gamedata` folder to `..\Counter-Strike Global Offensive\game\csgo\addons\counterstrikesharp`  
Extract `WeaponPaints` folder to `..\Counter-Strike Global Offensive\game\csgo\addons\counterstrikesharp\plugins`  
2. Generate MySQL database: https://www.freesqldatabase.com  or https://www.freemysqlhosting.net  
3. Join any CS2 map to generate `WeaponPaints.json` file and leave the game  
4. Edit `..\Counter-Strike Global Offensive\game\csgo\addons\counterstrikesharp\configs\plugins\WeaponPaints\WeaponPaints.json`, paste your database info  and set `CmdRefreshCooldownSeconds` to `1`, so you will be able to change skins every second  
![image](https://github.com/user-attachments/assets/73ea9b9c-5b86-400b-a109-2ca04f8f834e)  
5. Install these plugins:  
https://github.com/NickFox007/PlayerSettingsCS2  
https://github.com/NickFox007/AnyBaseLibCS2  
https://github.com/NickFox007/MenuManagerCS2  
Simply extract `addons` folder to `..\Counter-Strike Global Offensive\game\csgo`  

### Usage
Join the game and type one of the following commands in the chat (not in the console):  
`!skins`  
`!knife`  
`!gloves`  
`!agents`  

Use https://wiki.cs.money to quickly visually overview all existing skins in the game  
> If new skins have been released and you wanna try them out, check if the plugin got a new version and simply repeat the installing process  
> Of course, new plugin releases will be delayed, don't expect the developer to update them right after the cs2 update  

<br>
</details>

<br>
</details>



<details>
<summary> Disable plugins (required to be able to play on VAC secured servers) </summary>
<br>

<details>
<summary> >>> How to disable plugins (in case you want to play on VAC secured servers) </summary>
<br>

1. Edit `Counter-Strike Global Offensive\game\csgo\gameinfo.gi` and remove `Game csgo/addons/metamod` line  
![image](https://github.com/user-attachments/assets/a504bf07-b7d9-4bee-a13f-cc18a42090e7)  
2. Remove `-insecure` option from launch options to be able to join VAC secured servers  
![image](https://github.com/user-attachments/assets/617d1927-589f-4696-817a-c5deb39fcf96)  
3. Join the game and type `exec _reset` in the console to reset the game settings  
4. If you still can't access VAC secured servers, then verify game files  
![image](https://github.com/user-attachments/assets/1e3d6d61-be11-41ac-9a6b-6e10351477fb)  

<br>
</details>



<details>
<summary> >>> How to enable plugins (in case you want to record a fake demo with plugins) </summary>
<br>

1. Edit `Counter-Strike Global Offensive\game\csgo\gameinfo.gi` and add `Game csgo/addons/metamod` line  
![image](https://github.com/user-attachments/assets/30121aa1-6058-401f-b30c-d8b0b66bb228)  
2. Add `-insecure` option to launch options (otherwise plugins won't work)  
![image](https://github.com/user-attachments/assets/a9cf730e-2680-4c60-879e-b6f36be25d0c)  
3. Join the game and type in `meta list` to make sure plugins are enabled  
A) If no errors, you can start using fake cfg  
![image](https://github.com/user-attachments/assets/97ac0416-4e67-46b7-8b88-2e36fdaa1469)  
B) If you got an error then try reinstalling CounterStrikeSharp and MetaMod  
![image](https://github.com/user-attachments/assets/813aa00d-2d78-436a-bc18-48ba0f18c9fc)  
C) If you didn't get an error, but plugins still don't work, check for their updates (it may take a several days for plugin devs to fix them, so they work on a new cs2 version)  

<br>
</details>

<br>
</details>



<details>
<summary> Plugins stopped working </summary>
<br>

Plugins may stop working in the following cases:  
1. You accidentally launched the game with enabled plugins without `-insecure` that triggered the game to verify its files  
2. You manually verified game files  
3. CS2 received a new update  

To fix the plugins:  
1. Open `..\Counter-Strike Global Offensive\game\csgo\gameinfo.gi`  
2. Create a new line underneath `Game_LowViolence csgo_lv` and add `Game csgo/addons/metamod`  

![image](https://github.com/user-attachments/assets/0991f468-8c0a-4834-8fbc-992393805a72)  
3. If plugins still don't work, check for their updates (it may take a several days for plugin devs to fix them, so they work on a new cs2 version)  

<br>
</details>

#

<details>
<summary> Open ports, so friends can join you </summary>
<br>

First of all, you need to open ports, so your friends can join to your LAN server  
I'll use RadminVPN for that, it's free: https://www.radmin-vpn.com/  

1. Make a network and invite your friends  
![image](https://github.com/user-attachments/assets/97c3f90c-795b-42ec-9b8e-523710980b40)  
2. Add CS2 to firewall exceptions (cs2 must be opened)  
![image](https://github.com/user-attachments/assets/f2d15a6c-c995-4a38-af8e-382c1015e8a9)  
Once you did it, it should look like this  
![image](https://github.com/user-attachments/assets/9f7fcb37-08ee-4e70-aa91-cbb9486adc83)  
3. Disable other VPNs such as AmneziaWG, as they may conflict with RadminVPN  
(you can always test your VPN compatibility with RadminVPN later)  

<br>
</details>


<details>
<summary> Local server </summary>
<br>

1. Type `exec _core`, `reset` and `fake` in the console  
2. Join any map you like  
3. Type in `fake` or press [F1] (read the pop-up menu to learn more about the config)  
4. Type in `status`, copy the `ip:port` and send it to your friend (ex: `26.237.183.11:27015`)  
![image](https://github.com/user-attachments/assets/9e319335-fdf6-4128-bc10-8bee2660105d)  
5. Tell your friend to type `connect ip:port` in the console, it will make him join your game (ex: `connect 26.237.183.11:27015`)  

<br>
</details>


<details>
<summary> Dedicated server </summary>
<br>

Official guide: https://developer.valvesoftware.com/wiki/Counter-Strike_2/Dedicated_Servers  

<details>
<summary> >>> File that starts a CS2 server (start-cs2server.bat) </summary>
<br>

Create an empty `start-cs2server.bat` anywhere on pc  

First line: path to the win64 where your cs2.exe is located  
`cd "D:\Apps\Steam\steamapps\common\Counter-Strike Global Offensive\game\bin\win64"`  

Second line: server launch options  
`start /wait cs2.exe -dedicated -insecure +game_alias casual +map de_inferno +exec _fakeserver3.cfg`  
> `-dedicated` launches CS2 as dedicated server  
> `-insecure` disables VAC  
> `+game_alias casual` sets a casual gamemode https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive/Game_Modes  
> `+map de_inferno` sets a map  
> `+exec _fakeserver3.cfg` executes server config  

Example:  
![image](https://github.com/user-attachments/assets/5b2e5e2b-c90b-4fe6-8284-8290fffc44ba)  

<br>
</details>


<details>
<summary> >>> RCON (remote console control) </summary>
<br>

You must install the plugin to be able to use `sv_cheats 1` commands through the game console  
https://github.com/LordFetznschaedl/CS2Rcon  

After installing the plugin, give yourself access to RCON:  
Edit `Counter-Strike Global Offensive\game\csgo\addons\counterstrikesharp\configs\admins.json`  
and add `"@css/rcon"` flag to your account:  
![image](https://github.com/user-attachments/assets/6c4a9cbb-4cb0-41d5-b531-b9724208a787)  

<br>
</details>


<details>
<summary> >>> Everyday usage </summary>
<br>

1. Start the server by opening the `start-cs2server.bat`  
2. Open the game and type `exec _core` and `reset` in the console  
3. Join your LAN server  
![image](https://github.com/user-attachments/assets/096bc132-c01f-4c0f-b7d6-dcbef962d228)  
![image](https://github.com/user-attachments/assets/4deaf2c5-2695-4f9f-bb29-f3caf3b5f360)  
4. Type in `exec _fakeserver` and `exec _fakeserver2` (read the pop-up menu to learn more about the config)  
> `_fakeserver.cfg` binds and aliases adapted for dedicated server  
> `_fakeserver2.cfg` executes _fakeserver3.cfg on server side using rcon  
> `_fakeserver3.cfg` server config  
5. Type in `status`, copy the `ip:port` and send it to your friend (ex: `26.237.183.11:27015`)  
![image](https://github.com/user-attachments/assets/19f2377a-654b-49b4-9f57-3e31d05c266f)  
6. Tell your friend to type `connect ip:port` in the console, it will make him join your game (ex: `connect 26.237.183.11:27015`)  

<br>
</details>


<details>
<summary> >>> Workshop map </summary>
<br>

1. Get an id of a workshop map you wanna play on  

![image](https://github.com/user-attachments/assets/b47298bd-f4e9-4d39-8dfc-942fd678bd13)  

![image](https://github.com/user-attachments/assets/ad921023-9eaa-496d-ac4d-073c2d8b652f)  

2. Type `!rcon host_workshop_map <id>` in the chat (ex: `!rcon host_workshop_map 3231465363`)  
It will start downloading the map from workshop to `\Counter-Strike Global Offensive\game\bin\win64\steamapps\workshop\content\730\`  
Once downloading is finished, the map will be changed  

<br>
</details>



<br>
</details>


<details>
<summary> Local vs Dedicated server </summary>
<br>

Local server
```diff
+ Easy to use  
+ `bot_place` works just fine  
- Bots drastically decrease perfomance
- "CS2 Inventory Simulator Plugin" updates your skins only when you rejoin the game (cs2.exe)  
```

Dedicated server
```diff
+ Bots does not decrease perfomance  
+ "CS2 Inventory Simulator Plugin" imidiatelly updates your skins once you type `!ws` in the chat  
- Harder to setup  
- `bot_place` doesn't work  
```

<br>
</details>