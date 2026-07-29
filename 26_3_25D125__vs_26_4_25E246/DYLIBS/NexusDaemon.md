## NexusDaemon

> `/System/Library/PrivateFrameworks/NexusDaemon.framework/Versions/A/NexusDaemon`

```diff

-810.20.0.0.0
-  __TEXT.__text: 0x750c4
-  __TEXT.__auth_stubs: 0x18b0
-  __TEXT.__objc_methlist: 0x39c
-  __TEXT.__const: 0x1700
-  __TEXT.__swift5_typeref: 0x15a2
-  __TEXT.__swift5_capture: 0xf78
-  __TEXT.__oslogstring: 0x2a57
-  __TEXT.__cstring: 0x2487
-  __TEXT.__constg_swiftt: 0x878
-  __TEXT.__swift5_reflstr: 0x12a3
-  __TEXT.__swift5_fieldmd: 0xee4
-  __TEXT.__swift5_proto: 0xa8
-  __TEXT.__swift5_types: 0x84
-  __TEXT.__swift5_assocty: 0x150
-  __TEXT.__swift5_protos: 0x14
-  __TEXT.__swift5_builtin: 0x28
-  __TEXT.__unwind_info: 0xd60
-  __TEXT.__eh_frame: 0xc20
-  __TEXT.__objc_classname: 0x69
-  __TEXT.__objc_methname: 0xd03
-  __TEXT.__objc_methtype: 0x9b5
+820.46.0.0.0
+  __TEXT.__text: 0x732d8
+  __TEXT.__auth_stubs: 0x17d0
+  __TEXT.__objc_methlist: 0x3ec
+  __TEXT.__const: 0xe52
+  __TEXT.__constg_swiftt: 0x500
+  __TEXT.__swift5_typeref: 0x1153
+  __TEXT.__swift5_reflstr: 0xf88
+  __TEXT.__swift5_fieldmd: 0xb2c
+  __TEXT.__oslogstring: 0x2841
+  __TEXT.__cstring: 0x139a
+  __TEXT.__swift5_capture: 0xbec
+  __TEXT.__swift5_proto: 0x40
+  __TEXT.__swift5_types: 0x4c
+  __TEXT.__swift5_protos: 0x8
+  __TEXT.__swift5_assocty: 0x30
+  __TEXT.__unwind_info: 0xb28
+  __TEXT.__eh_frame: 0xd48
+  __TEXT.__objc_classname: 0x2b3
+  __TEXT.__objc_methname: 0x1945
+  __TEXT.__objc_methtype: 0xbd2
+  __TEXT.__objc_stubs: 0x640
   __DATA_CONST.__got: 0x638
-  __DATA_CONST.__const: 0x128
-  __DATA_CONST.__objc_classlist: 0x80
+  __DATA_CONST.__const: 0xc8
+  __DATA_CONST.__objc_classlist: 0x68
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3c8
+  __DATA_CONST.__objc_selrefs: 0x370
   __DATA_CONST.__objc_protorefs: 0x30
-  __AUTH_CONST.__auth_got: 0xc58
-  __AUTH_CONST.__auth_ptr: 0x430
-  __AUTH_CONST.__const: 0x2838
+  __DATA_CONST.__objc_superrefs: 0x8
+  __AUTH_CONST.__auth_got: 0xbf0
+  __AUTH_CONST.__auth_ptr: 0x328
+  __AUTH_CONST.__const: 0x1af8
   __AUTH_CONST.__cfstring: 0x80
-  __AUTH_CONST.__objc_const: 0x2100
-  __AUTH.__objc_data: 0x528
-  __AUTH.__data: 0xf68
-  __DATA.__data: 0x960
-  __DATA.__bss: 0x1730
-  __DATA.__common: 0x198
+  __AUTH_CONST.__objc_const: 0x1c18
+  __AUTH.__objc_data: 0x578
+  __AUTH.__data: 0xc38
+  __DATA.__objc_ivar: 0x4
+  __DATA.__data: 0xca8
+  __DATA.__common: 0x188
+  __DATA.__bss: 0x700
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 38CC7029-1100-3C88-9F94-BB47D1A96C71
-  Functions: 1348
-  Symbols:   789
+  UUID: B09433C2-A98C-3CC0-907D-14589BC08430
+  Functions: 1059
+  Symbols:   730
   CStrings:  0
 
Symbols:
+ -[NXXPCPublisherShim .cxx_destruct]
+ -[NXXPCPublisherShim activate]
+ -[NXXPCPublisherShim fireToken:payload:queue:replyHandler:]
+ -[NXXPCPublisherShim initWithStreamName:dispatchQueue:]
+ -[NXXPCPublisherShim setErrorHandler:]
+ -[NXXPCPublisherShim setEventHandler:]
+ OBJC_IVAR_$_NXXPCPublisherShim._xpcPublisher
+ _OBJC_CLASS_$_NXXPCPublisherShim
+ _OBJC_METACLASS_$_NXXPCPublisherShim
+ _PROTOCOLS__TtC11NexusDaemon15NXSessionDaemon.2
+ __OBJC_$_INSTANCE_METHODS_NXXPCPublisherShim
+ __OBJC_$_INSTANCE_VARIABLES_NXXPCPublisherShim
+ __OBJC_CLASS_RO_$_NXXPCPublisherShim
+ __OBJC_METACLASS_RO_$_NXXPCPublisherShim
+ _objc_claimAutoreleasedReturnValue
+ _objc_msgSend$__swift_objectForKeyedSubscript:
+ _objc_msgSend$__swift_setObject:forKeyedSubscript:
+ _objc_msgSend$acceptInvitation
+ _objc_msgSend$accounts
+ _objc_msgSend$activate
+ _objc_msgSend$activateWithCompletion:
+ _objc_msgSend$addDelegate:queue:
+ _objc_msgSend$authTagLength
+ _objc_msgSend$decryptData:aadData:error:
+ _objc_msgSend$description
+ _objc_msgSend$destination
+ _objc_msgSend$encryptData:aadData:error:
+ _objc_msgSend$endSession
+ _objc_msgSend$fireToken:payload:queue:replyHandler:
+ _objc_msgSend$init
+ _objc_msgSend$initWithAccount:destinations:transportType:
+ _objc_msgSend$initWithService:
+ _objc_msgSend$initWithStreamName:dispatchQueue:
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$initWithTitle:dispatchQueue:handler:
+ _objc_msgSend$invalidate
+ _objc_msgSend$isActive
+ _objc_msgSend$openStreamWithName:type:error:
+ _objc_msgSend$peerAddressString
+ _objc_msgSend$pinTypeActual
+ _objc_msgSend$receivedMessageData:
+ _objc_msgSend$remove
+ _objc_msgSend$removeDelegate:
+ _objc_msgSend$sendInvitation
+ _objc_msgSend$serviceIdentifier
+ _objc_msgSend$sessionID
+ _objc_msgSend$setCompletionHandler:
+ _objc_msgSend$setControlFlags:
+ _objc_msgSend$setDelegate:queue:
+ _objc_msgSend$setDispatchQueue:
+ _objc_msgSend$setEndpointFoundHandler:
+ _objc_msgSend$setErrorHandler:
+ _objc_msgSend$setEventHandler:
+ _objc_msgSend$setFlags:
+ _objc_msgSend$setNearbyActionType:
+ _objc_msgSend$setPeerEndpoint:
+ _objc_msgSend$setPromptForPINHandler:
+ _objc_msgSend$setSendMessageDataHandler:
+ _objc_msgSend$setServiceType:
+ _objc_msgSend$setSessionType:
+ _objc_msgSend$setShowPINHandlerEx:
+ _objc_msgSend$socket
+ _objc_msgSend$tryPIN:
+ _objc_msgSend$uniqueID
+ _objc_msgSend$valueForKey:
+ _objc_storeStrong
+ _swift_bridgeObjectRelease_n
+ _swift_deletedMethodError
+ _symbolic So18NXXPCPublisherShimCSg
+ _symbolic _____Sg_ABt 7Network7NWErrorO
+ block_copy_helper.121
+ block_copy_helper.129
+ block_copy_helper.137
+ block_copy_helper.145
+ block_copy_helper.152
+ block_copy_helper.165
+ block_copy_helper.27
+ block_copy_helper.28
+ block_copy_helper.30
+ block_copy_helper.35
+ block_copy_helper.39
+ block_copy_helper.42
+ block_copy_helper.43
+ block_copy_helper.46
+ block_copy_helper.50
+ block_copy_helper.53
+ block_copy_helper.58
+ block_copy_helper.60
+ block_copy_helper.62
+ block_copy_helper.68
+ block_copy_helper.70
+ block_copy_helper.78
+ block_copy_helper.79
+ block_copy_helper.84
+ block_descriptor.123
+ block_descriptor.131
+ block_descriptor.139
+ block_descriptor.147
+ block_descriptor.154
+ block_descriptor.167
+ block_descriptor.29
+ block_descriptor.30
+ block_descriptor.32
+ block_descriptor.37
+ block_descriptor.41
+ block_descriptor.44
+ block_descriptor.45
+ block_descriptor.48
+ block_descriptor.52
+ block_descriptor.55
+ block_descriptor.60
+ block_descriptor.62
+ block_descriptor.64
+ block_descriptor.70
+ block_descriptor.72
+ block_descriptor.80
+ block_descriptor.81
+ block_descriptor.86
+ block_destroy_helper.122
+ block_destroy_helper.130
+ block_destroy_helper.138
+ block_destroy_helper.146
+ block_destroy_helper.153
+ block_destroy_helper.166
+ block_destroy_helper.28
+ block_destroy_helper.29
+ block_destroy_helper.31
+ block_destroy_helper.36
+ block_destroy_helper.40
+ block_destroy_helper.43
+ block_destroy_helper.44
+ block_destroy_helper.47
+ block_destroy_helper.51
+ block_destroy_helper.54
+ block_destroy_helper.59
+ block_destroy_helper.61
+ block_destroy_helper.63
+ block_destroy_helper.69
+ block_destroy_helper.71
+ block_destroy_helper.79
+ block_destroy_helper.80
+ block_destroy_helper.85
+ objectdestroy.104Tm
+ objectdestroy.150Tm
+ objectdestroy.172Tm
+ objectdestroy.179Tm
+ objectdestroy.26Tm
+ objectdestroy.33Tm
+ objectdestroy.42Tm
+ objectdestroy.46Tm
+ objectdestroy.49Tm
- _OBJC_CLASS_$_CBDevice
- _OBJC_CLASS_$_CBDiscovery
- _OBJC_CLASS_$_CUNANPublisher
- _PROTOCOLS__TtC11NexusDaemon15NXSessionDaemon.5
- __DATA__TtC11NexusDaemon16NXNetworkManager
- __DATA__TtC11NexusDaemon20NXNANPublisherDarwin
- __DATA__TtC11NexusDaemon21NXNANSubscriberDarwin
- __DATA__TtC11NexusDaemon27NXBluetoothAdvertiserDarwin
- __IVARS__TtC11NexusDaemon16NXNetworkManager
- __IVARS__TtC11NexusDaemon20NXNANPublisherDarwin
- __IVARS__TtC11NexusDaemon21NXNANSubscriberDarwin
- __IVARS__TtC11NexusDaemon27NXBluetoothAdvertiserDarwin
- __METACLASS_DATA__TtC11NexusDaemon16NXNetworkManager
- __METACLASS_DATA__TtC11NexusDaemon20NXNANPublisherDarwin
- __METACLASS_DATA__TtC11NexusDaemon21NXNANSubscriberDarwin
- __METACLASS_DATA__TtC11NexusDaemon27NXBluetoothAdvertiserDarwin
- _associated conformance 11NexusDaemon09NXSessionB0C11MessageTypeOSHAASQ
- _associated conformance 11NexusDaemon09NXSessionB0C16MessageKeyNumberOSHAASQ
- _associated conformance 11NexusDaemon09NXSessionB0C9FrameTypeOSHAASQ
- _associated conformance 11NexusDaemon13NXNANEndpointVs12IdentifiableAA2IDsADP_SH
- _associated conformance 11NexusDaemon14NXXPCEventKeysOSHAASQ
- _associated conformance So19CBNearbyActionFlagsVs10SetAlgebraSCSQ
- _associated conformance So19CBNearbyActionFlagsVs10SetAlgebraSCs25ExpressibleByArrayLiteral
- _associated conformance So19CBNearbyActionFlagsVs9OptionSetSCSY
- _associated conformance So19CBNearbyActionFlagsVs9OptionSetSCs0E7Algebra
- _malloc
- _objectdestroyTm
- _swift_coroFrameAlloc
- _swift_getForeignTypeMetadata
- _swift_unknownObjectWeakAssign
- _swift_weakAssign
- _symbolic $s11NexusDaemon14NXNANPublisherP
- _symbolic $s11NexusDaemon15NXNANSubscriberP
- _symbolic $s11NexusDaemon21NXBluetoothAdvertiserP
- _symbolic $s14CoreUtilsSwift16CUEnvironmentKeyP
- _symbolic $ss10SetAlgebraP
- _symbolic $ss25ExpressibleByArrayLiteralP
- _symbolic $ss9OptionSetP
- _symbolic Shy_____y_____GG 14CoreUtilsSwift9CUWeakBoxV 11NexusDaemon08NXServerG0C
- _symbolic Si
- _symbolic So11CBDiscoveryCSg
- _symbolic So11CBDiscoveryCSgXw
- _symbolic So11CBDiscoveryCSgXwz_Xx
- _symbolic So14CUNANPublisherCSg
- _symbolic So14CUNANPublisherCSgXw
- _symbolic So14CUNANPublisherCSgXwz_Xx
- _symbolic So17OS_dispatch_queueC______pIeghgo_ 11NexusDaemon14NXNANPublisherP
- _symbolic So17OS_dispatch_queueC______pIeghgo_ 11NexusDaemon15NXNANSubscriberP
- _symbolic So17OS_dispatch_queueC______pIeghgo_ 11NexusDaemon21NXBluetoothAdvertiserP
- _symbolic So17OS_dispatch_queueC______pIeghnr_ 11NexusDaemon14NXNANPublisherP
- _symbolic So17OS_dispatch_queueC______pIeghnr_ 11NexusDaemon15NXNANSubscriberP
- _symbolic So17OS_dispatch_queueC______pIeghnr_ 11NexusDaemon21NXBluetoothAdvertiserP
- _symbolic So22OS_xpc_event_publisherCSg
- _symbolic _____ 11NexusDaemon09NXSessionB0C11MessageTypeO
- _symbolic _____ 11NexusDaemon09NXSessionB0C16MessageKeyNumberO
- _symbolic _____ 11NexusDaemon09NXSessionB0C9FrameTypeO
- _symbolic _____ 11NexusDaemon13NXNANEndpointV
- _symbolic _____ 11NexusDaemon14NXXPCEventKeysO
- _symbolic _____ 11NexusDaemon16NXNetworkManagerC
- _symbolic _____ 11NexusDaemon20NXNANPublisherDarwinC
- _symbolic _____ 11NexusDaemon21NXNANSubscriberDarwinC
- _symbolic _____ 11NexusDaemon27NXBluetoothAdvertiserDarwinC
- _symbolic _____ 11NexusDaemon34CreateNANPublisherCUEnvironmentKey33_9D07711E9B4D4C80C73F4B933FA38E8DLLV
- _symbolic _____ 11NexusDaemon35CreateNANSubscriberCUEnvironmentKey33_9D07711E9B4D4C80C73F4B933FA38E8DLLV
- _symbolic _____ 11NexusDaemon41CreateBluetoothAdvertiserCUEnvironmentKey33_9D07711E9B4D4C80C73F4B933FA38E8DLLV
- _symbolic _____ So18CBNearbyActionTypeV
- _symbolic _____ So19CBNearbyActionFlagsV
- _symbolic _____Iegn_ 11NexusDaemon13NXNANEndpointV
- _symbolic _____Sg 11NexusDaemon16NXNetworkManagerC
- _symbolic _____SgXw 11NexusDaemon16NXNetworkManagerC
- _symbolic _____SgXw 11NexusDaemon20NXNANPublisherDarwinC
- _symbolic _____SgXw 11NexusDaemon21NXNANSubscriberDarwinC
- _symbolic _____SgXw 11NexusDaemon27NXBluetoothAdvertiserDarwinC
- _symbolic _____SgXwz_Xx 11NexusDaemon16NXNetworkManagerC
- _symbolic _____SgXwz_Xx 11NexusDaemon20NXNANPublisherDarwinC
- _symbolic _____SgXwz_Xx 11NexusDaemon21NXNANSubscriberDarwinC
- _symbolic _____SgXwz_Xx 11NexusDaemon27NXBluetoothAdvertiserDarwinC
- _symbolic ______pSg 11NexusDaemon14NXNANPublisherP
- _symbolic ______pSg 11NexusDaemon15NXNANSubscriberP
- _symbolic ______pSg 11NexusDaemon21NXBluetoothAdvertiserP
- _symbolic ______pSgXw 11NexusDaemon15NXNANSubscriberP
- _symbolic ______pSgXwz_Xx 11NexusDaemon15NXNANSubscriberP
- _symbolic ______pSo17OS_dispatch_queueCYbc 11NexusDaemon14NXNANPublisherP
- _symbolic ______pSo17OS_dispatch_queueCYbc 11NexusDaemon15NXNANSubscriberP
- _symbolic ______pSo17OS_dispatch_queueCYbc 11NexusDaemon21NXBluetoothAdvertiserP
- _symbolic _____y_____G 14CoreUtilsSwift9CUWeakBoxV 11NexusDaemon08NXServerG0C
- _symbolic _____y_____GSg 14CoreUtilsSwift9CUWeakBoxV 11NexusDaemon08NXServerG0C
- _symbolic _____y_____y_____GG s11_SetStorageC 14CoreUtilsSwift9CUWeakBoxV 11NexusDaemon08NXServerI0C
- _symbolic _____ytIegnr_ 11NexusDaemon13NXNANEndpointV
- _symbolic y_____cSg 11NexusDaemon13NXNANEndpointV
- _type_layout_string 11NexusDaemon13NXNANEndpointV
- _type_layout_string So19CBNearbyActionFlagsV
- block_copy_helper.104
- block_copy_helper.114
- block_copy_helper.120
- block_copy_helper.122
- block_copy_helper.13
- block_copy_helper.131
- block_copy_helper.132
- block_copy_helper.136
- block_copy_helper.14
- block_copy_helper.142
- block_copy_helper.150
- block_copy_helper.16
- block_copy_helper.193
- block_copy_helper.20
- block_copy_helper.201
- block_copy_helper.209
- block_copy_helper.217
- block_copy_helper.224
- block_copy_helper.29
- block_copy_helper.34
- block_copy_helper.41
- block_copy_helper.47
- block_copy_helper.5
- block_copy_helper.54
- block_copy_helper.57
- block_copy_helper.6
- block_copy_helper.63
- block_copy_helper.8
- block_descriptor.10
- block_descriptor.106
- block_descriptor.116
- block_descriptor.122
- block_descriptor.124
- block_descriptor.133
- block_descriptor.134
- block_descriptor.138
- block_descriptor.144
- block_descriptor.15
- block_descriptor.152
- block_descriptor.16
- block_descriptor.18
- block_descriptor.195
- block_descriptor.203
- block_descriptor.211
- block_descriptor.219
- block_descriptor.22
- block_descriptor.226
- block_descriptor.31
- block_descriptor.36
- block_descriptor.43
- block_descriptor.49
- block_descriptor.56
- block_descriptor.59
- block_descriptor.65
- block_descriptor.7
- block_descriptor.8
- block_destroy_helper.105
- block_destroy_helper.115
- block_destroy_helper.121
- block_destroy_helper.123
- block_destroy_helper.132
- block_destroy_helper.133
- block_destroy_helper.137
- block_destroy_helper.14
- block_destroy_helper.143
- block_destroy_helper.15
- block_destroy_helper.151
- block_destroy_helper.17
- block_destroy_helper.194
- block_destroy_helper.202
- block_destroy_helper.21
- block_destroy_helper.210
- block_destroy_helper.218
- block_destroy_helper.225
- block_destroy_helper.30
- block_destroy_helper.35
- block_destroy_helper.42
- block_destroy_helper.48
- block_destroy_helper.55
- block_destroy_helper.58
- block_destroy_helper.6
- block_destroy_helper.64
- block_destroy_helper.7
- block_destroy_helper.9
- objectdestroy.101Tm
- objectdestroy.102Tm
- objectdestroy.32Tm
- objectdestroy.55Tm
- objectdestroy.64Tm
- objectdestroy.68Tm
- objectdestroy.6Tm
- objectdestroy.71Tm

```
