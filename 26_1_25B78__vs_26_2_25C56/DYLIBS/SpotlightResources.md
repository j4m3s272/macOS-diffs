## SpotlightResources

> `/System/Library/PrivateFrameworks/SpotlightResources.framework/Versions/A/SpotlightResources`

```diff

-2400.14.402.0.0
-  __TEXT.__text: 0x2f1fc
-  __TEXT.__auth_stubs: 0x590
-  __TEXT.__objc_methlist: 0x1578
+2400.18.405.0.0
+  __TEXT.__text: 0x2f3e8
+  __TEXT.__auth_stubs: 0x5a0
+  __TEXT.__objc_methlist: 0x1598
   __TEXT.__const: 0x108
   __TEXT.__gcc_except_tab: 0xf70
-  __TEXT.__cstring: 0x253d
-  __TEXT.__oslogstring: 0x214e
-  __TEXT.__unwind_info: 0x858
+  __TEXT.__cstring: 0x2540
+  __TEXT.__oslogstring: 0x216f
+  __TEXT.__unwind_info: 0x860
   __TEXT.__objc_classname: 0x207
-  __TEXT.__objc_methname: 0x3656
+  __TEXT.__objc_methname: 0x3699
   __TEXT.__objc_methtype: 0x64a
   __TEXT.__objc_stubs: 0x3760
   __DATA_CONST.__got: 0x248

   __DATA_CONST.__objc_classlist: 0xc8
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1038
+  __DATA_CONST.__objc_selrefs: 0x1050
   __DATA_CONST.__objc_superrefs: 0xa0
   __DATA_CONST.__objc_arraydata: 0x990
-  __AUTH_CONST.__auth_got: 0x2d8
+  __AUTH_CONST.__auth_got: 0x2e0
   __AUTH_CONST.__const: 0x1130
-  __AUTH_CONST.__cfstring: 0x4900
+  __AUTH_CONST.__cfstring: 0x4920
   __AUTH_CONST.__objc_const: 0x2280
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_arrayobj: 0x60

   - /System/Library/PrivateFrameworks/MetadataUtilities.framework/Versions/A/MetadataUtilities
   - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
   - /System/Library/PrivateFrameworks/SearchFoundation.framework/Versions/A/SearchFoundation
+  - /System/Library/PrivateFrameworks/SpotlightLinguistics.framework/Versions/A/SpotlightLinguistics
   - /System/Library/PrivateFrameworks/Trial.framework/Versions/A/Trial
   - /System/Library/PrivateFrameworks/TrialProto.framework/Versions/A/TrialProto
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2F6DA8E6-6E33-36B0-8670-0AF7A44F7FF6
-  Functions: 838
-  Symbols:   2026
+  UUID: 2AB4FEE1-C0F8-3D90-8CC8-0A1ADF48F8EF
+  Functions: 841
+  Symbols:   2030
   CStrings:  0
 
Symbols:
+ +[SRResourcesManager otaBundleVersion]
+ +[SRResourcesManager trialSpotlightRolloutID]
+ +[SRResourcesManager trialSpotlightTreatmentID]
+ _SILanguagesIsCJK
+ __51-[SRDefaultsManager loadDefaultsFromDefaultAssets:]_block_invoke.427
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.604
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.605
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.605.cold.1
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.608
+ __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.608.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.476
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.483
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.483.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.493
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.494
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.494.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.495
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.495.cold.1
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.477
+ __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.485
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.512.cold.3
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.513
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.515.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.520.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.521
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.521.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.521.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.522
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526.cold.3
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.526.cold.4
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.528
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.528.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.531
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.531.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.531.cold.2
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.532
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.535
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.535.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.536
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.536.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.539
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.539.cold.1
+ __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.539.cold.2
+ __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.449
+ __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.449.cold.1
+ __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.450
- __51-[SRDefaultsManager loadDefaultsFromDefaultAssets:]_block_invoke.418
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.592
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.593
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.593.cold.1
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.596
- __63-[SRDefaultsManager refreshCacheForLanguages:force:completion:]_block_invoke.596.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.467
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.474
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.474.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.475
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.485
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.485.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.486
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke.486.cold.1
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.468
- __68-[SRDefaultsManager requestAssetsForLanguages:removeExisting:force:]_block_invoke_2.476
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.500
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.500.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.500.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.500.cold.3
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.501
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.503
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.503.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.503.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.507
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.507.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.508
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.508.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.509
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.509.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.509.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.510
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.511
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.511.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514.cold.3
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.514.cold.4
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.516
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.516.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.519.cold.2
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.524
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.524.cold.1
- __75-[SRDefaultsManager loadOTAAssetsForLanguage:updateCache:assetTypes:force:]_block_invoke.527.cold.2
- __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.440
- __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.440.cold.1
- __82-[SRDefaultsManager assetsFromResourcePath:deliveryType:assetType:language:force:]_block_invoke.441

```
