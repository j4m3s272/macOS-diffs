## AVConference

> `/System/Library/PrivateFrameworks/AVConference.framework/Versions/A/AVConference`

```diff

-2145.62.5.2.0
-  __TEXT.__text: 0x78259c
-  __TEXT.__auth_stubs: 0x5480
-  __TEXT.__objc_methlist: 0x34e48
-  __TEXT.__const: 0x185d0
-  __TEXT.__cstring: 0x8b86a
-  __TEXT.__oslogstring: 0x1132e5
-  __TEXT.__gcc_except_tab: 0x2e08
+2175.14.1.0.0
+  __TEXT.__text: 0x788a68
+  __TEXT.__auth_stubs: 0x5490
+  __TEXT.__objc_methlist: 0x35140
+  __TEXT.__const: 0x185f0
+  __TEXT.__cstring: 0x8c136
+  __TEXT.__oslogstring: 0x1143cd
+  __TEXT.__gcc_except_tab: 0x2e44
   __TEXT.__ustring: 0x2d4
-  __TEXT.__unwind_info: 0x10790
+  __TEXT.__unwind_info: 0x10848
   __TEXT.__objc_classname: 0x4e9a
-  __TEXT.__objc_methname: 0x7ba5f
-  __TEXT.__objc_methtype: 0x27d97
-  __TEXT.__objc_stubs: 0x4cc60
+  __TEXT.__objc_methname: 0x7c2cf
+  __TEXT.__objc_methtype: 0x27ec5
+  __TEXT.__objc_stubs: 0x4d240
   __DATA_CONST.__got: 0x1650
-  __DATA_CONST.__const: 0x35f0
+  __DATA_CONST.__const: 0x3638
   __DATA_CONST.__objc_classlist: 0x12d8
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x490
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x16198
+  __DATA_CONST.__objc_selrefs: 0x16300
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x10c8
   __DATA_CONST.__objc_arraydata: 0x25e0
-  __AUTH_CONST.__auth_got: 0x2a58
+  __AUTH_CONST.__auth_got: 0x2a60
   __AUTH_CONST.__auth_ptr: 0xd8
-  __AUTH_CONST.__const: 0x7a08
-  __AUTH_CONST.__cfstring: 0x256a0
-  __AUTH_CONST.__objc_const: 0x62ac0
-  __AUTH_CONST.__objc_intobj: 0x43f8
-  __AUTH_CONST.__objc_arrayobj: 0x1b00
+  __AUTH_CONST.__const: 0x7b18
+  __AUTH_CONST.__cfstring: 0x259e0
+  __AUTH_CONST.__objc_const: 0x63010
+  __AUTH_CONST.__objc_intobj: 0x44a0
+  __AUTH_CONST.__objc_arrayobj: 0x1b18
   __AUTH_CONST.__objc_floatobj: 0x30
   __AUTH_CONST.__objc_doubleobj: 0x180
-  __AUTH_CONST.__objc_dictobj: 0x2f8
+  __AUTH_CONST.__objc_dictobj: 0x2d0
   __AUTH.__objc_data: 0xe60
   __AUTH.__data: 0x8
-  __DATA.__objc_ivar: 0x6bbc
+  __DATA.__objc_ivar: 0x6c44
   __DATA.__data: 0x7940
-  __DATA.__bss: 0x918
+  __DATA.__bss: 0x948
   __DATA.__common: 0x9
   __DATA_DIRTY.__objc_data: 0xae10
   __DATA_DIRTY.__data: 0x1f8

   - /usr/lib/libspindump.dylib
   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 4DDC14A8-0BAE-3247-ACAF-050ABFBA7259
-  Functions: 31361
-  Symbols:   61369
+  UUID: D6AC69F2-2198-39B2-92FE-4944A2A422DE
+  Functions: 31467
+  Symbols:   61570
   CStrings:  0
 
Symbols:
+ +[AVCAuditToken currentProcessToken]
+ +[VCAudioRelayIOController terminateWithReason:]
+ +[VCSessionMediaStreamConfigurationProvider addCodecConfigurationToStreamConfig:codecType:preferredMode:isV2Codec:]
+ +[VCSessionMediaStreamConfigurationProvider setUpCodecConfig:payload:preferredMode:]
+ +[VCSessionMediaStreamConfigurationProvider setUpV2CodecConfig:payload:preferredMode:]
+ -[AVCAuditToken isEqual:]
+ -[AVCRateController triggerDeferredDelegateCallbacks]
+ -[AVCSession handleEndConfigurationOnParticipantAdd:]
+ -[AVCSessionParticipant initWithParticipantID:data:delegate:queue:].cold.7
+ -[AVConferenceXPCServer appendClientAuditTokenToDictionary:clientAuditToken:]
+ -[VCAVFoundationCapture cameraFormatForWidthWithList:height:frameRate:formatList:].cold.1
+ -[VCAVFoundationCapture cameraFormatForWidthWithList:height:frameRate:formatList:].cold.2
+ -[VCAnsweringMachine destroyEventQueue]
+ -[VCAnsweringMachine enqueueInjectorAsset:blocksToDelay:]
+ -[VCAnsweringMachine enqueueInjectorAsset:blocksToDelay:].cold.1
+ -[VCAnsweringMachine flushEventQueue]
+ -[VCAnsweringMachine initWithConfiguration:delegate:delegateQueue:].cold.6
+ -[VCAnsweringMachine setUpAnnouncementAsset:isInitialAsset:]
+ -[VCAnsweringMachine setUpEventQueue]
+ -[VCAnsweringMachine setUpEventQueue].cold.1
+ -[VCAnsweringMachine setUpRealtimeContextWithToken:]
+ -[VCAnsweringMachine setUpRealtimeContextWithToken:].cold.1
+ -[VCAnsweringMachine setUpRealtimeContextWithToken:].cold.2
+ -[VCAnsweringMachine setUpRealtimeContextWithToken:].cold.3
+ -[VCAudioCaptionsSpeechTranslator addToCaptionTasksWithError:]
+ -[VCAudioCaptionsSpeechTranslator addToCaptionTasksWithError:].cold.1
+ -[VCAudioCaptionsSpeechTranslator addToCaptionTasksWithError:].cold.2
+ -[VCAudioPayloadConfig acc24Bitrate]
+ -[VCAudioPayloadConfig createSupportedBitratesForACC24]
+ -[VCAudioPayloadConfig isACC24FixedBitrateModeEnabled]
+ -[VCAudioPayloadConfig setIsACC24FixedBitrateModeEnabled:]
+ -[VCAudioRuleCollection isACC24ForGFTEnabled]
+ -[VCAudioRuleCollection isACC24ForU1Enabled]
+ -[VCAudioRuleCollection setIsACC24ForGFTEnabled:]
+ -[VCAudioRuleCollection setIsACC24ForU1Enabled:]
+ -[VCAudioRuleCollectionConfiguration addACC24]
+ -[VCAudioRuleCollectionConfiguration setAddACC24:]
+ -[VCAudioStream getCodecConfigForPayload:streamConfig:]
+ -[VCAudioStream shouldStartTransportSessionBeforeStream]
+ -[VCAudioStream updateOperatingMode:]
+ -[VCAudioStreamCodecConfig isACC24FixedBitrateModeEnabled]
+ -[VCAudioStreamCodecConfig setIsACC24FixedBitrateModeEnabled:]
+ -[VCAudioStreamConfig externalSampleReblockingEnabled]
+ -[VCAudioStreamConfig isACC24ForGFTEnabled]
+ -[VCAudioStreamConfig isACC24ForU1Enabled]
+ -[VCAudioStreamConfig setExternalSampleReblockingEnabled:]
+ -[VCAudioStreamConfig setIsACC24ForGFTEnabled:]
+ -[VCAudioStreamConfig setIsACC24ForU1Enabled:]
+ -[VCAudioTierPicker addPayloadsFromGFTPayloadsArray:isACC24Supported:]
+ -[VCAudioTierPicker addPayloadsFromGFTRedNumPayloadsDict:isDeviceClassWolf:isACC24Supported:]
+ -[VCAudioTierPicker setUpFeatureFlagToEnablementMapping]
+ -[VCAudioTierPicker setUpFeatureFlagToEnablementMapping].cold.1
+ -[VCAudioTransmitterConfig isACC24Enabled]
+ -[VCAudioTransmitterConfig setIsACC24Enabled:]
+ -[VCConnection setPreviousLinkFlags:]
+ -[VCConnection setPreviousRemoteLinkFlags:]
+ -[VCConnectionIDS applyLinkFlagsOverride:isLocal:]
+ -[VCDefaults separateString:]
+ -[VCMediaNegotiatorLocalConfiguration enableACC24ForGFT]
+ -[VCMediaNegotiatorLocalConfiguration enableACC24ForU1]
+ -[VCMediaNegotiatorLocalConfiguration setEnableACC24ForGFT:]
+ -[VCMediaNegotiatorLocalConfiguration setEnableACC24ForU1:]
+ -[VCMediaNegotiatorResultsAudio enableACC24ForU1]
+ -[VCMediaNegotiatorResultsAudio initWithACC24ForU1Enabled:]
+ -[VCMediaNegotiatorResultsAudio setEnableACC24ForU1:]
+ -[VCMediaNegotiatorStreamGroupConfiguration enableACC24ForGFT]
+ -[VCMediaNegotiatorStreamGroupConfiguration setEnableACC24ForGFT:]
+ -[VCMediaNegotiatorStreamGroupU1Configuration enableACC24ForU1]
+ -[VCMediaNegotiatorStreamGroupU1Configuration setEnableACC24ForU1:]
+ -[VCMediaStream configureDefaultMediaKeyIndexForStreamConfig:]
+ -[VCMediaStream handleStartTransportSessionCompletionBlockDidSucceed:withError:]
+ -[VCMediaStream initializeTransportSessionWithLocalNWEnpoint:clientAuditToken:error:]
+ -[VCMediaStream initializeTransportSessionWithLocalNWEnpoint:clientAuditToken:error:].cold.1
+ -[VCMediaStream isRCCMCipherSuiteWithStreamConfig:]
+ -[VCMediaStream setUpRTPWithLocalNWEndpoint:error:].cold.4
+ -[VCMediaStream shouldStartTransportSessionBeforeStream]
+ -[VCMediaStream startTransportSessionWithCompletion:]
+ -[VCMediaStreamManager capabilitiesForStream:mediaProtocolArgs:xpcArguments:clientAuditToken:error:]
+ -[VCMediaStreamManager newMediaProtocolArgsWithMediaProtocolArgs:nwEndpoint:clientAuditToken:]
+ -[VCMediaStreamMultiwayConfigAudio enableACC24ForGFT]
+ -[VCMediaStreamMultiwayConfigAudio setEnableACC24ForGFT:]
+ -[VCMediaStreamReceiveGroup streamConfigForStreamID:]
+ -[VCRateControlMLEnrollment cleanupTrainingDataFiles]
+ -[VCRateControlMLEnrollment removeFileAtPath:]
+ -[VCRateControlMLEnrollment removeFileAtPath:].cold.1
+ -[VCRateControlMLEnrollment setPFLPath].cold.1
+ -[VCRateControlMLEnrollment setPFLPath].cold.2
+ -[VCRateControlMLEnrollment setPFLPath].cold.3
+ -[VCSession reportInitialThermalLevel]
+ -[VCSession reportSatelliteNetworkStatusForConnection:]
+ -[VCSessionParticipantConfig isACC24ForGFTEnabled]
+ -[VCSessionParticipantConfig isACC24ForU1Enabled]
+ -[VCSessionParticipantConfig setIsACC24ForGFTEnabled:]
+ -[VCSessionParticipantConfig setIsACC24ForU1Enabled:]
+ -[VCSessionParticipantLocal feedbackDelegate]
+ -[VCSessionParticipantRemote updateACC24ExperimentOverrides]
+ -[VCSessionParticipantRemote updateAndHandleVideoMediaStall:]
+ -[VCTransportSessionMultiLink initWithLocalEndpoint:clientAuditToken:handlerQueue:context:eventHandler:options:error:]
+ -[VCTransportSessionMultiLink initWithLocalEndpoint:clientAuditToken:handlerQueue:context:eventHandler:options:error:].cold.1
+ -[VCTransportSessionMultiLink initWithLocalEndpoint:clientAuditToken:handlerQueue:context:eventHandler:options:error:].cold.2
+ -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:forSource:]
+ -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:forSource:].cold.1
+ -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:forSource:].cold.2
+ -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:forSource:].cold.3
+ -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:forSource:].cold.4
+ -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:forSource:].cold.5
+ -[VCVideoCaptureServer dispatchedStopSystemAudioForClientKey:forSource:]
+ -[VCVideoCaptureServer dispatchedStopSystemAudioForClientKey:forSource:].cold.1
+ -[VCVideoCaptureServer dispatchedStopSystemAudioForClientKey:forSource:].cold.2
+ GCC_except_table205
+ GCC_except_table213
+ GCC_except_table24
+ GCC_except_table89
+ GCC_except_table92
+ OBJC_IVAR_$_AVCRateController._isDelegateCallbackDeferralEnabled
+ OBJC_IVAR_$_AVCRateController._isProbingSequenceRequestCallbackDeferred
+ OBJC_IVAR_$_AVCRateController._isTargetBitrateChangedCallbackDeferred
+ OBJC_IVAR_$_AVCRateController._probingSequenceID
+ OBJC_IVAR_$_AVCRateController._probingSequenceSize
+ OBJC_IVAR_$_AVCSessionParticipant._localStateQueue
+ OBJC_IVAR_$_AVCSessionParticipant._stateQueueLock
+ OBJC_IVAR_$_AVCStatisticsCollector._processCompletionHandler
+ OBJC_IVAR_$_AVCStatisticsCollector._processCompletionHandlerLock
+ OBJC_IVAR_$_VCAVFoundationCapture._memojiWithoutDepthEnabled
+ OBJC_IVAR_$_VCAudioPayloadConfig._isACC24FixedBitrateModeEnabled
+ OBJC_IVAR_$_VCAudioRuleCollection._isACC24ForGFTEnabled
+ OBJC_IVAR_$_VCAudioRuleCollection._isACC24ForU1Enabled
+ OBJC_IVAR_$_VCAudioRuleCollectionConfiguration._addACC24
+ OBJC_IVAR_$_VCAudioStream._isACC24ForGFTEnabled
+ OBJC_IVAR_$_VCAudioStream._isACC24ForU1Enabled
+ OBJC_IVAR_$_VCAudioStreamCodecConfig._isACC24FixedBitrateModeEnabled
+ OBJC_IVAR_$_VCAudioStreamConfig._externalSampleReblockingEnabled
+ OBJC_IVAR_$_VCAudioStreamConfig._isACC24ForGFTEnabled
+ OBJC_IVAR_$_VCAudioStreamConfig._isACC24ForU1Enabled
+ OBJC_IVAR_$_VCAudioTierPicker._plistFeatureFlagToEnablementMapping
+ OBJC_IVAR_$_VCAudioTransmitter._isACC24Enabled
+ OBJC_IVAR_$_VCAudioTransmitterConfig._isACC24Enabled
+ OBJC_IVAR_$_VCConnection._previousLinkFlags
+ OBJC_IVAR_$_VCConnection._previousRemoteLinkFlags
+ OBJC_IVAR_$_VCCoreAudio_AudioUnitMock._cycleCount
+ OBJC_IVAR_$_VCCoreAudio_AudioUnitMock._startTime
+ OBJC_IVAR_$_VCMediaNegotiatorLocalConfiguration._enableACC24ForGFT
+ OBJC_IVAR_$_VCMediaNegotiatorLocalConfiguration._enableACC24ForU1
+ OBJC_IVAR_$_VCMediaNegotiatorResultsAudio._enableACC24ForU1
+ OBJC_IVAR_$_VCMediaNegotiatorStreamGroupConfiguration._enableACC24ForGFT
+ OBJC_IVAR_$_VCMediaNegotiatorStreamGroupU1Configuration._enableACC24ForU1
+ OBJC_IVAR_$_VCMediaStream._startTransportSessionCompletionBlock
+ OBJC_IVAR_$_VCMediaStreamMultiwayConfigAudio._enableACC24ForGFT
+ OBJC_IVAR_$_VCMediaStreamTransport._defaultMediaKeyIndex
+ OBJC_IVAR_$_VCSessionParticipantConfig._isACC24ForGFTEnabled
+ OBJC_IVAR_$_VCSessionParticipantConfig._isACC24ForU1Enabled
+ OBJC_IVAR_$_VCTransportSessionMultiLink._clientAuditToken
+ SoundDec_Encode.cold.1
+ SoundDec_Encode.cold.2
+ SoundDec_Encode.cold.3
+ SoundDec_Encode.cold.4
+ VCConnectionIDS_ReportingSatelliteNetwork.cold.1
+ VCFeatureFlagManager_AudioCodecACC24FixedBitrateMode.cold.1
+ VCFeatureFlagManager_AudioCodecACC24FixedBitrateMode.flag
+ VCFeatureFlagManager_AudioCodecACC24FixedBitrateMode.onceToken
+ VCFeatureFlagManager_DetectInactiveAudioFramesACC24.cold.1
+ VCFeatureFlagManager_DetectInactiveAudioFramesACC24.flag
+ VCFeatureFlagManager_DetectInactiveAudioFramesACC24.onceToken
+ VCFeatureFlagManager_UseAudioCodecACC24ForGFT.cold.1
+ VCFeatureFlagManager_UseAudioCodecACC24ForGFT.isACC24Supported
+ VCFeatureFlagManager_UseAudioCodecACC24ForGFT.onceToken
+ VCFeatureFlagManager_UseAudioCodecACC24ForGFT.result
+ VCFeatureFlagManager_UseAudioCodecACC24ForU1.cold.1
+ VCFeatureFlagManager_UseAudioCodecACC24ForU1.isACC24Supported
+ VCFeatureFlagManager_UseAudioCodecACC24ForU1.onceToken
+ VCFeatureFlagManager_UseAudioCodecACC24ForU1.result
+ VCFeatureFlagManager_UseShortREDWithACC24._result
+ VCFeatureFlagManager_UseShortREDWithACC24.cold.1
+ VCFeatureFlagManager_UseShortREDWithACC24.onceToken
+ VCVideoAttributeOrientationToAggregatorOrientation.cold.1
+ _OBJC_$_PROP_LIST_VCVideoCaptureServer.887
+ _RegisterACC24Decoder
+ _RegisterACC24Encoder
+ _VCAbTestEnableACC24FixedBitrateMode
+ _VCAbTestEnableACC24ForGFT
+ _VCAbTestEnableACC24ForU1
+ _VCConnectionIDS_ReportingSatelliteNetwork
+ _VCDefaults_Prod_GetEyeContactEnabledBoolValue
+ _VCDefaults_Prod_GetUserPreferenceAFBDisabled
+ _VCFeatureFlagManager_AudioCodecACC24FixedBitrateMode
+ _VCFeatureFlagManager_DetectInactiveAudioFramesACC24
+ _VCFeatureFlagManager_UseAudioCodecACC24ForGFT
+ _VCFeatureFlagManager_UseAudioCodecACC24ForU1
+ _VCFeatureFlagManager_UseShortREDWithACC24
+ _VCMediaKeyIndex_CreateMediaKeyIndexWithUUIDString
+ _VCStatisticsCollector_SetProcessCompleteHandler
+ _VCUtil_AuditTokenEqual
+ _VCVideoAttributeOrientationToAggregatorOrientation
+ __26-[AVCRateController start]_block_invoke.20
+ __28-[VCSession dispatchedStart]_block_invoke.635
+ __28-[VCSession dispatchedStart]_block_invoke.636
+ __36-[VCVideoCaptureServer pausePreview]_block_invoke.405
+ __40-[AVCSessionParticipant setAudioPaused:]_block_invoke.41
+ __40-[VCConnectionManagerIDS addConnection:]_block_invoke.38
+ __40-[VCConnectionManagerIDS addConnection:]_block_invoke.41
+ __44-[VCMediaStream registerAggregationHandlers]_block_invoke.150
+ __44-[VCMediaStream startWithCompletionHandler:]_block_invoke.187
+ __44-[VCMediaStream startWithCompletionHandler:]_block_invoke_2.cold.1
+ __45-[VCSessionParticipantRemote setAudioPaused:]_block_invoke.73
+ __48-[AVCSessionParticipant setVideoPositionalInfo:]_block_invoke.77
+ __48-[VCMediaStream setPause:withCompletionHandler:]_block_invoke.218
+ __48-[VCMediaStream setPause:withCompletionHandler:]_block_invoke.218.cold.1
+ __48-[VCMediaStream setPause:withCompletionHandler:]_block_invoke.221
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.237
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.237.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.237.cold.2
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.240
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.254
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.254.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.254.cold.2
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.254.cold.3
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.254.cold.4
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.282
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.296
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.296.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.296.cold.2
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.304
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.304.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.304.cold.2
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.309
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.324
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.340
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.340.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.355
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.366
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.366.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.373
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.373.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.380
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.380.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.387
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.387.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.394
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.394.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.401
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.401.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.408
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.408.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.415
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.426
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.437
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.439
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.447
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.313
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.332
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.359
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.359.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.422
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.422.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.433
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.433.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.445
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_3.317
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_3.317.cold.1
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_3.334
+ __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_3.334.cold.1
+ __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.627
+ __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.630
+ __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.631
+ __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke_2.632
+ __49-[VCVideoCaptureServer sourceFrameRateDidChange:]_block_invoke.434
+ __50-[VCSession dispatchedParticipant:didStart:error:]_block_invoke.645
+ __53-[VCSession dispatchedStopWithError:didRemoteCancel:]_block_invoke.644
+ __53-[VCSessionParticipantRemote setOneToOneModeEnabled:]_block_invoke.203
+ __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.102
+ __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.106
+ __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.110
+ __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.72
+ __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.82
+ __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.84
+ __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.91
+ __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.98
+ __55-[VCSessionParticipantRemote createAndResumeFetchTimer]_block_invoke.205
+ __55-[VCSessionParticipantRemote setRemoteMediaTypeStates:]_block_invoke.91
+ __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.203
+ __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.223
+ __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.225
+ __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.232
+ __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.251
+ __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.256
+ __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.264
+ __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.271
+ __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.278
+ __60-[VCSessionParticipantRemote updateRemoteDeviceOrientation:]_block_invoke.209
+ __64-[VCMediaStream handleMediaCallbackNotification:inData:outData:]_block_invoke.256
+ __64-[VCMediaStream handleMediaCallbackNotification:inData:outData:]_block_invoke.259
+ __68-[AVCSessionParticipant dispatchedLegacySetMediaState:forMediaType:]_block_invoke.131
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227.cold.1
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227.cold.2
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227.cold.3
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227.cold.4
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.234
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.236
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke_2.229
+ __69-[VCSession rateController:targetBitrateDidChange:rateChangeCounter:]_block_invoke.311
+ __69-[VCSession updateParticipantConfigurations:sessionPresentationInfo:]_block_invoke.367
+ __81-[VCSessionParticipantRemote redundancyController:redundancyPercentageDidChange:]_block_invoke.151
+ __AVCStatisticsCollector_SetProcessCompleteHandler
+ __VCAVFoundationCapture_AttachPropagatableAFB
+ __VCAVFoundationCapture_maxFrameRateOfVideoDeviceFormat
+ __VCAudioReceiver_UnregisterTransportCallbacks
+ __VTP_DoubleReleaseDetection
+ __VTP_ReleaseVPKTPacket
+ __VideoDecoder_ShouldSkipReleasingDecodingArgs
+ __ZNSt3__19allocatorINS_8weak_ptrIN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS5_EEEENS2_23shared_instance_managerIS5_E8observerEEEEEE17allocate_at_leastB8ne200100Em
+ __ZZ20RegisterACC24DecoderE13gACC24Decoder
+ __ZZ20RegisterACC24EncoderE13gACC24Encoder
+ ___21-[AVCSession dealloc]_block_invoke
+ ___39-[AVCSessionParticipant setStateQueue:]_block_invoke
+ ___44-[VCMediaStream startWithCompletionHandler:]_block_invoke_2
+ ___44-[VCMediaStream startWithCompletionHandler:]_block_invoke_3
+ ___45-[VCSessionParticipantLocal feedbackDelegate]_block_invoke
+ ___48-[AVCSessionParticipant setSharedXPCConnection:]_block_invoke
+ ___48-[AVCSessionParticipant setSharedXPCConnection:]_block_invoke_2
+ ___AVCRateController_SetupDelayedReportingSmartBrake_block_invoke.951
+ ___VCAnsweringMachine_DispatchFinishAnnouncementNotice_block_invoke.248
+ ___VCFeatureFlagManager_AudioCodecACC24FixedBitrateMode_block_invoke
+ ___VCFeatureFlagManager_DetectInactiveAudioFramesACC24_block_invoke
+ ___VCFeatureFlagManager_UseAudioCodecACC24ForGFT_block_invoke
+ ___VCFeatureFlagManager_UseAudioCodecACC24ForU1_block_invoke
+ ___VCFeatureFlagManager_UseShortREDWithACC24_block_invoke
+ ___VCVideoCaptureServer_DidReceiveFirstPreviewFrame_block_invoke.895
+ ___VCVideoCaptureServer_ProcessPreviewFrameSizeChange_block_invoke.897
+ ___VCVideoCaptureServer_ProcessPreviewFrameSizeChange_block_invoke.899
+ ___VCVideoCaptureServer_SendSnapshotFromFrame_block_invoke.892
+ ___VCVideoStream_DidReceiveRemoteFrame_block_invoke.912
+ ___VTP_HandleReceiveForNWConnection_block_invoke.82
+ ____AVCSessionParticipant_DispatchSyncToStateQueue_block_invoke
+ ___block_descriptor_40_e8_32o_e25_v16?0?<v?B"NSError">8l
+ ___block_descriptor_40_e8_32o_e518_v16?0r^{tagVCStatisticsMessage=iidBBBB(?={?=IIIIIIIddddd[64c]i}{?=IIIIIIIIIIIIIddIIdIB{?=iIIIIdddII}{?=SBBI}{tagVCStatisticsECNStats=SS}{tagVCStatisticsECNStats=SS}BBI}{?=dddIIIIIQI}{?=IBBBIIdIB{?=iIIIIdddII}}{?=CIIIIIIIIIddddIIII}{?=IIId}{?=iIIIIdddII}{?=IIII}{?=IIIIIIBBIi}{?=IIIIfBBddIIIQ}{?=CCCCQQQIIIQiIS(?={?=CCSSCCCCCCCfBS[6I]CqSfffff}{?=CsscCCCCSSC})}{tagVCStatisticsVideoLossFeedback=ISCC}{tagVCStatisticsLocalRCEvent=ddI}{tagVCStatisticsReceiveTimeReport=IIISSIBdIII}{tagVCStatisticsAddRemoveEndPoint=IB})}8l
+ ___block_descriptor_49_e8_32o40b_e20_v20?0B8"NSError"12l
+ ___block_descriptor_57_e8_32o40b48b_e20_v20?0B8"NSError"12l
+ ___copy_helper_block_e8_32o40b48b
+ ___destroy_helper_block_e8_32o40b48b
+ __block_descriptor_tmp.170
+ __block_literal_global.128
+ __block_literal_global.134
+ __block_literal_global.141
+ __block_literal_global.160
+ __block_literal_global.164
+ __block_literal_global.183
+ __block_literal_global.189
+ __block_literal_global.195
+ __block_literal_global.207
+ __block_literal_global.213
+ __block_literal_global.219
+ __block_literal_global.225
+ __block_literal_global.231
+ __block_literal_global.237
+ __block_literal_global.243
+ __block_literal_global.245
+ __block_literal_global.285
+ __block_literal_global.311
+ __block_literal_global.319
+ __block_literal_global.326
+ __block_literal_global.357
+ __block_literal_global.361
+ __block_literal_global.368
+ __block_literal_global.375
+ __block_literal_global.382
+ __block_literal_global.389
+ __block_literal_global.396
+ __block_literal_global.403
+ __block_literal_global.409
+ __block_literal_global.410
+ __block_literal_global.417
+ __block_literal_global.424
+ __block_literal_global.428
+ __block_literal_global.433
+ __block_literal_global.435
+ __block_literal_global.443
+ __block_literal_global.46
+ __block_literal_global.52
+ __block_literal_global.64
+ __block_literal_global.81
+ __block_literal_global.90
+ _kVCAudioPayloadConfigKeyACC24FixedBitrateModeEnabled
+ _kVCExperimentEnableACC24FixedBitrateMode
+ _kVCExperimentEnableACC24ForGFT
+ _kVCExperimentEnableACC24ForU1
+ _nw_parameters_set_source_application
+ _objc_msgSend$acc24Bitrate
+ _objc_msgSend$addACC24
+ _objc_msgSend$addCodecConfigurationToStreamConfig:codecType:preferredMode:isV2Codec:
+ _objc_msgSend$addPayloadsFromGFTPayloadsArray:isACC24Supported:
+ _objc_msgSend$addPayloadsFromGFTRedNumPayloadsDict:isDeviceClassWolf:isACC24Supported:
+ _objc_msgSend$addToCaptionTasksWithError:
+ _objc_msgSend$appendClientAuditTokenToDictionary:clientAuditToken:
+ _objc_msgSend$applyLinkFlagsOverride:isLocal:
+ _objc_msgSend$capabilitiesForStream:mediaProtocolArgs:xpcArguments:clientAuditToken:error:
+ _objc_msgSend$cleanupTrainingDataFiles
+ _objc_msgSend$configureDefaultMediaKeyIndexForStreamConfig:
+ _objc_msgSend$createSupportedBitratesForACC24
+ _objc_msgSend$currentProcessToken
+ _objc_msgSend$destroyEventQueue
+ _objc_msgSend$dispatchedStartSystemAudioForClientKey:forSource:
+ _objc_msgSend$dispatchedStopSystemAudioForClientKey:forSource:
+ _objc_msgSend$enableACC24ForGFT
+ _objc_msgSend$enableACC24ForU1
+ _objc_msgSend$enqueueInjectorAsset:blocksToDelay:
+ _objc_msgSend$externalSampleReblockingEnabled
+ _objc_msgSend$featureFlag
+ _objc_msgSend$feedbackDelegate
+ _objc_msgSend$flushEventQueue
+ _objc_msgSend$getCodecConfigForPayload:streamConfig:
+ _objc_msgSend$handleEndConfigurationOnParticipantAdd:
+ _objc_msgSend$handleStartTransportSessionCompletionBlockDidSucceed:withError:
+ _objc_msgSend$initWithACC24ForU1Enabled:
+ _objc_msgSend$initWithAuditToken:
+ _objc_msgSend$initWithLocalEndpoint:clientAuditToken:handlerQueue:context:eventHandler:options:error:
+ _objc_msgSend$initializeTransportSessionWithLocalNWEnpoint:clientAuditToken:error:
+ _objc_msgSend$isACC24Enabled
+ _objc_msgSend$isACC24FixedBitrateModeEnabled
+ _objc_msgSend$isACC24ForGFTEnabled
+ _objc_msgSend$isACC24ForU1Enabled
+ _objc_msgSend$isRCCMCipherSuiteWithStreamConfig:
+ _objc_msgSend$newMediaProtocolArgsWithMediaProtocolArgs:nwEndpoint:clientAuditToken:
+ _objc_msgSend$overrideExperimentGroup:forExperiment:
+ _objc_msgSend$payloadsVersion
+ _objc_msgSend$reportInitialThermalLevel
+ _objc_msgSend$reportSatelliteNetworkStatusForConnection:
+ _objc_msgSend$separateString:
+ _objc_msgSend$setAddACC24:
+ _objc_msgSend$setEnableACC24ForGFT:
+ _objc_msgSend$setEnableACC24ForU1:
+ _objc_msgSend$setExternalSampleReblockingEnabled:
+ _objc_msgSend$setIsACC24Enabled:
+ _objc_msgSend$setIsACC24FixedBitrateModeEnabled:
+ _objc_msgSend$setIsACC24ForGFTEnabled:
+ _objc_msgSend$setIsACC24ForU1Enabled:
+ _objc_msgSend$setPreviousLinkFlags:
+ _objc_msgSend$setPreviousRemoteLinkFlags:
+ _objc_msgSend$setUpAnnouncementAsset:isInitialAsset:
+ _objc_msgSend$setUpCodecConfig:payload:preferredMode:
+ _objc_msgSend$setUpEventQueue
+ _objc_msgSend$setUpFeatureFlagToEnablementMapping
+ _objc_msgSend$setUpRealtimeContextWithToken:
+ _objc_msgSend$setUpV2CodecConfig:payload:preferredMode:
+ _objc_msgSend$shouldStartTransportSessionBeforeStream
+ _objc_msgSend$startTransportSessionWithCompletion:
+ _objc_msgSend$terminateWithReason:
+ _objc_msgSend$triggerDeferredDelegateCallbacks
+ _objc_msgSend$updateACC24ExperimentOverrides
+ _objc_msgSend$updateAndHandleVideoMediaStall:
+ _reportingSetPeriodicAggregationOccurredHandler
- +[AVCCameraTestUtils findExpectedFramerate:forDevice:].cold.1
- +[VCSessionMediaStreamConfigurationProvider configureAudioStreams:withCodecConfiguration:payloadsVersion:].cold.1
- +[VCVideoCaptureServer backCameraSupportsFullBleedCapture]
- +[VCVideoCaptureServer cameraSupportsFullBleedCaptureWithFormatList:]
- +[VCVideoCaptureServer frontCameraSupportsFullBleedCapture]
- -[AVCMediaStreamNegotiatorSettingsImmersiveVideo dealloc]
- -[AVCMediaStreamNegotiatorSettingsiPadCompanion dealloc]
- -[AVCSessionParticipant stateQueue]
- -[VCAnsweringMachine setUpAnnouncementAssetInjection]
- -[VCAnsweringMachine setUpAnnouncementAssetInjection].cold.1
- -[VCAnsweringMachine setupRealtimeContextWithToken:]
- -[VCAnsweringMachine setupRealtimeContextWithToken:].cold.1
- -[VCAnsweringMachine setupRealtimeContextWithToken:].cold.2
- -[VCAnsweringMachine setupRealtimeContextWithToken:].cold.3
- -[VCAudioCaptionsSpeechTranslator startCaptionsWithError:].cold.1
- -[VCAudioCaptionsSpeechTranslator startCaptionsWithError:].cold.2
- -[VCAudioCaptionsSpeechTranslator startCaptionsWithError:].cold.3
- -[VCAudioCaptionsSpeechTranslator startCaptionsWithError:].cold.4
- -[VCAudioCaptionsSpeechTranslator startCaptionsWithError:].cold.5
- -[VCAudioStream setOperatingMode:]
- -[VCAudioTierPicker addPayloadsFromGFTPayloadsArray:]
- -[VCAudioTierPicker addPayloadsFromGFTRedNumPayloadsDict:isDeviceClassWolf:]
- -[VCDefaults seperateString:]
- -[VCMediaNegotiatorResultsAudio init]
- -[VCMediaStream initializeTransportSessionWithLocalNWEnpoint:error:]
- -[VCMediaStream initializeTransportSessionWithLocalNWEnpoint:error:].cold.1
- -[VCMediaStreamManager capabilitiesForStream:mediaProtocolArgs:xpcArguments:error:]
- -[VCMediaStreamManager newMediaProtocolArgsWithMediaProtocolArgs:nwEndpoint:]
- -[VCSessionParticipantRemote updateAndHandleVideoMediaStall:isOneToOneStream:]
- -[VCTransportSessionMultiLink initWithLocalEndpoint:handlerQueue:context:eventHandler:options:error:]
- -[VCTransportSessionMultiLink initWithLocalEndpoint:handlerQueue:context:eventHandler:options:error:].cold.1
- -[VCTransportSessionMultiLink initWithLocalEndpoint:handlerQueue:context:eventHandler:options:error:].cold.2
- -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:]
- -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:].cold.1
- -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:].cold.2
- -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:].cold.3
- -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:].cold.4
- -[VCVideoCaptureServer dispatchedStartSystemAudioForClientKey:].cold.5
- -[VCVideoCaptureServer dispatchedStopSystemAudioForClientKey:]
- -[VCVideoCaptureServer dispatchedStopSystemAudioForClientKey:].cold.1
- -[VCVideoCaptureServer dispatchedStopSystemAudioForClientKey:].cold.2
- GCC_except_table204
- GCC_except_table212
- GCC_except_table91
- OBJC_IVAR_$_AVCMediaStreamNegotiatorSettingsCompositorServicesStereoVideo._videoBufferDescription
- OBJC_IVAR_$_AVCMediaStreamNegotiatorSettingsImmersiveVideo._videoBufferDescription
- OBJC_IVAR_$_VCAVFoundationCapture._supportNoDepthMemoji
- OBJC_IVAR_$_VCSessionParticipantRemote._oneToOneVideoEnabled
- VCAudioReceiver_SendStartCallReport.cold.1
- VCFeatureFlagManager_AFB.cold.1
- VCFeatureFlagManager_AFB.flag
- VCFeatureFlagManager_AFB.onceToken
- VideoDecoder_VTDecompressionCallback.cold.3
- VideoDecoder_VTDecompressionCallback.cold.4
- _OBJC_$_PROP_LIST_VCVideoCaptureServer.893
- _SoundDec_HandleCodecModeRequest.cold.1
- _SoundDec_HandleCodecModeRequest.cold.2
- _SoundDec_HandleCodecModeRequest.cold.3
- _SoundDec_HandleCodecModeRequest.cold.4
- _VCAudioReceiver_SendStartCallReport
- _VCDefaults_GetEyeContactEnabledBoolValue
- _VCFeatureFlagManager_AFB
- __28-[VCSession dispatchedStart]_block_invoke.629
- __28-[VCSession dispatchedStart]_block_invoke.630
- __36-[VCVideoCaptureServer pausePreview]_block_invoke.408
- __40-[AVCSessionParticipant setAudioPaused:]_block_invoke.40
- __40-[VCConnectionManagerIDS addConnection:]_block_invoke.37
- __40-[VCConnectionManagerIDS addConnection:]_block_invoke.40
- __44-[VCMediaStream registerAggregationHandlers]_block_invoke.144
- __44-[VCMediaStream startWithCompletionHandler:]_block_invoke.cold.1
- __45-[VCSessionParticipantRemote setAudioPaused:]_block_invoke.70
- __48-[AVCSessionParticipant setVideoPositionalInfo:]_block_invoke.76
- __48-[VCMediaStream setPause:withCompletionHandler:]_block_invoke.208
- __48-[VCMediaStream setPause:withCompletionHandler:]_block_invoke.208.cold.1
- __48-[VCMediaStream setPause:withCompletionHandler:]_block_invoke.209
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.228
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.231
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.231.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.231.cold.2
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.248
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.248.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.248.cold.2
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.248.cold.3
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.248.cold.4
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.276
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.290
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.290.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.290.cold.2
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.298
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.298.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.298.cold.2
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.303
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.318
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.334
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.334.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.349
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.360
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.360.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.367
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.367.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.374
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.374.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.381
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.381.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.388
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.388.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.395
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.395.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.402
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.402.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.409
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.420
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.431
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.433
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke.435
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.307
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.326
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.353
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.353.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.416
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.416.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.427
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.427.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_2.439
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_3.311
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_3.311.cold.1
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_3.328
- __48-[VCMediaStreamManager registerBlocksForService]_block_invoke_3.328.cold.1
- __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.621
- __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.624
- __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.625
- __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke_2.626
- __49-[VCVideoCaptureServer sourceFrameRateDidChange:]_block_invoke.437
- __50-[VCSession dispatchedParticipant:didStart:error:]_block_invoke.639
- __53-[VCSession dispatchedStopWithError:didRemoteCancel:]_block_invoke.638
- __53-[VCSessionParticipantRemote setOneToOneModeEnabled:]_block_invoke.201
- __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.103
- __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.107
- __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.69
- __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.79
- __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.81
- __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.88
- __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.95
- __55-[AVCTextStream registerBlocksForDelegateNotifications]_block_invoke.99
- __55-[VCSessionParticipantRemote createAndResumeFetchTimer]_block_invoke.203
- __55-[VCSessionParticipantRemote setRemoteMediaTypeStates:]_block_invoke.88
- __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.199
- __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.219
- __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.221
- __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.228
- __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.235
- __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.252
- __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.260
- __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.267
- __56-[AVCVideoStream registerBlocksForDelegateNotifications]_block_invoke.274
- __60-[VCSessionParticipantRemote updateRemoteDeviceOrientation:]_block_invoke.204
- __64-[VCMediaStream handleMediaCallbackNotification:inData:outData:]_block_invoke.244
- __64-[VCMediaStream handleMediaCallbackNotification:inData:outData:]_block_invoke.247
- __68-[AVCSessionParticipant dispatchedLegacySetMediaState:forMediaType:]_block_invoke.129
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.221
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.221.cold.1
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.221.cold.2
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.221.cold.3
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.221.cold.4
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.222
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.230
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke_2.223
- __69-[VCSession rateController:targetBitrateDidChange:rateChangeCounter:]_block_invoke.308
- __69-[VCSession updateParticipantConfigurations:sessionPresentationInfo:]_block_invoke.364
- __81-[VCSessionParticipantRemote redundancyController:redundancyPercentageDidChange:]_block_invoke.147
- __SoundDec_HandleCodecModeRequest
- __SoundDec_SetEVSRFParams
- __VCAudioRecevier_UnregisterTransportCallbacks
- __VTP_ReleasePacket
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorINS_8weak_ptrIN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS6_EEEENS3_23shared_instance_managerIS6_E8observerEEEEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERSI_m
- ___54+[AVCCameraTestUtils findExpectedFramerate:forDevice:]_block_invoke
- ___59+[VCVideoCaptureServer frontCameraSupportsFullBleedCapture]_block_invoke
- ___AVCRateController_SetupDelayedReportingSmartBrake_block_invoke.941
- ___VCAnsweringMachine_DispatchFinishAnnouncementNotice_block_invoke.242
- ___VCFeatureFlagManager_AFB_block_invoke
- ___VCVideoCaptureServer_DidReceiveFirstPreviewFrame_block_invoke.901
- ___VCVideoCaptureServer_ProcessPreviewFrameSizeChange_block_invoke.903
- ___VCVideoCaptureServer_ProcessPreviewFrameSizeChange_block_invoke.905
- ___VCVideoCaptureServer_SendSnapshotFromFrame_block_invoke.898
- ___VCVideoStream_DidReceiveRemoteFrame_block_invoke.913
- ___VTP_HandleReceiveForNWConnection_block_invoke.73
- ___block_descriptor_81_e8_32o40o48b_e5_v8?0l
- __block_descriptor_tmp.169
- __block_literal_global.101
- __block_literal_global.107
- __block_literal_global.114
- __block_literal_global.133
- __block_literal_global.137
- __block_literal_global.143
- __block_literal_global.156
- __block_literal_global.162
- __block_literal_global.168
- __block_literal_global.174
- __block_literal_global.180
- __block_literal_global.186
- __block_literal_global.192
- __block_literal_global.198
- __block_literal_global.204
- __block_literal_global.210
- __block_literal_global.239
- __block_literal_global.279
- __block_literal_global.305
- __block_literal_global.309
- __block_literal_global.313
- __block_literal_global.320
- __block_literal_global.336
- __block_literal_global.351
- __block_literal_global.355
- __block_literal_global.369
- __block_literal_global.376
- __block_literal_global.383
- __block_literal_global.390
- __block_literal_global.397
- __block_literal_global.404
- __block_literal_global.411
- __block_literal_global.412
- __block_literal_global.418
- __block_literal_global.422
- __block_literal_global.429
- __block_literal_global.430
- __block_literal_global.437
- __block_literal_global.54
- __block_literal_global.57
- __block_literal_global.63
- __block_literal_global.89
- __block_literal_global.95
- _objc_msgSend$addPayloadsFromGFTPayloadsArray:
- _objc_msgSend$addPayloadsFromGFTRedNumPayloadsDict:isDeviceClassWolf:
- _objc_msgSend$audioInterval
- _objc_msgSend$cameraSupportsFullBleedCaptureWithFormatList:
- _objc_msgSend$capabilitiesForStream:mediaProtocolArgs:xpcArguments:error:
- _objc_msgSend$dispatchedStartSystemAudioForClientKey:
- _objc_msgSend$dispatchedStopSystemAudioForClientKey:
- _objc_msgSend$frontCameraSupportsFullBleedCapture
- _objc_msgSend$initWithLocalEndpoint:handlerQueue:context:eventHandler:options:error:
- _objc_msgSend$initializeTransportSessionWithLocalNWEnpoint:error:
- _objc_msgSend$newMediaProtocolArgsWithMediaProtocolArgs:nwEndpoint:
- _objc_msgSend$securityKeyMaterialWithStaticMediaKeyIndex
- _objc_msgSend$seperateString:
- _objc_msgSend$setUpAnnouncementAssetInjection
- _objc_msgSend$setupRealtimeContextWithToken:
- _objc_msgSend$updateAndHandleVideoMediaStall:isOneToOneStream:
- _reportingSetPeriodicAggregationOccuredHandler
- findExpectedFramerate:forDevice:._exceptionDeviceFramerateDict
- findExpectedFramerate:forDevice:.onceToken
- frontCameraSupportsFullBleedCapture.cameraSupportsFullBleedCapture
- frontCameraSupportsFullBleedCapture.onceToken

```
