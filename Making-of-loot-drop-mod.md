Using character debugger, switched one of the enemies to human militia side. 
```
00562A4E | lea esi,dword ptr ds:[eax+178]          ; get pointer to character inventory
00562A54 | call gamejabia.53A3F0                   ; call loot drop function
```

```
offset 0053A3F0
void __userpurge weapon_drop(int a1<esi>, int a2, int a3)
a1 is pointer to character inventory,
a2 is pointer to be used by item drop function,
a3 is some kind of random seed




All unequiped items always drop.
Equiped weapon has a 25% drop rate, if durability is above 6.
Equiped shirt, shoes, pants has 12.5% drop rate, if durability is above 10.
Equiped ammo always drops.
Equiped specials, helmet, eyewear, vest, weapon attachments do not drop.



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