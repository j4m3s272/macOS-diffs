## ScreenTimeCore

> `/System/Library/PrivateFrameworks/ScreenTimeCore.framework/Versions/A/ScreenTimeCore`

```diff

-604.1.0.0.0
-  __TEXT.__text: 0xcd5c4
+605.1.19.201.0
+  __TEXT.__text: 0xc9dac
   __TEXT.__auth_stubs: 0x1420
-  __TEXT.__objc_methlist: 0x8b80
-  __TEXT.__const: 0x2028
-  __TEXT.__cstring: 0xa688
-  __TEXT.__oslogstring: 0xa07f
-  __TEXT.__gcc_except_tab: 0x1d08
+  __TEXT.__objc_methlist: 0x8ab0
+  __TEXT.__const: 0x2350
+  __TEXT.__cstring: 0xa618
+  __TEXT.__oslogstring: 0x9bcf
+  __TEXT.__gcc_except_tab: 0x1b8c
   __TEXT.__constg_swiftt: 0x8b4
   __TEXT.__swift5_typeref: 0xba4
   __TEXT.__swift5_builtin: 0x78
-  __TEXT.__swift5_reflstr: 0x556
-  __TEXT.__swift5_fieldmd: 0x720
+  __TEXT.__swift5_reflstr: 0x536
+  __TEXT.__swift5_fieldmd: 0x708
   __TEXT.__swift5_assocty: 0xf0
   __TEXT.__swift5_proto: 0x1ac
   __TEXT.__swift5_types: 0x9c

   __TEXT.__swift_as_ret: 0x64
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_mpenum: 0x10
-  __TEXT.__unwind_info: 0x2fa0
-  __TEXT.__eh_frame: 0x1628
-  __TEXT.__objc_classname: 0x18c6
-  __TEXT.__objc_methname: 0x16c23
-  __TEXT.__objc_methtype: 0x2468
-  __TEXT.__objc_stubs: 0xd740
-  __DATA_CONST.__got: 0xb68
+  __TEXT.__unwind_info: 0x2f70
+  __TEXT.__eh_frame: 0x1720
+  __TEXT.__objc_classname: 0x189e
+  __TEXT.__objc_methname: 0x16b87
+  __TEXT.__objc_methtype: 0x23e3
+  __TEXT.__objc_stubs: 0xd240
+  __DATA_CONST.__got: 0xb20
   __DATA_CONST.__const: 0x930
-  __DATA_CONST.__objc_classlist: 0x608
+  __DATA_CONST.__objc_classlist: 0x600
   __DATA_CONST.__objc_catlist: 0x38
-  __DATA_CONST.__objc_protolist: 0x1f0
+  __DATA_CONST.__objc_protolist: 0x1e8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4ac8
-  __DATA_CONST.__objc_protorefs: 0x118
-  __DATA_CONST.__objc_superrefs: 0x470
+  __DATA_CONST.__objc_selrefs: 0x4ab8
+  __DATA_CONST.__objc_protorefs: 0x110
+  __DATA_CONST.__objc_superrefs: 0x468
   __DATA_CONST.__objc_arraydata: 0x250
   __AUTH_CONST.__auth_got: 0xa20
   __AUTH_CONST.__auth_ptr: 0x308
-  __AUTH_CONST.__const: 0x3220
-  __AUTH_CONST.__cfstring: 0x8c80
-  __AUTH_CONST.__objc_const: 0x10550
+  __AUTH_CONST.__const: 0x3200
+  __AUTH_CONST.__cfstring: 0x8c20
+  __AUTH_CONST.__objc_const: 0x10360
   __AUTH_CONST.__objc_intobj: 0x180
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH.__objc_data: 0x3050
+  __AUTH.__objc_data: 0x2fb0
   __AUTH.__data: 0x340
-  __DATA.__objc_ivar: 0x61c
-  __DATA.__data: 0x1c08
-  __DATA.__bss: 0x3550
+  __DATA.__objc_ivar: 0x5fc
+  __DATA.__data: 0x1ba8
+  __DATA.__bss: 0x3560
   __DATA.__common: 0x68
-  __DATA_DIRTY.__objc_data: 0x1440
+  __DATA_DIRTY.__objc_data: 0x1490
   __DATA_DIRTY.__data: 0x28
   __DATA_DIRTY.__bss: 0xc8
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 7E1BE323-0FF6-3C97-8195-7DEC8AFFA65C
-  Functions: 4689
-  Symbols:   8573
+  UUID: E380BFD3-64D7-3504-B1DF-63789B13E25B
+  Functions: 4639
+  Symbols:   8443
   CStrings:  0
 
Symbols:
+ +[STBlueprint appExceptionsDeclarationForBlueprint:usingCache:]
+ +[STBlueprint appExceptionsDeclarationForBlueprint:usingCache:].cold.1
+ +[STBlueprint appExceptionsDeclarationForBlueprint:usingCache:].cold.2
+ +[STBlueprint appExceptionsDeclarationForBlueprint:usingCache:].cold.3
+ +[STBlueprint appExceptionsDeclarationForBlueprint:usingCache:].cold.4
+ +[STCoreOrganizationSettings keyPathsForValuesAffectingIsCommunicationSafetyRestricted]
+ +[STCoreUser(UnmodeledProperties) keyPathsForValuesAffectingIsCommunicationSafetyRestricted]
+ +[STLocations diagnosticsDirectory]
+ +[STLog diagnostics]
+ -[STAppInfoCache appInfoForBundleIdentifier:adamId:distributorId:]
+ -[STAppInfoCache appInfoForBundleIdentifier:adamId:distributorId:].cold.1
+ -[STCoreOrganizationSettings isCommunicationSafetyRestricted]
+ -[STCoreOrganizationSettings setIsCommunicationSafetyRestricted:]
+ -[STCoreUser(UnmodeledInternal) setIsCommunicationSafetyRestricted:]
+ -[STCoreUser(UnmodeledProperties) isCommunicationSafetyRestricted]
+ -[STExceptionApp description]
+ -[STFamilyOrganizationSettings updateAppExceptionsWithDictionaryRepresentationsIfNeeded:]
+ -[STManagementState exportDatabaseToURL:error:]
+ -[STManagementState isCommunicationSafetyEnabledForUserDSID:error:]
+ -[STManagementState restrictionsForUserDSID:error:]
+ GCC_except_table135
+ GCC_except_table138
+ GCC_except_table150
+ GCC_except_table57
+ GCC_except_table68
+ GCC_except_table73
+ GCC_except_table76
+ GCC_except_table85
+ GCC_except_table88
+ GCC_except_table91
+ GCC_except_table94
+ GCC_except_table97
+ __101-[STAppInfoCache _fetchAppStoreInfoAndNotifyWithBundleIdentifiers:timeoutInterval:completionHandler:]_block_invoke.158
+ __101-[STAppInfoCache _fetchAppStoreInfoAndNotifyWithBundleIdentifiers:timeoutInterval:completionHandler:]_block_invoke_2.159
+ __133+[STRestrictionsFetcher fetchRestrictionsForUserDSID:persistenceController:organizationSettingsRestrictionUtility:completionHandler:]_block_invoke.3
+ __37-[STManagementState contactsEditable]_block_invoke.49
+ __37-[STManagementState contactsEditable]_block_invoke.49.cold.1
+ __39-[STManagementState isLocalUserManaged]_block_invoke.4
+ __39-[STManagementState isLocalUserManaged]_block_invoke.4.cold.1
+ __42-[STPINController _beginTimeoutUntilDate:]_block_invoke.58
+ __45-[STBlueprint(Downtime) downtimeScheduleText]_block_invoke.38
+ __46-[STManagementState isRestrictionsPasscodeSet]_block_invoke.21
+ __46-[STManagementState isRestrictionsPasscodeSet]_block_invoke.21.cold.1
+ __47-[STDowntimeClient isDowntimeEnabledForUserID:]_block_invoke.10
+ __47-[STManagementState isRestrictionsPasscodeSet:]_block_invoke.23
+ __47-[STManagementState isRestrictionsPasscodeSet:]_block_invoke.23.cold.1
+ __51-[STManagementState needsToSetRestrictionsPasscode]_block_invoke.24
+ __51-[STManagementState needsToSetRestrictionsPasscode]_block_invoke.24.cold.1
+ __51-[STSetupClient currentConfigurationForUser:error:]_block_invoke.12
+ __56-[STManagementState clearRestrictionsPasscodeWithError:]_block_invoke.22
+ __61-[STManagementState isLocalUserManagedWithCompletionHandler:]_block_invoke.18
+ __61-[STManagementState isLocalUserManagedWithCompletionHandler:]_block_invoke.18.cold.1
+ __62-[STSetupClient collectPasscodeFromUserWithCompletionHandler:]_block_invoke.15
+ __62-[STSetupClient collectPasscodeFromUserWithCompletionHandler:]_block_invoke.15.cold.1
+ __63-[STManagementState setRestrictionsPasscode:completionHandler:]_block_invoke.27
+ __63-[STManagementState setRestrictionsPasscode:completionHandler:]_block_invoke.27.cold.1
+ __63-[STManagementState setRestrictionsPasscode:completionHandler:]_block_invoke.27.cold.2
+ __66-[STAppInfoCache _fetchSyncedInstalledAppInfoForBundleIdentifier:]_block_invoke.227
+ __69-[STAskClient respondToAskForTimeRequestWithIdentifier:answer:error:]_block_invoke.6
+ __78+[STBlueprint _buildConfigurationsByDeclarationIdentifierFromBlueprint:error:]_block_invoke.cold.1
+ __96-[STCommunicationClient authenticateForCommunicationConfigurationOverrideWithCompletionHandler:]_block_invoke.16
+ __96-[STCommunicationClient authenticateForCommunicationConfigurationOverrideWithCompletionHandler:]_block_invoke.16.cold.1
+ ___47-[STManagementState exportDatabaseToURL:error:]_block_invoke
+ ___47-[STManagementState exportDatabaseToURL:error:]_block_invoke_2
+ ___51-[STManagementState restrictionsForUserDSID:error:]_block_invoke
+ ___51-[STManagementState restrictionsForUserDSID:error:]_block_invoke_2
+ ___67-[STManagementState isCommunicationSafetyEnabledForUserDSID:error:]_block_invoke
+ ___67-[STManagementState isCommunicationSafetyEnabledForUserDSID:error:]_block_invoke_2
+ ___78+[STBlueprint _buildConfigurationsByDeclarationIdentifierFromBlueprint:error:]_block_invoke
+ ___block_descriptor_48_e8_32r40r_e36_v24?0"STRestrictions"8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e17_v16?0"NSError"8l
+ ___block_descriptor_72_e8_32s40s48bs_e20_v24?0q8"NSError"16l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.237
+ __block_literal_global.48
+ _buildConfigurationsByDeclarationIdentifierFromBlueprint:error:.exceptionsDeclarationCache
+ _buildConfigurationsByDeclarationIdentifierFromBlueprint:error:.onceToken
+ _objc_msgSend$appExceptionsDeclarationForBlueprint:usingCache:
+ _objc_msgSend$declarationForPayload:error:
+ _objc_msgSend$exportDatabaseToURL:replyHandler:
+ _objc_msgSend$isCommunicationSafetyEnabledForUserDSID:completionHandler:
+ _objc_msgSend$isCommunicationSafetyRestricted
+ _objc_msgSend$keyPathsForValuesAffectingIsCommunicationSafetyReceivingRestricted
+ _objc_msgSend$keyPathsForValuesAffectingIsCommunicationSafetySendingRestricted
+ _objc_msgSend$payloadAppsRatingExemptedBundleIDs
+ _objc_msgSend$setIsCommunicationSafetyRestricted:
+ _objc_msgSend$setPayloadAppsRatingExemptedBundleIDs:
+ _objc_msgSend$updateAppExceptionsWithDictionaryRepresentationsIfNeeded:
- +[STBlueprint appExceptionsDeclarationForUser:allowedAppsRating:]
- +[STBlueprint appExceptionsDeclarationForUser:allowedAppsRating:].cold.1
- +[STCoreOrganizationSettings fetchOrCreateWithDictionaryRepresentation:inContext:error:].cold.1
- +[STCoreOrganizationSettings fetchOrCreateWithDictionaryRepresentation:inContext:error:].cold.2
- +[STCoreOrganizationSettings fetchOrCreateWithDictionaryRepresentation:inContext:error:].cold.3
- +[STCoreOrganizationSettings fetchOrCreateWithDictionaryRepresentation:inContext:error:].cold.4
- +[STCoreOrganizationSettings fetchOrCreateWithDictionaryRepresentation:inContext:error:].cold.5
- +[STCoreOrganizationSettings fetchOrCreateWithDictionaryRepresentation:inContext:error:].cold.6
- +[STCoreOrganizationSettings fetchOrCreateWithDictionaryRepresentation:inContext:error:].cold.7
- +[STCoreOrganizationSettings fetchOrCreateWithDictionaryRepresentation:inContext:error:].cold.8
- +[STRestrictionsFetcher _webContentFilterStateForWebFilterState:]
- -[STAdminPersistenceController newBackgroundContext].cold.1
- -[STAskClient askServiceClient]
- -[STAskClient dealloc]
- -[STAskClient setAskServiceClient:]
- -[STAskForTimeClient askServiceClient]
- -[STAskForTimeClient dealloc]
- -[STAskForTimeClient setAskServiceClient:]
- -[STAskServiceClient .cxx_destruct]
- -[STAskServiceClient approveExceptionForRequest:completionHandler:]
- -[STAskServiceClient approveExceptionForRequest:completionHandler:].cold.1
- -[STAskServiceClient connection]
- -[STAskServiceClient dealloc]
- -[STAskServiceClient fetchLastResponseForRequestedResourceIdentifier:usageType:withCompletionHandler:]
- -[STAskServiceClient handleAnswer:requestIdentifier:timeApproved:completionHandler:]
- -[STAskServiceClient handleAnswer:requestIdentifier:timeApproved:completionHandler:].cold.1
- -[STAskServiceClient initWithAlternateMachService]
- -[STAskServiceClient init]
- -[STAskServiceClient respondToAskForTimeRequestWithIdentifier:answer:error:]
- -[STAskServiceClient sendAskForTimeRequest:completionHandler:]
- -[STAskServiceClient sendAskForTimeRequest:completionHandler:].cold.1
- -[STAskServiceClient setConnection:]
- -[STCommunicationClient communicationServiceClient]
- -[STCommunicationClient setCommunicationServiceClient:]
- -[STCoreUser(UnmodeledInternal) setScreenTimeEnabled:].cold.3
- -[STCoreUser(UnmodeledInternal) unmodeledManagingOrganizationSettings].cold.1
- -[STCoreUser(UnmodeledInternal) unmodeledManagingOrganizationSettings].cold.2
- -[STCoreUser(UnmodeledProperties) isAppAndWebsiteActivityEnabled].cold.1
- -[STCoreUser(UnmodeledProperties) screenTimeEnabled].cold.2
- -[STDowntimeClient downtimeServiceClient]
- -[STDowntimeClient setDowntimeServiceClient:]
- -[STInstalledApp updateWithDictionaryRepresentation:].cold.2
- -[STManagementState needsToSetRestrictionsPasscode].cold.1
- -[STManagementState privateServiceClient]
- -[STManagementState restrictionsForUserDSID:completionHandler:]
- -[STManagementState setPrivateServiceClient:]
- -[STMutableRestrictions setWebContentFilterState:]
- -[STRestrictions webContentFilterState]
- -[STSetupClient setSetupServiceClient:]
- -[STSetupClient setupServiceClient]
- GCC_except_table102
- GCC_except_table105
- GCC_except_table108
- GCC_except_table136
- GCC_except_table48
- GCC_except_table51
- GCC_except_table56
- GCC_except_table72
- GCC_except_table87
- GCC_except_table89
- GCC_except_table90
- GCC_except_table93
- GCC_except_table96
- GCC_except_table99
- OBJC_IVAR_$_STAskClient._askServiceClient
- OBJC_IVAR_$_STAskForTimeClient._askServiceClient
- OBJC_IVAR_$_STAskServiceClient._connection
- OBJC_IVAR_$_STCommunicationClient._communicationServiceClient
- OBJC_IVAR_$_STDowntimeClient._downtimeServiceClient
- OBJC_IVAR_$_STManagementState._privateServiceClient
- OBJC_IVAR_$_STRestrictions._webContentFilterState
- OBJC_IVAR_$_STSetupClient._setupServiceClient
- _NSDebugDescriptionErrorKey
- _NSDetailedErrorsKey
- _NSXPCStoreServerEndpointFactoryKey
- _OBJC_CLASS_$_NSException
- _OBJC_CLASS_$_STAskServiceClient
- _OBJC_METACLASS_$_STAskServiceClient
- __101-[STAppInfoCache _fetchAppStoreInfoAndNotifyWithBundleIdentifiers:timeoutInterval:completionHandler:]_block_invoke.157
- __101-[STAppInfoCache _fetchAppStoreInfoAndNotifyWithBundleIdentifiers:timeoutInterval:completionHandler:]_block_invoke_2.158
- __133+[STRestrictionsFetcher fetchRestrictionsForUserDSID:persistenceController:organizationSettingsRestrictionUtility:completionHandler:]_block_invoke.2
- __26-[STAskServiceClient init]_block_invoke.22
- __26-[STAskServiceClient init]_block_invoke.22.cold.1
- __26-[STAskServiceClient init]_block_invoke.cold.1
- __37-[STManagementState contactsEditable]_block_invoke.56
- __37-[STManagementState contactsEditable]_block_invoke.56.cold.1
- __39-[STManagementState isLocalUserManaged]_block_invoke.7
- __39-[STManagementState isLocalUserManaged]_block_invoke.7.cold.1
- __42-[STPINController _beginTimeoutUntilDate:]_block_invoke.60
- __45-[STBlueprint(Downtime) downtimeScheduleText]_block_invoke.40
- __46-[STManagementState isRestrictionsPasscodeSet]_block_invoke.24
- __46-[STManagementState isRestrictionsPasscodeSet]_block_invoke.24.cold.1
- __47-[STDowntimeClient isDowntimeEnabledForUserID:]_block_invoke.13
- __47-[STManagementState isRestrictionsPasscodeSet:]_block_invoke.26
- __47-[STManagementState isRestrictionsPasscodeSet:]_block_invoke.26.cold.1
- __47-[STManagementState isRestrictionsPasscodeSet:]_block_invoke.27
- __47-[STManagementState isRestrictionsPasscodeSet:]_block_invoke.27.cold.1
- __50-[STAdminPersistenceController saveContext:error:]_block_invoke.cold.1
- __50-[STAskServiceClient initWithAlternateMachService]_block_invoke.27
- __50-[STAskServiceClient initWithAlternateMachService]_block_invoke.27.cold.1
- __50-[STAskServiceClient initWithAlternateMachService]_block_invoke.cold.1
- __51-[STManagementState needsToSetRestrictionsPasscode]_block_invoke.28
- __51-[STManagementState needsToSetRestrictionsPasscode]_block_invoke.28.cold.1
- __51-[STSetupClient currentConfigurationForUser:error:]_block_invoke.15
- __54-[STAdminPersistenceController performBackgroundTask:]_block_invoke.16
- __56-[STManagementState clearRestrictionsPasscodeWithError:]_block_invoke.25
- __59-[STManagementState triggerDowngradeMigrationWithOutError:]_block_invoke.64
- __61-[STManagementState isLocalUserManagedWithCompletionHandler:]_block_invoke.21
- __61-[STManagementState isLocalUserManagedWithCompletionHandler:]_block_invoke.21.cold.1
- __62-[STAskServiceClient sendAskForTimeRequest:completionHandler:]_block_invoke.33
- __62-[STAskServiceClient sendAskForTimeRequest:completionHandler:]_block_invoke.cold.1
- __62-[STSetupClient collectPasscodeFromUserWithCompletionHandler:]_block_invoke.18
- __62-[STSetupClient collectPasscodeFromUserWithCompletionHandler:]_block_invoke.18.cold.1
- __63-[STManagementState setRestrictionsPasscode:completionHandler:]_block_invoke.33
- __63-[STManagementState setRestrictionsPasscode:completionHandler:]_block_invoke.33.cold.1
- __63-[STManagementState setRestrictionsPasscode:completionHandler:]_block_invoke.33.cold.2
- __66-[STAppInfoCache _fetchSyncedInstalledAppInfoForBundleIdentifier:]_block_invoke.226
- __67-[STAskServiceClient approveExceptionForRequest:completionHandler:]_block_invoke.34
- __67-[STAskServiceClient approveExceptionForRequest:completionHandler:]_block_invoke.cold.1
- __69-[STAskClient respondToAskForTimeRequestWithIdentifier:answer:error:]_block_invoke.11
- __70-[STCoreUser(UnmodeledInternal) unmodeledManagingOrganizationSettings]_block_invoke.cold.1
- __76-[STAskServiceClient respondToAskForTimeRequestWithIdentifier:answer:error:]_block_invoke.36
- __76-[STAskServiceClient respondToAskForTimeRequestWithIdentifier:answer:error:]_block_invoke.36.cold.1
- __76-[STAskServiceClient respondToAskForTimeRequestWithIdentifier:answer:error:]_block_invoke.cold.1
- __84-[STAskForTimeClient handleAnswer:requestIdentifier:timeApproved:completionHandler:]_block_invoke.65
- __84-[STAskForTimeClient handleAnswer:requestIdentifier:timeApproved:completionHandler:]_block_invoke.cold.1
- __84-[STAskServiceClient handleAnswer:requestIdentifier:timeApproved:completionHandler:]_block_invoke.35
- __84-[STAskServiceClient handleAnswer:requestIdentifier:timeApproved:completionHandler:]_block_invoke.cold.1
- __96-[STCommunicationClient authenticateForCommunicationConfigurationOverrideWithCompletionHandler:]_block_invoke.19
- __96-[STCommunicationClient authenticateForCommunicationConfigurationOverrideWithCompletionHandler:]_block_invoke.19.cold.1
- __OBJC_$_INSTANCE_METHODS_STAskServiceClient
- __OBJC_$_INSTANCE_VARIABLES_STAskServiceClient
- __OBJC_$_PROP_LIST_STAskServiceClient
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_STAskServiceProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_STAskServiceProtocol
- __OBJC_CLASS_RO_$_STAskServiceClient
- __OBJC_LABEL_PROTOCOL_$_STAskServiceProtocol
- __OBJC_METACLASS_RO_$_STAskServiceClient
- __OBJC_PROTOCOL_$_STAskServiceProtocol
- __OBJC_PROTOCOL_REFERENCE_$_STAskServiceProtocol
- ___26-[STAskServiceClient init]_block_invoke
- ___50-[STAdminPersistenceController saveContext:error:]_block_invoke
- ___50-[STAskServiceClient initWithAlternateMachService]_block_invoke
- ___59-[STManagementState triggerDowngradeMigrationWithOutError:]_block_invoke
- ___61-[STAdminPersistenceController performBackgroundTaskAndWait:]_block_invoke_2
- ___62-[STAskServiceClient sendAskForTimeRequest:completionHandler:]_block_invoke
- ___62-[STManagementState screenTimeSyncStateWithCompletionHandler:]_block_invoke_3
- ___63-[STManagementState restrictionsForUserDSID:completionHandler:]_block_invoke
- ___67-[STAskServiceClient approveExceptionForRequest:completionHandler:]_block_invoke
- ___70-[STCoreUser(UnmodeledInternal) unmodeledManagingOrganizationSettings]_block_invoke
- ___76-[STAskServiceClient respondToAskForTimeRequestWithIdentifier:answer:error:]_block_invoke
- ___84-[STAskServiceClient handleAnswer:requestIdentifier:timeApproved:completionHandler:]_block_invoke
- ___block_descriptor_64_e8_32s40s48bs_e20_v24?0q8"NSError"16l
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.236
- __block_literal_global.26
- __block_literal_global.35
- __block_literal_global.55
- _objc_msgSend$_validateCurrentOrganization:
- _objc_msgSend$_webContentFilterStateForWebFilterState:
- _objc_msgSend$appExceptionsDeclarationForUser:allowedAppsRating:
- _objc_msgSend$applyDefaultUserPoliciesWithError:
- _objc_msgSend$applyUpdatedConfiguration:error:
- _objc_msgSend$askServiceClient
- _objc_msgSend$clearRestrictionsPasscodeWithError:
- _objc_msgSend$collectPasscodeFromUserWithCompletionHandler:
- _objc_msgSend$contactsEditable
- _objc_msgSend$currentConfigurationForUser:error:
- _objc_msgSend$currentConfigurationWithError:
- _objc_msgSend$currentThread
- _objc_msgSend$defaultSettingsForFamilyMemberOfType:
- _objc_msgSend$deleteAllWebHistoryForApplication:completionHandler:
- _objc_msgSend$deleteAllWebHistoryForApplication:profileIdentifier:completionHandler:
- _objc_msgSend$deleteWebHistoryDuringInterval:application:completionHandler:
- _objc_msgSend$deleteWebHistoryDuringInterval:application:profileIdentifier:completionHandler:
- _objc_msgSend$deleteWebHistoryForDomain:application:completionHandler:
- _objc_msgSend$deleteWebHistoryForDomain:application:profileIdentifier:completionHandler:
- _objc_msgSend$deleteWebHistoryForURL:application:completionHandler:
- _objc_msgSend$deleteWebHistoryForURL:application:profileIdentifier:completionHandler:
- _objc_msgSend$deleteWebHistoryForURLs:application:completionHandler:
- _objc_msgSend$deleteWebHistoryForURLs:application:profileIdentifier:completionHandler:
- _objc_msgSend$enableRemoteManagementForDSID:error:
- _objc_msgSend$fetchWithContext:error:
- _objc_msgSend$initWithAlternateMachService
- _objc_msgSend$isContentPrivacyEnabledForDSID:error:
- _objc_msgSend$isDowntimeEnabledForUserID:
- _objc_msgSend$isRestrictionsPasscodeSetWithError:
- _objc_msgSend$isScreenTimeEnabledForLocalUserWithError:
- _objc_msgSend$isScreenTimeEnabledForRemoteUserWithDSID:error:
- _objc_msgSend$isWebContentRestricted:
- _objc_msgSend$lastCommunicationLimitsModificationDateForDSID:completionHandler:
- _objc_msgSend$mainThread
- _objc_msgSend$needsToSetRestrictionsPasscodeWithError:
- _objc_msgSend$permitWebFilterURL:pageTitle:error:
- _objc_msgSend$privateServiceClient
- _objc_msgSend$processSettingsChangesSinceHistoryToken:withCompletion:
- _objc_msgSend$raise:format:
- _objc_msgSend$respondToAskForTimeRequestWithIdentifier:answer:error:
- _objc_msgSend$setScreenTimeEnabledForLocalUser:error:
- _objc_msgSend$setScreenTimeEnabledForRemoteUserWithDSID:enabled:error:
- _objc_msgSend$setScreenTimeSyncEnabled:error:
- _objc_msgSend$setWebContentFilterState:
- _objc_msgSend$shouldAllowOneMoreMinuteForBundleIdentifier:error:
- _objc_msgSend$shouldAllowOneMoreMinuteForCategoryIdentifier:error:
- _objc_msgSend$shouldAllowOneMoreMinuteForWebDomain:error:
- _objc_msgSend$storeServerEndpointFactory
- _objc_msgSend$triggerDowngradeMigrationWithCompletionHandler:
- _objc_msgSend$unknownPayloadKeys
- _objc_msgSend$webContentFilterState

```
