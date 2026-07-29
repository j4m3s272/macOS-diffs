## LiveTranscription

> `/System/Library/PrivateFrameworks/LiveTranscription.framework/Versions/A/LiveTranscription`

```diff

-545.3.11.0.0
-  __TEXT.__text: 0x2fd30
+545.15.0.0.0
+  __TEXT.__text: 0x3071c
   __TEXT.__auth_stubs: 0xe30
-  __TEXT.__objc_methlist: 0x1514
-  __TEXT.__const: 0x960
-  __TEXT.__cstring: 0xf3a
+  __TEXT.__objc_methlist: 0x1544
+  __TEXT.__const: 0x910
+  __TEXT.__cstring: 0x87a
   __TEXT.__gcc_except_tab: 0x8c
-  __TEXT.__oslogstring: 0x2094
+  __TEXT.__oslogstring: 0x2184
   __TEXT.__dlopen_cstrs: 0x6a
-  __TEXT.__swift5_typeref: 0x44a
+  __TEXT.__swift5_typeref: 0x3f6
   __TEXT.__swift5_reflstr: 0x21a
   __TEXT.__swift5_assocty: 0x78
-  __TEXT.__constg_swiftt: 0x50c
+  __TEXT.__constg_swiftt: 0x4fc
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__swift5_fieldmd: 0x250
+  __TEXT.__swift5_fieldmd: 0x244
   __TEXT.__swift5_proto: 0x30
   __TEXT.__swift5_types: 0x28
-  __TEXT.__swift5_capture: 0x2fc
+  __TEXT.__swift5_capture: 0x308
   __TEXT.__swift_as_entry: 0x70
   __TEXT.__swift_as_ret: 0x78
-  __TEXT.__unwind_info: 0xa88
-  __TEXT.__eh_frame: 0xb80
-  __TEXT.__objc_classname: 0x21b
-  __TEXT.__objc_methname: 0x3379
-  __TEXT.__objc_methtype: 0xbdd
-  __TEXT.__objc_stubs: 0x2400
+  __TEXT.__unwind_info: 0xb90
+  __TEXT.__eh_frame: 0xb78
+  __TEXT.__objc_classname: 0x34e
+  __TEXT.__objc_methname: 0x3959
+  __TEXT.__objc_methtype: 0xd6c
+  __TEXT.__objc_stubs: 0x25e0
   __DATA_CONST.__got: 0x370
-  __DATA_CONST.__const: 0x228
+  __DATA_CONST.__const: 0x220
   __DATA_CONST.__objc_classlist: 0xa8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd50
+  __DATA_CONST.__objc_selrefs: 0xd70
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x60
   __AUTH_CONST.__auth_got: 0x728
-  __AUTH_CONST.__auth_ptr: 0x1a8
-  __AUTH_CONST.__const: 0xda0
+  __AUTH_CONST.__auth_ptr: 0x1a0
+  __AUTH_CONST.__const: 0xdb8
   __AUTH_CONST.__cfstring: 0x620
-  __AUTH_CONST.__objc_const: 0x2918
+  __AUTH_CONST.__objc_const: 0x28f8
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH.__objc_data: 0xa50
-  __AUTH.__data: 0x140
+  __AUTH.__objc_data: 0xa38
+  __AUTH.__data: 0x148
   __DATA.__objc_ivar: 0x178
-  __DATA.__data: 0x6d0
+  __DATA.__data: 0x6a8
   __DATA.__bss: 0x688
-  __DATA.__common: 0x78
+  __DATA.__common: 0x80
   __DATA_DIRTY.__objc_data: 0x248
   __DATA_DIRTY.__data: 0x38
   __DATA_DIRTY.__bss: 0x48

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftAVFoundation.dylib
-  - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: B4E2E8E1-7A17-3601-B8DB-B30BCA059772
-  Functions: 1034
-  Symbols:   1444
+  UUID: 0C2FAF0F-A4A7-3010-942E-3462876FAE49
+  Functions: 1040
+  Symbols:   1461
   CStrings:  0
 
Symbols:
+ -[AXLTAudioOutManager startTranscriptionForPID:appID:appName:excludingPIDs:locale:error:]
+ -[AXLTAudioOutManager stopTranscriptionForPID:error:]
+ GCC_except_table15
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ __49-[AXLTSpeechTranscriber setupTranscriberIfNeeded]_block_invoke.355
+ __49-[AXLTSpeechTranscriber setupTranscriberIfNeeded]_block_invoke.360
+ __51-[AXLTAudioOutTranscriber setupTranscriberIfNeeded]_block_invoke.337
+ __51-[AXLTAudioOutTranscriber setupTranscriberIfNeeded]_block_invoke.343
+ __54-[AXLTTranscriber _downloadAndInstallSpeechRecognizer]_block_invoke.357
+ __54-[AXLTTranscriber _downloadAndInstallSpeechRecognizer]_block_invoke_2.358
+ __79-[AXLTLanguageAssetManager downloadSpeechAssetForTaskHint:progress:completion:]_block_invoke.335
+ __79-[AXLTLanguageAssetManager downloadSpeechAssetForTaskHint:progress:completion:]_block_invoke.337
+ __80-[AXLTTranscriber startTranscriptionForPID:appName:callback:completionCallback:]_block_invoke.337
+ __block_literal_global.343
+ _objc_msgSend$_calcHistogramForBuffer:packetCount:isSilence:
+ _objc_msgSend$_deviceLanguage
+ _objc_msgSend$convertToBuffer:error:withInputFromBlock:
+ _objc_msgSend$currentThread
+ _objc_msgSend$dateToString:
+ _objc_msgSend$fractionCompleted
+ _objc_msgSend$initFromFormat:toFormat:
+ _objc_msgSend$inputFormat
+ _objc_msgSend$isEqual:
+ _objc_msgSend$outputFormat
+ _objc_msgSend$sampleRate
+ _objc_msgSend$setSuppressUsingIndependentInputRoute:
+ _objc_msgSend$setTranscriberVersion:
+ _objc_msgSend$startTranscriptionForPID:appID:appName:excludingPIDs:locale:error:
+ _objc_msgSend$stopTranscriptionForPID:error:
+ _swift_bridgeObjectRelease_n
+ objectdestroy.100Tm
+ objectdestroy.32Tm
- -[AXLTLiveTranscription startTranscribing:targetPID:excludingPIDs:callbackBlock:audioInfoBlock:error:].cold.1
- -[AXLTLiveTranscription startTranscribing:targetPID:excludingPIDs:callbackBlock:audioInfoBlock:error:].cold.2
- GCC_except_table13
- __49-[AXLTSpeechTranscriber setupTranscriberIfNeeded]_block_invoke.307
- __49-[AXLTSpeechTranscriber setupTranscriberIfNeeded]_block_invoke.312
- __51-[AXLTAudioOutTranscriber setupTranscriberIfNeeded]_block_invoke.289
- __51-[AXLTAudioOutTranscriber setupTranscriberIfNeeded]_block_invoke.295
- __54-[AXLTTranscriber _downloadAndInstallSpeechRecognizer]_block_invoke.309
- __54-[AXLTTranscriber _downloadAndInstallSpeechRecognizer]_block_invoke_2.310
- __79-[AXLTLanguageAssetManager downloadSpeechAssetForTaskHint:progress:completion:]_block_invoke.287
- __79-[AXLTLanguageAssetManager downloadSpeechAssetForTaskHint:progress:completion:]_block_invoke.289
- __80-[AXLTTranscriber startTranscriptionForPID:appName:callback:completionCallback:]_block_invoke.289
- __block_literal_global.295
- __swiftEmptySetSingleton
- __swift_FORCE_LOAD_$_swiftAccelerate
- __swift_FORCE_LOAD_$_swiftAccelerate_$_LiveTranscription
- _symbolic SDy__________G 10Foundation6LocaleV 6Speech25AssetsInstallationRequestC
- _symbolic SS_SSt
- _symbolic Si6offset______7elementtSg 10Foundation6LocaleV
- _symbolic ___________t 10Foundation6LocaleV 6Speech25AssetsInstallationRequestC
- _symbolic _____y__________G s18_DictionaryStorageC 10Foundation6LocaleV 6Speech25AssetsInstallationRequestC
- objectdestroy.107Tm
- objectdestroy.22Tm
- objectdestroy.59Tm

```
