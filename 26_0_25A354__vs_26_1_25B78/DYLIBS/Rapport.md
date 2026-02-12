## Rapport

> `/System/Library/PrivateFrameworks/Rapport.framework/Versions/A/Rapport`

```diff

-715.100.1.1.1
-  __TEXT.__text: 0x9dad0
-  __TEXT.__auth_stubs: 0x1980
-  __TEXT.__objc_methlist: 0x8d64
-  __TEXT.__const: 0x34a8
-  __TEXT.__cstring: 0x14454
+716.201.1.0.0
+  __TEXT.__text: 0xa32b0
+  __TEXT.__auth_stubs: 0x1aa0
+  __TEXT.__objc_methlist: 0x8e54
+  __TEXT.__const: 0x3978
+  __TEXT.__cstring: 0x14824
   __TEXT.__gcc_except_tab: 0x16f4
-  __TEXT.__oslogstring: 0x69d
-  __TEXT.__swift5_typeref: 0x663
-  __TEXT.__swift5_fieldmd: 0x608
-  __TEXT.__constg_swiftt: 0x5a4
-  __TEXT.__swift5_reflstr: 0x28b
-  __TEXT.__swift5_proto: 0xf0
-  __TEXT.__swift5_types: 0x80
-  __TEXT.__swift5_capture: 0x94
+  __TEXT.__oslogstring: 0x6cd
+  __TEXT.__swift5_typeref: 0x779
+  __TEXT.__swift5_capture: 0xd0
+  __TEXT.__swift5_fieldmd: 0x7f4
+  __TEXT.__constg_swiftt: 0x6f0
+  __TEXT.__swift5_reflstr: 0x35c
+  __TEXT.__swift5_proto: 0x128
+  __TEXT.__swift5_types: 0x98
+  __TEXT.__swift_as_entry: 0x4
+  __TEXT.__swift_as_ret: 0x4
   __TEXT.__swift5_assocty: 0x40
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x2428
-  __TEXT.__eh_frame: 0x598
-  __TEXT.__objc_classname: 0xab4
-  __TEXT.__objc_methname: 0x109c2
-  __TEXT.__objc_methtype: 0x2b5f
-  __TEXT.__objc_stubs: 0x8dc0
-  __DATA_CONST.__got: 0x3a0
-  __DATA_CONST.__const: 0x1128
-  __DATA_CONST.__objc_classlist: 0x288
+  __TEXT.__unwind_info: 0x2578
+  __TEXT.__eh_frame: 0x7b0
+  __TEXT.__objc_classname: 0xac4
+  __TEXT.__objc_methname: 0x10b0b
+  __TEXT.__objc_methtype: 0x2b95
+  __TEXT.__objc_stubs: 0x8e00
+  __DATA_CONST.__got: 0x3e8
+  __DATA_CONST.__const: 0x10f0
+  __DATA_CONST.__objc_classlist: 0x298
   __DATA_CONST.__objc_catlist: 0x20
-  __DATA_CONST.__objc_protolist: 0x138
+  __DATA_CONST.__objc_protolist: 0x150
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3990
-  __DATA_CONST.__objc_protorefs: 0xd8
+  __DATA_CONST.__objc_selrefs: 0x3a10
+  __DATA_CONST.__objc_protorefs: 0xe8
   __DATA_CONST.__objc_superrefs: 0x1d8
   __DATA_CONST.__objc_arraydata: 0xb0
-  __AUTH_CONST.__auth_got: 0xcd0
-  __AUTH_CONST.__auth_ptr: 0x248
-  __AUTH_CONST.__const: 0x2770
-  __AUTH_CONST.__cfstring: 0x5140
-  __AUTH_CONST.__objc_const: 0x10478
+  __AUTH_CONST.__auth_got: 0xd60
+  __AUTH_CONST.__auth_ptr: 0x260
+  __AUTH_CONST.__const: 0x2980
+  __AUTH_CONST.__cfstring: 0x51a0
+  __AUTH_CONST.__objc_const: 0x10740
   __AUTH_CONST.__objc_intobj: 0x2b8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH.__objc_data: 0x5e8
-  __AUTH.__data: 0x7c0
-  __DATA.__objc_ivar: 0x1118
-  __DATA.__data: 0x1d08
-  __DATA.__bss: 0x2240
-  __DATA.__common: 0x48
+  __AUTH.__objc_data: 0x7a0
+  __AUTH.__data: 0x8b0
+  __DATA.__objc_ivar: 0x1120
+  __DATA.__data: 0x1e08
+  __DATA.__bss: 0x2a60
+  __DATA.__common: 0x68
   __DATA_DIRTY.__objc_data: 0x14a0
   __DATA_DIRTY.__data: 0x200
   __DATA_DIRTY.__bss: 0x14
+  - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CryptoKit.framework/Versions/A/CryptoKit
   - /System/Library/Frameworks/ExtensionFoundation.framework/Versions/A/ExtensionFoundation

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A765DB23-75E9-3E9D-A83A-6A52C4E5D6A0
-  Functions: 4394
-  Symbols:   8078
+  UUID: 9885376B-579B-3DED-B98F-E25CE13D687D
+  Functions: 4502
+  Symbols:   8146
   CStrings:  0
 
Symbols:
+ +[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]
+ +[RPNWFramer startConnection:token:]
+ +[RPNWFramer startConnection:token:].cold.1
+ +[RPNWFramer writeControlOnFramer:type:error:token:]
+ +[RPNWFramer writeControlOnFramer:type:error:token:].cold.1
+ +[RPNWFramer writeErrorOnFramer:token:error:]
+ -[RPClient addOrUpdateIdentity:source:completion:]
+ -[RPEndpoint setTxtRecord:]
+ -[RPEndpoint txtRecord]
+ -[RPIdentity setSource:]
+ -[RPIdentity source]
+ GCC_except_table10
+ GCC_except_table22
+ GCC_except_table9
+ OBJC_IVAR_$_RPEndpoint._txtRecord
+ OBJC_IVAR_$_RPIdentity._source
+ _OBJC_CLASS_$_NSLock
+ _OBJC_CLASS_$__TtC7Rapport16RPPairingPINInfo
+ _OBJC_CLASS_$__TtC7Rapport31RPPairingBonjourResolveResponse
+ _OBJC_METACLASS_$__TtC7Rapport16RPPairingPINInfo
+ _OBJC_METACLASS_$__TtC7Rapport31RPPairingBonjourResolveResponse
+ __29-[RPClient _ensureXPCStarted]_block_invoke.69
+ __44-[RPConnection _configureForSessionPairing:]_block_invoke.724
+ __44-[RPConnection _configureForSessionPairing:]_block_invoke.730
+ __50-[RPClient addOrUpdateIdentity:source:completion:]_block_invoke.78
+ __52+[RPNWFramer writeControlOnFramer:type:error:token:]_block_invoke.cold.1
+ __52+[RPNWFramer writeControlOnFramer:type:error:token:]_block_invoke.cold.2
+ __65-[RPConnection _identityProofsVerifyHomeKitSignature:identifier:]_block_invoke.583
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke.33
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke.33.cold.1
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke.cold.1
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke.cold.2
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke.cold.3
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke.cold.4
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke.cold.5
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke_2.26
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke_2.26.cold.1
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke_2.26.cold.2
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke_2.36
+ __66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke_2.36.cold.1
+ __DATA__TtC7Rapport16RPPairingPINInfo
+ __DATA__TtC7Rapport31RPPairingBonjourResolveResponse
+ __INSTANCE_METHODS__TtC7Rapport16RPPairingPINInfo
+ __INSTANCE_METHODS__TtC7Rapport31RPPairingBonjourResolveResponse
+ __IVARS__TtC7Rapport12RPThreadSafe
+ __IVARS__TtC7Rapport16RPPairingPINInfo
+ __IVARS__TtC7Rapport31RPPairingBonjourResolveResponse
+ __METACLASS_DATA__TtC7Rapport16RPPairingPINInfo
+ __METACLASS_DATA__TtC7Rapport31RPPairingBonjourResolveResponse
+ __OBJC_$_PROTOCOL_REFS_OS_sec_identity
+ __OBJC_LABEL_PROTOCOL_$_OS_sec_identity
+ __OBJC_PROTOCOL_$_OS_sec_identity
+ __PROPERTIES__TtC7Rapport16RPPairingPINInfo
+ __PROPERTIES__TtC7Rapport31RPPairingBonjourResolveResponse
+ ___50-[RPClient addOrUpdateIdentity:source:completion:]_block_invoke
+ ___50-[RPClient addOrUpdateIdentity:source:completion:]_block_invoke_2
+ ___52+[RPNWFramer writeControlOnFramer:type:error:token:]_block_invoke
+ ___66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke
+ ___66+[RPNWFramer setupDaemonFramer:token:receiveHandler:closeHandler:]_block_invoke_2
+ ___block_descriptor_69_e8_32s40s_e5_v8?0l
+ ___block_descriptor_88_e8_32s40s48bs56bs64r72r80r_e32_Q16?0"NSObject<OS_nw_framer>"8l
+ ___copy_helper_block_e8_32s40s48b56b64r72r80r
+ ___destroy_helper_block_e8_32s40s48s56s64r72r80r
+ ___swift_async_entry_functlets
+ ___swift_async_ret_functlets
+ ___swift_destroy_boxed_opaque_existential_1Tm
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_memcpy112_8
+ ___swift_project_boxed_opaque_existential_1Tm
+ ___unnamed_22
+ __block_literal_global.204
+ __block_literal_global.39
+ __block_literal_global.42
+ __block_literal_global.45
+ __block_literal_global.48
+ __block_literal_global.56
+ __block_literal_global.64
+ __block_literal_global.68
+ __block_literal_global.71
+ __nwrapport_copy_protocol_definition_block_invoke.62
+ __nwrapport_copy_protocol_definition_block_invoke.62.cold.1
+ __nwrapport_copy_protocol_definition_block_invoke.65
+ __nwrapport_copy_protocol_definition_block_invoke.65.cold.1
+ __nwrapport_copy_protocol_definition_block_invoke.69
+ _associated conformance 7Rapport26RPPairingTemporaryIdentityV10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLOSHAASQ
+ _associated conformance 7Rapport26RPPairingTemporaryIdentityV10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLOs0E3KeyAAs23CustomStringConvertible
+ _associated conformance 7Rapport26RPPairingTemporaryIdentityV10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLOs0E3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 7Rapport31RPPairingBonjourResolveResponseC10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLOSHAASQ
+ _associated conformance 7Rapport31RPPairingBonjourResolveResponseC10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLOs0F3KeyAAs23CustomStringConvertible
+ _associated conformance 7Rapport31RPPairingBonjourResolveResponseC10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLOs0F3KeyAAs28CustomDebugStringConvertible
+ _flat unique So15OS_sec_identity_p
+ _objc_msgSend$addOrUpdateIdentity:source:completion:
+ _objc_msgSend$appendFormat:
+ _objc_msgSend$txtRecord
+ _objc_msgSend$writeControlOnFramer:type:error:token:
+ _swift_arrayDestroy
+ _swift_continuation_await
+ _swift_continuation_init
+ _swift_continuation_throwingResume
+ _swift_continuation_throwingResumeWithError
+ _swift_deallocPartialClassInstance
+ _swift_task_switch
+ _symbolic SSSg
+ _symbolic Say_____GIego_ 7Rapport23SPAKE2PlusConfigurationV
+ _symbolic SbIeyBy_
+ _symbolic SccySaySo10RPIdentityCG______pG s5ErrorP
+ _symbolic So6NSLockC
+ _symbolic _____ 10Foundation4UUIDV
+ _symbolic _____ 7Rapport12RPThreadSafeC
+ _symbolic _____ 7Rapport16RPPairingPINInfoC
+ _symbolic _____ 7Rapport26RPPairingTemporaryIdentityV
+ _symbolic _____ 7Rapport26RPPairingTemporaryIdentityV10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLO
+ _symbolic _____ 7Rapport31RPPairingBonjourResolveResponseC
+ _symbolic _____ 7Rapport31RPPairingBonjourResolveResponseC10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLO
+ _symbolic _____XMT 7Network12NWParametersC
+ _symbolic ______p s5ErrorP
+ _symbolic ______pSgIeyBy_ So15OS_sec_identityP
+ _symbolic _____y_____G s22KeyedDecodingContainerV 7Rapport26RPPairingTemporaryIdentityV10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 7Rapport31RPPairingBonjourResolveResponseC10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 7Rapport26RPPairingTemporaryIdentityV10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 7Rapport31RPPairingBonjourResolveResponseC10CodingKeys33_4096031F76CFA760152ED9A42AB523CELLO
- +[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]
- +[RPNWFramer startConnection:]
- +[RPNWFramer startConnection:].cold.1
- +[RPNWFramer writeControlOnFramer:type:error:]
- +[RPNWFramer writeErrorOnFramer:error:]
- +[RPNWFramer writeErrorOnFramer:error:].cold.1
- GCC_except_table12
- __29-[RPClient _ensureXPCStarted]_block_invoke.67
- __43-[RPClient addOrUpdateIdentity:completion:]_block_invoke.76
- __44-[RPConnection _configureForSessionPairing:]_block_invoke.720
- __44-[RPConnection _configureForSessionPairing:]_block_invoke.726
- __46+[RPNWFramer writeControlOnFramer:type:error:]_block_invoke.cold.1
- __46+[RPNWFramer writeControlOnFramer:type:error:]_block_invoke.cold.2
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke.27
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke.27.cold.1
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke.cold.1
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke.cold.2
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke.cold.3
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke.cold.4
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke.cold.5
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke_2.20
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke_2.20.cold.1
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke_2.20.cold.2
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke_2.30
- __60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke_2.30.cold.1
- __65-[RPConnection _identityProofsVerifyHomeKitSignature:identifier:]_block_invoke.579
- ___43-[RPClient addOrUpdateIdentity:completion:]_block_invoke
- ___43-[RPClient addOrUpdateIdentity:completion:]_block_invoke_2
- ___46+[RPNWFramer writeControlOnFramer:type:error:]_block_invoke
- ___60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke
- ___60+[RPNWFramer setupDaemonFramer:receiveHandler:closeHandler:]_block_invoke_2
- ___block_descriptor_61_e8_32s_e5_v8?0l
- ___block_descriptor_80_e8_32s40bs48bs56r64r72r_e32_Q16?0"NSObject<OS_nw_framer>"8l
- ___copy_helper_block_e8_32s40b48b56r64r72r
- ___destroy_helper_block_e8_32s40s48s56r64r72r
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.199
- __block_literal_global.33
- __block_literal_global.41
- __block_literal_global.44
- __block_literal_global.47
- __block_literal_global.50
- __block_literal_global.62
- __block_literal_global.65
- __nwrapport_copy_protocol_definition_block_invoke.56
- __nwrapport_copy_protocol_definition_block_invoke.56.cold.1
- __nwrapport_copy_protocol_definition_block_invoke.59
- __nwrapport_copy_protocol_definition_block_invoke.59.cold.1
- __nwrapport_copy_protocol_definition_block_invoke.63
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_Rapport
- _objc_msgSend$addOrUpdateIdentity:completion:
- _objc_msgSend$writeControlOnFramer:type:error:

```
