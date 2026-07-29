## UARPiCloud

> `/System/Library/PrivateFrameworks/UARPiCloud.framework/Versions/A/UARPiCloud`

```diff

-1338.80.37.0.0
-  __TEXT.__text: 0x1e310
+1345.101.1.0.0
+  __TEXT.__text: 0x1edac
   __TEXT.__auth_stubs: 0x4e0
-  __TEXT.__objc_methlist: 0xa0c
+  __TEXT.__objc_methlist: 0xa34
   __TEXT.__const: 0x150
-  __TEXT.__cstring: 0x2389
-  __TEXT.__oslogstring: 0x15d9
-  __TEXT.__gcc_except_tab: 0x140
-  __TEXT.__unwind_info: 0x608
+  __TEXT.__cstring: 0x241b
+  __TEXT.__oslogstring: 0x170d
+  __TEXT.__gcc_except_tab: 0x1b0
+  __TEXT.__unwind_info: 0x638
   __TEXT.__objc_classname: 0x11c
-  __TEXT.__objc_methname: 0x2ff7
-  __TEXT.__objc_methtype: 0x4ac
-  __TEXT.__objc_stubs: 0x25c0
-  __DATA_CONST.__got: 0x1b8
+  __TEXT.__objc_methname: 0x318f
+  __TEXT.__objc_methtype: 0x4e6
+  __TEXT.__objc_stubs: 0x2780
+  __DATA_CONST.__got: 0x1c0
   __DATA_CONST.__const: 0x520
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa90
+  __DATA_CONST.__objc_selrefs: 0xb08
   __DATA_CONST.__objc_superrefs: 0x48
   __AUTH_CONST.__auth_got: 0x280
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x4a0
+  __AUTH_CONST.__const: 0x560
   __AUTH_CONST.__cfstring: 0xdc0
   __AUTH_CONST.__objc_const: 0x17a8
   __AUTH_CONST.__objc_intobj: 0x60

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: C45261C8-3AFD-33E8-B83F-9C0D3DEE0642
-  Functions: 705
-  Symbols:   1403
+  UUID: D2EAD90D-714E-39C5-B553-59053316EE2D
+  Functions: 728
+  Symbols:   1457
   CStrings:  0
 
Symbols:
+ -[UARPiCloudAssetManager getSupportedAccessoriesFileURL]
+ -[UARPiCloudAssetManager handleRemoteDownloadResponseForSupportedAccessories:forProductGroup:useFile:isComplete:]
+ -[UARPiCloudAssetManager remoteFetchCompletionForSupportedAccessories:productGroup:isComplete:useFile:error:]
+ -[UARPiCloudAssetManager updateCHIPMetadataCache]
+ -[UARPiCloudContainer isDevelopmentContainer]
+ -[UARPiCloudManager getSupportedAccessoriesFileURL]
+ -[UARPiCloudManager performRemoteFetchForSupportedAccessoriesMetadata:batchRequest:useFile:]
+ -[UARPiCloudManager(CHIP) handleRemoteFetchRequestForCHIPAccessoriesMetadata:cache:batchRequest:useFile:]
+ -[UARPiCloudManager(CHIP) handleRemoteFetchRequestForCHIPAccessoriesMetadata:cache:batchRequest:useFile:].cold.1
+ -[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:deleted:changeToken:productGroup:batchRequest:error:]
+ -[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:deleted:changeToken:productGroup:batchRequest:error:].cold.1
+ -[UARPiCloudManager(CHIP) processCHIPAccessoriesRecords:deleted:cache:isComplete:productGroup:useFile:]
+ -[UARPiCloudManager(CHIP) processCHIPAccessoriesRecords:deleted:cache:isComplete:productGroup:useFile:].cold.1
+ GCC_except_table15
+ GCC_except_table45
+ UARPArrayOfExpiredFilesIgnoringSubFolders.cold.1
+ UARPArrayOfExpiredFilesIgnoringSubFolders.cold.2
+ _OBJC_CLASS_$_UARPAccessoryMetadataStore
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _UARPArrayOfExpiredFilesIgnoringSubFolders
+ _UARPIsSupportFileLifespanExpired
+ _UARPStringChipRecordCacheFilepath
+ __107-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAttestationCertificates:subjectKeyIdentifier:]_block_invoke.30
+ __134-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:deleted:changeToken:productGroup:batchRequest:error:]_block_invoke.12
+ __134-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:deleted:changeToken:productGroup:batchRequest:error:]_block_invoke.18
+ __134-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:deleted:changeToken:productGroup:batchRequest:error:]_block_invoke.18.cold.1
+ __134-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:deleted:changeToken:productGroup:batchRequest:error:]_block_invoke.22
+ __60-[UARPiCloudAssetManager handleRemoteFetchCompletion:error:]_block_invoke.364
+ __60-[UARPiCloudAssetManager handleRemoteFetchCompletion:error:]_block_invoke.365
+ __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke.360
+ __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke.364
+ __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke.366
+ __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke.373
+ __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke_2.365
+ __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke_2.374
+ __70-[UARPiCloudManager fetchRemoteDatabaseChangesInContainer:completion:]_block_invoke.341
+ __70-[UARPiCloudManager fetchRemoteDatabaseChangesInContainer:completion:]_block_invoke_2.342
+ __72-[UARPiCloudAssetManager handleReleaseNotesDownloadRequestForAccessory:]_block_invoke.377
+ __74-[UARPiCloudAssetManager handleRemoteFirmwareDownloadRequestForAccessory:]_block_invoke.367
+ ___113-[UARPiCloudAssetManager handleRemoteDownloadResponseForSupportedAccessories:forProductGroup:useFile:isComplete:]_block_invoke
+ ___134-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:deleted:changeToken:productGroup:batchRequest:error:]_block_invoke
+ ___49-[UARPiCloudAssetManager updateCHIPMetadataCache]_block_invoke
+ ___92-[UARPiCloudManager performRemoteFetchForSupportedAccessoriesMetadata:batchRequest:useFile:]_block_invoke
+ ___block_descriptor_40_e8_32s_e5_v8?0l
+ ___block_descriptor_48_e8_32s40s_e33_v24?0"CKRecordID"8"NSString"16l
+ ___block_descriptor_56_e8_32s40s48s_e18_v16?0"CKRecord"8l
+ ___block_descriptor_58_e8_32s40s48s_e5_v8?0l
+ ___block_descriptor_65_e8_32s40s48r56r_e74_v44?0"CKRecordZoneID"8"CKServerChangeToken"16"NSData"24B32"NSError"36l
+ ___block_descriptor_82_e8_32s40s48s56s64r72r_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48r56r
+ ___copy_helper_block_e8_32s40s48s56s64r72r
+ ___destroy_helper_block_e8_32s40s48r56r
+ ___destroy_helper_block_e8_32s40s48s56s64r72r
+ _objc_msgSend$clearAllMetadata
+ _objc_msgSend$code
+ _objc_msgSend$copyiCloudToken
+ _objc_msgSend$environment
+ _objc_msgSend$fileExistsAtPath:isDirectory:
+ _objc_msgSend$getSupportedAccessoriesFileURL
+ _objc_msgSend$handleRemoteDownloadResponseForSupportedAccessories:forProductGroup:useFile:isComplete:
+ _objc_msgSend$handleRemoteFetchRequestForCHIPAccessoriesMetadata:cache:batchRequest:useFile:
+ _objc_msgSend$handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:deleted:changeToken:productGroup:batchRequest:error:
+ _objc_msgSend$initWithDirectory:
+ _objc_msgSend$isDevelopmentContainer
+ _objc_msgSend$performRemoteFetchForSupportedAccessoriesMetadata:batchRequest:useFile:
+ _objc_msgSend$processCHIPAccessoriesRecords:deleted:cache:isComplete:productGroup:useFile:
+ _objc_msgSend$remoteFetchCompletionForSupportedAccessories:productGroup:isComplete:useFile:error:
+ _objc_msgSend$removeAllObjects
+ _objc_msgSend$setRecordWithIDWasDeletedBlock:
+ _objc_msgSend$skipDescendants
+ _objc_msgSend$stringWithUTF8String:
+ _objc_msgSend$supportedAccessories:forProductGroup:useFile:isComplete:
+ _objc_msgSend$updateMetadata:deleteMetadata:
+ _objc_msgSend$updateiCloudToken:
- -[UARPiCloudAssetManager handleRemoteDownloadResponseForSupportedAccessories:forProductGroup:isComplete:]
- -[UARPiCloudAssetManager remoteFetchCompletionForSupportedAccessories:productGroup:isComplete:error:]
- -[UARPiCloudManager performRemoteFetchForSupportedAccessoriesMetadata:batchRequest:]
- -[UARPiCloudManager(CHIP) handleRemoteFetchRequestForCHIPAccessoriesMetadata:batchRequest:]
- -[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:productGroup:batchRequest:]
- -[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:productGroup:batchRequest:].cold.1
- -[UARPiCloudManager(CHIP) processCHIPAccessoriesRecords:isComplete:productGroup:]
- GCC_except_table14
- __107-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAttestationCertificates:subjectKeyIdentifier:]_block_invoke.24
- __108-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:productGroup:batchRequest:]_block_invoke.14
- __108-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:productGroup:batchRequest:]_block_invoke.18
- __60-[UARPiCloudAssetManager handleRemoteFetchCompletion:error:]_block_invoke.322
- __60-[UARPiCloudAssetManager handleRemoteFetchCompletion:error:]_block_invoke.323
- __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke.321
- __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke.325
- __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke.327
- __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke.334
- __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke_2.326
- __64-[UARPiCloudManager fetchZoneChangesInContainer:forAccessories:]_block_invoke_2.335
- __70-[UARPiCloudManager fetchRemoteDatabaseChangesInContainer:completion:]_block_invoke.302
- __70-[UARPiCloudManager fetchRemoteDatabaseChangesInContainer:completion:]_block_invoke_2.303
- __72-[UARPiCloudAssetManager handleReleaseNotesDownloadRequestForAccessory:]_block_invoke.335
- __74-[UARPiCloudAssetManager handleRemoteFirmwareDownloadRequestForAccessory:]_block_invoke.325
- ___105-[UARPiCloudAssetManager handleRemoteDownloadResponseForSupportedAccessories:forProductGroup:isComplete:]_block_invoke
- ___108-[UARPiCloudManager(CHIP) handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:productGroup:batchRequest:]_block_invoke
- ___84-[UARPiCloudManager performRemoteFetchForSupportedAccessoriesMetadata:batchRequest:]_block_invoke
- ___block_descriptor_49_e8_32s40r_e74_v44?0"CKRecordZoneID"8"CKServerChangeToken"16"NSData"24B32"NSError"36l
- ___block_descriptor_73_e8_32s40s48s56r64r_e5_v8?0l
- ___copy_helper_block_e8_32s40r
- ___copy_helper_block_e8_32s40s48s56r64r
- ___destroy_helper_block_e8_32s40r
- ___destroy_helper_block_e8_32s40s48s56r64r
- _objc_msgSend$handleRemoteDownloadResponseForSupportedAccessories:forProductGroup:isComplete:
- _objc_msgSend$handleRemoteFetchRequestForCHIPAccessoriesMetadata:batchRequest:
- _objc_msgSend$handleRemoteFetchRequestSyncForCHIPAccessoriesMetadata:productGroup:batchRequest:
- _objc_msgSend$performRemoteFetchForSupportedAccessoriesMetadata:batchRequest:
- _objc_msgSend$processCHIPAccessoriesRecords:isComplete:productGroup:
- _objc_msgSend$remoteFetchCompletionForSupportedAccessories:productGroup:isComplete:error:
- _objc_msgSend$supportedAccessories:forProductGroup:isComplete:
- _objc_retainAutoreleaseReturnValue

```
