## SafariServices

> `/System/iOSSupport/System/Library/Frameworks/SafariServices.framework/Versions/A/SafariServices`

```diff

-623.2.7.11.6
-  __TEXT.__text: 0x1b8ac
-  __TEXT.__auth_stubs: 0xe10
-  __TEXT.__objc_methlist: 0x2c74
-  __TEXT.__gcc_except_tab: 0xdd4
-  __TEXT.__const: 0x15e4
-  __TEXT.__cstring: 0x103e
-  __TEXT.__oslogstring: 0x817
+624.1.16.11.4
+  __TEXT.__text: 0x1b448
+  __TEXT.__auth_stubs: 0xd80
+  __TEXT.__objc_methlist: 0x2b14
+  __TEXT.__gcc_except_tab: 0xdac
+  __TEXT.__const: 0x11d0
+  __TEXT.__cstring: 0xd99
+  __TEXT.__oslogstring: 0x847
   __TEXT.__dlopen_cstrs: 0x43
-  __TEXT.__swift5_typeref: 0x174
+  __TEXT.__swift5_typeref: 0x16e
   __TEXT.__swift5_capture: 0xdc
   __TEXT.__swift_as_entry: 0x28
   __TEXT.__swift_as_ret: 0x1c
-  __TEXT.__swift5_fieldmd: 0x20
-  __TEXT.__constg_swiftt: 0x50
-  __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0xd10
+  __TEXT.__swift5_fieldmd: 0x10
+  __TEXT.__unwind_info: 0xca8
   __TEXT.__eh_frame: 0x4c0
-  __TEXT.__objc_classname: 0x62f
-  __TEXT.__objc_methname: 0x9d75
-  __TEXT.__objc_methtype: 0x368d
-  __TEXT.__objc_stubs: 0x5340
-  __DATA_CONST.__got: 0x5b8
-  __DATA_CONST.__const: 0x788
-  __DATA_CONST.__objc_classlist: 0x120
+  __TEXT.__objc_classname: 0x6b1
+  __TEXT.__objc_methname: 0x9a0b
+  __TEXT.__objc_methtype: 0x3767
+  __TEXT.__objc_stubs: 0x4ec0
+  __DATA_CONST.__got: 0x5d0
+  __DATA_CONST.__const: 0x768
+  __DATA_CONST.__objc_classlist: 0x108
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xd0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2168
+  __DATA_CONST.__objc_selrefs: 0x2028
   __DATA_CONST.__objc_protorefs: 0x50
-  __DATA_CONST.__objc_superrefs: 0xe8
+  __DATA_CONST.__objc_superrefs: 0xd8
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x720
-  __AUTH_CONST.__auth_ptr: 0x28
-  __AUTH_CONST.__const: 0x5f0
-  __AUTH_CONST.__cfstring: 0x1020
-  __AUTH_CONST.__objc_const: 0x40e8
+  __AUTH_CONST.__auth_got: 0x6d8
+  __AUTH_CONST.__auth_ptr: 0x30
+  __AUTH_CONST.__const: 0x5c8
+  __AUTH_CONST.__cfstring: 0xe40
+  __AUTH_CONST.__objc_const: 0x3f48
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH_CONST.__objc_intobj: 0x30
+  __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH.__objc_data: 0x798
-  __AUTH.__data: 0xc0
-  __DATA.__objc_ivar: 0x240
-  __DATA.__data: 0x9e0
-  __DATA.__bss: 0xa8
+  __AUTH.__objc_data: 0x748
+  __AUTH.__data: 0x28
+  __DATA.__objc_ivar: 0x23c
+  __DATA.__data: 0x9d8
+  __DATA.__bss: 0x90
   __DATA.__common: 0x18
-  __DATA_DIRTY.__objc_data: 0x398
+  __DATA_DIRTY.__objc_data: 0x348
   __DATA_DIRTY.__data: 0x28
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /System/Library/PrivateFrameworks/TelephonyUtilities.framework/Versions/A/TelephonyUtilities
   - /System/Library/PrivateFrameworks/TextInput.framework/Versions/A/TextInput
   - /System/Library/PrivateFrameworks/UIKitServices.framework/Versions/A/UIKitServices
+  - /System/Library/PrivateFrameworks/URLFormatting.framework/Versions/A/URLFormatting
   - /System/iOSSupport/System/Library/Frameworks/AuthenticationServices.framework/Versions/A/AuthenticationServices
   - /System/iOSSupport/System/Library/Frameworks/ExtensionKit.framework/Versions/A/ExtensionKit
   - /System/iOSSupport/System/Library/Frameworks/JavaScriptCore.framework/Versions/A/JavaScriptCore

   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 97D391A2-6984-3EF8-A2D0-0BD8649AD4A3
-  Functions: 820
-  Symbols:   2638
+  UUID: F4C66AC5-1F76-31C6-B754-31B0B42EC16E
+  Functions: 799
+  Symbols:   2550
   CStrings:  0
 
Symbols:
+ -[SFFormAutoFillNode setHTMLInputElementNotAutoFilled]
+ -[_SFReaderController availabilityControllerProxy]
+ -[_SFReaderController readerViewControllerProxy]
+ -[_SFReaderController renderArticleForPrintingWithCompletionHandler:]
+ -[_SFReaderController webView:decidePolicyForNavigationAction:preferences:decisionHandler:]
+ -[_SFReaderWebProcessPlugInPageController _clearReaderControllerInterface]
+ -[_SFReaderWebProcessPlugInPageController _initializeReaderJSControllerForFrame:scriptWorld:]
+ -[_SFReaderWebProcessPlugInPageController _setUpReaderActivityListenerProxy]
+ -[_SFReaderWebProcessPlugInPageController _setUpReaderControllerInterface]
+ -[_SFReaderWebProcessPlugInPageController activateFont:]
+ -[_SFReaderWebProcessPlugInPageController cachedReaderTopScrollOffset]
+ -[_SFReaderWebProcessPlugInPageController collectContentForMailWithCompletionHandler:]
+ -[_SFReaderWebProcessPlugInPageController initialArticleScrollPositionAsDictionary]
+ -[_SFReaderWebProcessPlugInPageController initialReaderConfiguration]
+ -[_SFReaderWebProcessPlugInPageController isViewingReadingListArchive]
+ -[_SFReaderWebProcessPlugInPageController readerContentDidBecomeReadyWithArticleText:]
+ -[_SFReaderWebProcessPlugInPageController setCachedReaderTopScrollOffset:]
+ -[_SFReaderWebProcessPlugInPageController setInitialArticleScrollPositionAsDictionary:]
+ -[_SFReaderWebProcessPlugInPageController setReaderInitialTopScrollOffset:configuration:isViewingArchive:]
+ GCC_except_table10
+ GCC_except_table11
+ GCC_except_table15
+ GCC_except_table16
+ GCC_except_table22
+ GCC_except_table24
+ GCC_except_table32
+ OBJC_IVAR_$__SFReaderController._availabilityControllerProxy
+ OBJC_IVAR_$__SFReaderController._readerViewControllerProxy
+ OBJC_IVAR_$__SFReaderWebProcessPlugInPageController._cachedReaderTopScrollOffset
+ OBJC_IVAR_$__SFReaderWebProcessPlugInPageController._initialArticleScrollPositionAsDictionary
+ OBJC_IVAR_$__SFReaderWebProcessPlugInPageController._initialReaderConfiguration
+ OBJC_IVAR_$__SFReaderWebProcessPlugInPageController._readerActivityListenerProxy
+ OBJC_IVAR_$__SFReaderWebProcessPlugInPageController._readerViewControllerInterface
+ OBJC_IVAR_$__SFReaderWebProcessPlugInPageController._viewingReadingListArchive
+ _NSPOSIXErrorDomain
+ _OBJC_CLASS_$_UIButtonConfiguration
+ _OBJC_CLASS_$_WBSUIArticleRenderer
+ _OUTLINED_FUNCTION_5
+ _SFUnifiedBarMinimumWidthToCollapseHighPriorityItemsKey
+ _SFUnifiedBarMinimumWidthToCollapseItemsKey
+ __66-[_SFReaderController _collectReaderContentForMailWithCompletion:]_block_invoke.cold.1
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SFWebProcessPlugInAvailabilityControllerProtocol
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SFWebProcessPlugInReaderViewControllerProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SFWebProcessPlugInAvailabilityControllerProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SFWebProcessPlugInReaderViewControllerProtocol
+ __OBJC_$_PROTOCOL_REFS_SFWebProcessPlugInAvailabilityControllerProtocol
+ __OBJC_$_PROTOCOL_REFS_SFWebProcessPlugInReaderViewControllerProtocol
+ __OBJC_CLASS_PROTOCOLS_$__SFReaderWebProcessPlugInPageController
+ __OBJC_LABEL_PROTOCOL_$_SFWebProcessPlugInAvailabilityControllerProtocol
+ __OBJC_LABEL_PROTOCOL_$_SFWebProcessPlugInReaderViewControllerProtocol
+ __OBJC_PROTOCOL_$_SFWebProcessPlugInAvailabilityControllerProtocol
+ __OBJC_PROTOCOL_$_SFWebProcessPlugInReaderViewControllerProtocol
+ __OBJC_PROTOCOL_REFERENCE_$_SFWebProcessPlugInAvailabilityControllerProtocol
+ __OBJC_PROTOCOL_REFERENCE_$_SFWebProcessPlugInReaderViewControllerProtocol
+ __ZN14SafariServices34WebProcessPlugInReaderJSControllerC1EP23WKWebProcessPlugInFrameP39_SFReaderWebProcessPlugInPageControllerP29WKWebProcessPlugInScriptWorld
+ __ZN14SafariServices34WebProcessPlugInReaderJSControllerC2EP23WKWebProcessPlugInFrameP39_SFReaderWebProcessPlugInPageControllerP29WKWebProcessPlugInScriptWorld
+ ___56-[_SFReaderWebProcessPlugInPageController activateFont:]_block_invoke
+ ___66-[_SFReaderController _collectReaderContentForMailWithCompletion:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e30_v24?0"NSString"8"NSError"16ls32l8
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_SafariServices
+ _objc_msgSend$_initializeReaderJSControllerForFrame:scriptWorld:
+ _objc_msgSend$_setOverrideReferrerForAllRequests:
+ _objc_msgSend$availabilityControllerProxy
+ _objc_msgSend$borderedProminentButtonConfiguration
+ _objc_msgSend$buttonWithConfiguration:primaryAction:
+ _objc_msgSend$collectContentForMailWithCompletionHandler:
+ _objc_msgSend$getStateOfSafariExtensionWithIdentifier:sandboxExtensionToken:reply:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initialArticleScrollPositionAsDictionary
+ _objc_msgSend$isSolariumCompactTabBarEnabled
+ _objc_msgSend$readerViewControllerProxy
+ _objc_msgSend$remoteObjectProxy
+ _objc_msgSend$renderViewFromArticleView:readerConfiguration:completionHandler:
+ _objc_msgSend$safari_errorWithDomain:code:privacyPreservingDescription:
+ _objc_msgSend$safari_originForReferrer
+ _objc_msgSend$safari_readerViewContentWorldIdentifier
+ _objc_msgSend$setInitialArticleScrollPositionAsDictionary:
+ _objc_msgSend$sharedInstance
+ _objc_release_x3
- +[SFLargeGladeButton _accentColorNames]
- +[SFLargeGladeButton _accentColorNames].cold.1
- -[SFFormAutoFillNode setHTMLInputElementAutoFilledWithAutomaticStrongPassword:]
- -[SFLargeGladeButton .cxx_destruct]
- -[SFLargeGladeButton _configureButton]
- -[SFLargeGladeButton _isActive]
- -[SFLargeGladeButton _matchedColorName]
- -[SFLargeGladeButton _resolvedImageWithColorName:pressed:focused:]
- -[SFLargeGladeButton _resolvedTitleColorForColorNamed:]
- -[SFLargeGladeButton _updateArtwork]
- -[SFLargeGladeButton initWithCoder:]
- -[SFLargeGladeButton initWithFrame:]
- -[SFLargeGladeButton layoutSubviews]
- -[SFLargeGladeButton traitCollectionDidChange:]
- -[_SFReaderController didCollectReaderContentForMail:]
- -[_SFReaderController readerControllerProxy]
- -[_SFReaderController webView:decidePolicyForNavigationAction:decisionHandler:]
- -[_SFReaderWebProcessPlugInPageController _initializeReaderJSControllerForFrame:]
- -[_SFReaderWebProcessPlugInPageController collectReaderContentFromPrintAndMailingFrame]
- -[_SFReaderWebProcessPlugInPageController reloadArticle]
- -[_SFWebProcessPlugInReaderEnabledPageController activateFont:]
- -[_SFWebProcessPlugInReaderEnabledPageController articleContentDidChange]
- -[_SFWebProcessPlugInReaderEnabledPageController cachedReaderTopScrollOffset]
- -[_SFWebProcessPlugInReaderEnabledPageController collectReaderContentForMail]
- -[_SFWebProcessPlugInReaderEnabledPageController initalArticleScrollPositionAsDictionary]
- -[_SFWebProcessPlugInReaderEnabledPageController initialReaderConfiguration]
- -[_SFWebProcessPlugInReaderEnabledPageController isViewingReadingListArchive]
- -[_SFWebProcessPlugInReaderEnabledPageController loadNewReaderArticle]
- -[_SFWebProcessPlugInReaderEnabledPageController readerContentDidBecomeReadyWithArticleText:]
- -[_SFWebProcessPlugInReaderEnabledPageController setArticleLocale:]
- -[_SFWebProcessPlugInReaderEnabledPageController setCachedReaderTopScrollOffset:]
- -[_SFWebProcessPlugInReaderEnabledPageController setConfiguration:]
- -[_SFWebProcessPlugInReaderEnabledPageController setInitalArticleScrollPositionAsDictionary:]
- -[_SFWebProcessPlugInReaderEnabledPageController setReaderInitialTopScrollOffset:configuration:isViewingArchive:]
- -[_SFWebProcessSharingLinkExtractor .cxx_destruct]
- -[_SFWebProcessSharingLinkExtractor _extractCanonicalLinkWithInjectedObject:]
- -[_SFWebProcessSharingLinkExtractor _extractDominantIFrameWithInjectedObject:]
- -[_SFWebProcessSharingLinkExtractor _extractSharingLink]
- -[_SFWebProcessSharingLinkExtractor _injectedLinkExtractorSourceString]
- -[_SFWebProcessSharingLinkExtractor _setUpRemoteInterface]
- -[_SFWebProcessSharingLinkExtractor _withInjectedLinkExtractorObjectInFrame:callback:]
- -[_SFWebProcessSharingLinkExtractor fetchSharingLinkWithCompletionHandler:]
- -[_SFWebProcessSharingLinkExtractor initWithPageController:]
- GCC_except_table14
- GCC_except_table23
- GCC_except_table30
- GCC_except_table31
- GCC_except_table33
- GCC_except_table35
- GCC_except_table38
- OBJC_IVAR_$_SFLargeGladeButton._widthConstraint
- OBJC_IVAR_$__SFReaderController._readerControllerProxy
- OBJC_IVAR_$__SFReaderController._readerMailContentCompletionHandlers
- OBJC_IVAR_$__SFWebProcessPlugInReaderEnabledPageController._initalArticleScrollPositionAsDictionary
- OBJC_IVAR_$__SFWebProcessPlugInReaderEnabledPageController._initialReaderConfiguration
- OBJC_IVAR_$__SFWebProcessPlugInReaderEnabledPageController._sharingLinkExtractor
- OBJC_IVAR_$__SFWebProcessPlugInReaderEnabledPageController._viewingReadingListArchive
- OBJC_IVAR_$__SFWebProcessSharingLinkExtractor._pageController
- OBJC_IVAR_$__SFWebProcessSharingLinkExtractor._sharingLinkExtractorInterface
- _CATransform3DMakeScale
- _OBJC_CLASS_$_SFLargeGladeButton
- _OBJC_CLASS_$__SFWebProcessSharingLinkExtractor
- _OBJC_CLASS_$__TtCs12_SwiftObject
- _OBJC_METACLASS_$_SFLargeGladeButton
- _OBJC_METACLASS_$__SFWebProcessSharingLinkExtractor
- _OBJC_METACLASS_$__TtCs12_SwiftObject
- _SFEnhancedTabOverviewEnabledDefaultsKey
- _UIFontTextStyleCaption1
- __DATA__TtC14SafariServicesP33_30C1E80CD8E496EC116EFCB36D810EF819ResourceBundleClass
- __METACLASS_DATA__TtC14SafariServicesP33_30C1E80CD8E496EC116EFCB36D810EF819ResourceBundleClass
- __OBJC_$_CLASS_METHODS_SFLargeGladeButton
- __OBJC_$_INSTANCE_METHODS_SFLargeGladeButton
- __OBJC_$_INSTANCE_METHODS__SFWebProcessSharingLinkExtractor
- __OBJC_$_INSTANCE_VARIABLES_SFLargeGladeButton
- __OBJC_$_INSTANCE_VARIABLES__SFWebProcessSharingLinkExtractor
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_SFReaderWebProcessControllerProtocol
- __OBJC_$_PROTOCOL_INSTANCE_METHODS__SFWebProcessSharingLinkExtractor
- __OBJC_$_PROTOCOL_METHOD_TYPES_SFReaderWebProcessControllerProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES__SFWebProcessSharingLinkExtractor
- __OBJC_$_PROTOCOL_REFS_SFReaderWebProcessControllerProtocol
- __OBJC_CLASS_PROTOCOLS_$__SFWebProcessSharingLinkExtractor
- __OBJC_CLASS_RO_$_SFLargeGladeButton
- __OBJC_CLASS_RO_$__SFWebProcessSharingLinkExtractor
- __OBJC_LABEL_PROTOCOL_$_SFReaderWebProcessControllerProtocol
- __OBJC_LABEL_PROTOCOL_$__SFWebProcessSharingLinkExtractor
- __OBJC_METACLASS_RO_$_SFLargeGladeButton
- __OBJC_METACLASS_RO_$__SFWebProcessSharingLinkExtractor
- __OBJC_PROTOCOL_$_SFReaderWebProcessControllerProtocol
- __OBJC_PROTOCOL_$__SFWebProcessSharingLinkExtractor
- __OBJC_PROTOCOL_REFERENCE_$_SFReaderWebProcessControllerProtocol
- __OBJC_PROTOCOL_REFERENCE_$__SFWebProcessSharingLinkExtractor
- __UIApplicationCatalystScaleFactor
- __ZN14SafariServices28ReaderAvailabilityController23articleContentDidChangeEv
- __ZN14SafariServices34WebProcessPlugInReaderJSController13isolatedWorldEv
- __ZN14SafariServices34WebProcessPlugInReaderJSControllerC1EP23WKWebProcessPlugInFrameP39_SFReaderWebProcessPlugInPageController
- __ZN14SafariServices34WebProcessPlugInReaderJSControllerC2EP23WKWebProcessPlugInFrameP39_SFReaderWebProcessPlugInPageController
- __ZNK12SafariShared18ReaderJSController13reloadArticleEv
- ___39+[SFLargeGladeButton _accentColorNames]_block_invoke
- ___56-[_SFWebProcessSharingLinkExtractor _extractSharingLink]_block_invoke
- ___56-[_SFWebProcessSharingLinkExtractor _extractSharingLink]_block_invoke_2
- ___63-[_SFWebProcessPlugInReaderEnabledPageController activateFont:]_block_invoke
- ___block_descriptor_48_e8_32s40r_e17_v16?0"JSValue"8lr40l8s32l8
- ___block_descriptor_56_e8_32s40r48r_e17_v16?0"JSValue"8lr40l8s32l8r48l8
- _accentColorNames.accentColors
- _accentColorNames.onceToken
- _injectedLinkExtractorSourceString.sourceString
- _objc_claimAutoreleasedReturnValue
- _objc_msgSend$URLWithString:
- _objc_msgSend$_accentColorNames
- _objc_msgSend$_configureButton
- _objc_msgSend$_extractCanonicalLinkWithInjectedObject:
- _objc_msgSend$_extractDominantIFrameWithInjectedObject:
- _objc_msgSend$_extractSharingLink
- _objc_msgSend$_initializeReaderJSControllerForFrame:
- _objc_msgSend$_injectedLinkExtractorSourceString
- _objc_msgSend$_isActive
- _objc_msgSend$_matchedColorName
- _objc_msgSend$_resolvedImageWithColorName:pressed:focused:
- _objc_msgSend$_resolvedTitleColorForColorNamed:
- _objc_msgSend$_setUpRemoteInterface
- _objc_msgSend$_sf_safariServicesBundle
- _objc_msgSend$_updateArtwork
- _objc_msgSend$_withInjectedLinkExtractorObjectInFrame:callback:
- _objc_msgSend$accessibilityContrast
- _objc_msgSend$activeAppearance
- _objc_msgSend$arrayByAddingObject:
- _objc_msgSend$articleContentDidChange
- _objc_msgSend$blackColor
- _objc_msgSend$collectReaderContentForMail
- _objc_msgSend$collectReaderContentFromPrintAndMailingFrame
- _objc_msgSend$colorNamed:inBundle:compatibleWithTraitCollection:
- _objc_msgSend$constraintEqualToConstant:
- _objc_msgSend$context
- _objc_msgSend$didCollectReaderContentForMail:
- _objc_msgSend$getHue:saturation:brightness:alpha:
- _objc_msgSend$imageNamed:inBundle:withConfiguration:
- _objc_msgSend$initWithFrame:
- _objc_msgSend$initalArticleScrollPositionAsDictionary
- _objc_msgSend$intrinsicContentSize
- _objc_msgSend$isObject
- _objc_msgSend$labelColor
- _objc_msgSend$layer
- _objc_msgSend$loadNewReaderArticle
- _objc_msgSend$readerController:didCollectReaderContentForMail:
- _objc_msgSend$readerController:didPrepareReaderContentForPrinting:
- _objc_msgSend$readerControllerProxy
- _objc_msgSend$reloadArticle
- _objc_msgSend$resizableImageWithCapInsets:
- _objc_msgSend$setActive:
- _objc_msgSend$setBackgroundImage:forState:
- _objc_msgSend$setBaselineAdjustment:
- _objc_msgSend$setConstant:
- _objc_msgSend$setInitalArticleScrollPositionAsDictionary:
- _objc_msgSend$setTitleColor:forState:
- _objc_msgSend$setTitleEdgeInsets:
- _objc_msgSend$setTransform:
- _objc_msgSend$stringByAppendingFormat:
- _objc_msgSend$tintColor
- _objc_msgSend$toObjectOfClass:
- _objc_msgSend$userInterfaceStyle
- _objc_msgSend$whiteColor
- _objc_retainAutoreleaseReturnValue
- _objc_retain_x5
- _objc_retain_x6
- _objc_retain_x8
- _sharingLinkExtractorSource
- _sharingLinkExtractorSourceLength
- _swift_deallocClassInstance
- _swift_deletedMethodError
- _symbolic _____ 14SafariServices19ResourceBundleClass33_30C1E80CD8E496EC116EFCB36D810EF8LLC

```
