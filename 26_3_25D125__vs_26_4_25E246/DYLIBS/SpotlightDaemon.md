## SpotlightDaemon

> `/System/Library/PrivateFrameworks/SpotlightDaemon.framework/Versions/A/SpotlightDaemon`

```diff

-2400.22.400.0.0
-  __TEXT.__text: 0xafa2c
-  __TEXT.__auth_stubs: 0x1c50
-  __TEXT.__objc_methlist: 0x42bc
-  __TEXT.__const: 0x360
-  __TEXT.__gcc_except_tab: 0x3d58
-  __TEXT.__cstring: 0x7c93
-  __TEXT.__oslogstring: 0x8f91
-  __TEXT.__unwind_info: 0x22b0
-  __TEXT.__objc_classname: 0x4db
-  __TEXT.__objc_methname: 0xe506
-  __TEXT.__objc_methtype: 0x254c
-  __TEXT.__objc_stubs: 0xb260
-  __DATA_CONST.__got: 0xa78
-  __DATA_CONST.__const: 0x480
-  __DATA_CONST.__objc_classlist: 0x168
+2418.4.13.404.0
+  __TEXT.__text: 0xbc9dc
+  __TEXT.__auth_stubs: 0x1d70
+  __TEXT.__objc_methlist: 0x461c
+  __TEXT.__const: 0x340
+  __TEXT.__cstring: 0x8877
+  __TEXT.__gcc_except_tab: 0x4158
+  __TEXT.__oslogstring: 0x9c7c
+  __TEXT.__unwind_info: 0x2618
+  __TEXT.__objc_classname: 0x5ad
+  __TEXT.__objc_methname: 0xf6c6
+  __TEXT.__objc_methtype: 0x2753
+  __TEXT.__objc_stubs: 0xc1c0
+  __DATA_CONST.__got: 0xb38
+  __DATA_CONST.__const: 0x548
+  __DATA_CONST.__objc_classlist: 0x1a0
   __DATA_CONST.__objc_catlist: 0x8
-  __DATA_CONST.__objc_protolist: 0x48
+  __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3438
+  __DATA_CONST.__objc_selrefs: 0x3818
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x100
-  __DATA_CONST.__objc_arraydata: 0x290
-  __AUTH_CONST.__auth_got: 0xe40
+  __DATA_CONST.__objc_superrefs: 0x128
+  __DATA_CONST.__objc_arraydata: 0x2c0
+  __AUTH_CONST.__auth_got: 0xed0
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x4b08
-  __AUTH_CONST.__cfstring: 0x6820
-  __AUTH_CONST.__objc_const: 0x51c8
-  __AUTH_CONST.__objc_arrayobj: 0x2b8
+  __AUTH_CONST.__const: 0x4e68
+  __AUTH_CONST.__cfstring: 0x7360
+  __AUTH_CONST.__objc_const: 0x5998
+  __AUTH_CONST.__objc_arrayobj: 0x318
   __AUTH_CONST.__objc_intobj: 0x1f8
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0xa0
-  __DATA.__objc_ivar: 0x448
-  __DATA.__data: 0x848
-  __DATA.__bss: 0xf0
+  __AUTH.__objc_data: 0x140
+  __DATA.__objc_ivar: 0x494
+  __DATA.__data: 0x7f0
+  __DATA.__bss: 0x120
   __DATA.__common: 0x4
-  __DATA_DIRTY.__objc_data: 0xd70
+  __DATA_DIRTY.__objc_data: 0xf00
   __DATA_DIRTY.__data: 0x158
-  __DATA_DIRTY.__bss: 0x4f8
+  __DATA_DIRTY.__bss: 0x528
   __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/Intents.framework/Versions/A/Intents
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
+  - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
   - /System/Library/PrivateFrameworks/BackgroundSystemTasks.framework/Versions/A/BackgroundSystemTasks
+  - /System/Library/PrivateFrameworks/BiomeLibrary.framework/Versions/A/BiomeLibrary
   - /System/Library/PrivateFrameworks/CacheDelete.framework/Versions/A/CacheDelete
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
+  - /System/Library/PrivateFrameworks/LoggingSupport.framework/Versions/A/LoggingSupport
   - /System/Library/PrivateFrameworks/MetadataUtilities.framework/Versions/A/MetadataUtilities
   - /System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag
   - /System/Library/PrivateFrameworks/PlugInKit.framework/Versions/A/PlugInKit

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libutil.dylib
-  UUID: E92F3E56-33BF-38C3-A1F6-5F009E3415ED
-  Functions: 2927
-  Symbols:   6699
+  UUID: 81702AE8-3E17-3C55-AB0C-55C4C52DF1E5
+  Functions: 3087
+  Symbols:   7144
   CStrings:  0
 
Symbols:
+ +[CSIndexingPipelineCompletenessCollector defaultInstance]
+ +[CSTestIndexAgent indexAgent:serviceName:]
+ +[CSTestSearchAgent searchAgent:serviceName:]
+ +[SPConcreteCoreSpotlightIndexer _clientDonationProgressAttributeWithName:]
+ -[CSBundleCompletenessAggregator .cxx_destruct]
+ -[CSBundleCompletenessAggregator allBundleIDs]
+ -[CSBundleCompletenessAggregator combinedScoreForBundle:]
+ -[CSBundleCompletenessAggregator donationCompletenessForBundle:]
+ -[CSBundleCompletenessAggregator donationProgressForBundle:]
+ -[CSBundleCompletenessAggregator initWithDonationProgressQueryResults:pipelineReports:]
+ -[CSBundleCompletenessAggregator overallPipelineReportAcrossAllBundles]
+ -[CSBundleCompletenessAggregator pipelineReportForBundle:]
+ -[CSBundleCompletenessAggregator weightForBundle:]
+ -[CSDonationProgressFetcher fetchDonationProgressForBundles:completionHandler:]
+ -[CSDonationProgressStreamRecorder .cxx_destruct]
+ -[CSDonationProgressStreamRecorder _convertDonationProgressToBiomeEvent:bundleID:clientIndexName:]
+ -[CSDonationProgressStreamRecorder deleteDonationProgressReportsForDeletedBundle:]
+ -[CSDonationProgressStreamRecorder donationPermitted]
+ -[CSDonationProgressStreamRecorder donationPermmited]
+ -[CSDonationProgressStreamRecorder setStreamSource:]
+ -[CSDonationProgressStreamRecorder streamSource]
+ -[CSDonationProgressStreamRecorder writeDonationProgress:bundleID:clientIndexName:]
+ -[CSDonationProgressStreamRecorder writeDonationProgress:bundleID:clientIndexName:].cold.1
+ -[CSIndexingPipelineCompletenessCollector .cxx_destruct]
+ -[CSIndexingPipelineCompletenessCollector fetchIndexingPipelineCompleteness:forBundles:completionHandler:]
+ -[CSIndexingPipelineCompletenessCollector fetchIndexingPipelineOverallCompleteness:completionHandler:]
+ -[CSIndexingPipelineCompletenessCollector initWithPipelineCompletenessStorage:donationProgressFetcher:]
+ -[CSSearchAgent _prepareQueryContext:searchConnection:].cold.3
+ -[CSSearchAgent startQuery:].cold.4
+ -[MDSearchableIndexService allowCarPlayApps]
+ -[MDSearchableIndexService handleCommand:info:].cold.3
+ -[MDSearchableIndexService processFetchIndexingPipelineCompletenessMessage:]
+ -[MDSearchableIndexService processReportDonationProgressMessage:]
+ -[MDSearchableIndexService setAllowCarPlayApps:]
+ -[MeFixupContext .cxx_destruct]
+ -[MeFixupContext dataclass]
+ -[MeFixupContext debug]
+ -[MeFixupContext init]
+ -[MeFixupContext meCardDict]
+ -[MeFixupContext meCardPath]
+ -[MeFixupContext nameQueryDict]
+ -[MeFixupContext nameQueryFilePath]
+ -[MeFixupContext queries]
+ -[MeFixupContext queryFilePath]
+ -[MeFixupContext setDataclass:]
+ -[MeFixupContext setDebug:]
+ -[MeFixupContext setMeCardDict:]
+ -[MeFixupContext setMeCardPath:]
+ -[MeFixupContext setNameQueryDict:]
+ -[MeFixupContext setNameQueryFilePath:]
+ -[MeFixupContext setQueries:]
+ -[MeFixupContext setQueryFilePath:]
+ -[SDConnectionConfiguration allowCarPlayApps]
+ -[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:clientBundleID:resultsHandler:]
+ -[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:resultsHandler:]
+ -[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultQueue:resultsHandler:]
+ -[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:resultQueue:resultsHandler:]
+ -[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:liftingRules:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:clientBundleID:resultsHandler:]
+ -[SPConcreteCoreSpotlightIndexer fetchAllCompletedBundleIDs]
+ -[SPConcreteCoreSpotlightIndexer fetchConsumedAndLatestSerialNums:]
+ -[SPConcreteCoreSpotlightIndexer fetchMeCard:isNotCreateNewIndex:group:].cold.2
+ -[SPConcreteCoreSpotlightIndexer fetchMeCard:isNotCreateNewIndex:group:].cold.3
+ -[SPConcreteCoreSpotlightIndexer fetchMeCard:isNotCreateNewIndex:group:].cold.4
+ -[SPConcreteCoreSpotlightIndexer fetchMeCard:isNotCreateNewIndex:group:].cold.5
+ -[SPConcreteCoreSpotlightIndexer indexMeCardFirstTimeCheckedPath]
+ -[SPConcreteCoreSpotlightIndexer indexMeCardInfoPath]
+ -[SPConcreteCoreSpotlightIndexer issueDefrag:].cold.1
+ -[SPConcreteCoreSpotlightIndexer latestMeCardTime]
+ -[SPConcreteCoreSpotlightIndexer persistDonationProgress:fromBundle:clientIndexName:personaID:canCreateNewIndex:completionHandler:]
+ -[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]
+ -[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:].cold.1
+ -[SPConcreteCoreSpotlightIndexer removeDerivedMeDebug:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer resendMeCard:meCardTime:timeout:numRetries:numClientRetries:]
+ -[SPConcreteCoreSpotlightIndexer resendMeCard:meCardTime:timeout:numRetries:numClientRetries:].cold.1
+ -[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]
+ -[SPConcreteCoreSpotlightIndexer sendMeCard:]
+ -[SPConcreteCoreSpotlightIndexer setLatestMeCardTime:]
+ -[SPConcreteCoreSpotlightIndexer toSendMeCard]
+ -[SPConcreteCoreSpotlightIndexer toSendMeCard].cold.1
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMe:fullName:emails:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:context:].cold.1
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:context:].cold.2
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:context:].cold.3
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:context:].cold.4
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:context:].cold.5
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:context:].cold.6
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeRankingNot:nameTokens:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMe:nameTokens:alias:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeNot:nameTokens:alias:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingNot:nameTokens:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingOCR:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingOCRNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingOCRTextContentMatch:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingOCRTextContentMatchNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingPreExtraction:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingPreExtractionNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingSpan:fullName:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingSpanNot:fullName:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingTextContentMatchTokens:nameTokens:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingTextContentMatchTokensNot:nameTokens:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingToken:nameTokens:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingTokenNot:nameTokens:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeTextContentMatch:nameTokens:alias:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeTextContentMatchNot:nameTokens:alias:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsToMe:fullName:emails:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsToMeNot:fullName:emails:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsToMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedIsToMeRankingNot:nameTokens:group:forceMerge:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedMeAll:group:order:aliasName:fullName:nameTokens:givenNameTokens:nonGivenNameTokens:emails:context:]
+ -[SPConcreteCoreSpotlightIndexer updateDerivedMeAll:runAllStates:runOtherFixups:force:group:state:context:completion:]
+ -[SPCoreSpotlightIndexer fetchConsumedAndLatestSerialNums:completionHandler:]
+ -[SPCoreSpotlightIndexer persistDonationProgress:fromBundle:clientIndexName:protectionClass:personaID:options:completionHandler:]
+ -[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]
+ -[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities].cold.1
+ -[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities].cold.2
+ -[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities].cold.3
+ -[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities].cold.4
+ -[SPCoreSpotlightIndexer revokeExpiredItems:protected:expirationRef:]
+ -[SPCoreSpotlightIndexer startAllAgents]
+ GCC_except_table1017
+ GCC_except_table11
+ GCC_except_table112
+ GCC_except_table1123
+ GCC_except_table1129
+ GCC_except_table1130
+ GCC_except_table1137
+ GCC_except_table1138
+ GCC_except_table1147
+ GCC_except_table115
+ GCC_except_table1162
+ GCC_except_table1166
+ GCC_except_table1177
+ GCC_except_table1187
+ GCC_except_table1194
+ GCC_except_table1201
+ GCC_except_table1208
+ GCC_except_table1215
+ GCC_except_table1232
+ GCC_except_table124
+ GCC_except_table1297
+ GCC_except_table1299
+ GCC_except_table1305
+ GCC_except_table133
+ GCC_except_table134
+ GCC_except_table135
+ GCC_except_table1352
+ GCC_except_table1359
+ GCC_except_table137
+ GCC_except_table142
+ GCC_except_table1478
+ GCC_except_table154
+ GCC_except_table1545
+ GCC_except_table1548
+ GCC_except_table1549
+ GCC_except_table155
+ GCC_except_table1550
+ GCC_except_table1703
+ GCC_except_table178
+ GCC_except_table179
+ GCC_except_table180
+ GCC_except_table181
+ GCC_except_table182
+ GCC_except_table183
+ GCC_except_table210
+ GCC_except_table217
+ GCC_except_table230
+ GCC_except_table240
+ GCC_except_table241
+ GCC_except_table244
+ GCC_except_table245
+ GCC_except_table248
+ GCC_except_table257
+ GCC_except_table258
+ GCC_except_table271
+ GCC_except_table293
+ GCC_except_table296
+ GCC_except_table298
+ GCC_except_table300
+ GCC_except_table313
+ GCC_except_table321
+ GCC_except_table359
+ GCC_except_table369
+ GCC_except_table381
+ GCC_except_table414
+ GCC_except_table439
+ GCC_except_table466
+ GCC_except_table487
+ GCC_except_table488
+ GCC_except_table50
+ GCC_except_table515
+ GCC_except_table52
+ GCC_except_table542
+ GCC_except_table555
+ GCC_except_table558
+ GCC_except_table57
+ GCC_except_table60
+ GCC_except_table611
+ GCC_except_table622
+ GCC_except_table63
+ GCC_except_table648
+ GCC_except_table654
+ GCC_except_table667
+ GCC_except_table668
+ GCC_except_table679
+ GCC_except_table701
+ GCC_except_table71
+ GCC_except_table727
+ GCC_except_table728
+ GCC_except_table729
+ GCC_except_table74
+ GCC_except_table753
+ GCC_except_table817
+ GCC_except_table838
+ GCC_except_table859
+ GCC_except_table863
+ GCC_except_table896
+ GCC_except_table950
+ GCC_except_table951
+ GCC_except_table960
+ GCC_except_table976
+ GCC_except_table977
+ OBJC_IVAR_$_CSBundleCompletenessAggregator._cachedImputedBundleWeights
+ OBJC_IVAR_$_CSBundleCompletenessAggregator._donationProgresByBundle
+ OBJC_IVAR_$_CSBundleCompletenessAggregator._pipelineReportsByBundle
+ OBJC_IVAR_$_CSDonationProgressStreamRecorder._donationPermitted
+ OBJC_IVAR_$_CSDonationProgressStreamRecorder._streamSource
+ OBJC_IVAR_$_CSIndexingPipelineCompletenessCollector._donationProgressFetcher
+ OBJC_IVAR_$_CSIndexingPipelineCompletenessCollector._pipelineCompleteness
+ OBJC_IVAR_$_MDSearchableIndexService._allowCarPlayApps
+ OBJC_IVAR_$_MeFixupContext._dataclass
+ OBJC_IVAR_$_MeFixupContext._debug
+ OBJC_IVAR_$_MeFixupContext._meCardDict
+ OBJC_IVAR_$_MeFixupContext._meCardPath
+ OBJC_IVAR_$_MeFixupContext._nameQueryDict
+ OBJC_IVAR_$_MeFixupContext._nameQueryFilePath
+ OBJC_IVAR_$_MeFixupContext._queries
+ OBJC_IVAR_$_MeFixupContext._queryFilePath
+ OBJC_IVAR_$_SDConnectionConfiguration._allowCarPlayApps
+ OBJC_IVAR_$_SPConcreteCoreSpotlightIndexer._donationProgressStreamRecorder
+ OBJC_IVAR_$_SPConcreteCoreSpotlightIndexer._latestMeCardTime
+ OBJC_IVAR_$_SpotlightReceiverConnection._setupOnce
+ _BiomeLibrary
+ _CSIndexAgentTestMachServiceName
+ _CSPipelineCompletenessReportStorageErrorDomain
+ _CSSearchAgentTestMachServiceName
+ _MDFdTokenOwnerCreate
+ _MDFdTokenOwnerCreateForQuery
+ _MDFdTokenOwnerGetToken
+ _MDItemDerivedIsMeRankingTextContentMatchTokens
+ _MDItemTextContentIndexExists
+ _MDMeCardHash
+ _MDQueryResultNewMatchedExtraQueriesField
+ _OBJC_CLASS_$_BMSpotlightDonationProgress
+ _OBJC_CLASS_$_BMSpotlightDonationProgressReport
+ _OBJC_CLASS_$_BMSpotlightDonationProgressReportFailure
+ _OBJC_CLASS_$_BMSpotlightDonationProgressReportFailureError
+ _OBJC_CLASS_$_CSBundleCompletenessAggregator
+ _OBJC_CLASS_$_CSDonationProgress
+ _OBJC_CLASS_$_CSDonationProgressFailure
+ _OBJC_CLASS_$_CSDonationProgressFetcher
+ _OBJC_CLASS_$_CSDonationProgressStreamRecorder
+ _OBJC_CLASS_$_CSIndexingPipelineCompletenessCollector
+ _OBJC_CLASS_$_CSIndexingPipelineOverallCompleteness
+ _OBJC_CLASS_$_CSIndexingPipelineOverallCompletenessForBundle
+ _OBJC_CLASS_$_CSPipelineCompletenessReportStorage
+ _OBJC_CLASS_$_CSSearchQuery
+ _OBJC_CLASS_$_CSTestIndexAgent
+ _OBJC_CLASS_$_CSTestSearchAgent
+ _OBJC_CLASS_$_MeFixupContext
+ _OBJC_CLASS_$_OSLogEventStore
+ _OBJC_CLASS_$_OSLogEventStream
+ _OBJC_METACLASS_$_CSBundleCompletenessAggregator
+ _OBJC_METACLASS_$_CSDonationProgressFetcher
+ _OBJC_METACLASS_$_CSDonationProgressStreamRecorder
+ _OBJC_METACLASS_$_CSIndexingPipelineCompletenessCollector
+ _OBJC_METACLASS_$_CSTestIndexAgent
+ _OBJC_METACLASS_$_CSTestSearchAgent
+ _OBJC_METACLASS_$_MeFixupContext
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_40
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_42
+ _OUTLINED_FUNCTION_43
+ _SIGetConsumedJournalSerialNum
+ _SIGetJournalSerialNum
+ _SIUserCtxSetEntitlementsUID
+ _UTTypeEmailMessage
+ __101-[SPConcreteCoreSpotlightIndexer _deleteSearchableItemsMatchingQuery:forBundleIds:completionHandler:]_block_invoke.1757
+ __101-[SPConcreteCoreSpotlightIndexer _deleteSearchableItemsMatchingQuery:forBundleIds:completionHandler:]_block_invoke_2.1758
+ __102-[CSIndexingPipelineCompletenessCollector fetchIndexingPipelineOverallCompleteness:completionHandler:]_block_invoke.cold.1
+ __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke.1537
+ __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke_2.1541
+ __106-[CSIndexingPipelineCompletenessCollector fetchIndexingPipelineCompleteness:forBundles:completionHandler:]_block_invoke.cold.1
+ __107-[SPCoreSpotlightIndexer _migrateIndexExtensionsWithEnumerator:forced:migratedBundleIds:completionHandler:]_block_invoke.3830
+ __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke.1808
+ __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke_2.1799
+ __109-[MDSearchableIndexService deleteUserActivitiesWithPersistentIdentifiers:bundleID:options:completionHandler:]_block_invoke.145
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2875
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2877
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2877.cold.1
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2881
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2881.cold.1
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2882
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2882.cold.1
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2883
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1716
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1725
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1735
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1742
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1717
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1738
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1745
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_3.1739
+ __127-[SpotlightReceiverConnection deleteWithFd:offset:size:indexType:protectionClass:serialNumber:journalCookie:completionHandler:]_block_invoke.333
+ __131-[SPConcreteCoreSpotlightIndexer persistDonationProgress:fromBundle:clientIndexName:personaID:canCreateNewIndex:completionHandler:]_block_invoke.1380
+ __131-[SPConcreteCoreSpotlightIndexer updateMeCardInfo:middleName:familyName:emailAddresses:isFirstTimeCheck:isNotCreateNewIndex:group:]_block_invoke.cold.1
+ __133-[MDSearchableIndexService _deleteAllSearchableItemsWithBundleID:protectionClass:shouldGC:options:deleteAllReason:completionHandler:]_block_invoke.114
+ __173-[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:liftingRules:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:clientBundleID:resultsHandler:]_block_invoke.cold.1
+ __173-[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:liftingRules:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:clientBundleID:resultsHandler:]_block_invoke.cold.2
+ __173-[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:liftingRules:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:clientBundleID:resultsHandler:]_block_invoke.cold.3
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1440
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1440.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1440.cold.2
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1463
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1465
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1465.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1465.cold.2
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1468
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1468.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1468.cold.2
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1471
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.1444
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.1464
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1389
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1389.cold.1
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1389.cold.2
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1389.cold.3
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1389.cold.4
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1416
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1430
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1431
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1420
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1420.cold.1
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1432
+ __236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.407
+ __236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.408
+ __236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.417
+ __236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.420
+ __236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_5.cold.1
+ __28-[CSSearchAgent startQuery:]_block_invoke.174.cold.1
+ __28-[CSSearchAgent startQuery:]_block_invoke.174.cold.2
+ __28-[CSSearchAgent startQuery:]_block_invoke.174.cold.3
+ __28-[CSSearchAgent startQuery:]_block_invoke.212
+ __28-[CSSearchAgent startQuery:]_block_invoke.218
+ __28-[CSSearchAgent startQuery:]_block_invoke.226
+ __28-[CSSearchAgent startQuery:]_block_invoke.228
+ __28-[CSSearchAgent startQuery:]_block_invoke.232
+ __28-[CSSearchAgent startQuery:]_block_invoke.232.cold.1
+ __28-[CSSearchAgent startQuery:]_block_invoke.241
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2508
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2517
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2521
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2527
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2528
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2540
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2555
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2562
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2563
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2571
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2573
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2574
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2577
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2577.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2585
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2586
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2589
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2589.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2594
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2602
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2602.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2606
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2622
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2628
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2628.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2630
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2641
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2513
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2531
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2541
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2558
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2591
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2591.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2595
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2623
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2631
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_3.2534
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_3.2600
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_3.2632
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_4.2633
+ __31-[SPCoreSpotlightIndexer start]_block_invoke.2669
+ __31-[SPCoreSpotlightIndexer start]_block_invoke.2677
+ __31-[SPCoreSpotlightIndexer start]_block_invoke.2680
+ __31-[SPCoreSpotlightIndexer start]_block_invoke_2.2681
+ __34-[CSSearchAgent startSimpleQuery:]_block_invoke.250
+ __36-[SpotlightReceiverConnection reset]_block_invoke.337
+ __37-[SpotlightReceiverConnection resume]_block_invoke.336
+ __38-[SpotlightReceiverConnection suspend]_block_invoke.335
+ __39-[SPCoreSpotlightIndexer queryPreheat:]_block_invoke.2863
+ __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke.726
+ __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke.727
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3904
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3911
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3933
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke_2.3937
+ __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke.3847
+ __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_2.3848
+ __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_3.3851
+ __41-[MDSearchableIndexService issueCommand:]_block_invoke.295
+ __41-[MDSearchableIndexService issueCommand:]_block_invoke.295.cold.1
+ __42-[SPCoreSpotlightIndexer handleLikelyExit]_block_invoke.2856
+ __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2422
+ __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2422.cold.1
+ __45-[MDSearchableIndexService processIndexData:]_block_invoke_2.cold.1
+ __48-[SpotlightReceiverConnection deleteFromBundle:]_block_invoke.358
+ __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1507
+ __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1510
+ __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke_2.1513
+ __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1950
+ __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1951
+ __54-[MDSearchableIndexService _runLibraryDeletedCommand:]_block_invoke.277
+ __55-[SpotlightReceiverConnection deleteAllUserActivities:]_block_invoke.350
+ __57-[MDSearchableIndexService _dispatchActivities:bundleID:]_block_invoke.124
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke.1632
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke.1642
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke_2.1635
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke_3.1636
+ __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke.771
+ __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke.772
+ __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke_2.775
+ __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke.1700
+ __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke_2.1703
+ __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke.3817
+ __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke_2.3818
+ __58-[SpotlightReceiverConnection deleteFromBundle:sinceDate:]_block_invoke.357
+ __59-[SPConcreteCoreSpotlightIndexer _performXPCActivity:name:]_block_invoke.740
+ __59-[SPConcreteCoreSpotlightIndexer _performXPCActivity:name:]_block_invoke_2.744
+ __59-[SPCoreSpotlightIndexer issueSharedDocumentAttributeFixup]_block_invoke.2795
+ __59-[SpotlightReceiverConnection purgeFromBundle:identifiers:]_block_invoke.346
+ __60-[SPConcreteCoreSpotlightIndexer _addNewClientWithBundleID:]_block_invoke.1150
+ __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.367
+ __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.375
+ __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.375.cold.1
+ __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke.1357
+ __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_2.1360
+ __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_3.1363
+ __61-[SPCoreSpotlightIndexer commitUpdatesWithCompletionHandler:]_block_invoke.2706
+ __61-[SPCoreSpotlightIndexer issueDumpReverse:completionHandler:]_block_invoke.2805
+ __62-[SpotlightReceiverConnection donateRelevantActions:bundleID:]_block_invoke.366
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.789
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.789.cold.1
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.795
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.795.cold.1
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.799
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.349
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.350
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.358
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.358.cold.1
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.362
+ __65-[SPConcreteCoreSpotlightIndexer openIndexForUpgradeSynchronous:]_block_invoke.1006
+ __66-[SpotlightReceiverConnection deleteFromBundle:domainIdentifiers:]_block_invoke.345
+ __67-[SPConcreteCoreSpotlightIndexer fetchConsumedAndLatestSerialNums:]_block_invoke_2.cold.1
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke.836
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke.836.cold.1
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke.837
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke.837.cold.1
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke.840
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke.840.cold.1
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke.841
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke.849
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke.cold.1
+ __67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke_2.853
+ __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2436
+ __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2436.cold.1
+ __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2437
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke.2758
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke.2762
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke.2766
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke.2771
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke.2771.cold.1
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke.2772
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke.2779
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke.2779.cold.1
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke.2780
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke_2.2761
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke_2.2763
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke_2.2769
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke_2.2775
+ __67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke_2.2783
+ __67-[SpotlightReceiverConnection deleteFromBundle:encodedIdentifiers:]_block_invoke.340
+ __68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke.3018
+ __68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke_2.3021
+ __68-[SPCoreSpotlightIndexer issueDuplicateOidCheckWithGroup:protected:]_block_invoke.2829
+ __69-[SPConcreteCoreSpotlightIndexer issueDumpReverse:completionHandler:]_block_invoke.1252
+ __69-[SPCoreSpotlightIndexer revokeExpiredItems:protected:expirationRef:]_block_invoke.3767
+ __70-[SPConcreteCoreSpotlightIndexer removeExpiredItemsForBundleId:group:]_block_invoke.827
+ __70-[SPConcreteCoreSpotlightIndexer removeExpiredItemsForBundleId:group:]_block_invoke_2.833
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1302
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1311
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1303
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1317
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_3.1321
+ __71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke.1157
+ __71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke_2.1160
+ __71-[SpotlightReceiverConnection addUserActions:bundleID:protectionClass:]_block_invoke.349
+ __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.1139
+ __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.1140
+ __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke_2.1143
+ __72-[SPConcreteCoreSpotlightIndexer fetchMeCard:isNotCreateNewIndex:group:]_block_invoke.931
+ __72-[SpotlightReceiverConnection deleteFromBundle:contentType:identifiers:]_block_invoke.342
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1649
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1656
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1656.cold.1
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1660
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1660.cold.1
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1663
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1677
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1681
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1687
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke_2.1684
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke_2.1690
+ __73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke.3028
+ __73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke_2.3031
+ __75-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndCompletionBlock:]_block_invoke.3870
+ __76-[MDSearchableIndexService processFetchIndexingPipelineCompletenessMessage:]_block_invoke.228
+ __76-[MDSearchableIndexService processFetchIndexingPipelineCompletenessMessage:]_block_invoke.228.cold.1
+ __76-[MDSearchableIndexService processFetchIndexingPipelineCompletenessMessage:]_block_invoke.cold.1
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1478
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1483
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1494
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1479
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1484
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1497
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1497.cold.1
+ __78-[MDSearchableIndexService performDataMigrationWithTimeout:completionHandler:]_block_invoke.157
+ __78-[MDSearchableIndexService performDataMigrationWithTimeout:completionHandler:]_block_invoke.172
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1025
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1037
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1063
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1067
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1069
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1077
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1078
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1085
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1091
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1092
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1096
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1102
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1108
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1117
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1121
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1029
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1040
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1068
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1072
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1081
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1081.cold.1
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1088
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1095
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1099
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1105
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1111
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1122
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.1033
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.1043
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.1125
+ __78-[SPConcreteCoreSpotlightIndexer scheduleMaintenance:description:forDarkWake:]_block_invoke.758
+ __78-[SPCoreSpotlightIndexer _reindexAllIdentifiersWithExtension:completionBlock:]_block_invoke.3860
+ __78-[SPCoreSpotlightIndexer _reindexAllIdentifiersWithExtension:completionBlock:]_block_invoke.3863
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1211
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1212
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1230
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1215
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1233
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1233.cold.1
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_3.1216
+ __79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke.3008
+ __79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke_2.3011
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2937
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2941
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_2.2940
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_2.2942
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_3.2945
+ __80-[SPCoreSpotlightIndexer cleanupStringsWithProtectionClasses:completionHandler:]_block_invoke.2737
+ __80-[SPCoreSpotlightIndexer cleanupStringsWithProtectionClasses:completionHandler:]_block_invoke_2.2738
+ __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.3094
+ __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.3099
+ __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke_2.3103
+ __81-[SpotlightReceiverConnection deleteAllInteractionsWithBundleID:protectionClass:]_block_invoke.364
+ __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.339
+ __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.339.cold.1
+ __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.339.cold.2
+ __84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke.3826
+ __84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke_2.3829
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3743
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3743.cold.1
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3745
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3749
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3749.cold.1
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3750
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3751
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3751.cold.1
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3752
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3756
+ __87-[SPConcreteCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke.1619
+ __87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke.2899
+ __87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke_2.2902
+ __87-[SpotlightReceiverConnection addInteraction:intentClassName:bundleID:protectionClass:]_block_invoke.361
+ __89-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndIdentifiersAndCompletionBlock:]_block_invoke.3879
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3182
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3194
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3217
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3253
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3257
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3261
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3287
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3297
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3310
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3482
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3499
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3511
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3528
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3583
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3586
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3596
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3602
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3603
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3609
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3613
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3632
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3663
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3698
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3709
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3712
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3723
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3197
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3311
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3488
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3503
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3515
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3559
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3589
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3657
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3667
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3724
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3198
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3321
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3492
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3519
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3560
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3691
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3322
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3563
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_5.3573
+ __90-[SpotlightReceiverConnection deleteInteractionsWithIdentifiers:bundleID:protectionClass:]_block_invoke.362
+ __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1552
+ __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1553
+ __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1166
+ __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1167
+ __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1174
+ __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2992
+ __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2998
+ __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke_2.2999
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.864
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.865
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.866
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.870
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke_2.869
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke_2.873
+ __94-[SPConcreteCoreSpotlightIndexer resendMeCard:meCardTime:timeout:numRetries:numClientRetries:]_block_invoke.cold.1
+ __94-[SPConcreteCoreSpotlightIndexer resendMeCard:meCardTime:timeout:numRetries:numClientRetries:]_block_invoke.cold.2
+ __94-[SPConcreteCoreSpotlightIndexer resendMeCard:meCardTime:timeout:numRetries:numClientRetries:]_block_invoke.cold.3
+ __95-[SpotlightReceiverConnection deleteInteractionsWithGroupIdentifiers:bundleID:protectionClass:]_block_invoke.363
+ __96-[SpotlightDaemonServer handleJob:protectionClass:perClientCompletionHandler:completionHandler:]_block_invoke.79
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1579
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1588
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1588.cold.1
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1592
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1598
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_2.1593
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_2.1601
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2715
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2715.cold.1
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2716
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2724
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2729
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2732
+ __99-[SpotlightReceiverConnection deleteUserActivitiesWithPersistentIdentifiers:bundleID:retainedData:]_block_invoke.353
+ __MDSetMeCard
+ __OBJC_$_CLASS_METHODS_CSIndexingPipelineCompletenessCollector
+ __OBJC_$_CLASS_METHODS_CSTestIndexAgent
+ __OBJC_$_CLASS_METHODS_CSTestSearchAgent
+ __OBJC_$_INSTANCE_METHODS_CSBundleCompletenessAggregator
+ __OBJC_$_INSTANCE_METHODS_CSDonationProgressFetcher
+ __OBJC_$_INSTANCE_METHODS_CSDonationProgressStreamRecorder
+ __OBJC_$_INSTANCE_METHODS_CSIndexingPipelineCompletenessCollector
+ __OBJC_$_INSTANCE_METHODS_MeFixupContext
+ __OBJC_$_INSTANCE_VARIABLES_CSBundleCompletenessAggregator
+ __OBJC_$_INSTANCE_VARIABLES_CSDonationProgressStreamRecorder
+ __OBJC_$_INSTANCE_VARIABLES_CSIndexingPipelineCompletenessCollector
+ __OBJC_$_INSTANCE_VARIABLES_MeFixupContext
+ __OBJC_$_PROP_LIST_CSDonationProgressFetcher
+ __OBJC_$_PROP_LIST_CSDonationProgressStreamRecorder
+ __OBJC_$_PROP_LIST_MeFixupContext
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CSDonationProgressFetching
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CSDonationProgressFetching
+ __OBJC_$_PROTOCOL_REFS_CSDonationProgressFetching
+ __OBJC_CLASS_PROTOCOLS_$_CSDonationProgressFetcher
+ __OBJC_CLASS_RO_$_CSBundleCompletenessAggregator
+ __OBJC_CLASS_RO_$_CSDonationProgressFetcher
+ __OBJC_CLASS_RO_$_CSDonationProgressStreamRecorder
+ __OBJC_CLASS_RO_$_CSIndexingPipelineCompletenessCollector
+ __OBJC_CLASS_RO_$_CSTestIndexAgent
+ __OBJC_CLASS_RO_$_CSTestSearchAgent
+ __OBJC_CLASS_RO_$_MeFixupContext
+ __OBJC_LABEL_PROTOCOL_$_CSDonationProgressFetching
+ __OBJC_METACLASS_RO_$_CSBundleCompletenessAggregator
+ __OBJC_METACLASS_RO_$_CSDonationProgressFetcher
+ __OBJC_METACLASS_RO_$_CSDonationProgressStreamRecorder
+ __OBJC_METACLASS_RO_$_CSIndexingPipelineCompletenessCollector
+ __OBJC_METACLASS_RO_$_CSTestIndexAgent
+ __OBJC_METACLASS_RO_$_CSTestSearchAgent
+ __OBJC_METACLASS_RO_$_MeFixupContext
+ __OBJC_PROTOCOL_$_CSDonationProgressFetching
+ __SISetResourcesCallback
+ __SISetSpotlightKnowledgeServiceName
+ __SPQueryEventString
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__110__pop_heapB9nqe210106INS_17_ClassicAlgPolicyE22_compareTopKCandidatesNS_11__wrap_iterIPNS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEEEvT1_SE_RT0_NS_15iterator_traitsISE_E15difference_typeE
+ __ZNSt3__110__pop_heapB9nqe210106INS_17_ClassicAlgPolicyE27_compareCorectionCandidatesNS_11__wrap_iterIPNS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEEEEEEvT1_SE_RT0_NS_15iterator_traitsISE_E15difference_typeE
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B9nqe210106ILi0EEEPKc
+ __ZNSt3__114__split_bufferINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEERNS5_IS8_EEE17__destruct_at_endB9nqe210106EPS8_
+ __ZNSt3__114__split_bufferINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEERNS_9allocatorIS8_EEE17__destruct_at_endB9nqe210106EPS8_
+ __ZNSt3__117__floyd_sift_downB9nqe210106INS_17_ClassicAlgPolicyER22_compareTopKCandidatesNS_11__wrap_iterIPNS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEEET1_SF_OT0_NS_15iterator_traitsISF_E15difference_typeE
+ __ZNSt3__117__floyd_sift_downB9nqe210106INS_17_ClassicAlgPolicyER27_compareCorectionCandidatesNS_11__wrap_iterIPNS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEEEEEET1_SF_OT0_NS_15iterator_traitsISF_E15difference_typeE
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS1_IcEEEEfEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERSC_m
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERSD_m
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIfEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
+ __ZNSt3__119__allocator_destroyB9nqe210106INS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEENS_16reverse_iteratorIPS9_EESD_EEvRT_T0_T1_
+ __ZNSt3__119__allocator_destroyB9nqe210106INS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEPS9_SB_EEvRT_T0_T1_
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEPSA_EEED2B9nqe210106Ev
+ __ZNSt3__134__uninitialized_allocator_relocateB9nqe210106INS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEPS9_EEvRT_T0_SE_SE_
+ __ZNSt3__16vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEENS5_IS8_EEE16__destroy_vectorclB9nqe210106Ev
+ __ZNSt3__16vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEENS5_IS8_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEENS5_IS8_EEE5clearB9nqe210106Ev
+ __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEENS_9allocatorIS8_EEE16__destroy_vectorclB9nqe210106Ev
+ __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEENS_9allocatorIS8_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEENS_9allocatorIS8_EEE22__base_destruct_at_endB9nqe210106EPS8_
+ __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEENS_9allocatorIS8_EEE9push_backB9nqe210106EOS8_
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIfNS_9allocatorIfEEEC2B9nqe210106EmRKf
+ __ZNSt3__19__sift_upB9nqe210106INS_17_ClassicAlgPolicyER22_compareTopKCandidatesNS_11__wrap_iterIPNS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEEEvT1_SF_OT0_NS_15iterator_traitsISF_E15difference_typeE
+ __ZNSt3__19__sift_upB9nqe210106INS_17_ClassicAlgPolicyER27_compareCorectionCandidatesNS_11__wrap_iterIPNS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEEEEEEvT1_SF_OT0_NS_15iterator_traitsISF_E15difference_typeE
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___102-[CSIndexingPipelineCompletenessCollector fetchIndexingPipelineOverallCompleteness:completionHandler:]_block_invoke
+ ___106-[CSIndexingPipelineCompletenessCollector fetchIndexingPipelineCompleteness:forBundles:completionHandler:]_block_invoke
+ ___118-[SPConcreteCoreSpotlightIndexer updateDerivedMeAll:runAllStates:runOtherFixups:force:group:state:context:completion:]_block_invoke
+ ___131-[SPConcreteCoreSpotlightIndexer persistDonationProgress:fromBundle:clientIndexName:personaID:canCreateNewIndex:completionHandler:]_block_invoke
+ ___131-[SPConcreteCoreSpotlightIndexer persistDonationProgress:fromBundle:clientIndexName:personaID:canCreateNewIndex:completionHandler:]_block_invoke_2
+ ___131-[SPConcreteCoreSpotlightIndexer updateMeCardInfo:middleName:familyName:emailAddresses:isFirstTimeCheck:isNotCreateNewIndex:group:]_block_invoke
+ ___173-[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:liftingRules:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:clientBundleID:resultsHandler:]_block_invoke
+ ___236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke
+ ___236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_2
+ ___236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_3
+ ___236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_4
+ ___236-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_5
+ ___41-[SpotlightReceiverConnection startSetup]_block_invoke_2
+ ___45+[SPCoreSpotlightIndexer setIndexerDelegate:]_block_invoke
+ ___45-[MDSearchableIndexService processIndexData:]_block_invoke_2
+ ___46-[SPConcreteCoreSpotlightIndexer toSendMeCard]_block_invoke
+ ___61-[SPCoreSpotlightIndexer issueDumpForward:completionHandler:]_block_invoke_4
+ ___61-[SPCoreSpotlightIndexer issueDumpForward:completionHandler:]_block_invoke_5
+ ___61-[SPCoreSpotlightIndexer issueDumpReverse:completionHandler:]_block_invoke_4
+ ___65-[MDSearchableIndexService processReportDonationProgressMessage:]_block_invoke
+ ___67-[SPConcreteCoreSpotlightIndexer fetchConsumedAndLatestSerialNums:]_block_invoke
+ ___67-[SPConcreteCoreSpotlightIndexer fetchConsumedAndLatestSerialNums:]_block_invoke_2
+ ___67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke
+ ___67-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:expirationRef:]_block_invoke_2
+ ___67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke
+ ___67-[SPCoreSpotlightIndexer registerPostJournalPlaybackBGSTActivities]_block_invoke_2
+ ___69-[SPCoreSpotlightIndexer revokeExpiredItems:protected:expirationRef:]_block_invoke
+ ___69-[SPCoreSpotlightIndexer revokeExpiredItems:protected:expirationRef:]_block_invoke_2
+ ___71-[SpotlightReceiverConnection startSetupForClient:configurationValues:]_block_invoke_2
+ ___76-[MDSearchableIndexService processFetchIndexingPipelineCompletenessMessage:]_block_invoke
+ ___82-[CSDonationProgressStreamRecorder deleteDonationProgressReportsForDeletedBundle:]_block_invoke
+ ___94-[SPConcreteCoreSpotlightIndexer resendMeCard:meCardTime:timeout:numRetries:numClientRetries:]_block_invoke
+ ___block_descriptor_121_e8_32s40s48bs56w_e20_v20?0B8"NSError"12l
+ ___block_descriptor_173_e8_32s40s48s56s64s72s80bs88bs96w_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_174_e8_32s40s48s56s64bs72bs80r88r96w_e17_v16?0"NSError"8l
+ ___block_descriptor_176_e8_32s40s48s56s64s72s80s88s96r104r112r120r_e20_v20?0"NSError"8B16l
+ ___block_descriptor_192_e8_32s40s48s56s64r72r80r88r96r104r112r120w_e67_v44?0i8Q12^{__MDStoreOIDArray=}20^{__MDPlistBytes=}28"NSString"36l
+ ___block_descriptor_32_e24_v16?0"MeFixupContext"8l
+ ___block_descriptor_40_e15_v32?0816^B24l
+ ___block_descriptor_40_e8_32r_e38_v24?0"OSLogEventSource"8"NSError"16l
+ ___block_descriptor_40_e8_32s_e25_v16?0"OSLogEventProxy"8l
+ ___block_descriptor_40_e8_32s_e26_B24?0"BMStoreEvent"8^B16l
+ ___block_descriptor_40_e8_32s_e36_v24?0"NSArray"8?<v?"NSError">16l
+ ___block_descriptor_40_e8_32s_e37_v24?0Q8"OSLogEventStreamPosition"16l
+ ___block_descriptor_40_e8_32s_e43_^v32?0B8^{__CFString=}12B20^^{__CFError}24l
+ ___block_descriptor_48_e8_32r40r_e17_v16?0"NSArray"8l
+ ___block_descriptor_48_e8_32s40s_e25_v32?0"NSString"8Q16^B24l
+ ___block_descriptor_48_e8_32s40s_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_48_e8_32s40s_e59_v24?0"CSIndexingPipelineOverallCompleteness"8"NSError"16l
+ ___block_descriptor_48_e8_32s_e40_v16?0"SPConcreteCoreSpotlightIndexer"8l
+ ___block_descriptor_56_e8_32bs40r48r_e17_v16?0"NSError"8l
+ ___block_descriptor_56_e8_32s40s_e40_v16?0"SPConcreteCoreSpotlightIndexer"8l
+ ___block_descriptor_61_e8_32s40bs_e40_v16?0"SPConcreteCoreSpotlightIndexer"8l
+ ___block_descriptor_64_e8_32s40s48s56bs_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_64_e8_32s40s48s_e17_v16?0"NSError"8l
+ ___block_descriptor_64_e8_32s40s48w_e5_v8?0l
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_76_e8_32s40s48s56bs_e5_v8?0l
+ ___block_descriptor_80_e8_32s40s48s_e8_v16?0q8l
+ ___block_descriptor_84_e8_32s40s48s56s64s72r_e5_v8?0l
+ ___block_descriptor_92_e8_32bs_e17_v16?0"NSError"8l
+ ___block_descriptor_92_e8_32s40s48bs56r_e69_v48?0"SPQueryJob"8q16Q24^{__MDStoreOIDArray=}32^{__MDPlistBytes=}40l
+ ___block_descriptor_96_e8_32s40s48s56s64w_e69_v48?0"SPQueryJob"8q16Q24^{__MDStoreOIDArray=}32^{__MDPlistBytes=}40l
+ ___collectSpotlightLogs_block_invoke
+ ___copy_helper_block_e8_32b40r48r
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r112r120r
+ ___copy_helper_block_e8_32s40s48s56s64w
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r112r120r
+ ___setClientDonationProgress_block_invoke
+ ___startTestAgents_block_invoke
+ __block_literal_global.1000
+ __block_literal_global.1002
+ __block_literal_global.1027
+ __block_literal_global.1032
+ __block_literal_global.1039
+ __block_literal_global.1042
+ __block_literal_global.1045
+ __block_literal_global.1065
+ __block_literal_global.1090
+ __block_literal_global.1101
+ __block_literal_global.1107
+ __block_literal_global.1113
+ __block_literal_global.1119
+ __block_literal_global.1348
+ __block_literal_global.1353
+ __block_literal_global.1359
+ __block_literal_global.1362
+ __block_literal_global.1365
+ __block_literal_global.1418
+ __block_literal_global.1436
+ __block_literal_global.1467
+ __block_literal_global.1470
+ __block_literal_global.160
+ __block_literal_global.1830
+ __block_literal_global.1860
+ __block_literal_global.2385
+ __block_literal_global.2390
+ __block_literal_global.2414
+ __block_literal_global.2418
+ __block_literal_global.2439
+ __block_literal_global.2441
+ __block_literal_global.2443
+ __block_literal_global.2446
+ __block_literal_global.2457
+ __block_literal_global.2480
+ __block_literal_global.2523
+ __block_literal_global.2530
+ __block_literal_global.2543
+ __block_literal_global.2565
+ __block_literal_global.2593
+ __block_literal_global.2672
+ __block_literal_global.2699
+ __block_literal_global.2703
+ __block_literal_global.2714
+ __block_literal_global.2744
+ __block_literal_global.2757
+ __block_literal_global.276
+ __block_literal_global.2765
+ __block_literal_global.279
+ __block_literal_global.2817
+ __block_literal_global.2824
+ __block_literal_global.2826
+ __block_literal_global.2835
+ __block_literal_global.2855
+ __block_literal_global.2858
+ __block_literal_global.2865
+ __block_literal_global.2919
+ __block_literal_global.2977
+ __block_literal_global.3001
+ __block_literal_global.3130
+ __block_literal_global.337
+ __block_literal_global.341
+ __block_literal_global.3434
+ __block_literal_global.3439
+ __block_literal_global.3444
+ __block_literal_global.3449
+ __block_literal_global.3454
+ __block_literal_global.3459
+ __block_literal_global.3464
+ __block_literal_global.3484
+ __block_literal_global.369
+ __block_literal_global.371
+ __block_literal_global.3773
+ __block_literal_global.3846
+ __block_literal_global.3873
+ __block_literal_global.4497
+ __block_literal_global.4588
+ __block_literal_global.4596
+ __block_literal_global.4626
+ __block_literal_global.4633
+ __block_literal_global.485
+ __block_literal_global.532
+ __block_literal_global.627
+ __block_literal_global.787
+ __block_literal_global.829
+ __block_literal_global.895
+ __block_literal_global.922
+ __block_literal_global.929
+ __block_literal_global.967
+ __block_literal_global.997
+ __collectSpotlightLogs_block_invoke.4520
+ __collectSpotlightLogs_block_invoke.4542
+ __collectSpotlightLogs_block_invoke.4542.cold.1
+ __collectSpotlightLogs_block_invoke.cold.1
+ __md_fd_token_valid
+ __md_fd_token_write
+ __md_utf8_cstr
+ _atoi
+ _collectSpotlightLogs
+ _createEqualORQueryForFullNamePrefix
+ _createEqualORQueryPrefix
+ _createEqualSubclausesPrefix
+ _createNotEqualANDQueryForFullNamePrefix
+ _createNotEqualANDQueryPrefix
+ _fopen
+ _fprintf
+ _fwrite
+ _kSecEntitlementCSAllowCarPlayApps
+ _logQueryName
+ _mach_port_deallocate
+ _mach_task_self_
+ _objc_msgSend$DonationProgress
+ _objc_msgSend$Spotlight
+ _objc_msgSend$_clientDonationProgressAttributeWithName:
+ _objc_msgSend$_convertDonationProgressToBiomeEvent:bundleID:clientIndexName:
+ _objc_msgSend$_startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:clientBundleID:resultsHandler:
+ _objc_msgSend$_startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:resultsHandler:
+ _objc_msgSend$_startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultQueue:resultsHandler:
+ _objc_msgSend$_startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:resultQueue:resultsHandler:
+ _objc_msgSend$_startInternalQueryWithIndex:query:liftingRules:fetchAttributes:forBundleIds:maxCount:resultQueue:postFilter:clientBundleID:resultsHandler:
+ _objc_msgSend$activateStreamFromDate:toDate:
+ _objc_msgSend$allBundleIDs
+ _objc_msgSend$allKnownItems
+ _objc_msgSend$allowCarPlayApps
+ _objc_msgSend$bundleId
+ _objc_msgSend$category
+ _objc_msgSend$code
+ _objc_msgSend$combinedScoreForBundle:
+ _objc_msgSend$composedMessage
+ _objc_msgSend$dataPtr
+ _objc_msgSend$dataWithData:
+ _objc_msgSend$dateByAddingTimeInterval:
+ _objc_msgSend$debug
+ _objc_msgSend$defaultInstance
+ _objc_msgSend$deleteDonationProgressReportsForDeletedBundle:
+ _objc_msgSend$deleteWithPolicy:eventsPassingTest:
+ _objc_msgSend$domain
+ _objc_msgSend$donatedItems
+ _objc_msgSend$donationCompletenessForBundle:
+ _objc_msgSend$donationPermitted
+ _objc_msgSend$donationProgress
+ _objc_msgSend$donationProgressForBundle:
+ _objc_msgSend$eligibleItems
+ _objc_msgSend$eventBody
+ _objc_msgSend$failureReason
+ _objc_msgSend$fetchAllCompletedBundleIDs
+ _objc_msgSend$fetchCompletenessReportsForPipeline:error:
+ _objc_msgSend$fetchConsumedAndLatestSerialNums:
+ _objc_msgSend$fetchConsumedAndLatestSerialNums:completionHandler:
+ _objc_msgSend$fetchDonationProgressForBundles:completionHandler:
+ _objc_msgSend$fetchIndexingPipelineCompleteness:forBundles:completionHandler:
+ _objc_msgSend$fetchIndexingPipelineOverallCompleteness:completionHandler:
+ _objc_msgSend$fileHandleForWritingAtPath:
+ _objc_msgSend$filePathArrayForKey:didFailWithError:
+ _objc_msgSend$hasReadPurpose
+ _objc_msgSend$indexMeCardFirstTimeCheckedPath
+ _objc_msgSend$indexMeCardInfoPath
+ _objc_msgSend$initWithAllKnownItems:itemsNeedingDonation:donatedItems:partiallyDonatedItems:itemsNeedingDonationForRedonationRequests:
+ _objc_msgSend$initWithBundleId:clientIndexName:donationProgressReport:donationProgressReportFailure:
+ _objc_msgSend$initWithDomain:code:
+ _objc_msgSend$initWithDonationProgressQueryResults:pipelineReports:
+ _objc_msgSend$initWithFailureReason:underlyingError:
+ _objc_msgSend$initWithPipeline:bundleID:overallCompleteness:donationCompeleteness:pipelineCompleteness:pipelineCompletenessHeuristicScore:pipelineReportAge:donationProgress:pipelineCompletenessFirstTimeBucket:pipelineCompletenessSecondBucket:pipelineCompletenessThirdBucket:
+ _objc_msgSend$initWithPipeline:overallCompleteness:donationCompeleteness:pipelineCompleteness:pipelineCompletenessHeuristicScore:pipelineReportAge:
+ _objc_msgSend$initWithPipelineCompletenessStorage:donationProgressFetcher:
+ _objc_msgSend$initWithQueryString:attributes:
+ _objc_msgSend$initWithSource:
+ _objc_msgSend$invalidate
+ _objc_msgSend$isNamespaceLoaded:
+ _objc_msgSend$isUnsafeQuery
+ _objc_msgSend$itemsNeedingDonation
+ _objc_msgSend$itemsNeedingDonationForRedonationRequests
+ _objc_msgSend$loadNamespace:
+ _objc_msgSend$localStore
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$logToken
+ _objc_msgSend$logType
+ _objc_msgSend$mailQueryID
+ _objc_msgSend$mailSessionID
+ _objc_msgSend$meCardDict
+ _objc_msgSend$meCardPath
+ _objc_msgSend$nameQueryDict
+ _objc_msgSend$nameQueryFilePath
+ _objc_msgSend$now
+ _objc_msgSend$objectForKey:didFailWithError:
+ _objc_msgSend$overallPipelineReportAcrossAllBundles
+ _objc_msgSend$ownerToken
+ _objc_msgSend$partiallyDonatedItems
+ _objc_msgSend$persistDonationProgress:fromBundle:clientIndexName:personaID:canCreateNewIndex:completionHandler:
+ _objc_msgSend$persistDonationProgress:fromBundle:clientIndexName:protectionClass:personaID:options:completionHandler:
+ _objc_msgSend$pipelineCompleteness
+ _objc_msgSend$pipelineCompletenessFirstTimeBucket
+ _objc_msgSend$pipelineCompletenessHeuristicScore
+ _objc_msgSend$pipelineCompletenessSecondBucket
+ _objc_msgSend$pipelineCompletenessThirdBucket
+ _objc_msgSend$pipelineReportForBundle:
+ _objc_msgSend$prepareWithCompletionHandler:
+ _objc_msgSend$process
+ _objc_msgSend$processFetchIndexingPipelineCompletenessMessage:
+ _objc_msgSend$processIdentifier
+ _objc_msgSend$processReportDonationProgressMessage:
+ _objc_msgSend$pruner
+ _objc_msgSend$queries
+ _objc_msgSend$queryFilePath
+ _objc_msgSend$registerPostJournalPlaybackBGSTActivities
+ _objc_msgSend$reindexAttributes:ofItemsMatchingQuery:liftingRules:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:
+ _objc_msgSend$removeDerivedMeDebug:group:forceMerge:context:
+ _objc_msgSend$reportDate
+ _objc_msgSend$resendMeCard:meCardTime:timeout:numRetries:numClientRetries:
+ _objc_msgSend$revokeExpiredItems:expirationRef:
+ _objc_msgSend$revokeExpiredItems:protected:expirationRef:
+ _objc_msgSend$sendEvent:
+ _objc_msgSend$sendMeCard:
+ _objc_msgSend$sender
+ _objc_msgSend$setAllowCarPlayApps:
+ _objc_msgSend$setCompletionHandler:
+ _objc_msgSend$setConnectionName:
+ _objc_msgSend$setDataclass:
+ _objc_msgSend$setDebug:
+ _objc_msgSend$setFilterPredicate:
+ _objc_msgSend$setFlags:
+ _objc_msgSend$setFoundItemsHandler:
+ _objc_msgSend$setInvalidationHandler:
+ _objc_msgSend$setLogToken:
+ _objc_msgSend$setMeCardDict:
+ _objc_msgSend$setMeCardPath:
+ _objc_msgSend$setNameQueryDict:
+ _objc_msgSend$setNameQueryFilePath:
+ _objc_msgSend$setOwnerToken:
+ _objc_msgSend$setQueries:
+ _objc_msgSend$setQueryFilePath:
+ _objc_msgSend$setSetupComplete:
+ _objc_msgSend$setupComplete
+ _objc_msgSend$source
+ _objc_msgSend$startAllAgents
+ _objc_msgSend$status
+ _objc_msgSend$subsystem
+ _objc_msgSend$testIndex
+ _objc_msgSend$toSendMeCard
+ _objc_msgSend$truncateAtOffset:error:
+ _objc_msgSend$unarchivedArrayOfObjectsOfClass:fromData:error:
+ _objc_msgSend$underlyingError
+ _objc_msgSend$updateDerivedIsFromMe:fullName:emails:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsFromMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsFromMeRankingNot:nameTokens:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMe:nameTokens:alias:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeNot:nameTokens:alias:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingNot:nameTokens:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingOCR:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingOCRNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingOCRTextContentMatch:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingOCRTextContentMatchNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingPreExtraction:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingPreExtractionNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingSpan:fullName:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingSpanNot:fullName:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingTextContentMatchTokens:nameTokens:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingTextContentMatchTokensNot:nameTokens:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingToken:nameTokens:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeRankingTokenNot:nameTokens:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeTextContentMatch:nameTokens:alias:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsMeTextContentMatchNot:nameTokens:alias:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsToMe:fullName:emails:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsToMeNot:fullName:emails:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsToMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:context:
+ _objc_msgSend$updateDerivedIsToMeRankingNot:nameTokens:group:forceMerge:context:
+ _objc_msgSend$updateDerivedMeAll:group:order:aliasName:fullName:nameTokens:givenNameTokens:nonGivenNameTokens:emails:context:
+ _objc_msgSend$updateDerivedMeAll:runAllStates:runOtherFixups:force:group:state:context:completion:
+ _objc_msgSend$weightForBundle:
+ _objc_msgSend$writeData:error:
+ _objc_msgSend$writeDonationProgress:bundleID:clientIndexName:
+ _os_variant_has_internal_diagnostics
+ _queueRelatedDelete.cold.1
+ _sIndexDeprecatedMeCardFileLock
+ _sMeFixupNameQueryFileName
+ _sMeFixupQueryFileName
+ _sResultQueueId
+ _sTestMode
+ _startAllTestAgents
+ _startTestAgents
+ _taskABExpired
+ _taskExpired
+ _xpc_dictionary_copy_mach_send
+ clientTypeForBundleID:jobType:.homekitDaemonEnabled
+ collectSpotlightLogs.cold.1
+ collectSpotlightLogs.cold.2
+ collectSpotlightLogs.cold.3
+ collectSpotlightLogs.cold.4
+ fetchMeCard:isNotCreateNewIndex:group:.onceToken
+ processIndexData:.s_cleanup_lock
+ startQuery:.onceToken
+ startQuery:.sTokenEnabled
+ toSendMeCard.first
+ toSendMeCard.onceToken
- -[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultsHandler:resultQueue:]
- -[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultsHandler:resultQueue:postFilter:]
- -[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultsHandler:resultQueue:postFilter:clientBundleID:]
- -[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:resultsHandler:resultQueue:]
- -[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:].cold.1
- -[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:].cold.2
- -[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMe:fullName:emails:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsFromMeRankingNot:nameTokens:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMe:group:order:aliasName:fullName:nameTokens:givenNameTokens:nonGivenNameTokens:emails:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMe:nameTokens:alias:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMe:runOtherFixups:force:group:state:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeIfNotAlready:group:order:aliasName:fullName:nameTokens:givenNameTokens:nonGivenNameTokens:emails:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeIfNotAlready:group:state:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeNot:nameTokens:alias:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingNot:nameTokens:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingOCR:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingOCRNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingOCRTextContentMatch:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingOCRTextContentMatchNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingPreExtraction:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingPreExtractionNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingSpan:fullName:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingSpanNot:fullName:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingTextContentMatch:nameTokens:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingTextContentMatchNot2:nameTokens:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingTextContentMatchNot:nameTokens:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingToken:nameTokens:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeRankingTokenNot:nameTokens:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeTextContentMatch:nameTokens:alias:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsMeTextContentMatchNot:nameTokens:alias:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsToMe:fullName:emails:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsToMeNot:fullName:emails:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsToMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateDerivedIsToMeRankingNot:nameTokens:group:forceMerge:]
- -[SPConcreteCoreSpotlightIndexer updateMeCardInfo:middleName:familyName:emailAddresses:isFirstTimeCheck:isNotCreateNewIndex:group:].cold.1
- -[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:].cold.4
- -[SPCoreSpotlightIndexer init].cold.6
- -[SPCoreSpotlightIndexer init].cold.7
- -[SPCoreSpotlightIndexer init].cold.8
- -[SPCoreSpotlightIndexer revokeExpiredItems:activity:protected:]
- -[SpotlightReceiverConnection setSetupStarted:]
- -[SpotlightReceiverConnection setupStarted]
- GCC_except_table1032
- GCC_except_table1074
- GCC_except_table1080
- GCC_except_table1087
- GCC_except_table1088
- GCC_except_table1089
- GCC_except_table1098
- GCC_except_table110
- GCC_except_table1111
- GCC_except_table1115
- GCC_except_table1126
- GCC_except_table1143
- GCC_except_table1150
- GCC_except_table1157
- GCC_except_table1164
- GCC_except_table1181
- GCC_except_table119
- GCC_except_table120
- GCC_except_table121
- GCC_except_table1236
- GCC_except_table1238
- GCC_except_table1244
- GCC_except_table128
- GCC_except_table129
- GCC_except_table1291
- GCC_except_table1298
- GCC_except_table130
- GCC_except_table139
- GCC_except_table140
- GCC_except_table143
- GCC_except_table1462
- GCC_except_table1465
- GCC_except_table1466
- GCC_except_table1467
- GCC_except_table147
- GCC_except_table148
- GCC_except_table1589
- GCC_except_table160
- GCC_except_table161
- GCC_except_table1618
- GCC_except_table189
- GCC_except_table198
- GCC_except_table199
- GCC_except_table209
- GCC_except_table224
- GCC_except_table227
- GCC_except_table228
- GCC_except_table231
- GCC_except_table236
- GCC_except_table237
- GCC_except_table251
- GCC_except_table266
- GCC_except_table272
- GCC_except_table284
- GCC_except_table292
- GCC_except_table329
- GCC_except_table339
- GCC_except_table353
- GCC_except_table385
- GCC_except_table410
- GCC_except_table438
- GCC_except_table453
- GCC_except_table454
- GCC_except_table481
- GCC_except_table49
- GCC_except_table505
- GCC_except_table51
- GCC_except_table518
- GCC_except_table521
- GCC_except_table56
- GCC_except_table576
- GCC_except_table587
- GCC_except_table59
- GCC_except_table61
- GCC_except_table613
- GCC_except_table619
- GCC_except_table632
- GCC_except_table633
- GCC_except_table644
- GCC_except_table69
- GCC_except_table690
- GCC_except_table691
- GCC_except_table692
- GCC_except_table716
- GCC_except_table73
- GCC_except_table777
- GCC_except_table798
- GCC_except_table831
- GCC_except_table835
- GCC_except_table839
- GCC_except_table880
- GCC_except_table891
- GCC_except_table91
- GCC_except_table920
- GCC_except_table930
- GCC_except_table94
- GCC_except_table968
- OBJC_IVAR_$_SpotlightReceiverConnection._setupStarted
- _MDItemDerivedIsMeRankingTextContentMatch
- _SIQueryCreateWithItems
- _SIUserCtxSetEntitlements
- __101-[SPConcreteCoreSpotlightIndexer _deleteSearchableItemsMatchingQuery:forBundleIds:completionHandler:]_block_invoke.1609
- __101-[SPConcreteCoreSpotlightIndexer _deleteSearchableItemsMatchingQuery:forBundleIds:completionHandler:]_block_invoke_2.1610
- __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke.1387
- __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke_2.1391
- __107-[SPCoreSpotlightIndexer _migrateIndexExtensionsWithEnumerator:forced:migratedBundleIds:completionHandler:]_block_invoke.3547
- __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke.1656
- __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke_2.1647
- __109-[MDSearchableIndexService deleteUserActivitiesWithPersistentIdentifiers:bundleID:options:completionHandler:]_block_invoke.142
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2663
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2665
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2665.cold.1
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2669
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2669.cold.1
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2670
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2670.cold.1
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2671
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1568
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1577
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1587
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1594
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1569
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1590
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1597
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_3.1591
- __127-[SpotlightReceiverConnection deleteWithFd:offset:size:indexType:protectionClass:serialNumber:journalCookie:completionHandler:]_block_invoke.332
- __133-[MDSearchableIndexService _deleteAllSearchableItemsWithBundleID:protectionClass:shouldGC:options:deleteAllReason:completionHandler:]_block_invoke.111
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1290
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1290.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1290.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1313
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1315
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1315.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1315.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1318
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1318.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1318.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1321
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.1294
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.1314
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241.cold.1
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241.cold.2
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241.cold.3
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241.cold.4
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1266
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1280
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1281
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1270
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1270.cold.1
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1282
- __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.353
- __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.354
- __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.363
- __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.366
- __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_5.cold.1
- __28-[CSSearchAgent startQuery:]_block_invoke.165
- __28-[CSSearchAgent startQuery:]_block_invoke.171
- __28-[CSSearchAgent startQuery:]_block_invoke.176
- __28-[CSSearchAgent startQuery:]_block_invoke.180
- __28-[CSSearchAgent startQuery:]_block_invoke.180.cold.1
- __28-[CSSearchAgent startQuery:]_block_invoke.183
- __28-[CSSearchAgent startQuery:]_block_invoke.cold.1
- __28-[CSSearchAgent startQuery:]_block_invoke.cold.2
- __28-[CSSearchAgent startQuery:]_block_invoke.cold.3
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2309
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2318
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2322
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2327
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2328
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2334
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2346
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2353
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2354
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2366
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2370
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2375
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2375.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2376
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2381
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2381.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2382
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2389
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2390
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2398
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2400
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2401
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2404
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2404.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2412
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2412.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2412.cold.2
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2413
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2423
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2430
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2430.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2431
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2432
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2432.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2436
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2447
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2450
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2456
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2467
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2314
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2331
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2349
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2357
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2367
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2373
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2379
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2385
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2424
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2452
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2452.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2457
- __30-[SPCoreSpotlightIndexer init]_block_invoke_3.2360
- __30-[SPCoreSpotlightIndexer init]_block_invoke_3.2458
- __30-[SPCoreSpotlightIndexer init]_block_invoke_4.2459
- __31-[SPCoreSpotlightIndexer start]_block_invoke.2494
- __31-[SPCoreSpotlightIndexer start]_block_invoke.2503
- __31-[SPCoreSpotlightIndexer start]_block_invoke.2506
- __31-[SPCoreSpotlightIndexer start]_block_invoke_2.2507
- __34-[CSSearchAgent startSimpleQuery:]_block_invoke.192
- __36-[SpotlightReceiverConnection reset]_block_invoke.336
- __37-[SpotlightReceiverConnection resume]_block_invoke.335
- __38-[SpotlightReceiverConnection suspend]_block_invoke.334
- __39-[SPCoreSpotlightIndexer queryPreheat:]_block_invoke.2654
- __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke.622
- __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke.623
- __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3623
- __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3630
- __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3652
- __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke_2.3656
- __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke.3564
- __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_2.3565
- __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_3.3568
- __41-[MDSearchableIndexService issueCommand:]_block_invoke.263
- __41-[MDSearchableIndexService issueCommand:]_block_invoke.263.cold.1
- __42-[SPCoreSpotlightIndexer handleLikelyExit]_block_invoke.2647
- __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2226
- __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2226.cold.1
- __48-[SpotlightReceiverConnection deleteFromBundle:]_block_invoke.356
- __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1357
- __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1362
- __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke_2.1365
- __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1782
- __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1783
- __54-[MDSearchableIndexService _runLibraryDeletedCommand:]_block_invoke.245
- __55-[SpotlightReceiverConnection deleteAllUserActivities:]_block_invoke.349
- __57-[MDSearchableIndexService _dispatchActivities:bundleID:]_block_invoke.121
- __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke.1484
- __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke.1494
- __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke_2.1487
- __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke_3.1488
- __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke.667
- __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke.668
- __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke_2.671
- __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke.1552
- __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke_2.1555
- __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke.3532
- __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke_2.3533
- __58-[SpotlightReceiverConnection deleteFromBundle:sinceDate:]_block_invoke.355
- __59-[SPConcreteCoreSpotlightIndexer _performXPCActivity:name:]_block_invoke.636
- __59-[SPConcreteCoreSpotlightIndexer _performXPCActivity:name:]_block_invoke_2.640
- __59-[SPCoreSpotlightIndexer issueSharedDocumentAttributeFixup]_block_invoke.2587
- __59-[SpotlightReceiverConnection purgeFromBundle:identifiers:]_block_invoke.345
- __60-[SPConcreteCoreSpotlightIndexer _addNewClientWithBundleID:]_block_invoke.1006
- __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.313
- __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.321
- __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.321.cold.1
- __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke.1214
- __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_2.1217
- __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_3.1220
- __61-[SPCoreSpotlightIndexer commitUpdatesWithCompletionHandler:]_block_invoke.2532
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.734
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.734.cold.1
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.735
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.735.cold.1
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.738
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.738.cold.1
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.739
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.745
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.cold.1
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke_2.749
- __62-[SpotlightReceiverConnection donateRelevantActions:bundleID:]_block_invoke.364
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.685
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.685.cold.1
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.691
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.691.cold.1
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.695
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.295
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.296
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.304
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.304.cold.1
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.308
- __65-[SPConcreteCoreSpotlightIndexer openIndexForUpgradeSynchronous:]_block_invoke.865
- __66-[SpotlightReceiverConnection deleteFromBundle:domainIdentifiers:]_block_invoke.344
- __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2240
- __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2241
- __67-[SpotlightReceiverConnection deleteFromBundle:encodedIdentifiers:]_block_invoke.339
- __68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke.2801
- __68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke_2.2804
- __68-[SPCoreSpotlightIndexer issueDuplicateOidCheckWithGroup:protected:]_block_invoke.2620
- __69-[SPConcreteCoreSpotlightIndexer issueDumpReverse:completionHandler:]_block_invoke.1106
- __70-[SPConcreteCoreSpotlightIndexer removeExpiredItemsForBundleId:group:]_block_invoke.725
- __70-[SPConcreteCoreSpotlightIndexer removeExpiredItemsForBundleId:group:]_block_invoke_2.731
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1156
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1165
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1157
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1171
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_3.1175
- __71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke.1013
- __71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke_2.1016
- __71-[SpotlightReceiverConnection addUserActions:bundleID:protectionClass:]_block_invoke.348
- __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.995
- __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.996
- __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke_2.999
- __72-[SpotlightReceiverConnection deleteFromBundle:contentType:identifiers:]_block_invoke.341
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1504
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1504.cold.1
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1508
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1508.cold.1
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1511
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1525
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1529
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1535
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1542
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.cold.1
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke_2.1532
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke_2.1538
- __73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke.2811
- __73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke_2.2814
- __75-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndCompletionBlock:]_block_invoke.3587
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1328
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1333
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1344
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1329
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1334
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1347
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1347.cold.1
- __78-[MDSearchableIndexService performDataMigrationWithTimeout:completionHandler:]_block_invoke.151
- __78-[MDSearchableIndexService performDataMigrationWithTimeout:completionHandler:]_block_invoke.163
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.886
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.898
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.925
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.927
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.933
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.934
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.941
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.947
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.948
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.952
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.958
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.964
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.973
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.977
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.890
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.901
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.926
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.930
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.937
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.937.cold.1
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.944
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.951
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.955
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.961
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.967
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.978
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.894
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.904
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.981
- __78-[SPConcreteCoreSpotlightIndexer scheduleMaintenance:description:forDarkWake:]_block_invoke.654
- __78-[SPCoreSpotlightIndexer _reindexAllIdentifiersWithExtension:completionBlock:]_block_invoke.3577
- __78-[SPCoreSpotlightIndexer _reindexAllIdentifiersWithExtension:completionBlock:]_block_invoke.3580
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1065
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1066
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1084
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1069
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1087
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1087.cold.1
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_3.1070
- __79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke.2791
- __79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke_2.2794
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2726
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2730
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_2.2729
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_2.2731
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_3.2734
- __80-[SPCoreSpotlightIndexer cleanupStringsWithProtectionClasses:completionHandler:]_block_invoke.2563
- __80-[SPCoreSpotlightIndexer cleanupStringsWithProtectionClasses:completionHandler:]_block_invoke_2.2564
- __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2877
- __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2882
- __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke_2.2886
- __81-[SpotlightReceiverConnection deleteAllInteractionsWithBundleID:protectionClass:]_block_invoke.362
- __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.285
- __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.285.cold.1
- __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.285.cold.2
- __84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke.3543
- __84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke_2.3546
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3463
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3463.cold.1
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3465
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3469
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3469.cold.1
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3470
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3471
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3471.cold.1
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3472
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3476
- __87-[SPConcreteCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke.1471
- __87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke.2688
- __87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke_2.2691
- __87-[SpotlightReceiverConnection addInteraction:intentClassName:bundleID:protectionClass:]_block_invoke.359
- __89-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndIdentifiersAndCompletionBlock:]_block_invoke.3596
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2965
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2977
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3000
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3036
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3040
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3044
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3067
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3077
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3090
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3276
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3331
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3334
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3344
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3350
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3351
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3357
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3361
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3380
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3440
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.2980
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3091
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3307
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3337
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3405
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.2981
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3101
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3308
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3409
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3102
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3311
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3433
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_5.3321
- __90-[SpotlightReceiverConnection deleteInteractionsWithIdentifiers:bundleID:protectionClass:]_block_invoke.360
- __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1404
- __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1405
- __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1020
- __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1021
- __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1028
- __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2775
- __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2781
- __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke_2.2782
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.762
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.763
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.764
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.768
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke_2.767
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke_2.771
- __95-[SpotlightReceiverConnection deleteInteractionsWithGroupIdentifiers:bundleID:protectionClass:]_block_invoke.361
- __96-[SpotlightDaemonServer handleJob:protectionClass:perClientCompletionHandler:completionHandler:]_block_invoke.73
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1431
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1440
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1440.cold.1
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1444
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1450
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_2.1445
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_2.1453
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2541
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2541.cold.1
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2542
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2550
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2555
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2558
- __99-[SpotlightReceiverConnection deleteUserActivitiesWithPersistentIdentifiers:bundleID:retainedData:]_block_invoke.351
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__110__pop_heapB8ne200100INS_17_ClassicAlgPolicyE22_compareTopKCandidatesNS_11__wrap_iterIPNS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEEEvT1_SE_RT0_NS_15iterator_traitsISE_E15difference_typeE
- __ZNSt3__110__pop_heapB8ne200100INS_17_ClassicAlgPolicyE27_compareCorectionCandidatesNS_11__wrap_iterIPNS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEEEEEEvT1_SE_RT0_NS_15iterator_traitsISE_E15difference_typeE
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B8ne200100ILi0EEEPKc
- __ZNSt3__114__split_bufferINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEERNS5_IS8_EEE17__destruct_at_endB8ne200100EPS8_
- __ZNSt3__114__split_bufferINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEERNS_9allocatorIS8_EEE17__destruct_at_endB8ne200100EPS8_
- __ZNSt3__117__floyd_sift_downB8ne200100INS_17_ClassicAlgPolicyER22_compareTopKCandidatesNS_11__wrap_iterIPNS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEEET1_SF_OT0_NS_15iterator_traitsISF_E15difference_typeE
- __ZNSt3__117__floyd_sift_downB8ne200100INS_17_ClassicAlgPolicyER27_compareCorectionCandidatesNS_11__wrap_iterIPNS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEEEEEET1_SF_OT0_NS_15iterator_traitsISF_E15difference_typeE
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS1_IcEEEEfEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERSC_m
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERSD_m
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIfEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
- __ZNSt3__119__allocator_destroyB8ne200100INS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEENS_16reverse_iteratorIPS9_EESD_EEvRT_T0_T1_
- __ZNSt3__119__allocator_destroyB8ne200100INS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEPS9_SB_EEvRT_T0_T1_
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEPSA_EEED2B8ne200100Ev
- __ZNSt3__134__uninitialized_allocator_relocateB8ne200100INS_9allocatorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEPS9_EEvRT_T0_SE_SE_
- __ZNSt3__16vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEENS5_IS8_EEE16__destroy_vectorclB8ne200100Ev
- __ZNSt3__16vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEENS5_IS8_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEENS5_IS8_EEE5clearB8ne200100Ev
- __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEENS_9allocatorIS8_EEE16__destroy_vectorclB8ne200100Ev
- __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEENS_9allocatorIS8_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEENS_9allocatorIS8_EEE22__base_destruct_at_endB8ne200100EPS8_
- __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEENS_9allocatorIS8_EEE9push_backB8ne200100EOS8_
- __ZNSt3__16vectorIfNS_9allocatorIfEEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorIfNS_9allocatorIfEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIfNS_9allocatorIfEEEC2B8ne200100EmRKf
- __ZNSt3__19__sift_upB8ne200100INS_17_ClassicAlgPolicyER22_compareTopKCandidatesNS_11__wrap_iterIPNS_4pairIU8__strongP8NSStringU8__strongP8NSNumberEEEEEEvT1_SF_OT0_NS_15iterator_traitsISF_E15difference_typeE
- __ZNSt3__19__sift_upB8ne200100INS_17_ClassicAlgPolicyER27_compareCorectionCandidatesNS_11__wrap_iterIPNS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEfEEEEEEvT1_SF_OT0_NS_15iterator_traitsISF_E15difference_typeE
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- ___160-[SPConcreteCoreSpotlightIndexer _startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultsHandler:resultQueue:postFilter:clientBundleID:]_block_invoke
- ___223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke
- ___223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_2
- ___223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_3
- ___223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_4
- ___223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_5
- ___62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke
- ___62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke_2
- ___64-[SPCoreSpotlightIndexer revokeExpiredItems:activity:protected:]_block_invoke
- ___64-[SPCoreSpotlightIndexer revokeExpiredItems:activity:protected:]_block_invoke_2
- ___64-[SPCoreSpotlightIndexer revokeExpiredItems:activity:protected:]_block_invoke_3
- ___76-[SPConcreteCoreSpotlightIndexer updateDerivedIsMeIfNotAlready:group:state:]_block_invoke
- ___85-[SPConcreteCoreSpotlightIndexer updateDerivedIsMe:runOtherFixups:force:group:state:]_block_invoke
- ___90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_16
- ___90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_17
- ___90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_18
- ___90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_19
- ___block_descriptor_104_e8_32s40s48s56s64s72r80w_e69_v48?0"SPQueryJob"8q16Q24^{__MDStoreOIDArray=}32^{__MDPlistBytes=}40l
- ___block_descriptor_113_e8_32s40s48bs56w_e20_v20?0B8"NSError"12l
- ___block_descriptor_136_e8_32s40s48r56r64r72r80r_e20_v20?0"NSError"8B16l
- ___block_descriptor_153_e8_32s40s48s56s64s72s80bs88bs96w_e29_v24?0"NSArray"8"NSError"16l
- ___block_descriptor_154_e8_32s40s48s56s64bs72bs80r88r96w_e17_v16?0"NSError"8l
- ___block_descriptor_184_e8_32s40s48s56s64r72r80r88r96r104r112r120w_e67_v44?0i8Q12^{__MDStoreOIDArray=}20^{__MDPlistBytes=}28"NSString"36l
- ___block_descriptor_40_e8_32s_e17_B16?0"NSArray"8l
- ___block_descriptor_48_e8_32bs_e40_v16?0"SPConcreteCoreSpotlightIndexer"8l
- ___block_descriptor_56_e8_32s40bs_e5_v8?0l
- ___block_descriptor_59_e8_32s40s_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48r56w_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48r56w_e69_v48?0"SPQueryJob"8q16Q24^{__MDStoreOIDArray=}32^{__MDPlistBytes=}40l
- ___block_descriptor_76_e8_32s40s48bs_e69_v48?0"SPQueryJob"8q16Q24^{__MDStoreOIDArray=}32^{__MDPlistBytes=}40l
- ___block_descriptor_80_e8_32bs_e17_v16?0"NSError"8l
- ___block_descriptor_92_e8_32s40s48s56s64s72s80r_e17_v16?0"NSError"8l
- ___copy_helper_block_e8_32s40s48r56r64r72r80r
- ___copy_helper_block_e8_32s40s48s56s64s72r80w
- ___destroy_helper_block_e8_32s40s48r56r64r72r80r
- ___destroy_helper_block_e8_32s40s48s56s64s72r80w
- __block_literal_global.1205
- __block_literal_global.1210
- __block_literal_global.1216
- __block_literal_global.1219
- __block_literal_global.1222
- __block_literal_global.1268
- __block_literal_global.1286
- __block_literal_global.1317
- __block_literal_global.1320
- __block_literal_global.154
- __block_literal_global.1678
- __block_literal_global.1690
- __block_literal_global.2203
- __block_literal_global.2208
- __block_literal_global.2218
- __block_literal_global.2222
- __block_literal_global.2243
- __block_literal_global.2245
- __block_literal_global.2247
- __block_literal_global.2250
- __block_literal_global.2261
- __block_literal_global.2281
- __block_literal_global.2324
- __block_literal_global.2356
- __block_literal_global.2369
- __block_literal_global.2392
- __block_literal_global.244
- __block_literal_global.2454
- __block_literal_global.247
- __block_literal_global.2497
- __block_literal_global.2525
- __block_literal_global.2529
- __block_literal_global.2540
- __block_literal_global.2570
- __block_literal_global.2608
- __block_literal_global.2615
- __block_literal_global.2617
- __block_literal_global.2626
- __block_literal_global.2646
- __block_literal_global.2649
- __block_literal_global.2656
- __block_literal_global.2708
- __block_literal_global.2760
- __block_literal_global.2784
- __block_literal_global.283
- __block_literal_global.287
- __block_literal_global.2913
- __block_literal_global.315
- __block_literal_global.317
- __block_literal_global.3214
- __block_literal_global.3219
- __block_literal_global.3224
- __block_literal_global.3229
- __block_literal_global.3234
- __block_literal_global.3239
- __block_literal_global.3244
- __block_literal_global.3249
- __block_literal_global.3254
- __block_literal_global.3488
- __block_literal_global.3563
- __block_literal_global.3590
- __block_literal_global.4208
- __block_literal_global.4250
- __block_literal_global.4258
- __block_literal_global.4285
- __block_literal_global.4292
- __block_literal_global.489
- __block_literal_global.534
- __block_literal_global.629
- __block_literal_global.683
- __block_literal_global.727
- __block_literal_global.835
- __block_literal_global.856
- __block_literal_global.859
- __block_literal_global.861
- __block_literal_global.888
- __block_literal_global.893
- __block_literal_global.900
- __block_literal_global.903
- __block_literal_global.906
- __block_literal_global.946
- __block_literal_global.957
- __block_literal_global.963
- __block_literal_global.969
- __block_literal_global.975
- _createEqualORQuery
- _createNotEqualANDQuery
- _kUTTypeEmailMessage
- _objc_msgSend$_startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultsHandler:resultQueue:
- _objc_msgSend$_startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultsHandler:resultQueue:postFilter:
- _objc_msgSend$_startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:maxCount:resultsHandler:resultQueue:postFilter:clientBundleID:
- _objc_msgSend$_startInternalQueryWithIndex:query:fetchAttributes:forBundleIds:resultsHandler:resultQueue:
- _objc_msgSend$capitalizedString
- _objc_msgSend$revokeExpiredItems:activity:
- _objc_msgSend$revokeExpiredItems:activity:protected:
- _objc_msgSend$taskForTopHitQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:
- _objc_msgSend$updateDerivedIsFromMe:fullName:emails:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsFromMeNot:fullName:emails:group:forceMerge:
- _objc_msgSend$updateDerivedIsFromMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsFromMeRankingNot:nameTokens:group:forceMerge:
- _objc_msgSend$updateDerivedIsMe:group:order:aliasName:fullName:nameTokens:givenNameTokens:nonGivenNameTokens:emails:
- _objc_msgSend$updateDerivedIsMe:nameTokens:alias:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsMe:runOtherFixups:force:group:state:
- _objc_msgSend$updateDerivedIsMeIfNotAlready:group:order:aliasName:fullName:nameTokens:givenNameTokens:nonGivenNameTokens:emails:
- _objc_msgSend$updateDerivedIsMeIfNotAlready:group:state:
- _objc_msgSend$updateDerivedIsMeNot:nameTokens:alias:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingNot:nameTokens:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingOCR:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingOCRNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingOCRTextContentMatch:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingOCRTextContentMatchNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingPreExtraction:givenNameTokens:nonGivenNameTokens:alias:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingPreExtractionNot:givenNameTokens:nonGivenNameTokens:alias:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingSpan:fullName:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingSpanNot:fullName:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingTextContentMatch:nameTokens:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingTextContentMatchNot2:nameTokens:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingTextContentMatchNot:nameTokens:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingToken:nameTokens:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeRankingTokenNot:nameTokens:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeTextContentMatch:nameTokens:alias:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsMeTextContentMatchNot:nameTokens:alias:group:forceMerge:
- _objc_msgSend$updateDerivedIsToMe:fullName:emails:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsToMeNot:fullName:emails:group:forceMerge:
- _objc_msgSend$updateDerivedIsToMeRanking:nameTokens:onlyIfNotAlready:group:forceMerge:
- _objc_msgSend$updateDerivedIsToMeRankingNot:nameTokens:group:forceMerge:
- _objc_retainAutoreleaseReturnValue
- _sIndexMeCardFirstTimeCheckedFileLock
- _sIndexMeCardInfoLock

```
