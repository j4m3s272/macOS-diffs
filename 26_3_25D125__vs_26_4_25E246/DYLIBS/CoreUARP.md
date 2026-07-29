## CoreUARP

> `/System/Library/PrivateFrameworks/CoreUARP.framework/Versions/A/CoreUARP`

```diff

-1338.80.37.0.0
-  __TEXT.__text: 0x9461c
-  __TEXT.__auth_stubs: 0x800
-  __TEXT.__objc_methlist: 0x8cac
+1345.101.1.0.0
+  __TEXT.__text: 0x96de4
+  __TEXT.__auth_stubs: 0x820
+  __TEXT.__objc_methlist: 0x8ef8
   __TEXT.__const: 0x230
-  __TEXT.__cstring: 0x7c93
-  __TEXT.__oslogstring: 0x6619
-  __TEXT.__gcc_except_tab: 0x8bc
+  __TEXT.__cstring: 0x7eb0
+  __TEXT.__oslogstring: 0x6c43
+  __TEXT.__gcc_except_tab: 0x8c0
   __TEXT.__dlopen_cstrs: 0xa4
-  __TEXT.__unwind_info: 0x2668
-  __TEXT.__objc_classname: 0x1967
-  __TEXT.__objc_methname: 0xe0f9
-  __TEXT.__objc_methtype: 0x3f20
-  __TEXT.__objc_stubs: 0x97e0
-  __DATA_CONST.__got: 0x798
-  __DATA_CONST.__const: 0x1900
-  __DATA_CONST.__objc_classlist: 0x6b0
+  __TEXT.__unwind_info: 0x2670
+  __TEXT.__objc_classname: 0x19bf
+  __TEXT.__objc_methname: 0xe5d2
+  __TEXT.__objc_methtype: 0x3f8b
+  __TEXT.__objc_stubs: 0x9b40
+  __DATA_CONST.__got: 0x7b0
+  __DATA_CONST.__const: 0x1910
+  __DATA_CONST.__objc_classlist: 0x6c8
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3150
+  __DATA_CONST.__objc_selrefs: 0x3260
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x6a0
+  __DATA_CONST.__objc_superrefs: 0x6b8
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x410
+  __AUTH_CONST.__auth_got: 0x420
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0xa20
-  __AUTH_CONST.__cfstring: 0x7400
-  __AUTH_CONST.__objc_const: 0x11e48
+  __AUTH_CONST.__const: 0xa70
+  __AUTH_CONST.__cfstring: 0x74e0
+  __AUTH_CONST.__objc_const: 0x121f8
   __AUTH_CONST.__objc_intobj: 0xca8
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x1a90
-  __DATA.__objc_ivar: 0xbdc
+  __AUTH.__objc_data: 0x1ae0
+  __DATA.__objc_ivar: 0xc08
   __DATA.__data: 0x40d
-  __DATA.__bss: 0x1a0b
-  __DATA_DIRTY.__objc_data: 0x2850
+  __DATA.__bss: 0x1a1b
+  __DATA_DIRTY.__objc_data: 0x28f0
   __DATA_DIRTY.__bss: 0x110
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpcap.A.dylib
-  UUID: BEF7FF77-B4B5-3490-AE1A-41533A398E84
-  Functions: 3953
-  Symbols:   8571
+  UUID: 4C323B7D-7AC0-3B8C-AC42-7CFB41789E99
+  Functions: 4072
+  Symbols:   8834
   CStrings:  0
 
Symbols:
+ +[UARPSupportedAccessoryA3454 appleModelNumber]
+ +[UARPSupportedAccessoryA3454 productID]
+ +[UARPSupportedAccessoryA3454 vendorID]
+ +[UARPSupportedAccessoryA3454USB appleModelNumber]
+ +[UARPSupportedAccessoryA3454USB productID]
+ +[UARPSupportedAccessoryA3454USB vendorID]
+ -[UARPAccessoryMetadata dictionaryFromMetadata]
+ -[UARPAccessoryMetadata initWithDictionary:]
+ -[UARPAccessoryMetadata recordName]
+ -[UARPAccessoryMetadataStore .cxx_destruct]
+ -[UARPAccessoryMetadataStore accessQueue]
+ -[UARPAccessoryMetadataStore accessoryMetadataURLForFileIndex:]
+ -[UARPAccessoryMetadataStore accessoryMetadataURLForRecordName:]
+ -[UARPAccessoryMetadataStore clearAllMetadata]
+ -[UARPAccessoryMetadataStore copyMetadataForRecordName:]
+ -[UARPAccessoryMetadataStore copyMetadataForRecordName:].cold.1
+ -[UARPAccessoryMetadataStore copyiCloudToken]
+ -[UARPAccessoryMetadataStore hashRecordNameToFileIndex:]
+ -[UARPAccessoryMetadataStore iCloudChangeToken]
+ -[UARPAccessoryMetadataStore initWithDirectory:]
+ -[UARPAccessoryMetadataStore initWithDirectory:].cold.1
+ -[UARPAccessoryMetadataStore initWithDirectory:].cold.2
+ -[UARPAccessoryMetadataStore initWithDirectory:].cold.3
+ -[UARPAccessoryMetadataStore initWithDirectory:].cold.4
+ -[UARPAccessoryMetadataStore init]
+ -[UARPAccessoryMetadataStore isReadOnly]
+ -[UARPAccessoryMetadataStore loadMetadataFromPlist:]
+ -[UARPAccessoryMetadataStore loadMetadataFromPlist:].cold.1
+ -[UARPAccessoryMetadataStore loadMetadataFromPlistForFileIndex:]
+ -[UARPAccessoryMetadataStore loadMetadataFromPlistForRecordName:]
+ -[UARPAccessoryMetadataStore loadMetadataStore:]
+ -[UARPAccessoryMetadataStore log]
+ -[UARPAccessoryMetadataStore metadataCache]
+ -[UARPAccessoryMetadataStore metadataDirectoryURL]
+ -[UARPAccessoryMetadataStore saveMetadataToPlist:fileIndex:]
+ -[UARPAccessoryMetadataStore saveMetadataToPlist:fileIndex:].cold.1
+ -[UARPAccessoryMetadataStore saveMetadataToPlist:fileIndex:].cold.2
+ -[UARPAccessoryMetadataStore saveMetadataToPlist:fileIndex:].cold.3
+ -[UARPAccessoryMetadataStore saveMetadataToPlist:fileIndex:].cold.4
+ -[UARPAccessoryMetadataStore setICloudChangeToken:]
+ -[UARPAccessoryMetadataStore tokenFileURL]
+ -[UARPAccessoryMetadataStore updateCache:forKey:]
+ -[UARPAccessoryMetadataStore updateCache:forKey:].cold.1
+ -[UARPAccessoryMetadataStore updateMetadata:deleteMetadata:]
+ -[UARPAccessoryMetadataStore updateMetadata:deleteMetadata:].cold.1
+ -[UARPAccessoryMetadataStore updateMetadata:deleteMetadata:].cold.2
+ -[UARPAccessoryMetadataStore updateiCloudToken:]
+ -[UARPController availabilityNotificationForSupportedAccessoriesFilePosted:]
+ -[UARPController availabilityNotificationForSupportedAccessoriesFilePosted:].cold.1
+ -[UARPController availabilityNotificationForSupportedAccessoriesFilePosted:].cold.2
+ -[UARPController copyChipMetadataForRecordName:]
+ -[UARPController copyChipMetadataForRecordName:].cold.1
+ -[UARPController subscribeForChipSupportedAccessories]
+ -[UARPController subscribeForChipSupportedAccessories].cold.1
+ -[UARPController unregisterForSupportedAccessoriesFileAvailability:]
+ -[UARPControllerXPC getSupportedAccessoriesFileURL]
+ -[UARPControllerXPC getSupportedAccessoriesFileURL].cold.1
+ -[UARPSupportedAccessoryA3454 .cxx_destruct]
+ -[UARPSupportedAccessoryA3454 init]
+ -[UARPSupportedAccessoryA3454USB .cxx_destruct]
+ -[UARPSupportedAccessoryA3454USB init]
+ -[UARPUploaderUARP startTapToRadar:].cold.1
+ GCC_except_table201
+ GCC_except_table211
+ GCC_except_table214
+ GCC_except_table229
+ GCC_except_table233
+ GCC_except_table238
+ GCC_except_table245
+ GCC_except_table42
+ GCC_except_table75
+ OBJC_IVAR_$_UARPAccessoryMetadataStore._accessQueue
+ OBJC_IVAR_$_UARPAccessoryMetadataStore._iCloudChangeToken
+ OBJC_IVAR_$_UARPAccessoryMetadataStore._isReadOnly
+ OBJC_IVAR_$_UARPAccessoryMetadataStore._log
+ OBJC_IVAR_$_UARPAccessoryMetadataStore._metadataCache
+ OBJC_IVAR_$_UARPAccessoryMetadataStore._metadataDirectoryURL
+ OBJC_IVAR_$_UARPAccessoryMetadataStore._tokenFileURL
+ OBJC_IVAR_$_UARPController._metadataStore
+ OBJC_IVAR_$_UARPController._supportedAccessoryFileListToken
+ OBJC_IVAR_$_UARPSupportedAccessoryA3454.hwID
+ OBJC_IVAR_$_UARPSupportedAccessoryA3454USB.hwID
+ UARPArrayOfExpiredFilesIgnoringSubFolders.cold.1
+ UARPArrayOfExpiredFilesIgnoringSubFolders.cold.2
+ UARPCleanupAgedFilesIgnoringSubFolders.cold.1
+ UARPStringChipRecordCacheFilepath.cold.1
+ UARPStringChipRecordCacheFilepath.onceToken
+ UARPStringChipRecordCacheFilepath.path
+ _CC_SHA256
+ _OBJC_CLASS_$_UARPAccessoryMetadataStore
+ _OBJC_CLASS_$_UARPSupportedAccessoryA3454
+ _OBJC_CLASS_$_UARPSupportedAccessoryA3454USB
+ _OBJC_METACLASS_$_UARPAccessoryMetadataStore
+ _OBJC_METACLASS_$_UARPSupportedAccessoryA3454
+ _OBJC_METACLASS_$_UARPSupportedAccessoryA3454USB
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _UARPArrayOfExpiredFilesIgnoringSubFolders
+ _UARPCleanupAgedFilesIgnoringSubFolders
+ _UARPIsSupportFileLifespanExpired
+ _UARPStringChipRecordCacheFilepath
+ __34-[UARPControllerXPC xpcConnection]_block_invoke.116
+ __34-[UARPControllerXPC xpcConnection]_block_invoke.120
+ __34-[UARPControllerXPC xpcConnection]_block_invoke.121
+ __46-[UARPAccessoryMetadataStore clearAllMetadata]_block_invoke.cold.1
+ __46-[UARPAccessoryMetadataStore clearAllMetadata]_block_invoke.cold.2
+ __46-[UARPControllerXPC getAssetIDForAccessoryID:]_block_invoke.144
+ __48-[UARPAccessoryMetadataStore loadMetadataStore:]_block_invoke.cold.1
+ __48-[UARPAccessoryMetadataStore updateiCloudToken:]_block_invoke.cold.1
+ __48-[UARPController copyChipMetadataForRecordName:]_block_invoke.cold.1
+ __48-[UARPController copyChipMetadataForRecordName:]_block_invoke.cold.2
+ __48-[UARPControllerXPC getAttestationCertificates:]_block_invoke.160
+ __51-[UARPControllerXPC getSupportedAccessoriesFileURL]_block_invoke.148
+ __56-[UARPAccessoryMetadataStore copyMetadataForRecordName:]_block_invoke.cold.1
+ __56-[UARPAccessoryMetadataStore copyMetadataForRecordName:]_block_invoke.cold.2
+ __56-[UARPAccessoryMetadataStore copyMetadataForRecordName:]_block_invoke.cold.3
+ __56-[UARPControllerXPC getSandboxExtensionTokenForAssetID:]_block_invoke.164
+ __60-[UARPControllerXPC getSupplementalAssetNameForAccessoryID:]_block_invoke.152
+ __61-[UARPControllerXPC getSupportedAccessories:forProductGroup:]_block_invoke.156
+ __74-[UARPControllerXPC personalizationVectorForAccessory:assetTag:outVector:]_block_invoke.142
+ __OBJC_$_CLASS_METHODS_UARPSupportedAccessoryA3454
+ __OBJC_$_CLASS_METHODS_UARPSupportedAccessoryA3454USB
+ __OBJC_$_INSTANCE_METHODS_UARPAccessoryMetadataStore
+ __OBJC_$_INSTANCE_METHODS_UARPSupportedAccessoryA3454
+ __OBJC_$_INSTANCE_METHODS_UARPSupportedAccessoryA3454USB
+ __OBJC_$_INSTANCE_VARIABLES_UARPAccessoryMetadataStore
+ __OBJC_$_INSTANCE_VARIABLES_UARPSupportedAccessoryA3454
+ __OBJC_$_INSTANCE_VARIABLES_UARPSupportedAccessoryA3454USB
+ __OBJC_$_PROP_LIST_UARPAccessoryMetadataStore
+ __OBJC_CLASS_RO_$_UARPAccessoryMetadataStore
+ __OBJC_CLASS_RO_$_UARPSupportedAccessoryA3454
+ __OBJC_CLASS_RO_$_UARPSupportedAccessoryA3454USB
+ __OBJC_METACLASS_RO_$_UARPAccessoryMetadataStore
+ __OBJC_METACLASS_RO_$_UARPSupportedAccessoryA3454
+ __OBJC_METACLASS_RO_$_UARPSupportedAccessoryA3454USB
+ ___45-[UARPAccessoryMetadataStore copyiCloudToken]_block_invoke
+ ___46-[UARPAccessoryMetadataStore clearAllMetadata]_block_invoke
+ ___48-[UARPAccessoryMetadataStore loadMetadataStore:]_block_invoke
+ ___48-[UARPAccessoryMetadataStore updateiCloudToken:]_block_invoke
+ ___48-[UARPController copyChipMetadataForRecordName:]_block_invoke
+ ___51-[UARPControllerXPC getSupportedAccessoriesFileURL]_block_invoke
+ ___54-[UARPController subscribeForChipSupportedAccessories]_block_invoke
+ ___56-[UARPAccessoryMetadataStore copyMetadataForRecordName:]_block_invoke
+ ___60-[UARPAccessoryMetadataStore updateMetadata:deleteMetadata:]_block_invoke
+ ___UARPStringChipRecordCacheFilepath_block_invoke
+ ___block_descriptor_40_e8_32r_e15_v16?0"NSURL"8l
+ __block_literal_global.1011
+ __block_literal_global.1013
+ __block_literal_global.1021
+ __block_literal_global.1026
+ __block_literal_global.1031
+ __block_literal_global.923
+ __block_literal_global.925
+ __block_literal_global.930
+ __block_literal_global.935
+ __block_literal_global.940
+ _dispatch_queue_attr_make_with_autorelease_frequency
+ _kUARPStringChipMetadata
+ _kUARPStringPersonalizationOptionProductType
+ _objc_autorelease
+ _objc_msgSend$accessQueue
+ _objc_msgSend$accessoryCategoryNumber
+ _objc_msgSend$accessoryInstallationGuideURL
+ _objc_msgSend$accessoryMarketingName
+ _objc_msgSend$accessoryMetadataURLForFileIndex:
+ _objc_msgSend$accessoryMetadataURLForRecordName:
+ _objc_msgSend$accessoryProductLabel
+ _objc_msgSend$availabilityNotificationForSupportedAccessoriesFilePosted:
+ _objc_msgSend$companyLegalName
+ _objc_msgSend$companyPreferredName
+ _objc_msgSend$copyMetadataForRecordName:
+ _objc_msgSend$dataUsingEncoding:
+ _objc_msgSend$dictionaryFromMetadata
+ _objc_msgSend$fileExistsAtPath:isDirectory:
+ _objc_msgSend$getSupportedAccessoriesFileURL
+ _objc_msgSend$getSupportedAccessoriesFileURL:
+ _objc_msgSend$hashRecordNameToFileIndex:
+ _objc_msgSend$loadMetadataFromPlist:
+ _objc_msgSend$loadMetadataFromPlistForFileIndex:
+ _objc_msgSend$loadMetadataStore:
+ _objc_msgSend$recordName
+ _objc_msgSend$removeItemAtURL:error:
+ _objc_msgSend$saveMetadataToPlist:fileIndex:
+ _objc_msgSend$skipDescendants
+ _objc_msgSend$unregisterForSupportedAccessoriesFileAvailability:
+ _objc_msgSend$updateCache:forKey:
+ _objc_msgSend$vendorName
- GCC_except_table205
- GCC_except_table210
- GCC_except_table217
- GCC_except_table227
- GCC_except_table232
- GCC_except_table239
- GCC_except_table44
- GCC_except_table48
- __34-[UARPControllerXPC xpcConnection]_block_invoke.113
- __34-[UARPControllerXPC xpcConnection]_block_invoke.117
- __34-[UARPControllerXPC xpcConnection]_block_invoke.118
- __46-[UARPControllerXPC getAssetIDForAccessoryID:]_block_invoke.141
- __48-[UARPControllerXPC getAttestationCertificates:]_block_invoke.153
- __56-[UARPControllerXPC getSandboxExtensionTokenForAssetID:]_block_invoke.157
- __60-[UARPControllerXPC getSupplementalAssetNameForAccessoryID:]_block_invoke.145
- __61-[UARPControllerXPC getSupportedAccessories:forProductGroup:]_block_invoke.149
- __74-[UARPControllerXPC personalizationVectorForAccessory:assetTag:outVector:]_block_invoke.139
- __block_literal_global.1008
- __block_literal_global.1010
- __block_literal_global.1018
- __block_literal_global.1023
- __block_literal_global.920
- __block_literal_global.922
- __block_literal_global.927
- __block_literal_global.932
- __block_literal_global.937
- _objc_retainAutoreleaseReturnValue

```
