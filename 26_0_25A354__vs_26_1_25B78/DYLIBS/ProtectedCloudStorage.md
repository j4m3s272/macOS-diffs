## ProtectedCloudStorage

> `/System/Library/PrivateFrameworks/ProtectedCloudStorage.framework/Versions/A/ProtectedCloudStorage`

```diff

-1188.0.11.0.0
-  __TEXT.__text: 0x67f74
+1188.40.17.0.0
+  __TEXT.__text: 0x63da8
   __TEXT.__auth_stubs: 0x1730
-  __TEXT.__objc_methlist: 0x1cbc
+  __TEXT.__objc_methlist: 0x1ccc
   __TEXT.__const: 0x3a8
-  __TEXT.__cstring: 0xd5fb
-  __TEXT.__oslogstring: 0x3876
-  __TEXT.__gcc_except_tab: 0x2cdc
+  __TEXT.__cstring: 0xd1c3
+  __TEXT.__oslogstring: 0x33d9
+  __TEXT.__gcc_except_tab: 0x2950
   __TEXT.__dlopen_cstrs: 0x214
-  __TEXT.__unwind_info: 0x1658
+  __TEXT.__unwind_info: 0x1618
   __TEXT.__objc_classname: 0x2fa
-  __TEXT.__objc_methname: 0x4a2f
+  __TEXT.__objc_methname: 0x4a29
   __TEXT.__objc_methtype: 0x1303
-  __TEXT.__objc_stubs: 0x3e40
+  __TEXT.__objc_stubs: 0x3e20
   __DATA_CONST.__got: 0x548
   __DATA_CONST.__const: 0x13b0
   __DATA_CONST.__objc_classlist: 0x110

   __DATA_CONST.__objc_arraydata: 0x4130
   __AUTH_CONST.__auth_got: 0xba8
   __AUTH_CONST.__auth_ptr: 0x60
-  __AUTH_CONST.__const: 0x2160
-  __AUTH_CONST.__cfstring: 0x17f00
+  __AUTH_CONST.__const: 0x2040
+  __AUTH_CONST.__cfstring: 0x17c80
   __AUTH_CONST.__objc_const: 0x33f8
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_arrayobj: 0x48
+  __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH.__objc_data: 0x230
   __AUTH.__data: 0x10
   __DATA.__objc_ivar: 0x260
-  __DATA.__data: 0x860
+  __DATA.__data: 0x858
   __DATA.__bss: 0x2c0
   __DATA.__common: 0x30
   __DATA_DIRTY.__objc_data: 0x870

   - /usr/lib/libheimdal-asn1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: D05C063E-65B6-3A1F-821E-BF38C02F0527
-  Functions: 1927
-  Symbols:   4292
+  UUID: 3CF60501-B724-3BC7-90A9-96B01792C366
+  Functions: 1906
+  Symbols:   4259
   CStrings:  0
 
Symbols:
+ -[PCSMigrationState recordTypeForReading]
+ GCC_except_table132
+ GCC_except_table176
+ GCC_except_table180
+ GCC_except_table184
+ GCC_except_table196
+ GCC_except_table200
+ PCSEngineEnsureClassicContent.cold.7
+ __PCSCopyFromiCloudKeychain.cold.1
+ __PCSEngineAddMissingCurrentPointers_block_invoke.820
+ __PCSEngineAddMissingCurrentPointers_block_invoke.825
+ __PCSEngineExtractKeys_block_invoke.547
+ __PCSEngineExtractKeys_block_invoke.560
+ __PCSEngineStepValidateLooseLeaves_block_invoke.659
+ __PCSEngineStepValidateLooseLeaves_block_invoke.665
+ __PCSEngineStepValidateRegistry_block_invoke.611
+ __PCSEngineStoreHSM_block_invoke.707
+ __PCSEngineSynchronizeWithLocalstore_block_invoke.595
+ __PCSEngineSynchronizeWithLocalstore_block_invoke.604
+ __PCSEngineUnsetCurrentItems_block_invoke.931
+ __PCSStoreIniCloudKeychain.cold.1
+ __PCSUpdateIniCloudKeychain.cold.1
+ ____PCSDeleteGuitarfishTokenRecord_block_invoke.28
+ __block_literal_global.1035
+ __block_literal_global.752
+ _objc_msgSend$recordTypeForReading
+ checkData.cold.1
+ checkData.cold.2
+ checkData.cold.3
- GCC_except_table117
- GCC_except_table124
- GCC_except_table147
- GCC_except_table195
- GCC_except_table203
- GCC_except_table207
- GCC_except_table219
- GCC_except_table223
- PCSEngineExtractKeys.cold.7
- PCSEngineExtractKeys.cold.8
- PCSEngineStoreHSM.cold.4
- PCSEngineStoreRTHSM.cold.1
- PCSEngineStoreRTHSM.cold.2
- PCSEngineStoreRTHSM.cold.3
- _OUTLINED_FUNCTION_16
- __PCSCopyHSMData.cold.2
- __PCSEngineAddMissingCurrentPointers_block_invoke.837
- __PCSEngineAddMissingCurrentPointers_block_invoke.842
- __PCSEngineExtractKeys_block_invoke.557
- __PCSEngineExtractKeys_block_invoke.564
- __PCSEngineExtractKeys_block_invoke.577
- __PCSEngineStepValidateLooseLeaves_block_invoke.676
- __PCSEngineStepValidateLooseLeaves_block_invoke.682
- __PCSEngineStepValidateRegistry_block_invoke.628
- __PCSEngineStoreHSM_block_invoke.706
- __PCSEngineStoreHSM_block_invoke.706.cold.1
- __PCSEngineStoreHSM_block_invoke.713
- __PCSEngineStoreHSM_block_invoke.739
- __PCSEngineStoreHSM_block_invoke.760
- __PCSEngineStoreHSM_block_invoke.760.cold.1
- __PCSEngineStoreRTHSM_block_invoke.792
- __PCSEngineStoreRTHSM_block_invoke.cold.1
- __PCSEngineSynchronizeWithLocalstore_block_invoke.612
- __PCSEngineSynchronizeWithLocalstore_block_invoke.621
- __PCSEngineUnsetCurrentItems_block_invoke.948
- __PCSIdentityGuitarfishOptionsToMetadata
- __PCSMigrationRecoverPPasswordFromStashedKey
- __PCSMigrationStateIsGuitarfish
- ___PCSEngineStoreHSM_block_invoke
- ___PCSEngineStoreHSM_block_invoke_2
- ___PCSEngineStoreRTHSM_block_invoke
- ___PCSIdentityOptionsToMetaMapping
- ___PCSMigrationRecoverPPasswordFromStashedKey_block_invoke.521
- ___PCSMigrationRecoverPPasswordFromStashedKey_block_invoke.521.cold.1
- ____PCSDeleteGuitarfishTokenRecord_block_invoke.35
- ____PCSMigrationRecoverPPasswordFromStashedKey_block_invoke
- ___block_descriptor_48_e8_32r_e39_v32?0"NSData"8"NSData"16"NSError"24l
- ___block_descriptor_48_e8_32s40r_e28_v24?0"NSData"8"NSError"16l
- ___block_descriptor_56_e8_32r40r_e62_v48?0"NSData"8"NSArray"16"NSData"24"NSData"32"NSError"40l
- ___block_descriptor_56_e8_32s40s48s_e20_v16?0^{__CFError=}8l
- ___block_descriptor_64_e8_32r40r48r_e62_v48?0"NSData"8"NSArray"16"NSData"24"NSData"32"NSError"40l
- ___block_descriptor_64_e8_32s40s48r56r_e61_v48?0"NSData"8"NSData"16"NSData"24"NSData"32"NSError"40l
- ___copy_helper_block_e8_32s40s48r56r
- __block_literal_global.1052
- __block_literal_global.768
- _kPCSServiceGuitarfishName
- _objc_msgSend$boolOption:
- _objc_msgSend$passwordVersionForAccount:
- applyOptions.cold.1

```
