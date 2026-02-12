## PosterBoard

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterBoard.framework/Versions/A/PosterBoard`

```diff

-290.0.0.0.0
-  __TEXT.__text: 0x13a540
+304.1.3.400.0
+  __TEXT.__text: 0x13d314
   __TEXT.__auth_stubs: 0x23c0
-  __TEXT.__objc_methlist: 0xa4d8
-  __TEXT.__const: 0x1be4
-  __TEXT.__gcc_except_tab: 0x42f4
-  __TEXT.__cstring: 0x1106b
-  __TEXT.__oslogstring: 0x10b62
+  __TEXT.__objc_methlist: 0xa4a8
+  __TEXT.__const: 0x1dc4
+  __TEXT.__gcc_except_tab: 0x44f8
+  __TEXT.__cstring: 0x112eb
+  __TEXT.__oslogstring: 0x111f2
   __TEXT.__dlopen_cstrs: 0x150
   __TEXT.__ustring: 0xe
   __TEXT.__swift5_typeref: 0x15be

   __TEXT.__swift5_types: 0xec
   __TEXT.__swift5_capture: 0x7e4
   __TEXT.__swift5_protos: 0x38
-  __TEXT.__unwind_info: 0x3d60
-  __TEXT.__eh_frame: 0x378
+  __TEXT.__unwind_info: 0x3e38
+  __TEXT.__eh_frame: 0x380
   __TEXT.__objc_classname: 0x1bc3
-  __TEXT.__objc_methname: 0x2328a
-  __TEXT.__objc_methtype: 0x6d13
-  __TEXT.__objc_stubs: 0x15b60
-  __DATA_CONST.__got: 0x1180
-  __DATA_CONST.__const: 0x4188
+  __TEXT.__objc_methname: 0x23392
+  __TEXT.__objc_methtype: 0x6cdd
+  __TEXT.__objc_stubs: 0x15de0
+  __DATA_CONST.__got: 0x11a0
+  __DATA_CONST.__const: 0x4208
   __DATA_CONST.__objc_classlist: 0x528
   __DATA_CONST.__objc_catlist: 0xb0
   __DATA_CONST.__objc_protolist: 0x3f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6de8
+  __DATA_CONST.__objc_selrefs: 0x6e80
   __DATA_CONST.__objc_protorefs: 0x158
   __DATA_CONST.__objc_superrefs: 0x2f8
   __DATA_CONST.__objc_arraydata: 0x180
   __AUTH_CONST.__auth_got: 0x11f0
   __AUTH_CONST.__auth_ptr: 0x470
   __AUTH_CONST.__const: 0x33d8
-  __AUTH_CONST.__cfstring: 0x9460
-  __AUTH_CONST.__objc_const: 0x22960
+  __AUTH_CONST.__cfstring: 0x9620
+  __AUTH_CONST.__objc_const: 0x22880
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_dictobj: 0x140
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x1a00
+  __AUTH.__objc_data: 0x1960
   __AUTH.__data: 0x3f0
-  __DATA.__objc_ivar: 0xcb4
-  __DATA.__data: 0x2da8
-  __DATA.__bss: 0x620
+  __DATA.__objc_ivar: 0xca8
+  __DATA.__data: 0x2ee0
+  __DATA.__bss: 0x630
   __DATA.__common: 0x48
-  __DATA_DIRTY.__objc_data: 0x44d0
-  __DATA_DIRTY.__data: 0x9d8
+  __DATA_DIRTY.__objc_data: 0x4570
+  __DATA_DIRTY.__data: 0x8c0
   __DATA_DIRTY.__bss: 0xc80
   __DATA_DIRTY.__common: 0x28
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 65A8A272-F721-3BC7-85A5-93B79F17CF23
-  Functions: 5624
-  Symbols:   12545
+  UUID: C519E4D0-DCB7-312E-8847-14FC6C471DA3
+  Functions: 5648
+  Symbols:   12609
   CStrings:  0
 
