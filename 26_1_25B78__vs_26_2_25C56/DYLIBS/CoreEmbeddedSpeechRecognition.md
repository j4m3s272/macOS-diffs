## CoreEmbeddedSpeechRecognition

> `/System/Library/PrivateFrameworks/CoreEmbeddedSpeechRecognition.framework/Versions/A/CoreEmbeddedSpeechRecognition`

```diff

-3505.25.1.0.0
-  __TEXT.__text: 0x19cf18
+3510.3.1.0.0
+  __TEXT.__text: 0x19d538
   __TEXT.__auth_stubs: 0x2bd0
   __TEXT.__objc_methlist: 0x4288
   __TEXT.__const: 0x1e80

   __DATA_CONST.__objc_superrefs: 0x208
   __DATA_CONST.__objc_arraydata: 0x370
   __AUTH_CONST.__auth_got: 0x1600
-  __AUTH_CONST.__auth_ptr: 0x4b0
+  __AUTH_CONST.__auth_ptr: 0x4b8
   __AUTH_CONST.__const: 0x10248
   __AUTH_CONST.__cfstring: 0x44e0
   __AUTH_CONST.__objc_const: 0x8520

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 3CBF44F4-7BA6-3320-9EE4-9D53CD0E2026
+  UUID: 0403C801-5592-3706-8798-970AEB4F0D35
   Functions: 5016
   Symbols:   4624
   CStrings:  0
Symbols:
+ __103-[CoreEmbeddedSpeechRecognizer preheatSpeechRecognitionWithAssetConfig:preheatSource:modelOverrideURL:]_block_invoke.357
+ __120-[CESRSpeechProfileBuilder _setProfileConfigWithLanguage:profileDir:userId:personaId:dataProtectionClass:isInUserVault:]_block_invoke.392
+ __163-[CoreEmbeddedSpeechRecognizer runCorrectedTextEvaluationWithAudioDatas:recordDatas:language:samplingRate:caseSensitive:skipLME:wordSenseAccessListSet:completion:]_block_invoke.430
+ __43-[CoreEmbeddedSpeechRecognizer _connection]_block_invoke.353
+ __48-[CESRSpeechProfileBuilder addCodepathId:error:]_block_invoke.398
+ __49-[CESRSpeechProfileBuilder _flushItemsWithError:]_block_invoke.413
+ __50-[CESRSpeechProfileSiteManager handleNewPersonas:]_block_invoke.334
+ __51+[CoreEmbeddedSpeechRecognizer forceCooldownIfIdle]_block_invoke.377
+ __51-[CESRSpeechProfileBuilder removeCodepathId:error:]_block_invoke.401
+ __52-[CESRSpeechProfileBuilder getCodepathIdsWithError:]_block_invoke.403
+ __54-[CESRSpeechProfileBuilder cancelCategoriesWithError:]_block_invoke.414
+ __55-[CESRSpeechProfileBuilder finishAndSaveProfile:error:]_block_invoke.415
+ __56-[CESRSpeechProfileBuilder getVersionForCategory:error:]_block_invoke.396
+ __58+[CoreEmbeddedSpeechRecognizer cleanupUnusedSubscriptions]_block_invoke.365
+ __58-[CESRSpeechProfileSiteWriter logRequiredProfileInstances]_block_invoke.299
+ __62+[CoreEmbeddedSpeechRecognizer handlePostInstallSubscriptions]_block_invoke.361
+ __62-[CESRSpeechProfileSiteManager handleSiteAvailableForPersona:]_block_invoke.332
+ __65-[CoreEmbeddedSpeechRecognizer removePersonalizedLMForFidesOnly:]_block_invoke.485
+ __68+[CoreEmbeddedSpeechRecognizer compileAllAssetsWithType:completion:]_block_invoke.370
+ __69-[CESRSpeechProfileDispatcher handleDarwinNotificationEventWithName:]_block_invoke.365
+ __69-[CESRSpeechProfileDispatcher handleDarwinNotificationEventWithName:]_block_invoke.368
+ __69-[CESRSpeechProfileDispatcher handleDarwinNotificationEventWithName:]_block_invoke_2.369
+ __69-[CESRSpeechProfileSiteManager _registerTrialExperimentUpdateHandler]_block_invoke.315
+ __70-[CESRSpeechProfileSiteWriter addBookmarksForLocale:toChangeRegistry:]_block_invoke.305
+ __73+[CESRUtilities AFSpeechInfoPackageForEARSpeechRecognitionResultPackage:]_block_invoke.361
+ __74-[CESRSpeechProfileBuilder beginWithCategoriesAndVersions:bundleId:error:]_block_invoke.407
+ __75+[CoreEmbeddedSpeechRecognizer compilePrimaryAssistantAssetWithCompletion:]_block_invoke.376
+ __78-[CoreEmbeddedSpeechRecognizer deleteAllDESRecordsForDictationPersonalization]_block_invoke.459
+ __83-[CESRSpeechProfileSiteWriter _updateRequiredProfileInstancesWithSets:shouldDefer:]_block_invoke.320
+ __86-[CoreEmbeddedSpeechRecognizer preheatSpeechRecognitionWithLanguage:modelOverrideURL:]_block_invoke.355
+ __92-[CoreEmbeddedSpeechRecognizer readProfileAndUserDataWithLanguage:allowOverride:completion:]_block_invoke.436
+ __93-[CoreEmbeddedSpeechRecognizer startSpeechRecognitionWithParameters:didStartHandlerWithInfo:]_block_invoke.395
+ __93-[CoreEmbeddedSpeechRecognizer startSpeechRecognitionWithParameters:didStartHandlerWithInfo:]_block_invoke.396
+ __93-[CoreEmbeddedSpeechRecognizer startSpeechRecognitionWithParameters:didStartHandlerWithInfo:]_block_invoke.403
+ __93-[CoreEmbeddedSpeechRecognizer startSpeechRecognitionWithParameters:didStartHandlerWithInfo:]_block_invoke_2.400
+ __Block_byref_object_copy_.1056
+ __Block_byref_object_copy_.1466
+ __Block_byref_object_copy_.1927
+ __Block_byref_object_copy_.2177
+ __Block_byref_object_copy_.2915
+ __Block_byref_object_copy_.3403
+ __Block_byref_object_copy_.392
+ __Block_byref_object_copy_.4407
+ __Block_byref_object_copy_.460
+ __Block_byref_object_copy_.942
+ __Block_byref_object_dispose_.1057
+ __Block_byref_object_dispose_.1467
+ __Block_byref_object_dispose_.1928
+ __Block_byref_object_dispose_.2178
+ __Block_byref_object_dispose_.2916
+ __Block_byref_object_dispose_.3404
+ __Block_byref_object_dispose_.393
+ __Block_byref_object_dispose_.4408
+ __Block_byref_object_dispose_.461
+ __Block_byref_object_dispose_.943
+ __block_literal_global.1501
+ __block_literal_global.2002
+ __block_literal_global.2160
+ __block_literal_global.2278
+ __block_literal_global.2982
+ __block_literal_global.323
+ __block_literal_global.336
+ __block_literal_global.3440
+ __block_literal_global.346
+ __block_literal_global.348
+ __block_literal_global.351
+ __block_literal_global.356.3399
+ __block_literal_global.362
+ __block_literal_global.365
+ __block_literal_global.367
+ __block_literal_global.369
+ __block_literal_global.372
+ __block_literal_global.3804
+ __block_literal_global.385
+ __block_literal_global.395
+ __block_literal_global.416
+ __block_literal_global.4174
+ __block_literal_global.4445
+ __block_literal_global.458
+ __block_literal_global.461
+ __block_literal_global.484
+ __block_literal_global.487
+ __block_literal_global.491
+ __block_literal_global.739
+ __block_literal_global.750
+ sharedManager.onceToken.2981
+ sharedManager.onceToken.738
+ sharedManager.sharedMyManager.2983
+ sharedManager.sharedMyManager.740
- __103-[CoreEmbeddedSpeechRecognizer preheatSpeechRecognitionWithAssetConfig:preheatSource:modelOverrideURL:]_block_invoke.348
- __120-[CESRSpeechProfileBuilder _setProfileConfigWithLanguage:profileDir:userId:personaId:dataProtectionClass:isInUserVault:]_block_invoke.383
- __163-[CoreEmbeddedSpeechRecognizer runCorrectedTextEvaluationWithAudioDatas:recordDatas:language:samplingRate:caseSensitive:skipLME:wordSenseAccessListSet:completion:]_block_invoke.421
- __43-[CoreEmbeddedSpeechRecognizer _connection]_block_invoke.344
- __48-[CESRSpeechProfileBuilder addCodepathId:error:]_block_invoke.389
- __49-[CESRSpeechProfileBuilder _flushItemsWithError:]_block_invoke.404
- __50-[CESRSpeechProfileSiteManager handleNewPersonas:]_block_invoke.325
- __51+[CoreEmbeddedSpeechRecognizer forceCooldownIfIdle]_block_invoke.368
- __51-[CESRSpeechProfileBuilder removeCodepathId:error:]_block_invoke.392
- __52-[CESRSpeechProfileBuilder getCodepathIdsWithError:]_block_invoke.394
- __54-[CESRSpeechProfileBuilder cancelCategoriesWithError:]_block_invoke.405
- __55-[CESRSpeechProfileBuilder finishAndSaveProfile:error:]_block_invoke.406
- __56-[CESRSpeechProfileBuilder getVersionForCategory:error:]_block_invoke.387
- __58+[CoreEmbeddedSpeechRecognizer cleanupUnusedSubscriptions]_block_invoke.356
- __58-[CESRSpeechProfileSiteWriter logRequiredProfileInstances]_block_invoke.290
- __62+[CoreEmbeddedSpeechRecognizer handlePostInstallSubscriptions]_block_invoke.352
- __62-[CESRSpeechProfileSiteManager handleSiteAvailableForPersona:]_block_invoke.323
- __65-[CoreEmbeddedSpeechRecognizer removePersonalizedLMForFidesOnly:]_block_invoke.476
- __68+[CoreEmbeddedSpeechRecognizer compileAllAssetsWithType:completion:]_block_invoke.361
- __69-[CESRSpeechProfileDispatcher handleDarwinNotificationEventWithName:]_block_invoke.356
- __69-[CESRSpeechProfileDispatcher handleDarwinNotificationEventWithName:]_block_invoke.359
- __69-[CESRSpeechProfileDispatcher handleDarwinNotificationEventWithName:]_block_invoke_2.360
- __69-[CESRSpeechProfileSiteManager _registerTrialExperimentUpdateHandler]_block_invoke.306
- __70-[CESRSpeechProfileSiteWriter addBookmarksForLocale:toChangeRegistry:]_block_invoke.296
- __73+[CESRUtilities AFSpeechInfoPackageForEARSpeechRecognitionResultPackage:]_block_invoke.352
- __74-[CESRSpeechProfileBuilder beginWithCategoriesAndVersions:bundleId:error:]_block_invoke.398
- __75+[CoreEmbeddedSpeechRecognizer compilePrimaryAssistantAssetWithCompletion:]_block_invoke.367
- __78-[CoreEmbeddedSpeechRecognizer deleteAllDESRecordsForDictationPersonalization]_block_invoke.450
- __83-[CESRSpeechProfileSiteWriter _updateRequiredProfileInstancesWithSets:shouldDefer:]_block_invoke.311
- __86-[CoreEmbeddedSpeechRecognizer preheatSpeechRecognitionWithLanguage:modelOverrideURL:]_block_invoke.346
- __92-[CoreEmbeddedSpeechRecognizer readProfileAndUserDataWithLanguage:allowOverride:completion:]_block_invoke.427
- __93-[CoreEmbeddedSpeechRecognizer startSpeechRecognitionWithParameters:didStartHandlerWithInfo:]_block_invoke.386
- __93-[CoreEmbeddedSpeechRecognizer startSpeechRecognitionWithParameters:didStartHandlerWithInfo:]_block_invoke.387
- __93-[CoreEmbeddedSpeechRecognizer startSpeechRecognitionWithParameters:didStartHandlerWithInfo:]_block_invoke.394
- __93-[CoreEmbeddedSpeechRecognizer startSpeechRecognitionWithParameters:didStartHandlerWithInfo:]_block_invoke_2.391
- __Block_byref_object_copy_.1055
- __Block_byref_object_copy_.1467
- __Block_byref_object_copy_.1929
- __Block_byref_object_copy_.2180
- __Block_byref_object_copy_.2919
- __Block_byref_object_copy_.3409
- __Block_byref_object_copy_.389
- __Block_byref_object_copy_.4423
- __Block_byref_object_copy_.457
- __Block_byref_object_copy_.939
- __Block_byref_object_dispose_.1056
- __Block_byref_object_dispose_.1468
- __Block_byref_object_dispose_.1930
- __Block_byref_object_dispose_.2181
- __Block_byref_object_dispose_.2920
- __Block_byref_object_dispose_.3410
- __Block_byref_object_dispose_.390
- __Block_byref_object_dispose_.4424
- __Block_byref_object_dispose_.458
- __Block_byref_object_dispose_.940
- __block_literal_global.1502
- __block_literal_global.2004
- __block_literal_global.2163
- __block_literal_global.2281
- __block_literal_global.2985
- __block_literal_global.305
- __block_literal_global.327
- __block_literal_global.337
- __block_literal_global.339
- __block_literal_global.342
- __block_literal_global.344
- __block_literal_global.3446
- __block_literal_global.347
- __block_literal_global.347.3405
- __block_literal_global.349
- __block_literal_global.360
- __block_literal_global.370
- __block_literal_global.3810
- __block_literal_global.382
- __block_literal_global.386
- __block_literal_global.407
- __block_literal_global.4184
- __block_literal_global.4462
- __block_literal_global.449
- __block_literal_global.452
- __block_literal_global.473
- __block_literal_global.475
- __block_literal_global.478
- __block_literal_global.736
- __block_literal_global.747
- sharedManager.onceToken.2984
- sharedManager.onceToken.735
- sharedManager.sharedMyManager.2986
- sharedManager.sharedMyManager.737

```
