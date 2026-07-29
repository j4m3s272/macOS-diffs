## TipsDaemon

> `/System/Library/PrivateFrameworks/TipsDaemon.framework/Versions/A/TipsDaemon`

```diff

-822.3.1.0.0
-  __TEXT.__text: 0x82f20
-  __TEXT.__auth_stubs: 0x1930
-  __TEXT.__objc_methlist: 0x3388
-  __TEXT.__const: 0x2608
-  __TEXT.__oslogstring: 0x1ea9
-  __TEXT.__cstring: 0x3938
-  __TEXT.__gcc_except_tab: 0x11dc
-  __TEXT.__swift5_typeref: 0xbf2
-  __TEXT.__swift5_fieldmd: 0x700
-  __TEXT.__constg_swiftt: 0xb18
+822.4.25.0.0
+  __TEXT.__text: 0x82078
+  __TEXT.__auth_stubs: 0x1940
+  __TEXT.__objc_methlist: 0x34d0
+  __TEXT.__const: 0x26a8
+  __TEXT.__oslogstring: 0x1fae
+  __TEXT.__cstring: 0x3049
+  __TEXT.__gcc_except_tab: 0x10f0
+  __TEXT.__swift5_typeref: 0xc76
+  __TEXT.__swift5_fieldmd: 0x7a8
+  __TEXT.__constg_swiftt: 0xc9c
   __TEXT.__swift5_builtin: 0xc8
-  __TEXT.__swift5_reflstr: 0x3ee
+  __TEXT.__swift5_reflstr: 0x4de
   __TEXT.__swift5_assocty: 0x108
   __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_proto: 0x184
-  __TEXT.__swift5_types: 0xd8
+  __TEXT.__swift5_types: 0xe4
   __TEXT.__swift5_capture: 0x500
   __TEXT.__swift_as_entry: 0xe4
   __TEXT.__swift_as_ret: 0x150
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x2450
-  __TEXT.__eh_frame: 0x3934
-  __TEXT.__objc_classname: 0xec5
-  __TEXT.__objc_methname: 0x8ad6
-  __TEXT.__objc_methtype: 0xb4e
-  __TEXT.__objc_stubs: 0x6e40
-  __DATA_CONST.__got: 0xac8
+  __TEXT.__unwind_info: 0x2540
+  __TEXT.__eh_frame: 0x36ac
+  __TEXT.__objc_classname: 0x1329
+  __TEXT.__objc_methname: 0x9023
+  __TEXT.__objc_methtype: 0xdde
+  __TEXT.__objc_stubs: 0x79a0
+  __DATA_CONST.__got: 0xae0
   __DATA_CONST.__const: 0x448
-  __DATA_CONST.__objc_classlist: 0x4c8
+  __DATA_CONST.__objc_classlist: 0x4e0
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2248
+  __DATA_CONST.__objc_selrefs: 0x22b0
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x1b8
   __DATA_CONST.__objc_arraydata: 0x58
-  __AUTH_CONST.__auth_got: 0xca8
-  __AUTH_CONST.__auth_ptr: 0x310
-  __AUTH_CONST.__const: 0x3978
-  __AUTH_CONST.__cfstring: 0x2660
-  __AUTH_CONST.__objc_const: 0x7820
+  __AUTH_CONST.__auth_got: 0xcb0
+  __AUTH_CONST.__auth_ptr: 0x320
+  __AUTH_CONST.__const: 0x39a1
+  __AUTH_CONST.__cfstring: 0x2640
+  __AUTH_CONST.__objc_const: 0x7ac8
   __AUTH_CONST.__objc_intobj: 0x168
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH.__objc_data: 0xc48
+  __AUTH.__objc_data: 0xd20
   __AUTH.__data: 0x78
-  __DATA.__objc_ivar: 0x220
-  __DATA.__data: 0x970
-  __DATA.__bss: 0x1d70
+  __DATA.__objc_ivar: 0x21c
+  __DATA.__data: 0x7e0
+  __DATA.__bss: 0x1a70
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0x2d58
-  __DATA_DIRTY.__data: 0xb48
-  __DATA_DIRTY.__bss: 0x1160
+  __DATA_DIRTY.__objc_data: 0x2fd0
+  __DATA_DIRTY.__data: 0xda8
+  __DATA_DIRTY.__bss: 0x1460
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 3F723388-E7B0-3FFA-BEBE-2309519F7587
-  Functions: 2717
-  Symbols:   4451
+  UUID: 641E26D1-315B-3A85-AF0A-B5624E9A73A0
+  Functions: 2756
+  Symbols:   4603
   CStrings:  0
 
Symbols:
+ -[TPSTipsManager buildCollectionLabelLookupMap:]
+ -[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:limitToCollectionIds:limitToDocumentIds:completionHandler:]
+ -[TPSTipsManager createFilteredPayload:withTipIds:fromTipDeliveryInfoMap:]
+ -[TPSTipsManager extractTipIdsFromCollections:usingLookupMap:]
+ -[TPSTipsManager filteredPayload:forCollectionIds:]
+ -[TPSTipsManager filteredPayload:forCollectionIds:].cold.1
+ -[TPSTipsManager filteredPayload:forCollectionIds:].cold.2
+ -[TPSTipsManager filteredPayload:forDocumentIds:]
+ -[TPSTipsManager filteredPayload:forDocumentIds:].cold.1
+ -[TPSTipsManager filteredPayload:forDocumentIds:].cold.2
+ -[TPSTipsManager finalEligibleContentWithCollectionData:tipData:deliveryInfoMap:metadata:completionHandler:]
+ GCC_except_table135
+ GCC_except_table152
+ GCC_except_table163
+ GCC_except_table172
+ GCC_except_table179
+ GCC_except_table185
+ GCC_except_table201
+ GCC_except_table60
+ GCC_except_table61
+ GCC_except_table68
+ GCC_except_table85
+ _OBJC_CLASS_$_CBDiscovery
+ _OBJC_CLASS_$_TPSConstellationCollectionData
+ _OBJC_CLASS_$_TPSConstellationTipData
+ _OBJC_CLASS_$_TPSGenerativeModelsWasEverAvailableValidation
+ _OBJC_METACLASS_$_TPSConstellationCollectionData
+ _OBJC_METACLASS_$_TPSConstellationTipData
+ _OBJC_METACLASS_$_TPSGenerativeModelsWasEverAvailableValidation
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ _TPSDocumentDocumentsRootKey
+ _TPSTipDocumentIdKey
+ __108-[TPSTipsManager finalEligibleContentWithCollectionData:tipData:deliveryInfoMap:metadata:completionHandler:]_block_invoke.303
+ __122-[TPSTipsManager requestWithURL:identifier:attributionIdentifier:requestType:priority:shouldDeferBlock:completionHandler:]_block_invoke.159
+ __122-[TPSTipsManager requestWithURL:identifier:attributionIdentifier:requestType:priority:shouldDeferBlock:completionHandler:]_block_invoke.160
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.165
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.172
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.187
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.193
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.198
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.202
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.207
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.215
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.225
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.233
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.250
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.173
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.188
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.194
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.203
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.208
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.216
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.226
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.235
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.235.cold.1
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.246
+ __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.246.cold.1
+ __252-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:limitToCollectionIds:limitToDocumentIds:completionHandler:]_block_invoke.146
+ __252-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:limitToCollectionIds:limitToDocumentIds:completionHandler:]_block_invoke.148
+ __252-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:limitToCollectionIds:limitToDocumentIds:completionHandler:]_block_invoke_2.147
+ __252-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:limitToCollectionIds:limitToDocumentIds:completionHandler:]_block_invoke_2.149
+ __52-[TPSTipsManager welcomeDocumentFromContentPackage:]_block_invoke.332
+ __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke.313
+ __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke.321
+ __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke.326
+ __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke_2.322
+ __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke_2.322.cold.1
+ __66-[TPSTipsManager processTipDocumentsDictionary:completionHandler:]_block_invoke.257
+ __75-[TPSTipsManager processClientConditions:targetingCache:completionHandler:]_block_invoke.296
+ __75-[TPSTipsManager processClientConditions:targetingCache:completionHandler:]_block_invoke.297
+ __75-[TPSTipsManager processClientConditions:targetingCache:completionHandler:]_block_invoke.297.cold.1
+ __75-[TPSTipsManager processClientConditions:targetingCache:completionHandler:]_block_invoke.298
+ __85+[TPSBluetoothChecker bluetoothPairedForProductIDs:minimumVersion:withPairedDevices:]_block_invoke.12
+ __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.270
+ __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.270.cold.1
+ __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.272
+ __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.272.cold.1
+ __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.279
+ __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.286
+ __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.289
+ __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke_2.287
+ __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke_2.290
+ __DATA_TPSConstellationCollectionData
+ __DATA_TPSConstellationTipData
+ __DATA_TPSGenerativeModelsWasEverAvailableValidation
+ __INSTANCE_METHODS_TPSConstellationCollectionData
+ __INSTANCE_METHODS_TPSConstellationTipData
+ __INSTANCE_METHODS_TPSGenerativeModelsWasEverAvailableValidation
+ __IVARS_TPSConstellationCollectionData
+ __IVARS_TPSConstellationTipData
+ __METACLASS_DATA_TPSConstellationCollectionData
+ __METACLASS_DATA_TPSConstellationTipData
+ __METACLASS_DATA_TPSGenerativeModelsWasEverAvailableValidation
+ __PROPERTIES_TPSConstellationCollectionData
+ __PROPERTIES_TPSConstellationTipData
+ ___108-[TPSTipsManager finalEligibleContentWithCollectionData:tipData:deliveryInfoMap:metadata:completionHandler:]_block_invoke
+ ___252-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:limitToCollectionIds:limitToDocumentIds:completionHandler:]_block_invoke
+ ___252-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:limitToCollectionIds:limitToDocumentIds:completionHandler:]_block_invoke_2
+ ___48-[TPSTipsManager buildCollectionLabelLookupMap:]_block_invoke
+ ___block_descriptor_129_e8_32s40s48s56bs64r72r80r88r96r104r112r120w_e5_v8?0l
+ ___block_descriptor_136_e8_32s40s48s56r64r72r80r88r96r104r112r120r128w_e24_v16?0?<v?"NSError">8l
+ ___block_descriptor_40_e8_32s_e31_q24?0"CBDevice"8"CBDevice"16l
+ ___block_descriptor_40_e8_32s_e39_v32?0"NSString"8"NSDictionary"16^B24l
+ ___block_descriptor_48_e8_32bs40r_e25_v24?0"NSSet"8"NSSet"16l
+ ___block_descriptor_56_e8_32s40s48r_e25_v32?0"CBDevice"8Q16^B24l
+ ___block_descriptor_72_e8_32s40s48bs56r64r_e34_v24?0"NSDictionary"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s56bs64r_e40_v16?0"TPSConstellationCollectionData"8l
+ ___block_descriptor_72_e8_32s40s48s56r64w_e24_v16?0?<v?"NSError">8l
+ ___block_descriptor_72_e8_32s40s48s56s64s_e40_v16?0"TPSConstellationCollectionData"8l
+ ___block_descriptor_80_e8_32s40s48bs56r64r72r_e24_v16?0?<v?"NSError">8l
+ ___block_descriptor_80_e8_32s40s48s56s64s72r_e24_v16?0?<v?"NSError">8l
+ ___block_descriptor_88_e8_32s40s48bs56r64r72r80r_e24_v16?0?<v?"NSError">8l
+ ___copy_helper_block_e8_32s40s48b56r64r72r
+ ___copy_helper_block_e8_32s40s48b56r64r72r80r
+ ___copy_helper_block_e8_32s40s48s56b64r72r80r88r96r104r112r120w
+ ___copy_helper_block_e8_32s40s48s56r64r72r80r88r96r104r112r120r128w
+ ___copy_helper_block_e8_32s40s48s56r64w
+ ___destroy_helper_block_e8_32s40s48s56r64r72r80r
+ ___destroy_helper_block_e8_32s40s48s56r64r72r80r88r96r104r112r120r128w
+ ___destroy_helper_block_e8_32s40s48s56r64w
+ ___destroy_helper_block_e8_32s40s48s56s64r72r80r88r96r104r112r120w
+ __block_literal_global.290
+ __block_literal_global.3
+ _kTPSCapabilityGenerativeModelsWasEverAvailable
+ _objc_msgSend$accountsWithCompletion:
+ _objc_msgSend$airPodsDeviceInfo
+ _objc_msgSend$alt
+ _objc_msgSend$altTextRepresentationForContent:
+ _objc_msgSend$appGroupIdentifier
+ _objc_msgSend$attributeForKey:
+ _objc_msgSend$attributeSet
+ _objc_msgSend$availableCollectionSections
+ _objc_msgSend$beginIndexBatch
+ _objc_msgSend$bodyContent
+ _objc_msgSend$bodyText
+ _objc_msgSend$buildCollectionLabelLookupMap:
+ _objc_msgSend$closeAndReturnError:
+ _objc_msgSend$collectionDeliveryInfoMap
+ _objc_msgSend$collectionIdToCollectionLabelMap
+ _objc_msgSend$collectionSections
+ _objc_msgSend$collections
+ _objc_msgSend$containerURLForSecurityApplicationGroupIdentifier:
+ _objc_msgSend$contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:limitToCollectionIds:limitToDocumentIds:completionHandler:
+ _objc_msgSend$contextualTipIdentifiers
+ _objc_msgSend$createDirectoryAtURL:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$createFileAtPath:contents:attributes:
+ _objc_msgSend$createFilteredPayload:withTipIds:fromTipDeliveryInfoMap:
+ _objc_msgSend$defaultEnvironment
+ _objc_msgSend$deleteAllSearchableItemsWithCompletionHandler:
+ _objc_msgSend$deleteSearchableItemsWithDomainIdentifiers:completionHandler:
+ _objc_msgSend$deleteSearchableItemsWithIdentifiers:completionHandler:
+ _objc_msgSend$deliveryInfoMap
+ _objc_msgSend$deviceName
+ _objc_msgSend$deviceSymbol
+ _objc_msgSend$deviceType
+ _objc_msgSend$devicesWithDiscoveryFlags:error:
+ _objc_msgSend$endIndexBatchWithClientState:completionHandler:
+ _objc_msgSend$extractTipIdsFromCollections:usingLookupMap:
+ _objc_msgSend$familyID
+ _objc_msgSend$fetchLastClientStateWithCompletionHandler:
+ _objc_msgSend$fileHandleForReadingFromURL:error:
+ _objc_msgSend$fileHandleForWritingToURL:error:
+ _objc_msgSend$filteredPayload:forCollectionIds:
+ _objc_msgSend$filteredPayload:forDocumentIds:
+ _objc_msgSend$finalEligibleContentWithCollectionData:tipData:deliveryInfoMap:metadata:completionHandler:
+ _objc_msgSend$firmwareVersion
+ _objc_msgSend$fullContent
+ _objc_msgSend$fullContentAssets
+ _objc_msgSend$fullTipMap
+ _objc_msgSend$getSubscriptionEntitlementsForSegment:ignoreCaches:isBackground:requestingBundleId:withCacheInfoResultHandler:
+ _objc_msgSend$homePodDeviceInfo
+ _objc_msgSend$iPadDeviceInfoUsingDataSource:
+ _objc_msgSend$iPhoneDeviceInfoUsingDataSource:
+ _objc_msgSend$inAppAdamID
+ _objc_msgSend$indexSearchableItems:completionHandler:
+ _objc_msgSend$initWithCapacity:
+ _objc_msgSend$initWithContentType:
+ _objc_msgSend$initWithName:protectionClass:bundleIdentifier:
+ _objc_msgSend$initWithTargetContext:
+ _objc_msgSend$initWithTransactionName:
+ _objc_msgSend$initWithUniqueIdentifier:domainIdentifier:attributeSet:
+ _objc_msgSend$integerForKey:
+ _objc_msgSend$isLinkedArticle
+ _objc_msgSend$isPhoneUI
+ _objc_msgSend$keywords
+ _objc_msgSend$lastModifiedDate
+ _objc_msgSend$longLongValue
+ _objc_msgSend$macDeviceInfoUsingDataSource:
+ _objc_msgSend$offerID
+ _objc_msgSend$productID
+ _objc_msgSend$removeCollections:
+ _objc_msgSend$removeItemAtURL:error:
+ _objc_msgSend$setAttributeSet:
+ _objc_msgSend$setAvailableCollectionSections:
+ _objc_msgSend$setCollectionDeliveryInfoMap:
+ _objc_msgSend$setCollectionIdToCollectionLabelMap:
+ _objc_msgSend$setCollections:
+ _objc_msgSend$setContentDescription:
+ _objc_msgSend$setContentURL:
+ _objc_msgSend$setContextualTipIdentifiers:
+ _objc_msgSend$setDarkThumbnailURL:
+ _objc_msgSend$setDeliveryInfoMap:
+ _objc_msgSend$setDisableSearchInSpotlight:
+ _objc_msgSend$setDomainIdentifier:
+ _objc_msgSend$setExpirationDate:
+ _objc_msgSend$setFullTipMap:
+ _objc_msgSend$setKeywords:
+ _objc_msgSend$setKind:
+ _objc_msgSend$setQualityOfService:
+ _objc_msgSend$setTextContent:
+ _objc_msgSend$setThumbnailURL:
+ _objc_msgSend$setUniqueIdentifier:
+ _objc_msgSend$setVersion:
+ _objc_msgSend$spotlightBundleIdentifier
+ _objc_msgSend$supportSiteURL
+ _objc_msgSend$supportsCloudDeviceUserGuide
+ _objc_msgSend$tileContent
+ _objc_msgSend$tps_userLanguageCode
+ _objc_msgSend$tvDeviceInfoUsingDataSource:
+ _objc_msgSend$unarchivedObjectOfClasses:fromData:error:
+ _objc_msgSend$userGuideURLForIdentifier:version:platformIndependent:subPath:
+ _objc_msgSend$vendorID
+ _objc_msgSend$visionProDeviceInfoUsingDataSource:
+ _objc_msgSend$watchDeviceInfo
+ _objc_msgSend$watchDeviceInfoUsingDataSource:
+ _swift_willThrowTypedImpl
+ _symbolic SDySSSo12NSDictionaryCGSg
+ _symbolic SDySo8NSStringCSo12NSDictionaryCGSg
+ _symbolic SaySSGSg
+ _symbolic SaySo12NSDictionaryCGSg
+ _symbolic ShySSGSg
+ _symbolic _____ 10TipsDaemon20ConstellationTipDataC
+ _symbolic _____ 10TipsDaemon27ConstellationCollectionDataC
+ _symbolic _____ 10TipsDaemon42GenerativeModelsWasEverAvailableValidationC
+ _symbolic _____Sg 18AppIntentsServices13SchemaVersionV
+ block_copy_helper.78
+ block_copy_helper.81
+ block_copy_helper.85
+ block_copy_helper.95
+ block_descriptor.80
+ block_descriptor.83
+ block_descriptor.87
+ block_descriptor.97
+ block_destroy_helper.79
+ block_destroy_helper.82
+ block_destroy_helper.86
+ block_destroy_helper.96
- +[TPSUserTypesValidation isInternalBuild]
- -[TPSBluetoothChecker bluetoothManager]
- -[TPSBluetoothChecker bluetoothPairedForProductID:]
- -[TPSBluetoothChecker bluetoothPairedForProductID:minimumVersion:]
- -[TPSBluetoothChecker initializeBTManager]
- -[TPSBluetoothChecker setBluetoothManager:]
- -[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:completionHandler:]
- -[TPSTipsManager finalEligibleContentWithCollections:collectionsMap:collectionDeliveryInfoMap:eligibleTipIdentifiers:eligibleContextualTipIdentifiers:allFullTipsMap:tipDeliveryInfoMap:deliveryInfoMap:metadata:completionHandler:]
- GCC_except_table129
- GCC_except_table148
- GCC_except_table161
- GCC_except_table168
- GCC_except_table177
- GCC_except_table182
- GCC_except_table198
- GCC_except_table20
- GCC_except_table54
- GCC_except_table55
- GCC_except_table62
- GCC_except_table79
- OBJC_IVAR_$_TPSBluetoothChecker._bluetoothManager
- _OBJC_CLASS_$_BluetoothManager
- __122-[TPSTipsManager requestWithURL:identifier:attributionIdentifier:requestType:priority:shouldDeferBlock:completionHandler:]_block_invoke.152
- __122-[TPSTipsManager requestWithURL:identifier:attributionIdentifier:requestType:priority:shouldDeferBlock:completionHandler:]_block_invoke.153
- __212-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:completionHandler:]_block_invoke.146
- __212-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:completionHandler:]_block_invoke.148
- __212-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:completionHandler:]_block_invoke_2.147
- __212-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:completionHandler:]_block_invoke_2.149
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.157
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.164
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.171
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.186
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.191
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.195
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.200
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.209
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.219
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.227
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke.238
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.165
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.172
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.187
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.196
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.202
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.210
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.220
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.229
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.229.cold.1
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.240
- __221-[TPSTipsManager contentWithMetaDictionary:documentsDictionary:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:userGuideEligibility:preferredNotificationIdentifiers:completionHandler:]_block_invoke_2.240.cold.1
- __228-[TPSTipsManager finalEligibleContentWithCollections:collectionsMap:collectionDeliveryInfoMap:eligibleTipIdentifiers:eligibleContextualTipIdentifiers:allFullTipsMap:tipDeliveryInfoMap:deliveryInfoMap:metadata:completionHandler:]_block_invoke.295
- __52-[TPSTipsManager welcomeDocumentFromContentPackage:]_block_invoke.325
- __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke.306
- __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke.314
- __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke.319
- __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke_2.308
- __65-[TPSTipsManager reindexAllSearchableItemsWithCompletionHandler:]_block_invoke_2.308.cold.1
- __66-[TPSTipsManager processTipDocumentsDictionary:completionHandler:]_block_invoke.252
- __75-[TPSTipsManager processClientConditions:targetingCache:completionHandler:]_block_invoke.288
- __75-[TPSTipsManager processClientConditions:targetingCache:completionHandler:]_block_invoke.289
- __75-[TPSTipsManager processClientConditions:targetingCache:completionHandler:]_block_invoke.289.cold.1
- __75-[TPSTipsManager processClientConditions:targetingCache:completionHandler:]_block_invoke.290
- __85+[TPSBluetoothChecker bluetoothPairedForProductIDs:minimumVersion:withPairedDevices:]_block_invoke.14
- __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.266
- __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.266.cold.1
- __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.268
- __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.268.cold.1
- __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.275
- __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.280
- __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke.283
- __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke_2.281
- __91-[TPSTipsManager processTipsDeliveryInfo:deliveryInfoMap:targetingCache:completionHandler:]_block_invoke_2.284
- ___212-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:completionHandler:]_block_invoke
- ___212-[TPSTipsManager contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:completionHandler:]_block_invoke_2
- ___228-[TPSTipsManager finalEligibleContentWithCollections:collectionsMap:collectionDeliveryInfoMap:eligibleTipIdentifiers:eligibleContextualTipIdentifiers:allFullTipsMap:tipDeliveryInfoMap:deliveryInfoMap:metadata:completionHandler:]_block_invoke
- ___42-[TPSBluetoothChecker initializeBTManager]_block_invoke
- ___block_descriptor_120_e8_32s40s48s56s64s72r80r88r96r104r112r_e24_v16?0?<v?"NSError">8l
- ___block_descriptor_145_e8_32s40s48s56bs64r72r80r88r96r104r112r120r128r136w_e5_v8?0l
- ___block_descriptor_176_e8_32s40s48s56s64r72r80r88r96r104r112r120r128r136r144r152r160r168w_e24_v16?0?<v?"NSError">8l
- ___block_descriptor_40_e8_32s_e45_q24?0"BluetoothDevice"8"BluetoothDevice"16l
- ___block_descriptor_56_e8_32bs40r48r_e25_v24?0"NSSet"8"NSSet"16l
- ___block_descriptor_56_e8_32bs40r48r_e34_v24?0"NSDictionary"8"NSError"16l
- ___block_descriptor_56_e8_32s40s48r_e15_v32?08Q16^B24l
- ___block_descriptor_72_e8_32s40bs48r56r64r_e24_v16?0?<v?"NSError">8l
- ___block_descriptor_72_e8_32s40s48s56s64s_e80_v48?0"NSArray"8"NSArray"16"NSDictionary"24"NSDictionary"32"NSDictionary"40l
- ___block_descriptor_80_e8_32bs40r48r56r64r72r_e80_v48?0"NSArray"8"NSArray"16"NSDictionary"24"NSDictionary"32"NSDictionary"40l
- ___block_descriptor_80_e8_32s40bs48r56r64r72r_e24_v16?0?<v?"NSError">8l
- ___block_descriptor_80_e8_32s40s48s56r64r72w_e24_v16?0?<v?"NSError">8l
- ___copy_helper_block_e8_32b40r48r
- ___copy_helper_block_e8_32b40r48r56r64r72r
- ___copy_helper_block_e8_32s40b48r56r64r
- ___copy_helper_block_e8_32s40b48r56r64r72r
- ___copy_helper_block_e8_32s40s48s56b64r72r80r88r96r104r112r120r128r136w
- ___copy_helper_block_e8_32s40s48s56r64r72w
- ___copy_helper_block_e8_32s40s48s56s64r72r80r88r96r104r112r120r128r136r144r152r160r168w
- ___copy_helper_block_e8_32s40s48s56s64s72r80r88r96r104r112r
- ___destroy_helper_block_e8_32s40r48r56r64r72r
- ___destroy_helper_block_e8_32s40s48r56r64r
- ___destroy_helper_block_e8_32s40s48r56r64r72r
- ___destroy_helper_block_e8_32s40s48s56r64r72w
- ___destroy_helper_block_e8_32s40s48s56s64r72r80r88r96r104r112r120r128r136r144r152r160r168w
- ___destroy_helper_block_e8_32s40s48s56s64r72r80r88r96r104r112r120r128r136w
- ___destroy_helper_block_e8_32s40s48s56s64s72r80r88r96r104r112r
- ___swift_mutable_project_boxed_opaque_existential_0
- __block_literal_global.286
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_TipsDaemon
- _keypath_setTm
- _objc_msgSend$accessoryInfo
- _objc_msgSend$bluetoothManager
- _objc_msgSend$bluetoothPairedForProductID:minimumVersion:
- _objc_msgSend$contentFromOrigin:systemEducationRequest:processTipKitContent:contextualEligibility:widgetEligibility:notificationEligibility:preferredNotificationIdentifiers:shouldDeferBlock:completionHandler:
- _objc_msgSend$finalEligibleContentWithCollections:collectionsMap:collectionDeliveryInfoMap:eligibleTipIdentifiers:eligibleContextualTipIdentifiers:allFullTipsMap:tipDeliveryInfoMap:deliveryInfoMap:metadata:completionHandler:
- _objc_msgSend$initializeBTManager
- _objc_msgSend$productId
- _objc_msgSend$setBluetoothManager:
- _objc_msgSend$setSharedInstanceQueue:
- _objc_msgSend$vendorId
- _swift_makeBoxUnique
- block_copy_helper.23
- block_copy_helper.77
- block_copy_helper.80
- block_copy_helper.83
- block_copy_helper.94
- block_descriptor.25
- block_descriptor.79
- block_descriptor.82
- block_descriptor.85
- block_descriptor.96
- block_destroy_helper.24
- block_destroy_helper.78
- block_destroy_helper.81
- block_destroy_helper.84
- block_destroy_helper.95

```
