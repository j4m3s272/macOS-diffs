## SleepHealth

> `/System/Library/PrivateFrameworks/SleepHealth.framework/Versions/A/SleepHealth`

```diff

-6200.4.9.0.0
-  __TEXT.__text: 0x2f5f0
-  __TEXT.__auth_stubs: 0x11c0
+6200.5.85.0.0
+  __TEXT.__text: 0x37950
+  __TEXT.__auth_stubs: 0x1350
   __TEXT.__objc_methlist: 0x50c
-  __TEXT.__const: 0x1e08
-  __TEXT.__cstring: 0x11f0
-  __TEXT.__swift5_typeref: 0x556
-  __TEXT.__swift5_reflstr: 0x920
+  __TEXT.__const: 0x2b18
+  __TEXT.__cstring: 0x116d
+  __TEXT.__swift5_typeref: 0x6a4
+  __TEXT.__swift5_reflstr: 0x9b1
   __TEXT.__swift5_assocty: 0x170
-  __TEXT.__constg_swiftt: 0x65c
-  __TEXT.__swift5_fieldmd: 0x8e8
+  __TEXT.__constg_swiftt: 0x820
+  __TEXT.__swift5_fieldmd: 0xb64
   __TEXT.__swift5_builtin: 0x28
-  __TEXT.__swift5_proto: 0x150
-  __TEXT.__swift5_types: 0xa4
+  __TEXT.__swift5_proto: 0x24c
+  __TEXT.__swift5_types: 0xd4
   __TEXT.__oslogstring: 0x3cb
   __TEXT.__swift5_capture: 0xc8
   __TEXT.__swift_as_entry: 0x8

   __TEXT.__swift5_mpenum: 0x10
   __TEXT.__swift5_protos: 0x4
   __TEXT.__gcc_except_tab: 0x54
-  __TEXT.__unwind_info: 0xbd0
-  __TEXT.__eh_frame: 0x608
-  __TEXT.__objc_classname: 0x1a2
-  __TEXT.__objc_methname: 0x1027
-  __TEXT.__objc_methtype: 0x313
-  __TEXT.__objc_stubs: 0x880
-  __DATA_CONST.__got: 0x450
-  __DATA_CONST.__const: 0x1d0
+  __TEXT.__unwind_info: 0xec8
+  __TEXT.__eh_frame: 0x988
+  __TEXT.__objc_classname: 0x2f5
+  __TEXT.__objc_methname: 0x11f8
+  __TEXT.__objc_methtype: 0x3d7
+  __TEXT.__objc_stubs: 0xe20
+  __DATA_CONST.__got: 0x4e0
+  __DATA_CONST.__const: 0x1f0
   __DATA_CONST.__objc_classlist: 0x50
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x550
+  __DATA_CONST.__objc_selrefs: 0x538
   __DATA_CONST.__objc_protorefs: 0x58
   __DATA_CONST.__objc_superrefs: 0x18
-  __AUTH_CONST.__auth_got: 0x8f0
-  __AUTH_CONST.__auth_ptr: 0x3a8
-  __AUTH_CONST.__const: 0x23d0
-  __AUTH_CONST.__cfstring: 0x480
-  __AUTH_CONST.__objc_const: 0xc78
+  __AUTH_CONST.__auth_got: 0x9b8
+  __AUTH_CONST.__auth_ptr: 0x3d0
+  __AUTH_CONST.__const: 0x2a10
+  __AUTH_CONST.__cfstring: 0x4c0
+  __AUTH_CONST.__objc_const: 0xc98
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH.__objc_data: 0x2c0
-  __AUTH.__data: 0x658
-  __DATA.__objc_ivar: 0x18
-  __DATA.__data: 0xaf8
-  __DATA.__bss: 0x29d0
+  __AUTH.__data: 0x398
+  __DATA.__objc_ivar: 0x1c
+  __DATA.__data: 0xd98
+  __DATA.__bss: 0x4850
   __DATA.__common: 0x48
   __DATA_DIRTY.__objc_data: 0xa0
-  __DATA_DIRTY.__data: 0x2d8
+  __DATA_DIRTY.__data: 0x610
+  __DATA_DIRTY.__bss: 0x100
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/HealthKit.framework/Versions/A/HealthKit
   - /System/Library/Frameworks/UserNotifications.framework/Versions/A/UserNotifications
+  - /System/Library/PrivateFrameworks/FeatureFlags.framework/Versions/A/FeatureFlags
   - /System/Library/PrivateFrameworks/NetAppsUtilities.framework/Versions/A/NetAppsUtilities
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: FEA239E4-779C-3FEB-98DC-A0A5053981F9
-  Functions: 1181
-  Symbols:   675
+  UUID: 723F64D3-8E2A-3B59-A4FA-BD14EACC5144
+  Functions: 1417
+  Symbols:   765
   CStrings:  0
 
Symbols:
+ -[HKSHSleepApneaNotificationInteractedAnalyticsEvent initWithNotificationRequest:actionIdentifier:]
+ OBJC_IVAR_$_HKSHSleepApneaNotificationInteractedAnalyticsEvent._actionIdentifier
+ OBJC_IVAR_$_HKSHSleepApneaNotificationInteractedAnalyticsEvent._request
+ _HKSHSleepApneaNotificationActionDelivered
+ __61-[HKSHSleepApneaControl getSamplesFromLastAnalysisWithError:]_block_invoke.347
+ __79-[HKSleepHealthStore updateCurrentSleepSchedules:sleepDurationGoal:completion:]_block_invoke.346
+ __block_literal_global.350
+ _associated conformance 11SleepHealth0A12SessionStartV10CodingKeys33_F63C92F5788AD281428A71FF5054D36DLLOSHAASQ
+ _associated conformance 11SleepHealth0A12SessionStartV10CodingKeys33_F63C92F5788AD281428A71FF5054D36DLLOs0E3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A12SessionStartV10CodingKeys33_F63C92F5788AD281428A71FF5054D36DLLOs0E3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth0A13StartBaselineO02NoD14DataCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A13StartBaselineO02NoD14DataCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth0A13StartBaselineO0D14DateCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOSHAASQ
+ _associated conformance 11SleepHealth0A13StartBaselineO0D14DateCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0F3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A13StartBaselineO0D14DateCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0F3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth0A13StartBaselineO10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOSHAASQ
+ _associated conformance 11SleepHealth0A13StartBaselineO10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0E3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A13StartBaselineO10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0E3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth0A13StartBaselineO23StartedTravelCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A13StartBaselineO23StartedTravelCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth0A15ScoreDaySummaryV10CodingKeys33_5B4DFBF8EDC9408F5CF1025A318FBE6DLLOSHAASQ
+ _associated conformance 11SleepHealth0A15ScoreDaySummaryV10CodingKeys33_5B4DFBF8EDC9408F5CF1025A318FBE6DLLOs0F3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A15ScoreDaySummaryV10CodingKeys33_5B4DFBF8EDC9408F5CF1025A318FBE6DLLOs0F3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth0A20StartBaselineSummaryV10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOSHAASQ
+ _associated conformance 11SleepHealth0A20StartBaselineSummaryV10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0F3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A20StartBaselineSummaryV10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0F3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth0A22ScoreMetricsDaySummaryV0D0V10CodingKeys33_D3BC230278DF646DEDCA26D31CFD97D6LLOSHAASQ
+ _associated conformance 11SleepHealth0A22ScoreMetricsDaySummaryV0D0V10CodingKeys33_D3BC230278DF646DEDCA26D31CFD97D6LLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A22ScoreMetricsDaySummaryV0D0V10CodingKeys33_D3BC230278DF646DEDCA26D31CFD97D6LLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth0A22ScoreMetricsDaySummaryV10CodingKeys33_D3BC230278DF646DEDCA26D31CFD97D6LLOSHAASQ
+ _associated conformance 11SleepHealth0A22ScoreMetricsDaySummaryV10CodingKeys33_D3BC230278DF646DEDCA26D31CFD97D6LLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A22ScoreMetricsDaySummaryV10CodingKeys33_D3BC230278DF646DEDCA26D31CFD97D6LLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth0A24StartBaselineContributorV10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOSHAASQ
+ _associated conformance 11SleepHealth0A24StartBaselineContributorV10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0F3KeyAAs23CustomStringConvertible
+ _associated conformance 11SleepHealth0A24StartBaselineContributorV10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLOs0F3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 11SleepHealth33NotifiableOutOfRangeCountOverride33_66DEDD3FCDFBF5A392B94A3259972937LLOSHAASQ
+ _free
+ _malloc
+ _objc_msgSend$_ios_meContactWithKeysToFetch:error:
+ _objc_msgSend$addObserver:forKeyPath:options:context:
+ _objc_msgSend$awakeDuration
+ _objc_msgSend$boolValue
+ _objc_msgSend$calendar
+ _objc_msgSend$category
+ _objc_msgSend$containsPeriodsWithAppleSleepTrackingData
+ _objc_msgSend$coreSleepDuration
+ _objc_msgSend$dateInterval
+ _objc_msgSend$deepSleepDuration
+ _objc_msgSend$doubleValue
+ _objc_msgSend$doubleValueForUnit:
+ _objc_msgSend$durationsForStrategyType:
+ _objc_msgSend$features
+ _objc_msgSend$givenName
+ _objc_msgSend$hk_error:userInfo:
+ _objc_msgSend$hk_safeNumberIfExistsForKeyPath:error:
+ _objc_msgSend$init
+ _objc_msgSend$initWithBool:
+ _objc_msgSend$initWithDaySummaries:needsIntroduction:userFirstName:algorithmVersion:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$initWithMorningIndexRange:ascending:limit:options:resultsHandler:
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$initWithURL:
+ _objc_msgSend$isAppleInternalInstall
+ _objc_msgSend$mainBundle
+ _objc_msgSend$minimumRecommendedSleepDurationGoal
+ _objc_msgSend$morningIndex
+ _objc_msgSend$nickname
+ _objc_msgSend$periods
+ _objc_msgSend$remSleepDuration
+ _objc_msgSend$removeObserver:forKeyPath:
+ _objc_msgSend$secondUnit
+ _objc_msgSend$segments
+ _objc_msgSend$setCalendarOverrides:
+ _objc_msgSend$setDebugIdentifier:
+ _objc_msgSend$setDouble:forKey:
+ _objc_msgSend$setObject:forKey:
+ _objc_msgSend$setURL:forKey:
+ _objc_msgSend$sharedBehavior
+ _objc_msgSend$sleepDuration
+ _objc_msgSend$sleepDurationGoal
+ _objc_msgSend$sleepResultsNotificationsOnWatch
+ _objc_msgSend$sleepScoreVersion2
+ _objc_msgSend$sleepScoreVersion3
+ _objc_msgSend$summaryFilteredWithOptions:strategyType:
+ _objc_msgSend$timezoneName
+ _swift_allocError
+ _swift_getExistentialMetatypeMetadata
+ _symbolic _____ 11SleepHealth0A12SessionStartV10CodingKeys33_F63C92F5788AD281428A71FF5054D36DLLO
+ _symbolic _____ 11SleepHealth0A13StartBaselineO02NoD14DataCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLO
+ _symbolic _____ 11SleepHealth0A13StartBaselineO0D14DateCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLO
+ _symbolic _____ 11SleepHealth0A13StartBaselineO10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLO
+ _symbolic _____ 11SleepHealth0A13StartBaselineO23StartedTravelCodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLO
+ _symbolic _____ 11SleepHealth0A15ScoreDaySummaryV10CodingKeys33_5B4DFBF8EDC9408F5CF1025A318FBE6DLLO
+ _symbolic _____ 11SleepHealth0A20StartBaselineSummaryV10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLO
+ _symbolic _____ 11SleepHealth0A22ScoreMetricsDaySummaryV0D0V10CodingKeys33_D3BC230278DF646DEDCA26D31CFD97D6LLO
+ _symbolic _____ 11SleepHealth0A22ScoreMetricsDaySummaryV10CodingKeys33_D3BC230278DF646DEDCA26D31CFD97D6LLO
+ _symbolic _____ 11SleepHealth0A24StartBaselineContributorV10CodingKeys33_CCB0FA6E059F0A5A6E5DD6D00DC2A3E7LLO
+ _symbolic _____ 11SleepHealth0aB28NotificationSettingsProviderC3KeyO
+ _symbolic _____ 11SleepHealth33NotifiableOutOfRangeCountOverride33_66DEDD3FCDFBF5A392B94A3259972937LLO
+ _symbolic _____ySo17HKSleepDaySummaryCG 9HealthKit10CodableBoxV
- -[HKSHSleepApneaNotificationInteractedAnalyticsEvent initWithNotificationResponse:]
- OBJC_IVAR_$_HKSHSleepApneaNotificationInteractedAnalyticsEvent._response
- __61-[HKSHSleepApneaControl getSamplesFromLastAnalysisWithError:]_block_invoke.308
- __79-[HKSleepHealthStore updateCurrentSleepSchedules:sleepDurationGoal:completion:]_block_invoke.307
- __block_literal_global.311
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_SleepHealth
- _objc_msgSend$actionIdentifier
- _objc_msgSend$notification
- _objc_msgSend$request
- keypath_get.8Tm

```
