## Spotlight

> `/System/Library/PrivateFrameworks/Spotlight.framework/Versions/A/Spotlight`

```diff

-2400.22.400.0.0
-  __TEXT.__text: 0x961b0
-  __TEXT.__auth_stubs: 0x1f60
-  __TEXT.__objc_methlist: 0x466c
-  __TEXT.__const: 0x1862
-  __TEXT.__gcc_except_tab: 0x3844
-  __TEXT.__cstring: 0x669d
-  __TEXT.__oslogstring: 0x28ef
+2418.4.13.404.0
+  __TEXT.__text: 0x9aa6c
+  __TEXT.__auth_stubs: 0x2050
+  __TEXT.__objc_methlist: 0x494c
+  __TEXT.__const: 0x18a2
+  __TEXT.__gcc_except_tab: 0x3a64
+  __TEXT.__cstring: 0x655b
+  __TEXT.__oslogstring: 0x2aff
   __TEXT.__ustring: 0x2c
   __TEXT.__constg_swiftt: 0x6ac
-  __TEXT.__swift5_typeref: 0x627
+  __TEXT.__swift5_typeref: 0x63f
   __TEXT.__swift5_reflstr: 0x407
   __TEXT.__swift5_fieldmd: 0x554
   __TEXT.__swift5_types: 0x64

   __TEXT.__swift5_proto: 0xf0
   __TEXT.__swift_as_entry: 0x38
   __TEXT.__swift_as_ret: 0x48
-  __TEXT.__unwind_info: 0x1d00
-  __TEXT.__eh_frame: 0xa90
-  __TEXT.__objc_classname: 0x634
-  __TEXT.__objc_methname: 0xeb7f
-  __TEXT.__objc_methtype: 0x1454
-  __TEXT.__objc_stubs: 0xd000
-  __DATA_CONST.__got: 0x1050
+  __TEXT.__unwind_info: 0x1f70
+  __TEXT.__eh_frame: 0xae8
+  __TEXT.__objc_classname: 0x771
+  __TEXT.__objc_methname: 0xefed
+  __TEXT.__objc_methtype: 0x1552
+  __TEXT.__objc_stubs: 0xd4c0
+  __DATA_CONST.__got: 0x1078
   __DATA_CONST.__const: 0xbf8
   __DATA_CONST.__objc_classlist: 0x210
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3e88
-  __DATA_CONST.__objc_superrefs: 0x170
-  __DATA_CONST.__objc_arraydata: 0x9e8
-  __AUTH_CONST.__auth_got: 0xfc8
+  __DATA_CONST.__objc_selrefs: 0x3f78
+  __DATA_CONST.__objc_superrefs: 0x158
+  __DATA_CONST.__objc_arraydata: 0x9f8
+  __AUTH_CONST.__auth_got: 0x1040
   __AUTH_CONST.__auth_ptr: 0x220
-  __AUTH_CONST.__const: 0x33f8
-  __AUTH_CONST.__cfstring: 0x6960
-  __AUTH_CONST.__objc_const: 0x6aa0
+  __AUTH_CONST.__const: 0x3370
+  __AUTH_CONST.__cfstring: 0x6aa0
+  __AUTH_CONST.__objc_const: 0x6b40
   __AUTH_CONST.__objc_intobj: 0x780
   __AUTH_CONST.__objc_arrayobj: 0x288
-  __AUTH_CONST.__objc_dictobj: 0xa0
+  __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x628
   __AUTH.__data: 0x228
-  __DATA.__objc_ivar: 0x520
-  __DATA.__data: 0x848
-  __DATA.__bss: 0x1e80
+  __DATA.__objc_ivar: 0x530
+  __DATA.__data: 0x860
+  __DATA.__bss: 0x1ec0
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x1148
   __DATA_DIRTY.__data: 0x379
-  __DATA_DIRTY.__bss: 0x6b8
+  __DATA_DIRTY.__bss: 0x6a0
   __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: B2D83F1C-94B3-35A1-AE19-E7C025D85AC2
-  Functions: 2539
-  Symbols:   6110
+  UUID: 0796C28B-F40B-3685-8BEE-AF0171133E94
+  Functions: 2617
+  Symbols:   6276
   CStrings:  0
 
Symbols:
+ +[SPApplicationQuery sourceKind]
+ +[SPFileProviderServerQuery sourceKind]
+ +[SPFiltersQuery sourceKind]
+ +[SPFolderQuery searchDomain]
+ +[SPFolderQuery sourceKind]
+ +[SPGoToFilesQuery sourceKind]
+ +[SPKCalculatorQuery sourceKind]
+ +[SPKDataDetectorsStoreQuery sourceKind]
+ +[SPKDictionaryQuery sourceKind]
+ +[SPKParsecQuery sourceKind]
+ +[SPKWorldClockQuery sourceKind]
+ +[SPMetadataQuery sourceKind]
+ +[SPQueryTask(MixedRanking) _counterpartBundleIdentifierForOnenessApp:]
+ +[SPQueryTask(MixedRanking) _counterpartBundleIdentifierForOnenessApp:].cold.1
+ +[SPQueryTask(MixedRanking) responseContainsPriorityResult:queryId:redactedQuery:]
+ +[SPQueryTask(MixedRanking) responseContainsPriorityResult:queryId:redactedQuery:].cold.1
+ +[SPURLQuery searchDomain]
+ +[SPURLQuery sourceKind]
+ -[SPApplicationQuery _cancel]
+ -[SPApplicationQuery _start]
+ -[SPApplicationQuery beginQuerySignpostInterval]
+ -[SPApplicationQuery createActivity]
+ -[SPApplicationQuery endQuerySignpostInterval]
+ -[SPApplicationQuery queryResponseReceivedSignpostEvent:]
+ -[SPCoreSpotlightManagedQuery isManagedCoreSpotlightQuery]
+ -[SPCoreSpotlightQuery beginQuerySignpostInterval]
+ -[SPCoreSpotlightQuery completed:].cold.1
+ -[SPCoreSpotlightQuery endQuerySignpostInterval]
+ -[SPCoreSpotlightQuery foundItems:sendResponseImmediately:]
+ -[SPCoreSpotlightQuery gatherEnded].cold.1
+ -[SPCoreSpotlightQuery isManagedCoreSpotlightQuery]
+ -[SPCoreSpotlightQuery priorityGatherEnded].cold.1
+ -[SPCoreSpotlightQuery queryResponseReceivedSignpostEvent:]
+ -[SPFileProviderServerQuery _cancel]
+ -[SPFileProviderServerQuery _start]
+ -[SPFileProviderServerQuery beginQuerySignpostInterval]
+ -[SPFileProviderServerQuery createActivity]
+ -[SPFileProviderServerQuery endQuerySignpostInterval]
+ -[SPFileProviderServerQuery queryResponseReceivedSignpostEvent:]
+ -[SPFiltersQuery _start]
+ -[SPFiltersQuery beginQuerySignpostInterval]
+ -[SPFiltersQuery createActivity]
+ -[SPFiltersQuery endQuerySignpostInterval]
+ -[SPFiltersQuery queryResponseReceivedSignpostEvent:]
+ -[SPFolderQuery _start]
+ -[SPFolderQuery beginQuerySignpostInterval]
+ -[SPFolderQuery createActivity]
+ -[SPFolderQuery endQuerySignpostInterval]
+ -[SPFolderQuery queryResponseReceivedSignpostEvent:]
+ -[SPGoToFilesQuery _start]
+ -[SPGoToFilesQuery beginQuerySignpostInterval]
+ -[SPGoToFilesQuery createActivity]
+ -[SPGoToFilesQuery endQuerySignpostInterval]
+ -[SPGoToFilesQuery queryResponseReceivedSignpostEvent:]
+ -[SPKCalculatorQuery _start]
+ -[SPKCalculatorQuery createActivity]
+ -[SPKDataDetectorsStoreQuery _cancel]
+ -[SPKDataDetectorsStoreQuery _start]
+ -[SPKDataDetectorsStoreQuery createActivity]
+ -[SPKDictionaryQuery _start]
+ -[SPKDictionaryQuery _start].cold.1
+ -[SPKDictionaryQuery createActivity]
+ -[SPKParsecQuery _cancel]
+ -[SPKParsecQuery _start]
+ -[SPKParsecQuery beginQuerySignpostInterval]
+ -[SPKParsecQuery createActivity]
+ -[SPKParsecQuery endQuerySignpostInterval]
+ -[SPKParsecQuery queryResponseReceivedSignpostEvent:]
+ -[SPKWorldClockQuery _start]
+ -[SPKWorldClockQuery createActivity]
+ -[SPMetadataPattern copyForConcurrentUse]
+ -[SPMetadataQuery _cancel]
+ -[SPMetadataQuery _start]
+ -[SPMetadataQuery beginQuerySignpostInterval]
+ -[SPMetadataQuery createActivity]
+ -[SPMetadataQuery endQuerySignpostInterval]
+ -[SPMetadataQuery queryResponseReceivedSignpostEvent:]
+ -[SPMultiMetadataPattern copyForConcurrentUse]
+ -[SPQueryTask logOwner]
+ -[SPQueryTask logToken]
+ -[SPQueryTask setLogToken:]
+ -[SPSimpleMetadataPattern copyForConcurrentUse]
+ -[SPURLQuery _start]
+ -[SPURLQuery createActivity]
+ GCC_except_table103
+ GCC_except_table11
+ GCC_except_table111
+ GCC_except_table141
+ GCC_except_table57
+ GCC_except_table68
+ GCC_except_table69
+ GCC_except_table71
+ OBJC_IVAR_$_SPApplicationQuery._fuzzy
+ OBJC_IVAR_$_SPQueryTask._logOwner
+ OBJC_IVAR_$_SPQueryTask._logToken
+ OBJC_IVAR_$_SPSimpleMetadataPattern._isCoreSpotlight
+ SPUISSafariContentTypeCloudTab_block_invoke.onceToken.879
+ _CFStringCreateWithFormat
+ _MDFdTokenOwnerCreateForQuery
+ _MDFdTokenOwnerGetToken
+ _OBJC_CLASS_$_SSSearchToolRankingManager
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _PRSRankingClockBundleString
+ _PRSRankingMixedRankingMainSectionBundleString
+ _PRSRankingMixedRankingServerSectionBundleString
+ _SSEnableSearchToolCerberus
+ _SSEnableSearchToolDebugMode
+ _ZL34logSPResultValueItemHashTableEntryyyPK8NSStringPvPS_RK31SPResultValueItemHashTableEntry.cold.1
+ _ZN12IndexResults13collectResultEyyPK8NSStringP16CSSearchableItemd.cold.1
+ __119-[SPQueryTask(Ranking) rankAndPrune:maxResults:totalResultCount:query:currentLocale:isAdvancedQuerySyntax:currentTime:]_block_invoke.1006
+ __23-[SPZKWQueryTask start]_block_invoke.560
+ __23-[SPZKWQueryTask start]_block_invoke.560.cold.1
+ __23-[SPZKWQueryTask start]_block_invoke.571
+ __23-[SPZKWQueryTask start]_block_invoke.572
+ __23-[SPZKWQueryTask start]_block_invoke.576
+ __23-[SPZKWQueryTask start]_block_invoke.576.cold.1
+ __23-[SPZKWQueryTask start]_block_invoke.576.cold.2
+ __23-[SPZKWQueryTask start]_block_invoke.576.cold.3
+ __23-[SPZKWQueryTask start]_block_invoke.580
+ __23-[SPZKWQueryTask start]_block_invoke.580.cold.1
+ __23-[SPZKWQueryTask start]_block_invoke.580.cold.2
+ __23-[SPZKWQueryTask start]_block_invoke.592
+ __26-[SPMetadataQuery _cancel]_block_invoke.568
+ __28-[SPApplicationQuery _start]_block_invoke.375
+ __28-[SPApplicationQuery _start]_block_invoke.378
+ __28-[SPApplicationQuery _start]_block_invoke.381
+ __28-[SPKCalculatorQuery _start]_block_invoke.90
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke.977
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke.982
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke.988
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke.991
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke_2.978
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke_2.983
+ __35-[SPCoreSpotlightResult markAsUsed]_block_invoke.203
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.834
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.880
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.920
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.920.cold.1
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_2.837
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_2.921
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_3.857
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_3.924
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.795
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.800
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.805
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.807
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.812
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.796
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.801
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.806
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.808
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.813
+ __50-[SPApplicationQuery _sendFilteredResponseOfKind:]_block_invoke.726
+ __50-[SPApplicationQuery _sendFilteredResponseOfKind:]_block_invoke.730
+ __50-[SPApplicationQuery _sendFilteredResponseOfKind:]_block_invoke.744
+ __56-[SPCoreSpotlightQuery findMatchingKeyboardAliasActions]_block_invoke.826
+ __56-[SPCoreSpotlightQuery findMatchingKeyboardAliasActions]_block_invoke.829
+ __59+[SPApplicationQuery _createApplicationsQueryWithIsUpdate:]_block_invoke.277
+ __59-[SPQueryTask(MixedRanking) dedupCalendarRecurringResults:]_block_invoke.735
+ __61-[SPQueryTask(Ranking) dedupeQuickWebsiteResultsForSections:]_block_invoke.779
+ __96+[SPApplicationQuery _createCSQueryOnDispatchGroup:bundleIds:queryString:subQueryKind:isUpdate:]_block_invoke.301
+ __96+[SPApplicationQuery _createCSQueryOnDispatchGroup:bundleIds:queryString:subQueryKind:isUpdate:]_block_invoke.304
+ __OBJC_$_CLASS_METHODS_SPFolderQuery
+ __OBJC_$_CLASS_METHODS_SPURLQuery
+ __SPProcessResultsInSection_block_invoke.694
+ __SPProcessResultsInSection_block_invoke.710
+ __ZL34logSPResultValueItemHashTableEntryyyPK8NSStringPvPS_RK31SPResultValueItemHashTableEntry
+ __ZN12IndexResults13collectResultEyyPK8NSStringP16CSSearchableItemd
+ __ZNKSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_EFbS2_S2_EE7__cloneEPNS0_6__baseIS7_EE
+ __ZNKSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_EFbS2_S2_EE7__cloneEv
+ __ZNSt3__110__function12__value_funcIFb17SPResultValueItemS2_EEC2B9nqn210106EOS4_
+ __ZNSt3__110__function12__value_funcIFb17SPResultValueItemS2_EEC2B9nqn210106ERKS4_
+ __ZNSt3__110__function12__value_funcIFb17SPResultValueItemS2_EED2B9nqn210106Ev
+ __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_EFbS2_S2_EE18destroy_deallocateEv
+ __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_EFbS2_S2_EE7destroyEv
+ __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_EFbS2_S2_EED0Ev
+ __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_EFbS2_S2_EED1Ev
+ __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_EFbS2_S2_EEclEOS2_S9_
+ __ZNSt3__110__pop_heapB9nqn210106INS_17_ClassicAlgPolicyENS_8functionIFb17SPResultValueItemS3_EEENS_11__wrap_iterIPS3_EEEEvT1_S9_RT0_NS_15iterator_traitsIS9_E15difference_typeE
+ __ZNSt3__111__sift_downB9nqn210106INS_17_ClassicAlgPolicyERNS_8functionIFb17SPResultValueItemS3_EEENS_11__wrap_iterIPS3_EEEEvT1_OT0_NS_15iterator_traitsISA_E15difference_typeESA_
+ __ZNSt3__114__split_bufferI17SPResultValueItemRNS_9allocatorIS1_EEE5clearB9nqn210106Ev
+ __ZNSt3__116allocator_traitsINS_9allocatorI17SPResultValueItemEEE7destroyB9nqn210106IS2_Li0EEEvRS3_PT_
+ __ZNSt3__116allocator_traitsINS_9allocatorI17SPResultValueItemEEE9constructB9nqn210106IS2_JRS2_ELi0EEEvRS3_PT_DpOT0_
+ __ZNSt3__117__floyd_sift_downB9nqn210106INS_17_ClassicAlgPolicyERNS_8functionIFb17SPResultValueItemS3_EEENS_11__wrap_iterIPS3_EEEET1_SA_OT0_NS_15iterator_traitsISA_E15difference_typeE
+ __ZNSt3__119__allocate_at_leastB9nqn210106INS_9allocatorI12IndexResultsEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
+ __ZNSt3__119__allocate_at_leastB9nqn210106INS_9allocatorI17SPResultValueItemEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
+ __ZNSt3__119__allocate_at_leastB9nqn210106INS_9allocatorI31SPResultValueItemHashTableEntryEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
+ __ZNSt3__125__throw_bad_function_callB9nqn210106Ev
+ __ZNSt3__134__uninitialized_allocator_relocateB9nqn210106INS_9allocatorI12IndexResultsEEPS2_EEvRT_T0_S7_S7_
+ __ZNSt3__134__uninitialized_allocator_relocateB9nqn210106INS_9allocatorI17SPResultValueItemEEPS2_EEvRT_T0_S7_S7_
+ __ZNSt3__135__uninitialized_allocator_copy_implB9nqn210106INS_9allocatorI31SPResultValueItemHashTableEntryEEPS2_S4_S4_EET2_RT_T0_T1_S5_
+ __ZNSt3__16vectorI12IndexResultsNS_9allocatorIS1_EEE16__destroy_vectorclB9nqn210106Ev
+ __ZNSt3__16vectorI12IndexResultsNS_9allocatorIS1_EEE20__throw_length_errorB9nqn210106Ev
+ __ZNSt3__16vectorI12IndexResultsNS_9allocatorIS1_EEE20__throw_out_of_rangeB9nqn210106Ev
+ __ZNSt3__16vectorI12IndexResultsNS_9allocatorIS1_EEE5clearB9nqn210106Ev
+ __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE11__vallocateB9nqn210106Em
+ __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE16__destroy_vectorclB9nqn210106Ev
+ __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE16__init_with_sizeB9nqn210106IPS1_S6_EEvT_T0_m
+ __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE20__throw_length_errorB9nqn210106Ev
+ __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE5clearB9nqn210106Ev
+ __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE11__vallocateB9nqn210106Em
+ __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE16__destroy_vectorclB9nqn210106Ev
+ __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE16__init_with_sizeB9nqn210106IPS1_S6_EEvT_T0_m
+ __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE20__throw_length_errorB9nqn210106Ev
+ __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE5clearB9nqn210106Ev
+ __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEEC2B9nqn210106EmRKS1_
+ __ZNSt3__19__sift_upB9nqn210106INS_17_ClassicAlgPolicyERNS_8functionIFb17SPResultValueItemS3_EEENS_11__wrap_iterIPS3_EEEEvT1_SA_OT0_NS_15iterator_traitsISA_E15difference_typeE
+ __ZSt28__throw_bad_array_new_lengthB9nqn210106v
+ __ZTVNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_EFbS2_S2_EEE
+ ___20-[SPURLQuery _start]_block_invoke
+ ___23-[SPFolderQuery _start]_block_invoke
+ ___24-[SPKParsecQuery _start]_block_invoke
+ ___24-[SPKParsecQuery _start]_block_invoke_2
+ ___25-[SPMetadataQuery _start]_block_invoke
+ ___26-[SPGoToFilesQuery _start]_block_invoke
+ ___26-[SPMetadataQuery _cancel]_block_invoke
+ ___28-[SPApplicationQuery _start]_block_invoke
+ ___28-[SPKCalculatorQuery _start]_block_invoke
+ ___28-[SPKDictionaryQuery _start]_block_invoke
+ ___28-[SPKWorldClockQuery _start]_block_invoke
+ ___29-[SPApplicationQuery _cancel]_block_invoke
+ ___35-[SPFileProviderServerQuery _start]_block_invoke
+ ___35-[SPFileProviderServerQuery _start]_block_invoke_2
+ ___36-[SPFileProviderServerQuery _cancel]_block_invoke
+ ___36-[SPKDataDetectorsStoreQuery _start]_block_invoke
+ ___71+[SPQueryTask(MixedRanking) _counterpartBundleIdentifierForOnenessApp:]_block_invoke
+ ___82+[SPQueryTask(MixedRanking) responseContainsPriorityResult:queryId:redactedQuery:]_block_invoke
+ ___block_descriptor_40_e8_32s_e5_i8?0l
+ ___block_descriptor_41_e8_32w_e5_v8?0l
+ ___block_descriptor_65_e8_32s40r48r_e17_v16?0"NSError"8l
+ ___block_descriptor_88_e8_32s40s48s56bs_e8_v16?0Q8l
+ ___copy_helper_block_e8_32s40s48s56b
+ ___error
+ __block_literal_global.1105
+ __block_literal_global.1107
+ __block_literal_global.205
+ __block_literal_global.228
+ __block_literal_global.253
+ __block_literal_global.255
+ __block_literal_global.258
+ __block_literal_global.263
+ __block_literal_global.268
+ __block_literal_global.323
+ __block_literal_global.356
+ __block_literal_global.397
+ __block_literal_global.550
+ __block_literal_global.562
+ __block_literal_global.597
+ __block_literal_global.601
+ __block_literal_global.612
+ __block_literal_global.627
+ __block_literal_global.704
+ __block_literal_global.706
+ __block_literal_global.709
+ __block_literal_global.710
+ __block_literal_global.717
+ __block_literal_global.724
+ __block_literal_global.729
+ __block_literal_global.732
+ __block_literal_global.737
+ __block_literal_global.749
+ __block_literal_global.750
+ __block_literal_global.785
+ __block_literal_global.805
+ __block_literal_global.813
+ __block_literal_global.829
+ __block_literal_global.836
+ __block_literal_global.840
+ __block_literal_global.882
+ __block_literal_global.923
+ __block_literal_global.926
+ __createResultForLockedQuery_block_invoke.888
+ __getGreaterOperator_block_invoke.1078
+ __getGreaterOperator_block_invoke.1081
+ __md_fd_token_valid
+ __md_fd_token_write
+ __md_utf8_cstr
+ __os_activity_create
+ __os_activity_current
+ _counterpartBundleIdentifierForOnenessApp:.counterpartBundleIdentifiers
+ _counterpartBundleIdentifierForOnenessApp:.onceToken
+ _extractFirstTextFromQUParse
+ _extractSearchTermFromQUParse
+ _getpid
+ _isAppOnlySearch
+ _objc_msgSend$_counterpartBundleIdentifierForOnenessApp:
+ _objc_msgSend$beginMatchingExtensionsWithAttributes:completion:
+ _objc_msgSend$blendResults
+ _objc_msgSend$cStringUsingEncoding:
+ _objc_msgSend$code
+ _objc_msgSend$containerIdentifier
+ _objc_msgSend$containingBundleIdentifier
+ _objc_msgSend$copyForConcurrentUse
+ _objc_msgSend$endMatchingExtensions:
+ _objc_msgSend$extensionsWithMatchingAttributes:completion:
+ _objc_msgSend$fetchDomainsSupportingSearchOnServerWithCompletionBlock:
+ _objc_msgSend$foundItems:sendResponseImmediately:
+ _objc_msgSend$init
+ _objc_msgSend$initWithAttrs:bundleID:groupName:isSearchToolClient:
+ _objc_msgSend$initWithDictionary:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$intentScore
+ _objc_msgSend$isAppOnlySearch
+ _objc_msgSend$isManagedCoreSpotlightQuery
+ _objc_msgSend$localizedStringByJoiningStrings:
+ _objc_msgSend$logToken
+ _objc_msgSend$pqaEntityTypes
+ _objc_msgSend$pqaUseOfflineMode
+ _objc_msgSend$processSections:queryContext:
+ _objc_msgSend$qu
+ _objc_msgSend$querySignpostId
+ _objc_msgSend$queryState
+ _objc_msgSend$responseContainsPriorityResult:queryId:redactedQuery:
+ _objc_msgSend$rootURLForProviderDomainID:cachePolicy:error:
+ _objc_msgSend$searchToolQUSignals
+ _objc_msgSend$sendEmptyResponseIfNecessary
+ _objc_msgSend$setAttribute:
+ _objc_msgSend$setChangedAttributesHandler:
+ _objc_msgSend$setEncapsulationStyle:
+ _objc_msgSend$setFoundAttributesHandler:
+ _objc_msgSend$setIsAppOnlySearch:
+ _objc_msgSend$setIsEmphasized:
+ _objc_msgSend$setLogToken:
+ _objc_msgSend$setQu:
+ _objc_msgSend$setQuerySignpostId:
+ _objc_msgSend$setTextColor:
+ _objc_msgSend$spQUParses
+ _objc_msgSend$tokensForLabel:
+ _object_getClassName
+ _os_activity_scope_enter
+ _os_activity_scope_leave
+ _start.definitionString1
+ _start.definitionString2
+ _start.onceToken1
+ _strlen
+ _swift_arrayInitWithTakeBackToFront
+ _swift_arrayInitWithTakeFrontToBack
+ _swift_willThrowTypedImpl
+ _symbolic _____Sg 7ToolKit19ParameterDefinitionV
+ _symbolic _____Sg_ABt 7ToolKit10TypedValueO
+ _symbolic _____Sg_ABt 9Spotlight16SPPreferenceRuleV
+ block_copy_helper.180
+ block_copy_helper.191
+ block_copy_helper.197
+ block_copy_helper.200
+ block_descriptor.182
+ block_descriptor.193
+ block_descriptor.199
+ block_descriptor.202
+ block_destroy_helper.181
+ block_destroy_helper.192
+ block_destroy_helper.198
+ block_destroy_helper.201
+ objectdestroy.189Tm
+ objectdestroy.212Tm
+ responseContainsPriorityResult:queryId:redactedQuery:.onceToken
+ responseContainsPriorityResult:queryId:redactedQuery:.sPriorityBundleIDs
- +[SPQueryTask(MixedRanking) initialize]
- +[SPQueryTask(MixedRanking) initialize].cold.1
- -[SPApplicationQuery cancel]
- -[SPApplicationQuery start]
- -[SPFileProviderServerQuery cancel]
- -[SPFileProviderServerQuery start]
- -[SPFiltersQuery start]
- -[SPFolderQuery start]
- -[SPGoToFilesQuery start]
- -[SPKCalculatorQuery start]
- -[SPKDataDetectorsStoreQuery cancel]
- -[SPKDataDetectorsStoreQuery start]
- -[SPKDictionaryQuery start]
- -[SPKDictionaryQuery start].cold.1
- -[SPKParsecQuery cancel]
- -[SPKParsecQuery start]
- -[SPKWorldClockQuery start]
- -[SPMetadataQuery cancel]
- -[SPMetadataQuery start]
- -[SPURLQuery start]
- GCC_except_table136
- GCC_except_table5
- GCC_except_table58
- GCC_except_table60
- GCC_except_table61
- GCC_except_table62
- GCC_except_table9
- GCC_except_table97
- SPUISSafariContentTypeCloudTab_block_invoke.onceToken.873
- _ZL34logSPResultValueItemHashTableEntryyPK8NSStringPvPS_RK31SPResultValueItemHashTableEntry.cold.1
- _ZN12IndexResults13collectResultEyPK8NSStringP16CSSearchableItemd.cold.1
- __119-[SPQueryTask(Ranking) rankAndPrune:maxResults:totalResultCount:query:currentLocale:isAdvancedQuerySyntax:currentTime:]_block_invoke.999
- __23-[SPZKWQueryTask start]_block_invoke.554
- __23-[SPZKWQueryTask start]_block_invoke.554.cold.1
- __23-[SPZKWQueryTask start]_block_invoke.565
- __23-[SPZKWQueryTask start]_block_invoke.566
- __23-[SPZKWQueryTask start]_block_invoke.570
- __23-[SPZKWQueryTask start]_block_invoke.570.cold.1
- __23-[SPZKWQueryTask start]_block_invoke.570.cold.2
- __23-[SPZKWQueryTask start]_block_invoke.570.cold.3
- __23-[SPZKWQueryTask start]_block_invoke.574
- __23-[SPZKWQueryTask start]_block_invoke.574.cold.1
- __23-[SPZKWQueryTask start]_block_invoke.574.cold.2
- __23-[SPZKWQueryTask start]_block_invoke.586
- __25-[SPMetadataQuery cancel]_block_invoke.566
- __27-[SPKCalculatorQuery start]_block_invoke.86
- __32-[SPMetadataQuery _prepareQuery]_block_invoke.975
- __32-[SPMetadataQuery _prepareQuery]_block_invoke.980
- __32-[SPMetadataQuery _prepareQuery]_block_invoke.986
- __32-[SPMetadataQuery _prepareQuery]_block_invoke.989
- __32-[SPMetadataQuery _prepareQuery]_block_invoke_2.976
- __32-[SPMetadataQuery _prepareQuery]_block_invoke_2.981
- __35-[SPCoreSpotlightResult markAsUsed]_block_invoke.197
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.828
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.874
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.914
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.914.cold.1
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_2.831
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_2.915
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_3.851
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_3.918
- __42-[SPApplicationQuery startWithFuzzyValue:]_block_invoke.374
- __42-[SPApplicationQuery startWithFuzzyValue:]_block_invoke.377
- __42-[SPApplicationQuery startWithFuzzyValue:]_block_invoke.378
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.786
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.791
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.796
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.798
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.803
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.787
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.792
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.797
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.799
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.804
- __50-[SPApplicationQuery _sendFilteredResponseOfKind:]_block_invoke.724
- __50-[SPApplicationQuery _sendFilteredResponseOfKind:]_block_invoke.738
- __56-[SPCoreSpotlightQuery findMatchingKeyboardAliasActions]_block_invoke.814
- __56-[SPCoreSpotlightQuery findMatchingKeyboardAliasActions]_block_invoke.817
- __59+[SPApplicationQuery _createApplicationsQueryWithIsUpdate:]_block_invoke.267
- __59-[SPQueryTask(MixedRanking) dedupCalendarRecurringResults:]_block_invoke.731
- __61-[SPQueryTask(Ranking) dedupeQuickWebsiteResultsForSections:]_block_invoke.773
- __96+[SPApplicationQuery _createCSQueryOnDispatchGroup:bundleIds:queryString:subQueryKind:isUpdate:]_block_invoke.297
- __96+[SPApplicationQuery _createCSQueryOnDispatchGroup:bundleIds:queryString:subQueryKind:isUpdate:]_block_invoke.300
- __SPProcessResultsInSection_block_invoke.688
- __SPProcessResultsInSection_block_invoke.704
- __ZL34logSPResultValueItemHashTableEntryyPK8NSStringPvPS_RK31SPResultValueItemHashTableEntry
- __ZN12IndexResults13collectResultEyPK8NSStringP16CSSearchableItemd
- __ZNKSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_ENS_9allocatorIS6_EEFbS2_S2_EE7__cloneEPNS0_6__baseIS9_EE
- __ZNKSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_ENS_9allocatorIS6_EEFbS2_S2_EE7__cloneEv
- __ZNSt3__110__function12__value_funcIFb17SPResultValueItemS2_EEC2B8nn200100EOS4_
- __ZNSt3__110__function12__value_funcIFb17SPResultValueItemS2_EEC2B8nn200100ERKS4_
- __ZNSt3__110__function12__value_funcIFb17SPResultValueItemS2_EED2B8nn200100Ev
- __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_ENS_9allocatorIS6_EEFbS2_S2_EE18destroy_deallocateEv
- __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_ENS_9allocatorIS6_EEFbS2_S2_EE7destroyEv
- __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_ENS_9allocatorIS6_EEFbS2_S2_EED0Ev
- __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_ENS_9allocatorIS6_EEFbS2_S2_EED1Ev
- __ZNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_ENS_9allocatorIS6_EEFbS2_S2_EEclEOS2_SB_
- __ZNSt3__110__pop_heapB8nn200100INS_17_ClassicAlgPolicyENS_8functionIFb17SPResultValueItemS3_EEENS_11__wrap_iterIPS3_EEEEvT1_S9_RT0_NS_15iterator_traitsIS9_E15difference_typeE
- __ZNSt3__111__sift_downB8nn200100INS_17_ClassicAlgPolicyERNS_8functionIFb17SPResultValueItemS3_EEENS_11__wrap_iterIPS3_EEEEvT1_OT0_NS_15iterator_traitsISA_E15difference_typeESA_
- __ZNSt3__114__split_bufferI17SPResultValueItemRNS_9allocatorIS1_EEE5clearB8nn200100Ev
- __ZNSt3__116allocator_traitsINS_9allocatorI17SPResultValueItemEEE7destroyB8nn200100IS2_Li0EEEvRS3_PT_
- __ZNSt3__116allocator_traitsINS_9allocatorI17SPResultValueItemEEE9constructB8nn200100IS2_JRS2_ELi0EEEvRS3_PT_DpOT0_
- __ZNSt3__117__floyd_sift_downB8nn200100INS_17_ClassicAlgPolicyERNS_8functionIFb17SPResultValueItemS3_EEENS_11__wrap_iterIPS3_EEEET1_SA_OT0_NS_15iterator_traitsISA_E15difference_typeE
- __ZNSt3__119__allocate_at_leastB8nn200100INS_9allocatorI12IndexResultsEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
- __ZNSt3__119__allocate_at_leastB8nn200100INS_9allocatorI17SPResultValueItemEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
- __ZNSt3__119__allocate_at_leastB8nn200100INS_9allocatorI31SPResultValueItemHashTableEntryEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
- __ZNSt3__125__throw_bad_function_callB8nn200100Ev
- __ZNSt3__134__uninitialized_allocator_relocateB8nn200100INS_9allocatorI12IndexResultsEEPS2_EEvRT_T0_S7_S7_
- __ZNSt3__134__uninitialized_allocator_relocateB8nn200100INS_9allocatorI17SPResultValueItemEEPS2_EEvRT_T0_S7_S7_
- __ZNSt3__135__uninitialized_allocator_copy_implB8nn200100INS_9allocatorI31SPResultValueItemHashTableEntryEEPS2_S4_S4_EET2_RT_T0_T1_S5_
- __ZNSt3__16vectorI12IndexResultsNS_9allocatorIS1_EEE16__destroy_vectorclB8nn200100Ev
- __ZNSt3__16vectorI12IndexResultsNS_9allocatorIS1_EEE20__throw_length_errorB8nn200100Ev
- __ZNSt3__16vectorI12IndexResultsNS_9allocatorIS1_EEE20__throw_out_of_rangeB8nn200100Ev
- __ZNSt3__16vectorI12IndexResultsNS_9allocatorIS1_EEE5clearB8nn200100Ev
- __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE11__vallocateB8nn200100Em
- __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE16__destroy_vectorclB8nn200100Ev
- __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE16__init_with_sizeB8nn200100IPS1_S6_EEvT_T0_m
- __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE20__throw_length_errorB8nn200100Ev
- __ZNSt3__16vectorI17SPResultValueItemNS_9allocatorIS1_EEE5clearB8nn200100Ev
- __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE11__vallocateB8nn200100Em
- __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE16__destroy_vectorclB8nn200100Ev
- __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE16__init_with_sizeB8nn200100IPS1_S6_EEvT_T0_m
- __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE20__throw_length_errorB8nn200100Ev
- __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEE5clearB8nn200100Ev
- __ZNSt3__16vectorI31SPResultValueItemHashTableEntryNS_9allocatorIS1_EEEC2B8nn200100EmRKS1_
- __ZNSt3__19__sift_upB8nn200100INS_17_ClassicAlgPolicyERNS_8functionIFb17SPResultValueItemS3_EEENS_11__wrap_iterIPS3_EEEEvT1_SA_OT0_NS_15iterator_traitsISA_E15difference_typeE
- __ZSt28__throw_bad_array_new_lengthB8nn200100v
- __ZTVNSt3__110__function6__funcIPDoFbRK17SPResultValueItemS4_ENS_9allocatorIS6_EEFbS2_S2_EEE
- ___19-[SPURLQuery start]_block_invoke
- ___22-[SPFolderQuery start]_block_invoke
- ___23-[SPKParsecQuery start]_block_invoke
- ___23-[SPKParsecQuery start]_block_invoke_2
- ___24-[SPMetadataQuery start]_block_invoke
- ___25-[SPGoToFilesQuery start]_block_invoke
- ___25-[SPMetadataQuery cancel]_block_invoke
- ___27-[SPKCalculatorQuery start]_block_invoke
- ___27-[SPKDictionaryQuery start]_block_invoke
- ___27-[SPKWorldClockQuery start]_block_invoke
- ___28-[SPApplicationQuery cancel]_block_invoke
- ___34-[SPFileProviderServerQuery start]_block_invoke
- ___34-[SPFileProviderServerQuery start]_block_invoke_2
- ___35-[SPFileProviderServerQuery cancel]_block_invoke
- ___35-[SPKDataDetectorsStoreQuery start]_block_invoke
- ___39+[SPQueryTask(MixedRanking) initialize]_block_invoke
- ___42-[SPApplicationQuery startWithFuzzyValue:]_block_invoke
- ___block_descriptor_41_e8_32s_e5_v8?0l
- ___block_descriptor_57_e8_32s40r_e17_v16?0"NSError"8l
- ___block_descriptor_88_e8_32s40s48s_e8_v16?0Q8l
- __block_literal_global.1089
- __block_literal_global.1091
- __block_literal_global.199
- __block_literal_global.222
- __block_literal_global.243
- __block_literal_global.247
- __block_literal_global.252
- __block_literal_global.257
- __block_literal_global.262
- __block_literal_global.319
- __block_literal_global.352
- __block_literal_global.395
- __block_literal_global.544
- __block_literal_global.556
- __block_literal_global.588
- __block_literal_global.599
- __block_literal_global.610
- __block_literal_global.621
- __block_literal_global.700
- __block_literal_global.705
- __block_literal_global.707
- __block_literal_global.708
- __block_literal_global.715
- __block_literal_global.716
- __block_literal_global.718
- __block_literal_global.723
- __block_literal_global.726
- __block_literal_global.736
- __block_literal_global.741
- __block_literal_global.779
- __block_literal_global.803
- __block_literal_global.807
- __block_literal_global.808
- __block_literal_global.830
- __block_literal_global.834
- __block_literal_global.876
- __block_literal_global.917
- __block_literal_global.920
- __createResultForLockedQuery_block_invoke.873
- __getGreaterOperator_block_invoke.1071
- __getGreaterOperator_block_invoke.1074
- _isEventSearchIntent
- _kdebug_trace
- _malloc
- _objc_msgSend$getEncodedData
- _objc_msgSend$getQueryStatePtr
- _objc_msgSend$isStarted
- _objc_msgSend$processSearchToolFinalResults:queryContext:
- _objc_msgSend$sendEmptyResponseIfNecessaryForSourceKind:
- _symbolic SS_SSt
- block_copy_helper.189
- block_copy_helper.198
- block_copy_helper.207
- block_copy_helper.211
- block_descriptor.191
- block_descriptor.200
- block_descriptor.209
- block_descriptor.213
- block_destroy_helper.190
- block_destroy_helper.199
- block_destroy_helper.208
- block_destroy_helper.212
- initialize.onceToken
- objectdestroy.196Tm
- objectdestroy.219Tm
- start.definitionString1
- start.definitionString2
- start.onceToken1

```
