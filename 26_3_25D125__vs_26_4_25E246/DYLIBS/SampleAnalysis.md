## SampleAnalysis

> `/System/Library/PrivateFrameworks/SampleAnalysis.framework/Versions/A/SampleAnalysis`

```diff

-415.0.0.0.0
-  __TEXT.__text: 0x10a9ac
-  __TEXT.__auth_stubs: 0x18e0
-  __TEXT.__objc_methlist: 0x5f14
-  __TEXT.__const: 0x378
+427.0.0.0.0
+  __TEXT.__text: 0x13651c
+  __TEXT.__auth_stubs: 0x1930
+  __TEXT.__objc_methlist: 0x6494
+  __TEXT.__const: 0x388
   __TEXT.__dlopen_cstrs: 0x1ca
-  __TEXT.__cstring: 0x19244
-  __TEXT.__oslogstring: 0xd312
-  __TEXT.__gcc_except_tab: 0xa714
-  __TEXT.__unwind_info: 0x22e8
-  __TEXT.__objc_classname: 0xb41
-  __TEXT.__objc_methname: 0xe105
-  __TEXT.__objc_methtype: 0x1ac3
-  __TEXT.__objc_stubs: 0x8460
-  __DATA_CONST.__got: 0x460
-  __DATA_CONST.__const: 0x1310
-  __DATA_CONST.__objc_classlist: 0x420
+  __TEXT.__cstring: 0x1a34c
+  __TEXT.__oslogstring: 0xd44b
+  __TEXT.__gcc_except_tab: 0x24b44
+  __TEXT.__unwind_info: 0x4148
+  __TEXT.__objc_classname: 0xb62
+  __TEXT.__objc_methname: 0xf116
+  __TEXT.__objc_methtype: 0x1a67
+  __TEXT.__objc_stubs: 0x8c20
+  __DATA_CONST.__got: 0x470
+  __DATA_CONST.__const: 0x1348
+  __DATA_CONST.__objc_classlist: 0x430
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2b78
-  __DATA_CONST.__objc_superrefs: 0x2c0
+  __DATA_CONST.__objc_selrefs: 0x2db0
+  __DATA_CONST.__objc_superrefs: 0x2d0
   __DATA_CONST.__objc_arraydata: 0x1e8
-  __AUTH_CONST.__auth_got: 0xc88
+  __AUTH_CONST.__auth_got: 0xcb0
   __AUTH_CONST.__auth_ptr: 0x40
-  __AUTH_CONST.__const: 0x4070
-  __AUTH_CONST.__cfstring: 0xd200
-  __AUTH_CONST.__objc_const: 0x10718
-  __AUTH_CONST.__objc_intobj: 0x2e8
+  __AUTH_CONST.__const: 0x4140
+  __AUTH_CONST.__cfstring: 0xdae0
+  __AUTH_CONST.__objc_const: 0x114d0
+  __AUTH_CONST.__objc_intobj: 0x300
   __AUTH_CONST.__objc_arrayobj: 0x228
-  __AUTH.__objc_data: 0xa0
+  __AUTH.__objc_data: 0x50
   __AUTH.__thread_vars: 0x60
   __AUTH.__thread_bss: 0x20
-  __DATA.__objc_ivar: 0xd5c
+  __DATA.__objc_ivar: 0xea8
   __DATA.__data: 0x5c4
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x30
   __DATA.__common: 0x4b0
-  __DATA_DIRTY.__objc_ivar: 0x48
-  __DATA_DIRTY.__objc_data: 0x28a0
+  __DATA_DIRTY.__objc_ivar: 0x10
+  __DATA_DIRTY.__objc_data: 0x2990
   __DATA_DIRTY.__bss: 0x500
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /usr/lib/libdscsym.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: DC625BC5-6271-3886-8029-5E9F779A978D
-  Functions: 3010
-  Symbols:   7233
+  UUID: FA5054DB-F9A2-3D52-AAE5-24624BDD8165
+  Functions: 3150
+  Symbols:   8391
   CStrings:  0
 
Symbols:
+ +[SABlockingInfo displaysSameContent:other:pid:tid:displayOptions:]
+ +[SACallTreeState treeCountedStateWithBlockingInfos:isPartOfADeadlock:isBlockedByADeadlock:state:microstackshotState:pid:threadId:threadPriority:timeRange:originPid:proximatePid:startSampleIndex:sampleCount:]
+ +[SAKPerfState kperfStateWithSession:petTimerID:]
+ +[SATaskState stateWithStackshotTaskV1:machTimebase:hwPageSize:pagesGrabbedTotal:pagesGrabbedIOPLUPL:energyNJ:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:]
+ +[SAThreadState stateWithKCDataDeltaThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:blockingInfos:]
+ +[SAThreadState stateWithKCDataDeltaThreadV3:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:blockingInfos:threadPolicyVersion:]
+ +[SAThreadState stateWithKCDataThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:blockingInfos:]
+ +[SAThreadState stateWithKCDataThreadV4:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:blockingInfos:threadPolicyVersion:threadInstructionCycles:]
+ +[SAThreadStateMicrostackshot stateWithMicrostackshot:thread:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:pmiCycleInterval:vmFaultAddress:vmFaultIntervalPages:vmFaultType:vmFaultFlags:pageGrabUPLSampleCount:pageGrabIOPLSampleCount:pageGrabIntervalPages:pageGrabVMTag:pageGrabFlags:]
+ +[SAVMRangeLock vmRangeLockWithKCDataVMRL:]
+ +[SAVMRangeLock(Serialization) classDictionaryKey]
+ +[SAVMRangeLock(Serialization) newInstanceWithoutReferencesFromSerializedBuffer:bufferLength:]
+ -[SABinary setSymbolOwner:fromDisk:]
+ -[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:dsymOnly:]
+ -[SABinary(Serialization) numSegmentsForSerializedBufferLength:]
+ -[SABlockingInfo compare:]
+ -[SABlockingInfo descriptionForPid:tid:threadPriority:options:nameCallback:]
+ -[SABlockingInfo displaysSameContentAs:forPid:tid:displayOptions:]
+ -[SABlockingInfo displaysSomethingForPid:tid:displayOptions:]
+ -[SACallTreeState initWithBlockingInfos:isPartOfADeadlock:isBlockedByADeadlock:state:microstackshotState:pid:threadId:threadPriority:timeRange:originPid:proximatePid:startSampleIndex:sampleCount:]
+ -[SACountedState compare:]
+ -[SACountedState copyWithZone:]
+ -[SACountedState cpuNum]
+ -[SACountedState cpuSpeedMhz]
+ -[SACountedState debugDescription]
+ -[SACountedState eCore]
+ -[SACountedState hasCPUNum]
+ -[SACountedState hash]
+ -[SACountedState initWithThreadState:sampleStore:printOptions:haveAnyOnlyPMIMicrostackshots:pmiCycleIntervalChanges:haveAnyOnlyVMFaultMicrostackshots:vmFaultIntervalChanges:haveAnyOnlyPageGrabMicrostackshots:pageGrabIntervalChanges:]
+ -[SACountedState isEmpty]
+ -[SACountedState isEqual:]
+ -[SACountedState mCore]
+ -[SACountedState pCore]
+ -[SACountedState pageGrabFlags]
+ -[SACountedState pageGrabIntervalPages]
+ -[SACountedState pageGrabVMTag]
+ -[SACountedState pmiCycleInterval]
+ -[SACountedState runnable]
+ -[SACountedState running]
+ -[SACountedState setCpuNum:]
+ -[SACountedState setPageGrabIntervalPages:]
+ -[SACountedState setVmFaultIntervalPages:]
+ -[SACountedState suspended]
+ -[SACountedState vmFaultFlags]
+ -[SACountedState vmFaultIntervalPages]
+ -[SACountedState vmFaultType]
+ -[SAInstruction(Serialization) numInlineFramesForSerializedBufferLength:]
+ -[SAMicrostackshotStatistics page_grab]
+ -[SAMicrostackshotStatistics vm_fault]
+ -[SASamplePrintOptions displayPageGrabIntervalInCallTrees]
+ -[SASamplePrintOptions displayPageGrabTypeInCallTrees]
+ -[SASamplePrintOptions displayPageGrabVMTagInCallTrees]
+ -[SASamplePrintOptions displayVMFaultAddressAsLeafFrame]
+ -[SASamplePrintOptions displayVMFaultIntervalInCallTrees]
+ -[SASamplePrintOptions displayVMFaultTypeInCallTrees]
+ -[SASamplePrintOptions omitStacksWithMCore]
+ -[SASamplePrintOptions repeatPrimaryStateInCallTrees]
+ -[SASamplePrintOptions setDisplayPageGrabIntervalInCallTrees:]
+ -[SASamplePrintOptions setDisplayPageGrabTypeInCallTrees:]
+ -[SASamplePrintOptions setDisplayPageGrabVMTagInCallTrees:]
+ -[SASamplePrintOptions setDisplayVMFaultAddressAsLeafFrame:]
+ -[SASamplePrintOptions setDisplayVMFaultIntervalInCallTrees:]
+ -[SASamplePrintOptions setDisplayVMFaultTypeInCallTrees:]
+ -[SASamplePrintOptions setOmitStacksWithMCore:]
+ -[SASamplePrintOptions setRepeatPrimaryStateInCallTrees:]
+ -[SASamplePrintOptions setShowTaskEnergyAsLeafFrame:]
+ -[SASamplePrintOptions showTaskEnergyAsLeafFrame]
+ -[SASamplePrinter addStackHeaderToStream:threadIds:dispatchQueues:swiftTasks:isIdleWorkQueue:threadName:threadNameChanges:count:firstSampleIndex:lastSampleIndex:timeWhenFirstAttemptedToSample:minPriority:maxPriority:minBasePriority:maxBasePriority:cpuTimeNs:cpuInstructions:cpuCycles:isProcessorIdleThread:isGlobalForcedIdleThread:ioSize:numIOs:timeSinceThreadRan:timeSinceThreadWasMadeRunnable:]
+ -[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numFaults:numPageins:numPagesGrabbedTotal:numPagesGrabbedIOPLUPL:vmFaultTypeCounts:pageGrabTypeCounts:pageGrabVMTagCounts:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:energyNJ:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]
+ -[SASamplePrinter compareFrame1:frame2:]
+ -[SASamplePrinter extraSampleCountForThreadState:]
+ -[SASamplePrinter preprocess]
+ -[SASampleStore _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]
+ -[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:vmrls:exclaveInfo:]
+ -[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]
+ -[SASampleStore addKCDataThreadV4:threadV2:deltaThreadV3:deltaThreadV2:timestamp:sampleIndex:stack:threadExclavesInfo:threadName:dispatchQueueLabel:waitInfo:waitInfoPortLabelInfo:turnstileInfo:turnstileInfoPortLabelInfo:vmrlsForThread:instructionCycles:task:kernelTask:taskIsSuspended:]
+ -[SASampleStore disconnectMappingsInterval]
+ -[SASampleStore initWithPAStyleCoder:]
+ -[SASampleStore isMCoreForCPUNum:]
+ -[SASampleStore setDisconnectMappingsInterval:]
+ -[SASharedCache(Serialization) numLoadInfosForSerializedBufferLength:]
+ -[SATaskState energyNJ]
+ -[SATaskState pagesGrabbedIOPLUPL]
+ -[SATaskState pagesGrabbedTotal]
+ -[SAThreadState blockingInfos]
+ -[SAThreadState initWithKCDataDeltaThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:blockingInfos:]
+ -[SAThreadState initWithKCDataDeltaThreadV3:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:blockingInfos:threadPolicyVersion:]
+ -[SAThreadState initWithKCDataThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:blockingInfos:]
+ -[SAThreadState initWithKCDataThreadV4:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:blockingInfos:threadPolicyVersion:threadInstructionCycles:]
+ -[SAThreadState isPageGrabRecord]
+ -[SAThreadState isVMFaultRecord]
+ -[SAThreadState numMicrostackshotTypes]
+ -[SAThreadState pageGrabFlags]
+ -[SAThreadState pageGrabIOPLSampleCount]
+ -[SAThreadState pageGrabIntervalPages]
+ -[SAThreadState pageGrabUPLSampleCount]
+ -[SAThreadState pageGrabVMTag]
+ -[SAThreadState pmiCycleExtraSampleCount]
+ -[SAThreadState setPageGrabIntervalPages:]
+ -[SAThreadState setVmFaultIntervalPages:]
+ -[SAThreadState vmFaultAddress]
+ -[SAThreadState vmFaultExtraSampleCount]
+ -[SAThreadState vmFaultFlags]
+ -[SAThreadState vmFaultIntervalPages]
+ -[SAThreadState vmFaultType]
+ -[SAThreadStateMicrostackshot isPageGrabRecord]
+ -[SAThreadStateMicrostackshot isVMFaultRecord]
+ -[SAThreadStateMicrostackshot numMicrostackshotTypes]
+ -[SAThreadStateMicrostackshot pageGrabFlags]
+ -[SAThreadStateMicrostackshot pageGrabIOPLSampleCount]
+ -[SAThreadStateMicrostackshot pageGrabIntervalPages]
+ -[SAThreadStateMicrostackshot pageGrabUPLSampleCount]
+ -[SAThreadStateMicrostackshot pageGrabVMTag]
+ -[SAThreadStateMicrostackshot pmiCycleExtraSampleCount]
+ -[SAThreadStateMicrostackshot setPageGrabIntervalPages:]
+ -[SAThreadStateMicrostackshot setVmFaultIntervalPages:]
+ -[SAThreadStateMicrostackshot vmFaultAddress]
+ -[SAThreadStateMicrostackshot vmFaultExtraSampleCount]
+ -[SAThreadStateMicrostackshot vmFaultFlags]
+ -[SAThreadStateMicrostackshot vmFaultIntervalPages]
+ -[SAThreadStateMicrostackshot vmFaultType]
+ -[SATurnstileInfo displaysSomethingForPid:tid:displayOptions:]
+ -[SAVMRangeLock blockerAtomic]
+ -[SAVMRangeLock blockerExclusive]
+ -[SAVMRangeLock blockerShared]
+ -[SAVMRangeLock blockerStreaming]
+ -[SAVMRangeLock blockingPid]
+ -[SAVMRangeLock blockingTid]
+ -[SAVMRangeLock debugDescription]
+ -[SAVMRangeLock descriptionForPid:tid:threadPriority:options:nameCallback:]
+ -[SAVMRangeLock displaysSomethingForPid:tid:displayOptions:]
+ -[SAVMRangeLock flags]
+ -[SAVMRangeLock init]
+ -[SAVMRangeLock isEqual:]
+ -[SAVMRangeLock waiterAtomic]
+ -[SAVMRangeLock waiterExclusive]
+ -[SAVMRangeLock waiterShared]
+ -[SAVMRangeLock waiterStreaming]
+ -[SAVMRangeLock(Serialization) addSelfToBuffer:bufferLength:withCompletedSerializationDictionary:]
+ -[SAVMRangeLock(Serialization) addSelfToSerializationDictionary:]
+ -[SAVMRangeLock(Serialization) populateReferencesUsingBuffer:bufferLength:andDeserializationDictionary:andDataBufferDictionary:]
+ -[SAVMRangeLock(Serialization) sizeInBytesForSerializedVersion]
+ -[SAWaitInfo descriptionForPid:tid:threadPriority:options:nameCallback:]
+ -[SAWaitInfo displaysSomethingForPid:tid:displayOptions:]
+ .str.145
+ .str.146
+ .str.147
+ .str.148
+ .str.159
+ .str.160
+ .str.161
+ .str.162
+ .str.163
+ .str.164
+ .str.165
+ .str.166
+ GCC_except_table1
+ GCC_except_table108
+ GCC_except_table109
+ GCC_except_table111
+ GCC_except_table120
+ GCC_except_table125
+ GCC_except_table127
+ GCC_except_table129
+ GCC_except_table136
+ GCC_except_table137
+ GCC_except_table138
+ GCC_except_table139
+ GCC_except_table140
+ GCC_except_table141
+ GCC_except_table142
+ GCC_except_table143
+ GCC_except_table144
+ GCC_except_table145
+ GCC_except_table146
+ GCC_except_table147
+ GCC_except_table148
+ GCC_except_table150
+ GCC_except_table151
+ GCC_except_table152
+ GCC_except_table153
+ GCC_except_table154
+ GCC_except_table155
+ GCC_except_table156
+ GCC_except_table157
+ GCC_except_table158
+ GCC_except_table159
+ GCC_except_table162
+ GCC_except_table163
+ GCC_except_table164
+ GCC_except_table165
+ GCC_except_table168
+ GCC_except_table169
+ GCC_except_table170
+ GCC_except_table171
+ GCC_except_table172
+ GCC_except_table174
+ GCC_except_table175
+ GCC_except_table177
+ GCC_except_table178
+ GCC_except_table179
+ GCC_except_table180
+ GCC_except_table181
+ GCC_except_table182
+ GCC_except_table183
+ GCC_except_table186
+ GCC_except_table187
+ GCC_except_table188
+ GCC_except_table189
+ GCC_except_table190
+ GCC_except_table191
+ GCC_except_table192
+ GCC_except_table194
+ GCC_except_table196
+ GCC_except_table197
+ GCC_except_table198
+ GCC_except_table199
+ GCC_except_table200
+ GCC_except_table201
+ GCC_except_table202
+ GCC_except_table203
+ GCC_except_table204
+ GCC_except_table205
+ GCC_except_table206
+ GCC_except_table207
+ GCC_except_table208
+ GCC_except_table210
+ GCC_except_table211
+ GCC_except_table213
+ GCC_except_table215
+ GCC_except_table216
+ GCC_except_table217
+ GCC_except_table219
+ GCC_except_table223
+ GCC_except_table224
+ GCC_except_table225
+ GCC_except_table229
+ GCC_except_table230
+ GCC_except_table231
+ GCC_except_table232
+ GCC_except_table234
+ GCC_except_table235
+ GCC_except_table236
+ GCC_except_table237
+ GCC_except_table238
+ GCC_except_table239
+ GCC_except_table240
+ GCC_except_table241
+ GCC_except_table243
+ GCC_except_table244
+ GCC_except_table246
+ GCC_except_table247
+ GCC_except_table249
+ GCC_except_table250
+ GCC_except_table251
+ GCC_except_table252
+ GCC_except_table254
+ GCC_except_table257
+ GCC_except_table259
+ GCC_except_table26
+ GCC_except_table260
+ GCC_except_table262
+ GCC_except_table263
+ GCC_except_table264
+ GCC_except_table266
+ GCC_except_table267
+ GCC_except_table268
+ GCC_except_table269
+ GCC_except_table270
+ GCC_except_table271
+ GCC_except_table272
+ GCC_except_table273
+ GCC_except_table274
+ GCC_except_table275
+ GCC_except_table276
+ GCC_except_table277
+ GCC_except_table279
+ GCC_except_table28
+ GCC_except_table280
+ GCC_except_table281
+ GCC_except_table282
+ GCC_except_table283
+ GCC_except_table284
+ GCC_except_table285
+ GCC_except_table286
+ GCC_except_table287
+ GCC_except_table288
+ GCC_except_table289
+ GCC_except_table290
+ GCC_except_table293
+ GCC_except_table294
+ GCC_except_table296
+ GCC_except_table298
+ GCC_except_table30
+ GCC_except_table300
+ GCC_except_table301
+ GCC_except_table302
+ GCC_except_table303
+ GCC_except_table304
+ GCC_except_table306
+ GCC_except_table307
+ GCC_except_table308
+ GCC_except_table309
+ GCC_except_table31
+ GCC_except_table313
+ GCC_except_table314
+ GCC_except_table315
+ GCC_except_table316
+ GCC_except_table317
+ GCC_except_table318
+ GCC_except_table319
+ GCC_except_table320
+ GCC_except_table321
+ GCC_except_table322
+ GCC_except_table323
+ GCC_except_table324
+ GCC_except_table325
+ GCC_except_table326
+ GCC_except_table327
+ GCC_except_table328
+ GCC_except_table329
+ GCC_except_table330
+ GCC_except_table331
+ GCC_except_table332
+ GCC_except_table333
+ GCC_except_table334
+ GCC_except_table335
+ GCC_except_table336
+ GCC_except_table337
+ GCC_except_table338
+ GCC_except_table339
+ GCC_except_table340
+ GCC_except_table341
+ GCC_except_table342
+ GCC_except_table343
+ GCC_except_table344
+ GCC_except_table345
+ GCC_except_table348
+ GCC_except_table349
+ GCC_except_table350
+ GCC_except_table351
+ GCC_except_table352
+ GCC_except_table354
+ GCC_except_table355
+ GCC_except_table356
+ GCC_except_table357
+ GCC_except_table358
+ GCC_except_table359
+ GCC_except_table36
+ GCC_except_table360
+ GCC_except_table361
+ GCC_except_table362
+ GCC_except_table365
+ GCC_except_table366
+ GCC_except_table367
+ GCC_except_table369
+ GCC_except_table373
+ GCC_except_table374
+ GCC_except_table375
+ GCC_except_table376
+ GCC_except_table377
+ GCC_except_table379
+ GCC_except_table381
+ GCC_except_table382
+ GCC_except_table387
+ GCC_except_table388
+ GCC_except_table389
+ GCC_except_table390
+ GCC_except_table394
+ GCC_except_table395
+ GCC_except_table396
+ GCC_except_table397
+ GCC_except_table400
+ GCC_except_table401
+ GCC_except_table42
+ GCC_except_table45
+ GCC_except_table51
+ GCC_except_table591
+ GCC_except_table594
+ GCC_except_table595
+ GCC_except_table597
+ GCC_except_table598
+ GCC_except_table60
+ GCC_except_table600
+ GCC_except_table601
+ GCC_except_table602
+ GCC_except_table603
+ GCC_except_table607
+ GCC_except_table608
+ GCC_except_table61
+ GCC_except_table611
+ GCC_except_table613
+ GCC_except_table616
+ GCC_except_table617
+ GCC_except_table627
+ GCC_except_table63
+ GCC_except_table636
+ GCC_except_table637
+ GCC_except_table641
+ GCC_except_table69
+ GCC_except_table70
+ GCC_except_table77
+ GCC_except_table8
+ GCC_except_table83
+ GCC_except_table93
+ GCC_except_table96
+ GCC_except_table97
+ GCC_except_table98
+ OBJC_IVAR_$_SABinary._onlyCheckedForDsymWhenLastSymbolicated
+ OBJC_IVAR_$_SACallTreeState._blockingInfos
+ OBJC_IVAR_$_SACallTreeState._energyNJ
+ OBJC_IVAR_$_SACallTreeState._pageGrabIOPLSampleCount
+ OBJC_IVAR_$_SACallTreeState._pageGrabUPLSampleCount
+ OBJC_IVAR_$_SACallTreeStateChildren._originPid
+ OBJC_IVAR_$_SACallTreeStateChildren._proximatePid
+ OBJC_IVAR_$_SACountedState._cpuNumOffByOne
+ OBJC_IVAR_$_SACountedState._cpuSpeedMhz
+ OBJC_IVAR_$_SACountedState._eCore
+ OBJC_IVAR_$_SACountedState._mCore
+ OBJC_IVAR_$_SACountedState._pCore
+ OBJC_IVAR_$_SACountedState._pageGrabFlags
+ OBJC_IVAR_$_SACountedState._pageGrabIntervalPages
+ OBJC_IVAR_$_SACountedState._pageGrabVMTag
+ OBJC_IVAR_$_SACountedState._pmiCycleInterval
+ OBJC_IVAR_$_SACountedState._runnable
+ OBJC_IVAR_$_SACountedState._running
+ OBJC_IVAR_$_SACountedState._suspended
+ OBJC_IVAR_$_SACountedState._vmFaultFlags
+ OBJC_IVAR_$_SACountedState._vmFaultIntervalPages
+ OBJC_IVAR_$_SACountedState._vmFaultType
+ OBJC_IVAR_$_SAMicrostackshotStatistics._page_grab
+ OBJC_IVAR_$_SAMicrostackshotStatistics._vm_fault
+ OBJC_IVAR_$_SASamplePrintOptions._displayPageGrabIntervalInCallTrees
+ OBJC_IVAR_$_SASamplePrintOptions._displayPageGrabTypeInCallTrees
+ OBJC_IVAR_$_SASamplePrintOptions._displayPageGrabVMTagInCallTrees
+ OBJC_IVAR_$_SASamplePrintOptions._displayVMFaultAddressAsLeafFrame
+ OBJC_IVAR_$_SASamplePrintOptions._displayVMFaultIntervalInCallTrees
+ OBJC_IVAR_$_SASamplePrintOptions._displayVMFaultTypeInCallTrees
+ OBJC_IVAR_$_SASamplePrintOptions._omitStacksWithMCore
+ OBJC_IVAR_$_SASamplePrintOptions._repeatPrimaryStateInCallTrees
+ OBJC_IVAR_$_SASamplePrintOptions._showTaskEnergyAsLeafFrame
+ OBJC_IVAR_$_SASamplePrinter._countedStateCache
+ OBJC_IVAR_$_SASamplePrinter._extraSampleCount
+ OBJC_IVAR_$_SASamplePrinter._extraSampleCountForTask
+ OBJC_IVAR_$_SASamplePrinter._haveAnyOnlyPMIMicrostackshots
+ OBJC_IVAR_$_SASamplePrinter._haveAnyOnlyPageGrabMicrostackshots
+ OBJC_IVAR_$_SASamplePrinter._haveAnyOnlyVMFaultMicrostackshots
+ OBJC_IVAR_$_SASamplePrinter._numSamplesWhenLastPreprocessed
+ OBJC_IVAR_$_SASamplePrinter._pageGrabIntervalPagesMax
+ OBJC_IVAR_$_SASamplePrinter._pageGrabIntervalPagesMin
+ OBJC_IVAR_$_SASamplePrinter._pageGrabTypeCounts
+ OBJC_IVAR_$_SASamplePrinter._pageGrabTypeCountsByTask
+ OBJC_IVAR_$_SASamplePrinter._pageGrabVMTagCounts
+ OBJC_IVAR_$_SASamplePrinter._pageGrabVMTagCountsByTask
+ OBJC_IVAR_$_SASamplePrinter._pmiCycleIntervalMax
+ OBJC_IVAR_$_SASamplePrinter._pmiCycleIntervalMin
+ OBJC_IVAR_$_SASamplePrinter._vmFaultIntervalPagesMax
+ OBJC_IVAR_$_SASamplePrinter._vmFaultIntervalPagesMin
+ OBJC_IVAR_$_SASamplePrinter._vmFaultTypeCounts
+ OBJC_IVAR_$_SASamplePrinter._vmFaultTypeCountsByTask
+ OBJC_IVAR_$_SASampleStore._disconnectMappingsInterval
+ OBJC_IVAR_$_SASampleStore._lastMicrostackshotSampleCount
+ OBJC_IVAR_$_SASampleStore._lastMicrostackshotWallTime
+ OBJC_IVAR_$_SASampleStore._numMicrostackshotsLost
+ OBJC_IVAR_$_SASampleStore._pageGrabIntervalPagesMostRecent
+ OBJC_IVAR_$_SASampleStore._vmFaultIntervalPagesMostRecent
+ OBJC_IVAR_$_SAStack._sampleCount
+ OBJC_IVAR_$_SATaskState._energyNJ
+ OBJC_IVAR_$_SATaskState._pagesGrabbedIOPLUPL
+ OBJC_IVAR_$_SATaskState._pagesGrabbedTotal
+ OBJC_IVAR_$_SAThreadCallTree._dispatchQueue
+ OBJC_IVAR_$_SAThreadCallTree._swiftTask
+ OBJC_IVAR_$_SAThreadCallTree._thread
+ OBJC_IVAR_$_SAThreadState._blockingInfos
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._cpuSpeed100Mhz
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._microstackshotFlags
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._pageGrabFlags
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._pageGrabIOPLSampleCount
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._pageGrabIntervalPages
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._pageGrabUPLSampleCount
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._pageGrabVMTag
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._pmiCycleInterval
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._vmFaultAddress
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._vmFaultFlags
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._vmFaultIntervalPages
+ OBJC_IVAR_$_SAThreadStateMicrostackshot._vmFaultType
+ OBJC_IVAR_$_SATurnstileInfoWithPortLabel._portDomain
+ OBJC_IVAR_$_SATurnstileInfoWithPortLabel._portFlags
+ OBJC_IVAR_$_SATurnstileInfoWithPortLabel._portName
+ OBJC_IVAR_$_SAVMRangeLock._blockerAtomic
+ OBJC_IVAR_$_SAVMRangeLock._blockerExclusive
+ OBJC_IVAR_$_SAVMRangeLock._blockerShared
+ OBJC_IVAR_$_SAVMRangeLock._blockerStreaming
+ OBJC_IVAR_$_SAVMRangeLock._blockingTid
+ OBJC_IVAR_$_SAVMRangeLock._flags
+ OBJC_IVAR_$_SAVMRangeLock._waiterAtomic
+ OBJC_IVAR_$_SAVMRangeLock._waiterExclusive
+ OBJC_IVAR_$_SAVMRangeLock._waiterShared
+ OBJC_IVAR_$_SAVMRangeLock._waiterStreaming
+ OBJC_IVAR_$_SAWaitInfoWithPortLabel._portDomain
+ OBJC_IVAR_$_SAWaitInfoWithPortLabel._portFlags
+ OBJC_IVAR_$_SAWaitInfoWithPortLabel._portName
+ _CSSymbolicatorForeachSharedCacheSymbolicatorWithFlagsAndNotification
+ _OBJC_CLASS_$_SACountedState
+ _OBJC_CLASS_$_SAVMRangeLock
+ _OBJC_EHTYPE_$_NSException
+ _OBJC_METACLASS_$_SACountedState
+ _OBJC_METACLASS_$_SAVMRangeLock
+ _SACopyStringForPageGrabType
+ _SACopyStringForVMFaultType
+ _SAFormattedBytesDoubleEx
+ _SAFormattedDouble
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1781
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1789
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1792
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1797
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1801
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1805
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1818
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1822
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1824
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke_2.1798
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke_2.1802
+ __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke_2.1825
+ __110-[SASamplePrinter printSingleStackForTasks:limitToDispatchQueueIds:limitToThreadIds:intersection:sampleCount:]_block_invoke.2313
+ __110-[SASamplePrinter printSingleStackForTasks:limitToDispatchQueueIds:limitToThreadIds:intersection:sampleCount:]_block_invoke.2316
+ __116-[SASampleStore(KPerf) addLoadInfoFromKTrace:lastKTraceEventTimestamp:checkForNewLoadInfosEvenWithExistingLoadInfo:]_block_invoke.222
+ __123-[SASamplePrinter addHeaderForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:toStack:task:taskSampleCount:]_block_invoke.2423
+ __123-[SASamplePrinter addHeaderForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:toStack:task:taskSampleCount:]_block_invoke.2426
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.162
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.165
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.170
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.173
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.179
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.183
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.186
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.197
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.202
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.207
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.212
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke.216
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke_2.180
+ __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke_2.187
+ __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2823
+ __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2845
+ __138-[SASampleStore _addKCDataStackshot:timestamp:sampleIndex:shouldSkipSampleOut:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:]_block_invoke.338
+ __138-[SASampleStore _addKCDataStackshot:timestamp:sampleIndex:shouldSkipSampleOut:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:]_block_invoke.342
+ __138-[SASampleStore _addKCDataStackshot:timestamp:sampleIndex:shouldSkipSampleOut:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:]_block_invoke_2.343
+ __1579-[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numFaults:numPageins:numPagesGrabbedTotal:numPagesGrabbedIOPLUPL:vmFaultTypeCounts:pageGrabTypeCounts:pageGrabVMTagCounts:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:energyNJ:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]_block_invoke.2077
+ __1579-[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numFaults:numPageins:numPagesGrabbedTotal:numPagesGrabbedIOPLUPL:vmFaultTypeCounts:pageGrabTypeCounts:pageGrabVMTagCounts:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:energyNJ:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]_block_invoke.2117
+ __1579-[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numFaults:numPageins:numPagesGrabbedTotal:numPagesGrabbedIOPLUPL:vmFaultTypeCounts:pageGrabTypeCounts:pageGrabVMTagCounts:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:energyNJ:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]_block_invoke_2.2125
+ __1579-[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numFaults:numPageins:numPagesGrabbedTotal:numPagesGrabbedIOPLUPL:vmFaultTypeCounts:pageGrabTypeCounts:pageGrabVMTagCounts:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:energyNJ:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]_block_invoke_3.2126
+ __23+[SABinary clearCaches]_block_invoke.110
+ __245-[SASamplePrinter addStackForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:task:toRootObjects:nameChanges:dispatchQueueChanges:swiftTaskChanges:threadChanges:priorityChanges:microstackshotSummary:onlyHeaviestStack:includeState:]_block_invoke.2783
+ __245-[SASamplePrinter addStackForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:task:toRootObjects:nameChanges:dispatchQueueChanges:swiftTaskChanges:threadChanges:priorityChanges:microstackshotSummary:onlyHeaviestStack:includeState:]_block_invoke.2792
+ __28-[SASampleStore postprocess]_block_invoke.227
+ __28-[SASampleStore postprocess]_block_invoke.238
+ __28-[SASampleStore postprocess]_block_invoke_2.231
+ __28-[SASampleStore postprocess]_block_invoke_2.242
+ __28-[SASampleStore postprocess]_block_invoke_3.245
+ __28-[SASampleStore symbolicate]_block_invoke.631
+ __28-[SASampleStore symbolicate]_block_invoke.637
+ __28-[SASampleStore symbolicate]_block_invoke.641
+ __28-[SASampleStore symbolicate]_block_invoke.646
+ __28-[SASampleStore symbolicate]_block_invoke.655
+ __28-[SASampleStore symbolicate]_block_invoke.664
+ __28-[SASampleStore symbolicate]_block_invoke_2.647
+ __28-[SASampleStore symbolicate]_block_invoke_2.656
+ __28-[SASampleStore symbolicate]_block_invoke_2.665
+ __29-[SASamplePrinter preprocess]_block_invoke.1661
+ __29-[SASamplePrinter preprocess]_block_invoke.1665
+ __29-[SASamplePrinter preprocess]_block_invoke.1668
+ __29-[SASamplePrinter preprocess]_block_invoke.1671
+ __29-[SASamplePrinter preprocess]_block_invoke_2.1672
+ __29-[SASampleStore gatherTrials]_block_invoke.715
+ __29-[SASampleStore gatherTrials]_block_invoke_2.716
+ __292-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:vmrls:exclaveInfo:]_block_invoke.391
+ __292-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:vmrls:exclaveInfo:]_block_invoke.401
+ __292-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:vmrls:exclaveInfo:]_block_invoke.405
+ __30-[SASamplePrinter printHeader]_block_invoke.1011
+ __30-[SASamplePrinter printHeader]_block_invoke.1064
+ __30-[SASamplePrinter printHeader]_block_invoke.1078
+ __30-[SASamplePrinter printHeader]_block_invoke.1087
+ __30-[SASamplePrinter printHeader]_block_invoke.1345
+ __30-[SASamplePrinter printHeader]_block_invoke.1359
+ __30-[SASamplePrinter printHeader]_block_invoke.1543
+ __30-[SASamplePrinter printHeader]_block_invoke.1572
+ __30-[SASamplePrinter printHeader]_block_invoke.1579
+ __30-[SASamplePrinter printHeader]_block_invoke.1594
+ __30-[SASamplePrinter printHeader]_block_invoke_2.1080
+ __30-[SASamplePrinter printHeader]_block_invoke_2.1089
+ __30-[SASamplePrinter printHeader]_block_invoke_2.1352
+ __30-[SASamplePrinter printHeader]_block_invoke_2.1488
+ __30-[SASamplePrinter printHeader]_block_invoke_2.1544
+ __30-[SASamplePrinter printHeader]_block_invoke_3.1489
+ __32-[SASegment addTailspinSymbols:]_block_invoke.30
+ __32-[SAThread insertState:atIndex:]_block_invoke.56
+ __33-[SABinary addInfoFromDyldImage:]_block_invoke.158
+ __34-[SASegment addInfoFromCSSegment:]_block_invoke.41
+ __34-[SASegment addInfoFromCSSegment:]_block_invoke.48
+ __37-[SASamplePrinter checkForBadOptions]_block_invoke.509
+ __37-[SASamplePrinter sortHeavyCallTree:]_block_invoke.3177
+ __37-[SASamplePrinter sortHeavyCallTree:]_block_invoke.3182
+ __40-[SASampleStore gatherRootInstalledInfo]_block_invoke.790
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke.1686
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke.1689
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke.1695
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke.1724
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke_2.1690
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke_2.1696
+ __41-[SASamplePrinter printTasksIndividually]_block_invoke_3.1691
+ __44-[SASamplePrinter printTasksWithAggregation]_block_invoke.1734
+ __44-[SASamplePrinter printTasksWithAggregation]_block_invoke.1740
+ __46-[SASegment grabInstructionsFromOtherSegment:]_block_invoke.26
+ __461-[SASamplePrinter stateChangeStringForThreadState:serialDispatchQueue:swiftTaskStates:thread:threadStateIndexes:taskState:task:iteratorIndex:missingStateIsInAnotherStack:numSamplesOmittedSincePreviousDisplayedSample:sampleTimestamp:previousSampleTimestamp:previousDisplayedTimestamp:previousTaskState:previousThread:previousThreadState:dispatchQueueChanges:swiftTaskChanges:priorityChanges:nameChanges:threadChanges:isTimeJump:ioEventsSincePreviousThreadState:]_block_invoke.2763
+ __461-[SASamplePrinter stateChangeStringForThreadState:serialDispatchQueue:swiftTaskStates:thread:threadStateIndexes:taskState:task:iteratorIndex:missingStateIsInAnotherStack:numSamplesOmittedSincePreviousDisplayedSample:sampleTimestamp:previousSampleTimestamp:previousDisplayedTimestamp:previousTaskState:previousThread:previousThreadState:dispatchQueueChanges:swiftTaskChanges:priorityChanges:nameChanges:threadChanges:isTimeJump:ioEventsSincePreviousThreadState:]_block_invoke.2767
+ __48-[SASamplePrinter copyDescriptionForTimeRanges:]_block_invoke.2957
+ __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2367
+ __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2371
+ __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2373
+ __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2376
+ __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.560
+ __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.563
+ __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.571
+ __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.584
+ __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.592
+ __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.597
+ __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.615
+ __50-[SASamplePrinter sortedLoadInfosForBinaryImages:]_block_invoke.2229
+ __51-[SASamplePrinter printTaskHeaderForMultipleTasks:]_block_invoke.1745
+ __51-[SASamplePrinter printTaskHeaderForMultipleTasks:]_block_invoke_2.1746
+ __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke.2276
+ __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke.2281
+ __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke_2.2285
+ __53-[SASampleStore(KPerf) forwardFillFromLastStackshot:]_block_invoke.409
+ __56-[SASamplePrinter stacksForThread:task:taskSampleCount:]_block_invoke.2404
+ __56-[SASampleStore(SASampleStoreNSCoding) encodeWithCoder:]_block_invoke.1620
+ __58-[SASamplePrinter printLaunchdThrottledProcessesToStream:]_block_invoke.580
+ __58-[SATask(Serialization) addSelfToSerializationDictionary:]_block_invoke.542
+ __58-[SATask(Serialization) addSelfToSerializationDictionary:]_block_invoke.546
+ __61-[SASamplePrinter stacksForSwiftAsyncInTask:taskSampleCount:]_block_invoke.2886
+ __61-[SASamplePrinter stacksForSwiftAsyncInTask:taskSampleCount:]_block_invoke_2.2887
+ __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke.2135
+ __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke.2142
+ __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke_2.2136
+ __65-[SASamplePrinter displayStringForOnBehalfOfForTasks:includePid:]_block_invoke.3130
+ __67-[SASampleStore _addMicrostackshotFromData:statistics:filterBlock:]_block_invoke.532
+ __67-[SASampleStore _addMicrostackshotFromData:statistics:filterBlock:]_block_invoke.536
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.256
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.259
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.264
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.272
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.300
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.313
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.321
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.334
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.351
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.359
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.370
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.373
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.379
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.338
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.352
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.362
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_3.353
+ __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_3.365
+ __98-[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:dsymOnly:]_block_invoke.170
+ __98-[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:dsymOnly:]_block_invoke.172
+ __99-[SASampleStore parseKCDataExclavesContainer:exclaveInfo:primaryDataIsKPerf:ktraceDataUnavailable:]_block_invoke.427
+ __CopyDsymURLForUUID_block_invoke.143
+ __OBJC_$_CLASS_METHODS_SAVMRangeLock(Serialization)
+ __OBJC_$_INSTANCE_METHODS_SACountedState
+ __OBJC_$_INSTANCE_METHODS_SAVMRangeLock(Serialization)
+ __OBJC_$_INSTANCE_VARIABLES_SACountedState
+ __OBJC_$_INSTANCE_VARIABLES_SAVMRangeLock
+ __OBJC_$_PROP_LIST_SACountedState
+ __OBJC_CLASS_PROTOCOLS_$_SACountedState
+ __OBJC_CLASS_PROTOCOLS_$_SAVMRangeLock(Serialization)
+ __OBJC_CLASS_RO_$_SACountedState
+ __OBJC_CLASS_RO_$_SAVMRangeLock
+ __OBJC_METACLASS_RO_$_SACountedState
+ __OBJC_METACLASS_RO_$_SAVMRangeLock
+ __ReadAheadTaskLevelInfo_block_invoke.2264
+ __ReadAheadTaskLevelInfo_block_invoke.2269
+ __ReadAheadTaskLevelInfo_block_invoke.2272
+ __SAKCDataReadAheadJetsamCoalitionInfo_block_invoke.2257
+ __SASerializableFillSerializedIndicesWithCollectionOfSerializableInstances
+ __SASerializableIndexForPointerFromSerializationDictionary
+ __SASpawnDsymForUUID_block_invoke.113
+ __SASpawnDsymForUUID_block_invoke.119
+ ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke
+ ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke_2
+ ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke_3
+ ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke_4
+ ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke_5
+ ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke_6
+ ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke_7
+ ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:kperfState:ktraceDataUnavailable:]_block_invoke_8
+ ___1579-[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numFaults:numPageins:numPagesGrabbedTotal:numPagesGrabbedIOPLUPL:vmFaultTypeCounts:pageGrabTypeCounts:pageGrabVMTagCounts:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:energyNJ:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]_block_invoke
+ ___1579-[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numFaults:numPageins:numPagesGrabbedTotal:numPagesGrabbedIOPLUPL:vmFaultTypeCounts:pageGrabTypeCounts:pageGrabVMTagCounts:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:energyNJ:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]_block_invoke_2
+ ___1579-[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numFaults:numPageins:numPagesGrabbedTotal:numPagesGrabbedIOPLUPL:vmFaultTypeCounts:pageGrabTypeCounts:pageGrabVMTagCounts:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:energyNJ:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]_block_invoke_3
+ ___28-[SASampleStore symbolicate]_block_invoke_5
+ ___29-[SASamplePrinter preprocess]_block_invoke_2
+ ___292-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:vmrls:exclaveInfo:]_block_invoke
+ ___292-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:vmrls:exclaveInfo:]_block_invoke_2
+ ___30-[SASamplePrinter printHeader]_block_invoke_4
+ ___30-[SASamplePrinter printHeader]_block_invoke_5
+ ___356-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]_block_invoke
+ ___356-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]_block_invoke_2
+ ___356-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]_block_invoke_3
+ ___356-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]_block_invoke_4
+ ___356-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]_block_invoke_5
+ ___356-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]_block_invoke_6
+ ___356-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]_block_invoke_7
+ ___356-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]_block_invoke_8
+ ___356-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:vmrls:exclaveInfo:]_block_invoke_9
+ ___51-[SASamplePrinter printTaskHeaderForMultipleTasks:]_block_invoke_3
+ ___67-[SASampleStore _addMicrostackshotFromData:statistics:filterBlock:]_block_invoke_2
+ ___67-[SASampleStore _addMicrostackshotFromData:statistics:filterBlock:]_block_invoke_3
+ ___67-[SASampleStore _addMicrostackshotFromData:statistics:filterBlock:]_block_invoke_4
+ ___98-[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:dsymOnly:]_block_invoke
+ ___98-[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:dsymOnly:]_block_invoke_2
+ ___SAKCDataReadAheadVMRL_block_invoke
+ ___block_descriptor_101_ea8_32s40r48r_e23_v16?0^{dyld_image_s=}8l
+ ___block_descriptor_105_ea8_32s40s48s56s64r72r80r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___block_descriptor_129_ea8_32s40s48s56s64s72s80r88r96r104r112r120r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_149_ea8_32s40s48s56s64s72s80s_e51_v20?0I8r^{thread_delta_snapshot_v2=QQQQIIssCCCC}12l
+ ___block_descriptor_184_ea8_32s40r48r56r64r72r80r88r96r104r112r120r128r136r144r152r160r168r176r_e28_v32?0"SATaskState"8Q16^B24l
+ ___block_descriptor_198_ea8_32s40s48s56s64s72r80r88r96r104r112r120r128r136r144r152r_e15_v28?08I16^B20l
+ ___block_descriptor_280_ea8_32s40s48s56s64s72s80s88s96s104r112r120r128r136r144r152r160r168r176r184r192r200r_e74_v80?0Q8Q16Q24"SATaskState"32"SAThread"40Q48"SAThreadState"56B64B68^B72l
+ ___block_descriptor_312_ea8_32s40s48s56s64s72s80s88s96r104r112r120r128r136r144r152r160r168r176r184r192r200r208r216r224r232r240r248r256r264r272r_e39_v32?0"SAThread"8"SAThreadState"16Q24l
+ ___block_descriptor_40_ea8_32bs_e15_v28?08I16^B20l
+ ___block_descriptor_40_ea8_32bs_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_40_ea8_32bs_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_40_ea8_32bs_e24_v32?0"SAFrame"8Q16^B24l
+ ___block_descriptor_40_ea8_32bs_e34_v24?0"SADispatchQueueState"8^B16l
+ ___block_descriptor_40_ea8_32bs_e34_v32?0"NSNumber"8"NSArray"16^B24l
+ ___block_descriptor_40_ea8_32bs_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_40_ea8_32bs_e40_v32?0"NSNumber"8"SAMountStatus"16^B24l
+ ___block_descriptor_40_ea8_32bs_e43_v40?0"SAThread"8"SAThreadState"16Q24^B32l
+ ___block_descriptor_40_ea8_32bs_e59_v48?0{_CSRange=QQ}8^{_CSTypeRef=QQ}24^{_CSTypeRef=QQ}32Q40l
+ ___block_descriptor_40_ea8_32bs_e5_v8?0l
+ ___block_descriptor_40_ea8_32r_e20_B48?0Q8Q16Q24*32Q40l
+ ___block_descriptor_40_ea8_32r_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_40_ea8_32r_e24_v16?0"NSMutableArray"8l
+ ___block_descriptor_40_ea8_32r_e24_v32?0"SAFrame"8Q16^B24l
+ ___block_descriptor_40_ea8_32r_e28_v32?0"SATaskState"8Q16^B24l
+ ___block_descriptor_40_ea8_32r_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_40_ea8_32r_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_40_ea8_32r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_40_ea8_32r_e39_v32?0"NSUUID"8"NSMutableArray"16^B24l
+ ___block_descriptor_40_ea8_32r_e5_v8?0l
+ ___block_descriptor_40_ea8_32s_e13_v20?0I8r^Q12l
+ ___block_descriptor_40_ea8_32s_e21_q16?0"SATaskState"8l
+ ___block_descriptor_40_ea8_32s_e21_v16?0"SATimestamp"8l
+ ___block_descriptor_40_ea8_32s_e23_q16?0"SARecipeState"8l
+ ___block_descriptor_40_ea8_32s_e23_q16?0"SAThreadState"8l
+ ___block_descriptor_40_ea8_32s_e24_v16?0"NSMutableArray"8l
+ ___block_descriptor_40_ea8_32s_e25_v16?0^{__CFDictionary=}8l
+ ___block_descriptor_40_ea8_32s_e26_v16?0"SABinaryLoadInfo"8l
+ ___block_descriptor_40_ea8_32s_e29_q24?0"SAStack"8"SAStack"16l
+ ___block_descriptor_40_ea8_32s_e29_v32?08"NSDictionary"16^B24l
+ ___block_descriptor_40_ea8_32s_e30_v32?0"NSUUID"8"NSURL"16^B24l
+ ___block_descriptor_40_ea8_32s_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_40_ea8_32s_e31_q24?0"NSNumber"8"NSNumber"16l
+ ___block_descriptor_40_ea8_32s_e31_q24?0"NSString"8"NSString"16l
+ ___block_descriptor_40_ea8_32s_e31_v24?0"NSString"8"NSString"16l
+ ___block_descriptor_40_ea8_32s_e34_v24?0"SADispatchQueueState"8^B16l
+ ___block_descriptor_40_ea8_32s_e35_v32?0"NSNumber"8"NSNumber"16^B24l
+ ___block_descriptor_40_ea8_32s_e35_v32?0"NSString"8"NSNumber"16^B24l
+ ___block_descriptor_40_ea8_32s_e35_v32?0"NSString"8"NSString"16^B24l
+ ___block_descriptor_40_ea8_32s_e38_v32?0"NSNumber"8"SASwiftTask"16^B24l
+ ___block_descriptor_40_ea8_32s_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
+ ___block_descriptor_40_ea8_32s_e39_v32?0"NSNumber"8"NSDictionary"16^B24l
+ ___block_descriptor_40_ea8_32s_e40_v24?0"TRIRolloutAllocationStatus"8^B16l
+ ___block_descriptor_40_ea8_32s_e40_v32?0"NSNumber"8"SAMountStatus"16^B24l
+ ___block_descriptor_40_ea8_32s_e42_v32?0"NSNumber"8"SADispatchQueue"16^B24l
+ ___block_descriptor_40_ea8_32s_e43_q24?0"SACallTreeNode"8"SACallTreeNode"16l
+ ___block_descriptor_40_ea8_32s_e43_v24?0"TRIExperimentAllocationStatus"8^B16l
+ ___block_descriptor_40_ea8_32s_e44_v20?0I8r^{jetsam_coalition_snapshot=QQQQ}12l
+ ___block_descriptor_40_ea8_32s_e44_v32?0"NSUUID"8"SAUUIDToSymbolicate"16^B24l
+ ___block_descriptor_40_ea8_32s_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___block_descriptor_40_ea8_32s_e47_v20?0I8r^{exclave_textlayout_segment=[16C]Q}12l
+ ___block_descriptor_40_ea8_32s_e48_v32?0"NSNumber"8"SADependencyGraphNode"16^B24l
+ ___block_descriptor_40_ea8_32s_e55_v20?0I8r^{stackshot_vmrl_blocking_relationship=QQQI}12l
+ ___block_descriptor_40_ea8_32s_e57_v40?0"NSString"8"NSString"16"NSString"24"NSString"32l
+ ___block_descriptor_40_ea8_32s_e5_v8?0l
+ ___block_descriptor_41_ea8_32bs_e28_v32?0"SATaskState"8Q16^B24l
+ ___block_descriptor_41_ea8_32bs_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_41_ea8_32r_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_41_ea8_32r_e35_v32?0"NSString"8"NSString"16^B24l
+ ___block_descriptor_45_ea8_32bs_e24_v32?0"SAFrame"8Q16^B24l
+ ___block_descriptor_48_ea8_32bs40bs_e15_v28?08I16^B20l
+ ___block_descriptor_48_ea8_32bs40r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___block_descriptor_48_ea8_32bs_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___block_descriptor_48_ea8_32r40r_e27_v24?0"SAInstruction"8^B16l
+ ___block_descriptor_48_ea8_32r40r_e29_v24?0"SAMountSnapshot"8^B16l
+ ___block_descriptor_48_ea8_32r40r_e34_v24?0"SADispatchQueueState"8^B16l
+ ___block_descriptor_48_ea8_32r40r_e35_v32?0"NSNumber"8"NSNumber"16^B24l
+ ___block_descriptor_48_ea8_32r40r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_48_ea8_32r40r_e41_v32?0"SACountedState"8"NSNumber"16^B24l
+ ___block_descriptor_48_ea8_32r_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_48_ea8_32r_e5_v8?0l
+ ___block_descriptor_48_ea8_32s40bs_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_48_ea8_32s40bs_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_48_ea8_32s40bs_e41_v32?0"NSNumber"8"NSMutableArray"16^B24l
+ ___block_descriptor_48_ea8_32s40bs_e8_B16?0Q8l
+ ___block_descriptor_48_ea8_32s40r_e15_v32?0r*8Q16Q24l
+ ___block_descriptor_48_ea8_32s40r_e17_v16?0"SAFrame"8l
+ ___block_descriptor_48_ea8_32s40r_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_48_ea8_32s40r_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_48_ea8_32s40r_e23_i48?0r*8r*16r*24Q32Q40l
+ ___block_descriptor_48_ea8_32s40r_e24_v16?0"NSMutableArray"8l
+ ___block_descriptor_48_ea8_32s40r_e25_v32?0"NSString"816^B24l
+ ___block_descriptor_48_ea8_32s40r_e28_v32?0"SATaskState"8Q16^B24l
+ ___block_descriptor_48_ea8_32s40r_e28_v32?0"SATimestamp"8Q16^B24l
+ ___block_descriptor_48_ea8_32s40r_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_48_ea8_32s40r_e34_v16?0"ACAuthenticationResponse"8l
+ ___block_descriptor_48_ea8_32s40r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_48_ea8_32s40r_e43_v40?0"SAThread"8"SAThreadState"16Q24^B32l
+ ___block_descriptor_48_ea8_32s40r_e5_v8?0l
+ ___block_descriptor_48_ea8_32s40r_e8_v12?0i8l
+ ___block_descriptor_48_ea8_32s40s_e16_v16?0"SATask"8l
+ ___block_descriptor_48_ea8_32s40s_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_48_ea8_32s40s_e21_"NSString"20?0i8Q12l
+ ___block_descriptor_48_ea8_32s40s_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_48_ea8_32s40s_e24_v32?0"SAFrame"8Q16^B24l
+ ___block_descriptor_48_ea8_32s40s_e27_q24?0"SATask"8"SATask"16l
+ ___block_descriptor_48_ea8_32s40s_e27_v28?0"SABinary"8i16B20B24l
+ ___block_descriptor_48_ea8_32s40s_e29_q24?0"NSArray"8"NSArray"16l
+ ___block_descriptor_48_ea8_32s40s_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_48_ea8_32s40s_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_48_ea8_32s40s_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_48_ea8_32s40s_e34_v32?0"SABinary"8"NSArray"16^B24l
+ ___block_descriptor_48_ea8_32s40s_e35_v24?0"SASymbol"8"SASourceInfo"16l
+ ___block_descriptor_48_ea8_32s40s_e35_v32?0"NSNumber"8"NSNumber"16^B24l
+ ___block_descriptor_48_ea8_32s40s_e35_v32?0"NSString"8"NSNumber"16^B24l
+ ___block_descriptor_48_ea8_32s40s_e38_v32?0"NSNumber"8"SASwiftTask"16^B24l
+ ___block_descriptor_48_ea8_32s40s_e5_q8?0l
+ ___block_descriptor_48_ea8_32s40s_e5_v8?0l
+ ___block_descriptor_48_ea8_32s40s_e8_q12?0B8l
+ ___block_descriptor_48_ea8_32s40s_e8_q16?0Q8l
+ ___block_descriptor_48_ea8_32s_e15_v16?0"NSSet"8l
+ ___block_descriptor_48_ea8_32s_e18_q16?0"SASymbol"8l
+ ___block_descriptor_48_ea8_32s_e26_i48?0[16C]8r*16r*24Q32Q40l
+ ___block_descriptor_48_ea8_32s_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_48_ea8_32s_e30_v32?0"SARecipeState"8Q16^B24l
+ ___block_descriptor_48_ea8_32s_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_48_ea8_32s_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___block_descriptor_48_ea8_32s_e50_v32?0"SAOnBehalfOfSingle"8"NSMutableData"16^B24l
+ ___block_descriptor_48_ea8_32s_e5_v8?0l
+ ___block_descriptor_49_ea8_32s40bs_e20_v16?0"SAHIDEvent"8l
+ ___block_descriptor_49_ea8_32s40bs_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_49_ea8_32s40bs_e24_v32?0"SAFrame"8Q16^B24l
+ ___block_descriptor_49_ea8_32s40r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_49_ea8_32s40r_e47_v40?0"NSString"8"NSString"16"NSArray"24^B32l
+ ___block_descriptor_49_ea8_32s40s_e15_v32?0r*8Q16Q24l
+ ___block_descriptor_49_ea8_32s_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
+ ___block_descriptor_50_ea8_32s40s_e41_v32?0"NSString"8"NSMutableArray"16^B24l
+ ___block_descriptor_50_ea8_32s_e40_v32?0"NSNumber"8"SAMountStatus"16^B24l
+ ___block_descriptor_52_ea8_32r40r_e5_v8?0l
+ ___block_descriptor_52_ea8_32r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___block_descriptor_52_ea8_32s40r_e23_v16?0^{dyld_image_s=}8l
+ ___block_descriptor_56_ea8_32bs40r_e18_v36?0r*8Q16Q24i32l
+ ___block_descriptor_56_ea8_32bs40r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___block_descriptor_56_ea8_32bs_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_56_ea8_32r40r48r_e57_v40?0"NSString"8"NSString"16"NSString"24"NSString"32l
+ ___block_descriptor_56_ea8_32r40r_e16_v32?0r^v8Q16Q24l
+ ___block_descriptor_56_ea8_32r40r_e5_v8?0l
+ ___block_descriptor_56_ea8_32r40r_e9_v16?0r*8l
+ ___block_descriptor_56_ea8_32r_e15_v32?0816^B24lu40l8u48l8
+ ___block_descriptor_56_ea8_32r_e15_v32?0r*8Q16Q24l
+ ___block_descriptor_56_ea8_32r_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_56_ea8_32s40bs48r_e42_v24?0B8"NSObject<OS_dispatch_data>"12i20l
+ ___block_descriptor_56_ea8_32s40bs_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___block_descriptor_56_ea8_32s40r48r_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_56_ea8_32s40r48r_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_56_ea8_32s40r48r_e30_v32?0"NSUUID"8"NSSet"16^B24l
+ ___block_descriptor_56_ea8_32s40r48r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_56_ea8_32s40r48r_e44_v32?0"NSUUID"8"SAUUIDToSymbolicate"16^B24l
+ ___block_descriptor_56_ea8_32s40r_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_56_ea8_32s40r_e25_v20?0"NSDictionary"8B16l
+ ___block_descriptor_56_ea8_32s40r_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_56_ea8_32s40r_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
+ ___block_descriptor_56_ea8_32s40r_e5_v8?0lu48l8
+ ___block_descriptor_56_ea8_32s40s48bs_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_56_ea8_32s40s48r_e16_v16?0"SATask"8l
+ ___block_descriptor_56_ea8_32s40s48r_e19_v20?0"SATask"8B16l
+ ___block_descriptor_56_ea8_32s40s48r_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_56_ea8_32s40s48r_e23_v16?0^{dyld_image_s=}8l
+ ___block_descriptor_56_ea8_32s40s48r_e27_v24?0"SAInstruction"8^B16l
+ ___block_descriptor_56_ea8_32s40s48r_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_56_ea8_32s40s48r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_56_ea8_32s40s48r_e54_v40?0"NSSet"8"NSSet"16"NSString"24"SATimestamp"32l
+ ___block_descriptor_56_ea8_32s40s48r_e74_v80?0Q8Q16Q24"SATaskState"32"SAThread"40Q48"SAThreadState"56B64B68^B72l
+ ___block_descriptor_56_ea8_32s40s48s_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_56_ea8_32s40s48s_e24_v32?0"SAFrame"8Q16^B24l
+ ___block_descriptor_56_ea8_32s40s48s_e28_v32?0"SATaskState"8Q16^B24l
+ ___block_descriptor_56_ea8_32s40s48s_e30_v24?0"SASwiftTaskState"8^B16l
+ ___block_descriptor_56_ea8_32s40s48s_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_56_ea8_32s40s48s_e35_v32?0"NSNumber"8"NSNumber"16^B24l
+ ___block_descriptor_56_ea8_32s40s48s_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_56_ea8_32s40s48s_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
+ ___block_descriptor_56_ea8_32s40s48s_e5_q8?0l
+ ___block_descriptor_56_ea8_32s40s48s_e8_q12?0B8l
+ ___block_descriptor_56_ea8_32s40s48s_e8_q16?0Q8l
+ ___block_descriptor_56_ea8_32s40s_e19_v20?0"SATask"8B16l
+ ___block_descriptor_56_ea8_32s40s_e21_v16?0"SATimestamp"8l
+ ___block_descriptor_56_ea8_32s_e25_Q32?0{_CSTypeRef=QQ}8Q24l
+ ___block_descriptor_56_ea8_32s_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_57_ea8_32s40s48bs_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_58_ea8_32s_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_60_ea8_32s40s48s_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_64_ea8_32bs40r48r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
+ ___block_descriptor_64_ea8_32r40r48r56r_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_64_ea8_32r40r48r56r_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_64_ea8_32r40r48r56r_e25_i16?0^{__CFDictionary=}8l
+ ___block_descriptor_64_ea8_32r40r48r56r_e26_"NSURLCredential"16?0^B8l
+ ___block_descriptor_64_ea8_32r40r48r56r_e35_v24?0"SASymbol"8"SASourceInfo"16l
+ ___block_descriptor_64_ea8_32r40r_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_64_ea8_32r40r_e23_i48?0r*8r*16r*24Q32Q40l
+ ___block_descriptor_64_ea8_32r40r_e30_v16?0^{dyld_shared_cache_s=}8l
+ ___block_descriptor_64_ea8_32s40bs48r_e29_v24?0"SAMountSnapshot"8^B16l
+ ___block_descriptor_64_ea8_32s40r48r56r_e43_v40?0"SAThread"8"SAThreadState"16Q24^B32l
+ ___block_descriptor_64_ea8_32s40r48r_e5_v8?0l
+ ___block_descriptor_64_ea8_32s40s48r56r_e16_v28?0Q8r^Q16I24l
+ ___block_descriptor_64_ea8_32s40s48r56r_e34_v32?0"NSNumber"8"NSArray"16^B24l
+ ___block_descriptor_64_ea8_32s40s48r56r_e5_v8?0l
+ ___block_descriptor_64_ea8_32s40s48r_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_64_ea8_32s40s48r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_64_ea8_32s40s48s56bs_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_64_ea8_32s40s48s56bs_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_64_ea8_32s40s48s56r_e24_v32?0"SAFrame"8Q16^B24l
+ ___block_descriptor_64_ea8_32s40s48s56s_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_64_ea8_32s40s48s56s_e23_v16?0"SAThreadState"8l
+ ___block_descriptor_64_ea8_32s40s48s56s_e24_v24?0r^{?=QQQQQQII}8Q16l
+ ___block_descriptor_64_ea8_32s40s48s56s_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_64_ea8_32s40s48s56s_e48_v32?0"NSNumber"8"SADependencyGraphNode"16^B24l
+ ___block_descriptor_64_ea8_32s40s48s_e13_v20?0I8r^Q12l
+ ___block_descriptor_64_ea8_32s40s48s_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_64_ea8_32s40s48s_e41_v32?0"NSNumber"8"NSMutableArray"16^B24l
+ ___block_descriptor_64_ea8_32s40s48s_e42_v32?0"NSNumber"8"SADispatchQueue"16^B24l
+ ___block_descriptor_64_ea8_32s_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_65_ea8_32s40s48r56r_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_65_ea8_32s40s48s56bs_e21_v16?0"SATimeRange"8l
+ ___block_descriptor_65_ea8_32s40s48s56s_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_65_ea8_32s40s48s_e21_v16?0"SATimestamp"8l
+ ___block_descriptor_66_ea8_32s40s_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_69_ea8_32r40r48r56r_e8_v12?0i8l
+ ___block_descriptor_72_ea8_32r40r48r56r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_72_ea8_32s40r48r56r64r_e15_v32?0r*8Q16Q24l
+ ___block_descriptor_72_ea8_32s40s48r56r64r_e20_v24?0"SATask"8^B16l
+ ___block_descriptor_72_ea8_32s40s48r_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_72_ea8_32s40s48r_e5_v8?0l
+ ___block_descriptor_72_ea8_32s40s48s56s64r_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_72_ea8_32s40s48s56s64r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_72_ea8_32s40s48s56s_e41_v32?0"NSNumber"8"NSMutableArray"16^B24l
+ ___block_descriptor_72_ea8_32s40s_e25_v32?0"SAThread"8Q16^B24l
+ ___block_descriptor_72_ea8_32s40s_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_72_ea8_32s40s_e40_v32?0"NSNumber"8"SAInstruction"16^B24l
+ ___block_descriptor_73_ea8_32s40s48s56r64r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_80_ea8_32s40r_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_80_ea8_32s40s48s56s64s72r_e31_v24?0"NSString"8"NSString"16l
+ ___block_descriptor_80_ea8_32s40s48s56s64s72s_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_81_ea8_32s40r48r56r64r72r_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_81_ea8_32s40s48s56s64r72r_e30_v32?0"SAThreadState"8Q16^B24l
+ ___block_descriptor_81_ea8_32s40s48s56s64s72s_e35_v32?0"NSNumber"8"SAThread"16^B24l
+ ___block_descriptor_81_ea8_32s40s_e22_v24?0{_CSTypeRef=QQ}8l
+ ___block_descriptor_84_ea8_32s40s48s56r64r72r_e41_v24?0"BKSResultCollection"8"NSError"16l
+ ___block_descriptor_88_ea8_32s40s48s56s64s72s80r_e5_v8?0l
+ ___block_descriptor_88_ea8_32s40s48s56s64s72s_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
+ ___block_descriptor_88_ea8_32s40s48s56s64s_e13_v20?0I8r^Q12l
+ ___block_descriptor_96_ea8_32s40r48r56r64r72r80r_e39_v40?0{_CSTypeRef=QQ}8{_CSTypeRef=QQ}24l
+ ___copy_helper_block_ea8_32b
+ ___copy_helper_block_ea8_32b40b
+ ___copy_helper_block_ea8_32b40r
+ ___copy_helper_block_ea8_32b40r48r
+ ___copy_helper_block_ea8_32r40r
+ ___copy_helper_block_ea8_32r40r48r
+ ___copy_helper_block_ea8_32r40r48r56r
+ ___copy_helper_block_ea8_32s40b
+ ___copy_helper_block_ea8_32s40b48r
+ ___copy_helper_block_ea8_32s40r48r56r
+ ___copy_helper_block_ea8_32s40r48r56r64r
+ ___copy_helper_block_ea8_32s40r48r56r64r72r
+ ___copy_helper_block_ea8_32s40r48r56r64r72r80r
+ ___copy_helper_block_ea8_32s40r48r56r64r72r80r88r96r104r112r120r128r136r144r152r160r168r176r
+ ___copy_helper_block_ea8_32s40s48b
+ ___copy_helper_block_ea8_32s40s48r56r
+ ___copy_helper_block_ea8_32s40s48r56r64r
+ ___copy_helper_block_ea8_32s40s48s56b
+ ___copy_helper_block_ea8_32s40s48s56r64r
+ ___copy_helper_block_ea8_32s40s48s56s64r
+ ___copy_helper_block_ea8_32s40s48s56s64r72r
+ ___copy_helper_block_ea8_32s40s48s56s64r72r80r
+ ___copy_helper_block_ea8_32s40s48s56s64s
+ ___copy_helper_block_ea8_32s40s48s56s64s72r
+ ___copy_helper_block_ea8_32s40s48s56s64s72r80r88r96r104r112r120r128r136r144r152r
+ ___copy_helper_block_ea8_32s40s48s56s64s72s
+ ___copy_helper_block_ea8_32s40s48s56s64s72s80r
+ ___copy_helper_block_ea8_32s40s48s56s64s72s80r88r96r104r112r120r
+ ___copy_helper_block_ea8_32s40s48s56s64s72s80s
+ ___copy_helper_block_ea8_32s40s48s56s64s72s80s88s96r104r112r120r128r136r144r152r160r168r176r184r192r200r208r216r224r232r240r248r256r264r272r
+ ___copy_helper_block_ea8_32s40s48s56s64s72s80s88s96s104r112r120r128r136r144r152r160r168r176r184r192r200r
+ ___destroy_helper_block_ea8_32r40r
+ ___destroy_helper_block_ea8_32r40r48r
+ ___destroy_helper_block_ea8_32r40r48r56r
+ ___destroy_helper_block_ea8_32s40r48r56r
+ ___destroy_helper_block_ea8_32s40r48r56r64r
+ ___destroy_helper_block_ea8_32s40r48r56r64r72r
+ ___destroy_helper_block_ea8_32s40r48r56r64r72r80r
+ ___destroy_helper_block_ea8_32s40r48r56r64r72r80r88r96r104r112r120r128r136r144r152r160r168r176r
+ ___destroy_helper_block_ea8_32s40s48r56r
+ ___destroy_helper_block_ea8_32s40s48r56r64r
+ ___destroy_helper_block_ea8_32s40s48s56r64r
+ ___destroy_helper_block_ea8_32s40s48s56s64r
+ ___destroy_helper_block_ea8_32s40s48s56s64r72r
+ ___destroy_helper_block_ea8_32s40s48s56s64r72r80r
+ ___destroy_helper_block_ea8_32s40s48s56s64s
+ ___destroy_helper_block_ea8_32s40s48s56s64s72r
+ ___destroy_helper_block_ea8_32s40s48s56s64s72r80r88r96r104r112r120r128r136r144r152r
+ ___destroy_helper_block_ea8_32s40s48s56s64s72s
+ ___destroy_helper_block_ea8_32s40s48s56s64s72s80r
+ ___destroy_helper_block_ea8_32s40s48s56s64s72s80r88r96r104r112r120r
+ ___destroy_helper_block_ea8_32s40s48s56s64s72s80s
+ ___destroy_helper_block_ea8_32s40s48s56s64s72s80s88s96r104r112r120r128r136r144r152r160r168r176r184r192r200r208r216r224r232r240r248r256r264r272r
+ ___destroy_helper_block_ea8_32s40s48s56s64s72s80s88s96s104r112r120r128r136r144r152r160r168r176r184r192r200r
+ __block_literal_global.113
+ __block_literal_global.126
+ __block_literal_global.1347
+ __block_literal_global.146
+ __block_literal_global.1546
+ __block_literal_global.158
+ __block_literal_global.170
+ __block_literal_global.174
+ __block_literal_global.1742
+ __block_literal_global.181
+ __block_literal_global.202
+ __block_literal_global.211
+ __block_literal_global.2144
+ __block_literal_global.218
+ __block_literal_global.2232
+ __block_literal_global.224
+ __block_literal_global.2247
+ __block_literal_global.2252
+ __block_literal_global.2283
+ __block_literal_global.2284
+ __block_literal_global.2303
+ __block_literal_global.2320
+ __block_literal_global.2322
+ __block_literal_global.241
+ __block_literal_global.244
+ __block_literal_global.247
+ __block_literal_global.276
+ __block_literal_global.278
+ __block_literal_global.2780
+ __block_literal_global.2795
+ __block_literal_global.2890
+ __block_literal_global.308
+ __block_literal_global.3138
+ __block_literal_global.3179
+ __block_literal_global.347
+ __block_literal_global.361
+ __block_literal_global.363
+ __block_literal_global.364
+ __block_literal_global.381
+ __block_literal_global.386
+ __block_literal_global.393
+ __block_literal_global.530
+ __block_literal_global.538
+ __block_literal_global.587
+ __block_literal_global.598
+ __block_literal_global.600
+ __block_literal_global.660
+ __block_literal_global.667
+ __block_literal_global.675
+ __block_literal_global.677
+ __block_literal_global.686
+ __block_literal_global.707
+ __block_literal_global.747
+ __block_literal_global.759
+ __block_literal_global.785
+ __block_literal_global.858
+ __block_literal_global.96
+ _class_getProperty
+ _inflate
+ _inflateEnd
+ _inflateInit_
+ _kcdata_iter_array_elem_size
+ _memset
+ _objc_msgSend$arrayByAddingObject:
+ _objc_msgSend$blockingInfos
+ _objc_msgSend$dataWithBytesNoCopy:length:
+ _objc_msgSend$disconnectMappingsInterval
+ _objc_msgSend$displayPageGrabIntervalInCallTrees
+ _objc_msgSend$displayPageGrabTypeInCallTrees
+ _objc_msgSend$displayPageGrabVMTagInCallTrees
+ _objc_msgSend$displayVMFaultAddressAsLeafFrame
+ _objc_msgSend$displayVMFaultIntervalInCallTrees
+ _objc_msgSend$displayVMFaultTypeInCallTrees
+ _objc_msgSend$displaysSomethingForPid:tid:displayOptions:
+ _objc_msgSend$eCore
+ _objc_msgSend$energyNJ
+ _objc_msgSend$hasCPUNum
+ _objc_msgSend$initWithBlockingInfos:isPartOfADeadlock:isBlockedByADeadlock:state:microstackshotState:pid:threadId:threadPriority:timeRange:originPid:proximatePid:startSampleIndex:sampleCount:
+ _objc_msgSend$initWithKCDataDeltaThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:blockingInfos:
+ _objc_msgSend$initWithKCDataDeltaThreadV3:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:blockingInfos:threadPolicyVersion:
+ _objc_msgSend$initWithKCDataThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:blockingInfos:
+ _objc_msgSend$initWithKCDataThreadV4:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:blockingInfos:threadPolicyVersion:threadInstructionCycles:
+ _objc_msgSend$initWithThreadState:sampleStore:printOptions:haveAnyOnlyPMIMicrostackshots:pmiCycleIntervalChanges:haveAnyOnlyVMFaultMicrostackshots:vmFaultIntervalChanges:haveAnyOnlyPageGrabMicrostackshots:pageGrabIntervalChanges:
+ _objc_msgSend$isPMICycleRecord
+ _objc_msgSend$isPageGrabRecord
+ _objc_msgSend$isVMFaultRecord
+ _objc_msgSend$mCore
+ _objc_msgSend$numInlineFramesForSerializedBufferLength:
+ _objc_msgSend$numLoadInfosForSerializedBufferLength:
+ _objc_msgSend$numMicrostackshotTypes
+ _objc_msgSend$numSegmentsForSerializedBufferLength:
+ _objc_msgSend$numberWithUnsignedChar:
+ _objc_msgSend$numberWithUnsignedShort:
+ _objc_msgSend$omitStacksWithMCore
+ _objc_msgSend$pCore
+ _objc_msgSend$pageGrabFlags
+ _objc_msgSend$pageGrabIOPLSampleCount
+ _objc_msgSend$pageGrabIntervalPages
+ _objc_msgSend$pageGrabUPLSampleCount
+ _objc_msgSend$pageGrabVMTag
+ _objc_msgSend$pagesGrabbedIOPLUPL
+ _objc_msgSend$pagesGrabbedTotal
+ _objc_msgSend$pmiCycleExtraSampleCount
+ _objc_msgSend$pointerValue
+ _objc_msgSend$repeatPrimaryStateInCallTrees
+ _objc_msgSend$runnable
+ _objc_msgSend$running
+ _objc_msgSend$setCpuNum:
+ _objc_msgSend$setDisplayCPUSpeedInCallTrees:
+ _objc_msgSend$setDisplayPMICycleIntervalInCallTrees:
+ _objc_msgSend$setDisplayPageGrabIntervalInCallTrees:
+ _objc_msgSend$setDisplayPageGrabTypeInCallTrees:
+ _objc_msgSend$setDisplayPageGrabVMTagInCallTrees:
+ _objc_msgSend$setDisplayVMFaultAddressAsLeafFrame:
+ _objc_msgSend$setDisplayVMFaultIntervalInCallTrees:
+ _objc_msgSend$setDisplayVMFaultTypeInCallTrees:
+ _objc_msgSend$setOmitFramesAfterLineCount:
+ _objc_msgSend$setOmitStacksWithMCore:
+ _objc_msgSend$setPageGrabIntervalPages:
+ _objc_msgSend$setProcessNamesToPrint:
+ _objc_msgSend$setRepeatPrimaryStateInCallTrees:
+ _objc_msgSend$setSwiftAsyncPrintLeafyCCallstackOnTopOfSwiftAsyncCallstacksAlways:
+ _objc_msgSend$setVmFaultIntervalPages:
+ _objc_msgSend$showTaskEnergyAsLeafFrame
+ _objc_msgSend$stateWithMicrostackshot:thread:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:pmiCycleInterval:vmFaultAddress:vmFaultIntervalPages:vmFaultType:vmFaultFlags:pageGrabUPLSampleCount:pageGrabIOPLSampleCount:pageGrabIntervalPages:pageGrabVMTag:pageGrabFlags:
+ _objc_msgSend$suspended
+ _objc_msgSend$unsignedCharValue
+ _objc_msgSend$unsignedShortValue
+ _objc_msgSend$vmFaultAddress
+ _objc_msgSend$vmFaultExtraSampleCount
+ _objc_msgSend$vmFaultFlags
+ _objc_msgSend$vmFaultIntervalPages
+ _objc_msgSend$vmFaultType
+ _objc_terminate
+ _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:vmrls:exclaveInfo:.next_fake_unique_pid
+ _saos_printf_memory_demand_interval
+ _saos_printf_seconds_sigfig
- +[SACallTreeState treeCountedStateWithWaitInfo:turnstileInfo:isPartOfADeadlock:isBlockedByADeadlock:state:microstackshotState:pid:threadId:threadPriority:timeRange:originPid:proximatePid:startSampleIndex:sampleCount:]
- +[SATaskState stateWithStackshotTaskV1:machTimebase:hwPageSize:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:]
- +[SAThreadState stateWithKCDataDeltaThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:waitInfo:turnstileInfo:]
- +[SAThreadState stateWithKCDataDeltaThreadV3:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:waitInfo:turnstileInfo:threadPolicyVersion:]
- +[SAThreadState stateWithKCDataThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:waitInfo:turnstileInfo:]
- +[SAThreadState stateWithKCDataThreadV4:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:waitInfo:turnstileInfo:threadPolicyVersion:threadInstructionCycles:]
- +[SAThreadStateMicrostackshot stateWithMicrostackshot:thread:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:pmiCycleInterval:]
- -[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:]
- -[SACSSymbolOwnerWrapper symbolOwner]
- -[SACallTreeState initWithWaitInfo:turnstileInfo:isPartOfADeadlock:isBlockedByADeadlock:state:microstackshotState:pid:threadId:threadPriority:timeRange:originPid:proximatePid:startSampleIndex:sampleCount:]
- -[SASamplePrintOptions callTreeAggregationResolved]
- -[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numPageins:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]
- -[SASamplePrinter checkForBadOptions]
- -[SASamplePrinter printLaunchdThrottledProcessesToStream:]
- -[SASamplePrinter printStack:stream:]
- -[SASampleStore _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]
- -[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:exclaveInfo:]
- -[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]
- -[SASampleStore addKCDataThreadV4:threadV2:deltaThreadV3:deltaThreadV2:timestamp:sampleIndex:stack:threadExclavesInfo:threadName:dispatchQueueLabel:waitInfo:waitInfoPortLabelInfo:turnstileInfo:turnstileInfoPortLabelInfo:instructionCycles:task:kernelTask:taskIsSuspended:]
- -[SAThreadState initWithKCDataDeltaThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:waitInfo:turnstileInfo:]
- -[SAThreadState initWithKCDataDeltaThreadV3:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:waitInfo:turnstileInfo:threadPolicyVersion:]
- -[SAThreadState initWithKCDataThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:waitInfo:turnstileInfo:]
- -[SAThreadState initWithKCDataThreadV4:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:waitInfo:turnstileInfo:threadPolicyVersion:threadInstructionCycles:]
- -[SATurnstileInfo compare:]
- -[SATurnstileInfo displaysSameContentAs:forPid:tid:displayOptions:]
- -[SAWaitInfo compare:]
- -[SAWaitInfo displaysSameContentAs:forPid:tid:displayOptions:]
- .str.136
- .str.137
- .str.138
- .str.139
- .str.65
- .str.66
- .str.67
- .str.68
- .str.69
- .str.70
- .str.71
- .str.72
- GCC_except_table121
- GCC_except_table212
- GCC_except_table218
- GCC_except_table220
- GCC_except_table579
- GCC_except_table582
- GCC_except_table587
- OBJC_IVAR_$_SACSSymbolOwnerWrapper._isDiskLayout
- OBJC_IVAR_$_SACallTreeState._turnstileInfo
- OBJC_IVAR_$_SACallTreeState._waitInfo
- OBJC_IVAR_$_SASampleStore._lastPMIMicrostackshotSampleCount
- OBJC_IVAR_$_SASampleStore._lastPMIMicrostackshotWallTime
- OBJC_IVAR_$_SASampleStore._numPMIMicrostackshotsLost
- OBJC_IVAR_$_SASampleStore._pmiCycleIntervalMax
- OBJC_IVAR_$_SASampleStore._pmiCycleIntervalMin
- OBJC_IVAR_$_SAStack._count
- OBJC_IVAR_$_SAThreadState._turnstileInfo
- OBJC_IVAR_$_SAThreadState._waitInfo
- _SACountedStateCompare
- _SASerializableFillSerializedIndicesWithCollectionOfSerializableInstances
- _SASerializableIndexForPointerFromSerializationDictionary
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1590
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1598
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1601
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1606
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1610
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke.1614
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke_2.1607
- __103-[SASamplePrinter printTaskHeaderForTask:specialDispatchQueueId:specialThreadId:omitSpecial:omitOther:]_block_invoke_2.1611
- __110-[SASamplePrinter printSingleStackForTasks:limitToDispatchQueueIds:limitToThreadIds:intersection:sampleCount:]_block_invoke.2083
- __110-[SASamplePrinter printSingleStackForTasks:limitToDispatchQueueIds:limitToThreadIds:intersection:sampleCount:]_block_invoke.2087
- __116-[SASampleStore(KPerf) addLoadInfoFromKTrace:lastKTraceEventTimestamp:checkForNewLoadInfosEvenWithExistingLoadInfo:]_block_invoke.220
- __123-[SASamplePrinter addHeaderForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:toStack:task:taskSampleCount:]_block_invoke.2189
- __123-[SASamplePrinter addHeaderForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:toStack:task:taskSampleCount:]_block_invoke.2192
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.162
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.165
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.170
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.173
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.179
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.183
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.186
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.195
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.200
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.205
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.210
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke.214
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_2.180
- __123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_2.187
- __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2587
- __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2603
- __134-[SASamplePrinter addStack:toStream:sampleCount:binariesToDisplay:primaryState:primaryMicrostackshotState:onlyHeaviestStack:isKernel:]_block_invoke.2607
- __138-[SASampleStore _addKCDataStackshot:timestamp:sampleIndex:shouldSkipSampleOut:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:]_block_invoke.317
- __138-[SASampleStore _addKCDataStackshot:timestamp:sampleIndex:shouldSkipSampleOut:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:]_block_invoke.321
- __138-[SASampleStore _addKCDataStackshot:timestamp:sampleIndex:shouldSkipSampleOut:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:]_block_invoke_2.322
- __23+[SABinary clearCaches]_block_invoke.112
- __245-[SASamplePrinter addStackForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:task:toRootObjects:nameChanges:dispatchQueueChanges:swiftTaskChanges:threadChanges:priorityChanges:microstackshotSummary:onlyHeaviestStack:includeState:]_block_invoke.2549
- __245-[SASamplePrinter addStackForDispatchQueue:orSwiftTaskStates:orThread:andThreadStateIndexes:task:toRootObjects:nameChanges:dispatchQueueChanges:swiftTaskChanges:threadChanges:priorityChanges:microstackshotSummary:onlyHeaviestStack:includeState:]_block_invoke.2558
- __28-[SASampleStore postprocess]_block_invoke.219
- __28-[SASampleStore postprocess]_block_invoke.222
- __28-[SASampleStore postprocess]_block_invoke_2.223
- __28-[SASampleStore postprocess]_block_invoke_2.234
- __28-[SASampleStore postprocess]_block_invoke_3.237
- __28-[SASampleStore symbolicate]_block_invoke.609
- __28-[SASampleStore symbolicate]_block_invoke.612
- __28-[SASampleStore symbolicate]_block_invoke.615
- __28-[SASampleStore symbolicate]_block_invoke.620
- __28-[SASampleStore symbolicate]_block_invoke.625
- __28-[SASampleStore symbolicate]_block_invoke_2.626
- __28-[SASampleStore symbolicate]_block_invoke_2.635
- __286-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:exclaveInfo:]_block_invoke.370
- __286-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:exclaveInfo:]_block_invoke.380
- __286-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:exclaveInfo:]_block_invoke.384
- __29-[SASamplePrinter preprocess]_block_invoke.1481
- __29-[SASamplePrinter preprocess]_block_invoke.1485
- __29-[SASampleStore gatherTrials]_block_invoke.687
- __29-[SASampleStore gatherTrials]_block_invoke_2.688
- __30-[SASamplePrinter printHeader]_block_invoke.1100
- __30-[SASamplePrinter printHeader]_block_invoke.1178
- __30-[SASamplePrinter printHeader]_block_invoke.1190
- __30-[SASamplePrinter printHeader]_block_invoke.1373
- __30-[SASamplePrinter printHeader]_block_invoke.1402
- __30-[SASamplePrinter printHeader]_block_invoke.1409
- __30-[SASamplePrinter printHeader]_block_invoke.1424
- __30-[SASamplePrinter printHeader]_block_invoke_2.1319
- __30-[SASamplePrinter printHeader]_block_invoke_2.1374
- __32-[SASegment addTailspinSymbols:]_block_invoke.32
- __32-[SAThread insertState:atIndex:]_block_invoke.10
- __33-[SABinary addInfoFromDyldImage:]_block_invoke.160
- __34-[SASegment addInfoFromCSSegment:]_block_invoke.43
- __34-[SASegment addInfoFromCSSegment:]_block_invoke.50
- __37-[SASamplePrinter checkForBadOptions]_block_invoke.386
- __37-[SASamplePrinter sortHeavyCallTree:]_block_invoke.2943
- __37-[SASamplePrinter sortHeavyCallTree:]_block_invoke.2948
- __40-[SASampleStore gatherRootInstalledInfo]_block_invoke.762
- __41-[SASamplePrinter printTasksIndividually]_block_invoke.1497
- __41-[SASamplePrinter printTasksIndividually]_block_invoke.1500
- __41-[SASamplePrinter printTasksIndividually]_block_invoke.1506
- __41-[SASamplePrinter printTasksIndividually]_block_invoke.1535
- __41-[SASamplePrinter printTasksIndividually]_block_invoke_2.1501
- __41-[SASamplePrinter printTasksIndividually]_block_invoke_2.1507
- __41-[SASamplePrinter printTasksIndividually]_block_invoke_3.1502
- __44-[SASamplePrinter printTasksWithAggregation]_block_invoke.1545
- __44-[SASamplePrinter printTasksWithAggregation]_block_invoke.1551
- __46-[SASegment grabInstructionsFromOtherSegment:]_block_invoke.28
- __461-[SASamplePrinter stateChangeStringForThreadState:serialDispatchQueue:swiftTaskStates:thread:threadStateIndexes:taskState:task:iteratorIndex:missingStateIsInAnotherStack:numSamplesOmittedSincePreviousDisplayedSample:sampleTimestamp:previousSampleTimestamp:previousDisplayedTimestamp:previousTaskState:previousThread:previousThreadState:dispatchQueueChanges:swiftTaskChanges:priorityChanges:nameChanges:threadChanges:isTimeJump:ioEventsSincePreviousThreadState:]_block_invoke.2529
- __461-[SASamplePrinter stateChangeStringForThreadState:serialDispatchQueue:swiftTaskStates:thread:threadStateIndexes:taskState:task:iteratorIndex:missingStateIsInAnotherStack:numSamplesOmittedSincePreviousDisplayedSample:sampleTimestamp:previousSampleTimestamp:previousDisplayedTimestamp:previousTaskState:previousThread:previousThreadState:dispatchQueueChanges:swiftTaskChanges:priorityChanges:nameChanges:threadChanges:isTimeJump:ioEventsSincePreviousThreadState:]_block_invoke.2533
- __48-[SASamplePrinter copyDescriptionForTimeRanges:]_block_invoke.2716
- __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2135
- __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2139
- __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2141
- __49-[SASamplePrinter stacksForTask:taskSampleCount:]_block_invoke.2144
- __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.538
- __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.541
- __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.549
- __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.562
- __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.570
- __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.575
- __49-[SASampleStore symbolicateViaBulkSymbolication:]_block_invoke.593
- __50-[SASamplePrinter sortedLoadInfosForBinaryImages:]_block_invoke.1999
- __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke.2046
- __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke.2050
- __52-[SASamplePrinter printSystemStatsStyleBinaryImages]_block_invoke_2.2054
- __53-[SASampleStore(KPerf) forwardFillFromLastStackshot:]_block_invoke.407
- __56-[SASamplePrinter stacksForThread:task:taskSampleCount:]_block_invoke.2172
- __56-[SASampleStore(SASampleStoreNSCoding) encodeWithCoder:]_block_invoke.1586
- __58-[SASamplePrinter printLaunchdThrottledProcessesToStream:]_block_invoke.463
- __58-[SATask(Serialization) addSelfToSerializationDictionary:]_block_invoke.530
- __58-[SATask(Serialization) addSelfToSerializationDictionary:]_block_invoke.534
- __61-[SASamplePrinter stacksForSwiftAsyncInTask:taskSampleCount:]_block_invoke.2645
- __61-[SASamplePrinter stacksForSwiftAsyncInTask:taskSampleCount:]_block_invoke_2.2646
- __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke.2104
- __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke.2111
- __61-[SASampleStore(SASampleStoreNSCoding) initWithPAStyleCoder:]_block_invoke_2.2105
- __65-[SASamplePrinter displayStringForOnBehalfOfForTasks:includePid:]_block_invoke.2894
- __67-[SASampleStore _addMicrostackshotFromData:statistics:filterBlock:]_block_invoke.514
- __89-[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:]_block_invoke.172
- __89-[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:]_block_invoke.174
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.254
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.257
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.262
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.270
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.298
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.311
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.319
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.332
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.349
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.357
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.368
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.371
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke.377
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.336
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.350
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_2.360
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_3.351
- __94-[SASampleStore(KPerf) _parseKTraceFile:stackshotsOnly:afterMachAbsTime:warningsOut:errorOut:]_block_invoke_3.363
- __99-[SASampleStore parseKCDataExclavesContainer:exclaveInfo:primaryDataIsKPerf:ktraceDataUnavailable:]_block_invoke.406
- __CopyDsymURLForUUID_block_invoke.134
- __ReadAheadTaskLevelInfo_block_invoke.2230
- __ReadAheadTaskLevelInfo_block_invoke.2235
- __ReadAheadTaskLevelInfo_block_invoke.2238
- __SAKCDataReadAheadJetsamCoalitionInfo_block_invoke.2223
- __SASpawnDsymForUUID_block_invoke.104
- __SASpawnDsymForUUID_block_invoke.110
- ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke
- ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_2
- ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_3
- ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_4
- ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_5
- ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_6
- ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_7
- ___123-[SASampleStore(KPerf) _addKPerfDataFromKTraceSession:afterMachAbsTime:beforeMachAbsTime:petTimerID:ktraceDataUnavailable:]_block_invoke_8
- ___1459-[SASamplePrinter addTaskHeaderToStream:displayName:pid:mainBinary:mainBinaryPath:sharedCaches:uid:bundleIdentifier:bundleVersion:bundleShortVersion:bundleBuildVersion:bundleProjectName:bundleSourceVersion:bundleProductBuildVersion:adamID:installerVersionID:developerType:appType:isBeta:cohortID:vendorID:distributorID:codesigningID:teamID:resourceCoalitionSampleCounts:onBehalfOfProcesses:architectureString:kernelVersion:parentName:responsibleName:taskExecedFromName:taskExecedToName:forkTimestamp:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:numSamples:totalNumSamples:numSamplesSuspended:numSamplesTerminated:startingTaskSize:endingTaskSize:maxTaskSize:startSampleIndexOfMaxTaskSize:endSampleIndexOfMaxTaskSize:numPageins:cpuTimeNs:cpuInstructions:cpuCycles:nonThreadCpuTimeNs:nonThreadCpuInstructions:nonThreadCpuCycles:usesSuddenTermination:allowsIdleExit:memoryLimitStr:jetsamPriorityStr:isTranslocated:hardenedHeap:mteCheckedAllocationsEnabled:mteUserDataAllocationsTagged:mteSoftModeEnabled:mteInheritanceTurnedOn:isRunningBoardManaged:isUnresponsive:timeOfLastResponse:numThreads:numIdleWorkQueueThreads:numOtherHiddenThreads:hieSwallowedException:numSamplesWQExceededConstrainedThreadLimit:numSamplesWQExceededTotalThreadLimit:numSamplesWQExceededCooperativeThreadLimit:numSamplesWQExceededActiveConstrainedThreadLimit:numSamplesTALEngaged:isRunawayMitigated:threadsDeadlocked:threadsBlockedByADeadlock:ioSize:numIOs:isReportHeader:]_block_invoke
- ___286-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:exclaveInfo:]_block_invoke
- ___286-[SASampleStore _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:exclaveInfo:]_block_invoke_2
- ___350-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]_block_invoke
- ___350-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]_block_invoke_2
- ___350-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]_block_invoke_3
- ___350-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]_block_invoke_4
- ___350-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]_block_invoke_5
- ___350-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]_block_invoke_6
- ___350-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]_block_invoke_7
- ___350-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]_block_invoke_8
- ___350-[SASampleStore _parseKCDataThreadContainer:timestampOfSample:sampleIndex:task:kernelTask:frameIterator:mainThreadID:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:threadIDsInThisTaskThisSample:dispatchQueueIDsInThisTaskThisSample:taskIsSuspended:waitInfos:numWaitInfos:turnstileInfos:numTurnstileInfos:port_label_info_array:exclaveInfo:]_block_invoke_9
- ___54-[SACallTreeState writeJSONDictionaryEntriesToStream:]_block_invoke_2
- ___89-[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:]_block_invoke
- ___89-[SABinary symbolOwnerWrapperWithOptions:pid:checkExclave:additionalCSSymbolicatorFlags:]_block_invoke_2
- ___block_descriptor_101_e8_32s40r48r_e23_v16?0^{dyld_image_s=}8l
- ___block_descriptor_129_e8_32s40s48s56s64s72s80r88r96r104r112r120r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_141_e8_32s40s48s56s64s72s_e51_v20?0I8r^{thread_delta_snapshot_v2=QQQQIIssCCCC}12l
- ___block_descriptor_184_e8_32s40r48r56r64r72r80r88r96r104r112r120r128r136r144r152r160r168r176r_e28_v32?0"SATaskState"8Q16^B24l
- ___block_descriptor_198_e8_32s40s48s56s64r72r80r88r96r104r112r120r128r136r144r_e15_v28?08I16^B20l
- ___block_descriptor_277_e8_32s40s48s56s64s72s80s88s96s104r112r120r128r136r144r152r160r168r176r184r192r200r_e71_v72?0Q8Q16"SATaskState"24"SAThread"32Q40"SAThreadState"48B56B60^B64l
- ___block_descriptor_311_e8_32s40s48s56s64s72s80s88s96r104r112r120r128r136r144r152r160r168r176r184r192r200r208r216r224r232r240r248r256r264r272r_e39_v32?0"SAThread"8"SAThreadState"16Q24l
- ___block_descriptor_32_e43_q24?0"SACallTreeNode"8"SACallTreeNode"16l
- ___block_descriptor_40_e8_32bs_e15_v28?08I16^B20l
- ___block_descriptor_40_e8_32bs_e20_v24?0"SATask"8^B16l
- ___block_descriptor_40_e8_32bs_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_40_e8_32bs_e24_v32?0"SAFrame"8Q16^B24l
- ___block_descriptor_40_e8_32bs_e34_v24?0"SADispatchQueueState"8^B16l
- ___block_descriptor_40_e8_32bs_e34_v32?0"NSNumber"8"NSArray"16^B24l
- ___block_descriptor_40_e8_32bs_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_40_e8_32bs_e40_v32?0"NSNumber"8"SAMountStatus"16^B24l
- ___block_descriptor_40_e8_32bs_e59_v48?0{_CSRange=QQ}8^{_CSTypeRef=QQ}24^{_CSTypeRef=QQ}32Q40l
- ___block_descriptor_40_e8_32bs_e5_v8?0l
- ___block_descriptor_40_e8_32r_e20_B48?0Q8Q16Q24*32Q40l
- ___block_descriptor_40_e8_32r_e20_v24?0"SATask"8^B16l
- ___block_descriptor_40_e8_32r_e24_v16?0"NSMutableArray"8l
- ___block_descriptor_40_e8_32r_e24_v32?0"SAFrame"8Q16^B24l
- ___block_descriptor_40_e8_32r_e28_v32?0"SATaskState"8Q16^B24l
- ___block_descriptor_40_e8_32r_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_40_e8_32r_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_40_e8_32r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_40_e8_32r_e39_v32?0"NSUUID"8"NSMutableArray"16^B24l
- ___block_descriptor_40_e8_32r_e5_v8?0l
- ___block_descriptor_40_e8_32s_e13_v20?0I8r^Q12l
- ___block_descriptor_40_e8_32s_e20_v24?0"SATask"8^B16l
- ___block_descriptor_40_e8_32s_e21_q16?0"SATaskState"8l
- ___block_descriptor_40_e8_32s_e21_v16?0"SATimestamp"8l
- ___block_descriptor_40_e8_32s_e23_q16?0"SARecipeState"8l
- ___block_descriptor_40_e8_32s_e23_q16?0"SAThreadState"8l
- ___block_descriptor_40_e8_32s_e24_v16?0"NSMutableArray"8l
- ___block_descriptor_40_e8_32s_e25_v16?0^{__CFDictionary=}8l
- ___block_descriptor_40_e8_32s_e26_v16?0"SABinaryLoadInfo"8l
- ___block_descriptor_40_e8_32s_e29_q24?0"SAStack"8"SAStack"16l
- ___block_descriptor_40_e8_32s_e29_v32?08"NSDictionary"16^B24l
- ___block_descriptor_40_e8_32s_e30_v32?0"NSUUID"8"NSURL"16^B24l
- ___block_descriptor_40_e8_32s_e31_q24?0"NSString"8"NSString"16l
- ___block_descriptor_40_e8_32s_e31_v24?0"NSString"8"NSString"16l
- ___block_descriptor_40_e8_32s_e34_v24?0"SADispatchQueueState"8^B16l
- ___block_descriptor_40_e8_32s_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_40_e8_32s_e35_v32?0"NSString"8"NSNumber"16^B24l
- ___block_descriptor_40_e8_32s_e35_v32?0"NSString"8"NSString"16^B24l
- ___block_descriptor_40_e8_32s_e38_v32?0"NSNumber"8"SASwiftTask"16^B24l
- ___block_descriptor_40_e8_32s_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
- ___block_descriptor_40_e8_32s_e39_v32?0"NSNumber"8"NSDictionary"16^B24l
- ___block_descriptor_40_e8_32s_e40_v24?0"TRIRolloutAllocationStatus"8^B16l
- ___block_descriptor_40_e8_32s_e40_v32?0"NSNumber"8"SAMountStatus"16^B24l
- ___block_descriptor_40_e8_32s_e42_v32?0"NSNumber"8"SADispatchQueue"16^B24l
- ___block_descriptor_40_e8_32s_e43_v24?0"TRIExperimentAllocationStatus"8^B16l
- ___block_descriptor_40_e8_32s_e44_v20?0I8r^{jetsam_coalition_snapshot=QQQQ}12l
- ___block_descriptor_40_e8_32s_e44_v32?0"NSUUID"8"SAUUIDToSymbolicate"16^B24l
- ___block_descriptor_40_e8_32s_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
- ___block_descriptor_40_e8_32s_e47_v20?0I8r^{exclave_textlayout_segment=[16C]Q}12l
- ___block_descriptor_40_e8_32s_e48_v32?0"NSNumber"8"SADependencyGraphNode"16^B24l
- ___block_descriptor_40_e8_32s_e57_v40?0"NSString"8"NSString"16"NSString"24"NSString"32l
- ___block_descriptor_40_e8_32s_e5_v8?0l
- ___block_descriptor_41_e8_32bs_e28_v32?0"SATaskState"8Q16^B24l
- ___block_descriptor_41_e8_32bs_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_41_e8_32r_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_41_e8_32r_e35_v32?0"NSString"8"NSString"16^B24l
- ___block_descriptor_45_e8_32bs_e24_v32?0"SAFrame"8Q16^B24l
- ___block_descriptor_48_e8_32bs40bs_e15_v28?08I16^B20l
- ___block_descriptor_48_e8_32bs40r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
- ___block_descriptor_48_e8_32bs_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
- ___block_descriptor_48_e8_32r40r_e27_v24?0"SAInstruction"8^B16l
- ___block_descriptor_48_e8_32r40r_e29_v24?0"SAMountSnapshot"8^B16l
- ___block_descriptor_48_e8_32r40r_e34_v24?0"SADispatchQueueState"8^B16l
- ___block_descriptor_48_e8_32r40r_e35_v32?0"NSNumber"8"NSNumber"16^B24l
- ___block_descriptor_48_e8_32r40r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_48_e8_32r_e20_v24?0"SATask"8^B16l
- ___block_descriptor_48_e8_32r_e5_v8?0l
- ___block_descriptor_48_e8_32s40bs_e20_v24?0"SATask"8^B16l
- ___block_descriptor_48_e8_32s40bs_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_48_e8_32s40bs_e41_v32?0"NSNumber"8"NSMutableArray"16^B24l
- ___block_descriptor_48_e8_32s40bs_e8_B16?0Q8l
- ___block_descriptor_48_e8_32s40r_e15_v32?0r*8Q16Q24l
- ___block_descriptor_48_e8_32s40r_e17_v16?0"SAFrame"8l
- ___block_descriptor_48_e8_32s40r_e20_v24?0"SATask"8^B16l
- ___block_descriptor_48_e8_32s40r_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_48_e8_32s40r_e23_i48?0r*8r*16r*24Q32Q40l
- ___block_descriptor_48_e8_32s40r_e24_v16?0"NSMutableArray"8l
- ___block_descriptor_48_e8_32s40r_e25_v32?0"NSString"816^B24l
- ___block_descriptor_48_e8_32s40r_e28_v32?0"SATaskState"8Q16^B24l
- ___block_descriptor_48_e8_32s40r_e28_v32?0"SATimestamp"8Q16^B24l
- ___block_descriptor_48_e8_32s40r_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_48_e8_32s40r_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_48_e8_32s40r_e34_v16?0"ACAuthenticationResponse"8l
- ___block_descriptor_48_e8_32s40r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_48_e8_32s40r_e43_v40?0"SAThread"8"SAThreadState"16Q24^B32l
- ___block_descriptor_48_e8_32s40r_e5_v8?0l
- ___block_descriptor_48_e8_32s40r_e8_v12?0i8l
- ___block_descriptor_48_e8_32s40s_e16_v16?0"SATask"8l
- ___block_descriptor_48_e8_32s40s_e20_v24?0"SATask"8^B16l
- ___block_descriptor_48_e8_32s40s_e21_"NSString"20?0i8Q12l
- ___block_descriptor_48_e8_32s40s_e24_v32?0"SAFrame"8Q16^B24l
- ___block_descriptor_48_e8_32s40s_e27_q24?0"SATask"8"SATask"16l
- ___block_descriptor_48_e8_32s40s_e27_v28?0"SABinary"8i16B20B24l
- ___block_descriptor_48_e8_32s40s_e29_q24?0"NSArray"8"NSArray"16l
- ___block_descriptor_48_e8_32s40s_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_48_e8_32s40s_e29_v24?0"NSArray"8"NSError"16l
- ___block_descriptor_48_e8_32s40s_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_48_e8_32s40s_e34_v32?0"SABinary"8"NSArray"16^B24l
- ___block_descriptor_48_e8_32s40s_e35_v24?0"SASymbol"8"SASourceInfo"16l
- ___block_descriptor_48_e8_32s40s_e35_v32?0"NSNumber"8"NSNumber"16^B24l
- ___block_descriptor_48_e8_32s40s_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_48_e8_32s40s_e35_v32?0"NSString"8"NSNumber"16^B24l
- ___block_descriptor_48_e8_32s40s_e38_v32?0"NSNumber"8"SASwiftTask"16^B24l
- ___block_descriptor_48_e8_32s40s_e5_q8?0l
- ___block_descriptor_48_e8_32s40s_e5_v8?0l
- ___block_descriptor_48_e8_32s40s_e8_q12?0B8l
- ___block_descriptor_48_e8_32s40s_e8_q16?0Q8l
- ___block_descriptor_48_e8_32s_e15_v16?0"NSSet"8l
- ___block_descriptor_48_e8_32s_e18_q16?0"SASymbol"8l
- ___block_descriptor_48_e8_32s_e26_i48?0[16C]8r*16r*24Q32Q40l
- ___block_descriptor_48_e8_32s_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_48_e8_32s_e30_v32?0"SARecipeState"8Q16^B24l
- ___block_descriptor_48_e8_32s_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_48_e8_32s_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
- ___block_descriptor_48_e8_32s_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
- ___block_descriptor_48_e8_32s_e50_v32?0"SAOnBehalfOfSingle"8"NSMutableData"16^B24l
- ___block_descriptor_48_e8_32s_e5_v8?0l
- ___block_descriptor_49_e8_32s40bs_e20_v16?0"SAHIDEvent"8l
- ___block_descriptor_49_e8_32s40bs_e20_v24?0"SATask"8^B16l
- ___block_descriptor_49_e8_32s40bs_e24_v32?0"SAFrame"8Q16^B24l
- ___block_descriptor_49_e8_32s40bs_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_49_e8_32s40r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_49_e8_32s40r_e47_v40?0"NSString"8"NSString"16"NSArray"24^B32l
- ___block_descriptor_49_e8_32s40s_e15_v32?0r*8Q16Q24l
- ___block_descriptor_50_e8_32s40s_e41_v32?0"NSString"8"NSMutableArray"16^B24l
- ___block_descriptor_50_e8_32s_e40_v32?0"NSNumber"8"SAMountStatus"16^B24l
- ___block_descriptor_52_e8_32r40r_e5_v8?0l
- ___block_descriptor_52_e8_32r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
- ___block_descriptor_52_e8_32s40r_e23_v16?0^{dyld_image_s=}8l
- ___block_descriptor_56_e8_32bs40r_e18_v36?0r*8Q16Q24i32l
- ___block_descriptor_56_e8_32bs40r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
- ___block_descriptor_56_e8_32bs_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_56_e8_32r40r48r_e57_v40?0"NSString"8"NSString"16"NSString"24"NSString"32l
- ___block_descriptor_56_e8_32r40r_e16_v32?0r^v8Q16Q24l
- ___block_descriptor_56_e8_32r40r_e5_v8?0l
- ___block_descriptor_56_e8_32r40r_e9_v16?0r*8l
- ___block_descriptor_56_e8_32r_e15_v32?0816^B24lu40l8u48l8
- ___block_descriptor_56_e8_32r_e15_v32?0r*8Q16Q24l
- ___block_descriptor_56_e8_32r_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_56_e8_32s40bs48r_e42_v24?0B8"NSObject<OS_dispatch_data>"12i20l
- ___block_descriptor_56_e8_32s40bs_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
- ___block_descriptor_56_e8_32s40r48r_e20_v24?0"SATask"8^B16l
- ___block_descriptor_56_e8_32s40r48r_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_56_e8_32s40r48r_e30_v32?0"NSUUID"8"NSSet"16^B24l
- ___block_descriptor_56_e8_32s40r48r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_56_e8_32s40r48r_e44_v32?0"NSUUID"8"SAUUIDToSymbolicate"16^B24l
- ___block_descriptor_56_e8_32s40r_e20_v24?0"SATask"8^B16l
- ___block_descriptor_56_e8_32s40r_e25_v20?0"NSDictionary"8B16l
- ___block_descriptor_56_e8_32s40r_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_56_e8_32s40r_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
- ___block_descriptor_56_e8_32s40r_e5_v8?0lu48l8
- ___block_descriptor_56_e8_32s40s48bs_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_56_e8_32s40s48r_e16_v16?0"SATask"8l
- ___block_descriptor_56_e8_32s40s48r_e19_v20?0"SATask"8B16l
- ___block_descriptor_56_e8_32s40s48r_e20_v24?0"SATask"8^B16l
- ___block_descriptor_56_e8_32s40s48r_e23_v16?0^{dyld_image_s=}8l
- ___block_descriptor_56_e8_32s40s48r_e27_v24?0"SAInstruction"8^B16l
- ___block_descriptor_56_e8_32s40s48r_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_56_e8_32s40s48r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_56_e8_32s40s48r_e54_v40?0"NSSet"8"NSSet"16"NSString"24"SATimestamp"32l
- ___block_descriptor_56_e8_32s40s48r_e71_v72?0Q8Q16"SATaskState"24"SAThread"32Q40"SAThreadState"48B56B60^B64l
- ___block_descriptor_56_e8_32s40s48s_e20_v24?0"SATask"8^B16l
- ___block_descriptor_56_e8_32s40s48s_e24_v32?0"SAFrame"8Q16^B24l
- ___block_descriptor_56_e8_32s40s48s_e28_v32?0"SATaskState"8Q16^B24l
- ___block_descriptor_56_e8_32s40s48s_e30_v24?0"SASwiftTaskState"8^B16l
- ___block_descriptor_56_e8_32s40s48s_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_56_e8_32s40s48s_e35_v32?0"NSNumber"8"NSNumber"16^B24l
- ___block_descriptor_56_e8_32s40s48s_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_56_e8_32s40s48s_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
- ___block_descriptor_56_e8_32s40s48s_e5_q8?0l
- ___block_descriptor_56_e8_32s40s48s_e8_q12?0B8l
- ___block_descriptor_56_e8_32s40s48s_e8_q16?0Q8l
- ___block_descriptor_56_e8_32s40s_e19_v20?0"SATask"8B16l
- ___block_descriptor_56_e8_32s40s_e21_v16?0"SATimestamp"8l
- ___block_descriptor_56_e8_32s40s_e5_v8?0l
- ___block_descriptor_56_e8_32s_e25_Q32?0{_CSTypeRef=QQ}8Q24l
- ___block_descriptor_56_e8_32s_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_58_e8_32s_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_60_e8_32s40s48s_e20_v24?0"SATask"8^B16l
- ___block_descriptor_64_e8_32bs40r48r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
- ___block_descriptor_64_e8_32r40r48r56r_e20_v24?0"SATask"8^B16l
- ___block_descriptor_64_e8_32r40r48r56r_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_64_e8_32r40r48r56r_e25_i16?0^{__CFDictionary=}8l
- ___block_descriptor_64_e8_32r40r48r56r_e26_"NSURLCredential"16?0^B8l
- ___block_descriptor_64_e8_32r40r48r56r_e35_v24?0"SASymbol"8"SASourceInfo"16l
- ___block_descriptor_64_e8_32r40r_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_64_e8_32r40r_e23_i48?0r*8r*16r*24Q32Q40l
- ___block_descriptor_64_e8_32r40r_e30_v16?0^{dyld_shared_cache_s=}8l
- ___block_descriptor_64_e8_32s40bs48r_e29_v24?0"SAMountSnapshot"8^B16l
- ___block_descriptor_64_e8_32s40r48r56r_e43_v40?0"SAThread"8"SAThreadState"16Q24^B32l
- ___block_descriptor_64_e8_32s40r48r_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48r56r_e16_v28?0Q8r^Q16I24l
- ___block_descriptor_64_e8_32s40s48r56r_e34_v32?0"NSNumber"8"NSArray"16^B24l
- ___block_descriptor_64_e8_32s40s48r56r_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48r_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_64_e8_32s40s48r_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_64_e8_32s40s48r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_64_e8_32s40s48s56r_e24_v32?0"SAFrame"8Q16^B24l
- ___block_descriptor_64_e8_32s40s48s56s_e20_v24?0"SATask"8^B16l
- ___block_descriptor_64_e8_32s40s48s56s_e24_v24?0r^{?=QQQQQQII}8Q16l
- ___block_descriptor_64_e8_32s40s48s56s_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_64_e8_32s40s48s56s_e48_v32?0"NSNumber"8"SADependencyGraphNode"16^B24l
- ___block_descriptor_64_e8_32s40s48s_e13_v20?0I8r^Q12l
- ___block_descriptor_64_e8_32s40s48s_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_64_e8_32s40s48s_e41_v32?0"NSNumber"8"NSMutableArray"16^B24l
- ___block_descriptor_64_e8_32s40s48s_e42_v32?0"NSNumber"8"SADispatchQueue"16^B24l
- ___block_descriptor_64_e8_32s_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_65_e8_32s40s48r56r_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_65_e8_32s40s48s56bs_e21_v16?0"SATimeRange"8l
- ___block_descriptor_65_e8_32s40s48s56s_e20_v24?0"SATask"8^B16l
- ___block_descriptor_65_e8_32s40s48s_e21_v16?0"SATimestamp"8l
- ___block_descriptor_66_e8_32s40s_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_69_e8_32r40r48r56r_e8_v12?0i8l
- ___block_descriptor_72_e8_32r40r48r56r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_72_e8_32s40r48r56r64r_e15_v32?0r*8Q16Q24l
- ___block_descriptor_72_e8_32s40s48r56r64r_e20_v24?0"SATask"8^B16l
- ___block_descriptor_72_e8_32s40s48r_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_72_e8_32s40s48r_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48s56s64r_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_72_e8_32s40s48s56s64r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_72_e8_32s40s48s56s_e41_v32?0"NSNumber"8"NSMutableArray"16^B24l
- ___block_descriptor_72_e8_32s40s_e25_v32?0"SAThread"8Q16^B24l
- ___block_descriptor_72_e8_32s40s_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_72_e8_32s40s_e40_v32?0"NSNumber"8"SAInstruction"16^B24l
- ___block_descriptor_73_e8_32s40s48s56r64r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_80_e8_32s40r_e29_v16?0"NSMutableDictionary"8l
- ___block_descriptor_80_e8_32s40s48s56s64s72r_e31_v24?0"NSString"8"NSString"16l
- ___block_descriptor_80_e8_32s40s48s56s64s72s_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_81_e8_32s40r48r56r64r72r_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_81_e8_32s40s48s56s64r72r_e30_v32?0"SAThreadState"8Q16^B24l
- ___block_descriptor_81_e8_32s40s48s56s64s72s_e35_v32?0"NSNumber"8"SAThread"16^B24l
- ___block_descriptor_81_e8_32s40s_e22_v24?0{_CSTypeRef=QQ}8l
- ___block_descriptor_84_e8_32s40s48s56r64r72r_e41_v24?0"BKSResultCollection"8"NSError"16l
- ___block_descriptor_88_e8_32s40s48s56s64s72s80r_e5_v8?0l
- ___block_descriptor_88_e8_32s40s48s56s64s72s_e38_v32?0"SASymbol"8"SASourceInfo"16Q24l
- ___block_descriptor_88_e8_32s40s48s56s64s_e13_v20?0I8r^Q12l
- ___block_descriptor_96_e8_32s40r48r56r64r72r80r_e39_v40?0{_CSTypeRef=QQ}8{_CSTypeRef=QQ}24l
- ___block_descriptor_97_ea8_32s40s48s56r64r72r_e45_v16?0^{trace_point=QQQQQQII{timeval=qi}**i}8l
- ___copy_helper_block_e8_32b
- ___copy_helper_block_e8_32b40b
- ___copy_helper_block_e8_32b40r
- ___copy_helper_block_e8_32b40r48r
- ___copy_helper_block_e8_32r
- ___copy_helper_block_e8_32r40r
- ___copy_helper_block_e8_32r40r48r
- ___copy_helper_block_e8_32r40r48r56r
- ___copy_helper_block_e8_32s
- ___copy_helper_block_e8_32s40b
- ___copy_helper_block_e8_32s40b48r
- ___copy_helper_block_e8_32s40r
- ___copy_helper_block_e8_32s40r48r
- ___copy_helper_block_e8_32s40r48r56r
- ___copy_helper_block_e8_32s40r48r56r64r
- ___copy_helper_block_e8_32s40r48r56r64r72r
- ___copy_helper_block_e8_32s40r48r56r64r72r80r
- ___copy_helper_block_e8_32s40r48r56r64r72r80r88r96r104r112r120r128r136r144r152r160r168r176r
- ___copy_helper_block_e8_32s40s
- ___copy_helper_block_e8_32s40s48b
- ___copy_helper_block_e8_32s40s48r
- ___copy_helper_block_e8_32s40s48r56r
- ___copy_helper_block_e8_32s40s48r56r64r
- ___copy_helper_block_e8_32s40s48s
- ___copy_helper_block_e8_32s40s48s56b
- ___copy_helper_block_e8_32s40s48s56r
- ___copy_helper_block_e8_32s40s48s56r64r
- ___copy_helper_block_e8_32s40s48s56r64r72r
- ___copy_helper_block_e8_32s40s48s56s
- ___copy_helper_block_e8_32s40s48s56s64r
- ___copy_helper_block_e8_32s40s48s56s64r72r
- ___copy_helper_block_e8_32s40s48s56s64r72r80r88r96r104r112r120r128r136r144r
- ___copy_helper_block_e8_32s40s48s56s64s
- ___copy_helper_block_e8_32s40s48s56s64s72r
- ___copy_helper_block_e8_32s40s48s56s64s72s
- ___copy_helper_block_e8_32s40s48s56s64s72s80r
- ___copy_helper_block_e8_32s40s48s56s64s72s80r88r96r104r112r120r
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r112r120r128r136r144r152r160r168r176r184r192r200r208r216r224r232r240r248r256r264r272r
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96s104r112r120r128r136r144r152r160r168r176r184r192r200r
- ___destroy_helper_block_e8_32r
- ___destroy_helper_block_e8_32r40r
- ___destroy_helper_block_e8_32r40r48r
- ___destroy_helper_block_e8_32r40r48r56r
- ___destroy_helper_block_e8_32s
- ___destroy_helper_block_e8_32s40r
- ___destroy_helper_block_e8_32s40r48r
- ___destroy_helper_block_e8_32s40r48r56r
- ___destroy_helper_block_e8_32s40r48r56r64r
- ___destroy_helper_block_e8_32s40r48r56r64r72r
- ___destroy_helper_block_e8_32s40r48r56r64r72r80r
- ___destroy_helper_block_e8_32s40r48r56r64r72r80r88r96r104r112r120r128r136r144r152r160r168r176r
- ___destroy_helper_block_e8_32s40s
- ___destroy_helper_block_e8_32s40s48r
- ___destroy_helper_block_e8_32s40s48r56r
- ___destroy_helper_block_e8_32s40s48r56r64r
- ___destroy_helper_block_e8_32s40s48s
- ___destroy_helper_block_e8_32s40s48s56r
- ___destroy_helper_block_e8_32s40s48s56r64r
- ___destroy_helper_block_e8_32s40s48s56r64r72r
- ___destroy_helper_block_e8_32s40s48s56s
- ___destroy_helper_block_e8_32s40s48s56s64r
- ___destroy_helper_block_e8_32s40s48s56s64r72r
- ___destroy_helper_block_e8_32s40s48s56s64r72r80r88r96r104r112r120r128r136r144r
- ___destroy_helper_block_e8_32s40s48s56s64s
- ___destroy_helper_block_e8_32s40s48s56s64s72r
- ___destroy_helper_block_e8_32s40s48s56s64s72s
- ___destroy_helper_block_e8_32s40s48s56s64s72s80r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80r88r96r104r112r120r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r112r120r128r136r144r152r160r168r176r184r192r200r208r216r224r232r240r248r256r264r272r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104r112r120r128r136r144r152r160r168r176r184r192r200r
- __block_literal_global.108
- __block_literal_global.117
- __block_literal_global.1181
- __block_literal_global.128
- __block_literal_global.1376
- __block_literal_global.143
- __block_literal_global.148
- __block_literal_global.1553
- __block_literal_global.161
- __block_literal_global.176
- __block_literal_global.183
- __block_literal_global.193
- __block_literal_global.2002
- __block_literal_global.203
- __block_literal_global.2053
- __block_literal_global.2057
- __block_literal_global.2113
- __block_literal_global.216
- __block_literal_global.2213
- __block_literal_global.2218
- __block_literal_global.222
- __block_literal_global.2249
- __block_literal_global.226
- __block_literal_global.2269
- __block_literal_global.2286
- __block_literal_global.233
- __block_literal_global.236
- __block_literal_global.239
- __block_literal_global.240
- __block_literal_global.2546
- __block_literal_global.2561
- __block_literal_global.2649
- __block_literal_global.268
- __block_literal_global.270
- __block_literal_global.2902
- __block_literal_global.291
- __block_literal_global.2936
- __block_literal_global.2945
- __block_literal_global.359
- __block_literal_global.362
- __block_literal_global.365
- __block_literal_global.372
- __block_literal_global.379
- __block_literal_global.509
- __block_literal_global.516
- __block_literal_global.565
- __block_literal_global.578
- __block_literal_global.586
- __block_literal_global.637
- __block_literal_global.639
- __block_literal_global.64
- __block_literal_global.647
- __block_literal_global.649
- __block_literal_global.679
- __block_literal_global.719
- __block_literal_global.731
- __block_literal_global.757
- __block_literal_global.854
- __block_literal_global.87
- _class_getClassVariable
- _objc_msgSend$descriptionForPid:tid:options:nameCallback:
- _objc_msgSend$initWithKCDataDeltaThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:waitInfo:turnstileInfo:
- _objc_msgSend$initWithKCDataDeltaThreadV3:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:oldThreadState:waitInfo:turnstileInfo:threadPolicyVersion:
- _objc_msgSend$initWithKCDataThreadV2:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:waitInfo:turnstileInfo:
- _objc_msgSend$initWithKCDataThreadV4:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:name:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:waitInfo:turnstileInfo:threadPolicyVersion:threadInstructionCycles:
- _objc_msgSend$initWithWaitInfo:turnstileInfo:isPartOfADeadlock:isBlockedByADeadlock:state:microstackshotState:pid:threadId:threadPriority:timeRange:originPid:proximatePid:startSampleIndex:sampleCount:
- _objc_msgSend$stateWithMicrostackshot:thread:startTimestamp:endTimestamp:startSampleIndex:endSampleIndex:leafUserFrame:leafOfCRootFramesReplacedBySwiftAsync:leafKernelFrame:machTimebase:pmiCycleInterval:
- _objc_msgSend$waitInfo
- _objc_retainAutoreleaseReturnValue
- _parseKCDataTaskContainer:timestampOfSample:sampleIndex:sharedCaches:frameIterator:primaryDataIsKPerf:addStaticInfoOnly:ktraceDataUnavailable:taskUniquePidsInThisSample:taskPidsInThisSample:importanceDonations:rPidForJetsamCoalitionId:port_label_info_array:exclaveInfo:.next_fake_unique_pid

```
