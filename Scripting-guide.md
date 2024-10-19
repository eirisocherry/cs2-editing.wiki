Helpful detailed guide: https://steamcommunity.com/sharedfiles/filedetails/?id=314801693  

<details>
<summary> Comment </summary>
<br>

### How to comment?
Add `//` before the line  

Example:  
`// This line will be ignored by the game console`  

<br>
</details>



<details>
<summary> Must know commands </summary>
<br>

`find <name>`  
Example: `find ragdoll` // Echo every command that has `ragdoll` in its name or description  
All CS2 commands (press [F3] for searching): https://developer.valvesoftware.com/wiki/List_of_Counter-Strike_2_console_commands_and_variables  

`help <command>`  
Example: `help host_timescale` // View information about `host_timescale` command  

`echo "<text>"`  
Example: `echo "hi, world"` // Echo `"hi, world"` into the console  

`exec <config_name>`  
Example: `exec _core`	// Execute/activate `_core.cfg`  
Configs folder: `..\Counter-Strike Global Offensive\game\csgo\cfg`  
Configs must have `.cfg` extension, not `.txt`  
If you can't see the extensions: https://www.youtube.com/watch?v=5CJY7nbjpRk  

`clear`	// Clear console  

`play <path to the sound>`  
Example: `play \sounds\buttons\bell1.vsnd_c` // Play bell sound  
All CS2 sounds: https://github.com/eirisocherry/cs2-editing/wiki/CS2-sounds  

<br>
</details>



<details>
<summary> Binds </summary>
<br>

### What is a bind?
Bind is a command you use to link a console command to a keyboard key  

### How to bind?
`bind "<key>" "<command1; command2; commandN>"`  

Example #1: `bind "j" "+jump"` // Bind jump action to `j`  
Example #2: `bind "m" "snd_voipvolume 0; echo Voice chat has been muted"` // Bind mute actions to `m`  

Key codes: https://totalcsgo.com/binds/keys  
Default binds: `..\Counter-Strike Global Offensive\game\csgo\cfg\user_keys_default.vcfg`  
Your current custom binds: `..\Steam\userdata\<ID>\730\local\cfg\cs2_user_keys_0_slot0.vcfg`  
Your current config: `..\Steam\userdata\<ID>\730\local\cfg\config.cfg`  

### How to unbind?
`unbind "<key>"`  
Example: `unbind "j"` // Unbind `j`  

`unbindall` // Unbind all keyboard keys  

<br>
</details>



<details>
<summary> Aliases </summary>
<br>

<details>
<summary> >>> Basics </summary>
<br>

### What is an alias?
I would call it a trigger, it's the same thing as a bind, but for words that you type in the console, not for keyboard keys  

### How to create an alias?
`alias "<word>" "<command1; command2; commandN>"`  

Example#1: `alias "lockfps" "fps_max 120"` // Bind `fps_max 120` command to word `lockfps`  
`lockfps` // Activate `lockfps` alias (your framerate will be locked at 120 fps)  

Example#2: `alias "gg" "say Well played!; play \sounds\ui\beepclear.vsnd_c"` // Bind `say Well played!; play \sounds\ui\beepclear.vsnd_c` to word `gg`  
`gg` // Activate `gg` alias (it will make you say `Well played!` in the chat and play a beepclear sound)  

### How to remove an alias?
`alias "<word>"`  
or you can simply rejoin the game  

Example: `alias "lockfps"` // Clear `lockfps` alias  

<br>
</details>



<details>
<summary> >>> Advanced </summary>
<br>

### How to create a toggle alias?  
```
alias "function" "function_on"
alias "function_on" "<command1; command2; commandN>; alias function function_off"
alias "function_off" "<command1; command2; commandN>; alias function function_on"
function
```

Every time you type `function` in the console  
it will activate `function_on` alias  
that will activate some commands and rebind `function` alias, so it activates `function_off` or `function_on` alias next time  

Example, toggle alias that freezes/unfreezes bots:  
`alias "botstop" "botstop_on"`  
`alias "botstop_on" "alias botstop botstop_off; bot_stop 1; echo [x] BOTS have been STOPPED; play common\wpn_denyselect"`  
`alias "botstop_off" "alias botstop botstop_on; bot_stop 0; echo (+) BOTS are MOVING; play ui\beepclear"`  

<br>
</details>

<br>
</details>

<details>
<summary> Toggle binds </summary>
<br>

### How to create a toggle bind?  
Create a toggle alias and then just bind the main alias to a keyboard key  
```
bind <key> "function" // Bind 'function' toggle alias to a keyboard key
alias "function" "function_on"
alias "function_on" "<command1; command2; commandN>; alias function function_off"
alias "function_off" "<command1; command2; commandN>; alias function function_on"
```

Example, chat visibility toggle bind:  
```
bind "p" "chat"
alias "chat" "chat_on"
alias "chat_on" "alias chat chat_off; cl_chatfilters 63; echo +chat; play ui\beepclear"
alias "chat_off" "alias chat chat_on; cl_chatfilters 0; echo -chat; play common\wpn_denyselect"
```

<br>
</details>



<details>
<summary> Hold binds </summary>
<br>

### How to create a hold bind?
```
bind <key> "+function" // Bind '+function' alias to a key
alias "+function" "<command1; command2; commandN>"	// Activate certain commands when holding a key
alias "-function" "<command1; command2; commandN>"	// Activate another certain commands when unholding a key
```

Example, slow demo playback speed hold bind:
```
bind b "+slow"
alias "+slow" "host_timescale 0; host_framerate 300; demo_resume; mirv_input cfg ksens 0; mirv_input cfg msens 0.12"
alias "-slow" "host_timescale 0; host_framerate 10000000; demo_resume; mirv_input cfg ksens 30000; mirv_input cfg msens 2000"
```

<br>
</details>