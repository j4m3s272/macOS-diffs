## alwaysonexclavesd

> `/usr/libexec/alwaysonexclavesd`

```diff

-22.0.2.0.0
-  __TEXT.__text: 0x35d8
-  __TEXT.__auth_stubs: 0x690
-  __TEXT.__objc_methlist: 0x104
-  __TEXT.__const: 0x166
-  __TEXT.__cstring: 0x2bb
+40.100.10.0.0
+  __TEXT.__text: 0x70
+  __TEXT.__auth_stubs: 0x50
+  __TEXT.__const: 0x52
+  __TEXT.__cstring: 0x3b
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__constg_swiftt: 0x128
-  __TEXT.__swift5_typeref: 0x82
-  __TEXT.__swift5_reflstr: 0x46
-  __TEXT.__swift5_fieldmd: 0x78
-  __TEXT.__oslogstring: 0x2a2
-  __TEXT.__swift5_types: 0xc
-  __TEXT.__objc_classname: 0x17
-  __TEXT.__objc_methname: 0x13f
-  __TEXT.__objc_methtype: 0xad
-  __TEXT.__swift5_capture: 0x14
-  __TEXT.__swift5_proto: 0x4
-  __TEXT.__unwind_info: 0x128
-  __TEXT.__eh_frame: 0x80
-  __DATA_CONST.__auth_got: 0x348
-  __DATA_CONST.__got: 0x90
-  __DATA_CONST.__auth_ptr: 0x60
-  __DATA_CONST.__const: 0x168
-  __DATA_CONST.__objc_classlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x20
+  __TEXT.__unwind_info: 0x58
+  __DATA_CONST.__auth_got: 0x28
+  __DATA_CONST.__const: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x10
-  __DATA.__objc_const: 0x220
-  __DATA.__objc_selrefs: 0xa0
-  __DATA.__objc_data: 0xa0
-  __DATA.__data: 0x300
-  __DATA.__common: 0x28
-  __DATA.__bss: 0x80
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
-  - /System/Library/PrivateFrameworks/AlwaysOnExclavesServices.framework/Versions/A/AlwaysOnExclavesServices
-  - /System/Library/PrivateFrameworks/Tightbeam.framework/Versions/A/Tightbeam
+  - /System/Library/PrivateFrameworks/AlwaysOnExclavesDaemon.framework/Versions/A/AlwaysOnExclavesDaemon
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftCore.dylib

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 9E8C716A-421B-30F3-A5F4-9D0EA17A4A22
-  Functions: 64
-  Symbols:   156
+  UUID: 024827C5-E6AB-39C2-B6EB-86E5999C16F2
+  Functions: 1
+  Symbols:   16
   CStrings:  0
 
Symbols:
+ _$s22AlwaysOnExclavesDaemon0D0C5label12mach_serviceACSS_SStcfc
+ _$s22AlwaysOnExclavesDaemon0D0C5startyyFTj
+ _$s22AlwaysOnExclavesDaemon0D0CMa
- _$s24AlwaysOnExclavesServices5ErrorO14missingServiceyA2CmFWC
- _$s24AlwaysOnExclavesServices5ErrorO7unknownyA2CmFWC
- _$s24AlwaysOnExclavesServices5ErrorO8rawValues5Int64Vvg
- _$s24AlwaysOnExclavesServices5ErrorOMa
- _$s2os6LoggerV9logObjectSo03OS_a1_C0Cvg
- _$s2os6LoggerV9subsystem8categoryACSS_SStcfC
- _$s2os6LoggerVMa
- _$s2os6LoggerVMn
- _$s3XPC0A11_TYPE_ERRORs13OpaquePointerVvg
- _$s3XPC0A16_TYPE_DICTIONARYs13OpaquePointerVvg
- _$s8Dispatch0A3QoSV11unspecifiedACvgZ
- _$s8Dispatch0A3QoSVMa
- _$s9Tightbeam0A7DecoderVMa
- _$s9Tightbeam0A8EndpointO11machReceiveyACs6UInt32V_tcACmFWC
- _$s9Tightbeam0A8EndpointO6darwinyACSi_tcACmFWC
- _$s9Tightbeam0A8EndpointOMa
- _$s9Tightbeam18ForwardingProtocolMp
- _$s9Tightbeam18ForwardingProtocolP6decodeySbAA0B10ConnectionC_AA0A7DecoderVntFTq
- _$s9Tightbeam20ForwardingConnectionC16service_endpoint07client_E0AcA0A8EndpointO_AGtcfc
- _$s9Tightbeam20ForwardingConnectionC5beginyyFTj
- _$s9Tightbeam20ForwardingConnectionC7forwardAA0B8Protocol_pSgvsTj
- _$s9Tightbeam20ForwardingConnectionCMa
- _$s9Tightbeam20ForwardingConnectionCMn
- _$sBOWV
- _$sBoWV
- _$sSS11utf8CStrings15ContiguousArrayVys4Int8VGvg
- _$sSS18_fromUTF8RepairingySS6result_Sb11repairsMadetSRys5UInt8VGFZ
- _$sSS7cStringSSSPys4Int8VG_tcfC
- _$sSS8UTF8ViewV13_foreignCountSiyF
- _$sSa034_makeUniqueAndReserveCapacityIfNotB0yyFyXl_Ts5
- _$sSa16_createNewBuffer14bufferIsUnique15minimumCapacity13growForAppendySb_SiSbtFyXl_Ts5
- _$sSa28_allocateBufferUninitialized15minimumCapacitys06_ArrayB0VyxGSi_tFZ
- _$sSa37_appendElementAssumeUniqueAndCapacity_03newB0ySi_xntFyXl_Ts5
- _$sSayxGSTsMc
- _$sSo13os_log_type_ta0A0E4infoABvgZ
- _$sSo13os_log_type_ta0A0E5errorABvgZ
- _$sSo13os_log_type_ta0A0E7defaultABvgZ
- _$sSo17OS_dispatch_queueC8DispatchE10AttributesVMa
- _$sSo17OS_dispatch_queueC8DispatchE10AttributesVMn
- _$sSo17OS_dispatch_queueC8DispatchE10AttributesVs10SetAlgebraACMc
- _$sSo17OS_dispatch_queueC8DispatchE20AutoreleaseFrequencyO7inherityA2EmFWC
- _$sSo17OS_dispatch_queueC8DispatchE20AutoreleaseFrequencyOMa
- _$sSo17OS_dispatch_queueC8DispatchE5label3qos10attributes20autoreleaseFrequency6targetABSS_AC0D3QoSVAbCE10AttributesVAbCE011AutoreleaseI0OABSgtcfC
- _$ss10SetAlgebraPyxqd__ncSTRd__7ElementQyd__ACRtzlufCTj
- _$ss11_StringGutsV16_foreignCopyUTF84intoSiSgSrys5UInt8VG_tF
- _$ss11_StringGutsVN
- _$ss12_ArrayBufferV19_getElementSlowPathyyXlSiFyXl_Ts5
- _$ss12_ArrayBufferV20_consumeAndCreateNew14bufferIsUnique15minimumCapacity13growForAppendAByxGSb_SiSbtFyXl_Ts5
- _$ss13_StringObjectV10sharedUTF8SRys5UInt8VGvg
- _$ss17_assertionFailure__4file4line5flagss5NeverOs12StaticStringV_SSAHSus6UInt32VtF
- _$ss18_CocoaArrayWrapperV8endIndexSivg
- _$ss18_DictionaryStorageC4copy8originalAByxq_Gs05__RawaB0C_tFZ
- _$ss18_DictionaryStorageC6resize8original8capacity4moveAByxq_Gs05__RawaB0C_SiSbtFZ
- _$ss18_DictionaryStorageC8allocate8capacityAByxq_GSi_tFZ
- _$ss18_DictionaryStorageCMn
- _$ss20__StaticArrayStorageCN
- _$ss23_ContiguousArrayStorageCMn
- _$ss4Int8VN
- _$ss53KEY_TYPE_OF_DICTIONARY_VIOLATES_HASHABLE_REQUIREMENTSys5NeverOypXpF
- _$ss5UInt8VMn
- _$ss6HasherV5_hash4seed_S2i_s6UInt64VtFZ
- _$ss6UInt32VMn
- _$ss6UInt64VMn
- _$ss6UInt64VN
- _OBJC_CLASS_$_OS_dispatch_queue
- _OBJC_CLASS_$__TtCs12_SwiftObject
- _OBJC_METACLASS_$__TtCs12_SwiftObject
- __Block_copy
- __Block_release
- __NSConcreteStackBlock
- ___chkstk_darwin
- ___stack_chk_fail
- ___stack_chk_guard
- __objc_empty_cache
- __os_log_impl
- __swiftEmptyArrayStorage
- __swiftEmptyDictionarySingleton
- __swiftImmortalRefCount
- _arc4random
- _bzero
- _exclaves_aoe_message_loop
- _exclaves_aoe_setup
- _exclaves_aoe_work_loop
- _exclaves_launch_conclave
- _exclaves_lookup_service
- _exit
- _mach_port_construct
- _mach_task_self_
- _malloc_size
- _memcpy
- _memmove
- _objc_opt_self
- _objc_release
- _os_log_type_enabled
- _pthread_attr_init
- _pthread_attr_set_qos_class_np
- _pthread_attr_setstacksize
- _pthread_create
- _pthread_setname_np
- _swift_arrayDestroy
- _swift_beginAccess
- _swift_bridgeObjectRelease
- _swift_bridgeObjectRetain
- _swift_cvw_assignWithCopy
- _swift_cvw_assignWithTake
- _swift_cvw_destroy
- _swift_cvw_initWithCopy
- _swift_cvw_initializeBufferWithCopyOfBuffer
- _swift_deallocClassInstance
- _swift_deallocObject
- _swift_deletedMethodError
- _swift_endAccess
- _swift_getObjCClassMetadata
- _swift_getObjectType
- _swift_getSingletonMetadata
- _swift_getTypeByMangledNameInContext2
- _swift_getTypeByMangledNameInContextInMetadataState2
- _swift_getWitnessTable
- _swift_isUniquelyReferenced_nonNull_bridgeObject
- _swift_isUniquelyReferenced_nonNull_native
- _swift_once
- _swift_release
- _swift_retain
- _swift_slowAlloc
- _swift_slowDealloc
- _swift_unknownObjectRelease
- _swift_unknownObjectRetain
- _swift_updateClassMetadata2
- _sysctlbyname
- _xpc_bool_get_value
- _xpc_connection_activate
- _xpc_connection_cancel
- _xpc_connection_copy_entitlement_value
- _xpc_connection_create_mach_service
- _xpc_connection_send_message
- _xpc_connection_set_event_handler
- _xpc_connection_set_target_queue
- _xpc_dictionary_create_reply
- _xpc_dictionary_get_string
- _xpc_dictionary_set_int64
- _xpc_dictionary_set_mach_send
- _xpc_equal
- _xpc_get_type

```
