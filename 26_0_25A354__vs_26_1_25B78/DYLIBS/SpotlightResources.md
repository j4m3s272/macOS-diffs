## SpotlightResources

> `/System/Library/PrivateFrameworks/SpotlightResources.framework/Versions/A/SpotlightResources`

```diff

-2393.405.0.0.0
-  __TEXT.__text: 0x2da7c
+2400.14.402.0.0
+  __TEXT.__text: 0x2f1fc
   __TEXT.__auth_stubs: 0x590
-  __TEXT.__objc_methlist: 0x1530
+  __TEXT.__objc_methlist: 0x1578
   __TEXT.__const: 0x108
-  __TEXT.__gcc_except_tab: 0xe64
-  __TEXT.__cstring: 0x23b1
-  __TEXT.__oslogstring: 0x1e9a
-  __TEXT.__unwind_info: 0x828
+  __TEXT.__gcc_except_tab: 0xf70
+  __TEXT.__cstring: 0x253d
+  __TEXT.__oslogstring: 0x214e
+  __TEXT.__unwind_info: 0x858
   __TEXT.__objc_classname: 0x207
-  __TEXT.__objc_methname: 0x3561
-  __TEXT.__objc_methtype: 0x614
-  __TEXT.__objc_stubs: 0x3680
+  __TEXT.__objc_methname: 0x3656
+  __TEXT.__objc_methtype: 0x64a
+  __TEXT.__objc_stubs: 0x3760
   __DATA_CONST.__got: 0x248
-  __DATA_CONST.__const: 0x70
+  __DATA_CONST.__const: 0x88
   __DATA_CONST.__objc_classlist: 0xc8
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1000
+  __DATA_CONST.__objc_selrefs: 0x1038
   __DATA_CONST.__objc_superrefs: 0xa0
   __DATA_CONST.__objc_arraydata: 0x990
   __AUTH_CONST.__auth_got: 0x2d8
-  __AUTH_CONST.__const: 0x10d0
-  __AUTH_CONST.__cfstring: 0x47e0
-  __AUTH_CONST.__objc_const: 0x2228
+  __AUTH_CONST.__const: 0x1130
+  __AUTH_CONST.__cfstring: 0x4900
+  __AUTH_CONST.__objc_const: 0x2280
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x140
-  __DATA.__objc_ivar: 0x194
+  __AUTH.__objc_data: 0xf0
+  __DATA.__objc_ivar: 0x19c
   __DATA.__data: 0x180
-  __DATA.__bss: 0x90
-  __DATA_DIRTY.__objc_data: 0x690
+  __DATA.__bss: 0x88
+  __DATA_DIRTY.__objc_data: 0x6e0
   __DATA_DIRTY.__data: 0x258
-  __DATA_DIRTY.__bss: 0x2a0
+  __DATA_DIRTY.__bss: 0x2b8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreSpotlight.framework/Versions/A/CoreSpotlight
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/TrialProto.framework/Versions/A/TrialProto
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7A9BCB66-9FD2-3C84-811B-9F4EFE9D920E
-  Functions: 819
-  Symbols:   1989
+  UUID: 2F6DA8E6-6E33-36B0-8670-0AF7A44F7FF6
+  Functions: 838
+  Symbols:   2026
   CStrings:  0
 
Symbols:
+ +[SRXPCListener handleCommand:info:reply:error:]
+ +[SRXPCListener handleCommand:info:reply:error:].cold.1
+ -[SRAssetBundleCacheEntry onDevice]
+ -[SRAssetBundleCacheEntry onDevice].cold.1
+ -[SRAssetBundleCacheEntry onDevice].cold.2
+ -[SRDefaultsManager requestCatalogUpdate]
+ -[SRDefaultsManager requestCatalogUpdate].cold.1
+ -[SRDefaultsManager requestCatalogUpdate].cold.2
+ -[SRDefaultsManager requestCatalogUpdate].cold.3
+ -[SRDefaultsManager requestCatalogUpdate].cold.4
+ -[SRDefaultsManager requiredAssetsContentVersion]
+ -[SRLanguageConfiguration hasTestAssets]
+ -[SRLanguageConfiguration setHasTestAssets:]
+ -[SRXPCConnection handleReply:completion:]
+ -[SRXPCConnection sendCommand:info:sync:completion:]
+ GCC_except_table0
+ GCC_except_table10
+ GCC_except_table102
+ GCC_except_table106
+ GCC_except_table115
+ GCC_except_table116
+ GCC_except_table130
+ GCC_except_table149
+ GCC_except_table157
+ GCC_except_table162
+ GCC_except_table165
+ GCC_except_table170
+ GCC_except_table175
+ GCC_except_table176
+ GCC_except_table18
+ GCC_except_table19
+ GCC_except_table21
+ GCC_except_table66
+ GCC_except_table7
+ OBJC_IVAR_$_SRDefaultsManager._requiredAssetsContentVersion
+ OBJC_IVAR_$_SRLanguageConfiguration._hasTestAssets
+ SRAreAssetsAvailableForLocale.availableLangs
+ _CFAbsoluteTimeGetCurrent
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _SRAssetAvailabilityString
+ __34+[SRTrialCommand runTrialCommand:]_block_invoke.234
+ __34+[SRTrialCommand runTrialCommand:]_block_invoke_2.235
+ __51-[SRDefaultsManager loadDefaultsFromDefaultAssets:]_block_invoke.418
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.592
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.593
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.593.cold.1
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.596
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.596.cold.1
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke_3.cold.1
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke_4.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.467
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.474
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.474.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.475
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.484
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.485
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.485.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.486
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.486.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.468
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.476
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.500.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.500.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.500.cold.3
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.503.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.503.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.508.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.509.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.509.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.510
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.511
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.511.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514.cold.3
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514.cold.4
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.515
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.515.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.519
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.519.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.519.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.523
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.523.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.524
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.524.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.527
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.527.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.527.cold.2
+ __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.440
+ __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.440.cold.1
+ __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.441
+ __OBJC_$_PROP_LIST_SRLanguageConfiguration
+ __SRAreAssetsAvailableForLocale_block_invoke.cold.1
+ __SRIsAssetAvailable_block_invoke.cold.1
+ ___41-[SRDefaultsManager requestCatalogUpdate]_block_invoke
+ ___52-[SRXPCConnection sendCommand:info:sync:completion:]_block_invoke
+ ___SRAreAssetsAvailableForLocale_block_invoke
+ ___SRIsAssetAvailable_block_invoke
+ ___block_descriptor_40_e8_32bs_e45_v24?0"NSObject<OS_xpc_object>"8"NSError"16l
+ ___block_descriptor_40_e8_32r_e45_v24?0"NSObject<OS_xpc_object>"8"NSError"16l
+ ___block_descriptor_40_e8_32s_e20_v24?0q8"NSError"16l
+ ___block_descriptor_56_e8_32s40bs_e33_v16?0"NSObject<OS_xpc_object>"8l
+ ___block_descriptor_97_e8_32s40s48s56s64s72s80bs88w_e5_v8?0l
+ ___copy_helper_block_e8_32s40b
+ ___copy_helper_block_e8_32s40s48s56s64s72s80b88w
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88w
+ _objc_msgSend$fetchAssetUpdateStatusForQuery:callback:
+ _objc_msgSend$handleCommand:info:reply:error:
+ _objc_msgSend$handleReply:completion:
+ _objc_msgSend$onDevice
+ _objc_msgSend$requestCatalogUpdate
+ _objc_msgSend$requiredAssetsContentVersion
+ _objc_msgSend$sendCommand:info:sync:completion:
+ _objc_msgSend$setHasTestAssets:
+ requestCatalogUpdate.lastUpdate
- -[SRAssetBundleCacheEntry makeResultWithBundleVersion:path:loaded:].cold.3
- -[SRAssetBundleCacheEntry makeResultWithBundleVersion:path:loaded:].cold.4
- -[SRXPCConnection sendMessage:sync:completion:]
- GCC_except_table100
- GCC_except_table101
- GCC_except_table104
- GCC_except_table113
- GCC_except_table114
- GCC_except_table128
- GCC_except_table13
- GCC_except_table14
- GCC_except_table143
- GCC_except_table151
- GCC_except_table16
- GCC_except_table160
- GCC_except_table163
- GCC_except_table166
- GCC_except_table171
- GCC_except_table172
- GCC_except_table6
- GCC_except_table65
- __34+[SRTrialCommand runTrialCommand:]_block_invoke.211
- __34+[SRTrialCommand runTrialCommand:]_block_invoke_2.212
- __51-[SRDefaultsManager loadDefaultsFromDefaultAssets:]_block_invoke.415
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.585
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.586
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.586.cold.1
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.589
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.589.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.464
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.471
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.471.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.472
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.481
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.482
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.482.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.483
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.483.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.465
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.473
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.493
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.493.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.493.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.493.cold.3
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.494
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.496
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.496.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.496.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.501.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.502
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.502.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.502.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.504
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.504.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.507.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.507.cold.3
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.507.cold.4
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.513
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.517
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.517.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.520.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.520.cold.2
- __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.437
- __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.437.cold.1
- __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.438
- ___47-[SRXPCConnection sendMessage:sync:completion:]_block_invoke
- ___block_descriptor_48_e8_32bs40r_e33_v16?0"NSObject<OS_xpc_object>"8l
- ___block_descriptor_48_e8_32bs_e33_v16?0"NSObject<OS_xpc_object>"8l
- ___block_descriptor_89_e8_32s40s48s56s64s72bs80w_e5_v8?0l
- ___copy_helper_block_e8_32b40r
- ___copy_helper_block_e8_32s40s48s56s64s72b80w
- ___destroy_helper_block_e8_32s40s48s56s64s72s80w
- _objc_msgSend$sendMessage:sync:completion:
- _xpc_dictionary_get_array
- deliveryTypeString.cold.1

```
