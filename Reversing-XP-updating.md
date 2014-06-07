```
XP from actions gets updated here

_thiscall update_xp(void * this, int add_exp)
EAX has add_exp
ECX has this *

GameJABiA.exe+14C470 - 56                    - push esi				// push exp increase on stack
GameJABiA.exe+14C471 - 8B F0                 - mov esi,eax
GameJABiA.exe+14C473 - 32 C0                 - xor al,al			// zero out eax
GameJABiA.exe+14C475 - 85 F6                 - test esi,esi			// is esi 0?
GameJABiA.exe+14C477 - 7E 40                 - jle GameJABiA.exe+14C4B9		// if esi != 0
GameJABiA.exe+14C479 - 8B 51 10              - mov edx,[ecx+10]			// ecx is the character (this pointer - 0x10), get current exp from character datastructure and put it in edx
GameJABiA.exe+14C47C - 81 FA D8590000        - cmp edx,000059D8			// exp >= 23000?
GameJABiA.exe+14C482 - 73 35                 - jae GameJABiA.exe+14C4B9		// if yes, return
GameJABiA.exe+14C484 - 03 F2                 - add esi,edx 			// else
GameJABiA.exe+14C486 - 83 79 0C 0A           - cmp dword ptr [ecx+0C],0A	// level >= 10?
GameJABiA.exe+14C48A - 89 71 10              - mov [ecx+10],esi			// copy new exp into character datastructure
GameJABiA.exe+14C48D - 73 2A                 - jae GameJABiA.exe+14C4B9		// if yes, return
GameJABiA.exe+14C48F - 90                    - nop 
GameJABiA.exe+14C490 - 8B 51 0C              - mov edx,[ecx+0C]
GameJABiA.exe+14C493 - 3B 34 95 84DF7100     - cmp esi,[edx*4+GameJABiA.exe+31DF84] // find xp required for next level
GameJABiA.exe+14C49A - 72 1D                 - jb GameJABiA.exe+14C4B9
GameJABiA.exe+14C49C - 83 FA 0A              - cmp edx,0A
GameJABiA.exe+14C49F - 73 10                 - jae GameJABiA.exe+14C4B1
GameJABiA.exe+14C4A1 - 8D 42 01              - lea eax,[edx+01]
GameJABiA.exe+14C4A4 - 89 41 0C              - mov [ecx+0C],eax
GameJABiA.exe+14C4A7 - 8B 04 85 ACDF7100     - mov eax,[eax*4+GameJABiA.exe+31DFAC]	
GameJABiA.exe+14C4AE - 01 41 14              - add [ecx+14],eax			// add training points
GameJABiA.exe+14C4B1 - 83 79 0C 0A           - cmp dword ptr [ecx+0C],0A
GameJABiA.exe+14C4B5 - B0 01                 - mov al,01
GameJABiA.exe+14C4B7 - 72 D7                 - jb GameJABiA.exe+14C490
GameJABiA.exe+14C4B9 - 5E                    - pop esi
GameJABiA.exe+14C4BA - C3                    - ret 
```

```
	_asm{
		push esi	           // push exp increase on stack
		mov esi,eax
		xor al,al            // zero out eax
		test esi,esi         // is esi 0?
		jle jmp1     // if esi != 0 continue else jmp to return
		mov edx,DWORD PTR DS:[ecx+0x10]         // ecx is the character (this pointer - 0x110), get current exp from character datastructure and put it in edx
		cmp edx,0x000059D8         // exp >= 23000?
		jae jmp1     // if yes, return
		add esi,edx          // else
		cmp DWORD PTR DS: [ecx+0x0C],0x0A    // level >= 10?
		mov DWORD PTR DS:[ecx+0x10],esi         // copy new exp into character datastructure
		jae jmp1     // if yes, return
		nop 
	jmp3:
		mov edx,DWORD PTR DS:[ecx+0x0C]		
		CMP ESI,DWORD PTR DS:[EDX*4+0x71DF84] // find xp required for next level and compare to current level
		jb jmp1									// and current xp > xp for next level? if yes then don't jump
		cmp edx,0x0A							// current level >= 10?
		jae jmp2								// if yes then jump 
		lea eax,DWORD PTR DS:[edx+0x01]			// increment level
		mov DWORD PTR DS:[ecx+0x0C],eax			// store level in character data structure
		MOV EAX,DWORD PTR DS:[EAX*4+0x71DFAC]   // look up how many training points we get for this level
		mov eax, 0x2
		add DWORD PTR DS:[ecx+0x14],eax         // add 2 training points into character data structure
	jmp2:
		cmp DWORD PTR DS: [ecx+0x0C],0x0A		// current level < 10?
		mov al,0x01
		jb jmp3									// if yes, then jump
	jmp1:
		push ecx
		call changeCharacterStats                      // call custom function to increase stats
		pop ecx
		pop esi
		ret 
	}
```