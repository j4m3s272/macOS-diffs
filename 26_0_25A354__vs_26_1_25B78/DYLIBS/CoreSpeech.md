## CoreSpeech

> `/System/Library/PrivateFrameworks/CoreSpeech.framework/Versions/A/CoreSpeech`

```diff

-3500.122.2.14.1
-  __TEXT.__text: 0x14c630
-  __TEXT.__auth_stubs: 0x1820
-  __TEXT.__objc_methlist: 0x135a0
+3505.25.1.0.0
+  __TEXT.__text: 0x14d3c0
+  __TEXT.__auth_stubs: 0x1850
+  __TEXT.__objc_methlist: 0x13620
   __TEXT.__const: 0x584
   __TEXT.__dlopen_cstrs: 0x4e
-  __TEXT.__gcc_except_tab: 0x3c10
-  __TEXT.__cstring: 0x240c6
-  __TEXT.__oslogstring: 0x1d107
-  __TEXT.__unwind_info: 0x4988
+  __TEXT.__gcc_except_tab: 0x3c54
+  __TEXT.__cstring: 0x2420f
+  __TEXT.__oslogstring: 0x1d2fa
+  __TEXT.__unwind_info: 0x49a8
   __TEXT.__objc_classname: 0x2d54
-  __TEXT.__objc_methname: 0x353c9
-  __TEXT.__objc_methtype: 0x712d
-  __TEXT.__objc_stubs: 0x1a1a0
-  __DATA_CONST.__got: 0x1810
+  __TEXT.__objc_methname: 0x35591
+  __TEXT.__objc_methtype: 0x713b
+  __TEXT.__objc_stubs: 0x1a2a0
+  __DATA_CONST.__got: 0x1828
   __DATA_CONST.__const: 0xcc8
   __DATA_CONST.__objc_classlist: 0x818
   __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x460
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9f60
+  __DATA_CONST.__objc_selrefs: 0x9fb0
   __DATA_CONST.__objc_protorefs: 0xa8
   __DATA_CONST.__objc_superrefs: 0x648
   __DATA_CONST.__objc_arraydata: 0x3f0
-  __AUTH_CONST.__auth_got: 0xc28
+  __AUTH_CONST.__auth_got: 0xc40
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x5710
-  __AUTH_CONST.__cfstring: 0x8f00
-  __AUTH_CONST.__objc_const: 0x1ef00
+  __AUTH_CONST.__cfstring: 0x8f80
+  __AUTH_CONST.__objc_const: 0x1ef68
   __AUTH_CONST.__objc_intobj: 0x8e8
   __AUTH_CONST.__objc_doubleobj: 0x90
   __AUTH_CONST.__objc_dictobj: 0x3e8
   __AUTH_CONST.__objc_floatobj: 0x4a0
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH.__objc_data: 0x3cf0
-  __DATA.__objc_ivar: 0x17d8
+  __DATA.__objc_ivar: 0x17e0
   __DATA.__data: 0x3410
   __DATA.__bss: 0x600
   __DATA.__common: 0x10

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: EBEEB479-BFBB-336F-94DF-07FC38A8B024
-  Functions: 7578
-  Symbols:   17232
+  UUID: E7447B6A-3E7A-3A55-BD0A-1C89BFD48B06
+  Functions: 7589
+  Symbols:   17259
   CStrings:  0
 
Symbols:
+ -[CSOpportuneSpeakEventMonitor _notifyStopOpportuneSpeakImmediately]
+ -[CSOpportuneSpeakListener audioStreamHolding]
+ -[CSOpportuneSpeakListener setAudioStreamHolding:]
+ -[CSSiriSpeechRecordingContext _shouldRecordToFile]
+ -[CSVoiceProfileRetrainManager _retrainingVoiceProfile:voiceProfile:asset:secureAsset:]
+ -[CSVoiceProfileRetrainManager _runRetrainerWithAssets:withSecureAsset:languageCode:]
+ -[CSVoiceProfileRetrainManager _runVoiceProfileRetrainerWithAsset:withSecureAsset:withLanguageCode:]
+ -[CSVoiceProfileRetrainManager triggerVoiceProfileRetrainingWithAsset:withSecureAsset:]
+ -[CSVoiceTriggerFileLogger _moveSecureAudioCaptureFrom:withExclaveTimestamp:]
+ -[CSVoiceTriggerFileLogger _syncAvailableSecureCaptures]
+ -[CSVoiceTriggerFileLogger isExclaveHardware]
+ -[CSVoiceTriggerFileLogger setIsExclaveHardware:]
+ -[CSVoiceTriggerSecondPass _getSecondPassRejectReasonFromExclaveKeywordResult:speakerDetectionResult:]
+ -[CSVoiceTriggerSecondPass getSecondPassRejectReasonFromExclaveKeywordResult:speakerDetectionResult:]
+ AudioConverterFillComplexBuffer_BlockInvoke.24930
+ GCC_except_table1214
+ GCC_except_table1228
+ GCC_except_table1435
+ GCC_except_table1500
+ GCC_except_table1524
+ GCC_except_table1528
+ GCC_except_table1544
+ GCC_except_table1547
+ GCC_except_table1572
+ GCC_except_table1579
+ GCC_except_table1588
+ GCC_except_table1687
+ GCC_except_table1689
+ GCC_except_table1691
+ GCC_except_table1697
+ GCC_except_table173
+ GCC_except_table1757
+ GCC_except_table1783
+ GCC_except_table1789
+ GCC_except_table1870
+ GCC_except_table1892
+ GCC_except_table1996
+ GCC_except_table201
+ GCC_except_table2132
+ GCC_except_table2135
+ GCC_except_table2143
+ GCC_except_table2160
+ GCC_except_table2163
+ GCC_except_table2166
+ GCC_except_table2169
+ GCC_except_table2298
+ GCC_except_table2304
+ GCC_except_table2322
+ GCC_except_table2455
+ GCC_except_table250
+ GCC_except_table2512
+ GCC_except_table2524
+ GCC_except_table2555
+ GCC_except_table2578
+ GCC_except_table2589
+ GCC_except_table2623
+ GCC_except_table2624
+ GCC_except_table2625
+ GCC_except_table2627
+ GCC_except_table2631
+ GCC_except_table2634
+ GCC_except_table2642
+ GCC_except_table2643
+ GCC_except_table2652
+ GCC_except_table2658
+ GCC_except_table2660
+ GCC_except_table2661
+ GCC_except_table2685
+ GCC_except_table273
+ GCC_except_table276
+ GCC_except_table2948
+ GCC_except_table3022
+ GCC_except_table3059
+ GCC_except_table3086
+ GCC_except_table3089
+ GCC_except_table3092
+ GCC_except_table3123
+ GCC_except_table3183
+ GCC_except_table3353
+ GCC_except_table3379
+ GCC_except_table3442
+ GCC_except_table3444
+ GCC_except_table3446
+ GCC_except_table3462
+ GCC_except_table3464
+ GCC_except_table3466
+ GCC_except_table3468
+ GCC_except_table3470
+ GCC_except_table3474
+ GCC_except_table3477
+ GCC_except_table3485
+ GCC_except_table3488
+ GCC_except_table3495
+ GCC_except_table3497
+ GCC_except_table3499
+ GCC_except_table3508
+ GCC_except_table3511
+ GCC_except_table3519
+ GCC_except_table3522
+ GCC_except_table3523
+ GCC_except_table3525
+ GCC_except_table3526
+ GCC_except_table3539
+ GCC_except_table3540
+ GCC_except_table3541
+ GCC_except_table3542
+ GCC_except_table3648
+ GCC_except_table3672
+ GCC_except_table3738
+ GCC_except_table3754
+ GCC_except_table376
+ GCC_except_table3775
+ GCC_except_table3867
+ GCC_except_table4116
+ GCC_except_table4169
+ GCC_except_table4174
+ GCC_except_table4177
+ GCC_except_table4181
+ GCC_except_table4206
+ GCC_except_table4256
+ GCC_except_table4262
+ GCC_except_table4611
+ GCC_except_table4767
+ GCC_except_table4777
+ GCC_except_table4801
+ GCC_except_table4821
+ GCC_except_table4905
+ GCC_except_table4919
+ GCC_except_table4928
+ GCC_except_table4943
+ GCC_except_table4948
+ GCC_except_table4956
+ GCC_except_table4960
+ GCC_except_table4966
+ GCC_except_table4968
+ GCC_except_table4997
+ GCC_except_table4999
+ GCC_except_table5001
+ GCC_except_table5005
+ GCC_except_table5006
+ GCC_except_table5013
+ GCC_except_table5014
+ GCC_except_table5018
+ GCC_except_table5020
+ GCC_except_table5021
+ GCC_except_table5022
+ GCC_except_table5026
+ GCC_except_table5041
+ GCC_except_table5167
+ GCC_except_table5196
+ GCC_except_table5199
+ GCC_except_table5279
+ GCC_except_table5293
+ GCC_except_table5300
+ GCC_except_table5322
+ GCC_except_table5326
+ GCC_except_table5336
+ GCC_except_table5580
+ GCC_except_table5586
+ GCC_except_table5618
+ GCC_except_table5623
+ GCC_except_table5660
+ GCC_except_table5669
+ GCC_except_table5696
+ GCC_except_table576
+ GCC_except_table5776
+ GCC_except_table5993
+ GCC_except_table6001
+ GCC_except_table6021
+ GCC_except_table6026
+ GCC_except_table6135
+ GCC_except_table6227
+ GCC_except_table6228
+ GCC_except_table6240
+ GCC_except_table6282
+ GCC_except_table6287
+ GCC_except_table6292
+ GCC_except_table631
+ GCC_except_table6324
+ GCC_except_table6419
+ GCC_except_table6456
+ GCC_except_table6459
+ GCC_except_table6482
+ GCC_except_table6494
+ GCC_except_table6666
+ GCC_except_table6701
+ GCC_except_table6752
+ GCC_except_table6807
+ GCC_except_table6830
+ GCC_except_table6871
+ GCC_except_table6881
+ GCC_except_table6891
+ GCC_except_table6931
+ GCC_except_table6938
+ GCC_except_table695
+ GCC_except_table6958
+ GCC_except_table699
+ GCC_except_table7006
+ GCC_except_table703
+ GCC_except_table7088
+ GCC_except_table7089
+ GCC_except_table7090
+ GCC_except_table7091
+ GCC_except_table7092
+ GCC_except_table7097
+ GCC_except_table710
+ GCC_except_table7161
+ GCC_except_table7203
+ GCC_except_table7229
+ GCC_except_table7246
+ GCC_except_table7255
+ GCC_except_table7263
+ GCC_except_table7269
+ GCC_except_table7294
+ GCC_except_table7300
+ GCC_except_table7306
+ GCC_except_table7440
+ GCC_except_table877
+ GCC_except_table895
+ GCC_except_table900
+ OBJC_IVAR_$_CSOpportuneSpeakListener._audioStreamHolding
+ OBJC_IVAR_$_CSVoiceTriggerFileLogger._isExclaveHardware
+ _NSURLIsPurgeableKey
+ _OBJC_CLASS_$_SSRSecureAssetProvider
+ _SSRVoiceRetrainingSecureAssetKey
+ __110-[CSSiriSpeechRecorder speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:]_block_invoke.205
+ __145-[CSSiriSpeechRecorder _speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:errorCodeOverride:underlyingError:]_block_invoke.214
+ __145-[CSSiriSpeechRecorder _speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:errorCodeOverride:underlyingError:]_block_invoke_2.215
+ __50-[CSSiriSpeechRecorder _playPhaticWithCompletion:]_block_invoke.306
+ __50-[CSSpeechManager audioProviderWithContext:error:]_block_invoke.51
+ __52-[CSSpeechManager _setupVoiceTriggerWithCompletion:]_block_invoke.44
+ __56-[CSSiriSpeechRecorder performBlockAfterAlerts:timeout:]_block_invoke.323
+ __64-[CSOpportuneSpeakListener stopListenWithStateReset:completion:]_block_invoke.25
+ __70-[CSSiriSpeechRecorder _startAudioPlaybackRequest:options:completion:]_block_invoke.326
+ __71-[CSSpeechManager activationEventNotificationHandler:event:completion:]_block_invoke.85
+ __71-[CSSpeechManager activationEventNotificationHandler:event:completion:]_block_invoke_2.86
+ __73-[CSSiriSpeechRecorder _performTwoShotPromptForType:withOverride:atTime:]_block_invoke.303
+ __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.111
+ __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.115
+ __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.122
+ __78-[CSSiriSpeechRecorder _speechControllerDidStartRecording:successfully:error:]_block_invoke.202
+ __79-[CSVoiceProfileRetrainManager CSVoiceTriggerEnabledMonitor:didReceiveEnabled:]_block_invoke.18
+ __79-[CSVoiceTriggerFileLogger _logVTResult:metaFilePath:audioFilePath:completion:]_block_invoke.56
+ __79-[CSVoiceTriggerFileLogger _logVTResult:metaFilePath:audioFilePath:completion:]_block_invoke.58
+ __80-[CSSiriSpeechRecorder _speechControllerRequestsOperation:forReason:completion:]_block_invoke.270
+ __84-[CSSiriSpeechRecorder speechControllerLPCMRecordBufferAvailable:buffer:recordedAt:]_block_invoke.234
+ __85-[CSSiriSpeechRecorder endpointer:didDetectHardEndpointAtTime:withMetrics:eventType:]_block_invoke.282
+ __85-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:withSecureAsset:languageCode:]_block_invoke.34
+ __85-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:withSecureAsset:languageCode:]_block_invoke.36
+ __97-[CSSiriSpeechRecorder speechControllerDidDetectVoiceTriggerTwoShot:atTime:wantsAudibleFeedback:]_block_invoke.248
+ __97-[CSSiriSpeechRecorder speechControllerDidDetectVoiceTriggerTwoShot:atTime:wantsAudibleFeedback:]_block_invoke.252
+ __Block_byref_object_copy_.11075
+ __Block_byref_object_copy_.12317
+ __Block_byref_object_copy_.12736
+ __Block_byref_object_copy_.13676
+ __Block_byref_object_copy_.1379
+ __Block_byref_object_copy_.14010
+ __Block_byref_object_copy_.14885
+ __Block_byref_object_copy_.15027
+ __Block_byref_object_copy_.16595
+ __Block_byref_object_copy_.1667
+ __Block_byref_object_copy_.16894
+ __Block_byref_object_copy_.18188
+ __Block_byref_object_copy_.19049
+ __Block_byref_object_copy_.19504
+ __Block_byref_object_copy_.20504
+ __Block_byref_object_copy_.20753
+ __Block_byref_object_copy_.2137
+ __Block_byref_object_copy_.21412
+ __Block_byref_object_copy_.22001
+ __Block_byref_object_copy_.22745
+ __Block_byref_object_copy_.23416
+ __Block_byref_object_copy_.24675
+ __Block_byref_object_copy_.25169
+ __Block_byref_object_copy_.2550
+ __Block_byref_object_copy_.25970
+ __Block_byref_object_copy_.3492
+ __Block_byref_object_copy_.3681
+ __Block_byref_object_copy_.3876
+ __Block_byref_object_copy_.4490
+ __Block_byref_object_copy_.6091
+ __Block_byref_object_copy_.7062
+ __Block_byref_object_copy_.7959
+ __Block_byref_object_copy_.8541
+ __Block_byref_object_copy_.9547
+ __Block_byref_object_dispose_.11076
+ __Block_byref_object_dispose_.12318
+ __Block_byref_object_dispose_.12737
+ __Block_byref_object_dispose_.13677
+ __Block_byref_object_dispose_.1380
+ __Block_byref_object_dispose_.14011
+ __Block_byref_object_dispose_.14886
+ __Block_byref_object_dispose_.15028
+ __Block_byref_object_dispose_.16596
+ __Block_byref_object_dispose_.1668
+ __Block_byref_object_dispose_.16895
+ __Block_byref_object_dispose_.18189
+ __Block_byref_object_dispose_.19050
+ __Block_byref_object_dispose_.19505
+ __Block_byref_object_dispose_.20505
+ __Block_byref_object_dispose_.20754
+ __Block_byref_object_dispose_.2138
+ __Block_byref_object_dispose_.21413
+ __Block_byref_object_dispose_.22002
+ __Block_byref_object_dispose_.22746
+ __Block_byref_object_dispose_.23417
+ __Block_byref_object_dispose_.24676
+ __Block_byref_object_dispose_.25170
+ __Block_byref_object_dispose_.2551
+ __Block_byref_object_dispose_.25971
+ __Block_byref_object_dispose_.3493
+ __Block_byref_object_dispose_.3682
+ __Block_byref_object_dispose_.3877
+ __Block_byref_object_dispose_.4491
+ __Block_byref_object_dispose_.6092
+ __Block_byref_object_dispose_.7063
+ __Block_byref_object_dispose_.7960
+ __Block_byref_object_dispose_.8542
+ __Block_byref_object_dispose_.9548
+ ___68-[CSOpportuneSpeakEventMonitor _notifyStopOpportuneSpeakImmediately]_block_invoke
+ ___68-[CSOpportuneSpeakEventMonitor _notifyStopOpportuneSpeakImmediately]_block_invoke_2
+ ___85-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:withSecureAsset:languageCode:]_block_invoke
+ ___87-[CSVoiceProfileRetrainManager _retrainingVoiceProfile:voiceProfile:asset:secureAsset:]_block_invoke
+ ___87-[CSVoiceProfileRetrainManager triggerVoiceProfileRetrainingWithAsset:withSecureAsset:]_block_invoke
+ __block_literal_global.10.20240
+ __block_literal_global.10.21256
+ __block_literal_global.10.9999
+ __block_literal_global.10024
+ __block_literal_global.10235
+ __block_literal_global.1027
+ __block_literal_global.10461
+ __block_literal_global.10933
+ __block_literal_global.11.3600
+ __block_literal_global.11105
+ __block_literal_global.1123
+ __block_literal_global.11375
+ __block_literal_global.11473
+ __block_literal_global.11595
+ __block_literal_global.117
+ __block_literal_global.11905
+ __block_literal_global.12.11360
+ __block_literal_global.12.17225
+ __block_literal_global.1200
+ __block_literal_global.12058
+ __block_literal_global.12524
+ __block_literal_global.12640
+ __block_literal_global.12868
+ __block_literal_global.13.20343
+ __block_literal_global.13.21257
+ __block_literal_global.13.25090
+ __block_literal_global.132
+ __block_literal_global.13262
+ __block_literal_global.13319
+ __block_literal_global.13753
+ __block_literal_global.13771
+ __block_literal_global.13884
+ __block_literal_global.14409
+ __block_literal_global.14494
+ __block_literal_global.15014
+ __block_literal_global.1506
+ __block_literal_global.15061
+ __block_literal_global.15680
+ __block_literal_global.16.12525
+ __block_literal_global.16.20241
+ __block_literal_global.16.25091
+ __block_literal_global.16.9784
+ __block_literal_global.16147
+ __block_literal_global.16156
+ __block_literal_global.16202
+ __block_literal_global.16217
+ __block_literal_global.16468
+ __block_literal_global.16543
+ __block_literal_global.16655
+ __block_literal_global.17209
+ __block_literal_global.17224
+ __block_literal_global.17281
+ __block_literal_global.173
+ __block_literal_global.17922
+ __block_literal_global.18.13854
+ __block_literal_global.18.18786
+ __block_literal_global.18.20344
+ __block_literal_global.18210
+ __block_literal_global.18583
+ __block_literal_global.18664
+ __block_literal_global.18803
+ __block_literal_global.18916
+ __block_literal_global.18961
+ __block_literal_global.19.20242
+ __block_literal_global.19096
+ __block_literal_global.19389
+ __block_literal_global.19528
+ __block_literal_global.19604
+ __block_literal_global.19803
+ __block_literal_global.1996
+ __block_literal_global.20.12507
+ __block_literal_global.20226
+ __block_literal_global.20239
+ __block_literal_global.20367
+ __block_literal_global.20417
+ __block_literal_global.20452
+ __block_literal_global.20581
+ __block_literal_global.21254
+ __block_literal_global.2159
+ __block_literal_global.21716
+ __block_literal_global.21883
+ __block_literal_global.22.16439
+ __block_literal_global.22.20243
+ __block_literal_global.22032
+ __block_literal_global.22319
+ __block_literal_global.22537
+ __block_literal_global.22623
+ __block_literal_global.2267
+ __block_literal_global.22888
+ __block_literal_global.23656
+ __block_literal_global.2371
+ __block_literal_global.2385
+ __block_literal_global.23990
+ __block_literal_global.24321
+ __block_literal_global.24480
+ __block_literal_global.24532
+ __block_literal_global.24711
+ __block_literal_global.24816
+ __block_literal_global.24949
+ __block_literal_global.25.20244
+ __block_literal_global.25058
+ __block_literal_global.25089
+ __block_literal_global.25766
+ __block_literal_global.25981
+ __block_literal_global.26268
+ __block_literal_global.26281
+ __block_literal_global.2647
+ __block_literal_global.2743
+ __block_literal_global.29.20245
+ __block_literal_global.293
+ __block_literal_global.30.23962
+ __block_literal_global.3001
+ __block_literal_global.31.18772
+ __block_literal_global.3228
+ __block_literal_global.3384
+ __block_literal_global.343.11040
+ __block_literal_global.3552
+ __block_literal_global.3599
+ __block_literal_global.3671
+ __block_literal_global.3915
+ __block_literal_global.4.24481
+ __block_literal_global.44.8647
+ __block_literal_global.4928
+ __block_literal_global.5.26282
+ __block_literal_global.5142
+ __block_literal_global.5403
+ __block_literal_global.5687
+ __block_literal_global.5758
+ __block_literal_global.5783
+ __block_literal_global.596
+ __block_literal_global.6.24706
+ __block_literal_global.60.10454
+ __block_literal_global.6152
+ __block_literal_global.62
+ __block_literal_global.6307
+ __block_literal_global.64
+ __block_literal_global.6594
+ __block_literal_global.677
+ __block_literal_global.7.21255
+ __block_literal_global.718
+ __block_literal_global.742
+ __block_literal_global.8.1180
+ __block_literal_global.8.26283
+ __block_literal_global.8130
+ __block_literal_global.8690
+ __block_literal_global.8742
+ __block_literal_global.8762
+ __block_literal_global.9.20342
+ __block_literal_global.9.24810
+ __block_literal_global.9144
+ __block_literal_global.945
+ __block_literal_global.9658
+ __block_literal_global.9801
+ _block_invoke.enableHeartbeat.10231
+ _compensateChannelDataIfNeeded:receivedNumChannels:.heartbeat.13664
+ _handleAudioChunk:.heartbeat_CORESPEECH_VOICETRIGGER_FIRSTPASS_LPCM_RECORD_BUFFER_AVAILABLE.17856
+ _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.10216
+ _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.17848
+ _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.25452
+ _objc_msgSend$_getSecondPassRejectReasonFromExclaveKeywordResult:speakerDetectionResult:
+ _objc_msgSend$_moveSecureAudioCaptureFrom:withExclaveTimestamp:
+ _objc_msgSend$_notifyStopOpportuneSpeakImmediately
+ _objc_msgSend$_retrainingVoiceProfile:voiceProfile:asset:secureAsset:
+ _objc_msgSend$_runRetrainerWithAssets:withSecureAsset:languageCode:
+ _objc_msgSend$_runVoiceProfileRetrainerWithAsset:withSecureAsset:withLanguageCode:
+ _objc_msgSend$_shouldRecordToFile
+ _objc_msgSend$_syncAvailableSecureCaptures
+ _objc_msgSend$copyItemAtPath:toPath:error:
+ _objc_msgSend$fetchSecureAssetForLocale:withAsset:
+ _objc_msgSend$needRetrainingForExclaveOnly
+ _objc_msgSend$substringFromIndex:
+ _objc_msgSend$triggerVoiceProfileRetrainingWithAsset:withSecureAsset:
+ _remote_device_copy_device_with_uuid
+ _remote_device_copy_product_type
+ _runRetrainerWithAssets:withSecureAsset:languageCode:.onceCleanupToken
+ _uuid_parse
+ sharedController.onceToken.11104
+ sharedController.sharedController.11106
+ sharedHandler.onceToken.1026
+ sharedHandler.onceToken.18582
+ sharedHandler.onceToken.24710
+ sharedHandler.sharedHandler.1028
+ sharedHandler.sharedHandler.18584
+ sharedHandler.sharedHandler.24712
+ sharedHandlerDisabledOnDeviceCompilation.onceToken.24705
+ sharedHandlerDisabledOnDeviceCompilation.sharedHandler.24707
+ sharedInstance._sharedInstance.10934
+ sharedInstance._sharedInstance.12059
+ sharedInstance._sharedInstance.13320
+ sharedInstance._sharedInstance.13885
+ sharedInstance._sharedInstance.16203
+ sharedInstance._sharedInstance.16469
+ sharedInstance._sharedInstance.16544
+ sharedInstance._sharedInstance.18917
+ sharedInstance._sharedInstance.19390
+ sharedInstance._sharedInstance.19605
+ sharedInstance._sharedInstance.22320
+ sharedInstance._sharedInstance.22889
+ sharedInstance._sharedInstance.24533
+ sharedInstance._sharedInstance.25982
+ sharedInstance._sharedInstance.26269
+ sharedInstance._sharedInstance.2648
+ sharedInstance._sharedInstance.3002
+ sharedInstance._sharedInstance.5404
+ sharedInstance._sharedInstance.5759
+ sharedInstance._sharedInstance.6308
+ sharedInstance._sharedInstance.678
+ sharedInstance._sharedInstance.719
+ sharedInstance._sharedInstance.8743
+ sharedInstance.onceToken.10023
+ sharedInstance.onceToken.10932
+ sharedInstance.onceToken.1199
+ sharedInstance.onceToken.12057
+ sharedInstance.onceToken.12639
+ sharedInstance.onceToken.13318
+ sharedInstance.onceToken.13883
+ sharedInstance.onceToken.14408
+ sharedInstance.onceToken.14493
+ sharedInstance.onceToken.15013
+ sharedInstance.onceToken.16201
+ sharedInstance.onceToken.16467
+ sharedInstance.onceToken.16542
+ sharedInstance.onceToken.16654
+ sharedInstance.onceToken.17208
+ sharedInstance.onceToken.17280
+ sharedInstance.onceToken.18802
+ sharedInstance.onceToken.18915
+ sharedInstance.onceToken.19388
+ sharedInstance.onceToken.19603
+ sharedInstance.onceToken.20225
+ sharedInstance.onceToken.20366
+ sharedInstance.onceToken.20451
+ sharedInstance.onceToken.20580
+ sharedInstance.onceToken.21715
+ sharedInstance.onceToken.21882
+ sharedInstance.onceToken.22031
+ sharedInstance.onceToken.22318
+ sharedInstance.onceToken.22622
+ sharedInstance.onceToken.22887
+ sharedInstance.onceToken.24320
+ sharedInstance.onceToken.24531
+ sharedInstance.onceToken.25765
+ sharedInstance.onceToken.25980
+ sharedInstance.onceToken.26267
+ sharedInstance.onceToken.2646
+ sharedInstance.onceToken.2742
+ sharedInstance.onceToken.3000
+ sharedInstance.onceToken.3383
+ sharedInstance.onceToken.4927
+ sharedInstance.onceToken.5141
+ sharedInstance.onceToken.5402
+ sharedInstance.onceToken.5757
+ sharedInstance.onceToken.595
+ sharedInstance.onceToken.6306
+ sharedInstance.onceToken.676
+ sharedInstance.onceToken.717
+ sharedInstance.onceToken.8741
+ sharedInstance.onceToken.9800
+ sharedInstance.sSharedInstance.17282
+ sharedInstance.sharedInstance.12641
+ sharedInstance.sharedInstance.14495
+ sharedInstance.sharedInstance.17210
+ sharedInstance.sharedInstance.18804
+ sharedInstance.sharedInstance.20227
+ sharedInstance.sharedInstance.20453
+ sharedInstance.sharedInstance.21884
+ sharedInstance.sharedInstance.22033
+ sharedInstance.sharedInstance.25767
+ sharedInstance.sharedInstance.3385
+ sharedInstance.sharedInstance.4929
+ sharedInstance.sharedInstance.5143
+ sharedInstance.sharedManager.24322
+ sharedInstance.sharedPolicy.1201
+ sharedInstance.sharedPolicy.20368
+ sharedInstance.sharedPolicy.22624
+ sharedInstance.sharedProvider.21717
+ sharedManager.onceToken.16146
+ sharedManager.onceToken.18209
+ sharedManager.onceToken.5782
+ sharedManager.onceToken.6151
+ sharedManager.onceToken.6593
+ sharedManager.sharedManager.16148
+ sharedManager.sharedManager.5784
+ sharedManager.sharedManager.6153
+ sharedManager.sharedManager.6595
+ sharedMonitor.onceToken.19527
+ sharedMonitor.sharedMonitor.19529
+ sharedService.onceToken.15060
+ sharedService.onceToken.23989
+ sharedService.sharedService.23991
- -[CSOpportuneSpeakEventMonitor _notifyStopOpportuneSpeakWithDelay:]
- -[CSVoiceProfileRetrainManager _retrainingVoiceProfile:voiceProfile:asset:]
- -[CSVoiceProfileRetrainManager _runRetrainerWithAssets:languageCode:]
- -[CSVoiceProfileRetrainManager _runVoiceProfileRetrainerWithAsset:withLanguageCode:]
- -[CSVoiceProfileRetrainManager triggerVoiceProfileRetrainingWithAsset:]
- AudioConverterFillComplexBuffer_BlockInvoke.24902
- GCC_except_table1212
- GCC_except_table1226
- GCC_except_table1433
- GCC_except_table1498
- GCC_except_table1522
- GCC_except_table1526
- GCC_except_table1542
- GCC_except_table1545
- GCC_except_table1569
- GCC_except_table1576
- GCC_except_table1585
- GCC_except_table1684
- GCC_except_table1686
- GCC_except_table1688
- GCC_except_table1694
- GCC_except_table172
- GCC_except_table1752
- GCC_except_table1778
- GCC_except_table1784
- GCC_except_table1865
- GCC_except_table1887
- GCC_except_table1991
- GCC_except_table200
- GCC_except_table2127
- GCC_except_table2130
- GCC_except_table2133
- GCC_except_table2150
- GCC_except_table2158
- GCC_except_table2161
- GCC_except_table2164
- GCC_except_table2288
- GCC_except_table2299
- GCC_except_table2317
- GCC_except_table2450
- GCC_except_table248
- GCC_except_table2507
- GCC_except_table2519
- GCC_except_table2550
- GCC_except_table2573
- GCC_except_table2584
- GCC_except_table2618
- GCC_except_table2619
- GCC_except_table2620
- GCC_except_table2621
- GCC_except_table2622
- GCC_except_table2629
- GCC_except_table2632
- GCC_except_table2633
- GCC_except_table2647
- GCC_except_table2653
- GCC_except_table2655
- GCC_except_table2656
- GCC_except_table2680
- GCC_except_table271
- GCC_except_table274
- GCC_except_table2943
- GCC_except_table3017
- GCC_except_table3054
- GCC_except_table3081
- GCC_except_table3084
- GCC_except_table3087
- GCC_except_table3118
- GCC_except_table3178
- GCC_except_table3348
- GCC_except_table3374
- GCC_except_table3436
- GCC_except_table3437
- GCC_except_table3439
- GCC_except_table3457
- GCC_except_table3459
- GCC_except_table3461
- GCC_except_table3463
- GCC_except_table3465
- GCC_except_table3467
- GCC_except_table3469
- GCC_except_table3480
- GCC_except_table3483
- GCC_except_table3490
- GCC_except_table3492
- GCC_except_table3494
- GCC_except_table3496
- GCC_except_table3498
- GCC_except_table3500
- GCC_except_table3502
- GCC_except_table3513
- GCC_except_table3514
- GCC_except_table3516
- GCC_except_table3529
- GCC_except_table3535
- GCC_except_table3536
- GCC_except_table3537
- GCC_except_table3643
- GCC_except_table3667
- GCC_except_table3727
- GCC_except_table374
- GCC_except_table3743
- GCC_except_table3764
- GCC_except_table3856
- GCC_except_table4105
- GCC_except_table4158
- GCC_except_table4159
- GCC_except_table4163
- GCC_except_table4166
- GCC_except_table4195
- GCC_except_table4245
- GCC_except_table4251
- GCC_except_table4600
- GCC_except_table4756
- GCC_except_table4766
- GCC_except_table4790
- GCC_except_table4810
- GCC_except_table4894
- GCC_except_table4908
- GCC_except_table4917
- GCC_except_table4926
- GCC_except_table4932
- GCC_except_table4934
- GCC_except_table4949
- GCC_except_table4955
- GCC_except_table4957
- GCC_except_table4975
- GCC_except_table4981
- GCC_except_table4988
- GCC_except_table4990
- GCC_except_table4993
- GCC_except_table4994
- GCC_except_table4995
- GCC_except_table4998
- GCC_except_table5002
- GCC_except_table5007
- GCC_except_table5010
- GCC_except_table5011
- GCC_except_table5030
- GCC_except_table5156
- GCC_except_table5185
- GCC_except_table5188
- GCC_except_table5268
- GCC_except_table5282
- GCC_except_table5289
- GCC_except_table5311
- GCC_except_table5315
- GCC_except_table5325
- GCC_except_table5569
- GCC_except_table5575
- GCC_except_table5607
- GCC_except_table5612
- GCC_except_table5649
- GCC_except_table5658
- GCC_except_table5685
- GCC_except_table574
- GCC_except_table5765
- GCC_except_table5982
- GCC_except_table5990
- GCC_except_table6010
- GCC_except_table6015
- GCC_except_table6124
- GCC_except_table6205
- GCC_except_table6206
- GCC_except_table6229
- GCC_except_table6260
- GCC_except_table6276
- GCC_except_table6281
- GCC_except_table629
- GCC_except_table6313
- GCC_except_table6408
- GCC_except_table6434
- GCC_except_table6448
- GCC_except_table6471
- GCC_except_table6483
- GCC_except_table6655
- GCC_except_table6690
- GCC_except_table6741
- GCC_except_table6796
- GCC_except_table6819
- GCC_except_table6860
- GCC_except_table6870
- GCC_except_table6880
- GCC_except_table6920
- GCC_except_table6927
- GCC_except_table693
- GCC_except_table6947
- GCC_except_table697
- GCC_except_table6995
- GCC_except_table701
- GCC_except_table7077
- GCC_except_table7078
- GCC_except_table7079
- GCC_except_table708
- GCC_except_table7080
- GCC_except_table7081
- GCC_except_table7086
- GCC_except_table7150
- GCC_except_table7192
- GCC_except_table7218
- GCC_except_table7235
- GCC_except_table7241
- GCC_except_table7244
- GCC_except_table7258
- GCC_except_table7283
- GCC_except_table7289
- GCC_except_table7295
- GCC_except_table7429
- GCC_except_table875
- GCC_except_table893
- GCC_except_table898
- __110-[CSSiriSpeechRecorder speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:]_block_invoke.202
- __145-[CSSiriSpeechRecorder _speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:errorCodeOverride:underlyingError:]_block_invoke.211
- __145-[CSSiriSpeechRecorder _speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:errorCodeOverride:underlyingError:]_block_invoke_2.212
- __50-[CSSiriSpeechRecorder _playPhaticWithCompletion:]_block_invoke.303
- __50-[CSSpeechManager audioProviderWithContext:error:]_block_invoke.50
- __52-[CSSpeechManager _setupVoiceTriggerWithCompletion:]_block_invoke.43
- __56-[CSSiriSpeechRecorder performBlockAfterAlerts:timeout:]_block_invoke.320
- __64-[CSOpportuneSpeakListener stopListenWithStateReset:completion:]_block_invoke.21
- __69-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:languageCode:]_block_invoke.34
- __69-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:languageCode:]_block_invoke.36
- __70-[CSSiriSpeechRecorder _startAudioPlaybackRequest:options:completion:]_block_invoke.323
- __71-[CSSpeechManager activationEventNotificationHandler:event:completion:]_block_invoke.84
- __71-[CSSpeechManager activationEventNotificationHandler:event:completion:]_block_invoke_2.85
- __73-[CSSiriSpeechRecorder _performTwoShotPromptForType:withOverride:atTime:]_block_invoke.300
- __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.108
- __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.112
- __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.119
- __78-[CSSiriSpeechRecorder _speechControllerDidStartRecording:successfully:error:]_block_invoke.199
- __79-[CSVoiceProfileRetrainManager CSVoiceTriggerEnabledMonitor:didReceiveEnabled:]_block_invoke.17
- __80-[CSSiriSpeechRecorder _speechControllerRequestsOperation:forReason:completion:]_block_invoke.267
- __84-[CSSiriSpeechRecorder speechControllerLPCMRecordBufferAvailable:buffer:recordedAt:]_block_invoke.231
- __85-[CSSiriSpeechRecorder endpointer:didDetectHardEndpointAtTime:withMetrics:eventType:]_block_invoke.279
- __97-[CSSiriSpeechRecorder speechControllerDidDetectVoiceTriggerTwoShot:atTime:wantsAudibleFeedback:]_block_invoke.245
- __97-[CSSiriSpeechRecorder speechControllerDidDetectVoiceTriggerTwoShot:atTime:wantsAudibleFeedback:]_block_invoke.249
- __Block_byref_object_copy_.11042
- __Block_byref_object_copy_.12285
- __Block_byref_object_copy_.12704
- __Block_byref_object_copy_.13648
- __Block_byref_object_copy_.1376
- __Block_byref_object_copy_.13983
- __Block_byref_object_copy_.14859
- __Block_byref_object_copy_.15001
- __Block_byref_object_copy_.16569
- __Block_byref_object_copy_.1664
- __Block_byref_object_copy_.16865
- __Block_byref_object_copy_.18155
- __Block_byref_object_copy_.19017
- __Block_byref_object_copy_.19474
- __Block_byref_object_copy_.20474
- __Block_byref_object_copy_.20723
- __Block_byref_object_copy_.21382
- __Block_byref_object_copy_.2140
- __Block_byref_object_copy_.21971
- __Block_byref_object_copy_.22716
- __Block_byref_object_copy_.23391
- __Block_byref_object_copy_.24647
- __Block_byref_object_copy_.25141
- __Block_byref_object_copy_.2553
- __Block_byref_object_copy_.25943
- __Block_byref_object_copy_.3495
- __Block_byref_object_copy_.3684
- __Block_byref_object_copy_.3877
- __Block_byref_object_copy_.4480
- __Block_byref_object_copy_.6084
- __Block_byref_object_copy_.7051
- __Block_byref_object_copy_.7947
- __Block_byref_object_copy_.8530
- __Block_byref_object_copy_.9536
- __Block_byref_object_dispose_.11043
- __Block_byref_object_dispose_.12286
- __Block_byref_object_dispose_.12705
- __Block_byref_object_dispose_.13649
- __Block_byref_object_dispose_.1377
- __Block_byref_object_dispose_.13984
- __Block_byref_object_dispose_.14860
- __Block_byref_object_dispose_.15002
- __Block_byref_object_dispose_.16570
- __Block_byref_object_dispose_.1665
- __Block_byref_object_dispose_.16866
- __Block_byref_object_dispose_.18156
- __Block_byref_object_dispose_.19018
- __Block_byref_object_dispose_.19475
- __Block_byref_object_dispose_.20475
- __Block_byref_object_dispose_.20724
- __Block_byref_object_dispose_.21383
- __Block_byref_object_dispose_.2141
- __Block_byref_object_dispose_.21972
- __Block_byref_object_dispose_.22717
- __Block_byref_object_dispose_.23392
- __Block_byref_object_dispose_.24648
- __Block_byref_object_dispose_.25142
- __Block_byref_object_dispose_.2554
- __Block_byref_object_dispose_.25944
- __Block_byref_object_dispose_.3496
- __Block_byref_object_dispose_.3685
- __Block_byref_object_dispose_.3878
- __Block_byref_object_dispose_.4481
- __Block_byref_object_dispose_.6085
- __Block_byref_object_dispose_.7052
- __Block_byref_object_dispose_.7948
- __Block_byref_object_dispose_.8531
- __Block_byref_object_dispose_.9537
- ___67-[CSOpportuneSpeakEventMonitor _notifyStopOpportuneSpeakWithDelay:]_block_invoke
- ___67-[CSOpportuneSpeakEventMonitor _notifyStopOpportuneSpeakWithDelay:]_block_invoke_2
- ___69-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:languageCode:]_block_invoke
- ___71-[CSVoiceProfileRetrainManager triggerVoiceProfileRetrainingWithAsset:]_block_invoke
- ___75-[CSVoiceProfileRetrainManager _retrainingVoiceProfile:voiceProfile:asset:]_block_invoke
- __block_literal_global.10.20210
- __block_literal_global.10.21226
- __block_literal_global.10.9990
- __block_literal_global.10015
- __block_literal_global.10226
- __block_literal_global.1024
- __block_literal_global.10442
- __block_literal_global.10901
- __block_literal_global.11.3603
- __block_literal_global.11072
- __block_literal_global.1120
- __block_literal_global.11342
- __block_literal_global.114
- __block_literal_global.11440
- __block_literal_global.11562
- __block_literal_global.11872
- __block_literal_global.1197
- __block_literal_global.12.11327
- __block_literal_global.12.17198
- __block_literal_global.12024
- __block_literal_global.12492
- __block_literal_global.12608
- __block_literal_global.12836
- __block_literal_global.129
- __block_literal_global.13.20313
- __block_literal_global.13.21227
- __block_literal_global.13.25062
- __block_literal_global.13233
- __block_literal_global.13290
- __block_literal_global.13726
- __block_literal_global.13744
- __block_literal_global.13857
- __block_literal_global.14382
- __block_literal_global.14467
- __block_literal_global.14988
- __block_literal_global.1503
- __block_literal_global.15035
- __block_literal_global.15655
- __block_literal_global.16.12493
- __block_literal_global.16.20211
- __block_literal_global.16.25063
- __block_literal_global.16.9775
- __block_literal_global.16123
- __block_literal_global.16132
- __block_literal_global.16178
- __block_literal_global.16193
- __block_literal_global.16444
- __block_literal_global.16519
- __block_literal_global.16629
- __block_literal_global.170
- __block_literal_global.17182
- __block_literal_global.17197
- __block_literal_global.17254
- __block_literal_global.17889
- __block_literal_global.18.13827
- __block_literal_global.18.18754
- __block_literal_global.18.20314
- __block_literal_global.18177
- __block_literal_global.18551
- __block_literal_global.18632
- __block_literal_global.18771
- __block_literal_global.18884
- __block_literal_global.18929
- __block_literal_global.19.20212
- __block_literal_global.19065
- __block_literal_global.19358
- __block_literal_global.19498
- __block_literal_global.19574
- __block_literal_global.19773
- __block_literal_global.1999
- __block_literal_global.20.12475
- __block_literal_global.20196
- __block_literal_global.20209
- __block_literal_global.20337
- __block_literal_global.20387
- __block_literal_global.20422
- __block_literal_global.20551
- __block_literal_global.21224
- __block_literal_global.2162
- __block_literal_global.21686
- __block_literal_global.21853
- __block_literal_global.22.16415
- __block_literal_global.22.20213
- __block_literal_global.22002
- __block_literal_global.22290
- __block_literal_global.22508
- __block_literal_global.22594
- __block_literal_global.2270
- __block_literal_global.22857
- __block_literal_global.23639
- __block_literal_global.2374
- __block_literal_global.2388
- __block_literal_global.23962
- __block_literal_global.24293
- __block_literal_global.24452
- __block_literal_global.24504
- __block_literal_global.24683
- __block_literal_global.24788
- __block_literal_global.24921
- __block_literal_global.25.20214
- __block_literal_global.25030
- __block_literal_global.25061
- __block_literal_global.25738
- __block_literal_global.25954
- __block_literal_global.26241
- __block_literal_global.26254
- __block_literal_global.2650
- __block_literal_global.2746
- __block_literal_global.29.20215
- __block_literal_global.290
- __block_literal_global.30.23934
- __block_literal_global.3004
- __block_literal_global.31.18740
- __block_literal_global.3231
- __block_literal_global.3387
- __block_literal_global.343.11007
- __block_literal_global.3555
- __block_literal_global.3602
- __block_literal_global.3674
- __block_literal_global.3916
- __block_literal_global.4.24453
- __block_literal_global.44.8636
- __block_literal_global.4919
- __block_literal_global.5.26255
- __block_literal_global.50.10435
- __block_literal_global.5133
- __block_literal_global.52
- __block_literal_global.5394
- __block_literal_global.54
- __block_literal_global.5678
- __block_literal_global.5749
- __block_literal_global.5774
- __block_literal_global.593
- __block_literal_global.6.24678
- __block_literal_global.6143
- __block_literal_global.6298
- __block_literal_global.6585
- __block_literal_global.674
- __block_literal_global.7.21225
- __block_literal_global.715
- __block_literal_global.739
- __block_literal_global.8.1177
- __block_literal_global.8.26256
- __block_literal_global.8118
- __block_literal_global.8679
- __block_literal_global.8731
- __block_literal_global.8751
- __block_literal_global.9.20312
- __block_literal_global.9.24782
- __block_literal_global.9132
- __block_literal_global.942
- __block_literal_global.9648
- __block_literal_global.9792
- _block_invoke.enableHeartbeat.10222
- _compensateChannelDataIfNeeded:receivedNumChannels:.heartbeat.13636
- _handleAudioChunk:.heartbeat_CORESPEECH_VOICETRIGGER_FIRSTPASS_LPCM_RECORD_BUFFER_AVAILABLE.17823
- _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.10207
- _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.17815
- _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.25424
- _objc_msgSend$_notifyStopOpportuneSpeakWithDelay:
- _objc_msgSend$_retrainingVoiceProfile:voiceProfile:asset:
- _objc_msgSend$_runRetrainerWithAssets:languageCode:
- _objc_msgSend$_runVoiceProfileRetrainerWithAsset:withLanguageCode:
- _objc_msgSend$triggerVoiceProfileRetrainingWithAsset:
- _runRetrainerWithAssets:languageCode:.onceCleanupToken
- sharedController.onceToken.11071
- sharedController.sharedController.11073
- sharedHandler.onceToken.1023
- sharedHandler.onceToken.18550
- sharedHandler.onceToken.24682
- sharedHandler.sharedHandler.1025
- sharedHandler.sharedHandler.18552
- sharedHandler.sharedHandler.24684
- sharedHandlerDisabledOnDeviceCompilation.onceToken.24677
- sharedHandlerDisabledOnDeviceCompilation.sharedHandler.24679
- sharedInstance._sharedInstance.10902
- sharedInstance._sharedInstance.12025
- sharedInstance._sharedInstance.13291
- sharedInstance._sharedInstance.13858
- sharedInstance._sharedInstance.16179
- sharedInstance._sharedInstance.16445
- sharedInstance._sharedInstance.16520
- sharedInstance._sharedInstance.18885
- sharedInstance._sharedInstance.19359
- sharedInstance._sharedInstance.19575
- sharedInstance._sharedInstance.22291
- sharedInstance._sharedInstance.22858
- sharedInstance._sharedInstance.24505
- sharedInstance._sharedInstance.25955
- sharedInstance._sharedInstance.26242
- sharedInstance._sharedInstance.2651
- sharedInstance._sharedInstance.3005
- sharedInstance._sharedInstance.5395
- sharedInstance._sharedInstance.5750
- sharedInstance._sharedInstance.6299
- sharedInstance._sharedInstance.675
- sharedInstance._sharedInstance.716
- sharedInstance._sharedInstance.8732
- sharedInstance.onceToken.10014
- sharedInstance.onceToken.10900
- sharedInstance.onceToken.1196
- sharedInstance.onceToken.12023
- sharedInstance.onceToken.12607
- sharedInstance.onceToken.13289
- sharedInstance.onceToken.13856
- sharedInstance.onceToken.14381
- sharedInstance.onceToken.14466
- sharedInstance.onceToken.14987
- sharedInstance.onceToken.16177
- sharedInstance.onceToken.16443
- sharedInstance.onceToken.16518
- sharedInstance.onceToken.16628
- sharedInstance.onceToken.17181
- sharedInstance.onceToken.17253
- sharedInstance.onceToken.18770
- sharedInstance.onceToken.18883
- sharedInstance.onceToken.19357
- sharedInstance.onceToken.19573
- sharedInstance.onceToken.20195
- sharedInstance.onceToken.20336
- sharedInstance.onceToken.20421
- sharedInstance.onceToken.20550
- sharedInstance.onceToken.21685
- sharedInstance.onceToken.21852
- sharedInstance.onceToken.22001
- sharedInstance.onceToken.22289
- sharedInstance.onceToken.22593
- sharedInstance.onceToken.22856
- sharedInstance.onceToken.24292
- sharedInstance.onceToken.24503
- sharedInstance.onceToken.25737
- sharedInstance.onceToken.25953
- sharedInstance.onceToken.26240
- sharedInstance.onceToken.2649
- sharedInstance.onceToken.2745
- sharedInstance.onceToken.3003
- sharedInstance.onceToken.3386
- sharedInstance.onceToken.4918
- sharedInstance.onceToken.5132
- sharedInstance.onceToken.5393
- sharedInstance.onceToken.5748
- sharedInstance.onceToken.592
- sharedInstance.onceToken.6297
- sharedInstance.onceToken.673
- sharedInstance.onceToken.714
- sharedInstance.onceToken.8730
- sharedInstance.onceToken.9791
- sharedInstance.sSharedInstance.17255
- sharedInstance.sharedInstance.12609
- sharedInstance.sharedInstance.14468
- sharedInstance.sharedInstance.17183
- sharedInstance.sharedInstance.18772
- sharedInstance.sharedInstance.20197
- sharedInstance.sharedInstance.20423
- sharedInstance.sharedInstance.21854
- sharedInstance.sharedInstance.22003
- sharedInstance.sharedInstance.25739
- sharedInstance.sharedInstance.3388
- sharedInstance.sharedInstance.4920
- sharedInstance.sharedInstance.5134
- sharedInstance.sharedManager.24294
- sharedInstance.sharedPolicy.1198
- sharedInstance.sharedPolicy.20338
- sharedInstance.sharedPolicy.22595
- sharedInstance.sharedProvider.21687
- sharedManager.onceToken.16122
- sharedManager.onceToken.18176
- sharedManager.onceToken.5773
- sharedManager.onceToken.6142
- sharedManager.onceToken.6584
- sharedManager.sharedManager.16124
- sharedManager.sharedManager.5775
- sharedManager.sharedManager.6144
- sharedManager.sharedManager.6586
- sharedMonitor.onceToken.19497
- sharedMonitor.sharedMonitor.19499
- sharedService.onceToken.15034
- sharedService.onceToken.23961
- sharedService.sharedService.23963

```
