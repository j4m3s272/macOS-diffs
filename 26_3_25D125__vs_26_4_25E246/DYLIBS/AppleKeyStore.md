## AppleKeyStore

> `/System/Library/PrivateFrameworks/AppleKeyStore.framework/Versions/A/AppleKeyStore`

```diff

-2155.80.2.0.0
-  __TEXT.__text: 0x5f80c
-  __TEXT.__auth_stubs: 0x1980
-  __TEXT.__const: 0xa648
-  __TEXT.__cstring: 0x3913
-  __TEXT.__oslogstring: 0x202e
-  __TEXT.__constg_swiftt: 0x730
-  __TEXT.__swift5_typeref: 0x6b8
-  __TEXT.__swift5_reflstr: 0x83d
-  __TEXT.__swift5_fieldmd: 0xdb0
-  __TEXT.__swift5_types: 0xa0
+2155.100.115.0.0
+  __TEXT.__text: 0x60934
+  __TEXT.__auth_stubs: 0x1a10
+  __TEXT.__const: 0xae58
+  __TEXT.__cstring: 0x3b73
+  __TEXT.__oslogstring: 0x24f9
+  __TEXT.__constg_swiftt: 0x864
+  __TEXT.__swift5_typeref: 0x76e
+  __TEXT.__swift5_builtin: 0x14
+  __TEXT.__swift5_reflstr: 0xaa8
+  __TEXT.__swift5_fieldmd: 0x114c
+  __TEXT.__swift5_types: 0xc4
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__swift5_proto: 0x2ec
+  __TEXT.__swift5_proto: 0x334
   __TEXT.__swift5_types2: 0x4
-  __TEXT.__swift5_assocty: 0x3d8
-  __TEXT.__unwind_info: 0x15e8
-  __TEXT.__eh_frame: 0x1958
-  __DATA_CONST.__got: 0x290
-  __DATA_CONST.__const: 0x5bf8
-  __DATA_CONST.__objc_classlist: 0x18
+  __TEXT.__swift5_assocty: 0x4b0
+  __TEXT.__unwind_info: 0x16d0
+  __TEXT.__eh_frame: 0x1b30
+  __TEXT.__objc_classname: 0xbd
+  __TEXT.__objc_methname: 0x46
+  __TEXT.__objc_methtype: 0x1
+  __DATA_CONST.__got: 0x2a8
+  __DATA_CONST.__const: 0x5c50
+  __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __AUTH_CONST.__auth_got: 0xcc0
-  __AUTH_CONST.__auth_ptr: 0x398
-  __AUTH_CONST.__const: 0x1fd8
-  __AUTH_CONST.__cfstring: 0x5e0
-  __AUTH_CONST.__objc_const: 0x268
-  __AUTH.__data: 0x480
-  __DATA.__data: 0x1368
-  __DATA.__bss: 0x5b00
+  __AUTH_CONST.__auth_got: 0xd08
+  __AUTH_CONST.__auth_ptr: 0x3a0
+  __AUTH_CONST.__const: 0x2478
+  __AUTH_CONST.__cfstring: 0x740
+  __AUTH_CONST.__objc_const: 0x340
+  __AUTH.__data: 0x530
+  __DATA.__data: 0x1280
+  __DATA.__bss: 0x6400
   __DATA.__common: 0x8a0
   __DATA_DIRTY.__bss: 0x18
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 01032646-1CB7-398F-A789-D5D28042CE9F
-  Functions: 2677
-  Symbols:   2997
+  UUID: 67B6D752-B0D2-34AC-9F6B-4368F0CCF674
+  Functions: 2870
+  Symbols:   3178
   CStrings:  0
 
Symbols:
+ _AKSIdentityAddNTLMVerifier
+ _AKSIdentityAddSRPVerifier
+ _AKSIdentityCreateKeybag
+ _AKSIdentityCreateKeybagWithHash
+ _AKSIdentityDeleteNTLMVerifier
+ _AKSIdentityDeleteSRPVerifier
+ _AKSIdentityImportNTLMVerifier
+ _AKSIdentityImportSRPVerifier
+ _AKSIdentityNTLMDone
+ _AKSIdentityNTLMInit
+ _AKSIdentityNTLMStart
+ _AKSIdentityNTLMVerify
+ _AKSIdentityProperties
+ _AKSIdentitySRPDone
+ _AKSIdentitySRPInit
+ _AKSIdentitySRPStart
+ _AKSIdentitySRPVerify
+ _CMSAttributeParseAppleHashAgilityV2
+ _CMSGetCertificateUsingIssuerSerialNumber
+ _CMSParseEncapsulatedContent
+ _CMSParseSignedData
+ _CTConvertAsciiHexToUint64
+ _IOIteratorNext
+ _IORegistryEntryGetChildEntry
+ _IORegistryEntryGetChildIterator
+ __DATA__TtCV13AppleKeyStore16AKSAttestContext20AttestationContainer
+ __IVARS__TtCV13AppleKeyStore16AKSAttestContext20AttestationContainer
+ __METACLASS_DATA__TtCV13AppleKeyStore16AKSAttestContext20AttestationContainer
+ ___der_key_keybag_type
+ ___swift_assignWithCopy_strong
+ ___swift_assignWithTake_strong
+ ___swift_destroy_strong
+ ___swift_initWithCopy_strong
+ ___swift_memcpy86_1
+ __os_log_error_impl
+ _aks_apfs_container_disk_for_physical_device
+ _aks_apfs_preboot_disk
+ _aks_apfs_preboot_mount_point
+ _aks_apfs_preboot_volume_path
+ _aks_do_mount_apfs
+ _aks_do_spawn
+ _aks_do_umount
+ _applekeystored_client_test_set_compatibility
+ _applekeystored_client_test_set_sks_features
+ _applekeystored_xpc_client_identity_add_ntlm
+ _applekeystored_xpc_client_identity_add_srp
+ _applekeystored_xpc_client_identity_create_keybag
+ _applekeystored_xpc_client_identity_create_keybag_with_hash
+ _applekeystored_xpc_client_identity_delete_ntlm
+ _applekeystored_xpc_client_identity_delete_srp
+ _applekeystored_xpc_client_identity_import_ntlm
+ _applekeystored_xpc_client_identity_import_srp
+ _applekeystored_xpc_client_identity_ntlm_done
+ _applekeystored_xpc_client_identity_ntlm_init
+ _applekeystored_xpc_client_identity_ntlm_start
+ _applekeystored_xpc_client_identity_ntlm_verify
+ _applekeystored_xpc_client_identity_properties
+ _applekeystored_xpc_client_identity_srp_done
+ _applekeystored_xpc_client_identity_srp_init
+ _applekeystored_xpc_client_identity_srp_start
+ _applekeystored_xpc_client_identity_srp_verify
+ _associated conformance 13AppleKeyStore06AKSRefB12AccessDomainOSHAASQ
+ _associated conformance 13AppleKeyStore06AKSRefB12AccessDomainOs12CaseIterableAA8AllCasessADP_Sl
+ _associated conformance 13AppleKeyStore14AKSAttestParamOSHAASQ
+ _associated conformance 13AppleKeyStore15AKSAttestOSTypeOSHAASQ
+ _associated conformance 13AppleKeyStore16AKSAttestPurposeOSHAASQ
+ _associated conformance 13AppleKeyStore18AKSSealedHashFlagsVs10SetAlgebraAASQ
+ _associated conformance 13AppleKeyStore18AKSSealedHashFlagsVs10SetAlgebraAAs25ExpressibleByArrayLiteral
+ _associated conformance 13AppleKeyStore18AKSSealedHashFlagsVs9OptionSetAASY
+ _associated conformance 13AppleKeyStore18AKSSealedHashFlagsVs9OptionSetAAs0H7Algebra
+ _der_key_keybag_type
+ _get_bsd_name
+ _kAKSIdentityNTLMAuthType_MSCHAPv2
+ _kAKSIdentityNTLMAuthType_NTLMv2
+ _kAKSIdentityNTLMAuthType_SMBNT
+ _kAKSIdentityProperty_HasKEK
+ _kAKSIdentityProperty_HasKerberosSRP
+ _kAKSIdentityProperty_HasKeybag
+ _kAKSIdentityProperty_HasNTLM
+ _kAKSIdentityProperty_HasOTI
+ _kAKSIdentityProperty_HasScreenSharingSRP
+ _kAKSIdentitySRPType_Kerberos
+ _kAKSIdentitySRPType_ScreenSharing
+ _kAPFSVolumeRoleKey
+ _report_lock_state
+ _set_marker
+ _swift_getForeignTypeMetadata
+ _swift_retain
+ _symbolic Say_____G 13AppleKeyStore06AKSRefB12AccessDomainO
+ _symbolic Sry_____G s5UInt8V
+ _symbolic _____ 13AppleKeyStore06AKSRefB12AccessDomainO
+ _symbolic _____ 13AppleKeyStore14AKSAttestParamO
+ _symbolic _____ 13AppleKeyStore15AKSAttestOSTypeO
+ _symbolic _____ 13AppleKeyStore16AKSAttestContextV
+ _symbolic _____ 13AppleKeyStore16AKSAttestContextV20AttestationContainerC
+ _symbolic _____ 13AppleKeyStore16AKSAttestPurposeO
+ _symbolic _____ 13AppleKeyStore18AKSSealedHashFlagsV
+ _symbolic _____ 13AppleKeyStore18AKSSealedHashValueV
+ _symbolic _____ So23aks_sealed_hash_value_ta
+ _symbolic _____Sg_ABt 17SwiftASN1Internal0B4NodeV
+ _symbolic ______A19At s5UInt8V
+ _symbolic ______A47At s5UInt8V
+ _type_layout_string 13AppleKeyStore16AKSAttestContextV
+ _type_layout_string 13AppleKeyStore18AKSSealedHashFlagsV
+ _type_layout_string 13AppleKeyStore18AKSSealedHashValueV
+ _type_layout_string So23aks_sealed_hash_value_ta
+ _unlink
+ aksNotificationCB.cold.1
+ aks_apfs_container_disk_for_physical_device.cold.1
+ aks_apfs_container_disk_for_physical_device.cold.2
+ aks_apfs_container_disk_for_physical_device.cold.3
+ aks_apfs_preboot_disk.cold.1
+ aks_apfs_preboot_disk.cold.2
+ aks_apfs_preboot_disk.cold.3
+ aks_apfs_preboot_disk.cold.4
+ aks_apfs_preboot_disk.cold.5
+ aks_apfs_preboot_mount_point.cold.1
+ aks_apfs_preboot_mount_point.cold.2
+ aks_apfs_preboot_mount_point.cold.3
+ aks_apfs_preboot_mount_point.cold.4
+ aks_apfs_preboot_mount_point.cold.5
+ aks_apfs_preboot_mount_point.cold.6
+ aks_apfs_preboot_volume_path.cold.1
+ aks_apfs_preboot_volume_path.cold.2
+ aks_apfs_preboot_volume_path.cold.3
+ aks_apfs_preboot_volume_path.cold.4
+ aks_apfs_preboot_volume_path.cold.5
+ akstest_check_class.cold.1
+ akstest_last_user.cold.1
+ akstest_new_ek.cold.1
+ akstest_new_ekwk.cold.1
+ akstest_new_ekwk.cold.2
+ akstest_new_ekwk.cold.3
+ akstest_new_key.cold.1
+ akstest_new_key.cold.2
+ akstest_new_key.cold.3
+ akstest_rewrap_ek.cold.1
+ akstest_rewrap_ek.cold.2
+ akstest_unwrap_ek.cold.1
+ akstest_unwrap_ek.cold.2
+ akstest_unwrap_key.cold.1
+ akstest_unwrap_key.cold.2
+ applekeystored_client_test_set_sks_features.cold.1
+ applekeystored_client_test_set_sks_features.cold.2
+ get_bsd_name.cold.1
+ get_bsd_name.cold.2
+ get_bsd_name.cold.3
+ report_lock_state.cold.1
- _AKSIdentityGetOption
- _AKSIdentityOperation
- _AKSIdentityRegisterUnlockToken
- _AKSIdentityRemoteSession
- _AKSIdentitySetOption
- _AKSIdentityUnlockWithToken
- _OUTLINED_FUNCTION_118
- _OUTLINED_FUNCTION_119
- _OUTLINED_FUNCTION_120
- _OUTLINED_FUNCTION_121
- _OUTLINED_FUNCTION_122
- _OUTLINED_FUNCTION_123
- _copy_raw_secret
- _do_spawn
- _fv_init_cred_from_secret
- aks_apfs_container_disk_for_path.cold.8
- aks_apfs_container_disk_for_path.cold.9
- applekeystored_service_identities_path.cold.1
- applekeystored_service_identities_path.cold.2
- applekeystored_service_identities_path.cold.3
- applekeystored_service_identities_path.cold.4
- applekeystored_service_identities_path.cold.5
- applekeystored_service_identities_path.cold.6
- applekeystored_service_identities_path.cold.7
- applekeystored_service_identities_path.cold.8
- applekeystored_service_identities_path.cold.9
- decode_ref_key_with_result.cold.1

```
