## TrialServer

> `/System/Library/PrivateFrameworks/TrialServer.framework/Versions/A/TrialServer`

```diff

-474.3.0.0.0
-  __TEXT.__text: 0x1762b8
+474.2.0.5.0
+  __TEXT.__text: 0x177000
   __TEXT.__auth_stubs: 0xdc0
   __TEXT.__delay_helper: 0x798
-  __TEXT.__objc_methlist: 0xbe0c
+  __TEXT.__objc_methlist: 0xbf34
   __TEXT.__const: 0xe70
-  __TEXT.__cstring: 0x15d1c
-  __TEXT.__oslogstring: 0x1d389
-  __TEXT.__gcc_except_tab: 0x9ac8
-  __TEXT.__unwind_info: 0x44e0
-  __TEXT.__objc_classname: 0x2866
-  __TEXT.__objc_methname: 0x1e658
-  __TEXT.__objc_methtype: 0x56a4
-  __TEXT.__objc_stubs: 0x155c0
+  __TEXT.__cstring: 0x15faa
+  __TEXT.__oslogstring: 0x1d1dc
+  __TEXT.__gcc_except_tab: 0x9ad0
+  __TEXT.__unwind_info: 0x4528
+  __TEXT.__objc_classname: 0x286f
+  __TEXT.__objc_methname: 0x1e939
+  __TEXT.__objc_methtype: 0x56cd
+  __TEXT.__objc_stubs: 0x15820
   __DATA_CONST.__got: 0x1380
-  __DATA_CONST.__const: 0xf08
+  __DATA_CONST.__const: 0xf18
   __DATA_CONST.__objc_classlist: 0x918
-  __DATA_CONST.__objc_catlist: 0x70
+  __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x230
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6130
+  __DATA_CONST.__objc_selrefs: 0x61e0
   __DATA_CONST.__objc_protorefs: 0x40
   __DATA_CONST.__objc_superrefs: 0x5e8
-  __DATA_CONST.__objc_arraydata: 0x330
+  __DATA_CONST.__objc_arraydata: 0x348
   __AUTH_CONST.__auth_got: 0x6f0
   __AUTH_CONST.__const: 0x7fc0
-  __AUTH_CONST.__cfstring: 0xdac0
-  __AUTH_CONST.__objc_const: 0x168c8
+  __AUTH_CONST.__cfstring: 0xdc00
+  __AUTH_CONST.__objc_const: 0x16978
   __AUTH_CONST.__objc_intobj: 0xa20
-  __AUTH_CONST.__objc_arrayobj: 0x300
+  __AUTH_CONST.__objc_arrayobj: 0x318
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x1158
   __AUTH.__data: 0x690
-  __DATA.__objc_ivar: 0x8fc
+  __DATA.__objc_ivar: 0x904
   __DATA.__data: 0x2620
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0xc8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 5BAFFB6F-A53E-37F1-84CD-3A1EE900751F
-  Functions: 4984
-  Symbols:   12809
+  UUID: B0649D39-F9A8-3410-B92E-26ADEE803DDC
+  Functions: 5010
+  Symbols:   12861
   CStrings:  0
 
Symbols:
+ +[TRIExternalConfigurationChangeProcessor _processConfigChangeWithServerContext:withTaskQueue:]
+ +[TRIExternalConfigurationChangeProcessor processAdsBucketIdChangeIfNecessaryForBucketId:withServerContext:withTaskQueue:]
+ +[TRIExternalConfigurationChangeProcessor processMapsBucketIdChangeIfNecessaryForBucketId:withServerContext:withTaskQueue:]
+ +[TRIExternalConfigurationChangeProcessor processStorefrontChangeIfNecessaryForStorefront:withServerContext:withTaskQueue:]
+ +[TRISystemInfo _adsBucketId:]
+ +[TRISystemInfo _storefront:]
+ -[NSData(TRIFunctions) tri_initWithEncodedString:]
+ -[NSString(TRIFunctions) tri_containsEncodedInteger:]
+ -[NSString(TRIFunctions) tri_intersectsEncodedIntegers:]
+ -[TRIPersistentUserSettings _persistArchivableObject:forKey:]
+ -[TRIPersistentUserSettings _persistedArchivableObjectForKey:ofClasses:]
+ -[TRIPersistentUserSettings persistAdsBucketId:]
+ -[TRIPersistentUserSettings persistStorefront:]
+ -[TRIPersistentUserSettings persistedAdsBucketId]
+ -[TRIPersistentUserSettings persistedStorefront]
+ -[TRISystemConfiguration adsBucketId]
+ -[TRISystemConfiguration storefront]
+ -[TRISystemInfo adsBucketId]
+ -[TRISystemInfo setAdsBucketId:]
+ -[TRISystemInfo setStorefront:]
+ -[TRISystemInfo storefront]
+ -[TRIXPCCovariateFetcher adsBucketIDWithNamespace:]
+ -[TRIXPCCovariateFetcher storefront]
+ OBJC_IVAR_$_TRISystemInfo._adsBucketId
+ OBJC_IVAR_$_TRISystemInfo._storefront
+ _OBJC_CLASS_$_TRIExternalConfigurationChangeProcessor
+ _OBJC_METACLASS_$_TRIExternalConfigurationChangeProcessor
+ _TRIPersistentAdsBucket
+ _TRIPersistentStorefront
+ __101-[TRIRemoteAssetStoreOperator saveAssetWithIdentifier:sourcePath:flockWitness:removeSourceOnFailure:]_block_invoke.392
+ __104+[TRIClientFactorPackUtils _enumerateAssetFactorLevelsInFlatBufferStorage:trialAssetBlock:maAssetBlock:]_block_invoke.327
+ __104+[TRIClientFactorPackUtils _enumerateAssetFactorLevelsInFlatBufferStorage:trialAssetBlock:maAssetBlock:]_block_invoke.330
+ __106-[TRIRemoteAssetPatcher applyPatchWithFilename:toSrcDir:writingToEmptyDestDir:postPatchCompression:error:]_block_invoke.38
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.410
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.418
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.420
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.428
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.430
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.431
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.433
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.441
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.443
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke_2.422
+ __111-[TRIFetchTreatmentTask _saveTreatment:experimentRecord:assetURLs:assetMetadata:context:paths:downloadOptions:]_block_invoke.342
+ __111-[TRIFetchTreatmentTask _saveTreatment:experimentRecord:assetURLs:assetMetadata:context:paths:downloadOptions:]_block_invoke.349
+ __113-[TRIFetchTreatmentTask _downloadAndSaveMAAssets:options:downloadNotificationKey:context:errorResult:fetchError:]_block_invoke.332
+ __115-[TRIRemoteAssetExtractor extractArchiveFromFile:withArchiveName:toEmptyDirectory:postExtractionCompression:error:]_block_invoke.32
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.586
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.592
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.599
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.610
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.613
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke_2.593
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke_2.600
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.472
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.480
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.485
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke_2.469
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke_2.482
+ __127-[TRIFetchOnDemandFactorsTask _asyncFetchMAAssetsFromFactorPacksWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.626
+ __127-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromTreatmentRecordsWithContext:downloadOptions:updatingAggregateProgress:]_block_invoke.519
+ __127-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromTreatmentRecordsWithContext:downloadOptions:updatingAggregateProgress:]_block_invoke_2.515
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.614
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.616
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.617
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.622
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke_2.615
+ __131-[TRIClientTreatment(TRIUtil) _triRequiredMAAssetsForInstallationWithAssetStore:subscriptionSettings:maProvider:aliasToUnaliasMap:]_block_invoke.322
+ __131-[TRIClientTreatment(TRIUtil) _triRequiredMAAssetsForInstallationWithAssetStore:subscriptionSettings:maProvider:aliasToUnaliasMap:]_block_invoke.324
+ __133+[TRIClientFactorPackUtils requiredAssetsForInstallationWithFactorPack:assetStore:maProvider:subscriptionSettings:aliasToUnaliasMap:]_block_invoke.374
+ __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.576
+ __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.577
+ __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.581
+ __151-[TRIFetchTreatmentTask _fetchAssetsWithArtifactProvider:recordId:experimentRecord:assetIndexes:downloadOptions:context:assetURLs:treatmentFetchError:]_block_invoke.387
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.530
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.531
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.537
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.543
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.547
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke_2.548
+ __156-[TRIAssetStoreOperator collectGarbageOlderThanNumScans:deletedAssetSize:ignoreRecentlyCreatedAssets:dryRun:includedCacheDeletableAssetIds:deletedAssetIds:]_block_invoke.376
+ __156-[TRIAssetStoreOperator collectGarbageOlderThanNumScans:deletedAssetSize:ignoreRecentlyCreatedAssets:dryRun:includedCacheDeletableAssetIds:deletedAssetIds:]_block_invoke.377
+ __158-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromFactorPacksWithContext:assetDiffFetchPlan:requiredAssetIds:downloadOptions:updatingAggregateProgress:]_block_invoke.557
+ __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.348
+ __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.354
+ __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.359
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.428
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.434
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.440
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.447
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.454
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.457
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.462
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke_2.448
+ __184+[TRIClientFactorPackUtils unlinkedOnDemandAssetsWithFactorPack:flatbufferFactorLevels:factorPackPath:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:unlinkedMAAssetsOnDisk:]_block_invoke.385
+ __184+[TRIClientFactorPackUtils unlinkedOnDemandAssetsWithFactorPack:flatbufferFactorLevels:factorPackPath:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:unlinkedMAAssetsOnDisk:]_block_invoke.388
+ __19-[TRIDServer start]_block_invoke.356
+ __19-[TRIDServer start]_block_invoke.368
+ __19-[TRIDServer start]_block_invoke.371
+ __19-[TRIDServer start]_block_invoke.375
+ __19-[TRIDServer start]_block_invoke.382
+ __34-[TRICancelableMAOperation cancel]_block_invoke.494
+ __41+[TRIClientFactorPackUtils uniqueAssets:]_block_invoke.396
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.412
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.418
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.434
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.449
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.484
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.489
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.490
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.413
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.419
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.435
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.450
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.491
+ __47-[TRIFetchOnDemandFactorsTask _asPersistedTask]_block_invoke.640
+ __47-[TRIFetchOnDemandFactorsTask _asPersistedTask]_block_invoke_2.642
+ __52-[TRIXPCCovariateFetcher sendMessageToRemoteObject:]_block_invoke.40
+ __53-[TRIMAProvider installedAssetsMatchingFullAssetIds:]_block_invoke.520
+ __55-[TRIFetchTreatmentTask runUsingContext:withTaskQueue:]_block_invoke.415
+ __55-[TRIFetchTreatmentTask runUsingContext:withTaskQueue:]_block_invoke.421
+ __57-[TRIFetchOnDemandFactorsTask _requiredDiskSpaceForPlan:]_block_invoke.484
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.499
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.524
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.526
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.540
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.546
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.550
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.554
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.557
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke_2.542
+ __60-[TRIXPCCovariateFetcher setupArchivingServiceXPCConnection]_block_invoke.31
+ __61-[TRIFetchOnDemandFactorsTask runUsingContext:withTaskQueue:]_block_invoke.469
+ __61-[TRIFetchOnDemandFactorsTask runUsingContext:withTaskQueue:]_block_invoke.481
+ __69-[TRIFetchFactorPackSetTask _requiredAssetsForFactorPackSet:context:]_block_invoke.406
+ __73-[TRIFetchFactorPackSetTask _saveFactorPackSet:requiredAssetMap:context:]_block_invoke.484
+ __73-[TRIFetchOnDemandFactorsTask _updateFactorPacksByMergingAssets:context:]_block_invoke.438
+ __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke.438
+ __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke_2.439
+ __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke_3.443
+ __78-[NSFileManager(TRIServer) triRemoveCachedANEBinariesForModelsFromPath:error:]_block_invoke.42
+ __78-[NSFileManager(TRIServer) triRemoveCachedANEBinariesForModelsFromPath:error:]_block_invoke.69
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.527
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.533
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.534
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.544
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.548
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke_2.535
+ __84-[TRIRemoteAssetStoreOperator saveFactorPackToGlobalPath:fromTemporaryPath:factors:]_block_invoke.412
+ __87+[TRIRemoteAssetDecrypter decryptAssetWithURL:destinationFilename:namespaceName:error:]_block_invoke.37
+ __88-[TRIAssetStoreOperator referenceMAAutoAssetWithId:futurePath:currentPath:isFileFactor:]_block_invoke.367
+ __88-[TRIAssetStoreOperator referenceMAAutoAssetWithId:futurePath:currentPath:isFileFactor:]_block_invoke.369
+ __89-[TRIAssetStore _linkDirectoryAssetWithIdentifier:toCurrentPath:futurePath:flockWitness:]_block_invoke.400
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSData_$_TRIFunctions
+ __OBJC_$_CATEGORY_NSData_$_TRIFunctions
+ __OBJC_$_CLASS_METHODS_TRIExternalConfigurationChangeProcessor
+ __OBJC_CLASS_RO_$_TRIExternalConfigurationChangeProcessor
+ __OBJC_METACLASS_RO_$_TRIExternalConfigurationChangeProcessor
+ ___36-[TRIXPCCovariateFetcher storefront]_block_invoke
+ ___36-[TRIXPCCovariateFetcher storefront]_block_invoke_2
+ ___51-[TRIXPCCovariateFetcher adsBucketIDWithNamespace:]_block_invoke
+ ___51-[TRIXPCCovariateFetcher adsBucketIDWithNamespace:]_block_invoke_2
+ __block_literal_global.110
+ __block_literal_global.114
+ __block_literal_global.117
+ __block_literal_global.119
+ __block_literal_global.33
+ __block_literal_global.370
+ __block_literal_global.385
+ __block_literal_global.39
+ __block_literal_global.423
+ __block_literal_global.448
+ __block_literal_global.452
+ __block_literal_global.474
+ __block_literal_global.487
+ __block_literal_global.523
+ __block_literal_global.580
+ __block_literal_global.583
+ __block_literal_global.628
+ __block_literal_global.97
+ _objc_msgSend$_adsBucketId:
+ _objc_msgSend$_persistArchivableObject:forKey:
+ _objc_msgSend$_persistedArchivableObjectForKey:ofClasses:
+ _objc_msgSend$_processConfigChangeWithServerContext:withTaskQueue:
+ _objc_msgSend$_storefront:
+ _objc_msgSend$adsBucketIDWithNamespace:
+ _objc_msgSend$adsBucketIDWithNamespace:completion:
+ _objc_msgSend$adsBucketId
+ _objc_msgSend$decompressedDataUsingAlgorithm:error:
+ _objc_msgSend$persistAdsBucketId:
+ _objc_msgSend$persistStorefront:
+ _objc_msgSend$persistedAdsBucketId
+ _objc_msgSend$persistedStorefront
+ _objc_msgSend$processAdsBucketIdChangeIfNecessaryForBucketId:withServerContext:withTaskQueue:
+ _objc_msgSend$processStorefrontChangeIfNecessaryForStorefront:withServerContext:withTaskQueue:
+ _objc_msgSend$storefront
+ _objc_msgSend$storefront:
+ _objc_msgSend$tri_initWithEncodedString:
+ _objc_msgSend$tri_intersectsEncodedIntegers:
- +[TRIMapsBucketIdChangeProcessor processMapsBucketIdChangeIfNecessaryForBucketId:withServerContext:withTaskQueue:]
- _OBJC_CLASS_$_TRIMapsBucketIdChangeProcessor
- _OBJC_METACLASS_$_TRIMapsBucketIdChangeProcessor
- __101-[TRIRemoteAssetStoreOperator saveAssetWithIdentifier:sourcePath:flockWitness:removeSourceOnFailure:]_block_invoke.383
- __104+[TRIClientFactorPackUtils _enumerateAssetFactorLevelsInFlatBufferStorage:trialAssetBlock:maAssetBlock:]_block_invoke.318
- __104+[TRIClientFactorPackUtils _enumerateAssetFactorLevelsInFlatBufferStorage:trialAssetBlock:maAssetBlock:]_block_invoke.321
- __106-[TRIRemoteAssetPatcher applyPatchWithFilename:toSrcDir:writingToEmptyDestDir:postPatchCompression:error:]_block_invoke.35
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.401
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.406
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.409
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.411
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.419
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.421
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.422
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.432
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.434
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke_2.413
- __111-[TRIFetchTreatmentTask _saveTreatment:experimentRecord:assetURLs:assetMetadata:context:paths:downloadOptions:]_block_invoke.333
- __111-[TRIFetchTreatmentTask _saveTreatment:experimentRecord:assetURLs:assetMetadata:context:paths:downloadOptions:]_block_invoke.340
- __113-[TRIFetchTreatmentTask _downloadAndSaveMAAssets:options:downloadNotificationKey:context:errorResult:fetchError:]_block_invoke.323
- __115-[TRIRemoteAssetExtractor extractArchiveFromFile:withArchiveName:toEmptyDirectory:postExtractionCompression:error:]_block_invoke.29
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.577
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.583
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.590
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.601
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.604
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke_2.584
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke_2.591
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.454
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.471
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.476
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke_2.460
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke_2.473
- __127-[TRIFetchOnDemandFactorsTask _asyncFetchMAAssetsFromFactorPacksWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.617
- __127-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromTreatmentRecordsWithContext:downloadOptions:updatingAggregateProgress:]_block_invoke.492
- __127-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromTreatmentRecordsWithContext:downloadOptions:updatingAggregateProgress:]_block_invoke_2.497
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.605
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.607
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.608
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.613
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke_2.606
- __131-[TRIClientTreatment(TRIUtil) _triRequiredMAAssetsForInstallationWithAssetStore:subscriptionSettings:maProvider:aliasToUnaliasMap:]_block_invoke.313
- __131-[TRIClientTreatment(TRIUtil) _triRequiredMAAssetsForInstallationWithAssetStore:subscriptionSettings:maProvider:aliasToUnaliasMap:]_block_invoke.315
- __133+[TRIClientFactorPackUtils requiredAssetsForInstallationWithFactorPack:assetStore:maProvider:subscriptionSettings:aliasToUnaliasMap:]_block_invoke.365
- __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.567
- __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.568
- __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.572
- __151-[TRIFetchTreatmentTask _fetchAssetsWithArtifactProvider:recordId:experimentRecord:assetIndexes:downloadOptions:context:assetURLs:treatmentFetchError:]_block_invoke.378
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.521
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.522
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.525
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.528
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.538
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke_2.539
- __156-[TRIAssetStoreOperator collectGarbageOlderThanNumScans:deletedAssetSize:ignoreRecentlyCreatedAssets:dryRun:includedCacheDeletableAssetIds:deletedAssetIds:]_block_invoke.367
- __156-[TRIAssetStoreOperator collectGarbageOlderThanNumScans:deletedAssetSize:ignoreRecentlyCreatedAssets:dryRun:includedCacheDeletableAssetIds:deletedAssetIds:]_block_invoke.368
- __158-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromFactorPacksWithContext:assetDiffFetchPlan:requiredAssetIds:downloadOptions:updatingAggregateProgress:]_block_invoke.548
- __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.339
- __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.341
- __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.345
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.419
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.425
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.431
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.438
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.445
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.448
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.453
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke_2.439
- __184+[TRIClientFactorPackUtils unlinkedOnDemandAssetsWithFactorPack:flatbufferFactorLevels:factorPackPath:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:unlinkedMAAssetsOnDisk:]_block_invoke.376
- __184+[TRIClientFactorPackUtils unlinkedOnDemandAssetsWithFactorPack:flatbufferFactorLevels:factorPackPath:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:unlinkedMAAssetsOnDisk:]_block_invoke.379
- __19-[TRIDServer start]_block_invoke.347
- __19-[TRIDServer start]_block_invoke.359
- __19-[TRIDServer start]_block_invoke.362
- __19-[TRIDServer start]_block_invoke.366
- __19-[TRIDServer start]_block_invoke.373
- __34-[TRICancelableMAOperation cancel]_block_invoke.485
- __41+[TRIClientFactorPackUtils uniqueAssets:]_block_invoke.387
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.394
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.409
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.416
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.429
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.464
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.469
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.470
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.404
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.410
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.417
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.430
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.471
- __47-[TRIFetchOnDemandFactorsTask _asPersistedTask]_block_invoke.631
- __47-[TRIFetchOnDemandFactorsTask _asPersistedTask]_block_invoke_2.633
- __52-[TRIXPCCovariateFetcher sendMessageToRemoteObject:]_block_invoke.37
- __53-[TRIMAProvider installedAssetsMatchingFullAssetIds:]_block_invoke.511
- __55-[TRIFetchTreatmentTask runUsingContext:withTaskQueue:]_block_invoke.406
- __55-[TRIFetchTreatmentTask runUsingContext:withTaskQueue:]_block_invoke.412
- __57-[TRIFetchOnDemandFactorsTask _requiredDiskSpaceForPlan:]_block_invoke.475
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.490
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.515
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.517
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.531
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.537
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.541
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.545
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.548
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke_2.533
- __60-[TRIXPCCovariateFetcher setupArchivingServiceXPCConnection]_block_invoke.28
- __61-[TRIFetchOnDemandFactorsTask runUsingContext:withTaskQueue:]_block_invoke.451
- __61-[TRIFetchOnDemandFactorsTask runUsingContext:withTaskQueue:]_block_invoke.472
- __69-[TRIFetchFactorPackSetTask _requiredAssetsForFactorPackSet:context:]_block_invoke.397
- __73-[TRIFetchFactorPackSetTask _saveFactorPackSet:requiredAssetMap:context:]_block_invoke.475
- __73-[TRIFetchOnDemandFactorsTask _updateFactorPacksByMergingAssets:context:]_block_invoke.429
- __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke.429
- __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke_2.430
- __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke_3.434
- __78-[NSFileManager(TRIServer) triRemoveCachedANEBinariesForModelsFromPath:error:]_block_invoke.39
- __78-[NSFileManager(TRIServer) triRemoveCachedANEBinariesForModelsFromPath:error:]_block_invoke.66
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.518
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.524
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.525
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.530
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.535
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke_2.526
- __84-[TRIRemoteAssetStoreOperator saveFactorPackToGlobalPath:fromTemporaryPath:factors:]_block_invoke.403
- __87+[TRIRemoteAssetDecrypter decryptAssetWithURL:destinationFilename:namespaceName:error:]_block_invoke.34
- __88-[TRIAssetStoreOperator referenceMAAutoAssetWithId:futurePath:currentPath:isFileFactor:]_block_invoke.358
- __88-[TRIAssetStoreOperator referenceMAAutoAssetWithId:futurePath:currentPath:isFileFactor:]_block_invoke.360
- __89-[TRIAssetStore _linkDirectoryAssetWithIdentifier:toCurrentPath:futurePath:flockWitness:]_block_invoke.391
- __OBJC_$_CLASS_METHODS_TRIMapsBucketIdChangeProcessor
- __OBJC_CLASS_RO_$_TRIMapsBucketIdChangeProcessor
- __OBJC_METACLASS_RO_$_TRIMapsBucketIdChangeProcessor
- __block_literal_global.104
- __block_literal_global.108
- __block_literal_global.111
- __block_literal_global.113
- __block_literal_global.30
- __block_literal_global.348
- __block_literal_global.36
- __block_literal_global.368
- __block_literal_global.376
- __block_literal_global.414
- __block_literal_global.432
- __block_literal_global.439
- __block_literal_global.456
- __block_literal_global.478
- __block_literal_global.514
- __block_literal_global.560
- __block_literal_global.563
- __block_literal_global.619
- __block_literal_global.91

```
