## SPOwner

> `/System/Library/PrivateFrameworks/SPOwner.framework/Versions/A/SPOwner`

```diff

-423.20.6.9.23
-  __TEXT.__text: 0x7dacc
+423.21.7.14.18
+  __TEXT.__text: 0x7e1c8
   __TEXT.__auth_stubs: 0xb40
-  __TEXT.__objc_methlist: 0xb274
-  __TEXT.__cstring: 0x65d7
-  __TEXT.__const: 0x480
-  __TEXT.__gcc_except_tab: 0x1bfc
-  __TEXT.__oslogstring: 0x7758
+  __TEXT.__objc_methlist: 0xb2ec
+  __TEXT.__cstring: 0x6637
+  __TEXT.__const: 0x498
+  __TEXT.__gcc_except_tab: 0x1c10
+  __TEXT.__oslogstring: 0x77b8
   __TEXT.__swift5_typeref: 0x124
   __TEXT.__swift5_fieldmd: 0xfc
   __TEXT.__constg_swiftt: 0xfc

   __TEXT.__swift_as_entry: 0x1c
   __TEXT.__swift5_capture: 0x60
   __TEXT.__swift_as_ret: 0x18
-  __TEXT.__unwind_info: 0x2330
+  __TEXT.__unwind_info: 0x2340
   __TEXT.__eh_frame: 0x278
-  __TEXT.__objc_classname: 0x12fc
-  __TEXT.__objc_methname: 0x12f5b
-  __TEXT.__objc_methtype: 0x38ac
-  __TEXT.__objc_stubs: 0xa9e0
+  __TEXT.__objc_classname: 0x12fb
+  __TEXT.__objc_methname: 0x1302d
+  __TEXT.__objc_methtype: 0x38a9
+  __TEXT.__objc_stubs: 0xaac0
   __DATA_CONST.__got: 0x5b8
-  __DATA_CONST.__const: 0x850
+  __DATA_CONST.__const: 0x858
   __DATA_CONST.__objc_classlist: 0x430
   __DATA_CONST.__objc_protolist: 0x1b8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3b58
+  __DATA_CONST.__objc_selrefs: 0x3b90
   __DATA_CONST.__objc_protorefs: 0xc0
   __DATA_CONST.__objc_superrefs: 0x358
   __DATA_CONST.__objc_arraydata: 0x28
   __AUTH_CONST.__auth_got: 0x5b0
   __AUTH_CONST.__auth_ptr: 0x120
   __AUTH_CONST.__const: 0x2118
-  __AUTH_CONST.__cfstring: 0x5d00
-  __AUTH_CONST.__objc_const: 0x134d8
+  __AUTH_CONST.__cfstring: 0x5d40
+  __AUTH_CONST.__objc_const: 0x134f8
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH.__objc_data: 0x1268
+  __AUTH.__objc_data: 0x10d8
   __DATA.__objc_ivar: 0xe40
-  __DATA.__data: 0x14d8
+  __DATA.__data: 0x14e8
   __DATA.__bss: 0x5a0
-  __DATA_DIRTY.__objc_data: 0x1788
-  __DATA_DIRTY.__data: 0x1b8
+  __DATA_DIRTY.__objc_data: 0x1918
+  __DATA_DIRTY.__data: 0x1a8
   __DATA_DIRTY.__bss: 0x368
   __DATA_DIRTY.__common: 0x20
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: F141102B-A938-3F7D-B71E-C7A0DC96058F
-  Functions: 4151
-  Symbols:   8794
+  UUID: 7F5C453B-1464-3104-A247-C05ADBBD9F04
+  Functions: 4162
+  Symbols:   8814
   CStrings:  0
 
Symbols:
+ +[SPBeaconTaskInformation errorByRemovingUserInfo:]
+ +[SPSimpleBeaconContext fmipItemContextForProductUUIDs:]
+ -[SPMetadataFetchingSession fetchCurrentPrimaryKey:completion:]
+ -[SPMetadataFetchingSession fetchiCloudIdentifier:completion:]
+ -[SPOwnerSession(SeparationMonitoring) publishUnificationEventForBeacons:]
+ -[SPSafeLocation initWithIdentifier:type:name:location:approvalState:]
+ -[SPSimpleBeaconContext initWithFetchProperties:matchingProductUUIDs:]
+ -[SPSimpleBeaconContext matchingProductUUIDs]
+ -[SPSimpleBeaconContext setMatchingProductUUIDs:]
+ GCC_except_table51
+ OBJC_IVAR_$_SPSimpleBeaconContext._matchingProductUUIDs
+ _SPSeparationAlertUserInfoAddressKey
+ __33-[SPOwnerSession executeCommand:]_block_invoke.286
+ __43-[SPOwnerSession beaconForUUID:completion:]_block_invoke.269
+ __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.346
+ __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.347
+ __49-[SPOwnerSession beaconForIdentifier:completion:]_block_invoke.272
+ __54-[SPOwnerSession beaconGroupForIdentifier:completion:]_block_invoke.273
+ __57-[SPMetadataFetchingSession fetchProductData:completion:]_block_invoke.208
+ __57-[SPOwnerSession fetchHawkeyeFirmwareVersion:completion:]_block_invoke.360
+ __58-[SPOwnerSession hasAccessoryWithCapabilities:completion:]_block_invoke.274
+ __59-[SPMetadataFetchingSession fetchModelNameData:completion:]_block_invoke.210
+ __61-[SPMetadataFetchingSession fetchBatteryTypeData:completion:]_block_invoke.215
+ __62-[SPMetadataFetchingSession fetchiCloudIdentifier:completion:]_block_invoke.219
+ __63-[SPMetadataFetchingSession fetchBatteryStatusData:completion:]_block_invoke.216
+ __63-[SPMetadataFetchingSession fetchCurrentPrimaryKey:completion:]_block_invoke.218
+ __63-[SPOwnerSession fetchUnauthorizedEncryptedPayload:completion:]_block_invoke.359
+ __64-[SPMetadataFetchingSession fetchModelColorCodeData:completion:]_block_invoke.217
+ __65-[SPMetadataFetchingSession fetchFirmwareVersionData:completion:]_block_invoke.214
+ __65-[SPMetadataFetchingSession fetchProtocolVersionData:completion:]_block_invoke.212
+ __65-[SPOwnerSession readAISMetadataFromBeaconIdentifier:completion:]_block_invoke.380
+ __66-[SPMetadataFetchingSession fetchManufacturerNameData:completion:]_block_invoke.209
+ __67-[SPMetadataFetchingSession fetchAccessoryCategoryData:completion:]_block_invoke.211
+ __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.289
+ __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.289.cold.1
+ __68-[SPOwnerSession readRawAISMetadataFromBeaconIdentifier:completion:]_block_invoke.377
+ __71-[SPMetadataFetchingSession fetchAccessoryCapabilitiesData:completion:]_block_invoke.213
+ __73-[SPOwnerSession stopFetchingUnauthorizedEncryptedPayloadWithCompletion:]_block_invoke.361
+ __80-[SPOwnerSession peripheralConnectionMaterialForAccessoryIdentifier:completion:]_block_invoke.362
+ __80-[SPOwnerSession readAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.373
+ __83-[SPOwnerSession readRawAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.369
+ __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke.334
+ __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_2.335
+ __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_3.336
+ __95-[SPOwnerSession(SeparationMonitoring) startRefreshingBeaconsForSeparationMonitoringWithBlock:]_block_invoke.36
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.299.cold.1
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.303
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.312
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke_2.313
+ ___62-[SPMetadataFetchingSession fetchiCloudIdentifier:completion:]_block_invoke
+ ___63-[SPMetadataFetchingSession fetchCurrentPrimaryKey:completion:]_block_invoke
+ ___74-[SPOwnerSession(SeparationMonitoring) publishUnificationEventForBeacons:]_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.320
+ __block_literal_global.328
+ _objc_msgSend$domain
+ _objc_msgSend$errorByRemovingUserInfo:
+ _objc_msgSend$fetchCurrentPrimaryKey:completion:
+ _objc_msgSend$fetchiCloudIdentifier:completion:
+ _objc_msgSend$initWithFetchProperties:matchingProductUUIDs:
+ _objc_msgSend$initWithIdentifier:type:name:location:approvalState:
+ _objc_msgSend$matchingProductUUIDs
+ _objc_msgSend$publishUnificationEventForBeacons:
+ _objc_msgSend$setMatchingProductUUIDs:
- -[SPSafeLocation associatedBeacons]
- -[SPSafeLocation initWithIdentifier:type:name:location:associatedBeacons:approvalState:]
- -[SPSafeLocation setAssociatedBeacons:]
- OBJC_IVAR_$_SPSafeLocation._associatedBeacons
- __33-[SPOwnerSession executeCommand:]_block_invoke.282
- __43-[SPOwnerSession beaconForUUID:completion:]_block_invoke.265
- __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.342
- __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.343
- __49-[SPOwnerSession beaconForIdentifier:completion:]_block_invoke.268
- __54-[SPOwnerSession beaconGroupForIdentifier:completion:]_block_invoke.269
- __57-[SPMetadataFetchingSession fetchProductData:completion:]_block_invoke.204
- __57-[SPOwnerSession fetchHawkeyeFirmwareVersion:completion:]_block_invoke.356
- __58-[SPOwnerSession hasAccessoryWithCapabilities:completion:]_block_invoke.270
- __59-[SPMetadataFetchingSession fetchModelNameData:completion:]_block_invoke.206
- __61-[SPMetadataFetchingSession fetchBatteryTypeData:completion:]_block_invoke.211
- __63-[SPMetadataFetchingSession fetchBatteryStatusData:completion:]_block_invoke.212
- __63-[SPOwnerSession fetchUnauthorizedEncryptedPayload:completion:]_block_invoke.355
- __64-[SPMetadataFetchingSession fetchModelColorCodeData:completion:]_block_invoke.213
- __65-[SPMetadataFetchingSession fetchFirmwareVersionData:completion:]_block_invoke.210
- __65-[SPMetadataFetchingSession fetchProtocolVersionData:completion:]_block_invoke.208
- __65-[SPOwnerSession readAISMetadataFromBeaconIdentifier:completion:]_block_invoke.376
- __66-[SPMetadataFetchingSession fetchManufacturerNameData:completion:]_block_invoke.205
- __67-[SPMetadataFetchingSession fetchAccessoryCategoryData:completion:]_block_invoke.207
- __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.285
- __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.285.cold.1
- __68-[SPOwnerSession readRawAISMetadataFromBeaconIdentifier:completion:]_block_invoke.373
- __71-[SPMetadataFetchingSession fetchAccessoryCapabilitiesData:completion:]_block_invoke.209
- __73-[SPOwnerSession stopFetchingUnauthorizedEncryptedPayloadWithCompletion:]_block_invoke.357
- __80-[SPOwnerSession peripheralConnectionMaterialForAccessoryIdentifier:completion:]_block_invoke.358
- __80-[SPOwnerSession readAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.369
- __83-[SPOwnerSession readRawAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.365
- __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke.330
- __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_2.331
- __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_3.332
- __95-[SPOwnerSession(SeparationMonitoring) startRefreshingBeaconsForSeparationMonitoringWithBlock:]_block_invoke.33
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.295
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.295.cold.1
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.300
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke_2.309
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.316
- __block_literal_global.324
- _objc_msgSend$associatedBeacons
- _objc_msgSend$initWithIdentifier:type:name:location:associatedBeacons:approvalState:

```
