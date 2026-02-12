## Spotlight

> `/System/Library/PrivateFrameworks/Spotlight.framework/Versions/A/Spotlight`

```diff

-2400.14.402.0.0
-  __TEXT.__text: 0x94f08
-  __TEXT.__auth_stubs: 0x1f60
-  __TEXT.__objc_methlist: 0x469c
-  __TEXT.__const: 0x1878
-  __TEXT.__cstring: 0x6604
-  __TEXT.__gcc_except_tab: 0x3634
-  __TEXT.__oslogstring: 0x277f
+2400.18.405.0.0
+  __TEXT.__text: 0x95b20
+  __TEXT.__auth_stubs: 0x1f50
+  __TEXT.__objc_methlist: 0x46c4
+  __TEXT.__const: 0x1862
+  __TEXT.__gcc_except_tab: 0x3768
+  __TEXT.__cstring: 0x664d
+  __TEXT.__oslogstring: 0x282f
   __TEXT.__ustring: 0x2c
-  __TEXT.__swift5_typeref: 0x628
+  __TEXT.__constg_swiftt: 0x6ac
+  __TEXT.__swift5_typeref: 0x627
+  __TEXT.__swift5_reflstr: 0x407
+  __TEXT.__swift5_fieldmd: 0x554
+  __TEXT.__swift5_types: 0x64
   __TEXT.__swift5_capture: 0x138
-  __TEXT.__swift5_reflstr: 0x403
   __TEXT.__swift5_assocty: 0x108
-  __TEXT.__swift5_fieldmd: 0x554
-  __TEXT.__constg_swiftt: 0x6ac
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_protos: 0x8
   __TEXT.__swift5_proto: 0xf0
-  __TEXT.__swift5_types: 0x64
   __TEXT.__swift_as_entry: 0x38
   __TEXT.__swift_as_ret: 0x48
-  __TEXT.__unwind_info: 0x1cb0
+  __TEXT.__unwind_info: 0x1cf8
   __TEXT.__eh_frame: 0xa90
   __TEXT.__objc_classname: 0x637
-  __TEXT.__objc_methname: 0xebeb
-  __TEXT.__objc_methtype: 0x13eb
-  __TEXT.__objc_stubs: 0xcf40
-  __DATA_CONST.__got: 0xff0
-  __DATA_CONST.__const: 0xbe8
+  __TEXT.__objc_methname: 0xecd0
+  __TEXT.__objc_methtype: 0x1454
+  __TEXT.__objc_stubs: 0xd060
+  __DATA_CONST.__got: 0x1008
+  __DATA_CONST.__const: 0xbf0
   __DATA_CONST.__objc_classlist: 0x210
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3e68
+  __DATA_CONST.__objc_selrefs: 0x3eb0
   __DATA_CONST.__objc_superrefs: 0x170
   __DATA_CONST.__objc_arraydata: 0x9e8
-  __AUTH_CONST.__auth_got: 0xfc8
-  __AUTH_CONST.__auth_ptr: 0x218
-  __AUTH_CONST.__const: 0x3378
+  __AUTH_CONST.__auth_got: 0xfc0
+  __AUTH_CONST.__auth_ptr: 0x220
+  __AUTH_CONST.__const: 0x33a8
   __AUTH_CONST.__cfstring: 0x6960
-  __AUTH_CONST.__objc_const: 0x6bb0
-  __AUTH_CONST.__objc_arrayobj: 0x288
+  __AUTH_CONST.__objc_const: 0x6bd0
   __AUTH_CONST.__objc_intobj: 0x780
+  __AUTH_CONST.__objc_arrayobj: 0x288
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x628
   __AUTH.__data: 0x228
-  __DATA.__objc_ivar: 0x534
+  __DATA.__objc_ivar: 0x538
   __DATA.__data: 0x848
-  __DATA.__bss: 0x1e50
+  __DATA.__bss: 0x1e70
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x1148
   __DATA_DIRTY.__data: 0x379
-  __DATA_DIRTY.__bss: 0x6d8
+  __DATA_DIRTY.__bss: 0x6b8
   __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /System/Library/PrivateFrameworks/SpotlightDaemon.framework/Versions/A/SpotlightDaemon
   - /System/Library/PrivateFrameworks/SpotlightResources.framework/Versions/A/SpotlightResources
   - /System/Library/PrivateFrameworks/SpotlightServices.framework/Versions/A/SpotlightServices
-  - /System/Library/PrivateFrameworks/StoreFoundation.framework/Versions/A/StoreFoundation
+  - /System/Library/PrivateFrameworks/SpotlightUIServices.framework/Versions/A/SpotlightUIServices
   - /System/Library/PrivateFrameworks/ToolKit.framework/Versions/A/ToolKit
   - /usr/lib/libDiagnosticMessagesClient.dylib
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/swift/libswiftOpenCL.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
   - /usr/lib/swift/libswiftQuickLookUI.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: FB9F3A6F-3714-3CA2-9BF3-BEB785D38A18
-  Functions: 2535
-  Symbols:   6081
+  UUID: 2E0E25EA-0AF2-37EA-B99F-01FBE8B833E5
+  Functions: 2540
+  Symbols:   6104
   CStrings:  0
 
Symbols:
+ +[SPMetadataQuery filterResultsFromSearchEntities:]
+ -[SPAppManager _addNewApp:shouldIndex:]
+ -[SPAppManager _addNewItems:shouldIndex:]
+ -[SPAppManager _addNewItems:shouldIndex:].cold.1
+ -[SPAppManager _updateAppIndexWithFoundApps:]
+ OBJC_IVAR_$_SPAppManager._appQueryComplete
+ SPUISSafariContentTypeCloudTab_block_invoke.onceToken
+ SPUISSafariContentTypeCloudTab_block_invoke.onceToken.873
+ SPUISSafariContentTypeCloudTab_block_invoke.onceTokenAgain
+ SPUISSafariContentTypeCloudTab_block_invoke.preferredTopHitGroups
+ SPUISSafariContentTypeCloudTab_block_invoke.serverMusicBundles
+ SPUISSafariContentTypeCloudTab_block_invoke.serverWebBundles
+ SPUISSafariContentTypeCloudTab_block_invoke_2.onceToken
+ SPUISSafariContentTypeCloudTab_block_invoke_2.preferredTopHitGroups
+ _OBJC_CLASS_$_NSPredicate
+ _OBJC_CLASS_$_SPUISContactStore
+ _OBJC_CLASS_$_SPUISDataDetectorResultGenerator
+ _OBJC_CLASS_$_SPUISDefaultsManager
+ _OBJC_CLASS_$_SPUISFileProviderUtilities
+ _OBJC_CLASS_$_SPUISICloudDriveUtilities
+ _OBJC_CLASS_$_SPUISLegacySectionBuilder
+ _OBJC_CLASS_$_SPUISRecentResultsManager
+ _OBJC_CLASS_$_SPUISResultBuilder
+ _OBJC_CLASS_$_SPUISSearchInAppResultBuilder
+ _OBJC_CLASS_$_SPUISSearchableWebsiteResultBuilder
+ _OBJC_CLASS_$_SPUISSectionBuilderHandler
+ _OBJC_CLASS_$_SPUISSuggestionResultBuilder
+ _OBJC_CLASS_$_SPUISSuggestionSectionBuilder
+ __119-[SPQueryTask(Ranking) rankAndPrune:maxResults:totalResultCount:query:currentLocale:isAdvancedQuerySyntax:currentTime:]_block_invoke.999
+ __23-[SPZKWQueryTask start]_block_invoke.554
+ __23-[SPZKWQueryTask start]_block_invoke.554.cold.1
+ __23-[SPZKWQueryTask start]_block_invoke.565
+ __23-[SPZKWQueryTask start]_block_invoke.566
+ __23-[SPZKWQueryTask start]_block_invoke.570
+ __23-[SPZKWQueryTask start]_block_invoke.570.cold.1
+ __23-[SPZKWQueryTask start]_block_invoke.570.cold.2
+ __23-[SPZKWQueryTask start]_block_invoke.570.cold.3
+ __23-[SPZKWQueryTask start]_block_invoke.574
+ __23-[SPZKWQueryTask start]_block_invoke.574.cold.1
+ __23-[SPZKWQueryTask start]_block_invoke.574.cold.2
+ __23-[SPZKWQueryTask start]_block_invoke.586
+ __25-[SPMetadataQuery cancel]_block_invoke.566
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke.975
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke.980
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke.986
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke.989
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke_2.976
+ __32-[SPMetadataQuery _prepareQuery]_block_invoke_2.981
+ __39-[SPAppManager _addNewApp:shouldIndex:]_block_invoke.cold.1
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.828
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.874
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.914
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.914.cold.1
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_2.831
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_2.915
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_3.851
+ __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_3.918
+ __40-[SPCoreSpotlightQuery responseSections]_block_invoke.598
+ __40-[SPCoreSpotlightQuery responseSections]_block_invoke.602
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.786
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.791
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.796
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.798
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.803
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.787
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.792
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.797
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.799
+ __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.804
+ __45-[SPAppManager _updateAppIndexWithFoundApps:]_block_invoke.cold.1
+ __50-[SPAppManager findAppsWithAttributes:completion:]_block_invoke.139
+ __50-[SPAppManager findAppsWithAttributes:completion:]_block_invoke.146
+ __56-[SPCoreSpotlightQuery findMatchingKeyboardAliasActions]_block_invoke.814
+ __56-[SPCoreSpotlightQuery findMatchingKeyboardAliasActions]_block_invoke.817
+ __59-[SPQueryTask(MixedRanking) dedupCalendarRecurringResults:]_block_invoke.731
+ __61-[SPQueryTask(Ranking) dedupeQuickWebsiteResultsForSections:]_block_invoke.773
+ __OBJC_$_CLASS_METHODS_SPQueryTask(MixedRanking|Ranking)
+ __OBJC_$_INSTANCE_METHODS_SPQueryTask(MixedRanking|Ranking)
+ __SPProcessResultsInSection_block_invoke.688
+ __SPProcessResultsInSection_block_invoke.704
+ ___39-[SPAppManager _addNewApp:shouldIndex:]_block_invoke
+ ___45-[SPAppManager _updateAppIndexWithFoundApps:]_block_invoke
+ ___51+[SPMetadataQuery filterResultsFromSearchEntities:]_block_invoke
+ ___block_descriptor_40_e8_32s_e41_B24?0"SSFilterResult"8"NSDictionary"16l
+ ___block_descriptor_40_ea8_32s_e811_v240?0{IndexResults=I{function<bool (SPResultValueItem, SPResultValueItem)>={__value_func<bool (SPResultValueItem, SPResultValueItem)>=(type=[24C])^v}}{vector<SPResultValueItem, std::allocator<SPResultValueItem>>=^{SPResultValueItem}^{SPResultValueItem}{?=^{SPResultValueItem}}}{tt_hash_table<SPResultValueItemHashTableEntry>=I{vector<SPResultValueItemHashTableEntry, std::allocator<SPResultValueItemHashTableEntry>>=^{SPResultValueItemHashTableEntry}^{SPResultValueItemHashTableEntry}{?=^{SPResultValueItemHashTableEntry}}}}{tt_hash_table<SPResultValueItemHashTableEntry>=I{vector<SPResultValueItemHashTableEntry, std::allocator<SPResultValueItemHashTableEntry>>=^{SPResultValueItemHashTableEntry}^{SPResultValueItemHashTableEntry}{?=^{SPResultValueItemHashTableEntry}}}}}8{SPResultValueItem=Tdiffff}160l
+ ___block_descriptor_48_ea8_32s40s_e17_v16?0"NSArray"8l
+ ___block_descriptor_48_ea8_32s40s_e17_v16?0"NSError"8l
+ ___block_descriptor_56_ea8_32s40s48bs_e5_v8?0l
+ ___copy_helper_block_ea8_32s40s48b
+ __block_literal_global.1089
+ __block_literal_global.1091
+ __block_literal_global.544
+ __block_literal_global.547
+ __block_literal_global.556
+ __block_literal_global.588
+ __block_literal_global.599
+ __block_literal_global.610
+ __block_literal_global.621
+ __block_literal_global.708
+ __block_literal_global.716
+ __block_literal_global.718
+ __block_literal_global.723
+ __block_literal_global.726
+ __block_literal_global.736
+ __block_literal_global.747
+ __block_literal_global.779
+ __block_literal_global.803
+ __block_literal_global.807
+ __block_literal_global.808
+ __block_literal_global.810
+ __block_literal_global.830
+ __block_literal_global.834
+ __block_literal_global.876
+ __block_literal_global.917
+ __block_literal_global.920
+ __getGreaterOperator_block_invoke.1071
+ __getGreaterOperator_block_invoke.1074
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_Spotlight
+ _objc_msgSend$_addNewApp:shouldIndex:
+ _objc_msgSend$_addNewItems:shouldIndex:
+ _objc_msgSend$_updateAppIndexWithFoundApps:
+ _objc_msgSend$contentModificationDate
+ _objc_msgSend$filterResultsForAccounts
+ _objc_msgSend$filterUsingPredicate:
+ _objc_msgSend$folderScopeURLs
+ _objc_msgSend$folderScopesFromURLs:
+ _objc_msgSend$intersectSet:
+ _objc_msgSend$predicateWithBlock:
- -[SPAppManager _addNewApp:]
- -[SPAppManager addNewItems:].cold.1
- AAFMediaTypeXML_block_invoke.onceToken
- AAFMediaTypeXML_block_invoke.onceToken.429
- AAFMediaTypeXML_block_invoke.onceTokenAgain
- AAFMediaTypeXML_block_invoke.preferredTopHitGroups
- AAFMediaTypeXML_block_invoke.serverMusicBundles
- AAFMediaTypeXML_block_invoke.serverWebBundles
- AAFMediaTypeXML_block_invoke_2.onceToken
- AAFMediaTypeXML_block_invoke_2.preferredTopHitGroups
- _OBJC_CLASS_$_SSContactStore
- _OBJC_CLASS_$_SSDataDetectorResultGenerator
- _OBJC_CLASS_$_SSFileProviderUtilities
- _OBJC_CLASS_$_SSICloudDriveUtilities
- _OBJC_CLASS_$_SSLegacySectionBuilder
- _OBJC_CLASS_$_SSRecentResultsManager
- _OBJC_CLASS_$_SSSearchInAppResultBuilder
- _OBJC_CLASS_$_SSSearchableWebsiteResultBuilder
- _OBJC_CLASS_$_SSSectionBuilderHandler
- _OBJC_CLASS_$_SSSuggestionResultBuilder
- _OBJC_CLASS_$_SSSuggestionSectionBuilder
- _SSAskLLMEnabled
- __119-[SPQueryTask(Ranking) rankAndPrune:maxResults:totalResultCount:query:currentLocale:isAdvancedQuerySyntax:currentTime:]_block_invoke.558
- __23-[SPZKWQueryTask start]_block_invoke.29
- __23-[SPZKWQueryTask start]_block_invoke.29.cold.1
- __23-[SPZKWQueryTask start]_block_invoke.40
- __23-[SPZKWQueryTask start]_block_invoke.41
- __23-[SPZKWQueryTask start]_block_invoke.45
- __23-[SPZKWQueryTask start]_block_invoke.45.cold.1
- __23-[SPZKWQueryTask start]_block_invoke.45.cold.2
- __23-[SPZKWQueryTask start]_block_invoke.45.cold.3
- __23-[SPZKWQueryTask start]_block_invoke.49
- __23-[SPZKWQueryTask start]_block_invoke.49.cold.1
- __23-[SPZKWQueryTask start]_block_invoke.49.cold.2
- __23-[SPZKWQueryTask start]_block_invoke.61
- __25-[SPMetadataQuery cancel]_block_invoke.104
- __27-[SPAppManager _addNewApp:]_block_invoke.cold.1
- __32-[SPMetadataQuery _prepareQuery]_block_invoke.516
- __32-[SPMetadataQuery _prepareQuery]_block_invoke.521
- __32-[SPMetadataQuery _prepareQuery]_block_invoke.527
- __32-[SPMetadataQuery _prepareQuery]_block_invoke.530
- __32-[SPMetadataQuery _prepareQuery]_block_invoke_2.517
- __32-[SPMetadataQuery _prepareQuery]_block_invoke_2.522
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.378
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.430
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.470
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke.470.cold.1
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_2.381
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_2.471
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_3.404
- __39-[SPQueryTask(Ranking) finishResponse:]_block_invoke_3.474
- __40-[SPCoreSpotlightQuery responseSections]_block_invoke.145
- __40-[SPCoreSpotlightQuery responseSections]_block_invoke.149
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.333
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.338
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.343
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.345
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke.350
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.334
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.339
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.344
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.346
- __44-[SPCoreSpotlightQuery createAndStartQuery:]_block_invoke_2.351
- __50-[SPAppManager findAppsWithAttributes:completion:]_block_invoke.144
- __56-[SPCoreSpotlightQuery findMatchingKeyboardAliasActions]_block_invoke.361
- __56-[SPCoreSpotlightQuery findMatchingKeyboardAliasActions]_block_invoke.364
- __59-[SPQueryTask(MixedRanking) dedupCalendarRecurringResults:]_block_invoke.290
- __61-[SPQueryTask(Ranking) dedupeQuickWebsiteResultsForSections:]_block_invoke.323
- __OBJC_$_CLASS_METHODS_SPQueryTask(Ranking|MixedRanking)
- __OBJC_$_INSTANCE_METHODS_SPQueryTask(Ranking|MixedRanking)
- __SPProcessResultsInSection_block_invoke.226
- __SPProcessResultsInSection_block_invoke.242
- ___27-[SPAppManager _addNewApp:]_block_invoke
- ___50-[SPAppManager findAppsWithAttributes:completion:]_block_invoke_2
- ___50-[SPAppManager findAppsWithAttributes:completion:]_block_invoke_3
- ___block_descriptor_40_ea8_32bs_e5_v8?0l
- ___block_descriptor_40_ea8_32s_e17_v16?0"NSArray"8l
- ___block_descriptor_40_ea8_32s_e799_v240?0{IndexResults=I{function<bool (SPResultValueItem, SPResultValueItem)>={__value_func<bool (SPResultValueItem, SPResultValueItem)>=(type=[24C])^v}}{vector<SPResultValueItem, std::allocator<SPResultValueItem>>=^{SPResultValueItem}^{SPResultValueItem}^{SPResultValueItem}}{tt_hash_table<SPResultValueItemHashTableEntry>=I{vector<SPResultValueItemHashTableEntry, std::allocator<SPResultValueItemHashTableEntry>>=^{SPResultValueItemHashTableEntry}^{SPResultValueItemHashTableEntry}^{SPResultValueItemHashTableEntry}}}{tt_hash_table<SPResultValueItemHashTableEntry>=I{vector<SPResultValueItemHashTableEntry, std::allocator<SPResultValueItemHashTableEntry>>=^{SPResultValueItemHashTableEntry}^{SPResultValueItemHashTableEntry}^{SPResultValueItemHashTableEntry}}}}8{SPResultValueItem=Tdiffff}160l
- ___block_descriptor_48_ea8_32s40bs_e17_v16?0"NSError"8l
- ___copy_helper_block_ea8_32b
- __block_literal_global.132
- __block_literal_global.143
- __block_literal_global.154
- __block_literal_global.159
- __block_literal_global.246
- __block_literal_global.259
- __block_literal_global.264
- __block_literal_global.266
- __block_literal_global.267
- __block_literal_global.285
- __block_literal_global.295
- __block_literal_global.329
- __block_literal_global.344
- __block_literal_global.349
- __block_literal_global.367
- __block_literal_global.380
- __block_literal_global.384
- __block_literal_global.432
- __block_literal_global.473
- __block_literal_global.476
- __block_literal_global.630
- __block_literal_global.632
- __block_literal_global.82
- __block_literal_global.85
- __block_literal_global.94
- __getGreaterOperator_block_invoke.630
- __getGreaterOperator_block_invoke.633
- _objc_msgSend$_addNewApp:

```
