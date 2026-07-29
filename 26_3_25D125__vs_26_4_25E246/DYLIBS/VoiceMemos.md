## VoiceMemos

> `/System/iOSSupport/System/Library/PrivateFrameworks/VoiceMemos.framework/Versions/A/VoiceMemos`

```diff

-1356.0.0.0.0
-  __TEXT.__text: 0x47ff8
-  __TEXT.__auth_stubs: 0xbd0
-  __TEXT.__objc_methlist: 0x3d64
-  __TEXT.__gcc_except_tab: 0x1850
+1378.7.0.0.0
+  __TEXT.__text: 0x49624
+  __TEXT.__auth_stubs: 0xb70
+  __TEXT.__objc_methlist: 0x3db4
+  __TEXT.__gcc_except_tab: 0x1824
   __TEXT.__const: 0x290
-  __TEXT.__cstring: 0x63cd
-  __TEXT.__oslogstring: 0x2987
+  __TEXT.__cstring: 0x649b
+  __TEXT.__oslogstring: 0x2a5d
   __TEXT.__ustring: 0x22
-  __TEXT.__unwind_info: 0x1958
+  __TEXT.__unwind_info: 0x1a70
   __TEXT.__objc_classname: 0x811
-  __TEXT.__objc_methname: 0xbbea
-  __TEXT.__objc_methtype: 0x14f5
-  __TEXT.__objc_stubs: 0x8f80
+  __TEXT.__objc_methname: 0xbd38
+  __TEXT.__objc_methtype: 0x1551
+  __TEXT.__objc_stubs: 0x9000
   __DATA_CONST.__got: 0x670
-  __DATA_CONST.__const: 0x1d48
+  __DATA_CONST.__const: 0x1d98
   __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_catlist: 0xb8
   __DATA_CONST.__objc_protolist: 0x98
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2e20
+  __DATA_CONST.__objc_selrefs: 0x2e50
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x138
   __DATA_CONST.__objc_arraydata: 0x108
-  __AUTH_CONST.__auth_got: 0x600
+  __AUTH_CONST.__auth_got: 0x5d0
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x840
-  __AUTH_CONST.__cfstring: 0x3340
-  __AUTH_CONST.__objc_const: 0x5ad0
+  __AUTH_CONST.__const: 0x860
+  __AUTH_CONST.__cfstring: 0x33e0
+  __AUTH_CONST.__objc_const: 0x5b08
   __AUTH_CONST.__objc_intobj: 0x180
   __AUTH_CONST.__objc_dictobj: 0x118
   __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH.__objc_data: 0xa00
-  __DATA.__objc_ivar: 0x30c
+  __DATA.__objc_ivar: 0x310
   __DATA.__data: 0x740
   __DATA.__bss: 0x168
   __DATA_DIRTY.__objc_data: 0x6e0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: B3D0647A-FD6D-3C10-8380-4F62990AFC0D
-  Functions: 1892
-  Symbols:   4772
+  UUID: 8B6F2AB9-D25B-3F62-AEE5-359B45FCA47E
+  Functions: 1922
+  Symbols:   4834
   CStrings:  0
 
Symbols:
+ +[RCQueryManager recordedOnWatchPredicate]
+ +[RCSavedRecordingsModel(ExportAdditions) fetchMetadataForRecordingWithUUID:includeAsset:completionHandler:]
+ -[RCSSavedRecordingService cleanupExportedFileAtURL:withToken:completionBlock:]
+ -[RCSSavedRecordingService cleanupExportedFileAtURL:withToken:completionBlock:].cold.1
+ -[RCSSavedRecordingService cleanupExportedFileAtURL:withToken:completionBlock:].cold.2
+ -[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:includeAsset:completionBlock:]
+ -[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:includeAsset:completionBlock:].cold.1
+ -[RCSavedRecordingsModel enumerateExistingRecordingsWithProperties:predicate:sortDescriptors:block:]
+ -[RCVoiceMemoMetadata exportCleanupToken]
+ -[RCVoiceMemoMetadata setExportCleanupToken:]
+ GCC_except_table116
+ GCC_except_table123
+ GCC_except_table125
+ GCC_except_table132
+ GCC_except_table139
+ GCC_except_table43
+ GCC_except_table63
+ GCC_except_table76
+ GCC_except_table89
+ GCC_except_table95
+ OBJC_IVAR_$_RCVoiceMemoMetadata._exportCleanupToken
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _RCCloudRecording_AudioFutureUUIDs
+ __100-[RCSSavedRecordingService _sendServiceMessage:withBasicReplyBlock:withServiceProxy:messagingBlock:]_block_invoke.123
+ __100-[RCSSavedRecordingService _sendServiceMessage:withBasicReplyBlock:withServiceProxy:messagingBlock:]_block_invoke_2.124
+ __100-[RCSavedRecordingsModel enumerateExistingRecordingsWithProperties:predicate:sortDescriptors:block:]_block_invoke.cold.1
+ __108+[RCSavedRecordingsModel(ExportAdditions) fetchMetadataForRecordingWithUUID:includeAsset:completionHandler:]_block_invoke.2
+ __108+[RCSavedRecordingsModel(ExportAdditions) fetchMetadataForRecordingWithUUID:includeAsset:completionHandler:]_block_invoke.2.cold.1
+ __108+[RCSavedRecordingsModel(ExportAdditions) fetchMetadataForRecordingWithUUID:includeAsset:completionHandler:]_block_invoke.2.cold.2
+ __108+[RCSavedRecordingsModel(ExportAdditions) fetchMetadataForRecordingWithUUID:includeAsset:completionHandler:]_block_invoke.cold.1
+ __132-[RCSSavedRecordingService _sendServiceMessage:connectionFailureReplyInfo:infoAndErrorReplyHandler:withServiceProxy:messagingBlock:]_block_invoke.119
+ __132-[RCSSavedRecordingService _sendServiceMessage:connectionFailureReplyInfo:infoAndErrorReplyHandler:withServiceProxy:messagingBlock:]_block_invoke_2.120
+ __40-[RCSSavedRecordingService serviceProxy]_block_invoke.114
+ __51-[RCSSavedRecordingService __fetchAllAccessTokens:]_block_invoke.91
+ __56-[RCSSavedRecordingService observeFinalizingRecordings:]_block_invoke.105
+ __56-[RCSSavedRecordingService observeFinalizingRecordings:]_block_invoke_2.107
+ __64-[RCSSavedRecordingService fetchCompositionAVURLsBeingExported:]_block_invoke.87
+ __64-[RCSSavedRecordingService fetchCompositionAVURLsBeingModified:]_block_invoke.89
+ __64-[RCSSavedRecordingService prepareToTrimCompositionAVURL:error:]_block_invoke.82
+ __66-[RCSSavedRecordingService prepareToExportCompositionAVURL:error:]_block_invoke.77
+ __67-[RCSSavedRecordingService prepareToPreviewCompositionAVURL:error:]_block_invoke.72
+ __69-[RCSSavedRecordingService prepareToCaptureToCompositionAVURL:error:]_block_invoke.66
+ __91-[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:includeAsset:completionBlock:]_block_invoke_2.cold.1
+ __91-[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:includeAsset:completionBlock:]_block_invoke_2.cold.2
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIfEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE9push_backB9nqe210106ERKf
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___100-[RCSavedRecordingsModel enumerateExistingRecordingsWithProperties:predicate:sortDescriptors:block:]_block_invoke
+ ___108+[RCSavedRecordingsModel(ExportAdditions) fetchMetadataForRecordingWithUUID:includeAsset:completionHandler:]_block_invoke
+ ___79-[RCSSavedRecordingService cleanupExportedFileAtURL:withToken:completionBlock:]_block_invoke
+ ___91-[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:includeAsset:completionBlock:]_block_invoke
+ ___91-[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:includeAsset:completionBlock:]_block_invoke_2
+ ___block_descriptor_32_e17_v16?0"NSError"8l
+ ___block_descriptor_41_e8_32s_e85_v24?0"<RCSSavedRecordingServiceProtocol>"8?<v?"RCVoiceMemoMetadata""NSError">16ls32l8
+ ___block_descriptor_48_e8_32s40s_e63_v24?0"<RCSSavedRecordingServiceProtocol>"8?<v?"NSError">16ls32l8s40l8
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e5_v8?0ls32l8s40l8s48l8s56l8s64l8
+ __block_literal_global.109
+ __block_literal_global.113
+ __block_literal_global.143
+ __block_literal_global.57
+ __block_literal_global.60
+ __block_literal_global.86
+ _objc_msgSend$cleanupExportedFileAtURL:withToken:completionBlock:
+ _objc_msgSend$enumerateExistingRecordingsWithProperties:predicate:sortDescriptors:block:
+ _objc_msgSend$exportCleanupToken
+ _objc_msgSend$fetchMetadataForRecordingWithUUID:includeAsset:completionBlock:
+ _objc_msgSend$fetchMetadataForRecordingWithUUID:includeAsset:completionHandler:
+ _objc_msgSend$setExportCleanupToken:
+ _objc_msgSend$tagCSSearchableItem:entityInstanceIdentifier:typeIdentifier:displayTitle:displaySubtitle:displaySynonyms:typeDisplayName:typeDisplaySynonyms:propertyDictionary:priority:schemaIdentifier:
- -[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:completionBlock:].cold.1
- -[RCSavedRecordingsModel enumerateExistingRecordingsWithProperties:sortDescriptors:block:]
- GCC_except_table113
- GCC_except_table117
- GCC_except_table122
- GCC_except_table129
- GCC_except_table136
- GCC_except_table138
- GCC_except_table73
- GCC_except_table82
- GCC_except_table86
- __100-[RCSSavedRecordingService _sendServiceMessage:withBasicReplyBlock:withServiceProxy:messagingBlock:]_block_invoke.117
- __100-[RCSSavedRecordingService _sendServiceMessage:withBasicReplyBlock:withServiceProxy:messagingBlock:]_block_invoke_2.118
- __132-[RCSSavedRecordingService _sendServiceMessage:connectionFailureReplyInfo:infoAndErrorReplyHandler:withServiceProxy:messagingBlock:]_block_invoke.113
- __132-[RCSSavedRecordingService _sendServiceMessage:connectionFailureReplyInfo:infoAndErrorReplyHandler:withServiceProxy:messagingBlock:]_block_invoke_2.114
- __40-[RCSSavedRecordingService serviceProxy]_block_invoke.108
- __51-[RCSSavedRecordingService __fetchAllAccessTokens:]_block_invoke.85
- __56-[RCSSavedRecordingService observeFinalizingRecordings:]_block_invoke.99
- __56-[RCSSavedRecordingService observeFinalizingRecordings:]_block_invoke_2.101
- __64-[RCSSavedRecordingService fetchCompositionAVURLsBeingExported:]_block_invoke.81
- __64-[RCSSavedRecordingService fetchCompositionAVURLsBeingModified:]_block_invoke.83
- __64-[RCSSavedRecordingService prepareToTrimCompositionAVURL:error:]_block_invoke.76
- __66-[RCSSavedRecordingService prepareToExportCompositionAVURL:error:]_block_invoke.71
- __67-[RCSSavedRecordingService prepareToPreviewCompositionAVURL:error:]_block_invoke.66
- __69-[RCSSavedRecordingService prepareToCaptureToCompositionAVURL:error:]_block_invoke.60
- __78-[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:completionBlock:]_block_invoke_2.cold.1
- __78-[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:completionBlock:]_block_invoke_2.cold.2
- __90-[RCSavedRecordingsModel enumerateExistingRecordingsWithProperties:sortDescriptors:block:]_block_invoke.cold.1
- __95+[RCSavedRecordingsModel(ExportAdditions) fetchMetadataForRecordingWithUUID:completionHandler:]_block_invoke.cold.1
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIfEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__16vectorIfNS_9allocatorIfEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIfNS_9allocatorIfEEE9push_backB8ne200100ERKf
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- ___78-[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:completionBlock:]_block_invoke
- ___78-[RCSSavedRecordingService fetchMetadataForRecordingWithUUID:completionBlock:]_block_invoke_2
- ___90-[RCSavedRecordingsModel enumerateExistingRecordingsWithProperties:sortDescriptors:block:]_block_invoke
- ___95+[RCSavedRecordingsModel(ExportAdditions) fetchMetadataForRecordingWithUUID:completionHandler:]_block_invoke
- ___block_descriptor_40_e8_32s_e85_v24?0"<RCSSavedRecordingServiceProtocol>"8?<v?"RCVoiceMemoMetadata""NSError">16ls32l8
- ___block_descriptor_64_e8_32s40s48s56bs_e5_v8?0ls32l8s40l8s48l8s56l8
- __block_literal_global.103
- __block_literal_global.105
- __block_literal_global.107
- __block_literal_global.51
- __block_literal_global.54
- __block_literal_global.80
- _objc_claimAutoreleasedReturnValue
- _objc_msgSend$enumerateExistingRecordingsWithProperties:sortDescriptors:block:
- _objc_msgSend$fetchMetadataForRecordingWithUUID:completionBlock:
- _objc_msgSend$tagCSSearchableItem:entityInstanceIdentifier:typeIdentifier:displayTitle:displaySubtitle:displaySynonyms:typeDisplayName:typeDisplaySynonyms:propertyDictionary:priority:
- _objc_retainAutoreleaseReturnValue
- _objc_retain_x10
- _objc_retain_x4
- _objc_retain_x5
- _objc_retain_x9

```
