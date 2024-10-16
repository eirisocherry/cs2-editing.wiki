<details>
<summary> Video tutorials </summary>
<br>

1st part: soon  
2nd part: soon  

<br>
</details>



<details>
<summary> HLAE (editing tool) </summary>
<br>

### Installation
1. Download the latest .zip version: https://github.com/advancedfx/advancedfx/releases/latest
2. Create empty `HLAE` folder and extract archive content to it

### Usage
1. Open HLAE.exe  
2. Go to: Tools -> Developer -> Custom Loader  
![image](https://github.com/user-attachments/assets/4fbfe3a4-baa3-4eb0-aebe-373c2b4ee83b)  
3. Adjust custom loader parameters  
![image](https://github.com/user-attachments/assets/8c700d69-bfe3-4b56-be43-27ad1e8567cb)  

Program Path: `..\Counter-Strike Global Offensive\game\bin\win64\cs2.exe`  
Launch options: `-insecure -console -language english -afxDisableSteamStorage -sw -w 1920 -h 1080`  
> `-insecure` disables VAC  
> `-console` enables console  
> `-language english` sets game language to english  
> `-afxDisableSteamStorage` disables steam cloud sync  
> `-sw` windowed mode  
> `-w 1920 -h 1080` resolution (resolution sides must have even numbers or you will have problems with recording)  

DLLs to inject: `..\HLAE\x64\AfxHookSource2.dll`  

Environment variables: `USRLOCALCSGO=<PATH_TO_MVM_FOLDER>`  
> If you set the variable, HLAE will generate game configs inside the specified folder and start using them instead of the main game settings  
> All the changes (graphic settings, new binds) will be applied to those generated configs  
> It means HLAE won't affect the game settings that you have when launching the game without HLAE  

To launch the game via HLAE, simply press `OK`  

### If you get errors
HLAE support server: https://discord.com/invite/NGp8qhN  

### How to update HLAE
1. Launch HLAE  
2. Go to: Help -> Check for updates -> Check now  
3. Press `Update available!` button, it will redirect you to the https://github.com/advancedfx/advancedfx/releases/latest  
![image](https://github.com/user-attachments/assets/41d373e0-68dd-478b-ba6e-3a01fb6a5768)  
4. Download the latest .zip version  
5. Close HLAE  
6. Extract archive content to the 'HLAE' folder you created earlier with replacement  
![image](https://github.com/user-attachments/assets/45f68eca-1c3f-4f75-8776-1a0aa20c8d08)  

<br>
</details>



<details>
<summary> FFMPEG (video recording) </summary>
<br>

### Installation
1. Download FFMPEG: https://ffmpeg.org/download.html  
Direct link: https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-full.7z  
Extract archive content to `..\HLAE\ffmpeg` like this:  
![image](https://github.com/user-attachments/assets/6d36cef5-9f0d-49e9-bf70-c2443f6474cb)  

2. Install K-Lite Codec Pack (standart): https://codecguide.com/download_kl.htm  
It's a good video player that can play almost every video/audio without any issues  

3. Install these codecs to be able to import them into video editing software:  
Ut Video Codec (.avi): https://www.videohelp.com/software/Ut-Video-Codec-Suite  
Quicktime Codec (.mov): https://support.apple.com/en-us/106375  

<br>
</details>



<details>
<summary> My configs </summary>
<br>

### Installation
1. Download the configs: https://github.com/eirisocherry/cs2-editing/releases  
2. Extract them to `..\Counter-Strike Global Offensive\game\csgo\cfg`  
3. Adjust `_reset.cfg` to your needs, so you can reset the game settings at any time  
4. Adjust `_core.cfg`, set output recording folder, binds types etc (you can do it later)  

### Optional
Notepad++ (handy notepad): https://notepad-plus-plus.org/downloads/  

<br>
</details>



<details>
<summary> Reshade </summary>
<br>

<br>
</details>



<details>
<summary> SFX </summary>
<br>

### How to extract CS2 sounds

### How to make SFX in Vegas Pro
Tutorial: https://www.youtube.com/watch?v=sZ1bdfBcKwM  

<br>
</details>