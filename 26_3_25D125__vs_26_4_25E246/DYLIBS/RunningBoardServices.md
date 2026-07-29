## RunningBoardServices

> `/System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices`

```diff

-1008.80.2.0.0
-  __TEXT.__text: 0x4abdc
-  __TEXT.__auth_stubs: 0xc70
-  __TEXT.__objc_methlist: 0x5b58
-  __TEXT.__const: 0x160
-  __TEXT.__cstring: 0x49fb
+1015.100.16.0.0
+  __TEXT.__text: 0x4b004
+  __TEXT.__auth_stubs: 0xc60
+  __TEXT.__objc_methlist: 0x5c60
+  __TEXT.__const: 0x170
+  __TEXT.__cstring: 0x4a9c
   __TEXT.__oslogstring: 0x2930
-  __TEXT.__gcc_except_tab: 0x918
-  __TEXT.__unwind_info: 0x1630
-  __TEXT.__objc_classname: 0xf24
-  __TEXT.__objc_methname: 0x836c
+  __TEXT.__gcc_except_tab: 0x8cc
+  __TEXT.__unwind_info: 0x1778
+  __TEXT.__objc_classname: 0xf5c
+  __TEXT.__objc_methname: 0x8440
   __TEXT.__objc_methtype: 0x15be
-  __TEXT.__objc_stubs: 0x4d40
-  __DATA_CONST.__got: 0x500
+  __TEXT.__objc_stubs: 0x4dc0
+  __DATA_CONST.__got: 0x508
   __DATA_CONST.__const: 0x6e0
-  __DATA_CONST.__objc_classlist: 0x448
+  __DATA_CONST.__objc_classlist: 0x458
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1dc8
+  __DATA_CONST.__objc_selrefs: 0x1df8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x2e0
+  __DATA_CONST.__objc_superrefs: 0x2f0
   __DATA_CONST.__objc_arraydata: 0x30
-  __AUTH_CONST.__auth_got: 0x648
+  __AUTH_CONST.__auth_got: 0x640
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0xea0
-  __AUTH_CONST.__cfstring: 0x62a0
-  __AUTH_CONST.__objc_const: 0xaf10
+  __AUTH_CONST.__cfstring: 0x6380
+  __AUTH_CONST.__objc_const: 0xb170
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_intobj: 0x18
-  __AUTH.__objc_data: 0x1680
-  __DATA.__objc_ivar: 0x5ec
+  __AUTH.__objc_data: 0x1720
+  __DATA.__objc_ivar: 0x5fc
   __DATA.__data: 0x620
   __DATA.__bss: 0x290
   __DATA_DIRTY.__objc_data: 0x1450

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 5E2ACA43-C13C-38CC-BBCB-063FE8FBC21D
-  Functions: 2336
-  Symbols:   5039
+  UUID: 4937DF6A-027A-3661-A7CC-CCE0F1674A40
+  Functions: 2413
+  Symbols:   5154
   CStrings:  0
 
Symbols:
+ +[RBSPrefetchPageAttribute initWithScenario:]
+ +[RBSPrefetchPageAttribute initWithScenario:].cold.1
+ +[RBSProcessPrefetchPageScenario initWithScenario:]
+ +[RBSProcessPrefetchPageScenario supportsRBSXPCSecureCoding]
+ -[RBSConnection _addDeathHandler:forIdentifier:]
+ -[RBSConnection _runPendingDeathHandler:handler:exitContext:error:]
+ -[RBSLaunchContext psPageIn]
+ -[RBSLaunchContext setPsPageIn:]
+ -[RBSPrefetchPageAttribute description]
+ -[RBSPrefetchPageAttribute hash]
+ -[RBSPrefetchPageAttribute isEqual:]
+ -[RBSPrefetchPageAttribute scenario]
+ -[RBSProcessPrefetchPageScenario copyWithZone:]
+ -[RBSProcessPrefetchPageScenario description]
+ -[RBSProcessPrefetchPageScenario encodeWithRBSXPCCoder:]
+ -[RBSProcessPrefetchPageScenario hash]
+ -[RBSProcessPrefetchPageScenario initWithRBSXPCCoder:]
+ -[RBSProcessPrefetchPageScenario initWithScenario:]
+ -[RBSProcessPrefetchPageScenario isEqual:]
+ -[RBSProcessPrefetchPageScenario scenario]
+ -[RBSProcessState prefetchPageScenarios]
+ -[RBSProcessState setPrefetchPageScenarios:]
+ GCC_except_table147
+ GCC_except_table148
+ GCC_except_table91
+ OBJC_IVAR_$_RBSLaunchContext._psPageIn
+ OBJC_IVAR_$_RBSPrefetchPageAttribute._scenario
+ OBJC_IVAR_$_RBSProcessPrefetchPageScenario._scenario
+ OBJC_IVAR_$_RBSProcessState._prefetchPageScenarios
+ _OBJC_CLASS_$_RBSPrefetchPageAttribute
+ _OBJC_CLASS_$_RBSProcessPrefetchPageScenario
+ _OBJC_METACLASS_$_RBSPrefetchPageAttribute
+ _OBJC_METACLASS_$_RBSProcessPrefetchPageScenario
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ __OBJC_$_CLASS_METHODS_RBSPrefetchPageAttribute
+ __OBJC_$_CLASS_METHODS_RBSProcessPrefetchPageScenario
+ __OBJC_$_INSTANCE_METHODS_RBSPrefetchPageAttribute
+ __OBJC_$_INSTANCE_METHODS_RBSProcessPrefetchPageScenario
+ __OBJC_$_INSTANCE_VARIABLES_RBSPrefetchPageAttribute
+ __OBJC_$_INSTANCE_VARIABLES_RBSProcessPrefetchPageScenario
+ __OBJC_$_PROP_LIST_RBSPrefetchPageAttribute
+ __OBJC_$_PROP_LIST_RBSProcessPrefetchPageScenario
+ __OBJC_CLASS_PROTOCOLS_$_RBSProcessPrefetchPageScenario
+ __OBJC_CLASS_RO_$_RBSPrefetchPageAttribute
+ __OBJC_CLASS_RO_$_RBSProcessPrefetchPageScenario
+ __OBJC_METACLASS_RO_$_RBSPrefetchPageAttribute
+ __OBJC_METACLASS_RO_$_RBSProcessPrefetchPageScenario
+ _objc_msgSend$initWithScenario:
+ _objc_msgSend$psPageIn
+ _objc_msgSend$setPrefetchPageScenarios:
+ _objc_msgSend$setPsPageIn:
- GCC_except_table145
- GCC_except_table146
- GCC_except_table89
- _objc_retainAutoreleaseReturnValue

```
