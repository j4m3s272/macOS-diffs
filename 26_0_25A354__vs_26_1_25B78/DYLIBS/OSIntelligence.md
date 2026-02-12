## OSIntelligence

> `/System/Library/PrivateFrameworks/OSIntelligence.framework/Versions/A/OSIntelligence`

```diff

-222.0.3.0.0
-  __TEXT.__text: 0x17680
+234.40.6.0.0
+  __TEXT.__text: 0x18104
   __TEXT.__auth_stubs: 0x400
-  __TEXT.__objc_methlist: 0x1f38
-  __TEXT.__const: 0x148
-  __TEXT.__cstring: 0x14fa
-  __TEXT.__gcc_except_tab: 0x5d4
-  __TEXT.__oslogstring: 0x158b
-  __TEXT.__unwind_info: 0x958
+  __TEXT.__objc_methlist: 0x2000
+  __TEXT.__const: 0x160
+  __TEXT.__cstring: 0x15d7
+  __TEXT.__gcc_except_tab: 0x5d0
+  __TEXT.__oslogstring: 0x16b6
+  __TEXT.__unwind_info: 0x980
   __TEXT.__objc_classname: 0x416
-  __TEXT.__objc_methname: 0x3a5e
-  __TEXT.__objc_methtype: 0xa65
-  __TEXT.__objc_stubs: 0x2820
-  __DATA_CONST.__got: 0x1a8
+  __TEXT.__objc_methname: 0x3c89
+  __TEXT.__objc_methtype: 0xa75
+  __TEXT.__objc_stubs: 0x28c0
+  __DATA_CONST.__got: 0x198
   __DATA_CONST.__const: 0x178
   __DATA_CONST.__objc_classlist: 0xd8
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xfa8
+  __DATA_CONST.__objc_selrefs: 0x1018
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0xa8
   __AUTH_CONST.__auth_got: 0x210
   __AUTH_CONST.__const: 0xed0
-  __AUTH_CONST.__cfstring: 0x1260
-  __AUTH_CONST.__objc_const: 0x2d50
+  __AUTH_CONST.__cfstring: 0x1300
+  __AUTH_CONST.__objc_const: 0x2db8
   __AUTH_CONST.__objc_intobj: 0x60
-  __AUTH.__objc_data: 0x190
-  __DATA.__objc_ivar: 0x1a0
+  __AUTH.__objc_data: 0x140
+  __DATA.__objc_ivar: 0x1a8
   __DATA.__data: 0x4e0
   __DATA.__bss: 0x8
-  __DATA_DIRTY.__objc_data: 0x6e0
+  __DATA_DIRTY.__objc_data: 0x730
   __DATA_DIRTY.__bss: 0xa0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/PowerLog.framework/Versions/A/PowerLog
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 476BFBFD-98EE-3563-A1BD-4442D5D38764
-  Functions: 840
-  Symbols:   1888
+  UUID: 1CC53619-C092-358D-8B1C-0C28CEC14C8E
+  Functions: 860
+  Symbols:   1921
   CStrings:  0
 
Symbols:
+ +[OSIUtilities currentBatteryLevelWithContext:]
+ +[_OSIBLMState isIBLMNotificationsDefaultOn]
+ +[_OSIBLMState loadCurrentIBLMNotificationsState]
+ +[_OSIBLMState saveCurrentIBLMNotificationsState:]
+ +[_OSITimeSeriesUtilities resampleTimeSeries:withMaxDays:withFrequency:]
+ -[_OSBatteryPredictor client:setIBLMNotificationsState:]
+ -[_OSBatteryPredictor timeToEmpty]
+ -[_OSIBLMAnalyticsHandler recordAnalyticsFeatureState:forCategory:]
+ -[_OSIBLMAnalyticsHandler recordFeatureNotificationState:]
+ -[_OSIBLMAnalyticsHandler recordFeatureNotificationState:].cold.1
+ -[_OSIBLMState client:setIBLMNotificationsState:]
+ -[_OSIBLMState client:setIBLMNotificationsState:].cold.1
+ -[_OSIBLMState isIBLMNotificationsCurrentlyEnabled]
+ -[_OSIBLManager currentNotificationsState]
+ -[_OSIBLManager handleEngagementNotification]
+ -[_OSIBLManager handlePPSTaskingStarted]
+ -[_OSIBLManager lastNotificationDate]
+ -[_OSIBLManager setCurrentNotificationsState:]
+ -[_OSIBLManager setLastNotificationDate:]
+ -[_OSIBLManager setTaskingPPSStartDate:]
+ -[_OSIBLManager shouldRunForShadowAnalytics]
+ -[_OSIBLManager taskingPPSStartDate]
+ -[_OSIBLManager triggerIBLMNotification]
+ -[_OSIBLManager updateNotificationsState:withError:]
+ GCC_except_table39
+ OBJC_IVAR_$__OSIBLManager._currentNotificationsState
+ OBJC_IVAR_$__OSIBLManager._lastNotificationDate
+ OBJC_IVAR_$__OSIBLManager._taskingPPSStartDate
+ _OUTLINED_FUNCTION_7
+ __27-[_OSBatteryPredictor init]_block_invoke.73
+ __27-[_OSBatteryPredictor init]_block_invoke.73.cold.1
+ __34-[_OSBatteryPredictor timeToEmpty]_block_invoke.106
+ __34-[_OSBatteryPredictor timeToEmpty]_block_invoke.cold.1
+ __41-[_OSIBLManager updateTrialOSIParameters]_block_invoke.81
+ __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.96
+ __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.96.cold.1
+ __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.96.cold.2
+ __46-[_OSBatteryPredictor overrideAllMitigations:]_block_invoke.94
+ __46-[_OSBatteryPredictor overrideAllMitigations:]_block_invoke.94.cold.1
+ __47-[_OSBatteryPredictor overrideCLPCMitigations:]_block_invoke.95
+ __47-[_OSBatteryPredictor overrideCLPCMitigations:]_block_invoke.95.cold.1
+ __50-[_OSBatteryPredictor recommendsAutoLPMWithError:]_block_invoke.101
+ __50-[_OSBatteryPredictor recommendsAutoLPMWithError:]_block_invoke.101.cold.1
+ __54-[_OSBatteryPredictor batteryLifeMitigationWithError:]_block_invoke.90
+ __54-[_OSBatteryPredictor batteryLifeMitigationWithError:]_block_invoke.90.cold.1
+ __54-[_OSIBLMAnalyticsHandler historicalDrainDataForDate:]_block_invoke.111
+ __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.100
+ __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.100.cold.1
+ __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.100.cold.2
+ __56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke.cold.1
+ __58-[_OSIBLMAnalyticsHandler historicalPluggedInDataForDate:]_block_invoke.115
+ __58-[_OSIBLMAnalyticsHandler historicalPluggedInDataForDate:]_block_invoke.116
+ __58-[_OSIBLMAnalyticsHandler historicalPluggedInDataForDate:]_block_invoke.116.cold.1
+ __58-[_OSIBLMAnalyticsHandler historicalPluggedInDataForDate:]_block_invoke.117
+ __62-[_OSBatteryPredictor highDayDrainAroundCurrentDateWithError:]_block_invoke.86
+ __62-[_OSBatteryPredictor highDayDrainAroundCurrentDateWithError:]_block_invoke.86.cold.1
+ __94-[_OSBatteryPredictor typicalBatteryLevelWithReferenceDays:aggregatedOverTimeWidth:withError:]_block_invoke.84
+ __94-[_OSBatteryPredictor typicalBatteryLevelWithReferenceDays:aggregatedOverTimeWidth:withError:]_block_invoke.84.cold.1
+ ___34-[_OSBatteryPredictor timeToEmpty]_block_invoke
+ ___40-[_OSIBLManager handlePPSTaskingStarted]_block_invoke
+ ___52-[_OSIBLManager updateNotificationsState:withError:]_block_invoke
+ ___56-[_OSBatteryPredictor client:setIBLMNotificationsState:]_block_invoke
+ ___block_descriptor_56_e8_32s40r48r_e55_v24?0"_OSBatteryTimeTillDischargeOutput"8"NSError"16l
+ _objc_msgSend$client:setIBLMNotificationsState:withHandler:
+ _objc_msgSend$currentBatteryLevelWithContext:
+ _objc_msgSend$handlePPSTaskingStarted
+ _objc_msgSend$isIBLMNotificationsCurrentlyEnabled
+ _objc_msgSend$isIBLMNotificationsDefaultOn
+ _objc_msgSend$predictedDischargeTime
+ _objc_msgSend$predictedTimeTillDischargeWithHandler:
+ _objc_msgSend$recordAnalyticsFeatureState:forCategory:
+ _objc_msgSend$recordFeatureNotificationState:
+ _objc_msgSend$saveCurrentIBLMNotificationsState:
+ _objc_msgSend$subarrayWithRange:
- +[_OSITimeSeriesUtilities resampleTimeSeries:withFrequency:]
- -[_OSIBLMAnalyticsHandler recordAnalyticsFeatureState:]
- -[_OSIBLManager firstTimeNotificationState]
- -[_OSIBLManager handleFirstTimeNotification]
- -[_OSIBLManager setFirstTimeNotificationState:]
- -[_OSINotificationManager notificationRequestWith:content:]
- -[_OSINotificationManager postNotificationWith:content:]
- GCC_except_table4
- GCC_except_table5
- OBJC_IVAR_$__OSIBLManager._firstTimeNotificationState
- _OBJC_CLASS_$_UNNotificationIcon
- __27-[_OSBatteryPredictor init]_block_invoke.72
- __27-[_OSBatteryPredictor init]_block_invoke.72.cold.1
- __41-[_OSIBLManager updateTrialOSIParameters]_block_invoke.67
- __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.95
- __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.95.cold.1
- __43-[_OSBatteryPredictor client:setIBLMState:]_block_invoke.95.cold.2
- __46-[_OSBatteryPredictor overrideAllMitigations:]_block_invoke.93
- __46-[_OSBatteryPredictor overrideAllMitigations:]_block_invoke.93.cold.1
- __47-[_OSBatteryPredictor overrideCLPCMitigations:]_block_invoke.94
- __47-[_OSBatteryPredictor overrideCLPCMitigations:]_block_invoke.94.cold.1
- __50-[_OSBatteryPredictor recommendsAutoLPMWithError:]_block_invoke.99
- __50-[_OSBatteryPredictor recommendsAutoLPMWithError:]_block_invoke.99.cold.1
- __54-[_OSBatteryPredictor batteryLifeMitigationWithError:]_block_invoke.89
- __54-[_OSBatteryPredictor batteryLifeMitigationWithError:]_block_invoke.89.cold.1
- __54-[_OSIBLMAnalyticsHandler historicalDrainDataForDate:]_block_invoke.105
- __56-[_OSINotificationManager postNotificationWith:content:]_block_invoke.cold.1
- __58-[_OSIBLMAnalyticsHandler historicalPluggedInDataForDate:]_block_invoke.109
- __58-[_OSIBLMAnalyticsHandler historicalPluggedInDataForDate:]_block_invoke.110
- __58-[_OSIBLMAnalyticsHandler historicalPluggedInDataForDate:]_block_invoke.110.cold.1
- __58-[_OSIBLMAnalyticsHandler historicalPluggedInDataForDate:]_block_invoke.111
- __62-[_OSBatteryPredictor highDayDrainAroundCurrentDateWithError:]_block_invoke.85
- __62-[_OSBatteryPredictor highDayDrainAroundCurrentDateWithError:]_block_invoke.85.cold.1
- __94-[_OSBatteryPredictor typicalBatteryLevelWithReferenceDays:aggregatedOverTimeWidth:withError:]_block_invoke.83
- __94-[_OSBatteryPredictor typicalBatteryLevelWithReferenceDays:aggregatedOverTimeWidth:withError:]_block_invoke.83.cold.1
- ___56-[_OSINotificationManager postNotificationWith:content:]_block_invoke
- ___block_descriptor_40_e8_32w_e17_v16?0"NSError"8l
- ___kCFBooleanTrue
- __block_literal_global.75
- _objc_msgSend$iconNamed:
- _objc_msgSend$notificationRequestWith:content:
- _objc_msgSend$postIBLMFirstTimeNotification
- _objc_msgSend$recordAnalyticsFeatureState:
- _objc_msgSend$recordIBLMFirstUserNotificationTrigger:
- _objc_msgSend$setIcon:

```
