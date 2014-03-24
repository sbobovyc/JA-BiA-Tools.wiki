Having reverse engineered the character data structure and how weapon durability is calculated, I wanted to reverse engineer data structures of weapons, ammunition and items. These are defined in text files like weapons.txt, ammo.txt and items.txt.

I know that the maximum weapon durability of the currently used weapon is accessed here:
```
.text:005420C4 cvtsi2ss xmm0, dword ptr [eax+0Ch]      ; get max durability of weapon and convert it to float
```
So, eax points to weapon data structure, with the durability 0xC bytes from the begging of the structure.

I set the merc's weapon to FN FAL. Using cheat engine, I started dissecting the data structure, comparing the values I saw to one's found in weapons.txt.

Here is what cheat engine found automatically:
![weapon_struct](https://raw.githubusercontent.com/sbobovyc/JA-BiA-Tools/blender_0.9_tools/doc/weapon_constructor/weapon_struct.png)

Looking at which function access the weapon id, I saw this:
```
00431554 - 0FB7 4E 04  - movzx ecx,word ptr [esi+04]
004240B4 - 0FB7 48 04  - movzx ecx,word ptr [eax+04]
00417258 - 0FB7 4A 04  - movzx ecx,word ptr [edx+04]
00417280 - 0FB7 49 04  - movzx ecx,word ptr [ecx+04]
```
So, weapon data structure starts 4 bytes before the id. To determine the size of the data structure, I added a few different offsets to the weapon pointer till I could see the ID of the next weapon. I found that it is 128 bytes long.

Once weapons are parsed from config files, their addresses don't change. At this point, I then started pocking around with the unknown fields. Here are some of the things I did:
* Set two weapons to have the same exact configs. Only the thing that changed was the last pointer.
* Set two weapons to be the same except for one not being deliverable. Figured out which was deliverable bit.
* Set two weapons to be the same except for one with DisableAttachments. Figured out which was disalbeattachments bit.

Also, weapons.txt had some useful comments. This led me to figure out the Armament field.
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
Here is the more complete dissection of the data structure:
![weapon_struct_dissect](https://raw.githubusercontent.com/sbobovyc/JA-BiA-Tools/blender_0.9_tools/doc/weapon_constructor/weapon_struct_dissect.png)