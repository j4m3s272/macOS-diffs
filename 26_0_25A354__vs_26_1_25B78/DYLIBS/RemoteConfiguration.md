## RemoteConfiguration

> `/System/Library/PrivateFrameworks/RemoteConfiguration.framework/Versions/A/RemoteConfiguration`

```diff

-354.0.0.0.0
-  __TEXT.__text: 0x31e04
-  __TEXT.__auth_stubs: 0x7d0
-  __TEXT.__objc_methlist: 0x2edc
-  __TEXT.__const: 0x1c2
-  __TEXT.__cstring: 0x4b05
-  __TEXT.__gcc_except_tab: 0x4f0
-  __TEXT.__oslogstring: 0x1b9f
+357.0.0.0.0
+  __TEXT.__text: 0x329e8
+  __TEXT.__auth_stubs: 0x7f0
+  __TEXT.__objc_methlist: 0x2f1c
+  __TEXT.__const: 0x1fa
+  __TEXT.__cstring: 0x4b25
+  __TEXT.__gcc_except_tab: 0x55c
+  __TEXT.__oslogstring: 0x1cd3
   __TEXT.__swift5_typeref: 0x180
   __TEXT.__swift5_capture: 0x20
   __TEXT.__swift_as_entry: 0xc
   __TEXT.__swift_as_ret: 0xc
-  __TEXT.__unwind_info: 0xc20
+  __TEXT.__unwind_info: 0xc48
   __TEXT.__eh_frame: 0x138
-  __TEXT.__objc_classname: 0x564
-  __TEXT.__objc_methname: 0x82f2
+  __TEXT.__objc_classname: 0x565
+  __TEXT.__objc_methname: 0x834e
   __TEXT.__objc_methtype: 0x13c1
-  __TEXT.__objc_stubs: 0x4f60
-  __DATA_CONST.__got: 0x310
-  __DATA_CONST.__const: 0x688
+  __TEXT.__objc_stubs: 0x4fc0
+  __DATA_CONST.__got: 0x318
+  __DATA_CONST.__const: 0x690
   __DATA_CONST.__objc_classlist: 0x148
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1ae8
+  __DATA_CONST.__objc_selrefs: 0x1b00
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x118
-  __AUTH_CONST.__auth_got: 0x3f8
+  __AUTH_CONST.__auth_got: 0x408
   __AUTH_CONST.__auth_ptr: 0x38
-  __AUTH_CONST.__const: 0xe10
-  __AUTH_CONST.__cfstring: 0x20c0
-  __AUTH_CONST.__objc_const: 0x56b8
+  __AUTH_CONST.__const: 0xe50
+  __AUTH_CONST.__cfstring: 0x2120
+  __AUTH_CONST.__objc_const: 0x5718
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH.__objc_data: 0x550
-  __DATA.__objc_ivar: 0x3b8
+  __DATA.__objc_ivar: 0x3c0
   __DATA.__data: 0x708
-  __DATA.__bss: 0x50
+  __DATA.__bss: 0x60
   __DATA_DIRTY.__objc_data: 0x780
   __DATA_DIRTY.__bss: 0x50
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
-  UUID: F7757F2D-BB0C-3644-81B8-6ED7578B2E85
-  Functions: 1372
-  Symbols:   3149
+  UUID: 0B259701-320B-3DE2-8E32-AE0535D27B14
+  Functions: 1384
+  Symbols:   3175
   CStrings:  0
 
Symbols:
+ +[RCCachePolicy cacheOnlyPolicy]
+ +[RCCachePolicy cacheOnlyPolicy].cold.1
+ -[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:].cold.1
+ -[RCConfigurationResource preferredLanguages]
+ -[RCConfigurationResource setPreferredLanguages:]
+ -[RCFallbackOperation preferredLanguages]
+ -[RCFallbackOperation setPreferredLanguages:]
+ GCC_except_table10
+ GCC_except_table59
+ GCC_except_table73
+ OBJC_IVAR_$_RCConfigurationResource._preferredLanguages
+ OBJC_IVAR_$_RCFallbackOperation._preferredLanguages
+ _OBJC_EHTYPE_$_NSException
+ _RCConfigurationResourcePreferredLanguagesKey
+ __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke.116
+ __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke.118
+ __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke.119
+ __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke.127
+ __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke.128
+ __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke_2.112
+ __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke_2.117
+ __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke_2.126
+ __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke_2.126.cold.1
+ __130-[RCConfigurationManager _fetchMultiConfigurationFromEndpointURL:settings:networkActivityBlock:changeTagsByRequestKey:completion:]_block_invoke.158
+ __130-[RCConfigurationManager _fetchMultiConfigurationFromEndpointURL:settings:networkActivityBlock:changeTagsByRequestKey:completion:]_block_invoke.166
+ __130-[RCConfigurationManager _fetchMultiConfigurationFromEndpointURL:settings:networkActivityBlock:changeTagsByRequestKey:completion:]_block_invoke.167
+ __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke.175
+ __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke.178
+ __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke.182
+ __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke_2.176
+ __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke_2.176.cold.1
+ __98-[RCConfigurationManager _isAllowedToReachEndpointWithSettings:configurationResource:endpointURL:]_block_invoke.151
+ __98-[RCConfigurationManager _isAllowedToReachEndpointWithSettings:configurationResource:endpointURL:]_block_invoke.154
+ ___32+[RCCachePolicy cacheOnlyPolicy]_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.114
+ __block_literal_global.124
+ __block_literal_global.172
+ __block_literal_global.4
+ _objc_begin_catch
+ _objc_end_catch
+ _objc_msgSend$isEqualToArray:
+ _objc_msgSend$rc_notCachedError
+ _objc_msgSend$setPreferredLanguages:
+ cacheOnlyPolicy.onceToken
+ cacheOnlyPolicy.result
- GCC_except_table56
- GCC_except_table70
- __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke.112
- __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke.113
- __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke.122
- __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke_2.111
- __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke_2.120
- __110-[RCConfigurationManager fetchMultiConfigurationWithSettings:networkActivityBlock:completionQueue:completion:]_block_invoke_2.120.cold.1
- __130-[RCConfigurationManager _fetchMultiConfigurationFromEndpointURL:settings:networkActivityBlock:changeTagsByRequestKey:completion:]_block_invoke.153
- __130-[RCConfigurationManager _fetchMultiConfigurationFromEndpointURL:settings:networkActivityBlock:changeTagsByRequestKey:completion:]_block_invoke.157
- __130-[RCConfigurationManager _fetchMultiConfigurationFromEndpointURL:settings:networkActivityBlock:changeTagsByRequestKey:completion:]_block_invoke.161
- __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke.165
- __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke.173
- __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke.177
- __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke_2.171
- __84-[RCConfigurationManager _fetchConfigurationFromFallbackURLWithSettings:completion:]_block_invoke_2.171.cold.1
- __98-[RCConfigurationManager _isAllowedToReachEndpointWithSettings:configurationResource:endpointURL:]_block_invoke.146
- __98-[RCConfigurationManager _isAllowedToReachEndpointWithSettings:configurationResource:endpointURL:]_block_invoke.149
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.118
- __block_literal_global.167

```
