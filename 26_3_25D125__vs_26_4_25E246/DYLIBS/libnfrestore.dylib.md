## libnfrestore.dylib

> `/usr/lib/libnfrestore.dylib`

```diff

-363.10.0.0.0
-  __TEXT.__text: 0x9910
-  __TEXT.__auth_stubs: 0x790
+364.23.0.0.0
+  __TEXT.__text: 0x9778
+  __TEXT.__auth_stubs: 0x730
   __TEXT.__const: 0x88
-  __TEXT.__cstring: 0x1799
-  __TEXT.__oslogstring: 0x11c1
-  __TEXT.__unwind_info: 0xd0
-  __DATA_CONST.__got: 0x80
+  __TEXT.__cstring: 0x176f
+  __TEXT.__oslogstring: 0x1171
+  __TEXT.__unwind_info: 0xd8
+  __DATA_CONST.__got: 0x78
   __DATA_CONST.__const: 0x30
-  __AUTH_CONST.__auth_got: 0x3c8
+  __AUTH_CONST.__auth_got: 0x398
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__cfstring: 0x3e0
+  __AUTH_CONST.__cfstring: 0x3c0
   __DATA.__bss: 0x18
   __DATA.__common: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libPN548_API.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libnfshared.dylib
-  UUID: 6A5BAFEE-6744-32E1-90D3-966AB5621829
-  Functions: 36
-  Symbols:   157
+  UUID: C968E5DB-F41B-3B09-89CB-FC14E3710D5A
+  Functions: 37
+  Symbols:   150
   CStrings:  0
 
Symbols:
+ _NFDriverGetGlobalError
+ _NFDriverHWSettingsSetup
+ _NFDriverUpdateGlobalError
- _NFDriverConfigurRSTNDelay
- _NFDriverConfigureI2CForLPM
- _NFDriverInvalidateProhibitTimer
- _NFGetProductType
- _NFProductIsMac
- _NFProductIsPad
- _NFProductIsVision
- ___sprintf_chk
- _nfc_err
- _sprintf

```
