## DMCUtilities

> `/System/Library/PrivateFrameworks/DMCUtilities.framework/Versions/A/DMCUtilities`

```diff

-55.80.4.0.0
-  __TEXT.__text: 0x307f8
-  __TEXT.__auth_stubs: 0xa60
-  __TEXT.__objc_methlist: 0x2a1c
-  __TEXT.__const: 0x138
-  __TEXT.__gcc_except_tab: 0x5e4
-  __TEXT.__cstring: 0x2cbb
-  __TEXT.__oslogstring: 0x45d8
+59.101.2.0.0
+  __TEXT.__text: 0x3224c
+  __TEXT.__auth_stubs: 0xa70
+  __TEXT.__objc_methlist: 0x2a94
+  __TEXT.__const: 0x150
+  __TEXT.__gcc_except_tab: 0x5ec
+  __TEXT.__cstring: 0x2d88
+  __TEXT.__oslogstring: 0x4672
   __TEXT.__dlopen_cstrs: 0x56
-  __TEXT.__unwind_info: 0xc28
+  __TEXT.__unwind_info: 0xc20
   __TEXT.__objc_classname: 0x4a6
-  __TEXT.__objc_methname: 0x8c13
+  __TEXT.__objc_methname: 0x8dff
   __TEXT.__objc_methtype: 0x115e
-  __TEXT.__objc_stubs: 0x5180
+  __TEXT.__objc_stubs: 0x5240
   __DATA_CONST.__got: 0x5f8
-  __DATA_CONST.__const: 0x690
+  __DATA_CONST.__const: 0x6b8
   __DATA_CONST.__objc_classlist: 0x180
   __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2110
+  __DATA_CONST.__objc_selrefs: 0x2168
   __DATA_CONST.__objc_superrefs: 0xc0
-  __AUTH_CONST.__auth_got: 0x540
+  __AUTH_CONST.__auth_got: 0x548
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1660
-  __AUTH_CONST.__cfstring: 0x3700
-  __AUTH_CONST.__objc_const: 0x41c0
+  __AUTH_CONST.__const: 0x16b0
+  __AUTH_CONST.__cfstring: 0x3800
+  __AUTH_CONST.__objc_const: 0x4220
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH.__objc_data: 0xdc0
-  __DATA.__objc_ivar: 0x1f4
+  __DATA.__objc_ivar: 0x1f8
   __DATA.__data: 0x2e8
-  __DATA.__bss: 0x5b8
+  __DATA.__bss: 0x5c8
   __DATA_DIRTY.__objc_data: 0x140
   __DATA_DIRTY.__bss: 0xb0
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libmis.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1F7FFC1E-C72F-31A9-BA5D-B29FBA983104
-  Functions: 1264
-  Symbols:   3357
+  UUID: 2A90F384-E98B-398B-9426-0F51DBAE8088
+  Functions: 1282
+  Symbols:   3394
   CStrings:  0
 
Symbols:
+ +[DMCFeatureFlags isAuthenticatedTemporarySessionEnabled]
+ +[DMCFeatureFlags isDirectUserSwitchEnabled]
+ -[DMCObliterationShelter _generatePerformanceDictionary]
+ -[DMCObliterationShelter _performanceDirectoryPath]
+ -[DMCObliterationShelter _performanceFilePath]
+ -[DMCObliterationShelter performanceDictionary]
+ -[DMCObliterationShelter setShouldRetryEnrollment:]
+ -[DMCObliterationShelter shouldRetryEnrollment]
+ -[DMCObliterationShelter trackEndTime]
+ -[DMCSnapshotUtilities hasSystemVolumeSnapshotWithName:]
+ GCC_except_table8
+ MDMDatabasePerformanceStorageDirectory.cold.1
+ MDMDatabasePerformanceStorageDirectory.once
+ MDMDatabasePerformanceStorageDirectory.str
+ OBJC_IVAR_$_DMCObliterationShelter._shouldRetryEnrollment
+ _DMCMCInstallationErrorDomain
+ _DMCSendSessionTimeoutChangedNotification
+ _DMCSessionTimeoutChangedNotification
+ _MDMDatabasePerformanceStorageDirectory
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ ___56-[DMCSnapshotUtilities hasSystemVolumeSnapshotWithName:]_block_invoke
+ ___MDMDatabasePerformanceStorageDirectory_block_invoke
+ ___block_descriptor_48_e8_32s40r_e8_B12?0i8l
+ __block_literal_global.240
+ __block_literal_global.247
+ __block_literal_global.258
+ __block_literal_global.260
+ _bzero
+ _fs_snapshot_list
+ _kDMCPerformanceDurationKey
+ _kDMCPerformanceEndKey
+ _kDMCPerformanceStartKey
+ _objc_msgSend$_generatePerformanceDictionary
+ _objc_msgSend$_performanceDirectoryPath
+ _objc_msgSend$_performanceFilePath
+ _objc_msgSend$numberWithDouble:
+ _objc_msgSend$setShouldRetryEnrollment:
+ _objc_msgSend$shouldRetryEnrollment
- __block_literal_global.237
- __block_literal_global.248
- __block_literal_global.255
- _objc_retainAutoreleaseReturnValue

```
