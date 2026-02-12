## Home

> `/System/iOSSupport/System/Library/PrivateFrameworks/Home.framework/Versions/A/Home`

```diff

-1119.2.10.4.3
-  __TEXT.__text: 0x3829d0
-  __TEXT.__auth_stubs: 0x3980
-  __TEXT.__objc_methlist: 0x2b21c
-  __TEXT.__const: 0x4858
-  __TEXT.__cstring: 0x34bff
+1136.3.5.4.1
+  __TEXT.__text: 0x384998
+  __TEXT.__auth_stubs: 0x39a0
+  __TEXT.__objc_methlist: 0x2b374
+  __TEXT.__const: 0x48c0
+  __TEXT.__cstring: 0x34dc9
   __TEXT.__constg_swiftt: 0x197c
-  __TEXT.__swift5_typeref: 0x22c6
+  __TEXT.__swift5_typeref: 0x22be
   __TEXT.__swift5_reflstr: 0x95b
   __TEXT.__swift5_fieldmd: 0xb34
   __TEXT.__swift5_builtin: 0x154
   __TEXT.__swift5_assocty: 0x2d0
   __TEXT.__swift5_capture: 0xd70
-  __TEXT.__oslogstring: 0x1b4f0
+  __TEXT.__oslogstring: 0x1b6a9
   __TEXT.__swift5_proto: 0x1d8
   __TEXT.__swift5_types: 0x110
   __TEXT.__swift_as_entry: 0x1e4
   __TEXT.__swift_as_ret: 0x1ec
   __TEXT.__swift5_protos: 0x38
   __TEXT.__swift5_mpenum: 0x10
-  __TEXT.__gcc_except_tab: 0x56fc
+  __TEXT.__gcc_except_tab: 0x5730
   __TEXT.__ustring: 0x70
-  __TEXT.__unwind_info: 0xd860
-  __TEXT.__eh_frame: 0x67d0
-  __TEXT.__objc_classname: 0x689f
-  __TEXT.__objc_methname: 0x582ba
-  __TEXT.__objc_methtype: 0x728e
-  __TEXT.__objc_stubs: 0x38b60
-  __DATA_CONST.__got: 0x2ef0
-  __DATA_CONST.__const: 0x10cd8
-  __DATA_CONST.__objc_classlist: 0x17b0
+  __TEXT.__unwind_info: 0xd8b8
+  __TEXT.__eh_frame: 0x6788
+  __TEXT.__objc_classname: 0x68b1
+  __TEXT.__objc_methname: 0x586e9
+  __TEXT.__objc_methtype: 0x72b3
+  __TEXT.__objc_stubs: 0x38d80
+  __DATA_CONST.__got: 0x2f18
+  __DATA_CONST.__const: 0x10d88
+  __DATA_CONST.__objc_classlist: 0x17b8
   __DATA_CONST.__objc_catlist: 0x418
   __DATA_CONST.__objc_protolist: 0x880
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x122a8
+  __DATA_CONST.__objc_selrefs: 0x12388
   __DATA_CONST.__objc_protorefs: 0x398
   __DATA_CONST.__objc_superrefs: 0x12d8
   __DATA_CONST.__objc_arraydata: 0x380
-  __AUTH_CONST.__auth_got: 0x1cd0
+  __AUTH_CONST.__auth_got: 0x1ce0
   __AUTH_CONST.__auth_ptr: 0x858
-  __AUTH_CONST.__const: 0xe2e0
-  __AUTH_CONST.__cfstring: 0x26540
-  __AUTH_CONST.__objc_const: 0x49d88
-  __AUTH_CONST.__objc_intobj: 0x20e8
+  __AUTH_CONST.__const: 0xe320
+  __AUTH_CONST.__cfstring: 0x26720
+  __AUTH_CONST.__objc_const: 0x49e88
+  __AUTH_CONST.__objc_intobj: 0x2190
   __AUTH_CONST.__objc_doubleobj: 0x170
   __AUTH_CONST.__objc_arrayobj: 0x270
   __AUTH_CONST.__objc_floatobj: 0x50
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0xa0d8
+  __AUTH.__objc_data: 0xa128
   __AUTH.__data: 0xb20
   __DATA.__objc_ivar: 0x14c8
-  __DATA.__data: 0x6c88
+  __DATA.__data: 0x6c58
   __DATA.__objc_stublist: 0x10
   __DATA.__bss: 0x2e68
   __DATA.__common: 0x128
-  __DATA_DIRTY.__objc_ivar: 0xce0
+  __DATA_DIRTY.__objc_ivar: 0xce8
   __DATA_DIRTY.__objc_data: 0x61a0
   __DATA_DIRTY.__data: 0x610
-  __DATA_DIRTY.__bss: 0x1b88
+  __DATA_DIRTY.__bss: 0x1ba8
   __DATA_DIRTY.__common: 0x28
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /System/Library/PrivateFrameworks/MobileTimer.framework/Versions/A/MobileTimer
   - /System/Library/PrivateFrameworks/NetAppsUtilities.framework/Versions/A/NetAppsUtilities
   - /System/Library/PrivateFrameworks/PlugInKit.framework/Versions/A/PlugInKit
+  - /System/Library/PrivateFrameworks/PowerLog.framework/Versions/A/PowerLog
   - /System/Library/PrivateFrameworks/Rapport.framework/Versions/A/Rapport
   - /System/Library/PrivateFrameworks/Sharing.framework/Versions/A/Sharing
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A0066002-18CC-3E6F-B52A-7C0BB90A4AA0
-  Functions: 19975
-  Symbols:   39149
+  UUID: BC69187C-4DF9-3371-8F9C-EFAC1815BAB1
+  Functions: 20002
+  Symbols:   39231
   CStrings:  0
 
Symbols:
+ +[HFEnergyAnalytics getUTFAnalyticsEventTypeFrom:]
+ +[HFEnergyAnalytics saveTapEvent:withInteractionType:]
+ +[HFEnergyAnalytics saveViewAccessedFromURLEvent:deepLinkFrom:]
+ +[HFEnergyAnalytics saveViewDurationEvent:withDuration:]
+ +[HFEnergyAnalytics saveViewDurationEvent:withDuration:withUserHasAccessories:]
+ +[HFEnergyAnalytics saveViewVisitEvent:]
+ +[HFEnergyAnalytics saveViewVisitEvent:withData:]
+ +[HFEnergyAnalytics saveViewVisitEvent:withState:]
+ +[HFEnergyAnalytics saveWidgetSettingsEvent:withLocation:]
+ +[HFEnergyAnalytics sendEnergyWindowsToUTFFromData:]
+ +[HFEnergyAnalytics sendToUTFWithData:withSubsystem:withCategory:]
+ +[HFErrorResultComponent(HFServiceLikeItem) _lastSeenDataOnHeaderForDate:currentDate:]
+ +[HFErrorResultComponent(HFServiceLikeItem) _lastSeenDataOnTileForDate:currentDate:]
+ +[HFErrorResultComponent(HFServiceLikeItem) _lastSeenErrorMessageTitleForDate:batteryStatus:]
+ +[HFErrorResultComponent(HFServiceLikeItem) _timeElapsedFromDate:toCurrentDate:]
+ +[HFErrorResultComponent(HFServiceLikeItem) isDateYesterday:comparedTo:]
+ +[HFErrorResultComponent(HFServiceLikeItem) noResponseErrorStringForType:date:currentDate:batteryStatus:]
+ +[HFErrorResultComponent(HFServiceLikeItem) shouldShowNonResponsivenessBadge]
+ +[NSAttributedString(HFAdditions) hf_configureTextViewForTextLists:]
+ -[HFAbstractPositionStatusItem cancelUpdates]
+ -[HFAccessoryBatteryLevelItem cancelUpdates]
+ -[HFAnalyticsNetworkSymptomsSummaryEvent setSymptomInternetOutageController:]
+ -[HFAnalyticsNetworkSymptomsSummaryEvent setSymptomInternetOutageHomeHub:]
+ -[HFAnalyticsNetworkSymptomsSummaryEvent symptomInternetOutageController]
+ -[HFAnalyticsNetworkSymptomsSummaryEvent symptomInternetOutageHomeHub]
+ -[HFExecutionEnvironment _handleLockStateChanged:]
+ -[HFItemManager(HomeKitDelegates) _startReadOnForeground]
+ -[HFItemManager(HomeKitDelegates) executionEnvironmentDidBecomeScreenUnlocked:]
+ -[HFServiceItem cancelUpdates]
+ -[HMActionSet(HFAdditions) _accessoriesFromMatterCommandAction:]
+ -[HMActionSet(HFAdditions) hf_affectedNativeMatterAccessories]
+ GCC_except_table103
+ GCC_except_table180
+ GCC_except_table62
+ GCC_except_table75
+ GCC_except_table82
+ _HEUIAnalyticsAdviceTextKey
+ _HEUIAnalyticsEnergyDashboardDoublePaneEnabledKey
+ _HEUIAnalyticsEnergyWindowEndTimeKey
+ _HEUIAnalyticsEnergyWindowStartTimeKey
+ _HEUIAnalyticsEnergyWindowsKey
+ _HEUIAnalyticsGridIDKey
+ _HEUIAnalyticsHomeEnergyStateKey
+ _HFAnalyticsEventFieldNameSymptomInternetOutageController
+ _HFAnalyticsEventFieldNameSymptomInternetOutageHomeHub
+ _MKBGetDeviceLockState
+ _NSTextKit1ListMarkerFormatDocumentOption
+ _OBJC_CLASS_$_HFEnergyAnalytics
+ _OBJC_CLASS_$_NSMutableParagraphStyle
+ _OBJC_CLASS_$_NSTextContentStorage
+ _OBJC_METACLASS_$_HFEnergyAnalytics
+ _PPSCreateTelemetryIdentifier
+ _PPSSendTelemetry
+ _UTFAnalyticsCategoryHomeAppCleanEnergyForecastKey
+ _UTFAnalyticsCategoryHomeAppUIInteractionsKey
+ _UTFAnalyticsPayloadKeyEnergyForecastGridIDKey
+ _UTFAnalyticsPayloadKeyEnergyForecastStatusKey
+ _UTFAnalyticsPayloadKeyEnergyForecastWindowEndKey
+ _UTFAnalyticsPayloadKeyEnergyForecastWindowStartKey
+ _UTFAnalyticsPayloadKeyEventType
+ _UTFAnalyticsPayloadKeyViewState
+ _UTFAnalyticsSubsystemHomeEnergyKey
+ __47-[HFCharacteristicValueManager executeActions:]_block_invoke.148
+ __47-[HFCharacteristicValueManager executeActions:]_block_invoke_2.149
+ __49-[HFCharacteristicValueManager executeActionSet:]_block_invoke.134
+ __49-[HFCharacteristicValueManager executeActionSet:]_block_invoke.135
+ __60-[HFCharacteristicValueManager commitTransactionWithReason:]_block_invoke.164
+ __60-[HFCharacteristicValueManager commitTransactionWithReason:]_block_invoke.165
+ __61-[HFCharacteristicValueManager writeValue:forCharacteristic:]_block_invoke.123
+ __61-[HFCharacteristicValueManager writeValue:forCharacteristic:]_block_invoke.126
+ __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke.206
+ __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke.217
+ __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke.224
+ __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke.226
+ __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_2.209
+ __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_2.220
+ __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_2.225
+ __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_2.227
+ __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_3.221
+ __91-[HFCharacteristicValueManager _transactionLock_executeWriteTransaction:completionHandler:]_block_invoke.180
+ __91-[HFCharacteristicValueManager _transactionLock_executeWriteTransaction:completionHandler:]_block_invoke.184
+ __91-[HFCharacteristicValueManager _transactionLock_executeWriteTransaction:completionHandler:]_block_invoke.185
+ __91-[HFCharacteristicValueManager _transactionLock_executeWriteTransaction:completionHandler:]_block_invoke_2.190
+ __93-[HFCharacteristicValueManager _transactionLock_executeActionsTransaction:completionHandler:]_block_invoke.235
+ __95-[HFCharacteristicValueManager _transactionLock_executeActionSetTransaction:completionHandler:]_block_invoke.230
+ __95-[HFCharacteristicValueManager _transactionLock_executeActionSetTransaction:completionHandler:]_block_invoke_2.231
+ __95-[HFCharacteristicValueManager _transactionLock_executeActionSetTransaction:completionHandler:]_block_invoke_3.234
+ __OBJC_$_CLASS_METHODS_HFEnergyAnalytics
+ __OBJC_CLASS_RO_$_HFEnergyAnalytics
+ __OBJC_METACLASS_RO_$_HFEnergyAnalytics
+ ___30-[HFExecutionEnvironment init]_block_invoke_2
+ ___59-[HFCharacteristicValueManager readValueForCharacteristic:]_block_invoke_3
+ ___64-[HMActionSet(HFAdditions) _accessoriesFromMatterCommandAction:]_block_invoke
+ ___66+[HFEnergyAnalytics sendToUTFWithData:withSubsystem:withCategory:]_block_invoke
+ ___66+[HFEnergyAnalytics sendToUTFWithData:withSubsystem:withCategory:]_block_invoke_2
+ ___80+[HFErrorResultComponent(HFServiceLikeItem) _timeElapsedFromDate:toCurrentDate:]_block_invoke
+ ___block_descriptor_112_e8_32s40s48s56s64s72s80r88w96w_e17_v16?0"NSError"8lw88l8r80l8s32l8s40l8s48l8s56l8s64l8w96l8s72l8
+ ___block_descriptor_40_e50_v24?0"HFCharacteristicReadResponse"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s_e5_v8?0ls32l8s40l8s48l8
+ ___block_descriptor_72_e8_32s40s_e15_"NSString"8?0ls32l8s40l8
+ ___block_descriptor_96_e8_32s40s48s56s64r72w80w_e17_v16?0"NSArray"8lw72l8r64l8s32l8s40l8s48l8s56l8w80l8
+ __block_literal_global.141
+ __block_literal_global.251
+ __swift_implicitisolationactor_to_executor_cast
+ _objc_msgSend$_accessoriesFromMatterCommandAction:
+ _objc_msgSend$_handleLockStateChanged:
+ _objc_msgSend$_lastSeenDataOnHeaderForDate:currentDate:
+ _objc_msgSend$_lastSeenDataOnTileForDate:currentDate:
+ _objc_msgSend$_lastSeenErrorMessageTitleForDate:batteryStatus:
+ _objc_msgSend$_startReadOnForeground
+ _objc_msgSend$_timeElapsedFromDate:toCurrentDate:
+ _objc_msgSend$executionEnvironmentDidBecomeScreenLocked
+ _objc_msgSend$executionEnvironmentDidBecomeScreenUnlocked
+ _objc_msgSend$getUTFAnalyticsEventTypeFrom:
+ _objc_msgSend$isDateYesterday:comparedTo:
+ _objc_msgSend$mutableString
+ _objc_msgSend$noResponseErrorStringForType:date:currentDate:batteryStatus:
+ _objc_msgSend$replaceOccurrencesOfString:withString:options:range:
+ _objc_msgSend$sendEnergyWindowsToUTFFromData:
+ _objc_msgSend$sendToUTFWithData:withSubsystem:withCategory:
+ _objc_msgSend$setFirstLineHeadIndent:
+ _objc_msgSend$setIncludesTextListMarkers:
+ _objc_msgSend$shouldShowNonResponsivenessBadge
+ _objc_msgSend$symptomInternetOutageController
+ _objc_msgSend$symptomInternetOutageHomeHub
+ _objc_msgSend$textContentManager
+ _objc_msgSend$textLayoutManager
- +[HFErrorResultComponent(HFServiceLikeItem) _lastSeenDataForDate:batteryStatus:]
- +[HFErrorResultComponent(HFServiceLikeItem) _lastSeenDataOnHeaderForDate:]
- +[HFErrorResultComponent(HFServiceLikeItem) _lastSeenDataOnTileForDate:]
- +[HFErrorResultComponent(HFServiceLikeItem) _noResponseErrorMsgTitleStringWithDate:batteryStatus:]
- +[HFErrorResultComponent(HFServiceLikeItem) noResponseErrorDescriptionString:]
- +[HFErrorResultComponent(HFServiceLikeItem) noResponseErrorDetailedDescriptionString:]
- GCC_except_table102
- GCC_except_table179
- GCC_except_table61
- GCC_except_table65
- GCC_except_table69
- GCC_except_table81
- _OBJC_CLASS_$_NSDistributedNotificationCenter
- __47-[HFCharacteristicValueManager executeActions:]_block_invoke.144
- __47-[HFCharacteristicValueManager executeActions:]_block_invoke_2.145
- __49-[HFCharacteristicValueManager executeActionSet:]_block_invoke.132
- __49-[HFCharacteristicValueManager executeActionSet:]_block_invoke.133
- __60-[HFCharacteristicValueManager commitTransactionWithReason:]_block_invoke.160
- __60-[HFCharacteristicValueManager commitTransactionWithReason:]_block_invoke.161
- __61-[HFCharacteristicValueManager writeValue:forCharacteristic:]_block_invoke.121
- __61-[HFCharacteristicValueManager writeValue:forCharacteristic:]_block_invoke.124
- __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke.203
- __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke.214
- __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke.221
- __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke.223
- __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_2.206
- __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_2.217
- __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_2.222
- __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_2.224
- __90-[HFCharacteristicValueManager _transactionLock_executeReadTransaction:completionHandler:]_block_invoke_3.218
- __91-[HFCharacteristicValueManager _transactionLock_executeWriteTransaction:completionHandler:]_block_invoke.178
- __91-[HFCharacteristicValueManager _transactionLock_executeWriteTransaction:completionHandler:]_block_invoke.182
- __91-[HFCharacteristicValueManager _transactionLock_executeWriteTransaction:completionHandler:]_block_invoke.183
- __91-[HFCharacteristicValueManager _transactionLock_executeWriteTransaction:completionHandler:]_block_invoke_2.188
- __93-[HFCharacteristicValueManager _transactionLock_executeActionsTransaction:completionHandler:]_block_invoke.232
- __95-[HFCharacteristicValueManager _transactionLock_executeActionSetTransaction:completionHandler:]_block_invoke.227
- __95-[HFCharacteristicValueManager _transactionLock_executeActionSetTransaction:completionHandler:]_block_invoke_2.228
- __95-[HFCharacteristicValueManager _transactionLock_executeActionSetTransaction:completionHandler:]_block_invoke_3.231
- ___block_descriptor_64_e8_32s40s_e15_"NSString"8?0ls32l8s40l8
- ___block_descriptor_80_e8_32s40s48s56r64w72w_e17_v16?0"NSArray"8lw64l8r56l8s32l8s40l8s48l8w72l8
- ___block_descriptor_80_e8_32s40s48s_e15_"NSString"8?0ls32l8s40l8s48l8
- ___block_descriptor_96_e8_32s40s48s56s64s72r80w88w_e17_v16?0"NSError"8lw80l8r72l8s32l8s40l8s48l8s56l8w88l8s64l8
- _objc_msgSend$_lastSeenDataForDate:batteryStatus:
- _objc_msgSend$_lastSeenDataOnHeaderForDate:
- _objc_msgSend$_lastSeenDataOnTileForDate:
- _objc_msgSend$_noResponseErrorMsgTitleStringWithDate:batteryStatus:
- _objc_msgSend$noResponseErrorDescriptionString:
- _objc_msgSend$noResponseErrorDetailedDescriptionString:
- _symbolic _____Sg 13HomeDataModel22ModeClusterSemanticTagO

```
