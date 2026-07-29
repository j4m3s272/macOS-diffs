## CoreRC

> `/System/Library/PrivateFrameworks/CoreRC.framework/Versions/A/CoreRC`

```diff

-268.60.1.0.0
-  __TEXT.__text: 0x4b750
-  __TEXT.__auth_stubs: 0x530
-  __TEXT.__objc_methlist: 0x4f1c
-  __TEXT.__const: 0x3f8
-  __TEXT.__cstring: 0xfb56
-  __TEXT.__gcc_except_tab: 0xec
+273.0.0.0.0
+  __TEXT.__text: 0x4a9bc
+  __TEXT.__auth_stubs: 0x550
+  __TEXT.__objc_methlist: 0x4f2c
+  __TEXT.__const: 0x3c8
+  __TEXT.__cstring: 0xffb0
+  __TEXT.__gcc_except_tab: 0x12c
   __TEXT.__oslogstring: 0x1d1
-  __TEXT.__unwind_info: 0x1550
+  __TEXT.__dlopen_cstrs: 0x58
+  __TEXT.__unwind_info: 0x15d8
   __TEXT.__objc_classname: 0x5ca
-  __TEXT.__objc_methname: 0x99cb
-  __TEXT.__objc_methtype: 0x28f1
-  __TEXT.__objc_stubs: 0x7fe0
+  __TEXT.__objc_methname: 0x9b02
+  __TEXT.__objc_methtype: 0x2902
+  __TEXT.__objc_stubs: 0x8140
   __DATA_CONST.__got: 0x250
-  __DATA_CONST.__const: 0x1218
+  __DATA_CONST.__const: 0x1228
   __DATA_CONST.__objc_classlist: 0x178
   __DATA_CONST.__objc_nlclslist: 0x10
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0xd0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x23c8
+  __DATA_CONST.__objc_selrefs: 0x2420
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x140
   __DATA_CONST.__objc_arraydata: 0x168
-  __AUTH_CONST.__auth_got: 0x2a8
-  __AUTH_CONST.__const: 0xd50
-  __AUTH_CONST.__cfstring: 0x3460
+  __AUTH_CONST.__auth_got: 0x2b8
+  __AUTH_CONST.__const: 0xdb0
+  __AUTH_CONST.__cfstring: 0x3540
   __AUTH_CONST.__objc_const: 0x4d10
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x168

   __AUTH.__objc_data: 0xd70
   __DATA.__objc_ivar: 0x300
   __DATA.__data: 0x1398
-  __DATA.__bss: 0x370
+  __DATA.__bss: 0x390
   __DATA_DIRTY.__objc_data: 0x140
   __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
+  - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 28C4D358-D350-3F5F-9128-B84073ACC2C9
-  Functions: 2379
-  Symbols:   4563
+  UUID: 7B5ED939-C6FA-3E3D-A802-5778552AA737
+  Functions: 2491
+  Symbols:   4710
   CStrings:  0
 
Symbols:
+ -[CECInterface triggerTapToRadarForAddressConflict:cecAddress:deviceType:]
+ -[CECInterface triggerTapToRadarForAddressConflict:cecAddress:deviceType:].cold.1
+ -[CECInterface triggerTapToRadarForAddressConflict:cecAddress:deviceType:].cold.2
+ GCC_except_table17
+ GCC_except_table18
+ GCC_except_table19
+ GCC_except_table29
+ TapToRadarKitLibrary.cold.1
+ TapToRadarKitLibraryCore.frameworkLibrary
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_30
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _OUTLINED_FUNCTION_36
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ _TapToRadarKitLibrary
+ _TapToRadarKitLibraryCore
+ ___TapToRadarKitLibraryCore_block_invoke
+ ___block_descriptor_40_e8_32r_e5_v8?0l
+ ___block_descriptor_48_e8_32r_e5_v8?0l
+ ___copy_helper_block_e8_32r
+ ___destroy_helper_block_e8_32r
+ ___getRadarComponentClass_block_invoke
+ ___getRadarDraftClass_block_invoke
+ ___getTapToRadarServiceClass_block_invoke
+ __getRadarComponentClass_block_invoke.cold.1
+ __getRadarDraftClass_block_invoke.cold.1
+ __getTapToRadarServiceClass_block_invoke.cold.1
+ __sl_dlopen
+ _audit_stringTapToRadarKit
+ _getRadarComponentClass
+ _getRadarDraftClass
+ _getTapToRadarServiceClass
+ _objc_getClass
+ _objc_msgSend$createDraft:forProcessNamed:withDisplayReason:error:
+ _objc_msgSend$handleFailureInFunction:file:lineNumber:description:
+ _objc_msgSend$initWithName:version:identifier:
+ _objc_msgSend$setAutoDiagnostics:
+ _objc_msgSend$setClassification:
+ _objc_msgSend$setComponent:
+ _objc_msgSend$setIsUserInitiated:
+ _objc_msgSend$setProblemDescription:
+ _objc_msgSend$setTitle:
+ _objc_msgSend$shared
+ _objc_msgSend$triggerTapToRadarForAddressConflict:cecAddress:deviceType:
+ getRadarComponentClass.softClass
+ getRadarDraftClass.softClass
+ getTapToRadarServiceClass.softClass
- -[CECInterface allocateCECAddress:forDeviceType:error:].cold.5
- -[CoreCECDeviceProvider requestSystemAudioModeStatusChangeTo:error:].cold.4
- -[CoreIRBusProvider addDeviceWithType:matching:learningSession:error:].cold.3
- -[CoreIRDeviceProvider setOSDName:error:].cold.2

```
