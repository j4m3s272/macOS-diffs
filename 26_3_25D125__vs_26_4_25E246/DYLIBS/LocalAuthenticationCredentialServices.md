## LocalAuthenticationCredentialServices

> `/System/Library/PrivateFrameworks/LocalAuthenticationCredentialServices.framework/Versions/A/LocalAuthenticationCredentialServices`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0x26ac
-  __TEXT.__auth_stubs: 0x180
-  __TEXT.__objc_methlist: 0x428
-  __TEXT.__const: 0xa0
-  __TEXT.__cstring: 0x173
-  __TEXT.__gcc_except_tab: 0x60
-  __TEXT.__oslogstring: 0x97
+2005.100.186.0.0
+  __TEXT.__text: 0x18ce0
+  __TEXT.__auth_stubs: 0x5a0
+  __TEXT.__objc_methlist: 0x69c
+  __TEXT.__const: 0x2a1
+  __TEXT.__gcc_except_tab: 0x7c
+  __TEXT.__cstring: 0x22a9
+  __TEXT.__oslogstring: 0x3ff
   __TEXT.__dlopen_cstrs: 0x5d
-  __TEXT.__unwind_info: 0x178
-  __TEXT.__objc_classname: 0xa9
-  __TEXT.__objc_methname: 0x43e
-  __TEXT.__objc_methtype: 0x144
-  __TEXT.__objc_stubs: 0x3e0
-  __DATA_CONST.__got: 0x50
-  __DATA_CONST.__const: 0x68
-  __DATA_CONST.__objc_classlist: 0x40
-  __DATA_CONST.__objc_protolist: 0x10
+  __TEXT.__swift5_typeref: 0x52
+  __TEXT.__constg_swiftt: 0xd8
+  __TEXT.__swift5_reflstr: 0x10
+  __TEXT.__swift5_fieldmd: 0x48
+  __TEXT.__swift5_types: 0xc
+  __TEXT.__unwind_info: 0x610
+  __TEXT.__eh_frame: 0x4a0
+  __TEXT.__objc_classname: 0x1b3
+  __TEXT.__objc_methname: 0x827
+  __TEXT.__objc_methtype: 0x38c
+  __TEXT.__objc_stubs: 0x520
+  __DATA_CONST.__got: 0xa0
+  __DATA_CONST.__const: 0xa8
+  __DATA_CONST.__objc_classlist: 0x58
+  __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x140
-  __DATA_CONST.__objc_superrefs: 0x38
-  __AUTH_CONST.__auth_got: 0xd0
-  __AUTH_CONST.__const: 0x160
-  __AUTH_CONST.__cfstring: 0x20
-  __AUTH_CONST.__objc_const: 0xb78
-  __DATA.__objc_ivar: 0x28
-  __DATA.__data: 0xc0
-  __DATA.__bss: 0x30
-  __DATA_DIRTY.__objc_data: 0x280
+  __DATA_CONST.__objc_selrefs: 0x228
+  __DATA_CONST.__objc_protorefs: 0x20
+  __DATA_CONST.__objc_superrefs: 0x10
+  __AUTH_CONST.__auth_got: 0x2e0
+  __AUTH_CONST.__auth_ptr: 0x50
+  __AUTH_CONST.__const: 0x210
+  __AUTH_CONST.__cfstring: 0x140
+  __AUTH_CONST.__objc_const: 0x1700
+  __AUTH.__objc_data: 0x240
+  __DATA.__objc_ivar: 0x10
+  __DATA.__data: 0x222
+  __DATA.__bss: 0x98
+  __DATA_DIRTY.__objc_data: 0x308
+  __DATA_DIRTY.__data: 0x150
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E7E40AD3-908A-3779-B12A-5413C11D16B6
-  Functions: 102
-  Symbols:   319
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: 345D99D9-7304-3D72-A7F7-8351CDFAC29E
+  Functions: 681
+  Symbols:   864
   CStrings:  0
 
