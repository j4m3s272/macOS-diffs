## PosterBoardServices

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterBoardServices.framework/Versions/A/PosterBoardServices`

```diff

-304.2.6.0.0
-  __TEXT.__text: 0x49558
-  __TEXT.__auth_stubs: 0xaf0
-  __TEXT.__objc_methlist: 0x3a14
+304.3.7.0.0
+  __TEXT.__text: 0x4ab20
+  __TEXT.__auth_stubs: 0xae0
+  __TEXT.__objc_methlist: 0x3a8c
   __TEXT.__const: 0x140
-  __TEXT.__cstring: 0x47aa
-  __TEXT.__gcc_except_tab: 0x90c
-  __TEXT.__oslogstring: 0x2867
-  __TEXT.__dlopen_cstrs: 0x244
-  __TEXT.__unwind_info: 0xfd0
+  __TEXT.__cstring: 0x49be
+  __TEXT.__gcc_except_tab: 0x958
+  __TEXT.__oslogstring: 0x2759
+  __TEXT.__dlopen_cstrs: 0x2a6
+  __TEXT.__unwind_info: 0x1030
   __TEXT.__objc_classname: 0x88f
-  __TEXT.__objc_methname: 0xa135
-  __TEXT.__objc_methtype: 0x1b67
-  __TEXT.__objc_stubs: 0x5680
-  __DATA_CONST.__got: 0x438
-  __DATA_CONST.__const: 0x1128
+  __TEXT.__objc_methname: 0xa4db
+  __TEXT.__objc_methtype: 0x1c2e
+  __TEXT.__objc_stubs: 0x57c0
+  __DATA_CONST.__got: 0x448
+  __DATA_CONST.__const: 0x1190
   __DATA_CONST.__objc_classlist: 0x218
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1d98
+  __DATA_CONST.__objc_selrefs: 0x1e00
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x1d0
-  __AUTH_CONST.__auth_got: 0x588
+  __AUTH_CONST.__auth_got: 0x580
   __AUTH_CONST.__const: 0x340
-  __AUTH_CONST.__cfstring: 0x3700
-  __AUTH_CONST.__objc_const: 0xbff0
+  __AUTH_CONST.__cfstring: 0x3760
+  __AUTH_CONST.__objc_const: 0xc098
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0xbe0
-  __DATA.__objc_ivar: 0x428
+  __DATA.__objc_ivar: 0x42c
   __DATA.__data: 0x5c0
-  __DATA.__bss: 0x98
+  __DATA.__bss: 0xa8
   __DATA_DIRTY.__objc_data: 0x910
-  __DATA_DIRTY.__bss: 0x88
+  __DATA_DIRTY.__bss: 0x98
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /System/Library/PrivateFrameworks/UserManagement.framework/Versions/A/UserManagement
   - /System/Library/PrivateFrameworks/VoiceShortcutClient.framework/Versions/A/VoiceShortcutClient
-  - /System/iOSSupport/System/Library/PrivateFrameworks/PosterUIFoundation.framework/Versions/A/PosterUIFoundation
   - /usr/lib/libAppleArchive.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 8B829CD7-9662-3C27-82FE-9EA640472789
-  Functions: 1668
-  Symbols:   4139
+  UUID: DAFEC1C8-235F-38A8-984D-B6A37AF2D63B
+  Functions: 1692
+  Symbols:   4187
   CStrings:  0
 
