## TextInputUI

> `/System/iOSSupport/System/Library/PrivateFrameworks/TextInputUI.framework/Versions/A/TextInputUI`

```diff

-9126.2.4.0.0
-  __TEXT.__text: 0xd394c
+9126.3.5.0.0
+  __TEXT.__text: 0xd42d0
   __TEXT.__auth_stubs: 0x2920
-  __TEXT.__objc_methlist: 0xc2b4
+  __TEXT.__objc_methlist: 0xc2f4
   __TEXT.__const: 0x1db0
   __TEXT.__dlopen_cstrs: 0x10e
   __TEXT.__cstring: 0x9f9e

   __TEXT.__unwind_info: 0x2b58
   __TEXT.__eh_frame: 0xb44
   __TEXT.__objc_classname: 0x1561
-  __TEXT.__objc_methname: 0x23244
+  __TEXT.__objc_methname: 0x23330
   __TEXT.__objc_methtype: 0x4f20
-  __TEXT.__objc_stubs: 0x1b440
+  __TEXT.__objc_stubs: 0x1b4e0
   __DATA_CONST.__got: 0x1078
   __DATA_CONST.__const: 0x71d8
   __DATA_CONST.__objc_classlist: 0x508
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x170
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8400
+  __DATA_CONST.__objc_selrefs: 0x8430
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x348
   __DATA_CONST.__objc_arraydata: 0x538

   __AUTH_CONST.__auth_ptr: 0x460
   __AUTH_CONST.__const: 0x1568
   __AUTH_CONST.__cfstring: 0xb520
-  __AUTH_CONST.__objc_const: 0x13278
+  __AUTH_CONST.__objc_const: 0x132d8
   __AUTH_CONST.__objc_intobj: 0x348
   __AUTH_CONST.__objc_arrayobj: 0x1e0
   __AUTH_CONST.__objc_doubleobj: 0x110

   __AUTH_CONST.__objc_floatobj: 0xe0
   __AUTH.__objc_data: 0x1f20
   __AUTH.__data: 0x438
-  __DATA.__objc_ivar: 0xea8
+  __DATA.__objc_ivar: 0xeb0
   __DATA.__data: 0x1820
   __DATA.__bss: 0x1168
   __DATA.__common: 0x108

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 0857C0E3-BD83-33EA-8E3B-E9530B2C96EE
-  Functions: 4727
-  Symbols:   11972
+  UUID: F6CC4E30-6338-3D37-81B3-CDE4FA527C05
+  Functions: 4734
+  Symbols:   11986
   CStrings:  0
 
Symbols:
+ -[TUIFlickSelectorView updateVariantsIfNeededUsingKeyplane:forKey:]
+ -[TUIKeyPopupView updateVariantsIfNeededUsingKeyplane:forKey:]
+ -[TUIKeyplaneView currentVisualState]
+ -[TUIKeyplaneView resetFromSplit]
+ -[TUIKeyplaneView setCurrentVisualState:]
+ -[TUIKeyplaneView setTargetVisualState:]
+ -[TUIKeyplaneView targetVisualState]
+ -[TUIVariantSelectorView cellMinWidthMultiplierForKeyStyle:]
+ -[TUIVariantSelectorView updateVariantsIfNeededUsingKeyplane:forKey:]
+ OBJC_IVAR_$_TUIKeyplaneView._currentVisualState
+ OBJC_IVAR_$_TUIKeyplaneView._targetVisualState
+ UIKitLibrary.2892
+ UIKitLibraryCore.frameworkLibrary.2895
+ UIKitLibraryCore.frameworkLibrary.3584
+ _TUIKeyboardTrackingLogger.8576
+ _TUIKeyboardTrackingLogger.log.8582
+ _TUIKeyboardTrackingLogger.onceToken.8580
+ __Block_byref_object_copy_.2889
+ __Block_byref_object_copy_.3339
+ __Block_byref_object_copy_.5923
+ __Block_byref_object_copy_.8322
+ __Block_byref_object_dispose_.2890
+ __Block_byref_object_dispose_.3340
+ __Block_byref_object_dispose_.5924
+ __Block_byref_object_dispose_.8323
+ __UIKitLibraryCore_block_invoke.2896
+ __UIKitLibraryCore_block_invoke.3585
+ ___84-[TUIKeyplaneView animatingTransitionFromState:toState:animationType:totalDuration:]_block_invoke_9
+ ___TUIKeyboardTrackingLogger_block_invoke.8585
+ __block_literal_global.10.10695
+ __block_literal_global.10373
+ __block_literal_global.10700
+ __block_literal_global.10885
+ __block_literal_global.124.13345
+ __block_literal_global.13407
+ __block_literal_global.2540
+ __block_literal_global.2818
+ __block_literal_global.2933
+ __block_literal_global.3011
+ __block_literal_global.3193
+ __block_literal_global.3341
+ __block_literal_global.3833
+ __block_literal_global.4076
+ __block_literal_global.4259
+ __block_literal_global.43.2521
+ __block_literal_global.4484
+ __block_literal_global.6.10887
+ __block_literal_global.6038
+ __block_literal_global.6730
+ __block_literal_global.6848
+ __block_literal_global.7112
+ __block_literal_global.730
+ __block_literal_global.734
+ __block_literal_global.7369
+ __block_literal_global.7767
+ __block_literal_global.7933
+ __block_literal_global.8379
+ __block_literal_global.8581
+ __block_literal_global.8782
+ __block_literal_global.9194
+ __block_literal_global.9377
+ __block_literal_global.9458
+ __block_literal_global.9536
+ _objc_msgSend$cellMinWidthMultiplierForKeyStyle:
+ _objc_msgSend$currentVisualState
+ _objc_msgSend$resetFromSplit
+ _objc_msgSend$setCurrentVisualState:
+ _objc_msgSend$setTargetVisualState:
+ _objc_msgSend$targetVisualState
+ _objc_msgSend$updateVariantsIfNeededUsingKeyplane:forKey:
+ audit_stringUIKit.2899
+ audit_stringUIKit.3590
+ sharedInstance.__instance.10696
+ sharedInstance.onceToken.10694
+ sharedInstance.onceToken.6847
- -[TUIFlickSelectorView updateVariantsIfNeededForKey:]
- -[TUIKeyPopupView updateVariantsIfNeededForKey:]
- -[TUIVariantSelectorView updateVariantsIfNeededForKey:]
- UIKitLibrary.2893
- UIKitLibraryCore.frameworkLibrary.2896
- UIKitLibraryCore.frameworkLibrary.3585
- _TUIKeyboardTrackingLogger.8577
- _TUIKeyboardTrackingLogger.log.8583
- _TUIKeyboardTrackingLogger.onceToken.8581
- __Block_byref_object_copy_.2890
- __Block_byref_object_copy_.3340
- __Block_byref_object_copy_.5924
- __Block_byref_object_copy_.8323
- __Block_byref_object_dispose_.2891
- __Block_byref_object_dispose_.3341
- __Block_byref_object_dispose_.5925
- __Block_byref_object_dispose_.8324
- __UIKitLibraryCore_block_invoke.2897
- __UIKitLibraryCore_block_invoke.3586
- ___TUIKeyboardTrackingLogger_block_invoke.8586
- __block_literal_global.10.10696
- __block_literal_global.10374
- __block_literal_global.10701
- __block_literal_global.10886
- __block_literal_global.127
- __block_literal_global.13403
- __block_literal_global.2542
- __block_literal_global.2819
- __block_literal_global.2934
- __block_literal_global.3012
- __block_literal_global.3194
- __block_literal_global.3342
- __block_literal_global.3834
- __block_literal_global.4077
- __block_literal_global.4260
- __block_literal_global.43.2523
- __block_literal_global.4485
- __block_literal_global.6.10888
- __block_literal_global.6039
- __block_literal_global.6732
- __block_literal_global.6850
- __block_literal_global.7114
- __block_literal_global.719
- __block_literal_global.723
- __block_literal_global.7371
- __block_literal_global.7769
- __block_literal_global.7935
- __block_literal_global.8380
- __block_literal_global.8582
- __block_literal_global.8783
- __block_literal_global.9195
- __block_literal_global.9378
- __block_literal_global.9459
- __block_literal_global.9537
- _objc_msgSend$setBaseKeyOnRight:
- _objc_msgSend$updateVariantsIfNeededForKey:
- audit_stringUIKit.2900
- audit_stringUIKit.3591
- sharedInstance.__instance.10697
- sharedInstance.onceToken.10695
- sharedInstance.onceToken.6849

```
