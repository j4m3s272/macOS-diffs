## ChronoUIServices

> `/System/iOSSupport/System/Library/PrivateFrameworks/ChronoUIServices.framework/Versions/A/ChronoUIServices`

```diff

-664.0.0.0.0
-  __TEXT.__text: 0x128858
-  __TEXT.__auth_stubs: 0x3230
-  __TEXT.__objc_methlist: 0x2f2c
-  __TEXT.__const: 0x509a
-  __TEXT.__gcc_except_tab: 0x395c
-  __TEXT.__cstring: 0x44ee
-  __TEXT.__oslogstring: 0x2505
-  __TEXT.__constg_swiftt: 0x2a1c
-  __TEXT.__swift5_typeref: 0x3408
+664.1.24.0.0
+  __TEXT.__text: 0x1321b0
+  __TEXT.__auth_stubs: 0x3290
+  __TEXT.__objc_methlist: 0x301c
+  __TEXT.__const: 0x5aea
+  __TEXT.__gcc_except_tab: 0x3bd4
+  __TEXT.__cstring: 0x47af
+  __TEXT.__oslogstring: 0x2945
+  __TEXT.__constg_swiftt: 0x2a60
+  __TEXT.__swift5_typeref: 0x3430
   __TEXT.__swift5_builtin: 0x118
-  __TEXT.__swift5_reflstr: 0x1289
-  __TEXT.__swift5_fieldmd: 0x1424
+  __TEXT.__swift5_reflstr: 0x1309
+  __TEXT.__swift5_fieldmd: 0x1454
   __TEXT.__swift5_assocty: 0x360
   __TEXT.__swift5_proto: 0x254
   __TEXT.__swift5_types: 0x1c0

   __TEXT.__swift_as_entry: 0x88
   __TEXT.__swift_as_ret: 0x84
   __TEXT.__swift5_mpenum: 0x14
-  __TEXT.__unwind_info: 0x2da8
-  __TEXT.__eh_frame: 0xf48
-  __TEXT.__objc_classname: 0x805
-  __TEXT.__objc_methname: 0x6a5f
-  __TEXT.__objc_methtype: 0xe95
-  __TEXT.__objc_stubs: 0x4240
-  __DATA_CONST.__got: 0xbc8
-  __DATA_CONST.__const: 0xb28
-  __DATA_CONST.__objc_classlist: 0x248
-  __DATA_CONST.__objc_catlist: 0x8
+  __TEXT.__unwind_info: 0x2ea0
+  __TEXT.__eh_frame: 0xf98
+  __TEXT.__objc_classname: 0x827
+  __TEXT.__objc_methname: 0x6dbb
+  __TEXT.__objc_methtype: 0xeb4
+  __TEXT.__objc_stubs: 0x4400
+  __DATA_CONST.__got: 0xbf0
+  __DATA_CONST.__const: 0xb70
+  __DATA_CONST.__objc_classlist: 0x250
+  __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1b18
+  __DATA_CONST.__objc_selrefs: 0x1bb8
   __DATA_CONST.__objc_protorefs: 0x28
-  __DATA_CONST.__objc_superrefs: 0x118
+  __DATA_CONST.__objc_superrefs: 0x120
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x1928
-  __AUTH_CONST.__auth_ptr: 0x968
-  __AUTH_CONST.__const: 0x7510
-  __AUTH_CONST.__cfstring: 0x16a0
-  __AUTH_CONST.__objc_const: 0x9110
+  __AUTH_CONST.__auth_got: 0x1958
+  __AUTH_CONST.__auth_ptr: 0x978
+  __AUTH_CONST.__const: 0x7490
+  __AUTH_CONST.__cfstring: 0x1940
+  __AUTH_CONST.__objc_const: 0x9360
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH.__objc_data: 0xad8
-  __AUTH.__data: 0xad8
-  __DATA.__objc_ivar: 0x28c
-  __DATA.__data: 0x1328
-  __DATA.__bss: 0x2550
+  __AUTH.__data: 0xb60
+  __DATA.__objc_ivar: 0x2b0
+  __DATA.__data: 0x1928
+  __DATA.__bss: 0x22e0
   __DATA.__common: 0x578
-  __DATA_DIRTY.__objc_data: 0xcd8
-  __DATA_DIRTY.__data: 0x34a0
-  __DATA_DIRTY.__bss: 0x2120
+  __DATA_DIRTY.__objc_data: 0xd30
+  __DATA_DIRTY.__data: 0x2f38
+  __DATA_DIRTY.__bss: 0x23a0
   __DATA_DIRTY.__common: 0x120
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 8135BFF1-31FF-368D-BD61-05064AD77491
-  Functions: 5662
-  Symbols:   3774
+  UUID: 35655B30-B7FE-3AFB-8E11-975E622C5EDC
+  Functions: 5740
+  Symbols:   3840
   CStrings:  0
 
Symbols:
+ -[CHSDynamicColor(UIKit) resolvedColorFromTraitCollection:]
+ -[CHUISMutableWidgetSceneClientSettings entryContentID]
+ -[CHUISMutableWidgetSceneClientSettings setEntryContentID:]
+ -[CHUISSnapshotTakenAction init]
+ -[CHUISWidgetHostViewController _doesPersistentSnapshotHaveContent]
+ -[CHUISWidgetHostViewController _effectiveBackgroundColorScheme]
+ -[CHUISWidgetHostViewController _effectiveContentColorScheme]
+ -[CHUISWidgetHostViewController _ensureAndEvaluateSnapshotView:]
+ -[CHUISWidgetHostViewController _flushBatchUpdatesIfNecessaryForReason:]
+ -[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:reason:]
+ -[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:reason:]
+ -[CHUISWidgetHostViewController _invalidateTransitionFromSnapshotToLiveContentDeadlineTimerWithReason:]
+ -[CHUISWidgetHostViewController _invalidateTransitionFromSnapshotToLiveContentDeadlineTimerWithReason:].cold.1
+ -[CHUISWidgetHostViewController _isClockWidget]
+ -[CHUISWidgetHostViewController _isContentEffectivelyTransparent]
+ -[CHUISWidgetHostViewController _isPersistedSnapshotVisible]
+ -[CHUISWidgetHostViewController _isShowingAnySnapshot]
+ -[CHUISWidgetHostViewController _setupTransitionFromSnapshotToLiveContentDeadlineTimerIfNecessary]
+ -[CHUISWidgetHostViewController _setupTransitionFromSnapshotToLiveContentDeadlineTimerIfNecessary].cold.1
+ -[CHUISWidgetHostViewController _snapshotDidChange]
+ -[CHUISWidgetHostViewController _snapshotDidChange].cold.1
+ -[CHUISWidgetHostViewController _snapshotViewIgnoringEffects:]
+ -[CHUISWidgetHostViewController _snapshotViewIgnoringEffects:].cold.1
+ -[CHUISWidgetHostViewController _transitionFromSnapshotToLiveContentIfNecessary]
+ -[CHUISWidgetHostViewController _updatePersistedSnapshotContent:]
+ -[CHUISWidgetHostViewController _updatePersistedSnapshotContent:].cold.1
+ -[CHUISWidgetHostViewController performBatchUpdate:]
+ -[CHUISWidgetHostViewController rawSnapshotView]
+ -[CHUISWidgetSceneClientSettings entryContentID]
+ GCC_except_table101
+ GCC_except_table103
+ GCC_except_table109
+ GCC_except_table112
+ GCC_except_table114
+ GCC_except_table118
+ GCC_except_table121
+ GCC_except_table126
+ GCC_except_table128
+ GCC_except_table129
+ GCC_except_table131
+ GCC_except_table132
+ GCC_except_table138
+ GCC_except_table153
+ GCC_except_table156
+ GCC_except_table160
+ GCC_except_table164
+ GCC_except_table165
+ GCC_except_table167
+ GCC_except_table168
+ GCC_except_table169
+ GCC_except_table172
+ GCC_except_table177
+ GCC_except_table183
+ GCC_except_table185
+ GCC_except_table193
+ GCC_except_table198
+ GCC_except_table199
+ GCC_except_table200
+ GCC_except_table203
+ GCC_except_table211
+ GCC_except_table223
+ GCC_except_table227
+ GCC_except_table228
+ GCC_except_table230
+ GCC_except_table231
+ GCC_except_table232
+ GCC_except_table238
+ GCC_except_table247
+ GCC_except_table248
+ GCC_except_table249
+ GCC_except_table250
+ GCC_except_table254
+ GCC_except_table255
+ GCC_except_table256
+ GCC_except_table257
+ GCC_except_table258
+ GCC_except_table259
+ GCC_except_table260
+ GCC_except_table266
+ GCC_except_table294
+ GCC_except_table295
+ GCC_except_table296
+ GCC_except_table297
+ GCC_except_table302
+ GCC_except_table303
+ GCC_except_table304
+ GCC_except_table305
+ GCC_except_table307
+ GCC_except_table314
+ GCC_except_table315
+ GCC_except_table316
+ GCC_except_table99
+ OBJC_IVAR_$_CHUISWidgetHostViewController._animatingSnapshotDismissal
+ OBJC_IVAR_$_CHUISWidgetHostViewController._batchUpdateCount
+ OBJC_IVAR_$_CHUISWidgetHostViewController._effectiveBackgroundColorScheme
+ OBJC_IVAR_$_CHUISWidgetHostViewController._effectiveContentColorScheme
+ OBJC_IVAR_$_CHUISWidgetHostViewController._pendingSnapshotInProgress
+ OBJC_IVAR_$_CHUISWidgetHostViewController._pendingUpdateBlocks
+ OBJC_IVAR_$_CHUISWidgetHostViewController._previousEffectivePresentationMode
+ OBJC_IVAR_$_CHUISWidgetHostViewController._sceneView
+ OBJC_IVAR_$_CHUISWidgetHostViewController._snapshotContentID
+ OBJC_IVAR_$_CHUISWidgetHostViewController._transitionFromSnapshotToLiveDeadlineTimer
+ _OBJC_CLASS_$_CHSDynamicColor
+ _OBJC_CLASS_$_CHUISSnapshotTakenAction
+ _OBJC_METACLASS_$_CHUISSnapshotTakenAction
+ __110-[CHUISWidgetHostViewController _setEffectivePresentationMode:reason:forceExistingRebuild:allowCreatingScene:]_block_invoke.404
+ __58-[CHUISWidgetHostViewController _updateSceneToForeground:]_block_invoke.421
+ __58-[CHUISWidgetHostViewController _updateSceneToForeground:]_block_invoke_2.428
+ __58-[CHUISWidgetHostViewController _updateSceneToForeground:]_block_invoke_3.429
+ __69-[CHUISWidgetHostViewController ensureContentWithTimeout:completion:]_block_invoke.222
+ __69-[CHUISWidgetHostViewController ensureContentWithTimeout:completion:]_block_invoke.231
+ __89-[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:reason:]_block_invoke.349
+ __OBJC_$_CATEGORY_CHSDynamicColor_$_UIKit
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_CHSDynamicColor_$_UIKit
+ __OBJC_$_INSTANCE_METHODS_CHUISSnapshotTakenAction
+ __OBJC_CLASS_RO_$_CHUISSnapshotTakenAction
+ __OBJC_METACLASS_RO_$_CHUISSnapshotTakenAction
+ ___72-[CHUISWidgetHostViewController _flushBatchUpdatesIfNecessaryForReason:]_block_invoke
+ ___89-[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:reason:]_block_invoke
+ ___89-[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:reason:]_block_invoke_2
+ ___98-[CHUISWidgetHostViewController _setupTransitionFromSnapshotToLiveContentDeadlineTimerIfNecessary]_block_invoke
+ ___block_descriptor_40_ea8_32s_e70_"UIApplicationSceneTransitionContext"16?0"FBSMutableSceneSettings"8ls32l8
+ ___block_descriptor_48_ea8_32s40w_e31_v16?0"BSContinuousMachTimer"8lw40l8s32l8
+ ___block_descriptor_57_ea8_32s40s_e5_v8?0ls32l8s40l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.1007
+ __block_literal_global.1079
+ __block_literal_global.1084
+ __block_literal_global.1086
+ __block_literal_global.258
+ __block_literal_global.261
+ __block_literal_global.379
+ __block_literal_global.436
+ _objc_msgSend$CGColor
+ _objc_msgSend$_ensureAndEvaluateSnapshotView:
+ _objc_msgSend$_flushBatchUpdatesIfNecessaryForReason:
+ _objc_msgSend$_hideSnapshotViewsAnimated:forceCompleteTeardown:reason:
+ _objc_msgSend$_hideSnapshotViewsAnimated:reason:
+ _objc_msgSend$_invalidateTransitionFromSnapshotToLiveContentDeadlineTimerWithReason:
+ _objc_msgSend$_isClockWidget
+ _objc_msgSend$_isContentEffectivelyTransparent
+ _objc_msgSend$_isPersistedSnapshotVisible
+ _objc_msgSend$_setupTransitionFromSnapshotToLiveContentDeadlineTimerIfNecessary
+ _objc_msgSend$_snapshotDidChange
+ _objc_msgSend$_snapshotViewIgnoringEffects:
+ _objc_msgSend$_transitionFromSnapshotToLiveContentIfNecessary
+ _objc_msgSend$_updatePersistedSnapshotContent:
+ _objc_msgSend$colorWithCGColor:
+ _objc_msgSend$contentIdentifier
+ _objc_msgSend$displayGamut
+ _objc_msgSend$entryContentID
+ _objc_msgSend$initWithLayerType:tintParameters:preferredColorScheme:cornerRadius:frame:
+ _objc_msgSend$performWithoutAnimation:
+ _objc_msgSend$resolvedColorForColorScheme:displayGamut:
+ _objc_msgSend$setPreferredColorScheme:
+ _objc_release_x10
+ _objc_retain_x4
+ _symbolic _____Sg_ABt 7SwiftUI11ColorSchemeO
+ _symbolic _____y_____G 7SwiftUI11EnvironmentV AA11ColorSchemeO
+ _symbolic _____y______G 7SwiftUI11EnvironmentV7ContentO AA11ColorSchemeO
+ get_witness_table 7SwiftUI19_ConditionalContentVyAA08ModifiedD0VyAA16RoundedRectangleVAA24_ForegroundStyleModifierVyAA8MaterialVGGAMGAA4ViewHPAmaOHPAgaOHPyHC_AlA0lJ0HPyHCHC_AmaOHPAgaOHPyHC_AlaPHPyHCHCHC.27
+ get_witness_table 7SwiftUI4ViewRzlAA19_ConditionalContentVyAA08ModifiedE0VyxAA16_OverlayModifierVyAFy16ChronoUIServices014SolariumEffectC0VAA017_AllowsHitTestingH0VGGGxGAaBHPApaBHPxAaBHD1__AoA0cH0HPyHCHC_xAaBHD1_HC.30
+ get_witness_table 7SwiftUI4ViewRzlAA19_ConditionalContentVyAA08ModifiedE0VyxAA19_BackgroundModifierVy16ChronoUIServices014SolariumEffectC0VGGxGAaBHPAmaBHPxAaBHD1__AlA0cH0HPyHCHC_xAaBHD1_HC.29
+ get_witness_table 7SwiftUI4ViewRzlAA19_ConditionalContentVyAA08ModifiedE0VyxAA21_BackdropGroupEffect2VGxGAaBHPAiaBHPxAaBHD1__AhA0C8ModifierHPyHCHC_xAaBHD1_HC.28
+ get_witness_table qd0__7SwiftUI4ViewHD3_AaBPAAE8onChange2of7initial_Qrqd___Sbyqd___qd__tctSQRd__lFQOyAA5GroupVyAA19_ConditionalContentVyAA08ModifiedJ0VyALyAJyALyALyAJyALyAA16RoundedRectangleVAA24_ForegroundStyleModifierVyAA8MaterialVGGATGAA022_EnvironmentKeyWritingP0VyAA11ColorSchemeOGGAA09_BackdropH7Effect2VGA_GAA12_FrameLayoutVGAA010_FixedSizeZ0VGA3_GG_SbSgQo_HO.26
- -[CHUISWidgetHostViewController _effectiveColorScheme]
- -[CHUISWidgetHostViewController _ensureAndEvaluateSnapshotView]
- -[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:]
- -[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:]
- -[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:].cold.1
- -[CHUISWidgetHostViewController _isPersistedSnapshotContentVisible]
- -[CHUISWidgetHostViewController _snapshotViewIgnoringVibrancyEffect:]
- -[CHUISWidgetHostViewController _snapshotViewIgnoringVibrancyEffect:].cold.1
- -[CHUISWidgetHostViewController _updatePersistedSnapshotContent]
- -[CHUISWidgetHostViewController _updatePersistedSnapshotContent].cold.1
- -[CHUISWidgetHostViewController _updatePersistedSnapshotContent].cold.2
- -[CHUISWidgetHostViewController _updatePersistedSnapshotContent].cold.3
- GCC_except_table100
- GCC_except_table102
- GCC_except_table106
- GCC_except_table111
- GCC_except_table113
- GCC_except_table117
- GCC_except_table119
- GCC_except_table124
- GCC_except_table133
- GCC_except_table147
- GCC_except_table148
- GCC_except_table149
- GCC_except_table150
- GCC_except_table151
- GCC_except_table158
- GCC_except_table159
- GCC_except_table162
- GCC_except_table166
- GCC_except_table170
- GCC_except_table171
- GCC_except_table174
- GCC_except_table181
- GCC_except_table186
- GCC_except_table187
- GCC_except_table188
- GCC_except_table189
- GCC_except_table190
- GCC_except_table202
- GCC_except_table210
- GCC_except_table213
- GCC_except_table214
- GCC_except_table217
- GCC_except_table225
- GCC_except_table233
- GCC_except_table234
- GCC_except_table235
- GCC_except_table240
- GCC_except_table241
- GCC_except_table242
- GCC_except_table244
- GCC_except_table245
- GCC_except_table251
- GCC_except_table279
- GCC_except_table280
- GCC_except_table281
- GCC_except_table282
- GCC_except_table285
- GCC_except_table287
- GCC_except_table288
- GCC_except_table289
- GCC_except_table290
- GCC_except_table292
- GCC_except_table299
- GCC_except_table301
- GCC_except_table97
- OBJC_IVAR_$_CHUISWidgetHostViewController._effectiveColorScheme
- _OUTLINED_FUNCTION_9
- __58-[CHUISWidgetHostViewController _updateSceneToForeground:]_block_invoke.361
- __58-[CHUISWidgetHostViewController _updateSceneToForeground:]_block_invoke_2.368
- __58-[CHUISWidgetHostViewController _updateSceneToForeground:]_block_invoke_3.369
- __69-[CHUISWidgetHostViewController ensureContentWithTimeout:completion:]_block_invoke.201
- __69-[CHUISWidgetHostViewController ensureContentWithTimeout:completion:]_block_invoke.210
- __82-[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:]_block_invoke.306
- __82-[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:]_block_invoke.cold.1
- ___82-[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:]_block_invoke
- ___82-[CHUISWidgetHostViewController _hideSnapshotViewsAnimated:forceCompleteTeardown:]_block_invoke_2
- ___block_descriptor_33_e73_v24?0"FBSMutableSceneSettings"8"UIApplicationSceneTransitionContext"16l
- ___block_descriptor_49_ea8_32s_e5_v8?0ls32l8
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.1000
- __block_literal_global.1002
- __block_literal_global.236
- __block_literal_global.239
- __block_literal_global.333
- __block_literal_global.376
- __block_literal_global.923
- __block_literal_global.995
- _objc_msgSend$_ensureAndEvaluateSnapshotView
- _objc_msgSend$_hideSnapshotViewsAnimated:
- _objc_msgSend$_hideSnapshotViewsAnimated:forceCompleteTeardown:
- _objc_msgSend$_isPersistedSnapshotContentVisible
- _objc_msgSend$_snapshotViewIgnoringVibrancyEffect:
- _objc_msgSend$_updatePersistedSnapshotContent
- _objc_msgSend$initWithLayerType:tintParameters:cornerRadius:frame:
- _objc_msgSend$performUpdate:
- _type_layout_string 16ChronoUIServices18SolariumEffectViewV
- get_witness_table 7SwiftUI19_ConditionalContentVyAA08ModifiedD0VyAA16RoundedRectangleVAA24_ForegroundStyleModifierVyAA8MaterialVGGAMGAA4ViewHPAmaOHPAgaOHPyHC_AlA0lJ0HPyHCHC_AmaOHPAgaOHPyHC_AlaPHPyHCHCHC.18
- get_witness_table 7SwiftUI4ViewRzlAA19_ConditionalContentVyAA08ModifiedE0VyxAA16_OverlayModifierVyAFy16ChronoUIServices014SolariumEffectC0VAA017_AllowsHitTestingH0VGGGxGAaBHPApaBHPxAaBHD1__AoA0cH0HPyHCHC_xAaBHD1_HC.21
- get_witness_table 7SwiftUI4ViewRzlAA19_ConditionalContentVyAA08ModifiedE0VyxAA19_BackgroundModifierVy16ChronoUIServices014SolariumEffectC0VGGxGAaBHPAmaBHPxAaBHD1__AlA0cH0HPyHCHC_xAaBHD1_HC.20
- get_witness_table 7SwiftUI4ViewRzlAA19_ConditionalContentVyAA08ModifiedE0VyxAA21_BackdropGroupEffect2VGxGAaBHPAiaBHPxAaBHD1__AhA0C8ModifierHPyHCHC_xAaBHD1_HC.19
- get_witness_table qd0__7SwiftUI4ViewHD3_AaBPAAE8onChange2of7initial_Qrqd___Sbyqd___qd__tctSQRd__lFQOyAA5GroupVyAA19_ConditionalContentVyAA08ModifiedJ0VyALyAJyALyALyAJyALyAA16RoundedRectangleVAA24_ForegroundStyleModifierVyAA8MaterialVGGATGAA022_EnvironmentKeyWritingP0VyAA11ColorSchemeOGGAA09_BackdropH7Effect2VGA_GAA12_FrameLayoutVGAA010_FixedSizeZ0VGA3_GG_SbSgQo_HO.17

```
