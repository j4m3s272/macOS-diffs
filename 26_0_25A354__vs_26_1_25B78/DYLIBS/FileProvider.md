## FileProvider

> `/System/Library/Frameworks/FileProvider.framework/Versions/A/FileProvider`

```diff

-3882.1.1.0.0
-  __TEXT.__text: 0x150910
-  __TEXT.__auth_stubs: 0x1dd0
-  __TEXT.__objc_methlist: 0xe51c
-  __TEXT.__const: 0x89e
-  __TEXT.__gcc_except_tab: 0xa450
-  __TEXT.__cstring: 0x149d2
-  __TEXT.__oslogstring: 0xdbc6
+3882.40.131.0.0
+  __TEXT.__text: 0x151424
+  __TEXT.__auth_stubs: 0x1df0
+  __TEXT.__objc_methlist: 0xe564
+  __TEXT.__const: 0x8aa
+  __TEXT.__gcc_except_tab: 0xa480
+  __TEXT.__cstring: 0x14a12
+  __TEXT.__oslogstring: 0xdc25
   __TEXT.__dlopen_cstrs: 0x6ba
   __TEXT.__ustring: 0x21e
   __TEXT.__swift5_typeref: 0xb4

   __TEXT.__swift5_types: 0x8
   __TEXT.__swift_as_entry: 0x4
   __TEXT.__swift_as_ret: 0x4
-  __TEXT.__unwind_info: 0x5890
+  __TEXT.__unwind_info: 0x58c0
   __TEXT.__eh_frame: 0xa0
   __TEXT.__objc_classname: 0x204e
-  __TEXT.__objc_methname: 0x23d29
-  __TEXT.__objc_methtype: 0x6922
-  __TEXT.__objc_stubs: 0x13da0
-  __DATA_CONST.__got: 0xae0
-  __DATA_CONST.__const: 0x1670
+  __TEXT.__objc_methname: 0x23e66
+  __TEXT.__objc_methtype: 0x697c
+  __TEXT.__objc_stubs: 0x13e60
+  __DATA_CONST.__got: 0xae8
+  __DATA_CONST.__const: 0x1698
   __DATA_CONST.__objc_classlist: 0x690
   __DATA_CONST.__objc_catlist: 0x90
   __DATA_CONST.__objc_protolist: 0x2a0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6d48
+  __DATA_CONST.__objc_selrefs: 0x6d88
   __DATA_CONST.__objc_protorefs: 0x158
   __DATA_CONST.__objc_superrefs: 0x550
   __DATA_CONST.__objc_arraydata: 0xab0
-  __AUTH_CONST.__auth_got: 0xef8
+  __AUTH_CONST.__auth_got: 0xf08
   __AUTH_CONST.__auth_ptr: 0x190
-  __AUTH_CONST.__const: 0x6c58
-  __AUTH_CONST.__cfstring: 0x11500
-  __AUTH_CONST.__objc_const: 0x248d0
+  __AUTH_CONST.__const: 0x6d08
+  __AUTH_CONST.__cfstring: 0x11560
+  __AUTH_CONST.__objc_const: 0x24948
   __AUTH_CONST.__objc_intobj: 0x108
   __AUTH_CONST.__objc_arrayobj: 0x198
   __AUTH.__objc_data: 0x500
   __AUTH.__data: 0x10
   __DATA.__objc_ivar: 0x108c
-  __DATA.__data: 0x2380
-  __DATA.__bss: 0xb00
+  __DATA.__data: 0x2388
+  __DATA.__bss: 0xb40
   __DATA.__common: 0x2b
   __DATA_DIRTY.__objc_data: 0x3ca0
   __DATA_DIRTY.__data: 0x1

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
-  UUID: 82EF6B8A-6269-3EA5-A4A1-5814763631E1
-  Functions: 7337
-  Symbols:   16517
+  UUID: D442B7B2-3E35-3733-8696-9D301FB22CA5
+  Functions: 7357
+  Symbols:   16560
   CStrings:  0
 
Symbols:
+ -[FPItemManager _fetchItemForURL:options:completionHandler:]
+ -[FPItemManager _fetchItemForURL:options:completionHandler:].cold.1
+ -[FPItemManager _fetchPathComponentsForURL:synchronously:completionHandler:]
+ -[FPItemManager _fetchPathComponentsForURL:synchronously:completionHandler:].cold.1
+ -[FPItemManager fetchItemForURL:options:completionHandler:]
+ -[FPItemManager itemForURL:options:error:]
+ -[FPItemManager pathComponentsForURL:error:]
+ -[NSError(FPAdditions) fp_internalUserInfoValueKey:]
+ -[NSURL(FPPath) fp_pathComponentDisplayMetadata].cold.1
+ -[NSXPCConnection(FPAdditions) fp_bundleRecord]
+ GCC_except_table122
+ GCC_except_table85
+ _FPErrorVariantFile
+ _FPErrorVariantFolder
+ _FPGetQoSValueForClass
+ _FPNumberOfNonMaterializedFilesForProviderDomainID
+ _FPPrecheckTCCReadAccess
+ _OBJC_$_PROP_LIST_FPXPCAutomaticErrorProxy.106
+ _SANDBOX_CHECK_CANONICAL
+ __44-[FPItemManager servicesForItemAtURL:error:]_block_invoke.268
+ __46-[FPXPCAutomaticErrorProxy forwardInvocation:]_block_invoke.17
+ __46-[FPXPCAutomaticErrorProxy forwardInvocation:]_block_invoke.17.cold.1
+ __46-[FPXPCAutomaticErrorProxy forwardInvocation:]_block_invoke.19
+ __46-[FPXPCAutomaticErrorProxy forwardInvocation:]_block_invoke.19.cold.1
+ __67-[FPPendingSetEnumerator enumerateItemsForObserver:startingAtPage:]_block_invoke.487
+ __69-[FPPendingSetEnumerator enumerateChangesForObserver:fromSyncAnchor:]_block_invoke.493
+ __69-[FPPendingSetEnumerator enumerateChangesForObserver:fromSyncAnchor:]_block_invoke_2.496
+ __FPCrossDeviceItemIDForItemID_block_invoke.125
+ __FPCrossDeviceItemIDForItemID_block_invoke.128
+ __FPCrossDeviceItemIDForItemID_block_invoke.132
+ __FPCrossDeviceItemIDForItemID_block_invoke.139
+ __FPCrossDeviceItemIDForItemID_block_invoke_2.134
+ __FPCrossDeviceItemIDForItemID_block_invoke_2.140
+ __FPItemIDFromCrossDeviceItemID_block_invoke.185
+ __FPItemURLForCrossDeviceItemID_block_invoke.153
+ __FPItemURLForCrossDeviceItemID_block_invoke.153.cold.1
+ __FPItemURLForCrossDeviceItemID_block_invoke.160.cold.1
+ __FPItemURLForCrossDeviceItemID_block_invoke.161
+ __FPItemURLForCrossDeviceItemID_block_invoke.176
+ __FPItemURLForCrossDeviceItemID_block_invoke.179
+ __FPNumberOfNonMaterializedFilesForProviderDomainID_block_invoke.cold.1
+ __FPResolveSymlinkRecursive_block_invoke.195
+ ___42-[FPItemManager itemForURL:options:error:]_block_invoke
+ ___44-[FPItemManager pathComponentsForURL:error:]_block_invoke
+ ___50+[NSError(FPAdditions) fp_initLocalizationStrings]_block_invoke_3
+ ___60-[FPItemManager _fetchItemForURL:options:completionHandler:]_block_invoke
+ ___76-[FPItemManager _fetchPathComponentsForURL:synchronously:completionHandler:]_block_invoke
+ ___FPNumberOfNonMaterializedFilesForProviderDomainID_block_invoke
+ ___block_descriptor_102_e8_32s40s48s56s64s72r_e17_v16?0"NSError"8l
+ ___block_descriptor_114_e8_32s40s48s56s64bs72r80r88w_e22_v16?0"NSInvocation"8l
+ ___block_descriptor_40_e8_32bs_e30_v24?0"NSNumber"8"NSError"16l
+ ___copy_helper_block_e8_32s40s48s56s64b72r80r88w
+ ___copy_helper_block_e8_32s40s48s56s64s72r
+ ___destroy_helper_block_e8_32s40s48s56s64s72r80r88w
+ ___fpfs_supports_fsevents_purge_detection_block_invoke
+ ___fpfs_supports_fsevents_purge_detection_block_invoke_2
+ ___fpfs_supports_gutenberg_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.125
+ __block_literal_global.127
+ __block_literal_global.129
+ __block_literal_global.179
+ __block_literal_global.260
+ __block_literal_global.261
+ __block_literal_global.298
+ __block_literal_global.301
+ __block_literal_global.304
+ __block_literal_global.324
+ __block_literal_global.38
+ __block_literal_global.432
+ __block_literal_global.441
+ __block_literal_global.45
+ __block_literal_global.455
+ __block_literal_global.464
+ __block_literal_global.466
+ __block_literal_global.489
+ __block_literal_global.495
+ __block_literal_global.503
+ __block_literal_global.573
+ __block_literal_global.585
+ __block_literal_global.587
+ __block_literal_global.707
+ __block_literal_global.709
+ __block_literal_global.77
+ _emitFinalSignPost
+ _forceDeobfuscateFilenames
+ _fp_disableFilenameObsucationInCurrentProcess
+ _fpfs_supports_fsevents_purge_detection
+ _fpfs_supports_gutenberg
+ _getQoSValueForThread
+ _kFPBundleRecordAssociatedObjectKey
+ _kFileProviderMigrationTransferEntitlement
+ _objc_msgSend$_fetchItemForURL:options:completionHandler:
+ _objc_msgSend$_fetchPathComponentsForURL:synchronously:completionHandler:
+ _objc_msgSend$fp_bundleRecord
+ _objc_msgSend$fp_internalUserInfoValueKey:
+ _objc_msgSend$getNumberOfNonMaterializedFilesInDomain:withCompletionHandler:
+ _objc_msgSend$itemForURL:options:completionHandler:
+ _objc_msgSend$itemForURL:options:error:
+ _objc_msgSend$pathComponentsForURL:error:
+ _objc_msgSend$setUploadingError:
+ _pthread_get_qos_class_np
+ _pthread_self
+ fpfs_supports_fsevents_purge_detection.cold.1
+ fpfs_supports_fsevents_purge_detection.cold.2
+ fpfs_supports_fsevents_purge_detection.enablementFSEvents
+ fpfs_supports_fsevents_purge_detection.feature_enabled
+ fpfs_supports_fsevents_purge_detection.once_token
+ fpfs_supports_fsevents_purge_detection.once_token.36
+ fpfs_supports_gutenberg.cold.1
+ fpfs_supports_gutenberg.feature_enabled
+ fpfs_supports_gutenberg.once_token
- -[FPItemManager _fetchItemForURL:synchronously:completionHandler:]
- -[FPItemManager _fetchItemForURL:synchronously:skipURLValidation:completionHandler:]
- -[FPItemManager _fetchItemForURL:synchronously:skipURLValidation:completionHandler:].cold.1
- -[FPItemManager fetchPathComponentsForURL:completionHandler:].cold.1
- -[FPTransformOperation copyItem:]
- -[FPTrashOperation copyItem:]
- -[FPUntrashOperation copyItem:]
- GCC_except_table112
- GCC_except_table121
- GCC_except_table130
- GCC_except_table99
- _OBJC_$_PROP_LIST_FPXPCAutomaticErrorProxy.105
- __44-[FPItemManager servicesForItemAtURL:error:]_block_invoke.264
- __46-[FPXPCAutomaticErrorProxy forwardInvocation:]_block_invoke.16
- __46-[FPXPCAutomaticErrorProxy forwardInvocation:]_block_invoke.16.cold.1
- __46-[FPXPCAutomaticErrorProxy forwardInvocation:]_block_invoke.18
- __46-[FPXPCAutomaticErrorProxy forwardInvocation:]_block_invoke.18.cold.1
- __48-[NSURL(FPPath) fp_pathComponentDisplayMetadata]_block_invoke.cold.1
- __67-[FPPendingSetEnumerator enumerateItemsForObserver:startingAtPage:]_block_invoke.490
- __69-[FPPendingSetEnumerator enumerateChangesForObserver:fromSyncAnchor:]_block_invoke.496
- __69-[FPPendingSetEnumerator enumerateChangesForObserver:fromSyncAnchor:]_block_invoke_2.499
- __FPCrossDeviceItemIDForItemID_block_invoke.124
- __FPCrossDeviceItemIDForItemID_block_invoke.127
- __FPCrossDeviceItemIDForItemID_block_invoke.131
- __FPCrossDeviceItemIDForItemID_block_invoke.138
- __FPCrossDeviceItemIDForItemID_block_invoke_2.133
- __FPCrossDeviceItemIDForItemID_block_invoke_2.139
- __FPItemIDFromCrossDeviceItemID_block_invoke.184
- __FPItemURLForCrossDeviceItemID_block_invoke.152
- __FPItemURLForCrossDeviceItemID_block_invoke.152.cold.1
- __FPItemURLForCrossDeviceItemID_block_invoke.159
- __FPItemURLForCrossDeviceItemID_block_invoke.159.cold.1
- __FPItemURLForCrossDeviceItemID_block_invoke.175
- __FPItemURLForCrossDeviceItemID_block_invoke.178
- __FPResolveSymlinkRecursive_block_invoke.191
- ___34-[FPItemManager itemForURL:error:]_block_invoke
- ___48-[NSURL(FPPath) fp_pathComponentDisplayMetadata]_block_invoke
- ___61-[FPItemManager fetchPathComponentsForURL:completionHandler:]_block_invoke
- ___84-[FPItemManager _fetchItemForURL:synchronously:skipURLValidation:completionHandler:]_block_invoke
- ___block_descriptor_87_e8_32s40s48s56s_e17_v16?0"NSError"8l
- ___block_descriptor_99_e8_32s40s48s56bs64r72w_e22_v16?0"NSInvocation"8l
- ___copy_helper_block_e8_32s40s48s56b64r72w
- ___destroy_helper_block_e8_32s40s48s56s64r72w
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.115
- __block_literal_global.121
- __block_literal_global.178
- __block_literal_global.256
- __block_literal_global.265
- __block_literal_global.302
- __block_literal_global.308
- __block_literal_global.312
- __block_literal_global.427
- __block_literal_global.436
- __block_literal_global.458
- __block_literal_global.467
- __block_literal_global.469
- __block_literal_global.492
- __block_literal_global.5
- __block_literal_global.501
- __block_literal_global.574
- __block_literal_global.578
- __block_literal_global.580
- __block_literal_global.710
- __block_literal_global.712
- _objc_msgSend$_fetchItemForURL:synchronously:completionHandler:
- _objc_msgSend$_fetchItemForURL:synchronously:skipURLValidation:completionHandler:
- _objc_msgSend$copyItem:

```