Symbols:
+ -[LACSUnmanagedContext .cxx_destruct]
+ -[LACSUnmanagedContext _decryptData:seed:externalizedContext:error:]
+ -[LACSUnmanagedContext _encryptData:seed:externalizedContext:error:]
+ -[LACSUnmanagedContext _encryptionSeedForContext:error:]
+ -[LACSUnmanagedContext _withContext:error:]
+ -[LACSUnmanagedContext _withContext:error:].cold.1
+ -[LACSUnmanagedContext contextRef]
+ -[LACSUnmanagedContext dealloc]
+ -[LACSUnmanagedContext externalize]
+ -[LACSUnmanagedContext fetchCredentialData:]
+ -[LACSUnmanagedContext init:]
+ -[LACSUnmanagedContext init:].cold.1
+ -[LACSUnmanagedContext initWithACMContextRef:ownsContextRef:]
+ -[LACSUnmanagedContext initWithContextRef:error:]
+ -[LACSUnmanagedContext initWithContextRef:error:].cold.1
+ -[LACSUnmanagedContext storeCredentialData:securely:error:]
+ ACMContextGetExternalForm.cold.1
+ GCC_except_table10
+ GCC_except_table11
+ GCC_except_table20
+ GCC_except_table4
+ LACSLogPassword.__logObj
+ LACSLogPassword.cold.1
+ LACSLogPassword.onceToken
+ LibCall_ACMKernelControl.cold.1
+ OBJC_IVAR_$_LACSUnmanagedContext._contextRef
+ OBJC_IVAR_$_LACSUnmanagedContext._externalizedContextRef
+ OBJC_IVAR_$_LACSUnmanagedContext._ownsContextRef
+ Util_hexDumpToStrHelper.cold.1
+ Util_hexDumpToStrHelper.cold.2
+ _ACMContextAddCredential
+ _ACMContextAddCredentialWithScope
+ _ACMContextContainsCredentialType
+ _ACMContextContainsCredentialTypeEx
+ _ACMContextContainsPassphraseCredentialWithPurpose
+ _ACMContextCopyData
+ _ACMContextCreate
+ _ACMContextCreateWithExternalForm
+ _ACMContextCreateWithFlags
+ _ACMContextCredentialGetProperty
+ _ACMContextCredentialGetPropertyEx
+ _ACMContextDelete
+ _ACMContextGetData
+ _ACMContextGetDataEx
+ _ACMContextGetDataProperty
+ _ACMContextGetExternalForm
+ _ACMContextGetInfo
+ _ACMContextGetTrackingNumber
+ _ACMContextRemoveCredentialsByType
+ _ACMContextRemoveCredentialsByTypeAndScope
+ _ACMContextRemoveCredentialsByValue
+ _ACMContextRemoveCredentialsByValueAndScope
+ _ACMContextRemovePassphraseCredentialsByPurposeAndScope
+ _ACMContextReplacePassphraseCredentialsWithScope
+ _ACMContextSetData
+ _ACMContextSetDataEx
+ _ACMContextVerifyAclConstraint
+ _ACMContextVerifyAclConstraintForOperation
+ _ACMContextVerifyPolicy
+ _ACMContextVerifyPolicyEx
+ _ACMContextVerifyPolicyWithPreflight
+ _ACMCredentialCreate
+ _ACMCredentialDelete
+ _ACMCredentialGetProperty
+ _ACMCredentialGetPropertyData
+ _ACMCredentialGetType
+ _ACMCredentialSetProperty
+ _ACMDecryptData
+ _ACMDecryptDataEx
+ _ACMEncryptData
+ _ACMEncryptDataEx
+ _ACMGetAclAuthMethod
+ _ACMGetEnvironmentVariable
+ _ACMGlobalContextAddCredential
+ _ACMGlobalContextCredentialGetProperty
+ _ACMGlobalContextRemoveCredentialsByType
+ _ACMGlobalContextVerifyPolicy
+ _ACMKernelControl
+ _ACMParseAclAndCopyConstraintCharacteristics
+ _ACMPing
+ _ACMRequirementGetPriority
+ _ACMRequirementGetProperties
+ _ACMRequirementGetProperty
+ _ACMRequirementGetPropertyData
+ _ACMRequirementGetState
+ _ACMRequirementGetSubrequirements
+ _ACMRequirementGetType
+ _ACMSEPControl
+ _ACMSEPControlEx
+ _ACMSetEnvironmentVariable
+ _ACMSetEnvironmentVariableWithAccessPolicy
+ _CompareCredentials
+ _CopyCredential
+ _DeallocCredentialList
+ _DeserializeAddCredential
+ _DeserializeAddCredentialType
+ _DeserializeCredential
+ _DeserializeCredentialList
+ _DeserializeGetContextProperty
+ _DeserializeProcessAcl
+ _DeserializeRemoveCredential
+ _DeserializeReplacePassphraseCredential
+ _DeserializeRequirement
+ _DeserializeVerifyAclConstraint
+ _DeserializeVerifyPolicy
+ _GetSerializedAddCredentialSize
+ _GetSerializedCredentialSize
+ _GetSerializedGetContextPropertySize
+ _GetSerializedProcessAclSize
+ _GetSerializedRemoveCredentialSize
+ _GetSerializedReplacePassphraseCredentialSize
+ _GetSerializedRequirementSize
+ _GetSerializedVerifyAclConstraintSize
+ _GetSerializedVerifyPolicySize
+ _IOConnectCallScalarMethod
+ _IOConnectCallStructMethod
+ _IOObjectRelease
+ _IOServiceGetMatchingService
+ _IOServiceMatching
+ _IOServiceOpen
+ _LACSLogPassword
+ _LibCall_ACMContexAddCredentialWithScope
+ _LibCall_ACMContexRemoveCredentialsByTypeAndScope
+ _LibCall_ACMContextContainsCredentialTypeEx
+ _LibCall_ACMContextCopyData
+ _LibCall_ACMContextCreate
+ _LibCall_ACMContextCreateWithExternalForm
+ _LibCall_ACMContextCredentialGetProperty
+ _LibCall_ACMContextDelete
+ _LibCall_ACMContextGetData
+ _LibCall_ACMContextGetInfo
+ _LibCall_ACMContextLoadFromImage
+ _LibCall_ACMContextRemoveCredentialsByValueAndScope
+ _LibCall_ACMContextSetData
+ _LibCall_ACMContextUnloadToImage
+ _LibCall_ACMContextUnloadToImage_Block
+ _LibCall_ACMContextVerifyAclConstraint
+ _LibCall_ACMContextVerifyAclConstraintForOperation
+ _LibCall_ACMContextVerifyPolicyAndCopyRequirementEx
+ _LibCall_ACMContextVerifyPolicyEx
+ _LibCall_ACMContextVerifyPolicyEx_Block
+ _LibCall_ACMContextVerifyPolicyWithPreflight_Block
+ _LibCall_ACMContextVerifyPolicy_Block
+ _LibCall_ACMCredentialCreate
+ _LibCall_ACMCredentialDelete
+ _LibCall_ACMCredentialGetPropertyData
+ _LibCall_ACMCredentialGetType
+ _LibCall_ACMCredentialSetProperty
+ _LibCall_ACMGetAclAuthMethod_Block
+ _LibCall_ACMGetEnvironmentVariable
+ _LibCall_ACMGetEnvironmentVariable_Block
+ _LibCall_ACMGlobalContextCredentialGetProperty
+ _LibCall_ACMGlobalContextCredentialGetProperty_Block
+ _LibCall_ACMGlobalContextVerifyPolicyEx
+ _LibCall_ACMGlobalContextVerifyPolicy_Block
+ _LibCall_ACMKernDoubleClickNotify
+ _LibCall_ACMKernelControl
+ _LibCall_ACMKernelControl_Block
+ _LibCall_ACMPing
+ _LibCall_ACMPublishTrustedAccessories
+ _LibCall_ACMRequirementDelete
+ _LibCall_ACMRequirementGetPriority
+ _LibCall_ACMRequirementGetPropertyData
+ _LibCall_ACMRequirementGetState
+ _LibCall_ACMRequirementGetType
+ _LibCall_ACMSEPControl
+ _LibCall_ACMSEPControl_Block
+ _LibCall_ACMSecContextCopyCredentialsArrayEx
+ _LibCall_ACMSecContextGetUnlockSecret
+ _LibCall_ACMSecContextProcessAcl
+ _LibCall_ACMSecContextProcessAclAndCopyAuthMethod
+ _LibCall_ACMSecContextVerifyAclConstraintAndCopyRequirement
+ _LibCall_ACMSecContextVerifyPolicyAndCopyRequirementEx
+ _LibCall_ACMSecCredentialProviderEnrollmentStateChangedForUser
+ _LibCall_ACMSecCredentialsArrayDelete
+ _LibCall_ACMSecSetBiometryAvailability
+ _LibCall_ACMSecSetBuiltinBiometry
+ _LibCall_ACMSetEnvironmentVariable
+ _LibCall_ACMTRMLoadState
+ _LibCall_ACMTRMLoadState_Block
+ _LibCall_ACMTRMSaveState
+ _LibCall_BuildCommand
+ _LibSer_ACMDeserializeEnvironmentVariableType
+ _LibSer_ACMDeserializeSEPControlCode
+ _LibSer_ContextCredentialGetPropertyEx_Deserialize
+ _LibSer_ContextCredentialGetPropertyEx_GetSize
+ _LibSer_ContextCredentialGetPropertyEx_Serialize
+ _LibSer_ContextCredentialGetProperty_Deserialize
+ _LibSer_ContextCredentialGetProperty_GetSize
+ _LibSer_ContextCredentialGetProperty_Serialize
+ _LibSer_DeleteContext_Deserialize
+ _LibSer_DeleteContext_GetSize
+ _LibSer_DeleteContext_Serialize
+ _LibSer_GetAclAuthMethod_Deserialize
+ _LibSer_GetAclAuthMethod_GetSize
+ _LibSer_GetAclAuthMethod_Serialize
+ _LibSer_GetSerializedContainsCredential_GetSize
+ _LibSer_GetSerializedContainsCredential_Serialize
+ _LibSer_GetUnlockSecretResponse_Deserialize
+ _LibSer_GetUnlockSecretResponse_GetSize
+ _LibSer_GetUnlockSecretResponse_Serialize
+ _LibSer_GetUnlockSecret_Deserialize
+ _LibSer_GetUnlockSecret_GetSize
+ _LibSer_GetUnlockSecret_Serialize
+ _LibSer_GlobalContextCredentialGetProperty_Deserialize
+ _LibSer_GlobalContextCredentialGetProperty_GetSize
+ _LibSer_GlobalContextCredentialGetProperty_Serialize
+ _LibSer_RemoveCredentialByType_Deserialize
+ _LibSer_RemoveCredentialByType_GetSize
+ _LibSer_RemoveCredentialByType_Serialize
+ _LibSer_SEPControlResponse_Deserialize
+ _LibSer_SEPControlResponse_GetSize
+ _LibSer_SEPControlResponse_Serialize
+ _LibSer_SEPControl_Deserialize
+ _LibSer_SEPControl_GetSize
+ _LibSer_SEPControl_Serialize
+ _LibSer_StorageAnyCmd_DeserializeCommonFields
+ _LibSer_StorageGetData_Deserialize
+ _LibSer_StorageGetData_GetSize
+ _LibSer_StorageGetData_Serialize
+ _LibSer_StorageSetData_Deserialize
+ _LibSer_StorageSetData_GetSize
+ _LibSer_StorageSetData_Serialize
+ _OBJC_CLASS_$_LACSUnmanagedContext
+ _OBJC_CLASS_$_LACSUnmanagedExtractablePassword
+ _OBJC_CLASS_$_LACSUnmanagedSecurePassword
+ _OBJC_CLASS_$_NSMutableData
+ _OBJC_CLASS_$_NSString
+ _OBJC_CLASS_$__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ _OBJC_CLASS_$__TtC37LocalAuthenticationCredentialServices21LACSUnmanagedPassword
+ _OBJC_METACLASS_$_LACSUnmanagedContext
+ _OBJC_METACLASS_$_LACSUnmanagedExtractablePassword
+ _OBJC_METACLASS_$_LACSUnmanagedSecurePassword
+ _OBJC_METACLASS_$__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ _OBJC_METACLASS_$__TtC37LocalAuthenticationCredentialServices21LACSUnmanagedPassword
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_30
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _OUTLINED_FUNCTION_36
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_40
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_42
+ _OUTLINED_FUNCTION_43
+ _OUTLINED_FUNCTION_44
+ _OUTLINED_FUNCTION_45
+ _OUTLINED_FUNCTION_46
+ _OUTLINED_FUNCTION_47
+ _OUTLINED_FUNCTION_48
+ _OUTLINED_FUNCTION_49
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_50
+ _OUTLINED_FUNCTION_51
+ _OUTLINED_FUNCTION_52
+ _OUTLINED_FUNCTION_53
+ _OUTLINED_FUNCTION_54
+ _OUTLINED_FUNCTION_55
+ _OUTLINED_FUNCTION_56
+ _OUTLINED_FUNCTION_57
+ _OUTLINED_FUNCTION_58
+ _OUTLINED_FUNCTION_59
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_60
+ _OUTLINED_FUNCTION_61
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_63
+ _OUTLINED_FUNCTION_64
+ _OUTLINED_FUNCTION_65
+ _OUTLINED_FUNCTION_66
+ _OUTLINED_FUNCTION_67
+ _OUTLINED_FUNCTION_68
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ _PROTOCOLS_LACSExtractableCredential.2
+ _PROTOCOLS_LACSExtractablePassword.2
+ _PROTOCOLS_LACSSecureCredential.2
+ _PROTOCOLS_LACSSecurePassword.2
+ _PROTOCOLS__TtC37LocalAuthenticationCredentialServices12LACSPassword.2
+ _SerializeAddCredential
+ _SerializeCredential
+ _SerializeCredentialList
+ _SerializeGetContextProperty
+ _SerializeProcessAcl
+ _SerializeRemoveCredential
+ _SerializeReplacePassphraseCredential
+ _SerializeRequirement
+ _SerializeVerifyAclConstraint
+ _SerializeVerifyPolicy
+ _Util_AllocCredential
+ _Util_AllocRequirement
+ _Util_CreateRequirement
+ _Util_DeallocCredential
+ _Util_DeallocRequirement
+ _Util_GetBitCount
+ _Util_KeybagLockStateToEnvVar
+ _Util_ReadFromBuffer
+ _Util_SafeDeallocParameters
+ _Util_WriteToBuffer
+ _Util_hexDumpToStrHelper
+ _Util_isNonNullEqualMemory
+ _Util_isNullOrZeroMemory
+ __CLASS_METHODS_LACSExtractableCredential
+ __CLASS_METHODS_LACSExtractablePassword
+ __CLASS_METHODS_LACSSecureCredential
+ __CLASS_METHODS_LACSSecurePassword
+ __CLASS_METHODS__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ __CLASS_PROPERTIES_LACSExtractableCredential
+ __CLASS_PROPERTIES_LACSExtractablePassword
+ __CLASS_PROPERTIES_LACSSecureCredential
+ __CLASS_PROPERTIES_LACSSecurePassword
+ __CLASS_PROPERTIES__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ __DATA_LACSExtractableCredential
+ __DATA_LACSExtractablePassword
+ __DATA_LACSSecureCredential
+ __DATA_LACSSecurePassword
+ __DATA_LACSUnmanagedExtractablePassword
+ __DATA_LACSUnmanagedSecurePassword
+ __DATA__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ __DATA__TtC37LocalAuthenticationCredentialServices21LACSUnmanagedPassword
+ __INSTANCE_METHODS_LACSExtractableCredential
+ __INSTANCE_METHODS_LACSExtractablePassword
+ __INSTANCE_METHODS_LACSSecureCredential
+ __INSTANCE_METHODS_LACSSecurePassword
+ __INSTANCE_METHODS_LACSUnmanagedExtractablePassword
+ __INSTANCE_METHODS_LACSUnmanagedSecurePassword
+ __INSTANCE_METHODS__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ __INSTANCE_METHODS__TtC37LocalAuthenticationCredentialServices21LACSUnmanagedPassword
+ __IVARS_LACSExtractableCredential
+ __IVARS_LACSExtractablePassword
+ __IVARS_LACSSecureCredential
+ __IVARS_LACSSecurePassword
+ __IVARS_LACSUnmanagedExtractablePassword
+ __IVARS_LACSUnmanagedSecurePassword
+ __IVARS__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ __IVARS__TtC37LocalAuthenticationCredentialServices21LACSUnmanagedPassword
+ __METACLASS_DATA_LACSExtractableCredential
+ __METACLASS_DATA_LACSExtractablePassword
+ __METACLASS_DATA_LACSSecureCredential
+ __METACLASS_DATA_LACSSecurePassword
+ __METACLASS_DATA_LACSUnmanagedExtractablePassword
+ __METACLASS_DATA_LACSUnmanagedSecurePassword
+ __METACLASS_DATA__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ __METACLASS_DATA__TtC37LocalAuthenticationCredentialServices21LACSUnmanagedPassword
+ __MergedGlobals
+ __OBJC_$_INSTANCE_METHODS_LACSUnmanagedContext
+ __OBJC_$_INSTANCE_VARIABLES_LACSUnmanagedContext
+ __OBJC_$_PROP_LIST_LACSUnmanagedContext
+ __OBJC_$_PROP_LIST_NSObject
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACSContext
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSObject
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_NSObject
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACSContext
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSObject
+ __OBJC_$_PROTOCOL_REFS_LACSContext
+ __OBJC_CLASS_PROTOCOLS_$_LACSContext
+ __OBJC_CLASS_PROTOCOLS_$_LACSUnmanagedContext
+ __OBJC_CLASS_RO_$_LACSUnmanagedContext
+ __OBJC_LABEL_PROTOCOL_$_LACSContext
+ __OBJC_LABEL_PROTOCOL_$_NSObject
+ __OBJC_METACLASS_RO_$_LACSUnmanagedContext
+ __OBJC_PROTOCOL_$_LACSContext
+ __OBJC_PROTOCOL_$_NSObject
+ __PROPERTIES_LACSExtractableCredential
+ __PROPERTIES_LACSExtractablePassword
+ __PROPERTIES_LACSSecureCredential
+ __PROPERTIES_LACSSecurePassword
+ __PROPERTIES_LACSUnmanagedExtractablePassword
+ __PROPERTIES_LACSUnmanagedSecurePassword
+ __PROPERTIES__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ __PROPERTIES__TtC37LocalAuthenticationCredentialServices21LACSUnmanagedPassword
+ __PROTOCOLS_LACSExtractableCredential
+ __PROTOCOLS_LACSExtractablePassword
+ __PROTOCOLS_LACSSecureCredential
+ __PROTOCOLS_LACSSecurePassword
+ __PROTOCOLS__TtC37LocalAuthenticationCredentialServices12LACSPassword
+ ___34-[LACSUnmanagedContext contextRef]_block_invoke
+ ___44-[LACSUnmanagedContext fetchCredentialData:]_block_invoke
+ ___44-[LACSUnmanagedContext fetchCredentialData:]_block_invoke_2
+ ___56-[LACSUnmanagedContext _encryptionSeedForContext:error:]_block_invoke
+ ___59-[LACSUnmanagedContext storeCredentialData:securely:error:]_block_invoke
+ ___LACSLogPassword_block_invoke
+ ___assert_rtn
+ ___block_descriptor_40_e8_32r_e13_v24?0r^v8Q16l
+ ___block_descriptor_48_e8_32s40r_e26_B24?0^{__ACMHandle=}8^16l
+ ___block_descriptor_49_e8_32s40s_e26_B24?0^{__ACMHandle=}8^16l
+ ___chkstk_darwin
+ ___copy_helper_block_e8_32s40r
+ ___copy_helper_block_e8_32s40s
+ ___destroy_helper_block_e8_32s40r
+ ___destroy_helper_block_e8_32s40s
+ ___memcpy_chk
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_memcpy0_1
+ ___swift_noop_void_return
+ ___swift_reflection_version
+ __block_literal_global.7
+ __currentVersion
+ __logLevel
+ __os_log_default
+ __os_log_impl
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_LocalAuthenticationCredentialServices
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_LocalAuthenticationCredentialServices
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_LocalAuthenticationCredentialServices
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_LocalAuthenticationCredentialServices
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_LocalAuthenticationCredentialServices
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_LocalAuthenticationCredentialServices
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_LocalAuthenticationCredentialServices
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_LocalAuthenticationCredentialServices
+ __swift_stdlib_bridgeErrorToNSError
+ __swift_stdlib_reportUnimplementedInitializer
+ _aclRequiresPasscodeInternal
+ _acm_explicit_bzero
+ _acm_get_mem
+ _acm_mem_alloc
+ _acm_mem_alloc_data
+ _acm_mem_alloc_info
+ _acm_mem_free
+ _acm_mem_free_data
+ _acm_mem_free_info
+ _allocatedMem.0
+ _allocatedMem.2
+ _allocatedMem.3
+ _bzero
+ _calloc
+ _cc_clear
+ _cc_cmp_safe
+ _ccaes_gcm_decrypt_mode
+ _ccaes_gcm_encrypt_mode
+ _ccgcm_context_size
+ _ccgcm_finalize
+ _ccgcm_init
+ _ccgcm_set_iv
+ _ccgcm_update
+ _cchkdf
+ _ccrng
+ _ccsha256_di
+ _checkCCError
+ _checkParameter
+ _crypto_decryptText
+ _crypto_decryptText_version1
+ _crypto_decryptText_version2
+ _crypto_deriveKeyAndDecryptData
+ _crypto_deriveKeyAndEncryptData
+ _crypto_encryptText
+ _crypto_encryptText_version1
+ _crypto_encryptText_version2
+ _crypto_encryptedTextLength
+ _crypto_generateKey
+ _crypto_generateKeyFromSharedInfo
+ _crypto_generateRandomSaltLazily
+ _crypto_plainTextLength
+ _deserializeParameters
+ _flat unique So11LACSContext_p
+ _gACMLoggingLevel
+ _generateRandom
+ _getLengthOfParameters
+ _getRequirementDataSizeForVersion
+ _init
+ _ioKitTransport
+ _kIOMasterPortDefault
+ _mach_task_self_
+ _memcmp
+ _memcpy
+ _memset_s
+ _objc_allocWithZone
+ _objc_autorelease
+ _objc_msgSend$_decryptData:seed:externalizedContext:error:
+ _objc_msgSend$_encryptData:seed:externalizedContext:error:
+ _objc_msgSend$_encryptionSeedForContext:error:
+ _objc_msgSend$_withContext:error:
+ _objc_msgSend$bytes
+ _objc_msgSend$dataWithBytes:length:
+ _objc_msgSend$dataWithLength:
+ _objc_msgSend$errorWithCode:debugDescription:
+ _objc_msgSend$init
+ _objc_msgSend$init:
+ _objc_msgSend$initWithACMContextRef:ownsContextRef:
+ _objc_msgSend$initWithBytes:length:
+ _objc_msgSend$initWithCoder:
+ _objc_msgSend$initWithContextRef:error:
+ _objc_msgSend$initWithData:contextRef:error:
+ _objc_msgSend$length
+ _objc_msgSend$mutableBytes
+ _objc_msgSend$stringWithFormat:
+ _objc_opt_self
+ _performCommand
+ _printf
+ _processAclCommandInternal
+ _putchar
+ _serializeParameters
+ _strlen
+ _strnlen
+ _swift_bridgeObjectRelease
+ _swift_deallocPartialClassInstance
+ _swift_errorRelease
+ _swift_errorRetain
+ _swift_getObjCClassFromMetadata
+ _swift_getObjCClassMetadata
+ _swift_getObjectType
+ _swift_getTypeByMangledNameInContext2
+ _swift_getWitnessTable
+ _swift_isaMask
+ _swift_release
+ _swift_retain
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_unknownObjectRelease
+ _swift_unknownObjectRetain
+ _swift_willThrow
+ _symbolic So8NSObjectC
+ _symbolic So8NSObjectCSg
+ _symbolic _____ 37LocalAuthenticationCredentialServices12LACSPasswordC
+ _symbolic _____ 37LocalAuthenticationCredentialServices21LACSUnmanagedPasswordC
+ _symbolic _____ 37LocalAuthenticationCredentialServices7LACSLogO
+ _symbolic _____Sg 10Foundation4UUIDV
+ _symbolic ______p So11LACSContextP
+ _updateLogLevelFromKext
+ _verifyAclConstraintForOperationCommandInternal
+ _verifyAclConstraintInternal
+ getRequirementDataSizeForVersion.cold.1
+ getRequirementDataSizeForVersion.cold.2
+ platform_rng.state
+ updateLogLevelFromKext.cold.1
- +[LACSCredential supportsSecureCoding]
- +[LACSExtractableCredential supportsSecureCoding]
- +[LACSExtractablePassword supportsSecureCoding]
- +[LACSPassword supportsSecureCoding]
- +[LACSSecureCredential supportsSecureCoding]
- +[LACSSecurePassword supportsSecureCoding]
- -[LACSContext fetchCredentialUUID:]
- -[LACSContext fetchCredentialUUID:].cold.1
- -[LACSContext storeCredentialUUID:error:]
- -[LACSContext storeCredentialUUID:error:].cold.1
- -[LACSCredential .cxx_destruct]
- -[LACSCredential contextRef]
- -[LACSCredential encodeWithCoder:]
- -[LACSCredential initWithCoder:]
- -[LACSCredential initWithUUID:password:]
- -[LACSCredential password]
- -[LACSCredential uuid]
- -[LACSExtractableCredential .cxx_destruct]
- -[LACSExtractableCredential contextRef]
- -[LACSExtractableCredential credential]
- -[LACSExtractableCredential encodeWithCoder:]
- -[LACSExtractableCredential initWithCoder:]
- -[LACSExtractableCredential initWithCredential:]
- -[LACSExtractableCredential initWithCredential:password:]
- -[LACSExtractableCredential initWithUUID:password:error:]
- -[LACSExtractableCredential password]
- -[LACSExtractableCredential secureCopy]
- -[LACSExtractableCredential uuid]
- -[LACSExtractablePassword .cxx_destruct]
- -[LACSExtractablePassword contextRef]
- -[LACSExtractablePassword data:]
- -[LACSExtractablePassword data]
- -[LACSExtractablePassword encodeWithCoder:]
- -[LACSExtractablePassword initWithCoder:]
- -[LACSExtractablePassword initWithData:error:]
- -[LACSExtractablePassword initWithPassword:]
- -[LACSExtractablePassword password]
- -[LACSExtractablePassword secureCopy]
- -[LACSPassword .cxx_destruct]
- -[LACSPassword contextRef]
- -[LACSPassword context]
- -[LACSPassword data:]
- -[LACSPassword encodeWithCoder:]
- -[LACSPassword initWithCoder:]
- -[LACSPassword initWithContext:]
- -[LACSSecureCredential .cxx_destruct]
- -[LACSSecureCredential contextRef]
- -[LACSSecureCredential credential]
- -[LACSSecureCredential encodeWithCoder:]
- -[LACSSecureCredential initWithCoder:]
- -[LACSSecureCredential initWithCredential:]
- -[LACSSecureCredential initWithCredential:password:]
- -[LACSSecureCredential initWithUUID:password:error:]
- -[LACSSecureCredential password]
- -[LACSSecureCredential uuid]
- -[LACSSecurePassword .cxx_destruct]
- -[LACSSecurePassword contextRef]
- -[LACSSecurePassword encodeWithCoder:]
- -[LACSSecurePassword initWithCoder:]
- -[LACSSecurePassword initWithData:error:]
- -[LACSSecurePassword initWithPassword:]
- -[LACSSecurePassword password]
- GCC_except_table13
- GCC_except_table15
- OBJC_IVAR_$_LACSCredential._password
- OBJC_IVAR_$_LACSCredential._uuid
- OBJC_IVAR_$_LACSExtractableCredential._credential
- OBJC_IVAR_$_LACSExtractableCredential._password
- OBJC_IVAR_$_LACSExtractablePassword._password
- OBJC_IVAR_$_LACSPassword._context
- OBJC_IVAR_$_LACSSecureCredential._credential
- OBJC_IVAR_$_LACSSecureCredential._password
- OBJC_IVAR_$_LACSSecurePassword._password
- _OBJC_CLASS_$_LACSCredential
- _OBJC_CLASS_$_LACSPassword
- _OBJC_METACLASS_$_LACSCredential
- _OBJC_METACLASS_$_LACSPassword
- __OBJC_$_CLASS_METHODS_LACSCredential
- __OBJC_$_CLASS_METHODS_LACSExtractableCredential
- __OBJC_$_CLASS_METHODS_LACSExtractablePassword
- __OBJC_$_CLASS_METHODS_LACSPassword
- __OBJC_$_CLASS_METHODS_LACSSecureCredential
- __OBJC_$_CLASS_METHODS_LACSSecurePassword
- __OBJC_$_CLASS_PROP_LIST_LACSCredential
- __OBJC_$_CLASS_PROP_LIST_LACSExtractableCredential
- __OBJC_$_CLASS_PROP_LIST_LACSExtractablePassword
- __OBJC_$_CLASS_PROP_LIST_LACSPassword
- __OBJC_$_CLASS_PROP_LIST_LACSSecureCredential
- __OBJC_$_CLASS_PROP_LIST_LACSSecurePassword
- __OBJC_$_INSTANCE_METHODS_LACSCredential
- __OBJC_$_INSTANCE_METHODS_LACSExtractableCredential
- __OBJC_$_INSTANCE_METHODS_LACSExtractablePassword
- __OBJC_$_INSTANCE_METHODS_LACSPassword
- __OBJC_$_INSTANCE_METHODS_LACSSecureCredential
- __OBJC_$_INSTANCE_METHODS_LACSSecurePassword
- __OBJC_$_INSTANCE_VARIABLES_LACSCredential
- __OBJC_$_INSTANCE_VARIABLES_LACSExtractableCredential
- __OBJC_$_INSTANCE_VARIABLES_LACSExtractablePassword
- __OBJC_$_INSTANCE_VARIABLES_LACSPassword
- __OBJC_$_INSTANCE_VARIABLES_LACSSecureCredential
- __OBJC_$_INSTANCE_VARIABLES_LACSSecurePassword
- __OBJC_$_PROP_LIST_LACSCredential
- __OBJC_$_PROP_LIST_LACSExtractableCredential
- __OBJC_$_PROP_LIST_LACSExtractablePassword
- __OBJC_$_PROP_LIST_LACSPassword
- __OBJC_$_PROP_LIST_LACSSecureCredential
- __OBJC_$_PROP_LIST_LACSSecurePassword
- __OBJC_CLASS_PROTOCOLS_$_LACSCredential
- __OBJC_CLASS_PROTOCOLS_$_LACSExtractableCredential
- __OBJC_CLASS_PROTOCOLS_$_LACSExtractablePassword
- __OBJC_CLASS_PROTOCOLS_$_LACSPassword
- __OBJC_CLASS_PROTOCOLS_$_LACSSecureCredential
- __OBJC_CLASS_PROTOCOLS_$_LACSSecurePassword
- __OBJC_CLASS_RO_$_LACSCredential
- __OBJC_CLASS_RO_$_LACSExtractableCredential
- __OBJC_CLASS_RO_$_LACSExtractablePassword
- __OBJC_CLASS_RO_$_LACSPassword
- __OBJC_CLASS_RO_$_LACSSecureCredential
- __OBJC_CLASS_RO_$_LACSSecurePassword
- __OBJC_METACLASS_RO_$_LACSCredential
- __OBJC_METACLASS_RO_$_LACSExtractableCredential
- __OBJC_METACLASS_RO_$_LACSExtractablePassword
- __OBJC_METACLASS_RO_$_LACSPassword
- __OBJC_METACLASS_RO_$_LACSSecureCredential
- __OBJC_METACLASS_RO_$_LACSSecurePassword
- ___30-[LACSPassword initWithCoder:]_block_invoke
- ___35-[LACSContext fetchCredentialUUID:]_block_invoke
- ___36-[LACSSecurePassword initWithCoder:]_block_invoke
- ___41-[LACSContext storeCredentialUUID:error:]_block_invoke
- ___41-[LACSExtractablePassword initWithCoder:]_block_invoke
- ___43-[LACSExtractableCredential initWithCoder:]_block_invoke
- ___block_descriptor_40_e8_32s_e18_"LACSContext"8?0l
- ___block_descriptor_48_e8_32r40r_e20_v20?0B8"NSError"12l
- ___block_descriptor_48_e8_32r40r_e28_v24?0"NSUUID"8"NSError"16l
- _objc_alloc_init
- _objc_msgSend$context
- _objc_msgSend$credentialsUUIDWithReply:
- _objc_msgSend$decodeObjectOfClass:forKey:
- _objc_msgSend$initWithCredential:
- _objc_msgSend$initWithCredential:password:
- _objc_msgSend$initWithUUID:password:
- _objc_msgSend$setCredentialsUUID:reply:
- _objc_msgSend$storeCredentialUUID:error:
- _objc_opt_class

```
