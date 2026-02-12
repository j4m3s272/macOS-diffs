## MailSupport

> `/System/Library/PrivateFrameworks/MailSupport.framework/Versions/A/MailSupport`

```diff

-3864.100.1.1.5
-  __TEXT.__text: 0x1a2e0
-  __TEXT.__auth_stubs: 0x940
-  __TEXT.__objc_methlist: 0x17d8
-  __TEXT.__gcc_except_tab: 0x2500
-  __TEXT.__cstring: 0x460e
-  __TEXT.__const: 0x3ac
-  __TEXT.__oslogstring: 0x4a6
+3864.200.81.1.6
+  __TEXT.__text: 0x1aca4
+  __TEXT.__auth_stubs: 0x950
+  __TEXT.__objc_methlist: 0x18b0
+  __TEXT.__gcc_except_tab: 0x263c
+  __TEXT.__cstring: 0x468e
+  __TEXT.__const: 0x420
+  __TEXT.__oslogstring: 0x4d6
   __TEXT.__dlopen_cstrs: 0x52
   __TEXT.__ustring: 0x18
   __TEXT.__swift5_typeref: 0x242
   __TEXT.__constg_swiftt: 0x60
-  __TEXT.__swift5_reflstr: 0xf2
-  __TEXT.__swift5_fieldmd: 0xc8
+  __TEXT.__swift5_reflstr: 0xc8
+  __TEXT.__swift5_fieldmd: 0x98
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_proto: 0x24
   __TEXT.__swift5_types: 0x8
   __TEXT.__swift5_capture: 0x48
-  __TEXT.__unwind_info: 0xcd8
-  __TEXT.__objc_classname: 0x62c
-  __TEXT.__objc_methname: 0x540b
-  __TEXT.__objc_methtype: 0x851
-  __TEXT.__objc_stubs: 0x3740
-  __DATA_CONST.__got: 0x4a0
+  __TEXT.__unwind_info: 0xd18
+  __TEXT.__objc_classname: 0x670
+  __TEXT.__objc_methname: 0x5860
+  __TEXT.__objc_methtype: 0x8c8
+  __TEXT.__objc_stubs: 0x3a80
+  __DATA_CONST.__got: 0x4b8
   __DATA_CONST.__const: 0xf78
-  __DATA_CONST.__objc_classlist: 0x198
+  __DATA_CONST.__objc_classlist: 0x1a8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1400
+  __DATA_CONST.__objc_selrefs: 0x14d8
   __DATA_CONST.__objc_protorefs: 0x28
-  __DATA_CONST.__objc_superrefs: 0x100
+  __DATA_CONST.__objc_superrefs: 0x108
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x4b0
+  __AUTH_CONST.__auth_got: 0x4b8
   __AUTH_CONST.__auth_ptr: 0x108
   __AUTH_CONST.__const: 0x860
-  __AUTH_CONST.__cfstring: 0x4500
-  __AUTH_CONST.__objc_const: 0x3f40
+  __AUTH_CONST.__cfstring: 0x4560
+  __AUTH_CONST.__objc_const: 0x4180
   __AUTH_CONST.__objc_intobj: 0x168
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x180
-  __DATA.__objc_ivar: 0x1a4
-  __DATA.__data: 0x610
+  __AUTH.__objc_data: 0x1d0
+  __DATA.__objc_ivar: 0x1bc
+  __DATA.__data: 0x628
   __DATA.__bss: 0x438
-  __DATA_DIRTY.__objc_data: 0xeb0
-  __DATA_DIRTY.__data: 0x158
+  __DATA_DIRTY.__objc_data: 0xf00
+  __DATA_DIRTY.__data: 0x110
   __DATA_DIRTY.__bss: 0x178
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Intents.framework/Versions/A/Intents
+  - /System/Library/Frameworks/WebKit.framework/Versions/A/WebKit
   - /System/Library/PrivateFrameworks/Email.framework/Versions/A/Email
   - /System/Library/PrivateFrameworks/EmailCore.framework/Versions/A/EmailCore
   - /System/Library/PrivateFrameworks/EmailFoundation.framework/Versions/A/EmailFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 5FF54943-FC69-32FB-A2C6-954BBC85A1B4
-  Functions: 661
-  Symbols:   2485
+  UUID: 4364875E-C7EE-38C5-B25A-0F2B21F5E218
+  Functions: 675
+  Symbols:   2550
   CStrings:  0
 
Symbols:
+ +[MSParsecSearchEmbeddingState embeddingStateWithQueryStatus:hasQueryEmbedding:hasKeywordResults:hasEmbeddingResults:]
+ +[MSParsecSearchSessionMessageResult resultWithIdentifier:date:type:mailRankingSignals:]
+ +[MSWebKitWebViewConfigurationFactory commonWebViewConfiguration]
+ -[MSParsecSearchEmbeddingState description]
+ -[MSParsecSearchEmbeddingState feedbackEmbedding]
+ -[MSParsecSearchEmbeddingState hasEmbeddingResults]
+ -[MSParsecSearchEmbeddingState hasKeywordResults]
+ -[MSParsecSearchEmbeddingState hasQueryEmbedding]
+ -[MSParsecSearchEmbeddingState initWithQueryStatus:hasQueryEmbedding:hasKeywordResults:hasEmbeddingResults:]
+ -[MSParsecSearchEmbeddingState queryStatus]
+ -[MSParsecSearchSession embeddingState]
+ -[MSParsecSearchSession reportLocalSearchCancelled]
+ -[MSParsecSearchSession reportMessageListResultsFetched:topHitResults:instantAnswerResult:isFinished:]
+ -[MSParsecSearchSession reportMessageResultEngaged:engagementAction:]
+ -[MSParsecSearchSession reportMessageResultsVisible:latencyMs:]
+ -[MSParsecSearchSession reportSuggestionsVisible:latencyMs:]
+ -[MSParsecSearchSession setEmbeddingState:]
+ -[MSParsecSearchSessionMessageResult initResultWithIdentifier:date:type:]
+ -[MSParsecSearchSessionMessageResult initResultWithIdentifier:date:type:mailRankingSignals:]
+ -[MSParsecSearchSessionMessageResult mailRankingSignals]
+ -[MSParsecSearchSessionMessageResult type]
+ GCC_except_table28
+ GCC_except_table40
+ GCC_except_table58
+ GCC_except_table59
+ GCC_except_table63
+ OBJC_IVAR_$_MSParsecSearchEmbeddingState._hasEmbeddingResults
+ OBJC_IVAR_$_MSParsecSearchEmbeddingState._hasKeywordResults
+ OBJC_IVAR_$_MSParsecSearchEmbeddingState._hasQueryEmbedding
+ OBJC_IVAR_$_MSParsecSearchEmbeddingState._queryStatus
+ OBJC_IVAR_$_MSParsecSearchSession._embeddingState
+ OBJC_IVAR_$_MSParsecSearchSessionMessageResult._mailRankingSignals
+ OBJC_IVAR_$_MSParsecSearchSessionMessageResult._type
+ _OBJC_CLASS_$_MSParsecSearchEmbeddingState
+ _OBJC_CLASS_$_MSWebKitWebViewConfigurationFactory
+ _OBJC_CLASS_$_SFEmbeddingState
+ _OBJC_CLASS_$_WKWebViewConfiguration
+ _OBJC_METACLASS_$_MSParsecSearchEmbeddingState
+ _OBJC_METACLASS_$_MSWebKitWebViewConfigurationFactory
+ __OBJC_$_CLASS_METHODS_MSParsecSearchEmbeddingState
+ __OBJC_$_CLASS_METHODS_MSWebKitWebViewConfigurationFactory
+ __OBJC_$_INSTANCE_METHODS_MSParsecSearchEmbeddingState
+ __OBJC_$_INSTANCE_VARIABLES_MSParsecSearchEmbeddingState
+ __OBJC_$_PROP_LIST_MSParsecSearchEmbeddingState
+ __OBJC_CLASS_RO_$_MSParsecSearchEmbeddingState
+ __OBJC_CLASS_RO_$_MSWebKitWebViewConfigurationFactory
+ __OBJC_METACLASS_RO_$_MSParsecSearchEmbeddingState
+ __OBJC_METACLASS_RO_$_MSWebKitWebViewConfigurationFactory
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.15
+ __block_literal_global.35
+ __os_feature_enabled_impl
+ _objc_msgSend$_disableMediaPlaybackRelatedFeatures
+ _objc_msgSend$_disableRichJavaScriptFeatures
+ _objc_msgSend$_setAllowedNetworkHosts:
+ _objc_msgSend$_setAllowsJavaScriptMarkup:
+ _objc_msgSend$defaultWebpagePreferences
+ _objc_msgSend$embeddingState
+ _objc_msgSend$embeddingStateWithQueryStatus:hasQueryEmbedding:hasKeywordResults:hasEmbeddingResults:
+ _objc_msgSend$feedbackEmbedding
+ _objc_msgSend$hasEmbeddingResults
+ _objc_msgSend$hasKeywordResults
+ _objc_msgSend$hasQueryEmbedding
+ _objc_msgSend$initResultWithIdentifier:date:type:
+ _objc_msgSend$initResultWithIdentifier:date:type:mailRankingSignals:
+ _objc_msgSend$initWithQueryStatus:hasQueryEmbedding:hasKeywordResults:hasEmbeddingResults:
+ _objc_msgSend$mailRankingSignals
+ _objc_msgSend$preferences
+ _objc_msgSend$queryStatus
+ _objc_msgSend$reportLocalSearchCancelled
+ _objc_msgSend$setAllowsContentJavaScript:
+ _objc_msgSend$setEmbeddingState:
+ _objc_msgSend$setHasEmbeddingResults:
+ _objc_msgSend$setHasKeywordResults:
+ _objc_msgSend$setHasQueryEmbedding:
+ _objc_msgSend$setInputToResultShownMs:
+ _objc_msgSend$setIsSemanticSearchEligible:
+ _objc_msgSend$setQueryStatus:
- -[MSParsecSearchSession reportMessageListResultEngaged:engagementAction:]
- -[MSParsecSearchSession reportMessageListResultsFetched:isFinished:]
- -[MSParsecSearchSession reportMessageListResultsVisible:]
- -[MSParsecSearchSession reportSuggestionsVisible:]
- -[MSParsecSearchSessionTopHit .cxx_destruct]
- -[MSParsecSearchSessionTopHit mailRankingSignals]
- GCC_except_table37
- GCC_except_table47
- GCC_except_table48
- OBJC_IVAR_$_MSParsecSearchSessionTopHit._mailRankingSignals
- __OBJC_$_INSTANCE_VARIABLES_MSParsecSearchSessionTopHit
- __OBJC_$_PROP_LIST_MSParsecSearchSessionTopHit
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.14
- __block_literal_global.32

```
