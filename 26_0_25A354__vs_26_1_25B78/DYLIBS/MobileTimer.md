## MobileTimer

> `/System/Library/PrivateFrameworks/MobileTimer.framework/Versions/A/MobileTimer`

```diff

-2300.100.0.0.0
-  __TEXT.__text: 0xd1b88
-  __TEXT.__auth_stubs: 0x1510
-  __TEXT.__objc_methlist: 0x9d24
-  __TEXT.__const: 0x1090
-  __TEXT.__oslogstring: 0xa783
-  __TEXT.__cstring: 0x7bd6
-  __TEXT.__gcc_except_tab: 0xb4c
+2303.1.8.0.0
+  __TEXT.__text: 0xd3cac
+  __TEXT.__auth_stubs: 0x1520
+  __TEXT.__objc_methlist: 0x9d9c
+  __TEXT.__const: 0x12a0
+  __TEXT.__oslogstring: 0xa803
+  __TEXT.__cstring: 0x79b6
+  __TEXT.__gcc_except_tab: 0xcb8
   __TEXT.__dlopen_cstrs: 0x26f
   __TEXT.__ustring: 0x1a
-  __TEXT.__swift5_typeref: 0x78e
+  __TEXT.__swift5_typeref: 0x828
   __TEXT.__swift5_reflstr: 0x2ad
   __TEXT.__swift5_assocty: 0xd8
   __TEXT.__constg_swiftt: 0x508
   __TEXT.__swift5_fieldmd: 0x334
   __TEXT.__swift5_proto: 0x68
   __TEXT.__swift5_types: 0x64
-  __TEXT.__swift5_capture: 0xc48
+  __TEXT.__swift5_capture: 0xc5c
   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift_as_entry: 0xb4
   __TEXT.__swift_as_ret: 0xb8
-  __TEXT.__unwind_info: 0x33a0
+  __TEXT.__unwind_info: 0x34b8
   __TEXT.__eh_frame: 0x2350
-  __TEXT.__objc_classname: 0x1130
-  __TEXT.__objc_methname: 0x11d62
+  __TEXT.__objc_classname: 0x1111
+  __TEXT.__objc_methname: 0x11e36
   __TEXT.__objc_methtype: 0x2f2e
-  __TEXT.__objc_stubs: 0xd2c0
-  __DATA_CONST.__got: 0x960
+  __TEXT.__objc_stubs: 0xd380
+  __DATA_CONST.__got: 0x950
   __DATA_CONST.__const: 0x1700
-  __DATA_CONST.__objc_classlist: 0x508
+  __DATA_CONST.__objc_classlist: 0x500
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x240
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x49a8
+  __DATA_CONST.__objc_selrefs: 0x49e0
   __DATA_CONST.__objc_protorefs: 0x80
   __DATA_CONST.__objc_superrefs: 0x318
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0xa98
-  __AUTH_CONST.__auth_ptr: 0x268
-  __AUTH_CONST.__const: 0x5488
-  __AUTH_CONST.__cfstring: 0x5ca0
-  __AUTH_CONST.__objc_const: 0x1b940
+  __AUTH_CONST.__auth_got: 0xaa0
+  __AUTH_CONST.__auth_ptr: 0x270
+  __AUTH_CONST.__const: 0x55a0
+  __AUTH_CONST.__cfstring: 0x5c60
+  __AUTH_CONST.__objc_const: 0x1b540
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x1ac8
+  __AUTH.__objc_data: 0x1a78
   __AUTH.__data: 0xa0
-  __DATA.__objc_ivar: 0x6a8
-  __DATA.__data: 0x1b80
+  __DATA.__objc_ivar: 0x6b4
+  __DATA.__data: 0x1c90
   __DATA.__common: 0x50
   __DATA.__bss: 0xfd0
   __DATA_DIRTY.__objc_data: 0x1c58
-  __DATA_DIRTY.__data: 0x448
+  __DATA_DIRTY.__data: 0x370
   __DATA_DIRTY.__bss: 0x258
   __DATA_DIRTY.__common: 0x18
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 53D74FE3-0FEC-395A-9D1B-3BA4D0335079
-  Functions: 5012
-  Symbols:   9587
+  UUID: 53079252-6535-36A8-9038-7B006CA613B6
+  Functions: 5061
+  Symbols:   9648
   CStrings:  0
 
Symbols:
+ -[MTAlarmStorage _withLock:]
+ -[MTAlarmStorage lock]
+ -[MTAlarmStorage setLock:]
+ -[MTTimerDurationManager _withLock:]
+ -[MTTimerDurationManager clearAllDurationsWithCompletion:]
+ -[MTTimerDurationManager lock]
+ -[MTTimerDurationManager restoreFromDataStoreSync]
+ -[MTTimerDurationManager restoreFromDataStoreWithCompletion:]
+ -[MTTimerDurationManager setLock:]
+ -[MTTimerStorage _withLock:]
+ -[MTTimerStorage durationFromCD:]
+ -[MTTimerStorage durationsFromCD:]
+ -[MTTimerStorage lock]
+ -[MTTimerStorage setLock:]
+ -[MTTimerStorage store_addDurations:isFavorite:completion:]
+ -[MTTimerStorage store_deleteDuration:isFavorite:completion:]
+ -[MTTimerStorage store_getAllDurations:completion:]
+ -[MTTimerStorage store_getRecentsFavoritesLatest:]
+ GCC_except_table102
+ GCC_except_table104
+ GCC_except_table108
+ GCC_except_table110
+ GCC_except_table112
+ GCC_except_table132
+ GCC_except_table136
+ GCC_except_table174
+ GCC_except_table22
+ GCC_except_table37
+ GCC_except_table45
+ GCC_except_table58
+ GCC_except_table62
+ GCC_except_table68
+ GCC_except_table70
+ GCC_except_table72
+ GCC_except_table78
+ GCC_except_table90
+ OBJC_IVAR_$_MTAlarmStorage._lock
+ OBJC_IVAR_$_MTTimerDurationManager._lock
+ OBJC_IVAR_$_MTTimerStorage._lock
+ _OBJC_$_PROP_LIST_MTAlarmStorage.478
+ _OBJC_$_PROP_LIST_MTTimerStorage.372
+ __43-[MTAlarmStorage updateSleepAlarms:source:]_block_invoke.105
+ __44-[MTAlarmStorage _loadAlarmsWithCompletion:]_block_invoke.56
+ __44-[MTTimerStorage _loadTimersWithCompletion:]_block_invoke.27
+ __51-[MTAlarmStorage _queue_resetAlarmsTo:sleepAlarms:]_block_invoke.97
+ __51-[MTAlarmStorage _queue_resetAlarmsTo:sleepAlarms:]_block_invoke.97.cold.1
+ __51-[MTAlarmStorage _queue_resetAlarmsTo:sleepAlarms:]_block_invoke_2.cold.1
+ __52-[MTAlarmStorage updateSleepAlarmsWithBlock:source:]_block_invoke.115
+ __55-[MTAlarmStorage loadAlarmsFromCoreDataWithCompletion:]_block_invoke.72
+ __62-[MTAlarmStorage migrateDefaultsAlarmsToCoreData:sleepAlarms:]_block_invoke.82
+ __62-[MTAlarmStorage migrateDefaultsAlarmsToCoreData:sleepAlarms:]_block_invoke.82.cold.1
+ __81-[MTAlarmStorage _queue_setAllAlarms:sleepAlarms:source:persist:notify:override:]_block_invoke.140
+ __81-[MTAlarmStorage _queue_setAllAlarms:sleepAlarms:source:persist:notify:override:]_block_invoke_2.141
+ ___24-[MTAlarmStorage alarms]_block_invoke_2
+ ___24-[MTTimerStorage timers]_block_invoke_2
+ ___28-[MTAlarmStorage sleepAlarm]_block_invoke_2
+ ___34-[MTAlarmStorage _queue_allAlarms]_block_invoke
+ ___34-[MTTimerStorage durationsFromCD:]_block_invoke
+ ___35-[MTAlarmStorage _queue_sortAlarms]_block_invoke
+ ___35-[MTTimerStorage _queue_sortTimers]_block_invoke_2
+ ___38-[MTAlarmStorage _queue_persistAlarms]_block_invoke
+ ___38-[MTTimerStorage _queue_persistTimers]_block_invoke
+ ___39-[MTAlarmStorage _queue_allSleepAlarms]_block_invoke
+ ___40-[MTAlarmStorage _queue_sortSleepAlarms]_block_invoke
+ ___40-[MTAlarmStorage needsCoreDataMigration]_block_invoke
+ ___40-[MTTimerStorage needsCoreDataMigration]_block_invoke
+ ___41-[MTTimerDurationManager recentDurations]_block_invoke
+ ___45-[MTTimerDurationManager restoreFromDefaults]_block_invoke
+ ___50-[MTAlarmStorage _queue_removeAllAlarmsForSource:]_block_invoke
+ ___50-[MTAlarmStorage persistCoreDataMigrationComplete]_block_invoke
+ ___50-[MTTimerDurationManager restoreFromDataStoreSync]_block_invoke
+ ___50-[MTTimerStorage _queue_removeAllTimersForSource:]_block_invoke
+ ___50-[MTTimerStorage persistCoreDataMigrationComplete]_block_invoke
+ ___50-[MTTimerStorage store_getRecentsFavoritesLatest:]_block_invoke
+ ___51-[MTAlarmStorage _queue_resetAlarmsTo:sleepAlarms:]_block_invoke_2
+ ___51-[MTTimerDurationManager clearPersistenceDurations]_block_invoke
+ ___51-[MTTimerStorage store_getAllDurations:completion:]_block_invoke
+ ___52-[MTAlarmStorage _queuePersistAlarm:replacingAlarm:]_block_invoke
+ ___52-[MTAlarmStorage updateSleepAlarmsWithBlock:source:]_block_invoke_3
+ ___52-[MTTimerStorage _queuePersistTimer:replacingTimer:]_block_invoke
+ ___54-[MTTimerStorage _queue_timerMatchingTimerIdentifier:]_block_invoke_2
+ ___55-[MTTimerDurationManager migrateFromDefaultsToCoreData]_block_invoke
+ ___56-[MTTimerStorage _queue_addTimer:withCompletion:source:]_block_invoke
+ ___60-[MTTimerStorage _createDefaultTimerIfNeededWithCompletion:]_block_invoke_2
+ ___60-[MTTimerStorage _queue_setAllTimers:source:persist:notify:]_block_invoke
+ ___61-[MTAlarmStorage _queue_updateSleepAlarmsFromExistingAlarms:]_block_invoke_3
+ ___61-[MTTimerDurationManager restoreFromDataStoreWithCompletion:]_block_invoke
+ ___61-[MTTimerDurationManager restoreFromDataStoreWithCompletion:]_block_invoke_2
+ ___61-[MTTimerDurationManager restoreFromDataStoreWithCompletion:]_block_invoke_3
+ ___61-[MTTimerDurationManager restoreFromDataStoreWithCompletion:]_block_invoke_4
+ ___65-[MTTimerDurationManager addDuration:toCollection:withKey:limit:]_block_invoke
+ ___76-[MTTimerDurationManager removeDuration:fromCollection:withKey:synchronize:]_block_invoke
+ ___block_descriptor_40_e8_32s_e27_16?0"MTCDTimerDuration"8l
+ ___block_descriptor_48_e8_32s40bs_e51_v32?0"NSArray"8"NSArray"16"MTCDTimerDuration"24l
+ ___block_descriptor_48_e8_32s40r_e26_"MTAlarm"16?0"MTAlarm"8l
+ ___block_descriptor_49_e8_32s40r_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs48r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48r56r_e5_v8?0l
+ ___block_descriptor_65_e8_32s40s48s_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48r56r
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.108
+ __block_literal_global.117
+ __block_literal_global.125
+ __block_literal_global.210
+ __block_literal_global.97
+ _objc_msgSend$addDurations:isFavorite:completion:
+ _objc_msgSend$clearAllDurationsWithCompletion:
+ _objc_msgSend$deleteDuration:isFavorite:completion:
+ _objc_msgSend$durationFromCD:
+ _objc_msgSend$durationsFromCD:
+ _objc_msgSend$getAllDurationsWithCompletion:
+ _objc_msgSend$restoreFromDataStoreSync
+ _objc_msgSend$restoreFromDataStoreWithCompletion:
+ _objc_msgSend$setCoreDataStore:
+ _symbolic _____ySSSg_____G 7Combine19CurrentValueSubjectC s5NeverO
+ _symbolic _____y______ySSSg_____GG 7Combine10PublishersO5ShareC AA19CurrentValueSubjectC s5NeverO
+ _symbolic _____y______y______ySSSg_____GGSSG 7Combine10PublishersO10CompactMapV AC5ShareC AA19CurrentValueSubjectC s5NeverO
+ _symbolic _____y______y______y______ySSSg_____GGSSG_____G 7Combine10PublishersO14SetFailureTypeV AC10CompactMapV AC5ShareC AA19CurrentValueSubjectC s5NeverO 11MobileTimer15ConductorStatusO
+ _symbolic _____y______y______y______y______ySSSg_____GGSSG_____GG 7Combine10PublishersO10FirstWhereV AC14SetFailureTypeV AC10CompactMapV AC5ShareC AA19CurrentValueSubjectC s5NeverO 11MobileTimer15ConductorStatusO
+ _symbolic _____y______y______y______y______y______ySSSg_____GGSSG_____GGSo17OS_dispatch_queueCG 7Combine10PublishersO7TimeoutV AC10FirstWhereV AC14SetFailureTypeV AC10CompactMapV AC5ShareC AA19CurrentValueSubjectC s5NeverO 11MobileTimer15ConductorStatusO
+ _symbolic _____y______y______y______y______y______yytSg_____GGytG_____GGSo17OS_dispatch_queueCG 7Combine10PublishersO7TimeoutV AC5FirstV AC14SetFailureTypeV AC10CompactMapV AC5ShareC AA19CurrentValueSubjectC s5NeverO 11MobileTimer15ConductorStatusO
+ _symbolic _____y______y______y______y______yytSg_____GGytG_____GG 7Combine10PublishersO5FirstV AC14SetFailureTypeV AC10CompactMapV AC5ShareC AA19CurrentValueSubjectC s5NeverO 11MobileTimer15ConductorStatusO
+ _symbolic _____y______y______y______yytSg_____GGytG_____G 7Combine10PublishersO14SetFailureTypeV AC10CompactMapV AC5ShareC AA19CurrentValueSubjectC s5NeverO 11MobileTimer15ConductorStatusO
+ _symbolic _____y______y______yytSg_____GGytG 7Combine10PublishersO10CompactMapV AC5ShareC AA19CurrentValueSubjectC s5NeverO
+ _symbolic _____y______yytSg_____GG 7Combine10PublishersO5ShareC AA19CurrentValueSubjectC s5NeverO
+ _symbolic _____yxSg_____G 7Combine19CurrentValueSubjectC s5NeverO
+ _symbolic _____yytSg_____G 7Combine19CurrentValueSubjectC s5NeverO
- -[MTCreateSingleTimerIntentHandler _createTimerWithIntent:dryRun:completion:]
- -[MTCreateSingleTimerIntentHandler _responseToCreateTimerIntent:withCreatedTimer:error:dryRun:]
- -[MTCreateSingleTimerIntentHandler confirmCreateTimer:completion:]
- -[MTCreateSingleTimerIntentHandler handleCreateTimer:completion:]
- -[MTCreateSingleTimerIntentHandler resolveDurationForCreateTimer:withCompletion:]
- -[MTCreateSingleTimerIntentHandler resolveLabelForCreateTimer:withCompletion:]
- -[MTTimerDurationManager restoreFromDataStore]
- GCC_except_table39
- GCC_except_table40
- GCC_except_table59
- _OBJC_$_PROP_LIST_MTAlarmStorage.462
- _OBJC_$_PROP_LIST_MTTimerStorage.347
- _OBJC_CLASS_$_MTCreateSingleTimerIntentHandler
- _OBJC_METACLASS_$_MTCreateSingleTimerIntentHandler
- __51-[MTAlarmStorage _queue_resetAlarmsTo:sleepAlarms:]_block_invoke.96
- __51-[MTAlarmStorage _queue_resetAlarmsTo:sleepAlarms:]_block_invoke.96.cold.1
- __51-[MTAlarmStorage _queue_resetAlarmsTo:sleepAlarms:]_block_invoke.cold.1
- __55-[MTAlarmStorage loadAlarmsFromCoreDataWithCompletion:]_block_invoke.71
- __62-[MTAlarmStorage migrateDefaultsAlarmsToCoreData:sleepAlarms:]_block_invoke.81
- __62-[MTAlarmStorage migrateDefaultsAlarmsToCoreData:sleepAlarms:]_block_invoke.81.cold.1
- __77-[MTCreateSingleTimerIntentHandler _createTimerWithIntent:dryRun:completion:]_block_invoke.12
- __77-[MTCreateSingleTimerIntentHandler _createTimerWithIntent:dryRun:completion:]_block_invoke.13
- __81-[MTAlarmStorage _queue_setAllAlarms:sleepAlarms:source:persist:notify:override:]_block_invoke.134
- __81-[MTCreateSingleTimerIntentHandler resolveDurationForCreateTimer:withCompletion:]_block_invoke.2
- __81-[MTCreateSingleTimerIntentHandler resolveDurationForCreateTimer:withCompletion:]_block_invoke.2.cold.1
- __OBJC_$_INSTANCE_METHODS_MTCreateSingleTimerIntentHandler
- __OBJC_$_PROP_LIST_MTCreateSingleTimerIntentHandler
- __OBJC_CLASS_PROTOCOLS_$_MTCreateSingleTimerIntentHandler
- __OBJC_CLASS_RO_$_MTCreateSingleTimerIntentHandler
- __OBJC_METACLASS_RO_$_MTCreateSingleTimerIntentHandler
- ___46-[MTTimerDurationManager restoreFromDataStore]_block_invoke
- ___46-[MTTimerDurationManager restoreFromDataStore]_block_invoke_2
- ___46-[MTTimerDurationManager restoreFromDataStore]_block_invoke_3
- ___77-[MTCreateSingleTimerIntentHandler _createTimerWithIntent:dryRun:completion:]_block_invoke
- ___77-[MTCreateSingleTimerIntentHandler _createTimerWithIntent:dryRun:completion:]_block_invoke_2
- ___81-[MTCreateSingleTimerIntentHandler resolveDurationForCreateTimer:withCompletion:]_block_invoke
- ___block_descriptor_40_e8_32s_e51_v32?0"NSArray"8"NSArray"16"MTCDTimerDuration"24l
- ___block_descriptor_48_e8_32s40s_e26_"MTAlarm"16?0"MTAlarm"8l
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.106
- __block_literal_global.113
- __block_literal_global.123
- __block_literal_global.203
- __block_literal_global.77
- __block_literal_global.95
- _objc_msgSend$confirmationRequiredWithTimeIntervalToConfirm:
- _objc_msgSend$isRunningUnitTest
- _objc_msgSend$restoreFromDataStore
- _swift_task_isCurrentExecutor
- _swift_task_reportUnexpectedExecutor
- _symbolic _____ySS_____G 7Combine18PassthroughSubjectC s5NeverO
- _symbolic _____y______ySS_____GG 7Combine10PublishersO5ShareC AA18PassthroughSubjectC s5NeverO
- _symbolic _____y______y______ySS_____GG_____G 7Combine10PublishersO14SetFailureTypeV AC5ShareC AA18PassthroughSubjectC s5NeverO 11MobileTimer15ConductorStatusO
- _symbolic _____y______y______y______ySS_____GG_____GG 7Combine10PublishersO10FirstWhereV AC14SetFailureTypeV AC5ShareC AA18PassthroughSubjectC s5NeverO 11MobileTimer15ConductorStatusO
- _symbolic _____y______y______y______y______ySS_____GG_____GGSo17OS_dispatch_queueCG 7Combine10PublishersO7TimeoutV AC10FirstWhereV AC14SetFailureTypeV AC5ShareC AA18PassthroughSubjectC s5NeverO 11MobileTimer15ConductorStatusO
- _symbolic _____y______y______y______y______yyt_____GG_____GGSo17OS_dispatch_queueCG 7Combine10PublishersO7TimeoutV AC5FirstV AC14SetFailureTypeV AC5ShareC AA18PassthroughSubjectC s5NeverO 11MobileTimer15ConductorStatusO
- _symbolic _____y______y______y______yyt_____GG_____GG 7Combine10PublishersO5FirstV AC14SetFailureTypeV AC5ShareC AA18PassthroughSubjectC s5NeverO 11MobileTimer15ConductorStatusO
- _symbolic _____y______y______yyt_____GG_____G 7Combine10PublishersO14SetFailureTypeV AC5ShareC AA18PassthroughSubjectC s5NeverO 11MobileTimer15ConductorStatusO
- _symbolic _____y______yyt_____GG 7Combine10PublishersO5ShareC AA18PassthroughSubjectC s5NeverO
- _symbolic _____yx_____G 7Combine18PassthroughSubjectC s5NeverO
- _symbolic _____yyt_____G 7Combine18PassthroughSubjectC s5NeverO

```
