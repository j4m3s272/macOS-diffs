## AVFCore

> `/System/Library/PrivateFrameworks/AVFCore.framework/Versions/A/AVFCore`

```diff

-2405.7.1.0.0
-  __TEXT.__text: 0x1ac720
-  __TEXT.__auth_stubs: 0x3980
-  __TEXT.__objc_methlist: 0x1b014
-  __TEXT.__const: 0x1f0c
-  __TEXT.__gcc_except_tab: 0x6710
-  __TEXT.__cstring: 0x249e1
-  __TEXT.__oslogstring: 0x3e3a
+2410.24.5.1.0
+  __TEXT.__text: 0x1ab6a4
+  __TEXT.__auth_stubs: 0x3a10
+  __TEXT.__objc_methlist: 0x1b3f4
+  __TEXT.__const: 0x1f1c
+  __TEXT.__gcc_except_tab: 0x67f0
+  __TEXT.__cstring: 0x24cab
+  __TEXT.__oslogstring: 0x417d
   __TEXT.__ustring: 0x18
   __TEXT.__swift5_typeref: 0x422
   __TEXT.__constg_swiftt: 0x290

   __TEXT.__swift5_proto: 0x6c
   __TEXT.__swift5_types: 0x48
   __TEXT.__swift5_capture: 0x60
-  __TEXT.__unwind_info: 0x9270
-  __TEXT.__objc_classname: 0x5f4a
-  __TEXT.__objc_methname: 0x36002
-  __TEXT.__objc_methtype: 0x9f95
-  __TEXT.__objc_stubs: 0x1ff60
-  __DATA_CONST.__got: 0x4510
-  __DATA_CONST.__const: 0x3228
-  __DATA_CONST.__objc_classlist: 0x11d0
+  __TEXT.__unwind_info: 0x94c8
+  __TEXT.__objc_classname: 0x60ed
+  __TEXT.__objc_methname: 0x36a96
+  __TEXT.__objc_methtype: 0xa0c5
+  __TEXT.__objc_stubs: 0x206e0
+  __DATA_CONST.__got: 0x4590
+  __DATA_CONST.__const: 0x3218
+  __DATA_CONST.__objc_classlist: 0x11f0
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x1d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xaa20
+  __DATA_CONST.__objc_selrefs: 0xabf0
   __DATA_CONST.__objc_protorefs: 0x50
-  __DATA_CONST.__objc_superrefs: 0xd20
+  __DATA_CONST.__objc_superrefs: 0xd40
   __DATA_CONST.__objc_arraydata: 0x300
-  __AUTH_CONST.__auth_got: 0x1cd0
+  __AUTH_CONST.__auth_got: 0x1d18
   __AUTH_CONST.__auth_ptr: 0x110
-  __AUTH_CONST.__const: 0x3a50
-  __AUTH_CONST.__cfstring: 0x19940
-  __AUTH_CONST.__objc_const: 0x30a78
+  __AUTH_CONST.__const: 0x3b10
+  __AUTH_CONST.__cfstring: 0x19bc0
+  __AUTH_CONST.__objc_const: 0x31398
   __AUTH_CONST.__objc_intobj: 0x258
-  __AUTH_CONST.__objc_doubleobj: 0x20
+  __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH_CONST.__objc_arrayobj: 0x348
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x7c90
+  __AUTH.__objc_data: 0x7dd0
   __AUTH.__data: 0x1d8
-  __DATA.__objc_ivar: 0x2578
+  __DATA.__objc_ivar: 0x2620
   __DATA.__data: 0x1740
   __DATA.__crash_info: 0x148
   __DATA.__common: 0x160

   __DATA_DIRTY.__objc_data: 0x3610
   __DATA_DIRTY.__data: 0x8
   __DATA_DIRTY.__common: 0x1a0
-  __DATA_DIRTY.__bss: 0x168
+  __DATA_DIRTY.__bss: 0x170
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVRouting.framework/Versions/A/AVRouting
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /System/Library/Frameworks/CoreVideo.framework/Versions/A/CoreVideo
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
+  - /System/Library/Frameworks/MediaAccessibility.framework/Versions/A/MediaAccessibility
   - /System/Library/Frameworks/MediaToolbox.framework/Versions/A/MediaToolbox
   - /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore
   - /System/Library/Frameworks/Security.framework/Versions/A/Security

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 13E04ED7-A70A-3F63-919F-96EC2A1BEADB
-  Functions: 11361
-  Symbols:   27666
+  UUID: 37D9A2FB-87BB-356F-B543-4E00C1844176
+  Functions: 11557
+  Symbols:   28067
   CStrings:  0
 
Symbols:
+ +[AVCaptionRenderer(AVCaptionRenderer_CaptionPreview) captionPreviewForProfileID:extendedLanguageTag:renderSize:]
+ -[AVAssetCache retrieveMediaStreamInfosForVariant:mediaSelection:completionHandler:]
+ -[AVAssetCache variantsForMediaSelection:]
+ -[AVAssetDownloadCache _workQueue]
+ -[AVAssetDownloadCache retrieveMediaStreamInfosForVariant:mediaSelection:completionHandler:]
+ -[AVAssetDownloadCache variantsForMediaSelection:]
+ -[AVContentKeyRequest canBeFulfilledWithAdvisoryKey]
+ -[AVContentKeySession setSupportsAdvisoryKeys:]
+ -[AVContentKeySession supportsAdvisoryKeys]
+ -[AVContentKeySession(AVContentKeySession_Internal) copyCryptorForFormatDescription:cryptorOut:errorOut:].cold.1
+ -[AVContentKeySession(AVContentKeySession_Internal) copyCryptorForFormatDescription:cryptorOut:errorOut:].cold.2
+ -[AVCustomMediaSelectionScheme decorationCharacteristicsForLanguages]
+ -[AVCustomMediaSelectionScheme displayNameForLanguage:localeIdentifier:]
+ -[AVCustomMediaSelectionScheme languageDecorationDisplayNames]
+ -[AVOfflineMediaContentKeyInfo dealloc]
+ -[AVOfflineMediaContentKeyInfo encryptionMethod]
+ -[AVOfflineMediaContentKeyInfo initWithKeyIdentifier:keySystem:encryptionMethod:initializationVector:]
+ -[AVOfflineMediaContentKeyInfo initializationVector]
+ -[AVOfflineMediaContentKeyInfo keyIdentifier]
+ -[AVOfflineMediaContentKeyInfo keySystem]
+ -[AVOfflineMediaSegmentInfo contentKeyInfo]
+ -[AVOfflineMediaSegmentInfo dealloc]
+ -[AVOfflineMediaSegmentInfo initWithPath:networkURL:contentKeyInfo:]
+ -[AVOfflineMediaSegmentInfo networkURL]
+ -[AVOfflineMediaSegmentInfo path]
+ -[AVOfflineMediaStreamInfo dealloc]
+ -[AVOfflineMediaStreamInfo initWithMediaType:segments:]
+ -[AVOfflineMediaStreamInfo mediaType]
+ -[AVOfflineMediaStreamInfo segments]
+ -[AVPlayer _extendedLanguageTagForCurrentLegibleMediaSelection]
+ -[AVPlayer(AVPlayerAllowsCaptureOfClearKeyVideo) allowsCaptureOfClearKeyVideo]
+ -[AVPlayer(AVPlayerAllowsCaptureOfClearKeyVideo) setAllowsCaptureOfClearKeyVideo:]
+ -[AVPlayer(AVPlayerLegibleFallback) captionAppearanceDisplayTypeOverride]
+ -[AVPlayer(AVPlayerLegibleFallback) setCaptionAppearanceDisplayTypeOverride:]
+ -[AVPlayerCaptionLayer _captionPreviewPosition]
+ -[AVPlayerCaptionLayer _ensureSubtitlePreviewLayer]
+ -[AVPlayerCaptionLayer _setCaptionPreviewPosition:]
+ -[AVPlayerCaptionLayer _updateSubtitlePreviewLayerImage]
+ -[AVPlayerCaptionLayer setCaptionPreviewProfileID:position:text:]
+ -[AVPlayerCaptionLayer set_captionPreviewPosition:]
+ -[AVPlayerCaptionLayer stopShowingCaptionPreview]
+ -[AVPlayerInterstitialEvent scheduleIdentifier]
+ -[AVPlayerItem bufferVideoIfVideoDestinationAttached]
+ -[AVPlayerItem fixFaultyTFDT165791136]
+ -[AVPlayerItem setBufferVideoIfVideoDestinationAttached:]
+ -[AVPlayerItem setFixFaultyTFDT165791136:]
+ -[AVPlayerItem(AVPlayerInterstitialSupport) _forwardBufferVideoIfVideoDestinationAttachedToInterstitialItems:]
+ -[AVPlayerItem(AVPlayerInterstitialSupport) _forwardPrefersOfflinePlayableVariantsToInterstitialItems:]
+ -[AVPlayerItem(AVPlayerItemAVKit) interstitialEventIdentifier]
+ -[AVPlayerItem(fixFaultyTFDT165791136) _updateFixFaultyTFDT]
+ -[AVPlayerItem(fixFaultyTFDT165791136) fixFaultyTFDT165791136]
+ -[AVPlayerLayer _captionPreviewPosition]
+ -[AVPlayerLayer _ensureSubtitlePreviewLayer]
+ -[AVPlayerLayer _getMaskLayer:videoLayer:subtitleLayer:subtitlePreviewLayer:closedCaptionLayer:interstitialLayer:]
+ -[AVPlayerLayer _setCaptionPreviewPosition:]
+ -[AVPlayerLayer _setSubtitlePreviewHelper:]
+ -[AVPlayerLayer _subtitlePreviewHelper]
+ -[AVPlayerLayer _subtitlePreviewLayer]
+ -[AVPlayerLayer _updateSubtitlePreviewLayerImage]
+ -[AVPlayerLayer setCaptionPreviewProfileID:position:text:]
+ -[AVPlayerLayer set_captionPreviewPosition:]
+ -[AVPlayerLayer stopShowingCaptionPreview]
+ -[AVPlayerLayerSubtitlePreviewHelper _createSubtitlePreviewImageWithBounds:text:languageTag:]
+ -[AVPlayerLayerSubtitlePreviewHelper clearWithSerialQueue]
+ -[AVPlayerLayerSubtitlePreviewHelper clear]
+ -[AVPlayerLayerSubtitlePreviewHelper dealloc]
+ -[AVPlayerLayerSubtitlePreviewHelper extendedLanguageTag]
+ -[AVPlayerLayerSubtitlePreviewHelper init]
+ -[AVPlayerLayerSubtitlePreviewHelper maybeCreateSubtitlePreviewImageWithBounds:]
+ -[AVPlayerLayerSubtitlePreviewHelper setExtendedLanguageTag:]
+ -[AVPlayerLayerSubtitlePreviewHelper setSubtitlePreviewProfile:]
+ -[AVPlayerLayerSubtitlePreviewHelper setSubtitlePreviewText:]
+ -[AVPlayerLayerSubtitlePreviewHelper subtitlePreviewProfile]
+ -[AVPlayerLayerSubtitlePreviewHelper subtitlePreviewText]
+ -[AVPlayerPlaybackCoordinator assumedActiveSuspensions]
+ -[AVSampleBufferVideoRenderer _setUpFigVideoQueueControlTimebase:]
+ -[AVSampleBufferVideoRenderer(AVSampleBufferVideoRendererForUnitTests) copyVideoQueue]
+ -[AVStreamDataParser allowsHEVCInTransportStreams]
+ -[AVStreamDataParser allowsLATMInTransportStreams]
+ -[AVStreamDataParser setAllowsHEVCInTransportStreams:]
+ -[AVStreamDataParser setAllowsLATMInTransportStreams:]
+ GCC_except_table1001
+ GCC_except_table102
+ GCC_except_table1029
+ GCC_except_table1043
+ GCC_except_table1044
+ GCC_except_table1047
+ GCC_except_table1050
+ GCC_except_table1052
+ GCC_except_table1064
+ GCC_except_table1068
+ GCC_except_table1077
+ GCC_except_table1081
+ GCC_except_table1083
+ GCC_except_table1089
+ GCC_except_table109
+ GCC_except_table1093
+ GCC_except_table1097
+ GCC_except_table1101
+ GCC_except_table1115
+ GCC_except_table1120
+ GCC_except_table1122
+ GCC_except_table1126
+ GCC_except_table113
+ GCC_except_table1133
+ GCC_except_table129
+ GCC_except_table141
+ GCC_except_table147
+ GCC_except_table152
+ GCC_except_table163
+ GCC_except_table172
+ GCC_except_table174
+ GCC_except_table177
+ GCC_except_table181
+ GCC_except_table183
+ GCC_except_table200
+ GCC_except_table204
+ GCC_except_table208
+ GCC_except_table214
+ GCC_except_table224
+ GCC_except_table229
+ GCC_except_table237
+ GCC_except_table249
+ GCC_except_table259
+ GCC_except_table278
+ GCC_except_table282
+ GCC_except_table284
+ GCC_except_table289
+ GCC_except_table294
+ GCC_except_table299
+ GCC_except_table301
+ GCC_except_table309
+ GCC_except_table311
+ GCC_except_table319
+ GCC_except_table324
+ GCC_except_table333
+ GCC_except_table341
+ GCC_except_table343
+ GCC_except_table345
+ GCC_except_table347
+ GCC_except_table349
+ GCC_except_table354
+ GCC_except_table360
+ GCC_except_table386
+ GCC_except_table396
+ GCC_except_table404
+ GCC_except_table421
+ GCC_except_table423
+ GCC_except_table433
+ GCC_except_table437
+ GCC_except_table439
+ GCC_except_table443
+ GCC_except_table446
+ GCC_except_table451
+ GCC_except_table453
+ GCC_except_table456
+ GCC_except_table467
+ GCC_except_table470
+ GCC_except_table481
+ GCC_except_table486
+ GCC_except_table491
+ GCC_except_table493
+ GCC_except_table498
+ GCC_except_table503
+ GCC_except_table508
+ GCC_except_table511
+ GCC_except_table513
+ GCC_except_table518
+ GCC_except_table520
+ GCC_except_table522
+ GCC_except_table531
+ GCC_except_table578
+ GCC_except_table582
+ GCC_except_table587
+ GCC_except_table589
+ GCC_except_table596
+ GCC_except_table601
+ GCC_except_table612
+ GCC_except_table623
+ GCC_except_table624
+ GCC_except_table628
+ GCC_except_table636
+ GCC_except_table644
+ GCC_except_table652
+ GCC_except_table655
+ GCC_except_table665
+ GCC_except_table667
+ GCC_except_table669
+ GCC_except_table679
+ GCC_except_table681
+ GCC_except_table684
+ GCC_except_table686
+ GCC_except_table698
+ GCC_except_table703
+ GCC_except_table708
+ GCC_except_table713
+ GCC_except_table741
+ GCC_except_table748
+ GCC_except_table751
+ GCC_except_table790
+ GCC_except_table795
+ GCC_except_table797
+ GCC_except_table801
+ GCC_except_table803
+ GCC_except_table819
+ GCC_except_table825
+ GCC_except_table827
+ GCC_except_table839
+ GCC_except_table841
+ GCC_except_table843
+ GCC_except_table850
+ GCC_except_table856
+ GCC_except_table872
+ GCC_except_table878
+ GCC_except_table880
+ GCC_except_table889
+ GCC_except_table891
+ GCC_except_table897
+ GCC_except_table904
+ GCC_except_table910
+ GCC_except_table918
+ GCC_except_table923
+ GCC_except_table925
+ GCC_except_table934
+ GCC_except_table938
+ GCC_except_table942
+ GCC_except_table946
+ GCC_except_table949
+ GCC_except_table961
+ GCC_except_table963
+ GCC_except_table969
+ GCC_except_table976
+ GCC_except_table984
+ GCC_except_table995
+ GCC_except_table997
+ GCC_except_table999
+ OBJC_IVAR_$_AVAssetDownloadCacheInternal.workQueue
+ OBJC_IVAR_$_AVContentKeyRequest._canBeFulfilledWithAdvisoryKey
+ OBJC_IVAR_$_AVContentKeyRequestInternal.canBeFulfilledWithAdvisoryKey
+ OBJC_IVAR_$_AVContentKeyRequestInternal.supportsAdvisoryKeys
+ OBJC_IVAR_$_AVContentKeySession._supportsAdvisoryKeys
+ OBJC_IVAR_$_AVContentKeySessionInternal._supportsAdvisoryKeys
+ OBJC_IVAR_$_AVCustomMediaSelectionScheme._decorationCharacteristicsForLanguages
+ OBJC_IVAR_$_AVCustomMediaSelectionScheme._languageDecorationDisplayNames
+ OBJC_IVAR_$_AVOfflineMediaContentKeyInfo._encryptionMethod
+ OBJC_IVAR_$_AVOfflineMediaContentKeyInfo._initializationVector
+ OBJC_IVAR_$_AVOfflineMediaContentKeyInfo._keyIdentifier
+ OBJC_IVAR_$_AVOfflineMediaContentKeyInfo._keySystem
+ OBJC_IVAR_$_AVOfflineMediaSegmentInfo._contentKeyInfo
+ OBJC_IVAR_$_AVOfflineMediaSegmentInfo._networkURL
+ OBJC_IVAR_$_AVOfflineMediaSegmentInfo._path
+ OBJC_IVAR_$_AVOfflineMediaStreamInfo._mediaType
+ OBJC_IVAR_$_AVOfflineMediaStreamInfo._segments
+ OBJC_IVAR_$_AVPlayerCaptionLayer.__captionPreviewPosition
+ OBJC_IVAR_$_AVPlayerCaptionLayer._captionPreviewPosition
+ OBJC_IVAR_$_AVPlayerCaptionLayer._subtitlePreviewHelper
+ OBJC_IVAR_$_AVPlayerCaptionLayer._subtitlePreviewLayer
+ OBJC_IVAR_$_AVPlayerInternal.allowsCaptureOfClearKeyVideo
+ OBJC_IVAR_$_AVPlayerInternal.captionAppearanceDisplayTypeOverride
+ OBJC_IVAR_$_AVPlayerItemInternal.bufferVideoIfVideoDestinationAttached
+ OBJC_IVAR_$_AVPlayerItemInternal.fixFaultyTFDT165791136
+ OBJC_IVAR_$_AVPlayerLayer.__captionPreviewPosition
+ OBJC_IVAR_$_AVPlayerLayerInternal.captionPreviewPosition
+ OBJC_IVAR_$_AVPlayerLayerInternal.subtitlePreviewHelper
+ OBJC_IVAR_$_AVPlayerLayerInternal.subtitlePreviewLayer
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._extendedLanguageTag
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._lastBounds
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._lastExtendedLanguageTag
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._lastGeneratedImage
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._lastPreviewProfile
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._lastPreviewText
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._serialQueue
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._subtitlePreviewProfile
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._subtitlePreviewRenderer
+ OBJC_IVAR_$_AVPlayerLayerSubtitlePreviewHelper._subtitlePreviewText
+ OBJC_IVAR_$_AVPlayerPlaybackCoordinator._assumedActiveSuspensions
+ OBJC_IVAR_$_AVStreamDataParserInternal._allowsHEVCInTransportStreams
+ OBJC_IVAR_$_AVStreamDataParserInternal._allowsLATMInTransportStreams
+ _AVPlayerInterstitialEventMonitorScheduleRequestCompletedNotification
+ _AVPlayerInterstitialEventMonitorScheduleRequestErrorKey
+ _AVPlayerInterstitialEventMonitorScheduleRequestIdentifierKey
+ _AVPlayerInterstitialEventMonitorScheduleRequestResponseKey
+ _AVPlayerRateDidChangeReasonPlayheadReachedLiveEdge
+ _AVPlayerRateDidChangeReasonReversePlaybackReachedStartOfSeekableRange
+ _AVPreferredLocalizationLanguage
+ _CGBitmapContextCreate
+ _CGBitmapContextCreateImage
+ _CGImageRelease
+ _CGImageRetain
+ _FigCoreTextSubtitleRendererCreate
+ _FigPlayerInterstitialEventCopyScheduleIdentifier
+ _FigSubtitleRendererCreateAttributedStringForCaptionPreview
+ _FigSubtitleRendererDrawSubtitleTextDirect
+ _FigSubtitleRendererSetCaptionPreviewProfileID
+ _FigTimelineCoordinatorSuspensionCopyReason
+ _MACaptionAppearanceCopyPreviewText
+ _OBJC_CLASS_$_AVOfflineMediaContentKeyInfo
+ _OBJC_CLASS_$_AVOfflineMediaSegmentInfo
+ _OBJC_CLASS_$_AVOfflineMediaStreamInfo
+ _OBJC_CLASS_$_AVPlayerLayerSubtitlePreviewHelper
+ _OBJC_METACLASS_$_AVOfflineMediaContentKeyInfo
+ _OBJC_METACLASS_$_AVOfflineMediaSegmentInfo
+ _OBJC_METACLASS_$_AVOfflineMediaStreamInfo
+ _OBJC_METACLASS_$_AVPlayerLayerSubtitlePreviewHelper
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_30
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _OUTLINED_FUNCTION_36
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_40
+ __101-[AVSampleBufferVideoRenderer _refreshAboveHighWaterLevelAndAlwaysStartRequestMediaDataIfRequesting:]_block_invoke.32
+ __108-[AVContentKeyRequest makeStreamingContentKeyRequestDataForApp:contentIdentifier:options:completionHandler:]_block_invoke.181
+ __108-[AVContentKeyRequest makeStreamingContentKeyRequestDataForApp:contentIdentifier:options:completionHandler:]_block_invoke.181.cold.1
+ __108-[AVContentKeyRequest makeStreamingContentKeyRequestDataForApp:contentIdentifier:options:completionHandler:]_block_invoke.181.cold.2
+ __109-[AVPlayer _runOnIvarAccessQueueOperationThatMayChangeCurrentItemWithPreflightBlock:modificationBlock:error:]_block_invoke.444
+ __109-[AVPlayer _runOnIvarAccessQueueOperationThatMayChangeCurrentItemWithPreflightBlock:modificationBlock:error:]_block_invoke.445
+ __109-[AVPlayer _runOnIvarAccessQueueOperationThatMayChangeCurrentItemWithPreflightBlock:modificationBlock:error:]_block_invoke.449
+ __109-[AVPlayer _runOnIvarAccessQueueOperationThatMayChangeCurrentItemWithPreflightBlock:modificationBlock:error:]_block_invoke_2.450
+ __125-[AVPlayerItem(AVPlayerItemProtectedContent) requestContentAuthorizationAsynchronouslyWithTimeoutInterval:completionHandler:]_block_invoke.1332
+ __125-[AVPlayerItem(AVPlayerItemProtectedContent) requestContentAuthorizationAsynchronouslyWithTimeoutInterval:completionHandler:]_block_invoke_2.1333
+ __130-[AVContentKeySession(AVContentKeySessionPrivateUtilities) _invokeDelegateCallbackWithBlock:synchronouslyWhenDelegateQueueIsNULL:]_block_invoke.664
+ __21-[AVPlayerLayer init]_block_invoke.115
+ __26-[AVPlayerItem _setAsset:]_block_invoke.560
+ __30-[AVPlayer _advanceToNextItem]_block_invoke.461
+ __34-[AVPlayer _insertItem:afterItem:]_block_invoke.472
+ __34-[AVPlayerItem _attachToFigPlayer]_block_invoke.519
+ __35-[AVPlayer _addPlayerCaptionLayer:]_block_invoke.627
+ __35-[AVPlayerLayer _setPlayer:forPIP:]_block_invoke.276
+ __36-[AVPlayerItem setVideoComposition:]_block_invoke.716
+ __39-[AVPlayerCaptionLayer layoutSublayers]_block_invoke.41
+ __39-[AVPlayerLayer _startObservingPlayer:]_block_invoke.241
+ __39-[AVPlayerLayer _startObservingPlayer:]_block_invoke.259
+ __39-[AVPlayerLayer _startObservingPlayer:]_block_invoke_2.255
+ __42-[AVPlayer _synchronizeWithNewCurrentItem]_block_invoke.435
+ __44-[AVPlayerLayer _addObserversForVideoLayer:]_block_invoke.83
+ __45-[AVPlayer replaceCurrentItemWithPlayerItem:]_block_invoke.536
+ __51-[AVPlayer _setUsesLegacyAutomaticWaitingBehavior:]_block_invoke.564
+ __51-[AVPlayer _startObservingPropertiesOfCurrentItem:]_block_invoke.458
+ __52-[AVPlayerCaptionLayer _setShowInterstitialInstead:]_block_invoke.76
+ __53-[AVPlayerItem _addInterstitialEventCollectorLocked:]_block_invoke.819
+ __57-[AVSampleBufferVideoRenderer setDisplayLayerVisibility:]_block_invoke.88
+ __60-[AVPlayerItem _ensureAssetWithFigPlaybackItemWithTrackIDs:]_block_invoke.561
+ __61-[AVPlayer _createPlayerForTypeOfItem:withCompletionHandler:]_block_invoke.462
+ __61-[AVPlayer _createPlayerForTypeOfItem:withCompletionHandler:]_block_invoke_2.463
+ __62-[AVPlayer _setRate:rateChangeReason:figPlayerSetRateHandler:]_block_invoke.542
+ __62-[AVPlayer(AVPlayerLocalCoplayback) setLocalCoplaybackVolume:]_block_invoke.1267
+ __62-[AVPlayerItem _setItemAudioTapProcessor:fromAudioMixContext:]_block_invoke.816
+ __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke.484
+ __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke.505
+ __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke.510
+ __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke_2.485
+ __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke_2.506
+ __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke_3.489
+ __69-[AVContentKeySession renewExpiringResponseDataForContentKeyRequest:]_block_invoke.548
+ __69-[AVPlayerItem _setAudioEffectParameters:previousEffects:forTrackID:]_block_invoke.701
+ __71-[AVPlayerCaptionLayer observeValueForKeyPath:ofObject:change:context:]_block_invoke.68
+ __79-[AVSampleBufferVideoRenderer _enqueueSingleSampleBuffer:bufferEnqueueingInfo:]_block_invoke.117
+ __87-[AVPlayer _removeLayer:videoLayer:closedCaptionLayer:subtitleLayer:interstitialLayer:]_block_invoke.628
+ __91-[AVPlayer(AVPlayerRoutingPlaybackArbitrationSupport) _setNonMixableAudioPriorityInternal:]_block_invoke.1180
+ __91-[AVPlayer(AVPlayerTaggedBufferOutputSupport) setVideoOutput:withOwningTaggedBufferOutput:]_block_invoke.1106
+ __92-[AVPlayerItem(AVMetricEventStreamPublisherInternal) getEventTimelineWithCompletionHandler:]_block_invoke.1640
+ __96-[AVPlayerItem(AVPlayerItemCustomMediaSelectionScheme) setPreferredCustomMediaSelectionSchemes:]_block_invoke.1315
+ __97-[AVContentKeySession makeSecureTokenForExpirationDateOfPersistableContentKey:completionHandler:]_block_invoke.560
+ __OBJC_$_CLASS_METHODS_AVCaptionRenderer(AVCaptionRenderer_CaptionPreview)
+ __OBJC_$_CLASS_METHODS_AVPlayer(AVPlayerVideoDisplaySleepPrevention|AVPlayerAllowsCaptureOfClearKeyVideo|AVPlayerAutomaticBackgroundPrevention|AVPlayerProtectedContentPrivate|AVPlayer_PIPSupport|AVPlayerAudioPlaybackRateLimits|AVPlayerSupportForMediaPlayer|AVPlayerPixelBufferPoolSharing|AVPlayerFormatRestrictions|AVPlayerAutomaticMediaSelection|AVPlayerAutomaticMediaSelectionPrivate|AVPlayerAudioDeviceSupport|AVPlayerOutOfBandTextTrackRendering|AVPlayerMultichannelAudioStrategy|AVPlayerCaptionStrategySelection|AVPlayerAudioSessionParticipant|AVPlayerVideoDecoderGPUSupport|AVPlayerLoggingIdentifier|AVPlayerAutoPauseOnRouteRemoval|AVPlayerSTSLabel|AVPlayerPIPSupport|FigVideoTargetSupport|AVPlayerTaggedBufferOutputSupport|AVPlayerOutputSupport|AVPlayerInterstitialSupport_Internal|PlaybackCoordination|AVPlayerResourceArbitrationSupport|AVPlayerRoutingPlaybackArbitrationSupport|AVPlayerLegibleFallback|AVPlayerAdvanceWithOverlap|AVPlayer_OverlapPlaybackConditions|AVPlayerSpeedRamp|AVPlayer_ForTestingOnly|AVPlayerLocalCoplayback|AVPlayerAudioSubmixTapping|AVPlayerObservation|AVPlayer_Observation)
+ __OBJC_$_CLASS_METHODS_AVPlayerItem(AVPlayerItemCustomMediaSelectionScheme|AVPlayerItemCustomMediaSelectionScheme_Private|AVPlayerItemProtectedContent|AVPlayerItemProtectedContentPrivate|AVPlayerItemLogging|AVPlayerItemOutputs|AVPlayerItemMediaDataCollectors|LegibleOutputSupport|MetadataOutputSupport|RenderedLegibleOutputSupport|SwiftMedia|AVPlayerItemAVKit|AVPlayerItemVideoEnhancement|AVPlayerInterstitialSupport|AVPlayerItemIntegratedTimelineSupport|AVPlayerItemSpeedRamp|AVPlayerItemSpeedRampInternal|AVMetricEventStreamPublisherInternal|AVPlayerItemTrackInfoCaching|fixFaultyTFDT165791136)
+ __OBJC_$_INSTANCE_METHODS_AVOfflineMediaContentKeyInfo
+ __OBJC_$_INSTANCE_METHODS_AVOfflineMediaSegmentInfo
+ __OBJC_$_INSTANCE_METHODS_AVOfflineMediaStreamInfo
+ __OBJC_$_INSTANCE_METHODS_AVPlayer(AVPlayerVideoDisplaySleepPrevention|AVPlayerAllowsCaptureOfClearKeyVideo|AVPlayerAutomaticBackgroundPrevention|AVPlayerProtectedContentPrivate|AVPlayer_PIPSupport|AVPlayerAudioPlaybackRateLimits|AVPlayerSupportForMediaPlayer|AVPlayerPixelBufferPoolSharing|AVPlayerFormatRestrictions|AVPlayerAutomaticMediaSelection|AVPlayerAutomaticMediaSelectionPrivate|AVPlayerAudioDeviceSupport|AVPlayerOutOfBandTextTrackRendering|AVPlayerMultichannelAudioStrategy|AVPlayerCaptionStrategySelection|AVPlayerAudioSessionParticipant|AVPlayerVideoDecoderGPUSupport|AVPlayerLoggingIdentifier|AVPlayerAutoPauseOnRouteRemoval|AVPlayerSTSLabel|AVPlayerPIPSupport|FigVideoTargetSupport|AVPlayerTaggedBufferOutputSupport|AVPlayerOutputSupport|AVPlayerInterstitialSupport_Internal|PlaybackCoordination|AVPlayerResourceArbitrationSupport|AVPlayerRoutingPlaybackArbitrationSupport|AVPlayerLegibleFallback|AVPlayerAdvanceWithOverlap|AVPlayer_OverlapPlaybackConditions|AVPlayerSpeedRamp|AVPlayer_ForTestingOnly|AVPlayerLocalCoplayback|AVPlayerAudioSubmixTapping|AVPlayerObservation|AVPlayer_Observation)
+ __OBJC_$_INSTANCE_METHODS_AVPlayerItem(AVPlayerItemCustomMediaSelectionScheme|AVPlayerItemCustomMediaSelectionScheme_Private|AVPlayerItemProtectedContent|AVPlayerItemProtectedContentPrivate|AVPlayerItemLogging|AVPlayerItemOutputs|AVPlayerItemMediaDataCollectors|LegibleOutputSupport|MetadataOutputSupport|RenderedLegibleOutputSupport|SwiftMedia|AVPlayerItemAVKit|AVPlayerItemVideoEnhancement|AVPlayerInterstitialSupport|AVPlayerItemIntegratedTimelineSupport|AVPlayerItemSpeedRamp|AVPlayerItemSpeedRampInternal|AVMetricEventStreamPublisherInternal|AVPlayerItemTrackInfoCaching|fixFaultyTFDT165791136)
+ __OBJC_$_INSTANCE_METHODS_AVPlayerLayerSubtitlePreviewHelper
+ __OBJC_$_INSTANCE_METHODS_AVSampleBufferVideoRenderer(VideoPerformanceMetricsPrivate|AVSampleBufferVideoRendererVideoPerformanceMetrics|AVSampleBufferVideoRendererProtectedContent|AVSampleBufferVideoRendererImageProtection|AVSampleBufferVideoRendererVideoDisplaySleepPrevention|AVSampleBufferVideoRendererAutomaticBackgroundPrevention|AVSampleBufferVideoRendererDisplayCompositing|PowerOptimization|AVSampleBufferVideoRendererOutputs|AVSampleBufferVideoRendererForUnitTests)
+ __OBJC_$_INSTANCE_VARIABLES_AVOfflineMediaContentKeyInfo
+ __OBJC_$_INSTANCE_VARIABLES_AVOfflineMediaSegmentInfo
+ __OBJC_$_INSTANCE_VARIABLES_AVOfflineMediaStreamInfo
+ __OBJC_$_INSTANCE_VARIABLES_AVPlayerLayerSubtitlePreviewHelper
+ __OBJC_$_PROP_LIST_AVOfflineMediaContentKeyInfo
+ __OBJC_$_PROP_LIST_AVOfflineMediaSegmentInfo
+ __OBJC_$_PROP_LIST_AVOfflineMediaStreamInfo
+ __OBJC_$_PROP_LIST_AVPlayerLayerSubtitlePreviewHelper
+ __OBJC_CLASS_PROTOCOLS_$_AVPlayerItem(AVPlayerItemCustomMediaSelectionScheme|AVPlayerItemCustomMediaSelectionScheme_Private|AVPlayerItemProtectedContent|AVPlayerItemProtectedContentPrivate|AVPlayerItemLogging|AVPlayerItemOutputs|AVPlayerItemMediaDataCollectors|LegibleOutputSupport|MetadataOutputSupport|RenderedLegibleOutputSupport|SwiftMedia|AVPlayerItemAVKit|AVPlayerItemVideoEnhancement|AVPlayerInterstitialSupport|AVPlayerItemIntegratedTimelineSupport|AVPlayerItemSpeedRamp|AVPlayerItemSpeedRampInternal|AVMetricEventStreamPublisherInternal|AVPlayerItemTrackInfoCaching|fixFaultyTFDT165791136)
+ __OBJC_CLASS_RO_$_AVOfflineMediaContentKeyInfo
+ __OBJC_CLASS_RO_$_AVOfflineMediaSegmentInfo
+ __OBJC_CLASS_RO_$_AVOfflineMediaStreamInfo
+ __OBJC_CLASS_RO_$_AVPlayerLayerSubtitlePreviewHelper
+ __OBJC_METACLASS_RO_$_AVOfflineMediaContentKeyInfo
+ __OBJC_METACLASS_RO_$_AVOfflineMediaSegmentInfo
+ __OBJC_METACLASS_RO_$_AVOfflineMediaStreamInfo
+ __OBJC_METACLASS_RO_$_AVPlayerLayerSubtitlePreviewHelper
+ ___114-[AVPlayerLayer _getMaskLayer:videoLayer:subtitleLayer:subtitlePreviewLayer:closedCaptionLayer:interstitialLayer:]_block_invoke
+ ___38-[AVPlayerItem fixFaultyTFDT165791136]_block_invoke
+ ___39-[AVPlayerLayer _subtitlePreviewHelper]_block_invoke
+ ___40-[AVPlayerLayer _captionPreviewPosition]_block_invoke
+ ___42-[AVPlayerItem setFixFaultyTFDT165791136:]_block_invoke
+ ___42-[AVPlayerItem setFixFaultyTFDT165791136:]_block_invoke_2
+ ___42-[AVPlayerLayer stopShowingCaptionPreview]_block_invoke
+ ___43-[AVPlayerLayer _setSubtitlePreviewHelper:]_block_invoke
+ ___44-[AVPlayerLayer _setCaptionPreviewPosition:]_block_invoke
+ ___47-[AVPlayerCaptionLayer _captionPreviewPosition]_block_invoke
+ ___49-[AVPlayerCaptionLayer stopShowingCaptionPreview]_block_invoke
+ ___49-[AVPlayerCaptionLayer stopShowingCaptionPreview]_block_invoke_2
+ ___49-[AVPlayerLayer _updateSubtitlePreviewLayerImage]_block_invoke
+ ___49-[AVPlayerLayer _updateSubtitlePreviewLayerImage]_block_invoke_2
+ ___51-[AVPlayerCaptionLayer _setCaptionPreviewPosition:]_block_invoke
+ ___53-[AVPlayerItem bufferVideoIfVideoDestinationAttached]_block_invoke
+ ___55-[AVPlayerPlaybackCoordinator assumedActiveSuspensions]_block_invoke
+ ___56-[AVPlayerCaptionLayer _updateSubtitlePreviewLayerImage]_block_invoke
+ ___56-[AVPlayerCaptionLayer _updateSubtitlePreviewLayerImage]_block_invoke_2
+ ___57-[AVPlayerItem setBufferVideoIfVideoDestinationAttached:]_block_invoke
+ ___57-[AVPlayerItem setBufferVideoIfVideoDestinationAttached:]_block_invoke_2
+ ___57-[AVPlayerLayerSubtitlePreviewHelper extendedLanguageTag]_block_invoke
+ ___57-[AVPlayerLayerSubtitlePreviewHelper subtitlePreviewText]_block_invoke
+ ___58-[AVPlayerLayer setCaptionPreviewProfileID:position:text:]_block_invoke
+ ___58-[AVPlayerLayerSubtitlePreviewHelper clearWithSerialQueue]_block_invoke
+ ___60-[AVPlayerItem(fixFaultyTFDT165791136) _updateFixFaultyTFDT]_block_invoke
+ ___60-[AVPlayerLayerSubtitlePreviewHelper subtitlePreviewProfile]_block_invoke
+ ___61-[AVPlayerLayerSubtitlePreviewHelper setExtendedLanguageTag:]_block_invoke
+ ___61-[AVPlayerLayerSubtitlePreviewHelper setSubtitlePreviewText:]_block_invoke
+ ___62-[AVPlayerItem(AVPlayerItemAVKit) interstitialEventIdentifier]_block_invoke
+ ___62-[AVPlayerItem(fixFaultyTFDT165791136) fixFaultyTFDT165791136]_block_invoke
+ ___63-[AVPlayerPlaybackCoordinator _endSuspension:proposingNewTime:]_block_invoke_3
+ ___64-[AVPlayerLayerSubtitlePreviewHelper setSubtitlePreviewProfile:]_block_invoke
+ ___65-[AVPlayerCaptionLayer setCaptionPreviewProfileID:position:text:]_block_invoke
+ ___65-[AVPlayerCaptionLayer setCaptionPreviewProfileID:position:text:]_block_invoke_2
+ ___66-[AVSampleBufferVideoRenderer _setUpFigVideoQueueControlTimebase:]_block_invoke
+ ___73-[AVPlayer(AVPlayerLegibleFallback) captionAppearanceDisplayTypeOverride]_block_invoke
+ ___77-[AVPlayer(AVPlayerLegibleFallback) setCaptionAppearanceDisplayTypeOverride:]_block_invoke
+ ___77-[AVPlayer(AVPlayerLegibleFallback) setCaptionAppearanceDisplayTypeOverride:]_block_invoke_2
+ ___78-[AVPlayer(AVPlayerAllowsCaptureOfClearKeyVideo) allowsCaptureOfClearKeyVideo]_block_invoke
+ ___80-[AVPlayerLayerSubtitlePreviewHelper maybeCreateSubtitlePreviewImageWithBounds:]_block_invoke
+ ___82-[AVPlayer(AVPlayerAllowsCaptureOfClearKeyVideo) setAllowsCaptureOfClearKeyVideo:]_block_invoke
+ ___82-[AVPlayer(AVPlayerAllowsCaptureOfClearKeyVideo) setAllowsCaptureOfClearKeyVideo:]_block_invoke_2
+ ___92-[AVAssetDownloadCache retrieveMediaStreamInfosForVariant:mediaSelection:completionHandler:]_block_invoke
+ ___92-[AVAssetDownloadCache retrieveMediaStreamInfosForVariant:mediaSelection:completionHandler:]_block_invoke_2
+ ___block_descriptor_313_e8_32o40o48o56o64o72o80o_e5_v8?0l
+ ___block_descriptor_48_e8_32o40o_e34_v32?0"NSString"8"NSArray"16^B24l
+ ___block_descriptor_72_e8_32o40o48o56o64o_e29_v16?0"CAPropertyAnimation"8l
+ ___block_descriptor_72_e8_32o40o48o_e5_v8?0l
+ ___block_descriptor_80_e8_32o_e5_v8?0l
+ ___block_descriptor_88_e8_32o40r48r56r64r72r80r_e5_v8?0l
+ ___block_descriptor_88_e8_32o40r_e5_v8?0l
+ ___block_descriptor_96_e8_32o40o48o56o64o72o80o88o_e29_v16?0"CAPropertyAnimation"8l
+ ___copy_helper_block_e8_32o40o48o56o64o72o80o88o
+ ___copy_helper_block_e8_32o40r48r56r64r72r80r
+ ___destroy_helper_block_e8_32o40o48o56o64o72o80o88o
+ ___destroy_helper_block_e8_32o40r48r56r64r72r80r
+ __avplayer_fpNotificationCallback_block_invoke.1313
+ __avplayer_fpNotificationCallback_block_invoke.1323
+ __avplayer_fpNotificationCallback_block_invoke.1324
+ __avplayer_fpNotificationCallback_block_invoke_2.1314
+ __avplayer_fpNotificationCallback_block_invoke_3.1319
+ __avplayeritem_fpItemNotificationCallback_block_invoke.1686
+ __avplayeritem_fpItemNotificationCallback_block_invoke.1699
+ __avplayeritem_fpItemNotificationCallback_block_invoke_10.1711
+ __avplayeritem_fpItemNotificationCallback_block_invoke_11.1712
+ __avplayeritem_fpItemNotificationCallback_block_invoke_2.1687
+ __avplayeritem_fpItemNotificationCallback_block_invoke_2.1700
+ __avplayeritem_fpItemNotificationCallback_block_invoke_3.1688
+ __avplayeritem_fpItemNotificationCallback_block_invoke_3.1701
+ __avplayeritem_fpItemNotificationCallback_block_invoke_4.1689
+ __avplayeritem_fpItemNotificationCallback_block_invoke_4.1705
+ __avplayeritem_fpItemNotificationCallback_block_invoke_5.1693
+ __avplayeritem_fpItemNotificationCallback_block_invoke_5.1706
+ __avplayeritem_fpItemNotificationCallback_block_invoke_6.1694
+ __avplayeritem_fpItemNotificationCallback_block_invoke_6.1707
+ __avplayeritem_fpItemNotificationCallback_block_invoke_7.1695
+ __avplayeritem_fpItemNotificationCallback_block_invoke_7.1708
+ __avplayeritem_fpItemNotificationCallback_block_invoke_8.1696
+ __avplayeritem_fpItemNotificationCallback_block_invoke_8.1709
+ __avplayeritem_fpItemNotificationCallback_block_invoke_9.1710
+ __block_literal_global.1295
+ __block_literal_global.132
+ __block_literal_global.1392
+ __block_literal_global.140
+ __block_literal_global.143
+ __block_literal_global.235
+ __block_literal_global.254
+ __block_literal_global.313
+ __block_literal_global.574
+ __block_literal_global.579
+ __block_literal_global.615
+ __block_literal_global.618
+ __block_literal_global.637
+ __block_literal_global.779
+ __block_literal_global.790
+ _kCAGravityResizeAspectFill
+ _kCMTextMarkupAttribute_LanguageName
+ _kCMTextMarkupAttribute_OrthogonalLinePositionPercentageRelativeToWritingDirection
+ _kFigHLSPersistentStreamInfoMediaKey_Path
+ _kFigHLSPersistentStreamInfoMediaKey_URL
+ _kFigPlaybackItemProperty_AvoidsVideoDownloadIfNoVideoOutput
+ _kFigPlaybackItemProperty_FixFaultyTFDT165791136
+ _kFigPlayerInterstitialNotification_ScheduleRequestCompleted
+ _kFigPlayerInterstitialNotification_ScheduleRequestCompletedErrorKey
+ _kFigPlayerInterstitialNotification_ScheduleRequestCompletedScheduleIdentifierKey
+ _kFigPlayerInterstitialNotification_ScheduleRequestCompletedScheduleResponseKey
+ _kFigPlayerProperty_AllowsCaptureOfClearKeyVideo
+ _kFigPlayerProperty_CaptionAppearanceDisplayTypeOverride
+ _objc_msgSend$_captionPreviewPosition
+ _objc_msgSend$_createSubtitlePreviewImageWithBounds:text:languageTag:
+ _objc_msgSend$_ensureSubtitlePreviewLayer
+ _objc_msgSend$_extendedLanguageTagForCurrentLegibleMediaSelection
+ _objc_msgSend$_forwardBufferVideoIfVideoDestinationAttachedToInterstitialItems:
+ _objc_msgSend$_forwardPrefersOfflinePlayableVariantsToInterstitialItems:
+ _objc_msgSend$_getMaskLayer:videoLayer:subtitleLayer:subtitlePreviewLayer:closedCaptionLayer:interstitialLayer:
+ _objc_msgSend$_setCaptionPreviewPosition:
+ _objc_msgSend$_setUpFigVideoQueueControlTimebase:
+ _objc_msgSend$_subtitlePreviewLayer
+ _objc_msgSend$_updateSubtitlePreviewLayerImage
+ _objc_msgSend$_workQueue
+ _objc_msgSend$assumedActiveSuspensions
+ _objc_msgSend$audiovisualBackgroundPlaybackPolicy
+ _objc_msgSend$automaticallyLoadedAssetKeys
+ _objc_msgSend$bufferVideoIfVideoDestinationAttached
+ _objc_msgSend$canPlayFastForward
+ _objc_msgSend$canPlayFastReverse
+ _objc_msgSend$canPlayReverse
+ _objc_msgSend$canPlaySlowForward
+ _objc_msgSend$canPlaySlowReverse
+ _objc_msgSend$canStepForward
+ _objc_msgSend$captionAppearanceDisplayTypeOverride
+ _objc_msgSend$clearWithSerialQueue
+ _objc_msgSend$externalPlaybackVideoGravity
+ _objc_msgSend$fixFaultyTFDT165791136
+ _objc_msgSend$initWithKeyIdentifier:keySystem:encryptionMethod:initializationVector:
+ _objc_msgSend$initWithMediaType:segments:
+ _objc_msgSend$initWithPath:networkURL:contentKeyInfo:
+ _objc_msgSend$interstitialEventIdentifier
+ _objc_msgSend$isPlaybackLikelyToKeepUp
+ _objc_msgSend$loadedTimeRanges
+ _objc_msgSend$maybeCreateSubtitlePreviewImageWithBounds:
+ _objc_msgSend$preferredForwardBufferDuration
+ _objc_msgSend$recommendedTimeOffsetFromLive
+ _objc_msgSend$seekableTimeRanges
+ _objc_msgSend$setAudioOutputDeviceUniqueID:
+ _objc_msgSend$setAudiovisualBackgroundPlaybackPolicy:
+ _objc_msgSend$setAutomaticallyWaitsToMinimizeStalling:
+ _objc_msgSend$setBufferVideoIfVideoDestinationAttached:
+ _objc_msgSend$setCanUseNetworkResourcesForLiveStreamingWhilePaused:
+ _objc_msgSend$setCaptionPreviewProfileID:position:text:
+ _objc_msgSend$setContents:
+ _objc_msgSend$setContentsGravity:
+ _objc_msgSend$setDefaultRate:
+ _objc_msgSend$setExternalPlaybackVideoGravity:
+ _objc_msgSend$setFixFaultyTFDT165791136:
+ _objc_msgSend$setHidesAllCaptionDisplay:
+ _objc_msgSend$setMuted:
+ _objc_msgSend$setPreferredForwardBufferDuration:
+ _objc_msgSend$setPreferredMaximumResolutionForExpensiveNetworks:
+ _objc_msgSend$setPreferredPeakBitRateForExpensiveNetworks:
+ _objc_msgSend$setPreferredVideoDecoderGPURegistryID:
+ _objc_msgSend$setSeekingWaitsForVideoCompositionRendering:
+ _objc_msgSend$setSubtitlePreviewProfile:
+ _objc_msgSend$setSubtitlePreviewText:
+ _objc_msgSend$setVideoApertureMode:
+ _objc_msgSend$setVideoFieldMode:
+ _objc_msgSend$setVideoOutput:
+ _objc_msgSend$setVolume:
+ _objc_msgSend$stopShowingCaptionPreview
+ _objc_msgSend$templatePlayerItem
- -[AVMediaSelectionOption _preferredLocalizationLanguage]
- -[AVPlayerLayer _getMaskLayer:videoLayer:subtitleLayer:closedCaptionLayer:interstitialLayer:]
- GCC_except_table1009
- GCC_except_table1023
- GCC_except_table1030
- GCC_except_table1034
- GCC_except_table1037
- GCC_except_table1042
- GCC_except_table105
- GCC_except_table1054
- GCC_except_table1058
- GCC_except_table1062
- GCC_except_table1066
- GCC_except_table1070
- GCC_except_table1078
- GCC_except_table1082
- GCC_except_table1086
- GCC_except_table1090
- GCC_except_table1096
- GCC_except_table1100
- GCC_except_table1102
- GCC_except_table1107
- GCC_except_table119
- GCC_except_table140
- GCC_except_table146
- GCC_except_table149
- GCC_except_table156
- GCC_except_table158
- GCC_except_table162
- GCC_except_table164
- GCC_except_table169
- GCC_except_table171
- GCC_except_table185
- GCC_except_table187
- GCC_except_table194
- GCC_except_table201
- GCC_except_table203
- GCC_except_table215
- GCC_except_table221
- GCC_except_table226
- GCC_except_table234
- GCC_except_table246
- GCC_except_table256
- GCC_except_table275
- GCC_except_table279
- GCC_except_table283
- GCC_except_table300
- GCC_except_table303
- GCC_except_table305
- GCC_except_table308
- GCC_except_table310
- GCC_except_table318
- GCC_except_table323
- GCC_except_table331
- GCC_except_table340
- GCC_except_table344
- GCC_except_table346
- GCC_except_table348
- GCC_except_table353
- GCC_except_table359
- GCC_except_table385
- GCC_except_table395
- GCC_except_table403
- GCC_except_table405
- GCC_except_table422
- GCC_except_table429
- GCC_except_table431
- GCC_except_table438
- GCC_except_table445
- GCC_except_table447
- GCC_except_table455
- GCC_except_table464
- GCC_except_table475
- GCC_except_table480
- GCC_except_table485
- GCC_except_table487
- GCC_except_table492
- GCC_except_table497
- GCC_except_table502
- GCC_except_table505
- GCC_except_table507
- GCC_except_table510
- GCC_except_table512
- GCC_except_table514
- GCC_except_table519
- GCC_except_table536
- GCC_except_table566
- GCC_except_table568
- GCC_except_table576
- GCC_except_table581
- GCC_except_table590
- GCC_except_table595
- GCC_except_table597
- GCC_except_table606
- GCC_except_table615
- GCC_except_table617
- GCC_except_table618
- GCC_except_table622
- GCC_except_table630
- GCC_except_table632
- GCC_except_table646
- GCC_except_table649
- GCC_except_table661
- GCC_except_table663
- GCC_except_table675
- GCC_except_table678
- GCC_except_table680
- GCC_except_table682
- GCC_except_table690
- GCC_except_table697
- GCC_except_table702
- GCC_except_table725
- GCC_except_table730
- GCC_except_table735
- GCC_except_table737
- GCC_except_table787
- GCC_except_table791
- GCC_except_table793
- GCC_except_table799
- GCC_except_table813
- GCC_except_table815
- GCC_except_table817
- GCC_except_table829
- GCC_except_table831
- GCC_except_table840
- GCC_except_table846
- GCC_except_table860
- GCC_except_table862
- GCC_except_table868
- GCC_except_table879
- GCC_except_table88
- GCC_except_table881
- GCC_except_table887
- GCC_except_table894
- GCC_except_table900
- GCC_except_table905
- GCC_except_table908
- GCC_except_table913
- GCC_except_table916
- GCC_except_table922
- GCC_except_table924
- GCC_except_table928
- GCC_except_table939
- GCC_except_table951
- GCC_except_table953
- GCC_except_table959
- GCC_except_table966
- GCC_except_table974
- GCC_except_table975
- GCC_except_table98
- GCC_except_table987
- GCC_except_table989
- GCC_except_table991
- __101-[AVSampleBufferVideoRenderer _refreshAboveHighWaterLevelAndAlwaysStartRequestMediaDataIfRequesting:]_block_invoke.35
- __108-[AVContentKeyRequest makeStreamingContentKeyRequestDataForApp:contentIdentifier:options:completionHandler:]_block_invoke.174
- __108-[AVContentKeyRequest makeStreamingContentKeyRequestDataForApp:contentIdentifier:options:completionHandler:]_block_invoke.174.cold.1
- __108-[AVContentKeyRequest makeStreamingContentKeyRequestDataForApp:contentIdentifier:options:completionHandler:]_block_invoke.174.cold.2
- __109-[AVPlayer _runOnIvarAccessQueueOperationThatMayChangeCurrentItemWithPreflightBlock:modificationBlock:error:]_block_invoke.429
- __109-[AVPlayer _runOnIvarAccessQueueOperationThatMayChangeCurrentItemWithPreflightBlock:modificationBlock:error:]_block_invoke.436
- __109-[AVPlayer _runOnIvarAccessQueueOperationThatMayChangeCurrentItemWithPreflightBlock:modificationBlock:error:]_block_invoke.441
- __109-[AVPlayer _runOnIvarAccessQueueOperationThatMayChangeCurrentItemWithPreflightBlock:modificationBlock:error:]_block_invoke_2.442
- __125-[AVPlayerItem(AVPlayerItemProtectedContent) requestContentAuthorizationAsynchronouslyWithTimeoutInterval:completionHandler:]_block_invoke.1328
- __125-[AVPlayerItem(AVPlayerItemProtectedContent) requestContentAuthorizationAsynchronouslyWithTimeoutInterval:completionHandler:]_block_invoke_2.1329
- __130-[AVContentKeySession(AVContentKeySessionPrivateUtilities) _invokeDelegateCallbackWithBlock:synchronouslyWhenDelegateQueueIsNULL:]_block_invoke.649
- __21-[AVPlayerLayer init]_block_invoke.109
- __26-[AVPlayerItem _setAsset:]_block_invoke.558
- __30-[AVPlayer _advanceToNextItem]_block_invoke.453
- __34-[AVPlayer _insertItem:afterItem:]_block_invoke.464
- __34-[AVPlayerItem _attachToFigPlayer]_block_invoke.517
- __35-[AVPlayer _addPlayerCaptionLayer:]_block_invoke.619
- __35-[AVPlayerLayer _setPlayer:forPIP:]_block_invoke.269
- __36-[AVPlayerItem setVideoComposition:]_block_invoke.714
- __39-[AVPlayerCaptionLayer layoutSublayers]_block_invoke.40
- __39-[AVPlayerLayer _startObservingPlayer:]_block_invoke.234
- __39-[AVPlayerLayer _startObservingPlayer:]_block_invoke.238
- __39-[AVPlayerLayer _startObservingPlayer:]_block_invoke_2.241
- __42-[AVPlayer _synchronizeWithNewCurrentItem]_block_invoke.427
- __44-[AVPlayerLayer _addObserversForVideoLayer:]_block_invoke.78
- __45-[AVPlayer replaceCurrentItemWithPlayerItem:]_block_invoke.528
- __51-[AVPlayer _setUsesLegacyAutomaticWaitingBehavior:]_block_invoke.556
- __51-[AVPlayer _startObservingPropertiesOfCurrentItem:]_block_invoke.450
- __52-[AVPlayerCaptionLayer _setShowInterstitialInstead:]_block_invoke.72
- __53-[AVPlayerItem _addInterstitialEventCollectorLocked:]_block_invoke.817
- __57-[AVSampleBufferVideoRenderer setDisplayLayerVisibility:]_block_invoke.91
- __59-[AVSampleBufferVideoRenderer _createVideoQueue:errorStep:]_block_invoke.31
- __60-[AVPlayerItem _ensureAssetWithFigPlaybackItemWithTrackIDs:]_block_invoke.559
- __61-[AVPlayer _createPlayerForTypeOfItem:withCompletionHandler:]_block_invoke.454
- __61-[AVPlayer _createPlayerForTypeOfItem:withCompletionHandler:]_block_invoke_2.455
- __62-[AVPlayer _setRate:rateChangeReason:figPlayerSetRateHandler:]_block_invoke.534
- __62-[AVPlayer(AVPlayerLocalCoplayback) setLocalCoplaybackVolume:]_block_invoke.1253
- __62-[AVPlayerItem _setItemAudioTapProcessor:fromAudioMixContext:]_block_invoke.814
- __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke.476
- __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke.497
- __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke.502
- __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke_2.477
- __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke_2.498
- __67-[AVPlayer _createAndConfigureFigPlayerWithType:completionHandler:]_block_invoke_3.481
- __69-[AVContentKeySession renewExpiringResponseDataForContentKeyRequest:]_block_invoke.537
- __69-[AVPlayerItem _setAudioEffectParameters:previousEffects:forTrackID:]_block_invoke.699
- __71-[AVPlayerCaptionLayer observeValueForKeyPath:ofObject:change:context:]_block_invoke.67
- __87-[AVPlayer _removeLayer:videoLayer:closedCaptionLayer:subtitleLayer:interstitialLayer:]_block_invoke.620
- __91-[AVPlayer(AVPlayerRoutingPlaybackArbitrationSupport) _setNonMixableAudioPriorityInternal:]_block_invoke.1168
- __91-[AVPlayer(AVPlayerTaggedBufferOutputSupport) setVideoOutput:withOwningTaggedBufferOutput:]_block_invoke.1094
- __92-[AVPlayerItem(AVMetricEventStreamPublisherInternal) getEventTimelineWithCompletionHandler:]_block_invoke.1632
- __96-[AVPlayerItem(AVPlayerItemCustomMediaSelectionScheme) setPreferredCustomMediaSelectionSchemes:]_block_invoke.1311
- __97-[AVContentKeySession makeSecureTokenForExpirationDateOfPersistableContentKey:completionHandler:]_block_invoke.549
- __OBJC_$_CLASS_METHODS_AVPlayer(AVPlayerVideoDisplaySleepPrevention|AVPlayerAutomaticBackgroundPrevention|AVPlayerProtectedContentPrivate|AVPlayer_PIPSupport|AVPlayerAudioPlaybackRateLimits|AVPlayerSupportForMediaPlayer|AVPlayerPixelBufferPoolSharing|AVPlayerFormatRestrictions|AVPlayerAutomaticMediaSelection|AVPlayerAutomaticMediaSelectionPrivate|AVPlayerAudioDeviceSupport|AVPlayerOutOfBandTextTrackRendering|AVPlayerMultichannelAudioStrategy|AVPlayerCaptionStrategySelection|AVPlayerAudioSessionParticipant|AVPlayerVideoDecoderGPUSupport|AVPlayerLoggingIdentifier|AVPlayerAutoPauseOnRouteRemoval|AVPlayerSTSLabel|AVPlayerPIPSupport|FigVideoTargetSupport|AVPlayerTaggedBufferOutputSupport|AVPlayerOutputSupport|AVPlayerInterstitialSupport_Internal|PlaybackCoordination|AVPlayerResourceArbitrationSupport|AVPlayerRoutingPlaybackArbitrationSupport|AVPlayerLegibleFallback|AVPlayerAdvanceWithOverlap|AVPlayer_OverlapPlaybackConditions|AVPlayerSpeedRamp|AVPlayer_ForTestingOnly|AVPlayerLocalCoplayback|AVPlayerAudioSubmixTapping|AVPlayerObservation|AVPlayer_Observation)
- __OBJC_$_CLASS_METHODS_AVPlayerItem(AVPlayerItemCustomMediaSelectionScheme|AVPlayerItemCustomMediaSelectionScheme_Private|AVPlayerItemProtectedContent|AVPlayerItemProtectedContentPrivate|AVPlayerItemLogging|AVPlayerItemOutputs|AVPlayerItemMediaDataCollectors|LegibleOutputSupport|MetadataOutputSupport|RenderedLegibleOutputSupport|SwiftMedia|AVPlayerItemAVKit|AVPlayerItemVideoEnhancement|AVPlayerInterstitialSupport|AVPlayerItemIntegratedTimelineSupport|AVPlayerItemSpeedRamp|AVPlayerItemSpeedRampInternal|AVMetricEventStreamPublisherInternal|AVPlayerItemTrackInfoCaching)
- __OBJC_$_INSTANCE_METHODS_AVPlayer(AVPlayerVideoDisplaySleepPrevention|AVPlayerAutomaticBackgroundPrevention|AVPlayerProtectedContentPrivate|AVPlayer_PIPSupport|AVPlayerAudioPlaybackRateLimits|AVPlayerSupportForMediaPlayer|AVPlayerPixelBufferPoolSharing|AVPlayerFormatRestrictions|AVPlayerAutomaticMediaSelection|AVPlayerAutomaticMediaSelectionPrivate|AVPlayerAudioDeviceSupport|AVPlayerOutOfBandTextTrackRendering|AVPlayerMultichannelAudioStrategy|AVPlayerCaptionStrategySelection|AVPlayerAudioSessionParticipant|AVPlayerVideoDecoderGPUSupport|AVPlayerLoggingIdentifier|AVPlayerAutoPauseOnRouteRemoval|AVPlayerSTSLabel|AVPlayerPIPSupport|FigVideoTargetSupport|AVPlayerTaggedBufferOutputSupport|AVPlayerOutputSupport|AVPlayerInterstitialSupport_Internal|PlaybackCoordination|AVPlayerResourceArbitrationSupport|AVPlayerRoutingPlaybackArbitrationSupport|AVPlayerLegibleFallback|AVPlayerAdvanceWithOverlap|AVPlayer_OverlapPlaybackConditions|AVPlayerSpeedRamp|AVPlayer_ForTestingOnly|AVPlayerLocalCoplayback|AVPlayerAudioSubmixTapping|AVPlayerObservation|AVPlayer_Observation)
- __OBJC_$_INSTANCE_METHODS_AVPlayerItem(AVPlayerItemCustomMediaSelectionScheme|AVPlayerItemCustomMediaSelectionScheme_Private|AVPlayerItemProtectedContent|AVPlayerItemProtectedContentPrivate|AVPlayerItemLogging|AVPlayerItemOutputs|AVPlayerItemMediaDataCollectors|LegibleOutputSupport|MetadataOutputSupport|RenderedLegibleOutputSupport|SwiftMedia|AVPlayerItemAVKit|AVPlayerItemVideoEnhancement|AVPlayerInterstitialSupport|AVPlayerItemIntegratedTimelineSupport|AVPlayerItemSpeedRamp|AVPlayerItemSpeedRampInternal|AVMetricEventStreamPublisherInternal|AVPlayerItemTrackInfoCaching)
- __OBJC_$_INSTANCE_METHODS_AVSampleBufferVideoRenderer(VideoPerformanceMetricsPrivate|AVSampleBufferVideoRendererVideoPerformanceMetrics|AVSampleBufferVideoRendererProtectedContent|AVSampleBufferVideoRendererImageProtection|AVSampleBufferVideoRendererVideoDisplaySleepPrevention|AVSampleBufferVideoRendererAutomaticBackgroundPrevention|AVSampleBufferVideoRendererDisplayCompositing|PowerOptimization|AVSampleBufferVideoRendererOutputs)
- __OBJC_CLASS_PROTOCOLS_$_AVPlayerItem(AVPlayerItemCustomMediaSelectionScheme|AVPlayerItemCustomMediaSelectionScheme_Private|AVPlayerItemProtectedContent|AVPlayerItemProtectedContentPrivate|AVPlayerItemLogging|AVPlayerItemOutputs|AVPlayerItemMediaDataCollectors|LegibleOutputSupport|MetadataOutputSupport|RenderedLegibleOutputSupport|SwiftMedia|AVPlayerItemAVKit|AVPlayerItemVideoEnhancement|AVPlayerInterstitialSupport|AVPlayerItemIntegratedTimelineSupport|AVPlayerItemSpeedRamp|AVPlayerItemSpeedRampInternal|AVMetricEventStreamPublisherInternal|AVPlayerItemTrackInfoCaching)
- ___54-[AVPlayerItem(AVPlayerItemAVKit) interstitialEventID]_block_invoke
- ___79-[AVSampleBufferVideoRenderer _enqueueSingleSampleBuffer:bufferEnqueueingInfo:]_block_invoke_2
- ___93-[AVPlayerLayer _getMaskLayer:videoLayer:subtitleLayer:closedCaptionLayer:interstitialLayer:]_block_invoke
- ___avplayer_fpNotificationCallback_block_invoke_6
- ___avplayer_fpNotificationCallback_block_invoke_7
- ___avplayer_fpNotificationCallback_block_invoke_8
- ___block_descriptor_305_e8_32o40o48o56o64o72o_e5_v8?0l
- ___block_descriptor_64_e8_32o40o48o56o_e29_v16?0"CAPropertyAnimation"8l
- ___block_descriptor_72_e5_v8?0l
- ___block_descriptor_80_e8_32o40r48r56r64r72r_e5_v8?0l
- ___block_descriptor_88_e8_32o40o48o56o64o72o80o_e29_v16?0"CAPropertyAnimation"8l
- ___copy_helper_block_e8_32o40r48r56r64r72r
- ___destroy_helper_block_e8_32o40r48r56r64r72r
- __avplayer_fpNotificationCallback_block_invoke.1306
- __avplayer_fpNotificationCallback_block_invoke.1307
- __avplayeritem_fpItemNotificationCallback_block_invoke.1676
- __avplayeritem_fpItemNotificationCallback_block_invoke.1689
- __avplayeritem_fpItemNotificationCallback_block_invoke_10.1701
- __avplayeritem_fpItemNotificationCallback_block_invoke_11.1702
- __avplayeritem_fpItemNotificationCallback_block_invoke_2.1677
- __avplayeritem_fpItemNotificationCallback_block_invoke_2.1690
- __avplayeritem_fpItemNotificationCallback_block_invoke_3.1678
- __avplayeritem_fpItemNotificationCallback_block_invoke_3.1691
- __avplayeritem_fpItemNotificationCallback_block_invoke_4.1679
- __avplayeritem_fpItemNotificationCallback_block_invoke_4.1695
- __avplayeritem_fpItemNotificationCallback_block_invoke_5.1683
- __avplayeritem_fpItemNotificationCallback_block_invoke_5.1696
- __avplayeritem_fpItemNotificationCallback_block_invoke_6.1684
- __avplayeritem_fpItemNotificationCallback_block_invoke_6.1697
- __avplayeritem_fpItemNotificationCallback_block_invoke_7.1685
- __avplayeritem_fpItemNotificationCallback_block_invoke_7.1698
- __avplayeritem_fpItemNotificationCallback_block_invoke_8.1686
- __avplayeritem_fpItemNotificationCallback_block_invoke_8.1699
- __avplayeritem_fpItemNotificationCallback_block_invoke_9.1700
- __block_literal_global.125
- __block_literal_global.1281
- __block_literal_global.136
- __block_literal_global.1375
- __block_literal_global.228
- __block_literal_global.240
- __block_literal_global.299
- __block_literal_global.544
- __block_literal_global.577
- __block_literal_global.607
- __block_literal_global.610
- __block_literal_global.629
- __block_literal_global.777
- __block_literal_global.788
- _objc_msgSend$_getMaskLayer:videoLayer:subtitleLayer:closedCaptionLayer:interstitialLayer:
- _objc_msgSend$_preferredLocalizationLanguage
- _objc_retainAutoreleaseReturnValue

```
