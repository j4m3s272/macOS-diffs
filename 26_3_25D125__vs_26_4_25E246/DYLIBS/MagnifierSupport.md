## MagnifierSupport

> `/System/Library/PrivateFrameworks/MagnifierSupport.framework/Versions/A/MagnifierSupport`

```diff

-244.4.7.0.0
-  __TEXT.__text: 0x12a2c8
-  __TEXT.__auth_stubs: 0x4750
+244.14.0.0.0
+  __TEXT.__text: 0x1285d8
+  __TEXT.__auth_stubs: 0x47b0
   __TEXT.__objc_methlist: 0xdd4
-  __TEXT.__const: 0x113f4
-  __TEXT.__oslogstring: 0x1a00
-  __TEXT.__gcc_except_tab: 0x108
-  __TEXT.__cstring: 0x82e5
-  __TEXT.__constg_swiftt: 0x5054
-  __TEXT.__swift5_typeref: 0xd3c6
-  __TEXT.__swift5_builtin: 0x244
-  __TEXT.__swift5_reflstr: 0x5597
-  __TEXT.__swift5_fieldmd: 0x4718
+  __TEXT.__const: 0x11644
+  __TEXT.__cstring: 0x5384
+  __TEXT.__oslogstring: 0x20b6
+  __TEXT.__gcc_except_tab: 0x118
+  __TEXT.__constg_swiftt: 0x5180
+  __TEXT.__swift5_typeref: 0xc72e
+  __TEXT.__swift5_builtin: 0x258
+  __TEXT.__swift5_reflstr: 0x59b7
+  __TEXT.__swift5_fieldmd: 0x4988
   __TEXT.__swift5_assocty: 0x1310
-  __TEXT.__swift5_proto: 0xa08
-  __TEXT.__swift5_types: 0x474
-  __TEXT.__swift5_capture: 0x110c
-  __TEXT.__swift5_mpenum: 0x44
-  __TEXT.__swift_as_entry: 0x1d0
-  __TEXT.__swift_as_ret: 0x198
+  __TEXT.__swift5_proto: 0xa48
+  __TEXT.__swift5_types: 0x48c
+  __TEXT.__swift5_capture: 0x12bc
+  __TEXT.__swift_as_entry: 0x1e8
+  __TEXT.__swift_as_ret: 0x1b4
+  __TEXT.__swift5_mpenum: 0x4c
   __TEXT.__swift5_protos: 0x20
-  __TEXT.__unwind_info: 0x4668
-  __TEXT.__eh_frame: 0x5dc8
-  __TEXT.__objc_classname: 0x153
-  __TEXT.__objc_methname: 0x3f66
-  __TEXT.__objc_methtype: 0xb75
-  __TEXT.__objc_stubs: 0xf60
-  __DATA_CONST.__got: 0x1208
-  __DATA_CONST.__const: 0x328
-  __DATA_CONST.__objc_classlist: 0x250
-  __DATA_CONST.__objc_protolist: 0x80
+  __TEXT.__unwind_info: 0x4758
+  __TEXT.__eh_frame: 0x5f68
+  __TEXT.__objc_classname: 0x11c0
+  __TEXT.__objc_methname: 0x6b88
+  __TEXT.__objc_methtype: 0xd9d
+  __TEXT.__objc_stubs: 0x3d20
+  __DATA_CONST.__got: 0x12a8
+  __DATA_CONST.__const: 0x318
+  __DATA_CONST.__objc_classlist: 0x270
+  __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x13c8
-  __DATA_CONST.__objc_protorefs: 0x38
+  __DATA_CONST.__objc_selrefs: 0x1400
+  __DATA_CONST.__objc_protorefs: 0x40
   __DATA_CONST.__objc_superrefs: 0x20
-  __AUTH_CONST.__auth_got: 0x23b8
-  __AUTH_CONST.__auth_ptr: 0x1750
-  __AUTH_CONST.__const: 0xa358
+  __AUTH_CONST.__auth_got: 0x23e8
+  __AUTH_CONST.__auth_ptr: 0x1768
+  __AUTH_CONST.__const: 0xabf0
   __AUTH_CONST.__cfstring: 0x140
-  __AUTH_CONST.__objc_const: 0x6228
+  __AUTH_CONST.__objc_const: 0x66f0
   __AUTH_CONST.__objc_doubleobj: 0x50
-  __AUTH.__objc_data: 0x1fa0
-  __AUTH.__data: 0x3400
+  __AUTH.__objc_data: 0x2048
+  __AUTH.__data: 0x3738
   __DATA.__objc_ivar: 0xa4
-  __DATA.__data: 0x43f0
-  __DATA.__bss: 0x12aa8
-  __DATA.__common: 0x358
+  __DATA.__data: 0x4450
+  __DATA.__bss: 0x13288
+  __DATA.__common: 0x350
   __DATA_DIRTY.__objc_data: 0x2d0
   __DATA_DIRTY.__data: 0x13e8
   __DATA_DIRTY.__bss: 0x1d10

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 4DEFCF16-A6EF-33CF-8439-D51DC340D35F
-  Functions: 6243
-  Symbols:   3368
+  UUID: 93272A3C-7F1D-3EA3-96C8-8EB236620761
+  Functions: 6368
+  Symbols:   3833
   CStrings:  0
 
Symbols:
+ -[ToneGenerator _configureAudioEngine]
+ -[ToneGenerator _configureHapticPlayerWithVolume:duration:error:]
+ -[ToneGenerator _configurePlayerWithPitchFactor:leftBalance:rightBalance:volume:loop:]
+ -[ToneGenerator _configurePlayerWithPitchFactor:leftBalance:rightBalance:volume:loop:].cold.1
+ -[ToneGenerator _configurePlayerWithPitchFactor:leftBalance:rightBalance:volume:loop:].cold.2
+ -[ToneGenerator _playHapticsWithVolume:pulseDuration:]
+ -[ToneGenerator _playOnePulse]
+ -[ToneGenerator _playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]
+ GCC_except_table23
+ GCC_except_table25
+ GCC_except_table31
+ GCC_except_table70
+ _AVAudioEngineConfigurationChangeNotification
+ _AVAudioSessionInterruptionNotification
+ _AVAudioSessionMediaServicesWereLostNotification
+ _AVAudioSessionMediaServicesWereResetNotification
+ _AVAudioSessionRouteChangeNotification
+ _AVAudioSessionSilenceSecondaryAudioHintNotification
+ _CVPixelBufferGetPixelFormatType
+ _OBJC_CLASS_$_AVAudioTime
+ _OUTLINED_FUNCTION_4
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.13
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.13.cold.1
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.14
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.14.cold.1
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.14.cold.2
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.14.cold.3
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.14.cold.4
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.14.cold.5
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.18
+ __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.18.cold.1
+ __54-[ToneGenerator _playHapticsWithVolume:pulseDuration:]_block_invoke.cold.1
+ __54-[ToneGenerator _playHapticsWithVolume:pulseDuration:]_block_invoke.cold.2
+ __54-[ToneGenerator _playHapticsWithVolume:pulseDuration:]_block_invoke.cold.3
+ __80-[ToneGenerator _playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]_block_invoke.37
+ __80-[ToneGenerator _playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]_block_invoke.cold.1
+ __80-[ToneGenerator _playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]_block_invoke.cold.2
+ __80-[ToneGenerator _playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]_block_invoke.cold.3
+ __88-[MagnifierAssetsManager assetController:didFinishRefreshingAssets:wasSuccessful:error:]_block_invoke.344
+ __DATA__TtC16MagnifierSupport14MAGSoundPlayer
+ __DATA__TtC16MagnifierSupport20MAGOutputEventHandle
+ __DATA__TtCC16MagnifierSupport14MAGSoundPlayerP33_CDE6ABDDC869BE97E851EC6B16A9F87611CachedSound
+ __DATA__TtCC16MagnifierSupport14MAGSoundPlayerP33_CDE6ABDDC869BE97E851EC6B16A9F87615PlaybackContext
+ __IVARS__TtC16MagnifierSupport14MAGSoundPlayer
+ __IVARS__TtC16MagnifierSupport20MAGOutputEventHandle
+ __IVARS__TtCC16MagnifierSupport14MAGSoundPlayerP33_CDE6ABDDC869BE97E851EC6B16A9F87611CachedSound
+ __IVARS__TtCC16MagnifierSupport14MAGSoundPlayerP33_CDE6ABDDC869BE97E851EC6B16A9F87615PlaybackContext
+ __METACLASS_DATA__TtC16MagnifierSupport14MAGSoundPlayer
+ __METACLASS_DATA__TtC16MagnifierSupport20MAGOutputEventHandle
+ __METACLASS_DATA__TtCC16MagnifierSupport14MAGSoundPlayerP33_CDE6ABDDC869BE97E851EC6B16A9F87611CachedSound
+ __METACLASS_DATA__TtCC16MagnifierSupport14MAGSoundPlayerP33_CDE6ABDDC869BE97E851EC6B16A9F87615PlaybackContext
+ __OBJC_$_PROTOCOL_REFS_OS_dispatch_source_timer
+ __OBJC_LABEL_PROTOCOL_$_OS_dispatch_source_timer
+ __OBJC_PROTOCOL_$_OS_dispatch_source_timer
+ ___54-[ToneGenerator _playHapticsWithVolume:pulseDuration:]_block_invoke
+ ___80-[ToneGenerator _playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]_block_invoke
+ ___block_descriptor_41_e8_32s_e5_v8?0l
+ __block_literal_global.360
+ __block_literal_global.370
+ _associated conformance 16MagnifierSupport14ActionListItem33_DCBF45FEF6CDBB892450C3F8B0158D0FLLVs12IdentifiableAA2IDsAEP_SH
+ _associated conformance 16MagnifierSupport14MAGSoundPlayerC05SoundD5ErrorOSHAASQ
+ _associated conformance 16MagnifierSupport14MAGSoundPlayerC13PlaybackEventOSHAASQ
+ _associated conformance 16MagnifierSupport14MAGSoundPlayerC15PlaybackOptionsOSHAASQ
+ _associated conformance 16MagnifierSupport14MAGSoundPlayerC5SoundOSHAASQ
+ _associated conformance 16MagnifierSupport14MAGSoundPlayerC5SoundOs12CaseIterableAA8AllCasessAFP_Sl
+ _associated conformance 16MagnifierSupport20MAGOutputEventResultOSHAASQ
+ _associated conformance So11CVBufferRefa14CoreFoundation9_CFObjectSCSH
+ _associated conformance So11CVBufferRefaSHSCSQ
+ _flat unique So24OS_dispatch_source_timer_p
+ _flat unique So8NSObject_p
+ _get_enum_tag_for_layout_string 16MagnifierSupport20MAGOutputEventHandleC5State33_AC08A47FB9A23829AD598BCAA8948FCDLLO
+ _objc_msgSend$CGColor
+ _objc_msgSend$CGImageForProposedRect:context:hints:
+ _objc_msgSend$CGImageRepresentation
+ _objc_msgSend$CMVideoDimensionsValue
+ _objc_msgSend$TIFFRepresentation
+ _objc_msgSend$URLForDirectory:inDomain:appropriateForURL:create:error:
+ _objc_msgSend$_configureAudioEngine
+ _objc_msgSend$_configureHapticPlayerWithVolume:duration:error:
+ _objc_msgSend$_configurePlayerWithPitchFactor:leftBalance:rightBalance:volume:loop:
+ _objc_msgSend$_playHapticsWithVolume:pulseDuration:
+ _objc_msgSend$_playOnePulse
+ _objc_msgSend$_playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:
+ _objc_msgSend$activateConstraints:
+ _objc_msgSend$activeFormat
+ _objc_msgSend$addConnection:
+ _objc_msgSend$addFileWrapper:
+ _objc_msgSend$addInputWithNoConnections:
+ _objc_msgSend$addObserver:forKeyPath:options:context:
+ _objc_msgSend$addObserver:selector:name:object:
+ _objc_msgSend$addObserverForName:object:queue:usingBlock:
+ _objc_msgSend$addOutputWithNoConnections:
+ _objc_msgSend$addSublayer:
+ _objc_msgSend$addSubview:
+ _objc_msgSend$addTrackingArea:
+ _objc_msgSend$alpha
+ _objc_msgSend$appearanceNamed:
+ _objc_msgSend$appendAttributedString:
+ _objc_msgSend$appendAudioPCMBuffer:
+ _objc_msgSend$arrowCursor
+ _objc_msgSend$attributedSubstringFromRange:
+ _objc_msgSend$attributesAtIndex:effectiveRange:
+ _objc_msgSend$autoFocusSystem
+ _objc_msgSend$auxiliarySession
+ _objc_msgSend$availableEmbeddedThumbnailPhotoCodecTypes
+ _objc_msgSend$availablePhotoCodecTypes
+ _objc_msgSend$begin
+ _objc_msgSend$beginConfiguration
+ _objc_msgSend$bestMatchFromAppearancesWithNames:
+ _objc_msgSend$bestTranscription
+ _objc_msgSend$blackColor
+ _objc_msgSend$blocksWithTypes:inRegion:
+ _objc_msgSend$blue
+ _objc_msgSend$bottomAnchor
+ _objc_msgSend$bottomLeft
+ _objc_msgSend$bottomRight
+ _objc_msgSend$boundingBox
+ _objc_msgSend$bounds
+ _objc_msgSend$canAddConnection:
+ _objc_msgSend$canAddInput:
+ _objc_msgSend$canAddOutput:
+ _objc_msgSend$caption
+ _objc_msgSend$capturePhotoWithSettings:delegate:
+ _objc_msgSend$category
+ _objc_msgSend$categoryOptions
+ _objc_msgSend$classificationObservations
+ _objc_msgSend$clearColor
+ _objc_msgSend$clickCount
+ _objc_msgSend$colorWithAlphaComponent:
+ _objc_msgSend$colorWithRed:green:blue:alpha:
+ _objc_msgSend$commit
+ _objc_msgSend$commitConfiguration
+ _objc_msgSend$commonFormat
+ _objc_msgSend$confidence
+ _objc_msgSend$connection
+ _objc_msgSend$connectionWithMediaType:
+ _objc_msgSend$connections
+ _objc_msgSend$constraintEqualToAnchor:constant:
+ _objc_msgSend$contentView
+ _objc_msgSend$contentsOfDirectoryAtURL:includingPropertiesForKeys:options:error:
+ _objc_msgSend$context
+ _objc_msgSend$contextId
+ _objc_msgSend$controlAccentColor
+ _objc_msgSend$controlBackgroundColor
+ _objc_msgSend$convertPoint:fromLayer:
+ _objc_msgSend$convertPoint:fromView:
+ _objc_msgSend$convertPoint:toLayer:
+ _objc_msgSend$convertRect:toLayer:
+ _objc_msgSend$createCGImage:fromRect:
+ _objc_msgSend$createDirectoryAtURL:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$currentLocale
+ _objc_msgSend$darkGrayColor
+ _objc_msgSend$dataWithPropertyList:format:options:error:
+ _objc_msgSend$defaultCenter
+ _objc_msgSend$defaultDeviceWithDeviceType:mediaType:position:
+ _objc_msgSend$defaultManager
+ _objc_msgSend$detachNode:
+ _objc_msgSend$device
+ _objc_msgSend$deviceType
+ _objc_msgSend$deviceWithUniqueID:
+ _objc_msgSend$devices
+ _objc_msgSend$disabledControlTextColor
+ _objc_msgSend$discoverySessionWithDeviceTypes:mediaType:position:
+ _objc_msgSend$effectiveAppearance
+ _objc_msgSend$endAudio
+ _objc_msgSend$engine
+ _objc_msgSend$extent
+ _objc_msgSend$featureValueWithPixelBuffer:
+ _objc_msgSend$feet
+ _objc_msgSend$fileDataRepresentation
+ _objc_msgSend$fileExistsAtPath:
+ _objc_msgSend$fileWrappers
+ _objc_msgSend$filterWithName:
+ _objc_msgSend$filters
+ _objc_msgSend$finish
+ _objc_msgSend$floatValue
+ _objc_msgSend$format
+ _objc_msgSend$formatDescription
+ _objc_msgSend$formats
+ _objc_msgSend$formattedString
+ _objc_msgSend$frame
+ _objc_msgSend$frameCapacity
+ _objc_msgSend$frameLength
+ _objc_msgSend$getTranscript
+ _objc_msgSend$grayColor
+ _objc_msgSend$green
+ _objc_msgSend$hasPreciseScrollingDeltas
+ _objc_msgSend$identifier
+ _objc_msgSend$imageByCroppingToRect:
+ _objc_msgSend$imageWithSystemSymbolName:accessibilityDescription:
+ _objc_msgSend$init
+ _objc_msgSend$initDirectoryWithFileWrappers:
+ _objc_msgSend$initRegularFileWithContents:
+ _objc_msgSend$initWithAttributedString:
+ _objc_msgSend$initWithCGImage:
+ _objc_msgSend$initWithCGImage:options:
+ _objc_msgSend$initWithCGImage:size:
+ _objc_msgSend$initWithCGPoint:
+ _objc_msgSend$initWithCIImage:orientation:options:
+ _objc_msgSend$initWithCVPixelBuffer:
+ _objc_msgSend$initWithCVPixelBuffer:options:
+ _objc_msgSend$initWithCVPixelBuffer:orientation:options:
+ _objc_msgSend$initWithColor:
+ _objc_msgSend$initWithContentsOfURL:
+ _objc_msgSend$initWithContentsOfURL:error:
+ _objc_msgSend$initWithData:
+ _objc_msgSend$initWithDevice:error:
+ _objc_msgSend$initWithDevice:previewLayer:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithInputPort:videoPreviewLayer:
+ _objc_msgSend$initWithInputPorts:output:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$initWithLocale:
+ _objc_msgSend$initWithModelType:safetyType:
+ _objc_msgSend$initWithOptions:
+ _objc_msgSend$initWithRect:options:owner:userInfo:
+ _objc_msgSend$initWithSampleTime:atRate:
+ _objc_msgSend$initWithString:
+ _objc_msgSend$initWithString:attributes:
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$initWithType:
+ _objc_msgSend$initWithURL:options:
+ _objc_msgSend$inputFormatForBus:
+ _objc_msgSend$inputNode
+ _objc_msgSend$inputs
+ _objc_msgSend$installTapOnBus:bufferSize:format:block:
+ _objc_msgSend$isContinuityCamera
+ _objc_msgSend$isDirectionInvertedFromDevice
+ _objc_msgSend$isFinal
+ _objc_msgSend$isHidden
+ _objc_msgSend$isInterleaved
+ _objc_msgSend$isMainThread
+ _objc_msgSend$isManualFramingSupported
+ _objc_msgSend$isPaused
+ _objc_msgSend$isPlaying
+ _objc_msgSend$isSpatialOverCaptureSupported
+ _objc_msgSend$isSpeaking
+ _objc_msgSend$lastRenderTime
+ _objc_msgSend$layoutIfNeeded
+ _objc_msgSend$layoutSublayers
+ _objc_msgSend$leftAnchor
+ _objc_msgSend$liveRecognitionActivity
+ _objc_msgSend$liveRecognitionPointAndSpeakFeedbacks
+ _objc_msgSend$liveRecognitionSceneFeedbacks
+ _objc_msgSend$liveRecognitionTextFeedbacks
+ _objc_msgSend$localizedName
+ _objc_msgSend$localizedStringForKey:value:table:
+ _objc_msgSend$locationInWindow
+ _objc_msgSend$lockForConfiguration:
+ _objc_msgSend$magnification
+ _objc_msgSend$mainRunLoop
+ _objc_msgSend$meters
+ _objc_msgSend$millimeters
+ _objc_msgSend$modifierFlags
+ _objc_msgSend$momentumPhase
+ _objc_msgSend$nextEventMatchingMask:
+ _objc_msgSend$numberWithBool:
+ _objc_msgSend$objectForKey:
+ _objc_msgSend$opacity
+ _objc_msgSend$openHelpAnchor:inBook:
+ _objc_msgSend$outputImage
+ _objc_msgSend$outputNode
+ _objc_msgSend$outputs
+ _objc_msgSend$performRequests:error:
+ _objc_msgSend$performRequests:onCGImage:withOrientation:andIdentifier:completionHandler:
+ _objc_msgSend$performRequests:onPixelBuffer:withOrientation:andIdentifier:completionHandler:
+ _objc_msgSend$performSelectorOnMainThread:withObject:waitUntilDone:
+ _objc_msgSend$phase
+ _objc_msgSend$photoSettingsWithFormat:
+ _objc_msgSend$playerTimeForNodeTime:
+ _objc_msgSend$pointAndSpeakFeedbacksBraille
+ _objc_msgSend$pointAndSpeakFeedbacksSpeech
+ _objc_msgSend$ports
+ _objc_msgSend$position
+ _objc_msgSend$postNotificationName:object:
+ _objc_msgSend$postNotificationName:object:userInfo:
+ _objc_msgSend$preferredLanguages
+ _objc_msgSend$prepare
+ _objc_msgSend$processedFileType
+ _objc_msgSend$propertyListWithData:options:format:error:
+ _objc_msgSend$rampToVideoZoomFactor:withRate:
+ _objc_msgSend$recognitionLevel
+ _objc_msgSend$recognitionTaskWithRequest:resultHandler:
+ _objc_msgSend$red
+ _objc_msgSend$regularFileContents
+ _objc_msgSend$removeConnection:
+ _objc_msgSend$removeFromSuperlayer
+ _objc_msgSend$removeInput:
+ _objc_msgSend$removeObserver:
+ _objc_msgSend$removeOutput:
+ _objc_msgSend$removeTapOnBus:
+ _objc_msgSend$render:toCVPixelBuffer:
+ _objc_msgSend$representationUsingType:properties:
+ _objc_msgSend$reset
+ _objc_msgSend$resourceURL
+ _objc_msgSend$results
+ _objc_msgSend$rightAnchor
+ _objc_msgSend$sampleBufferDelegate
+ _objc_msgSend$sampleTime
+ _objc_msgSend$sceneFeedbacksBraille
+ _objc_msgSend$sceneFeedbacksSpeech
+ _objc_msgSend$scheduleBuffer:atTime:options:completionCallbackType:completionHandler:
+ _objc_msgSend$scheduledTimerWithTimeInterval:repeats:block:
+ _objc_msgSend$scrollingDeltaX
+ _objc_msgSend$scrollingDeltaY
+ _objc_msgSend$service
+ _objc_msgSend$session
+ _objc_msgSend$set
+ _objc_msgSend$setActive:error:
+ _objc_msgSend$setActive:withOptions:error:
+ _objc_msgSend$setActiveFormat:
+ _objc_msgSend$setActiveVideoMaxFrameDuration:
+ _objc_msgSend$setActiveVideoMinFrameDuration:
+ _objc_msgSend$setAddsPunctuation:
+ _objc_msgSend$setAffineTransform:
+ _objc_msgSend$setAlwaysShownPocketEdges:
+ _objc_msgSend$setAnchorPoint:
+ _objc_msgSend$setAppearance:
+ _objc_msgSend$setAudioFileURL:
+ _objc_msgSend$setAutomaticallyAdjustsVideoMirroring:
+ _objc_msgSend$setAutomaticallyConfiguresOutputBufferDimensions:
+ _objc_msgSend$setAutoresizingMask:
+ _objc_msgSend$setBackgroundColor:
+ _objc_msgSend$setBounds:
+ _objc_msgSend$setCategory:mode:options:error:
+ _objc_msgSend$setCategory:mode:routeSharingPolicy:options:error:
+ _objc_msgSend$setClipsToBounds:
+ _objc_msgSend$setCompositingFilter:
+ _objc_msgSend$setContents:
+ _objc_msgSend$setContentsGravity:
+ _objc_msgSend$setDefaultTaskHint:
+ _objc_msgSend$setDeliversPreviewSizedOutputBuffers:
+ _objc_msgSend$setDepthDataDeliveryEnabled:
+ _objc_msgSend$setDisableActions:
+ _objc_msgSend$setDocumentView:
+ _objc_msgSend$setDouble:forKey:
+ _objc_msgSend$setEmbeddedThumbnailPhotoFormat:
+ _objc_msgSend$setEnabled:
+ _objc_msgSend$setFilename:
+ _objc_msgSend$setFillColor:
+ _objc_msgSend$setFilters:
+ _objc_msgSend$setFlashMode:
+ _objc_msgSend$setFrame:
+ _objc_msgSend$setHasHorizontalScroller:
+ _objc_msgSend$setHasVerticalScroller:
+ _objc_msgSend$setHidden:
+ _objc_msgSend$setHidesSourceLayer:
+ _objc_msgSend$setHorizontalScrollElasticity:
+ _objc_msgSend$setInteger:forKey:
+ _objc_msgSend$setLayer:
+ _objc_msgSend$setLayoutManager:
+ _objc_msgSend$setLineDashPattern:
+ _objc_msgSend$setLineWidth:
+ _objc_msgSend$setLivePhotoCaptureEnabled:
+ _objc_msgSend$setMask:
+ _objc_msgSend$setMasksToBounds:
+ _objc_msgSend$setMaxPhotoDimensions:
+ _objc_msgSend$setMaxPhotoQualityPrioritization:
+ _objc_msgSend$setMaximumFractionDigits:
+ _objc_msgSend$setMinimumFractionDigits:
+ _objc_msgSend$setNeedsLayout
+ _objc_msgSend$setNumberStyle:
+ _objc_msgSend$setObject:forKey:
+ _objc_msgSend$setOpacity:
+ _objc_msgSend$setPath:
+ _objc_msgSend$setPaused:
+ _objc_msgSend$setPitchFactor:
+ _objc_msgSend$setPortraitEffectsMatteDeliveryEnabled:
+ _objc_msgSend$setPosition:
+ _objc_msgSend$setPreferredFilename:
+ _objc_msgSend$setPrimaryConstituentDeviceSwitchingBehavior:restrictedSwitchingBehaviorConditions:
+ _objc_msgSend$setPulseFrequency:
+ _objc_msgSend$setRecognitionLanguages:
+ _objc_msgSend$setRecognitionLevel:
+ _objc_msgSend$setRequiresOnDeviceRecognition:
+ _objc_msgSend$setSampleBufferDelegate:queue:
+ _objc_msgSend$setSession:
+ _objc_msgSend$setSessionPreset:
+ _objc_msgSend$setSessionWithNoConnection:
+ _objc_msgSend$setShouldReportPartialResults:
+ _objc_msgSend$setSourceContextId:
+ _objc_msgSend$setSourceLayer:
+ _objc_msgSend$setSourceLayerRenderId:
+ _objc_msgSend$setSpatialOverCaptureEnabled:
+ _objc_msgSend$setStrokeColor:
+ _objc_msgSend$setSubjectAreaChangeMonitoringEnabled:
+ _objc_msgSend$setSupportsOnDeviceRecognition:
+ _objc_msgSend$setTaskHint:
+ _objc_msgSend$setTransform:
+ _objc_msgSend$setTranslatesAutoresizingMaskIntoConstraints:
+ _objc_msgSend$setUnitOptions:
+ _objc_msgSend$setUnitStyle:
+ _objc_msgSend$setUseSoundFeedback:
+ _objc_msgSend$setUserPreferredCamera:
+ _objc_msgSend$setUsesLanguageCorrection:
+ _objc_msgSend$setUsesLanguageDetection:
+ _objc_msgSend$setVerticalScrollElasticity:
+ _objc_msgSend$setVideoGravity:
+ _objc_msgSend$setVideoMirrored:
+ _objc_msgSend$setVideoRotationAngle:
+ _objc_msgSend$setVideoSettings:
+ _objc_msgSend$setVideoZoomFactor:
+ _objc_msgSend$setVolume:
+ _objc_msgSend$setWantsLayer:
+ _objc_msgSend$sharedHelpManager
+ _objc_msgSend$size
+ _objc_msgSend$standardUserDefaults
+ _objc_msgSend$startRunning
+ _objc_msgSend$stopPulse
+ _objc_msgSend$stopRunning
+ _objc_msgSend$streamDescription
+ _objc_msgSend$string
+ _objc_msgSend$stringForKey:
+ _objc_msgSend$stringForObjectValue:
+ _objc_msgSend$sublayers
+ _objc_msgSend$superlayer
+ _objc_msgSend$superview
+ _objc_msgSend$supportedMaxPhotoDimensionsPrivate
+ _objc_msgSend$supportedRecognitionLanguagesAndReturnError:
+ _objc_msgSend$systemBlueColor
+ _objc_msgSend$systemPreferredCamera
+ _objc_msgSend$textFeedbacksBraille
+ _objc_msgSend$textFeedbacksSpeech
+ _objc_msgSend$topAnchor
+ _objc_msgSend$topLeft
+ _objc_msgSend$topRight
+ _objc_msgSend$transform
+ _objc_msgSend$type
+ _objc_msgSend$underPageBackgroundColor
+ _objc_msgSend$uniqueID
+ _objc_msgSend$unlockForConfiguration
+ _objc_msgSend$usesLanguageCorrection
+ _objc_msgSend$usesLanguageDetection
+ _objc_msgSend$valueForKey:
+ _objc_msgSend$valueWithCAColorMatrix:
+ _objc_msgSend$videoMaxZoomFactor
+ _objc_msgSend$videoRotationAngleForHorizonLevelPreview
+ _objc_msgSend$videoZoomFactor
+ _objc_msgSend$view
+ _objc_msgSend$virtualDeviceSwitchOverVideoZoomFactors
+ _objc_msgSend$whiteColor
+ _objc_msgSend$window
+ _objc_msgSend$yellowColor
+ _swift_defaultActor_deallocate
+ _swift_defaultActor_destroy
+ _swift_defaultActor_initialize
+ _swift_willThrowTypedImpl
+ _symbolic BD
+ _symbolic Iegh_
+ _symbolic Iegh_Sg
+ _symbolic SDy__________G 16MagnifierSupport14MAGSoundPlayerC5SoundO AC06CachedE033_CDE6ABDDC869BE97E851EC6B16A9F876LLC
+ _symbolic SDy__________G 16MagnifierSupport14MAGSoundPlayerC5SoundO AC15PlaybackContext33_CDE6ABDDC869BE97E851EC6B16A9F876LLC
+ _symbolic SE_pSg
+ _symbolic SayScCy__________GG 16MagnifierSupport20MAGOutputEventResultO s5NeverO
+ _symbolic Say_____G 16MagnifierSupport14MAGSoundPlayerC15PlaybackContext33_CDE6ABDDC869BE97E851EC6B16A9F876LLC
+ _symbolic Say_____G 16MagnifierSupport14MAGSoundPlayerC15PlaybackOptionsO
+ _symbolic Say_____G 16MagnifierSupport14MAGSoundPlayerC5SoundO
+ _symbolic Say_____G 16MagnifierSupport15MAGOutputEngineC16MAGInFlightEvent33_AC08A47FB9A23829AD598BCAA8948FCDLLV
+ _symbolic Say_____G So18OS_dispatch_sourceC8DispatchE10TimerFlagsV
+ _symbolic Say______pG So8NSObjectP
+ _symbolic ScCy__________G 16MagnifierSupport20MAGOutputEventResultO s5NeverO
+ _symbolic ScCyyt______pG s5ErrorP
+ _symbolic Sd8interval_t
+ _symbolic So13AVAudioEngineC
+ _symbolic So13AVAudioFormatC
+ _symbolic _____ 10Foundation12NotificationV
+ _symbolic _____ 10Foundation4DateV
+ _symbolic _____ 16MagnifierSupport14ActionListItem33_DCBF45FEF6CDBB892450C3F8B0158D0FLLV
+ _symbolic _____ 16MagnifierSupport14MAGSoundPlayerC
+ _symbolic _____ 16MagnifierSupport14MAGSoundPlayerC05SoundD5ErrorO
+ _symbolic _____ 16MagnifierSupport14MAGSoundPlayerC11CachedSound33_CDE6ABDDC869BE97E851EC6B16A9F876LLC
+ _symbolic _____ 16MagnifierSupport14MAGSoundPlayerC13PlaybackEventO
+ _symbolic _____ 16MagnifierSupport14MAGSoundPlayerC15PlaybackContext33_CDE6ABDDC869BE97E851EC6B16A9F876LLC
+ _symbolic _____ 16MagnifierSupport14MAGSoundPlayerC15PlaybackOptionsO
+ _symbolic _____ 16MagnifierSupport14MAGSoundPlayerC5SoundO
+ _symbolic _____ 16MagnifierSupport15MAGOutputEngineC16MAGInFlightEvent33_AC08A47FB9A23829AD598BCAA8948FCDLLV
+ _symbolic _____ 16MagnifierSupport20MAGOutputEventHandleC
+ _symbolic _____ 16MagnifierSupport20MAGOutputEventHandleC5State33_AC08A47FB9A23829AD598BCAA8948FCDLLO
+ _symbolic _____ 16MagnifierSupport20MAGOutputEventResultO
+ _symbolic _____ 2os6LoggerV
+ _symbolic _____ s5Int64V
+ _symbolic _____SgXw 16MagnifierSupport14MAGSoundPlayerC
+ _symbolic _____SgXw 16MagnifierSupport14MAGSoundPlayerC15PlaybackContext33_CDE6ABDDC869BE97E851EC6B16A9F876LLC
+ _symbolic _____SgXwz_Xx 16MagnifierSupport14MAGSoundPlayerC
+ _symbolic _____SgXwz_Xx 16MagnifierSupport14MAGSoundPlayerC15PlaybackContext33_CDE6ABDDC869BE97E851EC6B16A9F876LLC
+ _symbolic ______pSg So24OS_dispatch_source_timerP
+ _symbolic _____yAAyAAy__________G_____G_____y__________GG 7SwiftUI15ModifiedContentV AA4TextV AA14_PaddingLayoutV AA010_FlexFrameG0V AA34_InsettableBackgroundShapeModifierV AA5ColorV AA6CircleV
+ _symbolic _____yAAyAAy_____yAAy_____y_____y_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGGG_____y_____GGA8_y_____GG_____G 7SwiftUI15ModifiedContentV AA6ZStackV AA4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollF0V AA05TupleF0V AA6HStackV AA06_ShapeF0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0N18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingY0V AA6VStackV AA05EmptyF0V AA24_BackgroundStyleModifierV AA26_PreferenceWritingModifierV AA09PreferredW9SchemeKeyV AA8MaterialV AA14_OpacityEffectV
+ _symbolic _____yAAy__________G_____G 7SwiftUI15ModifiedContentV AA4TextV AA14_PaddingLayoutV AA010_FlexFrameG0V
+ _symbolic _____yAAy__________G_____yAAy_____ACGSgGG 7SwiftUI15ModifiedContentV 16MagnifierSupport30MAGLiveCameraViewRepresentableV AA14_OpacityEffectV AA16_OverlayModifierV AD010ContinuityhmI0V
+ _symbolic _____yAAy_____yAAy_____y_____y_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGGG_____y_____GGA8_y_____GG 7SwiftUI15ModifiedContentV AA6ZStackV AA4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollF0V AA05TupleF0V AA6HStackV AA06_ShapeF0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0N18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingY0V AA6VStackV AA05EmptyF0V AA24_BackgroundStyleModifierV AA26_PreferenceWritingModifierV AA09PreferredW9SchemeKeyV AA8MaterialV
+ _symbolic _____yScCy__________GG s23_ContiguousArrayStorageC 16MagnifierSupport20MAGOutputEventResultO s5NeverO
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 16MagnifierSupport14MAGSoundPlayerC15PlaybackOptionsO
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 16MagnifierSupport15MAGOutputEngineC16MAGInFlightEvent33_AC08A47FB9A23829AD598BCAA8948FCDLLV
+ _symbolic _____y__________G 7SwiftUI15ModifiedContentV AA4TextV AA14_PaddingLayoutV
+ _symbolic _____y__________G s18_DictionaryStorageC 16MagnifierSupport14MAGSoundPlayerC5SoundO AE06CachedG033_CDE6ABDDC869BE97E851EC6B16A9F876LLC
+ _symbolic _____y__________G s18_DictionaryStorageC 16MagnifierSupport14MAGSoundPlayerC5SoundO AE15PlaybackContext33_CDE6ABDDC869BE97E851EC6B16A9F876LLC
+ _symbolic _____y_______________yAbC_____GG 7SwiftUI13FillShapeViewV AA6CircleV AA5ColorV AA06StrokedE0V AA05EmptyE0V
+ _symbolic _____y___________pG s6ResultOsRi_zRi0_zrlE 16MagnifierSupport14MAGSoundPlayerC13PlaybackEventO s5ErrorP
+ _symbolic _____y___________pGIeghn_ s6ResultOsRi_zRi0_zrlE 16MagnifierSupport14MAGSoundPlayerC13PlaybackEventO s5ErrorP
+ _symbolic _____y___________pGIeghn_Sg s6ResultOsRi_zRi0_zrlE 16MagnifierSupport14MAGSoundPlayerC13PlaybackEventO s5ErrorP
+ _symbolic _____y___________y_____y_____y_____y_____yACy_____yAEyACy_____yAEyACy_____y__________G_____G_ACyACy_____ALG_____yAJSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAJGGG 7SwiftUI13_VariadicViewO4TreeV AA13_ZStackLayoutV AA15ModifiedContentV AA0D0PAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AkAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollD0V AA05TupleD0V AA6HStackV AA0F0V AA06_ShapeD0V AA6CircleV AA5ColorV AA06_FrameG0V AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0Q18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingG0V AA6VStackV AA05EmptyD0V AA24_BackgroundStyleModifierV
+ _symbolic _____y_____yAAyAAyAAy__________G_____yAAy_____ADGSgGG_____GG_____G 7SwiftUI15ModifiedContentV AA6ZStackV 16MagnifierSupport30MAGLiveCameraViewRepresentableV AA14_OpacityEffectV AA16_OverlayModifierV AF010ContinuityinJ0V AA012_HoverRegionO0V AA30_SafeAreaRegionsIgnoringLayoutV
+ _symbolic _____y_____yAAyAByAAyAAyAAy__________G_____yAAy_____ADGSgGG_____GG_____GGAOG 7SwiftUI15ModifiedContentV AA6ZStackV 16MagnifierSupport30MAGLiveCameraViewRepresentableV AA14_OpacityEffectV AA16_OverlayModifierV AF010ContinuityinJ0V AA012_HoverRegionO0V AA30_SafeAreaRegionsIgnoringLayoutV
+ _symbolic _____y_____yAAyAByAByABy__________G_____yABy_____ADGSgGG_____GG_____GG 7SwiftUI6ZStackV AA15ModifiedContentV 16MagnifierSupport30MAGLiveCameraViewRepresentableV AA14_OpacityEffectV AA16_OverlayModifierV AF010ContinuityinJ0V AA012_HoverRegionO0V AA30_SafeAreaRegionsIgnoringLayoutV
+ _symbolic _____y_____yAAy_____y_____y_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGGG_____y_____GG 7SwiftUI15ModifiedContentV AA6ZStackV AA4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollF0V AA05TupleF0V AA6HStackV AA06_ShapeF0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0N18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingY0V AA6VStackV AA05EmptyF0V AA24_BackgroundStyleModifierV AA26_PreferenceWritingModifierV AA09PreferredW9SchemeKeyV
+ _symbolic _____y_____yAByABy__________G_____yABy_____ADGSgGG_____GG 7SwiftUI6ZStackV AA15ModifiedContentV 16MagnifierSupport30MAGLiveCameraViewRepresentableV AA14_OpacityEffectV AA16_OverlayModifierV AF010ContinuityinJ0V AA012_HoverRegionO0V
+ _symbolic _____y_____y_____y__________GGG 7SwiftUI12CommandGroupV AA6ButtonV AA5LabelV AA4TextV AA5ImageV
+ _symbolic _____y_____y_____y_____y_____yAAy_____yACyAAy_____yACyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGG 7SwiftUI15ModifiedContentV AA4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AeAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollE0V AA05TupleE0V AA6HStackV AA6ZStackV AA06_ShapeE0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0M18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingY0V AA6VStackV AA05EmptyE0V AA24_BackgroundStyleModifierV
+ _symbolic _____y_____y_____y_____y_____y_____yABy_____yADyAByAAyADyABy_____y__________G_____G_AByABy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGGG 7SwiftUI6ZStackV AA15ModifiedContentV AA4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollF0V AA05TupleF0V AA6HStackV AA06_ShapeF0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0N18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingY0V AA6VStackV AA05EmptyF0V AA24_BackgroundStyleModifierV
+ _symbolic ySo7NSEventCc
+ _type_layout_string 16MagnifierSupport20MAGOutputEventHandleC5State33_AC08A47FB9A23829AD598BCAA8948FCDLLO
+ block_copy_helper.105
+ block_copy_helper.111
+ block_copy_helper.114
+ block_copy_helper.118
+ block_copy_helper.120
+ block_copy_helper.13
+ block_copy_helper.130
+ block_copy_helper.134
+ block_copy_helper.136
+ block_copy_helper.138
+ block_copy_helper.142
+ block_copy_helper.146
+ block_copy_helper.148
+ block_copy_helper.155
+ block_copy_helper.157
+ block_copy_helper.164
+ block_copy_helper.171
+ block_copy_helper.173
+ block_copy_helper.179
+ block_copy_helper.189
+ block_copy_helper.251
+ block_copy_helper.26
+ block_copy_helper.260
+ block_copy_helper.32
+ block_copy_helper.38
+ block_copy_helper.58
+ block_copy_helper.64
+ block_copy_helper.68
+ block_copy_helper.7
+ block_copy_helper.72
+ block_copy_helper.78
+ block_copy_helper.84
+ block_copy_helper.90
+ block_copy_helper.99
+ block_descriptor.101
+ block_descriptor.107
+ block_descriptor.113
+ block_descriptor.116
+ block_descriptor.120
+ block_descriptor.122
+ block_descriptor.132
+ block_descriptor.136
+ block_descriptor.138
+ block_descriptor.140
+ block_descriptor.144
+ block_descriptor.148
+ block_descriptor.15
+ block_descriptor.150
+ block_descriptor.157
+ block_descriptor.159
+ block_descriptor.166
+ block_descriptor.173
+ block_descriptor.175
+ block_descriptor.181
+ block_descriptor.191
+ block_descriptor.253
+ block_descriptor.262
+ block_descriptor.28
+ block_descriptor.34
+ block_descriptor.40
+ block_descriptor.60
+ block_descriptor.66
+ block_descriptor.70
+ block_descriptor.74
+ block_descriptor.80
+ block_descriptor.86
+ block_descriptor.9
+ block_descriptor.92
+ block_destroy_helper.100
+ block_destroy_helper.106
+ block_destroy_helper.112
+ block_destroy_helper.115
+ block_destroy_helper.119
+ block_destroy_helper.121
+ block_destroy_helper.131
+ block_destroy_helper.135
+ block_destroy_helper.137
+ block_destroy_helper.139
+ block_destroy_helper.14
+ block_destroy_helper.143
+ block_destroy_helper.147
+ block_destroy_helper.149
+ block_destroy_helper.156
+ block_destroy_helper.158
+ block_destroy_helper.165
+ block_destroy_helper.172
+ block_destroy_helper.174
+ block_destroy_helper.180
+ block_destroy_helper.190
+ block_destroy_helper.252
+ block_destroy_helper.261
+ block_destroy_helper.27
+ block_destroy_helper.33
+ block_destroy_helper.39
+ block_destroy_helper.59
+ block_destroy_helper.65
+ block_destroy_helper.69
+ block_destroy_helper.73
+ block_destroy_helper.79
+ block_destroy_helper.8
+ block_destroy_helper.85
+ block_destroy_helper.91
+ get_underlying_type_ref 7SwiftUI4ViewPAAEAcAE3tag_15includeOptionalQrqd___SbtSHRd__lFQOQr.1
+ get_underlying_type_ref 7SwiftUI4ViewPAAEAcAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQOQr.3
+ get_underlying_witness 7SwiftUI4ViewPAAEAcAE3tag_15includeOptionalQrqd___SbtSHRd__lFQOqd0__AaBHC.2
+ get_underlying_witness 7SwiftUI4ViewPAAEAcAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQOqd__AaBHC.4
+ get_witness_table 7SwiftUI12CommandGroupVyAA6ButtonVyAA5LabelVyAA4TextVAA5ImageVGGGAA8CommandsHPyHC.96
+ get_witness_table 7SwiftUI15ModifiedContentVyACyACyAA6ZStackVyACyAA4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQOyAgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQOyAA06ScrollF0VyAA05TupleF0VyACyAA6HStackVyAWyACyAEyAWyACyAA06_ShapeF0VyAA6CircleVAA5ColorVGAA12_FrameLayoutVG_ACyACyAA5ImageVA6_GAA30_EnvironmentKeyWritingModifierVyA3_SgGGtGGAA0N18AttachmentModifierVG_AA4TextVAA6SpacerV16MagnifierSupport18TextCollapseButtonVtGGAA08_PaddingY0VG_AA6VStackVyAA05EmptyF0VGtGG_Qo__Qo_AA24_BackgroundStyleModifierVyA3_GGGAA26_PreferenceWritingModifierVyAA09PreferredW9SchemeKeyVGGA43_yAA8MaterialVGGAA14_OpacityEffectVGAaFHPA56_AaFHPA52_AaFHPA46_AaFHPyHC_A51_AA0F8ModifierHPyHCHC_A55_AAA60_HPyHCHC_A58_AAA60_HPyHCHC.2
+ keypath_set.15Tm
+ keypath_set.162Tm
+ keypath_set.39Tm
+ objectdestroy.116Tm
+ objectdestroy.155Tm
+ objectdestroy.225Tm
+ objectdestroy.24Tm
+ objectdestroy.56Tm
+ objectdestroy.5Tm
- -[ToneGenerator configureAudioEngineWithError:]
- -[ToneGenerator configureHapticPlayerWithVolume:duration:error:]
- -[ToneGenerator configurePlayerWithPitchFactor:leftBalance:rightBalance:volume:loop:]
- -[ToneGenerator configurePlayerWithPitchFactor:leftBalance:rightBalance:volume:loop:].cold.1
- -[ToneGenerator configurePlayerWithPitchFactor:leftBalance:rightBalance:volume:loop:].cold.2
- -[ToneGenerator playHapticsWithVolume:pulseDuration:]
- -[ToneGenerator playOnePulse]
- -[ToneGenerator playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]
- GCC_except_table19
- GCC_except_table32
- GCC_except_table35
- _OBJC_CLASS_$_AVAudioUnitDelay
- _OBJC_CLASS_$_AVAudioUnitEQ
- _OBJC_CLASS_$_AVAudioUnitEQFilterParameters
- _OBJC_CLASS_$_AVAudioUnitTimePitch
- __37-[ToneGenerator setUseSoundFeedback:]_block_invoke.2
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.4
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.4.cold.1
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.5
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.5.cold.1
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.5.cold.2
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.5.cold.3
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.5.cold.4
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.5.cold.5
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.9
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.9.cold.1
- __38-[ToneGenerator setUseHapticFeedback:]_block_invoke.cold.2
- __53-[ToneGenerator playHapticsWithVolume:pulseDuration:]_block_invoke.cold.1
- __53-[ToneGenerator playHapticsWithVolume:pulseDuration:]_block_invoke.cold.2
- __53-[ToneGenerator playHapticsWithVolume:pulseDuration:]_block_invoke.cold.3
- __79-[ToneGenerator playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]_block_invoke.30
- __79-[ToneGenerator playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]_block_invoke.cold.1
- __79-[ToneGenerator playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]_block_invoke.cold.2
- __88-[MagnifierAssetsManager assetController:didFinishRefreshingAssets:wasSuccessful:error:]_block_invoke.296
- ___53-[ToneGenerator playHapticsWithVolume:pulseDuration:]_block_invoke
- ___79-[ToneGenerator playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:]_block_invoke
- ___block_descriptor_40_e8_32s_e5_v8?0l
- ___swift_destroy_boxed_opaque_existential_1Tm
- ___swift_memcpy208_8
- ___swift_memcpy34_8
- __block_literal_global.312
- __block_literal_global.322
- _associated conformance 16MagnifierSupport10MAGMessageVSHAASQ
- _associated conformance 16MagnifierSupport14VQAMessageCellV7SwiftUI4ViewAA4BodyAdEP_AdE
- _associated conformance 16MagnifierSupport16MAGMessageSenderOSHAASQ
- _associated conformance 16MagnifierSupport20MAGVQATranscriptViewV7SwiftUI0D0AA4BodyAdEP_AdE
- _associated conformance 16MagnifierSupport24TranscriptCollapseButtonV7SwiftUI4ViewAA4BodyAdEP_AdE
- _objc_msgSend$configureAudioEngineWithError:
- _objc_msgSend$configureHapticPlayerWithVolume:duration:error:
- _objc_msgSend$configurePlayerWithPitchFactor:leftBalance:rightBalance:volume:loop:
- _objc_msgSend$playHapticsWithVolume:pulseDuration:
- _objc_msgSend$playOnePulse
- _objc_msgSend$playSoundWithPitchFactor:leftBalance:rightBalance:volume:loop:
- _swift_unexpectedError
- _swift_unknownObjectRelease_n
- _symbolic SDy_____So16AVAudioPCMBufferCG 16MagnifierSupport14MAGSoundEffectO
- _symbolic Say_____G 16MagnifierSupport10MAGMessageV
- _symbolic Say_____G 16MagnifierSupport14MAGOutputEventV
- _symbolic SdyYbc
- _symbolic SfyYbc
- _symbolic Si6offset______7elementtSg 16MagnifierSupport17DetectedTextBlockV
- _symbolic So16AVAudioUnitDelayC
- _symbolic So20AVAudioUnitTimePitchC
- _symbolic _____ 16MagnifierSupport10MAGMessageV
- _symbolic _____ 16MagnifierSupport14MAGAudioHandleV
- _symbolic _____ 16MagnifierSupport14VQAMessageCellV
- _symbolic _____ 16MagnifierSupport16MAGMessageSenderO
- _symbolic _____ 16MagnifierSupport20MAGVQATranscriptViewV
- _symbolic _____ 16MagnifierSupport24TranscriptCollapseButtonV
- _symbolic _____Sg 16MagnifierSupport14MAGAudioHandleV
- _symbolic _____SgXw 16MagnifierSupport15MAGOutputEngineC
- _symbolic _____SgXwz_Xx 16MagnifierSupport15MAGOutputEngineC
- _symbolic ___________t 7SwiftUI6SpacerV 16MagnifierSupport24TranscriptCollapseButtonV
- _symbolic ______ypt So21NSAttributedStringKeya
- _symbolic _____yAAyAAyAAyAAy__________G_____y_____SgGGAEy_____SgGG_____G_____G 7SwiftUI15ModifiedContentV AA4TextV AA16_FlexFrameLayoutV AA30_EnvironmentKeyWritingModifierV AA4FontV AA5ColorV AA023AccessibilityAttachmentL0V AA08_PaddingH0V
- _symbolic _____yAAyAAyAAy__________G_____y_____SgGGAEy_____SgGG_____G 7SwiftUI15ModifiedContentV AA4TextV AA16_FlexFrameLayoutV AA30_EnvironmentKeyWritingModifierV AA4FontV AA5ColorV AA023AccessibilityAttachmentL0V
- _symbolic _____yAAyAAyAAy_____yAAy_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G___________tGG_____GSg_AAy_____y_____ySay_____GA3_AAyAAy__________GAZGGGAZGtGG_____yAHGGG_____y_____GGA14_y_____GG_____G_____yA1_yADyAEyADyAW______tGG_AWtGGGG 7SwiftUI15ModifiedContentV AA6ZStackV AA10ScrollViewV AA05TupleG0V AA6HStackV AA06_ShapeG0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentS0V AA4TextV AA6SpacerV AA08_PaddingN0V AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV A8_14VQAMessageCellV AA05_FlexmN0V AA016_BackgroundStyleS0V AA011_PreferencerS0V AA09Preferredl6SchemeQ0V AA8MaterialV AA14_OpacityEffectV AA08_OverlayS0V A8_24TranscriptCollapseButtonV
- _symbolic _____yAAyAAy__________G_____y_____SgGGAEy_____SgGG 7SwiftUI15ModifiedContentV AA4TextV AA16_FlexFrameLayoutV AA30_EnvironmentKeyWritingModifierV AA4FontV AA5ColorV
- _symbolic _____yAAyAAy_____yAAy_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G___________tGG_____GSg_AAy_____y_____ySay_____GA3_AAyAAy__________GAZGGGAZGtGG_____yAHGGG_____y_____GGA14_y_____GG_____G 7SwiftUI15ModifiedContentV AA6ZStackV AA10ScrollViewV AA05TupleG0V AA6HStackV AA06_ShapeG0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentS0V AA4TextV AA6SpacerV AA08_PaddingN0V AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV A8_14VQAMessageCellV AA05_FlexmN0V AA016_BackgroundStyleS0V AA011_PreferencerS0V AA09Preferredl6SchemeQ0V AA8MaterialV AA14_OpacityEffectV
- _symbolic _____yAAyAAy_____yAAy_____y_____y_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGGG_____y_____GGA8_y_____GG_____G 7SwiftUI15ModifiedContentV AA6ZStackV AA4ViewPAAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQO AgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollF0V AA05TupleF0V AA6HStackV AA06_ShapeF0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0O18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingZ0V AA6VStackV AA05EmptyF0V AA24_BackgroundStyleModifierV AA26_PreferenceWritingModifierV AA09PreferredX9SchemeKeyV AA8MaterialV AA14_OpacityEffectV
- _symbolic _____yAAy__________G_____G 7SwiftUI15ModifiedContentV 16MagnifierSupport14VQAMessageCellV AA16_FlexFrameLayoutV AA08_PaddingK0V
- _symbolic _____yAAy__________G_____y_____SgGG 7SwiftUI15ModifiedContentV AA4TextV AA16_FlexFrameLayoutV AA30_EnvironmentKeyWritingModifierV AA4FontV
- _symbolic _____yAAy_____yAAy_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G___________tGG_____GSg_AAy_____y_____ySay_____GA3_AAyAAy__________GAZGGGAZGtGG_____yAHGGG_____y_____GGA14_y_____GG 7SwiftUI15ModifiedContentV AA6ZStackV AA10ScrollViewV AA05TupleG0V AA6HStackV AA06_ShapeG0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentS0V AA4TextV AA6SpacerV AA08_PaddingN0V AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV A8_14VQAMessageCellV AA05_FlexmN0V AA016_BackgroundStyleS0V AA011_PreferencerS0V AA09Preferredl6SchemeQ0V AA8MaterialV
- _symbolic _____yAAy_____yAAy_____y_____y_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGGG_____y_____GGA8_y_____GG 7SwiftUI15ModifiedContentV AA6ZStackV AA4ViewPAAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQO AgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollF0V AA05TupleF0V AA6HStackV AA06_ShapeF0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0O18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingZ0V AA6VStackV AA05EmptyF0V AA24_BackgroundStyleModifierV AA26_PreferenceWritingModifierV AA09PreferredX9SchemeKeyV AA8MaterialV
- _symbolic _____ySay_____GG 7SwiftUI5StateV 16MagnifierSupport10MAGMessageV
- _symbolic _____y_____G s23_ContiguousArrayStorageC 16MagnifierSupport14MAGOutputEventV
- _symbolic _____y_____G s23_ContiguousArrayStorageC 7SwiftUI14EventModifiersV
- _symbolic _____y_____G s23_ContiguousArrayStorageC 7SwiftUI4EdgeO3SetV
- _symbolic _____y_____So16AVAudioPCMBufferCG s18_DictionaryStorageC 16MagnifierSupport14MAGSoundEffectO
- _symbolic _____y__________G 7SwiftUI15ModifiedContentV 16MagnifierSupport14VQAMessageCellV AA16_FlexFrameLayoutV
- _symbolic _____y_______________G 7SwiftUI15StrokeShapeViewV AA16RoundedRectangleV AA5ColorV AA05EmptyE0V
- _symbolic _____y___________ySay_____GAD_____yAFy__________G_____GGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA7ForEachV 16MagnifierSupport10MAGMessageV AA15ModifiedContentV AJ14VQAMessageCellV AA010_FlexFrameG0V AA08_PaddingG0V
- _symbolic _____y___________y___________tGG 7SwiftUI13_VariadicViewO4TreeV AA13_HStackLayoutV AA05TupleD0V AA6SpacerV 16MagnifierSupport24TranscriptCollapseButtonV
- _symbolic _____y___________y_____yACy___________tGG_AEtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA6HStackV AA6SpacerV 16MagnifierSupport24TranscriptCollapseButtonV
- _symbolic _____y___________y_____y_____yACyADy_____y__________G_____G_ADyADy_____AJG_____yAHSgGGtGG_____G___________tGG 7SwiftUI13_VariadicViewO4TreeV AA13_HStackLayoutV AA05TupleD0V AA15ModifiedContentV AA6ZStackV AA06_ShapeD0V AA6CircleV AA5ColorV AA06_FrameG0V AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentT0V AA4TextV AA6SpacerV
- _symbolic _____y___________y_____y_____yACy_____yAEyACy_____yAEyACy_____y__________G_____G_ACyACy_____ALG_____yAJSgGGtGG_____G___________tGG_____GSg_ACy_____y_____ySay_____GA5_ACyACy__________GA0_GGGA0_GtGG_____yAJGGG 7SwiftUI13_VariadicViewO4TreeV AA13_ZStackLayoutV AA15ModifiedContentV AA06ScrollD0V AA05TupleD0V AA6HStackV AA0F0V AA06_ShapeD0V AA6CircleV AA5ColorV AA06_FrameG0V AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentU0V AA4TextV AA6SpacerV AA08_PaddingG0V AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV A14_14VQAMessageCellV AA05_FlexpG0V AA016_BackgroundStyleU0V
- _symbolic _____y___________y_____y_____y_____y_____yACy_____yAEyACy_____yAEyACy_____y__________G_____G_ACyACy_____ALG_____yAJSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAJGGG 7SwiftUI13_VariadicViewO4TreeV AA13_ZStackLayoutV AA15ModifiedContentV AA0D0PAAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQO AkAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollD0V AA05TupleD0V AA6HStackV AA0F0V AA06_ShapeD0V AA6CircleV AA5ColorV AA06_FrameG0V AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0R18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingG0V AA6VStackV AA05EmptyD0V AA24_BackgroundStyleModifierV
- _symbolic _____y_____yAAy_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G___________tGG_____GSg_AAy_____y_____ySay_____GA3_AAyAAy__________GAZGGGAZGtGG_____yAHGGG_____y_____GG 7SwiftUI15ModifiedContentV AA6ZStackV AA10ScrollViewV AA05TupleG0V AA6HStackV AA06_ShapeG0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentS0V AA4TextV AA6SpacerV AA08_PaddingN0V AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV A8_14VQAMessageCellV AA05_FlexmN0V AA016_BackgroundStyleS0V AA011_PreferencerS0V AA09Preferredl6SchemeQ0V
- _symbolic _____y_____yAAy_____y_____y_____y_____yAAy_____yADyAAyAByADyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGGG_____y_____GG 7SwiftUI15ModifiedContentV AA6ZStackV AA4ViewPAAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQO AgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollF0V AA05TupleF0V AA6HStackV AA06_ShapeF0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0O18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingZ0V AA6VStackV AA05EmptyF0V AA24_BackgroundStyleModifierV AA26_PreferenceWritingModifierV AA09PreferredX9SchemeKeyV
- _symbolic _____y_____y_____GG 7SwiftUI12CommandGroupV AA6ButtonV AA4TextV
- _symbolic _____y_____y_____G_Qo_ 7SwiftUI4ViewPAAE16keyboardShortcut_9modifiersQrAA13KeyEquivalentV_AA14EventModifiersVtFQO AA6ButtonV AA4TextV
- _symbolic _____y_____y______Qo___________y_____y_____y_____yAHy_____yADG_____G_____G_AHyAIyAHy__________GGAMGtGG_____yAFyAGyAFyAGyAHyAIyAHyAFyAHyAFyAHyAHyAHy__________G_____yAHy_____AWGSgGG_____GGAMGGAMGGAMG_AFyAHy_____AWGGtGG_AHyAHy_____AWG_____y_____SgGGtGG______y______Qo_Qo_GG 7SwiftUI19NavigationSplitViewV AA0E0PAAE010navigationdE11ColumnWidthyQr12CoreGraphics7CGFloatVFQO 16MagnifierSupport07SidebarE0V AA05EmptyE0V AA19_ConditionalContentV AA6ZStackV AA05TupleE0V AA08ModifiedQ0V AJ029MAGWrappingNonScrollingScrollE0V AA16_FlexFrameLayoutV AA30_SafeAreaRegionsIgnoringLayoutV AJ021PrimaryErrorConditionE0V AJ014errorConditionE9ModifiersV AeAE7toolbar7contentQrqd__yXE_tAA07ToolbarQ0Rd__lFQO AJ013MAGLiveCameraE13RepresentableV AA14_OpacityEffectV AA16_OverlayModifierV AJ023ContinuityCameraOverlayE0V AA20_HoverRegionModifierV AJ026PerspectiveTransformBannerE0V AJ06ReaderE0V AA30_EnvironmentKeyWritingModifierV 23AccessibilityReaderData30AXRTextFormatterPresetsManagerC AA07ToolbarQ7BuilderV10buildBlockyQrxAAA7_RzlFZQO AJ013WindowToolbarQ0V
- _symbolic _____y_____y___________tGG 7SwiftUI6HStackV AA9TupleViewV AA6SpacerV 16MagnifierSupport24TranscriptCollapseButtonV
- _symbolic _____y_____y___________tGG_ACt 7SwiftUI6HStackV AA9TupleViewV AA6SpacerV 16MagnifierSupport24TranscriptCollapseButtonV
- _symbolic _____y_____y_____yAAyABy_____yAAyABy_____y__________G_____G_AByABy_____AIG_____yAGSgGGtGG_____G___________tGG_____GSg_ABy_____y_____ySay_____GA2_AByABy__________GAYGGGAYGtG 7SwiftUI9TupleViewV AA15ModifiedContentV AA6HStackV AA6ZStackV AA06_ShapeD0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentR0V AA4TextV AA6SpacerV AA08_PaddingM0V AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV A6_14VQAMessageCellV AA05_FlexlM0V
- _symbolic _____y_____y_____yAAy_____yACyAAy_____yACyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G___________tGG_____GSg_AAy_____y_____ySay_____GA3_AAyAAy__________GAZGGGAZGtGG_____yAHGG 7SwiftUI15ModifiedContentV AA10ScrollViewV AA05TupleF0V AA6HStackV AA6ZStackV AA06_ShapeF0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentS0V AA4TextV AA6SpacerV AA08_PaddingN0V AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV A8_14VQAMessageCellV AA05_FlexmN0V AA016_BackgroundStyleS0V
- _symbolic _____y_____y_____yAAy_____yACyAAy_____y__________G_____G_AAyAAy_____AIG_____yAGSgGGtGG_____G___________tGG_____G 7SwiftUI15ModifiedContentV AA6HStackV AA9TupleViewV AA6ZStackV AA06_ShapeG0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentR0V AA4TextV AA6SpacerV AA08_PaddingM0V
- _symbolic _____y_____y_____yAAy_____yACyAAy_____y__________G_____G_AAyAAy_____AIG_____yAGSgGGtGG_____G___________tGG_____GSg 7SwiftUI15ModifiedContentV AA6HStackV AA9TupleViewV AA6ZStackV AA06_ShapeG0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentR0V AA4TextV AA6SpacerV AA08_PaddingM0V
- _symbolic _____y_____y_____yAAy_____yACyAAy_____y__________G_____G_AAyAAy_____AIG_____yAGSgGGtGG_____G___________tGG_____GSg_AAy_____y_____ySay_____GA2_AAyAAy__________GAYGGGAYGt 7SwiftUI15ModifiedContentV AA6HStackV AA9TupleViewV AA6ZStackV AA06_ShapeG0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentR0V AA4TextV AA6SpacerV AA08_PaddingM0V AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV A6_14VQAMessageCellV AA05_FlexlM0V
- _symbolic _____y_____y_____yAAy_____y__________G_____G_AAyAAy_____AHG_____yAFSgGGtGG_____G___________t 7SwiftUI15ModifiedContentV AA6ZStackV AA9TupleViewV AA06_ShapeG0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentQ0V AA4TextV AA6SpacerV
- _symbolic _____y_____y_____ySay_____GAdAyAAy__________G_____GGGAIG 7SwiftUI15ModifiedContentV AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV AH14VQAMessageCellV AA16_FlexFrameLayoutV AA08_PaddingO0V
- _symbolic _____y_____y_____y_____yAAyAAy_____y_____yAAy__________G_AAyAAy_____AEGAEGSgtGG_____yAAy_____y__________G_____GGG_____y_____GG_____G_ACy_____yA_G_AGtGQo_______SgQo__ACy_____y_____ySo7NSImageCGA10___________G______y_____yAG_____GGtGQo_ 7SwiftUI4ViewPAAE11contextMenu9menuItemsQrqd__yXE_tAaBRd__lFQO AcAE8onChange2of7initial_Qrqd___SbyyctSQRd__lFQO AcAE18accessibilityLabel7contentQrqd__AA018PlaceholderContentC0VyxGXE_tAaBRd__lFQO AA08ModifiedP0V AA6VStackV AA05TupleC0V 16MagnifierSupport014ThumbnailImageC0V AA14_PaddingLayoutV AA4TextV AA19_BackgroundModifierV AA06_ShapeC0V AA16RoundedRectangleV AA5ColorV AA14_OpacityEffectV AA16_OverlayModifierV AT10TapHandler33_BC1A90A7FD25047758FF72DFF6477220LLV AA25_AppearanceActionModifierV AL AT7MAGPageV AA9ShareLinkV s15CollectionOfOneV s5NeverO AA016DefaultShareLinkM0V AA6ButtonV AA0M0V AA0W0V
- _symbolic _____y_____y_____y_____yAAy_____yACyAAy_____yACyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo______G 7SwiftUI15ModifiedContentV AA4ViewPAAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollE0V AA05TupleE0V AA6HStackV AA6ZStackV AA06_ShapeE0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0h10AttachmentY0V AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingT0V AA6VStackV AA05EmptyE0V AA05_TaskY0V
- _symbolic _____y_____y_____y_____yABy_____yADyAByAAyADyABy_____y__________G_____G_AByABy_____AJG_____yAHSgGGtGG_____G___________tGG_____GSg_ABy_____y_____ySay_____GA3_AByABy__________GAZGGGAZGtGG_____yAHGGG 7SwiftUI6ZStackV AA15ModifiedContentV AA10ScrollViewV AA05TupleG0V AA6HStackV AA06_ShapeG0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA023AccessibilityAttachmentS0V AA4TextV AA6SpacerV AA08_PaddingN0V AA6VStackV AA7ForEachV 16MagnifierSupport10MAGMessageV A8_14VQAMessageCellV AA05_FlexmN0V AA016_BackgroundStyleS0V
- _symbolic _____y_____y_____y_____yACy___________tGG_AEtGGG 7SwiftUI16_OverlayModifierV AA6VStackV AA9TupleViewV AA6HStackV AA6SpacerV 16MagnifierSupport24TranscriptCollapseButtonV
- _symbolic _____y_____y_____y_____y__________yAC_____GG_____G______Qo__AJQo_ 7SwiftUI4ViewPAAE8onChange2of7initial_Qrqd___Sbyqd___qd__tctSQRd__lFQO AcAEAdeF_Qrqd___Sbyqd___qd__tctSQRd__lFQO AA15ModifiedContentV AA6SliderV AA4TextV AA5LabelV AA5ImageV AA25_AppearanceActionModifierV 12CoreGraphics7CGFloatV
- _symbolic _____y_____y_____y_____y_____yAAy_____yACyAAy_____yACyAAy_____y__________G_____G_AAyAAy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGG 7SwiftUI15ModifiedContentV AA4ViewPAAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQO AeAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollE0V AA05TupleE0V AA6HStackV AA6ZStackV AA06_ShapeE0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0N18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingZ0V AA6VStackV AA05EmptyE0V AA24_BackgroundStyleModifierV
- _symbolic _____y_____y_____y_____y_____y__________y_____GG_Qo_G______Qo__Qo_ 7SwiftUI4ViewPAAE9focusableyQrSbFQO AcAE11buttonStyleyQrqd__AA015PrimitiveButtonF0Rd__lFQO AA0H0V AcAEADyQrSbFQO AA15ModifiedContentV 16MagnifierSupport015FilterThumbnailC0030_948395B0D4E98868A17ED4C2820A5O1DLLV AA20_MaskAlignmentEffectV AA16RoundedRectangleV AA010BorderlesshF0V
- _symbolic _____y_____y_____y_____y_____y_____yAByACy_____yAByACy_____y__________G_____G_ACyACy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo_ 7SwiftUI4ViewPAAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQO AcAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollC0V AA05TupleC0V AA15ModifiedContentV AA6HStackV AA6ZStackV AA06_ShapeC0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0L18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingZ0V AA6VStackV AA05EmptyC0V
- _symbolic _____y_____y_____y_____y_____y_____yABy_____yADyAByAAyADyABy_____y__________G_____G_AByABy_____AJG_____yAHSgGGtGG_____G________________tGG_____G______y_____GtGG_Qo__Qo______yAHGGG 7SwiftUI6ZStackV AA15ModifiedContentV AA4ViewPAAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQO AgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQO AA06ScrollF0V AA05TupleF0V AA6HStackV AA06_ShapeF0V AA6CircleV AA5ColorV AA12_FrameLayoutV AA5ImageV AA30_EnvironmentKeyWritingModifierV AA0O18AttachmentModifierV AA4TextV AA6SpacerV 16MagnifierSupport18TextCollapseButtonV AA08_PaddingZ0V AA6VStackV AA05EmptyF0V AA24_BackgroundStyleModifierV
- _symbolic _____y_____ypG s18_DictionaryStorageC So21NSAttributedStringKeya
- _symbolic ySdYbc
- _symbolic ySfYbc
- _symbolic yyYbc
- _type_layout_string 16MagnifierSupport14MAGAudioHandleV
- _type_layout_string 16MagnifierSupport14VQAMessageCellV
- _type_layout_string 16MagnifierSupport20MAGVQATranscriptViewV
- block_copy_helper.117
- block_copy_helper.135
- block_copy_helper.141
- block_copy_helper.147
- block_copy_helper.154
- block_copy_helper.163
- block_copy_helper.172
- block_copy_helper.184
- block_copy_helper.196
- block_copy_helper.204
- block_copy_helper.25
- block_copy_helper.250
- block_copy_helper.259
- block_copy_helper.31
- block_copy_helper.37
- block_copy_helper.59
- block_copy_helper.65
- block_descriptor.119
- block_descriptor.137
- block_descriptor.143
- block_descriptor.149
- block_descriptor.156
- block_descriptor.165
- block_descriptor.174
- block_descriptor.186
- block_descriptor.198
- block_descriptor.206
- block_descriptor.252
- block_descriptor.261
- block_descriptor.27
- block_descriptor.33
- block_descriptor.39
- block_descriptor.61
- block_descriptor.67
- block_destroy_helper.118
- block_destroy_helper.136
- block_destroy_helper.142
- block_destroy_helper.148
- block_destroy_helper.155
- block_destroy_helper.164
- block_destroy_helper.173
- block_destroy_helper.185
- block_destroy_helper.197
- block_destroy_helper.205
- block_destroy_helper.251
- block_destroy_helper.26
- block_destroy_helper.260
- block_destroy_helper.32
- block_destroy_helper.38
- block_destroy_helper.60
- block_destroy_helper.66
- get_underlying_type_ref 7SwiftUI4ViewPAAEAcAE3tag_15includeOptionalQrqd___SbtSHRd__lFQOQr.89
- get_underlying_type_ref 7SwiftUI4ViewPAAEAcAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQOQr.91
- get_underlying_witness 7SwiftUI4ViewPAAEAcAE3tag_15includeOptionalQrqd___SbtSHRd__lFQOqd0__AaBHC.90
- get_underlying_witness 7SwiftUI4ViewPAAEAcAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQOqd__AaBHC.92
- get_witness_table 7SwiftUI12CommandGroupVyAA6ButtonVyAA4TextVGGAA8CommandsHPyHC.96
- get_witness_table 7SwiftUI15ModifiedContentVyACyACyAA6ZStackVyACyAA4ViewPAAE4task4name8priority4file4line6actionQrSSSg_ScPSSSiyyYaYAcntFQOyAgAE20accessibilityFocusedyQrAA23AccessibilityFocusStateV7BindingVySb_GFQOyAA06ScrollF0VyAA05TupleF0VyACyAA6HStackVyAXyACyAEyAXyACyAA06_ShapeF0VyAA6CircleVAA5ColorVGAA12_FrameLayoutVG_ACyACyAA5ImageVA7_GAA30_EnvironmentKeyWritingModifierVyA4_SgGGtGGAA0O18AttachmentModifierVG_AA4TextVAA6SpacerV16MagnifierSupport18TextCollapseButtonVtGGAA08_PaddingZ0VG_AA6VStackVyAA05EmptyF0VGtGG_Qo__Qo_AA24_BackgroundStyleModifierVyA4_GGGAA26_PreferenceWritingModifierVyAA09PreferredX9SchemeKeyVGGA44_yAA8MaterialVGGAA14_OpacityEffectVGAaFHPA57_AaFHPA53_AaFHPA47_AaFHPyHC_A52_AA0F8ModifierHPyHCHC_A56_AAA61_HPyHCHC_A59_AAA61_HPyHCHC.2
- get_witness_table 7SwiftUI15ModifiedContentVyACyACyACyAA6ZStackVyACyAA10ScrollViewVyAA05TupleG0VyACyAA6HStackVyAIyACyAEyAIyACyAA06_ShapeG0VyAA6CircleVAA5ColorVGAA12_FrameLayoutVG_ACyACyAA5ImageVATGAA30_EnvironmentKeyWritingModifierVyAQSgGGtGGAA023AccessibilityAttachmentS0VG_AA4TextVAA6SpacerVtGGAA08_PaddingN0VGSg_ACyAA6VStackVyAA7ForEachVySay16MagnifierSupport10MAGMessageVGA23_ACyACyA21_14VQAMessageCellVAA05_FlexmN0VGA14_GGGA14_GtGGAA016_BackgroundStyleS0VyAQGGGAA011_PreferencerS0VyAA09Preferredl6SchemeQ0VGGA37_yAA8MaterialVGGAA14_OpacityEffectVGAA08_OverlayS0VyA18_yAIyAKyAIyA10__A21_24TranscriptCollapseButtonVtGG_A10_tGGGGAA0G0HPA53_AAA64_HPA50_AAA64_HPA46_AAA64_HPA40_AAA64_HPyHC_A45_AA0gS0HPyHCHC_A49_AAA65_HPyHCHC_A52_AAA65_HPyHCHC_A62_AAA65_HPyHCHC.11
- get_witness_table 7SwiftUI15ModifiedContentVyACyACyACyACyAA4TextVAA16_FlexFrameLayoutVGAA30_EnvironmentKeyWritingModifierVyAA4FontVSgGGAJyAA5ColorVSgGGAA023AccessibilityAttachmentL0VGAA08_PaddingH0VGAA4ViewHPAwAA_HPAtAA_HPAoAA_HPAhAA_HPAeAA_HPyHC_AgA0rL0HPyHCHC_AnAA0_HPyHCHC_AsAA0_HPyHCHC_AvAA0_HPyHCHC_AyAA0_HPyHCHC.38
- get_witness_table 7SwiftUI6VStackVyAA15ModifiedContentVyAA6HStackVyAA4ViewPAAE023accessibilityShowsLargeE6VieweryQrqd__yXEAaHRd__lFQOyAEyAiAE11buttonStyleyQrqd__AA015PrimitiveButtonM0Rd__lFQOyAEyAEyAA0O0VyAA6ZStackVyAA05TupleG0VyAEyAA06_ShapeG0VyAA6CircleVAA5ColorVGAA12_FrameLayoutVG_AiAE10fontWeightyQrAA4FontV0X0VSgFQOyAEyAEyAA5ImageVA_GAA30_EnvironmentKeyWritingModifierVyAXSgGG_Qo_tGGGAA011_BackgroundM8ModifierVyAXGGAA31AccessibilityAttachmentModifierVG_AA010BorderlessoM0VQo_AA01_eR12KindModifierVyAVGG_ACyARyA8__AA4TextVtGGQo_GAA08_PaddingV0VGGAaHHPyHC.39
- keypath_set.16Tm
- keypath_set.188Tm
- objectdestroy.104Tm
- objectdestroy.119Tm
- objectdestroy.224Tm
- objectdestroy.23Tm
- objectdestroy.57Tm

```
