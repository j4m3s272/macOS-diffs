## ImageKit

> `/System/Library/Frameworks/Quartz.framework/Versions/A/Frameworks/ImageKit.framework/Versions/A/ImageKit`

```diff

-1232.0.0.0.0
-  __TEXT.__text: 0x1762d0
-  __TEXT.__auth_stubs: 0x2b30
-  __TEXT.__objc_methlist: 0x20d6c
-  __TEXT.__cstring: 0x1770f
-  __TEXT.__gcc_except_tab: 0xe3c
-  __TEXT.__const: 0x1b78
+1236.0.0.0.0
+  __TEXT.__text: 0x1694f0
+  __TEXT.__auth_stubs: 0x2a30
+  __TEXT.__objc_methlist: 0x1fb0c
+  __TEXT.__cstring: 0x17424
+  __TEXT.__gcc_except_tab: 0xdb0
+  __TEXT.__const: 0x1b68
   __TEXT.__ustring: 0x9c
-  __TEXT.__oslogstring: 0x3e
-  __TEXT.__unwind_info: 0x6958
+  __TEXT.__oslogstring: 0x7c
+  __TEXT.__unwind_info: 0x6838
   __TEXT.__eh_frame: 0x38
-  __TEXT.__objc_classname: 0x2730
-  __TEXT.__objc_methname: 0x3f02d
-  __TEXT.__objc_methtype: 0x102e7
-  __TEXT.__objc_stubs: 0x36540
-  __DATA_CONST.__got: 0x1bf0
-  __DATA_CONST.__const: 0xcf0
-  __DATA_CONST.__objc_classlist: 0xc20
-  __DATA_CONST.__objc_catlist: 0xf8
+  __TEXT.__objc_classname: 0x25b7
+  __TEXT.__objc_methname: 0x3d561
+  __TEXT.__objc_methtype: 0x10191
+  __TEXT.__objc_stubs: 0x34820
+  __DATA_CONST.__got: 0x1b90
+  __DATA_CONST.__const: 0xc90
+  __DATA_CONST.__objc_classlist: 0xba0
+  __DATA_CONST.__objc_catlist: 0xe0
   __DATA_CONST.__objc_protolist: 0x120
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x10fe0
-  __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x9c8
+  __DATA_CONST.__objc_selrefs: 0x10850
+  __DATA_CONST.__objc_protorefs: 0x18
+  __DATA_CONST.__objc_superrefs: 0x958
   __DATA_CONST.__objc_arraydata: 0x5f8
-  __AUTH_CONST.__auth_got: 0x15b0
+  __AUTH_CONST.__auth_got: 0x1530
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x2490
-  __AUTH_CONST.__cfstring: 0x168e0
-  __AUTH_CONST.__objc_const: 0x31fc8
+  __AUTH_CONST.__const: 0x2420
+  __AUTH_CONST.__cfstring: 0x16500
+  __AUTH_CONST.__objc_const: 0x30418
   __AUTH_CONST.__objc_intobj: 0x630
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_floatobj: 0x170
   __AUTH_CONST.__objc_arrayobj: 0x3a8
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH.__objc_data: 0x7620
-  __DATA.__objc_ivar: 0x2760
-  __DATA.__data: 0x1068
-  __DATA.__bss: 0x807a0
+  __AUTH.__objc_data: 0x7120
+  __DATA.__objc_ivar: 0x263c
+  __DATA.__data: 0x1070
+  __DATA.__bss: 0x807b8
   __DATA.__common: 0x8c
   __DATA_DIRTY.__objc_data: 0x320
-  __DATA_DIRTY.__bss: 0x20
+  __DATA_DIRTY.__bss: 0x10
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /System/Library/Frameworks/QuickLook.framework/Versions/A/QuickLook
   - /System/Library/Frameworks/QuickLookUI.framework/Versions/A/QuickLookUI
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
+  - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
   - /System/Library/Frameworks/_LocationEssentials.framework/Versions/A/_LocationEssentials
   - /System/Library/PrivateFrameworks/CoreUI.framework/Versions/A/CoreUI
   - /System/Library/PrivateFrameworks/DisplayServices.framework/Versions/A/DisplayServices
   - /System/Library/PrivateFrameworks/PerformanceAnalysis.framework/Versions/A/PerformanceAnalysis
+  - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /System/Library/PrivateFrameworks/VisionKitCore.framework/Versions/A/VisionKitCore
   - /usr/lib/libDiagnosticMessagesClient.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 283B99CD-3956-3AEF-AFF8-9757ADDB6E7E
-  Functions: 11197
-  Symbols:   25915
+  UUID: 0CDA4F9D-62CA-3226-8852-0B4D78D09756
+  Functions: 10813
+  Symbols:   25073
   CStrings:  0
 
Symbols:
+ +[IKDVGrabber hasCameraAccess].cold.1
+ +[IKPictureTaker newDefaultParameters]
+ -[IKPictureTaker _cornerMask]
+ -[IKPictureTaker closeForCancelButton]
+ -[IKPictureTaker controller:terminatedWithError:]
+ -[IKPictureTaker interfaceForController:]
+ -[IKPictureTaker serviceDidLayoutWithSize:]
+ -[IKPictureTaker serviceInterfaceForController:]
+ -[IKPictureTaker serviceRequestsCloseForCancelButton]
+ -[IKPictureTaker serviceRequestsCloseForDoneButtonWithOutputImage:imageHasChanged:recentPictureID:cropRect:screenCropRect:]
+ -[IKPictureTaker tearDownRemoteViewController]
+ -[IKPictureTaker withRemoteViewController:]
+ -[IKPictureTakerCropView IKDVGrabberUpdated:]
+ -[IKPictureTakerCropView __isRoomWellLit:size:bpr:skipFirstComponent:spp:]
+ -[IKPictureTakerCropView _finalizeDirectTakePicture]
+ -[IKPictureTakerCropView abortTakePicture]
+ -[IKPictureTakerCropView cameraIsGone:]
+ -[IKPictureTakerCropView cameraNotConnectedText]
+ -[IKPictureTakerCropView cameraOffImage]
+ -[IKPictureTakerCropView cameraOffText]
+ -[IKPictureTakerCropView cameraPictureNotification:]
+ -[IKPictureTakerCropView cropElementDidLiveUpdate:]
+ -[IKPictureTakerCropView dealloc]
+ -[IKPictureTakerCropView directTakePicture]
+ -[IKPictureTakerCropView disposeAudio]
+ -[IKPictureTakerCropView drawIrisClosedInRect:]
+ -[IKPictureTakerCropView drawPositioningCircle]
+ -[IKPictureTakerCropView drawRect:]
+ -[IKPictureTakerCropView fireNextCameraSequence]
+ -[IKPictureTakerCropView initWithCoder:]
+ -[IKPictureTakerCropView initWithFrame:]
+ -[IKPictureTakerCropView irisClosed:]
+ -[IKPictureTakerCropView irisOpened:]
+ -[IKPictureTakerCropView isIrisClosed]
+ -[IKPictureTakerCropView isLiveCapturing]
+ -[IKPictureTakerCropView isRoomWellLit]
+ -[IKPictureTakerCropView isTakingPicture]
+ -[IKPictureTakerCropView keyDown:]
+ -[IKPictureTakerCropView pickerViewCommonInit]
+ -[IKPictureTakerCropView resetCursorRects]
+ -[IKPictureTakerCropView scheduleCameraPictureNotificationAfterDelay:]
+ -[IKPictureTakerCropView setCameraCaptureDelay:]
+ -[IKPictureTakerCropView setCountdownDelegate:]
+ -[IKPictureTakerCropView setDisableCountDown:]
+ -[IKPictureTakerCropView setDisableFlash:]
+ -[IKPictureTakerCropView setFlashColor:]
+ -[IKPictureTakerCropView setFlashFallTime:]
+ -[IKPictureTakerCropView setFlashRiseTime:]
+ -[IKPictureTakerCropView setFlashSaturation:]
+ -[IKPictureTakerCropView setFlashSustainTime:]
+ -[IKPictureTakerCropView setupAudio]
+ -[IKPictureTakerCropView startListeningForCameraEvents]
+ -[IKPictureTakerCropView startLiveCapture]
+ -[IKPictureTakerCropView startSequenceGrabber]
+ -[IKPictureTakerCropView stopListeningForCameraEvents]
+ -[IKPictureTakerCropView stopLiveCapture]
+ -[IKPictureTakerCropView stopSequenceGrabber]
+ -[IKPictureTakerCropView takePicture]
+ GCC_except_table22
+ IKPictureTakerHostInterface.cold.1
+ IKPictureTakerHostInterface.hostInterface
+ IKPictureTakerHostInterface.onceToken
+ IKPictureTakerServiceInterface.cold.1
+ IKPictureTakerServiceInterface.onceToken
+ IKPictureTakerServiceInterface.serviceInterface
+ OBJC_IVAR_$_IKPictureTaker._cropRect
+ OBJC_IVAR_$_IKPictureTaker._outputImage
+ OBJC_IVAR_$_IKPictureTaker._recentPictureID
+ OBJC_IVAR_$_IKPictureTaker._remoteViewController
+ OBJC_IVAR_$_IKPictureTaker._screenCropRect
+ OBJC_IVAR_$_IKPictureTakerCropView._cameraCaptureDelay
+ OBJC_IVAR_$_IKPictureTakerCropView._cameraDisconnected
+ OBJC_IVAR_$_IKPictureTakerCropView._cameraGrabSizeValid
+ OBJC_IVAR_$_IKPictureTakerCropView._cameraNotConnectedText
+ OBJC_IVAR_$_IKPictureTakerCropView._cameraState
+ OBJC_IVAR_$_IKPictureTakerCropView._cameraStateCount
+ OBJC_IVAR_$_IKPictureTakerCropView._cameraTimer
+ OBJC_IVAR_$_IKPictureTakerCropView._countdownDelegate
+ OBJC_IVAR_$_IKPictureTakerCropView._countdownNotePlayer
+ OBJC_IVAR_$_IKPictureTakerCropView._didAbortCapture
+ OBJC_IVAR_$_IKPictureTakerCropView._disableCountDown
+ OBJC_IVAR_$_IKPictureTakerCropView._disableFlash
+ OBJC_IVAR_$_IKPictureTakerCropView._displayCameraDot
+ OBJC_IVAR_$_IKPictureTakerCropView._flashColor
+ OBJC_IVAR_$_IKPictureTakerCropView._flashFallTime
+ OBJC_IVAR_$_IKPictureTakerCropView._flashRiseTime
+ OBJC_IVAR_$_IKPictureTakerCropView._flashSaturation
+ OBJC_IVAR_$_IKPictureTakerCropView._flashSustainTime
+ OBJC_IVAR_$_IKPictureTakerCropView._irisListener
+ OBJC_IVAR_$_IKPictureTakerCropView._liveFeed
+ OBJC_IVAR_$_IKPictureTakerCropView._panHelpText
+ OBJC_IVAR_$_IKPictureTakerCropView._roomIsWellLit
+ OBJC_IVAR_$_IKPictureTakerCropView._seqGrabTimer
+ OBJC_IVAR_$_IKPictureTakerCropView._shouldSendUpdateNotice
+ OBJC_IVAR_$_IKPictureTakerCropView._showPanHelpText
+ OBJC_IVAR_$_IKPictureTakerCropView._takingPicture
+ OBJC_IVAR_$_IKPictureTakerCropView._waitingForFirstFrame
+ _CADynamicRangeHigh
+ _CADynamicRangeStandard
+ _IKPictureTakerHostInterface
+ _IKPictureTakerServiceInterface
+ _OBJC_CLASS_$_IKPictureTakerCropView
+ _OBJC_CLASS_$_NSRemoteViewControllerWithDelegate
+ _OBJC_CLASS_$_NSRemoteViewControllerWithDelegateParameters
+ _OBJC_CLASS_$_UTType
+ _OBJC_METACLASS_$_IKPictureTakerCropView
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _UTTypeJPEG
+ _UTTypePNG
+ _UTTypeRAWImage
+ _UTTypeTIFF
+ _ZN5FWLib7MatcherC2EP14__CFDictionaryPKcP11__CFRunLoop.cold.1
+ _ZN5FWLib8ListenerC2EjP11__CFRunLoopPK10__CFString.cold.3
+ __109-[IKImageContentView _setImageFromImageSource:imageAtIndex:preserveAnnotations:displayProperties:completion:]_block_invoke.96
+ __43-[IKPictureTaker withRemoteViewController:]_block_invoke.cold.1
+ __46-[IKImageContentView _loadBackgroundThumbnail]_block_invoke.187
+ __46-[IKImageContentView _loadBackgroundThumbnail]_block_invoke.190
+ __63-[IKProfilePictureView pictureTakerValidated:code:contextInfo:]_block_invoke.279
+ __72-[IKImageContentView loadBlocksInScaledSourceRect:usingBlockCollection:]_block_invoke.176
+ __75-[IKImageContentView setZoomFactor:centeredAtImagePoint:animate:stickyFit:]_block_invoke.145
+ __75-[IKImageContentView setZoomFactor:centeredAtImagePoint:animate:stickyFit:]_block_invoke.148
+ __OBJC_$_CLASS_METHODS_NSColor(IKAdditions|IKScan)
+ __OBJC_$_CLASS_METHODS_NSImage(IKAdditions|IKAdvancedScanner|IKProfilePictureViewAdditions|IKScan)
+ __OBJC_$_INSTANCE_METHODS_IKPictureTakerCropView
+ __OBJC_$_INSTANCE_METHODS_NSImage(IKAdditions|IKAdvancedScanner|IKProfilePictureViewAdditions|IKScan)
+ __OBJC_$_INSTANCE_VARIABLES_IKPictureTakerCropView
+ __OBJC_$_PROP_LIST_IKPictureTaker
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_IKPictureTakerHostInterface
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_IKPictureTakerServiceInterface
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSRemoteViewControllerDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_CALayerDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_NSRemoteViewControllerDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CALayerDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_IKPictureTakerHostInterface
+ __OBJC_$_PROTOCOL_METHOD_TYPES_IKPictureTakerServiceInterface
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSRemoteViewControllerDelegate
+ __OBJC_$_PROTOCOL_REFS_CALayerDelegate
+ __OBJC_$_PROTOCOL_REFS_NSRemoteViewControllerDelegate
+ __OBJC_CLASS_PROTOCOLS_$_IKImageContentView
+ __OBJC_CLASS_PROTOCOLS_$_IKImageViewLayerQueue
+ __OBJC_CLASS_PROTOCOLS_$_IKPictureTaker
+ __OBJC_CLASS_RO_$_IKPictureTakerCropView
+ __OBJC_LABEL_PROTOCOL_$_CALayerDelegate
+ __OBJC_LABEL_PROTOCOL_$_IKPictureTakerHostInterface
+ __OBJC_LABEL_PROTOCOL_$_IKPictureTakerServiceInterface
+ __OBJC_LABEL_PROTOCOL_$_NSRemoteViewControllerDelegate
+ __OBJC_METACLASS_RO_$_IKPictureTakerCropView
+ __OBJC_PROTOCOL_$_CALayerDelegate
+ __OBJC_PROTOCOL_$_IKPictureTakerHostInterface
+ __OBJC_PROTOCOL_$_IKPictureTakerServiceInterface
+ __OBJC_PROTOCOL_$_NSRemoteViewControllerDelegate
+ __OBJC_PROTOCOL_REFERENCE_$_IKPictureTakerHostInterface
+ __OBJC_PROTOCOL_REFERENCE_$_IKPictureTakerServiceInterface
+ ___110-[IKPictureTaker beginPictureTakerPopoverForView:withDelegate:relativeRect:source:didEndSelector:contextInfo:]_block_invoke
+ ___110-[IKPictureTaker beginPictureTakerPopoverForView:withDelegate:relativeRect:source:didEndSelector:contextInfo:]_block_invoke_2
+ ___26-[IKPictureTaker runModal]_block_invoke
+ ___26-[IKPictureTaker runModal]_block_invoke_2
+ ___30+[IKDVGrabber hasCameraAccess]_block_invoke
+ ___43-[IKPictureTaker withRemoteViewController:]_block_invoke
+ ___75-[IKPictureTaker beginPictureTakerWithDelegate:didEndSelector:contextInfo:]_block_invoke
+ ___75-[IKPictureTaker beginPictureTakerWithDelegate:didEndSelector:contextInfo:]_block_invoke_2
+ ___90-[IKPictureTaker beginPictureTakerSheetForWindow:withDelegate:didEndSelector:contextInfo:]_block_invoke
+ ___90-[IKPictureTaker beginPictureTakerSheetForWindow:withDelegate:didEndSelector:contextInfo:]_block_invoke_2
+ ___IKPictureTakerHostInterface_block_invoke
+ ___IKPictureTakerServiceInterface_block_invoke
+ ___block_descriptor_104_e8_32o40o48o_e18_v24?0{CGSize=dd}8l
+ ___block_descriptor_112_e8_32o40o48o_e5_v8?0l
+ ___block_descriptor_40_e8_32o_e18_v24?0{CGSize=dd}8l
+ ___block_descriptor_48_e8_32o40b_e44_v24?0"NSRemoteViewController"8"NSError"16l
+ ___block_descriptor_64_e8_32o40o_e18_v24?0{CGSize=dd}8l
+ ___block_descriptor_72_e8_32o40o48o_e18_v24?0{CGSize=dd}8l
+ ___block_descriptor_72_e8_32o40o48o_e5_v8?0l
+ ___block_descriptor_tmp
+ ___ikpt_default_log_block_invoke
+ __block_literal_global.163
+ __block_literal_global.49
+ __block_literal_global.7
+ _ikpt_default_log
+ _objc_msgSend$_cornerMask
+ _objc_msgSend$closeForCancelButton
+ _objc_msgSend$conformsToType:
+ _objc_msgSend$disconnect
+ _objc_msgSend$hostBeginPictureTakerPopoverWithSource:layoutCompletionHandler:
+ _objc_msgSend$hostBeginPictureTakerSheetWithLayoutCompletionHandler:
+ _objc_msgSend$hostBeginPictureTakerWithLayoutCompletionHandler:
+ _objc_msgSend$hostPanelDidBecomeKey
+ _objc_msgSend$hostPanelShouldClose
+ _objc_msgSend$hostPanelWillClose
+ _objc_msgSend$hostPanelWillRunModalWithLayoutCompletionHandler:
+ _objc_msgSend$imageByColorMatchingColorSpaceToWorkingSpace:
+ _objc_msgSend$imageByColorMatchingWorkingSpaceToColorSpace:
+ _objc_msgSend$imageByPremultiplyingAlpha
+ _objc_msgSend$imageByUnpremultiplyingAlpha
+ _objc_msgSend$newDefaultParameters
+ _objc_msgSend$pictureTakerViewController
+ _objc_msgSend$preferredDynamicRange
+ _objc_msgSend$requestViewController:connectionHandler:
+ _objc_msgSend$serviceDidLayoutWithSize:
+ _objc_msgSend$serviceViewControllerProxy
+ _objc_msgSend$setConfigurationValue:forKey:
+ _objc_msgSend$setHostAppClientParameters:
+ _objc_msgSend$setPreferredDynamicRange:
+ _objc_msgSend$setServiceBundleIdentifier:
+ _objc_msgSend$setServiceViewControllerClassName:
+ _objc_msgSend$setUsesLayerMasking:
+ _objc_msgSend$tearDownRemoteViewController
+ _objc_msgSend$typeWithIdentifier:
+ _objc_msgSend$withRemoteViewController:
+ hasCameraAccess.isPictureTakerService
+ hasCameraAccess.onceToken
+ ikpt_default_log.cold.1
+ ikpt_default_log.log
+ ikpt_default_log.once
- +[IKImageViewUtils _commonOptionsForImageFromSource:wantsEDR:].cold.1
- +[IKImageViewUtils _newScaledImageFromSource:index:imageScale:wantsEDR:canUseExistingThumbnail:displayProperties:].cold.1
- +[IKPTEditorController cropSize]
- +[IKPTImporterController loadingRecentsLabel]
- +[IKPTImporterController noItemsLabel]
- +[IKPTSidebar minimalWidthForItemTitles:]
- +[IKPTSidebarRowView newLabel]
- +[IKPictureTaker bundle]
- +[IKPictureTakerRecentsManager defaultManager]
- +[NSColor(IKPictureTakerAdditions) IKIPMenuWindowBackgroundColor]
- -[IKImageView2 setUsesTiles:]
- -[IKImageView2 usesTiles]
- -[IKImageView2(IKImageAnalysisOverlayViewDelegate) setRotationAngle:centeredAroundImagePoint:]
- -[IKImageView2(IKImageAnalysisOverlayViewDelegate) setRotationAngleWithAnimation:aroundImagePoint:duration:]
- -[IKPTArrowButton capsulePathInRect:]
- -[IKPTArrowButton capsuleRectForDirection]
- -[IKPTArrowButton checkPoint:]
- -[IKPTArrowButton dealloc]
- -[IKPTArrowButton direction]
- -[IKPTArrowButton drawCapsule]
- -[IKPTArrowButton drawHoverTarget]
- -[IKPTArrowButton drawRect:]
- -[IKPTArrowButton hoverRectForDirection]
- -[IKPTArrowButton index]
- -[IKPTArrowButton initWithFrame:]
- -[IKPTArrowButton isOpaque]
- -[IKPTArrowButton leftArrowPathInRect:]
- -[IKPTArrowButton mouseDown:]
- -[IKPTArrowButton mouseDownCanMoveWindow]
- -[IKPTArrowButton mouseEntered:]
- -[IKPTArrowButton mouseExited:]
- -[IKPTArrowButton mouseUp:]
- -[IKPTArrowButton rightArrowPathInRect:]
- -[IKPTArrowButton setDirection:]
- -[IKPTArrowButton setIndex:]
- -[IKPTArrowButton setIndex:count:]
- -[IKPTArrowButton sizeForString]
- -[IKPTArrowButton updateTrackingRect]
- -[IKPTArrowButton viewDidMoveToWindow]
- -[IKPTBackgroundWindow initWithContentRect:screen:]
- -[IKPTBorderView backgroundColor]
- -[IKPTBorderView borderColor]
- -[IKPTBorderView borders]
- -[IKPTBorderView dealloc]
- -[IKPTBorderView drawRect:]
- -[IKPTBorderView isOpaque]
- -[IKPTBorderView setBackgroundColor:]
- -[IKPTBorderView setBorderColor:]
- -[IKPTBorderView setBorders:]
- -[IKPTCenteredTextLayer boxSize]
- -[IKPTCenteredTextLayer dealloc]
- -[IKPTCenteredTextLayer drawInContext:]
- -[IKPTCenteredTextLayer init]
- -[IKPTCenteredTextLayer setBoxSize:]
- -[IKPTCenteredTextLayer setString:]
- -[IKPTCenteredTextLayer string]
- -[IKPTContentViewController allPotentialSourceTitles]
- -[IKPTContentViewController attachedView]
- -[IKPTContentViewController cacheCurrentPictureAsRecent]
- -[IKPTContentViewController cameraButton]
- -[IKPTContentViewController cancelButton]
- -[IKPTContentViewController chooseButton]
- -[IKPTContentViewController computedSidebarWidth]
- -[IKPTContentViewController contentSizeForCropAreaSize:]
- -[IKPTContentViewController copy:]
- -[IKPTContentViewController countdownTabView]
- -[IKPTContentViewController countdownView]
- -[IKPTContentViewController cropRect]
- -[IKPTContentViewController currentMode]
- -[IKPTContentViewController currentPictureAsRecent]
- -[IKPTContentViewController currentPictureFromRecents]
- -[IKPTContentViewController cut:]
- -[IKPTContentViewController dealloc]
- -[IKPTContentViewController effectsController:didSelectComposition:]
- -[IKPTContentViewController effectsController:willSelectComposition:]
- -[IKPTContentViewController fxButton]
- -[IKPTContentViewController gridSelectionScreenRect]
- -[IKPTContentViewController imageView]
- -[IKPTContentViewController initWithPictureTaker:initialSource:]
- -[IKPTContentViewController initialSource]
- -[IKPTContentViewController invalidateContents]
- -[IKPTContentViewController isInCameraMode]
- -[IKPTContentViewController isRunningCameraCountDown]
- -[IKPTContentViewController largerButton]
- -[IKPTContentViewController layerSuperview]
- -[IKPTContentViewController noteContentDidChange]
- -[IKPTContentViewController paste:]
- -[IKPTContentViewController pictureTakerViewBox]
- -[IKPTContentViewController pictureTaker]
- -[IKPTContentViewController popoverDidClose:]
- -[IKPTContentViewController popoverDidShow:]
- -[IKPTContentViewController popoverShouldClose:]
- -[IKPTContentViewController popoverWillClose:]
- -[IKPTContentViewController popoverWillShow:]
- -[IKPTContentViewController selectSource:]
- -[IKPTContentViewController selectedViewController]
- -[IKPTContentViewController setAttachedView:]
- -[IKPTContentViewController setButton]
- -[IKPTContentViewController setInitialSource:]
- -[IKPTContentViewController setMode:options:]
- -[IKPTContentViewController setSelectedViewController:]
- -[IKPTContentViewController setViewControllers:]
- -[IKPTContentViewController setupSourceSelector]
- -[IKPTContentViewController setupSources]
- -[IKPTContentViewController setupViews]
- -[IKPTContentViewController shouldShowSource:]
- -[IKPTContentViewController slider]
- -[IKPTContentViewController smallerButton]
- -[IKPTContentViewController sourceSelector]
- -[IKPTContentViewController switchToCamera]
- -[IKPTContentViewController switchToCurrentPicture]
- -[IKPTContentViewController switchToDefaults]
- -[IKPTContentViewController titleForSource:]
- -[IKPTContentViewController updateChildViewControllersContentLayoutForCropAreaSize:]
- -[IKPTContentViewController updateContentLayoutForCropAreaSize:sideBarTopMargin:]
- -[IKPTContentViewController updateCustomSources]
- -[IKPTContentViewController updateSourceSelector]
- -[IKPTContentViewController usesBlackStyle]
- -[IKPTContentViewController validateMenuItem:]
- -[IKPTContentViewController viewControllers]
- -[IKPTCountdownView drawImage:inRect:]
- -[IKPTCountdownView drawRect:]
- -[IKPTCountdownView initWithFrame:]
- -[IKPTCountdownView nextCounter]
- -[IKPTCountdownView resetCounter]
- -[IKPTEditorController cameraButton]
- -[IKPTEditorController cancelButton]
- -[IKPTEditorController chooseButton]
- -[IKPTEditorController countdownView]
- -[IKPTEditorController cropView]
- -[IKPTEditorController doneButton]
- -[IKPTEditorController editorTabView]
- -[IKPTEditorController effectsButton]
- -[IKPTEditorController ikPreferredContentSizeForCropAreaSize:]
- -[IKPTEditorController ikpt_contentViewController]
- -[IKPTEditorController isLiveCapturing]
- -[IKPTEditorController loadView]
- -[IKPTEditorController maxSizeButton]
- -[IKPTEditorController minSizeButton]
- -[IKPTEditorController pictureTakerForRecentPicturesButton:]
- -[IKPTEditorController setCameraButton:]
- -[IKPTEditorController setCancelButton:]
- -[IKPTEditorController setChooseButton:]
- -[IKPTEditorController setCountdownView:]
- -[IKPTEditorController setCropView:]
- -[IKPTEditorController setDoneButton:]
- -[IKPTEditorController setEditorTabView:]
- -[IKPTEditorController setEffectsButton:]
- -[IKPTEditorController setIkpt_contentViewController:]
- -[IKPTEditorController setLiveCapturing:]
- -[IKPTEditorController setMaxSizeButton:]
- -[IKPTEditorController setMinSizeButton:]
- -[IKPTEditorController setZoomSlider:]
- -[IKPTEditorController updateContentLayoutForCropAreaSize:]
- -[IKPTEditorController zoomSlider]
- -[IKPTEffectsController compositionPickerView:didSelectComposition:]
- -[IKPTEffectsController compositionPickerView:willSelectComposition:]
- -[IKPTEffectsController compositionPickerViewDidStartAnimating:]
- -[IKPTEffectsController compositionPickerViewShouldStackCompositionsOnSelection:]
- -[IKPTEffectsController compositionPickerViewWillStopAnimating:]
- -[IKPTEffectsController dealloc]
- -[IKPTEffectsController ikpt_contentViewController]
- -[IKPTEffectsController loadView]
- -[IKPTEffectsController pickerView]
- -[IKPTEffectsController qcIdentifier]
- -[IKPTEffectsController selectedQCIdentifier]
- -[IKPTEffectsController setIkpt_contentViewController:]
- -[IKPTEffectsController setImage:]
- -[IKPTEffectsController setQcIdentifier:]
- -[IKPTEffectsController setSelectedComposition:]
- -[IKPTEffectsController setZoomRect:]
- -[IKPTEffectsController setupPickerView]
- -[IKPTEffectsController startAnimation]
- -[IKPTGridMaskLayer drawInContext:]
- -[IKPTImporterController awakeFromNib]
- -[IKPTImporterController cancel:]
- -[IKPTImporterController cancelButton]
- -[IKPTImporterController concludeDragOperation:]
- -[IKPTImporterController currentPictureFromRecents]
- -[IKPTImporterController dealloc]
- -[IKPTImporterController displayMessage:boldMessageRange:forSource:conditionedOnEmptySource:]
- -[IKPTImporterController displayMessage:forSource:conditionedOnEmptySource:]
- -[IKPTImporterController draggingEntered:]
- -[IKPTImporterController draggingUpdated:]
- -[IKPTImporterController edit:]
- -[IKPTImporterController editButton]
- -[IKPTImporterController gridSelectionScreenRect]
- -[IKPTImporterController hideMessageLayerForSource:]
- -[IKPTImporterController ikPreferredContentSize]
- -[IKPTImporterController ikpt_contentViewController]
- -[IKPTImporterController imageBrowser:cellWasDoubleClickedAtIndex:]
- -[IKPTImporterController imageBrowser:itemAtIndex:]
- -[IKPTImporterController imageBrowser:removeItemsAtIndexes:]
- -[IKPTImporterController imageBrowserSelectionDidChange:]
- -[IKPTImporterController imageBrowser]
- -[IKPTImporterController importDroppedImage:]
- -[IKPTImporterController initWithNibName:bundle:]
- -[IKPTImporterController invalidateContents]
- -[IKPTImporterController layer:shouldInheritContentsScale:fromWindow:]
- -[IKPTImporterController loadView]
- -[IKPTImporterController messageLayerAttributes]
- -[IKPTImporterController messageLayerBoldTextAttributes]
- -[IKPTImporterController numberOfItemsInImageBrowser:]
- -[IKPTImporterController paste:]
- -[IKPTImporterController performDragOperation:]
- -[IKPTImporterController prepareForDragOperation:]
- -[IKPTImporterController selectedSourceID]
- -[IKPTImporterController set:]
- -[IKPTImporterController setButton]
- -[IKPTImporterController setCancelButton:]
- -[IKPTImporterController setEditButton:]
- -[IKPTImporterController setIkpt_contentViewController:]
- -[IKPTImporterController setImageBrowser:]
- -[IKPTImporterController setSelectedImage]
- -[IKPTImporterController setSelectedSourceID:]
- -[IKPTImporterController setSetButton:]
- -[IKPTImporterController setupContentLayers]
- -[IKPTImporterController shouldAcceptDrop:]
- -[IKPTImporterController sourceArrayWithPadding:fillEmpty:addCurrentIfNeeded:]
- -[IKPTImporterController updateContentLayout]
- -[IKPTImporterController updateCustomSourcesWithAddedSources:removedSources:]
- -[IKPTImporterController updateRecentPictures]
- -[IKPTImporterController updateSampleUserPicturesUsingQL:]
- -[IKPTSidebar acceptsFirstResponder]
- -[IKPTSidebar addItemWithTitle:]
- -[IKPTSidebar becomeFirstResponder]
- -[IKPTSidebar commonInit]
- -[IKPTSidebar dealloc]
- -[IKPTSidebar drawBackgroundInClipRect:]
- -[IKPTSidebar highlightSelectionInClipRect:]
- -[IKPTSidebar indexOfItem:]
- -[IKPTSidebar indexOfItemWithTag:]
- -[IKPTSidebar indexOfItemWithTitle:]
- -[IKPTSidebar indexOfSelectedItem]
- -[IKPTSidebar indexOfVisibleItemWithTag:]
- -[IKPTSidebar initWithCoder:]
- -[IKPTSidebar initWithFrame:]
- -[IKPTSidebar insertItemWithTitle:atIndex:]
- -[IKPTSidebar isOpaque]
- -[IKPTSidebar itemArray]
- -[IKPTSidebar itemAtIndex:]
- -[IKPTSidebar itemAtVisibleIndex:]
- -[IKPTSidebar itemWithTitle:]
- -[IKPTSidebar lastItem]
- -[IKPTSidebar makeViewWithIdentifier:owner:]
- -[IKPTSidebar mouseDown:]
- -[IKPTSidebar numberOfItems]
- -[IKPTSidebar numberOfRowsInTableView:]
- -[IKPTSidebar reloadData]
- -[IKPTSidebar removeAllItems]
- -[IKPTSidebar removeItemAtIndex:]
- -[IKPTSidebar removeItemWithTitle:]
- -[IKPTSidebar resignFirstResponder]
- -[IKPTSidebar selectItemWithTag:]
- -[IKPTSidebar selectedItem]
- -[IKPTSidebar setItemHidden:forTag:]
- -[IKPTSidebar setItemTitle:forTag:]
- -[IKPTSidebar tableView:viewForTableColumn:row:]
- -[IKPTSidebar tableViewSelectionDidChange:]
- -[IKPTSidebarRowView dealloc]
- -[IKPTSidebarRowView initWithFrame:]
- -[IKPTSidebarRowView layoutLabel]
- -[IKPTSidebarRowView setFrame:]
- -[IKPTSidebarRowView setSelected:]
- -[IKPTSidebarRowView setTitle:]
- -[IKPTSidebarRowView title]
- -[IKPTTabView updateConstraints]
- -[IKPictureTaker _getOriginalNSImageWithOriginalData]
- -[IKPictureTaker _saveRecents]
- -[IKPictureTaker _setInputIKImage:]
- -[IKPictureTaker _setupPanelContents]
- -[IKPictureTaker _setupPanelForDelegate:didEndSelector:contextInfo:]
- -[IKPictureTaker _updateCameraButton]
- -[IKPictureTaker acceptsDrop]
- -[IKPictureTaker adjustZoomSliderValue]
- -[IKPictureTaker animates]
- -[IKPictureTaker cameraButton:]
- -[IKPictureTaker cameraStatusDidChange:]
- -[IKPictureTaker cancelButton:]
- -[IKPictureTaker cancelDelayedPicture]
- -[IKPictureTaker chooseButton:]
- -[IKPictureTaker contentIsInPanel]
- -[IKPictureTaker cropAreaSize]
- -[IKPictureTaker cropInfo]
- -[IKPictureTaker cropRectFromView:]
- -[IKPictureTaker delayedPictureTaking:]
- -[IKPictureTaker doneButton:]
- -[IKPictureTaker finalize]
- -[IKPictureTaker fxButtonClicked:]
- -[IKPictureTaker handlePictureTakenNotification:]
- -[IKPictureTaker handleTakePictureAbortedNotification:]
- -[IKPictureTaker ikpt_contentViewController]
- -[IKPictureTaker imageChosenFromPanel:returnCode:contextInfo:]
- -[IKPictureTaker imageCropView:didReceiveDraggedImage:]
- -[IKPictureTaker imageCropView:updateComponentStateWithZoomValue:withZoomControlsEnabled:]
- -[IKPictureTaker imageCropViewEditedImageDidChange:]
- -[IKPictureTaker importer:willPopupRecentItems:]
- -[IKPictureTaker inputImageData]
- -[IKPictureTaker inputImageWrapper]
- -[IKPictureTaker invalidateOutputCache]
- -[IKPictureTaker isTakingPicture]
- -[IKPictureTaker layoutPanel]
- -[IKPictureTaker maximizeSize:]
- -[IKPictureTaker minimizeSize:]
- -[IKPictureTaker modalMode]
- -[IKPictureTaker moveSliderWithIncrement:]
- -[IKPictureTaker outputImageWithSize:]
- -[IKPictureTaker panelHostView]
- -[IKPictureTaker performCancel]
- -[IKPictureTaker qcPickerDidValidate:]
- -[IKPictureTaker removeAllEffects]
- -[IKPictureTaker selectedRecentPicture]
- -[IKPictureTaker sendCancelToOwner]
- -[IKPictureTaker setAcceptsDrop:]
- -[IKPictureTaker setAnimates:]
- -[IKPictureTaker setCropAreaSize:]
- -[IKPictureTaker setCropInfo:]
- -[IKPictureTaker setDefaultCropIsZoomToFit:]
- -[IKPictureTaker setDefaultParameters]
- -[IKPictureTaker setFirstRecentPictureAsImageInput]
- -[IKPictureTaker setImageAtPath:]
- -[IKPictureTaker setImageHasChanged:]
- -[IKPictureTaker setImageWithPickedImage:]
- -[IKPictureTaker setRecentPictureAsImageInput:]
- -[IKPictureTaker setupContentControllerWithInitialSource:]
- -[IKPictureTaker setupPanelDecoration]
- -[IKPictureTaker shouldShowEffects]
- -[IKPictureTaker showSourceSelector]
- -[IKPictureTaker sidebarTopMarginForCloseButton]
- -[IKPictureTaker stopLiveCapture]
- -[IKPictureTaker takeAPicture]
- -[IKPictureTaker updateButtonState]
- -[IKPictureTaker updateButtonVisibility]
- -[IKPictureTaker zoomSliderAction:]
- -[IKPictureTakerRecentPicture finalize]
- -[IKPictureTakerRecentsManager addRecent:]
- -[IKPictureTakerRecentsManager addRecent:includingCurrent:]
- -[IKPictureTakerRecentsManager bestRepresentationForRecentPicture:]
- -[IKPictureTakerRecentsManager clearRecents:]
- -[IKPictureTakerRecentsManager dealloc]
- -[IKPictureTakerRecentsManager eraseRecentPictures:async:]
- -[IKPictureTakerRecentsManager init]
- -[IKPictureTakerRecentsManager originalImageForRecentPicture:]
- -[IKPictureTakerRecentsManager pullRecentPicturesAsync:]
- -[IKPictureTakerRecentsManager pushRecentPicturesAsync:]
- -[IKPictureTakerRecentsManager recentPictureWithID:]
- -[IKPictureTakerRecentsManager recentPictureWithInfo:thumbnail:]
- -[IKPictureTakerRecentsManager recentPictures]
- -[IKPictureTakerRecentsManager recentsService]
- -[IKPictureTakerRecentsManager removeRecent:]
- -[IKPictureTakerRecentsManager setRecentPictureAsCurrent:]
- -[IKPictureTakerRecentsManager updateRecentPicture:setCropInfo:smallIcon:]
- -[IKPictureTakerRecentsManager userPictureData]
- -[IKPictureTakerView IKDVGrabberUpdated:]
- -[IKPictureTakerView __isRoomWellLit:size:bpr:skipFirstComponent:spp:]
- -[IKPictureTakerView _finalizeDirectTakePicture]
- -[IKPictureTakerView abortTakePicture]
- -[IKPictureTakerView cameraIsGone:]
- -[IKPictureTakerView cameraNotConnectedText]
- -[IKPictureTakerView cameraOffImage]
- -[IKPictureTakerView cameraOffText]
- -[IKPictureTakerView cameraPictureNotification:]
- -[IKPictureTakerView cropElementDidLiveUpdate:]
- -[IKPictureTakerView dealloc]
- -[IKPictureTakerView directTakePicture]
- -[IKPictureTakerView disposeAudio]
- -[IKPictureTakerView drawIrisClosedInRect:]
- -[IKPictureTakerView drawPositioningCircle]
- -[IKPictureTakerView drawRect:]
- -[IKPictureTakerView fireNextCameraSequence]
- -[IKPictureTakerView initWithCoder:]
- -[IKPictureTakerView initWithFrame:]
- -[IKPictureTakerView irisClosed:]
- -[IKPictureTakerView irisOpened:]
- -[IKPictureTakerView isIrisClosed]
- -[IKPictureTakerView isLiveCapturing]
- -[IKPictureTakerView isRoomWellLit]
- -[IKPictureTakerView isTakingPicture]
- -[IKPictureTakerView keyDown:]
- -[IKPictureTakerView pickerViewCommonInit]
- -[IKPictureTakerView resetCursorRects]
- -[IKPictureTakerView scheduleCameraPictureNotificationAfterDelay:]
- -[IKPictureTakerView setCameraCaptureDelay:]
- -[IKPictureTakerView setCountdownDelegate:]
- -[IKPictureTakerView setDisableCountDown:]
- -[IKPictureTakerView setDisableFlash:]
- -[IKPictureTakerView setFlashColor:]
- -[IKPictureTakerView setFlashFallTime:]
- -[IKPictureTakerView setFlashRiseTime:]
- -[IKPictureTakerView setFlashSaturation:]
- -[IKPictureTakerView setFlashSustainTime:]
- -[IKPictureTakerView setupAudio]
- -[IKPictureTakerView startListeningForCameraEvents]
- -[IKPictureTakerView startLiveCapture]
- -[IKPictureTakerView startSequenceGrabber]
- -[IKPictureTakerView stopListeningForCameraEvents]
- -[IKPictureTakerView stopLiveCapture]
- -[IKPictureTakerView stopSequenceGrabber]
- -[IKPictureTakerView takePicture]
- -[IKProfilePictureAttributedImage image]
- -[IKProfilePictureAttributedImage name]
- -[IKProfilePictureAttributedImage setImage:]
- -[IKProfilePictureAttributedImage setName:]
- -[IKProfilePictureAttributedImage setSource:]
- -[IKProfilePictureAttributedImage source]
- -[IKViewController didBecomeVisible]
- -[IKViewController invalidateContents]
- -[IKViewController isLoaded]
- -[IKViewController loadView]
- -[IKViewController setIsLoaded:]
- -[NSArray(IKPictureTakerAdditions) IKIPArrayByApplyingSelector:]
- -[NSArray(IKPictureTakerAdditions) IKIPArrayByApplyingSelector:withObject:]
- -[NSArray(IKPictureTakerAdditions) IKIPContainsObjectIdenticalTo:]
- -[NSFileManager(IKPictureTakerAdditions) IKIPMakeDirectoriesInPath:mode:]
- -[NSImage(IKPTImporterController_Extensions) ik_fullResolutionFileURL]
- -[NSImage(IKPTImporterController_Extensions) setIk_fullResolutionFileURL:]
- -[NSImage(IKPictureTakerAdditions) IKIPDataWithMaxSize:type:compression:]
- -[NSImage(IKPictureTakerAdditions) IKIPDrawNicelyScaledInRect:inView:operation:fraction:]
- -[NSImage(IKPictureTakerAdditions) IKIPDrawNicelyScaledInRect:operation:fraction:]
- -[NSImage(IKPictureTakerAdditions) IKIPImageWithMaxSize:]
- -[NSImage(IKPictureTakerAdditions) IKIPImageWithMaxSize:withLeftPad:]
- -[NSImage(IKPictureTakerAdditions) IKIPJPEGDataWithMaxSize:compression:]
- -[NSImage(IKPictureTakerAdditions) IKIPLargestRepSize]
- -[NSImage(IKPictureTakerAdditions) IKIPPNGDataWithMaxSize:compression:]
- -[NSWindow(IKPTAdditions) ikSetupWhiteBackground]
- GCC_except_table24
- GCC_except_table36
- GCC_except_table37
- IKImageView2GlowHDREnabled._glowHDREnabled
- IKImageView2GlowHDREnabled.cold.1
- IKImageView2GlowHDREnabled.onceToken
- OBJC_IVAR_$_IKPTArrowButton._active
- OBJC_IVAR_$_IKPTArrowButton._activeRect
- OBJC_IVAR_$_IKPTArrowButton._attr
- OBJC_IVAR_$_IKPTArrowButton._direction
- OBJC_IVAR_$_IKPTArrowButton._displayCapsule
- OBJC_IVAR_$_IKPTArrowButton._index
- OBJC_IVAR_$_IKPTArrowButton._string
- OBJC_IVAR_$_IKPTArrowButton._trackingRectTag
- OBJC_IVAR_$_IKPTBorderView._backgroundColor
- OBJC_IVAR_$_IKPTBorderView._borderColor
- OBJC_IVAR_$_IKPTBorderView._borders
- OBJC_IVAR_$_IKPTCenteredTextLayer._boxSize
- OBJC_IVAR_$_IKPTCenteredTextLayer._string
- OBJC_IVAR_$_IKPTContentViewController._attachedView
- OBJC_IVAR_$_IKPTContentViewController._borderView
- OBJC_IVAR_$_IKPTContentViewController._childControllerHostingView
- OBJC_IVAR_$_IKPTContentViewController._contentDidChange
- OBJC_IVAR_$_IKPTContentViewController._currentMode
- OBJC_IVAR_$_IKPTContentViewController._currentPictureAsRecent
- OBJC_IVAR_$_IKPTContentViewController._currentSourceTag
- OBJC_IVAR_$_IKPTContentViewController._editorController
- OBJC_IVAR_$_IKPTContentViewController._effectsController
- OBJC_IVAR_$_IKPTContentViewController._importerController
- OBJC_IVAR_$_IKPTContentViewController._initialSource
- OBJC_IVAR_$_IKPTContentViewController._pictureTaker
- OBJC_IVAR_$_IKPTContentViewController._popoverWillCloseOnClickOutside
- OBJC_IVAR_$_IKPTContentViewController._selectedViewController
- OBJC_IVAR_$_IKPTContentViewController._sidebarScrollView
- OBJC_IVAR_$_IKPTContentViewController._sourceSelector
- OBJC_IVAR_$_IKPTContentViewController._viewControllers
- OBJC_IVAR_$_IKPTCountdownView._counter
- OBJC_IVAR_$_IKPTEditorController._cameraButton
- OBJC_IVAR_$_IKPTEditorController._cancelButton
- OBJC_IVAR_$_IKPTEditorController._chooseButton
- OBJC_IVAR_$_IKPTEditorController._countdownView
- OBJC_IVAR_$_IKPTEditorController._cropView
- OBJC_IVAR_$_IKPTEditorController._doneButton
- OBJC_IVAR_$_IKPTEditorController._editorTabView
- OBJC_IVAR_$_IKPTEditorController._effectsButton
- OBJC_IVAR_$_IKPTEditorController._ikpt_contentViewController
- OBJC_IVAR_$_IKPTEditorController._maxSizeButton
- OBJC_IVAR_$_IKPTEditorController._minSizeButton
- OBJC_IVAR_$_IKPTEditorController._zoomSlider
- OBJC_IVAR_$_IKPTEffectsController._ikpt_contentViewController
- OBJC_IVAR_$_IKPTEffectsController._pickerView
- OBJC_IVAR_$_IKPTEffectsController._qcIdentifier
- OBJC_IVAR_$_IKPTImporterController._cancelButton
- OBJC_IVAR_$_IKPTImporterController._editButton
- OBJC_IVAR_$_IKPTImporterController._hasInvalidContents
- OBJC_IVAR_$_IKPTImporterController._ikpt_contentViewController
- OBJC_IVAR_$_IKPTImporterController._imageBrowser
- OBJC_IVAR_$_IKPTImporterController._invalidateShowMessageLayer
- OBJC_IVAR_$_IKPTImporterController._messageLayer
- OBJC_IVAR_$_IKPTImporterController._selectedSourceID
- OBJC_IVAR_$_IKPTImporterController._setButton
- OBJC_IVAR_$_IKPTImporterController._sourceIdentifiersToContents
- OBJC_IVAR_$_IKPTSidebar._items
- OBJC_IVAR_$_IKPTSidebar._visibleItems
- OBJC_IVAR_$_IKPTSidebarRowView._label
- OBJC_IVAR_$_IKPictureTaker._animates
- OBJC_IVAR_$_IKPictureTaker._changesAccepted
- OBJC_IVAR_$_IKPictureTaker._closeButton
- OBJC_IVAR_$_IKPictureTaker._cropAreaSize
- OBJC_IVAR_$_IKPictureTaker._ikpt_contentViewController
- OBJC_IVAR_$_IKPictureTaker._ouputImageCache
- OBJC_IVAR_$_IKPictureTaker._panelHostView
- OBJC_IVAR_$_IKPictureTaker._pictureDelayTimer
- OBJC_IVAR_$_IKPictureTaker._recentIsModified
- OBJC_IVAR_$_IKPictureTaker._recentPicture
- OBJC_IVAR_$_IKPictureTaker._showRecents
- OBJC_IVAR_$_IKPictureTaker._zoomMaxValue
- OBJC_IVAR_$_IKPictureTaker._zoomMinValue
- OBJC_IVAR_$_IKPictureTakerRecentsManager._recents
- OBJC_IVAR_$_IKPictureTakerRecentsManager._recentsService
- OBJC_IVAR_$_IKPictureTakerView._cameraCaptureDelay
- OBJC_IVAR_$_IKPictureTakerView._cameraDisconnected
- OBJC_IVAR_$_IKPictureTakerView._cameraGrabSizeValid
- OBJC_IVAR_$_IKPictureTakerView._cameraNotConnectedText
- OBJC_IVAR_$_IKPictureTakerView._cameraState
- OBJC_IVAR_$_IKPictureTakerView._cameraStateCount
- OBJC_IVAR_$_IKPictureTakerView._cameraTimer
- OBJC_IVAR_$_IKPictureTakerView._countdownDelegate
- OBJC_IVAR_$_IKPictureTakerView._countdownNotePlayer
- OBJC_IVAR_$_IKPictureTakerView._didAbortCapture
- OBJC_IVAR_$_IKPictureTakerView._disableCountDown
- OBJC_IVAR_$_IKPictureTakerView._disableFlash
- OBJC_IVAR_$_IKPictureTakerView._displayCameraDot
- OBJC_IVAR_$_IKPictureTakerView._flashColor
- OBJC_IVAR_$_IKPictureTakerView._flashFallTime
- OBJC_IVAR_$_IKPictureTakerView._flashRiseTime
- OBJC_IVAR_$_IKPictureTakerView._flashSaturation
- OBJC_IVAR_$_IKPictureTakerView._flashSustainTime
- OBJC_IVAR_$_IKPictureTakerView._irisListener
- OBJC_IVAR_$_IKPictureTakerView._liveFeed
- OBJC_IVAR_$_IKPictureTakerView._panHelpText
- OBJC_IVAR_$_IKPictureTakerView._roomIsWellLit
- OBJC_IVAR_$_IKPictureTakerView._seqGrabTimer
- OBJC_IVAR_$_IKPictureTakerView._shouldSendUpdateNotice
- OBJC_IVAR_$_IKPictureTakerView._showPanHelpText
- OBJC_IVAR_$_IKPictureTakerView._takingPicture
- OBJC_IVAR_$_IKPictureTakerView._waitingForFirstFrame
- OBJC_IVAR_$_IKProfilePictureAttributedImage._image
- OBJC_IVAR_$_IKProfilePictureAttributedImage._name
- OBJC_IVAR_$_IKProfilePictureAttributedImage._source
- OBJC_IVAR_$_IKViewController._isLoaded
- _CFUUIDCreate
- _CFUUIDCreateString
- _CGContextDrawLinearGradient
- _CGGradientCreateWithColorComponents
- _CGGradientRelease
- _CGPathCreateWithRect
- _CTFrameDraw
- _CTFramesetterCreateFrame
- _CTFramesetterCreateWithAttributedString
- _CTFramesetterSuggestFrameSizeWithConstraints
- _IKImageView2GlowHDREnabled
- _IKPTRecentsServiceName
- _IKPTRecentsServicePictureCropInfoKey
- _IKPTRecentsServicePictureCropSizeKey
- _IKPTRecentsServicePictureIDKey
- _IKPTRemoveAutoLayoutFromHierarchy
- _NSEraseRect
- _NSFilePosixPermissions
- _NSSolariumEnabled
- _OBJC_CLASS_$_IKPTArrowButton
- _OBJC_CLASS_$_IKPTBackgroundWindow
- _OBJC_CLASS_$_IKPTBorderView
- _OBJC_CLASS_$_IKPTCenteredTextLayer
- _OBJC_CLASS_$_IKPTContentViewController
- _OBJC_CLASS_$_IKPTCountdownView
- _OBJC_CLASS_$_IKPTEditorController
- _OBJC_CLASS_$_IKPTEffectsController
- _OBJC_CLASS_$_IKPTGridMaskLayer
- _OBJC_CLASS_$_IKPTImporterController
- _OBJC_CLASS_$_IKPTSidebar
- _OBJC_CLASS_$_IKPTSidebarRowView
- _OBJC_CLASS_$_IKPTTabView
- _OBJC_CLASS_$_IKPictureTakerRecentsManager
- _OBJC_CLASS_$_IKPictureTakerView
- _OBJC_CLASS_$_IKProfilePictureAttributedImage
- _OBJC_CLASS_$_IKViewController
- _OBJC_CLASS_$_NSControl
- _OBJC_CLASS_$_NSTabView
- _OBJC_CLASS_$_NSTableColumn
- _OBJC_CLASS_$_NSTableRowView
- _OBJC_CLASS_$_NSXPCConnection
- _OBJC_CLASS_$_QCCompositionPickerView
- _OBJC_METACLASS_$_IKPTArrowButton
- _OBJC_METACLASS_$_IKPTBackgroundWindow
- _OBJC_METACLASS_$_IKPTBorderView
- _OBJC_METACLASS_$_IKPTCenteredTextLayer
- _OBJC_METACLASS_$_IKPTContentViewController
- _OBJC_METACLASS_$_IKPTCountdownView
- _OBJC_METACLASS_$_IKPTEditorController
- _OBJC_METACLASS_$_IKPTEffectsController
- _OBJC_METACLASS_$_IKPTGridMaskLayer
- _OBJC_METACLASS_$_IKPTImporterController
- _OBJC_METACLASS_$_IKPTSidebar
- _OBJC_METACLASS_$_IKPTSidebarRowView
- _OBJC_METACLASS_$_IKPTTabView
- _OBJC_METACLASS_$_IKPictureTakerRecentsManager
- _OBJC_METACLASS_$_IKPictureTakerView
- _OBJC_METACLASS_$_IKProfilePictureAttributedImage
- _OBJC_METACLASS_$_IKViewController
- _OBJC_METACLASS_$_NSTabView
- _OBJC_METACLASS_$_NSTableRowView
- _QCCompositionProtocolImageFilter
- _ShrinkProportionally
- __109-[IKImageContentView _setImageFromImageSource:imageAtIndex:preserveAnnotations:displayProperties:completion:]_block_invoke.94
- __38-[IKPictureTaker setupPanelDecoration]_block_invoke.115
- __46-[IKImageContentView _loadBackgroundThumbnail]_block_invoke.186
- __46-[IKImageContentView _loadBackgroundThumbnail]_block_invoke.189
- __46-[IKPTImporterController updateRecentPictures]_block_invoke.47
- __46-[IKPictureTakerRecentsManager recentsService]_block_invoke.60
- __56-[IKPictureTakerRecentsManager pullRecentPicturesAsync:]_block_invoke.69
- __56-[IKPictureTakerRecentsManager pushRecentPicturesAsync:]_block_invoke.87
- __56-[IKPictureTakerRecentsManager pushRecentPicturesAsync:]_block_invoke.90
- __58-[IKPTImporterController updateSampleUserPicturesUsingQL:]_block_invoke.64
- __63-[IKProfilePictureView pictureTakerValidated:code:contextInfo:]_block_invoke.286
- __72-[IKImageContentView loadBlocksInScaledSourceRect:usingBlockCollection:]_block_invoke.175
- __75-[IKImageContentView setZoomFactor:centeredAtImagePoint:animate:stickyFit:]_block_invoke.144
- __75-[IKImageContentView setZoomFactor:centeredAtImagePoint:animate:stickyFit:]_block_invoke.147
- __OBJC_$_CATEGORY_INSTANCE_METHODS_NSArray_$_IKPictureTakerAdditions
- __OBJC_$_CATEGORY_INSTANCE_METHODS_NSFileManager_$_IKPictureTakerAdditions
- __OBJC_$_CATEGORY_INSTANCE_METHODS_NSWindow_$_IKPTAdditions
- __OBJC_$_CATEGORY_NSArray_$_IKPictureTakerAdditions
- __OBJC_$_CATEGORY_NSFileManager_$_IKPictureTakerAdditions
- __OBJC_$_CATEGORY_NSWindow_$_IKPTAdditions
- __OBJC_$_CLASS_METHODS_IKPTEditorController
- __OBJC_$_CLASS_METHODS_IKPTImporterController
- __OBJC_$_CLASS_METHODS_IKPTSidebar
- __OBJC_$_CLASS_METHODS_IKPTSidebarRowView
- __OBJC_$_CLASS_METHODS_IKPictureTakerRecentsManager
- __OBJC_$_CLASS_METHODS_NSColor(IKAdditions|IKPictureTakerAdditions|IKScan)
- __OBJC_$_CLASS_METHODS_NSImage(IKAdditions|IKPictureTakerAdditions|IKAdvancedScanner|IKPTImporterController_Extensions|IKProfilePictureViewAdditions|IKScan)
- __OBJC_$_INSTANCE_METHODS_IKPTArrowButton
- __OBJC_$_INSTANCE_METHODS_IKPTBackgroundWindow
- __OBJC_$_INSTANCE_METHODS_IKPTBorderView
- __OBJC_$_INSTANCE_METHODS_IKPTCenteredTextLayer
- __OBJC_$_INSTANCE_METHODS_IKPTContentViewController
- __OBJC_$_INSTANCE_METHODS_IKPTCountdownView
- __OBJC_$_INSTANCE_METHODS_IKPTEditorController
- __OBJC_$_INSTANCE_METHODS_IKPTEffectsController
- __OBJC_$_INSTANCE_METHODS_IKPTGridMaskLayer
- __OBJC_$_INSTANCE_METHODS_IKPTImporterController
- __OBJC_$_INSTANCE_METHODS_IKPTSidebar
- __OBJC_$_INSTANCE_METHODS_IKPTSidebarRowView
- __OBJC_$_INSTANCE_METHODS_IKPTTabView
- __OBJC_$_INSTANCE_METHODS_IKPictureTakerRecentsManager
- __OBJC_$_INSTANCE_METHODS_IKPictureTakerView
- __OBJC_$_INSTANCE_METHODS_IKProfilePictureAttributedImage
- __OBJC_$_INSTANCE_METHODS_IKViewController
- __OBJC_$_INSTANCE_METHODS_NSImage(IKAdditions|IKPictureTakerAdditions|IKAdvancedScanner|IKPTImporterController_Extensions|IKProfilePictureViewAdditions|IKScan)
- __OBJC_$_INSTANCE_VARIABLES_IKPTArrowButton
- __OBJC_$_INSTANCE_VARIABLES_IKPTBorderView
- __OBJC_$_INSTANCE_VARIABLES_IKPTCenteredTextLayer
- __OBJC_$_INSTANCE_VARIABLES_IKPTContentViewController
- __OBJC_$_INSTANCE_VARIABLES_IKPTCountdownView
- __OBJC_$_INSTANCE_VARIABLES_IKPTEditorController
- __OBJC_$_INSTANCE_VARIABLES_IKPTEffectsController
- __OBJC_$_INSTANCE_VARIABLES_IKPTImporterController
- __OBJC_$_INSTANCE_VARIABLES_IKPTSidebar
- __OBJC_$_INSTANCE_VARIABLES_IKPTSidebarRowView
- __OBJC_$_INSTANCE_VARIABLES_IKPictureTakerRecentsManager
- __OBJC_$_INSTANCE_VARIABLES_IKPictureTakerView
- __OBJC_$_INSTANCE_VARIABLES_IKProfilePictureAttributedImage
- __OBJC_$_INSTANCE_VARIABLES_IKViewController
- __OBJC_$_PROP_LIST_IKPTArrowButton
- __OBJC_$_PROP_LIST_IKPTBorderView
- __OBJC_$_PROP_LIST_IKPTCenteredTextLayer
- __OBJC_$_PROP_LIST_IKPTContentViewController
- __OBJC_$_PROP_LIST_IKPTEditorController
- __OBJC_$_PROP_LIST_IKPTEffectsController
- __OBJC_$_PROP_LIST_IKPTImporterController
- __OBJC_$_PROP_LIST_IKPTSidebar
- __OBJC_$_PROP_LIST_IKPTSidebarRowView
- __OBJC_$_PROP_LIST_IKProfilePictureAttributedImage
- __OBJC_$_PROP_LIST_IKViewController
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_IKPTRecentsService
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_IKPictureTakerInterface
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_IKRecentPicturesButtonDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_NSPopoverDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_IKPTRecentsService
- __OBJC_$_PROTOCOL_METHOD_TYPES_IKPictureTakerInterface
- __OBJC_$_PROTOCOL_METHOD_TYPES_IKRecentPicturesButtonDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSPopoverDelegate
- __OBJC_$_PROTOCOL_REFS_IKPTRecentsService
- __OBJC_$_PROTOCOL_REFS_NSPopoverDelegate
- __OBJC_CLASS_PROTOCOLS_$_IKPTContentViewController
- __OBJC_CLASS_PROTOCOLS_$_IKPTEditorController
- __OBJC_CLASS_PROTOCOLS_$_IKPTSidebar
- __OBJC_CLASS_RO_$_IKPTArrowButton
- __OBJC_CLASS_RO_$_IKPTBackgroundWindow
- __OBJC_CLASS_RO_$_IKPTBorderView
- __OBJC_CLASS_RO_$_IKPTCenteredTextLayer
- __OBJC_CLASS_RO_$_IKPTContentViewController
- __OBJC_CLASS_RO_$_IKPTCountdownView
- __OBJC_CLASS_RO_$_IKPTEditorController
- __OBJC_CLASS_RO_$_IKPTEffectsController
- __OBJC_CLASS_RO_$_IKPTGridMaskLayer
- __OBJC_CLASS_RO_$_IKPTImporterController
- __OBJC_CLASS_RO_$_IKPTSidebar
- __OBJC_CLASS_RO_$_IKPTSidebarRowView
- __OBJC_CLASS_RO_$_IKPTTabView
- __OBJC_CLASS_RO_$_IKPictureTakerRecentsManager
- __OBJC_CLASS_RO_$_IKPictureTakerView
- __OBJC_CLASS_RO_$_IKProfilePictureAttributedImage
- __OBJC_CLASS_RO_$_IKViewController
- __OBJC_LABEL_PROTOCOL_$_IKPTRecentsService
- __OBJC_LABEL_PROTOCOL_$_IKPictureTakerInterface
- __OBJC_LABEL_PROTOCOL_$_IKRecentPicturesButtonDelegate
- __OBJC_LABEL_PROTOCOL_$_NSPopoverDelegate
- __OBJC_METACLASS_RO_$_IKPTArrowButton
- __OBJC_METACLASS_RO_$_IKPTBackgroundWindow
- __OBJC_METACLASS_RO_$_IKPTBorderView
- __OBJC_METACLASS_RO_$_IKPTCenteredTextLayer
- __OBJC_METACLASS_RO_$_IKPTContentViewController
- __OBJC_METACLASS_RO_$_IKPTCountdownView
- __OBJC_METACLASS_RO_$_IKPTEditorController
- __OBJC_METACLASS_RO_$_IKPTEffectsController
- __OBJC_METACLASS_RO_$_IKPTGridMaskLayer
- __OBJC_METACLASS_RO_$_IKPTImporterController
- __OBJC_METACLASS_RO_$_IKPTSidebar
- __OBJC_METACLASS_RO_$_IKPTSidebarRowView
- __OBJC_METACLASS_RO_$_IKPTTabView
- __OBJC_METACLASS_RO_$_IKPictureTakerRecentsManager
- __OBJC_METACLASS_RO_$_IKPictureTakerView
- __OBJC_METACLASS_RO_$_IKProfilePictureAttributedImage
- __OBJC_METACLASS_RO_$_IKViewController
- __OBJC_PROTOCOL_$_IKPTRecentsService
- __OBJC_PROTOCOL_$_IKPictureTakerInterface
- __OBJC_PROTOCOL_$_IKRecentPicturesButtonDelegate
- __OBJC_PROTOCOL_$_NSPopoverDelegate
- __OBJC_PROTOCOL_REFERENCE_$_IKPTRecentsService
- ___25-[IKPTSidebar reloadData]_block_invoke
- ___34-[IKPTSidebar indexOfItemWithTag:]_block_invoke
- ___36-[IKPTSidebar indexOfItemWithTitle:]_block_invoke
- ___36-[IKPictureTaker showSourceSelector]_block_invoke
- ___38-[IKPictureTaker setupPanelDecoration]_block_invoke
- ___41+[IKPTSidebar minimalWidthForItemTitles:]_block_invoke
- ___41-[IKPTContentViewController setupSources]_block_invoke
- ___41-[IKPTSidebar indexOfVisibleItemWithTag:]_block_invoke
- ___41-[IKProfilePictureView setupPictureTaker]_block_invoke_2
- ___46-[IKPTContentViewController shouldShowSource:]_block_invoke
- ___46-[IKPTImporterController updateRecentPictures]_block_invoke
- ___46-[IKPictureTakerRecentsManager recentsService]_block_invoke
- ___46-[IKPictureTakerRecentsManager recentsService]_block_invoke_2
- ___47-[IKPictureTakerRecentsManager userPictureData]_block_invoke
- ___49-[IKPTContentViewController computedSidebarWidth]_block_invoke
- ___49-[IKPTContentViewController updateSourceSelector]_block_invoke
- ___52-[IKPictureTakerRecentsManager recentPictureWithID:]_block_invoke
- ___55-[IKPictureTaker imageCropView:didReceiveDraggedImage:]_block_invoke
- ___56-[IKPictureTakerRecentsManager pullRecentPicturesAsync:]_block_invoke
- ___56-[IKPictureTakerRecentsManager pushRecentPicturesAsync:]_block_invoke
- ___56-[IKPictureTakerRecentsManager pushRecentPicturesAsync:]_block_invoke_2
- ___58-[IKPTImporterController updateSampleUserPicturesUsingQL:]_block_invoke
- ___58-[IKPictureTakerRecentsManager eraseRecentPictures:async:]_block_invoke
- ___58-[IKPictureTakerRecentsManager eraseRecentPictures:async:]_block_invoke_2
- ___62-[IKPictureTakerRecentsManager originalImageForRecentPicture:]_block_invoke
- ___68-[IKPictureTaker _setupPanelForDelegate:didEndSelector:contextInfo:]_block_invoke
- ___93-[IKPTImporterController displayMessage:boldMessageRange:forSource:conditionedOnEmptySource:]_block_invoke
- ___IKImageView2GlowHDREnabled_block_invoke
- ___block_descriptor_32_e15_B32?08Q16^B24l
- ___block_descriptor_32_e17_v16?0"NSError"8l
- ___block_descriptor_40_e8_32o_e15_v32?0816^B24l
- ___block_descriptor_40_e8_32o_e18_B16?0"NSString"8l
- ___block_descriptor_40_e8_32o_e21_B20?0"NSString"8B16l
- ___block_descriptor_40_e8_32o_e21_v24?0q8"NSString"16l
- ___block_descriptor_40_e8_32o_e39_B40?0{CGRect={CGPoint=dd}{CGSize=dd}}8l
- ___block_descriptor_48_e8_32o40r_e16_v16?0"NSData"8l
- ___block_descriptor_49_e8_32o40o_e40_v32?0"NSString"8q16"NSMutableArray"24l
- ___block_descriptor_56_e8_32o40o48r_e5_v8?0l
- ___block_descriptor_56_e8_32o40r48r_e5_v8?0l
- ___block_descriptor_64_e8_32o40b48r56r_e34_v24?0"NSArray"8"NSDictionary"16l
- ___copy_helper_block_e8_32o40b48r56r
- ___copy_helper_block_e8_32o40r48r
- ___destroy_helper_block_e8_32o40b48r56r
- ___destroy_helper_block_e8_32o40r48r
- __block_literal_global.162
- __defaultManager
- _block_invoke._ikSilhouetteImage
- _dispatch_semaphore_create
- _dispatch_semaphore_signal
- _dispatch_semaphore_wait
- _kCACornerCurveCircular
- _kUTTypeRawImage
- _objc_msgSend$IKIPArrayByApplyingSelector:withObject:
- _objc_msgSend$IKIPDataWithMaxSize:type:compression:
- _objc_msgSend$IKIPDrawNicelyScaledInRect:operation:fraction:
- _objc_msgSend$IKIPImageWithMaxSize:withLeftPad:
- _objc_msgSend$IKIPLargestRepSize
- _objc_msgSend$_getOriginalNSImageWithOriginalData
- _objc_msgSend$_imageByMatchingColorSpaceToWorkingSpace:
- _objc_msgSend$_imageByMatchingWorkingSpaceToColorSpace:
- _objc_msgSend$_imageByPremultiplying
- _objc_msgSend$_imageByUnpremultiplying
- _objc_msgSend$_saveRecents
- _objc_msgSend$_setInputIKImage:
- _objc_msgSend$_setupPanelContents
- _objc_msgSend$_setupPanelForDelegate:didEndSelector:contextInfo:
- _objc_msgSend$_updateCameraButton
- _objc_msgSend$addObserver
- _objc_msgSend$addRecent:
- _objc_msgSend$addRecent:includingCurrent:
- _objc_msgSend$addTableColumn:
- _objc_msgSend$allPotentialSourceTitles
- _objc_msgSend$alternateSelectedControlTextColor
- _objc_msgSend$appendBezierPathWithArcWithCenter:radius:startAngle:endAngle:clockwise:
- _objc_msgSend$attachedView
- _objc_msgSend$bestRepresentationForRecentPicture:
- _objc_msgSend$borders
- _objc_msgSend$boxSize
- _objc_msgSend$bundle
- _objc_msgSend$cacheCurrentPictureAsRecent
- _objc_msgSend$cameraButton
- _objc_msgSend$cancelButton:
- _objc_msgSend$cancelDelayedPicture
- _objc_msgSend$capsulePathInRect:
- _objc_msgSend$capsuleRectForDirection
- _objc_msgSend$checkPoint:
- _objc_msgSend$chooseButton
- _objc_msgSend$chooseButton:
- _objc_msgSend$clearRecents:
- _objc_msgSend$computedSidebarWidth
- _objc_msgSend$contentIsInPanel
- _objc_msgSend$contentSizeForCropAreaSize:
- _objc_msgSend$controlTextColor
- _objc_msgSend$convertFont:toHaveTrait:
- _objc_msgSend$countdownTabView
- _objc_msgSend$countdownView
- _objc_msgSend$cropAreaSize
- _objc_msgSend$cropRectFromView:
- _objc_msgSend$cropView
- _objc_msgSend$currentMode
- _objc_msgSend$currentPictureAsRecent
- _objc_msgSend$currentPictureFromRecents
- _objc_msgSend$defaultCropIsZoomToFit
- _objc_msgSend$defaultRecentPictureWithOriginalData:cropSize:
- _objc_msgSend$defaultSortDescriptors
- _objc_msgSend$didBecomeVisible
- _objc_msgSend$displayMessage:boldMessageRange:forSource:conditionedOnEmptySource:
- _objc_msgSend$displayMessage:forSource:conditionedOnEmptySource:
- _objc_msgSend$doneButton
- _objc_msgSend$doneButton:
- _objc_msgSend$drawCapsule
- _objc_msgSend$drawHoverTarget
- _objc_msgSend$drawImage:inRect:
- _objc_msgSend$editButton
- _objc_msgSend$editorTabView
- _objc_msgSend$editorView
- _objc_msgSend$effectsButton
- _objc_msgSend$effectsController:didSelectComposition:
- _objc_msgSend$effectsController:willSelectComposition:
- _objc_msgSend$eraseRecentPictures:async:
- _objc_msgSend$eraseRecents:reply:
- _objc_msgSend$framesProvider
- _objc_msgSend$fxButton
- _objc_msgSend$genericGrayColorSpace
- _objc_msgSend$gridSelectionScreenRect
- _objc_msgSend$hasSameThumbnailAsRecentPicture:
- _objc_msgSend$hideMessageLayerForSource:
- _objc_msgSend$hoverRectForDirection
- _objc_msgSend$ikPreferredContentSize
- _objc_msgSend$ikPreferredContentSizeForCropAreaSize:
- _objc_msgSend$ikProfilePictureAttributedImageName
- _objc_msgSend$ikSetupWhiteBackground
- _objc_msgSend$imageChosenFromPanel:returnCode:contextInfo:
- _objc_msgSend$imageInterpolation
- _objc_msgSend$imageWithSize:flipped:drawingHandler:
- _objc_msgSend$importDroppedImage:
- _objc_msgSend$indexOfItemWithTitle:
- _objc_msgSend$indexOfVisibleItemWithTag:
- _objc_msgSend$indexesOfObjectsPassingTest:
- _objc_msgSend$initWithFormat:
- _objc_msgSend$initWithFrame:options:
- _objc_msgSend$initWithIdentifier:
- _objc_msgSend$initWithNibName:bundle:
- _objc_msgSend$initWithPictureTaker:initialSource:
- _objc_msgSend$initWithServiceName:
- _objc_msgSend$inputImageWrapper
- _objc_msgSend$insertItemWithTitle:atIndex:
- _objc_msgSend$invalidateContents
- _objc_msgSend$invalidateOutputCache
- _objc_msgSend$isCurrent
- _objc_msgSend$isInCameraMode
- _objc_msgSend$isRunningCameraCountDown
- _objc_msgSend$itemAtVisibleIndex:
- _objc_msgSend$itemWithImage:
- _objc_msgSend$itemWithPath:
- _objc_msgSend$itemWithTitle:
- _objc_msgSend$lastItem
- _objc_msgSend$layerSuperview
- _objc_msgSend$layoutLabel
- _objc_msgSend$layoutPanel
- _objc_msgSend$leftArrowPathInRect:
- _objc_msgSend$loadView
- _objc_msgSend$loadingRecentsLabel
- _objc_msgSend$maxSizeButton
- _objc_msgSend$messageLayerAttributes
- _objc_msgSend$messageLayerBoldTextAttributes
- _objc_msgSend$minSizeButton
- _objc_msgSend$minimalWidthForItemTitles:
- _objc_msgSend$newLabel
- _objc_msgSend$noItemsLabel
- _objc_msgSend$noteContentDidChange
- _objc_msgSend$originalImageName
- _objc_msgSend$outputImageWithSize:
- _objc_msgSend$pathComponents
- _objc_msgSend$pictureTaker
- _objc_msgSend$pictureTaker:willPopupRecentItems:
- _objc_msgSend$pictureTakerView
- _objc_msgSend$profilePictureView:attributedImageDidChange:
- _objc_msgSend$pullOriginalImageNamed:reply:
- _objc_msgSend$pullRecentPicturesAsync:
- _objc_msgSend$pullRecentsWithReply:
- _objc_msgSend$pullUserImageWithReply:
- _objc_msgSend$pushRecentPicturesAsync:
- _objc_msgSend$pushRecents:thumbnails:originalImagesInfo:reply:
- _objc_msgSend$qcIdentifier
- _objc_msgSend$qcPickerDidValidate:
- _objc_msgSend$recentPicturePlaceholderForHUD:
- _objc_msgSend$recentPictureWithID:
- _objc_msgSend$recentPictureWithInfo:thumbnail:
- _objc_msgSend$recentPictures
- _objc_msgSend$recentsService
- _objc_msgSend$relativePath
- _objc_msgSend$remoteObjectProxyWithErrorHandler:
- _objc_msgSend$removeAllEffects
- _objc_msgSend$removeItemWithTitle:
- _objc_msgSend$removeObserver
- _objc_msgSend$removeRecent:
- _objc_msgSend$resetCounter
- _objc_msgSend$resume
- _objc_msgSend$rightArrowPathInRect:
- _objc_msgSend$runModal
- _objc_msgSend$scaleXBy:yBy:
- _objc_msgSend$selectSource:
- _objc_msgSend$selectTabViewItemWithIdentifier:
- _objc_msgSend$selectedQCIdentifier
- _objc_msgSend$selectedSourceID
- _objc_msgSend$selectedTabViewItem
- _objc_msgSend$selectedViewController
- _objc_msgSend$sendCancelToOwner
- _objc_msgSend$setAcceptsDrop:
- _objc_msgSend$setAllowEdit:
- _objc_msgSend$setAllowsColumnResizing:
- _objc_msgSend$setAllowsColumnSelection:
- _objc_msgSend$setAllowsIdentitySelection:
- _objc_msgSend$setAllowsLayoutAnimations:
- _objc_msgSend$setAlphaFrameColor:
- _objc_msgSend$setAttachedView:
- _objc_msgSend$setBackgroundStyle:
- _objc_msgSend$setBorders:
- _objc_msgSend$setBoxSize:
- _objc_msgSend$setButton
- _objc_msgSend$setCacheMode:
- _objc_msgSend$setCompositionAspectRatio:
- _objc_msgSend$setCompositionsFromRepositoryWithProtocol:andAttributes:sortedBy:
- _objc_msgSend$setCornerCurve:
- _objc_msgSend$setCountdownDelegate:
- _objc_msgSend$setCropAreaSize:
- _objc_msgSend$setCropBackgroundColor:
- _objc_msgSend$setCropInfo:
- _objc_msgSend$setDefaultCropIsZoomToFit:
- _objc_msgSend$setDefaultParameters
- _objc_msgSend$setDefaultValue:forInputKey:
- _objc_msgSend$setDimmedLayerColor:
- _objc_msgSend$setDisableCountDown:
- _objc_msgSend$setDisableFlash:
- _objc_msgSend$setFramesProvider:
- _objc_msgSend$setGeometryFlipped:
- _objc_msgSend$setHeaderView:
- _objc_msgSend$setIconImportDisabled:
- _objc_msgSend$setIkProfilePictureAttributedImageName:
- _objc_msgSend$setIkpt_contentViewController:
- _objc_msgSend$setImageAtPath:
- _objc_msgSend$setImageHasChanged:
- _objc_msgSend$setImageWithPickedImage:
- _objc_msgSend$setInformationalString:
- _objc_msgSend$setInitialSource:
- _objc_msgSend$setInterruptionHandler:
- _objc_msgSend$setInvalidationHandler:
- _objc_msgSend$setIsABMeImage:
- _objc_msgSend$setIsCurrent:
- _objc_msgSend$setItemHidden:forTag:
- _objc_msgSend$setItemTitle:forTag:
- _objc_msgSend$setLiveCapturing:
- _objc_msgSend$setMaskedCorners:
- _objc_msgSend$setMode:options:
- _objc_msgSend$setOriginalImageName:
- _objc_msgSend$setParagraphStyle:
- _objc_msgSend$setQcIdentifier:
- _objc_msgSend$setRecentPictureAsCurrent:
- _objc_msgSend$setRecentPictureAsImageInput:
- _objc_msgSend$setRemoteObjectInterface:
- _objc_msgSend$setScaleMode:
- _objc_msgSend$setScrollerKnobStyle:
- _objc_msgSend$setScrollerStyle:
- _objc_msgSend$setSelectedComposition:
- _objc_msgSend$setSelectedImage
- _objc_msgSend$setSelectedSourceID:
- _objc_msgSend$setSelectedViewController:
- _objc_msgSend$setSelectionZoomRect:
- _objc_msgSend$setSyncTasksMaxInitialDelay:
- _objc_msgSend$setUseOverlayMask:
- _objc_msgSend$setUseQLCache:
- _objc_msgSend$setUsesSingleLineMode:
- _objc_msgSend$setViewControllers:
- _objc_msgSend$setZoomRect:
- _objc_msgSend$setZoomsOnSelection:
- _objc_msgSend$setupContentControllerWithInitialSource:
- _objc_msgSend$setupContentLayers
- _objc_msgSend$setupPanelDecoration
- _objc_msgSend$setupPickerView
- _objc_msgSend$setupSourceSelector
- _objc_msgSend$setupSources
- _objc_msgSend$shouldAcceptDrop:
- _objc_msgSend$shouldShowEffects
- _objc_msgSend$shouldShowSource:
- _objc_msgSend$sidebarTopMarginForCloseButton
- _objc_msgSend$sizeForString
- _objc_msgSend$slider
- _objc_msgSend$sourceArrayWithPadding:fillEmpty:addCurrentIfNeeded:
- _objc_msgSend$sourceSelector
- _objc_msgSend$stringByResolvingSymlinksInPath
- _objc_msgSend$switchToCamera
- _objc_msgSend$switchToCurrentPicture
- _objc_msgSend$switchToDefaults
- _objc_msgSend$tabViewItems
- _objc_msgSend$takePicture
- _objc_msgSend$titleForSource:
- _objc_msgSend$translateXBy:yBy:
- _objc_msgSend$updateButtonVisibility
- _objc_msgSend$updateChildViewControllersContentLayoutForCropAreaSize:
- _objc_msgSend$updateContentLayout
- _objc_msgSend$updateContentLayoutForCropAreaSize:
- _objc_msgSend$updateContentLayoutForCropAreaSize:sideBarTopMargin:
- _objc_msgSend$updateCustomSources
- _objc_msgSend$updateCustomSourcesWithAddedSources:removedSources:
- _objc_msgSend$updateRecentPicture:setCropInfo:smallIcon:
- _objc_msgSend$updateRecentPictures
- _objc_msgSend$updateSampleUserPicturesUsingQL:
- _objc_msgSend$updateSourceSelector
- _objc_msgSend$updateTrackingRect
- _objc_msgSend$upgradeForCropSize:
- _objc_msgSend$userPictureData
- _objc_msgSend$usesBlackStyle
- _objc_msgSend$videoFrameProviderForPictureTaker:
- _objc_msgSend$zoomSlider
- _objc_retainAutoreleaseReturnValue
- bundle.bundle
- computedSidebarWidth.onceToken
- computedSidebarWidth.sidebarWidth

```
