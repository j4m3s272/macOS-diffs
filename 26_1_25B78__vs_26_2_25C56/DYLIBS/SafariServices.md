## SafariServices

> `/System/iOSSupport/System/Library/Frameworks/SafariServices.framework/Versions/A/SafariServices`

```diff

-622.2.11.11.9
-  __TEXT.__text: 0x1a3ac
-  __TEXT.__auth_stubs: 0xb30
-  __TEXT.__objc_methlist: 0x2d7c
-  __TEXT.__gcc_except_tab: 0xd94
-  __TEXT.__const: 0x15b4
-  __TEXT.__cstring: 0xf5e
-  __TEXT.__oslogstring: 0x710
+623.1.14.11.9
+  __TEXT.__text: 0x1b77c
+  __TEXT.__auth_stubs: 0xe10
+  __TEXT.__objc_methlist: 0x2c44
+  __TEXT.__gcc_except_tab: 0xdd4
+  __TEXT.__const: 0x15d4
+  __TEXT.__cstring: 0x103e
+  __TEXT.__oslogstring: 0x817
   __TEXT.__dlopen_cstrs: 0x43
-  __TEXT.__constg_swiftt: 0x84
-  __TEXT.__swift5_typeref: 0x72
+  __TEXT.__swift5_typeref: 0x174
+  __TEXT.__swift5_capture: 0xdc
+  __TEXT.__swift_as_entry: 0x28
+  __TEXT.__swift_as_ret: 0x1c
   __TEXT.__swift5_fieldmd: 0x20
-  __TEXT.__swift5_capture: 0x8c
-  __TEXT.__swift5_types: 0x8
-  __TEXT.__swift_as_entry: 0x1c
-  __TEXT.__swift_as_ret: 0x10
-  __TEXT.__unwind_info: 0xc68
-  __TEXT.__eh_frame: 0x278
-  __TEXT.__objc_classname: 0x701
-  __TEXT.__objc_methname: 0x9da6
-  __TEXT.__objc_methtype: 0x3730
-  __TEXT.__objc_stubs: 0x5480
-  __DATA_CONST.__got: 0x568
-  __DATA_CONST.__const: 0x780
-  __DATA_CONST.__objc_classlist: 0x128
+  __TEXT.__constg_swiftt: 0x50
+  __TEXT.__swift5_types: 0x4
+  __TEXT.__unwind_info: 0xd08
+  __TEXT.__eh_frame: 0x490
+  __TEXT.__objc_classname: 0x62f
+  __TEXT.__objc_methname: 0x9cc7
+  __TEXT.__objc_methtype: 0x368d
+  __TEXT.__objc_stubs: 0x5300
+  __DATA_CONST.__got: 0x5b0
+  __DATA_CONST.__const: 0x788
+  __DATA_CONST.__objc_classlist: 0x120
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x100
+  __DATA_CONST.__objc_protolist: 0xd0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2180
-  __DATA_CONST.__objc_protorefs: 0x68
-  __DATA_CONST.__objc_superrefs: 0xf0
+  __DATA_CONST.__objc_selrefs: 0x2148
+  __DATA_CONST.__objc_protorefs: 0x50
+  __DATA_CONST.__objc_superrefs: 0xe8
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x5b0
-  __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x590
-  __AUTH_CONST.__cfstring: 0x1060
-  __AUTH_CONST.__objc_const: 0x4260
+  __AUTH_CONST.__auth_got: 0x720
+  __AUTH_CONST.__auth_ptr: 0x28
+  __AUTH_CONST.__const: 0x5f0
+  __AUTH_CONST.__cfstring: 0x1020
+  __AUTH_CONST.__objc_const: 0x4098
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH.__objc_data: 0x800
-  __AUTH.__data: 0xf0
-  __DATA.__objc_ivar: 0x250
-  __DATA.__data: 0xba0
-  __DATA.__bss: 0x118
-  __DATA_DIRTY.__objc_data: 0x3c0
+  __AUTH.__objc_data: 0x798
+  __AUTH.__data: 0xc0
+  __DATA.__objc_ivar: 0x23c
+  __DATA.__data: 0x9e0
+  __DATA.__bss: 0xa8
+  __DATA.__common: 0x18
+  __DATA_DIRTY.__objc_data: 0x398
+  __DATA_DIRTY.__data: 0x28
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork

   - /System/iOSSupport/System/Library/Frameworks/MediaPlayer.framework/Versions/A/MediaPlayer
   - /System/iOSSupport/System/Library/Frameworks/UIKit.framework/Versions/A/UIKit
   - /System/iOSSupport/System/Library/Frameworks/WebKit.framework/Versions/A/WebKit
+  - /System/iOSSupport/System/Library/PrivateFrameworks/AppStoreComponents.framework/Versions/A/AppStoreComponents
   - /System/iOSSupport/System/Library/PrivateFrameworks/DocumentManagerCore.framework/Versions/A/DocumentManagerCore
   - /System/iOSSupport/System/Library/PrivateFrameworks/ManagedConfiguration.framework/Versions/A/ManagedConfiguration
   - /System/iOSSupport/System/Library/PrivateFrameworks/MobileSafari.framework/Versions/A/MobileSafari

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 6C334EE4-07FC-3107-A703-CC75B084C898
-  Functions: 802
-  Symbols:   2665
+  UUID: 2867A41E-13C1-38D7-A037-BF4C5033648E
+  Functions: 817
+  Symbols:   2632
   CStrings:  0
 
Symbols:
+ +[SFSafariExtensionState supportsSecureCoding]
+ +[_SFFeatureAvailability _eligibleCountryCodes:]
+ +[_SFFeatureAvailability _isEligibleForDomain:context:]
+ +[_SFFeatureAvailability browserMarket]
+ +[_SFFeatureAvailability isBrowserSelectionSheetEligible]
+ +[_SFFeatureAvailability isBrowserSetUpLaterEligible]
+ -[SFSafariExtensionState encodeWithCoder:]
+ -[SFSafariExtensionState initWithCoder:]
+ -[SFSafariExtensionState initWithEnabled:]
+ -[SFSafariExtensionState isEnabled]
+ -[SFSafariExtensionState setEnabled:]
+ -[_SFFormMetadataController formObservedChangeIndicatingFormSubmission:removedControls:inFrame:]
+ OBJC_IVAR_$_SFSafariExtensionState._enabled
+ OBJC_IVAR_$__SFFormMetadataController._preFillingAlreadyDone
+ _OBJC_CLASS_$_SFSafariExtensionManager
+ _OBJC_CLASS_$_SFSafariExtensionState
+ _OBJC_CLASS_$_WKContentWorld
+ _OBJC_METACLASS_$_SFSafariExtensionManager
+ _OBJC_METACLASS_$_SFSafariExtensionState
+ _SFSafariViewControllerUsesSoftPocketKey
+ _WBSOSLogAutoFill
+ _WBSOSLogContentBlockers
+ _WBSOSLogExtensions
+ _WBSOSLogOther
+ _WBSOSLogReader
+ _WBSOSLogReaderExtraction
+ _WBSOSLogReadingList
+ _WBSOSLogViewService
+ _ZN14SafariServices28ReaderAvailabilityController22readerScriptWorldReadyEP23WKWebProcessPlugInFrameP29WKWebProcessPlugInScriptWorld.cold.1
+ __CLASS_METHODS_SFSafariExtensionManager
+ __DATA_SFSafariExtensionManager
+ __INSTANCE_METHODS_SFSafariExtensionManager
+ __METACLASS_DATA_SFSafariExtensionManager
+ __OBJC_$_CLASS_METHODS_SFSafariExtensionState
+ __OBJC_$_CLASS_PROP_LIST_SFSafariExtensionState
+ __OBJC_$_INSTANCE_METHODS_SFSafariExtensionState
+ __OBJC_$_INSTANCE_VARIABLES_SFSafariExtensionState
+ __OBJC_$_PROP_LIST_SFSafariExtensionState
+ __OBJC_CLASS_PROTOCOLS_$_SFSafariExtensionState
+ __OBJC_CLASS_RO_$_SFSafariExtensionState
+ __OBJC_METACLASS_RO_$_SFSafariExtensionState
+ __PROTOCOL_INSTANCE_METHODS__TtP14SafariServices29SafariExtensionHelperProtocol_
+ __PROTOCOL_METHOD_TYPES__TtP14SafariServices29SafariExtensionHelperProtocol_
+ __PROTOCOL__TtP14SafariServices29SafariExtensionHelperProtocol_
+ __SFPrivateBrowsingUsesNormalBrowsingDefaultsKey
+ __ZN12SafariShared18ReaderJSController36isReaderViewInSeparateProcessEnabledEv
+ __ZN12SafariShared18ReaderJSController39setIsReaderViewInSeparateProcessEnabledEb
+ __ZN12SafariShared28ReaderAvailabilityController30determineDominantContentIframeEv
+ __ZN14SafariServices28ReaderAvailabilityController22readerScriptWorldReadyEP23WKWebProcessPlugInFrameP29WKWebProcessPlugInScriptWorld
+ ___swift_allocate_value_buffer
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_project_boxed_opaque_existential_0
+ ___swift_project_value_buffer
+ __swiftEmptyArrayStorage
+ __swiftImmortalRefCount
+ __swift_stdlib_malloc_size
+ _block_copy_helper
+ _block_descriptor
+ _block_destroy_helper
+ _flat unique 14SafariServices0A23ExtensionHelperProtocol_p
+ _malloc_size
+ _memcpy
+ _memmove
+ _objc_msgSend$_eligibleCountryCodes:
+ _objc_msgSend$_isEligibleForDomain:context:
+ _objc_msgSend$browserMarket
+ _objc_msgSend$formObservedChangeIndicatingFormSubmission:removedControls:inInjectedBundleFrame:
+ _objc_msgSend$initWithEnabled:
+ _objc_msgSend$isAutoFillDrivenByUIProcess
+ _objc_msgSend$isReaderViewInSeparateProcessEnabled
+ _objc_msgSend$name
+ _objc_msgSend$safari_readerArticleFinderContentWorldIdentifier
+ _objc_msgSend$setDominantContentIframe:
+ _objc_msgSend$setIsAutoFillDrivenByUIProcess:
+ _objc_msgSend$sharedScriptForContext:
+ _swift_allocError
+ _swift_bridgeObjectRetain
+ _swift_continuation_await
+ _swift_continuation_init
+ _swift_continuation_throwingResume
+ _swift_continuation_throwingResumeWithError
+ _swift_dynamicCast
+ _swift_errorRelease
+ _swift_errorRetain
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_once
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_willThrow
+ _symbolic $s14SafariServices0A23ExtensionHelperProtocolP
+ _symbolic SccySo22SFSafariExtensionStateC______pG s5ErrorP
+ _symbolic So22SFSafariExtensionStateCSgSo7NSErrorCSgIeyByy_Sg
+ _symbolic So24SFSafariExtensionManagerCXMo
+ _symbolic So7NSArrayCSg
+ _symbolic So8NSStringC
+ _symbolic ______p 14SafariServices0A23ExtensionHelperProtocolP
+ _symbolic ______p s5ErrorP
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
+ _xpc_array_get_count
+ _xpc_array_get_string
+ _xpc_dictionary_get_array
+ block_copy_helper.1
+ block_copy_helper.14
+ block_descriptor.16
+ block_descriptor.3
+ block_destroy_helper.15
+ block_destroy_helper.2
+ objectdestroy.4Tm
+ objectdestroy.6Tm
- -[SFCertificateWarningJSController .cxx_destruct]
- -[SFCertificateWarningJSController goBackSelected]
- -[SFCertificateWarningJSController initWithCertificateWarningController:]
- -[SFCertificateWarningJSController openClockSettings]
- -[SFCertificateWarningJSController pageLoaded]
- -[SFCertificateWarningJSController showCertificateInformation]
- -[SFCertificateWarningJSController visitInsecureWebsiteWithTemporaryBypass]
- -[SFCertificateWarningJSController visitInsecureWebsite]
- -[SFFormAutoFillFrame containsAnyFormElements]
- -[SFWebProcessPlugInCertificateWarningController .cxx_destruct]
- -[SFWebProcessPlugInCertificateWarningController _certificateWarningPageHandlerProxy]
- -[SFWebProcessPlugInCertificateWarningController _clearCertificateWarningPagePresenterInterface]
- -[SFWebProcessPlugInCertificateWarningController _setUpCertificateWarningPagePresenterInterface]
- -[SFWebProcessPlugInCertificateWarningController certificateWarningPageLoaded]
- -[SFWebProcessPlugInCertificateWarningController dealloc]
- -[SFWebProcessPlugInCertificateWarningController goBackSelected]
- -[SFWebProcessPlugInCertificateWarningController initWithPageController:]
- -[SFWebProcessPlugInCertificateWarningController injectCertificateWarningBindingsForFrame:inScriptWorld:]
- -[SFWebProcessPlugInCertificateWarningController openClockSettings]
- -[SFWebProcessPlugInCertificateWarningController prepareCertificateWarningPage:]
- -[SFWebProcessPlugInCertificateWarningController showCertificateInformation]
- -[SFWebProcessPlugInCertificateWarningController visitInsecureWebsiteWithTemporaryBypass]
- -[SFWebProcessPlugInCertificateWarningController visitInsecureWebsite]
- -[SFWebProcessPlugInCertificateWarningController warningPageContext]
- -[_SFFormMetadataController _webProcessPlugInBrowserContextControllerShouldNotifyOnFormChanges:]
- GCC_except_table16
- OBJC_IVAR_$_SFCertificateWarningJSController._certificateWarningController
- OBJC_IVAR_$_SFWebProcessPlugInCertificateWarningController._certificateWarningPageHandlerProxy
- OBJC_IVAR_$_SFWebProcessPlugInCertificateWarningController._certificateWarningPagePresenterInterface
- OBJC_IVAR_$_SFWebProcessPlugInCertificateWarningController._pageController
- OBJC_IVAR_$_SFWebProcessPlugInCertificateWarningController._warningPageContext
- OBJC_IVAR_$__SFFormMetadataController._shouldListenForFormChanges
- OBJC_IVAR_$__SFWebProcessPlugInReaderEnabledPageController._certificateWarningController
- WBS_LOG_CHANNEL_PREFIXAutoFill.cold.1
- WBS_LOG_CHANNEL_PREFIXAutoFill.log
- WBS_LOG_CHANNEL_PREFIXAutoFill.onceToken
- WBS_LOG_CHANNEL_PREFIXContentBlockers.cold.1
- WBS_LOG_CHANNEL_PREFIXContentBlockers.log
- WBS_LOG_CHANNEL_PREFIXContentBlockers.onceToken
- WBS_LOG_CHANNEL_PREFIXExtensions.cold.1
- WBS_LOG_CHANNEL_PREFIXExtensions.log
- WBS_LOG_CHANNEL_PREFIXExtensions.onceToken
- WBS_LOG_CHANNEL_PREFIXOther.cold.1
- WBS_LOG_CHANNEL_PREFIXOther.log
- WBS_LOG_CHANNEL_PREFIXOther.onceToken
- WBS_LOG_CHANNEL_PREFIXReaderExtraction.cold.1
- WBS_LOG_CHANNEL_PREFIXReaderExtraction.log
- WBS_LOG_CHANNEL_PREFIXReaderExtraction.onceToken
- WBS_LOG_CHANNEL_PREFIXReadingList.cold.1
- WBS_LOG_CHANNEL_PREFIXReadingList.log
- WBS_LOG_CHANNEL_PREFIXReadingList.onceToken
- WBS_LOG_CHANNEL_PREFIXViewService.cold.1
- WBS_LOG_CHANNEL_PREFIXViewService.log
- WBS_LOG_CHANNEL_PREFIXViewService.onceToken
- _OBJC_CLASS_$_NSDistributedNotificationCenter
- _OBJC_CLASS_$_SFCertificateWarningJSController
- _OBJC_CLASS_$_SFWebProcessPlugInCertificateWarningController
- _OBJC_METACLASS_$_SFCertificateWarningJSController
- _OBJC_METACLASS_$_SFWebProcessPlugInCertificateWarningController
- _OBJC_METACLASS_$__TtC14SafariServicesP33_9CDEB92B0A88DE10255B35415E73116246SFSafariSettingsWebBookmarksConnectionDelegate
- _PROTOCOLS__TtC14SafariServicesP33_9CDEB92B0A88DE10255B35415E73116246SFSafariSettingsWebBookmarksConnectionDelegate.5
- _WBS_LOG_CHANNEL_PREFIXAutoFill
- _WBS_LOG_CHANNEL_PREFIXContentBlockers
- _WBS_LOG_CHANNEL_PREFIXExtensions
- _WBS_LOG_CHANNEL_PREFIXOther
- _WBS_LOG_CHANNEL_PREFIXReaderExtraction
- _WBS_LOG_CHANNEL_PREFIXReadingList
- _WBS_LOG_CHANNEL_PREFIXViewService
- __DATA__TtC14SafariServicesP33_9CDEB92B0A88DE10255B35415E73116246SFSafariSettingsWebBookmarksConnectionDelegate
- __INSTANCE_METHODS__TtC14SafariServicesP33_9CDEB92B0A88DE10255B35415E73116246SFSafariSettingsWebBookmarksConnectionDelegate
- __METACLASS_DATA__TtC14SafariServicesP33_9CDEB92B0A88DE10255B35415E73116246SFSafariSettingsWebBookmarksConnectionDelegate
- __OBJC_$_INSTANCE_METHODS_SFCertificateWarningJSController
- __OBJC_$_INSTANCE_METHODS_SFWebProcessPlugInCertificateWarningController
- __OBJC_$_INSTANCE_VARIABLES_SFCertificateWarningJSController
- __OBJC_$_INSTANCE_VARIABLES_SFWebProcessPlugInCertificateWarningController
- __OBJC_$_PROP_LIST_SFWebProcessPlugInCertificateWarningController
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_SFCertificateWarningJSControllerMethods
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_WBSCertificateWarningPageHandler
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_WBSCertificateWarningPagePresenter
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_WebBookmarksXPCConnectionDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_SFCertificateWarningJSControllerMethods
- __OBJC_$_PROTOCOL_METHOD_TYPES_WBSCertificateWarningPageHandler
- __OBJC_$_PROTOCOL_METHOD_TYPES_WBSCertificateWarningPagePresenter
- __OBJC_$_PROTOCOL_METHOD_TYPES_WebBookmarksXPCConnectionDelegate
- __OBJC_$_PROTOCOL_REFS_SFCertificateWarningJSControllerMethods
- __OBJC_$_PROTOCOL_REFS_WBSCertificateWarningPageHandler
- __OBJC_$_PROTOCOL_REFS_WBSCertificateWarningPagePresenter
- __OBJC_$_PROTOCOL_REFS_WebBookmarksXPCConnectionDelegate
- __OBJC_CLASS_PROTOCOLS_$_SFCertificateWarningJSController
- __OBJC_CLASS_PROTOCOLS_$_SFWebProcessPlugInCertificateWarningController
- __OBJC_CLASS_RO_$_SFCertificateWarningJSController
- __OBJC_CLASS_RO_$_SFWebProcessPlugInCertificateWarningController
- __OBJC_LABEL_PROTOCOL_$_JSExport
- __OBJC_LABEL_PROTOCOL_$_SFCertificateWarningJSControllerMethods
- __OBJC_LABEL_PROTOCOL_$_WBSCertificateWarningPageHandler
- __OBJC_LABEL_PROTOCOL_$_WBSCertificateWarningPagePresenter
- __OBJC_LABEL_PROTOCOL_$_WebBookmarksXPCConnectionDelegate
- __OBJC_METACLASS_RO_$_SFCertificateWarningJSController
- __OBJC_METACLASS_RO_$_SFWebProcessPlugInCertificateWarningController
- __OBJC_PROTOCOL_$_JSExport
- __OBJC_PROTOCOL_$_SFCertificateWarningJSControllerMethods
- __OBJC_PROTOCOL_$_WBSCertificateWarningPageHandler
- __OBJC_PROTOCOL_$_WBSCertificateWarningPagePresenter
- __OBJC_PROTOCOL_$_WebBookmarksXPCConnectionDelegate
- __OBJC_PROTOCOL_REFERENCE_$_WBSCertificateWarningPageHandler
- __OBJC_PROTOCOL_REFERENCE_$_WBSCertificateWarningPagePresenter
- __PROTOCOLS__TtC14SafariServicesP33_9CDEB92B0A88DE10255B35415E73116246SFSafariSettingsWebBookmarksConnectionDelegate
- ___WBS_LOG_CHANNEL_PREFIXAutoFill_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXContentBlockers_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXExtensions_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXOther_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXReaderExtraction_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXReadingList_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXViewService_block_invoke
- __block_literal_global.10
- __block_literal_global.136
- __block_literal_global.31
- __block_literal_global.43
- __block_literal_global.58
- __block_literal_global.91
- __block_literal_global.94
- _objc_msgSend$_certificateWarningPageHandlerProxy
- _objc_msgSend$_clearCertificateWarningPagePresenterInterface
- _objc_msgSend$_setUpCertificateWarningPagePresenterInterface
- _objc_msgSend$canGoBack
- _objc_msgSend$certificateWarningPageLoaded
- _objc_msgSend$clockSkew
- _objc_msgSend$containsAnyFormElements
- _objc_msgSend$expiredCerticateDescription
- _objc_msgSend$failingURL
- _objc_msgSend$goBackButtonClicked
- _objc_msgSend$goBackSelected
- _objc_msgSend$initWithCertificateWarningController:
- _objc_msgSend$injectCertificateWarningBindingsForFrame:inScriptWorld:
- _objc_msgSend$numberOfDaysInvalid
- _objc_msgSend$openClockSettings
- _objc_msgSend$postNotificationName:object:userInfo:deliverImmediately:
- _objc_msgSend$safari_notificationNameForUserDefaultsKey:
- _objc_msgSend$setValue:forProperty:
- _objc_msgSend$showCertificateInformation
- _objc_msgSend$valueWithDouble:inContext:
- _objc_msgSend$visitInsecureWebsite
- _objc_msgSend$visitInsecureWebsiteWithTemporaryBypass
- _objc_msgSend$warningCategory
- _objc_msgSend$willNavigateFrame:withUnsubmittedForm:
- _os_log_create
- _symbolic So8NSObjectC
- _symbolic _____ 14SafariServices46SFSafariSettingsWebBookmarksConnectionDelegate33_9CDEB92B0A88DE10255B35415E731162LLC
- objectdestroy.22Tm

```
