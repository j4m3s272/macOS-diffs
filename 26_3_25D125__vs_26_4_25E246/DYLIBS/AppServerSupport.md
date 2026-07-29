## AppServerSupport

> `/System/Library/PrivateFrameworks/AppServerSupport.framework/Versions/A/AppServerSupport`

```diff

-3089.80.10.0.0
-  __TEXT.__text: 0x734c
-  __TEXT.__auth_stubs: 0x4c0
-  __TEXT.__objc_methlist: 0x96c
-  __TEXT.__const: 0x98
-  __TEXT.__cstring: 0x52a
-  __TEXT.__oslogstring: 0xd82
-  __TEXT.__unwind_info: 0x1a8
+3102.100.102.0.0
+  __TEXT.__text: 0x720c
+  __TEXT.__auth_stubs: 0x4d0
+  __TEXT.__objc_methlist: 0x994
+  __TEXT.__const: 0x90
+  __TEXT.__cstring: 0x56e
+  __TEXT.__oslogstring: 0xdd6
+  __TEXT.__unwind_info: 0x1d0
   __TEXT.__objc_classname: 0xe7
-  __TEXT.__objc_methname: 0x18e1
+  __TEXT.__objc_methname: 0x18eb
   __TEXT.__objc_methtype: 0x3b7
-  __TEXT.__objc_stubs: 0xa00
-  __DATA_CONST.__got: 0xb0
+  __TEXT.__objc_stubs: 0xa20
+  __DATA_CONST.__got: 0xc0
   __DATA_CONST.__const: 0x40
   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x608
+  __DATA_CONST.__objc_selrefs: 0x610
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x28
-  __AUTH_CONST.__auth_got: 0x268
-  __AUTH_CONST.__const: 0x50
+  __AUTH_CONST.__auth_got: 0x270
+  __AUTH_CONST.__const: 0x70
   __AUTH_CONST.__cfstring: 0x460
-  __AUTH_CONST.__objc_const: 0x1568
+  __AUTH_CONST.__objc_const: 0x1598
   __AUTH_CONST.__objc_intobj: 0x18
-  __DATA.__objc_ivar: 0xfc
+  __DATA.__objc_ivar: 0x100
   __DATA.__data: 0xc0
   __DATA.__crash_info: 0x148
+  __DATA.__bss: 0x10
   __DATA_DIRTY.__objc_data: 0x280
   __DATA_DIRTY.__bss: 0x18
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3B17D32E-406A-3F63-9A05-3600EA639945
-  Functions: 224
-  Symbols:   592
+  UUID: A88EE161-4724-302C-A026-D1B87AD54106
+  Functions: 232
+  Symbols:   607
   CStrings:  0
 
Symbols:
+ +[LASSProperties4RB propertiesForJob:error:].cold.3
+ +[LASSProperties4RB propertiesForPid:error:].cold.1
+ -[OSLaunchdJob _getPlist]
+ -[OSLaunchdJobInstanceProperties sandboxContainer]
+ -[OSLaunchdJobInstanceProperties setSandboxContainer:]
+ OBJC_IVAR_$_OSLaunchdJobInstanceProperties._sandboxContainer
+ _CFBooleanGetTypeID
+ _CFGetTypeID
+ __64-[OSLaunchdJob _setupMonitorSourceWithPort:onQueue:withHandler:]_block_invoke.98
+ __64-[OSLaunchdJob _setupMonitorSourceWithPort:onQueue:withHandler:]_block_invoke.98.cold.1
+ ____lass_log_block_invoke
+ ___kCFBooleanFalse
+ ___kCFBooleanTrue
+ __lass_log
+ _lass_log.cold.1
+ _lass_log.log
+ _lass_log.once
+ _objc_msgSend$_getPlist
+ _objc_msgSend$sandboxContainer
- _OUTLINED_FUNCTION_8
- __64-[OSLaunchdJob _setupMonitorSourceWithPort:onQueue:withHandler:]_block_invoke.95
- __64-[OSLaunchdJob _setupMonitorSourceWithPort:onQueue:withHandler:]_block_invoke.95.cold.1
- __xpc_assert_dumping_ground
- _objc_msgSend$path
- _objc_retainAutoreleaseReturnValue

```
