1. Watched which instructions accessed the items slot while a key is there.
2. Noted which instructions used the address while not interacting with any doors.  
3. Noted which instructions used the address when hovering over a locked door.
4. Found one instruction that accesses the variable only when hovering over the door.  

I then traced through the code to figure out how the key id in the character's inventory was used. Here is the dump of the instructions with comments:  
```
005335F8  |> 0FB787 9001000>MOVZX EAX,WORD PTR DS:[EDI+190]  ;  EDI is ptr to character, +190 is offset to item (in this case keys)
005335FF  |. 66:83F8 FF     CMP AX,0FFFF			         ; is the item slot empty?, if yes then go to exit
00533603  |. 74 1D          JE SHORT GameJABi.00533622
00533605  |. 0FBFD0         MOVSX EDX,AX			         ; copy the id of the key in character's inventory to EDX
00533608  |. 8B45 0C        MOV EAX,DWORD PTR SS:[EBP+C]	 ; copy address of some floating point variable to EAX
0053360B  |. F3:0F2C08      CVTTSS2SI ECX,DWORD PTR DS:[EAX] ; convert float value at address EAX to integer and store in ECX, this is the correct key id for this door
0053360F  |. 3BD1           CMP EDX,ECX				         ; is the key in the inventory the right one?
00533611     75 0F          JNZ SHORT GameJABi.00533622		 ; if the IDs don't match, then go to exit
00533613  |. D905 C0D97100  FLD DWORD PTR DS:[71D9C0]		 ; else, load magic constant into FPU stack
00533619  |. 5F             POP EDI
0053361A  |. 5E             POP ESI
0053361B  |. 5B             POP EBX
0053361C  |. 8BE5           MOV ESP,EBP
0053361E  |. 5D             POP EBP
0053361F  |. C2 0800        RETN 8				             ; hit this return when character has the right key
00533622  |> D9EE           FLDZ                             ;  Default case of switch, load zero into FPU stack
00533624  |. 5F             POP EDI
00533625  |. 5E             POP ESI
00533626  |. 5B             POP EBX
00533627  |. 8BE5           MOV ESP,EBP
00533629  |. 5D             POP EBP
0053362A  \. C2 0800        RETN 8				             ; hit this return when character has the wrong key
```  
I replaced the JNZ at 0x533611 with NOPs. At this point, hovering the mouse over the door showed an unlock icon.  However, when clicking the door to unlock, the character would say that he could not do that. I again put a watch on the door keys. One instruction was accessing the memory location when I tried to click on the door.

```
0058425E   0FB780 90010000  MOVZX EAX,WORD PTR DS:[EAX+190]      ; access key id in character's inventory
00584265   F3:0F2A81 C80000>CVTSI2SS XMM0,DWORD PTR DS:[ECX+C8]  ; get key id that will open the door
0058426D   66:83F8 FF       CMP AX,0FFFF			 ; is inventory slot empty?
00584271   74 15            JE SHORT GameJABi.00584288
00584273   0FBFC8           MOVSX ECX,AX			 ; copy character key id to ECX
00584276   F3:0F2CD0        CVTTSS2SI EDX,XMM0			 ; convert key from float to int
0058427A   3BCA             CMP ECX,EDX				 ; are they equal?
0058427C   75 0A            JNZ SHORT GameJABi.00584288
0058427E   F3:0F1005 C0D971>MOVSS XMM0,DWORD PTR DS:[71D9C0]	 ; store key is good flag
00584286   EB 03            JMP SHORT GameJABi.0058428B
00584288   0F57C0           XORPS XMM0,XMM0			 ; zero out XMM0
0058428B   F3:0F2CC0        CVTTSS2SI EAX,XMM0
0058428F   85C0             TEST EAX,EAX
00584291  ^0F8E 57FFFFFF    JLE GameJABi.005841EE
00584297   B0 01            MOV AL,1                                 ; Default case of switch 005841DE
00584299   8BE5             MOV ESP,EBP
0058429B   5D               POP EBP
0058429C   C3               RETN
```  

I replaced the JNZ at 0x0058427C with NOPs. Now the merc would try to open the door, but then would say he could not. Again, I looked at the instructions that accessed the memory address of the keys. The following instructions are responsible for unlocking the door:  
```
0058432D   0FBF88 90010000  MOVSX ECX,WORD PTR DS:[EAX+190]
00584334   8BBE C8000000    MOV EDI,DWORD PTR DS:[ESI+C8]
0058433A   05 78010000      ADD EAX,178
0058433F   83F9 FF          CMP ECX,-1
00584342   74 64            JE SHORT GameJABi.005843A8
00584344   8B40 0C          MOV EAX,DWORD PTR DS:[EAX+C]
00584347   51               PUSH ECX
00584348   E8 F32CE9FF      CALL GameJABi.00417040
0058434D   85C0             TEST EAX,EAX
0058434F   74 57            JE SHORT GameJABi.005843A8
00584351   8338 03          CMP DWORD PTR DS:[EAX],3
00584354   75 52            JNZ SHORT GameJABi.005843A8
00584356   8378 34 05       CMP DWORD PTR DS:[EAX+34],5
0058435A   75 4C            JNZ SHORT GameJABi.005843A8
0058435C   8378 38 01       CMP DWORD PTR DS:[EAX+38],1
00584360   75 46            JNZ SHORT GameJABi.005843A8   ; NOP this
00584362   0FBF48 04        MOVSX ECX,WORD PTR DS:[EAX+4]
00584366   3BCF             CMP ECX,EDI
00584368   75 3E            JNZ SHORT GameJABi.005843A8    ; NOP this
0058436A   8B16             MOV EDX,DWORD PTR DS:[ESI]
0058436C   8B42 20          MOV EAX,DWORD PTR DS:[EDX+20]
0058436F   6A FF            PUSH -1
00584371   8BCE             MOV ECX,ESI
00584373   FFD0             CALL EAX
00584375   6A 20            PUSH 20
00584377   E8 A42DE8FF      CALL GameJABi.00407120
0058437C   8BC8             MOV ECX,EAX
0058437E   E8 AD16E8FF      CALL GameJABi.00405A30
00584383   8BF0             MOV ESI,EAX
00584385   85F6             TEST ESI,ESI
00584387   74 27            JE SHORT GameJABi.005843B0
00584389   8B4B 08          MOV ECX,DWORD PTR DS:[EBX+8]
0058438C   D905 60CC7000    FLD DWORD PTR DS:[70CC60]
00584392   81C1 4C010000    ADD ECX,14C
00584398   51               PUSH ECX
00584399   B8 28000000      MOV EAX,28
0058439E   D91C24           FSTP DWORD PTR SS:[ESP]
005843A1   E8 3A58F9FF      CALL GameJABi.00519BE0
005843A6   EB 0A            JMP SHORT GameJABi.005843B2
```

I did not fully reverse engineer this listing and instead compared which instructions in this listing where executing when using the right and the wrong key. Replacing 0x00584368 and 0x00584368 yielded the result I wanted.  

**Conclusion**  
This hack allows any locked door to be opened with any key. 

