## DiagnosticRequestService

> `/System/Library/PrivateFrameworks/DiagnosticRequestService.framework/Versions/A/DiagnosticRequestService`

```diff

-411.80.3.0.0
-  __TEXT.__text: 0x74ebc
-  __TEXT.__auth_stubs: 0xd20
-  __TEXT.__objc_methlist: 0x4d5c
-  __TEXT.__const: 0xe00
-  __TEXT.__gcc_except_tab: 0xc04
-  __TEXT.__cstring: 0x55ef
-  __TEXT.__oslogstring: 0xbb0a
+411.100.14.0.0
+  __TEXT.__text: 0x769e4
+  __TEXT.__auth_stubs: 0xcf0
+  __TEXT.__objc_methlist: 0x4d6c
+  __TEXT.__const: 0xe18
+  __TEXT.__gcc_except_tab: 0xbb0
+  __TEXT.__cstring: 0x546f
+  __TEXT.__oslogstring: 0xbc40
   __TEXT.__swift5_typeref: 0x278
   __TEXT.__constg_swiftt: 0x24c
   __TEXT.__swift5_fieldmd: 0x240

   __TEXT.__swift5_capture: 0x20
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_builtin: 0x14
-  __TEXT.__unwind_info: 0x1768
-  __TEXT.__eh_frame: 0x4b0
-  __TEXT.__objc_classname: 0x978
-  __TEXT.__objc_methname: 0xb521
-  __TEXT.__objc_methtype: 0x111d
-  __TEXT.__objc_stubs: 0x8520
-  __DATA_CONST.__got: 0x420
-  __DATA_CONST.__const: 0x668
+  __TEXT.__unwind_info: 0x1b20
+  __TEXT.__eh_frame: 0x450
+  __TEXT.__objc_classname: 0xa62
+  __TEXT.__objc_methname: 0xb5a4
+  __TEXT.__objc_methtype: 0x116b
+  __TEXT.__objc_stubs: 0x85c0
+  __DATA_CONST.__got: 0x418
+  __DATA_CONST.__const: 0x678
   __DATA_CONST.__objc_classlist: 0x2b8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2670
+  __DATA_CONST.__objc_selrefs: 0x2688
   __DATA_CONST.__objc_superrefs: 0x1f8
-  __AUTH_CONST.__auth_got: 0x6a0
+  __AUTH_CONST.__auth_got: 0x688
   __AUTH_CONST.__auth_ptr: 0x1a8
-  __AUTH_CONST.__const: 0x1d30
-  __AUTH_CONST.__cfstring: 0x54e0
+  __AUTH_CONST.__const: 0x1d20
+  __AUTH_CONST.__cfstring: 0x5520
   __AUTH_CONST.__objc_const: 0x8a58
   __AUTH_CONST.__objc_intobj: 0x108
   __AUTH_CONST.__objc_doubleobj: 0x20

   __DATA.__objc_ivar: 0x454
   __DATA.__data: 0x750
   __DATA.__objc_stublist: 0x8
-  __DATA.__bss: 0x1040
+  __DATA.__bss: 0x1050
   __DATA.__common: 0x78
   __DATA_DIRTY.__objc_data: 0x1618
-  __DATA_DIRTY.__data: 0x448
+  __DATA_DIRTY.__data: 0x450
   __DATA_DIRTY.__bss: 0x940
   __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: F85AB664-F23F-3685-B592-638AA7E69870
-  Functions: 2506
-  Symbols:   5169
+  UUID: EC608F3D-0C66-3DC0-8835-00D17A760818
+  Functions: 2516
+  Symbols:   5189
   CStrings:  0
 
Symbols:
+ +[DRSDampeningConfiguration ppsAppleCareConfiguration]
+ +[DRSSubmitLogToCKContainerRequest(CKRecord_Private) appleCareArchiveZoneID]
+ +[DRSSubmitLogToCKContainerRequest(CKRecord_Private) appleCareArchiveZoneID].cold.1
+ GCC_except_table180
+ GCC_except_table191
+ GCC_except_table195
+ GCC_except_table201
+ GCC_except_table204
+ GCC_except_table93
+ GCC_except_table96
+ GCC_except_table99
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ __116-[DRSService _ckQueueDownstreamOnly_uploadInFlightWithTransaction:xpcActivity:ckHelper:isExpedited:completionBlock:]_block_invoke.108
+ __116-[DRSService _ckQueueDownstreamOnly_uploadInFlightWithTransaction:xpcActivity:ckHelper:isExpedited:completionBlock:]_block_invoke.125
+ __125-[DRSService _ckQueueOnly_submitOutstandingEnableDataGatheringQueriesWithTransaction:xpcActivity:ckHelper:followupWorkBlock:]_block_invoke.153
+ __136-[DRSCloudKitHelper uploadRequests:contactDecisionServer:xpcActivity:remainingUploadQuota:backingPersistentContainer:completionHandler:]_block_invoke.247
+ __136-[DRSCloudKitHelper uploadRequests:contactDecisionServer:xpcActivity:remainingUploadQuota:backingPersistentContainer:completionHandler:]_block_invoke.252
+ __39-[DRSDampeningManager debugDescription]_block_invoke.503
+ __51-[DRSTeamDampeningConfiguration initWithPlistDict:]_block_invoke.436
+ __63-[DRSDampeningManager _ON_MOC_QUEUE_moRepresentationInContext:]_block_invoke.573
+ __87+[DRSDampeningManager dampeningManagerFromPersistentContainer:deleteBadState:errorOut:]_block_invoke.564
+ ___76+[DRSSubmitLogToCKContainerRequest(CKRecord_Private) appleCareArchiveZoneID]_block_invoke
+ __block_literal_global.110
+ __block_literal_global.148
+ __block_literal_global.228
+ __block_literal_global.230
+ __block_literal_global.240
+ __block_literal_global.400
+ __block_literal_global.73
+ _kDRSDMPPSAppleCareIssueCategory
+ _objc_msgSend$appleCareArchiveZoneID
+ _objc_msgSend$codeServiceWithName:databaseScope:
+ _objc_msgSend$codeServiceWithName:serviceInstanceURL:
+ _objc_msgSend$ppsAppleCareConfiguration
+ _objc_msgSend$unsignedIntValue
+ appleCareArchiveZoneID.appleCareArchiveZone
+ appleCareArchiveZoneID.onceToken
- GCC_except_table104
- GCC_except_table137
- GCC_except_table179
- GCC_except_table190
- GCC_except_table194
- GCC_except_table200
- GCC_except_table203
- GCC_except_table61
- __116-[DRSService _ckQueueDownstreamOnly_uploadInFlightWithTransaction:xpcActivity:ckHelper:isExpedited:completionBlock:]_block_invoke.107
- __116-[DRSService _ckQueueDownstreamOnly_uploadInFlightWithTransaction:xpcActivity:ckHelper:isExpedited:completionBlock:]_block_invoke.124
- __125-[DRSService _ckQueueOnly_submitOutstandingEnableDataGatheringQueriesWithTransaction:xpcActivity:ckHelper:followupWorkBlock:]_block_invoke.152
- __136-[DRSCloudKitHelper uploadRequests:contactDecisionServer:xpcActivity:remainingUploadQuota:backingPersistentContainer:completionHandler:]_block_invoke.235
- __136-[DRSCloudKitHelper uploadRequests:contactDecisionServer:xpcActivity:remainingUploadQuota:backingPersistentContainer:completionHandler:]_block_invoke.240
- __39-[DRSDampeningManager debugDescription]_block_invoke.499
- __51-[DRSTeamDampeningConfiguration initWithPlistDict:]_block_invoke.432
- __63-[DRSDampeningManager _ON_MOC_QUEUE_moRepresentationInContext:]_block_invoke.569
- __87+[DRSDampeningManager dampeningManagerFromPersistentContainer:deleteBadState:errorOut:]_block_invoke.560
- ___block_descriptor_44_e8_32s_e33_v16?0"NSObject<OS_xpc_object>"8l
- __block_literal_global.109
- __block_literal_global.222
- __block_literal_global.224
- __block_literal_global.234
- __block_literal_global.394
- _malloc
- _objc_retainAutoreleaseReturnValue

```
