## SpotlightResources

> `/System/Library/PrivateFrameworks/SpotlightResources.framework/Versions/A/SpotlightResources`

```diff

-2400.22.400.0.0
-  __TEXT.__text: 0x2f3e8
-  __TEXT.__auth_stubs: 0x5a0
-  __TEXT.__objc_methlist: 0x1598
-  __TEXT.__const: 0x108
-  __TEXT.__gcc_except_tab: 0xf70
-  __TEXT.__cstring: 0x2540
-  __TEXT.__oslogstring: 0x216f
-  __TEXT.__unwind_info: 0x868
-  __TEXT.__objc_classname: 0x207
-  __TEXT.__objc_methname: 0x3699
-  __TEXT.__objc_methtype: 0x64a
-  __TEXT.__objc_stubs: 0x3760
+2418.4.13.404.0
+  __TEXT.__text: 0x2fe20
+  __TEXT.__auth_stubs: 0x630
+  __TEXT.__objc_methlist: 0x1600
+  __TEXT.__const: 0x118
+  __TEXT.__gcc_except_tab: 0xe54
+  __TEXT.__cstring: 0x25f4
+  __TEXT.__oslogstring: 0x21ce
+  __TEXT.__unwind_info: 0x958
+  __TEXT.__objc_classname: 0x208
+  __TEXT.__objc_methname: 0x37ee
+  __TEXT.__objc_methtype: 0x669
+  __TEXT.__objc_stubs: 0x3820
   __DATA_CONST.__got: 0x248
   __DATA_CONST.__const: 0x88
   __DATA_CONST.__objc_classlist: 0xc8
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1050
+  __DATA_CONST.__objc_selrefs: 0x1090
   __DATA_CONST.__objc_superrefs: 0xa0
   __DATA_CONST.__objc_arraydata: 0x990
-  __AUTH_CONST.__auth_got: 0x2e0
-  __AUTH_CONST.__const: 0x1130
-  __AUTH_CONST.__cfstring: 0x4920
-  __AUTH_CONST.__objc_const: 0x2280
+  __AUTH_CONST.__auth_got: 0x328
+  __AUTH_CONST.__const: 0x1250
+  __AUTH_CONST.__cfstring: 0x49c0
+  __AUTH_CONST.__objc_const: 0x2300
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH.__objc_data: 0xf0
-  __DATA.__objc_ivar: 0x19c
+  __DATA.__objc_ivar: 0x1ac
   __DATA.__data: 0x180
-  __DATA.__bss: 0x88
+  __DATA.__bss: 0x68
   __DATA_DIRTY.__objc_data: 0x6e0
   __DATA_DIRTY.__data: 0x258
-  __DATA_DIRTY.__bss: 0x2b8
+  __DATA_DIRTY.__bss: 0x2d8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreSpotlight.framework/Versions/A/CoreSpotlight
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/TrialProto.framework/Versions/A/TrialProto
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0852AB58-4049-38A1-978B-A9D83D78E63F
-  Functions: 841
-  Symbols:   2030
+  UUID: 7A93A541-480A-3E12-A3B9-10D2FA93422D
+  Functions: 860
+  Symbols:   2079
   CStrings:  0
 
Symbols:
+ +[SRParameter parameterTypeFromTypeString:]
+ +[SRParameter parameterWithValue:name:typeString:]
+ +[SSTrialManager trialManagerForNamespaceName:]
+ -[SRAsset mergeWithAsset:]
+ -[SRDefaultsManager _loadAssets:shouldUpdate:merge:]
+ -[SRDefaultsManager addFetchForLanguage:ota:]
+ -[SRDefaultsManager assetBundleForLocale:client:force:noOTA:]
+ -[SRDefaultsManager didFetchForLanguage:ota:]
+ -[SRDefaultsManager fetchedLanguages:]
+ -[SRDefaultsManager loadAssetsForLanguage:reload:force:noOTA:]
+ -[SRDefaultsManager loadDefaultsForLocale:reload:force:noOTA:]
+ -[SRDefaultsManager loadInternalAssetsForLanguage:assetTypes:]
+ -[SRDefaultsManager parametersOfContentTypeWithName:client:]
+ -[SRDefaultsManager removeFetchForLanguage:ota:]
+ -[SRDefaultsManager updateFetchedLanguages:ota:]
+ -[SRResourcesManager isNamespaceLoaded:]
+ -[SRResourcesManager loadNamespace:]
+ -[SRResourcesManager loadNamespace:].cold.1
+ GCC_except_table105
+ GCC_except_table109
+ GCC_except_table118
+ GCC_except_table119
+ GCC_except_table133
+ GCC_except_table148
+ GCC_except_table150
+ GCC_except_table152
+ GCC_except_table154
+ GCC_except_table158
+ GCC_except_table160
+ GCC_except_table167
+ GCC_except_table178
+ GCC_except_table179
+ GCC_except_table180
+ GCC_except_table181
+ GCC_except_table28
+ GCC_except_table38
+ GCC_except_table42
+ GCC_except_table44
+ GCC_except_table48
+ GCC_except_table50
+ GCC_except_table58
+ GCC_except_table61
+ GCC_except_table63
+ GCC_except_table69
+ GCC_except_table70
+ GCC_except_table74
+ OBJC_IVAR_$_SRDefaultsManager._fetchedLanguagesOTA
+ OBJC_IVAR_$_SRDefaultsManager._fetchedLanguagesSystem
+ OBJC_IVAR_$_SRDefaultsManager._fetchedRootOTA
+ OBJC_IVAR_$_SRDefaultsManager._fetchedRootSystem
+ OBJC_IVAR_$_SRDefaultsManager._otherParameters
+ OBJC_IVAR_$_SRResources._noOTA
+ _CFStringCreateWithCString
+ _OUTLINED_FUNCTION_13
+ __38-[SRAssetBundleCache flushCacheToFile]_block_invoke.269
+ __38-[SRAssetBundleCache flushCacheToFile]_block_invoke.269.cold.1
+ __39-[SRAssetBundleCache loadCacheFromFile]_block_invoke.258
+ __39-[SRAssetBundleCache loadCacheFromFile]_block_invoke.258.cold.1
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.1
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.10
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.11
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.12
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.13
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.2
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.3
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.4
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.5
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.6
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.7
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.8
+ __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.465.cold.9
+ __47-[SRResources fetchParameter:checkForPositive:]_block_invoke.77
+ __51-[SRDefaultsManager loadDefaultsFromDefaultAssets:]_block_invoke.453
+ __51-[SRDefaultsManager loadDefaultsFromDefaultAssets:]_block_invoke.480
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.665
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.666
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.666.cold.1
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.669
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.669.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.535
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.542
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.542.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.543
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.552
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.553
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.553.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.554
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.554.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.536
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.544
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.577
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.577.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.577.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.577.cold.3
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.578
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.580
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.580.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.580.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.584
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.584.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.585
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.585.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.586
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.586.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.586.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.587
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.588
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.588.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.591
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.591.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.591.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.591.cold.3
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.591.cold.4
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.592
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.592.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.593
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.593.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.596
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.596.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.596.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.597
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.600
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.600.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.601
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.601.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.604
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.604.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.604.cold.2
+ __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.508
+ __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.508.cold.1
+ __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.509
+ __MDPlistContainerCopyObject
+ __MDPlistDictionaryIterate
+ __MDPlistGetPlistObjectType
+ __MDPlistGetRootPlistObjectFromBytes
+ ___26-[SRAsset mergeWithAsset:]_block_invoke
+ ___38-[SRDefaultsManager fetchedLanguages:]_block_invoke
+ ___45-[SRDefaultsManager addFetchForLanguage:ota:]_block_invoke
+ ___45-[SRDefaultsManager didFetchForLanguage:ota:]_block_invoke
+ ___48-[SRDefaultsManager removeFetchForLanguage:ota:]_block_invoke
+ ___48-[SRDefaultsManager updateFetchedLanguages:ota:]_block_invoke
+ ___52-[SRDefaultsManager _loadAssets:shouldUpdate:merge:]_block_invoke
+ ___60-[SRDefaultsManager parametersOfContentTypeWithName:client:]_block_invoke
+ ___61-[SRDefaultsManager assetBundleForLocale:client:force:noOTA:]_block_invoke
+ ___62-[SRDefaultsManager loadInternalAssetsForLanguage:assetTypes:]_block_invoke
+ ___block_descriptor_40_e8_32s_e26_v48?0r*8Q16{?=*Q{?=IC}}24l
+ ___block_descriptor_40_e8_32s_e38_v32?0"NSString"8"SRParameter"16^B24l
+ ___block_descriptor_42_e8_32s_e24_v32?0"SRAsset"8Q16^B24l
+ ___block_descriptor_48_e8_32s40s_e25_v32?0"NSString"8Q16^B24l
+ ___block_descriptor_49_e8_32s40r_e5_v8?0l
+ ___block_descriptor_49_e8_32s40s_e5_v8?0l
+ ___block_descriptor_57_e8_32s40s48r_e5_v8?0l
+ __block_literal_global.458
+ __block_literal_global.46
+ __block_literal_global.48
+ __block_literal_global.50
+ __block_literal_global.509
+ __block_literal_global.52
+ __block_literal_global.528
+ __block_literal_global.54
+ __block_literal_global.56
+ _close
+ _fstat
+ _mmap
+ _munmap
+ _objc_msgSend$_loadAssets:shouldUpdate:merge:
+ _objc_msgSend$addFetchForLanguage:ota:
+ _objc_msgSend$assetBundleForLocale:client:force:noOTA:
+ _objc_msgSend$didFetchForLanguage:ota:
+ _objc_msgSend$fetchedLanguages:
+ _objc_msgSend$loadAssetsForLanguage:reload:force:noOTA:
+ _objc_msgSend$loadDefaultsForLocale:reload:force:noOTA:
+ _objc_msgSend$loadInternalAssetsForLanguage:assetTypes:
+ _objc_msgSend$mergeWithAsset:
+ _objc_msgSend$parameterTypeFromTypeString:
+ _objc_msgSend$parameterWithValue:name:typeString:
+ _objc_msgSend$parametersOfContentTypeWithName:client:
+ _objc_msgSend$removeFetchForLanguage:ota:
+ _objc_msgSend$trialManagerForNamespaceName:
+ _objc_msgSend$updateFetchedLanguages:ota:
+ _open
- -[SRDefaultsManager _loadAssets:shouldUpdate:]
- -[SRDefaultsManager addFetchForLanguage:]
- -[SRDefaultsManager assetBundleForLocale:client:force:]
- -[SRDefaultsManager didFetchForLanguage:]
- -[SRDefaultsManager fetchedLanguages]
- -[SRDefaultsManager loadAssetsForLanguage:reload:force:]
- -[SRDefaultsManager loadDefaultsForLocale:reload:force:]
- -[SRDefaultsManager removeFetchForLanguage:]
- -[SRDefaultsManager updateFetchedLanguages:]
- GCC_except_table102
- GCC_except_table106
- GCC_except_table115
- GCC_except_table116
- GCC_except_table130
- GCC_except_table145
- GCC_except_table147
- GCC_except_table149
- GCC_except_table153
- GCC_except_table155
- GCC_except_table157
- GCC_except_table165
- GCC_except_table168
- GCC_except_table174
- GCC_except_table176
- GCC_except_table24
- GCC_except_table37
- GCC_except_table41
- GCC_except_table43
- GCC_except_table47
- GCC_except_table49
- GCC_except_table57
- GCC_except_table60
- GCC_except_table62
- GCC_except_table66
- GCC_except_table68
- GCC_except_table73
- OBJC_IVAR_$_SRDefaultsManager._fetchedLanguages
- OBJC_IVAR_$_SRDefaultsManager._fetchedRoot
- __38-[SRAssetBundleCache flushCacheToFile]_block_invoke.264
- __38-[SRAssetBundleCache flushCacheToFile]_block_invoke.264.cold.1
- __39-[SRAssetBundleCache loadCacheFromFile]_block_invoke.253
- __39-[SRAssetBundleCache loadCacheFromFile]_block_invoke.253.cold.1
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.1
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.10
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.11
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.12
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.13
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.2
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.3
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.4
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.5
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.6
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.7
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.8
- __43+[SRResourcesManager setTrialUpdateHandler]_block_invoke.458.cold.9
- __51-[SRDefaultsManager loadDefaultsFromDefaultAssets:]_block_invoke.427
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.604
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.605
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.605.cold.1
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.608
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.608.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.476
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.483
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.483.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.484
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.493
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.494
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.494.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.495
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.495.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.477
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.485
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512.cold.3
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.513
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.515
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.515.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.515.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.519
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.519.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.520
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.520.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.521
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.521.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.521.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.522
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.523
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.523.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526.cold.3
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526.cold.4
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.527
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.527.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.528
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.528.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.531
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.531.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.531.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.532
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.535
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.535.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.536
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.536.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.539
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.539.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.539.cold.2
- __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.449
- __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.449.cold.1
- __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.450
- ___37-[SRDefaultsManager fetchedLanguages]_block_invoke
- ___41-[SRDefaultsManager addFetchForLanguage:]_block_invoke
- ___41-[SRDefaultsManager didFetchForLanguage:]_block_invoke
- ___44-[SRDefaultsManager removeFetchForLanguage:]_block_invoke
- ___44-[SRDefaultsManager updateFetchedLanguages:]_block_invoke
- ___46-[SRDefaultsManager _loadAssets:shouldUpdate:]_block_invoke
- ___55-[SRDefaultsManager assetBundleForLocale:client:force:]_block_invoke
- ___block_descriptor_41_e8_32s_e24_v32?0"SRAsset"8Q16^B24l
- __block_literal_global.451
- __block_literal_global.47
- __block_literal_global.49
- __block_literal_global.502
- __block_literal_global.51
- __block_literal_global.521
- _objc_msgSend$_loadAssets:shouldUpdate:
- _objc_msgSend$addFetchForLanguage:
- _objc_msgSend$assetBundleForLocale:client:force:
- _objc_msgSend$didFetchForLanguage:
- _objc_msgSend$fetchedLanguages
- _objc_msgSend$loadAssetsForLanguage:reload:force:
- _objc_msgSend$loadDefaultsForLocale:reload:force:
- _objc_msgSend$removeFetchForLanguage:
- _objc_msgSend$updateFetchedLanguages:
- _objc_retainAutoreleaseReturnValue

```
