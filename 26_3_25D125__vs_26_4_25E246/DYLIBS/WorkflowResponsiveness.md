## WorkflowResponsiveness

> `/System/Library/PrivateFrameworks/WorkflowResponsiveness.framework/Versions/A/WorkflowResponsiveness`

```diff

-412.0.1.0.0
-  __TEXT.__text: 0x2a464
-  __TEXT.__auth_stubs: 0x590
-  __TEXT.__objc_methlist: 0x798
-  __TEXT.__const: 0xf0
-  __TEXT.__gcc_except_tab: 0xbd4
-  __TEXT.__cstring: 0x2081
-  __TEXT.__oslogstring: 0x4014
-  __TEXT.__unwind_info: 0x558
+419.2.4.0.0
+  __TEXT.__text: 0x28e04
+  __TEXT.__auth_stubs: 0x580
+  __TEXT.__objc_methlist: 0x7b0
+  __TEXT.__const: 0xe8
+  __TEXT.__gcc_except_tab: 0xaac
+  __TEXT.__cstring: 0x2220
+  __TEXT.__oslogstring: 0x4289
+  __TEXT.__unwind_info: 0x518
   __TEXT.__objc_classname: 0x11a
-  __TEXT.__objc_methname: 0x24e8
-  __TEXT.__objc_methtype: 0x26d
-  __TEXT.__objc_stubs: 0x1ca0
+  __TEXT.__objc_methname: 0x25f3
+  __TEXT.__objc_methtype: 0x270
+  __TEXT.__objc_stubs: 0x1cc0
   __DATA_CONST.__got: 0x1b8
-  __DATA_CONST.__const: 0x2c8
+  __DATA_CONST.__const: 0x2e0
   __DATA_CONST.__objc_classlist: 0x58
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x838
+  __DATA_CONST.__objc_selrefs: 0x840
   __DATA_CONST.__objc_superrefs: 0x58
   __DATA_CONST.__objc_arraydata: 0x18
-  __AUTH_CONST.__auth_got: 0x2d8
+  __AUTH_CONST.__auth_got: 0x2d0
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x5e0
-  __AUTH_CONST.__cfstring: 0x1fc0
-  __AUTH_CONST.__objc_const: 0x1620
+  __AUTH_CONST.__cfstring: 0x2080
+  __AUTH_CONST.__objc_const: 0x16a0
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH.__objc_data: 0xa0
-  __DATA.__objc_ivar: 0x144
+  __DATA.__objc_ivar: 0x150
   __DATA.__data: 0xc0
   __DATA.__bss: 0x18
   __DATA_DIRTY.__objc_data: 0x2d0

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libspindump.dylib
   - /usr/lib/libtailspin.dylib
-  UUID: 081E1055-A69E-3856-B05A-D0EA2EDF35D4
-  Functions: 552
-  Symbols:   1250
+  UUID: AAD92DB8-BDE0-3FCB-AA7D-C6A9FEC3D4FB
+  Functions: 565
+  Symbols:   1267
   CStrings:  0
 
Symbols:
+ -[WRSignpost initWithSubsystem:category:name:eventIdentifierFieldName:eventIdentifierIsSignpostId:individuationFieldName:environmentFieldNames:networkBound:customEnvironmentCoreAnalyticsEventName:diagnostics:]
+ -[WRWorkflow endSignpostsUsingIntervalBegin]
+ -[WRWorkflow startSignpostsUsingIntervalEnd]
+ -[WRWorkflowEventTracker individuationIdentifierForSignpostObject:individuationFieldName:].cold.1
+ -[WRWorkflowEventTracker individuationIdentifierForSignpostObject:individuationFieldName:].cold.2
+ -[WRWorkflowEventTracker isEndSignpost:inEndGroupIndex:wrsignpost:usesIntervalStart:]
+ -[WRWorkflowEventTracker isStartSignpost:wrsignpost:usesIntervalEnd:]
+ -[WRWorkflowEventTracker shouldIgnoreStartOrEndSignpost:wrsignpost:]
+ GCC_except_table102
+ GCC_except_table11
+ GCC_except_table123
+ GCC_except_table127
+ GCC_except_table143
+ GCC_except_table16
+ GCC_except_table190
+ GCC_except_table227
+ GCC_except_table53
+ OBJC_IVAR_$_WRWorkflow._endSignpostsUsingIntervalBegin
+ OBJC_IVAR_$_WRWorkflow._startSignpostsUsingIntervalEnd
+ OBJC_IVAR_$_WRWorkflowEventTracker._startOrEndSignpostsWithIntervals
+ _OUTLINED_FUNCTION_108
+ _OUTLINED_FUNCTION_109
+ _OUTLINED_FUNCTION_110
+ _OUTLINED_FUNCTION_111
+ _OUTLINED_FUNCTION_112
+ _OUTLINED_FUNCTION_113
+ _OUTLINED_FUNCTION_114
+ _OUTLINED_FUNCTION_115
+ _OUTLINED_FUNCTION_116
+ _OUTLINED_FUNCTION_117
+ _OUTLINED_FUNCTION_118
+ _OUTLINED_FUNCTION_119
+ _OUTLINED_FUNCTION_120
+ _OUTLINED_FUNCTION_121
+ _OUTLINED_FUNCTION_32
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _WRFieldNameFromFormatPrefix
+ _WRSignpostEventIdentifierIsSignpostIdKey
+ _WRSignpostIntervalBeginIsEventEndKey
+ _WRSignpostIntervalEndIsEventStartKey
+ _WRWorkflowContextualTelemetryKey
+ __42-[WRWorkflowProvider registerNotification]_block_invoke.229
+ __42-[WRWorkflowProvider registerNotification]_block_invoke.229.cold.1
+ __49-[WRWorkflowEventTracker initWithTailspin:error:]_block_invoke.323
+ __52-[WRWorkflowEventTracker handleSignpost:wrsignpost:]_block_invoke.214
+ __88-[WRWorkflow initWithPlist:telemetryEnabled:diagnosticsEnabled:checkForOverrides:error:]_block_invoke.105
+ __88-[WRWorkflow initWithPlist:telemetryEnabled:diagnosticsEnabled:checkForOverrides:error:]_block_invoke.107
+ ___block_descriptor_130_e8_32s40s48s56s64s72s80s88s96r104r112r120r_e48_"NSError"24?0"NSDictionary"8"NSDictionary"16l
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r112r120r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r112r120r
+ __block_literal_global.109
+ __block_literal_global.110
+ __block_literal_global.111
+ __block_literal_global.222
+ __block_literal_global.228
+ __block_literal_global.240
+ __block_literal_global.385
+ __block_literal_global.560
+ __block_literal_global.563
+ _objc_msgSend$endSignpostsUsingIntervalBegin
+ _objc_msgSend$initWithSubsystem:category:name:eventIdentifierFieldName:eventIdentifierIsSignpostId:individuationFieldName:environmentFieldNames:networkBound:customEnvironmentCoreAnalyticsEventName:diagnostics:
+ _objc_msgSend$startSignpostsUsingIntervalEnd
- -[WRSignpost initWithSubsystem:category:name:eventIdentifierFieldName:individuationFieldName:environmentFieldNames:networkBound:customEnvironmentCoreAnalyticsEventName:diagnostics:]
- -[WRWorkflowEventTracker handleSignpost:].cold.10
- -[WRWorkflowEventTracker handleSignpost:].cold.11
- -[WRWorkflowEventTracker handleSignpost:].cold.12
- -[WRWorkflowEventTracker handleSignpost:].cold.9
- -[WRWorkflowEventTracker handleSignpost:wrsignpost:].cold.4
- -[WRWorkflowEventTracker handleSignpost:wrsignpost:].cold.5
- -[WRWorkflowEventTracker handleSignpost:wrsignpost:].cold.6
- -[WRWorkflowEventTracker handleSignpost:wrsignpost:].cold.7
- -[WRWorkflowEventTracker individuationIdentifierForSignpostEvent:individuationFieldName:]
- -[WRWorkflowEventTracker reportCoreAnalyticsEventForSignpost:allCount:allDurationUnionSec:allDurationSumSec:allDurationLongestSec:allDurationUntrackedSec:allDurationNonNetworkBoundSec:allTimeUntilFirstSignpost:allTimeAfterLastSignpost:incompleteCount:completeDurationUnionSec:completeDurationSumSec:completeDurationLongestSec:completeTimeUntilFirstSignpost:environment:].cold.2
- -[WRWorkflowEventTracker valueForFieldName:inSignpostObject:].cold.1
- -[WRWorkflowEventTracker valueForFieldName:inSignpostObject:].cold.2
- GCC_except_table120
- GCC_except_table124
- GCC_except_table140
- GCC_except_table191
- GCC_except_table192
- GCC_except_table194
- GCC_except_table195
- GCC_except_table235
- GCC_except_table236
- GCC_except_table51
- GCC_except_table99
- _OUTLINED_FUNCTION_42
- _OUTLINED_FUNCTION_43
- _OUTLINED_FUNCTION_44
- _OUTLINED_FUNCTION_45
- _PlaceholderNameMatches
- _WRWorkflowContextualTelemetryEnabledKey
- __42-[WRWorkflowProvider registerNotification]_block_invoke.215
- __42-[WRWorkflowProvider registerNotification]_block_invoke.215.cold.1
- __43-[WRWorkflowEventTracker generateTelemetry]_block_invoke.cold.2
- __49-[WRWorkflowEventTracker initWithTailspin:error:]_block_invoke.318
- __52-[WRWorkflowEventTracker handleSignpost:wrsignpost:]_block_invoke.209
- __78-[WRWorkflowEventTracker gatherDiagnosticsWithTailspin:tailspinIncludeOSLogs:]_block_invoke.cold.4
- __78-[WRWorkflowEventTracker gatherDiagnosticsWithTailspin:tailspinIncludeOSLogs:]_block_invoke.cold.5
- __78-[WRWorkflowEventTracker gatherDiagnosticsWithTailspin:tailspinIncludeOSLogs:]_block_invoke.cold.6
- __88-[WRWorkflow initWithPlist:telemetryEnabled:diagnosticsEnabled:checkForOverrides:error:]_block_invoke.101
- __88-[WRWorkflow initWithPlist:telemetryEnabled:diagnosticsEnabled:checkForOverrides:error:]_block_invoke.99
- ___block_descriptor_114_e8_32s40s48s56s64s72s80r88r96r104r_e48_"NSError"24?0"NSDictionary"8"NSDictionary"16l
- ___copy_helper_block_e8_32s40s48s56s64s72s80r88r96r104r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80r88r96r104r
- __block_literal_global.100
- __block_literal_global.102
- __block_literal_global.104
- __block_literal_global.217
- __block_literal_global.223
- __block_literal_global.235
- __block_literal_global.380
- __block_literal_global.548
- __block_literal_global.557
- _objc_msgSend$indexOfObject:
- _objc_msgSend$initWithSubsystem:category:name:eventIdentifierFieldName:individuationFieldName:environmentFieldNames:networkBound:customEnvironmentCoreAnalyticsEventName:diagnostics:
- _objc_retainAutoreleaseReturnValue

```
