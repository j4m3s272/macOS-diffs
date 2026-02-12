## EmbeddingService

> `/System/Library/PrivateFrameworks/EmbeddingService.framework/Versions/A/EmbeddingService`

```diff

-2393.405.0.0.0
-  __TEXT.__text: 0x19b4
-  __TEXT.__auth_stubs: 0x1b0
+3505.14.1.0.0
+  __TEXT.__text: 0x1d8c
+  __TEXT.__auth_stubs: 0x260
   __TEXT.__delay_helper: 0xc8
-  __TEXT.__objc_methlist: 0x2b4
+  __TEXT.__objc_methlist: 0x2cc
   __TEXT.__const: 0x70
-  __TEXT.__cstring: 0x166
+  __TEXT.__cstring: 0x169
   __TEXT.__oslogstring: 0x197
-  __TEXT.__unwind_info: 0xc0
+  __TEXT.__unwind_info: 0xd0
   __TEXT.__objc_classname: 0x33
-  __TEXT.__objc_methname: 0x751
-  __TEXT.__objc_methtype: 0x150
-  __TEXT.__objc_stubs: 0x660
+  __TEXT.__objc_methname: 0x7fa
+  __TEXT.__objc_methtype: 0x18a
+  __TEXT.__objc_stubs: 0x700
   __DATA_CONST.__got: 0x60
   __DATA_CONST.__const: 0x40
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2c8
+  __DATA_CONST.__objc_selrefs: 0x2f0
   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__objc_arraydata: 0x18
-  __AUTH_CONST.__auth_got: 0xe0
+  __AUTH_CONST.__auth_got: 0x138
   __AUTH_CONST.__const: 0xe0
-  __AUTH_CONST.__cfstring: 0xe0
-  __AUTH_CONST.__objc_const: 0x498
+  __AUTH_CONST.__cfstring: 0x100
+  __AUTH_CONST.__objc_const: 0x4f8
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_floatobj: 0x10
-  __DATA.__objc_ivar: 0x20
-  __DATA.__data: 0xc4
+  __DATA.__objc_ivar: 0x2c
+  __DATA.__data: 0xc0
   __DATA.__bss: 0x10
   __DATA_DIRTY.__objc_data: 0xa0
+  __DATA_DIRTY.__data: 0x4
   __DATA_DIRTY.__bss: 0x28
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreML.framework/Versions/A/CoreML

   - /System/Library/PrivateFrameworks/CDMFoundation.framework/Versions/A/CDMFoundation
   - /System/Library/PrivateFrameworks/IntelligencePlatform.framework/Versions/A/IntelligencePlatform
   - /usr/lib/libSystem.B.dylib
+  - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 758C0D4E-EA98-3D86-9FB4-A161267BCFF5
-  Functions: 42
-  Symbols:   195
+  UUID: 8E2A8715-3D50-32FB-88D3-5DECDBD2A2FD
+  Functions: 44
+  Symbols:   216
   CStrings:  0
 
Symbols:
+ -[QUEmbeddingService icuRangeOfString:range:query:]
+ -[QUEmbeddingService rangeOfSubtoken:range:query:]
+ OBJC_IVAR_$_QUEmbeddingService._icuCollator
+ OBJC_IVAR_$_QUEmbeddingService._icuPatternBuffer
+ OBJC_IVAR_$_QUEmbeddingService._icuQueryBuffer
+ __48-[QUEmbeddingService loadWithCompletionHandler:]_block_invoke.100
+ __48-[QUEmbeddingService loadWithCompletionHandler:]_block_invoke.95
+ __61-[QUEmbeddingService getEmbeddingForQuery:completionHandler:]_block_invoke.104
+ ___block_descriptor_56_e8_32s40s48bs_e78_v24?0"SIRINLUEXTERNALSUBWORD_EMBEDDINGSubwordEmbeddingResponse"8"NSError"16l
+ ___copy_helper_block_e8_32s40s48b
+ ___destroy_helper_block_e8_32s40s48s
+ _free
+ _malloc_type_realloc
+ _objc_msgSend$getCharacters:range:
+ _objc_msgSend$icuRangeOfString:range:query:
+ _objc_msgSend$languageCode
+ _objc_msgSend$rangeOfString:options:range:
+ _objc_msgSend$rangeOfSubtoken:range:query:
+ _ucol_close
+ _ucol_open
+ _ucol_setAttribute
+ _usearch_close
+ _usearch_following
+ _usearch_getMatchedLength
+ _usearch_openFromCollator
+ _usearch_setAttribute
+ _usearch_setOffset
- __48-[QUEmbeddingService loadWithCompletionHandler:]_block_invoke.92
- __48-[QUEmbeddingService loadWithCompletionHandler:]_block_invoke.97
- __61-[QUEmbeddingService getEmbeddingForQuery:completionHandler:]_block_invoke.101
- ___block_descriptor_64_e8_32s40s48s56bs_e78_v24?0"SIRINLUEXTERNALSUBWORD_EMBEDDINGSubwordEmbeddingResponse"8"NSError"16l
- ___copy_helper_block_e8_32s40s48s56b
- ___destroy_helper_block_e8_32s40s48s56s

```
