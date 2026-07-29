## libPN548_API.dylib

> `/usr/lib/libPN548_API.dylib`

```diff

-363.10.0.0.0
-  __TEXT.__text: 0x37fc4
-  __TEXT.__auth_stubs: 0x990
-  __TEXT.__const: 0x480
-  __TEXT.__cstring: 0x748e
-  __TEXT.__oslogstring: 0x6030
-  __TEXT.__unwind_info: 0x510
+364.23.0.0.0
+  __TEXT.__text: 0x38770
+  __TEXT.__auth_stubs: 0x9d0
+  __TEXT.__const: 0x4ec
+  __TEXT.__cstring: 0x7516
+  __TEXT.__oslogstring: 0x6106
+  __TEXT.__unwind_info: 0x4f8
   __DATA_CONST.__got: 0x38
-  __DATA_CONST.__const: 0x980
-  __AUTH_CONST.__auth_got: 0x4c8
-  __AUTH_CONST.__const: 0x5a0
-  __AUTH_CONST.__cfstring: 0x380
-  __DATA.__bss: 0x1
+  __DATA_CONST.__const: 0x960
+  __AUTH_CONST.__auth_got: 0x4e8
+  __AUTH_CONST.__const: 0x540
+  __AUTH_CONST.__cfstring: 0x3a0
+  __DATA.__bss: 0x8
+  __DATA.__common: 0x4
   __DATA_DIRTY.__bss: 0x18
   __DATA_DIRTY.__common: 0x2
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libNFC_HAL.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libnfshared.dylib
-  UUID: F06B3EBC-D17B-391A-9341-EABBBB3EA8A9
-  Functions: 378
-  Symbols:   279
+  UUID: 2E719E81-F180-3E9F-8C42-83747CF04BEB
+  Functions: 376
+  Symbols:   281
   CStrings:  0
 
Symbols:
+ _CFStringGetCStringPtr
+ _NFDataCreateWithHexString
+ _NFDriverGetGlobalError
+ _NFDriverHWSettingsSetup
+ _NFDriverUpdateGlobalError
+ _NFHardwareCopyHWConfigTLVs
+ _NFHardwareLoad
+ _NFHardwareUnload
+ _NFIsSEinOFFSupported
+ _os_unfair_lock_lock
+ _os_unfair_lock_unlock
- _NFDriverConfigurRSTNDelay
- _NFDriverConfigureI2CForLPM
- _NFDriverGetReaderProhibitTimer
- _NFDriverInvalidateProhibitTimer
- _NFHardwareSupportedSecureTimersInOff
- ___sprintf_chk
- _nfc_err
- _phLibNfc_Mgt_InvalidateSeRmProhibitTimer
- _sprintf

```
