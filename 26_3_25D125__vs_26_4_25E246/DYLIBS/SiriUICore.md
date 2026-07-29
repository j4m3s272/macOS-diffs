## SiriUICore

> `/System/Library/PrivateFrameworks/SiriUICore.framework/Versions/A/SiriUICore`

```diff

-3515.3.1.0.0
-  __TEXT.__text: 0x18d90
-  __TEXT.__auth_stubs: 0x500
-  __TEXT.__objc_methlist: 0x2978
-  __TEXT.__const: 0x7ef52
-  __TEXT.__cstring: 0x13f8
-  __TEXT.__oslogstring: 0x9a4
-  __TEXT.__gcc_except_tab: 0x1bc
+3520.19.1.0.0
+  __TEXT.__text: 0x19998
+  __TEXT.__auth_stubs: 0x4e0
+  __TEXT.__objc_methlist: 0x29e0
+  __TEXT.__const: 0x7ef62
+  __TEXT.__cstring: 0x146b
+  __TEXT.__oslogstring: 0xa25
+  __TEXT.__gcc_except_tab: 0x1c4
   __TEXT.__dlopen_cstrs: 0x5a
-  __TEXT.__ustring: 0xc
+  __TEXT.__ustring: 0x14
   __TEXT.__constg_swiftt: 0x38
   __TEXT.__swift5_typeref: 0x1c
   __TEXT.__swift5_fieldmd: 0x10
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0x668
-  __TEXT.__objc_classname: 0x48c
-  __TEXT.__objc_methname: 0x84a0
-  __TEXT.__objc_methtype: 0x1415
-  __TEXT.__objc_stubs: 0x4380
-  __DATA_CONST.__got: 0x310
+  __TEXT.__unwind_info: 0x700
+  __TEXT.__objc_classname: 0x4bd
+  __TEXT.__objc_methname: 0x8742
+  __TEXT.__objc_methtype: 0x14cc
+  __TEXT.__objc_stubs: 0x45a0
+  __DATA_CONST.__got: 0x320
   __DATA_CONST.__const: 0x260
   __DATA_CONST.__objc_classlist: 0xf8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1fc0
+  __DATA_CONST.__objc_selrefs: 0x2050
   __DATA_CONST.__objc_superrefs: 0xc0
   __DATA_CONST.__objc_arraydata: 0xf0
-  __AUTH_CONST.__auth_got: 0x290
-  __AUTH_CONST.__const: 0x500
-  __AUTH_CONST.__cfstring: 0xde0
-  __AUTH_CONST.__objc_const: 0x6848
+  __AUTH_CONST.__auth_got: 0x280
+  __AUTH_CONST.__const: 0x550
+  __AUTH_CONST.__cfstring: 0xe00
+  __AUTH_CONST.__objc_const: 0x68a8
   __AUTH_CONST.__objc_intobj: 0x90
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH.__objc_data: 0x880
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x434
+  __DATA.__objc_ivar: 0x43c
   __DATA.__data: 0x540
   __DATA.__bss: 0x38
   __DATA_DIRTY.__objc_data: 0x190

   - /System/Library/PrivateFrameworks/CoreEmoji.framework/Versions/A/CoreEmoji
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /System/Library/PrivateFrameworks/FrontBoardServices.framework/Versions/A/FrontBoardServices
+  - /System/Library/PrivateFrameworks/IconServices.framework/Versions/A/IconServices
   - /System/Library/PrivateFrameworks/PhysicsKit.framework/Versions/A/PhysicsKit
   - /System/Library/PrivateFrameworks/SiriTTSService.framework/Versions/A/SiriTTSService
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftCoreImage.dylib
-  - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 92BDAF4C-AB0D-3229-A95D-1610E0B0CA34
-  Functions: 635
-  Symbols:   2048
+  UUID: 30E0BB71-EDB3-3AF2-890C-67E9B2BCD6B8
+  Functions: 659
+  Symbols:   2095
   CStrings:  0
 
Symbols:
+ -[SUICEdgeLightMaskMetalLayer _commonInitWithScreen:commandQueue:].cold.2
+ -[SUICEdgeLightMaskMetalLayer setIntelligenctLightStatic:]
+ -[SUICEdgeLightMaskMetalLayer setIntelligentLightNoiseSpeedReducer:]
+ -[SUICIntelligentLightLayer _commonInitWithScreen:commandQueue:].cold.2
+ -[SUICStreamingTextView _animateWordIn:displacement:delay:]
+ -[SUICStreamingTextView _animateWordInSAE:displacement:isUpdatingExistingAnimation:delay:]
+ -[SUICStreamingTextView _animateWordOut:delay:]
+ -[SUICStreamingTextView _carouselWordOut:speed:delay:displacement:]
+ -[SUICStreamingTextView _crossfadeAnimateWordIn:]
+ -[SUICStreamingTextView _wordHasInFlightAnimation:]
+ -[SUICStreamingTextView preferredLeadingIconBundleIdentifier]
+ -[SUICStreamingTextView setPreferredLeadingIconBundleIdentifier:]
+ -[SUICStreamingTextView setWords:showEditImage:useCarouselAnimation:preferredLeadingIconBundleIdentifier:]
+ -[_SUICStreamingWord createWordLayer]
+ -[_SUICStreamingWord glyphWidthInWordX]
+ -[_SUICStreamingWord setGlyphWidthInWordX:]
+ GCC_except_table67
+ GCC_except_table85
+ OBJC_IVAR_$_SUICStreamingTextView._preferredLeadingIconBundleIdentifier
+ OBJC_IVAR_$__SUICStreamingWord._glyphWidthInWordX
+ _OBJC_CLASS_$_ISIcon
+ _OBJC_CLASS_$_ISImageDescriptor
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __37-[SUICStreamingTextView _updateText:]_block_invoke.100
+ __37-[SUICStreamingTextView _updateText:]_block_invoke.105
+ __37-[SUICStreamingTextView _updateText:]_block_invoke.96
+ __39-[SUICStreamingTextView _animateLayers]_block_invoke.130
+ ___block_descriptor_48_e8_32s40s_e5_v8?0l
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_SiriUICore
+ _objc_msgSend$CGImage
+ _objc_msgSend$_animateWordIn:displacement:delay:
+ _objc_msgSend$_animateWordInSAE:displacement:isUpdatingExistingAnimation:delay:
+ _objc_msgSend$_animateWordOut:delay:
+ _objc_msgSend$_carouselWordOut:speed:delay:displacement:
+ _objc_msgSend$_crossfadeAnimateWordIn:
+ _objc_msgSend$_wordHasInFlightAnimation:
+ _objc_msgSend$animationForKey:
+ _objc_msgSend$capHeight
+ _objc_msgSend$createWordLayer
+ _objc_msgSend$floatValue
+ _objc_msgSend$fromValue
+ _objc_msgSend$glyphWidthInWordX
+ _objc_msgSend$init
+ _objc_msgSend$initWithBundleIdentifier:
+ _objc_msgSend$initWithCGImage:size:
+ _objc_msgSend$initWithCoder:
+ _objc_msgSend$pointSize
+ _objc_msgSend$preferredLeadingIconBundleIdentifier
+ _objc_msgSend$prepareImageForDescriptor:
+ _objc_msgSend$removeAnimationForKey:
+ _objc_msgSend$setBounds:
+ _objc_msgSend$setGlyphWidthInWordX:
- -[SUICStreamingTextView _animateWordIn:]
- -[SUICStreamingTextView _animateWordInSAE:displacement:]
- -[SUICStreamingTextView _animateWordOut:]
- -[SUICStreamingTextView _carouselWordOut:speed:displacement:]
- -[_SUICStreamingWord setWordLayer:]
- GCC_except_table61
- GCC_except_table79
- __37-[SUICStreamingTextView _updateText:]_block_invoke.88
- __37-[SUICStreamingTextView _updateText:]_block_invoke.92
- __37-[SUICStreamingTextView _updateText:]_block_invoke.97
- __swift_FORCE_LOAD_$_swiftCoreLocation
- __swift_FORCE_LOAD_$_swiftCoreLocation_$_SiriUICore
- _objc_msgSend$_animateWordIn:
- _objc_msgSend$_animateWordInSAE:displacement:
- _objc_msgSend$_animateWordOut:
- _objc_msgSend$_carouselWordOut:speed:displacement:
- _objc_msgSend$setAdditive:
- _objc_msgSend$setWordLayer:
- _objc_retainAutoreleaseReturnValue

```
