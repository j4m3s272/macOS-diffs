## AppStoreDaemon

> `/System/Library/PrivateFrameworks/AppStoreDaemon.framework/Versions/A/AppStoreDaemon`

```diff

-12.3.3.0.0
-  __TEXT.__text: 0x5db4c
-  __TEXT.__auth_stubs: 0x6f0
-  __TEXT.__objc_methlist: 0x8dbc
-  __TEXT.__const: 0x1c8
-  __TEXT.__cstring: 0xf576
+12.4.27.0.0
+  __TEXT.__text: 0x6096c
+  __TEXT.__auth_stubs: 0x6e0
+  __TEXT.__objc_methlist: 0x9014
+  __TEXT.__const: 0x1e8
+  __TEXT.__cstring: 0x10bf0
   __TEXT.__swift5_typeref: 0xe
   __TEXT.__constg_swiftt: 0x28
-  __TEXT.__swift5_reflstr: 0x21
-  __TEXT.__swift5_fieldmd: 0x28
+  __TEXT.__swift5_reflstr: 0xe
+  __TEXT.__swift5_fieldmd: 0x1c
   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_types: 0x4
-  __TEXT.__gcc_except_tab: 0xbb4
-  __TEXT.__oslogstring: 0x2af6
-  __TEXT.__unwind_info: 0x1bd8
-  __TEXT.__objc_classname: 0x13b1
-  __TEXT.__objc_methname: 0x11b2c
-  __TEXT.__objc_methtype: 0x2d3d
-  __TEXT.__objc_stubs: 0x5d60
-  __DATA_CONST.__got: 0x410
-  __DATA_CONST.__const: 0x3b0
-  __DATA_CONST.__objc_classlist: 0x510
+  __TEXT.__gcc_except_tab: 0xbf4
+  __TEXT.__oslogstring: 0x2f3d
+  __TEXT.__unwind_info: 0x1b98
+  __TEXT.__objc_classname: 0x13dc
+  __TEXT.__objc_methname: 0x11fa2
+  __TEXT.__objc_methtype: 0x2db8
+  __TEXT.__objc_stubs: 0x5f20
+  __DATA_CONST.__got: 0x428
+  __DATA_CONST.__const: 0x3a8
+  __DATA_CONST.__objc_classlist: 0x528
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x160
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x39c8
+  __DATA_CONST.__objc_selrefs: 0x3aa8
   __DATA_CONST.__objc_protorefs: 0xc8
-  __DATA_CONST.__objc_superrefs: 0x280
+  __DATA_CONST.__objc_superrefs: 0x290
   __DATA_CONST.__objc_arraydata: 0x30
-  __AUTH_CONST.__auth_got: 0x388
+  __AUTH_CONST.__auth_got: 0x380
   __AUTH_CONST.__auth_ptr: 0x58
-  __AUTH_CONST.__const: 0x21f0
-  __AUTH_CONST.__cfstring: 0x43a0
-  __AUTH_CONST.__objc_const: 0x12800
+  __AUTH_CONST.__const: 0x2280
+  __AUTH_CONST.__cfstring: 0x4620
+  __AUTH_CONST.__objc_const: 0x12d80
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x14f0
-  __DATA.__objc_ivar: 0xc70
+  __AUTH.__objc_data: 0x1540
+  __DATA.__objc_ivar: 0xcc8
   __DATA.__data: 0x1098
   __DATA.__bss: 0x188
-  __DATA_DIRTY.__objc_ivar: 0x8c
-  __DATA_DIRTY.__objc_data: 0x1db0
+  __DATA_DIRTY.__objc_ivar: 0x84
+  __DATA_DIRTY.__objc_data: 0x1e50
   __DATA_DIRTY.__data: 0xc
-  __DATA_DIRTY.__bss: 0x178
+  __DATA_DIRTY.__bss: 0x188
   __DATA_DIRTY.__common: 0x168
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftAccelerate.dylib
-  - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 7D2F5CD0-92C5-3AA2-9BA3-496336645842
-  Functions: 3454
-  Symbols:   7083
+  UUID: EE39AACC-C8A4-3EFD-A89B-663BC371C0EA
+  Functions: 3500
+  Symbols:   7194
   CStrings:  0
 
Symbols:
+ +[ASDAnalytics getClientIdentifier]
+ +[ASDAnalytics reportDeprecatedAPIToInstallationService:]
+ +[ASDAnalytics reportDeprecatedAPIToLibraryService:]
+ +[ASDAppLedger sharedLedger]
+ +[ASDAppLedgerItem supportsSecureCoding]
+ +[ASDAppLedgerQuery supportsSecureCoding]
+ +[ASDAppLibrary launchApp:onDeviceWithPairingID:]
+ +[ASDAppLibrary launchApp:onDeviceWithPairingID:withResultHandler:]
+ +[ASDAppQuery queryForBetaAppsOnDeviceWithPairingID:]
+ +[ASDAppQuery queryForSystemAppsOnDeviceWithPairingID:]
+ +[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onDeviceWithPairingID:remoteDeviceID:usingServiceBroker:withResultHandler:]
+ +[ASDInstallApps _installApps:onDeviceWithPairingID:withCompletionHandler:]
+ -[ASDAppLedger initPrivate]
+ -[ASDAppLedger itemsMatchingQuery:completionHandler:]
+ -[ASDAppLedger itemsWithCompletionHandler:]
+ -[ASDAppLedgerItem .cxx_destruct]
+ -[ASDAppLedgerItem bundleID]
+ -[ASDAppLedgerItem bundleVersion]
+ -[ASDAppLedgerItem description]
+ -[ASDAppLedgerItem encodeWithCoder:]
+ -[ASDAppLedgerItem initWithBundleID:bundleVersion:itemID:versionID:installDate:lastLaunchDate:]
+ -[ASDAppLedgerItem initWithCoder:]
+ -[ASDAppLedgerItem installDate]
+ -[ASDAppLedgerItem itemID]
+ -[ASDAppLedgerItem lastLaunchDate]
+ -[ASDAppLedgerItem versionID]
+ -[ASDAppLedgerQuery .cxx_destruct]
+ -[ASDAppLedgerQuery copyWithZone:]
+ -[ASDAppLedgerQuery description]
+ -[ASDAppLedgerQuery encodeWithCoder:]
+ -[ASDAppLedgerQuery genreID]
+ -[ASDAppLedgerQuery genre]
+ -[ASDAppLedgerQuery initWithCoder:]
+ -[ASDAppLedgerQuery init]
+ -[ASDAppLedgerQuery installedSinceDate]
+ -[ASDAppLedgerQuery neverLaunched]
+ -[ASDAppLedgerQuery resultLimit]
+ -[ASDAppLedgerQuery setGenre:]
+ -[ASDAppLedgerQuery setGenreID:]
+ -[ASDAppLedgerQuery setInstalledSinceDate:]
+ -[ASDAppLedgerQuery setNeverLaunched:]
+ -[ASDAppLedgerQuery setResultLimit:]
+ -[ASDAppLedgerQuery setSortOrder:]
+ -[ASDAppLedgerQuery sortOrder]
+ -[ASDAppQuery _executeQueryWithPredicate:onDeviceWithPairingID:withCompletion:]
+ -[ASDAppQuery description]
+ -[ASDAppQueryExecutor executeQueryWithPredicate:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]
+ -[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]
+ -[ASDAppReviewAppMetadata bundleDirectoryName]
+ -[ASDAppReviewAppMetadata setBundleDirectoryName:]
+ -[ASDSystemAppMetadata isOneShot]
+ -[ASDSystemAppMetadata isUserWaiting]
+ -[ASDSystemAppMetadata setOneShot:]
+ -[ASDSystemAppMetadata setSuppressDialogs:]
+ -[ASDSystemAppMetadata setUserWaiting:]
+ -[ASDSystemAppMetadata suppressDialogs]
+ -[ASDSystemAppRequest isOneShot]
+ -[ASDSystemAppRequest isUserWaiting]
+ -[ASDSystemAppRequest setOneShot:]
+ -[ASDSystemAppRequest setSuppressDialogs:]
+ -[ASDSystemAppRequest setUserWaiting:]
+ -[ASDSystemAppRequest suppressDialogs]
+ -[ASDTestFlightAppMetadata bundleDirectoryName]
+ -[ASDTestFlightAppMetadata setBundleDirectoryName:]
+ GCC_except_table22
+ GCC_except_table27
+ GCC_except_table32
+ GCC_except_table35
+ GCC_except_table36
+ GCC_except_table40
+ GCC_except_table45
+ GCC_except_table46
+ GCC_except_table50
+ GCC_except_table52
+ GCC_except_table55
+ GCC_except_table59
+ GCC_except_table62
+ GCC_except_table71
+ GCC_except_table76
+ GCC_except_table79
+ GCC_except_table82
+ OBJC_IVAR_$_ASDAppLedgerItem._bundleID
+ OBJC_IVAR_$_ASDAppLedgerItem._bundleVersion
+ OBJC_IVAR_$_ASDAppLedgerItem._installDate
+ OBJC_IVAR_$_ASDAppLedgerItem._itemID
+ OBJC_IVAR_$_ASDAppLedgerItem._lastLaunchDate
+ OBJC_IVAR_$_ASDAppLedgerItem._versionID
+ OBJC_IVAR_$_ASDAppLedgerQuery._genre
+ OBJC_IVAR_$_ASDAppLedgerQuery._genreID
+ OBJC_IVAR_$_ASDAppLedgerQuery._installedSinceDate
+ OBJC_IVAR_$_ASDAppLedgerQuery._neverLaunched
+ OBJC_IVAR_$_ASDAppLedgerQuery._resultLimit
+ OBJC_IVAR_$_ASDAppLedgerQuery._sortOrder
+ OBJC_IVAR_$_ASDAppQuery._pairingID
+ OBJC_IVAR_$_ASDAppReviewAppMetadata._bundleDirectoryName
+ OBJC_IVAR_$_ASDLazyPromise._executor
+ OBJC_IVAR_$_ASDLazyPromise._scheduler
+ OBJC_IVAR_$_ASDSystemAppMetadata._oneShot
+ OBJC_IVAR_$_ASDSystemAppMetadata._suppressDialogs
+ OBJC_IVAR_$_ASDSystemAppMetadata._userWaiting
+ OBJC_IVAR_$_ASDSystemAppRequest._oneShot
+ OBJC_IVAR_$_ASDSystemAppRequest._suppressDialogs
+ OBJC_IVAR_$_ASDSystemAppRequest._userWaiting
+ OBJC_IVAR_$_ASDTestFlightAppMetadata._bundleDirectoryName
+ _OBJC_CLASS_$_ASDAnalytics
+ _OBJC_CLASS_$_ASDAppLedger
+ _OBJC_CLASS_$_ASDAppLedgerItem
+ _OBJC_CLASS_$_ASDAppLedgerQuery
+ _OBJC_CLASS_$_NSProcessInfo
+ _OBJC_METACLASS_$_ASDAnalytics
+ _OBJC_METACLASS_$_ASDAppLedger
+ _OBJC_METACLASS_$_ASDAppLedgerItem
+ _OBJC_METACLASS_$_ASDAppLedgerQuery
+ __104-[ASDAppQueryExecutor executeQueryWithPredicate:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]_block_invoke.3
+ __104-[ASDAppQueryExecutor executeQueryWithPredicate:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]_block_invoke.6
+ __104-[ASDAppQueryExecutor executeQueryWithPredicate:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]_block_invoke.9
+ __130-[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]_block_invoke.17
+ __130-[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]_block_invoke.18
+ __130-[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]_block_invoke.19
+ __157+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onDeviceWithPairingID:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke.22
+ __157+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onDeviceWithPairingID:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke.25
+ __157+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onDeviceWithPairingID:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke_2.26
+ __157+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onDeviceWithPairingID:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke_3.27
+ __34-[ASDAppQuery _handlePauseForApp:]_block_invoke.78
+ __35-[ASDAppQuery _handleResumeForApp:]_block_invoke.82
+ __45-[ASDAppQuery executeQueryWithResultHandler:]_block_invoke.56
+ __45-[ASDAppQuery executeQueryWithResultHandler:]_block_invoke.58
+ __50-[ASDAppQuery _handleCancelForApp:reportRemotely:]_block_invoke.85
+ __53-[ASDAppLedger itemsMatchingQuery:completionHandler:]_block_invoke.4
+ __53-[ASDAppLedger itemsMatchingQuery:completionHandler:]_block_invoke.5
+ __56-[ASDAppQuery notificationCenter:receivedNotifications:]_block_invoke.61
+ __75+[ASDInstallApps _installApps:onDeviceWithPairingID:withCompletionHandler:]_block_invoke.85
+ __75+[ASDInstallApps _installApps:onDeviceWithPairingID:withCompletionHandler:]_block_invoke.94
+ __75+[ASDInstallApps _installApps:onDeviceWithPairingID:withCompletionHandler:]_block_invoke.97
+ __75+[ASDInstallApps _installApps:onDeviceWithPairingID:withCompletionHandler:]_block_invoke_2.98
+ __79-[ASDAppQuery _executeQueryWithPredicate:onDeviceWithPairingID:withCompletion:]_block_invoke.69
+ __OBJC_$_CLASS_METHODS_ASDAnalytics
+ __OBJC_$_CLASS_METHODS_ASDAppLedger
+ __OBJC_$_CLASS_METHODS_ASDAppLedgerItem
+ __OBJC_$_CLASS_METHODS_ASDAppLedgerQuery
+ __OBJC_$_CLASS_PROP_LIST_ASDAppLedger
+ __OBJC_$_CLASS_PROP_LIST_ASDAppLedgerItem
+ __OBJC_$_CLASS_PROP_LIST_ASDAppLedgerQuery
+ __OBJC_$_INSTANCE_METHODS_ASDAppLedger
+ __OBJC_$_INSTANCE_METHODS_ASDAppLedgerItem
+ __OBJC_$_INSTANCE_METHODS_ASDAppLedgerQuery
+ __OBJC_$_INSTANCE_VARIABLES_ASDAppLedgerItem
+ __OBJC_$_INSTANCE_VARIABLES_ASDAppLedgerQuery
+ __OBJC_$_PROP_LIST_ASDAppLedgerItem
+ __OBJC_$_PROP_LIST_ASDAppLedgerQuery
+ __OBJC_CLASS_PROTOCOLS_$_ASDAppLedgerItem
+ __OBJC_CLASS_PROTOCOLS_$_ASDAppLedgerQuery
+ __OBJC_CLASS_RO_$_ASDAnalytics
+ __OBJC_CLASS_RO_$_ASDAppLedger
+ __OBJC_CLASS_RO_$_ASDAppLedgerItem
+ __OBJC_CLASS_RO_$_ASDAppLedgerQuery
+ __OBJC_METACLASS_RO_$_ASDAnalytics
+ __OBJC_METACLASS_RO_$_ASDAppLedger
+ __OBJC_METACLASS_RO_$_ASDAppLedgerItem
+ __OBJC_METACLASS_RO_$_ASDAppLedgerQuery
+ ___104-[ASDAppQueryExecutor executeQueryWithPredicate:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]_block_invoke
+ ___130-[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onDeviceWithPairingID:remoteDeviceID:withResultHandler:]_block_invoke
+ ___157+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onDeviceWithPairingID:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke
+ ___157+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onDeviceWithPairingID:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke_2
+ ___157+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onDeviceWithPairingID:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke_3
+ ___28+[ASDAppLedger sharedLedger]_block_invoke
+ ___52+[ASDAnalytics reportDeprecatedAPIToLibraryService:]_block_invoke
+ ___53-[ASDAppLedger itemsMatchingQuery:completionHandler:]_block_invoke
+ ___53-[ASDAppLedger itemsMatchingQuery:completionHandler:]_block_invoke_2
+ ___57+[ASDAnalytics reportDeprecatedAPIToInstallationService:]_block_invoke
+ ___75+[ASDInstallApps _installApps:onDeviceWithPairingID:withCompletionHandler:]_block_invoke
+ ___75+[ASDInstallApps _installApps:onDeviceWithPairingID:withCompletionHandler:]_block_invoke_2
+ ___79-[ASDAppQuery _executeQueryWithPredicate:onDeviceWithPairingID:withCompletion:]_block_invoke
+ ___block_descriptor_56_e8_32s40s48bs_e72_v24?0"<ASDAppLibraryServiceProtocol><NSXPCProxyCreating>"8"NSError"16l
+ ___swift_memcpy0_1
+ __block_literal_global.15
+ _objc_claimAutoreleasedReturnValue
+ _objc_msgSend$executeQueryWithPredicate:onDeviceWithPairingID:remoteDeviceID:withResultHandler:
+ _objc_msgSend$executeUpdatesQueryWithPredicateReloadingFromServer:onDeviceWithPairingID:remoteDeviceID:withResultHandler:
+ _objc_msgSend$genre
+ _objc_msgSend$getClientIdentifier
+ _objc_msgSend$initPrivate
+ _objc_msgSend$initWithPredicate:onDeviceWithPairingID:
+ _objc_msgSend$initWithURL:
+ _objc_msgSend$installedSinceDate
+ _objc_msgSend$itemsMatchingQuery:completionHandler:
+ _objc_msgSend$mainBundle
+ _objc_msgSend$neverLaunched
+ _objc_msgSend$processInfo
+ _objc_msgSend$processName
+ _objc_msgSend$queryAppLedger:replyHandler:
+ _objc_msgSend$reportDeprecatedAPIToLibraryService:
+ _objc_msgSend$resultLimit
+ _objc_msgSend$sendAnalyticsEventWithDictionary:topic:
+ _objc_msgSend$setGenre:
+ _objc_msgSend$setGenreID:
+ _objc_msgSend$setInstalledSinceDate:
+ _objc_msgSend$setNeverLaunched:
+ _objc_msgSend$setOneShot:
+ _objc_msgSend$setResultLimit:
+ _objc_msgSend$setSortOrder:
+ _objc_msgSend$setSuppressDialogs:
+ _objc_msgSend$setUserWaiting:
+ _objc_msgSend$sortOrder
+ _os_variant_allows_internal_security_policies
- +[ASDAppLibrary launchApp:onPairedDevice:]
- +[ASDAppLibrary launchApp:onPairedDevice:withResultHandler:]
- +[ASDAppQuery queryForBetaAppsOnPairedDevice:]
- +[ASDAppQuery queryForSystemAppsOnPairedDevice:]
- +[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onPairedDevice:remoteDeviceID:usingServiceBroker:withResultHandler:]
- +[ASDInstallApps _installApps:onPairedDevice:withCompletionHandler:]
- +[ASDSoftwareUpdateMac supportsSecureCoding]
- -[ASDAppQuery _executeQueryWithPredicate:onPairedDevice:withCompletion:]
- -[ASDAppQuery _replaceCachedResultsWithResults:]
- -[ASDAppQueryExecutor executeQueryWithPredicate:onPairedDevice:remoteDeviceID:withResultHandler:]
- -[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onPairedDevice:remoteDeviceID:withResultHandler:]
- -[ASDSoftwareUpdateMac bundleIdentifier]
- -[ASDSoftwareUpdateMac buyParams]
- -[ASDSoftwareUpdateMac copyWithZone:]
- -[ASDSoftwareUpdateMac encodeWithCoder:]
- -[ASDSoftwareUpdateMac externalVersionIdentifier]
- -[ASDSoftwareUpdateMac initWithCoder:]
- -[ASDSoftwareUpdateMac initWithPlistDictionary:]
- -[ASDSoftwareUpdateMac initWithUpdateDictionary:]
- -[ASDSoftwareUpdateMac plistDictionary]
- -[ASDSoftwareUpdateMac releaseDate]
- -[ASDSoftwareUpdateMac storeItemIdentifier]
- -[ASDSoftwareUpdateMac updateDictionary]
- GCC_except_table21
- GCC_except_table24
- GCC_except_table29
- GCC_except_table34
- GCC_except_table38
- GCC_except_table39
- GCC_except_table44
- GCC_except_table48
- GCC_except_table51
- GCC_except_table53
- GCC_except_table56
- GCC_except_table61
- GCC_except_table70
- GCC_except_table75
- GCC_except_table78
- GCC_except_table81
- OBJC_IVAR_$_ASDAppQuery._device
- _OBJC_CLASS_$_ASDSoftwareUpdateMac
- _OBJC_METACLASS_$_ASDSoftwareUpdateMac
- __123-[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onPairedDevice:remoteDeviceID:withResultHandler:]_block_invoke.17
- __123-[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onPairedDevice:remoteDeviceID:withResultHandler:]_block_invoke.18
- __123-[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onPairedDevice:remoteDeviceID:withResultHandler:]_block_invoke.19
- __150+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onPairedDevice:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke.22
- __150+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onPairedDevice:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke.25
- __150+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onPairedDevice:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke_2.26
- __150+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onPairedDevice:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke_3.27
- __34-[ASDAppQuery _handlePauseForApp:]_block_invoke.61
- __35-[ASDAppQuery _handleResumeForApp:]_block_invoke.65
- __45-[ASDAppQuery executeQueryWithResultHandler:]_block_invoke.42
- __50-[ASDAppQuery _handleCancelForApp:reportRemotely:]_block_invoke.68
- __56-[ASDAppQuery notificationCenter:receivedNotifications:]_block_invoke.45
- __68+[ASDInstallApps _installApps:onPairedDevice:withCompletionHandler:]_block_invoke.82
- __68+[ASDInstallApps _installApps:onPairedDevice:withCompletionHandler:]_block_invoke.91
- __68+[ASDInstallApps _installApps:onPairedDevice:withCompletionHandler:]_block_invoke.94
- __68+[ASDInstallApps _installApps:onPairedDevice:withCompletionHandler:]_block_invoke_2.95
- __97-[ASDAppQueryExecutor executeQueryWithPredicate:onPairedDevice:remoteDeviceID:withResultHandler:]_block_invoke.3
- __97-[ASDAppQueryExecutor executeQueryWithPredicate:onPairedDevice:remoteDeviceID:withResultHandler:]_block_invoke.6
- __97-[ASDAppQueryExecutor executeQueryWithPredicate:onPairedDevice:remoteDeviceID:withResultHandler:]_block_invoke.9
- __OBJC_$_CLASS_METHODS_ASDSoftwareUpdateMac
- __OBJC_$_INSTANCE_METHODS_ASDSoftwareUpdateMac
- __OBJC_$_PROP_LIST_ASDSoftwareUpdateMac
- __OBJC_CLASS_RO_$_ASDSoftwareUpdateMac
- __OBJC_METACLASS_RO_$_ASDSoftwareUpdateMac
- ___123-[ASDAppQueryExecutor executeUpdatesQueryWithPredicateReloadingFromServer:onPairedDevice:remoteDeviceID:withResultHandler:]_block_invoke
- ___150+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onPairedDevice:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke
- ___150+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onPairedDevice:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke_2
- ___150+[ASDAppQueryExecutor _executeQueryWithPredicate:isForUpdates:reloadingFromServer:onPairedDevice:remoteDeviceID:usingServiceBroker:withResultHandler:]_block_invoke_3
- ___35-[ASDSubscriptionEntitlements init]_block_invoke_9
- ___45-[ASDAppQuery executeQueryWithResultHandler:]_block_invoke_3
- ___68+[ASDInstallApps _installApps:onPairedDevice:withCompletionHandler:]_block_invoke
- ___68+[ASDInstallApps _installApps:onPairedDevice:withCompletionHandler:]_block_invoke_2
- ___72-[ASDAppQuery _executeQueryWithPredicate:onPairedDevice:withCompletion:]_block_invoke
- ___72-[ASDAppQuery _executeQueryWithPredicate:onPairedDevice:withCompletion:]_block_invoke_2
- ___97-[ASDAppQueryExecutor executeQueryWithPredicate:onPairedDevice:remoteDeviceID:withResultHandler:]_block_invoke
- ___swift_memcpy1_1
- __swift_FORCE_LOAD_$_swiftCompression
- __swift_FORCE_LOAD_$_swiftCompression_$_AppStoreDaemon
- _objc_msgSend$executeQueryWithPredicate:onPairedDevice:remoteDeviceID:withResultHandler:
- _objc_msgSend$executeUpdatesQueryWithPredicateReloadingFromServer:onPairedDevice:remoteDeviceID:withResultHandler:
- _objc_msgSend$initWithPredicate:onPairedDevice:
- _objc_msgSend$initWithUpdateDictionary:
- _objc_msgSend$setBlockedBy:
- _objc_msgSend$setInstallDate:
- _objc_msgSend$setMetrics:
- _objc_msgSend$setPerDevice:
- _objc_msgSend$setProfileValidated:
- _objc_msgSend$setRawUpdateDictionary:
- _objc_msgSend$setRawUpdateState:
- _objc_msgSend$setTimestamp:
- _objc_msgSend$setUpdateState:
- _objc_retainAutoreleaseReturnValue
- _os_variant_has_internal_content

```
