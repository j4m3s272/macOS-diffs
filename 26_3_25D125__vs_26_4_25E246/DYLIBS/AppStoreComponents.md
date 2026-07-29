## AppStoreComponents

> `/System/iOSSupport/System/Library/PrivateFrameworks/AppStoreComponents.framework/Versions/A/AppStoreComponents`

```diff

-8.3.1.0.0
-  __TEXT.__text: 0x68b00
-  __TEXT.__auth_stubs: 0x1590
-  __TEXT.__objc_methlist: 0x654c
-  __TEXT.__const: 0x1854
-  __TEXT.__cstring: 0x3592
-  __TEXT.__oslogstring: 0x2d95
-  __TEXT.__gcc_except_tab: 0x7f0
+8.4.15.0.0
+  __TEXT.__text: 0x6cb8c
+  __TEXT.__auth_stubs: 0x1520
+  __TEXT.__objc_methlist: 0x653c
+  __TEXT.__const: 0x1a14
+  __TEXT.__cstring: 0x303a
+  __TEXT.__oslogstring: 0x2d64
+  __TEXT.__gcc_except_tab: 0x794
   __TEXT.__dlopen_cstrs: 0x108
-  __TEXT.__constg_swiftt: 0x634
-  __TEXT.__swift5_typeref: 0x3b8
-  __TEXT.__swift5_fieldmd: 0x928
+  __TEXT.__constg_swiftt: 0x6d4
+  __TEXT.__swift5_typeref: 0x3d8
+  __TEXT.__swift5_fieldmd: 0xa10
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__swift5_reflstr: 0x9e0
-  __TEXT.__swift5_assocty: 0x1c8
-  __TEXT.__swift5_proto: 0xe8
-  __TEXT.__swift5_types: 0x94
+  __TEXT.__swift5_reflstr: 0xaf0
+  __TEXT.__swift5_assocty: 0x1e0
+  __TEXT.__swift5_proto: 0x100
+  __TEXT.__swift5_types: 0xa4
   __TEXT.__swift5_capture: 0x1d0
   __TEXT.__swift5_protos: 0xc
   __TEXT.__unwind_info: 0x1db8
-  __TEXT.__objc_classname: 0xd0a
-  __TEXT.__objc_methname: 0xd765
-  __TEXT.__objc_methtype: 0x1e37
-  __TEXT.__objc_stubs: 0x9a00
+  __TEXT.__objc_classname: 0xfb2
+  __TEXT.__objc_methname: 0xda50
+  __TEXT.__objc_methtype: 0x2007
+  __TEXT.__objc_stubs: 0x9ae0
   __DATA_CONST.__got: 0x6d8
-  __DATA_CONST.__const: 0x1630
+  __DATA_CONST.__const: 0x1648
   __DATA_CONST.__objc_classlist: 0x398
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2e88
+  __DATA_CONST.__objc_selrefs: 0x2ed0
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0x340
+  __DATA_CONST.__objc_superrefs: 0x338
   __DATA_CONST.__objc_arraydata: 0x60
-  __AUTH_CONST.__auth_got: 0xad8
-  __AUTH_CONST.__auth_ptr: 0x358
-  __AUTH_CONST.__const: 0x1988
-  __AUTH_CONST.__cfstring: 0x44e0
-  __AUTH_CONST.__objc_const: 0xbd90
+  __AUTH_CONST.__auth_got: 0xaa0
+  __AUTH_CONST.__auth_ptr: 0x360
+  __AUTH_CONST.__const: 0x1af0
+  __AUTH_CONST.__cfstring: 0x45a0
+  __AUTH_CONST.__objc_const: 0xbf00
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH.__objc_data: 0x240
-  __AUTH.__data: 0xc0
-  __DATA.__objc_ivar: 0x64c
-  __DATA.__data: 0x11f8
-  __DATA.__bss: 0x1690
+  __AUTH.__data: 0x180
+  __DATA.__objc_ivar: 0x660
+  __DATA.__data: 0x1290
+  __DATA.__bss: 0x1990
   __DATA.__common: 0x28
-  __DATA_DIRTY.__objc_data: 0x20f0
-  __DATA_DIRTY.__data: 0x580
+  __DATA_DIRTY.__objc_data: 0x20a0
+  __DATA_DIRTY.__data: 0x5b8
   __DATA_DIRTY.__bss: 0x900
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftAccelerate.dylib
-  - /usr/lib/swift/libswiftCompression.dylib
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
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 385338EF-A70F-3A02-BA68-68E0EAC33AAF
-  Functions: 2886
-  Symbols:   6183
+  UUID: 6B9E3090-2B82-3456-96B0-D251727EB778
+  Functions: 2919
+  Symbols:   6210
   CStrings:  0
 
Symbols:
+ +[ASCEligibility isFreeform:]
+ +[ASCIconTextOfferMetadata supportsSecureCoding]
+ +[ASCOfferMetadata offerMetadataWithTitle:subtitle:imageName:]
+ +[ASCOfferMetadata resumeMetadata:]
+ -[ASCAppOffer initWithID:titles:subtitles:flags:ageRating:metrics:baseBuyParams:metricsBuyParams:metricsOverlay:additionalHeaders:preflightPackageURL:bundleID:itemName:vendorName:capabilities:]
+ -[ASCAppOffer metricsOverlay]
+ -[ASCIconTextOfferMetadata .cxx_destruct]
+ -[ASCIconTextOfferMetadata animationName]
+ -[ASCIconTextOfferMetadata baseImageName]
+ -[ASCIconTextOfferMetadata description]
+ -[ASCIconTextOfferMetadata encodeWithCoder:]
+ -[ASCIconTextOfferMetadata hash]
+ -[ASCIconTextOfferMetadata imageNameForSize:]
+ -[ASCIconTextOfferMetadata initWithCoder:]
+ -[ASCIconTextOfferMetadata initWithCoder:].cold.1
+ -[ASCIconTextOfferMetadata initWithCoder:].cold.2
+ -[ASCIconTextOfferMetadata initWithTitle:subtitle:imageName:animationName:]
+ -[ASCIconTextOfferMetadata isEqual:]
+ -[ASCIconTextOfferMetadata isIconOnly]
+ -[ASCIconTextOfferMetadata isTextAndIcon]
+ -[ASCIconTextOfferMetadata isTextOnly]
+ -[ASCIconTextOfferMetadata subtitle]
+ -[ASCIconTextOfferMetadata title]
+ -[ASCOfferButton backgroundView]
+ -[ASCOfferMetadata isIconOnly]
+ -[ASCOfferMetadata isTextAndIcon]
+ -[ASCOfferMetadata isTextOnly]
+ OBJC_IVAR_$_ASCAppOffer._metricsOverlay
+ OBJC_IVAR_$_ASCIconTextOfferMetadata._animationName
+ OBJC_IVAR_$_ASCIconTextOfferMetadata._baseImageName
+ OBJC_IVAR_$_ASCIconTextOfferMetadata._subtitle
+ OBJC_IVAR_$_ASCIconTextOfferMetadata._title
+ OBJC_IVAR_$_ASCOfferButton._backgroundView
+ OBJC_IVAR_$_ASCOfferMetadata._icon
+ OBJC_IVAR_$_ASCOfferMetadata._iconAndText
+ OBJC_IVAR_$_ASCOfferMetadata._text
+ _ASCLockupContextSpringboard
+ _OBJC_CLASS_$_ASCIconTextOfferMetadata
+ _OBJC_METACLASS_$_ASCIconTextOfferMetadata
+ __DATA__TtCV18AppStoreComponents19OfferIconTextLayoutP33_1F83811E3697D778D7120C3C0CEC42757Storage
+ __IVARS__TtCV18AppStoreComponents19OfferIconTextLayoutP33_1F83811E3697D778D7120C3C0CEC42757Storage
+ __METACLASS_DATA__TtCV18AppStoreComponents19OfferIconTextLayoutP33_1F83811E3697D778D7120C3C0CEC42757Storage
+ __OBJC_$_CLASS_METHODS_ASCIconTextOfferMetadata
+ __OBJC_$_INSTANCE_METHODS_ASCIconTextOfferMetadata
+ __OBJC_$_INSTANCE_VARIABLES_ASCIconTextOfferMetadata
+ __OBJC_$_INSTANCE_VARIABLES_ASCOfferMetadata
+ __OBJC_$_PROP_LIST_ASCIconTextOfferMetadata
+ __OBJC_CLASS_RO_$_ASCIconTextOfferMetadata
+ __OBJC_METACLASS_RO_$_ASCIconTextOfferMetadata
+ __block_literal_global.53
+ __block_literal_global.57
+ __block_literal_global.61
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_AppStoreComponents
+ _associated conformance 18AppStoreComponents19OfferIconTextLayoutV21BackgroundContentModeOSHAASQ
+ _objc_msgSend$alignmentRectInsets
+ _objc_msgSend$backgroundView
+ _objc_msgSend$configurationWithPointSize:weight:
+ _objc_msgSend$init
+ _objc_msgSend$initWithID:titles:subtitles:flags:ageRating:metrics:baseBuyParams:metricsBuyParams:metricsOverlay:additionalHeaders:preflightPackageURL:bundleID:itemName:vendorName:capabilities:
+ _objc_msgSend$initWithTitle:subtitle:imageName:animationName:
+ _objc_msgSend$isFreeform:
+ _objc_msgSend$isIconOnly
+ _objc_msgSend$isTextAndIcon
+ _objc_msgSend$isTextOnly
+ _objc_msgSend$metricsOverlay
+ _objc_msgSend$offerIconTextLayoutForSize:titleBackgroundView:titleView:imageView:topPadding:
+ _objc_msgSend$offerMetadataWithTitle:subtitle:imageName:
+ _objc_msgSend$systemImageNamed:withConfiguration:
+ _symbolic _____ 18AppStoreComponents19OfferIconTextLayoutV
+ _symbolic _____ 18AppStoreComponents19OfferIconTextLayoutV21BackgroundContentModeO
+ _symbolic _____ 18AppStoreComponents19OfferIconTextLayoutV7MetricsV
+ _symbolic _____ 18AppStoreComponents19OfferIconTextLayoutV7Storage33_1F83811E3697D778D7120C3C0CEC4275LLC
+ _type_layout_string 18AppStoreComponents19OfferIconTextLayoutV
+ _type_layout_string 18AppStoreComponents19OfferIconTextLayoutV7MetricsV
- +[ASCIconOfferMetadata supportsSecureCoding]
- +[ASCOfferMetadata iconMetadataWithImageName:animationName:]
- +[ASCTextOfferMetadata supportsSecureCoding]
- -[ASCAppOffer initWithID:titles:subtitles:flags:ageRating:metrics:baseBuyParams:metricsBuyParams:additionalHeaders:preflightPackageURL:bundleID:itemName:vendorName:capabilities:]
- -[ASCIconOfferMetadata .cxx_destruct]
- -[ASCIconOfferMetadata animationName]
- -[ASCIconOfferMetadata baseImageName]
- -[ASCIconOfferMetadata description]
- -[ASCIconOfferMetadata encodeWithCoder:]
- -[ASCIconOfferMetadata hash]
- -[ASCIconOfferMetadata imageNameForSize:]
- -[ASCIconOfferMetadata initWithBaseImageName:animationName:]
- -[ASCIconOfferMetadata initWithCoder:]
- -[ASCIconOfferMetadata initWithCoder:].cold.1
- -[ASCIconOfferMetadata initWithCoder:].cold.2
- -[ASCIconOfferMetadata isEqual:]
- -[ASCIconOfferMetadata isIcon]
- -[ASCTextOfferMetadata .cxx_destruct]
- -[ASCTextOfferMetadata description]
- -[ASCTextOfferMetadata encodeWithCoder:]
- -[ASCTextOfferMetadata hash]
- -[ASCTextOfferMetadata initWithCoder:]
- -[ASCTextOfferMetadata initWithCoder:].cold.1
- -[ASCTextOfferMetadata initWithTitle:subtitle:]
- -[ASCTextOfferMetadata isEqual:]
- -[ASCTextOfferMetadata isText]
- -[ASCTextOfferMetadata subtitle]
- -[ASCTextOfferMetadata title]
- OBJC_IVAR_$_ASCIconOfferMetadata._animationName
- OBJC_IVAR_$_ASCIconOfferMetadata._baseImageName
- OBJC_IVAR_$_ASCTextOfferMetadata._subtitle
- OBJC_IVAR_$_ASCTextOfferMetadata._title
- _OBJC_CLASS_$_ASCIconOfferMetadata
- _OBJC_CLASS_$_ASCTextOfferMetadata
- _OBJC_METACLASS_$_ASCIconOfferMetadata
- _OBJC_METACLASS_$_ASCTextOfferMetadata
- __118-[ASCWorkspace(ASCAppLaunchTrampolineWorkspace) openApplicationWithBundleIdentifier:payloadURL:universalLinkRequired:]_block_invoke.cold.2
- __118-[ASCWorkspace(ASCAppLaunchTrampolineWorkspace) openApplicationWithBundleIdentifier:payloadURL:universalLinkRequired:]_block_invoke.cold.3
- __OBJC_$_CLASS_METHODS_ASCIconOfferMetadata
- __OBJC_$_CLASS_METHODS_ASCTextOfferMetadata
- __OBJC_$_INSTANCE_METHODS_ASCIconOfferMetadata
- __OBJC_$_INSTANCE_METHODS_ASCTextOfferMetadata
- __OBJC_$_INSTANCE_VARIABLES_ASCIconOfferMetadata
- __OBJC_$_INSTANCE_VARIABLES_ASCTextOfferMetadata
- __OBJC_$_PROP_LIST_ASCIconOfferMetadata
- __OBJC_$_PROP_LIST_ASCTextOfferMetadata
- __OBJC_CLASS_RO_$_ASCIconOfferMetadata
- __OBJC_CLASS_RO_$_ASCTextOfferMetadata
- __OBJC_METACLASS_RO_$_ASCIconOfferMetadata
- __OBJC_METACLASS_RO_$_ASCTextOfferMetadata
- __block_literal_global.48
- __block_literal_global.56
- __swift_FORCE_LOAD_$_swiftCompression
- __swift_FORCE_LOAD_$_swiftCompression_$_AppStoreComponents
- _objc_claimAutoreleasedReturnValue
- _objc_msgSend$iconMetadataWithImageName:animationName:
- _objc_msgSend$initWithBaseImageName:animationName:
- _objc_msgSend$initWithID:titles:subtitles:flags:ageRating:metrics:baseBuyParams:metricsBuyParams:additionalHeaders:preflightPackageURL:bundleID:itemName:vendorName:capabilities:
- _objc_msgSend$initWithTitle:subtitle:
- _objc_msgSend$isIcon
- _objc_msgSend$isText
- _objc_msgSend$textMetadataWithTitle:subtitle:
- _objc_retainAutoreleaseReturnValue
- _objc_retain_x3
- _objc_retain_x4
- _objc_retain_x5
- _objc_retain_x7
- _objc_retain_x9

```
