## TrialServer

> `/System/Library/PrivateFrameworks/TrialServer.framework/Versions/A/TrialServer`

```diff

-474.2.0.5.0
+474.2.0.5.2
   __TEXT.__text: 0x177000
   __TEXT.__auth_stubs: 0xdc0
-  __TEXT.__delay_helper: 0x798
+  __TEXT.__delay_helper: 0x89c
   __TEXT.__objc_methlist: 0xbf34
   __TEXT.__const: 0xe70
-  __TEXT.__cstring: 0x15faa
+  __TEXT.__cstring: 0x15fac
   __TEXT.__oslogstring: 0x1d1dc
   __TEXT.__gcc_except_tab: 0x9ad0
   __TEXT.__unwind_info: 0x4528

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: B0649D39-F9A8-3410-B92E-26ADEE803DDC
+  UUID: 2041F93D-D464-3F1A-BD28-6524F28AE2D4
   Functions: 5010
   Symbols:   12861
   CStrings:  0
Symbols:
+ __101-[TRIRemoteAssetStoreOperator saveAssetWithIdentifier:sourcePath:flockWitness:removeSourceOnFailure:]_block_invoke.383
+ __104+[TRIClientFactorPackUtils _enumerateAssetFactorLevelsInFlatBufferStorage:trialAssetBlock:maAssetBlock:]_block_invoke.318
+ __104+[TRIClientFactorPackUtils _enumerateAssetFactorLevelsInFlatBufferStorage:trialAssetBlock:maAssetBlock:]_block_invoke.321
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.401
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.406
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.409
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.411
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.419
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.421
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.422
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.432
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.434
+ __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke_2.413
+ __111-[TRIFetchTreatmentTask _saveTreatment:experimentRecord:assetURLs:assetMetadata:context:paths:downloadOptions:]_block_invoke.333
+ __111-[TRIFetchTreatmentTask _saveTreatment:experimentRecord:assetURLs:assetMetadata:context:paths:downloadOptions:]_block_invoke.340
+ __113-[TRIFetchTreatmentTask _downloadAndSaveMAAssets:options:downloadNotificationKey:context:errorResult:fetchError:]_block_invoke.323
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.577
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.583
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.590
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.601
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.604
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke_2.584
+ __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke_2.591
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.454
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.471
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.476
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke_2.460
+ __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke_2.473
+ __127-[TRIFetchOnDemandFactorsTask _asyncFetchMAAssetsFromFactorPacksWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.617
+ __127-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromTreatmentRecordsWithContext:downloadOptions:updatingAggregateProgress:]_block_invoke.492
+ __127-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromTreatmentRecordsWithContext:downloadOptions:updatingAggregateProgress:]_block_invoke_2.497
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.605
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.607
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.608
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.613
+ __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke_2.606
+ __131-[TRIClientTreatment(TRIUtil) _triRequiredMAAssetsForInstallationWithAssetStore:subscriptionSettings:maProvider:aliasToUnaliasMap:]_block_invoke.313
+ __131-[TRIClientTreatment(TRIUtil) _triRequiredMAAssetsForInstallationWithAssetStore:subscriptionSettings:maProvider:aliasToUnaliasMap:]_block_invoke.315
+ __133+[TRIClientFactorPackUtils requiredAssetsForInstallationWithFactorPack:assetStore:maProvider:subscriptionSettings:aliasToUnaliasMap:]_block_invoke.365
+ __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.567
+ __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.568
+ __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.572
+ __151-[TRIFetchTreatmentTask _fetchAssetsWithArtifactProvider:recordId:experimentRecord:assetIndexes:downloadOptions:context:assetURLs:treatmentFetchError:]_block_invoke.378
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.521
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.522
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.525
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.528
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.538
+ __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke_2.539
+ __156-[TRIAssetStoreOperator collectGarbageOlderThanNumScans:deletedAssetSize:ignoreRecentlyCreatedAssets:dryRun:includedCacheDeletableAssetIds:deletedAssetIds:]_block_invoke.367
+ __156-[TRIAssetStoreOperator collectGarbageOlderThanNumScans:deletedAssetSize:ignoreRecentlyCreatedAssets:dryRun:includedCacheDeletableAssetIds:deletedAssetIds:]_block_invoke.368
+ __158-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromFactorPacksWithContext:assetDiffFetchPlan:requiredAssetIds:downloadOptions:updatingAggregateProgress:]_block_invoke.548
+ __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.339
+ __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.341
+ __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.345
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.419
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.425
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.431
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.438
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.445
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.448
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.453
+ __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke_2.439
+ __184+[TRIClientFactorPackUtils unlinkedOnDemandAssetsWithFactorPack:flatbufferFactorLevels:factorPackPath:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:unlinkedMAAssetsOnDisk:]_block_invoke.376
+ __184+[TRIClientFactorPackUtils unlinkedOnDemandAssetsWithFactorPack:flatbufferFactorLevels:factorPackPath:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:unlinkedMAAssetsOnDisk:]_block_invoke.379
+ __19-[TRIDServer start]_block_invoke.347
+ __19-[TRIDServer start]_block_invoke.359
+ __19-[TRIDServer start]_block_invoke.362
+ __19-[TRIDServer start]_block_invoke.366
+ __19-[TRIDServer start]_block_invoke.373
+ __34-[TRICancelableMAOperation cancel]_block_invoke.485
+ __41+[TRIClientFactorPackUtils uniqueAssets:]_block_invoke.387
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.394
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.409
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.425
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.440
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.475
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.480
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.481
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.404
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.410
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.426
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.441
+ __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.482
+ __47-[TRIFetchOnDemandFactorsTask _asPersistedTask]_block_invoke.631
+ __47-[TRIFetchOnDemandFactorsTask _asPersistedTask]_block_invoke_2.633
+ __53-[TRIMAProvider installedAssetsMatchingFullAssetIds:]_block_invoke.511
+ __55-[TRIFetchTreatmentTask runUsingContext:withTaskQueue:]_block_invoke.406
+ __55-[TRIFetchTreatmentTask runUsingContext:withTaskQueue:]_block_invoke.412
+ __57-[TRIFetchOnDemandFactorsTask _requiredDiskSpaceForPlan:]_block_invoke.475
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.490
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.515
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.517
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.531
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.537
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.541
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.545
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.548
+ __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke_2.533
+ __61-[TRIFetchOnDemandFactorsTask runUsingContext:withTaskQueue:]_block_invoke.451
+ __61-[TRIFetchOnDemandFactorsTask runUsingContext:withTaskQueue:]_block_invoke.472
+ __69-[TRIFetchFactorPackSetTask _requiredAssetsForFactorPackSet:context:]_block_invoke.397
+ __73-[TRIFetchFactorPackSetTask _saveFactorPackSet:requiredAssetMap:context:]_block_invoke.475
+ __73-[TRIFetchOnDemandFactorsTask _updateFactorPacksByMergingAssets:context:]_block_invoke.429
+ __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke.429
+ __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke_2.430
+ __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke_3.434
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.518
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.524
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.525
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.530
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.535
+ __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke_2.526
+ __84-[TRIRemoteAssetStoreOperator saveFactorPackToGlobalPath:fromTemporaryPath:factors:]_block_invoke.403
+ __88-[TRIAssetStoreOperator referenceMAAutoAssetWithId:futurePath:currentPath:isFileFactor:]_block_invoke.358
+ __88-[TRIAssetStoreOperator referenceMAAutoAssetWithId:futurePath:currentPath:isFileFactor:]_block_invoke.360
+ __89-[TRIAssetStore _linkDirectoryAssetWithIdentifier:toCurrentPath:futurePath:flockWitness:]_block_invoke.391
+ __block_literal_global.348
+ __block_literal_global.368
+ __block_literal_global.376
+ __block_literal_global.414
+ __block_literal_global.439
+ __block_literal_global.443
+ __block_literal_global.456
+ __block_literal_global.478
+ __block_literal_global.514
+ __block_literal_global.571
+ __block_literal_global.574
+ __block_literal_global.619
- __101-[TRIRemoteAssetStoreOperator saveAssetWithIdentifier:sourcePath:flockWitness:removeSourceOnFailure:]_block_invoke.392
- __104+[TRIClientFactorPackUtils _enumerateAssetFactorLevelsInFlatBufferStorage:trialAssetBlock:maAssetBlock:]_block_invoke.327
- __104+[TRIClientFactorPackUtils _enumerateAssetFactorLevelsInFlatBufferStorage:trialAssetBlock:maAssetBlock:]_block_invoke.330
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.410
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.418
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.420
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.428
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.430
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.431
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.433
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.441
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke.443
- __109-[TRIFBFactorPackStorage _writeFactorPack:futurePath:forFactorNames:aliasToUnaliasMap:assetStore:tempDirRef:]_block_invoke_2.422
- __111-[TRIFetchTreatmentTask _saveTreatment:experimentRecord:assetURLs:assetMetadata:context:paths:downloadOptions:]_block_invoke.342
- __111-[TRIFetchTreatmentTask _saveTreatment:experimentRecord:assetURLs:assetMetadata:context:paths:downloadOptions:]_block_invoke.349
- __113-[TRIFetchTreatmentTask _downloadAndSaveMAAssets:options:downloadNotificationKey:context:errorResult:fetchError:]_block_invoke.332
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.586
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.592
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.599
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.610
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke.613
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke_2.593
- __118-[TRIFetchOnDemandFactorsTask _fetchDiffsFromAssetDiffRecordsWithContext:plan:aggregateProgress:downloadSize:options:]_block_invoke_2.600
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.472
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.480
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke.485
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke_2.469
- __126-[TRISQLiteMADatabase lockContentSync:forAssetSelector:withUsagePolicy:withTimeout:lockedAssetSelector:newerInProgress:error:]_block_invoke_2.482
- __127-[TRIFetchOnDemandFactorsTask _asyncFetchMAAssetsFromFactorPacksWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.626
- __127-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromTreatmentRecordsWithContext:downloadOptions:updatingAggregateProgress:]_block_invoke.519
- __127-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromTreatmentRecordsWithContext:downloadOptions:updatingAggregateProgress:]_block_invoke_2.515
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.614
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.616
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.617
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke.622
- __128-[TRIFetchOnDemandFactorsTask _asyncFetchCKAssetsFromAssetRecordsWithContext:plan:aggregateProgress:downloadSize:options:group:]_block_invoke_2.615
- __131-[TRIClientTreatment(TRIUtil) _triRequiredMAAssetsForInstallationWithAssetStore:subscriptionSettings:maProvider:aliasToUnaliasMap:]_block_invoke.322
- __131-[TRIClientTreatment(TRIUtil) _triRequiredMAAssetsForInstallationWithAssetStore:subscriptionSettings:maProvider:aliasToUnaliasMap:]_block_invoke.324
- __133+[TRIClientFactorPackUtils requiredAssetsForInstallationWithFactorPack:assetStore:maProvider:subscriptionSettings:aliasToUnaliasMap:]_block_invoke.374
- __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.576
- __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.577
- __138-[TRIFetchOnDemandFactorsTask _asyncFetchAssetsFromTreatmentRecordsWithContext:plan:aggregateProgress:downloadSize:downloadOptions:group:]_block_invoke.581
- __151-[TRIFetchTreatmentTask _fetchAssetsWithArtifactProvider:recordId:experimentRecord:assetIndexes:downloadOptions:context:assetURLs:treatmentFetchError:]_block_invoke.387
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.530
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.531
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.537
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.543
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke.547
- __154-[TRIFetchOnDemandFactorsTask _planForFetchingAssetDiffsWithContext:downloadOptions:updatingAggregateProgress:nonDiffableAssetIds:unlinkedMAAssetsOnDisk:]_block_invoke_2.548
- __156-[TRIAssetStoreOperator collectGarbageOlderThanNumScans:deletedAssetSize:ignoreRecentlyCreatedAssets:dryRun:includedCacheDeletableAssetIds:deletedAssetIds:]_block_invoke.376
- __156-[TRIAssetStoreOperator collectGarbageOlderThanNumScans:deletedAssetSize:ignoreRecentlyCreatedAssets:dryRun:includedCacheDeletableAssetIds:deletedAssetIds:]_block_invoke.377
- __158-[TRIFetchOnDemandFactorsTask _planForFetchingAssetsFromFactorPacksWithContext:assetDiffFetchPlan:requiredAssetIds:downloadOptions:updatingAggregateProgress:]_block_invoke.557
- __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.348
- __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.354
- __164+[TRIClientFactorPackUtils enumerateMetadataForAssetsInFactorPack:flatbufferFactorLevels:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:ckBlock:maBlock:]_block_invoke.359
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.428
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.434
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.440
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.447
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.454
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.457
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke.462
- __165-[TRIFetchFactorPackSetTask _downloadAndSaveCKAssetsWithMetadata:artifactProvider:options:downloadNotificationKey:context:assetsDownloadSize:errorResult:fetchError:]_block_invoke_2.448
- __184+[TRIClientFactorPackUtils unlinkedOnDemandAssetsWithFactorPack:flatbufferFactorLevels:factorPackPath:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:unlinkedMAAssetsOnDisk:]_block_invoke.385
- __184+[TRIClientFactorPackUtils unlinkedOnDemandAssetsWithFactorPack:flatbufferFactorLevels:factorPackPath:assetStore:maProvider:aliasToUnaliasMap:subscribedFactors:unlinkedMAAssetsOnDisk:]_block_invoke.388
- __19-[TRIDServer start]_block_invoke.356
- __19-[TRIDServer start]_block_invoke.368
- __19-[TRIDServer start]_block_invoke.371
- __19-[TRIDServer start]_block_invoke.375
- __19-[TRIDServer start]_block_invoke.382
- __34-[TRICancelableMAOperation cancel]_block_invoke.494
- __41+[TRIClientFactorPackUtils uniqueAssets:]_block_invoke.396
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.412
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.418
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.434
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.449
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.484
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.489
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke.490
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.413
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.419
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.435
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.450
- __44-[TRIDServer _registerXpcStreamEventHandler]_block_invoke_2.491
- __47-[TRIFetchOnDemandFactorsTask _asPersistedTask]_block_invoke.640
- __47-[TRIFetchOnDemandFactorsTask _asPersistedTask]_block_invoke_2.642
- __53-[TRIMAProvider installedAssetsMatchingFullAssetIds:]_block_invoke.520
- __55-[TRIFetchTreatmentTask runUsingContext:withTaskQueue:]_block_invoke.415
- __55-[TRIFetchTreatmentTask runUsingContext:withTaskQueue:]_block_invoke.421
- __57-[TRIFetchOnDemandFactorsTask _requiredDiskSpaceForPlan:]_block_invoke.484
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.499
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.524
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.526
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.540
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.546
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.550
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.554
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke.557
- __59-[TRIFetchFactorPackSetTask runUsingContext:withTaskQueue:]_block_invoke_2.542
- __61-[TRIFetchOnDemandFactorsTask runUsingContext:withTaskQueue:]_block_invoke.469
- __61-[TRIFetchOnDemandFactorsTask runUsingContext:withTaskQueue:]_block_invoke.481
- __69-[TRIFetchFactorPackSetTask _requiredAssetsForFactorPackSet:context:]_block_invoke.406
- __73-[TRIFetchFactorPackSetTask _saveFactorPackSet:requiredAssetMap:context:]_block_invoke.484
- __73-[TRIFetchOnDemandFactorsTask _updateFactorPacksByMergingAssets:context:]_block_invoke.438
- __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke.438
- __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke_2.439
- __74-[TRISQLiteMADatabase eliminatePromotedNeverLockedForSelector:completion:]_block_invoke_3.443
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.527
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.533
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.534
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.544
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke.548
- __79-[TRIMAProvider downloadAssets:attribution:aggregateProgress:group:completion:]_block_invoke_2.535
- __84-[TRIRemoteAssetStoreOperator saveFactorPackToGlobalPath:fromTemporaryPath:factors:]_block_invoke.412
- __88-[TRIAssetStoreOperator referenceMAAutoAssetWithId:futurePath:currentPath:isFileFactor:]_block_invoke.367
- __88-[TRIAssetStoreOperator referenceMAAutoAssetWithId:futurePath:currentPath:isFileFactor:]_block_invoke.369
- __89-[TRIAssetStore _linkDirectoryAssetWithIdentifier:toCurrentPath:futurePath:flockWitness:]_block_invoke.400
- __block_literal_global.370
- __block_literal_global.385
- __block_literal_global.423
- __block_literal_global.448
- __block_literal_global.452
- __block_literal_global.474
- __block_literal_global.487
- __block_literal_global.523
- __block_literal_global.580
- __block_literal_global.583
- __block_literal_global.628

```
