## CoreSpeech

> `/System/Library/PrivateFrameworks/CoreSpeech.framework/Versions/A/CoreSpeech`

```diff

-3515.11.1.0.0
-  __TEXT.__text: 0x14d3f4
-  __TEXT.__auth_stubs: 0x1850
-  __TEXT.__objc_methlist: 0x13620
-  __TEXT.__const: 0x584
+3520.89.2.14.1
+  __TEXT.__text: 0x154440
+  __TEXT.__auth_stubs: 0x17f0
+  __TEXT.__objc_methlist: 0x13610
+  __TEXT.__const: 0x3fc
   __TEXT.__dlopen_cstrs: 0x4e
-  __TEXT.__gcc_except_tab: 0x3c54
-  __TEXT.__cstring: 0x2420f
-  __TEXT.__oslogstring: 0x1d2fa
-  __TEXT.__unwind_info: 0x49a8
-  __TEXT.__objc_classname: 0x2d54
-  __TEXT.__objc_methname: 0x35591
-  __TEXT.__objc_methtype: 0x714d
-  __TEXT.__objc_stubs: 0x1a2a0
-  __DATA_CONST.__got: 0x1828
-  __DATA_CONST.__const: 0xcc8
-  __DATA_CONST.__objc_classlist: 0x818
+  __TEXT.__gcc_except_tab: 0x3acc
+  __TEXT.__cstring: 0x2426c
+  __TEXT.__oslogstring: 0x1d258
+  __TEXT.__unwind_info: 0x5910
+  __TEXT.__objc_classname: 0x2cce
+  __TEXT.__objc_methname: 0x35c06
+  __TEXT.__objc_methtype: 0x71ba
+  __TEXT.__objc_stubs: 0x1a400
+  __DATA_CONST.__got: 0x1830
+  __DATA_CONST.__const: 0xce0
+  __DATA_CONST.__objc_classlist: 0x7f0
   __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x460
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9fb0
-  __DATA_CONST.__objc_protorefs: 0xa8
-  __DATA_CONST.__objc_superrefs: 0x648
+  __DATA_CONST.__objc_selrefs: 0xa080
+  __DATA_CONST.__objc_protorefs: 0xa0
+  __DATA_CONST.__objc_superrefs: 0x628
   __DATA_CONST.__objc_arraydata: 0x3f0
-  __AUTH_CONST.__auth_got: 0xc40
+  __AUTH_CONST.__auth_got: 0xc10
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x5710
-  __AUTH_CONST.__cfstring: 0x8f80
-  __AUTH_CONST.__objc_const: 0x1ef68
-  __AUTH_CONST.__objc_intobj: 0x8e8
+  __AUTH_CONST.__const: 0x5780
+  __AUTH_CONST.__cfstring: 0x9020
+  __AUTH_CONST.__objc_const: 0x1eb50
+  __AUTH_CONST.__objc_intobj: 0x900
   __AUTH_CONST.__objc_doubleobj: 0x90
   __AUTH_CONST.__objc_dictobj: 0x3e8
-  __AUTH_CONST.__objc_floatobj: 0x4a0
+  __AUTH_CONST.__objc_floatobj: 0x4d0
   __AUTH_CONST.__objc_arrayobj: 0xf0
-  __AUTH.__objc_data: 0x3cf0
-  __DATA.__objc_ivar: 0x17e0
+  __AUTH.__objc_data: 0x3c50
+  __DATA.__objc_ivar: 0x17b0
   __DATA.__data: 0x3410
-  __DATA.__bss: 0x600
+  __DATA.__bss: 0x5f0
   __DATA.__common: 0x10
-  __DATA_DIRTY.__objc_data: 0x1400
+  __DATA_DIRTY.__objc_data: 0x1310
   __DATA_DIRTY.__data: 0xc0
-  __DATA_DIRTY.__bss: 0x108
+  __DATA_DIRTY.__bss: 0x100
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: B5029E6A-CA7F-3BE0-816B-D099C82C747A
-  Functions: 7589
-  Symbols:   17259
+  UUID: 73FFF0AE-EA9F-3FD4-8453-04AAB9D12757
+  Functions: 7582
+  Symbols:   17216
   CStrings:  0
 
Symbols:
+ +[CSAttendingOptions optionForFlexibleFollowupWithAudioRecordType:deviceId:startAttendingSampleCount:]
+ +[CSEndpointerAssetManager _getOEPAssetWithLanguage:withOEPEntitledAssetManager:]
+ +[CSVoiceTriggerFileLogger deleteAllOnDeviceSMRAudioLogs]
+ +[CSVoiceTriggerFileLogger pruneOnDeviceSMRAudioLogs]
+ -[CSAsset(SpeakerRecognition) inRequestReferenceAudioLengthInSecs]
+ -[CSAsset(SpeakerRecognition) inRequestSegmentLengthInSecs]
+ -[CSAsset(SpeakerRecognition) inRequestSegmentSpkrIdScoreThreshold]
+ -[CSAsset(SpeakerRecognition) invocationUserMinAudioDurationRequired]
+ -[CSAsset(SpeakerRecognition) invocationUserThreshold]
+ -[CSAttendingOptions initWithAttendingType:startAttendingHostTime:startAttendingSampleCount:useVAD:useOwnVoiceVAD:useBoron:startOfSpeechThresholdInMs:prependAudioDuration:timeoutThresholdInSec:triggerType:audioStreamHoldingDurationInSec:audioRecordType:deviceId:attendingListeningType:pauseDurationThreshold:maxPauseDelay:]
+ -[CSAttendingOptions startAttendingSampleCount]
+ -[CSBuiltInVoiceTrigger _hasHearstRoutedAndNotInSplitterOrJarvisRouted]
+ -[CSConnectionListener _notifyDelegateOfNewConnection:]
+ -[CSConnectionListener _notifyDelegateOfRemovedConnection:]
+ -[CSConnectionListener delegate]
+ -[CSConnectionListener initWithMachService:withServiceInterface:withServiceObject:withDelegateInterface:queue:delegate:]
+ -[CSConnectionListener initWithXpcListener:withMachService:withServiceInterface:withServiceObject:withDelegateInterface:queue:delegate:]
+ -[CSConnectionListener notifyRemoteParameter:WithBlock:]
+ -[CSEndpointerAssetManager _resetAndGetOEPAssetsWithLanguage:]
+ -[CSEndpointerAssetManager oepEntitledAssetManager]
+ -[CSEndpointerAssetManager setOepEntitledAssetManager:]
+ -[CSEndpointerXPCClient setIsStoppingWithHTTMode:]
+ -[CSSiriAudioPlaybackService _injectSessionsByRequest:]
+ -[CSSiriAudioPlaybackService _updateRequest:volume:fadeDuration:completion:]
+ -[CSSiriAudioPlaybackService updateRequest:volume:fadeDuration:completion:]
+ -[CSSiriAudioPlaybackSessionImplAVAudioPlayerBased updateVolume:fadeDuration:completion:]
+ -[CSSiriAudioPlaybackSessionImplAVPlayerBased updateVolume:fadeDuration:completion:]
+ -[CSSiriSpeechRecordingContext shouldUseLocalFileWriter]
+ -[CSSpeechController setIsStoppingWithHTTMode:]
+ -[CSVoiceTriggerAPModeSuspendPolicyIOS CSAudioStreamActivityMonitorDelegate:hasNonVoiceTriggerStreamsActive:audioProviderUUID:]
+ -[CSVoiceTriggerAPModeSuspendPolicyIOS hasNonVoiceTriggerStreamsOrStreamHoldersActive]
+ -[CSVoiceTriggerAPModeSuspendPolicyIOS setHasNonVoiceTriggerStreamsOrStreamHoldersActive:]
+ -[CSVoiceTriggerFileLogger _geckoLoggingMode]
+ -[CSVoiceTriggerFileLogger _shouldLogGeckoEvent:]
+ -[CSVoiceTriggerFileLogger _shouldSyncToCompanion]
+ -[CSVoiceTriggerFileLogger initWithSpeechManager:fileLoggingEnabled:]
+ -[CSVoiceTriggerFirstPassHearstAP _transitHearstAPEnable:withAudioProviderUUID:]
+ -[CSVoiceTriggerHearstAPEnabledPolicy .cxx_destruct]
+ -[CSVoiceTriggerHearstAPEnabledPolicy CSAudioStreamActivityMonitorDelegate:hasNonVoiceTriggerStreamsActive:audioProviderUUID:]
+ -[CSVoiceTriggerHearstAPEnabledPolicy _fetchAudioProviderUUID]
+ -[CSVoiceTriggerHearstAPEnabledPolicy hasNonVoiceTriggerStreamsActive]
+ -[CSVoiceTriggerHearstAPEnabledPolicy isEnabledAndFetchAudioProviderUUID]
+ -[CSVoiceTriggerHearstAPEnabledPolicy nonVoiceTriggerStreamAudioProviderUUIDs]
+ -[CSVoiceTriggerHearstAPEnabledPolicy setHasNonVoiceTriggerStreamsActive:]
+ -[CSVoiceTriggerHearstAPEnabledPolicy setNonVoiceTriggerStreamAudioProviderUUIDs:]
+ -[CSVoiceTriggerHearstAPEnabledPolicy setVoiceTriggerHearstAPEnabledPolicyCallback:]
+ -[CSVoiceTriggerJarvisAPEnabledPolicy CSAudioStreamActivityMonitorDelegate:hasNonVoiceTriggerStreamsActive:audioProviderUUID:]
+ -[CSVoiceTriggerJarvisAPEnabledPolicy hasNonVoiceTriggerStreamsOrStreamHoldersActive]
+ -[CSVoiceTriggerJarvisAPEnabledPolicy setHasNonVoiceTriggerStreamsOrStreamHoldersActive:]
+ GCC_except_table1217
+ GCC_except_table1231
+ GCC_except_table1438
+ GCC_except_table1504
+ GCC_except_table1532
+ GCC_except_table1548
+ GCC_except_table1551
+ GCC_except_table1576
+ GCC_except_table1583
+ GCC_except_table1592
+ GCC_except_table1693
+ GCC_except_table1695
+ GCC_except_table1701
+ GCC_except_table1761
+ GCC_except_table1787
+ GCC_except_table1793
+ GCC_except_table1874
+ GCC_except_table1896
+ GCC_except_table2000
+ GCC_except_table2136
+ GCC_except_table2139
+ GCC_except_table2142
+ GCC_except_table2147
+ GCC_except_table2159
+ GCC_except_table2164
+ GCC_except_table2167
+ GCC_except_table2170
+ GCC_except_table2173
+ GCC_except_table2297
+ GCC_except_table2302
+ GCC_except_table2308
+ GCC_except_table2326
+ GCC_except_table2457
+ GCC_except_table2514
+ GCC_except_table2526
+ GCC_except_table2557
+ GCC_except_table2582
+ GCC_except_table2593
+ GCC_except_table2628
+ GCC_except_table2629
+ GCC_except_table2630
+ GCC_except_table2635
+ GCC_except_table2641
+ GCC_except_table2645
+ GCC_except_table2646
+ GCC_except_table2655
+ GCC_except_table2663
+ GCC_except_table2664
+ GCC_except_table2692
+ GCC_except_table2960
+ GCC_except_table3034
+ GCC_except_table3071
+ GCC_except_table3098
+ GCC_except_table3101
+ GCC_except_table3104
+ GCC_except_table3135
+ GCC_except_table3195
+ GCC_except_table3366
+ GCC_except_table3392
+ GCC_except_table3454
+ GCC_except_table3455
+ GCC_except_table3457
+ GCC_except_table3459
+ GCC_except_table3475
+ GCC_except_table3479
+ GCC_except_table3481
+ GCC_except_table3483
+ GCC_except_table3487
+ GCC_except_table3490
+ GCC_except_table3498
+ GCC_except_table3514
+ GCC_except_table3516
+ GCC_except_table3524
+ GCC_except_table3528
+ GCC_except_table3530
+ GCC_except_table3531
+ GCC_except_table3532
+ GCC_except_table3533
+ GCC_except_table3535
+ GCC_except_table3536
+ GCC_except_table3538
+ GCC_except_table3547
+ GCC_except_table3552
+ GCC_except_table3553
+ GCC_except_table3554
+ GCC_except_table3555
+ GCC_except_table3661
+ GCC_except_table3685
+ GCC_except_table3751
+ GCC_except_table3767
+ GCC_except_table3788
+ GCC_except_table3880
+ GCC_except_table4129
+ GCC_except_table4182
+ GCC_except_table4183
+ GCC_except_table4187
+ GCC_except_table4190
+ GCC_except_table4194
+ GCC_except_table4219
+ GCC_except_table4272
+ GCC_except_table4278
+ GCC_except_table4628
+ GCC_except_table4789
+ GCC_except_table4799
+ GCC_except_table4823
+ GCC_except_table4843
+ GCC_except_table4927
+ GCC_except_table4941
+ GCC_except_table4950
+ GCC_except_table4959
+ GCC_except_table4965
+ GCC_except_table4967
+ GCC_except_table4970
+ GCC_except_table4978
+ GCC_except_table4982
+ GCC_except_table4988
+ GCC_except_table4990
+ GCC_except_table5008
+ GCC_except_table5019
+ GCC_except_table5023
+ GCC_except_table5025
+ GCC_except_table5027
+ GCC_except_table5028
+ GCC_except_table5031
+ GCC_except_table5035
+ GCC_except_table5036
+ GCC_except_table5037
+ GCC_except_table5040
+ GCC_except_table5042
+ GCC_except_table5043
+ GCC_except_table5044
+ GCC_except_table5048
+ GCC_except_table5063
+ GCC_except_table5189
+ GCC_except_table5219
+ GCC_except_table5222
+ GCC_except_table5302
+ GCC_except_table5316
+ GCC_except_table5323
+ GCC_except_table5345
+ GCC_except_table5349
+ GCC_except_table5359
+ GCC_except_table5603
+ GCC_except_table5609
+ GCC_except_table5641
+ GCC_except_table5646
+ GCC_except_table5683
+ GCC_except_table5692
+ GCC_except_table5722
+ GCC_except_table5802
+ GCC_except_table6019
+ GCC_except_table6027
+ GCC_except_table6047
+ GCC_except_table6052
+ GCC_except_table6161
+ GCC_except_table6230
+ GCC_except_table6252
+ GCC_except_table6253
+ GCC_except_table6263
+ GCC_except_table6264
+ GCC_except_table6276
+ GCC_except_table6307
+ GCC_except_table6318
+ GCC_except_table6323
+ GCC_except_table6328
+ GCC_except_table634
+ GCC_except_table6360
+ GCC_except_table6442
+ GCC_except_table6468
+ GCC_except_table6479
+ GCC_except_table6505
+ GCC_except_table6517
+ GCC_except_table6688
+ GCC_except_table6723
+ GCC_except_table6774
+ GCC_except_table6829
+ GCC_except_table6852
+ GCC_except_table6893
+ GCC_except_table6903
+ GCC_except_table6913
+ GCC_except_table6953
+ GCC_except_table6960
+ GCC_except_table698
+ GCC_except_table6980
+ GCC_except_table702
+ GCC_except_table7028
+ GCC_except_table706
+ GCC_except_table7117
+ GCC_except_table7118
+ GCC_except_table7119
+ GCC_except_table7120
+ GCC_except_table7121
+ GCC_except_table7126
+ GCC_except_table713
+ GCC_except_table7190
+ GCC_except_table7238
+ GCC_except_table7244
+ GCC_except_table7247
+ GCC_except_table7261
+ GCC_except_table7286
+ GCC_except_table7292
+ GCC_except_table7298
+ GCC_except_table7432
+ GCC_except_table880
+ GCC_except_table898
+ GCC_except_table903
+ MACancelDownloadErrorDomain_block_invoke.enableHeartbeat
+ MACancelDownloadErrorDomain_block_invoke.enableHeartbeat.9275
+ MACancelDownloadErrorDomain_block_invoke.heartbeat
+ OBJC_IVAR_$_CSAttendingOptions._startAttendingSampleCount
+ OBJC_IVAR_$_CSConnectionListener._delegate
+ OBJC_IVAR_$_CSEndpointerAssetManager._oepEntitledAssetManager
+ OBJC_IVAR_$_CSVoiceTriggerAPModeSuspendPolicyIOS._hasNonVoiceTriggerStreamsOrStreamHoldersActive
+ OBJC_IVAR_$_CSVoiceTriggerHearstAPEnabledPolicy._hasNonVoiceTriggerStreamsActive
+ OBJC_IVAR_$_CSVoiceTriggerHearstAPEnabledPolicy._nonVoiceTriggerStreamAudioProviderUUIDs
+ OBJC_IVAR_$_CSVoiceTriggerJarvisAPEnabledPolicy._hasNonVoiceTriggerStreamsOrStreamHoldersActive
+ _NSCocoaErrorDomain
+ _OBJC_CLASS_$_CSFAudioConverter
+ _OBJC_CLASS_$_CSFTTRAudioLogger
+ _OBJC_CLASS_$_CSOEPEntitledAssetManager
+ _OBJC_CLASS_$_SSREnrollmentHealthStore
+ __100-[CSRemoteControlClient _fetchDataFromAudioFileUrl:aesKey:encryptedAudioSampleBypeDepth:completion:]_block_invoke.667
+ __102-[CSEndpointerXPCClient resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.31
+ __102-[CoreSpeechXPC voiceTriggerRTModelWithRequestOptions:downloadedModels:preinstalledModels:completion:]_block_invoke.350
+ __105-[CSHybridEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.499
+ __105-[CSHybridEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.503
+ __105-[CSHybridEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.508
+ __105-[CSRemoraEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.423
+ __105-[CSRemoraEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.425
+ __105-[CSRemoraEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.427
+ __108-[CSSiriAudioPlaybackService _startRequest:options:preparationHandler:executionHandler:finalizationHandler:]_block_invoke.15
+ __108-[CSSiriAudioPlaybackService _startRequest:options:preparationHandler:executionHandler:finalizationHandler:]_block_invoke.17
+ __108-[CSSiriAudioPlaybackService _startRequest:options:preparationHandler:executionHandler:finalizationHandler:]_block_invoke_2.16
+ __108-[CSSiriAudioPlaybackService _startRequest:options:preparationHandler:executionHandler:finalizationHandler:]_block_invoke_2.18
+ __109-[CSVoiceTriggerAssetHandlerMac _getVoiceTriggerAssetFromAssetManagerWithLocale:bundleIdentifier:completion:]_block_invoke.344
+ __109-[CSVoiceTriggerAssetHandlerMac _getVoiceTriggerAssetFromAssetManagerWithLocale:bundleIdentifier:completion:]_block_invoke.348
+ __110-[CSSiriSpeechRecorder speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:]_block_invoke.208
+ __110-[CSVoiceTriggerSecondPass _requestStartAudioStreamWitContext:audioProviderUUID:startStreamOption:completion:]_block_invoke.413
+ __112-[CSBuiltInVoiceTrigger _handleVoiceTriggerSecondPassWithSource:deviceId:event:audioProviderUUID:firstPassInfo:]_block_invoke.510
+ __113-[CSVoiceTriggerFirstPassJarvis _handleJarvisVoiceTriggerFromDeviceId:activationInfo:triggerHostTime:completion:]_block_invoke.362
+ __115-[CSVoiceTriggerFirstPassHearst _handleSecondPassResult:secondPassRequest:deviceId:requestOption:error:completion:]_block_invoke.442
+ __115-[CSVoiceTriggerFirstPassHearst _handleSecondPassResult:secondPassRequest:deviceId:requestOption:error:completion:]_block_invoke.454
+ __125-[CSRemoteControlClient createRemoteVoiceProfileWithAudioFiles:aesKey:encryptedAudioSampleBypeDepth:languageCode:completion:]_block_invoke.641
+ __125-[CSRemoteControlClient createRemoteVoiceProfileWithAudioFiles:aesKey:encryptedAudioSampleBypeDepth:languageCode:completion:]_block_invoke.645
+ __133-[CSBuiltInVoiceTrigger audioStreamProvider:numSamplesAvailableInExclave:hostTime:arrivalHostTimeToAudioRecorder:exclaveSampleCount:]_block_invoke.486
+ __136-[CSVoiceTriggerSecondPass audioStreamProvider:numSamplesAvailableInExclave:hostTime:arrivalHostTimeToAudioRecorder:exclaveSampleCount:]_block_invoke.459
+ __136-[CSVoiceTriggerSecondPass audioStreamProvider:numSamplesAvailableInExclave:hostTime:arrivalHostTimeToAudioRecorder:exclaveSampleCount:]_block_invoke.462
+ __145-[CSSiriSpeechRecorder _speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:errorCodeOverride:underlyingError:]_block_invoke.217
+ __145-[CSSiriSpeechRecorder _speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:errorCodeOverride:underlyingError:]_block_invoke_2.218
+ __22-[CSXPCClient connect]_block_invoke.12
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke.370
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke.372
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke.382
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke.390
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke.397
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke.407
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke.410
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke_2.391
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke_2.398
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke_2.408
+ __30-[CSBuiltInVoiceTrigger start]_block_invoke_3.399
+ __35-[CSBuiltInVoiceTrigger _setAsset:]_block_invoke.434
+ __39-[CSBuiltInVoiceTrigger _stopListening]_block_invoke.470
+ __41-[CSAssetManager initWithDownloadOption:]_block_invoke.349
+ __41-[CSAssetManager initWithDownloadOption:]_block_invoke.353
+ __42-[CSFileAudioInjectionBuiltInEngine start]_block_invoke.350
+ __42-[CSRemoteControlClient didDeviceConnect:]_block_invoke.404
+ __44-[CSBuiltInVoiceTrigger _stopAPVoiceTrigger]_block_invoke.483
+ __46-[CSHybridEndpointAnalyzer processTaskString:]_block_invoke.453
+ __46-[CSRemoteControlClient initWithRemoteDevice:]_block_invoke.342
+ __48-[CSEndpointerXPCClient _createClientConnection]_block_invoke.153
+ __48-[CSEndpointerXPCClient _createClientConnection]_block_invoke.154
+ __48-[CSEndpointerXPCClient _createClientConnection]_block_invoke.155
+ __48-[CSSmartSiriVolume _startListenWithCompletion:]_block_invoke.395
+ __48-[CSSpeechController CSXPCClient:didDisconnect:]_block_invoke.711
+ __48-[CSXPCClient triggerInfoForContext:completion:]_block_invoke.65
+ __49-[CSAssetController _downloadAsset:withComplete:]_block_invoke.392
+ __49-[CSVoiceTriggerFirstPassHearstAP _stopListening]_block_invoke.361
+ __49-[CSVoiceTriggerFirstPassJarvisAP _stopListening]_block_invoke.356
+ __50-[CSSiriSpeechRecorder _playPhaticWithCompletion:]_block_invoke.309
+ __50-[CSSpeechManager audioProviderWithContext:error:]_block_invoke.384
+ __52-[CSBuiltInVoiceTrigger _startListenWithCompletion:]_block_invoke.461
+ __52-[CSBuiltInVoiceTrigger _startListenWithCompletion:]_block_invoke.463
+ __52-[CSSelfTriggerDetector _startListenWithCompletion:]_block_invoke.355
+ __52-[CSSpeechController setCurrentRecordContext:error:]_block_invoke.578
+ __52-[CSSpeechController setCurrentRecordContext:error:]_block_invoke.579
+ __52-[CSSpeechManager _setupVoiceTriggerWithCompletion:]_block_invoke.377
+ __52-[CSVoiceTriggerAssetHandlerMac triggerAssetRefresh]_block_invoke.359
+ __53-[CSRemoteControlClient _transferFile:at:completion:]_block_invoke.493
+ __53-[CSRemoteControlClient _transferFile:at:completion:]_block_invoke.494
+ __53-[CSXPCClient acousticSLResultForContext:completion:]_block_invoke.57
+ __54-[CSAssetController fetchRemoteMetaOfType:allowRetry:]_block_invoke.372
+ __54-[CSAttSiriMitigationAssetHandler triggerAssetRefresh]_block_invoke.362
+ __54-[CSEndpointAnalyzerBase logFeaturesWithEvent:locale:]_block_invoke.372
+ __54-[CSEndpointAnalyzerBase logFeaturesWithEvent:locale:]_block_invoke_2.373
+ __54-[CSSelfTriggerDetector _stopListeningWithCompletion:]_block_invoke.360
+ __54-[CSSpeechController prepareRecordWithSettings:error:]_block_invoke.563
+ __54-[CSSpeechController prepareRecordWithSettings:error:]_block_invoke.572
+ __55-[CSSpeechController startRecordingWithSettings:error:]_block_invoke.612
+ __55-[CSSpeechController startRecordingWithSettings:error:]_block_invoke.613
+ __55-[CSSpeechController startRecordingWithSettings:error:]_block_invoke.621
+ __56-[CSEndpointAnalyzerBase processASRFeatures:fromServer:]_block_invoke.366
+ __56-[CSSiriSpeechRecorder performBlockAfterAlerts:timeout:]_block_invoke.326
+ __56-[CSVoiceTriggerSecondPass _initializeMediaPlayingState]_block_invoke.403
+ __56-[CSVoiceTriggerSecondPass _initializeMediaPlayingState]_block_invoke_2.404
+ __58-[CSRemoteControlClient exchangeRemoteDeviceProtocolInfo:]_block_invoke.624
+ __58-[CSSiriAudioPlaybackService _stopAllRequests:completion:]_block_invoke.31
+ __59-[CSConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.10
+ __59-[CSConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.12
+ __59-[CSConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.13
+ __60-[CSSpeechController handleStopRecordingRequestWithOptions:]_block_invoke.641
+ __60-[CSXPCClient audioStreamWithRequest:streamName:completion:]_block_invoke.51
+ __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.390
+ __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.391
+ __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.394
+ __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.396
+ __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.397
+ __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.402
+ __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.403
+ __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.405
+ __62-[CSRemoraEndpointAnalyzer processAudioSamplesAsynchronously:]_block_invoke.384
+ __62-[CSRemoraEndpointAnalyzer processAudioSamplesAsynchronously:]_block_invoke.385
+ __62-[CSVoiceTriggerFirstPassJarvisAP _startListenWithCompletion:]_block_invoke.353
+ __64-[CSAssetController _startDownloadingAsset:progress:completion:]_block_invoke.399
+ __64-[CSBuiltInVoiceTrigger _handleSecondPassResult:deviceId:error:]_block_invoke.524
+ __64-[CSEndpointerAssetManager _registerForAssetUpdateNotifications]_block_invoke.359
+ __64-[CSSmartSiriVolume _startListenPollingWithInterval:completion:]_block_invoke.390
+ __64-[CSVoiceTriggerSecondPass _syncVoiceProfileEmbeddingsToExclave]_block_invoke.601
+ __65-[CSVoiceIdXPCConnection _handleImplicitUtteranceMessage:client:]_block_invoke.346
+ __67-[CSSmartSiriVolume startSmartSiriVolumeWithAudioProviderSelector:]_block_invoke.383
+ __68-[CSBuiltInVoiceTrigger _startListenPollingWithInterval:completion:]_block_invoke.454
+ __68-[CSSelfTriggerDetector _startListenPollingWithInterval:completion:]_block_invoke.343
+ __68-[CSTrialAssetDownloadMonitor _validateDownloadedAssetForAssetType:]_block_invoke.379
+ __68-[CSTrialAssetDownloadMonitor _validateDownloadedAssetForAssetType:]_block_invoke.380
+ __68-[CSVoiceTriggerSecondPass _processSecondPassInExclave:rejectBlock:]_block_invoke.464
+ __68-[CSVoiceTriggerSecondPass _processSecondPassInExclave:rejectBlock:]_block_invoke.467
+ __70-[CSSiriSpeechRecorder _startAudioPlaybackRequest:options:completion:]_block_invoke.329
+ __71-[CSSpeechManager activationEventNotificationHandler:event:completion:]_block_invoke.418
+ __71-[CSSpeechManager activationEventNotificationHandler:event:completion:]_block_invoke_2.419
+ __72-[CSVoiceTriggerFirstPassJarvis _handleSecondPassResult:deviceId:error:]_block_invoke.384
+ __72-[CSVoiceTriggerFirstPassJarvis _handleSecondPassResult:deviceId:error:]_block_invoke.385
+ __73-[CSSiriSpeechRecorder _performTwoShotPromptForType:withOverride:atTime:]_block_invoke.306
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.461
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.462
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.463
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.464
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.465
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.467
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.468
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.471
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.476
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.480
+ __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke_2.469
+ __76-[CSVoiceTriggerHearstAPEnabledPolicy _addVoiceTriggerHearstAPEnabledPolicy]_block_invoke.13
+ __76-[CSVoiceTriggerHearstAPEnabledPolicy _addVoiceTriggerHearstAPEnabledPolicy]_block_invoke.14
+ __76-[CSVoiceTriggerHearstAPEnabledPolicy _addVoiceTriggerHearstAPEnabledPolicy]_block_invoke.19
+ __77-[CSBuiltInVoiceTrigger activationEventNotificationHandler:event:completion:]_block_invoke.529
+ __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.116
+ __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.120
+ __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.127
+ __78-[CSRemoteControlClient transferVoiceTriggerAsset:forLanguageCode:completion:]_block_invoke.533
+ __78-[CSSiriSpeechRecorder _speechControllerDidStartRecording:successfully:error:]_block_invoke.205
+ __79-[CSVoiceProfileRetrainManager CSVoiceTriggerEnabledMonitor:didReceiveEnabled:]_block_invoke.346
+ __80-[CSAttSiriMitigationAssetHandler _getMitigationAssetWithEndpointId:completion:]_block_invoke.355
+ __80-[CSSiriSpeechRecorder _speechControllerRequestsOperation:forReason:completion:]_block_invoke.273
+ __80-[CSVoiceTriggerFirstPassHearstAP _startListenWithAudioProviderUUID:completion:]_block_invoke.357
+ __82-[CSVoiceTriggerSecondPass _voiceTriggerFirstPassDidDetectKeywordFrom:completion:]_block_invoke.432
+ __82-[CSVoiceTriggerSecondPass _voiceTriggerFirstPassDidDetectKeywordFrom:completion:]_block_invoke.439
+ __82-[CoreSpeechXPC voiceTriggerJarvisLanguageList:jarvisSelectedLanguage:completion:]_block_invoke.354
+ __84-[CSSiriSpeechRecorder speechControllerLPCMRecordBufferAvailable:buffer:recordedAt:]_block_invoke.237
+ __85-[CSRemoteControlClient transferInterstitialAudioFiles:interstitialLevel:completion:]_block_invoke.585
+ __85-[CSSiriSpeechRecorder endpointer:didDetectHardEndpointAtTime:withMetrics:eventType:]_block_invoke.285
+ __85-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:withSecureAsset:languageCode:]_block_invoke.364
+ __85-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:withSecureAsset:languageCode:]_block_invoke.366
+ __85-[CSVoiceTriggerFirstPassRemora activationEventNotificationHandler:event:completion:]_block_invoke.448
+ __85-[CSVoiceTriggerFirstPassRemora activationEventNotificationHandler:event:completion:]_block_invoke.450
+ __87-[CSVoiceProfileRetrainManager _retrainingVoiceProfile:voiceProfile:asset:secureAsset:]_block_invoke.370
+ __87-[CSVoiceTriggerFirstPassHearstAP _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:]_block_invoke.379
+ __88-[CSVoiceTriggerFirstPassRemora _handleRemoraTriggerEvent:secondPassRequest:completion:]_block_invoke.466
+ __93-[CSFileAudioInjectionEngine injectAudio:withScaleFactor:outASBD:playbackStarted:completion:]_block_invoke.349
+ __93-[CSFileAudioInjectionEngine injectAudio:withScaleFactor:outASBD:playbackStarted:completion:]_block_invoke.352
+ __93-[CSVoiceTriggerSecondPass _handleVoiceTriggerFirstPassFromAOP:audioProviderUUID:completion:]_block_invoke.482
+ __96-[CSVoiceTriggerFirstPassHearst _handleRemoteMicVoiceTriggerEvent:secondPassRequest:completion:]_block_invoke.427
+ __96-[CSVoiceTriggerFirstPassHearst _handleRemoteMicVoiceTriggerEvent:secondPassRequest:completion:]_block_invoke.437
+ __96-[CSVoiceTriggerFirstPassHearst _handleRemoteMicVoiceTriggerEvent:secondPassRequest:completion:]_block_invoke_2.439
+ __97-[CSSiriSpeechRecorder speechControllerDidDetectVoiceTriggerTwoShot:atTime:wantsAudibleFeedback:]_block_invoke.251
+ __97-[CSSiriSpeechRecorder speechControllerDidDetectVoiceTriggerTwoShot:atTime:wantsAudibleFeedback:]_block_invoke.255
+ __97-[CSVoiceTriggerSecondPass _handleVoiceTriggerFirstPassFromExclave:audioProviderUUID:completion:]_block_invoke.420
+ __Block_byref_object_copy_.10074
+ __Block_byref_object_copy_.1051
+ __Block_byref_object_copy_.11305
+ __Block_byref_object_copy_.11720
+ __Block_byref_object_copy_.12628
+ __Block_byref_object_copy_.12958
+ __Block_byref_object_copy_.13758
+ __Block_byref_object_copy_.13892
+ __Block_byref_object_copy_.1394
+ __Block_byref_object_copy_.15408
+ __Block_byref_object_copy_.15741
+ __Block_byref_object_copy_.17049
+ __Block_byref_object_copy_.17902
+ __Block_byref_object_copy_.1822
+ __Block_byref_object_copy_.18356
+ __Block_byref_object_copy_.19427
+ __Block_byref_object_copy_.19670
+ __Block_byref_object_copy_.20245
+ __Block_byref_object_copy_.20763
+ __Block_byref_object_copy_.21513
+ __Block_byref_object_copy_.2182
+ __Block_byref_object_copy_.22217
+ __Block_byref_object_copy_.23409
+ __Block_byref_object_copy_.23747
+ __Block_byref_object_copy_.24539
+ __Block_byref_object_copy_.3034
+ __Block_byref_object_copy_.3207
+ __Block_byref_object_copy_.3293
+ __Block_byref_object_copy_.3865
+ __Block_byref_object_copy_.5335
+ __Block_byref_object_copy_.55
+ __Block_byref_object_copy_.6269
+ __Block_byref_object_copy_.7168
+ __Block_byref_object_copy_.7741
+ __Block_byref_object_copy_.8651
+ __Block_byref_object_dispose_.10075
+ __Block_byref_object_dispose_.1052
+ __Block_byref_object_dispose_.11306
+ __Block_byref_object_dispose_.11721
+ __Block_byref_object_dispose_.12629
+ __Block_byref_object_dispose_.12959
+ __Block_byref_object_dispose_.13759
+ __Block_byref_object_dispose_.13893
+ __Block_byref_object_dispose_.1395
+ __Block_byref_object_dispose_.15409
+ __Block_byref_object_dispose_.15742
+ __Block_byref_object_dispose_.17050
+ __Block_byref_object_dispose_.17903
+ __Block_byref_object_dispose_.1823
+ __Block_byref_object_dispose_.18357
+ __Block_byref_object_dispose_.19428
+ __Block_byref_object_dispose_.19671
+ __Block_byref_object_dispose_.20246
+ __Block_byref_object_dispose_.20764
+ __Block_byref_object_dispose_.21514
+ __Block_byref_object_dispose_.2183
+ __Block_byref_object_dispose_.22218
+ __Block_byref_object_dispose_.23410
+ __Block_byref_object_dispose_.23748
+ __Block_byref_object_dispose_.24540
+ __Block_byref_object_dispose_.3035
+ __Block_byref_object_dispose_.3208
+ __Block_byref_object_dispose_.3294
+ __Block_byref_object_dispose_.3866
+ __Block_byref_object_dispose_.5336
+ __Block_byref_object_dispose_.56
+ __Block_byref_object_dispose_.6270
+ __Block_byref_object_dispose_.7169
+ __Block_byref_object_dispose_.7742
+ __Block_byref_object_dispose_.8652
+ __OBJC_$_CLASS_METHODS_CSVoiceTriggerFileLogger
+ __OBJC_$_INSTANCE_VARIABLES_CSVoiceTriggerHearstAPEnabledPolicy
+ __OBJC_$_PROP_LIST_CSVoiceTriggerHearstAPEnabledPolicy
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CSFAudioConverterDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_AFAudioPlaybackService
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_CSAudioStreamActivityMonitorDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_CSSiriAudioPlaybackSession
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CSAudioStreamActivityMonitorDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CSFAudioConverterDelegate
+ __OBJC_$_PROTOCOL_REFS_CSAudioStreamActivityMonitorDelegate
+ __OBJC_$_PROTOCOL_REFS_CSFAudioConverterDelegate
+ __OBJC_CLASS_PROTOCOLS_$_CSVoiceTriggerHearstAPEnabledPolicy
+ __OBJC_LABEL_PROTOCOL_$_CSAudioStreamActivityMonitorDelegate
+ __OBJC_LABEL_PROTOCOL_$_CSFAudioConverterDelegate
+ __OBJC_PROTOCOL_$_CSAudioStreamActivityMonitorDelegate
+ __OBJC_PROTOCOL_$_CSFAudioConverterDelegate
+ __ZNKSt3__111__copy_implclB9nqe210106IPNS_6vectorINS2_IfNS_9allocatorIfEEEENS3_IS5_EEEES8_S8_EENS_4pairIT_T1_EESA_T0_SB_
+ __ZNKSt3__111__copy_implclB9nqe210106IPNS_6vectorIfNS_9allocatorIfEEEES6_S6_EENS_4pairIT_T1_EES8_T0_S9_
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt12out_of_rangeC1B9nqe210106EPKc
+ __ZNSt3__110unique_ptrI15SmartSiriVolumeNS_14default_deleteIS1_EEE5resetB9nqe210106EPS1_
+ __ZNSt3__110unique_ptrIN10corespeech25CSAudioCircularBufferImplIhEENS_14default_deleteIS3_EEE5resetB9nqe210106EPS3_
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorINS_4pairIfjEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS7_m
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIPjEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIfEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIjEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__120__throw_out_of_rangeB9nqe210106EPKc
+ __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorINS_6vectorIfNS2_IfEEEEEEPS5_EEED2B9nqe210106Ev
+ __ZNSt3__135__uninitialized_allocator_copy_implB9nqe210106INS_9allocatorINS_6vectorINS2_IfNS1_IfEEEENS1_IS4_EEEEEEPS6_S8_S8_EET2_RT_T0_T1_S9_
+ __ZNSt3__135__uninitialized_allocator_copy_implB9nqe210106INS_9allocatorINS_6vectorIfNS1_IfEEEEEEPS4_S6_S6_EET2_RT_T0_T1_S7_
+ __ZNSt3__16vectorINS0_INS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEEENS1_IS7_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorINS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorINS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEE16__destroy_vectorclB9nqe210106Ev
+ __ZNSt3__16vectorINS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEE16__init_with_sizeB9nqe210106IPS5_S9_EEvT_T0_m
+ __ZNSt3__16vectorINS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE16__destroy_vectorclB9nqe210106Ev
+ __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE16__init_with_sizeB9nqe210106IPS3_S7_EEvT_T0_m
+ __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE18__assign_with_sizeB9nqe210106IPS3_S7_EEvT_T0_l
+ __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE5clearB9nqe210106Ev
+ __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEEC2B9nqe210106EmRKS3_
+ __ZNSt3__16vectorINS_4pairIfjEENS_9allocatorIS2_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE16__init_with_sizeB9nqe210106IPfS5_EEvT_T0_m
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE18__assign_with_sizeB9nqe210106IPfS5_EEvT_T0_l
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIfNS_9allocatorIfEEEC2B9nqe210106EmRKf
+ __ZNSt3__16vectorIjNS_9allocatorIjEEE20__throw_length_errorB9nqe210106Ev
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___50-[CSEndpointerXPCClient setIsStoppingWithHTTMode:]_block_invoke
+ ___55-[CSSiriAudioPlaybackService _injectSessionsByRequest:]_block_invoke
+ ___56-[CSConnectionListener notifyRemoteParameter:WithBlock:]_block_invoke
+ ___75-[CSSiriAudioPlaybackService updateRequest:volume:fadeDuration:completion:]_block_invoke
+ ___80-[CSVoiceTriggerFirstPassHearstAP _transitHearstAPEnable:withAudioProviderUUID:]_block_invoke
+ ___84-[CSVoiceTriggerHearstAPEnabledPolicy setVoiceTriggerHearstAPEnabledPolicyCallback:]_block_invoke
+ ___block_descriptor_32_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_40_e8_32w_e24_v28?0B8Q12"NSString"20l
+ ___block_descriptor_48_e8_32bs40w_e11_v20?0B8Q12l
+ ___block_descriptor_48_e8_32s40w_e5_B8?0l
+ ___block_descriptor_56_e8_32s40bs48w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40w48w_e5_v8?0l
+ ___block_descriptor_66_e8_32s40s48s56s_e24_v24?0"NSURL"8?<v?>16l
+ ___block_descriptor_68_e8_32s40s48bs_e5_v8?0l
+ ___copy_helper_block_e8_32s40b48w
+ ___copy_helper_block_e8_32s40w48w
+ __block_literal_global.10.19078
+ __block_literal_global.10.20104
+ __block_literal_global.10.9069
+ __block_literal_global.10110
+ __block_literal_global.10380
+ __block_literal_global.10478
+ __block_literal_global.10600
+ __block_literal_global.10898
+ __block_literal_global.11.3126
+ __block_literal_global.11051
+ __block_literal_global.11506
+ __block_literal_global.11627
+ __block_literal_global.11841
+ __block_literal_global.119
+ __block_literal_global.12.16088
+ __block_literal_global.12.19212
+ __block_literal_global.122
+ __block_literal_global.12218
+ __block_literal_global.12275
+ __block_literal_global.1254
+ __block_literal_global.12704
+ __block_literal_global.12722
+ __block_literal_global.12833
+ __block_literal_global.13.20105
+ __block_literal_global.13.23668
+ __block_literal_global.13382
+ __block_literal_global.13467
+ __block_literal_global.136
+ __block_literal_global.137
+ __block_literal_global.13879
+ __block_literal_global.13926
+ __block_literal_global.14519
+ __block_literal_global.14978
+ __block_literal_global.14987
+ __block_literal_global.15032
+ __block_literal_global.15047
+ __block_literal_global.15279
+ __block_literal_global.15354
+ __block_literal_global.15466
+ __block_literal_global.16.11507
+ __block_literal_global.16.19079
+ __block_literal_global.16.19213
+ __block_literal_global.16.23669
+ __block_literal_global.16072
+ __block_literal_global.16087
+ __block_literal_global.16144
+ __block_literal_global.16773
+ __block_literal_global.1689
+ __block_literal_global.17074
+ __block_literal_global.17443
+ __block_literal_global.17524
+ __block_literal_global.176
+ __block_literal_global.17660
+ __block_literal_global.17772
+ __block_literal_global.17817
+ __block_literal_global.17950
+ __block_literal_global.18.17643
+ __block_literal_global.18241
+ __block_literal_global.18380
+ __block_literal_global.1844
+ __block_literal_global.18456
+ __block_literal_global.18651
+ __block_literal_global.19.19080
+ __block_literal_global.19064
+ __block_literal_global.19077
+ __block_literal_global.1918
+ __block_literal_global.19242
+ __block_literal_global.19336
+ __block_literal_global.19371
+ __block_literal_global.19503
+ __block_literal_global.20102
+ __block_literal_global.2019
+ __block_literal_global.2033
+ __block_literal_global.20542
+ __block_literal_global.20645
+ __block_literal_global.20794
+ __block_literal_global.21.19214
+ __block_literal_global.21094
+ __block_literal_global.21311
+ __block_literal_global.21394
+ __block_literal_global.21656
+ __block_literal_global.22.19081
+ __block_literal_global.22402
+ __block_literal_global.22743
+ __block_literal_global.2276
+ __block_literal_global.23056
+ __block_literal_global.23214
+ __block_literal_global.23266
+ __block_literal_global.23444
+ __block_literal_global.23548
+ __block_literal_global.23636
+ __block_literal_global.23667
+ __block_literal_global.238
+ __block_literal_global.24336
+ __block_literal_global.24550
+ __block_literal_global.24836
+ __block_literal_global.24849
+ __block_literal_global.25.19082
+ __block_literal_global.2579
+ __block_literal_global.2795
+ __block_literal_global.29.19083
+ __block_literal_global.2951
+ __block_literal_global.296
+ __block_literal_global.299
+ __block_literal_global.3081
+ __block_literal_global.31.17629
+ __block_literal_global.31.1917
+ __block_literal_global.3125
+ __block_literal_global.3197
+ __block_literal_global.330
+ __block_literal_global.3327
+ __block_literal_global.336
+ __block_literal_global.336.23439
+ __block_literal_global.34.22705
+ __block_literal_global.340
+ __block_literal_global.346
+ __block_literal_global.348
+ __block_literal_global.350
+ __block_literal_global.351
+ __block_literal_global.352
+ __block_literal_global.354
+ __block_literal_global.354.10086
+ __block_literal_global.373
+ __block_literal_global.391
+ __block_literal_global.393
+ __block_literal_global.4.23215
+ __block_literal_global.4240
+ __block_literal_global.426
+ __block_literal_global.4432
+ __block_literal_global.4674
+ __block_literal_global.472
+ __block_literal_global.4944
+ __block_literal_global.5.24850
+ __block_literal_global.5015
+ __block_literal_global.5040
+ __block_literal_global.511
+ __block_literal_global.5392
+ __block_literal_global.544
+ __block_literal_global.545
+ __block_literal_global.5545
+ __block_literal_global.57.9479
+ __block_literal_global.5817
+ __block_literal_global.60.9471
+ __block_literal_global.636
+ __block_literal_global.7.20103
+ __block_literal_global.708
+ __block_literal_global.7336
+ __block_literal_global.745
+ __block_literal_global.7892
+ __block_literal_global.7944
+ __block_literal_global.796
+ __block_literal_global.7964
+ __block_literal_global.8.24851
+ __block_literal_global.8326
+ __block_literal_global.8747
+ __block_literal_global.8888
+ __block_literal_global.9.23542
+ __block_literal_global.9094
+ __block_literal_global.913
+ __block_literal_global.9279
+ __block_literal_global.9486
+ __block_literal_global.9899
+ _compensateChannelDataIfNeeded:receivedNumChannels:.heartbeat.12616
+ _handleAudioChunk:.heartbeat_CORESPEECH_VOICETRIGGER_FIRSTPASS_LPCM_RECORD_BUFFER_AVAILABLE.16706
+ _kVTEIFirstPassTriggeredFromDarwinSecure
+ _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.16698
+ _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.24027
+ _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.9260
+ _objc_msgSend$_fetchAudioProviderUUID
+ _objc_msgSend$_geckoLoggingMode
+ _objc_msgSend$_getOEPAssetWithLanguage:withOEPEntitledAssetManager:
+ _objc_msgSend$_hasHearstRoutedAndNotInSplitterOrJarvisRouted
+ _objc_msgSend$_notifyDelegateOfNewConnection:
+ _objc_msgSend$_notifyDelegateOfRemovedConnection:
+ _objc_msgSend$_resetAndGetOEPAssetsWithLanguage:
+ _objc_msgSend$_shouldLogGeckoEvent:
+ _objc_msgSend$_shouldSyncToCompanion
+ _objc_msgSend$_transitHearstAPEnable:withAudioProviderUUID:
+ _objc_msgSend$_updateRequest:volume:fadeDuration:completion:
+ _objc_msgSend$assetForAssetType:resourcePath:configVersion:assetProvider:assetVariant:identity:assistantLanguageCode:uafAssetVersion:oepEntitledAssetManager:
+ _objc_msgSend$assetVersion
+ _objc_msgSend$cleanupOrphanedFilesInDirectory:matchingPattern:
+ _objc_msgSend$clearLogFilesInDirectory:matchingPattern:exceedNumber:
+ _objc_msgSend$connectionListener:didAddConnection:
+ _objc_msgSend$connectionListener:didRemoveConnection:
+ _objc_msgSend$initWithAttendingType:startAttendingHostTime:startAttendingSampleCount:useVAD:useOwnVoiceVAD:useBoron:startOfSpeechThresholdInMs:prependAudioDuration:timeoutThresholdInSec:triggerType:audioStreamHoldingDurationInSec:audioRecordType:deviceId:attendingListeningType:pauseDurationThreshold:maxPauseDelay:
+ _objc_msgSend$initWithConfigFile:sampleRate:context:queue:delegate:osdAnalyzerAssetLocker:
+ _objc_msgSend$initWithLocaleIdentifier:
+ _objc_msgSend$initWithSpeechManager:fileLoggingEnabled:
+ _objc_msgSend$initWithXpcListener:withMachService:withServiceInterface:withServiceObject:withDelegateInterface:queue:delegate:
+ _objc_msgSend$installedAssetPath
+ _objc_msgSend$isEnabledAndFetchAudioProviderUUID
+ _objc_msgSend$nonVoiceTriggerStreamsActiveAudioProviderUUIDs
+ _objc_msgSend$oepEntitledAssetManager
+ _objc_msgSend$onDeviceSMREnabled
+ _objc_msgSend$onDeviceSMRLogRetentionPeriodInDays
+ _objc_msgSend$onDeviceSMRMaxNumLogFiles
+ _objc_msgSend$optionForFlexibleFollowupWithAudioRecordType:deviceId:startAttendingSampleCount:
+ _objc_msgSend$pruneOnDeviceSMRAudioLogs
+ _objc_msgSend$recordedAudioAvailableAt:requestId:filenamePostfix:
+ _objc_msgSend$rootQueueWithFixedPriority:label:
+ _objc_msgSend$setIsStoppingWithHTTMode:
+ _objc_msgSend$setVoiceTriggerHearstAPEnabledPolicyCallback:
+ _objc_msgSend$shouldUseLocalFileWriter
+ _objc_msgSend$startAttendingSampleCount
+ _objc_msgSend$ttrAudioLoggingEnabled
+ _objc_msgSend$updateEnrollmentHealthForVoiceProfile:asset:completionHandler:
+ _objc_msgSend$updateVolume:fadeDuration:completion:
+ sharedController.onceToken.10109
+ sharedController.sharedController.10111
+ sharedHandler.onceToken.17442
+ sharedHandler.onceToken.23443
+ sharedHandler.onceToken.707
+ sharedHandler.sharedHandler.17444
+ sharedHandler.sharedHandler.23445
+ sharedHandler.sharedHandler.709
+ sharedHandlerDisabledOnDeviceCompilation.onceToken.23438
+ sharedHandlerDisabledOnDeviceCompilation.sharedHandler.23440
+ sharedInstance._sharedInstance.11052
+ sharedInstance._sharedInstance.12276
+ sharedInstance._sharedInstance.12834
+ sharedInstance._sharedInstance.15033
+ sharedInstance._sharedInstance.15280
+ sharedInstance._sharedInstance.15355
+ sharedInstance._sharedInstance.17773
+ sharedInstance._sharedInstance.18242
+ sharedInstance._sharedInstance.18457
+ sharedInstance._sharedInstance.21095
+ sharedInstance._sharedInstance.21657
+ sharedInstance._sharedInstance.2277
+ sharedInstance._sharedInstance.23267
+ sharedInstance._sharedInstance.24551
+ sharedInstance._sharedInstance.24837
+ sharedInstance._sharedInstance.2580
+ sharedInstance._sharedInstance.4675
+ sharedInstance._sharedInstance.5016
+ sharedInstance._sharedInstance.512
+ sharedInstance._sharedInstance.546
+ sharedInstance._sharedInstance.5546
+ sharedInstance._sharedInstance.7945
+ sharedInstance._sharedInstance.9900
+ sharedInstance.onceToken.11050
+ sharedInstance.onceToken.11626
+ sharedInstance.onceToken.118
+ sharedInstance.onceToken.12274
+ sharedInstance.onceToken.12832
+ sharedInstance.onceToken.13381
+ sharedInstance.onceToken.13466
+ sharedInstance.onceToken.13878
+ sharedInstance.onceToken.15031
+ sharedInstance.onceToken.15278
+ sharedInstance.onceToken.15353
+ sharedInstance.onceToken.15465
+ sharedInstance.onceToken.16071
+ sharedInstance.onceToken.16143
+ sharedInstance.onceToken.17659
+ sharedInstance.onceToken.17771
+ sharedInstance.onceToken.18240
+ sharedInstance.onceToken.18455
+ sharedInstance.onceToken.19063
+ sharedInstance.onceToken.19241
+ sharedInstance.onceToken.19370
+ sharedInstance.onceToken.19502
+ sharedInstance.onceToken.20541
+ sharedInstance.onceToken.20644
+ sharedInstance.onceToken.20793
+ sharedInstance.onceToken.21093
+ sharedInstance.onceToken.21393
+ sharedInstance.onceToken.21655
+ sharedInstance.onceToken.2275
+ sharedInstance.onceToken.23055
+ sharedInstance.onceToken.23265
+ sharedInstance.onceToken.2370
+ sharedInstance.onceToken.24335
+ sharedInstance.onceToken.24549
+ sharedInstance.onceToken.24835
+ sharedInstance.onceToken.2578
+ sharedInstance.onceToken.2950
+ sharedInstance.onceToken.298
+ sharedInstance.onceToken.4239
+ sharedInstance.onceToken.425
+ sharedInstance.onceToken.4431
+ sharedInstance.onceToken.4673
+ sharedInstance.onceToken.5014
+ sharedInstance.onceToken.510
+ sharedInstance.onceToken.544
+ sharedInstance.onceToken.5544
+ sharedInstance.onceToken.7943
+ sharedInstance.onceToken.8887
+ sharedInstance.onceToken.9093
+ sharedInstance.onceToken.912
+ sharedInstance.onceToken.9898
+ sharedInstance.sSharedInstance.16145
+ sharedInstance.sharedInstance.11628
+ sharedInstance.sharedInstance.13468
+ sharedInstance.sharedInstance.16073
+ sharedInstance.sharedInstance.17661
+ sharedInstance.sharedInstance.19065
+ sharedInstance.sharedInstance.19372
+ sharedInstance.sharedInstance.20646
+ sharedInstance.sharedInstance.20795
+ sharedInstance.sharedInstance.24337
+ sharedInstance.sharedInstance.2952
+ sharedInstance.sharedInstance.4241
+ sharedInstance.sharedInstance.4433
+ sharedInstance.sharedManager.23057
+ sharedInstance.sharedPolicy.19243
+ sharedInstance.sharedPolicy.21395
+ sharedInstance.sharedPolicy.914
+ sharedInstance.sharedProvider.20543
+ sharedManager.onceToken.14977
+ sharedManager.onceToken.17073
+ sharedManager.onceToken.5039
+ sharedManager.onceToken.5391
+ sharedManager.onceToken.5816
+ sharedManager.sharedManager.14979
+ sharedManager.sharedManager.5041
+ sharedManager.sharedManager.5393
+ sharedManager.sharedManager.5818
+ sharedMonitor.onceToken.18379
+ sharedMonitor.sharedMonitor.18381
+ sharedService.onceToken.13925
+ sharedService.onceToken.22742
+ sharedService.sharedService.22744
- +[CSAudioConverter narrowBandOpusConverter]
- +[CSAudioConverter opusConverter]
- +[CSAudioConverter speexConverter]
- +[CSEndpointerAssetManager _getOEPAssetWithLanguage:]
- +[CSRecordTypeSpeechEventConverter getRecordTypeForSpeechEvent:]
- +[CSRecordTypeSpeechEventConverter getSpeechEventForRecordType:]
- -[CSAudioConverter .cxx_destruct]
- -[CSAudioConverter _configureAudioConverter:]
- -[CSAudioConverter _convertBufferedLPCM:allowPartial:timestamp:arrivalTimestampToAudioRecorder:]
- -[CSAudioConverter addSamples:timestamp:arrivalTimestampToAudioRecorder:]
- -[CSAudioConverter dealloc]
- -[CSAudioConverter delegate]
- -[CSAudioConverter flush]
- -[CSAudioConverter initWithInASBD:outASBD:]
- -[CSAudioConverter reset]
- -[CSAudioConverter setDelegate:]
- -[CSBuiltInVoiceTrigger _hasHearstRoutedAndNotInSplitter]
- -[CSSiriAudioMessageRequestClient .cxx_destruct]
- -[CSSiriAudioMessageRequestClient _connection]
- -[CSSiriAudioMessageRequestClient _newConnection]
- -[CSSiriAudioMessageRequestClient _service]
- -[CSSiriAudioMessageRequestClient dealloc]
- -[CSSiriAudioMessageRequestClient forceReleaseAllAudioMessageRetainLock]
- -[CSSiriAudioMessageRequestClient getAudioFileWithRequestId:completion:]
- -[CSSiriAudioMessageRequestClient init]
- -[CSSiriAudioMessageRequestClient queue]
- -[CSSiriAudioMessageRequestClient releaseAudioMessageRetainLockFromRequestId:]
- -[CSSiriAudioMessageRequestClient setQueue:]
- -[CSSiriAudioMessageRequestClient setXpcConnection:]
- -[CSSiriAudioMessageRequestClient setXpcConnectionUUIDString:]
- -[CSSiriAudioMessageRequestClient xpcConnectionUUIDString]
- -[CSSiriAudioMessageRequestClient xpcConnection]
- -[CSVoiceTriggerFileLogger _clearOldGeckoLoggingFiles]
- -[CSVoiceTriggerFileLogger geckoLoggingEnabled]
- -[CSVoiceTriggerFileLogger initWithSpeechManager:fileLoggingEnabled:geckoLoggingEnabled:]
- -[CSVoiceTriggerFileLogger setGeckoLoggingEnabled:]
- -[CSVoiceTriggerFirstPassHearstAP _transitHearstAPEnable:]
- -[SSRDonationUtteranceData .cxx_destruct]
- -[SSRDonationUtteranceData donationId]
- -[SSRDonationUtteranceData initWithDonationInfoString:locale:]
- -[SSRDonationUtteranceData locale]
- -[SSRDonationUtteranceData triggerPhrase]
- -[SSREnrollmentSamplingMetaData .cxx_destruct]
- -[SSREnrollmentSamplingMetaData description]
- -[SSREnrollmentSamplingMetaData dictionaryRepresentation]
- -[SSREnrollmentSamplingMetaData initWithDictionary:]
- -[SSREnrollmentSamplingMetaData initWithSelectionStatus:voiceProfileId:]
- -[SSREnrollmentSamplingMetaData init]
- -[SSREnrollmentSamplingMetaData selectionStatus]
- -[SSREnrollmentSamplingMetaData voiceProfileId]
- AudioConverterFillComplexBuffer_BlockInvoke.24930
- GCC_except_table1214
- GCC_except_table1228
- GCC_except_table1435
- GCC_except_table1500
- GCC_except_table1524
- GCC_except_table1544
- GCC_except_table1547
- GCC_except_table1572
- GCC_except_table1579
- GCC_except_table1588
- GCC_except_table1687
- GCC_except_table1689
- GCC_except_table1697
- GCC_except_table1757
- GCC_except_table1783
- GCC_except_table1789
- GCC_except_table1870
- GCC_except_table1892
- GCC_except_table1996
- GCC_except_table2132
- GCC_except_table2135
- GCC_except_table2138
- GCC_except_table2143
- GCC_except_table2155
- GCC_except_table2160
- GCC_except_table2163
- GCC_except_table2166
- GCC_except_table2169
- GCC_except_table2293
- GCC_except_table2298
- GCC_except_table2304
- GCC_except_table2322
- GCC_except_table2455
- GCC_except_table2512
- GCC_except_table2524
- GCC_except_table2555
- GCC_except_table2578
- GCC_except_table2589
- GCC_except_table2623
- GCC_except_table2624
- GCC_except_table2625
- GCC_except_table2626
- GCC_except_table2634
- GCC_except_table2637
- GCC_except_table2643
- GCC_except_table2652
- GCC_except_table2658
- GCC_except_table2660
- GCC_except_table2685
- GCC_except_table2948
- GCC_except_table3022
- GCC_except_table3059
- GCC_except_table3086
- GCC_except_table3089
- GCC_except_table3092
- GCC_except_table3123
- GCC_except_table3183
- GCC_except_table3353
- GCC_except_table3379
- GCC_except_table3441
- GCC_except_table3442
- GCC_except_table3444
- GCC_except_table3446
- GCC_except_table3462
- GCC_except_table3464
- GCC_except_table3466
- GCC_except_table3468
- GCC_except_table3470
- GCC_except_table3472
- GCC_except_table3474
- GCC_except_table3488
- GCC_except_table3495
- GCC_except_table3497
- GCC_except_table3499
- GCC_except_table3503
- GCC_except_table3505
- GCC_except_table3506
- GCC_except_table3507
- GCC_except_table3511
- GCC_except_table3515
- GCC_except_table3517
- GCC_except_table3522
- GCC_except_table3526
- GCC_except_table3540
- GCC_except_table3541
- GCC_except_table3542
- GCC_except_table3648
- GCC_except_table3672
- GCC_except_table3738
- GCC_except_table3754
- GCC_except_table3775
- GCC_except_table3867
- GCC_except_table4116
- GCC_except_table4169
- GCC_except_table4170
- GCC_except_table4174
- GCC_except_table4177
- GCC_except_table4181
- GCC_except_table4206
- GCC_except_table4256
- GCC_except_table4262
- GCC_except_table4611
- GCC_except_table4767
- GCC_except_table4777
- GCC_except_table4801
- GCC_except_table4821
- GCC_except_table4905
- GCC_except_table4919
- GCC_except_table4928
- GCC_except_table4937
- GCC_except_table4943
- GCC_except_table4945
- GCC_except_table4948
- GCC_except_table4956
- GCC_except_table4960
- GCC_except_table4966
- GCC_except_table4968
- GCC_except_table4986
- GCC_except_table4992
- GCC_except_table4997
- GCC_except_table4999
- GCC_except_table5001
- GCC_except_table5003
- GCC_except_table5004
- GCC_except_table5005
- GCC_except_table5006
- GCC_except_table5009
- GCC_except_table5013
- GCC_except_table5015
- GCC_except_table5018
- GCC_except_table5020
- GCC_except_table5022
- GCC_except_table5041
- GCC_except_table5167
- GCC_except_table5196
- GCC_except_table5199
- GCC_except_table5279
- GCC_except_table5293
- GCC_except_table5300
- GCC_except_table5322
- GCC_except_table5326
- GCC_except_table5336
- GCC_except_table5580
- GCC_except_table5586
- GCC_except_table5618
- GCC_except_table5623
- GCC_except_table5660
- GCC_except_table5669
- GCC_except_table5696
- GCC_except_table5776
- GCC_except_table5993
- GCC_except_table6001
- GCC_except_table6021
- GCC_except_table6026
- GCC_except_table6135
- GCC_except_table6216
- GCC_except_table6217
- GCC_except_table6227
- GCC_except_table6228
- GCC_except_table6240
- GCC_except_table6271
- GCC_except_table6282
- GCC_except_table6287
- GCC_except_table6292
- GCC_except_table631
- GCC_except_table6324
- GCC_except_table6419
- GCC_except_table6445
- GCC_except_table6456
- GCC_except_table6459
- GCC_except_table6494
- GCC_except_table6666
- GCC_except_table6701
- GCC_except_table6752
- GCC_except_table6807
- GCC_except_table6830
- GCC_except_table6871
- GCC_except_table6881
- GCC_except_table6891
- GCC_except_table6931
- GCC_except_table6938
- GCC_except_table695
- GCC_except_table6958
- GCC_except_table699
- GCC_except_table7006
- GCC_except_table703
- GCC_except_table7088
- GCC_except_table7089
- GCC_except_table7090
- GCC_except_table7091
- GCC_except_table7092
- GCC_except_table7097
- GCC_except_table710
- GCC_except_table7161
- GCC_except_table7203
- GCC_except_table7229
- GCC_except_table7246
- GCC_except_table7252
- GCC_except_table7263
- GCC_except_table7269
- GCC_except_table7294
- GCC_except_table7300
- GCC_except_table7306
- GCC_except_table7440
- GCC_except_table877
- GCC_except_table895
- GCC_except_table900
- GetAudioCodecFactory.libHandle
- OBJC_IVAR_$_CSAudioConverter._bufferedLPCM
- OBJC_IVAR_$_CSAudioConverter._convertAudioCapacity
- OBJC_IVAR_$_CSAudioConverter._convertPacketCount
- OBJC_IVAR_$_CSAudioConverter._delegate
- OBJC_IVAR_$_CSAudioConverter._lastArrivalTimestampToAudioRecorder
- OBJC_IVAR_$_CSAudioConverter._lastTimestamp
- OBJC_IVAR_$_CSAudioConverter._opusConverter
- OBJC_IVAR_$_CSAudioConverter._opusOutASBD
- OBJC_IVAR_$_CSAudioConverter._outPacketSizeInSec
- OBJC_IVAR_$_CSAudioConverter._recordBasePacketsPerSecond
- OBJC_IVAR_$_CSSiriAudioMessageRequestClient._queue
- OBJC_IVAR_$_CSSiriAudioMessageRequestClient._xpcConnection
- OBJC_IVAR_$_CSSiriAudioMessageRequestClient._xpcConnectionUUIDString
- OBJC_IVAR_$_CSVoiceTriggerFileLogger._geckoLoggingEnabled
- OBJC_IVAR_$_SSRDonationUtteranceData._donationId
- OBJC_IVAR_$_SSRDonationUtteranceData._locale
- OBJC_IVAR_$_SSRDonationUtteranceData._triggerPhrase
- OBJC_IVAR_$_SSREnrollmentSamplingMetaData._selectionStatus
- OBJC_IVAR_$_SSREnrollmentSamplingMetaData._voiceProfileId
- RegisterOpusEncoder.onceToken
- RegisterOpusEncoder.opusEncoder
- _AudioComponentRegister
- _AudioConverterGetProperty
- _AudioConverterReset
- _AudioConverterSetProperty
- _CSSiriAudioMessageRequestServiceName
- _CSSiriAudioMessageServiceGetXPCInterface
- _NSFileProtectionCompleteUnlessOpen
- _OBJC_CLASS_$_CSAudioConverter
- _OBJC_CLASS_$_SFEntitledAssetConfig
- _OBJC_CLASS_$_SFEntitledAssetManager
- _OBJC_CLASS_$_SSRDonationUtteranceData
- _OBJC_CLASS_$_SSREnrollmentSamplingMetaData
- _OBJC_CLASS_$_SSRUtils
- _OBJC_METACLASS_$_CSAudioConverter
- _OBJC_METACLASS_$_CSRecordTypeSpeechEventConverter
- _OBJC_METACLASS_$_CSSiriAudioMessageRequestClient
- _OBJC_METACLASS_$_SSRDonationUtteranceData
- _OBJC_METACLASS_$_SSREnrollmentSamplingMetaData
- __100-[CSRemoteControlClient _fetchDataFromAudioFileUrl:aesKey:encryptedAudioSampleBypeDepth:completion:]_block_invoke.337
- __102-[CSEndpointerXPCClient resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.26
- __102-[CoreSpeechXPC voiceTriggerRTModelWithRequestOptions:downloadedModels:preinstalledModels:completion:]_block_invoke.20
- __105-[CSHybridEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.451
- __105-[CSHybridEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.455
- __105-[CSHybridEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.460
- __105-[CSRemoraEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.93
- __105-[CSRemoraEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.95
- __105-[CSRemoraEndpointAnalyzer resetForNewRequestWithSampleRate:recordContext:recordOption:voiceTriggerInfo:]_block_invoke.97
- __108-[CSSiriAudioPlaybackService _startRequest:options:preparationHandler:executionHandler:finalizationHandler:]_block_invoke.11
- __108-[CSSiriAudioPlaybackService _startRequest:options:preparationHandler:executionHandler:finalizationHandler:]_block_invoke.13
- __108-[CSSiriAudioPlaybackService _startRequest:options:preparationHandler:executionHandler:finalizationHandler:]_block_invoke_2.12
- __108-[CSSiriAudioPlaybackService _startRequest:options:preparationHandler:executionHandler:finalizationHandler:]_block_invoke_2.14
- __109-[CSVoiceTriggerAssetHandlerMac _getVoiceTriggerAssetFromAssetManagerWithLocale:bundleIdentifier:completion:]_block_invoke.14
- __109-[CSVoiceTriggerAssetHandlerMac _getVoiceTriggerAssetFromAssetManagerWithLocale:bundleIdentifier:completion:]_block_invoke.18
- __110-[CSSiriSpeechRecorder speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:]_block_invoke.205
- __110-[CSVoiceTriggerSecondPass _requestStartAudioStreamWitContext:audioProviderUUID:startStreamOption:completion:]_block_invoke.83
- __112-[CSBuiltInVoiceTrigger _handleVoiceTriggerSecondPassWithSource:deviceId:event:audioProviderUUID:firstPassInfo:]_block_invoke.180
- __113-[CSVoiceTriggerFirstPassJarvis _handleJarvisVoiceTriggerFromDeviceId:activationInfo:triggerHostTime:completion:]_block_invoke.32
- __115-[CSVoiceTriggerFirstPassHearst _handleSecondPassResult:secondPassRequest:deviceId:requestOption:error:completion:]_block_invoke.112
- __115-[CSVoiceTriggerFirstPassHearst _handleSecondPassResult:secondPassRequest:deviceId:requestOption:error:completion:]_block_invoke.124
- __125-[CSRemoteControlClient createRemoteVoiceProfileWithAudioFiles:aesKey:encryptedAudioSampleBypeDepth:languageCode:completion:]_block_invoke.311
- __125-[CSRemoteControlClient createRemoteVoiceProfileWithAudioFiles:aesKey:encryptedAudioSampleBypeDepth:languageCode:completion:]_block_invoke.315
- __133-[CSBuiltInVoiceTrigger audioStreamProvider:numSamplesAvailableInExclave:hostTime:arrivalHostTimeToAudioRecorder:exclaveSampleCount:]_block_invoke.156
- __136-[CSVoiceTriggerSecondPass audioStreamProvider:numSamplesAvailableInExclave:hostTime:arrivalHostTimeToAudioRecorder:exclaveSampleCount:]_block_invoke.129
- __136-[CSVoiceTriggerSecondPass audioStreamProvider:numSamplesAvailableInExclave:hostTime:arrivalHostTimeToAudioRecorder:exclaveSampleCount:]_block_invoke.132
- __145-[CSSiriSpeechRecorder _speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:errorCodeOverride:underlyingError:]_block_invoke.214
- __145-[CSSiriSpeechRecorder _speechControllerDidStopRecording:audioDeviceInfo:forReason:estimatedSpeechEndHostTime:errorCodeOverride:underlyingError:]_block_invoke_2.215
- __22-[CSXPCClient connect]_block_invoke.9
- __30-[CSBuiltInVoiceTrigger start]_block_invoke.40
- __30-[CSBuiltInVoiceTrigger start]_block_invoke.42
- __30-[CSBuiltInVoiceTrigger start]_block_invoke.52
- __30-[CSBuiltInVoiceTrigger start]_block_invoke.60
- __30-[CSBuiltInVoiceTrigger start]_block_invoke.67
- __30-[CSBuiltInVoiceTrigger start]_block_invoke.77
- __30-[CSBuiltInVoiceTrigger start]_block_invoke.80
- __30-[CSBuiltInVoiceTrigger start]_block_invoke_2.61
- __30-[CSBuiltInVoiceTrigger start]_block_invoke_2.68
- __30-[CSBuiltInVoiceTrigger start]_block_invoke_2.78
- __30-[CSBuiltInVoiceTrigger start]_block_invoke_3.69
- __35-[CSBuiltInVoiceTrigger _setAsset:]_block_invoke.104
- __39-[CSBuiltInVoiceTrigger _stopListening]_block_invoke.140
- __41-[CSAssetManager initWithDownloadOption:]_block_invoke.19
- __41-[CSAssetManager initWithDownloadOption:]_block_invoke.23
- __42-[CSFileAudioInjectionBuiltInEngine start]_block_invoke.20
- __42-[CSRemoteControlClient didDeviceConnect:]_block_invoke.74
- __44-[CSBuiltInVoiceTrigger _stopAPVoiceTrigger]_block_invoke.153
- __46-[CSHybridEndpointAnalyzer processTaskString:]_block_invoke.405
- __46-[CSRemoteControlClient initWithRemoteDevice:]_block_invoke.12
- __46-[CSSiriAudioMessageRequestClient _connection]_block_invoke.5
- __48-[CSEndpointerXPCClient _createClientConnection]_block_invoke.146
- __48-[CSEndpointerXPCClient _createClientConnection]_block_invoke.147
- __48-[CSEndpointerXPCClient _createClientConnection]_block_invoke.148
- __48-[CSSmartSiriVolume _startListenWithCompletion:]_block_invoke.65
- __48-[CSSpeechController CSXPCClient:didDisconnect:]_block_invoke.378
- __48-[CSXPCClient triggerInfoForContext:completion:]_block_invoke.62
- __49-[CSAssetController _downloadAsset:withComplete:]_block_invoke.344
- __49-[CSVoiceTriggerFirstPassHearstAP _stopListening]_block_invoke.31
- __49-[CSVoiceTriggerFirstPassJarvisAP _stopListening]_block_invoke.26
- __50-[CSSiriSpeechRecorder _playPhaticWithCompletion:]_block_invoke.306
- __50-[CSSpeechManager audioProviderWithContext:error:]_block_invoke.51
- __52-[CSBuiltInVoiceTrigger _startListenWithCompletion:]_block_invoke.131
- __52-[CSBuiltInVoiceTrigger _startListenWithCompletion:]_block_invoke.133
- __52-[CSSelfTriggerDetector _startListenWithCompletion:]_block_invoke.25
- __52-[CSSpeechController setCurrentRecordContext:error:]_block_invoke.245
- __52-[CSSpeechController setCurrentRecordContext:error:]_block_invoke.246
- __52-[CSSpeechManager _setupVoiceTriggerWithCompletion:]_block_invoke.44
- __52-[CSVoiceTriggerAssetHandlerMac triggerAssetRefresh]_block_invoke.29
- __53-[CSRemoteControlClient _transferFile:at:completion:]_block_invoke.163
- __53-[CSRemoteControlClient _transferFile:at:completion:]_block_invoke.164
- __53-[CSXPCClient acousticSLResultForContext:completion:]_block_invoke.54
- __54-[CSAssetController fetchRemoteMetaOfType:allowRetry:]_block_invoke.324
- __54-[CSAttSiriMitigationAssetHandler triggerAssetRefresh]_block_invoke.32
- __54-[CSEndpointAnalyzerBase logFeaturesWithEvent:locale:]_block_invoke.39
- __54-[CSEndpointAnalyzerBase logFeaturesWithEvent:locale:]_block_invoke_2.40
- __54-[CSSelfTriggerDetector _stopListeningWithCompletion:]_block_invoke.30
- __54-[CSSpeechController prepareRecordWithSettings:error:]_block_invoke.230
- __54-[CSSpeechController prepareRecordWithSettings:error:]_block_invoke.239
- __55-[CSSpeechController startRecordingWithSettings:error:]_block_invoke.279
- __55-[CSSpeechController startRecordingWithSettings:error:]_block_invoke.280
- __55-[CSSpeechController startRecordingWithSettings:error:]_block_invoke.288
- __56-[CSEndpointAnalyzerBase processASRFeatures:fromServer:]_block_invoke.33
- __56-[CSSiriSpeechRecorder performBlockAfterAlerts:timeout:]_block_invoke.323
- __56-[CSVoiceTriggerSecondPass _initializeMediaPlayingState]_block_invoke.73
- __56-[CSVoiceTriggerSecondPass _initializeMediaPlayingState]_block_invoke_2.74
- __58-[CSRemoteControlClient exchangeRemoteDeviceProtocolInfo:]_block_invoke.294
- __58-[CSSiriAudioPlaybackService _stopAllRequests:completion:]_block_invoke.27
- __59-[CSConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.6
- __59-[CSConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.8
- __59-[CSConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.9
- __60-[CSSpeechController handleStopRecordingRequestWithOptions:]_block_invoke.308
- __60-[CSXPCClient audioStreamWithRequest:streamName:completion:]_block_invoke.48
- __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.60
- __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.61
- __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.64
- __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.66
- __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.67
- __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.72
- __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.73
- __61-[CSRemoraEndpointAnalyzer osdAnalyzer:didUpdateOSDFeatures:]_block_invoke.75
- __62-[CSRemoraEndpointAnalyzer processAudioSamplesAsynchronously:]_block_invoke.54
- __62-[CSRemoraEndpointAnalyzer processAudioSamplesAsynchronously:]_block_invoke.55
- __62-[CSVoiceTriggerFirstPassJarvisAP _startListenWithCompletion:]_block_invoke.23
- __64-[CSAssetController _startDownloadingAsset:progress:completion:]_block_invoke.351
- __64-[CSBuiltInVoiceTrigger _handleSecondPassResult:deviceId:error:]_block_invoke.194
- __64-[CSEndpointerAssetManager _registerForAssetUpdateNotifications]_block_invoke.312
- __64-[CSSmartSiriVolume _startListenPollingWithInterval:completion:]_block_invoke.60
- __64-[CSVoiceTriggerSecondPass _syncVoiceProfileEmbeddingsToExclave]_block_invoke.271
- __65-[CSVoiceIdXPCConnection _handleImplicitUtteranceMessage:client:]_block_invoke.18
- __67-[CSSmartSiriVolume startSmartSiriVolumeWithAudioProviderSelector:]_block_invoke.53
- __68-[CSBuiltInVoiceTrigger _startListenPollingWithInterval:completion:]_block_invoke.124
- __68-[CSSelfTriggerDetector _startListenPollingWithInterval:completion:]_block_invoke.13
- __68-[CSTrialAssetDownloadMonitor _validateDownloadedAssetForAssetType:]_block_invoke.49
- __68-[CSTrialAssetDownloadMonitor _validateDownloadedAssetForAssetType:]_block_invoke.50
- __68-[CSVoiceTriggerSecondPass _processSecondPassInExclave:rejectBlock:]_block_invoke.134
- __68-[CSVoiceTriggerSecondPass _processSecondPassInExclave:rejectBlock:]_block_invoke.137
- __70-[CSSiriSpeechRecorder _startAudioPlaybackRequest:options:completion:]_block_invoke.326
- __71-[CSSpeechManager activationEventNotificationHandler:event:completion:]_block_invoke.85
- __71-[CSSpeechManager activationEventNotificationHandler:event:completion:]_block_invoke_2.86
- __72-[CSVoiceTriggerFirstPassJarvis _handleSecondPassResult:deviceId:error:]_block_invoke.54
- __72-[CSVoiceTriggerFirstPassJarvis _handleSecondPassResult:deviceId:error:]_block_invoke.55
- __73-[CSSiriSpeechRecorder _performTwoShotPromptForType:withOverride:atTime:]_block_invoke.303
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.413
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.414
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.415
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.416
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.417
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.419
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.420
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.423
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.428
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke.432
- __76-[CSHybridEndpointAnalyzer processOSDFeatures:withFrameDurationMs:withMHID:]_block_invoke_2.421
- __76-[CSVoiceTriggerHearstAPEnabledPolicy _addVoiceTriggerHearstAPEnabledPolicy]_block_invoke.10
- __76-[CSVoiceTriggerHearstAPEnabledPolicy _addVoiceTriggerHearstAPEnabledPolicy]_block_invoke.11
- __76-[CSVoiceTriggerHearstAPEnabledPolicy _addVoiceTriggerHearstAPEnabledPolicy]_block_invoke.16
- __77-[CSBuiltInVoiceTrigger activationEventNotificationHandler:event:completion:]_block_invoke.199
- __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.111
- __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.115
- __77-[CSSiriSpeechRecorder startSpeechCaptureWithContext:willStartHandler:error:]_block_invoke.122
- __78-[CSRemoteControlClient transferVoiceTriggerAsset:forLanguageCode:completion:]_block_invoke.203
- __78-[CSSiriSpeechRecorder _speechControllerDidStartRecording:successfully:error:]_block_invoke.202
- __79-[CSVoiceProfileRetrainManager CSVoiceTriggerEnabledMonitor:didReceiveEnabled:]_block_invoke.18
- __79-[CSVoiceTriggerFileLogger _logVTResult:metaFilePath:audioFilePath:completion:]_block_invoke.56
- __79-[CSVoiceTriggerFileLogger _logVTResult:metaFilePath:audioFilePath:completion:]_block_invoke.58
- __80-[CSAttSiriMitigationAssetHandler _getMitigationAssetWithEndpointId:completion:]_block_invoke.25
- __80-[CSSiriSpeechRecorder _speechControllerRequestsOperation:forReason:completion:]_block_invoke.270
- __80-[CSVoiceTriggerFirstPassHearstAP _startListenWithAudioProviderUUID:completion:]_block_invoke.27
- __82-[CSVoiceTriggerSecondPass _voiceTriggerFirstPassDidDetectKeywordFrom:completion:]_block_invoke.102
- __82-[CSVoiceTriggerSecondPass _voiceTriggerFirstPassDidDetectKeywordFrom:completion:]_block_invoke.109
- __82-[CoreSpeechXPC voiceTriggerJarvisLanguageList:jarvisSelectedLanguage:completion:]_block_invoke.24
- __84-[CSSiriSpeechRecorder speechControllerLPCMRecordBufferAvailable:buffer:recordedAt:]_block_invoke.234
- __85-[CSRemoteControlClient transferInterstitialAudioFiles:interstitialLevel:completion:]_block_invoke.255
- __85-[CSSiriSpeechRecorder endpointer:didDetectHardEndpointAtTime:withMetrics:eventType:]_block_invoke.282
- __85-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:withSecureAsset:languageCode:]_block_invoke.34
- __85-[CSVoiceProfileRetrainManager _runRetrainerWithAssets:withSecureAsset:languageCode:]_block_invoke.36
- __85-[CSVoiceTriggerFirstPassRemora activationEventNotificationHandler:event:completion:]_block_invoke.118
- __85-[CSVoiceTriggerFirstPassRemora activationEventNotificationHandler:event:completion:]_block_invoke.120
- __87-[CSVoiceTriggerFirstPassHearstAP _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:]_block_invoke.49
- __88-[CSVoiceTriggerFirstPassRemora _handleRemoraTriggerEvent:secondPassRequest:completion:]_block_invoke.136
- __93-[CSFileAudioInjectionEngine injectAudio:withScaleFactor:outASBD:playbackStarted:completion:]_block_invoke.19
- __93-[CSFileAudioInjectionEngine injectAudio:withScaleFactor:outASBD:playbackStarted:completion:]_block_invoke.22
- __93-[CSVoiceTriggerSecondPass _handleVoiceTriggerFirstPassFromAOP:audioProviderUUID:completion:]_block_invoke.152
- __96-[CSVoiceTriggerFirstPassHearst _handleRemoteMicVoiceTriggerEvent:secondPassRequest:completion:]_block_invoke.107
- __96-[CSVoiceTriggerFirstPassHearst _handleRemoteMicVoiceTriggerEvent:secondPassRequest:completion:]_block_invoke.97
- __96-[CSVoiceTriggerFirstPassHearst _handleRemoteMicVoiceTriggerEvent:secondPassRequest:completion:]_block_invoke_2.109
- __97-[CSSiriSpeechRecorder speechControllerDidDetectVoiceTriggerTwoShot:atTime:wantsAudibleFeedback:]_block_invoke.248
- __97-[CSSiriSpeechRecorder speechControllerDidDetectVoiceTriggerTwoShot:atTime:wantsAudibleFeedback:]_block_invoke.252
- __97-[CSVoiceTriggerSecondPass _handleVoiceTriggerFirstPassFromExclave:audioProviderUUID:completion:]_block_invoke.90
- __Block_byref_object_copy_.11075
- __Block_byref_object_copy_.12317
- __Block_byref_object_copy_.12736
- __Block_byref_object_copy_.13676
- __Block_byref_object_copy_.1379
- __Block_byref_object_copy_.14010
- __Block_byref_object_copy_.14885
- __Block_byref_object_copy_.15027
- __Block_byref_object_copy_.16595
- __Block_byref_object_copy_.1667
- __Block_byref_object_copy_.16894
- __Block_byref_object_copy_.18188
- __Block_byref_object_copy_.19049
- __Block_byref_object_copy_.19504
- __Block_byref_object_copy_.20504
- __Block_byref_object_copy_.20753
- __Block_byref_object_copy_.2137
- __Block_byref_object_copy_.21412
- __Block_byref_object_copy_.22001
- __Block_byref_object_copy_.22745
- __Block_byref_object_copy_.23416
- __Block_byref_object_copy_.24675
- __Block_byref_object_copy_.25169
- __Block_byref_object_copy_.2550
- __Block_byref_object_copy_.25970
- __Block_byref_object_copy_.3492
- __Block_byref_object_copy_.3681
- __Block_byref_object_copy_.3876
- __Block_byref_object_copy_.4490
- __Block_byref_object_copy_.6091
- __Block_byref_object_copy_.7062
- __Block_byref_object_copy_.76
- __Block_byref_object_copy_.7959
- __Block_byref_object_copy_.8541
- __Block_byref_object_copy_.9547
- __Block_byref_object_dispose_.11076
- __Block_byref_object_dispose_.12318
- __Block_byref_object_dispose_.12737
- __Block_byref_object_dispose_.13677
- __Block_byref_object_dispose_.1380
- __Block_byref_object_dispose_.14011
- __Block_byref_object_dispose_.14886
- __Block_byref_object_dispose_.15028
- __Block_byref_object_dispose_.16596
- __Block_byref_object_dispose_.1668
- __Block_byref_object_dispose_.16895
- __Block_byref_object_dispose_.18189
- __Block_byref_object_dispose_.19050
- __Block_byref_object_dispose_.19505
- __Block_byref_object_dispose_.20505
- __Block_byref_object_dispose_.20754
- __Block_byref_object_dispose_.2138
- __Block_byref_object_dispose_.21413
- __Block_byref_object_dispose_.22002
- __Block_byref_object_dispose_.22746
- __Block_byref_object_dispose_.23417
- __Block_byref_object_dispose_.24676
- __Block_byref_object_dispose_.25170
- __Block_byref_object_dispose_.2551
- __Block_byref_object_dispose_.25971
- __Block_byref_object_dispose_.3493
- __Block_byref_object_dispose_.3682
- __Block_byref_object_dispose_.3877
- __Block_byref_object_dispose_.4491
- __Block_byref_object_dispose_.6092
- __Block_byref_object_dispose_.7063
- __Block_byref_object_dispose_.77
- __Block_byref_object_dispose_.7960
- __Block_byref_object_dispose_.8542
- __Block_byref_object_dispose_.9548
- __OBJC_$_CLASS_METHODS_CSAudioConverter
- __OBJC_$_CLASS_METHODS_CSRecordTypeSpeechEventConverter
- __OBJC_$_INSTANCE_METHODS_CSAudioConverter
- __OBJC_$_INSTANCE_METHODS_CSSiriAudioMessageRequestClient
- __OBJC_$_INSTANCE_METHODS_SSRDonationUtteranceData
- __OBJC_$_INSTANCE_METHODS_SSREnrollmentSamplingMetaData
- __OBJC_$_INSTANCE_VARIABLES_CSAudioConverter
- __OBJC_$_INSTANCE_VARIABLES_CSSiriAudioMessageRequestClient
- __OBJC_$_INSTANCE_VARIABLES_SSRDonationUtteranceData
- __OBJC_$_INSTANCE_VARIABLES_SSREnrollmentSamplingMetaData
- __OBJC_$_PROP_LIST_CSAudioConverter
- __OBJC_$_PROP_LIST_CSSiriAudioMessageRequestClient
- __OBJC_$_PROP_LIST_SSRDonationUtteranceData
- __OBJC_$_PROP_LIST_SSREnrollmentSamplingMetaData
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CSAudioConverterDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CSSiriAudioMessageRequestService
- __OBJC_$_PROTOCOL_METHOD_TYPES_CSAudioConverterDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_CSSiriAudioMessageRequestService
- __OBJC_$_PROTOCOL_REFS_CSAudioConverterDelegate
- __OBJC_$_PROTOCOL_REFS_CSSiriAudioMessageRequestService
- __OBJC_CLASS_PROTOCOLS_$_CSVoiceTriggerFileLogger
- __OBJC_CLASS_RO_$_CSAudioConverter
- __OBJC_CLASS_RO_$_CSRecordTypeSpeechEventConverter
- __OBJC_CLASS_RO_$_CSSiriAudioMessageRequestClient
- __OBJC_CLASS_RO_$_SSRDonationUtteranceData
- __OBJC_CLASS_RO_$_SSREnrollmentSamplingMetaData
- __OBJC_LABEL_PROTOCOL_$_CSAudioConverterDelegate
- __OBJC_LABEL_PROTOCOL_$_CSSiriAudioMessageRequestService
- __OBJC_METACLASS_RO_$_CSAudioConverter
- __OBJC_METACLASS_RO_$_CSRecordTypeSpeechEventConverter
- __OBJC_METACLASS_RO_$_CSSiriAudioMessageRequestClient
- __OBJC_METACLASS_RO_$_SSRDonationUtteranceData
- __OBJC_METACLASS_RO_$_SSREnrollmentSamplingMetaData
- __OBJC_PROTOCOL_$_CSAudioConverterDelegate
- __OBJC_PROTOCOL_$_CSSiriAudioMessageRequestService
- __OBJC_PROTOCOL_REFERENCE_$_CSSiriAudioMessageRequestService
- __ZNKSt3__111__copy_implclB8ne200100IPNS_6vectorINS2_IfNS_9allocatorIfEEEENS3_IS5_EEEES8_S8_EENS_4pairIT_T1_EESA_T0_SB_
- __ZNKSt3__111__copy_implclB8ne200100IPNS_6vectorIfNS_9allocatorIfEEEES6_S6_EENS_4pairIT_T1_EES8_T0_S9_
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt12out_of_rangeC1B8ne200100EPKc
- __ZNSt3__110unique_ptrI15SmartSiriVolumeNS_14default_deleteIS1_EEE5resetB8ne200100EPS1_
- __ZNSt3__110unique_ptrIN10corespeech25CSAudioCircularBufferImplIhEENS_14default_deleteIS3_EEE5resetB8ne200100EPS3_
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorINS_4pairIfjEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS7_m
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIPjEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIfEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIjEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__120__throw_out_of_rangeB8ne200100EPKc
- __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorINS_6vectorINS3_IfNS2_IfEEEENS2_IS5_EEEEEEPS7_EEED2B8ne200100Ev
- __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorINS_6vectorIfNS2_IfEEEEEEPS5_EEED2B8ne200100Ev
- __ZNSt3__135__uninitialized_allocator_copy_implB8ne200100INS_9allocatorINS_6vectorINS2_IfNS1_IfEEEENS1_IS4_EEEEEEPS6_S8_S8_EET2_RT_T0_T1_S9_
- __ZNSt3__135__uninitialized_allocator_copy_implB8ne200100INS_9allocatorINS_6vectorIfNS1_IfEEEEEEPS4_S6_S6_EET2_RT_T0_T1_S7_
- __ZNSt3__16vectorINS0_INS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEEENS1_IS7_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorINS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorINS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEE16__destroy_vectorclB8ne200100Ev
- __ZNSt3__16vectorINS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEE16__init_with_sizeB8ne200100IPS5_S9_EEvT_T0_m
- __ZNSt3__16vectorINS0_INS0_IfNS_9allocatorIfEEEENS1_IS3_EEEENS1_IS5_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE16__destroy_vectorclB8ne200100Ev
- __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE16__init_with_sizeB8ne200100IPS3_S7_EEvT_T0_m
- __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE18__assign_with_sizeB8ne200100IPS3_S7_EEvT_T0_l
- __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEE5clearB8ne200100Ev
- __ZNSt3__16vectorINS0_IfNS_9allocatorIfEEEENS1_IS3_EEEC2B8ne200100EmRKS3_
- __ZNSt3__16vectorINS_4pairIfjEENS_9allocatorIS2_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIfNS_9allocatorIfEEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorIfNS_9allocatorIfEEE16__init_with_sizeB8ne200100IPfS5_EEvT_T0_m
- __ZNSt3__16vectorIfNS_9allocatorIfEEE18__assign_with_sizeB8ne200100IPfS5_EEvT_T0_l
- __ZNSt3__16vectorIfNS_9allocatorIfEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIfNS_9allocatorIfEEEC2B8ne200100EmRKf
- __ZNSt3__16vectorIjNS_9allocatorIjEEE20__throw_length_errorB8ne200100Ev
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- ___46-[CSSiriAudioMessageRequestClient _connection]_block_invoke
- ___58-[CSVoiceTriggerFirstPassHearstAP _transitHearstAPEnable:]_block_invoke
- ___72-[CSSiriAudioMessageRequestClient forceReleaseAllAudioMessageRetainLock]_block_invoke
- ___72-[CSSiriAudioMessageRequestClient getAudioFileWithRequestId:completion:]_block_invoke
- ___72-[CSSiriAudioMessageRequestClient getAudioFileWithRequestId:completion:]_block_invoke_2
- ___78-[CSSiriAudioMessageRequestClient releaseAudioMessageRetainLockFromRequestId:]_block_invoke
- ___96-[CSAudioConverter _convertBufferedLPCM:allowPartial:timestamp:arrivalTimestampToAudioRecorder:]_block_invoke
- ___RegisterOpusEncoder_block_invoke
- ___block_descriptor_40_e8_32bs_e28_v24?0"NSString"8"NSURL"16l
- ___block_descriptor_48_e8_32w40w_e5_v8?0l
- ___block_descriptor_56_e8_32s40s48s_e24_v24?0"NSURL"8?<v?>16l
- ___block_descriptor_65_e8_32s40s48r_e86_i32?0^I8^{AudioBufferList=I[1{AudioBuffer=II^v}]}16^^{AudioStreamPacketDescription}24l
- ___copy_helper_block_e8_32w40w
- ___destroy_helper_block_e8_32w40w
- __block_literal_global.10.20240
- __block_literal_global.10.21256
- __block_literal_global.10.9999
- __block_literal_global.10024
- __block_literal_global.10235
- __block_literal_global.1027
- __block_literal_global.10461
- __block_literal_global.10933
- __block_literal_global.11.3600
- __block_literal_global.11105
- __block_literal_global.1123
- __block_literal_global.11375
- __block_literal_global.11473
- __block_literal_global.11595
- __block_literal_global.117
- __block_literal_global.11905
- __block_literal_global.12.11360
- __block_literal_global.12.17225
- __block_literal_global.1200
- __block_literal_global.12058
- __block_literal_global.12524
- __block_literal_global.12640
- __block_literal_global.12868
- __block_literal_global.13.20343
- __block_literal_global.13.21257
- __block_literal_global.13.25090
- __block_literal_global.132
- __block_literal_global.13262
- __block_literal_global.13319
- __block_literal_global.13753
- __block_literal_global.13771
- __block_literal_global.13884
- __block_literal_global.142
- __block_literal_global.14409
- __block_literal_global.14494
- __block_literal_global.15014
- __block_literal_global.1506
- __block_literal_global.15061
- __block_literal_global.15680
- __block_literal_global.16.12525
- __block_literal_global.16.20241
- __block_literal_global.16.25091
- __block_literal_global.16.9784
- __block_literal_global.16147
- __block_literal_global.16156
- __block_literal_global.16202
- __block_literal_global.16217
- __block_literal_global.16468
- __block_literal_global.16543
- __block_literal_global.16655
- __block_literal_global.17209
- __block_literal_global.17224
- __block_literal_global.17281
- __block_literal_global.173
- __block_literal_global.17922
- __block_literal_global.18.13854
- __block_literal_global.18.18786
- __block_literal_global.18.20344
- __block_literal_global.18210
- __block_literal_global.18583
- __block_literal_global.18664
- __block_literal_global.18803
- __block_literal_global.189
- __block_literal_global.18916
- __block_literal_global.18961
- __block_literal_global.19.20242
- __block_literal_global.19096
- __block_literal_global.19389
- __block_literal_global.19528
- __block_literal_global.19604
- __block_literal_global.19803
- __block_literal_global.1996
- __block_literal_global.2
- __block_literal_global.20.12507
- __block_literal_global.20226
- __block_literal_global.20239
- __block_literal_global.20367
- __block_literal_global.20417
- __block_literal_global.20452
- __block_literal_global.20581
- __block_literal_global.206
- __block_literal_global.211
- __block_literal_global.21254
- __block_literal_global.2159
- __block_literal_global.21716
- __block_literal_global.21883
- __block_literal_global.22.16439
- __block_literal_global.22.20243
- __block_literal_global.22032
- __block_literal_global.22319
- __block_literal_global.22537
- __block_literal_global.22623
- __block_literal_global.2267
- __block_literal_global.22888
- __block_literal_global.23656
- __block_literal_global.2385
- __block_literal_global.23990
- __block_literal_global.24
- __block_literal_global.24321
- __block_literal_global.24480
- __block_literal_global.24532
- __block_literal_global.24711
- __block_literal_global.24816
- __block_literal_global.24949
- __block_literal_global.25.20244
- __block_literal_global.25058
- __block_literal_global.25089
- __block_literal_global.25766
- __block_literal_global.25981
- __block_literal_global.26268
- __block_literal_global.26281
- __block_literal_global.2647
- __block_literal_global.2743
- __block_literal_global.29.20245
- __block_literal_global.293
- __block_literal_global.30.23962
- __block_literal_global.3001
- __block_literal_global.303
- __block_literal_global.306
- __block_literal_global.31.18772
- __block_literal_global.3228
- __block_literal_global.3384
- __block_literal_global.343
- __block_literal_global.343.11040
- __block_literal_global.3552
- __block_literal_global.3599
- __block_literal_global.3671
- __block_literal_global.3915
- __block_literal_global.4.24481
- __block_literal_global.417
- __block_literal_global.44.8647
- __block_literal_global.4928
- __block_literal_global.5.26282
- __block_literal_global.5142
- __block_literal_global.5403
- __block_literal_global.5687
- __block_literal_global.5758
- __block_literal_global.5783
- __block_literal_global.596
- __block_literal_global.6.24706
- __block_literal_global.60.10454
- __block_literal_global.6152
- __block_literal_global.62
- __block_literal_global.63
- __block_literal_global.6307
- __block_literal_global.64
- __block_literal_global.6594
- __block_literal_global.677
- __block_literal_global.7.21255
- __block_literal_global.718
- __block_literal_global.742
- __block_literal_global.8.1180
- __block_literal_global.8.26283
- __block_literal_global.8130
- __block_literal_global.8690
- __block_literal_global.8742
- __block_literal_global.8762
- __block_literal_global.9.20342
- __block_literal_global.9.24810
- __block_literal_global.9144
- __block_literal_global.945
- __block_literal_global.9658
- __block_literal_global.9801
- _block_invoke.enableHeartbeat
- _block_invoke.enableHeartbeat.10231
- _compensateChannelDataIfNeeded:receivedNumChannels:.heartbeat.13664
- _dlsym
- _handleAudioChunk:.heartbeat_CORESPEECH_VOICETRIGGER_FIRSTPASS_LPCM_RECORD_BUFFER_AVAILABLE.17856
- _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.10216
- _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.17848
- _keywordAnalyzerNDAPI:hasResultAvailable:forChannel:.heartbeat.25452
- _objc_msgSend$_clearOldGeckoLoggingFiles
- _objc_msgSend$_configureAudioConverter:
- _objc_msgSend$_convertBufferedLPCM:allowPartial:timestamp:arrivalTimestampToAudioRecorder:
- _objc_msgSend$_getOEPAssetWithLanguage:
- _objc_msgSend$_hasHearstRoutedAndNotInSplitter
- _objc_msgSend$_newConnection
- _objc_msgSend$_transitHearstAPEnable:
- _objc_msgSend$assetForAssetType:resourcePath:configVersion:assetProvider:assetVariant:identity:assistantLanguageCode:uafAssetVersion:
- _objc_msgSend$assetVersionForConfig:
- _objc_msgSend$audioConverterBitrate
- _objc_msgSend$audioConverterDidConvertPackets:packets:durationInSec:timestamp:arrivalTimestampToAudioRecorder:
- _objc_msgSend$convertToEnrollmentTriggerPhraseWithPhId:
- _objc_msgSend$convertToUtteranceDataWithDonationString:
- _objc_msgSend$dictionaryRepresentation
- _objc_msgSend$forceReleaseAllAudioMessageRetainLock
- _objc_msgSend$geckoLoggingEnabled
- _objc_msgSend$initWithAssetType:language:regionId:
- _objc_msgSend$initWithAttendingType:startAttendingHostTime:useVAD:useOwnVoiceVAD:useBoron:startOfSpeechThresholdInMs:prependAudioDuration:timeoutThresholdInSec:triggerType:audioStreamHoldingDurationInSec:audioRecordType:deviceId:attendingListeningType:pauseDurationThreshold:maxPauseDelay:
- _objc_msgSend$initWithConfigFile:sampleRate:context:queue:delegate:
- _objc_msgSend$initWithSelectionStatus:voiceProfileId:
- _objc_msgSend$initWithSpeechManager:fileLoggingEnabled:geckoLoggingEnabled:
- _objc_msgSend$installedAssetWithConfig:
- _objc_msgSend$language
- _objc_msgSend$opusNarrowBandASBD
- _objc_msgSend$replaceBytesInRange:withBytes:length:
- _objc_msgSend$rootQueueWithFixedPriority:
- _objc_msgSend$setGeckoLoggingEnabled:
- _objc_msgSend$switchToNewAssetsForAssetType:
- _objc_msgSend$xpcConnectionUUIDString
- _objc_retainAutoreleaseReturnValue
- kBypassSecondPassVoiceTrigger_block_invoke.heartbeat
- sharedController.onceToken.11104
- sharedController.sharedController.11106
- sharedHandler.onceToken.1026
- sharedHandler.onceToken.18582
- sharedHandler.onceToken.24710
- sharedHandler.sharedHandler.1028
- sharedHandler.sharedHandler.18584
- sharedHandler.sharedHandler.24712
- sharedHandlerDisabledOnDeviceCompilation.onceToken.24705
- sharedHandlerDisabledOnDeviceCompilation.sharedHandler.24707
- sharedInstance._sharedInstance.10934
- sharedInstance._sharedInstance.12059
- sharedInstance._sharedInstance.13320
- sharedInstance._sharedInstance.13885
- sharedInstance._sharedInstance.16203
- sharedInstance._sharedInstance.16469
- sharedInstance._sharedInstance.16544
- sharedInstance._sharedInstance.18917
- sharedInstance._sharedInstance.19390
- sharedInstance._sharedInstance.19605
- sharedInstance._sharedInstance.22320
- sharedInstance._sharedInstance.22889
- sharedInstance._sharedInstance.24533
- sharedInstance._sharedInstance.25982
- sharedInstance._sharedInstance.26269
- sharedInstance._sharedInstance.2648
- sharedInstance._sharedInstance.3002
- sharedInstance._sharedInstance.5404
- sharedInstance._sharedInstance.5759
- sharedInstance._sharedInstance.6308
- sharedInstance._sharedInstance.678
- sharedInstance._sharedInstance.719
- sharedInstance._sharedInstance.8743
- sharedInstance.onceToken.10023
- sharedInstance.onceToken.10932
- sharedInstance.onceToken.1199
- sharedInstance.onceToken.12057
- sharedInstance.onceToken.12639
- sharedInstance.onceToken.13318
- sharedInstance.onceToken.13883
- sharedInstance.onceToken.14408
- sharedInstance.onceToken.14493
- sharedInstance.onceToken.15013
- sharedInstance.onceToken.16201
- sharedInstance.onceToken.16467
- sharedInstance.onceToken.16542
- sharedInstance.onceToken.16654
- sharedInstance.onceToken.17208
- sharedInstance.onceToken.17280
- sharedInstance.onceToken.188
- sharedInstance.onceToken.18802
- sharedInstance.onceToken.18915
- sharedInstance.onceToken.19388
- sharedInstance.onceToken.19603
- sharedInstance.onceToken.20225
- sharedInstance.onceToken.20366
- sharedInstance.onceToken.20451
- sharedInstance.onceToken.20580
- sharedInstance.onceToken.21715
- sharedInstance.onceToken.21882
- sharedInstance.onceToken.22031
- sharedInstance.onceToken.22318
- sharedInstance.onceToken.22622
- sharedInstance.onceToken.22887
- sharedInstance.onceToken.24320
- sharedInstance.onceToken.24531
- sharedInstance.onceToken.25765
- sharedInstance.onceToken.25980
- sharedInstance.onceToken.26267
- sharedInstance.onceToken.2646
- sharedInstance.onceToken.2742
- sharedInstance.onceToken.3000
- sharedInstance.onceToken.3383
- sharedInstance.onceToken.416
- sharedInstance.onceToken.4927
- sharedInstance.onceToken.5141
- sharedInstance.onceToken.5402
- sharedInstance.onceToken.5757
- sharedInstance.onceToken.595
- sharedInstance.onceToken.6306
- sharedInstance.onceToken.676
- sharedInstance.onceToken.717
- sharedInstance.onceToken.8741
- sharedInstance.onceToken.9800
- sharedInstance.sSharedInstance.17282
- sharedInstance.sharedInstance.12641
- sharedInstance.sharedInstance.14495
- sharedInstance.sharedInstance.17210
- sharedInstance.sharedInstance.18804
- sharedInstance.sharedInstance.20227
- sharedInstance.sharedInstance.20453
- sharedInstance.sharedInstance.21884
- sharedInstance.sharedInstance.22033
- sharedInstance.sharedInstance.25767
- sharedInstance.sharedInstance.3385
- sharedInstance.sharedInstance.4929
- sharedInstance.sharedInstance.5143
- sharedInstance.sharedManager.24322
- sharedInstance.sharedPolicy.1201
- sharedInstance.sharedPolicy.20368
- sharedInstance.sharedPolicy.22624
- sharedInstance.sharedProvider.21717
- sharedManager.onceToken.16146
- sharedManager.onceToken.18209
- sharedManager.onceToken.5782
- sharedManager.onceToken.6151
- sharedManager.onceToken.6593
- sharedManager.sharedManager.16148
- sharedManager.sharedManager.5784
- sharedManager.sharedManager.6153
- sharedManager.sharedManager.6595
- sharedMonitor.onceToken.19527
- sharedMonitor.sharedMonitor.19529
- sharedService.onceToken.15060
- sharedService.onceToken.23989
- sharedService.sharedService.23991

```
