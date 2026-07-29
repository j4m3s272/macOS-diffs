## SpeechTranslation

> `/System/Library/PrivateFrameworks/SpeechTranslation.framework/Versions/A/SpeechTranslation`

```diff

-355.5.2.0.0
-  __TEXT.__text: 0x2541c
-  __TEXT.__auth_stubs: 0xfd0
-  __TEXT.__objc_methlist: 0x122c
+365.8.2.0.0
+  __TEXT.__text: 0x26c7c
+  __TEXT.__auth_stubs: 0xff0
+  __TEXT.__objc_methlist: 0x1254
   __TEXT.__const: 0x6dc
-  __TEXT.__cstring: 0x125a
-  __TEXT.__oslogstring: 0x2605
-  __TEXT.__gcc_except_tab: 0x370
+  __TEXT.__cstring: 0xaaa
+  __TEXT.__oslogstring: 0x2615
+  __TEXT.__gcc_except_tab: 0x340
   __TEXT.__constg_swiftt: 0x340
   __TEXT.__swift5_typeref: 0x43f
   __TEXT.__swift5_reflstr: 0x1a3

   __TEXT.__swift5_protos: 0x8
   __TEXT.__swift_as_entry: 0x38
   __TEXT.__swift_as_ret: 0x38
-  __TEXT.__unwind_info: 0xa48
-  __TEXT.__eh_frame: 0x9f0
-  __TEXT.__objc_classname: 0x2ce
-  __TEXT.__objc_methname: 0x26bb
-  __TEXT.__objc_methtype: 0xa16
-  __TEXT.__objc_stubs: 0x1b40
+  __TEXT.__unwind_info: 0xaa0
+  __TEXT.__eh_frame: 0xa18
+  __TEXT.__objc_classname: 0x451
+  __TEXT.__objc_methname: 0x2c83
+  __TEXT.__objc_methtype: 0xb4b
+  __TEXT.__objc_stubs: 0x2340
   __DATA_CONST.__got: 0x360
-  __DATA_CONST.__const: 0x128
+  __DATA_CONST.__const: 0x138
   __DATA_CONST.__objc_classlist: 0xb8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x98
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9f0
+  __DATA_CONST.__objc_selrefs: 0xa10
   __DATA_CONST.__objc_protorefs: 0x40
   __DATA_CONST.__objc_superrefs: 0x50
-  __AUTH_CONST.__auth_got: 0x7f8
-  __AUTH_CONST.__auth_ptr: 0x1b8
-  __AUTH_CONST.__const: 0xa68
+  __AUTH_CONST.__auth_got: 0x808
+  __AUTH_CONST.__auth_ptr: 0x1c0
+  __AUTH_CONST.__const: 0xa98
   __AUTH_CONST.__cfstring: 0x3e0
-  __AUTH_CONST.__objc_const: 0x22a8
+  __AUTH_CONST.__objc_const: 0x22e8
   __AUTH.__objc_data: 0x640
   __AUTH.__data: 0x5b8
   __DATA.__objc_ivar: 0xcc
-  __DATA.__data: 0x920
+  __DATA.__data: 0x930
   __DATA.__bss: 0x320
   __DATA.__common: 0x80
   __DATA_DIRTY.__objc_data: 0xf0

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: F3B0D83B-83A2-3FC1-A626-AB8910A3C8A0
-  Functions: 790
-  Symbols:   1264
+  UUID: E51F60D6-741C-3D76-B3C4-0BB9BD330BB9
+  Functions: 804
+  Symbols:   1348
   CStrings:  0
 
Symbols:
+ -[_STSELFLoggingSession sessionID]
+ -[_STSpeechTranslatorClientList setLoggingSessionID:]
+ GCC_except_table15
+ GCC_except_table24
+ GCC_except_table32
+ GCC_except_table38
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _PROTOCOLS_STTranscriptionResult.18
+ _PROTOCOLS_STTranslationResult.22
+ ___53-[_STSpeechTranslatorClientList setLoggingSessionID:]_block_invoke
+ ___block_descriptor_64_e8_32s40s48s56w_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56w
+ ___destroy_helper_block_e8_32s40s48s56w
+ _bzero
+ _keypath_get_selector_logIdentifier
+ _objc_msgSend$_identifier
+ _objc_msgSend$_offlineMTModel
+ _objc_msgSend$_sourceIdentifier
+ _objc_msgSend$_sourceLocale
+ _objc_msgSend$_targetLocale
+ _objc_msgSend$addInput:
+ _objc_msgSend$beginChunkDecoderTo48KhzPCMForStreamDescription:
+ _objc_msgSend$cleanedTextVersion
+ _objc_msgSend$convertToBuffer:error:withInputFromBlock:
+ _objc_msgSend$currentOutputFormat
+ _objc_msgSend$decodeBoolForKey:
+ _objc_msgSend$decodeChunk:outError:
+ _objc_msgSend$decodeIntegerForKey:
+ _objc_msgSend$decodeObjectForKey:
+ _objc_msgSend$eligibleForTranslation
+ _objc_msgSend$encodeBool:forKey:
+ _objc_msgSend$encodeInteger:forKey:
+ _objc_msgSend$extractAudioChunksFromOpusWithData:packetCount:packetDescriptions:
+ _objc_msgSend$get48khzPCMDescription
+ _objc_msgSend$init
+ _objc_msgSend$initFromFormat:toFormat:
+ _objc_msgSend$initWithCoder:
+ _objc_msgSend$initWithCommonFormat:sampleRate:channels:interleaved:
+ _objc_msgSend$initWithLocalePair:offlineMTModel:taskHint:
+ _objc_msgSend$initWithPCMFormat:frameCapacity:
+ _objc_msgSend$initWithSourceLocale:targetLocale:delegate:
+ _objc_msgSend$initWithSourceLocale:targetLocale:offlineMTModel:taskHint:
+ _objc_msgSend$initWithStreamDescription:
+ _objc_msgSend$initWithString:
+ _objc_msgSend$initWithText:
+ _objc_msgSend$initWithText:isFinal:
+ _objc_msgSend$initWithTranslation:sourceText:isFinal:
+ _objc_msgSend$initWithTranslation:sourceText:isFinal:identifier:sourceIdentifier:
+ _objc_msgSend$inputFormat
+ _objc_msgSend$isFinal
+ _objc_msgSend$locale
+ _objc_msgSend$logIdentifier
+ _objc_msgSend$offlineMTModel
+ _objc_msgSend$outputFormat
+ _objc_msgSend$preferredOutputAudioFormat
+ _objc_msgSend$sampleRate
+ _objc_msgSend$sessionID
+ _objc_msgSend$setDownmix:
+ _objc_msgSend$setFrameLength:
+ _objc_msgSend$setLogIdentifier:
+ _objc_msgSend$setLoggingSessionID:
+ _objc_msgSend$setOmitTranslatedAudio:
+ _objc_msgSend$setPrimeMethod:
+ _objc_msgSend$setSampleRateConverterQuality:
+ _objc_msgSend$setSourceIdentifier:
+ _objc_msgSend$setTaskHint:
+ _objc_msgSend$set_identifier:
+ _objc_msgSend$sourceIdentifier
+ _objc_msgSend$sourceText
+ _objc_msgSend$stripDanglingPunctuationFromRecognitionText:
+ _objc_msgSend$taskHint
+ _objc_msgSend$text
+ _objc_msgSend$translatedText
+ _objc_msgSend$translator:didFinishWithError:
+ _objc_msgSend$translator:didGenerateTranslatedAudio:
+ _objc_msgSend$translator:producedSpeechResult:
+ _objc_msgSend$translator:producedTranslationResult:
+ _objc_msgSend$translator:willStartTranslatedAudioWithMetadata:
+ _objc_msgSend$translatorDidFinishTranslatedAudio:
+ _swift_retain_n
+ _symbolic _____y_______G 10Foundation16AttributedStringV4RunsV16AttributesSlice1V AA15AttributeScopesO6SpeechE0iE0V09TimeRangeG0V
+ objectdestroy.48Tm
- GCC_except_table11
- GCC_except_table22
- GCC_except_table36
- _PROTOCOLS_STTranscriptionResult.15
- _PROTOCOLS_STTranslationResult.19
- _symbolic _____y_______G 10Foundation16AttributedStringV4RunsV16AttributesSlice1V 6Speech18TimeRangeAttributeV
- objectdestroy.44Tm

```
