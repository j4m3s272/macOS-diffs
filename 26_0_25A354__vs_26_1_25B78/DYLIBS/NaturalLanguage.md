## NaturalLanguage

> `/System/Library/Frameworks/NaturalLanguage.framework/Versions/A/NaturalLanguage`

```diff

-172.0.0.0.0
-  __TEXT.__text: 0x5abe4
-  __TEXT.__auth_stubs: 0x1400
-  __TEXT.__objc_methlist: 0x366c
-  __TEXT.__const: 0x4c4
-  __TEXT.__cstring: 0x33ac
-  __TEXT.__gcc_except_tab: 0x2c44
-  __TEXT.__oslogstring: 0xdb
+172.4.0.0.0
+  __TEXT.__text: 0x5acf8
+  __TEXT.__auth_stubs: 0x1450
+  __TEXT.__objc_methlist: 0x3684
+  __TEXT.__const: 0x4cc
+  __TEXT.__cstring: 0x3390
+  __TEXT.__gcc_except_tab: 0x2c5c
+  __TEXT.__oslogstring: 0x128
   __TEXT.__ustring: 0x32
-  __TEXT.__unwind_info: 0x1728
+  __TEXT.__unwind_info: 0x1760
   __TEXT.__objc_classname: 0x5f5
-  __TEXT.__objc_methname: 0x6c59
-  __TEXT.__objc_methtype: 0x1c4e
-  __TEXT.__objc_stubs: 0x4ee0
+  __TEXT.__objc_methname: 0x6cbe
+  __TEXT.__objc_methtype: 0x1c51
+  __TEXT.__objc_stubs: 0x4f00
   __DATA_CONST.__got: 0x650
-  __DATA_CONST.__const: 0x9b0
+  __DATA_CONST.__const: 0xa08
   __DATA_CONST.__objc_classlist: 0x230
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x19e0
+  __DATA_CONST.__objc_selrefs: 0x19e8
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x1f8
-  __DATA_CONST.__objc_arraydata: 0xd0
-  __AUTH_CONST.__auth_got: 0xa18
-  __AUTH_CONST.__const: 0x10a0
-  __AUTH_CONST.__cfstring: 0x4580
+  __DATA_CONST.__objc_arraydata: 0xe8
+  __AUTH_CONST.__auth_got: 0xa40
+  __AUTH_CONST.__const: 0x1110
+  __AUTH_CONST.__cfstring: 0x4620
   __AUTH_CONST.__objc_const: 0x6798
-  __AUTH_CONST.__objc_arrayobj: 0xd8
+  __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH.__objc_data: 0x140
   __DATA.__objc_ivar: 0x3bc
   __DATA.__data: 0x4c4
-  __DATA.__bss: 0x1d8
+  __DATA.__bss: 0x1f8
   __DATA_DIRTY.__objc_data: 0x14a0
   __DATA_DIRTY.__bss: 0x80
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E0ECD92E-108A-32E1-AA11-B7214898E139
-  Functions: 1618
-  Symbols:   4249
+  UUID: CBB79D73-88F4-3067-AFC3-DF40233D83F5
+  Functions: 1628
+  Symbols:   4275
   CStrings:  0
 
Symbols:
+ +[NLE5Embedding embeddingModelWithModelPath:useANE:adapters:].cold.2
+ +[NLLanguageRecognizer(Preferences) _isString:words:plausiblyInLanguage:increasedThreshold:]
+ -[NLContextualEmbedding _sentenceEmbeddingVectorDataForString:error:]
+ -[NLContextualEmbedding _sentenceEmbeddingVectorForString:error:]
+ GCC_except_table104
+ GCC_except_table106
+ GCC_except_table111
+ GCC_except_table112
+ GCC_except_table113
+ GCC_except_table25
+ GCC_except_table27
+ GCC_except_table49
+ GCC_except_table61
+ GCC_except_table67
+ GCC_except_table88
+ GCC_except_table90
+ GCC_except_table93
+ NLContextualEmbeddingSignpostHandle.cold.1
+ NLContextualEmbeddingSignpostHandle.log_handle
+ NLContextualEmbeddingSignpostHandle.onceToken
+ _NLContextualEmbeddingSignpostHandle
+ _OBJC_$_PROP_LIST_NLE5Embedding.256
+ __61+[NLLanguageRecognizer(Preferences) _loadLexiconForLanguage:]_block_invoke.258
+ __65+[NLLanguageRecognizer(Preferences) _isWord:acceptableInLexicon:]_block_invoke.294
+ __ZZL30getSentencePieceModelLoadQueuevE5queue
+ __ZZL30getSentencePieceModelLoadQueuevE9onceToken
+ ___61+[NLE5Embedding embeddingModelWithModelPath:useANE:adapters:]_block_invoke
+ ___92+[NLLanguageRecognizer(Preferences) _isString:words:plausiblyInLanguage:increasedThreshold:]_block_invoke
+ ___NLContextualEmbeddingSignpostHandle_block_invoke
+ ____ZL30getSentencePieceModelLoadQueuev_block_invoke
+ ___block_descriptor_48_ea8_32s40r_e5_v8?0l
+ ___copy_helper_block_ea8_32s40r
+ ___destroy_helper_block_ea8_32s40r
+ __block_literal_global.268
+ __block_literal_global.272
+ __block_literal_global.274
+ __block_literal_global.276
+ __block_literal_global.278
+ __block_literal_global.282
+ __block_literal_global.284
+ __block_literal_global.286
+ __block_literal_global.400
+ __os_signpost_emit_with_name_impl
+ _objc_exception_rethrow
+ _objc_msgSend$_isString:words:plausiblyInLanguage:increasedThreshold:
+ _objc_msgSend$_sentenceEmbeddingVectorDataForString:error:
+ _objc_msgSend$_sentenceEmbeddingVectorForString:error:
+ _objc_terminate
+ _os_signpost_enabled
+ _os_signpost_id_generate
- +[NLLanguageRecognizer(Preferences) _isString:words:plausiblyInLanguage:]
- GCC_except_table100
- GCC_except_table102
- GCC_except_table105
- GCC_except_table108
- GCC_except_table47
- GCC_except_table53
- GCC_except_table60
- GCC_except_table89
- GCC_except_table99
- _OBJC_$_PROP_LIST_NLE5Embedding.265
- __61+[NLLanguageRecognizer(Preferences) _loadLexiconForLanguage:]_block_invoke.225
- __65+[NLLanguageRecognizer(Preferences) _isWord:acceptableInLexicon:]_block_invoke.261
- ___73+[NLLanguageRecognizer(Preferences) _isString:words:plausiblyInLanguage:]_block_invoke
- __block_literal_global.235
- __block_literal_global.239
- __block_literal_global.241
- __block_literal_global.243
- __block_literal_global.245
- __block_literal_global.247
- __block_literal_global.249
- __block_literal_global.251
- __block_literal_global.253
- __block_literal_global.398
- _objc_msgSend$_isString:words:plausiblyInLanguage:
- _objc_msgSend$now

```
