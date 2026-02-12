## CoreData

> `/System/Library/Frameworks/CoreData.framework/Versions/A/CoreData`

```diff

-1518.0.0.0.0
-  __TEXT.__text: 0x30de38
-  __TEXT.__auth_stubs: 0x24e0
-  __TEXT.__objc_methlist: 0xfdc8
-  __TEXT.__const: 0x1580
-  __TEXT.__cstring: 0x38aa1
+1522.1.0.0.0
+  __TEXT.__text: 0x3106f4
+  __TEXT.__auth_stubs: 0x24f0
+  __TEXT.__objc_methlist: 0x10018
+  __TEXT.__const: 0x1630
+  __TEXT.__cstring: 0x390ba
   __TEXT.__constg_swiftt: 0x440
   __TEXT.__swift5_typeref: 0x526
   __TEXT.__swift5_builtin: 0x50

   __TEXT.__swift5_capture: 0x25c
   __TEXT.__swift_as_entry: 0xc
   __TEXT.__swift_as_ret: 0xc
-  __TEXT.__oslogstring: 0x32f6d
-  __TEXT.__gcc_except_tab: 0x1909c
-  __TEXT.__unwind_info: 0x6a10
+  __TEXT.__oslogstring: 0x3344d
+  __TEXT.__gcc_except_tab: 0x192fc
+  __TEXT.__unwind_info: 0x6ae0
   __TEXT.__eh_frame: 0x858
-  __TEXT.__objc_classname: 0x34cc
-  __TEXT.__objc_methname: 0x1b889
-  __TEXT.__objc_methtype: 0x46af
-  __TEXT.__objc_stubs: 0x13240
+  __TEXT.__objc_classname: 0x34fa
+  __TEXT.__objc_methname: 0x1c08b
+  __TEXT.__objc_methtype: 0x4744
+  __TEXT.__objc_stubs: 0x135e0
   __DATA_CONST.__got: 0x928
-  __DATA_CONST.__const: 0x1280
-  __DATA_CONST.__objc_classlist: 0xe60
+  __DATA_CONST.__const: 0x1290
+  __DATA_CONST.__objc_classlist: 0xe68
   __DATA_CONST.__objc_catlist: 0x70
-  __DATA_CONST.__objc_protolist: 0x110
+  __DATA_CONST.__objc_protolist: 0x118
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5ea8
+  __DATA_CONST.__objc_selrefs: 0x5fc0
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0xb90
+  __DATA_CONST.__objc_superrefs: 0xb98
   __DATA_CONST.__objc_arraydata: 0x71a8
-  __AUTH_CONST.__auth_got: 0x1280
+  __AUTH_CONST.__auth_got: 0x1288
   __AUTH_CONST.__auth_ptr: 0x2a0
-  __AUTH_CONST.__const: 0x5030
-  __AUTH_CONST.__cfstring: 0x1ee60
-  __AUTH_CONST.__objc_const: 0x24500
+  __AUTH_CONST.__const: 0x51b0
+  __AUTH_CONST.__cfstring: 0x1f140
+  __AUTH_CONST.__objc_const: 0x247c0
   __AUTH_CONST.__objc_dictobj: 0x20d0
   __AUTH_CONST.__objc_arrayobj: 0x79b0
   __AUTH_CONST.__objc_intobj: 0x510
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x2bb8
   __AUTH.__data: 0x150
-  __DATA.__objc_ivar: 0x1740
-  __DATA.__data: 0x1060
-  __DATA.__bss: 0xe18
+  __DATA.__objc_ivar: 0x1760
+  __DATA.__data: 0x10d0
+  __DATA.__bss: 0xe10
   __DATA.__common: 0x460
   __DATA_DIRTY.__objc_ivar: 0x55c
-  __DATA_DIRTY.__objc_data: 0x6560
-  __DATA_DIRTY.__data: 0xf8
+  __DATA_DIRTY.__objc_data: 0x65b0
+  __DATA_DIRTY.__data: 0xe8
   __DATA_DIRTY.__common: 0x160
-  __DATA_DIRTY.__bss: 0x694
+  __DATA_DIRTY.__bss: 0x69c
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 6E612EEC-8306-3BA1-B32E-A9712524DAD7
-  Functions: 8110
-  Symbols:   18454
+  UUID: 3D2191A3-25E2-3105-84B9-840BC6F195A0
+  Functions: 8168
+  Symbols:   18595
   CStrings:  0
 
Symbols:
+ +[NSPersistentCloudKitContainerActivityVoucher qosClassForQualityOfService:]
+ +[NSPersistentCloudKitContainerActivityVoucher stringForQoSClass:]
+ +[PFCKAccountMonitor canEnableSyncWithAccountInfo:requireDeviceToDeviceEncryption:]
+ +[PFCKAccountMonitor shouldNotifyForChangeFromAccountInfo:toAccountInfo:requireDeviceToDeviceEncryption:]
+ -[NSCKImportPendingRelationship needsDeleteBool]
+ -[NSCKImportPendingRelationship setNeedsDeleteBool:]
+ -[NSCKMirroredRelationship isPendingBool]
+ -[NSCKMirroredRelationship isUploadedBool]
+ -[NSCKMirroredRelationship needsDeleteBool]
+ -[NSCKMirroredRelationship setIsPendingBool:]
+ -[NSCKMirroredRelationship setIsUploadedBool:]
+ -[NSCKMirroredRelationship setNeedsDeleteBool:]
+ -[NSCloudKitMirroringDelegate accountMonitorAccountChanged:]
+ -[NSCloudKitMirroringDelegate accountMonitor]
+ -[NSCloudKitMirroringDelegate qosClassForAccountMonitor:]
+ -[NSManagedObjectContext _youcreatedanNSManagedObjectContextOnthemainthreadandillegallypassedittoabackgroundthread]
+ -[NSPersistentStoreCoordinator _coordinator_no_idea_what_kind_of_request_that_was_supposed_to_be]
+ -[NSPersistentStoreCoordinator _coordinator_you_never_successfully_opened_the_database_cant_open:]
+ -[NSPersistentStoreCoordinator _coordinator_you_never_successfully_opened_the_database_corrupted:]
+ -[NSPersistentStoreCoordinator _coordinator_you_never_successfully_opened_the_database_device_locked:]
+ -[NSPersistentStoreCoordinator _coordinator_you_never_successfully_opened_the_database_disk_full:]
+ -[NSPersistentStoreCoordinator _coordinator_you_never_successfully_opened_the_database_io_error:]
+ -[NSPersistentStoreCoordinator _coordinator_you_never_successfully_opened_the_database_missing_directory:]
+ -[NSPersistentStoreCoordinator _coordinator_you_never_successfully_opened_the_database_no_permission:]
+ -[NSPersistentStoreCoordinator _coordinator_you_never_successfully_opened_the_database_schema_mismatch:]
+ -[NSPersistentStoreCoordinator _coordinator_you_never_successfully_opened_the_database_so_saving_back_to_it_is_kinda_hard:]
+ -[NSPersistentStoreCoordinator _introspectLastErrorAndThrow]
+ -[PFCKAccountMonitor .cxx_destruct]
+ -[PFCKAccountMonitor _assertContainer:]
+ -[PFCKAccountMonitor accountOrIdentityChanged:]
+ -[PFCKAccountMonitor beginMonitoringNotifications]
+ -[PFCKAccountMonitor clearEstablishedAccountInfoAndUserRecordID]
+ -[PFCKAccountMonitor container]
+ -[PFCKAccountMonitor currentAccountInfo]
+ -[PFCKAccountMonitor currentUserRecordID]
+ -[PFCKAccountMonitor dealloc]
+ -[PFCKAccountMonitor delegate]
+ -[PFCKAccountMonitor establishCurrentAccountInfoWithCompletionHandler:]
+ -[PFCKAccountMonitor establishCurrentUserRecordIDWithCompletionHandler:]
+ -[PFCKAccountMonitor initWithOptions:forStoreWithIdentifier:]
+ -[PFCKAccountMonitor observingNotifications]
+ -[PFCKAccountMonitor options]
+ -[PFCKAccountMonitor performBlockAtPreferredQoS:]
+ -[PFCKAccountMonitor registeredForAccountChangeNotifications]
+ -[PFCKAccountMonitor registeredForIdentityUpdateNotifications]
+ -[PFCKAccountMonitor setContainer:]
+ -[PFCKAccountMonitor setDelegate:]
+ -[PFCKAccountMonitor stopMonitoringNotifications]
+ -[PFCKAccountMonitor storeIdentifier]
+ -[PFCloudKitSetupAssistant accountMonitor]
+ -[PFCloudKitSetupAssistant initWithSetupRequest:mirroringOptions:accountMonitor:observedStore:]
+ .str.422
+ .str.423
+ GCC_except_table124
+ GCC_except_table137
+ GCC_except_table143
+ GCC_except_table144
+ GCC_except_table145
+ GCC_except_table147
+ GCC_except_table153
+ GCC_except_table165
+ GCC_except_table166
+ GCC_except_table169
+ GCC_except_table173
+ GCC_except_table181
+ GCC_except_table187
+ GCC_except_table208
+ GCC_except_table211
+ GCC_except_table248
+ GCC_except_table252
+ GCC_except_table265
+ GCC_except_table275
+ GCC_except_table299
+ GCC_except_table306
+ GCC_except_table309
+ GCC_except_table313
+ GCC_except_table318
+ GCC_except_table329
+ GCC_except_table334
+ GCC_except_table59
+ GCC_except_table63
+ GCC_except_table91
+ GCC_except_table98
+ OBJC_IVAR_$_NSCachedFetchRequestInfo._isIneligibleForCaching
+ OBJC_IVAR_$_NSCloudKitMirroringDelegate._accountMonitor
+ OBJC_IVAR_$_PFCKAccountMonitor._container
+ OBJC_IVAR_$_PFCKAccountMonitor._currentAccountInfo
+ OBJC_IVAR_$_PFCKAccountMonitor._currentUserRecordID
+ OBJC_IVAR_$_PFCKAccountMonitor._delegate
+ OBJC_IVAR_$_PFCKAccountMonitor._observingNotifications
+ OBJC_IVAR_$_PFCKAccountMonitor._options
+ OBJC_IVAR_$_PFCKAccountMonitor._registeredForAccountChangeNotifications
+ OBJC_IVAR_$_PFCKAccountMonitor._registeredForIdentityUpdateNotifications
+ OBJC_IVAR_$_PFCKAccountMonitor._storeIdentifier
+ OBJC_IVAR_$_PFCloudKitSetupAssistant._accountMonitor
+ _$s8CoreData06NSCoreB14CodableAdapter_pSgMR
+ _$s8CoreData06NSCoreB14CodableAdapter_pSgMd
+ _$s8CoreData06NSCoreB21CodableAdapterFactory_pSgMR
+ _$s8CoreData06NSCoreB21CodableAdapterFactory_pSgMd
+ _$sSaySo15NSMergeConflictCGMR
+ _$sSaySo15NSMergeConflictCGMd
+ _$sSayyXlGMR
+ _$sSayyXlGMd
+ _$sSo14NSFetchRequestCMR
+ _$sSo14NSFetchRequestCMd
+ _$sSo20NSFetchRequestResult_pMR
+ _$sSo20NSFetchRequestResult_pMd
+ _$ss13ManagedBufferCySDySS8CoreData06NSCoreD21CodableAdapterFactory_pGSo16os_unfair_lock_sVGMR
+ _$ss13ManagedBufferCySDySS8CoreData06NSCoreD21CodableAdapterFactory_pGSo16os_unfair_lock_sVGMd
+ _$ss18_DictionaryStorageCySS8CoreData06NSCoreD21CodableAdapterFactory_pGMR
+ _$ss18_DictionaryStorageCySS8CoreData06NSCoreD21CodableAdapterFactory_pGMd
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMR
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMd
+ _$ss23_ContiguousArrayStorageCyypGMR
+ _$ss23_ContiguousArrayStorageCyypGMd
+ _$ss5Error_pMR
+ _$ss5Error_pMd
+ _$sypSgMR
+ _$sypSgMd
+ _OBJC_CLASS_$_PFCKAccountMonitor
+ _OBJC_METACLASS_$_PFCKAccountMonitor
+ _PFCKAccountMonitorAccountChangedNotificationName
+ _PFCKAccountMonitorAccountChangedNotificationNameKey
+ __103-[NSPersistentStoreCoordinator createPersistentContainerForMigrationContext:withModel:andExecuteBlock:]_block_invoke.612
+ __108-[NSCloudKitMirroringDelegate _markZonesNeedingRecoveryFromManateeIdentityLoss:databaseScope:inStore:error:]_block_invoke.517
+ __116+[NSManagedObjectContext(_NSCoreDataSPI) _mergeChangesFromRemoteContextSave:intoContexts:withClientQueryGeneration:]_block_invoke.718
+ __116+[NSManagedObjectContext(_NSCoreDataSPI) _mergeChangesFromRemoteContextSave:intoContexts:withClientQueryGeneration:]_block_invoke.724
+ __116+[NSManagedObjectContext(_NSCoreDataSPI) _mergeChangesFromRemoteContextSave:intoContexts:withClientQueryGeneration:]_block_invoke.725
+ __116+[NSManagedObjectContext(_NSCoreDataSPI) _mergeChangesFromRemoteContextSave:intoContexts:withClientQueryGeneration:]_block_invoke_2.726
+ __125-[NSCloudKitMirroringDelegate checkAndScheduleImportIfNecessaryFromPush:fromErrorRecovery:fromShareAccept:andStartAfterDate:]_block_invoke.464
+ __47-[NSCloudKitMirroringDelegate _enqueueRequest:]_block_invoke.263
+ __52-[NSCloudKitMirroringDelegate _performSetupRequest:]_block_invoke.280
+ __52-[NSCloudKitMirroringDelegate _performSetupRequest:]_block_invoke.284
+ __52-[NSCloudKitMirroringDelegate _persistUpdatedShare:]_block_invoke.550
+ __56-[NSCloudKitMirroringDelegate _beginWatchingForChanges:]_block_invoke.210
+ __56-[NSCloudKitMirroringDelegate _deleteShareWithRecordID:]_block_invoke.551
+ __56-[NSCloudKitMirroringDelegate _deleteShareWithRecordID:]_block_invoke.554
+ __56-[NSCloudKitMirroringDelegate _performResetZoneRequest:]_block_invoke.333
+ __56-[NSCloudKitMirroringDelegate _performResetZoneRequest:]_block_invoke_2.334
+ __57-[NSCloudKitMirroringDelegate _performExportWithRequest:]_block_invoke.324
+ __60-[NSCloudKitMirroringDelegate _performMetadataResetRequest:]_block_invoke.356
+ __64-[NSSQLiteConnection writeCorrelationMasterReordersFromTracker:]_block_invoke.398
+ __65-[NSPersistentStoreCoordinator executeRequest:withContext:error:]_block_invoke.531
+ __65-[NSPersistentStoreCoordinator executeRequest:withContext:error:]_block_invoke.583
+ __65-[NSPersistentStoreCoordinator executeRequest:withContext:error:]_block_invoke.585
+ __67-[NSCloudKitMirroringDelegate _performSchemaInitializationRequest:]_block_invoke.529
+ __67-[NSSQLiteConnection processRelationshipUpdates:forRequestContext:]_block_invoke.941
+ __67-[NSSQLiteConnection processRelationshipUpdates:forRequestContext:]_block_invoke.942
+ __69-[NSCloudKitMirroringDelegate _performAcceptShareInvitationsRequest:]_block_invoke.395
+ __70-[NSPersistentStoreCoordinator applyMigrationStage:withContext:error:]_block_invoke.622
+ __71-[PFCKAccountMonitor establishCurrentAccountInfoWithCompletionHandler:]_block_invoke.27
+ __72-[PFCKAccountMonitor establishCurrentUserRecordIDWithCompletionHandler:]_block_invoke.30
+ __77-[NSSQLiteConnection dedupeRowsForUniqueConstraint:inCloudKitMetadataEntity:]_block_invoke.1343
+ __79-[NSCloudKitMirroringDelegate _acceptShareMetadatasInRequest:workBlockContext:]_block_invoke.409
+ __79-[NSCloudKitMirroringDelegate _createSchemaForStore:withMonitor:options:error:]_block_invoke.539
+ __79-[NSCloudKitMirroringDelegate _createSchemaForStore:withMonitor:options:error:]_block_invoke.542
+ __83-[NSCloudKitMirroringDelegate observeChangesForStore:inPersistentStoreCoordinator:]_block_invoke.179
+ __83-[NSCloudKitMirroringDelegate observeChangesForStore:inPersistentStoreCoordinator:]_block_invoke.186
+ __91-[NSPersistentStoreCoordinator addPersistentStoreWithType:configuration:URL:options:error:]_block_invoke.438
+ __91-[NSPersistentStoreCoordinator addPersistentStoreWithType:configuration:URL:options:error:]_block_invoke.454
+ __OBJC_$_CLASS_METHODS_PFCKAccountMonitor
+ __OBJC_$_INSTANCE_METHODS_NSCKImportPendingRelationship
+ __OBJC_$_INSTANCE_METHODS_PFCKAccountMonitor
+ __OBJC_$_INSTANCE_VARIABLES_PFCKAccountMonitor
+ __OBJC_$_PROP_LIST_PFCKAccountMonitor
+ __OBJC_$_PROP_LIST_PFCloudKitSetupAssistant
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_PFCKAccountMonitorDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_PFCKAccountMonitorDelegate
+ __OBJC_$_PROTOCOL_REFS_PFCKAccountMonitorDelegate
+ __OBJC_CLASS_RO_$_PFCKAccountMonitor
+ __OBJC_LABEL_PROTOCOL_$_PFCKAccountMonitorDelegate
+ __OBJC_METACLASS_RO_$_PFCKAccountMonitor
+ __OBJC_PROTOCOL_$_PFCKAccountMonitorDelegate
+ ___47-[PFCKAccountMonitor accountOrIdentityChanged:]_block_invoke
+ ___47-[PFCKAccountMonitor accountOrIdentityChanged:]_block_invoke_2
+ ___49-[PFCKAccountMonitor performBlockAtPreferredQoS:]_block_invoke
+ ___71-[PFCKAccountMonitor establishCurrentAccountInfoWithCompletionHandler:]_block_invoke
+ ___72-[PFCKAccountMonitor establishCurrentUserRecordIDWithCompletionHandler:]_block_invoke
+ ___75-[PFCKAccountMonitor finishedAccountInfoFetchWith:error:completionHandler:]_block_invoke
+ ___75-[PFCKAccountMonitor finishedAccountInfoFetchWith:error:completionHandler:]_block_invoke_2
+ ___76-[PFCKAccountMonitor _fetchAccountInfoAndUserRecordIDWithCompletionHandler:]_block_invoke
+ ___76-[PFCKAccountMonitor _fetchAccountInfoAndUserRecordIDWithCompletionHandler:]_block_invoke_2
+ ___block_descriptor_44_e8_32b_e5_v8?0l
+ ___block_descriptor_48_e8_32b40w_e32_v24?0"CKRecordID"8"NSError"16l
+ ___block_descriptor_48_e8_32b40w_e35_v24?0"CKAccountInfo"8"NSError"16l
+ ___block_descriptor_48_e8_32o40b_e8_v12?0I8l
+ ___block_descriptor_48_e8_32o40o_e8_v12?0I8l
+ ___block_descriptor_48_e8_32o40w_e50_v32?0"CKAccountInfo"8"CKRecordID"16"NSError"24l
+ ___block_descriptor_56_e8_32o40b48w_e32_v24?0"CKRecordID"8"NSError"16l
+ ___block_descriptor_56_e8_32o40o48b_e8_v12?0I8l
+ ___block_descriptor_64_e8_32o40o48o56o_e18_v16?0"NSString"8l
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.425
+ __block_literal_global.447
+ _dispatch_block_create_with_qos_class
+ _objc_msgSend$_coordinator_no_idea_what_kind_of_request_that_was_supposed_to_be
+ _objc_msgSend$_coordinator_you_never_successfully_opened_the_database_cant_open:
+ _objc_msgSend$_coordinator_you_never_successfully_opened_the_database_corrupted:
+ _objc_msgSend$_coordinator_you_never_successfully_opened_the_database_device_locked:
+ _objc_msgSend$_coordinator_you_never_successfully_opened_the_database_disk_full:
+ _objc_msgSend$_coordinator_you_never_successfully_opened_the_database_io_error:
+ _objc_msgSend$_coordinator_you_never_successfully_opened_the_database_missing_directory:
+ _objc_msgSend$_coordinator_you_never_successfully_opened_the_database_no_permission:
+ _objc_msgSend$_coordinator_you_never_successfully_opened_the_database_schema_mismatch:
+ _objc_msgSend$_coordinator_you_never_successfully_opened_the_database_so_saving_back_to_it_is_kinda_hard:
+ _objc_msgSend$_thereIsNoSadnessLikeTheDeathOfOptimism
+ _objc_msgSend$accountMonitor
+ _objc_msgSend$beginMonitoringNotifications
+ _objc_msgSend$canEnableSyncWithAccountInfo:requireDeviceToDeviceEncryption:
+ _objc_msgSend$clearEstablishedAccountInfoAndUserRecordID
+ _objc_msgSend$currentAccountInfo
+ _objc_msgSend$currentUserRecordID
+ _objc_msgSend$establishCurrentAccountInfoWithCompletionHandler:
+ _objc_msgSend$establishCurrentUserRecordIDWithCompletionHandler:
+ _objc_msgSend$initWithOptions:forStoreWithIdentifier:
+ _objc_msgSend$initWithSetupRequest:mirroringOptions:accountMonitor:observedStore:
+ _objc_msgSend$isPendingBool
+ _objc_msgSend$isUploadedBool
+ _objc_msgSend$needsDeleteBool
+ _objc_msgSend$qosClassForAccountMonitor:
+ _objc_msgSend$qosClassForQualityOfService:
+ _objc_msgSend$setIsPendingBool:
+ _objc_msgSend$setIsUploadedBool:
+ _objc_msgSend$setNeedsDeleteBool:
+ _objc_msgSend$shouldNotifyForChangeFromAccountInfo:toAccountInfo:requireDeviceToDeviceEncryption:
+ _objc_msgSend$stopMonitoringNotifications
+ _objc_msgSend$stringForQoSClass:
- +[PFMetricsClient shouldSendEventNamed:]
- -[NSCloudKitMirroringDelegate ckAccountOrIdentityChangedHandler:]
- -[PFCloudKitSetupAssistant initWithSetupRequest:mirroringOptions:observedStore:]
- .str.413
- .str.414
- GCC_except_table115
- GCC_except_table116
- GCC_except_table129
- GCC_except_table131
- GCC_except_table132
- GCC_except_table133
- GCC_except_table136
- GCC_except_table139
- GCC_except_table162
- GCC_except_table168
- GCC_except_table176
- GCC_except_table195
- GCC_except_table200
- GCC_except_table207
- GCC_except_table246
- GCC_except_table251
- GCC_except_table264
- GCC_except_table274
- GCC_except_table297
- GCC_except_table304
- GCC_except_table308
- GCC_except_table312
- GCC_except_table316
- GCC_except_table328
- GCC_except_table333
- GCC_except_table58
- GCC_except_table80
- GCC_except_table94
- OBJC_IVAR_$_NSCloudKitMirroringDelegate._accountChangeObserver
- OBJC_IVAR_$_NSCloudKitMirroringDelegate._currentUserRecordID
- OBJC_IVAR_$_NSCloudKitMirroringDelegate._registeredForIdentityUpdateNotifications
- OBJC_IVAR_$_PFCloudKitSetupAssistant._currentUserRecordID
- _$s8CoreData06NSCoreB14CodableAdapter_pSgMD
- _$s8CoreData06NSCoreB21CodableAdapterFactory_pSgMD
- _$sSaySo15NSMergeConflictCGMD
- _$sSayyXlGMD
- _$sSo14NSFetchRequestCMD
- _$sSo20NSFetchRequestResult_pMD
- _$ss13ManagedBufferCySDySS8CoreData06NSCoreD21CodableAdapterFactory_pGSo16os_unfair_lock_sVGMD
- _$ss18_DictionaryStorageCySS8CoreData06NSCoreD21CodableAdapterFactory_pGMD
- _$ss23_ContiguousArrayStorageCys5UInt8VGMD
- _$ss23_ContiguousArrayStorageCyypGMD
- _$ss5Error_pMD
- _$sypSgMD
- __103-[NSPersistentStoreCoordinator createPersistentContainerForMigrationContext:withModel:andExecuteBlock:]_block_invoke.603
- __108-[NSCloudKitMirroringDelegate _markZonesNeedingRecoveryFromManateeIdentityLoss:databaseScope:inStore:error:]_block_invoke.523
- __116+[NSManagedObjectContext(_NSCoreDataSPI) _mergeChangesFromRemoteContextSave:intoContexts:withClientQueryGeneration:]_block_invoke.716
- __116+[NSManagedObjectContext(_NSCoreDataSPI) _mergeChangesFromRemoteContextSave:intoContexts:withClientQueryGeneration:]_block_invoke.722
- __116+[NSManagedObjectContext(_NSCoreDataSPI) _mergeChangesFromRemoteContextSave:intoContexts:withClientQueryGeneration:]_block_invoke.723
- __116+[NSManagedObjectContext(_NSCoreDataSPI) _mergeChangesFromRemoteContextSave:intoContexts:withClientQueryGeneration:]_block_invoke_2.724
- __125-[NSCloudKitMirroringDelegate checkAndScheduleImportIfNecessaryFromPush:fromErrorRecovery:fromShareAccept:andStartAfterDate:]_block_invoke.470
- __47-[NSCloudKitMirroringDelegate _enqueueRequest:]_block_invoke.269
- __52-[NSCloudKitMirroringDelegate _performSetupRequest:]_block_invoke.286
- __52-[NSCloudKitMirroringDelegate _performSetupRequest:]_block_invoke.290
- __52-[NSCloudKitMirroringDelegate _persistUpdatedShare:]_block_invoke.556
- __56-[NSCloudKitMirroringDelegate _beginWatchingForChanges:]_block_invoke.216
- __56-[NSCloudKitMirroringDelegate _deleteShareWithRecordID:]_block_invoke.557
- __56-[NSCloudKitMirroringDelegate _deleteShareWithRecordID:]_block_invoke.560
- __56-[NSCloudKitMirroringDelegate _performResetZoneRequest:]_block_invoke.339
- __56-[NSCloudKitMirroringDelegate _performResetZoneRequest:]_block_invoke_2.340
- __57-[NSCloudKitMirroringDelegate _performExportWithRequest:]_block_invoke.330
- __60-[NSCloudKitMirroringDelegate _performMetadataResetRequest:]_block_invoke.362
- __64-[NSSQLiteConnection writeCorrelationMasterReordersFromTracker:]_block_invoke.395
- __65-[NSPersistentStoreCoordinator executeRequest:withContext:error:]_block_invoke.513
- __65-[NSPersistentStoreCoordinator executeRequest:withContext:error:]_block_invoke.574
- __65-[NSPersistentStoreCoordinator executeRequest:withContext:error:]_block_invoke.576
- __67-[NSCloudKitMirroringDelegate _performSchemaInitializationRequest:]_block_invoke.535
- __67-[NSSQLiteConnection processRelationshipUpdates:forRequestContext:]_block_invoke.938
- __67-[NSSQLiteConnection processRelationshipUpdates:forRequestContext:]_block_invoke.939
- __69-[NSCloudKitMirroringDelegate _performAcceptShareInvitationsRequest:]_block_invoke.401
- __70-[NSPersistentStoreCoordinator applyMigrationStage:withContext:error:]_block_invoke.613
- __77-[NSSQLiteConnection dedupeRowsForUniqueConstraint:inCloudKitMetadataEntity:]_block_invoke.1340
- __79-[NSCloudKitMirroringDelegate _acceptShareMetadatasInRequest:workBlockContext:]_block_invoke.415
- __79-[NSCloudKitMirroringDelegate _createSchemaForStore:withMonitor:options:error:]_block_invoke.545
- __79-[NSCloudKitMirroringDelegate _createSchemaForStore:withMonitor:options:error:]_block_invoke.548
- __83-[NSCloudKitMirroringDelegate observeChangesForStore:inPersistentStoreCoordinator:]_block_invoke.185
- __83-[NSCloudKitMirroringDelegate observeChangesForStore:inPersistentStoreCoordinator:]_block_invoke.192
- __91-[NSPersistentStoreCoordinator addPersistentStoreWithType:configuration:URL:options:error:]_block_invoke.429
- __91-[NSPersistentStoreCoordinator addPersistentStoreWithType:configuration:URL:options:error:]_block_invoke.436
- ___47-[NSCloudKitMirroringDelegate initWithOptions:]_block_invoke_2
- ___block_descriptor_72_e8_32o40o48o56o64o_e18_v16?0"NSString"8l
- ___cd_allowMetricsClient
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.416
- __block_literal_global.438
- _objc_msgSend$_validate:
- _objc_msgSend$initWithSetupRequest:mirroringOptions:observedStore:
- _objc_msgSend$shouldSendEventNamed:

```
