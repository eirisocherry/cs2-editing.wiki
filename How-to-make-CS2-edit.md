<details>
<summary> Video tutorials </summary>
<br>

Showcase: https://www.youtube.com/watch?v=6zw0TgrEIAs  
1st part (basics, campath, misc): ??? (waiting for valve to fix laggy 3rd person animations)  
2nd part (reshade, streams, scripts): ??? (waiting for a good looking depth)  

<br>
</details>

#

<details>
<summary> HLAE (editing tool) </summary>
<br>

<details>
<summary> >>> Installation </summary>
<br>

1. Download the latest .zip version: https://github.com/advancedfx/advancedfx/releases/latest
2. Create an empty `HLAE` folder and extract archive content to it

<br>
</details>


<details>
<summary> >>> Usage </summary>
<br>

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
> `-afxDisableSteamStorage` disables Steam cloud storage, to prevent your normal config settings getting overwritten when using a custom config folder for `HLAE` with the `USRLOCALCSGO` environment variable  
> `-sw` windowed mode  
> `-w 1920 -h 1080` resolution (resolution sides must have even numbers or you will have problems with recording)  

DLLs to inject: `..\HLAE\x64\AfxHookSource2.dll`  

Environment variables: `USRLOCALCSGO=<PATH_TO_MVM_FOLDER>`  
> If you set the variable, HLAE will generate game configs inside the specified folder and start using them instead of the main game settings  
> All the changes (graphic settings, new binds) will be applied to those generated configs  
> It means HLAE won't affect the game settings that you have when launching the game without HLAE  

4. Disable all anticheats (ex: faceit anticheat) and all antiviruses (you can keep windows defender turned on)
5. Launch the game via HLAE by pressing `OK`  

### If you get errors
Join HLAE support server: https://discord.com/invite/NGp8qhN  

<br>
</details>


<details>
<summary> >>> How to update HLAE </summary>
<br>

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

<br>
</details>



<details>
<summary> FFMPEG (video recording) </summary>
<br>

