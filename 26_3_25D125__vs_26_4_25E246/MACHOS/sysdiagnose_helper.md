## sysdiagnose_helper

> `/usr/libexec/sysdiagnose_helper`

```diff

-1527.80.3.0.0
-  __TEXT.__text: 0x4155c
-  __TEXT.__auth_stubs: 0xde0
-  __TEXT.__objc_stubs: 0x1ac0
+1527.100.28.0.0
+  __TEXT.__text: 0x41c48
+  __TEXT.__auth_stubs: 0xdd0
+  __TEXT.__objc_stubs: 0x1b00
   __TEXT.__objc_methlist: 0x768
-  __TEXT.__const: 0x3a8
-  __TEXT.__cstring: 0x456b0
-  __TEXT.__objc_methname: 0x1bf3
-  __TEXT.__oslogstring: 0x2458
-  __TEXT.__objc_classname: 0x132
-  __TEXT.__objc_methtype: 0x51b
-  __TEXT.__gcc_except_tab: 0x778
-  __TEXT.__unwind_info: 0x588
-  __DATA_CONST.__auth_got: 0x700
+  __TEXT.__const: 0x378
+  __TEXT.__cstring: 0x46799
+  __TEXT.__objc_methname: 0x1c02
+  __TEXT.__oslogstring: 0x2558
+  __TEXT.__objc_classname: 0x130
+  __TEXT.__objc_methtype: 0x52c
+  __TEXT.__gcc_except_tab: 0x7b4
+  __TEXT.__unwind_info: 0x598
+  __DATA_CONST.__auth_got: 0x6f8
   __DATA_CONST.__got: 0x220
-  __DATA_CONST.__auth_ptr: 0x88
-  __DATA_CONST.__const: 0x680
-  __DATA_CONST.__cfstring: 0x1920
+  __DATA_CONST.__auth_ptr: 0x90
+  __DATA_CONST.__const: 0x6d0
+  __DATA_CONST.__cfstring: 0x1a00
   __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arraydata: 0x48
   __DATA_CONST.__objc_arrayobj: 0x30
   __DATA_CONST.__objc_intobj: 0x48
-  __DATA.__objc_const: 0x958
-  __DATA.__objc_selrefs: 0x828
-  __DATA.__objc_ivar: 0x38
+  __DATA.__objc_const: 0x938
+  __DATA.__objc_selrefs: 0x830
+  __DATA.__objc_ivar: 0x34
   __DATA.__objc_data: 0x230
   __DATA.__data: 0x1838
   __DATA.__bss: 0x150

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
   - /System/Library/PrivateFrameworks/AppleDeviceQuerySupport.framework/Versions/A/AppleDeviceQuerySupport
+  - /System/Library/PrivateFrameworks/CentauriDiagnostic.framework/Versions/A/CentauriDiagnostic
   - /System/Library/PrivateFrameworks/ConfigurationProfiles.framework/Versions/A/ConfigurationProfiles
   - /System/Library/PrivateFrameworks/CoreDiagnostics.framework/Versions/A/CoreDiagnostics
   - /System/Library/PrivateFrameworks/CoreRepairCore.framework/Versions/A/CoreRepairCore

   - /usr/lib/libsystemstats.dylib
   - /usr/lib/libtailspin.dylib
   - /usr/lib/libtzupdate.dylib
-  UUID: 4BE6E7D7-9332-32EF-B49A-A818F4B1A19B
-  Functions: 368
-  Symbols:   301
+  UUID: 017B1510-8604-3A3B-BEAB-20095C7B8BD0
+  Functions: 385
+  Symbols:   300
   CStrings:  0
 
Symbols:
+ _collectClientLogsWithSizeAndOverride
- ___strlcpy_chk
- _objc_retainAutoreleaseReturnValue

```
