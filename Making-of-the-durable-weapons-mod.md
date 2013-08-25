This is a story of how I made JABIA weapons more durable.

**Reconnaissance**  
I reverse engineered the character data structure a while ago. It contains various character statistics and inventory. The details can be found by looking at the source code. One of the pieces of information that is in the character data structure is the durability of the currently held weapon. I know that each time the mercenary shoots a firearm, one point of durability is subtracted. Also, once durability gets below a certain threshold, the firearm starts to jam.  

Knowing these facts, I fired up the game with the character debugger turned on. Character debugger conveniently displays the memory address of the currently selected character. Once I have the the character's base address, I used Cheat Engine's structure dissect to find the address of the currently held weapon's durability. Once I had the address, I asked Cheat Engine to tell me what accessed the durability. 

Going back to the game, I move the mercenary around, opened the inventory, traded with another merc. I did everything except fire the weapon. This exercised all the code that referenced the durability without modifying it. Then, I fired the weapon once. A few new functions where now accessing the durability. I looked at each of those calls to see where the durability was being modified.  

**Looking at assembly**  
One function was clearly where the durability was modified:
```
.text:0054226F loc_54226F:                             ; CODE XREF: sub_542120+E9j
.text:0054226F cmp     [ecx+188h], di                  ; di is 0xFFFF
.text:00542276 jz      short loc_542298                ; if weapon that fired is 0xFFFF, jump
.text:00542278 movsx   eax, word ptr [ecx+18Ch]        ; copy old durability to eax
.text:0054227F mov     ebp, [esp+37Ch+var_324]
.text:00542283 sub     eax, 1                          ; subtract 1 from old durability
.text:00542286 mov     edx, 0                          ; zero edx
.text:0054228B sets    dl
.text:0054228E dec     edx
.text:0054228F and     eax, edx
.text:00542291 mov     [ecx+18Ch], ax                  ; copy new weapon durability value to character struct
```

A very simple solution to durability degradation would be to patch `mov [ecx+18Ch]`, ax with 7 NOPs to prevent durability from changing. However, I choose not to go this route because it would make all the repair items useless and unbalance the game.  

There was another interesting function that accessed durability:        
```
.text:005420C4 loc_5420C4:                             ; CODE XREF: sub_542060+60
.text:005420C4 cvtsi2ss xmm0, dword ptr [eax+0Ch]      ; get max durability of weapon and convert it to float, haha got pointer to weapon!
.text:005420C9 movsx   ecx, [esi+JABIA_Character_inventory.weapon_in_hand_durability] ; copy weapon in hand durability to ecx
.text:005420CD mulss   xmm0, ds:dword_73AE80           ; multipley max durability by constant (0.9)
.text:005420D5 cvttss2si edi, xmm0                     ; convert result of multiplcation from float to int
.text:005420D9 mov     esi, edi                        ; copy max_durability*0.9 to esi
.text:005420DB sub     esi, ecx                        ; (max_durability*0.9) - current durability
.text:005420DD test    esi, esi
.text:005420DF jle     short loc_54210F                ; if esi < 0, then jump
.rdata:0073AE88 flt_73AE88 dd 0.02                      ; DATA XREF: sub_420FF
```
To summarize, if current weapon durability is less than 90% of maximum weapon durability, the weapon will jam.  

**Implementing the mod**  
After figuring this out, I patched the game to use a multiplier of 0.02 instead of 0.9 and set the weapon's durability to just a few hundred points. The weapon no longer jammed when fired. I quickly wrote a dll that patched the instruction `[F3 0F 59 05 80 AE 73 0] mulss xmm0, ds:dword_73AE80` to `[F3 0F 59 05 X X X X X]`, where the XXXX is the address of the new float multiple. The details could be found by looking at the source code of the mod. 

