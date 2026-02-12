## DeviceRecoveryBrainSupport

> `/System/Library/PrivateFrameworks/DeviceRecoveryBrainSupport.framework/Versions/A/DeviceRecoveryBrainSupport`

```diff

-96.0.0.0.1
-  __TEXT.__text: 0x1df94
+103.40.3.0.5
+  __TEXT.__text: 0x1e768
   __TEXT.__auth_stubs: 0xa80
-  __TEXT.__objc_methlist: 0xcec
+  __TEXT.__objc_methlist: 0xcf4
   __TEXT.__const: 0x148
-  __TEXT.__oslogstring: 0x2a8a
-  __TEXT.__cstring: 0x3d92
+  __TEXT.__oslogstring: 0x2be0
+  __TEXT.__cstring: 0x3e4a
   __TEXT.__gcc_except_tab: 0x5ac
-  __TEXT.__unwind_info: 0x590
+  __TEXT.__unwind_info: 0x5b0
   __TEXT.__eh_frame: 0x168
   __TEXT.__objc_classname: 0x16b
-  __TEXT.__objc_methname: 0x2016
-  __TEXT.__objc_methtype: 0x482
-  __TEXT.__objc_stubs: 0x1b40
+  __TEXT.__objc_methname: 0x202f
+  __TEXT.__objc_methtype: 0x490
+  __TEXT.__objc_stubs: 0x1b60
   __DATA_CONST.__got: 0x180
-  __DATA_CONST.__const: 0x6a8
+  __DATA_CONST.__const: 0x6b0
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa30
+  __DATA_CONST.__objc_selrefs: 0xa38
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x40
   __DATA_CONST.__objc_arraydata: 0x78
   __AUTH_CONST.__auth_got: 0x550
   __AUTH_CONST.__auth_ptr: 0x30
   __AUTH_CONST.__const: 0x4f0
-  __AUTH_CONST.__cfstring: 0x2220
+  __AUTH_CONST.__cfstring: 0x2240
   __AUTH_CONST.__objc_const: 0xdb8
   __AUTH_CONST.__objc_intobj: 0x90
   __AUTH_CONST.__objc_arrayobj: 0x48

   - /System/Library/PrivateFrameworks/APFS.framework/Versions/A/APFS
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 43B75232-FF42-3B38-915F-DA8066F1383E
-  Functions: 519
-  Symbols:   1288
+  UUID: 7E1B83D3-4926-3392-B251-3155FAE17BFA
+  Functions: 529
+  Symbols:   1302
   CStrings:  0
 
Symbols:
+ -[DeviceRecoveryBrain modifyTestFile:contents:]
+ -[DeviceRecoveryBrain modifyTestFile:contents:].cold.1
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.5
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.6
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.7
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.8
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.9
+ GCC_except_table34
+ _DRServiceAttributeDiagnosticsSubmissionApproved
+ _DRUserAuthParamDiagnosticsSubmissionApproved
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ __37-[DeviceRecoveryBrain recoverDevice:]_block_invoke.185
+ __37-[DeviceRecoveryBrain scanForIssues:]_block_invoke.150
+ __40-[DeviceRecoveryBrain reclaimFreeSpace:]_block_invoke.155
+ _objc_msgSend$modifyTestFile:contents:
- GCC_except_table33
- _DRUserAuthParamAnalyticsSubmissionApproved
- __37-[DeviceRecoveryBrain recoverDevice:]_block_invoke.181
- __37-[DeviceRecoveryBrain scanForIssues:]_block_invoke.146
- __40-[DeviceRecoveryBrain reclaimFreeSpace:]_block_invoke.151

```
