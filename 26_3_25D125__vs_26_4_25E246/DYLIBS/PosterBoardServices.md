## PosterBoardServices

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterBoardServices.framework/Versions/A/PosterBoardServices`

```diff

-304.3.7.0.0
-  __TEXT.__text: 0x4ab20
-  __TEXT.__auth_stubs: 0xae0
-  __TEXT.__objc_methlist: 0x3a8c
+304.4.14.0.0
+  __TEXT.__text: 0x49bd4
+  __TEXT.__auth_stubs: 0xa70
+  __TEXT.__objc_methlist: 0x3a84
   __TEXT.__const: 0x140
-  __TEXT.__cstring: 0x49be
-  __TEXT.__gcc_except_tab: 0x958
+  __TEXT.__cstring: 0x48ea
+  __TEXT.__gcc_except_tab: 0x80c
   __TEXT.__oslogstring: 0x2759
   __TEXT.__dlopen_cstrs: 0x2a6
-  __TEXT.__unwind_info: 0x1030
+  __TEXT.__unwind_info: 0x10c8
   __TEXT.__objc_classname: 0x88f
-  __TEXT.__objc_methname: 0xa4db
-  __TEXT.__objc_methtype: 0x1c2e
-  __TEXT.__objc_stubs: 0x57c0
-  __DATA_CONST.__got: 0x448
-  __DATA_CONST.__const: 0x1190
+  __TEXT.__objc_methname: 0xa3bb
+  __TEXT.__objc_methtype: 0x1bc3
+  __TEXT.__objc_stubs: 0x57a0
+  __DATA_CONST.__got: 0x440
+  __DATA_CONST.__const: 0x1168
   __DATA_CONST.__objc_classlist: 0x218
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1e00
+  __DATA_CONST.__objc_selrefs: 0x1df8
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x1d0
-  __AUTH_CONST.__auth_got: 0x580
+  __AUTH_CONST.__auth_got: 0x548
   __AUTH_CONST.__const: 0x340
-  __AUTH_CONST.__cfstring: 0x3760
-  __AUTH_CONST.__objc_const: 0xc098
+  __AUTH_CONST.__cfstring: 0x3740
+  __AUTH_CONST.__objc_const: 0xc0a8
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0xbe0
-  __DATA.__objc_ivar: 0x42c
+  __AUTH.__objc_data: 0xaf0
+  __DATA.__objc_ivar: 0x434
   __DATA.__data: 0x5c0
   __DATA.__bss: 0xa8
-  __DATA_DIRTY.__objc_data: 0x910
+  __DATA_DIRTY.__objc_data: 0xa00
   __DATA_DIRTY.__bss: 0x98
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: DAFEC1C8-235F-38A8-984D-B6A37AF2D63B
-  Functions: 1692
-  Symbols:   4187
+  UUID: 958DF168-75E3-38B5-85DA-D76FC6B18659
+  Functions: 1733
+  Symbols:   4256
   CStrings:  0
 
Symbols:
+ -[PRSPosterArchiver abortWithMessage:]
+ -[PRSPosterArchiver initWithPFPosterArchiver:]
+ -[PRSPosterArchiver processDisallowsAppleArchive]
+ -[PRSPosterGalleryItemOptions initWithModularComplications:modularLandscapeComplications:inlineComplication:allowsSystemSuggestedComplications:allowsSystemSuggestedComplicationsInLandscape:featuredConfidenceLevel:displayNameLocalizationKey:spokenNameLocalizationKey:descriptiveTextLocalizationKey:hero:shouldShowAsShuffleStack:photoSubtype:focus:onlyEligibleForMadeForFocusSection:isOffloaded:]
+ -[PRSPosterGalleryItemOptions isOffloaded]
+ -[PRSPosterGalleryItemOptions optionsBySettingIsOffloaded:]
+ -[PRSPosterIconConfiguration initWithPoster:type:variant:accentColor:size:]
+ -[PRSPosterIconConfiguration size]
+ OBJC_IVAR_$_PRSPosterGalleryItemOptions._isOffloaded
+ OBJC_IVAR_$_PRSPosterIconConfiguration._size
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ ___39-[PRSPosterGalleryItemOptions isEqual:]_block_invoke_15
+ _objc_msgSend$abortWithMessage:
+ _objc_msgSend$initWithFileManager:unarchivingContainerURL:
+ _objc_msgSend$initWithModularComplications:modularLandscapeComplications:inlineComplication:allowsSystemSuggestedComplications:allowsSystemSuggestedComplicationsInLandscape:featuredConfidenceLevel:displayNameLocalizationKey:spokenNameLocalizationKey:descriptiveTextLocalizationKey:hero:shouldShowAsShuffleStack:photoSubtype:focus:onlyEligibleForMadeForFocusSection:isOffloaded:
+ _objc_msgSend$initWithPoster:type:variant:accentColor:size:
+ _objc_msgSend$processDisallowsAppleArchive
+ _objc_msgSend$size
- -[PRSPosterArchiver initWithFileManager:processHandle:]
- -[PRSPosterArchiver initWithFileManager:processHandle:unarchivingContainerURL:]
- -[PRSPosterGalleryItemOptions initWithModularComplications:modularLandscapeComplications:inlineComplication:allowsSystemSuggestedComplications:allowsSystemSuggestedComplicationsInLandscape:featuredConfidenceLevel:displayNameLocalizationKey:spokenNameLocalizationKey:descriptiveTextLocalizationKey:hero:shouldShowAsShuffleStack:photoSubtype:focus:onlyEligibleForMadeForFocusSection:]
- -[PRSPosterIconConfiguration initWithPoster:type:variant:accentColor:]
- -[PRSServer augmentDownloadablePosterMetadataForApp:sandboxExtendedBundleURL:bundleIdentifierOverride:completion:]
- -[PRSServer fetchExtensionAuditTokenWithError:]
- -[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:]
- -[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:].cold.1
- -[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:].cold.2
- -[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:].cold.3
- _OBJC_CLASS_$_PFSandboxExtendedURL
- __100-[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:]_block_invoke.cold.1
- ___100-[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:]_block_invoke
- ___block_descriptor_56_e8_32s40bs_e27_v24?0"NSURL"8"NSError"16ls32l8s40l8
- __block_literal_global.35
- _objc_claimAutoreleasedReturnValue
- _objc_msgSend$augmentDownloadablePosterMetadataForApp:sandboxExtendedBundleURL:bundleIdentifierOverride:completion:
- _objc_msgSend$fetchExtensionAuditTokenWithError:
- _objc_msgSend$initWithFileManager:processHandle:unarchivingContainerURL:
- _objc_msgSend$initWithModularComplications:modularLandscapeComplications:inlineComplication:allowsSystemSuggestedComplications:allowsSystemSuggestedComplicationsInLandscape:featuredConfidenceLevel:displayNameLocalizationKey:spokenNameLocalizationKey:descriptiveTextLocalizationKey:hero:shouldShowAsShuffleStack:photoSubtype:focus:onlyEligibleForMadeForFocusSection:
- _objc_msgSend$initWithPoster:type:variant:accentColor:
- _objc_msgSend$sandboxExtendedURLForURL:options:auditToken:error:
- _objc_msgSend$server:augmentDownloadablePosterMetadataForApp:sandboxExtendedBundleURL:bundleIdentifierOverride:completion:
- _objc_retainAutoreleaseReturnValue
- _objc_retain_x10
- _objc_retain_x3
- _objc_retain_x4
- _objc_retain_x5
- _objc_retain_x6

```
