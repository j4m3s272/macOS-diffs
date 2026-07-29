## RunningBoard

> `/System/Library/PrivateFrameworks/RunningBoard.framework/Versions/A/RunningBoard`

```diff

-1008.80.2.0.0
-  __TEXT.__text: 0x8776c
-  __TEXT.__auth_stubs: 0x1340
-  __TEXT.__objc_methlist: 0x614c
+1015.100.16.0.0
+  __TEXT.__text: 0x864b4
+  __TEXT.__auth_stubs: 0x1350
+  __TEXT.__objc_methlist: 0x61b4
   __TEXT.__const: 0x248
-  __TEXT.__cstring: 0x6c0a
-  __TEXT.__oslogstring: 0xb0c3
-  __TEXT.__gcc_except_tab: 0xc70
-  __TEXT.__unwind_info: 0x1ad8
+  __TEXT.__cstring: 0x6cc2
+  __TEXT.__oslogstring: 0xb157
+  __TEXT.__gcc_except_tab: 0xc58
+  __TEXT.__unwind_info: 0x1c20
   __TEXT.__objc_classname: 0xf4a
-  __TEXT.__objc_methname: 0xd05c
+  __TEXT.__objc_methname: 0xd181
   __TEXT.__objc_methtype: 0x2d6a
-  __TEXT.__objc_stubs: 0x9da0
-  __DATA_CONST.__got: 0x748
+  __TEXT.__objc_stubs: 0x9ec0
+  __DATA_CONST.__got: 0x758
   __DATA_CONST.__const: 0x308
   __DATA_CONST.__objc_classlist: 0x378
-  __DATA_CONST.__objc_catlist: 0x168
+  __DATA_CONST.__objc_catlist: 0x170
   __DATA_CONST.__objc_protolist: 0x190
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2c90
+  __DATA_CONST.__objc_selrefs: 0x2ce0
   __DATA_CONST.__objc_superrefs: 0x290
   __DATA_CONST.__objc_arraydata: 0x738
-  __AUTH_CONST.__auth_got: 0x9b0
+  __AUTH_CONST.__auth_got: 0x9b8
   __AUTH_CONST.__auth_ptr: 0x28
-  __AUTH_CONST.__const: 0x1d40
-  __AUTH_CONST.__cfstring: 0x5bc0
-  __AUTH_CONST.__objc_const: 0xd558
+  __AUTH_CONST.__const: 0x1d70
+  __AUTH_CONST.__cfstring: 0x5c40
+  __AUTH_CONST.__objc_const: 0xd5f8
   __AUTH_CONST.__objc_intobj: 0x258
   __AUTH_CONST.__objc_dictobj: 0x460
   __AUTH_CONST.__objc_arrayobj: 0x168
   __AUTH.__objc_data: 0x140
-  __DATA.__objc_ivar: 0xa28
+  __DATA.__objc_ivar: 0xa30
   __DATA.__data: 0x12c0
   __DATA.__bss: 0x48
   __DATA_DIRTY.__objc_data: 0x2170
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x230
+  __DATA_DIRTY.__bss: 0x22c
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/ExtensionFoundation.framework/Versions/A/ExtensionFoundation

   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/AppServerSupport.framework/Versions/A/AppServerSupport
   - /System/Library/PrivateFrameworks/CrashReporterSupport.framework/Versions/A/CrashReporterSupport
+  - /System/Library/PrivateFrameworks/DynamicPrefetching.framework/Versions/A/DynamicPrefetching
   - /System/Library/PrivateFrameworks/IOGPU.framework/Versions/A/IOGPU
   - /System/Library/PrivateFrameworks/OSAnalytics.framework/Versions/A/OSAnalytics
   - /System/Library/PrivateFrameworks/OSEligibility.framework/Versions/A/OSEligibility

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libtailspin.dylib
-  UUID: D74A48D0-2EA7-32B2-BC33-07A4A64723ED
-  Functions: 2786
-  Symbols:   6704
+  UUID: F01DE972-C195-3A93-849C-9DE93F07231A
+  Functions: 2880
+  Symbols:   6881
   CStrings:  0
 
Symbols:
+ +[RBAttributeFactory _prefetchPageAttributeWithProperties:errors:]
+ +[RBAttributeFactory _prefetchPageAttributeWithProperties:errors:].cold.1
+ -[RBAssertionAcquisitionContext pagePrefetchLaunchScenario]
+ -[RBAssertionAcquisitionContext setPagePrefetchLaunchScenario:]
+ -[RBMutableProcessState addPrefetchPageScenario:]
+ -[RBMutableProcessState removePrefetchPageScenario:]
+ -[RBProcess _getBundleID]
+ -[RBProcess _lock_applyPrefetchPageScenarios]
+ -[RBProcessState prefetchPageScenarios]
+ -[RBSPrefetchPageAttribute(RBProcessState) applyToAcquisitionContext:]
+ -[RBSPrefetchPageAttribute(RBProcessState) applyToProcessState:attributePath:context:]
+ -[RBSPrefetchPageAttribute(RBProcessState) isValidForContext:withError:]
+ OBJC_IVAR_$_RBAssertionAcquisitionContext._pagePrefetchLaunchScenario
+ OBJC_IVAR_$_RBProcessState._prefetchPageScenarios
+ _OBJC_CLASS_$_RBSPrefetchPageAttribute
+ _OBJC_CLASS_$_RBSProcessPrefetchPageScenario
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_42
+ _OUTLINED_FUNCTION_43
+ _OUTLINED_FUNCTION_44
+ _OUTLINED_FUNCTION_45
+ _OUTLINED_FUNCTION_46
+ _OUTLINED_FUNCTION_47
+ _OUTLINED_FUNCTION_48
+ _OUTLINED_FUNCTION_49
+ _OUTLINED_FUNCTION_50
+ _OUTLINED_FUNCTION_51
+ _OUTLINED_FUNCTION_52
+ _OUTLINED_FUNCTION_53
+ _OUTLINED_FUNCTION_54
+ _OUTLINED_FUNCTION_55
+ _OUTLINED_FUNCTION_56
+ _OUTLINED_FUNCTION_57
+ _OUTLINED_FUNCTION_58
+ _OUTLINED_FUNCTION_59
+ _OUTLINED_FUNCTION_60
+ _OUTLINED_FUNCTION_61
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_63
+ __36-[RBMutableProcessState unionState:]_block_invoke.262
+ __45-[RBProcess _lock_applyPrefetchPageScenarios]_block_invoke.97
+ __60-[RBLaunchdJobManager invokeOnProcessDeath:handler:onQueue:]_block_invoke.206
+ __63-[RBLaunchdJobManager _createAndSubmitExtensionJob:UUID:error:]_block_invoke.153
+ __88-[RBLaunchdJobManager _addAppPropertiesToData:forIdentity:context:actualIdentity:error:]_block_invoke.47
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_RBSPrefetchPageAttribute_$_RBProcessState
+ __OBJC_$_CATEGORY_RBSPrefetchPageAttribute_$_RBProcessState
+ ___45-[RBProcess _lock_applyPrefetchPageScenarios]_block_invoke
+ ___block_descriptor_40_e8_32s_e44_v24?0"RBSProcessPrefetchPageScenario"8^B16l
+ __block_literal_global.282
+ __block_literal_global.357
+ _end_scenario
+ _objc_msgSend$addPrefetchPageScenario:
+ _objc_msgSend$initWithScenario:
+ _objc_msgSend$pagePrefetchLaunchScenario
+ _objc_msgSend$prefetchPageScenarios
+ _objc_msgSend$psPageIn
+ _objc_msgSend$scenario
+ _objc_msgSend$setPagePrefetchLaunchScenario:
+ _objc_msgSend$setPrefetchPageScenarios:
+ _objc_msgSend$setPsPageIn:
+ _start_scenario
- -[RBSLegacyAttribute _maxCPUDuration]
- __36-[RBMutableProcessState unionState:]_block_invoke.256
- __60-[RBLaunchdJobManager invokeOnProcessDeath:handler:onQueue:]_block_invoke.205
- __63-[RBLaunchdJobManager _createAndSubmitExtensionJob:UUID:error:]_block_invoke.152
- __88-[RBLaunchdJobManager _addAppPropertiesToData:forIdentity:context:actualIdentity:error:]_block_invoke.46
- __block_literal_global.279
- __block_literal_global.353
- _objc_retainAutoreleaseReturnValue

```
