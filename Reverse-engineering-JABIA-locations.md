Memory scan for "meduna_airport" and found a list of map location objects in memory. Map locations are parsed on save game load. 

```
Part of Meduna airport object
6D 65 64 75 6E 61 5F 61 69 72 70 6F 72 74 00 BA 0E 00 00 00 0F 00 00 00 00 00 00 00 27 00 00 00
```
The strategy is to find the game loop functions by putting breakpoints on all the function returns, letting the game run in the main menu and collect which returns are hit, record them in a list and then remove these breakpoints. Let the game load a save, scanning for the byte pattern each time a breakpoint is hit. The first return where the byte pattern is found will be used to hook.  


I collected the loop return address while in the load save game menu. Unfortunately, the game crashed a lot so I had to collect the loop returns in stages, saving the addresses to Immunity's knowledge database and dumping it to disk. Once I got past some initial crashes, the game would pause every once in a while though return hook was supposed to resume the process. I was able to continuously update the list of black listed returns while resuming the process. This methodology was able to eliminate 473 function returns out of ~15,000. Using LogBpHook did not catch all loop returns, had to also use BpHook.



Constructor is at GameJABiA.exe+0x194451 and only executes once. State of each location must be saved in save game. Had to manually add a few addresses. 

Log data, item 15
 Address=00403697
 Message=[23:36:16] Single step event at GameJABi.00403697

Logging breakpoint hook executes too slowly to have the memory scan and the return sync up. 

!loadKnowledge  
!jabia  
!saveKnowledge  
!printKnowledge  
!collectLoopRets
!deleteBreakpoints