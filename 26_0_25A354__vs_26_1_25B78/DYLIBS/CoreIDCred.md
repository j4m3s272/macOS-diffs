## CoreIDCred

> `/System/Library/PrivateFrameworks/CoreIDCred.framework/Versions/A/CoreIDCred`

```diff

-8.43.2.0.0
-  __TEXT.__text: 0x4b8e4
-  __TEXT.__auth_stubs: 0xc50
-  __TEXT.__objc_methlist: 0x206c
-  __TEXT.__const: 0x3768
-  __TEXT.__cstring: 0x2086
-  __TEXT.__oslogstring: 0x3a3c
-  __TEXT.__gcc_except_tab: 0x14
+8.109.0.0.0
+  __TEXT.__text: 0x3c728
+  __TEXT.__auth_stubs: 0xb90
+  __TEXT.__objc_methlist: 0x2114
+  __TEXT.__const: 0x3820
+  __TEXT.__cstring: 0x2035
+  __TEXT.__oslogstring: 0x34d5
   __TEXT.__constg_swiftt: 0x900
-  __TEXT.__swift5_typeref: 0xe70
+  __TEXT.__swift5_typeref: 0xc0b
   __TEXT.__swift5_builtin: 0x1b8
-  __TEXT.__swift5_reflstr: 0x706
-  __TEXT.__swift5_fieldmd: 0x7d8
+  __TEXT.__swift5_reflstr: 0x746
+  __TEXT.__swift5_fieldmd: 0x7f0
   __TEXT.__swift5_assocty: 0x78
   __TEXT.__swift5_proto: 0x2cc
   __TEXT.__swift5_types: 0xf4
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_mpenum: 0x28
-  __TEXT.__swift5_capture: 0x590
-  __TEXT.__swift_as_entry: 0xd8
-  __TEXT.__swift_as_ret: 0xf0
-  __TEXT.__unwind_info: 0x1948
-  __TEXT.__eh_frame: 0x2378
-  __TEXT.__objc_classname: 0x2be
-  __TEXT.__objc_methname: 0x41f0
-  __TEXT.__objc_methtype: 0xf08
-  __TEXT.__objc_stubs: 0x1a20
-  __DATA_CONST.__got: 0x290
-  __DATA_CONST.__const: 0x550
+  __TEXT.__swift5_capture: 0x33c
+  __TEXT.__swift_as_entry: 0x48
+  __TEXT.__swift_as_ret: 0x28
+  __TEXT.__unwind_info: 0x11f8
+  __TEXT.__eh_frame: 0xe90
+  __TEXT.__objc_classname: 0x2bc
+  __TEXT.__objc_methname: 0x44dd
+  __TEXT.__objc_methtype: 0xf8c
+  __TEXT.__objc_stubs: 0x19c0
+  __DATA_CONST.__got: 0x270
+  __DATA_CONST.__const: 0x558
   __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xc50
+  __DATA_CONST.__objc_selrefs: 0xca0
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0xb8
-  __AUTH_CONST.__auth_got: 0x638
-  __AUTH_CONST.__auth_ptr: 0x2f0
-  __AUTH_CONST.__const: 0x2970
-  __AUTH_CONST.__cfstring: 0x16e0
-  __AUTH_CONST.__objc_const: 0x3768
+  __AUTH_CONST.__auth_got: 0x5d0
+  __AUTH_CONST.__auth_ptr: 0x2e8
+  __AUTH_CONST.__const: 0x2028
+  __AUTH_CONST.__cfstring: 0x1720
+  __AUTH_CONST.__objc_const: 0x3720
   __AUTH.__objc_data: 0x2a8
   __AUTH.__data: 0x1b8
-  __DATA.__objc_ivar: 0x244
-  __DATA.__data: 0xcf8
-  __DATA.__bss: 0x5a00
+  __DATA.__objc_ivar: 0x240
+  __DATA.__data: 0xcb0
+  __DATA.__bss: 0x59f0
   __DATA_DIRTY.__objc_data: 0x708
   __DATA_DIRTY.__data: 0x88
   __DATA_DIRTY.__bss: 0x30

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: F2E3FE8C-BA3E-3F22-8C95-11B2AFB7DDB8
-  Functions: 2408
-  Symbols:   2322
+  UUID: 249E893E-DD10-3F8F-95E0-4B2015D19682
+  Functions: 2015
+  Symbols:   2125
   CStrings:  0
 
Symbols:
+ -[DCCredentialOptions isPIIHashMismatchTerminal]
+ -[DCCredentialOptions setIsPIIHashMismatchTerminal:]
+ -[DCCredentialProperties provisioningFailureReasons]
+ -[DCCredentialProperties setProvisioningFailureReasons:]
+ -[DCCredentialStore deletePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]
+ -[DCCredentialStore deletePIITokenFromSyncableKeyStoreForIdentifier:credentialIdentifier:completion:]
+ -[DCCredentialStore initWithPartitions:].cold.2
+ -[DCCredentialStore retrievePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]
+ -[DCCredentialStore retrievePIITokenFromSyncableKeyStoreForIdentifier:completion:]
+ -[DCCredentialStore storeDataInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:]
+ -[DCCredentialStore storePIIHashInSyncableKeyStoreForIdentifier:data:keystoreType:completion:]
+ -[DCCredentialStore storePIITokenInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:]
+ -[DCCredentialStore updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:credentialIdentifier:completion:]
+ -[DCCredentialStore updatePIITokenInSyncableKeyStoreForIdentifier:attributesToUpdate:credentialIdentifier:completion:]
+ -[DCCredentialStoreClient deletePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]
+ -[DCCredentialStoreClient deletePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:].cold.1
+ -[DCCredentialStoreClient deletePIITokenFromSyncableKeyStoreForIdentifier:credentialIdentifier:completion:]
+ -[DCCredentialStoreClient deletePIITokenFromSyncableKeyStoreForIdentifier:credentialIdentifier:completion:].cold.1
+ -[DCCredentialStoreClient retrievePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]
+ -[DCCredentialStoreClient retrievePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:].cold.1
+ -[DCCredentialStoreClient retrievePIITokenFromSyncableKeyStoreForIdentifier:completion:]
+ -[DCCredentialStoreClient retrievePIITokenFromSyncableKeyStoreForIdentifier:completion:].cold.1
+ -[DCCredentialStoreClient storePIIHashInSyncableKeyStoreForIdentifier:data:keystoreType:completion:]
+ -[DCCredentialStoreClient storePIIHashInSyncableKeyStoreForIdentifier:data:keystoreType:completion:].cold.1
+ -[DCCredentialStoreClient storePIITokenInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:]
+ -[DCCredentialStoreClient storePIITokenInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:].cold.1
+ -[DCCredentialStoreClient updatePIITokenInSyncableKeyStoreForIdentifier:attributesToUpdate:credentialIdentifier:completion:]
+ -[DCCredentialStoreClient updatePIITokenInSyncableKeyStoreForIdentifier:attributesToUpdate:credentialIdentifier:completion:].cold.1
+ OBJC_IVAR_$_DCCredentialOptions._isPIIHashMismatchTerminal
+ OBJC_IVAR_$_DCCredentialProperties._provisioningFailureReasons
+ _DCCredentialKeyStoreTypeToString
+ __100-[DCCredentialStoreClient retrievePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]_block_invoke_2.cold.1
+ __100-[DCCredentialStoreClient retrievePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]_block_invoke_2.cold.2
+ __100-[DCCredentialStoreClient storePIIHashInSyncableKeyStoreForIdentifier:data:keystoreType:completion:]_block_invoke_2.cold.1
+ __100-[DCCredentialStoreClient storePIIHashInSyncableKeyStoreForIdentifier:data:keystoreType:completion:]_block_invoke_2.cold.2
+ __107-[DCCredentialStoreClient deletePIITokenFromSyncableKeyStoreForIdentifier:credentialIdentifier:completion:]_block_invoke_2.cold.1
+ __107-[DCCredentialStoreClient deletePIITokenFromSyncableKeyStoreForIdentifier:credentialIdentifier:completion:]_block_invoke_2.cold.2
+ __109-[DCCredentialStoreClient storePIITokenInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:]_block_invoke_2.cold.1
+ __109-[DCCredentialStoreClient storePIITokenInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:]_block_invoke_2.cold.2
+ __124-[DCCredentialStoreClient updatePIITokenInSyncableKeyStoreForIdentifier:attributesToUpdate:credentialIdentifier:completion:]_block_invoke_2.cold.1
+ __124-[DCCredentialStoreClient updatePIITokenInSyncableKeyStoreForIdentifier:attributesToUpdate:credentialIdentifier:completion:]_block_invoke_2.cold.2
+ __74-[DCCredentialStoreClient createCredentialInPartition:options:completion:]_block_invoke.138
+ __74-[DCCredentialStoreClient createCredentialInPartition:options:completion:]_block_invoke.138.cold.1
+ __74-[DCCredentialStoreClient createCredentialInPartition:options:completion:]_block_invoke.138.cold.2
+ __88-[DCCredentialStoreClient retrievePIITokenFromSyncableKeyStoreForIdentifier:completion:]_block_invoke_2.cold.1
+ __88-[DCCredentialStoreClient retrievePIITokenFromSyncableKeyStoreForIdentifier:completion:]_block_invoke_2.cold.2
+ __98-[DCCredentialStoreClient deletePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]_block_invoke_2.cold.1
+ __98-[DCCredentialStoreClient deletePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]_block_invoke_2.cold.2
+ ___100-[DCCredentialStoreClient retrievePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]_block_invoke
+ ___100-[DCCredentialStoreClient retrievePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]_block_invoke_2
+ ___100-[DCCredentialStoreClient storePIIHashInSyncableKeyStoreForIdentifier:data:keystoreType:completion:]_block_invoke
+ ___100-[DCCredentialStoreClient storePIIHashInSyncableKeyStoreForIdentifier:data:keystoreType:completion:]_block_invoke_2
+ ___107-[DCCredentialStoreClient deletePIITokenFromSyncableKeyStoreForIdentifier:credentialIdentifier:completion:]_block_invoke
+ ___107-[DCCredentialStoreClient deletePIITokenFromSyncableKeyStoreForIdentifier:credentialIdentifier:completion:]_block_invoke_2
+ ___109-[DCCredentialStoreClient storePIITokenInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:]_block_invoke
+ ___109-[DCCredentialStoreClient storePIITokenInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:]_block_invoke_2
+ ___124-[DCCredentialStoreClient updatePIITokenInSyncableKeyStoreForIdentifier:attributesToUpdate:credentialIdentifier:completion:]_block_invoke
+ ___124-[DCCredentialStoreClient updatePIITokenInSyncableKeyStoreForIdentifier:attributesToUpdate:credentialIdentifier:completion:]_block_invoke_2
+ ___88-[DCCredentialStoreClient retrievePIITokenFromSyncableKeyStoreForIdentifier:completion:]_block_invoke
+ ___88-[DCCredentialStoreClient retrievePIITokenFromSyncableKeyStoreForIdentifier:completion:]_block_invoke_2
+ ___98-[DCCredentialStoreClient deletePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]_block_invoke
+ ___98-[DCCredentialStoreClient deletePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:]_block_invoke_2
+ ___block_descriptor_48_e8_32s40bs_e35_v40?0"NSArray"8q16q24"NSError"32l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _kIsPIIHashMismatchTerminal
+ _objc_msgSend$deletePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:
+ _objc_msgSend$deletePIITokenFromSyncableKeyStoreForIdentifier:credentialIdentifier:completion:
+ _objc_msgSend$retrievePIIHashFromSyncableKeyStoreForIdentifier:keystoreType:completion:
+ _objc_msgSend$retrievePIITokenFromSyncableKeyStoreForIdentifier:completion:
+ _objc_msgSend$setIsPIIHashMismatchTerminal:
+ _objc_msgSend$storeDataInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:
+ _objc_msgSend$storePIIHashInSyncableKeyStoreForIdentifier:data:keystoreType:completion:
+ _objc_msgSend$storePIITokenInSyncableKeyStoreForIdentifier:data:credentialIdentifier:completion:
+ _objc_msgSend$updatePIITokenInSyncableKeyStoreForIdentifier:attributesToUpdate:credentialIdentifier:completion:
+ _objectdestroyTm
+ block_copy_helper.70
+ block_copy_helper.86
+ block_copy_helper.89
+ block_copy_helper.92
+ block_copy_helper.95
+ block_descriptor.72
+ block_descriptor.88
+ block_descriptor.91
+ block_descriptor.94
+ block_descriptor.97
+ block_destroy_helper.71
+ block_destroy_helper.87
+ block_destroy_helper.90
+ block_destroy_helper.93
+ block_destroy_helper.96
+ objectdestroy.38Tm
+ objectdestroy.4Tm
- -[DCBiometricStore .cxx_destruct]
- -[DCBiometricStore client]
- -[DCCredentialStore .cxx_destruct]
- -[DCCredentialStore client]
- -[DCCredentialStore configureIfNeededWithContinuation:errorHandler:].cold.1
- -[DCCredentialStore configureIfNeededWithContinuation:errorHandler:].cold.2
- -[DCCredentialStore partitions]
- -[DCCredentialStore updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:]
- -[DCCredentialStoreClient deleteDataFromSyncableKeyStoreForIdentifier:completion:]
- -[DCCredentialStoreClient deleteDataFromSyncableKeyStoreForIdentifier:completion:].cold.1
- -[DCCredentialStoreClient retrieveDataFromSyncableKeyStoreForIdentifier:completion:]
- -[DCCredentialStoreClient retrieveDataFromSyncableKeyStoreForIdentifier:completion:].cold.1
- -[DCCredentialStoreClient storeDataInSyncableKeyStoreForIdentifier:data:completion:]
- -[DCCredentialStoreClient storeDataInSyncableKeyStoreForIdentifier:data:completion:].cold.1
- -[DCCredentialStoreClient updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:]
- -[DCCredentialStoreClient updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:].cold.1
- GCC_except_table0
- OBJC_IVAR_$_DCBiometricStore._client
- OBJC_IVAR_$_DCCredentialStore._client
- OBJC_IVAR_$_DCCredentialStore._partitions
- __40-[DCCredentialStore initWithPartitions:]_block_invoke.cold.1
- __49-[DCCredentialStore deleteCredential:completion:]_block_invoke.30
- __49-[DCCredentialStore deleteCredential:completion:]_block_invoke.cold.1
- __55-[DCCredentialStore propertiesOfCredential:completion:]_block_invoke.31
- __55-[DCCredentialStore propertiesOfCredential:completion:]_block_invoke.cold.1
- __56-[DCCredentialStore setStateOfCredential:to:completion:]_block_invoke.26
- __56-[DCCredentialStore setStateOfCredential:to:completion:]_block_invoke.cold.1
- __60-[DCCredentialStore payloadAuthACLForCredential:completion:]_block_invoke.32
- __60-[DCCredentialStore payloadAuthACLForCredential:completion:]_block_invoke.cold.1
- __62-[DCCredentialStore checkCompletenessOfCredential:completion:]_block_invoke.34
- __62-[DCCredentialStore checkCompletenessOfCredential:completion:]_block_invoke.cold.1
- __64-[DCCredentialStore(DebugAPIs) eraseLegacySEKeySlot:completion:]_block_invoke.274
- __64-[DCCredentialStore(DebugAPIs) eraseLegacySEKeySlot:completion:]_block_invoke.cold.1
- __64-[DCCredentialStore(DebugAPIs) keyInfoForCredential:completion:]_block_invoke.276
- __64-[DCCredentialStore(DebugAPIs) keyInfoForCredential:completion:]_block_invoke.cold.1
- __64-[DCCredentialStore(DebugAPIs) payloadsOfCredential:completion:]_block_invoke.269
- __64-[DCCredentialStore(DebugAPIs) payloadsOfCredential:completion:]_block_invoke.cold.1
- __65-[DCCredentialStore isPIITokenAvailableForIdentifier:completion:]_block_invoke.39
- __65-[DCCredentialStore isPIITokenAvailableForIdentifier:completion:]_block_invoke.cold.1
- __66-[DCCredentialStore credentialIdentifiersInPartitions:completion:]_block_invoke.27
- __66-[DCCredentialStore credentialIdentifiersInPartitions:completion:]_block_invoke.cold.1
- __67-[DCCredentialStore activeRegionsInPartitions:docTypes:completion:]_block_invoke.29
- __67-[DCCredentialStore activeRegionsInPartitions:docTypes:completion:]_block_invoke.cold.1
- __67-[DCCredentialStore generateKeySigningKeyForCredential:completion:]_block_invoke.5
- __67-[DCCredentialStore generateKeySigningKeyForCredential:completion:]_block_invoke.cold.1
- __68-[DCCredentialStore configureIfNeededWithContinuation:errorHandler:]_block_invoke.cold.1
- __68-[DCCredentialStore configureIfNeededWithContinuation:errorHandler:]_block_invoke.cold.2
- __68-[DCCredentialStore createCredentialInPartition:options:completion:]_block_invoke.3
- __68-[DCCredentialStore createCredentialInPartition:options:completion:]_block_invoke.cold.1
- __68-[DCCredentialStore generatePresentmentKeyForCredential:completion:]_block_invoke.14
- __68-[DCCredentialStore generatePresentmentKeyForCredential:completion:]_block_invoke.cold.1
- __71-[DCCredentialStore(DebugAPIs) occupiedLegacySEKeySlotsWithCompletion:]_block_invoke.271
- __71-[DCCredentialStore(DebugAPIs) occupiedLegacySEKeySlotsWithCompletion:]_block_invoke.cold.1
- __74-[DCCredentialStore credentialIdentifiersInPartitions:docType:completion:]_block_invoke.28
- __74-[DCCredentialStore credentialIdentifiersInPartitions:docType:completion:]_block_invoke.cold.1
- __74-[DCCredentialStoreClient createCredentialInPartition:options:completion:]_block_invoke.148
- __74-[DCCredentialStoreClient createCredentialInPartition:options:completion:]_block_invoke.148.cold.1
- __74-[DCCredentialStoreClient createCredentialInPartition:options:completion:]_block_invoke.148.cold.2
- __76-[DCCredentialStore credentialIdentifiersForPublicKeyIdentifier:completion:]_block_invoke.22
- __76-[DCCredentialStore credentialIdentifiersForPublicKeyIdentifier:completion:]_block_invoke.cold.1
- __76-[DCCredentialStore deleteDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke.37
- __76-[DCCredentialStore deleteDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke.cold.1
- __76-[DCCredentialStore(DebugAPIs) allElementsOfCredential:authData:completion:]_block_invoke.270
- __76-[DCCredentialStore(DebugAPIs) allElementsOfCredential:authData:completion:]_block_invoke.cold.1
- __77-[DCCredentialStore generatePresentmentKeysForCredential:numKeys:completion:]_block_invoke.15
- __77-[DCCredentialStore generatePresentmentKeysForCredential:numKeys:completion:]_block_invoke.cold.1
- __78-[DCCredentialStore replacePayloadOfCredential:withPayload:format:completion:]_block_invoke.25
- __78-[DCCredentialStore replacePayloadOfCredential:withPayload:format:completion:]_block_invoke.cold.1
- __78-[DCCredentialStore retrieveDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke.36
- __78-[DCCredentialStore retrieveDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke.cold.1
- __78-[DCCredentialStore storeDataInSyncableKeyStoreForIdentifier:data:completion:]_block_invoke.35
- __78-[DCCredentialStore storeDataInSyncableKeyStoreForIdentifier:data:completion:]_block_invoke.cold.1
- __81-[DCCredentialStore elementsOfCredential:elementIdentifiers:authData:completion:]_block_invoke.33
- __81-[DCCredentialStore elementsOfCredential:elementIdentifiers:authData:completion:]_block_invoke.cold.1
- __81-[DCCredentialStore generateDeviceEncryptionKeyForCredential:keyType:completion:]_block_invoke.13
- __81-[DCCredentialStore generateDeviceEncryptionKeyForCredential:keyType:completion:]_block_invoke.cold.1
- __81-[DCCredentialStore(DebugAPIs) clearPresentmentKeyUsageForCredential:completion:]_block_invoke.275
- __81-[DCCredentialStore(DebugAPIs) clearPresentmentKeyUsageForCredential:completion:]_block_invoke.cold.1
- __82-[DCCredentialStore createAccountKeySigningKeyForAccountKeyIdentifier:completion:]_block_invoke.8
- __82-[DCCredentialStore createAccountKeySigningKeyForAccountKeyIdentifier:completion:]_block_invoke.cold.1
- __82-[DCCredentialStore deleteAccountKeySigningKeyForAccountKeyIdentifier:completion:]_block_invoke.9
- __82-[DCCredentialStore deleteAccountKeySigningKeyForAccountKeyIdentifier:completion:]_block_invoke.cold.1
- __82-[DCCredentialStoreClient deleteDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke_2.cold.1
- __82-[DCCredentialStoreClient deleteDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke_2.cold.2
- __84-[DCCredentialStore retrieveAccountKeySigningKeyForAccountKeyIdentifier:completion:]_block_invoke.7
- __84-[DCCredentialStore retrieveAccountKeySigningKeyForAccountKeyIdentifier:completion:]_block_invoke.cold.1
- __84-[DCCredentialStoreClient retrieveDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke_2.cold.1
- __84-[DCCredentialStoreClient retrieveDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke_2.cold.2
- __84-[DCCredentialStoreClient storeDataInSyncableKeyStoreForIdentifier:data:completion:]_block_invoke_2.cold.1
- __84-[DCCredentialStoreClient storeDataInSyncableKeyStoreForIdentifier:data:completion:]_block_invoke_2.cold.2
- __85-[DCCredentialStore authorizeRemoteKeySigningKeyWithCredential:remoteKey:completion:]_block_invoke.17
- __85-[DCCredentialStore authorizeRemoteKeySigningKeyWithCredential:remoteKey:completion:]_block_invoke.cold.1
- __87-[DCCredentialStore isAccountKeySigningKeyAvailableForAccountKeyIdentifier:completion:]_block_invoke.6
- __87-[DCCredentialStore isAccountKeySigningKeyAvailableForAccountKeyIdentifier:completion:]_block_invoke.cold.1
- __93-[DCCredentialStore updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:]_block_invoke.38
- __93-[DCCredentialStore updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:]_block_invoke.cold.1
- __94-[DCCredentialStore authorizeDeviceKeySigningKeyOfCredential:accountKeyIdentifier:completion:]_block_invoke.16
- __94-[DCCredentialStore authorizeDeviceKeySigningKeyOfCredential:accountKeyIdentifier:completion:]_block_invoke.cold.1
- __98-[DCCredentialStore associateExternalPresentmentKeyWithCredential:publicKeyIdentifier:completion:]_block_invoke.18
- __98-[DCCredentialStore associateExternalPresentmentKeyWithCredential:publicKeyIdentifier:completion:]_block_invoke.cold.1
- __98-[DCCredentialStore generateAccountKeyAuthorizationForCredential:accountKeyIdentifier:completion:]_block_invoke.10
- __98-[DCCredentialStore generateAccountKeyAuthorizationForCredential:accountKeyIdentifier:completion:]_block_invoke.cold.1
- __99-[DCCredentialStoreClient updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:]_block_invoke_2.cold.1
- __99-[DCCredentialStoreClient updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:]_block_invoke_2.cold.2
- __OBJC_$_INSTANCE_VARIABLES_DCBiometricStore
- __OBJC_$_PROP_LIST_DCCredentialStore
- __Unwind_Resume
- ___40-[DCCredentialStore initWithPartitions:]_block_invoke
- ___49-[DCCredentialStore deleteCredential:completion:]_block_invoke
- ___54-[DCBiometricStore deleteGlobalAuthACLWithCompletion:]_block_invoke
- ___55-[DCCredentialStore propertiesOfCredential:completion:]_block_invoke
- ___56-[DCCredentialStore setStateOfCredential:to:completion:]_block_invoke
- ___60-[DCCredentialStore payloadAuthACLForCredential:completion:]_block_invoke
- ___61-[DCBiometricStore globalAuthACLTemplateUUIDsWithCompletion:]_block_invoke
- ___62-[DCCredentialStore checkCompletenessOfCredential:completion:]_block_invoke
- ___64-[DCCredentialStore(DebugAPIs) eraseLegacySEKeySlot:completion:]_block_invoke
- ___64-[DCCredentialStore(DebugAPIs) keyInfoForCredential:completion:]_block_invoke
- ___64-[DCCredentialStore(DebugAPIs) payloadsOfCredential:completion:]_block_invoke
- ___65-[DCCredentialStore isPIITokenAvailableForIdentifier:completion:]_block_invoke
- ___66-[DCCredentialStore credentialIdentifiersInPartitions:completion:]_block_invoke
- ___67-[DCCredentialStore activeRegionsInPartitions:docTypes:completion:]_block_invoke
- ___67-[DCCredentialStore generateKeySigningKeyForCredential:completion:]_block_invoke
- ___68-[DCCredentialStore configureIfNeededWithContinuation:errorHandler:]_block_invoke
- ___68-[DCCredentialStore createCredentialInPartition:options:completion:]_block_invoke
- ___68-[DCCredentialStore generatePresentmentKeyForCredential:completion:]_block_invoke
- ___71-[DCCredentialStore(DebugAPIs) occupiedLegacySEKeySlotsWithCompletion:]_block_invoke
- ___74-[DCCredentialStore credentialIdentifiersInPartitions:docType:completion:]_block_invoke
- ___75-[DCCredentialStore credentialIdentifierForPublicKeyIdentifier:completion:]_block_invoke
- ___76-[DCCredentialStore credentialIdentifiersForPublicKeyIdentifier:completion:]_block_invoke
- ___76-[DCCredentialStore deleteDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke
- ___76-[DCCredentialStore(DebugAPIs) allElementsOfCredential:authData:completion:]_block_invoke
- ___77-[DCCredentialStore generatePresentmentKeysForCredential:numKeys:completion:]_block_invoke
- ___78-[DCCredentialStore replacePayloadOfCredential:withPayload:format:completion:]_block_invoke
- ___78-[DCCredentialStore retrieveDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke
- ___78-[DCCredentialStore storeDataInSyncableKeyStoreForIdentifier:data:completion:]_block_invoke
- ___81-[DCCredentialStore elementsOfCredential:elementIdentifiers:authData:completion:]_block_invoke
- ___81-[DCCredentialStore generateDeviceEncryptionKeyForCredential:keyType:completion:]_block_invoke
- ___81-[DCCredentialStore(DebugAPIs) clearPresentmentKeyUsageForCredential:completion:]_block_invoke
- ___82-[DCCredentialStore createAccountKeySigningKeyForAccountKeyIdentifier:completion:]_block_invoke
- ___82-[DCCredentialStore deleteAccountKeySigningKeyForAccountKeyIdentifier:completion:]_block_invoke
- ___82-[DCCredentialStoreClient deleteDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke
- ___82-[DCCredentialStoreClient deleteDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke_2
- ___84-[DCCredentialStore retrieveAccountKeySigningKeyForAccountKeyIdentifier:completion:]_block_invoke
- ___84-[DCCredentialStoreClient retrieveDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke
- ___84-[DCCredentialStoreClient retrieveDataFromSyncableKeyStoreForIdentifier:completion:]_block_invoke_2
- ___84-[DCCredentialStoreClient storeDataInSyncableKeyStoreForIdentifier:data:completion:]_block_invoke
- ___84-[DCCredentialStoreClient storeDataInSyncableKeyStoreForIdentifier:data:completion:]_block_invoke_2
- ___85-[DCCredentialStore authorizeRemoteKeySigningKeyWithCredential:remoteKey:completion:]_block_invoke
- ___87-[DCCredentialStore isAccountKeySigningKeyAvailableForAccountKeyIdentifier:completion:]_block_invoke
- ___93-[DCCredentialStore updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:]_block_invoke
- ___94-[DCCredentialStore authorizeDeviceKeySigningKeyOfCredential:accountKeyIdentifier:completion:]_block_invoke
- ___98-[DCCredentialStore associateExternalPresentmentKeyWithCredential:publicKeyIdentifier:completion:]_block_invoke
- ___98-[DCCredentialStore generateAccountKeyAuthorizationForCredential:accountKeyIdentifier:completion:]_block_invoke
- ___99-[DCCredentialStoreClient updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:]_block_invoke
- ___99-[DCCredentialStoreClient updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:]_block_invoke_2
- ___block_descriptor_40_e8_32bs_e20_v20?0B8"NSError"12l
- ___block_descriptor_40_e8_32bs_e29_v24?0"NSArray"8"NSError"16l
- ___block_descriptor_40_e8_32bs_e32_v32?0"NSArray"8q16"NSError"24l
- ___block_descriptor_40_e8_32w_e5_v8?0l
- ___block_descriptor_48_e8_32s40bs_e32_v32?0"NSArray"8q16"NSError"24l
- ___block_descriptor_48_e8_32s40bs_e5_v8?0l
- ___block_descriptor_56_e8_32s40bs48bs_e17_v16?0"NSError"8l
- ___block_descriptor_56_e8_32s40bs_e5_v8?0l
- ___block_descriptor_56_e8_32s40s48bs_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48bs_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48s56bs_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48s56bs_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48s56s64bs_e5_v8?0l
- ___copy_helper_block_e8_32s40b48b
- ___copy_helper_block_e8_32s40s48b
- ___copy_helper_block_e8_32s40s48s56b
- ___copy_helper_block_e8_32s40s48s56s64b
- ___copy_helper_block_e8_32w
- ___destroy_helper_block_e8_32s40s48s
- ___destroy_helper_block_e8_32s40s48s56s
- ___destroy_helper_block_e8_32s40s48s56s64s
- ___destroy_helper_block_e8_32w
- ___objc_personality_v0
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- _flat unique 10CoreIDCred24DCPresentmentXPCProtocol_p
- _objc_copyWeak
- _objc_destroyWeak
- _objc_initWeak
- _objc_loadWeakRetained
- _objc_msgSend$client
- _objc_msgSend$configureIfNeededWithContinuation:errorHandler:
- _objc_msgSend$debugDescription
- _objc_msgSend$deleteDataFromSyncableKeyStoreForIdentifier:completion:
- _objc_msgSend$deleteGlobalAuthACLWithOutcomeCompletion:
- _objc_msgSend$finishConfiguration
- _objc_msgSend$firstObject
- _objc_msgSend$hasBeenConfigured
- _objc_msgSend$partitions
- _objc_msgSend$retrieveDataFromSyncableKeyStoreForIdentifier:completion:
- _objc_msgSend$storeDataInSyncableKeyStoreForIdentifier:data:completion:
- _objc_msgSend$updateDataInSyncableKeyStoreForIdentifier:attributesToUpdate:completion:
- _swift_continuation_await
- _swift_continuation_init
- _swift_unknownObjectWeakDestroy
- _swift_unknownObjectWeakInit
- _swift_unknownObjectWeakLoadStrong
- _symbolic SaySSG
- _symbolic SaySo21DCPresentmentProposalCG
- _symbolic ScCySaySo21DCPresentmentProposalCG______pG s5ErrorP
- _symbolic ScCySo20DCCredentialResponseC______pG s5ErrorP
- _symbolic ScCy___________pG 10Foundation4DataV s5ErrorP
- _symbolic ScCyyt______pG s5ErrorP
- _symbolic So20DCPresentmentSessionCSgXw
- _symbolic So27DCPresentmentSessionOptionsCSg
- _symbolic ______p 10CoreIDCred24DCPresentmentXPCProtocolP
- _symbolic ______pSaySo21DCPresentmentProposalCG______pIeghHgrzo_ 10CoreIDCred24DCPresentmentXPCProtocolP s5ErrorP
- _symbolic ______pSaySo21DCPresentmentProposalCG______pIeghHnrzo_ 10CoreIDCred24DCPresentmentXPCProtocolP s5ErrorP
- _symbolic ______pSo20DCCredentialResponseC______pIeghHgrzo_ 10CoreIDCred24DCPresentmentXPCProtocolP s5ErrorP
- _symbolic ______pSo20DCCredentialResponseC______pIeghHnrzo_ 10CoreIDCred24DCPresentmentXPCProtocolP s5ErrorP
- _symbolic ______p___________pIeghHgrzo_ 10CoreIDCred24DCPresentmentXPCProtocolP 10Foundation4DataV s5ErrorP
- _symbolic ______p___________pIeghHnrzo_ 10CoreIDCred24DCPresentmentXPCProtocolP 10Foundation4DataV s5ErrorP
- _symbolic ______p______pIeghHnzo_ 10CoreIDCred24DCPresentmentXPCProtocolP s5ErrorP
- _symbolic ______pyt______pIeghHnrzo_ 10CoreIDCred24DCPresentmentXPCProtocolP s5ErrorP
- _symbolic _____y______pG 10CoreIDCred21SendableXPCConnectionC AA24DCPresentmentXPCProtocolP
- block_copy_helper.113
- block_copy_helper.119
- block_copy_helper.142
- block_copy_helper.165
- block_copy_helper.227
- block_copy_helper.233
- block_copy_helper.256
- block_copy_helper.279
- block_copy_helper.302
- block_copy_helper.306
- block_copy_helper.312
- block_copy_helper.354
- block_copy_helper.360
- block_copy_helper.57
- block_copy_helper.60
- block_copy_helper.63
- block_copy_helper.79
- block_copy_helper.87
- block_descriptor.115
- block_descriptor.121
- block_descriptor.144
- block_descriptor.167
- block_descriptor.229
- block_descriptor.235
- block_descriptor.258
- block_descriptor.281
- block_descriptor.304
- block_descriptor.308
- block_descriptor.314
- block_descriptor.356
- block_descriptor.362
- block_descriptor.59
- block_descriptor.62
- block_descriptor.65
- block_descriptor.81
- block_descriptor.89
- block_destroy_helper.114
- block_destroy_helper.120
- block_destroy_helper.143
- block_destroy_helper.166
- block_destroy_helper.228
- block_destroy_helper.234
- block_destroy_helper.257
- block_destroy_helper.280
- block_destroy_helper.303
- block_destroy_helper.307
- block_destroy_helper.313
- block_destroy_helper.355
- block_destroy_helper.361
- block_destroy_helper.58
- block_destroy_helper.61
- block_destroy_helper.64
- block_destroy_helper.80
- block_destroy_helper.88
- objectdestroy.10Tm
- objectdestroy.147Tm
- objectdestroy.30Tm
- objectdestroy.43Tm
- objectdestroy.55Tm
- objectdestroy.6Tm
- objectdestroy.76Tm
- objectdestroy.80Tm

```
