## PosterBoardServices

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterBoardServices.framework/Versions/A/PosterBoardServices`

```diff

-304.1.3.400.0
-  __TEXT.__text: 0x48a94
+304.2.6.0.0
+  __TEXT.__text: 0x49558
   __TEXT.__auth_stubs: 0xaf0
-  __TEXT.__objc_methlist: 0x391c
+  __TEXT.__objc_methlist: 0x3a14
   __TEXT.__const: 0x140
-  __TEXT.__cstring: 0x4739
+  __TEXT.__cstring: 0x47aa
   __TEXT.__gcc_except_tab: 0x90c
   __TEXT.__oslogstring: 0x2867
   __TEXT.__dlopen_cstrs: 0x244
-  __TEXT.__unwind_info: 0xf98
-  __TEXT.__objc_classname: 0x874
-  __TEXT.__objc_methname: 0x9e49
-  __TEXT.__objc_methtype: 0x1ac0
-  __TEXT.__objc_stubs: 0x55c0
+  __TEXT.__unwind_info: 0xfd0
+  __TEXT.__objc_classname: 0x88f
+  __TEXT.__objc_methname: 0xa135
+  __TEXT.__objc_methtype: 0x1b67
+  __TEXT.__objc_stubs: 0x5680
   __DATA_CONST.__got: 0x438
   __DATA_CONST.__const: 0x1128
-  __DATA_CONST.__objc_classlist: 0x210
+  __DATA_CONST.__objc_classlist: 0x218
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1d58
+  __DATA_CONST.__objc_selrefs: 0x1d98
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x1c8
+  __DATA_CONST.__objc_superrefs: 0x1d0
   __AUTH_CONST.__auth_got: 0x588
   __AUTH_CONST.__const: 0x340
-  __AUTH_CONST.__cfstring: 0x3680
-  __AUTH_CONST.__objc_const: 0xbd68
+  __AUTH_CONST.__cfstring: 0x3700
+  __AUTH_CONST.__objc_const: 0xbff0
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0xb90
-  __DATA.__objc_ivar: 0x414
+  __AUTH.__objc_data: 0xbe0
+  __DATA.__objc_ivar: 0x428
   __DATA.__data: 0x5c0
   __DATA.__bss: 0x98
   __DATA_DIRTY.__objc_data: 0x910

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3CDC632F-E544-3F0E-85FB-CCFCF4C42B30
-  Functions: 1647
-  Symbols:   4090
+  UUID: 8B829CD7-9662-3C27-82FE-9EA640472789
+  Functions: 1668
+  Symbols:   4139
   CStrings:  0
 
Symbols:
+ +[PRSPosterIconConfiguration new]
+ +[PRSPosterIconConfiguration supportsSecureCoding]
+ -[PRSPosterGalleryItem containerBundleIdentifier]
+ -[PRSPosterGalleryItem initWithIdentifier:descriptorIdentifier:extensionBundleIdentifier:containerBundleIdentifier:displayNameLocalizationKey:spokenNameLocalizationKey:descriptiveTextLocalizationKey:localizedDisplayName:localizedSubtitle:titleFontName:titleColor:subtitleComplication:layoutType:modeSemanticType:modeUUID:complications:landscapeComplications:blankTemplate:shouldShowAsShuffleStack:source:]
+ -[PRSPosterIconConfiguration .cxx_destruct]
+ -[PRSPosterIconConfiguration accentColor]
+ -[PRSPosterIconConfiguration description]
+ -[PRSPosterIconConfiguration encodeWithCoder:]
+ -[PRSPosterIconConfiguration hash]
+ -[PRSPosterIconConfiguration initWithCoder:]
+ -[PRSPosterIconConfiguration initWithPoster:type:variant:accentColor:]
+ -[PRSPosterIconConfiguration init]
+ -[PRSPosterIconConfiguration isEqualToPosterIconConfiguration:]
+ -[PRSPosterIconConfiguration posterConfiguration]
+ -[PRSPosterIconConfiguration type]
+ -[PRSPosterIconConfiguration variant]
+ -[PRSServer fetchLockScreenHomeScreenColorConfigurations:]
+ -[PRSService fetchLockScreenHomeScreenColorConfigurations:]
+ -[PRSService fetchLockScreenHomeScreenColorConfigurations:].cold.1
+ OBJC_IVAR_$_PRSPosterGalleryItem._containerBundleIdentifier
+ OBJC_IVAR_$_PRSPosterIconConfiguration._accentColor
+ OBJC_IVAR_$_PRSPosterIconConfiguration._posterConfiguration
+ OBJC_IVAR_$_PRSPosterIconConfiguration._type
+ OBJC_IVAR_$_PRSPosterIconConfiguration._variant
+ _OBJC_CLASS_$_PRSPosterIconConfiguration
+ _OBJC_METACLASS_$_PRSPosterIconConfiguration
+ __59-[PRSService fetchLockScreenHomeScreenColorConfigurations:]_block_invoke.cold.1
+ __OBJC_$_CLASS_METHODS_PRSPosterIconConfiguration
+ __OBJC_$_CLASS_PROP_LIST_PRSPosterIconConfiguration
+ __OBJC_$_INSTANCE_METHODS_PRSPosterIconConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_PRSPosterIconConfiguration
+ __OBJC_$_PROP_LIST_PRSPosterIconConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_PRSPosterIconConfiguration
+ __OBJC_CLASS_RO_$_PRSPosterIconConfiguration
+ __OBJC_METACLASS_RO_$_PRSPosterIconConfiguration
+ ___32-[PRSPosterGalleryItem isEqual:]_block_invoke_20
+ ___59-[PRSService fetchLockScreenHomeScreenColorConfigurations:]_block_invoke
+ _objc_msgSend$accentColor
+ _objc_msgSend$doesNotRecognizeSelector:
+ _objc_msgSend$fetchLockScreenHomeScreenColorConfigurations:
+ _objc_msgSend$initWithIdentifier:descriptorIdentifier:extensionBundleIdentifier:containerBundleIdentifier:displayNameLocalizationKey:spokenNameLocalizationKey:descriptiveTextLocalizationKey:localizedDisplayName:localizedSubtitle:titleFontName:titleColor:subtitleComplication:layoutType:modeSemanticType:modeUUID:complications:landscapeComplications:blankTemplate:shouldShowAsShuffleStack:source:
+ _objc_msgSend$initWithPoster:type:variant:accentColor:
+ _objc_msgSend$posterConfiguration
+ _objc_msgSend$server:fetchLockScreenHomeScreenColorConfigurations:
- _objc_msgSend$initWithIdentifier:descriptorIdentifier:extensionBundleIdentifier:displayNameLocalizationKey:spokenNameLocalizationKey:descriptiveTextLocalizationKey:localizedDisplayName:localizedSubtitle:titleFontName:titleColor:subtitleComplication:layoutType:modeSemanticType:modeUUID:complications:landscapeComplications:blankTemplate:shouldShowAsShuffleStack:source:

```