Symbols:
+ -[PRSPosterGallerySection associatedAppBundleIdentifier]
+ -[PRSPosterGallerySection initWithType:localizedTitle:localizedSubtitle:localizedDescriptiveText:associatedAppBundleIdentifier:symbolImageName:symbolColorName:unityDescription:items:]
+ -[PRSServer augmentDownloadablePosterMetadataForApp:sandboxExtendedBundleURL:bundleIdentifierOverride:completion:]
+ -[PRSServer fetchAvailableExtensionIdentifiers:]
+ -[PRSServer fetchExtensionAuditTokenWithError:]
+ -[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:]
+ -[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:].cold.1
+ -[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:].cold.2
+ -[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:].cold.3
+ -[PRSService fetchAvailableExtensionIdentifiers:]
+ -[PRSService fetchAvailableExtensionIdentifiers:].cold.1
+ GCC_except_table11
+ GCC_except_table25
+ GCC_except_table26
+ OBJC_IVAR_$_PRSPosterGallerySection._associatedAppBundleIdentifier
+ _OBJC_CLASS_$_CHSExtensionIdentity
+ _OBJC_CLASS_$_CHSWidget
+ _OBJC_CLASS_$_PFPosterExtensionProvider
+ _OBJC_CLASS_$_PFSandboxExtendedURL
+ __100-[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:]_block_invoke.cold.1
+ __49-[PRSService fetchAvailableExtensionIdentifiers:]_block_invoke.cold.1
+ __64-[PRSService _selectConfigurationAndRefreshSnapshot:completion:]_block_invoke.141
+ __64-[PRSService _selectConfigurationAndRefreshSnapshot:completion:]_block_invoke.141.cold.1
+ __77-[PRSService createAndSelectLegacyPosterConfigurationIfNeededWithCompletion:]_block_invoke.137
+ __77-[PRSService createAndSelectLegacyPosterConfigurationIfNeededWithCompletion:]_block_invoke.139
+ ___100-[PRSService augmentDownloadablePosterMetadataForApp:bundleURL:bundleIdentifierOverride:completion:]_block_invoke
+ ___35-[PRSPosterGallerySection isEqual:]_block_invoke_9
+ ___49-[PRSService fetchAvailableExtensionIdentifiers:]_block_invoke
+ ___block_descriptor_56_e8_32s40bs_e27_v24?0"NSSet"8"NSError"16ls32l8s40l8
+ ___block_descriptor_56_e8_32s40bs_e27_v24?0"NSURL"8"NSError"16ls32l8s40l8
+ ___getPUIIOSurfaceFromCGImageSymbolLoc_block_invoke
+ ___getPUIImageEncoderErrorDomainSymbolLoc_block_invoke
+ ___getPUIImageOnDiskFormatClass_block_invoke
+ __getPUIImageOnDiskFormatClass_block_invoke.cold.1
+ _getPUIImageEncoderErrorDomain
+ _objc_msgSend$augmentDownloadablePosterMetadataForApp:sandboxExtendedBundleURL:bundleIdentifierOverride:completion:
+ _objc_msgSend$fetchAvailableExtensionIdentifiers:
+ _objc_msgSend$fetchExtensionAuditTokenWithError:
+ _objc_msgSend$initWithExtensionBundleIdentifier:containerBundleIdentifier:deviceIdentifier:
+ _objc_msgSend$initWithExtensionIdentity:kind:family:intent:activityIdentifier:
+ _objc_msgSend$initWithType:localizedTitle:localizedSubtitle:localizedDescriptiveText:associatedAppBundleIdentifier:symbolImageName:symbolColorName:unityDescription:items:
+ _objc_msgSend$intentReference
+ _objc_msgSend$newBundleIdentifierForOldBundleIdentifier:
+ _objc_msgSend$sandboxExtendedURLForURL:options:auditToken:error:
+ _objc_msgSend$server:augmentDownloadablePosterMetadataForApp:sandboxExtendedBundleURL:bundleIdentifierOverride:completion:
+ _objc_msgSend$server:fetchAvailableExtensionIdentifiers:
+ _soft_PUIIOSurfaceFromCGImage
+ getPUIIOSurfaceFromCGImageSymbolLoc.ptr
+ getPUIImageEncoderErrorDomain.cold.1
+ getPUIImageEncoderErrorDomainSymbolLoc.ptr
+ getPUIImageOnDiskFormatClass.softClass
+ soft_PUIIOSurfaceFromCGImage.cold.1
- +[PRSPosterConfiguration decodeFromPersistableRepresentation:expectedContainerIdentifier:error:].cold.3
- _OBJC_CLASS_$_PUIImageOnDiskFormat
- _PUIIOSurfaceFromCGImage
- _PUIImageEncoderErrorDomain
- __64-[PRSService _selectConfigurationAndRefreshSnapshot:completion:]_block_invoke.140
- __64-[PRSService _selectConfigurationAndRefreshSnapshot:completion:]_block_invoke.140.cold.1
- __77-[PRSService createAndSelectLegacyPosterConfigurationIfNeededWithCompletion:]_block_invoke.136
- __77-[PRSService createAndSelectLegacyPosterConfigurationIfNeededWithCompletion:]_block_invoke.138
- _objc_msgSend$initWithType:localizedTitle:localizedSubtitle:localizedDescriptiveText:symbolImageName:symbolColorName:unityDescription:items:

```
