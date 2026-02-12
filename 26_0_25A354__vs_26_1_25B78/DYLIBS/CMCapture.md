## CMCapture

> `/System/Library/PrivateFrameworks/CMCapture.framework/Versions/A/CMCapture`

```diff

-664.6.4.0.0
-  __TEXT.__text: 0x38bce8
-  __TEXT.__auth_stubs: 0x3e00
-  __TEXT.__objc_methlist: 0x23d5c
-  __TEXT.__cstring: 0x55ccb
-  __TEXT.__const: 0x142b08
-  __TEXT.__gcc_except_tab: 0x11f8
-  __TEXT.__oslogstring: 0x22192
+664.40.19.0.0
+  __TEXT.__text: 0x39aac8
+  __TEXT.__auth_stubs: 0x3e20
+  __TEXT.__objc_methlist: 0x24314
+  __TEXT.__cstring: 0x5736d
+  __TEXT.__const: 0x142b48
+  __TEXT.__gcc_except_tab: 0x126c
+  __TEXT.__oslogstring: 0x23c59
   __TEXT.__dlopen_cstrs: 0x140
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0x8aa0
-  __TEXT.__eh_frame: 0x68
-  __TEXT.__objc_classname: 0x4c4e
-  __TEXT.__objc_methname: 0x7e2dc
-  __TEXT.__objc_methtype: 0xe84a
-  __TEXT.__objc_stubs: 0x31660
-  __DATA_CONST.__got: 0x5bb8
-  __DATA_CONST.__const: 0x5118
-  __DATA_CONST.__objc_classlist: 0x1150
+  __TEXT.__unwind_info: 0x8c38
+  __TEXT.__objc_classname: 0x4cc0
+  __TEXT.__objc_methname: 0x7fe17
+  __TEXT.__objc_methtype: 0xe922
+  __TEXT.__objc_stubs: 0x32220
+  __DATA_CONST.__got: 0x5c20
+  __DATA_CONST.__const: 0x5200
+  __DATA_CONST.__objc_classlist: 0x1160
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x2f0
+  __DATA_CONST.__objc_protolist: 0x2f8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf6e0
+  __DATA_CONST.__objc_selrefs: 0xf9f0
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x1050
-  __DATA_CONST.__objc_arraydata: 0x13c8
-  __AUTH_CONST.__auth_got: 0x1f10
+  __DATA_CONST.__objc_superrefs: 0x1058
+  __DATA_CONST.__objc_arraydata: 0x1420
+  __AUTH_CONST.__auth_got: 0x1f20
   __AUTH_CONST.__auth_ptr: 0x68
-  __AUTH_CONST.__const: 0x4cf0
-  __AUTH_CONST.__cfstring: 0x335c0
-  __AUTH_CONST.__objc_const: 0x65260
-  __AUTH_CONST.__objc_intobj: 0x34e0
-  __AUTH_CONST.__objc_arrayobj: 0x1038
+  __AUTH_CONST.__const: 0x4d90
+  __AUTH_CONST.__cfstring: 0x33fe0
+  __AUTH_CONST.__objc_const: 0x661b0
+  __AUTH_CONST.__objc_intobj: 0x3588
+  __AUTH_CONST.__objc_arrayobj: 0x1098
   __AUTH_CONST.__objc_doubleobj: 0x1e0
   __AUTH_CONST.__objc_floatobj: 0x170
-  __AUTH_CONST.__objc_dictobj: 0xa0
-  __AUTH.__objc_data: 0x1d10
-  __DATA.__objc_ivar: 0x7860
-  __DATA.__data: 0x251c
-  __DATA.__common: 0xae0
+  __AUTH_CONST.__objc_dictobj: 0xc8
+  __AUTH.__objc_data: 0x1db0
+  __DATA.__objc_ivar: 0x79c0
+  __DATA.__data: 0x257c
+  __DATA.__common: 0xb20
   __DATA.__bss: 0x1238
   __DATA_DIRTY.__objc_data: 0x9010
   __DATA_DIRTY.__data: 0x1060
   __DATA_DIRTY.__common: 0xe0
-  __DATA_DIRTY.__bss: 0x858
+  __DATA_DIRTY.__bss: 0x868
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 14EC72BF-284B-3036-A1C6-420C041FBCC8
-  Functions: 19936
-  Symbols:   46509
+  UUID: C57FEF73-BB81-3B3F-970C-37793A3792C1
+  Functions: 20152
+  Symbols:   47010
   CStrings:  0
 
Symbols:
+ +[FigCaptureSessionAttachedSessionManager initialize]
+ -[BWCinematicFramingNode initWithOutputDimensions:cameraInfoByPortType:horizontalSensorBinningFactor:verticalSensorBinningFactor:deviceOrientationCorrectionEnabled:stillImageCaptureEnabled:objectMetadataIdentifiers:maxLossyCompressionLevel:portTypes:cinematicFramingControls:cameraHasDistortionCoefficients:cameraHasCalibrationValidMaxRadius:centerStageMetadataDeliveryEnabled:pipelineType:downStreamRequires10BitPixelFormat:]
+ -[BWCinematicFramingNode multipleFacesDetectedCumulativeTime]
+ -[BWCinematicFramingNode singleFaceDetectedCumulativeTime]
+ -[BWDeferredBufferIntermediate _createCVPixelBufferFromAttributes:pixelFormat:pixelBuffer:]
+ -[BWDeferredPipelineParameters cameraSensorOrientationCompensationDegreesCW]
+ -[BWDeferredPipelineParameters setCameraSensorOrientationCompensationDegreesCW:]
+ -[BWDeskCamNode initWithOutputDimensions:cameraInfoByPortType:horizontalSensorBinningFactor:verticalSensorBinningFactor:stillImageCaptureEnabled:objectMetadataIdentifiers:maxLossyCompressionLevel:portType:overheadCameraMode:captureDevice:downStreamRequires10BitPixelFormat:]
+ -[BWFaceDetectionNode updateMetadataIdentifiers:rectOfInterest:emitsEmptyObjectDetectionMetadata:]
+ -[BWFanOutNode activateExtendedOutput:]
+ -[BWFanOutNode addExtendedOutput]
+ -[BWFanOutNode removeExtendedOutput:]
+ -[BWFigVideoCaptureDevice _addExifMetadata:fromTimeMachine:].cold.1
+ -[BWFigVideoCaptureDevice _updateDynamicAspectRatioCumulativeTimeForStopTime:]
+ -[BWFigVideoCaptureDevice aspectRatioForTrueVideoTransition]
+ -[BWFigVideoCaptureDevice liveReconfigureForOutputAspectRatioCompleted:forConfigurationID:]
+ -[BWFigVideoCaptureDevice outputAspectRatioSupported]
+ -[BWFigVideoCaptureDevice setAspectRatioForTrueVideoTransition:]
+ -[BWFigVideoCaptureDevice setMaximumFrameRate:attachedSessionID:]
+ -[BWFigVideoCaptureDevice setOutputAspectRatioSupported:]
+ -[BWFigVideoCaptureStream needsRollingShutterCorrection]
+ -[BWFigVideoCaptureStream setMaximumFrameRate:attachedSessionID:]
+ -[BWFunnelNode addExtendedInput]
+ -[BWGraph cancelLiveExtension:]
+ -[BWGraph commitLiveExtension:withError:]
+ -[BWGraph commitLiveExtension:withError:].cold.1
+ -[BWGraph createAndBeginLiveExtension]
+ -[BWGraph createAndBeginLiveExtension].cold.1
+ -[BWGraph nodesUnsupportedForLiveReconfiguration]
+ -[BWGraph prepareLiveExtensionToBecomeLive:]
+ -[BWGraph registerEmitSampleBufferSemaphoreFromNode:toNode:]
+ -[BWMovieLevelMetadataForProResRaw updateMetadataFromSampleBuffer:withCameraInfo:].cold.15
+ -[BWMultiStreamCameraSourceNode _addMetadataUsedByVideoEncoderToPixelBufferForSampleBuffer:nodeOutput:]
+ -[BWMultiStreamCameraSourceNode _bringStreamUpToDate].cold.4
+ -[BWMultiStreamCameraSourceNode activateSecureMetadataOutputConfiguration:forAttachedSesssion:]
+ -[BWMultiStreamCameraSourceNode deactivateSecureMetadataForAttachedSession:]
+ -[BWNodeOutput setSourceEmitSemaphore:]
+ -[BWNodeOutput sourceEmitSemaphore]
+ -[BWPhotoEncoderController _addMetadataAttachmentsForEncodingScheme:sampleBuffer:requestedSettings:captureType:parentImageHandle:exifExtraRotationDegrees:]
+ -[BWPhotoEncoderController _addOrientationOptionsToDictionary:encodingScheme:metadata:allowSensorOrientationRotation:]
+ -[BWPhotoEncoderController _addOrientationOptionsToDictionary:encodingScheme:orientation:allowSensorOrientationRotation:]
+ -[BWPhotoEncoderController _encodePhotoForEncodingScheme:pixelBuffer:imageDimensions:processingFlags:metadata:thumbnailOptions:requestedStillImageCaptureSettings:resolvedStillImageCaptureSettings:cropRect:usePixelsOutsideCrop:allowSensorOrientationRotation:mainImageHandleInOut:]
+ -[BWPhotoEncoderController _newMetadataAttachmentsForEncodingScheme:sampleBuffer:requestedSettings:captureType:exifExtraRotationDegrees:]
+ -[BWPhotoEncoderController _optionsForEncodingScheme:pixelBuffer:imageDimensions:processingFlags:metadata:thumbnailOptions:requestedStillImageCaptureSettings:resolvedStillImageCaptureSettings:cropRect:usePixelsOutsideCrop:allowSensorOrientationRotation:containerOptionsOut:encodingOptionsOut:]
+ -[BWPhotoEncoderController legacySensorOrientationRotationDegreesForCapture]
+ -[BWPhotoEncoderControllerConfiguration clientIsCameraOrDerivative]
+ -[BWPhotoEncoderControllerConfiguration setClientIsCameraOrDerivative:]
+ -[BWPreviewStitcherNode _getInputRect:outputRect:inputShiftAppliedInOutputRect:toTransferPixelBuffer:rect:intoPixelBufferDimensions:rect:withInputShift:shiftOutsideBoundingRectAllowed:ignoreBounds:scale:forFinalOutput:]
+ -[BWSecureMetadataOutputConfigurator registerAttachedSessionID:]
+ -[BWSecureMetadataOutputConfigurator resetAllConfigurations]
+ -[BWSecureMetadataOutputConfigurator setConfiguration:forAttachedSessionID:]
+ -[BWSecureMetadataOutputConfigurator setMaximumFrameRate:forAttachedSessionID:]
+ -[BWSecureMetadataOutputConfigurator unregisterAttachedSessionID:]
+ -[BWSmartCropNode _processFaceDetectionTimeAnalytics:]
+ -[BWSmartCropNode _startFaceDetectionTimeAnalytics]
+ -[BWSmartCropNode _updateDetectedFacesArray:]
+ -[BWSmartCropNode _updateFaceDetectionTimeAnalytics]
+ -[BWSmartCropNode multipleFacesDetectedCumulativeTime]
+ -[BWSmartCropNode singleFaceDetectedCumulativeTime]
+ -[BWStillImageAnalyticsPayloadCommon awbBGain]
+ -[BWStillImageAnalyticsPayloadCommon awbGGain]
+ -[BWStillImageAnalyticsPayloadCommon awbRGain]
+ -[BWStillImageAnalyticsPayloadCommon photometerInfo]
+ -[BWStillImageAnalyticsPayloadCommon recoveredFromError]
+ -[BWStillImageAnalyticsPayloadCommon setAwbBGain:]
+ -[BWStillImageAnalyticsPayloadCommon setAwbGGain:]
+ -[BWStillImageAnalyticsPayloadCommon setAwbRGain:]
+ -[BWStillImageAnalyticsPayloadCommon setPhotometerInfo:]
+ -[BWStillImageAnalyticsPayloadCommon setRecoveredFromError:]
+ -[BWStillImageCaptureMetadata exifFocalLengthMultiplier]
+ -[BWStillImageCaptureMetadata processingError]
+ -[BWStillImageCaptureMetadata proxyProcessingError]
+ -[BWStillImageCaptureMetadata setExifFocalLengthMultiplier:]
+ -[BWStillImageCaptureMetadata setProcessingError:]
+ -[BWStillImageCaptureMetadata setProxyProcessingError:]
+ -[BWStillImageProcessingSettings optimizedProcessingWithCropAndDownscaleEnabled]
+ -[BWStillImageProcessingSettings setOptimizedProcessingWithCropAndDownscaleEnabled:]
+ -[BWStreamingSessionAnalyticsPayload cinematicFramingMultipleFacesDetectedTime]
+ -[BWStreamingSessionAnalyticsPayload cinematicFramingSingleFaceDetectedTime]
+ -[BWStreamingSessionAnalyticsPayload dynamicAspectRatio16x9Time]
+ -[BWStreamingSessionAnalyticsPayload dynamicAspectRatio1x1Time]
+ -[BWStreamingSessionAnalyticsPayload dynamicAspectRatio3x4Time]
+ -[BWStreamingSessionAnalyticsPayload dynamicAspectRatio4x3Time]
+ -[BWStreamingSessionAnalyticsPayload dynamicAspectRatio9x16Time]
+ -[BWStreamingSessionAnalyticsPayload dynamicAspectRatioSupported]
+ -[BWStreamingSessionAnalyticsPayload setCinematicFramingMultipleFacesDetectedTime:]
+ -[BWStreamingSessionAnalyticsPayload setCinematicFramingSingleFaceDetectedTime:]
+ -[BWStreamingSessionAnalyticsPayload setDynamicAspectRatio16x9Time:]
+ -[BWStreamingSessionAnalyticsPayload setDynamicAspectRatio1x1Time:]
+ -[BWStreamingSessionAnalyticsPayload setDynamicAspectRatio3x4Time:]
+ -[BWStreamingSessionAnalyticsPayload setDynamicAspectRatio4x3Time:]
+ -[BWStreamingSessionAnalyticsPayload setDynamicAspectRatio9x16Time:]
+ -[BWStreamingSessionAnalyticsPayload setDynamicAspectRatioSupported:]
+ -[BWStreamingSessionAnalyticsPayload setSmartCropSupported:]
+ -[BWStreamingSessionAnalyticsPayload smartCropSupported]
+ -[BWTemporalFilterNode initWithMaxLossyCompression:filterSessionConfiguration:lowLightBandingMitigationEnabled:]
+ -[BWVISNode _transformPointsInMetadata:pts:]
+ -[BWVISNode _transformRectanglesInMetadata:pts:]
+ -[BWVISNode generatedTransformsOutputDimensionsOverride]
+ -[BWVISNode setGeneratedTransformsOutputDimensionsOverride:]
+ -[BWVISProcessorControllerConfiguration faceStabilizationSigmaModulationExponent]
+ -[BWVISProcessorControllerConfiguration faceStabilizationSigmaModulationSmoothTransitionMultiplier]
+ -[BWVISProcessorControllerConfiguration generatedTransformsOutputDimensionsOverride]
+ -[BWVISProcessorControllerConfiguration setFaceStabilizationSigmaModulationExponent:]
+ -[BWVISProcessorControllerConfiguration setFaceStabilizationSigmaModulationSmoothTransitionMultiplier:]
+ -[BWVISProcessorControllerConfiguration setGeneratedTransformsOutputDimensionsOverride:]
+ -[BWVideoCompressorNode initWithCompressionSettings:overCaptureEnabled:stereoVideoCompressionEnabled:maxVideoFrameRate:delayedCompressorCleanupEnabled:maxLossyCompressionLevel:cameraInfoByPortType:]
+ -[CMCaptureLocalSessionController _createCaptureSessions].cold.1
+ -[CMCaptureLocalSessionController _determineMetadataCameraConfiguration]
+ -[CMCaptureLocalSessionController _newMetadataCameraFigCaptureSessionConfiguration]
+ -[CMCaptureLocalSessionController _resolveMetadataCameraFigCaptureSessionConfigurationValuesFromLocalSessionConfigurationValues]
+ -[CMCaptureLocalSessionController _startSessionForMetadataCameraStream:outError:]
+ -[CMCaptureLocalSessionController _startSessionForVideoCameraStream:outError:]
+ -[CMCaptureLocalSessionController _stopSessionForMetadataCameraStream:outError:]
+ -[CMCaptureLocalSessionController _stopSessionForVideoCameraStream:outError:]
+ -[CMCaptureLocalSessionController _updateSessionConfigurationForMetadataCameraStream]
+ -[CMCaptureLocalSessionController metadataCameraSourceAttributes]
+ -[CMCaptureLocalSessionController startSessionForStream:outError:]
+ -[CMCaptureLocalSessionController stopSessionForStream:outError:]
+ -[CMCaptureLocalSessionOutputStream _copyMetadataOnlySampleBufferFromSampleBuffer:]
+ -[CMCaptureLocalSessionOutputStream faceTrackingAttributes]
+ -[CMCaptureLocalSessionOutputStream setFaceTrackingAttributes:]
+ -[CMCaptureLocalSessionVideoConfiguration setTemporalFilterLowLightBandingMitigationEnabled:]
+ -[CMCaptureLocalSessionVideoConfiguration temporalFilterLowLightBandingMitigationEnabled]
+ -[FigCaptureCMIOExtensionMetadataStream authorizedToStartStreamForClient:]
+ -[FigCaptureCMIOExtensionMetadataStream configureStream]
+ -[FigCaptureCMIOExtensionMetadataStream createCMIOStreamProperties]
+ -[FigCaptureCMIOExtensionMetadataStream startStreamAndReturnError:]
+ -[FigCaptureCMIOExtensionStream _stopFigCaptureSessionAndRestoreDefaultValues:]
+ -[FigCaptureCameraParameters nrfProcessingDimensionsForOptimizedLearnedFusionForSuperwide]
+ -[FigCaptureCameraParameters softISPCropDimensionsForOptimizedLearnedFusionForSuperwide]
+ -[FigCaptureCameraSourcePipeline activateSecureMetadataOutputConfigurationForSessionID:]
+ -[FigCaptureCameraSourcePipeline addMetadataOutputNetworksForSessionID:graph:]
+ -[FigCaptureCameraSourcePipeline createOutputNetworkForOutput:withFanOutCount:graph:sessionID:]
+ -[FigCaptureCameraSourcePipeline metadataCategoriesForConnectionConfiguration:]
+ -[FigCaptureCameraSourcePipeline metadataObjectConnectionConfigurationForSessionID:]
+ -[FigCaptureCameraSourcePipeline metadataOutputsByCategoryForSessionID:connectionConfiguration:]
+ -[FigCaptureCameraSourcePipeline registerAttachedSessionID:]
+ -[FigCaptureCameraSourcePipeline removeMetadataOutputNetworksForOutputs:graph:sessionID:]
+ -[FigCaptureCameraSourcePipeline removeMetadataOutputNetworksForSessionID:graph:]
+ -[FigCaptureCameraSourcePipeline setMetadataObjectConnectionConfiguration:forSessionID:]
+ -[FigCaptureMetadataSinkPipeline extendForNodeOutputs:withConnectionConfiguration:]
+ -[FigCaptureMetadataSinkPipeline removeNodeOutputs:withConnectionConfiguration:]
+ -[FigCaptureMovieFileSinkPipelineConfiguration setProResRawCaptureEnabled:]
+ -[FigCaptureMovieFileSinkPipelineVISConfiguration setVisGeneratedTransformsOutputDimensionsOverride:]
+ -[FigCaptureSessionAttachedSessionManager _generateStateLog]
+ -[FigCaptureSessionAttachedSessionManager _startNextSession]
+ -[FigCaptureSessionAttachedSessionManager _stopAttachedSessionsAndRemoveHostSession:]
+ -[FigCaptureSessionAttachedSessionManager attachToRunningSession:]
+ -[FigCaptureSessionAttachedSessionManager init]
+ -[FigCaptureSessionAttachedSessionManager sessionDidReconfigure:]
+ -[FigCaptureSessionAttachedSessionManager sessionDidStartRunning:sessionContainsVideoSource:sessionContainsCameraSource:]
+ -[FigCaptureSessionAttachedSessionManager sessionDidStopRunning:captureDeviceStolen:sessionIsEligibleToAttach:clientStartedSession:]
+ -[FigCaptureSessionAttachedSessionManager sessionInvalidated:]
+ -[FigCaptureSessionConfiguration eligibleToAttachToExistingCaptureSession]
+ -[FigCaptureSessionConfiguration supportsAttachingSessionConfiguration:]
+ -[FigCaptureSessionObservatory attachSessionToHostSession:]
+ -[FigCaptureSessionObservatory captureSessionInvalidated:]
+ -[FigCaptureSessionPipelines addCameraSourcePipeline:sessionID:]
+ -[FigCaptureSessionPipelines addMetadataSinkPipeline:sessionID:]
+ -[FigCaptureSessionPipelines cameraSourcePipelineWithSessionID:]
+ -[FigCaptureSessionPipelines metadataSinkPipelineWithSessionID:]
+ -[FigCaptureSessionPipelines removeCameraSourcePipelineWithSessionID:]
+ -[FigCaptureSessionPipelines removeMetadataSinkPipelineWithSessionID:]
+ -[FigCaptureSourceCommonSettings metadataCameraHostingSupported]
+ -[FigCaptureSourceConfiguration(FigCaptureSourceConfigurationInternal) proResRawCaptureEnabled]
+ -[FigCaptureSourceVideoFormat videoStabilizationGeneratedTransformsOutputHeightOverride]
+ -[FigCaptureSourceVideoFormat videoStabilizationGeneratedTransformsOutputWidthOverride]
+ -[FigCaptureStillImageSettings orientationMetadataExplicitlySet]
+ -[FigCaptureVISPipeline _buildVISPipelineWithUpstreamOutput:graph:parentPipeline:videoCaptureConnectionConfiguration:pipelineStage:sdofPipelineStage:videoStabilizationType:motionAttachmentsSource:fillExtendedRowsOfOutputBuffer:overCaptureEnabled:stereoMode:videoStabilizationOverscanOverride:videoStabilizationStrength:motionMetadataPreloadingEnabled:visExecutionMode:pipelineTraceID:captureDevice:outputDimensions:generatedTransformsOutputDimensionsOverride:P3ToBT2020ConversionEnabled:stabilizeDepthAttachments:outputDepthDimensions:maxLossyCompressionLevel:videoSTFEnabled:videoGreenGhostMitigationEnabled:lightSourceMaskAndKeypointDescriptorDataEnabled:videoGreenGhostOfflineMetadataEnabled:videoGreenGhostOfflineLightSourceMaskEnabled:personSegmentationRenderingEnabled:smartStyleRenderingEnabled:smartStyleReversibilityEnabled:lowResImageUsedByVideoEncoderEnabled:portTypesWithGeometricDistortionCorrectionInVISEnabled:visProcessingSemaphore:]
+ -[FigCaptureVISPipeline _newVISNodeWithUpstreamOutput:graph:parentPipeline:videoCaptureConnectionConfiguration:videoStabilizationType:motionAttachmentsSource:fillExtendedRowsOfOutputBuffer:overCaptureEnabled:stereoMode:videoStabilizationOverscanOverride:videoStabilizationStrength:motionMetadataPreloadingEnabled:visExecutionMode:pipelineTraceID:pipelineStage:captureDevice:outputDimensions:generatedTransformsOutputDimensionsOverride:irisVISCleanOutputRectOut:P3ToBT2020ConversionEnabled:stabilizeDepthAttachments:outputDepthDimensions:maxLossyCompressionLevel:videoSTFEnabled:videoGreenGhostMitigationEnabled:lightSourceMaskAndKeypointDescriptorDataEnabled:videoGreenGhostOfflineMetadataEnabled:videoGreenGhostOfflineLightSourceMaskEnabled:personSegmentationRenderingEnabled:smartStyleRenderingEnabled:smartStyleReversibilityEnabled:lowResImageUsedByVideoEncoderEnabled:portTypesWithGeometricDistortionCorrectionInVISEnabled:visProcessingSemaphore:]
+ -[FigCaptureVISPipeline initWithUpstreamOutput:graph:name:parentPipeline:videoCaptureConnectionConfiguration:pipelineStage:sdofPipelineStage:videoStabilizationType:motionAttachmentsSource:fillExtendedRowsOfOutputBuffer:overCaptureEnabled:stereoMode:videoStabilizationOverscanOverride:videoStabilizationStrength:motionMetadataPreloadingEnabled:visExecutionMode:pipelineTraceID:captureDevice:outputDimensions:generatedTransformsOutputDimensionsOverride:P3ToBT2020ConversionEnabled:stabilizeDepthAttachments:outputDepthDimensions:maxLossyCompressionLevel:videoSTFEnabled:videoGreenGhostMitigationEnabled:lightSourceMaskAndKeypointDescriptorDataEnabled:videoGreenGhostOfflineMetadataEnabled:videoGreenGhostOfflineLightSourceMaskEnabled:personSegmentationRenderingEnabled:smartStyleRenderingEnabled:smartStyleReversibilityEnabled:lowResImageUsedByVideoEncoderEnabled:portTypesWithGeometricDistortionCorrectionInVISEnabled:visProcessingSemaphore:]
+ -[FigCaptureVideoDataSinkConfiguration setTemporalFilterLowLightBandingMitigationEnabled:]
+ -[FigCaptureVideoDataSinkConfiguration temporalFilterLowLightBandingMitigationEnabled]
+ -[FigCaptureVideoDataSinkPipelineConfiguration setTemporalFilterLowLightBandingMitigationEnabled:]
+ -[FigCaptureVideoDataSinkPipelineConfiguration setVisGeneratedTransformsOutputDimensionsOverride:]
+ BWUpdateFrameLevelMetadataForProResRaw.cold.10
+ BWUpdateFrameLevelMetadataForProResRaw.cold.11
+ BWUpdateFrameLevelMetadataForProResRaw.cold.12
+ BWUpdateFrameLevelMetadataForProResRaw.cold.13
+ BWUpdateFrameLevelMetadataForProResRaw.cold.6
+ BWUpdateFrameLevelMetadataForProResRaw.cold.7
+ BWUpdateFrameLevelMetadataForProResRaw.cold.8
+ BWUpdateFrameLevelMetadataForProResRaw.cold.9
+ FigCaptureMetadataUtilitiesLensModelString.sFnumberFormatter
+ FigCaptureMetadataUtilitiesLensModelString.sFocalLengthFormatter
+ FigCaptureMetadataUtilitiesLensModelString.sOnceToken
+ FigCaptureMetadataUtilitiesStillImageExifOrientationFromRotationDegreesAndMirrored.cold.1
+ FigVideoCaptureSourceActivateAttachedCaptureSource.cold.1
+ FigVideoCaptureSourceActivateAttachedCaptureSource.cold.2
+ GCC_except_table100
+ GCC_except_table173
+ GCC_except_table322
+ GCC_except_table323
+ GCC_except_table38
+ GCC_except_table42
+ GCC_except_table45
+ GCC_except_table52
+ GCC_except_table54
+ GCC_except_table62
+ GCC_except_table644
+ GCC_except_table68
+ GCC_except_table70
+ GCC_except_table74
+ GCC_except_table77
+ GCC_except_table78
+ GCC_except_table81
+ GCC_except_table84
+ OBJC_IVAR_$_BWCinematicFramingNode._downstreamRequires10BitPixelFormat
+ OBJC_IVAR_$_BWDeferredPipelineParameters._cameraSensorOrientationCompensationDegreesCW
+ OBJC_IVAR_$_BWDeskCamNode._downstreamRequires10BitPixelFormat
+ OBJC_IVAR_$_BWFanOutNode._extendedOutputs
+ OBJC_IVAR_$_BWFanOutNode._extendedOutputsLock
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._aspectRatioForTrueVideoTransition
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._dynamicAspectRatio16x9CumulativeTime
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._dynamicAspectRatio1x1CumulativeTime
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._dynamicAspectRatio3x4CumulativeTime
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._dynamicAspectRatio4x3CumulativeTime
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._dynamicAspectRatio9x16CumulativeTime
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._dynamicAspectRatioAnalyticsStartTime
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._outputAspectRatioSupported
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._stillImageCaptureWithNondisruptiveSwitchingEnabled
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._stillImageCaptureWithNondisruptiveSwitchingInProgress
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._stillImageCaptureWithNondisruptiveSwitchingSkippedFramesCount
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._ultraHighResolutionZeroShutterLagCannotDeferMitigationEnabled
+ OBJC_IVAR_$_BWFrameRateGovernorNode._invalidFrameCount
+ OBJC_IVAR_$_BWGraph._activeLiveExtension
+ OBJC_IVAR_$_BWMovieLevelMetadataForProResRaw._stabilizationInfo
+ OBJC_IVAR_$_BWMultiStreamCameraSourceNode._dynamicAspectRatioFirstBufferReceived
+ OBJC_IVAR_$_BWNodeOutput._sourceEmitSemaphore
+ OBJC_IVAR_$_BWPhotoEncoderControllerConfiguration._clientIsCameraOrDerivative
+ OBJC_IVAR_$_BWSecureMetadataOutputConfigurator._maximumFrameRateByClientID
+ OBJC_IVAR_$_BWSecureMetadataOutputConfigurator._registeredAttachedSessionIDs
+ OBJC_IVAR_$_BWSecureMetadataOutputConfigurator._secondaryClientConfigurationsByClientID
+ OBJC_IVAR_$_BWSmartCropNode._faceDetectionStartTime
+ OBJC_IVAR_$_BWSmartCropNode._multipleFacesDetectedCumulativeTime
+ OBJC_IVAR_$_BWSmartCropNode._numFacesDetected
+ OBJC_IVAR_$_BWSmartCropNode._singleFaceDetectedCumulativeTime
+ OBJC_IVAR_$_BWSmartCropNode._teleNondisruptiveSwitchingZoomFactor
+ OBJC_IVAR_$_BWStillImageAnalyticsPayloadCommon._awbBGain
+ OBJC_IVAR_$_BWStillImageAnalyticsPayloadCommon._awbGGain
+ OBJC_IVAR_$_BWStillImageAnalyticsPayloadCommon._awbRGain
+ OBJC_IVAR_$_BWStillImageAnalyticsPayloadCommon._photometerInfo
+ OBJC_IVAR_$_BWStillImageAnalyticsPayloadCommon._recoveredFromError
+ OBJC_IVAR_$_BWStillImageCaptureMetadata._exifFocalLengthMultiplier
+ OBJC_IVAR_$_BWStillImageCaptureMetadata._processingError
+ OBJC_IVAR_$_BWStillImageCaptureMetadata._proxyProcessingError
+ OBJC_IVAR_$_BWStillImageCoordinatorNode._liveReconfiguring
+ OBJC_IVAR_$_BWStillImageCoordinatorNode._stillImageDispatchGroupEnterCount
+ OBJC_IVAR_$_BWStillImageProcessingSettings._optimizedProcessingWithCropAndDownscaleEnabled
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._cinematicFramingMultipleFacesDetectedTime
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._cinematicFramingSingleFaceDetectedTime
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._dynamicAspectRatio16x9Time
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._dynamicAspectRatio1x1Time
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._dynamicAspectRatio3x4Time
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._dynamicAspectRatio4x3Time
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._dynamicAspectRatio9x16Time
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._dynamicAspectRatioSupported
+ OBJC_IVAR_$_BWStreamingSessionAnalyticsPayload._smartCropSupported
+ OBJC_IVAR_$_BWSynchronizerNode._maxFramesToDropWhileTimeSyncClockStarts
+ OBJC_IVAR_$_BWSynchronizerNode._timeSyncMSGClockConversionFailureCount
+ OBJC_IVAR_$_BWTemporalFilterNode._lowLightBandingMitigationEnabled
+ OBJC_IVAR_$_BWVISNode._faceStabilizationSigmaModulationExponent
+ OBJC_IVAR_$_BWVISNode._faceStabilizationSigmaModulationSmoothTransitionMultiplier
+ OBJC_IVAR_$_BWVISNode._generatedTransformsOutputDimensionsOverride
+ OBJC_IVAR_$_BWVISProcessorControllerConfiguration._faceStabilizationSigmaModulationExponent
+ OBJC_IVAR_$_BWVISProcessorControllerConfiguration._faceStabilizationSigmaModulationSmoothTransitionMultiplier
+ OBJC_IVAR_$_BWVISProcessorControllerConfiguration._generatedTransformsOutputDimensionsOverride
+ OBJC_IVAR_$_BWVideoCompressorNode._cameraInfoForPortType
+ OBJC_IVAR_$_CMCaptureLocalSessionController._activeMetadataCameraFaceTrackingAttributes
+ OBJC_IVAR_$_CMCaptureLocalSessionController._activeMetadataCameraMetadataIdentifiers
+ OBJC_IVAR_$_CMCaptureLocalSessionController._metadataCameraCaptureSession
+ OBJC_IVAR_$_CMCaptureLocalSessionController._metadataCameraCaptureSessionConfig
+ OBJC_IVAR_$_CMCaptureLocalSessionController._metadataCameraCaptureSessionRunning
+ OBJC_IVAR_$_CMCaptureLocalSessionController._metadataCameraCaptureSource
+ OBJC_IVAR_$_CMCaptureLocalSessionController._metadataCameraCaptureSourceAttributes
+ OBJC_IVAR_$_CMCaptureLocalSessionController._metadataCameraSinkIDActive
+ OBJC_IVAR_$_CMCaptureLocalSessionController._metadataDeviceFormat
+ OBJC_IVAR_$_CMCaptureLocalSessionOutputStream._faceTrackingAttributes
+ OBJC_IVAR_$_CMCaptureLocalSessionVideoConfiguration._temporalFilterLowLightBandingMitigationEnabled
+ OBJC_IVAR_$_FigCaptureCMIOExtensionStream._faceTrackingAttributes
+ OBJC_IVAR_$_FigCaptureCMIOExtensionStream._figCaptureFaceTrackingAttributeProperties
+ OBJC_IVAR_$_FigCaptureCameraSourcePipeline._hostingSupported
+ OBJC_IVAR_$_FigCaptureCameraSourcePipeline._metadataConnectionConfigurationBySessionID
+ OBJC_IVAR_$_FigCaptureCameraSourcePipeline._metadataFanOutNodeByMetadataCategory
+ OBJC_IVAR_$_FigCaptureCameraSourcePipeline._metadataOutputsByCategoryForSessionIDAndSourceDeviceType
+ OBJC_IVAR_$_FigCaptureMovieFileSinkPipelineConfiguration._proResRawCaptureEnabled
+ OBJC_IVAR_$_FigCaptureMovieFileSinkPipelineVISConfiguration._visGeneratedTransformsOutputDimensionsOverride
+ OBJC_IVAR_$_FigCaptureSessionAttachedSessionManager._attachedSessions
+ OBJC_IVAR_$_FigCaptureSessionAttachedSessionManager._changeSeed
+ OBJC_IVAR_$_FigCaptureSessionAttachedSessionManager._currentPrimarySession
+ OBJC_IVAR_$_FigCaptureSessionAttachedSessionManager._currentlyStartingSession
+ OBJC_IVAR_$_FigCaptureSessionAttachedSessionManager._currentlyStartingSessionChangeSeed
+ OBJC_IVAR_$_FigCaptureSessionAttachedSessionManager._detachingSessions
+ OBJC_IVAR_$_FigCaptureSessionAttachedSessionManager._incompatibleSessions
+ OBJC_IVAR_$_FigCaptureSessionAttachedSessionManager._queue
+ OBJC_IVAR_$_FigCaptureSessionAttachedSessionManager._sessionsToStart
+ OBJC_IVAR_$_FigCaptureSessionObservatory._attachedSessionManager
+ OBJC_IVAR_$_FigCaptureSessionPipelines._cameraSourcePipelinesBySessionID
+ OBJC_IVAR_$_FigCaptureSessionPipelines._metadataSinkPipelinesBySessionID
+ OBJC_IVAR_$_FigCaptureSourceCommonSettings._metadataCameraHostingSupported
+ OBJC_IVAR_$_FigCaptureVideoDataSinkConfiguration._temporalFilterLowLightBandingMitigationEnabled
+ OBJC_IVAR_$_FigCaptureVideoDataSinkPipelineConfiguration._temporalFilterLowLightBandingMitigationEnabled
+ OBJC_IVAR_$_FigCaptureVideoDataSinkPipelineConfiguration._visGeneratedTransformsOutputDimensionsOverride
+ _BWAudioLinearPCMBitDepthKey
+ _BWCameraSensorOrientationCompensationDegreesCWForRequestedSettings
+ _BWFigVideoCaptureDeviceZoomRampUpdateNotificationPayloadKeyTargetZoomFactor
+ _BWFigVideoCaptureDeviceZoomRampUpdateNotificationPayloadKeyZoomRampCommandID
+ _BWFigVideoCaptureDeviceZoomRampUpdateNotificationPayloadKeyZoomRampComplete
+ _BWMetadataCategoryToString
+ _BWShallowDepthOfFieldEffectStatusIsEnabled
+ _CMC_CVBufferGetAttachments
+ _CMCaptureLocalSessionSinkID_MetadataCameraMetadataObject
+ _FigCaptureMetadataUtilitiesCreateMovieLevelMetadataWithStabilizationInfo
+ _FigCaptureMetadataUtilitiesGetCameraForSampleBuffer
+ _FigCaptureMetadataUtilitiesLensModelString
+ _FigCaptureMetadataUtilitiesStillImageExifOrientationFromRotationDegreesAndMirrored
+ _FigCaptureNormalizePoint
+ _FigCaptureSessionAttachSession
+ _FigCaptureSessionMotionCompensatedTemporalFilteringEnabled
+ _FigCaptureSessionMotionCompensatedTemporalFilteringStatusForVideoCaptureConnectionConfiguration
+ _FigCaptureSessionStartDetachedSession
+ _FigCaptureSessionStopAttachedSession
+ _FigCaptureSourceFormatKey_VideoStabilizationGeneratedTransformsOutputHeightOverride
+ _FigCaptureSourceFormatKey_VideoStabilizationGeneratedTransformsOutputWidthOverride
+ _FigCaptureSourceSetProperty
+ _FigVideoCaptureSourceActivateAttachedCaptureSource
+ _FigVideoCaptureSourceDeactivateAttachedCaptureSource
+ _OBJC_CLASS_$_FigCaptureCMIOExtensionMetadataStream
+ _OBJC_CLASS_$_FigCaptureSessionAttachedSessionManager
+ _OBJC_CLASS_$_NSNumberFormatter
+ _OBJC_METACLASS_$_FigCaptureCMIOExtensionMetadataStream
+ _OBJC_METACLASS_$_FigCaptureSessionAttachedSessionManager
+ _OUTLINED_FUNCTION_369
+ _OUTLINED_FUNCTION_370
+ _OUTLINED_FUNCTION_371
+ _PromotedConst.244
+ _PromotedConst.245
+ _SecCodeCheckValidity
+ _SecCodeCopyGuestWithAttributes
+ _SecCodeCopySigningInformation
+ _SecCopyErrorMessageString
+ __107-[BWFigCaptureSession stillImageCoordinator:didCancelMomentCaptureForSettingsID:streamingDisruptionEndPTS:]_block_invoke.102
+ __107-[BWFigCaptureSession stillImageCoordinator:didCancelMomentCaptureForSettingsID:streamingDisruptionEndPTS:]_block_invoke.108
+ __40-[BWPhotoEncoderController _processSbuf]_block_invoke.254
+ __40-[BWPhotoEncoderController _processSbuf]_block_invoke.262
+ __40-[BWPhotoEncoderController _processSbuf]_block_invoke.264
+ __40-[BWPhotoEncoderController _processSbuf]_block_invoke.280
+ __40-[BWPhotoEncoderController _processSbuf]_block_invoke.307
+ __40-[BWPhotoEncoderController _processSbuf]_block_invoke.308
+ __49-[BWGraph _prepareNodesWithConfigurationChanges:]_block_invoke.150
+ __49-[BWGraph _prepareNodesWithConfigurationChanges:]_block_invoke_2.151
+ __56-[BWStillImageCoordinatorNode handleNodeError:forInput:]_block_invoke.110
+ __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.101
+ __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.104
+ __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.99
+ __59-[FigCaptureClientApplicationStateMonitor _initWithClient:]_block_invoke.282
+ __65-[BWStillImageCoordinatorNode shouldGraphLiveReconfigurationWait]_block_invoke.cold.1
+ __65-[FigCaptureSessionAttachedSessionManager sessionDidReconfigure:]_block_invoke.cold.1
+ __73-[BWStillImageCoordinatorNode didReachEndOfDataForConfigurationID:input:]_block_invoke.66
+ __87-[BWStillImageCoordinatorNode configurationWithID:updatedFormat:didBecomeLiveForInput:]_block_invoke.62
+ __OBJC_$_CLASS_METHODS_FigCaptureSessionAttachedSessionManager
+ __OBJC_$_INSTANCE_METHODS_FigCaptureCMIOExtensionMetadataStream
+ __OBJC_$_INSTANCE_METHODS_FigCaptureSessionAttachedSessionManager
+ __OBJC_$_INSTANCE_VARIABLES_FigCaptureSessionAttachedSessionManager
+ __OBJC_$_PROP_LIST_BWNodeBackPressureSemaphoreProvider
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_BWNodeBackPressureSemaphoreProvider
+ __OBJC_$_PROTOCOL_METHOD_TYPES_BWNodeBackPressureSemaphoreProvider
+ __OBJC_$_PROTOCOL_REFS_BWNodeBackPressureSemaphoreProvider
+ __OBJC_CLASS_PROTOCOLS_$_BWPreviewStitcherNode
+ __OBJC_CLASS_RO_$_FigCaptureCMIOExtensionMetadataStream
+ __OBJC_CLASS_RO_$_FigCaptureSessionAttachedSessionManager
+ __OBJC_LABEL_PROTOCOL_$_BWNodeBackPressureSemaphoreProvider
+ __OBJC_METACLASS_RO_$_FigCaptureCMIOExtensionMetadataStream
+ __OBJC_METACLASS_RO_$_FigCaptureSessionAttachedSessionManager
+ __OBJC_PROTOCOL_$_BWNodeBackPressureSemaphoreProvider
+ ___121-[FigCaptureSessionAttachedSessionManager sessionDidStartRunning:sessionContainsVideoSource:sessionContainsCameraSource:]_block_invoke
+ ___132-[FigCaptureSessionAttachedSessionManager sessionDidStopRunning:captureDeviceStolen:sessionIsEligibleToAttach:clientStartedSession:]_block_invoke
+ ___198-[BWVideoCompressorNode initWithCompressionSettings:overCaptureEnabled:stereoVideoCompressionEnabled:maxVideoFrameRate:delayedCompressorCleanupEnabled:maxLossyCompressionLevel:cameraInfoByPortType:]_block_invoke
+ ___45-[BWSmartCropNode _updateDetectedFacesArray:]_block_invoke
+ ___62-[FigCaptureSessionAttachedSessionManager sessionInvalidated:]_block_invoke
+ ___65-[FigCaptureSessionAttachedSessionManager sessionDidReconfigure:]_block_invoke
+ ___66-[FigCaptureSessionAttachedSessionManager attachToRunningSession:]_block_invoke
+ ___77-[CMCaptureLocalSessionController _stopSessionForVideoCameraStream:outError:]_block_invoke
+ ___78-[CMCaptureLocalSessionController _startSessionForVideoCameraStream:outError:]_block_invoke
+ ___80-[CMCaptureLocalSessionController _stopSessionForMetadataCameraStream:outError:]_block_invoke
+ ___81-[CMCaptureLocalSessionController _startSessionForMetadataCameraStream:outError:]_block_invoke
+ ___85-[CMCaptureLocalSessionController _updateSessionConfigurationForMetadataCameraStream]_block_invoke
+ ___FigCaptureMetadataUtilitiesLensModelString_block_invoke
+ ___FigCaptureSessionAttachSession_block_invoke
+ ___FigCaptureSessionStartDetachedSession_block_invoke
+ ___FigCaptureSessionStopAttachedSession_block_invoke
+ ___block_descriptor_32_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_33_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_40_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_40_e8_32o_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_40_e8_32r_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_42_e8_32w_e5_v8?0l
+ ___block_descriptor_48_e8_32o40r_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_48_e8_32r40r_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_48_e8_32r_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_50_e37_v32?0"BWFormat"8"BWNodeInput"16q24l
+ ___block_descriptor_50_e8_32o_e5_v8?0l
+ ___block_descriptor_56_e8_32o40r48r_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_56_e8_32o40r_e198_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB^{OpaqueFigCaptureSource}}8l
+ ___block_descriptor_56_e8_32r_e5_v8?0l
+ ___captureSession_commitInflightConfiguration_block_invoke
+ ___captureSession_detachFromHostSession_block_invoke
+ ___captureSession_suspendTrueVideoVISProcessing_block_invoke
+ ___captureSourceRegisterWithHostSource_block_invoke
+ ___captureSourceUnregisterWithHostSource_block_invoke
+ __block_literal_global.1042
+ __block_literal_global.1121
+ __block_literal_global.1141
+ __block_literal_global.1144
+ __block_literal_global.1152
+ __block_literal_global.1163
+ __block_literal_global.1175
+ __block_literal_global.1181
+ __block_literal_global.1207
+ __block_literal_global.1209
+ __block_literal_global.147
+ __block_literal_global.153
+ __block_literal_global.1550
+ __block_literal_global.156
+ __block_literal_global.189
+ __block_literal_global.217
+ __block_literal_global.218
+ __block_literal_global.219
+ __block_literal_global.221
+ __block_literal_global.223
+ __block_literal_global.225
+ __block_literal_global.227
+ __block_literal_global.229
+ __block_literal_global.231
+ __block_literal_global.233
+ __block_literal_global.249
+ __block_literal_global.272
+ __block_literal_global.563
+ __block_literal_global.593
+ __block_literal_global.596
+ __block_literal_global.601
+ __block_literal_global.61
+ __block_literal_global.619
+ __block_literal_global.664
+ __block_literal_global.71
+ __block_literal_global.827
+ __block_literal_global.873
+ __captureSession_IrisStillImageSinkCancelMomentCapture_block_invoke.1253
+ __captureSession_IrisStillImageSinkCommitMomentCaptureToMovieRecording_block_invoke.1249
+ __captureSession_IrisStillImageSinkCommitMomentCaptureToStillImageCapture_block_invoke.1243
+ __captureSession_SetSectionProperty_block_invoke.1172
+ __captureSession_SetSectionProperty_block_invoke.1179
+ __captureSession_commitInflightConfiguration_block_invoke.724
+ __captureSession_commitInflightConfiguration_block_invoke.cold.1
+ __captureSession_commitInflightConfiguration_block_invoke.cold.2
+ __captureSession_commitInflightConfiguration_block_invoke.cold.3
+ __captureSession_detachFromHostSession_block_invoke.cold.1
+ __captureSession_startMonitoringForFigAssetWriterWritingVideoNotificationIfNecessary_block_invoke.1089
+ __captureSession_startMonitoringForFigAssetWriterWritingVideoNotificationIfNecessary_block_invoke.1093
+ __captureSession_updateGraphConfiguration_block_invoke.748
+ __captureSession_updateRunningCondition_block_invoke.700
+ __captureSource_handleDeviceNotification_block_invoke.115
+ __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1047
+ __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1047.cold.1
+ __multiStreamCameraSourceNode_outputSampleBuffer_block_invoke.1540
+ __multiStreamCameraSourceNode_outputSampleBuffer_block_invoke.1548
+ _captureSession_clientIsVisualIntelligenceCamera
+ _captureSession_resumeTrueVideoVISProcessingForSemaphore
+ _captureSession_suspendTrueVideoVISProcessing
+ _captureSource_handleHostCaptureSourceNotification
+ _cs_notificationPayloadForAttachingSession
+ _gBWFrameRateGovernorNodeTrace
+ _gFigCaptureSessionAttachedSessionManagerTrace
+ _kBWNodeSampleBufferAttachmentKey_VideoStabilizationGeneratedTransformsOutputDimensionsOverride
+ _kBWNodeSampleBufferAttachmentKey_VideoStabilizationMethod
+ _kFigAppleMakerNote_PhotometerInfoKey_OcclusionConfidence
+ _kFigCaptureSampleBufferAttachmentKey_ExtendedInputCropRectWithinPrimaryCaptureRect
+ _kFigCaptureSampleBufferMetadata_RequiredToExtendInputCropRect
+ _kFigCaptureSessionDidStopRunningNotificationPayloadKey_ClientStartedSession
+ _kFigCaptureSessionDidStopRunningNotificationPayloadKey_EligibleToAttach
+ _kFigCaptureSourceAttributeKey_MetadataCameraAttachingSupported
+ _kFigCaptureSourceAttributeKey_MetadataCameraHostingSupported
+ _kFigCaptureSourcePropertySetByAttachedSourceKey_AttachedSessionID
+ _kFigCaptureSourcePropertySetByAttachedSourceKey_PropertyKey
+ _kFigCaptureSourcePropertySetByAttachedSourceKey_PropertyValue
+ _kFigCaptureSourceProperty_PropertySetByAttachedSource
+ _kFigCaptureSourceProperty_SecondaryClientTargetFrameRate
+ _kFigCaptureStreamMetadata_ProResRawSensorRawValidBufferRect
+ _kFigCaptureStreamMetadata_SensorAccess
+ _kFigCaptureStreamPhotometerInfoKey_ExternalLuxLevel
+ _kFigCaptureStreamPhotometerInfoKey_IRRatio
+ _kFigCaptureStreamPhotometerInfoKey_OcclusionConfidence
+ _kFigQuickTimeMetadataKey_VISMode
+ _kFigVideoStabilizationSampleBufferAttachmentKey_GPUTransformsParameters
+ _kSecCodeInfoEntitlementsDict
+ _kSecGuestAttributePid
+ _nc_handleEmitSemaphoreTrackedDroppedMessage
+ _objc_msgSend$_addMetadataAttachmentsForEncodingScheme:sampleBuffer:requestedSettings:captureType:parentImageHandle:exifExtraRotationDegrees:
+ _objc_msgSend$_addOrientationOptionsToDictionary:encodingScheme:metadata:allowSensorOrientationRotation:
+ _objc_msgSend$_addOrientationOptionsToDictionary:encodingScheme:orientation:allowSensorOrientationRotation:
+ _objc_msgSend$_copyMetadataOnlySampleBufferFromSampleBuffer:
+ _objc_msgSend$_determineMetadataCameraConfiguration
+ _objc_msgSend$_encodePhotoForEncodingScheme:pixelBuffer:imageDimensions:processingFlags:metadata:thumbnailOptions:requestedStillImageCaptureSettings:resolvedStillImageCaptureSettings:cropRect:usePixelsOutsideCrop:allowSensorOrientationRotation:mainImageHandleInOut:
+ _objc_msgSend$_newMetadataAttachmentsForEncodingScheme:sampleBuffer:requestedSettings:captureType:exifExtraRotationDegrees:
+ _objc_msgSend$_newMetadataCameraFigCaptureSessionConfiguration
+ _objc_msgSend$_optionsForEncodingScheme:pixelBuffer:imageDimensions:processingFlags:metadata:thumbnailOptions:requestedStillImageCaptureSettings:resolvedStillImageCaptureSettings:cropRect:usePixelsOutsideCrop:allowSensorOrientationRotation:containerOptionsOut:encodingOptionsOut:
+ _objc_msgSend$_processFaceDetectionTimeAnalytics:
+ _objc_msgSend$_resolveMetadataCameraFigCaptureSessionConfigurationValuesFromLocalSessionConfigurationValues
+ _objc_msgSend$_startFaceDetectionTimeAnalytics
+ _objc_msgSend$_startSessionForMetadataCameraStream:outError:
+ _objc_msgSend$_startSessionForVideoCameraStream:outError:
+ _objc_msgSend$_stopFigCaptureSessionAndRestoreDefaultValues:
+ _objc_msgSend$_stopSessionForMetadataCameraStream:outError:
+ _objc_msgSend$_stopSessionForVideoCameraStream:outError:
+ _objc_msgSend$_updateDetectedFacesArray:
+ _objc_msgSend$_updateFaceDetectionTimeAnalytics
+ _objc_msgSend$_updateSessionConfigurationForMetadataCameraStream
+ _objc_msgSend$activateExtendedOutput:
+ _objc_msgSend$activateSecureMetadataOutputConfiguration:forAttachedSesssion:
+ _objc_msgSend$addCameraSourcePipeline:sessionID:
+ _objc_msgSend$addExtendedInput
+ _objc_msgSend$addExtendedOutput
+ _objc_msgSend$addMetadataSinkPipeline:sessionID:
+ _objc_msgSend$addNode:
+ _objc_msgSend$attachSessionToHostSession:
+ _objc_msgSend$cameraSourcePipelineCompatibleWithCameraConfiguration:
+ _objc_msgSend$cameraSourcePipelineWithSessionID:
+ _objc_msgSend$cancelLiveExtension:
+ _objc_msgSend$captureSessionInvalidated:
+ _objc_msgSend$coalescedSecureMetadataOutputConfiguration
+ _objc_msgSend$commitLiveExtension:withError:
+ _objc_msgSend$committed
+ _objc_msgSend$createAndBeginLiveExtension
+ _objc_msgSend$deactivateSecureMetadataForAttachedSession:
+ _objc_msgSend$eligibleToAttachToExistingCaptureSession
+ _objc_msgSend$faceStabilizationSigmaModulationExponent
+ _objc_msgSend$faceStabilizationSigmaModulationSmoothTransitionMultiplier
+ _objc_msgSend$faceTrackingAttributes
+ _objc_msgSend$generatedTransformsOutputDimensionsOverride
+ _objc_msgSend$initWithCompressionSettings:overCaptureEnabled:stereoVideoCompressionEnabled:maxVideoFrameRate:delayedCompressorCleanupEnabled:maxLossyCompressionLevel:cameraInfoByPortType:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithOutputDimensions:cameraInfoByPortType:horizontalSensorBinningFactor:verticalSensorBinningFactor:deviceOrientationCorrectionEnabled:stillImageCaptureEnabled:objectMetadataIdentifiers:maxLossyCompressionLevel:portTypes:cinematicFramingControls:cameraHasDistortionCoefficients:cameraHasCalibrationValidMaxRadius:centerStageMetadataDeliveryEnabled:pipelineType:downStreamRequires10BitPixelFormat:
+ _objc_msgSend$initWithOutputDimensions:cameraInfoByPortType:horizontalSensorBinningFactor:verticalSensorBinningFactor:stillImageCaptureEnabled:objectMetadataIdentifiers:maxLossyCompressionLevel:portType:overheadCameraMode:captureDevice:downStreamRequires10BitPixelFormat:
+ _objc_msgSend$legacySensorOrientationRotationDegreesForCapture
+ _objc_msgSend$liveReconfigureForOutputAspectRatioCompleted:forConfigurationID:
+ _objc_msgSend$metadataCameraHostingSupported
+ _objc_msgSend$metadataCameraSourceAttributes
+ _objc_msgSend$metadataSinkPipelineWithSessionID:
+ _objc_msgSend$multipleFacesDetectedCumulativeTime
+ _objc_msgSend$needsRollingShutterCorrection
+ _objc_msgSend$nodesUnsupportedForLiveReconfiguration
+ _objc_msgSend$optimizedProcessingWithCropAndDownscaleEnabled
+ _objc_msgSend$orientationMetadataExplicitlySet
+ _objc_msgSend$prepareLiveExtensionToBecomeLive:
+ _objc_msgSend$processingError
+ _objc_msgSend$proxyProcessingError
+ _objc_msgSend$registerAttachedSessionID:
+ _objc_msgSend$registerEmitSampleBufferSemaphoreFromNode:toNode:
+ _objc_msgSend$removeAllNodes
+ _objc_msgSend$removeCameraSourcePipelineWithSessionID:
+ _objc_msgSend$removeExtendedOutput:
+ _objc_msgSend$removeInput:
+ _objc_msgSend$removeMetadataSinkPipelineWithSessionID:
+ _objc_msgSend$removeOutput:
+ _objc_msgSend$resetAllConfigurations
+ _objc_msgSend$sampleBufferReceiver
+ _objc_msgSend$setAspectRatioForTrueVideoTransition:
+ _objc_msgSend$setAwbBGain:
+ _objc_msgSend$setAwbGGain:
+ _objc_msgSend$setAwbRGain:
+ _objc_msgSend$setCameraSensorOrientationCompensationDegreesCW:
+ _objc_msgSend$setCinematicFramingMultipleFacesDetectedTime:
+ _objc_msgSend$setCinematicFramingSingleFaceDetectedTime:
+ _objc_msgSend$setCommitted:
+ _objc_msgSend$setConfiguration:forAttachedSessionID:
+ _objc_msgSend$setDynamicAspectRatio16x9Time:
+ _objc_msgSend$setDynamicAspectRatio1x1Time:
+ _objc_msgSend$setDynamicAspectRatio3x4Time:
+ _objc_msgSend$setDynamicAspectRatio4x3Time:
+ _objc_msgSend$setDynamicAspectRatio9x16Time:
+ _objc_msgSend$setDynamicAspectRatioSupported:
+ _objc_msgSend$setExifFocalLengthMultiplier:
+ _objc_msgSend$setFaceStabilizationSigmaModulationExponent:
+ _objc_msgSend$setFaceStabilizationSigmaModulationSmoothTransitionMultiplier:
+ _objc_msgSend$setFaceTrackingAttributes:
+ _objc_msgSend$setGeneratedTransformsOutputDimensionsOverride:
+ _objc_msgSend$setMaximumFractionDigits:
+ _objc_msgSend$setMaximumFrameRate:attachedSessionID:
+ _objc_msgSend$setMaximumFrameRate:forAttachedSessionID:
+ _objc_msgSend$setMinimumFractionDigits:
+ _objc_msgSend$setOptimizedProcessingWithCropAndDownscaleEnabled:
+ _objc_msgSend$setOutputAspectRatioSupported:
+ _objc_msgSend$setPhotometerInfo:
+ _objc_msgSend$setRecoveredFromError:
+ _objc_msgSend$setRollingShutterCompensationEnabled:
+ _objc_msgSend$setSourceEmitSemaphore:
+ _objc_msgSend$setStabilizationSmoothingDisabled:
+ _objc_msgSend$setTemporalFilterLowLightBandingMitigationEnabled:
+ _objc_msgSend$singleFaceDetectedCumulativeTime
+ _objc_msgSend$softISPCropDimensionsForOptimizedLearnedFusionForSuperwide
+ _objc_msgSend$sourceEmitSemaphore
+ _objc_msgSend$startSessionForStream:outError:
+ _objc_msgSend$stopSessionForStream:outError:
+ _objc_msgSend$supportsAttachingSessionConfiguration:
+ _objc_msgSend$temporalFilterLowLightBandingMitigationEnabled
+ _objc_msgSend$unregisterAttachedSessionID:
+ _objc_msgSend$updateMetadataIdentifiers:rectOfInterest:emitsEmptyObjectDetectionMetadata:
+ _objc_msgSend$uppercaseString
+ _objc_msgSend$videoStabilizationGeneratedTransformsOutputHeightOverride
+ _objc_msgSend$videoStabilizationGeneratedTransformsOutputWidthOverride
+ _psn_attachCropRectToSampleBuffer
+ _sfsn_isSlaveFrameProcessingEnabledForMaster
+ captureSession_SetSectionProperty.onceToken.1173
+ captureSource_setPropertyInternal.cold.60
+ captureSource_setPropertyInternal.cold.61
+ multiStreamCameraSourceNode_outputSampleBuffer.onceToken
+ multiStreamCameraSourceNode_outputSampleBuffer.sCurrentProcessIsCameracaptured
- -[BWCinematicFramingNode initWithOutputDimensions:cameraInfoByPortType:horizontalSensorBinningFactor:verticalSensorBinningFactor:deviceOrientationCorrectionEnabled:stillImageCaptureEnabled:objectMetadataIdentifiers:maxLossyCompressionLevel:portTypes:cinematicFramingControls:cameraHasDistortionCoefficients:cameraHasCalibrationValidMaxRadius:centerStageMetadataDeliveryEnabled:pipelineType:]
- -[BWDeferredBufferIntermediate _createCVPixelBufferFromAttributes:pixelBuffer:]
- -[BWDeskCamNode initWithOutputDimensions:cameraInfoByPortType:horizontalSensorBinningFactor:verticalSensorBinningFactor:stillImageCaptureEnabled:objectMetadataIdentifiers:maxLossyCompressionLevel:portType:overheadCameraMode:captureDevice:]
- -[BWFigVideoCaptureDevice liveReconfigureForOutputAspectRatioCompleted:]
- -[BWFigVideoCaptureDevice liveReconfigureForOutputAspectRatioStarted:forConfigurationID:]
- -[BWFigVideoCaptureStream updateStreamingMonitor]
- -[BWMultiStreamCameraSourceNode _addMetadataUsedByVideoEncoderToPixelBufferForSampleBuffer:nodeOutput:cameraInfo:]
- -[BWPhotoEncoderController _addMetadataAttachmentsForEncodingScheme:sampleBuffer:requestedSettings:captureType:parentImageHandle:]
- -[BWPhotoEncoderController _addOrientationOptionsToDictionary:encodingScheme:metadata:]
- -[BWPhotoEncoderController _addOrientationOptionsToDictionary:encodingScheme:orientation:]
- -[BWPhotoEncoderController _encodePhotoForEncodingScheme:pixelBuffer:imageDimensions:processingFlags:metadata:thumbnailOptions:requestedStillImageCaptureSettings:resolvedStillImageCaptureSettings:cropRect:usePixelsOutsideCrop:mainImageHandleInOut:]
- -[BWPhotoEncoderController _newMetadataAttachmentsForEncodingScheme:sampleBuffer:requestedSettings:captureType:]
- -[BWPhotoEncoderController _optionsForEncodingScheme:pixelBuffer:imageDimensions:processingFlags:metadata:thumbnailOptions:requestedStillImageCaptureSettings:resolvedStillImageCaptureSettings:cropRect:usePixelsOutsideCrop:containerOptionsOut:encodingOptionsOut:]
- -[BWPreviewStitcherNode _getInputRect:outputRect:inputShiftAppliedInOutputRect:toTransferPixelBuffer:rect:intoPixelBufferDimensions:rect:withInputShift:shiftOutsideBoundingRectAllowed:scale:forFinalOutput:]
- -[BWStillImageCaptureMetadata exifFocalLengthMultiplierByPortType]
- -[BWStillImageCaptureMetadata setExifFocalLengthMultiplierByPortType:]
- -[BWTemporalFilterNode initWithMaxLossyCompression:filterSessionConfiguration:]
- -[BWVISNode _tranformPointsInMetadata:pts:]
- -[BWVISNode _tranformRectanglesInMetadata:pts:]
- -[BWVideoCompressorNode initWithCompressionSettings:overCaptureEnabled:stereoVideoCompressionEnabled:maxVideoFrameRate:delayedCompressorCleanupEnabled:maxLossyCompressionLevel:]
- -[CMCaptureLocalSessionController _startSessionForVideoCameraStream:]
- -[CMCaptureLocalSessionController _stopSessionForVideoCameraStream:]
- -[CMCaptureLocalSessionController startSessionForStream:]
- -[CMCaptureLocalSessionController stopSessionForStream:]
- -[FigCaptureCMIOExtensionStream _stopFigCaptureSessionAndRestoreDefaultValues]
- -[FigCaptureSourceVideoFormat isLowLatencyStabilizationSupported]
- -[FigCaptureVISPipeline _buildVISPipelineWithUpstreamOutput:graph:parentPipeline:videoCaptureConnectionConfiguration:pipelineStage:sdofPipelineStage:videoStabilizationType:motionAttachmentsSource:fillExtendedRowsOfOutputBuffer:overCaptureEnabled:stereoMode:videoStabilizationOverscanOverride:videoStabilizationStrength:motionMetadataPreloadingEnabled:visExecutionMode:pipelineTraceID:captureDevice:outputDimensions:P3ToBT2020ConversionEnabled:stabilizeDepthAttachments:outputDepthDimensions:maxLossyCompressionLevel:videoSTFEnabled:videoGreenGhostMitigationEnabled:lightSourceMaskAndKeypointDescriptorDataEnabled:videoGreenGhostOfflineMetadataEnabled:videoGreenGhostOfflineLightSourceMaskEnabled:personSegmentationRenderingEnabled:smartStyleRenderingEnabled:smartStyleReversibilityEnabled:lowResImageUsedByVideoEncoderEnabled:portTypesWithGeometricDistortionCorrectionInVISEnabled:visProcessingSemaphore:]
- -[FigCaptureVISPipeline _newVISNodeWithUpstreamOutput:graph:parentPipeline:videoCaptureConnectionConfiguration:videoStabilizationType:motionAttachmentsSource:fillExtendedRowsOfOutputBuffer:overCaptureEnabled:stereoMode:videoStabilizationOverscanOverride:videoStabilizationStrength:motionMetadataPreloadingEnabled:visExecutionMode:pipelineTraceID:pipelineStage:captureDevice:outputDimensions:irisVISCleanOutputRectOut:P3ToBT2020ConversionEnabled:stabilizeDepthAttachments:outputDepthDimensions:maxLossyCompressionLevel:videoSTFEnabled:videoGreenGhostMitigationEnabled:lightSourceMaskAndKeypointDescriptorDataEnabled:videoGreenGhostOfflineMetadataEnabled:videoGreenGhostOfflineLightSourceMaskEnabled:personSegmentationRenderingEnabled:smartStyleRenderingEnabled:smartStyleReversibilityEnabled:lowResImageUsedByVideoEncoderEnabled:portTypesWithGeometricDistortionCorrectionInVISEnabled:visProcessingSemaphore:]
- -[FigCaptureVISPipeline initWithUpstreamOutput:graph:name:parentPipeline:videoCaptureConnectionConfiguration:pipelineStage:sdofPipelineStage:videoStabilizationType:motionAttachmentsSource:fillExtendedRowsOfOutputBuffer:overCaptureEnabled:stereoMode:videoStabilizationOverscanOverride:videoStabilizationStrength:motionMetadataPreloadingEnabled:visExecutionMode:pipelineTraceID:captureDevice:outputDimensions:P3ToBT2020ConversionEnabled:stabilizeDepthAttachments:outputDepthDimensions:maxLossyCompressionLevel:videoSTFEnabled:videoGreenGhostMitigationEnabled:lightSourceMaskAndKeypointDescriptorDataEnabled:videoGreenGhostOfflineMetadataEnabled:videoGreenGhostOfflineLightSourceMaskEnabled:personSegmentationRenderingEnabled:smartStyleRenderingEnabled:smartStyleReversibilityEnabled:lowResImageUsedByVideoEncoderEnabled:portTypesWithGeometricDistortionCorrectionInVISEnabled:visProcessingSemaphore:]
- -[FigCaptureVideoDataSinkPipelineConfiguration setSmartStyleRenderingEnabled:]
- GCC_except_table264
- GCC_except_table28
- GCC_except_table307
- GCC_except_table308
- GCC_except_table36
- GCC_except_table37
- GCC_except_table39
- GCC_except_table46
- GCC_except_table50
- GCC_except_table60
- GCC_except_table64
- GCC_except_table643
- GCC_except_table65
- GCC_except_table66
- GCC_except_table76
- GCC_except_table79
- GCC_except_table80
- OBJC_IVAR_$_BWFigVideoCaptureDevice._configurationIDByOutputAspectRatioRequestID
- OBJC_IVAR_$_BWFigVideoCaptureDevice._nextOutputAspectRatioRequestIDToRemove
- OBJC_IVAR_$_BWFigVideoCaptureDevice._outputAspectRatioRequestIDByConfigurationID
- OBJC_IVAR_$_BWFigVideoCaptureDevice._stillImageCaptureWithQSubSwitchingEnabled
- OBJC_IVAR_$_BWFigVideoCaptureDevice._stillImageCaptureWithQSubSwitchingInProgress
- OBJC_IVAR_$_BWFigVideoCaptureDevice._stillImageCaptureWithQSubSwitchingSkippedFramesCount
- OBJC_IVAR_$_BWMetadataSynchronizerNode._numEODMessagesReceived
- OBJC_IVAR_$_BWStillImageCaptureMetadata._exifFocalLengthMultiplierByPortType
- _CFLocaleCopyCurrent
- _CMPhotoScaleAndRotateSessionTransformImage
- _PromotedConst.232
- _PromotedConst.233
- __107-[BWFigCaptureSession stillImageCoordinator:didCancelMomentCaptureForSettingsID:streamingDisruptionEndPTS:]_block_invoke.80
- __107-[BWFigCaptureSession stillImageCoordinator:didCancelMomentCaptureForSettingsID:streamingDisruptionEndPTS:]_block_invoke.86
- __40-[BWPhotoEncoderController _processSbuf]_block_invoke.249
- __40-[BWPhotoEncoderController _processSbuf]_block_invoke.257
- __40-[BWPhotoEncoderController _processSbuf]_block_invoke.259
- __40-[BWPhotoEncoderController _processSbuf]_block_invoke.275
- __40-[BWPhotoEncoderController _processSbuf]_block_invoke.302
- __40-[BWPhotoEncoderController _processSbuf]_block_invoke.303
- __49-[BWGraph _prepareNodesWithConfigurationChanges:]_block_invoke.135
- __49-[BWGraph _prepareNodesWithConfigurationChanges:]_block_invoke_2.136
- __56-[BWStillImageCoordinatorNode handleNodeError:forInput:]_block_invoke.95
- __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.84
- __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.86
- __59-[BWStillImageCoordinatorNode renderSampleBuffer:forInput:]_block_invoke.89
- __59-[FigCaptureClientApplicationStateMonitor _initWithClient:]_block_invoke.279
- __73-[BWStillImageCoordinatorNode didReachEndOfDataForConfigurationID:input:]_block_invoke.63
- __87-[BWStillImageCoordinatorNode configurationWithID:updatedFormat:didBecomeLiveForInput:]_block_invoke.59
- ___177-[BWVideoCompressorNode initWithCompressionSettings:overCaptureEnabled:stereoVideoCompressionEnabled:maxVideoFrameRate:delayedCompressorCleanupEnabled:maxLossyCompressionLevel:]_block_invoke
- ___68-[CMCaptureLocalSessionController _stopSessionForVideoCameraStream:]_block_invoke
- ___69-[CMCaptureLocalSessionController _startSessionForVideoCameraStream:]_block_invoke
- ___block_descriptor_32_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- ___block_descriptor_33_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- ___block_descriptor_40_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- ___block_descriptor_40_e8_32o_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- ___block_descriptor_40_e8_32r_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- ___block_descriptor_41_e8_32w_e5_v8?0l
- ___block_descriptor_48_e8_32o40r_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- ___block_descriptor_48_e8_32r40r_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- ___block_descriptor_48_e8_32r_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- ___block_descriptor_49_e37_v32?0"BWFormat"8"BWNodeInput"16q24l
- ___block_descriptor_56_e8_32o40r48r_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- ___block_descriptor_56_e8_32o40r_e171_i16?0^{FigCaptureSourceStorage=qiCC{?=[8I]}^{OpaqueFigSimpleMutex}q^{__CFString}i^{OpaqueFigCaptureSource}fi^{OpaqueFigFlashlight}iB^{OpaqueFigSimpleMutex}BB}8l
- __block_literal_global.1029
- __block_literal_global.1067
- __block_literal_global.1089
- __block_literal_global.1092
- __block_literal_global.1100
- __block_literal_global.1113
- __block_literal_global.1125
- __block_literal_global.1131
- __block_literal_global.1157
- __block_literal_global.1159
- __block_literal_global.132
- __block_literal_global.136
- __block_literal_global.138
- __block_literal_global.191
- __block_literal_global.195
- __block_literal_global.197
- __block_literal_global.199
- __block_literal_global.201
- __block_literal_global.203
- __block_literal_global.205
- __block_literal_global.207
- __block_literal_global.209
- __block_literal_global.246
- __block_literal_global.269
- __block_literal_global.527
- __block_literal_global.565
- __block_literal_global.589
- __block_literal_global.592
- __block_literal_global.60
- __block_literal_global.612
- __block_literal_global.628
- __block_literal_global.821
- __block_literal_global.828
- __captureSession_IrisStillImageSinkCancelMomentCapture_block_invoke.1203
- __captureSession_IrisStillImageSinkCommitMomentCaptureToMovieRecording_block_invoke.1199
- __captureSession_IrisStillImageSinkCommitMomentCaptureToStillImageCapture_block_invoke.1193
- __captureSession_SetSectionProperty_block_invoke.1122
- __captureSession_SetSectionProperty_block_invoke.1129
- __captureSession_startMonitoringForFigAssetWriterWritingVideoNotificationIfNecessary_block_invoke.1032
- __captureSession_startMonitoringForFigAssetWriterWritingVideoNotificationIfNecessary_block_invoke.1036
- __captureSession_updateGraphConfiguration_block_invoke.699
- __captureSession_updateRunningCondition_block_invoke.669
- __captureSource_handleDeviceNotification_block_invoke.113
- __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1034
- __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1034.cold.1
- __multiStreamCameraSourceNode_outputSampleBuffer_block_invoke.1537
- _cs_motionCompensatedTemporalFilteringEnabledForVideoCaptureConnectionConfiguration
- _kBWNodeSampleBufferAttachmentKey_VideoGeometricDistortionCorrectionEnabled
- _kCMPhotoScaleAndRotateOption_SourceExifOrientation
- _objc_msgSend$_addMetadataAttachmentsForEncodingScheme:sampleBuffer:requestedSettings:captureType:parentImageHandle:
- _objc_msgSend$_addOrientationOptionsToDictionary:encodingScheme:metadata:
- _objc_msgSend$_addOrientationOptionsToDictionary:encodingScheme:orientation:
- _objc_msgSend$_encodePhotoForEncodingScheme:pixelBuffer:imageDimensions:processingFlags:metadata:thumbnailOptions:requestedStillImageCaptureSettings:resolvedStillImageCaptureSettings:cropRect:usePixelsOutsideCrop:mainImageHandleInOut:
- _objc_msgSend$_newMetadataAttachmentsForEncodingScheme:sampleBuffer:requestedSettings:captureType:
- _objc_msgSend$_optionsForEncodingScheme:pixelBuffer:imageDimensions:processingFlags:metadata:thumbnailOptions:requestedStillImageCaptureSettings:resolvedStillImageCaptureSettings:cropRect:usePixelsOutsideCrop:containerOptionsOut:encodingOptionsOut:
- _objc_msgSend$_startSessionForVideoCameraStream:
- _objc_msgSend$_stopFigCaptureSessionAndRestoreDefaultValues
- _objc_msgSend$_stopSessionForVideoCameraStream:
- _objc_msgSend$exifFocalLengthMultiplierByPortType
- _objc_msgSend$initWithCompressionSettings:overCaptureEnabled:stereoVideoCompressionEnabled:maxVideoFrameRate:delayedCompressorCleanupEnabled:maxLossyCompressionLevel:
- _objc_msgSend$initWithOutputDimensions:cameraInfoByPortType:horizontalSensorBinningFactor:verticalSensorBinningFactor:deviceOrientationCorrectionEnabled:stillImageCaptureEnabled:objectMetadataIdentifiers:maxLossyCompressionLevel:portTypes:cinematicFramingControls:cameraHasDistortionCoefficients:cameraHasCalibrationValidMaxRadius:centerStageMetadataDeliveryEnabled:pipelineType:
- _objc_msgSend$initWithOutputDimensions:cameraInfoByPortType:horizontalSensorBinningFactor:verticalSensorBinningFactor:stillImageCaptureEnabled:objectMetadataIdentifiers:maxLossyCompressionLevel:portType:overheadCameraMode:captureDevice:
- _objc_msgSend$liveReconfigureForOutputAspectRatioCompleted:
- _objc_msgSend$liveReconfigureForOutputAspectRatioStarted:forConfigurationID:
- _objc_msgSend$setExifFocalLengthMultiplierByPortType:
- _objc_msgSend$startSessionForStream:
- _objc_msgSend$stopSessionForStream:
- _objc_msgSend$updateStreamingMonitor
- _psn_attachNormalisedInputCropRectToSampleBuffer
- _sActiveVideoCaptureSources
- captureSession_SetSectionProperty.onceToken.1123
- captureSession_fileStartRecording.cold.7

```
