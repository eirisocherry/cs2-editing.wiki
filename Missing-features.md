### Missing features compared to CSGO (October 19, 2024)

**HLAE**  
- No layers (you can't record several layers such as viewmodel, world, particles etc at the same time)  
but you can record screen + depth layers at the same time using the trick I showed in `Streams` category  
- No mirv_calcs (you can't lock camera to a weapon)  
but seems like it will be implemented someday: https://github.com/advancedfx/advancedfx/issues/873  
- mirv_aim is not released, but you can try the beta: https://github.com/advancedfx/advancedfx/issues/976  
- mirv_fov is not released, but you can try the beta: https://github.com/advancedfx/advancedfx/blob/main/misc/mirv-script/src/snippets/mirv_script_fov.ts  
this command allows you to change FOV without disabling scope's zoom animation  
- No mirv_pov (POV with realistic HUD)  
- No skinchanger for demos  
- Can't replace player models in demos  

**Game (cinematics related)**  
- Can't replace sky  
- Can't move shadows/sun  
- No on-the-screen console  
- Events command was deleted (`demo_listimportantticks`)  
- `cl_ragdoll_gravity` was deleted, it's now part of `sv_gravity`  
- Toggle skins visibility command was removed (`cl_custom_material_override`)  
- Brightness value command was deleted (`mat_force_tonemap_scale`)  

**Game (fake demo related)**  
- You can't respawn bots by holding a button anymore  
To respawn bots you need either to restart the game (`mp_restartgame 1`) or enable auto-respawn, so the bots will automatically respawn on death  
- `mat_fillrate` was deleted (this commands allows you to to disable white screen flashbang creates)  