## SpaceAttribution

> `/System/Library/PrivateFrameworks/SpaceAttribution.framework/Versions/A/SpaceAttribution`

```diff

-448.80.4.0.0
-  __TEXT.__text: 0x14648
-  __TEXT.__auth_stubs: 0x420
-  __TEXT.__objc_methlist: 0x13b8
+458.100.19.0.0
+  __TEXT.__text: 0x150d8
+  __TEXT.__auth_stubs: 0x410
+  __TEXT.__objc_methlist: 0x14b0
   __TEXT.__const: 0x160
-  __TEXT.__gcc_except_tab: 0x6cc
-  __TEXT.__cstring: 0x1172
-  __TEXT.__oslogstring: 0x1027
-  __TEXT.__unwind_info: 0x668
-  __TEXT.__objc_classname: 0x16f
-  __TEXT.__objc_methname: 0x2f82
+  __TEXT.__cstring: 0x1318
+  __TEXT.__oslogstring: 0x11e6
+  __TEXT.__gcc_except_tab: 0x6e4
+  __TEXT.__unwind_info: 0x690
+  __TEXT.__objc_classname: 0x199
+  __TEXT.__objc_methname: 0x31fb
   __TEXT.__objc_methtype: 0x7ae
-  __TEXT.__objc_stubs: 0x1e60
-  __DATA_CONST.__got: 0x120
+  __TEXT.__objc_stubs: 0x20a0
+  __DATA_CONST.__got: 0x148
   __DATA_CONST.__const: 0x60
-  __DATA_CONST.__objc_classlist: 0xa0
+  __DATA_CONST.__objc_classlist: 0xb0
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd18
+  __DATA_CONST.__objc_selrefs: 0xdf0
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x68
   __DATA_CONST.__objc_arraydata: 0x138
-  __AUTH_CONST.__auth_got: 0x220
-  __AUTH_CONST.__const: 0x590
-  __AUTH_CONST.__cfstring: 0x1260
-  __AUTH_CONST.__objc_const: 0x1d48
+  __AUTH_CONST.__auth_got: 0x218
+  __AUTH_CONST.__const: 0x5f0
+  __AUTH_CONST.__cfstring: 0x1420
+  __AUTH_CONST.__objc_const: 0x1ec8
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x90
-  __AUTH.__objc_data: 0x370
-  __DATA.__objc_ivar: 0x138
+  __AUTH.__objc_data: 0x3e8
+  __DATA.__objc_ivar: 0x140
   __DATA.__data: 0x180
   __DATA.__bss: 0x68
-  __DATA_DIRTY.__objc_data: 0x2d0
+  __DATA_DIRTY.__objc_data: 0x2f8
   __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F9A440C6-D184-3DA7-9427-3AF07F0C54B5
-  Functions: 574
-  Symbols:   1274
+  UUID: B7C65AB0-52FE-3EA6-A334-E9550DB39B4B
+  Functions: 611
+  Symbols:   1360
   CStrings:  0
 
Symbols:
+ +[SAAppSize sizeWithDataSize:purgeableSize:]
+ +[SAAppSize sizeWithFixedSize:andDataSize:]
+ +[SAAppSize sizeWithFixedSize:dataSize:]
+ +[SAAppSizerCacheManager cacheAppSizes:]
+ +[SAAppSizerCacheManager cacheAppSizes:].cold.1
+ +[SAAppSizerCacheManager cacheAppSizes:].cold.2
+ +[SAAppSizerCacheManager cacheAppSizes:].cold.3
+ +[SAAppSizerCacheManager cacheFilePath]
+ +[SAAppSizerCacheManager getCacheDict]
+ +[SAAppSizerCacheManager getCacheDict].cold.1
+ +[SAAppSizerCacheManager getCacheDict].cold.2
+ +[SAAppSizerCacheManager getCacheDict].cold.3
+ +[SAAppSizerCacheManager getLastCachedAppSizes:maxAge:reply:]
+ +[SAPerfPowerMetrics getStorageConsumptionMetrics:maxAge:reply:]
+ -[SAAppSize addAppSize:]
+ -[SAAppSize setStagedSize:]
+ -[SAAppSize stagedSize]
+ -[SAAppSize withAppCacheSize:]
+ -[SAAppSize withCacheDeletePluginSize:]
+ -[SAAppSize withCloneFixUpSize:]
+ -[SAAppSize withCloneSize:]
+ -[SAAppSize withDataSize:]
+ -[SAAppSize withFixedSize:]
+ -[SAAppSize withPhysicalSize:]
+ -[SAAppSize withPurgeableSize:]
+ -[SAAppSizerResults addToSoftwareUpdateDetails:key:]
+ -[SAAppSizerResults setSoftwareUpdateDetails:]
+ -[SAAppSizerResults softwareUpdateDetails]
+ -[SAAppSizerResults updateBundleIDs:fixedSize:stagedSize:dataSize:cloneSize:purgeableSize:cloneFixUpSize:physicalSize:appCacheSize:CDPluginSize:]
+ GCC_except_table100
+ GCC_except_table106
+ GCC_except_table111
+ GCC_except_table115
+ GCC_except_table122
+ GCC_except_table51
+ GCC_except_table98
+ OBJC_IVAR_$_SAAppSize._stagedSize
+ OBJC_IVAR_$_SAAppSizerResults._softwareUpdateDetails
+ _OBJC_CLASS_$_NSData
+ _OBJC_CLASS_$_NSFileManager
+ _OBJC_CLASS_$_NSKeyedArchiver
+ _OBJC_CLASS_$_NSKeyedUnarchiver
+ _OBJC_CLASS_$_SAAppSizerCacheManager
+ _OBJC_CLASS_$_SAPerfPowerMetrics
+ _OBJC_METACLASS_$_SAAppSizerCacheManager
+ _OBJC_METACLASS_$_SAPerfPowerMetrics
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_9
+ __33+[SASupport getAllAppsUsageTime:]_block_invoke.148
+ __37-[SAPathManager checkUnAllowedPaths:]_block_invoke.182
+ __38-[SADaemonXPC setInvalidationHandler:]_block_invoke.115
+ __38-[SADaemonXPC setInvalidationHandler:]_block_invoke.115.cold.1
+ __42+[SAInternalAPI addAppSizerHandler:reply:]_block_invoke.66
+ __43+[SAInternalAPI getAppPaths:options:reply:]_block_invoke.50
+ __43+[SAInternalAPI getAppPaths:options:reply:]_block_invoke.51
+ __47-[SAURLSizer startObservingURLs:updateHandler:]_block_invoke.127
+ __47-[SAURLSizer startObservingURLs:updateHandler:]_block_invoke.128
+ __47-[SAURLSizer startObservingURLs:updateHandler:]_block_invoke.132
+ __49-[SAPathManager registerPaths:completionHandler:]_block_invoke.193
+ __51-[SAPathManager unregisterPaths:completionHandler:]_block_invoke.194
+ __51-[SAPathManager unregisterPaths:completionHandler:]_block_invoke.194.cold.1
+ __58-[SAAppSizer startObservingWithScanOptions:updateHandler:]_block_invoke.57
+ __58-[SAAppSizer startObservingWithScanOptions:updateHandler:]_block_invoke.58
+ __58-[SAAppSizer startObservingWithScanOptions:updateHandler:]_block_invoke.62
+ __63+[SAInternalAPI setAppSizerFilteringOptionsToDefaultWithReply:]_block_invoke.68
+ __64+[SAPerfPowerMetrics getStorageConsumptionMetrics:maxAge:reply:]_block_invoke.137
+ __64+[SAPerfPowerMetrics getStorageConsumptionMetrics:maxAge:reply:]_block_invoke.cold.1
+ __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.72
+ __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.74
+ __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.74.cold.1
+ __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.74.cold.2
+ __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.74.cold.3
+ __OBJC_$_CLASS_METHODS_SAAppSizerCacheManager
+ __OBJC_$_CLASS_METHODS_SAPerfPowerMetrics
+ __OBJC_CLASS_RO_$_SAAppSizerCacheManager
+ __OBJC_CLASS_RO_$_SAPerfPowerMetrics
+ __OBJC_METACLASS_RO_$_SAAppSizerCacheManager
+ __OBJC_METACLASS_RO_$_SAPerfPowerMetrics
+ ___64+[SAPerfPowerMetrics getStorageConsumptionMetrics:maxAge:reply:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e34_v24?0"NSDictionary"8"NSError"16l
+ ___block_descriptor_40_e8_32s_e36_v32?0"NSString"8"SAAppSize"16^B24l
+ __block_literal_global.117
+ __block_literal_global.136
+ __block_literal_global.138
+ __block_literal_global.147
+ __block_literal_global.80
+ __block_literal_global.88
+ _objc_msgSend$addAppSize:
+ _objc_msgSend$appsDataInternal
+ _objc_msgSend$archivedDataWithRootObject:requiringSecureCoding:error:
+ _objc_msgSend$cacheFilePath
+ _objc_msgSend$cacheIsPurgeable
+ _objc_msgSend$copy
+ _objc_msgSend$createDirectoryAtPath:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$dataWithContentsOfFile:options:error:
+ _objc_msgSend$defaultManager
+ _objc_msgSend$dictionary
+ _objc_msgSend$getCacheDict
+ _objc_msgSend$getLastCachedAppSizes:maxAge:reply:
+ _objc_msgSend$isAppUserVisibleForBundleID:
+ _objc_msgSend$longValue
+ _objc_msgSend$numberWithLong:
+ _objc_msgSend$setStagedSize:
+ _objc_msgSend$sizeWithFixedSize:dataSize:
+ _objc_msgSend$softwareUpdateDetails
+ _objc_msgSend$stagedSize
+ _objc_msgSend$timeIntervalSince1970
+ _objc_msgSend$unarchivedObjectOfClasses:fromData:error:
+ _objc_msgSend$writeToFile:options:error:
- +[SAAppSize newWithFixedSize:andDataSize:]
- +[SAAppSize newWithFixedSize:dataSize:cloneSize:purgeableSize:cloneFixUpSize:physicalSize:appCacheSize:CDPluginSize:]
- -[SAAppSize initWithFixedSize:dataSize:cloneSize:purgeableSize:cloneFixUpSize:physicalSize:appCacheSize:CDPluginSize:]
- -[SAAppSizerResults updateBundleIDs:fixedSize:dataSize:cloneSize:purgeableSize:cloneFixUpSize:physicalSize:appCacheSize:CDPluginSize:]
- GCC_except_table103
- GCC_except_table84
- GCC_except_table86
- GCC_except_table87
- GCC_except_table88
- GCC_except_table89
- __33+[SASupport getAllAppsUsageTime:]_block_invoke.154
- __37-[SAPathManager checkUnAllowedPaths:]_block_invoke.176
- __38-[SADaemonXPC setInvalidationHandler:]_block_invoke.112
- __38-[SADaemonXPC setInvalidationHandler:]_block_invoke.112.cold.1
- __42+[SAInternalAPI addAppSizerHandler:reply:]_block_invoke.60
- __43+[SAInternalAPI getAppPaths:options:reply:]_block_invoke.44
- __43+[SAInternalAPI getAppPaths:options:reply:]_block_invoke.45
- __47-[SAURLSizer startObservingURLs:updateHandler:]_block_invoke.124
- __47-[SAURLSizer startObservingURLs:updateHandler:]_block_invoke.125
- __47-[SAURLSizer startObservingURLs:updateHandler:]_block_invoke.129
- __49-[SAPathManager registerPaths:completionHandler:]_block_invoke.187
- __51-[SAPathManager unregisterPaths:completionHandler:]_block_invoke.188
- __51-[SAPathManager unregisterPaths:completionHandler:]_block_invoke.188.cold.1
- __58-[SAAppSizer startObservingWithScanOptions:updateHandler:]_block_invoke.51
- __58-[SAAppSizer startObservingWithScanOptions:updateHandler:]_block_invoke.52
- __58-[SAAppSizer startObservingWithScanOptions:updateHandler:]_block_invoke.56
- __63+[SAInternalAPI setAppSizerFilteringOptionsToDefaultWithReply:]_block_invoke.62
- __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.68
- __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.68.cold.1
- __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.69
- __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.71.cold.2
- __68+[SAVolumeSizer computeSizeOfVolumeAtURL:options:completionHandler:]_block_invoke.71.cold.3
- __block_literal_global.114
- __block_literal_global.123
- __block_literal_global.142
- __block_literal_global.144
- __block_literal_global.153
- __block_literal_global.86
- __block_literal_global.94
- _objc_msgSend$appPathList
- _objc_msgSend$initWithFixedSize:dataSize:cloneSize:purgeableSize:cloneFixUpSize:physicalSize:appCacheSize:CDPluginSize:
- _objc_msgSend$isUserVisible
- _objc_msgSend$newWithFixedSize:dataSize:cloneSize:purgeableSize:cloneFixUpSize:physicalSize:appCacheSize:CDPluginSize:
- _objc_retainAutoreleaseReturnValue

```
