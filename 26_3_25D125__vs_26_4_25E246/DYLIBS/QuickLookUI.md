## QuickLookUI

> `/System/Library/Frameworks/QuickLookUI.framework/Versions/A/QuickLookUI`

```diff

-1018.3.2.0.0
-  __TEXT.__text: 0xd0330
-  __TEXT.__auth_stubs: 0x2560
-  __TEXT.__objc_methlist: 0x105d8
-  __TEXT.__gcc_except_tab: 0x1278
-  __TEXT.__const: 0x6f4
-  __TEXT.__cstring: 0x763b
+1018.5.5.0.0
+  __TEXT.__text: 0xcf588
+  __TEXT.__auth_stubs: 0x2530
+  __TEXT.__objc_methlist: 0x10590
+  __TEXT.__gcc_except_tab: 0x11f4
+  __TEXT.__const: 0x6d4
+  __TEXT.__cstring: 0x7576
   __TEXT.__oslogstring: 0x3870
   __TEXT.__ustring: 0x26
   __TEXT.__constg_swiftt: 0xa4

   __TEXT.__swift5_capture: 0x20
   __TEXT.__swift5_types: 0x8
   __TEXT.__dof_QLSeamles: 0x8e7
-  __TEXT.__unwind_info: 0x3b38
-  __TEXT.__objc_classname: 0x1c4f
-  __TEXT.__objc_methname: 0x1ee88
-  __TEXT.__objc_methtype: 0x5cd7
-  __TEXT.__objc_stubs: 0x193e0
+  __TEXT.__unwind_info: 0x3b58
+  __TEXT.__objc_classname: 0x1c7b
+  __TEXT.__objc_methname: 0x1efcf
+  __TEXT.__objc_methtype: 0x5d12
+  __TEXT.__objc_stubs: 0x19500
   __DATA_CONST.__got: 0xf98
-  __DATA_CONST.__const: 0x558
-  __DATA_CONST.__objc_classlist: 0x690
+  __DATA_CONST.__const: 0x560
+  __DATA_CONST.__objc_classlist: 0x670
   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0x208
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x81d8
+  __DATA_CONST.__objc_selrefs: 0x8200
   __DATA_CONST.__objc_protorefs: 0x70
-  __DATA_CONST.__objc_superrefs: 0x4c0
+  __DATA_CONST.__objc_superrefs: 0x4a8
   __DATA_CONST.__objc_arraydata: 0x38
-  __AUTH_CONST.__auth_got: 0x12c8
+  __AUTH_CONST.__auth_got: 0x12b0
   __AUTH_CONST.__auth_ptr: 0x68
   __AUTH_CONST.__const: 0x20c8
-  __AUTH_CONST.__cfstring: 0x7ae0
-  __AUTH_CONST.__objc_const: 0x16f38
+  __AUTH_CONST.__cfstring: 0x7b40
+  __AUTH_CONST.__objc_const: 0x16d98
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x150
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x3b80
+  __AUTH.__objc_data: 0x3a40
   __AUTH.__data: 0x98
-  __DATA.__objc_ivar: 0xf4c
+  __DATA.__objc_ivar: 0xf54
   __DATA.__data: 0x19a0
   __DATA.__bss: 0x411
   __DATA.__common: 0x39

   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 5E543261-FB15-3E25-B9CA-12009AD95377
-  Functions: 5684
-  Symbols:   13378
+  UUID: 07F07017-72E5-3E64-9A2B-8B726A95947F
+  Functions: 5701
+  Symbols:   13418
   CStrings:  0
 
Symbols:
+ +[QLPreviewView keyPathsForValuesAffectingShowCustomOverlay]
+ -[CALayer(QLUtilities) ql_findFirstBackdropLayer]
+ -[QLDisplayBundle setShowCustomOverlay:]
+ -[QLDisplayBundle showCustomOverlay]
+ -[QLFullscreenHUDWindow .cxx_destruct]
+ -[QLFullscreenHUDWindow _qlControllerCandidateForPreviewPanel:]
+ -[QLFullscreenHUDWindow _qlIgnoreWindowForPreviewPanel:]
+ -[QLFullscreenHUDWindow accessibilityIsIgnored]
+ -[QLFullscreenHUDWindow accessibilityParentAttribute]
+ -[QLFullscreenHUDWindow animationResizeTime:]
+ -[QLFullscreenHUDWindow backingScaleFactor]
+ -[QLFullscreenHUDWindow fullscreenController]
+ -[QLFullscreenHUDWindow initWithContentRect:styleMask:backing:defer:]
+ -[QLFullscreenHUDWindow setFullscreenController:]
+ -[QLFullscreenHUDWindow worksWhenModal]
+ -[QLOverlayProgressDeterminateShapeLayer setBounds:]
+ -[QLPreviewDocument showCustomOverlay]
+ -[QLPreviewSlideshow isObservingPreviewView]
+ -[QLPreviewSlideshow setIsObservingPreviewView:]
+ -[QLPreviewView setShowCustomOverlay:]
+ -[QLPreviewView showCustomOverlay]
+ GCC_except_table187
+ GCC_except_table489
+ GCC_except_table99
+ OBJC_IVAR_$_QLDisplayBundle._showCustomOverlay
+ OBJC_IVAR_$_QLFullscreenHUDWindow._fullscreenController
+ OBJC_IVAR_$_QLPreviewDocument._showCustomOverlay
+ OBJC_IVAR_$_QLPreviewSlideshow._isObservingPreviewView
+ _OBJC_CLASS_$_QLFullscreenHUDWindow
+ _OBJC_METACLASS_$_QLFullscreenHUDWindow
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ __136-[QLFullscreenController _moveContentToFullscreenWindowAndBeginAnimation:effect:fromPanel:fullscreenContentFrame:fullscreenWindowFrame:]_block_invoke.102
+ __136-[QLFullscreenController _moveContentToFullscreenWindowAndBeginAnimation:effect:fromPanel:fullscreenContentFrame:fullscreenWindowFrame:]_block_invoke.104
+ __43-[QLSeamlessDocumentConcreteOpener discard]_block_invoke.cold.2
+ __43-[QLSeamlessDocumentConcreteOpener discard]_block_invoke.cold.3
+ __Block_byref_object_copy_.163
+ __Block_byref_object_dispose_.164
+ __OBJC_$_INSTANCE_METHODS_CALayer(QLDisplayableAddition|QLExtensions|QLUtilities)
+ __OBJC_$_INSTANCE_METHODS_QLFullscreenHUDWindow
+ __OBJC_$_INSTANCE_VARIABLES_QLFullscreenHUDWindow
+ __OBJC_$_PROP_LIST_QLFullscreenHUDWindow
+ __OBJC_CLASS_RO_$_QLFullscreenHUDWindow
+ __OBJC_METACLASS_RO_$_QLFullscreenHUDWindow
+ __ZNKSt3__111__copy_implclB9nqe210106IPNS_6vectorIdNS_9allocatorIdEEEES6_S6_EENS_4pairIT_T1_EES8_T0_S9_
+ __ZNKSt3__129_AllocatorDestroyRangeReverseINS_9allocatorINS_6vectorIdNS1_IdEEEEEEPS4_EclB9nqe210106Ev
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__110__function12__value_funcIFvP21QLSplineInspectorView6CGRectEED2B9nqe210106Ev
+ __ZNSt3__110__function12__value_funcIFvP21QLSplineInspectorView7CGPointEED2B9nqe210106Ev
+ __ZNSt3__114__split_bufferINS_6vectorIdNS_9allocatorIdEEEERNS2_IS4_EEE17__destruct_at_endB9nqe210106EPS4_
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIN24QLParametricInterpolator4knotEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS7_m
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorINS_6vectorIdNS1_IdEEEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS8_m
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIdEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__125__throw_bad_function_callB9nqe210106Ev
+ __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorINS_6vectorIdNS2_IdEEEEEEPS5_EEED2B9nqe210106Ev
+ __ZNSt3__135__uninitialized_allocator_copy_implB9nqe210106INS_9allocatorINS_6vectorIdNS1_IdEEEEEEPS4_S6_S6_EET2_RT_T0_T1_S7_
+ __ZNSt3__16vectorIN24QLParametricInterpolator4knotENS_9allocatorIS2_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIN24QLParametricInterpolator4knotENS_9allocatorIS2_EEE9push_backB9nqe210106ERKS2_
+ __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE16__destroy_vectorclB9nqe210106Ev
+ __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE18__assign_with_sizeB9nqe210106IPS3_S7_EEvT_T0_l
+ __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE5clearB9nqe210106Ev
+ __ZNSt3__16vectorIdNS_9allocatorIdEEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorIdNS_9allocatorIdEEE16__init_with_sizeB9nqe210106IPdS5_EEvT_T0_m
+ __ZNSt3__16vectorIdNS_9allocatorIdEEE18__assign_with_sizeB9nqe210106IPdS5_EEvT_T0_l
+ __ZNSt3__16vectorIdNS_9allocatorIdEEE20__throw_length_errorB9nqe210106Ev
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___block_descriptor_169_e8_32s40s48s56bs_e18_v36?0d8Q16B24^B28l
+ __block_literal_global.622
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_QuickLookUI
+ _objc_msgSend$intelligencePreviewViewSuppliesDocument:
+ _objc_msgSend$intelligenceWritePDF:completionBlock:
+ _objc_msgSend$isObservingPreviewView
+ _objc_msgSend$setCornerCurve:
+ _objc_msgSend$setFrameOrigin:
+ _objc_msgSend$setIsObservingPreviewView:
+ _objc_msgSend$setShowCustomOverlay:
+ _objc_msgSend$setStrokeEnd:
+ _objc_msgSend$setStrokeStart:
+ _objc_msgSend$setWindowServerAware:
+ _objc_msgSend$set_adaptiveAppearance:
+ _objc_msgSend$showCustomOverlay
- +[QLControlsPanel backgroundViewClass]
- -[CALayer(QLWindowEffectsLibrary) ql_findFirstBackdropLayer]
- -[QLControlButton drawRect:]
- -[QLControlCommon processImage:]
- -[QLControlsPanel _qlControllerCandidateForPreviewPanel:]
- -[QLControlsPanel _qlIgnoreWindowForPreviewPanel:]
- -[QLControlsPanel accessibilityIsIgnored]
- -[QLControlsPanel animationResizeTime:]
- -[QLControlsPanel initWithContentRect:styleMask:backing:defer:]
- -[QLEventLessView hitTest:]
- -[QLFullscreenControlsPanel .cxx_destruct]
- -[QLFullscreenControlsPanel _qlControllerCandidateForPreviewPanel:]
- -[QLFullscreenControlsPanel _qlIgnoreWindowForPreviewPanel:]
- -[QLFullscreenControlsPanel accessibilityIsIgnored]
- -[QLFullscreenControlsPanel accessibilityParentAttribute]
- -[QLFullscreenControlsPanel animationResizeTime:]
- -[QLFullscreenControlsPanel backingScaleFactor]
- -[QLFullscreenControlsPanel fullscreenController]
- -[QLFullscreenControlsPanel setFullscreenController:]
- -[QLFullscreenControlsPanel worksWhenModal]
- -[QLModernAquaHUDBackgroudView initWithFrame:]
- -[QLModernAquaHUDBackgroudView mouseDownCanMoveWindow]
- -[QLPreviewHUDWindow initWithContentRect:styleMask:backing:defer:]
- -[QLPreviewHUDWindow updateShadow]
- -[QLPreviewPanelController nextSlideshowItem]
- GCC_except_table18
- GCC_except_table185
- GCC_except_table486
- GCC_except_table98
- OBJC_IVAR_$_QLFullscreenControlsPanel._fullscreenController
- OBJC_IVAR_$_QLOverlayProgressDeterminateShapeLayer._radius
- _CGContextBeginTransparencyLayer
- _CGContextSetAlpha
- _OBJC_CLASS_$_NSVisualEffectView
- _OBJC_CLASS_$_QLControlsPanel
- _OBJC_CLASS_$_QLEventLessView
- _OBJC_CLASS_$_QLFullscreenControlsPanel
- _OBJC_CLASS_$_QLModernAquaHUDBackgroudView
- _OBJC_CLASS_$_QLPreviewHUDWindow
- _OBJC_METACLASS_$_NSVisualEffectView
- _OBJC_METACLASS_$_QLControlsPanel
- _OBJC_METACLASS_$_QLEventLessView
- _OBJC_METACLASS_$_QLFullscreenControlsPanel
- _OBJC_METACLASS_$_QLModernAquaHUDBackgroudView
- _OBJC_METACLASS_$_QLPreviewHUDWindow
- __136-[QLFullscreenController _moveContentToFullscreenWindowAndBeginAnimation:effect:fromPanel:fullscreenContentFrame:fullscreenWindowFrame:]_block_invoke.93
- __136-[QLFullscreenController _moveContentToFullscreenWindowAndBeginAnimation:effect:fromPanel:fullscreenContentFrame:fullscreenWindowFrame:]_block_invoke.95
- __Block_byref_object_copy_.160
- __Block_byref_object_dispose_.161
- __OBJC_$_CLASS_METHODS_QLControlsPanel
- __OBJC_$_INSTANCE_METHODS_CALayer(QLDisplayableAddition|QLExtensions|QLWindowEffectsLibrary)
- __OBJC_$_INSTANCE_METHODS_QLControlsPanel
- __OBJC_$_INSTANCE_METHODS_QLEventLessView
- __OBJC_$_INSTANCE_METHODS_QLFullscreenControlsPanel
- __OBJC_$_INSTANCE_METHODS_QLModernAquaHUDBackgroudView
- __OBJC_$_INSTANCE_METHODS_QLPreviewHUDWindow
- __OBJC_$_INSTANCE_VARIABLES_QLFullscreenControlsPanel
- __OBJC_$_PROP_LIST_QLFullscreenControlsPanel
- __OBJC_CLASS_RO_$_QLControlsPanel
- __OBJC_CLASS_RO_$_QLEventLessView
- __OBJC_CLASS_RO_$_QLFullscreenControlsPanel
- __OBJC_CLASS_RO_$_QLModernAquaHUDBackgroudView
- __OBJC_CLASS_RO_$_QLPreviewHUDWindow
- __OBJC_METACLASS_RO_$_QLControlsPanel
- __OBJC_METACLASS_RO_$_QLEventLessView
- __OBJC_METACLASS_RO_$_QLFullscreenControlsPanel
- __OBJC_METACLASS_RO_$_QLModernAquaHUDBackgroudView
- __OBJC_METACLASS_RO_$_QLPreviewHUDWindow
- __ZNKSt3__111__copy_implclB8ne200100IPNS_6vectorIdNS_9allocatorIdEEEES6_S6_EENS_4pairIT_T1_EES8_T0_S9_
- __ZNKSt3__129_AllocatorDestroyRangeReverseINS_9allocatorINS_6vectorIdNS1_IdEEEEEEPS4_EclB8ne200100Ev
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__110__function12__value_funcIFvP21QLSplineInspectorView6CGRectEED2B8ne200100Ev
- __ZNSt3__110__function12__value_funcIFvP21QLSplineInspectorView7CGPointEED2B8ne200100Ev
- __ZNSt3__114__split_bufferINS_6vectorIdNS_9allocatorIdEEEERNS2_IS4_EEE17__destruct_at_endB8ne200100EPS4_
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIN24QLParametricInterpolator4knotEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS7_m
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorINS_6vectorIdNS1_IdEEEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS8_m
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIdEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__125__throw_bad_function_callB8ne200100Ev
- __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorINS_6vectorIdNS2_IdEEEEEEPS5_EEED2B8ne200100Ev
- __ZNSt3__135__uninitialized_allocator_copy_implB8ne200100INS_9allocatorINS_6vectorIdNS1_IdEEEEEEPS4_S6_S6_EET2_RT_T0_T1_S7_
- __ZNSt3__16vectorIN24QLParametricInterpolator4knotENS_9allocatorIS2_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIN24QLParametricInterpolator4knotENS_9allocatorIS2_EEE9push_backB8ne200100ERKS2_
- __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE16__destroy_vectorclB8ne200100Ev
- __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE18__assign_with_sizeB8ne200100IPS3_S7_EEvT_T0_l
- __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorINS0_IdNS_9allocatorIdEEEENS1_IS3_EEE5clearB8ne200100Ev
- __ZNSt3__16vectorIdNS_9allocatorIdEEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorIdNS_9allocatorIdEEE16__init_with_sizeB8ne200100IPdS5_EEvT_T0_m
- __ZNSt3__16vectorIdNS_9allocatorIdEEE18__assign_with_sizeB8ne200100IPdS5_EEvT_T0_l
- __ZNSt3__16vectorIdNS_9allocatorIdEEE20__throw_length_errorB8ne200100Ev
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- ___32-[QLControlCommon processImage:]_block_invoke
- ___block_descriptor_160_e8_32s40s48bs_e18_v36?0d8Q16B24^B28l
- __block_literal_global.620
- _objc_msgSend$backgroundViewClass
- _objc_msgSend$processImage:
- _objc_msgSend$setBlendingMode:
- _objc_retainAutoreleaseReturnValue

```
