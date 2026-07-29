## ProtectedCloudStorage

> `/System/Library/PrivateFrameworks/ProtectedCloudStorage.framework/Versions/A/ProtectedCloudStorage`

```diff

-1188.80.10.0.0
-  __TEXT.__text: 0x69970
+1188.100.69.0.0
+  __TEXT.__text: 0x70a38
   __TEXT.__auth_stubs: 0x1730
-  __TEXT.__objc_methlist: 0x1d10
-  __TEXT.__const: 0x3a8
-  __TEXT.__cstring: 0xd5b5
-  __TEXT.__oslogstring: 0x31a9
-  __TEXT.__gcc_except_tab: 0x3020
+  __TEXT.__objc_methlist: 0x1f00
+  __TEXT.__const: 0x3b0
+  __TEXT.__cstring: 0xdac3
+  __TEXT.__oslogstring: 0x3ab0
+  __TEXT.__gcc_except_tab: 0x36ec
   __TEXT.__dlopen_cstrs: 0x214
-  __TEXT.__unwind_info: 0x1730
-  __TEXT.__objc_classname: 0x2fa
-  __TEXT.__objc_methname: 0x4a40
-  __TEXT.__objc_methtype: 0x133c
-  __TEXT.__objc_stubs: 0x3e00
-  __DATA_CONST.__got: 0x570
-  __DATA_CONST.__const: 0x1620
-  __DATA_CONST.__objc_classlist: 0x110
+  __TEXT.__unwind_info: 0x1858
+  __TEXT.__objc_classname: 0x314
+  __TEXT.__objc_methname: 0x5044
+  __TEXT.__objc_methtype: 0x135d
+  __TEXT.__objc_stubs: 0x4220
+  __DATA_CONST.__got: 0x5e8
+  __DATA_CONST.__const: 0x1690
+  __DATA_CONST.__objc_classlist: 0x118
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x13f0
+  __DATA_CONST.__objc_selrefs: 0x1528
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0xe8
-  __DATA_CONST.__objc_arraydata: 0x41c0
+  __DATA_CONST.__objc_superrefs: 0xf0
+  __DATA_CONST.__objc_arraydata: 0x41e8
   __AUTH_CONST.__auth_got: 0xba8
-  __AUTH_CONST.__auth_ptr: 0x68
-  __AUTH_CONST.__const: 0x2230
-  __AUTH_CONST.__cfstring: 0x17f20
-  __AUTH_CONST.__objc_const: 0x3460
+  __AUTH_CONST.__auth_ptr: 0x70
+  __AUTH_CONST.__const: 0x2390
+  __AUTH_CONST.__cfstring: 0x18360
+  __AUTH_CONST.__objc_const: 0x37b8
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH_CONST.__objc_intobj: 0xc0
-  __AUTH.__objc_data: 0x230
-  __AUTH.__data: 0x10
-  __DATA.__objc_ivar: 0x268
-  __DATA.__data: 0x870
+  __AUTH_CONST.__objc_arrayobj: 0x90
+  __AUTH_CONST.__objc_intobj: 0x108
+  __AUTH.__objc_data: 0x280
+  __AUTH.__data: 0x2a0
+  __DATA.__objc_ivar: 0x29c
+  __DATA.__data: 0x888
   __DATA.__bss: 0x2c0
-  __DATA.__common: 0x30
+  __DATA.__common: 0x38
   __DATA_DIRTY.__objc_data: 0x870
   __DATA_DIRTY.__data: 0xf48
   __DATA_DIRTY.__bss: 0x118

   - /usr/lib/libheimdal-asn1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 434D97AE-2895-3653-920B-9117BD4D7380
-  Functions: 1965
-  Symbols:   4372
+  UUID: EA6EB69E-CE99-3708-887F-80995D297502
+  Functions: 2138
+  Symbols:   4641
   CStrings:  0
 
Symbols:
+ -[PCSDBRRecordChangeBlob .cxx_destruct]
+ -[PCSDBRRecordChangeBlob copyTo:]
+ -[PCSDBRRecordChangeBlob copyWithZone:]
+ -[PCSDBRRecordChangeBlob currentMetadata]
+ -[PCSDBRRecordChangeBlob description]
+ -[PCSDBRRecordChangeBlob dictionaryRepresentation]
+ -[PCSDBRRecordChangeBlob hasCurrentMetadata]
+ -[PCSDBRRecordChangeBlob hasHsmBlob]
+ -[PCSDBRRecordChangeBlob hasOldMetadata]
+ -[PCSDBRRecordChangeBlob hash]
+ -[PCSDBRRecordChangeBlob hsmBlob]
+ -[PCSDBRRecordChangeBlob isEqual:]
+ -[PCSDBRRecordChangeBlob mergeFrom:]
+ -[PCSDBRRecordChangeBlob oldMetadata]
+ -[PCSDBRRecordChangeBlob readFrom:]
+ -[PCSDBRRecordChangeBlob setCurrentMetadata:]
+ -[PCSDBRRecordChangeBlob setHsmBlob:]
+ -[PCSDBRRecordChangeBlob setOldMetadata:]
+ -[PCSDBRRecordChangeBlob writeTo:]
+ -[PCSMigrationState .cxx_destruct]
+ -[PCSMigrationState dbrAESKey]
+ -[PCSMigrationState dbrWrappingKey]
+ -[PCSMigrationState escrowStoreAllowed]
+ -[PCSMigrationState existingEncodedMetadata]
+ -[PCSMigrationState fallbackAESKey]
+ -[PCSMigrationState fallbackSerializedEscrowRecord]
+ -[PCSMigrationState lrcAESKey]
+ -[PCSMigrationState lrcFedSerializedEscrowRecord]
+ -[PCSMigrationState lrcSerializedEscrowRecord]
+ -[PCSMigrationState primarySerializedEscrowRecord]
+ -[PCSMigrationState setDbrAESKey:]
+ -[PCSMigrationState setDbrWrappingKey:]
+ -[PCSMigrationState setEscrowStoreAllowed:]
+ -[PCSMigrationState setExistingEncodedMetadata:]
+ -[PCSMigrationState setFallbackAESKey:]
+ -[PCSMigrationState setFallbackSerializedEscrowRecord:]
+ -[PCSMigrationState setLrcAESKey:]
+ -[PCSMigrationState setLrcFedSerializedEscrowRecord:]
+ -[PCSMigrationState setLrcSerializedEscrowRecord:]
+ -[PCSMigrationState setPrimarySerializedEscrowRecord:]
+ AAFMediaTypeXML_block_invoke.sPCSKeyEnvelopeClass
+ AAFMediaTypeXML_block_invoke.sPCSServiceItemClass
+ GCC_except_table102
+ GCC_except_table105
+ GCC_except_table11
+ GCC_except_table111
+ GCC_except_table113
+ GCC_except_table121
+ GCC_except_table127
+ GCC_except_table135
+ GCC_except_table153
+ GCC_except_table155
+ GCC_except_table156
+ GCC_except_table163
+ GCC_except_table177
+ GCC_except_table225
+ GCC_except_table231
+ GCC_except_table243
+ GCC_except_table247
+ GCC_except_table259
+ GCC_except_table264
+ GCC_except_table271
+ GCC_except_table275
+ GCC_except_table302
+ GCC_except_table31
+ GCC_except_table46
+ GCC_except_table64
+ GCC_except_table71
+ GCC_except_table75
+ GCC_except_table96
+ GCC_except_table98
+ OBJC_IVAR_$_PCSDBRRecordChangeBlob._currentMetadata
+ OBJC_IVAR_$_PCSDBRRecordChangeBlob._hsmBlob
+ OBJC_IVAR_$_PCSDBRRecordChangeBlob._oldMetadata
+ OBJC_IVAR_$_PCSMigrationState._dbrAESKey
+ OBJC_IVAR_$_PCSMigrationState._dbrWrappingKey
+ OBJC_IVAR_$_PCSMigrationState._escrowStoreAllowed
+ OBJC_IVAR_$_PCSMigrationState._existingEncodedMetadata
+ OBJC_IVAR_$_PCSMigrationState._fallbackAESKey
+ OBJC_IVAR_$_PCSMigrationState._fallbackSerializedEscrowRecord
+ OBJC_IVAR_$_PCSMigrationState._lrcAESKey
+ OBJC_IVAR_$_PCSMigrationState._lrcFedSerializedEscrowRecord
+ OBJC_IVAR_$_PCSMigrationState._lrcSerializedEscrowRecord
+ OBJC_IVAR_$_PCSMigrationState._primarySerializedEscrowRecord
+ PCSEngineEvaluateOctagon.cold.1
+ PCSEngineStoreHSM.cold.4
+ PCSEngineStoreLRCHSM.cold.1
+ PCSEngineStoreLRCHSM.cold.2
+ PCSEngineStoreLRCHSM.cold.3
+ PCSEngineStoreLRCHSM.cold.4
+ PCSEngineStoreLRCHSM.cold.5
+ PCSEngineStoreLRCHSM.cold.6
+ PCSEngineStoreLRCHSM.cold.7
+ _CreateFallbackUpdateDict
+ _CreateLRCFedUpdateDict
+ _CreateLRCUpdateDict
+ _GetEncodedMetadataFromSecureBackupInfo
+ _NowAsString
+ _OBJC_CLASS_$_NSDateFormatter
+ _OBJC_CLASS_$_PCSDBRRecordChangeBlob
+ _OBJC_METACLASS_$_PCSDBRRecordChangeBlob
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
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
+ _OUTLINED_FUNCTION_40
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_42
+ _PCSAccountDisableWalrusDBR
+ _PCSAccountEnableWalrusDBR
+ _PCSAccountHealWalrusState
+ _PCSDBRCreateSetupParameters
+ _PCSDBRRecordChangeBlobReadFrom
+ _PCSEngineOTDisableWalrus
+ _PCSEngineOTEnableWalrus
+ _PCSEngineStoreLRCHSM
+ _PCSEngineStoreiCDPStatusNoWalrus
+ _PCSFPGetChainingSet
+ _PCSGenerateDBRBlob
+ _PCSIdentityGenerateBlobForPasswordChange
+ _SecureBackupEnableWithResults
+ _SecureBackupIsDBRTwoEnabled
+ _SecureBackupWrapDataToFedKey
+ __53-[PCSCKKS addOperations:completionOp:allOps:context:]_block_invoke.336
+ __69-[PCSCKKSCreateIdentityOperation storePCSIdentity:identity:complete:]_block_invoke.109
+ __69-[PCSCKKSCreateIdentityOperation storePCSIdentity:identity:complete:]_block_invoke.67
+ __EnsureLRCKeysExist_block_invoke.920
+ __KeychainCopyCurrentIdentity_block_invoke.155
+ __KeychainIsWalrus_block_invoke.225
+ __KeychainIsWalrus_block_invoke.228
+ __OBJC_$_INSTANCE_METHODS_PCSDBRRecordChangeBlob
+ __OBJC_$_INSTANCE_VARIABLES_PCSDBRRecordChangeBlob
+ __OBJC_$_PROP_LIST_PCSDBRRecordChangeBlob
+ __OBJC_CLASS_PROTOCOLS_$_PCSDBRRecordChangeBlob
+ __OBJC_CLASS_RO_$_PCSDBRRecordChangeBlob
+ __OBJC_METACLASS_RO_$_PCSDBRRecordChangeBlob
+ __OTCliqueForState
+ __PCSAccountMigrateToiCDP_block_invoke.214
+ __PCSBackupDBREncodeInnerRecord
+ __PCSBackupDBREncodeOuterRecord
+ __PCSCacheCurrentIdentitiesForServices_block_invoke.77
+ __PCSDBRRepairIdentities_block_invoke.382
+ __PCSDBRRepairIdentities_block_invoke.385
+ __PCSDBRRepairIdentities_block_invoke.386
+ __PCSDBRRepairIdentities_block_invoke.389
+ __PCSDBRRepairIdentities_block_invoke.390
+ __PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke.100
+ __PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke.105
+ __PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke.107
+ __PCSDBRSetupIdentities_block_invoke.397
+ __PCSDBRValidateIdentities_block_invoke.405
+ __PCSDBRValidateIdentities_block_invoke.406
+ __PCSDBRValidateIdentities_block_invoke.409
+ __PCSDBRValidateIdentities_block_invoke.410
+ __PCSDBRValidateIdentities_block_invoke.411
+ __PCSDBRWrapDataWithAESKey
+ __PCSDBRWrapKeyWithAESKey
+ __PCSEngineAddMissingCurrentPointers_block_invoke.975
+ __PCSEngineAddMissingCurrentPointers_block_invoke.978
+ __PCSEngineExtractKeys_block_invoke.669
+ __PCSEngineExtractKeys_block_invoke.682
+ __PCSEngineStepValidateLooseLeaves_block_invoke.796
+ __PCSEngineStepValidateLooseLeaves_block_invoke.802
+ __PCSEngineStepValidateRegistry_block_invoke.748
+ __PCSEngineStoreHSM_block_invoke.831
+ __PCSEngineStoreHSM_block_invoke.832
+ __PCSEngineStoreHSM_block_invoke.838
+ __PCSEngineStoreHSM_block_invoke.854
+ __PCSEngineStoreHSM_block_invoke.866
+ __PCSEngineStoreHSM_block_invoke.866.cold.1
+ __PCSEngineStoreLRCHSM_block_invoke.916
+ __PCSEngineStoreLRCHSM_block_invoke.917
+ __PCSEngineSynchronizeWithLocalstore_block_invoke.732
+ __PCSEngineSynchronizeWithLocalstore_block_invoke.741
+ __PCSEngineUnsetCurrentItems_block_invoke.1090
+ __PCSFPCopyDiagnostic_block_invoke.108
+ __PCSFPCreateUniqueID_block_invoke.75
+ __PCSGuitarfishCreateSetupParameters_block_invoke.300
+ __PCSGuitarfishRepairIdentities_block_invoke.254
+ __PCSGuitarfishRepairIdentities_block_invoke.255
+ __PCSGuitarfishRepairIdentities_block_invoke.273
+ __PCSGuitarfishRepairIdentities_block_invoke.276
+ __PCSGuitarfishRepairIdentities_block_invoke.277
+ __PCSGuitarfishRepairIdentities_block_invoke.278
+ __PCSGuitarfishSetupIdentities_block_invoke.318
+ __PCSGuitarfishValidateIdentities_block_invoke.326
+ __PCSGuitarfishValidateIdentities_block_invoke.339
+ __PCSGuitarfishValidateIdentities_block_invoke.340
+ __PCSGuitarfishValidateIdentities_block_invoke.341
+ __PCSGuitarfishValidateIdentities_block_invoke.349
+ __PCSGuitarfishValidateIdentities_block_invoke.352
+ __PCSIdentityCopyExternalForm_block_invoke.302
+ __PCSIdentityDBROptionsToMetadata
+ __PCSIdentityMigrateDisableWalrusDBR
+ __PCSIdentityMigrateEnableWalrusDBR
+ __PCSIdentitySetCreateAllManateeIdentities_block_invoke.228
+ __PCSIdentitySetCreateExternalFormWithName_block_invoke.58
+ __PCSIdentitySetCreateExternalFormWithName_block_invoke.60
+ __PCSIdentitySetCreateManatee_block_invoke.224
+ __PCSKeySyncingTriggerDaily_block_invoke.190
+ __PCSSecureBackupEnableWithResults
+ __PCSSecureBackupWrapDataToFedKey
+ __PCSSyncKeyRegistryWithOptions_block_invoke.210
+ __PDPStateToRecordType
+ ___CreateLRCFedUpdateDict_block_invoke
+ ___EnsureLRCKeysExist_block_invoke
+ ___PCSCKKSOutOfBandFetchIdentities_block_invoke.86
+ ___PCSDeleteDBRRecord
+ ___PCSEngineOTDisableWalrus_block_invoke
+ ___PCSEngineOTEnableWalrus_block_invoke
+ ___PCSEngineStoreHSM_block_invoke
+ ___PCSEngineStoreLRCHSM_block_invoke
+ ___PCSFPCopyExportedWithOptions_block_invoke.163
+ ___PCSFPCopyExportedWithOptions_block_invoke.163.cold.1
+ ___PCSFPCopyExportedWithOptions_block_invoke.166
+ ___PCSIdentityOptionsToMetaMapping
+ ___PCSMigrationRecoverPPasswordFromStashedKey_block_invoke.621
+ ___PCSMigrationRecoverPPasswordFromStashedKey_block_invoke.621.cold.1
+ ____PCSDeleteDBRRecord_block_invoke.53
+ ____PCSDeleteGuitarfishTokenRecord_block_invoke.55
+ _____PCSDeleteDBRRecord_block_invoke
+ ___block_descriptor_56_e8_32s40bs_e40_v24?0^{__CFDictionary=}8^{__CFError=}16l
+ ___block_descriptor_56_e8_32s40r48r_e40_v40?0q8q16"NSDictionary"24"NSError"32l
+ ___block_descriptor_56_e8_32s40r48r_e61_v48?0"NSData"8"NSData"16"NSData"24"NSData"32"NSError"40l
+ ___block_descriptor_56_e8_32s40s48r_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_64_e8_32s40s48bs56r_e50_B48?0"NSString"8"NSString"16q24q32"NSString"40l
+ ___block_descriptor_64_e8_32s40s48r56r_e34_v24?0^{__CFData=}8^{__CFError=}16l
+ ___block_descriptor_64_e8_32s40s48s56r_e40_v24?0^{__CFDictionary=}8^{__CFError=}16l
+ ___block_descriptor_72_e8_32s40s48r_e40_v24?0^{__CFDictionary=}8^{__CFError=}16l
+ ___copy_helper_block_e8_32s40s48b56r
+ ___copy_helper_block_e8_32s40s48r56r
+ __block_descriptor_tmp.170
+ __block_literal_global.114
+ __block_literal_global.1222
+ __block_literal_global.172
+ __block_literal_global.213
+ __block_literal_global.215
+ __block_literal_global.234
+ __block_literal_global.280
+ __block_literal_global.320
+ __block_literal_global.327
+ __block_literal_global.399
+ __block_literal_global.426
+ __block_literal_global.441
+ __block_literal_global.493
+ __block_literal_global.496
+ __block_literal_global.77
+ __block_literal_global.79
+ __block_literal_global.81
+ __block_literal_global.892
+ __block_literal_global.92
+ __block_literal_global.98
+ __connectionPCSKeySyncing_block_invoke.491
+ __connectionPCSKeySyncing_block_invoke.494
+ _encode_PCSBackupDBRv2Escrow
+ _encode_PCSBackupDBRv2EscrowContents
+ _kPCSDBRTelemetryFallbackAttemptsRemaining
+ _kPCSDBRTelemetryLRCAttemptsRemaining
+ _kPCSDBRTelemetryLRCFedAttemptsRemaining
+ _kPCSEscrowServiceLRCNotAvailable
+ _kPCSSetupDBRPasswordChange
+ _kPCSSetupWalrusDBR
+ _kSecureBackupEncodedMetadataKey
+ _kSecureBackupFallBackSRKey
+ _kSecureBackupFallbackStingrayMetadataKey
+ _kSecureBackupKeybagFallbackSHA256Key
+ _kSecureBackupKeybagLRCFedRecordKey
+ _kSecureBackupKeybagLRCFedSHA256Key
+ _kSecureBackupKeybagLRCSHA256Key
+ _kSecureBackupLRCFedKey
+ _kSecureBackupLRCFedMetadataKey
+ _kSecureBackupLRCKey
+ _kSecureBackupLRCMetadataKey
+ _kSecureBackupReturnSerializedEscrowRecordKey
+ _kSecureBackupSerializedEscrowRecordKey
+ _kSecureBackupTimestampKey
+ _length_PCSBackupDBRv2Escrow
+ _length_PCSBackupDBRv2EscrowContents
+ _migrateDisableWalrusDBR
+ _migrateEnableWalrusDBR
+ _objc_msgSend$blob
+ _objc_msgSend$ctx
+ _objc_msgSend$dbrAESKey
+ _objc_msgSend$dbrWrappingKey
+ _objc_msgSend$disableWalrus:preRecords:reply:
+ _objc_msgSend$enableWalrus:preRecords:reply:
+ _objc_msgSend$escrowStoreAllowed
+ _objc_msgSend$existingEncodedMetadata
+ _objc_msgSend$fallbackAESKey
+ _objc_msgSend$fallbackSerializedEscrowRecord
+ _objc_msgSend$initWithBase64EncodedString:options:
+ _objc_msgSend$label
+ _objc_msgSend$lrcAESKey
+ _objc_msgSend$lrcFedSerializedEscrowRecord
+ _objc_msgSend$lrcSerializedEscrowRecord
+ _objc_msgSend$now
+ _objc_msgSend$primarySerializedEscrowRecord
+ _objc_msgSend$setCurrentMetadata:
+ _objc_msgSend$setDateFormat:
+ _objc_msgSend$setDbrAESKey:
+ _objc_msgSend$setDbrWrappingKey:
+ _objc_msgSend$setEscrowStoreAllowed:
+ _objc_msgSend$setExistingEncodedMetadata:
+ _objc_msgSend$setFallbackAESKey:
+ _objc_msgSend$setFallbackSerializedEscrowRecord:
+ _objc_msgSend$setHsmBlob:
+ _objc_msgSend$setIsGuitarfish:
+ _objc_msgSend$setLrcAESKey:
+ _objc_msgSend$setLrcFedSerializedEscrowRecord:
+ _objc_msgSend$setLrcSerializedEscrowRecord:
+ _objc_msgSend$setOldMetadata:
+ _objc_msgSend$setPrimarySerializedEscrowRecord:
+ _objc_msgSend$stringFromDate:
- GCC_except_table100
- GCC_except_table106
- GCC_except_table108
- GCC_except_table110
- GCC_except_table118
- GCC_except_table124
- GCC_except_table126
- GCC_except_table130
- GCC_except_table133
- GCC_except_table138
- GCC_except_table152
- GCC_except_table158
- GCC_except_table193
- GCC_except_table197
- GCC_except_table201
- GCC_except_table213
- GCC_except_table217
- GCC_except_table62
- GCC_except_table69
- GCC_except_table70
- GCC_except_table88
- GCC_except_table95
- GCC_except_table97
- PCSEngineExtractKeys.cold.8
- _SecureBackupEnableWithInfo
- __53-[PCSCKKS addOperations:completionOp:allOps:context:]_block_invoke.318
- __69-[PCSCKKSCreateIdentityOperation storePCSIdentity:identity:complete:]_block_invoke.49
- __69-[PCSCKKSCreateIdentityOperation storePCSIdentity:identity:complete:]_block_invoke.91
- __KeychainCopyCurrentIdentity_block_invoke.137
- __KeychainIsWalrus_block_invoke.207
- __KeychainIsWalrus_block_invoke.210
- __PCSAccountMigrateToiCDP_block_invoke.200
- __PCSCacheCurrentIdentitiesForServices_block_invoke.59
- __PCSDBRRepairIdentities_block_invoke.355
- __PCSDBRRepairIdentities_block_invoke.356
- __PCSDBRRepairIdentities_block_invoke.359
- __PCSDBRRepairIdentities_block_invoke.360
- __PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke.67
- __PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke.72
- __PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke.74
- __PCSDBRSetupIdentities_block_invoke.364
- __PCSDBRValidateIdentities_block_invoke.372
- __PCSDBRValidateIdentities_block_invoke.373
- __PCSDBRValidateIdentities_block_invoke.376
- __PCSDBRValidateIdentities_block_invoke.377
- __PCSEngineAddMissingCurrentPointers_block_invoke.899
- __PCSEngineAddMissingCurrentPointers_block_invoke.903
- __PCSEngineExtractKeys_block_invoke.604
- __PCSEngineExtractKeys_block_invoke.617
- __PCSEngineStepValidateLooseLeaves_block_invoke.731
- __PCSEngineStepValidateLooseLeaves_block_invoke.737
- __PCSEngineStepValidateRegistry_block_invoke.683
- __PCSEngineStoreHSM_block_invoke.781
- __PCSEngineStoreHSM_block_invoke.797
- __PCSEngineSynchronizeWithLocalstore_block_invoke.667
- __PCSEngineSynchronizeWithLocalstore_block_invoke.676
- __PCSEngineUnsetCurrentItems_block_invoke.1009
- __PCSFPCopyDiagnostic_block_invoke.90
- __PCSFPCreateUniqueID_block_invoke.57
- __PCSGuitarfishCreateSetupParameters_block_invoke.284
- __PCSGuitarfishRepairIdentities_block_invoke.238
- __PCSGuitarfishRepairIdentities_block_invoke.239
- __PCSGuitarfishRepairIdentities_block_invoke.241
- __PCSGuitarfishRepairIdentities_block_invoke.245
- __PCSGuitarfishRepairIdentities_block_invoke.260
- __PCSGuitarfishRepairIdentities_block_invoke.262
- __PCSGuitarfishSetupIdentities_block_invoke.302
- __PCSGuitarfishValidateIdentities_block_invoke.309
- __PCSGuitarfishValidateIdentities_block_invoke.310
- __PCSGuitarfishValidateIdentities_block_invoke.317
- __PCSGuitarfishValidateIdentities_block_invoke.323
- __PCSGuitarfishValidateIdentities_block_invoke.324
- __PCSGuitarfishValidateIdentities_block_invoke.336
- __PCSIdentityCopyExternalForm_block_invoke.284
- __PCSIdentitySetCreateAllManateeIdentities_block_invoke.212
- __PCSIdentitySetCreateExternalFormWithName_block_invoke.40
- __PCSIdentitySetCreateExternalFormWithName_block_invoke.42
- __PCSIdentitySetCreateManatee_block_invoke.208
- __PCSKeySyncingTriggerDaily_block_invoke.176
- __PCSSecureBackupEnableWithInfo
- __PCSSyncKeyRegistryWithOptions_block_invoke.196
- ___PCSCKKSOutOfBandFetchIdentities_block_invoke.68
- ___PCSFPCopyExportedWithOptions_block_invoke.145
- ___PCSFPCopyExportedWithOptions_block_invoke.145.cold.1
- ___PCSFPCopyExportedWithOptions_block_invoke.148
- ___PCSMigrationRecoverPPasswordFromStashedKey_block_invoke.556
- ___PCSMigrationRecoverPPasswordFromStashedKey_block_invoke.556.cold.1
- ____PCSDeleteGuitarfishTokenRecord_block_invoke.35
- __block_descriptor_tmp.159
- __block_literal_global.1113
- __block_literal_global.161
- __block_literal_global.197
- __block_literal_global.199
- __block_literal_global.218
- __block_literal_global.264
- __block_literal_global.304
- __block_literal_global.309
- __block_literal_global.366
- __block_literal_global.379
- __block_literal_global.387
- __block_literal_global.408
- __block_literal_global.439
- __block_literal_global.442
- __block_literal_global.59
- __block_literal_global.61
- __block_literal_global.63
- __block_literal_global.74
- __block_literal_global.80
- __block_literal_global.828
- __block_literal_global.96
- __connectionPCSKeySyncing_block_invoke.437
- __connectionPCSKeySyncing_block_invoke.440
- _block_invoke.sPCSKeyEnvelopeClass
- _block_invoke.sPCSServiceItemClass
- _objc_retainAutoreleaseReturnValue

```
