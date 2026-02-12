## CMCapture

> `/System/Library/PrivateFrameworks/CMCapture.framework/Versions/A/CMCapture`

```diff

-664.40.19.0.0
-  __TEXT.__text: 0x39aac8
+665.61.14.0.0
+  __TEXT.__text: 0x3a0404
   __TEXT.__auth_stubs: 0x3e20
-  __TEXT.__objc_methlist: 0x24314
-  __TEXT.__cstring: 0x5736d
-  __TEXT.__const: 0x142b48
-  __TEXT.__gcc_except_tab: 0x126c
-  __TEXT.__oslogstring: 0x23c59
-  __TEXT.__dlopen_cstrs: 0x140
+  __TEXT.__objc_methlist: 0x24684
+  __TEXT.__cstring: 0x57d75
+  __TEXT.__const: 0x142b88
+  __TEXT.__gcc_except_tab: 0x131c
+  __TEXT.__oslogstring: 0x24cbb
+  __TEXT.__dlopen_cstrs: 0x1e4
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0x8c38
-  __TEXT.__objc_classname: 0x4cc0
-  __TEXT.__objc_methname: 0x7fe17
-  __TEXT.__objc_methtype: 0xe922
-  __TEXT.__objc_stubs: 0x32220
-  __DATA_CONST.__got: 0x5c20
-  __DATA_CONST.__const: 0x5200
-  __DATA_CONST.__objc_classlist: 0x1160
+  __TEXT.__unwind_info: 0x8cf0
+  __TEXT.__objc_classname: 0x4d2c
+  __TEXT.__objc_methname: 0x80abb
+  __TEXT.__objc_methtype: 0xe9b8
+  __TEXT.__objc_stubs: 0x329a0
+  __DATA_CONST.__got: 0x5c30
+  __DATA_CONST.__const: 0x52c8
+  __DATA_CONST.__objc_classlist: 0x1168
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x2f8
+  __DATA_CONST.__objc_protolist: 0x300
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf9f0
+  __DATA_CONST.__objc_selrefs: 0xfc28
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x1058
-  __DATA_CONST.__objc_arraydata: 0x1420
+  __DATA_CONST.__objc_superrefs: 0x1060
+  __DATA_CONST.__objc_arraydata: 0x1428
   __AUTH_CONST.__auth_got: 0x1f20
-  __AUTH_CONST.__auth_ptr: 0x68
-  __AUTH_CONST.__const: 0x4d90
-  __AUTH_CONST.__cfstring: 0x33fe0
-  __AUTH_CONST.__objc_const: 0x661b0
-  __AUTH_CONST.__objc_intobj: 0x3588
-  __AUTH_CONST.__objc_arrayobj: 0x1098
+  __AUTH_CONST.__auth_ptr: 0x90
+  __AUTH_CONST.__const: 0x4df0
+  __AUTH_CONST.__cfstring: 0x347c0
+  __AUTH_CONST.__objc_const: 0x66c70
+  __AUTH_CONST.__objc_intobj: 0x3600
+  __AUTH_CONST.__objc_arrayobj: 0x10b0
   __AUTH_CONST.__objc_doubleobj: 0x1e0
   __AUTH_CONST.__objc_floatobj: 0x170
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH.__objc_data: 0x1db0
-  __DATA.__objc_ivar: 0x79c0
-  __DATA.__data: 0x257c
+  __AUTH.__objc_data: 0x1e00
+  __DATA.__objc_ivar: 0x7abc
+  __DATA.__data: 0x25dc
   __DATA.__common: 0xb20
-  __DATA.__bss: 0x1238
+  __DATA.__bss: 0x1250
   __DATA_DIRTY.__objc_data: 0x9010
   __DATA_DIRTY.__data: 0x1060
   __DATA_DIRTY.__common: 0xe0
-  __DATA_DIRTY.__bss: 0x868
+  __DATA_DIRTY.__bss: 0x878
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: C57FEF73-BB81-3B3F-970C-37793A3792C1
-  Functions: 20152
-  Symbols:   47010
+  UUID: E4C3B40E-D6B0-334F-811C-77520851730D
+  Functions: 20286
+  Symbols:   47335
   CStrings:  0
 
Symbols:
+ +[BWSourceNode initialize]
+ -[BWBackgroundBlurNode .cxx_destruct]
+ -[BWBackgroundBlurNode _builtInDisplayPhysicalSizeInInches]
+ -[BWBackgroundBlurNode ambientLightColor]
+ -[BWBackgroundBlurNode prepareForCurrentConfigurationToBecomeLive].cold.1
+ -[BWBackgroundBlurNode ringLightEnabled]
+ -[BWBackgroundBlurNode setAmbientLightColor:]
+ -[BWBackgroundBlurNode setRingLightEnabled:]
+ -[BWBackgroundBlurNode setRingLightScreenNitsEstimationEnabledChangedDelegate:]
+ -[BWBackgroundBlurNode setRingLightScreenNitsEstimationEnabledChangedDelegate:].cold.1
+ -[BWFigVideoCaptureDevice ringLightAutoOverridden]
+ -[BWFigVideoCaptureDevice ringLightColor]
+ -[BWFigVideoCaptureDevice ringLightEnabled]
+ -[BWFigVideoCaptureDevice ringLightSupported]
+ -[BWFigVideoCaptureDevice setRingLightAutoOverridden:]
+ -[BWFigVideoCaptureDevice setRingLightColor:]
+ -[BWFigVideoCaptureDevice setRingLightEnabled:]
+ -[BWFigVideoCaptureDevice setRingLightSupported:]
+ -[BWGraph _attributeGraphTimeoutWithStopping:]
+ -[BWGraph _attributeSourceNodeTimeoutTransitioningToState:]
+ -[BWGraph _attributeSourceNodeTimeoutTransitioningToState:].cold.1
+ -[BWGraph _collectOffendingNodesAfterGraphTimeoutWithStopping:]
+ -[BWMultiStreamCameraSourceNode didChangeRingLightScreenNitsEstimationEnabled:]
+ -[BWNodeConnection pipelineStageExecutingOnConnectedInput]
+ -[BWPanoCaptureAnalyticsPayload averageLuxValue]
+ -[BWPanoCaptureAnalyticsPayload averageTranslationX]
+ -[BWPanoCaptureAnalyticsPayload averageTranslationY]
+ -[BWPanoCaptureAnalyticsPayload eventDictionary]
+ -[BWPanoCaptureAnalyticsPayload eventName]
+ -[BWPanoCaptureAnalyticsPayload exposureTime]
+ -[BWPanoCaptureAnalyticsPayload focusDistance]
+ -[BWPanoCaptureAnalyticsPayload init]
+ -[BWPanoCaptureAnalyticsPayload maxLuxValue]
+ -[BWPanoCaptureAnalyticsPayload minLuxValue]
+ -[BWPanoCaptureAnalyticsPayload numFrames]
+ -[BWPanoCaptureAnalyticsPayload reset]
+ -[BWPanoCaptureAnalyticsPayload setAverageLuxValue:]
+ -[BWPanoCaptureAnalyticsPayload setAverageTranslationX:]
+ -[BWPanoCaptureAnalyticsPayload setAverageTranslationY:]
+ -[BWPanoCaptureAnalyticsPayload setExposureTime:]
+ -[BWPanoCaptureAnalyticsPayload setFocusDistance:]
+ -[BWPanoCaptureAnalyticsPayload setMaxLuxValue:]
+ -[BWPanoCaptureAnalyticsPayload setMinLuxValue:]
+ -[BWPanoCaptureAnalyticsPayload setNumFrames:]
+ -[BWPipelineStage activeInput]
+ -[BWRemoteQueueSinkNode _initializePanoAnalytics:]
+ -[BWRemoteQueueSinkNode _reportPanoCaptureCoreAnalyticsData:]
+ -[BWRemoteQueueSinkNode _updateLuxStats:]
+ -[BWRemoteQueueSinkNode panoRecordingInProgress]
+ -[BWRemoteQueueSinkNode setPanoRecordingInProgress:]
+ -[BWSourceNode setSourceStartState:]
+ -[BWSourceNode sourceStartState]
+ -[BWSourceNode transitionStateForMakeOutputsLiveIfNeeded]
+ -[BWSourceNode transitionToStartedState:]
+ -[BWSourceNode transitionToStoppedState:]
+ -[BWSourceNode willStartDeferred]
+ -[BWStartupCalibrationAnalyticsPayload degradedAPSMagnetErrorOccurred]
+ -[BWStartupCalibrationAnalyticsPayload offsetEstimatorStatus]
+ -[BWStartupCalibrationAnalyticsPayload setDegradedAPSMagnetErrorOccurred:]
+ -[BWStartupCalibrationAnalyticsPayload setOffsetEstimatorStatus:]
+ -[BWStillImageCoordinatorNode osStatePropertyList]
+ -[BWStreamingSessionAnalyticsPayload ringLightAutoOverridden]
+ -[BWStreamingSessionAnalyticsPayload ringLightColor]
+ -[BWStreamingSessionAnalyticsPayload ringLightEnabled]
+ -[BWStreamingSessionAnalyticsPayload ringLightSupported]
+ -[BWStreamingSessionAnalyticsPayload ringLightTime]
+ -[BWStreamingSessionAnalyticsPayload setRingLightAutoOverridden:]
+ -[BWStreamingSessionAnalyticsPayload setRingLightColor:]
+ -[BWStreamingSessionAnalyticsPayload setRingLightEnabled:]
+ -[BWStreamingSessionAnalyticsPayload setRingLightSupported:]
+ -[BWStreamingSessionAnalyticsPayload setRingLightTime:]
+ -[BWTemporalFilterNode _clearOutInputSampleBufferQueue]
+ -[BWTemporalFilterNode _dropInputSampleWithPTS:droppedFromFilterSessionCallback:]
+ -[CMCaptureLocalSessionVideoConfiguration ringLightAutoSupported]
+ -[CMCaptureLocalSessionVideoConfiguration ringLightEnabled]
+ -[CMCaptureLocalSessionVideoConfiguration setRingLightAutoSupported:]
+ -[CMCaptureLocalSessionVideoConfiguration setRingLightEnabled:]
+ -[FigCaptureVideoDataSinkConfiguration panoRecordingInProgress]
+ -[FigCaptureVideoDataSinkConfiguration ringLightEnabled]
+ -[FigCaptureVideoDataSinkConfiguration setPanoRecordingInProgress:]
+ -[FigCaptureVideoDataSinkConfiguration setRingLightEnabled:]
+ -[FigCaptureVideoDataSinkPipeline setBackgroundBlurNodePropertiesWhileRunning:]
+ -[FigCaptureVideoDataSinkPipeline setBackgroundBlurNodeRingLightScreenNitsEstimationEnabledChangedDelegate:]
+ -[FigCaptureVideoDataSinkPipeline setPanoRecordingInProgress:]
+ -[FigCaptureVideoDataSinkPipelineConfiguration setRingLightEnabled:]
+ GCC_except_table16
+ GCC_except_table26
+ GCC_except_table324
+ GCC_except_table474
+ GCC_except_table524
+ GCC_except_table529
+ GCC_except_table534
+ GCC_except_table536
+ GCC_except_table538
+ GCC_except_table58
+ GCC_except_table63
+ GCC_except_table65
+ GCC_except_table73
+ GCC_except_table79
+ GCC_except_table86
+ GCC_except_table89
+ OBJC_IVAR_$_BWBackgroundBlurNode._ambientLightColor
+ OBJC_IVAR_$_BWBackgroundBlurNode._ambientLightSensor
+ OBJC_IVAR_$_BWBackgroundBlurNode._currentUserBrightness
+ OBJC_IVAR_$_BWBackgroundBlurNode._displayServicesClient
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightAdaptiveSettings
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightAdjustWidth
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightAutoColorEnabled
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightBias
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightColor
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightEnabled
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightMetadataFile
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightMode
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightOnboardingState
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightRecommendedColorTemperatureNormalized
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightRecommendedScreenNitsFloor
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightScreenBrightnessUserOverridden
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightScreenNitsEstimationEnabledChangedDelegate
+ OBJC_IVAR_$_BWBackgroundBlurNode._ringLightWidth
+ OBJC_IVAR_$_BWBackgroundBlurNode._userBrightnessChangeLock
+ OBJC_IVAR_$_BWBackgroundBlurNode._userChangeBrightnessFinalNits
+ OBJC_IVAR_$_BWBackgroundBlurNode._userChangeBrightnessInitialNits
+ OBJC_IVAR_$_BWBackgroundBlurNode._weakReferenceToSelf
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._ringLightAutoOverridden
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._ringLightColor
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._ringLightColorChanged
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._ringLightColorInitial
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._ringLightEnabled
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._ringLightStartTime
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._ringLightSupported
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._ringLightTotalTime
+ OBJC_IVAR_$_BWMultiStreamCameraSourceNode._ringLightScreenNitsEstimationEnabled
+ OBJC_IVAR_$_BWPanoCaptureAnalyticsPayload._averageLuxValue
+ OBJC_IVAR_$_BWPanoCaptureAnalyticsPayload._averageTranslationX
+ OBJC_IVAR_$_BWPanoCaptureAnalyticsPayload._averageTranslationY
+ OBJC_IVAR_$_BWPanoCaptureAnalyticsPayload._exposureTime
+ OBJC_IVAR_$_BWPanoCaptureAnalyticsPayload._focusDistance
+ OBJC_IVAR_$_BWPanoCaptureAnalyticsPayload._maxLuxValue
+ OBJC_IVAR_$_BWPanoCaptureAnalyticsPayload._minLuxValue
+ OBJC_IVAR_$_BWPanoCaptureAnalyticsPayload._numFrames
+ OBJC_IVAR_$_BWPipelineStage._activeInput
+ OBJC_IVAR_$_BWRemoteQueueSinkNode._accumulatedLux
+ OBJC_IVAR_$_BWRemoteQueueSinkNode._initialAccumulatedTranslation
+ OBJC_IVAR_$_BWRemoteQueueSinkNode._initialExposureTime
+ OBJC_IVAR_$_BWRemoteQueueSinkNode._initialFocusDistance
+ OBJC_IVAR_$_BWRemoteQueueSinkNode._maxLux
+ OBJC_IVAR_$_BWRemoteQueueSinkNode._minLux
+ OBJC_IVAR_$_BWRemoteQueueSinkNode._numFrames
+ OBJC_IVAR_$_BWRemoteQueueSinkNode._panoRecordingAlreadyInProgress
+ OBJC_IVAR_$_BWRemoteQueueSinkNode._panoRecordingInProgress
+ OBJC_IVAR_$_BWSourceNode._sourceStartState
+ OBJC_IVAR_$_BWStartupCalibrationAnalyticsPayload._degradedAPSMagnetErrorOccurred
+ OBJC_IVAR_$_BWStartupCalibrationAnalyticsPayload._offsetEstimatorStatus
+ OBJC_IVAR_$_BWStillImageCoordinatorNode._osStateHandle
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._ringLightAutoOverridden
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._ringLightColor
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._ringLightEnabled
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._ringLightSupported
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._ringLightTime
+ OBJC_IVAR_$_CMCaptureLocalSessionVideoConfiguration._ringLightAutoSupported
+ OBJC_IVAR_$_CMCaptureLocalSessionVideoConfiguration._ringLightEnabled
+ OBJC_IVAR_$_FigCaptureVideoDataSinkConfiguration._panoRecordingInProgress
+ OBJC_IVAR_$_FigCaptureVideoDataSinkConfiguration._ringLightEnabled
+ OBJC_IVAR_$_FigCaptureVideoDataSinkPipelineConfiguration._ringLightEnabled
+ _FigCaptureClientApplicationIDIsSidecarExtensionCamera
+ _FigCaptureClientApplicationIdentifierSidecarExtensionCamera
+ _FigCaptureProprietaryDefaultsRingLightActiveKey
+ _FigCaptureProprietaryDefaultsRingLightAdaptiveSettingsKey
+ _FigCaptureProprietaryDefaultsRingLightAutoColorEnabledKey
+ _FigCaptureProprietaryDefaultsRingLightAutoSupportedKey
+ _FigCaptureProprietaryDefaultsRingLightBiasKey
+ _FigCaptureProprietaryDefaultsRingLightColorKey
+ _FigCaptureProprietaryDefaultsRingLightEnabledKey
+ _FigCaptureProprietaryDefaultsRingLightMetadataFileKey
+ _FigCaptureProprietaryDefaultsRingLightModeKey
+ _FigCaptureProprietaryDefaultsRingLightOnboardingPreviousTipTimestampKey
+ _FigCaptureProprietaryDefaultsRingLightOnboardingStateKey
+ _FigCaptureProprietaryDefaultsRingLightOnboardingStrikeCountKey
+ _FigCaptureProprietaryDefaultsRingLightRecommendedColorKey
+ _FigCaptureProprietaryDefaultsRingLightScreenNitsFloorKey
+ _FigCaptureProprietaryDefaultsRingLightSupportedKey
+ _FigCaptureProprietaryDefaultsRingLightWidthKey
+ _FigCaptureRingLightActiveDefault
+ _FigCaptureRingLightAdaptiveSettingsDefault
+ _FigCaptureRingLightAutoColorEnabledDefault
+ _FigCaptureRingLightAutoSupportedDefault
+ _FigCaptureRingLightBiasDefault
+ _FigCaptureRingLightColorDefault
+ _FigCaptureRingLightEnabledDefault
+ _FigCaptureRingLightModeDefault
+ _FigCaptureRingLightOnboardingStateDefault
+ _FigCaptureRingLightOnboardingStrikeCountDefault
+ _FigCaptureRingLightRecommendedColorDefault
+ _FigCaptureRingLightScreenNitsFloorDefault
+ _FigCaptureRingLightSupportedDefault
+ _FigCaptureRingLightWidthDefault
+ _OBJC_CLASS_$_BWPanoCaptureAnalyticsPayload
+ _OBJC_CLASS_$_CADisplay
+ _OBJC_CLASS_$_DisplayServicesClient
+ _OBJC_METACLASS_$_BWPanoCaptureAnalyticsPayload
+ __221-[BWBackgroundBlurNode initWithStillImageCaptureEnabled:maxLossyCompressionLevel:fastSwitchEnabled:availableEffects:activeEffect:isHighQualitySupported:upstreamDeviceOrientationCorrectionEnabled:deviceType:captureDevice:]_block_invoke.12
+ __221-[BWBackgroundBlurNode initWithStillImageCaptureEnabled:maxLossyCompressionLevel:fastSwitchEnabled:availableEffects:activeEffect:isHighQualitySupported:upstreamDeviceOrientationCorrectionEnabled:deviceType:captureDevice:]_block_invoke.31
+ __56-[BWStillImageCoordinatorNode handleNodeError:forInput:]_block_invoke.114
+ __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.103
+ __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.105
+ __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.108
+ __73-[BWStillImageCoordinatorNode didReachEndOfDataForConfigurationID:input:]_block_invoke.70
+ __82-[BWBackgroundBlurNode _updateActiveReactions:currentRenderPTS:requestedTriggers:]_block_invoke.105
+ __82-[BWBackgroundBlurNode _updateActiveReactions:currentRenderPTS:requestedTriggers:]_block_invoke.98
+ __87-[BWStillImageCoordinatorNode configurationWithID:updatedFormat:didBecomeLiveForInput:]_block_invoke.66
+ __OBJC_$_CLASS_METHODS_BWSourceNode
+ __OBJC_$_INSTANCE_METHODS_BWPanoCaptureAnalyticsPayload
+ __OBJC_$_INSTANCE_VARIABLES_BWPanoCaptureAnalyticsPayload
+ __OBJC_$_INSTANCE_VARIABLES_BWSourceNode
+ __OBJC_$_PROP_LIST_BWPanoCaptureAnalyticsPayload
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_BWBackgroundBlurNodeRingLightScreenNitsEstimationEnabledChangedDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_BWBackgroundBlurNodeRingLightScreenNitsEstimationEnabledChangedDelegate
+ __OBJC_$_PROTOCOL_REFS_BWBackgroundBlurNodeRingLightScreenNitsEstimationEnabledChangedDelegate
+ __OBJC_CLASS_PROTOCOLS_$_BWPanoCaptureAnalyticsPayload
+ __OBJC_CLASS_RO_$_BWPanoCaptureAnalyticsPayload
+ __OBJC_LABEL_PROTOCOL_$_BWBackgroundBlurNodeRingLightScreenNitsEstimationEnabledChangedDelegate
+ __OBJC_METACLASS_RO_$_BWPanoCaptureAnalyticsPayload
+ __OBJC_PROTOCOL_$_BWBackgroundBlurNodeRingLightScreenNitsEstimationEnabledChangedDelegate
+ ___49-[CMCaptureLocalSessionController initWithQueue:]_block_invoke
+ ___49-[CMCaptureLocalSessionController initWithQueue:]_block_invoke_2
+ ___block_descriptor_40_e8_32w_e21_v24?0"NSString"816l
+ ___block_descriptor_40_e8_32w_e24_v32?0"NSString"8Q1624l
+ ___getPTEffectRingLightInputClass_block_invoke
+ __block_literal_global.1045
+ __block_literal_global.1553
+ __block_literal_global.173
+ __block_literal_global.235
+ __block_literal_global.374
+ __block_literal_global.417
+ __btfn_temporalFilterSessionCallback_block_invoke.96
+ __btfn_temporalFilterSessionCallback_block_invoke.96.cold.1
+ __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1050
+ __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1050.cold.1
+ __getPTEffectRingLightInputClass_block_invoke.cold.1
+ __multiStreamCameraSourceNode_outputSampleBuffer_block_invoke.1543
+ __multiStreamCameraSourceNode_outputSampleBuffer_block_invoke.1551
+ _captureSession_updateGraphForSinkConfigurationChanges
+ _kFigCaptureSessionVideoDataSinkProperty_PanoRecordingInProgress
+ _kFigCaptureSourceAttributeKey_PhotoModeFrameRatesForSystemPressureLevel
+ _kFigCaptureSourceAttributeKey_PortraitFrameRatesForSystemPressureLevel
+ _objc_msgSend$activeInput
+ _objc_msgSend$addObserver:forKey:callHandlerForInitialValue:defaultChangedHandler:
+ _objc_msgSend$ambientLightColor
+ _objc_msgSend$copyPropertyForKey:andDisplay:
+ _objc_msgSend$didChangeRingLightScreenNitsEstimationEnabled:
+ _objc_msgSend$displays
+ _objc_msgSend$panoRecordingInProgress
+ _objc_msgSend$physicalSize
+ _objc_msgSend$pipelineStageExecutingOnConnectedInput
+ _objc_msgSend$recommendedColorTemperatureNormalized
+ _objc_msgSend$registerDisplayNotificationCallbackBlock:
+ _objc_msgSend$registerNotificationForKey:andDisplay:
+ _objc_msgSend$removeObserver:forKey:
+ _objc_msgSend$ringLightAdaptiveSettings
+ _objc_msgSend$ringLightConfig
+ _objc_msgSend$ringLightEnabled
+ _objc_msgSend$ringLightInput
+ _objc_msgSend$ringLightOutput
+ _objc_msgSend$ringLightWidth
+ _objc_msgSend$screenNitsFloor
+ _objc_msgSend$setAlsColor:
+ _objc_msgSend$setAmbientColorEstimationMode:
+ _objc_msgSend$setAmbientLightColor:
+ _objc_msgSend$setAverageTranslationX:
+ _objc_msgSend$setAverageTranslationY:
+ _objc_msgSend$setCurrentRingLightWidth:
+ _objc_msgSend$setCurrentScreenNits:
+ _objc_msgSend$setDegradedAPSMagnetErrorOccurred:
+ _objc_msgSend$setDeviceMaxScreenNits:
+ _objc_msgSend$setDeviceScreenSizeInches:
+ _objc_msgSend$setExposureTime:
+ _objc_msgSend$setFocusDistance:
+ _objc_msgSend$setMetadataDictionary:
+ _objc_msgSend$setNumFrames:
+ _objc_msgSend$setOffsetEstimatorStatus:
+ _objc_msgSend$setPanoRecordingInProgress:
+ _objc_msgSend$setProperty:withKey:andDisplay:
+ _objc_msgSend$setRingLightAdaptiveSettings:
+ _objc_msgSend$setRingLightAutoOverridden:
+ _objc_msgSend$setRingLightAutoSupported:
+ _objc_msgSend$setRingLightColor:
+ _objc_msgSend$setRingLightEnabled:
+ _objc_msgSend$setRingLightInput:
+ _objc_msgSend$setRingLightMetadataFile:
+ _objc_msgSend$setRingLightScreenNitsEstimationEnabledChangedDelegate:
+ _objc_msgSend$setRingLightSupported:
+ _objc_msgSend$setRingLightTime:
+ _objc_msgSend$setRingLightUserColorTemperatureNormalized:
+ _objc_msgSend$setScreenNitsEstimationMode:
+ _objc_msgSend$setSourceStartState:
+ _objc_msgSend$setString:
+ _objc_msgSend$setUserScreenBrightnessChangeFrom:
+ _objc_msgSend$setUserScreenBrightnessChangeTo:
+ _objc_msgSend$sourceStartState
+ _objc_msgSend$transitionStateForMakeOutputsLiveIfNeeded
+ _objc_msgSend$transitionToStartedState:
+ _objc_msgSend$transitionToStoppedState:
+ _objc_msgSend$unregisterDisplayNotificationBlock
+ _objc_msgSend$unregisterNotificationForKey:
+ _objc_msgSend$willStartDeferred
+ _os_unfair_lock_trylock
+ _sPTEffectSuspensionLock
+ _sSuspendedPTEffect
+ captureSession_checkClientSessionIsAllowedToRun.cold.1
+ captureSession_updateGraphForSinkConfigurationChanges.cold.1
+ getPTEffectRingLightInputClass.softClass
- -[BWGraph _attributeGraphStopTimeout]
- -[BWGraph _collectActiveNodesAfterGraphStopTimeout]
- -[BWGraph _collectActiveSinkNodesAfterGraphStopTimeout]
- -[BWTemporalFilterNode _dropInputSampleWithPTS:]
- -[BWTemporalFilterNode renderSampleBuffer:forInput:].cold.1
- GCC_except_table322
- GCC_except_table473
- GCC_except_table522
- GCC_except_table528
- GCC_except_table533
- GCC_except_table535
- GCC_except_table537
- GCC_except_table62
- GCC_except_table70
- GCC_except_table74
- _CMSimpleQueueReset
- _OUTLINED_FUNCTION_279
- __56-[BWStillImageCoordinatorNode handleNodeError:forInput:]_block_invoke.110
- __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.101
- __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.104
- __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.99
- __73-[BWStillImageCoordinatorNode didReachEndOfDataForConfigurationID:input:]_block_invoke.66
- __82-[BWBackgroundBlurNode _updateActiveReactions:currentRenderPTS:requestedTriggers:]_block_invoke.52
- __82-[BWBackgroundBlurNode _updateActiveReactions:currentRenderPTS:requestedTriggers:]_block_invoke.59
- __87-[BWStillImageCoordinatorNode configurationWithID:updatedFormat:didBecomeLiveForInput:]_block_invoke.62
- __block_literal_global.1042
- __block_literal_global.125
- __block_literal_global.1550
- __block_literal_global.211
- __block_literal_global.213
- __block_literal_global.260
- __block_literal_global.303
- __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1047
- __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1047.cold.1
- __multiStreamCameraSourceNode_outputSampleBuffer_block_invoke.1540
- __multiStreamCameraSourceNode_outputSampleBuffer_block_invoke.1548
- _kFigCaptureSourceAttributeKey_FrameRatesForSystemPressureLevel

```
