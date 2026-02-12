## PosterKit

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterKit.framework/Versions/A/PosterKit`

```diff

-290.0.0.0.0
-  __TEXT.__text: 0xfcdf8
-  __TEXT.__auth_stubs: 0x1e50
-  __TEXT.__objc_methlist: 0x12d84
-  __TEXT.__const: 0x1da4
-  __TEXT.__cstring: 0x8648
-  __TEXT.__oslogstring: 0x4cf9
-  __TEXT.__gcc_except_tab: 0x224c
+304.1.3.400.0
+  __TEXT.__text: 0xffec0
+  __TEXT.__auth_stubs: 0x1e40
+  __TEXT.__objc_methlist: 0x12f3c
+  __TEXT.__const: 0x2224
+  __TEXT.__cstring: 0x8838
+  __TEXT.__oslogstring: 0x5049
+  __TEXT.__gcc_except_tab: 0x232c
   __TEXT.__ustring: 0x1c
   __TEXT.__constg_swiftt: 0x844
   __TEXT.__swift5_typeref: 0x4056

   __TEXT.__swift5_capture: 0x10
   __TEXT.__swift5_protos: 0x8
   __TEXT.__swift5_mpenum: 0x118
-  __TEXT.__unwind_info: 0x4108
+  __TEXT.__unwind_info: 0x4170
   __TEXT.__eh_frame: 0x40
-  __TEXT.__objc_classname: 0x2f45
-  __TEXT.__objc_methname: 0x2f073
-  __TEXT.__objc_methtype: 0x6ff2
-  __TEXT.__objc_stubs: 0x1a080
-  __DATA_CONST.__got: 0x1448
-  __DATA_CONST.__const: 0x2a90
-  __DATA_CONST.__objc_classlist: 0x8d0
+  __TEXT.__objc_classname: 0x2f66
+  __TEXT.__objc_methname: 0x2fbe9
+  __TEXT.__objc_methtype: 0x7145
+  __TEXT.__objc_stubs: 0x1a520
+  __DATA_CONST.__got: 0x1490
+  __DATA_CONST.__const: 0x2ad8
+  __DATA_CONST.__objc_classlist: 0x8d8
   __DATA_CONST.__objc_catlist: 0xb0
   __DATA_CONST.__objc_protolist: 0x3b0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8b58
+  __DATA_CONST.__objc_selrefs: 0x8c98
   __DATA_CONST.__objc_protorefs: 0x78
-  __DATA_CONST.__objc_superrefs: 0x708
+  __DATA_CONST.__objc_superrefs: 0x710
   __DATA_CONST.__objc_arraydata: 0x160
-  __AUTH_CONST.__auth_got: 0xf38
+  __AUTH_CONST.__auth_got: 0xf30
   __AUTH_CONST.__auth_ptr: 0x4f8
   __AUTH_CONST.__const: 0x1900
-  __AUTH_CONST.__cfstring: 0x8660
-  __AUTH_CONST.__objc_const: 0x3aa70
+  __AUTH_CONST.__cfstring: 0x88e0
+  __AUTH_CONST.__objc_const: 0x3b558
   __AUTH_CONST.__objc_intobj: 0x5b8
   __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH_CONST.__objc_doubleobj: 0x170
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x3228
+  __AUTH.__objc_data: 0x32c8
   __AUTH.__data: 0x400
-  __DATA.__objc_ivar: 0x1480
+  __DATA.__objc_ivar: 0x14cc
   __DATA.__data: 0x30d0
   __DATA.__bss: 0x1310
   __DATA.__common: 0x30
-  __DATA_DIRTY.__objc_data: 0x2778
+  __DATA_DIRTY.__objc_data: 0x2728
   __DATA_DIRTY.__data: 0x2a0
   __DATA_DIRTY.__bss: 0x400
   __DATA_DIRTY.__common: 0x48

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: BFD09D96-93B1-336B-B0CF-8FC905E5D038
-  Functions: 7089
-  Symbols:   16692
+  UUID: 7034E3AC-B948-3F82-BFD5-B732891E922E
+  Functions: 7137
+  Symbols:   16831
   CStrings:  0
 
