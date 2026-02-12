## TranslationDaemon

> `/System/Library/PrivateFrameworks/TranslationDaemon.framework/Versions/A/TranslationDaemon`

```diff

-355.3.0.0.0
-  __TEXT.__text: 0x1ad31c
+355.5.2.0.0
+  __TEXT.__text: 0x1af1a0
   __TEXT.__auth_stubs: 0xb60
-  __TEXT.__objc_methlist: 0x19c50
-  __TEXT.__const: 0x470
-  __TEXT.__gcc_except_tab: 0x1b78c
-  __TEXT.__cstring: 0x5d29
-  __TEXT.__oslogstring: 0xc5b9
+  __TEXT.__objc_methlist: 0x19db8
+  __TEXT.__const: 0x4c0
+  __TEXT.__gcc_except_tab: 0x1b7e4
+  __TEXT.__cstring: 0x5e78
+  __TEXT.__oslogstring: 0xc7c4
   __TEXT.__dlopen_cstrs: 0xb2
-  __TEXT.__unwind_info: 0xf598
-  __TEXT.__objc_classname: 0x4748
-  __TEXT.__objc_methname: 0x1b28c
-  __TEXT.__objc_methtype: 0xdfac
-  __TEXT.__objc_stubs: 0x12a60
+  __TEXT.__unwind_info: 0xf5f8
+  __TEXT.__objc_classname: 0x477b
+  __TEXT.__objc_methname: 0x1b6a6
+  __TEXT.__objc_methtype: 0xdfe8
+  __TEXT.__objc_stubs: 0x12d00
   __DATA_CONST.__got: 0xca0
-  __DATA_CONST.__const: 0x1618
-  __DATA_CONST.__objc_classlist: 0x1198
+  __DATA_CONST.__const: 0x1658
+  __DATA_CONST.__objc_classlist: 0x11a8
   __DATA_CONST.__objc_catlist: 0x138
   __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x67d0
-  __DATA_CONST.__objc_superrefs: 0x1108
-  __DATA_CONST.__objc_arraydata: 0x2a0
+  __DATA_CONST.__objc_selrefs: 0x68a0
+  __DATA_CONST.__objc_superrefs: 0x1118
+  __DATA_CONST.__objc_arraydata: 0x3f0
   __AUTH_CONST.__auth_got: 0x5c8
-  __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x39b0
-  __AUTH_CONST.__cfstring: 0x77c0
-  __AUTH_CONST.__objc_const: 0x2c488
+  __AUTH_CONST.__auth_ptr: 0x10
+  __AUTH_CONST.__const: 0x3a40
+  __AUTH_CONST.__cfstring: 0x7a00
+  __AUTH_CONST.__objc_const: 0x2c788
   __AUTH_CONST.__objc_arrayobj: 0xf0
-  __AUTH_CONST.__objc_dictobj: 0xc8
+  __AUTH_CONST.__objc_intobj: 0x348
+  __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_doubleobj: 0x30
-  __AUTH_CONST.__objc_intobj: 0x150
-  __AUTH.__objc_data: 0xa398
-  __DATA.__objc_ivar: 0x117c
+  __AUTH.__objc_data: 0xa438
+  __DATA.__objc_ivar: 0x11a4
   __DATA.__data: 0xa68
-  __DATA.__bss: 0x118
+  __DATA.__bss: 0x150
   __DATA_DIRTY.__objc_data: 0xc58
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x240
+  __DATA_DIRTY.__bss: 0x248
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libmorphun.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: B9067671-F9DD-3B42-BA51-FAB0775565B1
-  Functions: 10128
-  Symbols:   23363
+  UUID: 799BA1B5-FE0F-3DBE-BAD2-7E858DFE75F9
+  Functions: 10182
+  Symbols:   23479
   CStrings:  0
 
Symbols:
+ +[_LTDAssetAnalytics shared]
+ +[_LTDLanguageAssetService _installedLocales]
+ -[_LTDAssetAnalytics .cxx_destruct]
+ -[_LTDAssetAnalytics _init]
+ -[_LTDAssetAnalytics analyticsDataForLocaleIdentifier:completionTime:connectionType:downloadOutcome:downloadTriggerSource:hasClientReportedError:]
+ -[_LTDAssetAnalytics createEventWithNSLocale:connectionType:downloadTriggerSource:]
+ -[_LTDAssetAnalytics createEventWithNSLocale:connectionType:downloadTriggerSource:].cold.1
+ -[_LTDAssetAnalytics getEventWithNSLocale:]
+ -[_LTDAssetAnalytics getEventWithNSLocale:].cold.1
+ -[_LTDAssetAnalytics markEventsAsRetriedForLocales:]
+ -[_LTDAssetAnalytics sendEventToAnalytics:]
+ -[_LTDAssetAnalytics sendEventToAnalytics:].cold.1
+ -[_LTDAssetAnalytics sendEventsToAnalytics:]
+ -[_LTDAssetDownloadAnalyticsEvent .cxx_destruct]
+ -[_LTDAssetDownloadAnalyticsEvent _timeoutEvent]
+ -[_LTDAssetDownloadAnalyticsEvent completionTime]
+ -[_LTDAssetDownloadAnalyticsEvent connectionType]
+ -[_LTDAssetDownloadAnalyticsEvent didRetry]
+ -[_LTDAssetDownloadAnalyticsEvent downloadOutcome]
+ -[_LTDAssetDownloadAnalyticsEvent downloadTriggerSource]
+ -[_LTDAssetDownloadAnalyticsEvent hasClientReportedError]
+ -[_LTDAssetDownloadAnalyticsEvent initWithNSLocale:connectionType:downloadTriggerSource:]
+ -[_LTDAssetDownloadAnalyticsEvent localeIdentifier]
+ -[_LTDAssetDownloadAnalyticsEvent setCompletionTime:]
+ -[_LTDAssetDownloadAnalyticsEvent setConnectionType:]
+ -[_LTDAssetDownloadAnalyticsEvent setDidRetry:]
+ -[_LTDAssetDownloadAnalyticsEvent setDownloadOutcome:]
+ -[_LTDAssetDownloadAnalyticsEvent setDownloadTriggerSource:]
+ -[_LTDAssetDownloadAnalyticsEvent setHasClientReportedError:]
+ -[_LTDAssetDownloadAnalyticsEvent startTimer]
+ -[_LTDAssetDownloadAnalyticsEvent stopTimerWithOutcome:hasClientReportedError:localeIdentifier:]
+ OBJC_IVAR_$__LTDAssetAnalytics._localeAnalyticsMap
+ OBJC_IVAR_$__LTDAssetAnalytics._lock
+ OBJC_IVAR_$__LTDAssetDownloadAnalyticsEvent._completionTime
+ OBJC_IVAR_$__LTDAssetDownloadAnalyticsEvent._connectionType
+ OBJC_IVAR_$__LTDAssetDownloadAnalyticsEvent._didRetry
+ OBJC_IVAR_$__LTDAssetDownloadAnalyticsEvent._downloadOutcome
+ OBJC_IVAR_$__LTDAssetDownloadAnalyticsEvent._downloadTriggerSource
+ OBJC_IVAR_$__LTDAssetDownloadAnalyticsEvent._hasClientReportedError
+ OBJC_IVAR_$__LTDAssetDownloadAnalyticsEvent._localeIdentifier
+ OBJC_IVAR_$__LTDAssetDownloadAnalyticsEvent._startTime
+ _LTDAssetAnalyticStringForDownloadOutcome.cold.1
+ _LTDAssetAnalyticStringForDownloadOutcome.downloadOutcomeStringMap
+ _LTDAssetAnalyticStringForDownloadOutcome.onceToken
+ _LTDAssetAnalyticsLocaleFromLocaleIdentifier.cold.1
+ _LTDAssetAnalyticsLocaleFromLocaleIdentifier.localeIdentifierMap
+ _LTDAssetAnalyticsLocaleFromLocaleIdentifier.onceToken
+ _LTOSLogAnalytics.cold.1
+ _LTOSLogAnalytics.log
+ _LTOSLogAnalytics.onceToken
+ _OBJC_CLASS_$__LTDAssetAnalytics
+ _OBJC_CLASS_$__LTDAssetDownloadAnalyticsEvent
+ _OBJC_METACLASS_$__LTDAssetAnalytics
+ _OBJC_METACLASS_$__LTDAssetDownloadAnalyticsEvent
+ __109-[_LTOfflineTranslationEngine _translateString:isFinal:withContext:toLocale:withSpans:stabilizer:completion:]_block_invoke.33
+ __39+[_LTDUAFAssetService _allAssetLocales]_block_invoke.370
+ __42+[_LTDAssetService purgeAsset:completion:]_block_invoke.345
+ __43-[_LTDAssetAnalytics sendEventToAnalytics:]_block_invoke.15
+ __46+[_LTDAssetService configAssetWithCompletion:]_block_invoke.364
+ __46+[_LTDAssetService configAssetWithCompletion:]_block_invoke.364.cold.1
+ __48+[_LTDAssetService _symlinkPairNamesForLocales:]_block_invoke.339
+ __52-[_LTDAssetAnalytics markEventsAsRetriedForLocales:]_block_invoke.6
+ __52-[_LTDAssetAnalytics markEventsAsRetriedForLocales:]_block_invoke.cold.1
+ __54+[_LTDASRAssetService _subscribe:progress:completion:]_block_invoke.431
+ __54+[_LTDASRAssetService _subscribe:progress:completion:]_block_invoke.431.cold.1
+ __59+[_LTDAssetService assetsForLocales:includeTTS:completion:]_block_invoke.395
+ __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.71
+ __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.72
+ __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.73
+ __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.59
+ __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.59.cold.1
+ __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.59.cold.2
+ __61+[_LTDLanguageAssetService syncInstalledLocalesOnAssetUpdate]_block_invoke.56
+ __61+[_LTDLanguageAssetService syncInstalledLocalesOnAssetUpdate]_block_invoke.56.cold.1
+ __62+[_LTDAssetService downloadAsset:options:progress:completion:]_block_invoke.309
+ __62+[_LTDAssetService downloadAsset:options:progress:completion:]_block_invoke.309.cold.1
+ __62+[_LTDAssetService downloadAsset:options:progress:completion:]_block_invoke.311
+ __64+[_LTDLanguageAssetService _syncInstalledLocalesWithCompletion:]_block_invoke.44
+ __64+[_LTDLanguageAssetService _syncInstalledLocalesWithCompletion:]_block_invoke.47
+ __64+[_LTDMAAssetService downloadAsset:options:progress:completion:]_block_invoke.353
+ __64+[_LTDMAAssetService downloadAsset:options:progress:completion:]_block_invoke_2.354
+ __65-[_LTOfflineTranslationEngine _waitForLIDWithContext:completion:]_block_invoke.81
+ __66+[_LTDASRAssetService _downloadAsset:options:progress:completion:]_block_invoke.444
+ __66+[_LTDASRAssetService _downloadAsset:options:progress:completion:]_block_invoke.444.cold.1
+ __66+[_LTDLanguageAssetService _syncInstalledLocalesWithRetry:gateID:]_block_invoke.52
+ __66+[_LTDLanguageAssetService _syncInstalledLocalesWithRetry:gateID:]_block_invoke.52.cold.1
+ __66+[_LTDUAFAssetService _downloadAsset:options:progress:completion:]_block_invoke.392
+ __66+[_LTDUAFAssetService _downloadAsset:options:progress:completion:]_block_invoke.392.cold.1
+ __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.415
+ __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.415.cold.1
+ __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.416
+ __70-[_LTOnlineTranslationEngine sendBatchTranslationRequestWithDelegate:]_block_invoke.220
+ __73-[_LTOfflineTranslationEngine _translate:withContext:isFinal:completion:]_block_invoke.89
+ __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke.322
+ __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke.325
+ __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke.326
+ __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke.333
+ __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke_2.327
+ __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.119
+ __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.123
+ __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.128
+ __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.128.cold.1
+ __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.128.cold.2
+ __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.145
+ __79-[_LTOnlineTranslationEngine translate:withContext:paragraphResult:completion:]_block_invoke.239
+ __80+[_LTDLanguageAssetService setInstalledLocales:useCellular:progress:completion:]_block_invoke.42
+ __80+[_LTDLanguageAssetService setInstalledLocales:useCellular:progress:completion:]_block_invoke.42.cold.1
+ __80-[_LTOfflineTranslationEngine translate:withContext:paragraphResult:completion:]_block_invoke.72
+ __80-[_LTOfflineTranslationEngine translate:withContext:paragraphResult:completion:]_block_invoke.72.cold.1
+ __82-[_LTTranslationResult(Daemon) updateAlignmentWithSourceSpans:offlineTargetSpans:]_block_invoke.cold.2
+ __83-[_LTOfflineTranslationEngine _translateParagraph:withContext:toLocale:completion:]_block_invoke.57
+ __83-[_LTOfflineTranslationEngine _translateParagraph:withContext:toLocale:completion:]_block_invoke.60
+ __83-[_LTOfflineTranslationEngine _translateParagraph:withContext:toLocale:completion:]_block_invoke.60.cold.1
+ __85-[_LTOfflineTranslationEngine startTextToSpeechTranslationWithContext:text:delegate:]_block_invoke.100
+ __85-[_LTOfflineTranslationEngine startTextToSpeechTranslationWithContext:text:delegate:]_block_invoke.100.cold.1
+ __85-[_LTOfflineTranslationEngine startTextToSpeechTranslationWithContext:text:delegate:]_block_invoke.96
+ __90-[_LTOfflineTranslationEngine _translate:withContext:toLocale:paragraphResult:completion:]_block_invoke.63
+ __90-[_LTOfflineTranslationEngine _translate:withContext:toLocale:paragraphResult:completion:]_block_invoke.66
+ __LTDAssetAnalyticStringForDownloadOutcome
+ __LTDAssetAnalyticsLocaleFromLocaleIdentifier
+ __LTOSLogAnalytics
+ __LTTaskHintToLTDAssetAnalyticsDownloadTriggerSource
+ __OBJC_$_CLASS_METHODS__LTDAssetAnalytics
+ __OBJC_$_CLASS_PROP_LIST__LTDAssetAnalytics
+ __OBJC_$_INSTANCE_METHODS__LTDAssetAnalytics
+ __OBJC_$_INSTANCE_METHODS__LTDAssetDownloadAnalyticsEvent
+ __OBJC_$_INSTANCE_VARIABLES__LTDAssetAnalytics
+ __OBJC_$_INSTANCE_VARIABLES__LTDAssetDownloadAnalyticsEvent
+ __OBJC_$_PROP_LIST__LTDAssetDownloadAnalyticsEvent
+ __OBJC_CLASS_RO_$__LTDAssetAnalytics
+ __OBJC_CLASS_RO_$__LTDAssetDownloadAnalyticsEvent
+ __OBJC_METACLASS_RO_$__LTDAssetAnalytics
+ __OBJC_METACLASS_RO_$__LTDAssetDownloadAnalyticsEvent
+ ___28+[_LTDAssetAnalytics shared]_block_invoke
+ ___43-[_LTDAssetAnalytics getEventWithNSLocale:]_block_invoke
+ ___43-[_LTDAssetAnalytics sendEventToAnalytics:]_block_invoke
+ ___45+[_LTDLanguageAssetService _installedLocales]_block_invoke
+ ___45-[_LTDAssetDownloadAnalyticsEvent startTimer]_block_invoke
+ ___52-[_LTDAssetAnalytics markEventsAsRetriedForLocales:]_block_invoke
+ ___53+[_LTDLanguageAssetService addLanguages:useCellular:]_block_invoke
+ ___83-[_LTDAssetAnalytics createEventWithNSLocale:connectionType:downloadTriggerSource:]_block_invoke
+ ____LTDAssetAnalyticStringForDownloadOutcome_block_invoke
+ ____LTDAssetAnalyticsLocaleFromLocaleIdentifier_block_invoke
+ ____LTOSLogAnalytics_block_invoke
+ ___block_descriptor_32_e31_16?0"_LTLanguageAssetModel"8l
+ ___block_descriptor_32_e36_"FTSpan"16?0"_LTTranslationSpan"8l
+ ___block_descriptor_64_e8_32s40bs48bs_e17_v16?0"NSError"8l
+ __block_literal_global.100
+ __block_literal_global.127
+ __block_literal_global.321
+ __block_literal_global.329
+ __block_literal_global.342
+ __block_literal_global.343
+ __block_literal_global.345
+ __block_literal_global.353
+ __block_literal_global.355
+ __block_literal_global.358
+ __block_literal_global.373
+ __block_literal_global.380
+ __block_literal_global.381
+ __block_literal_global.384
+ __block_literal_global.412
+ __block_literal_global.43
+ __block_literal_global.47
+ __block_literal_global.49
+ __block_literal_global.61
+ __block_literal_global.63
+ __block_literal_global.67
+ __block_literal_global.92
+ __block_literal_global.97
+ _objc_msgSend$_init
+ _objc_msgSend$_timeoutEvent
+ _objc_msgSend$analyticsDataForLocaleIdentifier:completionTime:connectionType:downloadOutcome:downloadTriggerSource:hasClientReportedError:
+ _objc_msgSend$codePointsRange
+ _objc_msgSend$codeUnitsRange
+ _objc_msgSend$completionTime
+ _objc_msgSend$connectionType
+ _objc_msgSend$createEventWithNSLocale:connectionType:downloadTriggerSource:
+ _objc_msgSend$didRetry
+ _objc_msgSend$downloadOutcome
+ _objc_msgSend$downloadTriggerSource
+ _objc_msgSend$getEventWithNSLocale:
+ _objc_msgSend$hasClientReportedError
+ _objc_msgSend$initWithNSLocale:connectionType:downloadTriggerSource:
+ _objc_msgSend$markEventsAsRetriedForLocales:
+ _objc_msgSend$sendEventToAnalytics:
+ _objc_msgSend$setDidRetry:
+ _objc_msgSend$setDownloadOutcome:
+ _objc_msgSend$setHasClientReportedError:
+ _objc_msgSend$startTimer
+ _objc_msgSend$stopTimerWithOutcome:hasClientReportedError:localeIdentifier:
+ _objc_msgSend$timeIntervalSinceReferenceDate
+ shared.sharedInstance
- __109-[_LTOfflineTranslationEngine _translateString:isFinal:withContext:toLocale:withSpans:stabilizer:completion:]_block_invoke.32
- __39+[_LTDUAFAssetService _allAssetLocales]_block_invoke.361
- __42+[_LTDAssetService purgeAsset:completion:]_block_invoke.336
- __46+[_LTDAssetService configAssetWithCompletion:]_block_invoke.355
- __46+[_LTDAssetService configAssetWithCompletion:]_block_invoke.355.cold.1
- __48+[_LTDAssetService _symlinkPairNamesForLocales:]_block_invoke.330
- __54+[_LTDASRAssetService _subscribe:progress:completion:]_block_invoke.422
- __54+[_LTDASRAssetService _subscribe:progress:completion:]_block_invoke.422.cold.1
- __59+[_LTDAssetService assetsForLocales:includeTTS:completion:]_block_invoke.386
- __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.64
- __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.67
- __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.69
- __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.58
- __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.58.cold.1
- __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.58.cold.2
- __61+[_LTDLanguageAssetService syncInstalledLocalesOnAssetUpdate]_block_invoke.55
- __61+[_LTDLanguageAssetService syncInstalledLocalesOnAssetUpdate]_block_invoke.55.cold.1
- __62+[_LTDAssetService downloadAsset:options:progress:completion:]_block_invoke.300
- __62+[_LTDAssetService downloadAsset:options:progress:completion:]_block_invoke.300.cold.1
- __62+[_LTDAssetService downloadAsset:options:progress:completion:]_block_invoke.302
- __64+[_LTDLanguageAssetService _syncInstalledLocalesWithCompletion:]_block_invoke.43
- __64+[_LTDLanguageAssetService _syncInstalledLocalesWithCompletion:]_block_invoke.46
- __64+[_LTDMAAssetService downloadAsset:options:progress:completion:]_block_invoke.344
- __64+[_LTDMAAssetService downloadAsset:options:progress:completion:]_block_invoke_2.345
- __65-[_LTOfflineTranslationEngine _waitForLIDWithContext:completion:]_block_invoke.80
- __66+[_LTDASRAssetService _downloadAsset:options:progress:completion:]_block_invoke.435
- __66+[_LTDASRAssetService _downloadAsset:options:progress:completion:]_block_invoke.435.cold.1
- __66+[_LTDLanguageAssetService _syncInstalledLocalesWithRetry:gateID:]_block_invoke.51
- __66+[_LTDLanguageAssetService _syncInstalledLocalesWithRetry:gateID:]_block_invoke.51.cold.1
- __66+[_LTDUAFAssetService _downloadAsset:options:progress:completion:]_block_invoke.383
- __66+[_LTDUAFAssetService _downloadAsset:options:progress:completion:]_block_invoke.383.cold.1
- __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.406
- __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.406.cold.1
- __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.407
- __70-[_LTOnlineTranslationEngine sendBatchTranslationRequestWithDelegate:]_block_invoke.222
- __73-[_LTOfflineTranslationEngine _translate:withContext:isFinal:completion:]_block_invoke.88
- __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke.313
- __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke.316
- __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke.317
- __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke.324
- __74+[_LTDAssetService downloadAssets:forLocales:options:progress:completion:]_block_invoke_2.318
- __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.116
- __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.121
- __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.126
- __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.127.cold.1
- __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.127.cold.2
- __74-[_LTOfflineTranslationEngine startSpeechTranslationWithContext:delegate:]_block_invoke.143
- __79-[_LTOnlineTranslationEngine translate:withContext:paragraphResult:completion:]_block_invoke.243
- __80+[_LTDLanguageAssetService setInstalledLocales:useCellular:progress:completion:]_block_invoke.41
- __80+[_LTDLanguageAssetService setInstalledLocales:useCellular:progress:completion:]_block_invoke.41.cold.1
- __80-[_LTOfflineTranslationEngine translate:withContext:paragraphResult:completion:]_block_invoke.71
- __80-[_LTOfflineTranslationEngine translate:withContext:paragraphResult:completion:]_block_invoke.71.cold.1
- __83-[_LTOfflineTranslationEngine _translateParagraph:withContext:toLocale:completion:]_block_invoke.56
- __83-[_LTOfflineTranslationEngine _translateParagraph:withContext:toLocale:completion:]_block_invoke.59
- __83-[_LTOfflineTranslationEngine _translateParagraph:withContext:toLocale:completion:]_block_invoke.59.cold.1
- __85-[_LTOfflineTranslationEngine startTextToSpeechTranslationWithContext:text:delegate:]_block_invoke.95
- __85-[_LTOfflineTranslationEngine startTextToSpeechTranslationWithContext:text:delegate:]_block_invoke.99
- __85-[_LTOfflineTranslationEngine startTextToSpeechTranslationWithContext:text:delegate:]_block_invoke.99.cold.1
- __90-[_LTOfflineTranslationEngine _translate:withContext:toLocale:paragraphResult:completion:]_block_invoke.62
- __90-[_LTOfflineTranslationEngine _translate:withContext:toLocale:paragraphResult:completion:]_block_invoke.65
- ___block_descriptor_40_ea8_32s_e36_"FTSpan"16?0"_LTTranslationSpan"8l
- ___block_descriptor_56_e8_32bs40bs_e17_v16?0"NSError"8l
- ___copy_helper_block_e8_32b40b
- __block_literal_global.312
- __block_literal_global.320
- __block_literal_global.333
- __block_literal_global.334
- __block_literal_global.336
- __block_literal_global.337
- __block_literal_global.344
- __block_literal_global.349
- __block_literal_global.364
- __block_literal_global.371
- __block_literal_global.372
- __block_literal_global.375
- __block_literal_global.403
- __block_literal_global.48
- __block_literal_global.60
- __block_literal_global.62
- __block_literal_global.85
- __block_literal_global.90
- __block_literal_global.93
- _objc_msgSend$lt_codePointsRangeFromCodeUnitsRange:

```
