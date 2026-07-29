## DataDeliveryServices

> `/System/Library/PrivateFrameworks/DataDeliveryServices.framework/Versions/A/DataDeliveryServices`

```diff

-96.1.1.0.0
-  __TEXT.__text: 0x28214
-  __TEXT.__auth_stubs: 0x440
-  __TEXT.__objc_methlist: 0x2564
+96.5.0.0.0
+  __TEXT.__text: 0x2ab38
+  __TEXT.__auth_stubs: 0x420
+  __TEXT.__objc_methlist: 0x279c
   __TEXT.__const: 0x170
-  __TEXT.__gcc_except_tab: 0x6c8
-  __TEXT.__cstring: 0x121b
-  __TEXT.__oslogstring: 0x2e57
-  __TEXT.__unwind_info: 0xa70
-  __TEXT.__objc_classname: 0x4ba
-  __TEXT.__objc_methname: 0x4f46
-  __TEXT.__objc_methtype: 0x133c
-  __TEXT.__objc_stubs: 0x4400
-  __DATA_CONST.__got: 0x2b8
-  __DATA_CONST.__const: 0x358
-  __DATA_CONST.__objc_classlist: 0x148
+  __TEXT.__gcc_except_tab: 0x6e4
+  __TEXT.__cstring: 0x13fc
+  __TEXT.__oslogstring: 0x32b8
+  __TEXT.__unwind_info: 0xb68
+  __TEXT.__objc_classname: 0x520
+  __TEXT.__objc_methname: 0x5306
+  __TEXT.__objc_methtype: 0x146b
+  __TEXT.__objc_stubs: 0x4740
+  __DATA_CONST.__got: 0x2e8
+  __DATA_CONST.__const: 0x360
+  __DATA_CONST.__objc_classlist: 0x168
   __DATA_CONST.__objc_catlist: 0x8
-  __DATA_CONST.__objc_protolist: 0xe0
+  __DATA_CONST.__objc_protolist: 0xf8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1340
+  __DATA_CONST.__objc_selrefs: 0x1418
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x108
+  __DATA_CONST.__objc_superrefs: 0x118
   __DATA_CONST.__objc_arraydata: 0x70
-  __AUTH_CONST.__auth_got: 0x230
-  __AUTH_CONST.__const: 0xf00
-  __AUTH_CONST.__cfstring: 0x1520
-  __AUTH_CONST.__objc_const: 0x79e8
+  __AUTH_CONST.__auth_got: 0x220
+  __AUTH_CONST.__const: 0xfe0
+  __AUTH_CONST.__cfstring: 0x16a0
+  __AUTH_CONST.__objc_const: 0x8b18
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_intobj: 0x90
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x190
-  __DATA.__objc_ivar: 0x1fc
-  __DATA.__data: 0xab0
-  __DATA.__bss: 0x32
+  __AUTH.__objc_data: 0x2d0
+  __DATA.__objc_ivar: 0x20c
+  __DATA.__data: 0xbd0
+  __DATA.__bss: 0x78
   __DATA_DIRTY.__objc_data: 0xb40
   __DATA_DIRTY.__data: 0x8
   __DATA_DIRTY.__bss: 0xe0

   - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
   - /System/Library/PrivateFrameworks/Trial.framework/Versions/A/Trial
   - /System/Library/PrivateFrameworks/TrialProto.framework/Versions/A/TrialProto
+  - /System/Library/PrivateFrameworks/UnifiedAssetFramework.framework/Versions/A/UnifiedAssetFramework
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 5FB3586A-AA8C-3310-A15B-D045602305C3
-  Functions: 916
-  Symbols:   2579
+  UUID: F1A0CCDB-89DD-31C6-BEF3-BAFF2675AF91
+  Functions: 994
+  Symbols:   2787
   CStrings:  0
 
Symbols:
+ +[DDSUAFAssetProvider sharedProvider]
+ +[DDSUAFAssetProvider sharedProvider].cold.1
+ +[DDSUAFManager subscriberNameForClientID:]
+ +[DDSUAFManager subscriptionNameForAssertionID:withIndex:]
+ +[DDSUAFManager subscriptionNamePrefixForAssertionID:]
+ -[DDSAssertionTracker createUAFSubscriptionsForTrackedAssertions]
+ -[DDSAssertionTracker initWithDataHandler:uafManager:]
+ -[DDSAssertionTracker uafManager]
+ -[DDSUAFAssetProvider .cxx_destruct]
+ -[DDSUAFAssetProvider assetSetManager]
+ -[DDSUAFAssetProvider initWithAssetSetManager:]
+ -[DDSUAFAssetProvider init]
+ -[DDSUAFAssetProvider subscribe:subscriptions:completion:]
+ -[DDSUAFAssetProvider subscriptionsForSubscriber:]
+ -[DDSUAFAssetProvider subscriptionsForSubscriber:].cold.1
+ -[DDSUAFAssetProvider unsubscribe:subscriptionNames:completion:]
+ -[DDSUAFManager .cxx_destruct]
+ -[DDSUAFManager _createAssetSetUsagesFromQuery:]
+ -[DDSUAFManager _createAssetSetUsagesFromQuery:].cold.1
+ -[DDSUAFManager addAssertionForAssetsWithQuery:assertionID:clientID:]
+ -[DDSUAFManager addAssertionForAssetsWithQuery:assertionID:clientID:].cold.1
+ -[DDSUAFManager addAssertionForAssetsWithQuery:assertionID:clientID:].cold.2
+ -[DDSUAFManager assertionIDsForClientID:]
+ -[DDSUAFManager assertionIDsForClientID:].cold.1
+ -[DDSUAFManager assetProvider]
+ -[DDSUAFManager dataSource]
+ -[DDSUAFManager initWithAssetProvider:dataSource:]
+ -[DDSUAFManager removeAssertionWithIdentifier:clientID:]
+ -[DDSUAFManager removeAssertionWithIdentifier:clientID:].cold.1
+ -[DDSUAFManager removeAssertionWithIdentifier:clientID:].cold.2
+ -[DDSUAFManager setAssetProvider:]
+ -[DDSUAFManagerLDDataSource _deviceType]
+ -[DDSUAFManagerLDDataSource assetSetName]
+ -[DDSUAFManagerLDDataSource supportedLocales]
+ -[DDSUAFManagerLDDataSource supportedLocales].cold.1
+ -[DDSUAFManagerLDDataSource supportsQuery:]
+ -[DDSUAFManagerLDDataSource uafUsagesForQuery:]
+ -[DDSUAFManagerLDDataSource uafUsagesForQuery:].cold.1
+ -[DDSUAFManagerStub addAssertionForAssetsWithQuery:assertionID:clientID:]
+ -[DDSUAFManagerStub addAssertionForAssetsWithQuery:assertionID:clientID:].cold.1
+ -[DDSUAFManagerStub assertionIDsForClientID:]
+ -[DDSUAFManagerStub assertionIDsForClientID:].cold.1
+ -[DDSUAFManagerStub removeAssertionWithIdentifier:clientID:]
+ -[DDSUAFManagerStub removeAssertionWithIdentifier:clientID:].cold.1
+ DDS_GET_PLATFORM_VERSION.cold.1
+ GCC_except_table69
+ OBJC_IVAR_$_DDSAssertionTracker._uafManager
+ OBJC_IVAR_$_DDSUAFAssetProvider._assetSetManager
+ OBJC_IVAR_$_DDSUAFManager._assetProvider
+ OBJC_IVAR_$_DDSUAFManager._dataSource
+ UAFAssetManagerLog.cold.1
+ UAFAssetManagerLog.logFacility
+ UAFAssetManagerLog.onceToken
+ UAFAssetProviderLog.cold.1
+ UAFAssetProviderLog.logFacility
+ UAFAssetProviderLog.onceToken
+ _DDSUAFAssetProviderErrorDomain
+ _DDSUAFSupportedLocalesForLinguisticDataAssets
+ _DDS_GET_PLATFORM_VERSION
+ _DDS_USE_UAF_MANAGER_PRESU_STAGING
+ _OBJC_$_PROP_LIST_DDSMobileAssetv2ProviderDataSource.390
+ _OBJC_CLASS_$_DDSUAFAssetProvider
+ _OBJC_CLASS_$_DDSUAFManager
+ _OBJC_CLASS_$_DDSUAFManagerLDDataSource
+ _OBJC_CLASS_$_DDSUAFManagerStub
+ _OBJC_CLASS_$_UAFAssetSetManager
+ _OBJC_CLASS_$_UAFAssetSetSubscription
+ _OBJC_METACLASS_$_DDSUAFAssetProvider
+ _OBJC_METACLASS_$_DDSUAFManager
+ _OBJC_METACLASS_$_DDSUAFManagerLDDataSource
+ _OBJC_METACLASS_$_DDSUAFManagerStub
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ _UAFAssetManagerLog
+ _UAFAssetProviderLog
+ __43-[DDSManager updateAssetForQuery:callback:]_block_invoke.372
+ __43-[DDSManager updateAssetForQuery:callback:]_block_invoke.377
+ __43-[DDSManager updateAssetForQuery:callback:]_block_invoke.380
+ __45-[DDSUAFManagerLDDataSource supportedLocales]_block_invoke.cold.1
+ __48-[DDSAssetCenter serverDidUpdateAssetsWithType:]_block_invoke.358
+ __48-[DDSServer listener:shouldAcceptNewConnection:]_block_invoke.361
+ __48-[DDSServer listener:shouldAcceptNewConnection:]_block_invoke.361.cold.1
+ __51-[DDSManager didEndUpdateCycleWithAssetType:error:]_block_invoke.352
+ __54-[DDSManager fetchAssetUpdateStatusForQuery:callback:]_block_invoke.366
+ __54-[DDSManager fetchAssetUpdateStatusForQuery:callback:]_block_invoke.368
+ __54-[DDSManager fetchAssetUpdateStatusForQuery:callback:]_block_invoke.370
+ __56-[DDSUAFManager removeAssertionWithIdentifier:clientID:]_block_invoke.cold.1
+ __58-[DDSUAFAssetProvider subscribe:subscriptions:completion:]_block_invoke.cold.1
+ __58-[DDSUAFAssetProvider subscribe:subscriptions:completion:]_block_invoke.cold.2
+ __59-[DDSManager updateCatalogBasedAssetForAssertion:callback:]_block_invoke.371
+ __59-[DDSManager updateCatalogBasedAssetForAssertion:callback:]_block_invoke.371.cold.1
+ __59-[DDSManager updateCatalogBasedAssetForAssertion:callback:]_block_invoke.371.cold.2
+ __64-[DDSUAFAssetProvider unsubscribe:subscriptionNames:completion:]_block_invoke.cold.1
+ __64-[DDSUAFAssetProvider unsubscribe:subscriptionNames:completion:]_block_invoke.cold.2
+ __69-[DDSUAFManager addAssertionForAssetsWithQuery:assertionID:clientID:]_block_invoke.cold.1
+ __72-[DDSManager beginUpdateCycleForAssetType:forced:discretionaryDownload:]_block_invoke.341
+ __79-[DDSMobileAssetv2Provider startDownloadForAsset:withOptions:progress:handler:]_block_invoke.366
+ __84-[DDSMobileAssetv2Provider beginDownloadForAssertion:discretionaryDownload:handler:]_block_invoke.360
+ __84-[DDSMobileAssetv2Provider beginDownloadForAssertion:discretionaryDownload:handler:]_block_invoke.360.cold.1
+ __84-[DDSMobileAssetv2Provider beginDownloadForAssertion:discretionaryDownload:handler:]_block_invoke.360.cold.2
+ __98-[DDSMobileAssetv2Provider beginDownloadForAssets:withPolicy:discretionaryDownload:error:handler:]_block_invoke.371
+ __98-[DDSMobileAssetv2Provider beginDownloadForAssets:withPolicy:discretionaryDownload:error:handler:]_block_invoke.371.cold.1
+ __OBJC_$_CLASS_METHODS_DDSUAFAssetProvider
+ __OBJC_$_CLASS_METHODS_DDSUAFManager
+ __OBJC_$_INSTANCE_METHODS_DDSUAFAssetProvider
+ __OBJC_$_INSTANCE_METHODS_DDSUAFManager
+ __OBJC_$_INSTANCE_METHODS_DDSUAFManagerLDDataSource
+ __OBJC_$_INSTANCE_METHODS_DDSUAFManagerStub
+ __OBJC_$_INSTANCE_VARIABLES_DDSUAFAssetProvider
+ __OBJC_$_INSTANCE_VARIABLES_DDSUAFManager
+ __OBJC_$_PROP_LIST_DDSUAFAssetProvider
+ __OBJC_$_PROP_LIST_DDSUAFManager
+ __OBJC_$_PROP_LIST_DDSUAFManagerDataSource
+ __OBJC_$_PROP_LIST_DDSUAFManagerLDDataSource
+ __OBJC_$_PROP_LIST_DDSUAFManagerStub
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_DDSUAFAssetProvider
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_DDSUAFManager
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_DDSUAFManagerDataSource
+ __OBJC_$_PROTOCOL_METHOD_TYPES_DDSUAFAssetProvider
+ __OBJC_$_PROTOCOL_METHOD_TYPES_DDSUAFManager
+ __OBJC_$_PROTOCOL_METHOD_TYPES_DDSUAFManagerDataSource
+ __OBJC_$_PROTOCOL_REFS_DDSUAFAssetProvider
+ __OBJC_$_PROTOCOL_REFS_DDSUAFManager
+ __OBJC_$_PROTOCOL_REFS_DDSUAFManagerDataSource
+ __OBJC_CLASS_PROTOCOLS_$_DDSUAFAssetProvider
+ __OBJC_CLASS_PROTOCOLS_$_DDSUAFManager
+ __OBJC_CLASS_PROTOCOLS_$_DDSUAFManagerLDDataSource
+ __OBJC_CLASS_PROTOCOLS_$_DDSUAFManagerStub
+ __OBJC_CLASS_RO_$_DDSUAFAssetProvider
+ __OBJC_CLASS_RO_$_DDSUAFManager
+ __OBJC_CLASS_RO_$_DDSUAFManagerLDDataSource
+ __OBJC_CLASS_RO_$_DDSUAFManagerStub
+ __OBJC_LABEL_PROTOCOL_$_DDSUAFAssetProvider
+ __OBJC_LABEL_PROTOCOL_$_DDSUAFManager
+ __OBJC_LABEL_PROTOCOL_$_DDSUAFManagerDataSource
+ __OBJC_METACLASS_RO_$_DDSUAFAssetProvider
+ __OBJC_METACLASS_RO_$_DDSUAFManager
+ __OBJC_METACLASS_RO_$_DDSUAFManagerLDDataSource
+ __OBJC_METACLASS_RO_$_DDSUAFManagerStub
+ __OBJC_PROTOCOL_$_DDSUAFAssetProvider
+ __OBJC_PROTOCOL_$_DDSUAFManager
+ __OBJC_PROTOCOL_$_DDSUAFManagerDataSource
+ ___37+[DDSUAFAssetProvider sharedProvider]_block_invoke
+ ___45-[DDSUAFManagerLDDataSource supportedLocales]_block_invoke
+ ___56-[DDSUAFManager removeAssertionWithIdentifier:clientID:]_block_invoke
+ ___58-[DDSUAFAssetProvider subscribe:subscriptions:completion:]_block_invoke
+ ___64-[DDSUAFAssetProvider unsubscribe:subscriptionNames:completion:]_block_invoke
+ ___65-[DDSAssertionTracker createUAFSubscriptionsForTrackedAssertions]_block_invoke
+ ___69-[DDSUAFManager addAssertionForAssetsWithQuery:assertionID:clientID:]_block_invoke
+ ___UAFAssetManagerLog_block_invoke
+ ___UAFAssetProviderLog_block_invoke
+ ___block_descriptor_48_e8_32s40bs_e17_v16?0"NSError"8l
+ ___block_descriptor_64_e8_32s40s48s56s_e17_v16?0"NSError"8l
+ ___copy_helper_block_e8_32s40s48s56s
+ __block_literal_global.12
+ __block_literal_global.14
+ __block_literal_global.16
+ __block_literal_global.336
+ __block_literal_global.349
+ _objc_msgSend$_createAssetSetUsagesFromQuery:
+ _objc_msgSend$_deviceType
+ _objc_msgSend$addAssertionForAssetsWithQuery:assertionID:clientID:
+ _objc_msgSend$assetProvider
+ _objc_msgSend$assetSetManager
+ _objc_msgSend$assetSetName
+ _objc_msgSend$assetSets
+ _objc_msgSend$createUAFSubscriptionsForTrackedAssertions
+ _objc_msgSend$initWithAssetProvider:dataSource:
+ _objc_msgSend$initWithAssetSetManager:
+ _objc_msgSend$initWithDataHandler:uafManager:
+ _objc_msgSend$initWithName:assetSets:usageAliases:
+ _objc_msgSend$name
+ _objc_msgSend$removeAssertionWithIdentifier:clientID:
+ _objc_msgSend$sharedManager
+ _objc_msgSend$sharedProvider
+ _objc_msgSend$subscribe:subscriptions:completion:
+ _objc_msgSend$subscribe:subscriptions:queue:completion:
+ _objc_msgSend$subscriberNameForClientID:
+ _objc_msgSend$subscriptionNameForAssertionID:withIndex:
+ _objc_msgSend$subscriptionNamePrefixForAssertionID:
+ _objc_msgSend$subscriptionsForSubscriber:
+ _objc_msgSend$supportedLocales
+ _objc_msgSend$supportsQuery:
+ _objc_msgSend$uafManager
+ _objc_msgSend$uafUsagesForQuery:
+ _objc_msgSend$unsubscribe:subscriptionNames:completion:
+ _objc_msgSend$unsubscribe:subscriptionNames:queue:completion:
+ sharedProvider.onceToken
+ sharedProvider.sharedInstance
+ supportedLocales.onceToken
+ supportedLocales.supportedLocales
- +[DDSMobileAssetv2Provider platformVersion]
- +[DDSMobileAssetv2Provider platformVersion].cold.1
- -[DDSAssertionTracker initWithDataHandler:]
- GCC_except_table70
- _CFRelease
- _OBJC_$_PROP_LIST_DDSMobileAssetv2ProviderDataSource.342
- __43-[DDSManager updateAssetForQuery:callback:]_block_invoke.324
- __43-[DDSManager updateAssetForQuery:callback:]_block_invoke.329
- __43-[DDSManager updateAssetForQuery:callback:]_block_invoke.332
- __48-[DDSAssetCenter serverDidUpdateAssetsWithType:]_block_invoke.310
- __48-[DDSServer listener:shouldAcceptNewConnection:]_block_invoke.309
- __48-[DDSServer listener:shouldAcceptNewConnection:]_block_invoke.309.cold.1
- __51-[DDSManager didEndUpdateCycleWithAssetType:error:]_block_invoke.304
- __54-[DDSManager fetchAssetUpdateStatusForQuery:callback:]_block_invoke.318
- __54-[DDSManager fetchAssetUpdateStatusForQuery:callback:]_block_invoke.320
- __54-[DDSManager fetchAssetUpdateStatusForQuery:callback:]_block_invoke.322
- __59-[DDSManager updateCatalogBasedAssetForAssertion:callback:]_block_invoke.323
- __59-[DDSManager updateCatalogBasedAssetForAssertion:callback:]_block_invoke.323.cold.1
- __59-[DDSManager updateCatalogBasedAssetForAssertion:callback:]_block_invoke.323.cold.2
- __72-[DDSManager beginUpdateCycleForAssetType:forced:discretionaryDownload:]_block_invoke.293
- __79-[DDSMobileAssetv2Provider startDownloadForAsset:withOptions:progress:handler:]_block_invoke.318
- __84-[DDSMobileAssetv2Provider beginDownloadForAssertion:discretionaryDownload:handler:]_block_invoke.312
- __84-[DDSMobileAssetv2Provider beginDownloadForAssertion:discretionaryDownload:handler:]_block_invoke.312.cold.1
- __84-[DDSMobileAssetv2Provider beginDownloadForAssertion:discretionaryDownload:handler:]_block_invoke.312.cold.2
- __98-[DDSMobileAssetv2Provider beginDownloadForAssets:withPolicy:discretionaryDownload:error:handler:]_block_invoke.323
- __98-[DDSMobileAssetv2Provider beginDownloadForAssets:withPolicy:discretionaryDownload:error:handler:]_block_invoke.323.cold.1
- __block_literal_global.11
- __block_literal_global.288
- __block_literal_global.301
- _objc_msgSend$initWithDataHandler:
- _objc_msgSend$platformVersion
- _objc_retainAutoreleaseReturnValue

```
