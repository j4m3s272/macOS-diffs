## LocalSpeechRecognitionBridge

> `/System/Library/PrivateFrameworks/LocalSpeechRecognitionBridge.framework/Versions/A/LocalSpeechRecognitionBridge`

```diff

-3515.11.1.0.0
-  __TEXT.__text: 0xc10c
-  __TEXT.__auth_stubs: 0x250
-  __TEXT.__objc_methlist: 0xc14
+3520.89.2.14.1
+  __TEXT.__text: 0x1ad3c
+  __TEXT.__auth_stubs: 0x300
+  __TEXT.__objc_methlist: 0x1cc4
   __TEXT.__dlopen_cstrs: 0xb0
-  __TEXT.__const: 0x1b0
-  __TEXT.__gcc_except_tab: 0x154
-  __TEXT.__cstring: 0x1ffe
-  __TEXT.__oslogstring: 0xacf
-  __TEXT.__unwind_info: 0x2c0
-  __TEXT.__objc_classname: 0x14b
-  __TEXT.__objc_methname: 0x46f3
-  __TEXT.__objc_methtype: 0xf6d
-  __TEXT.__objc_stubs: 0x13a0
-  __DATA_CONST.__got: 0x108
-  __DATA_CONST.__const: 0xe0
-  __DATA_CONST.__objc_classlist: 0x28
-  __DATA_CONST.__objc_protolist: 0x48
+  __TEXT.__const: 0x88
+  __TEXT.__gcc_except_tab: 0x27c
+  __TEXT.__oslogstring: 0x2005
+  __TEXT.__cstring: 0x3ada
+  __TEXT.__unwind_info: 0x678
+  __TEXT.__objc_classname: 0x3dd
+  __TEXT.__objc_methname: 0x7167
+  __TEXT.__objc_methtype: 0x16e6
+  __TEXT.__objc_stubs: 0x2740
+  __DATA_CONST.__got: 0x1d0
+  __DATA_CONST.__const: 0x1f0
+  __DATA_CONST.__objc_classlist: 0xa8
+  __DATA_CONST.__objc_protolist: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x808
-  __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x20
-  __AUTH_CONST.__auth_got: 0x138
-  __AUTH_CONST.__const: 0x320
-  __AUTH_CONST.__cfstring: 0xb40
-  __AUTH_CONST.__objc_const: 0x10f8
-  __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0xd0
-  __DATA.__data: 0x370
-  __DATA.__bss: 0x10
-  __DATA_DIRTY.__objc_data: 0x140
-  __DATA_DIRTY.__bss: 0x38
+  __DATA_CONST.__objc_selrefs: 0xfc0
+  __DATA_CONST.__objc_protorefs: 0x40
+  __DATA_CONST.__objc_superrefs: 0x98
+  __DATA_CONST.__objc_arraydata: 0x20
+  __AUTH_CONST.__auth_got: 0x190
+  __AUTH_CONST.__const: 0x590
+  __AUTH_CONST.__cfstring: 0x1680
+  __AUTH_CONST.__objc_const: 0x2f38
+  __AUTH_CONST.__objc_dictobj: 0x50
+  __AUTH.__objc_data: 0x460
+  __DATA.__objc_ivar: 0x238
+  __DATA.__data: 0x670
+  __DATA.__bss: 0x18
+  __DATA_DIRTY.__objc_data: 0x230
+  __DATA_DIRTY.__bss: 0x40
   __DATA_DIRTY.__common: 0x8
+  - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 072C8852-8D21-351C-9062-702340D7EE08
-  Functions: 239
-  Symbols:   654
+  UUID: 4B673668-C50A-3FD8-938F-55C6B47D8605
+  Functions: 592
+  Symbols:   1481
   CStrings:  0
 
Symbols:
+ +[LBAudibleExperienceError errorWithCode:]
+ +[LBAudibleExperienceError errorWithCode:localizedDescription:]
+ +[LBAudibleExperienceError errorWithCode:userInfo:]
+ +[LBAudibleExperienceError localizedDescriptionForCode:]
+ +[LBAudioChunk supportsSecureCoding]
+ +[LBAudioPacket supportsSecureCoding]
+ +[LBAudioStreamConfiguration supportsSecureCoding]
+ +[LBAudioStreamConsumerConfiguration supportsSecureCoding]
+ +[LBAudioStreamInfo supportsSecureCoding]
+ +[LBLocalSpeechDetectionUpdates builder]
+ +[LBLocalSpeechDetectionUpdates supportsSecureCoding]
+ +[LBLocalSpeechRecognizerTurnEndContext supportsSecureCoding]
+ +[LBLocalSpeechRecognizerTurnEndContext turnEndReasonString:]
+ -[LBAttendingStatesServiceClient disableAttendingForRootRequestId:]
+ -[LBAudibleExperienceClient .cxx_destruct]
+ -[LBAudibleExperienceClient _cleanupAudioSessionForMediaControlWithEvent:completion:]
+ -[LBAudibleExperienceClient _cleanupAudioSessionForPhoneCallWithEvent:completion:]
+ -[LBAudibleExperienceClient _cleanupAudioSessionForRecordingWithEvent:completion:]
+ -[LBAudibleExperienceClient _handleDidCompleteMediaControlEvent:completion:]
+ -[LBAudibleExperienceClient _handleDidCompletePhoneCallEvent:completion:]
+ -[LBAudibleExperienceClient _handleDidCompleteRecordingEvent:completion:]
+ -[LBAudibleExperienceClient _handleMediaControlEvent:completion:]
+ -[LBAudibleExperienceClient _handlePhoneCallEvent:completion:]
+ -[LBAudibleExperienceClient _handleRecordingEvent:completion:]
+ -[LBAudibleExperienceClient _handleWillStartMediaControlEvent:completion:]
+ -[LBAudibleExperienceClient _handleWillStartPhoneCallEvent:completion:]
+ -[LBAudibleExperienceClient _handleWillStartRecordingEvent:completion:]
+ -[LBAudibleExperienceClient _prepareAudioSessionForMediaControlWithEvent:completion:]
+ -[LBAudibleExperienceClient _prepareAudioSessionForPhoneCallWithEvent:completion:]
+ -[LBAudibleExperienceClient _prepareAudioSessionForRecordingWithEvent:completion:]
+ -[LBAudibleExperienceClient informAudioSessionEvent:completion:]
+ -[LBAudibleExperienceClient init]
+ -[LBAudibleExperienceClient logger]
+ -[LBAudibleExperienceClient queue]
+ -[LBAudibleExperienceClient setLogger:]
+ -[LBAudibleExperienceClient setQueue:]
+ -[LBAudioChunk .cxx_destruct]
+ -[LBAudioChunk arrivalHostTimeToAudioRecorder]
+ -[LBAudioChunk copyWithZone:]
+ -[LBAudioChunk data]
+ -[LBAudioChunk encodeWithCoder:]
+ -[LBAudioChunk hostTime]
+ -[LBAudioChunk initWithCoder:]
+ -[LBAudioChunk initWithData:numSamples:sampleByteDepth:startSampleCount:hostTime:arrivalHostTimeToAudioRecorder:isFloat:]
+ -[LBAudioChunk isFloat]
+ -[LBAudioChunk numSamples]
+ -[LBAudioChunk sampleByteDepth]
+ -[LBAudioChunk startSampleCount]
+ -[LBAudioPacket .cxx_destruct]
+ -[LBAudioPacket chunks]
+ -[LBAudioPacket copyWithZone:]
+ -[LBAudioPacket duration]
+ -[LBAudioPacket encodeWithCoder:]
+ -[LBAudioPacket index]
+ -[LBAudioPacket initWithChunks:duration:]
+ -[LBAudioPacket initWithChunks:duration:index:]
+ -[LBAudioPacket initWithChunks:index:]
+ -[LBAudioPacket initWithChunks:startSampleCount:numSamples:]
+ -[LBAudioPacket initWithCoder:]
+ -[LBAudioPacket setChunks:]
+ -[LBAudioPacket setDuration:]
+ -[LBAudioPacket setIndex:]
+ -[LBAudioRecordingAccessor .cxx_destruct]
+ -[LBAudioRecordingAccessor audioMessageClient]
+ -[LBAudioRecordingAccessor convertAudioFromURL:toURL:format:completion:]
+ -[LBAudioRecordingAccessor dealloc]
+ -[LBAudioRecordingAccessor getAudioFileURLWithCompletion:]
+ -[LBAudioRecordingAccessor initWithRequestId:]
+ -[LBAudioRecordingAccessor requestId]
+ -[LBAudioRecordingAccessor setAudioMessageClient:]
+ -[LBAudioRecordingAccessor writeAudioFileToURL:audioFormat:completion:]
+ -[LBAudioSessionInformEvent .cxx_destruct]
+ -[LBAudioSessionInformEvent actionType]
+ -[LBAudioSessionInformEvent description]
+ -[LBAudioSessionInformEvent initWithActionType:]
+ -[LBAudioSessionInformEvent initWithActionType:timestamp:]
+ -[LBAudioSessionInformEvent timestamp]
+ -[LBAudioSessionMediaControlEvent initWithActionType:]
+ -[LBAudioSessionMediaControlEvent initWithActionType:timestamp:]
+ -[LBAudioSessionPhoneCallEvent initWithActionType:]
+ -[LBAudioSessionPhoneCallEvent initWithActionType:timestamp:]
+ -[LBAudioSessionRecordingEvent .cxx_destruct]
+ -[LBAudioSessionRecordingEvent bundleId]
+ -[LBAudioSessionRecordingEvent initWithActionType:bundleId:]
+ -[LBAudioSessionRecordingEvent initWithActionType:timestamp:]
+ -[LBAudioSessionRecordingEvent initWithActionType:timestamp:bundleId:]
+ -[LBAudioStreamConfiguration .cxx_destruct]
+ -[LBAudioStreamConfiguration audioCaptureStartHostTime]
+ -[LBAudioStreamConfiguration audioRecordDeviceId]
+ -[LBAudioStreamConfiguration audioRecordType]
+ -[LBAudioStreamConfiguration copyWithZone:]
+ -[LBAudioStreamConfiguration encodeWithCoder:]
+ -[LBAudioStreamConfiguration initWithAudioCaptureStartHostTime:outputAudioFormat:audioRecordType:audioRecordDeviceId:]
+ -[LBAudioStreamConfiguration initWithCoder:]
+ -[LBAudioStreamConfiguration outputAudioFormat]
+ -[LBAudioStreamConfiguration setAudioCaptureStartHostTime:]
+ -[LBAudioStreamConfiguration setAudioRecordDeviceId:]
+ -[LBAudioStreamConfiguration setAudioRecordType:]
+ -[LBAudioStreamConfiguration setOutputAudioFormat:]
+ -[LBAudioStreamConsumer .cxx_destruct]
+ -[LBAudioStreamConsumer _cleanupStreamInfo]
+ -[LBAudioStreamConsumer _connection]
+ -[LBAudioStreamConsumer _consumePackets:completion:]
+ -[LBAudioStreamConsumer _didStopConsumingForRequestId:withError:]
+ -[LBAudioStreamConsumer _eventName:]
+ -[LBAudioStreamConsumer _interruptionHandler:]
+ -[LBAudioStreamConsumer _invalidate]
+ -[LBAudioStreamConsumer _invalidationHandler:]
+ -[LBAudioStreamConsumer _newConnection]
+ -[LBAudioStreamConsumer _notifyDelegateDidStopWithError:]
+ -[LBAudioStreamConsumer _service]
+ -[LBAudioStreamConsumer _setupStateMachine]
+ -[LBAudioStreamConsumer _startConsumingWithConfiguration:completion:]
+ -[LBAudioStreamConsumer _stateName:]
+ -[LBAudioStreamConsumer _stopConsumingWithCompletion:]
+ -[LBAudioStreamConsumer configuration]
+ -[LBAudioStreamConsumer consumePackets:completion:]
+ -[LBAudioStreamConsumer didIgnoreEvent:from:]
+ -[LBAudioStreamConsumer didStopConsumingForRequestId:withError:]
+ -[LBAudioStreamConsumer didTransitFrom:to:by:]
+ -[LBAudioStreamConsumer initWithDelegate:]
+ -[LBAudioStreamConsumer initWithDelegate:xpcListenerEndpoint:]
+ -[LBAudioStreamConsumer isConsumingStream]
+ -[LBAudioStreamConsumer queue]
+ -[LBAudioStreamConsumer setConfiguration:]
+ -[LBAudioStreamConsumer setConsumingDelegate:]
+ -[LBAudioStreamConsumer setQueue:]
+ -[LBAudioStreamConsumer setStateMachine:]
+ -[LBAudioStreamConsumer setStopError:]
+ -[LBAudioStreamConsumer setStreamConsumerDelegate:]
+ -[LBAudioStreamConsumer setUuidString:]
+ -[LBAudioStreamConsumer setXpcConnection:]
+ -[LBAudioStreamConsumer setXpcConnectionUUIDString:]
+ -[LBAudioStreamConsumer setXpcListenerEndpoint:]
+ -[LBAudioStreamConsumer startConsumingWithConfiguration:completion:]
+ -[LBAudioStreamConsumer stateMachine]
+ -[LBAudioStreamConsumer stopConsumingWithCompletion:]
+ -[LBAudioStreamConsumer stopError]
+ -[LBAudioStreamConsumer streamConsumerDelegate]
+ -[LBAudioStreamConsumer uuidString]
+ -[LBAudioStreamConsumer xpcConnectionUUIDString]
+ -[LBAudioStreamConsumer xpcConnection]
+ -[LBAudioStreamConsumer xpcListenerEndpoint]
+ -[LBAudioStreamConsumerConfiguration .cxx_destruct]
+ -[LBAudioStreamConsumerConfiguration copyWithZone:]
+ -[LBAudioStreamConsumerConfiguration encodeWithCoder:]
+ -[LBAudioStreamConsumerConfiguration initWithCoder:]
+ -[LBAudioStreamConsumerConfiguration initWithRequestId:streamInfo:]
+ -[LBAudioStreamConsumerConfiguration requestId]
+ -[LBAudioStreamConsumerConfiguration setRequestId:]
+ -[LBAudioStreamConsumerConfiguration setStreamInfo:]
+ -[LBAudioStreamConsumerConfiguration streamInfo]
+ -[LBAudioStreamInfo .cxx_destruct]
+ -[LBAudioStreamInfo audioFormat]
+ -[LBAudioStreamInfo audioRecordDeviceId]
+ -[LBAudioStreamInfo audioRecordType]
+ -[LBAudioStreamInfo copyWithZone:]
+ -[LBAudioStreamInfo encodeWithCoder:]
+ -[LBAudioStreamInfo initWithAudioRecordType:audioRecordDeviceId:recordRoute:audioFormat:streamIdentifier:]
+ -[LBAudioStreamInfo initWithCoder:]
+ -[LBAudioStreamInfo recordRoute]
+ -[LBAudioStreamInfo setAudioFormat:]
+ -[LBAudioStreamInfo setAudioRecordDeviceId:]
+ -[LBAudioStreamInfo setAudioRecordType:]
+ -[LBAudioStreamInfo setRecordRoute:]
+ -[LBAudioStreamInfo streamId]
+ -[LBAudioStreamProvider .cxx_destruct]
+ -[LBAudioStreamProvider _cleanupStreamInfo]
+ -[LBAudioStreamProvider _connection]
+ -[LBAudioStreamProvider _convertChunksToOpus:]
+ -[LBAudioStreamProvider _didReceiveAudioChunks:]
+ -[LBAudioStreamProvider _didStartStreamingWithInfo:]
+ -[LBAudioStreamProvider _didStopStreamingWithError:]
+ -[LBAudioStreamProvider _eventName:]
+ -[LBAudioStreamProvider _flushConversionBufferIfNecessary]
+ -[LBAudioStreamProvider _formatIsSupported:]
+ -[LBAudioStreamProvider _interruptionHandler:]
+ -[LBAudioStreamProvider _invalidate]
+ -[LBAudioStreamProvider _invalidationHandler:]
+ -[LBAudioStreamProvider _newConnection]
+ -[LBAudioStreamProvider _notifyDelegateOfChunks:fromFormat:toFormat:]
+ -[LBAudioStreamProvider _notifyDelegateOfFloatConvertedChunks:]
+ -[LBAudioStreamProvider _notifyDelegateOfNativeChunks:]
+ -[LBAudioStreamProvider _notifyDelegateOfShortConvertedChunks:]
+ -[LBAudioStreamProvider _resetStreamInfo]
+ -[LBAudioStreamProvider _sanitizeStreamConfiguration:]
+ -[LBAudioStreamProvider _service]
+ -[LBAudioStreamProvider _setupStateMachine]
+ -[LBAudioStreamProvider _startStreaming:]
+ -[LBAudioStreamProvider _stateName:]
+ -[LBAudioStreamProvider _stopStreaming]
+ -[LBAudioStreamProvider audioConverterDidConvertPackets:packets:durationInSec:timestamp:arrivalTimestampToAudioRecorder:]
+ -[LBAudioStreamProvider currentOutgoingStreamIndex]
+ -[LBAudioStreamProvider didIgnoreEvent:from:]
+ -[LBAudioStreamProvider didReceiveAudioChunks:]
+ -[LBAudioStreamProvider didStartStreamingWithInfo:]
+ -[LBAudioStreamProvider didStopStreamingWithError:]
+ -[LBAudioStreamProvider didTransitFrom:to:by:]
+ -[LBAudioStreamProvider hasStartedEncodingPaackets]
+ -[LBAudioStreamProvider incomingAudioChunks]
+ -[LBAudioStreamProvider incomingStreamInfo]
+ -[LBAudioStreamProvider initWithDelegate:]
+ -[LBAudioStreamProvider initWithDelegate:xpcListenerEndpoint:]
+ -[LBAudioStreamProvider isProvidingStream]
+ -[LBAudioStreamProvider opusConverter]
+ -[LBAudioStreamProvider outgoingStreamInfo]
+ -[LBAudioStreamProvider queue]
+ -[LBAudioStreamProvider requestId]
+ -[LBAudioStreamProvider setCurrentOutgoingStreamIndex:]
+ -[LBAudioStreamProvider setHasStartedEncodingPaackets:]
+ -[LBAudioStreamProvider setIncomingAudioChunks:]
+ -[LBAudioStreamProvider setIncomingStreamInfo:]
+ -[LBAudioStreamProvider setIsProvidingStream:]
+ -[LBAudioStreamProvider setOpusConverter:]
+ -[LBAudioStreamProvider setOutgoingStreamInfo:]
+ -[LBAudioStreamProvider setQueue:]
+ -[LBAudioStreamProvider setRequestId:]
+ -[LBAudioStreamProvider setStateMachine:]
+ -[LBAudioStreamProvider setStreamConfiguration:]
+ -[LBAudioStreamProvider setStreamProviderDelegate:]
+ -[LBAudioStreamProvider setStreamingDelegate:]
+ -[LBAudioStreamProvider setUuidString:]
+ -[LBAudioStreamProvider setXpcConnection:]
+ -[LBAudioStreamProvider setXpcConnectionUUIDString:]
+ -[LBAudioStreamProvider setXpcListenerEndpoint:]
+ -[LBAudioStreamProvider startStreaming:]
+ -[LBAudioStreamProvider stateMachine]
+ -[LBAudioStreamProvider stopStreaming]
+ -[LBAudioStreamProvider streamConfiguration]
+ -[LBAudioStreamProvider streamProviderDelegate]
+ -[LBAudioStreamProvider uuidString]
+ -[LBAudioStreamProvider xpcConnectionUUIDString]
+ -[LBAudioStreamProvider xpcConnection]
+ -[LBAudioStreamProvider xpcListenerEndpoint]
+ -[LBLocalSpeechDetectionUpdates .cxx_destruct]
+ -[LBLocalSpeechDetectionUpdates _computeMessageHash]
+ -[LBLocalSpeechDetectionUpdates copyWithZone:]
+ -[LBLocalSpeechDetectionUpdates description]
+ -[LBLocalSpeechDetectionUpdates didDetectPostVTSilence]
+ -[LBLocalSpeechDetectionUpdates didTRPArrivalTimeout]
+ -[LBLocalSpeechDetectionUpdates encodeWithCoder:]
+ -[LBLocalSpeechDetectionUpdates initWithCoder:]
+ -[LBLocalSpeechDetectionUpdates initWithLastTRPCandidateId:speechDetected:isSameUser:isInvocationUser:didDetectPostVTSilence:didTRPArrivalTimeout:noSpeechTokensDetectedInRequest:minSpeechEventThresholdMet:longFormSpeechEventThresholdMet:maxSpeechEventThresholdMet:noTRPArrivalThresholdMet:mitigationTrailingSilenceThresholdMet:isManualMode:processedAudioDurationMs:]
+ -[LBLocalSpeechDetectionUpdates isInvocationUser]
+ -[LBLocalSpeechDetectionUpdates isManualMode]
+ -[LBLocalSpeechDetectionUpdates isSameUser]
+ -[LBLocalSpeechDetectionUpdates lastTRPCandidateId]
+ -[LBLocalSpeechDetectionUpdates longFormSpeechEventThresholdMet]
+ -[LBLocalSpeechDetectionUpdates maxSpeechEventThresholdMet]
+ -[LBLocalSpeechDetectionUpdates messageHash]
+ -[LBLocalSpeechDetectionUpdates minSpeechEventThresholdMet]
+ -[LBLocalSpeechDetectionUpdates mitigationTrailingSilenceThresholdMet]
+ -[LBLocalSpeechDetectionUpdates noSpeechTokensDetectedInRequest]
+ -[LBLocalSpeechDetectionUpdates noTRPArrivalThresholdMet]
+ -[LBLocalSpeechDetectionUpdates processedAudioDurationMs]
+ -[LBLocalSpeechDetectionUpdates speechDetected]
+ -[LBLocalSpeechDetectionUpdates toBuilder]
+ -[LBLocalSpeechDetectionUpdatesBuilder .cxx_destruct]
+ -[LBLocalSpeechDetectionUpdatesBuilder build]
+ -[LBLocalSpeechDetectionUpdatesBuilder initWithUpdates:]
+ -[LBLocalSpeechDetectionUpdatesBuilder init]
+ -[LBLocalSpeechDetectionUpdatesBuilder setDidDetectPostVTSilence:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setDidTRPArrivalTimeout:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setIsInvocationUser:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setIsManualMode:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setIsSameUser:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setLastTRPCandidateId:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setLongFormSpeechEventThresholdMet:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setMaxSpeechEventThresholdMet:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setMinSpeechEventThresholdMet:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setMitigationTrailingSilenceThresholdMet:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setNoSpeechTokensDetectedInRequest:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setNoTRPArrivalThresholdMet:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setProcessedAudioDurationMs:]
+ -[LBLocalSpeechDetectionUpdatesBuilder setSpeechDetected:]
+ -[LBLocalSpeechRecognitionSettings initWithRequestId:inputOrigin:speechRecognitionTaskName:speechRecognitionMode:location:jitGrammar:overrideModelPath:applicationName:detectUtterances:continuousListening:shouldHandleCapitalization:secureOfflineOnly:maximumRecognitionDuration:recognitionOverrides:shouldStoreAudioOnDevice:deliverEagerPackage:enableEmojiRecognition:enableAutoPunctuation:UILanguage:enableVoiceCommands:dictationUIInteractionId:sharedUserInfos:prefixText:postfixText:selectedText:powerContext:shouldStartAudioCapture:audioCaptureStartHostTime:audioRecordType:audioRecordDeviceId:shouldGenerateVoiceCommandCandidates:asrLocale:activeUserInfo:messagesContext:sessionId:]
+ -[LBLocalSpeechRecognitionSettings sessionId]
+ -[LBLocalSpeechRecognizerClient _forwardInitialSpeechUpdate]
+ -[LBLocalSpeechRecognizerClient _notifyObserverOfSpeechDetectionEvent:]
+ -[LBLocalSpeechRecognizerClient _querySpeechDetectionUpdatesEventWithCompletion:]
+ -[LBLocalSpeechRecognizerClient _stopAudioCaptureWithReason:requestId:]
+ -[LBLocalSpeechRecognizerClient dismissForRequestId:]
+ -[LBLocalSpeechRecognizerClient localSpeechServiceDidReceiveSpeechDetectionEvent:]
+ -[LBLocalSpeechRecognizerClient localSpeechServiceDidReceiveSpeechDetectionUpdate:]
+ -[LBLocalSpeechRecognizerClient requestingSpeechDetectionNotificationAfter:forRequest:withTrpId:]
+ -[LBLocalSpeechRecognizerClient turnEndedForRequestId:withTrpId:]
+ -[LBLocalSpeechRecognizerClient turnEndedwithContext:]
+ -[LBLocalSpeechRecognizerTurnEndContext .cxx_destruct]
+ -[LBLocalSpeechRecognizerTurnEndContext copyWithZone:]
+ -[LBLocalSpeechRecognizerTurnEndContext description]
+ -[LBLocalSpeechRecognizerTurnEndContext encodeWithCoder:]
+ -[LBLocalSpeechRecognizerTurnEndContext initWithCoder:]
+ -[LBLocalSpeechRecognizerTurnEndContext initWithRequestId:selectedTrpId:]
+ -[LBLocalSpeechRecognizerTurnEndContext initWithRequestId:selectedTrpId:turnEndReason:processedAudioDuration:trailingSilenceDurationMs:]
+ -[LBLocalSpeechRecognizerTurnEndContext initWithRequestId:trpId:turnEndReason:processedAudioDuration:trailingSilenceDurationMs:]
+ -[LBLocalSpeechRecognizerTurnEndContext processedAudioDuration]
+ -[LBLocalSpeechRecognizerTurnEndContext requestId]
+ -[LBLocalSpeechRecognizerTurnEndContext selectedTrpId]
+ -[LBLocalSpeechRecognizerTurnEndContext trailingSilenceDurationMs]
+ -[LBLocalSpeechRecognizerTurnEndContext trpId]
+ -[LBLocalSpeechRecognizerTurnEndContext turnEndReason]
+ GCC_except_table166
+ GCC_except_table293
+ GCC_except_table396
+ GCC_except_table400
+ GCC_except_table409
+ GCC_except_table41
+ GCC_except_table478
+ GCC_except_table582
+ OBJC_IVAR_$_LBAudibleExperienceClient._logger
+ OBJC_IVAR_$_LBAudibleExperienceClient._queue
+ OBJC_IVAR_$_LBAudioChunk._arrivalHostTimeToAudioRecorder
+ OBJC_IVAR_$_LBAudioChunk._data
+ OBJC_IVAR_$_LBAudioChunk._hostTime
+ OBJC_IVAR_$_LBAudioChunk._isFloat
+ OBJC_IVAR_$_LBAudioChunk._numSamples
+ OBJC_IVAR_$_LBAudioChunk._sampleByteDepth
+ OBJC_IVAR_$_LBAudioChunk._startSampleCount
+ OBJC_IVAR_$_LBAudioPacket._chunks
+ OBJC_IVAR_$_LBAudioPacket._duration
+ OBJC_IVAR_$_LBAudioPacket._index
+ OBJC_IVAR_$_LBAudioRecordingAccessor._audioMessageClient
+ OBJC_IVAR_$_LBAudioRecordingAccessor._requestId
+ OBJC_IVAR_$_LBAudioSessionInformEvent._actionType
+ OBJC_IVAR_$_LBAudioSessionInformEvent._timestamp
+ OBJC_IVAR_$_LBAudioSessionRecordingEvent._bundleId
+ OBJC_IVAR_$_LBAudioStreamConfiguration._audioCaptureStartHostTime
+ OBJC_IVAR_$_LBAudioStreamConfiguration._audioRecordDeviceId
+ OBJC_IVAR_$_LBAudioStreamConfiguration._audioRecordType
+ OBJC_IVAR_$_LBAudioStreamConfiguration._outputAudioFormat
+ OBJC_IVAR_$_LBAudioStreamConsumer._configuration
+ OBJC_IVAR_$_LBAudioStreamConsumer._isConsumingStream
+ OBJC_IVAR_$_LBAudioStreamConsumer._queue
+ OBJC_IVAR_$_LBAudioStreamConsumer._stateMachine
+ OBJC_IVAR_$_LBAudioStreamConsumer._stopError
+ OBJC_IVAR_$_LBAudioStreamConsumer._streamConsumerDelegate
+ OBJC_IVAR_$_LBAudioStreamConsumer._uuidString
+ OBJC_IVAR_$_LBAudioStreamConsumer._xpcConnection
+ OBJC_IVAR_$_LBAudioStreamConsumer._xpcConnectionUUIDString
+ OBJC_IVAR_$_LBAudioStreamConsumer._xpcListenerEndpoint
+ OBJC_IVAR_$_LBAudioStreamConsumerConfiguration._requestId
+ OBJC_IVAR_$_LBAudioStreamConsumerConfiguration._streamInfo
+ OBJC_IVAR_$_LBAudioStreamInfo._audioFormat
+ OBJC_IVAR_$_LBAudioStreamInfo._audioRecordDeviceId
+ OBJC_IVAR_$_LBAudioStreamInfo._audioRecordType
+ OBJC_IVAR_$_LBAudioStreamInfo._recordRoute
+ OBJC_IVAR_$_LBAudioStreamInfo._streamId
+ OBJC_IVAR_$_LBAudioStreamProvider._currentOutgoingStreamIndex
+ OBJC_IVAR_$_LBAudioStreamProvider._hasStartedEncodingPaackets
+ OBJC_IVAR_$_LBAudioStreamProvider._incomingAudioChunks
+ OBJC_IVAR_$_LBAudioStreamProvider._incomingStreamInfo
+ OBJC_IVAR_$_LBAudioStreamProvider._isProvidingStream
+ OBJC_IVAR_$_LBAudioStreamProvider._opusConverter
+ OBJC_IVAR_$_LBAudioStreamProvider._outgoingStreamInfo
+ OBJC_IVAR_$_LBAudioStreamProvider._queue
+ OBJC_IVAR_$_LBAudioStreamProvider._requestId
+ OBJC_IVAR_$_LBAudioStreamProvider._stateMachine
+ OBJC_IVAR_$_LBAudioStreamProvider._streamConfiguration
+ OBJC_IVAR_$_LBAudioStreamProvider._streamProviderDelegate
+ OBJC_IVAR_$_LBAudioStreamProvider._uuidString
+ OBJC_IVAR_$_LBAudioStreamProvider._xpcConnection
+ OBJC_IVAR_$_LBAudioStreamProvider._xpcConnectionUUIDString
+ OBJC_IVAR_$_LBAudioStreamProvider._xpcListenerEndpoint
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._didDetectPostVTSilence
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._didTRPArrivalTimeout
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._isInvocationUser
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._isManualMode
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._isSameUser
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._lastTRPCandidateId
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._longFormSpeechEventThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._maxSpeechEventThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._messageHash
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._minSpeechEventThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._mitigationTrailingSilenceThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._noSpeechTokensDetectedInRequest
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._noTRPArrivalThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._processedAudioDurationMs
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdates._speechDetected
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._didDetectPostVTSilence
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._didTRPArrivalTimeout
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._isInvocationUser
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._isManualMode
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._isSameUser
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._lastTRPCandidateId
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._longFormSpeechEventThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._maxSpeechEventThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._minSpeechEventThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._mitigationTrailingSilenceThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._noSpeechTokensDetectedInRequest
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._noTRPArrivalThresholdMet
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._processedAudioDurationMs
+ OBJC_IVAR_$_LBLocalSpeechDetectionUpdatesBuilder._speechDetected
+ OBJC_IVAR_$_LBLocalSpeechRecognitionSettings._sessionId
+ OBJC_IVAR_$_LBLocalSpeechRecognizerTurnEndContext._processedAudioDuration
+ OBJC_IVAR_$_LBLocalSpeechRecognizerTurnEndContext._requestId
+ OBJC_IVAR_$_LBLocalSpeechRecognizerTurnEndContext._selectedTrpId
+ OBJC_IVAR_$_LBLocalSpeechRecognizerTurnEndContext._trailingSilenceDurationMs
+ OBJC_IVAR_$_LBLocalSpeechRecognizerTurnEndContext._trpId
+ OBJC_IVAR_$_LBLocalSpeechRecognizerTurnEndContext._turnEndReason
+ _ExtAudioFileCreateWithURL
+ _ExtAudioFileDispose
+ _ExtAudioFileGetProperty
+ _ExtAudioFileOpenURL
+ _ExtAudioFileRead
+ _ExtAudioFileSetProperty
+ _ExtAudioFileWrite
+ _LBAudibleExperienceErrorDomain
+ _LBAudioStreamConsumerServiceDelegateGetXPCInterface
+ _LBAudioStreamConsumerServiceGetXPCInterface
+ _LBAudioStreamConsumerServiceName
+ _LBAudioStreamProviderServiceDelegateGetXPCInterface
+ _LBAudioStreamProviderServiceGetXPCInterface
+ _LBAudioStreamProviderServiceName
+ _NSLocalizedDescriptionKey
+ _OBJC_CLASS_$_AFAudioSessionEvent
+ _OBJC_CLASS_$_AFAudioSessionEventInformService
+ _OBJC_CLASS_$_CSFAudioConverter
+ _OBJC_CLASS_$_CSFLPCMTypeConverter
+ _OBJC_CLASS_$_CSSiriAudioMessageRequestClient
+ _OBJC_CLASS_$_CSStateMachine
+ _OBJC_CLASS_$_CSUtils
+ _OBJC_CLASS_$_LBAudibleExperienceClient
+ _OBJC_CLASS_$_LBAudibleExperienceError
+ _OBJC_CLASS_$_LBAudioChunk
+ _OBJC_CLASS_$_LBAudioPacket
+ _OBJC_CLASS_$_LBAudioRecordingAccessor
+ _OBJC_CLASS_$_LBAudioSessionInformEvent
+ _OBJC_CLASS_$_LBAudioSessionMediaControlEvent
+ _OBJC_CLASS_$_LBAudioSessionPhoneCallEvent
+ _OBJC_CLASS_$_LBAudioSessionRecordingEvent
+ _OBJC_CLASS_$_LBAudioStreamConfiguration
+ _OBJC_CLASS_$_LBAudioStreamConsumer
+ _OBJC_CLASS_$_LBAudioStreamConsumerConfiguration
+ _OBJC_CLASS_$_LBAudioStreamInfo
+ _OBJC_CLASS_$_LBAudioStreamProvider
+ _OBJC_CLASS_$_LBLocalSpeechDetectionUpdates
+ _OBJC_CLASS_$_LBLocalSpeechDetectionUpdatesBuilder
+ _OBJC_CLASS_$_LBLocalSpeechRecognizerTurnEndContext
+ _OBJC_CLASS_$_NSConstantDictionary
+ _OBJC_CLASS_$_NSData
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_NSFileManager
+ _OBJC_CLASS_$_NSMutableArray
+ _OBJC_CLASS_$_NSMutableDictionary
+ _OBJC_METACLASS_$_LBAudibleExperienceClient
+ _OBJC_METACLASS_$_LBAudibleExperienceError
+ _OBJC_METACLASS_$_LBAudioChunk
+ _OBJC_METACLASS_$_LBAudioPacket
+ _OBJC_METACLASS_$_LBAudioRecordingAccessor
+ _OBJC_METACLASS_$_LBAudioSessionInformEvent
+ _OBJC_METACLASS_$_LBAudioSessionMediaControlEvent
+ _OBJC_METACLASS_$_LBAudioSessionPhoneCallEvent
+ _OBJC_METACLASS_$_LBAudioSessionRecordingEvent
+ _OBJC_METACLASS_$_LBAudioStreamConfiguration
+ _OBJC_METACLASS_$_LBAudioStreamConsumer
+ _OBJC_METACLASS_$_LBAudioStreamConsumerConfiguration
+ _OBJC_METACLASS_$_LBAudioStreamInfo
+ _OBJC_METACLASS_$_LBAudioStreamProvider
+ _OBJC_METACLASS_$_LBLocalSpeechDetectionUpdates
+ _OBJC_METACLASS_$_LBLocalSpeechDetectionUpdatesBuilder
+ _OBJC_METACLASS_$_LBLocalSpeechRecognizerTurnEndContext
+ __36-[LBAudioStreamConsumer _connection]_block_invoke.10
+ __36-[LBAudioStreamProvider _connection]_block_invoke.4
+ __44-[LBLocalSpeechRecognizerClient _connection]_block_invoke.405
+ __75-[LBLocalSpeechRecognizerClient startSpeechRecognitionResultsWithSettings:]_block_invoke.342
+ __OBJC_$_CLASS_METHODS_LBAudibleExperienceError
+ __OBJC_$_CLASS_METHODS_LBAudioChunk
+ __OBJC_$_CLASS_METHODS_LBAudioPacket
+ __OBJC_$_CLASS_METHODS_LBAudioStreamConfiguration
+ __OBJC_$_CLASS_METHODS_LBAudioStreamConsumerConfiguration
+ __OBJC_$_CLASS_METHODS_LBAudioStreamInfo
+ __OBJC_$_CLASS_METHODS_LBLocalSpeechDetectionUpdates
+ __OBJC_$_CLASS_METHODS_LBLocalSpeechRecognizerTurnEndContext
+ __OBJC_$_CLASS_PROP_LIST_LBAudioChunk
+ __OBJC_$_CLASS_PROP_LIST_LBAudioPacket
+ __OBJC_$_CLASS_PROP_LIST_LBAudioStreamConfiguration
+ __OBJC_$_CLASS_PROP_LIST_LBAudioStreamConsumerConfiguration
+ __OBJC_$_CLASS_PROP_LIST_LBAudioStreamInfo
+ __OBJC_$_CLASS_PROP_LIST_LBLocalSpeechDetectionUpdates
+ __OBJC_$_CLASS_PROP_LIST_LBLocalSpeechRecognizerTurnEndContext
+ __OBJC_$_INSTANCE_METHODS_LBAudibleExperienceClient
+ __OBJC_$_INSTANCE_METHODS_LBAudioChunk
+ __OBJC_$_INSTANCE_METHODS_LBAudioPacket
+ __OBJC_$_INSTANCE_METHODS_LBAudioRecordingAccessor
+ __OBJC_$_INSTANCE_METHODS_LBAudioSessionInformEvent
+ __OBJC_$_INSTANCE_METHODS_LBAudioSessionMediaControlEvent
+ __OBJC_$_INSTANCE_METHODS_LBAudioSessionPhoneCallEvent
+ __OBJC_$_INSTANCE_METHODS_LBAudioSessionRecordingEvent
+ __OBJC_$_INSTANCE_METHODS_LBAudioStreamConfiguration
+ __OBJC_$_INSTANCE_METHODS_LBAudioStreamConsumer
+ __OBJC_$_INSTANCE_METHODS_LBAudioStreamConsumerConfiguration
+ __OBJC_$_INSTANCE_METHODS_LBAudioStreamInfo
+ __OBJC_$_INSTANCE_METHODS_LBAudioStreamProvider
+ __OBJC_$_INSTANCE_METHODS_LBLocalSpeechDetectionUpdates
+ __OBJC_$_INSTANCE_METHODS_LBLocalSpeechDetectionUpdatesBuilder
+ __OBJC_$_INSTANCE_METHODS_LBLocalSpeechRecognizerTurnEndContext
+ __OBJC_$_INSTANCE_VARIABLES_LBAudibleExperienceClient
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioChunk
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioPacket
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioRecordingAccessor
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioSessionInformEvent
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioSessionRecordingEvent
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioStreamConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioStreamConsumer
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioStreamConsumerConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioStreamInfo
+ __OBJC_$_INSTANCE_VARIABLES_LBAudioStreamProvider
+ __OBJC_$_INSTANCE_VARIABLES_LBLocalSpeechDetectionUpdates
+ __OBJC_$_INSTANCE_VARIABLES_LBLocalSpeechDetectionUpdatesBuilder
+ __OBJC_$_INSTANCE_VARIABLES_LBLocalSpeechRecognizerTurnEndContext
+ __OBJC_$_PROP_LIST_LBAudibleExperienceClient
+ __OBJC_$_PROP_LIST_LBAudioChunk
+ __OBJC_$_PROP_LIST_LBAudioPacket
+ __OBJC_$_PROP_LIST_LBAudioRecordingAccessor
+ __OBJC_$_PROP_LIST_LBAudioSessionInformEvent
+ __OBJC_$_PROP_LIST_LBAudioSessionRecordingEvent
+ __OBJC_$_PROP_LIST_LBAudioStreamConfiguration
+ __OBJC_$_PROP_LIST_LBAudioStreamConsumer
+ __OBJC_$_PROP_LIST_LBAudioStreamConsumerConfiguration
+ __OBJC_$_PROP_LIST_LBAudioStreamConsuming
+ __OBJC_$_PROP_LIST_LBAudioStreamInfo
+ __OBJC_$_PROP_LIST_LBAudioStreamProvider
+ __OBJC_$_PROP_LIST_LBAudioStreamProviding
+ __OBJC_$_PROP_LIST_LBLocalSpeechDetectionUpdates
+ __OBJC_$_PROP_LIST_LBLocalSpeechRecognizerTurnEndContext
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CSFAudioConverterDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CSStateMachineDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LBAudioStreamConsumerService
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LBAudioStreamConsumerServiceDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LBAudioStreamConsuming
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LBAudioStreamProviderService
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LBAudioStreamProviderServiceDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LBAudioStreamProviding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CSFAudioConverterDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CSStateMachineDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LBAudioStreamConsumerService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LBAudioStreamConsumerServiceDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LBAudioStreamConsuming
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LBAudioStreamProviderService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LBAudioStreamProviderServiceDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LBAudioStreamProviding
+ __OBJC_$_PROTOCOL_REFS_CSFAudioConverterDelegate
+ __OBJC_$_PROTOCOL_REFS_CSStateMachineDelegate
+ __OBJC_$_PROTOCOL_REFS_LBAudioStreamConsumerService
+ __OBJC_$_PROTOCOL_REFS_LBAudioStreamConsumerServiceDelegate
+ __OBJC_$_PROTOCOL_REFS_LBAudioStreamConsuming
+ __OBJC_$_PROTOCOL_REFS_LBAudioStreamProviderService
+ __OBJC_$_PROTOCOL_REFS_LBAudioStreamProviderServiceDelegate
+ __OBJC_$_PROTOCOL_REFS_LBAudioStreamProviding
+ __OBJC_CLASS_PROTOCOLS_$_LBAudioChunk
+ __OBJC_CLASS_PROTOCOLS_$_LBAudioPacket
+ __OBJC_CLASS_PROTOCOLS_$_LBAudioStreamConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_LBAudioStreamConsumer
+ __OBJC_CLASS_PROTOCOLS_$_LBAudioStreamConsumerConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_LBAudioStreamInfo
+ __OBJC_CLASS_PROTOCOLS_$_LBAudioStreamProvider
+ __OBJC_CLASS_PROTOCOLS_$_LBLocalSpeechDetectionUpdates
+ __OBJC_CLASS_PROTOCOLS_$_LBLocalSpeechRecognizerTurnEndContext
+ __OBJC_CLASS_RO_$_LBAudibleExperienceClient
+ __OBJC_CLASS_RO_$_LBAudibleExperienceError
+ __OBJC_CLASS_RO_$_LBAudioChunk
+ __OBJC_CLASS_RO_$_LBAudioPacket
+ __OBJC_CLASS_RO_$_LBAudioRecordingAccessor
+ __OBJC_CLASS_RO_$_LBAudioSessionInformEvent
+ __OBJC_CLASS_RO_$_LBAudioSessionMediaControlEvent
+ __OBJC_CLASS_RO_$_LBAudioSessionPhoneCallEvent
+ __OBJC_CLASS_RO_$_LBAudioSessionRecordingEvent
+ __OBJC_CLASS_RO_$_LBAudioStreamConfiguration
+ __OBJC_CLASS_RO_$_LBAudioStreamConsumer
+ __OBJC_CLASS_RO_$_LBAudioStreamConsumerConfiguration
+ __OBJC_CLASS_RO_$_LBAudioStreamInfo
+ __OBJC_CLASS_RO_$_LBAudioStreamProvider
+ __OBJC_CLASS_RO_$_LBLocalSpeechDetectionUpdates
+ __OBJC_CLASS_RO_$_LBLocalSpeechDetectionUpdatesBuilder
+ __OBJC_CLASS_RO_$_LBLocalSpeechRecognizerTurnEndContext
+ __OBJC_LABEL_PROTOCOL_$_CSFAudioConverterDelegate
+ __OBJC_LABEL_PROTOCOL_$_CSStateMachineDelegate
+ __OBJC_LABEL_PROTOCOL_$_LBAudioStreamConsumerService
+ __OBJC_LABEL_PROTOCOL_$_LBAudioStreamConsumerServiceDelegate
+ __OBJC_LABEL_PROTOCOL_$_LBAudioStreamConsuming
+ __OBJC_LABEL_PROTOCOL_$_LBAudioStreamProviderService
+ __OBJC_LABEL_PROTOCOL_$_LBAudioStreamProviderServiceDelegate
+ __OBJC_LABEL_PROTOCOL_$_LBAudioStreamProviding
+ __OBJC_METACLASS_RO_$_LBAudibleExperienceClient
+ __OBJC_METACLASS_RO_$_LBAudibleExperienceError
+ __OBJC_METACLASS_RO_$_LBAudioChunk
+ __OBJC_METACLASS_RO_$_LBAudioPacket
+ __OBJC_METACLASS_RO_$_LBAudioRecordingAccessor
+ __OBJC_METACLASS_RO_$_LBAudioSessionInformEvent
+ __OBJC_METACLASS_RO_$_LBAudioSessionMediaControlEvent
+ __OBJC_METACLASS_RO_$_LBAudioSessionPhoneCallEvent
+ __OBJC_METACLASS_RO_$_LBAudioSessionRecordingEvent
+ __OBJC_METACLASS_RO_$_LBAudioStreamConfiguration
+ __OBJC_METACLASS_RO_$_LBAudioStreamConsumer
+ __OBJC_METACLASS_RO_$_LBAudioStreamConsumerConfiguration
+ __OBJC_METACLASS_RO_$_LBAudioStreamInfo
+ __OBJC_METACLASS_RO_$_LBAudioStreamProvider
+ __OBJC_METACLASS_RO_$_LBLocalSpeechDetectionUpdates
+ __OBJC_METACLASS_RO_$_LBLocalSpeechDetectionUpdatesBuilder
+ __OBJC_METACLASS_RO_$_LBLocalSpeechRecognizerTurnEndContext
+ __OBJC_PROTOCOL_$_CSFAudioConverterDelegate
+ __OBJC_PROTOCOL_$_CSStateMachineDelegate
+ __OBJC_PROTOCOL_$_LBAudioStreamConsumerService
+ __OBJC_PROTOCOL_$_LBAudioStreamConsumerServiceDelegate
+ __OBJC_PROTOCOL_$_LBAudioStreamConsuming
+ __OBJC_PROTOCOL_$_LBAudioStreamProviderService
+ __OBJC_PROTOCOL_$_LBAudioStreamProviderServiceDelegate
+ __OBJC_PROTOCOL_$_LBAudioStreamProviding
+ __OBJC_PROTOCOL_REFERENCE_$_LBAudioStreamConsumerService
+ __OBJC_PROTOCOL_REFERENCE_$_LBAudioStreamConsumerServiceDelegate
+ __OBJC_PROTOCOL_REFERENCE_$_LBAudioStreamProviderService
+ __OBJC_PROTOCOL_REFERENCE_$_LBAudioStreamProviderServiceDelegate
+ ___36-[LBAudioStreamConsumer _connection]_block_invoke
+ ___36-[LBAudioStreamProvider _connection]_block_invoke
+ ___38-[LBAudioStreamProvider stopStreaming]_block_invoke
+ ___40-[LBAudioStreamProvider startStreaming:]_block_invoke
+ ___46-[LBAudioStreamConsumer setConsumingDelegate:]_block_invoke
+ ___46-[LBAudioStreamProvider setStreamingDelegate:]_block_invoke
+ ___47-[LBAudioStreamProvider didReceiveAudioChunks:]_block_invoke
+ ___51-[LBAudioStreamConsumer consumePackets:completion:]_block_invoke
+ ___51-[LBAudioStreamProvider didStartStreamingWithInfo:]_block_invoke
+ ___51-[LBAudioStreamProvider didStopStreamingWithError:]_block_invoke
+ ___52-[LBAudioStreamConsumer _consumePackets:completion:]_block_invoke
+ ___53-[LBAudioStreamConsumer stopConsumingWithCompletion:]_block_invoke
+ ___53-[LBLocalSpeechRecognizerClient dismissForRequestId:]_block_invoke
+ ___54-[LBLocalSpeechRecognizerClient turnEndedwithContext:]_block_invoke
+ ___58-[LBAudioRecordingAccessor getAudioFileURLWithCompletion:]_block_invoke
+ ___60-[LBLocalSpeechRecognizerClient _forwardInitialSpeechUpdate]_block_invoke
+ ___64-[LBAudibleExperienceClient informAudioSessionEvent:completion:]_block_invoke
+ ___64-[LBAudioStreamConsumer didStopConsumingForRequestId:withError:]_block_invoke
+ ___67-[LBAttendingStatesServiceClient disableAttendingForRootRequestId:]_block_invoke
+ ___68-[LBAudioStreamConsumer startConsumingWithConfiguration:completion:]_block_invoke
+ ___69-[LBAudioStreamConsumer _startConsumingWithConfiguration:completion:]_block_invoke
+ ___69-[LBAudioStreamConsumer _startConsumingWithConfiguration:completion:]_block_invoke_2
+ ___71-[LBAudibleExperienceClient _handleWillStartPhoneCallEvent:completion:]_block_invoke
+ ___71-[LBAudibleExperienceClient _handleWillStartRecordingEvent:completion:]_block_invoke
+ ___71-[LBAudioRecordingAccessor writeAudioFileToURL:audioFormat:completion:]_block_invoke
+ ___71-[LBLocalSpeechRecognizerClient _stopAudioCaptureWithReason:requestId:]_block_invoke
+ ___73-[LBAudibleExperienceClient _handleDidCompletePhoneCallEvent:completion:]_block_invoke
+ ___73-[LBAudibleExperienceClient _handleDidCompleteRecordingEvent:completion:]_block_invoke
+ ___74-[LBAudibleExperienceClient _handleWillStartMediaControlEvent:completion:]_block_invoke
+ ___76-[LBAudibleExperienceClient _handleDidCompleteMediaControlEvent:completion:]_block_invoke
+ ___82-[LBAudibleExperienceClient _prepareAudioSessionForPhoneCallWithEvent:completion:]_block_invoke
+ ___82-[LBAudibleExperienceClient _prepareAudioSessionForPhoneCallWithEvent:completion:]_block_invoke_2
+ ___82-[LBAudibleExperienceClient _prepareAudioSessionForRecordingWithEvent:completion:]_block_invoke
+ ___82-[LBAudibleExperienceClient _prepareAudioSessionForRecordingWithEvent:completion:]_block_invoke_2
+ ___85-[LBAudibleExperienceClient _prepareAudioSessionForMediaControlWithEvent:completion:]_block_invoke
+ ___85-[LBAudibleExperienceClient _prepareAudioSessionForMediaControlWithEvent:completion:]_block_invoke_2
+ ___97-[LBLocalSpeechRecognizerClient requestingSpeechDetectionNotificationAfter:forRequest:withTrpId:]_block_invoke
+ ___NSArray0__struct
+ ___block_descriptor_32_e39_v16?0"<AFAudioSessionEventMutating>"8l
+ ___block_descriptor_40_e8_32bs_e28_v24?0"NSString"8"NSURL"16l
+ ___block_descriptor_40_e8_32s_e51_v24?0"LBLocalSpeechDetectionUpdates"8"NSError"16l
+ ___block_descriptor_40_e8_32w_e5_v8?0l
+ ___block_descriptor_48_e8_32bs40w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs48w_e20_v20?0B8"NSError"12l
+ ___block_descriptor_56_e8_32s40bs48w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48bs_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48w_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48s_e5_v8?0l
+ ___block_descriptor_65_e8_32s40s48bs56w_e5_v8?0l
+ ___block_descriptor_72_e8_32s40s48s56bs_e15_v16?0"NSURL"8l
+ ___copy_helper_block_e8_32b40w
+ ___copy_helper_block_e8_32s40b48w
+ ___copy_helper_block_e8_32s40s48b56w
+ ___copy_helper_block_e8_32s40s48s56b
+ ___copy_helper_block_e8_32s40s48w
+ ___copy_helper_block_e8_32w
+ ___destroy_helper_block_e8_32s40s48s56s
+ ___destroy_helper_block_e8_32s40s48s56w
+ ___destroy_helper_block_e8_32s40s48w
+ ___destroy_helper_block_e8_32w
+ ___getSMTSpeechDetectionUpdateClass_block_invoke
+ __block_literal_global.1569
+ __block_literal_global.16
+ __block_literal_global.18
+ _mach_absolute_time
+ _malloc_type_malloc
+ _objc_allocWithZone
+ _objc_autorelease
+ _objc_enumerationMutation
+ _objc_msgSend$URLByAppendingPathComponent:isDirectory:
+ _objc_msgSend$URLByDeletingLastPathComponent
+ _objc_msgSend$_cleanupAudioSessionForMediaControlWithEvent:completion:
+ _objc_msgSend$_cleanupAudioSessionForPhoneCallWithEvent:completion:
+ _objc_msgSend$_cleanupAudioSessionForRecordingWithEvent:completion:
+ _objc_msgSend$_cleanupStreamInfo
+ _objc_msgSend$_computeMessageHash
+ _objc_msgSend$_consumePackets:completion:
+ _objc_msgSend$_convertChunksToOpus:
+ _objc_msgSend$_didReceiveAudioChunks:
+ _objc_msgSend$_didStartStreamingWithInfo:
+ _objc_msgSend$_didStopConsumingForRequestId:withError:
+ _objc_msgSend$_didStopStreamingWithError:
+ _objc_msgSend$_eventName:
+ _objc_msgSend$_flushConversionBufferIfNecessary
+ _objc_msgSend$_formatIsSupported:
+ _objc_msgSend$_forwardInitialSpeechUpdate
+ _objc_msgSend$_handleDidCompleteMediaControlEvent:completion:
+ _objc_msgSend$_handleDidCompletePhoneCallEvent:completion:
+ _objc_msgSend$_handleDidCompleteRecordingEvent:completion:
+ _objc_msgSend$_handleMediaControlEvent:completion:
+ _objc_msgSend$_handlePhoneCallEvent:completion:
+ _objc_msgSend$_handleRecordingEvent:completion:
+ _objc_msgSend$_handleWillStartMediaControlEvent:completion:
+ _objc_msgSend$_handleWillStartPhoneCallEvent:completion:
+ _objc_msgSend$_handleWillStartRecordingEvent:completion:
+ _objc_msgSend$_interruptionHandler:
+ _objc_msgSend$_invalidationHandler:
+ _objc_msgSend$_notifyDelegateDidStopWithError:
+ _objc_msgSend$_notifyDelegateOfChunks:fromFormat:toFormat:
+ _objc_msgSend$_notifyDelegateOfFloatConvertedChunks:
+ _objc_msgSend$_notifyDelegateOfNativeChunks:
+ _objc_msgSend$_notifyDelegateOfShortConvertedChunks:
+ _objc_msgSend$_notifyObserverOfSpeechDetectionEvent:
+ _objc_msgSend$_prepareAudioSessionForMediaControlWithEvent:completion:
+ _objc_msgSend$_prepareAudioSessionForPhoneCallWithEvent:completion:
+ _objc_msgSend$_prepareAudioSessionForRecordingWithEvent:completion:
+ _objc_msgSend$_querySpeechDetectionUpdatesEventWithCompletion:
+ _objc_msgSend$_resetStreamInfo
+ _objc_msgSend$_sanitizeStreamConfiguration:
+ _objc_msgSend$_setupStateMachine
+ _objc_msgSend$_startConsumingWithConfiguration:completion:
+ _objc_msgSend$_startStreaming:
+ _objc_msgSend$_stateName:
+ _objc_msgSend$_stopAudioCaptureWithReason:requestId:
+ _objc_msgSend$_stopConsumingWithCompletion:
+ _objc_msgSend$_stopStreaming
+ _objc_msgSend$actionType
+ _objc_msgSend$addEntriesFromDictionary:
+ _objc_msgSend$addObject:
+ _objc_msgSend$addSamples:timestamp:arrivalTimestampToAudioRecorder:
+ _objc_msgSend$addTransitionFrom:to:for:
+ _objc_msgSend$addTransitionFromAnyStateTo:for:
+ _objc_msgSend$allocWithZone:
+ _objc_msgSend$arrivalHostTimeToAudioRecorder
+ _objc_msgSend$audioFormat
+ _objc_msgSend$audioMessageClient
+ _objc_msgSend$audioStreamConsumer:didStopWithError:
+ _objc_msgSend$audioStreamProvider:didStartWithInfo:
+ _objc_msgSend$audioStreamProvider:didStopWithError:
+ _objc_msgSend$audioStreamProvider:receivedPackets:
+ _objc_msgSend$bundleId
+ _objc_msgSend$consumePackets:forRequestId:completion:
+ _objc_msgSend$containerURLForSecurityApplicationGroupIdentifier:
+ _objc_msgSend$convertAudioFromURL:toURL:format:completion:
+ _objc_msgSend$convertToFloatLPCMBufFromShortLPCMBuf:
+ _objc_msgSend$convertToShortLPCMBufFromFloatLPCMBuf:
+ _objc_msgSend$count
+ _objc_msgSend$countByEnumeratingWithState:objects:count:
+ _objc_msgSend$createDirectoryAtURL:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$currentState
+ _objc_msgSend$data
+ _objc_msgSend$date
+ _objc_msgSend$decodeArrayOfObjectsOfClass:forKey:
+ _objc_msgSend$decodeBoolForKey:
+ _objc_msgSend$decodeIntegerForKey:
+ _objc_msgSend$defaultManager
+ _objc_msgSend$dictionaryWithObjects:forKeys:count:
+ _objc_msgSend$didDetectPostVTSilence
+ _objc_msgSend$didTRPArrivalTimeout
+ _objc_msgSend$disableAttendingForRootRequestId:
+ _objc_msgSend$encodeBool:forKey:
+ _objc_msgSend$encodeInteger:forKey:
+ _objc_msgSend$errorWithCode:
+ _objc_msgSend$errorWithCode:localizedDescription:
+ _objc_msgSend$errorWithCode:userInfo:
+ _objc_msgSend$fileExistsAtPath:
+ _objc_msgSend$flush
+ _objc_msgSend$getAudioFileURLWithCompletion:
+ _objc_msgSend$getAudioFileWithRequestId:completion:
+ _objc_msgSend$hash
+ _objc_msgSend$hostTime
+ _objc_msgSend$informAudioSessionEvent:completion:
+ _objc_msgSend$init
+ _objc_msgSend$initWithActionType:timestamp:
+ _objc_msgSend$initWithActionType:timestamp:bundleId:
+ _objc_msgSend$initWithAudioCaptureStartHostTime:outputAudioFormat:audioRecordType:audioRecordDeviceId:
+ _objc_msgSend$initWithAudioRecordType:audioRecordDeviceId:recordRoute:audioFormat:streamIdentifier:
+ _objc_msgSend$initWithBuilder:
+ _objc_msgSend$initWithCapacity:
+ _objc_msgSend$initWithChunks:index:
+ _objc_msgSend$initWithData:numSamples:sampleByteDepth:startSampleCount:hostTime:arrivalHostTimeToAudioRecorder:isFloat:
+ _objc_msgSend$initWithDelegate:xpcListenerEndpoint:
+ _objc_msgSend$initWithInitialState:
+ _objc_msgSend$initWithLastTRPCandidateId:speechDetected:isSameUser:isInvocationUser:didDetectPostVTSilence:didTRPArrivalTimeout:noSpeechTokensDetectedInRequest:minSpeechEventThresholdMet:longFormSpeechEventThresholdMet:maxSpeechEventThresholdMet:noTRPArrivalThresholdMet:mitigationTrailingSilenceThresholdMet:isManualMode:processedAudioDurationMs:
+ _objc_msgSend$initWithRequestId:inputOrigin:speechRecognitionTaskName:speechRecognitionMode:location:jitGrammar:overrideModelPath:applicationName:detectUtterances:continuousListening:shouldHandleCapitalization:secureOfflineOnly:maximumRecognitionDuration:recognitionOverrides:shouldStoreAudioOnDevice:deliverEagerPackage:enableEmojiRecognition:enableAutoPunctuation:UILanguage:enableVoiceCommands:dictationUIInteractionId:sharedUserInfos:prefixText:postfixText:selectedText:powerContext:shouldStartAudioCapture:audioCaptureStartHostTime:audioRecordType:audioRecordDeviceId:shouldGenerateVoiceCommandCandidates:asrLocale:activeUserInfo:messagesContext:sessionId:
+ _objc_msgSend$initWithRequestId:selectedTrpId:
+ _objc_msgSend$initWithRequestId:selectedTrpId:turnEndReason:processedAudioDuration:trailingSilenceDurationMs:
+ _objc_msgSend$initWithUpdates:
+ _objc_msgSend$isAudioStreamConsumingEnabled
+ _objc_msgSend$isAudioStreamProvidingEnabled
+ _objc_msgSend$isInvocationUser
+ _objc_msgSend$isManualMode
+ _objc_msgSend$isSameUser
+ _objc_msgSend$lastTRPCandidateId
+ _objc_msgSend$linkItemAtURL:toURL:error:
+ _objc_msgSend$localSpeechRecognizerClient:receivedSpeechDetectionEvent:
+ _objc_msgSend$localSpeechRecognizerClient:receivedSpeechDetectionUpdate:
+ _objc_msgSend$localizedDescriptionForCode:
+ _objc_msgSend$logger
+ _objc_msgSend$loggingHeartbeatRate
+ _objc_msgSend$longFormSpeechEventThresholdMet
+ _objc_msgSend$maxSpeechEventThresholdMet
+ _objc_msgSend$minSpeechEventThresholdMet
+ _objc_msgSend$mitigationTrailingSilenceThresholdMet
+ _objc_msgSend$noSpeechTokensDetectedInRequest
+ _objc_msgSend$noTRPArrivalThresholdMet
+ _objc_msgSend$objectForKey:
+ _objc_msgSend$opusConverter
+ _objc_msgSend$outputAudioFormat
+ _objc_msgSend$path
+ _objc_msgSend$performTransitionForEvent:
+ _objc_msgSend$processedAudioDurationMs
+ _objc_msgSend$recordRoute
+ _objc_msgSend$releaseAudioMessageRetainLockFromRequestId:
+ _objc_msgSend$reset
+ _objc_msgSend$setAudioCaptureStartHostTime:
+ _objc_msgSend$setAudioFormat:
+ _objc_msgSend$setAudioRecordDeviceId:
+ _objc_msgSend$setAudioRecordType:
+ _objc_msgSend$setEventTime:
+ _objc_msgSend$setEventType:
+ _objc_msgSend$setHostTime:
+ _objc_msgSend$setInterface:forSelector:argumentIndex:ofReply:
+ _objc_msgSend$setObject:forKey:
+ _objc_msgSend$setOutputAudioFormat:
+ _objc_msgSend$setRecordRoute:
+ _objc_msgSend$setRequestId:
+ _objc_msgSend$setStreamInfo:
+ _objc_msgSend$speechDetected
+ _objc_msgSend$startConsumingWithConfiguration:completion:
+ _objc_msgSend$startStreamingWithDelegate:timestamp:
+ _objc_msgSend$stopStreaming
+ _objc_msgSend$streamId
+ _objc_msgSend$stringWithFormat:
+ _objc_msgSend$turnEndReasonString:
+ _objc_msgSend$turnEndedwithContext:
+ _objc_opt_isKindOfClass
+ _objc_setProperty_nonatomic_copy
+ getSMTSpeechDetectionUpdateClass.softClass
+ localSpeechServiceDidReceiveSpeechDetectionUpdate:.heartbeat
- +[CSRecordTypeSpeechEventConverter getRecordTypeForSpeechEvent:]
- +[CSRecordTypeSpeechEventConverter getSpeechEventForRecordType:]
- GCC_except_table108
- GCC_except_table13
- GCC_except_table161
- GCC_except_table230
- _NSLog
- _OBJC_METACLASS_$_CSRecordTypeSpeechEventConverter
- __44-[LBLocalSpeechRecognizerClient _connection]_block_invoke.339
- __75-[LBLocalSpeechRecognizerClient startSpeechRecognitionResultsWithSettings:]_block_invoke.289
- __OBJC_$_CLASS_METHODS_CSRecordTypeSpeechEventConverter
- __OBJC_CLASS_RO_$_CSRecordTypeSpeechEventConverter
- __OBJC_METACLASS_RO_$_CSRecordTypeSpeechEventConverter
- _objc_retainAutorelease
- _objc_retainAutoreleaseReturnValue

```
