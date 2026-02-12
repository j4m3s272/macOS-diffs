## DeviceRecovery

> `/System/Library/PrivateFrameworks/DeviceRecovery.framework/Versions/A/DeviceRecovery`

```diff

-96.0.0.0.1
-  __TEXT.__text: 0xe17c
+103.40.3.0.5
+  __TEXT.__text: 0xeb1c
   __TEXT.__auth_stubs: 0x340
-  __TEXT.__objc_methlist: 0x594
+  __TEXT.__objc_methlist: 0x5a0
   __TEXT.__const: 0x88
   __TEXT.__gcc_except_tab: 0x208
-  __TEXT.__cstring: 0x1fb1
-  __TEXT.__oslogstring: 0xb64
-  __TEXT.__unwind_info: 0x368
+  __TEXT.__cstring: 0x209d
+  __TEXT.__oslogstring: 0xd00
+  __TEXT.__unwind_info: 0x388
   __TEXT.__objc_classname: 0xa2
-  __TEXT.__objc_methname: 0xf38
-  __TEXT.__objc_methtype: 0x28a
-  __TEXT.__objc_stubs: 0x960
+  __TEXT.__objc_methname: 0xf6d
+  __TEXT.__objc_methtype: 0x2d5
+  __TEXT.__objc_stubs: 0x980
   __DATA_CONST.__got: 0x90
-  __DATA_CONST.__const: 0x290
+  __DATA_CONST.__const: 0x2b8
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x440
+  __DATA_CONST.__objc_selrefs: 0x448
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x18
   __AUTH_CONST.__auth_got: 0x1b0
-  __AUTH_CONST.__const: 0x390
+  __AUTH_CONST.__const: 0x3d0
   __AUTH_CONST.__cfstring: 0xd80
-  __AUTH_CONST.__objc_const: 0x6f0
+  __AUTH_CONST.__objc_const: 0x6f8
   __AUTH_CONST.__objc_intobj: 0x48
-  __AUTH.__objc_data: 0x50
   __DATA.__objc_ivar: 0x50
   __DATA.__data: 0xc8
   __DATA.__bss: 0x30
-  __DATA_DIRTY.__objc_data: 0xa0
+  __DATA_DIRTY.__objc_data: 0xf0
   __DATA_DIRTY.__data: 0x8
   __DATA_DIRTY.__bss: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 92D5125B-EE2A-3905-90FA-5C6DF4C76CAF
-  Functions: 362
-  Symbols:   700
+  UUID: 8A964613-AF3B-3ACD-99E9-8B8E480C6E2A
+  Functions: 374
+  Symbols:   720
   CStrings:  0
 
Symbols:
+ -[DeviceRecoveryController setUserApprovedDiagnosticsSubmission:]
+ -[DeviceRecoveryController setUserApprovedDiagnosticsSubmission:].cold.1
+ -[DeviceRecoveryController setUserApprovedDiagnosticsSubmission:].cold.2
+ -[DeviceRecoveryController userApprovedDiagnosticsSubmission]
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.5
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.6
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.7
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.8
+ -[DeviceRecoveryEnvironmentWorker populateDREReason].cold.9
+ GCC_except_table83
+ OBJC_IVAR_$_DeviceRecoveryController._userApprovedDiagnosticsSubmission
+ _DRServiceAttributeDiagnosticsSubmissionApproved
+ _DRUserAuthParamDiagnosticsSubmissionApproved
+ __32-[DeviceRecoveryController init]_block_invoke.32
+ __32-[DeviceRecoveryController init]_block_invoke.33
+ __32-[DeviceRecoveryController init]_block_invoke.33.cold.1
+ __32-[DeviceRecoveryController init]_block_invoke.38
+ __32-[DeviceRecoveryController init]_block_invoke.38.cold.1
+ __32-[DeviceRecoveryController init]_block_invoke.38.cold.2
+ __32-[DeviceRecoveryController init]_block_invoke.38.cold.3
+ __42-[DeviceRecoveryController resetRecovery:]_block_invoke.63
+ __42-[DeviceRecoveryController resetRecovery:]_block_invoke.63.cold.1
+ __42-[DeviceRecoveryController resetRecovery:]_block_invoke.63.cold.2
+ __52-[DeviceRecoveryController disableRecoveryAutoBoot:]_block_invoke.76
+ __52-[DeviceRecoveryController disableRecoveryAutoBoot:]_block_invoke.76.cold.1
+ __54-[DeviceRecoveryController recoverDeviceFromBootedOS:]_block_invoke.73
+ __54-[DeviceRecoveryController recoverDeviceFromBootedOS:]_block_invoke.73.cold.1
+ __56-[DeviceRecoveryController recoverDeviceWithCompletion:]_block_invoke.69
+ __56-[DeviceRecoveryController recoverDeviceWithCompletion:]_block_invoke.69.cold.1
+ __56-[DeviceRecoveryController recoverDeviceWithCompletion:]_block_invoke.69.cold.2
+ __56-[DeviceRecoveryController scanForIssuesWithCompletion:]_block_invoke.68
+ __56-[DeviceRecoveryController scanForIssuesWithCompletion:]_block_invoke.68.cold.1
+ __56-[DeviceRecoveryController scanForIssuesWithCompletion:]_block_invoke.68.cold.2
+ __57-[DeviceRecoveryController enableTestModeWithCompletion:]_block_invoke.62
+ __57-[DeviceRecoveryController enableTestModeWithCompletion:]_block_invoke.62.cold.1
+ __57-[DeviceRecoveryController enableTestModeWithCompletion:]_block_invoke.62.cold.2
+ __57-[DeviceRecoveryController userAuthenticated:completion:]_block_invoke.65
+ __57-[DeviceRecoveryController userAuthenticated:completion:]_block_invoke.65.cold.1
+ __57-[DeviceRecoveryController userAuthenticated:completion:]_block_invoke.65.cold.2
+ __60-[DeviceRecoveryController loadRecoveryBrainWithCompletion:]_block_invoke.67
+ __60-[DeviceRecoveryController loadRecoveryBrainWithCompletion:]_block_invoke.67.cold.1
+ __60-[DeviceRecoveryController loadRecoveryBrainWithCompletion:]_block_invoke.67.cold.2
+ __65-[DeviceRecoveryController setUserApprovedDiagnosticsSubmission:]_block_invoke.47
+ __65-[DeviceRecoveryController setUserApprovedDiagnosticsSubmission:]_block_invoke.47.cold.1
+ __65-[DeviceRecoveryController setUserApprovedDiagnosticsSubmission:]_block_invoke.cold.1
+ __68-[DeviceRecoveryController reportNetworkAvailabilityWithCompletion:]_block_invoke.66
+ __68-[DeviceRecoveryController reportNetworkAvailabilityWithCompletion:]_block_invoke.66.cold.1
+ __68-[DeviceRecoveryController reportNetworkAvailabilityWithCompletion:]_block_invoke.66.cold.2
+ __77-[DeviceRecoveryController _shutdownWithCompletion:andReboot:andSetNeRDBoot:]_block_invoke.72
+ __77-[DeviceRecoveryController _shutdownWithCompletion:andReboot:andSetNeRDBoot:]_block_invoke.72.cold.1
+ __77-[DeviceRecoveryController _shutdownWithCompletion:andReboot:andSetNeRDBoot:]_block_invoke.72.cold.2
+ __78-[DeviceRecoveryController loadAccessibilitySettingsToDefaultsWithCompletion:]_block_invoke.77
+ __78-[DeviceRecoveryController loadAccessibilitySettingsToDefaultsWithCompletion:]_block_invoke.77.cold.1
+ ___65-[DeviceRecoveryController setUserApprovedDiagnosticsSubmission:]_block_invoke
+ ___block_descriptor_32_e51_v32?0"NSError"8"NSDictionary"16"NSDictionary"24l
+ __block_literal_global.31
+ __block_literal_global.36
+ __block_literal_global.45
+ __block_literal_global.49
+ _objc_msgSend$setDiagnosticsSubmissionApproved:completion:
+ _objc_msgSend$userApprovedDiagnosticsSubmission
- -[DeviceRecoveryController setUserApprovedAnalyticsSubmission:]
- -[DeviceRecoveryController userApprovedAnalyticsSubmission]
- GCC_except_table81
- OBJC_IVAR_$_DeviceRecoveryController._userApprovedAnalyticsSubmission
- _DRUserAuthParamAnalyticsSubmissionApproved
- __32-[DeviceRecoveryController init]_block_invoke.29
- __32-[DeviceRecoveryController init]_block_invoke.30
- __32-[DeviceRecoveryController init]_block_invoke.30.cold.1
- __32-[DeviceRecoveryController init]_block_invoke.35
- __32-[DeviceRecoveryController init]_block_invoke.35.cold.1
- __32-[DeviceRecoveryController init]_block_invoke.35.cold.2
- __32-[DeviceRecoveryController init]_block_invoke.35.cold.3
- __42-[DeviceRecoveryController resetRecovery:]_block_invoke.53
- __42-[DeviceRecoveryController resetRecovery:]_block_invoke.53.cold.1
- __42-[DeviceRecoveryController resetRecovery:]_block_invoke.53.cold.2
- __52-[DeviceRecoveryController disableRecoveryAutoBoot:]_block_invoke.66
- __52-[DeviceRecoveryController disableRecoveryAutoBoot:]_block_invoke.66.cold.1
- __54-[DeviceRecoveryController recoverDeviceFromBootedOS:]_block_invoke.63
- __54-[DeviceRecoveryController recoverDeviceFromBootedOS:]_block_invoke.63.cold.1
- __56-[DeviceRecoveryController recoverDeviceWithCompletion:]_block_invoke.59
- __56-[DeviceRecoveryController recoverDeviceWithCompletion:]_block_invoke.59.cold.1
- __56-[DeviceRecoveryController recoverDeviceWithCompletion:]_block_invoke.59.cold.2
- __56-[DeviceRecoveryController scanForIssuesWithCompletion:]_block_invoke.58
- __56-[DeviceRecoveryController scanForIssuesWithCompletion:]_block_invoke.58.cold.1
- __56-[DeviceRecoveryController scanForIssuesWithCompletion:]_block_invoke.58.cold.2
- __57-[DeviceRecoveryController enableTestModeWithCompletion:]_block_invoke.52
- __57-[DeviceRecoveryController enableTestModeWithCompletion:]_block_invoke.52.cold.1
- __57-[DeviceRecoveryController enableTestModeWithCompletion:]_block_invoke.52.cold.2
- __57-[DeviceRecoveryController userAuthenticated:completion:]_block_invoke.55
- __57-[DeviceRecoveryController userAuthenticated:completion:]_block_invoke.55.cold.1
- __57-[DeviceRecoveryController userAuthenticated:completion:]_block_invoke.55.cold.2
- __60-[DeviceRecoveryController loadRecoveryBrainWithCompletion:]_block_invoke.57
- __60-[DeviceRecoveryController loadRecoveryBrainWithCompletion:]_block_invoke.57.cold.1
- __60-[DeviceRecoveryController loadRecoveryBrainWithCompletion:]_block_invoke.57.cold.2
- __68-[DeviceRecoveryController reportNetworkAvailabilityWithCompletion:]_block_invoke.56
- __68-[DeviceRecoveryController reportNetworkAvailabilityWithCompletion:]_block_invoke.56.cold.1
- __68-[DeviceRecoveryController reportNetworkAvailabilityWithCompletion:]_block_invoke.56.cold.2
- __77-[DeviceRecoveryController _shutdownWithCompletion:andReboot:andSetNeRDBoot:]_block_invoke.62
- __77-[DeviceRecoveryController _shutdownWithCompletion:andReboot:andSetNeRDBoot:]_block_invoke.62.cold.1
- __77-[DeviceRecoveryController _shutdownWithCompletion:andReboot:andSetNeRDBoot:]_block_invoke.62.cold.2
- __78-[DeviceRecoveryController loadAccessibilitySettingsToDefaultsWithCompletion:]_block_invoke.67
- __78-[DeviceRecoveryController loadAccessibilitySettingsToDefaultsWithCompletion:]_block_invoke.67.cold.1
- __block_literal_global.28
- __block_literal_global.33
- _objc_msgSend$userApprovedAnalyticsSubmission

```
