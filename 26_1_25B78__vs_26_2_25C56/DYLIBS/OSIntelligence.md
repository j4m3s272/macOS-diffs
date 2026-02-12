## OSIntelligence

> `/System/Library/PrivateFrameworks/OSIntelligence.framework/Versions/A/OSIntelligence`

```diff

-234.40.6.0.0
-  __TEXT.__text: 0x18104
+234.60.6.0.0
+  __TEXT.__text: 0x186ec
   __TEXT.__auth_stubs: 0x400
-  __TEXT.__objc_methlist: 0x2000
+  __TEXT.__objc_methlist: 0x2058
   __TEXT.__const: 0x160
-  __TEXT.__cstring: 0x15d7
+  __TEXT.__cstring: 0x166b
   __TEXT.__gcc_except_tab: 0x5d0
-  __TEXT.__oslogstring: 0x16b6
-  __TEXT.__unwind_info: 0x980
+  __TEXT.__oslogstring: 0x176b
+  __TEXT.__unwind_info: 0x998
   __TEXT.__objc_classname: 0x416
-  __TEXT.__objc_methname: 0x3c89
-  __TEXT.__objc_methtype: 0xa75
-  __TEXT.__objc_stubs: 0x28c0
-  __DATA_CONST.__got: 0x198
-  __DATA_CONST.__const: 0x178
+  __TEXT.__objc_methname: 0x3e49
+  __TEXT.__objc_methtype: 0xaa8
+  __TEXT.__objc_stubs: 0x2920
+  __DATA_CONST.__got: 0x1a0
+  __DATA_CONST.__const: 0x198
   __DATA_CONST.__objc_classlist: 0xd8
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1018
+  __DATA_CONST.__objc_selrefs: 0x1058
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0xa8
   __AUTH_CONST.__auth_got: 0x210
   __AUTH_CONST.__const: 0xed0
-  __AUTH_CONST.__cfstring: 0x1300
-  __AUTH_CONST.__objc_const: 0x2db8
+  __AUTH_CONST.__cfstring: 0x1340
+  __AUTH_CONST.__objc_const: 0x2e18
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH.__objc_data: 0x140
-  __DATA.__objc_ivar: 0x1a8
+  __DATA.__objc_ivar: 0x1b0
   __DATA.__data: 0x4e0
   __DATA.__bss: 0x8
   __DATA_DIRTY.__objc_data: 0x730

   - /System/Library/PrivateFrameworks/PowerLog.framework/Versions/A/PowerLog
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1CC53619-C092-358D-8B1C-0C28CEC14C8E
-  Functions: 860
-  Symbols:   1921
+  UUID: 25099CFC-5C13-37F4-9273-3498796FF2C0
+  Functions: 867
+  Symbols:   1934
   CStrings:  0
 
Symbols:
+ +[OSIUtilities daysCrossingDailyDrainThreshold:overPastDays:fromDate:]
+ +[OSIUtilities drainPerDayFromDate:forNumberOfDays:]
+ +[OSIUtilities drainPerDayFromDate:forNumberOfDays:].cold.1
+ +[OSIUtilities logCompletion:]
+ +[OSIUtilities logCompletion:].cold.1
+ +[OSIUtilities logCompletion:].cold.2
+ +[_OSITimeSeriesUtilities resampleTimeSeries:withStartDate:withEndDate:withFrequency:]
+ +[_OSITimeSeriesUtilities sortedVerifiedDatesFrom:withStartDate:withEndDate:]
+ -[_OSIBLManager evaluateForHighDailyDrainInPastOnDate:overPastDays:]
+ -[_OSIBLManager hasHighDailyDrainBehavior]
+ -[_OSIBLManager hasHighDailyDrain]
+ -[_OSIBLManager lastEvaluationDateForHighDailyDrain]
+ -[_OSIBLManager setHasHighDailyDrain:]
+ -[_OSIBLManager setLastEvaluationDateForHighDailyDrain:]
+ GCC_except_table11
+ GCC_except_table18
+ OBJC_IVAR_$__OSIBLManager._hasHighDailyDrain
+ OBJC_IVAR_$__OSIBLManager._lastEvaluationDateForHighDailyDrain
+ __41-[_OSIBLManager updateTrialOSIParameters]_block_invoke.87
+ __48-[_OSBatteryDrainPredictor lastBatteryLevelDate]_block_invoke.52
+ __49-[_OSBatteryDrainPredictor firstBatteryLevelDate]_block_invoke.56
+ __49-[_OSBatteryDrainPredictor lastBatteryLevelValue]_block_invoke.59
+ ___52+[OSIUtilities drainPerDayFromDate:forNumberOfDays:]_block_invoke
+ ___52+[OSIUtilities drainPerDayFromDate:forNumberOfDays:]_block_invoke_2
+ ___52+[OSIUtilities drainPerDayFromDate:forNumberOfDays:]_block_invoke_3
+ ___block_descriptor_40_e23_v16?0"BPSCompletion"8l
+ __block_literal_global.56
+ _objc_msgSend$daysCrossingDailyDrainThreshold:overPastDays:fromDate:
+ _objc_msgSend$evaluateForHighDailyDrainInPastOnDate:overPastDays:
+ _objc_msgSend$sortedVerifiedDatesFrom:withStartDate:withEndDate:
- +[_OSITimeSeriesUtilities resampleTimeSeries:withMaxDays:withFrequency:]
- -[_OSBatteryDrainPredictor drainPerDayFromDate:forNumberOfDays:]
- -[_OSBatteryDrainPredictor drainPerDayFromDate:forNumberOfDays:].cold.1
- -[_OSBatteryDrainPredictor logCompletion:]
- -[_OSBatteryDrainPredictor logCompletion:].cold.1
- -[_OSBatteryDrainPredictor logCompletion:].cold.2
- GCC_except_table20
- GCC_except_table27
- __41-[_OSIBLManager updateTrialOSIParameters]_block_invoke.81
- __48-[_OSBatteryDrainPredictor lastBatteryLevelDate]_block_invoke.59
- __49-[_OSBatteryDrainPredictor firstBatteryLevelDate]_block_invoke.62
- __49-[_OSBatteryDrainPredictor lastBatteryLevelValue]_block_invoke.65
- __64-[_OSBatteryDrainPredictor drainPerDayFromDate:forNumberOfDays:]_block_invoke.56
- ___64-[_OSBatteryDrainPredictor drainPerDayFromDate:forNumberOfDays:]_block_invoke
- ___64-[_OSBatteryDrainPredictor drainPerDayFromDate:forNumberOfDays:]_block_invoke_2
- __block_literal_global.61

```
