# Video tutorial: https://youtu.be/0vJ_7EeRHVI  

![kf](https://github.com/user-attachments/assets/dfd11d1b-5be1-4399-8198-9ea1511907e5)  

<details>
<summary> How to remove BOT prefix </summary>
<br>

1. Download `Source 2 Viewer`: https://valveresourceformat.github.io/  
2. Drag `\game\csgo\pak01_dir.vpk` into the `Source 2 Viewer`  
3. Extract a correct localization into an empty folder keeping the same hierarchy  
My game language is English, so I extract `resource/csgo_english.txt` into an empty folder  
![image](https://github.com/user-attachments/assets/42e7e6d1-4fca-491a-8d0e-2063cf16d39c)  
The final path should look like: `<empty folder>/resource/csgo_english.txt`  
![image](https://github.com/user-attachments/assets/13418f69-db4f-4d92-8e36-9e4346237073)  
4. Open extracted `csgo_english.txt`, find `SFUI_bot_decorated_name` lines and remove BOT prefix like this:  
![image](https://github.com/user-attachments/assets/ce735be4-1f1e-4c50-bda4-52df25c9a53c)  
Save changes!  
5. Pack the empty folder into .vpk using `Source 2 Viewer`  
![image](https://github.com/user-attachments/assets/50a1fecc-5b66-492d-8f54-4d0b4fa6a532)  
![image](https://github.com/user-attachments/assets/af74f262-9d49-4185-930b-0fdf8e3f5583)  
![image](https://github.com/user-attachments/assets/d3dc9b54-120c-4dc2-b6d5-58f73f5bb1c1)  
When saving as .vpk, give it any name (i will name it `hide_bot_prefix.vpk`)  
![image](https://github.com/user-attachments/assets/420e58cf-a430-494e-8804-4aaf3f9a952e)  
![image](https://github.com/user-attachments/assets/e8589fe7-67fd-43a5-8746-bd23ab35d18a)  
6. Create `overrides` folder in the `\game\csgo` directory and move `hide_bot_prefix.vpk` inside  
![image](https://github.com/user-attachments/assets/7332dcb4-5c71-4fc6-a235-a5aea83df9e5)  
7. Edit `\game\csgo\gameinfo.gi` and add the `Game csgo/overrides/hide_bot_prefix.vpk` line like so:  
![image](https://github.com/user-attachments/assets/343883ab-72c0-41cb-ae72-61a0ccc6a70c)  
Save changes!  

<br>
</details>



<details>
<summary> BOT prefix appeared again, what to do </summary>
<br>

Each time you verify or update the game, it resets `csgo_english.txt` and `gameinfo.gi` files  
If you want to hide the BOT prefix again, just repeat the tutorial from the beginning  

<br>
</details>