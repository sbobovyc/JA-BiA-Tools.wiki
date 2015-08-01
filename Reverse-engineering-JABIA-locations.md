Memory scan for "meduna_airport" and found a list of map location objects in memory. Map locations are parsed on save game load. 

```
Part of Meduna airport object
6D 65 64 75 6E 61 5F 61 69 72 70 6F 72 74 00 BA 0E 00 00 00 0F 00 00 00 00 00 00 00 27 00 00 00
```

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