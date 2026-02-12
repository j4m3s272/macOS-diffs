## SafariCore

> `/System/Library/PrivateFrameworks/SafariCore.framework/Versions/A/SafariCore`

```diff

-623.1.14.11.9
-  __TEXT.__text: 0x153b60
-  __TEXT.__auth_stubs: 0x3070
-  __TEXT.__objc_methlist: 0xbf7c
-  __TEXT.__const: 0x33c0
-  __TEXT.__gcc_except_tab: 0x74b4
-  __TEXT.__cstring: 0x13da5
+623.2.7.11.6
+  __TEXT.__text: 0x155288
+  __TEXT.__auth_stubs: 0x3060
+  __TEXT.__objc_methlist: 0xc044
+  __TEXT.__const: 0x33e0
+  __TEXT.__gcc_except_tab: 0x7628
+  __TEXT.__cstring: 0x140e5
   __TEXT.__ustring: 0x2758
-  __TEXT.__oslogstring: 0xaf4d
+  __TEXT.__oslogstring: 0xaf6d
   __TEXT.__dlopen_cstrs: 0x157
   __TEXT.__swift5_typeref: 0x100f
   __TEXT.__swift5_fieldmd: 0x964

   __TEXT.__swift_as_entry: 0xf8
   __TEXT.__swift_as_ret: 0xe0
   __TEXT.__swift5_protos: 0xc
-  __TEXT.__unwind_info: 0x68f8
+  __TEXT.__unwind_info: 0x69c0
   __TEXT.__eh_frame: 0x35c0
   __TEXT.__objc_classname: 0x1a81
-  __TEXT.__objc_methname: 0x25b27
-  __TEXT.__objc_methtype: 0x4047
-  __TEXT.__objc_stubs: 0x121e0
-  __DATA_CONST.__got: 0xe68
-  __DATA_CONST.__const: 0x22b8
+  __TEXT.__objc_methname: 0x25e09
+  __TEXT.__objc_methtype: 0x40bf
+  __TEXT.__objc_stubs: 0x12200
+  __DATA_CONST.__got: 0xe78
+  __DATA_CONST.__const: 0x2388
   __DATA_CONST.__objc_classlist: 0x610
   __DATA_CONST.__objc_catlist: 0x170
   __DATA_CONST.__objc_protolist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6e30
+  __DATA_CONST.__objc_selrefs: 0x6ea0
   __DATA_CONST.__objc_protorefs: 0xa0
   __DATA_CONST.__objc_superrefs: 0x4a0
-  __DATA_CONST.__objc_arraydata: 0x2a08
-  __AUTH_CONST.__auth_got: 0x1850
+  __DATA_CONST.__objc_arraydata: 0x2a18
+  __AUTH_CONST.__auth_got: 0x1848
   __AUTH_CONST.__auth_ptr: 0x4b8
-  __AUTH_CONST.__const: 0x9d70
-  __AUTH_CONST.__cfstring: 0x19b20
-  __AUTH_CONST.__objc_const: 0x13980
-  __AUTH_CONST.__objc_intobj: 0x840
+  __AUTH_CONST.__const: 0x9de0
+  __AUTH_CONST.__cfstring: 0x1a0c0
+  __AUTH_CONST.__objc_const: 0x139d0
+  __AUTH_CONST.__objc_intobj: 0x870
   __AUTH_CONST.__objc_dictobj: 0x190
-  __AUTH_CONST.__objc_arrayobj: 0x558
+  __AUTH_CONST.__objc_arrayobj: 0x588
   __AUTH.__objc_data: 0x2378
   __AUTH.__data: 0x5b0
   __DATA.__objc_ivar: 0xc4c

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: C6DAAF4E-E91D-39DA-B7CC-43E39C17FC8A
-  Functions: 7966
-  Symbols:   15067
+  UUID: AA097C61-6300-3D6C-B479-8BE553B6BE84
+  Functions: 7990
+  Symbols:   15110
   CStrings:  0
 
Symbols:
+ +[WBSUniqueFilenameEnumerator writeUniqueFileAtURL:error:usingBlock:]
+ -[NSData(SafariCoreExtras) safari_writeToUniqueFileURL:error:]
+ -[NSFileManager(SafariNSFileManagerExtras) safari_copyItemAtURL:toURLWithUniqueName:error:]
+ -[NSFileManager(SafariNSFileManagerExtras) safari_createDirectoryWithUniqueNameAtURL:error:]
+ -[NSFileManager(SafariNSFileManagerExtras) safari_moveItemAtURL:toURLWithUniqueName:error:]
+ -[NSURL(SafariCoreExtras) safari_fallbackFaviconURL]
+ -[NSURL(SafariCoreExtras) safari_fallbackPrecomposedTouchIconURL]
+ -[NSURL(SafariCoreExtras) safari_fallbackTouchIconURL]
+ -[NSURL(SafariCoreExtras) safari_isOnBootVolume]
+ -[NSURL(SafariCoreExtras) safari_volumeName]
+ -[WBSAnalyticsLogger _recursivelyReportSiteIconDownloadFailureWithFetchType:iconType:iconFormat:didDetermineSize:didUseOffScreenWebView:httpStatusCode:error:]
+ -[WBSAnalyticsLogger didCompleteSiteIconFetchOfType:iconURL:iconSize:didSucceed:didUseOffScreenWebView:numberOfDownloadAttempts:]
+ -[WBSAnalyticsLogger didFailSiteIconDownloadForFetchType:iconURL:iconSize:didUseOffScreenWebView:response:error:]
+ -[WBSKeychainSyncingMonitor isKeychainSyncEnabled].cold.1
+ -[WBSSavedAccount effectiveTitleForExporting]
+ -[WBSSavedAccountStore savedAccountsAfterLoadingGroupsWithCompletionHandler:]
+ -[WBSUniqueFilenameEnumerator writeUniqueFileInDirectoryAtURL:error:usingBlock:]
+ GCC_except_table126
+ GCC_except_table188
+ GCC_except_table303
+ GCC_except_table312
+ GCC_except_table413
+ GCC_except_table418
+ GCC_except_table424
+ GCC_except_table484
+ GCC_except_table485
+ GCC_except_table486
+ GCC_except_table487
+ GCC_except_table489
+ GCC_except_table490
+ GCC_except_table491
+ GCC_except_table75
+ GCC_except_table81
+ GCC_except_table83
+ GCC_except_table89
+ _NSURLVolumeIdentifierKey
+ _NSURLVolumeLocalizedNameKey
+ __112-[NSFileManager(SafariNSFileManagerExtras) safari_removeContentsOfDirectory:preservingContainerManagerMetadata:]_block_invoke.121
+ __147-[WBSSavedAccountStore _loadSavedAccountsWithPasswordsFromKeychainData:forGroupID:withDictionaryForSavedAccountsWithPasswords:fromRecentlyDeleted:]_block_invoke.223
+ __147-[WBSSavedAccountStore _loadSavedAccountsWithPasswordsFromKeychainData:forGroupID:withDictionaryForSavedAccountsWithPasswords:fromRecentlyDeleted:]_block_invoke_2.225
+ __147-[WBSSavedAccountStore _loadSavedAccountsWithPasswordsFromKeychainData:forGroupID:withDictionaryForSavedAccountsWithPasswords:fromRecentlyDeleted:]_block_invoke_3.226
+ __147-[WBSSavedAccountStore _loadSavedAccountsWithPasswordsFromKeychainData:forGroupID:withDictionaryForSavedAccountsWithPasswords:fromRecentlyDeleted:]_block_invoke_4.229
+ __185-[WBSAnalyticsLogger didSelectBrowserChoice:browserAlreadyInstalled:browsersWithProductPagesViewed:browserList:userCohort:listContainsDisabledBrowser:userTriedSelectingDisabledBrowser:]_block_invoke.1636
+ __53-[WBSSavedAccountStore _fetchSignInWithAppleAccounts]_block_invoke.250
+ __60-[WBSAnalyticsLogger _sendEventAddingVersionInfo:baseEvent:]_block_invoke.855
+ __84-[WBSAnalyticsLogger reportSyncOperationDidFinishWithResult:error:inOperationGroup:]_block_invoke.1585
+ __88-[WBSSavedAccountStore _updateCachedSignInWithAppleAccountsOnInternalQueueWithAccounts:]_block_invoke.258
+ __OBJC_$_CLASS_METHODS_WBSUniqueFilenameEnumerator
+ __ZL18siteIconTypeForURLP5NSURL
+ __ZL20siteIconFormatForURLP5NSURL
+ __ZL31siteIconBinnedValueForDimensiond
+ ___129-[WBSAnalyticsLogger didCompleteSiteIconFetchOfType:iconURL:iconSize:didSucceed:didUseOffScreenWebView:numberOfDownloadAttempts:]_block_invoke
+ ___158-[WBSAnalyticsLogger _recursivelyReportSiteIconDownloadFailureWithFetchType:iconType:iconFormat:didDetermineSize:didUseOffScreenWebView:httpStatusCode:error:]_block_invoke
+ ___62-[NSData(SafariCoreExtras) safari_writeToUniqueFileURL:error:]_block_invoke
+ ___77-[WBSSavedAccountStore savedAccountsAfterLoadingGroupsWithCompletionHandler:]_block_invoke
+ ___91-[NSFileManager(SafariNSFileManagerExtras) safari_copyItemAtURL:toURLWithUniqueName:error:]_block_invoke
+ ___91-[NSFileManager(SafariNSFileManagerExtras) safari_moveItemAtURL:toURLWithUniqueName:error:]_block_invoke
+ ___92-[NSFileManager(SafariNSFileManagerExtras) safari_createDirectoryWithUniqueNameAtURL:error:]_block_invoke
+ ___block_descriptor_40_e8_32s_e19_B24?0"NSURL"8^16l
+ ___block_descriptor_40_ea8_32s_e19_B24?0"NSURL"8^16l
+ ___block_descriptor_48_ea8_32s40s_e19_B24?0"NSURL"8^16l
+ __block_literal_global.1030
+ __block_literal_global.1036
+ __block_literal_global.1071
+ __block_literal_global.1073
+ __block_literal_global.1107
+ __block_literal_global.1175
+ __block_literal_global.1328
+ __block_literal_global.1330
+ __block_literal_global.1353
+ __block_literal_global.1355
+ __block_literal_global.1357
+ __block_literal_global.1429
+ __block_literal_global.1431
+ __block_literal_global.1433
+ __block_literal_global.1477
+ __block_literal_global.1479
+ __block_literal_global.1481
+ __block_literal_global.1489
+ __block_literal_global.1491
+ __block_literal_global.1493
+ __block_literal_global.232
+ __block_literal_global.242
+ __block_literal_global.257
+ __block_literal_global.271
+ __block_literal_global.275
+ __block_literal_global.631
+ __block_literal_global.643
+ __block_literal_global.679
+ __block_literal_global.832
+ __block_literal_global.840
+ __block_literal_global.857
+ __block_literal_global.869
+ __block_literal_global.878
+ __block_literal_global.887
+ __block_literal_global.912
+ __block_literal_global.953
+ __block_literal_global.981
+ _defaultFaviconLocation
+ _defaultPrecomposedTouchIconLocation
+ _defaultTouchIconLocation
+ _objc_msgSend$_recursivelyReportSiteIconDownloadFailureWithFetchType:iconType:iconFormat:didDetermineSize:didUseOffScreenWebView:httpStatusCode:error:
+ _objc_msgSend$moveItemAtURL:toURL:error:
+ _objc_msgSend$writeUniqueFileAtURL:error:usingBlock:
+ _objc_msgSend$writeUniqueFileInDirectoryAtURL:error:usingBlock:
- -[NSFileManager(SafariNSFileManagerExtras) safari_pathWithUniqueFilenameForPath:]
- -[NSURL(SafariCoreExtras) safari_URLWithUniqueFilename]
- GCC_except_table129
- GCC_except_table214
- GCC_except_table301
- GCC_except_table310
- GCC_except_table409
- GCC_except_table416
- GCC_except_table422
- GCC_except_table74
- GCC_except_table77
- __112-[NSFileManager(SafariNSFileManagerExtras) safari_removeContentsOfDirectory:preservingContainerManagerMetadata:]_block_invoke.118
- __147-[WBSSavedAccountStore _loadSavedAccountsWithPasswordsFromKeychainData:forGroupID:withDictionaryForSavedAccountsWithPasswords:fromRecentlyDeleted:]_block_invoke.222
- __147-[WBSSavedAccountStore _loadSavedAccountsWithPasswordsFromKeychainData:forGroupID:withDictionaryForSavedAccountsWithPasswords:fromRecentlyDeleted:]_block_invoke_2.224
- __147-[WBSSavedAccountStore _loadSavedAccountsWithPasswordsFromKeychainData:forGroupID:withDictionaryForSavedAccountsWithPasswords:fromRecentlyDeleted:]_block_invoke_3.225
- __147-[WBSSavedAccountStore _loadSavedAccountsWithPasswordsFromKeychainData:forGroupID:withDictionaryForSavedAccountsWithPasswords:fromRecentlyDeleted:]_block_invoke_4.228
- __185-[WBSAnalyticsLogger didSelectBrowserChoice:browserAlreadyInstalled:browsersWithProductPagesViewed:browserList:userCohort:listContainsDisabledBrowser:userTriedSelectingDisabledBrowser:]_block_invoke.1630
- __53-[WBSSavedAccountStore _fetchSignInWithAppleAccounts]_block_invoke.249
- __60-[WBSAnalyticsLogger _sendEventAddingVersionInfo:baseEvent:]_block_invoke.849
- __84-[WBSAnalyticsLogger reportSyncOperationDidFinishWithResult:error:inOperationGroup:]_block_invoke.1579
- __88-[WBSSavedAccountStore _updateCachedSignInWithAppleAccountsOnInternalQueueWithAccounts:]_block_invoke.257
- __ZL10fileExistsP5NSURL
- __block_literal_global.1029
- __block_literal_global.1035
- __block_literal_global.1065
- __block_literal_global.1067
- __block_literal_global.1101
- __block_literal_global.1169
- __block_literal_global.1322
- __block_literal_global.1324
- __block_literal_global.1329
- __block_literal_global.1331
- __block_literal_global.1333
- __block_literal_global.1417
- __block_literal_global.1419
- __block_literal_global.1421
- __block_literal_global.1471
- __block_literal_global.1473
- __block_literal_global.1475
- __block_literal_global.1483
- __block_literal_global.1485
- __block_literal_global.1487
- __block_literal_global.215
- __block_literal_global.227
- __block_literal_global.236
- __block_literal_global.241
- __block_literal_global.254
- __block_literal_global.256
- __block_literal_global.272
- __block_literal_global.274
- __block_literal_global.629
- __block_literal_global.641
- __block_literal_global.673
- __block_literal_global.826
- __block_literal_global.834
- __block_literal_global.851
- __block_literal_global.863
- __block_literal_global.872
- __block_literal_global.881
- __block_literal_global.906
- __block_literal_global.952
- __block_literal_global.975
- _lstat
- _objc_msgSend$precomposedStringWithCompatibilityMapping
- _objc_msgSend$safari_URLWithUniqueFilename
- _objc_msgSend$safari_filenameByFixingIllegalCharacters

```
