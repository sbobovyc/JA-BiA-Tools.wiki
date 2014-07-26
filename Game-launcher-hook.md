Hooking the game executable is not reliable due to timing differences between PCs. Instead, hook the launcher's CreateProcess. Start the process in suspend, then inject mods, and lastly resume proccess.

JaggedAllianceBia.exe is packed, so start the launcher, attach ollydbg, dump process with OllyDumpEx. Then using IDA, find call to CreateProcessA.  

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

Using Microsoft Detours, I hook the CreateProcessA function call, modify the creation flags, and then call CreateProcessA:
```
// dllmain.cpp : Defines the entry point for the DLL application.
#include "stdafx.h"
#include "detours.h"

#pragma comment(lib,"detours.lib")

// Target pointer for the uninstrumented 
//

BOOL (WINAPI *pCreateProcessA) (
    _In_opt_ LPCSTR lpApplicationName,
    _Inout_opt_ LPSTR lpCommandLine,
    _In_opt_ LPSECURITY_ATTRIBUTES lpProcessAttributes,
    _In_opt_ LPSECURITY_ATTRIBUTES lpThreadAttributes,
    _In_ BOOL bInheritHandles,
    _In_ DWORD dwCreationFlags,
    _In_opt_ LPVOID lpEnvironment,
    _In_opt_ LPCSTR lpCurrentDirectory,
    _In_ LPSTARTUPINFOA lpStartupInfo,
    _Out_ LPPROCESS_INFORMATION lpProcessInformation
    ) = CreateProcessA;

BOOL WINAPI MyCreateProcessA(
    _In_opt_ LPCSTR lpApplicationName,
    _Inout_opt_ LPSTR lpCommandLine,
    _In_opt_ LPSECURITY_ATTRIBUTES lpProcessAttributes,
    _In_opt_ LPSECURITY_ATTRIBUTES lpThreadAttributes,
    _In_ BOOL bInheritHandles,
    _In_ DWORD dwCreationFlags,
    _In_opt_ LPVOID lpEnvironment,
    _In_opt_ LPCSTR lpCurrentDirectory,
    _In_ LPSTARTUPINFOA lpStartupInfo,
    _Out_ LPPROCESS_INFORMATION lpProcessInformation
    );


BOOL WINAPI DllMain(HINSTANCE hinst, DWORD dwReason, LPVOID reserved)
{
    if (DetourIsHelperProcess()) {
        return TRUE;
    }

    if (dwReason == DLL_PROCESS_ATTACH) {
        DetourRestoreAfterWith();
        DetourTransactionBegin();
        DetourUpdateThread(GetCurrentThread());
        DetourAttach(&(PVOID&)pCreateProcessA, MyCreateProcessA);
        DetourTransactionCommit();
    }
    else if (dwReason == DLL_PROCESS_DETACH) {
        DetourTransactionBegin();
        DetourUpdateThread(GetCurrentThread());
        DetourDetach(&(PVOID&)pCreateProcessA, MyCreateProcessA);
        DetourTransactionCommit();
    }
    return TRUE;
}

BOOL WINAPI MyCreateProcessA(
    _In_opt_ LPCSTR lpApplicationName,
    _Inout_opt_ LPSTR lpCommandLine,
    _In_opt_ LPSECURITY_ATTRIBUTES lpProcessAttributes,
    _In_opt_ LPSECURITY_ATTRIBUTES lpThreadAttributes,
    _In_ BOOL bInheritHandles,
    _In_ DWORD dwCreationFlags,
    _In_opt_ LPVOID lpEnvironment,
    _In_opt_ LPCSTR lpCurrentDirectory,
    _In_ LPSTARTUPINFOA lpStartupInfo,
    _Out_ LPPROCESS_INFORMATION lpProcessInformation
    ) {

	OutputDebugString(L"In MyCreateProcessA!");
    dwCreationFlags |= CREATE_SUSPENDED; // Add suspend to creation flags
	BOOL result = pCreateProcessA(lpApplicationName, lpCommandLine, lpProcessAttributes, lpThreadAttributes, bInheritHandles, dwCreationFlags, lpEnvironment, lpCurrentDirectory, lpStartupInfo, lpProcessInformation);
	return result;
}
```

* Manually injected JABIA_launch_hook.dll into launcher. Here is the pic:
* You can see that the game executable was launched in suspend mode. Here is the pic:
* I manually injected JABIA_debug.dll.
* after injecting debugger and resuming main game thread, game crashed.
* This is because the game is packed. The DLL creates a thread that patches the executable before it has a chance to unpack itself.
* Need to create the DLL thread in suspend mode, resume the game process to let the unpacking routine finish, then resume the DLL thread. 