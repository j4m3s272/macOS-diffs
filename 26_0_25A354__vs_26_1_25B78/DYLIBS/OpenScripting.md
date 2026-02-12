## OpenScripting

> `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/OpenScripting.framework/Versions/A/OpenScripting`

```diff

-195.0.0.0.0
-  __TEXT.__text: 0x16f74
-  __TEXT.__auth_stubs: 0x1390
-  __TEXT.__gcc_except_tab: 0x1560
-  __TEXT.__cstring: 0x10f9
+196.1.0.0.0
+  __TEXT.__text: 0x17488
+  __TEXT.__auth_stubs: 0x1410
+  __TEXT.__gcc_except_tab: 0x1574
+  __TEXT.__cstring: 0x1100
+  __TEXT.__oslogstring: 0xb2
   __TEXT.__const: 0x216
-  __TEXT.__unwind_info: 0x850
+  __TEXT.__unwind_info: 0x880
   __TEXT.__objc_methname: 0x31
   __TEXT.__objc_stubs: 0x60
-  __DATA_CONST.__got: 0xe0
+  __DATA_CONST.__got: 0xf0
   __DATA_CONST.__const: 0x138
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x18
-  __AUTH_CONST.__auth_got: 0x9d8
-  __AUTH_CONST.__auth_ptr: 0x8
+  __AUTH_CONST.__auth_got: 0xa18
+  __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x1450
   __AUTH_CONST.__cfstring: 0xdc0
   __DATA.__data: 0x48

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /usr/lib/libDiagnosticMessagesClient.dylib
+  - /usr/lib/libInterpreterSecurity.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libxml2.2.dylib
-  UUID: 9FBE817C-34BD-384C-B859-824DD8F967E8
-  Functions: 370
-  Symbols:   916
+  UUID: 19B69E11-250D-3927-97C5-49AF99FC8118
+  Functions: 376
+  Symbols:   933
   CStrings:  0
 
Symbols:
+ GCC_except_table3
+ _InterpreterSecurity_Create
+ _InterpreterSecurity_Destroy
+ _InterpreterSecurity_OpenScripting
+ _InterpreterSecurity_ScanBuffer
+ _InterpreterSecurity_ScanBufferWithPath
+ _InterpreterSecurity_ScanPath
+ _SecurityPolicyTestBufferFromPath
+ _SecurityPolicyTestDescriptor
+ _SecurityPolicyTestPath
+ _ZL19_SecurityPolicyTestPKcPKvm.cold.1
+ _ZL19_SecurityPolicyTestPKcPKvm.cold.2
+ __ZL19_SecurityPolicyTestPKcPKvm
+ __os_log_default
+ __os_log_error_impl
+ __os_log_impl
+ _os_log_type_enabled

```
