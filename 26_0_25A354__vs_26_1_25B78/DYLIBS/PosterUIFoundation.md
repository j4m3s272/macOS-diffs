## PosterUIFoundation

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterUIFoundation.framework/Versions/A/PosterUIFoundation`

```diff

-290.0.0.0.0
-  __TEXT.__text: 0x8d960
-  __TEXT.__auth_stubs: 0x1b50
-  __TEXT.__objc_methlist: 0xa43c
-  __TEXT.__const: 0xa94
-  __TEXT.__oslogstring: 0x35c1
-  __TEXT.__cstring: 0x5c72
-  __TEXT.__gcc_except_tab: 0x1678
+304.1.3.400.0
+  __TEXT.__text: 0x8fe1c
+  __TEXT.__auth_stubs: 0x1b80
+  __TEXT.__objc_methlist: 0xa544
+  __TEXT.__const: 0xc24
+  __TEXT.__oslogstring: 0x36d1
+  __TEXT.__cstring: 0x5d82
+  __TEXT.__gcc_except_tab: 0x1624
   __TEXT.__dlopen_cstrs: 0x152
   __TEXT.__swift5_typeref: 0x502
   __TEXT.__constg_swiftt: 0x1d4

   __TEXT.__swift5_proto: 0x24
   __TEXT.__swift5_types: 0x24
   __TEXT.__swift5_capture: 0x10
-  __TEXT.__unwind_info: 0x2650
-  __TEXT.__objc_classname: 0x16d6
-  __TEXT.__objc_methname: 0x189dd
-  __TEXT.__objc_methtype: 0x3e4c
-  __TEXT.__objc_stubs: 0x10d80
+  __TEXT.__unwind_info: 0x26e8
+  __TEXT.__objc_classname: 0x1749
+  __TEXT.__objc_methname: 0x18c97
+  __TEXT.__objc_methtype: 0x3e29
+  __TEXT.__objc_stubs: 0x10e00
   __DATA_CONST.__got: 0xde0
-  __DATA_CONST.__const: 0x2550
-  __DATA_CONST.__objc_classlist: 0x4a0
+  __DATA_CONST.__const: 0x2658
+  __DATA_CONST.__objc_classlist: 0x4b8
   __DATA_CONST.__objc_catlist: 0xc0
   __DATA_CONST.__objc_protolist: 0x1b8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5590
+  __DATA_CONST.__objc_selrefs: 0x55d8
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x3d8
+  __DATA_CONST.__objc_superrefs: 0x3f0
   __DATA_CONST.__objc_arraydata: 0x1b0
-  __AUTH_CONST.__auth_got: 0xdb8
+  __AUTH_CONST.__auth_got: 0xdd0
   __AUTH_CONST.__auth_ptr: 0x1c0
-  __AUTH_CONST.__const: 0xfc0
-  __AUTH_CONST.__cfstring: 0x6740
-  __AUTH_CONST.__objc_const: 0x1d6b8
+  __AUTH_CONST.__const: 0xf80
+  __AUTH_CONST.__cfstring: 0x6840
+  __AUTH_CONST.__objc_const: 0x1d928
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_intobj: 0x318
   __AUTH_CONST.__objc_doubleobj: 0x2b0
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_floatobj: 0x20
-  __AUTH.__objc_data: 0x2140
+  __AUTH.__objc_data: 0x2190
   __AUTH.__data: 0x110
-  __DATA.__objc_ivar: 0xb78
+  __DATA.__objc_ivar: 0xb68
   __DATA.__data: 0x16c0
   __DATA.__bss: 0x7f0
   __DATA.__common: 0x18
-  __DATA_DIRTY.__objc_data: 0xcd0
+  __DATA_DIRTY.__objc_data: 0xd70
   __DATA_DIRTY.__bss: 0xe0
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 661E6E69-FFD7-37E7-82AA-737BAD89F7DF
-  Functions: 3856
-  Symbols:   10112
+  UUID: 184334A0-348D-387F-A7AC-4590D0AAFA78
+  Functions: 3878
+  Symbols:   10159
   CStrings:  0
 
