## SpotlightDiagnostics

> `/System/Library/PrivateFrameworks/SpotlightDiagnostics.framework/Versions/A/SpotlightDiagnostics`

```diff

-2400.22.400.0.0
-  __TEXT.__text: 0x2cb8
-  __TEXT.__auth_stubs: 0x240
-  __TEXT.__objc_methlist: 0x150
-  __TEXT.__const: 0x78
-  __TEXT.__gcc_except_tab: 0x1a0
-  __TEXT.__cstring: 0x351
-  __TEXT.__oslogstring: 0xf6
-  __TEXT.__unwind_info: 0x130
+2418.4.13.404.0
+  __TEXT.__text: 0x34dc
+  __TEXT.__auth_stubs: 0x230
+  __TEXT.__objc_methlist: 0x180
+  __TEXT.__const: 0x88
+  __TEXT.__gcc_except_tab: 0x230
+  __TEXT.__cstring: 0x373
+  __TEXT.__oslogstring: 0x207
+  __TEXT.__unwind_info: 0x170
   __TEXT.__objc_classname: 0x69
-  __TEXT.__objc_methname: 0x747
-  __TEXT.__objc_methtype: 0xf1
-  __TEXT.__objc_stubs: 0x740
-  __DATA_CONST.__got: 0xc0
+  __TEXT.__objc_methname: 0x7c1
+  __TEXT.__objc_methtype: 0xff
+  __TEXT.__objc_stubs: 0x780
+  __DATA_CONST.__got: 0xd0
   __DATA_CONST.__const: 0x28
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x230
+  __DATA_CONST.__objc_selrefs: 0x250
   __DATA_CONST.__objc_superrefs: 0x18
-  __AUTH_CONST.__auth_got: 0x130
-  __AUTH_CONST.__const: 0x1f0
-  __AUTH_CONST.__cfstring: 0x420
-  __AUTH_CONST.__objc_const: 0x370
+  __AUTH_CONST.__auth_got: 0x128
+  __AUTH_CONST.__const: 0x220
+  __AUTH_CONST.__cfstring: 0x440
+  __AUTH_CONST.__objc_const: 0x390
   __AUTH.__objc_data: 0x140
-  __DATA.__objc_ivar: 0x24
+  __DATA.__objc_ivar: 0x28
   __DATA.__bss: 0x50
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreSpotlight.framework/Versions/A/CoreSpotlight

   - /System/Library/PrivateFrameworks/SpotlightIndex.framework/Versions/A/SpotlightIndex
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: EE6642D8-0630-3570-8EF6-F4C5269ADF1A
-  Functions: 73
-  Symbols:   257
+  UUID: B2DB1918-55E7-359A-9309-E36F85E27E4A
+  Functions: 89
+  Symbols:   279
   CStrings:  0
 
Symbols:
+ +[SDCoreSpotlightDiagnosticClient testClientWithBundleID:protectionClass:]
+ -[SDCoreSpotlightDiagnosticClient dateStringForDaysAgo:]
+ -[SDCoreSpotlightDiagnosticClient findSpotlightIndexDropsForDays:]
+ -[SDCoreSpotlightDiagnosticClient findSpotlightIndexDropsForDays:].cold.1
+ -[SDCoreSpotlightDiagnosticClient getSpotlightHeartbeatData].cold.2
+ -[SDCoreSpotlightDiagnosticClient initWithBundleID:protectionClass:path:private:managed:test:]
+ -[SDCoreSpotlightDiagnosticClient isTestIndex]
+ GCC_except_table15
+ GCC_except_table28
+ GCC_except_table35
+ GCC_except_table39
+ OBJC_IVAR_$_SDCoreSpotlightDiagnosticClient._testIndex
+ _OBJC_CLASS_$_CSTestSearchQuery
+ _OBJC_CLASS_$_CSTestSearchableIndex
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ __108-[SDDiagnosticClientSet enumerateCoreSpotlightClientsWithDefaultBlock:privateBlock:managedBlock:completion:]_block_invoke.163
+ __41-[SDDiagnosticClientSet debugDescription]_block_invoke.178
+ __60-[SDCoreSpotlightDiagnosticClient getSpotlightHeartbeatData]_block_invoke.cold.2
+ __66-[SDCoreSpotlightDiagnosticClient findSpotlightIndexDropsForDays:]_block_invoke.cold.1
+ __78-[SDCoreSpotlightDiagnosticClient copySpotlightIndexDropsToDirectory:forDays:]_block_invoke.cold.1
+ __87-[SDCoreSpotlightDiagnosticClient getStatus:protectionClasses:queue:completionHandler:]_block_invoke.34
+ __87-[SDCoreSpotlightDiagnosticClient getStatus:protectionClasses:queue:completionHandler:]_block_invoke.47
+ __87-[SDCoreSpotlightDiagnosticClient getStatus:protectionClasses:queue:completionHandler:]_block_invoke_2.35
+ ___66-[SDCoreSpotlightDiagnosticClient findSpotlightIndexDropsForDays:]_block_invoke
+ ___block_descriptor_56_e8_32s40s48r_e28_v24?0"NSData"8"NSError"16l
+ ___copy_helper_block_e8_32s40s48r
+ ___destroy_helper_block_e8_32s40s48r
+ _objc_msgSend$dateStringForDaysAgo:
+ _objc_msgSend$initWithBundleID:protectionClass:path:private:managed:test:
+ _objc_msgSend$isTestIndex
- -[SDCoreSpotlightDiagnosticClient initWithBundleID:protectionClass:path:private:managed:]
- GCC_except_table13
- GCC_except_table26
- GCC_except_table32
- __108-[SDDiagnosticClientSet enumerateCoreSpotlightClientsWithDefaultBlock:privateBlock:managedBlock:completion:]_block_invoke.152
- __41-[SDDiagnosticClientSet debugDescription]_block_invoke.167
- __87-[SDCoreSpotlightDiagnosticClient getStatus:protectionClasses:queue:completionHandler:]_block_invoke.32
- __87-[SDCoreSpotlightDiagnosticClient getStatus:protectionClasses:queue:completionHandler:]_block_invoke.43
- __87-[SDCoreSpotlightDiagnosticClient getStatus:protectionClasses:queue:completionHandler:]_block_invoke_2.33
- _objc_msgSend$initWithBundleID:protectionClass:path:private:managed:
- _objc_retainAutoreleaseReturnValue

```
