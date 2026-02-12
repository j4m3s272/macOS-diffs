## DifferentialPrivacy

> `/System/Library/PrivateFrameworks/DifferentialPrivacy.framework/Versions/A/DifferentialPrivacy`

```diff

-684.40.8.0.0
-  __TEXT.__text: 0x67570
-  __TEXT.__auth_stubs: 0x1010
-  __TEXT.__objc_methlist: 0x57fc
+684.60.7.0.0
+  __TEXT.__text: 0x6793c
+  __TEXT.__auth_stubs: 0x1020
+  __TEXT.__objc_methlist: 0x58bc
   __TEXT.__const: 0x9e8
-  __TEXT.__cstring: 0x498c
-  __TEXT.__oslogstring: 0x41da
-  __TEXT.__gcc_except_tab: 0xbc4
+  __TEXT.__cstring: 0x4bcc
+  __TEXT.__oslogstring: 0x4175
+  __TEXT.__gcc_except_tab: 0xb48
   __TEXT.__ustring: 0x4
   __TEXT.__dlopen_cstrs: 0x74
   __TEXT.__constg_swiftt: 0x300

   __TEXT.__swift5_proto: 0x40
   __TEXT.__swift5_mpenum: 0x10
   __TEXT.__swift5_capture: 0x28
-  __TEXT.__unwind_info: 0x18c0
+  __TEXT.__unwind_info: 0x18e0
   __TEXT.__eh_frame: 0x858
-  __TEXT.__objc_classname: 0xd7f
-  __TEXT.__objc_methname: 0x9bb3
-  __TEXT.__objc_methtype: 0x129c
-  __TEXT.__objc_stubs: 0x7ca0
-  __DATA_CONST.__got: 0x830
-  __DATA_CONST.__const: 0x828
-  __DATA_CONST.__objc_classlist: 0x4a0
+  __TEXT.__objc_classname: 0xdbf
+  __TEXT.__objc_methname: 0x9cde
+  __TEXT.__objc_methtype: 0x12de
+  __TEXT.__objc_stubs: 0x7d00
+  __DATA_CONST.__got: 0x838
+  __DATA_CONST.__const: 0x8b8
+  __DATA_CONST.__objc_classlist: 0x4b8
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x24a8
+  __DATA_CONST.__objc_selrefs: 0x24d8
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x2e8
-  __DATA_CONST.__objc_arraydata: 0xe8
-  __AUTH_CONST.__auth_got: 0x820
+  __DATA_CONST.__objc_arraydata: 0x108
+  __AUTH_CONST.__auth_got: 0x828
   __AUTH_CONST.__auth_ptr: 0x1f8
   __AUTH_CONST.__const: 0x11e0
-  __AUTH_CONST.__cfstring: 0x3fa0
-  __AUTH_CONST.__objc_const: 0xadf8
-  __AUTH_CONST.__objc_intobj: 0x3a8
+  __AUTH_CONST.__cfstring: 0x41a0
+  __AUTH_CONST.__objc_const: 0xafd8
+  __AUTH_CONST.__objc_arrayobj: 0x90
+  __AUTH_CONST.__objc_intobj: 0x378
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0xdd0
+  __AUTH.__objc_data: 0xec0
   __AUTH.__data: 0x168
-  __DATA.__objc_ivar: 0x530
+  __DATA.__objc_ivar: 0x534
   __DATA.__data: 0x9c8
   __DATA.__bss: 0x910
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0x2588
   __DATA_DIRTY.__data: 0xc8
-  __DATA_DIRTY.__bss: 0x1d8
+  __DATA_DIRTY.__bss: 0x1d0
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 44426B83-FE9E-3712-B88D-78CDDBC03E51
-  Functions: 2457
-  Symbols:   5528
+  UUID: 28792363-7275-34A7-B34B-F7238F2D349A
+  Functions: 2467
+  Symbols:   5573
   CStrings:  0
 
Symbols:
+ +[_DPCoreAnalyticsCollector reportCoreAnalyticsExecutionStage:error:key:count:isTelemetryAllowed:]
+ +[_DPCoreAnalyticsCollector reportCoreAnalyticsExecutionStageWithCollector:executionStage:error:key:count:isTelemetryAllowed:]
+ +[_DPCoreAnalyticsCollector telemetryTaskIdFromKey:]
+ +[_DPDatabaseRecorderError errorWithCode:description:]
+ +[_DPDatabaseRecorderError errorWithCode:underlyingError:description:]
+ +[_DPDediscoReporterError errorWithCode:description:]
+ +[_DPDediscoReporterError errorWithCode:underlyingError:description:]
+ +[_DPPrivacyBudget creditUnsafe:budgetWithName:]
+ +[_DPPrivacyBudget debitUnsafe:budgetWithName:]
+ +[_DPPrivacyBudget enforceSimpleBudgetForRecords:withKey:inDatabase:].cold.2
+ +[_DPPrivacyBudget updateBudgetForRecords:withKey:refundAmount:inDatabase:]
+ +[_DPPrivacyBudget updateEnhancedBudgetForRecords:withKey:refundAmount:inDatabase:]
+ +[_DPPrivacyBudget updateSimpleBudgetForRecords:withKey:refundAmount:inDatabase:]
+ +[_DPServer missingEntitlementError]
+ +[_DPServerError errorWithCode:description:]
+ +[_DPServerError errorWithCode:underlyingError:description:]
+ -[_DPDatabaseRecorder reportCoreAnalyticsExecutionStage:key:error:count:]
+ -[_DPDediscoReporter reportCoreAnalyticsExecutionStage:error:key:count:]
+ -[_DPDiagnosticsAndUsageTransparencyLog shouldHideMPCParameters]
+ -[_DPPrivacyBudget initializeBudgetRecordUnsafeFrom:]
+ -[_DPPrivacyBudget maxBalance]
+ -[_DPServer reportCoreAnalyticsExecutionStage:error:key:count:]
+ -[_DPServer shouldNotRecord:forKey:count:]
+ -[_DPServer shouldNotRecord:forKey:count:].cold.1
+ -[_DPServer shouldNotRecord:forKey:count:].cold.2
+ GCC_except_table21
+ GCC_except_table30
+ GCC_except_table32
+ OBJC_IVAR_$__DPDiagnosticsAndUsageTransparencyLog._shouldHideMPCParameters
+ _OBJC_CLASS_$__DPDatabaseRecorderError
+ _OBJC_CLASS_$__DPDediscoReporterError
+ _OBJC_CLASS_$__DPServerError
+ _OBJC_METACLASS_$__DPDatabaseRecorderError
+ _OBJC_METACLASS_$__DPDediscoReporterError
+ _OBJC_METACLASS_$__DPServerError
+ __46-[_DPDatabaseRecorder recordStrings:metadata:]_block_invoke.56
+ __46-[_DPDatabaseRecorder recordStrings:metadata:]_block_invoke.56.cold.1
+ __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.34
+ __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.34.cold.1
+ __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.34.cold.2
+ __DPCoreAnalyticsCommonKey
+ __DPCoreAnalyticsEvent_Reach
+ __DPCoreAnalyticsField_Count
+ __DPCoreAnalyticsField_ErrorCode
+ __DPCoreAnalyticsField_ErrorDomain
+ __DPCoreAnalyticsField_ExecutionStage
+ __DPCoreAnalyticsField_TaskId
+ __DPDatabaseRecorderErrorDomain
+ __DPDediscoReporterErrorDomain
+ __DPServerErrorDomain
+ __OBJC_$_CLASS_METHODS__DPDatabaseRecorderError
+ __OBJC_$_CLASS_METHODS__DPDediscoReporterError
+ __OBJC_$_CLASS_METHODS__DPServerError
+ __OBJC_CLASS_RO_$__DPDatabaseRecorderError
+ __OBJC_CLASS_RO_$__DPDediscoReporterError
+ __OBJC_CLASS_RO_$__DPServerError
+ __OBJC_METACLASS_RO_$__DPDatabaseRecorderError
+ __OBJC_METACLASS_RO_$__DPDediscoReporterError
+ __OBJC_METACLASS_RO_$__DPServerError
+ ___assert_rtn
+ ___block_descriptor_56_e8_32s40s48s_e17_v16?0"NSError"8l
+ ___block_descriptor_80_e8_32s40s48s56s_e20_v20?0B8"NSError"12l
+ __block_literal_global.204
+ __block_literal_global.206
+ __block_literal_global.208
+ __block_literal_global.210
+ _kCollectionExcludingPrefixes
+ _kDPMetadataPINEWraparoundCheckCount
+ _kDPMetadataVDAFNumOfProofs
+ _kDPMetadataVDAFPrio3SumVectorBitWidth
+ _kDiagnosticsAndUsageTransparencyLogCollection
+ _kDiagnosticsAndUsageTransparencyLogDataSource
+ _kDiagnosticsAndUsageTransparencyLogDimension
+ _kDiagnosticsAndUsageTransparencyLogMetadata
+ _kDiagnosticsAndUsageTransparencyLogNoisedData
+ _kDiagnosticsAndUsageTransparencyLogSecretShare1
+ _kDiagnosticsAndUsageTransparencyLogSecretShare2
+ _kDiagnosticsAndUsageTransparencyLogServerAlgorithm
+ _kPrivateEvolutionReportName
+ _objc_msgSend$creditUnsafe:budgetWithName:
+ _objc_msgSend$debitUnsafe:budgetWithName:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initializeBudgetRecordUnsafeFrom:
+ _objc_msgSend$maxBalance
+ _objc_msgSend$missingEntitlementError
+ _objc_msgSend$reportCoreAnalyticsExecutionStage:error:key:count:
+ _objc_msgSend$reportCoreAnalyticsExecutionStage:error:key:count:isTelemetryAllowed:
+ _objc_msgSend$reportCoreAnalyticsExecutionStage:key:error:count:
+ _objc_msgSend$reportCoreAnalyticsExecutionStageWithCollector:executionStage:error:key:count:isTelemetryAllowed:
+ _objc_msgSend$shouldHideMPCParameters
+ _objc_msgSend$substringFromIndex:
+ _objc_msgSend$telemetryTaskIdFromKey:
+ _objc_msgSend$updateBudgetForRecords:withKey:refundAmount:inDatabase:
+ _objc_msgSend$updateEnhancedBudgetForRecords:withKey:refundAmount:inDatabase:
+ _objc_msgSend$updateSimpleBudgetForRecords:withKey:refundAmount:inDatabase:
- +[_DPLHBitacoraLogger donateEventToBitacoraForKey:eventPhase:uuid:succeeded:errorCode:errorMessage:aggregateFunction:count:telemetryAllowed:].cold.1
- +[_DPPrivacyBudget updateBudgetForRecords:withKey:inDatabase:]
- +[_DPPrivacyBudget updateEnhancedBudgetForRecords:withKey:inDatabase:]
- +[_DPPrivacyBudget updateSimpleBudgetForRecords:withKey:inDatabase:]
- +[_DPServer shouldNotRecord:forKey:count:]
- +[_DPServer shouldNotRecord:forKey:count:].cold.1
- +[_DPServer shouldNotRecord:forKey:count:].cold.2
- -[_DPDatabaseRecorder donateRandomizationEventToBitacoraForKey:succeeded:errorCode:count:]
- -[_DPDiagnosticsAndUsageTransparencyLog filterMetadataFieldsInSimplifiedLog:]
- -[_DPServer donateDonationReceivedEventToBitacoraForKey:succeeded:count:]
- -[_DPServer donateEventToCoreAnalytics:succeeded:count:]
- GCC_except_table0
- GCC_except_table15
- GCC_except_table28
- __46-[_DPDatabaseRecorder recordStrings:metadata:]_block_invoke.33
- __46-[_DPDatabaseRecorder recordStrings:metadata:]_block_invoke.33.cold.1
- __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.35
- __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.35.cold.1
- __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.35.cold.2
- __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.cold.1
- __DPCoreAnalyticsEvent_PhaseCount
- __DPCoreAnalyticsField_Counts
- __DPCoreAnalyticsField_Phase
- __DPCoreAnalyticsField_Status
- __DPCoreAnalyticsField_TaskName
- ___block_descriptor_64_e8_32s40s48s56s_e17_v16?0"NSError"8l
- ___block_descriptor_64_e8_32s40s_e20_v20?0B8"NSError"12l
- ___getLBFEventManagerClass_block_invoke
- __block_literal_global.195
- __block_literal_global.197
- __block_literal_global.199
- __block_literal_global.201
- __getLBFEventManagerClass_block_invoke.cold.1
- _objc_msgSend$addDprivacydEvent:identifiers:error:
- _objc_msgSend$bitacoraDprivacydEventWithEventPhase:uuid:succeeded:errorCode:errorMessage:aggregateFunction:count:
- _objc_msgSend$donateDonationReceivedEventToBitacoraForKey:succeeded:count:
- _objc_msgSend$donateEventToBitacoraForKey:eventPhase:uuid:succeeded:errorCode:errorMessage:aggregateFunction:count:telemetryAllowed:
- _objc_msgSend$donateEventToCoreAnalytics:succeeded:count:
- _objc_msgSend$donateRandomizationEventToBitacoraForKey:succeeded:errorCode:count:
- _objc_msgSend$filterMetadataFieldsInSimplifiedLog:
- _objc_msgSend$keyName
- _objc_msgSend$numberWithInt:
- _objc_msgSend$trialIdentifiersForKey:
- _objc_msgSend$updateBudgetForRecords:withKey:inDatabase:
- _objc_msgSend$updateEnhancedBudgetForRecords:withKey:inDatabase:
- _objc_msgSend$updateSimpleBudgetForRecords:withKey:inDatabase:
- getLBFEventManagerClass.softClass

```
