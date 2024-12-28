# Video tutorial: https://youtu.be/0vJ_7EeRHVI  

<details>
<summary> How to remove BOT prefix </summary>
<br>

1. Download `Source 2 Viewer`: https://valveresourceformat.github.io/  
2. Drag `\game\csgo\pak01_dir.vpk` into the `Source 2 Viewer`  
3. Extract a correct localization into an empty folder keeping the same hierarchy  
My game language is English, so I extract `resource/csgo_english.txt` into an empty folder, the final path should look like: `<empty folder>/resource/csgo_english.txt`  
4. Open extracted `csgo_english.txt`, find `SFUI_bot_decorated_name` lines and remove BOT prefix like this:  
![image](https://github.com/user-attachments/assets/ce735be4-1f1e-4c50-bda4-52df25c9a53c)  
Save changes!  
5. Pack the empty folder into .vpk using `Source 2 Viewer` and give it any name (i will rename it to `hide_bot_prefix.vpk`)  
6. Create `overrides` folder in the `\game\csgo` directory and move `hide_bot_prefix.vpk` into it  
![image](https://github.com/user-attachments/assets/7332dcb4-5c71-4fc6-a235-a5aea83df9e5)  
7. Edit `\game\csgo\gameinfo.gi` and add the `Game csgo/overrides/hide_bot_prefix.vpk` line like so:  
![image](https://github.com/user-attachments/assets/343883ab-72c0-41cb-ae72-61a0ccc6a70c)  
Save changes!  

<br>
</details>



<details>
<summary> BOT prefix appeared again, what to do </summary>
<br>

Each time you verify or update the game, it resets `csgo_enlish.txt` and `gameinfo.gi` files  
If you want to hide the BOT prefix again, just repeat the tutorial from the beginning  

<br>
</details>