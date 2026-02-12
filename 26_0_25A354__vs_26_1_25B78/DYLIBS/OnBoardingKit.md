## OnBoardingKit

> `/System/iOSSupport/System/Library/PrivateFrameworks/OnBoardingKit.framework/Versions/A/OnBoardingKit`

```diff

-3975.0.0.0.0
-  __TEXT.__text: 0x34e2c
-  __TEXT.__auth_stubs: 0x830
-  __TEXT.__objc_methlist: 0x4bd4
-  __TEXT.__const: 0x4c6
-  __TEXT.__cstring: 0x18dd
-  __TEXT.__oslogstring: 0xafa
+3976.1.8.0.0
+  __TEXT.__text: 0x355e0
+  __TEXT.__auth_stubs: 0x840
+  __TEXT.__objc_methlist: 0x4c3c
+  __TEXT.__const: 0x4c4
+  __TEXT.__cstring: 0x18cd
+  __TEXT.__oslogstring: 0xba2
   __TEXT.__ustring: 0x4
   __TEXT.__gcc_except_tab: 0x90
   __TEXT.__swift5_typeref: 0xe
   __TEXT.__constg_swiftt: 0x50
   __TEXT.__swift5_fieldmd: 0x10
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0xce0
-  __TEXT.__objc_classname: 0x93a
-  __TEXT.__objc_methname: 0xcb60
-  __TEXT.__objc_methtype: 0x15b8
-  __TEXT.__objc_stubs: 0x9680
-  __DATA_CONST.__got: 0x418
+  __TEXT.__unwind_info: 0xcf0
+  __TEXT.__objc_classname: 0x920
+  __TEXT.__objc_methname: 0xcc6c
+  __TEXT.__objc_methtype: 0x15ab
+  __TEXT.__objc_stubs: 0x9780
+  __DATA_CONST.__got: 0x420
   __DATA_CONST.__const: 0x608
-  __DATA_CONST.__objc_classlist: 0x290
+  __DATA_CONST.__objc_classlist: 0x288
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3160
+  __DATA_CONST.__objc_selrefs: 0x31a0
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x240
+  __DATA_CONST.__objc_superrefs: 0x238
   __DATA_CONST.__objc_arraydata: 0xa0
-  __AUTH_CONST.__auth_got: 0x428
+  __AUTH_CONST.__auth_got: 0x430
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x1a0
   __AUTH_CONST.__cfstring: 0x2000
-  __AUTH_CONST.__objc_const: 0xa240
+  __AUTH_CONST.__objc_const: 0xa1d0
   __AUTH_CONST.__objc_intobj: 0x1e0
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0xcd0
   __AUTH.__data: 0x98
-  __DATA.__objc_ivar: 0x510
+  __DATA.__objc_ivar: 0x514
   __DATA.__data: 0x5a8
-  __DATA.__bss: 0x60
+  __DATA.__bss: 0x58
   __DATA.__common: 0x60
-  __DATA_DIRTY.__objc_data: 0xc80
-  __DATA_DIRTY.__bss: 0x58
+  __DATA_DIRTY.__objc_data: 0xc30
+  __DATA_DIRTY.__bss: 0x60
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 229402AE-8532-3D4C-9CF3-A76A629A2DB5
-  Functions: 1471
-  Symbols:   4124
+  UUID: 6D5C8CAC-A41E-348C-818F-F3223269BFE7
+  Functions: 1480
+  Symbols:   4134
   CStrings:  0
 
Symbols:
+ +[OBUtilities mainScreen]
+ -[OBBaseWelcomeController description]
+ -[OBBaseWelcomeController viewDidDisappear:]
+ -[OBBaseWelcomeController viewWillDisappear:]
+ -[OBBoldTrayButton setBehavioralStyleWithProminence:]
+ -[OBBulletedListItem topMargin]
+ -[OBPrivacyFlow _iconSymbolName]
+ -[OBPrivacyLinkButton _localizedButtonText]
+ -[OBPrivacyLinkButton initWithCaption:captionAttachmentImage:buttonText:symbolName:useLargeIcon:displayLanguage:]
+ -[OBWelcomeController _updateScrollViewConstraints]
+ -[OBWelcomeController backgroundColor]
+ -[OBWelcomeController scrollViewTopConstraint]
+ -[OBWelcomeController setBackgroundColor:]
+ -[OBWelcomeController setScrollViewTopConstraint:]
+ OBJC_IVAR_$_OBWelcomeController._backgroundColor
+ OBJC_IVAR_$_OBWelcomeController._scrollViewTopConstraint
+ _NSStringFromClass
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$_iconSymbolName
+ _objc_msgSend$_localizedButtonText
+ _objc_msgSend$_obk_applyGlassWithProminence:
+ _objc_msgSend$_obk_isRTL
+ _objc_msgSend$_updateScrollViewConstraints
+ _objc_msgSend$initWithAttributedString:
+ _objc_msgSend$initWithCaption:captionAttachmentImage:buttonText:symbolName:useLargeIcon:displayLanguage:
+ _objc_msgSend$scrollViewTopConstraint
+ _objc_msgSend$setBehavioralStyleWithProminence:
+ _objc_msgSend$setPreferredBehavioralStyle:
+ _objc_msgSend$setScrollViewTopConstraint:
+ _objc_msgSend$setSymbol:accessibilityLabel:
+ _objc_msgSend$topMargin
- -[OBPrivacyLinkButton initWithCaption:captionAttachmentImage:buttonText:image:imageSize:useLargeIcon:displayLanguage:]
- -[OBTintInheritingImageView .cxx_destruct]
- -[OBTintInheritingImageView initWithImage:highlightedImage:tintColor:]
- -[OBTintInheritingImageView originalImage]
- -[OBTintInheritingImageView setImage:]
- -[OBTintInheritingImageView setOriginalImage:]
- -[OBTintInheritingImageView tintColorDidChange]
- OBJC_IVAR_$_OBTintInheritingImageView._originalImage
- _OBJC_CLASS_$_OBTintInheritingImageView
- _OBJC_METACLASS_$_OBTintInheritingImageView
- __OBJC_$_INSTANCE_METHODS_OBTintInheritingImageView
- __OBJC_$_INSTANCE_VARIABLES_OBTintInheritingImageView
- __OBJC_$_PROP_LIST_OBTintInheritingImageView
- __OBJC_CLASS_RO_$_OBTintInheritingImageView
- __OBJC_METACLASS_RO_$_OBTintInheritingImageView
- ___swift_instantiateConcreteTypeFromMangledName
- _objc_msgSend$_flatImageWithColor:
- _objc_msgSend$applyGlassWithProminence:
- _objc_msgSend$initWithCaption:captionAttachmentImage:buttonText:image:imageSize:useLargeIcon:displayLanguage:
- _objc_msgSend$initWithImage:highlightedImage:tintColor:
- _objc_msgSend$originalImage

```
