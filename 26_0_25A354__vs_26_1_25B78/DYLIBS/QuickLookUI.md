## QuickLookUI

> `/System/Library/Frameworks/QuickLookUI.framework/Versions/A/QuickLookUI`

```diff

-1018.1.0.0.0
-  __TEXT.__text: 0xcfadc
-  __TEXT.__auth_stubs: 0x2570
-  __TEXT.__objc_methlist: 0x104f8
+1018.1.6.0.0
+  __TEXT.__text: 0xd029c
+  __TEXT.__auth_stubs: 0x2560
+  __TEXT.__objc_methlist: 0x105d8
   __TEXT.__gcc_except_tab: 0x1278
-  __TEXT.__const: 0x6d6
-  __TEXT.__cstring: 0x760b
-  __TEXT.__oslogstring: 0x3897
+  __TEXT.__const: 0x6f4
+  __TEXT.__cstring: 0x763b
+  __TEXT.__oslogstring: 0x3870
   __TEXT.__ustring: 0x26
   __TEXT.__constg_swiftt: 0xa4
   __TEXT.__swift5_typeref: 0x7c

   __TEXT.__swift5_capture: 0x20
   __TEXT.__swift5_types: 0x8
   __TEXT.__dof_QLSeamles: 0x8e7
-  __TEXT.__unwind_info: 0x3b18
-  __TEXT.__objc_classname: 0x1c6d
-  __TEXT.__objc_methname: 0x1ed2c
-  __TEXT.__objc_methtype: 0x5cd1
-  __TEXT.__objc_stubs: 0x19280
-  __DATA_CONST.__got: 0xf80
-  __DATA_CONST.__const: 0x550
-  __DATA_CONST.__objc_classlist: 0x698
+  __TEXT.__unwind_info: 0x3b38
+  __TEXT.__objc_classname: 0x1c4f
+  __TEXT.__objc_methname: 0x1ee88
+  __TEXT.__objc_methtype: 0x5cd7
+  __TEXT.__objc_stubs: 0x193e0
+  __DATA_CONST.__got: 0xf98
+  __DATA_CONST.__const: 0x558
+  __DATA_CONST.__objc_classlist: 0x690
   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0x208
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8180
+  __DATA_CONST.__objc_selrefs: 0x81d8
   __DATA_CONST.__objc_protorefs: 0x70
   __DATA_CONST.__objc_superrefs: 0x4c0
   __DATA_CONST.__objc_arraydata: 0x38
-  __AUTH_CONST.__auth_got: 0x12d0
+  __AUTH_CONST.__auth_got: 0x12c8
   __AUTH_CONST.__auth_ptr: 0x68
   __AUTH_CONST.__const: 0x20c8
-  __AUTH_CONST.__cfstring: 0x7a60
-  __AUTH_CONST.__objc_const: 0x16ee8
+  __AUTH_CONST.__cfstring: 0x7ac0
+  __AUTH_CONST.__objc_const: 0x16f38
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x150
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x3bd0
+  __AUTH.__objc_data: 0x3b80
   __AUTH.__data: 0x98
-  __DATA.__objc_ivar: 0xf40
+  __DATA.__objc_ivar: 0xf4c
   __DATA.__data: 0x1998
   __DATA.__bss: 0x411
   __DATA.__common: 0x39

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 5C0FA303-44EB-3E57-97B5-A93BE1D5E9DA
-  Functions: 5668
-  Symbols:   13352
+  UUID: 568698E7-9E9A-3C38-AB01-63094F6CBCC5
+  Functions: 5684
+  Symbols:   13377
   CStrings:  0
 
Symbols:
+ +[QLDisplayBundle keyPathsForValuesAffectingURL]
+ +[QLPreviewPageNavigationView automaticallyNotifiesObserversForKey:]
+ +[QLPreviewView pushTimeOutEventLoopExitEvent:]
+ +[QLPreviewView pushTimeOutEventLoopExitEvent:].cold.1
+ +[QLPreviewView pushTimeOutEventLoopExitEvent:].cold.2
+ -[CALayer(QLWindowEffectsLibrary) ql_findFirstBackdropLayer]
+ -[NSView(QLWindowEffectsLibrary) ql_findFirstBackdropLayer]
+ -[QLDisplayBundle canShare]
+ -[QLDisplayBundle setCanShare:]
+ -[QLOverlayGlassBackground initWithSize:expandedSize:]
+ -[QLOverlayGlassBackground setCenter:]
+ -[QLOverlayGlassBackground setGlassEnabled:]
+ -[QLOverlayProgressLayer _updateIndeterminate]
+ -[QLOverlayProgressLayer _updateProgressLayers]
+ -[QLOverlayProgressLayer updateIndeterminate]
+ -[QLOverlayView expanded]
+ -[QLOverlayView playButtonBackground]
+ -[QLOverlayView playButtonLayer]
+ -[QLOverlayView setExpanded:]
+ -[QLOverlayView setPlayButtonBackground:]
+ -[QLOverlayView setPlayButtonLayer:]
+ -[QLPreviewDocument _loadPreviewFailedIgnoringState:shouldRetry:withError:]
+ -[QLPreviewDocument _loadPreviewFailedIgnoringState:shouldRetry:withError:].cold.1
+ -[QLPreviewDocument _loadPreviewFailedIgnoringState:shouldRetry:withError:].cold.2
+ -[QLPreviewDocument canShare]
+ -[QLPreviewPageNavigationView dealloc]
+ -[QLPreviewPanelController previewViewShouldAllowSharing:]
+ -[QLPreviewView canShare]
+ -[QLPreviewView setCanShare:]
+ GCC_except_table486
+ OBJC_IVAR_$_QLDisplayBundle._canShare
+ OBJC_IVAR_$_QLOverlayProgressLayer._determinateLoadingLayer
+ OBJC_IVAR_$_QLOverlayProgressLayer._expanded
+ OBJC_IVAR_$_QLOverlayProgressLayer._indeterminateLoadingLayer
+ OBJC_IVAR_$_QLOverlayView._expanded
+ OBJC_IVAR_$_QLOverlayView._playButtonBackground
+ OBJC_IVAR_$_QLOverlayView._playButtonLayer
+ OBJC_IVAR_$_QLPreviewDocument._canShare
+ OBJC_IVAR_$_QLPreviewView._canShare
+ OBJC_IVAR_$_QLScaleWindowEffect._160035009_workaround
+ _OBJC_CLASS_$_CABackdropLayer
+ _QLDisplayBundleHintCanShareKey
+ __125+[QLWindowEffectsLibrary scaleEffectWithWindow:itemFrame:image:itemContentFrame:windowContentFrame:duration:transitionOnTop:]_block_invoke.14
+ __40-[QLDisplayBundle checkScreenTimePolicy]_block_invoke.347
+ __40-[QLDisplayBundle checkScreenTimePolicy]_block_invoke.349
+ __48-[QLDisplayBundle startWatchingScreenTimePolicy]_block_invoke.341
+ __OBJC_$_INSTANCE_METHODS_CALayer(QLDisplayableAddition|QLExtensions|QLWindowEffectsLibrary)
+ __OBJC_$_INSTANCE_METHODS_NSView(QLDisplayableAddition|QuickLookAdditions|QLWindowEffectsLibrary)
+ ___125+[QLWindowEffectsLibrary scaleEffectWithWindow:itemFrame:image:itemContentFrame:windowContentFrame:duration:transitionOnTop:]_block_invoke
+ ___128+[QLWindowEffectsLibrary scalePopEffectWithWindow:itemFrame:image:itemContentFrame:windowContentFrame:duration:transitionOnTop:]_block_invoke_2
+ ___29-[QLOverlayView setExpanded:]_block_invoke
+ ___block_descriptor_49_e8_32s_e28_v16?0"NSAnimationContext"8l
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$_loadPreviewFailedIgnoringState:shouldRetry:withError:
+ _objc_msgSend$_updateProgressLayers
+ _objc_msgSend$initWithSize:expandedSize:
+ _objc_msgSend$keyEventWithType:location:modifierFlags:timestamp:windowNumber:context:characters:charactersIgnoringModifiers:isARepeat:keyCode:
+ _objc_msgSend$playButtonBackground
+ _objc_msgSend$playButtonLayer
+ _objc_msgSend$previewViewShouldAllowSharing:
+ _objc_msgSend$pushTimeOutEventLoopExitEvent:
+ _objc_msgSend$ql_findFirstBackdropLayer
+ _objc_msgSend$setCanShare:
+ _objc_msgSend$setCenter:
+ _objc_msgSend$setGlassEnabled:
+ _objc_msgSend$setInverseMeshed:
+ _objc_msgSend$setPlayButtonBackground:
+ _objc_msgSend$setPlayButtonLayer:
+ _objc_msgSend$smallSize
+ _objc_msgSend$updateIndeterminate
- +[QLPreviewView pushAbortModalSessionEvent]
- +[QLPreviewView pushAbortModalSessionEvent].cold.1
- +[QLPreviewView pushAbortModalSessionEvent].cold.2
- -[QLDisplayBundle drawFlavorInBackgroundLayer:foregroundLayer:contentSize:maxSize:parts:]
- -[QLDisplayBundle drawFlavorInBackgroundLayer:foregroundLayer:contentSize:maxSize:parts:].cold.1
- -[QLOverlayGlassBackground initWithSize:center:expandedSize:]
- -[QLOverlayProgressBackgroundLayer drawInContext:]
- -[QLOverlayProgressBackgroundLayer setContentsScale:]
- -[QLOverlayProgressLayer _updateMiddleLayer]
- -[QLPreviewBackgroundView alignmentRectInsets]
- -[QLPreviewDocument _loadPreviewFailedIgnoringState:withError:]
- -[QLPreviewDocument _loadPreviewFailedIgnoringState:withError:].cold.1
- -[QLPreviewDocument _loadPreviewFailedIgnoringState:withError:].cold.2
- GCC_except_table484
- OBJC_IVAR_$_QLDisplayBundleViewController._mode
- OBJC_IVAR_$_QLOverlayBaseButtonLayer._backgroundLayer
- OBJC_IVAR_$_QLOverlayProgressButtonLayer._collapseTimer
- OBJC_IVAR_$_QLOverlayProgressButtonLayer._ignoreNextProgressChange
- OBJC_IVAR_$_QLOverlayProgressLayer._middleLayer
- OBJC_IVAR_$_QLOverlayProgressLayer._progressTimer
- OBJC_IVAR_$_QLPreviewOverlayController._progressTimer
- _OBJC_CLASS_$_QLOverlayProgressBackgroundLayer
- _OBJC_METACLASS_$_QLOverlayProgressBackgroundLayer
- _QLIconCreateBackAndFrontLayerImages
- __128+[QLWindowEffectsLibrary scalePopEffectWithWindow:itemFrame:image:itemContentFrame:windowContentFrame:duration:transitionOnTop:]_block_invoke.16
- __40-[QLDisplayBundle checkScreenTimePolicy]_block_invoke.338
- __40-[QLDisplayBundle checkScreenTimePolicy]_block_invoke.340
- __48-[QLDisplayBundle startWatchingScreenTimePolicy]_block_invoke.332
- __OBJC_$_INSTANCE_METHODS_CALayer(QLDisplayableAddition|QLExtensions)
- __OBJC_$_INSTANCE_METHODS_NSView(QLDisplayableAddition|QuickLookAdditions)
- __OBJC_$_INSTANCE_METHODS_QLOverlayProgressBackgroundLayer
- __OBJC_CLASS_RO_$_QLOverlayProgressBackgroundLayer
- __OBJC_METACLASS_RO_$_QLOverlayProgressBackgroundLayer
- ___38-[QLOverlayProgressLayer setExpanded:]_block_invoke
- ___40-[QLOverlayGlassBackground setExpanded:]_block_invoke
- ___44-[QLOverlayProgressButtonLayer setProgress:]_block_invoke
- ___block_descriptor_40_e8_32s_e28_v16?0"NSAnimationContext"8l
- ___swift_instantiateConcreteTypeFromMangledName
- _objc_msgSend$_loadPreviewFailedIgnoringState:withError:
- _objc_msgSend$_updateMiddleLayer
- _objc_msgSend$initWithSize:center:expandedSize:
- _objc_msgSend$otherEventWithType:location:modifierFlags:timestamp:windowNumber:context:subtype:data1:data2:
- _objc_msgSend$pushAbortModalSessionEvent
- _objc_msgSend$shouldInsetForAnchor

```
