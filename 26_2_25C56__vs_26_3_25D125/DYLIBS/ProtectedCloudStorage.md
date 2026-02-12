## ProtectedCloudStorage

> `/System/Library/PrivateFrameworks/ProtectedCloudStorage.framework/Versions/A/ProtectedCloudStorage`

```diff

-1188.60.12.0.0
-  __TEXT.__text: 0x63dac
+1188.80.10.0.0
+  __TEXT.__text: 0x69970
   __TEXT.__auth_stubs: 0x1730
-  __TEXT.__objc_methlist: 0x1ccc
+  __TEXT.__objc_methlist: 0x1d10
   __TEXT.__const: 0x3a8
-  __TEXT.__cstring: 0xd1c3
-  __TEXT.__oslogstring: 0x33d9
-  __TEXT.__gcc_except_tab: 0x2950
+  __TEXT.__cstring: 0xd5b5
+  __TEXT.__oslogstring: 0x31a9
+  __TEXT.__gcc_except_tab: 0x3020
   __TEXT.__dlopen_cstrs: 0x214
-  __TEXT.__unwind_info: 0x1618
+  __TEXT.__unwind_info: 0x1730
   __TEXT.__objc_classname: 0x2fa
-  __TEXT.__objc_methname: 0x4a29
-  __TEXT.__objc_methtype: 0x1303
-  __TEXT.__objc_stubs: 0x3e20
-  __DATA_CONST.__got: 0x548
-  __DATA_CONST.__const: 0x13b0
+  __TEXT.__objc_methname: 0x4a40
+  __TEXT.__objc_methtype: 0x133c
+  __TEXT.__objc_stubs: 0x3e00
+  __DATA_CONST.__got: 0x570
+  __DATA_CONST.__const: 0x1620
   __DATA_CONST.__objc_classlist: 0x110
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x13e8
+  __DATA_CONST.__objc_selrefs: 0x13f0
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xe8
-  __DATA_CONST.__objc_arraydata: 0x4130
+  __DATA_CONST.__objc_arraydata: 0x41c0
   __AUTH_CONST.__auth_got: 0xba8
   __AUTH_CONST.__auth_ptr: 0x68
-  __AUTH_CONST.__const: 0x2040
-  __AUTH_CONST.__cfstring: 0x17c80
-  __AUTH_CONST.__objc_const: 0x33f8
+  __AUTH_CONST.__const: 0x2230
+  __AUTH_CONST.__cfstring: 0x17f20
+  __AUTH_CONST.__objc_const: 0x3460
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH_CONST.__objc_arrayobj: 0x48
-  __AUTH_CONST.__objc_intobj: 0xa8
+  __AUTH_CONST.__objc_arrayobj: 0x60
+  __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH.__objc_data: 0x230
   __AUTH.__data: 0x10
-  __DATA.__objc_ivar: 0x260
-  __DATA.__data: 0x858
+  __DATA.__objc_ivar: 0x268
+  __DATA.__data: 0x870
   __DATA.__bss: 0x2c0
   __DATA.__common: 0x30
   __DATA_DIRTY.__objc_data: 0x870
-  __DATA_DIRTY.__data: 0xf28
+  __DATA_DIRTY.__data: 0xf48
   __DATA_DIRTY.__bss: 0x118
   __DATA_DIRTY.__common: 0x80
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/libheimdal-asn1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 0D9B57F2-04E4-3917-9000-2FC10951218B
-  Functions: 1906
-  Symbols:   4259
+  UUID: 434D97AE-2895-3653-920B-9117BD4D7380
+  Functions: 1965
+  Symbols:   4372
   CStrings:  0
 
Symbols:
+ +[PCSAccountsModel dbrStateForAltDSID:]
+ +[PCSAccountsModel dbrStateForAltDSID:].cold.1
+ +[PCSAccountsModel dbrStateForDSID:]
+ -[PCSMigrationState fdeSet]
+ -[PCSMigrationState setFdeSet:]
+ -[PCSMigrationState setRecordTypeForReading:]
+ GCC_except_table0
+ GCC_except_table100
+ GCC_except_table106
+ GCC_except_table108
+ GCC_except_table124
+ GCC_except_table130
+ GCC_except_table131
+ GCC_except_table138
+ GCC_except_table148
+ GCC_except_table158
+ GCC_except_table193
+ GCC_except_table197
+ GCC_except_table201
+ GCC_except_table213
+ GCC_except_table217
+ GCC_except_table62
+ GCC_except_table69
+ GCC_except_table70
+ GCC_except_table93
+ GCC_except_table97
+ OBJC_IVAR_$_PCSMigrationState._fdeSet
+ OBJC_IVAR_$_PCSMigrationState._recordTypeForReading
+ PCSDBRRepairIdentities.cold.1
+ PCSDBRUnwrapKeysUsingWrappingKey.cold.1
+ PCSEngineEnsureClassicContent.cold.8
+ PCSEngineExtractKeys.cold.7
+ PCSEngineExtractKeys.cold.8
+ PCSFDEUnwrapKeysUsingWrappingKey.cold.1
+ _CreateSHA256Hash
+ _PCSBackupDBRGetRecoveredInnerBlobFromOuterBlobWithWrappingKey.cold.1
+ _PCSBackupFDEGetRecoveredInnerBlobFromOuterBlobWithWrappingKey.cold.1
+ _PCSDBRDeleteKeychainItem.cold.1
+ _PCSDBRGetKeychainItem.cold.1
+ _PCSDBRRepairIdentities
+ _PCSDBRRepairWrappingKeyFromEscrowIdentity
+ _PCSDBRSetKeychainItem.cold.1
+ _PCSDBRSetKeychainItem.cold.2
+ _PCSDBRSetupIdentities
+ _PCSDBRUnwrapKeys
+ _PCSDBRUnwrapKeysUsingWrappingKey
+ _PCSDBRValidateIdentities
+ _PCSEngineExtractFDE
+ _PCSFDEUnwrapKeysUsingWrappingKey
+ _PCSIdentityMigrateEngineCreateSilentDBR
+ _PCSIdentityMigrateEngineExecuteSilentDBR
+ _SecurityDomainForRecordType.cold.1
+ __PCSAccountMigrateToiCDP_block_invoke.200
+ __PCSBackupDBRDecodeInnerRecord
+ __PCSBackupDBRDecodeOuterRecord
+ __PCSBackupDBRGetRecoveredInnerBlobFromOuterBlobWithWrappingKey
+ __PCSBackupFDEDecodeInnerRecord
+ __PCSBackupFDEDecodeOuterRecord
+ __PCSBackupFDEGetRecoveredInnerBlobFromOuterBlobWithWrappingKey
+ __PCSCopyHSMData.cold.2
+ __PCSDBRDeleteKeychainItem
+ __PCSDBRDeleteKeychainState
+ __PCSDBRGetKeychainItem
+ __PCSDBRPopulateFlagNamesToTelemetryArray
+ __PCSDBRRepairIdentities_block_invoke.355
+ __PCSDBRRepairIdentities_block_invoke.356
+ __PCSDBRRepairIdentities_block_invoke.359
+ __PCSDBRRepairIdentities_block_invoke.360
+ __PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke.67
+ __PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke.72
+ __PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke.74
+ __PCSDBRSetKeychainItem
+ __PCSDBRSetupIdentities_block_invoke.364
+ __PCSDBRUnwrapDataWithAESKey
+ __PCSDBRUnwrapKeyWithAESKey
+ __PCSDBRValidateIdentities_block_invoke.372
+ __PCSDBRValidateIdentities_block_invoke.373
+ __PCSDBRValidateIdentities_block_invoke.376
+ __PCSDBRValidateIdentities_block_invoke.377
+ __PCSEngineAddMissingCurrentPointers_block_invoke.899
+ __PCSEngineAddMissingCurrentPointers_block_invoke.903
+ __PCSEngineExtractKeys_block_invoke.604
+ __PCSEngineExtractKeys_block_invoke.617
+ __PCSEngineStepValidateLooseLeaves_block_invoke.731
+ __PCSEngineStepValidateLooseLeaves_block_invoke.737
+ __PCSEngineStepValidateRegistry_block_invoke.683
+ __PCSEngineStoreHSM_block_invoke.781
+ __PCSEngineStoreHSM_block_invoke.797
+ __PCSEngineSynchronizeWithLocalstore_block_invoke.667
+ __PCSEngineSynchronizeWithLocalstore_block_invoke.676
+ __PCSEngineUnsetCurrentItems_block_invoke.1009
+ __PCSGuitarfishCreateSetupParameters_block_invoke.284
+ __PCSGuitarfishRepairIdentities_block_invoke.238
+ __PCSGuitarfishRepairIdentities_block_invoke.239
+ __PCSGuitarfishRepairIdentities_block_invoke.245
+ __PCSGuitarfishRepairIdentities_block_invoke.257
+ __PCSGuitarfishRepairIdentities_block_invoke.260
+ __PCSGuitarfishRepairIdentities_block_invoke.261
+ __PCSGuitarfishRepairIdentities_block_invoke.262
+ __PCSGuitarfishSetupIdentities_block_invoke.302
+ __PCSGuitarfishValidateIdentities_block_invoke.310
+ __PCSGuitarfishValidateIdentities_block_invoke.323
+ __PCSGuitarfishValidateIdentities_block_invoke.324
+ __PCSGuitarfishValidateIdentities_block_invoke.325
+ __PCSGuitarfishValidateIdentities_block_invoke.333
+ __PCSGuitarfishValidateIdentities_block_invoke.336
+ __PCSIdentityCopyExternalForm_block_invoke.284
+ __PCSIdentityMigrateEngineCreate
+ __PCSIdentitySetCreateAllManateeIdentities_block_invoke.212
+ __PCSIdentitySetCreateManatee_block_invoke.208
+ __PCSKeySyncingTriggerDaily_block_invoke.176
+ __PCSMigrationRecoverPPasswordFromStashedKey
+ __PCSSyncKeyRegistryWithOptions_block_invoke.196
+ __SecurityDomainForRecordType
+ ___FDECreateIdentitySetFromWrappedKeys_block_invoke
+ ___PCSBackupDBRGetRecoveredInnerBlobFromOuterBlobWithWrappingKey_block_invoke.33
+ ___PCSBackupFDEGetRecoveredInnerBlobFromOuterBlobWithWrappingKey_block_invoke.48
+ ___PCSBackupGuitarfishGetRecoveredInnerBlobFromOuterBlobWithWrappingKey_block_invoke.55
+ ___PCSDBRRepairIdentities_block_invoke
+ ___PCSDBRRepairWrappingKeyFromEscrowIdentity_block_invoke
+ ___PCSDBRSetupIdentities_block_invoke
+ ___PCSDBRUnwrapKeysUsingWrappingKey_block_invoke
+ ___PCSDBRUnwrapKeys_block_invoke
+ ___PCSDBRValidateIdentities_block_invoke
+ ___PCSEngineExtractFDE_block_invoke
+ ___PCSFDEUnwrapKeysUsingWrappingKey_block_invoke
+ ___PCSGuitarfishCreateSetupParameters_block_invoke_2
+ ___PCSMigrationRecoverPPasswordFromStashedKey_block_invoke.556
+ ___PCSMigrationRecoverPPasswordFromStashedKey_block_invoke.556.cold.1
+ ____PCSBackupDBRGetRecoveredInnerBlobFromOuterBlobWithWrappingKey_block_invoke
+ ____PCSBackupFDEGetRecoveredInnerBlobFromOuterBlobWithWrappingKey_block_invoke
+ ____PCSDBRDeleteKeychainState_block_invoke
+ ____PCSDeleteGuitarfishTokenRecord_block_invoke.35
+ ____PCSMigrationRecoverPPasswordFromStashedKey_block_invoke
+ ___block_descriptor_40_e8_32r_e61_v48?0"NSData"8"NSData"16"NSData"24"NSData"32"NSError"40l
+ ___block_descriptor_40_e8_32s_e23_v32?0q8q16"NSError"24l
+ ___block_descriptor_48_e8_32r40r_e27_v24?0"NSData"8"NSData"16l
+ ___block_descriptor_48_e8_32r40r_e72_v56?0"NSData"8"NSData"16"NSData"24"NSData"32"NSData"40"NSError"48l
+ ___block_descriptor_48_e8_32s40r_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e72_v56?0"NSData"8"NSData"16"NSData"24"NSData"32"NSData"40"NSError"48l
+ ___block_descriptor_56_e8_32r40r48r_e72_v56?0"NSData"8"NSData"16"NSData"24"NSData"32"NSData"40"NSError"48l
+ ___block_descriptor_56_e8_32s40r48r_e23_v32?0q8q16"NSError"24l
+ ___block_descriptor_64_e8_32r40r48r56r_e39_v32?0"NSData"8"NSData"16"NSError"24l
+ ___block_descriptor_64_e8_32s40r48r56r_e72_v56?0"NSData"8"NSData"16"NSData"24"NSData"32"NSData"40"NSError"48l
+ __block_literal_global.1113
+ __block_literal_global.199
+ __block_literal_global.218
+ __block_literal_global.264
+ __block_literal_global.304
+ __block_literal_global.366
+ __block_literal_global.379
+ __block_literal_global.387
+ __block_literal_global.439
+ __block_literal_global.442
+ __block_literal_global.828
+ __connectionPCSKeySyncing_block_invoke.437
+ __connectionPCSKeySyncing_block_invoke.440
+ _asn1_PCSBackupDBRv2Escrow
+ _asn1_PCSBackupDBRv2EscrowContents
+ _asn1_PCSBackupDBRv2EscrowContents_tag__57
+ _asn1_PCSBackupDBRv2EscrowContents_tag__58
+ _asn1_PCSBackupDBRv2Escrow_tag__50
+ _asn1_PCSBackupDBRv2Escrow_tag__51
+ _asn1_PCSBackupEscrowFDE
+ _asn1_PCSBackupEscrowFDEContents
+ _asn1_PCSBackupEscrowFDEContents_tag__67
+ _asn1_PCSBackupEscrowFDEContents_tag__68
+ _asn1_PCSBackupEscrowFDE_tag__63
+ _asn1_PCSBackupEscrowFDE_tag__64
+ _asn1_PCSBackupGuitarfishEscrowContents_tag__77
+ _asn1_PCSBackupGuitarfishEscrowContents_tag__78
+ _asn1_PCSBackupGuitarfishEscrow_tag__71
+ _asn1_PCSBackupGuitarfishEscrow_tag__72
+ _dbrCompleteRepairIdentities
+ _dbrCompleteValidateIdentities
+ _decode_PCSBackupDBRv2Escrow
+ _decode_PCSBackupDBRv2EscrowContents
+ _decode_PCSBackupEscrowFDE
+ _decode_PCSBackupEscrowFDEContents
+ _fail_if_no_password
+ _free_PCSBackupDBRv2Escrow
+ _free_PCSBackupDBRv2EscrowContents
+ _free_PCSBackupEscrowFDE
+ _free_PCSBackupEscrowFDEContents
+ _kPCSDBRKeychainSecurityDomain
+ _kPCSDBRKeychainWrappingKey
+ _kPCSDBRSecureBackupMetaIdMSPasswordGeneration
+ _kPCSDBRTelemetryFlags
+ _kPCSDBRTelemetryFlagsDict
+ _kPCSDBRTelemetryLocalPasswordVersion
+ _kPCSDBRTelemetryPrimaryAttemptsRemaining
+ _kPCSDBRTelemetryRecordPasswordVersion
+ _kPCSDBRTelemetryStatus
+ _kPCSSettingDBRWrappingKeyRecoveryFail
+ _kPCSiCloudServiceDBRName
+ _kPCSiCloudServiceFDEName
+ _kSecureBackupContainsFDEiCloudIdentityKey
+ _kSecureBackupDBRFDEKey
+ _kSecureBackupDBRKey
+ _kSecureBackupFDEMetadataKey
+ _kSecureBackupKeybagFDESHA256Key
+ _objc_msgSend$boolForKey:
+ _objc_msgSend$dbrStateForAltDSID:
+ _objc_msgSend$dbrStateForDSID:
+ _objc_msgSend$fdeSet
+ _objc_msgSend$passwordVersionForAccount:
+ _objc_msgSend$pdpStateValueForAccount:
+ _objc_msgSend$setFdeSet:
+ _objc_msgSend$setRecordTypeForReading:
+ _objc_msgSend$setupDBRIdentitiesWithParameters:complete:
+ applyOptions.cold.1
- GCC_except_table116
- GCC_except_table125
- GCC_except_table132
- GCC_except_table176
- GCC_except_table180
- GCC_except_table184
- GCC_except_table196
- GCC_except_table200
- GCC_except_table46
- GCC_except_table50
- GCC_except_table58
- GCC_except_table61
- GCC_except_table76
- GCC_except_table81
- GCC_except_table96
- PCSGuitarfishResetProtectedData.cold.10
- PCSGuitarfishResetProtectedData.cold.11
- PCSGuitarfishResetProtectedData.cold.12
- PCSGuitarfishResetProtectedData.cold.13
- PCSGuitarfishResetProtectedData.cold.14
- PCSGuitarfishResetProtectedData.cold.2
- PCSGuitarfishResetProtectedData.cold.3
- PCSGuitarfishResetProtectedData.cold.4
- PCSGuitarfishResetProtectedData.cold.5
- PCSGuitarfishResetProtectedData.cold.6
- PCSGuitarfishResetProtectedData.cold.7
- PCSGuitarfishResetProtectedData.cold.8
- PCSGuitarfishResetProtectedData.cold.9
- PCSGuitarfishSetupIdentitiesAndReturnRecoveryToken.cold.1
- PCSGuitarfishSetupIdentitiesAndReturnRecoveryToken.cold.2
- PCSGuitarfishSetupIdentitiesAndReturnRecoveryToken.cold.3
- PCSGuitarfishSetupIdentitiesAndReturnRecoveryToken.cold.4
- _OUTLINED_FUNCTION_15
- _PCSGuitarfishResetOnOTClique
- _PCSGuitarfishSetupIdentitiesAndReturnRecoveryToken
- __PCSAccountMigrateToiCDP_block_invoke.182
- __PCSCopyFromiCloudKeychain.cold.1
- __PCSEngineAddMissingCurrentPointers_block_invoke.820
- __PCSEngineAddMissingCurrentPointers_block_invoke.825
- __PCSEngineExtractKeys_block_invoke.547
- __PCSEngineExtractKeys_block_invoke.560
- __PCSEngineStepValidateLooseLeaves_block_invoke.659
- __PCSEngineStepValidateLooseLeaves_block_invoke.665
- __PCSEngineStepValidateRegistry_block_invoke.611
- __PCSEngineStoreHSM_block_invoke.707
- __PCSEngineStoreHSM_block_invoke.723
- __PCSEngineSynchronizeWithLocalstore_block_invoke.595
- __PCSEngineSynchronizeWithLocalstore_block_invoke.604
- __PCSEngineUnsetCurrentItems_block_invoke.931
- __PCSGuitarfishCreateSetupParameters_block_invoke.267
- __PCSGuitarfishCreateSetupParameters_block_invoke.268
- __PCSGuitarfishRepairIdentities_block_invoke.220
- __PCSGuitarfishRepairIdentities_block_invoke.221
- __PCSGuitarfishRepairIdentities_block_invoke.223
- __PCSGuitarfishRepairIdentities_block_invoke.227
- __PCSGuitarfishRepairIdentities_block_invoke.240
- __PCSGuitarfishRepairIdentities_block_invoke.242
- __PCSGuitarfishRepairIdentities_block_invoke.243
- __PCSGuitarfishSetupIdentities_block_invoke.286
- __PCSGuitarfishValidateIdentities_block_invoke.293
- __PCSGuitarfishValidateIdentities_block_invoke.294
- __PCSGuitarfishValidateIdentities_block_invoke.301
- __PCSGuitarfishValidateIdentities_block_invoke.307
- __PCSGuitarfishValidateIdentities_block_invoke.308
- __PCSGuitarfishValidateIdentities_block_invoke.320
- __PCSIdentityCopyExternalForm_block_invoke.281
- __PCSIdentitySetCreateAllManateeIdentities_block_invoke.194
- __PCSIdentitySetCreateManatee_block_invoke.190
- __PCSKeySyncingTriggerDaily_block_invoke.158
- __PCSStoreIniCloudKeychain.cold.1
- __PCSSyncKeyRegistryWithOptions_block_invoke.178
- __PCSUpdateIniCloudKeychain.cold.1
- ___PCSBackupGuitarfishGetRecoveredInnerBlobFromOuterBlobWithWrappingKey_block_invoke.33
- ___PCSGuitarfishSetupIdentitiesAndReturnRecoveryToken_block_invoke
- ____PCSDeleteGuitarfishTokenRecord_block_invoke.28
- ___block_descriptor_72_e8_32s40r48r56r64r_e35_v40?0Q8Q16"NSArray"24"NSError"32l
- __block_literal_global.1035
- __block_literal_global.181
- __block_literal_global.200
- __block_literal_global.245
- __block_literal_global.288
- __block_literal_global.340
- __block_literal_global.391
- __block_literal_global.394
- __block_literal_global.752
- __connectionPCSKeySyncing_block_invoke.389
- __connectionPCSKeySyncing_block_invoke.392
- _asn1_PCSBackupGuitarfishEscrowContents_tag__56
- _asn1_PCSBackupGuitarfishEscrowContents_tag__57
- _asn1_PCSBackupGuitarfishEscrow_tag__50
- _asn1_PCSBackupGuitarfishEscrow_tag__51
- _deleteRecord
- _kPCSEscrowServiceEscrowRecordNotFound
- _objc_msgSend$clearCliqueFromAccount:error:
- _objc_msgSend$initWithPCSMetrics:altDSID:flowID:deviceSessionID:eventName:testsAreEnabled:canSendMetrics:category:
- _objc_msgSend$performCKServerUnreadableDataRemoval:error:
- _objc_msgSend$resetProtectedData:idmsTargetContext:idmsCuttlefishPassword:notifyIdMS:error:
- _objc_msgSend$sendMetricWithEvent:success:error:
- _objc_msgSend$setAuthenticationAppleID:
- _objc_msgSend$setDeviceSessionID:
- _objc_msgSend$setFlowID:
- _objc_msgSend$setIsGuitarfish:
- _objc_msgSend$setPasswordEquivalentToken:
- _performStingrayRecovery
- performStingrayRecovery.cold.1
- performStingrayRecovery.cold.2
- performStingrayRecovery.cold.3

```
