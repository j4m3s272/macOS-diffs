## CMCapture

> `/System/Library/PrivateFrameworks/CMCapture.framework/Versions/A/CMCapture`

```diff

-665.81.8.0.0
-  __TEXT.__text: 0x3a2708
+665.101.3.0.0
+  __TEXT.__text: 0x37dba0
   __TEXT.__auth_stubs: 0x3e20
-  __TEXT.__objc_methlist: 0x2484c
-  __TEXT.__cstring: 0x583d6
-  __TEXT.__const: 0x142b98
-  __TEXT.__gcc_except_tab: 0x1334
-  __TEXT.__oslogstring: 0x25446
+  __TEXT.__objc_methlist: 0x248bc
+  __TEXT.__cstring: 0x58b22
+  __TEXT.__const: 0x142b88
+  __TEXT.__gcc_except_tab: 0x1358
+  __TEXT.__oslogstring: 0x25754
   __TEXT.__dlopen_cstrs: 0x1e4
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0x8d50
+  __TEXT.__unwind_info: 0x8dc8
   __TEXT.__objc_classname: 0x4d82
-  __TEXT.__objc_methname: 0x80f17
+  __TEXT.__objc_methname: 0x81091
   __TEXT.__objc_methtype: 0xeb55
-  __TEXT.__objc_stubs: 0x32b00
+  __TEXT.__objc_stubs: 0x32be0
   __DATA_CONST.__got: 0x5c38
   __DATA_CONST.__const: 0x5320
   __DATA_CONST.__objc_classlist: 0x1178
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x308
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xfcb8
+  __DATA_CONST.__objc_selrefs: 0xfcf0
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x1068
-  __DATA_CONST.__objc_arraydata: 0x1420
+  __DATA_CONST.__objc_arraydata: 0x14c0
   __AUTH_CONST.__auth_got: 0x1f20
   __AUTH_CONST.__auth_ptr: 0x90
   __AUTH_CONST.__const: 0x4e10
-  __AUTH_CONST.__cfstring: 0x34c60
-  __AUTH_CONST.__objc_const: 0x671b0
-  __AUTH_CONST.__objc_intobj: 0x3600
-  __AUTH_CONST.__objc_arrayobj: 0x1098
+  __AUTH_CONST.__cfstring: 0x34ec0
+  __AUTH_CONST.__objc_const: 0x67228
+  __AUTH_CONST.__objc_intobj: 0x36d8
+  __AUTH_CONST.__objc_arrayobj: 0x10f8
   __AUTH_CONST.__objc_doubleobj: 0x1e0
   __AUTH_CONST.__objc_floatobj: 0x170
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH.__objc_data: 0x1ea0
-  __DATA.__objc_ivar: 0x7b00
+  __AUTH.__objc_data: 0x1ae0
+  __DATA.__objc_ivar: 0x7b0c
   __DATA.__data: 0x263c
   __DATA.__common: 0xb20
-  __DATA.__bss: 0x1260
-  __DATA_DIRTY.__objc_data: 0x9010
+  __DATA.__bss: 0x1228
+  __DATA_DIRTY.__objc_data: 0x93d0
   __DATA_DIRTY.__data: 0x1060
   __DATA_DIRTY.__common: 0xe0
-  __DATA_DIRTY.__bss: 0x868
+  __DATA_DIRTY.__bss: 0x8a0
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 180C08C8-0268-3A8C-96A5-FAA530386522
-  Functions: 20330
-  Symbols:   47451
+  UUID: 51D4272C-4794-3536-9D9E-86D9B53BBD08
+  Functions: 21453
+  Symbols:   48739
   CStrings:  0
 
Symbols:
+ +[FigCaptureSourceBackingsProvider sharedCaptureSourceBackingsProvider].cold.2
+ -[BWAudioSourceNode start:].cold.2
+ -[BWDeferredCaptureContainerManager deleteContainerForApplicationID:captureRequestIdentifier:].cold.1
+ -[BWDeferredCaptureContainerManager deleteContainerForApplicationID:captureRequestIdentifier:].cold.2
+ -[BWDeferredCaptureContainerManager lookupCaptureContainer:].cold.1
+ -[BWPreviewGyroStabilization _limitSmoothParameterToOverscanWithQuaternion:cameraMetadata:minSmoothParameter:smoothParameterInOut:].cold.1
+ -[BWVISNode setStabilizeDepthAttachments:].cold.2
+ -[CMCaptureLocalSessionController _bestVideoCameraActiveDeviceFormatForVideoConnectionConfiguration:]
+ -[CMCaptureLocalSessionController _bestVideoCameraActiveDeviceFormatForVideoConnectionConfiguration:].cold.1
+ -[CMCaptureLocalSessionController _prepareForSessionRestartDueToUnrecoverableError]
+ -[CMCaptureLocalSessionOutputStream prepareForStreamRestartDueToUnrecoverableError]
+ -[FigAudioCaptureConnectionConfiguration audioZoomEnabled]
+ -[FigAudioCaptureConnectionConfiguration setAudioZoomEnabled:]
+ -[FigCaptureCMIOExtensionStream prepareForStreamRestartDueToUnrecoverableError]
+ -[FigCaptureClientApplicationStateMonitor updateApplicationState]
+ -[FigCaptureSessionParsedConfiguration cspc_preferredCameraSourceConfiguration:deviceTypePriorityOrder:]
+ GCC_except_table325
+ GCC_except_table59
+ GCC_except_table64
+ GCC_except_table66
+ GCC_except_table69
+ GCC_except_table74
+ GCC_except_table80
+ GCC_except_table82
+ GCC_except_table90
+ OBJC_IVAR_$_BWVideoCompressorNode._signalHDRSceneChange
+ OBJC_IVAR_$_CMCaptureLocalSessionController._videoCameraActiveDeviceFormat
+ OBJC_IVAR_$_CMCaptureLocalSessionController._videoCameraDeviceFormats
+ OBJC_IVAR_$_FigAudioCaptureConnectionConfiguration._audioZoomEnabled
+ _BWAudioCaptureModeIsMultichannel
+ _FigCaptureCMIOExtensionCreateLocalizedString
+ _FigCaptureCMIOExtensionJ700CreateLocalizedString
+ _OUTLINED_FUNCTION_274
+ _OUTLINED_FUNCTION_365
+ _OUTLINED_FUNCTION_366
+ _OUTLINED_FUNCTION_367
+ _OUTLINED_FUNCTION_368
+ _OUTLINED_FUNCTION_369
+ _OUTLINED_FUNCTION_370
+ _OUTLINED_FUNCTION_371
+ _OUTLINED_FUNCTION_372
+ _OUTLINED_FUNCTION_373
+ _OUTLINED_FUNCTION_374
+ _OUTLINED_FUNCTION_375
+ _OUTLINED_FUNCTION_376
+ _OUTLINED_FUNCTION_377
+ _OUTLINED_FUNCTION_378
+ _OUTLINED_FUNCTION_379
+ _OUTLINED_FUNCTION_380
+ _OUTLINED_FUNCTION_381
+ _OUTLINED_FUNCTION_382
+ _OUTLINED_FUNCTION_383
+ _OUTLINED_FUNCTION_384
+ _OUTLINED_FUNCTION_385
+ _OUTLINED_FUNCTION_386
+ _OUTLINED_FUNCTION_387
+ _OUTLINED_FUNCTION_388
+ _OUTLINED_FUNCTION_389
+ _OUTLINED_FUNCTION_390
+ _OUTLINED_FUNCTION_391
+ _OUTLINED_FUNCTION_392
+ _OUTLINED_FUNCTION_393
+ _OUTLINED_FUNCTION_394
+ _OUTLINED_FUNCTION_395
+ _OUTLINED_FUNCTION_396
+ _OUTLINED_FUNCTION_397
+ _OUTLINED_FUNCTION_398
+ _OUTLINED_FUNCTION_399
+ _OUTLINED_FUNCTION_400
+ _OUTLINED_FUNCTION_401
+ _OUTLINED_FUNCTION_402
+ _OUTLINED_FUNCTION_403
+ _OUTLINED_FUNCTION_404
+ _OUTLINED_FUNCTION_405
+ _OUTLINED_FUNCTION_406
+ _OUTLINED_FUNCTION_407
+ _OUTLINED_FUNCTION_408
+ _OUTLINED_FUNCTION_409
+ _OUTLINED_FUNCTION_410
+ _OUTLINED_FUNCTION_411
+ _OUTLINED_FUNCTION_412
+ _OUTLINED_FUNCTION_413
+ _OUTLINED_FUNCTION_414
+ _OUTLINED_FUNCTION_415
+ _OUTLINED_FUNCTION_416
+ _OUTLINED_FUNCTION_417
+ _OUTLINED_FUNCTION_418
+ _OUTLINED_FUNCTION_419
+ _OUTLINED_FUNCTION_420
+ _OUTLINED_FUNCTION_421
+ _OUTLINED_FUNCTION_422
+ _OUTLINED_FUNCTION_423
+ _OUTLINED_FUNCTION_424
+ _OUTLINED_FUNCTION_425
+ _OUTLINED_FUNCTION_426
+ _OUTLINED_FUNCTION_427
+ _OUTLINED_FUNCTION_428
+ _OUTLINED_FUNCTION_429
+ _OUTLINED_FUNCTION_430
+ _OUTLINED_FUNCTION_431
+ _OUTLINED_FUNCTION_432
+ _OUTLINED_FUNCTION_433
+ _OUTLINED_FUNCTION_434
+ _OUTLINED_FUNCTION_435
+ _OUTLINED_FUNCTION_436
+ _OUTLINED_FUNCTION_437
+ _OUTLINED_FUNCTION_438
+ _OUTLINED_FUNCTION_439
+ _OUTLINED_FUNCTION_440
+ _OUTLINED_FUNCTION_441
+ _OUTLINED_FUNCTION_442
+ _OUTLINED_FUNCTION_443
+ _OUTLINED_FUNCTION_444
+ _OUTLINED_FUNCTION_445
+ _OUTLINED_FUNCTION_446
+ _OUTLINED_FUNCTION_447
+ _OUTLINED_FUNCTION_448
+ _OUTLINED_FUNCTION_449
+ _OUTLINED_FUNCTION_450
+ _OUTLINED_FUNCTION_451
+ _OUTLINED_FUNCTION_452
+ _OUTLINED_FUNCTION_453
+ _OUTLINED_FUNCTION_454
+ _OUTLINED_FUNCTION_455
+ _OUTLINED_FUNCTION_456
+ _OUTLINED_FUNCTION_457
+ __27-[BWAudioSourceNode start:]_block_invoke.21
+ __27-[BWAudioSourceNode start:]_block_invoke.22
+ __53-[BWVideoCompressorNode renderSampleBuffer:forInput:]_block_invoke.72
+ __65-[BWVideoCompressorNode _registerForThermalAndPowerNotifications]_block_invoke.154
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_CMCaptureLocalSessionOutputStreamSampleBufferReceiver
+ __block_literal_global.1145
+ __block_literal_global.1165
+ __block_literal_global.1168
+ __block_literal_global.1180
+ __block_literal_global.1191
+ __block_literal_global.1203
+ __block_literal_global.1235
+ __block_literal_global.1237
+ __block_literal_global.321
+ __block_literal_global.566
+ __block_literal_global.604
+ __block_literal_global.610
+ __block_literal_global.667
+ __captureSession_IrisStillImageSinkCancelMomentCapture_block_invoke.1284
+ __captureSession_IrisStillImageSinkCommitMomentCaptureToMovieRecording_block_invoke.1280
+ __captureSession_IrisStillImageSinkCommitMomentCaptureToStillImageCapture_block_invoke.1274
+ __captureSession_SetSectionProperty_block_invoke.1200
+ __captureSession_SetSectionProperty_block_invoke.1207
+ __captureSession_commitInflightConfiguration_block_invoke.727
+ __captureSession_startMonitoringForFigAssetWriterWritingVideoNotificationIfNecessary_block_invoke.1098
+ __captureSession_startMonitoringForFigAssetWriterWritingVideoNotificationIfNecessary_block_invoke.1102
+ __captureSession_updateGraphConfiguration_block_invoke.751
+ __captureSession_updateRunningCondition_block_invoke.703
+ _captureSession_detachFromHostSession
+ _captureSession_updateClientApplicationStateIfPrewarming
+ _exit
+ _objc_msgSend$_bestVideoCameraActiveDeviceFormatForVideoConnectionConfiguration:
+ _objc_msgSend$_prepareForSessionRestartDueToUnrecoverableError
+ _objc_msgSend$audioZoomEnabled
+ _objc_msgSend$prepareForStreamRestartDueToUnrecoverableError
+ _objc_msgSend$setAudioZoomEnabled:
+ _objc_msgSend$toggleVideoSystemStatusAttributionsForAllClientsOfStream:
+ _objc_msgSend$updateApplicationState
+ captureSession_SetSectionProperty.onceToken.1201
+ csu_createMultiStreamSourceFormatsArrayAndAddAVCompressionSettingsAttribute.cold.1
+ csu_createMultiStreamSourceFormatsArrayAndAddAVCompressionSettingsAttribute.cold.2
+ csu_createMultiStreamSourceFormatsArrayAndAddAVCompressionSettingsAttribute.cold.3
+ csu_createMultiStreamSourceFormatsArrayAndAddAVCompressionSettingsAttribute.cold.4
+ csu_createMultiStreamSourceFormatsArrayAndAddAVCompressionSettingsAttribute.cold.5
+ csu_createMultiStreamSourceFormatsArrayAndAddAVCompressionSettingsAttribute.cold.6
- +[FigCaptureSourceBackingsProvider initialize].cold.1
- -[BWDeferredCaptureContainerManager copyRemoteContainerForApplicationID:captureRequestIdentifier:err:].cold.1
- -[BWDeferredCaptureContainerManager copyRemoteContainerForApplicationID:captureRequestIdentifier:err:].cold.2
- -[BWDeferredCaptureContainerManager releaseRemoteContainerForApplicationID:captureRequestIdentifier:].cold.1
- -[BWDeferredCaptureContainerManager releaseRemoteContainerForApplicationID:captureRequestIdentifier:].cold.2
- -[FigCaptureSourceStreamsContainer streamProvidingSDOFRenderingParameters]
- FigMotionGetISPHallData.cold.4
- FigMotionISPMotionDataFromCFData.cold.5
- GCC_except_table323
- GCC_except_table324
- GCC_except_table54
- GCC_except_table58
- GCC_except_table63
- GCC_except_table65
- GCC_except_table68
- GCC_except_table73
- GCC_except_table79
- OBJC_IVAR_$_CMCaptureLocalSessionController._videoCameraDeviceFormat
- _BWAudioCaptureModeIsSpatial
- __27-[BWAudioSourceNode start:]_block_invoke.16
- __27-[BWAudioSourceNode start:]_block_invoke.17
- __53-[BWVideoCompressorNode renderSampleBuffer:forInput:]_block_invoke.69
- __65-[BWVideoCompressorNode _registerForThermalAndPowerNotifications]_block_invoke.151
- __block_literal_global.1121
- __block_literal_global.1141
- __block_literal_global.1144
- __block_literal_global.1152
- __block_literal_global.1163
- __block_literal_global.1175
- __block_literal_global.1181
- __block_literal_global.1207
- __block_literal_global.298
- __block_literal_global.563
- __block_literal_global.586
- __block_literal_global.601
- __block_literal_global.664
- __block_literal_global.98
- __captureSession_IrisStillImageSinkCancelMomentCapture_block_invoke.1253
- __captureSession_IrisStillImageSinkCommitMomentCaptureToMovieRecording_block_invoke.1249
- __captureSession_IrisStillImageSinkCommitMomentCaptureToStillImageCapture_block_invoke.1243
- __captureSession_SetSectionProperty_block_invoke.1172
- __captureSession_SetSectionProperty_block_invoke.1179
- __captureSession_commitInflightConfiguration_block_invoke.724
- __captureSession_startMonitoringForFigAssetWriterWritingVideoNotificationIfNecessary_block_invoke.1089
- __captureSession_startMonitoringForFigAssetWriterWritingVideoNotificationIfNecessary_block_invoke.1093
- __captureSession_updateGraphConfiguration_block_invoke.748
- __captureSession_updateRunningCondition_block_invoke.700
- _gCaptureSourceBackingsLock
- _gSourceInfoArrayChanged
- _objc_retainAutoreleaseReturnValue
- _rollFromQuaternion
- _sCurrentInterpreterBuildDate
- _yawFromQuaternion
- captureSession_SetSectionProperty.onceToken.1173
- captureSession_performBlockOnWorkerQueue.cold.1
- captureSession_performBlockOnWorkerQueueSynchronously.cold.1
- csu_createBackingsFromAVCaptureSessionPlistForCaptureDeviceIDs.cold.1
- exposure_table_fill_metric.cold.3
- gr_countOfBuffersRetainedOutsideEmitCallbackOfOutputWithDelay.cold.1
- mscsn_createScaledAndZoomedSampleBufferFromSampleBuffer.cold.11
- mscsn_createScaledAndZoomedSampleBufferFromSampleBuffer.cold.12
- multiStreamCameraSourceNode_outputSampleBuffer.cold.13
- su_getViewMatrixInCameraCoordinates.cold.3

```
