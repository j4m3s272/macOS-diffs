## SafariSharedUI

> `/System/iOSSupport/System/Library/PrivateFrameworks/SafariSharedUI.framework/Versions/A/SafariSharedUI`

```diff

-623.1.14.11.9
-  __TEXT.__text: 0xd4950
+623.2.7.11.6
+  __TEXT.__text: 0xd5600
   __TEXT.__auth_stubs: 0x2250
-  __TEXT.__objc_methlist: 0x90e4
-  __TEXT.__const: 0x689d0
-  __TEXT.__gcc_except_tab: 0x9308
+  __TEXT.__objc_methlist: 0x912c
+  __TEXT.__const: 0x68a10
+  __TEXT.__gcc_except_tab: 0x936c
   __TEXT.__oslogstring: 0x68fd
-  __TEXT.__cstring: 0xe612
+  __TEXT.__cstring: 0xe632
   __TEXT.__ustring: 0x1024
   __TEXT.__dlopen_cstrs: 0x30e
   __TEXT.__constg_swiftt: 0x304

   __TEXT.__swift5_capture: 0x38c
   __TEXT.__swift_as_entry: 0x80
   __TEXT.__swift_as_ret: 0xc0
-  __TEXT.__unwind_info: 0x5570
+  __TEXT.__unwind_info: 0x5588
   __TEXT.__eh_frame: 0x1cf0
   __TEXT.__objc_classname: 0x196a
-  __TEXT.__objc_methname: 0x20335
-  __TEXT.__objc_methtype: 0x4ab3
-  __TEXT.__objc_stubs: 0x129c0
-  __DATA_CONST.__got: 0xfb0
+  __TEXT.__objc_methname: 0x205af
+  __TEXT.__objc_methtype: 0x4b2d
+  __TEXT.__objc_stubs: 0x12ae0
+  __DATA_CONST.__got: 0xfb8
   __DATA_CONST.__const: 0x5728
   __DATA_CONST.__objc_classlist: 0x550
   __DATA_CONST.__objc_catlist: 0x108
   __DATA_CONST.__objc_protolist: 0x1e0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x63d0
+  __DATA_CONST.__objc_selrefs: 0x6418
   __DATA_CONST.__objc_protorefs: 0x40
   __DATA_CONST.__objc_superrefs: 0x390
   __DATA_CONST.__objc_arraydata: 0x1978
   __AUTH_CONST.__auth_got: 0x1140
   __AUTH_CONST.__auth_ptr: 0x2d0
   __AUTH_CONST.__const: 0x1a20
-  __AUTH_CONST.__cfstring: 0xcf20
+  __AUTH_CONST.__cfstring: 0xcf40
   __AUTH_CONST.__objc_const: 0x10ff8
   __AUTH_CONST.__objc_intobj: 0x570
   __AUTH_CONST.__objc_doubleobj: 0x50

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 39F9F6FF-7560-3571-86FC-B08E0E9E7B7A
-  Functions: 4863
-  Symbols:   11835
+  UUID: 0757CE26-E383-3B01-A442-458573E91CAA
+  Functions: 4870
+  Symbols:   11853
   CStrings:  0
 
Symbols:
+ +[WBSFaviconProviderUtilities maximumAvailableSizeFromFaviconInfo:]
+ +[WBSLPLinkMetadataFetchOperation reportFetchCompletionWithMetadata:error:didUseOffScreenWebView:]
+ +[WBSTouchIconFetchOperation reportFetchCompletionOfType:forIconURL:iconSize:didSucceed:didUseOffScreenWebView:response:error:]
+ +[WBSTouchIconFetchOperation reportFetchCompletionOfType:forIconURLs:responses:errors:lastFetchedURL:lastFetchedIcon:didUseOffScreenWebView:]
+ +[WBSTouchIconFetchOperationResult resultForFetchFailureWithHost:response:higherPriorityIconDownloadFailedDueToNetworkError:error:]
+ +[WBSTouchIconFetchOperationResult resultWithFavicon:iconData:iconURL:host:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:error:faviconInfoFromWebView:]
+ +[WBSTouchIconFetchOperationResult resultWithTouchIcon:host:isFavicon:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:error:]
+ -[WBSImageFetchingURLSessionTaskManager _downloadFirstValidImageWithURLs:inURLSession:urlsToResponsesDictionary:failedURLDownloadsToErrorsDictionary:options:completionHandler:]
+ -[WBSTouchIconFetchOperation _reportFetchFailureWithError:]
+ _OBJC_CLASS_$_NSHTTPURLResponse
+ __102-[WBSTouchIconCache _setUpAndReturnPreparedResponseForRequest:withImage:imageState:didReceiveNewData:]_block_invoke.35
+ __116-[WBSTouchIconFetchOperation didFetchTouchIconURLs:fallbackTouchIconURLs:andFaviconURLs:fallbackFaviconURLs:forURL:]_block_invoke.84
+ __55-[WBSTouchIconCache _responseForRequest:withTouchIcon:]_block_invoke.52
+ __59-[WBSTouchIconCache responseForRequest:willProvideUpdates:]_block_invoke.32
+ __59-[WBSTouchIconCache responseForRequest:willProvideUpdates:]_block_invoke.33
+ __59-[WBSTouchIconFetchOperation _downloadPendingTouchIconURLs]_block_invoke.75
+ __78-[WBSFaviconProvider _linkPageURL:toIconWithInfo:isPrivate:completionHandler:]_block_invoke.48
+ __78-[WBSTouchIconFetchOperation _downloadFirstValidImageWithURLs:failureHandler:]_block_invoke.70
+ __78-[WBSTouchIconFetchOperation _downloadFirstValidImageWithURLs:failureHandler:]_block_invoke_2.72
+ __OBJC_$_CLASS_METHODS_WBSTouchIconFetchOperation
+ ___176-[WBSImageFetchingURLSessionTaskManager _downloadFirstValidImageWithURLs:inURLSession:urlsToResponsesDictionary:failedURLDownloadsToErrorsDictionary:options:completionHandler:]_block_invoke
+ ___176-[WBSImageFetchingURLSessionTaskManager _downloadFirstValidImageWithURLs:inURLSession:urlsToResponsesDictionary:failedURLDownloadsToErrorsDictionary:options:completionHandler:]_block_invoke_2
+ ___176-[WBSImageFetchingURLSessionTaskManager _downloadFirstValidImageWithURLs:inURLSession:urlsToResponsesDictionary:failedURLDownloadsToErrorsDictionary:options:completionHandler:]_block_invoke_3
+ ___176-[WBSImageFetchingURLSessionTaskManager _downloadFirstValidImageWithURLs:inURLSession:urlsToResponsesDictionary:failedURLDownloadsToErrorsDictionary:options:completionHandler:]_block_invoke_4
+ ___68-[WBSLeadImageCache prepareResponseForRequest:allowDelayedResponse:]_block_invoke_5
+ ___block_descriptor_104_ea8_32s40s48s56s64s72bs80w_e46_v32?0"NSData"8"NSURLResponse"16"NSError"24lw80l8s32l8s40l8s48l8s72l8s56l8s64l8
+ ___block_descriptor_112_ea8_32s40s48s56s64s72s80bs88w_e29_v24?0"UIImage"8"NSError"16lw88l8s32l8s40l8s80l8s48l8s56l8s64l8s72l8
+ ___block_descriptor_40_e8_32s_e38_v28?0"NSURLResponse"8"NSError"16B24ls32l8
+ ___block_descriptor_40_ea8_32bs_e72_v48?0"UIImage"8"NSData"16"NSURL"24"NSDictionary"32"NSDictionary"40ls32l8
+ ___block_descriptor_56_e8_32s40s48bs_e72_v48?0"UIImage"8"NSData"16"NSURL"24"NSDictionary"32"NSDictionary"40ls32l8s40l8s48l8
+ ___block_descriptor_56_ea8_32s40s48bs_e31_v28?0"NSData"8B16"NSError"20ls48l8s32l8s40l8
+ ___block_descriptor_56_ea8_32s40s48w_e72_v48?0"UIImage"8"NSData"16"NSURL"24"NSDictionary"32"NSDictionary"40lw48l8s32l8s40l8
+ ___block_descriptor_64_e8_32s40s48bs56r_e8_v12?0B8ls32l8r56l8s40l8s48l8
+ ___block_descriptor_64_ea8_32s40r48r56r_e38_v32?0"UIImage"8"NSData"16"NSURL"24lr40l8r48l8r56l8s32l8
+ ___block_descriptor_72_e8_32s40s48s56s64w_e20_v24?0"UIImage"8q16lw64l8s32l8s40l8s48l8s56l8
+ ___block_descriptor_80_ea8_32s40s48bs56r64r72r_e5_v8?0ls48l8r56l8r64l8r72l8s32l8s40l8
+ ___block_descriptor_88_e8_32s40s48s56s64s72s80r_e47_v24?0"WBSFaviconInfoFromWebView"8"NSError"16ls32l8s40l8s48l8s56l8s64l8r80l8s72l8
+ ___block_descriptor_88_e8_32s40s48s56s64s72s80w_e5_v8?0ls32l8s40l8s48l8s56l8s64l8s72l8w80l8
+ ___block_descriptor_88_ea8_32s40s48s56s64s72s80s_e5_v8?0ls32l8s40l8s48l8s56l8s64l8s72l8s80l8
+ ___block_descriptor_97_ea8_32s40s48s56bs64bs72w_e47_v24?0"WBSFaviconInfoFromWebView"8"NSError"16ls56l8w72l8s32l8s40l8s48l8s64l8
+ __block_literal_global.33
+ __block_literal_global.45
+ __block_literal_global.50
+ __block_literal_global.54
+ _objc_msgSend$_downloadFirstValidImageWithURLs:inURLSession:urlsToResponsesDictionary:failedURLDownloadsToErrorsDictionary:options:completionHandler:
+ _objc_msgSend$_reportFetchFailureWithError:
+ _objc_msgSend$didCompleteSiteIconFetchOfType:iconURL:iconSize:didSucceed:didUseOffScreenWebView:numberOfDownloadAttempts:
+ _objc_msgSend$didFailSiteIconDownloadForFetchType:iconURL:iconSize:didUseOffScreenWebView:response:error:
+ _objc_msgSend$iconMetadata
+ _objc_msgSend$imageMetadata
+ _objc_msgSend$maximumAvailableSizeFromFaviconInfo:
+ _objc_msgSend$reportFetchCompletionOfType:forIconURL:iconSize:didSucceed:didUseOffScreenWebView:response:error:
+ _objc_msgSend$reportFetchCompletionOfType:forIconURLs:responses:errors:lastFetchedURL:lastFetchedIcon:didUseOffScreenWebView:
+ _objc_msgSend$reportFetchCompletionWithMetadata:error:didUseOffScreenWebView:
+ _objc_msgSend$resultForFetchFailureWithHost:response:higherPriorityIconDownloadFailedDueToNetworkError:error:
+ _objc_msgSend$resultWithFavicon:iconData:iconURL:host:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:error:faviconInfoFromWebView:
+ _objc_msgSend$resultWithTouchIcon:host:isFavicon:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:error:
- +[WBSTouchIconFetchOperationResult resultForFetchFailureWithHost:pageRequestDidSucceed:response:error:]
- +[WBSTouchIconFetchOperationResult resultWithFavicon:iconData:iconURL:host:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:faviconInfoFromWebView:]
- +[WBSTouchIconFetchOperationResult resultWithTouchIcon:host:isFavicon:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:]
- -[WBSImageFetchingURLSessionTaskManager _downloadFirstValidImageWithURLs:inURLSession:failedURLDownloadsToErrorsDictionary:options:completionHandler:]
- __102-[WBSTouchIconCache _setUpAndReturnPreparedResponseForRequest:withImage:imageState:didReceiveNewData:]_block_invoke.33
- __116-[WBSTouchIconFetchOperation didFetchTouchIconURLs:fallbackTouchIconURLs:andFaviconURLs:fallbackFaviconURLs:forURL:]_block_invoke.82
- __55-[WBSTouchIconCache _responseForRequest:withTouchIcon:]_block_invoke.50
- __59-[WBSTouchIconCache responseForRequest:willProvideUpdates:]_block_invoke.30
- __59-[WBSTouchIconCache responseForRequest:willProvideUpdates:]_block_invoke.31
- __59-[WBSTouchIconFetchOperation _downloadPendingTouchIconURLs]_block_invoke.73
- __78-[WBSFaviconProvider _linkPageURL:toIconWithInfo:isPrivate:completionHandler:]_block_invoke.47
- __78-[WBSTouchIconFetchOperation _downloadFirstValidImageWithURLs:failureHandler:]_block_invoke.68
- __78-[WBSTouchIconFetchOperation _downloadFirstValidImageWithURLs:failureHandler:]_block_invoke_2.70
- ___150-[WBSImageFetchingURLSessionTaskManager _downloadFirstValidImageWithURLs:inURLSession:failedURLDownloadsToErrorsDictionary:options:completionHandler:]_block_invoke
- ___150-[WBSImageFetchingURLSessionTaskManager _downloadFirstValidImageWithURLs:inURLSession:failedURLDownloadsToErrorsDictionary:options:completionHandler:]_block_invoke_2
- ___150-[WBSImageFetchingURLSessionTaskManager _downloadFirstValidImageWithURLs:inURLSession:failedURLDownloadsToErrorsDictionary:options:completionHandler:]_block_invoke_3
- ___block_descriptor_112_ea8_32s40s48s56s64s72s80s88bs_e17_v16?0"UIImage"8ls88l8s32l8s40l8s48l8s56l8s64l8s72l8s80l8
- ___block_descriptor_40_e8_32s_e23_v16?0"NSURLResponse"8ls32l8
- ___block_descriptor_40_ea8_32bs_e73_v48?0"UIImage"8"NSData"16"NSURL"24"NSURLResponse"32"NSDictionary"40ls32l8
- ___block_descriptor_48_e8_32s40bs_e73_v48?0"UIImage"8"NSData"16"NSURL"24"NSURLResponse"32"NSDictionary"40ls32l8s40l8
- ___block_descriptor_48_ea8_32s40w_e73_v48?0"UIImage"8"NSData"16"NSURL"24"NSURLResponse"32"NSDictionary"40lw40l8s32l8
- ___block_descriptor_56_e8_32s40bs48r_e8_v12?0B8ls32l8s40l8r48l8
- ___block_descriptor_56_ea8_32s40s48bs_e19_v20?0"NSData"8B16ls48l8s32l8s40l8
- ___block_descriptor_72_ea8_32s40r48r56r64r_e56_v40?0"UIImage"8"NSData"16"NSURL"24"NSURLResponse"32lr40l8r48l8r56l8r64l8s32l8
- ___block_descriptor_72_ea8_32s40s48s56s64bs_e5_v8?0ls64l8s32l8s40l8s48l8s56l8
- ___block_descriptor_72_ea8_32s40s48s56s64s_e5_v8?0ls32l8s40l8s48l8s56l8s64l8
- ___block_descriptor_80_e8_32s40s48s56s64s72r_e35_v16?0"WBSFaviconInfoFromWebView"8ls32l8s40l8s48l8s56l8s64l8r72l8
- ___block_descriptor_80_e8_32s40s48s56s64s72w_e20_v24?0"UIImage"8q16ls32l8s40l8s48l8s56l8s64l8w72l8
- ___block_descriptor_80_ea8_32s40bs48r56r64r72r_e5_v8?0ls40l8r48l8r56l8r64l8r72l8s32l8
- ___block_descriptor_96_ea8_32s40s48s56s64s72bs_e46_v32?0"NSData"8"NSURLResponse"16"NSError"24ls32l8s40l8s48l8s72l8s56l8s64l8
- ___block_descriptor_97_ea8_32s40s48s56bs64bs72w_e35_v16?0"WBSFaviconInfoFromWebView"8ls56l8w72l8s32l8s40l8s48l8s64l8
- __block_literal_global.44
- __block_literal_global.48
- __block_literal_global.52
- _objc_msgSend$_downloadFirstValidImageWithURLs:inURLSession:failedURLDownloadsToErrorsDictionary:options:completionHandler:
- _objc_msgSend$resultForFetchFailureWithHost:pageRequestDidSucceed:response:error:
- _objc_msgSend$resultWithFavicon:iconData:iconURL:host:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:faviconInfoFromWebView:
- _objc_msgSend$resultWithTouchIcon:host:isFavicon:pageRequestDidSucceed:response:higherPriorityIconDownloadFailedDueToNetworkError:

```
