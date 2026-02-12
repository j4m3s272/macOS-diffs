## TranslationDaemon

> `/System/Library/PrivateFrameworks/TranslationDaemon.framework/Versions/A/TranslationDaemon`

```diff

-350.0.0.0.0
-  __TEXT.__text: 0x1ab9c8
-  __TEXT.__auth_stubs: 0xb40
-  __TEXT.__objc_methlist: 0x19bc0
+355.3.0.0.0
+  __TEXT.__text: 0x1ad31c
+  __TEXT.__auth_stubs: 0xb60
+  __TEXT.__objc_methlist: 0x19c50
   __TEXT.__const: 0x470
-  __TEXT.__gcc_except_tab: 0x1b6fc
-  __TEXT.__cstring: 0x5b8f
-  __TEXT.__oslogstring: 0xc2c3
+  __TEXT.__gcc_except_tab: 0x1b78c
+  __TEXT.__cstring: 0x5d29
+  __TEXT.__oslogstring: 0xc5b9
   __TEXT.__dlopen_cstrs: 0xb2
-  __TEXT.__unwind_info: 0xf520
-  __TEXT.__objc_classname: 0x4749
-  __TEXT.__objc_methname: 0x1b118
+  __TEXT.__unwind_info: 0xf598
+  __TEXT.__objc_classname: 0x4748
+  __TEXT.__objc_methname: 0x1b28c
   __TEXT.__objc_methtype: 0xdfac
-  __TEXT.__objc_stubs: 0x128c0
-  __DATA_CONST.__got: 0xc98
-  __DATA_CONST.__const: 0x15c0
+  __TEXT.__objc_stubs: 0x12a60
+  __DATA_CONST.__got: 0xca0
+  __DATA_CONST.__const: 0x1618
   __DATA_CONST.__objc_classlist: 0x1198
   __DATA_CONST.__objc_catlist: 0x138
   __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6768
+  __DATA_CONST.__objc_selrefs: 0x67d0
   __DATA_CONST.__objc_superrefs: 0x1108
-  __DATA_CONST.__objc_arraydata: 0x230
-  __AUTH_CONST.__auth_got: 0x5b8
+  __DATA_CONST.__objc_arraydata: 0x2a0
+  __AUTH_CONST.__auth_got: 0x5c8
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x38d0
-  __AUTH_CONST.__cfstring: 0x7660
-  __AUTH_CONST.__objc_const: 0x2c470
+  __AUTH_CONST.__const: 0x39b0
+  __AUTH_CONST.__cfstring: 0x77c0
+  __AUTH_CONST.__objc_const: 0x2c488
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_doubleobj: 0x30

   __AUTH.__objc_data: 0xa398
   __DATA.__objc_ivar: 0x117c
   __DATA.__data: 0xa68
-  __DATA.__bss: 0x12c
+  __DATA.__bss: 0x118
   __DATA_DIRTY.__objc_data: 0xc58
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x1f8
+  __DATA_DIRTY.__bss: 0x240
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libmorphun.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 6E254E59-6F3B-3BE4-B38C-DB4D1E90758B
-  Functions: 10090
-  Symbols:   23293
+  UUID: B9067671-F9DD-3B42-BA51-FAB0775565B1
+  Functions: 10128
+  Symbols:   23363
   CStrings:  0
 
Symbols:
+ +[_LTDLanguageAssetService _cacheInstalledLanguages]
+ +[_LTDLanguageAssetService _cacheInstalledLanguages].cold.1
+ +[_LTDLanguageAssetService _isWatchAndOffCharger]
+ +[_LTDLanguageAssetService _offlineStateFromString:]
+ +[_LTDLanguageAssetService _resetSymlinkDirectory]
+ +[_LTDLanguageAssetService _resetSymlinkDirectory].cold.1
+ +[_LTDLanguageAssetService _resetSymlinkDirectory].cold.2
+ +[_LTDLanguageAssetService _resetSymlinkDirectory].cold.3
+ +[_LTDLanguageAssetService _stringForOfflineState:]
+ +[_LTDLanguageAssetService _synthesizeInitialObservationsFromDefaults]
+ +[_LTDLanguageAssetService syncInstalledLocalesIfPowerAllows]
+ +[_LTDLanguageAssetService syncInstalledLocalesIfPowerAllows].cold.1
+ +[_LTDLanguageAssetService syncInstalledLocalesOnAssetUpdate]
+ +[_LTDUAFAssetService _deferredTimerQueue]
+ +[_LTDUAFAssetService _deferredTimerQueue].cold.1
+ -[_LTDDaemon _setupNotifyHandlers]
+ -[_LTOfflineAssetManager updateAssetSymLinksForLocalePairs:]
+ -[_LTOfflineAssetManager updateAssetSymLinksForLocalePairs:].cold.1
+ -[_LTOfflineTranslationEngine _loadTranslatorForTask:].cold.2
+ -[_LTSpeechTranslationAssetInfo assetManager]
+ -[_LTTranslationServer ensureSelectedLocalesDownload]
+ OBJC_IVAR_$__LTDDaemon._notifyHandlerQueue
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _ZL12_sharedQueuev.cold.1
+ __39+[_LTDUAFAssetService _allAssetLocales]_block_invoke.361
+ __54+[_LTDASRAssetService _subscribe:progress:completion:]_block_invoke.422
+ __54+[_LTDASRAssetService _subscribe:progress:completion:]_block_invoke.422.cold.1
+ __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.67
+ __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.68
+ __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.69
+ __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.58
+ __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.58.cold.1
+ __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.58.cold.2
+ __61+[_LTDLanguageAssetService syncInstalledLocalesOnAssetUpdate]_block_invoke.55
+ __61+[_LTDLanguageAssetService syncInstalledLocalesOnAssetUpdate]_block_invoke.55.cold.1
+ __64+[_LTDLanguageAssetService _syncInstalledLocalesWithCompletion:]_block_invoke.43
+ __64+[_LTDLanguageAssetService _syncInstalledLocalesWithCompletion:]_block_invoke.46
+ __66+[_LTDASRAssetService _downloadAsset:options:progress:completion:]_block_invoke.435
+ __66+[_LTDASRAssetService _downloadAsset:options:progress:completion:]_block_invoke.435.cold.1
+ __66+[_LTDLanguageAssetService _syncInstalledLocalesWithRetry:gateID:]_block_invoke.51
+ __66+[_LTDLanguageAssetService _syncInstalledLocalesWithRetry:gateID:]_block_invoke.51.cold.1
+ __66+[_LTDLanguageAssetService setAssets:options:progress:completion:]_block_invoke.28
+ __66+[_LTDLanguageAssetService setAssets:options:progress:completion:]_block_invoke.28.cold.1
+ __66+[_LTDLanguageAssetService setAssets:options:progress:completion:]_block_invoke.29
+ __66+[_LTDLanguageAssetService setAssets:options:progress:completion:]_block_invoke.36
+ __66+[_LTDLanguageAssetService setAssets:options:progress:completion:]_block_invoke.36.cold.1
+ __66+[_LTDUAFAssetService _downloadAsset:options:progress:completion:]_block_invoke.383
+ __66+[_LTDUAFAssetService _downloadAsset:options:progress:completion:]_block_invoke.383.cold.1
+ __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.406
+ __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.406.cold.1
+ __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.407
+ __80+[_LTDLanguageAssetService setInstalledLocales:useCellular:progress:completion:]_block_invoke.41
+ __80+[_LTDLanguageAssetService setInstalledLocales:useCellular:progress:completion:]_block_invoke.41.cold.1
+ __97+[_LTDLanguageAssetService startLanguageStatusSession:taskHint:progress:observations:completion:]_block_invoke.cold.1
+ __LTPreferencesOfflineLanguageInstallationStatus
+ __LTPreferencesSetOfflineLanguageInstallationStatus
+ __OBJC_$_PROP_LIST__LTSpeechTranslationAssetInfo
+ __ZL12_sharedQueuev
+ __ZZL12_sharedQueuevE5queue
+ __ZZL12_sharedQueuevE9onceToken
+ ___34-[_LTDDaemon _setupNotifyHandlers]_block_invoke
+ ___42+[_LTDUAFAssetService _deferredTimerQueue]_block_invoke
+ ___44+[_LTDLanguageAssetService removeLanguages:]_block_invoke
+ ___52+[_LTDLanguageAssetService _cacheInstalledLanguages]_block_invoke
+ ___52+[_LTDLanguageAssetService _cacheInstalledLanguages]_block_invoke_2
+ ___53-[_LTTranslationServer ensureSelectedLocalesDownload]_block_invoke
+ ___61+[_LTDLanguageAssetService syncInstalledLocalesOnAssetUpdate]_block_invoke
+ ____ZL12_sharedQueuev_block_invoke
+ ___block_descriptor_32_e41_"NSString"16?0"_LTLanguageAssetModel"8l
+ ___block_descriptor_40_e15_v16?0?<v?B>8l
+ ___block_descriptor_40_e8_32w_e33_v16?0"NSObject<OS_xpc_object>"8l
+ ___block_descriptor_56_e8_32bs40bs_e17_v16?0"NSError"8l
+ ___block_descriptor_96_e8_32s40s48s56bs64bs72bs_e29_v24?0"NSArray"8"NSError"16l
+ ___copy_helper_block_e8_32b40b
+ ___copy_helper_block_e8_32s40s48s56b64b72b
+ ___destroy_helper_block_e8_32s40s48s56s64s72s
+ __block_literal_global.214
+ __block_literal_global.32
+ __block_literal_global.337
+ __block_literal_global.349
+ __block_literal_global.364
+ __block_literal_global.375
+ __block_literal_global.403
+ __block_literal_global.60
+ __block_literal_global.62
+ __block_literal_global.85
+ __block_literal_global.90
+ __block_literal_global.93
+ __xpc_event_key_name
+ _deferredTimerQueue._queue
+ _deferredTimerQueue.onceToken
+ _objc_msgSend$_cacheInstalledLanguages
+ _objc_msgSend$_deferredTimerQueue
+ _objc_msgSend$_isWatchAndOffCharger
+ _objc_msgSend$_offlineStateFromString:
+ _objc_msgSend$_resetSymlinkDirectory
+ _objc_msgSend$_setupNotifyHandlers
+ _objc_msgSend$_stringForOfflineState:
+ _objc_msgSend$_synthesizeInitialObservationsFromDefaults
+ _objc_msgSend$assetManager
+ _objc_msgSend$describeObservations:
+ _objc_msgSend$ensureSelectedLocalesDownload
+ _objc_msgSend$initWithUTF8String:
+ _objc_msgSend$syncInstalledLocalesIfPowerAllows
+ _objc_msgSend$syncInstalledLocalesOnAssetUpdate
+ _objc_msgSend$updateAssetSymLinksForLocalePairs:
+ _xpc_dictionary_get_string
+ _xpc_set_event_stream_handler
- +[_LTDLanguageAssetCache _normalizeUpdateFromObservation:toObservation:]
- -[_LTOfflineAssetManager updateSpeechTranslationAssetSymLinks:]
- -[_LTOfflineAssetManager updateSpeechTranslationAssetSymLinks:].cold.1
- OBJC_IVAR_$__LTServerSpeechSession._queue
- __39+[_LTDUAFAssetService _allAssetLocales]_block_invoke.358
- __54+[_LTDASRAssetService _subscribe:progress:completion:]_block_invoke.413
- __54+[_LTDASRAssetService _subscribe:progress:completion:]_block_invoke.413.cold.1
- __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.60
- __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.63
- __60+[_LTDLanguageAssetService _preheatMissingCacheStatesAfter:]_block_invoke.65
- __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.54
- __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.54.cold.1
- __61+[_LTDLanguageAssetService _purgeUnusedAssetsWithCompletion:]_block_invoke.54.cold.2
- __64+[_LTDLanguageAssetService _syncInstalledLocalesWithCompletion:]_block_invoke.42
- __64+[_LTDLanguageAssetService _syncInstalledLocalesWithCompletion:]_block_invoke.45
- __66+[_LTDASRAssetService _downloadAsset:options:progress:completion:]_block_invoke.426
- __66+[_LTDASRAssetService _downloadAsset:options:progress:completion:]_block_invoke.426.cold.1
- __66+[_LTDLanguageAssetService _syncInstalledLocalesWithRetry:gateID:]_block_invoke.50
- __66+[_LTDLanguageAssetService _syncInstalledLocalesWithRetry:gateID:]_block_invoke.50.cold.1
- __66+[_LTDLanguageAssetService setAssets:options:progress:completion:]_block_invoke.24
- __66+[_LTDLanguageAssetService setAssets:options:progress:completion:]_block_invoke.31
- __66+[_LTDLanguageAssetService setAssets:options:progress:completion:]_block_invoke.31.cold.1
- __66+[_LTDLanguageAssetService setAssets:options:progress:completion:]_block_invoke.cold.1
- __66+[_LTDUAFAssetService _downloadAsset:options:progress:completion:]_block_invoke.380
- __66+[_LTDUAFAssetService _downloadAsset:options:progress:completion:]_block_invoke.380.cold.1
- __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.403
- __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.403.cold.1
- __69+[_LTDUAFAssetService _registerForAsset:options:progress:completion:]_block_invoke.404
- __80+[_LTDLanguageAssetService setInstalledLocales:useCellular:progress:completion:]_block_invoke.38
- __80+[_LTDLanguageAssetService setInstalledLocales:useCellular:progress:completion:]_block_invoke.38.cold.1
- ___block_descriptor_88_e8_32s40s48s56bs64bs_e29_v24?0"NSArray"8"NSError"16l
- ___copy_helper_block_e8_32s40s48s56b64b
- __block_literal_global.211
- __block_literal_global.27
- __block_literal_global.361
- __block_literal_global.369
- __block_literal_global.394
- __block_literal_global.44
- __block_literal_global.56
- __block_literal_global.58
- __block_literal_global.74
- _objc_msgSend$_normalizeUpdateFromObservation:toObservation:
- _objc_msgSend$updateSpeechTranslationAssetSymLinks:

```
