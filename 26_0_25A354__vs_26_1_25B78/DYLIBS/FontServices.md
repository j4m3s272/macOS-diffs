## FontServices

> `/System/Library/PrivateFrameworks/FontServices.framework/Versions/A/FontServices`

```diff

-156.0.0.0.0
-  __TEXT.__text: 0x8
-  __TEXT.__const: 0x40
-  __TEXT.__cstring: 0x1c
-  __DATA_CONST.__const: 0x8
+157.1.0.1.0
+  __TEXT.__text: 0x19c0
+  __TEXT.__auth_stubs: 0x160
+  __TEXT.__delay_helper: 0x134
+  __TEXT.__const: 0x4c
+  __TEXT.__gcc_except_tab: 0x32c
+  __TEXT.__cstring: 0x125
+  __TEXT.__unwind_info: 0xe8
+  __TEXT.__objc_methname: 0x1ed
+  __TEXT.__objc_stubs: 0x380
+  __DATA_CONST.__got: 0x50
+  __DATA_CONST.__const: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __AUTH_CONST.__cfstring: 0x20
+  __DATA_CONST.__objc_selrefs: 0xe0
+  __DATA_CONST.__objc_arraydata: 0x10
+  __AUTH_CONST.__auth_got: 0xc0
+  __AUTH_CONST.__const: 0x120
+  __AUTH_CONST.__cfstring: 0x100
+  __AUTH_CONST.__objc_arrayobj: 0x18
+  __DATA.__data: 0x4
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3AEA0686-79A6-3C34-9C37-FE573E5829A5
-  Functions: 1
-  Symbols:   5
+  UUID: DB6C1689-0B84-30C8-8F06-B6511456FDDF
+  Functions: 22
+  Symbols:   114
   CStrings:  0
 
Symbols:
+ GCC_except_table1
+ GCC_except_table14
+ GCC_except_table15
+ GCC_except_table16
+ GCC_except_table6
+ GCC_except_table7
+ GCC_except_table8
+ GCC_except_table9
+ _FSGetAllFontAssets
+ _FSInstallAssets
+ _FSIsAssetInstalled
+ _FSIterateFontAssets
+ _FSRefreshObsoleteAssets
+ _OBJC_CLASS_$_MAAsset
+ _OBJC_CLASS_$_MAAssetQuery
+ _OBJC_CLASS_$_MADownloadOptions
+ _OBJC_CLASS_$_NSConstantArray
+ _OBJC_CLASS_$_NSMutableArray
+ _OBJC_CLASS_$_NSMutableDictionary
+ _OBJC_CLASS_$_NSMutableSet
+ __Block_object_assign
+ __FSRefreshObsoleteAssets_block_invoke.313
+ __NSConcreteStackBlock
+ __Unwind_Resume
+ ___FSGetAllFontAssets_block_invoke
+ ___FSInstallAssets_block_invoke
+ ___FSInstallAssets_block_invoke_2
+ ___FSRefreshObsoleteAssets_block_invoke
+ ___FSRefreshObsoleteAssets_block_invoke_2
+ ___NSArray0__struct
+ ___block_descriptor_40_ea8_32s_e8_v16?0q8l
+ ___block_descriptor_48_ea8_32s40bs_e29_B24?0"MAAsset"8"NSArray"16l
+ ___block_descriptor_48_ea8_32s40bs_e5_v8?0l
+ ___block_descriptor_56_ea8_32s40s48bs_e8_v16?0q8l
+ ___block_descriptor_64_ea8_32s40s48s56bs_e8_v16?0q8l
+ ___block_descriptor_72_ea8_32s40s48s56s64bs_e8_v16?0q8l
+ ___copy_helper_block_ea8_32s
+ ___copy_helper_block_ea8_32s40b
+ ___copy_helper_block_ea8_32s40s48b
+ ___copy_helper_block_ea8_32s40s48s56b
+ ___copy_helper_block_ea8_32s40s48s56s64b
+ ___destroy_helper_block_ea8_32s
+ ___destroy_helper_block_ea8_32s40s
+ ___destroy_helper_block_ea8_32s40s48s
+ ___destroy_helper_block_ea8_32s40s48s56s
+ ___destroy_helper_block_ea8_32s40s48s56s64s
+ ___gxx_personality_v0
+ ___stack_chk_fail
+ ___stack_chk_guard
+ __dispatch_main_q
+ _dispatch_group_create
+ _dispatch_group_enter
+ _dispatch_group_leave
+ _dispatch_group_notify
+ _dispatch_semaphore_create
+ _dispatch_semaphore_signal
+ _dispatch_semaphore_wait
+ _dlopen
+ _dlopenHelper$MobileAsset
+ _dlopenHelperFlag$MobileAsset
+ _gotLoadHelper_x21$_OBJC_CLASS_$_MAAsset
+ _gotLoadHelper_x8$_OBJC_CLASS_$_MAAsset
+ _gotLoadHelper_x8$_OBJC_CLASS_$_MAAssetQuery
+ _gotLoadHelper_x8$_OBJC_CLASS_$_MADownloadOptions
+ _kFSFontAssetCompatibilityVersionKey
+ _kFSFontAssetFontInfoKey
+ _kFSFontAssetMockFutureVersion
+ _kFSFontAssetPostScriptFontNameAliasesKey
+ _kFSFontAssetPostScriptFontNameKey
+ _objc_alloc
+ _objc_alloc_init
+ _objc_autoreleaseReturnValue
+ _objc_enumerationMutation
+ _objc_msgSend
+ _objc_msgSend$addObject:
+ _objc_msgSend$addObjectsFromArray:
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$assetId
+ _objc_msgSend$attributes
+ _objc_msgSend$containsObject:
+ _objc_msgSend$count
+ _objc_msgSend$countByEnumeratingWithState:objects:count:
+ _objc_msgSend$initWithType:
+ _objc_msgSend$intValue
+ _objc_msgSend$isEqualToNumber:
+ _objc_msgSend$isEqualToString:
+ _objc_msgSend$objectAtIndexedSubscript:
+ _objc_msgSend$objectForKey:
+ _objc_msgSend$objectForKeyedSubscript:
+ _objc_msgSend$purge:
+ _objc_msgSend$queryMetaData:
+ _objc_msgSend$queryMetaDataSync
+ _objc_msgSend$results
+ _objc_msgSend$returnTypes:
+ _objc_msgSend$setDiscretionary:
+ _objc_msgSend$setDoNotBlockBeforeFirstUnlock:
+ _objc_msgSend$setDoNotBlockOnNetworkStatus:
+ _objc_msgSend$setValue:forKey:
+ _objc_msgSend$startCatalogDownload:options:then:
+ _objc_msgSend$startDownload:then:
+ _objc_msgSend$state
+ _objc_msgSend$unsignedIntValue
+ _objc_opt_class
+ _objc_opt_new
+ _objc_release
+ _objc_retain
+ _objc_retainAutoreleasedReturnValue
+ _objc_sync_enter
+ _objc_sync_exit

```
