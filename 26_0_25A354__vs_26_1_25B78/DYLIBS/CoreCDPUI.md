## CoreCDPUI

> `/System/Library/PrivateFrameworks/CoreCDPUI.framework/Versions/A/CoreCDPUI`

```diff

-413.0.0.0.0
-  __TEXT.__text: 0x8c010
-  __TEXT.__auth_stubs: 0x2170
-  __TEXT.__objc_methlist: 0x39d8
-  __TEXT.__const: 0x4d04
-  __TEXT.__cstring: 0x5dc8
-  __TEXT.__gcc_except_tab: 0x3dc
-  __TEXT.__oslogstring: 0x4d52
-  __TEXT.__dlopen_cstrs: 0x198
-  __TEXT.__constg_swiftt: 0x24b8
-  __TEXT.__swift5_typeref: 0x9bba
-  __TEXT.__swift5_builtin: 0x64
-  __TEXT.__swift5_reflstr: 0x14e2
-  __TEXT.__swift5_fieldmd: 0x14dc
-  __TEXT.__swift5_assocty: 0x5d0
-  __TEXT.__swift5_proto: 0x194
-  __TEXT.__swift5_types: 0x178
+416.125.7.0.0
+  __TEXT.__text: 0x7092c
+  __TEXT.__auth_stubs: 0x1e50
+  __TEXT.__objc_methlist: 0x3150
+  __TEXT.__const: 0x43e4
+  __TEXT.__cstring: 0x4cf8
+  __TEXT.__gcc_except_tab: 0x320
+  __TEXT.__oslogstring: 0x3e02
+  __TEXT.__dlopen_cstrs: 0x150
+  __TEXT.__constg_swiftt: 0x1a8c
+  __TEXT.__swift5_typeref: 0x77f4
+  __TEXT.__swift5_reflstr: 0xfd2
+  __TEXT.__swift5_fieldmd: 0xf8c
+  __TEXT.__swift5_builtin: 0x50
+  __TEXT.__swift5_assocty: 0x400
+  __TEXT.__swift5_proto: 0x120
+  __TEXT.__swift5_types: 0x108
   __TEXT.__swift5_protos: 0x20
-  __TEXT.__swift5_capture: 0x710
-  __TEXT.__swift_as_entry: 0x64
-  __TEXT.__swift_as_ret: 0x6c
+  __TEXT.__swift5_capture: 0x5ac
+  __TEXT.__swift_as_entry: 0x34
+  __TEXT.__swift_as_ret: 0x28
   __TEXT.__swift5_mpenum: 0x1c
-  __TEXT.__unwind_info: 0x2098
-  __TEXT.__eh_frame: 0xfb8
-  __TEXT.__objc_classname: 0x8f9
-  __TEXT.__objc_methname: 0xbe17
-  __TEXT.__objc_methtype: 0x1f45
-  __TEXT.__objc_stubs: 0x7ee0
-  __DATA_CONST.__got: 0xcd0
-  __DATA_CONST.__const: 0x230
-  __DATA_CONST.__objc_classlist: 0x240
+  __TEXT.__unwind_info: 0x1950
+  __TEXT.__eh_frame: 0x618
+  __TEXT.__objc_classname: 0x6b4
+  __TEXT.__objc_methname: 0xa6b6
+  __TEXT.__objc_methtype: 0x17ba
+  __TEXT.__objc_stubs: 0x7260
+  __DATA_CONST.__got: 0xad8
+  __DATA_CONST.__const: 0x250
+  __DATA_CONST.__objc_classlist: 0x1d8
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x120
+  __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2b70
-  __DATA_CONST.__objc_protorefs: 0x40
-  __DATA_CONST.__objc_superrefs: 0xf8
-  __AUTH_CONST.__auth_got: 0x10c8
-  __AUTH_CONST.__auth_ptr: 0xc18
-  __AUTH_CONST.__const: 0x39d0
-  __AUTH_CONST.__cfstring: 0x2260
-  __AUTH_CONST.__objc_const: 0xa620
-  __AUTH.__objc_data: 0x24d0
-  __AUTH.__data: 0x1c00
-  __DATA.__objc_ivar: 0x434
-  __DATA.__data: 0x27d0
-  __DATA.__bss: 0x3470
+  __DATA_CONST.__objc_selrefs: 0x26c0
+  __DATA_CONST.__objc_protorefs: 0x20
+  __DATA_CONST.__objc_superrefs: 0xc8
+  __AUTH_CONST.__auth_got: 0xf38
+  __AUTH_CONST.__auth_ptr: 0xaf0
+  __AUTH_CONST.__const: 0x2ec8
+  __AUTH_CONST.__cfstring: 0x1fe0
+  __AUTH_CONST.__objc_const: 0x7f70
+  __AUTH.__objc_data: 0x1cf8
+  __AUTH.__data: 0x1568
+  __DATA.__objc_ivar: 0x3c8
+  __DATA.__data: 0x1bb0
+  __DATA.__bss: 0x24d0
   __DATA.__common: 0x60
-  - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 447908A8-6611-3A15-A75C-17B469C21AC6
-  Functions: 3496
-  Symbols:   4993
+  UUID: 3D115E62-73DA-3728-B8B1-2B774A3ADCFF
+  Functions: 2846
+  Symbols:   4258
   CStrings:  0
 
Symbols:
+ -[CDPEnrollViewController _showStorageAppListView]
+ -[CDPEnrollViewController cancelPressedOnQuotaScreenWithPresentationSource:].cold.1
+ -[CDPEnrollViewController resetConfirmation]
+ -[CDPEnrollViewController resetConfirmation].cold.1
+ -[CDPEnrollViewController resetConfirmation].cold.2
+ -[CDPEnrollViewController resetConfirmation].cold.3
+ -[CDPQuotaStorageAppListRequest appList]
+ -[CDPQuotaStorageAppListRequest contentSpecifiesE2EE]
+ -[CDPQuotaStoragePresenter _makeQuotaStorageViewHandler]
+ -[CDPQuotaStoragePresenter _makeRequestHelper]
+ -[CDPQuotaStoragePresenter _sendAnalyticsEventForRPDConfirmationUI]
+ -[CDPQuotaStoragePresenter _setupQuotaStorageUIWithRequestHelper:]
+ -[CDPQuotaStoragePresenter presentQuotaStorageAppListView]
+ -[CDPQuotaStorageRequestBuilder buildQuotaRequestWithContext:]
+ GCC_except_table125
+ GCC_except_table130
+ GCC_except_table133
+ GCC_except_table136
+ GCC_except_table148
+ GCC_except_table157
+ GCC_except_table180
+ GCC_except_table215
+ GCC_except_table48
+ GCC_except_table75
+ GCC_except_table95
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke.198
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke.199.cold.1
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke.215
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke.219
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke.226
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke.237
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke.237.cold.1
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke_2.220
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke_2.227
+ __39-[CDPEnrollViewController _codeEntered]_block_invoke_3.228
+ __39-[CDPEnrollViewController handleForgot]_block_invoke.535
+ __39-[CDPEnrollViewController handleForgot]_block_invoke.542.cold.1
+ __39-[CDPEnrollViewController handleForgot]_block_invoke.542.cold.2
+ __39-[CDPEnrollViewController handleForgot]_block_invoke.542.cold.3
+ __44-[CDPEnrollViewController showWaitingScreen]_block_invoke.308
+ __44-[CDPEnrollViewController showWaitingScreen]_block_invoke.308.cold.1
+ __48-[CDPEnrollViewController showICSCWaitingScreen]_block_invoke.306
+ __48-[CDPEnrollViewController showICSCWaitingScreen]_block_invoke.306.cold.1
+ __54-[CDPEnrollViewController handleForgotAccountRecovery]_block_invoke.531
+ __55-[CDPEnrollViewController handleAlternateButtonPressed]_block_invoke.508
+ __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.414
+ __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.414.cold.1
+ __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.414.cold.2
+ __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.414.cold.3
+ __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.414.cold.4
+ __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.414.cold.5
+ __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.414.cold.6
+ __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.414.cold.7
+ __57-[CDPEnrollViewController _trySettingPasswordAndResetCDP]_block_invoke.572
+ __77-[CDPEnrollViewController _createDeviceSelectionHostingControllerForDevices:]_block_invoke.301
+ __81-[CDPStateBaseUIController cdpContext:showError:withDefaultIndex:withCompletion:]_block_invoke.97
+ __88-[CDPStateBaseUIController _promptForLocalAuthenticationWithMessage:context:completion:]_block_invoke.63
+ __88-[CDPStateBaseUIController _promptForLocalAuthenticationWithMessage:context:completion:]_block_invoke.63.cold.1
+ ___66-[CDPQuotaStoragePresenter _setupQuotaStorageUIWithRequestHelper:]_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.631
+ __block_literal_global.82
+ _objc_msgSend$_makeQuotaStorageViewHandler
+ _objc_msgSend$_makeRequestHelper
+ _objc_msgSend$_sendAnalyticsEventForRPDConfirmationUI
+ _objc_msgSend$_setupQuotaStorageUIWithRequestHelper:
+ _objc_msgSend$_showStorageAppListView
+ _objc_msgSend$buildQuotaRequestWithContext:
+ _objc_msgSend$presentQuotaStorageAppListView
+ _objc_msgSend$resetConfirmation
+ _symbolic _____ySay_____G_____y______AB_____y_____Sg_____y_____A2DGGQo_G 7SwiftUI15NavigationStackV 9CoreCDPUI11EscapeOfferO AA4ViewPAAE21navigationDestination3for11destinationQrqd__m_qd_0_qd__ctSHRd__AaGRd_0_r0_lFQO AA05EmptyI0V AA19_ConditionalContentV AD012RemoteSecretI0V AA0p11UnavailableI0V AA4TextV
+ _symbolic _____y________________y_____Sg_____y_____A2AGGQo_ 7SwiftUI4ViewPAAE21navigationDestination3for11destinationQrqd__m_qd_0_qd__ctSHRd__AaBRd_0_r0_lFQO AA05EmptyC0V 9CoreCDPUI11EscapeOfferO AA19_ConditionalContentV AI012RemoteSecretC0V AA0n11UnavailableC0V AA4TextV
+ get_witness_table 7SwiftUI15NavigationStackVySay9CoreCDPUI11EscapeOfferOGAA4ViewPAAE21navigationDestination3for11destinationQrqd__m_qd_0_qd__ctSHRd__AaHRd_0_r0_lFQOyAA05EmptyI0V_AfA19_ConditionalContentVyAD012RemoteSecretI0VSgAA0p11UnavailableI0VyAA4TextVA2NGGQo_GAaHHPyHC.7
+ objectdestroy.7Tm
- +[CDPUIEDPRecoveryTokenFlowEventReporter sendDontHaveKeyAlertPresentedEventIncludingRPD:context:]
- +[CDPUIEDPRecoveryTokenFlowEventReporter sendIntroViewAppearedEventWithContext:showCancel:]
- +[CDPUIEDPRecoveryTokenFlowEventReporter sendIntroViewEscapeOfferSelectedEventForOffer:context:]
- +[CDPUIEDPRecoveryTokenFlowEventReporter sendTokenEntryEscapeOfferSelectedEventForOffer:context:]
- +[CDPUIEDPRecoveryTokenFlowEventReporter sendTokenEntryViewAppearedEventWithContext:]
- -[CDPEnrollViewController _handleCustodianChoiceFromReturnCode:shouldReset:].cold.5
- -[CDPEnrollViewController _showInitialOptionScreen].cold.6
- -[CDPEnrollViewController _showStorageAppListViewWithExtraChecks:]
- -[CDPEnrollViewController beginEDPRecoveryTokenFlowAfterFailedCDPRecovery:showCancel:]
- -[CDPEnrollViewController cdpRecoverySuccessFromEDPContinuationHandler]
- -[CDPEnrollViewController edpRecoveryTokenCoordinator]
- -[CDPEnrollViewController handleForgot].cold.8
- -[CDPEnrollViewController offeringToUseEDPRecoveryToken]
- -[CDPEnrollViewController recoveryTokenFlowCoordinator:didRequestUpdatedView:]
- -[CDPEnrollViewController recoveryTokenFlowCoordinatorDidSelectAccessDataLater:]
- -[CDPEnrollViewController recoveryTokenFlowCoordinatorDidSelectBack:]
- -[CDPEnrollViewController recoveryTokenFlowCoordinatorDidSelectCancel:]
- -[CDPEnrollViewController recoveryTokenFlowCoordinatorDidSelectResetProtectedData:]
- -[CDPEnrollViewController recoveryTokenFlowCoordinatorDidSuccessfullyFinish:]
- -[CDPEnrollViewController recoveryTokenFlowCoordinatorDidSuccessfullyFinish:].cold.1
- -[CDPEnrollViewController recoveryTokenFlowCoordinatorDidSuccessfullyFinish:].cold.2
- -[CDPEnrollViewController resetConfirmationWithExtraChecks:]
- -[CDPEnrollViewController resetConfirmationWithExtraChecks:].cold.1
- -[CDPEnrollViewController resetConfirmationWithExtraChecks:].cold.2
- -[CDPEnrollViewController resetConfirmationWithExtraChecks:].cold.3
- -[CDPEnrollViewController setCdpRecoverySuccessFromEDPContinuationHandler:]
- -[CDPEnrollViewController setEdpRecoveryTokenCoordinator:]
- -[CDPEnrollViewController setOfferingToUseEDPRecoveryToken:]
- -[CDPQuotaStoragePresenter _makeQuotaStorageViewHandlerWithPresentationSource:]
- -[CDPQuotaStoragePresenter _makeRequestHelperWithExtraChecks:]
- -[CDPQuotaStoragePresenter presentQuotaStorageAppListViewWithExtraChecks:]
- -[CDPQuotaStorageRequestBuilder _buildQuotaStorageRequestConfiguratorWithAppList:quotaContentSpecifiesE2EE:]
- -[CDPQuotaStorageRequestBuilder buildQuotaRequestWithExtraChecks:andContext:]
- -[CDPQuotaStorageRequestBuilder buildQuotaRequestWithExtraChecks:andContext:].cold.1
- -[CDPQuotaStorageRequestBuilder buildQuotaRequestWithExtraChecks:andContext:].cold.2
- -[CDPQuotaStorageRequestBuilder buildQuotaRequestWithExtraChecks:andContext:].cold.3
- -[CDPQuotaStorageRequestBuilder buildQuotaRequestWithExtraChecks:andContext:].cold.4
- -[CDPQuotaStorageRequestBuilder buildQuotaRequestWithExtraChecks:andContext:].cold.5
- -[CDPStateBaseUIController cdpContext:promptForEDPRecoveryTokenWithValidator:successfulCDPRecoveryContinuationHandler:]
- -[CDPUIEDPRecoveryTokenEntryField initWithPlaceholder:]
- -[CDPUIEDPRecoveryTokenEntryViewModel .cxx_destruct]
- -[CDPUIEDPRecoveryTokenEntryViewModel canEnterText:]
- -[CDPUIEDPRecoveryTokenEntryViewModel canEnterTextWithoutModification:]
- -[CDPUIEDPRecoveryTokenEntryViewModel entryField]
- -[CDPUIEDPRecoveryTokenEntryViewModel formattedFinalText:]
- -[CDPUIEDPRecoveryTokenEntryViewModel init]
- -[CDPUIEDPRecoveryTokenEntryViewModel titleText]
- -[CDPUIEDPRecoveryTokenEntryViewModel tokenCanBeValidated]
- -[CDPUIEDPRecoveryTokenFlowCoordinator .cxx_destruct]
- -[CDPUIEDPRecoveryTokenFlowCoordinator _accessDataLaterSelectedFromSender:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator _canOfferRPD]
- -[CDPUIEDPRecoveryTokenFlowCoordinator _canOfferRPD].cold.1
- -[CDPUIEDPRecoveryTokenFlowCoordinator _fullDataAccessRestored]
- -[CDPUIEDPRecoveryTokenFlowCoordinator _presentDontHaveKeyAlertOnViewController:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator _presentRecoveryFailedAlertOnViewController:title:message:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator _rpdSelectedFromSender:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator _showSuccessScreen]
- -[CDPUIEDPRecoveryTokenFlowCoordinator cdpContext]
- -[CDPUIEDPRecoveryTokenFlowCoordinator delegate]
- -[CDPUIEDPRecoveryTokenFlowCoordinator enteredAfterFailedCDPRecovery]
- -[CDPUIEDPRecoveryTokenFlowCoordinator firstViewController]
- -[CDPUIEDPRecoveryTokenFlowCoordinator initWithValidator:rpdLedger:cdpContext:showCancel:delegate:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenEntryViewController:didRequestValidationForToken:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenEntryViewControllerDidAppear:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenEntryViewControllerDidSelectBack:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenEntryViewControllerDidTapForgotToken:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenIntroViewDidAppear]
- -[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenIntroViewDidAppear].cold.1
- -[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenIntroViewDidSelectContinue]
- -[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenIntroViewDidSelectDontHaveKey]
- -[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenIntroViewDidSelectSecondaryButton]
- -[CDPUIEDPRecoveryTokenFlowCoordinator rpdLedger]
- -[CDPUIEDPRecoveryTokenFlowCoordinator setEnteredAfterFailedCDPRecovery:]
- -[CDPUIEDPRecoveryTokenFlowCoordinator validator]
- -[CDPUIEDPRecoveryTokenFormatter .cxx_destruct]
- -[CDPUIEDPRecoveryTokenFormatter getObjectValue:forString:errorDescription:]
- -[CDPUIEDPRecoveryTokenFormatter initWithViewModel:]
- -[CDPUIEDPRecoveryTokenFormatter isPartialStringValid:newEditingString:errorDescription:]
- -[CDPUIEDPRecoveryTokenFormatter stringForObjectValue:]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController .cxx_destruct]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController _formatEnteredText]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController _formatEnteredText].cold.1
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController _makeTitleLabel]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController beginWaitingForValidation]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController bottomButtonTrayDidSelectPrimaryButton:]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController bottomButtonTrayDidSelectSecondaryButton:]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController bottomButtonTrayDidSelectTertiaryLinkButton:]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController controlTextDidChange:]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController controlTextDidEndEditing:]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController controlTextDidEndEditing:].cold.1
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController dealloc]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController delegate]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController endWaitingForValidation]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController initWithViewModel:delegate:]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController loadView]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController mouseDown:]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController mouseDown:].cold.1
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController setDelegate:]
- -[CDPUIEDPRecoveryTokenMacOSEntryViewController viewDidAppear]
- -[CDPUIStatusChangeController(Presentation) authenticate:completionHandler:]
- -[CDPUIWalrusStatusChangeModel uiProvider]
- -[EDPTokenSpyglassFlowCoordinator .cxx_destruct]
- -[EDPTokenSpyglassFlowCoordinator contentSize]
- -[EDPTokenSpyglassFlowCoordinator delegate]
- -[EDPTokenSpyglassFlowCoordinator endWebView:]
- -[EDPTokenSpyglassFlowCoordinator endWebView:].cold.1
- -[EDPTokenSpyglassFlowCoordinator iCloudWebView]
- -[EDPTokenSpyglassFlowCoordinator initWithWindow:request:delegate:]
- -[EDPTokenSpyglassFlowCoordinator initWithWindow:request:delegate:].cold.1
- -[EDPTokenSpyglassFlowCoordinator loadFailed:]
- -[EDPTokenSpyglassFlowCoordinator loadFailed:].cold.1
- -[EDPTokenSpyglassFlowCoordinator mbWebkitViewControllerModifyURLRequest:]
- -[EDPTokenSpyglassFlowCoordinator mbWebkitViewControllerModifyURLRequest:].cold.1
- -[EDPTokenSpyglassFlowCoordinator parentWindow]
- -[EDPTokenSpyglassFlowCoordinator request]
- -[EDPTokenSpyglassFlowCoordinator setDelegate:]
- -[EDPTokenSpyglassFlowCoordinator setICloudWebView:]
- -[EDPTokenSpyglassFlowCoordinator setParentWindow:]
- -[EDPTokenSpyglassFlowCoordinator setRequest:]
- -[EDPTokenSpyglassFlowCoordinator skipAndContinueSignIn]
- -[EDPTokenSpyglassFlowCoordinator skipAndContinueSignIn].cold.1
- -[EDPTokenSpyglassFlowCoordinator webViewContainer]
- -[EDPTokenSpyglassFlowCoordinator webViewDidFinishLoading:]
- -[EDPTokenSpyglassFlowCoordinator webViewDidFinishLoading:].cold.1
- -[EDPTokenSpyglassFlowCoordinator webView]
- GCC_except_table126
- GCC_except_table131
- GCC_except_table134
- GCC_except_table137
- GCC_except_table149
- GCC_except_table15
- GCC_except_table158
- GCC_except_table181
- GCC_except_table21
- GCC_except_table216
- GCC_except_table76
- GCC_except_table96
- OBJC_IVAR_$_CDPEnrollViewController._cdpRecoverySuccessFromEDPContinuationHandler
- OBJC_IVAR_$_CDPEnrollViewController._edpRecoveryTokenCoordinator
- OBJC_IVAR_$_CDPEnrollViewController._offeringToUseEDPRecoveryToken
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenEntryViewModel._allAllowedCharacters
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenEntryViewModel._charactersAllowedWithoutModification
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenEntryViewModel._delimiters
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenEntryViewModel._entryField
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenEntryViewModel._titleText
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFlowCoordinator._cdpContext
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFlowCoordinator._delegate
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFlowCoordinator._enteredAfterFailedCDPRecovery
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFlowCoordinator._firstViewController
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFlowCoordinator._isHSA2Enabled
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFlowCoordinator._macOSPresentationBag
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFlowCoordinator._rpdLedger
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFlowCoordinator._showCancel
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFlowCoordinator._validator
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenFormatter._entryViewModel
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenMacOSEntryViewController._buttonTray
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenMacOSEntryViewController._delegate
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenMacOSEntryViewController._formatter
- OBJC_IVAR_$_CDPUIEDPRecoveryTokenMacOSEntryViewController._viewModel
- OBJC_IVAR_$_CDPUIWalrusStatusChangeModel._uiProvider
- OBJC_IVAR_$_EDPTokenSpyglassFlowCoordinator._delegate
- OBJC_IVAR_$_EDPTokenSpyglassFlowCoordinator._iCloudWebView
- OBJC_IVAR_$_EDPTokenSpyglassFlowCoordinator._parentWindow
- OBJC_IVAR_$_EDPTokenSpyglassFlowCoordinator._request
- _AKAppleIDAuthenticationErrorDomain
- _AKURLBagKeySendRecoveryTokenEmail
- _CDPUIEDPRecoveryTokenHeroImageSymbolName
- _CDPUIEDPRecoveryTokenLearnMoreButtonIdentifier
- _CDPUIEDPRecoveryTokenLearnMoreURLString
- _CDPUIEDPRecoveryTokenRequiredWordCount
- _NSFontTextStyleLargeTitle
- _NSViewNoIntrinsicMetric
- _OBJC_CLASS_$_ACAccount
- _OBJC_CLASS_$_ACAccountStore
- _OBJC_CLASS_$_AKGlobalConfig
- _OBJC_CLASS_$_CDPEDPConfigProvider
- _OBJC_CLASS_$_CDPUIEDPRecoveryTokenEntryField
- _OBJC_CLASS_$_CDPUIEDPRecoveryTokenEntryViewModel
- _OBJC_CLASS_$_CDPUIEDPRecoveryTokenFlowCoordinator
- _OBJC_CLASS_$_CDPUIEDPRecoveryTokenFlowEventReporter
- _OBJC_CLASS_$_CDPUIEDPRecoveryTokenFormatter
- _OBJC_CLASS_$_CDPUIEDPRecoveryTokenMacOSEntryViewController
- _OBJC_CLASS_$_EDPTokenSpyglassFlowCoordinator
- _OBJC_CLASS_$_NSFormatter
- _OBJC_CLASS_$_NSMutableCharacterSet
- _OBJC_CLASS_$_NSMutableURLRequest
- _OBJC_CLASS_$_NSPredicate
- _OBJC_CLASS_$__TtC9CoreCDPUI25EDPTokenSpyglassViewModel
- _OBJC_CLASS_$__TtC9CoreCDPUI25WebViewResizableContainer
- _OBJC_CLASS_$__TtC9CoreCDPUI30EDPTokenSpyglassViewDataSource
- _OBJC_METACLASS_$_CDPUIEDPRecoveryTokenEntryField
- _OBJC_METACLASS_$_CDPUIEDPRecoveryTokenEntryViewModel
- _OBJC_METACLASS_$_CDPUIEDPRecoveryTokenFlowCoordinator
- _OBJC_METACLASS_$_CDPUIEDPRecoveryTokenFlowEventReporter
- _OBJC_METACLASS_$_CDPUIEDPRecoveryTokenFormatter
- _OBJC_METACLASS_$_CDPUIEDPRecoveryTokenMacOSEntryViewController
- _OBJC_METACLASS_$_EDPTokenSpyglassFlowCoordinator
- _OBJC_METACLASS_$_NSFormatter
- _OBJC_METACLASS_$_NSTextField
- _OBJC_METACLASS_$__TtC9CoreCDPUI25EDPTokenSpyglassViewModel
- _OBJC_METACLASS_$__TtC9CoreCDPUI25WebViewResizableContainer
- _OBJC_METACLASS_$__TtC9CoreCDPUI30EDPTokenSpyglassViewDataSource
- __39-[CDPEnrollViewController _codeEntered]_block_invoke.200
- __39-[CDPEnrollViewController _codeEntered]_block_invoke.200.cold.1
- __39-[CDPEnrollViewController _codeEntered]_block_invoke.216
- __39-[CDPEnrollViewController _codeEntered]_block_invoke.220
- __39-[CDPEnrollViewController _codeEntered]_block_invoke.227
- __39-[CDPEnrollViewController _codeEntered]_block_invoke.238
- __39-[CDPEnrollViewController _codeEntered]_block_invoke.238.cold.1
- __39-[CDPEnrollViewController _codeEntered]_block_invoke_2.221
- __39-[CDPEnrollViewController _codeEntered]_block_invoke_2.228
- __39-[CDPEnrollViewController _codeEntered]_block_invoke_3.229
- __39-[CDPEnrollViewController handleForgot]_block_invoke.549
- __39-[CDPEnrollViewController handleForgot]_block_invoke.549.cold.1
- __39-[CDPEnrollViewController handleForgot]_block_invoke.549.cold.2
- __39-[CDPEnrollViewController handleForgot]_block_invoke.549.cold.3
- __39-[CDPEnrollViewController handleForgot]_block_invoke.549.cold.4
- __44-[CDPEnrollViewController showWaitingScreen]_block_invoke.309.cold.1
- __44-[CDPEnrollViewController showWaitingScreen]_block_invoke.310
- __48-[CDPEnrollViewController showICSCWaitingScreen]_block_invoke.307.cold.1
- __48-[CDPEnrollViewController showICSCWaitingScreen]_block_invoke.308
- __54-[CDPEnrollViewController handleForgotAccountRecovery]_block_invoke.538
- __55-[CDPEnrollViewController handleAlternateButtonPressed]_block_invoke.515
- __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.415
- __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.415.cold.1
- __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.415.cold.2
- __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.415.cold.3
- __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.415.cold.4
- __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.415.cold.5
- __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.415.cold.6
- __55-[CDPEnrollViewController validateSecret:devices:type:]_block_invoke.415.cold.7
- __57-[CDPEnrollViewController _trySettingPasswordAndResetCDP]_block_invoke.579
- __58-[CDPUIEDPRecoveryTokenFlowCoordinator _showSuccessScreen]_block_invoke.cold.1
- __66-[CDPUIStatusChangeController(Presentation) presentWithKeyWindow:]_block_invoke.21
- __66-[CDPUIStatusChangeController(Presentation) presentWithKeyWindow:]_block_invoke.23
- __66-[CDPUIStatusChangeController(Presentation) presentWithKeyWindow:]_block_invoke.cold.6
- __66-[CDPUIStatusChangeController(Presentation) presentWithKeyWindow:]_block_invoke.cold.7
- __76-[CDPUIStatusChangeController(Presentation) authenticate:completionHandler:]_block_invoke.28
- __76-[CDPUIStatusChangeController(Presentation) authenticate:completionHandler:]_block_invoke.cold.1
- __76-[CDPUIStatusChangeController(Presentation) authenticate:completionHandler:]_block_invoke.cold.2
- __77-[CDPEnrollViewController _createDeviceSelectionHostingControllerForDevices:]_block_invoke.302
- __81-[CDPStateBaseUIController cdpContext:showError:withDefaultIndex:withCompletion:]_block_invoke.98
- __88-[CDPStateBaseUIController _promptForLocalAuthenticationWithMessage:context:completion:]_block_invoke.64
- __88-[CDPStateBaseUIController _promptForLocalAuthenticationWithMessage:context:completion:]_block_invoke.64.cold.1
- __DATA__TtC9CoreCDPUI12CDPEDPConfig
- __DATA__TtC9CoreCDPUI25EDPTokenSpyglassViewModel
- __DATA__TtC9CoreCDPUI25WebViewResizableContainer
- __DATA__TtC9CoreCDPUI30EDPTokenSpyglassViewDataSource
- __DATA__TtC9CoreCDPUI35CDPUIEDPRecoveryTokenIntroViewModel
- __DATA__TtC9CoreCDPUI37CDPUIEDPRecoveryTokenSuccessViewModel
- __INSTANCE_METHODS__TtC9CoreCDPUI25WebViewResizableContainer
- __IVARS__TtC9CoreCDPUI12CDPEDPConfig
- __IVARS__TtC9CoreCDPUI25EDPTokenSpyglassViewModel
- __IVARS__TtC9CoreCDPUI25WebViewResizableContainer
- __IVARS__TtC9CoreCDPUI30EDPTokenSpyglassViewDataSource
- __IVARS__TtC9CoreCDPUI35CDPUIEDPRecoveryTokenIntroViewModel
- __IVARS__TtC9CoreCDPUI37CDPUIEDPRecoveryTokenSuccessViewModel
- __METACLASS_DATA__TtC9CoreCDPUI12CDPEDPConfig
- __METACLASS_DATA__TtC9CoreCDPUI25EDPTokenSpyglassViewModel
- __METACLASS_DATA__TtC9CoreCDPUI25WebViewResizableContainer
- __METACLASS_DATA__TtC9CoreCDPUI30EDPTokenSpyglassViewDataSource
- __METACLASS_DATA__TtC9CoreCDPUI35CDPUIEDPRecoveryTokenIntroViewModel
- __METACLASS_DATA__TtC9CoreCDPUI37CDPUIEDPRecoveryTokenSuccessViewModel
- __OBJC_$_CLASS_METHODS_CDPUIEDPRecoveryTokenFlowEventReporter
- __OBJC_$_CLASS_PROP_LIST_NSSecureCoding
- __OBJC_$_INSTANCE_METHODS_CDPUIEDPRecoveryTokenEntryField
- __OBJC_$_INSTANCE_METHODS_CDPUIEDPRecoveryTokenEntryViewModel
- __OBJC_$_INSTANCE_METHODS_CDPUIEDPRecoveryTokenFlowCoordinator
- __OBJC_$_INSTANCE_METHODS_CDPUIEDPRecoveryTokenFormatter
- __OBJC_$_INSTANCE_METHODS_CDPUIEDPRecoveryTokenMacOSEntryViewController
- __OBJC_$_INSTANCE_METHODS_EDPTokenSpyglassFlowCoordinator
- __OBJC_$_INSTANCE_METHODS__TtC9CoreCDPUI25EDPTokenSpyglassViewModel(CoreCDPUI)
- __OBJC_$_INSTANCE_METHODS__TtC9CoreCDPUI30EDPTokenSpyglassViewDataSource(CoreCDPUI)
- __OBJC_$_INSTANCE_VARIABLES_CDPUIEDPRecoveryTokenEntryViewModel
- __OBJC_$_INSTANCE_VARIABLES_CDPUIEDPRecoveryTokenFlowCoordinator
- __OBJC_$_INSTANCE_VARIABLES_CDPUIEDPRecoveryTokenFormatter
- __OBJC_$_INSTANCE_VARIABLES_CDPUIEDPRecoveryTokenMacOSEntryViewController
- __OBJC_$_INSTANCE_VARIABLES_EDPTokenSpyglassFlowCoordinator
- __OBJC_$_PROP_LIST_CDPUIEDPRecoveryTokenEntryViewControllerProtocol
- __OBJC_$_PROP_LIST_CDPUIEDPRecoveryTokenEntryViewModel
- __OBJC_$_PROP_LIST_CDPUIEDPRecoveryTokenFlowCoordinator
- __OBJC_$_PROP_LIST_CDPUIEDPRecoveryTokenMacOSEntryViewController
- __OBJC_$_PROP_LIST_EDPTokenSpyglassFlowCoordinator
- __OBJC_$_PROTOCOL_CLASS_METHODS_NSSecureCoding
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CDPUIBottomButtonTrayDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CDPUIEDPRecoveryTokenEntryViewControllerProtocol
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CDPUIEDPRecoveryTokenFlowCoordinatorDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CDPUIEDPRecoveryTokenIntroViewDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_EDPTokenSpyglassDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCoding
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_MBIA2WebKitViewControllerDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_NSControlTextEditingDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_NSTextFieldDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_iCloudWebViewDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_iCloudWebViewDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_CDPUIBottomButtonTrayDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_CDPUIEDPRecoveryTokenEntryViewControllerProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_CDPUIEDPRecoveryTokenFlowCoordinatorDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_CDPUIEDPRecoveryTokenIntroViewDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_EDPTokenSpyglassDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_MBIA2WebKitViewControllerDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSCoding
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSControlTextEditingDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSSecureCoding
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSTextFieldDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_iCloudWebViewDelegate
- __OBJC_$_PROTOCOL_REFS_CDPUIBottomButtonTrayDelegate
- __OBJC_$_PROTOCOL_REFS_CDPUIEDPRecoveryTokenEntryViewControllerProtocol
- __OBJC_$_PROTOCOL_REFS_CDPUIEDPRecoveryTokenFlowCoordinatorDelegate
- __OBJC_$_PROTOCOL_REFS_CDPUIEDPRecoveryTokenIntroViewDelegate
- __OBJC_$_PROTOCOL_REFS_EDPTokenSpyglassDelegate
- __OBJC_$_PROTOCOL_REFS_MBIA2WebKitViewControllerDelegate
- __OBJC_$_PROTOCOL_REFS_NSControlTextEditingDelegate
- __OBJC_$_PROTOCOL_REFS_NSSecureCoding
- __OBJC_$_PROTOCOL_REFS_NSTextFieldDelegate
- __OBJC_$_PROTOCOL_REFS_iCloudWebViewDelegate
- __OBJC_CLASS_PROTOCOLS_$_CDPUIEDPRecoveryTokenMacOSEntryViewController
- __OBJC_CLASS_PROTOCOLS_$_EDPTokenSpyglassFlowCoordinator
- __OBJC_CLASS_PROTOCOLS_$__TtC9CoreCDPUI25EDPTokenSpyglassViewModel(CoreCDPUI)
- __OBJC_CLASS_RO_$_CDPUIEDPRecoveryTokenEntryField
- __OBJC_CLASS_RO_$_CDPUIEDPRecoveryTokenEntryViewModel
- __OBJC_CLASS_RO_$_CDPUIEDPRecoveryTokenFlowCoordinator
- __OBJC_CLASS_RO_$_CDPUIEDPRecoveryTokenFlowEventReporter
- __OBJC_CLASS_RO_$_CDPUIEDPRecoveryTokenFormatter
- __OBJC_CLASS_RO_$_CDPUIEDPRecoveryTokenMacOSEntryViewController
- __OBJC_CLASS_RO_$_EDPTokenSpyglassFlowCoordinator
- __OBJC_LABEL_PROTOCOL_$_CDPUIBottomButtonTrayDelegate
- __OBJC_LABEL_PROTOCOL_$_CDPUIEDPRecoveryTokenEntryViewControllerProtocol
- __OBJC_LABEL_PROTOCOL_$_CDPUIEDPRecoveryTokenFlowCoordinatorDelegate
- __OBJC_LABEL_PROTOCOL_$_CDPUIEDPRecoveryTokenIntroViewDelegate
- __OBJC_LABEL_PROTOCOL_$_EDPTokenSpyglassDelegate
- __OBJC_LABEL_PROTOCOL_$_MBIA2WebKitViewControllerDelegate
- __OBJC_LABEL_PROTOCOL_$_NSCoding
- __OBJC_LABEL_PROTOCOL_$_NSControlTextEditingDelegate
- __OBJC_LABEL_PROTOCOL_$_NSSecureCoding
- __OBJC_LABEL_PROTOCOL_$_NSTextFieldDelegate
- __OBJC_LABEL_PROTOCOL_$_iCloudWebViewDelegate
- __OBJC_METACLASS_RO_$_CDPUIEDPRecoveryTokenEntryField
- __OBJC_METACLASS_RO_$_CDPUIEDPRecoveryTokenEntryViewModel
- __OBJC_METACLASS_RO_$_CDPUIEDPRecoveryTokenFlowCoordinator
- __OBJC_METACLASS_RO_$_CDPUIEDPRecoveryTokenFlowEventReporter
- __OBJC_METACLASS_RO_$_CDPUIEDPRecoveryTokenFormatter
- __OBJC_METACLASS_RO_$_CDPUIEDPRecoveryTokenMacOSEntryViewController
- __OBJC_METACLASS_RO_$_EDPTokenSpyglassFlowCoordinator
- __OBJC_PROTOCOL_$_CDPUIBottomButtonTrayDelegate
- __OBJC_PROTOCOL_$_CDPUIEDPRecoveryTokenEntryViewControllerProtocol
- __OBJC_PROTOCOL_$_CDPUIEDPRecoveryTokenFlowCoordinatorDelegate
- __OBJC_PROTOCOL_$_CDPUIEDPRecoveryTokenIntroViewDelegate
- __OBJC_PROTOCOL_$_EDPTokenSpyglassDelegate
- __OBJC_PROTOCOL_$_MBIA2WebKitViewControllerDelegate
- __OBJC_PROTOCOL_$_NSCoding
- __OBJC_PROTOCOL_$_NSControlTextEditingDelegate
- __OBJC_PROTOCOL_$_NSSecureCoding
- __OBJC_PROTOCOL_$_NSTextFieldDelegate
- __OBJC_PROTOCOL_$_iCloudWebViewDelegate
- __PROPERTIES__TtC9CoreCDPUI25WebViewResizableContainer
- ___102-[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenEntryViewController:didRequestValidationForToken:]_block_invoke
- ___102-[CDPUIEDPRecoveryTokenFlowCoordinator recoveryTokenEntryViewController:didRequestValidationForToken:]_block_invoke_2
- ___58-[CDPUIEDPRecoveryTokenFlowCoordinator _showSuccessScreen]_block_invoke
- ___74-[CDPQuotaStoragePresenter presentQuotaStorageAppListViewWithExtraChecks:]_block_invoke
- ___76-[CDPUIStatusChangeController(Presentation) authenticate:completionHandler:]_block_invoke
- ___81-[CDPUIEDPRecoveryTokenFlowCoordinator _presentDontHaveKeyAlertOnViewController:]_block_invoke
- ___NSArray0__struct
- ___block_descriptor_48_e8_32s40bs_e34_v24?0"NSDictionary"8"NSError"16l
- ___block_descriptor_48_e8_32s40w_e20_v20?0B8"NSError"12l
- ___block_descriptor_49_e8_32s40w_e8_v16?0q8l
- ___block_descriptor_57_e8_32s40s48s_e5_v8?0l
- ___getiCloudAccountDetailsWebTabViewClass_block_invoke
- ___swift_get_extra_inhabitant_indexTm
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- ___swift_memcpy48_8
- ___swift_memcpy96_8
- ___swift_store_extra_inhabitant_indexTm
- __block_literal_global.638
- __block_literal_global.83
- __getiCloudAccountDetailsWebTabViewClass_block_invoke.cold.1
- __swiftEmptyDictionarySingleton
- _associated conformance 9CoreCDPUI13PrimaryButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _associated conformance 9CoreCDPUI15SecondaryButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _associated conformance 9CoreCDPUI16BottomButtonTrayV7SwiftUI4ViewAA4BodyAdEP_AdE
- _associated conformance 9CoreCDPUI16EDPTokenSubtitle33_6052611572C31DAC65BD8C3D35A06425LLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _associated conformance 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _associated conformance 9CoreCDPUI17SpinnerButtonTray33_6FBB1AE9E5FD54EA80F2F0E1B78884CBLLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _associated conformance 9CoreCDPUI18TertiaryLinkButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _associated conformance 9CoreCDPUI20EDPTokenSpyglassViewV7SwiftUI0E0AA4BodyAdEP_AdE
- _associated conformance 9CoreCDPUI21EDPBackgroundModifier33_6052611572C31DAC65BD8C3D35A06425LLV7SwiftUI04ViewD0AA4BodyAeFP_AE0M0
- _associated conformance 9CoreCDPUI23ServerViewRepresentableV7SwiftUI06NSViewE0AaD0D0
- _associated conformance 9CoreCDPUI23ServerViewRepresentableV7SwiftUI0D0AA4BodyAdEP_AdE
- _associated conformance 9CoreCDPUI25EDPTokenSpyglassViewModelC10SetupError33_608BD8DCB0E7C11104EB76FC77A4BE0ALLOSHAASQ
- _associated conformance 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _associated conformance 9CoreCDPUI27macOSEDPTokenAndActionsPane33_6052611572C31DAC65BD8C3D35A06425LLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _associated conformance 9CoreCDPUI30CDPUIEDPRecoveryTokenIntroViewV011MainContentF033_82C295D389BF47E287ACBFD0E1EEB625LLV7SwiftUI0F0AA4BodyAgHP_AgH
- _associated conformance 9CoreCDPUI30CDPUIEDPRecoveryTokenIntroViewV7SwiftUI0F0AA4BodyAdEP_AdE
- _associated conformance 9CoreCDPUI30EDPTokenSpyglassViewDataSourceC9AuthError33_44339165A237FE03CE1387B722E91B11LLOSHAASQ
- _associated conformance 9CoreCDPUI31InformationalEDPTokenPaneFooter33_6052611572C31DAC65BD8C3D35A06425LLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _associated conformance 9CoreCDPUI32CDPUIEDPRecoveryTokenSuccessViewV011MainContentF033_6FBB1AE9E5FD54EA80F2F0E1B78884CBLLV7SwiftUI0F0AA4BodyAgHP_AgH
- _associated conformance 9CoreCDPUI32CDPUIEDPRecoveryTokenSuccessViewV7SwiftUI0F0AA4BodyAdEP_AdE
- _associated conformance 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV7SwiftUI4ViewAA4BodyAeFP_AeF
- _flat unique So14NSSecureCoding_p
- _flat unique So38CDPUIEDPRecoveryTokenIntroViewDelegate_p
- _flat unique So8NSObject_p
- _get_enum_tag_for_layout_string 9CoreCDPUI16BottomButtonTrayV0D13ConfigurationVSg
- _get_witness_table qd0__7SwiftUI4ViewHD3_AaBPAAE11buttonStyleyQrqd__AA015PrimitiveButtonE0Rd__lFQOyAA0G0VyAA4TextVG_AA017BorderedProminentgE0VQo_HOTm
- _kCDPAnalyticsEDPRecoveryTokenDontHaveKeyAlertPresentedEvent
- _kCDPAnalyticsEDPRecoveryTokenEntryScreenEscapeOptionTappedEvent
- _kCDPAnalyticsEDPRecoveryTokenEntryScreenLandingEvent
- _kCDPAnalyticsEDPRecoveryTokenInformationalScreenEscapeOptionTappedEvent
- _kCDPAnalyticsEDPRecoveryTokenInformationalScreenLandingEvent
- _kCDPAnalyticsEDPSpyglassPaneEmailButtonTappedEvent
- _kCDPAnalyticsEDPSpyglassPaneLandingEvent
- _kDataAccessBack
- _kEDPDataAccessDontHaveDataAccessKey
- _kEDPDataAccessDontHaveKey
- _kEDPDataAccessTryAgainLater
- _objc_msgSend$_accessDataLaterSelectedFromSender:
- _objc_msgSend$_beginSubflowWithFirstView:flowNumber:
- _objc_msgSend$_buildQuotaStorageRequestConfiguratorWithAppList:quotaContentSpecifiesE2EE:
- _objc_msgSend$_canOfferRPD
- _objc_msgSend$_formatEnteredText
- _objc_msgSend$_fullDataAccessRestored
- _objc_msgSend$_makeQuotaStorageViewHandlerWithPresentationSource:
- _objc_msgSend$_makeRequestHelperWithExtraChecks:
- _objc_msgSend$_makeTitleLabel
- _objc_msgSend$_passcodeVerificationflowWithKeyWindow:
- _objc_msgSend$_presentDontHaveKeyAlertOnViewController:
- _objc_msgSend$_presentRecoveryFailedAlertOnViewController:title:message:
- _objc_msgSend$_removeSubflow
- _objc_msgSend$_rpdSelectedFromSender:
- _objc_msgSend$_showCurrentScreenAgain
- _objc_msgSend$_showStorageAppListViewWithExtraChecks:
- _objc_msgSend$_showSuccessScreen
- _objc_msgSend$absoluteString
- _objc_msgSend$arrayWithArray:
- _objc_msgSend$authenticate:completionHandler:
- _objc_msgSend$beginEDPRecoveryTokenFlowAfterFailedCDPRecovery:showCancel:
- _objc_msgSend$beginWaitingForValidation
- _objc_msgSend$buildQuotaRequestWithExtraChecks:andContext:
- _objc_msgSend$canEnterText:
- _objc_msgSend$canEnterTextWithoutModification:
- _objc_msgSend$cdpContext:promptForInteractiveAuthenticationWithCompletion:
- _objc_msgSend$cdpRecoverySuccessFromEDPContinuationHandler
- _objc_msgSend$characterSetWithCharactersInString:
- _objc_msgSend$contentSize
- _objc_msgSend$controlBackgroundColor
- _objc_msgSend$edpRecoveryTokenCoordinator
- _objc_msgSend$edpState
- _objc_msgSend$endSpinner
- _objc_msgSend$endView
- _objc_msgSend$endWaitingForValidation
- _objc_msgSend$enteredAfterFailedCDPRecovery
- _objc_msgSend$entryField
- _objc_msgSend$fetchConfig
- _objc_msgSend$filteredArrayUsingPredicate:
- _objc_msgSend$firstViewController
- _objc_msgSend$formUnionWithCharacterSet:
- _objc_msgSend$formattedFinalText:
- _objc_msgSend$iCloudWebView
- _objc_msgSend$initWithPlaceholder:
- _objc_msgSend$initWithPrimaryButtonTitle:secondaryButtonTitle:tertiaryLinkButtonTitle:delegate:
- _objc_msgSend$initWithURL:andAccountID:parentWindow:
- _objc_msgSend$initWithValidator:rpdLedger:cdpContext:showCancel:delegate:
- _objc_msgSend$initWithViewModel:
- _objc_msgSend$initWithViewModel:delegate:
- _objc_msgSend$is2FAFAUserFromNetwork
- _objc_msgSend$isGuitarfishEnabled
- _objc_msgSend$isHSA2Account
- _objc_msgSend$isSupersetOfSet:
- _objc_msgSend$labelWithString:
- _objc_msgSend$letterCharacterSet
- _objc_msgSend$lowercaseString
- _objc_msgSend$makeSwiftUIViewForEDPTokenIntroScreenWithDelegate:secondaryButtonTitle:isHSA2Enabled:
- _objc_msgSend$makeSwiftUIViewForEDPTokenSuccessScreenWithFullDataAccessRestored:buttonHandler:
- _objc_msgSend$mbWebkitViewControllerModifyURLRequest:
- _objc_msgSend$offeringToUseEDPRecoveryToken
- _objc_msgSend$predicateWithFormat:
- _objc_msgSend$preferredFontForTextStyle:addingSymbolicTraits:
- _objc_msgSend$presentQuotaStorageAppListViewWithExtraChecks:
- _objc_msgSend$quotaRequest:
- _objc_msgSend$recoveryTokenEntryViewController:didRequestValidationForToken:
- _objc_msgSend$recoveryTokenEntryViewControllerDidAppear:
- _objc_msgSend$recoveryTokenEntryViewControllerDidSelectBack:
- _objc_msgSend$recoveryTokenEntryViewControllerDidTapForgotToken:
- _objc_msgSend$recoveryTokenFlowCoordinator:didRequestUpdatedView:
- _objc_msgSend$recoveryTokenFlowCoordinatorDidSelectAccessDataLater:
- _objc_msgSend$recoveryTokenFlowCoordinatorDidSelectBack:
- _objc_msgSend$recoveryTokenFlowCoordinatorDidSelectCancel:
- _objc_msgSend$recoveryTokenFlowCoordinatorDidSelectResetProtectedData:
- _objc_msgSend$recoveryTokenFlowCoordinatorDidSuccessfullyFinish:
- _objc_msgSend$removeAllObjects
- _objc_msgSend$request
- _objc_msgSend$resetConfirmationWithExtraChecks:
- _objc_msgSend$resize
- _objc_msgSend$satisfyManateeRequirementsForEDPRPD
- _objc_msgSend$sendDontHaveKeyAlertPresentedEventIncludingRPD:context:
- _objc_msgSend$sendIntroViewAppearedEventWithContext:showCancel:
- _objc_msgSend$sendIntroViewEscapeOfferSelectedEventForOffer:context:
- _objc_msgSend$sendTokenEntryEscapeOfferSelectedEventForOffer:context:
- _objc_msgSend$sendTokenEntryViewAppearedEventWithContext:
- _objc_msgSend$setAuthenticatedContext:
- _objc_msgSend$setCdpRecoverySuccessFromEDPContinuationHandler:
- _objc_msgSend$setEdpRecoveryTokenCoordinator:
- _objc_msgSend$setEnteredAfterFailedCDPRecovery:
- _objc_msgSend$setGsType:
- _objc_msgSend$setICloudWebView:
- _objc_msgSend$setIgnorePasswordCache:
- _objc_msgSend$setLineBreakMode:
- _objc_msgSend$setMbWebKitViewControllerDelegate:
- _objc_msgSend$setOfferingToUseEDPRecoveryToken:
- _objc_msgSend$setPrimaryButtonEnabled:
- _objc_msgSend$setRequest:
- _objc_msgSend$setView:
- _objc_msgSend$setWithObject:
- _objc_msgSend$showAlert
- _objc_msgSend$startSpinner
- _objc_msgSend$stringByTrimmingCharactersInSet:
- _objc_msgSend$tokenCanBeValidated
- _objc_msgSend$validateEDPRecoveryToken:withContext:completion:
- _objc_msgSend$validator
- _objc_msgSend$viewBeforeSubflow
- _objc_msgSend$webView
- _objc_msgSend$webViewContainer
- _objc_msgSend$whitespaceAndNewlineCharacterSet
- _swift_continuation_throwingResume
- _swift_continuation_throwingResumeWithError
- _swift_initStackObject
- _swift_initStaticObject
- _symbolic IeyB_
- _symbolic SDySSypG
- _symbolic SccySDySS___________pGSg______pG So14NSSecureCodingP So8NSObjectP s5ErrorP
- _symbolic SccySb______pG s5ErrorP
- _symbolic SccySo35AKAppleIDServerResourceLoadDelegateCSg______pG s5ErrorP
- _symbolic Sccy_____Sg______pG 10Foundation3URLV s5ErrorP
- _symbolic Sccy______So13NSURLResponseCt______pG 10Foundation4DataV s5ErrorP
- _symbolic So12NSURLRequestC
- _symbolic So14ACAccountStoreC
- _symbolic So20AAFAnalyticsReporterC
- _symbolic So31EDPTokenSpyglassFlowCoordinatorCSg
- _symbolic So33AKAppleIDAuthenticationControllerC
- _symbolic So35AKAppleIDServerResourceLoadDelegateCSg
- _symbolic So6NSDataCSgSo13NSURLResponseCSgSo7NSErrorCSgIeyByyy_
- _symbolic So9ACAccountCSg
- _symbolic _____ 9CoreCDPUI12CDPEDPConfigC
- _symbolic _____ 9CoreCDPUI13PrimaryButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV
- _symbolic _____ 9CoreCDPUI15SecondaryButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV
- _symbolic _____ 9CoreCDPUI16BottomButtonTrayV
- _symbolic _____ 9CoreCDPUI16BottomButtonTrayV0D13ConfigurationV
- _symbolic _____ 9CoreCDPUI16EDPTokenSubtitle33_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____ 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____ 9CoreCDPUI17SpinnerButtonTray33_6FBB1AE9E5FD54EA80F2F0E1B78884CBLLV
- _symbolic _____ 9CoreCDPUI18TertiaryLinkButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV
- _symbolic _____ 9CoreCDPUI20EDPTokenSpyglassViewV
- _symbolic _____ 9CoreCDPUI21EDPBackgroundModifier33_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____ 9CoreCDPUI23ServerViewRepresentableV
- _symbolic _____ 9CoreCDPUI25EDPTokenSpyglassViewModelC
- _symbolic _____ 9CoreCDPUI25EDPTokenSpyglassViewModelC10SetupError33_608BD8DCB0E7C11104EB76FC77A4BE0ALLO
- _symbolic _____ 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____ 9CoreCDPUI25WebViewResizableContainerC
- _symbolic _____ 9CoreCDPUI27macOSEDPTokenAndActionsPane33_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____ 9CoreCDPUI30CDPUIEDPRecoveryTokenIntroViewV
- _symbolic _____ 9CoreCDPUI30CDPUIEDPRecoveryTokenIntroViewV011MainContentF033_82C295D389BF47E287ACBFD0E1EEB625LLV
- _symbolic _____ 9CoreCDPUI30EDPTokenSpyglassViewDataSourceC
- _symbolic _____ 9CoreCDPUI30EDPTokenSpyglassViewDataSourceC9AuthError33_44339165A237FE03CE1387B722E91B11LLO
- _symbolic _____ 9CoreCDPUI31InformationalEDPTokenPaneFooter33_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____ 9CoreCDPUI32CDPUIEDPRecoveryTokenSuccessViewV
- _symbolic _____ 9CoreCDPUI32CDPUIEDPRecoveryTokenSuccessViewV011MainContentF033_6FBB1AE9E5FD54EA80F2F0E1B78884CBLLV
- _symbolic _____ 9CoreCDPUI35CDPUIEDPRecoveryTokenIntroViewModelC
- _symbolic _____ 9CoreCDPUI37CDPUIEDPRecoveryTokenSuccessViewModelC
- _symbolic _____ 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV
- _symbolic _____ So6CGSizeV
- _symbolic _____Sg 10Foundation10URLRequestV
- _symbolic _____Sg 10Foundation6LocaleV
- _symbolic _____Sg 7SwiftUI4FontV6DesignO
- _symbolic _____Sg 7SwiftUI7DividerV
- _symbolic _____Sg 9CoreCDPUI16BottomButtonTrayV0D13ConfigurationV
- _symbolic _____Sg 9CoreCDPUI25WebViewResizableContainerC
- _symbolic _____SgXw 9CoreCDPUI35CDPUIEDPRecoveryTokenIntroViewModelC
- _symbolic _____Sg_ABt 10Foundation10URLRequestV
- _symbolic ________________y_____Gt 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV 7SwiftUI6SpacerV AE6ButtonV AE4TextV
- _symbolic ___________p So14NSSecureCodingP So8NSObjectP
- _symbolic ___________t 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV AA023macOSEDPTokenAndActionsE0ACLLV
- _symbolic ___________t 9CoreCDPUI32CDPUIEDPRecoveryTokenSuccessViewV011MainContentF033_6FBB1AE9E5FD54EA80F2F0E1B78884CBLLV AA17SpinnerButtonTrayAELLV
- _symbolic ___________y__________Gt 9CoreCDPUI30CDPUIEDPRecoveryTokenIntroViewV011MainContentF033_82C295D389BF47E287ACBFD0E1EEB625LLV 7SwiftUI08ModifiedH0V AA16BottomButtonTrayV AG14_PaddingLayoutV
- _symbolic ___________y_____yAByACy______ADtGG______SgtGGt 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV 7SwiftUI6VStackV AE9TupleViewV AE4TextV AE7DividerV
- _symbolic ___________y_____y_____ADG_____y_____GGSgABy_____y_____y_____G______Qo______ySbGGt 7SwiftUI6SpacerV AA15ModifiedContentV AA12ProgressViewV AA05EmptyG0V AA30_EnvironmentKeyWritingModifierV AA11ControlSizeO AA0G0PAAE11buttonStyleyQrqd__AA015PrimitiveButtonP0Rd__lFQO AA0R0V AA4TextV AA017BorderedProminentrP0V AA01_ij9TransformL0V
- _symbolic ___________y_____y_____Sg___________Sg_____tGGt 7SwiftUI7DividerV AA6HStackV AA9TupleViewV 9CoreCDPUI18TertiaryLinkButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV AA6SpacerV AH09SecondaryK0AJLLV AH07PrimaryK0AJLLV
- _symbolic ___________y_____y_____y______ABy_____y_____AGG_____y_____GGSgABy_____y_____y_____G______Qo______ySbGGtGG_____Gt 7SwiftUI7DividerV AA15ModifiedContentV AA6HStackV AA9TupleViewV AA6SpacerV AA08ProgressH0V AA05EmptyH0V AA30_EnvironmentKeyWritingModifierV AA11ControlSizeO AA0H0PAAE11buttonStyleyQrqd__AA015PrimitiveButtonS0Rd__lFQO AA0U0V AA4TextV AA017BorderedProminentuS0V AA01_lm9TransformO0V AA06_FixedQ6LayoutV
- _symbolic ______pSg So38CDPUIEDPRecoveryTokenIntroViewDelegateP
- _symbolic ______pSgXw So38CDPUIEDPRecoveryTokenIntroViewDelegateP
- _symbolic _____yAAyAAy__________G_____G_____y_____AHGG 7SwiftUI15ModifiedContentV AA5ImageV AA18_AspectRatioLayoutV AA06_FrameH0V AA25_ForegroundStyleModifier2V AA5ColorV
- _symbolic _____yAAyAAy__________G_____G_____y_____GG 7SwiftUI15ModifiedContentV AA5ImageV AA18_AspectRatioLayoutV AA06_FrameH0V AA24_ForegroundStyleModifierV AA017HierarchicalShapeK0V
- _symbolic _____yAAyAAy_____y_____y______AAyAAyAAy__________G_____G_____y_____AKGGAAyAAy__________G_____y_____GG_____tGGAOG_____G_____y_____GG 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA6SpacerV AA5ImageV AA18_AspectRatioLayoutV AA06_FrameL0V AA25_ForegroundStyleModifier2V AA5ColorV AA4TextV AA08_PaddingL0V AA30_EnvironmentKeyWritingModifierV AA0R9AlignmentO 9CoreCDPUI16EDPTokenSubtitle33_6052611572C31DAC65BD8C3D35A06425LLV A0_013EDPBackgroundW0A2_LLV AA11_ClipEffectV AA16RoundedRectangleV
- _symbolic _____yAAy_____Sg_____y__________AFGGAGG 7SwiftUI19_ConditionalContentV 9CoreCDPUI16RemoteSecretViewV AA0d11UnavailableI0V AA4TextV AA05EmptyI0V
- _symbolic _____yAAy__________G_____G 7SwiftUI15ModifiedContentV AA5ImageV AA18_AspectRatioLayoutV AA06_FrameH0V
- _symbolic _____yAAy__________G_____y_____GG 7SwiftUI15ModifiedContentV AA4TextV AA14_PaddingLayoutV AA30_EnvironmentKeyWritingModifierV AA0E9AlignmentO
- _symbolic _____yAAy__________y_____GG_____G 7SwiftUI15ModifiedContentV AA4TextV AA30_EnvironmentKeyWritingModifierV AA0E9AlignmentO AA16_FixedSizeLayoutV
- _symbolic _____yAAy_____yAAy__________y_____GG_Qo_ACy_____SgGG_____G 7SwiftUI15ModifiedContentV AA4ViewPAAE4boldyQrSbFQO AA4TextV AA30_EnvironmentKeyWritingModifierV AA0G9AlignmentO AA4FontV AA16_FixedSizeLayoutV
- _symbolic _____yAAy_____y_______________G_____y_____GG_____yACGG 7SwiftUI15ModifiedContentV AA15StrokeShapeViewV AA16RoundedRectangleV AA04FillF5StyleV AA05EmptyG0V AA011_BackgroundK8ModifierV AA5ColorV AA11_ClipEffectV
- _symbolic _____yAAy_____y_______________G_____y_____GG_____yACGG_AAy_____y_____y_____yAOy________________y_____GtGG_AAy__________yAHGG_____tGG_____Gt 7SwiftUI15ModifiedContentV AA15StrokeShapeViewV AA16RoundedRectangleV AA04FillF5StyleV AA05EmptyG0V AA011_BackgroundK8ModifierV AA5ColorV AA11_ClipEffectV AA6VStackV AA05TupleG0V AA6HStackV 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV AA6SpacerV AA6ButtonV AA4TextV AA7DividerV AA011_ForegroundkN0V AX31InformationalEDPTokenPaneFooterAZLLV AA14_PaddingLayoutV
- _symbolic _____yAAy_____y_____yAByACy_____yACy______AByACyAByACy______AFtGG______SgtGGtGG_AAyAI_____GSgtGG_AStGG_____G_____y_____y_______________yAZA_GGGG 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA6HStackV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA4TextV AA7DividerV AA14_OpacityEffectV AA14_PaddingLayoutV AA19_BackgroundModifierV AA011StrokeShapeG0V AA16RoundedRectangleV AA5ColorV AA06_ShapeG0V
- _symbolic _____yAAy_____y_____y______AAyAAyAAy__________G_____G_____y_____AKGGAAyAAy__________G_____y_____GG_____tGGAOG_____G 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA6SpacerV AA5ImageV AA18_AspectRatioLayoutV AA06_FrameL0V AA25_ForegroundStyleModifier2V AA5ColorV AA4TextV AA08_PaddingL0V AA30_EnvironmentKeyWritingModifierV AA0R9AlignmentO 9CoreCDPUI16EDPTokenSubtitle33_6052611572C31DAC65BD8C3D35A06425LLV A0_013EDPBackgroundW0A2_LLV
- _symbolic _____yAAy_____y_____y_____yAAyAAyAAyAAy__________G_____y_____GGAGy_____SgGGAGy_____SgGG_Qo__AJtGG_____G_____G 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA0G0PAAE10fontWeightyQrAA4FontV0I0VSgFQO AA4TextV AA16_FixedSizeLayoutV AA30_EnvironmentKeyWritingModifierV AA0K9AlignmentO AA5ColorV AL AA010_FlexFrameN0V AA08_PaddingN0V
- _symbolic _____yAAy_____y_____y_____yAAyAAyAAyAAy__________G_____y_____GGAGy_____SgGGAGy_____SgGG_Qo__AjByACy_____yACyAAyAAyAAyAdIG_____yAKGG_____G______tGG_AAyAAyAByACyAByACyATyACy______AByACyAByACyAD_ADtGG______SgtGGtGG_AAyA5______GSgtGG_A15_tGGAYG_____y_____y_____AK_____yA21_AKGGGGtGGSgtGG_____GAYG 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA0G0PAAE10fontWeightyQrAA4FontV0I0VSgFQO AA4TextV AA16_FixedSizeLayoutV AA30_EnvironmentKeyWritingModifierV AA0K9AlignmentO AA5ColorV AL AA6HStackV AA016_ForegroundStyleR0V AA08_PaddingN0V AA6SpacerV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA7DividerV AA14_OpacityEffectV AA011_BackgroundR0V AA011StrokeShapeG0V AA16RoundedRectangleV AA06_ShapeG0V AA010_FlexFrameN0V
- _symbolic _____ySSypG s18_DictionaryStorageC
- _symbolic _____ySaySSGG 7SwiftUI7BindingV
- _symbolic _____ySay_____G_____y______AB_____yAEy_____Sg_____y_____A2DGGAJGQo_G 7SwiftUI15NavigationStackV 9CoreCDPUI11EscapeOfferO AA4ViewPAAE21navigationDestination3for11destinationQrqd__m_qd_0_qd__ctSHRd__AaGRd_0_r0_lFQO AA05EmptyI0V AA19_ConditionalContentV AD012RemoteSecretI0V AA0p11UnavailableI0V AA4TextV
- _symbolic _____y_____G 7SwiftUI19NSHostingControllerC 9CoreCDPUI20EDPTokenSpyglassViewV
- _symbolic _____y_____G 7SwiftUI19NSHostingControllerC 9CoreCDPUI30CDPUIEDPRecoveryTokenIntroViewV
- _symbolic _____y_____G 7SwiftUI19NSHostingControllerC 9CoreCDPUI32CDPUIEDPRecoveryTokenSuccessViewV
- _symbolic _____y_____G 7SwiftUI21_ViewModifier_ContentV 9CoreCDPUI013EDPBackgroundD033_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____y_____G 7SwiftUI24_BackgroundStyleModifierV AA5ColorV
- _symbolic _____y_____G 7SwiftUI8BindableV 9CoreCDPUI25EDPTokenSpyglassViewModelC
- _symbolic _____y_____G s23_ContiguousArrayStorageC 9CoreCDPUI27AdvancedDataProtectionStateO
- _symbolic _____y_____Sg___________Sg_____tG 7SwiftUI9TupleViewV 9CoreCDPUI18TertiaryLinkButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV AA6SpacerV AD09SecondaryI0AFLLV AD07PrimaryI0AFLLV
- _symbolic _____y__________G 7SwiftUI15ModifiedContentV 9CoreCDPUI16BottomButtonTrayV AA14_PaddingLayoutV
- _symbolic _____y__________GSg 7SwiftUI15ModifiedContentV AA7DividerV AA14_OpacityEffectV
- _symbolic _____y________________yACy_____Sg_____y_____A2AGGAHGQo_ 7SwiftUI4ViewPAAE21navigationDestination3for11destinationQrqd__m_qd_0_qd__ctSHRd__AaBRd_0_r0_lFQO AA05EmptyC0V 9CoreCDPUI11EscapeOfferO AA19_ConditionalContentV AI012RemoteSecretC0V AA0n11UnavailableC0V AA4TextV
- _symbolic _____y___________yACyACy__________G_____G_____y_____AJGGACyACy__________G_____y_____GG_____tG 7SwiftUI9TupleViewV AA6SpacerV AA15ModifiedContentV AA5ImageV AA18_AspectRatioLayoutV AA06_FrameK0V AA25_ForegroundStyleModifier2V AA5ColorV AA4TextV AA08_PaddingK0V AA30_EnvironmentKeyWritingModifierV AA0Q9AlignmentO 9CoreCDPUI16EDPTokenSubtitle33_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____y___________y________________y_____GtGG 7SwiftUI13_VariadicViewO4TreeV AA13_HStackLayoutV AA05TupleD0V 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV AA6SpacerV AA6ButtonV AA4TextV
- _symbolic _____y___________y___________tGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V 9CoreCDPUI028CDPUIEDPRecoveryTokenSuccessD0V011MainContentD033_6FBB1AE9E5FD54EA80F2F0E1B78884CBLLV AJ17SpinnerButtonTrayANLLV
- _symbolic _____y___________y___________tGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV AJ023macOSEDPTokenAndActionsM0ALLLV
- _symbolic _____y___________y___________yACyAEyACy______AFtGG______SgtGGtGG 7SwiftUI13_VariadicViewO4TreeV AA13_HStackLayoutV AA05TupleD0V 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA6VStackV AA4TextV AA7DividerV
- _symbolic _____y___________y___________yACy_____Sg___________Sg_____tGGtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA7DividerV AA6HStackV 9CoreCDPUI18TertiaryLinkButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV AA6SpacerV AN09SecondaryO0APLLV AN07PrimaryO0APLLV
- _symbolic _____y___________y___________y__________GtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V 9CoreCDPUI026CDPUIEDPRecoveryTokenIntroD0V011MainContentD033_82C295D389BF47E287ACBFD0E1EEB625LLV AA08ModifiedO0V AJ16BottomButtonTrayV AA08_PaddingG0V
- _symbolic _____y___________y___________y_____yACy______AEy_____y_____AIG_____y_____GGSgAEy_____y_____y_____G______Qo______ySbGGtGG_____GtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA7DividerV AA15ModifiedContentV AA6HStackV AA6SpacerV AA08ProgressD0V AA05EmptyD0V AA30_EnvironmentKeyWritingModifierV AA11ControlSizeO AA0D0PAAE11buttonStyleyQrqd__AA015PrimitiveButtonW0Rd__lFQO AA0Y0V AA4TextV AA017BorderedProminentyW0V AA01_pq9TransformS0V AA06_FixeduG0V
- _symbolic _____y___________y___________y_____y_____AGG_____y_____GGSgAEy_____y_____y_____G______Qo______ySbGGtGG 7SwiftUI13_VariadicViewO4TreeV AA13_HStackLayoutV AA05TupleD0V AA6SpacerV AA15ModifiedContentV AA08ProgressD0V AA05EmptyD0V AA30_EnvironmentKeyWritingModifierV AA11ControlSizeO AA0D0PAAE11buttonStyleyQrqd__AA015PrimitiveButtonU0Rd__lFQO AA0W0V AA4TextV AA017BorderedProminentwU0V AA01_no9TransformQ0V
- _symbolic _____y___________y_____yACy______AEtGG______SgtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA0F0V AA4TextV AA7DividerV
- _symbolic _____y___________y_____yACy________________y_____GtGG______y__________y_____GG_____tGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA6HStackV 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV AA6SpacerV AA6ButtonV AA4TextV AA15ModifiedContentV AA7DividerV AA24_ForegroundStyleModifierV AA5ColorV AL31InformationalEDPTokenPaneFooterANLLV
- _symbolic _____y___________y_____yACy___________yACyAFyACy______AGtGG______SgtGGtGG______yAJ_____GSgtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA6HStackV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA0F0V AA4TextV AA7DividerV AA15ModifiedContentV AA14_OpacityEffectV
- _symbolic _____y___________y_____yACy_____yACy______ADyACyADyACy______AGtGG______SgtGGtGG______yAJ_____GSgtGG_AUtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA0F0V AA6HStackV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA4TextV AA7DividerV AA15ModifiedContentV AA14_OpacityEffectV
- _symbolic _____y___________y_____yACy_____yAEyAEy__________y_____GG_____y_____GG_____G______tGG_AEyAEy_____yACyATyACyADyACy______ATyACyATyACyAF_AFtGG______SgtGGtGG_AEyAX_____GSgtGG_A6_tGGAOG_____y_____y_____AL_____yA12_ALGGGGtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA6HStackV AA15ModifiedContentV AA4TextV AA30_EnvironmentKeyWritingModifierV AA0L9AlignmentO AA016_ForegroundStyleP0V AA5ColorV AA08_PaddingG0V AA6SpacerV AA0F0V 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA7DividerV AA14_OpacityEffectV AA011_BackgroundP0V AA011StrokeShapeD0V AA16RoundedRectangleV AA06_ShapeD0V
- _symbolic _____y___________y_____yADy_____y_______________G_____y_____GG_____yAFGG_ADy_____yACy_____yACy________________y_____GtGG_ADy__________yAKGG_____tGG_____GtGG 7SwiftUI13_VariadicViewO4TreeV AA13_ZStackLayoutV AA05TupleD0V AA15ModifiedContentV AA011StrokeShapeD0V AA16RoundedRectangleV AA04FillL5StyleV AA05EmptyD0V AA011_BackgroundP8ModifierV AA5ColorV AA11_ClipEffectV AA6VStackV AA6HStackV 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV AA6SpacerV AA6ButtonV AA4TextV AA7DividerV AA011_ForegroundpS0V A2_31InformationalEDPTokenPaneFooterA4_LLV AA08_PaddingG0V
- _symbolic _____y___________y_____y_____yADyADyADy__________G_____y_____GGAHy_____SgGGAHy_____SgGG_Qo__AK_____yACy_____yACyADyADyADyAeJG_____yALGG_____G______tGG_ADyADyAUyACyAUyACyAVyACy______AUyACyAUyACyAE_AEtGG______SgtGGtGG_ADyA7______GSgtGG_A17_tGGA_G_____y_____y_____AL_____yA23_ALGGGGtGGSgtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA0D0PAAE10fontWeightyQrAA4FontV0J0VSgFQO AA15ModifiedContentV AA4TextV AA010_FixedSizeG0V AA30_EnvironmentKeyWritingModifierV AA0N9AlignmentO AA5ColorV AN AA0F0V AA6HStackV AA016_ForegroundStyleT0V AA08_PaddingG0V AA6SpacerV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA7DividerV AA14_OpacityEffectV AA011_BackgroundT0V AA011StrokeShapeD0V AA16RoundedRectangleV AA06_ShapeD0V
- _symbolic _____y___________y_____y_____yADyADyADy__________G_____y_____GGAHy_____SgGGAHy_____SgGG_Qo__AKtGG 7SwiftUI13_VariadicViewO4TreeV AA13_VStackLayoutV AA05TupleD0V AA0D0PAAE10fontWeightyQrAA4FontV0J0VSgFQO AA15ModifiedContentV AA4TextV AA010_FixedSizeG0V AA30_EnvironmentKeyWritingModifierV AA0N9AlignmentO AA5ColorV AN
- _symbolic _____y__________y_____GG 7SwiftUI15ModifiedContentV AA7DividerV AA24_ForegroundStyleModifierV AA5ColorV
- _symbolic _____y__________y__________y_____GGG 7SwiftUI19_ConditionalContentV 9CoreCDPUI23ServerViewRepresentableV AA08ModifiedD0V 06RemoteB011BuddyMLViewV AA30_EnvironmentKeyWritingModifierV AI14URLLoadingModeO
- _symbolic _____y__________y__________y_____GGGSg 7SwiftUI19_ConditionalContentV 9CoreCDPUI23ServerViewRepresentableV AA08ModifiedD0V 06RemoteB011BuddyMLViewV AA30_EnvironmentKeyWritingModifierV AI14URLLoadingModeO
- _symbolic _____y__________y__________y_____GG_G 7SwiftUI19_ConditionalContentV7StorageO 9CoreCDPUI23ServerViewRepresentableV AA08ModifiedD0V 06RemoteB011BuddyMLViewV AA30_EnvironmentKeyWritingModifierV AK14URLLoadingModeO
- _symbolic _____y_____yAAyAAyAAy__________G_____y_____GGAEy_____SgGGAEy_____SgGG_Qo__AH_____y_____y_____yASyAAyAAyAAyAbGG_____yAIGG_____G______tGG_AAyAAyARyASyARyASyATyASy______ARyASyARyASyAB_ABtGG______SgtGGtGG_AAyA5______GSgtGG_A15_tGGAYG_____y_____y_____AI_____yA21_AIGGGGtGGSgt 7SwiftUI4ViewPAAE10fontWeightyQrAA4FontV0E0VSgFQO AA15ModifiedContentV AA4TextV AA16_FixedSizeLayoutV AA30_EnvironmentKeyWritingModifierV AA0I9AlignmentO AA5ColorV AF AA6VStackV AA05TupleC0V AA6HStackV AA016_ForegroundStyleP0V AA08_PaddingL0V AA6SpacerV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA7DividerV AA14_OpacityEffectV AA011_BackgroundP0V AA011StrokeShapeC0V AA16RoundedRectangleV AA06_ShapeC0V
- _symbolic _____y_____yAAyAAyAAy__________G_____y_____GGAEy_____SgGGAEy_____SgGG_Qo__AHt 7SwiftUI4ViewPAAE10fontWeightyQrAA4FontV0E0VSgFQO AA15ModifiedContentV AA4TextV AA16_FixedSizeLayoutV AA30_EnvironmentKeyWritingModifierV AA0I9AlignmentO AA5ColorV AF
- _symbolic _____y_____yAAyABy______ACtGG______SgtGG 7SwiftUI6VStackV AA9TupleViewV AA4TextV AA7DividerV
- _symbolic _____y_____yAAy__________y_____GG_Qo_ACy_____SgGG 7SwiftUI15ModifiedContentV AA4ViewPAAE4boldyQrSbFQO AA4TextV AA30_EnvironmentKeyWritingModifierV AA0G9AlignmentO AA4FontV
- _symbolic _____y_____yAAy_____yAAy__________y_____GG_Qo_ACy_____SgGG_____G______Qo_ 7SwiftUI4ViewPAAE13textSelectionyQrqd__AA17TextSelectabilityRd__lFQO AA15ModifiedContentV AcAE4boldyQrSbFQO AA0F0V AA30_EnvironmentKeyWritingModifierV AA0F9AlignmentO AA4FontV AA16_FixedSizeLayoutV AA07EnabledfG0V
- _symbolic _____y_____yAAy_____yAAy_____y_____yAAy_____y_____y___________tGG_____GG_SSQo_AIG_Qo______G_ABy_____y_____AAy__________y_____GGGSgGQo______G 7SwiftUI15ModifiedContentV AA4ViewPAAE5sheet11isPresented9onDismiss7contentQrAA7BindingVySbG_yycSgqd__yctAaDRd__lFQO AeAE5alertAgIQrAL_AA5AlertVyXEtFQO AeAE15navigationTitleyQrqd__SyRd__lFQO AA06ScrollE0V AA6VStackV AA05TupleE0V 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV AX023macOSEDPTokenAndActionsX0AZLLV AA14_PaddingLayoutV AX21EDPBackgroundModifierAZLLV AA012_ConditionalD0V AX06ServerE13RepresentableV 06RemoteB011BuddyMLViewV AA30_EnvironmentKeyWritingModifierV A10_14URLLoadingModeO AA25_AppearanceActionModifierV
- _symbolic _____y_____yAAy_____y_____yAAy_____y_____y___________tGG_____GG_SSQo_AIG_Qo______G 7SwiftUI15ModifiedContentV AA4ViewPAAE5alert11isPresented7contentQrAA7BindingVySbG_AA5AlertVyXEtFQO AeAE15navigationTitleyQrqd__SyRd__lFQO AA06ScrollE0V AA6VStackV AA05TupleE0V 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV AU023macOSEDPTokenAndActionsU0AWLLV AA14_PaddingLayoutV AU21EDPBackgroundModifierAWLLV
- _symbolic _____y_____yABy_____y_____y_____yAByAByAByABy__________G_____y_____GGAHy_____SgGGAHy_____SgGG_Qo__AKtGG_____G_____GG 7SwiftUI10ScrollViewV AA15ModifiedContentV AA6VStackV AA05TupleD0V AA0D0PAAE10fontWeightyQrAA4FontV0J0VSgFQO AA4TextV AA16_FixedSizeLayoutV AA30_EnvironmentKeyWritingModifierV AA0L9AlignmentO AA5ColorV AN AA010_FlexFrameO0V AA08_PaddingO0V
- _symbolic _____y_____y_____ACG_____y_____GG 7SwiftUI15ModifiedContentV AA12ProgressViewV AA05EmptyF0V AA30_EnvironmentKeyWritingModifierV AA11ControlSizeO
- _symbolic _____y_____y_____ACG_____y_____GGSg 7SwiftUI15ModifiedContentV AA12ProgressViewV AA05EmptyF0V AA30_EnvironmentKeyWritingModifierV AA11ControlSizeO
- _symbolic _____y_____y_____G_____G 7SwiftUI10_ShapeViewV AA08_StrokedC0V AA16RoundedRectangleV AA04FillC5StyleV
- _symbolic _____y_____y_____G______Qo_ 7SwiftUI4ViewPAAE11buttonStyleyQrqd__AA015PrimitiveButtonE0Rd__lFQO AA0G0V AA4TextV AA017BorderedProminentgE0V
- _symbolic _____y_____y_____G______Qo_ 7SwiftUI4ViewPAAE11buttonStyleyQrqd__AA015PrimitiveButtonE0Rd__lFQO AA0G0V AA4TextV AA04LinkgE0V
- _symbolic _____y_____y_____G_____y_____GG 7SwiftUI15ModifiedContentV AA014_ViewModifier_D0V 9CoreCDPUI013EDPBackgroundF033_6052611572C31DAC65BD8C3D35A06425LLV AA016_BackgroundStyleF0V AA5ColorV
- _symbolic _____y_____y_____Sg___________Sg_____tGG 7SwiftUI6HStackV AA9TupleViewV 9CoreCDPUI18TertiaryLinkButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV AA6SpacerV AF09SecondaryJ0AHLLV AF07PrimaryJ0AHLLV
- _symbolic _____y_____y_____Sg_____y__________AGGGAH_G 7SwiftUI19_ConditionalContentV7StorageO AC 9CoreCDPUI16RemoteSecretViewV AA0d11UnavailableJ0V AA4TextV AA05EmptyJ0V
- _symbolic _____y_____y______ACtGG 7SwiftUI6VStackV AA9TupleViewV AA4TextV
- _symbolic _____y_____y______ACtGG______Sgt 7SwiftUI6VStackV AA9TupleViewV AA4TextV AA7DividerV
- _symbolic _____y_____y_______________G_____y_____GG 7SwiftUI15ModifiedContentV AA15StrokeShapeViewV AA16RoundedRectangleV AA04FillF5StyleV AA05EmptyG0V AA011_BackgroundK8ModifierV AA5ColorV
- _symbolic _____y_____y________________y_____GtGG 7SwiftUI6HStackV AA9TupleViewV 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV AA6SpacerV AA6ButtonV AA4TextV
- _symbolic _____y_____y________________y_____GtGG______y__________y_____GG_____t 7SwiftUI6HStackV AA9TupleViewV 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV AA6SpacerV AA6ButtonV AA4TextV AA15ModifiedContentV AA7DividerV AA24_ForegroundStyleModifierV AA5ColorV AF31InformationalEDPTokenPaneFooterAHLLV
- _symbolic _____y_____y___________tGG 7SwiftUI6VStackV AA9TupleViewV 9CoreCDPUI028CDPUIEDPRecoveryTokenSuccessE0V011MainContentE033_6FBB1AE9E5FD54EA80F2F0E1B78884CBLLV AF17SpinnerButtonTrayAJLLV
- _symbolic _____y_____y___________tGG 7SwiftUI6VStackV AA9TupleViewV 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV AF023macOSEDPTokenAndActionsJ0AHLLV
- _symbolic _____y_____y___________yAByADyABy______AEtGG______SgtGGtGG 7SwiftUI6HStackV AA9TupleViewV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA6VStackV AA4TextV AA7DividerV
- _symbolic _____y_____y___________yAByADyABy______AEtGG______SgtGGtGG______yAH_____GSgt 7SwiftUI6HStackV AA9TupleViewV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA6VStackV AA4TextV AA7DividerV AA15ModifiedContentV AA14_OpacityEffectV
- _symbolic _____y_____y___________yABy_____Sg___________Sg_____tGGtGG 7SwiftUI6VStackV AA9TupleViewV AA7DividerV AA6HStackV 9CoreCDPUI18TertiaryLinkButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV AA6SpacerV AJ09SecondaryL0ALLLV AJ07PrimaryL0ALLLV
- _symbolic _____y_____y___________yADyADy__________G_____G_____y_____AKGGADyADy__________G_____y_____GG_____tGG 7SwiftUI6VStackV AA9TupleViewV AA6SpacerV AA15ModifiedContentV AA5ImageV AA18_AspectRatioLayoutV AA06_FrameL0V AA25_ForegroundStyleModifier2V AA5ColorV AA4TextV AA08_PaddingL0V AA30_EnvironmentKeyWritingModifierV AA0R9AlignmentO 9CoreCDPUI16EDPTokenSubtitle33_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____y_____y___________y__________GtGG 7SwiftUI6VStackV AA9TupleViewV 9CoreCDPUI026CDPUIEDPRecoveryTokenIntroE0V011MainContentE033_82C295D389BF47E287ACBFD0E1EEB625LLV AA08ModifiedL0V AF16BottomButtonTrayV AA14_PaddingLayoutV
- _symbolic _____y_____y___________y_____yABy______ADy_____y_____AHG_____y_____GGSgADy_____y_____y_____G______Qo______ySbGGtGG_____GtGG 7SwiftUI6VStackV AA9TupleViewV AA7DividerV AA15ModifiedContentV AA6HStackV AA6SpacerV AA08ProgressE0V AA05EmptyE0V AA30_EnvironmentKeyWritingModifierV AA11ControlSizeO AA0E0PAAE11buttonStyleyQrqd__AA015PrimitiveButtonT0Rd__lFQO AA0V0V AA4TextV AA017BorderedProminentvT0V AA01_mn9TransformP0V AA06_FixedR6LayoutV
- _symbolic _____y_____y__________y__________y_____GGGSgG 7SwiftUI10ScrollViewV AA19_ConditionalContentV 9CoreCDPUI06ServerD13RepresentableV AA08ModifiedF0V 06RemoteB011BuddyMLViewV AA30_EnvironmentKeyWritingModifierV AK14URLLoadingModeO
- _symbolic _____y_____y_____yAAy_____y_____y___________tGG_____GG_SSQo_AIG 7SwiftUI15ModifiedContentV AA4ViewPAAE15navigationTitleyQrqd__SyRd__lFQO AA06ScrollE0V AA6VStackV AA05TupleE0V 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV AM023macOSEDPTokenAndActionsO0AOLLV AA14_PaddingLayoutV
- _symbolic _____y_____y_____yAByACy_____yACy______AByACyAByACy______AFtGG______SgtGGtGG_AAyAI_____GSgtGG_AStGG_____G 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA6HStackV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA4TextV AA7DividerV AA14_OpacityEffectV AA14_PaddingLayoutV
- _symbolic _____y_____y_____yABy______AAyAByAAyABy______AEtGG______SgtGGtGG______yAH_____GSgtGG 7SwiftUI6VStackV AA9TupleViewV AA6HStackV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA4TextV AA7DividerV AA15ModifiedContentV AA14_OpacityEffectV
- _symbolic _____y_____y_____yABy______AAyAByAAyABy______AEtGG______SgtGGtGG______yAH_____GSgtGG_ASt 7SwiftUI6VStackV AA9TupleViewV AA6HStackV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA4TextV AA7DividerV AA15ModifiedContentV AA14_OpacityEffectV
- _symbolic _____y_____y_____yABy_____yADyADy__________y_____GG_____y_____GG_____G______tGG_ADyADyAAyAByAAyAByACyABy______AAyAByAAyAByAE_AEtGG______SgtGGtGG_ADyAV_____GSgtGG_A4_tGGANG_____y_____y_____AK_____yA10_AKGGGGtGG 7SwiftUI6VStackV AA9TupleViewV AA6HStackV AA15ModifiedContentV AA4TextV AA30_EnvironmentKeyWritingModifierV AA0I9AlignmentO AA016_ForegroundStyleM0V AA5ColorV AA14_PaddingLayoutV AA6SpacerV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA7DividerV AA14_OpacityEffectV AA011_BackgroundM0V AA011StrokeShapeE0V AA16RoundedRectangleV AA06_ShapeE0V
- _symbolic _____y_____y_____yABy_____yADyADy__________y_____GG_____y_____GG_____G______tGG_ADyADyAAyAByAAyAByACyABy______AAyAByAAyAByAE_AEtGG______SgtGGtGG_ADyAV_____GSgtGG_A4_tGGANG_____y_____y_____AK_____yA10_AKGGGGtGGSg 7SwiftUI6VStackV AA9TupleViewV AA6HStackV AA15ModifiedContentV AA4TextV AA30_EnvironmentKeyWritingModifierV AA0I9AlignmentO AA016_ForegroundStyleM0V AA5ColorV AA14_PaddingLayoutV AA6SpacerV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA7DividerV AA14_OpacityEffectV AA011_BackgroundM0V AA011StrokeShapeE0V AA16RoundedRectangleV AA06_ShapeE0V
- _symbolic _____y_____y_____yACyACy__________y_____GG_____y_____GG_____G______tGG_ACyACy_____yAByARyAByAAyABy______ARyAByARyAByAD_ADtGG______SgtGGtGG_ACyAV_____GSgtGG_A4_tGGAMG_____y_____y_____AJ_____yA10_AJGGGGt 7SwiftUI6HStackV AA9TupleViewV AA15ModifiedContentV AA4TextV AA30_EnvironmentKeyWritingModifierV AA0H9AlignmentO AA016_ForegroundStyleL0V AA5ColorV AA14_PaddingLayoutV AA6SpacerV AA6VStackV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA7DividerV AA14_OpacityEffectV AA011_BackgroundL0V AA011StrokeShapeE0V AA16RoundedRectangleV AA06_ShapeE0V
- _symbolic _____y_____y_____yACy_____y_______________G_____y_____GG_____yAEGG_ACy_____yABy_____yABy________________y_____GtGG_ACy__________yAJGG_____tGG_____GtGG 7SwiftUI6ZStackV AA9TupleViewV AA15ModifiedContentV AA011StrokeShapeE0V AA16RoundedRectangleV AA04FillI5StyleV AA05EmptyE0V AA011_BackgroundM8ModifierV AA5ColorV AA11_ClipEffectV AA6VStackV AA6HStackV 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV AA6SpacerV AA6ButtonV AA4TextV AA7DividerV AA011_ForegroundmP0V AZ31InformationalEDPTokenPaneFooterA0_LLV AA14_PaddingLayoutV
- _symbolic _____y_____y_____y_____G_____G_____y_____GG 7SwiftUI15ModifiedContentV AA10_ShapeViewV AA08_StrokedE0V AA16RoundedRectangleV AA04FillE5StyleV AA19_BackgroundModifierV AA05EmptyF0V
- _symbolic _____y_____y_____y_____G______Qo______ySbGG 7SwiftUI15ModifiedContentV AA4ViewPAAE11buttonStyleyQrqd__AA015PrimitiveButtonG0Rd__lFQO AA0I0V AA4TextV AA017BorderedProminentiG0V AA32_EnvironmentKeyTransformModifierV
- _symbolic _____y_____y_____y______AAyAAyAAy__________G_____G_____y_____AKGGAAyAAy__________G_____y_____GG_____tGGAOG 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA6SpacerV AA5ImageV AA18_AspectRatioLayoutV AA06_FrameL0V AA25_ForegroundStyleModifier2V AA5ColorV AA4TextV AA08_PaddingL0V AA30_EnvironmentKeyWritingModifierV AA0R9AlignmentO 9CoreCDPUI16EDPTokenSubtitle33_6052611572C31DAC65BD8C3D35A06425LLV
- _symbolic _____y_____y_____y______AAy__________GtGG_____G 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV 9CoreCDPUI026CDPUIEDPRecoveryTokenIntroG0V04MaindG033_82C295D389BF47E287ACBFD0E1EEB625LLV AH16BottomButtonTrayV AA14_PaddingLayoutV AA25_AppearanceActionModifierV
- _symbolic _____y_____y_____y______AAy_____y_____AFG_____y_____GGSgAAy_____y_____y_____G______Qo______ySbGGtGG_____G 7SwiftUI15ModifiedContentV AA6HStackV AA9TupleViewV AA6SpacerV AA08ProgressG0V AA05EmptyG0V AA30_EnvironmentKeyWritingModifierV AA11ControlSizeO AA0G0PAAE11buttonStyleyQrqd__AA015PrimitiveButtonR0Rd__lFQO AA0T0V AA4TextV AA017BorderedProminenttR0V AA01_kl9TransformN0V AA06_FixedP6LayoutV
- _symbolic _____y_____y_____y___________tGG_____G 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV AH023macOSEDPTokenAndActionsL0AJLLV AA14_PaddingLayoutV
- _symbolic _____y_____y_____y_____yAAyAAyAAyAAy__________G_____y_____GGAGy_____SgGGAGy_____SgGG_Qo__AJtGG_____G 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA0G0PAAE10fontWeightyQrAA4FontV0I0VSgFQO AA4TextV AA16_FixedSizeLayoutV AA30_EnvironmentKeyWritingModifierV AA0K9AlignmentO AA5ColorV AL AA010_FlexFrameN0V
- _symbolic _____y_____y_____y_____yAAyAAyAAyAAy__________G_____y_____GGAGy_____SgGGAGy_____SgGG_Qo__AjByACy_____yACyAAyAAyAAyAdIG_____yAKGG_____G______tGG_AAyAAyAByACyAByACyATyACy______AByACyAByACyAD_ADtGG______SgtGGtGG_AAyA5______GSgtGG_A15_tGGAYG_____y_____y_____AK_____yA21_AKGGGGtGGSgtGG_____G 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA0G0PAAE10fontWeightyQrAA4FontV0I0VSgFQO AA4TextV AA16_FixedSizeLayoutV AA30_EnvironmentKeyWritingModifierV AA0K9AlignmentO AA5ColorV AL AA6HStackV AA016_ForegroundStyleR0V AA08_PaddingN0V AA6SpacerV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA7DividerV AA14_OpacityEffectV AA011_BackgroundR0V AA011StrokeShapeG0V AA16RoundedRectangleV AA06_ShapeG0V AA010_FlexFrameN0V
- _symbolic _____y_____y_____y_____yACyACyACy__________G_____y_____GGAGy_____SgGGAGy_____SgGG_Qo__AJtGG 7SwiftUI6VStackV AA9TupleViewV AA0E0PAAE10fontWeightyQrAA4FontV0G0VSgFQO AA15ModifiedContentV AA4TextV AA16_FixedSizeLayoutV AA30_EnvironmentKeyWritingModifierV AA0K9AlignmentO AA5ColorV AJ
- _symbolic _____y_____y_____y_____yACyACyACy__________G_____y_____GGAGy_____SgGGAGy_____SgGG_Qo__AjAyABy_____yAByACyACyACyAdIG_____yAKGG_____G______tGG_ACyACyAAyAByAAyAByATyABy______AAyAByAAyAByAD_ADtGG______SgtGGtGG_ACyA5______GSgtGG_A15_tGGAYG_____y_____y_____AK_____yA21_AKGGGGtGGSgtGG 7SwiftUI6VStackV AA9TupleViewV AA0E0PAAE10fontWeightyQrAA4FontV0G0VSgFQO AA15ModifiedContentV AA4TextV AA16_FixedSizeLayoutV AA30_EnvironmentKeyWritingModifierV AA0K9AlignmentO AA5ColorV AJ AA6HStackV AA016_ForegroundStyleR0V AA08_PaddingN0V AA6SpacerV 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV AA7DividerV AA14_OpacityEffectV AA011_BackgroundR0V AA011StrokeShapeE0V AA16RoundedRectangleV AA06_ShapeE0V
- _symbolic _____y_____y_____y_____yACy________________y_____GtGG_AAy__________y_____GG_____tGG_____G 7SwiftUI15ModifiedContentV AA6VStackV AA9TupleViewV AA6HStackV 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV AA6SpacerV AA6ButtonV AA4TextV AA7DividerV AA24_ForegroundStyleModifierV AA5ColorV AJ31InformationalEDPTokenPaneFooterALLLV AA14_PaddingLayoutV
- _symbolic _____y_____y_____y_____y___________tGG_____GG 7SwiftUI10ScrollViewV AA15ModifiedContentV AA6VStackV AA05TupleD0V 9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV AJ023macOSEDPTokenAndActionsM0ALLLV AA14_PaddingLayoutV
- _symbolic _____yyXlG s23_ContiguousArrayStorageC
- _symbolic yt
- _symbolic yyc
- _type_layout_string 9CoreCDPUI13PrimaryButton33_D4669C75ED90646D1AAA9D5A79F601B2LLV
- _type_layout_string 9CoreCDPUI16BottomButtonTrayV
- _type_layout_string 9CoreCDPUI16BottomButtonTrayV0D13ConfigurationV
- _type_layout_string 9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV
- _type_layout_string 9CoreCDPUI17SpinnerButtonTray33_6FBB1AE9E5FD54EA80F2F0E1B78884CBLLV
- _type_layout_string 9CoreCDPUI23ServerViewRepresentableV
- _type_layout_string 9CoreCDPUI30CDPUIEDPRecoveryTokenIntroViewV
- _type_layout_string 9CoreCDPUI32CDPUIEDPRecoveryTokenSuccessViewV
- _type_layout_string 9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV
- _type_layout_string So6CGSizeV
- block_copy_helper.13
- block_copy_helper.15
- block_copy_helper.18
- block_copy_helper.23
- block_descriptor.15
- block_descriptor.17
- block_descriptor.20
- block_descriptor.25
- block_destroy_helper.14
- block_destroy_helper.16
- block_destroy_helper.19
- block_destroy_helper.24
- get_witness_table 7SwiftUI10ScrollViewVyAA15ModifiedContentVyAEyAA6VStackVyAA05TupleD0VyAA0D0PAAE10fontWeightyQrAA4FontV0J0VSgFQOyAEyAEyAEyAEyAA4TextVAA16_FixedSizeLayoutVGAA30_EnvironmentKeyWritingModifierVyAA0L9AlignmentOGGAXyAA5ColorVSgGGAXyANSgGG_Qo__A0_tGGAA010_FlexFrameO0VGAA08_PaddingO0VGGAaJHPyHC.32
- get_witness_table 7SwiftUI15ModifiedContentVyAA014_ViewModifier_D0Vy9CoreCDPUI013EDPBackgroundF033_6052611572C31DAC65BD8C3D35A06425LLVGAA016_BackgroundStyleF0VyAA5ColorVGGAA0E0HPAjaQHPyHC_AoA0eF0HPyHCHC.57
- get_witness_table 7SwiftUI15ModifiedContentVyAA4TextVAA16_FixedSizeLayoutVGAA4ViewHPAeaIHPyHC_AgA0I8ModifierHPyHCHC.65
- get_witness_table 7SwiftUI15ModifiedContentVyAA4ViewPAAE5sheet11isPresented9onDismiss7contentQrAA7BindingVySbG_yycSgqd__yctAaDRd__lFQOyACyAeAE5alertAgIQrAL_AA5AlertVyXEtFQOyACyAeAE15navigationTitleyQrqd__SyRd__lFQOyAA06ScrollE0VyACyAA6VStackVyAA05TupleE0Vy9CoreCDPUI25InformationalEDPTokenPane33_6052611572C31DAC65BD8C3D35A06425LLV_AX023macOSEDPTokenAndActionsX0AZLLVtGGAA14_PaddingLayoutVGG_SSQo_A5_G_Qo_AX21EDPBackgroundModifierAZLLVG_ASyAA012_ConditionalD0VyAX06ServerE13RepresentableVACy06RemoteB011BuddyMLViewVAA30_EnvironmentKeyWritingModifierVyA18_14URLLoadingModeOGGGSgGQo_AA25_AppearanceActionModifierVGAaDHPqd0__AaDHD3_A30_HO_A32_AA0E8ModifierHPyHCHC.43
- get_witness_table 7SwiftUI15ModifiedContentVyAA6VStackVyAA9TupleViewVy9CoreCDPUI026CDPUIEDPRecoveryTokenIntroG0V04MaindG033_82C295D389BF47E287ACBFD0E1EEB625LLV_ACyAH16BottomButtonTrayVAA14_PaddingLayoutVGtGGAA25_AppearanceActionModifierVGAA0G0HPAtaXHPyHC_AvA0G8ModifierHPyHCHC.2
- get_witness_table 7SwiftUI15ModifiedContentVyACyAA4TextVAA30_EnvironmentKeyWritingModifierVyAA0E9AlignmentOGGAA16_FixedSizeLayoutVGAA4ViewHPAkaOHPAeaOHPyHC_AjA0nI0HPyHCHC_AmaPHPyHCHC.68
- get_witness_table 7SwiftUI15ModifiedContentVyACyAA6VStackVyAA9TupleViewVyAA0G0PAAE10fontWeightyQrAA4FontV0I0VSgFQOyACyACyACyACyAA4TextVAA16_FixedSizeLayoutVGAA30_EnvironmentKeyWritingModifierVyAA0K9AlignmentOGGAVyAA5ColorVSgGGAVyALSgGG_Qo__AzEyAGyAA6HStackVyAGyACyACyACyAqYGAA016_ForegroundStyleR0VyA0_GGAA08_PaddingN0VG_AA6SpacerVtGG_ACyACyAEyAGyAEyAGyA9_yAGy9CoreCDPUI8RowImage33_82C295D389BF47E287ACBFD0E1EEB625LLV_AEyAGyAEyAGyAQ_AQtGG_AA7DividerVSgtGGtGG_ACyA29_AA14_OpacityEffectVGSgtGG_A40_tGGA16_GAA011_BackgroundR0VyAA011StrokeShapeG0VyAA16RoundedRectangleVA0_AA06_ShapeG0VyA49_A0_GGGGtGGSgtGGAA010_FlexFrameN0VGA16_GAaHHPA63_AaHHPA60_AaHHPyHC_A62_AA0gR0HPyHCHC_A16_AAA65_HPyHCHC.20
- get_witness_table 7SwiftUI15ModifiedContentVyACyACyAA5ImageVAA18_AspectRatioLayoutVGAA06_FrameH0VGAA24_ForegroundStyleModifierVyAA017HierarchicalShapeK0VGGAA4ViewHPAkaRHPAhaRHPAeaRHPyHC_AgA0oL0HPyHCHC_AjaSHPyHCHC_ApaSHPyHCHC.21
- get_witness_table 7SwiftUI15ModifiedContentVyACyACyAA6VStackVyAA9TupleViewVyAA6SpacerV_ACyACyACyAA5ImageVAA18_AspectRatioLayoutVGAA06_FrameL0VGAA25_ForegroundStyleModifier2VyAA5ColorVAUGGACyACyAA4TextVAA08_PaddingL0VGAA30_EnvironmentKeyWritingModifierVyAA0R9AlignmentOGG9CoreCDPUI16EDPTokenSubtitle33_6052611572C31DAC65BD8C3D35A06425LLVtGGA_GA7_013EDPBackgroundW0A9_LLVGAA11_ClipEffectVyAA16RoundedRectangleVGGAA0G0HPA16_AAA23_HPA13_AAA23_HPA12_AAA23_HPyHC_A_AA0gW0HPyHCHC_A15_AAA24_HPyHCHC_A21_AAA24_HPyHCHC.59
- get_witness_table 7SwiftUI15NavigationStackVySay9CoreCDPUI11EscapeOfferOGAA4ViewPAAE21navigationDestination3for11destinationQrqd__m_qd_0_qd__ctSHRd__AaHRd_0_r0_lFQOyAA05EmptyI0V_AfA19_ConditionalContentVyAPyAD012RemoteSecretI0VSgAA0p11UnavailableI0VyAA4TextVA2NGGAXGQo_GAaHHPyHC.7
- get_witness_table 7SwiftUI6ButtonVyAA4TextVGAA4ViewHPyHC.29
- get_witness_table 7SwiftUI6VStackVyAA9TupleViewVy9CoreCDPUI028CDPUIEDPRecoveryTokenSuccessE0V011MainContentE033_6FBB1AE9E5FD54EA80F2F0E1B78884CBLLV_AF17SpinnerButtonTrayAJLLVtGGAA0E0HPyHC.7
- get_witness_table 7SwiftUI6VStackVyAA9TupleViewVyAA7DividerV_AA15ModifiedContentVyAA6HStackVyAEyAA6SpacerV_AIyAA08ProgressE0VyAA05EmptyE0VAQGAA30_EnvironmentKeyWritingModifierVyAA11ControlSizeOGGSgAIyAA0E0PAAE11buttonStyleyQrqd__AA015PrimitiveButtonT0Rd__lFQOyAA0V0VyAA4TextVG_AA017BorderedProminentvT0VQo_AA01_mn9TransformP0VySbGGtGGAA06_FixedR6LayoutVGtGGAaZHPyHC.31
- get_witness_table 7SwiftUI6VStackVyAA9TupleViewVyAA7DividerV_AA6HStackVyAEy9CoreCDPUI18TertiaryLinkButton33_D4669C75ED90646D1AAA9D5A79F601B2LLVSg_AA6SpacerVAJ09SecondaryL0ALLLVSgAJ07PrimaryL0ALLLVtGGtGGAA0E0HPyHC.26
- get_witness_table 7SwiftUI6ZStackVyAA9TupleViewVyAA15ModifiedContentVyAGyAA011StrokeShapeE0VyAA16RoundedRectangleVAA04FillI5StyleVAA05EmptyE0VGAA011_BackgroundM8ModifierVyAA5ColorVGGAA11_ClipEffectVyAKGG_AGyAA6VStackVyAEyAA6HStackVyAEy9CoreCDPUI17EDPFormattedToken33_6052611572C31DAC65BD8C3D35A06425LLV_AA6SpacerVAA6ButtonVyAA4TextVGtGG_AGyAA7DividerVAA011_ForegroundmP0VyATGGA3_31InformationalEDPTokenPaneFooterA5_LLVtGGAA14_PaddingLayoutVGtGGAA0E0HPyHC.58
- get_witness_table qd0__7SwiftUI4ViewHD3_AaBPAAE11buttonStyleyQrqd__AA015PrimitiveButtonE0Rd__lFQOyAA0G0VyAA4TextVG_AA017BorderedProminentgE0VQo_HO.28
- get_witness_table qd0__7SwiftUI4ViewHD3_AaBPAAE11buttonStyleyQrqd__AA015PrimitiveButtonE0Rd__lFQOyAA0G0VyAA4TextVG_AA04LinkgE0VQo_HO.30
- get_witness_table qd0__7SwiftUI4ViewHD3_AaBPAAE13textSelectionyQrqd__AA17TextSelectabilityRd__lFQOyAA15ModifiedContentVyAGyAcAE4boldyQrSbFQOyAGyAA0F0VAA30_EnvironmentKeyWritingModifierVyAA0F9AlignmentOGG_Qo_ALyAA4FontVSgGGAA16_FixedSizeLayoutVG_AA07EnabledfG0VQo_HO.67
- getiCloudAccountDetailsWebTabViewClass.softClass
- objectdestroy.18Tm
- objectdestroy.33Tm

```
