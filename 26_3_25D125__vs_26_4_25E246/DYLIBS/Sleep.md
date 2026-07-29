## Sleep

> `/System/Library/PrivateFrameworks/Sleep.framework/Versions/A/Sleep`

```diff

-6200.4.9.0.0
-  __TEXT.__text: 0x61044
+6200.5.85.0.0
+  __TEXT.__text: 0x62060
   __TEXT.__auth_stubs: 0x4c0
-  __TEXT.__objc_methlist: 0x727c
-  __TEXT.__const: 0x250
-  __TEXT.__cstring: 0x4a87
-  __TEXT.__gcc_except_tab: 0x898
-  __TEXT.__oslogstring: 0x42bb
-  __TEXT.__unwind_info: 0x1c78
-  __TEXT.__objc_classname: 0xe4f
-  __TEXT.__objc_methname: 0x112b2
-  __TEXT.__objc_methtype: 0x2419
-  __TEXT.__objc_stubs: 0xa3c0
-  __DATA_CONST.__got: 0x4a0
-  __DATA_CONST.__const: 0xff8
-  __DATA_CONST.__objc_classlist: 0x2f0
+  __TEXT.__objc_methlist: 0x73bc
+  __TEXT.__const: 0x260
+  __TEXT.__cstring: 0x4b8c
+  __TEXT.__gcc_except_tab: 0x8ac
+  __TEXT.__oslogstring: 0x43fa
+  __TEXT.__unwind_info: 0x1cc8
+  __TEXT.__objc_classname: 0xe7a
+  __TEXT.__objc_methname: 0x11463
+  __TEXT.__objc_methtype: 0x2459
+  __TEXT.__objc_stubs: 0xa4a0
+  __DATA_CONST.__got: 0x4a8
+  __DATA_CONST.__const: 0x1068
+  __DATA_CONST.__objc_classlist: 0x2f8
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0x190
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x36f0
+  __DATA_CONST.__objc_selrefs: 0x3730
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__objc_superrefs: 0x270
+  __DATA_CONST.__objc_superrefs: 0x280
   __DATA_CONST.__objc_arraydata: 0xa8
   __AUTH_CONST.__auth_got: 0x270
-  __AUTH_CONST.__const: 0x2720
-  __AUTH_CONST.__cfstring: 0x51a0
-  __AUTH_CONST.__objc_const: 0xbc10
+  __AUTH_CONST.__const: 0x27d0
+  __AUTH_CONST.__cfstring: 0x52a0
+  __AUTH_CONST.__objc_const: 0xbe80
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH.__objc_data: 0x8c0
-  __DATA.__objc_ivar: 0x5e8
+  __DATA.__objc_ivar: 0x628
   __DATA.__data: 0x12c0
-  __DATA_DIRTY.__objc_ivar: 0x64
-  __DATA_DIRTY.__objc_data: 0x14a0
+  __DATA_DIRTY.__objc_ivar: 0x34
+  __DATA_DIRTY.__objc_data: 0x14f0
   __DATA_DIRTY.__bss: 0x100
-  __DATA_DIRTY.__common: 0xb8
+  __DATA_DIRTY.__common: 0xc0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/HealthKit.framework/Versions/A/HealthKit

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9749397F-29B3-36BC-8E91-23F348266CB2
-  Functions: 2726
-  Symbols:   6313
+  UUID: E90E4967-D6F9-3E53-ADF4-1FE7F2402FEC
+  Functions: 2757
+  Symbols:   6373
   CStrings:  0
 
Symbols:
+ -[HKSPAlarmConfiguration coordinationPolicy]
+ -[HKSPAlarmConfiguration unknownProperties]
+ -[HKSPDictionaryDeserializer hksp_decodeUnknownPropertiesForObject:]
+ -[HKSPDictionarySerializer hksp_encodeUnknownPropertiesForObject:]
+ -[HKSPMutableAlarmConfiguration coordinationPolicy]
+ -[HKSPMutableAlarmConfiguration setCoordinationPolicy:]
+ -[HKSPMutableAlarmConfiguration unknownProperties]
+ -[HKSPMutableSleepScheduleDayOccurrence unknownProperties]
+ -[HKSPOverrideOccurrenceGenerationResult copyWithZone:]
+ -[HKSPOverrideOccurrenceGenerationResult date]
+ -[HKSPOverrideOccurrenceGenerationResult descriptionBuilderWithMultilinePrefix:]
+ -[HKSPOverrideOccurrenceGenerationResult descriptionWithMultilinePrefix:]
+ -[HKSPOverrideOccurrenceGenerationResult description]
+ -[HKSPOverrideOccurrenceGenerationResult generatedOccurrenceCouldBeEarlier]
+ -[HKSPOverrideOccurrenceGenerationResult generatedOccurrence]
+ -[HKSPOverrideOccurrenceGenerationResult gregorianCalendar]
+ -[HKSPOverrideOccurrenceGenerationResult hash]
+ -[HKSPOverrideOccurrenceGenerationResult initWithDate:gregorianCalendar:generatedOccurrence:upcomingOccurrence:]
+ -[HKSPOverrideOccurrenceGenerationResult isEqual:]
+ -[HKSPOverrideOccurrenceGenerationResult succinctDescriptionBuilder]
+ -[HKSPOverrideOccurrenceGenerationResult succinctDescription]
+ -[HKSPOverrideOccurrenceGenerationResult upcomingOccurrence]
+ -[HKSPOverrideOccurrenceGenerationResult wasGeneratedFromUpcomingOccurrence]
+ -[HKSPResolvedSleepScheduleOccurrence overrideOccurrenceGenerationResultForCurrentDate:gregorianCalendar:]
+ -[HKSPSleepScheduleDayOccurrence unknownProperties]
+ -[HKSPSleepScheduleModel(OverrideGeneration) generateOverrideOccurrenceForCurrentDate:gregorianCalendar:]
+ -[HKSPSleepScheduleModel(OverrideGeneration) generateOverrideOccurrenceForCurrentDate:gregorianCalendar:schedule:]
+ -[HKSPSleepScheduleModel(OverrideGeneration) generateOverrideOccurrenceFromTemplateForCurrentDate:]
+ -[HKSPSleepScheduleModel(OverrideGeneration) generateOverrideOccurrenceFromTemplateForCurrentDate:gregorianCalendar:]
+ -[HKSPSleepScheduleModel(OverrideGeneration) generateOverrideOccurrenceFromTemplateForCurrentDate:gregorianCalendar:mutableOccurrence:]
+ -[HKSPSleepScheduleModel(OverrideGeneration) generateOverrideOccurrenceFromTemplateForCurrentDate:gregorianCalendar:schedule:]
+ -[NSCoder(HKSPSerialization) hksp_decodeUnknownPropertiesForObject:]
+ -[NSCoder(HKSPSerialization) hksp_encodeUnknownPropertiesForObject:]
+ -[_HKSPUnknownProperties copyValueFromObject:toObject:]
+ -[_HKSPUnknownProperties decodeValueForObject:fromCoder:]
+ -[_HKSPUnknownProperties encodeValueForObject:fromCoder:]
+ -[_HKSPUnknownProperties init]
+ .str.364
+ .str.365
+ OBJC_IVAR_$_HKSPAlarmConfiguration._coordinationPolicy
+ OBJC_IVAR_$_HKSPAlarmConfiguration._unknownProperties
+ OBJC_IVAR_$_HKSPMutableAlarmConfiguration._changeSet
+ OBJC_IVAR_$_HKSPMutableAlarmConfiguration._originalObject
+ OBJC_IVAR_$_HKSPMutableSleepEventRecord._changeSet
+ OBJC_IVAR_$_HKSPMutableSleepEventRecord._originalObject
+ OBJC_IVAR_$_HKSPMutableSleepSchedule._changeSet
+ OBJC_IVAR_$_HKSPMutableSleepSchedule._originalObject
+ OBJC_IVAR_$_HKSPMutableSleepScheduleDayOccurrence._changeSet
+ OBJC_IVAR_$_HKSPMutableSleepScheduleDayOccurrence._originalObject
+ OBJC_IVAR_$_HKSPMutableSleepScheduleOccurrence._changeSet
+ OBJC_IVAR_$_HKSPMutableSleepScheduleOccurrence._originalObject
+ OBJC_IVAR_$_HKSPMutableSleepSettings._changeSet
+ OBJC_IVAR_$_HKSPMutableSleepSettings._originalObject
+ OBJC_IVAR_$_HKSPOverrideOccurrenceGenerationResult._date
+ OBJC_IVAR_$_HKSPOverrideOccurrenceGenerationResult._generatedOccurrence
+ OBJC_IVAR_$_HKSPOverrideOccurrenceGenerationResult._gregorianCalendar
+ OBJC_IVAR_$_HKSPOverrideOccurrenceGenerationResult._upcomingOccurrence
+ OBJC_IVAR_$_HKSPSleepScheduleDayOccurrence._unknownProperties
+ _HKSPAlarmCoordinationPolicyKey
+ _HKSPSleepLogCategoryOverride
+ _NSSelectorFromString
+ _NSStringFromHKSPAlarmCoordinationPolicy
+ _OBJC_CLASS_$__HKSPUnknownProperties
+ _OBJC_METACLASS_$__HKSPUnknownProperties
+ __22-[HKSPChange isEqual:]_block_invoke.369
+ __22-[HKSPChange isEqual:]_block_invoke.373
+ __24-[HKSPProperty isEqual:]_block_invoke.348
+ __26-[HKSPSleepEvent isEqual:]_block_invoke.391
+ __26-[HKSPSleepEvent isEqual:]_block_invoke.395
+ __26-[HKSPSleepEvent isEqual:]_block_invoke.399
+ __26-[HKSPSleepEvent isEqual:]_block_invoke.403
+ __34-[HKSPSleepScheduleModel isEqual:]_block_invoke.342
+ __34-[HKSPSleepScheduleModel isEqual:]_block_invoke.346
+ __38-[HKSPLimitingScheduler scheduleTask:]_block_invoke.341
+ __38-[HKSPLimitingScheduler scheduleTask:]_block_invoke.342
+ __39-[HKSPSleepFocusConfiguration isEqual:]_block_invoke.354
+ __39-[HKSPSleepFocusConfiguration isEqual:]_block_invoke.358
+ __39-[HKSPSleepStore _confirmAwakeOnServer]_block_invoke.597
+ __39-[HKSPSleepStore connectSynchronously:]_block_invoke.388
+ __39-[HKSPXPCConnectionProvider connection]_block_invoke.354
+ __39-[HKSPXPCConnectionProvider connection]_block_invoke.356
+ __40-[HKSPDiagnostics _registerStateHandler]_block_invoke.342
+ __40-[HKSPSleepModeButtonModel setSelected:]_block_invoke.352
+ __40-[HKSPSleepModeButtonModel setSelected:]_block_invoke_2.353
+ __41-[HKSPSleepSchedule _unsortedOccurrences]_block_invoke.345
+ __43-[HKSPSleepStore _dismissSleepLockOnServer]_block_invoke.599
+ __44-[HKSPStateMachine notifyDelegateWithBlock:]_block_invoke.359
+ __45-[HKSPSensitiveUIMonitor _handleNotification]_block_invoke.354
+ __45-[HKSPSleepStore _dismissGoodMorningOnServer]_block_invoke.598
+ __46-[HKSPSleepStore _clearWidgetOverrideOnServer]_block_invoke.619
+ __46-[HKSPSleepWidgetManager invalidateRelevances]_block_invoke.370
+ __47-[HKSPResolvedSleepScheduleOccurrence isEqual:]_block_invoke.369
+ __47-[HKSPResolvedSleepScheduleOccurrence isEqual:]_block_invoke.373
+ __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.373
+ __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.376
+ __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.378
+ __47-[HKSPSleepStore _checkInWithCurrentSyncAnchor]_block_invoke.395
+ __47-[HKSPSleepStore _setSleepModeOnServer:reason:]_block_invoke.593
+ __48-[HKSPSleepStore _getSleepModeFromServerDoSync:]_block_invoke.443
+ __49-[HKSPSleepStore _sleepAlarmWasModifiedOnServer:]_block_invoke.606
+ __50-[HKSPOverrideOccurrenceGenerationResult isEqual:]_block_invoke.342
+ __50-[HKSPOverrideOccurrenceGenerationResult isEqual:]_block_invoke.346
+ __50-[HKSPSleepWidgetManager reloadWidgetsWithReason:]_block_invoke.367
+ __52-[HKSPSleepStore _getSleepScheduleFromServerDoSync:]_block_invoke.402
+ __52-[HKSPSleepStore _getSleepSettingsFromServerDoSync:]_block_invoke.416
+ __53-[HKSPObserverSet enumerateObserversWithFutureBlock:]_block_invoke.354
+ __53-[HKSPSleepStore createSleepFocusInState:completion:]_block_invoke.613
+ __53-[HKSPSleepStore deleteSleepFocusModeWithCompletion:]_block_invoke.617
+ __55-[HKSPSleepStore _getSleepEventRecordFromServerDoSync:]_block_invoke.424
+ __55-[HKSPSleepStore _getSleepWidgetStateFromServerDoSync:]_block_invoke.450
+ __57-[HKSPSleepStore _getSleepScheduleModelFromServerDoSync:]_block_invoke.432
+ __57-[HKSPSleepStore _getSleepScheduleStateFromServerDoSync:]_block_invoke.454
+ __59-[HKSPSleepStore _publishWakeUpResultsNotificationOnServer]_block_invoke.623
+ __59-[HKSPSleepStore _setWidgetOverrideStateOnServerWithState:]_block_invoke.618
+ __60-[HKSPSleepStore _saveCurrentSleepScheduleOnServer:options:]_block_invoke.455
+ __60-[HKSPSleepStore _saveCurrentSleepSettingsOnServer:options:]_block_invoke.490
+ __63-[HKSPSleepStore _saveCurrentSleepEventRecordOnServer:options:]_block_invoke.590
+ __63-[HKSPSleepStore _sleepAlarmWasDismissedOnDateOnServer:source:]_block_invoke.602
+ __64-[HKSPSleepStore _sleepAlarmWasSnoozedUntilDateOnServer:source:]_block_invoke.603
+ __64-[HKSPXPCConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.344
+ __64-[HKSPXPCConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.347
+ __67-[HKSPMutableSleepSchedule _updateBackingOccurrencesForOccurrence:]_block_invoke.621
+ __70-[HKSPSleepStore _publishNotificationOnServerWithIdentifier:userInfo:]_block_invoke.609
+ __72-[HKSPSleepStore _setLockScreenOverrideStateOnServerWithState:userInfo:]_block_invoke.610
+ __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.343
+ __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.348
+ __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.352
+ __78-[HKSPDictionaryDiff initWithOriginalDictionary:updatedDictionary:keysToDiff:]_block_invoke.393
+ __87-[HKSPDNDConfigurationService modeConfigurationService:didReceiveAvailableModesUpdate:]_block_invoke.360
+ __HKSPGenerateChangeSetBetweenObjects_block_invoke.478
+ __HKSPObjectsAreEquivalentWithTransformer_block_invoke.456
+ __OBJC_$_INSTANCE_METHODS_HKSPSleepScheduleModel(OverrideGeneration|EventRecord|Notifications)
+ __OBJC_$_INSTANCE_METHODS__HKSPUnknownProperties
+ __OBJC_CLASS_PROTOCOLS_$_HKSPOverrideOccurrenceGenerationResult
+ __OBJC_CLASS_RO_$__HKSPUnknownProperties
+ __OBJC_METACLASS_RO_$__HKSPUnknownProperties
+ ___50-[HKSPOverrideOccurrenceGenerationResult isEqual:]_block_invoke
+ ___68-[HKSPDictionaryDeserializer hksp_decodeUnknownPropertiesForObject:]_block_invoke
+ ___68-[HKSPDictionaryDeserializer hksp_decodeUnknownPropertiesForObject:]_block_invoke_2
+ ___block_descriptor_40_e8_32s_e41_"HKSPMutableSleepScheduleOccurrence"8?0l
+ ___block_descriptor_40_e8_32s_e42_"HKSPResolvedSleepScheduleOccurrence"8?0l
+ ___block_descriptor_40_e8_32s_e44_B24?0"NSString"8"<NSCopying><NSCoding>"16l
+ __block_literal_global.342
+ __block_literal_global.348
+ __block_literal_global.349
+ __block_literal_global.350
+ __block_literal_global.351
+ __block_literal_global.352
+ __block_literal_global.354
+ __block_literal_global.356
+ __block_literal_global.357
+ __block_literal_global.363
+ __block_literal_global.365
+ __block_literal_global.367
+ __block_literal_global.375
+ __block_literal_global.382
+ __block_literal_global.384
+ __block_literal_global.386
+ __block_literal_global.401
+ __block_literal_global.403
+ __block_literal_global.415
+ __block_literal_global.433
+ __block_literal_global.446
+ __block_literal_global.454
+ __block_literal_global.481
+ __block_literal_global.618
+ __block_literal_global.623
+ _objc_msgSend$coordinationPolicy
+ _objc_msgSend$generatedOccurrence
+ _objc_msgSend$generatedOccurrenceCouldBeEarlier
+ _objc_msgSend$hksp_decodeUnknownPropertiesForObject:
+ _objc_msgSend$hksp_encodeUnknownPropertiesForObject:
+ _objc_msgSend$initWithDate:gregorianCalendar:generatedOccurrence:upcomingOccurrence:
+ _objc_msgSend$na_setByRemovingObjectsFromSet:
+ _objc_msgSend$overrideOccurrenceGenerationResultForCurrentDate:gregorianCalendar:
+ _objc_msgSend$setCoordinationPolicy:
+ _objc_msgSend$unknownProperties
+ _objc_msgSend$upcomingOccurrence
- -[HKSPOverrideOccurrenceGenerationResult overrideOccurrence]
- -[HKSPOverrideOccurrenceGenerationResult setOverrideOccurrence:]
- -[HKSPOverrideOccurrenceGenerationResult setUpcomingOccurrenceWasOverride:]
- -[HKSPOverrideOccurrenceGenerationResult setWasGeneratedFromTemplate:]
- -[HKSPOverrideOccurrenceGenerationResult wasGeneratedFromTemplate]
- -[HKSPSleepScheduleModel(EventRecord) generateOverrideOccurrenceForCurrentDate:gregorianCalendar:]
- -[HKSPSleepScheduleModel(EventRecord) generateOverrideOccurrenceForCurrentDate:gregorianCalendar:schedule:]
- -[HKSPSleepScheduleModel(EventRecord) generateOverrideOccurrenceFromTemplateForCurrentDate:]
- -[HKSPSleepScheduleModel(EventRecord) generateOverrideOccurrenceFromTemplateForCurrentDate:gregorianCalendar:]
- -[HKSPSleepScheduleModel(EventRecord) generateOverrideOccurrenceFromTemplateForCurrentDate:gregorianCalendar:mutableOccurrence:]
- -[HKSPSleepScheduleModel(EventRecord) generateOverrideOccurrenceFromTemplateForCurrentDate:gregorianCalendar:schedule:]
- -[HKSPSleepScheduleModel(EventRecord) overrideOccurrenceGenerationResultForCurrentDate:gregorianCalendar:schedule:]
- .str.324
- .str.325
- OBJC_IVAR_$_HKSPOverrideOccurrenceGenerationResult._overrideOccurrence
- OBJC_IVAR_$_HKSPOverrideOccurrenceGenerationResult._upcomingOccurrenceWasOverride
- OBJC_IVAR_$_HKSPOverrideOccurrenceGenerationResult._wasGeneratedFromTemplate
- __22-[HKSPChange isEqual:]_block_invoke.330
- __22-[HKSPChange isEqual:]_block_invoke.334
- __24-[HKSPProperty isEqual:]_block_invoke.309
- __26-[HKSPSleepEvent isEqual:]_block_invoke.352
- __26-[HKSPSleepEvent isEqual:]_block_invoke.356
- __26-[HKSPSleepEvent isEqual:]_block_invoke.360
- __26-[HKSPSleepEvent isEqual:]_block_invoke.364
- __34-[HKSPSleepScheduleModel isEqual:]_block_invoke.303
- __34-[HKSPSleepScheduleModel isEqual:]_block_invoke.307
- __38-[HKSPLimitingScheduler scheduleTask:]_block_invoke.302
- __38-[HKSPLimitingScheduler scheduleTask:]_block_invoke.303
- __39-[HKSPSleepFocusConfiguration isEqual:]_block_invoke.315
- __39-[HKSPSleepFocusConfiguration isEqual:]_block_invoke.319
- __39-[HKSPSleepStore _confirmAwakeOnServer]_block_invoke.554
- __39-[HKSPSleepStore connectSynchronously:]_block_invoke.349
- __39-[HKSPXPCConnectionProvider connection]_block_invoke.315
- __39-[HKSPXPCConnectionProvider connection]_block_invoke.317
- __40-[HKSPDiagnostics _registerStateHandler]_block_invoke.303
- __40-[HKSPSleepModeButtonModel setSelected:]_block_invoke.313
- __40-[HKSPSleepModeButtonModel setSelected:]_block_invoke_2.314
- __41-[HKSPSleepSchedule _unsortedOccurrences]_block_invoke.306
- __43-[HKSPSleepStore _dismissSleepLockOnServer]_block_invoke.556
- __44-[HKSPStateMachine notifyDelegateWithBlock:]_block_invoke.320
- __45-[HKSPSensitiveUIMonitor _handleNotification]_block_invoke.315
- __45-[HKSPSleepStore _dismissGoodMorningOnServer]_block_invoke.555
- __46-[HKSPSleepStore _clearWidgetOverrideOnServer]_block_invoke.576
- __46-[HKSPSleepWidgetManager invalidateRelevances]_block_invoke.331
- __47-[HKSPResolvedSleepScheduleOccurrence isEqual:]_block_invoke.329
- __47-[HKSPResolvedSleepScheduleOccurrence isEqual:]_block_invoke.333
- __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.334
- __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.337
- __47-[HKSPSleepSchedule allowableRangeForWeekdays:]_block_invoke.339
- __47-[HKSPSleepStore _checkInWithCurrentSyncAnchor]_block_invoke.356
- __47-[HKSPSleepStore _setSleepModeOnServer:reason:]_block_invoke.550
- __48-[HKSPSleepStore _getSleepModeFromServerDoSync:]_block_invoke.404
- __49-[HKSPSleepStore _sleepAlarmWasModifiedOnServer:]_block_invoke.563
- __50-[HKSPSleepWidgetManager reloadWidgetsWithReason:]_block_invoke.328
- __52-[HKSPSleepStore _getSleepScheduleFromServerDoSync:]_block_invoke.363
- __52-[HKSPSleepStore _getSleepSettingsFromServerDoSync:]_block_invoke.377
- __53-[HKSPObserverSet enumerateObserversWithFutureBlock:]_block_invoke.315
- __53-[HKSPSleepStore createSleepFocusInState:completion:]_block_invoke.570
- __53-[HKSPSleepStore deleteSleepFocusModeWithCompletion:]_block_invoke.574
- __55-[HKSPSleepStore _getSleepEventRecordFromServerDoSync:]_block_invoke.385
- __55-[HKSPSleepStore _getSleepWidgetStateFromServerDoSync:]_block_invoke.411
- __57-[HKSPSleepStore _getSleepScheduleModelFromServerDoSync:]_block_invoke.393
- __57-[HKSPSleepStore _getSleepScheduleStateFromServerDoSync:]_block_invoke.415
- __59-[HKSPSleepStore _publishWakeUpResultsNotificationOnServer]_block_invoke.580
- __59-[HKSPSleepStore _setWidgetOverrideStateOnServerWithState:]_block_invoke.575
- __60-[HKSPSleepStore _saveCurrentSleepScheduleOnServer:options:]_block_invoke.416
- __60-[HKSPSleepStore _saveCurrentSleepSettingsOnServer:options:]_block_invoke.451
- __63-[HKSPSleepStore _saveCurrentSleepEventRecordOnServer:options:]_block_invoke.547
- __63-[HKSPSleepStore _sleepAlarmWasDismissedOnDateOnServer:source:]_block_invoke.559
- __64-[HKSPSleepStore _sleepAlarmWasSnoozedUntilDateOnServer:source:]_block_invoke.560
- __64-[HKSPXPCConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.305
- __64-[HKSPXPCConnectionListener listener:shouldAcceptNewConnection:]_block_invoke.308
- __67-[HKSPMutableSleepSchedule _updateBackingOccurrencesForOccurrence:]_block_invoke.578
- __70-[HKSPSleepStore _publishNotificationOnServerWithIdentifier:userInfo:]_block_invoke.566
- __72-[HKSPSleepStore _setLockScreenOverrideStateOnServerWithState:userInfo:]_block_invoke.567
- __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.304
- __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.309
- __76-[HKSPSleepStore(Proactive) suggestedSleepScheduleWithProviders:completion:]_block_invoke.313
- __78-[HKSPDictionaryDiff initWithOriginalDictionary:updatedDictionary:keysToDiff:]_block_invoke.354
- __87-[HKSPDNDConfigurationService modeConfigurationService:didReceiveAvailableModesUpdate:]_block_invoke.321
- __HKSPGenerateChangeSetBetweenObjects_block_invoke.435
- __HKSPObjectsAreEquivalentWithTransformer_block_invoke.413
- __OBJC_$_INSTANCE_METHODS_HKSPSleepScheduleModel(EventRecord|Notifications)
- __block_literal_global.303
- __block_literal_global.304
- __block_literal_global.306
- __block_literal_global.309
- __block_literal_global.310
- __block_literal_global.311
- __block_literal_global.312
- __block_literal_global.313
- __block_literal_global.315
- __block_literal_global.317
- __block_literal_global.318
- __block_literal_global.324
- __block_literal_global.326
- __block_literal_global.328
- __block_literal_global.336
- __block_literal_global.347
- __block_literal_global.362
- __block_literal_global.364
- __block_literal_global.376
- __block_literal_global.394
- __block_literal_global.407
- __block_literal_global.411
- __block_literal_global.442
- __block_literal_global.575
- __block_literal_global.580
- _objc_msgSend$overrideOccurrenceGenerationResultForCurrentDate:gregorianCalendar:schedule:
- _objc_msgSend$setOverrideOccurrence:
- _objc_msgSend$setUpcomingOccurrenceWasOverride:
- _objc_msgSend$setWasGeneratedFromTemplate:
- _objc_retainAutoreleaseReturnValue

```
