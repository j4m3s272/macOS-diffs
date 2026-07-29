## SystemMigration

> `/System/Library/PrivateFrameworks/SystemMigration.framework/Versions/A/SystemMigration`

```diff

-5980.80.4.0.0
-  __TEXT.__text: 0x109ef0
-  __TEXT.__auth_stubs: 0x12a0
-  __TEXT.__objc_methlist: 0x10390
-  __TEXT.__const: 0x1c4
-  __TEXT.__gcc_except_tab: 0x37e8
-  __TEXT.__cstring: 0x21eaf
-  __TEXT.__oslogstring: 0x3b2
-  __TEXT.__ustring: 0x364
+5980.101.1.0.0
+  __TEXT.__text: 0x10f328
+  __TEXT.__auth_stubs: 0x12f0
+  __TEXT.__objc_methlist: 0x107d0
+  __TEXT.__const: 0x214
+  __TEXT.__gcc_except_tab: 0x3638
+  __TEXT.__cstring: 0x231fa
+  __TEXT.__oslogstring: 0x402
+  __TEXT.__ustring: 0x135c
   __TEXT.__constg_swiftt: 0x8c
   __TEXT.__swift5_typeref: 0x1a
   __TEXT.__swift5_fieldmd: 0x20
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x30e8
-  __TEXT.__objc_classname: 0x1647
-  __TEXT.__objc_methname: 0x24db1
-  __TEXT.__objc_methtype: 0x2d10
-  __TEXT.__objc_stubs: 0x1c580
-  __DATA_CONST.__got: 0xee0
-  __DATA_CONST.__const: 0xbf0
-  __DATA_CONST.__objc_classlist: 0x5b0
-  __DATA_CONST.__objc_catlist: 0x18
-  __DATA_CONST.__objc_protolist: 0x180
+  __TEXT.__unwind_info: 0x3398
+  __TEXT.__objc_classname: 0x178f
+  __TEXT.__objc_methname: 0x25920
+  __TEXT.__objc_methtype: 0x2ddb
+  __TEXT.__objc_stubs: 0x1cf80
+  __DATA_CONST.__got: 0xf48
+  __DATA_CONST.__const: 0xc70
+  __DATA_CONST.__objc_classlist: 0x5d8
+  __DATA_CONST.__objc_catlist: 0x28
+  __DATA_CONST.__objc_protolist: 0x188
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x82b0
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x498
-  __DATA_CONST.__objc_arraydata: 0x5c8
-  __AUTH_CONST.__auth_got: 0x968
+  __DATA_CONST.__objc_selrefs: 0x84f8
+  __DATA_CONST.__objc_protorefs: 0x88
+  __DATA_CONST.__objc_superrefs: 0x4b8
+  __DATA_CONST.__objc_arraydata: 0x6a0
+  __AUTH_CONST.__auth_got: 0x990
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x1b30
-  __AUTH_CONST.__cfstring: 0x18cc0
-  __AUTH_CONST.__objc_const: 0x16b10
+  __AUTH_CONST.__const: 0x1bf0
+  __AUTH_CONST.__cfstring: 0x19760
+  __AUTH_CONST.__objc_const: 0x17180
   __AUTH_CONST.__objc_intobj: 0x690
-  __AUTH_CONST.__objc_arrayobj: 0x408
+  __AUTH_CONST.__objc_arrayobj: 0x450
   __AUTH_CONST.__objc_dictobj: 0xa0
-  __AUTH.__objc_data: 0x38f8
+  __AUTH_CONST.__objc_doubleobj: 0x10
+  __AUTH.__objc_data: 0x3a88
   __AUTH.__data: 0xc0
-  __DATA.__objc_ivar: 0x123c
-  __DATA.__data: 0x12a8
-  __DATA.__bss: 0x178
+  __DATA.__objc_ivar: 0x1274
+  __DATA.__data: 0x1308
+  __DATA.__bss: 0x170
+  __DATA.__common: 0x28
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libodfde.dylib
   - /usr/lib/libprequelite.dylib
+  - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftMetal.dylib
+  - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
+  - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 235EFB5F-DC98-3D48-AB91-6704F7FACE62
-  Functions: 5569
-  Symbols:   13175
+  - /usr/lib/swift/libswiftsimd.dylib
+  UUID: 44C12ABE-2FC6-301C-B5CD-E8C73661B3FE
+  Functions: 5665
+  Symbols:   13455
   CStrings:  0
 
Symbols:
+ +[SMDManagement_XPCClientConnection daemonProtocolInterfaceInstance]
+ +[SMDManagement_XPCClientConnection daemonProtocolInterface]
+ +[SMEngineStepHelper generateStepsForEngineForMac:mustGenerateUserStep:mustGenerateMachineSettingsStep:mustGenerateAppsFileStep:mustDoManagedMigration:]
+ +[SMManagedMigrationConfig isManagedMigrationEnabled]
+ +[SMManagedMigrationConfig supportsSecureCoding]
+ +[SMManagedMigrationStatus supportsSecureCoding]
+ +[SMManagedUserMatcher createAutoMatchForSourceUser:targetUser:]
+ +[SMManagedUserMatcher createMatchFromResult:smUser:]
+ +[SMManagedUserMatcher enumerateLocalUsersWithExcludedAccounts:]
+ +[SMManagedUserMatcher findMatchesForSourceUsers:]
+ +[SMManagedUserMatcher fullNameFromODRecord:]
+ +[SMManagedUserMatcher getExcludedAccountsSet]
+ +[SMManagedUserMatcher hasValidHomeDirectoryForODRecord:]
+ +[SMManagedUserMatcher homeDirectoryFromODRecord:]
+ +[SMManagedUserMatcher isAccountExcluded:excludedAccounts:]
+ +[SMManagedUserMatcher matchSourceUsers:toTargetUser:]
+ +[SMManagedUserMatcher normalizeNameForComparison:]
+ +[SMManagedUserMatcher parseNameComponents:]
+ +[SMManagedUserMatcher scoreUserMatchWithSourceFullName:sourceShortName:targetFullName:targetShortName:isFileVaultUser:]
+ +[SMManagedUserMatcher shortNameFromODRecord:]
+ +[SMManagedUserMatcher sortMatchesByConfidence:]
+ +[SMManagedUserMatcher uidFromODRecord:]
+ +[SMMigrateUserToolBox fixPathsInPlist:pattern:replacement:ownershipAttributes:]
+ +[SMMigrateUserToolBox fixUserNamePathsInPreferences:fromUserName:toUserName:userID:groupID:]
+ +[SMMigrateUserToolBox objectContainsPattern:inObject:]
+ +[SMMigrateUserToolBox processObject:replacePattern:withReplacement:clearBookmarksForPattern:]
+ +[SMProgressUpdateThrottler shouldSendProgressUpdate:lastUpdate:]
+ +[SMSandboxTools logSandboxContentsAtPath:]
+ +[SystemMigrationDaemon setupSignalHandlers]
+ +[SystemMigrationDaemon setupSignalHandlers].cold.1
+ +[SystemMigrationDaemon(TerminationHandling) getClientConnectionInfo]
+ +[SystemMigrationDaemon(TerminationHandling) getMemoryInfo]
+ +[SystemMigrationDaemon(TerminationHandling) getMigrationStateInfo]
+ +[SystemMigrationDaemon(TerminationHandling) getProcessInfo]
+ +[SystemMigrationDaemon(TerminationHandling) handleTerminationSignal:]
+ +[SystemMigrationDaemon(TerminationHandling) logTerminationDiagnosticsForSignal:]
+ +[SystemMigrationDaemon(TerminationHandling) setupSignalEventHandlers]
+ -[MacMigrationDaemonCoreAdditions managementListener]
+ -[MacMigrationDaemonCoreAdditions setManagementListener:]
+ -[NSError(ErrorSignature) sm_signature]
+ -[NSObject(ErrorAdditions) getInnermostErrorDescriptionFrom:]
+ -[NSObject(ErrorAdditions) sm_engineErrorWithMessage:code:]
+ -[NSObject(ErrorAdditions) sm_engineErrorWithMessage:code:underlyingError:]
+ -[NSObject(ErrorAdditions) sm_errorWithMessage:]
+ -[NSObject(ErrorAdditions) sm_errorWithMessage:underlyingError:]
+ -[NSObject(ErrorAdditions) sm_notEnoughFreeSpaceOnTargetErrorWithLocalizedMessage:]
+ -[NSObject(ErrorAdditions) sm_stepError:phase:]
+ -[NSObject(ErrorAdditions) sm_stepErrorWithMessage:code:]
+ -[NSObject(ErrorAdditions) sm_stepErrorWithMessage:code:underlyingError:]
+ -[NSObject(ErrorAdditions) sm_stepFatalErrorWithMessage:]
+ -[NSObject(ErrorAdditions) sm_stepFatalErrorWithMessage:underlyingError:addToWarnings:]
+ -[NSObject(ErrorAdditions) sm_stepFileCopyWarningWithMessage:]
+ -[NSObject(ErrorAdditions) sm_stepFileCopyWarningWithMessage:addToWarnings:]
+ -[NSObject(ErrorAdditions) sm_stepWarningWithMessage:]
+ -[NSObject(ErrorAdditions) sm_stepWarningWithMessage:addToWarnings:]
+ -[NSObject(ErrorAdditions) sm_stepWarningWithMessage:underlyingError:addToWarnings:]
+ -[NSObject(ErrorAdditions) sm_userCanceledErrorWithLocalizedMessage:]
+ -[SMCustomizeTree_Client managedConfig]
+ -[SMCustomizeTree_Client setManagedConfig:]
+ -[SMDManagement_XPCClientConnection .cxx_destruct]
+ -[SMDManagement_XPCClientConnection getMDMConfigWithReply:]
+ -[SMDManagement_XPCClientConnection getMDMStatusWithReply:]
+ -[SMDManagement_XPCClientConnection init]
+ -[SMDManagement_XPCClientConnection managementDefaults]
+ -[SMDManagement_XPCClientConnection removeMDMConfigWithReply:]
+ -[SMDManagement_XPCClientConnection setMDMConfigWithConfig:reply:]
+ -[SMDManagement_XPCClientConnection setMDMStatusWithStatus:reply:]
+ -[SMDManagement_XPCClientConnection setManagementDefaults:]
+ -[SMEngine logMigrationVersions]
+ -[SMEngine postFinalManagedStatus]
+ -[SMMacCustomizeTree_Client ensureMatchedUserIsSelected]
+ -[SMMacCustomizeTree_Client setUserRecommendedForManagedMigration:]
+ -[SMMacCustomizeTree_Client userRecommendedForManagedMigration]
+ -[SMManagedMigrationConfig .cxx_destruct]
+ -[SMManagedMigrationConfig boolValueFromReply:forKey:]
+ -[SMManagedMigrationConfig declarationKeys]
+ -[SMManagedMigrationConfig description]
+ -[SMManagedMigrationConfig encodeWithCoder:]
+ -[SMManagedMigrationConfig excludedAccounts]
+ -[SMManagedMigrationConfig excludedPaths]
+ -[SMManagedMigrationConfig initForTestingWithMockDaemonProxy:]
+ -[SMManagedMigrationConfig initWithCoder:]
+ -[SMManagedMigrationConfig init]
+ -[SMManagedMigrationConfig removeManagedMigrationConfigWithCompletionHandler:]
+ -[SMManagedMigrationConfig requiredPaths]
+ -[SMManagedMigrationConfig setDeclarationKeys:]
+ -[SMManagedMigrationConfig setExcludedAccounts:]
+ -[SMManagedMigrationConfig setExcludedPaths:]
+ -[SMManagedMigrationConfig setRequiredPaths:]
+ -[SMManagedMigrationConfig setShouldDoManagedMigration:]
+ -[SMManagedMigrationConfig setShouldMigrateOtherFiles:]
+ -[SMManagedMigrationConfig setShouldMigrateSecurityPrivacySettings:]
+ -[SMManagedMigrationConfig shouldDoManagedMigration]
+ -[SMManagedMigrationConfig shouldMigrateOtherFiles]
+ -[SMManagedMigrationConfig shouldMigrateSecurityPrivacySettings]
+ -[SMManagedMigrationConfig updateWithMDMConfig:completionHandler:]
+ -[SMManagedMigrationStatus .cxx_destruct]
+ -[SMManagedMigrationStatus completedDataSize]
+ -[SMManagedMigrationStatus completedFileCount]
+ -[SMManagedMigrationStatus description]
+ -[SMManagedMigrationStatus encodeWithCoder:]
+ -[SMManagedMigrationStatus errors]
+ -[SMManagedMigrationStatus initForTestingWithMockDaemonProxy:]
+ -[SMManagedMigrationStatus initWithCoder:]
+ -[SMManagedMigrationStatus init]
+ -[SMManagedMigrationStatus migrationCompletionTime]
+ -[SMManagedMigrationStatus migrationStartTime]
+ -[SMManagedMigrationStatus migrationState]
+ -[SMManagedMigrationStatus persistAndNotify]
+ -[SMManagedMigrationStatus populateFromMDM]
+ -[SMManagedMigrationStatus resetToDefaults]
+ -[SMManagedMigrationStatus setCompletedDataSize:]
+ -[SMManagedMigrationStatus setCompletedFileCount:]
+ -[SMManagedMigrationStatus setErrors:]
+ -[SMManagedMigrationStatus setMigrationCompletionTime:]
+ -[SMManagedMigrationStatus setMigrationStartTime:]
+ -[SMManagedMigrationStatus setMigrationState:]
+ -[SMManagedMigrationStatus setSourceUser:]
+ -[SMManagedMigrationStatus setTargetUser:]
+ -[SMManagedMigrationStatus setTotalDataSize:]
+ -[SMManagedMigrationStatus setTotalFileCount:]
+ -[SMManagedMigrationStatus sourceUser]
+ -[SMManagedMigrationStatus stringForMigrationState]
+ -[SMManagedMigrationStatus targetUser]
+ -[SMManagedMigrationStatus totalDataSize]
+ -[SMManagedMigrationStatus totalFileCount]
+ -[SMManagedMigrationXPCClient .cxx_destruct]
+ -[SMManagedMigrationXPCClient connectToDaemon]
+ -[SMManagedMigrationXPCClient daemonConnection]
+ -[SMManagedMigrationXPCClient daemonInterface]
+ -[SMManagedMigrationXPCClient daemonProxy]
+ -[SMManagedMigrationXPCClient exportedInterface]
+ -[SMManagedMigrationXPCClient initForTestingWithMockDaemonProxy:]
+ -[SMManagedMigrationXPCClient init]
+ -[SMManagedMigrationXPCClient isForTesting]
+ -[SMManagedMigrationXPCClient lastProcessName]
+ -[SMManagedMigrationXPCClient objectValueOrNilFromReply:forKey:]
+ -[SMManagedMigrationXPCClient setDaemonConnection:]
+ -[SMManagedMigrationXPCClient setDaemonInterface:]
+ -[SMManagedMigrationXPCClient setDaemonProxy:]
+ -[SMManagedMigrationXPCClient setExportedInterface:]
+ -[SMManagedMigrationXPCClient setIsForTesting:]
+ -[SMManagedMigrationXPCClient setLastProcessName:]
+ -[SMMigrateSystemInfoStep executeUniversalMigrationRules]
+ -[SMMigrateSystemInfoStep migrateDZ]
+ -[SMMigrationRequest fileGroupingPathsDescription]
+ -[SMMigrationRequest initWithManagedConfig:]
+ -[SMMigrationRequest managedConfig]
+ -[SMMigrationRequest managedTargetUsername]
+ -[SMMigrationRequest mostRecentlySavedBootTime]
+ -[SMMigrationRequest setManagedConfig:]
+ -[SMMigrationRequest setManagedTargetUsername:]
+ -[SMMigrationRequest setMostRecentlySavedBootTime:]
+ -[SMMigrationRequest shouldDoManagedMigration]
+ -[SMMigrationRequest stringForPathGroupType:]
+ -[SMPaths allSystemRuleClaimedPaths]
+ -[SMPaths allSystemRuleCopyPaths]
+ -[SMPaths allSystemRuleKeepPaths]
+ -[SMPaths allSystemRuleKillPaths]
+ -[SMPaths allSystemRuleToolPaths]
+ -[SMPaths allSystemRuleUserPaths]
+ -[SMPathsDirectoryClassifier containsSystemRuleClaimedFiles]
+ -[SMPathsDirectoryClassifier setContainsSystemRuleClaimedFiles:]
+ -[SMSystemRulePluginHandler executePluginWithCompletion]
+ -[SMSystemRulePluginHandler finishWaitingForPlugin]
+ -[SMSystemRulePluginHandler pluginQueue]
+ -[SMSystemRulePluginHandler pluginSemaphore]
+ -[SMSystemRulePluginHandler setPluginQueue:]
+ -[SMSystemRulePluginHandler setPluginSemaphore:]
+ -[SMSystem_Daemon_Network formatConnectionForSummary:]
+ -[SMSystem_Daemon_Network shouldAdjustInterfaceEnumForFireWireShift]
+ -[SMSystem_Daemon_Windows setWindowsSessionID:]
+ -[SMSystem_Daemon_Windows windowsSessionID]
+ -[SMTelemetryHandler recordErrorSignature:]
+ -[SMTelemetryHandler recordIsManagedRun:]
+ -[SMTelemetryHandler recordMigrationSelections:]
+ -[SMTelemetryHandler recordWindowsSessionID:]
+ -[SMTelemetryPayload copiesCustomFiles]
+ -[SMTelemetryPayload copiesHomeDirectories]
+ -[SMTelemetryPayload copiesMachineSettings]
+ -[SMTelemetryPayload copiesNetworkSettings]
+ -[SMTelemetryPayload copiesPrinterSettings]
+ -[SMTelemetryPayload copiesSecuritySettings]
+ -[SMTelemetryPayload copiesTimeZoneSettings]
+ -[SMTelemetryPayload copiesUsers]
+ -[SMTelemetryPayload errorSignature]
+ -[SMTelemetryPayload isManagedRun]
+ -[SMTelemetryPayload setCopiesCustomFiles:]
+ -[SMTelemetryPayload setCopiesHomeDirectories:]
+ -[SMTelemetryPayload setCopiesMachineSettings:]
+ -[SMTelemetryPayload setCopiesNetworkSettings:]
+ -[SMTelemetryPayload setCopiesPrinterSettings:]
+ -[SMTelemetryPayload setCopiesSecuritySettings:]
+ -[SMTelemetryPayload setCopiesTimeZoneSettings:]
+ -[SMTelemetryPayload setCopiesUsers:]
+ -[SMTelemetryPayload setErrorSignature:]
+ -[SMTelemetryPayload setIsManagedRun:]
+ -[SMTelemetryPayload setWindowsSessionID:]
+ -[SMTelemetryPayload windowsSessionID]
+ -[SMUIDGIDTranslator managedUserGID]
+ -[SMUIDGIDTranslator managedUserUID:andGID:]
+ -[SMUIDGIDTranslator managedUserUID]
+ -[SMUIDGIDTranslator setManagedUserGID:]
+ -[SMUIDGIDTranslator setManagedUserUID:]
+ -[SMUserMatch .cxx_destruct]
+ -[SMUserMatch confidenceScore]
+ -[SMUserMatch description]
+ -[SMUserMatch displayName]
+ -[SMUserMatch initWithConfidenceScore:matchReason:smUser:]
+ -[SMUserMatch isAdmin]
+ -[SMUserMatch isAutoMatch]
+ -[SMUserMatch isFileVaultEnabled]
+ -[SMUserMatch matchReason]
+ -[SMUserMatch shortName]
+ -[SMUserMatch uid]
+ GCC_except_table102
+ GCC_except_table159
+ GCC_except_table28
+ GCC_except_table35
+ GCC_except_table47
+ GCC_except_table69
+ GCC_except_table72
+ GCC_except_table81
+ OBJC_IVAR_$_MacMigrationDaemonCoreAdditions._managementListener
+ OBJC_IVAR_$_SMCustomizeTree_Client._managedConfig
+ OBJC_IVAR_$_SMDManagement_XPCClientConnection._managementDefaults
+ OBJC_IVAR_$_SMMacCustomizeTree_Client._userRecommendedForManagedMigration
+ OBJC_IVAR_$_SMManagedMigrationConfig._declarationKeys
+ OBJC_IVAR_$_SMManagedMigrationConfig._excludedAccounts
+ OBJC_IVAR_$_SMManagedMigrationConfig._excludedPaths
+ OBJC_IVAR_$_SMManagedMigrationConfig._requiredPaths
+ OBJC_IVAR_$_SMManagedMigrationConfig._shouldDoManagedMigration
+ OBJC_IVAR_$_SMManagedMigrationConfig._shouldMigrateOtherFiles
+ OBJC_IVAR_$_SMManagedMigrationConfig._shouldMigrateSecurityPrivacySettings
+ OBJC_IVAR_$_SMManagedMigrationStatus._completedDataSize
+ OBJC_IVAR_$_SMManagedMigrationStatus._completedFileCount
+ OBJC_IVAR_$_SMManagedMigrationStatus._errors
+ OBJC_IVAR_$_SMManagedMigrationStatus._migrationCompletionTime
+ OBJC_IVAR_$_SMManagedMigrationStatus._migrationStartTime
+ OBJC_IVAR_$_SMManagedMigrationStatus._migrationState
+ OBJC_IVAR_$_SMManagedMigrationStatus._sourceUser
+ OBJC_IVAR_$_SMManagedMigrationStatus._targetUser
+ OBJC_IVAR_$_SMManagedMigrationStatus._totalDataSize
+ OBJC_IVAR_$_SMManagedMigrationStatus._totalFileCount
+ OBJC_IVAR_$_SMManagedMigrationXPCClient._daemonConnection
+ OBJC_IVAR_$_SMManagedMigrationXPCClient._daemonInterface
+ OBJC_IVAR_$_SMManagedMigrationXPCClient._daemonProxy
+ OBJC_IVAR_$_SMManagedMigrationXPCClient._exportedInterface
+ OBJC_IVAR_$_SMManagedMigrationXPCClient._isForTesting
+ OBJC_IVAR_$_SMManagedMigrationXPCClient._lastProcessName
+ OBJC_IVAR_$_SMMigrationRequest._managedConfig
+ OBJC_IVAR_$_SMMigrationRequest._managedTargetUsername
+ OBJC_IVAR_$_SMMigrationRequest._mostRecentlySavedBootTime
+ OBJC_IVAR_$_SMPathsDirectoryClassifier._containsSystemRuleClaimedFiles
+ OBJC_IVAR_$_SMSystemRulePluginHandler._pluginQueue
+ OBJC_IVAR_$_SMSystemRulePluginHandler._pluginSemaphore
+ OBJC_IVAR_$_SMSystem_Daemon_Windows._windowsSessionID
+ OBJC_IVAR_$_SMTelemetryPayload._copiesCustomFiles
+ OBJC_IVAR_$_SMTelemetryPayload._copiesHomeDirectories
+ OBJC_IVAR_$_SMTelemetryPayload._copiesMachineSettings
+ OBJC_IVAR_$_SMTelemetryPayload._copiesNetworkSettings
+ OBJC_IVAR_$_SMTelemetryPayload._copiesPrinterSettings
+ OBJC_IVAR_$_SMTelemetryPayload._copiesSecuritySettings
+ OBJC_IVAR_$_SMTelemetryPayload._copiesTimeZoneSettings
+ OBJC_IVAR_$_SMTelemetryPayload._copiesUsers
+ OBJC_IVAR_$_SMTelemetryPayload._errorSignature
+ OBJC_IVAR_$_SMTelemetryPayload._isManagedRun
+ OBJC_IVAR_$_SMTelemetryPayload._windowsSessionID
+ OBJC_IVAR_$_SMUIDGIDTranslator._managedUserGID
+ OBJC_IVAR_$_SMUIDGIDTranslator._managedUserUID
+ OBJC_IVAR_$_SMUserMatch._confidenceScore
+ OBJC_IVAR_$_SMUserMatch._displayName
+ OBJC_IVAR_$_SMUserMatch._isAdmin
+ OBJC_IVAR_$_SMUserMatch._isFileVaultEnabled
+ OBJC_IVAR_$_SMUserMatch._matchReason
+ OBJC_IVAR_$_SMUserMatch._shortName
+ OBJC_IVAR_$_SMUserMatch._uid
+ _AnalyticsRolloverEvents
+ _OBJC_CLASS_$_NSConstantDoubleNumber
+ _OBJC_CLASS_$_NSPersonNameComponents
+ _OBJC_CLASS_$_NSPersonNameComponentsFormatter
+ _OBJC_CLASS_$_SMDManagement_XPCClientConnection
+ _OBJC_CLASS_$_SMManagedMigrationConfig
+ _OBJC_CLASS_$_SMManagedMigrationStatus
+ _OBJC_CLASS_$_SMManagedMigrationXPCClient
+ _OBJC_CLASS_$_SMManagedUserMatcher
+ _OBJC_CLASS_$_SMNNetworkSourceServer
+ _OBJC_CLASS_$_SMProgressUpdateThrottler
+ _OBJC_CLASS_$_SMUserMatch
+ _OBJC_METACLASS_$_SMDManagement_XPCClientConnection
+ _OBJC_METACLASS_$_SMManagedMigrationConfig
+ _OBJC_METACLASS_$_SMManagedMigrationStatus
+ _OBJC_METACLASS_$_SMManagedMigrationXPCClient
+ _OBJC_METACLASS_$_SMManagedUserMatcher
+ _OBJC_METACLASS_$_SMProgressUpdateThrottler
+ _OBJC_METACLASS_$_SMUserMatch
+ _OUTLINED_FUNCTION_0
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ _SMCopiesCustomFilesKey
+ _SMCopiesHomeDirectoriesKey
+ _SMCopiesMachineSettingsKey
+ _SMCopiesNetworkSettingsKey
+ _SMCopiesPrinterSettingsKey
+ _SMCopiesSecuritySettingsKey
+ _SMCopiesTimeZoneSettingsKey
+ _SMCopiesUsersKey
+ _SMEngineErrorDomain
+ _SMErrorSignature
+ _SMIsManagedRunKey
+ _SMWindowsSessionIDKey
+ __21-[SMEngine setState:]_block_invoke.41
+ __27-[SMPaths loadAllFakelinks]_block_invoke.251
+ __30-[SMPaths enumerateFilesystem]_block_invoke.323
+ __31-[SMEngine systemsAreAvailable]_block_invoke.147
+ __38-[SMEngine acceptNewMigrationRequest:]_block_invoke.181
+ __39-[SMEngine systemScannerRemovedSystem:]_block_invoke.102
+ __44+[SystemMigrationDaemon setupSignalHandlers]_block_invoke.cold.1
+ __53-[SMBluetoothServer peripheralManagerDidUpdateState:]_block_invoke.82
+ __56-[SystemMigrationDaemon performOnServiceQueue:blocking:]_block_invoke.35
+ __60-[SystemMigrationDaemon listener:shouldAcceptNewConnection:]_block_invoke.44
+ __60-[SystemMigrationDaemon listener:shouldAcceptNewConnection:]_block_invoke.46
+ __60-[SystemMigrationDaemon listener:shouldAcceptNewConnection:]_block_invoke_2.45
+ __71+[SMSandboxTools shoveSandboxAtPath:sandBoxPath:destinationPath:error:]_block_invoke.80
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSError_$_ErrorSignature
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSObject_$_ErrorAdditions
+ __OBJC_$_CATEGORY_NSError_$_ErrorSignature
+ __OBJC_$_CATEGORY_NSObject_$_ErrorAdditions
+ __OBJC_$_CLASS_METHODS_SMDManagement_XPCClientConnection
+ __OBJC_$_CLASS_METHODS_SMManagedMigrationConfig
+ __OBJC_$_CLASS_METHODS_SMManagedMigrationStatus
+ __OBJC_$_CLASS_METHODS_SMManagedUserMatcher
+ __OBJC_$_CLASS_METHODS_SMProgressUpdateThrottler
+ __OBJC_$_CLASS_METHODS_SystemMigrationDaemon(TerminationHandling)
+ __OBJC_$_CLASS_PROP_LIST_SMManagedMigrationConfig
+ __OBJC_$_CLASS_PROP_LIST_SMManagedMigrationStatus
+ __OBJC_$_INSTANCE_METHODS_SMDManagement_XPCClientConnection
+ __OBJC_$_INSTANCE_METHODS_SMManagedMigrationConfig
+ __OBJC_$_INSTANCE_METHODS_SMManagedMigrationStatus
+ __OBJC_$_INSTANCE_METHODS_SMManagedMigrationXPCClient
+ __OBJC_$_INSTANCE_METHODS_SMUserMatch
+ __OBJC_$_INSTANCE_VARIABLES_SMDManagement_XPCClientConnection
+ __OBJC_$_INSTANCE_VARIABLES_SMManagedMigrationConfig
+ __OBJC_$_INSTANCE_VARIABLES_SMManagedMigrationStatus
+ __OBJC_$_INSTANCE_VARIABLES_SMManagedMigrationXPCClient
+ __OBJC_$_INSTANCE_VARIABLES_SMUserMatch
+ __OBJC_$_PROP_LIST_SMDManagement_XPCClientConnection
+ __OBJC_$_PROP_LIST_SMManagedMigrationConfig
+ __OBJC_$_PROP_LIST_SMManagedMigrationStatus
+ __OBJC_$_PROP_LIST_SMManagedMigrationXPCClient
+ __OBJC_$_PROP_LIST_SMUserMatch
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SMDManagementProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SMDManagementProtocol
+ __OBJC_$_PROTOCOL_REFS_SMDManagementProtocol
+ __OBJC_CLASS_PROTOCOLS_$_SMDManagement_XPCClientConnection
+ __OBJC_CLASS_PROTOCOLS_$_SMManagedMigrationConfig
+ __OBJC_CLASS_PROTOCOLS_$_SMManagedMigrationStatus
+ __OBJC_CLASS_RO_$_SMDManagement_XPCClientConnection
+ __OBJC_CLASS_RO_$_SMManagedMigrationConfig
+ __OBJC_CLASS_RO_$_SMManagedMigrationStatus
+ __OBJC_CLASS_RO_$_SMManagedMigrationXPCClient
+ __OBJC_CLASS_RO_$_SMManagedUserMatcher
+ __OBJC_CLASS_RO_$_SMProgressUpdateThrottler
+ __OBJC_CLASS_RO_$_SMUserMatch
+ __OBJC_LABEL_PROTOCOL_$_SMDManagementProtocol
+ __OBJC_METACLASS_RO_$_SMDManagement_XPCClientConnection
+ __OBJC_METACLASS_RO_$_SMManagedMigrationConfig
+ __OBJC_METACLASS_RO_$_SMManagedMigrationStatus
+ __OBJC_METACLASS_RO_$_SMManagedMigrationXPCClient
+ __OBJC_METACLASS_RO_$_SMManagedUserMatcher
+ __OBJC_METACLASS_RO_$_SMProgressUpdateThrottler
+ __OBJC_METACLASS_RO_$_SMUserMatch
+ __OBJC_PROTOCOL_$_SMDManagementProtocol
+ __OBJC_PROTOCOL_REFERENCE_$_SMDManagementProtocol
+ ___32-[SMEngine logMigrationVersions]_block_invoke
+ ___32-[SMManagedMigrationConfig init]_block_invoke
+ ___33-[SMPaths allSystemRuleCopyPaths]_block_invoke
+ ___33-[SMPaths allSystemRuleKeepPaths]_block_invoke
+ ___33-[SMPaths allSystemRuleKillPaths]_block_invoke
+ ___33-[SMPaths allSystemRuleToolPaths]_block_invoke
+ ___33-[SMPaths allSystemRuleToolPaths]_block_invoke_2
+ ___33-[SMPaths allSystemRuleUserPaths]_block_invoke
+ ___43-[SMManagedMigrationStatus populateFromMDM]_block_invoke
+ ___44+[SystemMigrationDaemon setupSignalHandlers]_block_invoke
+ ___44-[SMManagedMigrationStatus persistAndNotify]_block_invoke
+ ___46-[SMManagedMigrationXPCClient connectToDaemon]_block_invoke
+ ___48+[SMManagedUserMatcher sortMatchesByConfidence:]_block_invoke
+ ___56-[SMSystemRulePluginHandler executePluginWithCompletion]_block_invoke
+ ___56-[SMSystemRulePluginHandler executePluginWithCompletion]_block_invoke_2
+ ___66-[SMManagedMigrationConfig updateWithMDMConfig:completionHandler:]_block_invoke
+ ___69+[SystemMigrationDaemon(TerminationHandling) getClientConnectionInfo]_block_invoke
+ ___70+[SystemMigrationDaemon(TerminationHandling) setupSignalEventHandlers]_block_invoke
+ ___70+[SystemMigrationDaemon(TerminationHandling) setupSignalEventHandlers]_block_invoke_2
+ ___78-[SMManagedMigrationConfig removeManagedMigrationConfigWithCompletionHandler:]_block_invoke
+ ___block_descriptor_32_e37_q24?0"SMUserMatch"8"SMUserMatch"16l
+ ___block_descriptor_40_e8_32s_e20_v20?0B8"NSError"12l
+ ___block_descriptor_48_e8_32s40s_e22_v16?0"NSDictionary"8l
+ __block_literal_global.103
+ __block_literal_global.134
+ __block_literal_global.136
+ __block_literal_global.141
+ __block_literal_global.2
+ __block_literal_global.229
+ __block_literal_global.230
+ __block_literal_global.30
+ __dispatch_source_type_signal
+ __os_log_error_impl
+ __swift_FORCE_LOAD_$_swiftAccelerate
+ __swift_FORCE_LOAD_$_swiftAccelerate_$_SystemMigration
+ __swift_FORCE_LOAD_$_swiftCoreImage
+ __swift_FORCE_LOAD_$_swiftCoreImage_$_SystemMigration
+ __swift_FORCE_LOAD_$_swiftMetal
+ __swift_FORCE_LOAD_$_swiftMetal_$_SystemMigration
+ __swift_FORCE_LOAD_$_swiftOSLog
+ __swift_FORCE_LOAD_$_swiftOSLog_$_SystemMigration
+ __swift_FORCE_LOAD_$_swiftQuartzCore
+ __swift_FORCE_LOAD_$_swiftQuartzCore_$_SystemMigration
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_SystemMigration
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers_$_SystemMigration
+ __swift_FORCE_LOAD_$_swiftsimd
+ __swift_FORCE_LOAD_$_swiftsimd_$_SystemMigration
+ _clientConnections
+ _getpid
+ _host_page_size
+ _host_statistics64
+ _kODAttributeTypeFullName
+ _kODAttributeTypeNFSHomeDirectory
+ _kODAttributeTypePrimaryGroupID
+ _kODAttributeTypeRecordName
+ _kODAttributeTypeUniqueID
+ _mach_host_self
+ _notify_post
+ _objc_msgSend$allSystemRuleClaimedPaths
+ _objc_msgSend$allSystemRuleCopyPaths
+ _objc_msgSend$allSystemRuleKeepPaths
+ _objc_msgSend$allSystemRuleKillPaths
+ _objc_msgSend$allSystemRuleToolPaths
+ _objc_msgSend$allSystemRuleUserPaths
+ _objc_msgSend$boolValueFromReply:forKey:
+ _objc_msgSend$briefDescriptionForCapabilities:
+ _objc_msgSend$completedDataSize
+ _objc_msgSend$completedFileCount
+ _objc_msgSend$componentsSeparatedByCharactersInSet:
+ _objc_msgSend$confidenceScore
+ _objc_msgSend$configureReconnectTimeoutsDisablePrimaryReconnect:disableNetworkQoS:
+ _objc_msgSend$connectionName
+ _objc_msgSend$containsSystemRuleClaimedFiles
+ _objc_msgSend$createAutoMatchForSourceUser:targetUser:
+ _objc_msgSend$createMatchFromResult:smUser:
+ _objc_msgSend$dataWithContentsOfURL:options:error:
+ _objc_msgSend$dataWithPropertyList:format:options:error:
+ _objc_msgSend$dateWithTimeIntervalSince1970:
+ _objc_msgSend$declarationKeys
+ _objc_msgSend$decodeIntegerForKey:
+ _objc_msgSend$defaultSession
+ _objc_msgSend$deleteCharactersInRange:
+ _objc_msgSend$dictionaryWithValuesForKeys:
+ _objc_msgSend$encodeInteger:forKey:
+ _objc_msgSend$ensureMatchedUserIsSelected
+ _objc_msgSend$enumerateLocalUsersWithExcludedAccounts:
+ _objc_msgSend$errorSignature
+ _objc_msgSend$errors
+ _objc_msgSend$excludedAccounts
+ _objc_msgSend$executeUniversalMigrationRules
+ _objc_msgSend$familyName
+ _objc_msgSend$fileGroupingPathsDescription
+ _objc_msgSend$findMatchesForSourceUsers:
+ _objc_msgSend$fixPathsInPlist:pattern:replacement:ownershipAttributes:
+ _objc_msgSend$fixUserNamePathsInPreferences:fromUserName:toUserName:userID:groupID:
+ _objc_msgSend$formatConnectionForSummary:
+ _objc_msgSend$formatLTID:withLabel:
+ _objc_msgSend$fullNameFromODRecord:
+ _objc_msgSend$generateStepsForEngineForMac:mustGenerateUserStep:mustGenerateMachineSettingsStep:mustGenerateAppsFileStep:mustDoManagedMigration:
+ _objc_msgSend$getClientConnectionInfo
+ _objc_msgSend$getExcludedAccountsSet
+ _objc_msgSend$getInnermostErrorDescriptionFrom:
+ _objc_msgSend$getMDMConfigWithReply:
+ _objc_msgSend$getMDMStatusWithReply:
+ _objc_msgSend$getMemoryInfo
+ _objc_msgSend$getMigrationStateInfo
+ _objc_msgSend$getProcessInfo
+ _objc_msgSend$givenName
+ _objc_msgSend$handleTerminationSignal:
+ _objc_msgSend$hasValidHomeDirectoryForODRecord:
+ _objc_msgSend$homeDirectoryFromODRecord:
+ _objc_msgSend$humanReadableInterfaceType:
+ _objc_msgSend$initWithConfidenceScore:matchReason:smUser:
+ _objc_msgSend$initWithDiskImageURL:qos:
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$isAccountExcluded:excludedAccounts:
+ _objc_msgSend$isAdmin
+ _objc_msgSend$isAutoMatch
+ _objc_msgSend$isFileVaultEnabled
+ _objc_msgSend$isForTesting
+ _objc_msgSend$isManagedMigrationEnabled
+ _objc_msgSend$isManagedRun
+ _objc_msgSend$isSampling
+ _objc_msgSend$lastProcessName
+ _objc_msgSend$logMigrationVersions
+ _objc_msgSend$logSandboxContentsAtPath:
+ _objc_msgSend$logTerminationDiagnosticsForSignal:
+ _objc_msgSend$managedConfig
+ _objc_msgSend$managedTargetUsername
+ _objc_msgSend$managedUserGID
+ _objc_msgSend$managedUserUID
+ _objc_msgSend$managedUserUID:andGID:
+ _objc_msgSend$managementDefaults
+ _objc_msgSend$managementListener
+ _objc_msgSend$matchReason
+ _objc_msgSend$matchSourceUsers:toTargetUser:
+ _objc_msgSend$migrateDZ
+ _objc_msgSend$migrationCompletionTime
+ _objc_msgSend$migrationStartTime
+ _objc_msgSend$migrationState
+ _objc_msgSend$mostRecentlySavedBootTime
+ _objc_msgSend$nodeWithSession:type:error:
+ _objc_msgSend$normalizeNameForComparison:
+ _objc_msgSend$objectContainsPattern:inObject:
+ _objc_msgSend$objectValueOrNilFromReply:forKey:
+ _objc_msgSend$operatingSystemVersionString
+ _objc_msgSend$parseNameComponents:
+ _objc_msgSend$persistAndNotify
+ _objc_msgSend$personNameComponentsFromString:
+ _objc_msgSend$populateFromMDM
+ _objc_msgSend$postFinalManagedStatus
+ _objc_msgSend$processName
+ _objc_msgSend$processObject:replacePattern:withReplacement:clearBookmarksForPattern:
+ _objc_msgSend$recordErrorSignature:
+ _objc_msgSend$recordIsManagedRun:
+ _objc_msgSend$recordMigrationSelections:
+ _objc_msgSend$recordWindowsSessionID:
+ _objc_msgSend$remoteInterfaceName
+ _objc_msgSend$removeMDMConfigWithReply:
+ _objc_msgSend$requiredPaths
+ _objc_msgSend$resetToDefaults
+ _objc_msgSend$runWithCompletion:
+ _objc_msgSend$scoreUserMatchWithSourceFullName:sourceShortName:targetFullName:targetShortName:isFileVaultUser:
+ _objc_msgSend$setBool:forKey:
+ _objc_msgSend$setCompletedDataSize:
+ _objc_msgSend$setContainsSystemRuleClaimedFiles:
+ _objc_msgSend$setDeclarationKeys:
+ _objc_msgSend$setErrorSignature:
+ _objc_msgSend$setErrors:
+ _objc_msgSend$setExcludedAccounts:
+ _objc_msgSend$setExcludedPaths:
+ _objc_msgSend$setGivenName:
+ _objc_msgSend$setInteger:forKey:
+ _objc_msgSend$setIsForTesting:
+ _objc_msgSend$setIsManagedRun:
+ _objc_msgSend$setLastProcessName:
+ _objc_msgSend$setMDMConfigWithConfig:reply:
+ _objc_msgSend$setMDMStatusWithStatus:reply:
+ _objc_msgSend$setManagedConfig:
+ _objc_msgSend$setManagedTargetUsername:
+ _objc_msgSend$setManagedUserGID:
+ _objc_msgSend$setManagedUserUID:
+ _objc_msgSend$setManagementDefaults:
+ _objc_msgSend$setManagementListener:
+ _objc_msgSend$setMigrationCompletionTime:
+ _objc_msgSend$setMigrationStartTime:
+ _objc_msgSend$setMigrationState:
+ _objc_msgSend$setMostRecentlySavedBootTime:
+ _objc_msgSend$setRequiredPaths:
+ _objc_msgSend$setShouldDoManagedMigration:
+ _objc_msgSend$setShouldMigrateOtherFiles:
+ _objc_msgSend$setShouldMigrateSecurityPrivacySettings:
+ _objc_msgSend$setSourceUser:
+ _objc_msgSend$setTargetUser:
+ _objc_msgSend$setTotalDataSize:
+ _objc_msgSend$setUserRecommendedForManagedMigration:
+ _objc_msgSend$setWindowsSessionID:
+ _objc_msgSend$setupSignalEventHandlers
+ _objc_msgSend$setupSignalHandlers
+ _objc_msgSend$shortName
+ _objc_msgSend$shortNameFromODRecord:
+ _objc_msgSend$shouldAdjustInterfaceEnumForFireWireShift
+ _objc_msgSend$shouldDoManagedMigration
+ _objc_msgSend$shouldMigrateOtherFiles
+ _objc_msgSend$shouldMigrateSecurityPrivacySettings
+ _objc_msgSend$shouldSendProgressUpdate:lastUpdate:
+ _objc_msgSend$sm_engineErrorWithMessage:code:
+ _objc_msgSend$sm_engineErrorWithMessage:code:underlyingError:
+ _objc_msgSend$sm_errorWithMessage:
+ _objc_msgSend$sm_notEnoughFreeSpaceOnTargetErrorWithLocalizedMessage:
+ _objc_msgSend$sm_signature
+ _objc_msgSend$sm_stepError:phase:
+ _objc_msgSend$sm_stepErrorWithMessage:code:
+ _objc_msgSend$sm_stepErrorWithMessage:code:underlyingError:
+ _objc_msgSend$sm_stepFatalErrorWithMessage:
+ _objc_msgSend$sm_stepFatalErrorWithMessage:underlyingError:addToWarnings:
+ _objc_msgSend$sm_stepFileCopyWarningWithMessage:
+ _objc_msgSend$sm_stepFileCopyWarningWithMessage:addToWarnings:
+ _objc_msgSend$sm_stepWarningWithMessage:
+ _objc_msgSend$sm_stepWarningWithMessage:addToWarnings:
+ _objc_msgSend$sm_stepWarningWithMessage:underlyingError:addToWarnings:
+ _objc_msgSend$sm_userCanceledErrorWithLocalizedMessage:
+ _objc_msgSend$sortMatchesByConfidence:
+ _objc_msgSend$sourceUser
+ _objc_msgSend$stringForPathGroupType:
+ _objc_msgSend$targetUser
+ _objc_msgSend$timeIntervalSinceDate:
+ _objc_msgSend$totalDataSize
+ _objc_msgSend$uidFromODRecord:
+ _objc_msgSend$underlyingErrors
+ _objc_msgSend$whitespaceCharacterSet
+ _objc_msgSend$windowsSessionID
+ _serviceQueue
+ _sigintSource
+ _signalQueue
+ _sigtermSource
+ setupSignalHandlers.onceToken
- +[SMConfMigrator confMigratorDictionary]
- +[SMConfMigrator confMigratorDictionary].cold.1
- +[SMConfMigrator configurationsWithRequiredRules:]
- +[SMConfMigrator stringBySubstitutingEnvironmentVariablesInString:environment:]
- +[SMConfMigratorRule supportsSecureCoding]
- +[SMEngineStepHelper generateStepsForEngineForMac:mustGenerateUserStep:mustGenerateMachineSettingsStep:mustGenerateAppsFileStep:]
- -[SMConfMigrator .cxx_destruct]
- -[SMConfMigrator allApplicableRules:]
- -[SMConfMigrator destination]
- -[SMConfMigrator executeToolAtPath:withArguments:andCopyPath:]
- -[SMConfMigrator executeToolAtPath:withArguments:andCopyPath:usingDeferral:allowSIP:]
- -[SMConfMigrator initWithSource:destination:]
- -[SMConfMigrator longTermDestinationSystemIdentifier]
- -[SMConfMigrator longTermSourceSystemIdentifier]
- -[SMConfMigrator migrateAllSettingsWithGroupName:]
- -[SMConfMigrator migrateWithRule:]
- -[SMConfMigrator setSynthesizedLegacyServerRules:]
- -[SMConfMigrator source]
- -[SMConfMigrator synthesizeLegacyServerRulesFromPather:]
- -[SMConfMigrator synthesizedLegacyServerRules]
- -[SMConfMigratorRule .cxx_destruct]
- -[SMConfMigratorRule actionType]
- -[SMConfMigratorRule allowSIP]
- -[SMConfMigratorRule alternateDestination]
- -[SMConfMigratorRule attemptedPluginLoad]
- -[SMConfMigratorRule children]
- -[SMConfMigratorRule context]
- -[SMConfMigratorRule defaultedCopyRule]
- -[SMConfMigratorRule deferredCopy]
- -[SMConfMigratorRule description]
- -[SMConfMigratorRule disableMigratedVersion]
- -[SMConfMigratorRule disallowedSourceVersions]
- -[SMConfMigratorRule encodeWithCoder:]
- -[SMConfMigratorRule identifier]
- -[SMConfMigratorRule initWithCoder:]
- -[SMConfMigratorRule initWithConfDict:]
- -[SMConfMigratorRule isDefaultedCopyRule]
- -[SMConfMigratorRule maximumSourceVersion]
- -[SMConfMigratorRule minimumSourceVersion]
- -[SMConfMigratorRule overwriteExistingPath]
- -[SMConfMigratorRule path]
- -[SMConfMigratorRule plugin]
- -[SMConfMigratorRule runsAfterRestart]
- -[SMConfMigratorRule setActionType:]
- -[SMConfMigratorRule setAllowSIP:]
- -[SMConfMigratorRule setAlternateDestination:]
- -[SMConfMigratorRule setAttemptedPluginLoad:]
- -[SMConfMigratorRule setChildren:]
- -[SMConfMigratorRule setContext:]
- -[SMConfMigratorRule setDeferredCopy:]
- -[SMConfMigratorRule setDisableMigratedVersion:]
- -[SMConfMigratorRule setDisallowedSourceVersions:]
- -[SMConfMigratorRule setIdentifier:]
- -[SMConfMigratorRule setMaximumSourceVersion:]
- -[SMConfMigratorRule setMinimumSourceVersion:]
- -[SMConfMigratorRule setOverwriteExistingPath:]
- -[SMConfMigratorRule setPath:]
- -[SMConfMigratorRule setPlugin:]
- -[SMConfMigratorRule setRunsAfterRestart:]
- -[SMConfMigratorRule setSkipChecksums:]
- -[SMConfMigratorRule setSkipIfDestinationExists:]
- -[SMConfMigratorRule setSkipIfLegacyServer:]
- -[SMConfMigratorRule setSkipIfOlderThan:]
- -[SMConfMigratorRule setToolArguments:]
- -[SMConfMigratorRule setToolPath:]
- -[SMConfMigratorRule skipChecksums]
- -[SMConfMigratorRule skipIfDestinationExists]
- -[SMConfMigratorRule skipIfLegacyServer]
- -[SMConfMigratorRule skipIfOlderThan]
- -[SMConfMigratorRule supportedFromSystem:toSystem:ofType:]
- -[SMConfMigratorRule toolArguments]
- -[SMConfMigratorRule toolPath]
- -[SMEngine errorWithMessage:]
- -[SMEngine errorWithMessage:underlyingError:]
- -[SMEngine fdeNeedsToBeReeanbled]
- -[SMEngine notEnoughFreeSpaceOnTargetError]
- -[SMEngine stepError:exception:phase:]
- -[SMEngine userCanceledError]
- -[SMEngineStep errorWithMessage:code:]
- -[SMEngineStep errorWithMessage:code:underlyingError:]
- -[SMEngineStep fatalErrorWithMessage:]
- -[SMEngineStep fatalErrorWithMessage:underlyingError:]
- -[SMEngineStep warningWithMessage:]
- -[SMEngineStep warningWithMessage:underlyingError:]
- -[SMMigrateSystemInfoStep confMigrator]
- -[SMMigrateSystemInfoStep executeKeychainPlugin]
- -[SMMigrateSystemInfoStep setConfMigrator:]
- -[SMMigrateUserHomesStep createCopierForUser:relativeTargetHome:]
- -[SMMigrationRequest bootTime]
- -[SMMigrationRequest setBootTime:]
- -[SMNetworkSourceProxy childrenAtPath:omittingSubpaths:excludingSystemPaths:expandingBundles:]
- -[SMNetworkSourceProxy directoriesAtPath:]
- -[SMNetworkSourceProxy freeSize]
- -[SMNetworkSourceProxy incompatibleAppsInfoForPaths:]
- -[SMNetworkSourceProxy itemCRCsAtPaths:]
- -[SMNetworkSourceProxy itemExistsAtPath:]
- -[SMNetworkSourceProxy removeSplitForkCacheAtPath:]
- -[SMNetworkSourceProxy shouldSendProgressUpdate:]
- -[SMNetworkSourceProxy sizeForAbsolutePath:]
- -[SMNetworkSourceProxy systemPaths]
- -[SMNetworkSourceProxy usedSize]
- -[SMPaths _filteredPathOverridesFromMigrationData:]
- -[SMPaths allApplicableConfMigratorRules]
- -[SMPaths allConfMigratorClaimedPaths]
- -[SMPaths allConfMigratorCopyPaths]
- -[SMPaths allConfMigratorKeepPaths]
- -[SMPaths allConfMigratorKillPaths]
- -[SMPaths allConfMigratorToolPaths]
- -[SMPaths allConfMigratorUserPaths]
- -[SMPaths confMigrator]
- -[SMPaths setConfMigrator:]
- -[SMPathsDirectoryClassifier containsConfMigratorClaimedFiles]
- -[SMPathsDirectoryClassifier setContainsConfMigratorClaimedFiles:]
- -[SMSystemRule disableMigratedVersion]
- -[SMSystemRule needsValidation]
- -[SMSystemRule skipIfOlderThan]
- -[SMSystemRule sortOrder]
- -[SMSystemRule symlinkAllowed]
- -[SMSystemScanner getLostGrandParentClassName]
- -[SMSystemScanner matchSMSystem:]
- -[SMSystemScanner registerAlreadyMountedBackups:]
- -[SMSystemScanner removeSystemWithPrimaryIdentifier:withSystemList:]
- -[SMSystemScanner startScanning]
- -[SMSystemScanner stopScanning]
- -[SMTelemetryHandler recordDataSize:]
- -[SMTelemetryHandler recordError:]
- -[SMTelemetryHandler recordNewRulesEngineRun:]
- -[SMTelemetryPayload dataSize]
- -[SMTelemetryPayload errorCode]
- -[SMTelemetryPayload isNewRulesEngineEnabled]
- -[SMTelemetryPayload setDataSize:]
- -[SMTelemetryPayload setErrorCode:]
- -[SMTelemetryPayload setIsNewRulesEngineEnabled:]
- -[SystemMigrationDaemon clientConnections]
- -[SystemMigrationDaemon serviceQueue]
- -[SystemMigrationDaemon setClientConnections:]
- -[SystemMigrationDaemon setServiceQueue:]
- GCC_except_table110
- GCC_except_table162
- GCC_except_table71
- GCC_except_table74
- OBJC_IVAR_$_SMConfMigrator._longTermDestinationSystemIdentifier
- OBJC_IVAR_$_SMConfMigrator._longTermSourceSystemIdentifier
- OBJC_IVAR_$_SMConfMigrator._synthesizedLegacyServerRules
- OBJC_IVAR_$_SMConfMigratorRule._actionType
- OBJC_IVAR_$_SMConfMigratorRule._allowSIP
- OBJC_IVAR_$_SMConfMigratorRule._alternateDestination
- OBJC_IVAR_$_SMConfMigratorRule._attemptedPluginLoad
- OBJC_IVAR_$_SMConfMigratorRule._children
- OBJC_IVAR_$_SMConfMigratorRule._context
- OBJC_IVAR_$_SMConfMigratorRule._defaultedCopyRule
- OBJC_IVAR_$_SMConfMigratorRule._deferredCopy
- OBJC_IVAR_$_SMConfMigratorRule._disableMigratedVersion
- OBJC_IVAR_$_SMConfMigratorRule._disallowedSourceVersions
- OBJC_IVAR_$_SMConfMigratorRule._identifier
- OBJC_IVAR_$_SMConfMigratorRule._maximumSourceVersion
- OBJC_IVAR_$_SMConfMigratorRule._minimumSourceVersion
- OBJC_IVAR_$_SMConfMigratorRule._overwriteExistingPath
- OBJC_IVAR_$_SMConfMigratorRule._path
- OBJC_IVAR_$_SMConfMigratorRule._plugin
- OBJC_IVAR_$_SMConfMigratorRule._runsAfterRestart
- OBJC_IVAR_$_SMConfMigratorRule._skipChecksums
- OBJC_IVAR_$_SMConfMigratorRule._skipIfDestinationExists
- OBJC_IVAR_$_SMConfMigratorRule._skipIfLegacyServer
- OBJC_IVAR_$_SMConfMigratorRule._skipIfOlderThan
- OBJC_IVAR_$_SMConfMigratorRule._toolArguments
- OBJC_IVAR_$_SMConfMigratorRule._toolPath
- OBJC_IVAR_$_SMMigrateSystemInfoStep._confMigrator
- OBJC_IVAR_$_SMMigrationRequest._bootTime
- OBJC_IVAR_$_SMPaths._confMigrator
- OBJC_IVAR_$_SMPathsDirectoryClassifier._containsConfMigratorClaimedFiles
- OBJC_IVAR_$_SMSystemRule._disableMigratedVersion
- OBJC_IVAR_$_SMSystemRule._needsValidation
- OBJC_IVAR_$_SMSystemRule._skipIfOlderThan
- OBJC_IVAR_$_SMSystemRule._sortOrder
- OBJC_IVAR_$_SMSystemRule._symlinkAllowed
- OBJC_IVAR_$_SMTelemetryPayload._dataSize
- OBJC_IVAR_$_SMTelemetryPayload._errorCode
- OBJC_IVAR_$_SMTelemetryPayload._isNewRulesEngineEnabled
- OBJC_IVAR_$_SystemMigrationDaemon._clientConnections
- OBJC_IVAR_$_SystemMigrationDaemon._serviceQueue
- _OBJC_CLASS_$_SMAutoLoaderServer
- _OBJC_CLASS_$_SMConfMigrator
- _OBJC_CLASS_$_SMConfMigratorRule
- _OBJC_METACLASS_$_SMConfMigrator
- _OBJC_METACLASS_$_SMConfMigratorRule
- _SMCONF_MIG_SECTION_APPLICATIONS
- _SMCONF_MIG_SECTION_GENERAL
- _SMCONF_MIG_SECTION_INSTALLONLY
- _SMCONF_MIG_SECTION_MIGRATIONONLY
- _SMCONF_MIG_SECTION_NETSERVICES
- _SMCONF_MIG_SECTION_NETWORK
- _SMCONF_MIG_SECTION_TIME
- _SMDataSizeKey
- _SMErrorCodeKey
- _SMIsNewRulesEngineEnabled
- __21-[SMEngine setState:]_block_invoke.44
- __27-[SMPaths loadAllFakelinks]_block_invoke.287
- __30-[SMPaths enumerateFilesystem]_block_invoke.353
- __31-[SMEngine systemsAreAvailable]_block_invoke.150
- __38-[SMEngine acceptNewMigrationRequest:]_block_invoke.184
- __39-[SMEngine systemScannerRemovedSystem:]_block_invoke.105
- __53-[SMBluetoothServer peripheralManagerDidUpdateState:]_block_invoke.76
- __56-[SystemMigrationDaemon performOnServiceQueue:blocking:]_block_invoke.32
- __60-[SystemMigrationDaemon listener:shouldAcceptNewConnection:]_block_invoke.41
- __60-[SystemMigrationDaemon listener:shouldAcceptNewConnection:]_block_invoke.43
- __60-[SystemMigrationDaemon listener:shouldAcceptNewConnection:]_block_invoke_2.42
- __71+[SMSandboxTools shoveSandboxAtPath:sandBoxPath:destinationPath:error:]_block_invoke.74
- __OBJC_$_CLASS_METHODS_SMConfMigrator
- __OBJC_$_CLASS_METHODS_SMConfMigratorRule
- __OBJC_$_CLASS_METHODS_SystemMigrationDaemon
- __OBJC_$_CLASS_PROP_LIST_SMConfMigratorRule
- __OBJC_$_INSTANCE_METHODS_SMConfMigrator
- __OBJC_$_INSTANCE_METHODS_SMConfMigratorRule
- __OBJC_$_INSTANCE_VARIABLES_SMConfMigrator
- __OBJC_$_INSTANCE_VARIABLES_SMConfMigratorRule
- __OBJC_$_PROP_LIST_SMConfMigrator
- __OBJC_$_PROP_LIST_SMConfMigratorRule
- __OBJC_CLASS_PROTOCOLS_$_SMConfMigratorRule
- __OBJC_CLASS_RO_$_SMConfMigrator
- __OBJC_CLASS_RO_$_SMConfMigratorRule
- __OBJC_METACLASS_RO_$_SMConfMigrator
- __OBJC_METACLASS_RO_$_SMConfMigratorRule
- ___35-[SMPaths allConfMigratorCopyPaths]_block_invoke
- ___35-[SMPaths allConfMigratorKeepPaths]_block_invoke
- ___35-[SMPaths allConfMigratorKillPaths]_block_invoke
- ___35-[SMPaths allConfMigratorToolPaths]_block_invoke
- ___35-[SMPaths allConfMigratorToolPaths]_block_invoke_2
- ___35-[SMPaths allConfMigratorUserPaths]_block_invoke
- ___40+[SMConfMigrator confMigratorDictionary]_block_invoke
- ___49-[SMSystemScanner registerAlreadyMountedBackups:]_block_invoke
- ___68-[SMSystemScanner removeSystemWithPrimaryIdentifier:withSystemList:]_block_invoke
- __block_literal_global.130
- __block_literal_global.137
- __block_literal_global.139
- __block_literal_global.214
- __block_literal_global.256
- __block_literal_global.85
- _objc_msgSend$SM_compareBundleVersionsForPath:withPath:
- _objc_msgSend$_filteredPathOverridesFromMigrationData:
- _objc_msgSend$allApplicableConfMigratorRules
- _objc_msgSend$allApplicableRules:
- _objc_msgSend$allConfMigratorClaimedPaths
- _objc_msgSend$allConfMigratorCopyPaths
- _objc_msgSend$allConfMigratorKeepPaths
- _objc_msgSend$allConfMigratorKillPaths
- _objc_msgSend$allConfMigratorToolPaths
- _objc_msgSend$allConfMigratorUserPaths
- _objc_msgSend$allRuleGroups
- _objc_msgSend$alternateDestination
- _objc_msgSend$bootTime
- _objc_msgSend$children
- _objc_msgSend$clientConnections
- _objc_msgSend$componentsWithURL:resolvingAgainstBaseURL:
- _objc_msgSend$confMigrator
- _objc_msgSend$confMigratorDictionary
- _objc_msgSend$configurationsWithRequiredRules:
- _objc_msgSend$configureNetworkVolumeOptionsAndDisablePrimaryReconnect:
- _objc_msgSend$containsConfMigratorClaimedFiles
- _objc_msgSend$createCopierForUser:relativeTargetHome:
- _objc_msgSend$dataSize
- _objc_msgSend$decisionLog
- _objc_msgSend$decodeValueOfObjCType:at:
- _objc_msgSend$descriptionForActionID:
- _objc_msgSend$destination
- _objc_msgSend$disableMigratedVersion
- _objc_msgSend$disallowedSourceVersions
- _objc_msgSend$encodeValueOfObjCType:at:
- _objc_msgSend$errorCode
- _objc_msgSend$errorWithMessage:
- _objc_msgSend$errorWithMessage:code:
- _objc_msgSend$errorWithMessage:code:underlyingError:
- _objc_msgSend$errorWithMessage:underlyingError:
- _objc_msgSend$executeKeychainPlugin
- _objc_msgSend$executeToolAtPath:withArguments:andCopyPath:
- _objc_msgSend$fatalErrorWithMessage:underlyingError:
- _objc_msgSend$filteredSetUsingPredicate:
- _objc_msgSend$generateStepsForEngineForMac:mustGenerateUserStep:mustGenerateMachineSettingsStep:mustGenerateAppsFileStep:
- _objc_msgSend$initWithDiskImageURL:
- _objc_msgSend$initWithDomain:code:userInfo:
- _objc_msgSend$insertString:atIndex:
- _objc_msgSend$isNewRulesEngineEnabled
- _objc_msgSend$matches:
- _objc_msgSend$maximumSourceVersion
- _objc_msgSend$migrateAllSettingsWithGroupName:
- _objc_msgSend$migrateWithRule:
- _objc_msgSend$minimumSourceVersion
- _objc_msgSend$notEnoughFreeSpaceOnTargetError
- _objc_msgSend$pathOverridesPlistPath
- _objc_msgSend$recordDataSize:
- _objc_msgSend$recordError:
- _objc_msgSend$recordNewRulesEngineRun:
- _objc_msgSend$serviceQueue
- _objc_msgSend$setActionType:
- _objc_msgSend$setAllRuleGroups:
- _objc_msgSend$setAllowSIP:
- _objc_msgSend$setAlternateDestination:
- _objc_msgSend$setBootTime:
- _objc_msgSend$setClientConnections:
- _objc_msgSend$setConfMigrator:
- _objc_msgSend$setContainsConfMigratorClaimedFiles:
- _objc_msgSend$setDataSize:
- _objc_msgSend$setDecisionLog:
- _objc_msgSend$setDeferredCopy:
- _objc_msgSend$setDisableMigratedVersion:
- _objc_msgSend$setDisallowedSourceVersions:
- _objc_msgSend$setErrorCode:
- _objc_msgSend$setIsNewRulesEngineEnabled:
- _objc_msgSend$setMaximumSourceVersion:
- _objc_msgSend$setMinimumSourceVersion:
- _objc_msgSend$setOverwriteExistingPath:
- _objc_msgSend$setRunsAfterRestart:
- _objc_msgSend$setServiceQueue:
- _objc_msgSend$setSkipChecksums:
- _objc_msgSend$setSkipIfDestinationExists:
- _objc_msgSend$setSkipIfLegacyServer:
- _objc_msgSend$setSkipIfOlderThan:
- _objc_msgSend$setSynthesizedLegacyServerRules:
- _objc_msgSend$setToolArguments:
- _objc_msgSend$setToolPath:
- _objc_msgSend$shouldSendProgressUpdate:
- _objc_msgSend$skipChecksums
- _objc_msgSend$skipIfOlderThan
- _objc_msgSend$source
- _objc_msgSend$stepError:exception:phase:
- _objc_msgSend$supportedFromSystem:toSystem:ofType:
- _objc_msgSend$synthesizeLegacyServerRulesFromPather:
- _objc_msgSend$synthesizedLegacyServerRules
- _objc_msgSend$toolArguments
- _objc_msgSend$userCanceledError
- _objc_msgSend$warningWithMessage:
- _objc_msgSend$warningWithMessage:underlyingError:
- _objc_retainAutoreleaseReturnValue
- _termination_handler
- confMigratorDictionary.confMigratorDictionary
- confMigratorDictionary.onceToken

```
