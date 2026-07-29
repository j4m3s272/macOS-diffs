## PowerLog

> `/System/Library/PrivateFrameworks/PowerLog.framework/Versions/A/PowerLog`

```diff

-2973.80.185.0.0
-  __TEXT.__text: 0x1edf8
-  __TEXT.__auth_stubs: 0x6c0
-  __TEXT.__objc_methlist: 0x155c
+3031.100.241.0.0
+  __TEXT.__text: 0x1dee4
+  __TEXT.__auth_stubs: 0x6b0
+  __TEXT.__objc_methlist: 0x1274
   __TEXT.__const: 0x1d0
-  __TEXT.__gcc_except_tab: 0x8d0
-  __TEXT.__cstring: 0x2035
-  __TEXT.__oslogstring: 0x38b0
-  __TEXT.__unwind_info: 0x710
-  __TEXT.__objc_classname: 0x20b
-  __TEXT.__objc_methname: 0x41c9
-  __TEXT.__objc_methtype: 0x65a
+  __TEXT.__gcc_except_tab: 0x8b8
+  __TEXT.__cstring: 0x1fda
+  __TEXT.__oslogstring: 0x387b
+  __TEXT.__unwind_info: 0x778
+  __TEXT.__objc_classname: 0x1df
+  __TEXT.__objc_methname: 0x39f9
+  __TEXT.__objc_methtype: 0x530
   __TEXT.__objc_stubs: 0x2ec0
   __DATA_CONST.__got: 0x170
   __DATA_CONST.__const: 0x1b8
-  __DATA_CONST.__objc_classlist: 0xa8
+  __DATA_CONST.__objc_classlist: 0x98
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf60
+  __DATA_CONST.__objc_selrefs: 0xde0
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x58
+  __DATA_CONST.__objc_superrefs: 0x48
   __DATA_CONST.__objc_arraydata: 0x178
-  __AUTH_CONST.__auth_got: 0x370
+  __AUTH_CONST.__auth_got: 0x368
   __AUTH_CONST.__const: 0x870
   __AUTH_CONST.__cfstring: 0x2500
-  __AUTH_CONST.__objc_const: 0x2230
-  __AUTH_CONST.__objc_intobj: 0x3a8
+  __AUTH_CONST.__objc_const: 0x1f70
+  __AUTH_CONST.__objc_intobj: 0x3c0
   __AUTH_CONST.__objc_arrayobj: 0x120
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_dictobj: 0xa0
-  __AUTH.__objc_data: 0x2d0
-  __DATA.__objc_ivar: 0x1c0
+  __AUTH.__objc_data: 0x230
+  __DATA.__objc_ivar: 0x1a0
   __DATA.__data: 0x60
   __DATA.__bss: 0x88
   __DATA_DIRTY.__objc_data: 0x3c0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 8B23076C-BB1E-380F-818D-DBE95406317C
-  Functions: 831
-  Symbols:   1769
+  UUID: 36E48134-17FF-3841-B765-79589A4CFCBA
+  Functions: 778
+  Symbols:   1701
   CStrings:  0
 
Symbols:
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ __22-[PLClientLogger init]_block_invoke.130
+ __22-[PLClientLogger init]_block_invoke.134
+ __64-[PLClientLogger xpcConnectionWithClientID:withKey:withPayload:]_block_invoke.181
+ __64-[PLClientLogger xpcConnectionWithClientID:withKey:withPayload:]_block_invoke.181.cold.1
+ __64-[PLClientLogger xpcConnectionWithClientID:withKey:withPayload:]_block_invoke.181.cold.2
+ __78-[PLClientLogger xpcSendMessageWithRateLimitingforClient:withKey:withPayload:]_block_invoke.221
+ __78-[PLClientLogger xpcSendMessageWithRateLimitingforClient:withKey:withPayload:]_block_invoke.222
+ __block_literal_global.122
+ __block_literal_global.132
+ __block_literal_global.136
+ __block_literal_global.161
+ __block_literal_global.170
- -[SafeguardsClient .cxx_destruct]
- -[SafeguardsClient connection]
- -[SafeguardsClient featureEnabled]
- -[SafeguardsClient init]
- -[SafeguardsClient interrupted]
- -[SafeguardsClient logger]
- -[SafeguardsClient reportExcessiveCPUUseBy:pid:path:timestamp:observed_cpu_nsecs:observation_nsecs:cpu_nsecs_allowed:limit_window_nsecs:flags:]
- -[SafeguardsClient setConnection:]
- -[SafeguardsClient setFeatureEnabled:]
- -[SafeguardsClient setInterrupted:]
- -[SafeguardsClient setLogger:]
- -[SafeguardsManagingClient .cxx_destruct]
- -[SafeguardsManagingClient clearMitigationRecordsWithError:]
- -[SafeguardsManagingClient clearTargetProcessWithError:]
- -[SafeguardsManagingClient connection]
- -[SafeguardsManagingClient featureEnabled]
- -[SafeguardsManagingClient forceCPUViolationForProcess:error:]
- -[SafeguardsManagingClient forceDetectionWithStartTime:endTime:error:]
- -[SafeguardsManagingClient forceDetectorViolationForProcess:error:]
- -[SafeguardsManagingClient forceMidnightRoutine:]
- -[SafeguardsManagingClient forceMitigation:forProcess:withPercentage:withSeconds:withPenaltyBoxDuration:error:]
- -[SafeguardsManagingClient getActiveScenarios:]
- -[SafeguardsManagingClient getCpuPercentageTriggerForWindowEndDate:windowStartDate:crossedThreshold:score:error:]
- -[SafeguardsManagingClient getDefaults:]
- -[SafeguardsManagingClient getInfoForProcess:error:]
- -[SafeguardsManagingClient getMaxRelaunchPollingInterval:]
- -[SafeguardsManagingClient getMitigationPolicy:]
- -[SafeguardsManagingClient getMonitoredList:]
- -[SafeguardsManagingClient getPenaltyList:]
- -[SafeguardsManagingClient getPollingInterval:]
- -[SafeguardsManagingClient getProcessesAffectedByScenarioMapWithError:]
- -[SafeguardsManagingClient getRelaunchPollingInterval:]
- -[SafeguardsManagingClient getRestrictionsForProcess:forScenario:withError:]
- -[SafeguardsManagingClient getScenarioRefreshInterval:]
- -[SafeguardsManagingClient getScenarios:]
- -[SafeguardsManagingClient getTargetProcess:]
- -[SafeguardsManagingClient getTargetProcessMitigationRecords:]
- -[SafeguardsManagingClient getTriggerInterval:]
- -[SafeguardsManagingClient init]
- -[SafeguardsManagingClient interrupted]
- -[SafeguardsManagingClient logger]
- -[SafeguardsManagingClient reportScheduledIntensiveWorkByProcesses:]
- -[SafeguardsManagingClient resetRuleParameters:error:]
- -[SafeguardsManagingClient sendCoalitionEntries:error:]
- -[SafeguardsManagingClient setConnection:]
- -[SafeguardsManagingClient setContextForIdentifier:withState:error:]
- -[SafeguardsManagingClient setDefaultsWithMaxFatalCount:withMaxNonFatal:withEnableMitigations:withEnablePenaltyBox:withPercentage:withSeconds:withPenaltyBoxDuration:withMitigationsPluggedIn:withMitigateXPCServices:error:]
- -[SafeguardsManagingClient setFeatureEnabled:]
- -[SafeguardsManagingClient setInfoForProcess:withFatalCount:withNonFatalCount:withExitCount:withPenaltyCount:withPolicyMask:error:]
- -[SafeguardsManagingClient setInterrupted:]
- -[SafeguardsManagingClient setLogger:]
- -[SafeguardsManagingClient setMaxRelaunchPollingInterval:error:]
- -[SafeguardsManagingClient setPollingInterval:error:]
- -[SafeguardsManagingClient setRelaunchPollingInterval:error:]
- -[SafeguardsManagingClient setRestrictionsByProcessPerScenario:error:]
- -[SafeguardsManagingClient setRuleParameters:withWindowSize:withStepSize:withMaxLookback:withDaemonOnly:error:]
- -[SafeguardsManagingClient setScenarioRefreshInterval:error:]
- -[SafeguardsManagingClient setTargetProcessMitigationRecords:withError:]
- -[SafeguardsManagingClient setTargetProcessTo:withPercentage:withSeconds:withPenaltyBoxDuration:error:]
- -[SafeguardsManagingClient setTriggerInterval:error:]
- OBJC_IVAR_$_SafeguardsClient._connection
- OBJC_IVAR_$_SafeguardsClient._featureEnabled
- OBJC_IVAR_$_SafeguardsClient._interrupted
- OBJC_IVAR_$_SafeguardsClient._logger
- OBJC_IVAR_$_SafeguardsManagingClient._connection
- OBJC_IVAR_$_SafeguardsManagingClient._featureEnabled
- OBJC_IVAR_$_SafeguardsManagingClient._interrupted
- OBJC_IVAR_$_SafeguardsManagingClient._logger
- _OBJC_CLASS_$_SafeguardsClient
- _OBJC_CLASS_$_SafeguardsManagingClient
- _OBJC_METACLASS_$_SafeguardsClient
- _OBJC_METACLASS_$_SafeguardsManagingClient
- __22-[PLClientLogger init]_block_invoke.128
- __22-[PLClientLogger init]_block_invoke.132
- __64-[PLClientLogger xpcConnectionWithClientID:withKey:withPayload:]_block_invoke.179
- __64-[PLClientLogger xpcConnectionWithClientID:withKey:withPayload:]_block_invoke.179.cold.1
- __64-[PLClientLogger xpcConnectionWithClientID:withKey:withPayload:]_block_invoke.179.cold.2
- __78-[PLClientLogger xpcSendMessageWithRateLimitingforClient:withKey:withPayload:]_block_invoke.219
- __78-[PLClientLogger xpcSendMessageWithRateLimitingforClient:withKey:withPayload:]_block_invoke.220
- __OBJC_$_INSTANCE_METHODS_SafeguardsClient
- __OBJC_$_INSTANCE_METHODS_SafeguardsManagingClient
- __OBJC_$_INSTANCE_VARIABLES_SafeguardsClient
- __OBJC_$_INSTANCE_VARIABLES_SafeguardsManagingClient
- __OBJC_$_PROP_LIST_SafeguardsClient
- __OBJC_$_PROP_LIST_SafeguardsManagingClient
- __OBJC_CLASS_RO_$_SafeguardsClient
- __OBJC_CLASS_RO_$_SafeguardsManagingClient
- __OBJC_METACLASS_RO_$_SafeguardsClient
- __OBJC_METACLASS_RO_$_SafeguardsManagingClient
- __block_literal_global.120
- __block_literal_global.130
- __block_literal_global.134
- __block_literal_global.159
- __block_literal_global.168
- _objc_retainAutoreleaseReturnValue

```