Symbols:
+ +[PBFGenericDisplayContext mainScreenDisplayContextsForKnownOrientationsAndUserInterfaceStyles:]
+ -[NSURL(PBFAdditions) pbf_isLegacyPosterSnapshot]
+ -[NSURL(PBFAdditions) pbf_isSnapshotBundle]
+ -[NSURL(PBFAdditions) pbf_isWithinScratchDirectory]
+ -[PBFPosterAssetViewController _updateSnapshotBundleForDisplayContext]
+ -[PBFPosterAssetViewController setSnapshotBundle:forDisplayContext:]
+ -[PBFPosterExtensionDataStore _executeCleanupOfServerPosterIdentity:error:]
+ -[PBFPosterExtensionDataStore _executeCleanupOfServerPosterIdentity:error:].cold.1
+ -[PBFPosterExtensionDataStore _executeCleanupOfServerPosterIdentity:error:].cold.2
+ -[PBFPosterExtensionDataStore _executeCleanupOfServerPosterIdentity:error:].cold.3
+ -[PBFPosterExtensionDataStore _executeCleanupOfServerPosterIdentity:error:].cold.4
+ -[PBFPosterExtensionDataStore assertionManager:identityIsNowMarkedAsNOTInUse:].cold.1
+ -[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]
+ -[PBFPosterExtensionDataStore overnightUpdate:completion:]
+ -[PBFPosterExtensionDataStore prewarm:completion:]
+ -[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:displayContexts:completion:]
+ -[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:displayContexts:completion:].cold.1
+ -[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:displayContexts:completion:].cold.2
+ -[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:displayContexts:completion:].cold.3
+ -[PBFPosterExtensionDataStoreXPCServiceGlue _teardownDataStoreWithError:]
+ -[PBFPosterExtensionDataStoreXPCServiceGlue server:overnightUpdate:completion:]
+ -[PBFPosterExtensionDataStoreXPCServiceGlue server:prewarm:completion:]
+ -[PBFPosterModelStoreCoordinator description]
+ -[PBFPosterSnapshotCoordinator cacheFuture].cold.1
+ -[PBFPosterSnapshotCoordinator snapshotDestinationFutureForPath:clientAuditToken:]
+ -[PBFPosterSnapshotManager enqueueRequest:completion:]
+ -[PBFPosterSnapshotManager hasRequestsInFlightForIdentity:]
+ -[_PBFGalleryCollectionViewController _rotationAssertionStateDidChange:]
+ GCC_except_table111
+ GCC_except_table122
+ GCC_except_table132
+ GCC_except_table139
+ GCC_except_table164
+ GCC_except_table206
+ GCC_except_table311
+ GCC_except_table318
+ GCC_except_table320
+ GCC_except_table339
+ GCC_except_table350
+ GCC_except_table372
+ GCC_except_table38
+ GCC_except_table386
+ GCC_except_table401
+ GCC_except_table456
+ GCC_except_table457
+ GCC_except_table458
+ GCC_except_table459
+ GCC_except_table477
+ GCC_except_table478
+ GCC_except_table479
+ GCC_except_table514
+ GCC_except_table515
+ GCC_except_table517
+ GCC_except_table518
+ GCC_except_table63
+ GCC_except_table65
+ GCC_except_table72
+ GCC_except_table73
+ GCC_except_table75
+ GCC_except_table81
+ GCC_except_table83
+ GCC_except_table87
+ GCC_except_table99
+ OBJC_IVAR_$_PBFPosterAssetViewController._snapshotBundleForDisplayContext
+ OBJC_IVAR_$_PBFPosterSnapshotCoordinator._lock_cacheFuture
+ OBJC_IVAR_$_PBFPosterSnapshotCoordinator._lock_cachedHasCleanedUp
+ OBJC_IVAR_$_PBFPosterSnapshotCoordinator._snapshotBundleLRUCache
+ OBJC_IVAR_$__PBFGalleryCollectionViewController._rotationAssertion
+ PBFLogComplicationSnapshotter.__logObj
+ PBFLogComplicationSnapshotter.cold.1
+ PBFLogComplicationSnapshotter.onceToken
+ _CASupportsFeature
+ _OBJC_$_PROP_LIST_PBFPosterSnapshotContext.272
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_CLASS_$_PFLRUCache
+ _OBJC_CLASS_$_PFTCancellationToken
+ _PBFLogComplicationSnapshotter
+ _PBF_RDAR_159393603
+ _UIApplicationDidReceiveMemoryWarningNotification
+ __101-[PBFPosterExtensionDataStore _stateLock_pushPosterDescriptorsToProactiveForReason:force:completion:]_block_invoke.869
+ __101-[PBFPosterExtensionDataStore _stateLock_pushPosterDescriptorsToProactiveForReason:force:completion:]_block_invoke.875
+ __101-[PBFPosterExtensionDataStore _stateLock_pushPosterDescriptorsToProactiveForReason:force:completion:]_block_invoke_2.871
+ __103-[PBFPosterExtensionDataStore _stateLock_updateDataStoreForSwitcherConfiguration:options:reason:error:]_block_invoke.609
+ __103-[PBFPosterExtensionDataStore _stateLock_updateDataStoreForSwitcherConfiguration:options:reason:error:]_block_invoke.618
+ __110-[PBFPosterExtensionDataStore _stateLock_applyUpdatesAndIngestConfiguration:toPath:powerLogReason:completion:]_block_invoke.346
+ __110-[PBFPosterExtensionDataStore _stateLock_applyUpdatesAndIngestConfiguration:toPath:powerLogReason:completion:]_block_invoke.347
+ __111-[PBFPosterExtensionDataStore _stateLock_executeDataStoreUpdateWithChanges:diffs:options:reason:context:error:]_block_invoke.639
+ __112-[PBFPosterExtensionDataStoreXPCServiceGlue server:refreshPosterDescriptorsForExtension:sessionInfo:completion:]_block_invoke.328
+ __112-[PBFPosterExtensionDataStoreXPCServiceGlue server:refreshPosterDescriptorsForExtension:sessionInfo:completion:]_block_invoke.328.cold.1
+ __112-[PBFPosterExtensionDataStoreXPCServiceGlue server:refreshPosterDescriptorsForExtension:sessionInfo:completion:]_block_invoke.328.cold.2
+ __113-[PBFPosterExtensionDataStoreXPCServiceGlue _lock_performNecessaryMigrationsForDataStoreAtURL:shouldForce:error:]_block_invoke.207
+ __116-[PBFGalleryController _stateLock_enqueueGalleryConfigurationUpdateWithOptions:powerLogReason:sessionId:completion:]_block_invoke.196
+ __116-[PBFGalleryController _stateLock_enqueueGalleryConfigurationUpdateWithOptions:powerLogReason:sessionId:completion:]_block_invoke_2.199
+ __116-[PBFGalleryController _stateLock_enqueueGalleryConfigurationUpdateWithOptions:powerLogReason:sessionId:completion:]_block_invoke_2.199.cold.1
+ __122-[PBFPosterExtensionDataStore _stateLock_updateDescriptorsFromStaticDescriptorsForExtensionBundleIdentifier:reason:error:]_block_invoke.803
+ __123-[PBFPosterExtensionDataStore _stateLock_deletePosterDescriptorsForExtensionBundleIdentifier:waitForPushToProactive:error:]_block_invoke.851
+ __126-[PBFPosterExtensionDataStore _stateLock_enqueueRefreshPosterConfigurationMatchingUUID:sessionInfo:powerLogReason:completion:]_block_invoke.561
+ __126-[PBFPosterExtensionDataStore _stateLock_enqueueRefreshPosterConfigurationMatchingUUID:sessionInfo:powerLogReason:completion:]_block_invoke_2.562
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.751
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.758
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.763
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.775
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.777
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_2.766
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_2.776
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_2.779
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_3.783
+ __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_4.787
+ __140-[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.190
+ __140-[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.202
+ __140-[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.202.cold.1
+ __140-[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.205
+ __140-[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.205.cold.1
+ __140-[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.205.cold.2
+ __140-[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.205.cold.3
+ __140-[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.210
+ __155-[PBFPosterExtensionDataStore _stateLock_prepareReloadConfigurationOperationForExtension:path:locationInUse:sessionInfo:powerLogReason:assetUpdater:error:]_block_invoke.552
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.929
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.930
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.937
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.938
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.938.cold.1
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.942
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.951
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.961
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_2.947
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_2.952
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_2.963
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_3.948
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_3.956
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_3.964
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_4.957
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_4.968
+ __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_5.969
+ __159-[PBFPosterExtensionDataStore _stateLock_updateGalleryWithSuggestedLayout:descriptorsByExtensionBundleIdentifier:staticDescriptorsByExtensionBundleIdentifier:]_block_invoke.881
+ __159-[PBFPosterExtensionDataStore _stateLock_updateGalleryWithSuggestedLayout:descriptorsByExtensionBundleIdentifier:staticDescriptorsByExtensionBundleIdentifier:]_block_invoke.883
+ __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.831
+ __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.831.cold.1
+ __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.834
+ __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.841
+ __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.842
+ __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.844
+ __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke_2.843
+ __43-[PBFPosterSnapshotCoordinator cacheFuture]_block_invoke.cold.1
+ __52-[PBFPosterGalleryPreviewViewController viewDidLoad]_block_invoke.37
+ __54-[PBFPosterSnapshotManager _lock_kickoffNextOperation]_block_invoke.150
+ __54-[PBFPosterSnapshotManager _lock_kickoffNextOperation]_block_invoke_2.152
+ __54-[PBFPosterSnapshotManager _lock_kickoffNextOperation]_block_invoke_3.154
+ __54-[PBFPosterSnapshotManager _lock_kickoffNextOperation]_block_invoke_3.cold.1
+ __54-[PBFPosterSnapshotManager _lock_kickoffNextOperation]_block_invoke_3.cold.2
+ __54-[PBFPosterSnapshotManager _lock_kickoffNextOperation]_block_invoke_3.cold.3
+ __62-[PBFDataFreshnessState dumpFreshnessStateToLogCategory:type:]_block_invoke.71
+ __69-[PBFPosterExtensionDataStore _stateLock_initialRoleCoordinatorSetup]_block_invoke_2.cold.1
+ __75-[PBFPosterExtensionDataStore _executeCleanupOfServerPosterIdentity:error:]_block_invoke.924
+ __76-[PBFPosterExtensionDataStore _stateLock_processEvents:roles:context:error:]_block_invoke.659
+ __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke.280
+ __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke.303
+ __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke.313
+ __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke_2.307
+ __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke_2.314
+ __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke_3.312
+ __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke_3.312.cold.1
+ __Block_byref_object_copy_.278
+ __Block_byref_object_copy_.832
+ __Block_byref_object_dispose_.279
+ __Block_byref_object_dispose_.833
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_PUIPosterSnapshotDestinationProviding
+ __OBJC_$_PROTOCOL_REFS_PUIPosterSnapshotDestinationProviding
+ ___112-[PBFPosterExtensionDataStoreXPCServiceGlue server:refreshPosterDescriptorsForExtension:sessionInfo:completion:]_block_invoke_2
+ ___126-[PBFPosterExtensionDataStore _stateLock_enqueueRefreshPosterConfigurationMatchingUUID:sessionInfo:powerLogReason:completion:]_block_invoke_6
+ ___137-[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:displayContexts:completion:]_block_invoke
+ ___137-[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:displayContexts:completion:]_block_invoke_2
+ ___137-[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:displayContexts:completion:]_block_invoke_3
+ ___140-[PBFPosterExtensionDataStore executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke
+ ___39-[PBFDataFreshnessState dataComponents]_block_invoke
+ ___54-[PBFPosterSnapshotManager enqueueRequest:completion:]_block_invoke
+ ___54-[PBFPosterSnapshotManager enqueueRequest:completion:]_block_invoke_2
+ ___57-[PBFPosterSnapshotCoordinator snapshotBundleForContext:]_block_invoke_2
+ ___57-[PBFPosterSnapshotCoordinator snapshotBundleForContext:]_block_invoke_3
+ ___61-[_PBFGalleryCollectionViewController noteEditingWillDismiss]_block_invoke
+ ___68-[_PBFGalleryCollectionViewController initWithCollectionViewLayout:]_block_invoke
+ ___68-[_PBFGalleryCollectionViewController initWithCollectionViewLayout:]_block_invoke_2
+ ___69-[PBFPosterExtensionDataStore _stateLock_initialRoleCoordinatorSetup]_block_invoke_2
+ ___72-[_PBFGalleryCollectionViewController _rotationAssertionStateDidChange:]_block_invoke
+ ___75-[PBFPosterExtensionDataStore _executeCleanupOfServerPosterIdentity:error:]_block_invoke
+ ___82-[PBFPosterSnapshotCoordinator snapshotDestinationFutureForPath:clientAuditToken:]_block_invoke
+ ___90-[_PBFGalleryCollectionViewController viewWillTransitionToSize:withTransitionCoordinator:]_block_invoke_4
+ ___96+[PBFGenericDisplayContext mainScreenDisplayContextsForKnownOrientationsAndUserInterfaceStyles:]_block_invoke
+ ___97-[PBFPosterSnapshotManager snapshotterDidInvalidateScene:didWaitForSceneInvalidation:forRequest:]_block_invoke
+ ___PBFLogComplicationSnapshotter_block_invoke
+ ___block_descriptor_40_e8_32bs_e34_v24?0"NSDictionary"8"NSError"16ls32l8
+ ___block_descriptor_40_e8_32s_e27_v24?0"NSSet"8"NSError"16ls32l8
+ ___block_descriptor_40_e8_32s_e5_q8?0ls32l8
+ ___block_descriptor_40_e8_32s_e90_B16?0"<PBFPosterExtensionDataStorageMutating><PBFPosterExtensionDataStorageRetrieving>"8ls32l8
+ ___block_descriptor_48_e8_32s40s_e12_v24?0Q8^B16ls32l8s40l8
+ ___block_descriptor_48_e8_32s40s_e41_v32?0"PBFGenericDisplayContext"8Q16^B24ls32l8s40l8
+ ___block_descriptor_48_e8_32s40s_e46_"<PFTFuture>"16?0"PUIPosterSnapshotBundle"8ls32l8s40l8
+ ___block_descriptor_56_e8_32s40s48s_e20_v24?08"NSError"16ls32l8s40l8s48l8
+ ___block_descriptor_57_e8_32s40s48bs_e29_v24?0"NSArray"8"NSError"16ls48l8s32l8s40l8
+ ___block_descriptor_57_e8_32s40s48s_e50_v24?0"PUIPosterSnapshotSQLiteCache"8"NSError"16ls32l8s40l8s48l8
+ ___block_descriptor_57_e8_32s40s48s_e56_v16?0"<UIViewControllerTransitionCoordinatorContext>"8ls32l8s40l8s48l8
+ ___block_descriptor_72_e8_32s40s48s56s64s_e48_v24?0"PUIPosterSnapshotterResult"8"NSError"16ls32l8s40l8s48l8s56l8s64l8
+ ___block_descriptor_88_e8_32s40s48s56s64s72s80bs_e40_v24?0"PFServerPosterPath"8"NSError"16ls32l8s80l8s40l8s48l8s56l8s64l8s72l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.105
+ __block_literal_global.140
+ __block_literal_global.146
+ __block_literal_global.155
+ __block_literal_global.156
+ __block_literal_global.179
+ __block_literal_global.181
+ __block_literal_global.206
+ __block_literal_global.266
+ __block_literal_global.317
+ __block_literal_global.319
+ __block_literal_global.332
+ __block_literal_global.350
+ __block_literal_global.376
+ __block_literal_global.379
+ __block_literal_global.384
+ __block_literal_global.414
+ __block_literal_global.435
+ __block_literal_global.447
+ __block_literal_global.455
+ __block_literal_global.468
+ __block_literal_global.488
+ __block_literal_global.606
+ __block_literal_global.608
+ __block_literal_global.611
+ __block_literal_global.642
+ __block_literal_global.669
+ __block_literal_global.671
+ __block_literal_global.70
+ __block_literal_global.73
+ __block_literal_global.734
+ __block_literal_global.739
+ __block_literal_global.750
+ __block_literal_global.760
+ __block_literal_global.765
+ __block_literal_global.864
+ __block_literal_global.880
+ __block_literal_global.892
+ __block_literal_global.933
+ _objc_msgSend$_executeCleanupOfServerPosterIdentity:error:
+ _objc_msgSend$_fromWindowOrientation
+ _objc_msgSend$_rotationAssertionStateDidChange:
+ _objc_msgSend$_updateSnapshotBundleForDisplayContext
+ _objc_msgSend$canonicalLocaleIdentifierFromString:
+ _objc_msgSend$connectedDisplays
+ _objc_msgSend$decimalDigitCharacterSet
+ _objc_msgSend$defaultTitleContentStyleForRole:
+ _objc_msgSend$executeUpdate:hostContext:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:
+ _objc_msgSend$hasRequestsInFlightForIdentity:
+ _objc_msgSend$hostContext
+ _objc_msgSend$indexSetWithIndex:
+ _objc_msgSend$initWithCapacity:
+ _objc_msgSend$invertedSet
+ _objc_msgSend$localizedFailureReason
+ _objc_msgSend$mainScreenDisplayContextsForKnownOrientationsAndUserInterfaceStyles:
+ _objc_msgSend$modalPresentationStyle
+ _objc_msgSend$orderedSetWithCapacity:
+ _objc_msgSend$overnightUpdate:completion:
+ _objc_msgSend$pbf_isLegacyPosterSnapshot
+ _objc_msgSend$pbf_isSnapshotBundle
+ _objc_msgSend$pbf_isWithinScratchDirectory
+ _objc_msgSend$prewarm:completion:
+ _objc_msgSend$primaryDisplayInfo
+ _objc_msgSend$rangeOfCharacterFromSet:
+ _objc_msgSend$rangeOfString:
+ _objc_msgSend$rangeOfString:options:range:
+ _objc_msgSend$reachableCacheFuture
+ _objc_msgSend$refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:displayContexts:completion:
+ _objc_msgSend$removePosterUUID:error:
+ _objc_msgSend$setSnapshotBundle:forDisplayContext:
+ _objc_msgSend$snapshotDefinitionIdentifier
+ _objc_msgSend$snapshotRequestForConfiguration:context:
+ _objc_msgSend$substringWithRange:
+ _objc_msgSend$tokenWithCancellationBlock:
- -[NSURL(PBFAdditions) pbf_isPosterSnapshot]
- -[PBFDataComponentObjectEntity initWithComponent:object:context:].cold.6
- -[PBFPosterAssetViewController _cancelSnapshotBundleRequests]
- -[PBFPosterAssetViewController _fireSnapshotBundleRequestForDisplayContext:]
- -[PBFPosterAssetViewController _updateSnapshotBundleRequestsForActiveDisplayContext]
- -[PBFPosterAssetViewController _updateSnapshotBundleRequestsForDisplayContexts]
- -[PBFPosterAssetViewController knownDisplayContexts]
- -[PBFPosterAssetViewController setKnownDisplayContexts:]
- -[PBFPosterAssetViewController setShouldPrefetch:]
- -[PBFPosterAssetViewController setSnapshotBundleDataSource:]
- -[PBFPosterAssetViewController shouldPrefetch]
- -[PBFPosterAssetViewController snapshotBundleDataSource]
- -[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]
- -[PBFPosterExtensionDataStore overnightUpdateWithCompletion:]
- -[PBFPosterExtensionDataStore prewarmWithCompletion:]
- -[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:completion:].cold.1
- -[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:completion:].cold.2
- -[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:completion:].cold.3
- -[PBFPosterExtensionDataStoreXPCServiceGlue server:overnightUpdateWithCompletion:]
- -[PBFPosterExtensionDataStoreXPCServiceGlue server:prewarmWithCompletion:]
- -[PBFPosterGalleryPreviewViewController cancelButtonLeadingAnchorConstraint]
- -[PBFPosterGalleryPreviewViewController cancelButtonTopAnchorConstraint]
- -[PBFPosterGalleryPreviewViewController setCancelButtonLeadingAnchorConstraint:]
- -[PBFPosterGalleryPreviewViewController setCancelButtonTopAnchorConstraint:]
- -[PBFPosterSnapshotCoordinator snapshotDestinationForPath:clientAuditToken:error:]
- -[PBFPosterSnapshotManager _loadReservationsForDefinitionForRequest:]
- -[PBFPosterSnapshotManager _loadReservationsForDefinitionForRequest:].cold.1
- GCC_except_table112
- GCC_except_table113
- GCC_except_table130
- GCC_except_table135
- GCC_except_table141
- GCC_except_table158
- GCC_except_table203
- GCC_except_table307
- GCC_except_table314
- GCC_except_table316
- GCC_except_table335
- GCC_except_table346
- GCC_except_table368
- GCC_except_table379
- GCC_except_table394
- GCC_except_table449
- GCC_except_table450
- GCC_except_table451
- GCC_except_table452
- GCC_except_table46
- GCC_except_table470
- GCC_except_table471
- GCC_except_table472
- GCC_except_table506
- GCC_except_table507
- GCC_except_table509
- GCC_except_table510
- GCC_except_table53
- GCC_except_table59
- GCC_except_table64
- GCC_except_table66
- GCC_except_table67
- GCC_except_table85
- OBJC_IVAR_$_PBFDataFreshnessState._dataComponents
- OBJC_IVAR_$_PBFPosterAssetViewController._knownDisplayContexts
- OBJC_IVAR_$_PBFPosterAssetViewController._shouldPrefetch
- OBJC_IVAR_$_PBFPosterAssetViewController._snapshotBundleDataSource
- OBJC_IVAR_$_PBFPosterAssetViewController._snapshotBundleFutureForDisplayContext
- OBJC_IVAR_$_PBFPosterGalleryPreviewViewController._cancelButtonLeadingAnchorConstraint
- OBJC_IVAR_$_PBFPosterGalleryPreviewViewController._cancelButtonTopAnchorConstraint
- OBJC_IVAR_$_PBFPosterModelStoreCoordinator._transientInternalInfoURL
- PBFDefaultUpdateIntervalForDataComponent.cold.1
- _CGRectContainsRect
- _OBJC_$_PROP_LIST_PBFPosterSnapshotContext.256
- _OUTLINED_FUNCTION_35
- __101-[PBFPosterExtensionDataStore _stateLock_pushPosterDescriptorsToProactiveForReason:force:completion:]_block_invoke.865
- __101-[PBFPosterExtensionDataStore _stateLock_pushPosterDescriptorsToProactiveForReason:force:completion:]_block_invoke.871
- __101-[PBFPosterExtensionDataStore _stateLock_pushPosterDescriptorsToProactiveForReason:force:completion:]_block_invoke_2.867
- __103-[PBFPosterExtensionDataStore _stateLock_updateDataStoreForSwitcherConfiguration:options:reason:error:]_block_invoke.605
- __103-[PBFPosterExtensionDataStore _stateLock_updateDataStoreForSwitcherConfiguration:options:reason:error:]_block_invoke.614
- __110-[PBFPosterExtensionDataStore _stateLock_applyUpdatesAndIngestConfiguration:toPath:powerLogReason:completion:]_block_invoke.343
- __110-[PBFPosterExtensionDataStore _stateLock_applyUpdatesAndIngestConfiguration:toPath:powerLogReason:completion:]_block_invoke.344
- __111-[PBFPosterExtensionDataStore _stateLock_executeDataStoreUpdateWithChanges:diffs:options:reason:context:error:]_block_invoke.635
- __113-[PBFPosterExtensionDataStoreXPCServiceGlue _lock_performNecessaryMigrationsForDataStoreAtURL:shouldForce:error:]_block_invoke.210
- __116-[PBFGalleryController _stateLock_enqueueGalleryConfigurationUpdateWithOptions:powerLogReason:sessionId:completion:]_block_invoke.193
- __116-[PBFGalleryController _stateLock_enqueueGalleryConfigurationUpdateWithOptions:powerLogReason:sessionId:completion:]_block_invoke_2.196
- __116-[PBFGalleryController _stateLock_enqueueGalleryConfigurationUpdateWithOptions:powerLogReason:sessionId:completion:]_block_invoke_2.196.cold.1
- __122-[PBFPosterExtensionDataStore _stateLock_updateDescriptorsFromStaticDescriptorsForExtensionBundleIdentifier:reason:error:]_block_invoke.799
- __123-[PBFPosterExtensionDataStore _stateLock_deletePosterDescriptorsForExtensionBundleIdentifier:waitForPushToProactive:error:]_block_invoke.847
- __126-[PBFPosterExtensionDataStore _stateLock_enqueueRefreshPosterConfigurationMatchingUUID:sessionInfo:powerLogReason:completion:]_block_invoke.556
- __126-[PBFPosterExtensionDataStore _stateLock_enqueueRefreshPosterConfigurationMatchingUUID:sessionInfo:powerLogReason:completion:]_block_invoke_2.557
- __128-[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.190
- __128-[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.202
- __128-[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.202.cold.1
- __128-[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.205
- __128-[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.205.cold.1
- __128-[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.205.cold.2
- __128-[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.205.cold.3
- __128-[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke.210
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.743
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.754
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.759
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.771
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke.773
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_2.762
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_2.772
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_2.775
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_3.779
- __133-[PBFPosterExtensionDataStore _stateLock_updateExtensions:refreshDescriptors:powerLogReason:galleryUpdateOptions:queuedUpOperations:]_block_invoke_4.783
- __155-[PBFPosterExtensionDataStore _stateLock_prepareReloadConfigurationOperationForExtension:path:locationInUse:sessionInfo:powerLogReason:assetUpdater:error:]_block_invoke.549
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.909
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.910
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.917
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.918
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.918.cold.1
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.922
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.931
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke.941
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_2.927
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_2.932
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_2.943
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_3.928
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_3.936
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_3.944
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_4.937
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_4.948
- __156-[PBFPosterExtensionDataStore buildPrewarmPlanWithIdentifier:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:prewarmDisplayContext:]_block_invoke_5.949
- __159-[PBFPosterExtensionDataStore _stateLock_updateGalleryWithSuggestedLayout:descriptorsByExtensionBundleIdentifier:staticDescriptorsByExtensionBundleIdentifier:]_block_invoke.877
- __159-[PBFPosterExtensionDataStore _stateLock_updateGalleryWithSuggestedLayout:descriptorsByExtensionBundleIdentifier:staticDescriptorsByExtensionBundleIdentifier:]_block_invoke.879
- __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.827
- __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.827.cold.1
- __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.830
- __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.837
- __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.838
- __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke.840
- __181-[PBFPosterExtensionDataStore _stateLock_enqueueReloadDescriptorsOperationForExtensionBundleIdentifier:reason:powerLogReason:postEnqueueGalleryUpdateOptions:sessionInfo:completion:]_block_invoke_2.839
- __43-[PBFPosterSnapshotCoordinator cacheFuture]_block_invoke.12
- __43-[PBFPosterSnapshotCoordinator cacheFuture]_block_invoke.7
- __43-[PBFPosterSnapshotCoordinator cacheFuture]_block_invoke.7.cold.1
- __52-[PBFPosterGalleryPreviewViewController viewDidLoad]_block_invoke.31
- __62-[PBFDataFreshnessState dumpFreshnessStateToLogCategory:type:]_block_invoke.70
- __76-[PBFPosterExtensionDataStore _stateLock_processEvents:roles:context:error:]_block_invoke.655
- __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke.300
- __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke.310
- __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke_2.304
- __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke_2.311
- __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke_3.309
- __91-[PBFPosterExtensionDataStore _stateLock_fetchPosterSnapshotsWithClientRequest:completion:]_block_invoke_3.309.cold.1
- __Block_byref_object_copy_.276
- __Block_byref_object_copy_.828
- __Block_byref_object_dispose_.277
- __Block_byref_object_dispose_.829
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_PUIPosterSnapshotDestinationProviding
- ___121-[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:completion:]_block_invoke
- ___121-[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:completion:]_block_invoke_2
- ___121-[PBFPosterExtensionDataStore refreshSnapshotForGalleryItemsMatchingDescriptorIdentifier:extensionIdentifier:completion:]_block_invoke_3
- ___128-[PBFPosterExtensionDataStore executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:]_block_invoke
- ___54-[PBFPosterSnapshotManager _lock_kickoffNextOperation]_block_invoke_4
- ___54-[PBFPosterSnapshotManager _lock_kickoffNextOperation]_block_invoke_5
- ___54-[PBFPosterSnapshotManager _lock_kickoffNextOperation]_block_invoke_6
- ___76-[PBFPosterAssetViewController _fireSnapshotBundleRequestForDisplayContext:]_block_invoke
- ___76-[PBFPosterAssetViewController _fireSnapshotBundleRequestForDisplayContext:]_block_invoke_2
- ___79-[PBFPosterAssetViewController _updateSnapshotBundleRequestsForDisplayContexts]_block_invoke
- ___84-[PBFPosterAssetViewController _updateSnapshotBundleRequestsForActiveDisplayContext]_block_invoke
- ___84-[PBFPosterAssetViewController _updateSnapshotBundleRequestsForActiveDisplayContext]_block_invoke_2
- ___block_descriptor_32_e51_"<PFTFuture>"16?0"PUIPosterSnapshotSQLiteCache"8l
- ___block_descriptor_40_e8_32bs_e29_v24?0"NSArray"8"NSError"16ls32l8
- ___block_descriptor_40_e8_32w_e45_v24?0"PUIPosterSnapshotBundle"8"NSError"16lw32l8
- ___block_descriptor_48_e8_32s40s_e20_v24?08"NSError"16ls32l8s40l8
- ___block_descriptor_48_e8_32s40w_e33_v16?0"PUIPosterSnapshotBundle"8lw40l8s32l8
- ___block_descriptor_56_e8_32s40s48s_e56_v16?0"<UIViewControllerTransitionCoordinatorContext>"8ls32l8s40l8s48l8
- ___block_descriptor_64_e8_32s40s48s56s_e48_v24?0"PUIPosterSnapshotterResult"8"NSError"16ls32l8s40l8s48l8s56l8
- ___block_descriptor_64_e8_32s40s48s56w_e30_"<PFTFuture>"16?0"NSError"8lw56l8s32l8s40l8s48l8
- ___block_descriptor_64_e8_32s40s48s56w_e31_"<PFTFuture>"16?0"NSNumber"8lw56l8s32l8s40l8s48l8
- ___block_descriptor_72_e8_32s40s48s56s64bs_e40_v24?0"PFServerPosterPath"8"NSError"16ls32l8s64l8s40l8s48l8s56l8
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.152
- __block_literal_global.159
- __block_literal_global.182
- __block_literal_global.184
- __block_literal_global.209
- __block_literal_global.265
- __block_literal_global.320
- __block_literal_global.322
- __block_literal_global.333
- __block_literal_global.347
- __block_literal_global.377
- __block_literal_global.380
- __block_literal_global.381
- __block_literal_global.412
- __block_literal_global.433
- __block_literal_global.441
- __block_literal_global.452
- __block_literal_global.465
- __block_literal_global.485
- __block_literal_global.602
- __block_literal_global.604
- __block_literal_global.607
- __block_literal_global.638
- __block_literal_global.663
- __block_literal_global.665
- __block_literal_global.72
- __block_literal_global.730
- __block_literal_global.735
- __block_literal_global.746
- __block_literal_global.756
- __block_literal_global.761
- __block_literal_global.860
- __block_literal_global.876
- __block_literal_global.888
- __block_literal_global.913
- _objc_msgSend$_cancelSnapshotBundleRequests
- _objc_msgSend$_fireSnapshotBundleRequestForDisplayContext:
- _objc_msgSend$_updateSnapshotBundleRequestsForActiveDisplayContext
- _objc_msgSend$_updateSnapshotBundleRequestsForDisplayContexts
- _objc_msgSend$addSuccessBlock:scheduler:
- _objc_msgSend$checkCacheIsReachableAsync
- _objc_msgSend$defaultSnapshotBundleDataSource
- _objc_msgSend$executeUpdate:refreshStrategy:galleryUpdateOptions:powerLogReason:cleanupOldResources:completion:
- _objc_msgSend$overnightUpdateWithCompletion:
- _objc_msgSend$pbf_isPosterSnapshot
- _objc_msgSend$prewarmWithCompletion:
- _objc_msgSend$setCancelButtonLeadingAnchorConstraint:
- _objc_msgSend$setCancelButtonTopAnchorConstraint:
- _objc_msgSend$setSnapshotBundleDataSource:
- _objc_msgSend$snapshotBundleDataSource

```
