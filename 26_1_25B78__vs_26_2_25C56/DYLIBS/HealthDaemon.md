## HealthDaemon

> `/System/Library/PrivateFrameworks/HealthDaemon.framework/Versions/A/HealthDaemon`

```diff

-6200.2.14.0.0
-  __TEXT.__text: 0x803b70
+6200.3.10.0.0
+  __TEXT.__text: 0x8045a0
   __TEXT.__auth_stubs: 0x4490
-  __TEXT.__objc_methlist: 0x432cc
-  __TEXT.__const: 0x1de9c
-  __TEXT.__cstring: 0x7c0fd
+  __TEXT.__objc_methlist: 0x4330c
+  __TEXT.__const: 0x1de8c
+  __TEXT.__cstring: 0x7c105
   __TEXT.__constg_swiftt: 0x145c
   __TEXT.__swift5_typeref: 0xbb9
   __TEXT.__swift5_builtin: 0x50

   __TEXT.__swift5_proto: 0x100
   __TEXT.__swift5_protos: 0x1c
   __TEXT.__swift5_capture: 0x4d8
-  __TEXT.__oslogstring: 0x3eca7
+  __TEXT.__oslogstring: 0x3efab
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_assocty: 0xf0
   __TEXT.__swift_as_entry: 0x48
   __TEXT.__swift_as_ret: 0x60
   __TEXT.__gcc_except_tab: 0x37f10
   __TEXT.__ustring: 0x70
-  __TEXT.__unwind_info: 0x1c8b8
+  __TEXT.__unwind_info: 0x1c8c0
   __TEXT.__eh_frame: 0x2308
   __TEXT.__objc_classname: 0xc468
-  __TEXT.__objc_methname: 0x8cd51
-  __TEXT.__objc_methtype: 0x16779
-  __TEXT.__objc_stubs: 0x4eaa0
+  __TEXT.__objc_methname: 0x8ce45
+  __TEXT.__objc_methtype: 0x1684e
+  __TEXT.__objc_stubs: 0x4eb00
   __DATA_CONST.__got: 0x5420
   __DATA_CONST.__const: 0xbf78
   __DATA_CONST.__objc_classlist: 0x29a0
   __DATA_CONST.__objc_catlist: 0x4a0
   __DATA_CONST.__objc_protolist: 0x990
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x197c0
+  __DATA_CONST.__objc_selrefs: 0x197e8
   __DATA_CONST.__objc_protorefs: 0x1d8
   __DATA_CONST.__objc_superrefs: 0x1d58
   __DATA_CONST.__objc_arraydata: 0x84a0

   __AUTH_CONST.__auth_ptr: 0x398
   __AUTH_CONST.__const: 0x22e08
   __AUTH_CONST.__cfstring: 0x3cae0
-  __AUTH_CONST.__objc_const: 0x7c7a0
+  __AUTH_CONST.__objc_const: 0x7c810
   __AUTH_CONST.__objc_arrayobj: 0x1ed8
   __AUTH_CONST.__objc_intobj: 0x3dc8
   __AUTH_CONST.__objc_doubleobj: 0x3c0
   __AUTH_CONST.__objc_dictobj: 0x118
   __AUTH.__objc_data: 0xcef0
   __AUTH.__data: 0x738
-  __DATA.__objc_ivar: 0x42e8
+  __DATA.__objc_ivar: 0x42ec
   __DATA.__data: 0x7fb8
   __DATA.__common: 0x24
   __DATA.__bss: 0x18a0
-  __DATA_DIRTY.__objc_ivar: 0xe54
+  __DATA_DIRTY.__objc_ivar: 0xe5c
   __DATA_DIRTY.__objc_data: 0xe1f0
   __DATA_DIRTY.__data: 0x200
   __DATA_DIRTY.__bss: 0x380

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 1B1E23AB-2F39-3934-A715-105EE3A13255
-  Functions: 34588
-  Symbols:   70401
+  UUID: 75453826-F416-3873-89CF-70DD737385D0
+  Functions: 34593
+  Symbols:   70410
   CStrings:  0
 
Symbols:
+ -[HDMirroredWorkoutSessionServer _flushPendingClientUpdates]
+ -[HDMirroredWorkoutSessionServer cancelDisconnectTimerIfNeeded]
+ -[HDMirroredWorkoutSessionServer disconnectFromRemoteTimerFired]
+ .str.301
+ OBJC_IVAR_$_HDMirroredWorkoutAnalyticsCollector._lock
+ _OBJC_$_PROP_LIST_HDCloudSyncStatusProvider.449
+ __100+[HDAlarmEventEntity deleteAllAlarmEventsWithClientIdentifier:transaction:enumerationHandler:error:]_block_invoke.332
+ __100+[HDDataTypeSourceOrderEntity _updateOrderedSourcesForType:profile:transaction:error:updateHandler:]_block_invoke.357
+ __100+[HDDataTypeSourceOrderEntity _updateOrderedSourcesForType:profile:transaction:error:updateHandler:]_block_invoke_2.358
+ __100+[HDDeletedSampleEntity _deletedSamplesInProfile:queryStringBlock:bindingBlock:limit:error:handler:]_block_invoke.371
+ __100-[HDNotificationInstructionDeletedObjectNotInDatabaseCriteria isValidWithDatabaseTransaction:error:]_block_invoke.314
+ __100-[HDStaticSyncImportTask _queue_importStaticSyncChangesFromDirectory:syncStore:progress:completion:]_block_invoke.477
+ __101+[HDWorkoutBuilderAssociatedObjectEntity enumerateAssociatedUUIDsForBuilder:transaction:error:block:]_block_invoke.319
+ __101+[HDWorkoutBuilderAssociatedObjectEntity enumerateAssociatedUUIDsForBuilder:transaction:error:block:]_block_invoke_2.320
+ __101-[HDCloudSyncVerifyAttachmentManagementRecordOperation _modifyCloudKitAndFinishWithManagementRecord:]_block_invoke.308
+ __101-[HDSampleAggregateCacheStore _enumerateForInterval:cachedClass:nowDate:calendar:error:cacheHandler:]_block_invoke.320
+ __101-[HDSampleAggregateCacheStore _enumerateForInterval:cachedClass:nowDate:calendar:error:cacheHandler:]_block_invoke.324
+ __102+[HDAssociationSyncEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.312
+ __102+[HDRaceRouteClusterEntity _insertRacingCluster:routeSnapshot:syncIdentity:transaction:profile:error:]_block_invoke.381
+ __102+[HDSampleSyncEntity _predicateForSampleAgeWithMaximumObjectAgeByType:defaultMaxAge:sessionStartDate:]_block_invoke.430
+ __102-[HDDaemonSyncEngine _performSyncTransactionForSession:store:anchorRangeMap:transactionContext:error:]_block_invoke.491
+ __102-[HDDaemonSyncEngine _performSyncTransactionForSession:store:anchorRangeMap:transactionContext:error:]_block_invoke.494
+ __103+[HDRaceRouteClusterEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.499
+ __103+[HDRaceRouteClusterEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.502
+ __103-[HDCloudSyncSharedSummaryPushPrepareOperation _pendingAndAcceptedParticipantRecordsInZone:completion:]_block_invoke.311
+ __103-[HDExtendedDatabaseTransaction initWithDatabase:context:transactionTimeout:continuationTimeout:error:]_block_invoke.328
+ __103-[HDExtendedDatabaseTransaction initWithDatabase:context:transactionTimeout:continuationTimeout:error:]_block_invoke.329
+ __103-[HDProtectedDataOperation _notifyDelegateToPerformWorkWithDatabase:accessibilityAssertion:completion:]_block_invoke.374
+ __104-[HDCloudSyncDeleteEmptyZonesOperation _validateZonesAreEmptyWithDeletionCandidates:container:database:]_block_invoke.314
+ __104-[HDCloudSyncDeleteEmptyZonesOperation _validateZonesAreEmptyWithDeletionCandidates:container:database:]_block_invoke.318
+ __104-[HDCloudSyncDeleteEmptyZonesOperation _validateZonesAreEmptyWithDeletionCandidates:container:database:]_block_invoke.326
+ __104-[HDCloudSyncPullChangeRecordOperation _continuationForFetchedRecord:recordID:inMemoryAsset:fetchError:]_block_invoke.323
+ __104-[HDCloudSyncPullChangeRecordOperation _continuationForFetchedRecord:recordID:inMemoryAsset:fetchError:]_block_invoke.324
+ __104-[HDCloudSyncPullChangeRecordOperation _continuationForFetchedRecord:recordID:inMemoryAsset:fetchError:]_block_invoke.325
+ __105+[HDMedicalUserDomainConceptEntity _tombstoneOldUnmappedUDCsWithProfile:transaction:nowDate:limit:error:]_block_invoke.363
+ __105-[HDDatabaseValidationTaskServer remote_validateDatabase:clientCompletionHandler:errorHandlerIdentifier:]_block_invoke.302
+ __105-[HDDatabaseValidationTaskServer remote_validateDatabase:clientCompletionHandler:errorHandlerIdentifier:]_block_invoke.304
+ __105-[HDHealthStoreServer _saveValidatedDataObjects:skipInsertionFilter:transactionIdentifier:final:handler:]_block_invoke.415
+ __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke.312
+ __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke.324
+ __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke.325
+ __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke.329
+ __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke_2.321
+ __106-[HDActivitySummaryBuilder _enumerateActivitySummariesAndCachesWithPredicate:largestAnchor:error:handler:]_block_invoke.316
+ __106-[HDBackgroundFeatureDeliveryManager periodicCountryMonitor:didFetchISOCountryCode:countryCodeProvenance:]_block_invoke.349
+ __106-[HDCloudSyncPipelineStageSharedSummaryAddParticipant _addParticipantWithLookupInfo:ownerName:ownerEmail:]_block_invoke.331
+ __106-[HDCloudSyncPipelineStageSharedSummaryAddParticipant _addParticipantWithLookupInfo:ownerName:ownerEmail:]_block_invoke.334
+ __106-[HDCloudSyncPipelineStageSharedSummaryAddParticipant _addParticipantWithLookupInfo:ownerName:ownerEmail:]_block_invoke.336
+ __107+[HDKeyValueEntity _validateModificationDatePolicyWithKey:domain:category:modificationDate:database:error:]_block_invoke.416
+ __107+[HDObjectAuthorizationEntity authorizationRecordsForSamples:sourceEntity:sessionIdentifier:profile:error:]_block_invoke.401
+ __107+[HDRaceRouteClusterEntity _pruneRaceRouteClustersFromWorkoutClusterUUID:eligibleEntity:transaction:error:]_block_invoke.444
+ __107+[HDTypedAssociationSyncEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.314
+ __107-[HDAppSubscriptionManager _updateSubscriptionsBasedOnBARSwitchState:lastLaunchTimes:dataCode:anchor:type:]_block_invoke.329
+ __107-[HDCloudSyncPipelineStagePush _requiresFullSyncWithStagingStore:pushStores:reason:shardResponsible:error:]_block_invoke.325
+ __107-[HDDemoDataFoodSampleGenerator generateObjectsForDemoPerson:fromTime:toTime:currentDate:objectCollection:]_block_invoke.379
+ __107-[HDNanoSyncManager _queue_performNextProactiveSyncWithRemainingDevices:accessibilityAssertion:completion:]_block_invoke.722
+ __108+[HDCloudSyncStoreEntity storeIdentifiersForOwnerIdentifier:containerIdentifier:syncIdentity:profile:error:]_block_invoke.387
+ __108-[HDDatabaseValidationTaskServer remote_validateEntitiesWithClientCompletionHandler:errorHandlerIdentifier:]_block_invoke.308
+ __108-[HDIngestDeviceKeyValueEntriesOperation _pullDeviceKeyValueEntriesForProfile:repository:transaction:error:]_block_invoke.309
+ __109+[HDDeletedSampleEntity enumerateDeletedSamplesInProfile:createdOnOrAfter:createdBefore:limit:error:handler:]_block_invoke.356
+ __109+[HDLogicalSourceOrderSyncEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.442
+ __109-[HDKeyValueDomain(WristTemperatureIdentifiers) _wristTemperatureResolvedSourceIdentifiersBySourceIdentifier]_block_invoke.309
+ __109-[HDSecondaryDevicePairingAgentTaskServer remote_tearDownHealthSharingWithTinkerDeviceWithNRUUID:completion:]_block_invoke.354
+ __109-[HDUserCharacteristicsManager _setUserCharacteristic:forType:shouldInsertSample:updateProfileAndSync:error:]_block_invoke.359
+ __109-[HDUserCharacteristicsManager _setUserCharacteristic:forType:shouldInsertSample:updateProfileAndSync:error:]_block_invoke.363
+ __110+[HDDeviceKeyValueStorageEntryEntity enumerateAllEntriesForSyncIdentity:transaction:error:enumerationHandler:]_block_invoke.347
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.427
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.428
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.434
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.441
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.429
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.437
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.445
+ __110-[HDAuthorizationManager filteredAuthorizedObjectsForClient:anchor:bundleIdentifier:clientEntitlements:error:]_block_invoke.631
+ __110-[HDWorkoutEffortRelationshipQueryServer associationsUpdatedForObject:subObject:type:behavior:objects:anchor:]_block_invoke.326
+ __111+[HDQuantitySampleValueEnumerator orderedQuantityValuesBySeriesForPredicate:transaction:options:error:handler:]_block_invoke.303
+ __111-[HDDatabase takeAccessibilityAssertionWithOwnerIdentifier:contextType:timeout:shouldPerformTransaction:error:]_block_invoke.587
+ __111-[HDWatchSettingsReconciliationManager _queue_applyReconciledValueFromSettingValues:forSettingKeys:completion:]_block_invoke.329
+ __111-[HDWatchSettingsReconciliationManager _queue_applyReconciledValueFromSettingValues:forSettingKeys:completion:]_block_invoke.331
+ __111-[HDWorkoutBuilderStatisticsDataSource collectionCalculator:queryForInterval:error:sampleHandler:mergeHandler:]_block_invoke.310
+ __112+[HDUserDomainConceptEntity _enumerateLinkCollectionsContainingTargetUUID:transaction:error:enumerationHandler:]_block_invoke.498
+ __112-[HDDatabasePruningCoordinator _pruneProfilesWithIdentifiers:takeAccessibilityAssertion:shouldDefer:completion:]_block_invoke.328
+ __112-[HDStatisticsCollectionCalculatorDefaultDataSource addValuesForQuantitySamples:calculator:includeSeries:error:]_block_invoke.318
+ __113-[HDSeriesQuantityDataAggregator aggregateForState:collector:device:requestedAggregationDate:mode:options:error:]_block_invoke.331
+ __113-[HDSeriesQuantityDataAggregator aggregateForState:collector:device:requestedAggregationDate:mode:options:error:]_block_invoke.333
+ __113-[HDSeriesQuantityDataAggregator aggregateForState:collector:device:requestedAggregationDate:mode:options:error:]_block_invoke_2.323
+ __115+[HDObjectAuthorizationEntity _setObjectAuthorizationRecords:syncProvenance:syncIdentity:skipErrors:profile:error:]_block_invoke.350
+ __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.469
+ __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.472
+ __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.476
+ __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.477
+ __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke_2.473
+ __115-[HDCloudSyncHandleMissingManateeIdentityOperation _deleteZonesForLostManateeIdentitiesInZones:container:database:]_block_invoke.318
+ __115-[HDCloudSyncHandleMissingManateeIdentityOperation _deleteZonesForLostManateeIdentitiesInZones:container:database:]_block_invoke.320
+ __115-[HDCloudSyncHandleMissingManateeIdentityOperation _leaveSharesForLostManateeIdentitiesInZones:container:database:]_block_invoke.328
+ __116+[HDAttachmentReferenceEntity enumerateReferencesForAttachmentIdentifier:type:transaction:error:enumerationHandler:]_block_invoke.382
+ __116+[HDAttachmentReferenceEntity enumerateReferencesForAttachmentIdentifier:type:transaction:error:enumerationHandler:]_block_invoke.385
+ __116+[HDSampleEntity deleteSamplesWithTypes:sourceEntities:profile:recursiveDeleteAuthorizationBlock:completionHandler:]_block_invoke.362
+ __116+[HDSampleEntity deleteSamplesWithTypes:sourceEntities:profile:recursiveDeleteAuthorizationBlock:completionHandler:]_block_invoke_2.363
+ __116-[HDCloudSyncPushReferenceTombstonesOperation _generateTombstoneRecordsToPushAndReferencesRecordsToDeleteWithError:]_block_invoke.304
+ __116-[HDSummarySharingEntryManager updateEntryWithUUID:authorizationsToAdd:authorizationsToDelete:deleteOnCommit:error:]_block_invoke.322
+ __117+[HDCachedCKDatabaseEntity entityForContainerIdentifier:databaseScope:userRecordName:transaction:shouldCreate:error:]_block_invoke.348
+ __117+[HDLogicalSourceEntity lookUpOrCreateLogicalSourceWithBundleIdentifier:owningAppBundleIdentifier:transaction:error:]_block_invoke.360
+ __117+[HDLogicalSourceEntity lookUpOrCreateLogicalSourceWithBundleIdentifier:owningAppBundleIdentifier:transaction:error:]_block_invoke.361
+ __117+[HDLogicalSourceEntity lookUpOrCreateLogicalSourceWithBundleIdentifier:owningAppBundleIdentifier:transaction:error:]_block_invoke.363
+ __117-[HDAnalyticsSubmissionCoordinator(Database) database_reportJournalMergeActivityResult:duration:interruptions:error:]_block_invoke.434
+ __117-[HDCloudSyncFetchRecordsOperation _receivedLimitExceededError:fetchingRecordsWithIDs:container:database:completion:]_block_invoke.317
+ __117-[HDWorkoutSessionTaskServer didUpdateGeneratedTypesWithConfiguration:sampleTypes:dataSource:didUpdateActivity:date:]_block_invoke.471
+ __118-[HDClientDataCollectionTaskServer _queue_insertDatums:device:metadata:options:batchUUID:registrationUUID:completion:]_block_invoke.350
+ __119-[HDInsertSharedSummaryTransactionOperation _persistRecordsWithRepository:transactionRecord:summaryRecords:completion:]_block_invoke.340
+ __120-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSave:recordIDsToDelete:localEntries:protectionCategory:error:]_block_invoke.334
+ __120-[HDCloudSyncSharedSummaryPushPruningOperation _findTransactionsToDelete:existingTransactionRecordsByZoneID:completion:]_block_invoke.304
+ __120-[HDCloudSyncSharedSummaryPushPruningOperation _findTransactionsToDelete:existingTransactionRecordsByZoneID:completion:]_block_invoke.315
+ __120-[HDCloudSyncSharedSummaryPushPruningOperation _findTransactionsToDelete:existingTransactionRecordsByZoneID:completion:]_block_invoke.316
+ __120-[HDCloudSyncSharedSummaryPushPruningOperation _findTransactionsToDelete:existingTransactionRecordsByZoneID:completion:]_block_invoke_2.308
+ __120-[HDDatabaseMigrator(Emet) _insertDeletedObjectTombstoneWithUUID:provenanceIdentifier:deletionDate:insertedRowID:error:]_block_invoke.592
+ __122-[HDAuthorizationManager handleHealthConceptAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.510
+ __122-[HDSharingAuthorizationRecipientStoreServer sharingAuthorizationManager:didAddSharingAuthorizations:recipientIdentifier:]_block_invoke.302
+ __123-[HDDefaultAuthorizationSchemaProvider setAuthorizationStatuses:authorizationModes:bundleIdentifier:options:profile:error:]_block_invoke.323
+ __123-[HDSecondaryDevicePairingAgentTaskServer remote_performEndToEndCloudSyncWithNRDeviceUUID:syncParticipantFirst:completion:]_block_invoke.319
+ __123-[HDSecondaryDevicePairingAgentTaskServer remote_performEndToEndCloudSyncWithNRDeviceUUID:syncParticipantFirst:completion:]_block_invoke.327
+ __123-[HDSecondaryDevicePairingAgentTaskServer remote_performEndToEndCloudSyncWithNRDeviceUUID:syncParticipantFirst:completion:]_block_invoke.331
+ __123-[HDSecondaryDevicePairingAgentTaskServer remote_performEndToEndCloudSyncWithNRDeviceUUID:syncParticipantFirst:completion:]_block_invoke.333
+ __123-[HDSecondaryDevicePairingAgentTaskServer remote_requestTinkerSharingOptInWithGuardianDisplayName:NRDeviceUUID:completion:]_block_invoke.308
+ __124+[HDAttachmentReferenceEntity enumerateReferencesForObjectIdentifier:schemaIdentifier:transaction:error:enumerationHandler:]_block_invoke.376
+ __124-[HDDatabasePruningTask enqueueMaintenanceOperationOnCoordinator:takeAccessibilityAssertion:nowDate:shouldDefer:completion:]_block_invoke.311
+ __125+[HDAssociationEntity _findAssociationEntryWithParentID:childID:type:behavior:destinationSubObjectID:deleted:database:error:]_block_invoke.467
+ __125+[HDCachedCKRecordZoneEntity requiresFetchForZoneWithContainerIdentifier:databaseScope:zoneName:ownerName:transaction:error:]_block_invoke.361
+ __125-[HDSharingAuthorizationRecipientStoreServer sharingAuthorizationManager:didRemoveSharingAuthorizations:recipientIdentifier:]_block_invoke.306
+ __125-[HDStatisticsCollectionCalculatorRelativeDataSource collectionCalculator:queryForInterval:error:sampleHandler:mergeHandler:]_block_invoke.303
+ __126+[HDCachedSecureCKRecordEntity deleteRecordWithContainerIdentifier:databaseScope:zoneName:ownerName:recordName:profile:error:]_block_invoke.387
+ __126-[HDHealthStoreServer _saveDataObjects:sourceEntity:sourceVersion:skipInsertionFilter:databaseAssertion:handler:creationDate:]_block_invoke.438
+ __126-[HDLiveWorkoutDataSource workoutDataDestination:didUpdateGeneratedTypesWithConfiguration:sampleTypes:didUpdateActivity:date:]_block_invoke.447
+ __127+[HDKeyValueEntity _insertValues:forKeys:modificationDates:domain:category:provenance:syncIdentity:updatePolicy:profile:error:]_block_invoke.420
+ __127-[HDClientAuthorizationOracle(Privileged) _queue_beginAuthorizationRequestDelegateTransactionWithSessionIdentifier:completion:]_block_invoke.533
+ __127-[HDStatisticsCollectionCalculatorAttenuatedDataSource collectionCalculator:queryForInterval:error:sampleHandler:mergeHandler:]_block_invoke.303
+ __127-[_HDQuantitySampleSeriesEntityEncoder generateCodableRepresentationsForHFDKey:sample:maxBytesPerRepresentation:error:handler:]_block_invoke.718
+ __130+[HDDeviceKeyValueStorageEntryEntity setData:forKey:domain:deviceContextID:syncEntityIdentity:modificationDate:transaction:error:]_block_invoke.360
+ __130-[HDDatabaseChangesQueryServer _queue_detailedChangeUsingAnchorIndexStrategyForType:sinceAnchor:hasUnfrozenSeries:database:error:]_block_invoke.337
+ __132-[HDDemoDataActivitySampleGenerator _generateWorkoutDataWithHeartRates:recoveryHeartRates:objectCollection:demoPerson:workoutState:]_block_invoke.818
+ __133-[HDClientAuthorizationOracle enqueueAuthorizationRequestToWriteTypes:readTypes:authorizationNeededHandler:requestCompletionHandler:]_block_invoke.448
+ __134+[HDCachedCKRecordEntity enumerateRecordIDsWithContainerIdentifier:databaseScope:zoneName:ownerName:profile:error:enumerationHandler:]_block_invoke.352
+ __134+[HDDataEntity deleteDataObjects:restrictedSourceEntities:failIfNotFound:profile:recursiveDeleteAuthorizationBlock:completionHandler:]_block_invoke.499
+ __134-[HDAuthorizationManager _authorizationRequestStatusForClientBundleIdentifier:writeTypes:readTypes:updateAuthorizationStatuses:error:]_block_invoke.422
+ __135-[HDNanoSyncManager _queue_synchronizeWithOptions:restoreMessagesSentHandler:targetSyncStore:reason:accessibilityAssertion:completion:]_block_invoke.520
+ __135-[HDNanoSyncManager _queue_synchronizeWithOptions:restoreMessagesSentHandler:targetSyncStore:reason:accessibilityAssertion:completion:]_block_invoke.528
+ __136+[HDLocationSeriesSampleEntity _updateFrozenEntityToMatchReplacedUnfrozenEntity:unfrozenSeriesUUID:unfrozenSeriesHFDKey:database:error:]_block_invoke.368
+ __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.351
+ __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.352
+ __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.355
+ __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.358
+ __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.359
+ __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.362
+ __140-[HDAuthorizationManager enqueueObjectAuthorizationRequestForBundleIdentifier:context:promptIfNeeded:authorizationNeededHandler:completion:]_block_invoke.467
+ __142+[HDRaceRouteLocationSeriesEntity enumerateRoutePointsForSeries:timestampAnchor:limit:startDuration:finishDuration:transaction:error:handler:]_block_invoke.348
+ __146-[HDDataManager insertDataObjects:withProvenance:creationDate:skipInsertionFilter:updateSourceOrder:resolveAssociations:transactionContext:error:]_block_invoke.322
+ __147+[HDDataExternalSyncIdentifierEntity populateSyncInfoForLocalSourceID:externalSyncObjectCode:syncIdentifier:deleted:database:objectIDOut:errorOut:]_block_invoke.364
+ __150-[HDHealthStoreServer _queue_insertObjects:sourceEntity:sourceVersionOverride:shouldJournal:skipInsertionFilter:databaseAssertion:error:creationDate:]_block_invoke.446
+ __150-[HDHealthStoreServer _queue_insertObjects:sourceEntity:sourceVersionOverride:shouldJournal:skipInsertionFilter:databaseAssertion:error:creationDate:]_block_invoke_2.447
+ __151-[HDCloudSyncSharedSummaryParticipantProfileCreationOperation _createProfileWithUUID:contactIdentifier:firstName:lastName:ownerParticipant:completion:]_block_invoke.304
+ __151-[HDCloudSyncSharedSummaryParticipantProfileCreationOperation _createProfileWithUUID:contactIdentifier:firstName:lastName:ownerParticipant:completion:]_block_invoke.305
+ __154+[HDUserDomainConceptEducationContentSectionEntity enumerateLocalizedEducationContentSectionsWithEducationContentID:transaction:error:enumerationHandler:]_block_invoke.331
+ __158-[HDCloudSyncSharedSummaryPushOperation performSharedSummaryPushWithTransactions:pendingAndAcceptedParticipants:authorizationIdentifiers:privateMetadataZone:]_block_invoke.314
+ __158-[HDCloudSyncSharedSummaryPushOperation performSharedSummaryPushWithTransactions:pendingAndAcceptedParticipants:authorizationIdentifiers:privateMetadataZone:]_block_invoke.319
+ __158-[HDCloudSyncSharedSummaryPushOperation performSharedSummaryPushWithTransactions:pendingAndAcceptedParticipants:authorizationIdentifiers:privateMetadataZone:]_block_invoke.322
+ __160+[HDAssociationEntity _bulkInsertEntriesWithParentUUID:childIDs:provenance:syncIdentity:type:behavior:creationDate:destinationSubObjectReference:profile:error:]_block_invoke.456
+ __162+[HDWorkoutZonesAssociationEntity _insertAssociationsForZonesSamplesWithUUIDs:withWorkoutUUID:syncProvenance:syncIdentity:ignoreDeletedObjects:transaction:error:]_block_invoke.344
+ __185-[HDWorkoutTrainingLoadDataSource _queryEffortSampleValuesForWorkoutUUID:workoutPID:workoutStartDate:workoutEndDate:workoutActivityType:workoutDuration:sourceID:activity:sampleHandler:]_block_invoke.334
+ __185-[HDWorkoutTrainingLoadDataSource _queryEffortSampleValuesForWorkoutUUID:workoutPID:workoutStartDate:workoutEndDate:workoutActivityType:workoutDuration:sourceID:activity:sampleHandler:]_block_invoke.336
+ __186-[HDCloudSyncSharedSummaryPushOperation createRecordsToSaveWithTransactions:transactionRecords:participantZoneID:participant:authorizationIdentifiers:allRecordsToSave:zoneIDs:taskGroup:]_block_invoke.326
+ __191+[HDAssociationEntity _insertEntriesWithParentUUID:childUUIDsData:provenance:syncIdentity:type:behavior:deleted:creationDate:destinationSubObjectReference:lastInsertedEntityID:context:error:]_block_invoke.441
+ __208-[HDQuantityDistributionQueryServer _attenuatedSampleWalkBlockUsingDateIntervals:sqlitePredicate:dataFactor:distributionCalculator:computeAverageAndDuration:calculatorForAverageAndDuration:attenuationEngine:]_block_invoke.323
+ __214-[HDQuantityDistributionQueryServer _standardSampleWalkBlockUsingDateIntervals:sqlitePredicate:dataFactor:distributionCalculator:computeAverageAndDuration:calculatorForAverageAndDuration:resolveOverlappingSamples:]_block_invoke.321
+ __235+[HDAssociationEntity _insertEntriesWithParentUUID:childUUIDsData:provenance:syncIdentity:type:behavior:deleted:creationDate:destinationSubObjectReference:enforceSameSource:permitPendingAssociations:profile:lastInsertedEntityID:error:]_block_invoke.449
+ __248+[HDDataProvenanceEntity insertOrLookupDataProvenanceForSyncProvenance:syncIdentity:originProductType:originSystemBuild:originOSVersion:localProductType:localSystemBuild:sourceVersion:timeZoneName:sourceID:deviceID:contributorID:transaction:error:]_block_invoke.405
+ __248+[HDDataProvenanceEntity insertOrLookupDataProvenanceForSyncProvenance:syncIdentity:originProductType:originSystemBuild:originOSVersion:localProductType:localSystemBuild:sourceVersion:timeZoneName:sourceID:deviceID:contributorID:transaction:error:]_block_invoke.406
+ __248+[HDDataProvenanceEntity insertOrLookupDataProvenanceForSyncProvenance:syncIdentity:originProductType:originSystemBuild:originOSVersion:localProductType:localSystemBuild:sourceVersion:timeZoneName:sourceID:deviceID:contributorID:transaction:error:]_block_invoke.408
+ __257+[HDAuthorizationEntity _insertAuthorizationWithSourceIdentifier:dataTypeCode:authorizationStatus:authorizationRequest:authorizationMode:modificationDate:currentDate:syncProvenance:syncIdentity:objectAnchor:modificationEpoch:options:profile:database:error:]_block_invoke.430
+ __257+[HDAuthorizationEntity _insertAuthorizationWithSourceIdentifier:dataTypeCode:authorizationStatus:authorizationRequest:authorizationMode:modificationDate:currentDate:syncProvenance:syncIdentity:objectAnchor:modificationEpoch:options:profile:database:error:]_block_invoke_2.431
+ __28-[HDDevicePowerMonitor init]_block_invoke.309
+ __28-[HDDevicePowerMonitor init]_block_invoke.313
+ __32-[HDBiomeInterface sleepFocusOn]_block_invoke.307
+ __32-[HDCloudSyncZone removeRecord:]_block_invoke.350
+ __32-[HDCloudSyncZone removeRecord:]_block_invoke.354
+ __32-[HDCloudSyncZone removeRecord:]_block_invoke.358
+ __32-[HDCloudSyncZone removeRecord:]_block_invoke.362
+ __32-[HDDaemon _setUpSignalHandlers]_block_invoke.440
+ __35-[HDDeviceQueryServer _queue_start]_block_invoke.306
+ __35-[HDDeviceQueryServer _queue_start]_block_invoke_2.317
+ __36-[HDCacheDeleteCoordinator activate]_block_invoke.305
+ __36-[HDCacheDeleteCoordinator activate]_block_invoke.306
+ __36-[HDCacheDeleteCoordinator activate]_block_invoke.308
+ __36-[HDCloudSyncCompoundOperation main]_block_invoke.313
+ __36-[HDCloudSyncPipelineStagePull main]_block_invoke.313
+ __36-[HDCloudSyncPipelineStagePush main]_block_invoke.313
+ __37-[HDCloudSyncPushStoreOperation main]_block_invoke.328
+ __37-[HDCloudSyncStateSyncOperation main]_block_invoke.310
+ __37-[HDDatabase _mergeSecondaryJournals]_block_invoke.611
+ __38-[HDDaemon _setupMemoryWarningHandler]_block_invoke.480
+ __38-[HDDaemon _setupMemoryWarningHandler]_block_invoke.483
+ __38-[HDNanoSyncManager invalidateAndWait]_block_invoke.320
+ __39-[HDCloudSyncCreateZonesOperation main]_block_invoke.308
+ __39-[HDCloudSyncCreateZonesOperation main]_block_invoke.314
+ __39-[HDIDSPersistentDictionary didCancel:]_block_invoke.447
+ __39-[HDQueryManager diagnosticDescription]_block_invoke.358
+ __40-[HDCloudSyncAcceptSharesOperation main]_block_invoke.307
+ __40-[HDDataProvenanceManager _loadDefaults]_block_invoke.322
+ __40-[HDDataProvenanceManager _loadDefaults]_block_invoke.326
+ __40-[HDWorkoutSessionServer setTaskServer:]_block_invoke.585
+ __41-[HDCloudSyncCachedZone addRecord:error:]_block_invoke.384
+ __41-[HDCloudSyncIgnoredErrorsOperation main]_block_invoke.315
+ __41-[HDCloudSyncPipeline beginWithTaskTree:]_block_invoke.391
+ __41-[HDCloudSyncPipeline beginWithTaskTree:]_block_invoke.393
+ __41-[HDCloudSyncPipelineStageStateSync main]_block_invoke.311
+ __41-[HDProfile _notifyProfileReadyObservers]_block_invoke.380
+ __41-[HDProfile _notifyProfileReadyObservers]_block_invoke.384
+ __41-[HDProfile _notifyProfileReadyObservers]_block_invoke.385
+ __42-[HDCloudSyncDeleteSequenceOperation main]_block_invoke.307
+ __42-[HDCloudSyncDeleteSequenceOperation main]_block_invoke.308
+ __42-[HDCloudSyncLeaveAllSharesOperation main]_block_invoke.302
+ __42-[HDCloudSyncPullReferencesOperation main]_block_invoke.307
+ __42-[HDIDSPersistentDictionary objectForKey:]_block_invoke.360
+ __42-[HDProfileManager _loadSecondaryProfiles]_block_invoke.344
+ __43-[HDCloudSyncPipelineStageFetchShares main]_block_invoke.302
+ __43-[HDWorkoutBuilderServer _didUpdateEvents:]_block_invoke.661
+ __44-[HDAggregateDataCollector initWithProfile:]_block_invoke.445
+ __44-[HDCloudSyncOperation delegateToOperation:]_block_invoke.362
+ __44-[HDCloudSyncPullChangeRecordOperation main]_block_invoke.315
+ __44-[HDStaticSyncExportTask runWithCompletion:]_block_invoke.328
+ __45-[HDAppLauncher _queue_launchClientIfNeeded:]_block_invoke.311
+ __45-[HDCloudSyncCachedZone deleteZoneWithError:]_block_invoke.310
+ __45-[HDCloudSyncIgnoredErrorsPipelineStage main]_block_invoke.315
+ __45-[HDCloudSyncLookupParticipantOperation main]_block_invoke.307
+ __45-[HDCloudSyncParallelOperation addOperation:]_block_invoke.315
+ __45-[HDCloudSyncPrepareForSharingOperation main]_block_invoke.305
+ __45-[HDCloudSyncPushDeviceContextOperation main]_block_invoke.316
+ __45-[HDCloudSyncPushDeviceContextOperation main]_block_invoke.318
+ __45-[HDCloudSyncSharedSummaryPushOperation main]_block_invoke.302
+ __45-[HDHFDataStore _lock_restoreHFDFromArchive:]_block_invoke.414
+ __45-[HDWorkoutBuilderServer _didUpdateMetadata:]_block_invoke.649
+ __45-[HDWorkoutRouteDataSource elevationUpdated:]_block_invoke.430
+ __45-[HDWorkoutRouteDataSource elevationUpdated:]_block_invoke.434
+ __45-[HDWorkoutRouteDataSource elevationUpdated:]_block_invoke.438
+ __46-[HDCloudSyncCachedZone deleteRecordID:error:]_block_invoke.388
+ __46-[HDCloudSyncDeleteStoreOnChildOperation main]_block_invoke.302
+ __46-[HDCloudSyncDeleteStoreOnChildOperation main]_block_invoke.305
+ __46-[HDCloudSyncDisableSyncLocallyOperation main]_block_invoke.304
+ __46-[HDCloudSyncPushDeviceKeyValueOperation main]_block_invoke.312
+ __46-[HDCloudSyncShareToParticipantOperation main]_block_invoke.317
+ __46-[HDCloudSyncShareToParticipantOperation main]_block_invoke.319
+ __46-[HDCloudSyncShareToParticipantOperation main]_block_invoke.325
+ __46-[HDCloudSyncStatusProvider checkLastSyncDate]_block_invoke.346
+ __46-[HDCloudSyncStatusProvider checkLastSyncDate]_block_invoke.350
+ __46-[HDDaemon registerDaemonReadyObserver:queue:]_block_invoke.493
+ __46-[HDQueryManager startQueryServer:completion:]_block_invoke.316
+ __46-[HDSourceManager localDeviceSourceWithError:]_block_invoke.363
+ __46-[HDSyncIdentityManager profileDidInitialize:]_block_invoke.371
+ __46-[HDWorkoutSessionServer didBeginNewActivity:]_block_invoke.655
+ __46-[HDWorkoutSessionServer didBeginNewActivity:]_block_invoke.659
+ __46-[HDWorkoutSessionServer didBeginNewActivity:]_block_invoke_2.662
+ __46-[_HDAWDPeriodicAction _doIfWaitingWithError:]_block_invoke.357
+ __46-[_HDAWDPeriodicAction _doIfWaitingWithError:]_block_invoke.360
+ __47-[HDAgeGatingManager _registerForNotifications]_block_invoke.321
+ __47-[HDCloudSyncFinishOwnerTakeoverOperation main]_block_invoke.303
+ __47-[HDCloudSyncFinishOwnerTakeoverOperation main]_block_invoke.311
+ __47-[HDCloudSyncFinishOwnerTakeoverOperation main]_block_invoke.315
+ __47-[HDCloudSyncFinishOwnerTakeoverOperation main]_block_invoke.316
+ __47-[HDCloudSyncPipelineStageContextSyncPull main]_block_invoke.308
+ __47-[HDCloudSyncPipelineStageContextSyncPush main]_block_invoke.312
+ __47-[HDOTAFeatureAvailabilityManager daemonReady:]_block_invoke.321
+ __47-[HDWorkoutBuilderServer _didUpdateStatistics:]_block_invoke.710
+ __47-[HDWorkoutSessionServer _queue_generateError:]_block_invoke.768
+ __47-[HDWorkoutSessionServer _queue_generateEvent:]_block_invoke.762
+ __47-[HDWorkoutSessionServer _queue_generateEvent:]_block_invoke.765
+ __48+[HDServiceEntity allServicesWithProfile:error:]_block_invoke.368
+ __48-[HDCloudSyncCoordinator profileDidBecomeReady:]_block_invoke.350
+ __48-[HDCloudSyncPipeline _queue_runStage:taskTree:]_block_invoke.414
+ __48-[HDCloudSyncPipeline _queue_runStage:taskTree:]_block_invoke.418
+ __48-[HDWorkoutSessionServer _recoverPersistedState]_block_invoke.605
+ __48-[HDWorkoutSessionServer didEndCurrentActivity:]_block_invoke.667
+ __48-[HDWorkoutSessionServer syncSessionEvent:date:]_block_invoke.724
+ __49-[HDCloudSyncAddSharingParticipantOperation main]_block_invoke.321
+ __49-[HDCloudSyncAddSharingParticipantOperation main]_block_invoke.322
+ __49-[HDCloudSyncManager syncWithContext:completion:]_block_invoke.399
+ __49-[HDCloudSyncMarkAllOwnersDisabledOperation main]_block_invoke.305
+ __49-[HDCloudSyncPipelineStageLookupParticipant main]_block_invoke.306
+ __49-[HDCloudSyncPipelineStageSharedSummaryPull main]_block_invoke.307
+ __49-[HDCloudSyncRegisterSubscriptionsOperation main]_block_invoke.305
+ __49-[HDQuantitySeriesManager samplesJournaled:type:]_block_invoke.339
+ __49-[HDWorkoutSessionServer remoteSessionDidRecover]_block_invoke.729
+ __50+[HDSampleEntity objectInsertionFilterForProfile:]_block_invoke.455
+ __50-[HDAppSubscriptionManager profileDidBecomeReady:]_block_invoke.324
+ __50-[HDCloudSyncPipelineStageDisableSyncLocally main]_block_invoke.301
+ __50-[HDCloudSyncResetOperation _fetchDatabaseChanges]_block_invoke.311
+ __50-[HDDaemon registerDaemonActivatedObserver:queue:]_block_invoke.494
+ __50-[HDDataCollectionManager _dataCollectorBlacklist]_block_invoke.434
+ __51-[HDCloudSyncCloudState cloudStateByRemovingZones:]_block_invoke.314
+ __51-[HDQueryManager _lock_executeDatabaseAccessBlocks]_block_invoke.327
+ __52-[HDCloudSyncSharedSummaryPushPrepareOperation main]_block_invoke.301
+ __52-[HDDemoDataManager _queue_generateDemoDataIfNeeded]_block_invoke.306
+ __52-[HDDemoDataManager _queue_generateDemoDataIfNeeded]_block_invoke.325
+ __52-[HDLiveWorkoutDataSource addQuantities:dataSource:]_block_invoke.428
+ __52-[HDLiveWorkoutDataSource addQuantities:dataSource:]_block_invoke.432
+ __52-[HDLiveWorkoutDataSource addQuantities:dataSource:]_block_invoke_2.429
+ __52-[HDQueryManager _lock_startQueryServer:completion:]_block_invoke.321
+ __52-[HDSeriesBuilderServer _setClientState:completion:]_block_invoke.338
+ __52-[HDSeriesSampleEntity canAddDatumInDatabase:error:]_block_invoke.353
+ __52-[HDWorkoutBasicDataSource setSampleTypesToCollect:]_block_invoke.425
+ __52-[HDWorkoutBasicDataSource setSampleTypesToCollect:]_block_invoke.430
+ __52-[HDWorkoutLocationSmoother _queue_smoothNextSample]_block_invoke.399
+ __53+[HDCorrelationSampleEntity _objectsWithIDs:profile:]_block_invoke.310
+ __53+[HDUnitStringEntity storeUnitString:database:error:]_block_invoke.311
+ __53+[HDUnitStringEntity storeUnitString:database:error:]_block_invoke.313
+ __53-[HDCloudSyncResetOperation _deleteZonesWithZoneIDs:]_block_invoke.302
+ __53-[HDQuantitySeriesManager insertValues:series:error:]_block_invoke.309
+ __54+[HDDataEntity dataEntityForObject:transaction:error:]_block_invoke.509
+ __54-[HDCloudSyncCachedZone recordsForClass:error:filter:]_block_invoke.353
+ __54-[HDCloudSyncCachedZone recordsForClass:error:filter:]_block_invoke_2.354
+ __54-[HDDataManager _addTransactionInsertionCommitBlocks:]_block_invoke.334
+ __54-[HDDataManager _addTransactionInsertionCommitBlocks:]_block_invoke.336
+ __54-[HDDataManager _addTransactionInsertionCommitBlocks:]_block_invoke.337
+ __54-[HDLiveWorkoutDataSource addOtherSamples:dataSource:]_block_invoke.439
+ __54-[HDPeriodicCountryMonitor _processCountryCodeResult:]_block_invoke.360
+ __54-[HDUserCharacteristicsManager profileDidBecomeReady:]_block_invoke.381
+ __54-[HDWorkoutBuilderServer _setupDataSource:identifier:]_block_invoke.768
+ __54-[HDWorkoutEffortRelationshipQueryServer _queue_start]_block_invoke.306
+ __55-[HDActiveDataAggregator _reconsiderDelayedAggregation]_block_invoke.322
+ __55-[HDCloudSyncCachedZone recordForRecordID:class:error:]_block_invoke.365
+ __55-[HDCloudSyncCachedZone recordForRecordID:class:error:]_block_invoke_2.366
+ __55-[HDCloudSyncManager _persistErrorRequiringUserAction:]_block_invoke.481
+ __55-[HDCloudSyncPullStoreOperation _fetchedChangeRecords:]_block_invoke.344
+ __55-[HDDatabaseMigrator(Erie) erieProtectedMigrationSteps]_block_invoke.302
+ __55-[HDFeatureAvailabilityManager registerObserver:queue:]_block_invoke.419
+ __55-[HDHealthStoreServer remote_isProtectedDataAvailable:]_block_invoke.484
+ __55-[HDQueryServer authorizedSamplesForClientWithSamples:]_block_invoke.389
+ __55-[HDQueryServer authorizedSamplesForClientWithSamples:]_block_invoke.391
+ __55-[HDWorkoutBuilderServer remote_addSamples:completion:]_block_invoke.613
+ __55-[HDWorkoutBuilderServer remote_recoverWithCompletion:]_block_invoke.645
+ __55-[HDWorkoutSessionServer _queue_startInvalidationTimer]_block_invoke.781
+ __56-[HDActivitySummaryQueryServer _setUpInitialQueryHelper]_block_invoke.312
+ __56-[HDCloudSyncPipelineStagePush _pushOperationWithStore:]_block_invoke.377
+ __56-[HDWorkoutBuilderServer remote_addMetadata:completion:]_block_invoke.620
+ __56-[HDWorkoutLocationSmoother _queue_deleteRoutesForTask:]_block_invoke.421
+ __56-[HDWorkoutSessionTaskServer didEndActivity:dataSource:]_block_invoke.452
+ __57-[HDDatabaseMigrator(Corry) corryProtectedMigrationSteps]_block_invoke.302
+ __57-[HDDatabaseMigrator(Emet) emetUnprotectedMigrationSteps]_block_invoke.303
+ __57-[HDDemoDataGenerator generateThroughEndDate:completion:]_block_invoke.314
+ __57-[HDMetadataManager unitTest_rawMetadataForObject:error:]_block_invoke.323
+ __57-[HDSourceEntity sourceBundleIdentifierInDatabase:error:]_block_invoke.463
+ __57-[HDSourceEntity sourceBundleIdentifierInDatabase:error:]_block_invoke.466
+ __57-[HDWorkoutSessionServer endCurrentActivityOnDate:error:]_block_invoke.682
+ __58-[HDCloudSyncDeleteZonesOperation _deleteZones:container:]_block_invoke.314
+ __58-[HDCloudSyncDeleteZonesOperation _deleteZones:container:]_block_invoke.316
+ __58-[HDCloudSyncRemoveInvalidShareParticipantsOperation main]_block_invoke.313
+ __58-[HDQuantitySampleSeriesEntity _isFrozenInDatabase:error:]_block_invoke.399
+ __58-[HDSourceManager deleteSourceWithBundleIdentifier:error:]_block_invoke.422
+ __58-[HDWorkoutBuilderServer _updateStatisticsPauseResumeMask]_block_invoke.716
+ __58-[HDWorkoutBuilderServer _updateStatisticsPauseResumeMask]_block_invoke_2.717
+ __58-[HDWorkoutSessionTaskServer addWorkoutEvents:dataSource:]_block_invoke.449
+ __58-[HDWorkoutSessionTaskServer didBeginActivity:dataSource:]_block_invoke.451
+ __59+[HDConceptIndexer _indexSample:profile:transaction:error:]_block_invoke.406
+ __59-[HDCloudSyncStatusProvider fetchSyncStatusWithCompletion:]_block_invoke.308
+ __59-[HDCloudSyncStatusProvider fetchSyncStatusWithCompletion:]_block_invoke.310
+ __59-[HDCloudSyncStatusProvider fetchSyncStatusWithCompletion:]_block_invoke.311
+ __59-[HDDatabaseMigrator(Cinar) cinarUnprotectedMigrationSteps]_block_invoke.303
+ __59-[HDDatabaseMigrator(Eagle) eagleUnprotectedMigrationSteps]_block_invoke.302
+ __59-[HDDatabaseMigrator(Monarch) _migrateSourcesTableForSync:]_block_invoke.358
+ __59-[HDFakeDataCollector _lock_setupSwimmingGeneratorsAtTime:]_block_invoke.346
+ __59-[HDWorkoutBuilderServer remote_removeMetadata:completion:]_block_invoke.625
+ __59-[HDWorkoutSessionTaskServer remote_recoverWithCompletion:]_block_invoke.431
+ __60+[HDDatabaseJournalDatabase _getIDForString:database:error:]_block_invoke.387
+ __60+[HDDatabaseJournalDatabase _getIDForString:database:error:]_block_invoke.392
+ __60+[HDSampleEntity dateIntervalsForSampleTypes:profile:error:]_block_invoke.415
+ __60-[HDCloudSyncDeleteStoresOperation _individualZonesToDelete]_block_invoke.306
+ __60-[HDCloudSyncSubscriptionNotificationHandler _enableAPSPush]_block_invoke.307
+ __60-[HDJournalableOperation performOrJournalWithProfile:error:]_block_invoke.305
+ __60-[HDMirroredWorkoutSessionServer setTargetState:date:error:]_block_invoke.363
+ __60-[HDStatisticsCollectionQueryServer _queue_updateStatistics]_block_invoke.389
+ __60-[HDSummarySharingEntryManager pauseActiveEntriesWithError:]_block_invoke.327
+ __60-[HDSummarySharingEntryStoreServer sharingEntriesDidUpdate:]_block_invoke.307
+ __61-[HDCloudSyncDetectSyncDisabledOperation _disableSyncLocally]_block_invoke.311
+ __61-[HDCloudSyncManagerPipelineTask mainWithRepositories:error:]_block_invoke.313
+ __61-[HDCloudSyncOperation chainFromOperation:transitionHandler:]_block_invoke.336
+ __61-[HDDatabase _mergeSecondaryJournalsWithActivity:completion:]_block_invoke.612
+ __61-[HDDatabaseMigrator(Tigris) _updateOriginVersionsWithError:]_block_invoke.433
+ __61-[HDDatabaseMigrator(Tigris) tigrisUnprotectedMigrationSteps]_block_invoke.303
+ __61-[HDSourceQueryServer _sourcesForObjectsOfType:filter:error:]_block_invoke.308
+ __61-[HDWorkoutBuilderEntity configurationWithTransaction:error:]_block_invoke.380
+ __61-[HDWorkoutBuilderServer _endActivityWithUUID:endDate:error:]_block_invoke.558
+ __61-[HDWorkoutBuilderServer remote_addWorkoutEvents:completion:]_block_invoke.618
+ __61-[HDWorkoutSessionServer _queue_generateConfigurationUpdate:]_block_invoke.769
+ __62+[HDServiceEntity insertOrUpdateService:healthDatabase:error:]_block_invoke.351
+ __62+[HDServiceEntity insertOrUpdateService:healthDatabase:error:]_block_invoke.354
+ __62+[HDServiceEntity insertOrUpdateService:healthDatabase:error:]_block_invoke.358
+ __62-[HDCloudSyncDeleteRecordsOperation _deleteRecords:container:]_block_invoke.317
+ __62-[HDCloudSyncSharedSummarySynchronizeCloudStateOperation main]_block_invoke.307
+ __62-[HDCloudSyncSharedSummarySynchronizeCloudStateOperation main]_block_invoke.310
+ __62-[HDSourceManager createSourcesWithCodables:provenance:error:]_block_invoke.411
+ __62-[HDSourceManager createSourcesWithCodables:provenance:error:]_block_invoke_2.413
+ __62-[HDSyncIdentityEntity concreteIdentityWithTransaction:error:]_block_invoke.448
+ __62-[HDUserCharacteristicsManager _queue_updateHasWatchOnAccount]_block_invoke.376
+ __62-[HDWorkoutSessionServer _processTargetStoppingStateWithDate:]_block_invoke.611
+ __63-[HDCloudSyncCompoundOperation addOperation:transitionHandler:]_block_invoke.337
+ __63-[HDCloudSyncDeleteStoresOperation _deleteIndividualZoneStores]_block_invoke.314
+ __63-[HDCloudSyncPipeline _queue_computeConfigurationWithTaskTree:]_block_invoke.410
+ __63-[HDDatabaseMigrator(Monarch) monarchUnprotectedMigrationSteps]_block_invoke.303
+ __63-[HDHealthStoreServer remote_deleteClientSourceWithCompletion:]_block_invoke.514
+ __63-[HDStatisticsCollectionQueryServer _queue_useCachedStatistics]_block_invoke.428
+ __63-[HDStatisticsCollectionQueryServer _queue_useCachedStatistics]_block_invoke.429
+ __63-[HDStatisticsCollectionQueryServer _queue_useCachedStatistics]_block_invoke.433
+ __63-[HDWorkoutBuilderServer remote_addWorkoutActivity:completion:]_block_invoke.634
+ __63-[HDWorkoutSessionTaskServer didDisconnectFromRemoteWithError:]_block_invoke.460
+ __64-[CMPedometer(HealthDaemon) hd_beginStreamingFromDatum:handler:]_block_invoke.392
+ __64-[CMPedometer(HealthDaemon) hd_beginStreamingFromDatum:handler:]_block_invoke.394
+ __64-[HDCloudSyncComputePullTargetsOperation _pullTargetsWithError:]_block_invoke.310
+ __64-[HDCloudSyncManager cloudSyncRepositoriesForClient:completion:]_block_invoke.446
+ __64-[HDCloudSyncModifyRecordsOperation _saveRecords:deleteRecords:]_block_invoke.324
+ __64-[HDCloudSyncPullReferenceTombstonesOperation performWithError:]_block_invoke.306
+ __64-[HDCloudSyncPullReferenceTombstonesOperation performWithError:]_block_invoke.307
+ __64-[HDCloudSyncSharedSummarySynchronizeParticipantsOperation main]_block_invoke.303
+ __64-[HDDaemonSyncEngine updateLocalVersionsForStore:profile:error:]_block_invoke.317
+ __64-[HDFeatureAvailabilityManager _triggerImmediateSyncWithReason:]_block_invoke.418
+ __64-[HDHealthStoreServer remote_deleteDataObjects:options:handler:]_block_invoke.471
+ __64-[HDNanoSyncManager _queue_receiveTinkerOptInRequest:syncStore:]_block_invoke.833
+ __64-[HDNanoSyncManager _scheduleResetReceivedNanoSyncAnchorsForHFD]_block_invoke.970
+ __64-[HDNotificationManager postNotificationWithRequest:completion:]_block_invoke.335
+ __64-[HDPeriodicCountryMonitor _fetchCountryIfNeededWithCompletion:]_block_invoke.344
+ __64-[HDQuantitySeriesManager samplesAdded:type:anchor:transaction:]_block_invoke.336
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.564
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.565
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.572
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.578
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.580
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.592
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.593
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke_2.573
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke_2.579
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke_2.584
+ __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke_3.585
+ __64-[HDWorkoutSessionTaskServer _fetchOrSetupServerWithCompletion:]_block_invoke.478
+ __65+[HDRaceRouteClusterEntity _entityForClusterUUID:database:error:]_block_invoke.406
+ __65-[HDCloudSyncCoordinator resetAllProfilesWithContext:completion:]_block_invoke.426
+ __65-[HDCloudSyncManagerTaskQueue _primitiveConsiderStartingNextTask]_block_invoke.303
+ __65-[HDCloudSyncModifyRecordsOperation _evaluateErrorForTapToRadar:]_block_invoke.339
+ __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.315
+ __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.332
+ __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.336
+ __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.343
+ __65-[HDDataEntityDeletionContext deleteInfoForObjectWithUUID:error:]_block_invoke.319
+ __65-[HDDatabaseCorruptionTTRPrompter _popAlertWithRadarDescription:]_block_invoke.333
+ __65-[HDDatabaseValueCache _storageForTransaction:createIfNecessary:]_block_invoke.338
+ __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke.348
+ __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke.353
+ __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke_2.354
+ __65-[HDSourceOrderManager updateOrderedSources:forObjectType:error:]_block_invoke.318
+ __65-[HDSyncIdentityManager rollCurrentSyncIdentityWithReason:error:]_block_invoke.363
+ __65-[HDWorkoutRouteBuilderServer _queue_insertRouteData:completion:]_block_invoke.310
+ __65-[HDWorkoutRouteBuilderServer _queue_insertRouteData:completion:]_block_invoke.315
+ __65-[HDWorkoutRouteBuilderServer _queue_insertRouteData:completion:]_block_invoke_2.316
+ __65-[HDWorkoutSessionRapportSyncController _sendPendingTransactions]_block_invoke.378
+ __66+[HDJournalChapterEnumerator _journalChaptersForURL:sorted:error:]_block_invoke.331
+ __66+[HDRacePreviousRouteSchemaProvider _addWorkoutTableWithMigrator:]_block_invoke.505
+ __66+[HDRacePreviousRouteSchemaProvider _addWorkoutTableWithMigrator:]_block_invoke_2.509
+ __66+[HDRaceRouteSnapshotEntity insertSnapshotData:transaction:error:]_block_invoke.314
+ __66+[HDRaceRouteSnapshotEntity insertSnapshotData:transaction:error:]_block_invoke.317
+ __66+[HDWorkoutCondenser _condenseWorkout:entity:configuration:error:]_block_invoke.358
+ __66-[HDClientDataCollectionTaskServer remote_registerWithCompletion:]_block_invoke.323
+ __66-[HDCloudSyncFinishOwnerTakeoverOperation _deleteZones:container:]_block_invoke.324
+ __66-[HDCloudSyncPullReferencesOperation _fetchAttachmentRecordAssets]_block_invoke.322
+ __66-[HDCloudSyncPullReferencesOperation _fetchAttachmentRecordAssets]_block_invoke.324
+ __66-[HDCloudSyncPullReferencesOperation _fetchAttachmentRecordAssets]_block_invoke.328
+ __66-[HDCloudSyncStateSyncOperation _pushUpdatedStateRecordsForZones:]_block_invoke.337
+ __66-[HDCoreMotionDataCollector _queue_forwardCoreMotionData:forType:]_block_invoke.318
+ __66-[HDCoreMotionDataCollector _queue_forwardCoreMotionData:forType:]_block_invoke.320
+ __66-[HDDatabaseControlServer _queryTypeCounts:withTransaction:error:]_block_invoke.334
+ __66-[HDDatabaseMigrator(Boulder) _fixSyncProvenanceForPostOkemoZurs:]_block_invoke.317
+ __66-[HDHealthStoreServer _holdActiveClientTransactionWithCompletion:]_block_invoke.552
+ __66-[HDMedicalIDDataManager _triggerSyncForSuccessfulMedicalIDUpdate]_block_invoke.338
+ __66-[HDNanoSyncManager _queue_receiveAuthorizationRequest:syncStore:]_block_invoke.943
+ __66-[HDNanoSyncManager _queue_receiveAuthorizationRequest:syncStore:]_block_invoke.948
+ __66-[HDNanoSyncManager _queue_receiveAuthorizationRequest:syncStore:]_block_invoke.949
+ __66-[HDNanoSyncManager _queue_receiveAuthorizationRequest:syncStore:]_block_invoke.953
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.867
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.884
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.886
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.887
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.891
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.894
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.899
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.906
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.907
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.910
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.911
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.912
+ __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke_2.913
+ __66-[HDPairedFeaturePropertiesSyncManager synchronizeLocalProperties]_block_invoke.389
+ __66-[HDSeriesBuilderServer _queue_discardIfAuthorizedWithCompletion:]_block_invoke.370
+ __66-[HDWorkoutBuilderSampleQueryServer _queue_performHistoricalQuery]_block_invoke.318
+ __66-[HDWorkoutBuilderSampleQueryServer _queue_performHistoricalQuery]_block_invoke.322
+ __67-[HDCloudSyncAcceptSharesOperation _acceptSharesWithShareMetadata:]_block_invoke.317
+ __67-[HDDatabaseMigrator(OkemoZurs) okemoZursUnprotectedMigrationSteps]_block_invoke.303
+ __67-[HDDatabasePruningCoordinator performPeriodicActivity:completion:]_block_invoke.319
+ __67-[HDHealthStoreServer _permissionBlockForRestrictedSourceEntities:]_block_invoke.458
+ __67-[HDHealthStoreServer remote_setServerURL:forAssetType:completion:]_block_invoke.534
+ __67-[HDMirroredWorkoutSessionServer didDisconnectFromRemoteWithError:]_block_invoke.331
+ __67-[HDMirroredWorkoutSessionServer didDisconnectFromRemoteWithError:]_block_invoke.333
+ __67-[HDSourceManager setLocalDeviceSourceUUID:bundleIdentifier:error:]_block_invoke.348
+ __68+[HDSampleEntity populatedSampleTypes:inDateInterval:profile:error:]_block_invoke.428
+ __68+[HDSyncIdentityEntity _concreteIdentityForIdentity:database:error:]_block_invoke.445
+ __68+[HDWorkoutClusterEntity clusterUUIDsForWorkoutUUIDs:profile:error:]_block_invoke.369
+ __68-[HDCloudSyncContextSyncShim ingestRemoteDeviceContexts:completion:]_block_invoke.305
+ __68-[HDDatabaseMigrator(Monarch) _migrateSourcesToProvenanceWithError:]_block_invoke.499
+ __68-[HDDatabaseMigrator(Monarch) _migrateSourcesToProvenanceWithError:]_block_invoke_2.503
+ __68-[HDHealthStoreServer remote_setCharacteristic:forDataType:handler:]_block_invoke.528
+ __68-[HDLocationSeriesSampleEntity freezeWithTransaction:profile:error:]_block_invoke.353
+ __68-[HDLocationSeriesSampleEntity freezeWithTransaction:profile:error:]_block_invoke.355
+ __68-[HDNanoSyncManager _queue_recieveStartWorkoutAppRequest:syncStore:]_block_invoke.802
+ __68-[HDProcessStateManager _lock_registerObserver:forBundleIdentifier:]_block_invoke.319
+ __68-[HDUserCharacteristicsManager _queue_updateQuantityCharacteristics]_block_invoke.379
+ __68-[HDWorkoutBuilderServer _runInBestWriteTransactionWithError:block:]_block_invoke.780
+ __68-[HDWorkoutManager recoverAllActiveWorkoutSessionServersWithStates:]_block_invoke.404
+ __68-[HDWorkoutSessionTaskServer updateWorkoutConfiguration:dataSource:]_block_invoke.450
+ __69-[HDCloudSyncStateSyncOperation _performStateSyncInZones:completion:]_block_invoke.322
+ __69-[HDDaemon obliterateAndTerminateProfiles:options:reason:completion:]_block_invoke.372
+ __69-[HDDataManager deleteObjectsWithUUIDCollection:configuration:error:]_block_invoke.361
+ __69-[HDDataManager deleteObjectsWithUUIDCollection:configuration:error:]_block_invoke.373
+ __70-[HDAttachmentManager reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.378
+ __70-[HDCloudSyncManager _queue_considerStartingBackstopSyncForThreshold:]_block_invoke.485
+ __70-[HDDemoDataGenerator _insertIntoDatabaseObjectCollection:fromPerson:]_block_invoke.401
+ __70-[HDDemoDataGenerator _insertIntoDatabaseObjectCollection:fromPerson:]_block_invoke.406
+ __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.330
+ __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.333
+ __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.337
+ __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.340
+ __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.343
+ __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke_2.344
+ __70-[HDHealthStoreServer remote_fetchCharacteristicWithDataType:handler:]_block_invoke.525
+ __70-[HDNanoSyncManager _queue_receiveChangeRequest:syncStore:completion:]_block_invoke.675
+ __70-[HDRaceRouteClusterManager generateRaceRouteClustersWithLimit:error:]_block_invoke.307
+ __70-[HDSharedSummaryTransactionQueryServer _queue_deliverAllTransactions]_block_invoke.306
+ __70-[HDSummarySharingEntryIDSManager leaveInvitationWithUUID:completion:]_block_invoke.407
+ __70-[HDSummarySharingEntryManager updateEntryWithUUID:pauseStatus:error:]_block_invoke.337
+ __70-[HDUserDomainConceptManager _notifyObserversForUDC:type:transaction:]_block_invoke.401
+ __70-[HDUserDomainConceptManager _notifyObserversForUDC:type:transaction:]_block_invoke.403
+ __71-[HDCloudSyncCoordinator _queue_syncAllProfilesWithContext:completion:]_block_invoke.390
+ __71-[HDCloudSyncCoordinator _queue_syncAllProfilesWithContext:completion:]_block_invoke.395
+ __71-[HDCloudSyncCoordinator _queue_syncAllProfilesWithContext:completion:]_block_invoke_2.391
+ __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.382
+ __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.383
+ __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.384
+ __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.385
+ __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.386
+ __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.389
+ __71-[HDSummarySharingEntryIDSManager revokeInvitationWithUUID:completion:]_block_invoke.403
+ __71-[HDSummarySharingEntryIDSManager revokeInvitationWithUUID:completion:]_block_invoke.404
+ __71-[HDWorkoutBuilderSampleQueryServer workoutBuilderServer:addedSamples:]_block_invoke.333
+ __71-[HDWorkoutSessionServer stopMirroringToCompanionDeviceWithCompletion:]_block_invoke.705
+ __72+[HDRacePreviousRouteSchemaProvider _addRouteSnapshotTableWithMigrator:]_block_invoke.409
+ __72+[HDRacePreviousRouteSchemaProvider _addRouteSnapshotTableWithMigrator:]_block_invoke.420
+ __72+[HDRacePreviousRouteSchemaProvider _addRouteSnapshotTableWithMigrator:]_block_invoke_2.421
+ __72+[HDRacePreviousRouteSchemaProvider _addRouteSnapshotTableWithMigrator:]_block_invoke_3.473
+ __72-[HDCloudSyncAccountProvider disableAndDeleteAllSyncDataWithCompletion:]_block_invoke.324
+ __72-[HDCloudSyncAccountProvider disableAndDeleteAllSyncDataWithCompletion:]_block_invoke.326
+ __72-[HDCloudSyncCachedZone recordsForClass:epoch:error:enumerationHandler:]_block_invoke.343
+ __72-[HDCloudSyncCachedZone recordsForClass:epoch:error:enumerationHandler:]_block_invoke.345
+ __72-[HDCloudSyncDeleteStoresOperation _deleteUnifiedZoneStoresInContainer:]_block_invoke.336
+ __72-[HDCloudSyncPipeline _queue_waitForCloudKitOperationDelayWithTaskTree:]_block_invoke.426
+ __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.429
+ __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.430
+ __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.434
+ __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.435
+ __72-[HDHealthStoreServer remote_deleteObjectsWithUUIDs:options:completion:]_block_invoke.518
+ __72-[HDMirroredWorkoutSessionServer syncTransitionToState:date:completion:]_block_invoke.339
+ __72-[HDStatisticsCollectionQueryServer _queue_fetchAndDeliverAllStatistics]_block_invoke.404
+ __72-[HDStatisticsCollectionQueryServer _queue_fetchAndDeliverAllStatistics]_block_invoke.405
+ __72-[HDStatisticsCollectionQueryServer _queue_fetchAndDeliverAllStatistics]_block_invoke.410
+ __72-[HDWorkoutCondenser _performPeriodicActivityWithBatchLimit:completion:]_block_invoke.429
+ __72-[HDWorkoutCondenser _performPeriodicActivityWithBatchLimit:completion:]_block_invoke.430
+ __72-[HDWorkoutSessionServer startMirroringToCompanionDeviceWithCompletion:]_block_invoke.691
+ __73-[HDCloudSyncAccountProvider _performSyncForAccountChangeWithCompletion:]_block_invoke.355
+ __73-[HDCloudSyncPushReferencesOperation _pushToCloudKitAndFinishForRecords:]_block_invoke.325
+ __73-[HDCoreMotionDataCollector _queue_beginUpdatesWithTargetCollectionType:]_block_invoke.331
+ __73-[HDDataEntityEnumerator enumerateIncludingDeletedObjects:error:handler:]_block_invoke.324
+ __73-[HDDatabaseMigrator(OkemoZurs) _initializeDatabaseIdentifiersWithError:]_block_invoke.522
+ __73-[HDDatabaseMigrator(OkemoZurs) _initializeDatabaseIdentifiersWithError:]_block_invoke.523
+ __73-[HDDatabaseSchemaManager currentVersionForSchema:protectionClass:error:]_block_invoke.305
+ __73-[HDNanoSyncManager _syncQueue_prepareForCompanionChangeWithStore:error:]_block_invoke.600
+ __73-[HDWorkoutMirroringManager recoverMirroredWorkoutSessionWithCompletion:]_block_invoke.346
+ __73-[HDWorkoutMirroringManager recoverMirroredWorkoutSessionWithCompletion:]_block_invoke.347
+ __74+[HDSeriesSampleEntity freezeSeriesWithIdentifier:metadata:profile:error:]_block_invoke.339
+ __74-[HDAnalyticsSubmissionCoordinator _locked_sendDailyAnalyticsWithTimeout:]_block_invoke.341
+ __74-[HDAnalyticsSubmissionCoordinator _locked_sendDailyAnalyticsWithTimeout:]_block_invoke.343
+ __74-[HDAnalyticsSubmissionCoordinator _locked_sendDailyAnalyticsWithTimeout:]_block_invoke.346
+ __74-[HDAnalyticsSubmissionCoordinator _locked_sendDailyAnalyticsWithTimeout:]_block_invoke.348
+ __74-[HDDataAggregator requestAggregationThroughDate:mode:options:completion:]_block_invoke.308
+ __74-[HDDatabaseMigrator(Monarch) _fixDanglingSourcesAndProvenancesWithError:]_block_invoke.697
+ __74-[HDDatabaseMigrator(Monarch) _fixDanglingSourcesAndProvenancesWithError:]_block_invoke_2.701
+ __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke.318
+ __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke.319
+ __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke.321
+ __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke.324
+ __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke_2.320
+ __74-[HDWorkoutBuilderSampleQueryServer workoutBuilderServer:addedQuantities:]_block_invoke.337
+ __74-[HDWorkoutBuilderServer _lock_recoverPersistedDataWithTransaction:error:]_block_invoke.518
+ __74-[_HDWorkoutEntityEncoder applyPropertiesToObject:persistentID:row:error:]_block_invoke.526
+ __74-[_HDWorkoutEntityEncoder codableRepresentationForPersistentID:row:error:]_block_invoke.515
+ __75-[HDCloudSyncObserverTaskServer _queue_instantiateCloudSyncObserverStatus:]_block_invoke.383
+ __75-[HDCloudSyncObserverTaskServer _queue_instantiateCloudSyncObserverStatus:]_block_invoke_2.384
+ __75-[HDCloudSyncUpdateCachedZonesOperation fetchChangesForContainer:database:]_block_invoke.307
+ __75-[HDCloudSyncUpdateCachedZonesOperation fetchChangesForContainer:database:]_block_invoke.309
+ __75-[HDCoreMotionDataCollector _didReceiveCoreMotionData:startingDatum:error:]_block_invoke.324
+ __75-[HDCurrentActivitySummaryHelper _handleSignificantTimeChangeNotification:]_block_invoke.323
+ __75-[HDDaemonSyncEngine _singleTransactionApplySyncChange:entity:store:error:]_block_invoke.320
+ __75-[HDDatabaseMigrator(Cinar) _cinar_addSyncPrimaryColumnToSourcesWithError:]_block_invoke.330
+ __75-[HDNanoSyncManager _queue_registerForTinkerOptInNotificationWithResponse:]_block_invoke.853
+ __75-[HDReplaceObjectIdentifierOperation performWithProfile:transaction:error:]_block_invoke.303
+ __75-[HDWorkoutBasicDataSource workoutSession:didChangeToState:fromState:date:]_block_invoke.466
+ __75-[HDWorkoutBuilderServer remote_updateActivityWithUUID:endDate:completion:]_block_invoke.642
+ __76+[HDQuantitySeriesDataEntity enumerateWithDatabase:predicate:error:handler:]_block_invoke.343
+ __76-[HDActiveDataAggregator dataCollector:didCollectSensorData:device:options:]_block_invoke.334
+ __76-[HDActiveDataAggregator dataCollector:didCollectSensorData:device:options:]_block_invoke.338
+ __76-[HDActiveDataAggregator dataCollector:didCollectSensorData:device:options:]_block_invoke.339
+ __76-[HDCloudSyncComputePullTargetsOperation _requestTapToRadarWithDescription:]_block_invoke.325
+ __76-[HDCloudSyncCoordinator _syncAllProfilesViaGatedBackgroundTask:completion:]_block_invoke.366
+ __76-[HDCloudSyncValidatePushTargetOperation _deleteOldSequenceRecordsAndFinish]_block_invoke.309
+ __76-[HDIDSInvitationManager rescindInvitationWithUUID:serverAcknowledgedBlock:]_block_invoke.321
+ __76-[HDNanoSyncManager _queue_receiveTinkerEndToEndCloudSyncRequest:syncStore:]_block_invoke.927
+ __76-[HDNotificationSyncClient _pendingNotificationInstructionsForAction:error:]_block_invoke.319
+ __76-[HDWorkoutSessionServer didReceiveDataFromRemoteWorkoutSession:completion:]_block_invoke.714
+ __77+[HDAdHocConceptEntity _adHocConceptForIdentifier:options:transaction:error:]_block_invoke.353
+ __77+[HDDataEntity insertDataObjects:insertionContext:profile:completionHandler:]_block_invoke.464
+ __77+[HDDataEntity insertDataObjects:insertionContext:profile:completionHandler:]_block_invoke.471
+ __77-[HDCloudSyncContextSyncShim lookupOrCreateLocalDeviceContextWithCompletion:]_block_invoke.302
+ __77-[HDCloudSyncDeleteEmptyZonesOperation _deleteEmptyZones:container:database:]_block_invoke.305
+ __77-[HDCloudSyncOwnerIdentifierManager _fetchDatabaseIdentifiersWithCompletion:]_block_invoke.312
+ __77-[HDCloudSyncPipelineStageMedicalID _compoundSyncOperationWithConfiguration:]_block_invoke.323
+ __77-[HDDatabase _performWhenDataProtectedByFirstUnlockIsAvailableOnQueue:block:]_block_invoke.445
+ __77-[HDDatabase _performWhenDataProtectedByFirstUnlockIsAvailableOnQueue:block:]_block_invoke.449
+ __77-[HDDeleteAttachmentReferenceOperation performWithProfile:transaction:error:]_block_invoke.303
+ __77-[HDDeleteAttachmentReferenceOperation performWithProfile:transaction:error:]_block_invoke.308
+ __77-[HDDeleteAttachmentReferenceOperation performWithProfile:transaction:error:]_block_invoke.314
+ __77-[HDDeleteAttachmentReferenceOperation performWithProfile:transaction:error:]_block_invoke_2.312
+ __77-[HDHealthStoreServer remote_splitTotalCalories:timeInterval:withCompletion:]_block_invoke.569
+ __77-[HDHealthStoreServer remote_splitTotalCalories:timeInterval:withCompletion:]_block_invoke.572
+ __77-[_HDObjectAuthorizationPromptSession endPromptTransactionWithSuccess:error:]_block_invoke.853
+ __78+[HDAttachmentReferenceEntity insertTombstones:cloudStatus:transaction:error:]_block_invoke.427
+ __78+[HDAttachmentReferenceEntity insertTombstones:cloudStatus:transaction:error:]_block_invoke.431
+ __78+[HDAttachmentReferenceEntity insertTombstones:cloudStatus:transaction:error:]_block_invoke_2.432
+ __78+[HDAttachmentReferenceEntity insertTombstones:cloudStatus:transaction:error:]_block_invoke_3.437
+ __78+[HDDeletedSampleEntity insertCodableDeletedSamples:provenance:profile:error:]_block_invoke.383
+ __78+[HDDeletedSampleEntity insertCodableDeletedSamples:provenance:profile:error:]_block_invoke.390
+ __78+[HDLogicalSourceEntity logicalSourceIDForBundleIdentifier:transaction:error:]_block_invoke.332
+ __78-[HDAggregateDataCollector _queue_fetchHistoricalDataForcedUpdate:completion:]_block_invoke.452
+ __78-[HDAggregateDataCollector _queue_fetchHistoricalDataForcedUpdate:completion:]_block_invoke.457
+ __78-[HDAggregateDataCollector _queue_fetchHistoricalDataForcedUpdate:completion:]_block_invoke.458
+ __78-[HDCloudSyncRemoveSharingParticipantsOperation _saveUpdatedShares:container:]_block_invoke.308
+ __78-[HDCloudSyncSeizeAbandonedStoresOperation _markPendingOwnerForSeizureTargets]_block_invoke.331
+ __78-[HDCloudSyncStoreEntity updateShardStartDate:endDate:type:transaction:error:]_block_invoke.480
+ __78-[HDDatabaseCoalescedWritePool _queue_performPendingWriteOperationsWithError:]_block_invoke.317
+ __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke.639
+ __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke.642
+ __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke.665
+ __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke_2.646
+ __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke_2.669
+ __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke_3.673
+ __78-[HDDefaultWorkoutSessionController _queue_assertionsPerStateForActivityType:]_block_invoke.390
+ __78-[HDHealthStoreProviderServer remote_fetchAvailableIdentifiersWithCompletion:]_block_invoke.302
+ __78-[HDKeyValueDomainManager batchNotificationForDomain:category:forTransaction:]_block_invoke.311
+ __78-[HDNanoSyncManager _queue_recieveCompanionUserNotificationRequest:syncStore:]_block_invoke.815
+ __78-[HDWorkoutTrainingLoadQueryHelper fetchTrainingLoadCollectionWithCompletion:]_block_invoke.309
+ __79-[HDAuthorizationManager openAppForAuthorization:sessionIdentifier:completion:]_block_invoke.372
+ __79-[HDAuthorizationManager openAppForAuthorization:sessionIdentifier:completion:]_block_invoke_2.373
+ __79-[HDAuthorizationManager openAppForAuthorization:sessionIdentifier:completion:]_block_invoke_3.375
+ __79-[HDCloudSyncManager configureForShareSetupMetadata:acceptedShares:completion:]_block_invoke.501
+ __79-[HDCloudSyncManager configureForShareSetupMetadata:acceptedShares:completion:]_block_invoke.508
+ __79-[HDCloudSyncRepairRegistryRecordsOperation _modifyRecordsAndFinish:container:]_block_invoke.307
+ __79-[HDDatabaseTransaction performWithContext:error:block:inaccessibilityHandler:]_block_invoke.331
+ __79-[HDHeartRateDataAggregator dataCollector:didCollectSensorData:device:options:]_block_invoke.318
+ __79-[HDPostInstallUpdateManager _triggerMigrationForProfile:protected:completion:]_block_invoke.332
+ __79-[HDSourceManager sourceEntityForClientSource:createOrUpdateIfNecessary:error:]_block_invoke.385
+ __79-[HDWorkoutBuilderServer remote_updateActivityWithUUID:addMetadata:completion:]_block_invoke.644
+ __79-[HDWorkoutClusterServer remote_generateRaceRouteClustersWithLimit:completion:]_block_invoke.310
+ __80+[HDQuantitySampleSeriesEntity _insertDataObject:inDatabase:persistentID:error:]_block_invoke.368
+ __80+[HDWorkoutCondenser _getProvenancesWithQuantityType:workout:transaction:error:]_block_invoke.372
+ __80-[HDAggregateDataCollector _queue_processSensorData:lastSensorDatum:completion:]_block_invoke.469
+ __80-[HDAggregateDataCollector _queue_processSensorData:lastSensorDatum:completion:]_block_invoke.473
+ __80-[HDCloudSyncCoordinator _queue_syncProfilesWithIdentifiers:context:completion:]_block_invoke.404
+ __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.305
+ __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.324
+ __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.344
+ __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.347
+ __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke_2.325
+ __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke_3.335
+ __80-[HDCloudSyncPushSequenceOperation _startingSyncAnchorMapForStagingStore:error:]_block_invoke.354
+ __80-[HDSecondaryDevicePairingAgentTaskServer _prepareGuardianForSharingForRequest:]_block_invoke.373
+ __80-[HDWorkoutSessionServer beginNewActivityWithConfiguration:date:metadata:error:]_block_invoke.681
+ __81+[HDUserDomainMedicalCodingStringEntity persistentIDForString:transaction:error:]_block_invoke.324
+ __81+[HDUserDomainMedicalCodingStringEntity persistentIDForString:transaction:error:]_block_invoke.326
+ __81+[HDUserDomainMedicalCodingStringEntity persistentIDForString:transaction:error:]_block_invoke_2.329
+ __81-[HDActivitySummaryQueryHelper _queue_deliverActivitySummariesMatchingPredicate:]_block_invoke.312
+ __81-[HDCloudSyncContextSyncShim fetchLocalKeyValueForProtectionCategory:completion:]_block_invoke.310
+ __81-[HDCloudSyncStateSyncShim syncDidFinishWithResult:domain:stateStore:completion:]_block_invoke.317
+ __81-[HDDatabaseMigrator(Emet) _emet_migrateWorkoutEventMetadataToProtobufWithError:]_block_invoke.331
+ __81-[HDHealthStoreServer remote_setBackgroundDeliveryFrequency:forDataType:handler:]_block_invoke.498
+ __81-[HDMetadataManager _metadataForObjectID:baseMetadata:keyFilter:statement:error:]_block_invoke.309
+ __81-[HDWorkoutRouteBuilderServer _queue_finishRouteWithWorkout:metadata:completion:]_block_invoke.335
+ __81-[HDWorkoutSessionRapportSyncController sendRequest:transaction:responseHandler:]_block_invoke.370
+ __82+[HDWorkoutClusterComponentEntity associateWorkout:withCluster:transaction:error:]_block_invoke.308
+ __82-[HDCloudSyncManager _primaryContainerIdentifiersForCurrentAccountWithCompletion:]_block_invoke.466
+ __82-[HDCloudSyncRepairStoreRecordsOperation _saveRepairedRecords:container:database:]_block_invoke.313
+ __82-[HDDatabase _new_protectedDataQueue_contentProtectionStateChanged:previousState:]_block_invoke.568
+ __82-[HDDatabase _new_protectedDataQueue_contentProtectionStateChanged:previousState:]_block_invoke.576
+ __82-[HDDatabase _old_protectedDataQueue_contentProtectionStateChanged:previousState:]_block_invoke.579
+ __82-[HDHealthStoreServer remote_recalibrateEstimatesForSampleType:atDate:completion:]_block_invoke.356
+ __82-[HDIDSPersistentDictionary _recordMessage:deviceID:type:outgoing:request:length:]_block_invoke.415
+ __82-[HDWorkoutSessionServer enableAutomaticDetectionForActivityConfigurations:error:]_block_invoke.684
+ __82-[HDWorkoutSessionServer stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.622
+ __82-[HDWorkoutSessionServer stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.630
+ __82-[HDWorkoutSessionServer stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.633
+ __82-[HDWorkoutSessionServer stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.634
+ __83+[HDLogicalSourceOrderEntity sourceIDsWithDataType:unorderedIDs:transaction:error:]_block_invoke.390
+ __83-[HDCloudSyncManager _scheduleResetReceivedCloudSyncAnchorsAndRebaseForHFDRecovery]_block_invoke.376
+ __83-[HDCloudSyncOwnerIdentifierManager cacheOwnerIdentifiersForContainers:completion:]_block_invoke.323
+ __83-[HDCloudSyncPipelineStagePush _computePushAndCleanupOperationForPushStores:error:]_block_invoke.354
+ __83-[HDCloudSyncPipelineStagePush _computePushAndCleanupOperationForPushStores:error:]_block_invoke.364
+ __83-[HDCloudSyncPipelineStagePush _computePushAndCleanupOperationForPushStores:error:]_block_invoke.368
+ __83-[HDDatabaseChangesQueryServer _queue_changesByTypeWithDatabase:sinceAnchor:error:]_block_invoke.319
+ __83-[HDDatabaseMigrator(Whitetail) _addMaxObjectPersistentIDToKeyValueStoreWithError:]_block_invoke.408
+ __83-[HDDeviceKeyValueStoreManager _deleteRemoteEntries:deviceContextByIdentity:error:]_block_invoke.330
+ __83-[HDRestorableAlarmScheduler _queue_enqueueMaintenanceNotifyAndScheduleWithReason:]_block_invoke.328
+ __83-[HDSharedSummaryManager removeSummariesWithPackage:names:transactionEntity:error:]_block_invoke.335
+ __83-[HDWorkoutBuilderServer _addSamples:quantities:dataSource:shouldSavePriorToStart:]_block_invoke.532
+ __83-[HDWorkoutBuilderServer _addSamples:quantities:dataSource:shouldSavePriorToStart:]_block_invoke.536
+ __83-[HDWorkoutBuilderServer _addSamples:quantities:dataSource:shouldSavePriorToStart:]_block_invoke.540
+ __83-[HDWorkoutBuilderServer _addSamples:quantities:dataSource:shouldSavePriorToStart:]_block_invoke.542
+ __84+[HDCachedSecureCKRecordEntity insertOrUpdateWithRecordID:recordData:profile:error:]_block_invoke.376
+ __84+[HDCloudSyncStoreEntity persistState:storeUUID:shouldReplace:healthDatabase:error:]_block_invoke.428
+ __84+[HDCloudSyncStoreEntity persistState:storeUUID:shouldReplace:healthDatabase:error:]_block_invoke.436
+ __84+[HDMetadataValueEntity _updateMetadataValueForKeyID:objectID:value:database:error:]_block_invoke.366
+ __84-[HDCloudSyncPreparePushZoneForStoreOperation _createZoneWithIdentifier:forStoreId:]_block_invoke.317
+ __84-[HDCloudSyncStateSyncShim mergeStateDataWithStore:domain:configuration:completion:]_block_invoke.311
+ __84-[HDSleepPeriodSegmentArrayBuilder _computeStatisticsFromSamples:sampleFilterBlock:]_block_invoke.311
+ __85+[HDRaceRouteClusterEntity _entityForLastWorkoutUUID:bestWorkoutUUID:database:error:]_block_invoke.416
+ __85-[HDConceptIndexManager _delayedOperationQueue_scheduleConceptIndexUpdateWithReason:]_block_invoke.347
+ __85-[HDHealthStoreServer remote_deleteDataObjectsOfType:matchingFilter:options:handler:]_block_invoke.481
+ __85-[HDWorkoutMirroringManager rapportMessenger:didReceiveRequest:data:responseHandler:]_block_invoke.323
+ __86+[HDAssociationEntity realizePendingAssociationsWithTransaction:startingAnchor:error:]_block_invoke.501
+ __86+[HDWorkoutEntity mergeDataObject:provenance:profile:transaction:error:insertHandler:]_block_invoke.435
+ __86+[HDWorkoutEntity mergeDataObject:provenance:profile:transaction:error:insertHandler:]_block_invoke.438
+ __86-[HDCloudSyncManager(Analytics) _gatherAttachmentAnalyticsForZoneID:repository:error:]_block_invoke.361
+ __86-[HDCloudSyncManager(Analytics) _gatherAttachmentAnalyticsForZoneID:repository:error:]_block_invoke.364
+ __86-[HDCloudSyncMedicalIDPushOperation _pushMedicalIDRecordToCloudForContainer:database:]_block_invoke.308
+ __87+[HDSyncAnchorEntity getMinimumSyncAnchorsOfType:anchorMap:updatedSince:profile:error:]_block_invoke.373
+ __87+[HDSyncAnchorEntity minimumFrozenAnchorInEpochs:store:entityIdentifier:profile:error:]_block_invoke.524
+ __87+[HDWorkoutClusterComponentEntity enumerateWorkoutsForCluster:transaction:error:block:]_block_invoke.319
+ __87+[HDWorkoutClusterComponentEntity enumerateWorkoutsForCluster:transaction:error:block:]_block_invoke_2.320
+ __87-[HDCloudSyncFetchRecordsOperation _fetchRecordsWithIDs:container:database:completion:]_block_invoke.307
+ __87-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSaveAndDeleteWithCompletion:]_block_invoke.318
+ __87-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSaveAndDeleteWithCompletion:]_block_invoke.320
+ __87-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSaveAndDeleteWithCompletion:]_block_invoke.322
+ __87-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSaveAndDeleteWithCompletion:]_block_invoke_2.323
+ __87-[HDCloudSyncUpdateCachedRecordsOperation fetchRecordZoneChangesForContainer:database:]_block_invoke.303
+ __87-[HDDataCollectionManager _requestAggregationThroughDate:type:mode:options:completion:]_block_invoke.385
+ __87-[HDHealthStoreServer remote_requestConceptReadAuthorizationForType:filter:completion:]_block_invoke.376
+ __87-[HDHealthStoreServer remote_requestConceptReadAuthorizationForType:filter:completion:]_block_invoke.379
+ __87-[HDInsertSharedSummaryTransactionOperation performWithProfile:transaction:completion:]_block_invoke.303
+ __87-[HDInsertSharedSummaryTransactionOperation performWithProfile:transaction:completion:]_block_invoke.308
+ __87-[HDWorkoutEventsManager requestPendingEventsThroughDate:sessionIdentifier:completion:]_block_invoke.316
+ __87-[HDWorkoutEventsManager requestPendingEventsThroughDate:sessionIdentifier:completion:]_block_invoke.318
+ __88+[HDWorkoutBuilderEntity finishWorkoutBuilderWithIdentifier:dateInterval:profile:error:]_block_invoke.368
+ __88+[HDWorkoutStatisticsEntity workoutStatisticsForActivityId:quantityType:database:error:]_block_invoke.376
+ __88-[HDCloudSyncPushDeviceContextOperation _updateRecordsAdd:recordIDsToDelete:completion:]_block_invoke.328
+ __88-[HDDataCollectionManager _requestAggregationThroughDate:types:mode:options:completion:]_block_invoke.380
+ __88-[HDDataCollectionManager _requestAggregationThroughDate:types:mode:options:completion:]_block_invoke.383
+ __88-[HDNanoSyncManager syncHealthDataWithOptions:reason:accessibilityAssertion:completion:]_block_invoke.325
+ __88-[HDWorkoutSessionTaskServer remote_recoverAllActiveSessionsWithStates:date:completion:]_block_invoke.435
+ __88-[HDWorkoutSessionTaskServer remote_recoverAllActiveSessionsWithStates:date:completion:]_block_invoke.436
+ __89+[HDUserDomainConceptSyncEntity receiveSyncObjects:version:syncProvenance:profile:error:]_block_invoke.316
+ __89+[HDUserDomainConceptSyncEntity receiveSyncObjects:version:syncProvenance:profile:error:]_block_invoke.318
+ __89+[HDUserDomainConceptSyncEntity receiveSyncObjects:version:syncProvenance:profile:error:]_block_invoke.319
+ __89-[HDCloudSyncComputePushTargetsOperation _pushTargetsForContainer:ownerIdentifier:error:]_block_invoke.317
+ __89-[HDCloudSyncComputePushTargetsOperation _pushTargetsForContainer:ownerIdentifier:error:]_block_invoke.320
+ __89-[HDHealthStoreServer remote_fetchModificationDateForCharacteristicWithDataType:handler:]_block_invoke.531
+ __89-[HDHealthStoreServer remote_requestPerObjectReadAuthorizationForType:filter:completion:]_block_invoke.367
+ __89-[HDHealthStoreServer remote_requestPerObjectReadAuthorizationForType:filter:completion:]_block_invoke.368
+ __89-[HDHealthStoreServer remote_requestPerObjectReadAuthorizationForType:filter:completion:]_block_invoke.372
+ __89-[HDIDSInvitationManager acceptInvitationWithUUID:codableObject:serverAcknowledgedBlock:]_block_invoke.327
+ __89-[HDSourceManager _sourceFromEphemeralSource:provenance:createOrUpdateIfNecessary:error:]_block_invoke.374
+ __89-[HDWorkoutBuilderServer remote_setTargetConstructionState:startDate:endDate:completion:]_block_invoke.609
+ __89-[HDWorkoutBuilderServer remote_setTargetConstructionState:startDate:endDate:completion:]_block_invoke.610
+ __89-[HDWorkoutBuilderServer remote_setTargetConstructionState:startDate:endDate:completion:]_block_invoke.611
+ __90+[HDCachedSecureCKRecordEntity protectedRecordDataForUnprotectedEntity:transaction:error:]_block_invoke.383
+ __90+[HDLocationSeriesHFDMigrationEntity _migrateSeriesWithKey:toSQLFromStore:database:error:]_block_invoke.324
+ __90+[HDQuantitySeriesHFDMigrationEntity _migrateSeriesWithKey:toSQLFromStore:database:error:]_block_invoke.310
+ __90+[HDRaceRouteLocationSeriesEntity createRoutePointsFromWorkout:transaction:profile:error:]_block_invoke.334
+ __90+[HDRaceRouteLocationSeriesEntity createRoutePointsFromWorkout:transaction:profile:error:]_block_invoke.336
+ __90+[HDRaceRouteLocationSeriesEntity createRoutePointsFromWorkout:transaction:profile:error:]_block_invoke_2.338
+ __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.361
+ __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.362
+ __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.368
+ __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.375
+ __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke_2.369
+ __90-[HDCloudSyncObserverTaskServer remote_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.350
+ __90-[HDCloudSyncPullChangeRecordOperation _persistFetchedArchiveAsset:protocolVersion:error:]_block_invoke.347
+ __90-[HDCloudSyncPullChangeRecordOperation _persistFetchedArchiveAsset:protocolVersion:error:]_block_invoke.349
+ __90-[HDCloudSyncPushSequenceOperation _pushRecords:recordIDsToDelete:containerID:completion:]_block_invoke.387
+ __90-[HDCloudSyncPushSequenceOperation _pushRecords:recordIDsToDelete:containerID:completion:]_block_invoke.390
+ __90-[HDCloudSyncRegisterSubscriptionsOperation _registerSubscriptionsWithIdentifer:database:]_block_invoke.324
+ __90-[HDCloudSyncSharedSummaryPushPruningOperation _modifyRecordsAndFinish:recordIDsToDelete:]_block_invoke.331
+ __90-[HDDataAggregator persistForCollector:usedDatums:source:device:error:persistenceHandler:]_block_invoke.332
+ __90-[HDDataAggregator persistForCollector:usedDatums:source:device:error:persistenceHandler:]_block_invoke.338
+ __90-[HDDataAggregator persistForCollector:usedDatums:source:device:error:persistenceHandler:]_block_invoke.344
+ __91+[HDCloudSyncTapToRadar showTapToRadarRequestWithTitle:message:proceed:disable:completion:]_block_invoke.306
+ __91+[HDLocationSeriesDataEntity _enumerateWithDatabase:predicate:forValidation:error:handler:]_block_invoke.368
+ __91+[HDQuantitySampleValueEnumerator quantityValuesForType:from:to:transaction:error:handler:]_block_invoke.350
+ __91-[HDCloudSyncSummarySharingEntryShim disableAllSharingEntriesWithConfiguration:completion:]_block_invoke.306
+ __91-[HDWorkoutBuilderEntity _createTemporaryProtectedAssociatedSampleListInTransaction:error:]_block_invoke.455
+ __91-[HDWorkoutBuilderEntity _createTemporaryProtectedAssociatedSampleListInTransaction:error:]_block_invoke_2.456
+ __92+[HDLocationSeriesSampleEntity insertLocationData:seriesIdentifier:assertion:profile:error:]_block_invoke.322
+ __92+[HDSyncStoreEntity activeStoresForRestrictionPredictePruningInProfile:referenceDate:error:]_block_invoke.380
+ __92+[HDWorkoutBuilderAssociatedSeriesEntity enumerateSeriesForBuilder:transaction:error:block:]_block_invoke.324
+ __92-[HDBatchedQueryServer batchObjectsWithEnumerator:includeDeletedObjects:error:batchHandler:]_block_invoke.306
+ __92-[HDClientDataCollectionTaskServer dataAggregator:requestsCollectionThroughDate:completion:]_block_invoke.365
+ __92-[HDClientDataCollectionTaskServer dataAggregator:requestsCollectionThroughDate:completion:]_block_invoke.366
+ __92-[HDClientDataCollectionTaskServer dataAggregator:requestsCollectionThroughDate:completion:]_block_invoke.372
+ __92-[HDClientDataCollectionTaskServer dataAggregator:requestsCollectionThroughDate:completion:]_block_invoke.376
+ __92-[HDCloudSyncCoordinator(CloudSyncJournalMerge) _mergeCloudSyncJournalsForProfile:taskTree:]_block_invoke.310
+ __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.315
+ __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.317
+ __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.322
+ __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.327
+ __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.328
+ __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.332
+ __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.333
+ __92-[HDHealthStoreServer _remote_associateSampleUUIDs:withSampleUUID:type:behavior:completion:]_block_invoke.488
+ __93+[HDMedicationDoseEventEntity _logPersistedDoseEventOnCommitDatabase:doseEvent:persistentID:]_block_invoke.396
+ __93-[HDAppSubscriptionManager _updateObservationStatusForDataTypeCode:lastAppLaunchTimes:error:]_block_invoke.353
+ __93-[HDNotificationInstructionObjectNotInDatabaseCriteria isValidWithDatabaseTransaction:error:]_block_invoke.314
+ __93-[HDSourceManager _logicalSourceIDsWithoutLocalSourceForSourcesWithPredicate:database:error:]_block_invoke.441
+ __93-[HDSourceOrderManager _sourceOrderForCodableSourceOrder:transactionCache:transaction:error:]_block_invoke.328
+ __94+[HDObjectAuthorizationEntity authorizationStatusForSamplesOfType:sourceEntity:profile:error:]_block_invoke.395
+ __94-[HDActiveDataAggregator _aggregateForCollector:device:requestedAggregationDate:mode:options:]_block_invoke.308
+ __94-[HDActiveDataAggregator _aggregateForCollector:device:requestedAggregationDate:mode:options:]_block_invoke.311
+ __94-[HDActiveDataAggregator _aggregateForCollector:device:requestedAggregationDate:mode:options:]_block_invoke.314
+ __94-[HDIngestDeviceContextsOperation _pullDeviceContextsForProfile:repository:transaction:error:]_block_invoke.308
+ __94-[HDRestorableAlarmScheduler _queue_notifyClientsOfDueEventsAndScheduleNextFireDateWithError:]_block_invoke.338
+ __94-[HDWorkoutBasicDataSource _workoutDataDestination:requestsSamplesOfType:from:to:transaction:]_block_invoke.454
+ __94-[HDWorkoutManager generatePauseOrResumeRequestAllowingBackgroundRuntime:metadata:completion:]_block_invoke.383
+ __95+[HDAppSubscriptionAppLaunchEntity insertOrUpdateAppSDKVersionToken:forBundleID:profile:error:]_block_invoke.400
+ __95+[HDAppSubscriptionAppLaunchEntity insertOrUpdateAppSDKVersionToken:forBundleID:profile:error:]_block_invoke.403
+ __95+[HDAuthorizationEntity _nextModificationEpochForSourceIdentifier:type:profile:database:error:]_block_invoke.439
+ __95+[HDLocationSeriesSampleEntity _insertCodableSeriesDataFromObject:persistentID:database:error:]_block_invoke.306
+ __95-[HDCloudSyncPushReferenceTombstonesOperation _modifyCloudWithRecordsToSave:recordIDsToDelete:]_block_invoke.318
+ __95-[HDCloudSyncSummarySharingEntryShim sharingEntryExistsWithPredicate:configuration:completion:]_block_invoke.308
+ __95-[HDDatabaseJournal _mergeJournalChapter:profile:accessibilityAssertion:shouldContinueHandler:]_block_invoke.376
+ __95-[HDQueryControlServer queryServer:requestsAuthorizationWithContext:promptIfNeeded:completion:]_block_invoke.317
+ __95-[HDSampleAggregateCachingSession _writeToDatabaseOnCachePersistenceQueueWithBlock:completion:]_block_invoke.317
+ __96+[HDAuthorizationEntity readAuthorizationStatusesByTypeForBundleIdentifier:types:profile:error:]_block_invoke.371
+ __96+[HDDataTypeSourceOrderEntity enumerateOrderedSourceIDsForType:profile:transaction:error:block:]_block_invoke.370
+ __96-[HDClientAuthorizationOracle performIfAuthorizedToReadObjects:onQueue:usingBlock:errorHandler:]_block_invoke.361
+ __96-[HDClientAuthorizationOracle performIfAuthorizedToSaveObjects:onQueue:usingBlock:errorHandler:]_block_invoke.372
+ __96-[HDCloudSyncCachedCloudState resetServerChangeTokenForContainerIdentifier:databaseScope:error:]_block_invoke.307
+ __96-[HDTTRPromptController _presentTTRPromptForErrors:lastPromptBuild:lastPromptDate:currentBuild:]_block_invoke.371
+ __97+[HDLogicalSourceOrderEntity updateOrderedLogicalSourcesForType:transaction:error:updateHandler:]_block_invoke.360
+ __97+[HDLogicalSourceOrderEntity updateOrderedLogicalSourcesForType:transaction:error:updateHandler:]_block_invoke_2.361
+ __97-[HDHealthStoreServer remote_requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.390
+ __97-[HDSecondaryDevicePairingAgentTaskServer _setupTinkerProfileForRequest:metadata:acceptedShares:]_block_invoke.388
+ __98-[HDClientAuthorizationOracle performIfAuthorizedToDeleteObjects:onQueue:usingBlock:errorHandler:]_block_invoke.375
+ __98-[HDClientAuthorizationOracle(Privileged) updateDefaultAuthorizationStatusesForSource:completion:]_block_invoke.543
+ __98-[HDClientAuthorizationOracle(Privileged) updateDefaultAuthorizationStatusesForSource:completion:]_block_invoke.547
+ __98-[HDHealthStoreServer remote_deleteAllSamplesWithTypes:sourceBundleIdentifier:options:completion:]_block_invoke.508
+ __99+[HDAttachmentReferenceEntity filteredNonTombstoneReferences:transaction:error:enumerationHandler:]_block_invoke.412
+ __99+[HDDeviceKeyValueStorageEntryEntity fetchEntryForKey:domain:syncEntityIdentity:transaction:error:]_block_invoke.353
+ __99+[HDSourceEntity sourceForLogicalSourceID:localDeviceBundleIdentifier:localOnly:transaction:error:]_block_invoke.402
+ __99-[HDCloudSyncCoordinator fetchCloudDescriptionWithContext:updateCacheAndPrepareForSync:completion:]_block_invoke.430
+ __99-[HDSourceEntity deleteSourceWithTombstoneLogicalSourceID:syncIdentity:database:transaction:error:]_block_invoke.472
+ __Block_byref_object_copy_.316
+ __Block_byref_object_copy_.319
+ __Block_byref_object_copy_.322
+ __Block_byref_object_copy_.341
+ __Block_byref_object_copy_.342
+ __Block_byref_object_copy_.344
+ __Block_byref_object_copy_.379
+ __Block_byref_object_dispose_.317
+ __Block_byref_object_dispose_.320
+ __Block_byref_object_dispose_.323
+ __Block_byref_object_dispose_.342
+ __Block_byref_object_dispose_.343
+ __Block_byref_object_dispose_.345
+ __Block_byref_object_dispose_.380
+ ___51-[HDMirroredWorkoutSessionServer _flushPendingData]_block_invoke_2
+ ___HDAddAdHocConceptTable_block_invoke.464
+ ___HDAddHealthRecordsAccountCount_block_invoke.586
+ ___HDAddUniquenessChecksumToOriginalFHIRResourceEntity_block_invoke.1363
+ ___HDAdvanceUDCSyncAnchors_block_invoke.1389
+ ___HDCopyWorkoutTotalsToPrimaryActivity_block_invoke.613
+ ___HDFixInvalidContributorInDataProvenancesTable_block_invoke.630
+ ___HDInsertECGSymptomsAndCreateAssociationWithECGSamples_block_invoke.503
+ ___HDInsertECGSymptomsAndCreateAssociationWithECGSamples_block_invoke.506
+ ___HDInsertECGSymptomsAndCreateAssociationWithECGSamples_block_invoke.509
+ ___HDInsertECGSymptomsAndCreateAssociationWithECGSamples_block_invoke.510
+ ___HDInsertPrimaryActivityForRowAndMetadata_block_invoke.648
+ ___HDInsertPrimaryActivityForRowAndMetadata_block_invoke_2.654
+ ___HDMigrateAndDeleteProtectedOnboardingCompletionTable_block_invoke.400
+ ___HDMigrateClinicalAccountSyncAnchors_block_invoke.577
+ ___HDMigrateClinicalAccountSyncAnchors_block_invoke_2.581
+ ___HDMigrateClinicalSources_block_invoke.522
+ ___HDMigrateClinicalSources_block_invoke.547
+ ___HDMigrateClinicalSources_block_invoke_2.526
+ ___HDMigrateCycleTrackingOnboarding_block_invoke.977
+ ___HDMigrateCycleTrackingOnboarding_block_invoke.978
+ ___HDMigrateCycleTrackingOnboarding_block_invoke.985
+ ___HDMigrateECGClassificationAverageHRAndPayload_block_invoke.482
+ ___HDRemoveOtherCardioFitnessMedications_block_invoke.444
+ ___HDUpdateClinicalRecordEntities_block_invoke.897
+ ___HDUpdateClinicalRecordEntities_block_invoke.911
+ ___HDUpdateClinicalRecordEntities_block_invoke.912
+ ___HDUpdateClinicalRecordEntities_block_invoke_2.901
+ ___HDUpdateClinicalRecordEntities_block_invoke_2.916
+ ___HDUpdateMedicalRecordEntitiesTableWithOrigin_block_invoke.1001
+ ___HDUpdateMedicalRecordEntitiesTableWithOrigin_block_invoke.1005
+ ___HDUpdateMedicalRecordEntitiesTableWithOrigin_block_invoke_2.1006
+ ___HDUpdateMedicalRecordEntitiesTableWithOrigin_block_invoke_3.1010
+ ___ZL27_HDHFDataStoreWillOpenStoreP13HDHFDataStore_block_invoke.502
+ ___ZN55_HDConcreteStatisticsCollectionCalculatorImplementationI20HDStatisticsRelativeI20HDStatisticsCombinedI20HDStatisticsDiscrete24HDStatisticsTimeIntervalEEE28_primitiveInvalidateIntervalEP14NSDateIntervalPU15__autoreleasingP7NSError_block_invoke.549
+ ___block_descriptor_56_ea8_32s40r48r_e275_v80?0B8{vector<std::tuple<long long, HKSample *>, std::allocator<std::tuple<long long, HKSample *>>>=^v^v{?=^v}}12{vector<std::tuple<long long, HKDeletedObject *>, std::allocator<std::tuple<long long, HKDeletedObject *>>>=^v^v{?=^v}}36"HKSortedQueryAnchor"60B68"NSError"72l
+ ___block_descriptor_64_e8_32s40s48s56bs_e51_v32?0"NSDictionary"8"NSDictionary"16"NSError"24l
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e28_v24?0"NSData"8"NSError"16l
+ __block_literal_global.1035
+ __block_literal_global.1058
+ __block_literal_global.1099
+ __block_literal_global.1122
+ __block_literal_global.1163
+ __block_literal_global.313
+ __block_literal_global.330
+ __block_literal_global.343
+ __block_literal_global.344
+ __block_literal_global.345
+ __block_literal_global.347
+ __block_literal_global.348
+ __block_literal_global.350
+ __block_literal_global.355
+ __block_literal_global.360
+ __block_literal_global.361
+ __block_literal_global.365
+ __block_literal_global.373
+ __block_literal_global.379
+ __block_literal_global.380
+ __block_literal_global.381
+ __block_literal_global.384
+ __block_literal_global.385
+ __block_literal_global.386
+ __block_literal_global.399
+ __block_literal_global.401
+ __block_literal_global.403
+ __block_literal_global.406
+ __block_literal_global.407
+ __block_literal_global.409
+ __block_literal_global.413
+ __block_literal_global.419
+ __block_literal_global.421
+ __block_literal_global.431
+ __block_literal_global.436
+ __block_literal_global.439
+ __block_literal_global.443
+ __block_literal_global.446
+ __block_literal_global.449
+ __block_literal_global.450
+ __block_literal_global.454
+ __block_literal_global.456
+ __block_literal_global.457
+ __block_literal_global.469
+ __block_literal_global.471
+ __block_literal_global.474
+ __block_literal_global.477
+ __block_literal_global.484
+ __block_literal_global.488
+ __block_literal_global.492
+ __block_literal_global.494
+ __block_literal_global.504
+ __block_literal_global.506
+ __block_literal_global.509
+ __block_literal_global.511
+ __block_literal_global.516
+ __block_literal_global.519
+ __block_literal_global.521
+ __block_literal_global.526
+ __block_literal_global.531
+ __block_literal_global.538
+ __block_literal_global.539
+ __block_literal_global.550
+ __block_literal_global.552
+ __block_literal_global.575
+ __block_literal_global.589
+ __block_literal_global.593
+ __block_literal_global.595
+ __block_literal_global.597
+ __block_literal_global.600
+ __block_literal_global.603
+ __block_literal_global.613
+ __block_literal_global.616
+ __block_literal_global.624
+ __block_literal_global.632
+ __block_literal_global.640
+ __block_literal_global.642
+ __block_literal_global.650
+ __block_literal_global.652
+ __block_literal_global.654
+ __block_literal_global.657
+ __block_literal_global.671
+ __block_literal_global.672
+ __block_literal_global.673
+ __block_literal_global.687
+ __block_literal_global.699
+ __block_literal_global.702
+ __block_literal_global.728
+ __block_literal_global.731
+ __block_literal_global.732
+ __block_literal_global.744
+ __block_literal_global.746
+ __block_literal_global.751
+ __block_literal_global.770
+ __block_literal_global.771
+ __block_literal_global.775
+ __block_literal_global.785
+ __block_literal_global.786
+ __block_literal_global.788
+ __block_literal_global.792
+ __block_literal_global.803
+ __block_literal_global.808
+ __block_literal_global.813
+ __block_literal_global.842
+ __block_literal_global.866
+ __block_literal_global.907
+ __block_literal_global.930
+ __block_literal_global.937
+ __block_literal_global.971
+ __block_literal_global.972
+ __block_literal_global.976
+ __block_literal_global.994
+ _insertStatementKey.key.520
+ _objc_msgSend$_flushPendingClientUpdates
+ _objc_msgSend$cancelDisconnectTimerIfNeeded
+ _objc_msgSend$disconnectFromRemoteTimerFired
+ columnDefinitionsWithCount:.HDDeviceKeyValueStorageEntryEntityColumnDefinitions.400
+ columnDefinitionsWithCount:.columnDefinitions.416
- .str.292
- _OBJC_$_PROP_LIST_HDCloudSyncStatusProvider.440
- __100+[HDAlarmEventEntity deleteAllAlarmEventsWithClientIdentifier:transaction:enumerationHandler:error:]_block_invoke.323
- __100+[HDDataTypeSourceOrderEntity _updateOrderedSourcesForType:profile:transaction:error:updateHandler:]_block_invoke.348
- __100+[HDDataTypeSourceOrderEntity _updateOrderedSourcesForType:profile:transaction:error:updateHandler:]_block_invoke_2.349
- __100+[HDDeletedSampleEntity _deletedSamplesInProfile:queryStringBlock:bindingBlock:limit:error:handler:]_block_invoke.362
- __100-[HDNotificationInstructionDeletedObjectNotInDatabaseCriteria isValidWithDatabaseTransaction:error:]_block_invoke.305
- __100-[HDStaticSyncImportTask _queue_importStaticSyncChangesFromDirectory:syncStore:progress:completion:]_block_invoke.468
- __101+[HDWorkoutBuilderAssociatedObjectEntity enumerateAssociatedUUIDsForBuilder:transaction:error:block:]_block_invoke.310
- __101+[HDWorkoutBuilderAssociatedObjectEntity enumerateAssociatedUUIDsForBuilder:transaction:error:block:]_block_invoke_2.311
- __101-[HDCloudSyncVerifyAttachmentManagementRecordOperation _modifyCloudKitAndFinishWithManagementRecord:]_block_invoke.299
- __101-[HDSampleAggregateCacheStore _enumerateForInterval:cachedClass:nowDate:calendar:error:cacheHandler:]_block_invoke.311
- __101-[HDSampleAggregateCacheStore _enumerateForInterval:cachedClass:nowDate:calendar:error:cacheHandler:]_block_invoke.315
- __102+[HDAssociationSyncEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.303
- __102+[HDRaceRouteClusterEntity _insertRacingCluster:routeSnapshot:syncIdentity:transaction:profile:error:]_block_invoke.372
- __102+[HDSampleSyncEntity _predicateForSampleAgeWithMaximumObjectAgeByType:defaultMaxAge:sessionStartDate:]_block_invoke.421
- __102-[HDDaemonSyncEngine _performSyncTransactionForSession:store:anchorRangeMap:transactionContext:error:]_block_invoke.482
- __102-[HDDaemonSyncEngine _performSyncTransactionForSession:store:anchorRangeMap:transactionContext:error:]_block_invoke.485
- __103+[HDRaceRouteClusterEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.490
- __103+[HDRaceRouteClusterEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.493
- __103-[HDCloudSyncSharedSummaryPushPrepareOperation _pendingAndAcceptedParticipantRecordsInZone:completion:]_block_invoke.302
- __103-[HDExtendedDatabaseTransaction initWithDatabase:context:transactionTimeout:continuationTimeout:error:]_block_invoke.319
- __103-[HDExtendedDatabaseTransaction initWithDatabase:context:transactionTimeout:continuationTimeout:error:]_block_invoke.320
- __103-[HDProtectedDataOperation _notifyDelegateToPerformWorkWithDatabase:accessibilityAssertion:completion:]_block_invoke.365
- __104-[HDCloudSyncDeleteEmptyZonesOperation _validateZonesAreEmptyWithDeletionCandidates:container:database:]_block_invoke.305
- __104-[HDCloudSyncDeleteEmptyZonesOperation _validateZonesAreEmptyWithDeletionCandidates:container:database:]_block_invoke.309
- __104-[HDCloudSyncDeleteEmptyZonesOperation _validateZonesAreEmptyWithDeletionCandidates:container:database:]_block_invoke.317
- __104-[HDCloudSyncPullChangeRecordOperation _continuationForFetchedRecord:recordID:inMemoryAsset:fetchError:]_block_invoke.314
- __104-[HDCloudSyncPullChangeRecordOperation _continuationForFetchedRecord:recordID:inMemoryAsset:fetchError:]_block_invoke.315
- __104-[HDCloudSyncPullChangeRecordOperation _continuationForFetchedRecord:recordID:inMemoryAsset:fetchError:]_block_invoke.316
- __105+[HDMedicalUserDomainConceptEntity _tombstoneOldUnmappedUDCsWithProfile:transaction:nowDate:limit:error:]_block_invoke.354
- __105-[HDDatabaseValidationTaskServer remote_validateDatabase:clientCompletionHandler:errorHandlerIdentifier:]_block_invoke.293
- __105-[HDDatabaseValidationTaskServer remote_validateDatabase:clientCompletionHandler:errorHandlerIdentifier:]_block_invoke.295
- __105-[HDHealthStoreServer _saveValidatedDataObjects:skipInsertionFilter:transactionIdentifier:final:handler:]_block_invoke.406
- __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke.303
- __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke.306
- __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke.311
- __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke.316
- __105-[HDInsertSharedSummaryTransactionOperation _saveRecordsAndFinishWithProfile:repository:zone:completion:]_block_invoke_2.312
- __106-[HDActivitySummaryBuilder _enumerateActivitySummariesAndCachesWithPredicate:largestAnchor:error:handler:]_block_invoke.307
- __106-[HDBackgroundFeatureDeliveryManager periodicCountryMonitor:didFetchISOCountryCode:countryCodeProvenance:]_block_invoke.340
- __106-[HDCloudSyncPipelineStageSharedSummaryAddParticipant _addParticipantWithLookupInfo:ownerName:ownerEmail:]_block_invoke.318
- __106-[HDCloudSyncPipelineStageSharedSummaryAddParticipant _addParticipantWithLookupInfo:ownerName:ownerEmail:]_block_invoke.322
- __106-[HDCloudSyncPipelineStageSharedSummaryAddParticipant _addParticipantWithLookupInfo:ownerName:ownerEmail:]_block_invoke.325
- __107+[HDKeyValueEntity _validateModificationDatePolicyWithKey:domain:category:modificationDate:database:error:]_block_invoke.407
- __107+[HDObjectAuthorizationEntity authorizationRecordsForSamples:sourceEntity:sessionIdentifier:profile:error:]_block_invoke.392
- __107+[HDRaceRouteClusterEntity _pruneRaceRouteClustersFromWorkoutClusterUUID:eligibleEntity:transaction:error:]_block_invoke.435
- __107+[HDTypedAssociationSyncEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.305
- __107-[HDAppSubscriptionManager _updateSubscriptionsBasedOnBARSwitchState:lastLaunchTimes:dataCode:anchor:type:]_block_invoke.320
- __107-[HDCloudSyncPipelineStagePush _requiresFullSyncWithStagingStore:pushStores:reason:shardResponsible:error:]_block_invoke.316
- __107-[HDDemoDataFoodSampleGenerator generateObjectsForDemoPerson:fromTime:toTime:currentDate:objectCollection:]_block_invoke.370
- __107-[HDNanoSyncManager _queue_performNextProactiveSyncWithRemainingDevices:accessibilityAssertion:completion:]_block_invoke.713
- __108+[HDCloudSyncStoreEntity storeIdentifiersForOwnerIdentifier:containerIdentifier:syncIdentity:profile:error:]_block_invoke.378
- __108-[HDDatabaseValidationTaskServer remote_validateEntitiesWithClientCompletionHandler:errorHandlerIdentifier:]_block_invoke.299
- __108-[HDIngestDeviceKeyValueEntriesOperation _pullDeviceKeyValueEntriesForProfile:repository:transaction:error:]_block_invoke.300
- __109+[HDDeletedSampleEntity enumerateDeletedSamplesInProfile:createdOnOrAfter:createdBefore:limit:error:handler:]_block_invoke.347
- __109+[HDLogicalSourceOrderSyncEntity generateSyncObjectsForSession:syncAnchorRange:profile:messageHandler:error:]_block_invoke.433
- __109-[HDKeyValueDomain(WristTemperatureIdentifiers) _wristTemperatureResolvedSourceIdentifiersBySourceIdentifier]_block_invoke.300
- __109-[HDSecondaryDevicePairingAgentTaskServer remote_tearDownHealthSharingWithTinkerDeviceWithNRUUID:completion:]_block_invoke.345
- __109-[HDUserCharacteristicsManager _setUserCharacteristic:forType:shouldInsertSample:updateProfileAndSync:error:]_block_invoke.350
- __109-[HDUserCharacteristicsManager _setUserCharacteristic:forType:shouldInsertSample:updateProfileAndSync:error:]_block_invoke.354
- __110+[HDDeviceKeyValueStorageEntryEntity enumerateAllEntriesForSyncIdentity:transaction:error:enumerationHandler:]_block_invoke.338
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.418
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.419
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.425
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.432
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.420
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.428
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.436
- __110-[HDAuthorizationManager filteredAuthorizedObjectsForClient:anchor:bundleIdentifier:clientEntitlements:error:]_block_invoke.622
- __110-[HDWorkoutEffortRelationshipQueryServer associationsUpdatedForObject:subObject:type:behavior:objects:anchor:]_block_invoke.317
- __111+[HDQuantitySampleValueEnumerator orderedQuantityValuesBySeriesForPredicate:transaction:options:error:handler:]_block_invoke.294
- __111-[HDDatabase takeAccessibilityAssertionWithOwnerIdentifier:contextType:timeout:shouldPerformTransaction:error:]_block_invoke.578
- __111-[HDWatchSettingsReconciliationManager _queue_applyReconciledValueFromSettingValues:forSettingKeys:completion:]_block_invoke.320
- __111-[HDWatchSettingsReconciliationManager _queue_applyReconciledValueFromSettingValues:forSettingKeys:completion:]_block_invoke.322
- __111-[HDWorkoutBuilderStatisticsDataSource collectionCalculator:queryForInterval:error:sampleHandler:mergeHandler:]_block_invoke.301
- __112+[HDUserDomainConceptEntity _enumerateLinkCollectionsContainingTargetUUID:transaction:error:enumerationHandler:]_block_invoke.489
- __112-[HDDatabasePruningCoordinator _pruneProfilesWithIdentifiers:takeAccessibilityAssertion:shouldDefer:completion:]_block_invoke.319
- __112-[HDStatisticsCollectionCalculatorDefaultDataSource addValuesForQuantitySamples:calculator:includeSeries:error:]_block_invoke.309
- __113-[HDSeriesQuantityDataAggregator aggregateForState:collector:device:requestedAggregationDate:mode:options:error:]_block_invoke.313
- __113-[HDSeriesQuantityDataAggregator aggregateForState:collector:device:requestedAggregationDate:mode:options:error:]_block_invoke.324
- __113-[HDSeriesQuantityDataAggregator aggregateForState:collector:device:requestedAggregationDate:mode:options:error:]_block_invoke_2.314
- __115+[HDObjectAuthorizationEntity _setObjectAuthorizationRecords:syncProvenance:syncIdentity:skipErrors:profile:error:]_block_invoke.341
- __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.460
- __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.463
- __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.467
- __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.468
- __115-[HDAuthorizationManager handleObjectAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke_2.464
- __115-[HDCloudSyncHandleMissingManateeIdentityOperation _deleteZonesForLostManateeIdentitiesInZones:container:database:]_block_invoke.309
- __115-[HDCloudSyncHandleMissingManateeIdentityOperation _deleteZonesForLostManateeIdentitiesInZones:container:database:]_block_invoke.311
- __115-[HDCloudSyncHandleMissingManateeIdentityOperation _leaveSharesForLostManateeIdentitiesInZones:container:database:]_block_invoke.319
- __116+[HDAttachmentReferenceEntity enumerateReferencesForAttachmentIdentifier:type:transaction:error:enumerationHandler:]_block_invoke.373
- __116+[HDAttachmentReferenceEntity enumerateReferencesForAttachmentIdentifier:type:transaction:error:enumerationHandler:]_block_invoke.376
- __116+[HDSampleEntity deleteSamplesWithTypes:sourceEntities:profile:recursiveDeleteAuthorizationBlock:completionHandler:]_block_invoke.353
- __116+[HDSampleEntity deleteSamplesWithTypes:sourceEntities:profile:recursiveDeleteAuthorizationBlock:completionHandler:]_block_invoke_2.354
- __116-[HDCloudSyncPushReferenceTombstonesOperation _generateTombstoneRecordsToPushAndReferencesRecordsToDeleteWithError:]_block_invoke.295
- __116-[HDSummarySharingEntryManager updateEntryWithUUID:authorizationsToAdd:authorizationsToDelete:deleteOnCommit:error:]_block_invoke.313
- __117+[HDCachedCKDatabaseEntity entityForContainerIdentifier:databaseScope:userRecordName:transaction:shouldCreate:error:]_block_invoke.339
- __117+[HDLogicalSourceEntity lookUpOrCreateLogicalSourceWithBundleIdentifier:owningAppBundleIdentifier:transaction:error:]_block_invoke.351
- __117+[HDLogicalSourceEntity lookUpOrCreateLogicalSourceWithBundleIdentifier:owningAppBundleIdentifier:transaction:error:]_block_invoke.352
- __117+[HDLogicalSourceEntity lookUpOrCreateLogicalSourceWithBundleIdentifier:owningAppBundleIdentifier:transaction:error:]_block_invoke.354
- __117-[HDAnalyticsSubmissionCoordinator(Database) database_reportJournalMergeActivityResult:duration:interruptions:error:]_block_invoke.425
- __117-[HDCloudSyncFetchRecordsOperation _receivedLimitExceededError:fetchingRecordsWithIDs:container:database:completion:]_block_invoke.308
- __117-[HDWorkoutSessionTaskServer didUpdateGeneratedTypesWithConfiguration:sampleTypes:dataSource:didUpdateActivity:date:]_block_invoke.462
- __118-[HDClientDataCollectionTaskServer _queue_insertDatums:device:metadata:options:batchUUID:registrationUUID:completion:]_block_invoke.341
- __119-[HDInsertSharedSummaryTransactionOperation _persistRecordsWithRepository:transactionRecord:summaryRecords:completion:]_block_invoke.331
- __120-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSave:recordIDsToDelete:localEntries:protectionCategory:error:]_block_invoke.325
- __120-[HDCloudSyncSharedSummaryPushPruningOperation _findTransactionsToDelete:existingTransactionRecordsByZoneID:completion:]_block_invoke.295
- __120-[HDCloudSyncSharedSummaryPushPruningOperation _findTransactionsToDelete:existingTransactionRecordsByZoneID:completion:]_block_invoke.306
- __120-[HDCloudSyncSharedSummaryPushPruningOperation _findTransactionsToDelete:existingTransactionRecordsByZoneID:completion:]_block_invoke.307
- __120-[HDCloudSyncSharedSummaryPushPruningOperation _findTransactionsToDelete:existingTransactionRecordsByZoneID:completion:]_block_invoke_2.299
- __120-[HDDatabaseMigrator(Emet) _insertDeletedObjectTombstoneWithUUID:provenanceIdentifier:deletionDate:insertedRowID:error:]_block_invoke.583
- __122-[HDAuthorizationManager handleHealthConceptAuthorizationRequestsForBundleIdentifier:objectType:promptHandler:completion:]_block_invoke.501
- __122-[HDSharingAuthorizationRecipientStoreServer sharingAuthorizationManager:didAddSharingAuthorizations:recipientIdentifier:]_block_invoke.293
- __123-[HDDefaultAuthorizationSchemaProvider setAuthorizationStatuses:authorizationModes:bundleIdentifier:options:profile:error:]_block_invoke.314
- __123-[HDSecondaryDevicePairingAgentTaskServer remote_performEndToEndCloudSyncWithNRDeviceUUID:syncParticipantFirst:completion:]_block_invoke.310
- __123-[HDSecondaryDevicePairingAgentTaskServer remote_performEndToEndCloudSyncWithNRDeviceUUID:syncParticipantFirst:completion:]_block_invoke.313
- __123-[HDSecondaryDevicePairingAgentTaskServer remote_performEndToEndCloudSyncWithNRDeviceUUID:syncParticipantFirst:completion:]_block_invoke.318
- __123-[HDSecondaryDevicePairingAgentTaskServer remote_performEndToEndCloudSyncWithNRDeviceUUID:syncParticipantFirst:completion:]_block_invoke.324
- __123-[HDSecondaryDevicePairingAgentTaskServer remote_requestTinkerSharingOptInWithGuardianDisplayName:NRDeviceUUID:completion:]_block_invoke.299
- __124+[HDAttachmentReferenceEntity enumerateReferencesForObjectIdentifier:schemaIdentifier:transaction:error:enumerationHandler:]_block_invoke.367
- __124-[HDDatabasePruningTask enqueueMaintenanceOperationOnCoordinator:takeAccessibilityAssertion:nowDate:shouldDefer:completion:]_block_invoke.302
- __125+[HDAssociationEntity _findAssociationEntryWithParentID:childID:type:behavior:destinationSubObjectID:deleted:database:error:]_block_invoke.458
- __125+[HDCachedCKRecordZoneEntity requiresFetchForZoneWithContainerIdentifier:databaseScope:zoneName:ownerName:transaction:error:]_block_invoke.352
- __125-[HDSharingAuthorizationRecipientStoreServer sharingAuthorizationManager:didRemoveSharingAuthorizations:recipientIdentifier:]_block_invoke.297
- __125-[HDStatisticsCollectionCalculatorRelativeDataSource collectionCalculator:queryForInterval:error:sampleHandler:mergeHandler:]_block_invoke.294
- __126+[HDCachedSecureCKRecordEntity deleteRecordWithContainerIdentifier:databaseScope:zoneName:ownerName:recordName:profile:error:]_block_invoke.378
- __126-[HDHealthStoreServer _saveDataObjects:sourceEntity:sourceVersion:skipInsertionFilter:databaseAssertion:handler:creationDate:]_block_invoke.429
- __126-[HDLiveWorkoutDataSource workoutDataDestination:didUpdateGeneratedTypesWithConfiguration:sampleTypes:didUpdateActivity:date:]_block_invoke.438
- __127+[HDKeyValueEntity _insertValues:forKeys:modificationDates:domain:category:provenance:syncIdentity:updatePolicy:profile:error:]_block_invoke.411
- __127-[HDClientAuthorizationOracle(Privileged) _queue_beginAuthorizationRequestDelegateTransactionWithSessionIdentifier:completion:]_block_invoke.524
- __127-[HDStatisticsCollectionCalculatorAttenuatedDataSource collectionCalculator:queryForInterval:error:sampleHandler:mergeHandler:]_block_invoke.294
- __127-[_HDQuantitySampleSeriesEntityEncoder generateCodableRepresentationsForHFDKey:sample:maxBytesPerRepresentation:error:handler:]_block_invoke.709
- __130+[HDDeviceKeyValueStorageEntryEntity setData:forKey:domain:deviceContextID:syncEntityIdentity:modificationDate:transaction:error:]_block_invoke.351
- __130-[HDDatabaseChangesQueryServer _queue_detailedChangeUsingAnchorIndexStrategyForType:sinceAnchor:hasUnfrozenSeries:database:error:]_block_invoke.328
- __132-[HDDemoDataActivitySampleGenerator _generateWorkoutDataWithHeartRates:recoveryHeartRates:objectCollection:demoPerson:workoutState:]_block_invoke.809
- __133-[HDClientAuthorizationOracle enqueueAuthorizationRequestToWriteTypes:readTypes:authorizationNeededHandler:requestCompletionHandler:]_block_invoke.439
- __134+[HDCachedCKRecordEntity enumerateRecordIDsWithContainerIdentifier:databaseScope:zoneName:ownerName:profile:error:enumerationHandler:]_block_invoke.343
- __134+[HDDataEntity deleteDataObjects:restrictedSourceEntities:failIfNotFound:profile:recursiveDeleteAuthorizationBlock:completionHandler:]_block_invoke.490
- __134-[HDAuthorizationManager _authorizationRequestStatusForClientBundleIdentifier:writeTypes:readTypes:updateAuthorizationStatuses:error:]_block_invoke.413
- __135-[HDNanoSyncManager _queue_synchronizeWithOptions:restoreMessagesSentHandler:targetSyncStore:reason:accessibilityAssertion:completion:]_block_invoke.511
- __135-[HDNanoSyncManager _queue_synchronizeWithOptions:restoreMessagesSentHandler:targetSyncStore:reason:accessibilityAssertion:completion:]_block_invoke.519
- __136+[HDLocationSeriesSampleEntity _updateFrozenEntityToMatchReplacedUnfrozenEntity:unfrozenSeriesUUID:unfrozenSeriesHFDKey:database:error:]_block_invoke.359
- __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.342
- __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.343
- __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.346
- __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.349
- __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.350
- __138-[HDSummarySharingEntryIDSManager inviteSharingDataWithIdentifier:firstName:lastName:sharingAuthorizations:userWheelchairMode:completion:]_block_invoke.353
- __140-[HDAuthorizationManager enqueueObjectAuthorizationRequestForBundleIdentifier:context:promptIfNeeded:authorizationNeededHandler:completion:]_block_invoke.458
- __142+[HDRaceRouteLocationSeriesEntity enumerateRoutePointsForSeries:timestampAnchor:limit:startDuration:finishDuration:transaction:error:handler:]_block_invoke.339
- __146-[HDDataManager insertDataObjects:withProvenance:creationDate:skipInsertionFilter:updateSourceOrder:resolveAssociations:transactionContext:error:]_block_invoke.313
- __147+[HDDataExternalSyncIdentifierEntity populateSyncInfoForLocalSourceID:externalSyncObjectCode:syncIdentifier:deleted:database:objectIDOut:errorOut:]_block_invoke.355
- __150-[HDHealthStoreServer _queue_insertObjects:sourceEntity:sourceVersionOverride:shouldJournal:skipInsertionFilter:databaseAssertion:error:creationDate:]_block_invoke.437
- __150-[HDHealthStoreServer _queue_insertObjects:sourceEntity:sourceVersionOverride:shouldJournal:skipInsertionFilter:databaseAssertion:error:creationDate:]_block_invoke_2.438
- __151-[HDCloudSyncSharedSummaryParticipantProfileCreationOperation _createProfileWithUUID:contactIdentifier:firstName:lastName:ownerParticipant:completion:]_block_invoke.295
- __151-[HDCloudSyncSharedSummaryParticipantProfileCreationOperation _createProfileWithUUID:contactIdentifier:firstName:lastName:ownerParticipant:completion:]_block_invoke.296
- __154+[HDUserDomainConceptEducationContentSectionEntity enumerateLocalizedEducationContentSectionsWithEducationContentID:transaction:error:enumerationHandler:]_block_invoke.322
- __158-[HDCloudSyncSharedSummaryPushOperation performSharedSummaryPushWithTransactions:pendingAndAcceptedParticipants:authorizationIdentifiers:privateMetadataZone:]_block_invoke.305
- __158-[HDCloudSyncSharedSummaryPushOperation performSharedSummaryPushWithTransactions:pendingAndAcceptedParticipants:authorizationIdentifiers:privateMetadataZone:]_block_invoke.310
- __158-[HDCloudSyncSharedSummaryPushOperation performSharedSummaryPushWithTransactions:pendingAndAcceptedParticipants:authorizationIdentifiers:privateMetadataZone:]_block_invoke.313
- __160+[HDAssociationEntity _bulkInsertEntriesWithParentUUID:childIDs:provenance:syncIdentity:type:behavior:creationDate:destinationSubObjectReference:profile:error:]_block_invoke.447
- __162+[HDWorkoutZonesAssociationEntity _insertAssociationsForZonesSamplesWithUUIDs:withWorkoutUUID:syncProvenance:syncIdentity:ignoreDeletedObjects:transaction:error:]_block_invoke.335
- __185-[HDWorkoutTrainingLoadDataSource _queryEffortSampleValuesForWorkoutUUID:workoutPID:workoutStartDate:workoutEndDate:workoutActivityType:workoutDuration:sourceID:activity:sampleHandler:]_block_invoke.325
- __185-[HDWorkoutTrainingLoadDataSource _queryEffortSampleValuesForWorkoutUUID:workoutPID:workoutStartDate:workoutEndDate:workoutActivityType:workoutDuration:sourceID:activity:sampleHandler:]_block_invoke.327
- __186-[HDCloudSyncSharedSummaryPushOperation createRecordsToSaveWithTransactions:transactionRecords:participantZoneID:participant:authorizationIdentifiers:allRecordsToSave:zoneIDs:taskGroup:]_block_invoke.317
- __191+[HDAssociationEntity _insertEntriesWithParentUUID:childUUIDsData:provenance:syncIdentity:type:behavior:deleted:creationDate:destinationSubObjectReference:lastInsertedEntityID:context:error:]_block_invoke.432
- __208-[HDQuantityDistributionQueryServer _attenuatedSampleWalkBlockUsingDateIntervals:sqlitePredicate:dataFactor:distributionCalculator:computeAverageAndDuration:calculatorForAverageAndDuration:attenuationEngine:]_block_invoke.314
- __214-[HDQuantityDistributionQueryServer _standardSampleWalkBlockUsingDateIntervals:sqlitePredicate:dataFactor:distributionCalculator:computeAverageAndDuration:calculatorForAverageAndDuration:resolveOverlappingSamples:]_block_invoke.312
- __235+[HDAssociationEntity _insertEntriesWithParentUUID:childUUIDsData:provenance:syncIdentity:type:behavior:deleted:creationDate:destinationSubObjectReference:enforceSameSource:permitPendingAssociations:profile:lastInsertedEntityID:error:]_block_invoke.440
- __248+[HDDataProvenanceEntity insertOrLookupDataProvenanceForSyncProvenance:syncIdentity:originProductType:originSystemBuild:originOSVersion:localProductType:localSystemBuild:sourceVersion:timeZoneName:sourceID:deviceID:contributorID:transaction:error:]_block_invoke.396
- __248+[HDDataProvenanceEntity insertOrLookupDataProvenanceForSyncProvenance:syncIdentity:originProductType:originSystemBuild:originOSVersion:localProductType:localSystemBuild:sourceVersion:timeZoneName:sourceID:deviceID:contributorID:transaction:error:]_block_invoke.397
- __248+[HDDataProvenanceEntity insertOrLookupDataProvenanceForSyncProvenance:syncIdentity:originProductType:originSystemBuild:originOSVersion:localProductType:localSystemBuild:sourceVersion:timeZoneName:sourceID:deviceID:contributorID:transaction:error:]_block_invoke.399
- __257+[HDAuthorizationEntity _insertAuthorizationWithSourceIdentifier:dataTypeCode:authorizationStatus:authorizationRequest:authorizationMode:modificationDate:currentDate:syncProvenance:syncIdentity:objectAnchor:modificationEpoch:options:profile:database:error:]_block_invoke.421
- __257+[HDAuthorizationEntity _insertAuthorizationWithSourceIdentifier:dataTypeCode:authorizationStatus:authorizationRequest:authorizationMode:modificationDate:currentDate:syncProvenance:syncIdentity:objectAnchor:modificationEpoch:options:profile:database:error:]_block_invoke_2.422
- __28-[HDDevicePowerMonitor init]_block_invoke.300
- __28-[HDDevicePowerMonitor init]_block_invoke.304
- __32-[HDBiomeInterface sleepFocusOn]_block_invoke.298
- __32-[HDCloudSyncZone removeRecord:]_block_invoke.341
- __32-[HDCloudSyncZone removeRecord:]_block_invoke.345
- __32-[HDCloudSyncZone removeRecord:]_block_invoke.349
- __32-[HDCloudSyncZone removeRecord:]_block_invoke.353
- __32-[HDDaemon _setUpSignalHandlers]_block_invoke.431
- __35-[HDDeviceQueryServer _queue_start]_block_invoke.297
- __35-[HDDeviceQueryServer _queue_start]_block_invoke_2.308
- __36-[HDCacheDeleteCoordinator activate]_block_invoke.296
- __36-[HDCacheDeleteCoordinator activate]_block_invoke.297
- __36-[HDCacheDeleteCoordinator activate]_block_invoke.299
- __36-[HDCloudSyncCompoundOperation main]_block_invoke.304
- __36-[HDCloudSyncPipelineStagePull main]_block_invoke.304
- __36-[HDCloudSyncPipelineStagePush main]_block_invoke.304
- __37-[HDCloudSyncPushStoreOperation main]_block_invoke.319
- __37-[HDCloudSyncStateSyncOperation main]_block_invoke.301
- __37-[HDDatabase _mergeSecondaryJournals]_block_invoke.602
- __38-[HDDaemon _setupMemoryWarningHandler]_block_invoke.471
- __38-[HDDaemon _setupMemoryWarningHandler]_block_invoke.474
- __38-[HDNanoSyncManager invalidateAndWait]_block_invoke.311
- __39-[HDCloudSyncCreateZonesOperation main]_block_invoke.299
- __39-[HDCloudSyncCreateZonesOperation main]_block_invoke.305
- __39-[HDIDSPersistentDictionary didCancel:]_block_invoke.438
- __39-[HDQueryManager diagnosticDescription]_block_invoke.349
- __40-[HDCloudSyncAcceptSharesOperation main]_block_invoke.298
- __40-[HDDataProvenanceManager _loadDefaults]_block_invoke.313
- __40-[HDDataProvenanceManager _loadDefaults]_block_invoke.317
- __40-[HDWorkoutSessionServer setTaskServer:]_block_invoke.576
- __41-[HDCloudSyncCachedZone addRecord:error:]_block_invoke.375
- __41-[HDCloudSyncIgnoredErrorsOperation main]_block_invoke.306
- __41-[HDCloudSyncPipeline beginWithTaskTree:]_block_invoke.382
- __41-[HDCloudSyncPipeline beginWithTaskTree:]_block_invoke.384
- __41-[HDCloudSyncPipelineStageStateSync main]_block_invoke.302
- __41-[HDProfile _notifyProfileReadyObservers]_block_invoke.366
- __41-[HDProfile _notifyProfileReadyObservers]_block_invoke.371
- __41-[HDProfile _notifyProfileReadyObservers]_block_invoke.376
- __42-[HDCloudSyncDeleteSequenceOperation main]_block_invoke.298
- __42-[HDCloudSyncDeleteSequenceOperation main]_block_invoke.299
- __42-[HDCloudSyncLeaveAllSharesOperation main]_block_invoke.293
- __42-[HDCloudSyncPullReferencesOperation main]_block_invoke.298
- __42-[HDIDSPersistentDictionary objectForKey:]_block_invoke.351
- __42-[HDProfileManager _loadSecondaryProfiles]_block_invoke.335
- __43-[HDCloudSyncPipelineStageFetchShares main]_block_invoke.293
- __43-[HDWorkoutBuilderServer _didUpdateEvents:]_block_invoke.652
- __44-[HDAggregateDataCollector initWithProfile:]_block_invoke.436
- __44-[HDCloudSyncOperation delegateToOperation:]_block_invoke.353
- __44-[HDCloudSyncPullChangeRecordOperation main]_block_invoke.306
- __44-[HDStaticSyncExportTask runWithCompletion:]_block_invoke.319
- __45-[HDAppLauncher _queue_launchClientIfNeeded:]_block_invoke.302
- __45-[HDCloudSyncCachedZone deleteZoneWithError:]_block_invoke.301
- __45-[HDCloudSyncIgnoredErrorsPipelineStage main]_block_invoke.306
- __45-[HDCloudSyncLookupParticipantOperation main]_block_invoke.298
- __45-[HDCloudSyncParallelOperation addOperation:]_block_invoke.306
- __45-[HDCloudSyncPrepareForSharingOperation main]_block_invoke.296
- __45-[HDCloudSyncPushDeviceContextOperation main]_block_invoke.298
- __45-[HDCloudSyncPushDeviceContextOperation main]_block_invoke.300
- __45-[HDCloudSyncSharedSummaryPushOperation main]_block_invoke.293
- __45-[HDHFDataStore _lock_restoreHFDFromArchive:]_block_invoke.405
- __45-[HDWorkoutBuilderServer _didUpdateMetadata:]_block_invoke.640
- __45-[HDWorkoutRouteDataSource elevationUpdated:]_block_invoke.421
- __45-[HDWorkoutRouteDataSource elevationUpdated:]_block_invoke.425
- __45-[HDWorkoutRouteDataSource elevationUpdated:]_block_invoke.429
- __46-[HDCloudSyncCachedZone deleteRecordID:error:]_block_invoke.379
- __46-[HDCloudSyncDeleteStoreOnChildOperation main]_block_invoke.293
- __46-[HDCloudSyncDeleteStoreOnChildOperation main]_block_invoke.296
- __46-[HDCloudSyncDisableSyncLocallyOperation main]_block_invoke.295
- __46-[HDCloudSyncPushDeviceKeyValueOperation main]_block_invoke.303
- __46-[HDCloudSyncShareToParticipantOperation main]_block_invoke.307
- __46-[HDCloudSyncShareToParticipantOperation main]_block_invoke.308
- __46-[HDCloudSyncShareToParticipantOperation main]_block_invoke.310
- __46-[HDCloudSyncStatusProvider checkLastSyncDate]_block_invoke.337
- __46-[HDCloudSyncStatusProvider checkLastSyncDate]_block_invoke.341
- __46-[HDDaemon registerDaemonReadyObserver:queue:]_block_invoke.484
- __46-[HDQueryManager startQueryServer:completion:]_block_invoke.307
- __46-[HDSourceManager localDeviceSourceWithError:]_block_invoke.354
- __46-[HDSyncIdentityManager profileDidInitialize:]_block_invoke.362
- __46-[HDWorkoutSessionServer didBeginNewActivity:]_block_invoke.646
- __46-[HDWorkoutSessionServer didBeginNewActivity:]_block_invoke.650
- __46-[HDWorkoutSessionServer didBeginNewActivity:]_block_invoke_2.653
- __46-[_HDAWDPeriodicAction _doIfWaitingWithError:]_block_invoke.348
- __46-[_HDAWDPeriodicAction _doIfWaitingWithError:]_block_invoke.351
- __47-[HDAgeGatingManager _registerForNotifications]_block_invoke.312
- __47-[HDCloudSyncFinishOwnerTakeoverOperation main]_block_invoke.294
- __47-[HDCloudSyncFinishOwnerTakeoverOperation main]_block_invoke.298
- __47-[HDCloudSyncFinishOwnerTakeoverOperation main]_block_invoke.302
- __47-[HDCloudSyncFinishOwnerTakeoverOperation main]_block_invoke.306
- __47-[HDCloudSyncPipelineStageContextSyncPull main]_block_invoke.299
- __47-[HDCloudSyncPipelineStageContextSyncPush main]_block_invoke.303
- __47-[HDOTAFeatureAvailabilityManager daemonReady:]_block_invoke.312
- __47-[HDWorkoutBuilderServer _didUpdateStatistics:]_block_invoke.701
- __47-[HDWorkoutSessionServer _queue_generateError:]_block_invoke.759
- __47-[HDWorkoutSessionServer _queue_generateEvent:]_block_invoke.753
- __47-[HDWorkoutSessionServer _queue_generateEvent:]_block_invoke.756
- __48+[HDServiceEntity allServicesWithProfile:error:]_block_invoke.359
- __48-[HDCloudSyncCoordinator profileDidBecomeReady:]_block_invoke.341
- __48-[HDCloudSyncPipeline _queue_runStage:taskTree:]_block_invoke.405
- __48-[HDCloudSyncPipeline _queue_runStage:taskTree:]_block_invoke.409
- __48-[HDWorkoutSessionServer _recoverPersistedState]_block_invoke.596
- __48-[HDWorkoutSessionServer didEndCurrentActivity:]_block_invoke.658
- __48-[HDWorkoutSessionServer syncSessionEvent:date:]_block_invoke.715
- __49-[HDCloudSyncAddSharingParticipantOperation main]_block_invoke.312
- __49-[HDCloudSyncAddSharingParticipantOperation main]_block_invoke.313
- __49-[HDCloudSyncManager syncWithContext:completion:]_block_invoke.390
- __49-[HDCloudSyncMarkAllOwnersDisabledOperation main]_block_invoke.296
- __49-[HDCloudSyncPipelineStageLookupParticipant main]_block_invoke.297
- __49-[HDCloudSyncPipelineStageSharedSummaryPull main]_block_invoke.298
- __49-[HDCloudSyncRegisterSubscriptionsOperation main]_block_invoke.296
- __49-[HDQuantitySeriesManager samplesJournaled:type:]_block_invoke.330
- __49-[HDWorkoutSessionServer remoteSessionDidRecover]_block_invoke.720
- __50+[HDSampleEntity objectInsertionFilterForProfile:]_block_invoke.446
- __50-[HDAppSubscriptionManager profileDidBecomeReady:]_block_invoke.315
- __50-[HDCloudSyncPipelineStageDisableSyncLocally main]_block_invoke.292
- __50-[HDCloudSyncResetOperation _fetchDatabaseChanges]_block_invoke.302
- __50-[HDDaemon registerDaemonActivatedObserver:queue:]_block_invoke.485
- __50-[HDDataCollectionManager _dataCollectorBlacklist]_block_invoke.425
- __51-[HDCloudSyncCloudState cloudStateByRemovingZones:]_block_invoke.305
- __51-[HDQueryManager _lock_executeDatabaseAccessBlocks]_block_invoke.318
- __52-[HDCloudSyncSharedSummaryPushPrepareOperation main]_block_invoke.292
- __52-[HDDemoDataManager _queue_generateDemoDataIfNeeded]_block_invoke.297
- __52-[HDDemoDataManager _queue_generateDemoDataIfNeeded]_block_invoke.316
- __52-[HDLiveWorkoutDataSource addQuantities:dataSource:]_block_invoke.419
- __52-[HDLiveWorkoutDataSource addQuantities:dataSource:]_block_invoke.423
- __52-[HDLiveWorkoutDataSource addQuantities:dataSource:]_block_invoke_2.420
- __52-[HDQueryManager _lock_startQueryServer:completion:]_block_invoke.312
- __52-[HDSeriesBuilderServer _setClientState:completion:]_block_invoke.329
- __52-[HDSeriesSampleEntity canAddDatumInDatabase:error:]_block_invoke.344
- __52-[HDWorkoutBasicDataSource setSampleTypesToCollect:]_block_invoke.416
- __52-[HDWorkoutBasicDataSource setSampleTypesToCollect:]_block_invoke.421
- __52-[HDWorkoutLocationSmoother _queue_smoothNextSample]_block_invoke.390
- __53+[HDCorrelationSampleEntity _objectsWithIDs:profile:]_block_invoke.301
- __53+[HDUnitStringEntity storeUnitString:database:error:]_block_invoke.302
- __53+[HDUnitStringEntity storeUnitString:database:error:]_block_invoke.304
- __53-[HDCloudSyncResetOperation _deleteZonesWithZoneIDs:]_block_invoke.293
- __53-[HDQuantitySeriesManager insertValues:series:error:]_block_invoke.300
- __54+[HDDataEntity dataEntityForObject:transaction:error:]_block_invoke.500
- __54-[HDCloudSyncCachedZone recordsForClass:error:filter:]_block_invoke.344
- __54-[HDCloudSyncCachedZone recordsForClass:error:filter:]_block_invoke_2.345
- __54-[HDDataManager _addTransactionInsertionCommitBlocks:]_block_invoke.325
- __54-[HDDataManager _addTransactionInsertionCommitBlocks:]_block_invoke.327
- __54-[HDDataManager _addTransactionInsertionCommitBlocks:]_block_invoke.328
- __54-[HDLiveWorkoutDataSource addOtherSamples:dataSource:]_block_invoke.430
- __54-[HDPeriodicCountryMonitor _processCountryCodeResult:]_block_invoke.351
- __54-[HDUserCharacteristicsManager profileDidBecomeReady:]_block_invoke.372
- __54-[HDWorkoutBuilderServer _setupDataSource:identifier:]_block_invoke.759
- __54-[HDWorkoutEffortRelationshipQueryServer _queue_start]_block_invoke.297
- __55-[HDActiveDataAggregator _reconsiderDelayedAggregation]_block_invoke.313
- __55-[HDCloudSyncCachedZone recordForRecordID:class:error:]_block_invoke.356
- __55-[HDCloudSyncCachedZone recordForRecordID:class:error:]_block_invoke_2.357
- __55-[HDCloudSyncManager _persistErrorRequiringUserAction:]_block_invoke.472
- __55-[HDCloudSyncPullStoreOperation _fetchedChangeRecords:]_block_invoke.335
- __55-[HDDatabaseMigrator(Erie) erieProtectedMigrationSteps]_block_invoke.293
- __55-[HDFeatureAvailabilityManager registerObserver:queue:]_block_invoke.410
- __55-[HDHealthStoreServer remote_isProtectedDataAvailable:]_block_invoke.475
- __55-[HDQueryServer authorizedSamplesForClientWithSamples:]_block_invoke.380
- __55-[HDQueryServer authorizedSamplesForClientWithSamples:]_block_invoke.382
- __55-[HDWorkoutBuilderServer remote_addSamples:completion:]_block_invoke.604
- __55-[HDWorkoutBuilderServer remote_recoverWithCompletion:]_block_invoke.636
- __55-[HDWorkoutSessionServer _queue_startInvalidationTimer]_block_invoke.772
- __56-[HDActivitySummaryQueryServer _setUpInitialQueryHelper]_block_invoke.303
- __56-[HDCloudSyncPipelineStagePush _pushOperationWithStore:]_block_invoke.368
- __56-[HDWorkoutBuilderServer remote_addMetadata:completion:]_block_invoke.611
- __56-[HDWorkoutLocationSmoother _queue_deleteRoutesForTask:]_block_invoke.412
- __56-[HDWorkoutSessionTaskServer didEndActivity:dataSource:]_block_invoke.443
- __57-[HDDatabaseMigrator(Corry) corryProtectedMigrationSteps]_block_invoke.293
- __57-[HDDatabaseMigrator(Emet) emetUnprotectedMigrationSteps]_block_invoke.294
- __57-[HDDemoDataGenerator generateThroughEndDate:completion:]_block_invoke.305
- __57-[HDMetadataManager unitTest_rawMetadataForObject:error:]_block_invoke.314
- __57-[HDSourceEntity sourceBundleIdentifierInDatabase:error:]_block_invoke.454
- __57-[HDSourceEntity sourceBundleIdentifierInDatabase:error:]_block_invoke.457
- __57-[HDWorkoutSessionServer endCurrentActivityOnDate:error:]_block_invoke.673
- __58-[HDCloudSyncDeleteZonesOperation _deleteZones:container:]_block_invoke.305
- __58-[HDCloudSyncDeleteZonesOperation _deleteZones:container:]_block_invoke.307
- __58-[HDCloudSyncRemoveInvalidShareParticipantsOperation main]_block_invoke.304
- __58-[HDQuantitySampleSeriesEntity _isFrozenInDatabase:error:]_block_invoke.390
- __58-[HDSourceManager deleteSourceWithBundleIdentifier:error:]_block_invoke.413
- __58-[HDWorkoutBuilderServer _updateStatisticsPauseResumeMask]_block_invoke.707
- __58-[HDWorkoutBuilderServer _updateStatisticsPauseResumeMask]_block_invoke_2.708
- __58-[HDWorkoutSessionTaskServer addWorkoutEvents:dataSource:]_block_invoke.440
- __58-[HDWorkoutSessionTaskServer didBeginActivity:dataSource:]_block_invoke.442
- __59+[HDConceptIndexer _indexSample:profile:transaction:error:]_block_invoke.397
- __59-[HDCloudSyncStatusProvider fetchSyncStatusWithCompletion:]_block_invoke.299
- __59-[HDCloudSyncStatusProvider fetchSyncStatusWithCompletion:]_block_invoke.301
- __59-[HDCloudSyncStatusProvider fetchSyncStatusWithCompletion:]_block_invoke.302
- __59-[HDDatabaseMigrator(Cinar) cinarUnprotectedMigrationSteps]_block_invoke.294
- __59-[HDDatabaseMigrator(Eagle) eagleUnprotectedMigrationSteps]_block_invoke.293
- __59-[HDDatabaseMigrator(Monarch) _migrateSourcesTableForSync:]_block_invoke.349
- __59-[HDFakeDataCollector _lock_setupSwimmingGeneratorsAtTime:]_block_invoke.337
- __59-[HDWorkoutBuilderServer remote_removeMetadata:completion:]_block_invoke.616
- __59-[HDWorkoutSessionTaskServer remote_recoverWithCompletion:]_block_invoke.422
- __60+[HDDatabaseJournalDatabase _getIDForString:database:error:]_block_invoke.378
- __60+[HDDatabaseJournalDatabase _getIDForString:database:error:]_block_invoke.383
- __60+[HDSampleEntity dateIntervalsForSampleTypes:profile:error:]_block_invoke.406
- __60-[HDCloudSyncDeleteStoresOperation _individualZonesToDelete]_block_invoke.297
- __60-[HDCloudSyncSubscriptionNotificationHandler _enableAPSPush]_block_invoke.298
- __60-[HDJournalableOperation performOrJournalWithProfile:error:]_block_invoke.296
- __60-[HDMirroredWorkoutSessionServer setTargetState:date:error:]_block_invoke.353
- __60-[HDStatisticsCollectionQueryServer _queue_updateStatistics]_block_invoke.380
- __60-[HDSummarySharingEntryManager pauseActiveEntriesWithError:]_block_invoke.318
- __60-[HDSummarySharingEntryStoreServer sharingEntriesDidUpdate:]_block_invoke.298
- __61-[HDCloudSyncDetectSyncDisabledOperation _disableSyncLocally]_block_invoke.302
- __61-[HDCloudSyncManagerPipelineTask mainWithRepositories:error:]_block_invoke.304
- __61-[HDCloudSyncOperation chainFromOperation:transitionHandler:]_block_invoke.327
- __61-[HDDatabase _mergeSecondaryJournalsWithActivity:completion:]_block_invoke.603
- __61-[HDDatabaseMigrator(Tigris) _updateOriginVersionsWithError:]_block_invoke.424
- __61-[HDDatabaseMigrator(Tigris) tigrisUnprotectedMigrationSteps]_block_invoke.294
- __61-[HDSourceQueryServer _sourcesForObjectsOfType:filter:error:]_block_invoke.299
- __61-[HDWorkoutBuilderEntity configurationWithTransaction:error:]_block_invoke.371
- __61-[HDWorkoutBuilderServer _endActivityWithUUID:endDate:error:]_block_invoke.549
- __61-[HDWorkoutBuilderServer remote_addWorkoutEvents:completion:]_block_invoke.609
- __61-[HDWorkoutSessionServer _queue_generateConfigurationUpdate:]_block_invoke.760
- __62+[HDServiceEntity insertOrUpdateService:healthDatabase:error:]_block_invoke.342
- __62+[HDServiceEntity insertOrUpdateService:healthDatabase:error:]_block_invoke.345
- __62+[HDServiceEntity insertOrUpdateService:healthDatabase:error:]_block_invoke.349
- __62-[HDCloudSyncDeleteRecordsOperation _deleteRecords:container:]_block_invoke.308
- __62-[HDCloudSyncSharedSummarySynchronizeCloudStateOperation main]_block_invoke.298
- __62-[HDCloudSyncSharedSummarySynchronizeCloudStateOperation main]_block_invoke.301
- __62-[HDSourceManager createSourcesWithCodables:provenance:error:]_block_invoke.402
- __62-[HDSourceManager createSourcesWithCodables:provenance:error:]_block_invoke_2.404
- __62-[HDSyncIdentityEntity concreteIdentityWithTransaction:error:]_block_invoke.439
- __62-[HDUserCharacteristicsManager _queue_updateHasWatchOnAccount]_block_invoke.367
- __62-[HDWorkoutSessionServer _processTargetStoppingStateWithDate:]_block_invoke.602
- __63-[HDCloudSyncCompoundOperation addOperation:transitionHandler:]_block_invoke.328
- __63-[HDCloudSyncDeleteStoresOperation _deleteIndividualZoneStores]_block_invoke.305
- __63-[HDCloudSyncPipeline _queue_computeConfigurationWithTaskTree:]_block_invoke.401
- __63-[HDDatabaseMigrator(Monarch) monarchUnprotectedMigrationSteps]_block_invoke.294
- __63-[HDHealthStoreServer remote_deleteClientSourceWithCompletion:]_block_invoke.505
- __63-[HDStatisticsCollectionQueryServer _queue_useCachedStatistics]_block_invoke.419
- __63-[HDStatisticsCollectionQueryServer _queue_useCachedStatistics]_block_invoke.420
- __63-[HDStatisticsCollectionQueryServer _queue_useCachedStatistics]_block_invoke.424
- __63-[HDWorkoutBuilderServer remote_addWorkoutActivity:completion:]_block_invoke.625
- __63-[HDWorkoutSessionTaskServer didDisconnectFromRemoteWithError:]_block_invoke.451
- __64-[CMPedometer(HealthDaemon) hd_beginStreamingFromDatum:handler:]_block_invoke.383
- __64-[CMPedometer(HealthDaemon) hd_beginStreamingFromDatum:handler:]_block_invoke.385
- __64-[HDCloudSyncComputePullTargetsOperation _pullTargetsWithError:]_block_invoke.301
- __64-[HDCloudSyncManager cloudSyncRepositoriesForClient:completion:]_block_invoke.437
- __64-[HDCloudSyncModifyRecordsOperation _saveRecords:deleteRecords:]_block_invoke.315
- __64-[HDCloudSyncPullReferenceTombstonesOperation performWithError:]_block_invoke.297
- __64-[HDCloudSyncPullReferenceTombstonesOperation performWithError:]_block_invoke.298
- __64-[HDCloudSyncSharedSummarySynchronizeParticipantsOperation main]_block_invoke.294
- __64-[HDDaemonSyncEngine updateLocalVersionsForStore:profile:error:]_block_invoke.308
- __64-[HDFeatureAvailabilityManager _triggerImmediateSyncWithReason:]_block_invoke.409
- __64-[HDHealthStoreServer remote_deleteDataObjects:options:handler:]_block_invoke.462
- __64-[HDNanoSyncManager _queue_receiveTinkerOptInRequest:syncStore:]_block_invoke.824
- __64-[HDNanoSyncManager _scheduleResetReceivedNanoSyncAnchorsForHFD]_block_invoke.961
- __64-[HDNotificationManager postNotificationWithRequest:completion:]_block_invoke.326
- __64-[HDPeriodicCountryMonitor _fetchCountryIfNeededWithCompletion:]_block_invoke.335
- __64-[HDQuantitySeriesManager samplesAdded:type:anchor:transaction:]_block_invoke.327
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.555
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.556
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.560
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.563
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.571
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.574
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke.584
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke_2.564
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke_2.570
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke_2.575
- __64-[HDWorkoutBuilderServer stateMachine:didEnterState:date:error:]_block_invoke_3.576
- __64-[HDWorkoutSessionTaskServer _fetchOrSetupServerWithCompletion:]_block_invoke.469
- __65+[HDRaceRouteClusterEntity _entityForClusterUUID:database:error:]_block_invoke.397
- __65-[HDCloudSyncCoordinator resetAllProfilesWithContext:completion:]_block_invoke.417
- __65-[HDCloudSyncManagerTaskQueue _primitiveConsiderStartingNextTask]_block_invoke.294
- __65-[HDCloudSyncModifyRecordsOperation _evaluateErrorForTapToRadar:]_block_invoke.330
- __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.306
- __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.314
- __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.318
- __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.334
- __65-[HDDataEntityDeletionContext deleteInfoForObjectWithUUID:error:]_block_invoke.310
- __65-[HDDatabaseCorruptionTTRPrompter _popAlertWithRadarDescription:]_block_invoke.324
- __65-[HDDatabaseValueCache _storageForTransaction:createIfNecessary:]_block_invoke.329
- __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke.338
- __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke.343
- __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke_2.344
- __65-[HDSourceOrderManager updateOrderedSources:forObjectType:error:]_block_invoke.309
- __65-[HDSyncIdentityManager rollCurrentSyncIdentityWithReason:error:]_block_invoke.354
- __65-[HDWorkoutRouteBuilderServer _queue_insertRouteData:completion:]_block_invoke.301
- __65-[HDWorkoutRouteBuilderServer _queue_insertRouteData:completion:]_block_invoke.306
- __65-[HDWorkoutRouteBuilderServer _queue_insertRouteData:completion:]_block_invoke_2.307
- __65-[HDWorkoutSessionRapportSyncController _sendPendingTransactions]_block_invoke.369
- __66+[HDJournalChapterEnumerator _journalChaptersForURL:sorted:error:]_block_invoke.322
- __66+[HDRacePreviousRouteSchemaProvider _addWorkoutTableWithMigrator:]_block_invoke.496
- __66+[HDRacePreviousRouteSchemaProvider _addWorkoutTableWithMigrator:]_block_invoke_2.500
- __66+[HDRaceRouteSnapshotEntity insertSnapshotData:transaction:error:]_block_invoke.305
- __66+[HDRaceRouteSnapshotEntity insertSnapshotData:transaction:error:]_block_invoke.308
- __66+[HDWorkoutCondenser _condenseWorkout:entity:configuration:error:]_block_invoke.349
- __66-[HDClientDataCollectionTaskServer remote_registerWithCompletion:]_block_invoke.314
- __66-[HDCloudSyncFinishOwnerTakeoverOperation _deleteZones:container:]_block_invoke.315
- __66-[HDCloudSyncPullReferencesOperation _fetchAttachmentRecordAssets]_block_invoke.313
- __66-[HDCloudSyncPullReferencesOperation _fetchAttachmentRecordAssets]_block_invoke.315
- __66-[HDCloudSyncPullReferencesOperation _fetchAttachmentRecordAssets]_block_invoke.319
- __66-[HDCloudSyncStateSyncOperation _pushUpdatedStateRecordsForZones:]_block_invoke.328
- __66-[HDCoreMotionDataCollector _queue_forwardCoreMotionData:forType:]_block_invoke.309
- __66-[HDCoreMotionDataCollector _queue_forwardCoreMotionData:forType:]_block_invoke.311
- __66-[HDDatabaseControlServer _queryTypeCounts:withTransaction:error:]_block_invoke.325
- __66-[HDDatabaseMigrator(Boulder) _fixSyncProvenanceForPostOkemoZurs:]_block_invoke.308
- __66-[HDHealthStoreServer _holdActiveClientTransactionWithCompletion:]_block_invoke.543
- __66-[HDMedicalIDDataManager _triggerSyncForSuccessfulMedicalIDUpdate]_block_invoke.329
- __66-[HDNanoSyncManager _queue_receiveAuthorizationRequest:syncStore:]_block_invoke.934
- __66-[HDNanoSyncManager _queue_receiveAuthorizationRequest:syncStore:]_block_invoke.935
- __66-[HDNanoSyncManager _queue_receiveAuthorizationRequest:syncStore:]_block_invoke.939
- __66-[HDNanoSyncManager _queue_receiveAuthorizationRequest:syncStore:]_block_invoke.940
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.858
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.875
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.877
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.878
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.882
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.885
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.888
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.890
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.893
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.898
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.901
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke.903
- __66-[HDNanoSyncManager _queue_receiveTinkerPairingRequest:syncStore:]_block_invoke_2.904
- __66-[HDPairedFeaturePropertiesSyncManager synchronizeLocalProperties]_block_invoke.380
- __66-[HDSeriesBuilderServer _queue_discardIfAuthorizedWithCompletion:]_block_invoke.361
- __66-[HDWorkoutBuilderSampleQueryServer _queue_performHistoricalQuery]_block_invoke.309
- __66-[HDWorkoutBuilderSampleQueryServer _queue_performHistoricalQuery]_block_invoke.313
- __67-[HDCloudSyncAcceptSharesOperation _acceptSharesWithShareMetadata:]_block_invoke.308
- __67-[HDDatabaseMigrator(OkemoZurs) okemoZursUnprotectedMigrationSteps]_block_invoke.294
- __67-[HDDatabasePruningCoordinator performPeriodicActivity:completion:]_block_invoke.310
- __67-[HDHealthStoreServer _permissionBlockForRestrictedSourceEntities:]_block_invoke.449
- __67-[HDHealthStoreServer remote_setServerURL:forAssetType:completion:]_block_invoke.525
- __67-[HDMirroredWorkoutSessionServer didDisconnectFromRemoteWithError:]_block_invoke.322
- __67-[HDSourceManager setLocalDeviceSourceUUID:bundleIdentifier:error:]_block_invoke.339
- __68+[HDSampleEntity populatedSampleTypes:inDateInterval:profile:error:]_block_invoke.419
- __68+[HDSyncIdentityEntity _concreteIdentityForIdentity:database:error:]_block_invoke.436
- __68+[HDWorkoutClusterEntity clusterUUIDsForWorkoutUUIDs:profile:error:]_block_invoke.360
- __68-[HDCloudSyncContextSyncShim ingestRemoteDeviceContexts:completion:]_block_invoke.296
- __68-[HDDatabaseMigrator(Monarch) _migrateSourcesToProvenanceWithError:]_block_invoke.490
- __68-[HDDatabaseMigrator(Monarch) _migrateSourcesToProvenanceWithError:]_block_invoke_2.494
- __68-[HDHealthStoreServer remote_setCharacteristic:forDataType:handler:]_block_invoke.519
- __68-[HDLocationSeriesSampleEntity freezeWithTransaction:profile:error:]_block_invoke.344
- __68-[HDLocationSeriesSampleEntity freezeWithTransaction:profile:error:]_block_invoke.346
- __68-[HDNanoSyncManager _queue_recieveStartWorkoutAppRequest:syncStore:]_block_invoke.793
- __68-[HDProcessStateManager _lock_registerObserver:forBundleIdentifier:]_block_invoke.310
- __68-[HDUserCharacteristicsManager _queue_updateQuantityCharacteristics]_block_invoke.370
- __68-[HDWorkoutBuilderServer _runInBestWriteTransactionWithError:block:]_block_invoke.771
- __68-[HDWorkoutManager recoverAllActiveWorkoutSessionServersWithStates:]_block_invoke.395
- __68-[HDWorkoutSessionTaskServer updateWorkoutConfiguration:dataSource:]_block_invoke.441
- __69-[HDCloudSyncStateSyncOperation _performStateSyncInZones:completion:]_block_invoke.313
- __69-[HDDaemon obliterateAndTerminateProfiles:options:reason:completion:]_block_invoke.363
- __69-[HDDataManager deleteObjectsWithUUIDCollection:configuration:error:]_block_invoke.352
- __69-[HDDataManager deleteObjectsWithUUIDCollection:configuration:error:]_block_invoke.364
- __70-[HDAttachmentManager reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.369
- __70-[HDCloudSyncManager _queue_considerStartingBackstopSyncForThreshold:]_block_invoke.476
- __70-[HDDemoDataGenerator _insertIntoDatabaseObjectCollection:fromPerson:]_block_invoke.392
- __70-[HDDemoDataGenerator _insertIntoDatabaseObjectCollection:fromPerson:]_block_invoke.397
- __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.321
- __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.324
- __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.328
- __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.331
- __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke.334
- __70-[HDFakeDataCollector _lock_setupPedometerGeneratorsForActivity:time:]_block_invoke_2.335
- __70-[HDHealthStoreServer remote_fetchCharacteristicWithDataType:handler:]_block_invoke.516
- __70-[HDNanoSyncManager _queue_receiveChangeRequest:syncStore:completion:]_block_invoke.666
- __70-[HDRaceRouteClusterManager generateRaceRouteClustersWithLimit:error:]_block_invoke.298
- __70-[HDSharedSummaryTransactionQueryServer _queue_deliverAllTransactions]_block_invoke.297
- __70-[HDSummarySharingEntryIDSManager leaveInvitationWithUUID:completion:]_block_invoke.398
- __70-[HDSummarySharingEntryManager updateEntryWithUUID:pauseStatus:error:]_block_invoke.328
- __70-[HDUserDomainConceptManager _notifyObserversForUDC:type:transaction:]_block_invoke.392
- __70-[HDUserDomainConceptManager _notifyObserversForUDC:type:transaction:]_block_invoke.394
- __71-[HDCloudSyncCoordinator _queue_syncAllProfilesWithContext:completion:]_block_invoke.381
- __71-[HDCloudSyncCoordinator _queue_syncAllProfilesWithContext:completion:]_block_invoke.386
- __71-[HDCloudSyncCoordinator _queue_syncAllProfilesWithContext:completion:]_block_invoke_2.382
- __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.373
- __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.374
- __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.375
- __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.376
- __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.377
- __71-[HDSummarySharingEntryIDSManager acceptInvitationWithUUID:completion:]_block_invoke.380
- __71-[HDSummarySharingEntryIDSManager revokeInvitationWithUUID:completion:]_block_invoke.394
- __71-[HDSummarySharingEntryIDSManager revokeInvitationWithUUID:completion:]_block_invoke.395
- __71-[HDWorkoutBuilderSampleQueryServer workoutBuilderServer:addedSamples:]_block_invoke.324
- __71-[HDWorkoutSessionServer stopMirroringToCompanionDeviceWithCompletion:]_block_invoke.696
- __72+[HDRacePreviousRouteSchemaProvider _addRouteSnapshotTableWithMigrator:]_block_invoke.400
- __72+[HDRacePreviousRouteSchemaProvider _addRouteSnapshotTableWithMigrator:]_block_invoke.411
- __72+[HDRacePreviousRouteSchemaProvider _addRouteSnapshotTableWithMigrator:]_block_invoke_2.412
- __72+[HDRacePreviousRouteSchemaProvider _addRouteSnapshotTableWithMigrator:]_block_invoke_3.464
- __72-[HDCloudSyncAccountProvider disableAndDeleteAllSyncDataWithCompletion:]_block_invoke.306
- __72-[HDCloudSyncAccountProvider disableAndDeleteAllSyncDataWithCompletion:]_block_invoke.308
- __72-[HDCloudSyncCachedZone recordsForClass:epoch:error:enumerationHandler:]_block_invoke.334
- __72-[HDCloudSyncCachedZone recordsForClass:epoch:error:enumerationHandler:]_block_invoke.336
- __72-[HDCloudSyncDeleteStoresOperation _deleteUnifiedZoneStoresInContainer:]_block_invoke.318
- __72-[HDCloudSyncPipeline _queue_waitForCloudKitOperationDelayWithTaskTree:]_block_invoke.417
- __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.420
- __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.421
- __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.425
- __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.426
- __72-[HDHealthStoreServer remote_deleteObjectsWithUUIDs:options:completion:]_block_invoke.509
- __72-[HDMirroredWorkoutSessionServer syncTransitionToState:date:completion:]_block_invoke.329
- __72-[HDStatisticsCollectionQueryServer _queue_fetchAndDeliverAllStatistics]_block_invoke.395
- __72-[HDStatisticsCollectionQueryServer _queue_fetchAndDeliverAllStatistics]_block_invoke.396
- __72-[HDStatisticsCollectionQueryServer _queue_fetchAndDeliverAllStatistics]_block_invoke.401
- __72-[HDWorkoutCondenser _performPeriodicActivityWithBatchLimit:completion:]_block_invoke.420
- __72-[HDWorkoutCondenser _performPeriodicActivityWithBatchLimit:completion:]_block_invoke.421
- __72-[HDWorkoutSessionServer startMirroringToCompanionDeviceWithCompletion:]_block_invoke.682
- __73-[HDCloudSyncAccountProvider _performSyncForAccountChangeWithCompletion:]_block_invoke.346
- __73-[HDCloudSyncPushReferencesOperation _pushToCloudKitAndFinishForRecords:]_block_invoke.316
- __73-[HDCoreMotionDataCollector _queue_beginUpdatesWithTargetCollectionType:]_block_invoke.322
- __73-[HDDataEntityEnumerator enumerateIncludingDeletedObjects:error:handler:]_block_invoke.315
- __73-[HDDatabaseMigrator(OkemoZurs) _initializeDatabaseIdentifiersWithError:]_block_invoke.513
- __73-[HDDatabaseMigrator(OkemoZurs) _initializeDatabaseIdentifiersWithError:]_block_invoke.514
- __73-[HDDatabaseSchemaManager currentVersionForSchema:protectionClass:error:]_block_invoke.296
- __73-[HDNanoSyncManager _syncQueue_prepareForCompanionChangeWithStore:error:]_block_invoke.591
- __73-[HDWorkoutMirroringManager recoverMirroredWorkoutSessionWithCompletion:]_block_invoke.337
- __73-[HDWorkoutMirroringManager recoverMirroredWorkoutSessionWithCompletion:]_block_invoke.338
- __74+[HDSeriesSampleEntity freezeSeriesWithIdentifier:metadata:profile:error:]_block_invoke.330
- __74-[HDAnalyticsSubmissionCoordinator _locked_sendDailyAnalyticsWithTimeout:]_block_invoke.332
- __74-[HDAnalyticsSubmissionCoordinator _locked_sendDailyAnalyticsWithTimeout:]_block_invoke.334
- __74-[HDAnalyticsSubmissionCoordinator _locked_sendDailyAnalyticsWithTimeout:]_block_invoke.337
- __74-[HDAnalyticsSubmissionCoordinator _locked_sendDailyAnalyticsWithTimeout:]_block_invoke.339
- __74-[HDDataAggregator requestAggregationThroughDate:mode:options:completion:]_block_invoke.299
- __74-[HDDatabaseMigrator(Monarch) _fixDanglingSourcesAndProvenancesWithError:]_block_invoke.688
- __74-[HDDatabaseMigrator(Monarch) _fixDanglingSourcesAndProvenancesWithError:]_block_invoke_2.692
- __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke.303
- __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke.306
- __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke.309
- __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke.310
- __74-[HDPostInstallUpdateManager _postInstallUpdateHandlerDidFire:completion:]_block_invoke_2.311
- __74-[HDWorkoutBuilderSampleQueryServer workoutBuilderServer:addedQuantities:]_block_invoke.328
- __74-[HDWorkoutBuilderServer _lock_recoverPersistedDataWithTransaction:error:]_block_invoke.509
- __74-[_HDWorkoutEntityEncoder applyPropertiesToObject:persistentID:row:error:]_block_invoke.517
- __74-[_HDWorkoutEntityEncoder codableRepresentationForPersistentID:row:error:]_block_invoke.506
- __75-[HDCloudSyncObserverTaskServer _queue_instantiateCloudSyncObserverStatus:]_block_invoke.374
- __75-[HDCloudSyncObserverTaskServer _queue_instantiateCloudSyncObserverStatus:]_block_invoke_2.375
- __75-[HDCloudSyncUpdateCachedZonesOperation fetchChangesForContainer:database:]_block_invoke.298
- __75-[HDCloudSyncUpdateCachedZonesOperation fetchChangesForContainer:database:]_block_invoke.300
- __75-[HDCoreMotionDataCollector _didReceiveCoreMotionData:startingDatum:error:]_block_invoke.315
- __75-[HDCurrentActivitySummaryHelper _handleSignificantTimeChangeNotification:]_block_invoke.314
- __75-[HDDaemonSyncEngine _singleTransactionApplySyncChange:entity:store:error:]_block_invoke.311
- __75-[HDDatabaseMigrator(Cinar) _cinar_addSyncPrimaryColumnToSourcesWithError:]_block_invoke.321
- __75-[HDNanoSyncManager _queue_registerForTinkerOptInNotificationWithResponse:]_block_invoke.844
- __75-[HDReplaceObjectIdentifierOperation performWithProfile:transaction:error:]_block_invoke.294
- __75-[HDWorkoutBasicDataSource workoutSession:didChangeToState:fromState:date:]_block_invoke.457
- __75-[HDWorkoutBuilderServer remote_updateActivityWithUUID:endDate:completion:]_block_invoke.633
- __76+[HDQuantitySeriesDataEntity enumerateWithDatabase:predicate:error:handler:]_block_invoke.334
- __76-[HDActiveDataAggregator dataCollector:didCollectSensorData:device:options:]_block_invoke.325
- __76-[HDActiveDataAggregator dataCollector:didCollectSensorData:device:options:]_block_invoke.329
- __76-[HDActiveDataAggregator dataCollector:didCollectSensorData:device:options:]_block_invoke.330
- __76-[HDCloudSyncComputePullTargetsOperation _requestTapToRadarWithDescription:]_block_invoke.316
- __76-[HDCloudSyncCoordinator _syncAllProfilesViaGatedBackgroundTask:completion:]_block_invoke.357
- __76-[HDCloudSyncValidatePushTargetOperation _deleteOldSequenceRecordsAndFinish]_block_invoke.300
- __76-[HDIDSInvitationManager rescindInvitationWithUUID:serverAcknowledgedBlock:]_block_invoke.312
- __76-[HDNanoSyncManager _queue_receiveTinkerEndToEndCloudSyncRequest:syncStore:]_block_invoke.918
- __76-[HDNotificationSyncClient _pendingNotificationInstructionsForAction:error:]_block_invoke.310
- __76-[HDWorkoutSessionServer didReceiveDataFromRemoteWorkoutSession:completion:]_block_invoke.705
- __77+[HDAdHocConceptEntity _adHocConceptForIdentifier:options:transaction:error:]_block_invoke.344
- __77+[HDDataEntity insertDataObjects:insertionContext:profile:completionHandler:]_block_invoke.455
- __77+[HDDataEntity insertDataObjects:insertionContext:profile:completionHandler:]_block_invoke.462
- __77-[HDCloudSyncContextSyncShim lookupOrCreateLocalDeviceContextWithCompletion:]_block_invoke.293
- __77-[HDCloudSyncDeleteEmptyZonesOperation _deleteEmptyZones:container:database:]_block_invoke.296
- __77-[HDCloudSyncOwnerIdentifierManager _fetchDatabaseIdentifiersWithCompletion:]_block_invoke.303
- __77-[HDCloudSyncPipelineStageMedicalID _compoundSyncOperationWithConfiguration:]_block_invoke.305
- __77-[HDDatabase _performWhenDataProtectedByFirstUnlockIsAvailableOnQueue:block:]_block_invoke.436
- __77-[HDDatabase _performWhenDataProtectedByFirstUnlockIsAvailableOnQueue:block:]_block_invoke.440
- __77-[HDDeleteAttachmentReferenceOperation performWithProfile:transaction:error:]_block_invoke.294
- __77-[HDDeleteAttachmentReferenceOperation performWithProfile:transaction:error:]_block_invoke.299
- __77-[HDDeleteAttachmentReferenceOperation performWithProfile:transaction:error:]_block_invoke.305
- __77-[HDDeleteAttachmentReferenceOperation performWithProfile:transaction:error:]_block_invoke_2.303
- __77-[HDHealthStoreServer remote_splitTotalCalories:timeInterval:withCompletion:]_block_invoke.560
- __77-[HDHealthStoreServer remote_splitTotalCalories:timeInterval:withCompletion:]_block_invoke.563
- __77-[_HDObjectAuthorizationPromptSession endPromptTransactionWithSuccess:error:]_block_invoke.844
- __78+[HDAttachmentReferenceEntity insertTombstones:cloudStatus:transaction:error:]_block_invoke.418
- __78+[HDAttachmentReferenceEntity insertTombstones:cloudStatus:transaction:error:]_block_invoke.422
- __78+[HDAttachmentReferenceEntity insertTombstones:cloudStatus:transaction:error:]_block_invoke_2.423
- __78+[HDAttachmentReferenceEntity insertTombstones:cloudStatus:transaction:error:]_block_invoke_3.428
- __78+[HDDeletedSampleEntity insertCodableDeletedSamples:provenance:profile:error:]_block_invoke.374
- __78+[HDDeletedSampleEntity insertCodableDeletedSamples:provenance:profile:error:]_block_invoke.381
- __78+[HDLogicalSourceEntity logicalSourceIDForBundleIdentifier:transaction:error:]_block_invoke.323
- __78-[HDAggregateDataCollector _queue_fetchHistoricalDataForcedUpdate:completion:]_block_invoke.443
- __78-[HDAggregateDataCollector _queue_fetchHistoricalDataForcedUpdate:completion:]_block_invoke.448
- __78-[HDAggregateDataCollector _queue_fetchHistoricalDataForcedUpdate:completion:]_block_invoke.449
- __78-[HDCloudSyncRemoveSharingParticipantsOperation _saveUpdatedShares:container:]_block_invoke.299
- __78-[HDCloudSyncSeizeAbandonedStoresOperation _markPendingOwnerForSeizureTargets]_block_invoke.322
- __78-[HDCloudSyncStoreEntity updateShardStartDate:endDate:type:transaction:error:]_block_invoke.471
- __78-[HDDatabaseCoalescedWritePool _queue_performPendingWriteOperationsWithError:]_block_invoke.308
- __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke.630
- __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke.633
- __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke.647
- __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke_2.637
- __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke_2.651
- __78-[HDDatabaseMigrator(Monarch) _fixProvenancesWithZeroSourceOrDeviceWithError:]_block_invoke_3.655
- __78-[HDDefaultWorkoutSessionController _queue_assertionsPerStateForActivityType:]_block_invoke.381
- __78-[HDHealthStoreProviderServer remote_fetchAvailableIdentifiersWithCompletion:]_block_invoke.293
- __78-[HDKeyValueDomainManager batchNotificationForDomain:category:forTransaction:]_block_invoke.302
- __78-[HDNanoSyncManager _queue_recieveCompanionUserNotificationRequest:syncStore:]_block_invoke.806
- __78-[HDWorkoutTrainingLoadQueryHelper fetchTrainingLoadCollectionWithCompletion:]_block_invoke.300
- __79-[HDAuthorizationManager openAppForAuthorization:sessionIdentifier:completion:]_block_invoke.363
- __79-[HDAuthorizationManager openAppForAuthorization:sessionIdentifier:completion:]_block_invoke_2.364
- __79-[HDAuthorizationManager openAppForAuthorization:sessionIdentifier:completion:]_block_invoke_3.366
- __79-[HDCloudSyncManager configureForShareSetupMetadata:acceptedShares:completion:]_block_invoke.492
- __79-[HDCloudSyncManager configureForShareSetupMetadata:acceptedShares:completion:]_block_invoke.499
- __79-[HDCloudSyncRepairRegistryRecordsOperation _modifyRecordsAndFinish:container:]_block_invoke.298
- __79-[HDDatabaseTransaction performWithContext:error:block:inaccessibilityHandler:]_block_invoke.322
- __79-[HDHeartRateDataAggregator dataCollector:didCollectSensorData:device:options:]_block_invoke.309
- __79-[HDPostInstallUpdateManager _triggerMigrationForProfile:protected:completion:]_block_invoke.323
- __79-[HDSourceManager sourceEntityForClientSource:createOrUpdateIfNecessary:error:]_block_invoke.376
- __79-[HDWorkoutBuilderServer remote_updateActivityWithUUID:addMetadata:completion:]_block_invoke.635
- __79-[HDWorkoutClusterServer remote_generateRaceRouteClustersWithLimit:completion:]_block_invoke.301
- __80+[HDQuantitySampleSeriesEntity _insertDataObject:inDatabase:persistentID:error:]_block_invoke.359
- __80+[HDWorkoutCondenser _getProvenancesWithQuantityType:workout:transaction:error:]_block_invoke.363
- __80-[HDAggregateDataCollector _queue_processSensorData:lastSensorDatum:completion:]_block_invoke.460
- __80-[HDAggregateDataCollector _queue_processSensorData:lastSensorDatum:completion:]_block_invoke.464
- __80-[HDCloudSyncCoordinator _queue_syncProfilesWithIdentifiers:context:completion:]_block_invoke.395
- __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.296
- __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.315
- __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.335
- __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke.338
- __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke_2.316
- __80-[HDCloudSyncManager(Analytics) reportDailyAnalyticsWithCoordinator:completion:]_block_invoke_3.326
- __80-[HDCloudSyncPushSequenceOperation _startingSyncAnchorMapForStagingStore:error:]_block_invoke.345
- __80-[HDSecondaryDevicePairingAgentTaskServer _prepareGuardianForSharingForRequest:]_block_invoke.364
- __80-[HDWorkoutSessionServer beginNewActivityWithConfiguration:date:metadata:error:]_block_invoke.672
- __81+[HDUserDomainMedicalCodingStringEntity persistentIDForString:transaction:error:]_block_invoke.315
- __81+[HDUserDomainMedicalCodingStringEntity persistentIDForString:transaction:error:]_block_invoke.317
- __81+[HDUserDomainMedicalCodingStringEntity persistentIDForString:transaction:error:]_block_invoke_2.320
- __81-[HDActivitySummaryQueryHelper _queue_deliverActivitySummariesMatchingPredicate:]_block_invoke.303
- __81-[HDCloudSyncContextSyncShim fetchLocalKeyValueForProtectionCategory:completion:]_block_invoke.301
- __81-[HDCloudSyncStateSyncShim syncDidFinishWithResult:domain:stateStore:completion:]_block_invoke.308
- __81-[HDDatabaseMigrator(Emet) _emet_migrateWorkoutEventMetadataToProtobufWithError:]_block_invoke.322
- __81-[HDHealthStoreServer remote_setBackgroundDeliveryFrequency:forDataType:handler:]_block_invoke.489
- __81-[HDMetadataManager _metadataForObjectID:baseMetadata:keyFilter:statement:error:]_block_invoke.300
- __81-[HDWorkoutRouteBuilderServer _queue_finishRouteWithWorkout:metadata:completion:]_block_invoke.326
- __81-[HDWorkoutSessionRapportSyncController sendRequest:transaction:responseHandler:]_block_invoke.361
- __82+[HDWorkoutClusterComponentEntity associateWorkout:withCluster:transaction:error:]_block_invoke.299
- __82-[HDCloudSyncManager _primaryContainerIdentifiersForCurrentAccountWithCompletion:]_block_invoke.457
- __82-[HDCloudSyncRepairStoreRecordsOperation _saveRepairedRecords:container:database:]_block_invoke.304
- __82-[HDDatabase _new_protectedDataQueue_contentProtectionStateChanged:previousState:]_block_invoke.558
- __82-[HDDatabase _new_protectedDataQueue_contentProtectionStateChanged:previousState:]_block_invoke.559
- __82-[HDDatabase _old_protectedDataQueue_contentProtectionStateChanged:previousState:]_block_invoke.570
- __82-[HDHealthStoreServer remote_recalibrateEstimatesForSampleType:atDate:completion:]_block_invoke.347
- __82-[HDIDSPersistentDictionary _recordMessage:deviceID:type:outgoing:request:length:]_block_invoke.406
- __82-[HDWorkoutSessionServer enableAutomaticDetectionForActivityConfigurations:error:]_block_invoke.675
- __82-[HDWorkoutSessionServer stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.613
- __82-[HDWorkoutSessionServer stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.621
- __82-[HDWorkoutSessionServer stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.624
- __82-[HDWorkoutSessionServer stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.625
- __83+[HDLogicalSourceOrderEntity sourceIDsWithDataType:unorderedIDs:transaction:error:]_block_invoke.381
- __83-[HDCloudSyncManager _scheduleResetReceivedCloudSyncAnchorsAndRebaseForHFDRecovery]_block_invoke.367
- __83-[HDCloudSyncOwnerIdentifierManager cacheOwnerIdentifiersForContainers:completion:]_block_invoke.314
- __83-[HDCloudSyncPipelineStagePush _computePushAndCleanupOperationForPushStores:error:]_block_invoke.345
- __83-[HDCloudSyncPipelineStagePush _computePushAndCleanupOperationForPushStores:error:]_block_invoke.350
- __83-[HDCloudSyncPipelineStagePush _computePushAndCleanupOperationForPushStores:error:]_block_invoke.355
- __83-[HDDatabaseChangesQueryServer _queue_changesByTypeWithDatabase:sinceAnchor:error:]_block_invoke.310
- __83-[HDDatabaseMigrator(Whitetail) _addMaxObjectPersistentIDToKeyValueStoreWithError:]_block_invoke.399
- __83-[HDDeviceKeyValueStoreManager _deleteRemoteEntries:deviceContextByIdentity:error:]_block_invoke.321
- __83-[HDRestorableAlarmScheduler _queue_enqueueMaintenanceNotifyAndScheduleWithReason:]_block_invoke.319
- __83-[HDSharedSummaryManager removeSummariesWithPackage:names:transactionEntity:error:]_block_invoke.326
- __83-[HDWorkoutBuilderServer _addSamples:quantities:dataSource:shouldSavePriorToStart:]_block_invoke.523
- __83-[HDWorkoutBuilderServer _addSamples:quantities:dataSource:shouldSavePriorToStart:]_block_invoke.527
- __83-[HDWorkoutBuilderServer _addSamples:quantities:dataSource:shouldSavePriorToStart:]_block_invoke.531
- __83-[HDWorkoutBuilderServer _addSamples:quantities:dataSource:shouldSavePriorToStart:]_block_invoke.533
- __84+[HDCachedSecureCKRecordEntity insertOrUpdateWithRecordID:recordData:profile:error:]_block_invoke.367
- __84+[HDCloudSyncStoreEntity persistState:storeUUID:shouldReplace:healthDatabase:error:]_block_invoke.419
- __84+[HDCloudSyncStoreEntity persistState:storeUUID:shouldReplace:healthDatabase:error:]_block_invoke.427
- __84+[HDMetadataValueEntity _updateMetadataValueForKeyID:objectID:value:database:error:]_block_invoke.357
- __84-[HDCloudSyncPreparePushZoneForStoreOperation _createZoneWithIdentifier:forStoreId:]_block_invoke.308
- __84-[HDCloudSyncStateSyncShim mergeStateDataWithStore:domain:configuration:completion:]_block_invoke.302
- __84-[HDSleepPeriodSegmentArrayBuilder _computeStatisticsFromSamples:sampleFilterBlock:]_block_invoke.302
- __85+[HDRaceRouteClusterEntity _entityForLastWorkoutUUID:bestWorkoutUUID:database:error:]_block_invoke.407
- __85-[HDConceptIndexManager _delayedOperationQueue_scheduleConceptIndexUpdateWithReason:]_block_invoke.338
- __85-[HDHealthStoreServer remote_deleteDataObjectsOfType:matchingFilter:options:handler:]_block_invoke.472
- __85-[HDWorkoutMirroringManager rapportMessenger:didReceiveRequest:data:responseHandler:]_block_invoke.314
- __86+[HDAssociationEntity realizePendingAssociationsWithTransaction:startingAnchor:error:]_block_invoke.492
- __86+[HDWorkoutEntity mergeDataObject:provenance:profile:transaction:error:insertHandler:]_block_invoke.426
- __86+[HDWorkoutEntity mergeDataObject:provenance:profile:transaction:error:insertHandler:]_block_invoke.429
- __86-[HDCloudSyncManager(Analytics) _gatherAttachmentAnalyticsForZoneID:repository:error:]_block_invoke.352
- __86-[HDCloudSyncManager(Analytics) _gatherAttachmentAnalyticsForZoneID:repository:error:]_block_invoke.355
- __86-[HDCloudSyncMedicalIDPushOperation _pushMedicalIDRecordToCloudForContainer:database:]_block_invoke.299
- __87+[HDSyncAnchorEntity getMinimumSyncAnchorsOfType:anchorMap:updatedSince:profile:error:]_block_invoke.364
- __87+[HDSyncAnchorEntity minimumFrozenAnchorInEpochs:store:entityIdentifier:profile:error:]_block_invoke.515
- __87+[HDWorkoutClusterComponentEntity enumerateWorkoutsForCluster:transaction:error:block:]_block_invoke.310
- __87+[HDWorkoutClusterComponentEntity enumerateWorkoutsForCluster:transaction:error:block:]_block_invoke_2.311
- __87-[HDCloudSyncFetchRecordsOperation _fetchRecordsWithIDs:container:database:completion:]_block_invoke.298
- __87-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSaveAndDeleteWithCompletion:]_block_invoke.309
- __87-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSaveAndDeleteWithCompletion:]_block_invoke.311
- __87-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSaveAndDeleteWithCompletion:]_block_invoke.313
- __87-[HDCloudSyncPushDeviceKeyValueOperation _computeRecordsToSaveAndDeleteWithCompletion:]_block_invoke_2.314
- __87-[HDCloudSyncUpdateCachedRecordsOperation fetchRecordZoneChangesForContainer:database:]_block_invoke.294
- __87-[HDDataCollectionManager _requestAggregationThroughDate:type:mode:options:completion:]_block_invoke.376
- __87-[HDHealthStoreServer remote_requestConceptReadAuthorizationForType:filter:completion:]_block_invoke.367
- __87-[HDHealthStoreServer remote_requestConceptReadAuthorizationForType:filter:completion:]_block_invoke.370
- __87-[HDInsertSharedSummaryTransactionOperation performWithProfile:transaction:completion:]_block_invoke.294
- __87-[HDInsertSharedSummaryTransactionOperation performWithProfile:transaction:completion:]_block_invoke.299
- __87-[HDWorkoutEventsManager requestPendingEventsThroughDate:sessionIdentifier:completion:]_block_invoke.307
- __87-[HDWorkoutEventsManager requestPendingEventsThroughDate:sessionIdentifier:completion:]_block_invoke.309
- __88+[HDWorkoutBuilderEntity finishWorkoutBuilderWithIdentifier:dateInterval:profile:error:]_block_invoke.359
- __88+[HDWorkoutStatisticsEntity workoutStatisticsForActivityId:quantityType:database:error:]_block_invoke.367
- __88-[HDCloudSyncPushDeviceContextOperation _updateRecordsAdd:recordIDsToDelete:completion:]_block_invoke.319
- __88-[HDDataCollectionManager _requestAggregationThroughDate:types:mode:options:completion:]_block_invoke.371
- __88-[HDDataCollectionManager _requestAggregationThroughDate:types:mode:options:completion:]_block_invoke.374
- __88-[HDNanoSyncManager syncHealthDataWithOptions:reason:accessibilityAssertion:completion:]_block_invoke.316
- __88-[HDWorkoutSessionTaskServer remote_recoverAllActiveSessionsWithStates:date:completion:]_block_invoke.426
- __88-[HDWorkoutSessionTaskServer remote_recoverAllActiveSessionsWithStates:date:completion:]_block_invoke.427
- __89+[HDUserDomainConceptSyncEntity receiveSyncObjects:version:syncProvenance:profile:error:]_block_invoke.307
- __89+[HDUserDomainConceptSyncEntity receiveSyncObjects:version:syncProvenance:profile:error:]_block_invoke.309
- __89+[HDUserDomainConceptSyncEntity receiveSyncObjects:version:syncProvenance:profile:error:]_block_invoke.310
- __89-[HDCloudSyncComputePushTargetsOperation _pushTargetsForContainer:ownerIdentifier:error:]_block_invoke.308
- __89-[HDCloudSyncComputePushTargetsOperation _pushTargetsForContainer:ownerIdentifier:error:]_block_invoke.311
- __89-[HDHealthStoreServer remote_fetchModificationDateForCharacteristicWithDataType:handler:]_block_invoke.522
- __89-[HDHealthStoreServer remote_requestPerObjectReadAuthorizationForType:filter:completion:]_block_invoke.358
- __89-[HDHealthStoreServer remote_requestPerObjectReadAuthorizationForType:filter:completion:]_block_invoke.359
- __89-[HDHealthStoreServer remote_requestPerObjectReadAuthorizationForType:filter:completion:]_block_invoke.363
- __89-[HDIDSInvitationManager acceptInvitationWithUUID:codableObject:serverAcknowledgedBlock:]_block_invoke.318
- __89-[HDSourceManager _sourceFromEphemeralSource:provenance:createOrUpdateIfNecessary:error:]_block_invoke.365
- __89-[HDWorkoutBuilderServer remote_setTargetConstructionState:startDate:endDate:completion:]_block_invoke.600
- __89-[HDWorkoutBuilderServer remote_setTargetConstructionState:startDate:endDate:completion:]_block_invoke.601
- __89-[HDWorkoutBuilderServer remote_setTargetConstructionState:startDate:endDate:completion:]_block_invoke.602
- __90+[HDCachedSecureCKRecordEntity protectedRecordDataForUnprotectedEntity:transaction:error:]_block_invoke.374
- __90+[HDLocationSeriesHFDMigrationEntity _migrateSeriesWithKey:toSQLFromStore:database:error:]_block_invoke.315
- __90+[HDQuantitySeriesHFDMigrationEntity _migrateSeriesWithKey:toSQLFromStore:database:error:]_block_invoke.301
- __90+[HDRaceRouteLocationSeriesEntity createRoutePointsFromWorkout:transaction:profile:error:]_block_invoke.325
- __90+[HDRaceRouteLocationSeriesEntity createRoutePointsFromWorkout:transaction:profile:error:]_block_invoke.327
- __90+[HDRaceRouteLocationSeriesEntity createRoutePointsFromWorkout:transaction:profile:error:]_block_invoke_2.329
- __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.352
- __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.353
- __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.359
- __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.366
- __90-[HDCloudSyncObserverTaskServer _queue_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke_2.360
- __90-[HDCloudSyncObserverTaskServer remote_startSyncIfRestoreNotCompletedWithUUID:completion:]_block_invoke.341
- __90-[HDCloudSyncPullChangeRecordOperation _persistFetchedArchiveAsset:protocolVersion:error:]_block_invoke.338
- __90-[HDCloudSyncPullChangeRecordOperation _persistFetchedArchiveAsset:protocolVersion:error:]_block_invoke.340
- __90-[HDCloudSyncPushSequenceOperation _pushRecords:recordIDsToDelete:containerID:completion:]_block_invoke.378
- __90-[HDCloudSyncPushSequenceOperation _pushRecords:recordIDsToDelete:containerID:completion:]_block_invoke.381
- __90-[HDCloudSyncRegisterSubscriptionsOperation _registerSubscriptionsWithIdentifer:database:]_block_invoke.315
- __90-[HDCloudSyncSharedSummaryPushPruningOperation _modifyRecordsAndFinish:recordIDsToDelete:]_block_invoke.322
- __90-[HDDataAggregator persistForCollector:usedDatums:source:device:error:persistenceHandler:]_block_invoke.323
- __90-[HDDataAggregator persistForCollector:usedDatums:source:device:error:persistenceHandler:]_block_invoke.326
- __90-[HDDataAggregator persistForCollector:usedDatums:source:device:error:persistenceHandler:]_block_invoke.329
- __91+[HDCloudSyncTapToRadar showTapToRadarRequestWithTitle:message:proceed:disable:completion:]_block_invoke.297
- __91+[HDLocationSeriesDataEntity _enumerateWithDatabase:predicate:forValidation:error:handler:]_block_invoke.359
- __91+[HDQuantitySampleValueEnumerator quantityValuesForType:from:to:transaction:error:handler:]_block_invoke.341
- __91-[HDCloudSyncSummarySharingEntryShim disableAllSharingEntriesWithConfiguration:completion:]_block_invoke.297
- __91-[HDWorkoutBuilderEntity _createTemporaryProtectedAssociatedSampleListInTransaction:error:]_block_invoke.446
- __91-[HDWorkoutBuilderEntity _createTemporaryProtectedAssociatedSampleListInTransaction:error:]_block_invoke_2.447
- __92+[HDLocationSeriesSampleEntity insertLocationData:seriesIdentifier:assertion:profile:error:]_block_invoke.313
- __92+[HDSyncStoreEntity activeStoresForRestrictionPredictePruningInProfile:referenceDate:error:]_block_invoke.371
- __92+[HDWorkoutBuilderAssociatedSeriesEntity enumerateSeriesForBuilder:transaction:error:block:]_block_invoke.315
- __92-[HDBatchedQueryServer batchObjectsWithEnumerator:includeDeletedObjects:error:batchHandler:]_block_invoke.297
- __92-[HDClientDataCollectionTaskServer dataAggregator:requestsCollectionThroughDate:completion:]_block_invoke.356
- __92-[HDClientDataCollectionTaskServer dataAggregator:requestsCollectionThroughDate:completion:]_block_invoke.357
- __92-[HDClientDataCollectionTaskServer dataAggregator:requestsCollectionThroughDate:completion:]_block_invoke.358
- __92-[HDClientDataCollectionTaskServer dataAggregator:requestsCollectionThroughDate:completion:]_block_invoke.363
- __92-[HDCloudSyncCoordinator(CloudSyncJournalMerge) _mergeCloudSyncJournalsForProfile:taskTree:]_block_invoke.301
- __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.306
- __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.308
- __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.309
- __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.313
- __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.319
- __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.323
- __92-[HDCloudSyncUpdateCachedRecordsOperation _fetchChangesForRecordZoneIDs:container:database:]_block_invoke.324
- __92-[HDHealthStoreServer _remote_associateSampleUUIDs:withSampleUUID:type:behavior:completion:]_block_invoke.479
- __93+[HDMedicationDoseEventEntity _logPersistedDoseEventOnCommitDatabase:doseEvent:persistentID:]_block_invoke.387
- __93-[HDAppSubscriptionManager _updateObservationStatusForDataTypeCode:lastAppLaunchTimes:error:]_block_invoke.344
- __93-[HDNotificationInstructionObjectNotInDatabaseCriteria isValidWithDatabaseTransaction:error:]_block_invoke.305
- __93-[HDSourceManager _logicalSourceIDsWithoutLocalSourceForSourcesWithPredicate:database:error:]_block_invoke.432
- __93-[HDSourceOrderManager _sourceOrderForCodableSourceOrder:transactionCache:transaction:error:]_block_invoke.319
- __94+[HDObjectAuthorizationEntity authorizationStatusForSamplesOfType:sourceEntity:profile:error:]_block_invoke.386
- __94-[HDActiveDataAggregator _aggregateForCollector:device:requestedAggregationDate:mode:options:]_block_invoke.299
- __94-[HDActiveDataAggregator _aggregateForCollector:device:requestedAggregationDate:mode:options:]_block_invoke.302
- __94-[HDActiveDataAggregator _aggregateForCollector:device:requestedAggregationDate:mode:options:]_block_invoke.305
- __94-[HDIngestDeviceContextsOperation _pullDeviceContextsForProfile:repository:transaction:error:]_block_invoke.299
- __94-[HDRestorableAlarmScheduler _queue_notifyClientsOfDueEventsAndScheduleNextFireDateWithError:]_block_invoke.329
- __94-[HDWorkoutBasicDataSource _workoutDataDestination:requestsSamplesOfType:from:to:transaction:]_block_invoke.445
- __94-[HDWorkoutManager generatePauseOrResumeRequestAllowingBackgroundRuntime:metadata:completion:]_block_invoke.374
- __95+[HDAppSubscriptionAppLaunchEntity insertOrUpdateAppSDKVersionToken:forBundleID:profile:error:]_block_invoke.391
- __95+[HDAppSubscriptionAppLaunchEntity insertOrUpdateAppSDKVersionToken:forBundleID:profile:error:]_block_invoke.394
- __95+[HDAuthorizationEntity _nextModificationEpochForSourceIdentifier:type:profile:database:error:]_block_invoke.430
- __95+[HDLocationSeriesSampleEntity _insertCodableSeriesDataFromObject:persistentID:database:error:]_block_invoke.297
- __95-[HDCloudSyncPushReferenceTombstonesOperation _modifyCloudWithRecordsToSave:recordIDsToDelete:]_block_invoke.309
- __95-[HDCloudSyncSummarySharingEntryShim sharingEntryExistsWithPredicate:configuration:completion:]_block_invoke.299
- __95-[HDDatabaseJournal _mergeJournalChapter:profile:accessibilityAssertion:shouldContinueHandler:]_block_invoke.367
- __95-[HDQueryControlServer queryServer:requestsAuthorizationWithContext:promptIfNeeded:completion:]_block_invoke.308
- __95-[HDSampleAggregateCachingSession _writeToDatabaseOnCachePersistenceQueueWithBlock:completion:]_block_invoke.308
- __96+[HDAuthorizationEntity readAuthorizationStatusesByTypeForBundleIdentifier:types:profile:error:]_block_invoke.362
- __96+[HDDataTypeSourceOrderEntity enumerateOrderedSourceIDsForType:profile:transaction:error:block:]_block_invoke.361
- __96-[HDClientAuthorizationOracle performIfAuthorizedToReadObjects:onQueue:usingBlock:errorHandler:]_block_invoke.352
- __96-[HDClientAuthorizationOracle performIfAuthorizedToSaveObjects:onQueue:usingBlock:errorHandler:]_block_invoke.363
- __96-[HDCloudSyncCachedCloudState resetServerChangeTokenForContainerIdentifier:databaseScope:error:]_block_invoke.298
- __96-[HDTTRPromptController _presentTTRPromptForErrors:lastPromptBuild:lastPromptDate:currentBuild:]_block_invoke.362
- __97+[HDLogicalSourceOrderEntity updateOrderedLogicalSourcesForType:transaction:error:updateHandler:]_block_invoke.351
- __97+[HDLogicalSourceOrderEntity updateOrderedLogicalSourcesForType:transaction:error:updateHandler:]_block_invoke_2.352
- __97-[HDHealthStoreServer remote_requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.381
- __97-[HDSecondaryDevicePairingAgentTaskServer _setupTinkerProfileForRequest:metadata:acceptedShares:]_block_invoke.379
- __98-[HDClientAuthorizationOracle performIfAuthorizedToDeleteObjects:onQueue:usingBlock:errorHandler:]_block_invoke.366
- __98-[HDClientAuthorizationOracle(Privileged) updateDefaultAuthorizationStatusesForSource:completion:]_block_invoke.534
- __98-[HDClientAuthorizationOracle(Privileged) updateDefaultAuthorizationStatusesForSource:completion:]_block_invoke.538
- __98-[HDHealthStoreServer remote_deleteAllSamplesWithTypes:sourceBundleIdentifier:options:completion:]_block_invoke.499
- __99+[HDAttachmentReferenceEntity filteredNonTombstoneReferences:transaction:error:enumerationHandler:]_block_invoke.403
- __99+[HDDeviceKeyValueStorageEntryEntity fetchEntryForKey:domain:syncEntityIdentity:transaction:error:]_block_invoke.344
- __99+[HDSourceEntity sourceForLogicalSourceID:localDeviceBundleIdentifier:localOnly:transaction:error:]_block_invoke.393
- __99-[HDCloudSyncCoordinator fetchCloudDescriptionWithContext:updateCacheAndPrepareForSync:completion:]_block_invoke.421
- __99-[HDSourceEntity deleteSourceWithTombstoneLogicalSourceID:syncIdentity:database:transaction:error:]_block_invoke.463
- __Block_byref_object_copy_.307
- __Block_byref_object_copy_.310
- __Block_byref_object_copy_.313
- __Block_byref_object_copy_.323
- __Block_byref_object_copy_.333
- __Block_byref_object_copy_.335
- __Block_byref_object_copy_.370
- __Block_byref_object_dispose_.308
- __Block_byref_object_dispose_.311
- __Block_byref_object_dispose_.314
- __Block_byref_object_dispose_.324
- __Block_byref_object_dispose_.334
- __Block_byref_object_dispose_.336
- __Block_byref_object_dispose_.371
- ___HDAddAdHocConceptTable_block_invoke.455
- ___HDAddHealthRecordsAccountCount_block_invoke.577
- ___HDAddUniquenessChecksumToOriginalFHIRResourceEntity_block_invoke.1354
- ___HDAdvanceUDCSyncAnchors_block_invoke.1380
- ___HDCopyWorkoutTotalsToPrimaryActivity_block_invoke.604
- ___HDFixInvalidContributorInDataProvenancesTable_block_invoke.621
- ___HDInsertECGSymptomsAndCreateAssociationWithECGSamples_block_invoke.491
- ___HDInsertECGSymptomsAndCreateAssociationWithECGSamples_block_invoke.494
- ___HDInsertECGSymptomsAndCreateAssociationWithECGSamples_block_invoke.497
- ___HDInsertECGSymptomsAndCreateAssociationWithECGSamples_block_invoke.501
- ___HDInsertPrimaryActivityForRowAndMetadata_block_invoke.639
- ___HDInsertPrimaryActivityForRowAndMetadata_block_invoke_2.645
- ___HDMigrateAndDeleteProtectedOnboardingCompletionTable_block_invoke.391
- ___HDMigrateClinicalAccountSyncAnchors_block_invoke.559
- ___HDMigrateClinicalAccountSyncAnchors_block_invoke_2.572
- ___HDMigrateClinicalSources_block_invoke.513
- ___HDMigrateClinicalSources_block_invoke.538
- ___HDMigrateClinicalSources_block_invoke_2.517
- ___HDMigrateCycleTrackingOnboarding_block_invoke.968
- ___HDMigrateCycleTrackingOnboarding_block_invoke.969
- ___HDMigrateCycleTrackingOnboarding_block_invoke.976
- ___HDMigrateECGClassificationAverageHRAndPayload_block_invoke.473
- ___HDRemoveOtherCardioFitnessMedications_block_invoke.435
- ___HDUpdateClinicalRecordEntities_block_invoke.888
- ___HDUpdateClinicalRecordEntities_block_invoke.902
- ___HDUpdateClinicalRecordEntities_block_invoke.903
- ___HDUpdateClinicalRecordEntities_block_invoke_2.892
- ___HDUpdateClinicalRecordEntities_block_invoke_2.907
- ___HDUpdateMedicalRecordEntitiesTableWithOrigin_block_invoke.992
- ___HDUpdateMedicalRecordEntitiesTableWithOrigin_block_invoke.996
- ___HDUpdateMedicalRecordEntitiesTableWithOrigin_block_invoke_2.997
- ___HDUpdateMedicalRecordEntitiesTableWithOrigin_block_invoke_3.1001
- ___ZL27_HDHFDataStoreWillOpenStoreP13HDHFDataStore_block_invoke.493
- ___ZN55_HDConcreteStatisticsCollectionCalculatorImplementationI20HDStatisticsRelativeI20HDStatisticsCombinedI20HDStatisticsDiscrete24HDStatisticsTimeIntervalEEE28_primitiveInvalidateIntervalEP14NSDateIntervalPU15__autoreleasingP7NSError_block_invoke.540
- ___block_descriptor_48_e8_32s40bs_e51_v32?0"NSDictionary"8"NSDictionary"16"NSError"24l
- ___block_descriptor_56_e8_32s40s48bs_e28_v24?0"NSData"8"NSError"16l
- ___block_descriptor_56_ea8_32s40r48r_e267_v80?0B8{vector<std::tuple<long long, HKSample *>, std::allocator<std::tuple<long long, HKSample *>>>=^v^v^v}12{vector<std::tuple<long long, HKDeletedObject *>, std::allocator<std::tuple<long long, HKDeletedObject *>>>=^v^v^v}36"HKSortedQueryAnchor"60B68"NSError"72l
- __block_literal_global.1008
- __block_literal_global.1049
- __block_literal_global.1072
- __block_literal_global.1113
- __block_literal_global.1136
- __block_literal_global.294
- __block_literal_global.296
- __block_literal_global.298
- __block_literal_global.300
- __block_literal_global.301
- __block_literal_global.302
- __block_literal_global.304
- __block_literal_global.306
- __block_literal_global.308
- __block_literal_global.322
- __block_literal_global.339
- __block_literal_global.352
- __block_literal_global.354
- __block_literal_global.356
- __block_literal_global.362
- __block_literal_global.364
- __block_literal_global.368
- __block_literal_global.369
- __block_literal_global.370
- __block_literal_global.374
- __block_literal_global.375
- __block_literal_global.382
- __block_literal_global.388
- __block_literal_global.389
- __block_literal_global.390
- __block_literal_global.394
- __block_literal_global.402
- __block_literal_global.404
- __block_literal_global.410
- __block_literal_global.412
- __block_literal_global.417
- __block_literal_global.422
- __block_literal_global.424
- __block_literal_global.427
- __block_literal_global.428
- __block_literal_global.430
- __block_literal_global.434
- __block_literal_global.440
- __block_literal_global.445
- __block_literal_global.448
- __block_literal_global.452
- __block_literal_global.465
- __block_literal_global.466
- __block_literal_global.468
- __block_literal_global.482
- __block_literal_global.483
- __block_literal_global.485
- __block_literal_global.486
- __block_literal_global.497
- __block_literal_global.498
- __block_literal_global.501
- __block_literal_global.502
- __block_literal_global.508
- __block_literal_global.512
- __block_literal_global.522
- __block_literal_global.529
- __block_literal_global.530
- __block_literal_global.541
- __block_literal_global.543
- __block_literal_global.566
- __block_literal_global.573
- __block_literal_global.579
- __block_literal_global.580
- __block_literal_global.584
- __block_literal_global.586
- __block_literal_global.594
- __block_literal_global.604
- __block_literal_global.606
- __block_literal_global.607
- __block_literal_global.614
- __block_literal_global.631
- __block_literal_global.633
- __block_literal_global.637
- __block_literal_global.639
- __block_literal_global.641
- __block_literal_global.643
- __block_literal_global.645
- __block_literal_global.662
- __block_literal_global.663
- __block_literal_global.678
- __block_literal_global.690
- __block_literal_global.693
- __block_literal_global.701
- __block_literal_global.722
- __block_literal_global.723
- __block_literal_global.735
- __block_literal_global.737
- __block_literal_global.742
- __block_literal_global.761
- __block_literal_global.762
- __block_literal_global.765
- __block_literal_global.766
- __block_literal_global.767
- __block_literal_global.768
- __block_literal_global.779
- __block_literal_global.794
- __block_literal_global.799
- __block_literal_global.804
- __block_literal_global.815
- __block_literal_global.857
- __block_literal_global.880
- __block_literal_global.921
- __block_literal_global.928
- __block_literal_global.944
- __block_literal_global.963
- __block_literal_global.967
- __block_literal_global.985
- _insertStatementKey.key.511
- columnDefinitionsWithCount:.HDDeviceKeyValueStorageEntryEntityColumnDefinitions.391
- columnDefinitionsWithCount:.columnDefinitions.407

```
