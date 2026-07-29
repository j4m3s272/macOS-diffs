## CryptoTokenKit

> `/System/Library/Frameworks/CryptoTokenKit.framework/Versions/A/CryptoTokenKit`

```diff

-805.80.2.0.0
-  __TEXT.__text: 0x5b980
-  __TEXT.__auth_stubs: 0x12f0
+805.100.44.0.1
+  __TEXT.__text: 0x5c3cc
+  __TEXT.__auth_stubs: 0x12d0
   __TEXT.__delay_helper: 0x1f0
-  __TEXT.__objc_methlist: 0x4698
-  __TEXT.__const: 0x711
-  __TEXT.__oslogstring: 0x3703
-  __TEXT.__cstring: 0x3650
-  __TEXT.__gcc_except_tab: 0x15b4
-  __TEXT.__swift5_typeref: 0x26a
-  __TEXT.__swift5_capture: 0x300
+  __TEXT.__objc_methlist: 0x4780
+  __TEXT.__const: 0x781
+  __TEXT.__oslogstring: 0x3743
+  __TEXT.__cstring: 0x2ece
+  __TEXT.__gcc_except_tab: 0x1598
+  __TEXT.__swift5_typeref: 0x268
+  __TEXT.__swift5_capture: 0x2a8
   __TEXT.__constg_swiftt: 0x2d4
   __TEXT.__swift5_builtin: 0x14
-  __TEXT.__swift5_reflstr: 0x3f
+  __TEXT.__swift5_reflstr: 0x48
   __TEXT.__swift5_fieldmd: 0xfc
-  __TEXT.__swift5_proto: 0x28
+  __TEXT.__swift5_assocty: 0x18
+  __TEXT.__swift5_proto: 0x30
   __TEXT.__swift5_types: 0x1c
-  __TEXT.__unwind_info: 0x1978
-  __TEXT.__eh_frame: 0x720
-  __TEXT.__objc_classname: 0xbcf
-  __TEXT.__objc_methname: 0x91bc
-  __TEXT.__objc_methtype: 0x215d
-  __TEXT.__objc_stubs: 0x64a0
-  __DATA_CONST.__got: 0x710
+  __TEXT.__unwind_info: 0x1a58
+  __TEXT.__eh_frame: 0x6a8
+  __TEXT.__objc_classname: 0xc71
+  __TEXT.__objc_methname: 0x94a2
+  __TEXT.__objc_methtype: 0x2950
+  __TEXT.__objc_stubs: 0x6920
+  __DATA_CONST.__got: 0x718
   __DATA_CONST.__const: 0x4e0
   __DATA_CONST.__objc_classlist: 0x2f8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x21a0
+  __DATA_CONST.__objc_selrefs: 0x2228
   __DATA_CONST.__objc_protorefs: 0x98
   __DATA_CONST.__objc_superrefs: 0x278
   __DATA_CONST.__objc_arraydata: 0x8
-  __AUTH_CONST.__auth_got: 0x988
-  __AUTH_CONST.__auth_ptr: 0x140
-  __AUTH_CONST.__const: 0x26f8
-  __AUTH_CONST.__cfstring: 0x2580
-  __AUTH_CONST.__objc_const: 0x87e8
+  __AUTH_CONST.__auth_got: 0x978
+  __AUTH_CONST.__auth_ptr: 0x158
+  __AUTH_CONST.__const: 0x2778
+  __AUTH_CONST.__cfstring: 0x25a0
+  __AUTH_CONST.__objc_const: 0x8808
   __AUTH_CONST.__objc_intobj: 0x288
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x478
   __AUTH.__data: 0x240
-  __DATA.__objc_ivar: 0x560
+  __DATA.__objc_ivar: 0x564
   __DATA.__data: 0xf00
-  __DATA.__bss: 0x67d
+  __DATA.__bss: 0x780
   __DATA.__common: 0x28
   __DATA_DIRTY.__objc_data: 0x19a0
   __DATA_DIRTY.__bss: 0x2a8

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 7E6B45B7-8440-337F-8122-7E195F45F646
-  Functions: 2256
-  Symbols:   5096
+  UUID: F83B4058-AFFB-39D0-82D3-A2AA8D1D3243
+  Functions: 2324
+  Symbols:   5240
   CStrings:  0
 
Symbols:
+ +[TKBERTLVRecord isEndOfContentMarkerAtSource:]
+ +[TKBERTLVRecord parseChildTLVRecordFromSource:nestingLevel:]
+ +[TKBERTLVRecord parseFromDataSource:nestingLevel:]
+ +[TKBERTLVRecord parseIndefiniteLengthValueFromDataSource:nestingLevel:]
+ +[TKBERTLVRecord parseLongFormValueFromDataSource:lengthByte:]
+ +[TKBERTLVRecord parseShortFormValueFromDataSource:length:]
+ +[TKBERTLVRecord parseTagFromDataSource:tag:]
+ +[TKBERTLVRecord parseValueFromDataSource:]
+ +[TKBERTLVRecord parseValueFromDataSource:nestingLevel:]
+ +[TKBERTLVRecord validateIndefiniteLengthBounds:]
+ +[TKCompactTLVRecord parseFromDataSource:nestingLevel:]
+ +[TKSimpleTLVRecord parseFromDataSource:]
+ +[TKSimpleTLVRecord parseFromDataSource:nestingLevel:]
+ +[TKTLVRecord parseFromDataSource:nestingLevel:]
+ +[TKTLVRecord sequenceOfRecordsFromData:nestingLevel:]
+ -[TKDataSource fetchByte:]
+ -[TKSmartCard calculateChunkInfoForIns:data:offset:chained:isCase4:]
+ -[TKSmartCard handleApduResponse:body:le:isCase4:synchronous:error:reply:]
+ -[TKSmartCard inSlotQueueExecuteBlock:synchronous:]
+ -[TKSmartCard querySessionSynchronous:reply:]
+ -[TKSmartCard querySessionSynchronous:reply:].cold.1
+ -[TKSmartCard remoteSessionWithErrorHandler:synchronous:]
+ -[TKSmartCard transmitRequest:synchronous:reply:]
+ -[TKSmartCard transmitRequest:synchronous:reply:].cold.1
+ -[TKSmartCard transmitRequest:synchronous:reply:].cold.2
+ -[TKSmartCard transmitRequest:synchronous:reply:].cold.3
+ -[TKSmartCard transmitSynchronouslyChunkedIns:p1:p2:data:offset:realLe:chained:isCase4:responseBody:sw:error:]
+ -[TKSmartCard validateSendInsPreconditionsWithError:]
+ -[TKSmartCard validateSendInsPreconditionsWithError:].cold.1
+ GCC_except_table164
+ GCC_except_table194
+ GCC_except_table199
+ GCC_except_table207
+ GCC_except_table38
+ OBJC_IVAR_$_TKSmartCard._apduQueue
+ _NSRangeException
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_40
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_48
+ _OUTLINED_FUNCTION_55
+ _OUTLINED_FUNCTION_57
+ _OUTLINED_FUNCTION_60
+ _OUTLINED_FUNCTION_61
+ _OUTLINED_FUNCTION_65
+ __110-[TKSmartCard transmitSynchronouslyChunkedIns:p1:p2:data:offset:realLe:chained:isCase4:responseBody:sw:error:]_block_invoke.419
+ __110-[TKSmartCard transmitSynchronouslyChunkedIns:p1:p2:data:offset:realLe:chained:isCase4:responseBody:sw:error:]_block_invoke.422
+ __39-[TKSmartCard releaseSessionWithReply:]_block_invoke.321
+ __39-[TKSmartCard releaseSessionWithReply:]_block_invoke.326
+ __39-[TKSmartCard releaseSessionWithReply:]_block_invoke_2.327
+ __43-[TKSmartCard sendIns:p1:p2:data:le:reply:]_block_invoke.412
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke.331
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke.334
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke.334.cold.1
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke.335
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke.337
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke.342
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke.342.cold.1
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke.343
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke_2.336
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke_2.336.cold.1
+ __45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke_2.cold.1
+ __49-[TKSmartCard transmitRequest:synchronous:reply:]_block_invoke.366
+ __49-[TKSmartCard transmitRequest:synchronous:reply:]_block_invoke.cold.1
+ __85-[TKSmartCard transmitChunkedIns:p1:p2:data:fromOffset:realLe:chained:isCase4:reply:]_block_invoke.400
+ __MergedGlobals
+ ___110-[TKSmartCard transmitSynchronouslyChunkedIns:p1:p2:data:offset:realLe:chained:isCase4:responseBody:sw:error:]_block_invoke
+ ___110-[TKSmartCard transmitSynchronouslyChunkedIns:p1:p2:data:offset:realLe:chained:isCase4:responseBody:sw:error:]_block_invoke_2
+ ___43-[TKSmartCard sendIns:p1:p2:data:le:reply:]_block_invoke_2
+ ___45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke
+ ___45-[TKSmartCard querySessionSynchronous:reply:]_block_invoke_2
+ ___46-[TKSmartCard sendIns:p1:p2:data:le:sw:error:]_block_invoke_2
+ ___46-[TKSmartCard sendIns:p1:p2:data:le:sw:error:]_block_invoke_3
+ ___49-[TKSmartCard transmitRequest:synchronous:reply:]_block_invoke
+ ___74-[TKSmartCard handleApduResponse:body:le:isCase4:synchronous:error:reply:]_block_invoke
+ ___85-[TKSmartCard transmitChunkedIns:p1:p2:data:fromOffset:realLe:chained:isCase4:reply:]_block_invoke_2
+ ___block_descriptor_108_e8_32s40s48bs56w_e5_v8?0l
+ ___block_descriptor_108_e8_32s40s48s56bs_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_108_e8_32s40s48s56r64r72r80r88r_e5_v8?0l
+ ___block_descriptor_49_e8_32s40bs_e17_v16?0"NSError"8l
+ ___block_descriptor_49_e8_32s40bs_e67_v32?0"<TKProtocolSmartCardSession>"8"NSDictionary"16"NSError"24l
+ ___block_descriptor_64_e8_32s40r48r_e31_v28?0"NSData"8S16"NSError"20l
+ ___block_descriptor_65_e8_32s40s48bs_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_67_e8_32s40s48bs56w_e5_v8?0l
+ ___block_descriptor_73_e8_32s40r48r56r_e28_v24?0"NSData"8"NSError"16l
+ ___copy_helper_block_e8_32s40s48b56w
+ ___copy_helper_block_e8_32s40s48s56b
+ ___copy_helper_block_e8_32s40s48s56r64r72r80r88r
+ ___destroy_helper_block_e8_32s40s48s56r64r72r80r88r
+ ___destroy_helper_block_e8_32s40s48s56w
+ __block_literal_global.329
+ __block_literal_global.340
+ __block_literal_global.361
+ __block_literal_global.376
+ __block_literal_global.381
+ __block_literal_global.383
+ __block_literal_global.961
+ _objc_msgSend$addAuthenticatorWithUserUuid:identifiedBy:authenticatedBy:withReply:
+ _objc_msgSend$calculateChunkInfoForIns:data:offset:chained:isCase4:
+ _objc_msgSend$clearAccessTokenKeyCacheWithReply:
+ _objc_msgSend$createIntermediateKeyWithUserUuid:contextWithPassword:withReply:
+ _objc_msgSend$getAccessTokenKeyWithUserUuid:hashString:withReply:
+ _objc_msgSend$getAuthenticatorForChallengeWithUserUuid:authenticatedBy:withReply:
+ _objc_msgSend$handleApduResponse:body:le:isCase4:synchronous:error:reply:
+ _objc_msgSend$identities
+ _objc_msgSend$identityRef
+ _objc_msgSend$inSlotQueueExecuteBlock:synchronous:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$isEndOfContentMarkerAtSource:
+ _objc_msgSend$listAccessTokenKeysWithUserUuid:withReply:
+ _objc_msgSend$listAuthenticatorsWithUserUuid:withReply:
+ _objc_msgSend$listIntermediateKeysWithReply:
+ _objc_msgSend$lock
+ _objc_msgSend$parseChildTLVRecordFromSource:nestingLevel:
+ _objc_msgSend$parseFromDataSource:nestingLevel:
+ _objc_msgSend$parseIndefiniteLengthValueFromDataSource:nestingLevel:
+ _objc_msgSend$parseLongFormValueFromDataSource:lengthByte:
+ _objc_msgSend$parseShortFormValueFromDataSource:length:
+ _objc_msgSend$parseTagFromDataSource:tag:
+ _objc_msgSend$parseValueFromDataSource:nestingLevel:
+ _objc_msgSend$querySessionSynchronous:reply:
+ _objc_msgSend$registerAccessTokenKeyWithUserUuid:authenticatedBy:identifiedBy:withReply:
+ _objc_msgSend$registerKeybagUnlockWithUserUuid:contextWithPassword:useOti:withReply:
+ _objc_msgSend$remoteSessionWithErrorHandler:synchronous:
+ _objc_msgSend$removeAuthenticatorWithUserUuid:identifiedBy:withReply:
+ _objc_msgSend$removeIntermediateKeyWithUserUuid:reply:
+ _objc_msgSend$sequenceOfRecordsFromData:nestingLevel:
+ _objc_msgSend$setData:
+ _objc_msgSend$setDateStyle:
+ _objc_msgSend$setTimeStyle:
+ _objc_msgSend$tokenIDs
+ _objc_msgSend$transmitRequest:synchronous:reply:
+ _objc_msgSend$transmitSynchronouslyChunkedIns:p1:p2:data:offset:realLe:chained:isCase4:responseBody:sw:error:
+ _objc_msgSend$unlock
+ _objc_msgSend$unlockAccessTokenKeyWithUserUuid:authenticatedBy:withReply:
+ _objc_msgSend$unlockKeybagWithUserUuid:authenticatedBy:useOti:withReply:
+ _objc_msgSend$unregisterAccessTokenKeyWithUserUuid:hashString:withReply:
+ _objc_msgSend$validateIndefiniteLengthBounds:
+ _objc_msgSend$validateSendInsPreconditionsWithError:
+ _symbolic $sSY
+ _symbolic ypSg
+ block_copy_helper.105
+ block_copy_helper.119
+ block_copy_helper.12
+ block_copy_helper.127
+ block_copy_helper.131
+ block_copy_helper.22
+ block_copy_helper.26
+ block_copy_helper.36
+ block_copy_helper.47
+ block_copy_helper.5
+ block_copy_helper.53
+ block_copy_helper.61
+ block_copy_helper.69
+ block_copy_helper.72
+ block_copy_helper.76
+ block_copy_helper.8
+ block_copy_helper.84
+ block_copy_helper.88
+ block_copy_helper.99
+ block_descriptor.10
+ block_descriptor.101
+ block_descriptor.107
+ block_descriptor.121
+ block_descriptor.129
+ block_descriptor.133
+ block_descriptor.14
+ block_descriptor.24
+ block_descriptor.28
+ block_descriptor.38
+ block_descriptor.49
+ block_descriptor.55
+ block_descriptor.63
+ block_descriptor.7
+ block_descriptor.71
+ block_descriptor.74
+ block_descriptor.78
+ block_descriptor.86
+ block_descriptor.90
+ block_destroy_helper.100
+ block_destroy_helper.106
+ block_destroy_helper.120
+ block_destroy_helper.128
+ block_destroy_helper.13
+ block_destroy_helper.132
+ block_destroy_helper.23
+ block_destroy_helper.27
+ block_destroy_helper.37
+ block_destroy_helper.48
+ block_destroy_helper.54
+ block_destroy_helper.6
+ block_destroy_helper.62
+ block_destroy_helper.70
+ block_destroy_helper.73
+ block_destroy_helper.77
+ block_destroy_helper.85
+ block_destroy_helper.89
+ block_destroy_helper.9
+ objectdestroy.20Tm
- -[TKSmartCard handleApduResponse:body:le:isCase4:error:reply:]
- -[TKSmartCard inSlotQueueExecuteBlock:]
- -[TKSmartCard querySessionWithReply:]
- -[TKSmartCard querySessionWithReply:].cold.1
- -[TKSmartCard remoteSessionWithErrorHandler:]
- -[TKSmartCard sendIns:p1:p2:data:le:reply:].cold.1
- -[TKSmartCard transmitRequest:reply:].cold.1
- -[TKSmartCard transmitRequest:reply:].cold.2
- -[TKSmartCard transmitRequest:reply:].cold.3
- GCC_except_table163
- GCC_except_table184
- GCC_except_table189
- GCC_except_table192
- _OUTLINED_FUNCTION_22
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.330
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.332
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.334
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.339
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.339.cold.1
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.340
- __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.331
- __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.331.cold.1
- __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.333
- __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.333.cold.1
- __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.cold.1
- __37-[TKSmartCard transmitRequest:reply:]_block_invoke.363
- __37-[TKSmartCard transmitRequest:reply:]_block_invoke.cold.1
- __39-[TKSmartCard releaseSessionWithReply:]_block_invoke.320
- __39-[TKSmartCard releaseSessionWithReply:]_block_invoke.325
- __39-[TKSmartCard releaseSessionWithReply:]_block_invoke_2.326
- __43-[TKSmartCard sendIns:p1:p2:data:le:reply:]_block_invoke.409
- __85-[TKSmartCard transmitChunkedIns:p1:p2:data:fromOffset:realLe:chained:isCase4:reply:]_block_invoke.397
- ___37-[TKSmartCard querySessionWithReply:]_block_invoke
- ___37-[TKSmartCard querySessionWithReply:]_block_invoke_2
- ___37-[TKSmartCard transmitRequest:reply:]_block_invoke
- ___62-[TKSmartCard handleApduResponse:body:le:isCase4:error:reply:]_block_invoke
- ___block_descriptor_48_e8_32s40bs_e67_v32?0"<TKProtocolSmartCardSession>"8"NSDictionary"16"NSError"24l
- ___block_descriptor_64_e8_32s40s48bs_e28_v24?0"NSData"8"NSError"16l
- ___block_descriptor_94_e8_32s40s48bs56r_e28_v24?0"NSData"8"NSError"16l
- ___copy_helper_block_e8_32s40s48b56r
- __block_literal_global.328
- __block_literal_global.337
- __block_literal_global.358
- __block_literal_global.373
- __block_literal_global.378
- __block_literal_global.380
- __block_literal_global.941
- __connect
- __initialized
- _objc_msgSend$handleApduResponse:body:le:isCase4:error:reply:
- _objc_msgSend$inSlotQueueExecuteBlock:
- _objc_msgSend$querySessionWithReply:
- _objc_msgSend$remoteSessionWithErrorHandler:
- _objc_msgSend$setSynchronous:
- _objc_msgSend$synchronous
- _objc_msgSend$transmitRequest:reply:
- _objc_retainAutoreleaseReturnValue
- _symbolic _____y_____G s23_ContiguousArrayStorageC So15SecKeyAlgorithma
- block_copy_helper.100
- block_copy_helper.108
- block_copy_helper.112
- block_copy_helper.118
- block_copy_helper.122
- block_copy_helper.13
- block_copy_helper.132
- block_copy_helper.136
- block_copy_helper.144
- block_copy_helper.148
- block_copy_helper.27
- block_copy_helper.34
- block_copy_helper.38
- block_copy_helper.48
- block_copy_helper.52
- block_copy_helper.62
- block_copy_helper.71
- block_copy_helper.77
- block_copy_helper.85
- block_copy_helper.93
- block_copy_helper.96
- block_descriptor.102
- block_descriptor.110
- block_descriptor.114
- block_descriptor.120
- block_descriptor.124
- block_descriptor.134
- block_descriptor.138
- block_descriptor.146
- block_descriptor.15
- block_descriptor.150
- block_descriptor.29
- block_descriptor.36
- block_descriptor.40
- block_descriptor.50
- block_descriptor.54
- block_descriptor.64
- block_descriptor.73
- block_descriptor.79
- block_descriptor.87
- block_descriptor.95
- block_descriptor.98
- block_destroy_helper.101
- block_destroy_helper.109
- block_destroy_helper.113
- block_destroy_helper.119
- block_destroy_helper.123
- block_destroy_helper.133
- block_destroy_helper.137
- block_destroy_helper.14
- block_destroy_helper.145
- block_destroy_helper.149
- block_destroy_helper.28
- block_destroy_helper.35
- block_destroy_helper.39
- block_destroy_helper.49
- block_destroy_helper.53
- block_destroy_helper.63
- block_destroy_helper.72
- block_destroy_helper.78
- block_destroy_helper.86
- block_destroy_helper.94
- block_destroy_helper.97
- objectdestroy.8Tm

```
