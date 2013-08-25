This is a story how I added a money cheat to my JABIA character debugger.  

**Reconnaissance**  
I began by starting the game and attaching Cheat Engine. I scanned with CE for my current balance of $20310. CE found 30 different location with that value, so I picked up some cash from the map and my balanced changed to $20322. I rescanned for that value and narrowed the search space to 9 addresses. I picked up some more cash and saw that all of the addresses kept being updated to my current balance. It was clear that the balance got copied around. I started with changing the value of the top address to 999999 and got lucky. My balanced changed to that value.  

**Looking at assembly**  
Now that I knew where the balance was, I needed to find out which functions accessed this value. CE has a great feature called "Find out what accesses this address." For it to work, I had to get around Steam's anti debugging. Anti-anti-debugger helped me with that. CE told me that the balance was getting accessed form these places:
```
00459745 - 8B 42 20  - mov eax,[edx+20]  
004169EF - 8B 40 20  - mov eax,[eax+20]  
```

I choose to look at the first address. Looking at the disassembly with IDA, this is what I saw:

```
.text:0045972E loc_45972E:                             ; CODE XREF: access_game_info+99j  
.text:0045972E mov     ecx, [ebx+0A84h]  
.text:00459734 mov     edi, [esp+3Ch+arg_0]  
.text:00459738 cmp     byte ptr [edi+0B0h], 0  
.text:0045973F mov     edx, [ecx+84h]  
.text:00459745 mov     eax, [edx+20h]                      ; money gets read here  
.text:00459748 lea     esi, [edi+0B0h]  
.text:0045974E mov     [esp+3Ch+var_10], 0Fh  
.text:00459756 mov     [esp+3Ch+var_14], 0  
.text:0045975E mov     byte ptr [esp+3Ch+var_24], 0  
.text:00459763 mov     [esi+8], eax  
.text:00459766 jz      short loc_45976B  
.text:00459768 mov     [esi+4], eax
```
This is just one routine that was part of a large function.  These three instructions are the pointer chasing needed to get to the balance:  
```
mov     ecx, [ebx+0A84h]  
mov     edx, [ecx+84h]  
eax, [edx+20h]  
```

**Hook**  
Looking through the whole function, I saw that ebx was being constantly used to access data and that its value was set at the very beginning of the function and never overwritten. The next step was to put a return hook in which I could save the pointer to the data structure that contained the balance. I choose to put this hook right at the beginning of stack cleanup.
```
__declspec(naked) void* mySaveGameParseReturn(){	
	__asm{  
                pushad;  
                // pointer chase to get pointer to game state  
                mov esi, DWORD PTR DS:[ebx + 0xA84];  
                mov eax, [esi + 0x84];  
                mov CurrentSaveGamePtr, eax;  
                popad;  
                pop ecx;  
                pop edi;  
                pop esi;  
                pop ebp;  
                pop ebx;  
                add esp, 0x28;  
                retn 8;  
       }  
}
```
I save the registers with pushadd, do the pointer chasing to get the address of the game state structure, and then restore the registers with popad and clean up the stack.  

**Conclusion**  
Once I had the hook in place, I modified the character debugger gui to support changing the balance. This method is reliable since the hooked function gets called every frame. 


