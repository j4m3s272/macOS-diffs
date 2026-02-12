## CMCapture

> `/System/Library/PrivateFrameworks/CMCapture.framework/Versions/A/CMCapture`

```diff

-665.61.14.0.0
-  __TEXT.__text: 0x3a0404
+665.81.8.0.0
+  __TEXT.__text: 0x3a2708
   __TEXT.__auth_stubs: 0x3e20
-  __TEXT.__objc_methlist: 0x24684
-  __TEXT.__cstring: 0x57d75
-  __TEXT.__const: 0x142b88
-  __TEXT.__gcc_except_tab: 0x131c
-  __TEXT.__oslogstring: 0x24cbb
+  __TEXT.__objc_methlist: 0x2484c
+  __TEXT.__cstring: 0x583d6
+  __TEXT.__const: 0x142b98
+  __TEXT.__gcc_except_tab: 0x1334
+  __TEXT.__oslogstring: 0x25446
   __TEXT.__dlopen_cstrs: 0x1e4
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0x8cf0
-  __TEXT.__objc_classname: 0x4d2c
-  __TEXT.__objc_methname: 0x80abb
-  __TEXT.__objc_methtype: 0xe9b8
-  __TEXT.__objc_stubs: 0x329a0
-  __DATA_CONST.__got: 0x5c30
-  __DATA_CONST.__const: 0x52c8
-  __DATA_CONST.__objc_classlist: 0x1168
+  __TEXT.__unwind_info: 0x8d50
+  __TEXT.__objc_classname: 0x4d82
+  __TEXT.__objc_methname: 0x80f17
+  __TEXT.__objc_methtype: 0xeb55
+  __TEXT.__objc_stubs: 0x32b00
+  __DATA_CONST.__got: 0x5c38
+  __DATA_CONST.__const: 0x5320
+  __DATA_CONST.__objc_classlist: 0x1178
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x300
+  __DATA_CONST.__objc_protolist: 0x308
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xfc28
+  __DATA_CONST.__objc_selrefs: 0xfcb8
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x1060
-  __DATA_CONST.__objc_arraydata: 0x1428
+  __DATA_CONST.__objc_superrefs: 0x1068
+  __DATA_CONST.__objc_arraydata: 0x1420
   __AUTH_CONST.__auth_got: 0x1f20
   __AUTH_CONST.__auth_ptr: 0x90
-  __AUTH_CONST.__const: 0x4df0
-  __AUTH_CONST.__cfstring: 0x347c0
-  __AUTH_CONST.__objc_const: 0x66c70
+  __AUTH_CONST.__const: 0x4e10
+  __AUTH_CONST.__cfstring: 0x34c60
+  __AUTH_CONST.__objc_const: 0x671b0
   __AUTH_CONST.__objc_intobj: 0x3600
-  __AUTH_CONST.__objc_arrayobj: 0x10b0
+  __AUTH_CONST.__objc_arrayobj: 0x1098
   __AUTH_CONST.__objc_doubleobj: 0x1e0
   __AUTH_CONST.__objc_floatobj: 0x170
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH.__objc_data: 0x1e00
-  __DATA.__objc_ivar: 0x7abc
-  __DATA.__data: 0x25dc
+  __AUTH.__objc_data: 0x1ea0
+  __DATA.__objc_ivar: 0x7b00
+  __DATA.__data: 0x263c
   __DATA.__common: 0xb20
-  __DATA.__bss: 0x1250
+  __DATA.__bss: 0x1260
   __DATA_DIRTY.__objc_data: 0x9010
   __DATA_DIRTY.__data: 0x1060
   __DATA_DIRTY.__common: 0xe0
-  __DATA_DIRTY.__bss: 0x878
+  __DATA_DIRTY.__bss: 0x868
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness
   - /System/Library/PrivateFrameworks/FrontBoardServices.framework/Versions/A/FrontBoardServices
+  - /System/Library/PrivateFrameworks/ModelManagerServices.framework/Versions/A/ModelManagerServices
   - /System/Library/PrivateFrameworks/Quagga.framework/Versions/A/Quagga
   - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E4C3B40E-D6B0-334F-811C-77520851730D
-  Functions: 20286
-  Symbols:   47335
+  UUID: 180C08C8-0268-3A8C-96A5-FAA530386522
+  Functions: 20330
+  Symbols:   47451
   CStrings:  0
 
Symbols:
+ -[BWFigCaptureDeviceVendor _sendDeviceCloseTimerAnalyticsWithReason:deviceState:deviceUsed:]
+ -[BWFigCaptureDeviceVendor _setupDeviceCloseTimerForDevice:reason:]
+ -[BWFigCaptureDeviceVendor isActiveDefaultDeviceAvailableToFlashlight:]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload dealloc]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload deviceUsed]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload eventDictionary]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload eventName]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload idleOpenDuration]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload init]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload reset]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload setDeviceUsed:]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload setIdleOpenDuration:]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload setTimerReason:]
+ -[BWFigCaptureDeviceVendorAnalyticsPayload timerReason]
+ -[BWFigCaptureDeviceVendorDeviceState deviceCloseTimerStartTime]
+ -[BWFigCaptureDeviceVendorDeviceState setDeviceCloseTimerStartTime:]
+ -[BWFigVideoCaptureDevice isFaceFusionMeteringExposureModeSupported]
+ -[BWFigVideoCaptureStream _maxFrameRateForThermalLevel:]
+ -[BWFigVideoCaptureStream _setMaximumFrameRate:]
+ -[BWFigVideoCaptureStream _setMaximumFrameRate:].cold.1
+ -[BWFigVideoCaptureStream _setMinimumFrameRate:]
+ -[BWFigVideoCaptureStream _updateMaxExposureDuration]
+ -[BWFigVideoCaptureStream _updateThermalLimitedMaxFrameRateForThermalLevel:]
+ -[BWFigVideoCaptureStream setActiveVideoLockedFrameRate:activeVideoExternalSyncFrameRate:].cold.1
+ -[BWFigVideoCaptureStream setActiveVideoLockedFrameRate:activeVideoExternalSyncFrameRate:].cold.2
+ -[BWFigVideoCaptureStream setActiveVideoLockedFrameRate:activeVideoExternalSyncFrameRate:].cold.3
+ -[BWMemoryPool _maximizeAvailableSystemMemory]
+ -[BWMemoryPool _releaseModelManagerAssertion]
+ -[FcuSessionObserver anySessionsStarted]
+ -[FcuSessionObserver captureSession:didCapturePhotoWithStatus:thumbnailData:timestamp:]
+ -[FcuSessionObserver captureSessionDidFinishMovieRecording:]
+ -[FcuSessionObserver captureSessionDidReconfigureWhileRunning:]
+ -[FcuSessionObserver captureSessionDidStart:]
+ -[FcuSessionObserver captureSessionDidStartMovieRecording:]
+ -[FcuSessionObserver captureSessionDidStop:]
+ -[FcuSessionObserver captureSessionWillStart:]
+ -[FcuSessionObserver photoThumbnailMaxDimension]
+ -[FcuSessionObserver photoThumbnailQualitySpecified]
+ -[FcuSessionObserver photoThumbnailQuality]
+ -[FcuSessionObserver setAnySessionsStarted:]
+ -[FigCaptureSessionConfiguration _isConnectionConfigurationsArrayEqual:toOtherConnectionConfigurationsArray:]
+ -[FigCaptureSourceStreamsContainer zoomFactorsForDepthWithMaxContinuousZoomForDepthDataDelivery:]
+ GCC_except_table122
+ GCC_except_table136
+ GCC_except_table159
+ GCC_except_table206
+ GCC_except_table208
+ GCC_except_table212
+ GCC_except_table214
+ GCC_except_table216
+ GCC_except_table218
+ GCC_except_table220
+ GCC_except_table224
+ GCC_except_table326
+ GCC_except_table356
+ GCC_except_table380
+ GCC_except_table382
+ GCC_except_table397
+ GCC_except_table645
+ OBJC_IVAR_$_BWFigCaptureDeviceVendorAnalyticsPayload._deviceUsed
+ OBJC_IVAR_$_BWFigCaptureDeviceVendorAnalyticsPayload._idleOpenDuration
+ OBJC_IVAR_$_BWFigCaptureDeviceVendorAnalyticsPayload._timerReason
+ OBJC_IVAR_$_BWFigCaptureDeviceVendorDeviceState._deviceCloseTimerStartTime
+ OBJC_IVAR_$_BWFigCaptureDeviceVendorDeviceState.deviceCloseTimerStartTime
+ OBJC_IVAR_$_BWFigVideoCaptureDevice._faceFusionMeteringExposureModeSupported
+ OBJC_IVAR_$_BWFigVideoCaptureStream._clientSetMaximumFrameRate
+ OBJC_IVAR_$_BWFigVideoCaptureStream._clientSetMinimumFrameRate
+ OBJC_IVAR_$_BWFigVideoCaptureStream._frameRateThrottlingForThermalMitigationEnabled
+ OBJC_IVAR_$_BWFigVideoCaptureStream._thermalLevelHighFrameRateLimit
+ OBJC_IVAR_$_BWFigVideoCaptureStream._thermalLevelMediumFrameRateLimit
+ OBJC_IVAR_$_BWFigVideoCaptureStream._thermalLimitedMaxFrameRate
+ OBJC_IVAR_$_BWFigVideoCaptureStream._thermalMitigationFrameRateLock
+ OBJC_IVAR_$_BWFigVideoCaptureStream._thermalMonitor
+ OBJC_IVAR_$_BWGraph._asyncPrepareActiveNode
+ OBJC_IVAR_$_BWGraph._deferredPrepareState
+ OBJC_IVAR_$_BWMemoryPool._modelManagerAssertion
+ OBJC_IVAR_$_FcuSessionObserver._anySessionsStarted
+ _FigCaptureFrameRateGreaterThan
+ _FigCaptureFrameRateGreaterThanOrEqual
+ _FigCaptureFrameRateLessThan
+ _FigCaptureFrameRateLessThanOrEqual
+ _OBJC_CLASS_$_BWFigCaptureDeviceVendorAnalyticsPayload
+ _OBJC_CLASS_$_FcuSessionObserver
+ _OBJC_CLASS_$_MMAssertion
+ _OBJC_METACLASS_$_BWFigCaptureDeviceVendorAnalyticsPayload
+ _OBJC_METACLASS_$_FcuSessionObserver
+ _OUTLINED_FUNCTION_279
+ __67-[BWFigCaptureDeviceVendor _setupDeviceCloseTimerForDevice:reason:]_block_invoke.303
+ __67-[BWFigCaptureDeviceVendor _setupDeviceCloseTimerForDevice:reason:]_block_invoke.303.cold.1
+ __76-[BWFigCaptureDeviceVendor _createDevice:reason:clientPID:figCaptureDevice:]_block_invoke.343
+ __81-[BWFigCaptureDeviceVendor _handleStreamControlTakenByAnotherClientNotification:]_block_invoke.317
+ __81-[BWFigCaptureDeviceVendor _handleStreamRelinquishedByAnotherClientNotification:]_block_invoke.319
+ __OBJC_$_INSTANCE_METHODS_BWFigCaptureDeviceVendorAnalyticsPayload
+ __OBJC_$_INSTANCE_METHODS_FcuSessionObserver
+ __OBJC_$_INSTANCE_VARIABLES_BWFigCaptureDeviceVendorAnalyticsPayload
+ __OBJC_$_INSTANCE_VARIABLES_FcuSessionObserver
+ __OBJC_$_PROP_LIST_BWFigCaptureDeviceVendorAnalyticsPayload
+ __OBJC_$_PROP_LIST_FcuSessionObserver
+ __OBJC_$_PROP_LIST_FigCaptureSessionObserver
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_FigCaptureSessionObserver
+ __OBJC_$_PROTOCOL_METHOD_TYPES_FigCaptureSessionObserver
+ __OBJC_$_PROTOCOL_REFS_FigCaptureSessionObserver
+ __OBJC_CLASS_PROTOCOLS_$_BWFigCaptureDeviceVendorAnalyticsPayload
+ __OBJC_CLASS_PROTOCOLS_$_FcuSessionObserver
+ __OBJC_CLASS_RO_$_BWFigCaptureDeviceVendorAnalyticsPayload
+ __OBJC_CLASS_RO_$_FcuSessionObserver
+ __OBJC_LABEL_PROTOCOL_$_FigCaptureSessionObserver
+ __OBJC_METACLASS_RO_$_BWFigCaptureDeviceVendorAnalyticsPayload
+ __OBJC_METACLASS_RO_$_FcuSessionObserver
+ __OBJC_PROTOCOL_$_FigCaptureSessionObserver
+ ___183-[BWFigVideoCaptureStream initWithCaptureStream:parentDevice:attributes:sensorIDDictionary:synchronizedStreamsGroup:applicationID:clientAuditToken:tccIdentity:mediaEnvironment:error:]_block_invoke
+ ___45-[BWMemoryPool _releaseModelManagerAssertion]_block_invoke
+ ___46-[BWMemoryPool _maximizeAvailableSystemMemory]_block_invoke
+ ___67-[BWFigCaptureDeviceVendor _setupDeviceCloseTimerForDevice:reason:]_block_invoke
+ ___71-[BWFigCaptureDeviceVendor isActiveDefaultDeviceAvailableToFlashlight:]_block_invoke
+ ___block_descriptor_32_e17_v16?0"NSError"8l
+ ___block_descriptor_68_e8_32o40o48o56o_e5_v8?0l
+ __block_literal_global.1054
+ __block_literal_global.203
+ __block_literal_global.211
+ __block_literal_global.224
+ __block_literal_global.234
+ __block_literal_global.260
+ __block_literal_global.311
+ __block_literal_global.345
+ __block_literal_global.98
+ __cmiofcs_propertyListenerProc_block_invoke.121
+ __cmiofcs_propertyListenerProc_block_invoke.124
+ __cmiofcs_propertyListenerProc_block_invoke.127
+ __cmiofcs_propertyListenerProc_block_invoke.131
+ __cmiofcs_propertyListenerProc_block_invoke_2.128
+ __cmiofcs_propertyListenerProc_block_invoke_2.132
+ __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1059
+ __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1059.cold.1
+ __fcru_openTapToRadarModalFallback_block_invoke.282
+ _gr_offendingNodesArrayToString
+ _kFigCaptureFrameRateThrottlingForThermalMitigationConfigurationKey_HighLevelLimit
+ _kFigCaptureFrameRateThrottlingForThermalMitigationConfigurationKey_MediumLevelLimit
+ _kFigCaptureMotionCompensatedTemporalFilterNoiseReductionConfigurationKey_OutputPoolSize
+ _kFigCaptureSourceAttributeKey_FrameRateThrottlingForThermalMitigationConfiguration
+ _objc_msgSend$acquireWithCompletionHandler:
+ _objc_msgSend$briefName
+ _objc_msgSend$deviceCloseTimerStartTime
+ _objc_msgSend$initWithPolicy:description:
+ _objc_msgSend$invalidateWithCompletionHandler:
+ _objc_msgSend$isActiveDefaultDeviceAvailableToFlashlight:
+ _objc_msgSend$isFaceFusionMeteringExposureModeSupported
+ _objc_msgSend$setAnySessionsStarted:
+ _objc_msgSend$setDeviceCloseTimerStartTime:
+ _objc_msgSend$setDeviceUsed:
+ _objc_msgSend$setIdleOpenDuration:
+ _objc_msgSend$setTimerReason:
+ _sActiveVideoCaptureSources
+ _sSystemPressureMonitor
- -[BWFigCaptureDeviceVendor _setupDeviceCloseTimerForDevice:]
- -[BWFigCaptureDeviceVendor activeDefaultDeviceEquals:]
- -[BWFigVideoCaptureStream setMaximumFrameRate:].cold.1
- -[FigCaptureSourceStreamsContainer zoomFactorsForDepth]
- FigVideoCaptureSourcesDeactivateWithDevices.cold.2
- GCC_except_table120
- GCC_except_table134
- GCC_except_table157
- GCC_except_table200
- GCC_except_table205
- GCC_except_table209
- GCC_except_table211
- GCC_except_table213
- GCC_except_table215
- GCC_except_table217
- GCC_except_table221
- GCC_except_table325
- GCC_except_table355
- GCC_except_table379
- GCC_except_table381
- GCC_except_table396
- GCC_except_table644
- GCC_except_table82
- GCC_except_table87
- OBJC_IVAR_$_BWDeskCamNode._useFusionFaceDetectionMetering
- _OUTLINED_FUNCTION_274
- _OUTLINED_FUNCTION_365
- _OUTLINED_FUNCTION_366
- _OUTLINED_FUNCTION_367
- _OUTLINED_FUNCTION_368
- _OUTLINED_FUNCTION_369
- _OUTLINED_FUNCTION_370
- _OUTLINED_FUNCTION_371
- __49-[BWGraph _prepareNodesWithConfigurationChanges:]_block_invoke_4.cold.2
- __60-[BWFigCaptureDeviceVendor _setupDeviceCloseTimerForDevice:]_block_invoke.295
- __76-[BWFigCaptureDeviceVendor _createDevice:reason:clientPID:figCaptureDevice:]_block_invoke.333
- __81-[BWFigCaptureDeviceVendor _handleStreamControlTakenByAnotherClientNotification:]_block_invoke.307
- __81-[BWFigCaptureDeviceVendor _handleStreamRelinquishedByAnotherClientNotification:]_block_invoke.309
- ___54-[BWFigCaptureDeviceVendor activeDefaultDeviceEquals:]_block_invoke
- ___60-[BWFigCaptureDeviceVendor _setupDeviceCloseTimerForDevice:]_block_invoke
- ___block_descriptor_64_e8_32o40o48o56o_e5_v8?0l
- __block_literal_global.1045
- __block_literal_global.115
- __block_literal_global.152
- __block_literal_global.252
- __cmiofcs_propertyListenerProc_block_invoke.119
- __cmiofcs_propertyListenerProc_block_invoke.123
- __cmiofcs_propertyListenerProc_block_invoke.126
- __cmiofcs_propertyListenerProc_block_invoke.130
- __cmiofcs_propertyListenerProc_block_invoke_2.127
- __cmiofcs_propertyListenerProc_block_invoke_2.131
- __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1050
- __csu_removeUnsupportedDeviceFormatsAndDependentPresets_block_invoke.1050.cold.1
- __fcru_openTapToRadarModalFallback_block_invoke.270
- _objc_msgSend$activeDefaultDeviceEquals:
- captureSource_Invalidate.cold.2

```
