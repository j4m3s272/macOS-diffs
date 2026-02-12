## CalendarDaemon

> `/System/Library/PrivateFrameworks/CalendarDaemon.framework/Versions/A/CalendarDaemon`

```diff

-1224.0.0.0.0
-  __TEXT.__text: 0x77064
-  __TEXT.__auth_stubs: 0x3530
-  __TEXT.__objc_methlist: 0x5fcc
-  __TEXT.__cstring: 0x6e94
+1224.1.5.0.0
+  __TEXT.__text: 0x783a0
+  __TEXT.__auth_stubs: 0x3550
+  __TEXT.__objc_methlist: 0x60a4
+  __TEXT.__cstring: 0x7030
   __TEXT.__const: 0x160
-  __TEXT.__oslogstring: 0x8006
-  __TEXT.__gcc_except_tab: 0x1c28
+  __TEXT.__oslogstring: 0x8168
+  __TEXT.__gcc_except_tab: 0x1cd4
   __TEXT.__dlopen_cstrs: 0xc0
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0x1a88
-  __TEXT.__objc_classname: 0x142c
-  __TEXT.__objc_methname: 0xe3dd
-  __TEXT.__objc_methtype: 0x65bc
-  __TEXT.__objc_stubs: 0x9560
-  __DATA_CONST.__got: 0x958
+  __TEXT.__unwind_info: 0x1af0
+  __TEXT.__objc_classname: 0x142f
+  __TEXT.__objc_methname: 0xe5ef
+  __TEXT.__objc_methtype: 0x6759
+  __TEXT.__objc_stubs: 0x96a0
+  __DATA_CONST.__got: 0x960
   __DATA_CONST.__const: 0x550
   __DATA_CONST.__objc_classlist: 0x3e8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x1c0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3000
+  __DATA_CONST.__objc_selrefs: 0x3058
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x298
   __DATA_CONST.__objc_arraydata: 0x350
-  __AUTH_CONST.__auth_got: 0x1aa8
+  __AUTH_CONST.__auth_got: 0x1ab8
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x24e0
-  __AUTH_CONST.__cfstring: 0x7840
-  __AUTH_CONST.__objc_const: 0xbd88
+  __AUTH_CONST.__const: 0x2570
+  __AUTH_CONST.__cfstring: 0x7960
+  __AUTH_CONST.__objc_const: 0xbf10
   __AUTH_CONST.__objc_intobj: 0x468
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0xf28
   __AUTH.__data: 0xa50
-  __DATA.__objc_ivar: 0x758
+  __DATA.__objc_ivar: 0x778
   __DATA.__data: 0x16c8
   __DATA.__bss: 0x130
   __DATA_DIRTY.__objc_data: 0x17e8

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 6E5CB1B5-FB37-32E3-93E5-A04911695F29
-  Functions: 2170
-  Symbols:   6682
+  UUID: 61905E62-D597-35C8-A5C3-9FD0DBD7B511
+  Functions: 2199
+  Symbols:   6742
   CStrings:  0
 
Symbols:
+ -[CADCoreSpotlightIndex beginIndexBatch]
+ -[CADCoreSpotlightIndex endIndexBatchWithExpectedClientState:newClientState:completionHandler:]
+ -[CADCoreSpotlightIndex needsReindex]
+ -[CADEventOccurrenceSet hasInvalidDates]
+ -[CADFullLoggingSpotlightIndex beginIndexBatch]
+ -[CADFullLoggingSpotlightIndex endIndexBatchWithExpectedClientState:newClientState:completionHandler:]
+ -[CADFullLoggingSpotlightIndex needsReindex]
+ -[CADMockSpotlightIndex _batchFailureError]
+ -[CADMockSpotlightIndex beginIndexBatch]
+ -[CADMockSpotlightIndex endIndexBatchWithExpectedClientState:newClientState:completionHandler:]
+ -[CADMockSpotlightIndex needsReindex]
+ -[CADMockSpotlightIndexProvider failureCallback]
+ -[CADMockSpotlightIndexProvider setFailureCallback:]
+ -[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]
+ -[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]
+ -[CADSpotlightIndexer _expectedClientState]
+ -[CADSpotlightIndexer _upsertToIndex:inDatabase:personaID:deleteBeforeInserting:eventsIndex:]
+ -[CADSpotlightIndexer _upsertToIndex:inDatabase:personaID:deleteBeforeInserting:eventsIndex:].cold.1
+ -[CADSpotlightIndexer _upsertToIndex:inDatabase:personaID:deleteBeforeInserting:eventsIndex:].cold.2
+ GCC_except_table37
+ GCC_except_table44
+ GCC_except_table64
+ OBJC_IVAR_$_CADCoreSpotlightIndex.needsReindex
+ OBJC_IVAR_$_CADEventOccurrenceSet._hasInvalidDates
+ OBJC_IVAR_$_CADMockSpotlightIndex._batchJobs
+ OBJC_IVAR_$_CADMockSpotlightIndex._batchOpen
+ OBJC_IVAR_$_CADMockSpotlightIndex.needsReindex
+ OBJC_IVAR_$_CADMockSpotlightIndexProvider._failureCallback
+ OBJC_IVAR_$_CADStatsStoreInfo._emailDomain
+ OBJC_IVAR_$_CADStatsStoreInfo._emailIsUsedInOtherSource
+ _CSIndexErrorDomain
+ _CalCalendarCopyDomainName
+ _CalCalendarEmailIsUsedForOtherSource
+ __52-[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]_block_invoke.145
+ __52-[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]_block_invoke.145.cold.1
+ __52-[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]_block_invoke.cold.1
+ __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.168
+ __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.168.cold.1
+ __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.174
+ __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.174.cold.1
+ __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.cold.1
+ __88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke.61
+ __88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke.61.cold.1
+ __88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke_2.cold.1
+ __88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke_2.cold.2
+ __99-[CADSpotlightIndexer reindexItemsWithIdentifiers:bundleID:protectionClass:acknowledgementHandler:]_block_invoke.226
+ __OBJC_$_PROP_LIST_CADEventOccurrenceSet
+ __OBJC_$_PROP_LIST_CADSpotlightIndex
+ ___52-[CADSpotlightIndexer _deleteFromIndex:eventsIndex:]_block_invoke
+ ___88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke
+ ___88-[CADSpotlightIndexer _deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:]_block_invoke_2
+ ___95-[CADCoreSpotlightIndex endIndexBatchWithExpectedClientState:newClientState:completionHandler:]_block_invoke
+ ___95-[CADMockSpotlightIndex endIndexBatchWithExpectedClientState:newClientState:completionHandler:]_block_invoke
+ ___block_descriptor_48_e8_32s40bs_e17_v16?0"NSError"8l
+ ___block_descriptor_48_e8_32s40r_e17_v16?0"NSError"8l
+ ___block_descriptor_49_e8_32s40r_e17_v16?0"NSError"8l
+ ___block_descriptor_56_e8_32s40bs48r_e5_v8?0l
+ ___block_descriptor_56_e8_32s40r_e17_v16?0"NSError"8l
+ ___block_descriptor_56_e8_32s40s48r_e17_v16?0"NSError"8l
+ ___block_descriptor_56_e8_32s40s48w_e5_B8?0l
+ ___block_descriptor_72_e8_32s40s48s56bs64r_e5_v8?0l
+ ___block_descriptor_72_e8_32s40s48s56s64r_e8_B12?0B8l
+ ___copy_helper_block_e8_32s40b48r
+ ___copy_helper_block_e8_32s40s48s56b64r
+ ___copy_helper_block_e8_32s40s48w
+ ___destroy_helper_block_e8_32s40s48w
+ _objc_msgSend$_batchFailureError
+ _objc_msgSend$_deleteAllSearchableItemsAndSetClientStateForBundleID:eventIndex:
+ _objc_msgSend$_deleteFromIndex:eventsIndex:
+ _objc_msgSend$_expectedClientState
+ _objc_msgSend$_upsertToIndex:inDatabase:personaID:deleteBeforeInserting:eventsIndex:
+ _objc_msgSend$beginIndexBatch
+ _objc_msgSend$dataWithBytes:length:
+ _objc_msgSend$endIndexBatchWithExpectedClientState:newClientState:completionHandler:
+ _objc_msgSend$failureCallback
+ _objc_msgSend$hasInvalidDates
+ _objc_msgSend$needsReindex
- -[CADSpotlightIndexer _deleteFromIndex:]
- -[CADSpotlightIndexer _upsertToIndex:inDatabase:personaID:deleteBeforeInserting:].cold.1
- -[CADSpotlightIndexer _upsertToIndex:inDatabase:personaID:deleteBeforeInserting:].cold.2
- __40-[CADSpotlightIndexer _deleteFromIndex:]_block_invoke.cold.1
- __46-[CADSpotlightIndexer _fullReindexWithReason:]_block_invoke.68
- __46-[CADSpotlightIndexer _fullReindexWithReason:]_block_invoke_2.69
- __46-[CADSpotlightIndexer _fullReindexWithReason:]_block_invoke_2.69.cold.1
- __46-[CADSpotlightIndexer _fullReindexWithReason:]_block_invoke_2.69.cold.2
- __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.156
- __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.156.cold.1
- __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.164
- __61-[CADSpotlightIndexer _sendSpotlightUpdates:deletes:toIndex:]_block_invoke.164.cold.1
- __99-[CADSpotlightIndexer reindexItemsWithIdentifiers:bundleID:protectionClass:acknowledgementHandler:]_block_invoke.215
- ___40-[CADSpotlightIndexer _deleteFromIndex:]_block_invoke
- ___block_descriptor_56_e8_32s40s48bs_e5_v8?0l
- ___block_descriptor_57_e8_32s40s48r_e17_v16?0"NSError"8l
- ___block_descriptor_64_e8_32s40s48bs56r_e17_v16?0"NSError"8l
- ___block_descriptor_64_e8_32s40s48s56r_e17_v16?0"NSError"8l
- ___block_descriptor_64_e8_32s40s48s56r_e8_B12?0B8l
- ___block_descriptor_72_e8_32s40s48s56r_e5_v8?0l
- _objc_msgSend$_deleteFromIndex:

```
