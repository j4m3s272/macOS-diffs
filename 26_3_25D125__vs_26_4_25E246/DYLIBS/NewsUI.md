## NewsUI

> `/System/iOSSupport/System/Library/PrivateFrameworks/NewsUI.framework/Versions/A/NewsUI`

```diff

-5805.0.0.0.0
-  __TEXT.__text: 0x33170
-  __TEXT.__auth_stubs: 0x6f0
-  __TEXT.__objc_methlist: 0x630c
-  __TEXT.__const: 0x248
-  __TEXT.__cstring: 0x2094
-  __TEXT.__gcc_except_tab: 0x7c4
-  __TEXT.__oslogstring: 0xa55
+5871.0.0.0.0
+  __TEXT.__text: 0x384a8
+  __TEXT.__auth_stubs: 0x6d0
+  __TEXT.__objc_methlist: 0x65fc
+  __TEXT.__const: 0x258
+  __TEXT.__cstring: 0x2236
+  __TEXT.__gcc_except_tab: 0x808
+  __TEXT.__oslogstring: 0xf46
   __TEXT.__ustring: 0x146
-  __TEXT.__unwind_info: 0x1098
-  __TEXT.__objc_classname: 0x133d
-  __TEXT.__objc_methname: 0xf438
-  __TEXT.__objc_methtype: 0x3603
-  __TEXT.__objc_stubs: 0x92e0
-  __DATA_CONST.__got: 0x800
-  __DATA_CONST.__const: 0x1878
-  __DATA_CONST.__objc_classlist: 0x398
+  __TEXT.__unwind_info: 0x1380
+  __TEXT.__objc_classname: 0x13cc
+  __TEXT.__objc_methname: 0xfb4c
+  __TEXT.__objc_methtype: 0x3798
+  __TEXT.__objc_stubs: 0x98c0
+  __DATA_CONST.__got: 0x820
+  __DATA_CONST.__const: 0x18c0
+  __DATA_CONST.__objc_classlist: 0x3a8
   __DATA_CONST.__objc_catlist: 0x40
-  __DATA_CONST.__objc_protolist: 0x360
+  __DATA_CONST.__objc_protolist: 0x378
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3638
-  __DATA_CONST.__objc_protorefs: 0x1c8
-  __DATA_CONST.__objc_superrefs: 0x2e8
+  __DATA_CONST.__objc_selrefs: 0x37b8
+  __DATA_CONST.__objc_protorefs: 0x1d0
+  __DATA_CONST.__objc_superrefs: 0x2f8
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x388
-  __AUTH_CONST.__const: 0xd20
-  __AUTH_CONST.__cfstring: 0x1200
-  __AUTH_CONST.__objc_const: 0xdf28
+  __AUTH_CONST.__auth_got: 0x378
+  __AUTH_CONST.__const: 0xd60
+  __AUTH_CONST.__cfstring: 0x12a0
+  __AUTH_CONST.__objc_const: 0xe3d0
   __AUTH_CONST.__objc_doubleobj: 0x80
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x138
   __AUTH.__objc_data: 0xc80
-  __DATA.__objc_ivar: 0x5c8
-  __DATA.__data: 0x2880
+  __DATA.__objc_ivar: 0x600
+  __DATA.__data: 0x29a0
   __DATA.__bss: 0x60
-  __DATA_DIRTY.__objc_data: 0x1770
-  __DATA_DIRTY.__bss: 0xc0
+  __DATA_DIRTY.__objc_data: 0x1810
+  __DATA_DIRTY.__bss: 0xd0
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E468E842-9248-3A8A-A6BE-1B186F2EA0A1
-  Functions: 1625
-  Symbols:   5336
+  UUID: EFC7552E-9343-3426-8D2D-C7BA6495798F
+  Functions: 1689
+  Symbols:   5498
   CStrings:  0
 
Symbols:
+ -[NUANFAssetLoader documentController]
+ -[NUANFAssetLoader initWithDocumentController:flintResourceManager:]
+ -[NUANFAssetLoader setDocumentController:]
+ -[NUANFResourceDataSource .cxx_destruct]
+ -[NUANFResourceDataSource assetLoader]
+ -[NUANFResourceDataSource configureWithDocumentController:assetLoader:]
+ -[NUANFResourceDataSource documentController]
+ -[NUANFResourceDataSource fallbackAssetForImageRequest:original:]
+ -[NUANFResourceDataSource fileURLForURL:onCompletion:onError:]
+ -[NUANFResourceDataSource headline]
+ -[NUANFResourceDataSource imageDecodingQueue]
+ -[NUANFResourceDataSource initWithNetworkReachability:resourceURLTranslator:headline:]
+ -[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]
+ -[NUANFResourceDataSource networkReachability]
+ -[NUANFResourceDataSource resourceURLTranslator]
+ -[NUANFResourceDataSource setAssetLoader:]
+ -[NUANFResourceDataSource setDocumentController:]
+ -[NUANFResourceDataSource translateURL:]
+ -[NUArticleHostViewController articleViewController:didDetectLiveUpdates:headline:]
+ -[NUArticleHostViewController liveCoverageDelegate]
+ -[NUArticleHostViewController reloadArticleWithLatestLiveCoverageContent]
+ -[NUArticleHostViewController setLiveCoverageDelegate:]
+ -[NUArticleScrollPositionManager headlineDidScroll:position:timeSpent:]
+ -[NUArticleScrollPositionManager headlineWillDisappear:position:timeSpent:]
+ -[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:liveCoverageManager:]
+ -[NUArticleViewController latestLiveCoverageContext]
+ -[NUArticleViewController liveCoverageDelegate]
+ -[NUArticleViewController liveCoverageManager:didDetectNewContent:newPostCount:]
+ -[NUArticleViewController liveCoverageManager:didFailWithError:]
+ -[NUArticleViewController liveCoverageManager:didFailWithError:].cold.1
+ -[NUArticleViewController liveCoverageManager]
+ -[NUArticleViewController processScrollPositionForViewDisappearance]
+ -[NUArticleViewController reloadArticleWithLatestLiveCoverageContent]
+ -[NUArticleViewController reloadArticleWithLatestLiveCoverageContent].cold.1
+ -[NUArticleViewController setLatestLiveCoverageContext:]
+ -[NUArticleViewController setLiveCoverageDelegate:]
+ -[NUArticleViewController timeSpentInArticle]
+ -[NUArticleViewController updateScrollPosition]
+ -[NULiveCoverageManager .cxx_destruct]
+ -[NULiveCoverageManager applicationWillEnterForeground:]
+ -[NULiveCoverageManager articleDataProvider]
+ -[NULiveCoverageManager configuration]
+ -[NULiveCoverageManager countLiveBlogPostsInContext:]
+ -[NULiveCoverageManager dealloc]
+ -[NULiveCoverageManager delegate]
+ -[NULiveCoverageManager effectivePollingInterval]
+ -[NULiveCoverageManager hasInitializedPostCount]
+ -[NULiveCoverageManager initWithArticleDataProvider:configurationManager:]
+ -[NULiveCoverageManager isArticleCurrentlyLive:]
+ -[NULiveCoverageManager isPolling]
+ -[NULiveCoverageManager lastLiveBlogPostCount]
+ -[NULiveCoverageManager performPollingCheck]
+ -[NULiveCoverageManager pollingTimer]
+ -[NULiveCoverageManager processNewContext:]
+ -[NULiveCoverageManager schedulePollingTimer]
+ -[NULiveCoverageManager setDelegate:]
+ -[NULiveCoverageManager setHasInitializedPostCount:]
+ -[NULiveCoverageManager setInitialContext:]
+ -[NULiveCoverageManager setLastLiveBlogPostCount:]
+ -[NULiveCoverageManager setPollingTimer:]
+ -[NULiveCoverageManager shouldEnablePolling]
+ -[NULiveCoverageManager startPolling]
+ -[NULiveCoverageManager stopPollingTimer]
+ -[NULiveCoverageManager stopPolling]
+ GCC_except_table13
+ GCC_except_table16
+ GCC_except_table20
+ GCC_except_table23
+ GCC_except_table35
+ GCC_except_table36
+ GCC_except_table73
+ NULiveCoverageLog.cold.1
+ NULiveCoverageLog.once
+ NULiveCoverageLog.result
+ OBJC_IVAR_$_NUANFAssetLoader._documentController
+ OBJC_IVAR_$_NUANFResourceDataSource._assetLoader
+ OBJC_IVAR_$_NUANFResourceDataSource._documentController
+ OBJC_IVAR_$_NUANFResourceDataSource._headline
+ OBJC_IVAR_$_NUANFResourceDataSource._imageDecodingQueue
+ OBJC_IVAR_$_NUANFResourceDataSource._networkReachability
+ OBJC_IVAR_$_NUANFResourceDataSource._resourceURLTranslator
+ OBJC_IVAR_$_NUArticleHostViewController._liveCoverageDelegate
+ OBJC_IVAR_$_NUArticleViewController._latestLiveCoverageContext
+ OBJC_IVAR_$_NUArticleViewController._liveCoverageDelegate
+ OBJC_IVAR_$_NUArticleViewController._liveCoverageManager
+ OBJC_IVAR_$_NULiveCoverageManager._articleDataProvider
+ OBJC_IVAR_$_NULiveCoverageManager._configuration
+ OBJC_IVAR_$_NULiveCoverageManager._delegate
+ OBJC_IVAR_$_NULiveCoverageManager._hasInitializedPostCount
+ OBJC_IVAR_$_NULiveCoverageManager._lastLiveBlogPostCount
+ OBJC_IVAR_$_NULiveCoverageManager._pollingTimer
+ _NULiveCoverageLog
+ _OBJC_$_PROP_LIST_NUArticleViewControllerFactory.575
+ _OBJC_CLASS_$_NUANFResourceDataSource
+ _OBJC_CLASS_$_NULiveCoverageManager
+ _OBJC_CLASS_$_SXComponents
+ _OBJC_CLASS_$_SXLatestLivePostScrollPosition
+ _OBJC_METACLASS_$_NUANFResourceDataSource
+ _OBJC_METACLASS_$_NULiveCoverageManager
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ __49-[NUANFArticleDataProvider reloadArticleIfNeeded]_block_invoke.51
+ __70-[NUANFArticleDataProvider setupAssetPrefetchRequestEventsWithEvents:]_block_invoke.55
+ __OBJC_$_INSTANCE_METHODS_NUANFResourceDataSource
+ __OBJC_$_INSTANCE_METHODS_NULiveCoverageManager
+ __OBJC_$_INSTANCE_VARIABLES_NUANFResourceDataSource
+ __OBJC_$_INSTANCE_VARIABLES_NULiveCoverageManager
+ __OBJC_$_PROP_LIST_NUANFResourceDataSource
+ __OBJC_$_PROP_LIST_NULiveCoverageManager
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_FCCacheInvalidating
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NUArticleViewControllerLiveCoverageDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NULiveCoverageManagerDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_FCCacheInvalidating
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NUArticleViewControllerLiveCoverageDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NULiveCoverageManagerDelegate
+ __OBJC_$_PROTOCOL_REFS_NUArticleViewControllerLiveCoverageDelegate
+ __OBJC_$_PROTOCOL_REFS_NULiveCoverageManagerDelegate
+ __OBJC_CLASS_PROTOCOLS_$_NUANFResourceDataSource
+ __OBJC_CLASS_RO_$_NUANFResourceDataSource
+ __OBJC_CLASS_RO_$_NULiveCoverageManager
+ __OBJC_LABEL_PROTOCOL_$_FCCacheInvalidating
+ __OBJC_LABEL_PROTOCOL_$_NUArticleViewControllerLiveCoverageDelegate
+ __OBJC_LABEL_PROTOCOL_$_NULiveCoverageManagerDelegate
+ __OBJC_METACLASS_RO_$_NUANFResourceDataSource
+ __OBJC_METACLASS_RO_$_NULiveCoverageManager
+ __OBJC_PROTOCOL_$_FCCacheInvalidating
+ __OBJC_PROTOCOL_$_NUArticleViewControllerLiveCoverageDelegate
+ __OBJC_PROTOCOL_$_NULiveCoverageManagerDelegate
+ __OBJC_PROTOCOL_REFERENCE_$_NUArticleDataProvider
+ ___130-[NUArticleViewControllerFactory createArticleViewControllerWithArticle:issue:context:relativePriority:articleHostViewController:]_block_invoke_4
+ ___286-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:liveCoverageManager:]_block_invoke
+ ___286-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:liveCoverageManager:]_block_invoke_2
+ ___286-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:liveCoverageManager:]_block_invoke_3
+ ___286-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:liveCoverageManager:]_block_invoke_4
+ ___286-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:liveCoverageManager:]_block_invoke_5
+ ___286-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:liveCoverageManager:]_block_invoke_6
+ ___36-[NUArticleAssembly loadInRegistry:]_block_invoke_35
+ ___43-[NULiveCoverageManager processNewContext:]_block_invoke
+ ___44-[NULiveCoverageManager performPollingCheck]_block_invoke
+ ___47-[NUArticleViewController updateScrollPosition]_block_invoke
+ ___53-[NULiveCoverageManager countLiveBlogPostsInContext:]_block_invoke
+ ___62-[NUANFResourceDataSource fileURLForURL:onCompletion:onError:]_block_invoke
+ ___62-[NUANFResourceDataSource fileURLForURL:onCompletion:onError:]_block_invoke_2
+ ___62-[NUANFResourceDataSource fileURLForURL:onCompletion:onError:]_block_invoke_3
+ ___62-[NUANFResourceDataSource fileURLForURL:onCompletion:onError:]_block_invoke_4
+ ___65-[NUANFResourceDataSource fallbackAssetForImageRequest:original:]_block_invoke
+ ___68-[NUANFAssetLoader initWithDocumentController:flintResourceManager:]_block_invoke
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke_10
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke_2
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke_3
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke_4
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke_5
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke_6
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke_7
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke_8
+ ___69-[NUANFResourceDataSource loadImagesForImageRequest:completionBlock:]_block_invoke_9
+ ___NULiveCoverageLog_block_invoke
+ ___block_descriptor_32_e45_"NULiveCoverageManager"16?0"<TFResolver>"8l
+ ___block_descriptor_40_e8_32r_e40_B24?0"SXComponents"8"<SXComponent>"16lr32l8
+ ___block_descriptor_48_e8_32bs40w_e43_v24?0"<FCAssetDataProvider>"8"NSError"16lw40l8s32l8
+ __block_literal_global.1006
+ __block_literal_global.1009
+ __block_literal_global.1021
+ __block_literal_global.1028
+ __block_literal_global.1034
+ __block_literal_global.1042
+ __block_literal_global.1045
+ __block_literal_global.1048
+ __block_literal_global.1051
+ __block_literal_global.1053
+ __block_literal_global.1056
+ __block_literal_global.13
+ __block_literal_global.189
+ __block_literal_global.209
+ __block_literal_global.219
+ __block_literal_global.264
+ __block_literal_global.283
+ __block_literal_global.298
+ __block_literal_global.303
+ __block_literal_global.306
+ __block_literal_global.310
+ __block_literal_global.314
+ __block_literal_global.318
+ __block_literal_global.322
+ __block_literal_global.326
+ __block_literal_global.334
+ __block_literal_global.338
+ __block_literal_global.349
+ __block_literal_global.373
+ __block_literal_global.375
+ __block_literal_global.377
+ __block_literal_global.379
+ __block_literal_global.391
+ __block_literal_global.396
+ __block_literal_global.397
+ __block_literal_global.400
+ __block_literal_global.402
+ __block_literal_global.414
+ __block_literal_global.418
+ __block_literal_global.419
+ __block_literal_global.423
+ __block_literal_global.426
+ __block_literal_global.512
+ __block_literal_global.522
+ __block_literal_global.531
+ __block_literal_global.538
+ __block_literal_global.548
+ __block_literal_global.63
+ __block_literal_global.945
+ __block_literal_global.953
+ __block_literal_global.978
+ __block_literal_global.985
+ __block_literal_global.997
+ _objc_msgSend$NSArray
+ _objc_msgSend$articleViewController:didDetectLiveUpdates:headline:
+ _objc_msgSend$components
+ _objc_msgSend$componentsForContainerComponentWithIdentifier:
+ _objc_msgSend$configuration
+ _objc_msgSend$configureWithDocumentController:assetLoader:
+ _objc_msgSend$countLiveBlogPostsInContext:
+ _objc_msgSend$didRefreshArticle:
+ _objc_msgSend$document
+ _objc_msgSend$effectivePollingInterval
+ _objc_msgSend$enumerateComponentsWithBlock:
+ _objc_msgSend$hasInitializedPostCount
+ _objc_msgSend$headlineDidScroll:position:timeSpent:
+ _objc_msgSend$headlineWillDisappear:position:timeSpent:
+ _objc_msgSend$initWithArray:
+ _objc_msgSend$initWithArticleDataProvider:configurationManager:
+ _objc_msgSend$initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:liveCoverageManager:
+ _objc_msgSend$initWithDocumentController:flintResourceManager:
+ _objc_msgSend$initWithNetworkReachability:resourceURLTranslator:headline:
+ _objc_msgSend$integerForKey:
+ _objc_msgSend$isArticleCurrentlyLive:
+ _objc_msgSend$isPolling
+ _objc_msgSend$lastLiveBlogPostCount
+ _objc_msgSend$latestLiveCoverageContext
+ _objc_msgSend$liveCoverageActiveWindow
+ _objc_msgSend$liveCoverageCompleted
+ _objc_msgSend$liveCoverageDelegate
+ _objc_msgSend$liveCoverageManager
+ _objc_msgSend$liveCoverageManager:didDetectNewContent:newPostCount:
+ _objc_msgSend$liveCoverageManager:didFailWithError:
+ _objc_msgSend$liveCoverageModifiedDate
+ _objc_msgSend$liveCoveragePollingInterval
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$performPollingCheck
+ _objc_msgSend$pollingTimer
+ _objc_msgSend$processNewContext:
+ _objc_msgSend$processScrollPositionForViewDisappearance
+ _objc_msgSend$reloadArticleWithLatestLiveCoverageContent
+ _objc_msgSend$removeObserver:name:object:
+ _objc_msgSend$schedulePollingTimer
+ _objc_msgSend$setDocumentController:
+ _objc_msgSend$setHasInitializedPostCount:
+ _objc_msgSend$setInitialContext:
+ _objc_msgSend$setLastLiveBlogPostCount:
+ _objc_msgSend$setLatestLiveCoverageContext:
+ _objc_msgSend$setLiveCoverageDelegate:
+ _objc_msgSend$setPollingTimer:
+ _objc_msgSend$shouldEnablePolling
+ _objc_msgSend$startPolling
+ _objc_msgSend$stopPolling
+ _objc_msgSend$stopPollingTimer
+ _objc_msgSend$timeSpentInArticle
+ _objc_msgSend$updateScrollPosition
+ _objc_retainAutoreleasedReturnValue
- -[NUANFAssetLoader context]
- -[NUANFAssetLoader initWithContext:flintResourceManager:]
- -[NUANFAssetLoader setContext:]
- -[NUANFContextLoader fallbackAssetForImageRequest:original:]
- -[NUANFContextLoader fileURLForURL:onCompletion:onError:]
- -[NUANFContextLoader imageDecodingQueue]
- -[NUANFContextLoader loadImagesForImageRequest:completionBlock:]
- -[NUANFContextLoader translateURL:]
- -[NUArticleScrollPositionManager setPosition:headline:]
- -[NUArticleViewController didRestoreScrollPosition]
- -[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:]
- -[NUArticleViewController setDidRestoreScrollPosition:]
- -[NUArticleViewController updateScrollPositionFromContext]
- GCC_except_table33
- GCC_except_table34
- GCC_except_table71
- OBJC_IVAR_$_NUANFAssetLoader._context
- OBJC_IVAR_$_NUANFContextLoader._imageDecodingQueue
- OBJC_IVAR_$_NUArticleViewController._didRestoreScrollPosition
- _OBJC_$_PROP_LIST_NUArticleViewControllerFactory.548
- __49-[NUANFArticleDataProvider reloadArticleIfNeeded]_block_invoke.47
- __61-[NUArticleViewController finalizeArticleLoadingWithContext:]_block_invoke.364
- __70-[NUANFArticleDataProvider setupAssetPrefetchRequestEventsWithEvents:]_block_invoke.51
- __OBJC_CLASS_PROTOCOLS_$_NUANFContextLoader
- ___266-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:]_block_invoke
- ___266-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:]_block_invoke_2
- ___266-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:]_block_invoke_3
- ___266-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:]_block_invoke_4
- ___266-[NUArticleViewController initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:]_block_invoke_5
- ___57-[NUANFAssetLoader initWithContext:flintResourceManager:]_block_invoke
- ___57-[NUANFContextLoader fileURLForURL:onCompletion:onError:]_block_invoke
- ___57-[NUANFContextLoader fileURLForURL:onCompletion:onError:]_block_invoke_2
- ___57-[NUANFContextLoader fileURLForURL:onCompletion:onError:]_block_invoke_3
- ___57-[NUANFContextLoader fileURLForURL:onCompletion:onError:]_block_invoke_4
- ___60-[NUANFContextLoader fallbackAssetForImageRequest:original:]_block_invoke
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke_10
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke_2
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke_3
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke_4
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke_5
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke_6
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke_7
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke_8
- ___64-[NUANFContextLoader loadImagesForImageRequest:completionBlock:]_block_invoke_9
- ___block_descriptor_56_e8_32s40bs48w_e43_v24?0"<FCAssetDataProvider>"8"NSError"16lw48l8s40l8s32l8
- __block_literal_global.1008
- __block_literal_global.1011
- __block_literal_global.1014
- __block_literal_global.1017
- __block_literal_global.1019
- __block_literal_global.1022
- __block_literal_global.186
- __block_literal_global.206
- __block_literal_global.216
- __block_literal_global.239
- __block_literal_global.251
- __block_literal_global.265
- __block_literal_global.288
- __block_literal_global.304
- __block_literal_global.307
- __block_literal_global.311
- __block_literal_global.312
- __block_literal_global.315
- __block_literal_global.316
- __block_literal_global.319
- __block_literal_global.323
- __block_literal_global.327
- __block_literal_global.331
- __block_literal_global.335
- __block_literal_global.339
- __block_literal_global.341
- __block_literal_global.353
- __block_literal_global.357
- __block_literal_global.365
- __block_literal_global.376
- __block_literal_global.380
- __block_literal_global.398
- __block_literal_global.401
- __block_literal_global.420
- __block_literal_global.424
- __block_literal_global.463
- __block_literal_global.513
- __block_literal_global.523
- __block_literal_global.532
- __block_literal_global.539
- __block_literal_global.549
- __block_literal_global.62
- __block_literal_global.911
- __block_literal_global.919
- __block_literal_global.944
- __block_literal_global.951
- __block_literal_global.960
- __block_literal_global.963
- __block_literal_global.966
- __block_literal_global.972
- __block_literal_global.975
- __block_literal_global.987
- _objc_claimAutoreleasedReturnValue
- _objc_msgSend$didRestoreScrollPosition
- _objc_msgSend$initWithArticleDataProvider:scrollViewController:appStateMonitor:keyCommandManager:loadingListeners:headerBlueprintProvider:debugSettingsProvider:videoPlayerViewControllerManager:articleScrollPositionManager:chromeControl:spotlightManager:
- _objc_msgSend$initWithContext:flintResourceManager:
- _objc_msgSend$setDidRestoreScrollPosition:
- _objc_msgSend$setPosition:headline:
- _objc_msgSend$updateScrollPositionFromContext
- _objc_retainAutoreleaseReturnValue
- _objc_retain_x9

```