Symbols:
+ +[PREditingButtonLegibilityShadowView legibilityColorMatrix]
+ +[PREditingLegibilityView layerClass]
+ +[PREditorContentStylePalette addOrRemoveRainbowStyleIfNeededInStyles:withPreferredMaterialType:role:]
+ +[PRPosterSnapshotContext contextFromSnapshotBundleContextProvider:]
+ +[PRPosterSnapshotContext contextFromSnapshotDescriptor:]
+ -[FBSMutableSceneClientSettings(PRScene) pr_setDeviceMotionMode:]
+ -[FBSSceneClientSettings(PRScene) pr_deviceMotionMode]
+ -[FBSSceneClientSettingsDiff(PRScene) pr_deviceMotionModeDidChange]
+ -[PRComplicationGalleryDetailView performInitialScrollIfNeeded]
+ -[PREditingButton _configureLegibilityShadowView]
+ -[PREditingButton _isGlassStyle]
+ -[PREditingButton colorBurnImageView]
+ -[PREditingButton isLegibilityShadowEnabled]
+ -[PREditingButton legibilityShadowEnabled]
+ -[PREditingButton legibilityShadowView]
+ -[PREditingButton plusDImageView]
+ -[PREditingButton setLegibilityShadowEnabled:]
+ -[PREditingButton setLegibilityShadowView:]
+ -[PREditingButton whiteTintView]
+ -[PREditingButtonLegibilityShadowView .cxx_destruct]
+ -[PREditingButtonLegibilityShadowView configureShadowMaskWithFrame:]
+ -[PREditingButtonLegibilityShadowView init]
+ -[PREditingButtonLegibilityShadowView setShadowMaskLayer:]
+ -[PREditingButtonLegibilityShadowView setVibrantFilter:]
+ -[PREditingButtonLegibilityShadowView shadowMaskLayer]
+ -[PREditingButtonLegibilityShadowView vibrantColorFilter]
+ -[PREditingButtonLegibilityShadowView vibrantFilter]
+ -[PREditingContentStylePickerComponentViewController itemStyleControlWidthConstraint]
+ -[PREditingContentStylePickerComponentViewController setItemStyleControlWidthConstraint:]
+ -[PREditingContentStylePickerComponentViewController viewDidLayoutSubviews]
+ -[PREditingLegibilityView .cxx_destruct]
+ -[PREditingLegibilityView _compactGradientFrameInBounds:]
+ -[PREditingLegibilityView _expandedGradientFrameInBounds:]
+ -[PREditingLegibilityView _requiredGradientMultiplierForBounds:]
+ -[PREditingLegibilityView _updateGradientColors]
+ -[PREditingLegibilityView _updateGradientDirection]
+ -[PREditingLegibilityView _updateGradientHeightMultiplierIfNeededForBounds:]
+ -[PREditingLegibilityView _updateGradientHeightMultiplierIfNeededForBounds:].cold.1
+ -[PREditingLegibilityView direction]
+ -[PREditingLegibilityView gradientColor]
+ -[PREditingLegibilityView gradientHeightMultiplier]
+ -[PREditingLegibilityView gradientLayer]
+ -[PREditingLegibilityView heightFactor]
+ -[PREditingLegibilityView initWithFrame:]
+ -[PREditingLegibilityView layoutSubviews]
+ -[PREditingLegibilityView setDirection:]
+ -[PREditingLegibilityView setGradientColor:]
+ -[PREditingLegibilityView setGradientHeightMultiplier:]
+ -[PREditingLegibilityView setHeightFactor:]
+ -[PREditingLegibilityView setShouldOverscan:]
+ -[PREditingLegibilityView shouldOverscan]
+ -[PREditingPickerCellView borderColor]
+ -[PREditingPickerCellView setBorderColor:]
+ -[PREditorRootViewController setTopLegibilityView:]
+ -[PREditorRootViewController topLegibilityView]
+ -[PRImmutablePosterTitleStyleConfiguration initWithTimeFontConfiguration:preferredTitleAlignment:preferredTitleLayout:titleContentStyle:titleColor:timeNumberingSystem:userConfigured:preferredTimeMaxYPortrait:preferredTimeMaxYLandscape:contentsLuminance:alternateDateEnabled:groupName:adaptiveTimeHeightUserConfigured:version:]
+ -[PRImmutablePosterTitleStyleConfiguration isAdaptiveTimeHeightUserConfigured]
+ -[PRInlineComplicationGalleryItemCell _updateConstraintsForIconVisibility]
+ -[PRMutablePosterTitleStyleConfiguration initWithTimeFontConfiguration:preferredTitleAlignment:preferredTitleLayout:titleContentStyle:titleColor:timeNumberingSystem:userConfigured:preferredTimeMaxYPortrait:preferredTimeMaxYLandscape:contentsLuminance:alternateDateEnabled:groupName:adaptiveTimeHeightUserConfigured:version:]
+ -[PRMutablePosterTitleStyleConfiguration isAdaptiveTimeHeightUserConfigured]
+ -[PRMutablePosterTitleStyleConfiguration setAdaptiveTimeHeightUserConfigured:]
+ -[PRPosterCollectionDiffInspector description]
+ -[PRPosterContentVibrantMaterialStyle init]
+ -[PRPosterPreferencesImpl applyToClientSettings:overridePreferredSalientRect:]
+ -[PRPosterPreferencesImpl deviceMotionMode]
+ -[PRPosterPreferencesImpl maximumAdaptiveTimeHeight]
+ -[PRPosterPreferencesImpl setDeviceMotionMode:]
+ -[PRPosterPreferencesImpl setMaximumAdaptiveTimeHeight:]
+ -[PRPosterSnapshotContext .cxx_destruct]
+ -[PRPosterSnapshotContext accessibilityContrast]
+ -[PRPosterSnapshotContext canvasBounds]
+ -[PRPosterSnapshotContext contentOcclusionRectangles]
+ -[PRPosterSnapshotContext copyWithZone:]
+ -[PRPosterSnapshotContext hash]
+ -[PRPosterSnapshotContext initWithInterfaceOrientation:userInterfaceStyle:accessibilityContrast:canvasBounds:snapshotDefinitionIdentifier:salientContentRectangle:contentOcclusionRectangles:]
+ -[PRPosterSnapshotContext interfaceOrientation]
+ -[PRPosterSnapshotContext isEqual:]
+ -[PRPosterSnapshotContext salientContentRectangle]
+ -[PRPosterSnapshotContext snapshotDefinitionIdentifier]
+ -[PRPosterSnapshotContext userInterfaceStyle]
+ -[PRPosterSnapshotHandle .cxx_destruct]
+ -[PRPosterSnapshotHandle inflightContext]
+ -[PRPosterSnapshotHandle initWithKnownContexts:inflightContext:]
+ -[PRPosterSnapshotHandle knownContexts]
+ -[PRPosterTitleStyleConfiguration initWithTimeFontConfiguration:preferredTitleAlignment:preferredTitleLayout:titleContentStyle:timeNumberingSystem:userConfigured:preferredTimeMaxYPortrait:preferredTimeMaxYLandscape:contentsLuminance:alternateDateEnabled:groupName:adaptiveTimeHeightUserConfigured:version:]
+ -[PRPosterTitleStyleConfiguration initWithTimeFontConfiguration:preferredTitleAlignment:preferredTitleLayout:titleContentStyle:titleColor:timeNumberingSystem:userConfigured:preferredTimeMaxYPortrait:preferredTimeMaxYLandscape:contentsLuminance:alternateDateEnabled:groupName:adaptiveTimeHeightUserConfigured:version:]
+ -[PRRenderer _handleCandidateSnapshotContextsAction:]
+ -[PRRenderingServiceClient _sendAcknowledgment]
+ -[PRRenderingServiceClient _sendAcknowledgment].cold.1
+ -[PRRenderingServiceConnection _updateSendingStateBasedOnAcks]
+ -[PRRenderingServiceConnection acknowledgeMotionEvents]
+ -[PRRenderingServiceConnection acknowledgeMotionEvents].cold.1
+ -[PRRenderingServiceConnection hash]
+ -[PRRenderingServiceConnection isEqual:]
+ -[PRRenderingServiceConnection sendMotionEvent:].cold.1
+ -[PRRenderingServiceSceneComponent deviceMotionEventGenerationDidStop].cold.1
+ -[PRRenderingServiceSceneComponent deviceMotionEventGenerationWillStart].cold.1
+ -[PRRenderingServiceSceneComponent updateMotionWithRotation:].cold.1
+ -[PRRenderingServiceServer acknowledgeMotionEvents]
+ -[UIWindowScene(PRScene) pr_updatePreferences:withTransition:configuredSalientRect:]
+ -[UIWindowScene(PRScene) pr_updatePreferences:withTransition:configuredSalientRect:].cold.1
+ GCC_except_table11
+ GCC_except_table31
+ GCC_except_table40
+ GCC_except_table41
+ GCC_except_table65
+ GCC_except_table78
+ GCC_except_table91
+ OBJC_IVAR_$_PREditingButton._colorBurnImageView
+ OBJC_IVAR_$_PREditingButton._legibilityShadowEnabled
+ OBJC_IVAR_$_PREditingButton._legibilityShadowView
+ OBJC_IVAR_$_PREditingButton._plusDImageView
+ OBJC_IVAR_$_PREditingButton._whiteTintView
+ OBJC_IVAR_$_PREditingButtonLegibilityShadowView._shadowMaskLayer
+ OBJC_IVAR_$_PREditingButtonLegibilityShadowView._vibrantFilter
+ OBJC_IVAR_$_PREditingContentStylePickerComponentViewController._itemStyleControlWidthConstraint
+ OBJC_IVAR_$_PREditingLegibilityView._direction
+ OBJC_IVAR_$_PREditingLegibilityView._gradientColor
+ OBJC_IVAR_$_PREditingLegibilityView._gradientHeightMultiplier
+ OBJC_IVAR_$_PREditingLegibilityView._gradientLayer
+ OBJC_IVAR_$_PREditingLegibilityView._heightFactor
+ OBJC_IVAR_$_PREditingLegibilityView._previouslyConsideredBounds
+ OBJC_IVAR_$_PREditingLegibilityView._shouldOverscan
+ OBJC_IVAR_$_PREditorRootViewController._topLegibilityView
+ OBJC_IVAR_$_PRImmutablePosterTitleStyleConfiguration._adaptiveTimeHeightUserConfigured
+ OBJC_IVAR_$_PRInlineComplicationGalleryItemCell._horizontalStackView
+ OBJC_IVAR_$_PRInlineComplicationGalleryItemCell._stackViewConstraints
+ OBJC_IVAR_$_PRMutablePosterTitleStyleConfiguration._adaptiveTimeHeightUserConfigured
+ OBJC_IVAR_$_PRPosterPreferencesImpl._deviceMotionMode
+ OBJC_IVAR_$_PRPosterPreferencesImpl._maximumAdaptiveTimeHeight
+ OBJC_IVAR_$_PRPosterSnapshotContext._accessibilityContrast
+ OBJC_IVAR_$_PRPosterSnapshotContext._canvasBounds
+ OBJC_IVAR_$_PRPosterSnapshotContext._contentOcclusionRectangles
+ OBJC_IVAR_$_PRPosterSnapshotContext._interfaceOrientation
+ OBJC_IVAR_$_PRPosterSnapshotContext._salientContentRectangle
+ OBJC_IVAR_$_PRPosterSnapshotContext._snapshotDefinitionIdentifier
+ OBJC_IVAR_$_PRPosterSnapshotContext._userInterfaceStyle
+ OBJC_IVAR_$_PRPosterSnapshotHandle._inflightContext
+ OBJC_IVAR_$_PRPosterSnapshotHandle._knownContexts
+ OBJC_IVAR_$_PRRenderingServiceClient._motionEventsReceivedSinceLastAck
+ OBJC_IVAR_$_PRRenderingServiceConnection._lastAckTime
+ OBJC_IVAR_$_PRRenderingServiceConnection._motionEventsSentSinceLastAck
+ OBJC_IVAR_$_PRRenderingServiceConnection._shouldStopSending
+ _OBJC_CLASS_$_PREditingButtonLegibilityShadowView
+ _OBJC_CLASS_$_PREditingLegibilityView
+ _OBJC_CLASS_$_PRPosterSnapshotContext
+ _OBJC_CLASS_$_PRPosterSnapshotHandle
+ _OBJC_CLASS_$_PUISceneSnapshotCandidateSnapshotContextsAction
+ _OBJC_CLASS_$_PUIStyleFontWeightSlider
+ _OBJC_CLASS_$_PUIStylePickerSegmentedControl
+ _OBJC_CLASS_$_UIListSeparatorConfiguration
+ _OBJC_CLASS_$__PUIPosterSnapshotBundleContextProvider
+ _OBJC_METACLASS_$_PREditingButtonLegibilityShadowView
+ _OBJC_METACLASS_$_PREditingLegibilityView
+ _OBJC_METACLASS_$_PRPosterSnapshotContext
+ _OBJC_METACLASS_$_PRPosterSnapshotHandle
+ _PRInlineComplicationGalleryItemExpandedVerticalInset
+ _PRInlineComplicationGalleryItemLeadingInset
+ _PRMPosterTitleStyleConfigurationKeyIsAdaptiveTimeHeightUserConfigured
+ __122-[PREditor _performActionsForUIScene:withUpdatedFBSScene:settingsDiff:fromSettings:transitionContext:lifecycleActionType:]_block_invoke.392
+ __124-[PRRenderer _performActionsForUIScene:withUpdatedFBSScene:settingsDiff:fromSettings:transitionContext:lifecycleActionType:]_block_invoke.110
+ __124-[PRRenderer _performActionsForUIScene:withUpdatedFBSScene:settingsDiff:fromSettings:transitionContext:lifecycleActionType:]_block_invoke.122
+ __124-[PRRenderer _performActionsForUIScene:withUpdatedFBSScene:settingsDiff:fromSettings:transitionContext:lifecycleActionType:]_block_invoke_2.114
+ __124-[PRRenderer _performActionsForUIScene:withUpdatedFBSScene:settingsDiff:fromSettings:transitionContext:lifecycleActionType:]_block_invoke_2.123
+ __37-[PRRenderer _issueSceneInvalidated:]_block_invoke.83
+ __37-[PRRenderer _issueSceneInvalidated:]_block_invoke.83.cold.1
+ __37-[PRRenderer _issueSceneInvalidated:]_block_invoke.83.cold.2
+ __37-[PRRenderer _issueSceneInvalidated:]_block_invoke.92
+ __40-[PRRenderer _updateRenderingExtensions]_block_invoke.205
+ __40-[PRRenderer _updateRenderingExtensions]_block_invoke.206
+ __40-[PRRenderer _updateRenderingExtensions]_block_invoke.211
+ __40-[PRRenderer _updateRenderingExtensions]_block_invoke.212
+ __40-[PRRenderer _updateRenderingExtensions]_block_invoke.213
+ __49-[PRRenderer scene:willConnectToSession:options:]_block_invoke.69
+ __49-[PRRenderer scene:willConnectToSession:options:]_block_invoke.cold.1
+ __51-[PREditingSceneViewController _dismissWithAction:]_block_invoke.183
+ __51-[PREditingSceneViewController _dismissWithAction:]_block_invoke.197
+ __51-[PREditingSceneViewController _dismissWithAction:]_block_invoke_2.194
+ __51-[PREditingSceneViewController _dismissWithAction:]_block_invoke_2.194.cold.1
+ __70-[PRRenderingServiceServer listener:didReceiveConnection:withContext:]_block_invoke.80
+ __71+[FBScene(PRScene) _pr_createPosterSceneWithRole:path:processIdentity:]_block_invoke.434
+ __OBJC_$_CLASS_METHODS_PREditingButtonLegibilityShadowView
+ __OBJC_$_CLASS_METHODS_PREditingLegibilityView
+ __OBJC_$_CLASS_METHODS_PRPosterSnapshotContext
+ __OBJC_$_INSTANCE_METHODS_PREditingButtonLegibilityShadowView
+ __OBJC_$_INSTANCE_METHODS_PREditingLegibilityView
+ __OBJC_$_INSTANCE_METHODS_PRPosterSnapshotContext
+ __OBJC_$_INSTANCE_METHODS_PRPosterSnapshotHandle
+ __OBJC_$_INSTANCE_VARIABLES_PREditingButtonLegibilityShadowView
+ __OBJC_$_INSTANCE_VARIABLES_PREditingLegibilityView
+ __OBJC_$_INSTANCE_VARIABLES_PRPosterSnapshotContext
+ __OBJC_$_INSTANCE_VARIABLES_PRPosterSnapshotHandle
+ __OBJC_$_PROP_LIST_PREditingButtonLegibilityShadowView
+ __OBJC_$_PROP_LIST_PREditingLegibilityView
+ __OBJC_$_PROP_LIST_PREditingPickerCellView
+ __OBJC_$_PROP_LIST_PRPosterSnapshotContext
+ __OBJC_$_PROP_LIST_PRPosterSnapshotHandle
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_PRRenderingServiceClientToServerInterface
+ __OBJC_$_PROTOCOL_METHOD_TYPES_PRRenderingServiceClientToServerInterface
+ __OBJC_CLASS_PROTOCOLS_$_PRPosterSnapshotContext
+ __OBJC_CLASS_RO_$_PREditingButtonLegibilityShadowView
+ __OBJC_CLASS_RO_$_PREditingLegibilityView
+ __OBJC_CLASS_RO_$_PRPosterSnapshotContext
+ __OBJC_CLASS_RO_$_PRPosterSnapshotHandle
+ __OBJC_METACLASS_RO_$_PREditingButtonLegibilityShadowView
+ __OBJC_METACLASS_RO_$_PREditingLegibilityView
+ __OBJC_METACLASS_RO_$_PRPosterSnapshotContext
+ __OBJC_METACLASS_RO_$_PRPosterSnapshotHandle
+ ___102+[PREditorContentStylePalette addOrRemoveRainbowStyleIfNeededInStyles:withPreferredMaterialType:role:]_block_invoke
+ ___46-[PRPosterCollectionDiffInspector description]_block_invoke
+ ___48-[PREditingLegibilityView _updateGradientColors]_block_invoke
+ ___48-[PREditingLegibilityView _updateGradientColors]_block_invoke_2
+ ___51-[PRRenderingServiceServer acknowledgeMotionEvents]_block_invoke
+ ___53-[PRRenderer _handleCandidateSnapshotContextsAction:]_block_invoke
+ ___62-[PREditingContentStylePickerComponentViewController loadView]_block_invoke_2
+ ___62-[PREditingContentStylePickerComponentViewController loadView]_block_invoke_3
+ ___84-[UIWindowScene(PRScene) pr_updatePreferences:withTransition:configuredSalientRect:]_block_invoke
+ ___block_descriptor_32_e39_B32?0"<PRPosterContentStyle>"8Q16^B24l
+ ___block_descriptor_32_e70_v24?0"<PRMutablePosterRenderingPreferences>"8"PRPosterTransition"16l
+ ___block_descriptor_48_e8_32s40s_e36_v32?0"NSURL"8"NSDictionary"16^B24ls32l8s40l8
+ ___block_descriptor_48_e8_32s40s_e56_v16?0"<UIViewControllerTransitionCoordinatorContext>"8ls32l8s40l8
+ ___block_descriptor_96_e8_32s40s48s56s_e69_v24?0"FBSMutableSceneClientSettings"8"FBSSceneTransitionContext"16ls32l8s40l8s48l8s56l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.156
+ __block_literal_global.160
+ __block_literal_global.171
+ __block_literal_global.174
+ __block_literal_global.186
+ __block_literal_global.208
+ __block_literal_global.241
+ __block_literal_global.301
+ __block_literal_global.325
+ __block_literal_global.379
+ __block_literal_global.394
+ __block_literal_global.449
+ __block_literal_global.452
+ __block_literal_global.834
+ __block_literal_global.836
+ _kCAFilterInputColorMatrix
+ _kCAFilterVibrantColorMatrix
+ _objc_msgSend$_configureLegibilityShadowView
+ _objc_msgSend$_isGlassStyle
+ _objc_msgSend$_sendAcknowledgment
+ _objc_msgSend$_setLargeBackground:
+ _objc_msgSend$_setNonLargeBackground:
+ _objc_msgSend$_updateConstraintsForIconVisibility
+ _objc_msgSend$_updateGradientDirection
+ _objc_msgSend$_updateSendingStateBasedOnAcks
+ _objc_msgSend$accessibilityContrast
+ _objc_msgSend$acknowledgeMotionEvents
+ _objc_msgSend$addOrRemoveRainbowStyleIfNeededInStyles:withPreferredMaterialType:role:
+ _objc_msgSend$addedAssocPosters
+ _objc_msgSend$addedPosters
+ _objc_msgSend$appendCGRect:
+ _objc_msgSend$applyToClientSettings:overridePreferredSalientRect:
+ _objc_msgSend$calculatedWidthForAvailableWidth:
+ _objc_msgSend$candidateSnapshotContexts
+ _objc_msgSend$canvasBounds
+ _objc_msgSend$colorWithCGColor:
+ _objc_msgSend$configureShadowMaskWithFrame:
+ _objc_msgSend$contextFromSnapshotBundleContextProvider:
+ _objc_msgSend$contextFromSnapshotDescriptor:
+ _objc_msgSend$currentContext
+ _objc_msgSend$descriptionForRotation:
+ _objc_msgSend$inflightSnapshotDescriptor
+ _objc_msgSend$initWithFrame:actions:
+ _objc_msgSend$initWithInterfaceOrientation:userInterfaceStyle:accessibilityContrast:canvasBounds:snapshotDefinitionIdentifier:salientContentRectangle:contentOcclusionRectangles:
+ _objc_msgSend$initWithKnownContexts:inflightContext:
+ _objc_msgSend$initWithListAppearance:
+ _objc_msgSend$initWithTimeFontConfiguration:preferredTitleAlignment:preferredTitleLayout:titleContentStyle:timeNumberingSystem:userConfigured:preferredTimeMaxYPortrait:preferredTimeMaxYLandscape:contentsLuminance:alternateDateEnabled:groupName:adaptiveTimeHeightUserConfigured:version:
+ _objc_msgSend$initWithTimeFontConfiguration:preferredTitleAlignment:preferredTitleLayout:titleContentStyle:titleColor:timeNumberingSystem:userConfigured:preferredTimeMaxYPortrait:preferredTimeMaxYLandscape:contentsLuminance:alternateDateEnabled:groupName:adaptiveTimeHeightUserConfigured:version:
+ _objc_msgSend$initWithVariant:size:
+ _objc_msgSend$isLegibilityShadowEnabled
+ _objc_msgSend$legibilityColorMatrix
+ _objc_msgSend$listCellConfiguration
+ _objc_msgSend$output
+ _objc_msgSend$pr_setDeviceMotionMode:
+ _objc_msgSend$pr_updatePreferences:withTransition:configuredSalientRect:
+ _objc_msgSend$pui_setAdaptiveTimeHeightUserConfigured:
+ _objc_msgSend$pui_setHomescreenCloseGlassBackground
+ _objc_msgSend$pui_setWantsSuitableSnapshotChecks:
+ _objc_msgSend$removedAssocPosters
+ _objc_msgSend$removedPosters
+ _objc_msgSend$renderer:suitableSnapshotContextForSnapshotHandle:
+ _objc_msgSend$respondWithSuitableURL:
+ _objc_msgSend$sceneDescriptor
+ _objc_msgSend$selectedPostersAreEqual
+ _objc_msgSend$setAdaptiveTimeHeightUserConfigured:
+ _objc_msgSend$setClientMessagingExpectation:
+ _objc_msgSend$setDirection:
+ _objc_msgSend$setLegibilityShadowEnabled:
+ _objc_msgSend$setSeparatorConfiguration:
+ _objc_msgSend$setShadowColor:
+ _objc_msgSend$setSubvariant:
+ _objc_msgSend$setTopLegibilityView:
+ _objc_msgSend$setUserInterfaceStyle:
+ _objc_msgSend$timeIntervalSinceDate:
+ _objc_msgSend$topLegibilityView
+ _objc_msgSend$traitOverrides
+ _objc_msgSend$updatePreferences:
+ _objc_msgSend$updatedAssocPosters
+ _objc_msgSend$updatedPosters
+ _objc_msgSend$valueWithCAColorMatrix:
+ _objc_msgSend$vibrantColorFilter
- +[PREditingBottomLegibilityView layerClass]
- -[FBSMutableSceneSettings(PRRenderingScene) pr_setDevicePitch:]
- -[FBSMutableSceneSettings(PRRenderingScene) pr_setDeviceRoll:]
- -[FBSMutableSceneSettings(PRRenderingScene) pr_setDeviceYaw:]
- -[FBSMutableSceneSettings(PRScene) pr_setDeviceMotionRotation:]
- -[FBSSceneSettings(PRRenderingScene) pr_devicePitch]
- -[FBSSceneSettings(PRRenderingScene) pr_deviceRoll]
- -[FBSSceneSettings(PRRenderingScene) pr_deviceYaw]
- -[FBSSceneSettings(PRScene) pr_deviceMotionRotation]
- -[FBSSceneSettingsDiff(PRRenderingScene) pr_devicePitchDidChange]
- -[FBSSceneSettingsDiff(PRRenderingScene) pr_deviceRollDidChange]
- -[FBSSceneSettingsDiff(PRRenderingScene) pr_deviceYawDidChange]
- -[FBSSceneSettingsDiff(PRScene) pr_deviceMotionRotationDidChange]
- -[PRComplicationGalleryDetailView layoutSubviews]
- -[PREditingBottomLegibilityView .cxx_destruct]
- -[PREditingBottomLegibilityView _compactGradientFrameInBounds:]
- -[PREditingBottomLegibilityView _expandedGradientFrameInBounds:]
- -[PREditingBottomLegibilityView _requiredGradientMultiplierForBounds:]
- -[PREditingBottomLegibilityView _updateGradientColors]
- -[PREditingBottomLegibilityView _updateGradientHeightMultiplierIfNeededForBounds:]
- -[PREditingBottomLegibilityView _updateGradientHeightMultiplierIfNeededForBounds:].cold.1
- -[PREditingBottomLegibilityView gradientColor]
- -[PREditingBottomLegibilityView gradientHeightMultiplier]
- -[PREditingBottomLegibilityView gradientLayer]
- -[PREditingBottomLegibilityView heightFactor]
- -[PREditingBottomLegibilityView initWithFrame:]
- -[PREditingBottomLegibilityView layoutSubviews]
- -[PREditingBottomLegibilityView setGradientColor:]
- -[PREditingBottomLegibilityView setGradientHeightMultiplier:]
- -[PREditingBottomLegibilityView setHeightFactor:]
- -[PREditingBottomLegibilityView setShouldOverscan:]
- -[PREditingBottomLegibilityView shouldOverscan]
- -[PREditingContentStylePickerComponentViewController _itemStyleValueChanged:]
- -[PRFontWeightSlider .cxx_destruct]
- -[PRFontWeightSlider _createCustomThumbView]
- -[PRFontWeightSlider contentBackgroundColor]
- -[PRFontWeightSlider createThumbView]
- -[PRFontWeightSlider dealloc]
- -[PRFontWeightSlider init]
- -[PRFontWeightSlider layoutSubviews]
- -[PRFontWeightSlider setContentBackgroundColor:]
- -[PRFontWeightSlider setThumbBorderLayer:]
- -[PRFontWeightSlider setThumbClippingLayer:]
- -[PRFontWeightSlider setThumbContentLayer:]
- -[PRFontWeightSlider setThumbSoftShadowLayer:]
- -[PRFontWeightSlider setThumbView:]
- -[PRFontWeightSlider setUserInterfaceStyleTraitChangeRegistration:]
- -[PRFontWeightSlider thumbBorderLayer]
- -[PRFontWeightSlider thumbClippingLayer]
- -[PRFontWeightSlider thumbContentLayer]
- -[PRFontWeightSlider thumbRectForBounds:trackRect:value:]
- -[PRFontWeightSlider thumbSoftShadowLayer]
- -[PRFontWeightSlider thumbView]
- -[PRFontWeightSlider trackRectForBounds:]
- -[PRFontWeightSlider userInterfaceStyleTraitChangeRegistration]
- -[PRPosterPreferencesImpl applyToClientSettings:]
- -[PRRenderer scene:willConnectToSession:options:].cold.4
- -[UIWindowScene(PRScene) pr_updatePreferences:withTransition:].cold.1
- -[_PRFontWeightSliderTrackView .cxx_destruct]
- -[_PRFontWeightSliderTrackView drawRect:]
- -[_PRFontWeightSliderTrackView initWithTrackBackgroundColor:]
- -[_PRFontWeightSliderTrackView trackBackgroundColor]
- GCC_except_table30
- GCC_except_table308
- GCC_except_table311
- GCC_except_table314
- GCC_except_table338
- GCC_except_table362
- GCC_except_table39
- GCC_except_table53
- GCC_except_table59
- GCC_except_table60
- GCC_except_table63
- GCC_except_table75
- GCC_except_table88
- OBJC_IVAR_$_PREditingBottomLegibilityView._gradientColor
- OBJC_IVAR_$_PREditingBottomLegibilityView._gradientHeightMultiplier
- OBJC_IVAR_$_PREditingBottomLegibilityView._gradientLayer
- OBJC_IVAR_$_PREditingBottomLegibilityView._heightFactor
- OBJC_IVAR_$_PREditingBottomLegibilityView._previouslyConsideredBounds
- OBJC_IVAR_$_PREditingBottomLegibilityView._shouldOverscan
- OBJC_IVAR_$_PRFontWeightSlider._contentBackgroundColor
- OBJC_IVAR_$_PRFontWeightSlider._thumbBorderLayer
- OBJC_IVAR_$_PRFontWeightSlider._thumbClippingLayer
- OBJC_IVAR_$_PRFontWeightSlider._thumbContentLayer
- OBJC_IVAR_$_PRFontWeightSlider._thumbSoftShadowLayer
- OBJC_IVAR_$_PRFontWeightSlider._thumbView
- OBJC_IVAR_$_PRFontWeightSlider._trackView
- OBJC_IVAR_$_PRFontWeightSlider._userInterfaceStyleTraitChangeRegistration
- OBJC_IVAR_$_PRInlineComplicationGalleryItemCell._leadingConstraint
- OBJC_IVAR_$__PRFontWeightSliderTrackView._trackBackgroundColor
- _CGRectGetMidY
- _OBJC_CLASS_$_PREditingBottomLegibilityView
- _OBJC_CLASS_$_PRFontWeightSlider
- _OBJC_CLASS_$__PRFontWeightSliderTrackView
- _OBJC_METACLASS_$_PREditingBottomLegibilityView
- _OBJC_METACLASS_$_PRFontWeightSlider
- _OBJC_METACLASS_$_UISlider
- _OBJC_METACLASS_$__PRFontWeightSliderTrackView
- _PRInlineComplicationGalleryItemExpandedHorizontalInset
- __122-[PREditor _performActionsForUIScene:withUpdatedFBSScene:settingsDiff:fromSettings:transitionContext:lifecycleActionType:]_block_invoke.384
- __124-[PRRenderer _performActionsForUIScene:withUpdatedFBSScene:settingsDiff:fromSettings:transitionContext:lifecycleActionType:]_block_invoke.109
- __124-[PRRenderer _performActionsForUIScene:withUpdatedFBSScene:settingsDiff:fromSettings:transitionContext:lifecycleActionType:]_block_invoke.117
- __124-[PRRenderer _performActionsForUIScene:withUpdatedFBSScene:settingsDiff:fromSettings:transitionContext:lifecycleActionType:]_block_invoke_2.118
- __37-[PRRenderer _issueSceneInvalidated:]_block_invoke.82
- __37-[PRRenderer _issueSceneInvalidated:]_block_invoke.82.cold.1
- __37-[PRRenderer _issueSceneInvalidated:]_block_invoke.82.cold.2
- __37-[PRRenderer _issueSceneInvalidated:]_block_invoke.89
- __40-[PRRenderer _updateRenderingExtensions]_block_invoke.185
- __40-[PRRenderer _updateRenderingExtensions]_block_invoke.186
- __40-[PRRenderer _updateRenderingExtensions]_block_invoke.190
- __40-[PRRenderer _updateRenderingExtensions]_block_invoke.191
- __40-[PRRenderer _updateRenderingExtensions]_block_invoke.192
- __51-[PREditingSceneViewController _dismissWithAction:]_block_invoke.179
- __51-[PREditingSceneViewController _dismissWithAction:]_block_invoke.193
- __51-[PREditingSceneViewController _dismissWithAction:]_block_invoke_2.190
- __51-[PREditingSceneViewController _dismissWithAction:]_block_invoke_2.190.cold.1
- __70-[PRRenderingServiceServer listener:didReceiveConnection:withContext:]_block_invoke.64
- __71+[FBScene(PRScene) _pr_createPosterSceneWithRole:path:processIdentity:]_block_invoke.437
- __OBJC_$_CLASS_METHODS_PREditingBottomLegibilityView
- __OBJC_$_INSTANCE_METHODS_PREditingBottomLegibilityView
- __OBJC_$_INSTANCE_METHODS_PRFontWeightSlider
- __OBJC_$_INSTANCE_METHODS__PRFontWeightSliderTrackView
- __OBJC_$_INSTANCE_VARIABLES_PREditingBottomLegibilityView
- __OBJC_$_INSTANCE_VARIABLES_PRFontWeightSlider
- __OBJC_$_INSTANCE_VARIABLES__PRFontWeightSliderTrackView
- __OBJC_$_PROP_LIST_PREditingBottomLegibilityView
- __OBJC_$_PROP_LIST_PRFontWeightSlider
- __OBJC_$_PROP_LIST__PRFontWeightSliderTrackView
- __OBJC_CLASS_RO_$_PREditingBottomLegibilityView
- __OBJC_CLASS_RO_$_PRFontWeightSlider
- __OBJC_CLASS_RO_$__PRFontWeightSliderTrackView
- __OBJC_METACLASS_RO_$_PREditingBottomLegibilityView
- __OBJC_METACLASS_RO_$_PRFontWeightSlider
- __OBJC_METACLASS_RO_$__PRFontWeightSliderTrackView
- ___26-[PRFontWeightSlider init]_block_invoke
- ___26-[PRFontWeightSlider init]_block_invoke_2
- ___54-[PREditingBottomLegibilityView _updateGradientColors]_block_invoke
- ___54-[PREditingBottomLegibilityView _updateGradientColors]_block_invoke_2
- ___62-[UIWindowScene(PRScene) pr_updatePreferences:withTransition:]_block_invoke
- ___block_descriptor_32_e36_"UIColor"16?0"UITraitCollection"8l
- ___block_descriptor_40_e8_32w_e52_v24?0"<UITraitEnvironment>"8"UITraitCollection"16lw32l8
- ___block_descriptor_56_e8_32s40s48s_e69_v24?0"FBSMutableSceneClientSettings"8"FBSSceneTransitionContext"16ls32l8s40l8s48l8
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.1038
- __block_literal_global.1111
- __block_literal_global.121
- __block_literal_global.1660
- __block_literal_global.1662
- __block_literal_global.172
- __block_literal_global.182
- __block_literal_global.204
- __block_literal_global.237
- __block_literal_global.297
- __block_literal_global.321
- __block_literal_global.386
- __block_literal_global.390
- __block_literal_global.456
- __block_literal_global.459
- __block_literal_global.68
- _objc_msgSend$_createCustomThumbView
- _objc_msgSend$addArcWithCenter:radius:startAngle:endAngle:clockwise:
- _objc_msgSend$addLineToPoint:
- _objc_msgSend$applyToClientSettings:
- _objc_msgSend$contentBackgroundColor
- _objc_msgSend$fill
- _objc_msgSend$initWithDynamicProvider:
- _objc_msgSend$initWithItems:
- _objc_msgSend$initWithTrackBackgroundColor:
- _objc_msgSend$listGroupedCellConfiguration
- _objc_msgSend$moveToPoint:
- _objc_msgSend$pr_deviceMotionRotation
- _objc_msgSend$pr_devicePitch
- _objc_msgSend$pr_deviceRoll
- _objc_msgSend$pr_deviceYaw
- _objc_msgSend$pr_setDevicePitch:
- _objc_msgSend$pr_setDeviceRoll:
- _objc_msgSend$pr_setDeviceYaw:
- _objc_msgSend$resolvedColorWithTraitCollection:
- _objc_msgSend$setMaximumTrackTintColor:
- _objc_msgSend$setMinimumTrackTintColor:
- _objc_msgSend$setPreferredCornerRadius:
- _objc_msgSend$systemGray4Color
- _objc_msgSend$thumbContentLayer
- _objc_msgSend$trackBackgroundColor
- _objc_msgSend$trackRectForBounds:
- _objc_msgSend$unregisterForTraitChanges:

```
