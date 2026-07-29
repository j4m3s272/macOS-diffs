## WatchListKit

> `/System/Library/PrivateFrameworks/WatchListKit.framework/Versions/A/WatchListKit`

```diff

-907.30.4.0.0
-  __TEXT.__text: 0x687fc
-  __TEXT.__auth_stubs: 0x640
-  __TEXT.__objc_methlist: 0x6c3c
-  __TEXT.__const: 0x19c
-  __TEXT.__cstring: 0x7310
-  __TEXT.__oslogstring: 0x5935
-  __TEXT.__gcc_except_tab: 0xf48
-  __TEXT.__unwind_info: 0x1bf8
+907.40.30.0.0
+  __TEXT.__text: 0x6a104
+  __TEXT.__auth_stubs: 0x630
+  __TEXT.__objc_methlist: 0x6c74
+  __TEXT.__const: 0x194
+  __TEXT.__cstring: 0x736d
+  __TEXT.__oslogstring: 0x5ab0
+  __TEXT.__gcc_except_tab: 0xf68
+  __TEXT.__unwind_info: 0x1dc8
   __TEXT.__objc_classname: 0x125b
-  __TEXT.__objc_methname: 0xf717
+  __TEXT.__objc_methname: 0xf7ed
   __TEXT.__objc_methtype: 0x1af5
-  __TEXT.__objc_stubs: 0x8f20
-  __DATA_CONST.__got: 0x810
+  __TEXT.__objc_stubs: 0x8fc0
+  __DATA_CONST.__got: 0x820
   __DATA_CONST.__const: 0xc70
   __DATA_CONST.__objc_classlist: 0x548
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x35a0
+  __DATA_CONST.__objc_selrefs: 0x35d0
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x498
   __DATA_CONST.__objc_arraydata: 0x620
-  __AUTH_CONST.__auth_got: 0x330
-  __AUTH_CONST.__const: 0x2820
-  __AUTH_CONST.__cfstring: 0x9e00
-  __AUTH_CONST.__objc_const: 0x110c0
+  __AUTH_CONST.__auth_got: 0x328
+  __AUTH_CONST.__const: 0x2840
+  __AUTH_CONST.__cfstring: 0x9ec0
+  __AUTH_CONST.__objc_const: 0x11120
   __AUTH_CONST.__objc_intobj: 0x360
   __AUTH_CONST.__objc_dictobj: 0x190
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH.__objc_data: 0x19a0
-  __DATA.__objc_ivar: 0xa0c
+  __DATA.__objc_ivar: 0xa14
   __DATA.__data: 0x618
   __DATA.__bss: 0xf8
   __DATA_DIRTY.__objc_data: 0x1b30
   __DATA_DIRTY.__data: 0x8
-  __DATA_DIRTY.__bss: 0x3e0
+  __DATA_DIRTY.__bss: 0x3f0
   __DATA_DIRTY.__common: 0x5
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1AF47505-AACC-3163-9D6E-469C397C860D
-  Functions: 2712
-  Symbols:   7056
+  UUID: 745929C7-0861-3CE0-AC22-85322ADAB7D2
+  Functions: 2725
+  Symbols:   7085
   CStrings:  0
 
Symbols:
+ +[WLKURLBagUtilities utsURLForBagKeyApplyingHostOverrideIfSet:]
+ -[WLKAppLibrary _supportPath]
+ -[WLKChannelDetails appAgeRestrictionRatingValue]
+ -[WLKOfferManager _invalidationHandler]
+ -[WLKPlaybackSummary needsIntentDonation]
+ GCC_except_table12
+ GCC_except_table15
+ GCC_except_table52
+ OBJC_IVAR_$_WLKChannelDetails._appAgeRestrictionRatingValue
+ OBJC_IVAR_$_WLKOfferManager._xpcLock
+ _OBJC_CLASS_$_NSFileHandle
+ _OBJC_CLASS_$_TVASURLSessionManagerObjC
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _WLKFeatureEnablementAdditionalFlags_block_invoke.sparkleEnabledDefaultsValue
+ _WLKFeatureEnablementAdditionalFlags_block_invoke.sparkleOnceToken
+ __30-[WLKOfferManager _connection]_block_invoke.86
+ __31-[WLKOfferManager clearOffers:]_block_invoke.78
+ __31-[WLKOfferManager clearOffers:]_block_invoke.79
+ __42-[WLKOfferManager fetchOffers:completion:]_block_invoke.63
+ __44+[WLKFeatureEnablement tvAppEnabledFeatures]_block_invoke.cold.1
+ __45-[WLKAppLibrary endIgnoringAppLibraryChanges]_block_invoke.23
+ __45-[WLKNetworkRequestOperation _executeRequest]_block_invoke.34
+ __46-[WLKNetworkRequestOperation configureSession]_block_invoke.21
+ __47-[WLKAppLibrary _handleInvalidationWithReason:]_block_invoke.28
+ __58-[WLKOfferManager removeOfferByBadgeId:completionHandler:]_block_invoke.67
+ __58-[WLKOfferManager removeOfferByBadgeId:completionHandler:]_block_invoke.72
+ __58-[WLKOfferManager removeOfferByBadgeId:completionHandler:]_block_invoke.73
+ ___44+[WLKFeatureEnablement tvAppEnabledFeatures]_block_invoke_2
+ ___block_descriptor_48_e8_32bs40w_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e35_v24?0"AMSURLRequest"8"NSError"16l
+ ___block_descriptor_56_e8_32s40s48bs_e59_v32?0"AMSURLRequestEncoder"8"NSURLRequest"16"NSError"24l
+ __block_literal_global.118
+ __block_literal_global.85
+ _objc_msgSend$closeFile
+ _objc_msgSend$defaultSession
+ _objc_msgSend$fileHandleForWritingAtPath:
+ _objc_msgSend$host
+ _objc_msgSend$synchronizeFile
+ _objc_msgSend$utsURLForBagKeyApplyingHostOverrideIfSet:
- GCC_except_table38
- GCC_except_table51
- _WLKNetworkRequestOptionsBypassTVGDPRForFavoritesForNews
- __30-[WLKOfferManager _connection]_block_invoke.82
- __31-[WLKOfferManager clearOffers:]_block_invoke.70
- __31-[WLKOfferManager clearOffers:]_block_invoke.75
- __42-[WLKOfferManager fetchOffers:completion:]_block_invoke.61
- __45-[WLKAppLibrary endIgnoringAppLibraryChanges]_block_invoke.19
- __45-[WLKNetworkRequestOperation _executeRequest]_block_invoke.35
- __46-[WLKNetworkRequestOperation configureSession]_block_invoke.23
- __47-[WLKAppLibrary _handleInvalidationWithReason:]_block_invoke.21
- __58-[WLKOfferManager removeOfferByBadgeId:completionHandler:]_block_invoke.63
- __58-[WLKOfferManager removeOfferByBadgeId:completionHandler:]_block_invoke.64
- __58-[WLKOfferManager removeOfferByBadgeId:completionHandler:]_block_invoke.69
- ___block_descriptor_48_e8_32s40bs_e29_v24?0"NSArray"8"NSError"16l
- ___block_descriptor_56_e8_32s40s48bs_e35_v24?0"AMSURLRequest"8"NSError"16l
- ___block_descriptor_64_e8_32s40s48s56bs_e59_v32?0"AMSURLRequestEncoder"8"NSURLRequest"16"NSError"24l
- __block_literal_global.114
- __block_literal_global.44
- __block_literal_global.81
- _objc_msgSend$setUrlKnownToBeTrusted:
- _objc_retainAutoreleaseReturnValue

```
