## AssistantServices

> `/System/Library/PrivateFrameworks/AssistantServices.framework/Versions/A/AssistantServices`

```diff

-3500.120.4.0.0
-  __TEXT.__text: 0x1bf124
+3505.26.1.14.1
+  __TEXT.__text: 0x1c0620
   __TEXT.__auth_stubs: 0x1280
-  __TEXT.__objc_methlist: 0x1da54
+  __TEXT.__objc_methlist: 0x1db14
   __TEXT.__const: 0x480
   __TEXT.__dlopen_cstrs: 0x36d
-  __TEXT.__gcc_except_tab: 0x2934
-  __TEXT.__cstring: 0x3b8b2
-  __TEXT.__oslogstring: 0x10919
+  __TEXT.__gcc_except_tab: 0x293c
+  __TEXT.__cstring: 0x3bb3f
+  __TEXT.__oslogstring: 0x10f1e
   __TEXT.__ustring: 0x2ac
-  __TEXT.__unwind_info: 0x78c8
-  __TEXT.__objc_classname: 0x4f21
-  __TEXT.__objc_methname: 0x3a485
-  __TEXT.__objc_methtype: 0xa96c
-  __TEXT.__objc_stubs: 0x234c0
-  __DATA_CONST.__got: 0x15f0
+  __TEXT.__unwind_info: 0x78f8
+  __TEXT.__objc_classname: 0x4f27
+  __TEXT.__objc_methname: 0x3a725
+  __TEXT.__objc_methtype: 0xa983
+  __TEXT.__objc_stubs: 0x23540
+  __DATA_CONST.__got: 0x15f8
   __DATA_CONST.__const: 0x3ed8
   __DATA_CONST.__objc_classlist: 0xde0
   __DATA_CONST.__objc_catlist: 0x2a0
   __DATA_CONST.__objc_protolist: 0x550
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xbf20
+  __DATA_CONST.__objc_selrefs: 0xbf90
   __DATA_CONST.__objc_protorefs: 0x150
   __DATA_CONST.__objc_superrefs: 0xdf8
   __DATA_CONST.__objc_arraydata: 0x20d8
   __AUTH_CONST.__auth_got: 0x950
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x81c0
-  __AUTH_CONST.__cfstring: 0x26860
-  __AUTH_CONST.__objc_const: 0x335c0
+  __AUTH_CONST.__const: 0x81e0
+  __AUTH_CONST.__cfstring: 0x26900
+  __AUTH_CONST.__objc_const: 0x33678
   __AUTH_CONST.__objc_intobj: 0x2310
   __AUTH_CONST.__objc_dictobj: 0xbb8
   __AUTH_CONST.__objc_arrayobj: 0x5a0
   __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH.__objc_data: 0x7b98
   __AUTH.__data: 0x108
-  __DATA.__objc_ivar: 0x2538
+  __DATA.__objc_ivar: 0x2548
   __DATA.__data: 0x4100
   __DATA.__bss: 0xe58
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0xf28
   __DATA_DIRTY.__data: 0x20
   __DATA_DIRTY.__common: 0xf0
-  __DATA_DIRTY.__bss: 0x1e1
+  __DATA_DIRTY.__bss: 0x1e0
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: C0E25E3C-81AE-37A4-BAAD-B2CC7887199C
-  Functions: 11621
-  Symbols:   26206
+  UUID: 856EF23E-DA6E-324D-A616-1CBBCB4D41CA
+  Functions: 11641
+  Symbols:   26235
   CStrings:  0
 
Symbols:
+ +[AFFamilyCircleStatusManager currentAccountType]
+ +[AFFamilyCircleStatusManager prewarm]
+ +[AFFamilyCircleStatusManager shouldApplyRestrictions]
+ +[AFFeatureFlags(SWEFeatureFlags) isInterruptibleUserSessionEnabled]
+ -[AFConnection _emitServerExecutionValuesReportedMessage:requestUUID:]
+ -[AFFamilyCircleStatusManager _fetchChildAccountStatusWithCompletion:]
+ -[AFFamilyCircleStatusManager currentAccountType]
+ -[AFFamilyCircleStatusManager fetchChildAccountStatusWithCompletion:]
+ -[AFFamilyCircleStatusManager setCurrentAccountType:]
+ -[AFMultiUserConnection getLoggableMultiUserSharedUserIdForSharedUserID:completion:]
+ -[AFPreferences deviceHasAtvInHome]
+ -[AFPreferences getOverrideSiriSharedUserIdForClassicMuxEventLogging]
+ -[AFPreferences setOverrideSiriSharedUserIdForClassicMuxEventLogging:]
+ -[AFSiriWorkoutVoiceFeedback description]
+ -[AFSiriWorkoutVoiceFeedback feedbackIntensity]
+ -[AFSiriWorkoutVoiceFeedback initWithVoiceFeedbackIdentifier:text:voiceName:voiceLanguage:intensity:]
+ -[AFSiriWorkoutVoiceFeedback voiceLanguage]
+ -[AFSiriWorkoutVoiceFeedback voiceName]
+ AFLocaleIdentifierSupportsSAE.supportedLocales
+ BiomeLibraryLibraryCore.45608
+ BiomeLibraryLibraryCore.frameworkLibrary.27019
+ BiomeLibraryLibraryCore.frameworkLibrary.45611
+ BluetoothManagerLibrary.45729
+ GCC_except_table10028
+ GCC_except_table10030
+ GCC_except_table10033
+ GCC_except_table10042
+ GCC_except_table10068
+ GCC_except_table10083
+ GCC_except_table10276
+ GCC_except_table10337
+ GCC_except_table10341
+ GCC_except_table10346
+ GCC_except_table10352
+ GCC_except_table10359
+ GCC_except_table1042
+ GCC_except_table10602
+ GCC_except_table10770
+ GCC_except_table10783
+ GCC_except_table10963
+ GCC_except_table11082
+ GCC_except_table1109
+ GCC_except_table11095
+ GCC_except_table11130
+ GCC_except_table1119
+ GCC_except_table11388
+ GCC_except_table11538
+ GCC_except_table11557
+ GCC_except_table11560
+ GCC_except_table11562
+ GCC_except_table1260
+ GCC_except_table1262
+ GCC_except_table1451
+ GCC_except_table1488
+ GCC_except_table1500
+ GCC_except_table1517
+ GCC_except_table1521
+ GCC_except_table1603
+ GCC_except_table1609
+ GCC_except_table1612
+ GCC_except_table1677
+ GCC_except_table1744
+ GCC_except_table1766
+ GCC_except_table1772
+ GCC_except_table2016
+ GCC_except_table2060
+ GCC_except_table2228
+ GCC_except_table2283
+ GCC_except_table2293
+ GCC_except_table2351
+ GCC_except_table2718
+ GCC_except_table2725
+ GCC_except_table2729
+ GCC_except_table2731
+ GCC_except_table2766
+ GCC_except_table2768
+ GCC_except_table2774
+ GCC_except_table2780
+ GCC_except_table2784
+ GCC_except_table2791
+ GCC_except_table2793
+ GCC_except_table2800
+ GCC_except_table2802
+ GCC_except_table2806
+ GCC_except_table2821
+ GCC_except_table2843
+ GCC_except_table2845
+ GCC_except_table2847
+ GCC_except_table2849
+ GCC_except_table2851
+ GCC_except_table2853
+ GCC_except_table2896
+ GCC_except_table2921
+ GCC_except_table2976
+ GCC_except_table3006
+ GCC_except_table3282
+ GCC_except_table3338
+ GCC_except_table3460
+ GCC_except_table3473
+ GCC_except_table3474
+ GCC_except_table3486
+ GCC_except_table3493
+ GCC_except_table3497
+ GCC_except_table3503
+ GCC_except_table3591
+ GCC_except_table3593
+ GCC_except_table3610
+ GCC_except_table3616
+ GCC_except_table3658
+ GCC_except_table3670
+ GCC_except_table3740
+ GCC_except_table3849
+ GCC_except_table3856
+ GCC_except_table3871
+ GCC_except_table3910
+ GCC_except_table3998
+ GCC_except_table4052
+ GCC_except_table4465
+ GCC_except_table4466
+ GCC_except_table4757
+ GCC_except_table4831
+ GCC_except_table4896
+ GCC_except_table4906
+ GCC_except_table4917
+ GCC_except_table4932
+ GCC_except_table5057
+ GCC_except_table519
+ GCC_except_table538
+ GCC_except_table5414
+ GCC_except_table5417
+ GCC_except_table5477
+ GCC_except_table5481
+ GCC_except_table5495
+ GCC_except_table5542
+ GCC_except_table5548
+ GCC_except_table5554
+ GCC_except_table5651
+ GCC_except_table5655
+ GCC_except_table5793
+ GCC_except_table5892
+ GCC_except_table5913
+ GCC_except_table5915
+ GCC_except_table5979
+ GCC_except_table5981
+ GCC_except_table5983
+ GCC_except_table5999
+ GCC_except_table6005
+ GCC_except_table6128
+ GCC_except_table6135
+ GCC_except_table6490
+ GCC_except_table6505
+ GCC_except_table6512
+ GCC_except_table6528
+ GCC_except_table6633
+ GCC_except_table6671
+ GCC_except_table6703
+ GCC_except_table6773
+ GCC_except_table723
+ GCC_except_table7249
+ GCC_except_table7252
+ GCC_except_table7255
+ GCC_except_table7258
+ GCC_except_table726
+ GCC_except_table7261
+ GCC_except_table733
+ GCC_except_table7468
+ GCC_except_table7473
+ GCC_except_table7485
+ GCC_except_table7722
+ GCC_except_table7830
+ GCC_except_table7862
+ GCC_except_table8051
+ GCC_except_table8056
+ GCC_except_table8120
+ GCC_except_table8228
+ GCC_except_table852
+ GCC_except_table8652
+ GCC_except_table8703
+ GCC_except_table8747
+ GCC_except_table8844
+ GCC_except_table8849
+ GCC_except_table8850
+ GCC_except_table8854
+ GCC_except_table9097
+ GCC_except_table9169
+ GCC_except_table9175
+ GCC_except_table9212
+ GCC_except_table9215
+ GCC_except_table9293
+ GCC_except_table9321
+ GCC_except_table9393
+ GCC_except_table9396
+ GCC_except_table9400
+ GCC_except_table9507
+ GCC_except_table9511
+ GCC_except_table9515
+ GCC_except_table9548
+ GCC_except_table9595
+ IntentsLibrary.15043
+ IntentsLibraryCore.frameworkLibrary.15055
+ IntentsLibraryCore.frameworkLibrary.31075
+ LSApplicationProxyFunction.34506
+ LSApplicationProxyFunction.46275
+ LaunchServicesLibrary.frameworkLibrary.46270
+ OBJC_IVAR_$_AFBridgeConnectionListener._listenerResumed
+ OBJC_IVAR_$_AFFamilyCircleStatusManager._currentAccountType
+ OBJC_IVAR_$_AFSiriWorkoutVoiceFeedback._feedbackIntensity
+ OBJC_IVAR_$_AFSiriWorkoutVoiceFeedback._voiceLanguage
+ OBJC_IVAR_$_AFSiriWorkoutVoiceFeedback._voiceName
+ SoftBiomeLibrary.45594
+ _AFIsNLRouterAssetAvailableFromUodStatus
+ _OBJC_CLASS_$_ORCHSchemaORCHServerExecutionValuesReported
+ __27-[AFConnection _connection]_block_invoke.249
+ __27-[AFConnection _connection]_block_invoke_2.250
+ __38-[AFConnection _startRequestWithInfo:]_block_invoke.381
+ __38-[AFConnection _startRequestWithInfo:]_block_invoke.382
+ __38-[AFConnection _startRequestWithInfo:]_block_invoke.391
+ __50-[AFConnection startAcousticIDRequestWithOptions:]_block_invoke.414
+ __50-[AFConnection startAcousticIDRequestWithOptions:]_block_invoke_2.415
+ __51-[AFConnection boostedPreheatWithStyle:completion:]_block_invoke.321
+ __58-[AFConnection acquireAudioSessionWithContext:completion:]_block_invoke.359
+ __59-[AFConnection getCachedObjectsWithIdentifiers:completion:]_block_invoke.423
+ __62-[AFConnection forceAudioSessionActiveWithContext:completion:]_block_invoke.336
+ __62-[AFConnection forceAudioSessionActiveWithContext:completion:]_block_invoke.343
+ __62-[AFConnection forceAudioSessionActiveWithContext:completion:]_block_invoke.351
+ __64-[AFConnection forceAudioSessionInactiveWithOptions:completion:]_block_invoke.364
+ __64-[AFConnectionClientServiceDelegate requestHandleCommand:reply:]_block_invoke.833
+ __80-[AFConnection startSpeechPronunciationRequestWithOptions:pronunciationContext:]_block_invoke.412
+ __80-[AFConnection startSpeechPronunciationRequestWithOptions:pronunciationContext:]_block_invoke_2.413
+ __84-[AFConnection startRecordingAndGetContinueBlockForPendingSpeechRequestWithOptions:]_block_invoke.408
+ __84-[AFConnection startRecordingAndGetContinueBlockForPendingSpeechRequestWithOptions:]_block_invoke.409
+ __84-[AFConnection startRecordingAndGetContinueBlockForPendingSpeechRequestWithOptions:]_block_invoke_2.405
+ __89-[AFPreferences getAnnounceNotificationsTemporarilyDisabledStatusForPlatform:completion:]_block_invoke.1234
+ __89-[AFPreferences getAnnounceNotificationsTemporarilyDisabledStatusForPlatform:completion:]_block_invoke.1237
+ __90-[AFConnection _dispatchCommand:isInterstitial:interstitialPhase:interstitialDelay:reply:]_block_invoke.122
+ __90-[AFConnection _dispatchCommand:isInterstitial:interstitialPhase:interstitialDelay:reply:]_block_invoke.128
+ __90-[AFConnection forceAudioSessionActiveWithOptions:reason:speechRequestOptions:completion:]_block_invoke.328
+ __BiomeLibraryLibraryCore_block_invoke.27020
+ __BiomeLibraryLibraryCore_block_invoke.45612
+ __Block_byref_object_copy_.10082
+ __Block_byref_object_copy_.10508
+ __Block_byref_object_copy_.10692
+ __Block_byref_object_copy_.11333
+ __Block_byref_object_copy_.11904
+ __Block_byref_object_copy_.13176
+ __Block_byref_object_copy_.13428
+ __Block_byref_object_copy_.16452
+ __Block_byref_object_copy_.17015
+ __Block_byref_object_copy_.17510
+ __Block_byref_object_copy_.19586
+ __Block_byref_object_copy_.19806
+ __Block_byref_object_copy_.20301
+ __Block_byref_object_copy_.21417
+ __Block_byref_object_copy_.22350
+ __Block_byref_object_copy_.23016
+ __Block_byref_object_copy_.23402
+ __Block_byref_object_copy_.24018
+ __Block_byref_object_copy_.26150
+ __Block_byref_object_copy_.28982
+ __Block_byref_object_copy_.30655
+ __Block_byref_object_copy_.34917
+ __Block_byref_object_copy_.35368
+ __Block_byref_object_copy_.37560
+ __Block_byref_object_copy_.38761
+ __Block_byref_object_copy_.41897
+ __Block_byref_object_copy_.46347
+ __Block_byref_object_copy_.47624
+ __Block_byref_object_copy_.48365
+ __Block_byref_object_copy_.48645
+ __Block_byref_object_copy_.5462
+ __Block_byref_object_copy_.5867
+ __Block_byref_object_copy_.8023
+ __Block_byref_object_copy_.8896
+ __Block_byref_object_dispose_.10083
+ __Block_byref_object_dispose_.10509
+ __Block_byref_object_dispose_.10693
+ __Block_byref_object_dispose_.11334
+ __Block_byref_object_dispose_.11905
+ __Block_byref_object_dispose_.13177
+ __Block_byref_object_dispose_.13429
+ __Block_byref_object_dispose_.16453
+ __Block_byref_object_dispose_.17016
+ __Block_byref_object_dispose_.17511
+ __Block_byref_object_dispose_.19587
+ __Block_byref_object_dispose_.19807
+ __Block_byref_object_dispose_.20302
+ __Block_byref_object_dispose_.21418
+ __Block_byref_object_dispose_.22351
+ __Block_byref_object_dispose_.23017
+ __Block_byref_object_dispose_.23403
+ __Block_byref_object_dispose_.24019
+ __Block_byref_object_dispose_.26151
+ __Block_byref_object_dispose_.28983
+ __Block_byref_object_dispose_.30656
+ __Block_byref_object_dispose_.34918
+ __Block_byref_object_dispose_.35369
+ __Block_byref_object_dispose_.37561
+ __Block_byref_object_dispose_.38762
+ __Block_byref_object_dispose_.41898
+ __Block_byref_object_dispose_.46348
+ __Block_byref_object_dispose_.47625
+ __Block_byref_object_dispose_.48366
+ __Block_byref_object_dispose_.48646
+ __Block_byref_object_dispose_.5463
+ __Block_byref_object_dispose_.5868
+ __Block_byref_object_dispose_.8024
+ __Block_byref_object_dispose_.8897
+ __IntentsLibraryCore_block_invoke.15056
+ __IntentsLibraryCore_block_invoke.31076
+ ___35-[AFFamilyCircleStatusManager init]_block_invoke
+ ___38+[AFFamilyCircleStatusManager prewarm]_block_invoke
+ ___69-[AFFamilyCircleStatusManager fetchChildAccountStatusWithCompletion:]_block_invoke
+ ___70-[AFFamilyCircleStatusManager _fetchChildAccountStatusWithCompletion:]_block_invoke
+ ___84-[AFMultiUserConnection getLoggableMultiUserSharedUserIdForSharedUserID:completion:]_block_invoke
+ ___84-[AFMultiUserConnection getLoggableMultiUserSharedUserIdForSharedUserID:completion:]_block_invoke_2
+ ___block_descriptor_56_e8_32bs40r48w_e36_v24?0"FAFamilyCircle"8"NSError"16l
+ ___copy_helper_block_e8_32b40r48w
+ ___destroy_helper_block_e8_32s40r48w
+ __block_literal_global.101.22474
+ __block_literal_global.101.38871
+ __block_literal_global.10302
+ __block_literal_global.10359
+ __block_literal_global.10446
+ __block_literal_global.10513
+ __block_literal_global.1054
+ __block_literal_global.11006
+ __block_literal_global.11536
+ __block_literal_global.1161
+ __block_literal_global.11615
+ __block_literal_global.11642
+ __block_literal_global.11717
+ __block_literal_global.1190
+ __block_literal_global.1192
+ __block_literal_global.11927
+ __block_literal_global.1194
+ __block_literal_global.1210
+ __block_literal_global.12196
+ __block_literal_global.12236
+ __block_literal_global.12746
+ __block_literal_global.13605
+ __block_literal_global.1371
+ __block_literal_global.13809
+ __block_literal_global.13966
+ __block_literal_global.14293
+ __block_literal_global.14321
+ __block_literal_global.14431
+ __block_literal_global.15.27007
+ __block_literal_global.15.44402
+ __block_literal_global.1575
+ __block_literal_global.15922
+ __block_literal_global.160.45957
+ __block_literal_global.16282
+ __block_literal_global.165.45967
+ __block_literal_global.16507
+ __block_literal_global.16825
+ __block_literal_global.17063
+ __block_literal_global.17098
+ __block_literal_global.17503
+ __block_literal_global.179.41496
+ __block_literal_global.18529
+ __block_literal_global.18548
+ __block_literal_global.18891
+ __block_literal_global.19046
+ __block_literal_global.19085
+ __block_literal_global.191.45874
+ __block_literal_global.19117
+ __block_literal_global.193.45886
+ __block_literal_global.1958
+ __block_literal_global.19670
+ __block_literal_global.19747
+ __block_literal_global.19808
+ __block_literal_global.20.19037
+ __block_literal_global.201.45992
+ __block_literal_global.2017
+ __block_literal_global.2020
+ __block_literal_global.203.45994
+ __block_literal_global.20350
+ __block_literal_global.2047
+ __block_literal_global.205.46000
+ __block_literal_global.20595
+ __block_literal_global.20732
+ __block_literal_global.2076
+ __block_literal_global.20908
+ __block_literal_global.21
+ __block_literal_global.21137
+ __block_literal_global.21167
+ __block_literal_global.2129
+ __block_literal_global.215.46018
+ __block_literal_global.21580
+ __block_literal_global.22527
+ __block_literal_global.23455
+ __block_literal_global.23479
+ __block_literal_global.23562
+ __block_literal_global.23965
+ __block_literal_global.24141
+ __block_literal_global.25332
+ __block_literal_global.2595
+ __block_literal_global.26.10521
+ __block_literal_global.26228
+ __block_literal_global.26255
+ __block_literal_global.26521
+ __block_literal_global.26719
+ __block_literal_global.26890
+ __block_literal_global.27027
+ __block_literal_global.27215
+ __block_literal_global.27486
+ __block_literal_global.28323
+ __block_literal_global.28513
+ __block_literal_global.2878
+ __block_literal_global.28938
+ __block_literal_global.29.45797
+ __block_literal_global.290
+ __block_literal_global.29020
+ __block_literal_global.29115
+ __block_literal_global.29433
+ __block_literal_global.29496
+ __block_literal_global.2973
+ __block_literal_global.30139
+ __block_literal_global.30266
+ __block_literal_global.30368
+ __block_literal_global.30411
+ __block_literal_global.31222
+ __block_literal_global.314
+ __block_literal_global.31939
+ __block_literal_global.323
+ __block_literal_global.32863
+ __block_literal_global.3299
+ __block_literal_global.33319
+ __block_literal_global.3366
+ __block_literal_global.33830
+ __block_literal_global.339.33309
+ __block_literal_global.3391
+ __block_literal_global.34499
+ __block_literal_global.35079
+ __block_literal_global.35212
+ __block_literal_global.35384
+ __block_literal_global.35461
+ __block_literal_global.366
+ __block_literal_global.368
+ __block_literal_global.37.47123
+ __block_literal_global.37090
+ __block_literal_global.37110
+ __block_literal_global.37581
+ __block_literal_global.38449
+ __block_literal_global.38478
+ __block_literal_global.38576
+ __block_literal_global.38643
+ __block_literal_global.38878
+ __block_literal_global.39068
+ __block_literal_global.39531
+ __block_literal_global.39582
+ __block_literal_global.40529
+ __block_literal_global.40563
+ __block_literal_global.40838
+ __block_literal_global.41061
+ __block_literal_global.41492
+ __block_literal_global.41709
+ __block_literal_global.41926
+ __block_literal_global.42.14765
+ __block_literal_global.42033
+ __block_literal_global.43269
+ __block_literal_global.43330
+ __block_literal_global.43926
+ __block_literal_global.44.22515
+ __block_literal_global.44199
+ __block_literal_global.44291
+ __block_literal_global.44406
+ __block_literal_global.4521
+ __block_literal_global.45627
+ __block_literal_global.45783
+ __block_literal_global.46787
+ __block_literal_global.46810
+ __block_literal_global.46966
+ __block_literal_global.4708
+ __block_literal_global.47117
+ __block_literal_global.47646
+ __block_literal_global.48312
+ __block_literal_global.485
+ __block_literal_global.48664
+ __block_literal_global.5.48651
+ __block_literal_global.51.26898
+ __block_literal_global.52.32873
+ __block_literal_global.54.22505
+ __block_literal_global.54.26899
+ __block_literal_global.55
+ __block_literal_global.5612
+ __block_literal_global.5786
+ __block_literal_global.5855
+ __block_literal_global.586
+ __block_literal_global.60.35386
+ __block_literal_global.68.22496
+ __block_literal_global.68.35391
+ __block_literal_global.68.45816
+ __block_literal_global.6991
+ __block_literal_global.70.35392
+ __block_literal_global.7062
+ __block_literal_global.7089
+ __block_literal_global.72.19798
+ __block_literal_global.74.35393
+ __block_literal_global.75.19799
+ __block_literal_global.817
+ __block_literal_global.8488
+ __block_literal_global.85.22487
+ __block_literal_global.85.30328
+ __block_literal_global.85.35376
+ __block_literal_global.853
+ __block_literal_global.8540
+ __block_literal_global.855
+ __block_literal_global.859
+ __block_literal_global.861
+ __block_literal_global.871
+ __block_literal_global.9105
+ __block_literal_global.93.22481
+ __block_literal_global.95.26893
+ __block_literal_global.95.38875
+ __block_literal_global.99.22477
+ __block_literal_global.9902
+ __getBMSiriServiceClass_block_invoke.27040
+ __getBiomeLibrarySymbolLoc_block_invoke.45600
+ __getINSearchForMessagesIntentIdentifierSymbolLoc_block_invoke.15062
+ __getINSendMessageIntentIdentifierSymbolLoc_block_invoke.15042
+ __initLSApplicationProxy_block_invoke.34503
+ __initLSApplicationProxy_block_invoke.46269
+ _objc_msgSend$_emitServerExecutionValuesReportedMessage:requestUUID:
+ _objc_msgSend$_fetchChildAccountStatusWithCompletion:
+ _objc_msgSend$currentAccountType
+ _objc_msgSend$currentThread
+ _objc_msgSend$fetchChildAccountStatusWithCompletion:
+ _objc_msgSend$getLoggableMultiUserSharedUserIdForSharedUserID:completion:
+ _objc_msgSend$setCurrentAccountType:
+ _objc_msgSend$setServerExecutedDomain:
+ _objc_msgSend$setServerExecutionValuesReported:
+ _objc_msgSend$shouldApplyRestrictions
+ audit_stringBiomeLibrary.27022
+ audit_stringBiomeLibrary.45614
+ audit_stringIntents.15059
+ audit_stringIntents.31090
+ classLSApplicationProxy.34500
+ classLSApplicationProxy.46267
+ getBMSiriServiceClass.softClass.27039
+ getBiomeLibrarySymbolLoc.ptr.45599
+ getBluetoothPairedStatusChangedNotification.45731
+ getINSearchForMessagesIntentIdentifier.15040
+ getINSearchForMessagesIntentIdentifierSymbolLoc.ptr.15061
+ getINSendMessageIntentIdentifierSymbolLoc.ptr.15041
+ getLSApplicationProxyClass.34492
+ getLSApplicationProxyClass.46263
+ initLSApplicationProxy.34497
+ initLSApplicationProxy.46265
+ initLSApplicationProxy.sOnce.34498
+ initLSApplicationProxy.sOnce.46266
+ provider.onceToken.15064
+ provider.provider.15065
+ sharedInstance.onceToken.17062
+ sharedInstance.onceToken.22558
+ sharedInstance.onceToken.23454
+ sharedInstance.onceToken.28512
+ sharedInstance.onceToken.37109
+ sharedInstance.onceToken.44424
+ sharedInstance.singleton.44425
+ sharedManager.onceToken.16506
+ sharedManager.onceToken.22061
+ sharedManager.onceToken.32862
+ sharedManager.onceToken.43268
+ sharedManager.result.32864
+ sharedManager.sharedManager.43270
+ sharedMonitor.monitor.20365
+ sharedMonitor.onceToken.19602
+ sharedMonitor.onceToken.20364
+ sharedObserver.onceToken.31221
+ sharedObserver.onceToken.45735
+ sharedObserver.onceToken.48663
+ sharedObserver.sharedObserver.31223
+ sharedObserver.sharedObserver.48665
- +[AFFeatureFlags(SWEFeatureFlags) isSAEi18nEnabled]
- -[AFFamilyCircleStatusManager _fetchChildAccountStatus]
- -[AFFamilyCircleStatusManager childAccount]
- -[AFFamilyCircleStatusManager setChildAccount:]
- -[AFPreferences isSyncNeededForAtv]
- AFLocaleIdentifierSupportsSAE.supportedEnglishLocales
- AFLocaleIdentifierSupportsSAE.supportedGlobalLocales
- BiomeLibraryLibraryCore.45701
- BiomeLibraryLibraryCore.frameworkLibrary.27129
- BiomeLibraryLibraryCore.frameworkLibrary.45704
- BluetoothManagerLibrary.45822
- GCC_except_table10012
- GCC_except_table10014
- GCC_except_table10017
- GCC_except_table10026
- GCC_except_table10052
- GCC_except_table10067
- GCC_except_table10260
- GCC_except_table10321
- GCC_except_table10325
- GCC_except_table10327
- GCC_except_table10330
- GCC_except_table10336
- GCC_except_table1041
- GCC_except_table10583
- GCC_except_table10751
- GCC_except_table10764
- GCC_except_table10943
- GCC_except_table11062
- GCC_except_table11075
- GCC_except_table1108
- GCC_except_table11110
- GCC_except_table1118
- GCC_except_table11368
- GCC_except_table11518
- GCC_except_table11537
- GCC_except_table11540
- GCC_except_table11542
- GCC_except_table1259
- GCC_except_table1261
- GCC_except_table1450
- GCC_except_table1487
- GCC_except_table1499
- GCC_except_table1516
- GCC_except_table1520
- GCC_except_table1602
- GCC_except_table1608
- GCC_except_table1611
- GCC_except_table1676
- GCC_except_table1743
- GCC_except_table1765
- GCC_except_table1771
- GCC_except_table2015
- GCC_except_table2059
- GCC_except_table2227
- GCC_except_table2282
- GCC_except_table2292
- GCC_except_table2350
- GCC_except_table2715
- GCC_except_table2722
- GCC_except_table2726
- GCC_except_table2728
- GCC_except_table2763
- GCC_except_table2765
- GCC_except_table2771
- GCC_except_table2777
- GCC_except_table2781
- GCC_except_table2785
- GCC_except_table2790
- GCC_except_table2797
- GCC_except_table2799
- GCC_except_table2803
- GCC_except_table2815
- GCC_except_table2840
- GCC_except_table2842
- GCC_except_table2844
- GCC_except_table2846
- GCC_except_table2848
- GCC_except_table2850
- GCC_except_table2893
- GCC_except_table2918
- GCC_except_table2973
- GCC_except_table3003
- GCC_except_table3279
- GCC_except_table3335
- GCC_except_table3457
- GCC_except_table3470
- GCC_except_table3471
- GCC_except_table3483
- GCC_except_table3490
- GCC_except_table3491
- GCC_except_table3500
- GCC_except_table3588
- GCC_except_table3590
- GCC_except_table3607
- GCC_except_table3613
- GCC_except_table3655
- GCC_except_table3667
- GCC_except_table3737
- GCC_except_table3846
- GCC_except_table3853
- GCC_except_table3868
- GCC_except_table3907
- GCC_except_table3995
- GCC_except_table4049
- GCC_except_table4462
- GCC_except_table4463
- GCC_except_table4754
- GCC_except_table4822
- GCC_except_table4887
- GCC_except_table4897
- GCC_except_table4908
- GCC_except_table4923
- GCC_except_table5048
- GCC_except_table518
- GCC_except_table537
- GCC_except_table5405
- GCC_except_table5408
- GCC_except_table5468
- GCC_except_table5472
- GCC_except_table5486
- GCC_except_table5533
- GCC_except_table5539
- GCC_except_table5545
- GCC_except_table5642
- GCC_except_table5646
- GCC_except_table5779
- GCC_except_table5878
- GCC_except_table5899
- GCC_except_table5901
- GCC_except_table5965
- GCC_except_table5967
- GCC_except_table5969
- GCC_except_table5971
- GCC_except_table5991
- GCC_except_table6114
- GCC_except_table6121
- GCC_except_table6476
- GCC_except_table6491
- GCC_except_table6498
- GCC_except_table6514
- GCC_except_table6619
- GCC_except_table6657
- GCC_except_table6689
- GCC_except_table6759
- GCC_except_table722
- GCC_except_table7230
- GCC_except_table7235
- GCC_except_table7238
- GCC_except_table7241
- GCC_except_table7247
- GCC_except_table725
- GCC_except_table732
- GCC_except_table7454
- GCC_except_table7457
- GCC_except_table7459
- GCC_except_table7708
- GCC_except_table7816
- GCC_except_table7848
- GCC_except_table8037
- GCC_except_table8042
- GCC_except_table8106
- GCC_except_table8212
- GCC_except_table851
- GCC_except_table8636
- GCC_except_table8687
- GCC_except_table8731
- GCC_except_table8828
- GCC_except_table8833
- GCC_except_table8834
- GCC_except_table8838
- GCC_except_table9081
- GCC_except_table9153
- GCC_except_table9159
- GCC_except_table9196
- GCC_except_table9199
- GCC_except_table9277
- GCC_except_table9305
- GCC_except_table9377
- GCC_except_table9380
- GCC_except_table9384
- GCC_except_table9491
- GCC_except_table9495
- GCC_except_table9499
- GCC_except_table9532
- GCC_except_table9579
- IntentsLibrary.15203
- IntentsLibraryCore.frameworkLibrary.15215
- IntentsLibraryCore.frameworkLibrary.31188
- LSApplicationProxyFunction.34615
- LSApplicationProxyFunction.46363
- LaunchServicesLibrary.frameworkLibrary.46358
- OBJC_IVAR_$_AFFamilyCircleStatusManager._childAccount
- SoftBiomeLibrary.45687
- __27-[AFConnection _connection]_block_invoke.245
- __27-[AFConnection _connection]_block_invoke_2.246
- __38-[AFConnection _startRequestWithInfo:]_block_invoke.377
- __38-[AFConnection _startRequestWithInfo:]_block_invoke.378
- __38-[AFConnection _startRequestWithInfo:]_block_invoke.383
- __50-[AFConnection startAcousticIDRequestWithOptions:]_block_invoke.410
- __50-[AFConnection startAcousticIDRequestWithOptions:]_block_invoke_2.411
- __51-[AFConnection boostedPreheatWithStyle:completion:]_block_invoke.317
- __58-[AFConnection acquireAudioSessionWithContext:completion:]_block_invoke.351
- __59-[AFConnection getCachedObjectsWithIdentifiers:completion:]_block_invoke.419
- __62-[AFConnection forceAudioSessionActiveWithContext:completion:]_block_invoke.332
- __62-[AFConnection forceAudioSessionActiveWithContext:completion:]_block_invoke.339
- __62-[AFConnection forceAudioSessionActiveWithContext:completion:]_block_invoke.347
- __64-[AFConnection forceAudioSessionInactiveWithOptions:completion:]_block_invoke.360
- __64-[AFConnectionClientServiceDelegate requestHandleCommand:reply:]_block_invoke.828
- __80-[AFConnection startSpeechPronunciationRequestWithOptions:pronunciationContext:]_block_invoke.408
- __80-[AFConnection startSpeechPronunciationRequestWithOptions:pronunciationContext:]_block_invoke_2.409
- __84-[AFConnection startRecordingAndGetContinueBlockForPendingSpeechRequestWithOptions:]_block_invoke.400
- __84-[AFConnection startRecordingAndGetContinueBlockForPendingSpeechRequestWithOptions:]_block_invoke.405
- __84-[AFConnection startRecordingAndGetContinueBlockForPendingSpeechRequestWithOptions:]_block_invoke_2.401
- __89-[AFPreferences getAnnounceNotificationsTemporarilyDisabledStatusForPlatform:completion:]_block_invoke.1228
- __89-[AFPreferences getAnnounceNotificationsTemporarilyDisabledStatusForPlatform:completion:]_block_invoke.1231
- __90-[AFConnection _dispatchCommand:isInterstitial:interstitialPhase:interstitialDelay:reply:]_block_invoke.118
- __90-[AFConnection _dispatchCommand:isInterstitial:interstitialPhase:interstitialDelay:reply:]_block_invoke.123
- __90-[AFConnection forceAudioSessionActiveWithOptions:reason:speechRequestOptions:completion:]_block_invoke.324
- __BiomeLibraryLibraryCore_block_invoke.27130
- __BiomeLibraryLibraryCore_block_invoke.45705
- __Block_byref_object_copy_.10112
- __Block_byref_object_copy_.10687
- __Block_byref_object_copy_.10871
- __Block_byref_object_copy_.11512
- __Block_byref_object_copy_.12083
- __Block_byref_object_copy_.13355
- __Block_byref_object_copy_.13614
- __Block_byref_object_copy_.16609
- __Block_byref_object_copy_.17149
- __Block_byref_object_copy_.17645
- __Block_byref_object_copy_.19721
- __Block_byref_object_copy_.19941
- __Block_byref_object_copy_.20436
- __Block_byref_object_copy_.21521
- __Block_byref_object_copy_.22459
- __Block_byref_object_copy_.23127
- __Block_byref_object_copy_.23513
- __Block_byref_object_copy_.24128
- __Block_byref_object_copy_.26262
- __Block_byref_object_copy_.29091
- __Block_byref_object_copy_.30765
- __Block_byref_object_copy_.35026
- __Block_byref_object_copy_.35477
- __Block_byref_object_copy_.37659
- __Block_byref_object_copy_.38861
- __Block_byref_object_copy_.41996
- __Block_byref_object_copy_.46408
- __Block_byref_object_copy_.47675
- __Block_byref_object_copy_.48416
- __Block_byref_object_copy_.48696
- __Block_byref_object_copy_.5461
- __Block_byref_object_copy_.5866
- __Block_byref_object_copy_.8022
- __Block_byref_object_copy_.8836
- __Block_byref_object_dispose_.10113
- __Block_byref_object_dispose_.10688
- __Block_byref_object_dispose_.10872
- __Block_byref_object_dispose_.11513
- __Block_byref_object_dispose_.12084
- __Block_byref_object_dispose_.13356
- __Block_byref_object_dispose_.13615
- __Block_byref_object_dispose_.16610
- __Block_byref_object_dispose_.17150
- __Block_byref_object_dispose_.17646
- __Block_byref_object_dispose_.19722
- __Block_byref_object_dispose_.19942
- __Block_byref_object_dispose_.20437
- __Block_byref_object_dispose_.21522
- __Block_byref_object_dispose_.22460
- __Block_byref_object_dispose_.23128
- __Block_byref_object_dispose_.23514
- __Block_byref_object_dispose_.24129
- __Block_byref_object_dispose_.26263
- __Block_byref_object_dispose_.29092
- __Block_byref_object_dispose_.30766
- __Block_byref_object_dispose_.35027
- __Block_byref_object_dispose_.35478
- __Block_byref_object_dispose_.37660
- __Block_byref_object_dispose_.38862
- __Block_byref_object_dispose_.41997
- __Block_byref_object_dispose_.46409
- __Block_byref_object_dispose_.47676
- __Block_byref_object_dispose_.48417
- __Block_byref_object_dispose_.48697
- __Block_byref_object_dispose_.5462
- __Block_byref_object_dispose_.5867
- __Block_byref_object_dispose_.8023
- __Block_byref_object_dispose_.8837
- __IntentsLibraryCore_block_invoke.15216
- __IntentsLibraryCore_block_invoke.31189
- ___54-[AFFamilyCircleStatusManager fetchChildAccountStatus]_block_invoke
- ___55-[AFFamilyCircleStatusManager _fetchChildAccountStatus]_block_invoke
- ___block_descriptor_48_e8_32r40w_e36_v24?0"FAFamilyCircle"8"NSError"16l
- __block_literal_global.101.22583
- __block_literal_global.101.38971
- __block_literal_global.10481
- __block_literal_global.1052
- __block_literal_global.10538
- __block_literal_global.10625
- __block_literal_global.10692
- __block_literal_global.11185
- __block_literal_global.1155
- __block_literal_global.11715
- __block_literal_global.1174
- __block_literal_global.1178
- __block_literal_global.11794
- __block_literal_global.1182
- __block_literal_global.11821
- __block_literal_global.11896
- __block_literal_global.1204
- __block_literal_global.12106
- __block_literal_global.12375
- __block_literal_global.12415
- __block_literal_global.12926
- __block_literal_global.1372
- __block_literal_global.13765
- __block_literal_global.13969
- __block_literal_global.14126
- __block_literal_global.14453
- __block_literal_global.14481
- __block_literal_global.14591
- __block_literal_global.15.27117
- __block_literal_global.15.44497
- __block_literal_global.1574
- __block_literal_global.160.46049
- __block_literal_global.16081
- __block_literal_global.16441
- __block_literal_global.165.46059
- __block_literal_global.16783
- __block_literal_global.16962
- __block_literal_global.17197
- __block_literal_global.17232
- __block_literal_global.17638
- __block_literal_global.179.41595
- __block_literal_global.18663
- __block_literal_global.18682
- __block_literal_global.19025
- __block_literal_global.191.45966
- __block_literal_global.19180
- __block_literal_global.19219
- __block_literal_global.19251
- __block_literal_global.193.45978
- __block_literal_global.1950
- __block_literal_global.19805
- __block_literal_global.19882
- __block_literal_global.19943
- __block_literal_global.20.19171
- __block_literal_global.201.46084
- __block_literal_global.2012
- __block_literal_global.2015
- __block_literal_global.203.46086
- __block_literal_global.2048
- __block_literal_global.20485
- __block_literal_global.205.46092
- __block_literal_global.2071
- __block_literal_global.20730
- __block_literal_global.20867
- __block_literal_global.21116
- __block_literal_global.21241
- __block_literal_global.21271
- __block_literal_global.2130
- __block_literal_global.215.46110
- __block_literal_global.21684
- __block_literal_global.22635
- __block_literal_global.23565
- __block_literal_global.23589
- __block_literal_global.23672
- __block_literal_global.24075
- __block_literal_global.24251
- __block_literal_global.25442
- __block_literal_global.2598
- __block_literal_global.26.10700
- __block_literal_global.26340
- __block_literal_global.26367
- __block_literal_global.26633
- __block_literal_global.26831
- __block_literal_global.27002
- __block_literal_global.27137
- __block_literal_global.27325
- __block_literal_global.27596
- __block_literal_global.28432
- __block_literal_global.286
- __block_literal_global.28622
- __block_literal_global.2880
- __block_literal_global.29.45888
- __block_literal_global.29047
- __block_literal_global.29129
- __block_literal_global.29224
- __block_literal_global.29542
- __block_literal_global.29605
- __block_literal_global.2975
- __block_literal_global.30248
- __block_literal_global.30375
- __block_literal_global.30477
- __block_literal_global.30520
- __block_literal_global.310
- __block_literal_global.31335
- __block_literal_global.319.13620
- __block_literal_global.32052
- __block_literal_global.32976
- __block_literal_global.3300
- __block_literal_global.33419
- __block_literal_global.335
- __block_literal_global.3367
- __block_literal_global.3392
- __block_literal_global.33940
- __block_literal_global.34608
- __block_literal_global.35188
- __block_literal_global.35321
- __block_literal_global.35493
- __block_literal_global.35570
- __block_literal_global.36
- __block_literal_global.362
- __block_literal_global.364
- __block_literal_global.37.47174
- __block_literal_global.37198
- __block_literal_global.37218
- __block_literal_global.37680
- __block_literal_global.38549
- __block_literal_global.38578
- __block_literal_global.38676
- __block_literal_global.38743
- __block_literal_global.38978
- __block_literal_global.39167
- __block_literal_global.39630
- __block_literal_global.39681
- __block_literal_global.40627
- __block_literal_global.40661
- __block_literal_global.40936
- __block_literal_global.41159
- __block_literal_global.41591
- __block_literal_global.41808
- __block_literal_global.42.14925
- __block_literal_global.42025
- __block_literal_global.42132
- __block_literal_global.43.47172
- __block_literal_global.43368
- __block_literal_global.43429
- __block_literal_global.44025
- __block_literal_global.44298
- __block_literal_global.44390
- __block_literal_global.44501
- __block_literal_global.4522
- __block_literal_global.45720
- __block_literal_global.45874
- __block_literal_global.46836
- __block_literal_global.46859
- __block_literal_global.47
- __block_literal_global.47015
- __block_literal_global.4709
- __block_literal_global.47166
- __block_literal_global.47697
- __block_literal_global.48363
- __block_literal_global.486
- __block_literal_global.48715
- __block_literal_global.5.48702
- __block_literal_global.52.32986
- __block_literal_global.54.22614
- __block_literal_global.54.27010
- __block_literal_global.5611
- __block_literal_global.5785
- __block_literal_global.582
- __block_literal_global.5854
- __block_literal_global.60.35495
- __block_literal_global.68.22605
- __block_literal_global.68.35500
- __block_literal_global.68.45907
- __block_literal_global.6990
- __block_literal_global.70.35501
- __block_literal_global.7061
- __block_literal_global.7088
- __block_literal_global.72.19933
- __block_literal_global.74.35502
- __block_literal_global.75.19934
- __block_literal_global.814
- __block_literal_global.8486
- __block_literal_global.85.22596
- __block_literal_global.85.30437
- __block_literal_global.85.35485
- __block_literal_global.850
- __block_literal_global.8538
- __block_literal_global.856
- __block_literal_global.858
- __block_literal_global.867
- __block_literal_global.883
- __block_literal_global.9048
- __block_literal_global.93.22590
- __block_literal_global.95.27005
- __block_literal_global.95.38975
- __block_literal_global.9867
- __block_literal_global.99.22586
- __getBMSiriServiceClass_block_invoke.27150
- __getBiomeLibrarySymbolLoc_block_invoke.45693
- __getINSearchForMessagesIntentIdentifierSymbolLoc_block_invoke.15222
- __getINSendMessageIntentIdentifierSymbolLoc_block_invoke.15202
- __initLSApplicationProxy_block_invoke.34612
- __initLSApplicationProxy_block_invoke.46357
- _objc_msgSend$_fetchChildAccountStatus
- _objc_msgSend$childAccount
- _objc_msgSend$isChildAccount
- _objc_msgSend$isSAEi18nEnabled
- _objc_msgSend$isSAEi18nWave2Enabled
- _objc_msgSend$setChildAccount:
- audit_stringBiomeLibrary.27132
- audit_stringBiomeLibrary.45707
- audit_stringIntents.15219
- audit_stringIntents.31203
- classLSApplicationProxy.34609
- classLSApplicationProxy.46355
- getBMSiriServiceClass.softClass.27149
- getBiomeLibrarySymbolLoc.ptr.45692
- getBluetoothPairedStatusChangedNotification.45824
- getINSearchForMessagesIntentIdentifier.15200
- getINSearchForMessagesIntentIdentifierSymbolLoc.ptr.15221
- getINSendMessageIntentIdentifierSymbolLoc.ptr.15201
- getLSApplicationProxyClass.34601
- getLSApplicationProxyClass.46351
- initLSApplicationProxy.34606
- initLSApplicationProxy.46353
- initLSApplicationProxy.sOnce.34607
- initLSApplicationProxy.sOnce.46354
- provider.onceToken.15224
- provider.provider.15225
- sharedInstance.onceToken.17196
- sharedInstance.onceToken.22667
- sharedInstance.onceToken.23564
- sharedInstance.onceToken.28621
- sharedInstance.onceToken.37217
- sharedInstance.onceToken.44519
- sharedInstance.singleton.44520
- sharedManager.onceToken.16645
- sharedManager.onceToken.22165
- sharedManager.onceToken.32975
- sharedManager.onceToken.43367
- sharedManager.result.32977
- sharedManager.sharedManager.43369
- sharedMonitor.monitor.20500
- sharedMonitor.onceToken.19737
- sharedMonitor.onceToken.20499
- sharedObserver.onceToken.31334
- sharedObserver.onceToken.45828
- sharedObserver.onceToken.48714
- sharedObserver.sharedObserver.31336
- sharedObserver.sharedObserver.48716

```
