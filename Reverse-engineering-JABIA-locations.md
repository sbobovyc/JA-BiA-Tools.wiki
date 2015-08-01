Memory scan for "meduna_airport" and found a list of map location objects in memory. Map locations are parsed on save game load. 

```
Part of Meduna airport object
6D 65 64 75 6E 61 5F 61 69 72 70 6F 72 74 00 BA 0E 00 00 00 0F 00 00 00 00 00 00 00 27 00 00 00
```
The strategy is to find the game loop functions by putting breakpoints on all the function returns, letting the game run in the main menu and collect which returns are hit, record them in a list and then remove these breakpoints. Let the game load a save, scanning for the byte pattern each time a breakpoint is hit. The first return where the byte pattern is found will be used to hook.  


Unfortunately, the game crashed a lot so I had to collect the loop returns in stages, saving the addresses to Immunity's knowledge database and dumping it to disk. Once I got past some initial crashes, the game would pause every once in a while though return hook was supposed to resume the process. I was able to continuously update the list of black listed returns while resuming the process. This methodology was able to eliminate 365 function returns out of ~15,000. 

Once I was able to run the game in the main menu without hitting breakpoints, I repeated the same process in the options, downloadable content, and load game menus to eliminate more function returns. Finally, the game boot up was similarly instrumented. 

```
#!/usr/bin/env python

import immlib
from immlib import LogBpHook, BpHook

class ReturnLog(LogBpHook):
    def __init__(self):
        LogBpHook.__init__(self)
    
    def run(self, regs):
        imm = immlib.Debugger()
        eip = regs["EIP"]
        imm.log("EIP is 0x%08X " % eip)
        imm.addKnowledge("0x%08X" % eip, eip)
        self.UnHook()
        imm.deleteBreakpoint(eip, eip+4)

def main(args):
    imm = immlib.Debugger()
    module = imm.getModule(imm.getDebuggedName())
    imm.log("module %s at 0x%08X" % (module, module.getBase()))

    # make sure module is analysed
    if not module.isAnalysed():
        module.Analyse()
    for f in imm.getAllFunctions(module.getBase()):
        for ret in imm.getFunctionEnd(f):                
            imm.log("function 0x%08X ret at 0x%08X" % (f, ret))
            hook = ReturnLog()
            hook.add("ReturnLog 0x%08X"%f, ret)

    return "Found returns, attached hooks"
```


Constructor is at GameJABiA.exe+0x194451 and only executes once. State of each location must be saved in save game. 


!loadKnowledge  
!jabia  
!saveKnowledge  
!printKnowledge  
!collectLoopRets
!deleteBreakpoints