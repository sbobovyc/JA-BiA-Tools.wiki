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
