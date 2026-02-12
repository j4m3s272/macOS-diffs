## DiagnosticsKit

> `/System/Library/PrivateFrameworks/DiagnosticsKit.framework/Versions/A/DiagnosticsKit`

```diff

-72.0.2.0.0
-  __TEXT.__text: 0x1f6a0
-  __TEXT.__auth_stubs: 0x4b0
-  __TEXT.__objc_methlist: 0x29d4
-  __TEXT.__const: 0xc8
-  __TEXT.__cstring: 0x1988
-  __TEXT.__gcc_except_tab: 0xa2c
-  __TEXT.__oslogstring: 0x16e1
-  __TEXT.__dlopen_cstrs: 0x66
-  __TEXT.__unwind_info: 0x898
-  __TEXT.__objc_classname: 0x626
-  __TEXT.__objc_methname: 0x4e2b
+72.40.7.0.0
+  __TEXT.__text: 0x1f510
+  __TEXT.__auth_stubs: 0x480
+  __TEXT.__objc_methlist: 0x2a14
+  __TEXT.__const: 0xb8
+  __TEXT.__cstring: 0x191e
+  __TEXT.__gcc_except_tab: 0x9c8
+  __TEXT.__oslogstring: 0x1738
+  __TEXT.__unwind_info: 0x878
+  __TEXT.__objc_classname: 0x625
+  __TEXT.__objc_methname: 0x4e43
   __TEXT.__objc_methtype: 0xef8
-  __TEXT.__objc_stubs: 0x39c0
-  __DATA_CONST.__got: 0x230
-  __DATA_CONST.__const: 0x258
+  __TEXT.__objc_stubs: 0x39e0
+  __DATA_CONST.__got: 0x248
+  __DATA_CONST.__const: 0x220
   __DATA_CONST.__objc_classlist: 0x150
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1220
+  __DATA_CONST.__objc_selrefs: 0x1228
   __DATA_CONST.__objc_protorefs: 0x70
   __DATA_CONST.__objc_superrefs: 0x100
-  __AUTH_CONST.__auth_got: 0x268
-  __AUTH_CONST.__const: 0x840
+  __AUTH_CONST.__auth_got: 0x250
+  __AUTH_CONST.__const: 0x810
   __AUTH_CONST.__cfstring: 0xce0
-  __AUTH_CONST.__objc_const: 0x4920
+  __AUTH_CONST.__objc_const: 0x4938
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH.__objc_data: 0xd20
   __DATA.__objc_ivar: 0x264
   __DATA.__data: 0xc70
-  __DATA.__bss: 0x128
+  __DATA.__bss: 0x108
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
+  - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 041C4764-3E17-3603-B95C-57DD0961BDEB
-  Functions: 875
-  Symbols:   2319
+  UUID: 7147F9DA-C278-341D-8091-F84DF1B7B264
+  Functions: 868
+  Symbols:   2304
   CStrings:  0
 
Symbols:
+ -[DKDiagnosticContext setNeedsUpdateResponder]
+ -[DKDiagnosticHostContext setNeedsUpdateResponder]
+ _OBJC_CLASS_$_RBSAssertion
+ _OBJC_CLASS_$_RBSDomainAttribute
+ _OBJC_CLASS_$_RBSTarget
+ __48-[DKDiagnosticHostContext cancelWithCompletion:]_block_invoke.102
+ __50-[DKDiagnosticHostContext setNeedsUpdateResponder]_block_invoke.cold.1
+ __54-[DKDiagnosticContext _getRemoteProxyAndSetUpHandlers]_block_invoke.145
+ __55-[DKDiagnosticHostContext startWithPayload:completion:]_block_invoke.98
+ __80-[DKDiagnosticContext startRemoteDiagnosticWithDiagnosticParameters:completion:]_block_invoke.127
+ ___50-[DKDiagnosticHostContext setNeedsUpdateResponder]_block_invoke
+ __block_literal_global.101
+ __block_literal_global.104
+ __block_literal_global.143
+ __block_literal_global.149
+ __block_literal_global.63
+ __block_literal_global.76
+ _objc_msgSend$setNeedsUpdateResponder
- GCC_except_table72
- RunningBoardServicesLibraryCore.frameworkLibrary
- _RunningBoardServicesLibrary
- _RunningBoardServicesLibraryCore
- __48-[DKDiagnosticHostContext cancelWithCompletion:]_block_invoke.101
- __54-[DKDiagnosticContext _getRemoteProxyAndSetUpHandlers]_block_invoke.143
- __55-[DKDiagnosticHostContext startWithPayload:completion:]_block_invoke.97
- __80-[DKDiagnosticContext startRemoteDiagnosticWithDiagnosticParameters:completion:]_block_invoke.126
- ___RunningBoardServicesLibraryCore_block_invoke
- ___block_descriptor_40_e5_v8?0l
- ___block_descriptor_40_e8_32r_e5_v8?0l
- ___copy_helper_block_e8_32r
- ___destroy_helper_block_e8_32r
- ___getRBSAssertionClass_block_invoke
- ___getRBSDomainAttributeClass_block_invoke
- ___getRBSTargetClass_block_invoke
- __block_literal_global.100
- __block_literal_global.103
- __block_literal_global.141
- __block_literal_global.145
- __block_literal_global.74
- __getRBSAssertionClass_block_invoke.cold.1
- __getRBSDomainAttributeClass_block_invoke.cold.1
- __getRBSTargetClass_block_invoke.cold.1
- __sl_dlopen
- _abort_report_np
- _audit_stringRunningBoardServices
- _objc_getClass
- getRBSAssertionClass.softClass
- getRBSDomainAttributeClass.softClass
- getRBSTargetClass.softClass

```
