## Translation

> `/System/Library/Frameworks/Translation.framework/Versions/A/Translation`

```diff

-355.3.0.0.0
-  __TEXT.__text: 0x55d08
+355.5.2.0.0
+  __TEXT.__text: 0x55ef4
   __TEXT.__auth_stubs: 0xec0
-  __TEXT.__objc_methlist: 0x53d8
+  __TEXT.__objc_methlist: 0x53e8
   __TEXT.__const: 0xa78
-  __TEXT.__cstring: 0x2f9e
+  __TEXT.__cstring: 0x304e
   __TEXT.__oslogstring: 0x4aa6
   __TEXT.__gcc_except_tab: 0xb5c
   __TEXT.__ustring: 0x90

   __TEXT.__unwind_info: 0x18d8
   __TEXT.__eh_frame: 0x780
   __TEXT.__objc_classname: 0xb36
-  __TEXT.__objc_methname: 0xb2a6
-  __TEXT.__objc_methtype: 0x1c3a
-  __TEXT.__objc_stubs: 0x6560
+  __TEXT.__objc_methname: 0xb339
+  __TEXT.__objc_methtype: 0x1c58
+  __TEXT.__objc_stubs: 0x65a0
   __DATA_CONST.__got: 0x500
   __DATA_CONST.__const: 0x5f0
   __DATA_CONST.__objc_classlist: 0x2c8
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x24c8
+  __DATA_CONST.__objc_selrefs: 0x24d0
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x268
   __DATA_CONST.__objc_arraydata: 0xf0
   __AUTH_CONST.__auth_got: 0x770
   __AUTH_CONST.__auth_ptr: 0x288
   __AUTH_CONST.__const: 0x2788
-  __AUTH_CONST.__cfstring: 0x34c0
-  __AUTH_CONST.__objc_const: 0xaa40
+  __AUTH_CONST.__cfstring: 0x34e0
+  __AUTH_CONST.__objc_const: 0xaa70
   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x11c8
   __AUTH.__data: 0x458
-  __DATA.__objc_ivar: 0x7e0
+  __DATA.__objc_ivar: 0x7e4
   __DATA.__data: 0xa30
   __DATA.__bss: 0xa00
   __DATA.__common: 0x48

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 4BC452B4-A252-37F0-ACEC-D121A0C30888
-  Functions: 2551
-  Symbols:   5126
+  UUID: 08D87756-7D7E-3E70-8769-35E380B82B30
+  Functions: 2553
+  Symbols:   5131
   CStrings:  0
 
Symbols:
+ -[_LTTranslationSpan codePointsRange]
+ -[_LTTranslationSpan codeUnitsRange]
+ -[_LTTranslationSpan initWithIdentifier:codePointsRange:codeUnitsRange:]
+ -[_LTTranslationSpan initWithIdentifier:codePointsRange:codeUnitsRange:shouldTranslate:metaInfoData:]
+ OBJC_IVAR_$__LTTranslationSpan._codePointsRange
+ OBJC_IVAR_$__LTTranslationSpan._codeUnitsRange
+ __45-[_LTTranslationParagraph splitIntoSentences]_block_invoke.28
+ __45-[_LTTranslationParagraph splitIntoSentences]_block_invoke_2.cold.2
+ ___block_descriptor_48_e8_32s40s_e41_v40?0"NSDictionary"8{_NSRange=QQ}16^B32l
+ ___block_descriptor_64_e8_32s40s_e45_v32?0"NSString"8"_LTTranslationSpan"16^B24l
+ _objc_msgSend$codePointsRange
+ _objc_msgSend$codeUnitsRange
+ _objc_msgSend$initWithIdentifier:codePointsRange:codeUnitsRange:
+ _objc_msgSend$initWithIdentifier:codePointsRange:codeUnitsRange:shouldTranslate:metaInfoData:
+ _objc_msgSend$lt_codePointsRangeFromCodeUnitsRange:
- -[_LTTranslationSpan initWithIdentifier:range:]
- -[_LTTranslationSpan initWithIdentifier:range:shouldTranslate:metaInfoData:]
- -[_LTTranslationSpan range]
- OBJC_IVAR_$__LTTranslationSpan._range
- __45-[_LTTranslationParagraph splitIntoSentences]_block_invoke.29
- ___block_descriptor_40_e8_32s_e41_v40?0"NSDictionary"8{_NSRange=QQ}16^B32l
- ___block_descriptor_56_e8_32s_e45_v32?0"NSString"8"_LTTranslationSpan"16^B24l
- _objc_msgSend$initWithIdentifier:range:
- _objc_msgSend$initWithIdentifier:range:shouldTranslate:metaInfoData:
- _objc_msgSend$range

```
