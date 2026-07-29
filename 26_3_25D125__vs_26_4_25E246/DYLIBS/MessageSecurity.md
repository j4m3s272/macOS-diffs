## MessageSecurity

> `/System/Library/PrivateFrameworks/MessageSecurity.framework/Versions/A/MessageSecurity`

```diff

-195.80.13.0.0
-  __TEXT.__text: 0x40ef0
-  __TEXT.__auth_stubs: 0xe20
-  __TEXT.__objc_methlist: 0x1cf4
-  __TEXT.__const: 0x13d4
-  __TEXT.__gcc_except_tab: 0x824
-  __TEXT.__cstring: 0x358d
-  __TEXT.__oslogstring: 0xabc
-  __TEXT.__swift5_typeref: 0x2a8
-  __TEXT.__swift5_capture: 0x10
+195.100.77.0.0
+  __TEXT.__text: 0x499b4
+  __TEXT.__auth_stubs: 0xf60
+  __TEXT.__objc_methlist: 0x2274
+  __TEXT.__const: 0x1474
+  __TEXT.__gcc_except_tab: 0x870
+  __TEXT.__cstring: 0x41b7
+  __TEXT.__oslogstring: 0xcec
+  __TEXT.__swift5_typeref: 0x2b8
   __TEXT.__constg_swiftt: 0x3f0
   __TEXT.__swift5_reflstr: 0x4e3
   __TEXT.__swift5_fieldmd: 0x58c
+  __TEXT.__swift5_proto: 0x3c
   __TEXT.__swift5_types: 0x74
   __TEXT.__swift5_builtin: 0x190
   __TEXT.__swift5_mpenum: 0x28
-  __TEXT.__swift5_proto: 0x24
-  __TEXT.__unwind_info: 0x1020
-  __TEXT.__eh_frame: 0x7f0
-  __TEXT.__objc_classname: 0x2b3
-  __TEXT.__objc_methname: 0x4011
-  __TEXT.__objc_methtype: 0x1793
-  __TEXT.__objc_stubs: 0x2820
-  __DATA_CONST.__got: 0x378
-  __DATA_CONST.__const: 0x3f90
-  __DATA_CONST.__objc_classlist: 0xe0
+  __TEXT.__unwind_info: 0x1178
+  __TEXT.__eh_frame: 0x778
+  __TEXT.__objc_classname: 0x3b4
+  __TEXT.__objc_methname: 0x4d61
+  __TEXT.__objc_methtype: 0x1bbe
+  __TEXT.__objc_stubs: 0x3340
+  __DATA_CONST.__got: 0x3b8
+  __DATA_CONST.__const: 0x3fd8
+  __DATA_CONST.__objc_classlist: 0x100
   __DATA_CONST.__objc_catlist: 0x8
-  __DATA_CONST.__objc_protolist: 0x40
+  __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe90
-  __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0xa8
-  __AUTH_CONST.__auth_got: 0x720
-  __AUTH_CONST.__auth_ptr: 0xb8
-  __AUTH_CONST.__const: 0x1a80
-  __AUTH_CONST.__cfstring: 0x24a0
-  __AUTH_CONST.__objc_const: 0x3f38
+  __DATA_CONST.__objc_selrefs: 0x1150
+  __DATA_CONST.__objc_protorefs: 0x28
+  __DATA_CONST.__objc_superrefs: 0xc8
+  __AUTH_CONST.__auth_got: 0x7c0
+  __AUTH_CONST.__auth_ptr: 0x100
+  __AUTH_CONST.__const: 0x1cc8
+  __AUTH_CONST.__cfstring: 0x35e0
+  __AUTH_CONST.__objc_const: 0x4bf8
   __AUTH_CONST.__objc_intobj: 0x18
-  __AUTH.__objc_data: 0x48
-  __DATA.__objc_ivar: 0x1ac
-  __DATA.__data: 0x1170
-  __DATA.__bss: 0x5a0
+  __AUTH.__objc_data: 0x188
+  __DATA.__objc_ivar: 0x210
+  __DATA.__data: 0x1230
+  __DATA.__bss: 0x8a0
   __DATA.__common: 0x2711
   __DATA_DIRTY.__objc_data: 0xad0
-  __DATA_DIRTY.__data: 0xa0
+  __DATA_DIRTY.__data: 0xa8
   __DATA_DIRTY.__bss: 0x30
   __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
+  - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libheimdal-asn1.dylib
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 52BC59EA-91F0-3F96-8532-111ABB30B2D0
-  Functions: 2029
-  Symbols:   3651
+  UUID: A209D53C-DAD5-3A1F-A8C2-14B0C20A547A
+  Functions: 2194
+  Symbols:   4041
   CStrings:  0
 
Symbols:
+ +[MSMessageImprint supportsSecureCoding]
+ +[MSPKIStatusInfo supportsSecureCoding]
+ +[MSTimestampRequest supportsSecureCoding]
+ +[MSTimestampResponse supportsSecureCoding]
+ -[MSMessageImprint .cxx_destruct]
+ -[MSMessageImprint algorithmIdentifier]
+ -[MSMessageImprint debugDescription]
+ -[MSMessageImprint description]
+ -[MSMessageImprint encodeWithCoder:]
+ -[MSMessageImprint expectedHashLength:]
+ -[MSMessageImprint hash]
+ -[MSMessageImprint hashedMessage]
+ -[MSMessageImprint init:hashedMessage:]
+ -[MSMessageImprint initWithCoder:]
+ -[MSMessageImprint initWithMessageImprint:]
+ -[MSMessageImprint initWithMessageImprint:].cold.1
+ -[MSMessageImprint isEqual:]
+ -[MSMessageImprint isEqualToMessageImprint:error:]
+ -[MSMessageImprint isSupportedHashAlgorithm:]
+ -[MSMessageImprint setAlgorithmIdentifier:]
+ -[MSMessageImprint setHashedMessage:]
+ -[MSPKIStatusInfo .cxx_destruct]
+ -[MSPKIStatusInfo encodeWithCoder:]
+ -[MSPKIStatusInfo failInfo]
+ -[MSPKIStatusInfo hasFailInfo]
+ -[MSPKIStatusInfo hash]
+ -[MSPKIStatusInfo initWithCoder:]
+ -[MSPKIStatusInfo initWithStatus:statusString:failInfo:hasFailInfo:]
+ -[MSPKIStatusInfo isEqual:]
+ -[MSPKIStatusInfo statusString]
+ -[MSPKIStatusInfo status]
+ -[MSTimestampRequest .cxx_destruct]
+ -[MSTimestampRequest buildMessageImprintForASN1:error:]
+ -[MSTimestampRequest buildTimestampRequest]
+ -[MSTimestampRequest buildTimestampRequest].cold.1
+ -[MSTimestampRequest buildTimestampRequest].cold.2
+ -[MSTimestampRequest certReq]
+ -[MSTimestampRequest cleanupMessageImprint:]
+ -[MSTimestampRequest createXPCMessageForTimestampFetch]
+ -[MSTimestampRequest createXPCMessageForTimestampFetch].cold.1
+ -[MSTimestampRequest dealloc]
+ -[MSTimestampRequest debugDescription]
+ -[MSTimestampRequest description]
+ -[MSTimestampRequest encodeWithCoder:]
+ -[MSTimestampRequest ensureXPCSessionExists:]
+ -[MSTimestampRequest fetchTimestampWithCompletionBlock:queue:]
+ -[MSTimestampRequest fetchTimestampWithCompletionBlock:queue:].cold.1
+ -[MSTimestampRequest fetchTimestampWithCompletionBlock:queue:].cold.2
+ -[MSTimestampRequest fetchTimestampWithError:]
+ -[MSTimestampRequest handleXPCReply:onQueue:completion:]
+ -[MSTimestampRequest hash]
+ -[MSTimestampRequest init:]
+ -[MSTimestampRequest init:server:]
+ -[MSTimestampRequest initWithCoder:]
+ -[MSTimestampRequest isEqual:]
+ -[MSTimestampRequest isEqualToTimestampRequest:error:]
+ -[MSTimestampRequest messageImprint]
+ -[MSTimestampRequest nonce]
+ -[MSTimestampRequest parseMSTimestampResponseFromReply:error:]
+ -[MSTimestampRequest parseMSTimestampResponseFromReply:error:].cold.1
+ -[MSTimestampRequest reqPolicyID]
+ -[MSTimestampRequest sendTimestampFetchAnalyticsEvent:success:]
+ -[MSTimestampRequest setCertReq:]
+ -[MSTimestampRequest setMessageImprint:]
+ -[MSTimestampRequest setNonce:]
+ -[MSTimestampRequest setReqPolicyID:]
+ -[MSTimestampRequest setTimestampRequest:]
+ -[MSTimestampRequest setTimestampServer:]
+ -[MSTimestampRequest setVersion:]
+ -[MSTimestampRequest setXpcQueue:]
+ -[MSTimestampRequest setXpcSession:]
+ -[MSTimestampRequest timestampRequest]
+ -[MSTimestampRequest timestampServer]
+ -[MSTimestampRequest validateTimestampRequestData:]
+ -[MSTimestampRequest version]
+ -[MSTimestampRequest xpcQueue]
+ -[MSTimestampRequest xpcSession]
+ -[MSTimestampResponse .cxx_destruct]
+ -[MSTimestampResponse debugDescription]
+ -[MSTimestampResponse description]
+ -[MSTimestampResponse encodeWithCoder:]
+ -[MSTimestampResponse hash]
+ -[MSTimestampResponse init:]
+ -[MSTimestampResponse init:].cold.1
+ -[MSTimestampResponse init:].cold.2
+ -[MSTimestampResponse initWithCoder:]
+ -[MSTimestampResponse isEqual:]
+ -[MSTimestampResponse isEqualToTimestampResponse:error:]
+ -[MSTimestampResponse messageImprint]
+ -[MSTimestampResponse nonce]
+ -[MSTimestampResponse parseFailureInfo:]
+ -[MSTimestampResponse parseTSAFromGeneralName:]
+ -[MSTimestampResponse parseTSTInfo:error:]
+ -[MSTimestampResponse parseTSTInfo:error:].cold.1
+ -[MSTimestampResponse parseTimeStampToken:error:]
+ -[MSTimestampResponse parseTimeStampToken:error:].cold.1
+ -[MSTimestampResponse parseTimestampResponse:]
+ -[MSTimestampResponse parseTimestampResponse:].cold.1
+ -[MSTimestampResponse serialNumber]
+ -[MSTimestampResponse setMessageImprint:]
+ -[MSTimestampResponse setNonce:]
+ -[MSTimestampResponse setSerialNumber:]
+ -[MSTimestampResponse setStatus:]
+ -[MSTimestampResponse setTimeStampToken:]
+ -[MSTimestampResponse setTimestamp:]
+ -[MSTimestampResponse setTimestampResponse:]
+ -[MSTimestampResponse setTsa:]
+ -[MSTimestampResponse setTsaPolicyID:]
+ -[MSTimestampResponse setVersion:]
+ -[MSTimestampResponse status]
+ -[MSTimestampResponse timeStampToken]
+ -[MSTimestampResponse timestampResponse]
+ -[MSTimestampResponse timestamp]
+ -[MSTimestampResponse tsaPolicyID]
+ -[MSTimestampResponse tsa]
+ -[MSTimestampResponse verifyWithMessageImprint:error:]
+ -[MSTimestampResponse verifyWithRequest:error:]
+ -[MSTimestampResponse version]
+ GCC_except_table14
+ OBJC_IVAR_$_MSMessageImprint._algorithmIdentifier
+ OBJC_IVAR_$_MSMessageImprint._hashedMessage
+ OBJC_IVAR_$_MSPKIStatusInfo._failInfo
+ OBJC_IVAR_$_MSPKIStatusInfo._hasFailInfo
+ OBJC_IVAR_$_MSPKIStatusInfo._status
+ OBJC_IVAR_$_MSPKIStatusInfo._statusString
+ OBJC_IVAR_$_MSTimestampRequest._certReq
+ OBJC_IVAR_$_MSTimestampRequest._messageImprint
+ OBJC_IVAR_$_MSTimestampRequest._nonce
+ OBJC_IVAR_$_MSTimestampRequest._reqPolicyID
+ OBJC_IVAR_$_MSTimestampRequest._timestampRequest
+ OBJC_IVAR_$_MSTimestampRequest._timestampServer
+ OBJC_IVAR_$_MSTimestampRequest._version
+ OBJC_IVAR_$_MSTimestampRequest._xpcQueue
+ OBJC_IVAR_$_MSTimestampRequest._xpcSession
+ OBJC_IVAR_$_MSTimestampResponse._messageImprint
+ OBJC_IVAR_$_MSTimestampResponse._nonce
+ OBJC_IVAR_$_MSTimestampResponse._serialNumber
+ OBJC_IVAR_$_MSTimestampResponse._status
+ OBJC_IVAR_$_MSTimestampResponse._timeStampToken
+ OBJC_IVAR_$_MSTimestampResponse._timestamp
+ OBJC_IVAR_$_MSTimestampResponse._timestampResponse
+ OBJC_IVAR_$_MSTimestampResponse._tsa
+ OBJC_IVAR_$_MSTimestampResponse._tsaPolicyID
+ OBJC_IVAR_$_MSTimestampResponse._version
+ _MSTimestampErrorCreate
+ _MSTimestampErrorCreateWithFormat
+ _MSTimestampErrorCreateWithUnderlying
+ _MSTimestampErrorDomain
+ _OBJC_CLASS_$_MSMessageImprint
+ _OBJC_CLASS_$_MSPKIStatusInfo
+ _OBJC_CLASS_$_MSTimestampRequest
+ _OBJC_CLASS_$_MSTimestampResponse
+ _OBJC_CLASS_$_NSKeyedArchiver
+ _OBJC_CLASS_$_NSKeyedUnarchiver
+ _OBJC_CLASS_$_NSURL
+ _OBJC_METACLASS_$_MSMessageImprint
+ _OBJC_METACLASS_$_MSPKIStatusInfo
+ _OBJC_METACLASS_$_MSTimestampRequest
+ _OBJC_METACLASS_$_MSTimestampResponse
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ _PROTOCOLS_MSCMSAuthEnvelopedData.5
+ _SecPolicyCreateAppleTimeStamping
+ __28-[MSTimestampResponse init:]_block_invoke.349
+ __43-[MSTimestampRequest buildTimestampRequest]_block_invoke.28
+ __62-[MSTimestampRequest fetchTimestampWithCompletionBlock:queue:]_block_invoke.95
+ __62-[MSTimestampRequest fetchTimestampWithCompletionBlock:queue:]_block_invoke.98
+ __62-[MSTimestampRequest fetchTimestampWithCompletionBlock:queue:]_block_invoke.99
+ __OBJC_$_CLASS_METHODS_MSMessageImprint
+ __OBJC_$_CLASS_METHODS_MSPKIStatusInfo
+ __OBJC_$_CLASS_METHODS_MSTimestampRequest
+ __OBJC_$_CLASS_METHODS_MSTimestampResponse
+ __OBJC_$_CLASS_PROP_LIST_MSMessageImprint
+ __OBJC_$_CLASS_PROP_LIST_MSPKIStatusInfo
+ __OBJC_$_CLASS_PROP_LIST_MSTimestampRequest
+ __OBJC_$_CLASS_PROP_LIST_MSTimestampResponse
+ __OBJC_$_CLASS_PROP_LIST_NSSecureCoding
+ __OBJC_$_INSTANCE_METHODS_MSMessageImprint
+ __OBJC_$_INSTANCE_METHODS_MSPKIStatusInfo
+ __OBJC_$_INSTANCE_METHODS_MSTimestampRequest
+ __OBJC_$_INSTANCE_METHODS_MSTimestampResponse
+ __OBJC_$_INSTANCE_VARIABLES_MSMessageImprint
+ __OBJC_$_INSTANCE_VARIABLES_MSPKIStatusInfo
+ __OBJC_$_INSTANCE_VARIABLES_MSTimestampRequest
+ __OBJC_$_INSTANCE_VARIABLES_MSTimestampResponse
+ __OBJC_$_PROP_LIST_MSMessageImprint
+ __OBJC_$_PROP_LIST_MSPKIStatusInfo
+ __OBJC_$_PROP_LIST_MSTimestampRequest
+ __OBJC_$_PROP_LIST_MSTimestampResponse
+ __OBJC_$_PROTOCOL_CLASS_METHODS_NSSecureCoding
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCoding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCoding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSSecureCoding
+ __OBJC_$_PROTOCOL_REFS_NSSecureCoding
+ __OBJC_CLASS_PROTOCOLS_$_MSMessageImprint
+ __OBJC_CLASS_PROTOCOLS_$_MSPKIStatusInfo
+ __OBJC_CLASS_PROTOCOLS_$_MSTimestampRequest
+ __OBJC_CLASS_PROTOCOLS_$_MSTimestampResponse
+ __OBJC_CLASS_RO_$_MSMessageImprint
+ __OBJC_CLASS_RO_$_MSPKIStatusInfo
+ __OBJC_CLASS_RO_$_MSTimestampRequest
+ __OBJC_CLASS_RO_$_MSTimestampResponse
+ __OBJC_LABEL_PROTOCOL_$_NSCoding
+ __OBJC_LABEL_PROTOCOL_$_NSSecureCoding
+ __OBJC_METACLASS_RO_$_MSMessageImprint
+ __OBJC_METACLASS_RO_$_MSPKIStatusInfo
+ __OBJC_METACLASS_RO_$_MSTimestampRequest
+ __OBJC_METACLASS_RO_$_MSTimestampResponse
+ __OBJC_PROTOCOL_$_NSCoding
+ __OBJC_PROTOCOL_$_NSSecureCoding
+ __OBJC_PROTOCOL_REFERENCE_$_MSCMSMessage
+ ___28-[MSTimestampResponse init:]_block_invoke
+ ___42-[MSTimestampResponse parseTSTInfo:error:]_block_invoke
+ ___43-[MSMessageImprint initWithMessageImprint:]_block_invoke
+ ___43-[MSTimestampRequest buildTimestampRequest]_block_invoke
+ ___46-[MSTimestampResponse parseTimestampResponse:]_block_invoke
+ ___49-[MSTimestampResponse parseTimeStampToken:error:]_block_invoke
+ ___55-[MSTimestampRequest createXPCMessageForTimestampFetch]_block_invoke
+ ___56-[MSTimestampRequest handleXPCReply:onQueue:completion:]_block_invoke
+ ___62-[MSTimestampRequest fetchTimestampWithCompletionBlock:queue:]_block_invoke
+ ___62-[MSTimestampRequest fetchTimestampWithCompletionBlock:queue:]_block_invoke_2
+ ___62-[MSTimestampRequest fetchTimestampWithCompletionBlock:queue:]_block_invoke_3
+ ___62-[MSTimestampRequest parseMSTimestampResponseFromReply:error:]_block_invoke
+ ___63-[MSTimestampRequest sendTimestampFetchAnalyticsEvent:success:]_block_invoke
+ ___block_descriptor_41_e8_32s_e30_"NSObject<OS_xpc_object>"8?0l
+ ___block_descriptor_48_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs48w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48bs_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48bs56w_e61_v24?0"NSObject<OS_xpc_object>"8"NSObject<OS_xpc_object>"16l
+ ___copy_helper_block_e8_32s40b
+ ___copy_helper_block_e8_32s40b48w
+ ___copy_helper_block_e8_32s40s48b
+ ___copy_helper_block_e8_32s40s48b56w
+ ___destroy_helper_block_e8_32s40s
+ ___destroy_helper_block_e8_32s40s48s
+ ___destroy_helper_block_e8_32s40s48s56w
+ ___destroy_helper_block_e8_32s40s48w
+ __block_literal_global.347
+ __block_literal_global.351
+ __block_literal_global.366
+ __block_literal_global.445
+ __block_literal_global.456
+ __block_literal_global.669
+ __block_literal_global.70
+ __block_literal_global.86
+ __block_literal_global.97
+ _analytics_send_event_lazy
+ _associated conformance So17SecCertificateRefa14CoreFoundation9_CFObjectSCSH
+ _associated conformance So17SecCertificateRefaSHSCSQ
+ _dispatch_async
+ _dispatch_queue_create
+ _kMSAppleTimestampEndpoint_ECC_ts_ec
+ _kMSAppleTimestampEndpoint_RSA_ts01
+ _objc_copyWeak
+ _objc_initWeak
+ _objc_msgSend$URLWithString:
+ _objc_msgSend$UTF8String
+ _objc_msgSend$absoluteString
+ _objc_msgSend$algorithmIdentifier
+ _objc_msgSend$appendString:
+ _objc_msgSend$archivedDataWithRootObject:requiringSecureCoding:error:
+ _objc_msgSend$buildMessageImprintForASN1:error:
+ _objc_msgSend$buildTimestampRequest
+ _objc_msgSend$certReq
+ _objc_msgSend$cleanupMessageImprint:
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$conformsToProtocol:
+ _objc_msgSend$createXPCMessageForTimestampFetch
+ _objc_msgSend$decodeBoolForKey:
+ _objc_msgSend$decodeIntegerForKey:
+ _objc_msgSend$decodeObjectOfClass:forKey:
+ _objc_msgSend$description
+ _objc_msgSend$dictionaryWithObject:forKey:
+ _objc_msgSend$embeddedContent
+ _objc_msgSend$encodeBool:forKey:
+ _objc_msgSend$encodeInteger:forKey:
+ _objc_msgSend$encodeObject:forKey:
+ _objc_msgSend$encodeOriginatorInfoCertificates:error:
+ _objc_msgSend$encodeRecipientInfo:recipientInfo:error:
+ _objc_msgSend$encryptBulkKey:
+ _objc_msgSend$encryptContent:
+ _objc_msgSend$encryptionAlgorithm
+ _objc_msgSend$encryptionKey
+ _objc_msgSend$ensureXPCSessionExists:
+ _objc_msgSend$expectedHashLength:
+ _objc_msgSend$failInfo
+ _objc_msgSend$freeRecipientInfo:
+ _objc_msgSend$getRecipients
+ _objc_msgSend$handleXPCReply:onQueue:completion:
+ _objc_msgSend$hasFailInfo
+ _objc_msgSend$hashedMessage
+ _objc_msgSend$init:
+ _objc_msgSend$init:hashedMessage:
+ _objc_msgSend$init:server:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithMessageImprint:
+ _objc_msgSend$initWithStatus:statusString:failInfo:hasFailInfo:
+ _objc_msgSend$initWithTimeIntervalSince1970:
+ _objc_msgSend$isEqualToDate:
+ _objc_msgSend$isEqualToMessageImprint:error:
+ _objc_msgSend$isEqualToTimestampRequest:error:
+ _objc_msgSend$isEqualToTimestampResponse:error:
+ _objc_msgSend$isSupportedHashAlgorithm:
+ _objc_msgSend$key
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$messageImprint
+ _objc_msgSend$nonce
+ _objc_msgSend$originator
+ _objc_msgSend$originatorIdentity
+ _objc_msgSend$parseFailureInfo:
+ _objc_msgSend$parseMSTimestampResponseFromReply:error:
+ _objc_msgSend$parseTSAFromGeneralName:
+ _objc_msgSend$parseTSTInfo:error:
+ _objc_msgSend$parseTimeStampToken:error:
+ _objc_msgSend$parseTimestampResponse:
+ _objc_msgSend$reqPolicyID
+ _objc_msgSend$sendTimestampFetchAnalyticsEvent:success:
+ _objc_msgSend$serialNumber
+ _objc_msgSend$setAlgorithmIdentifier:
+ _objc_msgSend$setDateStyle:
+ _objc_msgSend$setHashedMessage:
+ _objc_msgSend$setMessageImprint:
+ _objc_msgSend$setNonce:
+ _objc_msgSend$setSerialNumber:
+ _objc_msgSend$setTimeStampToken:
+ _objc_msgSend$setTimeStyle:
+ _objc_msgSend$setTimestamp:
+ _objc_msgSend$setTimestampResponse:
+ _objc_msgSend$setTsa:
+ _objc_msgSend$status
+ _objc_msgSend$statusString
+ _objc_msgSend$stringWithString:
+ _objc_msgSend$timeStampToken
+ _objc_msgSend$timeZoneWithName:
+ _objc_msgSend$timestamp
+ _objc_msgSend$timestampRequest
+ _objc_msgSend$timestampResponse
+ _objc_msgSend$timestampServer
+ _objc_msgSend$tsa
+ _objc_msgSend$tsaPolicyID
+ _objc_msgSend$unarchivedObjectOfClass:fromData:error:
+ _objc_msgSend$validateTimestampRequestData:
+ _objc_msgSend$verifySignaturesAndSignersWithPolicies:verifyTime:error:
+ _objc_msgSend$verifyWithMessageImprint:error:
+ _objc_sync_enter
+ _objc_sync_exit
+ _xpc_dictionary_create
+ _xpc_dictionary_get_data
+ _xpc_dictionary_get_int64
+ _xpc_dictionary_get_string
+ _xpc_dictionary_set_bool
+ _xpc_dictionary_set_data
+ _xpc_dictionary_set_string
+ _xpc_rich_error_copy_description
+ _xpc_session_cancel
+ _xpc_session_create_xpc_service
+ _xpc_session_send_message_with_reply_async
+ _xpc_session_send_message_with_reply_sync
- _PROTOCOLS_MSCMSAuthEnvelopedData.8
- _memset
- _swift_deallocObject

```
