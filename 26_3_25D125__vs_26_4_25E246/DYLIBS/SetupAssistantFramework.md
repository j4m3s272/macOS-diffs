## SetupAssistantFramework

> `/System/Library/PrivateFrameworks/SetupAssistantFramework.framework/Versions/A/SetupAssistantFramework`

```diff

-7520.3.1.0.0
-  __TEXT.__text: 0x9144
-  __TEXT.__auth_stubs: 0x3c0
-  __TEXT.__objc_methlist: 0xcc8
-  __TEXT.__const: 0x90
-  __TEXT.__cstring: 0x1512
-  __TEXT.__oslogstring: 0x57
-  __TEXT.__gcc_except_tab: 0xa4
+7520.4.12.0.0
+  __TEXT.__text: 0x99d0
+  __TEXT.__auth_stubs: 0x3b0
+  __TEXT.__objc_methlist: 0xd08
+  __TEXT.__const: 0xb0
+  __TEXT.__cstring: 0x1400
+  __TEXT.__oslogstring: 0x1ba
+  __TEXT.__gcc_except_tab: 0xa0
   __TEXT.__dlopen_cstrs: 0x4e
-  __TEXT.__unwind_info: 0x3f0
+  __TEXT.__unwind_info: 0x408
   __TEXT.__objc_classname: 0x148
-  __TEXT.__objc_methname: 0x19dd
-  __TEXT.__objc_methtype: 0x7a4
-  __TEXT.__objc_stubs: 0x17e0
+  __TEXT.__objc_methname: 0x1a88
+  __TEXT.__objc_methtype: 0x837
+  __TEXT.__objc_stubs: 0x1860
   __DATA_CONST.__got: 0xf8
   __DATA_CONST.__const: 0xa0
   __DATA_CONST.__objc_classlist: 0x50
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x708
+  __DATA_CONST.__objc_selrefs: 0x728
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x28
-  __AUTH_CONST.__auth_got: 0x1f0
+  __AUTH_CONST.__auth_got: 0x1e8
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x2c0
-  __AUTH_CONST.__cfstring: 0xaa0
-  __AUTH_CONST.__objc_const: 0x1ec8
+  __AUTH_CONST.__cfstring: 0xa00
+  __AUTH_CONST.__objc_const: 0x1ef0
   __AUTH.__objc_data: 0x2d0
   __DATA.__objc_ivar: 0x30
   __DATA.__data: 0x2a8
-  __DATA.__bss: 0x58
+  __DATA.__bss: 0x60
   __DATA_DIRTY.__objc_data: 0x50
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/SystemAdministration.framework/Versions/A/SystemAdministration
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: DED2563B-1053-385F-9AF1-1FD3D43DCED6
-  Functions: 280
-  Symbols:   748
+  UUID: 0694566B-D2C6-3B68-BD4A-B3143DF048E1
+  Functions: 288
+  Symbols:   760
   CStrings:  0
 
Symbols:
+ +[SAUserSetupState logObject]
+ -[MBSAConnection performFastUserSwitchToLocallyCreatedUserWithUID:withPassword:isDemoUser:completionBlock:]
+ -[MBSAConnection prepareConnection]
+ -[MBSAConnection setResumeBuddyCookieForReason:forOriginatingApp:migrationMode:withCompletionBlock:]
+ -[MBSAConnection synchronousConnectionWithErrorHandler:]
+ _MBResumeBuddyCookieMigrationMode
+ ___100-[MBSAConnection setResumeBuddyCookieForReason:forOriginatingApp:migrationMode:withCompletionBlock:]_block_invoke
+ ___107-[MBSAConnection performFastUserSwitchToLocallyCreatedUserWithUID:withPassword:isDemoUser:completionBlock:]_block_invoke
+ ___29+[SAUserSetupState logObject]_block_invoke
+ ___35-[MBSAConnection prepareConnection]_block_invoke
+ ___35-[MBSAConnection prepareConnection]_block_invoke_2
+ ___35-[MBSAConnection prepareConnection]_block_invoke_3
+ ___35-[MBSAConnection prepareConnection]_block_invoke_4
+ ___35-[MBSAConnection prepareConnection]_block_invoke_5
+ ___56-[MBSAConnection synchronousConnectionWithErrorHandler:]_block_invoke
+ __block_literal_global.43
+ __block_literal_global.48
+ __block_literal_global.50
+ __block_literal_global.52
+ _objc_autorelease
+ _objc_msgSend$logObject
+ _objc_msgSend$performFastUserSwitchToLocallyCreatedUserWithUID:withPassword:isDemoUser:completionBlock:
+ _objc_msgSend$prepareConnection
+ _objc_msgSend$setResumeBuddyCookieForReason:forOriginatingApp:migrationMode:withCompletionBlock:
+ _objc_msgSend$synchronousConnectionWithErrorHandler:
+ logObject.onceToken
+ prepareConnection.onceToken
- -[MBSAConnection setResumeBuddyCookieForReason:forOriginatingApp:withCompletionBlock:]
- _NSLog
- __45-[MBSAConnection connectionWithErrorHandler:]_block_invoke.37
- ___45-[MBSAConnection connectionWithErrorHandler:]_block_invoke_2
- ___45-[MBSAConnection connectionWithErrorHandler:]_block_invoke_3
- ___45-[MBSAConnection connectionWithErrorHandler:]_block_invoke_4
- ___45-[MBSAConnection connectionWithErrorHandler:]_block_invoke_5
- ___86-[MBSAConnection setResumeBuddyCookieForReason:forOriginatingApp:withCompletionBlock:]_block_invoke
- __block_literal_global.44
- __block_literal_global.49
- __block_literal_global.51
- __block_literal_global.53
- _objc_msgSend$setResumeBuddyCookieForReason:forOriginatingApp:withCompletionBlock:
- _objc_retainAutoreleaseReturnValue
- connectionWithErrorHandler:.onceToken

```
