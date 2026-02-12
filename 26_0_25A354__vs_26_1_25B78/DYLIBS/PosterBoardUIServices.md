## PosterBoardUIServices

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterBoardUIServices.framework/Versions/A/PosterBoardUIServices`

```diff

-290.0.0.0.0
-  __TEXT.__text: 0x8bfb4
-  __TEXT.__auth_stubs: 0x1f60
-  __TEXT.__objc_methlist: 0x65f0
-  __TEXT.__const: 0x2458
-  __TEXT.__cstring: 0x5283
-  __TEXT.__gcc_except_tab: 0xca8
-  __TEXT.__oslogstring: 0x383e
-  __TEXT.__swift5_typeref: 0x5aa5
-  __TEXT.__constg_swiftt: 0xbcc
+304.1.3.400.0
+  __TEXT.__text: 0x91588
+  __TEXT.__auth_stubs: 0x1fe0
+  __TEXT.__objc_methlist: 0x66c8
+  __TEXT.__const: 0x2b48
+  __TEXT.__cstring: 0x5453
+  __TEXT.__gcc_except_tab: 0xcc0
+  __TEXT.__oslogstring: 0x3cde
+  __TEXT.__swift5_typeref: 0x5bc9
+  __TEXT.__constg_swiftt: 0xc30
   __TEXT.__swift5_reflstr: 0x903
-  __TEXT.__swift5_fieldmd: 0x748
-  __TEXT.__swift5_builtin: 0xdc
+  __TEXT.__swift5_fieldmd: 0x764
+  __TEXT.__swift5_builtin: 0xf0
   __TEXT.__swift5_assocty: 0x288
   __TEXT.__swift5_proto: 0x10c
-  __TEXT.__swift5_types: 0x84
-  __TEXT.__swift5_capture: 0x294
+  __TEXT.__swift5_types: 0x8c
+  __TEXT.__swift5_capture: 0x334
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift_as_entry: 0x3c
   __TEXT.__swift_as_ret: 0x48
-  __TEXT.__unwind_info: 0x2440
-  __TEXT.__eh_frame: 0x1508
-  __TEXT.__objc_classname: 0x1447
-  __TEXT.__objc_methname: 0x12d0f
-  __TEXT.__objc_methtype: 0x321d
-  __TEXT.__objc_stubs: 0xaf20
+  __TEXT.__unwind_info: 0x2540
+  __TEXT.__eh_frame: 0x1620
+  __TEXT.__objc_classname: 0x144c
+  __TEXT.__objc_methname: 0x12f5c
+  __TEXT.__objc_methtype: 0x3263
+  __TEXT.__objc_stubs: 0xb100
   __DATA_CONST.__got: 0xc78
-  __DATA_CONST.__const: 0x1dd0
-  __DATA_CONST.__objc_classlist: 0x328
+  __DATA_CONST.__const: 0x1ee0
+  __DATA_CONST.__objc_classlist: 0x330
   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x268
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3ad0
+  __DATA_CONST.__objc_selrefs: 0x3b78
   __DATA_CONST.__objc_protorefs: 0x88
   __DATA_CONST.__objc_superrefs: 0x218
-  __AUTH_CONST.__auth_got: 0xfc0
-  __AUTH_CONST.__auth_ptr: 0x5e0
-  __AUTH_CONST.__const: 0x1718
-  __AUTH_CONST.__cfstring: 0x33c0
-  __AUTH_CONST.__objc_const: 0x13e98
+  __AUTH_CONST.__auth_got: 0x1000
+  __AUTH_CONST.__auth_ptr: 0x5e8
+  __AUTH_CONST.__const: 0x1960
+  __AUTH_CONST.__cfstring: 0x33e0
+  __AUTH_CONST.__objc_const: 0x14218
   __AUTH_CONST.__objc_intobj: 0x60
