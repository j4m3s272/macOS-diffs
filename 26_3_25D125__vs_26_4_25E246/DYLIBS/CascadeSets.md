## CascadeSets

> `/System/Library/PrivateFrameworks/CascadeSets.framework/Versions/A/CascadeSets`

```diff

-200.6.0.0.0
-  __TEXT.__text: 0x5d3ec
-  __TEXT.__auth_stubs: 0xb30
+209.15.0.2.0
+  __TEXT.__text: 0x6b780
+  __TEXT.__auth_stubs: 0xb50
   __TEXT.__delay_helper: 0xdc
-  __TEXT.__objc_methlist: 0x486c
+  __TEXT.__objc_methlist: 0x5614
   __TEXT.__const: 0x3c4
-  __TEXT.__gcc_except_tab: 0x1284
-  __TEXT.__cstring: 0x403d
-  __TEXT.__oslogstring: 0x4ba4
-  __TEXT.__dlopen_cstrs: 0x278
-  __TEXT.__swift5_typeref: 0x168
+  __TEXT.__gcc_except_tab: 0x147c
+  __TEXT.__cstring: 0x5417
+  __TEXT.__oslogstring: 0x44b4
+  __TEXT.__dlopen_cstrs: 0x2ec
+  __TEXT.__swift5_typeref: 0x166
   __TEXT.__swift5_fieldmd: 0xd4
   __TEXT.__constg_swiftt: 0x15c
   __TEXT.__swift5_reflstr: 0x40

   __TEXT.__swift_as_ret: 0x20
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_proto: 0x4
-  __TEXT.__unwind_info: 0x16a8
-  __TEXT.__eh_frame: 0x2f8
-  __TEXT.__objc_classname: 0xb20
-  __TEXT.__objc_methname: 0xa3c5
-  __TEXT.__objc_methtype: 0x20b5
-  __TEXT.__objc_stubs: 0x6d80
-  __DATA_CONST.__got: 0x4b8
-  __DATA_CONST.__const: 0x598
-  __DATA_CONST.__objc_classlist: 0x340
+  __TEXT.__unwind_info: 0x1990
+  __TEXT.__eh_frame: 0x308
+  __TEXT.__objc_classname: 0xdd1
+  __TEXT.__objc_methname: 0xc99a
+  __TEXT.__objc_methtype: 0x2708
+  __TEXT.__objc_stubs: 0x83e0
+  __DATA_CONST.__got: 0x528
+  __DATA_CONST.__const: 0x768
+  __DATA_CONST.__objc_classlist: 0x3b8
   __DATA_CONST.__objc_catlist: 0x20
-  __DATA_CONST.__objc_protolist: 0x128
+  __DATA_CONST.__objc_protolist: 0x158
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x24a0
-  __DATA_CONST.__objc_protorefs: 0x48
-  __DATA_CONST.__objc_superrefs: 0x2b0
-  __DATA_CONST.__objc_arraydata: 0x40
-  __AUTH_CONST.__auth_got: 0x5b0
-  __AUTH_CONST.__auth_ptr: 0x48
-  __AUTH_CONST.__const: 0x1610
-  __AUTH_CONST.__cfstring: 0x3480
-  __AUTH_CONST.__objc_const: 0xac08
-  __AUTH_CONST.__objc_intobj: 0x408
+  __DATA_CONST.__objc_selrefs: 0x2ab8
+  __DATA_CONST.__objc_protorefs: 0x58
+  __DATA_CONST.__objc_superrefs: 0x308
+  __DATA_CONST.__objc_arraydata: 0x140
+  __AUTH_CONST.__auth_got: 0x5c0
+  __AUTH_CONST.__auth_ptr: 0x58
+  __AUTH_CONST.__const: 0x1a28
+  __AUTH_CONST.__cfstring: 0x46e0
+  __AUTH_CONST.__objc_const: 0xc2e0
+  __AUTH_CONST.__objc_intobj: 0x4e0
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_floatobj: 0x40
-  __AUTH.__objc_data: 0xd8
-  __DATA.__objc_ivar: 0x4bc
-  __DATA.__data: 0xd4c
-  __DATA.__bss: 0x48
+  __AUTH_CONST.__objc_dictobj: 0x28
+  __AUTH.__objc_data: 0x678
+  __DATA.__objc_ivar: 0x5b4
+  __DATA.__data: 0xf8c
+  __DATA.__bss: 0x70
   __DATA.__common: 0x18
-  __DATA_DIRTY.__objc_data: 0x2110
+  __DATA_DIRTY.__objc_data: 0x2020
   __DATA_DIRTY.__data: 0x98
-  __DATA_DIRTY.__bss: 0xe0
+  __DATA_DIRTY.__bss: 0xd8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/AppSupport.framework/Versions/A/AppSupport

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 48B948F4-D6FE-32D4-9715-7442F098E1C9
-  Functions: 2079
-  Symbols:   4836
+  UUID: 6CED7B79-85C6-3ABA-A1D4-691B2031239D
+  Functions: 2354
+  Symbols:   5541
   CStrings:  0
 
Symbols:
+ +[CCCachedDocumentUtilities _validateItemCacheContent:error:]
+ +[CCCachedDocumentUtilities cacheDescriptorsFromAssociatedSet:error:]
+ +[CCCachedDocumentUtilities cacheRetrieverForAssociatedSet:withUseCase:error:]
+ +[CCCachedDocumentUtilities documentCachePredicateFromAssociatedSetPredicate:error:]
+ +[CCCachedDocumentUtilities documentCacheSetIdentifier]
+ +[CCCachedDocumentUtilities hashFromCacheContent:error:]
+ +[CCCachedDocumentUtilities htmlFromCacheContent:error:]
+ +[CCCachedDocumentUtilities isCacheEnabledAssociatedSet:]
+ +[CCCachedDocumentUtilities isCacheEnabledSourceIdentifier:]
+ +[CCCachedDocumentUtilities isDocumentCacheSet:]
+ +[CCCachedDocumentUtilities itemCacheContentWithText:html:error:]
+ +[CCCachedDocumentUtilities joinDonatedDocumentCacheContents:withAssociatedItemContents:associatedItemMetaContents:associatedSet:outContents:outMetaContents:error:]
+ +[CCCachedDocumentUtilities predicateForAssociatedInstanceUUID:error:]
+ +[CCCachedDocumentUtilities predicateForAssociatedSourceItemIdentifier:error:]
+ +[CCCachedDocumentUtilities predicateForCacheContentHash:error:]
+ +[CCCachedDocumentUtilities retrieveCacheContentWithPredicate:retriever:error:]
+ +[CCCachedDocumentUtilities textFromCacheContent:error:]
+ +[CCCachedDocumentUtilities validateItemCacheContent:error:]
+ +[CCContentProvenanceRecord genSQLCreateStatements]
+ +[CCContentProvenanceRecord recordFromDatabaseValueRow:]
+ +[CCContentProvenanceRecord tableName]
+ +[CCDataResource enumerateSetPartitionsWithIdentifier:descriptors:container:startAfterSet:sorted:error:usingBlock:]
+ +[CCDatabaseConnection connectionToDatabaseAtURL:dataProtectionClass:openMode:busyTimeout:accessAssertion:]
+ +[CCDatabaseItemFieldIndexer descriptorAllowList:allowsSet:]
+ +[CCDatabaseItemFieldIndexer indexerFromConfiguration:forBlobTable:set:]
+ +[CCDatabaseItemFieldIndexer isFieldType:applicableToBlobTable:]
+ +[CCDatabaseItemRetriever itemRetrieverForSet:database:]
+ +[CCDatabaseItemRetriever itemRetrieverForSet:database:setConfiguration:contentIndexer:metaContentIndexer:]
+ +[CCDatabaseWriter beginUpdateForDonationRequest:withDatabase:changeNotifier:error:]
+ +[CCDatabaseWriter beginUpdateForMaintenanceOfSet:withDatabase:changeNotifier:error:]
+ +[CCDatabaseWriter beginUpdateForPreparationOfSet:withDatabase:error:]
+ +[CCDonationServicePriors supportsSecureCoding]
+ +[CCDonationXPCClient errorDomain]
+ +[CCDonationXPCClient interruptionErrorCode]
+ +[CCDonationXPCClient invalidationErrorCode]
+ +[CCItemFieldPredicate predicateWithFieldType:equalsDataValue:error:]
+ +[CCItemFieldPredicate predicateWithFieldType:equalsNumberValue:error:]
+ +[CCItemFieldPredicate predicateWithFieldType:equalsStringValue:error:]
+ +[CCItemFieldPredicate predicateWithFieldType:greaterThanNumberValue:error:]
+ +[CCItemFieldPredicate predicateWithFieldType:greaterThanOrEqualToNumberValue:error:]
+ +[CCItemFieldPredicate predicateWithFieldType:lessThanNumberValue:error:]
+ +[CCItemFieldPredicate predicateWithFieldType:lessThanOrEqualToNumberValue:error:]
+ +[CCItemFieldPredicate predicateWithItemInstanceIdentifier:error:]
+ +[CCItemFieldPredicate predicateWithKeyPrefixedIdentifier:error:]
+ +[CCItemFieldPredicate predicateWithSharedItemIdentifier:error:]
+ +[CCItemFieldPredicate predicateWithSourceItemIdentifier:error:]
+ +[CCItemFieldPredicate supportsSecureCoding]
+ +[CCItemMessage lazilyDecodedContentMessageForItemType:trustedItemMessageData:error:]
+ +[CCItemMessage lazilyDecodedMetaContentMessageForItemType:trustedItemMessageData:error:]
+ +[CCMaintenenaceXPCClient clientWithId:]
+ +[CCMaintenenaceXPCClient errorDomain]
+ +[CCMaintenenaceXPCClient interruptionErrorCode]
+ +[CCMaintenenaceXPCClient invalidationErrorCode]
+ +[CCMetaContentProvenanceRecord genSQLCreateStatements]
+ +[CCMetaContentProvenanceRecord recordFromDatabaseValueRow:]
+ +[CCMetaContentProvenanceRecord tableName]
+ +[CCSQLCommandCriterion criterionWithColumnName:GREATERTHANColumnValue:]
+ +[CCSQLCommandCriterion criterionWithColumnName:sqlOperator:columnValue:]
+ +[CCSQLCommandGenerator _produceSelectClauseWithTableName:columnNames:count:distinct:]
+ +[CCSQLCommandGenerator dropTableIfExistsWithName:]
+ +[CCSQLCommandGenerator selectFromTableWithName:columns:count:distinct:joinTables:criterion:order:limit:offset:ctes:unionSelects:unionAll:]
+ +[CCSet itemIdentifierComponentOfKeyPrefixedIdentifier:error:]
+ +[CCSet keyComponentOfKeyPrefixedIdentifier:error:]
+ +[CCSetChangeXPCClient clientWithId:]
+ +[CCSetChangeXPCClient errorDomain]
+ +[CCSetChangeXPCClient interruptionErrorCode]
+ +[CCSetChangeXPCClient invalidationErrorCode]
+ +[CCSetDonation _defaultXPCClientFactory]
+ +[CCSetDonation _defaultXPCClientFactory].cold.1
+ +[CCSetDonation _deleteSetWithItemType:descriptors:serviceProvider:error:]
+ +[CCSetDonation _fullSetDonationWithItemType:descriptors:options:serviceProvider:error:]
+ +[CCSetDonation _incrementalSetDonationWithItemType:descriptors:options:serviceProvider:error:]
+ +[CCSetDonation _incrementalSetDonationWithItemType:descriptors:version:validity:serviceProvider:error:]
+ +[CCSetDonation _remoteCRDTSetDonationWithItemType:descriptors:serviceProvider:error:]
+ +[CCSetDonation _setDonationWithItemType:descriptors:version:validity:serviceOptions:serviceProvider:error:]
+ +[CCSetDonation deleteSetWithItemType:descriptors:error:]
+ +[CCSetDonation deleteSetWithItemType:error:]
+ +[CCSetDonation donationWithName:itemType:service:serviceOptions:errorCode:priors:]
+ +[CCSetDonation startFullSetDonationWithItemType:descriptors:error:]
+ +[CCSetDonation startFullSetDonationWithItemType:descriptors:options:error:]
+ +[CCSetDonation startFullSetDonationWithItemType:error:]
+ +[CCSetDonation startIncrementalSetDonationWithItemType:descriptors:error:]
+ +[CCSetDonation startIncrementalSetDonationWithItemType:descriptors:options:error:]
+ +[CCSetDonation startIncrementalSetDonationWithItemType:descriptors:version:validity:error:]
+ +[CCSetDonation startIncrementalSetDonationWithItemType:error:]
+ +[CCSetDonation(Deprecations) deleteSetWithItemType:completion:]
+ +[CCSetDonation(Deprecations) deleteSetWithItemType:descriptors:completion:]
+ +[CCSetDonation(Deprecations) fullSetDonationWithItemType:completion:]
+ +[CCSetDonation(Deprecations) fullSetDonationWithItemType:descriptors:completion:]
+ +[CCSetDonation(Deprecations) fullSetDonationWithItemType:descriptors:error:]
+ +[CCSetDonation(Deprecations) fullSetDonationWithItemType:descriptors:options:error:]
+ +[CCSetDonation(Deprecations) fullSetDonationWithItemType:error:]
+ +[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:completion:]
+ +[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:descriptors:completion:]
+ +[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:descriptors:error:]
+ +[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:descriptors:options:error:]
+ +[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:descriptors:version:validity:completion:]
+ +[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:descriptors:version:validity:error:]
+ +[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:error:]
+ +[CCSetDonation(DocumentCache) isCacheEnabledSourceIdentifier:]
+ +[CCSetDonation(DocumentCache) itemCacheContentWithText:html:error:]
+ +[CCSetDonation(ServiceProviderDeprecations) fullSetDonationWithItemType:descriptors:serviceProvider:completion:]
+ +[CCSetDonation(ServiceProviderDeprecations) incrementalSetDonationWithItemType:descriptors:version:validity:serviceProvider:completion:]
+ +[CCSetItemRetriever itemRetrieverForSet:readAccess:]
+ +[CCSetItemRetriever itemRetrieverForSet:useCase:]
+ +[CCSetStoreAdminXPCClient errorDomain]
+ +[CCSetStoreAdminXPCClient interruptionErrorCode]
+ +[CCSetStoreAdminXPCClient invalidationErrorCode]
+ +[CCTypeIdentifierRegistryBase isSourceItemIdentifierFieldType:]
+ +[CCXPCClient errorDomain]
+ +[CCXPCClient interruptionErrorCode]
+ +[CCXPCClient invalidationErrorCode]
+ -[CCContentProvenanceRecord .cxx_destruct]
+ -[CCContentProvenanceRecord contentHash]
+ -[CCContentProvenanceRecord deletedDate]
+ -[CCContentProvenanceRecord deletedRunLength]
+ -[CCContentProvenanceRecord description]
+ -[CCContentProvenanceRecord deviceRowId]
+ -[CCContentProvenanceRecord hash]
+ -[CCContentProvenanceRecord initWithDatabaseValueRow:]
+ -[CCContentProvenanceRecord init]
+ -[CCContentProvenanceRecord isEqual:]
+ -[CCContentProvenanceRecord isEqualToRecord:]
+ -[CCContentProvenanceRecord sequenceNumber]
+ -[CCDataResource protectionClass]
+ -[CCDataResource protectionClass].cold.1
+ -[CCDataResource protectionClass].cold.2
+ -[CCDataResource tombstoneResource:]
+ -[CCDataResourceReadAccess _currentPersonaShouldSkipEnumeratingContainer:]
+ -[CCDataResourceReadAccess _currentPersonaShouldSkipEnumeratingContainer:].cold.1
+ -[CCDataResourceReadAccess _currentPersonaShouldSkipEnumeratingResource:]
+ -[CCDataResourceReadAccess _resourceIsUserWithPotentialDomainOverrides:]
+ -[CCDataResourceReadAccess _shouldSkipEnumeratingResourceForAccessError:]
+ -[CCDataResourceReadAccess enumerateReadableSetsWithIdentifiers:descriptors:resourceOptions:startAfterSet:sorted:error:usingBlock:]
+ -[CCDataResourceReadAccess enumerateReadableSetsWithIdentifiers:descriptors:resourceOptions:startAfterSet:sorted:error:usingBlock:].cold.1
+ -[CCDataResourceWriteAccess _performMaintenanceForSet:withResource:accessAssertion:shouldDefer:]
+ -[CCDataResourceWriteAccess _purgeTombstonedResources:]
+ -[CCDataResourceWriteAccess _purgeTombstonedResources:].cold.1
+ -[CCDataResourceWriteAccess databaseWriterForDonationRequest:outDataResource:error:]
+ -[CCDataResourceWriteAccess initWithAssertionOverride:changeNotifier:]
+ -[CCDatabaseCommandCache .cxx_destruct]
+ -[CCDatabaseCommandCache commandForKey:]
+ -[CCDatabaseCommandCache initWithCapacity:]
+ -[CCDatabaseCommandCache setCommand:forKey:]
+ -[CCDatabaseConnection beginReadTransactionWithError:]
+ -[CCDatabaseConnection beginReadTransactionWithError:].cold.1
+ -[CCDatabaseConnection beginWriteTransactionWithError:]
+ -[CCDatabaseConnection beginWriteTransactionWithError:].cold.1
+ -[CCDatabaseConnection columnNamesOfTable:error:]
+ -[CCDatabaseDeviceMapping localDeviceRowId]
+ -[CCDatabaseItemFieldIndexer .cxx_destruct]
+ -[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]
+ -[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:].cold.1
+ -[CCDatabaseItemFieldIndexer blobPrimaryKeyColumnName]
+ -[CCDatabaseItemFieldIndexer blobTableName]
+ -[CCDatabaseItemFieldIndexer configuredColumnNames]
+ -[CCDatabaseItemFieldIndexer description]
+ -[CCDatabaseItemFieldIndexer enumerateInsertCommandsForItemMessage:withBlobPrimaryKey:error:usingBlock:]
+ -[CCDatabaseItemFieldIndexer enumerateInsertCommandsForItemMessage:withBlobPrimaryKey:error:usingBlock:].cold.1
+ -[CCDatabaseItemFieldIndexer expirationDateFieldType]
+ -[CCDatabaseItemFieldIndexer genSQLCreateStatements]
+ -[CCDatabaseItemFieldIndexer indexedItemFieldCount]
+ -[CCDatabaseItemFieldIndexer initWithIndexedFieldConfiguration:blobTableName:itemType:]
+ -[CCDatabaseItemFieldIndexer isValidPredicate:error:]
+ -[CCDatabaseItemFieldIndexer itemFieldTableName]
+ -[CCDatabaseItemFieldIndexer itemMessageSubclass]
+ -[CCDatabaseItemFieldIndexer stringForItemFieldDataType:]
+ -[CCDatabaseItemRetriever .cxx_destruct]
+ -[CCDatabaseItemRetriever _enumerateContentHashesMatchingPredicate:indexer:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateInstanceHashesMatchingPredicate:indexer:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateItemInstancesMatchingIndexedFieldPredicate:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateItemInstancesWithContentHash:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateItemInstancesWithInstanceHash:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateItemInstancesWithItemIdentifier:itemIdentifierType:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateItemInstancesWithSourceItemIdentifier:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateSharedItemsMatchingIndexedFieldPredicate:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateSharedItemsWithContentHash:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateSharedItemsWithInstanceHash:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateSharedItemsWithItemIdentifier:itemIdentifierType:error:usingBlock:]
+ -[CCDatabaseItemRetriever _enumerateSharedItemsWithSourceItemIdentifier:error:usingBlock:]
+ -[CCDatabaseItemRetriever _errorForUnexpectedRow:fromCommand:]
+ -[CCDatabaseItemRetriever _indexerForPredicate:error:]
+ -[CCDatabaseItemRetriever _obtainDatabaseAccess:]
+ -[CCDatabaseItemRetriever _setDatabase:]
+ -[CCDatabaseItemRetriever _validateAndExtractKeyPrefixedIdentifier:outItemIdentifierType:outItemIdentifier:error:]
+ -[CCDatabaseItemRetriever _validateRow:fromCommmand:outItemInstance:error:]
+ -[CCDatabaseItemRetriever _validateRow:fromCommmand:outSharedItem:error:]
+ -[CCDatabaseItemRetriever enumerateItemInstancesMatchingPredicate:error:usingBlock:]
+ -[CCDatabaseItemRetriever enumerateSharedItemsMatchingPredicate:error:usingBlock:]
+ -[CCDatabaseItemRetriever enumerateSourceItemIdHashesMatchingPredicate:error:usingBlock:]
+ -[CCDatabaseItemRetriever initWithSet:readAccess:]
+ -[CCDatabaseItemRetriever singleItemInstanceMatchingPredicate:error:]
+ -[CCDatabaseItemRetriever singleSharedItemMatchingPredicate:error:]
+ -[CCDatabaseJoinedProvenance contentHash]
+ -[CCDatabaseJoinedProvenance contentSequenceNumber]
+ -[CCDatabaseJoinedProvenance contentState]
+ -[CCDatabaseJoinedProvenance deviceRowId]
+ -[CCDatabaseJoinedProvenance hasContentInformation]
+ -[CCDatabaseJoinedProvenance hasMetaContentInformation]
+ -[CCDatabaseJoinedProvenance initWithContentHash:contentSequenceNumber:contentDeletedRunLength:contentData:sourceItemIdHash:instanceHash:metaContentSequenceNumber:metaContentDeletedRunLength:metaContentData:deviceRowId:]
+ -[CCDatabaseJoinedProvenance instanceHash]
+ -[CCDatabaseJoinedProvenance metaContentSequenceNumber]
+ -[CCDatabaseJoinedProvenance metaContentState]
+ -[CCDatabaseJoinedProvenance sourceItemIdHash]
+ -[CCDatabaseSelectBuilder setCommonTableExpressions:]
+ -[CCDatabaseSelectBuilder setDistinct:]
+ -[CCDatabaseSelectBuilder setJoinTables:]
+ -[CCDatabaseSelectBuilder setUnionWithSelects:unionAll:]
+ -[CCDatabaseSetEnumerator _searchForKey:options:outSet:error:]
+ -[CCDatabaseSetEnumerator allSetsWithItemType:descriptors:options:error:]
+ -[CCDatabaseSetEnumerator allSetsWithItemType:options:error:]
+ -[CCDatabaseSetEnumerator enumerateAllSetsWithIdentifiers:descriptors:options:startAfterSet:error:usingBlock:]
+ -[CCDatabaseSetEnumerator enumerateAllSetsWithIdentifiers:descriptors:options:startAfterSet:error:usingBlock:].cold.1
+ -[CCDatabaseSetEnumerator enumerateAllSetsWithItemType:descriptors:options:error:usingBlock:]
+ -[CCDatabaseSetEnumerator enumerateAllSetsWithItemType:error:usingBlock:]
+ -[CCDatabaseSetEnumerator enumerateAllSetsWithItemType:options:error:usingBlock:]
+ -[CCDatabaseSetEnumerator enumerateAllSetsWithOptions:error:usingBlock:]
+ -[CCDatabaseSetEnumerator setWithKey:error:]
+ -[CCDatabaseSetStateReader _createProvenanceSelectCommandFromDeviceRowIdToClockValues:recordClass:state:columns:]
+ -[CCDatabaseSetStateReader _createProvenanceSelectCommandFromDeviceRowIdToClockValues:recordClass:state:columns:].cold.1
+ -[CCDatabaseSetStateReader _enumerateProvenanceRecordsForStateVector:recordClass:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]
+ -[CCDatabaseSetStateReader _enumerateProvenanceRecordsForStateVector:recordClass:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:].cold.1
+ -[CCDatabaseSetStateReader _resolveSequenceNumberRangesOfDeltaVector:seenStateVectorBuilder:deviceMapping:tableName:]
+ -[CCDatabaseSetStateReader enumerateContentProvenanceRecordsForStateVector:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]
+ -[CCDatabaseSetStateReader enumerateMetaContentProvenanceRecordsForStateVector:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]
+ -[CCDatabaseUpdateTracker .cxx_destruct]
+ -[CCDatabaseUpdateTracker deltaProduced]
+ -[CCDatabaseUpdateTracker initWithSet:]
+ -[CCDatabaseUpdateTracker localInstanceAddedCount]
+ -[CCDatabaseUpdateTracker localInstanceDeltaProduced]
+ -[CCDatabaseUpdateTracker localInstanceRemovedCount]
+ -[CCDatabaseUpdateTracker localInstanceUpdatedCount]
+ -[CCDatabaseUpdateTracker modifiedRowCount]
+ -[CCDatabaseUpdateTracker setLocalInstanceAddedCount:]
+ -[CCDatabaseUpdateTracker setLocalInstanceRemovedCount:]
+ -[CCDatabaseUpdateTracker setLocalInstanceUpdatedCount:]
+ -[CCDatabaseUpdateTracker setModifiedRowCount:]
+ -[CCDatabaseUpdateTracker setSharedItemAddedCount:]
+ -[CCDatabaseUpdateTracker setSharedItemRemovedCount:]
+ -[CCDatabaseUpdateTracker setSharedItemRevisedCount:]
+ -[CCDatabaseUpdateTracker set]
+ -[CCDatabaseUpdateTracker sharedItemAddedCount]
+ -[CCDatabaseUpdateTracker sharedItemRemovedCount]
+ -[CCDatabaseUpdateTracker sharedItemRevisedCount]
+ -[CCDatabaseWriter .cxx_destruct]
+ -[CCDatabaseWriter _ageOfMaintenanceFromPriorRunCount:maintenanceHistory:]
+ -[CCDatabaseWriter _calculateMinimumTombstoneAgeWithMaintenanceHistory:]
+ -[CCDatabaseWriter _countDeviceRecords:withOptions:error:]
+ -[CCDatabaseWriter _deleteDeviceRowId:error:]
+ -[CCDatabaseWriter _deleteExpiredItemInstances:]
+ -[CCDatabaseWriter _deleteExpiredRemoteDeviceState:shouldTombstoneSet:error:]
+ -[CCDatabaseWriter _deleteExpiredRemoteDeviceState:shouldTombstoneSet:error:].cold.1
+ -[CCDatabaseWriter _deleteExpiredRemoteDeviceState:shouldTombstoneSet:error:].cold.2
+ -[CCDatabaseWriter _deleteExpiredRemoteDeviceState:shouldTombstoneSet:error:].cold.3
+ -[CCDatabaseWriter _enumerateLocalInstancesWithError:selectingOnlyUnwritten:usingBlock:]
+ -[CCDatabaseWriter _errorForUnexpectedRow:fromCommand:]
+ -[CCDatabaseWriter _executeCreateTableStatements:error:]
+ -[CCDatabaseWriter _expireAndTombstoneAllContentProvenanceForDeviceRowId:error:]
+ -[CCDatabaseWriter _expireDeviceRowId:error:]
+ -[CCDatabaseWriter _incrementCachedIntegerWithKey:error:]
+ -[CCDatabaseWriter _incrementLocalDeltaGeneration:]
+ -[CCDatabaseWriter _insertContent:contentHash:outExists:error:]
+ -[CCDatabaseWriter _insertContentProvenanceWithDeviceRowId:contentHash:sequenceNumber:error:]
+ -[CCDatabaseWriter _insertDeviceSite:returningRowId:error:]
+ -[CCDatabaseWriter _insertIndexedFieldsForItemMessage:withBlobPrimaryKey:indexer:error:]
+ -[CCDatabaseWriter _insertLocalContentWithProvenance:contentHash:error:]
+ -[CCDatabaseWriter _insertMetaContent:instanceHash:outIsDuplicate:error:]
+ -[CCDatabaseWriter _insertMetaContentProvenanceWithSourceItemIdHash:instanceHash:contentHash:error:]
+ -[CCDatabaseWriter _persistCachedIntegers:]
+ -[CCDatabaseWriter _rebuildIndexedItemFieldTableWithIndexer:error:]
+ -[CCDatabaseWriter _selectContentProvenenceWithContentHash:deviceRowId:outSequenceNumber:error:]
+ -[CCDatabaseWriter _selectDeviceRecords:withOptions:beyondExpirationDate:error:]
+ -[CCDatabaseWriter _selectLatestDeviceRecordWithDeviceUUID:outRecord:error:]
+ -[CCDatabaseWriter _selectLocalDeviceRecord:error:]
+ -[CCDatabaseWriter _selectLocalInstanceCount:error:]
+ -[CCDatabaseWriter _selectLocalSourcePersistedValuesOutVersion:outValidityHash:outRevisionToken:outDonationDate:outFullSetDonationDate:error:]
+ -[CCDatabaseWriter _selectMetaContentWithInstanceHash:outRecord:error:]
+ -[CCDatabaseWriter _selectPersistedValueForKey:outValue:valueClass:error:]
+ -[CCDatabaseWriter _tombstoneContentProvenanceRowsForExpiredDeviceRowId:error:]
+ -[CCDatabaseWriter _tombstoneMetaContentWithSourceItemIdHash:tombstoneContentIfNoLongerPresent:error:]
+ -[CCDatabaseWriter _updateDeviceRowId:deltaGeneration:expirationDate:error:]
+ -[CCDatabaseWriter _updateLocalSourceVersion:localSourceValidityHash:error:]
+ -[CCDatabaseWriter _updateMaintenanceHistory:]
+ -[CCDatabaseWriter _updateMetaContent:tombstoneContent:sourceItemIdHash:instanceHash:contentHash:isDuplicate:error:]
+ -[CCDatabaseWriter _upsertInteger:forKey:error:]
+ -[CCDatabaseWriter _upsertInteger:forKey:skipIfNil:error:]
+ -[CCDatabaseWriter _writeRecordWithKey:stringValue:integerValue:dataValue:onConflictType:error:]
+ -[CCDatabaseWriter commitUpdate:]
+ -[CCDatabaseWriter dealloc]
+ -[CCDatabaseWriter dealloc].cold.1
+ -[CCDatabaseWriter deleteAllLocalInstances:]
+ -[CCDatabaseWriter deleteContentRecordsNoLongerReferencedByAnyProvenanceRecord:]
+ -[CCDatabaseWriter deleteSourceItemIdHash:error:]
+ -[CCDatabaseWriter description]
+ -[CCDatabaseWriter enumerateLocalInstancesMatchingPredicate:error:usingBlock:]
+ -[CCDatabaseWriter enumerateUnwrittenLocalInstancesWithError:usingBlock:]
+ -[CCDatabaseWriter expireRemoteDeviceUUID:error:]
+ -[CCDatabaseWriter initWithSet:database:changeNotifier:request:isPrepared:error:]
+ -[CCDatabaseWriter insertItemWithSourceItemIdHash:instanceHash:contentHash:metaContent:content:isDuplicate:error:]
+ -[CCDatabaseWriter insertRemoteContent:contentHash:sequenceNumber:onDeviceRowId:error:]
+ -[CCDatabaseWriter localDeviceRecord]
+ -[CCDatabaseWriter performMaintenanceWithShouldTombstone:shouldDefer:error:]
+ -[CCDatabaseWriter prepareDatabaseWithLocalDeviceSite:error:]
+ -[CCDatabaseWriter prepareItemFieldIndexes:]
+ -[CCDatabaseWriter priorLocalDonationDate]
+ -[CCDatabaseWriter priorLocalFullSetDonationDate]
+ -[CCDatabaseWriter priorLocalInstanceCount]
+ -[CCDatabaseWriter priorLocalSourceRevisionToken]
+ -[CCDatabaseWriter priorLocalSourceValidityHash]
+ -[CCDatabaseWriter priorLocalSourceVersion]
+ -[CCDatabaseWriter registerRemoteDeviceSite:peerDeviceUUID:isRelayed:hasDeltas:returningRowId:error:]
+ -[CCDatabaseWriter rollbackUpdate:]
+ -[CCDatabaseWriter selectAllDeviceRecords:]
+ -[CCDatabaseWriter selectSourceItemIdHash:outInstanceHash:outContentHash:isDuplicate:error:]
+ -[CCDatabaseWriter selectSourceItemIdHash:outInstanceHash:outContentHash:isDuplicate:error:].cold.1
+ -[CCDatabaseWriter tombstoneContentSequenceNumbersInRange:forRemoteDeviceRowId:error:]
+ -[CCDatabaseWriter updateContent:andMetaContent:sourceItemIdHash:contentHash:instanceHash:isDuplicate:error:]
+ -[CCDatabaseWriter updateLastLocalDonationDate:error:]
+ -[CCDatabaseWriter updateMetaContent:sourceItemIdHash:instanceHash:contentHash:isDuplicate:error:]
+ -[CCDatabaseWriter updateRevisionToken:error:]
+ -[CCDatabaseWriter updatedLocalSourceValidityHash]
+ -[CCDatabaseWriter updatedLocalSourceVersion]
+ -[CCDatabaseWriter(Compaction) _combineAndCompactRowsForDeviceRowId:vectorType:sequenceRange:stateSets:error:]
+ -[CCDatabaseWriter(Compaction) _compactContiguousTombstonesForDeviceRowId:minimumTombstoneAge:shouldDefer:error:]
+ -[CCDatabaseWriter(Compaction) _compactContiguousTombstonesForDeviceRowId:vectorType:minimumTombstoneAge:shouldDefer:error:]
+ -[CCDatabaseWriter(Compaction) _deleteRecordsWithRowIds:vectorType:error:]
+ -[CCDatabaseWriter(Compaction) _deviceRowIdentifiersWithError:]
+ -[CCDatabaseWriter(Compaction) _markTombstoneRowForVectorType:provenanceRowId:sequenceRange:error:]
+ -[CCDatabaseWriter(Compaction) _markTombstoneRowForVectorType:provenanceRowId:sequenceRange:error:].cold.1
+ -[CCDatabaseWriter(Compaction) _processRange:deviceRowId:vectorType:stateSets:error:shouldDefer:]
+ -[CCDatabaseWriter(Compaction) _sortedRecordsForDeviceRowId:vectorType:sequenceRange:error:]
+ -[CCDatabaseWriter(Compaction) _stateSetsForDeviceRowId:vectorType:minimumTombstoneAge:shouldDefer:error:]
+ -[CCDatabaseWriter(Compaction) _updateModifiedRowCount]
+ -[CCDatabaseWriter(Compaction) _updateTombstoneRowsForDeviceRowId:vectorType:recordsToCompact:sequenceRange:stateSets:error:]
+ -[CCDatabaseWriter(Compaction) _updateTombstoneRowsForDeviceRowId:vectorType:recordsToCompact:sequenceRange:stateSets:error:].cold.1
+ -[CCDatabaseWriter(Compaction) _updateTombstoneRowsForDeviceRowId:vectorType:recordsToCompact:sequenceRange:stateSets:error:].cold.2
+ -[CCDatabaseWriter(Compaction) compactContiguousTombstonesWithMinimumTombstoneAge:shouldDefer:error:]
+ -[CCDatabaseWriter(Compaction) compactContiguousTombstonesWithMinimumTombstoneAge:shouldDefer:error:].cold.1
+ -[CCDonationServicePriors .cxx_destruct]
+ -[CCDonationServicePriors donationDate]
+ -[CCDonationServicePriors encodeWithCoder:]
+ -[CCDonationServicePriors fullSetDonationDate]
+ -[CCDonationServicePriors initWithCoder:]
+ -[CCDonationServicePriors initWithVersion:instanceCount:donationDate:fullSetDonationDate:revisionToken:options:]
+ -[CCDonationServicePriors instanceCount]
+ -[CCDonationServicePriors isAwaitingFullSet]
+ -[CCDonationServicePriors options]
+ -[CCDonationServicePriors revisionToken]
+ -[CCDonationServicePriors version]
+ -[CCDonationXPCClient addItemsWithContents:metaContents:cacheContents:reply:]
+ -[CCDonationXPCClient beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:reply:]
+ -[CCDonationXPCClient cancelSetDonation:]
+ -[CCDonationXPCClient endSetDonationWithOptions:revisionToken:reply:]
+ -[CCDonationXPCClient initWithClientId:]
+ -[CCDonationXPCClient remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:reply:]
+ -[CCDonationXPCClient removeItemsMatchingPredicate:reply:]
+ -[CCDonationXPCClient removeSourceItemIdentifier:reply:]
+ -[CCDonationXPCClientFactory makeConnection:]
+ -[CCFullSetDonation registerItem:cacheContent:error:]
+ -[CCIncrementalSetDonation addOrUpdateItem:cacheContent:error:]
+ -[CCIncrementalSetDonation removeItemsMatchingPredicate:error:]
+ -[CCIndexedFieldConfiguration .cxx_destruct]
+ -[CCIndexedFieldConfiguration dataType]
+ -[CCIndexedFieldConfiguration descriptorAllowList]
+ -[CCIndexedFieldConfiguration fieldType]
+ -[CCIndexedFieldConfiguration indexedFieldType]
+ -[CCIndexedFieldConfiguration initWithFieldType:dataType:descriptorAllowList:]
+ -[CCIndexedFieldConfiguration initWithFieldType:dataType:indexedFieldType:descriptorAllowList:]
+ -[CCItemFieldPredicate .cxx_destruct]
+ -[CCItemFieldPredicate copyWithFieldType:]
+ -[CCItemFieldPredicate copyWithZone:]
+ -[CCItemFieldPredicate description]
+ -[CCItemFieldPredicate encodeWithCoder:]
+ -[CCItemFieldPredicate fieldType]
+ -[CCItemFieldPredicate hash]
+ -[CCItemFieldPredicate initWithCoder:]
+ -[CCItemFieldPredicate initWithPredicateType:fieldType:value:operatorType:]
+ -[CCItemFieldPredicate init]
+ -[CCItemFieldPredicate isEqual:]
+ -[CCItemFieldPredicate isEqualToItemFieldPredicate:]
+ -[CCItemFieldPredicate operatorType]
+ -[CCItemFieldPredicate predicateType]
+ -[CCItemFieldPredicate value]
+ -[CCItemInstance initWithSharedIdentifier:instanceIdentifier:content:metaContent:sourceItemIdentifierHash:]
+ -[CCItemInstance sourceItemIdentifierHash]
+ -[CCItemMessage _initWithInnerData:error:]
+ -[CCItemMessage decodeFieldValuesFromData:error:]
+ -[CCItemMessage ensureDecodedWithError:]
+ -[CCItemMessage ensureDecodedWithError:].cold.1
+ -[CCItemMessage initLazyDecodedWithTrustedItemMessageData:error:]
+ -[CCItemMessage initWithItemMessageData:error:]
+ -[CCItemMessage itemMessageData]
+ -[CCMetaContentProvenanceRecord .cxx_destruct]
+ -[CCMetaContentProvenanceRecord contentHash]
+ -[CCMetaContentProvenanceRecord deletedDate]
+ -[CCMetaContentProvenanceRecord deletedRunLength]
+ -[CCMetaContentProvenanceRecord description]
+ -[CCMetaContentProvenanceRecord deviceRowId]
+ -[CCMetaContentProvenanceRecord hash]
+ -[CCMetaContentProvenanceRecord initWithDatabaseValueRow:]
+ -[CCMetaContentProvenanceRecord init]
+ -[CCMetaContentProvenanceRecord instanceHash]
+ -[CCMetaContentProvenanceRecord isEqual:]
+ -[CCMetaContentProvenanceRecord isEqualToRecord:]
+ -[CCMetaContentProvenanceRecord sequenceNumber]
+ -[CCMetaContentProvenanceRecord sourceItemIdHash]
+ -[CCMetaContentProvenanceRecord writtenDate]
+ -[CCMutableSetChange _deduplicateRemovedObjects:withAdded:presentNonAdded:outAll:outAdded:outRemoved:]
+ -[CCMutableSetChange appendAddedDevice:]
+ -[CCMutableSetChange appendAddedLocalInstance:]
+ -[CCMutableSetChange appendPresentNonAddedDevice:]
+ -[CCMutableSetChange appendPresentNonAddedLocalInstance:]
+ -[CCMutableSetChange appendRemovedDevice:]
+ -[CCMutableSetChange appendRemovedLocalInstance:]
+ -[CCMutableSetChange finalizeSetChange]
+ -[CCMutableSetChange hasContentHash:]
+ -[CCMutableSetChange initWithSharedIdentifier:]
+ -[CCMutableSetChange setSharedItem:]
+ -[CCProvenanceCompactionRecord .cxx_destruct]
+ -[CCProvenanceCompactionRecord initWithRowId:]
+ -[CCProvenanceCompactionRecord rowId]
+ -[CCProvenanceStateSets .cxx_destruct]
+ -[CCProvenanceStateSets compactedSequencesLock]
+ -[CCProvenanceStateSets description]
+ -[CCProvenanceStateSets eligibleSequences]
+ -[CCProvenanceStateSets ineligibleSequences]
+ -[CCProvenanceStateSets initWithIneligibleSequences:eligibleSequences:compactedSequences:]
+ -[CCRemoteCRDTSetDonation remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]
+ -[CCSQLCommandCTE .cxx_destruct]
+ -[CCSQLCommandCTE copyWithZone:]
+ -[CCSQLCommandCTE hash]
+ -[CCSQLCommandCTE initWithName:select:]
+ -[CCSQLCommandCTE isEqual:]
+ -[CCSQLCommandCTE name]
+ -[CCSQLCommandCTE select]
+ -[CCSQLCommandJoinTable initWithTable:joinType:joinCriterion:]
+ -[CCSQLCommandJoinTable joinType]
+ -[CCSQLCommandUnion .cxx_destruct]
+ -[CCSQLCommandUnion copyWithZone:]
+ -[CCSQLCommandUnion hash]
+ -[CCSQLCommandUnion initWithSelects:]
+ -[CCSQLCommandUnion isEqual:]
+ -[CCSQLCommandUnion selects]
+ -[CCSQLiteDatabase _executePragma:outError:]
+ -[CCSQLiteDatabase beginReadTransactionWithError:]
+ -[CCSQLiteDatabase beginWriteTransactionWithError:]
+ -[CCSQLiteDatabase busyTimeout]
+ -[CCSQLiteDatabase cacheSpill]
+ -[CCSQLiteDatabase initWithPath:accessPermission:threadingMode:dataProtectionClass:databaseOptions:busyTimeout:cacheSpill:]
+ -[CCSQLiteDatabase initWithPath:accessPermission:threadingMode:dataProtectionClass:databaseOptions:busyTimeout:cacheSpill:].cold.1
+ -[CCSerializedSet itemRetrieverWithUseCase:]
+ -[CCSerializedSetEnumerator _searchForKey:options:outSet:error:]
+ -[CCSerializedSetEnumerator _shouldFilterOutSet:withOptionsFilter:]
+ -[CCSerializedSetEnumerator allSetsWithItemType:descriptors:options:error:]
+ -[CCSerializedSetEnumerator allSetsWithItemType:options:error:]
+ -[CCSerializedSetEnumerator enumerateAllSetsWithItemType:descriptors:options:error:usingBlock:]
+ -[CCSerializedSetEnumerator enumerateAllSetsWithItemType:error:usingBlock:]
+ -[CCSerializedSetEnumerator enumerateAllSetsWithItemType:options:error:usingBlock:]
+ -[CCSerializedSetEnumerator enumerateAllSetsWithOptions:error:usingBlock:]
+ -[CCSerializedSetEnumerator setWithKey:error:]
+ -[CCSerializedSetItemRetriever .cxx_destruct]
+ -[CCSerializedSetItemRetriever enumerateItemInstancesMatchingPredicate:error:usingBlock:]
+ -[CCSerializedSetItemRetriever enumerateSharedItemsMatchingPredicate:error:usingBlock:]
+ -[CCSerializedSetItemRetriever initWithSetMessage:]
+ -[CCSerializedSetItemRetriever singleItemInstanceMatchingPredicate:error:]
+ -[CCSerializedSetItemRetriever singleSharedItemMatchingPredicate:error:]
+ -[CCSet _keyData]
+ -[CCSet identifier]
+ -[CCSet itemRetrieverWithUseCase:]
+ -[CCSet keyPrefixedIdentifierForItemInstance:]
+ -[CCSet keyPrefixedIdentifierForSharedItem:]
+ -[CCSet keyPrefixedSourceItemIdentifierForItemInstance:]
+ -[CCSet key]
+ -[CCSet prefixedInstanceIdentifierAsUUID:]
+ -[CCSet prefixedSharedIdentifierAsUUID:]
+ -[CCSetConfiguration dataProtectionClass]
+ -[CCSetConfiguration indexedFields]
+ -[CCSetConfiguration initWithSetIdentifier:setUUID:resourceDomain:configuredDescriptors:syncPolicy:indexedFields:dataProtectionClass:]
+ -[CCSetDonation _addItem:cacheContent:error:]
+ -[CCSetDonation _finishWithServiceOptions:error:]
+ -[CCSetDonation _priorRevisionTokenOrEmptyDictionary]
+ -[CCSetDonation _priorRevisionTokenOrEmptyDictionary].cold.1
+ -[CCSetDonation _remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]
+ -[CCSetDonation _remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:].cold.1
+ -[CCSetDonation _removeItemsMatchingPredicate:error:]
+ -[CCSetDonation initWithName:itemType:service:serviceOptions:errorCode:priors:flushThreshold:]
+ -[CCSetDonation initWithName:itemType:service:serviceOptions:errorCode:priors:flushThreshold:].cold.1
+ -[CCSetDonation priorRevisionTokenWithKey:]
+ -[CCSetDonation updateRevisionToken:withKey:error:]
+ -[CCSetIntegrityCheck checkRunMarkerCorruptionInDatabase:set:error:]
+ -[CCSetIntegrityCheck checkSequenceGapsAndOverlapsInDatabase:set:error:]
+ -[CCSetIntegrityCheck descriptionForSet:]
+ -[CCSetIntegrityCheck performIntegrityCheckOnSets:error:]
+ -[CCSetIntegrityCheckResult .cxx_destruct]
+ -[CCSetIntegrityCheckResult checksFailed]
+ -[CCSetIntegrityCheckResult checksPerformed]
+ -[CCSetIntegrityCheckResult description]
+ -[CCSetIntegrityCheckResult initWithPassed:checksPerformed:checksFailed:issues:]
+ -[CCSetIntegrityCheckResult issues]
+ -[CCSetIntegrityCheckResult passed]
+ -[CCSetItemRetriever .cxx_destruct]
+ -[CCSetItemRetriever description]
+ -[CCSetItemRetriever enumerateItemInstancesMatchingPredicate:error:usingBlock:]
+ -[CCSetItemRetriever enumerateSharedItemsMatchingPredicate:error:usingBlock:]
+ -[CCSetItemRetriever initWithSet:retriever:]
+ -[CCSetItemRetriever singleItemInstanceMatchingPredicate:error:]
+ -[CCSetItemRetriever singleSharedItemMatchingPredicate:error:]
+ -[CCSetsAccessDaemonDelegate _atomicallyCreateDataResource:withResourceGeneration:]
+ -[CCSetsAccessDaemonDelegate _atomicallyCreateDataResource:withResourceGeneration:].cold.1
+ -[CCSetsAccessDaemonDelegate _atomicallyCreateDataResource:withResourceGeneration:].cold.2
+ -[CCSetsAccessDaemonDelegate _atomicallyCreateDataResource:withResourceGeneration:].cold.3
+ -[CCSetsAccessDaemonDelegate _atomicallyCreateDataResource:withResourceGeneration:].cold.4
+ -[CCSetsAccessDaemonDelegate _atomicallyCreateDataResource:withResourceGeneration:].cold.5
+ -[CCSetsAccessDaemonDelegate _atomicallyCreateDataResource:withResourceGeneration:].cold.6
+ -[CCSetsAccessDaemonDelegate _atomicallyRemoveDataResource:]
+ -[CCSetsAccessDaemonDelegate _atomicallyRemoveDataResource:].cold.1
+ -[CCSetsAccessDaemonDelegate _atomicallyRemoveDataResource:].cold.2
+ -[CCSetsAccessDaemonDelegate _temporaryDirectoryForDataResource:]
+ -[CCXPCClient _connectionTerminationHandlerWithErrorCode:]
+ -[CCXPCClient connectionErrorCode]
+ -[CCXPCClient initWithRemoteObjectInterface:exportedInterface:connection:clientId:useCase:]
+ -[CCXPCClient initWithRemoteObjectInterface:exportedInterface:serviceName:clientId:useCase:]
+ -[CCXPCClient initWithRemoteObjectXPCInterface:exportedXPCInterface:connection:clientId:useCase:]
+ -[CCXPCClient initWithRemoteObjectXPCInterface:exportedXPCInterface:connection:clientId:useCase:].cold.1
+ -[CCXPCClient remoteObjectProxy:errorHandler:]
+ -[CCXPCClient requestBiomeEndpointForAppScopedService:user:reply:].cold.1
+ -[CCXPCClient setConnectionErrorCode:]
+ GCC_except_table13
+ GCC_except_table21
+ GCC_except_table26
+ GCC_except_table32
+ GCC_except_table33
+ GCC_except_table34
+ GCC_except_table38
+ GCC_except_table40
+ GCC_except_table41
+ GCC_except_table48
+ GCC_except_table55
+ GCC_except_table62
+ GCC_except_table65
+ GCC_except_table67
+ GCC_except_table69
+ GCC_except_table72
+ GCC_except_table77
+ OBJC_IVAR_$_CCContentProvenanceRecord._contentHash
+ OBJC_IVAR_$_CCContentProvenanceRecord._deletedDate
+ OBJC_IVAR_$_CCContentProvenanceRecord._deletedRunLength
+ OBJC_IVAR_$_CCContentProvenanceRecord._deviceRowId
+ OBJC_IVAR_$_CCContentProvenanceRecord._sequenceNumber
+ OBJC_IVAR_$_CCDataResourceWriteAccess._changeNotifier
+ OBJC_IVAR_$_CCDatabaseCommandCache._cache
+ OBJC_IVAR_$_CCDatabaseDeviceMapping._localDeviceRowId
+ OBJC_IVAR_$_CCDatabaseItemFieldIndexer._blobPrimaryKeyColumnName
+ OBJC_IVAR_$_CCDatabaseItemFieldIndexer._blobTableName
+ OBJC_IVAR_$_CCDatabaseItemFieldIndexer._cachedInsertCommand
+ OBJC_IVAR_$_CCDatabaseItemFieldIndexer._configuration
+ OBJC_IVAR_$_CCDatabaseItemFieldIndexer._indexedItemFieldCount
+ OBJC_IVAR_$_CCDatabaseItemFieldIndexer._itemFieldTableName
+ OBJC_IVAR_$_CCDatabaseItemFieldIndexer._itemMessageSubclass
+ OBJC_IVAR_$_CCDatabaseItemRetriever._cache
+ OBJC_IVAR_$_CCDatabaseItemRetriever._contentIndexer
+ OBJC_IVAR_$_CCDatabaseItemRetriever._database
+ OBJC_IVAR_$_CCDatabaseItemRetriever._metaContentIndexer
+ OBJC_IVAR_$_CCDatabaseItemRetriever._readAccess
+ OBJC_IVAR_$_CCDatabaseItemRetriever._set
+ OBJC_IVAR_$_CCDatabaseItemRetriever._setConfiguration
+ OBJC_IVAR_$_CCDatabaseJoinedProvenance._contentHash
+ OBJC_IVAR_$_CCDatabaseJoinedProvenance._contentSequenceNumber
+ OBJC_IVAR_$_CCDatabaseJoinedProvenance._contentState
+ OBJC_IVAR_$_CCDatabaseJoinedProvenance._deviceRowId
+ OBJC_IVAR_$_CCDatabaseJoinedProvenance._instanceHash
+ OBJC_IVAR_$_CCDatabaseJoinedProvenance._metaContentSequenceNumber
+ OBJC_IVAR_$_CCDatabaseJoinedProvenance._metaContentState
+ OBJC_IVAR_$_CCDatabaseJoinedProvenance._sourceItemIdHash
+ OBJC_IVAR_$_CCDatabaseSelectBuilder._ctes
+ OBJC_IVAR_$_CCDatabaseSelectBuilder._distinct
+ OBJC_IVAR_$_CCDatabaseSelectBuilder._joinTables
+ OBJC_IVAR_$_CCDatabaseSelectBuilder._unionAll
+ OBJC_IVAR_$_CCDatabaseSelectBuilder._unionSelects
+ OBJC_IVAR_$_CCDatabaseSetEnumerator._setKeyCache
+ OBJC_IVAR_$_CCDatabaseUpdateTracker._localInstanceAddedCount
+ OBJC_IVAR_$_CCDatabaseUpdateTracker._localInstanceRemovedCount
+ OBJC_IVAR_$_CCDatabaseUpdateTracker._localInstanceUpdatedCount
+ OBJC_IVAR_$_CCDatabaseUpdateTracker._modifiedRowCount
+ OBJC_IVAR_$_CCDatabaseUpdateTracker._set
+ OBJC_IVAR_$_CCDatabaseUpdateTracker._sharedItemAddedCount
+ OBJC_IVAR_$_CCDatabaseUpdateTracker._sharedItemRemovedCount
+ OBJC_IVAR_$_CCDatabaseUpdateTracker._sharedItemRevisedCount
+ OBJC_IVAR_$_CCDatabaseWriter._cachedLocalHighestAttestationGeneration
+ OBJC_IVAR_$_CCDatabaseWriter._cachedLocalHighestContentSequenceNumber
+ OBJC_IVAR_$_CCDatabaseWriter._cachedLocalHighestMetaContentSequenceNumber
+ OBJC_IVAR_$_CCDatabaseWriter._changeNotifier
+ OBJC_IVAR_$_CCDatabaseWriter._commandCache
+ OBJC_IVAR_$_CCDatabaseWriter._contentIndexer
+ OBJC_IVAR_$_CCDatabaseWriter._database
+ OBJC_IVAR_$_CCDatabaseWriter._localDeviceRecord
+ OBJC_IVAR_$_CCDatabaseWriter._metaContentIndexer
+ OBJC_IVAR_$_CCDatabaseWriter._priorActiveRemoteDeviceCount
+ OBJC_IVAR_$_CCDatabaseWriter._priorLocalDonationDate
+ OBJC_IVAR_$_CCDatabaseWriter._priorLocalFullSetDonationDate
+ OBJC_IVAR_$_CCDatabaseWriter._priorLocalInstanceCount
+ OBJC_IVAR_$_CCDatabaseWriter._priorLocalSourceRevisionToken
+ OBJC_IVAR_$_CCDatabaseWriter._priorLocalSourceValidityHash
+ OBJC_IVAR_$_CCDatabaseWriter._priorLocalSourceVersion
+ OBJC_IVAR_$_CCDatabaseWriter._requestDescription
+ OBJC_IVAR_$_CCDatabaseWriter._set
+ OBJC_IVAR_$_CCDatabaseWriter._setConfiguration
+ OBJC_IVAR_$_CCDatabaseWriter._startTimeMicros
+ OBJC_IVAR_$_CCDatabaseWriter._tracker
+ OBJC_IVAR_$_CCDatabaseWriter._updatedLocalSourceValidityHash
+ OBJC_IVAR_$_CCDatabaseWriter._updatedLocalSourceVersion
+ OBJC_IVAR_$_CCDonationServicePriors._donationDate
+ OBJC_IVAR_$_CCDonationServicePriors._fullSetDonationDate
+ OBJC_IVAR_$_CCDonationServicePriors._instanceCount
+ OBJC_IVAR_$_CCDonationServicePriors._options
+ OBJC_IVAR_$_CCDonationServicePriors._revisionToken
+ OBJC_IVAR_$_CCDonationServicePriors._version
+ OBJC_IVAR_$_CCIndexedFieldConfiguration._dataType
+ OBJC_IVAR_$_CCIndexedFieldConfiguration._descriptorAllowList
+ OBJC_IVAR_$_CCIndexedFieldConfiguration._fieldType
+ OBJC_IVAR_$_CCIndexedFieldConfiguration._indexedFieldType
+ OBJC_IVAR_$_CCItemFieldPredicate._fieldType
+ OBJC_IVAR_$_CCItemFieldPredicate._operatorType
+ OBJC_IVAR_$_CCItemFieldPredicate._predicateType
+ OBJC_IVAR_$_CCItemFieldPredicate._value
+ OBJC_IVAR_$_CCItemInstance._sourceItemIdentifierHash
+ OBJC_IVAR_$_CCItemMessage._decodeLock
+ OBJC_IVAR_$_CCItemMessage._hasBeenDecoded
+ OBJC_IVAR_$_CCItemMessage._lazyDecodingEnabled
+ OBJC_IVAR_$_CCMetaContentProvenanceRecord._contentHash
+ OBJC_IVAR_$_CCMetaContentProvenanceRecord._deletedDate
+ OBJC_IVAR_$_CCMetaContentProvenanceRecord._deletedRunLength
+ OBJC_IVAR_$_CCMetaContentProvenanceRecord._deviceRowId
+ OBJC_IVAR_$_CCMetaContentProvenanceRecord._instanceHash
+ OBJC_IVAR_$_CCMetaContentProvenanceRecord._sequenceNumber
+ OBJC_IVAR_$_CCMetaContentProvenanceRecord._sourceItemIdHash
+ OBJC_IVAR_$_CCMetaContentProvenanceRecord._writtenDate
+ OBJC_IVAR_$_CCMutableSetChange._addedInstances
+ OBJC_IVAR_$_CCMutableSetChange._presentNonAddedDevices
+ OBJC_IVAR_$_CCMutableSetChange._presentNonAddedInstances
+ OBJC_IVAR_$_CCMutableSetChange._removedInstances
+ OBJC_IVAR_$_CCMutableSetChange._sharedIdentifier
+ OBJC_IVAR_$_CCProvenanceCompactionRecord._rowId
+ OBJC_IVAR_$_CCProvenanceStateSets._compactedSequencesLock
+ OBJC_IVAR_$_CCProvenanceStateSets._eligibleSequences
+ OBJC_IVAR_$_CCProvenanceStateSets._ineligibleSequences
+ OBJC_IVAR_$_CCSQLCommandCTE._name
+ OBJC_IVAR_$_CCSQLCommandCTE._select
+ OBJC_IVAR_$_CCSQLCommandJoinTable._joinType
+ OBJC_IVAR_$_CCSQLCommandUnion._selects
+ OBJC_IVAR_$_CCSQLiteDatabase._busyTimeout
+ OBJC_IVAR_$_CCSQLiteDatabase._cacheSpill
+ OBJC_IVAR_$_CCSerializedSetItemRetriever._setMessage
+ OBJC_IVAR_$_CCSet._key
+ OBJC_IVAR_$_CCSetConfiguration._dataProtectionClass
+ OBJC_IVAR_$_CCSetConfiguration._indexedFields
+ OBJC_IVAR_$_CCSetDonation._cacheContentBuffers
+ OBJC_IVAR_$_CCSetDonation._priorRevisionTokenDictionary
+ OBJC_IVAR_$_CCSetDonation._updatedRevisionTokenDictionary
+ OBJC_IVAR_$_CCSetIntegrityCheckResult._checksFailed
+ OBJC_IVAR_$_CCSetIntegrityCheckResult._checksPerformed
+ OBJC_IVAR_$_CCSetIntegrityCheckResult._issues
+ OBJC_IVAR_$_CCSetIntegrityCheckResult._passed
+ OBJC_IVAR_$_CCSetItemRetriever._retriever
+ OBJC_IVAR_$_CCSetItemRetriever._set
+ OBJC_IVAR_$_CCXPCClient._connectionErrorCode
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.MobileAddressBook
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.MobileSMS
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.Music
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.Passbook
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.email.SearchIndexer
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.homed
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.mobilecal
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.mobilemail
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.mobilenotes
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.mobilesafari
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.mobileslideshow
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.podcasts
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.reminders
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.shortcuts
+ _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.usernotificationsd
+ _BMUseCaseInternalTool
+ _CCAttributedSourcesConfig
+ _CCAttributionFunctionForSet
+ _CCDatabaseColumnCreatedDate
+ _CCDatabaseColumnDeletedDate
+ _CCDatabaseColumnDeletedRunLength
+ _CCDatabaseColumnModifiedDate
+ _CCDatabaseColumnSequenceNumber
+ _CCDatabaseColumnWrittenDate
+ _CCDatabaseIndexContentProvenanceContentHash
+ _CCDatabaseIndexContentProvenanceSequenceNumber
+ _CCDatabaseIndexDeviceOptions
+ _CCDatabaseIndexDeviceUUID
+ _CCDatabaseIndexItemFieldPrefix
+ _CCDatabaseIndexMetaContentProvenanceContentHash
+ _CCDatabaseIndexMetaContentProvenanceInstanceHash
+ _CCDatabaseIndexMetaContentProvenanceSequenceNumber
+ _CCDatabaseIndexMetaContentProvenanceSourceItemIdHash
+ _CCDatabaseIndexMetaContentProvenanceWrittenDate
+ _CCDatabaseTableNameContentField
+ _CCDatabaseTableNameContentProvenance
+ _CCDatabaseTableNameMetaContentField
+ _CCDatabaseTableNameMetaContentProvenance
+ _CCDatabaseWriterCompactionDefaultMinimumMaintenanceRuns
+ _CCDatabaseWriterCompactionDefaultMinimumTombstoneAge
+ _CCDatabaseWriterCompactionErrorDomain
+ _CCDonationServiceOptionsDescription
+ _CCDonationServiceRequestDescription
+ _CCDonationServiceRequestParametersDescription
+ _CCDonationServiceStatusDescription
+ _CCDonationServiceStatusIsActive
+ _CCItemErrorDescription
+ _CCItemFieldColumnNameForType
+ _CCItemFieldPredicateTypeDescription
+ _CCItemInstanceIdentifierHash
+ _CCJSONStringFromRevisionTokenDictionary
+ _CCPersistedKeyValueKeyMaintenanceHistory
+ _CCProvenanceRecordAtomState
+ _CCProvenanceRecordAtomStateFromDeletedRunLength
+ _CCProvenanceRecordClockValueRange
+ _CCProvenanceRecordIsDeletedRun
+ _CCProvenanceRecordPresent
+ _CCProvenanceRecordTombstoned
+ _CCRevisionTokenDictionaryFromJSONString
+ _CCSerializationErrorDescription
+ _CCSetDonationErrorDescription
+ _CCSetDonationErrorDomain
+ _CCSetErrorDescription
+ _CCSetErrorWithDetails
+ _CCSetKeyHash
+ _CCSetKeyPrefixedIdentifierUnpack
+ _CCSetKeyPrefixedItemIdentifierPack
+ _CCSharedItemIdentifierHash
+ _CCSourceItemIdentifierHash
+ _NSStringFromRange
+ _NSUnionRange
+ _OBJC_CLASS_$_CCCachedDocumentUtilities
+ _OBJC_CLASS_$_CCContentProvenanceRecord
+ _OBJC_CLASS_$_CCDatabaseCommandCache
+ _OBJC_CLASS_$_CCDatabaseItemFieldIndexer
+ _OBJC_CLASS_$_CCDatabaseItemRetriever
+ _OBJC_CLASS_$_CCDatabaseUpdateTracker
+ _OBJC_CLASS_$_CCDatabaseWriter
+ _OBJC_CLASS_$_CCDonationServicePriors
+ _OBJC_CLASS_$_CCDonationXPCClient
+ _OBJC_CLASS_$_CCDonationXPCClientFactory
+ _OBJC_CLASS_$_CCIndexedFieldConfiguration
+ _OBJC_CLASS_$_CCItemFieldPredicate
+ _OBJC_CLASS_$_CCMaintenenaceXPCClient
+ _OBJC_CLASS_$_CCMetaContentProvenanceRecord
+ _OBJC_CLASS_$_CCProvenanceCompactionRecord
+ _OBJC_CLASS_$_CCProvenanceStateSets
+ _OBJC_CLASS_$_CCSQLCommandCTE
+ _OBJC_CLASS_$_CCSQLCommandUnion
+ _OBJC_CLASS_$_CCSerializedSetItemRetriever
+ _OBJC_CLASS_$_CCSetChangeXPCClient
+ _OBJC_CLASS_$_CCSetIntegrityCheck
+ _OBJC_CLASS_$_CCSetIntegrityCheckResult
+ _OBJC_CLASS_$_CCSetItemRetriever
+ _OBJC_CLASS_$_NSCache
+ _OBJC_CLASS_$_NSConstantDictionary
+ _OBJC_CLASS_$_NSPropertyListSerialization
+ _OBJC_METACLASS_$_CCCachedDocumentUtilities
+ _OBJC_METACLASS_$_CCContentProvenanceRecord
+ _OBJC_METACLASS_$_CCDatabaseCommandCache
+ _OBJC_METACLASS_$_CCDatabaseItemFieldIndexer
+ _OBJC_METACLASS_$_CCDatabaseItemRetriever
+ _OBJC_METACLASS_$_CCDatabaseUpdateTracker
+ _OBJC_METACLASS_$_CCDatabaseWriter
+ _OBJC_METACLASS_$_CCDonationServicePriors
+ _OBJC_METACLASS_$_CCDonationXPCClient
+ _OBJC_METACLASS_$_CCDonationXPCClientFactory
+ _OBJC_METACLASS_$_CCIndexedFieldConfiguration
+ _OBJC_METACLASS_$_CCItemFieldPredicate
+ _OBJC_METACLASS_$_CCMaintenenaceXPCClient
+ _OBJC_METACLASS_$_CCMetaContentProvenanceRecord
+ _OBJC_METACLASS_$_CCProvenanceCompactionRecord
+ _OBJC_METACLASS_$_CCProvenanceStateSets
+ _OBJC_METACLASS_$_CCSQLCommandCTE
+ _OBJC_METACLASS_$_CCSQLCommandUnion
+ _OBJC_METACLASS_$_CCSerializedSetItemRetriever
+ _OBJC_METACLASS_$_CCSetChangeXPCClient
+ _OBJC_METACLASS_$_CCSetIntegrityCheck
+ _OBJC_METACLASS_$_CCSetIntegrityCheckResult
+ _OBJC_METACLASS_$_CCSetItemRetriever
+ __110-[CCDatabaseWriter(Compaction) _combineAndCompactRowsForDeviceRowId:vectorType:sequenceRange:stateSets:error:]_block_invoke.53
+ __110-[CCDatabaseWriter(Compaction) _combineAndCompactRowsForDeviceRowId:vectorType:sequenceRange:stateSets:error:]_block_invoke.57
+ __111-[CCDatabaseSetStateReader constructStateVectorsFromDatabaseWithDeviceMapping:outContent:outMetaContent:error:]_block_invoke.9
+ __117-[CCDatabaseSetStateReader _resolveSequenceNumberRangesOfDeltaVector:seenStateVectorBuilder:deviceMapping:tableName:]_block_invoke.51
+ __129+[CCDataResource enumerateDataResources:setIdentifier:descriptors:container:includingTombstoned:startAfterSet:sorted:usingBlock:]_block_invoke.41
+ __129+[CCDataResource enumerateDataResources:setIdentifier:descriptors:container:includingTombstoned:startAfterSet:sorted:usingBlock:]_block_invoke.45
+ __129+[CCDataResource enumerateDataResources:setIdentifier:descriptors:container:includingTombstoned:startAfterSet:sorted:usingBlock:]_block_invoke.48
+ __131-[CCDataResourceReadAccess enumerateReadableSetsWithIdentifiers:descriptors:resourceOptions:startAfterSet:sorted:error:usingBlock:]_block_invoke.26
+ __153-[CCDatabaseSetStateReader _enumerateProvenanceRecordsForStateVector:recordClass:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke.14
+ __153-[CCDatabaseSetStateReader _enumerateProvenanceRecordsForStateVector:recordClass:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke.18
+ __153-[CCDatabaseSetStateReader _enumerateProvenanceRecordsForStateVector:recordClass:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke.19
+ __23-[CCSetDonation cancel]_block_invoke.cold.1
+ __46-[CCXPCClient remoteObjectProxy:errorHandler:]_block_invoke.cold.1
+ __47+[CCSerializedSet _serializeSet:useCase:error:]_block_invoke.174
+ __50-[CCSerializedSetChangeEnumerator _nextWithError:]_block_invoke.102
+ __58-[CCXPCClient _connectionTerminationHandlerWithErrorCode:]_block_invoke.cold.1
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.55
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.58
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.62
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.66
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.70
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.74
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.78
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.82
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.86
+ __65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke.90
+ __66-[CCXPCClient requestBiomeEndpointForAppScopedService:user:reply:]_block_invoke.29
+ __72-[CCSetIntegrityCheck checkSequenceGapsAndOverlapsInDatabase:set:error:]_block_invoke.63
+ __72-[CCSetIntegrityCheck checkSequenceGapsAndOverlapsInDatabase:set:error:]_block_invoke.67
+ __72-[CCSetIntegrityCheck checkSequenceGapsAndOverlapsInDatabase:set:error:]_block_invoke.69
+ __74-[CCMaintenanceClient _performNightlyMaintenanceSynchronously:completion:]_block_invoke.24
+ __74-[CCMaintenanceClient _performNightlyMaintenanceSynchronously:completion:]_block_invoke.24.cold.1
+ __74-[CCMaintenanceClient _performNightlyMaintenanceSynchronously:completion:]_block_invoke.24.cold.2
+ __96-[CCDataResourceWriteAccess _performMaintenanceForSet:withResource:accessAssertion:shouldDefer:]_block_invoke.cold.1
+ __97-[CCDatabaseItemRetriever _enumerateItemInstancesMatchingIndexedFieldPredicate:error:usingBlock:]_block_invoke.45
+ __97-[CCDatabaseItemRetriever _enumerateItemInstancesMatchingIndexedFieldPredicate:error:usingBlock:]_block_invoke_2.46
+ __ATTRIBUTE_WORK_TO__UNKNOWN
+ __OBJC_$_CLASS_METHODS_CCCachedDocumentUtilities
+ __OBJC_$_CLASS_METHODS_CCContentProvenanceRecord
+ __OBJC_$_CLASS_METHODS_CCDatabaseItemFieldIndexer
+ __OBJC_$_CLASS_METHODS_CCDatabaseItemRetriever
+ __OBJC_$_CLASS_METHODS_CCDatabaseWriter
+ __OBJC_$_CLASS_METHODS_CCDonationServicePriors
+ __OBJC_$_CLASS_METHODS_CCDonationXPCClient
+ __OBJC_$_CLASS_METHODS_CCItemFieldPredicate
+ __OBJC_$_CLASS_METHODS_CCMaintenenaceXPCClient
+ __OBJC_$_CLASS_METHODS_CCMetaContentProvenanceRecord
+ __OBJC_$_CLASS_METHODS_CCSetChangeXPCClient
+ __OBJC_$_CLASS_METHODS_CCSetDonation(DocumentCache|Deprecations|ServiceProviderDeprecations)
+ __OBJC_$_CLASS_METHODS_CCSetItemRetriever
+ __OBJC_$_CLASS_METHODS_CCXPCClient
+ __OBJC_$_CLASS_PROP_LIST_CCDonationServicePriors
+ __OBJC_$_CLASS_PROP_LIST_CCItemFieldPredicate
+ __OBJC_$_INSTANCE_METHODS_CCContentProvenanceRecord
+ __OBJC_$_INSTANCE_METHODS_CCDatabaseCommandCache
+ __OBJC_$_INSTANCE_METHODS_CCDatabaseItemFieldIndexer
+ __OBJC_$_INSTANCE_METHODS_CCDatabaseItemRetriever
+ __OBJC_$_INSTANCE_METHODS_CCDatabaseUpdateTracker
+ __OBJC_$_INSTANCE_METHODS_CCDatabaseWriter(Compaction)
+ __OBJC_$_INSTANCE_METHODS_CCDonationServicePriors
+ __OBJC_$_INSTANCE_METHODS_CCDonationXPCClient
+ __OBJC_$_INSTANCE_METHODS_CCDonationXPCClientFactory
+ __OBJC_$_INSTANCE_METHODS_CCIndexedFieldConfiguration
+ __OBJC_$_INSTANCE_METHODS_CCItemFieldPredicate
+ __OBJC_$_INSTANCE_METHODS_CCMetaContentProvenanceRecord
+ __OBJC_$_INSTANCE_METHODS_CCProvenanceCompactionRecord
+ __OBJC_$_INSTANCE_METHODS_CCProvenanceStateSets
+ __OBJC_$_INSTANCE_METHODS_CCSQLCommandCTE
+ __OBJC_$_INSTANCE_METHODS_CCSQLCommandUnion
+ __OBJC_$_INSTANCE_METHODS_CCSerializedSetItemRetriever
+ __OBJC_$_INSTANCE_METHODS_CCSetIntegrityCheck
+ __OBJC_$_INSTANCE_METHODS_CCSetIntegrityCheckResult
+ __OBJC_$_INSTANCE_METHODS_CCSetItemRetriever
+ __OBJC_$_INSTANCE_VARIABLES_CCContentProvenanceRecord
+ __OBJC_$_INSTANCE_VARIABLES_CCDatabaseCommandCache
+ __OBJC_$_INSTANCE_VARIABLES_CCDatabaseItemFieldIndexer
+ __OBJC_$_INSTANCE_VARIABLES_CCDatabaseItemRetriever
+ __OBJC_$_INSTANCE_VARIABLES_CCDatabaseUpdateTracker
+ __OBJC_$_INSTANCE_VARIABLES_CCDatabaseWriter
+ __OBJC_$_INSTANCE_VARIABLES_CCDonationServicePriors
+ __OBJC_$_INSTANCE_VARIABLES_CCIndexedFieldConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_CCItemFieldPredicate
+ __OBJC_$_INSTANCE_VARIABLES_CCMetaContentProvenanceRecord
+ __OBJC_$_INSTANCE_VARIABLES_CCProvenanceCompactionRecord
+ __OBJC_$_INSTANCE_VARIABLES_CCProvenanceStateSets
+ __OBJC_$_INSTANCE_VARIABLES_CCSQLCommandCTE
+ __OBJC_$_INSTANCE_VARIABLES_CCSQLCommandUnion
+ __OBJC_$_INSTANCE_VARIABLES_CCSerializedSetItemRetriever
+ __OBJC_$_INSTANCE_VARIABLES_CCSetIntegrityCheckResult
+ __OBJC_$_INSTANCE_VARIABLES_CCSetItemRetriever
+ __OBJC_$_PROP_LIST_CCContentProvenanceRecord
+ __OBJC_$_PROP_LIST_CCDatabaseItemFieldIndexer
+ __OBJC_$_PROP_LIST_CCDatabaseUpdateTracker
+ __OBJC_$_PROP_LIST_CCDatabaseWriter
+ __OBJC_$_PROP_LIST_CCDonationServicePriors
+ __OBJC_$_PROP_LIST_CCIndexedFieldConfiguration
+ __OBJC_$_PROP_LIST_CCItemFieldPredicate
+ __OBJC_$_PROP_LIST_CCItemMetaContent
+ __OBJC_$_PROP_LIST_CCMetaContentProvenanceRecord
+ __OBJC_$_PROP_LIST_CCProvenanceCompactionRecord
+ __OBJC_$_PROP_LIST_CCProvenanceStateSets
+ __OBJC_$_PROP_LIST_CCSQLCommandCTE
+ __OBJC_$_PROP_LIST_CCSQLCommandUnion
+ __OBJC_$_PROP_LIST_CCSetIntegrityCheckResult
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCDatabaseUpdateSummary
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCDonationService
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCDonationServiceProvider
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCItemFieldEnumerable
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCItemMetaContent
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCItemRetriever
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCProvenanceRecord
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CCDatabaseUpdateSummary
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CCDonationService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CCDonationServiceProvider
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CCItemFieldEnumerable
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CCItemMetaContent
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CCItemRetriever
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CCProvenanceRecord
+ __OBJC_$_PROTOCOL_REFS_CCDonationServiceClient
+ __OBJC_$_PROTOCOL_REFS_CCDonationServiceServer
+ __OBJC_$_PROTOCOL_REFS_CCItemContent
+ __OBJC_$_PROTOCOL_REFS_CCItemMetaContent
+ __OBJC_$_PROTOCOL_REFS_CCProvenanceRecord
+ __OBJC_CLASS_PROTOCOLS_$_CCContentProvenanceRecord
+ __OBJC_CLASS_PROTOCOLS_$_CCDatabaseItemRetriever
+ __OBJC_CLASS_PROTOCOLS_$_CCDatabaseUpdateTracker
+ __OBJC_CLASS_PROTOCOLS_$_CCDonationServicePriors
+ __OBJC_CLASS_PROTOCOLS_$_CCDonationXPCClient
+ __OBJC_CLASS_PROTOCOLS_$_CCDonationXPCClientFactory
+ __OBJC_CLASS_PROTOCOLS_$_CCItemFieldPredicate
+ __OBJC_CLASS_PROTOCOLS_$_CCMetaContentProvenanceRecord
+ __OBJC_CLASS_PROTOCOLS_$_CCSQLCommandCTE
+ __OBJC_CLASS_PROTOCOLS_$_CCSQLCommandUnion
+ __OBJC_CLASS_PROTOCOLS_$_CCSerializedSetItemRetriever
+ __OBJC_CLASS_RO_$_CCCachedDocumentUtilities
+ __OBJC_CLASS_RO_$_CCContentProvenanceRecord
+ __OBJC_CLASS_RO_$_CCDatabaseCommandCache
+ __OBJC_CLASS_RO_$_CCDatabaseItemFieldIndexer
+ __OBJC_CLASS_RO_$_CCDatabaseItemRetriever
+ __OBJC_CLASS_RO_$_CCDatabaseUpdateTracker
+ __OBJC_CLASS_RO_$_CCDatabaseWriter
+ __OBJC_CLASS_RO_$_CCDonationServicePriors
+ __OBJC_CLASS_RO_$_CCDonationXPCClient
+ __OBJC_CLASS_RO_$_CCDonationXPCClientFactory
+ __OBJC_CLASS_RO_$_CCIndexedFieldConfiguration
+ __OBJC_CLASS_RO_$_CCItemFieldPredicate
+ __OBJC_CLASS_RO_$_CCMaintenenaceXPCClient
+ __OBJC_CLASS_RO_$_CCMetaContentProvenanceRecord
+ __OBJC_CLASS_RO_$_CCProvenanceCompactionRecord
+ __OBJC_CLASS_RO_$_CCProvenanceStateSets
+ __OBJC_CLASS_RO_$_CCSQLCommandCTE
+ __OBJC_CLASS_RO_$_CCSQLCommandUnion
+ __OBJC_CLASS_RO_$_CCSerializedSetItemRetriever
+ __OBJC_CLASS_RO_$_CCSetChangeXPCClient
+ __OBJC_CLASS_RO_$_CCSetIntegrityCheck
+ __OBJC_CLASS_RO_$_CCSetIntegrityCheckResult
+ __OBJC_CLASS_RO_$_CCSetItemRetriever
+ __OBJC_LABEL_PROTOCOL_$_CCDatabaseUpdateSummary
+ __OBJC_LABEL_PROTOCOL_$_CCDonationService
+ __OBJC_LABEL_PROTOCOL_$_CCDonationServiceClient
+ __OBJC_LABEL_PROTOCOL_$_CCDonationServiceProvider
+ __OBJC_LABEL_PROTOCOL_$_CCDonationServiceServer
+ __OBJC_LABEL_PROTOCOL_$_CCItemContent
+ __OBJC_LABEL_PROTOCOL_$_CCItemFieldEnumerable
+ __OBJC_LABEL_PROTOCOL_$_CCItemMetaContent
+ __OBJC_LABEL_PROTOCOL_$_CCItemRetriever
+ __OBJC_LABEL_PROTOCOL_$_CCProvenanceRecord
+ __OBJC_METACLASS_RO_$_CCCachedDocumentUtilities
+ __OBJC_METACLASS_RO_$_CCContentProvenanceRecord
+ __OBJC_METACLASS_RO_$_CCDatabaseCommandCache
+ __OBJC_METACLASS_RO_$_CCDatabaseItemFieldIndexer
+ __OBJC_METACLASS_RO_$_CCDatabaseItemRetriever
+ __OBJC_METACLASS_RO_$_CCDatabaseUpdateTracker
+ __OBJC_METACLASS_RO_$_CCDatabaseWriter
+ __OBJC_METACLASS_RO_$_CCDonationServicePriors
+ __OBJC_METACLASS_RO_$_CCDonationXPCClient
+ __OBJC_METACLASS_RO_$_CCDonationXPCClientFactory
+ __OBJC_METACLASS_RO_$_CCIndexedFieldConfiguration
+ __OBJC_METACLASS_RO_$_CCItemFieldPredicate
+ __OBJC_METACLASS_RO_$_CCMaintenenaceXPCClient
+ __OBJC_METACLASS_RO_$_CCMetaContentProvenanceRecord
+ __OBJC_METACLASS_RO_$_CCProvenanceCompactionRecord
+ __OBJC_METACLASS_RO_$_CCProvenanceStateSets
+ __OBJC_METACLASS_RO_$_CCSQLCommandCTE
+ __OBJC_METACLASS_RO_$_CCSQLCommandUnion
+ __OBJC_METACLASS_RO_$_CCSerializedSetItemRetriever
+ __OBJC_METACLASS_RO_$_CCSetChangeXPCClient
+ __OBJC_METACLASS_RO_$_CCSetIntegrityCheck
+ __OBJC_METACLASS_RO_$_CCSetIntegrityCheckResult
+ __OBJC_METACLASS_RO_$_CCSetItemRetriever
+ __OBJC_PROTOCOL_$_CCDatabaseUpdateSummary
+ __OBJC_PROTOCOL_$_CCDonationService
+ __OBJC_PROTOCOL_$_CCDonationServiceClient
+ __OBJC_PROTOCOL_$_CCDonationServiceProvider
+ __OBJC_PROTOCOL_$_CCDonationServiceServer
+ __OBJC_PROTOCOL_$_CCItemContent
+ __OBJC_PROTOCOL_$_CCItemFieldEnumerable
+ __OBJC_PROTOCOL_$_CCItemMetaContent
+ __OBJC_PROTOCOL_$_CCItemRetriever
+ __OBJC_PROTOCOL_$_CCProvenanceRecord
+ __OBJC_PROTOCOL_REFERENCE_$_CCDonationServiceClient
+ __OBJC_PROTOCOL_REFERENCE_$_CCDonationServiceServer
+ __OBJC_PROTOCOL_REFERENCE_$_CCItemContent
+ __OBJC_PROTOCOL_REFERENCE_$_CCItemMetaContent
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIjEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
+ __ZNSt3__119__shared_weak_count16__release_sharedB9nqe210106Ev
+ __ZNSt3__120__shared_ptr_emplaceINS_6vectorIjNS_9allocatorIjEEEENS2_IS4_EEE16__on_zero_sharedEv
+ __ZNSt3__120__shared_ptr_emplaceINS_6vectorIjNS_9allocatorIjEEEENS2_IS4_EEE21__on_zero_shared_weakEv
+ __ZNSt3__120__shared_ptr_emplaceINS_6vectorIjNS_9allocatorIjEEEENS2_IS4_EEED0Ev
+ __ZNSt3__120__shared_ptr_emplaceINS_6vectorIjNS_9allocatorIjEEEENS2_IS4_EEED1Ev
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__16vectorIjNS_9allocatorIjEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIjNS_9allocatorIjEEE7reserveEm
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ __ZTINSt3__120__shared_ptr_emplaceINS_6vectorIjNS_9allocatorIjEEEENS2_IS4_EEEE
+ __ZTSNSt3__120__shared_ptr_emplaceINS_6vectorIjNS_9allocatorIjEEEENS2_IS4_EEEE
+ __ZTVNSt3__120__shared_ptr_emplaceINS_6vectorIjNS_9allocatorIjEEEENS2_IS4_EEEE
+ ___102-[CCDatabaseWriter _tombstoneMetaContentWithSourceItemIdHash:tombstoneContentIfNoLongerPresent:error:]_block_invoke
+ ___104-[CCDatabaseItemFieldIndexer enumerateInsertCommandsForItemMessage:withBlobPrimaryKey:error:usingBlock:]_block_invoke
+ ___106+[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:descriptors:version:validity:completion:]_block_invoke
+ ___106-[CCDatabaseWriter(Compaction) _stateSetsForDeviceRowId:vectorType:minimumTombstoneAge:shouldDefer:error:]_block_invoke
+ ___108+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:serviceOptions:serviceProvider:error:]_block_invoke
+ ___109-[CCSetDonation _remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]_block_invoke
+ ___110-[CCDatabaseSetEnumerator enumerateAllSetsWithIdentifiers:descriptors:options:startAfterSet:error:usingBlock:]_block_invoke
+ ___110-[CCDatabaseWriter(Compaction) _combineAndCompactRowsForDeviceRowId:vectorType:sequenceRange:stateSets:error:]_block_invoke
+ ___110-[CCDatabaseWriter(Compaction) _combineAndCompactRowsForDeviceRowId:vectorType:sequenceRange:stateSets:error:]_block_invoke_2
+ ___113+[CCSetDonation(ServiceProviderDeprecations) fullSetDonationWithItemType:descriptors:serviceProvider:completion:]_block_invoke
+ ___113-[CCDatabaseSetStateReader _createProvenanceSelectCommandFromDeviceRowIdToClockValues:recordClass:state:columns:]_block_invoke
+ ___113-[CCDatabaseSetStateReader _createProvenanceSelectCommandFromDeviceRowIdToClockValues:recordClass:state:columns:]_block_invoke_2
+ ___113-[CCDonationXPCClient remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:reply:]_block_invoke
+ ___114-[CCDonationXPCClient beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:reply:]_block_invoke
+ ___115+[CCDataResource enumerateSetPartitionsWithIdentifier:descriptors:container:startAfterSet:sorted:error:usingBlock:]_block_invoke
+ ___117-[CCDatabaseSetStateReader _resolveSequenceNumberRangesOfDeltaVector:seenStateVectorBuilder:deviceMapping:tableName:]_block_invoke
+ ___117-[CCDatabaseSetStateReader _resolveSequenceNumberRangesOfDeltaVector:seenStateVectorBuilder:deviceMapping:tableName:]_block_invoke_2
+ ___124-[CCDatabaseWriter(Compaction) _compactContiguousTombstonesForDeviceRowId:vectorType:minimumTombstoneAge:shouldDefer:error:]_block_invoke
+ ___125-[CCDatabaseWriter(Compaction) _updateTombstoneRowsForDeviceRowId:vectorType:recordsToCompact:sequenceRange:stateSets:error:]_block_invoke
+ ___131-[CCDataResourceReadAccess enumerateReadableSetsWithIdentifiers:descriptors:resourceOptions:startAfterSet:sorted:error:usingBlock:]_block_invoke
+ ___137+[CCSetDonation(ServiceProviderDeprecations) incrementalSetDonationWithItemType:descriptors:version:validity:serviceProvider:completion:]_block_invoke
+ ___147-[CCDatabaseSetStateReader enumerateContentProvenanceRecordsForStateVector:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke
+ ___151-[CCDatabaseSetStateReader enumerateMetaContentProvenanceRecordsForStateVector:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke
+ ___153-[CCDatabaseSetStateReader _enumerateProvenanceRecordsForStateVector:recordClass:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke
+ ___23-[CCSetDonation cancel]_block_invoke
+ ___41+[CCSetDonation _defaultXPCClientFactory]_block_invoke
+ ___41-[CCDonationXPCClient cancelSetDonation:]_block_invoke
+ ___43-[CCDatabaseWriter selectAllDeviceRecords:]_block_invoke
+ ___44-[CCDatabaseWriter deleteAllLocalInstances:]_block_invoke
+ ___46-[CCXPCClient remoteObjectProxy:errorHandler:]_block_invoke
+ ___48-[CCDatabaseWriter _deleteExpiredItemInstances:]_block_invoke
+ ___49-[CCSetDonation _finishWithServiceOptions:error:]_block_invoke
+ ___51-[CCDatabaseWriter _selectLocalDeviceRecord:error:]_block_invoke
+ ___53-[CCSetDonation _removeItemsMatchingPredicate:error:]_block_invoke
+ ___56-[CCDonationXPCClient removeSourceItemIdentifier:reply:]_block_invoke
+ ___58-[CCDonationXPCClient removeItemsMatchingPredicate:reply:]_block_invoke
+ ___58-[CCXPCClient _connectionTerminationHandlerWithErrorCode:]_block_invoke
+ ___59-[CCDatabaseWriter _insertDeviceSite:returningRowId:error:]_block_invoke
+ ___62-[CCDatabaseSetEnumerator _searchForKey:options:outSet:error:]_block_invoke
+ ___63-[CCDatabaseWriter(Compaction) _deviceRowIdentifiersWithError:]_block_invoke
+ ___64+[CCSetDonation(Deprecations) deleteSetWithItemType:completion:]_block_invoke
+ ___64-[CCSerializedSetEnumerator _searchForKey:options:outSet:error:]_block_invoke
+ ___65-[CCDatabaseItemFieldIndexer appendDatabaseValues:fromItemField:]_block_invoke
+ ___67-[CCDatabaseItemRetriever singleSharedItemMatchingPredicate:error:]_block_invoke
+ ___67-[CCDatabaseWriter _rebuildIndexedItemFieldTableWithIndexer:error:]_block_invoke
+ ___68-[CCSetIntegrityCheck checkRunMarkerCorruptionInDatabase:set:error:]_block_invoke
+ ___69-[CCDatabaseItemRetriever singleItemInstanceMatchingPredicate:error:]_block_invoke
+ ___69-[CCDonationXPCClient endSetDonationWithOptions:revisionToken:reply:]_block_invoke
+ ___70+[CCSetDonation(Deprecations) fullSetDonationWithItemType:completion:]_block_invoke
+ ___71-[CCDatabaseWriter _selectMetaContentWithInstanceHash:outRecord:error:]_block_invoke
+ ___72+[CCDatabaseItemFieldIndexer indexerFromConfiguration:forBlobTable:set:]_block_invoke
+ ___72-[CCSetIntegrityCheck checkSequenceGapsAndOverlapsInDatabase:set:error:]_block_invoke
+ ___73-[CCDatabaseSetEnumerator allSetsWithItemType:descriptors:options:error:]_block_invoke
+ ___75-[CCSerializedSetEnumerator allSetsWithItemType:descriptors:options:error:]_block_invoke
+ ___76+[CCSetDonation(Deprecations) deleteSetWithItemType:descriptors:completion:]_block_invoke
+ ___76-[CCDatabaseWriter _selectLatestDeviceRecordWithDeviceUUID:outRecord:error:]_block_invoke
+ ___77+[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:completion:]_block_invoke
+ ___77-[CCDonationXPCClient addItemsWithContents:metaContents:cacheContents:reply:]_block_invoke
+ ___78-[CCDatabaseWriter enumerateLocalInstancesMatchingPredicate:error:usingBlock:]_block_invoke
+ ___80-[CCDatabaseWriter _selectDeviceRecords:withOptions:beyondExpirationDate:error:]_block_invoke
+ ___81-[CCDatabaseItemRetriever _enumerateSharedItemsWithContentHash:error:usingBlock:]_block_invoke
+ ___82+[CCSetDonation(Deprecations) fullSetDonationWithItemType:descriptors:completion:]_block_invoke
+ ___82-[CCDatabaseItemRetriever _enumerateSharedItemsWithInstanceHash:error:usingBlock:]_block_invoke
+ ___83-[CCDatabaseItemRetriever _enumerateItemInstancesWithContentHash:error:usingBlock:]_block_invoke
+ ___84-[CCDatabaseItemRetriever _enumerateItemInstancesWithInstanceHash:error:usingBlock:]_block_invoke
+ ___88-[CCDatabaseWriter _insertIndexedFieldsForItemMessage:withBlobPrimaryKey:indexer:error:]_block_invoke
+ ___89+[CCSetDonation(Deprecations) incrementalSetDonationWithItemType:descriptors:completion:]_block_invoke
+ ___89-[CCDatabaseItemRetriever enumerateSourceItemIdHashesMatchingPredicate:error:usingBlock:]_block_invoke
+ ___90-[CCDatabaseItemRetriever _enumerateSharedItemsWithSourceItemIdentifier:error:usingBlock:]_block_invoke
+ ___92-[CCDatabaseItemRetriever _enumerateItemInstancesWithSourceItemIdentifier:error:usingBlock:]_block_invoke
+ ___92-[CCDatabaseWriter selectSourceItemIdHash:outInstanceHash:outContentHash:isDuplicate:error:]_block_invoke
+ ___92-[CCDatabaseWriter(Compaction) _sortedRecordsForDeviceRowId:vectorType:sequenceRange:error:]_block_invoke
+ ___93-[CCDatabaseItemRetriever _enumerateContentHashesMatchingPredicate:indexer:error:usingBlock:]_block_invoke
+ ___93-[CCDatabaseSetEnumerator enumerateAllSetsWithItemType:descriptors:options:error:usingBlock:]_block_invoke
+ ___94-[CCDatabaseItemRetriever _enumerateInstanceHashesMatchingPredicate:indexer:error:usingBlock:]_block_invoke
+ ___95-[CCDatabaseItemRetriever _enumerateSharedItemsMatchingIndexedFieldPredicate:error:usingBlock:]_block_invoke
+ ___95-[CCDatabaseItemRetriever _enumerateSharedItemsMatchingIndexedFieldPredicate:error:usingBlock:]_block_invoke_2
+ ___95-[CCSerializedSetEnumerator enumerateAllSetsWithItemType:descriptors:options:error:usingBlock:]_block_invoke
+ ___96-[CCDataResourceWriteAccess _performMaintenanceForSet:withResource:accessAssertion:shouldDefer:]_block_invoke
+ ___97-[CCDatabaseItemRetriever _enumerateItemInstancesMatchingIndexedFieldPredicate:error:usingBlock:]_block_invoke
+ ___97-[CCDatabaseItemRetriever _enumerateItemInstancesMatchingIndexedFieldPredicate:error:usingBlock:]_block_invoke_2
+ ___block_descriptor_32_e20_v20?0C8"NSError"12l
+ ___block_descriptor_32_e38_16?0"CCProvenanceCompactionRecord"8l
+ ___block_descriptor_32_e69_q24?0"CCIndexedFieldConfiguration"8"CCIndexedFieldConfiguration"16l
+ ___block_descriptor_40_e8_32bs_e23_v32?0"NSData"8Q16^B24l
+ ___block_descriptor_40_e8_32bs_e25_v32?0"NSString"8Q16^B24l
+ ___block_descriptor_40_e8_32bs_e42_v24?0"NSObject<CCProvenanceRecord>"8^B16l
+ ___block_descriptor_40_e8_32bs_e8_v12?0B8l
+ ___block_descriptor_40_e8_32bs_e8_v12?0I8l
+ ___block_descriptor_40_e8_32bs_e8_v12?0f8l
+ ___block_descriptor_40_e8_32bs_e8_v12?0i8l
+ ___block_descriptor_40_e8_32bs_e8_v16?0Q8l
+ ___block_descriptor_40_e8_32bs_e8_v16?0d8l
+ ___block_descriptor_40_e8_32bs_e8_v16?0q8l
+ ___block_descriptor_40_e8_32r_e24_v32?0{_NSRange=QQ}8^B24l
+ ___block_descriptor_40_e8_32r_e27_v16?0"NSMutableIndexSet"8l
+ ___block_descriptor_40_e8_32r_e39_v24?0"CCContentProvenanceRecord"8^B16l
+ ___block_descriptor_40_e8_32r_e43_v24?0"CCMetaContentProvenanceRecord"8^B16l
+ ___block_descriptor_40_e8_32s_e24_v32?0{_NSRange=QQ}8^B24l
+ ___block_descriptor_40_e8_32s_e35_v16?0"NSObject<CCDatabaseValue>"8l
+ ___block_descriptor_40_e8_32s_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
+ ___block_descriptor_40_e8_32s_e59_"CCSQLCommandCriterion"28?0"NSNumber"8"NSIndexSet"16C24l
+ ___block_descriptor_41_e8_32s_e24_v32?0{_NSRange=QQ}8^B24l
+ ___block_descriptor_41_e8_32s_e44_v32?0"NSNumber"8"NSMutableIndexSet"16^B24l
+ ___block_descriptor_48_e8_32bs40r_e22_v24?0"NSNumber"8^B16l
+ ___block_descriptor_48_e8_32bs40r_e26_v24?0"CCSharedItem"8^B16l
+ ___block_descriptor_48_e8_32bs40r_e28_v24?0"CCItemInstance"8^B16l
+ ___block_descriptor_48_e8_32r40r_e20_v20?0C8"NSError"12l
+ ___block_descriptor_48_e8_32s40r_e15_v16?0"CCSet"8l
+ ___block_descriptor_48_e8_32s40r_e26_B16?0"CCDatabaseInsert"8l
+ ___block_descriptor_48_e8_32w_e5_v8?0l
+ ___block_descriptor_49_e8_32s40bs_e42_v24?0"NSObject<CCProvenanceRecord>"8^B16l
+ ___block_descriptor_50_e8_32bs_e5_v8?0l
+ ___block_descriptor_56_e8_32bs40r48r_e19_v24?0"CCSet"8^B16l
+ ___block_descriptor_56_e8_32r_e27_v16?0"NSMutableIndexSet"8l
+ ___block_descriptor_56_e8_32s40r48r_e18_B16?0"NSNumber"8l
+ ___block_descriptor_56_e8_32s40r48r_e26_v24?0"CCSharedItem"8^B16l
+ ___block_descriptor_56_e8_32s40r48r_e28_v24?0"CCItemInstance"8^B16l
+ ___block_descriptor_56_e8_32s40s48bs_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
+ ___block_descriptor_56_e8_32s40s48r_e15_v16?0"CCSet"8l
+ ___block_descriptor_56_e8_32s40s48r_e21_v16?0"CCItemField"8l
+ ___block_descriptor_56_e8_32s40s48r_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
+ ___block_descriptor_56_e8_32s40s48s_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
+ ___block_descriptor_58_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48s56s_e24_v32?0{_NSRange=QQ}8^B24l
+ ___block_descriptor_64_e8_32s40s48s56s_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
+ ___block_descriptor_66_e8_32s40s48bs_e5_v8?0l
+ ___block_descriptor_68_e8_32s40s48r56r_e48_v28?0C8"NSError"12"CCDonationServicePriors"20l
+ ___block_descriptor_72_e8_32s40bs48r56r64r_e22_v24?0"NSNumber"8^B16l
+ ___block_descriptor_72_e8_32s40s48bs56r64r_e28_v24?0"CCDataResource"8^B16l
+ ___block_descriptor_72_e8_32s40s48r56r64r_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
+ ___block_descriptor_72_e8_32s40s48s56s64s_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
+ ___block_descriptor_74_e8_32s40s48bs_e5_v8?0l
+ ___block_descriptor_81_e8_32s40s48s56bs64r72r_e24_v32?0{_NSRange=QQ}8^B24l
+ ___block_descriptor_82_e8_32s40s48s56bs_e5_v8?0l
+ ___block_descriptor_88_e8_32s40s48r56r64r72r80r_e38_v16?0"NSObject<CCDatabaseValueRow>"8l
+ ___block_descriptor_96_e8_32s40s48s56s64bs72r80r88r_e5_v8?0l
+ ___block_descriptor_96_e8_32s40s48s56s64s72bs80r_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
+ ___copy_helper_block_e8_32s40s48b
+ ___copy_helper_block_e8_32s40s48b56r64r
+ ___copy_helper_block_e8_32s40s48r56r64r
+ ___copy_helper_block_e8_32s40s48r56r64r72r80r
+ ___copy_helper_block_e8_32s40s48s56b
+ ___copy_helper_block_e8_32s40s48s56b64r72r
+ ___copy_helper_block_e8_32s40s48s56s64b72r80r88r
+ ___copy_helper_block_e8_32s40s48s56s64s
+ ___copy_helper_block_e8_32s40s48s56s64s72b80r
+ ___destroy_helper_block_e8_32s40s48r56r64r72r80r
+ ___destroy_helper_block_e8_32s40s48s56r64r
+ ___destroy_helper_block_e8_32s40s48s56s64r72r
+ ___destroy_helper_block_e8_32s40s48s56s64s
+ ___destroy_helper_block_e8_32s40s48s56s64s72r80r88r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80r
+ ___getCCAppIntentsIndexedEntityMetaContentClass_block_invoke
+ ___getCCCachedDocumentContentClass_block_invoke
+ ___getCCCachedDocumentMetaContentClass_block_invoke
+ __block_literal_global.251
+ __block_literal_global.85
+ __getCCAppIntentsIndexedEntityMetaContentClass_block_invoke.cold.1
+ __getCCCachedDocumentContentClass_block_invoke.cold.1
+ __getCCCachedDocumentMetaContentClass_block_invoke.cold.1
+ __os_feature_enabled_impl
+ __os_log_default
+ __sqlite3_maintain_load_factor
+ __sqlite_trace_callback
+ _defaultXPCClientFactory.onceToken
+ _defaultXPCClientFactory.sharedFactory
+ _getCCCachedDocumentContentClass
+ _kCFNull
+ _objc_msgSend$_addItem:cacheContent:error:
+ _objc_msgSend$_ageOfMaintenanceFromPriorRunCount:maintenanceHistory:
+ _objc_msgSend$_atomicallyCreateDataResource:withResourceGeneration:
+ _objc_msgSend$_atomicallyRemoveDataResource:
+ _objc_msgSend$_calculateMinimumTombstoneAgeWithMaintenanceHistory:
+ _objc_msgSend$_combineAndCompactRowsForDeviceRowId:vectorType:sequenceRange:stateSets:error:
+ _objc_msgSend$_compactContiguousTombstonesForDeviceRowId:minimumTombstoneAge:shouldDefer:error:
+ _objc_msgSend$_compactContiguousTombstonesForDeviceRowId:vectorType:minimumTombstoneAge:shouldDefer:error:
+ _objc_msgSend$_connectionTerminationHandlerWithErrorCode:
+ _objc_msgSend$_countDeviceRecords:withOptions:error:
+ _objc_msgSend$_createProvenanceSelectCommandFromDeviceRowIdToClockValues:recordClass:state:columns:
+ _objc_msgSend$_currentPersonaShouldSkipEnumeratingContainer:
+ _objc_msgSend$_currentPersonaShouldSkipEnumeratingResource:
+ _objc_msgSend$_deduplicateRemovedObjects:withAdded:presentNonAdded:outAll:outAdded:outRemoved:
+ _objc_msgSend$_defaultXPCClientFactory
+ _objc_msgSend$_deleteDeviceRowId:error:
+ _objc_msgSend$_deleteExpiredItemInstances:
+ _objc_msgSend$_deleteExpiredRemoteDeviceState:shouldTombstoneSet:error:
+ _objc_msgSend$_deleteRecordsWithRowIds:vectorType:error:
+ _objc_msgSend$_deleteSetWithItemType:descriptors:serviceProvider:error:
+ _objc_msgSend$_deviceRowIdentifiersWithError:
+ _objc_msgSend$_enumerateContentHashesMatchingPredicate:indexer:error:usingBlock:
+ _objc_msgSend$_enumerateInstanceHashesMatchingPredicate:indexer:error:usingBlock:
+ _objc_msgSend$_enumerateItemInstancesMatchingIndexedFieldPredicate:error:usingBlock:
+ _objc_msgSend$_enumerateItemInstancesWithContentHash:error:usingBlock:
+ _objc_msgSend$_enumerateItemInstancesWithInstanceHash:error:usingBlock:
+ _objc_msgSend$_enumerateItemInstancesWithItemIdentifier:itemIdentifierType:error:usingBlock:
+ _objc_msgSend$_enumerateItemInstancesWithSourceItemIdentifier:error:usingBlock:
+ _objc_msgSend$_enumerateLocalInstancesWithError:selectingOnlyUnwritten:usingBlock:
+ _objc_msgSend$_enumerateProvenanceRecordsForStateVector:recordClass:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:
+ _objc_msgSend$_enumerateSharedItemsMatchingIndexedFieldPredicate:error:usingBlock:
+ _objc_msgSend$_enumerateSharedItemsWithContentHash:error:usingBlock:
+ _objc_msgSend$_enumerateSharedItemsWithInstanceHash:error:usingBlock:
+ _objc_msgSend$_enumerateSharedItemsWithItemIdentifier:itemIdentifierType:error:usingBlock:
+ _objc_msgSend$_enumerateSharedItemsWithSourceItemIdentifier:error:usingBlock:
+ _objc_msgSend$_errorForUnexpectedRow:fromCommand:
+ _objc_msgSend$_executeCreateTableStatements:error:
+ _objc_msgSend$_executePragma:outError:
+ _objc_msgSend$_expireAndTombstoneAllContentProvenanceForDeviceRowId:error:
+ _objc_msgSend$_expireDeviceRowId:error:
+ _objc_msgSend$_finishWithServiceOptions:error:
+ _objc_msgSend$_fullSetDonationWithItemType:descriptors:options:serviceProvider:error:
+ _objc_msgSend$_incrementCachedIntegerWithKey:error:
+ _objc_msgSend$_incrementLocalDeltaGeneration:
+ _objc_msgSend$_incrementalSetDonationWithItemType:descriptors:options:serviceProvider:error:
+ _objc_msgSend$_incrementalSetDonationWithItemType:descriptors:version:validity:serviceProvider:error:
+ _objc_msgSend$_indexerForPredicate:error:
+ _objc_msgSend$_initWithInnerData:error:
+ _objc_msgSend$_insertContent:contentHash:outExists:error:
+ _objc_msgSend$_insertContentProvenanceWithDeviceRowId:contentHash:sequenceNumber:error:
+ _objc_msgSend$_insertDeviceSite:returningRowId:error:
+ _objc_msgSend$_insertIndexedFieldsForItemMessage:withBlobPrimaryKey:indexer:error:
+ _objc_msgSend$_insertLocalContentWithProvenance:contentHash:error:
+ _objc_msgSend$_insertMetaContent:instanceHash:outIsDuplicate:error:
+ _objc_msgSend$_insertMetaContentProvenanceWithSourceItemIdHash:instanceHash:contentHash:error:
+ _objc_msgSend$_keyData
+ _objc_msgSend$_markTombstoneRowForVectorType:provenanceRowId:sequenceRange:error:
+ _objc_msgSend$_pas_mappedArrayWithTransform:
+ _objc_msgSend$_performMaintenanceForSet:withResource:accessAssertion:shouldDefer:
+ _objc_msgSend$_persistCachedIntegers:
+ _objc_msgSend$_priorRevisionTokenOrEmptyDictionary
+ _objc_msgSend$_processRange:deviceRowId:vectorType:stateSets:error:shouldDefer:
+ _objc_msgSend$_produceSelectClauseWithTableName:columnNames:count:distinct:
+ _objc_msgSend$_purgeTombstonedResources:
+ _objc_msgSend$_rebuildIndexedItemFieldTableWithIndexer:error:
+ _objc_msgSend$_remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:
+ _objc_msgSend$_removeItemsMatchingPredicate:error:
+ _objc_msgSend$_resolveSequenceNumberRangesOfDeltaVector:seenStateVectorBuilder:deviceMapping:tableName:
+ _objc_msgSend$_resourceIsUserWithPotentialDomainOverrides:
+ _objc_msgSend$_searchForKey:options:outSet:error:
+ _objc_msgSend$_selectContentProvenenceWithContentHash:deviceRowId:outSequenceNumber:error:
+ _objc_msgSend$_selectDeviceRecords:withOptions:beyondExpirationDate:error:
+ _objc_msgSend$_selectLatestDeviceRecordWithDeviceUUID:outRecord:error:
+ _objc_msgSend$_selectLocalDeviceRecord:error:
+ _objc_msgSend$_selectLocalInstanceCount:error:
+ _objc_msgSend$_selectLocalSourcePersistedValuesOutVersion:outValidityHash:outRevisionToken:outDonationDate:outFullSetDonationDate:error:
+ _objc_msgSend$_selectMetaContentWithInstanceHash:outRecord:error:
+ _objc_msgSend$_selectPersistedValueForKey:outValue:valueClass:error:
+ _objc_msgSend$_setDatabase:
+ _objc_msgSend$_setDonationWithItemType:descriptors:version:validity:serviceOptions:serviceProvider:error:
+ _objc_msgSend$_shouldFilterOutSet:withOptionsFilter:
+ _objc_msgSend$_shouldSkipEnumeratingResourceForAccessError:
+ _objc_msgSend$_sortedRecordsForDeviceRowId:vectorType:sequenceRange:error:
+ _objc_msgSend$_stateSetsForDeviceRowId:vectorType:minimumTombstoneAge:shouldDefer:error:
+ _objc_msgSend$_temporaryDirectoryForDataResource:
+ _objc_msgSend$_tombstoneContentProvenanceRowsForExpiredDeviceRowId:error:
+ _objc_msgSend$_tombstoneMetaContentWithSourceItemIdHash:tombstoneContentIfNoLongerPresent:error:
+ _objc_msgSend$_updateDeviceRowId:deltaGeneration:expirationDate:error:
+ _objc_msgSend$_updateLocalSourceVersion:localSourceValidityHash:error:
+ _objc_msgSend$_updateMaintenanceHistory:
+ _objc_msgSend$_updateMetaContent:tombstoneContent:sourceItemIdHash:instanceHash:contentHash:isDuplicate:error:
+ _objc_msgSend$_updateModifiedRowCount
+ _objc_msgSend$_updateTombstoneRowsForDeviceRowId:vectorType:recordsToCompact:sequenceRange:stateSets:error:
+ _objc_msgSend$_upsertInteger:forKey:error:
+ _objc_msgSend$_upsertInteger:forKey:skipIfNil:error:
+ _objc_msgSend$_validateAndExtractKeyPrefixedIdentifier:outItemIdentifierType:outItemIdentifier:error:
+ _objc_msgSend$_validateItemCacheContent:error:
+ _objc_msgSend$_validateRow:fromCommmand:outItemInstance:error:
+ _objc_msgSend$_validateRow:fromCommmand:outSharedItem:error:
+ _objc_msgSend$_writeRecordWithKey:stringValue:integerValue:dataValue:onConflictType:error:
+ _objc_msgSend$accessAssertion
+ _objc_msgSend$addItemsWithContents:metaContents:cacheContents:reply:
+ _objc_msgSend$allSetsWithItemType:descriptors:options:error:
+ _objc_msgSend$allSetsWithItemType:options:error:
+ _objc_msgSend$allowsAccessToAllSetsWithMode:
+ _objc_msgSend$appendAddedDevice:
+ _objc_msgSend$appendAddedLocalInstance:
+ _objc_msgSend$appendDatabaseValues:fromItemField:
+ _objc_msgSend$appendFormat:
+ _objc_msgSend$appendPresentNonAddedDevice:
+ _objc_msgSend$appendPresentNonAddedLocalInstance:
+ _objc_msgSend$appendRemovedDevice:
+ _objc_msgSend$appendRemovedLocalInstance:
+ _objc_msgSend$arrayByAddingObject:
+ _objc_msgSend$arrayByAddingObjectsFromArray:
+ _objc_msgSend$beginReadTransactionWithError:
+ _objc_msgSend$beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:reply:
+ _objc_msgSend$beginUpdateForDonationRequest:withDatabase:changeNotifier:error:
+ _objc_msgSend$beginUpdateForMaintenanceOfSet:withDatabase:changeNotifier:error:
+ _objc_msgSend$beginUpdateForPreparationOfSet:withDatabase:error:
+ _objc_msgSend$beginWriteTransactionWithError:
+ _objc_msgSend$blobTableName
+ _objc_msgSend$bytesValueNoCopy
+ _objc_msgSend$cacheDescriptorsFromAssociatedSet:error:
+ _objc_msgSend$cancelSetDonation:
+ _objc_msgSend$checkRunMarkerCorruptionInDatabase:set:error:
+ _objc_msgSend$checkSequenceGapsAndOverlapsInDatabase:set:error:
+ _objc_msgSend$clientWithId:
+ _objc_msgSend$columnNamesOfTable:error:
+ _objc_msgSend$commandForKey:
+ _objc_msgSend$commitUpdate:
+ _objc_msgSend$compactContiguousTombstonesWithMinimumTombstoneAge:shouldDefer:error:
+ _objc_msgSend$compactedSequencesLock
+ _objc_msgSend$configuredColumnNames
+ _objc_msgSend$conformsToProtocol:
+ _objc_msgSend$connectionErrorCode
+ _objc_msgSend$connectionToDatabaseAtURL:dataProtectionClass:openMode:busyTimeout:accessAssertion:
+ _objc_msgSend$containsIndex:
+ _objc_msgSend$copyWithFieldType:
+ _objc_msgSend$criterionWithColumnName:GREATERTHANColumnValue:
+ _objc_msgSend$criterionWithColumnName:INColumnValues:
+ _objc_msgSend$criterionWithColumnName:sqlOperator:columnValue:
+ _objc_msgSend$dataProtectionClass
+ _objc_msgSend$dataWithJSONObject:options:error:
+ _objc_msgSend$dataWithPropertyList:format:options:error:
+ _objc_msgSend$decodeFieldValuesFromData:error:
+ _objc_msgSend$deleteContentRecordsNoLongerReferencedByAnyProvenanceRecord:
+ _objc_msgSend$deleteSetWithItemType:descriptors:error:
+ _objc_msgSend$deleteSetWithItemType:error:
+ _objc_msgSend$deleteSourceItemIdHash:error:
+ _objc_msgSend$deletedDate
+ _objc_msgSend$deletedRunLength
+ _objc_msgSend$deltaProduced
+ _objc_msgSend$descriptionForSet:
+ _objc_msgSend$descriptorAllowList
+ _objc_msgSend$descriptorAllowList:allowsSet:
+ _objc_msgSend$domainIdentifier
+ _objc_msgSend$donationWithName:itemType:service:serviceOptions:errorCode:priors:
+ _objc_msgSend$dropTableIfExistsWithName:
+ _objc_msgSend$eligibleSequences
+ _objc_msgSend$endSetDonationWithOptions:revisionToken:reply:
+ _objc_msgSend$enumerateAllSetsWithIdentifiers:descriptors:options:startAfterSet:error:usingBlock:
+ _objc_msgSend$enumerateAllSetsWithItemType:descriptors:options:error:usingBlock:
+ _objc_msgSend$enumerateAllSetsWithItemType:error:usingBlock:
+ _objc_msgSend$enumerateAllSetsWithOptions:error:usingBlock:
+ _objc_msgSend$enumerateContentProvenanceRecordsForStateVector:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:
+ _objc_msgSend$enumerateInsertCommandsForItemMessage:withBlobPrimaryKey:error:usingBlock:
+ _objc_msgSend$enumerateItemInstancesMatchingPredicate:error:usingBlock:
+ _objc_msgSend$enumerateLocalInstancesMatchingPredicate:error:usingBlock:
+ _objc_msgSend$enumerateMetaContentProvenanceRecordsForStateVector:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:
+ _objc_msgSend$enumerateObjectsUsingBlock:
+ _objc_msgSend$enumerateRangesInRange:options:usingBlock:
+ _objc_msgSend$enumerateReadableSetsWithIdentifiers:descriptors:resourceOptions:startAfterSet:sorted:error:usingBlock:
+ _objc_msgSend$enumerateSetPartitionsWithIdentifier:descriptors:container:startAfterSet:sorted:error:usingBlock:
+ _objc_msgSend$enumerateSharedItemsMatchingPredicate:error:usingBlock:
+ _objc_msgSend$enumerateSourceItemIdHashesMatchingPredicate:error:usingBlock:
+ _objc_msgSend$errorDomain
+ _objc_msgSend$expirationDateFieldType
+ _objc_msgSend$finalizeSetChange
+ _objc_msgSend$getUUIDBytes:
+ _objc_msgSend$hasContentHash:
+ _objc_msgSend$hasContentInformation
+ _objc_msgSend$hasMetaContentInformation
+ _objc_msgSend$html
+ _objc_msgSend$indexedFieldType
+ _objc_msgSend$indexedFields
+ _objc_msgSend$indexedItemFieldCount
+ _objc_msgSend$indexerFromConfiguration:forBlobTable:set:
+ _objc_msgSend$init
+ _objc_msgSend$initLazyDecodedWithTrustedItemMessageData:error:
+ _objc_msgSend$initWithAssertionOverride:changeNotifier:
+ _objc_msgSend$initWithContent:metaContent:error:
+ _objc_msgSend$initWithContentHash:contentSequenceNumber:contentDeletedRunLength:contentData:sourceItemIdHash:instanceHash:metaContentSequenceNumber:metaContentDeletedRunLength:metaContentData:deviceRowId:
+ _objc_msgSend$initWithFieldType:dataType:indexedFieldType:descriptorAllowList:
+ _objc_msgSend$initWithIndexedFieldConfiguration:blobTableName:itemType:
+ _objc_msgSend$initWithIndexesInRange:
+ _objc_msgSend$initWithIneligibleSequences:eligibleSequences:compactedSequences:
+ _objc_msgSend$initWithItemMessageData:error:
+ _objc_msgSend$initWithName:itemType:service:serviceOptions:errorCode:priors:flushThreshold:
+ _objc_msgSend$initWithName:select:
+ _objc_msgSend$initWithPassed:checksPerformed:checksFailed:issues:
+ _objc_msgSend$initWithPath:accessPermission:threadingMode:dataProtectionClass:databaseOptions:busyTimeout:cacheSpill:
+ _objc_msgSend$initWithPredicateType:fieldType:value:operatorType:
+ _objc_msgSend$initWithRemoteObjectInterface:exportedInterface:connection:clientId:useCase:
+ _objc_msgSend$initWithRemoteObjectInterface:exportedInterface:serviceName:clientId:useCase:
+ _objc_msgSend$initWithRemoteObjectXPCInterface:exportedXPCInterface:connection:clientId:useCase:
+ _objc_msgSend$initWithRowId:
+ _objc_msgSend$initWithSelects:
+ _objc_msgSend$initWithSet:
+ _objc_msgSend$initWithSet:database:changeNotifier:request:isPrepared:error:
+ _objc_msgSend$initWithSet:retriever:
+ _objc_msgSend$initWithSharedIdentifier:
+ _objc_msgSend$initWithSharedIdentifier:instanceIdentifier:content:metaContent:sourceItemIdentifierHash:
+ _objc_msgSend$initWithSourceItemIdentifier:associatedInstanceUUID:associatedDomainIdentifier:expirationDate:documentType:error:
+ _objc_msgSend$initWithTable:joinType:joinCriterion:
+ _objc_msgSend$initWithText:html:error:
+ _objc_msgSend$int32Value
+ _objc_msgSend$int64Value
+ _objc_msgSend$interruptionErrorCode
+ _objc_msgSend$invalidationErrorCode
+ _objc_msgSend$isCacheEnabledSourceIdentifier:
+ _objc_msgSend$isEqualToItemFieldPredicate:
+ _objc_msgSend$isEqualToRecord:
+ _objc_msgSend$isFieldType:applicableToBlobTable:
+ _objc_msgSend$isSourceItemIdentifierFieldType:
+ _objc_msgSend$isValidPredicate:error:
+ _objc_msgSend$itemCacheContentWithText:html:error:
+ _objc_msgSend$itemFieldTableName
+ _objc_msgSend$itemMessageData
+ _objc_msgSend$itemMessageSubclass
+ _objc_msgSend$itemRetrieverForSet:database:
+ _objc_msgSend$itemRetrieverForSet:database:setConfiguration:contentIndexer:metaContentIndexer:
+ _objc_msgSend$itemRetrieverForSet:readAccess:
+ _objc_msgSend$itemRetrieverForSet:useCase:
+ _objc_msgSend$itemRetrieverWithUseCase:
+ _objc_msgSend$itemTypeForFieldType:error:
+ _objc_msgSend$keyPrefixedIdentifierForItemInstance:
+ _objc_msgSend$keyPrefixedIdentifierForSharedItem:
+ _objc_msgSend$lazilyDecodedContentMessageForItemType:trustedItemMessageData:error:
+ _objc_msgSend$lazilyDecodedMetaContentMessageForItemType:trustedItemMessageData:error:
+ _objc_msgSend$localDeviceRowId
+ _objc_msgSend$localInstanceAddedCount
+ _objc_msgSend$localInstanceDeltaProduced
+ _objc_msgSend$localInstanceRemovedCount
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$noBusyWait
+ _objc_msgSend$numberWithFloat:
+ _objc_msgSend$operatorType
+ _objc_msgSend$performMaintenanceOnAllSets:clientId:shouldDeferBlock:
+ _objc_msgSend$performMaintenanceWithShouldTombstone:shouldDefer:error:
+ _objc_msgSend$predicateType
+ _objc_msgSend$predicateWithFieldType:equalsDataValue:error:
+ _objc_msgSend$predicateWithFieldType:lessThanNumberValue:error:
+ _objc_msgSend$predicateWithSharedItemIdentifier:error:
+ _objc_msgSend$predicateWithSourceItemIdentifier:error:
+ _objc_msgSend$prepareDatabaseWithLocalDeviceSite:error:
+ _objc_msgSend$prepareItemFieldIndexes:
+ _objc_msgSend$propertyListWithData:options:format:error:
+ _objc_msgSend$protectionClass
+ _objc_msgSend$rawEnumValue
+ _objc_msgSend$recursivelyEnumerateFieldsWithError:usingBlock:
+ _objc_msgSend$registerForTaskWithIdentifier:usingQueue:launchHandler:
+ _objc_msgSend$remoteObjectProxy:errorHandler:
+ _objc_msgSend$remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:reply:
+ _objc_msgSend$removeIndexesInRange:
+ _objc_msgSend$removeItemsMatchingPredicate:reply:
+ _objc_msgSend$removeObjectForKey:
+ _objc_msgSend$removeSourceItemIdentifier:reply:
+ _objc_msgSend$repeatedBoolValue
+ _objc_msgSend$repeatedBytesValueNoCopy
+ _objc_msgSend$repeatedDoubleValue
+ _objc_msgSend$repeatedFloatValue
+ _objc_msgSend$repeatedInt32Value
+ _objc_msgSend$repeatedInt64Value
+ _objc_msgSend$repeatedRawEnumValue
+ _objc_msgSend$repeatedStringValueNoCopy
+ _objc_msgSend$repeatedUInt32Value
+ _objc_msgSend$repeatedUInt64Value
+ _objc_msgSend$rollbackUpdate:
+ _objc_msgSend$rowId
+ _objc_msgSend$select
+ _objc_msgSend$selectFromTableWithName:columns:count:distinct:joinTables:criterion:order:limit:offset:ctes:unionSelects:unionAll:
+ _objc_msgSend$selects
+ _objc_msgSend$sequenceNumber
+ _objc_msgSend$setCommand:forKey:
+ _objc_msgSend$setCommonTableExpressions:
+ _objc_msgSend$setConfigurationForItemType:
+ _objc_msgSend$setConnectionErrorCode:
+ _objc_msgSend$setDistinct:
+ _objc_msgSend$setExpirationHandler:
+ _objc_msgSend$setJoinTables:
+ _objc_msgSend$setLocalInstanceAddedCount:
+ _objc_msgSend$setLocalInstanceRemovedCount:
+ _objc_msgSend$setModifiedRowCount:
+ _objc_msgSend$setObject:atIndexedSubscript:
+ _objc_msgSend$setSharedItem:
+ _objc_msgSend$setSharedItemAddedCount:
+ _objc_msgSend$setSharedItemRemovedCount:
+ _objc_msgSend$setSharedItemRevisedCount:
+ _objc_msgSend$setTaskCompleted
+ _objc_msgSend$setTaskExpiredWithRetryAfter:error:
+ _objc_msgSend$setUnionWithSelects:unionAll:
+ _objc_msgSend$sharedItemAddedCount
+ _objc_msgSend$sharedItemRemovedCount
+ _objc_msgSend$sharedItemRevisedCount
+ _objc_msgSend$sharedScheduler
+ _objc_msgSend$singleItemInstanceMatchingPredicate:error:
+ _objc_msgSend$singleSharedItemMatchingPredicate:error:
+ _objc_msgSend$sourceItemIdentifierHash
+ _objc_msgSend$startFullSetDonationWithItemType:descriptors:error:
+ _objc_msgSend$startFullSetDonationWithItemType:descriptors:options:error:
+ _objc_msgSend$startFullSetDonationWithItemType:error:
+ _objc_msgSend$startIncrementalSetDonationWithItemType:descriptors:error:
+ _objc_msgSend$startIncrementalSetDonationWithItemType:descriptors:options:error:
+ _objc_msgSend$startIncrementalSetDonationWithItemType:descriptors:version:validity:error:
+ _objc_msgSend$startIncrementalSetDonationWithItemType:error:
+ _objc_msgSend$stringForItemFieldDataType:
+ _objc_msgSend$stringValueNoCopy
+ _objc_msgSend$subarrayWithRange:
+ _objc_msgSend$text
+ _objc_msgSend$tombstoneResource:
+ _objc_msgSend$uint32Value
+ _objc_msgSend$uint64Value
+ _objc_msgSend$unsafeGuardedData
+ _objc_msgSend$validateItemCacheContent:error:
+ _objc_msgSend$writtenDate
+ _sqlite3_sql
+ _sqlite3_trace_v2
+ _swift_bridgeObjectRelease_n
+ block_copy_helper.45
+ block_descriptor.47
+ block_destroy_helper.46
+ getCCAppIntentsIndexedEntityMetaContentClass.softClass
+ getCCCachedDocumentContentClass.softClass
+ getCCCachedDocumentMetaContentClass.softClass
+ get_type_metadata 15Synchronization5MutexVySbG noncopyable.11
+ objectdestroy.15Tm
- +[CCDataResourceWriter defaultDataProtectionClass]
- +[CCDataResourceWriter incrementRowsModified:database:]
- +[CCDataResourceWriter incrementRowsModified:database:].cold.1
- +[CCDataResourceWriter incrementRowsModified:database:].cold.2
- +[CCDatabaseConnection connectionToDatabaseAtURL:dataProtectionClass:openMode:accessAssertion:]
- +[CCDatabaseJoinedProvenance joinedProvenanceFromDatabaseValueRow:].cold.1
- +[CCDatabaseUpdater _writeRecordWithKey:stringValue:integerValue:dataValue:onConflictType:database:error:]
- +[CCDatabaseUpdater selectLocalSourceValidityHashInDatabase:error:]
- +[CCDatabaseUpdater selectLocalSourceVersionInDatabase:error:]
- +[CCDatabaseUpdater selectRowsModifiedCountInDatabase:error:]
- +[CCDatabaseUpdater updaterForDatabase:]
- +[CCDatabaseUpdater updaterForDonateRequest:toDatabase:]
- +[CCDatabaseUpdater updaterForDonateRequest:toDatabase:].cold.1
- +[CCDatabaseUpdater upsertLastMaintenanceDate:database:error:]
- +[CCDatabaseUpdater upsertRowsModified:database:error:]
- +[CCDonateServicePriors supportsSecureCoding]
- +[CCInstanceRecord genSQLCreateStatements]
- +[CCInstanceRecord recordFromDatabaseValueRow:]
- +[CCInstanceRecord tableName]
- +[CCProvenanceRecord genSQLCreateStatements]
- +[CCProvenanceRecord recordFromDatabaseValueRow:]
- +[CCProvenanceRecord tableName]
- +[CCSQLCommandGenerator _produceSelectClauseWithTableName:columnNames:count:]
- +[CCSQLCommandGenerator selectFromTableWithName:columns:count:join:criterion:order:limit:offset:]
- +[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]
- +[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:].cold.1
- +[CCSetDonation deleteSetWithItemType:descriptors:completion:]
- +[CCSetDonation deleteSetWithItemType:descriptors:serviceProvider:completion:]
- +[CCSetDonation donationWithName:itemType:service:errorCode:priors:]
- +[CCSetDonation fullSetDonationWithItemType:completion:]
- +[CCSetDonation fullSetDonationWithItemType:descriptors:completion:]
- +[CCSetDonation fullSetDonationWithItemType:descriptors:serviceProvider:completion:]
- +[CCSetDonation incrementalSetDonationWithItemType:completion:]
- +[CCSetDonation incrementalSetDonationWithItemType:descriptors:completion:]
- +[CCSetDonation incrementalSetDonationWithItemType:descriptors:serviceProvider:completion:]
- +[CCSetDonation incrementalSetDonationWithItemType:descriptors:version:validity:completion:]
- +[CCSetDonation incrementalSetDonationWithItemType:descriptors:version:validity:serviceProvider:completion:]
- +[CCSetDonation remoteCRDTSetDonationWithItemType:descriptors:serviceProvider:completion:]
- -[CCDataResourceReadAccess _isDefaultPersonaRequestingUserResource:]
- -[CCDataResourceReadAccess _shouldEnumerateContainer:]
- -[CCDataResourceReadAccess _shouldEnumerateContainer:].cold.1
- -[CCDataResourceReadAccess enumerateReadableSets:resourceOptions:setIdentifiers:descriptors:startAfterSet:sorted:usingBlock:]
- -[CCDataResourceReadAccess enumerateReadableSets:resourceOptions:setIdentifiers:descriptors:startAfterSet:sorted:usingBlock:].cold.1
- -[CCDataResourceWriteAccess initWithAssertionOverride:]
- -[CCDataResourceWriteAccess purgeTombstonedResources:]
- -[CCDataResourceWriteAccess purgeTombstonedResources:].cold.1
- -[CCDataResourceWriteAccess setWriterForSet:accessAssertion:]
- -[CCDataResourceWriter .cxx_destruct]
- -[CCDataResourceWriter _cleanupDatabaseIfRequired]
- -[CCDataResourceWriter _cleanupDatabaseIfRequired].cold.1
- -[CCDataResourceWriter _cleanupDatabaseIfRequired].cold.2
- -[CCDataResourceWriter _cleanupDatabaseIfRequired].cold.3
- -[CCDataResourceWriter _cleanupDatabaseIfRequired].cold.4
- -[CCDataResourceWriter _cleanupDatabaseIfRequired].cold.5
- -[CCDataResourceWriter _clearTombstoneStatus:]
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:]
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:].cold.1
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:].cold.2
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:].cold.3
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:].cold.4
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:].cold.5
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:].cold.6
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:].cold.7
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:].cold.8
- -[CCDataResourceWriter _createDatabaseWithLocalDeviceSite:].cold.9
- -[CCDataResourceWriter _didCompleteMaintenance:shouldDefer:]
- -[CCDataResourceWriter _didCompleteMaintenance:shouldDefer:].cold.1
- -[CCDataResourceWriter _didCompleteMaintenance:shouldDefer:].cold.2
- -[CCDataResourceWriter _didCompleteMaintenance:shouldDefer:].cold.3
- -[CCDataResourceWriter _didCompleteMaintenance:shouldDefer:].cold.4
- -[CCDataResourceWriter _executeDatabaseTransactionUsingBlock:]
- -[CCDataResourceWriter _executeDatabaseTransactionUsingBlock:].cold.1
- -[CCDataResourceWriter _executeDatabaseTransactionUsingBlock:].cold.2
- -[CCDataResourceWriter _executeDatabaseTransactionUsingBlock:].cold.3
- -[CCDataResourceWriter _executeDatabaseTransactionUsingBlock:].cold.4
- -[CCDataResourceWriter _loadDatabase:]
- -[CCDataResourceWriter _removeResource:]
- -[CCDataResourceWriter _removeResource:].cold.1
- -[CCDataResourceWriter _removeResource:].cold.2
- -[CCDataResourceWriter _removeResource:].cold.3
- -[CCDataResourceWriter _temporaryDirectoryURLWithError:]
- -[CCDataResourceWriter _temporaryDirectoryURLWithError:].cold.1
- -[CCDataResourceWriter _temporaryDirectoryURLWithError:].cold.2
- -[CCDataResourceWriter _tombstoneResource:]
- -[CCDataResourceWriter clearTombstoneStatus:]
- -[CCDataResourceWriter dataResource]
- -[CCDataResourceWriter description]
- -[CCDataResourceWriter initWithDataResource:accessAssertion:]
- -[CCDataResourceWriter initializeDatabaseWithLocalDeviceSite:]
- -[CCDataResourceWriter performMaintenance:shouldDefer:]
- -[CCDataResourceWriter removeResource:]
- -[CCDataResourceWriter submitDatabaseTransactionUsingBlock:]
- -[CCDataResourceWriter tombstoneResource:]
- -[CCDatabaseConnection _createTableWithRecordClass:error:]
- -[CCDatabaseConnection beginTransactionWithError:]
- -[CCDatabaseConnection beginTransactionWithError:].cold.1
- -[CCDatabaseConnection cleanup:]
- -[CCDatabaseConnection cleanup:].cold.1
- -[CCDatabaseConnection prepareWithError:]
- -[CCDatabaseConnection prepareWithError:].cold.1
- -[CCDatabaseJoinedProvenance initWithProvenance:contentData:metaContentData:]
- -[CCDatabaseJoinedProvenance provenance]
- -[CCDatabaseSelectBuilder setJoinWithType:tables:]
- -[CCDatabaseSetEnumerator allSetsWithOptions:itemType:descriptors:error:]
- -[CCDatabaseSetEnumerator enumerateAllSets:withOptions:itemType:descriptors:usingBlock:]
- -[CCDatabaseSetEnumerator enumerateAllSets:withOptions:itemType:usingBlock:]
- -[CCDatabaseSetEnumerator enumerateAllSets:withOptions:setIdentifiers:descriptors:startAfterSet:usingBlock:]
- -[CCDatabaseSetEnumerator enumerateAllSets:withOptions:setIdentifiers:descriptors:startAfterSet:usingBlock:].cold.1
- -[CCDatabaseSetStateReader _createProvenanceSelectCommandFromDeviceRowIdToClockValues:type:state:columns:]
- -[CCDatabaseSetStateReader _createProvenanceSelectCommandFromDeviceRowIdToClockValues:type:state:columns:].cold.1
- -[CCDatabaseSetStateReader _createProvenanceSelectCommandFromDeviceRowIdToClockValues:type:state:columns:].cold.2
- -[CCDatabaseSetStateReader _resolveSequenceNumberRangesOfDeltaVector:appendToCriteria:seenStateVectorBuilder:deviceMapping:type:]
- -[CCDatabaseSetStateReader _resolveSequenceNumberRangesOfDeltaVector:appendToCriteria:seenStateVectorBuilder:deviceMapping:type:].cold.1
- -[CCDatabaseSetStateReader enumerateProvenanceRecordsForStateVector:withType:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]
- -[CCDatabaseSetStateReader enumerateProvenanceRecordsForStateVector:withType:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:].cold.1
- -[CCDatabaseUpdater .cxx_destruct]
- -[CCDatabaseUpdater _deleteDeviceRowId:]
- -[CCDatabaseUpdater _deleteDeviceRowId:].cold.1
- -[CCDatabaseUpdater _deleteSourceItemIdHash:outProvenanceRowId:]
- -[CCDatabaseUpdater _deleteSourceItemIdHash:outProvenanceRowId:].cold.1
- -[CCDatabaseUpdater _deleteSourceItemIdHash:outProvenanceRowId:].cold.2
- -[CCDatabaseUpdater _enumerateLocalInstancesSelectingOnlyUnmodified:usingBlock:]
- -[CCDatabaseUpdater _enumerateLocalInstancesSelectingOnlyUnmodified:usingBlock:].cold.1
- -[CCDatabaseUpdater _enumerateLocalInstancesSelectingOnlyUnmodified:usingBlock:].cold.2
- -[CCDatabaseUpdater _enumerateLocalInstancesSelectingOnlyUnmodified:usingBlock:].cold.3
- -[CCDatabaseUpdater _expireAndTombstoneAllProvenanceForDeviceRowId:]
- -[CCDatabaseUpdater _expireDeviceRowId:]
- -[CCDatabaseUpdater _expireDeviceRowId:].cold.1
- -[CCDatabaseUpdater _expireDeviceRowId:].cold.2
- -[CCDatabaseUpdater _incrementCachedIntegerWithKey:]
- -[CCDatabaseUpdater _incrementCachedIntegerWithKey:].cold.1
- -[CCDatabaseUpdater _incrementLocalDeltaGeneration]
- -[CCDatabaseUpdater _incrementLocalDeltaGeneration].cold.1
- -[CCDatabaseUpdater _insertContent:contentHash:outExists:]
- -[CCDatabaseUpdater _insertContent:contentHash:outExists:].cold.1
- -[CCDatabaseUpdater _insertContent:contentHash:outSequenceNumber:]
- -[CCDatabaseUpdater _insertDeviceSite:returningRowId:]
- -[CCDatabaseUpdater _insertDeviceSite:returningRowId:].cold.1
- -[CCDatabaseUpdater _insertLocalInstanceForItemWithSourceItemIdHash:provenanceRowId:]
- -[CCDatabaseUpdater _insertLocalInstanceForItemWithSourceItemIdHash:provenanceRowId:].cold.1
- -[CCDatabaseUpdater _insertMetaContent:instanceHash:outSequenceNumber:outIsDuplicate:]
- -[CCDatabaseUpdater _insertMetaContent:instanceHash:outSequenceNumber:outIsDuplicate:].cold.1
- -[CCDatabaseUpdater _insertNewProvenanceAndTombstonePriorProvenanceRow:outInsertedProvenanceRowId:instanceHash:contentHash:contentSequenceNumber:metaContentSequenceNumber:contentChanged:]
- -[CCDatabaseUpdater _insertProvenanceForItemWithContentHash:contentSequenceNumber:metaContentSequenceNumber:instanceHash:onDeviceRowId:insertedRowId:]
- -[CCDatabaseUpdater _insertProvenanceForItemWithContentHash:contentSequenceNumber:metaContentSequenceNumber:instanceHash:onDeviceRowId:insertedRowId:].cold.1
- -[CCDatabaseUpdater _persistCachedIntegers]
- -[CCDatabaseUpdater _persistDateWithDeltaProduced:isFullSet:]
- -[CCDatabaseUpdater _persistRevisionTokenIfNotNil:]
- -[CCDatabaseUpdater _selectDeviceRecords:withOptions:beyondExpirationDate:]
- -[CCDatabaseUpdater _selectDeviceRecords:withOptions:beyondExpirationDate:].cold.1
- -[CCDatabaseUpdater _selectLatestDeviceRecordWithDeviceUUID:outRecord:]
- -[CCDatabaseUpdater _selectLatestDeviceRecordWithDeviceUUID:outRecord:].cold.1
- -[CCDatabaseUpdater _selectLatestDeviceRecordWithDeviceUUID:outRecord:].cold.2
- -[CCDatabaseUpdater _selectLatestDeviceRecordWithDeviceUUID:outRecord:].cold.3
- -[CCDatabaseUpdater _selectLocalDeviceProvenenceWithContentHash:outSequenceNumber:]
- -[CCDatabaseUpdater _selectLocalDeviceProvenenceWithContentHash:outSequenceNumber:].cold.1
- -[CCDatabaseUpdater _selectLocalDeviceProvenenceWithContentHash:outSequenceNumber:].cold.2
- -[CCDatabaseUpdater _selectLocalDeviceRecord:]
- -[CCDatabaseUpdater _selectLocalDeviceRecord:].cold.1
- -[CCDatabaseUpdater _selectLocalInstanceCount:]
- -[CCDatabaseUpdater _selectLocalInstanceCount:].cold.1
- -[CCDatabaseUpdater _selectLocalInstanceCount:].cold.2
- -[CCDatabaseUpdater _selectLocalSourcePersistedValuesOutVersion:outValidityHash:outRevisionToken:outDonationDate:outFullSetDonationDate:]
- -[CCDatabaseUpdater _selectMetaContentWithInstanceHash:outRecord:]
- -[CCDatabaseUpdater _selectMetaContentWithInstanceHash:outRecord:].cold.1
- -[CCDatabaseUpdater _selectPersistedValueForKey:outValue:valueClass:]
- -[CCDatabaseUpdater _selectProvenanceWithContentHash:outLocalInstancePresent:outRemoteContentPresent:]
- -[CCDatabaseUpdater _selectProvenanceWithContentHash:outLocalInstancePresent:outRemoteContentPresent:].cold.1
- -[CCDatabaseUpdater _selectProvenanceWithContentHash:outLocalInstancePresent:outRemoteContentPresent:].cold.2
- -[CCDatabaseUpdater _selectProvenanceWithContentHash:outLocalInstancePresent:outRemoteContentPresent:].cold.3
- -[CCDatabaseUpdater _selectProvenanceWithContentHash:outLocalInstancePresent:outRemoteContentPresent:].cold.4
- -[CCDatabaseUpdater _selectProvenenceWithRowId:outInstanceHash:outContentHash:]
- -[CCDatabaseUpdater _selectProvenenceWithRowId:outInstanceHash:outContentHash:].cold.1
- -[CCDatabaseUpdater _selectProvenenceWithRowId:outInstanceHash:outContentHash:].cold.2
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:]
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:].cold.1
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:].cold.2
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:].cold.3
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:].cold.4
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:].cold.5
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:].cold.6
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:].cold.7
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:].cold.8
- -[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:].cold.9
- -[CCDatabaseUpdater _tombstoneProvenanceRowsForExpiredDeviceRowId:]
- -[CCDatabaseUpdater _tombstoneProvenanceRowsForExpiredDeviceRowId:].cold.1
- -[CCDatabaseUpdater _tombstoneProvenanceRowsForExpiredDeviceRowId:].cold.2
- -[CCDatabaseUpdater _tombstoneProvenanceRowsForExpiredDeviceRowId:].cold.3
- -[CCDatabaseUpdater _updateDeviceRowId:deltaGeneration:expirationDate:]
- -[CCDatabaseUpdater _updateDeviceRowId:deltaGeneration:expirationDate:].cold.1
- -[CCDatabaseUpdater _updateDeviceRowId:deltaGeneration:expirationDate:].cold.2
- -[CCDatabaseUpdater _updateDeviceRowId:deltaGeneration:expirationDate:].cold.3
- -[CCDatabaseUpdater _updateLocalInstanceRowId:provenanceRowId:]
- -[CCDatabaseUpdater _updateLocalInstanceRowId:provenanceRowId:].cold.1
- -[CCDatabaseUpdater _updateLocalInstanceRowId:provenanceRowId:].cold.2
- -[CCDatabaseUpdater _updateLocalSourceVersion:localSourceValidityHash:]
- -[CCDatabaseUpdater _upsertInteger:forKey:]
- -[CCDatabaseUpdater _upsertInteger:forKey:skipIfNil:]
- -[CCDatabaseUpdater _writeRecordWithKey:stringValue:integerValue:dataValue:onConflictType:]
- -[CCDatabaseUpdater compactContiguousRunsOfDeletes:]
- -[CCDatabaseUpdater compactContiguousRunsOfDeletes:].cold.1
- -[CCDatabaseUpdater compactContiguousRunsOfDeletes:].cold.2
- -[CCDatabaseUpdater compactContiguousRunsOfDeletes:].cold.3
- -[CCDatabaseUpdater compactContiguousRunsOfDeletes:].cold.4
- -[CCDatabaseUpdater compactContiguousRunsOfDeletes:].cold.5
- -[CCDatabaseUpdater compactContiguousRunsOfDeletes:].cold.6
- -[CCDatabaseUpdater compactContiguousRunsOfDeletes:].cold.7
- -[CCDatabaseUpdater deleteAllLocalInstances]
- -[CCDatabaseUpdater deleteContentRecordsNoLongerReferencedByAnyProvenanceRecord]
- -[CCDatabaseUpdater deleteContentRecordsNoLongerReferencedByAnyProvenanceRecord].cold.1
- -[CCDatabaseUpdater deleteContentRecordsNoLongerReferencedByAnyProvenanceRecord].cold.2
- -[CCDatabaseUpdater deleteExpiredRemoteDeviceState:shouldTombstoneSet:]
- -[CCDatabaseUpdater deleteExpiredRemoteDeviceState:shouldTombstoneSet:].cold.1
- -[CCDatabaseUpdater deleteExpiredRemoteDeviceState:shouldTombstoneSet:].cold.2
- -[CCDatabaseUpdater deleteExpiredRemoteDeviceState:shouldTombstoneSet:].cold.3
- -[CCDatabaseUpdater deleteExpiredRemoteDeviceState:shouldTombstoneSet:].cold.4
- -[CCDatabaseUpdater deleteExpiredRemoteDeviceState:shouldTombstoneSet:].cold.5
- -[CCDatabaseUpdater deleteExpiredRemoteDeviceState:shouldTombstoneSet:].cold.6
- -[CCDatabaseUpdater deleteSourceItemIdHash:]
- -[CCDatabaseUpdater description]
- -[CCDatabaseUpdater enumerateUnmodifiedLocalInstancesUsingBlock:]
- -[CCDatabaseUpdater expireRemoteDeviceUUID:]
- -[CCDatabaseUpdater finishAndDetectDelta:updateRevisionToken:isFullSet:]
- -[CCDatabaseUpdater initWithDatabase:request:]
- -[CCDatabaseUpdater initWithDatabase:request:].cold.1
- -[CCDatabaseUpdater insertContent:contentHash:sequenceNumber:onDeviceRowId:]
- -[CCDatabaseUpdater insertContent:contentHash:sequenceNumber:onDeviceRowId:].cold.1
- -[CCDatabaseUpdater insertItemWithSourceItemIdHash:instanceHash:contentHash:metaContent:content:isDuplicate:]
- -[CCDatabaseUpdater localDeviceRecord]
- -[CCDatabaseUpdater localInstanceAddedCount]
- -[CCDatabaseUpdater localInstanceRemovedCount]
- -[CCDatabaseUpdater localInstanceUpdatedCount]
- -[CCDatabaseUpdater modifiedRowCount]
- -[CCDatabaseUpdater priorLocalDonationDate]
- -[CCDatabaseUpdater priorLocalFullSetDonationDate]
- -[CCDatabaseUpdater priorLocalInstanceCount]
- -[CCDatabaseUpdater priorLocalSourceRevisionToken]
- -[CCDatabaseUpdater priorLocalSourceValidityHash]
- -[CCDatabaseUpdater priorLocalSourceVersion]
- -[CCDatabaseUpdater registerLocalDeviceSite:]
- -[CCDatabaseUpdater registerLocalDeviceSite:].cold.1
- -[CCDatabaseUpdater registerRemoteDeviceSite:peerDeviceUUID:isRelayed:hasDeltas:returningRowId:]
- -[CCDatabaseUpdater selectAllDeviceRecords]
- -[CCDatabaseUpdater selectAllDeviceRecords].cold.1
- -[CCDatabaseUpdater selectProvenanceWithContentSequenceNumber:onDeviceRowId:outProvenanceRowId:]
- -[CCDatabaseUpdater selectProvenanceWithContentSequenceNumber:onDeviceRowId:outProvenanceRowId:].cold.1
- -[CCDatabaseUpdater selectSourceItemIdHash:outLocalInstanceRowId:outProvenanceRowId:outInstanceHash:outContentHash:outContentSequenceNumber:isDuplicate:]
- -[CCDatabaseUpdater selectSourceItemIdHash:outLocalInstanceRowId:outProvenanceRowId:outInstanceHash:outContentHash:outContentSequenceNumber:isDuplicate:].cold.1
- -[CCDatabaseUpdater selectSourceItemIdHash:outLocalInstanceRowId:outProvenanceRowId:outInstanceHash:outContentHash:outContentSequenceNumber:isDuplicate:].cold.2
- -[CCDatabaseUpdater selectSourceItemIdHash:outLocalInstanceRowId:outProvenanceRowId:outInstanceHash:outContentHash:outContentSequenceNumber:isDuplicate:].cold.3
- -[CCDatabaseUpdater sharedItemAddedCount]
- -[CCDatabaseUpdater sharedItemProvenanceUpdatedCount]
- -[CCDatabaseUpdater sharedItemRemovedCount]
- -[CCDatabaseUpdater tombstoneContentSequenceNumbersInRange:forDeviceRowId:]
- -[CCDatabaseUpdater tombstoneContentSequenceNumbersInRange:forDeviceRowId:].cold.1
- -[CCDatabaseUpdater tombstoneContentSequenceNumbersInRange:forDeviceRowId:].cold.2
- -[CCDatabaseUpdater updateContent:andMetaContent:localInstanceRowId:priorProvenanceRowId:contentHash:instanceHash:isDuplicate:]
- -[CCDatabaseUpdater updateMetaContent:localInstanceRowId:provenanceRowId:priorInstanceHash:instanceHash:contentHash:contentSequenceNumber:isDuplicate:]
- -[CCDatabaseUpdater updatedLocalSourceValidityHash]
- -[CCDatabaseUpdater updatedLocalSourceVersion]
- -[CCDonateServicePriors .cxx_destruct]
- -[CCDonateServicePriors donationDate]
- -[CCDonateServicePriors encodeWithCoder:]
- -[CCDonateServicePriors fullSetDonationDate]
- -[CCDonateServicePriors initWithCoder:]
- -[CCDonateServicePriors initWithVersion:instanceCount:donationDate:fullSetDonationDate:revisionToken:options:]
- -[CCDonateServicePriors instanceCount]
- -[CCDonateServicePriors isAwaitingFullSet]
- -[CCDonateServicePriors options]
- -[CCDonateServicePriors revisionToken]
- -[CCDonateServicePriors version]
- -[CCDonateXPCClient abortSetDonation]
- -[CCDonateXPCClient addItemsWithContents:metaContents:completion:]
- -[CCDonateXPCClient beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:]
- -[CCDonateXPCClient endSetDonationWithOptions:revisionToken:completion:]
- -[CCDonateXPCClient initWithClientId:]
- -[CCDonateXPCClient remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:completion:]
- -[CCDonateXPCClient removeSourceItemIdentifier:completion:]
- -[CCDonateXPCClientFactory makeConnection:]
- -[CCDonateXPCClientFactory terminateConnection:]
- -[CCInstanceRecord .cxx_destruct]
- -[CCInstanceRecord description]
- -[CCInstanceRecord hash]
- -[CCInstanceRecord initWithDatabaseValueRow:]
- -[CCInstanceRecord init]
- -[CCInstanceRecord isEqual:]
- -[CCInstanceRecord isEqualToItemRecord:]
- -[CCInstanceRecord modified]
- -[CCInstanceRecord provenanceRowId]
- -[CCInstanceRecord sourceItemIdHash]
- -[CCItemInstance initWithSharedIdentifier:instanceIdentifier:content:metaContent:]
- -[CCMaintenanceClient client]
- -[CCMutableSetChange addedDevices]
- -[CCMutableSetChange addedLocalInstances]
- -[CCMutableSetChange allDevices]
- -[CCMutableSetChange allLocalInstances]
- -[CCMutableSetChange appendAddedDevices:]
- -[CCMutableSetChange appendAddedLocalInstances:]
- -[CCMutableSetChange appendAllDevices:]
- -[CCMutableSetChange appendAllLocalInstances:]
- -[CCMutableSetChange appendRemovedDevices:]
- -[CCMutableSetChange appendRemovedLocalInstances:]
- -[CCMutableSetChange containsChangesAfterDeduplication]
- -[CCMutableSetChange containsContentHash:]
- -[CCMutableSetChange copyWithZone:]
- -[CCMutableSetChange initWithSharedItem:changeType:]
- -[CCMutableSetChange removedDevices]
- -[CCMutableSetChange removedLocalInstances]
- -[CCMutableSetChange setSharedItemChangeType:]
- -[CCMutableSetChange sharedItemChangeType]
- -[CCProvenanceRecord .cxx_destruct]
- -[CCProvenanceRecord contentHash]
- -[CCProvenanceRecord contentSequenceNumberEndOfRun]
- -[CCProvenanceRecord contentSequenceNumber]
- -[CCProvenanceRecord contentState]
- -[CCProvenanceRecord description]
- -[CCProvenanceRecord deviceRowId]
- -[CCProvenanceRecord hash]
- -[CCProvenanceRecord initWithDatabaseValueRow:]
- -[CCProvenanceRecord init]
- -[CCProvenanceRecord instanceHash]
- -[CCProvenanceRecord isEqual:]
- -[CCProvenanceRecord isEqualToItemRecord:]
- -[CCProvenanceRecord metaContentSequenceNumberEndOfRun]
- -[CCProvenanceRecord metaContentSequenceNumber]
- -[CCProvenanceRecord metaContentState]
- -[CCProvenanceRecord provenanceRowId]
- -[CCRemoteCRDTSetDonation remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:]
- -[CCSQLCommandJoin .cxx_destruct]
- -[CCSQLCommandJoin description]
- -[CCSQLCommandJoin initWithJoinType:joinTables:]
- -[CCSQLCommandJoin init]
- -[CCSQLCommandJoin joinTables]
- -[CCSQLCommandJoin joinType]
- -[CCSQLCommandJoinTable initWithTable:joinCriterion:]
- -[CCSQLiteDatabase beginTransactionWithError:]
- -[CCSQLiteDatabase cleanup:]
- -[CCSQLiteDatabase initWithPath:accessPermission:threadingMode:dataProtectionClass:databaseOptions:]
- -[CCSQLiteDatabase initWithPath:accessPermission:threadingMode:dataProtectionClass:databaseOptions:].cold.1
- -[CCSQLiteDatabase openWithError:].cold.2
- -[CCSerializedSetEnumerator allSetsWithOptions:itemType:descriptors:error:]
- -[CCSerializedSetEnumerator enumerateAllSets:withOptions:itemType:descriptors:usingBlock:]
- -[CCSerializedSetEnumerator enumerateAllSets:withOptions:itemType:usingBlock:]
- -[CCSet _computeUniqueHash]
- -[CCSet uniqueHash]
- -[CCSetChangeRemoteXPCNotifier client]
- -[CCSetConfiguration initWithSetIdentifier:setUUID:resourceDomain:configuredDescriptors:syncPolicy:]
- -[CCSetDonation _addItem:error:]
- -[CCSetDonation _finishWithOptions:error:]
- -[CCSetDonation _remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:]
- -[CCSetDonation _remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:].cold.1
- -[CCSetDonation initWithName:itemType:service:errorCode:priors:flushThreshold:]
- -[CCSetDonation initWithName:itemType:service:errorCode:priors:flushThreshold:].cold.1
- -[CCSetDonation priorRevisionToken]
- -[CCSetDonation queue]
- -[CCSetDonation updateRevisionToken:error:]
- -[CCXPCClient _errorHandlerWithCompletion:]
- -[CCXPCClient _failureHandlerWithResponse:]
- -[CCXPCClient _remoteObjectProxy:errorCompletion:]
- -[CCXPCClient failureCode]
- -[CCXPCClient initWithRemoteObjectInterface:exportedInterface:connection:clientId:interruptionCode:invalidationCode:useCase:]
- -[CCXPCClient initWithRemoteObjectInterface:exportedInterface:serviceName:clientId:interruptionCode:invalidationCode:useCase:]
- -[CCXPCClient initWithRemoteObjectXPCInterface:exportedXPCInterface:connection:clientId:interruptionCode:invalidationCode:useCase:]
- -[CCXPCClient initWithRemoteObjectXPCInterface:exportedXPCInterface:connection:clientId:interruptionCode:invalidationCode:useCase:].cold.1
- -[CCXPCClient interruptionCode]
- -[CCXPCClient servicePriorsRespondingRequest:completion:usingBlock:]
- -[CCXPCClient serviceRequest:completion:usingBlock:]
- -[CCXPCClient serviceThrowingRequest:completion:usingBlock:]
- -[CCXPCClient setFailureCode:]
- GCC_except_table116
- GCC_except_table121
- GCC_except_table152
- GCC_except_table156
- GCC_except_table160
- GCC_except_table24
- GCC_except_table31
- GCC_except_table35
- GCC_except_table50
- GCC_except_table52
- GCC_except_table53
- GCC_except_table54
- GCC_except_table57
- GCC_except_table58
- GCC_except_table60
- GCC_except_table61
- GCC_except_table64
- GCC_except_table66
- GCC_except_table76
- GCC_except_table8
- OBJC_IVAR_$_CCDataResourceWriter._accessAssertion
- OBJC_IVAR_$_CCDataResourceWriter._dataResource
- OBJC_IVAR_$_CCDataResourceWriter._queue
- OBJC_IVAR_$_CCDatabaseJoinedProvenance._provenance
- OBJC_IVAR_$_CCDatabaseSelectBuilder._join
- OBJC_IVAR_$_CCDatabaseUpdater._cachedLocalHighestAttestationGeneration
- OBJC_IVAR_$_CCDatabaseUpdater._cachedLocalHighestContentSequenceNumber
- OBJC_IVAR_$_CCDatabaseUpdater._cachedLocalHighestMetaContentSequenceNumber
- OBJC_IVAR_$_CCDatabaseUpdater._commandCache
- OBJC_IVAR_$_CCDatabaseUpdater._database
- OBJC_IVAR_$_CCDatabaseUpdater._isLocalDonation
- OBJC_IVAR_$_CCDatabaseUpdater._localDeviceRecord
- OBJC_IVAR_$_CCDatabaseUpdater._localInstanceAddedCount
- OBJC_IVAR_$_CCDatabaseUpdater._localInstanceRemovedCount
- OBJC_IVAR_$_CCDatabaseUpdater._localInstanceUpdatedCount
- OBJC_IVAR_$_CCDatabaseUpdater._modifiedRowCount
- OBJC_IVAR_$_CCDatabaseUpdater._priorLocalDonationDate
- OBJC_IVAR_$_CCDatabaseUpdater._priorLocalFullSetDonationDate
- OBJC_IVAR_$_CCDatabaseUpdater._priorLocalInstanceCount
- OBJC_IVAR_$_CCDatabaseUpdater._priorLocalSourceRevisionToken
- OBJC_IVAR_$_CCDatabaseUpdater._priorLocalSourceValidityHash
- OBJC_IVAR_$_CCDatabaseUpdater._priorLocalSourceVersion
- OBJC_IVAR_$_CCDatabaseUpdater._requestDescription
- OBJC_IVAR_$_CCDatabaseUpdater._sharedItemAddedCount
- OBJC_IVAR_$_CCDatabaseUpdater._sharedItemProvenanceUpdatedCount
- OBJC_IVAR_$_CCDatabaseUpdater._sharedItemRemovedCount
- OBJC_IVAR_$_CCDatabaseUpdater._startTimeMicros
- OBJC_IVAR_$_CCDatabaseUpdater._updatedLocalSourceValidityHash
- OBJC_IVAR_$_CCDatabaseUpdater._updatedLocalSourceVersion
- OBJC_IVAR_$_CCDonateServicePriors._donationDate
- OBJC_IVAR_$_CCDonateServicePriors._fullSetDonationDate
- OBJC_IVAR_$_CCDonateServicePriors._instanceCount
- OBJC_IVAR_$_CCDonateServicePriors._options
- OBJC_IVAR_$_CCDonateServicePriors._revisionToken
- OBJC_IVAR_$_CCDonateServicePriors._version
- OBJC_IVAR_$_CCInstanceRecord._modified
- OBJC_IVAR_$_CCInstanceRecord._provenanceRowId
- OBJC_IVAR_$_CCInstanceRecord._sourceItemIdHash
- OBJC_IVAR_$_CCMutableSetChange._addedLocalInstances
- OBJC_IVAR_$_CCMutableSetChange._allDevices
- OBJC_IVAR_$_CCMutableSetChange._allLocalInstances
- OBJC_IVAR_$_CCMutableSetChange._removedLocalInstances
- OBJC_IVAR_$_CCMutableSetChange._sharedItemChangeType
- OBJC_IVAR_$_CCProvenanceRecord._contentHash
- OBJC_IVAR_$_CCProvenanceRecord._contentSequenceNumber
- OBJC_IVAR_$_CCProvenanceRecord._contentSequenceNumberEndOfRun
- OBJC_IVAR_$_CCProvenanceRecord._contentState
- OBJC_IVAR_$_CCProvenanceRecord._deviceRowId
- OBJC_IVAR_$_CCProvenanceRecord._instanceHash
- OBJC_IVAR_$_CCProvenanceRecord._metaContentSequenceNumber
- OBJC_IVAR_$_CCProvenanceRecord._metaContentSequenceNumberEndOfRun
- OBJC_IVAR_$_CCProvenanceRecord._metaContentState
- OBJC_IVAR_$_CCProvenanceRecord._provenanceRowId
- OBJC_IVAR_$_CCSQLCommandJoin._joinTables
- OBJC_IVAR_$_CCSQLCommandJoin._joinType
- OBJC_IVAR_$_CCSet._uniqueHash
- OBJC_IVAR_$_CCSetDonation._queue
- OBJC_IVAR_$_CCSetDonation._revisionToken
- OBJC_IVAR_$_CCXPCClient._failureCode
- OBJC_IVAR_$_CCXPCClient._interruptionCode
- _CCAttributionIdentifier
- _CCConcatenateHash64
- _CCConcatenatedHash64Prefix
- _CCConcatenatedHash64Suffix
- _CCDatabaseColumnContentSequenceNumber
- _CCDatabaseColumnContentSequenceNumberEndOfRun
- _CCDatabaseColumnContentState
- _CCDatabaseColumnMetaContentSequenceNumber
- _CCDatabaseColumnMetaContentSequenceNumberEndOfRun
- _CCDatabaseColumnMetaContentState
- _CCDatabaseColumnModified
- _CCDatabaseColumnProvenanceRowId
- _CCDatabaseIndexInstanceModified
- _CCDatabaseIndexProvenanceContentHash
- _CCDatabaseIndexProvenanceContentHashMetaContentState
- _CCDatabaseIndexProvenanceContentSequenceNumber
- _CCDatabaseIndexProvenanceMetaContentSequenceNumber
- _CCDatabaseSetAtomState
- _CCDatabaseSetClockValueRange
- _CCDatabaseTableNameInstance
- _CCDatabaseTableNameProvenance
- _CCDonateErrorCodeFromServiceResponse
- _CCDonateServiceOptionsDescription
- _CCDonateServiceRequestDescription
- _CCDonateServiceResponseDescription
- _CCItemStateDescription
- _CCPersistedKeyValueKeyDatabaseLastMaintenanceDate
- _CCPersistedKeyValueKeyDatabaseRowsModified
- _NSStringFromProtocol
- _OBJC_CLASS_$_CCDataResourceWriter
- _OBJC_CLASS_$_CCDatabaseUpdater
- _OBJC_CLASS_$_CCDonateServicePriors
- _OBJC_CLASS_$_CCDonateXPCClient
- _OBJC_CLASS_$_CCDonateXPCClientFactory
- _OBJC_CLASS_$_CCInstanceRecord
- _OBJC_CLASS_$_CCProvenanceRecord
- _OBJC_CLASS_$_CCSQLCommandJoin
- _OBJC_METACLASS_$_CCDataResourceWriter
- _OBJC_METACLASS_$_CCDatabaseUpdater
- _OBJC_METACLASS_$_CCDonateServicePriors
- _OBJC_METACLASS_$_CCDonateXPCClient
- _OBJC_METACLASS_$_CCDonateXPCClientFactory
- _OBJC_METACLASS_$_CCInstanceRecord
- _OBJC_METACLASS_$_CCProvenanceRecord
- _OBJC_METACLASS_$_CCSQLCommandJoin
- _OUTLINED_FUNCTION_15
- _OUTLINED_FUNCTION_16
- _OUTLINED_FUNCTION_17
- __125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke.12
- __125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke.23
- __125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke.24
- __125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke.28
- __125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke.32
- __125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke.36
- __125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke.36.cold.1
- __125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke_2.cold.1
- __125-[CCDataResourceReadAccess enumerateReadableSets:resourceOptions:setIdentifiers:descriptors:startAfterSet:sorted:usingBlock:]_block_invoke.21
- __129+[CCDataResource enumerateDataResources:setIdentifier:descriptors:container:includingTombstoned:startAfterSet:sorted:usingBlock:]_block_invoke.39
- __129+[CCDataResource enumerateDataResources:setIdentifier:descriptors:container:includingTombstoned:startAfterSet:sorted:usingBlock:]_block_invoke.43
- __129+[CCDataResource enumerateDataResources:setIdentifier:descriptors:container:includingTombstoned:startAfterSet:sorted:usingBlock:]_block_invoke.46
- __129-[CCDatabaseSetStateReader _resolveSequenceNumberRangesOfDeltaVector:appendToCriteria:seenStateVectorBuilder:deviceMapping:type:]_block_invoke.42
- __149-[CCDatabaseSetStateReader enumerateProvenanceRecordsForStateVector:withType:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke.10
- __149-[CCDatabaseSetStateReader enumerateProvenanceRecordsForStateVector:withType:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke.12
- __149-[CCDatabaseSetStateReader enumerateProvenanceRecordsForStateVector:withType:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke.12.cold.1
- __149-[CCDatabaseSetStateReader enumerateProvenanceRecordsForStateVector:withType:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke.15
- __153-[CCDatabaseUpdater selectSourceItemIdHash:outLocalInstanceRowId:outProvenanceRowId:outInstanceHash:outContentHash:outContentSequenceNumber:isDuplicate:]_block_invoke.cold.1
- __43-[CCXPCClient _errorHandlerWithCompletion:]_block_invoke.cold.1
- __43-[CCXPCClient _failureHandlerWithResponse:]_block_invoke.cold.1
- __47+[CCSerializedSet _serializeSet:useCase:error:]_block_invoke.131
- __50-[CCSerializedSetChangeEnumerator _nextWithError:]_block_invoke.78
- __52-[CCDatabaseUpdater compactContiguousRunsOfDeletes:]_block_invoke.54
- __52-[CCDatabaseUpdater compactContiguousRunsOfDeletes:]_block_invoke.54.cold.1
- __52-[CCDatabaseUpdater compactContiguousRunsOfDeletes:]_block_invoke.54.cold.2
- __52-[CCDatabaseUpdater compactContiguousRunsOfDeletes:]_block_invoke.cold.1
- __52-[CCDatabaseUpdater compactContiguousRunsOfDeletes:]_block_invoke.cold.2
- __60-[CCDataResourceWriter _didCompleteMaintenance:shouldDefer:]_block_invoke.28
- __60-[CCDataResourceWriter _didCompleteMaintenance:shouldDefer:]_block_invoke.28.cold.1
- __66-[CCXPCClient requestBiomeEndpointForAppScopedService:user:reply:]_block_invoke.22
- __74-[CCMaintenanceClient _performNightlyMaintenanceSynchronously:completion:]_block_invoke_2.cold.1
- __74-[CCMaintenanceClient _performNightlyMaintenanceSynchronously:completion:]_block_invoke_2.cold.2
- __79-[CCDatabaseUpdater _selectProvenenceWithRowId:outInstanceHash:outContentHash:]_block_invoke.cold.1
- __OBJC_$_CLASS_METHODS_CCDataResourceWriter
- __OBJC_$_CLASS_METHODS_CCDatabaseUpdater
- __OBJC_$_CLASS_METHODS_CCDonateServicePriors
- __OBJC_$_CLASS_METHODS_CCInstanceRecord
- __OBJC_$_CLASS_METHODS_CCProvenanceRecord
- __OBJC_$_CLASS_METHODS_CCSetDonation
- __OBJC_$_CLASS_PROP_LIST_CCDonateServicePriors
- __OBJC_$_INSTANCE_METHODS_CCDataResourceWriter
- __OBJC_$_INSTANCE_METHODS_CCDatabaseUpdater
- __OBJC_$_INSTANCE_METHODS_CCDonateServicePriors
- __OBJC_$_INSTANCE_METHODS_CCDonateXPCClient
- __OBJC_$_INSTANCE_METHODS_CCDonateXPCClientFactory
- __OBJC_$_INSTANCE_METHODS_CCInstanceRecord
- __OBJC_$_INSTANCE_METHODS_CCProvenanceRecord
- __OBJC_$_INSTANCE_METHODS_CCSQLCommandJoin
- __OBJC_$_INSTANCE_VARIABLES_CCDataResourceWriter
- __OBJC_$_INSTANCE_VARIABLES_CCDatabaseUpdater
- __OBJC_$_INSTANCE_VARIABLES_CCDonateServicePriors
- __OBJC_$_INSTANCE_VARIABLES_CCInstanceRecord
- __OBJC_$_INSTANCE_VARIABLES_CCProvenanceRecord
- __OBJC_$_INSTANCE_VARIABLES_CCSQLCommandJoin
- __OBJC_$_PROP_LIST_CCDataResourceWriter
- __OBJC_$_PROP_LIST_CCDatabaseUpdater
- __OBJC_$_PROP_LIST_CCDonateServicePriors
- __OBJC_$_PROP_LIST_CCInstanceRecord
- __OBJC_$_PROP_LIST_CCProvenanceRecord
- __OBJC_$_PROP_LIST_CCSQLCommandJoin
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCDonateService
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCDonateServiceProvider
- __OBJC_$_PROTOCOL_METHOD_TYPES_CCDonateService
- __OBJC_$_PROTOCOL_METHOD_TYPES_CCDonateServiceProvider
- __OBJC_$_PROTOCOL_REFS_CCDonateServiceClient
- __OBJC_$_PROTOCOL_REFS_CCDonateServiceServer
- __OBJC_CLASS_PROTOCOLS_$_CCDonateServicePriors
- __OBJC_CLASS_PROTOCOLS_$_CCDonateXPCClient
- __OBJC_CLASS_PROTOCOLS_$_CCDonateXPCClientFactory
- __OBJC_CLASS_PROTOCOLS_$_CCInstanceRecord
- __OBJC_CLASS_PROTOCOLS_$_CCMutableSetChange
- __OBJC_CLASS_PROTOCOLS_$_CCProvenanceRecord
- __OBJC_CLASS_RO_$_CCDataResourceWriter
- __OBJC_CLASS_RO_$_CCDatabaseUpdater
- __OBJC_CLASS_RO_$_CCDonateServicePriors
- __OBJC_CLASS_RO_$_CCDonateXPCClient
- __OBJC_CLASS_RO_$_CCDonateXPCClientFactory
- __OBJC_CLASS_RO_$_CCInstanceRecord
- __OBJC_CLASS_RO_$_CCProvenanceRecord
- __OBJC_CLASS_RO_$_CCSQLCommandJoin
- __OBJC_LABEL_PROTOCOL_$_CCDonateService
- __OBJC_LABEL_PROTOCOL_$_CCDonateServiceClient
- __OBJC_LABEL_PROTOCOL_$_CCDonateServiceProvider
- __OBJC_LABEL_PROTOCOL_$_CCDonateServiceServer
- __OBJC_METACLASS_RO_$_CCDataResourceWriter
- __OBJC_METACLASS_RO_$_CCDatabaseUpdater
- __OBJC_METACLASS_RO_$_CCDonateServicePriors
- __OBJC_METACLASS_RO_$_CCDonateXPCClient
- __OBJC_METACLASS_RO_$_CCDonateXPCClientFactory
- __OBJC_METACLASS_RO_$_CCInstanceRecord
- __OBJC_METACLASS_RO_$_CCProvenanceRecord
- __OBJC_METACLASS_RO_$_CCSQLCommandJoin
- __OBJC_PROTOCOL_$_CCDonateService
- __OBJC_PROTOCOL_$_CCDonateServiceClient
- __OBJC_PROTOCOL_$_CCDonateServiceProvider
- __OBJC_PROTOCOL_$_CCDonateServiceServer
- __OBJC_PROTOCOL_REFERENCE_$_CCDonateServiceClient
- __OBJC_PROTOCOL_REFERENCE_$_CCDonateServiceServer
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorItEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
- __ZNSt3__119__shared_weak_count16__release_sharedB8ne200100Ev
- __ZNSt3__120__shared_ptr_emplaceINS_6vectorItNS_9allocatorItEEEENS2_IS4_EEE16__on_zero_sharedEv
- __ZNSt3__120__shared_ptr_emplaceINS_6vectorItNS_9allocatorItEEEENS2_IS4_EEE21__on_zero_shared_weakEv
- __ZNSt3__120__shared_ptr_emplaceINS_6vectorItNS_9allocatorItEEEENS2_IS4_EEED0Ev
- __ZNSt3__120__shared_ptr_emplaceINS_6vectorItNS_9allocatorItEEEENS2_IS4_EEED1Ev
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__16vectorItNS_9allocatorItEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorItNS_9allocatorItEEE7reserveEm
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- __ZTINSt3__120__shared_ptr_emplaceINS_6vectorItNS_9allocatorItEEEENS2_IS4_EEEE
- __ZTSNSt3__120__shared_ptr_emplaceINS_6vectorItNS_9allocatorItEEEENS2_IS4_EEEE
- __ZTVNSt3__120__shared_ptr_emplaceINS_6vectorItNS_9allocatorItEEEENS2_IS4_EEEE
- ___103-[CCSetDonation _remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke
- ___106-[CCDatabaseSetStateReader _createProvenanceSelectCommandFromDeviceRowIdToClockValues:type:state:columns:]_block_invoke
- ___106-[CCDatabaseSetStateReader _createProvenanceSelectCommandFromDeviceRowIdToClockValues:type:state:columns:]_block_invoke_2
- ___108-[CCDatabaseSetEnumerator enumerateAllSets:withOptions:setIdentifiers:descriptors:startAfterSet:usingBlock:]_block_invoke
- ___116-[CCDonateXPCClient remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:completion:]_block_invoke
- ___117-[CCDonateXPCClient beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:]_block_invoke
- ___125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke
- ___125+[CCSetDonation _setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:]_block_invoke_2
- ___125-[CCDataResourceReadAccess enumerateReadableSets:resourceOptions:setIdentifiers:descriptors:startAfterSet:sorted:usingBlock:]_block_invoke
- ___129-[CCDatabaseSetStateReader _resolveSequenceNumberRangesOfDeltaVector:appendToCriteria:seenStateVectorBuilder:deviceMapping:type:]_block_invoke
- ___129-[CCDatabaseSetStateReader _resolveSequenceNumberRangesOfDeltaVector:appendToCriteria:seenStateVectorBuilder:deviceMapping:type:]_block_invoke_2
- ___149-[CCDatabaseSetStateReader enumerateProvenanceRecordsForStateVector:withType:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:]_block_invoke
- ___150-[CCDatabaseUpdater _insertProvenanceForItemWithContentHash:contentSequenceNumber:metaContentSequenceNumber:instanceHash:onDeviceRowId:insertedRowId:]_block_invoke
- ___153-[CCDatabaseUpdater selectSourceItemIdHash:outLocalInstanceRowId:outProvenanceRowId:outInstanceHash:outContentHash:outContentSequenceNumber:isDuplicate:]_block_invoke
- ___37-[CCDonateXPCClient abortSetDonation]_block_invoke
- ___39-[CCDataResourceWriter removeResource:]_block_invoke
- ___42-[CCSetDonation _finishWithOptions:error:]_block_invoke
- ___43-[CCDatabaseUpdater selectAllDeviceRecords]_block_invoke
- ___43-[CCXPCClient _errorHandlerWithCompletion:]_block_invoke
- ___43-[CCXPCClient _failureHandlerWithResponse:]_block_invoke
- ___44-[CCDatabaseUpdater deleteAllLocalInstances]_block_invoke
- ___46-[CCDatabaseUpdater _selectLocalDeviceRecord:]_block_invoke
- ___52-[CCDatabaseUpdater compactContiguousRunsOfDeletes:]_block_invoke
- ___54-[CCDatabaseUpdater _insertDeviceSite:returningRowId:]_block_invoke
- ___55-[CCDataResourceWriter performMaintenance:shouldDefer:]_block_invoke
- ___59-[CCDonateXPCClient removeSourceItemIdentifier:completion:]_block_invoke
- ___60-[CCDataResourceWriter _didCompleteMaintenance:shouldDefer:]_block_invoke
- ___60-[CCDataResourceWriter submitDatabaseTransactionUsingBlock:]_block_invoke
- ___60-[CCXPCClient serviceThrowingRequest:completion:usingBlock:]_block_invoke
- ___62-[CCDataResourceWriter initializeDatabaseWithLocalDeviceSite:]_block_invoke
- ___64-[CCDatabaseUpdater _deleteSourceItemIdHash:outProvenanceRowId:]_block_invoke
- ___66-[CCDatabaseUpdater _selectMetaContentWithInstanceHash:outRecord:]_block_invoke
- ___66-[CCDonateXPCClient addItemsWithContents:metaContents:completion:]_block_invoke
- ___68-[CCXPCClient servicePriorsRespondingRequest:completion:usingBlock:]_block_invoke
- ___71-[CCDatabaseUpdater _selectLatestDeviceRecordWithDeviceUUID:outRecord:]_block_invoke
- ___72-[CCDonateXPCClient endSetDonationWithOptions:revisionToken:completion:]_block_invoke
- ___73-[CCDatabaseSetEnumerator allSetsWithOptions:itemType:descriptors:error:]_block_invoke
- ___74-[CCMaintenanceClient _performNightlyMaintenanceSynchronously:completion:]_block_invoke_2
- ___75-[CCDatabaseUpdater _selectDeviceRecords:withOptions:beyondExpirationDate:]_block_invoke
- ___75-[CCSerializedSetEnumerator allSetsWithOptions:itemType:descriptors:error:]_block_invoke
- ___78+[CCSetDonation deleteSetWithItemType:descriptors:serviceProvider:completion:]_block_invoke
- ___79-[CCDatabaseUpdater _selectProvenenceWithRowId:outInstanceHash:outContentHash:]_block_invoke
- ___84+[CCSetDonation fullSetDonationWithItemType:descriptors:serviceProvider:completion:]_block_invoke
- ___88-[CCDatabaseSetEnumerator enumerateAllSets:withOptions:itemType:descriptors:usingBlock:]_block_invoke
- ___90+[CCSetDonation remoteCRDTSetDonationWithItemType:descriptors:serviceProvider:completion:]_block_invoke
- ___90-[CCSerializedSetEnumerator enumerateAllSets:withOptions:itemType:descriptors:usingBlock:]_block_invoke
- ___91+[CCSetDonation incrementalSetDonationWithItemType:descriptors:serviceProvider:completion:]_block_invoke
- ___96-[CCDatabaseUpdater _tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:]_block_invoke
- ___96-[CCDatabaseUpdater selectProvenanceWithContentSequenceNumber:onDeviceRowId:outProvenanceRowId:]_block_invoke
- ____sharedXPCClientFactory_block_invoke
- ___block_descriptor_32_e45_v24?0"NSObject<CCDonateService>"8?<v?S>16l
- ___block_descriptor_32_e49_B24?0"NSObject<CCDatabaseReadWriteAccess>"8^Q16l
- ___block_descriptor_32_e66_v24?0"NSObject<CCMaintenanceServerProtocol>"8?<v?"NSError">16l
- ___block_descriptor_40_e8_32bs_e35_v24?0"CCSetDonation"8"NSError"16l
- ___block_descriptor_40_e8_32bs_e39_v24?0"CCFullSetDonation"8"NSError"16l
- ___block_descriptor_40_e8_32bs_e8_v12?0S8l
- ___block_descriptor_40_e8_32r_e32_v24?0"CCProvenanceRecord"8^B16l
- ___block_descriptor_40_e8_32r_e35_v24?0"CCSetDonation"8"NSError"16l
- ___block_descriptor_40_e8_32r_e8_v12?0S8l
- ___block_descriptor_40_e8_32s_e45_v24?0"NSObject<CCDonateService>"8?<v?S>16l
- ___block_descriptor_40_e8_32s_e54_v24?0"NSObject<CCSetChangeRelayProtocol>"8?<v?S>16l
- ___block_descriptor_40_e8_32s_e58_v24?0"NSObject<CCSetStoreAdminServiceServer>"8?<v?S>16l
- ___block_descriptor_42_e8_32bs_e5_v8?0l
- ___block_descriptor_42_e8_32s_e45_v24?0"NSObject<CCDonateService>"8?<v?S>16l
- ___block_descriptor_42_e8_32w_e5_v8?0l
- ___block_descriptor_48_e8_32bs40r_e49_B24?0"NSObject<CCDatabaseReadWriteAccess>"8^Q16l
- ___block_descriptor_48_e8_32r40r_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
- ___block_descriptor_48_e8_32s40bs_e5_v8?0l
- ___block_descriptor_48_e8_32s40s_e44_B32?0"NSObject<CCDatabaseRecord>"8^16^B24l
- ___block_descriptor_48_e8_32s40s_e45_v24?0"NSObject<CCDonateService>"8?<v?S>16l
- ___block_descriptor_48_e8_32s40s_e59_"CCSQLCommandCriterion"28?0"NSNumber"8"NSIndexSet"16C24l
- ___block_descriptor_50_e8_32s40bs_e32_v24?0"CCProvenanceRecord"8^B16l
- ___block_descriptor_56_e8_32r40r48r_e38_v16?0"NSObject<CCDatabaseValueRow>"8l
- ___block_descriptor_56_e8_32s40bs48r_e5_v8?0l
- ___block_descriptor_56_e8_32s40r48r_e5_v8?0l
- ___block_descriptor_56_e8_32s40s48r_e5_v8?0l
- ___block_descriptor_56_e8_32s40s48s_e62_v48?0"CKDistributedSiteIdentifier"8{_NSRange=QQ}16C32C36^B40l
- ___block_descriptor_57_e8_32s40s48s_e24_v32?0{_NSRange=QQ}8^B24l
- ___block_descriptor_57_e8_32s40s48s_e44_v32?0"NSNumber"8"NSMutableIndexSet"16^B24l
- ___block_descriptor_60_e8_32s40s_e70_v24?0"NSObject<CCDonateService>"8?<v?Sq"CCDonateServicePriors">16l
- ___block_descriptor_64_e8_32s40bs48r56r_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48s56s_e62_v48?0"CKDistributedSiteIdentifier"8{_NSRange=QQ}16C32C36^B40l
- ___block_descriptor_66_e8_32s40s48s56s_e45_v24?0"NSObject<CCDonateService>"8?<v?S>16l
- ___block_descriptor_72_e8_32s40bs48r56r64r_e28_v24?0"CCDataResource"8^B16l
- ___block_descriptor_74_e8_32s40s48s56bs64r_e37_v28?0S8q12"CCDonateServicePriors"20l
- ___block_descriptor_80_e8_32r40r48r56r64r72r_e46_B32?0"NSObject<CCDatabaseValueRow>"8^16^B24l
- ___block_descriptor_80_e8_32s40s48bs56r64w_e5_v8?0l
- ___block_descriptor_84_e8_32s40s48s56bs64r_e5_v8?0l
- ___copy_helper_block_e8_32r40r48r
- ___copy_helper_block_e8_32r40r48r56r64r72r
- ___copy_helper_block_e8_32s40b48r56r
- ___copy_helper_block_e8_32s40s48b56r64w
- ___copy_helper_block_e8_32s40s48s56b64r
- ___destroy_helper_block_e8_32r40r48r
- ___destroy_helper_block_e8_32r40r48r56r64r72r
- ___destroy_helper_block_e8_32s40s48s56r64w
- ___destroy_helper_block_e8_32s40s48s56s64r
- __block_literal_global.207
- __sharedXPCClientFactory
- _dispatch_after
- _dispatch_time
- _objc_msgSend$_addItem:error:
- _objc_msgSend$_cleanupDatabaseIfRequired
- _objc_msgSend$_clearTombstoneStatus:
- _objc_msgSend$_computeUniqueHash
- _objc_msgSend$_createDatabaseWithLocalDeviceSite:
- _objc_msgSend$_createProvenanceSelectCommandFromDeviceRowIdToClockValues:type:state:columns:
- _objc_msgSend$_createTableWithRecordClass:error:
- _objc_msgSend$_deleteDeviceRowId:
- _objc_msgSend$_deleteSourceItemIdHash:outProvenanceRowId:
- _objc_msgSend$_didCompleteMaintenance:shouldDefer:
- _objc_msgSend$_enumerateLocalInstancesSelectingOnlyUnmodified:usingBlock:
- _objc_msgSend$_errorHandlerWithCompletion:
- _objc_msgSend$_executeDatabaseTransactionUsingBlock:
- _objc_msgSend$_expireAndTombstoneAllProvenanceForDeviceRowId:
- _objc_msgSend$_expireDeviceRowId:
- _objc_msgSend$_failureHandlerWithResponse:
- _objc_msgSend$_finishWithOptions:error:
- _objc_msgSend$_incrementCachedIntegerWithKey:
- _objc_msgSend$_incrementLocalDeltaGeneration
- _objc_msgSend$_insertContent:contentHash:outExists:
- _objc_msgSend$_insertContent:contentHash:outSequenceNumber:
- _objc_msgSend$_insertDeviceSite:returningRowId:
- _objc_msgSend$_insertLocalInstanceForItemWithSourceItemIdHash:provenanceRowId:
- _objc_msgSend$_insertMetaContent:instanceHash:outSequenceNumber:outIsDuplicate:
- _objc_msgSend$_insertNewProvenanceAndTombstonePriorProvenanceRow:outInsertedProvenanceRowId:instanceHash:contentHash:contentSequenceNumber:metaContentSequenceNumber:contentChanged:
- _objc_msgSend$_insertProvenanceForItemWithContentHash:contentSequenceNumber:metaContentSequenceNumber:instanceHash:onDeviceRowId:insertedRowId:
- _objc_msgSend$_isDefaultPersonaRequestingUserResource:
- _objc_msgSend$_loadDatabase:
- _objc_msgSend$_persistCachedIntegers
- _objc_msgSend$_persistDateWithDeltaProduced:isFullSet:
- _objc_msgSend$_persistRevisionTokenIfNotNil:
- _objc_msgSend$_produceSelectClauseWithTableName:columnNames:count:
- _objc_msgSend$_remoteObjectProxy:errorCompletion:
- _objc_msgSend$_remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:
- _objc_msgSend$_removeResource:
- _objc_msgSend$_resolveSequenceNumberRangesOfDeltaVector:appendToCriteria:seenStateVectorBuilder:deviceMapping:type:
- _objc_msgSend$_selectDeviceRecords:withOptions:beyondExpirationDate:
- _objc_msgSend$_selectLatestDeviceRecordWithDeviceUUID:outRecord:
- _objc_msgSend$_selectLocalDeviceProvenenceWithContentHash:outSequenceNumber:
- _objc_msgSend$_selectLocalDeviceRecord:
- _objc_msgSend$_selectLocalInstanceCount:
- _objc_msgSend$_selectLocalSourcePersistedValuesOutVersion:outValidityHash:outRevisionToken:outDonationDate:outFullSetDonationDate:
- _objc_msgSend$_selectMetaContentWithInstanceHash:outRecord:
- _objc_msgSend$_selectPersistedValueForKey:outValue:valueClass:
- _objc_msgSend$_selectProvenanceWithContentHash:outLocalInstancePresent:outRemoteContentPresent:
- _objc_msgSend$_setDonationWithItemType:descriptors:version:validity:options:serviceProvider:queue:timeoutNanos:completion:
- _objc_msgSend$_shouldEnumerateContainer:
- _objc_msgSend$_temporaryDirectoryURLWithError:
- _objc_msgSend$_tombstoneMetaContentWithProvenanceRowId:tombstoneContentIfNoLongerPresent:
- _objc_msgSend$_tombstoneProvenanceRowsForExpiredDeviceRowId:
- _objc_msgSend$_tombstoneResource:
- _objc_msgSend$_updateDeviceRowId:deltaGeneration:expirationDate:
- _objc_msgSend$_updateLocalInstanceRowId:provenanceRowId:
- _objc_msgSend$_updateLocalSourceVersion:localSourceValidityHash:
- _objc_msgSend$_upsertInteger:forKey:
- _objc_msgSend$_upsertInteger:forKey:skipIfNil:
- _objc_msgSend$_writeRecordWithKey:stringValue:integerValue:dataValue:onConflictType:
- _objc_msgSend$_writeRecordWithKey:stringValue:integerValue:dataValue:onConflictType:database:error:
- _objc_msgSend$abortSetDonation
- _objc_msgSend$addItemsWithContents:metaContents:completion:
- _objc_msgSend$allSetsWithOptions:itemType:descriptors:error:
- _objc_msgSend$appendAddedDevices:
- _objc_msgSend$appendAddedLocalInstances:
- _objc_msgSend$appendAllDevices:
- _objc_msgSend$appendAllLocalInstances:
- _objc_msgSend$appendRemovedDevices:
- _objc_msgSend$appendRemovedLocalInstances:
- _objc_msgSend$beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:
- _objc_msgSend$beginTransactionWithError:
- _objc_msgSend$cleanup:
- _objc_msgSend$clearTombstoneStatus:
- _objc_msgSend$client
- _objc_msgSend$compactContiguousRunsOfDeletes:
- _objc_msgSend$connectionToDatabaseAtURL:dataProtectionClass:openMode:accessAssertion:
- _objc_msgSend$containsChangesAfterDeduplication
- _objc_msgSend$containsContentHash:
- _objc_msgSend$contentSequenceNumberEndOfRun
- _objc_msgSend$criterionWithColumnName:INSubQuery:
- _objc_msgSend$criterionWithColumnName:ISColumnValue:
- _objc_msgSend$criterionWithColumnName:ISNOTColumnValue:
- _objc_msgSend$criterionWithNOTSubCriteria:
- _objc_msgSend$defaultDataProtectionClass
- _objc_msgSend$deleteContentRecordsNoLongerReferencedByAnyProvenanceRecord
- _objc_msgSend$deleteExpiredRemoteDeviceState:shouldTombstoneSet:
- _objc_msgSend$deleteSetWithItemType:descriptors:serviceProvider:completion:
- _objc_msgSend$deleteSourceItemIdHash:
- _objc_msgSend$donationWithName:itemType:service:errorCode:priors:
- _objc_msgSend$endSetDonationWithOptions:revisionToken:completion:
- _objc_msgSend$enumerateAllSets:withOptions:itemType:descriptors:usingBlock:
- _objc_msgSend$enumerateAllSets:withOptions:itemType:usingBlock:
- _objc_msgSend$enumerateAllSets:withOptions:setIdentifiers:descriptors:startAfterSet:usingBlock:
- _objc_msgSend$enumerateProvenanceRecordsForStateVector:withType:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:
- _objc_msgSend$enumerateReadableSets:resourceOptions:setIdentifiers:descriptors:startAfterSet:sorted:usingBlock:
- _objc_msgSend$failureCode
- _objc_msgSend$fullSetDonationWithItemType:descriptors:completion:
- _objc_msgSend$fullSetDonationWithItemType:descriptors:serviceProvider:completion:
- _objc_msgSend$hasDatavaultEntitlement
- _objc_msgSend$incrementRowsModified:database:
- _objc_msgSend$incrementalSetDonationWithItemType:descriptors:completion:
- _objc_msgSend$incrementalSetDonationWithItemType:descriptors:serviceProvider:completion:
- _objc_msgSend$incrementalSetDonationWithItemType:descriptors:version:validity:serviceProvider:completion:
- _objc_msgSend$initWithAssertionOverride:
- _objc_msgSend$initWithDataResource:accessAssertion:
- _objc_msgSend$initWithDatabase:request:
- _objc_msgSend$initWithJoinType:joinTables:
- _objc_msgSend$initWithName:itemType:service:errorCode:priors:flushThreshold:
- _objc_msgSend$initWithPath:accessPermission:threadingMode:dataProtectionClass:databaseOptions:
- _objc_msgSend$initWithProvenance:contentData:metaContentData:
- _objc_msgSend$initWithRemoteObjectInterface:exportedInterface:connection:clientId:interruptionCode:invalidationCode:useCase:
- _objc_msgSend$initWithRemoteObjectInterface:exportedInterface:serviceName:clientId:interruptionCode:invalidationCode:useCase:
- _objc_msgSend$initWithRemoteObjectXPCInterface:exportedXPCInterface:connection:clientId:interruptionCode:invalidationCode:useCase:
- _objc_msgSend$initWithSharedIdentifier:instanceIdentifier:content:metaContent:
- _objc_msgSend$initWithSharedItem:changeType:
- _objc_msgSend$initWithTable:joinCriterion:
- _objc_msgSend$initializeDatabaseWithLocalDeviceSite:
- _objc_msgSend$interruptionCode
- _objc_msgSend$intersectsSet:
- _objc_msgSend$joinTables
- _objc_msgSend$metaContentSequenceNumberEndOfRun
- _objc_msgSend$minusSet:
- _objc_msgSend$modified
- _objc_msgSend$performMaintenance:shouldDefer:
- _objc_msgSend$prepareWithError:
- _objc_msgSend$protocol
- _objc_msgSend$provenance
- _objc_msgSend$provenanceRowId
- _objc_msgSend$purgeTombstonedResources:
- _objc_msgSend$registerLocalDeviceSite:
- _objc_msgSend$remoteObjectInterface
- _objc_msgSend$remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:completion:
- _objc_msgSend$removeResource:
- _objc_msgSend$removeSourceItemIdentifier:completion:
- _objc_msgSend$selectFromTableWithName:columns:count:join:criterion:order:limit:offset:
- _objc_msgSend$selectRowsModifiedCountInDatabase:error:
- _objc_msgSend$servicePriorsRespondingRequest:completion:usingBlock:
- _objc_msgSend$serviceRequest:completion:usingBlock:
- _objc_msgSend$serviceThrowingRequest:completion:usingBlock:
- _objc_msgSend$setFailureCode:
- _objc_msgSend$setJoinWithType:tables:
- _objc_msgSend$setSharedItemChangeType:
- _objc_msgSend$terminateConnection:
- _objc_msgSend$timeIntervalSinceReferenceDate
- _objc_msgSend$uniqueHash
- _objc_msgSend$unsignedShortValue
- _objc_msgSend$updaterForDatabase:
- _objc_msgSend$upsertLastMaintenanceDate:database:error:
- _objc_msgSend$upsertRowsModified:database:error:
- _objc_retainAutoreleaseReturnValue
- _sharedXPCClientFactory.cold.1
- _sharedXPCClientFactory.onceToken
- _sharedXPCClientFactory.sharedFactory
- block_copy_helper.44
- block_descriptor.46
- block_destroy_helper.45
- get_type_metadata 15Synchronization5MutexVySbG.11
- objectdestroy.14Tm

```
