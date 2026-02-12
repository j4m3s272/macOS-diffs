## AppleMediaServices

> `/System/Library/PrivateFrameworks/AppleMediaServices.framework/Versions/A/AppleMediaServices`

```diff

-9.2.23.1.2
-  __TEXT.__text: 0x871274
-  __TEXT.__auth_stubs: 0x4910
-  __TEXT.__objc_methlist: 0x226ec
-  __TEXT.__const: 0xba3d8
+9.3.4.0.0
+  __TEXT.__text: 0x877a5c
+  __TEXT.__auth_stubs: 0x4920
+  __TEXT.__objc_methlist: 0x225b4
+  __TEXT.__const: 0xba708
   __TEXT.__dlopen_cstrs: 0x888
-  __TEXT.__cstring: 0x2cd8e
-  __TEXT.__swift5_typeref: 0x672b
-  __TEXT.__swift5_reflstr: 0x3844
+  __TEXT.__cstring: 0x2d033
+  __TEXT.__swift5_typeref: 0x68ab
+  __TEXT.__swift5_reflstr: 0x3854
   __TEXT.__swift5_assocty: 0xe40
-  __TEXT.__constg_swiftt: 0x4e18
+  __TEXT.__constg_swiftt: 0x5088
   __TEXT.__swift5_builtin: 0x2e4
-  __TEXT.__swift5_fieldmd: 0x4ae8
-  __TEXT.__swift5_proto: 0x1054
-  __TEXT.__swift5_types: 0x5e4
+  __TEXT.__swift5_fieldmd: 0x4c00
+  __TEXT.__swift5_proto: 0x107c
+  __TEXT.__swift5_types: 0x604
   __TEXT.__swift_as_entry: 0x73c
-  __TEXT.__swift_as_ret: 0x874
-  __TEXT.__swift5_capture: 0x3184
+  __TEXT.__swift_as_ret: 0x870
+  __TEXT.__swift5_capture: 0x32f4
   __TEXT.__swift5_mpenum: 0x7c
-  __TEXT.__swift5_protos: 0xf0
-  __TEXT.__oslogstring: 0x2e416
-  __TEXT.__gcc_except_tab: 0x5d7c
+  __TEXT.__swift5_protos: 0x104
+  __TEXT.__oslogstring: 0x2e62e
+  __TEXT.__gcc_except_tab: 0x5d9c
   __TEXT.__ustring: 0x210
-  __TEXT.__unwind_info: 0x111f0
-  __TEXT.__eh_frame: 0x153a8
-  __TEXT.__objc_classname: 0x40af
-  __TEXT.__objc_methname: 0x44065
-  __TEXT.__objc_methtype: 0x7901
-  __TEXT.__objc_stubs: 0x2d8e0
-  __DATA_CONST.__got: 0x1930
-  __DATA_CONST.__const: 0x54a8
-  __DATA_CONST.__objc_classlist: 0x14a8
+  __TEXT.__unwind_info: 0x11380
+  __TEXT.__eh_frame: 0x153e0
+  __TEXT.__objc_classname: 0x4077
+  __TEXT.__objc_methname: 0x43fd2
+  __TEXT.__objc_methtype: 0x790d
+  __TEXT.__objc_stubs: 0x2d8c0
+  __DATA_CONST.__got: 0x1940
+  __DATA_CONST.__const: 0x54f0
+  __DATA_CONST.__objc_classlist: 0x14b0
   __DATA_CONST.__objc_catlist: 0xf0
   __DATA_CONST.__objc_protolist: 0x440
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xef98
+  __DATA_CONST.__objc_selrefs: 0xef00
   __DATA_CONST.__objc_protorefs: 0x228
-  __DATA_CONST.__objc_superrefs: 0xcc8
+  __DATA_CONST.__objc_superrefs: 0xcc0
   __DATA_CONST.__objc_arraydata: 0x420
-  __AUTH_CONST.__auth_got: 0x24a0
-  __AUTH_CONST.__auth_ptr: 0xef0
-  __AUTH_CONST.__const: 0x418d8
-  __AUTH_CONST.__cfstring: 0x22320
-  __AUTH_CONST.__objc_const: 0x3c990
+  __AUTH_CONST.__auth_got: 0x24a8
+  __AUTH_CONST.__auth_ptr: 0xf60
+  __AUTH_CONST.__const: 0x41ec8
+  __AUTH_CONST.__cfstring: 0x222e0
+  __AUTH_CONST.__objc_const: 0x3c8b0
   __AUTH_CONST.__objc_intobj: 0xbd0
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH.__objc_data: 0x9448
-  __AUTH.__data: 0x28d0
-  __DATA.__objc_ivar: 0x18f8
-  __DATA.__data: 0x78b0
-  __DATA.__bss: 0x1b419
+  __AUTH.__objc_data: 0x9488
+  __AUTH.__data: 0x29f0
+  __DATA.__objc_ivar: 0x18f4
+  __DATA.__data: 0x7920
+  __DATA.__bss: 0x1b699
   __DATA.__common: 0x1520
   __DATA_DIRTY.__objc_ivar: 0x6e0
   __DATA_DIRTY.__objc_data: 0x56d0
-  __DATA_DIRTY.__data: 0x1900
+  __DATA_DIRTY.__data: 0x18f0
   __DATA_DIRTY.__bss: 0x3af8
   __DATA_DIRTY.__common: 0x80
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: FE9BA692-6AFD-347B-BE1C-1C010A1661AC
-  Functions: 26135
-  Symbols:   35664
+  UUID: D66E2568-7B5F-3AD6-8B8F-20989A48745B
+  Functions: 26283
+  Symbols:   35697
   CStrings:  0
 
Symbols:
+ -[AMSDefaults mediaRestrictionsAccountData]
+ -[AMSDefaults setMediaRestrictionsAccountData:]
+ -[AMSFollowUp _getIsInTreatmentGroupWithAreaID:treatmentID:]
+ -[AMSFollowUp _getStringFromBag:forKey:description:defaultValue:]
+ -[AMSFollowUp _getTreatmentIDByStrippingDebugInformationFromID:]
+ -[AMSFollowUp _migrateHardwareFollowUpsIfNeededWithConfig:error:]
+ -[AMSFollowUp bag]
+ -[AMSFollowUp initWithFollowUpController:treatmentStore:bag:]
+ -[AMSFollowUp setBag:]
+ -[AMSFollowUp setTreatmentStore:]
+ -[AMSFollowUp treatmentStore]
+ GCC_except_table138
+ GCC_except_table168
+ GCC_except_table26
+ GCC_except_table88
+ GCC_except_table91
+ GCC_except_table94
+ OBJC_IVAR_$_AMSFollowUp._bag
+ OBJC_IVAR_$_AMSFollowUp._treatmentStore
+ _AMSBagKeyFollowUpUIABTestAreaID
+ _AMSBagKeyFollowUpUIABTestNewUITreatmentID
+ _OBJC_CLASS_$_AMSAccountFinderObjcBridge
+ _OBJC_CLASS_$_AMSAccountsFinder
+ _OBJC_METACLASS_$_AMSAccountFinderObjcBridge
+ _OBJC_METACLASS_$_AMSAccountsFinder
+ __105-[ACAccount(AppleMediaServices) ams_fetchIsAccountEligibleForAgeAssuranceWithTimeout:returningStaleData:]_block_invoke.246
+ __112+[AMSFinancePaymentSheetResponse _flexListDictionaryForValues:styles:account:shouldUppercaseText:designVersion:]_block_invoke.324
+ __175+[AMSFinancePaymentSheetResponse createRequestFromDictionary:confirmationOnly:delegateAuthenticationRequired:biometricSignatureRequired:authenticateResponse:taskInfo:account:]_block_invoke.402
+ __45-[AMSFollowUp _clearGroupedHardwareFollowUps]_block_invoke.137
+ __50-[AMSFollowUp clearFollowUpWithBackingIdentifier:]_block_invoke.25
+ __58-[AMSFollowUp _getHardwareFollowUpGroupingEnabledWithBag:]_block_invoke.104
+ __60-[AMSFollowUp _getIsInTreatmentGroupWithAreaID:treatmentID:]_block_invoke.92
+ __65-[ACAccount(AppleMediaServices) ams_mergePrivacyAcknowledgement:]_block_invoke.278
+ __65-[AMSFollowUp _migrateHardwareFollowUpsIfNeededWithConfig:error:]_block_invoke.146
+ __72-[AMSFinancePaymentSheetResponse performWithTaskInfo:completionHandler:]_block_invoke.297
+ __76-[ACAccount(AppleMediaServices) ams_cookiesForURL:bag:cleanupGlobalCookies:]_block_invoke.294
+ __77+[AMSFinancePaymentSheetResponse _attributedListDictionaryForValues:account:]_block_invoke.309
+ __77+[AMSFinancePaymentSheetResponse _attributedListDictionaryForValues:account:]_block_invoke.310
+ __85-[AMSFinancePaymentSheetResponse _performPaymentSheetWithTaskInfo:completionHandler:]_block_invoke.345
+ __85-[AMSFinancePaymentSheetResponse _performPaymentSheetWithTaskInfo:completionHandler:]_block_invoke.351
+ __85-[AMSFinancePaymentSheetResponse _performPaymentSheetWithTaskInfo:completionHandler:]_block_invoke.359
+ __85-[AMSFinancePaymentSheetResponse _performPaymentSheetWithTaskInfo:completionHandler:]_block_invoke.372
+ __90+[AMSDefaults shouldSampleWithPercentageValue:sessionDurationValue:identifier:completion:]_block_invoke.357
+ __92-[ACAccount(AppleMediaServices) ams_fetchAgeAreaComplianceIDWithTimeout:returningStaleData:]_block_invoke.239
+ __CLASS_METHODS_AMSAccountFinderObjcBridge
+ __CLASS_METHODS_AMSAccountsFinder
+ __DATA_AMSAccountFinderObjcBridge
+ __DATA_AMSAccountsFinder
+ __DATA__TtC18AppleMediaServices28MediaRestrictionsDataStorage
+ __INSTANCE_METHODS_AMSAccountFinderObjcBridge
+ __INSTANCE_METHODS_AMSAccountsFinder
+ __IVARS__TtC18AppleMediaServices28MediaRestrictionsDataStorage
+ __METACLASS_DATA_AMSAccountFinderObjcBridge
+ __METACLASS_DATA_AMSAccountsFinder
+ __METACLASS_DATA__TtC18AppleMediaServices28MediaRestrictionsDataStorage
+ ___102-[ACAccount(AppleMediaServices) ams_fetchIsConnectedToAgeVerifiedAdultWithTimeout:returningStaleData:]_block_invoke_2
+ ___60-[AMSFollowUp _getIsInTreatmentGroupWithAreaID:treatmentID:]_block_invoke
+ ___65-[AMSFollowUp _getStringFromBag:forKey:description:defaultValue:]_block_invoke
+ ___65-[AMSFollowUp _migrateHardwareFollowUpsIfNeededWithConfig:error:]_block_invoke
+ ___69+[AMSServerDataCacheMigrator _syncCachedServerDataCacheUsingAccount:]_block_invoke
+ ___85-[AMSFinancePaymentSheetResponse _performPaymentSheetWithTaskInfo:completionHandler:]_block_invoke_2
+ ___91-[ACAccount(AppleMediaServices) ams_fetchIsAgeVerifiedAdultWithTimeout:returningStaleData:]_block_invoke_2
+ ___93-[ACAccount(AppleMediaServices) ams_fetchMethodOfVerificationWithTimeout:returningStaleData:]_block_invoke_2
+ ___block_descriptor_32_e41_"AMSPromise"16?0"AMSPaymentSheetTask"8l
+ ___block_descriptor_40_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_41_e8_32r_e29_"AMSPromise"16?0"NSError"8l
+ ___block_descriptor_56_e8_32s40s48r_e50_v24?0"<AMSAccountCachedServerBool>"8"NSError"16l
+ ___block_descriptor_56_e8_32s40s48r_e52_v24?0"<AMSAccountCachedServerString>"8"NSError"16l
+ ___block_descriptor_56_e8_32s40s48s_e34_"AMSPromise"16?0"NSDictionary"8l
+ ___block_descriptor_64_e8_32s40s48s56s_e29_"AMSPromise"16?0"NSError"8l
+ ___swift_memcpy144_8
+ ___swift_memcpy176_8
+ __block_literal_global.140
+ __block_literal_global.337
+ __block_literal_global.343
+ __block_literal_global.347
+ __block_literal_global.349
+ __block_literal_global.351
+ __block_literal_global.360
+ __block_literal_global.371
+ __block_literal_global.376
+ __block_literal_global.378
+ _associated conformance So17AMSAccountsFinderC18AppleMediaServicesE6ErrorsO10Foundation13CustomNSErrorACs5Error
+ _associated conformance So17AMSAccountsFinderC18AppleMediaServicesE6ErrorsO10Foundation14LocalizedErrorACs0I0
+ _objc_msgSend$_getTreatmentIDByStrippingDebugInformationFromID:
+ _objc_msgSend$_migrateHardwareFollowUpsIfNeededWithConfig:error:
+ _objc_msgSend$iTunesAccountsInUseIncludeLocal:includeSandbox:
+ _objc_msgSend$initWithFollowUpController:treatmentStore:bag:
+ _objc_msgSend$primaryDataParseEndTime
+ _objc_msgSend$primaryDataParseStartTime
+ _symbolic $s18AppleMediaServices0B20RestrictionsDefaultsP
+ _symbolic $s18AppleMediaServices13AccountFinderP
+ _symbolic $s18AppleMediaServices18AccountStoreFinderP
+ _symbolic $s18AppleMediaServices19AccountFinderiTunesP
+ _symbolic $s18AppleMediaServices19AccountRepresentingP
+ _symbolic SS7altDSID_Si9errorCodet
+ _symbolic So17AMSAccountsFinderC
+ _symbolic _____ 18AppleMediaServices0B12RestrictionsV10CachedDataO
+ _symbolic _____ 18AppleMediaServices0B12RestrictionsV6Logger33_DF65CEE45A27989D454821BA2DD8A103LLV
+ _symbolic _____ 18AppleMediaServices0B16RestrictionsCoreO
+ _symbolic _____ 18AppleMediaServices0B23RestrictionsDataStorageC
+ _symbolic _____ 18AppleMediaServices10AMPAccountV
+ _symbolic _____ 18AppleMediaServices12AccountUtilsO
+ _symbolic _____ 18AppleMediaServices23AccountsFrameworkFinderO
+ _symbolic _____ So17AMSAccountsFinderC18AppleMediaServicesE6ErrorsO
+ _symbolic ______p 18AppleMediaServices0B20RestrictionsDefaultsP
+ _symbolic ______p 18AppleMediaServices19AccountRepresentingP
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 18AppleMediaServices10AMPAccountV
+ _symbolic _____y______pG s23_ContiguousArrayStorageC 18AppleMediaServices19AccountRepresentingP
+ _type_layout_string 18AppleMediaServices0B12RestrictionsV6Logger33_DF65CEE45A27989D454821BA2DD8A103LLV
+ _type_layout_string 18AppleMediaServices10AMPAccountV
+ _type_layout_string So17AMSAccountsFinderC18AppleMediaServicesE6ErrorsO
+ block_copy_helper.93
+ block_copy_helper.97
+ block_descriptor.95
+ block_descriptor.99
+ block_destroy_helper.94
+ block_destroy_helper.98
- -[AMSFollowUp _getHardwareFollowUpSheetURLWithBag:]
- -[AMSFollowUp _getHardwareOffersSheetURL]
- -[AMSPageRenderMetricsEvent init]
- -[AMSPageRenderMetricsEvent pageAppearTime]
- -[AMSPageRenderMetricsEvent pageEndTime]
- -[AMSPageRenderMetricsEvent pageId]
- -[AMSPageRenderMetricsEvent pageInterruptTime]
- -[AMSPageRenderMetricsEvent pageReappearTime]
- -[AMSPageRenderMetricsEvent pageRequestTime]
- -[AMSPageRenderMetricsEvent pageType]
- -[AMSPageRenderMetricsEvent pageUrl]
- -[AMSPageRenderMetricsEvent pageUserInteractiveTime]
- -[AMSPageRenderMetricsEvent placement]
- -[AMSPageRenderMetricsEvent resourceRequestEndTime]
- -[AMSPageRenderMetricsEvent resourceRequestStartTime]
- -[AMSPageRenderMetricsEvent setPageAppearTime:]
- -[AMSPageRenderMetricsEvent setPageEndTime:]
- -[AMSPageRenderMetricsEvent setPageId:]
- -[AMSPageRenderMetricsEvent setPageInterruptTime:]
- -[AMSPageRenderMetricsEvent setPageReappearTime:]
- -[AMSPageRenderMetricsEvent setPageRequestTime:]
- -[AMSPageRenderMetricsEvent setPageType:]
- -[AMSPageRenderMetricsEvent setPageUrl:]
- -[AMSPageRenderMetricsEvent setPageUserInteractiveTime:]
- -[AMSPageRenderMetricsEvent setPlacement:]
- -[AMSPageRenderMetricsEvent setResourceRequestEndTime:]
- -[AMSPageRenderMetricsEvent setResourceRequestStartTime:]
- -[AMSPageRenderMetricsPresenter .cxx_destruct]
- -[AMSPageRenderMetricsPresenter bag]
- -[AMSPageRenderMetricsPresenter dictionaryForPosting]
- -[AMSPageRenderMetricsPresenter endWithActivity:pageMetrics:]
- -[AMSPageRenderMetricsPresenter enqueueEvent]
- -[AMSPageRenderMetricsPresenter importTimings:]
- -[AMSPageRenderMetricsPresenter initWithBag:metrics:]
- -[AMSPageRenderMetricsPresenter metrics]
- -[AMSPageRenderMetricsPresenter pageRenderEvent]
- -[AMSPageRenderMetricsPresenter setBag:]
- -[AMSPageRenderMetricsPresenter setMetrics:]
- -[AMSPageRenderMetricsPresenter setPageRenderEvent:]
- -[AMSPageRenderMetricsPresenter startWithActivity:]
- -[AMSPageRenderMetricsPresenter viewDidAppear]
- -[AMSPageRenderMetricsPresenter viewDidDisappear]
- -[AMSPageRenderMetricsPresenter viewDidLoad]
- -[AMSPageRenderMetricsPresenter viewWillAppear]
- -[AMSPageRenderMetricsPresenter viewWillDisappear]
- GCC_except_table131
- GCC_except_table161
- OBJC_IVAR_$_AMSPageRenderMetricsPresenter._bag
- OBJC_IVAR_$_AMSPageRenderMetricsPresenter._metrics
- OBJC_IVAR_$_AMSPageRenderMetricsPresenter._pageRenderEvent
- _AMSPageRenderMetricsTopic
- _OBJC_CLASS_$_AMSPageRenderMetricsEvent
- _OBJC_CLASS_$_AMSPageRenderMetricsPresenter
- _OBJC_METACLASS_$_AMSPageRenderMetricsEvent
- _OBJC_METACLASS_$_AMSPageRenderMetricsPresenter
- __112+[AMSFinancePaymentSheetResponse _flexListDictionaryForValues:styles:account:shouldUppercaseText:designVersion:]_block_invoke.321
- __175+[AMSFinancePaymentSheetResponse createRequestFromDictionary:confirmationOnly:delegateAuthenticationRequired:biometricSignatureRequired:authenticateResponse:taskInfo:account:]_block_invoke.394
- __45-[AMSFollowUp _clearGroupedHardwareFollowUps]_block_invoke.129
- __47-[AMSFollowUp migrateHardwareFollowUpsIfNeeded]_block_invoke.21
- __47-[AMSFollowUp migrateHardwareFollowUpsIfNeeded]_block_invoke.25
- __50-[AMSFollowUp clearFollowUpWithBackingIdentifier:]_block_invoke.14
- __58-[AMSFollowUp _getHardwareFollowUpGroupingEnabledWithBag:]_block_invoke.89
- __65-[ACAccount(AppleMediaServices) ams_mergePrivacyAcknowledgement:]_block_invoke.275
- __72-[AMSFinancePaymentSheetResponse performWithTaskInfo:completionHandler:]_block_invoke.294
- __76-[ACAccount(AppleMediaServices) ams_cookiesForURL:bag:cleanupGlobalCookies:]_block_invoke.291
- __77+[AMSFinancePaymentSheetResponse _attributedListDictionaryForValues:account:]_block_invoke.306
- __77+[AMSFinancePaymentSheetResponse _attributedListDictionaryForValues:account:]_block_invoke.307
- __85-[AMSFinancePaymentSheetResponse _performPaymentSheetWithTaskInfo:completionHandler:]_block_invoke.342
- __85-[AMSFinancePaymentSheetResponse _performPaymentSheetWithTaskInfo:completionHandler:]_block_invoke.352
- __85-[AMSFinancePaymentSheetResponse _performPaymentSheetWithTaskInfo:completionHandler:]_block_invoke.356
- __90+[AMSDefaults shouldSampleWithPercentageValue:sessionDurationValue:identifier:completion:]_block_invoke.354
- __OBJC_$_INSTANCE_METHODS_AMSPageRenderMetricsEvent
- __OBJC_$_INSTANCE_METHODS_AMSPageRenderMetricsPresenter
- __OBJC_$_INSTANCE_VARIABLES_AMSPageRenderMetricsPresenter
- __OBJC_$_PROP_LIST_AMSPageRenderMetricsEvent
- __OBJC_$_PROP_LIST_AMSPageRenderMetricsPresenter
- __OBJC_CLASS_RO_$_AMSPageRenderMetricsEvent
- __OBJC_CLASS_RO_$_AMSPageRenderMetricsPresenter
- __OBJC_METACLASS_RO_$_AMSPageRenderMetricsEvent
- __OBJC_METACLASS_RO_$_AMSPageRenderMetricsPresenter
- ___45-[AMSPageRenderMetricsPresenter enqueueEvent]_block_invoke
- ___51-[AMSFollowUp _getHardwareFollowUpSheetURLWithBag:]_block_invoke
- ___block_descriptor_57_e8_32s40s48r_e50_v24?0"<AMSAccountCachedServerBool>"8"NSError"16l
- ___block_descriptor_57_e8_32s40s48r_e52_v24?0"<AMSAccountCachedServerString>"8"NSError"16l
- ___swift_memcpy168_8
- __block_literal_global.128
- __block_literal_global.131
- __block_literal_global.334
- __block_literal_global.338
- __block_literal_global.340
- __block_literal_global.346
- __block_literal_global.348
- __block_literal_global.357
- __block_literal_global.368
- __block_literal_global.373
- __block_literal_global.375
- _objc_msgSend$pageRenderEvent
- _objc_msgSend$setPageAppearTime:
- _objc_msgSend$setPageId:
- _objc_msgSend$setPageRenderEvent:
- _objc_msgSend$setPageType:
- _objc_msgSend$setPageUrl:
- _objc_msgSend$setPageUserInteractiveTime:
- block_copy_helper.51
- block_copy_helper.54
- block_descriptor.53
- block_descriptor.56
- block_destroy_helper.52
- block_destroy_helper.55

```