### Installation
1. Download FFMPEG (`ffmpeg-<version>-full_build.zip`): https://github.com/GyanD/codexffmpeg/releases  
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
4. Adjust `_core.cfg`, set output recording folder, bind types etc  
![image](https://github.com/user-attachments/assets/b6a48bad-240e-425f-8d5a-352c6455a54c)  

### Usage
1. Join the game  
2. Type `exec _core` and `reset` in the console  
3. Play a demo `playdemo <demo_name>`  
Demos folder: `..\Counter-Strike Global Offensive\game\csgo`  
4. Activate editing config by typing `fe`  
5. Read the pop-up menu to learn more about the config  

### Usage for CS2 versions after July 29 2025 (this patch broke configs on workshop maps)
1. Join the game  
2. Type `exec _core` and `reset` in the console  
3. Play a demo `playdemo <demo_name>`  
Demos folder: `..\Counter-Strike Global Offensive\game\csgo`  
4. Activate editing config by typing these commands one by one
```
exec_async _ffmpeg
exec_async _streams
exec_async _core
exec_async _editing
exec_async _editinginfo
```
5. Read the pop-up menu to learn more about the config  

### Optional
Notepad++ (handy notepad): https://notepad-plus-plus.org/downloads/  

<br>
</details>



<details>
<summary> Sounds (SFX) </summary>
<br>

### How to extract CS2 sounds
1. Download Source2Viewer: https://valveresourceformat.github.io/  
2. Open Source2Viewer, go to `File -> Open` and specify the `..\Counter-Strike Global Offensive\game\csgo\pak01_dir.vpk` file  
3. Right click the `sounds` folder and press `Decompile & export` 
4. Output=sound, press `continue` and specify the output folder you want to extract sounds to
5. Wait till exporting is finished

https://github.com/user-attachments/assets/1e8a188f-7103-4ccc-8446-93574bf3dff4  

### How to make SFX in Vegas Pro
Tutorial: https://www.youtube.com/watch?v=sZ1bdfBcKwM  

<br>
</details>

#

<details>
<summary> Reshade </summary>
<br>

### Installation
1. Follow the guide: https://github.com/advancedfx/ReShade_advancedfx/wiki  
2. In custom loader [Browse ...] `<reshade_folder>\dxgi.dll` and place it below `x64\AfxHookSource2.dll`  
![image](https://github.com/user-attachments/assets/f6c9918c-e9d7-42ef-ac2b-2d3e7f443ded)  

<br>
</details>


<details>
<summary> Streams  </summary>
<br>


<details>
<summary> >>> 4k resolution without 4k monitor </summary>
<br>

### What's the point of setting 4k resolution?
Junior.fx splits the screen/resolution into 4 pieces:  
1920x1080 recording outputs two small 960x540 videos (960x540 resolution is way too small)  
3840x2160 recording outputs two 1920x1080 videos (1920x1080 is good, that's why you need to set your resolution to 4k)  

### NVIDIA
1. Go to `NVIDIA Control Panel > Manage 3D Settings`  
Set `DSR - Factors` to `4X`, `DSR - Smoothness` to `0%` and hit [Apply]  
![image](https://github.com/user-attachments/assets/cf5b3e34-aca2-4558-81f9-f48b0b87d303)  

2. Go to `NVIDIA Control Panel > Change resolution`  
Find `Dynamic Super Resolution` category and set resolution to 4k (3840x2160)  
![image](https://github.com/user-attachments/assets/c685cb20-7891-44d5-bf43-3144878970d5)  

3. When you done recording the game, go to `NVIDIA Control Panel > Change resolution`  
Find `PC` category and choose your native resolution (1920x1080 in my case)  
![image](https://github.com/user-attachments/assets/ddff291a-43b4-4030-a61c-9e0d05a542b5)  

### AMD
I don't have AMD, but i know it has similar feature, try searching something like `How to enable AMD Super Resolution` on youtube  

### Once you set 4k resolution in windows
1. Open HLAE.exe  
2. Go to: Tools -> Developer -> Custom Loader  
Multiply your current resolution by 2 (i had -w 1920 -h 1080, 1920x2=3840 1080x2=2160, so i set -w 3840 -h 2160)  
![image](https://github.com/user-attachments/assets/68c12246-8e11-48bf-8bff-f8fa414b7f52)  

<br>
</details>


<details>
<summary> >>> Perfect 3D tracking (cam_main.cam) </summary>
<br>

1. Open _core.cfg and add `camera` stream to your streams preset  
![image](https://github.com/user-attachments/assets/65062599-f3f7-47c6-a8a3-904441123aa1)  
Join the demo, type `fe` to activate editing config and do the recording  
![image](https://github.com/user-attachments/assets/41814561-d47d-4ae4-b8dd-49cce35e0c3f)  
2. Download HLAE CamIO To AE script: https://github.com/xNWP/HLAE-CamIO-To-AE/releases/latest  
Install the script by moving `HLAE-CamIO-To-AE-Cam_2_0.jsx` to `C:\Program Files\Adobe\Adobe After Effects CC <version>\Support Files\Scripts\ScriptUI Panels`  
3. Create a new composition for your recording (composition fps must match recording fps)  
![image](https://github.com/user-attachments/assets/7bbafe86-296e-444b-b3c2-22b4f7db14b1)  
4. Go to `Window` and open `HLAE-CamIO-To-AE-Cam_2_0.jsx`  
![image](https://github.com/user-attachments/assets/41d22338-db19-415e-b36a-d5a0251308f1)  
Press [Import HLAE CamIO], choose your recorded `cam_main.cam` and click [OK]  
![image](https://github.com/user-attachments/assets/c73d21bf-0aeb-4460-80a4-fa42aeb97fee)  
After importing the camera, switch its properties keyframe interpolation from linear to hold (select all keyframes, right click, toggle hold keyframes) otherwise your tracking will be inaccurate  
![image](https://github.com/user-attachments/assets/04b1d39f-3673-484c-a389-4472c3883d0e)  
5. Done! Now you can add 3d layers/objects and they will be perfectly tracked  

https://github.com/user-attachments/assets/870abdf7-4395-4111-a443-79b065c77361  

<br>
</details>


<details>
<summary> >>> Campath auto-save and load (campath.xml) </summary>
<br>

1. Open _core.cfg and add `campath` stream to your streams preset  
![image](https://github.com/user-attachments/assets/1b0f94d6-16d2-484c-a85e-f0f3154dadea)  
2. Create a campath and record a cinematic  
3. Go to the take folder  
4. Copy `campath.xml` and paste it to the game folder `..\Counter-Strike Global Offensive\game\bin\win64`  
5. Load the campath by typing `mirv_campath load campath.xml`  

<br>
</details>


<details>
<summary> >>> [Outdated] How to record depth using (Reshade)  </summary>
<br>

1. Install reshade
2. Download `junior.fx`: https://drive.google.com/file/d/1Q1N6ctyhJJeUcbMZSNeeXieprOcjH8jj/view?usp=sharing  
Place `junior.fx` to `<reshade_folder>\reshade-shaders\Shaders`  
> Junior.fx creator: https://github.com/jooonior  
3. Enable this reshade effect and adjust its parameters:
> Far Plane: 50  
> Present type: Grayscale  
> Dithered (checked)  

![image](https://github.com/user-attachments/assets/0e205bd0-af51-4949-b3e7-b50cb794060f)

4. Open `_core.cfg` and switch recording preset to `utTrueSplit` (don't forget to save changes)  
5. Type `fe` in the console to apply changes  
6. Do the recording  
7. Enjoy your depth  

<br>
</details>



<details>
<summary> >>> [Outdated] High precision depth (Reshade) </summary>
<br>

### How to record high precision depth
1. Install reshade
2. Download `junior.fx`: https://drive.google.com/file/d/1Q1N6ctyhJJeUcbMZSNeeXieprOcjH8jj/view?usp=sharing  
Place `junior.fx` to `<reshade_folder>\reshade-shaders\Shaders`  
> Junior.fx creator: https://github.com/jooonior  
3. Enable this reshade effect and adjust its parameters:
> Far Plane: 50  
> Present type: Full RGB  

![image](https://github.com/user-attachments/assets/1c6acf14-f1cb-4ac8-877f-c66d062a91ee)  

4. Open `_core.cfg` and switch recording preset to `utTrueSplit` (don't forget to save changes)  
5. Type `fe` in the console to apply changes you made in `_core.cfg`  
6. Do the recording  

### How to convert `RGB depth` to `Grayscale depth`  
> 
1. Install AE_tl_math (after effects plugin): https://github.com/crazylafo/AE_tl_math  
2. Set AE project to 32bit and import rgb depth  
3. Apply tl_maths effect and press SETUP  
4. Paste the following glsl code and hit APPLY:  
```glsl
vec3 outputRgb;

// Get depth from RGB data.
float val = inputRgb.x * 256 * 256 + inputRgb.y * 256 + inputRgb.z;
val /= 65535;  // 2^16 - 1

return vec3(val);
```
![image](https://github.com/user-attachments/assets/1659db10-3d9d-4561-bdfd-bb3f15c040cf)

5. Add the video to render queue (ctrl + m)
6. Export as EXR sequence  
![image](https://github.com/user-attachments/assets/d7ae326d-e5bd-49a1-831b-dcfc18ef11e4)
7. Import back to AE and set the framerate of your original rgb depth  
![image](https://github.com/user-attachments/assets/84c344b6-4420-4fb3-878a-60b8296d32e4)  

<br>
</details>


<br>
</details>