JaggedAllianceBia.exe is packed, so start the launcher, attach ollydbg, dump process with OllyDumpEx. Then using IDA, find call to CreateProcess.  

```
push    44h
push    0
lea     eax, [ebp+StartupInfo]
push    eax
call    sub_447B90
add     esp, 0Ch
mov     [ebp+StartupInfo.cb], 44h
mov     [ebp+lpCommandLine], offset aGamejabia_exe ; "GameJABiA.exe"
lea     ecx, [ebp+ProcessInformation]
push    ecx             ; lpProcessInformation
lea     edx, [ebp+StartupInfo]
push    edx             ; lpStartupInfo
push    0               ; lpCurrentDirectory
push    0               ; lpEnvironment
push    0               ; dwCreationFlags
push    0               ; bInheritHandles
push    0               ; lpThreadAttributes
push    0               ; lpProcessAttributes
mov     eax, [ebp+lpCommandLine]
push    eax             ; lpCommandLine
push    0               ; lpApplicationName
call    ds:CreateProcessA
mov     [ebp+var_3E4], eax
```
In this call, the launcher starts the game. The goal would be to hook this call.