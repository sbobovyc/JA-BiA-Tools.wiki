1. Watched which instructions accessed the items slot while a key is there.
2. Noted which instructions used the address while not interacting with any doors.  
3. Noted which instructions used the address when hovering over a locked door.
4. Found one instruction that accesses the variable only when hovering over the door.  

I then traced through the code to figure out how the key id in the character's inventory was used. Here is the dump of the instructions with comments:  
```
005335F8  |> 0FB787 9001000>MOVZX EAX,WORD PTR DS:[EDI+190]          ;  EDI is ptr to character, +190 is offset to item (in this case keys)
005335FF  |. 66:83F8 FF     CMP AX,0FFFF			     ; is the item slot empty?, if yes then go to exit
00533603  |. 74 1D          JE SHORT GameJABi.00533622
00533605  |. 0FBFD0         MOVSX EDX,AX			     ; copy the id of the key in character's inventory to EDX
00533608  |. 8B45 0C        MOV EAX,DWORD PTR SS:[EBP+C]	     ; copy address of some floating point variable to EAX
0053360B  |. F3:0F2C08      CVTTSS2SI ECX,DWORD PTR DS:[EAX]	     ; convert float value at address EAX to integer and store in ECX, this is the correct key id for this door
0053360F  |. 3BD1           CMP EDX,ECX				     ; is the key in the inventory the right one?
00533611     75 0F          JNZ SHORT GameJABi.00533622		     ; if the IDs don't match, then go to exit
00533613  |. D905 C0D97100  FLD DWORD PTR DS:[71D9C0]		     ; else, load magic constant into FPU stack
00533619  |. 5F             POP EDI
0053361A  |. 5E             POP ESI
0053361B  |. 5B             POP EBX
0053361C  |. 8BE5           MOV ESP,EBP
0053361E  |. 5D             POP EBP
0053361F  |. C2 0800        RETN 8				     ; hit this return when character has the right key
00533622  |> D9EE           FLDZ                                     ;  Default case of switch, load zero into FPU stack
00533624  |. 5F             POP EDI
00533625  |. 5E             POP ESI
00533626  |. 5B             POP EBX
00533627  |. 8BE5           MOV ESP,EBP
00533629  |. 5D             POP EBP
0053362A  \. C2 0800        RETN 8				     ; hit this return when character has the wrong key
```  
To make any key open any locked door, I just replaced the JNZ at 0x533611 with NOPs.
