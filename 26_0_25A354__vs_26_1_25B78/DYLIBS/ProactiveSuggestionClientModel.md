## ProactiveSuggestionClientModel

> `/System/Library/PrivateFrameworks/ProactiveSuggestionClientModel.framework/Versions/A/ProactiveSuggestionClientModel`

```diff

-619.1.0.1.0
-  __TEXT.__text: 0x77c1c
-  __TEXT.__auth_stubs: 0x520
-  __TEXT.__objc_methlist: 0x776c
-  __TEXT.__const: 0x1a0
-  __TEXT.__cstring: 0x4908
-  __TEXT.__oslogstring: 0x5895
-  __TEXT.__gcc_except_tab: 0x60c
-  __TEXT.__unwind_info: 0x1b70
-  __TEXT.__objc_classname: 0x1443
-  __TEXT.__objc_methname: 0xfc78
-  __TEXT.__objc_methtype: 0x224a
-  __TEXT.__objc_stubs: 0x8500
-  __DATA_CONST.__got: 0x570
-  __DATA_CONST.__const: 0xa18
-  __DATA_CONST.__objc_classlist: 0x3f0
+619.10.0.0.0
+  __TEXT.__text: 0x75fb0
+  __TEXT.__auth_stubs: 0x510
+  __TEXT.__objc_methlist: 0x76c4
+  __TEXT.__const: 0x190
+  __TEXT.__cstring: 0x491c
+  __TEXT.__oslogstring: 0x54e5
+  __TEXT.__gcc_except_tab: 0x5a8
+  __TEXT.__unwind_info: 0x1b28
+  __TEXT.__objc_classname: 0x140c
+  __TEXT.__objc_methname: 0xfa76
+  __TEXT.__objc_methtype: 0x222c
+  __TEXT.__objc_stubs: 0x81e0
+  __DATA_CONST.__got: 0x548
+  __DATA_CONST.__const: 0x9c0
+  __DATA_CONST.__objc_classlist: 0x3e8
   __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2c00
+  __DATA_CONST.__objc_selrefs: 0x2b98
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__objc_superrefs: 0x398
+  __DATA_CONST.__objc_superrefs: 0x390
   __DATA_CONST.__objc_arraydata: 0x198
-  __AUTH_CONST.__auth_got: 0x2a0
-  __AUTH_CONST.__const: 0x1730
+  __AUTH_CONST.__auth_got: 0x298
+  __AUTH_CONST.__const: 0x16d0
   __AUTH_CONST.__cfstring: 0x4b20
-  __AUTH_CONST.__objc_const: 0x13a50
+  __AUTH_CONST.__objc_const: 0x13950
   __AUTH_CONST.__objc_intobj: 0x528
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH.__objc_data: 0xb90
-  __DATA.__objc_ivar: 0x91c
+  __DATA.__objc_ivar: 0x914
   __DATA.__data: 0xa28
   __DATA.__bss: 0x290
-  __DATA_DIRTY.__objc_data: 0x1bd0
+  __DATA_DIRTY.__objc_data: 0x1b80
   __DATA_DIRTY.__bss: 0x90
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /System/Library/PrivateFrameworks/ProtocolBuffer.framework/Versions/A/ProtocolBuffer
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1B37E8F4-3F0E-38DD-A5F8-7C2BCBC9A24C
-  Functions: 3236
-  Symbols:   7079
+  UUID: 0C6424E3-7248-3386-9F2F-1235CA9781E5
+  Functions: 3213
+  Symbols:   7016
   CStrings:  0
 
Symbols:
+ -[ATXUniversalRealTimeSuggestionRequestCoordinator updateSuggestionsFromDelegate:connection:clientModelId:clientModelsPendingUpdate:dispatchGroup:suggestionRequest:]
+ -[ATXUniversalRealTimeSuggestionRequestCoordinator updateSuggestionsFromDelegate:connection:clientModelId:clientModelsPendingUpdate:dispatchGroup:suggestionRequest:].cold.1
+ __148-[ATXUniversalRealTimeSuggestionRequestCoordinator delegateUpdatedSuggestionsForClientModelId:suggestionRequest:response:clientModelsPendingUpdate:]_block_invoke.36
+ __97-[ATXUniversalRealTimeSuggestionRequestCoordinator remoteAsyncDelegateForClientModel:completion:]_block_invoke.45.cold.1
+ ___165-[ATXUniversalRealTimeSuggestionRequestCoordinator updateSuggestionsFromDelegate:connection:clientModelId:clientModelsPendingUpdate:dispatchGroup:suggestionRequest:]_block_invoke
+ ___block_descriptor_56_e8_32s40s48bs_e8_v12?0B8l
+ ___block_descriptor_72_e8_32s40s48s56s64s_e86_v24?0"<ATXProactiveSuggestionRealTimeProviderDelegateProtocol>"8"NSXPCConnection"16l
+ ___block_descriptor_88_e8_32s40s48s56s64s72s_e38_v16?0"ATXSuggestionRequestResponse"8l
+ ___copy_helper_block_e8_32s40s48s56s64s72s
+ ___destroy_helper_block_e8_32s40s48s56s64s72s
+ _objc_msgSend$updateSuggestionsFromDelegate:connection:clientModelId:clientModelsPendingUpdate:dispatchGroup:suggestionRequest:
- -[ATXProactiveSuggestionFeedbackMetricsLogger .cxx_destruct]
- -[ATXProactiveSuggestionFeedbackMetricsLogger hyperParameters]
- -[ATXProactiveSuggestionFeedbackMetricsLogger initWithHyperParameters:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger initWithPETEventTracker:hyperParameters:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger init]
- -[ATXProactiveSuggestionFeedbackMetricsLogger petEventTracker]
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) handleNewFeedbackResult:previousSessionId:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logClientModelClientCacheAgeMetricForFeedbackResult:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logClientModelEngagementMetricForFeedbackResult:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logClientModelEngagementMetricForFeedbackResult:].cold.1
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logClientModelEngagementMetricForFeedbackResult:].cold.2
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logClientModelEngagementMetricForFeedbackResult:].cold.3
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logClientModelUICacheAgeMetricForFeedbackResult:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logMetricsWithTestResults:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logMetricsWithUIFeedbackQuery:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logSessionEngagementMetricForFeedbackResult:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logSessionEngagementMetricForFeedbackResult:].cold.1
- -[ATXUniversalRealTimeSuggestionRequestCoordinator updateSuggestionsFromDelegate:clientModelId:clientModelsPendingUpdate:dispatchGroup:suggestionRequest:]
- -[ATXUniversalRealTimeSuggestionRequestCoordinator updateSuggestionsFromDelegate:clientModelId:clientModelsPendingUpdate:dispatchGroup:suggestionRequest:].cold.1
- GCC_except_table0
- OBJC_IVAR_$_ATXProactiveSuggestionFeedbackMetricsLogger._hyperParameters
- OBJC_IVAR_$_ATXProactiveSuggestionFeedbackMetricsLogger._petEventTracker
- _ATXBucketUInt32BetweenValuesWithRounding
- _OBJC_CLASS_$_ATXPETEventTracker2Logger
- _OBJC_CLASS_$_ATXProactiveSuggestionFeedbackMetricsLogger
- _OBJC_METACLASS_$_ATXProactiveSuggestionFeedbackMetricsLogger
- __148-[ATXUniversalRealTimeSuggestionRequestCoordinator delegateUpdatedSuggestionsForClientModelId:suggestionRequest:response:clientModelsPendingUpdate:]_block_invoke.38
- __89-[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logMetricsWithUIFeedbackQuery:]_block_invoke.11
- __97-[ATXUniversalRealTimeSuggestionRequestCoordinator remoteAsyncDelegateForClientModel:completion:]_block_invoke_2.48
- __OBJC_$_INSTANCE_METHODS_ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback)
- __OBJC_$_INSTANCE_VARIABLES_ATXProactiveSuggestionFeedbackMetricsLogger
- __OBJC_$_PROP_LIST_ATXProactiveSuggestionFeedbackMetricsLogger
- __OBJC_CLASS_RO_$_ATXProactiveSuggestionFeedbackMetricsLogger
- __OBJC_METACLASS_RO_$_ATXProactiveSuggestionFeedbackMetricsLogger
- ___154-[ATXUniversalRealTimeSuggestionRequestCoordinator updateSuggestionsFromDelegate:clientModelId:clientModelsPendingUpdate:dispatchGroup:suggestionRequest:]_block_invoke
- ___89-[ATXProactiveSuggestionFeedbackMetricsLogger(UIFeedback) logMetricsWithUIFeedbackQuery:]_block_invoke
- ___97-[ATXUniversalRealTimeSuggestionRequestCoordinator remoteAsyncDelegateForClientModel:completion:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e17_v16?0"NSError"8l
- ___block_descriptor_48_e8_32s40r_e48_v16?0"ATXProactiveSuggestionUIFeedbackResult"8l
- ___block_descriptor_64_e8_32s40s48bs56r_e8_v12?0B8l
- ___block_descriptor_72_e8_32s40s48s56s64s_e66_v16?0"<ATXProactiveSuggestionRealTimeProviderDelegateProtocol>"8l
- ___block_descriptor_80_e8_32s40s48s56s64s_e38_v16?0"ATXSuggestionRequestResponse"8l
- ___copy_helper_block_e8_32s40s48b56r
- ___destroy_helper_block_e8_32s40s48s56r
- __block_literal_global.37
- _objc_msgSend$abGroup
- _objc_msgSend$cachedAppPredictionPanelLayouts
- _objc_msgSend$cachedSuggestionWidgetLayouts
- _objc_msgSend$clientModelABGroup
- _objc_msgSend$enumerateUIFeedbackResultsWithBlock:completionBlock:
- _objc_msgSend$handleNewFeedbackResult:previousSessionId:
- _objc_msgSend$hyperParameters
- _objc_msgSend$indexOfObject:
- _objc_msgSend$initWithPETEventTracker:hyperParameters:
- _objc_msgSend$logClientModelClientCacheAgeMetricForFeedbackResult:
- _objc_msgSend$logClientModelEngagementMetricForFeedbackResult:
- _objc_msgSend$logClientModelUICacheAgeMetricForFeedbackResult:
- _objc_msgSend$logSessionEngagementMetricForFeedbackResult:
- _objc_msgSend$numSuggestionsForClientModelInLayout
- _objc_msgSend$outcomeType
- _objc_msgSend$petEventTracker
- _objc_msgSend$positionInClientModelCacheOfEngagedSuggestion
- _objc_msgSend$sessionUUID
- _objc_msgSend$setEngagementType:
- _objc_msgSend$setNumSuggestionsForClientModelInLayout:
- _objc_msgSend$setOutcomeType:
- _objc_msgSend$setPositionInClientModelCacheOfEngagedSuggestion:
- _objc_msgSend$trackDistributionForMessage:value:
- _objc_msgSend$trackScalarForMessage:
- _objc_msgSend$uiCache
- _objc_msgSend$updateSuggestionsFromDelegate:clientModelId:clientModelsPendingUpdate:dispatchGroup:suggestionRequest:

```
