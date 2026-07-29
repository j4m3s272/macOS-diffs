## FileProvider

> `/System/Library/Frameworks/FileProvider.framework/Versions/A/FileProvider`

```diff

-3882.80.13.0.0
-  __TEXT.__text: 0x1514e0
-  __TEXT.__auth_stubs: 0x1df0
-  __TEXT.__objc_methlist: 0xe564
+4018.101.1.0.0
+  __TEXT.__text: 0x14f4e0
+  __TEXT.__auth_stubs: 0x1de0
+  __TEXT.__objc_methlist: 0xe6ac
   __TEXT.__const: 0x8aa
-  __TEXT.__gcc_except_tab: 0xa480
-  __TEXT.__cstring: 0x14a12
-  __TEXT.__oslogstring: 0xdc25
+  __TEXT.__gcc_except_tab: 0x9ca0
+  __TEXT.__cstring: 0x14d02
+  __TEXT.__oslogstring: 0xde3e
   __TEXT.__dlopen_cstrs: 0x6ba
   __TEXT.__ustring: 0x21e
   __TEXT.__swift5_typeref: 0xb4

   __TEXT.__swift5_types: 0x8
   __TEXT.__swift_as_entry: 0x4
   __TEXT.__swift_as_ret: 0x4
-  __TEXT.__unwind_info: 0x58c0
+  __TEXT.__unwind_info: 0x5c48
   __TEXT.__eh_frame: 0xa0
-  __TEXT.__objc_classname: 0x204e
-  __TEXT.__objc_methname: 0x23e66
-  __TEXT.__objc_methtype: 0x697c
-  __TEXT.__objc_stubs: 0x13e60
+  __TEXT.__objc_classname: 0x2051
+  __TEXT.__objc_methname: 0x2436e
+  __TEXT.__objc_methtype: 0x6a52
+  __TEXT.__objc_stubs: 0x140e0
   __DATA_CONST.__got: 0xaf0
-  __DATA_CONST.__const: 0x1698
+  __DATA_CONST.__const: 0x1660
   __DATA_CONST.__objc_classlist: 0x690
   __DATA_CONST.__objc_catlist: 0x90
   __DATA_CONST.__objc_protolist: 0x2a0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6d88
+  __DATA_CONST.__objc_selrefs: 0x6e50
   __DATA_CONST.__objc_protorefs: 0x158
   __DATA_CONST.__objc_superrefs: 0x550
   __DATA_CONST.__objc_arraydata: 0xab0
-  __AUTH_CONST.__auth_got: 0xf08
+  __AUTH_CONST.__auth_got: 0xf00
   __AUTH_CONST.__auth_ptr: 0x198
-  __AUTH_CONST.__const: 0x6d08
-  __AUTH_CONST.__cfstring: 0x11560
-  __AUTH_CONST.__objc_const: 0x24948
+  __AUTH_CONST.__const: 0x6de8
+  __AUTH_CONST.__cfstring: 0x11720
+  __AUTH_CONST.__objc_const: 0x24b68
   __AUTH_CONST.__objc_intobj: 0x108
   __AUTH_CONST.__objc_arrayobj: 0x198
-  __AUTH.__objc_data: 0x500
+  __AUTH.__objc_data: 0x4b0
   __AUTH.__data: 0x10
-  __DATA.__objc_ivar: 0x108c
+  __DATA.__objc_ivar: 0x10a4
   __DATA.__data: 0x2388
-  __DATA.__bss: 0xb40
+  __DATA.__bss: 0xb60
   __DATA.__common: 0x2b
-  __DATA_DIRTY.__objc_data: 0x3ca0
+  __DATA_DIRTY.__objc_data: 0x3cf0
   __DATA_DIRTY.__data: 0x1
   __DATA_DIRTY.__bss: 0x340
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
-  UUID: 5B0E1B60-E6CC-3395-B139-71D15EEB39CF
-  Functions: 7357
-  Symbols:   16561
+  UUID: 05043A62-C3DA-3181-BB4A-5A6083E2FBEF
+  Functions: 7472
+  Symbols:   16863
   CStrings:  0
 
Symbols:
+ +[NSURL(CopyFile) copyfileFlagsForSourceMode:sourceDevID:targetDevID:rootDevID:replacePlaceholder:]
+ -[FPDaemonConnection sendTelemetryWithCompletionHandler:]
+ -[FPFetchRegularItemThumbnailsOperation initWithDictionary:desiredSizeToScale:itemManager:operationServicer:]
+ -[FPFetchThumbnailsOperation initWithItem:versions:desiredSize:screenScale:itemManager:operationServicer:]
+ -[FPItem effectiveNamespacePolicy]
+ -[FPItem inheritedNamespacePolicy]
+ -[FPItem namespacePolicy]
+ -[FPItem overrideFields:ofItem:].cold.67
+ -[FPItem overrideFields:ofItem:].cold.68
+ -[FPItem overrideFields:ofItem:].cold.69
+ -[FPItem setEffectiveNamespacePolicy:]
+ -[FPItem setInheritedNamespacePolicy:]
+ -[FPItem setNamespacePolicy:]
+ -[FPItemManager _fetchURLForItemID:creatingPlaceholderIfMissing:synchronously:completionHandlerWithInfo:]
+ -[FPItemManager fetchOperationServiceForProviderDomainID:handler:].cold.1
+ -[FPItemManager hasEnumerateEntitlement]
+ -[FPItemManager hasEnumerateEntitlement].cold.1
+ -[FPItemManager thumbnailsFetchOperationForItem:withVersions:withSize:scale:operationServicer:]
+ -[FPItemManager urlForItem:creatingPlaceholderIfMissing:error:]
+ -[FPItemManager urlForItem:error:]
+ -[FPItemManager urlForItemID:creatingPlaceholderIfMissing:error:]
+ -[FPItemManager urlForItemID:error:]
+ -[FPProviderDomain hasItemsWithPermissionsIssuesToRepair]
+ -[FPProviderDomain launchItemsPermissionsRepairWithCompletionHandler:]
+ -[FPProviderDomain setHasItemsWithPermissionsIssuesToRepair:]
+ -[FPSpotlightIndexer reportDonationProgress:completionHandler:]
+ -[FPXServiceDescriptor description]
+ -[NSError(FPAdditions) fp_isPermissionError]
+ -[NSInvocation(FPExtensions) fp_lastErrorOfCompletionHandler]
+ -[NSURL(FPFSHelpers) fp_URLWithoutNoFollow]
+ GCC_except_table330
+ GCC_except_table339
+ GCC_except_table349
+ GCC_except_table356
+ GCC_except_table359
+ GCC_except_table363
+ GCC_except_table365
+ GCC_except_table371
+ GCC_except_table379
+ GCC_except_table381
+ GCC_except_table385
+ GCC_except_table389
+ GCC_except_table391
+ GCC_except_table394
+ GCC_except_table396
+ GCC_except_table400
+ GCC_except_table407
+ GCC_except_table413
+ GCC_except_table415
+ GCC_except_table422
+ GCC_except_table427
+ GCC_except_table430
+ GCC_except_table449
+ GCC_except_table451
+ GCC_except_table453
+ GCC_except_table466
+ GCC_except_table468
+ GCC_except_table472
+ GCC_except_table99
+ OBJC_IVAR_$_FPFetchRegularItemThumbnailsOperation._servicer
+ OBJC_IVAR_$_FPFetchThumbnailsOperation._servicer
+ OBJC_IVAR_$_FPItem._effectiveNamespacePolicy
+ OBJC_IVAR_$_FPItem._inheritedNamespacePolicy
+ OBJC_IVAR_$_FPItem._namespacePolicy
+ OBJC_IVAR_$_FPProviderDomain._hasItemsWithPermissionsIssuesToRepair
+ _FPExtractFrameworkNameFromPath
+ _FPGetCallingFramework
+ _FPIsAddressWithinFileProviderFramework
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
+ __100-[FPSpotlightIndexer _indexOneBatchFromAnchor:toAnchor:updatedItems:deletedItems:completionHandler:]_block_invoke.97
+ __100-[FPSpotlightIndexer _indexOneBatchFromAnchor:toAnchor:updatedItems:deletedItems:completionHandler:]_block_invoke.97.cold.1
+ __27-[FPSpotlightIndexer pause]_block_invoke.108
+ __30-[FPItem descriptionForFPCTL:]_block_invoke.1151
+ __34-[FPFetchThumbnailsOperation main]_block_invoke.128
+ __34-[FPSpotlightIndexer dumpStateTo:]_block_invoke.122
+ __37-[FPListRemoteVersionsOperation main]_block_invoke.16
+ __37-[FPListRemoteVersionsOperation main]_block_invoke.7
+ __40-[FPItemManager hasEnumerateEntitlement]_block_invoke.cold.1
+ __44-[FPItemManager servicesForItemAtURL:error:]_block_invoke.274
+ __45-[FPFetchRegularItemThumbnailsOperation main]_block_invoke.84
+ __53-[FPProviderDomain domainStateWithCompletionHandler:]_block_invoke.359
+ __58-[FPSpotlightIndexer _indexOneBatchWithCompletionHandler:]_block_invoke.85
+ __58-[FPSpotlightIndexer _indexOneBatchWithCompletionHandler:]_block_invoke.88
+ __58-[FPSpotlightIndexer _indexOneBatchWithCompletionHandler:]_block_invoke.88.cold.1
+ __63-[FPSpotlightIndexer reportDonationProgress:completionHandler:]_block_invoke.cold.1
+ __63-[FPSpotlightIndexer reportDonationProgress:completionHandler:]_block_invoke.cold.2
+ __70-[FPProviderDomain launchItemsPermissionsRepairWithCompletionHandler:]_block_invoke.cold.1
+ ___105-[FPItemManager _fetchURLForItemID:creatingPlaceholderIfMissing:synchronously:completionHandlerWithInfo:]_block_invoke
+ ___37-[FPListRemoteVersionsOperation main]_block_invoke_3
+ ___40-[FPItemManager hasEnumerateEntitlement]_block_invoke
+ ___63-[FPItemManager urlForItem:creatingPlaceholderIfMissing:error:]_block_invoke
+ ___63-[FPSpotlightIndexer reportDonationProgress:completionHandler:]_block_invoke
+ ___65-[FPItemManager urlForItemID:creatingPlaceholderIfMissing:error:]_block_invoke
+ ___70-[FPProviderDomain launchItemsPermissionsRepairWithCompletionHandler:]_block_invoke
+ ___FILEPROVIDER_BAD_NAMESPACE_POLICY__
+ ___block_descriptor_243_e8_32s40s48s56s64bs_e5_v8?0l
+ ___block_descriptor_40_e8_32s_e40_v16?0"FPService<FPXOperationService>"8l
+ ___block_descriptor_48_e8_32r40r_e30_v28?0"NSURL"8B16"NSError"20l
+ ___block_descriptor_48_e8_32s40s_e40_v32?0"FPItem"8"NSArray"16"NSError"24l
+ ___block_descriptor_56_e8_32s40r48r_e30_v28?0"NSURL"8B16"NSError"20l
+ ___block_descriptor_56_e8_32s40s48bs_e20_v24?0Q8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s56s64s_e109_v48?0"<FPXOperationService>"8"NSXPCListenerEndpoint"16"<FPDLifetimeServicing>"24"NSString"32"NSError"40l
+ ___fpfs_supports_items_permissions_repair_block_invoke
+ ___fpfs_supports_namespace_policy_block_invoke
+ __block_literal_global.254
+ __block_literal_global.264
+ __block_literal_global.303
+ __block_literal_global.326
+ __block_literal_global.437
+ __block_literal_global.446
+ __block_literal_global.48
+ __block_literal_global.508
+ __block_literal_global.590
+ __block_literal_global.592
+ _dyld_image_header_containing_address
+ _fpfs_remove_sharing_xattrs
+ _fpfs_supports_items_permissions_repair
+ _fpfs_supports_namespace_policy
+ _kFileProviderLaunchItemsPermissionsRepairEntitlement
+ _objc_msgSend$_fetchURLForItemID:creatingPlaceholderIfMissing:synchronously:completionHandlerWithInfo:
+ _objc_msgSend$checkDomainsCanBeStored:onVolumeAtURL:unsupportedReason:error:
+ _objc_msgSend$copyfileFlagsForSourceMode:sourceDevID:targetDevID:rootDevID:replacePlaceholder:
+ _objc_msgSend$effectiveNamespacePolicy
+ _objc_msgSend$fp_URLWithoutNoFollow
+ _objc_msgSend$fp_isPermissionError
+ _objc_msgSend$fp_lastErrorOfCompletionHandler
+ _objc_msgSend$hasEnumerateEntitlement
+ _objc_msgSend$inheritedNamespacePolicy
+ _objc_msgSend$initWithDictionary:desiredSizeToScale:itemManager:operationServicer:
+ _objc_msgSend$initWithItem:versions:desiredSize:screenScale:itemManager:operationServicer:
+ _objc_msgSend$launchItemsPermissionsRepairInDomain:completionHandler:
+ _objc_msgSend$namespacePolicy
+ _objc_msgSend$reportDonationProgress:completionHandler:
+ _objc_msgSend$sendTelemetryWithCompletionHandler:
+ _objc_msgSend$setEffectiveNamespacePolicy:
+ _objc_msgSend$setInheritedNamespacePolicy:
+ _objc_msgSend$setNamespacePolicy:
+ _objc_msgSend$startAccessingOperationServiceForItemAtURL:handler:
+ _objc_msgSend$thumbnailsFetchOperationForItem:withVersions:withSize:scale:operationServicer:
+ _objc_msgSend$urlForItem:creatingPlaceholderIfMissing:error:
+ _objc_msgSend$urlForItemID:creatingPlaceholderIfMissing:error:
+ _xfield_identity_encode
+ fpfs_remove_sharing_xattrs.cold.1
+ fpfs_remove_sharing_xattrs.cold.2
+ fpfs_remove_sharing_xattrs.cold.3
+ fpfs_remove_sharing_xattrs.cold.4
+ fpfs_supports_items_permissions_repair.cold.1
+ fpfs_supports_items_permissions_repair.feature_enabled
+ fpfs_supports_items_permissions_repair.once_token
+ fpfs_supports_namespace_policy.cold.1
+ fpfs_supports_namespace_policy.feature_enabled
+ fpfs_supports_namespace_policy.once_token
+ hasEnumerateEntitlement.isEntitled
+ hasEnumerateEntitlement.onceToken
+ xfield_identity_encode.cold.1
- -[FPFetchRegularItemThumbnailsOperation initWithDictionary:desiredSizeToScale:itemManager:]
- FPIgnoresForcedKeyChecks.areForcedKeysIgnored
- FPIgnoresForcedKeyChecks.cold.1
- FPIgnoresForcedKeyChecks.onceToken
- GCC_except_table329
- GCC_except_table336
- GCC_except_table348
- GCC_except_table355
- GCC_except_table357
- GCC_except_table362
- GCC_except_table364
- GCC_except_table370
- GCC_except_table378
- GCC_except_table380
- GCC_except_table384
- GCC_except_table388
- GCC_except_table390
- GCC_except_table393
- GCC_except_table395
- GCC_except_table399
- GCC_except_table405
- GCC_except_table412
- GCC_except_table414
- GCC_except_table421
- GCC_except_table426
- GCC_except_table429
- GCC_except_table448
- GCC_except_table450
- GCC_except_table452
- GCC_except_table464
- GCC_except_table467
- GCC_except_table471
- GCC_except_table53
- GCC_except_table85
- _FPIgnoresForcedKeyChecks
- __100-[FPSpotlightIndexer _indexOneBatchFromAnchor:toAnchor:updatedItems:deletedItems:completionHandler:]_block_invoke.96
- __100-[FPSpotlightIndexer _indexOneBatchFromAnchor:toAnchor:updatedItems:deletedItems:completionHandler:]_block_invoke.96.cold.1
- __129-[NSURL(CopyFile) fp_copyToURL:queue:precomputedItemSize:replacePlaceholder:shouldCopyAppleDouble:ignoreVFSSkipMtime:completion:]_block_invoke.cold.1
- __27-[FPSpotlightIndexer pause]_block_invoke.107
- __30-[FPItem descriptionForFPCTL:]_block_invoke.1124
- __34-[FPFetchThumbnailsOperation main]_block_invoke.124
- __34-[FPSpotlightIndexer dumpStateTo:]_block_invoke.121
- __37-[FPListRemoteVersionsOperation main]_block_invoke.15
- __37-[FPListRemoteVersionsOperation main]_block_invoke.8
- __44-[FPItemManager servicesForItemAtURL:error:]_block_invoke.268
- __53-[FPProviderDomain domainStateWithCompletionHandler:]_block_invoke.355
- __58-[FPSpotlightIndexer _indexOneBatchWithCompletionHandler:]_block_invoke.84
- __58-[FPSpotlightIndexer _indexOneBatchWithCompletionHandler:]_block_invoke.87
- __58-[FPSpotlightIndexer _indexOneBatchWithCompletionHandler:]_block_invoke.87.cold.1
- ___91-[FPItemManager _fetchURLForItemID:creatingPlaceholderIfMissing:completionHandlerWithInfo:]_block_invoke
- ___FPIgnoresForcedKeyChecks_block_invoke
- ____fpfs_evict_legacy_block_invoke
- ___block_descriptor_243_e8_32s40s48s56s64bs72r_e5_v8?0l
- ___block_descriptor_32_e36_i28?0i8^{dirent=QQSSC[1024c]}12r*20l
- ___block_descriptor_40_e8_32s_e40_v32?0"FPItem"8"NSArray"16"NSError"24l
- ___block_descriptor_48_e34_i16?0^{fpfs_item_handle=QQII*iI}8l
- ___block_descriptor_48_e8_32s40bs_e20_v24?0Q8"NSError"16l
- ___copy_helper_block_e8_32s40s48s56s64b72r
- ___fpfs_evict_legacy_block_invoke.34
- __block_literal_global.125
- __block_literal_global.260
- __block_literal_global.301
- __block_literal_global.324
- __block_literal_global.432
- __block_literal_global.441
- __block_literal_global.503
- __block_literal_global.585
- __block_literal_global.587
- __block_literal_global.76
- __fpfs_remove_sharing_xattrs
- _fpfs_remove_sharing_xattrs.cold.1
- _fpfs_remove_sharing_xattrs.cold.2
- _fpfs_remove_sharing_xattrs.cold.3
- _fpfs_remove_sharing_xattrs.cold.4
- _fset_dataless_cmpfs_xattr.cold.1
- _fset_dataless_cmpfs_xattr_only.cold.1
- _objc_msgSend$initWithDictionary:desiredSizeToScale:itemManager:
- _objc_msgSend$thumbnailsFetchOperationForItem:withVersions:withSize:scale:
- _objc_retainAutoreleaseReturnValue

```
