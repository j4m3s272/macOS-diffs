## SPOwner

> `/System/Library/PrivateFrameworks/SPOwner.framework/Versions/A/SPOwner`

```diff

-423.23.11.19.4
-  __TEXT.__text: 0x7e470
-  __TEXT.__auth_stubs: 0xb40
-  __TEXT.__objc_methlist: 0xb31c
-  __TEXT.__cstring: 0x6667
+423.24.7.18.40
+  __TEXT.__text: 0x80c08
+  __TEXT.__auth_stubs: 0xb20
+  __TEXT.__objc_methlist: 0xb344
+  __TEXT.__cstring: 0x6557
   __TEXT.__const: 0x498
-  __TEXT.__gcc_except_tab: 0x1c10
-  __TEXT.__oslogstring: 0x7818
+  __TEXT.__gcc_except_tab: 0x1ccc
+  __TEXT.__oslogstring: 0x7858
   __TEXT.__swift5_typeref: 0x124
   __TEXT.__swift5_fieldmd: 0xfc
   __TEXT.__constg_swiftt: 0xfc

   __TEXT.__swift_as_entry: 0x1c
   __TEXT.__swift5_capture: 0x60
   __TEXT.__swift_as_ret: 0x18
-  __TEXT.__unwind_info: 0x2348
-  __TEXT.__eh_frame: 0x278
-  __TEXT.__objc_classname: 0x12fb
-  __TEXT.__objc_methname: 0x1306e
-  __TEXT.__objc_methtype: 0x38db
-  __TEXT.__objc_stubs: 0xaae0
+  __TEXT.__unwind_info: 0x2798
+  __TEXT.__eh_frame: 0x2c0
+  __TEXT.__objc_classname: 0x138e
+  __TEXT.__objc_methname: 0x130af
+  __TEXT.__objc_methtype: 0x3918
+  __TEXT.__objc_stubs: 0xab20
   __DATA_CONST.__got: 0x5b8
   __DATA_CONST.__const: 0x860
   __DATA_CONST.__objc_classlist: 0x430
   __DATA_CONST.__objc_protolist: 0x1b8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3b98
+  __DATA_CONST.__objc_selrefs: 0x3ba0
   __DATA_CONST.__objc_protorefs: 0xc0
   __DATA_CONST.__objc_superrefs: 0x358
   __DATA_CONST.__objc_arraydata: 0x28
-  __AUTH_CONST.__auth_got: 0x5b0
+  __AUTH_CONST.__auth_got: 0x5a0
   __AUTH_CONST.__auth_ptr: 0x120
-  __AUTH_CONST.__const: 0x2118
+  __AUTH_CONST.__const: 0x2111
   __AUTH_CONST.__cfstring: 0x5d60
-  __AUTH_CONST.__objc_const: 0x13530
+  __AUTH_CONST.__objc_const: 0x13540
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0x10d8
   __DATA.__objc_ivar: 0xe44
-  __DATA.__data: 0x14e8
+  __DATA.__data: 0x14d8
   __DATA.__bss: 0x5a0
   __DATA_DIRTY.__objc_data: 0x1918
-  __DATA_DIRTY.__data: 0x1a8
+  __DATA_DIRTY.__data: 0x1b8
   __DATA_DIRTY.__bss: 0x368
   __DATA_DIRTY.__common: 0x20
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 2A5606C5-29BC-3705-A75C-A111C48743E6
-  Functions: 4167
-  Symbols:   8822
+  UUID: 9AA6CD26-46E7-3AF4-8A25-4EC12007B14F
+  Functions: 4178
+  Symbols:   8843
   CStrings:  0
 
Symbols:
+ -[SPOwnerSession ownerCheckForBeaconUUID:completion:]
+ GCC_except_table203
+ GCC_except_table205
+ GCC_except_table218
+ GCC_except_table223
+ GCC_except_table228
+ GCC_except_table233
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ __33-[SPOwnerSession executeCommand:]_block_invoke.291
+ __43-[SPOwnerSession beaconForUUID:completion:]_block_invoke.274
+ __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.351
+ __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.352
+ __49-[SPOwnerSession beaconForIdentifier:completion:]_block_invoke.277
+ __53-[SPOwnerSession ownerCheckForBeaconUUID:completion:]_block_invoke.366
+ __54-[SPOwnerSession beaconGroupForIdentifier:completion:]_block_invoke.278
+ __57-[SPMetadataFetchingSession fetchProductData:completion:]_block_invoke.216
+ __57-[SPOwnerSession fetchHawkeyeFirmwareVersion:completion:]_block_invoke.365
+ __58-[SPOwnerSession hasAccessoryWithCapabilities:completion:]_block_invoke.279
+ __59-[SPMetadataFetchingSession fetchModelNameData:completion:]_block_invoke.218
+ __61-[SPMetadataFetchingSession fetchBatteryTypeData:completion:]_block_invoke.223
+ __62-[SPMetadataFetchingSession fetchiCloudIdentifier:completion:]_block_invoke.230
+ __63-[SPMetadataFetchingSession fetchBatteryStatusData:completion:]_block_invoke.224
+ __63-[SPMetadataFetchingSession fetchCurrentPrimaryKey:completion:]_block_invoke.229
+ __63-[SPOwnerSession fetchUnauthorizedEncryptedPayload:completion:]_block_invoke.364
+ __64-[SPMetadataFetchingSession fetchModelColorCodeData:completion:]_block_invoke.225
+ __65-[SPMetadataFetchingSession fetchFirmwareVersionData:completion:]_block_invoke.222
+ __65-[SPMetadataFetchingSession fetchProtocolVersionData:completion:]_block_invoke.220
+ __65-[SPOwnerSession readAISMetadataFromBeaconIdentifier:completion:]_block_invoke.386
+ __66-[SPMetadataFetchingSession fetchManufacturerNameData:completion:]_block_invoke.217
+ __67-[SPMetadataFetchingSession fetchAccessoryCategoryData:completion:]_block_invoke.219
+ __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.294
+ __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.294.cold.1
+ __68-[SPOwnerSession readRawAISMetadataFromBeaconIdentifier:completion:]_block_invoke.383
+ __71-[SPMetadataFetchingSession fetchAccessoryCapabilitiesData:completion:]_block_invoke.221
+ __73-[SPOwnerSession stopFetchingUnauthorizedEncryptedPayloadWithCompletion:]_block_invoke.367
+ __76-[SPMetadataFetchingSession executeAccessoryCommand:forBeaconId:completion:]_block_invoke.226
+ __80-[SPOwnerSession peripheralConnectionMaterialForAccessoryIdentifier:completion:]_block_invoke.368
+ __80-[SPOwnerSession readAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.379
+ __83-[SPOwnerSession readRawAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.375
+ __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke.339
+ __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_2.340
+ __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_3.341
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.304
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.304.cold.1
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.308
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.309
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.313
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.317
+ __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke_2.318
+ ___53-[SPOwnerSession ownerCheckForBeaconUUID:completion:]_block_invoke
+ __block_literal_global.325
+ __block_literal_global.333
+ _objc_msgSend$init
+ _objc_msgSend$ownerCheckForBeaconUUID:completion:
- GCC_except_table202
- GCC_except_table215
- GCC_except_table220
- GCC_except_table225
- GCC_except_table230
- __33-[SPOwnerSession executeCommand:]_block_invoke.289
- __43-[SPOwnerSession beaconForUUID:completion:]_block_invoke.272
- __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.349
- __44-[SPOwnerSession executeUTPlaySoundCommand:]_block_invoke.350
- __49-[SPOwnerSession beaconForIdentifier:completion:]_block_invoke.275
- __54-[SPOwnerSession beaconGroupForIdentifier:completion:]_block_invoke.276
- __57-[SPMetadataFetchingSession fetchProductData:completion:]_block_invoke.214
- __57-[SPOwnerSession fetchHawkeyeFirmwareVersion:completion:]_block_invoke.363
- __58-[SPOwnerSession hasAccessoryWithCapabilities:completion:]_block_invoke.277
- __59-[SPMetadataFetchingSession fetchModelNameData:completion:]_block_invoke.216
- __61-[SPMetadataFetchingSession fetchBatteryTypeData:completion:]_block_invoke.221
- __62-[SPMetadataFetchingSession fetchiCloudIdentifier:completion:]_block_invoke.228
- __63-[SPMetadataFetchingSession fetchBatteryStatusData:completion:]_block_invoke.222
- __63-[SPMetadataFetchingSession fetchCurrentPrimaryKey:completion:]_block_invoke.227
- __63-[SPOwnerSession fetchUnauthorizedEncryptedPayload:completion:]_block_invoke.362
- __64-[SPMetadataFetchingSession fetchModelColorCodeData:completion:]_block_invoke.223
- __65-[SPMetadataFetchingSession fetchFirmwareVersionData:completion:]_block_invoke.220
- __65-[SPMetadataFetchingSession fetchProtocolVersionData:completion:]_block_invoke.218
- __65-[SPOwnerSession readAISMetadataFromBeaconIdentifier:completion:]_block_invoke.383
- __66-[SPMetadataFetchingSession fetchManufacturerNameData:completion:]_block_invoke.215
- __67-[SPMetadataFetchingSession fetchAccessoryCategoryData:completion:]_block_invoke.217
- __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.292
- __67-[SPOwnerSession finishBeaconGroupFuture:command:commandIssueDate:]_block_invoke.292.cold.1
- __68-[SPOwnerSession readRawAISMetadataFromBeaconIdentifier:completion:]_block_invoke.380
- __71-[SPMetadataFetchingSession fetchAccessoryCapabilitiesData:completion:]_block_invoke.219
- __73-[SPOwnerSession stopFetchingUnauthorizedEncryptedPayloadWithCompletion:]_block_invoke.364
- __76-[SPMetadataFetchingSession executeAccessoryCommand:forBeaconId:completion:]_block_invoke.224
- __80-[SPOwnerSession peripheralConnectionMaterialForAccessoryIdentifier:completion:]_block_invoke.365
- __80-[SPOwnerSession readAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.376
- __83-[SPOwnerSession readRawAISMetadataFromMACAddress:useOwnerControlPoint:completion:]_block_invoke.372
- __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke.337
- __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_2.338
- __93-[SPOwnerSession startUpdatingApplicationBeaconsWithContext:collectionDifference:completion:]_block_invoke_3.339
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.302
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.302.cold.1
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.306
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.307
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.311
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke.315
- __98-[SPOwnerSession addBeaconChangedListener:beaconUUID:taskName:commandIdentifier:commandIssueDate:]_block_invoke_2.316
- __block_literal_global.323
- __block_literal_global.331
- _objc_retainAutoreleaseReturnValue

```
