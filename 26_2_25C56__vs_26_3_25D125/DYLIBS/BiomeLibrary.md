## BiomeLibrary

> `/System/Library/PrivateFrameworks/BiomeLibrary.framework/Versions/A/BiomeLibrary`

```diff

-246.25.0.0.0
-  __TEXT.__text: 0x6e1700
+246.32.0.0.0
+  __TEXT.__text: 0x6e42d8
   __TEXT.__auth_stubs: 0x520
-  __TEXT.__objc_methlist: 0x47514
-  __TEXT.__const: 0x437c
+  __TEXT.__objc_methlist: 0x475dc
+  __TEXT.__const: 0x4380
   __TEXT.__swift5_typeref: 0x154
   __TEXT.__swift5_capture: 0x30
-  __TEXT.__cstring: 0x46ee7
+  __TEXT.__cstring: 0x470a4
   __TEXT.__constg_swiftt: 0x484
   __TEXT.__swift5_fieldmd: 0x1a0
   __TEXT.__swift5_types: 0x68
   __TEXT.__oslogstring: 0x47
   __TEXT.__unwind_info: 0xcaa8
   __TEXT.__eh_frame: 0x90
-  __TEXT.__objc_classname: 0x8124
-  __TEXT.__objc_methname: 0x7e867
+  __TEXT.__objc_classname: 0x8127
+  __TEXT.__objc_methname: 0x7ed89
   __TEXT.__objc_methtype: 0x6669
-  __TEXT.__objc_stubs: 0x348a0
+  __TEXT.__objc_stubs: 0x34a20
   __DATA_CONST.__got: 0x1950
-  __DATA_CONST.__const: 0x1c5b0
+  __DATA_CONST.__const: 0x1c5f8
   __DATA_CONST.__objc_classlist: 0x1fc0
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x104c8
+  __DATA_CONST.__objc_selrefs: 0x10550
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x1888
-  __DATA_CONST.__objc_arraydata: 0x9d50
+  __DATA_CONST.__objc_arraydata: 0x9d88
   __AUTH_CONST.__auth_got: 0x298
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x8d18
-  __AUTH_CONST.__cfstring: 0x44d20
-  __AUTH_CONST.__objc_const: 0x91038
+  __AUTH_CONST.__const: 0x8d78
+  __AUTH_CONST.__cfstring: 0x44e80
+  __AUTH_CONST.__objc_const: 0x911e8
   __AUTH_CONST.__objc_arrayobj: 0x5cd0
   __AUTH_CONST.__objc_intobj: 0x300
   __AUTH.__objc_data: 0x7ff8
   __AUTH.__data: 0x50
-  __DATA.__objc_ivar: 0x72b0
+  __DATA.__objc_ivar: 0x72d4
   __DATA.__data: 0x340
   __DATA.__bss: 0x18
   __DATA_DIRTY.__objc_data: 0xc748

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: A2EB6599-EDEF-3132-9404-8AB6395B9625
-  Functions: 25450
-  Symbols:   55070
+  UUID: B5AB60F6-91D3-3B9A-9320-449712F265AD
+  Functions: 25472
+  Symbols:   55123
   CStrings:  0
 
Symbols:
+ -[BMCommAppsHoldAssistFedStats callStartToHoldEndDuration]
+ -[BMCommAppsHoldAssistFedStats hasCallStartToHoldEndDuration]
+ -[BMCommAppsHoldAssistFedStats initWithProtoVersion:remotePhoneNumber:holdDuration:holdAssistMLClassification:holdAssistRecommendation:holdAssistObservation:remotePhoneNumberCountryCode:callStartToHoldEndDuration:]
+ -[BMCommAppsHoldAssistFedStats setHasCallStartToHoldEndDuration:]
+ -[BMCommAppsHoldAssistFedStats(Deprecation) initWithProtoVersion:remotePhoneNumber:holdDuration:holdAssistMLClassification:holdAssistRecommendation:holdAssistObservation:remotePhoneNumberCountryCode:]
+ -[BMTrustKitTKModelMessages _matchedSignaturesJSONArray]
+ -[BMTrustKitTKModelMessages initWithSignatureId:uafVersion:recordZone:triggeredRules:nemesisErrors:filteringTriggeredRules:filteringNemesisErrors:locale:matchedSignatures:]
+ -[BMTrustKitTKModelMessages matchedSignatures]
+ -[BMUAFAsset initWithAssetName:assetSpecifier:assetVersion:assetLocale:assetSource:isAssetPathValid:assetPath:assetDownloadSizeInBytes:assetUnarchivedSizeInBytes:sourceOSBuild:promotedOSBuild:]
+ -[BMUAFAsset promotedOSBuild]
+ -[BMUAFAsset sourceOSBuild]
+ -[BMUAFAsset(Deprecation) initWithAssetName:assetSpecifier:assetVersion:assetLocale:assetSource:isAssetPathValid:assetPath:assetDownloadSizeInBytes:assetUnarchivedSizeInBytes:]
+ -[BMUAFAssetSet fromFactory]
+ -[BMUAFAssetSet hasFromFactory]
+ -[BMUAFAssetSet initWithAssetSetName:assets:assetType:assetSetId:audienceId:mobileAssetDownloadErrorCodeFrequency:fromPreSoftwareUpdateStaging:expensiveCellularDownloadRequested:fromFactory:]
+ -[BMUAFAssetSet setHasFromFactory:]
+ -[BMUAFAssetSet(Deprecation) initWithAssetSetName:assets:assetType:assetSetId:audienceId:mobileAssetDownloadErrorCodeFrequency:fromPreSoftwareUpdateStaging:expensiveCellularDownloadRequested:]
+ -[BMUAFAssetSetSubscription _alteredAssetSetsJSONArray]
+ -[BMUAFAssetSetSubscription _eliminatedAssetSetsJSONArray]
+ -[BMUAFAssetSetSubscription alteredAssetSets]
+ -[BMUAFAssetSetSubscription eliminatedAssetSets]
+ -[BMUAFAssetSetSubscription initWithSubscriptionName:assetSetIndices:assetSetUsages:usageAliases:alteredAssetSets:eliminatedAssetSets:]
+ -[BMUAFAssetSetSubscription(Deprecation) initWithSubscriptionName:assetSetIndices:assetSetUsages:usageAliases:]
+ OBJC_IVAR_$_BMCommAppsHoldAssistFedStats._callStartToHoldEndDuration
+ OBJC_IVAR_$_BMCommAppsHoldAssistFedStats._hasCallStartToHoldEndDuration
+ OBJC_IVAR_$_BMTrustKitTKModelMessages._matchedSignatures
+ OBJC_IVAR_$_BMUAFAsset._promotedOSBuild
+ OBJC_IVAR_$_BMUAFAsset._sourceOSBuild
+ OBJC_IVAR_$_BMUAFAssetSet._fromFactory
+ OBJC_IVAR_$_BMUAFAssetSet._hasFromFactory
+ OBJC_IVAR_$_BMUAFAssetSetSubscription._alteredAssetSets
+ OBJC_IVAR_$_BMUAFAssetSetSubscription._eliminatedAssetSets
+ _BMCommAppsHoldAssistFedStatsCallStartToHoldEndDurationColumn
+ _BMTrustKitTKModelMessagesMatchedSignaturesColumn
+ _BMUAFAssetPromotedOSBuildColumn
+ _BMUAFAssetSetFromFactoryColumn
+ _BMUAFAssetSetSubscriptionAlteredAssetSetsColumn
+ _BMUAFAssetSetSubscriptionEliminatedAssetSetsColumn
+ _BMUAFAssetSourceOSBuildColumn
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ __OBJC_$_INSTANCE_METHODS_BMUAFAsset(Deprecation)
+ __OBJC_$_INSTANCE_METHODS_BMUAFAssetSet(Deprecation)
+ __OBJC_$_INSTANCE_METHODS_BMUAFAssetSetSubscription(Deprecation)
+ ___36+[BMTrustKitTKModelMessages columns]_block_invoke_5
+ ___36+[BMUAFAssetSetSubscription columns]_block_invoke_4
+ ___36+[BMUAFAssetSetSubscription columns]_block_invoke_5
+ __block_literal_global.100152
+ __block_literal_global.100630
+ __block_literal_global.100774
+ __block_literal_global.101.109976
+ __block_literal_global.101237
+ __block_literal_global.101661
+ __block_literal_global.102576
+ __block_literal_global.103416
+ __block_literal_global.103993
+ __block_literal_global.1040.97117
+ __block_literal_global.104299
+ __block_literal_global.105195
+ __block_literal_global.105423
+ __block_literal_global.106.83266
+ __block_literal_global.106541
+ __block_literal_global.106880
+ __block_literal_global.107257
+ __block_literal_global.107617
+ __block_literal_global.108.95862
+ __block_literal_global.108033
+ __block_literal_global.108578
+ __block_literal_global.108855
+ __block_literal_global.109.109995
+ __block_literal_global.109067
+ __block_literal_global.109383
+ __block_literal_global.109649
+ __block_literal_global.110656
+ __block_literal_global.111255
+ __block_literal_global.111597
+ __block_literal_global.112019
+ __block_literal_global.112348
+ __block_literal_global.112691
+ __block_literal_global.113039
+ __block_literal_global.113301
+ __block_literal_global.113600
+ __block_literal_global.113786
+ __block_literal_global.114250
+ __block_literal_global.115.92718
+ __block_literal_global.119.101725
+ __block_literal_global.119.96061
+ __block_literal_global.120.110037
+ __block_literal_global.124.104595
+ __block_literal_global.141.97623
+ __block_literal_global.142.94063
+ __block_literal_global.143.97624
+ __block_literal_global.144.94064
+ __block_literal_global.156.89773
+ __block_literal_global.159.104549
+ __block_literal_global.170.104786
+ __block_literal_global.174.91164
+ __block_literal_global.175.94774
+ __block_literal_global.177.82176
+ __block_literal_global.179.82177
+ __block_literal_global.18.100288
+ __block_literal_global.181.104763
+ __block_literal_global.183.95429
+ __block_literal_global.185.86618
+ __block_literal_global.189.106790
+ __block_literal_global.204.100304
+ __block_literal_global.204.103197
+ __block_literal_global.206.100305
+ __block_literal_global.21.108845
+ __block_literal_global.21.109370
+ __block_literal_global.21.95108
+ __block_literal_global.216.112369
+ __block_literal_global.218.112371
+ __block_literal_global.222.91329
+ __block_literal_global.223.110650
+ __block_literal_global.226.103608
+ __block_literal_global.228.103609
+ __block_literal_global.23.89438
+ __block_literal_global.230.103610
+ __block_literal_global.235.104078
+ __block_literal_global.24.103429
+ __block_literal_global.24.109636
+ __block_literal_global.24.111244
+ __block_literal_global.24.99477
+ __block_literal_global.240.100568
+ __block_literal_global.240.90071
+ __block_literal_global.244.83398
+ __block_literal_global.265.82287
+ __block_literal_global.267.82288
+ __block_literal_global.269.106911
+ __block_literal_global.27.81709
+ __block_literal_global.27.82905
+ __block_literal_global.289.100653
+ __block_literal_global.29.109819
+ __block_literal_global.29.95100
+ __block_literal_global.291.100654
+ __block_literal_global.292.107635
+ __block_literal_global.293.100655
+ __block_literal_global.296.83768
+ __block_literal_global.297.83950
+ __block_literal_global.30.112289
+ __block_literal_global.30.113587
+ __block_literal_global.30.86235
+ __block_literal_global.30.93948
+ __block_literal_global.307.103119
+ __block_literal_global.312.111744
+ __block_literal_global.313.82721
+ __block_literal_global.318.106944
+ __block_literal_global.33.110450
+ __block_literal_global.33.94425
+ __block_literal_global.343.95814
+ __block_literal_global.344.107703
+ __block_literal_global.35.81699
+ __block_literal_global.35.85171
+ __block_literal_global.353.112828
+ __block_literal_global.353.91315
+ __block_literal_global.356.103099
+ __block_literal_global.358.106983
+ __block_literal_global.36.113282
+ __block_literal_global.36.92974
+ __block_literal_global.360.103102
+ __block_literal_global.360.106984
+ __block_literal_global.366.98069
+ __block_literal_global.368.98070
+ __block_literal_global.38.109353
+ __block_literal_global.38.93940
+ __block_literal_global.39.106855
+ __block_literal_global.39.98855
+ __block_literal_global.394.110014
+ __block_literal_global.406.92063
+ __block_literal_global.41.94415
+ __block_literal_global.42.101636
+ __block_literal_global.42.103019
+ __block_literal_global.424.91448
+ __block_literal_global.424.94538
+ __block_literal_global.426.103086
+ __block_literal_global.426.91449
+ __block_literal_global.428.103088
+ __block_literal_global.428.86641
+ __block_literal_global.428.91450
+ __block_literal_global.430.86642
+ __block_literal_global.436.95887
+ __block_literal_global.44.86221
+ __block_literal_global.45.82757
+ __block_literal_global.45.99261
+ __block_literal_global.454.104677
+ __block_literal_global.454.92080
+ __block_literal_global.454.94047
+ __block_literal_global.46.81688
+ __block_literal_global.467.91436
+ __block_literal_global.47.111288
+ __block_literal_global.48.98380
+ __block_literal_global.49.93929
+ __block_literal_global.50.105465
+ __block_literal_global.50.113567
+ __block_literal_global.507
+ __block_literal_global.516.92869
+ __block_literal_global.52.109822
+ __block_literal_global.53.113828
+ __block_literal_global.54.107584
+ __block_literal_global.56.107585
+ __block_literal_global.57.109054
+ __block_literal_global.57.87288
+ __block_literal_global.57.92250
+ __block_literal_global.59.106589
+ __block_literal_global.596.103073
+ __block_literal_global.61.111266
+ __block_literal_global.62.104505
+ __block_literal_global.63.109788
+ __block_literal_global.630.110007
+ __block_literal_global.634.96016
+ __block_literal_global.636.96017
+ __block_literal_global.64.112020
+ __block_literal_global.65.92242
+ __block_literal_global.65.98363
+ __block_literal_global.66
+ __block_literal_global.68.112021
+ __block_literal_global.69.111280
+ __block_literal_global.69.112389
+ __block_literal_global.70.112022
+ __block_literal_global.71.112390
+ __block_literal_global.719.92279
+ __block_literal_global.72.103212
+ __block_literal_global.721.92280
+ __block_literal_global.725.92281
+ __block_literal_global.733.96080
+ __block_literal_global.738
+ __block_literal_global.74.103213
+ __block_literal_global.740
+ __block_literal_global.741.104992
+ __block_literal_global.742
+ __block_literal_global.744
+ __block_literal_global.746
+ __block_literal_global.75.104712
+ __block_literal_global.762.96316
+ __block_literal_global.77.110675
+ __block_literal_global.77.111313
+ __block_literal_global.78.94503
+ __block_literal_global.79.109925
+ __block_literal_global.79.110676
+ __block_literal_global.80363
+ __block_literal_global.81435
+ __block_literal_global.81725
+ __block_literal_global.82.94504
+ __block_literal_global.82133
+ __block_literal_global.82703
+ __block_literal_global.82921
+ __block_literal_global.83330
+ __block_literal_global.83658
+ __block_literal_global.84088
+ __block_literal_global.84449
+ __block_literal_global.85.86150
+ __block_literal_global.85170
+ __block_literal_global.86.93921
+ __block_literal_global.86202
+ __block_literal_global.86771
+ __block_literal_global.86948
+ __block_literal_global.87287
+ __block_literal_global.87717
+ __block_literal_global.88496
+ __block_literal_global.89457
+ __block_literal_global.895.86482
+ __block_literal_global.897.86484
+ __block_literal_global.89754
+ __block_literal_global.90.109914
+ __block_literal_global.90041
+ __block_literal_global.90907
+ __block_literal_global.91123
+ __block_literal_global.917.86495
+ __block_literal_global.91861
+ __block_literal_global.919.86496
+ __block_literal_global.92.104643
+ __block_literal_global.921.86497
+ __block_literal_global.92674
+ __block_literal_global.93986
+ __block_literal_global.94447
+ __block_literal_global.94655
+ __block_literal_global.95118
+ __block_literal_global.95317
+ __block_literal_global.95638
+ __block_literal_global.96265
+ __block_literal_global.97573
+ __block_literal_global.97787
+ __block_literal_global.98414
+ __block_literal_global.98829
+ __block_literal_global.98963
+ __block_literal_global.99280
+ __block_literal_global.99487
+ __block_literal_global.99766
+ __block_literal_global.99978
+ _objc_msgSend$_alteredAssetSetsJSONArray
+ _objc_msgSend$_eliminatedAssetSetsJSONArray
+ _objc_msgSend$_matchedSignaturesJSONArray
+ _objc_msgSend$alteredAssetSets
+ _objc_msgSend$callStartToHoldEndDuration
+ _objc_msgSend$eliminatedAssetSets
+ _objc_msgSend$fromFactory
+ _objc_msgSend$hasCallStartToHoldEndDuration
+ _objc_msgSend$hasFromFactory
+ _objc_msgSend$initWithAssetName:assetSpecifier:assetVersion:assetLocale:assetSource:isAssetPathValid:assetPath:assetDownloadSizeInBytes:assetUnarchivedSizeInBytes:sourceOSBuild:promotedOSBuild:
+ _objc_msgSend$initWithAssetSetName:assets:assetType:assetSetId:audienceId:mobileAssetDownloadErrorCodeFrequency:fromPreSoftwareUpdateStaging:expensiveCellularDownloadRequested:fromFactory:
+ _objc_msgSend$initWithProtoVersion:remotePhoneNumber:holdDuration:holdAssistMLClassification:holdAssistRecommendation:holdAssistObservation:remotePhoneNumberCountryCode:callStartToHoldEndDuration:
+ _objc_msgSend$initWithSignatureId:uafVersion:recordZone:triggeredRules:nemesisErrors:filteringTriggeredRules:filteringNemesisErrors:locale:matchedSignatures:
+ _objc_msgSend$initWithSubscriptionName:assetSetIndices:assetSetUsages:usageAliases:alteredAssetSets:eliminatedAssetSets:
+ _objc_msgSend$matchedSignatures
+ _objc_msgSend$promotedOSBuild
+ _objc_msgSend$sourceOSBuild
- -[BMCommAppsHoldAssistFedStats initWithProtoVersion:remotePhoneNumber:holdDuration:holdAssistMLClassification:holdAssistRecommendation:holdAssistObservation:remotePhoneNumberCountryCode:]
- -[BMCommAppsHoldAssistFedStats(Deprecation) initWithProtoVersion:remotePhoneNumber:holdDuration:holdAssistMLClassification:holdAssistRecommendation:holdAssistObservation:]
- -[BMTrustKitTKModelMessages initWithSignatureId:uafVersion:recordZone:triggeredRules:nemesisErrors:filteringTriggeredRules:filteringNemesisErrors:locale:]
- -[BMUAFAsset initWithAssetName:assetSpecifier:assetVersion:assetLocale:assetSource:isAssetPathValid:assetPath:assetDownloadSizeInBytes:assetUnarchivedSizeInBytes:]
- -[BMUAFAssetSet initWithAssetSetName:assets:assetType:assetSetId:audienceId:mobileAssetDownloadErrorCodeFrequency:fromPreSoftwareUpdateStaging:expensiveCellularDownloadRequested:]
- -[BMUAFAssetSetSubscription initWithSubscriptionName:assetSetIndices:assetSetUsages:usageAliases:]
- __OBJC_$_INSTANCE_METHODS_BMUAFAsset
- __OBJC_$_INSTANCE_METHODS_BMUAFAssetSet
- __OBJC_$_INSTANCE_METHODS_BMUAFAssetSetSubscription
- __block_literal_global.100143
- __block_literal_global.100621
- __block_literal_global.100765
- __block_literal_global.101.109892
- __block_literal_global.101228
- __block_literal_global.101652
- __block_literal_global.102566
- __block_literal_global.103340
- __block_literal_global.103917
- __block_literal_global.1040.97108
- __block_literal_global.104223
- __block_literal_global.105118
- __block_literal_global.105346
- __block_literal_global.106.83257
- __block_literal_global.106464
- __block_literal_global.106803
- __block_literal_global.107172
- __block_literal_global.107532
- __block_literal_global.107948
- __block_literal_global.108.95853
- __block_literal_global.108493
- __block_literal_global.108770
- __block_literal_global.108982
- __block_literal_global.109.109911
- __block_literal_global.109298
- __block_literal_global.109564
- __block_literal_global.110572
- __block_literal_global.111171
- __block_literal_global.111513
- __block_literal_global.111924
- __block_literal_global.112253
- __block_literal_global.112596
- __block_literal_global.112946
- __block_literal_global.113208
- __block_literal_global.113495
- __block_literal_global.113681
- __block_literal_global.114145
- __block_literal_global.115.92709
- __block_literal_global.119.101716
- __block_literal_global.119.96052
- __block_literal_global.120.109953
- __block_literal_global.124.104519
- __block_literal_global.141.97614
- __block_literal_global.142.94054
- __block_literal_global.143.97615
- __block_literal_global.144.94055
- __block_literal_global.156.89764
- __block_literal_global.159.104473
- __block_literal_global.170.104709
- __block_literal_global.174.91155
- __block_literal_global.175.94765
- __block_literal_global.177.82167
- __block_literal_global.179.82168
- __block_literal_global.18.100279
- __block_literal_global.181.104686
- __block_literal_global.183.95420
- __block_literal_global.185.86609
- __block_literal_global.189.106713
- __block_literal_global.201
- __block_literal_global.204.100295
- __block_literal_global.206.100296
- __block_literal_global.21.108760
- __block_literal_global.21.109285
- __block_literal_global.21.95099
- __block_literal_global.216.112274
- __block_literal_global.218.112276
- __block_literal_global.222.91320
- __block_literal_global.223.110566
- __block_literal_global.226.103532
- __block_literal_global.228.103533
- __block_literal_global.23.89429
- __block_literal_global.230.103534
- __block_literal_global.235.104002
- __block_literal_global.24.103353
- __block_literal_global.24.109551
- __block_literal_global.24.111160
- __block_literal_global.24.99468
- __block_literal_global.240.100559
- __block_literal_global.240.90062
- __block_literal_global.244.83389
- __block_literal_global.265.82278
- __block_literal_global.267.82279
- __block_literal_global.269.106834
- __block_literal_global.27.81700
- __block_literal_global.27.82896
- __block_literal_global.289.100644
- __block_literal_global.29.109735
- __block_literal_global.29.95091
- __block_literal_global.291.100645
- __block_literal_global.292.107550
- __block_literal_global.293.100646
- __block_literal_global.296.83759
- __block_literal_global.297.83941
- __block_literal_global.30.112194
- __block_literal_global.30.113482
- __block_literal_global.30.86226
- __block_literal_global.30.93939
- __block_literal_global.304.103050
- __block_literal_global.312.111660
- __block_literal_global.313.82712
- __block_literal_global.318.106867
- __block_literal_global.33.110366
- __block_literal_global.33.94416
- __block_literal_global.343.95805
- __block_literal_global.344.107618
- __block_literal_global.35.81690
- __block_literal_global.35.85162
- __block_literal_global.353.103027
- __block_literal_global.353.112733
- __block_literal_global.353.91306
- __block_literal_global.355.112734
- __block_literal_global.357
- __block_literal_global.36.113189
- __block_literal_global.36.92965
- __block_literal_global.360.106900
- __block_literal_global.366.98060
- __block_literal_global.368.98061
- __block_literal_global.38.109268
- __block_literal_global.38.93931
- __block_literal_global.39.102957
- __block_literal_global.39.106778
- __block_literal_global.39.98846
- __block_literal_global.394.109930
- __block_literal_global.406.92054
- __block_literal_global.41.94406
- __block_literal_global.42.101627
- __block_literal_global.420.103014
- __block_literal_global.422.103016
- __block_literal_global.424.91439
- __block_literal_global.424.94529
- __block_literal_global.426.91440
- __block_literal_global.428.86632
- __block_literal_global.428.91441
- __block_literal_global.430.86633
- __block_literal_global.436.95878
- __block_literal_global.44.86212
- __block_literal_global.45.82748
- __block_literal_global.45.99252
- __block_literal_global.454.104601
- __block_literal_global.454.92071
- __block_literal_global.454.94038
- __block_literal_global.46.81679
- __block_literal_global.467.91427
- __block_literal_global.47.111204
- __block_literal_global.48.98371
- __block_literal_global.49.93920
- __block_literal_global.492
- __block_literal_global.50.105388
- __block_literal_global.50.113462
- __block_literal_global.516.92860
- __block_literal_global.52.109738
- __block_literal_global.53.113723
- __block_literal_global.54.107499
- __block_literal_global.56.107500
- __block_literal_global.57.108969
- __block_literal_global.57.87279
- __block_literal_global.57.92241
- __block_literal_global.575.103006
- __block_literal_global.58.111925
- __block_literal_global.59.106512
- __block_literal_global.60.111926
- __block_literal_global.61.111182
- __block_literal_global.62.104429
- __block_literal_global.62.111927
- __block_literal_global.63.109704
- __block_literal_global.630.109923
- __block_literal_global.634.96007
- __block_literal_global.636.96008
- __block_literal_global.65.92233
- __block_literal_global.65.98354
- __block_literal_global.69.103136
- __block_literal_global.69.111196
- __block_literal_global.69.112294
- __block_literal_global.697
- __block_literal_global.699
- __block_literal_global.701
- __block_literal_global.71.103137
- __block_literal_global.71.112295
- __block_literal_global.719.92270
- __block_literal_global.721.92271
- __block_literal_global.725.92272
- __block_literal_global.733.96071
- __block_literal_global.741.104915
- __block_literal_global.75.104635
- __block_literal_global.762.96307
- __block_literal_global.77.110591
- __block_literal_global.77.111229
- __block_literal_global.78.94494
- __block_literal_global.79.109841
- __block_literal_global.79.110592
- __block_literal_global.80354
- __block_literal_global.81426
- __block_literal_global.81716
- __block_literal_global.82.94495
- __block_literal_global.82124
- __block_literal_global.82694
- __block_literal_global.82912
- __block_literal_global.83321
- __block_literal_global.83649
- __block_literal_global.84079
- __block_literal_global.84440
- __block_literal_global.85.86141
- __block_literal_global.85161
- __block_literal_global.86.93912
- __block_literal_global.86193
- __block_literal_global.86762
- __block_literal_global.86939
- __block_literal_global.87278
- __block_literal_global.87708
- __block_literal_global.88487
- __block_literal_global.89448
- __block_literal_global.895.86473
- __block_literal_global.897.86475
- __block_literal_global.89745
- __block_literal_global.90.109830
- __block_literal_global.90032
- __block_literal_global.90898
- __block_literal_global.91114
- __block_literal_global.917.86486
- __block_literal_global.91852
- __block_literal_global.919.86487
- __block_literal_global.92.104567
- __block_literal_global.921.86488
- __block_literal_global.92665
- __block_literal_global.93977
- __block_literal_global.94438
- __block_literal_global.94646
- __block_literal_global.95109
- __block_literal_global.95308
- __block_literal_global.95629
- __block_literal_global.96256
- __block_literal_global.97564
- __block_literal_global.97778
- __block_literal_global.98405
- __block_literal_global.98820
- __block_literal_global.98954
- __block_literal_global.99271
- __block_literal_global.99478
- __block_literal_global.99757
- __block_literal_global.99969
- _objc_msgSend$initWithAssetName:assetSpecifier:assetVersion:assetLocale:assetSource:isAssetPathValid:assetPath:assetDownloadSizeInBytes:assetUnarchivedSizeInBytes:
- _objc_msgSend$initWithAssetSetName:assets:assetType:assetSetId:audienceId:mobileAssetDownloadErrorCodeFrequency:fromPreSoftwareUpdateStaging:expensiveCellularDownloadRequested:
- _objc_msgSend$initWithProtoVersion:remotePhoneNumber:holdDuration:holdAssistMLClassification:holdAssistRecommendation:holdAssistObservation:remotePhoneNumberCountryCode:
- _objc_msgSend$initWithSignatureId:uafVersion:recordZone:triggeredRules:nemesisErrors:filteringTriggeredRules:filteringNemesisErrors:locale:
- _objc_msgSend$initWithSubscriptionName:assetSetIndices:assetSetUsages:usageAliases:

```
