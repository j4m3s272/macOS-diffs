## CoreIDCred

> `/System/Library/PrivateFrameworks/CoreIDCred.framework/Versions/A/CoreIDCred`

```diff

-8.303.0.0.0
-  __TEXT.__text: 0x3c748
-  __TEXT.__auth_stubs: 0xb90
-  __TEXT.__objc_methlist: 0x2114
-  __TEXT.__const: 0x3820
-  __TEXT.__cstring: 0x2035
-  __TEXT.__oslogstring: 0x34d5
-  __TEXT.__constg_swiftt: 0x900
-  __TEXT.__swift5_typeref: 0xc0b
+8.419.1.0.0
+  __TEXT.__text: 0x35374
+  __TEXT.__auth_stubs: 0x8e0
+  __TEXT.__objc_methlist: 0x218c
+  __TEXT.__const: 0x3500
+  __TEXT.__cstring: 0x1a2b
+  __TEXT.__oslogstring: 0x33fa
+  __TEXT.__constg_swiftt: 0x7d0
+  __TEXT.__swift5_typeref: 0xadf
   __TEXT.__swift5_builtin: 0x1b8
-  __TEXT.__swift5_reflstr: 0x746
-  __TEXT.__swift5_fieldmd: 0x7f0
-  __TEXT.__swift5_assocty: 0x78
-  __TEXT.__swift5_proto: 0x2cc
-  __TEXT.__swift5_types: 0xf4
-  __TEXT.__swift5_protos: 0x4
+  __TEXT.__swift5_reflstr: 0x334
+  __TEXT.__swift5_fieldmd: 0x65c
+  __TEXT.__swift5_assocty: 0x60
+  __TEXT.__swift5_proto: 0x2b4
+  __TEXT.__swift5_types: 0xe4
   __TEXT.__swift5_mpenum: 0x28
-  __TEXT.__swift5_capture: 0x33c
-  __TEXT.__swift_as_entry: 0x48
-  __TEXT.__swift_as_ret: 0x28
-  __TEXT.__unwind_info: 0x11f8
-  __TEXT.__eh_frame: 0xe90
-  __TEXT.__objc_classname: 0x2bc
-  __TEXT.__objc_methname: 0x44dd
-  __TEXT.__objc_methtype: 0xf8c
-  __TEXT.__objc_stubs: 0x19c0
-  __DATA_CONST.__got: 0x270
-  __DATA_CONST.__const: 0x558
+  __TEXT.__swift5_capture: 0x1e0
+  __TEXT.__swift_as_entry: 0x2c
+  __TEXT.__swift_as_ret: 0xc
+  __TEXT.__unwind_info: 0xfc0
+  __TEXT.__eh_frame: 0xa58
+  __TEXT.__objc_classname: 0x3e2
+  __TEXT.__objc_methname: 0x4834
+  __TEXT.__objc_methtype: 0x1207
+  __TEXT.__objc_stubs: 0x1b20
+  __DATA_CONST.__got: 0x240
+  __DATA_CONST.__const: 0x4f8
   __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xca0
+  __DATA_CONST.__objc_selrefs: 0xc80
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0xb8
-  __AUTH_CONST.__auth_got: 0x5d0
-  __AUTH_CONST.__auth_ptr: 0x2e8
-  __AUTH_CONST.__const: 0x2028
-  __AUTH_CONST.__cfstring: 0x1720
-  __AUTH_CONST.__objc_const: 0x3720
-  __AUTH.__objc_data: 0x2a8
-  __AUTH.__data: 0x1b8
-  __DATA.__objc_ivar: 0x240
-  __DATA.__data: 0xcb0
-  __DATA.__bss: 0x59f0
+  __DATA_CONST.__objc_superrefs: 0xc0
+  __AUTH_CONST.__auth_got: 0x478
+  __AUTH_CONST.__auth_ptr: 0x268
+  __AUTH_CONST.__const: 0x1ac8
+  __AUTH_CONST.__cfstring: 0x1760
+  __AUTH_CONST.__objc_const: 0x38a0
+  __AUTH.__objc_data: 0x2f8
+  __AUTH.__data: 0xe8
+  __DATA.__objc_ivar: 0x258
+  __DATA.__data: 0xbd0
+  __DATA.__bss: 0x56f0
   __DATA_DIRTY.__objc_data: 0x708
   __DATA_DIRTY.__data: 0x88
   __DATA_DIRTY.__bss: 0x30
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/PrivateFrameworks/CoreIDVShared.framework/Versions/A/CoreIDVShared
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftMetal.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 7750C031-65A9-35F8-979B-1328F84C0F06
-  Functions: 2015
-  Symbols:   2125
+  UUID: 91AD1A86-0567-376F-B086-D9C0807B9E86
+  Functions: 1831
+  Symbols:   2092
   CStrings:  0
 
Symbols:
+ +[DCPayloadProperties supportsSecureCoding]
+ -[DCCredentialPayload initWithFormat:protectionType:docType:createdAt:updatedAt:validFrom:validUntil:signedAt:elementIdentifiersByNamespace:issuerCertificateChain:region:issuingJurisdiction:issuingAuthority:credentialRevocationInfo:payloadData:]
+ -[DCCredentialProperties encryptedCredentialPII]
+ -[DCCredentialProperties payloads]
+ -[DCCredentialProperties setEncryptedCredentialPII:]
+ -[DCCredentialProperties setPayloads:]
+ -[DCCredentialRevocationInfo copyWithZone:]
+ -[DCPayloadProperties .cxx_destruct]
+ -[DCPayloadProperties createdAt]
+ -[DCPayloadProperties credentialRevocationInfo]
+ -[DCPayloadProperties description]
+ -[DCPayloadProperties documentType]
+ -[DCPayloadProperties encodeWithCoder:]
+ -[DCPayloadProperties ingestionHash]
+ -[DCPayloadProperties initWithCoder:]
+ -[DCPayloadProperties init]
+ -[DCPayloadProperties issuerCertificateChain]
+ -[DCPayloadProperties issuingAuthority]
+ -[DCPayloadProperties issuingJurisdiction]
+ -[DCPayloadProperties lock]
+ -[DCPayloadProperties region]
+ -[DCPayloadProperties setCreatedAt:]
+ -[DCPayloadProperties setCredentialRevocationInfo:]
+ -[DCPayloadProperties setDocumentType:]
+ -[DCPayloadProperties setIngestionHash:]
+ -[DCPayloadProperties setIssuerCertificateChain:]
+ -[DCPayloadProperties setIssuingAuthority:]
+ -[DCPayloadProperties setIssuingJurisdiction:]
+ -[DCPayloadProperties setLock:]
+ -[DCPayloadProperties setRegion:]
+ -[DCPayloadProperties setSignedAt:]
+ -[DCPayloadProperties setUpdatedAt:]
+ -[DCPayloadProperties setValidFrom:]
+ -[DCPayloadProperties setValidUntil:]
+ -[DCPayloadProperties signedAt]
+ -[DCPayloadProperties updatedAt]
+ -[DCPayloadProperties validFrom]
+ -[DCPayloadProperties validUntil]
+ -[DCPresentmentProposalReaderMetadata iconDigestAlgorithm]
+ -[DCPresentmentProposalReaderMetadata iconDigest]
+ -[DCPresentmentProposalReaderMetadata initWithIdentifier:organization:organizationalUnit:iconData:iconURL:iconDigest:iconDigestAlgorithm:iconMediaType:privacyPolicyURL:merchantCategoryCode:]
+ DIP_LOG_MILESTONE_LOG.cold.1
+ DIP_LOG_MILESTONE_LOG.log
+ DIP_LOG_MILESTONE_LOG.once
+ OBJC_IVAR_$_DCCredentialProperties._encryptedCredentialPII
+ OBJC_IVAR_$_DCCredentialProperties._payloads
+ OBJC_IVAR_$_DCPayloadProperties._createdAt
+ OBJC_IVAR_$_DCPayloadProperties._credentialRevocationInfo
+ OBJC_IVAR_$_DCPayloadProperties._documentType
+ OBJC_IVAR_$_DCPayloadProperties._ingestionHash
+ OBJC_IVAR_$_DCPayloadProperties._issuerCertificateChain
+ OBJC_IVAR_$_DCPayloadProperties._issuingAuthority
+ OBJC_IVAR_$_DCPayloadProperties._issuingJurisdiction
+ OBJC_IVAR_$_DCPayloadProperties._lock
+ OBJC_IVAR_$_DCPayloadProperties._region
+ OBJC_IVAR_$_DCPayloadProperties._signedAt
+ OBJC_IVAR_$_DCPayloadProperties._updatedAt
+ OBJC_IVAR_$_DCPayloadProperties._validFrom
+ OBJC_IVAR_$_DCPayloadProperties._validUntil
+ OBJC_IVAR_$_DCPresentmentProposalReaderMetadata._iconDigest
+ OBJC_IVAR_$_DCPresentmentProposalReaderMetadata._iconDigestAlgorithm
+ _DIP_LOG_MILESTONE_LOG
+ _OBJC_CLASS_$_DCPayloadProperties
+ _OBJC_CLASS_$_NSMutableDictionary
+ _OBJC_METACLASS_$_DCPayloadProperties
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ _PROTOCOLS__TtC10CoreIDCred31XPCCredentialPresentmentRequest.2
+ __OBJC_$_CLASS_METHODS_DCPayloadProperties
+ __OBJC_$_CLASS_PROP_LIST_DCPayloadProperties
+ __OBJC_$_INSTANCE_METHODS_DCPayloadProperties
+ __OBJC_$_INSTANCE_VARIABLES_DCPayloadProperties
+ __OBJC_$_PROP_LIST_DCPayloadProperties
+ __OBJC_CLASS_PROTOCOLS_$_DCPayloadProperties
+ __OBJC_CLASS_RO_$_DCPayloadProperties
+ __OBJC_METACLASS_RO_$_DCPayloadProperties
+ ___245-[DCCredentialPayload initWithFormat:protectionType:docType:createdAt:updatedAt:validFrom:validUntil:signedAt:elementIdentifiersByNamespace:issuerCertificateChain:region:issuingJurisdiction:issuingAuthority:credentialRevocationInfo:payloadData:]_block_invoke
+ ___DIP_LOG_MILESTONE_LOG_block_invoke
+ ___block_descriptor_40_e8_32s_e34_v32?0"NSString"8"NSArray"16^B24l
+ ___copy_helper_block_e8_32s
+ __swift_FORCE_LOAD_$_swiftCoreImage
+ __swift_FORCE_LOAD_$_swiftCoreImage_$_CoreIDCred
+ __swift_FORCE_LOAD_$_swiftMetal
+ __swift_FORCE_LOAD_$_swiftMetal_$_CoreIDCred
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers_$_CoreIDCred
+ _associated conformance 10CoreIDCred31XPCCredentialPresentmentRequestC0A9IDVShared17XPCValueContainerAA5ValueAdEP_SE
+ _associated conformance 10CoreIDCred31XPCCredentialPresentmentRequestC0A9IDVShared17XPCValueContainerAA5ValueAdEP_Se
+ _kReaderMetadataIconDigest
+ _kReaderMetadataIconDigestAlgorithm
+ _objc_msgSend$count
+ _objc_msgSend$documentType
+ _objc_msgSend$encodedData
+ _objc_msgSend$enumerateKeysAndObjectsUsingBlock:
+ _objc_msgSend$failWithError:
+ _objc_msgSend$finishDecoding
+ _objc_msgSend$finishEncoding
+ _objc_msgSend$firstObject
+ _objc_msgSend$ingestionHash
+ _objc_msgSend$initForReadingFromData:error:
+ _objc_msgSend$initRequiringSecureCoding:
+ _objc_msgSend$initWithArray:
+ _objc_msgSend$initWithCapacity:
+ _objc_msgSend$initWithCoder:
+ _objc_msgSend$initWithFormat:protectionType:docType:createdAt:updatedAt:validFrom:validUntil:signedAt:elementIdentifiersByNamespace:issuerCertificateChain:region:issuingJurisdiction:issuingAuthority:credentialRevocationInfo:payloadData:
+ _objc_msgSend$initWithPartitions:presentmentType:options:
+ _objc_msgSend$initWithSessionEstablishment:sessionTranscript:
+ _objc_msgSend$payloads
+ _objc_msgSend$requiredPublicKeyIdentifier
+ _objc_msgSend$sessionEncryptionIntermediateKeyMaterial
+ _objc_msgSend$sessionEstablishment
+ _objc_msgSend$sessionTranscript
+ _objc_msgSend$setObject:forKeyedSubscript:
+ _objc_msgSend$setRequiredPublicKeyIdentifier:
+ _objc_msgSend$setSessionEncryptionIntermediateKeyMaterial:
+ _objc_msgSend$setSessionEstablishment:
+ _objc_msgSend$setSessionTranscript:
+ _symbolic $s13CoreIDVShared17XPCValueContainerP
- -[DCCredentialOptions isPIIHashMismatchTerminal]
- -[DCCredentialOptions setIsPIIHashMismatchTerminal:]
- -[DCCredentialPayload init]
- -[DCCredentialPayload setCreatedAt:]
- -[DCCredentialPayload setCredentialRevocationInfo:]
- -[DCCredentialPayload setDocType:]
- -[DCCredentialPayload setElementIdentifiersByNamespace:]
- -[DCCredentialPayload setFormat:]
- -[DCCredentialPayload setIssuerCertificateChain:]
- -[DCCredentialPayload setIssuingAuthority:]
- -[DCCredentialPayload setIssuingJurisdiction:]
- -[DCCredentialPayload setPayloadData:]
- -[DCCredentialPayload setProtectionType:]
- -[DCCredentialPayload setRegion:]
- -[DCCredentialPayload setSignedAt:]
- -[DCCredentialPayload setUpdatedAt:]
- -[DCCredentialPayload setValidFrom:]
- -[DCCredentialPayload setValidUntil:]
- -[DCCredentialProperties issuerCertificateChain]
- -[DCCredentialProperties issuingAuthority]
- -[DCCredentialProperties issuingJurisdiction]
- -[DCCredentialProperties region]
- -[DCCredentialProperties setCredentialRevocationInfo:]
- -[DCCredentialProperties setDocType:]
- -[DCCredentialProperties setIssuerCertificateChain:]
- -[DCCredentialProperties setIssuingAuthority:]
- -[DCCredentialProperties setIssuingJurisdiction:]
- -[DCCredentialProperties setPayloadIngestionHash:]
- -[DCCredentialProperties setPayloadSignedAt:]
- -[DCCredentialProperties setPayloadValidFrom:]
- -[DCCredentialProperties setPayloadValidUntil:]
- -[DCCredentialProperties setRegion:]
- -[DCPresentmentProposalReaderMetadata initWithIdentifier:organization:organizationalUnit:iconData:iconURL:iconMediaType:privacyPolicyURL:merchantCategoryCode:]
- DC_LOG_MILESTONE_LOG.cold.1
- DC_LOG_MILESTONE_LOG.log
- DC_LOG_MILESTONE_LOG.once
- OBJC_IVAR_$_DCCredentialOptions._isPIIHashMismatchTerminal
- OBJC_IVAR_$_DCCredentialProperties._credentialRevocationInfo
- OBJC_IVAR_$_DCCredentialProperties._docType
- OBJC_IVAR_$_DCCredentialProperties._issuerCertificateChain
- OBJC_IVAR_$_DCCredentialProperties._issuingAuthority
- OBJC_IVAR_$_DCCredentialProperties._issuingJurisdiction
- OBJC_IVAR_$_DCCredentialProperties._payloadIngestionHash
- OBJC_IVAR_$_DCCredentialProperties._payloadSignedAt
- OBJC_IVAR_$_DCCredentialProperties._payloadValidFrom
- OBJC_IVAR_$_DCCredentialProperties._payloadValidUntil
- OBJC_IVAR_$_DCCredentialProperties._region
- _DC_LOG_MILESTONE_LOG
- _NSDebugDescriptionErrorKey
- _NSUnderlyingErrorKey
- _OBJC_CLASS_$__TtCs12_SwiftObject
- _OBJC_METACLASS_$__TtCs12_SwiftObject
- _PROTOCOLS__TtC10CoreIDCred31XPCCredentialPresentmentRequest.3
- __DATA__TtC10CoreIDCredP33_EE8AC1BF542F16A00864CAE0BC17C92B11BundleToken
- __IVARS__TtC10CoreIDCred21SendableXPCConnection
- __METACLASS_DATA__TtC10CoreIDCredP33_EE8AC1BF542F16A00864CAE0BC17C92B11BundleToken
- ___DC_LOG_MILESTONE_LOG_block_invoke
- ___swift_allocate_boxed_opaque_existential_0
- ___swift_allocate_value_buffer
- ___swift_destroy_boxed_opaque_existential_0
- ___swift_instantiateGenericMetadata
- ___swift_project_boxed_opaque_existential_0
- ___swift_project_value_buffer
- ___unnamed_2
- __os_log_impl
- __swiftImmortalRefCount
- __swift_stdlib_bridgeErrorToNSError
- __swift_stdlib_malloc_size
- _associated conformance 10CoreIDCred31XPCCredentialPresentmentRequestCAA17XPCValueContainerAA5ValueAaDP_SE
- _associated conformance 10CoreIDCred31XPCCredentialPresentmentRequestCAA17XPCValueContainerAA5ValueAaDP_Se
- _associated conformance 10CoreIDCred8DIPErrorV10Foundation13CustomNSErrorAAs5Error
- _associated conformance 10CoreIDCred8DIPErrorV10Foundation26_ObjectiveCBridgeableErrorAAs0G0
- _associated conformance 10CoreIDCred8DIPErrorV4CodeOSHAASQ
- _block_copy_helper
- _block_descriptor
- _block_destroy_helper
- _free
- _kIsPIIHashMismatchTerminal
- _malloc
- _malloc_size
- _memcpy
- _objc_msgSend$setCreatedAt:
- _objc_msgSend$setCredentialRevocationInfo:
- _objc_msgSend$setDocType:
- _objc_msgSend$setElementIdentifiersByNamespace:
- _objc_msgSend$setFormat:
- _objc_msgSend$setIsPIIHashMismatchTerminal:
- _objc_msgSend$setIssuerCertificateChain:
- _objc_msgSend$setIssuingAuthority:
- _objc_msgSend$setIssuingJurisdiction:
- _objc_msgSend$setPayloadData:
- _objc_msgSend$setProtectionType:
- _objc_msgSend$setRegion:
- _objc_msgSend$setSignedAt:
- _objc_msgSend$setUpdatedAt:
- _objc_msgSend$setValidFrom:
- _objc_msgSend$setValidUntil:
- _objc_retainAutoreleaseReturnValue
- _swift_allocBox
- _swift_allocateGenericClassMetadata
- _swift_bridgeObjectRelease_n
- _swift_deallocClassInstance
- _swift_deletedMethodError
- _swift_errorRetain
- _swift_getErrorValue
- _swift_getGenericMetadata
- _swift_initClassMetadata2
- _swift_once
- _swift_slowAlloc
- _swift_slowDealloc
- _symbolic $s10CoreIDCred17XPCValueContainerP
- _symbolic 5Value_____Qz 10CoreIDCred17XPCValueContainerP
- _symbolic B0
- _symbolic B1
- _symbolic G0R1_
- _symbolic Ieg_
- _symbolic IeyB_
- _symbolic ScCyq_______pG s5ErrorP
- _symbolic So8NSObjectCSg
- _symbolic _____ 10CoreIDCred11BundleToken33_EE8AC1BF542F16A00864CAE0BC17C92BLLC
- _symbolic _____ 10CoreIDCred21SendableXPCConnectionC
- _symbolic _____ 10CoreIDCred8DIPErrorV
- _symbolic _____ 10CoreIDCred8DIPErrorV4CodeO
- _symbolic ______p s5ErrorP
- _symbolic ______pAA_pSgYbc s5ErrorP
- _symbolic ______pSg s5ErrorP
- _symbolic _____ySo15NSXPCConnectionCG 2os21OSAllocatedUnfairLockV
- _symbolic _____ySo15NSXPCConnectionC_____G s13ManagedBufferCsRi__rlE So16os_unfair_lock_sV
- _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
- _symbolic _____yxG 10CoreIDCred21SendableXPCConnectionC
- _symbolic q_
- _symbolic qd__
- _symbolic x
- _symbolic x______pIeghHnzo_ s5ErrorP
- _symbolic xq_______pIeghHnrzo_ s5ErrorP
- _symbolic ytIegr_
- _type_layout_string 10CoreIDCred8DIPErrorV
- block_copy_helper.70
- block_copy_helper.86
- block_copy_helper.89
- block_copy_helper.92
- block_copy_helper.95
- block_descriptor.72
- block_descriptor.88
- block_descriptor.91
- block_descriptor.94
- block_descriptor.97
- block_destroy_helper.71
- block_destroy_helper.87
- block_destroy_helper.90
- block_destroy_helper.93
- block_destroy_helper.96

```
