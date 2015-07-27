To figure out how loot was dropped, I needed to know which functions accessed the inventory when an enemy is killed. Using the character debugger, switched one of the enemies to human militia side. I also noted the memory address of that particular enemy and used Cheat Engine's dissect data structure feature to find the address of the equipped helmet. I used the "Find out what accesses this address" breakpoint to figure out from where the inventory is accessed.

![loot_drop_start](https://github.com/sbobovyc/JA-BiA-Tools/blob/master/doc/loot_drop/loot_drop_start.png)

![loot_drop_cap](https://github.com/sbobovyc/JA-BiA-Tools/blob/master/doc/loot_drop/loot_drop_cap.png)

The "loot drop" function starts here:
```
GameJABiA.exe+13A3F0 - fld qword ptr [GameJABiA.exe+33AE48]
```

Backtracking, the loot drop function is called from:
```
GameJABiA.exe+162A40 - jmp GameJABiA.exe+162A59
GameJABiA.exe+162A42 - mov ecx,[ebp+00003154]
GameJABiA.exe+162A48 - push ecx
GameJABiA.exe+162A49 - lea edx,[esp+48]
GameJABiA.exe+162A4D - push edx
GameJABiA.exe+162A4E - lea esi,[eax+00000178]     // get pointer to character inventory
GameJABiA.exe+162A54 - call GameJABiA.exe+13A3F0  // call loot drop function
```

So, EAX contains the pointer to the character and offset 0x178 is the address of the character inventory. The loot drop function signature is:
```
void __userpurge loot_drop(int a1<esi>, int a2, int a3)
a1 is pointer to character inventory,
a2 is pointer to be used by item drop function,
a3 is some kind of random seed
```

I placed a breakpoint on loot_drop and followed its execution. The execution can be summarized like this. Each equipment slot is checked if it contains an item and the type of the item. If the item type is special, hat, eye wear, vest or weapon attachment then it will not be dropped. Items that are eligible for drops have their durability recalculated and if it is high enough then the item has a chance of being dropped. Once exception is ammo, which does not have durability, so it always get dropped. 

The first the loop looks at the character's equipped items:
```
.text:0053A3FF loc_53A3FF:                             ; CODE XREF: loot_drop+50j
.text:0053A3FF cmp     word ptr [esi+ebx*8+10h], 0FFFFh ; is currently equipped item 0xFFFF (i.e. empty)?
.text:0053A405 jz      short loc_53A43C                ; jumptable 0053A413 default case
.text:0053A407 cmp     ebx, 8                          ; switch 9 cases, is couner > 8?
.text:0053A40A ja      short loc_53A43C                ; jumptable 0053A413 default case
.text:0053A40C movzx   eax, ds:byte_53A540[ebx]        ; get switch case from jump table
.text:0053A413 jmp     ds:off_53A530[eax*4]            ; switch jump
.text:0053A41A
.text:0053A41A loc_53A41A:                             ; DATA XREF: .text:off_53A530o
.text:0053A41A cmp     word ptr [esi+52h], 0           ;  jumptable 0053A413 case 8
.text:0053A41A                                         ;  if ammo > 0, drop it
.text:0053A41F setnle  al
.text:0053A422 test    al, al
.text:0053A424 jz      short loc_53A43C                ; jumptable 0053A413 default case
.text:0053A426
.text:0053A426 call_drop_item:                         ; CODE XREF: loot_drop+E5j
.text:0053A426                                         ; loot_drop+139j
.text:0053A426 mov     edi, [esp+0Ch+arg_0]            ; in this label, drop the selected item
.text:0053A42A fstp    st
.text:0053A42C lea     eax, [esi+ebx*8+10h]
.text:0053A430 push    eax
.text:0053A431 call    sub_430C40
.text:0053A436 fld     ds:dbl_73AE48
.text:0053A43C
.text:0053A43C loc_53A43C:                             ; CODE XREF: loot_drop+15j
.text:0053A43C                                         ; loot_drop+1Aj ...
.text:0053A43C inc     ebx                             ; jumptable 0053A413 default case
.text:0053A43D cmp     ebx, 0Ah                        ; loop through the 10 equipped items (hat, weapon, vest, etc)
.text:0053A440 jb      short loc_53A3FF                ; equipped items loop
```


When the primary weapon is dropped, it's durability is randomly reduced:
```
.text:0053A48C movsx   edi, word ptr [esi+14h]         ; jumptable 0053A413 case 0, get durability of weapon
.text:0053A490 mov     ecx, ebp
.text:0053A492 call    sub_495B20
.text:0053A497 mul     edi
.text:0053A499 mov     cl, 20h
.text:0053A49B call    sub_6C9C30
.text:0053A4A0 cmp     ax, 6                           ; is new weapon durability above 6?
.text:0053A4A4 mov     [esi+14h], ax                   ; save new calculated durability in character struct
.text:0053A4A8 jle     short loc_53A43C                ; jumptable 0053A413 default case
```

Same with shirt, shoes, and pants:
```
.text:0053A4DA movsx   edi, word ptr [esi+ebx*8+14h]   ; jumptable 0053A413 cases 4,6,7 (get durability of shirt, shoes, pants)
.text:0053A4DF mov     ecx, ebp
.text:0053A4E1 call    sub_495B20
.text:0053A4E6 mul     edi
.text:0053A4E8 mov     cl, 20h
.text:0053A4EA call    sub_6C9C30
.text:0053A4EF cmp     ax, 0Ah                         ; is new item durability above 10?
.text:0053A4F3 mov     [esi+ebx*8+14h], ax             ; save new calculated durability in character struct
.text:0053A4F8 jle     loc_53A43C                      ; jumptable 0053A413 default case
```

The decision of how to deal with an equipped item is done through a switch statement which is implemented through a jump table.

Address 0x53A540 contains a jump table:
```
.text:0053A52E align 10h
.text:0053A530 off_53A530 dd offset loc_53A48C         ; DATA XREF: loot_drop+23r
.text:0053A530 dd offset loc_53A4DA                    ; jump table for switch statement
.text:0053A530 dd offset loc_53A41A
.text:0053A530 dd offset loc_53A43C
.text:0053A540 byte_53A540 db      0,     3,     3,     3 ; DATA XREF: loot_drop+1Cr
.text:0053A540 db      1,     3,     1,     1          ; indirect table for switch statement
.text:0053A540 db      2
.text:0053A549 align 10h
```

All unequipped items always drop.
Equipped weapon has a 25% drop rate, if durability is above 6.
Equipped shirt, shoes, pants has 12.5% drop rate, if durability is above 10.
Equipped ammo always drops.
Equipped specials, helmet, eye wear, vest, weapon attachments do not drop.
```
0072FA14 location of weapon drop percentage, default 0.25 also seems to be used in perception calculations. 
00728F48 location of item drop percentage, default 0.125.

GameJABiA.exe+13A3F0 - DD 05 48AE7300        - fld qword ptr [GameJABiA.exe+33AE48]
GameJABiA.exe+13A3F6 - 53                    - push ebx
GameJABiA.exe+13A3F7 - 55                    - push ebp
GameJABiA.exe+13A3F8 - 8B 6C 24 10           - mov ebp,[esp+10]
GameJABiA.exe+13A3FC - 57                    - push edi
GameJABiA.exe+13A3FD - 33 DB                 - xor ebx,ebx
GameJABiA.exe+13A3FF - 66 83 7C DE 10 FF     - cmp word ptr [esi+ebx*8+10],FF		// is item slot empty? ebx is a counter
GameJABiA.exe+13A405 - 74 35                 - je GameJABiA.exe+13A43C
GameJABiA.exe+13A407 - 83 FB 08              - cmp ebx,08					// switch (cases 0..8)
GameJABiA.exe+13A40A - 77 30                 - ja GameJABiA.exe+13A43C
GameJABiA.exe+13A40C - 0FB6 83 40A55300      - movzx eax,byte ptr [ebx+GameJABiA.exe+13A540] // 0x53a540 is indirect table for switch [0, 3, 3, 3, 1, 3, 1, 1, 2]
GameJABiA.exe+13A413 - FF 24 85 30A55300     - jmp dword ptr [eax*4+GameJABiA.exe+13A530]
GameJABiA.exe+13A41A - 66 83 7E 52 00        - cmp word ptr [esi+52],00
GameJABiA.exe+13A41F - 0F9F C0               - setg al
GameJABiA.exe+13A422 - 84 C0                 - test al,al


.text:0053A4C5 fld     ds:flt_72FA14 // load 0.25
```



The weapons drop percentage is set by:
```
0053A4C5 | D9 05 14 FA 72 00        | fld dword ptr ds:[72FA14]               
```

The FLD instruction pushes the value at address 0x72FA14 into the FPU register stack. I just patch this instruction to load 1.0 so that weapons are always dropped. 
