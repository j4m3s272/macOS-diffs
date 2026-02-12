## Sleep

> `/System/Library/PrivateFrameworks/Sleep.framework/Versions/A/Sleep`

```diff

-6200.2.14.0.0
-  __TEXT.__text: 0x60f6c
+6200.3.10.0.0
+  __TEXT.__text: 0x61044
   __TEXT.__auth_stubs: 0x4c0
-  __TEXT.__objc_methlist: 0x724c
+  __TEXT.__objc_methlist: 0x727c
   __TEXT.__const: 0x250
-  __TEXT.__cstring: 0x4a32
+  __TEXT.__cstring: 0x4a87
   __TEXT.__gcc_except_tab: 0x898
   __TEXT.__oslogstring: 0x42bb
   __TEXT.__unwind_info: 0x1c78
   __TEXT.__objc_classname: 0xe4f
-  __TEXT.__objc_methname: 0x11186
+  __TEXT.__objc_methname: 0x112b2
   __TEXT.__objc_methtype: 0x2419
-  __TEXT.__objc_stubs: 0xa380
+  __TEXT.__objc_stubs: 0xa3c0
   __DATA_CONST.__got: 0x4a0
-  __DATA_CONST.__const: 0xff0
+  __DATA_CONST.__const: 0xff8
   __DATA_CONST.__objc_classlist: 0x2f0
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0x190
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x36d0
+  __DATA_CONST.__objc_selrefs: 0x36f0
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x270
-  __DATA_CONST.__objc_arraydata: 0xa0
+  __DATA_CONST.__objc_arraydata: 0xa8
   __AUTH_CONST.__auth_got: 0x270
   __AUTH_CONST.__const: 0x2720
-  __AUTH_CONST.__cfstring: 0x5120
-  __AUTH_CONST.__objc_const: 0xbbb0
+  __AUTH_CONST.__cfstring: 0x51a0
+  __AUTH_CONST.__objc_const: 0xbc10
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH.__objc_data: 0x8c0
-  __DATA.__objc_ivar: 0x5e0
+  __DATA.__objc_ivar: 0x5e8
   __DATA.__data: 0x12c0
   __DATA_DIRTY.__objc_ivar: 0x64
   __DATA_DIRTY.__objc_data: 0x14a0

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1BC2D59C-F29A-3341-875E-02CC2C687E08
-  Functions: 2722
-  Symbols:   6304
+  UUID: 088FF0D7-8942-3DED-A177-48F332BB312D
+  Functions: 2726
+  Symbols:   6313
   CStrings:  0
 
Symbols:
+ -[HKSPAnalyticsDailyReportEvent isSleepScoreNotificationEnabled]
+ -[HKSPAnalyticsDailyReportEvent setIsSleepScoreNotificationEnabled:]
+ -[HKSPAnalyticsDailyReportEvent setSleepScoreLastNight:]
+ -[HKSPAnalyticsDailyReportEvent setSleepScoreNotificationThreshold:]
+ -[HKSPAnalyticsDailyReportEvent sleepScoreLastNight]
+ -[HKSPAnalyticsDailyReportEvent sleepScoreNotificationThreshold]
+ .str.324
+ .str.325
+ OBJC_IVAR_$_HKSPAnalyticsDailyReportEvent._isSleepScoreNotificationEnabled
+ OBJC_IVAR_$_HKSPAnalyticsDailyReportEvent._sleepScoreLastNight
+ OBJC_IVAR_$_HKSPAnalyticsDailyReportEvent._sleepScoreNotificationThreshold
+ _HKSPAnalyticsPayloadKeySleepNotificationSleepScore
+ __22-[HKSPChange isEqual:]_block_invoke.330
+ __22-[HKSPChange isEqual:]_block_invoke.334
+ __24-[HKSPProperty isEqual:]_block_invoke.309
+ __26-[HKSPSleepEvent isEqual:]_block_invoke.352
+ __26-[HKSPSleepEvent isEqual:]_block_invoke.356
+ __26-[HKSPSleepEvent isEqual:]_block_invoke.360
+ __26-[HKSPSleepEvent isEqual:]_block_invoke.364
+ __34-[HKSPSleepScheduleModel isEqual:]_block_invoke.303
+ __34-[HKSPSleepScheduleModel isEqual:]_block_invoke.307
+ __38-[HKSPLimitingScheduler scheduleTask:]_block_invoke.302
+ __38-[HKSPLimitingScheduler scheduleTask:]_block_invoke.303
+ __39-[HKSPSleepFocusConfiguration isEqual:]_block_invoke.315
+ __39-[HKSPSleepFocusConfiguration isEqual:]_block_invoke.319
+ __39-[HKSPSleepStore _confirmAwakeOnServer]_block_invoke.554
+ __39-[HKSPSleepStore connectSynchronously:]_block_invoke.349
+ __39-[HKSPXPCConnectionProvider connection]_block_invoke.315
+ __39-[HKSPXPCConnectionProvider connection]_block_invoke.317
+ __40-[HKSPDiagnostics _registerStateHandler]_block_invoke.303
+ __40-[HKSPSleepModeButtonModel setSelected:]_block_invoke.313
+ __40-[HKSPSleepModeButtonModel setSelected:]_block_invoke_2.314
+ __41-[HKSPSleepSchedule _unsortedOccurrences]_block_invoke.306
+ __43-[HKSPSleepStore _dismissSleepLockOnServer]_block_invoke.556
+ __44-[HKSPStateMachine notifyDelegateWithBlock:]_block_invoke.320
+ __45-[HKSPSensitiveUIMonitor _handleNotification]_block_invoke.315
+ __45-[HKSPSleepStore _dismissGoodMorningOnServer]_block_invoke.555
+ __46-[HKSPSleepStore _clearWidgetOverrideOnServer]_block_invoke.576
+ __46-[HKSPSleepWidgetManager invalidateRelevances]_block_invoke.331
+ __47-[HKSPResolvedSleepScheduleOccurrence isEqual:]_block_invoke.329
+ __47-[HKSPResolvedSleepScheduleOccurrence isEqual:]_block_invoke.333
+ __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.334
+ __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.337
+ __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.339
+ __47-[HKSPSleepStore _checkInWithCurrentSyncAnchor]_block_invoke.356
+ __47-[HKSPSleepStore _setSleepModeOnServer:reason:]_block_invoke.550
+ __48-[HKSPSleepStore _getSleepModeFromServerDoSync:]_block_invoke.404
+ __49-[HKSPSleepStore _sleepAlarmWasModifiedOnServer:]_block_invoke.563
+ __50-[HKSPSleepWidgetManager reloadWidgetsWithReason:]_block_invoke.328
+ __52-[HKSPSleepStore _getSleepScheduleFromServerDoSync:]_block_invoke.363
+ __52-[HKSPSleepStore _getSleepSettingsFromServerDoSync:]_block_invoke.377
+ __53-[HKSPObserverSet enumerateObserversWithFutureBlock:]_block_invoke.315
+ __53-[HKSPSleepStore createSleepFocusInState:completion:]_block_invoke.570
+ __53-[HKSPSleepStore deleteSleepFocusModeWithCompletion:]_block_invoke.574
+ __55-[HKSPSleepStore _getSleepEventRecordFromServerDoSync:]_block_invoke.385
+ __55-[HKSPSleepStore _getSleepWidgetStateFromServerDoSync:]_block_invoke.411
+ __57-[HKSPSleepStore _getSleepScheduleModelFromServerDoSync:]_block_invoke.393
+ __57-[HKSPSleepStore _getSleepScheduleStateFromServerDoSync:]_block_invoke.415
+ __59-[HKSPSleepStore _publishWakeUpResultsNotificationOnServer]_block_invoke.580
+ __59-[HKSPSleepStore _setWidgetOverrideStateOnServerWithState:]_block_invoke.575
+ __60-[HKSPSleepStore _saveCurrentSleepScheduleOnServer:options:]_block_invoke.416
+ __60-[HKSPSleepStore _saveCurrentSleepSettingsOnServer:options:]_block_invoke.451
+ __63-[HKSPSleepStore _saveCurrentSleepEventRecordOnServer:options:]_block_invoke.547
+ __63-[HKSPSleepStore _sleepAlarmWasDismissedOnDateOnServer:source:]_block_invoke.559
+ __64-[HKSPSleepStore _sleepAlarmWasSnoozedUntilDateOnServer:source:]_block_invoke.560
+ __64-[HKSPXPCConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.305
+ __64-[HKSPXPCConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.308
+ __67-[HKSPMutableSleepSchedule _updateBackingOccurrencesForOccurrence:]_block_invoke.578
+ __70-[HKSPSleepStore _publishNotificationOnServerWithIdentifier:userInfo:]_block_invoke.566
+ __72-[HKSPSleepStore _setLockScreenOverrideStateOnServerWithState:userInfo:]_block_invoke.567
+ __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.309
+ __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.313
+ __78-[HKSPDictionaryDiff initWithOriginalDictionary:updatedDictionary:keysToDiff:]_block_invoke.354
+ __87-[HKSPDNDConfigurationService modeConfigurationService:didReceiveAvailableModesUpdate:]_block_invoke.321
+ __HKSPGenerateChangeSetBetweenObjects_block_invoke.435
+ __HKSPObjectsAreEquivalentWithTransformer_block_invoke.413
+ __block_literal_global.310
+ __block_literal_global.311
+ __block_literal_global.312
+ __block_literal_global.313
+ __block_literal_global.318
+ __block_literal_global.324
+ __block_literal_global.326
+ __block_literal_global.328
+ __block_literal_global.343
+ __block_literal_global.345
+ __block_literal_global.347
+ __block_literal_global.362
+ __block_literal_global.364
+ __block_literal_global.376
+ __block_literal_global.394
+ __block_literal_global.407
+ __block_literal_global.411
+ __block_literal_global.442
+ __block_literal_global.575
+ __block_literal_global.580
+ _objc_msgSend$isSleepScoreNotificationEnabled
+ _objc_msgSend$sleepScoreLastNight
+ _objc_msgSend$sleepScoreNotificationThreshold
- -[HKSPAnalyticsDailyReportEvent setWakeUpResultsEnabled:]
- -[HKSPAnalyticsDailyReportEvent wakeUpResultsEnabled]
- .str.315
- .str.316
- OBJC_IVAR_$_HKSPAnalyticsDailyReportEvent._wakeUpResultsEnabled
- __22-[HKSPChange isEqual:]_block_invoke.321
- __22-[HKSPChange isEqual:]_block_invoke.325
- __24-[HKSPProperty isEqual:]_block_invoke.300
- __26-[HKSPSleepEvent isEqual:]_block_invoke.343
- __26-[HKSPSleepEvent isEqual:]_block_invoke.347
- __26-[HKSPSleepEvent isEqual:]_block_invoke.351
- __26-[HKSPSleepEvent isEqual:]_block_invoke.355
- __34-[HKSPSleepScheduleModel isEqual:]_block_invoke.294
- __34-[HKSPSleepScheduleModel isEqual:]_block_invoke.298
- __38-[HKSPLimitingScheduler scheduleTask:]_block_invoke.293
- __38-[HKSPLimitingScheduler scheduleTask:]_block_invoke.294
- __39-[HKSPSleepFocusConfiguration isEqual:]_block_invoke.306
- __39-[HKSPSleepFocusConfiguration isEqual:]_block_invoke.310
- __39-[HKSPSleepStore _confirmAwakeOnServer]_block_invoke.545
- __39-[HKSPSleepStore connectSynchronously:]_block_invoke.340
- __39-[HKSPXPCConnectionProvider connection]_block_invoke.306
- __39-[HKSPXPCConnectionProvider connection]_block_invoke.308
- __40-[HKSPDiagnostics _registerStateHandler]_block_invoke.294
- __40-[HKSPSleepModeButtonModel setSelected:]_block_invoke.304
- __40-[HKSPSleepModeButtonModel setSelected:]_block_invoke_2.305
- __41-[HKSPSleepSchedule _unsortedOccurrences]_block_invoke.297
- __43-[HKSPSleepStore _dismissSleepLockOnServer]_block_invoke.547
- __44-[HKSPStateMachine notifyDelegateWithBlock:]_block_invoke.311
- __45-[HKSPSensitiveUIMonitor _handleNotification]_block_invoke.306
- __45-[HKSPSleepStore _dismissGoodMorningOnServer]_block_invoke.546
- __46-[HKSPSleepStore _clearWidgetOverrideOnServer]_block_invoke.567
- __46-[HKSPSleepWidgetManager invalidateRelevances]_block_invoke.322
- __47-[HKSPResolvedSleepScheduleOccurrence isEqual:]_block_invoke.320
- __47-[HKSPResolvedSleepScheduleOccurrence isEqual:]_block_invoke.324
- __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.325
- __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.328
- __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.330
- __47-[HKSPSleepStore _checkInWithCurrentSyncAnchor]_block_invoke.347
- __47-[HKSPSleepStore _setSleepModeOnServer:reason:]_block_invoke.541
- __48-[HKSPSleepStore _getSleepModeFromServerDoSync:]_block_invoke.395
- __49-[HKSPSleepStore _sleepAlarmWasModifiedOnServer:]_block_invoke.554
- __50-[HKSPSleepWidgetManager reloadWidgetsWithReason:]_block_invoke.319
- __52-[HKSPSleepStore _getSleepScheduleFromServerDoSync:]_block_invoke.354
- __52-[HKSPSleepStore _getSleepSettingsFromServerDoSync:]_block_invoke.368
- __53-[HKSPObserverSet enumerateObserversWithFutureBlock:]_block_invoke.306
- __53-[HKSPSleepStore createSleepFocusInState:completion:]_block_invoke.561
- __53-[HKSPSleepStore deleteSleepFocusModeWithCompletion:]_block_invoke.565
- __55-[HKSPSleepStore _getSleepEventRecordFromServerDoSync:]_block_invoke.376
- __55-[HKSPSleepStore _getSleepWidgetStateFromServerDoSync:]_block_invoke.402
- __57-[HKSPSleepStore _getSleepScheduleModelFromServerDoSync:]_block_invoke.384
- __57-[HKSPSleepStore _getSleepScheduleStateFromServerDoSync:]_block_invoke.406
- __59-[HKSPSleepStore _publishWakeUpResultsNotificationOnServer]_block_invoke.571
- __59-[HKSPSleepStore _setWidgetOverrideStateOnServerWithState:]_block_invoke.566
- __60-[HKSPSleepStore _saveCurrentSleepScheduleOnServer:options:]_block_invoke.407
- __60-[HKSPSleepStore _saveCurrentSleepSettingsOnServer:options:]_block_invoke.442
- __63-[HKSPSleepStore _saveCurrentSleepEventRecordOnServer:options:]_block_invoke.538
- __63-[HKSPSleepStore _sleepAlarmWasDismissedOnDateOnServer:source:]_block_invoke.550
- __64-[HKSPSleepStore _sleepAlarmWasSnoozedUntilDateOnServer:source:]_block_invoke.551
- __64-[HKSPXPCConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.296
- __64-[HKSPXPCConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.299
- __67-[HKSPMutableSleepSchedule _updateBackingOccurrencesForOccurrence:]_block_invoke.569
- __70-[HKSPSleepStore _publishNotificationOnServerWithIdentifier:userInfo:]_block_invoke.557
- __72-[HKSPSleepStore _setLockScreenOverrideStateOnServerWithState:userInfo:]_block_invoke.558
- __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.295
- __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.300
- __78-[HKSPDictionaryDiff initWithOriginalDictionary:updatedDictionary:keysToDiff:]_block_invoke.345
- __87-[HKSPDNDConfigurationService modeConfigurationService:didReceiveAvailableModesUpdate:]_block_invoke.312
- __HKSPGenerateChangeSetBetweenObjects_block_invoke.426
- __HKSPObjectsAreEquivalentWithTransformer_block_invoke.404
- __block_literal_global.294
- __block_literal_global.295
- __block_literal_global.297
- __block_literal_global.300
- __block_literal_global.301
- __block_literal_global.302
- __block_literal_global.308
- __block_literal_global.319
- __block_literal_global.327
- __block_literal_global.334
- __block_literal_global.338
- __block_literal_global.353
- __block_literal_global.355
- __block_literal_global.367
- __block_literal_global.385
- __block_literal_global.398
- __block_literal_global.402
- __block_literal_global.433
- __block_literal_global.566
- __block_literal_global.571
- _objc_msgSend$wakeUpResultsEnabled

```
