## LaunchServices

> `/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/LaunchServices.framework/Versions/A/LaunchServices`

```diff

-1444.1.4.200.0
-  __TEXT.__text: 0x23babc
-  __TEXT.__auth_stubs: 0x3c60
-  __TEXT.__objc_methlist: 0xda74
+1444.2.11.200.0
+  __TEXT.__text: 0x23d42c
+  __TEXT.__auth_stubs: 0x3c90
+  __TEXT.__objc_methlist: 0xdad4
   __TEXT.__const: 0xa38
-  __TEXT.__cstring: 0x2f131
-  __TEXT.__oslogstring: 0x1ecd2
-  __TEXT.__gcc_except_tab: 0x32238
+  __TEXT.__cstring: 0x2f360
+  __TEXT.__oslogstring: 0x1ee65
+  __TEXT.__gcc_except_tab: 0x324f4
   __TEXT.__ustring: 0x1be
   __TEXT.__dof_LSFSNode: 0x2b6
-  __TEXT.__unwind_info: 0xcf08
+  __TEXT.__unwind_info: 0xcff8
   __TEXT.__eh_frame: 0x60
   __TEXT.__objc_classname: 0x1f89
-  __TEXT.__objc_methname: 0x1eaf1
-  __TEXT.__objc_methtype: 0xa2a6
-  __TEXT.__objc_stubs: 0x11080
+  __TEXT.__objc_methname: 0x1ec99
+  __TEXT.__objc_methtype: 0xa36d
+  __TEXT.__objc_stubs: 0x110c0
   __DATA_CONST.__got: 0xd30
-  __DATA_CONST.__const: 0x3b48
+  __DATA_CONST.__const: 0x3b68
   __DATA_CONST.__objc_classlist: 0x6b0
   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0x150
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6808
+  __DATA_CONST.__objc_selrefs: 0x6830
   __DATA_CONST.__objc_protorefs: 0x98
   __DATA_CONST.__objc_superrefs: 0x568
   __DATA_CONST.__objc_arraydata: 0x220
-  __AUTH_CONST.__auth_got: 0x1e48
+  __AUTH_CONST.__auth_got: 0x1e60
   __AUTH_CONST.__auth_ptr: 0x68
-  __AUTH_CONST.__const: 0x9df0
-  __AUTH_CONST.__cfstring: 0x1c720
-  __AUTH_CONST.__objc_const: 0x14170
-  __AUTH_CONST.__objc_intobj: 0x768
+  __AUTH_CONST.__const: 0x9e20
+  __AUTH_CONST.__cfstring: 0x1c820
+  __AUTH_CONST.__objc_const: 0x141d0
+  __AUTH_CONST.__objc_intobj: 0x780
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH.__objc_data: 0x3110
   __AUTH.__data: 0x240
-  __DATA.__objc_ivar: 0xb40
+  __DATA.__objc_ivar: 0xb48
   __DATA.__data: 0x12e0
   __DATA.__bss: 0x17c0
   __DATA.__common: 0x5

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/system/libxpc.dylib
-  UUID: DA6825F5-2792-3F79-93E4-6669C93302AA
-  Functions: 10231
-  Symbols:   22591
+  UUID: 46F0A865-E5E3-334B-9761-7693EA7E1902
+  Functions: 10256
+  Symbols:   22650
   CStrings:  0
 
Symbols:
+ +[_LSStringLocalizer(Private) addContextualUsageDescriptionValuesToLocalizedKeys:fromInfoDictionary:]
+ -[LSApplicationRestrictionsManager isRatingAllowed:forBundleIdentifier:]
+ -[LSApplicationWorkspaceRemoteObserver applicationsDidUpdateMetadata:]
+ -[LSBundleRecord _LSRecord_resolve__contextualFeatureUsageDescriptions]
+ -[LSBundleRecord _contextualFeatureUsageDescriptionLocStrRecordForFeature:contextKey:]
+ -[LSBundleRecord _contextualFeatureUsageDescriptionMapKeyForFeature:contextKey:]
+ -[LSBundleRecord _contextualFeatureUsageDescriptionsWithContext:tableID:unitID:unitBytes:]
+ -[LSBundleRecord _contextualFeatureUsageDescriptions]
+ -[LSBundleRecord(LocalizedName) hasLocalizedUsageDescriptionForFeature:contextKey:]
+ -[LSBundleRecord(LocalizedName) localizedUsageDescriptionForFeature:contextKey:]
+ -[LSBundleRecord(LocalizedName) localizedUsageDescriptionForFeature:contextKey:preferredLocalizations:]
+ -[LSBundleRecordBuilder ratingRankEligibilityDomain]
+ -[_LSApplicationState _isApplicationInRatingRankExceptionListWithStateProvider:]
+ -[_LSApplicationState _isRatingRankActive]
+ -[_LSApplicationState initWithBundleIdentifier:stateFlags:ratingRank:ratingRankEligibilityDomain:installType:]
+ GCC_except_table133
+ GCC_except_table258
+ GCC_except_table339
+ GCC_except_table343
+ GCC_except_table348
+ GCC_except_table354
+ OBJC_IVAR_$_LSBundleRecordBuilder._ratingRankEligibilityDomain
+ OBJC_IVAR_$__LSApplicationState._ratingRankEligibilityDomain
+ _LSAliasCompareToNode.cold.1
+ _ZN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder16createDictionaryEP11_LSDatabase.cold.1
+ __87-[_LSStringsFileContent stringsFileContentFromBundle:forLocaleCode:cacheLocalizations:]_block_invoke.203
+ __Block_byref_object_copy_.1005
+ __Block_byref_object_copy_.293
+ __Block_byref_object_copy_.864
+ __Block_byref_object_dispose_.1006
+ __Block_byref_object_dispose_.294
+ __Block_byref_object_dispose_.865
+ __CSDictionaryCreateWithKeysAndValues
+ __CSDictionaryDispose
+ __CSDictionaryEnumerateAllValues
+ __LSBundleBaseDataDisposeMembers
+ __LSBundleBaseDataWriteDescription
+ __LSBundleIdentifierIsPlatformWebBrowser
+ __ZN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder16createDictionaryEP11_LSDatabase
+ __ZN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder18addContextualUsageEP8NSStringS3_P12NSDictionaryIS3_S3_E
+ __ZNSt3__114__split_bufferINS_4pairIU8__strongP8NSStringN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder20ProtoLocalizedStringEEERNS_9allocatorIS9_EEED2Ev
+ __ZNSt3__134__uninitialized_allocator_relocateB8nn200100INS_9allocatorINS_4pairIU8__strongP8NSStringN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder20ProtoLocalizedStringEEEEEPSA_EEvRT_T0_SF_SF_
+ __ZNSt3__14pairIU8__strongP8NSStringN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder20ProtoLocalizedStringEED2Ev
+ __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder20ProtoLocalizedStringEEENS_9allocatorIS9_EEE16__destroy_vectorclB8nn200100Ev
+ __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder20ProtoLocalizedStringEEENS_9allocatorIS9_EEE20__throw_length_errorB8nn200100Ev
+ __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder20ProtoLocalizedStringEEENS_9allocatorIS9_EEE24__emplace_back_slow_pathIJS9_EEEPS9_DpOT_
+ __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder20ProtoLocalizedStringEEENS_9allocatorIS9_EEE5clearB8nn200100Ev
+ __ZNSt3__16vectorINS_4pairIU8__strongP8NSStringN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder20ProtoLocalizedStringEEENS_9allocatorIS9_EEE9push_backB8nn200100EOS9_
+ __ZNSt3__19allocatorINS_4pairIU8__strongP8NSStringN14LaunchServices10BaseBundle43ContextualUsageDescriptionDictionaryBuilder20ProtoLocalizedStringEEEE17allocate_at_leastB8nn200100Em
+ ___70-[LSApplicationWorkspaceRemoteObserver applicationsDidUpdateMetadata:]_block_invoke
+ ___90-[LSBundleRecord _contextualFeatureUsageDescriptionsWithContext:tableID:unitID:unitBytes:]_block_invoke
+ ___LSBundleFindWithNode_block_invoke.61
+ ___LSBundleFindWithNode_block_invoke.63
+ ___LSBundleRemove_block_invoke.102
+ ___LSBundleRemove_block_invoke.109
+ ___LSBundleRemove_block_invoke.112
+ ___LSBundleRemove_block_invoke.96
+ ___LSBundleRemove_block_invoke.99
+ ___LSBundleRemove_block_invoke_2.103
+ ___LSBundleRemove_block_invoke_3.106
+ ___LSServer_SyncWithMobileInstallation_block_invoke.866
+ ___LSServer_SyncWithMobileInstallation_block_invoke.868
+ ___LSServer_SyncWithMobileInstallation_block_invoke.880
+ ___LSServer_SyncWithMobileInstallation_block_invoke.880.cold.1
+ ___LSServer_SyncWithMobileInstallation_block_invoke.880.cold.2
+ ___LSServer_SyncWithMobileInstallation_block_invoke.884
+ ___LSServer_SyncWithMobileInstallation_block_invoke_2.885
+ ___ZL15_LSContainerAddP9LSContextP6FSNodeP6NSDataS2_S4_tyhU13block_pointerFvjP7NSErrorE_block_invoke.66
+ ___ZL20_LSHoistLibraryItemsP9LSContextP16_LSHoistingState_block_invoke.796
+ ___ZL34_LSCreateRegistrationDataForBundleP9LSContextP18LSRegistrationInfoPK7__CFURLPK14__CFDictionaryPPK9__CFArray_block_invoke.649
+ ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke.327
+ ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke.432
+ ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke.504
+ ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke.564
+ ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke_2.526
+ ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke_2.571
+ ____LSBundleBaseDataDisposeMembers_block_invoke
+ ____LSBundleBaseDataWriteDescription_block_invoke
+ ___block_descriptor_32_e373_B28?0"_LSDatabase"8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
+ ___block_descriptor_32_e373_B28?0^{LSContext=}8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
+ ___block_descriptor_32_e376_B36?0^{LSContext=}8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20*28l
+ ___block_descriptor_368_ea8_32r_e360_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
+ ___block_descriptor_40_e112_v24?0r^{LSDefaultAppCategoryInfo=Q^{__CFString}^{__CFString}Q^?^{LSDefaultAppCategorySubordinateClaim}QBB}8^B16l
+ ___block_descriptor_40_e376_B36?0^{LSContext=}8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20*28l
+ ___block_descriptor_40_ea8_32s_e373_B28?0^{LSContext=}8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
+ ___block_descriptor_44_e373_B28?0"_LSDatabase"8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
+ ___block_descriptor_48_ea8_32bs_e370_v28?0"NSString"8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
+ ___block_descriptor_48_ea8_32s_e360_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
+ ___block_descriptor_50_ea8_32r40r_e19_v32?0I8r^v12I20*24l
+ ___block_descriptor_56_ea8_32bs40bs_e360_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
+ ___block_descriptor_56_ea8_32bs40rc_e360_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
+ ___block_descriptor_56_ea8_32r40r_e360_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
+ ___block_descriptor_56_ea8_32s40bs_e360_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
+ ___block_descriptor_620_ea8_32s_e37_v40?0q8"NSString"16"NSString"24*32l
+ ___block_descriptor_72_e8_32bs40r48r_e360_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
+ ___block_descriptor_72_ea8_32s40s48r_e360_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIQIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
+ __block_literal_global.1106
+ __block_literal_global.229
+ __block_literal_global.231
+ __block_literal_global.233
+ __block_literal_global.445
+ __block_literal_global.456
+ __block_literal_global.459
+ __block_literal_global.542
+ __block_literal_global.545
+ __block_literal_global.652
+ __block_literal_global.800
+ __block_literal_global.833
+ __block_literal_global.887
+ __block_literal_global.945
+ __block_literal_global.974
+ __block_literal_global.976
+ __block_literal_global.990
+ __kLSApplicationAllRelatedApplicationASNsArrayKey
+ __kLSApplicationAllRelatedApplicationCoalitionPIDsArrayKey
+ __kLSApplicationRelatedApplicationASNsArrayKey
+ __kLSApplicationRelatedApplicationCoalitionPIDsArrayKey
+ _objc_msgSend$_contextualFeatureUsageDescriptions
+ _objc_msgSend$initWithBundleIdentifier:stateFlags:ratingRank:ratingRankEligibilityDomain:installType:
+ _objc_msgSend$localizedUsageDescriptionForFeature:contextKey:
+ _objc_msgSend$localizedUsageDescriptionForFeature:contextKey:preferredLocalizations:
- -[LSApplicationRestrictionsManager isRatingAllowed:]
- -[LSBundleRecord _LSRecord_resolve__localizedMicrophoneUsageDescription]
- -[LSBundleRecord _localizedMicrophoneUsageDescriptionWithContext:tableID:unitID:unitBytes:]
- -[LSBundleRecord _localizedMicrophoneUsageDescription]
- -[_LSApplicationState addStateFlag:]
- -[_LSApplicationState initWithBundleIdentifier:stateFlags:ratingRank:installType:]
- GCC_except_table228
- GCC_except_table249
- GCC_except_table346
- GCC_except_table352
- __87-[_LSStringsFileContent stringsFileContentFromBundle:forLocaleCode:cacheLocalizations:]_block_invoke.198
- __Block_byref_object_copy_.1002
- __Block_byref_object_copy_.345
- __Block_byref_object_copy_.356
- __Block_byref_object_copy_.861
- __Block_byref_object_dispose_.1003
- __Block_byref_object_dispose_.346
- __Block_byref_object_dispose_.357
- __Block_byref_object_dispose_.862
- ___LSBundleFindWithNode_block_invoke.134
- ___LSBundleFindWithNode_block_invoke.136
- ___LSBundleRemove_block_invoke.169
- ___LSBundleRemove_block_invoke.172
- ___LSBundleRemove_block_invoke.175
- ___LSBundleRemove_block_invoke.182
- ___LSBundleRemove_block_invoke.185
- ___LSBundleRemove_block_invoke_2.176
- ___LSBundleRemove_block_invoke_3.179
- ___LSServer_SyncWithMobileInstallation_block_invoke.863
- ___LSServer_SyncWithMobileInstallation_block_invoke.865
- ___LSServer_SyncWithMobileInstallation_block_invoke.877
- ___LSServer_SyncWithMobileInstallation_block_invoke.877.cold.1
- ___LSServer_SyncWithMobileInstallation_block_invoke.877.cold.2
- ___LSServer_SyncWithMobileInstallation_block_invoke.878
- ___LSServer_SyncWithMobileInstallation_block_invoke_2.882
- ___ZL15_LSContainerAddP9LSContextP6FSNodeP6NSDataS2_S4_tyhU13block_pointerFvjP7NSErrorE_block_invoke.cold.4
- ___ZL20_LSHoistLibraryItemsP9LSContextP16_LSHoistingState_block_invoke.793
- ___ZL34_LSCreateRegistrationDataForBundleP9LSContextP18LSRegistrationInfoPK7__CFURLPK14__CFDictionaryPPK9__CFArray_block_invoke.646
- ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke.389
- ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke.524
- ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke.608
- ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke.671
- ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke_2.633
- ___ZN14LaunchServices7BundlesL7displayEP9LSContextjjP29CSStoreAttributedStringWriter_block_invoke_2.687
- ___block_descriptor_32_e372_B28?0"_LSDatabase"8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
- ___block_descriptor_32_e372_B28?0^{LSContext=}8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
- ___block_descriptor_32_e375_B36?0^{LSContext=}8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20*28l
- ___block_descriptor_368_ea8_32r_e359_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
- ___block_descriptor_40_e111_v24?0r^{LSDefaultAppCategoryInfo=Q^{__CFString}^{__CFString}Q^?^{LSDefaultAppCategorySubordinateClaim}QB}8^B16l
- ___block_descriptor_40_e375_B36?0^{LSContext=}8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20*28l
- ___block_descriptor_40_ea8_32s_e372_B28?0^{LSContext=}8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
- ___block_descriptor_44_e372_B28?0"_LSDatabase"8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
- ___block_descriptor_48_ea8_32bs_e369_v28?0"NSString"8I16r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}20l
- ___block_descriptor_48_ea8_32s_e359_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
- ___block_descriptor_56_ea8_32bs40bs_e359_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
- ___block_descriptor_56_ea8_32bs40rc_e359_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
- ___block_descriptor_56_ea8_32r40r_e359_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
- ___block_descriptor_56_ea8_32s40bs_e359_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
- ___block_descriptor_612_ea8_32s_e37_v40?0q8"NSString"16"NSString"24*32l
- ___block_descriptor_72_e8_32bs40r48r_e359_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
- ___block_descriptor_72_ea8_32s40s48r_e359_v28?0I8r^{LSBundleData={LSBundleBaseData=IIIIIIi{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}IIIIIIIIIICCIS{LSBundleBaseFlags=b1b1b1b1b1b1b1}}IQIICCCCCCCCCC{LSBundleMoreFlags=b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1b1}IIQQiI{LSVersionNumber=[32C]}{LSVersionNumber=[32C]}Ii{LSVersionNumber=[32C]}QQIIIIIIIIIIQIQQQIQQIIIQIQIIIIIIIIIIIIIIIIICCCI[0I]IIiIIIIII}12*20l
- __block_literal_global.1091
- __block_literal_global.221
- __block_literal_global.224
- __block_literal_global.230
- __block_literal_global.429
- __block_literal_global.526
- __block_literal_global.529
- __block_literal_global.649
- __block_literal_global.797
- __block_literal_global.830
- __block_literal_global.884
- __block_literal_global.942
- __block_literal_global.971
- __block_literal_global.973
- __block_literal_global.987
- _objc_msgSend$_localizedMicrophoneUsageDescription
- _objc_msgSend$initWithBundleIdentifier:stateFlags:ratingRank:installType:

```
