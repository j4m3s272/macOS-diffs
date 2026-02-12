## AppStoreDaemon

> `/System/Library/PrivateFrameworks/AppStoreDaemon.framework/Versions/A/AppStoreDaemon`

```diff

-12.1.17.0.0
-  __TEXT.__text: 0x5d1b4
+12.2.14.1.1
+  __TEXT.__text: 0x5dadc
   __TEXT.__auth_stubs: 0x6f0
-  __TEXT.__objc_methlist: 0x8ce4
+  __TEXT.__objc_methlist: 0x8dbc
   __TEXT.__const: 0x1c8
-  __TEXT.__cstring: 0xf55a
+  __TEXT.__cstring: 0xf564
   __TEXT.__swift5_typeref: 0xe
   __TEXT.__constg_swiftt: 0x28
   __TEXT.__swift5_reflstr: 0x21

   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_types: 0x4
   __TEXT.__gcc_except_tab: 0xbb4
-  __TEXT.__oslogstring: 0x299c
-  __TEXT.__unwind_info: 0x1bb8
+  __TEXT.__oslogstring: 0x2af6
+  __TEXT.__unwind_info: 0x1bd0
   __TEXT.__objc_classname: 0x13b1
-  __TEXT.__objc_methname: 0x11827
-  __TEXT.__objc_methtype: 0x2cf9
-  __TEXT.__objc_stubs: 0x5d20
+  __TEXT.__objc_methname: 0x11b2c
+  __TEXT.__objc_methtype: 0x2d3d
+  __TEXT.__objc_stubs: 0x5d60
   __DATA_CONST.__got: 0x410
   __DATA_CONST.__const: 0x3b0
   __DATA_CONST.__objc_classlist: 0x510
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x160
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3970
+  __DATA_CONST.__objc_selrefs: 0x39c8
   __DATA_CONST.__objc_protorefs: 0xc8
   __DATA_CONST.__objc_superrefs: 0x280
   __DATA_CONST.__objc_arraydata: 0x30
   __AUTH_CONST.__auth_got: 0x388
   __AUTH_CONST.__auth_ptr: 0x58
-  __AUTH_CONST.__const: 0x2160
-  __AUTH_CONST.__cfstring: 0x4320
-  __AUTH_CONST.__objc_const: 0x12678
+  __AUTH_CONST.__const: 0x21f0
+  __AUTH_CONST.__cfstring: 0x4380
+  __AUTH_CONST.__objc_const: 0x12800
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x14f0
-  __DATA.__objc_ivar: 0xc50
+  __DATA.__objc_ivar: 0xc70
   __DATA.__data: 0x1098
   __DATA.__bss: 0x188
   __DATA_DIRTY.__objc_ivar: 0x8c

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 64F0F728-776D-38E4-BE14-628B3FB246A8
-  Functions: 3433
-  Symbols:   7049
+  UUID: 5080F5D8-CE78-3C98-A2BE-CF2BAD924A34
+  Functions: 3454
+  Symbols:   7083
   CStrings:  0
 
Symbols:
+ -[ASDAppCapabilityMetadata isCustomBrowserEngineApp]
+ -[ASDAppCapabilityMetadata setIsCustomBrowserEngineApp:]
+ -[ASDAppCapabilityMetadata setSupportsAlternativeAppDistribution:]
+ -[ASDAppCapabilityMetadata setUsesNonWebKitBrowserEngines:]
+ -[ASDAppCapabilityMetadata setUsesNonWebKitBrowserEnginesAsSteward:]
+ -[ASDAppCapabilityMetadata supportsAlternativeAppDistribution]
+ -[ASDAppCapabilityMetadata usesNonWebKitBrowserEnginesAsSteward]
+ -[ASDAppCapabilityMetadata usesNonWebKitBrowserEngines]
+ -[ASDAppStoreService revokeAppConsentForAccountID:itemID:account:completionBlock:]
+ -[ASDPurchaseHistoryApp hasAnyVersionThatRunsOnIntel]
+ -[ASDPurchaseHistoryApp setHasAnyVersionThatRunsOnIntel:]
+ -[ASDSystemAppMetadata ageRatingValue]
+ -[ASDSystemAppMetadata isDefaultBrowser]
+ -[ASDSystemAppMetadata setAgeRatingValue:]
+ -[ASDSystemAppMetadata setIsDefaultBrowser:]
+ -[ASDSystemAppMetadata setShouldAskForRatingException:]
+ -[ASDSystemAppMetadata shouldAskForRatingException]
+ OBJC_IVAR_$_ASDAppCapabilityMetadata._isCustomBrowserEngineApp
+ OBJC_IVAR_$_ASDAppCapabilityMetadata._supportsAlternativeAppDistribution
+ OBJC_IVAR_$_ASDAppCapabilityMetadata._usesNonWebKitBrowserEngines
+ OBJC_IVAR_$_ASDAppCapabilityMetadata._usesNonWebKitBrowserEnginesAsSteward
+ OBJC_IVAR_$_ASDPurchaseHistoryApp._hasAnyVersionThatRunsOnIntel
+ OBJC_IVAR_$_ASDSystemAppMetadata._ageRatingValue
+ OBJC_IVAR_$_ASDSystemAppMetadata._isDefaultBrowser
+ OBJC_IVAR_$_ASDSystemAppMetadata._shouldAskForRatingException
+ __75-[ASDAppStoreService _handleNotificationRefresh:addedBadges:removedBadges:]_block_invoke.86
+ __75-[ASDAppStoreService _handleNotificationRefresh:addedBadges:removedBadges:]_block_invoke.89
+ __82-[ASDAppStoreService revokeAppConsentForAccountID:itemID:account:completionBlock:]_block_invoke.53
+ __82-[ASDAppStoreService revokeAppConsentForAccountID:itemID:account:completionBlock:]_block_invoke.54
+ ___82-[ASDAppStoreService revokeAppConsentForAccountID:itemID:account:completionBlock:]_block_invoke
+ ___82-[ASDAppStoreService revokeAppConsentForAccountID:itemID:account:completionBlock:]_block_invoke_2
+ ___block_descriptor_64_e8_32s40s48s56bs_e20_v20?0B8"NSError"12l
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e70_v24?0"<ASDAppStoreServiceProtocol><NSXPCProxyCreating>"8"NSError"16l
+ ___block_descriptor_73_e8_32s40s48s56s64bs_e5_v8?0l
+ _objc_msgSend$hasAnyVersionThatRunsOnIntel
+ _objc_msgSend$revokeAppConsentForAccountID:itemID:account:completionHandler:
- __75-[ASDAppStoreService _handleNotificationRefresh:addedBadges:removedBadges:]_block_invoke.77
- __75-[ASDAppStoreService _handleNotificationRefresh:addedBadges:removedBadges:]_block_invoke.80

```
