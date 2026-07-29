## OnBoardingKit

> `/System/iOSSupport/System/Library/PrivateFrameworks/OnBoardingKit.framework/Versions/A/OnBoardingKit`

```diff

-3976.2.1.0.0
-  __TEXT.__text: 0x355e0
-  __TEXT.__auth_stubs: 0x840
-  __TEXT.__objc_methlist: 0x4c3c
-  __TEXT.__const: 0x4c4
-  __TEXT.__cstring: 0x18cd
-  __TEXT.__oslogstring: 0xba2
+3976.4.8.0.0
+  __TEXT.__text: 0x3b74c
+  __TEXT.__auth_stubs: 0x7f0
+  __TEXT.__objc_methlist: 0x4d3c
+  __TEXT.__const: 0x4d4
+  __TEXT.__cstring: 0x1849
+  __TEXT.__oslogstring: 0xc58
   __TEXT.__ustring: 0x4
   __TEXT.__gcc_except_tab: 0x90
   __TEXT.__swift5_typeref: 0xe
   __TEXT.__constg_swiftt: 0x50
   __TEXT.__swift5_fieldmd: 0x10
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0xcf0
-  __TEXT.__objc_classname: 0x920
-  __TEXT.__objc_methname: 0xcc6c
-  __TEXT.__objc_methtype: 0x15ab
-  __TEXT.__objc_stubs: 0x9780
+  __TEXT.__unwind_info: 0x10e0
+  __TEXT.__objc_classname: 0x97d
+  __TEXT.__objc_methname: 0xd0c9
+  __TEXT.__objc_methtype: 0x15d4
+  __TEXT.__objc_stubs: 0x9a60
   __DATA_CONST.__got: 0x420
   __DATA_CONST.__const: 0x608
   __DATA_CONST.__objc_classlist: 0x288
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x31a0
+  __DATA_CONST.__objc_selrefs: 0x3268
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x238
   __DATA_CONST.__objc_arraydata: 0xa0
-  __AUTH_CONST.__auth_got: 0x430
+  __AUTH_CONST.__auth_got: 0x408
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x1a0
   __AUTH_CONST.__cfstring: 0x2000
-  __AUTH_CONST.__objc_const: 0xa1d0
+  __AUTH_CONST.__objc_const: 0xa2c0
   __AUTH_CONST.__objc_intobj: 0x1e0
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0xcd0
   __AUTH.__data: 0x98
-  __DATA.__objc_ivar: 0x514
+  __DATA.__objc_ivar: 0x528
   __DATA.__data: 0x5a8
-  __DATA.__bss: 0x58
+  __DATA.__bss: 0x60
   __DATA.__common: 0x60
   __DATA_DIRTY.__objc_data: 0xc30
-  __DATA_DIRTY.__bss: 0x60
+  __DATA_DIRTY.__bss: 0x58
+  - /System/Library/Frameworks/Accessibility.framework/Versions/A/Accessibility
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftCoreImage.dylib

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
-  UUID: C9F10909-4175-35EF-93CA-AD0BFAB4956F
-  Functions: 1480
-  Symbols:   4134
+  UUID: B1183AC0-2E36-347F-B8B5-7147391792FA
+  Functions: 1508
+  Symbols:   4186
   CStrings:  0
 
Symbols:
+ +[OBPrivacyFlow _splashPlistFromBundle:forResource:]
+ -[OBBulletedList addItemWithTitle:attributedString:image:showsBackground:]
+ -[OBBulletedListItem _commonInitWithAccessoryButton:]
+ -[OBBulletedListItem _createDescriptionLabelWithTintColor:]
+ -[OBBulletedListItem _createImageViewWithImage:tintColor:]
+ -[OBBulletedListItem _createTitleLabelWithTitle:]
+ -[OBBulletedListItem _updateStackViewLayout]
+ -[OBBulletedListItem initWithTitle:attributedString:image:showsBackground:]
+ -[OBBulletedListItem setShowsBackground:]
+ -[OBBulletedListItem setStackViewTrailingConstraint:]
+ -[OBBulletedListItem setUsesAttributedString:]
+ -[OBBulletedListItem showsBackground]
+ -[OBBulletedListItem stackViewTrailingConstraint]
+ -[OBBulletedListItem usesAttributedString]
+ -[OBHeaderView additionalSymbolConfiguration]
+ -[OBHeaderView applySymbolConfiguration:]
+ -[OBHeaderView customIconContainerHeight]
+ -[OBHeaderView setAdditionalSymbolConfiguration:]
+ -[OBHeaderView setCustomIconContainerHeight:]
+ -[OBHeaderView updateImageView]
+ -[OBWelcomeController(BulletedList) addBulletedListItemWithTitle:attributedString:image:showsBackground:]
+ -[OBWelcomeController(BulletedList) commonInit]
+ OBJC_IVAR_$_OBBulletedListItem._showsBackground
+ OBJC_IVAR_$_OBBulletedListItem._stackViewTrailingConstraint
+ OBJC_IVAR_$_OBBulletedListItem._usesAttributedString
+ OBJC_IVAR_$_OBHeaderView._additionalSymbolConfiguration
+ OBJC_IVAR_$_OBHeaderView._customIconContainerHeight
+ _AXShowBordersEnabled
+ _OBBulletedListItemPaddingWhenShowingBackground
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_OnBoardingKit
+ _objc_msgSend$URLForResource:withExtension:
+ _objc_msgSend$_commonInitWithAccessoryButton:
+ _objc_msgSend$_createDescriptionLabelWithTintColor:
+ _objc_msgSend$_createImageViewWithImage:tintColor:
+ _objc_msgSend$_createTitleLabelWithTitle:
+ _objc_msgSend$_setIndicatorInsetAdjustmentBehavior:
+ _objc_msgSend$_splashPlistFromBundle:forResource:
+ _objc_msgSend$_updateStackViewLayout
+ _objc_msgSend$addItemWithTitle:attributedString:image:showsBackground:
+ _objc_msgSend$additionalSymbolConfiguration
+ _objc_msgSend$commonInit
+ _objc_msgSend$configurationWithHierarchicalColor:
+ _objc_msgSend$dictionaryWithContentsOfURL:error:
+ _objc_msgSend$imageWithSymbolConfiguration:
+ _objc_msgSend$initWithTitle:attributedString:image:showsBackground:
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$setAdditionalSymbolConfiguration:
+ _objc_msgSend$setShowsBackground:
+ _objc_msgSend$setStackViewTrailingConstraint:
+ _objc_msgSend$setUsesAttributedString:
+ _objc_msgSend$showsBackground
+ _objc_msgSend$stackViewTrailingConstraint
+ _objc_msgSend$tertiarySystemFillColor
+ _objc_msgSend$updateImageView
+ _objc_msgSend$usesAttributedString
+ _objc_retain_x26
+ _objc_retain_x28
- _UIAccessibilityButtonShapesEnabled
- __swift_FORCE_LOAD_$_swiftAccelerate
- __swift_FORCE_LOAD_$_swiftAccelerate_$_OnBoardingKit
- _objc_claimAutoreleasedReturnValue
- _objc_msgSend$dictionaryWithContentsOfFile:
- _objc_msgSend$pathForResource:ofType:
- _objc_retainAutoreleaseReturnValue
- _objc_retain_x1
- _objc_retain_x4
- _objc_retain_x5
- _objc_retain_x6

```
