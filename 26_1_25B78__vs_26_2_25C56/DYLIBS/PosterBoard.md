## PosterBoard

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterBoard.framework/Versions/A/PosterBoard`

```diff

-304.1.3.400.0
-  __TEXT.__text: 0x13d314
-  __TEXT.__auth_stubs: 0x23c0
-  __TEXT.__objc_methlist: 0xa4a8
-  __TEXT.__const: 0x1dc4
-  __TEXT.__gcc_except_tab: 0x44f8
-  __TEXT.__cstring: 0x112eb
-  __TEXT.__oslogstring: 0x111f2
+304.2.6.0.0
+  __TEXT.__text: 0x140848
+  __TEXT.__auth_stubs: 0x23b0
+  __TEXT.__objc_methlist: 0xa5d8
+  __TEXT.__const: 0x1de4
+  __TEXT.__gcc_except_tab: 0x469c
+  __TEXT.__cstring: 0x1170b
+  __TEXT.__oslogstring: 0x11962
   __TEXT.__dlopen_cstrs: 0x150
   __TEXT.__ustring: 0xe
   __TEXT.__swift5_typeref: 0x15be

   __TEXT.__swift5_types: 0xec
   __TEXT.__swift5_capture: 0x7e4
   __TEXT.__swift5_protos: 0x38
-  __TEXT.__unwind_info: 0x3e38
+  __TEXT.__unwind_info: 0x3ec0
   __TEXT.__eh_frame: 0x380
-  __TEXT.__objc_classname: 0x1bc3
-  __TEXT.__objc_methname: 0x23392
-  __TEXT.__objc_methtype: 0x6cdd
-  __TEXT.__objc_stubs: 0x15de0
-  __DATA_CONST.__got: 0x11a0
-  __DATA_CONST.__const: 0x4208
+  __TEXT.__objc_classname: 0x1bf2
+  __TEXT.__objc_methname: 0x237b3
+  __TEXT.__objc_methtype: 0x6cf6
+  __TEXT.__objc_stubs: 0x160e0
+  __DATA_CONST.__got: 0x11d8
+  __DATA_CONST.__const: 0x4318
   __DATA_CONST.__objc_classlist: 0x528
   __DATA_CONST.__objc_catlist: 0xb0
-  __DATA_CONST.__objc_protolist: 0x3f0
+  __DATA_CONST.__objc_protolist: 0x400
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6e80
+  __DATA_CONST.__objc_selrefs: 0x6f48
   __DATA_CONST.__objc_protorefs: 0x158
   __DATA_CONST.__objc_superrefs: 0x2f8
   __DATA_CONST.__objc_arraydata: 0x180
-  __AUTH_CONST.__auth_got: 0x11f0
+  __AUTH_CONST.__auth_got: 0x11e8
   __AUTH_CONST.__auth_ptr: 0x470
-  __AUTH_CONST.__const: 0x33d8
-  __AUTH_CONST.__cfstring: 0x9620
-  __AUTH_CONST.__objc_const: 0x22880
+  __AUTH_CONST.__const: 0x3458
+  __AUTH_CONST.__cfstring: 0x9940
+  __AUTH_CONST.__objc_const: 0x233d0
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_dictobj: 0x140
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x1960
   __AUTH.__data: 0x3f0
-  __DATA.__objc_ivar: 0xca8
-  __DATA.__data: 0x2ee0
+  __DATA.__objc_ivar: 0xcac
+  __DATA.__data: 0x2fa0
   __DATA.__bss: 0x630
   __DATA.__common: 0x48
   __DATA_DIRTY.__objc_data: 0x4570
   __DATA_DIRTY.__data: 0x8c0
-  __DATA_DIRTY.__bss: 0xc80
+  __DATA_DIRTY.__bss: 0xc60
   __DATA_DIRTY.__common: 0x28
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: C519E4D0-DCB7-312E-8847-14FC6C471DA3
-  Functions: 5648
-  Symbols:   12609
+  UUID: A94F872A-425B-3E96-8584-B5CA228BB8A3
+  Functions: 5692
+  Symbols:   12739
   CStrings:  0
 
