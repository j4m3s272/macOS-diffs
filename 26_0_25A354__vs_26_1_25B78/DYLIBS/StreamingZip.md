## StreamingZip

> `/System/Library/PrivateFrameworks/StreamingZip.framework/Versions/A/StreamingZip`

```diff

-241.0.0.0.0
-  __TEXT.__text: 0x14700
+245.40.1.0.0
+  __TEXT.__text: 0x14ac0
   __TEXT.__auth_stubs: 0xaa0
-  __TEXT.__objc_methlist: 0x5d4
+  __TEXT.__objc_methlist: 0x604
   __TEXT.__const: 0xea
-  __TEXT.__cstring: 0x56d1
-  __TEXT.__gcc_except_tab: 0x258
+  __TEXT.__cstring: 0x57c9
+  __TEXT.__gcc_except_tab: 0x26c
   __TEXT.__oslogstring: 0x1e3
-  __TEXT.__unwind_info: 0x290
+  __TEXT.__unwind_info: 0x2c8
   __TEXT.__eh_frame: 0xb4
-  __TEXT.__objc_classname: 0xca
-  __TEXT.__objc_methname: 0xea2
-  __TEXT.__objc_methtype: 0x441
-  __TEXT.__objc_stubs: 0xbc0
+  __TEXT.__objc_classname: 0xc9
+  __TEXT.__objc_methname: 0xf0c
+  __TEXT.__objc_methtype: 0x46e
+  __TEXT.__objc_stubs: 0xc00
   __DATA_CONST.__got: 0x90
   __DATA_CONST.__const: 0x728
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x418
+  __DATA_CONST.__objc_selrefs: 0x438
   __AUTH_CONST.__auth_got: 0x560
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x420
-  __AUTH_CONST.__cfstring: 0x2f60
-  __AUTH_CONST.__objc_const: 0x6a0
+  __AUTH_CONST.__const: 0x4b0
+  __AUTH_CONST.__cfstring: 0x2fc0
+  __AUTH_CONST.__objc_const: 0x6c0
   __DATA.__objc_protorefs: 0x10
   __DATA.__objc_classrefs: 0x70
   __DATA.__objc_superrefs: 0x8
-  __DATA.__objc_ivar: 0x2c
+  __DATA.__objc_ivar: 0x30
   __DATA.__data: 0x308
   __DATA.__bss: 0x51
   __DATA_DIRTY.__objc_data: 0xa0

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 9C18A323-69E6-3372-A592-2E65AA0A682C
-  Functions: 180
-  Symbols:   695
+  UUID: 7343F2FC-D040-320D-AF42-7E42AFB707FA
+  Functions: 192
+  Symbols:   714
   CStrings:  0
 
Symbols:
+ +[SZExtractor(Testing) availableExtractionMemory]
+ +[SZExtractor(Testing) maxAvailableExtractionMemory]
+ -[SZExtractor _runWithLock:]
+ -[SZExtractor setUnzipServiceConnection:]
+ GCC_except_table116
+ GCC_except_table31
+ GCC_except_table37
+ GCC_except_table62
+ GCC_except_table73
+ GCC_except_table85
+ OBJC_IVAR_$_SZExtractor._ivarLock
+ _OBJC_$_PROP_LIST_SZExtractor.477
+ __44+[SZExtractor(Testing) servicePIDWithError:]_block_invoke.484
+ __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.197
+ __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.208
+ __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.210
+ __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.215
+ __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.218
+ __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.220
+ __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.252
+ __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.253
+ __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.260
+ __73-[SZExtractor _suspendStreamWithCompletionBlockSynchronously:completion:]_block_invoke.276
+ __76-[SZExtractor _prepareForRemoteExtractionSynchronously:withCompletionBlock:]_block_invoke.130
+ __76-[SZExtractor _prepareForRemoteExtractionSynchronously:withCompletionBlock:]_block_invoke.97
+ __76-[SZExtractor _prepareForRemoteExtractionSynchronously:withCompletionBlock:]_block_invoke_2.131
+ __ReserveUpToBytes
+ __TryReserveBytes
+ ___36-[SZExtractor setExtractorDelegate:]_block_invoke
+ ___76-[SZExtractor _prepareForRemoteExtractionSynchronously:withCompletionBlock:]_block_invoke_4
+ ___block_descriptor_48_e8_32s40s_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48s56r_e5_v8?0l
+ ___copy_helper_block_e8_32s40s
+ ___copy_helper_block_e8_32s40s48s56r
+ ___destroy_helper_block_e8_32s40s48s56r
+ __block_literal_global.100
+ _objc_msgSend$_runWithLock:
+ _objc_msgSend$description
+ _objc_msgSend$setUnzipServiceConnection:
- GCC_except_table104
- GCC_except_table40
- GCC_except_table46
- GCC_except_table69
- GCC_except_table77
- _OBJC_$_PROP_LIST_SZExtractor.469
- __44+[SZExtractor(Testing) servicePIDWithError:]_block_invoke.476
- __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.181
- __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.192
- __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.194
- __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.199
- __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.202
- __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.204
- __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.236
- __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.237
- __47-[SZExtractor supplyBytes:withCompletionBlock:]_block_invoke.244
- __73-[SZExtractor _suspendStreamWithCompletionBlockSynchronously:completion:]_block_invoke.260
- __76-[SZExtractor _prepareForRemoteExtractionSynchronously:withCompletionBlock:]_block_invoke.117
- __76-[SZExtractor _prepareForRemoteExtractionSynchronously:withCompletionBlock:]_block_invoke.85
- __block_literal_global.99
- _objc_msgSend$setLastResumptionOffset:

```
