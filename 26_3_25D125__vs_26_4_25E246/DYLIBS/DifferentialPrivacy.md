## DifferentialPrivacy

> `/System/Library/PrivateFrameworks/DifferentialPrivacy.framework/Versions/A/DifferentialPrivacy`

```diff

-684.80.8.0.0
-  __TEXT.__text: 0x67e6c
-  __TEXT.__auth_stubs: 0x1020
-  __TEXT.__objc_methlist: 0x58c4
+684.100.59.0.2
+  __TEXT.__text: 0x67490
+  __TEXT.__auth_stubs: 0xff0
+  __TEXT.__objc_methlist: 0x5864
   __TEXT.__const: 0x9e8
-  __TEXT.__cstring: 0x4bcc
-  __TEXT.__oslogstring: 0x420b
-  __TEXT.__gcc_except_tab: 0xb48
+  __TEXT.__cstring: 0x466c
+  __TEXT.__oslogstring: 0x40aa
+  __TEXT.__gcc_except_tab: 0xb0c
   __TEXT.__ustring: 0x4
-  __TEXT.__dlopen_cstrs: 0x74
   __TEXT.__constg_swiftt: 0x300
   __TEXT.__swift5_typeref: 0x2b4
   __TEXT.__swift5_reflstr: 0x327

   __TEXT.__swift5_proto: 0x40
   __TEXT.__swift5_mpenum: 0x10
   __TEXT.__swift5_capture: 0x28
-  __TEXT.__unwind_info: 0x18e0
-  __TEXT.__eh_frame: 0x858
-  __TEXT.__objc_classname: 0xdbf
-  __TEXT.__objc_methname: 0x9d1f
-  __TEXT.__objc_methtype: 0x12de
-  __TEXT.__objc_stubs: 0x7d60
-  __DATA_CONST.__got: 0x838
-  __DATA_CONST.__const: 0x8b8
-  __DATA_CONST.__objc_classlist: 0x4b8
+  __TEXT.__unwind_info: 0x19a0
+  __TEXT.__eh_frame: 0x798
+  __TEXT.__objc_classname: 0xec3
+  __TEXT.__objc_methname: 0x9f4d
+  __TEXT.__objc_methtype: 0x13c7
+  __TEXT.__objc_stubs: 0x7d20
+  __DATA_CONST.__got: 0x820
+  __DATA_CONST.__const: 0x8a0
+  __DATA_CONST.__objc_classlist: 0x4b0
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x24f0
+  __DATA_CONST.__objc_selrefs: 0x24c0
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x2e8
   __DATA_CONST.__objc_arraydata: 0x108
-  __AUTH_CONST.__auth_got: 0x828
+  __AUTH_CONST.__auth_got: 0x810
   __AUTH_CONST.__auth_ptr: 0x1f8
-  __AUTH_CONST.__const: 0x11e0
-  __AUTH_CONST.__cfstring: 0x41a0
-  __AUTH_CONST.__objc_const: 0xafd8
+  __AUTH_CONST.__const: 0x11a0
+  __AUTH_CONST.__cfstring: 0x42c0
+  __AUTH_CONST.__objc_const: 0xaf38
   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH_CONST.__objc_intobj: 0x378
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0xec0
+  __AUTH.__objc_data: 0xe70
   __AUTH.__data: 0x168
   __DATA.__objc_ivar: 0x534
   __DATA.__data: 0x9c8

   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0x2588
   __DATA_DIRTY.__data: 0xc8
-  __DATA_DIRTY.__bss: 0x1d0
+  __DATA_DIRTY.__bss: 0x1b8
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/CrashReporterSupport.framework/Versions/A/CrashReporterSupport
   - /System/Library/PrivateFrameworks/InternalSwiftProtobuf.framework/Versions/A/InternalSwiftProtobuf
-  - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /System/Library/PrivateFrameworks/VDAF.framework/Versions/A/VDAF
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 1FC87855-010F-3F3D-BCEB-9FD93EBB6632
-  Functions: 2468
-  Symbols:   5577
+  UUID: 05346F37-89B8-3962-8DAD-291A53BE981A
+  Functions: 2476
+  Symbols:   5624
   CStrings:  0
 
Symbols:
+ +[_DPCoreAnalyticsCollector reportCoreAnalyticsExecutionStageForKey:executionStage:error:count:]
+ +[_DPCoreAnalyticsCollector setTestCollector:]
+ -[_DPBitValueRandomizer randomizeBitValues:forKey:error:]
+ -[_DPBitValueRandomizer randomizeStrings:forKey:error:]
+ -[_DPDaemonConnection recordBitValues:metadata:forKey:withReply:].cold.1
+ -[_DPDaemonConnection recordBitVectors:metadata:forKey:withReply:].cold.1
+ -[_DPDaemonConnection recordFloatVectors:metadata:forKey:withReply:].cold.1
+ -[_DPNumberRandomizer randomizeBitValues:forKey:error:]
+ -[_DPNumberRandomizer randomizeNumbers:forKey:error:]
+ -[_DPNumberRandomizer randomizeStrings:forKey:error:]
+ -[_DPOBHRandomizer randomizeBitValues:forKey:error:]
+ -[_DPOBHRandomizer randomizeStrings:forKey:error:]
+ -[_DPOHEBitValueRandomizer randomizeBitValues:forKey:error:]
+ -[_DPOHEBitValueRandomizer randomizeStrings:forKey:error:]
+ -[_DPPINERandomizer addNoiseToData:metadata:error:]
+ -[_DPPINERandomizer addNoiseToData:metadata:error:].cold.1
+ -[_DPPINERandomizer addNoiseToData:metadata:error:].cold.2
+ -[_DPPINERandomizer addNoiseToData:metadata:error:].cold.3
+ -[_DPPINERandomizer addNoiseToData:metadata:error:].cold.4
+ -[_DPPINERandomizer pineParameterWithMetadata:error:]
+ -[_DPPINERandomizer pineParameterWithMetadata:error:].cold.1
+ -[_DPPINERandomizer pineParameterWithMetadata:error:].cold.2
+ -[_DPPINERandomizer pineParameterWithMetadata:error:].cold.3
+ -[_DPPINERandomizer randomizeFloatVector:metadata:error:]
+ -[_DPPINERandomizer randomizeFloatVector:metadata:error:].cold.1
+ -[_DPPINERandomizer randomizeFloatVector:metadata:error:].cold.2
+ -[_DPPINERandomizer randomizeFloatVector:metadata:error:].cold.3
+ -[_DPPINERandomizer randomizeFloatVectors:metadata:forKey:error:]
+ -[_DPPINERandomizer randomizeFloatVectors:metadata:forKey:error:].cold.1
+ -[_DPPreambleRandomizer randomizeBitValues:metadata:forKey:error:]
+ -[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:error:]
+ -[_DPPrio3SumVectorRandomizer randomizeBitValues:metadata:forKey:error:]
+ -[_DPPrio3SumVectorRandomizer randomizeBitValues:metadata:forKey:error:].cold.1
+ -[_DPPrio3SumVectorRandomizer randomizeBitValues:metadata:forKey:error:].cold.2
+ -[_DPPrio3SumVectorRandomizer randomizeBitVectors:metadata:forKey:error:]
+ -[_DPPrio3SumVectorRandomizer randomizeBitVectors:metadata:forKey:error:].cold.1
+ -[_DPPrio3SumVectorRandomizer randomizeBitVectors:metadata:forKey:error:].cold.2
+ -[_DPPrioPiRapporValueRandomizer randomizeBitValues:forKey:error:]
+ -[_DPPrioPiRapporValueRandomizer randomizeBitValues:metadata:forKey:error:]
+ -[_DPPrioPiRapporValueRandomizer randomizeBitVectors:metadata:forKey:error:]
+ -[_DPPrioPiRapporValueRandomizer randomizeStrings:forKey:error:]
+ -[_DPPrioPlusPlusMetadataValueRandomizer randomizeBitValues:forKey:error:]
+ -[_DPPrioPlusPlusMetadataValueRandomizer randomizeBitVectors:forKey:error:]
+ -[_DPPrioPlusPlusMetadataValueRandomizer randomizeBitVectors:metadata:forKey:error:]
+ -[_DPPrioPlusPlusMetadataValueRandomizer randomizeStrings:forKey:error:]
+ -[_DPPrioPlusPlusMetricsValueRandomizer randomizeBitValues:forKey:error:]
+ -[_DPPrioPlusPlusMetricsValueRandomizer randomizeFloatVectors:forKey:error:]
+ -[_DPPrioPlusPlusMetricsValueRandomizer randomizeFloatVectors:metadata:forKey:error:]
+ -[_DPPrioPlusPlusMetricsValueRandomizer randomizeStrings:forKey:error:]
+ -[_DPPrioPlusPlusValueRandomizer randomizeBitValues:forKey:error:]
+ -[_DPPrioPlusPlusValueRandomizer randomizeFloatVectors:forKey:error:]
+ -[_DPPrioPlusPlusValueRandomizer randomizeFloatVectors:metadata:forKey:error:]
+ -[_DPPrioPlusPlusValueRandomizer randomizeStrings:forKey:error:]
+ -[_DPPrioValueRandomizer randomizeBitValues:forKey:error:]
+ -[_DPPrioValueRandomizer randomizeBitValues:metadata:forKey:error:]
+ -[_DPPrioValueRandomizer randomizeBitValues:metadata:forKey:error:].cold.1
+ -[_DPPrioValueRandomizer randomizeBitValues:metadata:forKey:error:].cold.2
+ -[_DPPrioValueRandomizer randomizeBitValues:metadata:forKey:error:].cold.3
+ -[_DPPrioValueRandomizer randomizeBitVectors:metadata:forKey:error:]
+ -[_DPPrioValueRandomizer randomizeBitVectors:metadata:forKey:error:].cold.1
+ -[_DPPrioValueRandomizer randomizeBitVectors:metadata:forKey:error:].cold.2
+ -[_DPPrioValueRandomizer randomizeBitVectors:metadata:forKey:error:].cold.3
+ -[_DPPrioValueRandomizer randomizeStrings:forKey:error:]
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_9
+ __46-[_DPDatabaseRecorder recordStrings:metadata:]_block_invoke.57
+ __46-[_DPDatabaseRecorder recordStrings:metadata:]_block_invoke.57.cold.1
+ __65-[_DPDaemonConnection recordBitValues:metadata:forKey:withReply:]_block_invoke.14
+ __65-[_DPDaemonConnection recordBitValues:metadata:forKey:withReply:]_block_invoke.14.cold.1
+ __66-[_DPDaemonConnection recordBitVectors:metadata:forKey:withReply:]_block_invoke_2.cold.1
+ __67-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:error:]_block_invoke.cold.1
+ __67-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:error:]_block_invoke.cold.2
+ __67-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:error:]_block_invoke.cold.3
+ __67-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:error:]_block_invoke.cold.4
+ __68-[_DPDaemonConnection recordFloatVectors:metadata:forKey:withReply:]_block_invoke_2.cold.1
+ __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.35
+ __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.35.cold.1
+ __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.35.cold.2
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___66-[_DPDaemonConnection recordBitVectors:metadata:forKey:withReply:]_block_invoke_2
+ ___67-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:error:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e17_v16?0"NSError"8l
+ ___block_descriptor_48_e8_32s40bs_e20_v20?0B8"NSError"12l
+ ___block_descriptor_48_e8_32s40s_e17_v16?0"NSError"8l
+ ___block_descriptor_72_e8_32s40s48s56s64r_e23_v32?0"NSData"8Q16^B24l
+ ___block_descriptor_72_e8_32s40s48s_e20_v20?0B8"NSError"12l
+ __testCollector
+ _objc_msgSend$UUIDString
+ _objc_msgSend$addNoiseToData:metadata:error:
+ _objc_msgSend$init
+ _objc_msgSend$pineParameterWithMetadata:error:
+ _objc_msgSend$randomZeroMeanFloatVectorWithLength:stddev:
+ _objc_msgSend$randomizeBitValues:forKey:error:
+ _objc_msgSend$randomizeBitValues:metadata:forKey:error:
+ _objc_msgSend$randomizeBitVectors:forKey:error:
+ _objc_msgSend$randomizeBitVectors:metadata:forKey:error:
+ _objc_msgSend$randomizeFloatVector:metadata:error:
+ _objc_msgSend$randomizeFloatVectors:forKey:error:
+ _objc_msgSend$randomizeFloatVectors:metadata:forKey:error:
+ _objc_msgSend$randomizeNumbers:forKey:error:
+ _objc_msgSend$randomizeNumbers:metadata:forKey:error:
+ _objc_msgSend$randomizeNumbersVectors:forKey:error:
+ _objc_msgSend$randomizeNumbersVectors:metadata:forKey:error:
+ _objc_msgSend$randomizeStrings:forKey:error:
+ _objc_msgSend$randomizeStrings:metadata:forKey:error:
+ _objc_msgSend$reportCoreAnalyticsExecutionStageForKey:executionStage:error:count:
- +[_DPLHBitacoraLogger bitacoraDprivacydEventWithEventPhase:uuid:succeeded:errorCode:errorMessage:aggregateFunction:count:]
- +[_DPLHBitacoraLogger bitacoraDprivacydEventWithEventPhase:uuid:succeeded:errorCode:errorMessage:aggregateFunction:count:].cold.1
- +[_DPLHBitacoraLogger bitacoraDprivacydEventWithEventPhase:uuid:succeeded:errorCode:errorMessage:aggregateFunction:count:].cold.2
- +[_DPLHBitacoraLogger donateEventToBitacoraForKey:eventPhase:uuid:succeeded:errorCode:errorMessage:aggregateFunction:count:telemetryAllowed:]
- +[_DPLHBitacoraLogger trialIdentifiersForKey:]
- +[_DPServer missingEntitlementError]
- -[_DPBitValueRandomizer randomizeBitValues:forKey:]
- -[_DPBitValueRandomizer randomizeStrings:forKey:]
- -[_DPDatabaseRecorder reportCoreAnalyticsExecutionStage:key:error:count:]
- -[_DPDediscoReporter reportCoreAnalyticsExecutionStage:error:key:count:]
- -[_DPNumberRandomizer randomizeBitValues:forKey:]
- -[_DPNumberRandomizer randomizeNumbers:forKey:]
- -[_DPNumberRandomizer randomizeStrings:forKey:]
- -[_DPOBHRandomizer randomizeBitValues:forKey:]
- -[_DPOBHRandomizer randomizeStrings:forKey:]
- -[_DPOHEBitValueRandomizer randomizeBitValues:forKey:]
- -[_DPOHEBitValueRandomizer randomizeStrings:forKey:]
- -[_DPPINERandomizer addNoiseToData:metadata:]
- -[_DPPINERandomizer addNoiseToData:metadata:].cold.1
- -[_DPPINERandomizer addNoiseToData:metadata:].cold.2
- -[_DPPINERandomizer addNoiseToData:metadata:].cold.3
- -[_DPPINERandomizer pineParameterWithMetadata:]
- -[_DPPINERandomizer pineParameterWithMetadata:].cold.1
- -[_DPPINERandomizer pineParameterWithMetadata:].cold.2
- -[_DPPINERandomizer randomizeFloatVector:metadata:]
- -[_DPPINERandomizer randomizeFloatVector:metadata:].cold.1
- -[_DPPINERandomizer randomizeFloatVector:metadata:].cold.2
- -[_DPPINERandomizer randomizeFloatVector:metadata:].cold.3
- -[_DPPINERandomizer randomizeFloatVectors:metadata:forKey:]
- -[_DPPINERandomizer randomizeFloatVectors:metadata:forKey:].cold.1
- -[_DPPINERandomizer randomizeFloatVectors:metadata:forKey:].cold.2
- -[_DPPreambleRandomizer randomizeBitValues:metadata:forKey:]
- -[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:]
- -[_DPPrio3SumVectorRandomizer randomizeBitValues:metadata:forKey:]
- -[_DPPrio3SumVectorRandomizer randomizeBitValues:metadata:forKey:].cold.1
- -[_DPPrio3SumVectorRandomizer randomizeBitValues:metadata:forKey:].cold.2
- -[_DPPrio3SumVectorRandomizer randomizeBitVectors:metadata:forKey:]
- -[_DPPrio3SumVectorRandomizer randomizeBitVectors:metadata:forKey:].cold.1
- -[_DPPrio3SumVectorRandomizer randomizeBitVectors:metadata:forKey:].cold.2
- -[_DPPrioPiRapporValueRandomizer randomizeBitValues:forKey:]
- -[_DPPrioPiRapporValueRandomizer randomizeBitValues:metadata:forKey:]
- -[_DPPrioPiRapporValueRandomizer randomizeBitVectors:metadata:forKey:]
- -[_DPPrioPiRapporValueRandomizer randomizeStrings:forKey:]
- -[_DPPrioPlusPlusMetadataValueRandomizer randomizeBitValues:forKey:]
- -[_DPPrioPlusPlusMetadataValueRandomizer randomizeBitVectors:forKey:]
- -[_DPPrioPlusPlusMetadataValueRandomizer randomizeBitVectors:metadata:forKey:]
- -[_DPPrioPlusPlusMetadataValueRandomizer randomizeStrings:forKey:]
- -[_DPPrioPlusPlusMetricsValueRandomizer randomizeBitValues:forKey:]
- -[_DPPrioPlusPlusMetricsValueRandomizer randomizeFloatVectors:forKey:]
- -[_DPPrioPlusPlusMetricsValueRandomizer randomizeFloatVectors:metadata:forKey:]
- -[_DPPrioPlusPlusMetricsValueRandomizer randomizeStrings:forKey:]
- -[_DPPrioPlusPlusValueRandomizer randomizeBitValues:forKey:]
- -[_DPPrioPlusPlusValueRandomizer randomizeFloatVectors:forKey:]
- -[_DPPrioPlusPlusValueRandomizer randomizeFloatVectors:metadata:forKey:]
- -[_DPPrioPlusPlusValueRandomizer randomizeStrings:forKey:]
- -[_DPPrioValueRandomizer randomizeBitValues:forKey:]
- -[_DPPrioValueRandomizer randomizeBitValues:metadata:forKey:]
- -[_DPPrioValueRandomizer randomizeBitValues:metadata:forKey:].cold.1
- -[_DPPrioValueRandomizer randomizeBitValues:metadata:forKey:].cold.2
- -[_DPPrioValueRandomizer randomizeBitValues:metadata:forKey:].cold.3
- -[_DPPrioValueRandomizer randomizeBitVectors:metadata:forKey:]
- -[_DPPrioValueRandomizer randomizeBitVectors:metadata:forKey:].cold.1
- -[_DPPrioValueRandomizer randomizeBitVectors:metadata:forKey:].cold.2
- -[_DPPrioValueRandomizer randomizeBitVectors:metadata:forKey:].cold.3
- -[_DPPrioValueRandomizer randomizeStrings:forKey:]
- -[_DPServer metadataMethodsAllowed]
- -[_DPServer reportCoreAnalyticsExecutionStage:error:key:count:]
- LighthouseBitacoraFrameworkLibraryCore.frameworkLibrary
- _LighthouseBitacoraFrameworkLibrary
- _OBJC_CLASS_$__DPLHBitacoraLogger
- _OBJC_METACLASS_$__DPLHBitacoraLogger
- __46-[_DPDatabaseRecorder recordStrings:metadata:]_block_invoke.56
- __46-[_DPDatabaseRecorder recordStrings:metadata:]_block_invoke.56.cold.1
- __61-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:]_block_invoke.cold.1
- __61-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:]_block_invoke.cold.2
- __61-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:]_block_invoke.cold.3
- __61-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:]_block_invoke.cold.4
- __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.34
- __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.34.cold.1
- __74-[_DPDediscoReporter reportToDediscoRecords:forKey:keyProperties:storage:]_block_invoke.34.cold.2
- __OBJC_$_CLASS_METHODS__DPLHBitacoraLogger
- __OBJC_$_CLASS_METHODS__DPServer
- __OBJC_CLASS_RO_$__DPLHBitacoraLogger
- __OBJC_METACLASS_RO_$__DPLHBitacoraLogger
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- ___61-[_DPPreambleRandomizer randomizeBitVectors:metadata:forKey:]_block_invoke
- ___LighthouseBitacoraFrameworkLibraryCore_block_invoke
- ___block_descriptor_40_e8_32r_e5_v8?0l
- ___block_descriptor_56_e8_32s40s48bs_e20_v20?0B8"NSError"12l
- ___block_descriptor_56_e8_32s40s48s_e17_v16?0"NSError"8l
- ___block_descriptor_64_e8_32s40s48s56s_e23_v32?0"NSData"8Q16^B24l
- ___block_descriptor_80_e8_32s40s48s56s_e20_v20?0B8"NSError"12l
- ___copy_helper_block_e8_32s40s48s56s
- ___getLBFDprivacydEventClass_block_invoke
- ___getLBFTrialIdentifiersClass_block_invoke
- __block_literal_global.10
- __block_literal_global.8
- __getLBFDprivacydEventClass_block_invoke.cold.1
- __getLBFTrialIdentifiersClass_block_invoke.cold.1
- __sl_dlopen
- _abort_report_np
- _audit_stringLighthouseBitacoraFramework
- _memset
- _objc_getClass
- _objc_msgSend$addNoiseToData:metadata:
- _objc_msgSend$currentConnection
- _objc_msgSend$initWithBMLTTaskID:deploymentID:
- _objc_msgSend$initWithEventPhase:eventUUID:succeeded:error:aggregateFunction:count:
- _objc_msgSend$metadataMethodsAllowed
- _objc_msgSend$missingEntitlementError
- _objc_msgSend$pineParameterWithMetadata:
- _objc_msgSend$randomizeBitValues:forKey:
- _objc_msgSend$randomizeBitValues:metadata:forKey:
- _objc_msgSend$randomizeBitVectors:forKey:
- _objc_msgSend$randomizeBitVectors:metadata:forKey:
- _objc_msgSend$randomizeFloatVectors:forKey:
- _objc_msgSend$randomizeFloatVectors:metadata:forKey:
- _objc_msgSend$randomizeNumbers:forKey:
- _objc_msgSend$randomizeNumbers:metadata:forKey:
- _objc_msgSend$randomizeNumbersVectors:forKey:
- _objc_msgSend$randomizeNumbersVectors:metadata:forKey:
- _objc_msgSend$randomizeStrings:forKey:
- _objc_msgSend$randomizeStrings:metadata:forKey:
- _objc_msgSend$reportCoreAnalyticsExecutionStage:error:key:count:
- _objc_msgSend$reportCoreAnalyticsExecutionStage:key:error:count:
- _objc_retainAutoreleaseReturnValue
- getLBFDprivacydEventClass.softClass
- getLBFTrialIdentifiersClass.softClass

```
