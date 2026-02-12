## SpotlightDiagnostics

> `/System/Library/PrivateFrameworks/SpotlightDiagnostics.framework/Versions/A/SpotlightDiagnostics`

```diff

-2400.14.402.0.0
-  __TEXT.__text: 0x23e8
-  __TEXT.__auth_stubs: 0x230
-  __TEXT.__objc_methlist: 0x130
-  __TEXT.__const: 0x70
-  __TEXT.__cstring: 0x2bf
-  __TEXT.__gcc_except_tab: 0x150
-  __TEXT.__oslogstring: 0x5a
-  __TEXT.__unwind_info: 0xf0
+2400.18.405.0.0
+  __TEXT.__text: 0x2cb8
+  __TEXT.__auth_stubs: 0x240
+  __TEXT.__objc_methlist: 0x150
+  __TEXT.__const: 0x78
+  __TEXT.__cstring: 0x351
+  __TEXT.__gcc_except_tab: 0x1a0
+  __TEXT.__oslogstring: 0xf6
+  __TEXT.__unwind_info: 0x130
   __TEXT.__objc_classname: 0x69
-  __TEXT.__objc_methname: 0x62b
-  __TEXT.__objc_methtype: 0xd7
-  __TEXT.__objc_stubs: 0x640
-  __DATA_CONST.__got: 0xa8
+  __TEXT.__objc_methname: 0x747
+  __TEXT.__objc_methtype: 0xf1
+  __TEXT.__objc_stubs: 0x740
+  __DATA_CONST.__got: 0xc0
   __DATA_CONST.__const: 0x28
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1d8
+  __DATA_CONST.__objc_selrefs: 0x230
   __DATA_CONST.__objc_superrefs: 0x18
-  __AUTH_CONST.__auth_got: 0x128
-  __AUTH_CONST.__const: 0x1c0
-  __AUTH_CONST.__cfstring: 0x380
+  __AUTH_CONST.__auth_got: 0x130
+  __AUTH_CONST.__const: 0x1f0
+  __AUTH_CONST.__cfstring: 0x420
   __AUTH_CONST.__objc_const: 0x370
   __AUTH.__objc_data: 0x140
   __DATA.__objc_ivar: 0x24

   - /System/Library/Frameworks/CoreSpotlight.framework/Versions/A/CoreSpotlight
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
+  - /System/Library/PrivateFrameworks/SpotlightIndex.framework/Versions/A/SpotlightIndex
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 5DCF7F02-2F8C-3890-9D61-2D9BEF4D56A9
-  Functions: 59
-  Symbols:   228
+  UUID: 15846E35-28C1-3E60-83CB-67F98F175BD1
+  Functions: 73
+  Symbols:   257
   CStrings:  0
 
Symbols:
+ -[SDCoreSpotlightDiagnosticClient copySpotlightIndexDropsToDirectory:forDays:]
+ -[SDCoreSpotlightDiagnosticClient copySpotlightIndexDropsToDirectory:forDays:].cold.1
+ -[SDCoreSpotlightDiagnosticClient getSpotlightHeartbeatData]
+ -[SDCoreSpotlightDiagnosticClient getSpotlightHeartbeatData].cold.1
+ -[SDCoreSpotlightDiagnosticClient getSpotlightVersionWithRoots:]
+ GCC_except_table26
+ GCC_except_table32
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_NSDateFormatter
+ _OBJC_CLASS_$_SIAnalytics
+ _OUTLINED_FUNCTION_0
+ _SDSearchDirectory
+ __108-[SDDiagnosticClientSet enumerateCoreSpotlightClientsWithDefaultBlock:privateBlock:managedBlock:completion:]_block_invoke.152
+ __41-[SDDiagnosticClientSet debugDescription]_block_invoke.167
+ __60-[SDCoreSpotlightDiagnosticClient getSpotlightHeartbeatData]_block_invoke.cold.1
+ ___60-[SDCoreSpotlightDiagnosticClient getSpotlightHeartbeatData]_block_invoke
+ ___78-[SDCoreSpotlightDiagnosticClient copySpotlightIndexDropsToDirectory:forDays:]_block_invoke
+ ___Block_byref_object_copy_
+ ___Block_byref_object_dispose_
+ ___block_descriptor_48_e8_32s40r_e28_v24?0"NSData"8"NSError"16l
+ ___copy_helper_block_e8_32s40r
+ ___destroy_helper_block_e8_32s40r
+ _dispatch_time
+ _objc_msgSend$_issueCommand:completionHandler:
+ _objc_msgSend$componentsSeparatedByString:
+ _objc_msgSend$date
+ _objc_msgSend$dateByAddingTimeInterval:
+ _objc_msgSend$getCurrentSpotlightVersionWithRoots:
+ _objc_msgSend$initWithData:encoding:
+ _objc_msgSend$setDateFormat:
+ _objc_msgSend$stringFromDate:
- __108-[SDDiagnosticClientSet enumerateCoreSpotlightClientsWithDefaultBlock:privateBlock:managedBlock:completion:]_block_invoke.131
- __41-[SDDiagnosticClientSet debugDescription]_block_invoke.146

```
