## FeedbackCore

> `/System/iOSSupport/System/Library/PrivateFrameworks/FeedbackCore.framework/Versions/A/FeedbackCore`

```diff

-191.0.0.0.0
-  __TEXT.__text: 0x1407d0
-  __TEXT.__auth_stubs: 0x2c70
-  __TEXT.__objc_methlist: 0xb548
-  __TEXT.__const: 0x2df4
-  __TEXT.__cstring: 0xc0f5
-  __TEXT.__oslogstring: 0xa106
-  __TEXT.__gcc_except_tab: 0x1bac
+191.6.0.0.0
+  __TEXT.__text: 0x142898
+  __TEXT.__auth_stubs: 0x2c60
+  __TEXT.__objc_methlist: 0xb5f8
+  __TEXT.__const: 0x3684
+  __TEXT.__cstring: 0xc415
+  __TEXT.__oslogstring: 0xa246
+  __TEXT.__gcc_except_tab: 0x1c7c
   __TEXT.__ustring: 0xe6
-  __TEXT.__constg_swiftt: 0x1d18
-  __TEXT.__swift5_typeref: 0x3d92
+  __TEXT.__constg_swiftt: 0x1cf0
+  __TEXT.__swift5_typeref: 0x3d60
   __TEXT.__swift5_builtin: 0xc8
-  __TEXT.__swift5_reflstr: 0xae2
+  __TEXT.__swift5_reflstr: 0xac2
   __TEXT.__swift5_fieldmd: 0xcfc
-  __TEXT.__swift5_assocty: 0x2b8
-  __TEXT.__swift5_proto: 0x15c
+  __TEXT.__swift5_assocty: 0x2a0
+  __TEXT.__swift5_proto: 0x158
   __TEXT.__swift5_types: 0x13c
-  __TEXT.__swift5_capture: 0xcb8
+  __TEXT.__swift5_capture: 0xcec
   __TEXT.__swift5_protos: 0x8
-  __TEXT.__unwind_info: 0x4b08
-  __TEXT.__eh_frame: 0x16c8
-  __TEXT.__objc_classname: 0x11c9
-  __TEXT.__objc_methname: 0x1cf71
-  __TEXT.__objc_methtype: 0x3dc2
-  __TEXT.__objc_stubs: 0x14b20
-  __DATA_CONST.__got: 0x11f8
-  __DATA_CONST.__const: 0x3f00
-  __DATA_CONST.__objc_classlist: 0x530
+  __TEXT.__unwind_info: 0x4b68
+  __TEXT.__eh_frame: 0x1590
+  __TEXT.__objc_classname: 0x11e1
+  __TEXT.__objc_methname: 0x1d093
+  __TEXT.__objc_methtype: 0x3dc8
+  __TEXT.__objc_stubs: 0x14be0
+  __DATA_CONST.__got: 0x11a8
+  __DATA_CONST.__const: 0x3f88
+  __DATA_CONST.__objc_classlist: 0x538
   __DATA_CONST.__objc_catlist: 0xc0
   __DATA_CONST.__objc_protolist: 0x238
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x74f0
+  __DATA_CONST.__objc_selrefs: 0x7530
   __DATA_CONST.__objc_protorefs: 0x98
   __DATA_CONST.__objc_superrefs: 0x288
   __DATA_CONST.__objc_arraydata: 0x4d0
-  __AUTH_CONST.__auth_got: 0x1648
-  __AUTH_CONST.__auth_ptr: 0x8a0
-  __AUTH_CONST.__const: 0x45d0
-  __AUTH_CONST.__cfstring: 0x8de0
-  __AUTH_CONST.__objc_const: 0x1d508
+  __AUTH_CONST.__auth_got: 0x1640
+  __AUTH_CONST.__auth_ptr: 0x880
+  __AUTH_CONST.__const: 0x4700
+  __AUTH_CONST.__cfstring: 0x8ec0
+  __AUTH_CONST.__objc_const: 0x1d598
   __AUTH_CONST.__objc_intobj: 0x2e8
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_arrayobj: 0x498
-  __AUTH.__objc_data: 0x4e08
+  __AUTH.__objc_data: 0x4e58
   __AUTH.__data: 0xd50
-  __DATA.__objc_ivar: 0x704
-  __DATA.__data: 0x2cf0
+  __DATA.__objc_ivar: 0x700
+  __DATA.__data: 0x2ce0
   __DATA.__objc_stublist: 0x8
-  __DATA.__bss: 0x3058
+  __DATA.__bss: 0x2ff8
   __DATA.__common: 0x158
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: D2C3B2A4-6C0A-3353-A3C1-67A6C129F217
-  Functions: 7269
-  Symbols:   11447
+  UUID: 91D48F5F-F58C-3538-B41C-2287A7A94213
+  Functions: 7304
+  Symbols:   11508
   CStrings:  0
 
Symbols:
+ +[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]
+ +[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:].cold.1
+ +[FBKDEDHelper _getSessionWithIdentifier:configuration:device:filerForm:getDetails:shouldGetSessionStatus:completion:]
+ +[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:filerForm:shouldGetDetails:shouldGetSessionStatus:completion:]
+ +[FBKDEDHelper fetchDETextDataWithFilerForm:fromSession:configuration:completion:]
+ +[FBKDEDHelper fetchDETextDataWithFilerForm:fromSession:configuration:completion:].cold.1
+ +[FBKPresubmissionConsent entityName]
+ +[FBKPresubmissionConsent uniquingKey]
+ -[FBKBugForm hasPresubmissionConsent]
+ -[FBKBugForm presubmissionConsentID]
+ -[FBKBugForm presubmissionConsentText]
+ -[FBKBugFormTableViewController beginSubmission:]
+ -[FBKBugFormTableViewController checkAnnotatedContentConsent:hasShownPresubmissionConsent:andContinue:]
+ -[FBKBugFormTableViewController checkDeviceConnectivity:andContinue:]
+ -[FBKBugFormTableViewController checkMissingFiles:andContinue:]
+ -[FBKBugFormTableViewController checkPresubmissionLegalText:presentedDEConsent:andContinue:]
+ -[FBKBugFormTableViewController showMissingAnswersWithResult:sender:andContinue:]
+ -[FBKBugFormTableViewController validateAnswersAndPrepareForSubmission]
+ -[FBKData recordConsentResponseForConsent:completion:]
+ -[FBKFormResponse allFileMatchers]
+ -[FBKInstalledApp isIWorkApp].cold.1
+ -[FBKPresubmissionConsent setPropertiesFromJSONObject:]
+ -[FBKPresubmissionConsent setPropertiesFromJSONObject:].cold.1
+ -[FBKSeedPortalAPI appleConnectAuthParamsURL]
+ -[FBKSeedPortalAPI getAppleConnectAuthParamsWithSuccess:error:]
+ -[FBKSeedPortalAPI respondToConsent:success:error:]
+ -[FBKUser addSignedConsentWithID:]
+ -[FBKUser hasSignedConsentWithID:]
+ -[FBKUser hasSignedConsentWithID:].cold.1
+ -[FBKUser userDefaultsKeyForConsentID:]
+ GCC_except_table104
+ GCC_except_table105
+ GCC_except_table108
+ GCC_except_table111
+ GCC_except_table115
+ GCC_except_table123
+ GCC_except_table129
+ GCC_except_table144
+ GCC_except_table149
+ GCC_except_table188
+ GCC_except_table282
+ GCC_except_table286
+ GCC_except_table287
+ GCC_except_table29
+ GCC_except_table344
+ GCC_except_table388
+ GCC_except_table393
+ GCC_except_table396
+ GCC_except_table397
+ GCC_except_table406
+ GCC_except_table54
+ GCC_except_table55
+ GCC_except_table60
+ GCC_except_table64
+ GCC_except_table68
+ GCC_except_table69
+ GCC_except_table79
+ GCC_except_table86
+ GCC_except_table90
+ GCC_except_table99
+ _FBKUnauthConsentKeyPrefix
+ _OBJC_CLASS_$_FBKPresubmissionConsent
+ _OBJC_METACLASS_$_FBKPresubmissionConsent
+ __118+[FBKDEDHelper _getSessionWithIdentifier:configuration:device:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.103
+ __118+[FBKDEDHelper _getSessionWithIdentifier:configuration:device:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.103.cold.1
+ __118+[FBKDEDHelper _getSessionWithIdentifier:configuration:device:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.cold.1
+ __121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.106
+ __121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.106.cold.1
+ __121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.110
+ __121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.111
+ __121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.111.cold.1
+ __121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.111.cold.2
+ __121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.115
+ __121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke.115.cold.1
+ __121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke_2.cold.1
+ __141+[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:filerForm:shouldGetDetails:shouldGetSessionStatus:completion:]_block_invoke.100
+ __141+[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:filerForm:shouldGetDetails:shouldGetSessionStatus:completion:]_block_invoke.cold.1
+ __39-[FBKBugFormTableViewController submit]_block_invoke.255
+ __39-[FBKBugFormTableViewController submit]_block_invoke.255.cold.1
+ __39-[FBKBugFormTableViewController submit]_block_invoke.262
+ __39-[FBKBugFormTableViewController submit]_block_invoke.264
+ __42-[FBKBugFormTableViewController legalText]_block_invoke.297
+ __54-[FBKData recordConsentResponseForConsent:completion:]_block_invoke.308
+ __54-[FBKData recordConsentResponseForConsent:completion:]_block_invoke_5.cold.1
+ __61-[FBKSeedPortalAPI getFormResponseStubWithID:withCompletion:]_block_invoke.241
+ __61-[FBKSeedPortalAPI updateContentItemsForTeam:withCompletion:]_block_invoke.203
+ __61-[FBKSeedPortalAPI updateContentItemsForTeam:withCompletion:]_block_invoke.203.cold.1
+ __63-[FBKBugFormTableViewController checkMissingFiles:andContinue:]_block_invoke.239
+ __63-[FBKBugFormTableViewController checkMissingFiles:andContinue:]_block_invoke_2.240
+ __63-[FBKBugFormTableViewController checkMissingFiles:andContinue:]_block_invoke_2.240.cold.1
+ __63-[FBKBugFormTableViewController checkMissingFiles:andContinue:]_block_invoke_2.240.cold.2
+ __67-[FBKData beginSubmissionForFormResponse:withCollector:completion:]_block_invoke.344
+ __67-[FBKData beginSubmissionForFormResponse:withCollector:completion:]_block_invoke_2.345
+ __67-[FBKData markFormResponseComplete:withFiles:collector:completion:]_block_invoke.352
+ __67-[FBKData markFormResponseComplete:withFiles:collector:completion:]_block_invoke.356
+ __67-[FBKData markFormResponseComplete:withFiles:collector:completion:]_block_invoke_2.353
+ __67-[FBKData markFormResponseComplete:withFiles:collector:completion:]_block_invoke_2.357
+ __67-[FBKSeedPortalAPI fetchAnnouncementForContentItem:withCompletion:]_block_invoke.253
+ __68-[FBKData beginFileSubmissionForFilerForm:withCollector:completion:]_block_invoke.350
+ __68-[FBKData beginFileSubmissionForFilerForm:withCollector:completion:]_block_invoke.350.cold.1
+ __68-[FBKSeedPortalAPI getFileDownloadURLForFilePromiseUUID:completion:]_block_invoke.271
+ __69-[FBKBugFormTableViewController checkDeviceConnectivity:andContinue:]_block_invoke.221
+ __69-[FBKBugFormTableViewController checkDeviceConnectivity:andContinue:]_block_invoke.225
+ __69-[FBKBugFormTableViewController checkDeviceConnectivity:andContinue:]_block_invoke.229
+ __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.175
+ __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.175.cold.1
+ __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.175.cold.2
+ __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.175.cold.3
+ __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.178
+ __75-[FBKBugFormTableViewController alertControllerForDismissWithLaunchAction:]_block_invoke.314
+ __75-[FBKBugFormTableViewController alertControllerForDismissWithLaunchAction:]_block_invoke.316
+ __78+[FBKDEDHelper reconnectBugSessionWithIdentifier:deviceIdentifier:completion:]_block_invoke.117
+ __79-[FBKSeedPortalAPI createFormResponseForBugForm:inTeam:appToken:success:error:]_block_invoke.224
+ __81+[FBKDEDHelper completeEnhancedLoggingWithFollowup:devicesController:completion:]_block_invoke.125
+ __81+[FBKDEDHelper completeEnhancedLoggingWithFollowup:devicesController:completion:]_block_invoke.128
+ __82+[FBKDEDHelper fetchDETextDataWithFilerForm:fromSession:configuration:completion:]_block_invoke.121
+ __82+[FBKDEDHelper fetchDETextDataWithFilerForm:fromSession:configuration:completion:]_block_invoke.121.cold.1
+ __82+[FBKDEDHelper fetchDETextDataWithFilerForm:fromSession:configuration:completion:]_block_invoke_2.cold.1
+ __82+[FBKDEDHelper fetchDETextDataWithFilerForm:fromSession:configuration:completion:]_block_invoke_2.cold.2
+ __87-[FBKData beginSubmissionForFollowup:withResponses:didOptOut:withCollector:completion:]_block_invoke.359
+ __87-[FBKSeedPortalAPI fetchBugFormWithID:forTeamID:requestPlugIns:appToken:success:error:]_block_invoke.216
+ __OBJC_$_CLASS_METHODS_FBKPresubmissionConsent
+ __OBJC_$_INSTANCE_METHODS_FBKPresubmissionConsent
+ __OBJC_$_PROP_LIST_FBKPresubmissionConsent
+ __OBJC_CLASS_RO_$_FBKPresubmissionConsent
+ __OBJC_METACLASS_RO_$_FBKPresubmissionConsent
+ ___103-[FBKBugFormTableViewController checkAnnotatedContentConsent:hasShownPresubmissionConsent:andContinue:]_block_invoke
+ ___103-[FBKBugFormTableViewController checkAnnotatedContentConsent:hasShownPresubmissionConsent:andContinue:]_block_invoke_2
+ ___118+[FBKDEDHelper _getSessionWithIdentifier:configuration:device:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke
+ ___121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke
+ ___121+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:]_block_invoke_2
+ ___141+[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:filerForm:shouldGetDetails:shouldGetSessionStatus:completion:]_block_invoke
+ ___141+[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:filerForm:shouldGetDetails:shouldGetSessionStatus:completion:]_block_invoke_2
+ ___29-[FBKInstalledApp isIWorkApp]_block_invoke
+ ___49-[FBKBugFormTableViewController beginSubmission:]_block_invoke
+ ___49-[FBKBugFormTableViewController beginSubmission:]_block_invoke_2
+ ___49-[FBKBugFormTableViewController beginSubmission:]_block_invoke_3
+ ___49-[FBKBugFormTableViewController beginSubmission:]_block_invoke_4
+ ___49-[FBKBugFormTableViewController beginSubmission:]_block_invoke_5
+ ___49-[FBKBugFormTableViewController beginSubmission:]_block_invoke_6
+ ___51-[FBKSeedPortalAPI respondToConsent:success:error:]_block_invoke
+ ___54-[FBKData recordConsentResponseForConsent:completion:]_block_invoke
+ ___54-[FBKData recordConsentResponseForConsent:completion:]_block_invoke_2
+ ___54-[FBKData recordConsentResponseForConsent:completion:]_block_invoke_3
+ ___54-[FBKData recordConsentResponseForConsent:completion:]_block_invoke_4
+ ___54-[FBKData recordConsentResponseForConsent:completion:]_block_invoke_5
+ ___63-[FBKBugFormTableViewController checkMissingFiles:andContinue:]_block_invoke
+ ___63-[FBKBugFormTableViewController checkMissingFiles:andContinue:]_block_invoke_2
+ ___63-[FBKBugFormTableViewController checkMissingFiles:andContinue:]_block_invoke_3
+ ___63-[FBKSeedPortalAPI getAppleConnectAuthParamsWithSuccess:error:]_block_invoke
+ ___69-[FBKBugFormTableViewController checkDeviceConnectivity:andContinue:]_block_invoke
+ ___82+[FBKDEDHelper fetchDETextDataWithFilerForm:fromSession:configuration:completion:]_block_invoke
+ ___82+[FBKDEDHelper fetchDETextDataWithFilerForm:fromSession:configuration:completion:]_block_invoke_2
+ ___92-[FBKBugFormTableViewController checkPresubmissionLegalText:presentedDEConsent:andContinue:]_block_invoke
+ ___92-[FBKBugFormTableViewController checkPresubmissionLegalText:presentedDEConsent:andContinue:]_block_invoke_2
+ ___92-[FBKBugFormTableViewController checkPresubmissionLegalText:presentedDEConsent:andContinue:]_block_invoke_3
+ ___block_descriptor_121_e8_32s40s48s56s64s72bs80r88r96r104r112r_e5_v8?0ls32l8s72l8s40l8s48l8s56l8r80l8r88l8r96l8s64l8r104l8r112l8
+ ___block_descriptor_145_e8_32s40s48s56s64s72s80bs88r96r104r112r120r128r_e17_v16?0"NSArray"8lr88l8s32l8s40l8r96l8r104l8s48l8s56l8s64l8s80l8s72l8r112l8r120l8r128l8
+ ___block_descriptor_154_e8_32s40s48s56s64s72bs80r88r96r104r112r120r128r136r_e35_v24?0"DEDBugSession"8"NSError"16lr80l8s32l8s40l8r88l8r96l8s48l8r104l8s72l8s56l8r112l8r120l8r128l8s64l8r136l8
+ ___block_descriptor_162_e8_32s40s48s56s64s72bs80r88r96r104r112r120r128r136r_e5_v8?0ls32l8s40l8s48l8r80l8s56l8r88l8r96l8r104l8s72l8r112l8r120l8r128l8s64l8r136l8
+ ___block_descriptor_40_e8_32w_e8_v12?0B8lw32l8
+ ___block_descriptor_48_e8_32s40w_e8_v12?0B8lw40l8s32l8
+ ___block_descriptor_56_e8_32s40bs48w_e23_v16?0"UIAlertAction"8ls32l8w48l8s40l8
+ ___block_descriptor_72_e8_32s40s48bs56r64r_e27_v24?0"NSSet"8"NSError"16ls32l8s40l8r56l8r64l8s48l8
+ ___block_descriptor_73_e8_32s40bs_e18_v16?0"NSString"8ls32l8s40l8
+ ___block_descriptor_82_e8_32s40s48s56bs_e48_v24?0"DEDBugSessionConfiguration"8"NSError"16ls56l8s32l8s40l8s48l8
+ ___block_descriptor_82_e8_32s40s48s56s64bs_e24_v16?0"NSNotification"8ls32l8s40l8s64l8s48l8s56l8
+ ___block_descriptor_90_e8_32s40s48s56s64bs72w_e19_v16?0"DEDDevice"8lw72l8s32l8s40l8s48l8s64l8s56l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.122
+ __block_literal_global.124
+ __block_literal_global.131
+ __block_literal_global.168
+ __block_literal_global.258
+ __block_literal_global.265
+ __block_literal_global.284
+ __block_literal_global.295
+ __block_literal_global.299
+ __block_literal_global.307
+ __block_literal_global.318
+ __block_literal_global.348
+ __block_literal_global.372
+ __block_literal_global.644
+ __block_literal_global.79
+ __block_literal_global.82
+ __block_literal_global.95
+ _objc_msgSend$_getSessionWithIdentifier:configuration:dedDevice:filerForm:getDetails:shouldGetSessionStatus:completion:
+ _objc_msgSend$_getSessionWithIdentifier:configuration:device:filerForm:getDetails:shouldGetSessionStatus:completion:
+ _objc_msgSend$_startSessionByFirstPairingWithConfig:device:grouped:identifier:filerForm:shouldGetDetails:shouldGetSessionStatus:completion:
+ _objc_msgSend$addSignedConsentWithID:
+ _objc_msgSend$allFileMatchers
+ _objc_msgSend$appleConnectAuthParamsURL
+ _objc_msgSend$beginSubmission:
+ _objc_msgSend$checkAnnotatedContentConsent:hasShownPresubmissionConsent:andContinue:
+ _objc_msgSend$checkDEConsent:continueHandler:
+ _objc_msgSend$checkDeviceConnectivity:andContinue:
+ _objc_msgSend$checkMissingFiles:andContinue:
+ _objc_msgSend$checkPresubmissionLegalText:presentedDEConsent:andContinue:
+ _objc_msgSend$fetchDETextDataWithFilerForm:fromSession:configuration:completion:
+ _objc_msgSend$hasPresubmissionConsent
+ _objc_msgSend$hasSignedConsentWithID:
+ _objc_msgSend$presubmissionConsent
+ _objc_msgSend$presubmissionConsentID
+ _objc_msgSend$presubmissionConsentText
+ _objc_msgSend$recordConsentResponseForConsent:completion:
+ _objc_msgSend$respondToConsent:success:error:
+ _objc_msgSend$setPresubmissionConsent:
+ _objc_msgSend$setSignedConsents:
+ _objc_msgSend$showMissingAnswersWithResult:sender:andContinue:
+ _objc_msgSend$signedConsents
+ _objc_msgSend$userDefaultsKeyForConsentID:
+ _objc_msgSend$validateAnswersAndPrepareForSubmission
+ _swift_release_n
+ _symbolic So13UIAlertActionCIegg_Sg
+ _symbolic So29FBKBugFormTableViewControllerCSgXw
+ _symbolic _____ 12FeedbackCore26FBKDEConsentAlertPresenterV
+ block_copy_helper.1
+ block_copy_helper.15
+ block_copy_helper.18
+ block_descriptor.17
+ block_descriptor.20
+ block_descriptor.3
+ block_destroy_helper.16
+ block_destroy_helper.19
+ block_destroy_helper.2
+ isIWorkApp._iWorkApps
+ isIWorkApp.onceToken
+ legalText.onceToken.296
- +[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]
- +[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:].cold.1
- +[FBKDEDHelper _getSessionWithIdentifier:configuration:device:getDetails:shouldGetSessionStatus:completion:]
- +[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:shouldGetDetails:shouldGetSessionStatus:completion:]
- +[FBKDEDHelper fetchTextDataOnMatcherPredicates:fromSession:completion:]
- +[FBKDEDHelper fetchTextDataOnMatcherPredicates:fromSession:completion:].cold.1
- -[FBKBugFormTableViewController beginPresubmissionCheck:]
- -[FBKBugFormTableViewController checkEnhancedLoggingAndSubmit]
- -[FBKBugFormTableViewController checkExplicitConfirmationAndSubmit]
- -[FBKBugFormTableViewController checkLegalAndSubmit]
- -[FBKBugFormTableViewController isSubmissionPendingOnEnhancedLogging]
- -[FBKBugFormTableViewController setIsSubmissionPendingOnEnhancedLogging:]
- -[FBKDECollector fetchTextDataOnMatcherPredicates:completion:]
- -[FBKDECollector fetchTextDataOnMatcherPredicates:completion:].cold.1
- -[FBKSeedPortalAPI appleConnectEnvironment]
- GCC_except_table106
- GCC_except_table114
- GCC_except_table117
- GCC_except_table118
- GCC_except_table121
- GCC_except_table134
- GCC_except_table145
- GCC_except_table178
- GCC_except_table273
- GCC_except_table275
- GCC_except_table279
- GCC_except_table336
- GCC_except_table381
- GCC_except_table386
- GCC_except_table389
- GCC_except_table390
- GCC_except_table399
- GCC_except_table45
- GCC_except_table52
- GCC_except_table53
- GCC_except_table57
- GCC_except_table58
- GCC_except_table65
- GCC_except_table78
- GCC_except_table81
- OBJC_IVAR_$_FBKBugFormTableViewController._isSubmissionPendingOnEnhancedLogging
- _NSHTTPCookieDiscard
- _NSHTTPCookieDomain
- _NSHTTPCookieExpires
- _NSHTTPCookieName
- _NSHTTPCookiePath
- _NSHTTPCookieSecure
- _NSHTTPCookieValue
- _OBJC_CLASS_$_NSHTTPCookie
- __108+[FBKDEDHelper _getSessionWithIdentifier:configuration:device:getDetails:shouldGetSessionStatus:completion:]_block_invoke.103
- __108+[FBKDEDHelper _getSessionWithIdentifier:configuration:device:getDetails:shouldGetSessionStatus:completion:]_block_invoke.103.cold.1
- __108+[FBKDEDHelper _getSessionWithIdentifier:configuration:device:getDetails:shouldGetSessionStatus:completion:]_block_invoke.cold.1
- __111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke.106
- __111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke.106.cold.1
- __111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke.110
- __111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke.110.cold.1
- __111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke.110.cold.2
- __111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke.114
- __111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke.114.cold.1
- __111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke_2.cold.1
- __131+[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:shouldGetDetails:shouldGetSessionStatus:completion:]_block_invoke.100
- __131+[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:shouldGetDetails:shouldGetSessionStatus:completion:]_block_invoke.cold.1
- __39-[FBKBugFormTableViewController submit]_block_invoke.269
- __39-[FBKBugFormTableViewController submit]_block_invoke.269.cold.1
- __39-[FBKBugFormTableViewController submit]_block_invoke.276
- __39-[FBKBugFormTableViewController submit]_block_invoke.278
- __42-[FBKBugFormTableViewController legalText]_block_invoke.311
- __57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke.221
- __57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke.225
- __57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke.229
- __57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke.236
- __57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke.240
- __57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke_2.241
- __57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke_2.241.cold.1
- __57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke_2.241.cold.2
- __61-[FBKSeedPortalAPI getFormResponseStubWithID:withCompletion:]_block_invoke.245
- __61-[FBKSeedPortalAPI updateContentItemsForTeam:withCompletion:]_block_invoke.207
- __61-[FBKSeedPortalAPI updateContentItemsForTeam:withCompletion:]_block_invoke.207.cold.1
- __67-[FBKData beginSubmissionForFormResponse:withCollector:completion:]_block_invoke.343
- __67-[FBKData beginSubmissionForFormResponse:withCollector:completion:]_block_invoke_2.344
- __67-[FBKData markFormResponseComplete:withFiles:collector:completion:]_block_invoke.350
- __67-[FBKData markFormResponseComplete:withFiles:collector:completion:]_block_invoke.355
- __67-[FBKData markFormResponseComplete:withFiles:collector:completion:]_block_invoke_2.352
- __67-[FBKData markFormResponseComplete:withFiles:collector:completion:]_block_invoke_2.356
- __67-[FBKSeedPortalAPI fetchAnnouncementForContentItem:withCompletion:]_block_invoke.257
- __68-[FBKData beginFileSubmissionForFilerForm:withCollector:completion:]_block_invoke.349
- __68-[FBKData beginFileSubmissionForFilerForm:withCollector:completion:]_block_invoke.349.cold.1
- __68-[FBKSeedPortalAPI getFileDownloadURLForFilePromiseUUID:completion:]_block_invoke.275
- __72+[FBKDEDHelper fetchTextDataOnMatcherPredicates:fromSession:completion:]_block_invoke_4.cold.1
- __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.180
- __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.180.cold.1
- __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.180.cold.2
- __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.180.cold.3
- __73-[FBKSeedPortalAPI updateFormItemsForUser:inTeam:formTat:withCompletion:]_block_invoke.183
- __75-[FBKBugFormTableViewController alertControllerForDismissWithLaunchAction:]_block_invoke.328
- __75-[FBKBugFormTableViewController alertControllerForDismissWithLaunchAction:]_block_invoke.330
- __78+[FBKDEDHelper reconnectBugSessionWithIdentifier:deviceIdentifier:completion:]_block_invoke.116
- __79-[FBKSeedPortalAPI createFormResponseForBugForm:inTeam:appToken:success:error:]_block_invoke.228
- __81+[FBKDEDHelper completeEnhancedLoggingWithFollowup:devicesController:completion:]_block_invoke.124
- __81+[FBKDEDHelper completeEnhancedLoggingWithFollowup:devicesController:completion:]_block_invoke.127
- __87-[FBKData beginSubmissionForFollowup:withResponses:didOptOut:withCollector:completion:]_block_invoke.357
- __87-[FBKSeedPortalAPI fetchBugFormWithID:forTeamID:requestPlugIns:appToken:success:error:]_block_invoke.220
- ___108+[FBKDEDHelper _getSessionWithIdentifier:configuration:device:getDetails:shouldGetSessionStatus:completion:]_block_invoke
- ___111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke
- ___111+[FBKDEDHelper _getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:]_block_invoke_2
- ___131+[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:shouldGetDetails:shouldGetSessionStatus:completion:]_block_invoke
- ___131+[FBKDEDHelper _startSessionByFirstPairingWithConfig:device:grouped:identifier:shouldGetDetails:shouldGetSessionStatus:completion:]_block_invoke_2
- ___52-[FBKBugFormTableViewController checkLegalAndSubmit]_block_invoke
- ___52-[FBKBugFormTableViewController checkLegalAndSubmit]_block_invoke_2
- ___57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke
- ___57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke_2
- ___57-[FBKBugFormTableViewController beginPresubmissionCheck:]_block_invoke_3
- ___67-[FBKBugFormTableViewController checkExplicitConfirmationAndSubmit]_block_invoke
- ___67-[FBKBugFormTableViewController checkExplicitConfirmationAndSubmit]_block_invoke_2
- ___72+[FBKDEDHelper fetchTextDataOnMatcherPredicates:fromSession:completion:]_block_invoke
- ___72+[FBKDEDHelper fetchTextDataOnMatcherPredicates:fromSession:completion:]_block_invoke_2
- ___72+[FBKDEDHelper fetchTextDataOnMatcherPredicates:fromSession:completion:]_block_invoke_3
- ___72+[FBKDEDHelper fetchTextDataOnMatcherPredicates:fromSession:completion:]_block_invoke_4
- ___block_descriptor_129_e8_32s40s48s56s64s72bs80r88r96r104r112r120r_e17_v16?0"NSArray"8lr80l8s32l8s40l8r88l8r96l8s72l8s48l8s56l8s64l8r104l8r112l8r120l8
- ___block_descriptor_138_e8_32s40s48s56s64bs72r80r88r96r104r112r120r128r_e35_v24?0"DEDBugSession"8"NSError"16lr72l8s32l8s40l8r80l8r88l8s48l8r96l8s64l8s56l8r104l8r112l8r120l8r128l8
- ___block_descriptor_146_e8_32s40s48s56s64bs72r80r88r96r104r112r120r128r_e5_v8?0ls32l8s40l8s48l8r72l8s56l8r80l8r88l8r96l8s64l8r104l8r112l8r120l8r128l8
- ___block_descriptor_40_e8_32s_e22_B16?0"DEDExtension"8ls32l8
- ___block_descriptor_64_e8_32s40bs48r56r_e15_v16?0"NSSet"8lr48l8r56l8s32l8s40l8
- ___block_descriptor_72_e8_32s40bs_e18_v16?0"NSString"8ls32l8s40l8
- ___block_descriptor_74_e8_32s40s48bs_e48_v24?0"DEDBugSessionConfiguration"8"NSError"16ls48l8s32l8s40l8
- ___block_descriptor_74_e8_32s40s48s56bs_e24_v16?0"NSNotification"8ls32l8s40l8s56l8s48l8
- ___block_descriptor_82_e8_32s40s48s56bs64w_e19_v16?0"DEDDevice"8lw64l8s32l8s40l8s56l8s48l8
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.117
- __block_literal_global.119
- __block_literal_global.123
- __block_literal_global.130
- __block_literal_global.252
- __block_literal_global.255
- __block_literal_global.274
- __block_literal_global.304
- __block_literal_global.309
- __block_literal_global.313
- __block_literal_global.332
- __block_literal_global.347
- __block_literal_global.371
- __block_literal_global.642
- __block_literal_global.76
- __block_literal_global.90
- _associated conformance 12FeedbackCore14FBKLoadingViewV7SwiftUI0D0AA4BodyAdEP_AdE
- _objc_msgSend$_getSessionWithIdentifier:configuration:dedDevice:getDetails:shouldGetSessionStatus:completion:
- _objc_msgSend$_getSessionWithIdentifier:configuration:device:getDetails:shouldGetSessionStatus:completion:
- _objc_msgSend$_startSessionByFirstPairingWithConfig:device:grouped:identifier:shouldGetDetails:shouldGetSessionStatus:completion:
- _objc_msgSend$appleConnectEnvironment
- _objc_msgSend$arrayWithObjects:
- _objc_msgSend$beginPresubmissionCheck:
- _objc_msgSend$checkEnhancedLoggingAndSubmit
- _objc_msgSend$checkExplicitConfirmationAndSubmit
- _objc_msgSend$checkLegalAndSubmit
- _objc_msgSend$cookieWithProperties:
- _objc_msgSend$fetchTextDataOnMatcherPredicates:fromSession:completion:
- _objc_msgSend$isSubmissionPendingOnEnhancedLogging
- _objc_msgSend$localizedDataCollectedExplanation
- _objc_msgSend$localizedDataCollectedSummary
- _objc_msgSend$requestHeaderFieldsWithCookies:
- _objc_msgSend$sessionCapabilities
- _objc_msgSend$setIsSubmissionPendingOnEnhancedLogging:
- _objc_msgSend$setLocalizedDataCollectedExplanation:
- _objc_msgSend$setLocalizedDataCollectedSummary:
- _objc_msgSend$unansweredRequiredModalQuestions
- _symbolic So21FBKModalConfigurationC
- _symbolic _____ 12FeedbackCore14FBKLoadingViewV
- _symbolic _____y_____ABG 7SwiftUI12ProgressViewV AA05EmptyD0V
- _symbolic _____y_____G 7SwiftUI19UIHostingControllerC 12FeedbackCore14FBKLoadingViewV
- _symbolic _____y_____G s23_ContiguousArrayStorageC 12FeedbackCore29EnhancedLoggingViewControllerC19DiagnosticOperationV
- _symbolic _____y_____y_____ACG_____G 7SwiftUI15ModifiedContentV AA12ProgressViewV AA05EmptyF0V AA12_ScaleEffectV
- block_copy_helper.17
- block_descriptor.19
- block_destroy_helper.18
- get_witness_table 7SwiftUI15ModifiedContentVyAA12ProgressViewVyAA05EmptyF0VAGGAA12_ScaleEffectVGAA0F0HPAhaLHPyHC_AjA0F8ModifierHPyHCHC.13
- legalText.onceToken.310

```
