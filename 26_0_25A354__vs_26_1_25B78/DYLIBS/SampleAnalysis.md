## SampleAnalysis

> `/System/Library/PrivateFrameworks/SampleAnalysis.framework/Versions/A/SampleAnalysis`

```diff

-412.0.0.0.0
-  __TEXT.__text: 0x10837c
+413.0.0.0.0
+  __TEXT.__text: 0x10a3fc
   __TEXT.__auth_stubs: 0x18c0
-  __TEXT.__objc_methlist: 0x5dc4
+  __TEXT.__objc_methlist: 0x5efc
   __TEXT.__const: 0x378
   __TEXT.__dlopen_cstrs: 0x1ca
-  __TEXT.__cstring: 0x18e20
-  __TEXT.__oslogstring: 0xd269
-  __TEXT.__gcc_except_tab: 0xa414
-  __TEXT.__unwind_info: 0x2280
-  __TEXT.__objc_classname: 0xb1f
-  __TEXT.__objc_methname: 0xdf14
-  __TEXT.__objc_methtype: 0x1a9b
-  __TEXT.__objc_stubs: 0x8320
-  __DATA_CONST.__got: 0x450
-  __DATA_CONST.__const: 0xed0
-  __DATA_CONST.__objc_classlist: 0x410
+  __TEXT.__cstring: 0x191db
+  __TEXT.__oslogstring: 0xd2a1
+  __TEXT.__gcc_except_tab: 0xa654
+  __TEXT.__unwind_info: 0x22d8
+  __TEXT.__objc_classname: 0xb41
+  __TEXT.__objc_methname: 0xdfbb
+  __TEXT.__objc_methtype: 0x1ac3
+  __TEXT.__objc_stubs: 0x8400
+  __DATA_CONST.__got: 0x458
+  __DATA_CONST.__const: 0x12f0
+  __DATA_CONST.__objc_classlist: 0x420
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2b08
+  __DATA_CONST.__objc_selrefs: 0x2b48
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x2b0
-  __DATA_CONST.__objc_arraydata: 0x1d0
+  __DATA_CONST.__objc_superrefs: 0x2c0
+  __DATA_CONST.__objc_arraydata: 0x1e8
   __AUTH_CONST.__auth_got: 0xc78
   __AUTH_CONST.__auth_ptr: 0x40
-  __AUTH_CONST.__const: 0x3ff0
-  __AUTH_CONST.__cfstring: 0xcaa0
-  __AUTH_CONST.__objc_const: 0x10460
+  __AUTH_CONST.__const: 0x4050
+  __AUTH_CONST.__cfstring: 0xd180
+  __AUTH_CONST.__objc_const: 0x106e8
   __AUTH_CONST.__objc_intobj: 0x2b8
-  __AUTH_CONST.__objc_arrayobj: 0x210
+  __AUTH_CONST.__objc_arrayobj: 0x228
+  __AUTH.__objc_data: 0xa0
   __AUTH.__thread_vars: 0x60
   __AUTH.__thread_bss: 0x20
-  __DATA.__objc_ivar: 0xd48
+  __DATA.__objc_ivar: 0xd58
   __DATA.__data: 0x5c4
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x30

   - /usr/lib/libdscsym.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: D0F0DCD1-E26F-39BB-A539-0D0CF9361F57
-  Functions: 2975
-  Symbols:   7152
+  UUID: B2D573A6-6936-3EBD-8BE5-A6015D0F7764
+  Functions: 3006
+  Symbols:   7220
   CStrings:  0
 
Symbols:
+ +[SALostPerfEvent parseKTrace:findingLostPerfEvents:]
+ +[SALostPerfEvent(Serialization) classDictionaryKey]
+ +[SALostPerfEvent(Serialization) newInstanceWithoutReferencesFromSerializedBuffer:bufferLength:]
+ -[SALostPerfEvent .cxx_destruct]
+ -[SALostPerfEvent debugDescription]
+ -[SALostPerfEvent domain]
+ -[SALostPerfEvent endTime]
+ -[SALostPerfEvent initWithStartTime:]
+ -[SALostPerfEvent lostPerf]
+ -[SALostPerfEvent mode]
+ -[SALostPerfEvent source]
+ -[SALostPerfEvent startTime]
+ -[SALostPerfEvent type]
+ -[SALostPerfEvent(SAJSONSerialization) writeJSONDictionaryEntriesToStream:]
+ -[SALostPerfEvent(Serialization) addSelfToBuffer:bufferLength:withCompletedSerializationDictionary:]
+ -[SALostPerfEvent(Serialization) addSelfToSerializationDictionary:]
+ -[SALostPerfEvent(Serialization) populateReferencesUsingBuffer:bufferLength:andDeserializationDictionary:andDataBufferDictionary:]
+ -[SALostPerfEvent(Serialization) sizeInBytesForSerializedVersion]
+ -[SALostPerfEventV7 domain]
+ -[SALostPerfEventV7 initWithStartTime:reason:]
+ -[SALostPerfEventV7 lostPerf]
+ -[SALostPerfEventV7 mode]
+ -[SALostPerfEventV7 source]
+ -[SALostPerfEventV7 type]
+ -[SASampleStore deadReckonSamplesBeforeTimestamp:timestampIsSampleEvent:kperfState:]
+ -[SASampleStore lostPerfEvents]
+ -[SASampleStore setEndTime:]
+ -[SASampleStore setStartTime:]
+ GCC_except_table107
+ GCC_except_table110
+ GCC_except_table118
+ GCC_except_table128
+ GCC_except_table132
+ GCC_except_table184
+ GCC_except_table221
+ GCC_except_table245
+ GCC_except_table248
+ GCC_except_table253
+ GCC_except_table256
+ GCC_except_table259
+ GCC_except_table295
+ GCC_except_table310
+ GCC_except_table41
+ GCC_except_table43
+ GCC_except_table46
+ GCC_except_table49
+ GCC_except_table575
+ GCC_except_table578
+ GCC_except_table583
+ GCC_except_table59
+ GCC_except_table68
+ GCC_except_table86
+ GCC_except_table87
+ GCC_except_table95
+ OBJC_IVAR_$_SALostPerfEvent._endTime
+ OBJC_IVAR_$_SALostPerfEvent._startTime
+ OBJC_IVAR_$_SALostPerfEventV7._reason
+ OBJC_IVAR_$_SASampleStore._lostPerfEvents
+ _OBJC_CLASS_$_SALostPerfEvent
+ _OBJC_CLASS_$_SALostPerfEventV7
+ _OBJC_METACLASS_$_SALostPerfEvent
+ _OBJC_METACLASS_$_SALostPerfEventV7
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1590
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1598
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1606
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1610
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1614
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke_2.1607
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke_2.1611
+ __110-[SASamplePrinter printSingleStackForTasks:limitToDispatchQueueIds:limitToThreadIds:intersection:sampleCount:]_block_invoke.2083
+ __110-[SASamplePrinter printSingleStackForTasks:limitToDispatchQueueIds:limitToThreadIds:intersection:sampleCount:]_block_invoke.2087
+ __116-[SASampleStore(KPerf) addLoadInfoFromKTrace:lastKTraceEventTimestamp:checkForNewLoadInfosEvenWithExistingLoadInfo:]_block_invoke.220
+ __123-[SASamplePrinter addHeaderForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:toStack:task:taskSampleCount:]_block_invoke.2189
+ __123-[SASamplePrinter addHeaderForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:toStack:task:taskSampleCount:]_block_invoke.2192
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.162
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.165
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.170
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.173
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.179
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.186
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.195
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.200
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.205
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.210
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.214
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_2.180
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_2.187
+ __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2587
+ __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2603
+ __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2607
+ __245-[SASamplePrinter addStackForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:task:toRootObjects:nameChanges:dispatchQueueChanges:swiftTaskChanges:threadChanges:priorityChanges:microstackshotSummary:onlyHeaviestStack:includeState:]_block_invoke.2549
+ __245-[SASamplePrinter addStackForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:task:toRootObjects:nameChanges:dispatchQueueChanges:swiftTaskChanges:threadChanges:priorityChanges:microstackshotSummary:onlyHeaviestStack:includeState:]_block_invoke.2558
+ __29-[SASamplePrinter preprocess]_block_invoke.1481
+ __29-[SASamplePrinter preprocess]_block_invoke.1485
+ __29-[SASampleStore gatherTrials]_block_invoke.661
+ __29-[SASampleStore gatherTrials]_block_invoke_2.662
+ __30-[SASamplePrinter printHeader]_block_invoke.1178
+ __30-[SASamplePrinter printHeader]_block_invoke.1190
+ __30-[SASamplePrinter printHeader]_block_invoke.1373
+ __30-[SASamplePrinter printHeader]_block_invoke.1402
+ __30-[SASamplePrinter printHeader]_block_invoke.1409
+ __30-[SASamplePrinter printHeader]_block_invoke.1424
+ __30-[SASamplePrinter printHeader]_block_invoke_2.1319
+ __30-[SASamplePrinter printHeader]_block_invoke_2.1374
+ __37-[SASamplePrinter sortHeavyCallTree:]_block_invoke.2943
+ __37-[SASamplePrinter sortHeavyCallTree:]_block_invoke.2948
+ __40-[SASampleStore gatherRootInstalledInfo]_block_invoke.736
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke.1497
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke.1500
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke.1506
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke.1535
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke_2.1501
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke_2.1507
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke_3.1502
+ __44-[SASamplePrinter printTasksWithAggregation]_block_invoke.1545
+ __44-[SASamplePrinter printTasksWithAggregation]_block_invoke.1551
+ __461-[SASamplePrinter stateChangeStringForThreadState:serialDispatchQueue:swiftTaskStates:thread:threadStateIndexes:taskState:task:iteratorIndex:missingStateIsInAnotherStack:numSamplesOmittedSincePreviousDisplayedSample:sampleTimestamp:previousSampleTimestamp:previousDisplayedTimestamp:previousTaskState:previousThread:previousThreadState:dispatchQueueChanges:swiftTaskChanges:priorityChanges:nameChanges:threadChanges:isTimeJump:ioEventsSincePreviousThreadState:]_block_invoke.2529
+ __461-[SASamplePrinter stateChangeStringForThreadState:serialDispatchQueue:swiftTaskStates:thread:threadStateIndexes:taskState:task:iteratorIndex:missingStateIsInAnotherStack:numSamplesOmittedSincePreviousDisplayedSample:sampleTimestamp:previousSampleTimestamp:previousDisplayedTimestamp:previousTaskState:previousThread:previousThreadState:dispatchQueueChanges:swiftTaskChanges:priorityChanges:nameChanges:threadChanges:isTimeJump:ioEventsSincePreviousThreadState:]_block_invoke.2533
+ __48-[SASamplePrinter copyDescriptionForTimeRanges:]_block_invoke.2716
+ __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2135
+ __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2139
+ __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2141
+ __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2144
+ __50-[SASamplePrinter sortedLoadInfosForBinaryImages:]_block_invoke.1999
+ __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke.2046
+ __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke.2050
+ __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke_2.2054
+ __53-[SASampleStore(KPerf) forwardFillFromLastStackshot:]_block_invoke.407
+ __55-[SASampleStore(KPerf) backfillExclaveFromKPerf:state:]_block_invoke.101
+ __55-[SASampleStore(KPerf) backfillExclaveFromKPerf:state:]_block_invoke.107
+ __56-[SASamplePrinter stacksForThread:task:taskSampleCount:]_block_invoke.2172
+ __56-[SASampleStore(SASampleStoreNSCoding) encodeWithCoder:]_block_invoke.1555
+ __61-[SASamplePrinter stacksForSwiftAsyncInTask:taskSampleCount:]_block_invoke.2645
+ __61-[SASamplePrinter stacksForSwiftAsyncInTask:taskSampleCount:]_block_invoke_2.2646
+ __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke.2073
+ __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke.2080
+ __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke_2.2074
+ __65-[SASamplePrinter displayStringForOnBehalfOfForTasks:includePid:]_block_invoke.2894
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.257
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.270
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.298
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.319
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.332
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.357
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.368
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.371
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.377
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.336
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.350
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.360
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_3.351
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_3.363
+ __OBJC_$_CLASS_METHODS_SALostPerfEvent(SAJSONSerialization|Serialization)
+ __OBJC_$_INSTANCE_METHODS_SALostPerfEvent(SAJSONSerialization|Serialization)
+ __OBJC_$_INSTANCE_METHODS_SALostPerfEventV7
+ __OBJC_$_INSTANCE_VARIABLES_SALostPerfEvent
+ __OBJC_$_INSTANCE_VARIABLES_SALostPerfEventV7
+ __OBJC_CLASS_PROTOCOLS_$_SALostPerfEvent(SAJSONSerialization|Serialization)
+ __OBJC_CLASS_RO_$_SALostPerfEvent
+ __OBJC_CLASS_RO_$_SALostPerfEventV7
+ __OBJC_METACLASS_RO_$_SALostPerfEvent
+ __OBJC_METACLASS_RO_$_SALostPerfEventV7
+ __ReadAheadTaskLevelInfo_block_invoke.2199
+ __ReadAheadTaskLevelInfo_block_invoke.2204
+ __ReadAheadTaskLevelInfo_block_invoke.2207
+ __SAKCDataReadAheadJetsamCoalitionInfo_block_invoke.2192
+ ___53+[SALostPerfEvent parseKTrace:findingLostPerfEvents:]_block_invoke
+ ___91-[SASampleStore(KPerf) deadReckonSamplesBeforeTimestamp:timestampIsSampleEvent:kperfState:]_block_invoke
+ ___block_descriptor_121_ea8_32s40s48s56s64s72r80r88r96r104r_e5_v8?0l
+ ___block_descriptor_270_ea8_32s40s48s56s64s72s80s88s96s104s112s120s128s136r144r152r160r168r176r184r192r200r_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_40_ea8_32s_e25_v16?0"SALostPerfEvent"8l
+ ___block_descriptor_64_e8_32bs40r48r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___copy_helper_block_e8_32b40r48r
+ ___copy_helper_block_ea8_32s40s48s56s64s72r80r88r96r104r
+ ___copy_helper_block_ea8_32s40s48s56s64s72s80s88s96s104s112s120s128s136r144r152r160r168r176r184r192r200r
+ ___destroy_helper_block_ea8_32s40s48s56s64s72r80r88r96r104r
+ ___destroy_helper_block_ea8_32s40s48s56s64s72s80s88s96s104s112s120s128s136r144r152r160r168r176r184r192r200r
+ __block_literal_global.1181
+ __block_literal_global.1376
+ __block_literal_global.1553
+ __block_literal_global.2002
+ __block_literal_global.2053
+ __block_literal_global.2057
+ __block_literal_global.2082
+ __block_literal_global.216
+ __block_literal_global.2182
+ __block_literal_global.2187
+ __block_literal_global.2218
+ __block_literal_global.222
+ __block_literal_global.2238
+ __block_literal_global.2255
+ __block_literal_global.2257
+ __block_literal_global.240
+ __block_literal_global.2546
+ __block_literal_global.2561
+ __block_literal_global.2649
+ __block_literal_global.2902
+ __block_literal_global.2936
+ __block_literal_global.2945
+ __block_literal_global.359
+ __block_literal_global.362
+ __block_literal_global.379
+ __block_literal_global.693
+ __block_literal_global.705
+ __block_literal_global.731
+ _domains
+ _lostPerfs
+ _modes
+ _objc_msgSend$domain
+ _objc_msgSend$initWithStartTime:reason:
+ _objc_msgSend$keysSortedByValueUsingSelector:
+ _objc_msgSend$lostPerf
+ _objc_msgSend$lostPerfEvents
+ _objc_msgSend$mode
+ _objc_msgSend$source
+ _sources
+ _types
- -[SASampleStore deadReckonSamplesBeforeTimestamp:kperfState:]
- GCC_except_table108
- GCC_except_table120
- GCC_except_table129
- GCC_except_table183
- GCC_except_table244
- GCC_except_table247
- GCC_except_table252
- GCC_except_table258
- GCC_except_table294
- GCC_except_table309
- GCC_except_table42
- GCC_except_table45
- GCC_except_table51
- GCC_except_table573
- GCC_except_table576
- GCC_except_table581
- GCC_except_table63
- GCC_except_table69
- GCC_except_table70
- GCC_except_table77
- GCC_except_table83
- GCC_except_table93
- GCC_except_table98
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1577
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1585
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1588
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1593
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1597
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke_2.1594
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke_2.1598
- __110-[SASamplePrinter printSingleStackForTasks:limitToDispatchQueueIds:limitToThreadIds:intersection:sampleCount:]_block_invoke.2070
- __110-[SASamplePrinter printSingleStackForTasks:limitToDispatchQueueIds:limitToThreadIds:intersection:sampleCount:]_block_invoke.2074
- __116-[SASampleStore(KPerf) addLoadInfoFromKTrace:lastKTraceEventTimestamp:checkForNewLoadInfosEvenWithExistingLoadInfo:]_block_invoke.212
- __123-[SASamplePrinter addHeaderForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:toStack:task:taskSampleCount:]_block_invoke.2176
- __123-[SASamplePrinter addHeaderForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:toStack:task:taskSampleCount:]_block_invoke.2179
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.160
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.163
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.168
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.171
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.177
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.180
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.192
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.197
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.202
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.206
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_2.184
- __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2574
- __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2590
- __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2594
- __245-[SASamplePrinter addStackForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:task:toRootObjects:nameChanges:dispatchQueueChanges:swiftTaskChanges:threadChanges:priorityChanges:microstackshotSummary:onlyHeaviestStack:includeState:]_block_invoke.2536
- __245-[SASamplePrinter addStackForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:task:toRootObjects:nameChanges:dispatchQueueChanges:swiftTaskChanges:threadChanges:priorityChanges:microstackshotSummary:onlyHeaviestStack:includeState:]_block_invoke.2545
- __29-[SASamplePrinter preprocess]_block_invoke.1468
- __29-[SASamplePrinter preprocess]_block_invoke.1472
- __29-[SASampleStore gatherTrials]_block_invoke.670
- __29-[SASampleStore gatherTrials]_block_invoke_2.671
- __30-[SASamplePrinter printHeader]_block_invoke.1165
- __30-[SASamplePrinter printHeader]_block_invoke.1177
- __30-[SASamplePrinter printHeader]_block_invoke.1360
- __30-[SASamplePrinter printHeader]_block_invoke.1389
- __30-[SASamplePrinter printHeader]_block_invoke.1396
- __30-[SASamplePrinter printHeader]_block_invoke.1411
- __30-[SASamplePrinter printHeader]_block_invoke_2.1306
- __30-[SASamplePrinter printHeader]_block_invoke_2.1361
- __37-[SASamplePrinter sortHeavyCallTree:]_block_invoke.2930
- __37-[SASamplePrinter sortHeavyCallTree:]_block_invoke.2935
- __40-[SASampleStore gatherRootInstalledInfo]_block_invoke.745
- __41-[SASamplePrinter printTasksIndividually]_block_invoke.1484
- __41-[SASamplePrinter printTasksIndividually]_block_invoke.1487
- __41-[SASamplePrinter printTasksIndividually]_block_invoke.1493
- __41-[SASamplePrinter printTasksIndividually]_block_invoke.1522
- __41-[SASamplePrinter printTasksIndividually]_block_invoke_2.1488
- __41-[SASamplePrinter printTasksIndividually]_block_invoke_2.1494
- __41-[SASamplePrinter printTasksIndividually]_block_invoke_3.1489
- __44-[SASamplePrinter printTasksWithAggregation]_block_invoke.1532
- __44-[SASamplePrinter printTasksWithAggregation]_block_invoke.1538
- __461-[SASamplePrinter stateChangeStringForThreadState:serialDispatchQueue:swiftTaskStates:thread:threadStateIndexes:taskState:task:iteratorIndex:missingStateIsInAnotherStack:numSamplesOmittedSincePreviousDisplayedSample:sampleTimestamp:previousSampleTimestamp:previousDisplayedTimestamp:previousTaskState:previousThread:previousThreadState:dispatchQueueChanges:swiftTaskChanges:priorityChanges:nameChanges:threadChanges:isTimeJump:ioEventsSincePreviousThreadState:]_block_invoke.2516
- __461-[SASamplePrinter stateChangeStringForThreadState:serialDispatchQueue:swiftTaskStates:thread:threadStateIndexes:taskState:task:iteratorIndex:missingStateIsInAnotherStack:numSamplesOmittedSincePreviousDisplayedSample:sampleTimestamp:previousSampleTimestamp:previousDisplayedTimestamp:previousTaskState:previousThread:previousThreadState:dispatchQueueChanges:swiftTaskChanges:priorityChanges:nameChanges:threadChanges:isTimeJump:ioEventsSincePreviousThreadState:]_block_invoke.2520
- __48-[SASamplePrinter copyDescriptionForTimeRanges:]_block_invoke.2703
- __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2122
- __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2126
- __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2128
- __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2131
- __50-[SASamplePrinter sortedLoadInfosForBinaryImages:]_block_invoke.1986
- __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke.2033
- __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke.2037
- __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke_2.2041
- __53-[SASampleStore(KPerf) forwardFillFromLastStackshot:]_block_invoke.395
- __55-[SASampleStore(KPerf) backfillExclaveFromKPerf:state:]_block_invoke.105
- __55-[SASampleStore(KPerf) backfillExclaveFromKPerf:state:]_block_invoke.99
- __56-[SASamplePrinter stacksForThread:task:taskSampleCount:]_block_invoke.2159
- __56-[SASampleStore(SASampleStoreNSCoding) encodeWithCoder:]_block_invoke.1560
- __61-[SASamplePrinter stacksForSwiftAsyncInTask:taskSampleCount:]_block_invoke.2632
- __61-[SASamplePrinter stacksForSwiftAsyncInTask:taskSampleCount:]_block_invoke_2.2633
- __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke.2074
- __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke.2081
- __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke_2.2075
- __65-[SASamplePrinter displayStringForOnBehalfOfForTasks:includePid:]_block_invoke.2881
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.246
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.249
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.290
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.303
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.324
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.341
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.358
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.361
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.365
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.328
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.342
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.352
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_3.343
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_3.355
- __ReadAheadTaskLevelInfo_block_invoke.2200
- __ReadAheadTaskLevelInfo_block_invoke.2205
- __ReadAheadTaskLevelInfo_block_invoke.2208
- __SAKCDataReadAheadJetsamCoalitionInfo_block_invoke.2193
- ___68-[SASampleStore(KPerf) deadReckonSamplesBeforeTimestamp:kperfState:]_block_invoke
- ___block_descriptor_113_ea8_32s40s48s56s64r72r80r88r96r_e5_v8?0l
- ___block_descriptor_262_ea8_32s40s48s56s64s72s80s88s96s104s112s120s128r136r144r152r160r168r176r184r192r_e30_v32?0"SAThreadState"8Q16^B24l
- ___copy_helper_block_ea8_32s40s48s56s64r72r80r88r96r
- ___copy_helper_block_ea8_32s40s48s56s64s72s80s88s96s104s112s120s128r136r144r152r160r168r176r184r192r
- ___destroy_helper_block_ea8_32s40s48s56s64r72r80r88r96r
- ___destroy_helper_block_ea8_32s40s48s56s64s72s80s88s96s104s112s120s128r136r144r152r160r168r176r184r192r
- __block_literal_global.1168
- __block_literal_global.1363
- __block_literal_global.1540
- __block_literal_global.1989
- __block_literal_global.2040
- __block_literal_global.2044
- __block_literal_global.208
- __block_literal_global.2083
- __block_literal_global.214
- __block_literal_global.2183
- __block_literal_global.2188
- __block_literal_global.2219
- __block_literal_global.2239
- __block_literal_global.2256
- __block_literal_global.2258
- __block_literal_global.232
- __block_literal_global.2533
- __block_literal_global.2548
- __block_literal_global.2636
- __block_literal_global.2889
- __block_literal_global.2923
- __block_literal_global.2932
- __block_literal_global.351
- __block_literal_global.354
- __block_literal_global.367
- __block_literal_global.702
- __block_literal_global.714
- __block_literal_global.740

```
