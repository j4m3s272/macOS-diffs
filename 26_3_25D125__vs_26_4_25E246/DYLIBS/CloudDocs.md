## CloudDocs

> `/System/Library/PrivateFrameworks/CloudDocs.framework/Versions/A/CloudDocs`

```diff

-4257.80.8.0.0
-  __TEXT.__text: 0x99b40
-  __TEXT.__auth_stubs: 0x1340
-  __TEXT.__objc_methlist: 0x685c
-  __TEXT.__const: 0x1c0
-  __TEXT.__gcc_except_tab: 0x4ecc
-  __TEXT.__cstring: 0xb214
-  __TEXT.__oslogstring: 0x932e
+4479.101.1.0.0
+  __TEXT.__text: 0x8ed24
+  __TEXT.__auth_stubs: 0x13e0
+  __TEXT.__objc_methlist: 0x6634
+  __TEXT.__const: 0x1b0
+  __TEXT.__gcc_except_tab: 0x4548
+  __TEXT.__cstring: 0xad59
+  __TEXT.__oslogstring: 0x8858
   __TEXT.__dlopen_cstrs: 0x4c
   __TEXT.__ustring: 0x10
-  __TEXT.__unwind_info: 0x27c8
-  __TEXT.__objc_classname: 0xe0b
-  __TEXT.__objc_methname: 0x112e3
-  __TEXT.__objc_methtype: 0x3d14
-  __TEXT.__objc_stubs: 0xb420
-  __DATA_CONST.__got: 0x8c0
-  __DATA_CONST.__const: 0xb48
-  __DATA_CONST.__objc_classlist: 0x320
+  __TEXT.__unwind_info: 0x2640
+  __TEXT.__objc_classname: 0xdc6
+  __TEXT.__objc_methname: 0x1109e
+  __TEXT.__objc_methtype: 0x3cb8
+  __TEXT.__objc_stubs: 0xb020
+  __DATA_CONST.__got: 0x8b8
+  __DATA_CONST.__const: 0xb08
+  __DATA_CONST.__objc_classlist: 0x310
   __DATA_CONST.__objc_catlist: 0xe8
-  __DATA_CONST.__objc_protolist: 0x118
+  __DATA_CONST.__objc_protolist: 0x110
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4298
+  __DATA_CONST.__objc_selrefs: 0x4208
   __DATA_CONST.__objc_protorefs: 0x68
-  __DATA_CONST.__objc_superrefs: 0x258
+  __DATA_CONST.__objc_superrefs: 0x238
   __DATA_CONST.__objc_arraydata: 0x60
-  __AUTH_CONST.__auth_got: 0x9b0
+  __AUTH_CONST.__auth_got: 0xa00
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x2fe0
-  __AUTH_CONST.__cfstring: 0x5b40
-  __AUTH_CONST.__objc_const: 0xcda8
+  __AUTH_CONST.__const: 0x2cf0
+  __AUTH_CONST.__cfstring: 0x5c80
+  __AUTH_CONST.__objc_const: 0xc3a0
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_intobj: 0x528
   __AUTH_CONST.__objc_doubleobj: 0x30
-  __AUTH.__objc_data: 0x14c8
+  __AUTH.__objc_data: 0x1478
   __AUTH.__data: 0x80
-  __DATA.__objc_ivar: 0x670
-  __DATA.__data: 0xd90
+  __DATA.__objc_ivar: 0x5ec
+  __DATA.__data: 0xd30
   __DATA.__bss: 0x3a8
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0xa78
+  __DATA_DIRTY.__objc_data: 0xa28
   __DATA_DIRTY.__data: 0x28
-  __DATA_DIRTY.__bss: 0x300
+  __DATA_DIRTY.__bss: 0x2f0
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: D8B363B1-970F-32A3-BFAA-67FB7730F37E
-  Functions: 3152
-  Symbols:   7840
+  UUID: AFD73C07-3550-3FEB-B57D-943F9900D3A5
+  Functions: 3033
+  Symbols:   7638
   CStrings:  0
 
Symbols:
+ +[BRContainersMonitor _darwinNotifyEventPacerDelay]
+ +[BRContainersMonitor _foregroundChangesSender]
+ +[BRContainersMonitor _foregroundChangesSender].cold.1
+ +[BRContainersMonitor _userDefaultsForContainersNotifications]
+ +[BRContainersMonitor _userDefaultsForContainersNotifications].cold.1
+ +[BRContainersMonitor _userDefaultsSuiteForContainersNotifications]
+ +[BRContainersMonitor notifyContainer:isForegroundState:]
+ +[BRContainersMonitor notifyContainer:isForegroundState:].cold.1
+ +[BRContainersMonitor resetNotifications]
+ +[BRContainersMonitor resetNotifications].cold.1
+ +[BRFileProviderServicesFactory _fetchSynchronousAutomaticErrorProxyFromURL:serviceName:interface:returnNilIfServiceNotFound:]
+ +[BRRFAEmailSettingRequest isEmailEnabledWithCompletionHandler:]
+ +[BRRFAEmailSettingRequest isEmailEnabledWithCompletionHandler:].cold.1
+ +[BRRFAEmailSettingRequest setEmailEnabled:completionHandler:]
+ +[BRRFAEmailSettingRequest setEmailEnabled:completionHandler:].cold.1
+ +[BRRFAUserNotificationsRequest handleUserNotificationResponse:completionHandler:]
+ +[BRSpecialFolders internalDaemonContainerPathWithError:]
+ +[BRSpecialFolders internalDaemonContainerPathWithError:].cold.1
+ +[BRSpecialFolders internalDaemonContainerPathWithError:].cold.2
+ +[BRSpecialFolders internalDaemonContainerPathWithError:].cold.3
+ +[NSError(BRAdditions) brc_errorDBIntegrityDeletingNonEmptyDirectory]
+ +[NSError(BRAdditions) brc_errorDBIntegrityInsertingOrphanItem]
+ +[NSError(BRAdditions) brc_errorZoneResetCrashRecovery]
+ +[NSError(BRAdditions) brc_errorZoneResetHierarchyTooDeep]
+ +[NSError(BRAdditions) brc_errorZoneResetOrphanLive]
+ +[NSError(BRAdditions) brc_errorZoneResetOrphanTombstone]
+ +[NSError(BRAdditions) brc_errorZoneResetStillWantsDataUnlinked]
+ +[NSError(BRAdditions) brc_errorZoneResetTesting]
+ +[NSError(BRAdditions) brc_errorZoneResetZoneBecameHealthy]
+ -[BRContainer setZoneRowID:]
+ -[BRContainer zoneRowID]
+ -[BRContainer(BRXcodeAdditions) currentStatus].cold.1
+ -[BRContainer(BRXcodeAdditions) lastServerUpdate].cold.1
+ -[BRContainersMonitor _checkChangesForConainerID:]
+ -[BRContainersMonitor _scanForChanges]
+ -[BRContainersMonitor _scanForChanges].cold.1
+ -[BRContainersMonitor _signalScanning]
+ -[BRDarwinNotifyReceiver retrieveStateAndNotifyWithToken:]
+ -[BRDarwinNotifySender incrementState]
+ -[BRItemCollectionGatherer _retryDeltaForError:]
+ -[BRItemCollectionGatherer collection:didEncounterError:].cold.1
+ -[BRMangledID obfuscatedDescription]
+ -[BRQueryItem namespacePolicy]
+ -[NSError(BRAdditions) br_isFileProviderInternalErrorCode:]
+ -[UMUserPersona(BRAdditions) br_personaIDWithDefault:]
+ GCC_except_table118
+ GCC_except_table138
+ GCC_except_table139
+ GCC_except_table142
+ GCC_except_table147
+ GCC_except_table148
+ GCC_except_table149
+ GCC_except_table154
+ GCC_except_table157
+ GCC_except_table159
+ GCC_except_table165
+ GCC_except_table169
+ GCC_except_table176
+ GCC_except_table178
+ GCC_except_table179
+ GCC_except_table190
+ GCC_except_table194
+ GCC_except_table198
+ GCC_except_table199
+ GCC_except_table203
+ GCC_except_table213
+ GCC_except_table217
+ GCC_except_table229
+ GCC_except_table231
+ GCC_except_table254
+ GCC_except_table255
+ GCC_except_table263
+ GCC_except_table271
+ GCC_except_table51
+ OBJC_IVAR_$_BRContainer._zoneRowID
+ OBJC_IVAR_$_BRContainersMonitor._defaults
+ OBJC_IVAR_$_BRContainersMonitor._foregroundChangesPacer
+ OBJC_IVAR_$_BRContainersMonitor._foregroundChangesReceiver
+ OBJC_IVAR_$_BRContainersMonitor._observedContainerIDsToLatestForegroundStatus
+ OBJC_IVAR_$_BRDarwinNotifyReceiver._handler
+ OBJC_IVAR_$_BRQueryItem._namespacePolicy
+ OBJC_IVAR_$_BRQueryItem._userInfo
+ _BRCanGetFPItemIDForCKRecordID
+ _BREntitlementRFAEmailSetting
+ _BREntitlementRFANotificationHandling
+ _BRGetFPItemIDsForCKRecordIDs
+ _CONTAINER_PERSONA_PRIMARY
+ _NSFileProviderInternalErrorDomain
+ _OBJC_CLASS_$_BRRFAEmailSettingRequest
+ _OBJC_CLASS_$_BRRFAUserNotificationsRequest
+ _OBJC_METACLASS_$_BRRFAEmailSettingRequest
+ _OBJC_METACLASS_$_BRRFAUserNotificationsRequest
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ __26-[BRQuery _setQueryState:]_block_invoke.20
+ __27-[BRContainersMonitor init]_block_invoke.25
+ __27-[BRContainersMonitor init]_block_invoke.25.cold.1
+ __38-[BRQuery _processProgressUpdateBatch]_block_invoke.62
+ __42-[BRContainer forceRefreshWithCompletion:]_block_invoke.199
+ __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.536
+ __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.536.cold.1
+ __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.537
+ __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.542
+ __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.542.cold.1
+ __46-[BRContainer(BRXcodeAdditions) currentStatus]_block_invoke.389
+ __46-[BRQuery itemCollectionGathererDidInvalidate]_block_invoke.82
+ __46-[BRQuery itemCollectionGathererDidInvalidate]_block_invoke.82.cold.1
+ __49-[BRContainer(BRXcodeAdditions) lastServerUpdate]_block_invoke.385
+ __53-[BRQuery _handleRemovedItemsNotifications:userInfo:]_block_invoke.79
+ __53-[BRQuery _handleRemovedItemsNotifications:userInfo:]_block_invoke.79.cold.1
+ __54-[BRQuery _handleReplacedItemsNotifications:userInfo:]_block_invoke.73
+ __57+[BRContainersMonitor notifyContainer:isForegroundState:]_block_invoke.39
+ __61-[BRDarwinNotifyReceiver initForEventName:withQueue:handler:]_block_invoke.22
+ __70+[BRContainer(BRInternalAdditions) forceRefreshContainers:completion:]_block_invoke.467
+ __83-[BRContainer(BRFinderInternalAdditions) deleteAllContentsOnClientAndServer:error:]_block_invoke.426
+ __OBJC_$_CLASS_METHODS_BRRFAEmailSettingRequest
+ __OBJC_$_CLASS_METHODS_BRRFAUserNotificationsRequest
+ __OBJC_CLASS_RO_$_BRRFAEmailSettingRequest
+ __OBJC_CLASS_RO_$_BRRFAUserNotificationsRequest
+ __OBJC_METACLASS_RO_$_BRRFAEmailSettingRequest
+ __OBJC_METACLASS_RO_$_BRRFAUserNotificationsRequest
+ ___27-[BRContainersMonitor init]_block_invoke
+ ___47+[BRContainersMonitor _foregroundChangesSender]_block_invoke
+ ___50-[BRContainersMonitor _checkChangesForConainerID:]_block_invoke
+ ___52-[BRContainerCache subscribeToContainerStatusUpdate]_block_invoke_2
+ ___57+[BRContainersMonitor notifyContainer:isForegroundState:]_block_invoke
+ ___62+[BRContainersMonitor _userDefaultsForContainersNotifications]_block_invoke
+ ___62+[BRRFAEmailSettingRequest setEmailEnabled:completionHandler:]_block_invoke
+ ___64+[BRRFAEmailSettingRequest isEmailEnabledWithCompletionHandler:]_block_invoke
+ ___82+[BRRFAUserNotificationsRequest handleUserNotificationResponse:completionHandler:]_block_invoke
+ ___BRGetFPItemIDsForCKRecordIDs_block_invoke
+ ___block_descriptor_40_e8_32s_e21_B16?0"BRContainer"8l
+ ___block_descriptor_40_e8_32w_e8_v16?0Q8l
+ ___block_descriptor_49_e8_32s40w_e5_v8?0l
+ ___block_descriptor_57_e8_32s40s48r_e46_v24?0"BRXPCAutomaticErrorProxy"8"NSError"16l
+ __block_literal_global.270
+ __block_literal_global.285
+ __block_literal_global.291
+ __block_literal_global.37
+ __block_literal_global.432
+ __block_literal_global.444
+ __block_literal_global.471
+ __block_literal_global.478
+ __block_literal_global.495
+ __block_literal_global.555
+ __block_literal_global.557
+ __block_literal_global.571
+ __block_literal_global.576
+ __block_literal_global.629
+ __block_literal_global.710
+ _container_copy_sandbox_token
+ _container_copy_unlocalized_description
+ _container_error_copy_unlocalized_description
+ _container_get_path
+ _container_query_create
+ _container_query_free
+ _container_query_get_last_error
+ _container_query_get_single_result
+ _container_query_operation_set_flags
+ _container_query_set_class
+ _container_query_set_identifiers
+ _container_query_set_persona_unique_string
+ _foregroundChangesSender._foregroundChangesSender
+ _foregroundChangesSender.onceToken
+ _objc_msgSend$_checkChangesForConainerID:
+ _objc_msgSend$_darwinNotifyEventPacerDelay
+ _objc_msgSend$_foregroundChangesSender
+ _objc_msgSend$_retryDeltaForError:
+ _objc_msgSend$_scanForChanges
+ _objc_msgSend$_signalScanning
+ _objc_msgSend$_userDefaultsForContainersNotifications
+ _objc_msgSend$_userDefaultsSuiteForContainersNotifications
+ _objc_msgSend$boolForKey:
+ _objc_msgSend$br_isFileProviderInternalErrorCode:
+ _objc_msgSend$br_obfuscateAliasTarget
+ _objc_msgSend$br_personaIDWithDefault:
+ _objc_msgSend$brc_unkownErrorWithDescription:
+ _objc_msgSend$containsValueForKey:
+ _objc_msgSend$getFPItemIDsForCKRecordIDs:reply:
+ _objc_msgSend$handleUserNotificationResponse:reply:
+ _objc_msgSend$incrementState
+ _objc_msgSend$initForEventName:
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$isRFAEmailSettingEnabledWithReply:
+ _objc_msgSend$notifyChangedState:
+ _objc_msgSend$removePersistentDomainForName:
+ _objc_msgSend$retrieveStateAndNotifyWithToken:
+ _objc_msgSend$setBool:forKey:
+ _objc_msgSend$setRFAEmailSettingEnabled:reply:
+ _objc_msgSend$zoneRowID
+ _userDefaultsForContainersNotifications.defaults
+ _userDefaultsForContainersNotifications.once
+ _xpc_string_create
+ notifyContainer:isForegroundState:._foregroundChangesQueue
+ notifyContainer:isForegroundState:.onceToken
- +[BRContainer(BRInternalAdditions) postContainerStatusChangeNotificationWithID:key:value:]
- +[BRContainer(BRInternalAdditions) postContainerStatusChangeNotificationWithID:key:value:].cold.1
- +[BRFileProviderServicesFactory _fetchSynchronousAutomaticErrorProxyFromURL:serviceName:interface:]
- -[BRNotificationReceiver .cxx_destruct]
- -[BRNotificationReceiver _invalidateAndNotify:]
- -[BRNotificationReceiver _obtainNotificationSenderFromDaemon]
- -[BRNotificationReceiver _obtainNotificationSenderFromDaemon].cold.1
- -[BRNotificationReceiver _obtainNotificationSenderFromDaemon].cold.2
- -[BRNotificationReceiver _receiveUpdates:]
- -[BRNotificationReceiver _signalSourceIfNeeded]
- -[BRNotificationReceiver _signalSourceIfNeeded].cold.1
- -[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]
- -[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:].cold.1
- -[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:].cold.2
- -[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:].cold.3
- -[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:].cold.4
- -[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:].cold.5
- -[BRNotificationReceiver batchingChanges]
- -[BRNotificationReceiver batchingDelay]
- -[BRNotificationReceiver dealloc]
- -[BRNotificationReceiver dealloc].cold.1
- -[BRNotificationReceiver dealloc].cold.2
- -[BRNotificationReceiver delegate]
- -[BRNotificationReceiver dequeue:block:]
- -[BRNotificationReceiver disableUpdatesFromIPCBeforeStitching]
- -[BRNotificationReceiver enableUpdatesFromIPCAfterStitching]
- -[BRNotificationReceiver flush]
- -[BRNotificationReceiver init]
- -[BRNotificationReceiver init].cold.1
- -[BRNotificationReceiver invalidateAndDontNotifyDelegate]
- -[BRNotificationReceiver invalidateAndNotify:]
- -[BRNotificationReceiver invalidate]
- -[BRNotificationReceiver networkDidChangeReachabilityStatusTo:]
- -[BRNotificationReceiver networkDidChangeReachabilityStatusTo:].cold.1
- -[BRNotificationReceiver pendingCount]
- -[BRNotificationReceiver receiveProgressUpdates:reply:]
- -[BRNotificationReceiver receiveStitchingUpdates:]
- -[BRNotificationReceiver receiveUpdates:reply:]
- -[BRNotificationReceiver resume]
- -[BRNotificationReceiver resume].cold.1
- -[BRNotificationReceiver setBatchingChanges:]
- -[BRNotificationReceiver setBatchingDelay:]
- -[BRNotificationReceiver setDelegate:]
- -[BRNotificationReceiver suspend]
- -[BRNotificationReceiver watchUbiquitousScopes:bundleID:predicate:]
- -[BRQuery _processChanges:]
- -[BRQuery _processChanges:].cold.1
- -[BRQuery _processChanges:].cold.2
- -[BRQuery _processUpdates].cold.6
- -[BRQuery _sendHasUpdateNotificationIfNeeded]
- -[BRQuery _sendHasUpdateNotificationIfNeeded].cold.1
- -[BRQuery dealloc].cold.2
- -[BRQuery notificationReceiverDidReceiveNotifications:]
- -[BRQuery notificationsReceiverDidFinishGathering:]
- -[BRQuery notificationsReceiverDidInvalidate:]
- -[BRQuery notificationsReceiverDidReceiveNotificationsBatch:]
- -[BRQuery receiver]
- -[BRQuery setReceiver:]
- -[BRQueryItem attachLogicalExtension:physicalExtension:]
- -[BRQueryItem attachLogicalExtension:physicalExtension:].cold.1
- -[BRQueryItem attachLogicalExtension:physicalExtension:].cold.2
- -[BRQueryItem attachLogicalExtension:physicalExtension:].cold.3
- -[BRQueryItem attachLogicalExtension:physicalExtension:].cold.4
- -[BRQueryItem attachLogicalExtension:physicalExtension:].cold.5
- -[BRQueryItem attachLogicalExtension:physicalExtension:].cold.6
- -[BRQueryItem fromRelativePath]
- -[BRQueryItem isPreCrash]
- -[BRQueryItem physicalName]
- -[BRQueryItem setIsPreCrash:]
- -[BRQueryItemProgressObserver .cxx_destruct]
- -[BRQueryItemProgressObserver _stopObserving]
- -[BRQueryItemProgressObserver _subscribe]
- -[BRQueryItemProgressObserver dealloc]
- -[BRQueryItemProgressObserver dealloc].cold.1
- -[BRQueryItemProgressObserver dealloc].cold.2
- -[BRQueryItemProgressObserver description]
- -[BRQueryItemProgressObserver initWithItem:]
- -[BRQueryItemProgressObserver item]
- -[BRQueryItemProgressObserver observeValueForKeyPath:ofObject:change:context:]
- -[BRQueryItemProgressObserver observeValueForKeyPath:ofObject:change:context:].cold.1
- -[BRQueryItemProgressObserver progressHandler]
- -[BRQueryItemProgressObserver setProgressHandler:]
- -[BRQueryItemProgressObserver setQueue:]
- -[BRQueryItemProgressObserver start]
- -[BRQueryItemProgressObserver start].cold.1
- -[BRQueryItemProgressObserver start].cold.2
- -[BRQueryItemProgressObserver stop]
- -[BRQueryItemProgressObserver stop].cold.1
- -[BRQueryItemProgressObserver stop].cold.2
- -[BRQueryStitch .cxx_destruct]
- -[BRQueryStitch _creationDone]
- -[BRQueryStitch _creationDone].cold.1
- -[BRQueryStitch _deletionDone]
- -[BRQueryStitch _deletionDone].cold.1
- -[BRQueryStitch _enableUpdatesFromIPCAfterStitchingOnAllQueries]
- -[BRQueryStitch _renameDone]
- -[BRQueryStitch _renameDone].cold.1
- -[BRQueryStitch _renameDone].cold.2
- -[BRQueryStitch contexts]
- -[BRQueryStitch dealloc]
- -[BRQueryStitch description]
- -[BRQueryStitch done]
- -[BRQueryStitch done].cold.1
- -[BRQueryStitch fromURL]
- -[BRQueryStitch initWithURL:objid:kind:]
- -[BRQueryStitch setContexts:]
- -[BRQueryStitch setFromURL:]
- -[BRQueryStitch setQueries:]
- -[BRQueryStitch setQueries:].cold.1
- -[BRQueryStitchingContext .cxx_destruct]
- -[BRQueryStitchingContext initWithQuery:]
- -[BRQueryStitchingContext performAsyncOnReceiver:]
- GCC_except_table111
- GCC_except_table116
- GCC_except_table133
- GCC_except_table136
- GCC_except_table137
- GCC_except_table140
- GCC_except_table145
- GCC_except_table150
- GCC_except_table151
- GCC_except_table153
- GCC_except_table161
- GCC_except_table163
- GCC_except_table173
- GCC_except_table175
- GCC_except_table177
- GCC_except_table180
- GCC_except_table184
- GCC_except_table192
- GCC_except_table196
- GCC_except_table197
- GCC_except_table201
- GCC_except_table211
- GCC_except_table215
- GCC_except_table227
- GCC_except_table241
- GCC_except_table251
- GCC_except_table252
- GCC_except_table260
- GCC_except_table268
- GCC_except_table36
- GCC_except_table56
- GCC_except_table63
- GCC_except_table74
- GCC_except_table81
- GCC_except_table90
- OBJC_IVAR_$_BRContainer._observationSetupQueueForDefaultConnection
- OBJC_IVAR_$_BRContainersMonitor._notifyTokenByContainerID
- OBJC_IVAR_$_BRNotificationReceiver._accountTokenDidChangeNotificationObserver
- OBJC_IVAR_$_BRNotificationReceiver._batchingChanges
- OBJC_IVAR_$_BRNotificationReceiver._batchingDelay
- OBJC_IVAR_$_BRNotificationReceiver._delegate
- OBJC_IVAR_$_BRNotificationReceiver._gatherDones
- OBJC_IVAR_$_BRNotificationReceiver._ipcQueue
- OBJC_IVAR_$_BRNotificationReceiver._isInvalidated
- OBJC_IVAR_$_BRNotificationReceiver._isNetworkReachable
- OBJC_IVAR_$_BRNotificationReceiver._itemInTransferByID
- OBJC_IVAR_$_BRNotificationReceiver._lastBatchTime
- OBJC_IVAR_$_BRNotificationReceiver._networkReachabilityToken
- OBJC_IVAR_$_BRNotificationReceiver._notifs
- OBJC_IVAR_$_BRNotificationReceiver._personaID
- OBJC_IVAR_$_BRNotificationReceiver._progressObserverByID
- OBJC_IVAR_$_BRNotificationReceiver._queue
- OBJC_IVAR_$_BRNotificationReceiver._receivedChanges
- OBJC_IVAR_$_BRNotificationReceiver._sender
- OBJC_IVAR_$_BRNotificationReceiver._source
- OBJC_IVAR_$_BRNotificationReceiver._suspendCount
- OBJC_IVAR_$_BRNotificationReceiver._timer
- OBJC_IVAR_$_BRQuery._needsCrashEvicting
- OBJC_IVAR_$_BRQuery._needsCrashMarking
- OBJC_IVAR_$_BRQuery._receiver
- OBJC_IVAR_$_BRQueryItem._localRepresentationURL
- OBJC_IVAR_$_BRQueryItem._physicalName
- OBJC_IVAR_$_BRQueryItemProgressObserver._isUpload
- OBJC_IVAR_$_BRQueryItemProgressObserver._item
- OBJC_IVAR_$_BRQueryItemProgressObserver._progress
- OBJC_IVAR_$_BRQueryItemProgressObserver._progressHandler
- OBJC_IVAR_$_BRQueryItemProgressObserver._queue
- OBJC_IVAR_$_BRQueryItemProgressObserver._started
- OBJC_IVAR_$_BRQueryItemProgressObserver._subscriber
- OBJC_IVAR_$_BRQueryStitch._contexts
- OBJC_IVAR_$_BRQueryStitch._fromURL
- OBJC_IVAR_$_BRQueryStitch._kind
- OBJC_IVAR_$_BRQueryStitch._objid
- OBJC_IVAR_$_BRQueryStitch._url
- OBJC_IVAR_$_BRQueryStitchingContext._query
- OBJC_IVAR_$_BRQueryStitchingContext._receiver
- _OBJC_CLASS_$_BRNotificationReceiver
- _OBJC_CLASS_$_BRQueryItemProgressObserver
- _OBJC_CLASS_$_BRQueryStitch
- _OBJC_CLASS_$_BRQueryStitchingContext
- _OBJC_METACLASS_$_BRNotificationReceiver
- _OBJC_METACLASS_$_BRQueryItemProgressObserver
- _OBJC_METACLASS_$_BRQueryStitch
- _OBJC_METACLASS_$_BRQueryStitchingContext
- __26-[BRQuery _setQueryState:]_block_invoke.88
- __38-[BRQuery _processProgressUpdateBatch]_block_invoke.138
- __41-[BRQueryItemProgressObserver _subscribe]_block_invoke.11
- __41-[BRQueryItemProgressObserver _subscribe]_block_invoke.11.cold.1
- __41-[BRQueryItemProgressObserver _subscribe]_block_invoke.7
- __41-[BRQueryItemProgressObserver _subscribe]_block_invoke.8
- __41-[BRQueryItemProgressObserver _subscribe]_block_invoke.8.cold.1
- __41-[BRQueryItemProgressObserver _subscribe]_block_invoke_2.12
- __41-[BRQueryItemProgressObserver _subscribe]_block_invoke_2.cold.1
- __42-[BRContainer forceRefreshWithCompletion:]_block_invoke.197
- __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.533
- __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.533.cold.1
- __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.534
- __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.539
- __45-[BRContainerCache initWithHelper:personaID:]_block_invoke.539.cold.1
- __46-[BRContainer(BRXcodeAdditions) currentStatus]_block_invoke.383
- __46-[BRQuery itemCollectionGathererDidInvalidate]_block_invoke.156
- __46-[BRQuery itemCollectionGathererDidInvalidate]_block_invoke.156.cold.1
- __46-[BRQuery notificationsReceiverDidInvalidate:]_block_invoke.cold.1
- __46-[BRQuery notificationsReceiverDidInvalidate:]_block_invoke.cold.2
- __46-[BRQuery notificationsReceiverDidInvalidate:]_block_invoke.cold.3
- __47-[BRNotificationReceiver receiveUpdates:reply:]_block_invoke.cold.1
- __49-[BRContainer(BRXcodeAdditions) lastServerUpdate]_block_invoke.379
- __50-[BRContainersMonitor addObserver:forContainerID:]_block_invoke.15
- __53-[BRQuery _handleRemovedItemsNotifications:userInfo:]_block_invoke.155
- __53-[BRQuery _handleRemovedItemsNotifications:userInfo:]_block_invoke.155.cold.1
- __54-[BRQuery _handleReplacedItemsNotifications:userInfo:]_block_invoke.149
- __57-[BRItemCollectionGatherer collection:didEncounterError:]_block_invoke.80.cold.1
- __61-[BRDarwinNotifyReceiver initForEventName:withQueue:handler:]_block_invoke.21
- __61-[BRDarwinNotifyReceiver initForEventName:withQueue:handler:]_block_invoke.23
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.14
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.17
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.22
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.22.cold.1
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.22.cold.2
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.22.cold.3
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.22.cold.4
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.22.cold.5
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.8
- __61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke.cold.1
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.33
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.36
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.36.cold.1
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.36.cold.2
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.37
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.40
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.41
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.42
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.44
- __68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke.cold.1
- __70+[BRContainer(BRInternalAdditions) forceRefreshContainers:completion:]_block_invoke.461
- __78-[BRQueryItemProgressObserver observeValueForKeyPath:ofObject:change:context:]_block_invoke.cold.1
- __78-[BRQueryItemProgressObserver observeValueForKeyPath:ofObject:change:context:]_block_invoke.cold.2
- __83-[BRContainer(BRFinderInternalAdditions) deleteAllContentsOnClientAndServer:error:]_block_invoke.420
- __OBJC_$_INSTANCE_METHODS_BRNotificationReceiver
- __OBJC_$_INSTANCE_METHODS_BRQueryItemProgressObserver
- __OBJC_$_INSTANCE_METHODS_BRQueryStitch
- __OBJC_$_INSTANCE_METHODS_BRQueryStitchingContext
- __OBJC_$_INSTANCE_VARIABLES_BRNotificationReceiver
- __OBJC_$_INSTANCE_VARIABLES_BRQueryItemProgressObserver
- __OBJC_$_INSTANCE_VARIABLES_BRQueryStitch
- __OBJC_$_INSTANCE_VARIABLES_BRQueryStitchingContext
- __OBJC_$_PROP_LIST_BRNotificationReceiver
- __OBJC_$_PROP_LIST_BRQueryItemProgressObserver
- __OBJC_$_PROP_LIST_BRQueryStitch
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_BRNotificationReceiverDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_BRNotificationReceiverDelegate
- __OBJC_$_PROTOCOL_REFS_BRNotificationReceiverDelegate
- __OBJC_CLASS_PROTOCOLS_$_BRNotificationReceiver
- __OBJC_CLASS_RO_$_BRNotificationReceiver
- __OBJC_CLASS_RO_$_BRQueryItemProgressObserver
- __OBJC_CLASS_RO_$_BRQueryStitch
- __OBJC_CLASS_RO_$_BRQueryStitchingContext
- __OBJC_LABEL_PROTOCOL_$_BRNotificationReceiverDelegate
- __OBJC_METACLASS_RO_$_BRNotificationReceiver
- __OBJC_METACLASS_RO_$_BRQueryItemProgressObserver
- __OBJC_METACLASS_RO_$_BRQueryStitch
- __OBJC_METACLASS_RO_$_BRQueryStitchingContext
- __OBJC_PROTOCOL_$_BRNotificationReceiverDelegate
- ___28-[BRQueryStitch _renameDone]_block_invoke
- ___28-[BRQueryStitch setQueries:]_block_invoke
- ___30-[BRNotificationReceiver init]_block_invoke
- ___30-[BRQueryStitch _creationDone]_block_invoke
- ___30-[BRQueryStitch _deletionDone]_block_invoke
- ___31-[BRNotificationReceiver flush]_block_invoke
- ___31-[BRNotificationReceiver flush]_block_invoke_2
- ___35-[BRQueryItemProgressObserver stop]_block_invoke
- ___38-[BRNotificationReceiver pendingCount]_block_invoke
- ___41-[BRQueryItemProgressObserver _subscribe]_block_invoke
- ___41-[BRQueryItemProgressObserver _subscribe]_block_invoke_2
- ___42-[BRNotificationReceiver _receiveUpdates:]_block_invoke
- ___46-[BRNotificationReceiver invalidateAndNotify:]_block_invoke
- ___46-[BRQuery notificationsReceiverDidInvalidate:]_block_invoke
- ___47-[BRNotificationReceiver _invalidateAndNotify:]_block_invoke
- ___47-[BRNotificationReceiver _signalSourceIfNeeded]_block_invoke
- ___47-[BRNotificationReceiver receiveUpdates:reply:]_block_invoke
- ___50-[BRContainersMonitor addObserver:forContainerID:]_block_invoke
- ___50-[BRNotificationReceiver receiveStitchingUpdates:]_block_invoke
- ___50-[BRQueryStitchingContext performAsyncOnReceiver:]_block_invoke
- ___51-[BRQuery notificationsReceiverDidFinishGathering:]_block_invoke
- ___51-[BRQuery notificationsReceiverDidFinishGathering:]_block_invoke_2
- ___55-[BRNotificationReceiver receiveProgressUpdates:reply:]_block_invoke
- ___55-[BRQuery notificationReceiverDidReceiveNotifications:]_block_invoke
- ___61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke
- ___61-[BRNotificationReceiver _obtainNotificationSenderFromDaemon]_block_invoke_2
- ___61-[BRQuery notificationsReceiverDidReceiveNotificationsBatch:]_block_invoke
- ___61-[BRQuery notificationsReceiverDidReceiveNotificationsBatch:]_block_invoke_2
- ___62-[BRNotificationReceiver disableUpdatesFromIPCBeforeStitching]_block_invoke
- ___64-[BRQueryStitch _enableUpdatesFromIPCAfterStitchingOnAllQueries]_block_invoke
- ___67-[BRNotificationReceiver watchUbiquitousScopes:bundleID:predicate:]_block_invoke
- ___68-[BRNotificationReceiver _watchUbiquitousScopes:bundleID:predicate:]_block_invoke
- ___78-[BRQueryItemProgressObserver observeValueForKeyPath:ofObject:change:context:]_block_invoke
- ___block_descriptor_32_e39_v32?0"NSString"8"NSDictionary"16^B24l
- ___block_descriptor_32_e61_v32?0"BRNotificationReceiver"8"NSArray"16"NSDictionary"24l
- ___block_descriptor_40_e8_32s_e17_v16?0"NSArray"8l
- ___block_descriptor_40_e8_32s_e21_v16?0"BRQueryItem"8l
- ___block_descriptor_40_e8_32s_e61_v32?0"BRNotificationReceiver"8"NSArray"16"NSDictionary"24l
- ___block_descriptor_44_e8_32bs_e5_v8?0l
- ___block_descriptor_48_e8_32s40bs_e26_?<v?>16?0"NSProgress"8l
- ___block_descriptor_48_e8_32s40bs_e8_v12?0i8l
- ___block_descriptor_48_e8_32s40s_e61_v32?0"BRNotificationReceiver"8"NSArray"16"NSDictionary"24l
- ___block_descriptor_48_e8_32s40s_e86_v32?0"<BRItemNotificationSending><NSXPCProxyCreating>"8"NSDictionary"16"NSError"24l
- ___block_descriptor_56_e8_32s40r48r_e28_v24?0"FPItem"8"NSError"16l
- ___block_descriptor_56_e8_32s40s48r_e46_v24?0"BRXPCAutomaticErrorProxy"8"NSError"16l
- ___block_descriptor_56_e8_32s40s48r_e5_v8?0l
- ___block_descriptor_56_e8_32s40s48r_e8_v12?0i8l
- ___block_descriptor_56_e8_32s40s48s_e8_v12?0i8l
- ___block_descriptor_56_e8_32s40s_e5_v8?0l
- ___block_descriptor_66_e8_32s40s48bs56r_e36_v32?0"NSString"8B16B20"NSError"24l
- ___copy_helper_block_e8_32s40s48b56r
- ___fileProgressSubscribeQueue_block_invoke
- __block_literal_global.187
- __block_literal_global.25
- __block_literal_global.273
- __block_literal_global.288
- __block_literal_global.294
- __block_literal_global.428
- __block_literal_global.440
- __block_literal_global.465
- __block_literal_global.468
- __block_literal_global.48
- __block_literal_global.491
- __block_literal_global.552
- __block_literal_global.554
- __block_literal_global.562
- __block_literal_global.564
- __block_literal_global.61
- __block_literal_global.622
- __block_literal_global.703
- __os_feature_enabled_impl
- _block_invoke_2.__personaOnceToken
- _block_invoke_2.__personalPersona
- _dispatch_async_with_logs
- _fileProgressSubscribeQueue
- _kCFURLNameKey
- _kMDQueryHasUpdateNotification
- _notify_is_valid_token
- _objc_msgSend$_collectUpdates:
- _objc_msgSend$_creationDone
- _objc_msgSend$_deletionDone
- _objc_msgSend$_enableUpdatesFromIPCAfterStitchingOnAllQueries
- _objc_msgSend$_invalidateAndNotify:
- _objc_msgSend$_obtainNotificationSenderFromDaemon
- _objc_msgSend$_processChanges:
- _objc_msgSend$_processUpdates
- _objc_msgSend$_receiveUpdates:
- _objc_msgSend$_renameDone
- _objc_msgSend$_sendHasUpdateNotificationIfNeeded
- _objc_msgSend$_signalSourceIfNeeded
- _objc_msgSend$_stopObserving
- _objc_msgSend$_subscribe
- _objc_msgSend$_watchUbiquitousScopes:bundleID:predicate:
- _objc_msgSend$addNotification:asDead:
- _objc_msgSend$addSubscriberForFileURL:usingBlock:
- _objc_msgSend$boostPriority:
- _objc_msgSend$br_isSideFaultName
- _objc_msgSend$br_isStrictlyInSyncedLocation
- _objc_msgSend$dequeue:block:
- _objc_msgSend$disableUpdatesFromIPCBeforeStitching
- _objc_msgSend$done
- _objc_msgSend$enableUpdatesFromIPCAfterStitching
- _objc_msgSend$fetchItemForItemID:completionHandler:
- _objc_msgSend$flush
- _objc_msgSend$folderID
- _objc_msgSend$getItemUpdateSenderWithReceiver:reply:
- _objc_msgSend$initWithArray:copyItems:
- _objc_msgSend$initWithItem:
- _objc_msgSend$initWithObjects:
- _objc_msgSend$initWithQuery:
- _objc_msgSend$invalidateAndNotify:
- _objc_msgSend$isDownloadActive
- _objc_msgSend$isFolderOrAliasID
- _objc_msgSend$isInternalBuild
- _objc_msgSend$isPreCrash
- _objc_msgSend$isUploadActive
- _objc_msgSend$item
- _objc_msgSend$mergeProgressUpdate:
- _objc_msgSend$networkDidChangeReachabilityStatusTo:
- _objc_msgSend$notificationReceiverDidReceiveNotifications:
- _objc_msgSend$notificationsReceiverDidFinishGathering:
- _objc_msgSend$notificationsReceiverDidInvalidate:
- _objc_msgSend$notificationsReceiverDidReceiveNotificationsBatch:
- _objc_msgSend$pendingCount
- _objc_msgSend$performAsyncOnReceiver:
- _objc_msgSend$receiveStitchingUpdates:
- _objc_msgSend$receiver
- _objc_msgSend$removeObserver:forKeyPath:context:
- _objc_msgSend$setIsPreCrash:
- _objc_msgSend$setQueue:
- _objc_msgSend$setReceiver:
- _objc_msgSend$suspend
- _objc_msgSend$watchItemAtURL:options:gatherReply:
- _objc_msgSend$watchItemsNamesPrefixedBy:inScopes:appLibraryIDs:gatherReply:
- _objc_msgSend$watchScopes:appLibraryIDs:gatherReply:
- _objc_msgSend$watchScopes:gatherReply:
- _objc_retainAutoreleaseReturnValue
- fileProgressSubscribeQueue.cold.1
- fileProgressSubscribeQueue.fileProgressSubscribeQueue
- fileProgressSubscribeQueue.onceToken

```