Symbols:
+ +[NSUserDefaults(PBFUtilities) pbf_completedPosterBundleIdentifierMigrations]
+ +[NSUserDefaults(PBFUtilities) pbf_setCompletedPosterBundleIdentifierMigrations:]
+ -[LSPropertyList(PBFAdditions) pbf_hasPosterBundleIdentifierMigrationMetadata]
+ -[LSPropertyList(PBFAdditions) pbf_oldBundleIdentifiersForPosterMigration]
+ -[PBFGalleryConfiguration _createPosterPreviewForItem:section:posterDescriptorLookupInfo:]
+ -[PBFGalleryConfiguration _createPosterPreviewForItem:section:posterDescriptorLookupInfo:].cold.1
+ -[PBFGalleryConfiguration enumeratePosterPreviews:]
+ -[PBFGalleryConfiguration itemForUniqueIdentifier:]
+ -[PBFGalleryConfiguration posterPreviewsForSectionWithIdentifier:]
+ -[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrationWithRequests:error:]
+ -[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrations:extensionContainerURL:baseURL:currVersion:error:]
+ -[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrations:extensionContainerURL:baseURL:currVersion:error:].cold.1
+ -[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrations:extensionContainerURL:baseURL:currVersion:error:].cold.2
+ -[PBFPosterExtensionDataStoreMigrator performPosterBundleIdentifierMigrationIfNeeded:]
+ -[PBFPosterExtensionDataStoreXPCServiceGlue server:fetchLockScreenHomeScreenColorConfigurations:]
+ -[PBFPosterGalleryAssetHelper _enumerateObservers:]
+ -[PBFPosterGalleryAssetHelper _enumerateObserversRespondingToSelector:enumerator:]
+ -[PBFPosterGalleryAssetHelper _notifyObserversDidUpdateAssetsForPosterPreviews:]
+ -[PBFPosterGalleryAssetHelper addObserver:]
+ -[PBFPosterGalleryAssetHelper removeObserver:]
+ -[PBFPosterGalleryDataProvider itemForUniqueIdentifier:]
+ -[PBFPosterGalleryDataProvider itemForUniqueIdentifier]
+ -[PBFPosterGalleryDataProvider items]
+ -[PBFPosterGalleryDataProvider posterPreviewForUniqueIdentifier:]
+ -[PBFPosterGalleryDataProvider posterPreviewsForSectionWithIdentifier:]
+ -[PBFPosterGalleryDataProvider setItemForUniqueIdentifier:]
+ -[_PBFGalleryCollectionViewController _buildSnapshotFromDataProvider:]
+ -[_PBFPosterExtensionDataStoreSQLiteDatabaseImpl renameBundleProvider:toBundleProvider:error:]
+ -[_PBFPosterExtensionDataStoreSQLiteDatabaseImpl renameBundleProvider:toBundleProvider:error:].cold.1
+ -[_PBFPosterExtensionDataStoreSQLiteDatabaseImpl renameBundleProvider:toBundleProvider:error:].cold.2
+ GCC_except_table101
+ GCC_except_table110
+ GCC_except_table126
+ GCC_except_table127
+ GCC_except_table138
+ GCC_except_table140
+ GCC_except_table150
+ GCC_except_table151
+ GCC_except_table152
+ GCC_except_table25
+ GCC_except_table310
+ GCC_except_table317
+ GCC_except_table319
+ GCC_except_table338
+ GCC_except_table349
+ GCC_except_table371
+ GCC_except_table385
+ GCC_except_table400
+ GCC_except_table455
+ GCC_except_table46
+ GCC_except_table476
+ GCC_except_table512
+ GCC_except_table513
+ GCC_except_table516
+ GCC_except_table94
+ OBJC_IVAR_$_PBFPosterGalleryAssetHelper._observers
+ OBJC_IVAR_$_PBFPosterGalleryDataProvider._itemForUniqueIdentifier
+ _OBJC_CLASS_$_PRSPosterIconConfiguration
+ _PBFPosterBundleIdentifierMigrationCompletedKey
+ _PRIconUserInterfaceStyleTypeAccent
+ _PRIconUserInterfaceStyleTypeClear
+ _PRIconUserInterfaceStyleTypeColor
+ _PRIconUserInterfaceStyleTypeDark
+ _PRIconUserInterfaceStyleTypeLight
+ _PRIconUserInterfaceStyleVariantDark
+ _PRIconUserInterfaceStyleVariantLight
+ __122-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrations:extensionContainerURL:baseURL:currVersion:error:]_block_invoke.74
+ __122-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrations:extensionContainerURL:baseURL:currVersion:error:]_block_invoke.74.cold.1
+ __122-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrations:extensionContainerURL:baseURL:currVersion:error:]_block_invoke.cold.1
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.103
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.109
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.111
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.112
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.112.cold.1
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.97
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.97.cold.1
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.97.cold.2
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.97.cold.3
+ __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.97.cold.4
+ __86-[PBFPosterExtensionDataStoreMigrator performPosterBundleIdentifierMigrationIfNeeded:]_block_invoke.cold.1
+ __91-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrationWithRequests:error:]_block_invoke.cold.1
+ __91-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrationWithRequests:error:]_block_invoke.cold.2
+ __91-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrationWithRequests:error:]_block_invoke.cold.3
+ __91-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrationWithRequests:error:]_block_invoke.cold.4
+ __91-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrationWithRequests:error:]_block_invoke.cold.5
+ __91-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrationWithRequests:error:]_block_invoke.cold.6
+ __OBJC_$_PROP_LIST_PBFPreview
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_PBFPosterGalleryAssetHelperObserver
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_PBFPosterGalleryAssetHelperObserver
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_PBFPreview
+ __OBJC_$_PROTOCOL_METHOD_TYPES_PBFPosterGalleryAssetHelperObserver
+ __OBJC_$_PROTOCOL_METHOD_TYPES_PBFPreview
+ __OBJC_$_PROTOCOL_REFS_PBFPosterGalleryAssetHelperObserver
+ __OBJC_$_PROTOCOL_REFS_PBFPreview
+ __OBJC_LABEL_PROTOCOL_$_PBFPosterGalleryAssetHelperObserver
+ __OBJC_LABEL_PROTOCOL_$_PBFPreview
+ __OBJC_PROTOCOL_$_PBFPosterGalleryAssetHelperObserver
+ __OBJC_PROTOCOL_$_PBFPreview
+ __PBFExtensionStoreCoordinatorForURLAndBundleIdentifier
+ ___110-[PBFPosterGalleryAssetHelper _receiveUpdatedAssetForPosterPreview:snapshotContext:snapshotBundle:fetchError:]_block_invoke
+ ___122-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrations:extensionContainerURL:baseURL:currVersion:error:]_block_invoke
+ ___37-[PBFPosterGalleryDataProvider items]_block_invoke
+ ___51-[PBFGalleryConfiguration enumeratePosterPreviews:]_block_invoke
+ ___51-[PBFGalleryConfiguration enumeratePosterPreviews:]_block_invoke_2
+ ___60-[PBFGalleryConfiguration posterSnapshotRequestsForContext:]_block_invoke_2
+ ___64-[PBFPosterGalleryAssetHelper _setupLiveDisplayStyleForPreview:]_block_invoke
+ ___66-[PBFGalleryConfiguration posterPreviewsForSectionWithIdentifier:]_block_invoke
+ ___71-[PBFPosterGalleryDataProvider posterPreviewsForSectionWithIdentifier:]_block_invoke
+ ___74-[LSPropertyList(PBFAdditions) pbf_oldBundleIdentifiersForPosterMigration]_block_invoke
+ ___86-[PBFPosterExtensionDataStoreMigrator performPosterBundleIdentifierMigrationIfNeeded:]_block_invoke
+ ___90-[PBFGalleryConfiguration _createPosterPreviewForItem:section:posterDescriptorLookupInfo:]_block_invoke
+ ___90-[PBFGalleryConfiguration _createPosterPreviewForItem:section:posterDescriptorLookupInfo:]_block_invoke_2
+ ___91-[PBFPosterExtensionDataStoreMigrator _performBundleIdentifierMigrationWithRequests:error:]_block_invoke
+ ___97-[PBFPosterExtensionDataStoreXPCServiceGlue server:fetchLockScreenHomeScreenColorConfigurations:]_block_invoke
+ ___97-[PBFPosterExtensionDataStoreXPCServiceGlue server:fetchLockScreenHomeScreenColorConfigurations:]_block_invoke_2
+ ___97-[PBFPosterExtensionDataStoreXPCServiceGlue server:fetchLockScreenHomeScreenColorConfigurations:]_block_invoke_3
+ ___block_descriptor_32_e22_16?0"<PBFPreview>"8l
+ ___block_descriptor_32_e8_16?08l
+ ___block_descriptor_40_e8_32s_e29_v32?0"<PBFPreview>"8Q16^B24ls32l8
+ ___block_descriptor_40_e8_32s_e50_v32?0"NSObject<NSCopying>"8"<PBFPreview>"16^B24ls32l8
+ ___block_descriptor_40_e8_32s_e5_Q8?0ls32l8
+ ___block_descriptor_48_e8_32s40s_e44_v32?0"NSString"8"PFPosterExtension"16^B24ls32l8s40l8
+ ___block_descriptor_48_e8_32s40s_e47_v16?0"<PBFPosterGalleryAssetHelperObserver>"8ls32l8s40l8
+ ___block_descriptor_48_e8_32s40s_e50_v32?0"NSObject<NSCopying>"8"<PBFPreview>"16^B24ls32l8s40l8
+ ___block_descriptor_64_e8_32s40s48s56r_e34_v32?0"NSString"8"NSArray"16^B24ls32l8r56l8s40l8s48l8
+ ___block_descriptor_64_e8_32s40s48s56s_e90_B16?0"<PBFPosterExtensionDataStorageMutating><PBFPosterExtensionDataStorageRetrieving>"8ls32l8s40l8s48l8s56l8
+ __block_literal_global.128
+ __block_literal_global.134
+ __block_literal_global.253
+ __block_literal_global.270
+ __block_literal_global.275
+ __block_literal_global.292
+ __block_literal_global.344
+ __block_literal_global.386
+ __block_literal_global.389
+ __block_literal_global.417
+ __block_literal_global.438
+ __block_literal_global.94
+ __block_literal_global.96
+ _kPRPosterBundleIdentifierMigrationKey
+ _objc_msgSend$BSColor
+ _objc_msgSend$_buildSnapshotFromDataProvider:
+ _objc_msgSend$_createPosterPreviewForItem:section:posterDescriptorLookupInfo:
+ _objc_msgSend$_enumerateObservers:
+ _objc_msgSend$_notifyObserversDidUpdateAssetsForPosterPreviews:
+ _objc_msgSend$_performBundleIdentifierMigrationWithRequests:error:
+ _objc_msgSend$_performBundleIdentifierMigrations:extensionContainerURL:baseURL:currVersion:error:
+ _objc_msgSend$customizationConfiguration
+ _objc_msgSend$enumeratePosterPreviews:
+ _objc_msgSend$extensionsForIdentifier
+ _objc_msgSend$fileURLWithPathComponents:
+ _objc_msgSend$iconUserInterfaceStyleType
+ _objc_msgSend$iconUserInterfaceStyleVariant
+ _objc_msgSend$initWithPoster:type:variant:accentColor:
+ _objc_msgSend$initWithUniqueIdentifier:includeHeaderElements:includesComplications:levelSets:isUnlocked:renderingContent:renderingMode:previewContent:boundingShape:showingIdealizedTime:isIdle:
+ _objc_msgSend$itemForUniqueIdentifier
+ _objc_msgSend$itemForUniqueIdentifier:
+ _objc_msgSend$loadHomeScreenConfigurationWithError:
+ _objc_msgSend$luminanceAppliedColor
+ _objc_msgSend$pbf_completedPosterBundleIdentifierMigrations
+ _objc_msgSend$pbf_hasPosterBundleIdentifierMigrationMetadata
+ _objc_msgSend$pbf_oldBundleIdentifiersForPosterMigration
+ _objc_msgSend$pbf_setCompletedPosterBundleIdentifierMigrations:
+ _objc_msgSend$performPosterBundleIdentifierMigrationIfNeeded:
+ _objc_msgSend$pf_replaceURL:withURL:error:
+ _objc_msgSend$pf_unprotectedUserDefaults
+ _objc_msgSend$posterPreviewForUniqueIdentifier:
+ _objc_msgSend$posterPreviewsForSectionWithIdentifier:
+ _objc_msgSend$renameBundleProvider:toBundleProvider:error:
+ _objc_msgSend$setItemForUniqueIdentifier:
+ _objc_msgSend$tintColorStyle
- +[NSUserDefaults(PBFUtilities) pbf_unprotectedUserDefaults].cold.1
- -[PBFGalleryConfiguration enumeratePreviews:]
- -[PBFGalleryConfiguration previewForItem:section:].cold.1
- -[PBFPosterGalleryDataProvider buildSnapshot]
- -[PBFPosterGalleryDataProvider posterPreviewForPosterUniqueIdentifier]
- -[PBFPosterGalleryDataProvider previewForPreviewUniqueIdentifier:]
- -[PBFPosterGalleryDataProvider setPosterPreviewForPosterUniqueIdentifier:]
- GCC_except_table103
- GCC_except_table115
- GCC_except_table119
- GCC_except_table120
- GCC_except_table137
- GCC_except_table139
- GCC_except_table144
- GCC_except_table145
- GCC_except_table311
- GCC_except_table318
- GCC_except_table320
- GCC_except_table339
- GCC_except_table350
- GCC_except_table372
- GCC_except_table386
- GCC_except_table401
- GCC_except_table459
- GCC_except_table479
- GCC_except_table514
- GCC_except_table517
- GCC_except_table518
- OBJC_IVAR_$_PBFPosterGalleryDataProvider._posterPreviewForPosterUniqueIdentifier
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.44
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.44.cold.1
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.44.cold.2
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.44.cold.3
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.44.cold.4
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.50
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.57
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.59
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.60
- __123+[PBFPosterExtensionDataStoreMigrator migrateDataStoreAtBaseURL:fromVersion:toVersion:cleanupAfterMigrationSucceeds:error:]_block_invoke.60.cold.1
- __69-[PBFPosterExtensionDataStore _stateLock_initialRoleCoordinatorSetup]_block_invoke_2.cold.1
- __CFPreferencesSetFileProtectionClass
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_PBFPosterGalleryAssetHelperDelegate
- ___45-[PBFGalleryConfiguration enumeratePreviews:]_block_invoke
- ___45-[PBFGalleryConfiguration enumeratePreviews:]_block_invoke_2
- ___50-[PBFGalleryConfiguration previewForItem:section:]_block_invoke
- ___50-[PBFGalleryConfiguration previewForItem:section:]_block_invoke_2
- ___59+[NSUserDefaults(PBFUtilities) pbf_unprotectedUserDefaults]_block_invoke
- ___69-[PBFPosterExtensionDataStore _stateLock_initialRoleCoordinatorSetup]_block_invoke_2
- ___block_descriptor_40_e8_32s_e35_v32?0"<PBFPosterPreview>"8Q16^B24ls32l8
- ___block_descriptor_40_e8_32s_e56_v32?0"NSObject<NSCopying>"8"<PBFPosterPreview>"16^B24ls32l8
- ___block_descriptor_48_e8_32s40s_e56_v32?0"NSObject<NSCopying>"8"<PBFPosterPreview>"16^B24ls32l8s40l8
- __block_literal_global.104
- __block_literal_global.110
- __block_literal_global.131
- __block_literal_global.205
- __block_literal_global.252
- __block_literal_global.257
- __block_literal_global.262
- __block_literal_global.279
- __block_literal_global.376
- __block_literal_global.379
- __block_literal_global.402
- __block_literal_global.41
- __block_literal_global.414
- __block_literal_global.435
- _kCFPreferencesCurrentHost
- _kCFPreferencesCurrentUser
- _objc_msgSend$buildSnapshot
- _objc_msgSend$enumeratePreviews:
- _objc_msgSend$initWithSuiteName:
- _objc_msgSend$initWithUniqueIdentifier:includeHeaderElements:includesComplications:levelSets:isUnlocked:renderingContent:renderingMode:previewContent:
- _objc_msgSend$posterPreviewForPosterUniqueIdentifier
- _objc_msgSend$previewForPreviewUniqueIdentifier:
- _objc_msgSend$setPosterPreviewForPosterUniqueIdentifier:
- pbf_unprotectedUserDefaults.onceToken
- pbf_unprotectedUserDefaults.unprotectedUserDefaults

```
