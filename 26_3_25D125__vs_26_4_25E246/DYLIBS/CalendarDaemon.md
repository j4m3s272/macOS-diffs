## CalendarDaemon

> `/System/Library/PrivateFrameworks/CalendarDaemon.framework/Versions/A/CalendarDaemon`

```diff

-1224.3.1.0.0
-  __TEXT.__text: 0x7904c
-  __TEXT.__auth_stubs: 0x3550
-  __TEXT.__objc_methlist: 0x60fc
-  __TEXT.__cstring: 0x7030
-  __TEXT.__const: 0x160
-  __TEXT.__oslogstring: 0x8262
-  __TEXT.__gcc_except_tab: 0x1d00
+1224.4.12.0.0
+  __TEXT.__text: 0x7dde8
+  __TEXT.__auth_stubs: 0x3580
+  __TEXT.__objc_methlist: 0x6604
+  __TEXT.__cstring: 0x732d
+  __TEXT.__const: 0x180
+  __TEXT.__oslogstring: 0x8b67
+  __TEXT.__gcc_except_tab: 0x1d08
   __TEXT.__dlopen_cstrs: 0xc0
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0x1b20
-  __TEXT.__objc_classname: 0x1444
-  __TEXT.__objc_methname: 0xe67a
-  __TEXT.__objc_methtype: 0x68f5
-  __TEXT.__objc_stubs: 0x9700
-  __DATA_CONST.__got: 0x960
-  __DATA_CONST.__const: 0x550
-  __DATA_CONST.__objc_classlist: 0x3f0
+  __TEXT.__unwind_info: 0x1ce0
+  __TEXT.__objc_classname: 0x1497
+  __TEXT.__objc_methname: 0xf676
+  __TEXT.__objc_methtype: 0x6e29
+  __TEXT.__objc_stubs: 0xa0a0
+  __DATA_CONST.__got: 0x970
+  __DATA_CONST.__const: 0x568
+  __DATA_CONST.__objc_classlist: 0x408
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x1c0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3070
+  __DATA_CONST.__objc_selrefs: 0x3318
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x2a0
+  __DATA_CONST.__objc_superrefs: 0x2b8
   __DATA_CONST.__objc_arraydata: 0x350
-  __AUTH_CONST.__auth_got: 0x1ab8
+  __AUTH_CONST.__auth_got: 0x1ad0
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x25a0
-  __AUTH_CONST.__cfstring: 0x7960
-  __AUTH_CONST.__objc_const: 0xc110
+  __AUTH_CONST.__const: 0x2740
+  __AUTH_CONST.__cfstring: 0x7bc0
+  __AUTH_CONST.__objc_const: 0xc868
   __AUTH_CONST.__objc_intobj: 0x468
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0xf78
+  __AUTH.__objc_data: 0x1068
   __AUTH.__data: 0xa50
-  __DATA.__objc_ivar: 0x798
+  __DATA.__objc_ivar: 0x808
   __DATA.__data: 0x16c8
-  __DATA.__bss: 0x130
+  __DATA.__bss: 0x140
   __DATA_DIRTY.__objc_data: 0x17e8
-  __DATA_DIRTY.__bss: 0x1a8
+  __DATA_DIRTY.__bss: 0x198
   __DATA_DIRTY.__common: 0x30
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 75AA61BC-F8F9-392F-9DA7-2BBB2F9FB4B8
-  Functions: 2206
-  Symbols:   6770
+  UUID: 9B979613-0E46-31B4-9675-2E68622C10D7
+  Functions: 2343
+  Symbols:   7080
   CStrings:  0
 
Symbols:
+ +[CADDatabaseConnectionPoolManager defaultManager]
+ +[CADDatabaseConnectionPoolManager defaultManager].cold.1
+ +[CADIndexState fullReindexState]
+ +[CADIndexState incrementalState]
+ +[CADIndexState reindexingCalendarsStateWithDeleteBeforeIndexing:]
+ +[CADIndexState reindexingEventsStateWithDatabase:lastProcessedRowID:]
+ +[CADSpotlightIndexer _spotlightDomainIDWithBundleID:personaID:storeID:calendarID:eventID:forIndexedEntityType:]
+ +[CADSpotlightIndexer _spotlightDomainIDWithBundleID:personaID:storeID:calendarID:eventID:forIndexedEntityType:].cold.1
+ +[CADSpotlightIndexer _typeLabelsForReindexingEvents:calendars:]
+ +[CADSpotlightIndexer expectedClientState]
+ +[CADSpotlightIndexer spotlightUniqueIDForCalendar:]
+ +[CADSpotlightIndexer spotlightUniqueIDForEvent:occurrenceDate:]
+ +[CADSpotlightUpsertContext _sendSpotlightUpdates:deletes:toIndex:]
+ -[CADCoreSpotlightIndex fetchLastClientStateWithCompletionHandler:]
+ -[CADCoreSpotlightIndex reportDonationProgressWithAllKnownItems:itemsNeedingDonation:completionHandler:]
+ -[CADCoreSpotlightIndexProvider donateCalendars]
+ -[CADDatabaseInitializationOptions(Internal) databaseInitializationConfig]
+ -[CADDatabaseInitializationOptions(Internal) initWithDatabaseConfiguration:]
+ -[CADDatabaseInitializationOptions(Internal) purifyOptions]
+ -[CADDatabaseInitializationOptions(Internal) validOptionsForConnection:]
+ -[CADFullLoggingSpotlightIndex fetchLastClientStateWithCompletionHandler:]
+ -[CADFullLoggingSpotlightIndex reportDonationProgressWithAllKnownItems:itemsNeedingDonation:completionHandler:]
+ -[CADFullLoggingSpotlightIndexProvider donateCalendars]
+ -[CADIndexState description]
+ -[CADIndexState hash]
+ -[CADIndexState initWithData:]
+ -[CADIndexState initWithState:databaseID:lastProcessedRowID:deleteBeforeIndexing:]
+ -[CADIndexState isEqual:]
+ -[CADIndexState isReindexing]
+ -[CADIndexState redactedDescription]
+ -[CADIndexState reindexingCalendarsDeleteBeforeIndexing]
+ -[CADIndexState reindexingEventsDatabaseID]
+ -[CADIndexState reindexingEventsLastProcessedRowID]
+ -[CADIndexState serializedData]
+ -[CADIndexState state]
+ -[CADMockSpotlightIndex fetchLastClientStateWithCompletionHandler:]
+ -[CADMockSpotlightIndex reportDonationProgressWithAllKnownItems:itemsNeedingDonation:completionHandler:]
+ -[CADMockSpotlightIndexProvider _incrementAndCheckIfShouldFailCall]
+ -[CADMockSpotlightIndexProvider batchAPIMisuseCallback]
+ -[CADMockSpotlightIndexProvider clientState]
+ -[CADMockSpotlightIndexProvider donateCalendars]
+ -[CADMockSpotlightIndexProvider itemsInIndexPassingTest:]
+ -[CADMockSpotlightIndexProvider setBatchAPIMisuseCallback:]
+ -[CADMockSpotlightIndexProvider setClientState:]
+ -[CADMockSpotlightIndexProvider setDonateCalendars:]
+ -[CADSpotlightDefaults .cxx_destruct]
+ -[CADSpotlightDefaults dataPreferenceValueForKey:]
+ -[CADSpotlightDefaults datePreferenceValueForKey:]
+ -[CADSpotlightDefaults initWithDefaults:]
+ -[CADSpotlightDefaults init]
+ -[CADSpotlightDefaults intPreferenceValueForKey:]
+ -[CADSpotlightDefaults lastABCReport]
+ -[CADSpotlightDefaults lastReindexStartDate]
+ -[CADSpotlightDefaults lastSpotlightIndexCalendarsVersion]
+ -[CADSpotlightDefaults lastSpotlightIndexEventsVersion]
+ -[CADSpotlightDefaults reindexState]
+ -[CADSpotlightDefaults reindexesStartedWithoutProgress]
+ -[CADSpotlightDefaults reindexingInProgress]
+ -[CADSpotlightDefaults setLastABCReport:]
+ -[CADSpotlightDefaults setLastABCReportAtDate:]
+ -[CADSpotlightDefaults setLastReindexStartDate:]
+ -[CADSpotlightDefaults setLastSpotlightIndexCalendarsVersion:]
+ -[CADSpotlightDefaults setLastSpotlightIndexEventsVersion:]
+ -[CADSpotlightDefaults setReindexState:]
+ -[CADSpotlightDefaults setReindexesStartedWithoutProgress:]
+ -[CADSpotlightIndexer _addCommonCalendarAttributesToSet:forCalendar:]
+ -[CADSpotlightIndexer _advanceReindexingWithState:]
+ -[CADSpotlightIndexer _advanceReindexingWithState:].cold.1
+ -[CADSpotlightIndexer _checkForAndReportPastSpotlightMigrationErrorsAndReindexIfNeeded]
+ -[CADSpotlightIndexer _checkForAndReportPastSpotlightMigrationErrorsAndReindexIfNeeded].cold.1
+ -[CADSpotlightIndexer _commonReindexPreambleWithState:]
+ -[CADSpotlightIndexer _commonReindexPreambleWithState:].cold.1
+ -[CADSpotlightIndexer _continueReindexWithState:]
+ -[CADSpotlightIndexer _continueReindexWithState:].cold.1
+ -[CADSpotlightIndexer _continueReindexWithState:].cold.2
+ -[CADSpotlightIndexer _continueReindexWithState:].cold.3
+ -[CADSpotlightIndexer _continueReindexWithState:].cold.4
+ -[CADSpotlightIndexer _continueReindexWithState:].cold.5
+ -[CADSpotlightIndexer _continueReindexWithState:].cold.6
+ -[CADSpotlightIndexer _countTotalSpotlightDonationItems]
+ -[CADSpotlightIndexer _deleteEverythingFromSpotlightForFullReindex]
+ -[CADSpotlightIndexer _deleteEverythingFromSpotlightForFullReindex].cold.1
+ -[CADSpotlightIndexer _deleteFromIndex:index:]
+ -[CADSpotlightIndexer _enumerateDatabasesWithBlockingCalls:]
+ -[CADSpotlightIndexer _enumerateDatabasesWithoutBlockingCalls:]
+ -[CADSpotlightIndexer _fullCalendarsReindexWithDeleteFirst:]
+ -[CADSpotlightIndexer _fullCalendarsReindexWithDeleteFirst:].cold.1
+ -[CADSpotlightIndexer _fullReindexOfEvents:calendars:withReason:]
+ -[CADSpotlightIndexer _fullReindexOfEvents:calendars:withReason:].cold.1
+ -[CADSpotlightIndexer _fullReindexOfEvents:calendars:withReason:].cold.2
+ -[CADSpotlightIndexer _fullReindexOfEvents:calendars:withReason:].cold.3
+ -[CADSpotlightIndexer _incrementalReindexEventsWithState:]
+ -[CADSpotlightIndexer _loadCurrentReindexState]
+ -[CADSpotlightIndexer _nextDatabaseIDAfterDatabaseID:]
+ -[CADSpotlightIndexer _personaID:]
+ -[CADSpotlightIndexer _personaID:].cold.1
+ -[CADSpotlightIndexer _pushBatchedUpdatesForEventsWithUUIDs:calendarsWithUUIDs:database:personaID:deleteBeforeInserting:]
+ -[CADSpotlightIndexer _pushUpdatesForEventsWithUUIDs:calendarsWithUUIDs:database:personaID:deleteBeforeInserting:]
+ -[CADSpotlightIndexer _pushUpdatesForEventsWithUUIDs:calendarsWithUUIDs:inBatchesOf:database:personaID:deleteBeforeInserting:]
+ -[CADSpotlightIndexer _pushUpdatesForEventsWithUUIDs:calendarsWithUUIDs:inBatchesOf:database:personaID:deleteBeforeInserting:].cold.1
+ -[CADSpotlightIndexer _reportDonationCountWithAllKnownItems:itemsNeedingDonation:]
+ -[CADSpotlightIndexer _reportDonationProgressForChange]
+ -[CADSpotlightIndexer _resumeQueue]
+ -[CADSpotlightIndexer _saveIndexState:]
+ -[CADSpotlightIndexer _spotlightItemAttributesForCalendar:]
+ -[CADSpotlightIndexer _spotlightItemAttributesForEvent:]
+ -[CADSpotlightIndexer _startPendingReindexIfAllowed]
+ -[CADSpotlightIndexer _updateRetryReindexDate]
+ -[CADSpotlightIndexer _upsertCalendar:withDomainID:context:]
+ -[CADSpotlightIndexer _upsertCalendar:withDomainID:context:].cold.1
+ -[CADSpotlightIndexer _upsertCalendar:withDomainID:context:].cold.2
+ -[CADSpotlightIndexer _upsertEvent:withDomainID:context:]
+ -[CADSpotlightIndexer _upsertEvent:withDomainID:context:].cold.1
+ -[CADSpotlightIndexer _upsertEvent:withDomainID:context:].cold.2
+ -[CADSpotlightIndexer _upsertToIndex:inDatabase:personaID:deleteBeforeInserting:index:]
+ -[CADSpotlightIndexer addToDomainIdsToDelete:forChangeDict:entityType:database:personaID:donateCalendars:]
+ -[CADSpotlightIndexer addToDomainIdsToDelete:forChangeDict:entityType:database:personaID:donateCalendars:].cold.1
+ -[CADSpotlightIndexer addToDomainIdsToDelete:forChangeDict:entityType:database:personaID:donateCalendars:].cold.2
+ -[CADSpotlightIndexer addToEntitiesToIndex:forChangeDict:entityType:modifiedObjectID:database:donateCalendars:]
+ -[CADSpotlightIndexer addToEntitiesToIndex:forChangeDict:entityType:modifiedObjectID:database:donateCalendars:].cold.1
+ -[CADSpotlightIndexer dealloc]
+ -[CADSpotlightIndexer now]
+ -[CADSpotlightIndexer protectedDataAvailable]
+ -[CADSpotlightIndexer setNow:]
+ -[CADSpotlightMockDefaults setObjectCallback]
+ -[CADSpotlightMockDefaults setSetObjectCallback:]
+ -[CADSpotlightUpsertContext .cxx_destruct]
+ -[CADSpotlightUpsertContext addIdToRemove:]
+ -[CADSpotlightUpsertContext addItemToIndex:]
+ -[CADSpotlightUpsertContext database]
+ -[CADSpotlightUpsertContext deleteBeforeInserting]
+ -[CADSpotlightUpsertContext donateCalendars]
+ -[CADSpotlightUpsertContext flushBatch]
+ -[CADSpotlightUpsertContext index]
+ -[CADSpotlightUpsertContext initWithDatabase:indexProvider:personaID:deleteBeforeInserting:recordCount:batchSize:index:]
+ -[CADSpotlightUpsertContext isBatchFull]
+ -[CADSpotlightUpsertContext nlCalendarID]
+ -[CADSpotlightUpsertContext now]
+ -[CADSpotlightUpsertContext oneYearFromNow]
+ -[CADSpotlightUpsertContext personaID]
+ -[CADSpotlightUpsertContext sixMonthsFromNow]
+ GCC_except_table111
+ GCC_except_table127
+ GCC_except_table16
+ GCC_except_table41
+ GCC_except_table50
+ GCC_except_table56
+ GCC_except_table59
+ GCC_except_table63
+ GCC_except_table82
+ OBJC_IVAR_$_CADIndexState._reindexingCalendarsDeleteBeforeIndexing
+ OBJC_IVAR_$_CADIndexState._reindexingEventsDatabaseID
+ OBJC_IVAR_$_CADIndexState._reindexingEventsLastProcessedRowID
+ OBJC_IVAR_$_CADIndexState._state
+ OBJC_IVAR_$_CADMockSpotlightIndex._needsReindex
+ OBJC_IVAR_$_CADMockSpotlightIndexProvider._batchAPIMisuseCallback
+ OBJC_IVAR_$_CADMockSpotlightIndexProvider._clientState
+ OBJC_IVAR_$_CADMockSpotlightIndexProvider._donateCalendars
+ OBJC_IVAR_$_CADSpotlightDefaults._lastABCReport
+ OBJC_IVAR_$_CADSpotlightDefaults._spotlightDefaults
+ OBJC_IVAR_$_CADSpotlightIndexer._dbConnectionProvider
+ OBJC_IVAR_$_CADSpotlightIndexer._donationLock
+ OBJC_IVAR_$_CADSpotlightIndexer._now
+ OBJC_IVAR_$_CADSpotlightIndexer._personaIDCache
+ OBJC_IVAR_$_CADSpotlightIndexer._poolConfig
+ OBJC_IVAR_$_CADSpotlightIndexer._resumed
+ OBJC_IVAR_$_CADSpotlightIndexer._retryReindexDate
+ OBJC_IVAR_$_CADSpotlightMockDefaults._setObjectCallback
+ OBJC_IVAR_$_CADSpotlightUpsertContext._batchSize
+ OBJC_IVAR_$_CADSpotlightUpsertContext._database
+ OBJC_IVAR_$_CADSpotlightUpsertContext._deleteBeforeInserting
+ OBJC_IVAR_$_CADSpotlightUpsertContext._donateCalendars
+ OBJC_IVAR_$_CADSpotlightUpsertContext._idsToRemove
+ OBJC_IVAR_$_CADSpotlightUpsertContext._index
+ OBJC_IVAR_$_CADSpotlightUpsertContext._itemsToIndex
+ OBJC_IVAR_$_CADSpotlightUpsertContext._nlCalendarID
+ OBJC_IVAR_$_CADSpotlightUpsertContext._now
+ OBJC_IVAR_$_CADSpotlightUpsertContext._oneYearFromNow
+ OBJC_IVAR_$_CADSpotlightUpsertContext._personaID
+ OBJC_IVAR_$_CADSpotlightUpsertContext._sixMonthsFromNow
+ _CalDatabaseCopyCalendarWithUUID
+ _CalDatabaseCopyEventUUIDsBatched
+ _CalDatabaseGetChangeCountForClientExcludingDeletes
+ _CalDatabaseGetCountOfCalendarsInStore
+ _CalEventCopyUUID
+ _CalPassthroughSpotlightAttributes
+ _OBJC_CLASS_$_CADIndexState
+ _OBJC_CLASS_$_CADSpotlightDefaults
+ _OBJC_CLASS_$_CADSpotlightUpsertContext
+ _OBJC_CLASS_$_CSDonationProgress
+ _OBJC_METACLASS_$_CADIndexState
+ _OBJC_METACLASS_$_CADSpotlightDefaults
+ _OBJC_METACLASS_$_CADSpotlightUpsertContext
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __104-[CADCoreSpotlightIndex reportDonationProgressWithAllKnownItems:itemsNeedingDonation:completionHandler:]_block_invoke.cold.1
+ __105-[CADXPCImplementation(CADEventOperationGroup) CADOccurrenceCacheGetOccurrencesForCalendars:onDay:reply:]_block_invoke.30
+ __119-[CADSpotlightIndexer initWithDatabaseConfiguration:spotlightIndexProvider:spotlightDefaults:spotlightEntityAnnotator:]_block_invoke.14
+ __46-[CADSpotlightIndexer _deleteFromIndex:index:]_block_invoke.183
+ __46-[CADSpotlightIndexer _deleteFromIndex:index:]_block_invoke.183.cold.1
+ __46-[CADSpotlightIndexer _deleteFromIndex:index:]_block_invoke.cold.1
+ __49-[CADSpotlightIndexer _continueReindexWithState:]_block_invoke.cold.1
+ __56-[CADSpotlightIndexer _spotlightItemAttributesForEvent:]_block_invoke.cold.1
+ __58-[CADSpotlightIndexer _incrementalReindexEventsWithState:]_block_invoke_2.cold.1
+ __58-[CADSpotlightIndexer _incrementalReindexEventsWithState:]_block_invoke_2.cold.2
+ __60-[CADSpotlightIndexer _fullCalendarsReindexWithDeleteFirst:]_block_invoke.128
+ __60-[CADSpotlightIndexer _fullCalendarsReindexWithDeleteFirst:]_block_invoke.135
+ __60-[CADSpotlightIndexer _fullCalendarsReindexWithDeleteFirst:]_block_invoke_2.136
+ __60-[CADSpotlightIndexer _fullCalendarsReindexWithDeleteFirst:]_block_invoke_2.cold.1
+ __60-[CADSpotlightIndexer _fullCalendarsReindexWithDeleteFirst:]_block_invoke_2.cold.2
+ __67+[CADSpotlightUpsertContext _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.437
+ __67+[CADSpotlightUpsertContext _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.437.cold.1
+ __67+[CADSpotlightUpsertContext _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.443
+ __67+[CADSpotlightUpsertContext _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.443.cold.1
+ __67+[CADSpotlightUpsertContext _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.cold.1
+ __82-[CADSpotlightIndexer _reportDonationCountWithAllKnownItems:itemsNeedingDonation:]_block_invoke.cold.1
+ __88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke.68
+ __88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke.68.cold.1
+ __99-[CADSpotlightIndexer reindexItemsWithIdentifiers:bundleID:protectionClass:acknowledgementHandler:]_block_invoke.269
+ __OBJC_$_CLASS_METHODS_CADDatabaseConnectionPoolManager
+ __OBJC_$_CLASS_METHODS_CADIndexState
+ __OBJC_$_CLASS_METHODS_CADSpotlightUpsertContext
+ __OBJC_$_INSTANCE_METHODS_CADDatabaseInitializationOptions(Internal)
+ __OBJC_$_INSTANCE_METHODS_CADIndexState
+ __OBJC_$_INSTANCE_METHODS_CADSpotlightDefaults
+ __OBJC_$_INSTANCE_METHODS_CADSpotlightUpsertContext
+ __OBJC_$_INSTANCE_VARIABLES_CADIndexState
+ __OBJC_$_INSTANCE_VARIABLES_CADSpotlightDefaults
+ __OBJC_$_INSTANCE_VARIABLES_CADSpotlightUpsertContext
+ __OBJC_$_PROP_LIST_CADIndexState
+ __OBJC_$_PROP_LIST_CADSpotlightDefaults
+ __OBJC_$_PROP_LIST_CADSpotlightIndexProvider
+ __OBJC_$_PROP_LIST_CADSpotlightIndexer
+ __OBJC_$_PROP_LIST_CADSpotlightUpsertContext
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CADSpotlightDefaultsStorage
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CADSpotlightDefaultsStorage
+ __OBJC_$_PROTOCOL_REFS_CADSpotlightDefaultsStorage
+ __OBJC_CLASS_RO_$_CADIndexState
+ __OBJC_CLASS_RO_$_CADSpotlightDefaults
+ __OBJC_CLASS_RO_$_CADSpotlightUpsertContext
+ __OBJC_LABEL_PROTOCOL_$_CADSpotlightDefaultsStorage
+ __OBJC_METACLASS_RO_$_CADIndexState
+ __OBJC_METACLASS_RO_$_CADSpotlightDefaults
+ __OBJC_METACLASS_RO_$_CADSpotlightUpsertContext
+ __OBJC_PROTOCOL_$_CADSpotlightDefaultsStorage
+ ___104-[CADCoreSpotlightIndex reportDonationProgressWithAllKnownItems:itemsNeedingDonation:completionHandler:]_block_invoke
+ ___111-[CADFullLoggingSpotlightIndex reportDonationProgressWithAllKnownItems:itemsNeedingDonation:completionHandler:]_block_invoke
+ ___34-[CADSpotlightIndexer _personaID:]_block_invoke
+ ___46-[CADSpotlightIndexer _deleteFromIndex:index:]_block_invoke
+ ___49-[CADSpotlightIndexer _continueReindexWithState:]_block_invoke
+ ___50+[CADDatabaseConnectionPoolManager defaultManager]_block_invoke
+ ___54-[CADSpotlightIndexer _nextDatabaseIDAfterDatabaseID:]_block_invoke
+ ___55-[CADSpotlightIndexer _reportDonationProgressForChange]_block_invoke
+ ___56-[CADSpotlightIndexer _countTotalSpotlightDonationItems]_block_invoke
+ ___56-[CADSpotlightIndexer _spotlightItemAttributesForEvent:]_block_invoke
+ ___58-[CADSpotlightIndexer _incrementalReindexEventsWithState:]_block_invoke
+ ___58-[CADSpotlightIndexer _incrementalReindexEventsWithState:]_block_invoke_2
+ ___60-[CADSpotlightIndexer _fullCalendarsReindexWithDeleteFirst:]_block_invoke
+ ___60-[CADSpotlightIndexer _fullCalendarsReindexWithDeleteFirst:]_block_invoke_2
+ ___67+[CADSpotlightUpsertContext _sendSpotlightUpdates:deletes:toIndex:]_block_invoke
+ ___74-[CADFullLoggingSpotlightIndex fetchLastClientStateWithCompletionHandler:]_block_invoke
+ ___82-[CADSpotlightIndexer _reportDonationCountWithAllKnownItems:itemsNeedingDonation:]_block_invoke
+ ___block_descriptor_104_e8_32s40s48s56s64s72s80s88s96r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_112_e8_32s40s48s56s64r72r80r88r96r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_116_e8_32s40s48s56s64s72s80s88r96r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_32_e341_B24?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^v16l
+ ___block_descriptor_32_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_33_e345_v32?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^v16^B24l
+ ___block_descriptor_36_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_40_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_40_e8_32bs_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_40_e8_32bs_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_40_e8_32bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_40_e8_32bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
+ ___block_descriptor_40_e8_32bs_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
+ ___block_descriptor_40_e8_32r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_40_e8_32r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_40_e8_32r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
+ ___block_descriptor_40_e8_32s_e337_v16?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8l
+ ___block_descriptor_40_e8_32s_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_40_e8_32s_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
+ ___block_descriptor_41_e8_32r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_44_e8_32bs_e337_v16?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8l
+ ___block_descriptor_44_e8_32r_e337_v16?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8l
+ ___block_descriptor_44_e8_32r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
+ ___block_descriptor_44_e8_32r_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
+ ___block_descriptor_48_e8_32r40r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_48_e8_32r40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_48_e8_32r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_48_e8_32s40bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_48_e8_32s40r_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_48_e8_32s40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_48_e8_32s40r_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
+ ___block_descriptor_48_e8_32s40s_e25_v32?0"NSString"816^B24l
+ ___block_descriptor_48_e8_32s40s_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_49_e8_32s40r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_52_e8_32bs40r_e337_v16?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8l
+ ___block_descriptor_52_e8_32r40r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_52_e8_32s40bs_e337_v16?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8l
+ ___block_descriptor_52_e8_32s40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
+ ___block_descriptor_56_e8_32bs_e17_v16?0"NSError"8l
+ ___block_descriptor_56_e8_32s40bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
+ ___block_descriptor_56_e8_32s40r48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_56_e8_32s40r48r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_56_e8_32s40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_56_e8_32s40s48bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
+ ___block_descriptor_56_e8_32s40s48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_56_e8_32s40s48r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_56_e8_32s40s48s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_56_e8_32s40s48s_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_56_e8_32s40s48s_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
+ ___block_descriptor_57_e8_32r40r48r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
+ ___block_descriptor_57_e8_32s40r48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_57_e8_32s40s48r_e17_v16?0"NSError"8l
+ ___block_descriptor_64_e8_32s40r48r56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_64_e8_32s40r48r56r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_64_e8_32s40r48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_64_e8_32s40r48r_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
+ ___block_descriptor_64_e8_32s40s48r56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_64_e8_32s40s48r56r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_64_e8_32s40s48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_64_e8_32s40s48r_e8_B12?0B8l
+ ___block_descriptor_64_e8_32s40s48s56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_64_e8_32s40s48s56r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_64_e8_32s40s48s56r_e8_B12?0B8l
+ ___block_descriptor_64_e8_32s40s48s56s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_64_e8_32s40s48s56s_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_64_e8_32s40s48s56s_e349_v24?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8"NSArray"16l
+ ___block_descriptor_64_e8_32s40s48s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_65_e8_32s40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_65_e8_32s40s48r56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_65_e8_32s40s48s56bs_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_68_e8_32s40r48r_e337_v16?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8l
+ ___block_descriptor_68_e8_32s40s48r56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_68_e8_32s40s48s56s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_72_e8_32s40r48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_72_e8_32s40s48bs56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_72_e8_32s40s48r56r64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_72_e8_32s40s48r56r64r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_72_e8_32s40s48s56r64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_72_e8_32s40s48s56r64r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_72_e8_32s40s48s56s64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_72_e8_32s40s48s56s64s_e5_v8?0l
+ ___block_descriptor_72_e8_32s40s48s56s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_76_e8_32s40r48r_e8_B12?0B8l
+ ___block_descriptor_80_e8_32s40r48r56r64r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_80_e8_32s40s48r56r64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_80_e8_32s40s48s56r64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_80_e8_32s40s48s56s64bs72r_e5_v8?0l
+ ___block_descriptor_80_e8_32s40s48s56s64r72r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_80_e8_32s40s48s56s64r72r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_80_e8_32s40s48s56s64s72r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_80_e8_32s40s48s56s64s72r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___block_descriptor_80_e8_32s40s48s56s64s_e8_B12?0B8l
+ ___block_descriptor_81_e8_32s40s48s56s64r72r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ ___block_descriptor_89_e8_32s40s48s56s64s72r80r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
+ ___copy_helper_block_e8_32s40s48s56s64b72r
+ __block_literal_global.34
+ __block_literal_global.36
+ _kCADSpotlightIndexerLongReindexRetryInterval
+ _kCADSpotlightIndexerReindexBatchSize
+ _kCADSpotlightIndexerShortReindexRetryInterval
+ _kCalDBCurrentSpotlightIndexCalendarsVersion
+ _kCalDBCurrentSpotlightIndexEventsVersion
+ _kCalDBLastSpotlightIndexCalendarsVersion
+ _kCalDBLastSpotlightIndexEventsVersion
+ _kCalDBReindexAttemptsStartedWithoutProgress
+ _kCalDBReindexState
+ _kCalIndexedCalendarUniqueIDPrefix
+ _objc_msgSend$_addCommonCalendarAttributesToSet:forCalendar:
+ _objc_msgSend$_advanceReindexingWithState:
+ _objc_msgSend$_checkForAndReportPastSpotlightMigrationErrorsAndReindexIfNeeded
+ _objc_msgSend$_commonReindexPreambleWithState:
+ _objc_msgSend$_continueReindexWithState:
+ _objc_msgSend$_countTotalSpotlightDonationItems
+ _objc_msgSend$_deleteEverythingFromSpotlightForFullReindex
+ _objc_msgSend$_deleteFromIndex:index:
+ _objc_msgSend$_enumerateDatabasesWithBlockingCalls:
+ _objc_msgSend$_enumerateDatabasesWithoutBlockingCalls:
+ _objc_msgSend$_fullCalendarsReindexWithDeleteFirst:
+ _objc_msgSend$_fullReindexOfEvents:calendars:withReason:
+ _objc_msgSend$_incrementalReindexEventsWithState:
+ _objc_msgSend$_loadCurrentReindexState
+ _objc_msgSend$_nextDatabaseIDAfterDatabaseID:
+ _objc_msgSend$_pushBatchedUpdatesForEventsWithUUIDs:calendarsWithUUIDs:database:personaID:deleteBeforeInserting:
+ _objc_msgSend$_pushUpdatesForEventsWithUUIDs:calendarsWithUUIDs:database:personaID:deleteBeforeInserting:
+ _objc_msgSend$_pushUpdatesForEventsWithUUIDs:calendarsWithUUIDs:inBatchesOf:database:personaID:deleteBeforeInserting:
+ _objc_msgSend$_reportDonationCountWithAllKnownItems:itemsNeedingDonation:
+ _objc_msgSend$_reportDonationProgressForChange
+ _objc_msgSend$_resumeQueue
+ _objc_msgSend$_saveIndexState:
+ _objc_msgSend$_spotlightDomainIDWithBundleID:personaID:storeID:calendarID:eventID:forIndexedEntityType:
+ _objc_msgSend$_spotlightItemAttributesForCalendar:
+ _objc_msgSend$_spotlightItemAttributesForEvent:
+ _objc_msgSend$_startPendingReindexIfAllowed
+ _objc_msgSend$_typeLabelsForReindexingEvents:calendars:
+ _objc_msgSend$_updateRetryReindexDate
+ _objc_msgSend$_upsertCalendar:withDomainID:context:
+ _objc_msgSend$_upsertEvent:withDomainID:context:
+ _objc_msgSend$_upsertToIndex:inDatabase:personaID:deleteBeforeInserting:index:
+ _objc_msgSend$addIdToRemove:
+ _objc_msgSend$addItemToIndex:
+ _objc_msgSend$addToDomainIdsToDelete:forChangeDict:entityType:database:personaID:donateCalendars:
+ _objc_msgSend$addToEntitiesToIndex:forChangeDict:entityType:modifiedObjectID:database:donateCalendars:
+ _objc_msgSend$associateCalendarEntityWithIdentifier:withSearchableItem:
+ _objc_msgSend$attributeForKey:
+ _objc_msgSend$batchAPIMisuseCallback
+ _objc_msgSend$clientState
+ _objc_msgSend$dataContainerProvider
+ _objc_msgSend$dataPreferenceValueForKey:
+ _objc_msgSend$databaseInitializationConfig
+ _objc_msgSend$datePreferenceValueForKey:
+ _objc_msgSend$deleteBeforeInserting
+ _objc_msgSend$donateCalendars
+ _objc_msgSend$expectedClientState
+ _objc_msgSend$fetchLastClientStateWithCompletionHandler:
+ _objc_msgSend$flushBatch
+ _objc_msgSend$fullReindexState
+ _objc_msgSend$incrementalState
+ _objc_msgSend$index
+ _objc_msgSend$initWithAllKnownItems:itemsNeedingDonation:donatedItems:partiallyDonatedItems:itemsNeedingDonationForRedonationRequests:
+ _objc_msgSend$initWithDatabase:indexProvider:personaID:deleteBeforeInserting:recordCount:batchSize:index:
+ _objc_msgSend$initWithDatabaseConfiguration:
+ _objc_msgSend$initWithDefaults:
+ _objc_msgSend$initWithState:databaseID:lastProcessedRowID:deleteBeforeIndexing:
+ _objc_msgSend$intPreferenceValueForKey:
+ _objc_msgSend$isBatchFull
+ _objc_msgSend$isEqualToData:
+ _objc_msgSend$isReindexing
+ _objc_msgSend$itemsInIndex
+ _objc_msgSend$lastABCReport
+ _objc_msgSend$lastReindexStartDate
+ _objc_msgSend$lastSpotlightIndexCalendarsVersion
+ _objc_msgSend$lastSpotlightIndexEventsVersion
+ _objc_msgSend$nlCalendarID
+ _objc_msgSend$oneYearFromNow
+ _objc_msgSend$protectedDataAvailable
+ _objc_msgSend$reindexState
+ _objc_msgSend$reindexesStartedWithoutProgress
+ _objc_msgSend$reindexingCalendarsDeleteBeforeIndexing
+ _objc_msgSend$reindexingCalendarsStateWithDeleteBeforeIndexing:
+ _objc_msgSend$reindexingEventsDatabaseID
+ _objc_msgSend$reindexingEventsLastProcessedRowID
+ _objc_msgSend$reindexingEventsStateWithDatabase:lastProcessedRowID:
+ _objc_msgSend$reindexingInProgress
+ _objc_msgSend$reportDonationProgress:completionHandler:
+ _objc_msgSend$reportDonationProgressWithAllKnownItems:itemsNeedingDonation:completionHandler:
+ _objc_msgSend$serializedData
+ _objc_msgSend$setAttribute:forKey:
+ _objc_msgSend$setClientState:
+ _objc_msgSend$setContainerIdentifier:
+ _objc_msgSend$setLastABCReport:
+ _objc_msgSend$setLastReindexStartDate:
+ _objc_msgSend$setLastSpotlightIndexCalendarsVersion:
+ _objc_msgSend$setLastSpotlightIndexEventsVersion:
+ _objc_msgSend$setObjectCallback
+ _objc_msgSend$setReindexState:
+ _objc_msgSend$setReindexesStartedWithoutProgress:
+ _objc_msgSend$sixMonthsFromNow
+ _objc_msgSend$spotlightUniqueIDForCalendar:
+ _objc_msgSend$spotlightUniqueIDForEvent:occurrenceDate:
+ _objc_msgSend$state
+ defaultManager.defaultManager
+ defaultManager.onceToken
- +[CADSpotlightIndexer _personaID:]
- +[CADSpotlightIndexer _personaID:].cold.1
- +[CADSpotlightIndexer _spotlightDomainIDForItem:bundleID:personaID:].cold.1
- +[ClientConnection poolManager].cold.1
- -[CADDatabaseInitializationOptions(ClientConnection) purifyOptions]
- -[CADDatabaseInitializationOptions(ClientConnection) validOptionsForConnection:]
- -[CADMockSpotlightIndexProvider failureMode]
- -[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]
- -[CADSpotlightIndexer _enumerateDatabases:]
- -[CADSpotlightIndexer _expectedClientState]
- -[CADSpotlightIndexer _fullReindexWithReason:].cold.1
- -[CADSpotlightIndexer _fullReindexWithReason:].cold.2
- -[CADSpotlightIndexer _mostRecentFailureWithinADayOfNow:]
- -[CADSpotlightIndexer _mostRecentFailure]
- -[CADSpotlightIndexer _pushBatchedUpdatesForCalendarItemsWithUUIDs:database:personaID:deleteBeforeInserting:]
- -[CADSpotlightIndexer _pushUpdatesForCalendarItemsWithUUIDs:database:personaID:deleteBeforeInserting:]
- -[CADSpotlightIndexer _pushUpdatesForCalendarItemsWithUUIDs:database:personaID:deleteBeforeInserting:].cold.1
- -[CADSpotlightIndexer _pushUpdatesForCalendarItemsWithUUIDs:inBatchesOf:database:personaID:deleteBeforeInserting:]
- -[CADSpotlightIndexer _pushUpdatesForCalendarItemsWithUUIDs:inBatchesOf:database:personaID:deleteBeforeInserting:].cold.1
- -[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]
- -[CADSpotlightIndexer _spotlightItemAttributes:]
- -[CADSpotlightIndexer _upsertToIndex:inDatabase:personaID:deleteBeforeInserting:eventsIndex:]
- -[CADSpotlightIndexer _upsertToIndex:inDatabase:personaID:deleteBeforeInserting:eventsIndex:].cold.1
- -[CADSpotlightIndexer _upsertToIndex:inDatabase:personaID:deleteBeforeInserting:eventsIndex:].cold.2
- -[CADSpotlightIndexer checkForAndReportPastSpotlightMigrationErrorsAndReindexIfNeeded]
- -[CADSpotlightIndexer checkForAndReportPastSpotlightMigrationErrorsAndReindexIfNeeded].cold.1
- GCC_except_table44
- OBJC_IVAR_$_CADMockSpotlightIndex.needsReindex
- OBJC_IVAR_$_CADSpotlightIndexer._databaseConfiguration
- _CalDatabaseCopyCalendarItemUUIDs
- _CalDatabaseEnumerateDatabasesWithConfiguration
- __105-[CADXPCImplementation(CADEventOperationGroup) CADOccurrenceCacheGetOccurrencesForCalendars:onDay:reply:]_block_invoke.28
- __46-[CADSpotlightIndexer _fullReindexWithReason:]_block_invoke_2.cold.1
- __46-[CADSpotlightIndexer _fullReindexWithReason:]_block_invoke_2.cold.2
- __52-[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]_block_invoke.145
- __52-[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]_block_invoke.145.cold.1
- __52-[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]_block_invoke.cold.1
- __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.168
- __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.168.cold.1
- __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.174
- __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.174.cold.1
- __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.cold.1
- __88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke.61
- __88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke.61.cold.1
- __99-[CADSpotlightIndexer reindexItemsWithIdentifiers:bundleID:protectionClass:acknowledgementHandler:]_block_invoke.226
- __OBJC_$_INSTANCE_METHODS_CADDatabaseInitializationOptions(ClientConnection)
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CADSpotlightDefaults
- __OBJC_$_PROTOCOL_METHOD_TYPES_CADSpotlightDefaults
- __OBJC_$_PROTOCOL_REFS_CADSpotlightDefaults
- __OBJC_LABEL_PROTOCOL_$_CADSpotlightDefaults
- __OBJC_PROTOCOL_$_CADSpotlightDefaults
- ___31+[ClientConnection poolManager]_block_invoke
- ___46-[CADSpotlightIndexer _fullReindexWithReason:]_block_invoke
- ___46-[CADSpotlightIndexer _fullReindexWithReason:]_block_invoke_2
- ___52-[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]_block_invoke
- ___61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke
- ___86-[CADSpotlightIndexer checkForAndReportPastSpotlightMigrationErrorsAndReindexIfNeeded]_block_invoke
- ___block_descriptor_104_e8_32s40s48s56s64s72s80s88s96r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_112_e8_32s40s48s56s64r72r80r88r96r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_116_e8_32s40s48s56s64s72s80s88r96r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_32_e341_B24?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^v16l
- ___block_descriptor_32_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_33_e345_v32?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^v16^B24l
- ___block_descriptor_36_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_40_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_40_e8_32bs_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_40_e8_32bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_40_e8_32bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
- ___block_descriptor_40_e8_32bs_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
- ___block_descriptor_40_e8_32r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_40_e8_32r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_40_e8_32r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
- ___block_descriptor_40_e8_32s_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_40_e8_32s_e345_v32?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^v16^B24l
- ___block_descriptor_40_e8_32s_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
- ___block_descriptor_41_e8_32r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_44_e8_32bs_e337_v16?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8l
- ___block_descriptor_44_e8_32r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
- ___block_descriptor_44_e8_32r_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
- ___block_descriptor_48_e8_32r40r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_48_e8_32r40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_48_e8_32r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_48_e8_32s40bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_48_e8_32s40r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_48_e8_32s40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_48_e8_32s40r_e345_v32?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^v16^B24l
- ___block_descriptor_48_e8_32s40r_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
- ___block_descriptor_48_e8_32s40s_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_49_e8_32s40r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_52_e8_32bs40r_e337_v16?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8l
- ___block_descriptor_52_e8_32r40r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_52_e8_32s40bs_e337_v16?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8l
- ___block_descriptor_52_e8_32s40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
- ___block_descriptor_56_e8_32s40bs48r_e5_v8?0l
- ___block_descriptor_56_e8_32s40bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
- ___block_descriptor_56_e8_32s40r48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_56_e8_32s40r48r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_56_e8_32s40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_56_e8_32s40s48bs_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
- ___block_descriptor_56_e8_32s40s48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_56_e8_32s40s48r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_56_e8_32s40s48r_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
- ___block_descriptor_56_e8_32s40s48s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_56_e8_32s40s48s_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_56_e8_32s40s48s_e345_v32?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^v16^B24l
- ___block_descriptor_56_e8_32s40s48s_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
- ___block_descriptor_57_e8_32r40r48r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^v20l
- ___block_descriptor_57_e8_32s40r48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_64_e8_32s40r48r56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_64_e8_32s40r48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_64_e8_32s40r48r_e352_v28?0i8"NSArray"12^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}20l
- ___block_descriptor_64_e8_32s40r_e8_B12?0B8l
- ___block_descriptor_64_e8_32s40s48r56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_64_e8_32s40s48r56r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_64_e8_32s40s48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_64_e8_32s40s48s56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_64_e8_32s40s48s56r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_64_e8_32s40s48s56s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_64_e8_32s40s48s56s_e349_v24?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8"NSArray"16l
- ___block_descriptor_64_e8_32s40s48s56s_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_65_e8_32s40r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_65_e8_32s40s48r56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_65_e8_32s40s48s56bs_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_68_e8_32s40s48r56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_68_e8_32s40s48s56s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_72_e8_32s40r48r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_72_e8_32s40s48bs56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_72_e8_32s40s48r56r64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_72_e8_32s40s48r56r64r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_72_e8_32s40s48s56r64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_72_e8_32s40s48s56s64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_72_e8_32s40s48s56s_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_72_e8_32s40s48s56s_e8_B12?0B8l
- ___block_descriptor_80_e8_32s40r48r56r64r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_80_e8_32s40s48r56r64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_80_e8_32s40s48s56bs64r72r_e345_v32?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^v16^B24l
- ___block_descriptor_80_e8_32s40s48s56r64r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_80_e8_32s40s48s56s64r72r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_80_e8_32s40s48s56s64r72r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_80_e8_32s40s48s56s64s72r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_80_e8_32s40s48s56s64s72r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___block_descriptor_81_e8_32s40s48s56s64r72r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
- ___block_descriptor_89_e8_32s40s48s56s64s72r80r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20l
- ___copy_helper_block_e8_32s40b48r
- ___copy_helper_block_e8_32s40s48s56b64r72r
- __block_literal_global.29
- __block_literal_global.32
- __block_literal_global.38
- _kCalDBCurrentSpotlightIndexVersion
- _kCalDBLastSpotlightError
- _kCalDBLastSpotlightIndexVersion
- _objc_msgSend$_deleteFromIndex:eventsIndex:
- _objc_msgSend$_enumerateDatabases:
- _objc_msgSend$_expectedClientState
- _objc_msgSend$_mostRecentFailure
- _objc_msgSend$_mostRecentFailureWithinADayOfNow:
- _objc_msgSend$_pushBatchedUpdatesForCalendarItemsWithUUIDs:database:personaID:deleteBeforeInserting:
- _objc_msgSend$_pushUpdatesForCalendarItemsWithUUIDs:database:personaID:deleteBeforeInserting:
- _objc_msgSend$_pushUpdatesForCalendarItemsWithUUIDs:inBatchesOf:database:personaID:deleteBeforeInserting:
- _objc_msgSend$_spotlightItemAttributes:
- _objc_msgSend$_upsertToIndex:inDatabase:personaID:deleteBeforeInserting:eventsIndex:
- _objc_msgSend$checkForAndReportPastSpotlightMigrationErrorsAndReindexIfNeeded
- _objc_msgSend$failureCallback
- _objc_msgSend$failureMode
- _objc_msgSend$laterDate:
- _objc_msgSend$numCalls
- _objc_msgSend$timestamps
- _objc_retainAutoreleaseReturnValue
- poolManager.defaultManager
- poolManager.onceToken

```
