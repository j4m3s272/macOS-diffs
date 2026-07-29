## LoggingSupport

> `/System/Library/PrivateFrameworks/LoggingSupport.framework/Versions/A/LoggingSupport`

```diff

-1815.80.2.0.0
-  __TEXT.__text: 0x681d0
+1861.100.19.0.0
+  __TEXT.__text: 0x69624
   __TEXT.__auth_stubs: 0x1500
-  __TEXT.__objc_methlist: 0x3b78
-  __TEXT.__const: 0x49f
-  __TEXT.__gcc_except_tab: 0x1260
-  __TEXT.__cstring: 0x7298
+  __TEXT.__objc_methlist: 0x3cc0
+  __TEXT.__const: 0x593
+  __TEXT.__gcc_except_tab: 0x128c
+  __TEXT.__cstring: 0x73b1
   __TEXT.__oslogstring: 0x14a0
-  __TEXT.__unwind_info: 0x12e0
-  __TEXT.__objc_classname: 0x7e6
-  __TEXT.__objc_methname: 0x7c2c
-  __TEXT.__objc_methtype: 0x56cb
-  __TEXT.__objc_stubs: 0x5f00
+  __TEXT.__unwind_info: 0x1420
+  __TEXT.__objc_classname: 0x7e9
+  __TEXT.__objc_methname: 0x7f31
+  __TEXT.__objc_methtype: 0x569c
+  __TEXT.__objc_stubs: 0x6040
   __DATA_CONST.__got: 0x308
-  __DATA_CONST.__const: 0x1160
+  __DATA_CONST.__const: 0x1190
   __DATA_CONST.__objc_classlist: 0x270
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1e70
+  __DATA_CONST.__objc_selrefs: 0x1ef8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x1f0
-  __DATA_CONST.__objc_arraydata: 0x450
+  __DATA_CONST.__objc_superrefs: 0x1f8
+  __DATA_CONST.__objc_arraydata: 0x458
   __AUTH_CONST.__auth_got: 0xa90
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1bf8
-  __AUTH_CONST.__cfstring: 0x37e0
-  __AUTH_CONST.__objc_const: 0x85e0
+  __AUTH_CONST.__const: 0x1c88
+  __AUTH_CONST.__cfstring: 0x3860
+  __AUTH_CONST.__objc_const: 0x8738
   __AUTH_CONST.__objc_intobj: 0x390
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_dictobj: 0xf0
-  __AUTH.__objc_data: 0x28
   __AUTH.__os_assumes_log: 0x8
-  __DATA.__objc_ivar: 0x66c
-  __DATA.__data: 0x4fc
+  __DATA.__objc_ivar: 0x680
+  __DATA.__data: 0x504
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x638
   __DATA.__common: 0x4
-  __DATA_DIRTY.__objc_data: 0x1838
+  __DATA_DIRTY.__objc_data: 0x1860
   __DATA_DIRTY.__bss: 0xf0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3B369836-295B-3C26-A2DA-A8036FDE4774
-  Functions: 1834
-  Symbols:   4450
+  UUID: F1F1C407-6F51-3081-B00F-EA13A5B3DED8
+  Functions: 1870
+  Symbols:   4504
   CStrings:  0
 
Symbols:
+ +[OSLogEventStore storeWithDirectoryURL:]
+ +[_OSLogCollectionReference URLDBRef:warningBlock:error:]
+ +[_OSLogCollectionReference _filesystemDBRef:timesyncPath:uuidPath:warningBlock:error:]
+ +[_OSLogCollectionReference localDBRefFromFilesystem:error:]
+ +[_OSLogCollectionReference localDBRefFromLogdWithError:]
+ +[_OSLogCollectionReference logarchiveDBRef:error:]
+ -[OSLogDeserializedEventStream observedSubsystemCategories]
+ -[OSLogEventLocalStore _createEventSource:metadata:timesync:]
+ -[OSLogEventLocalStore _createLCR:]
+ -[OSLogEventLocalStore _createLiveFD:error:]
+ -[OSLogEventLocalStore _createTSDB:error:]
+ -[OSLogEventLocalStore _finalizeEventSource:]
+ -[OSLogEventSerializer subsystemToCategories]
+ -[OSLogEventStore _addIndexFileForTraceFile:orChunkStore:toSource:]
+ -[OSLogEventStore _advanceProgress]
+ -[OSLogEventStore _createArchiveLCR:]
+ -[OSLogEventStore _createArchiveStoreMetadata:error:]
+ -[OSLogEventStore _createDirectoryStoreMetadata:error:]
+ -[OSLogEventStore _createEventSource:metadata:timesync:]
+ -[OSLogEventStore _createLCR:]
+ -[OSLogEventStore _createLiveFD:error:]
+ -[OSLogEventStore _createStoreMetadata:error:]
+ -[OSLogEventStore _createTSDB:error:]
+ -[OSLogEventStore _directoryURL]
+ -[OSLogEventStore _enumerateArchiveIntoSource:error:]
+ -[OSLogEventStore _enumerateDirectoryIntoSource:directory:dirname:]
+ -[OSLogEventStore _finalizeEventSource:]
+ -[OSLogEventStore _progress]
+ -[OSLogEventStore _reportProgressWithError:]
+ -[OSLogEventStore addFiles:toSource:]
+ -[OSLogEventStore initWithDirectoryURL:]
+ -[OSLogEventStore set_directoryURL:]
+ -[OSLogEventStore set_progress:]
+ -[OSLogPreferencesCategory oversizeMessagesEnabled]
+ -[OSLogPreferencesCategory setOversizeMessagesEnabled:]
+ -[OSLogPreferencesSubsystem _oversizeMessagesEnabledForCategory:]
+ -[OSLogPreferencesSubsystem _setOversizeMessagesEnabled:forCategory:]
+ -[OSLogPreferencesSubsystem oversizeMessagesEnabled]
+ -[OSLogPreferencesSubsystem setOversizeMessagesEnabled:]
+ -[OSLogPreferencesSubsystem setSignpostAllowStreaming:]
+ -[OSLogPreferencesSubsystem setSignpostBacktracesEnabled:]
+ -[OSLogPreferencesSubsystem setSignpostEnabled:]
+ -[OSLogPreferencesSubsystem setSignpostPersisted:]
+ -[OSLogPreferencesSubsystem signpostAllowStreaming]
+ -[OSLogPreferencesSubsystem signpostBacktracesEnabled]
+ -[OSLogPreferencesSubsystem signpostEnabled]
+ -[OSLogPreferencesSubsystem signpostPersisted]
+ -[_OSLogCatalogFilter catalogContainsSender:catalog:]
+ -[_OSLogCatalogFilter catalogContainsSubsystemOrCategory:catalog:]
+ -[_OSLogCatalogFilter evaluatePredicate:withCatalog:]
+ -[_OSLogEventSerializationMetadata setSubsystemToCategories:]
+ -[_OSLogEventSerializationMetadata subsystemToCategories]
+ GCC_except_table1000
+ GCC_except_table1003
+ GCC_except_table1009
+ GCC_except_table1019
+ GCC_except_table1022
+ GCC_except_table1107
+ GCC_except_table1116
+ GCC_except_table1142
+ GCC_except_table1154
+ GCC_except_table1157
+ GCC_except_table1158
+ GCC_except_table1159
+ GCC_except_table1160
+ GCC_except_table1170
+ GCC_except_table1339
+ GCC_except_table1378
+ GCC_except_table1404
+ GCC_except_table1446
+ GCC_except_table1568
+ GCC_except_table1589
+ GCC_except_table1594
+ GCC_except_table1596
+ GCC_except_table1689
+ GCC_except_table1690
+ GCC_except_table1698
+ GCC_except_table1701
+ GCC_except_table860
+ GCC_except_table875
+ GCC_except_table930
+ GCC_except_table931
+ OBJC_IVAR_$_OSLogEventLocalStore._livefd
+ OBJC_IVAR_$_OSLogEventSerializer._subsystemToCategories
+ OBJC_IVAR_$_OSLogEventStore._directoryURL
+ OBJC_IVAR_$_OSLogEventStore._progress
+ OBJC_IVAR_$__OSLogCatalogFilter._processNameToUUIDs
+ OBJC_IVAR_$__OSLogCatalogFilter._senderNameToUUIDs
+ OBJC_IVAR_$__OSLogCatalogFilter._structuredPredicate
+ OBJC_IVAR_$__OSLogEventSerializationMetadata._subsystemToCategories
+ _OSLogConstructSourceDirectory
+ _OSLogEventUnpackChunk.4016
+ _OSLogEventUnpackChunk.4492
+ __63-[_OSLogEventSerializationMetadata initWithDataRepresentation:]_block_invoke.38
+ __75-[OSLogEventSerializer initWithSource:dataProcessingBlock:completionBlock:]_block_invoke.115
+ __Block_byref_object_copy_.2786
+ __Block_byref_object_copy_.3031
+ __Block_byref_object_copy_.4056
+ __Block_byref_object_copy_.4497
+ __Block_byref_object_dispose_.2787
+ __Block_byref_object_dispose_.3032
+ __Block_byref_object_dispose_.4057
+ __Block_byref_object_dispose_.4498
+ __OBJC_$_INSTANCE_VARIABLES_OSLogEventLocalStore
+ __OSLogCreateArchiveOptionsDictionary
+ __ZNKSt3__112__hash_tableINS_17__hash_value_typeINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEPvEENS_22__unordered_map_hasherIS7_NS_4pairIKS7_S8_EENS_4hashIS7_EENS_8equal_toIS7_EELb1EEENS_21__unordered_map_equalIS7_SD_SH_SF_Lb1EEENS5_ISD_EEE4findIS7_EENS_21__hash_const_iteratorIPNS_11__hash_nodeIS9_S8_EEEERKT_
+ __ZNKSt3__121__murmur2_or_cityhashImLm64EEclB9nqn210106EPKvm
+ __ZNKSt3__18equal_toINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEEclB9nqn210106ERKS6_S9_
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEPvEENS_22__unordered_map_hasherIS7_NS_4pairIKS7_S8_EENS_4hashIS7_EENS_8equal_toIS7_EELb1EEENS_21__unordered_map_equalIS7_SD_SH_SF_Lb1EEENS5_ISD_EEE17__deallocate_nodeEPNS_16__hash_node_baseIPNS_11__hash_nodeIS9_S8_EEEE
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB9nqn210106Ev
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B9nqn210106ILi0EEEPKc
+ __ZSt28__throw_bad_array_new_lengthB9nqn210106v
+ ___39-[_OSLogCatalogFilter buildDSCMappings]_block_invoke
+ ___39-[_OSLogCatalogFilter buildDSCMappings]_block_invoke_2
+ ___45-[OSLogEventLocalStore _finalizeEventSource:]_block_invoke
+ ___53-[OSLogEventStore _createArchiveStoreMetadata:error:]_block_invoke
+ ___53-[_OSLogCatalogFilter catalogContainsSender:catalog:]_block_invoke
+ ___54-[_OSLogCatalogFilter catalogContainsProcess:catalog:]_block_invoke
+ ___54-[_OSLogEventSerializationMetadata dataRepresentation]_block_invoke
+ ___55-[OSLogEventStore _createDirectoryStoreMetadata:error:]_block_invoke
+ ___56-[_OSLogCatalogFilter catalogContainsProcessID:catalog:]_block_invoke
+ ___66-[_OSLogCatalogFilter catalogContainsSubsystemOrCategory:catalog:]_block_invoke
+ ___75-[OSLogEventSerializer initWithSource:dataProcessingBlock:completionBlock:]_block_invoke_2
+ ___OSLogCopyTraceFile_implWithRepack_block_invoke.205
+ ___block_descriptor_40_e8_32s_e32_v32?0"NSString"8"NSSet"16^B24l
+ ___block_descriptor_40_e8_32s_e34_v32?0"NSString"8"NSArray"16^B24l
+ ___block_descriptor_40_e8_32s_e39_v32?0"NSString"8"NSMutableSet"16^B24l
+ ___block_descriptor_44_e8_32r_e9_v16?0^v8l
+ __block_descriptor_tmp.2572
+ __block_descriptor_tmp.29.3428
+ __block_descriptor_tmp.3453
+ __block_descriptor_tmp.4.3460
+ __block_literal_global.140
+ __block_literal_global.1637
+ __block_literal_global.195
+ __block_literal_global.206
+ __block_literal_global.2176
+ __block_literal_global.219
+ __block_literal_global.2284
+ __block_literal_global.2688
+ __block_literal_global.2922
+ __block_literal_global.3414
+ __block_literal_global.3420
+ __block_literal_global.4334
+ __block_literal_global.4526
+ __block_literal_global.66
+ __block_literal_global.9.1638
+ __block_literal_global.92
+ __enumerateAndDecompressSubchunk_block_invoke.3597
+ __os_trace_block_writes_allowed
+ _dirfd
+ _enumerateArchiveIntoSource:error:.dirs
+ _logarchive_key_directory
+ _objc_msgSend$URLDBRef:warningBlock:error:
+ _objc_msgSend$_addIndexFileForTraceFile:orChunkStore:toSource:
+ _objc_msgSend$_advanceProgress
+ _objc_msgSend$_createArchiveLCR:
+ _objc_msgSend$_createArchiveStoreMetadata:error:
+ _objc_msgSend$_createDirectoryStoreMetadata:error:
+ _objc_msgSend$_createEventSource:metadata:timesync:
+ _objc_msgSend$_createLCR:
+ _objc_msgSend$_createLiveFD:error:
+ _objc_msgSend$_createStoreMetadata:error:
+ _objc_msgSend$_createTSDB:error:
+ _objc_msgSend$_enumerateArchiveIntoSource:error:
+ _objc_msgSend$_enumerateDirectoryIntoSource:directory:dirname:
+ _objc_msgSend$_filesystemDBRef:timesyncPath:uuidPath:warningBlock:error:
+ _objc_msgSend$_finalizeEventSource:
+ _objc_msgSend$_oversizeMessagesEnabledForCategory:
+ _objc_msgSend$_progress
+ _objc_msgSend$_reportProgressWithError:
+ _objc_msgSend$_setOversizeMessagesEnabled:forCategory:
+ _objc_msgSend$addFiles:toSource:
+ _objc_msgSend$allObjects
+ _objc_msgSend$initWithDirectoryURL:
+ _objc_msgSend$localDBRefFromFilesystem:error:
+ _objc_msgSend$localDBRefFromLogdWithError:
+ _objc_msgSend$logarchiveDBRef:error:
+ _objc_msgSend$setSubsystemToCategories:
+ _objc_msgSend$set_progress:
+ _objc_msgSend$stringByDeletingLastPathComponent
+ _objc_msgSend$subsystemToCategories
+ _os_variant_is_darwinos
+ enumerateAndDecompressSubchunk.3596
- +[_OSLogCollectionReference localDBRefWithError:]
- -[OSLogEventLocalStore prepareWithCompletionHandler:]
- -[OSLogEventStore addFilesToSource:forCollection:withProgress:]
- -[_OSLogCatalogFilter addProcessID:]
- -[_OSLogCatalogFilter addProcessLookupSubstr:]
- -[_OSLogCatalogFilter addSenderLookupSubstr:]
- -[_OSLogCatalogFilter addSubsystem:]
- -[_OSLogCatalogFilter addUUID:]
- -[_OSLogCatalogFilter containsProcessID:]
- -[_OSLogCatalogFilter containsProcessLookupSubstr:]
- -[_OSLogCatalogFilter containsSenderLookupSubstr:]
- -[_OSLogCatalogFilter containsSubsystemSubstr:]
- -[_OSLogCatalogFilter containsUUID:]
- -[_OSLogCatalogFilter generateUUIDSet]
- -[_OSLogCatalogFilter handleDSOFile:]
- -[_OSLogCatalogFilter isKeptCatalog:]
- -[_OSLogCatalogFilter processComparisonPredicate:]
- -[_OSLogCatalogFilter readDSCUUIDs]
- -[_OSLogCatalogFilter readDSOUUIDs]
- GCC_except_table1008
- GCC_except_table1011
- GCC_except_table1017
- GCC_except_table1027
- GCC_except_table1030
- GCC_except_table1115
- GCC_except_table1132
- GCC_except_table1149
- GCC_except_table1163
- GCC_except_table1166
- GCC_except_table1167
- GCC_except_table1168
- GCC_except_table1169
- GCC_except_table1179
- GCC_except_table1335
- GCC_except_table1374
- GCC_except_table1397
- GCC_except_table1437
- GCC_except_table1558
- GCC_except_table1578
- GCC_except_table1583
- GCC_except_table1585
- GCC_except_table1656
- GCC_except_table1657
- GCC_except_table1665
- GCC_except_table1668
- GCC_except_table887
- GCC_except_table938
- GCC_except_table939
- OBJC_IVAR_$__OSLogCatalogFilter._pidAccept
- OBJC_IVAR_$__OSLogCatalogFilter._subsysSubstrAccept
- OBJC_IVAR_$__OSLogCatalogFilter._uuidAccept
- _OSLogCreateArchiveWithPredicate
- _OSLogEventUnpackChunk.4039
- _OSLogEventUnpackChunk.4461
- __37-[_OSLogCatalogFilter isKeptCatalog:]_block_invoke.42
- __37-[_OSLogCatalogFilter isKeptCatalog:]_block_invoke.47
- __75-[OSLogEventSerializer initWithSource:dataProcessingBlock:completionBlock:]_block_invoke.100
- __Block_byref_object_copy_.2779
- __Block_byref_object_copy_.3033
- __Block_byref_object_copy_.4073
- __Block_byref_object_copy_.4466
- __Block_byref_object_dispose_.2780
- __Block_byref_object_dispose_.3034
- __Block_byref_object_dispose_.4074
- __Block_byref_object_dispose_.4467
- __InitArchiveDictionary
- __ZNKSt3__112__hash_tableINS_17__hash_value_typeINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEPvEENS_22__unordered_map_hasherIS7_S9_NS_4hashIS7_EENS_8equal_toIS7_EELb1EEENS_21__unordered_map_equalIS7_S9_SE_SC_Lb1EEENS5_IS9_EEE4findIS7_EENS_21__hash_const_iteratorIPNS_11__hash_nodeIS9_S8_EEEERKT_
- __ZNKSt3__121__murmur2_or_cityhashImLm64EEclB8nn200100EPKvm
- __ZNKSt3__18equal_toINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEEclB8nn200100ERKS6_S9_
- __ZNSt3__112__hash_tableINS_17__hash_value_typeINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEPvEENS_22__unordered_map_hasherIS7_S9_NS_4hashIS7_EENS_8equal_toIS7_EELb1EEENS_21__unordered_map_equalIS7_S9_SE_SC_Lb1EEENS5_IS9_EEE17__deallocate_nodeEPNS_16__hash_node_baseIPNS_11__hash_nodeIS9_S8_EEEE
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB8nn200100Ev
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B8nn200100ILi0EEEPKc
- __ZSt28__throw_bad_array_new_lengthB8nn200100v
- ___35-[_OSLogCatalogFilter readDSCUUIDs]_block_invoke
- ___35-[_OSLogCatalogFilter readDSCUUIDs]_block_invoke_2
- ___37-[_OSLogCatalogFilter isKeptCatalog:]_block_invoke
- ___48-[OSLogEventStore prepareWithCompletionHandler:]_block_invoke
- ___53-[OSLogEventLocalStore prepareWithCompletionHandler:]_block_invoke
- ___53-[OSLogEventLocalStore prepareWithCompletionHandler:]_block_invoke_2
- ___OSLogCopyTraceFile_implWithRepack_block_invoke.200
- ___block_descriptor_48_e8_32s40r_e9_v16?0^v8l
- __block_descriptor_tmp.2565
- __block_descriptor_tmp.29.3402
- __block_descriptor_tmp.3427
- __block_descriptor_tmp.4.3434
- __block_literal_global.1641
- __block_literal_global.180
- __block_literal_global.185
- __block_literal_global.187
- __block_literal_global.198
- __block_literal_global.2178
- __block_literal_global.2285
- __block_literal_global.2681
- __block_literal_global.2928
- __block_literal_global.3388
- __block_literal_global.3394
- __block_literal_global.4319
- __block_literal_global.4495
- __block_literal_global.62
- __block_literal_global.9.1642
- __block_literal_global.91
- __enumerateAndDecompressSubchunk_block_invoke.3572
- __enumerateArchiveIntoSource
- __enumerateDirectoryIntoSource
- __os_log_fmt_compose_format_copy
- __progress
- _ctf_copy_membnames
- _enumerateArchiveIntoSource.dirs
- _fdopen
- _objc_msgSend$addFilesToSource:forCollection:withProgress:
- _objc_msgSend$addProcessID:
- _objc_msgSend$addProcessLookupSubstr:
- _objc_msgSend$addSenderLookupSubstr:
- _objc_msgSend$addSubsystem:
- _objc_msgSend$addUUID:
- _objc_msgSend$containsProcessID:
- _objc_msgSend$containsProcessLookupSubstr:
- _objc_msgSend$containsSenderLookupSubstr:
- _objc_msgSend$containsSubsystemSubstr:
- _objc_msgSend$containsUUID:
- _objc_msgSend$currentProgress
- _objc_msgSend$generateUUIDSet
- _objc_msgSend$handleDSOFile:
- _objc_msgSend$isKeptCatalog:
- _objc_msgSend$localDBRefWithError:
- _objc_msgSend$processLeftExpression:andRightExpression:
- _objc_msgSend$readDSCUUIDs
- _objc_msgSend$readDSOUUIDs
- _objc_retainAutoreleaseReturnValue
- enumerateAndDecompressSubchunk.3571

```
