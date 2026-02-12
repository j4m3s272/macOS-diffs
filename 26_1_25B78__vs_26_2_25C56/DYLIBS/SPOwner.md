## SPOwner

> `/System/Library/PrivateFrameworks/SPOwner.framework/Versions/A/SPOwner`

```diff

-423.21.7.14.18
-  __TEXT.__text: 0x7e1c8
+423.22.10.4.7
+  __TEXT.__text: 0x7e464
   __TEXT.__auth_stubs: 0xb40
-  __TEXT.__objc_methlist: 0xb2ec
-  __TEXT.__cstring: 0x6637
+  __TEXT.__objc_methlist: 0xb31c
+  __TEXT.__cstring: 0x6667
   __TEXT.__const: 0x498
   __TEXT.__gcc_except_tab: 0x1c10
-  __TEXT.__oslogstring: 0x77b8
+  __TEXT.__oslogstring: 0x7818
   __TEXT.__swift5_typeref: 0x124
   __TEXT.__swift5_fieldmd: 0xfc
   __TEXT.__constg_swiftt: 0xfc

   __TEXT.__swift_as_entry: 0x1c
   __TEXT.__swift5_capture: 0x60
   __TEXT.__swift_as_ret: 0x18
-  __TEXT.__unwind_info: 0x2340
+  __TEXT.__unwind_info: 0x2348
   __TEXT.__eh_frame: 0x278
   __TEXT.__objc_classname: 0x12fb
-  __TEXT.__objc_methname: 0x1302d
-  __TEXT.__objc_methtype: 0x38a9
-  __TEXT.__objc_stubs: 0xaac0
+  __TEXT.__objc_methname: 0x1306e
+  __TEXT.__objc_methtype: 0x38db
+  __TEXT.__objc_stubs: 0xaae0
   __DATA_CONST.__got: 0x5b8
-  __DATA_CONST.__const: 0x858
+  __DATA_CONST.__const: 0x860
   __DATA_CONST.__objc_classlist: 0x430
   __DATA_CONST.__objc_protolist: 0x1b8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3b90
+  __DATA_CONST.__objc_selrefs: 0x3b98
   __DATA_CONST.__objc_protorefs: 0xc0
   __DATA_CONST.__objc_superrefs: 0x358
   __DATA_CONST.__objc_arraydata: 0x28
   __AUTH_CONST.__auth_got: 0x5b0
   __AUTH_CONST.__auth_ptr: 0x120
   __AUTH_CONST.__const: 0x2118
-  __AUTH_CONST.__cfstring: 0x5d40
-  __AUTH_CONST.__objc_const: 0x134f8
+  __AUTH_CONST.__cfstring: 0x5d60
+  __AUTH_CONST.__objc_const: 0x13530
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0x10d8
-  __DATA.__objc_ivar: 0xe40
+  __DATA.__objc_ivar: 0xe44
   __DATA.__data: 0x14e8
   __DATA.__bss: 0x5a0
   __DATA_DIRTY.__objc_data: 0x1918

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 7F5C453B-1464-3104-A247-C05ADBBD9F04
-  Functions: 4162
-  Symbols:   8814
+  UUID: 3CBC7DF5-87C4-3692-A176-B7800A2B85FC
+  Functions: 4167
+  Symbols:   8822
   CStrings:  0
 
Symbols:
+ -[SPDiscoveredAccessoryMetadata networkId]
+ -[SPDiscoveredAccessoryMetadata setNetworkId:]
+ -[SPMetadataFetchingSession executeAccessoryCommand:forBeaconId:completion:]
+ OBJC_IVAR_$_SPDiscoveredAccessoryMetadata._networkId
+ _SPMetadataFetchingSessionErrorDomain
+ __33-[SPMetadataFetchingSession init]_block_invoke.4
+ __33-[SPOwnerSession executeCommand:]_block_invoke.289
+ __43-[SPOwnerSession beaconForUUID:completion:]_block_invoke.272
+ __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.349
+ __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.350
+ __49-[SPOwnerSession beaconForIdentifier:completion:]_block_invoke.275
+ __54-[SPOwnerSession beaconGroupForIdentifier:completion:]_block_invoke.276
+ __57-[SPMetadataFetchingSession fetchProductData:completion:]_block_invoke.214
+ __57-[SPOwnerSession fetchHawkeyeFirmwareVersion:completion:]_block_invoke.363
+ __58-[SPOwnerSession hasAccessoryWithCapabilities:completion:]_block_invoke.277
+ __59-[SPMetadataFetchingSession fetchModelNameData:completion:]_block_invoke.216
+ __61-[SPMetadataFetchingSession fetchBatteryTypeData:completion:]_block_invoke.221
+ __62-[SPMetadataFetchingSession fetchiCloudIdentifier:completion:]_block_invoke.228
+ __63-[SPMetadataFetchingSession fetchBatteryStatusData:completion:]_block_invoke.222
+ __63-[SPMetadataFetchingSession fetchCurrentPrimaryKey:completion:]_block_invoke.227
+ __63-[SPOwnerSession fetchUnauthorizedEncryptedPayload:completion:]_block_invoke.362
+ __64-[SPMetadataFetchingSession fetchModelColorCodeData:completion:]_block_invoke.223
+ __65-[SPMetadataFetchingSession fetchFirmwareVersionData:completion:]_block_invoke.220
+ __65-[SPMetadataFetchingSession fetchProtocolVersionData:completion:]_block_invoke.218
+ __65-[SPOwnerSession readAISMetadataFromBeaconIdentifier:completion:]_block_invoke.383
+ __66-[SPMetadataFetchingSession fetchManufacturerNameData:completion:]_block_invoke.215
+ __67-[SPMetadataFetchingSession fetchAccessoryCategoryData:completion:]_block_invoke.217
+ __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.292
+ __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.292.cold.1
+ __68-[SPOwnerSession readRawAISMetadataFromBeaconIdentifier:completion:]_block_invoke.380
+ __71-[SPMetadataFetchingSession fetchAccessoryCapabilitiesData:completion:]_block_invoke.219
+ __73-[SPOwnerSession stopFetchingUnauthorizedEncryptedPayloadWithCompletion:]_block_invoke.364
+ __76-[SPMetadataFetchingSession executeAccessoryCommand:forBeaconId:completion:]_block_invoke.224
+ __80-[SPOwnerSession peripheralConnectionMaterialForAccessoryIdentifier:completion:]_block_invoke.365
+ __80-[SPOwnerSession readAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.376
+ __83-[SPOwnerSession readRawAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.372
+ __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke.337
+ __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_2.338
+ __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_3.339
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.302
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.302.cold.1
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.306
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.307
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.311
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.315
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke_2.316
+ ___76-[SPMetadataFetchingSession executeAccessoryCommand:forBeaconId:completion:]_block_invoke
+ __block_literal_global.323
+ __block_literal_global.331
+ __block_literal_global.56
+ _objc_msgSend$executeAccessoryCommand:forBeaconId:completion:
- __33-[SPMetadataFetchingSession init]_block_invoke.3
- __33-[SPOwnerSession executeCommand:]_block_invoke.286
- __43-[SPOwnerSession beaconForUUID:completion:]_block_invoke.269
- __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.346
- __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.347
- __49-[SPOwnerSession beaconForIdentifier:completion:]_block_invoke.272
- __54-[SPOwnerSession beaconGroupForIdentifier:completion:]_block_invoke.273
- __57-[SPMetadataFetchingSession fetchProductData:completion:]_block_invoke.208
- __57-[SPOwnerSession fetchHawkeyeFirmwareVersion:completion:]_block_invoke.360
- __58-[SPOwnerSession hasAccessoryWithCapabilities:completion:]_block_invoke.274
- __59-[SPMetadataFetchingSession fetchModelNameData:completion:]_block_invoke.210
- __61-[SPMetadataFetchingSession fetchBatteryTypeData:completion:]_block_invoke.215
- __62-[SPMetadataFetchingSession fetchiCloudIdentifier:completion:]_block_invoke.219
- __63-[SPMetadataFetchingSession fetchBatteryStatusData:completion:]_block_invoke.216
- __63-[SPMetadataFetchingSession fetchCurrentPrimaryKey:completion:]_block_invoke.218
- __63-[SPOwnerSession fetchUnauthorizedEncryptedPayload:completion:]_block_invoke.359
- __64-[SPMetadataFetchingSession fetchModelColorCodeData:completion:]_block_invoke.217
- __65-[SPMetadataFetchingSession fetchFirmwareVersionData:completion:]_block_invoke.214
- __65-[SPMetadataFetchingSession fetchProtocolVersionData:completion:]_block_invoke.212
- __65-[SPOwnerSession readAISMetadataFromBeaconIdentifier:completion:]_block_invoke.380
- __66-[SPMetadataFetchingSession fetchManufacturerNameData:completion:]_block_invoke.209
- __67-[SPMetadataFetchingSession fetchAccessoryCategoryData:completion:]_block_invoke.211
- __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.289
- __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.289.cold.1
- __68-[SPOwnerSession readRawAISMetadataFromBeaconIdentifier:completion:]_block_invoke.377
- __71-[SPMetadataFetchingSession fetchAccessoryCapabilitiesData:completion:]_block_invoke.213
- __73-[SPOwnerSession stopFetchingUnauthorizedEncryptedPayloadWithCompletion:]_block_invoke.361
- __80-[SPOwnerSession peripheralConnectionMaterialForAccessoryIdentifier:completion:]_block_invoke.362
- __80-[SPOwnerSession readAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.373
- __83-[SPOwnerSession readRawAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.369
- __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke.334
- __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_2.335
- __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_3.336
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.299
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.299.cold.1
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.303
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.304
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.308
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.312
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke_2.313
- __block_literal_global.320
- __block_literal_global.328
- __block_literal_global.53

```