Symbols:
+ +[PUIStylePickerSegmentedControl defaultHeight]
+ -[FBSMutableSceneClientSettings(PosterUIFoundation) pui_setAdaptiveTimeHeightUserConfigured:]
+ -[FBSMutableSceneClientSettings(PosterUIFoundation) pui_setWantsSuitableSnapshotChecks:]
+ -[FBSSceneClientSettings(PosterUIFoundation) pui_isAdaptiveTimeHeightUserConfigured]
+ -[FBSSceneClientSettings(PosterUIFoundation) pui_wantsSuitableSnapshotChecks]
+ -[FBScene(PosterUIFoundation) _pui_checkForSuitableSnapshotBundlesWithPromise:candidateBundlesFuture:descriptor:outputDestination:snapshottingAssertion:executeIfNecessary:]
+ -[FBScene(PosterUIFoundation) _pui_ensureOutputDestination:error:]
+ -[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:]
+ -[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:].cold.1
+ -[FBScene(PosterUIFoundation) _pui_executeOutOfProcessSnapshotWithPromise:descriptor:outputDestination:snapshottingAssertion:]
+ -[FBScene(PosterUIFoundation) _pui_finishAndCleanupSnapshottingPromise:bundle:outputDestination:snapshottingAssertion:error:]
+ -[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:candidateBundlesFutureProvider:]
+ -[PUIPosterSnapshotBundle fileResourceIdentifier]
+ -[PUIPosterSnapshotBundleBuilder buildWithOutputURL:diskFormat:finalizedMutator:error:]
+ -[PUIPosterSnapshotBundleInMemoryCache .cxx_destruct]
+ -[PUIPosterSnapshotBundleInMemoryCache cacheSnapshotBundle:forPredicate:]
+ -[PUIPosterSnapshotBundleInMemoryCache cacheSnapshotBundle:forPredicate:].cold.1
+ -[PUIPosterSnapshotBundleInMemoryCache cacheSnapshotBundle:forPredicate:].cold.2
+ -[PUIPosterSnapshotBundleInMemoryCache cachedSnapshotBundleSatisfyingPredicate:]
+ -[PUIPosterSnapshotBundleInMemoryCache clearCachedSnapshotBundlesSatisfyingPredicate:]
+ -[PUIPosterSnapshotBundleInMemoryCache init]
+ -[PUIPosterSnapshotBundlePredicate satisfiesPredicate:]
+ -[PUIPosterSnapshotFilesystemCache reachableCacheFuture]
+ -[PUIPosterSnapshotFilesystemCache snapshotDestinationFutureForPath:clientAuditToken:]
+ -[PUIPosterSnapshotSQLiteCache reachableCacheFuture]
+ -[PUIPosterSnapshotSQLiteCache snapshotDestinationFutureForPath:clientAuditToken:]
+ -[PUISceneSnapshotCandidateSnapshotContextsAction candidateSnapshotContexts]
+ -[PUISceneSnapshotCandidateSnapshotContextsAction inflightSnapshotDescriptor]
+ -[PUISceneSnapshotCandidateSnapshotContextsAction initWithCandidateSnapshotContexts:inflightSnapshotDescriptor:responder:]
+ -[PUISceneSnapshotCandidateSnapshotContextsAction respondWithError:]
+ -[PUISceneSnapshotCandidateSnapshotContextsAction respondWithSuitableURL:]
+ -[PUIStylePickerHomeScreenConfiguration _clampedColorForInputColor:]
+ -[PUIStylePickerSegmentedControl .cxx_destruct]
+ -[PUIStylePickerSegmentedControl _updateSegmentWidths]
+ -[PUIStylePickerSegmentedControl calculatedWidthForAvailableWidth:]
+ -[PUIStylePickerSegmentedControl initWithFrame:actions:]
+ -[PUIStylePickerSegmentedControl layoutSubviews]
+ -[_PUIPosterSnapshotBundleInMemoryCacheEntry .cxx_destruct]
+ -[_PUIPosterSnapshotBundleInMemoryCacheEntry bundle]
+ -[_PUIPosterSnapshotBundleInMemoryCacheEntry initWithPredicate:bundle:]
+ -[_PUIPosterSnapshotBundleInMemoryCacheEntry predicate]
+ -[_PUIPosterSnapshotBundleInMemoryCacheEntry setBundle:]
+ -[_PUIPosterSnapshotBundleInMemoryCacheEntry setPredicate:]
+ GCC_except_table28
+ GCC_except_table40
+ GCC_except_table48
+ GCC_except_table49
+ GCC_except_table56
+ OBJC_IVAR_$_PUIPosterSnapshotBundle._fileResourceIdentifier
+ OBJC_IVAR_$_PUIPosterSnapshotBundleInMemoryCache._cacheEntries
+ OBJC_IVAR_$_PUIStylePickerSegmentedControl._idealSegmentWidths
+ OBJC_IVAR_$_PUIStylePickerSegmentedControl._lastKnownWidth
+ OBJC_IVAR_$_PUIStylePickerSegmentedControl._segmentMinimumWidth
+ OBJC_IVAR_$_PUIStylePickerSegmentedControl._totalIdealWidth
+ OBJC_IVAR_$__PUIPosterSnapshotBundleInMemoryCacheEntry._bundle
+ OBJC_IVAR_$__PUIPosterSnapshotBundleInMemoryCacheEntry._predicate
+ _CFDataGetLength
+ _MGIsDeviceOneOfType
+ _OBJC_CLASS_$_PUIPosterSnapshotBundleInMemoryCache
+ _OBJC_CLASS_$_PUISceneSnapshotCandidateSnapshotContextsAction
+ _OBJC_CLASS_$_PUIStylePickerSegmentedControl
+ _OBJC_CLASS_$__PUIPosterSnapshotBundleInMemoryCacheEntry
+ _OBJC_METACLASS_$_PUIPosterSnapshotBundleInMemoryCache
+ _OBJC_METACLASS_$_PUISceneSnapshotCandidateSnapshotContextsAction
+ _OBJC_METACLASS_$_PUIStylePickerSegmentedControl
+ _OBJC_METACLASS_$__PUIPosterSnapshotBundleInMemoryCacheEntry
+ _PUIImageOrientationForCGImageOrientation
+ __126-[FBScene(PosterUIFoundation) _pui_executeOutOfProcessSnapshotWithPromise:descriptor:outputDestination:snapshottingAssertion:]_block_invoke.50
+ __172-[FBScene(PosterUIFoundation) _pui_checkForSuitableSnapshotBundlesWithPromise:candidateBundlesFuture:descriptor:outputDestination:snapshottingAssertion:executeIfNecessary:]_block_invoke.26
+ __45-[PUIPosterSnapshotter _teardownAllSnapshots]_block_invoke.39
+ __54-[PUIPosterSnapshotter _mainQueue_lock_startExtension]_block_invoke.42
+ __54-[PUIPosterSnapshotter _mainQueue_lock_startExtension]_block_invoke.43
+ __54-[PUIPosterSnapshotter _mainQueue_lock_startExtension]_block_invoke.43.cold.1
+ __54-[PUIPosterSnapshotter _mainQueue_lock_startExtension]_block_invoke.43.cold.2
+ __60-[FBScene(PosterUIFoundation) pui_invalidateWithCompletion:]_block_invoke.117
+ __60-[FBScene(PosterUIFoundation) pui_invalidateWithCompletion:]_block_invoke.117.cold.1
+ __60-[PUIPosterSnapshotSQLiteCache cacheSnapshotBundle:options:]_block_invoke.55
+ __65-[PUIPosterSceneSnapshotter _mainQueue_captureSnapshotWithScene:]_block_invoke.37
+ __65-[PUIPosterSceneSnapshotter _mainQueue_captureSnapshotWithScene:]_block_invoke_2.39
+ __68-[PUIPosterSnapshotBundlePredicate(SQLiteAdditions) SQLitePredicate]_block_invoke.503
+ __69-[_PUIPosterSnapshotSQLiteCacheImplementation prepareCacheWithError:]_block_invoke.560
+ __75-[PUIPosterSnapshotSQLiteCache discardSnapshotBundlesMatchingSQLPredicate:]_block_invoke.46
+ __75-[_PUIPosterSnapshotSQLiteCacheImplementation cacheSnapshotBundle:options:]_block_invoke.589
+ __77-[PUIPosterSceneSnapshotter _teardownSceneSynchronously:sceneWasDeactivated:]_block_invoke.47
+ __77-[PUIPosterSceneSnapshotter _teardownSceneSynchronously:sceneWasDeactivated:]_block_invoke_2.48
+ __78-[PUIPosterSnapshotter enqueueSnapshotRequest:destinationProvider:completion:]_block_invoke.37
+ __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.58
+ __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.58.cold.1
+ __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.59
+ __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.59.cold.1
+ __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.60
+ __86-[PUIPosterSnapshotFilesystemCache cacheSnapshotBundle:forRequest:options:completion:]_block_invoke.103
+ __86-[PUIPosterSnapshotFilesystemCache cacheSnapshotBundle:forRequest:options:completion:]_block_invoke.99
+ __86-[PUIPosterSnapshotFilesystemCache cacheSnapshotBundle:forRequest:options:completion:]_block_invoke_2.109
+ __87-[PUIPosterSnapshotBundleBuilder buildWithOutputURL:diskFormat:finalizedMutator:error:]_block_invoke.119
+ __90-[_PUIPosterSnapshotSQLiteCacheImplementation discardSnapshotBundlesMatchingSQLPredicate:]_block_invoke.571
+ __90-[_PUIPosterSnapshotSQLiteCacheImplementation discardSnapshotBundlesMatchingSQLPredicate:]_block_invoke.573
+ __98-[PUIPosterSnapshotter sceneSnapshotterDidInvalidateScene:didWaitForSceneInvalidation:forRequest:]_block_invoke.40
+ __99-[_PUIPosterSnapshotSQLiteCacheImplementation snapshotBundlesMatchingSQLPredicate:orderedBy:limit:]_block_invoke.581
+ __99-[_PUIPosterSnapshotSQLiteCacheImplementation snapshotBundlesMatchingSQLPredicate:orderedBy:limit:]_block_invoke.583
+ __OBJC_$_CLASS_METHODS_PUIStylePickerSegmentedControl
+ __OBJC_$_CLASS_PROP_LIST_PUISceneSnapshotCandidateSnapshotContextsAction
+ __OBJC_$_INSTANCE_METHODS_PUIPosterSnapshotBundleInMemoryCache
+ __OBJC_$_INSTANCE_METHODS_PUISceneSnapshotCandidateSnapshotContextsAction
+ __OBJC_$_INSTANCE_METHODS_PUIStylePickerSegmentedControl
+ __OBJC_$_INSTANCE_METHODS__PUIPosterSnapshotBundleInMemoryCacheEntry
+ __OBJC_$_INSTANCE_VARIABLES_PUIPosterSnapshotBundleInMemoryCache
+ __OBJC_$_INSTANCE_VARIABLES_PUIStylePickerSegmentedControl
+ __OBJC_$_INSTANCE_VARIABLES__PUIPosterSnapshotBundleInMemoryCacheEntry
+ __OBJC_$_PROP_LIST_PUISceneSnapshotCandidateSnapshotContextsAction
+ __OBJC_$_PROP_LIST__PUIPosterSnapshotBundleInMemoryCacheEntry
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_PUIPosterSnapshotDestinationProviding
+ __OBJC_$_PROTOCOL_REFS_PUIPosterSnapshotDestinationProviding
+ __OBJC_CLASS_PROTOCOLS_$_PUISceneSnapshotCandidateSnapshotContextsAction
+ __OBJC_CLASS_RO_$_PUIPosterSnapshotBundleInMemoryCache
+ __OBJC_CLASS_RO_$_PUISceneSnapshotCandidateSnapshotContextsAction
+ __OBJC_CLASS_RO_$_PUIStylePickerSegmentedControl
+ __OBJC_CLASS_RO_$__PUIPosterSnapshotBundleInMemoryCacheEntry
+ __OBJC_METACLASS_RO_$_PUIPosterSnapshotBundleInMemoryCache
+ __OBJC_METACLASS_RO_$_PUISceneSnapshotCandidateSnapshotContextsAction
+ __OBJC_METACLASS_RO_$_PUIStylePickerSegmentedControl
+ __OBJC_METACLASS_RO_$__PUIPosterSnapshotBundleInMemoryCacheEntry
+ ___114-[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:]_block_invoke
+ ___114-[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:]_block_invoke_2
+ ___114-[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:]_block_invoke_3
+ ___114-[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:]_block_invoke_4
+ ___114-[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:]_block_invoke_5
+ ___114-[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:]_block_invoke_6
+ ___114-[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:]_block_invoke_7
+ ___114-[FBScene(PosterUIFoundation) _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:]_block_invoke_8
+ ___126-[FBScene(PosterUIFoundation) _pui_executeOutOfProcessSnapshotWithPromise:descriptor:outputDestination:snapshottingAssertion:]_block_invoke
+ ___172-[FBScene(PosterUIFoundation) _pui_checkForSuitableSnapshotBundlesWithPromise:candidateBundlesFuture:descriptor:outputDestination:snapshottingAssertion:executeIfNecessary:]_block_invoke
+ ___172-[FBScene(PosterUIFoundation) _pui_checkForSuitableSnapshotBundlesWithPromise:candidateBundlesFuture:descriptor:outputDestination:snapshottingAssertion:executeIfNecessary:]_block_invoke_2
+ ___172-[FBScene(PosterUIFoundation) _pui_checkForSuitableSnapshotBundlesWithPromise:candidateBundlesFuture:descriptor:outputDestination:snapshottingAssertion:executeIfNecessary:]_block_invoke_3
+ ___172-[FBScene(PosterUIFoundation) _pui_checkForSuitableSnapshotBundlesWithPromise:candidateBundlesFuture:descriptor:outputDestination:snapshottingAssertion:executeIfNecessary:]_block_invoke_4
+ ___172-[FBScene(PosterUIFoundation) _pui_checkForSuitableSnapshotBundlesWithPromise:candidateBundlesFuture:descriptor:outputDestination:snapshottingAssertion:executeIfNecessary:]_block_invoke_5
+ ___52-[PUIPosterSnapshotSQLiteCache reachableCacheFuture]_block_invoke
+ ___56-[PUIPosterSnapshotFilesystemCache reachableCacheFuture]_block_invoke
+ ___65-[PUIPosterSceneSnapshotter _mainQueue_captureSnapshotWithScene:]_block_invoke_3
+ ___80-[PUIPosterSnapshotBundleInMemoryCache cachedSnapshotBundleSatisfyingPredicate:]_block_invoke
+ ___87-[PUIPosterSnapshotBundleBuilder buildWithOutputURL:diskFormat:finalizedMutator:error:]_block_invoke
+ ___block_descriptor_40_e8_32s_e52_B16?0"_PUIPosterSnapshotBundleInMemoryCacheEntry"8ls32l8
+ ___block_descriptor_40_e8_32w_e60_"<PFTFuture>"16?0"_PUIPosterSnapshotSQLiteCacheInstance"8lw32l8
+ ___block_descriptor_40_e8_32w_e9_16?0^8lw32l8
+ ___block_descriptor_48_e8_32s40s_e51_"<PFTFuture>"16?0"PUIPosterSnapshotDestination"8ls32l8s40l8
+ ___block_descriptor_48_e8_32s40w_e33_v16?0"FBSMutableSceneSettings"8lw40l8s32l8
+ ___block_descriptor_48_e8_32s40w_e35_v16?0"FBSMutableSceneParameters"8lw40l8s32l8
+ ___block_descriptor_64_e8_32s40s48s56r_e26_v16?0"BSActionResponse"8ls32l8s40l8r56l8s48l8
+ ___block_descriptor_72_e8_32s40s48s56s64s_e30_"<PFTFuture>"16?0"NSError"8ls32l8s40l8s48l8s56l8s64l8
+ ___block_descriptor_72_e8_32s40s48s56s64s_e5_v8?0ls32l8s40l8s48l8s56l8s64l8
+ ___block_descriptor_73_e8_32s40s48s56s64s_e45_v24?0"PUIPosterSnapshotBundle"8"NSError"16ls32l8s40l8s48l8s56l8s64l8
+ ___block_descriptor_80_e8_32s40s48s56s64s72bs_e30_"<PFTFuture>"16?0"NSArray"8ls72l8s32l8s40l8s48l8s56l8s64l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.104
+ __block_literal_global.271
+ __block_literal_global.286
+ __block_literal_global.294
+ __block_literal_global.298
+ __block_literal_global.311
+ __block_literal_global.316
+ __block_literal_global.333
+ __block_literal_global.373
+ __block_literal_global.563
+ _objc_msgSend$_clampedColorForInputColor:
+ _objc_msgSend$_pui_checkForSuitableSnapshotBundlesWithPromise:candidateBundlesFuture:descriptor:outputDestination:snapshottingAssertion:executeIfNecessary:
+ _objc_msgSend$_pui_ensureOutputDestination:error:
+ _objc_msgSend$_pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:
+ _objc_msgSend$_pui_executeOutOfProcessSnapshotWithPromise:descriptor:outputDestination:snapshottingAssertion:
+ _objc_msgSend$_pui_finishAndCleanupSnapshottingPromise:bundle:outputDestination:snapshottingAssertion:error:
+ _objc_msgSend$buildWithOutputURL:diskFormat:finalizedMutator:error:
+ _objc_msgSend$fileResourceIdentifier
+ _objc_msgSend$flatMap:continuationScheduler:
+ _objc_msgSend$initWithCandidateSnapshotContexts:inflightSnapshotDescriptor:responder:
+ _objc_msgSend$initWithPredicate:bundle:
+ _objc_msgSend$pf_description
+ _objc_msgSend$predicate
+ _objc_msgSend$pui_executeSnapshotForDescriptor:outputDestination:candidateBundlesFutureProvider:
+ _objc_msgSend$pui_wantsSuitableSnapshotChecks
+ _objc_msgSend$reachableCacheFuture
+ _objc_msgSend$recover:onErrorScheduler:
+ _objc_msgSend$satisfiesPredicate:
+ _objc_msgSend$snapshotDestinationFutureForPath:clientAuditToken:
+ _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:.fallbackQueue
+ _pui_executeInProcessSnapshotForDescriptor:outputDestination:snapshottingAssertion:.onceToken
- +[PUIStylePickerHomeScreenItemVariantPicker defaultHeight]
- -[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:].cold.1
- -[PUIPosterSceneComponent _main_updateState].cold.2
- -[PUIPosterSnapshotFilesystemCache checkCacheIsReachableAsync]
- -[PUIPosterSnapshotFilesystemCache snapshotDestinationForPath:clientAuditToken:error:]
- -[PUIPosterSnapshotSQLiteCache checkCacheIsReachableAsync]
- -[PUIPosterSnapshotSQLiteCache snapshotDestinationForPath:clientAuditToken:error:]
- -[PUIStyleFontWeightSlider _createCustomThumbView]
- -[PUIStyleFontWeightSlider contentBackgroundColor]
- -[PUIStyleFontWeightSlider createThumbView]
- -[PUIStyleFontWeightSlider dealloc]
- -[PUIStyleFontWeightSlider setContentBackgroundColor:]
- -[PUIStyleFontWeightSlider setThumbBorderLayer:]
- -[PUIStyleFontWeightSlider setThumbClippingLayer:]
- -[PUIStyleFontWeightSlider setThumbContentLayer:]
- -[PUIStyleFontWeightSlider setThumbSoftShadowLayer:]
- -[PUIStyleFontWeightSlider setThumbView:]
- -[PUIStyleFontWeightSlider setUserInterfaceStyleTraitChangeRegistration:]
- -[PUIStyleFontWeightSlider thumbBorderLayer]
- -[PUIStyleFontWeightSlider thumbClippingLayer]
- -[PUIStyleFontWeightSlider thumbContentLayer]
- -[PUIStyleFontWeightSlider thumbRectForBounds:trackRect:value:]
- -[PUIStyleFontWeightSlider thumbSoftShadowLayer]
- -[PUIStyleFontWeightSlider thumbView]
- -[PUIStyleFontWeightSlider userInterfaceStyleTraitChangeRegistration]
- -[PUIStylePickerHomeScreenItemVariantPicker .cxx_destruct]
- -[PUIStylePickerHomeScreenItemVariantPicker _updateSegmentWidths]
- -[PUIStylePickerHomeScreenItemVariantPicker calculatedWidthForAvailableWidth:]
- -[PUIStylePickerHomeScreenItemVariantPicker initWithFrame:actions:]
- -[PUIStylePickerHomeScreenItemVariantPicker layoutSubviews]
- GCC_except_table45
- OBJC_IVAR_$_PUIStyleFontWeightSlider._contentBackgroundColor
- OBJC_IVAR_$_PUIStyleFontWeightSlider._thumbBorderLayer
- OBJC_IVAR_$_PUIStyleFontWeightSlider._thumbClippingLayer
- OBJC_IVAR_$_PUIStyleFontWeightSlider._thumbContentLayer
- OBJC_IVAR_$_PUIStyleFontWeightSlider._thumbSoftShadowLayer
- OBJC_IVAR_$_PUIStyleFontWeightSlider._thumbView
- OBJC_IVAR_$_PUIStyleFontWeightSlider._userInterfaceStyleTraitChangeRegistration
- OBJC_IVAR_$_PUIStylePickerHomeScreenItemVariantPicker._idealSegmentWidths
- OBJC_IVAR_$_PUIStylePickerHomeScreenItemVariantPicker._lastKnownWidth
- OBJC_IVAR_$_PUIStylePickerHomeScreenItemVariantPicker._segmentMinimumWidth
- OBJC_IVAR_$_PUIStylePickerHomeScreenItemVariantPicker._totalIdealWidth
- OBJC_IVAR_$_PUIStylePickerHomeScreenTintSourceControl._unreleasedBanner
- _CGAffineTransformRotate
- _OBJC_CLASS_$_PUIStylePickerHomeScreenItemVariantPicker
- _OBJC_CLASS_$_UITraitCollection
- _OBJC_METACLASS_$_PUIStylePickerHomeScreenItemVariantPicker
- _UIFontWeightBold
- __45-[PUIPosterSnapshotter _teardownAllSnapshots]_block_invoke.33
- __54-[PUIPosterSnapshotter _mainQueue_lock_startExtension]_block_invoke.36
- __54-[PUIPosterSnapshotter _mainQueue_lock_startExtension]_block_invoke.37
- __54-[PUIPosterSnapshotter _mainQueue_lock_startExtension]_block_invoke.37.cold.1
- __54-[PUIPosterSnapshotter _mainQueue_lock_startExtension]_block_invoke.37.cold.2
- __60-[FBScene(PosterUIFoundation) pui_invalidateWithCompletion:]_block_invoke.103
- __60-[FBScene(PosterUIFoundation) pui_invalidateWithCompletion:]_block_invoke.103.cold.1
- __60-[PUIPosterSnapshotSQLiteCache cacheSnapshotBundle:options:]_block_invoke.58
- __65-[PUIPosterSceneSnapshotter _mainQueue_captureSnapshotWithScene:]_block_invoke.34
- __68-[PUIPosterSnapshotBundlePredicate(SQLiteAdditions) SQLitePredicate]_block_invoke.500
- __69-[_PUIPosterSnapshotSQLiteCacheImplementation prepareCacheWithError:]_block_invoke.556
- __70-[PUIPosterSnapshotBundleBuilder buildWithOutputURL:diskFormat:error:]_block_invoke.119
- __75-[PUIPosterSnapshotSQLiteCache discardSnapshotBundlesMatchingSQLPredicate:]_block_invoke.49
- __75-[_PUIPosterSnapshotSQLiteCacheImplementation cacheSnapshotBundle:options:]_block_invoke.585
- __77-[PUIPosterSceneSnapshotter _teardownSceneSynchronously:sceneWasDeactivated:]_block_invoke.43
- __77-[PUIPosterSceneSnapshotter _teardownSceneSynchronously:sceneWasDeactivated:]_block_invoke_2.44
- __78-[PUIPosterSnapshotter enqueueSnapshotRequest:destinationProvider:completion:]_block_invoke.31
- __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.61
- __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.61.cold.1
- __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.62
- __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.62.cold.1
- __81-[PUIPosterSnapshotSQLiteCache snapshotBundlesMatchingPredicate:orderedBy:limit:]_block_invoke.63
- __86-[PUIPosterSnapshotFilesystemCache cacheSnapshotBundle:forRequest:options:completion:]_block_invoke.90
- __86-[PUIPosterSnapshotFilesystemCache cacheSnapshotBundle:forRequest:options:completion:]_block_invoke.97
- __86-[PUIPosterSnapshotFilesystemCache cacheSnapshotBundle:forRequest:options:completion:]_block_invoke_2.103
- __90-[_PUIPosterSnapshotSQLiteCacheImplementation discardSnapshotBundlesMatchingSQLPredicate:]_block_invoke.567
- __90-[_PUIPosterSnapshotSQLiteCacheImplementation discardSnapshotBundlesMatchingSQLPredicate:]_block_invoke.569
- __98-[PUIPosterSnapshotter sceneSnapshotterDidInvalidateScene:didWaitForSceneInvalidation:forRequest:]_block_invoke.34
- __99-[_PUIPosterSnapshotSQLiteCacheImplementation snapshotBundlesMatchingSQLPredicate:orderedBy:limit:]_block_invoke.577
- __99-[_PUIPosterSnapshotSQLiteCacheImplementation snapshotBundlesMatchingSQLPredicate:orderedBy:limit:]_block_invoke.579
- __OBJC_$_CLASS_METHODS_PUIStylePickerHomeScreenItemVariantPicker
- __OBJC_$_INSTANCE_METHODS_PUIStylePickerHomeScreenItemVariantPicker
- __OBJC_$_INSTANCE_VARIABLES_PUIStylePickerHomeScreenItemVariantPicker
- __OBJC_$_PROP_LIST_PUIStyleFontWeightSlider
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_PUIPosterSnapshotDestinationProviding
- __OBJC_CLASS_RO_$_PUIStylePickerHomeScreenItemVariantPicker
- __OBJC_METACLASS_RO_$_PUIStylePickerHomeScreenItemVariantPicker
- ___32-[PUIStyleFontWeightSlider init]_block_invoke
- ___32-[PUIStyleFontWeightSlider init]_block_invoke_2
- ___58-[PUIPosterSnapshotSQLiteCache checkCacheIsReachableAsync]_block_invoke
- ___62-[PUIPosterSnapshotFilesystemCache checkCacheIsReachableAsync]_block_invoke
- ___70-[PUIPosterSnapshotBundleBuilder buildWithOutputURL:diskFormat:error:]_block_invoke
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_10
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_11
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_2
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_3
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_4
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_5
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_6
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_7
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_8
- ___82-[FBScene(PosterUIFoundation) pui_executeSnapshotForDescriptor:outputDestination:]_block_invoke_9
- ___block_descriptor_32_e36_"UIColor"16?0"UITraitCollection"8l
- ___block_descriptor_32_e60_"<PFTFuture>"16?0"_PUIPosterSnapshotSQLiteCacheInstance"8l
- ___block_descriptor_48_e8_32s40w_e33_v16?0"FBSMutableSceneSettings"8ls32l8w40l8
- ___block_descriptor_48_e8_32s40w_e35_v16?0"FBSMutableSceneParameters"8ls32l8w40l8
- ___block_descriptor_56_e8_32s40s48r_e45_v24?0"PUIPosterSnapshotBundle"8"NSError"16ls32l8r48l8s40l8
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.268
- __block_literal_global.280
- __block_literal_global.288
- __block_literal_global.295
- __block_literal_global.299
- __block_literal_global.328
- __block_literal_global.369
- __block_literal_global.37
- __block_literal_global.559
- __block_literal_global.90
- _objc_msgSend$_createCustomThumbView
- _objc_msgSend$checkCacheIsReachableAsync
- _objc_msgSend$contentBackgroundColor
- _objc_msgSend$initWithDynamicProvider:
- _objc_msgSend$lineWidth
- _objc_msgSend$resolvedColorWithTraitCollection:
- _objc_msgSend$setEnabled:
- _objc_msgSend$snapshotDestinationForPath:clientAuditToken:error:
- _objc_msgSend$systemBlueColor
- _objc_msgSend$systemFontOfSize:weight:
- _objc_msgSend$systemGray4Color
- _objc_msgSend$systemRedColor
- _objc_msgSend$thumbContentLayer
- _objc_msgSend$traitCollectionWithUserInterfaceStyle:
- _objc_msgSend$unregisterForTraitChanges:
- _os_variant_has_internal_ui
- pui_executeSnapshotForDescriptor:outputDestination:.fallbackQueue
- pui_executeSnapshotForDescriptor:outputDestination:.onceToken

```