-  __AUTH.__objc_data: 0x15f8
-  __AUTH.__data: 0x5d0
-  __DATA.__objc_ivar: 0x768
-  __DATA.__data: 0x27b0
-  __DATA.__bss: 0x23e0
-  __DATA.__common: 0x98
-  __DATA_DIRTY.__objc_data: 0x12e8
-  __DATA_DIRTY.__bss: 0x148
+  __AUTH.__objc_data: 0xfd8
+  __AUTH.__data: 0x5c0
+  __DATA.__objc_ivar: 0x780
+  __DATA.__data: 0x2700
+  __DATA.__bss: 0x22d0
+  __DATA.__common: 0x8
+  __DATA_DIRTY.__objc_data: 0x1908
+  __DATA_DIRTY.__data: 0x1f8
+  __DATA_DIRTY.__bss: 0x260
+  __DATA_DIRTY.__common: 0x90
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 401C193A-F2C7-3284-8229-D601D11EBD02
-  Functions: 3357
-  Symbols:   6872
+  UUID: CAEEA10C-14E9-3D94-905D-5A5ECA0DF934
+  Functions: 3449
+  Symbols:   6991
   CStrings:  0
 
Symbols:
+ +[PRUISDeviceMotionProvider new]
+ +[PRUISPosterRenderingViewController _defaultExtensionProvider]
+ -[PRUISDeviceMotionController _queue_pauseGeneratingMotionEvents]
+ -[PRUISDeviceMotionController _queue_setDeviceMotionActivityLevel:]
+ -[PRUISDeviceMotionController _queue_startGeneratingMotionEvents]
+ -[PRUISDeviceMotionController _queue_stopGeneratingMotionEvents]
+ -[PRUISDeviceMotionController deviceMotionMode]
+ -[PRUISDeviceMotionController invalidate]
+ -[PRUISDeviceMotionController setDeviceMotionMode:]
+ -[PRUISDeviceMotionProvider _stopGeneratingMotionEventsRightNow]
+ -[PRUISDeviceMotionProvider initWithMotionSource:]
+ -[PRUISDeviceMotionProvider init]
+ -[PRUISDeviceMotionProvider invalidate]
+ -[PRUISDeviceMotionProvider motionSource]
+ -[PRUISDeviceMotionSettings deviceMotionMode]
+ -[PRUISDeviceMotionSettings setDeviceMotionMode:]
+ -[PRUISDeviceMotionSettings shouldIgnoreReducedMotionChange]
+ -[PRUISPosterChannel _lock_currentGallery]
+ -[PRUISPosterChannel _lock_currentPosterConfiguration]
+ -[PRUISPosterChannel cacheSnapshotBundle:forPredicate:]
+ -[PRUISPosterChannel cachedSnapshotBundleSatisfyingPredicate:]
+ -[PRUISPosterChannel clearCachedSnapshotBundlesSatisfyingPredicate:]
+ -[PRUISPosterChannel ingestUpdatedDescriptors:forState:policy:error:]
+ -[PRUISPosterChannel prewarmSnapshotForDefinition:interfaceOrientation:]
+ -[PRUISPosterChannel prewarmSnapshotForDefinition:interfaceOrientation:].cold.1
+ -[PRUISPosterChannel prewarmSnapshotForDefinition:interfaceOrientation:].cold.2
+ -[PRUISPosterChannel prewarmSnapshotForDescriptor:]
+ -[PRUISPosterChannel prewarmSnapshotForDescriptor:].cold.1
+ -[PRUISPosterChannelController channel:didUpdateGallery:]
+ -[PRUISPosterChannelViewController _fetchSnapshotBundlesFutureForPosterUUID:]
+ -[PRUISPosterChannelViewController _fetchWaitingForLiveRenderingSnapshotBundlesForPoster:]
+ -[PRUISPosterChannelViewController _purgeSnapshotBundles:]
+ -[PRUISPosterChannelViewController sceneViewBackgroundColor]
+ -[PRUISPosterChannelViewController setSceneViewBackgroundColor:]
+ -[PRUISPosterChannelViewController setViewBackgroundColor:]
+ -[PRUISPosterChannelViewController viewBackgroundColor]
+ -[PRUISPosterRenderingViewController _contentViewCoordinator]
+ -[PRUISPosterRenderingViewController _extensionProvider]
+ -[PRUISPosterRenderingViewController _presentationContextModifier]
+ -[PRUISPosterRenderingViewController _setSceneContentHidden:animated:completion:]
+ -[PRUISPosterRenderingViewController _setSceneContentHidden:animationSettings:completion:]
+ -[PRUISPosterRenderingViewController sceneViewBackgroundColor]
+ -[PRUISPosterRenderingViewController setSceneViewBackgroundColor:]
+ -[PRUISPosterRenderingViewController setViewBackgroundColor:]
+ -[PRUISPosterRenderingViewController viewBackgroundColor]
+ -[PRUISPosterSnapshotBundle description]
+ -[PRUISPosterSnapshotController executeSnapshotRequest:completionBlock:].cold.1
+ -[PRUISPosterSnapshotController extensionProvider]
+ -[_PRUISPosterSnapshotControllerImpl extensionProvider]
+ GCC_except_table164
+ GCC_except_table45
+ GCC_except_table46
+ GCC_except_table48
+ GCC_except_table53
+ GCC_except_table6
+ GCC_except_table64
+ GCC_except_table76
+ GCC_except_table8
+ GCC_except_table81
+ GCC_except_table82
+ OBJC_IVAR_$_PRUISDeviceMotionController._invalidationSignal
+ OBJC_IVAR_$_PRUISDeviceMotionController._motionControlQueue
+ OBJC_IVAR_$_PRUISDeviceMotionController._queue_isGeneratingMotionEvents
+ OBJC_IVAR_$_PRUISDeviceMotionDisablementAssertionManager._assertionQueue_deviceMotionDisableCompoundAssertion
+ OBJC_IVAR_$_PRUISDeviceMotionProvider._invalidationSignal
+ OBJC_IVAR_$_PRUISDeviceMotionProvider._motionGenerationQueue_deallocating
+ OBJC_IVAR_$_PRUISDeviceMotionProvider._motionSource
+ OBJC_IVAR_$_PRUISDeviceMotionSettings._deviceMotionMode
+ OBJC_IVAR_$_PRUISDeviceMotionSettings._shouldIgnoreReducedMotionChange
+ OBJC_IVAR_$_PRUISPosterChannel._inMemorySnapshotCacheLock
+ OBJC_IVAR_$_PRUISPosterChannel._inMemorySnapshotCacheLock_cache
+ OBJC_IVAR_$_PRUISPosterChannelViewController._sceneViewBackgroundColor
+ OBJC_IVAR_$_PRUISPosterChannelViewController._viewBackgroundColor
+ OBJC_IVAR_$_PRUISPosterRenderingViewController._hasAccessedContentViewCoordinator
+ OBJC_IVAR_$_PRUISPosterRenderingViewController._sceneContentHidden
+ OBJC_IVAR_$_PRUISPosterRenderingViewController._sceneViewBackgroundColor
+ OBJC_IVAR_$_PRUISPosterRenderingViewController._viewBackgroundColor
+ _BSDispatchQueueAssertNot
+ _BSDispatchQueueCreateWithQualityOfService
+ _OBJC_CLASS_$_PUIPosterSnapshotBundleInMemoryCache
+ __110-[_PRUISPosterSnapshotControllerImpl _snapshotRequestDidFinishWithResult:snapshotterError:request:completion:]_block_invoke.128
+ __110-[_PRUISPosterSnapshotControllerImpl _snapshotRequestDidFinishWithResult:snapshotterError:request:completion:]_block_invoke.128.cold.1
+ __110-[_PRUISPosterSnapshotControllerImpl _snapshotRequestDidFinishWithResult:snapshotterError:request:completion:]_block_invoke.131
+ __54-[PRUISPosterChannelController initWithConfiguration:]_block_invoke.100
+ __56-[PRUISPosterRenderingViewController applyVisualEffect:]_block_invoke.126
+ __56-[PRUISPosterRenderingViewController applyVisualEffect:]_block_invoke.126.cold.1
+ __71-[PRUISPosterChannelViewController _snapshotCurrentPosterConfiguration]_block_invoke.100
+ __71-[PRUISPosterChannelViewController _snapshotCurrentPosterConfiguration]_block_invoke.103
+ __71-[PRUISPosterChannelViewController _snapshotCurrentPosterConfiguration]_block_invoke.103.cold.1
+ __71-[PRUISPosterChannelViewController _snapshotCurrentPosterConfiguration]_block_invoke.95
+ __71-[PRUISPosterChannelViewController _snapshotCurrentPosterConfiguration]_block_invoke_2.97
+ __72-[PRUISPosterSnapshotController executeSnapshotRequest:completionBlock:]_block_invoke.16
+ __72-[_PRUISPosterSnapshotControllerImpl executeSnapshotRequest:completion:]_block_invoke.118
+ __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.107
+ __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.107.cold.1
+ __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.112
+ __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.116
+ __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.88
+ __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.88.cold.1
+ __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.90
+ __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.99
+ __Block_copy
+ __Block_release
+ __DATA__TtCC21PosterBoardUIServices24PRUISPosterChannelReaperP33_FB148EC8685A74C4942C9852D80DCC0323OptionalSQLitePredicate
+ __IVARS__TtCC21PosterBoardUIServices24PRUISPosterChannelReaperP33_FB148EC8685A74C4942C9852D80DCC0323OptionalSQLitePredicate
+ __METACLASS_DATA__TtCC21PosterBoardUIServices24PRUISPosterChannelReaperP33_FB148EC8685A74C4942C9852D80DCC0323OptionalSQLitePredicate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_PUIPosterSnapshotDestinationProviding
+ __OBJC_$_PROTOCOL_REFS_PUIPosterSnapshotDestinationProviding
+ __OBJC_CLASS_PROTOCOLS_$_PRUISPosterChannelController
+ ___51-[PRUISPosterChannel prewarmSnapshotForDescriptor:]_block_invoke
+ ___52-[PRUISDeviceMotionDisablementAssertionManager init]_block_invoke
+ ___54-[PRUISPosterChannelController initWithConfiguration:]_block_invoke_4
+ ___55-[PRUISDeviceMotionController isGeneratingMotionEvents]_block_invoke
+ ___55-[PRUISDeviceMotionDisablementAssertionManager dealloc]_block_invoke
+ ___57-[PRUISDeviceMotionController stopGeneratingMotionEvents]_block_invoke
+ ___58-[PRUISDeviceMotionController startGeneratingMotionEvents]_block_invoke
+ ___58-[PRUISPosterChannelViewController _purgeSnapshotBundles:]_block_invoke
+ ___60-[PRUISDeviceMotionController setDeviceMotionActivityLevel:]_block_invoke
+ ___63+[PRUISPosterRenderingViewController _defaultExtensionProvider]_block_invoke
+ ___66-[PRUISPosterRenderingViewController _presentationContextModifier]_block_invoke
+ ___70-[PRUISDeviceMotionDisablementAssertionManager isDeviceMotionDisabled]_block_invoke
+ ___71-[PRUISPosterChannelViewController _snapshotCurrentPosterConfiguration]_block_invoke_2
+ ___72-[PRUISPosterChannel prewarmSnapshotForDefinition:interfaceOrientation:]_block_invoke
+ ___90-[PRUISPosterRenderingViewController _setSceneContentHidden:animationSettings:completion:]_block_invoke
+ ___90-[PRUISPosterRenderingViewController _setSceneContentHidden:animationSettings:completion:]_block_invoke_2
+ ___90-[PRUISPosterRenderingViewController _setSceneContentHidden:animationSettings:completion:]_block_invoke_3
+ ___90-[PRUISPosterRenderingViewController _setSceneContentHidden:animationSettings:completion:]_block_invoke_4
+ ___block_descriptor_32_e16_v16?0"UIView"8l
+ ___block_descriptor_40_e8_32s_e43_v16?0"UIMutableScenePresentationContext"8ls32l8
+ ___block_descriptor_40_e8_32s_e50_B24?0"PUIPosterSnapshotBundle"8"NSDictionary"16ls32l8
+ ___block_descriptor_40_e8_32w_e33_"PFTFuture"16?0"PFPosterPath"8lw32l8
+ ___block_descriptor_41_e8_32w_e8_v12?0B8lw32l8
+ ___block_descriptor_48_e8_32s40bs_e8_v12?0B8ls32l8s40l8
+ ___block_descriptor_48_e8_32s40s_e17_v16?0"NSArray"8ls32l8s40l8
+ ___block_descriptor_48_e8_32s40s_e17_v16?0"NSError"8ls32l8s40l8
+ ___block_descriptor_48_e8_32s40s_e33_v16?0"PUIPosterSnapshotBundle"8ls32l8s40l8
+ ___block_descriptor_64_e8_32s40s48s56bs_e89_v40?0"PUIPosterSnapshotRequest"8"_PRUISPosterSnapshotResult"16"NSError"24"NSError"32ls32l8s40l8s56l8s48l8
+ ___block_descriptor_72_e8_32s40s48s56s64w_e33_v16?0"PUIPosterSnapshotBundle"8lw64l8s32l8s40l8s48l8s56l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.155
+ __block_literal_global.164
+ __block_literal_global.166
+ __block_literal_global.168
+ __block_literal_global.196
+ _defaultExtensionProvider.__extensionProvider
+ _defaultExtensionProvider.onceToken
+ _objc_getProperty
+ _objc_msgSend$_contentViewCoordinator
+ _objc_msgSend$_defaultExtensionProvider
+ _objc_msgSend$_fetchSnapshotBundlesFutureForPosterUUID:
+ _objc_msgSend$_fetchWaitingForLiveRenderingSnapshotBundlesForPoster:
+ _objc_msgSend$_lock_currentGallery
+ _objc_msgSend$_lock_currentPosterConfiguration
+ _objc_msgSend$_presentationContextModifier
+ _objc_msgSend$_purgeSnapshotBundles:
+ _objc_msgSend$_queue_pauseGeneratingMotionEvents
+ _objc_msgSend$_queue_setDeviceMotionActivityLevel:
+ _objc_msgSend$_queue_startGeneratingMotionEvents
+ _objc_msgSend$_queue_stopGeneratingMotionEvents
+ _objc_msgSend$_setSceneContentHidden:animated:completion:
+ _objc_msgSend$_setSceneContentHidden:animationSettings:completion:
+ _objc_msgSend$_stopGeneratingMotionEventsRightNow
+ _objc_msgSend$appendDictionarySection:withName:skipIfEmpty:
+ _objc_msgSend$bs_safeAddObject:
+ _objc_msgSend$cacheSnapshotBundle:forPredicate:
+ _objc_msgSend$cachedSnapshotBundleSatisfyingPredicate:
+ _objc_msgSend$clearCachedSnapshotBundlesSatisfyingPredicate:
+ _objc_msgSend$deviceMotionMode
+ _objc_msgSend$filteredArrayUsingPredicate:
+ _objc_msgSend$initWithMotionSource:
+ _objc_msgSend$minusSet:
+ _objc_msgSend$pr_deviceMotionMode
+ _objc_msgSend$pui_executeSnapshotForDescriptor:outputDestination:candidateBundlesFutureProvider:
+ _objc_msgSend$sceneViewBackgroundColor
+ _objc_msgSend$setDeviceMotionMode:
+ _objc_msgSend$setSceneViewBackgroundColor:
+ _objc_msgSend$setViewBackgroundColor:
+ _objc_msgSend$setWithCapacity:
+ _objc_msgSend$snapshotCache
+ _objc_msgSend$viewBackgroundColor
+ _swift_initStaticObject
+ _symbolic SaySo23PUIPosterSnapshotBundleCG
+ _symbolic So10PFTPromiseCySo5NSSetCG
+ _symbolic So10PFTPromiseCy_____G 21PosterBoardUIServices24PRUISPosterChannelReaperC23OptionalSQLitePredicate33_FB148EC8685A74C4942C9852D80DCC03LLC
+ _symbolic So17PFSQLitePredicateC
+ _symbolic So17PFSQLitePredicateCSg
+ _symbolic So17PFSQLitePredicateCSgIegg_
+ _symbolic So17PFSQLitePredicateCz_Xx
+ _symbolic So28PUIPosterSnapshotSQLiteCacheC
+ _symbolic So32PUIPosterSnapshotBundlePredicateC
+ _symbolic _____ 21PosterBoardUIServices24PRUISPosterChannelReaperC23OptionalSQLitePredicate33_FB148EC8685A74C4942C9852D80DCC03LLC
+ _symbolic _____ So32PRUISPosterChannelOperationPhaseV
+ _symbolic _____SSIegyo_ So32PRUISPosterChannelOperationPhaseV
+ block_copy_helper.20
+ block_copy_helper.26
+ block_copy_helper.32
+ block_copy_helper.38
+ block_descriptor.22
+ block_descriptor.28
+ block_descriptor.34
+ block_descriptor.40
+ block_destroy_helper.21
+ block_destroy_helper.27
+ block_destroy_helper.33
+ block_destroy_helper.39
- +[PRUISPosterRenderingViewController _instancePool]
- -[PRUISDeviceMotionController _checkForSignificantMotionUpdateWithRotation:]
- -[PRUISDeviceMotionController _hasSignificantMotionForLatestRotation:]
- -[PRUISDeviceMotionController _resetSignificantMotionState]
- -[PRUISDeviceMotionController setIsGeneratingMotionEvents:]
- -[PRUISDeviceMotionController setSignificantMotion:]
- -[PRUISDeviceMotionDisablementAssertionManager deviceMotionDisableAssertions]
- -[PRUISDeviceMotionDisablementAssertionManager setDeviceMotionDisableAssertions:]
- -[PRUISPosterRenderingViewController _setContentHidden:animated:completion:]
- -[PRUISPosterRenderingViewController _setContentHidden:animationSettings:completion:]
- -[_PRUISPosterStagedSceneSettings pr_deviceMotionRotation]
- -[_PRUISPosterStagedSceneSettings pr_devicePitch]
- -[_PRUISPosterStagedSceneSettings pr_deviceRoll]
- -[_PRUISPosterStagedSceneSettings pr_deviceYaw]
- -[_PRUISPosterStagedSceneSettings pr_setDeviceMotionRotation:]
- -[_PRUISPosterStagedSceneSettings pr_setDevicePitch:]
- -[_PRUISPosterStagedSceneSettings pr_setDeviceRoll:]
- -[_PRUISPosterStagedSceneSettings pr_setDeviceYaw:]
- GCC_except_table146
- GCC_except_table32
- GCC_except_table47
- GCC_except_table59
- GCC_except_table71
- GCC_except_table72
- GCC_except_table75
- GCC_except_table85
- OBJC_IVAR_$_PRUISDeviceMotionController._isGeneratingMotionEvents
- OBJC_IVAR_$_PRUISDeviceMotionController._lock_lastSignificantRotationData
- OBJC_IVAR_$_PRUISDeviceMotionController._lock_significantMotion
- OBJC_IVAR_$_PRUISDeviceMotionController._lock_significantMotionCounter
- OBJC_IVAR_$_PRUISDeviceMotionDisablementAssertionManager._deviceMotionDisableAssertions
- OBJC_IVAR_$_PRUISPosterRenderingViewController._contentHidden
- OBJC_IVAR_$_PRUISPosterRenderingViewController._didLoadTitleStyleConfiguration
- OBJC_IVAR_$__PRUISPosterStagedSceneSettings._deviceMotionRotation
- OBJC_IVAR_$__PRUISPosterStagedSceneSettings._devicePitch
- OBJC_IVAR_$__PRUISPosterStagedSceneSettings._deviceRoll
- OBJC_IVAR_$__PRUISPosterStagedSceneSettings._deviceYaw
- _OBJC_CLASS_$_PFDeviceMotionUtilities
- _SPRotation3DIdentity
- __110-[_PRUISPosterSnapshotControllerImpl _snapshotRequestDidFinishWithResult:snapshotterError:request:completion:]_block_invoke.129
- __110-[_PRUISPosterSnapshotControllerImpl _snapshotRequestDidFinishWithResult:snapshotterError:request:completion:]_block_invoke.129.cold.1
- __110-[_PRUISPosterSnapshotControllerImpl _snapshotRequestDidFinishWithResult:snapshotterError:request:completion:]_block_invoke.132
- __54-[PRUISPosterChannelController initWithConfiguration:]_block_invoke.101
- __54-[PRUISPosterChannelController initWithConfiguration:]_block_invoke_2.108
- __56-[PRUISPosterRenderingViewController applyVisualEffect:]_block_invoke.125
- __56-[PRUISPosterRenderingViewController applyVisualEffect:]_block_invoke.125.cold.1
- __71-[PRUISPosterChannelViewController _snapshotCurrentPosterConfiguration]_block_invoke.93
- __71-[PRUISPosterChannelViewController _snapshotCurrentPosterConfiguration]_block_invoke.93.cold.1
- __72-[_PRUISPosterSnapshotControllerImpl executeSnapshotRequest:completion:]_block_invoke.119
- __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.106
- __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.106.cold.1
- __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.111
- __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.115
- __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.87
- __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.87.cold.1
- __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.89
- __84-[PRUISPosterRenderingViewController _setRenderingMode:canUseInitialSnapshotBundle:]_block_invoke.98
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_PUIPosterSnapshotDestinationProviding
- ___101-[PRUISPosterRenderingViewController _updateBackgroundSceneToSize:orientation:withAnimationSettings:]_block_invoke_2
- ___104-[PRUISDeviceMotionDisablementAssertionManager _queue_acquireDeviceMotionDisablementAssertionForReason:]_block_invoke
- ___51+[PRUISPosterRenderingViewController _instancePool]_block_invoke
- ___57-[PRUISPosterChannelViewController _purgeSnapshotBundle:]_block_invoke
- ___64-[PRUISPosterChannelViewController _purgeSnapshotBundlesFuture:]_block_invoke_2
- ___69-[PRUISPosterRenderingViewController _sceneContentReadinessDidChange]_block_invoke_2
- ___72-[PRUISPosterSnapshotController executeSnapshotRequest:completionBlock:]_block_invoke_7
- ___85-[PRUISPosterRenderingViewController _setContentHidden:animationSettings:completion:]_block_invoke
- ___block_descriptor_40_e8_32s_e40_v32?0"PUIPosterSnapshotBundle"8Q16^B24ls32l8
- ___block_descriptor_48_e8_32s40bs_e89_v40?0"PUIPosterSnapshotRequest"8"_PRUISPosterSnapshotResult"16"NSError"24"NSError"32ls40l8s32l8
- ___block_descriptor_48_e8_32s40w_e33_v16?0"PUIPosterSnapshotBundle"8lw40l8s32l8
- ___block_descriptor_49_e8_32bs40w_e8_v12?0B8lw40l8s32l8
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.151
- __block_literal_global.157
- __block_literal_global.163
- __block_literal_global.186
- _instancePool.__extensionProvider
- _instancePool.onceToken
- _objc_msgSend$_checkForSignificantMotionUpdateWithRotation:
- _objc_msgSend$_hasSignificantMotionForLatestRotation:
- _objc_msgSend$_instancePool
- _objc_msgSend$_resetSignificantMotionState
- _objc_msgSend$_setContentHidden:animated:completion:
- _objc_msgSend$_setContentHidden:animationSettings:completion:
- _objc_msgSend$_ui_encodeCGFloat:forKey:
- _objc_msgSend$decodeArrayOfObjectsOfClass:forKey:
- _objc_msgSend$pr_deviceMotionRotation
- _objc_msgSend$pr_devicePitch
- _objc_msgSend$pr_deviceRoll
- _objc_msgSend$pr_deviceYaw
- _objc_msgSend$pr_setDeviceMotionRotation:
- _objc_msgSend$pr_setDevicePitch:
- _objc_msgSend$pr_setDeviceRoll:
- _objc_msgSend$pr_setDeviceYaw:
- _objc_msgSend$rotationFromSerializedRepresentation:
- _objc_msgSend$serializedRepresentationFromRotation:

```
