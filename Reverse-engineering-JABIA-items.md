Having reverse engineered the character data structure and how weapon durability is calculated, I wanted to reverse engineer data structures of weapons, ammunition and items. These are defined in text files like weapons.txt, ammo.txt and items.txt.

I know that the maximum weapon durability of the currently used weapon is accessed here:
```
.text:005420C4 cvtsi2ss xmm0, dword ptr [eax+0Ch]      ; get max durability of weapon and convert it to float
```
So, eax points to weapon the beginning of the weapon data structure.

Set the weapon to ak47 and compare to what is in weapons.txt. Started dissecting the data structure with help of cheat engine.

This corresponds to the Armament comment in weapons.txt
```
#define LAUNCHER 0
#define RIFLE 1
#define HANDGUN 2
#define KNIFE 3
#define NONE 4

Ammunition types
#define NONE 0
#define 357cal 1
#define 38cal 3
and so on
```

Looking at which function access the weapon id, I saw this:
```
00431554 - 0FB7 4E 04  - movzx ecx,word ptr [esi+04]
004240B4 - 0FB7 48 04  - movzx ecx,word ptr [eax+04]
00417258 - 0FB7 4A 04  - movzx ecx,word ptr [edx+04]
00417280 - 0FB7 49 04  - movzx ecx,word ptr [ecx+04]
```
So weapon data structure starts 4 bytes before the id.