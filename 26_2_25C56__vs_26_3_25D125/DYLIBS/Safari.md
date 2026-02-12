## Safari

> `/System/Library/PrivateFrameworks/Safari.framework/Versions/A/Safari`

```diff

-623.1.14.11.9
-  __TEXT.__text: 0x7666f8
+623.2.7.11.6
+  __TEXT.__text: 0x765dc4
   __TEXT.__auth_stubs: 0x64f0
-  __TEXT.__objc_methlist: 0x59e2c
-  __TEXT.__gcc_except_tab: 0xcb584
-  __TEXT.__cstring: 0x493d5
+  __TEXT.__objc_methlist: 0x59e6c
+  __TEXT.__gcc_except_tab: 0xcb2a8
+  __TEXT.__cstring: 0x49475
   __TEXT.__const: 0x8224
   __TEXT.__ustring: 0x10e0e
-  __TEXT.__oslogstring: 0x20784
+  __TEXT.__oslogstring: 0x20864
   __TEXT.__dlopen_cstrs: 0x468
   __TEXT.__constg_swiftt: 0x1534
   __TEXT.__swift5_typeref: 0x516c

   __TEXT.__swift_as_entry: 0x3c
   __TEXT.__swift_as_ret: 0x24
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x3b1d0
+  __TEXT.__unwind_info: 0x3b190
   __TEXT.__eh_frame: 0xf34
-  __TEXT.__objc_classname: 0xbab9
-  __TEXT.__objc_methname: 0x106a10
-  __TEXT.__objc_methtype: 0x22f89
-  __TEXT.__objc_stubs: 0x9b500
-  __DATA_CONST.__got: 0x3e10
+  __TEXT.__objc_classname: 0xbad1
+  __TEXT.__objc_methname: 0x106b84
+  __TEXT.__objc_methtype: 0x22ff9
+  __TEXT.__objc_stubs: 0x9b580
+  __DATA_CONST.__got: 0x3e08
   __DATA_CONST.__const: 0x4980
-  __DATA_CONST.__objc_classlist: 0x21d0
+  __DATA_CONST.__objc_classlist: 0x21d8
   __DATA_CONST.__objc_catlist: 0x310
   __DATA_CONST.__objc_nlcatlist: 0x8
   __DATA_CONST.__objc_protolist: 0x1130
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x31990
+  __DATA_CONST.__objc_selrefs: 0x319c0
   __DATA_CONST.__objc_protorefs: 0x250
-  __DATA_CONST.__objc_superrefs: 0x1930
+  __DATA_CONST.__objc_superrefs: 0x1938
   __DATA_CONST.__objc_arraydata: 0xb60
   __AUTH_CONST.__auth_got: 0x3290
   __AUTH_CONST.__auth_ptr: 0x698
-  __AUTH_CONST.__const: 0x1c3a0
-  __AUTH_CONST.__cfstring: 0x36ae0
-  __AUTH_CONST.__objc_const: 0x845a8
+  __AUTH_CONST.__const: 0x1c3e0
+  __AUTH_CONST.__cfstring: 0x36b20
+  __AUTH_CONST.__objc_const: 0x84668
   __AUTH_CONST.__objc_intobj: 0x1338
   __AUTH_CONST.__objc_dictobj: 0x528
   __AUTH_CONST.__objc_doubleobj: 0x2c0
   __AUTH_CONST.__objc_arrayobj: 0x570
   __AUTH_CONST.__objc_floatobj: 0x10
-  __AUTH.__objc_data: 0xdfb8
+  __AUTH.__objc_data: 0xe008
   __AUTH.__data: 0xda8
-  __DATA.__objc_ivar: 0x6244
+  __DATA.__objc_ivar: 0x6250
   __DATA.__data: 0xe148
-  __DATA.__bss: 0x3b30
+  __DATA.__bss: 0x3b40
   __DATA.__common: 0x58
   __DATA_DIRTY.__objc_data: 0x8d28
   __DATA_DIRTY.__data: 0x5f8

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 604D1807-B3CB-3FC1-A710-4D3ED93DFED1
-  Functions: 38078
-  Symbols:   96425
+  UUID: 547F0DE2-F058-386D-A272-0360F753523B
+  Functions: 38086
+  Symbols:   96438
   CStrings:  0
 
Symbols:
+ +[DownloadFile _fileURLForSingleChildItemAtURL:]
+ +[DownloadFile filesForUnarchivedFileAtURL:]
+ -[AppController downloadsManager:reportInsufficientDiskSpaceSheetForDownloadWithFilename:atURL:]
+ -[AppController downloadsManager:reportInvalidDownloadFileErrorAtURL:]
+ -[AppController downloadsManager:reportPermissionDeniedDownloadFileErrorAtURL:]
+ -[BrowserViewController recordUserSetDefaultBrowser]
+ -[BrowserViewController recordUserShownDefaultBrowserBanner]
+ -[BrowserViewController showDefaultBrowserBannerTriggeringAttribution:]
+ -[DefaultBrowserPromptingManager _showDefaultBrowserBannerIfNecessaryWithTrigger:]
+ -[DefaultBrowserPromptingManager forceShowDefaultBrowserBannerWhenReadyWithTrigger:]
+ -[DownloadAlertsManager alertInsufficientDiskSpaceSheetForDownloadWithFilename:atURL:]
+ -[DownloadAlertsManager alertInvalidDownloadFileErrorAtURL:]
+ -[DownloadAlertsManager alertPermissionDeniedDownloadFileErrorForURL:]
+ -[DownloadFile existingFileURLResolvingBookmarkDataIfNeededWithError:]
+ -[DownloadFile existingFileURLResolvingBookmarkDataIfNeededWithError:].cold.1
+ -[DownloadFile fileURL]
+ -[DownloadFile initWithBookmarkData:]
+ -[DownloadFile initWithFileURL:]
+ -[DownloadFile setFileURL:]
+ -[DownloadFile setFileURL:].cold.1
+ -[DownloadFile setFileURL:].cold.2
+ -[DownloadFile setFileURL:].cold.3
+ -[DownloadFile setFileURL:].cold.4
+ -[DownloadProgressEntry _addPostDownloadFileWithURL:]
+ -[DownloadProgressEntry _openWithCompletionHandler:].cold.2
+ -[DownloadProgressEntry _setDownloadFileWithURL:]
+ -[DownloadProgressEntry _updateFileURL:ofFile:]
+ -[DownloadProgressEntry currentFileURL]
+ -[DownloadProgressEntry setDownloadFileWithURL:]
+ -[DownloadViewController tableView:pasteboardWriterForRow:]
+ -[DownloadsManager _download:didCreateDestinationAtURL:]
+ -[DownloadsManager _reportInvalidDownloadFileErrorAtURL:]
+ -[DownloadsManager resumeDownloadAtFileURL:]
+ -[NSURL(SafariNSURLExtras) _safari_fileSystemHandlingQueue]
+ -[NSURL(SafariNSURLExtras) _safari_fileSystemHandlingQueue].cold.1
+ -[NSURL(SafariNSURLExtras) _safari_setQuarantineInformationWithOriginURL:dataURL:shouldSetPrivacySensitiveQuarantineProperties:]
+ -[NSURL(SafariNSURLExtras) _safari_setQuarantineInformationWithOriginURL:dataURL:shouldSetPrivacySensitiveQuarantineProperties:].cold.1
+ -[NSURL(SafariNSURLExtras) safari_applyQuarantineSandboxAndDownloadFlags]
+ -[NSURL(SafariNSURLExtras) safari_applyQuarantineSandboxAndDownloadFlags].cold.1
+ -[NSURL(SafariNSURLExtras) safari_applyQuarantineSandboxAndDownloadFlags].cold.2
+ -[NSURL(SafariNSURLExtras) safari_applyQuarantineSandboxAndDownloadFlags].cold.3
+ -[NSURL(SafariNSURLExtras) safari_markItemAsUsed]
+ -[NSURL(SafariNSURLExtras) safari_setQuarantineInformationWithDownloadRequest:shouldSetPrivacySensitiveQuarantineProperties:shouldUseRequestURLAsOriginURLIfNecessary:]
+ -[NSURL(SafariNSURLExtras) safari_setQuarantineInformationWithOriginURL:dataURL:shouldSetPrivacySensitiveQuarantineProperties:]
+ -[NSURL(SafariNSURLExtras) safari_setSpotlightDownloadMetadataWithOriginURL:referrer:]
+ -[NSWorkspace(SafariNSWorkspaceExtras) safari_createInternetLocationFileWithURL:title:inDirectoryAtURL:]
+ -[NSWorkspace(SafariNSWorkspaceExtras) safari_downloadAssessmentForURL:]
+ -[RemoteNotificationVerificationRequestProxy _createNotificationBundleAtBundleDestination:withDisplayName:forExtractedPackage:]
+ -[RestrictedSandboxBroker extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:]
+ -[RestrictedSandboxBroker moveDownloadedFilesAtURLs:inDownloadWithIdentifier:completionHandler:]
+ -[SafariSandboxBroker _extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:]
+ -[SafariSandboxBroker _extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:].cold.1
+ -[SafariSandboxBroker _extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:].cold.2
+ -[SafariSandboxBroker _extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:].cold.3
+ -[SafariSandboxBroker _moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:]
+ -[SafariSandboxBroker _moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:].cold.1
+ -[SafariSandboxBroker _moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:].cold.2
+ -[SafariSandboxBroker _moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:].cold.3
+ -[SafariSandboxBroker _moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:].cold.4
+ -[SafariSandboxBroker _moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:].cold.5
+ -[SafariSandboxBroker _moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:].cold.6
+ -[SafariSandboxBroker _moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:].cold.7
+ -[SafariSandboxBroker _tokenByIssuingSandboxExtension:forFileAtURL:flags:]
+ -[SafariSandboxBroker extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:]
+ -[SafariSandboxBroker moveDownloadedFilesAtURLs:inDownloadWithIdentifier:completionHandler:]
+ -[SafariSandboxBrokerConnection extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:]
+ -[SafariSandboxBrokerConnection moveDownloadedFilesAtURLs:inDownloadWithIdentifier:completionHandler:]
+ -[SafariWebBookmark(BrowserAdditions) createInternetLocationFileHierarchyInDirectoryAtURL:]
+ -[UnifiedTabBarButton _scrollPocketElementStyle]
+ -[UnifiedTabBarContainerView _scrollPocketElementStyle]
+ -[UnifiedTabBarFilterView _scrollPocketElementStyle]
+ -[UnifiedTabBarFilterView initWithCoder:]
+ -[UnifiedTabBarFilterView initWithFrame:]
+ -[WBMutableTabGroup(SafariWBTabGroupExtras) safari_appendStartPageTab]
+ GCC_except_table1233
+ GCC_except_table1251
+ GCC_except_table1267
+ GCC_except_table1325
+ GCC_except_table1346
+ GCC_except_table1347
+ GCC_except_table1352
+ GCC_except_table1361
+ GCC_except_table1362
+ GCC_except_table1548
+ GCC_except_table1551
+ GCC_except_table1555
+ GCC_except_table1558
+ GCC_except_table1560
+ GCC_except_table1564
+ GCC_except_table1580
+ GCC_except_table1601
+ GCC_except_table1603
+ GCC_except_table1621
+ GCC_except_table1624
+ GCC_except_table1628
+ GCC_except_table1631
+ GCC_except_table1637
+ GCC_except_table1647
+ GCC_except_table1651
+ GCC_except_table1653
+ GCC_except_table1655
+ OBJC_IVAR_$_BrowserViewController._shouldRecordDefaultBannerInteractions
+ OBJC_IVAR_$_DefaultBrowserPromptingManager._shouldTriggerAttributionAfterSetup
+ OBJC_IVAR_$_DownloadFile._fileURL
+ OBJC_IVAR_$_PassFileDownload._temporaryDirectoryURL
+ OBJC_IVAR_$_WalletOrderFileDownload._temporaryDirectoryURL
+ _MDItemCreateWithURL
+ _NSURLIsHiddenKey
+ _NSURLVolumeURLKey
+ _OBJC_CLASS_$_UnifiedTabBarFilterView
+ _OBJC_CLASS_$_WBSUniqueFilenameEnumerator
+ _OBJC_METACLASS_$_UnifiedTabBarFilterView
+ __103-[BrowserViewController _handleErrorForWebView:isMainFrame:pageLoadType:error:getIsTryingFallbackURLs:]_block_invoke.462
+ __104-[NSWorkspace(SafariNSWorkspaceExtras) safari_createInternetLocationFileWithURL:title:inDirectoryAtURL:]_block_invoke.cold.1
+ __108-[LibraryViewController _getItemsToRemoveInsertAndMoveFromCurrentUUIDs:toUUIDs:outRemove:outInsert:outMove:]_block_invoke.242
+ __113-[BrowserViewController _focusFieldForStreamlinedLoginWithFormDataController:metadataProvider:completionHandler:]_block_invoke.1166
+ __178-[BrowserViewController _loadURLRequest:tabLabel:lifetime:allowJavaScript:waitInQueue:clearFallbackURLs:inNewProcess:skipSyncableTabUpdates:canAttemptUpgradingRequestURLToHTTPS:]_block_invoke.440
+ __178-[BrowserViewController _loadURLRequest:tabLabel:lifetime:allowJavaScript:waitInQueue:clearFallbackURLs:inNewProcess:skipSyncableTabUpdates:canAttemptUpgradingRequestURLToHTTPS:]_block_invoke.443
+ __32-[DownloadProgressEntry _resume]_block_invoke.150
+ __32-[DownloadProgressEntry _resume]_block_invoke.155
+ __32-[DownloadProgressEntry _resume]_block_invoke.158
+ __39-[DownloadViewController _openEntries:]_block_invoke.21
+ __39-[DownloadViewController _openEntries:]_block_invoke.26
+ __39-[DownloadViewController _openEntries:]_block_invoke_2.22
+ __39-[DownloadViewController _openEntries:]_block_invoke_2.22.cold.1
+ __40-[LibraryViewController updateTabGroups]_block_invoke.260
+ __40-[LibraryViewController updateTabGroups]_block_invoke.266
+ __40-[LibraryViewController updateTabGroups]_block_invoke_2.261
+ __45-[BrowserViewController _restorePendingState]_block_invoke.876
+ __45-[BrowserViewController _restorePendingState]_block_invoke.876.cold.1
+ __45-[BrowserViewController didGeneratePassword:]_block_invoke.1063
+ __45-[DownloadProgressEntry _addUnarchivedFiles:]_block_invoke.216
+ __48-[DownloadProgressEntry _startReportingProgress]_block_invoke.232
+ __48-[DownloadProgressEntry _startReportingProgress]_block_invoke_2.233
+ __51-[DownloadProgressEntry openWithCompletionHandler:]_block_invoke.141
+ __53-[BrowserViewController readerControllerDidActivate:]_block_invoke.1310
+ __53-[BrowserWindowPersistentState restoreBrowserWindow:]_block_invoke.48
+ __54-[ReadingListImageProvider _fetchLeadImageForRequest:]_block_invoke.19
+ __56-[ReadingListImageProvider _provideThumbnailForRequest:]_block_invoke_2.15
+ __58-[ReadingListImageProvider _fetchFallbackImageForRequest:]_block_invoke.21
+ __58-[ReadingListImageProvider _fetchFallbackImageForRequest:]_block_invoke.25
+ __58-[ReadingListImageProvider _fetchFallbackImageForRequest:]_block_invoke.31
+ __62-[BrowserViewController _checkIfPageContainsCalendarEventNow:]_block_invoke.884
+ __62-[BrowserViewController _checkIfPageContainsCalendarEventNow:]_block_invoke_2.885
+ __62-[BrowserViewController _checkIfPageContainsCalendarEventNow:]_block_invoke_2.885.cold.1
+ __62-[BrowserViewController _checkIfPageContainsCalendarEventNow:]_block_invoke_2.885.cold.2
+ __63-[LibraryViewController _appendTabsWithTitles:urls:toTabGroup:]_block_invoke.234
+ __64-[LibraryViewController outlineView:acceptDrop:item:childIndex:]_block_invoke.175
+ __66-[BrowserViewController computeTabLabelIncludingDebuggingContent:]_block_invoke.1323
+ __66-[DownloadProgressEntry _startPostProcessingIfDoneWithResumeData:]_block_invoke.226
+ __67-[DownloadProgressEntry _moveFilesFromBundleWithCompletionHandler:]_block_invoke.197
+ __67-[DownloadProgressEntry _moveFilesFromBundleWithCompletionHandler:]_block_invoke.197.cold.1
+ __68-[BrowserViewController requestSnapshotWithWidth:completionHandler:]_block_invoke.1468
+ __68-[BrowserViewController requestSnapshotWithWidth:completionHandler:]_block_invoke.1468.cold.1
+ __70-[BrowserViewController collectAutoFillFormMetadataJSONForScope:mode:]_block_invoke.1440
+ __71-[BrowserViewController _installStartPageWithPreservingFirstResponder:]_block_invoke.1231
+ __79-[NSURL(SafariNSURLExtras) safari_isEligibleForUseInWebContentContextMenuItems]_block_invoke.128
+ __81-[BrowserWindowPersistentState initWithWindowState:tabGroups:encryptionProvider:]_block_invoke.36
+ __84-[BrowserViewController _getSaveDataForFrame:originURL:usingMode:completionHandler:]_block_invoke.792
+ __84-[BrowserViewController _getSaveDataForFrame:originURL:usingMode:completionHandler:]_block_invoke.796
+ __84-[BrowserViewController _getSaveDataForFrame:originURL:usingMode:completionHandler:]_block_invoke.796.cold.1
+ __84-[BrowserViewController _loadQueuedNavigationWithURLRequest:shouldLoadInNewProcess:]_block_invoke.893
+ __96-[DownloadsManager download:decideDestinationUsingResponse:suggestedFilename:completionHandler:]_block_invoke.158
+ __96-[DownloadsManager download:decideDestinationUsingResponse:suggestedFilename:completionHandler:]_block_invoke.164
+ __96-[DownloadsManager download:decideDestinationUsingResponse:suggestedFilename:completionHandler:]_block_invoke.167
+ __96-[DownloadsManager download:decideDestinationUsingResponse:suggestedFilename:completionHandler:]_block_invoke_2.165
+ __99-[BrowserViewController _decidePolicyForRemoteNotificationPermissionRequestWithID:referrerURLHost:]_block_invoke.1527
+ __CFURLAttachSecurityScopeToFileURL
+ __OBJC_$_INSTANCE_METHODS_UnifiedTabBarFilterView
+ __OBJC_CLASS_RO_$_UnifiedTabBarFilterView
+ __OBJC_METACLASS_RO_$_UnifiedTabBarFilterView
+ __ZZ59-[NSURL(SafariNSURLExtras) _safari_fileSystemHandlingQueue]E5queue
+ __ZZ59-[NSURL(SafariNSURLExtras) _safari_fileSystemHandlingQueue]E9onceToken
+ ___102-[SafariSandboxBrokerConnection moveDownloadedFilesAtURLs:inDownloadWithIdentifier:completionHandler:]_block_invoke
+ ___104-[NSWorkspace(SafariNSWorkspaceExtras) safari_createInternetLocationFileWithURL:title:inDirectoryAtURL:]_block_invoke
+ ___104-[NSWorkspace(SafariNSWorkspaceExtras) safari_createInternetLocationFileWithURL:title:inDirectoryAtURL:]_block_invoke_2
+ ___106-[SafariSandboxBroker extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:]_block_invoke
+ ___107-[SafariSandboxBroker _extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:]_block_invoke
+ ___107-[SafariSandboxBroker _extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:]_block_invoke_2
+ ___116-[SafariSandboxBrokerConnection extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:]_block_invoke
+ ___127-[NSURL(SafariNSURLExtras) safari_setQuarantineInformationWithOriginURL:dataURL:shouldSetPrivacySensitiveQuarantineProperties:]_block_invoke
+ ___167-[NSURL(SafariNSURLExtras) safari_setQuarantineInformationWithDownloadRequest:shouldSetPrivacySensitiveQuarantineProperties:shouldUseRequestURLAsOriginURLIfNecessary:]_block_invoke
+ ___27-[DownloadFile setFileURL:]_block_invoke
+ ___59-[NSURL(SafariNSURLExtras) _safari_fileSystemHandlingQueue]_block_invoke
+ ___82-[DefaultBrowserPromptingManager _showDefaultBrowserBannerIfNecessaryWithTrigger:]_block_invoke
+ ___86-[NSURL(SafariNSURLExtras) safari_setSpotlightDownloadMetadataWithOriginURL:referrer:]_block_invoke
+ ___92-[SafariSandboxBroker moveDownloadedFilesAtURLs:inDownloadWithIdentifier:completionHandler:]_block_invoke
+ ___95-[SafariSandboxBroker _moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:]_block_invoke
+ ___block_descriptor_40_ea8_32s_e19_B24?0"NSURL"8^16l
+ ___block_descriptor_40_ea8_32s_e35_v40?0"NSString"8"NSURL"16Q24^B32l
+ ___block_descriptor_48_e8_32s40s_e21_v20?0B8"NSBundle"12l
+ ___block_descriptor_56_ea8_32s40s48s_e34_v24?0"NSDictionary"8"NSError"16l
+ ___block_descriptor_72_ea8_32s40s48s56s64bs_e54_v24?0"SafariSandboxDownloadBundleToken"8"NSError"16l
+ ___block_descriptor_72_ea8_32s40s48s56s64r_e22_v32?0"NSURL"8Q16^B24l
+ __block_literal_global.1041
+ __block_literal_global.1044
+ __block_literal_global.1052
+ __block_literal_global.1210
+ __block_literal_global.1233
+ __block_literal_global.1260
+ __block_literal_global.1285
+ __block_literal_global.1371
+ __block_literal_global.1412
+ __block_literal_global.1419
+ __block_literal_global.1445
+ __block_literal_global.1448
+ __block_literal_global.1475
+ __block_literal_global.1561
+ __block_literal_global.161
+ __block_literal_global.177
+ __block_literal_global.181
+ __block_literal_global.202
+ __block_literal_global.249
+ __block_literal_global.268
+ __block_literal_global.274
+ __block_literal_global.281
+ __block_literal_global.3144
+ __block_literal_global.335
+ __block_literal_global.338
+ __block_literal_global.4009
+ __block_literal_global.4011
+ __block_literal_global.430
+ __block_literal_global.432
+ __block_literal_global.434
+ __block_literal_global.450
+ __block_literal_global.457
+ __block_literal_global.463
+ __block_literal_global.465
+ __block_literal_global.467
+ __block_literal_global.63
+ __block_literal_global.716
+ __block_literal_global.718
+ __block_literal_global.892
+ __block_literal_global.911
+ __block_literal_global.997
+ _commonInit
+ _objc_msgSend$_addPostDownloadFileWithURL:
+ _objc_msgSend$_createNotificationBundleAtBundleDestination:withDisplayName:forExtractedPackage:
+ _objc_msgSend$_download:didCreateDestinationAtURL:
+ _objc_msgSend$_extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:
+ _objc_msgSend$_fileURLForSingleChildItemAtURL:
+ _objc_msgSend$_moveDownloadedFilesWithURLs:inDownloadWithIdentifier:completionHandler:
+ _objc_msgSend$_reportInvalidDownloadFileErrorAtURL:
+ _objc_msgSend$_safari_fileSystemHandlingQueue
+ _objc_msgSend$_safari_setQuarantineInformationWithOriginURL:dataURL:shouldSetPrivacySensitiveQuarantineProperties:
+ _objc_msgSend$_scrollPocketElementStyle
+ _objc_msgSend$_setDownloadFileWithURL:
+ _objc_msgSend$_showDefaultBrowserBannerIfNecessaryWithTrigger:
+ _objc_msgSend$_storePrivateClickMeasurementWithSourceID:destinationURL:reportEndpoint:
+ _objc_msgSend$_storeSimulatedPrivateClickMeasurementConversionWithPriority:triggerData:sourceURL:destinationURL:
+ _objc_msgSend$_tokenByIssuingSandboxExtension:forFileAtURL:flags:
+ _objc_msgSend$_updateFileURL:ofFile:
+ _objc_msgSend$alertInsufficientDiskSpaceSheetForDownloadWithFilename:atURL:
+ _objc_msgSend$alertInvalidDownloadFileErrorAtURL:
+ _objc_msgSend$alertPermissionDeniedDownloadFileErrorForURL:
+ _objc_msgSend$createInternetLocationFileHierarchyInDirectoryAtURL:
+ _objc_msgSend$currentFileURL
+ _objc_msgSend$downloadsManager:reportInsufficientDiskSpaceSheetForDownloadWithFilename:atURL:
+ _objc_msgSend$downloadsManager:reportInvalidDownloadFileErrorAtURL:
+ _objc_msgSend$downloadsManager:reportPermissionDeniedDownloadFileErrorAtURL:
+ _objc_msgSend$existingFileURLResolvingBookmarkDataIfNeededWithError:
+ _objc_msgSend$extractDownloadedArchiveWithURL:ofType:forDownloadWithIdentifier:completionHandler:
+ _objc_msgSend$filesForUnarchivedFileAtURL:
+ _objc_msgSend$forceShowDefaultBrowserBannerWhenReadyWithTrigger:
+ _objc_msgSend$initWithBookmarkData:
+ _objc_msgSend$initWithBytesNoCopy:length:freeWhenDone:
+ _objc_msgSend$initWithFilename:
+ _objc_msgSend$initWithTitle:address:parentID:subtype:collectionType:
+ _objc_msgSend$initWithTitle:symbolImageName:favoritesFolderServerID:
+ _objc_msgSend$initWithUUID:lastVisitTime:
+ _objc_msgSend$initWithUUID:title:url:
+ _objc_msgSend$initWithUUID:title:url:pinned:pinnedTitle:pinnedURL:localAttributes:cookiesUUID:localStorageUUID:sessionStorageUUID:
+ _objc_msgSend$localOrUnnamedTabGroupForRestoration:inProfileWithIdentifier:
+ _objc_msgSend$moveDownloadedFilesAtURLs:inDownloadWithIdentifier:completionHandler:
+ _objc_msgSend$recordUserSetDefaultBrowser
+ _objc_msgSend$recordUserShownDefaultBrowserBanner
+ _objc_msgSend$resultWithTouchIcon:host:isFavicon:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:error:
+ _objc_msgSend$resumeDownloadAtFileURL:
+ _objc_msgSend$safari_appendStartPageTab
+ _objc_msgSend$safari_applyQuarantineSandboxAndDownloadFlags
+ _objc_msgSend$safari_copyItemAtURL:toURLWithUniqueName:error:
+ _objc_msgSend$safari_createDirectoryWithUniqueNameAtURL:error:
+ _objc_msgSend$safari_createInternetLocationFileWithURL:title:inDirectoryAtURL:
+ _objc_msgSend$safari_downloadAssessmentForURL:
+ _objc_msgSend$safari_markItemAsUsed
+ _objc_msgSend$safari_moveItemAtURL:toURLWithUniqueName:error:
+ _objc_msgSend$safari_setQuarantineInformationWithDownloadRequest:shouldSetPrivacySensitiveQuarantineProperties:shouldUseRequestURLAsOriginURLIfNecessary:
+ _objc_msgSend$safari_setQuarantineInformationWithOriginURL:dataURL:shouldSetPrivacySensitiveQuarantineProperties:
+ _objc_msgSend$safari_setSpotlightDownloadMetadataWithOriginURL:referrer:
+ _objc_msgSend$safari_volumeName
+ _objc_msgSend$safari_writeToUniqueFileURL:error:
+ _objc_msgSend$setDownloadFileWithURL:
+ _objc_msgSend$setFileURL:
+ _objc_msgSend$showDefaultBrowserBannerTriggeringAttribution:
+ _objc_msgSend$startPageTab
+ _objc_msgSend$unarchiveFileWithSubpath:inDirectoryWithFileHandle:completionHandler:
+ _objc_msgSend$writeUniqueFileInDirectoryAtURL:error:usingBlock:
- +[DownloadFile filesForUnarchivedFileAtPath:]
- -[AppController alertInsufficientDiskSpaceSheetForDownloadWithFilename:atPath:]
- -[AppController alertInvalidDownloadFileErrorForPath:]
- -[AppController alertPermissionDeniedDownloadFileErrorForPath:]
- -[BrowserWindowController deviceIdentifier]
- -[DefaultBrowserPromptingManager forceShowDefaultBrowserBannerWhenReady]
- -[DownloadAlertsManager alertInsufficientDiskSpaceSheetForDownloadWithFilename:atPath:]
- -[DownloadAlertsManager alertInvalidDownloadFileErrorForPath:]
- -[DownloadAlertsManager alertPermissionDeniedDownloadFileErrorForPath:]
- -[DownloadFile _setInitialDownloadPath:]
- -[DownloadFile aliasedOrOriginalPath]
- -[DownloadFile aliasedOrOriginalURL]
- -[DownloadFile aliasedOrOriginalURL].cold.1
- -[DownloadFile initWithBookmarkData:pathString:]
- -[DownloadFile initWithPath:]
- -[DownloadFile path]
- -[DownloadFile setPath:]
- -[DownloadFile setPath:].cold.1
- -[DownloadFile setPath:].cold.2
- -[DownloadFile setPath:].cold.3
- -[DownloadFile setPath:].cold.4
- -[DownloadProgressEntry _addPostDownloadFileWithPath:]
- -[DownloadProgressEntry _setDownloadFileWithPath:]
- -[DownloadProgressEntry _updatePath:ofFile:]
- -[DownloadProgressEntry aliasFileExists]
- -[DownloadProgressEntry currentPath]
- -[DownloadProgressEntry fileExists]
- -[DownloadProgressEntry setDownloadFileWithPath:]
- -[DownloadViewController tableView:writeRowsWithIndexes:toPasteboard:]
- -[DownloadsManager _download:didCreateDestination:]
- -[DownloadsManager _reportInvalidDownloadFileErrorForPath:]
- -[DownloadsManager resumeDownloadAtPath:]
- -[FileWrapper writeToURL:shouldSetPrivacySensitiveQuarantineProperties:]
- -[LibraryViewController deviceIdentifier]
- -[NSFileManager(SafariNSFileManagerExtras) _quarantineOriginURLForRequestMainDocumentURL:requestURL:shouldUseRequestURLAsFallback:]
- -[NSFileManager(SafariNSFileManagerExtras) safari_applyQuarantineSandboxAndDownloadFlagsToFileAtPath:]
- -[NSFileManager(SafariNSFileManagerExtras) safari_applyQuarantineSandboxAndDownloadFlagsToFileAtPath:].cold.1
- -[NSFileManager(SafariNSFileManagerExtras) safari_applyQuarantineSandboxAndDownloadFlagsToFileAtPath:].cold.2
- -[NSFileManager(SafariNSFileManagerExtras) safari_applyQuarantineSandboxAndDownloadFlagsToFileAtPath:].cold.3
- -[NSFileManager(SafariNSFileManagerExtras) safari_fileExistsAtURLIncludingBrokenSymlink:]
- -[NSFileManager(SafariNSFileManagerExtras) safari_isPathOnBootVolume:]
- -[NSFileManager(SafariNSFileManagerExtras) safari_markItemAsUsedAtURL:]
- -[NSFileManager(SafariNSFileManagerExtras) safari_pathForSingleItemAtPath:]
- -[NSFileManager(SafariNSFileManagerExtras) safari_setQuarantineInformationForFilePath:downloadRequest:shouldSetPrivacySensitiveQuarantineProperties:]
- -[NSFileManager(SafariNSFileManagerExtras) safari_setQuarantineInformationForFilePath:downloadRequest:shouldSetPrivacySensitiveQuarantineProperties:shouldUseRequestURLAsOriginURLIfNecessary:]
- -[NSFileManager(SafariNSFileManagerExtras) safari_setQuarantineInformationForFilePath:originURL:dataURL:shouldSetPrivacySensitiveQuarantineProperties:]
- -[NSFileManager(SafariNSFileManagerExtras) safari_setQuarantineInformationForFilePath:originURL:dataURL:shouldSetPrivacySensitiveQuarantineProperties:].cold.1
- -[NSFileManager(SafariNSFileManagerExtras) safari_setSpotlightDownloadMetadataForURL:referrer:atPath:]
- -[NSWorkspace(SafariNSWorkspaceExtras) createInternetLocationFileInDirectory:withURL:title:]
- -[NSWorkspace(SafariNSWorkspaceExtras) downloadAssessmentForPath:]
- -[RemoteNotificationVerificationRequestProxy _createNotificationBundleForExtractedPackage:atBundleDestination:withDisplayName:]
- -[RestrictedSandboxBroker extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:]
- -[RestrictedSandboxBroker moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:]
- -[SafariSandboxBroker _extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:]
- -[SafariSandboxBroker _extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:].cold.1
- -[SafariSandboxBroker _extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:].cold.2
- -[SafariSandboxBroker _extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:].cold.3
- -[SafariSandboxBroker _moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:]
- -[SafariSandboxBroker _moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:].cold.1
- -[SafariSandboxBroker _moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:].cold.2
- -[SafariSandboxBroker _moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:].cold.3
- -[SafariSandboxBroker _moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:].cold.4
- -[SafariSandboxBroker _moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:].cold.5
- -[SafariSandboxBroker _moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:].cold.6
- -[SafariSandboxBroker _moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:].cold.7
- -[SafariSandboxBroker extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:]
- -[SafariSandboxBroker moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:]
- -[SafariSandboxBrokerConnection extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:]
- -[SafariSandboxBrokerConnection moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:]
- -[SafariWebBookmark(BrowserAdditions) createInternetLocationFileHierarchyInDirectory:]
- -[WBMutableTabGroup(SafariWBTabGroupExtras) safari_appendStartPageTabWithDeviceIdentifier:]
- GCC_except_table1249
- GCC_except_table1254
- GCC_except_table1256
- GCC_except_table1283
- GCC_except_table1285
- GCC_except_table1298
- GCC_except_table1312
- GCC_except_table1318
- GCC_except_table1322
- GCC_except_table1343
- GCC_except_table1344
- GCC_except_table1345
- GCC_except_table1350
- GCC_except_table1360
- GCC_except_table1364
- GCC_except_table1547
- GCC_except_table1549
- GCC_except_table1553
- GCC_except_table1557
- GCC_except_table1559
- GCC_except_table1563
- GCC_except_table1578
- GCC_except_table1600
- GCC_except_table1602
- GCC_except_table1618
- GCC_except_table1619
- GCC_except_table1623
- GCC_except_table1627
- GCC_except_table1629
- GCC_except_table1632
- GCC_except_table1634
- GCC_except_table1636
- GCC_except_table1641
- GCC_except_table1644
- GCC_except_table1648
- GCC_except_table1650
- GCC_except_table1652
- OBJC_IVAR_$_DownloadFile._initialDownloadPath
- OBJC_IVAR_$_DownloadFile._isAliasOrSymlink
- _MDItemCreate
- _NSFilePathErrorKey
- _NSURLIsAliasFileKey
- _NSURLVolumeIdentifierKey
- _NSURLVolumeNameKey
- __103-[BrowserViewController _handleErrorForWebView:isMainFrame:pageLoadType:error:getIsTryingFallbackURLs:]_block_invoke.456
- __108-[LibraryViewController _getItemsToRemoveInsertAndMoveFromCurrentUUIDs:toUUIDs:outRemove:outInsert:outMove:]_block_invoke.244
- __113-[BrowserViewController _focusFieldForStreamlinedLoginWithFormDataController:metadataProvider:completionHandler:]_block_invoke.1160
- __178-[BrowserViewController _loadURLRequest:tabLabel:lifetime:allowJavaScript:waitInQueue:clearFallbackURLs:inNewProcess:skipSyncableTabUpdates:canAttemptUpgradingRequestURLToHTTPS:]_block_invoke.434
- __178-[BrowserViewController _loadURLRequest:tabLabel:lifetime:allowJavaScript:waitInQueue:clearFallbackURLs:inNewProcess:skipSyncableTabUpdates:canAttemptUpgradingRequestURLToHTTPS:]_block_invoke.437
- __32-[DownloadProgressEntry _resume]_block_invoke.151
- __32-[DownloadProgressEntry _resume]_block_invoke.156
- __32-[DownloadProgressEntry _resume]_block_invoke.159
- __39-[DownloadViewController _openEntries:]_block_invoke.22
- __39-[DownloadViewController _openEntries:]_block_invoke.27
- __39-[DownloadViewController _openEntries:]_block_invoke_2.23
- __39-[DownloadViewController _openEntries:]_block_invoke_2.23.cold.1
- __40-[LibraryViewController updateTabGroups]_block_invoke.262
- __40-[LibraryViewController updateTabGroups]_block_invoke.268
- __40-[LibraryViewController updateTabGroups]_block_invoke_2.263
- __45-[BrowserViewController _restorePendingState]_block_invoke.870
- __45-[BrowserViewController _restorePendingState]_block_invoke.870.cold.1
- __45-[BrowserViewController didGeneratePassword:]_block_invoke.1057
- __45-[DownloadProgressEntry _addUnarchivedFiles:]_block_invoke.218
- __48-[DownloadProgressEntry _startReportingProgress]_block_invoke.234
- __48-[DownloadProgressEntry _startReportingProgress]_block_invoke_2.235
- __51-[DownloadProgressEntry openWithCompletionHandler:]_block_invoke.142
- __53-[BrowserViewController readerControllerDidActivate:]_block_invoke.1304
- __53-[BrowserWindowPersistentState restoreBrowserWindow:]_block_invoke.49
- __54-[ReadingListImageProvider _fetchLeadImageForRequest:]_block_invoke.18
- __58-[ReadingListImageProvider _fetchFallbackImageForRequest:]_block_invoke.20
- __58-[ReadingListImageProvider _fetchFallbackImageForRequest:]_block_invoke.24
- __58-[ReadingListImageProvider _fetchFallbackImageForRequest:]_block_invoke.30
- __62-[BrowserViewController _checkIfPageContainsCalendarEventNow:]_block_invoke.878
- __62-[BrowserViewController _checkIfPageContainsCalendarEventNow:]_block_invoke_2.879
- __62-[BrowserViewController _checkIfPageContainsCalendarEventNow:]_block_invoke_2.879.cold.1
- __62-[BrowserViewController _checkIfPageContainsCalendarEventNow:]_block_invoke_2.879.cold.2
- __63-[LibraryViewController _appendTabsWithTitles:urls:toTabGroup:]_block_invoke.236
- __64-[LibraryViewController outlineView:acceptDrop:item:childIndex:]_block_invoke.177
- __66-[BrowserViewController computeTabLabelIncludingDebuggingContent:]_block_invoke.1317
- __66-[DownloadProgressEntry _startPostProcessingIfDoneWithResumeData:]_block_invoke.228
- __67-[DownloadProgressEntry _moveFilesFromBundleWithCompletionHandler:]_block_invoke.200
- __67-[DownloadProgressEntry _moveFilesFromBundleWithCompletionHandler:]_block_invoke.200.cold.1
- __68-[BrowserViewController requestSnapshotWithWidth:completionHandler:]_block_invoke.1462
- __68-[BrowserViewController requestSnapshotWithWidth:completionHandler:]_block_invoke.1462.cold.1
- __70-[BrowserViewController collectAutoFillFormMetadataJSONForScope:mode:]_block_invoke.1434
- __71-[BrowserViewController _installStartPageWithPreservingFirstResponder:]_block_invoke.1225
- __79-[NSURL(SafariNSURLExtras) safari_isEligibleForUseInWebContentContextMenuItems]_block_invoke.124
- __81-[BrowserWindowPersistentState initWithWindowState:tabGroups:encryptionProvider:]_block_invoke.37
- __84-[BrowserViewController _getSaveDataForFrame:originURL:usingMode:completionHandler:]_block_invoke.786
- __84-[BrowserViewController _getSaveDataForFrame:originURL:usingMode:completionHandler:]_block_invoke.790
- __84-[BrowserViewController _getSaveDataForFrame:originURL:usingMode:completionHandler:]_block_invoke.790.cold.1
- __84-[BrowserViewController _loadQueuedNavigationWithURLRequest:shouldLoadInNewProcess:]_block_invoke.887
- __92-[NSWorkspace(SafariNSWorkspaceExtras) createInternetLocationFileInDirectory:withURL:title:]_block_invoke.cold.1
- __96-[DownloadsManager download:decideDestinationUsingResponse:suggestedFilename:completionHandler:]_block_invoke.160
- __96-[DownloadsManager download:decideDestinationUsingResponse:suggestedFilename:completionHandler:]_block_invoke.165
- __96-[DownloadsManager download:decideDestinationUsingResponse:suggestedFilename:completionHandler:]_block_invoke.169
- __96-[DownloadsManager download:decideDestinationUsingResponse:suggestedFilename:completionHandler:]_block_invoke_2.166
- __99-[BrowserViewController _decidePolicyForRemoteNotificationPermissionRequestWithID:referrerURLHost:]_block_invoke.1521
- ___102-[NSFileManager(SafariNSFileManagerExtras) safari_setSpotlightDownloadMetadataForURL:referrer:atPath:]_block_invoke
- ___105-[SafariSandboxBrokerConnection moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:]_block_invoke
- ___107-[SafariSandboxBroker extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:]_block_invoke
- ___108-[SafariSandboxBroker _extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:]_block_invoke
- ___108-[SafariSandboxBroker _extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:]_block_invoke_2
- ___117-[SafariSandboxBrokerConnection extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:]_block_invoke
- ___70-[DefaultBrowserPromptingManager _showDefaultBrowserBannerIfNecessary]_block_invoke
- ___70-[DownloadViewController tableView:writeRowsWithIndexes:toPasteboard:]_block_invoke
- ___92-[NSWorkspace(SafariNSWorkspaceExtras) createInternetLocationFileInDirectory:withURL:title:]_block_invoke
- ___95-[SafariSandboxBroker moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:]_block_invoke
- ___96-[SafariSandboxBroker _moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:]_block_invoke
- ___block_descriptor_40_e8_32s_e21_v20?0B8"NSBundle"12l
- ___block_descriptor_48_ea8_32s40s_e35_v40?0"NSString"8"NSURL"16Q24^B32l
- ___block_descriptor_56_ea8_32s40s48s_e27_v16?0"WBMutableTabGroup"8l
- ___block_descriptor_56_ea8_32s40s48s_e30_v24?0"NSString"8"NSError"16l
- ___block_descriptor_64_ea8_32s40s48s56bs_e54_v24?0"SafariSandboxDownloadBundleToken"8"NSError"16l
- ___block_descriptor_72_ea8_32s40s48s56s64r_e25_v32?0"NSString"8Q16^B24l
- __block_literal_global.1035
- __block_literal_global.1038
- __block_literal_global.1046
- __block_literal_global.1204
- __block_literal_global.1227
- __block_literal_global.1254
- __block_literal_global.1279
- __block_literal_global.1365
- __block_literal_global.138
- __block_literal_global.1406
- __block_literal_global.1413
- __block_literal_global.1439
- __block_literal_global.1442
- __block_literal_global.1505
- __block_literal_global.155
- __block_literal_global.1555
- __block_literal_global.163
- __block_literal_global.179
- __block_literal_global.201
- __block_literal_global.253
- __block_literal_global.276
- __block_literal_global.3142
- __block_literal_global.334
- __block_literal_global.337
- __block_literal_global.3999
- __block_literal_global.4001
- __block_literal_global.424
- __block_literal_global.426
- __block_literal_global.428
- __block_literal_global.444
- __block_literal_global.454
- __block_literal_global.460
- __block_literal_global.462
- __block_literal_global.464
- __block_literal_global.64
- __block_literal_global.710
- __block_literal_global.712
- __block_literal_global.886
- __block_literal_global.905
- __block_literal_global.991
- _lstat
- _objc_msgSend$_addPostDownloadFileWithPath:
- _objc_msgSend$_createNotificationBundleForExtractedPackage:atBundleDestination:withDisplayName:
- _objc_msgSend$_download:didCreateDestination:
- _objc_msgSend$_extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:
- _objc_msgSend$_moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:
- _objc_msgSend$_quarantineOriginURLForRequestMainDocumentURL:requestURL:shouldUseRequestURLAsFallback:
- _objc_msgSend$_reportInvalidDownloadFileErrorForPath:
- _objc_msgSend$_setDownloadFileWithPath:
- _objc_msgSend$_setInitialDownloadPath:
- _objc_msgSend$_showDefaultBrowserBannerIfNecessary
- _objc_msgSend$_updatePath:ofFile:
- _objc_msgSend$alertInsufficientDiskSpaceSheetForDownloadWithFilename:atPath:
- _objc_msgSend$alertInvalidDownloadFileErrorForPath:
- _objc_msgSend$alertPermissionDeniedDownloadFileErrorForPath:
- _objc_msgSend$aliasFileExists
- _objc_msgSend$aliasedOrOriginalPath
- _objc_msgSend$aliasedOrOriginalURL
- _objc_msgSend$componentsToDisplayForPath:
- _objc_msgSend$createInternetLocationFileHierarchyInDirectory:
- _objc_msgSend$createInternetLocationFileInDirectory:withURL:title:
- _objc_msgSend$currentPath
- _objc_msgSend$downloadAssessmentForPath:
- _objc_msgSend$extractDownloadedArchiveWithPath:ofType:forDownloadWithIdentifier:completionHandler:
- _objc_msgSend$fileExists
- _objc_msgSend$filesForUnarchivedFileAtPath:
- _objc_msgSend$forceShowDefaultBrowserBannerWhenReady
- _objc_msgSend$initWithBookmarkData:pathString:
- _objc_msgSend$initWithTitle:address:parentID:subtype:deviceIdentifier:collectionType:
- _objc_msgSend$initWithTitle:deviceIdentifier:
- _objc_msgSend$initWithTitle:symbolImageName:favoritesFolderServerID:deviceIdentifier:
- _objc_msgSend$initWithTitle:url:deviceIdentifier:
- _objc_msgSend$initWithUUID:deviceIdentifier:
- _objc_msgSend$initWithUUID:deviceIdentifier:lastVisitTime:
- _objc_msgSend$initWithUUID:title:url:deviceIdentifier:
- _objc_msgSend$initWithUUID:title:url:pinned:pinnedTitle:pinnedURL:localAttributes:deviceIdentifier:cookiesUUID:localStorageUUID:sessionStorageUUID:
- _objc_msgSend$localOrUnnamedTabGroupForRestoration:inProfileWithIdentifier:deviceIdentifier:
- _objc_msgSend$moveDownloadedFilesWithPaths:inDownloadWithIdentifier:completionHandler:
- _objc_msgSend$moveItemAtPath:toPath:error:
- _objc_msgSend$resultWithTouchIcon:host:isFavicon:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:
- _objc_msgSend$resumeDownloadAtPath:
- _objc_msgSend$safari_URLWithUniqueFilename
- _objc_msgSend$safari_appendStartPageTabWithDeviceIdentifier:
- _objc_msgSend$safari_applyQuarantineSandboxAndDownloadFlagsToFileAtPath:
- _objc_msgSend$safari_isPathOnBootVolume:
- _objc_msgSend$safari_markItemAsUsedAtURL:
- _objc_msgSend$safari_moveFileToTrash:completionHandler:
- _objc_msgSend$safari_pathForSingleItemAtPath:
- _objc_msgSend$safari_pathWithUniqueFilenameForPath:
- _objc_msgSend$safari_setQuarantineInformationForFilePath:downloadRequest:shouldSetPrivacySensitiveQuarantineProperties:shouldUseRequestURLAsOriginURLIfNecessary:
- _objc_msgSend$safari_setQuarantineInformationForFilePath:originURL:dataURL:shouldSetPrivacySensitiveQuarantineProperties:
- _objc_msgSend$safari_setSpotlightDownloadMetadataForURL:referrer:atPath:
- _objc_msgSend$safari_writeToNewURL:
- _objc_msgSend$setDownloadFileWithPath:
- _objc_msgSend$showDefaultBrowserBanner
- _objc_msgSend$startPageTabWithDeviceIdentifier:
- _objc_msgSend$unarchiveFileWithName:inDirectoryWithHandle:completionHandler:
- _objc_msgSend$writeToURL:shouldSetPrivacySensitiveQuarantineProperties:

```
