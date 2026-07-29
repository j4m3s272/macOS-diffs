## OSIntelligence

> `/System/Library/PrivateFrameworks/OSIntelligence.framework/Versions/A/OSIntelligence`

```diff

-234.80.6.0.0
-  __TEXT.__text: 0x188a0
-  __TEXT.__auth_stubs: 0x420
-  __TEXT.__objc_methlist: 0x2070
-  __TEXT.__const: 0x158
-  __TEXT.__cstring: 0x1680
-  __TEXT.__oslogstring: 0x178d
-  __TEXT.__gcc_except_tab: 0x5d0
-  __TEXT.__unwind_info: 0x9a0
+234.100.15.0.0
+  __TEXT.__text: 0x19e08
+  __TEXT.__auth_stubs: 0x400
+  __TEXT.__objc_methlist: 0x2120
+  __TEXT.__const: 0x170
+  __TEXT.__cstring: 0x173e
+  __TEXT.__oslogstring: 0x1895
+  __TEXT.__gcc_except_tab: 0x61c
+  __TEXT.__unwind_info: 0xae8
   __TEXT.__objc_classname: 0x416
-  __TEXT.__objc_methname: 0x3ec4
-  __TEXT.__objc_methtype: 0xaa8
-  __TEXT.__objc_stubs: 0x29a0
+  __TEXT.__objc_methname: 0x40fc
+  __TEXT.__objc_methtype: 0xad1
+  __TEXT.__objc_stubs: 0x2a60
   __DATA_CONST.__got: 0x1a0
   __DATA_CONST.__const: 0x198
   __DATA_CONST.__objc_classlist: 0xd8
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1080
+  __DATA_CONST.__objc_selrefs: 0x10e0
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0xa8
-  __AUTH_CONST.__auth_got: 0x220
-  __AUTH_CONST.__const: 0xed0
-  __AUTH_CONST.__cfstring: 0x13a0
-  __AUTH_CONST.__objc_const: 0x2e18
+  __AUTH_CONST.__auth_got: 0x210
+  __AUTH_CONST.__const: 0xf80
+  __AUTH_CONST.__cfstring: 0x1400
+  __AUTH_CONST.__objc_const: 0x2eb8
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH.__objc_data: 0x140
-  __DATA.__objc_ivar: 0x1b0
+  __DATA.__objc_ivar: 0x1bc
   __DATA.__data: 0x4e0
   __DATA.__bss: 0x8
   __DATA_DIRTY.__objc_data: 0x730

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 21857D65-3475-3275-9D96-1FCAA79A0C21
-  Functions: 870
-  Symbols:   1942
+  UUID: F20E7154-08A2-38A5-88C2-46CA183BD5C0
+  Functions: 904
+  Symbols:   2008
   CStrings:  0
 
Symbols:
+ +[OSIUtilities hasEnoughBatteryDataWithMinimumDays:]
+ -[_OSBatteryPredictor inTypicalChargingLocationWithHandler:]
+ -[_OSBatteryPredictor inTypicalChargingLocation]
+ -[_OSBatteryPredictor inTypicalLocationWithHandler:]
+ -[_OSBatteryPredictor inTypicalLocation]
+ -[_OSIBLManager isHighDrainOverAggregatedMedianWithError:].cold.3
+ -[_OSIBLManager setStatModelConsultationThreshold:]
+ -[_OSIBLManager setStatModelDiffThreshold:]
+ -[_OSIBLManager setUseStatModel:]
+ -[_OSIBLManager statModelConsultationThreshold]
+ -[_OSIBLManager statModelDiffThreshold]
+ -[_OSIBLManager useStatModel]
+ -[_OSInactivityPredictionClient recordEngagementFrom:to:wasInterrupted:withPredictedMetadata:predictedOutput:withAdditionalParameters:withHandler:]
+ OBJC_IVAR_$__OSIBLManager._statModelConsultationThreshold
+ OBJC_IVAR_$__OSIBLManager._statModelDiffThreshold
+ OBJC_IVAR_$__OSIBLManager._useStatModel
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __147-[_OSInactivityPredictionClient recordEngagementFrom:to:wasInterrupted:withPredictedMetadata:predictedOutput:withAdditionalParameters:withHandler:]_block_invoke.cold.1
+ __27-[_OSBatteryPredictor init]_block_invoke.76
+ __27-[_OSBatteryPredictor init]_block_invoke.76.cold.1
+ __34-[_OSBatteryPredictor timeToEmpty]_block_invoke.109
+ __40-[_OSBatteryPredictor inTypicalLocation]_block_invoke.113
+ __40-[_OSBatteryPredictor inTypicalLocation]_block_invoke.cold.1
+ __41-[_OSIBLManager updateTrialOSIParameters]_block_invoke.96
+ __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.99
+ __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.99.cold.1
+ __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.99.cold.2
+ __46-[_OSBatteryPredictor overrideAllMitigations:]_block_invoke.97
+ __46-[_OSBatteryPredictor overrideAllMitigations:]_block_invoke.97.cold.1
+ __47-[_OSBatteryPredictor overrideCLPCMitigations:]_block_invoke.98
+ __47-[_OSBatteryPredictor overrideCLPCMitigations:]_block_invoke.98.cold.1
+ __48+[OSIUtilities loIAtBeginningAndEndOfIntervals:]_block_invoke.39
+ __48-[_OSBatteryDrainPredictor lastBatteryLevelDate]_block_invoke.55
+ __48-[_OSBatteryPredictor inTypicalChargingLocation]_block_invoke.115
+ __48-[_OSBatteryPredictor inTypicalChargingLocation]_block_invoke.cold.1
+ __49-[_OSBatteryDrainPredictor firstBatteryLevelDate]_block_invoke.59
+ __49-[_OSBatteryDrainPredictor lastBatteryLevelValue]_block_invoke.62
+ __50-[_OSBatteryPredictor recommendsAutoLPMWithError:]_block_invoke.104
+ __50-[_OSBatteryPredictor recommendsAutoLPMWithError:]_block_invoke.104.cold.1
+ __52+[OSIUtilities hasEnoughBatteryDataWithMinimumDays:]_block_invoke.67
+ __52+[OSIUtilities hasEnoughBatteryDataWithMinimumDays:]_block_invoke_2.cold.1
+ __52-[_OSBatteryPredictor inTypicalLocationWithHandler:]_block_invoke.cold.1
+ __54-[_OSBatteryPredictor batteryLifeMitigationWithError:]_block_invoke.93
+ __54-[_OSBatteryPredictor batteryLifeMitigationWithError:]_block_invoke.93.cold.1
+ __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.103
+ __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.103.cold.1
+ __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.103.cold.2
+ __60-[_OSBatteryPredictor inTypicalChargingLocationWithHandler:]_block_invoke.cold.1
+ __62-[_OSBatteryPredictor highDayDrainAroundCurrentDateWithError:]_block_invoke.89
+ __62-[_OSBatteryPredictor highDayDrainAroundCurrentDateWithError:]_block_invoke.89.cold.1
+ __94-[_OSBatteryPredictor typicalBatteryLevelWithReferenceDays:aggregatedOverTimeWidth:withError:]_block_invoke.87
+ __94-[_OSBatteryPredictor typicalBatteryLevelWithReferenceDays:aggregatedOverTimeWidth:withError:]_block_invoke.87.cold.1
+ ___147-[_OSInactivityPredictionClient recordEngagementFrom:to:wasInterrupted:withPredictedMetadata:predictedOutput:withAdditionalParameters:withHandler:]_block_invoke
+ ___40-[_OSBatteryPredictor inTypicalLocation]_block_invoke
+ ___48-[_OSBatteryPredictor inTypicalChargingLocation]_block_invoke
+ ___52+[OSIUtilities hasEnoughBatteryDataWithMinimumDays:]_block_invoke
+ ___52+[OSIUtilities hasEnoughBatteryDataWithMinimumDays:]_block_invoke_2
+ ___52-[_OSBatteryPredictor inTypicalLocationWithHandler:]_block_invoke
+ ___60-[_OSBatteryPredictor inTypicalChargingLocationWithHandler:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e17_v16?0"NSError"8l
+ ___block_descriptor_48_e8_32s40bs_e17_v16?0"NSError"8l
+ ___block_descriptor_64_e8_32s40s48r_e22_B16?0"BMStoreEvent"8l
+ ___copy_helper_block_e8_32b
+ ___copy_helper_block_e8_32s40b
+ ___copy_helper_block_e8_32s40s48r
+ ___destroy_helper_block_e8_32s40s
+ ___destroy_helper_block_e8_32s40s48r
+ __block_literal_global.59
+ __block_literal_global.66
+ _objc_msgSend$hasEnoughBatteryDataWithMinimumDays:
+ _objc_msgSend$inTypicalChargingLocation
+ _objc_msgSend$inTypicalChargingLocationWithHandler:
+ _objc_msgSend$inTypicalLocationWithHandler:
+ _objc_msgSend$isWeekend:
+ _objc_msgSend$recordEngagementFrom:to:wasInterrupted:withPredictedMetadata:predictedOutput:withAdditionalParameters:withHandler:
- _MGGetProductType
- __27-[_OSBatteryPredictor init]_block_invoke.73
- __27-[_OSBatteryPredictor init]_block_invoke.73.cold.1
- __34-[_OSBatteryPredictor timeToEmpty]_block_invoke.106
- __41-[_OSIBLManager updateTrialOSIParameters]_block_invoke.87
- __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.96
- __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.96.cold.1
- __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.96.cold.2
- __46-[_OSBatteryPredictor overrideAllMitigations:]_block_invoke.94
- __46-[_OSBatteryPredictor overrideAllMitigations:]_block_invoke.94.cold.1
- __47-[_OSBatteryPredictor overrideCLPCMitigations:]_block_invoke.95
- __47-[_OSBatteryPredictor overrideCLPCMitigations:]_block_invoke.95.cold.1
- __48+[OSIUtilities loIAtBeginningAndEndOfIntervals:]_block_invoke.36
- __48-[_OSBatteryDrainPredictor lastBatteryLevelDate]_block_invoke.52
- __49-[_OSBatteryDrainPredictor firstBatteryLevelDate]_block_invoke.56
- __49-[_OSBatteryDrainPredictor lastBatteryLevelValue]_block_invoke.59
- __50-[_OSBatteryPredictor recommendsAutoLPMWithError:]_block_invoke.101
- __50-[_OSBatteryPredictor recommendsAutoLPMWithError:]_block_invoke.101.cold.1
- __54-[_OSBatteryPredictor batteryLifeMitigationWithError:]_block_invoke.90
- __54-[_OSBatteryPredictor batteryLifeMitigationWithError:]_block_invoke.90.cold.1
- __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.100
- __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.100.cold.1
- __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.100.cold.2
- __62-[_OSBatteryPredictor highDayDrainAroundCurrentDateWithError:]_block_invoke.86
- __62-[_OSBatteryPredictor highDayDrainAroundCurrentDateWithError:]_block_invoke.86.cold.1
- __94-[_OSBatteryPredictor typicalBatteryLevelWithReferenceDays:aggregatedOverTimeWidth:withError:]_block_invoke.84
- __94-[_OSBatteryPredictor typicalBatteryLevelWithReferenceDays:aggregatedOverTimeWidth:withError:]_block_invoke.84.cold.1
- __block_literal_global.56
- _objc_retainAutoreleaseReturnValue

```
