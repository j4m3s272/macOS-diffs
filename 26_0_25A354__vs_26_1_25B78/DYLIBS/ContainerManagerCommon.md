## ContainerManagerCommon

> `/System/Library/PrivateFrameworks/ContainerManagerCommon.framework/Versions/A/ContainerManagerCommon`

```diff

-725.0.13.0.0
-  __TEXT.__text: 0xeb7d8
-  __TEXT.__auth_stubs: 0x1ea0
-  __TEXT.__objc_methlist: 0x9fc4
-  __TEXT.__const: 0xcd8
-  __TEXT.__swift5_typeref: 0x390
-  __TEXT.__oslogstring: 0xc335
-  __TEXT.__cstring: 0x970d
-  __TEXT.__constg_swiftt: 0x330
-  __TEXT.__swift5_reflstr: 0x164
-  __TEXT.__swift5_fieldmd: 0x1d8
-  __TEXT.__swift5_builtin: 0xb4
+725.40.12.0.0
+  __TEXT.__text: 0xf123c
+  __TEXT.__auth_stubs: 0x1f70
+  __TEXT.__objc_methlist: 0xa0bc
+  __TEXT.__const: 0x11b0
+  __TEXT.__swift5_typeref: 0x5b7
+  __TEXT.__oslogstring: 0xc4ba
+  __TEXT.__cstring: 0x9ff2
+  __TEXT.__constg_swiftt: 0x5a8
+  __TEXT.__swift5_reflstr: 0x38a
+  __TEXT.__swift5_fieldmd: 0x420
+  __TEXT.__swift5_builtin: 0xdc
   __TEXT.__swift5_assocty: 0x138
-  __TEXT.__swift5_proto: 0x78
-  __TEXT.__swift5_types: 0x60
-  __TEXT.__swift5_capture: 0x20
-  __TEXT.__swift5_protos: 0x4
+  __TEXT.__swift5_proto: 0xa8
+  __TEXT.__swift5_types: 0x88
+  __TEXT.__swift5_mpenum: 0x10
+  __TEXT.__swift5_capture: 0x48
+  __TEXT.__swift5_protos: 0x18
   __TEXT.__gcc_except_tab: 0x27a0
   __TEXT.__ustring: 0x16c
-  __TEXT.__unwind_info: 0x1f50
-  __TEXT.__eh_frame: 0x160
-  __TEXT.__objc_classname: 0x1d58
-  __TEXT.__objc_methname: 0x12ae1
-  __TEXT.__objc_methtype: 0x40bd
-  __TEXT.__objc_stubs: 0xafe0
-  __DATA_CONST.__got: 0x370
-  __DATA_CONST.__const: 0x468
-  __DATA_CONST.__objc_classlist: 0x598
+  __TEXT.__unwind_info: 0x2090
+  __TEXT.__eh_frame: 0x4a0
+  __TEXT.__objc_classname: 0x1d72
+  __TEXT.__objc_methname: 0x12d36
+  __TEXT.__objc_methtype: 0x4172
+  __TEXT.__objc_stubs: 0xb0c0
+  __DATA_CONST.__got: 0x3a0
+  __DATA_CONST.__const: 0x450
+  __DATA_CONST.__objc_classlist: 0x5a8
   __DATA_CONST.__objc_catlist: 0x28
-  __DATA_CONST.__objc_protolist: 0x498
+  __DATA_CONST.__objc_protolist: 0x4a0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3350
+  __DATA_CONST.__objc_selrefs: 0x33b0
   __DATA_CONST.__objc_protorefs: 0x78
   __DATA_CONST.__objc_superrefs: 0x4d0
-  __DATA_CONST.__objc_arraydata: 0x378
-  __AUTH_CONST.__auth_got: 0xf60
-  __AUTH_CONST.__auth_ptr: 0x208
-  __AUTH_CONST.__const: 0x2320
-  __AUTH_CONST.__cfstring: 0x4d00
-  __AUTH_CONST.__objc_const: 0x15b30
+  __DATA_CONST.__objc_arraydata: 0x3a0
+  __AUTH_CONST.__auth_got: 0xfc8
+  __AUTH_CONST.__auth_ptr: 0x288
+  __AUTH_CONST.__const: 0x2850
+  __AUTH_CONST.__cfstring: 0x4e00
+  __AUTH_CONST.__objc_const: 0x15d70
   __AUTH_CONST.__objc_dictobj: 0x3c0
-  __AUTH_CONST.__objc_intobj: 0x1440
-  __AUTH_CONST.__objc_arrayobj: 0xa8
-  __AUTH.__objc_data: 0x950
-  __AUTH.__data: 0x80
-  __DATA.__objc_ivar: 0xb90
-  __DATA.__data: 0x3780
+  __AUTH_CONST.__objc_intobj: 0x14b8
+  __AUTH_CONST.__objc_arrayobj: 0xc0
+  __AUTH.__objc_data: 0xa60
+  __AUTH.__data: 0x170
+  __DATA.__objc_ivar: 0xba0
+  __DATA.__data: 0x38b8
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0xca0
+  __DATA.__bss: 0xed0
+  __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x3070
-  __DATA_DIRTY.__data: 0x1a0
+  __DATA_DIRTY.__data: 0x130
   __DATA_DIRTY.__bss: 0x568
   __DATA_DIRTY.__common: 0x30
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftSystem.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 62EC0E2E-0BBC-32A2-95DA-C319A3D2EF0C
-  Functions: 3262
-  Symbols:   8229
+  UUID: 4696EB4B-CC21-3FB3-9622-B5EF61710C3F
+  Functions: 3372
+  Symbols:   8312
   CStrings:  0
 
Symbols:
+ +[MCMContainerClassPath _inLibraryRepairBlock_createURLIfNecessary:mode:owner:dataProtectionClass:quarantine:exists:error:]
+ -[MCMContainerClassPath _createURLIfNecessary:mode:owner:dataProtectionClass:quarantine:error:]
+ -[MCMContainerPath _createURLIfNecessary:mode:owner:dataProtectionClass:quarantine:exists:error:]
+ -[MCMContainerPath createIfNecessaryWithDataProtectionClass:quarantine:error:]
+ -[MCMContainerSchema _actionsFromVersion:toTargetVersion:context:error:]
+ -[MCMContainerSchema _interpolationReplacementsWithError:]
+ -[MCMContainerSchemaActionBase fmDir]
+ -[MCMContainerSchemaActionBase fmQuarantine]
+ -[MCMContainerSchemaActionBase setFmDir:]
+ -[MCMContainerSchemaActionBase setFmQuarantine:]
+ -[MCMFileManager fsMinimallySanitizedStringFromString:]
+ -[MCMFileManager quarantineNeededForDirectoryURL:]
+ -[MCMFileManager quarantineURL:identifier:error:]
+ -[MCMGlobalConfiguration csIdentifier]
+ -[MCMMigrationStatus clearMigrationCompleteForType:]
+ -[MCMMigrationStatus initWithFileURL:]
+ -[MCMUserIdentity kernelPersonaType]
+ GCC_except_table1027
+ GCC_except_table1036
+ GCC_except_table1042
+ GCC_except_table1080
+ GCC_except_table1081
+ GCC_except_table1096
+ GCC_except_table1100
+ GCC_except_table1109
+ GCC_except_table1113
+ GCC_except_table1117
+ GCC_except_table1119
+ GCC_except_table1125
+ GCC_except_table1127
+ GCC_except_table1129
+ GCC_except_table1137
+ GCC_except_table1140
+ GCC_except_table1142
+ GCC_except_table1152
+ GCC_except_table1168
+ GCC_except_table1178
+ GCC_except_table1183
+ GCC_except_table1189
+ GCC_except_table1191
+ GCC_except_table1243
+ GCC_except_table1253
+ GCC_except_table1284
+ GCC_except_table1334
+ GCC_except_table1338
+ GCC_except_table1339
+ GCC_except_table1543
+ GCC_except_table1592
+ GCC_except_table1678
+ GCC_except_table1815
+ GCC_except_table1853
+ GCC_except_table1865
+ GCC_except_table1904
+ GCC_except_table1910
+ GCC_except_table1982
+ GCC_except_table1985
+ GCC_except_table2098
+ GCC_except_table2244
+ GCC_except_table2261
+ GCC_except_table2262
+ GCC_except_table2340
+ GCC_except_table2386
+ GCC_except_table2401
+ GCC_except_table2461
+ GCC_except_table2473
+ GCC_except_table2533
+ GCC_except_table2545
+ GCC_except_table2570
+ GCC_except_table2613
+ GCC_except_table2617
+ GCC_except_table2620
+ GCC_except_table2624
+ GCC_except_table2684
+ GCC_except_table2777
+ GCC_except_table2823
+ GCC_except_table2826
+ GCC_except_table2897
+ GCC_except_table405
+ GCC_except_table688
+ GCC_except_table689
+ GCC_except_table763
+ GCC_except_table774
+ GCC_except_table897
+ GCC_except_table942
+ GCC_except_table971
+ GCC_except_table975
+ GCC_except_table986
+ OBJC_IVAR_$_MCMContainerSchemaActionBase._fmDir
+ OBJC_IVAR_$_MCMContainerSchemaActionBase._fmQuarantine
+ OBJC_IVAR_$_MCMGlobalConfiguration._csIdentifier
+ OBJC_IVAR_$_MCMUserIdentity._kernelPersonaType
+ _MCMPersonasAreSupported
+ _MCMUserMigrationTypeRepairTmpDir
+ _OBJC_$_PROP_LIST_MCMContainerPath.194
+ _OBJC_$_PROP_LIST_MCMGlobalConfiguration.204
+ _OBJC_CLASS_$__TtC22ContainerManagerCommon27MCMAnalyticsDatabaseWrapper
+ _OBJC_CLASS_$__TtCs12_SwiftObject
+ _OBJC_METACLASS_$__TtC22ContainerManagerCommon27MCMAnalyticsDatabaseWrapper
+ _OBJC_METACLASS_$__TtCs12_SwiftObject
+ _PROTOCOLS_MCMAnalytics.11
+ __49-[MCMFileManager quarantineURL:identifier:error:]_block_invoke.604
+ __49-[MCMFileManager quarantineURL:identifier:error:]_block_invoke.610
+ __49-[MCMFileManager quarantineURL:identifier:error:]_block_invoke.616
+ __52-[MCMContainerSchemaActionBase backupFileURL:error:]_block_invoke.142
+ __52-[MCMContainerSchemaActionBase backupFileURL:error:]_block_invoke.148
+ __52-[MCMContainerSchemaActionBase backupFileURL:error:]_block_invoke.154
+ __52-[MCMContainerSchemaActionBase backupFileURL:error:]_block_invoke.162
+ __55-[MCMFileManager _fixPOSIXPermsOnFD:FTSENT:stat:error:]_block_invoke.682
+ __71+[MCMContainerSchemaActionBase actionWithName:arguments:context:error:]_block_invoke.122
+ __71+[MCMContainerSchemaActionBase actionWithName:arguments:context:error:]_block_invoke.128
+ __73-[MCMContainerSchemaActionBase makedirAtURL:followTerminalSymlink:error:]_block_invoke.176
+ __73-[MCMContainerSchemaActionBase makedirAtURL:followTerminalSymlink:error:]_block_invoke.184
+ __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.647
+ __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.653
+ __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.659
+ __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.665
+ __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.671
+ __Block_byref_object_copy_.1157
+ __Block_byref_object_copy_.11603
+ __Block_byref_object_copy_.12218
+ __Block_byref_object_copy_.12620
+ __Block_byref_object_copy_.12985
+ __Block_byref_object_copy_.13162
+ __Block_byref_object_copy_.14069
+ __Block_byref_object_copy_.14395
+ __Block_byref_object_copy_.14650
+ __Block_byref_object_copy_.3280
+ __Block_byref_object_copy_.3956
+ __Block_byref_object_copy_.4350
+ __Block_byref_object_copy_.5073
+ __Block_byref_object_copy_.5355
+ __Block_byref_object_copy_.7186
+ __Block_byref_object_copy_.7707
+ __Block_byref_object_copy_.8815
+ __Block_byref_object_copy_.8998
+ __Block_byref_object_copy_.9048
+ __Block_byref_object_copy_.9509
+ __Block_byref_object_copy_.9740
+ __Block_byref_object_dispose_.1158
+ __Block_byref_object_dispose_.11604
+ __Block_byref_object_dispose_.12219
+ __Block_byref_object_dispose_.12621
+ __Block_byref_object_dispose_.12986
+ __Block_byref_object_dispose_.13163
+ __Block_byref_object_dispose_.14070
+ __Block_byref_object_dispose_.14396
+ __Block_byref_object_dispose_.14651
+ __Block_byref_object_dispose_.3281
+ __Block_byref_object_dispose_.3957
+ __Block_byref_object_dispose_.4351
+ __Block_byref_object_dispose_.5074
+ __Block_byref_object_dispose_.5356
+ __Block_byref_object_dispose_.7187
+ __Block_byref_object_dispose_.7708
+ __Block_byref_object_dispose_.8816
+ __Block_byref_object_dispose_.8999
+ __Block_byref_object_dispose_.9049
+ __Block_byref_object_dispose_.9510
+ __Block_byref_object_dispose_.9741
+ __DATA__TtC22ContainerManagerCommon20MCMAnalyticsDatabase
+ __DATA__TtC22ContainerManagerCommon27MCMAnalyticsDatabaseWrapper
+ __INSTANCE_METHODS__TtC22ContainerManagerCommon27MCMAnalyticsDatabaseWrapper
+ __IVARS__TtC22ContainerManagerCommon20MCMAnalyticsDatabase
+ __IVARS__TtC22ContainerManagerCommon27MCMAnalyticsDatabaseWrapper
+ __METACLASS_DATA__TtC22ContainerManagerCommon20MCMAnalyticsDatabase
+ __METACLASS_DATA__TtC22ContainerManagerCommon27MCMAnalyticsDatabaseWrapper
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_MCMFileManagerQuarantines
+ __OBJC_$_PROTOCOL_METHOD_TYPES_MCMFileManagerQuarantines
+ __OBJC_LABEL_PROTOCOL_$_MCMFileManagerQuarantines
+ __OBJC_PROTOCOL_$_MCMFileManagerQuarantines
+ ___49-[MCMFileManager quarantineURL:identifier:error:]_block_invoke
+ ___95-[MCMContainerClassPath _createURLIfNecessary:mode:owner:dataProtectionClass:quarantine:error:]_block_invoke
+ ___97-[MCMContainerPath _createURLIfNecessary:mode:owner:dataProtectionClass:quarantine:exists:error:]_block_invoke
+ ___block_descriptor_55_e8_32s40s_e19_B24?0"NSURL"8^16l
+ ___block_descriptor_63_e8_32s40s48r_e19_B24?0"NSURL"8^16l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_memcpy16_8
+ ___swift_memcpy5_4
+ ___swift_memcpy96_8
+ __block_literal_global.10646
+ __block_literal_global.11646
+ __block_literal_global.11852
+ __block_literal_global.12.11644
+ __block_literal_global.1261
+ __block_literal_global.12629
+ __block_literal_global.12979
+ __block_literal_global.1323
+ __block_literal_global.13440
+ __block_literal_global.13674
+ __block_literal_global.14387
+ __block_literal_global.14479
+ __block_literal_global.14499
+ __block_literal_global.1830
+ __block_literal_global.2637
+ __block_literal_global.5049
+ __block_literal_global.5403
+ __block_literal_global.64
+ __block_literal_global.6574
+ __block_literal_global.7079
+ __block_literal_global.7613
+ __block_literal_global.8445
+ __block_literal_global.9174
+ __block_literal_global.9266
+ __qtn_error
+ __swift_stdlib_bridgeErrorToNSError
+ _container_codesign_get_current_identifier
+ _gCMQuarantineSeam
+ _objc_msgSend$_actionsFromVersion:toTargetVersion:context:error:
+ _objc_msgSend$_createURLIfNecessary:mode:owner:dataProtectionClass:quarantine:error:
+ _objc_msgSend$_createURLIfNecessary:mode:owner:dataProtectionClass:quarantine:exists:error:
+ _objc_msgSend$_inLibraryRepairBlock_createURLIfNecessary:mode:owner:dataProtectionClass:quarantine:exists:error:
+ _objc_msgSend$_interpolationReplacementsWithError:
+ _objc_msgSend$createIfNecessaryWithDataProtectionClass:quarantine:error:
+ _objc_msgSend$csIdentifier
+ _objc_msgSend$fmQuarantine
+ _objc_msgSend$fsMinimallySanitizedStringFromString:
+ _objc_msgSend$kernelPersonaType
+ _objc_msgSend$pathExtension
+ _objc_msgSend$quarantineNeededForDirectoryURL:
+ _objc_msgSend$quarantineURL:identifier:error:
+ _objc_msgSend$recordAmbiguousPersonaRequestWithIdentifier:proxiedIdentifier:proximateIdentifier:explicitPersonaType:legacyPersonaPolicy:propagationFailed:containerClass:
+ _sqlite3_bind_null
+ _sqlite3_clear_bindings
+ _sqlite3_close_v2
+ _sqlite3_prepare_v3
+ _sqlite3_reset
+ _swift_deallocClassInstance
+ _swift_deallocPartialClassInstance
+ _swift_getDynamicType
+ _swift_getMetatypeMetadata
+ _swift_getSingletonMetadata
+ _swift_updateClassMetadata2
+ _symbolic $s22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV18StatementIsOneShotP
+ _symbolic $s22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV18StatementProvidingP
+ _symbolic $s22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV20StatementIsMultistepP
+ _symbolic $s22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV24StatementHasTextBindingsP
+ _symbolic $s22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV27StatementHasIntegerBindingsP
+ _symbolic B0
+ _symbolic So8NSObjectC
+ _symbolic _____ 22ContainerManagerCommon20MCMAnalyticsDatabaseC
+ _symbolic _____ 22ContainerManagerCommon20MCMAnalyticsDatabaseC0E5ErrorO
+ _symbolic _____ 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV
+ _symbolic _____ 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV14StatementErrorO
+ _symbolic _____ 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV16AmbiguousPersonaV
+ _symbolic _____ 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV22AmbiguousPersonaSchemaV
+ _symbolic _____ 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV8SettingsV
+ _symbolic _____ 22ContainerManagerCommon27MCMAnalyticsDatabaseWrapperC
+ _symbolic _____ 6System8FilePathV
+ _symbolic _____ So12MCMAnalyticsC22ContainerManagerCommonE13AppGroupEventV
+ _symbolic _____ So12MCMAnalyticsC22ContainerManagerCommonE21AmbiguousPersonaEventV
+ _symbolic _____ s13OpaquePointerV
+ _symbolic _____ s5Int32V
+ _symbolic _____Sg 22ContainerManagerCommon20MCMAnalyticsDatabaseC
+ _symbolic _____m 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV22AmbiguousPersonaSchemaV
+ _symbolic _____m 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV8SettingsV
+ _time
+ _type_layout_string 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV
+ _type_layout_string 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV16AmbiguousPersonaV
+ _type_layout_string 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV22AmbiguousPersonaSchemaV
+ _type_layout_string 22ContainerManagerCommon20MCMAnalyticsDatabaseC10StatementsV8SettingsV
+ _type_layout_string So12MCMAnalyticsC22ContainerManagerCommonE13AppGroupEventV
+ _type_layout_string So12MCMAnalyticsC22ContainerManagerCommonE21AmbiguousPersonaEventV
+ block_copy_helper.15
+ block_copy_helper.4
+ block_descriptor.17
+ block_descriptor.6
+ block_destroy_helper.16
+ block_destroy_helper.5
+ defaultManager.onceToken.9162
+ sharedInstance.onceToken.10048
- +[MCMContainerClassPath _inLibraryRepairBlock_createURLIfNecessary:mode:owner:dataProtectionClass:exists:error:]
- -[MCMContainerClassPath _createURLIfNecessary:mode:owner:dataProtectionClass:error:]
- -[MCMContainerPath _createURLIfNecessary:mode:owner:dataProtectionClass:exists:error:]
- -[MCMContainerPath createIfNecessaryWithDataProtectionClass:error:]
- -[MCMContainerSchema _actionsFromVersion:toTargetVersion:context:]
- -[MCMContainerSchema _interpolationReplacements]
- GCC_except_table1020
- GCC_except_table1029
- GCC_except_table1035
- GCC_except_table1073
- GCC_except_table1074
- GCC_except_table1086
- GCC_except_table1089
- GCC_except_table1099
- GCC_except_table1102
- GCC_except_table1108
- GCC_except_table1110
- GCC_except_table1112
- GCC_except_table1118
- GCC_except_table1120
- GCC_except_table1130
- GCC_except_table1133
- GCC_except_table1135
- GCC_except_table1145
- GCC_except_table1161
- GCC_except_table1171
- GCC_except_table1176
- GCC_except_table1182
- GCC_except_table1184
- GCC_except_table1236
- GCC_except_table1246
- GCC_except_table1277
- GCC_except_table1325
- GCC_except_table1327
- GCC_except_table1331
- GCC_except_table1530
- GCC_except_table1579
- GCC_except_table1665
- GCC_except_table1802
- GCC_except_table1840
- GCC_except_table1852
- GCC_except_table1890
- GCC_except_table1896
- GCC_except_table1968
- GCC_except_table1971
- GCC_except_table2084
- GCC_except_table2230
- GCC_except_table2247
- GCC_except_table2248
- GCC_except_table2324
- GCC_except_table2370
- GCC_except_table2385
- GCC_except_table2445
- GCC_except_table2457
- GCC_except_table2517
- GCC_except_table2529
- GCC_except_table2554
- GCC_except_table2597
- GCC_except_table2601
- GCC_except_table2604
- GCC_except_table2608
- GCC_except_table2668
- GCC_except_table2761
- GCC_except_table2807
- GCC_except_table2810
- GCC_except_table2881
- GCC_except_table399
- GCC_except_table681
- GCC_except_table682
- GCC_except_table756
- GCC_except_table767
- GCC_except_table890
- GCC_except_table935
- GCC_except_table964
- GCC_except_table968
- GCC_except_table979
- _OBJC_$_PROP_LIST_MCMContainerPath.193
- _OBJC_$_PROP_LIST_MCMGlobalConfiguration.196
- _PROTOCOLS_MCMAnalytics.3
- __52-[MCMContainerSchemaActionBase backupFileURL:error:]_block_invoke.141
- __52-[MCMContainerSchemaActionBase backupFileURL:error:]_block_invoke.147
- __52-[MCMContainerSchemaActionBase backupFileURL:error:]_block_invoke.153
- __52-[MCMContainerSchemaActionBase backupFileURL:error:]_block_invoke.161
- __55-[MCMFileManager _fixPOSIXPermsOnFD:FTSENT:stat:error:]_block_invoke.644
- __71+[MCMContainerSchemaActionBase actionWithName:arguments:context:error:]_block_invoke.121
- __71+[MCMContainerSchemaActionBase actionWithName:arguments:context:error:]_block_invoke.127
- __73-[MCMContainerSchemaActionBase makedirAtURL:followTerminalSymlink:error:]_block_invoke.178
- __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.609
- __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.615
- __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.621
- __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.627
- __91-[MCMFileManager _fixACLOnFD:removeACLFilesec:denyDeleteFilesec:denyDeleteText:path:error:]_block_invoke.633
- __Block_byref_object_copy_.1151
- __Block_byref_object_copy_.11577
- __Block_byref_object_copy_.12182
- __Block_byref_object_copy_.12576
- __Block_byref_object_copy_.12944
- __Block_byref_object_copy_.13123
- __Block_byref_object_copy_.14027
- __Block_byref_object_copy_.14354
- __Block_byref_object_copy_.14609
- __Block_byref_object_copy_.3273
- __Block_byref_object_copy_.3944
- __Block_byref_object_copy_.4337
- __Block_byref_object_copy_.5063
- __Block_byref_object_copy_.5345
- __Block_byref_object_copy_.7164
- __Block_byref_object_copy_.7686
- __Block_byref_object_copy_.8793
- __Block_byref_object_copy_.8976
- __Block_byref_object_copy_.9026
- __Block_byref_object_copy_.9487
- __Block_byref_object_copy_.9717
- __Block_byref_object_dispose_.1152
- __Block_byref_object_dispose_.11578
- __Block_byref_object_dispose_.12183
- __Block_byref_object_dispose_.12577
- __Block_byref_object_dispose_.12945
- __Block_byref_object_dispose_.13124
- __Block_byref_object_dispose_.14028
- __Block_byref_object_dispose_.14355
- __Block_byref_object_dispose_.14610
- __Block_byref_object_dispose_.3274
- __Block_byref_object_dispose_.3945
- __Block_byref_object_dispose_.4338
- __Block_byref_object_dispose_.5064
- __Block_byref_object_dispose_.5346
- __Block_byref_object_dispose_.7165
- __Block_byref_object_dispose_.7687
- __Block_byref_object_dispose_.8794
- __Block_byref_object_dispose_.8977
- __Block_byref_object_dispose_.9027
- __Block_byref_object_dispose_.9488
- __Block_byref_object_dispose_.9718
- ___30-[MCMCommandCrashTest execute]_block_invoke
- ___84-[MCMContainerClassPath _createURLIfNecessary:mode:owner:dataProtectionClass:error:]_block_invoke
- ___86-[MCMContainerPath _createURLIfNecessary:mode:owner:dataProtectionClass:exists:error:]_block_invoke
- ___block_descriptor_32_e12_v24?0^v8Q16l
- ___block_descriptor_54_e8_32s40s_e19_B24?0"NSURL"8^16l
- ___block_descriptor_62_e8_32s40s48r_e19_B24?0"NSURL"8^16l
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.10621
- __block_literal_global.11620
- __block_literal_global.11819
- __block_literal_global.12.11618
- __block_literal_global.1256
- __block_literal_global.12585
- __block_literal_global.12938
- __block_literal_global.1318
- __block_literal_global.13401
- __block_literal_global.1343
- __block_literal_global.13632
- __block_literal_global.14346
- __block_literal_global.14438
- __block_literal_global.14458
- __block_literal_global.1813
- __block_literal_global.2616
- __block_literal_global.5039
- __block_literal_global.5393
- __block_literal_global.61
- __block_literal_global.6552
- __block_literal_global.7057
- __block_literal_global.7591
- __block_literal_global.8424
- __block_literal_global.9152
- __block_literal_global.9244
- _chown
- _container_codesign_copy_current_identifier
- _dirfd
- _getegid
- _mkdir
- _mkpath_np
- _objc_msgSend$_actionsFromVersion:toTargetVersion:context:
- _objc_msgSend$_createURLIfNecessary:mode:owner:dataProtectionClass:error:
- _objc_msgSend$_createURLIfNecessary:mode:owner:dataProtectionClass:exists:error:
- _objc_msgSend$_inLibraryRepairBlock_createURLIfNecessary:mode:owner:dataProtectionClass:exists:error:
- _objc_msgSend$_interpolationReplacements
- _objc_msgSend$createIfNecessaryWithDataProtectionClass:error:
- _objc_msgSend$initWithBytesNoCopy:length:encoding:deallocator:
- _objectdestroyTm
- _symbolic _____ So12MCMAnalyticsC22ContainerManagerCommonE13AppGroupEvent33_99B0A2C63C90E9410251F74CFD176766LLV
- _type_layout_string So12MCMAnalyticsC22ContainerManagerCommonE13AppGroupEvent33_99B0A2C63C90E9410251F74CFD176766LLV
- block_copy_helper.7
- block_descriptor.9
- block_destroy_helper.8
- defaultManager.onceToken.9140
- sharedInstance.onceToken.10023

```
