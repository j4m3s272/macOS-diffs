## EmailCore

> `/System/Library/PrivateFrameworks/EmailCore.framework/Versions/A/EmailCore`

```diff

-3864.200.81.1.6
-  __TEXT.__text: 0x5a2e0
-  __TEXT.__auth_stubs: 0xe60
-  __TEXT.__objc_methlist: 0x4f40
-  __TEXT.__const: 0xe80
-  __TEXT.__gcc_except_tab: 0x6fcc
-  __TEXT.__cstring: 0x8538
-  __TEXT.__oslogstring: 0xcf9
+3864.300.41.1.7
+  __TEXT.__text: 0x5aa14
+  __TEXT.__auth_stubs: 0xe90
+  __TEXT.__objc_methlist: 0x5048
+  __TEXT.__const: 0xe90
+  __TEXT.__gcc_except_tab: 0x7044
+  __TEXT.__cstring: 0x8558
+  __TEXT.__oslogstring: 0x1010
   __TEXT.__ustring: 0x90
   __TEXT.__swift5_typeref: 0x52
   __TEXT.__swift5_reflstr: 0x13
   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_proto: 0x4
-  __TEXT.__unwind_info: 0x2860
-  __TEXT.__objc_classname: 0xcfc
-  __TEXT.__objc_methname: 0xaeac
-  __TEXT.__objc_methtype: 0x171b
-  __TEXT.__objc_stubs: 0x7680
+  __TEXT.__unwind_info: 0x2880
+  __TEXT.__objc_classname: 0xd27
+  __TEXT.__objc_methname: 0xb15a
+  __TEXT.__objc_methtype: 0x1751
+  __TEXT.__objc_stubs: 0x7800
   __DATA_CONST.__got: 0x6b0
   __DATA_CONST.__const: 0x1b80
-  __DATA_CONST.__objc_classlist: 0x328
+  __DATA_CONST.__objc_classlist: 0x330
   __DATA_CONST.__objc_catlist: 0x50
-  __DATA_CONST.__objc_protolist: 0x118
+  __DATA_CONST.__objc_protolist: 0x120
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2990
+  __DATA_CONST.__objc_selrefs: 0x2a10
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x278
+  __DATA_CONST.__objc_superrefs: 0x280
   __DATA_CONST.__objc_arraydata: 0x80
-  __AUTH_CONST.__auth_got: 0x740
+  __AUTH_CONST.__auth_got: 0x758
   __AUTH_CONST.__auth_ptr: 0x38
   __AUTH_CONST.__const: 0xf18
   __AUTH_CONST.__cfstring: 0x52a0
-  __AUTH_CONST.__objc_const: 0x9d18
+  __AUTH_CONST.__objc_const: 0x9fa8
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_intobj: 0x198
-  __AUTH.__objc_data: 0x1d8
+  __AUTH.__objc_data: 0x228
   __AUTH.__data: 0x60
-  __DATA.__objc_ivar: 0x4a4
-  __DATA.__data: 0xd3c
-  __DATA.__bss: 0x308
+  __DATA.__objc_ivar: 0x4bc
+  __DATA.__data: 0xd9c
+  __DATA.__bss: 0x318
   __DATA_DIRTY.__objc_data: 0x1dd8
   __DATA_DIRTY.__data: 0xb80
   __DATA_DIRTY.__bss: 0x2e0

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: B841AAC8-D41F-372D-A63B-BB95CDD20D1A
-  Functions: 1950
-  Symbols:   5727
+  UUID: BF892EA1-1444-33B5-BB4F-CB269FBAD815
+  Functions: 1967
+  Symbols:   5786
   CStrings:  0
 
Symbols:
+ +[ECMessageBodyHTMLParser signpostLog]
+ +[ECMessageBodyParsingUtils snippetFromHTMLBody:options:maxLength:preservingQuotedForwardedContent:priceFormattingThresholds:]
+ -[ECMessageBodyHTMLParser initWithHTML:withPriceFormattingThresholds:]
+ -[ECMessageBodyHTMLParser signpostID]
+ -[ECPriceFormattingThresholds bodyChildCountThreshold]
+ -[ECPriceFormattingThresholds initWithNodeDepthThreshold:bodyChildCountThreshold:]
+ -[ECPriceFormattingThresholds nodeDepthThreshold]
+ -[ECPriceFormattingThresholds setBodyChildCountThreshold:]
+ -[ECPriceFormattingThresholds setNodeDepthThreshold:]
+ -[_ECParsedHTMLNode collectDescendantsIntoArray:]
+ -[_ECParsedHTMLNode depth]
+ -[_ECParsedHTMLNode priceFormattingThresholds]
+ -[_ECParsedHTMLNode rootNode]
+ -[_ECParsedHTMLNode setDepth:]
+ -[_ECParsedHTMLNode setPriceFormattingThresholds:]
+ -[_ECParsedHTMLNode setRootNode:]
+ -[_ECParsedHTMLTag _bodyElementChildCount]
+ OBJC_IVAR_$_ECMessageBodyHTMLParser._priceFormattingThresholds
+ OBJC_IVAR_$_ECPriceFormattingThresholds._bodyChildCountThreshold
+ OBJC_IVAR_$_ECPriceFormattingThresholds._nodeDepthThreshold
+ OBJC_IVAR_$__ECParsedHTMLNode._depth
+ OBJC_IVAR_$__ECParsedHTMLNode._priceFormattingThresholds
+ OBJC_IVAR_$__ECParsedHTMLNode._rootNode
+ _OBJC_CLASS_$_ECPriceFormattingThresholds
+ _OBJC_METACLASS_$_ECPriceFormattingThresholds
+ __126+[ECMessageBodyParsingUtils snippetFromHTMLBody:options:maxLength:preservingQuotedForwardedContent:priceFormattingThresholds:]_block_invoke.3
+ __OBJC_$_CLASS_METHODS_ECMessageBodyHTMLParser
+ __OBJC_$_CLASS_PROP_LIST_ECMessageBodyHTMLParser
+ __OBJC_$_CLASS_PROP_LIST_EFSignpostable
+ __OBJC_$_INSTANCE_METHODS_ECPriceFormattingThresholds
+ __OBJC_$_INSTANCE_VARIABLES_ECPriceFormattingThresholds
+ __OBJC_$_PROP_LIST_ECMessageBodyHTMLParser
+ __OBJC_$_PROP_LIST_ECPriceFormattingThresholds
+ __OBJC_$_PROP_LIST_EFSignpostable
+ __OBJC_$_PROTOCOL_CLASS_METHODS_EFSignpostable
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_EFSignpostable
+ __OBJC_$_PROTOCOL_METHOD_TYPES_EFSignpostable
+ __OBJC_$_PROTOCOL_REFS_EFSignpostable
+ __OBJC_CLASS_PROTOCOLS_$_ECMessageBodyHTMLParser
+ __OBJC_CLASS_RO_$_ECPriceFormattingThresholds
+ __OBJC_LABEL_PROTOCOL_$_EFSignpostable
+ __OBJC_METACLASS_RO_$_ECPriceFormattingThresholds
+ __OBJC_PROTOCOL_$_EFSignpostable
+ ___126+[ECMessageBodyParsingUtils snippetFromHTMLBody:options:maxLength:preservingQuotedForwardedContent:priceFormattingThresholds:]_block_invoke
+ ___38+[ECMessageBodyHTMLParser signpostLog]_block_invoke
+ ___block_descriptor_49_ea8_32s40r_e39_v32?0"<ECMessageBodyElement>"8Q16^B24l
+ __os_signpost_emit_with_name_impl
+ _objc_msgSend$_bodyElementChildCount
+ _objc_msgSend$bodyChildCountThreshold
+ _objc_msgSend$collectDescendantsIntoArray:
+ _objc_msgSend$depth
+ _objc_msgSend$initWithHTML:withPriceFormattingThresholds:
+ _objc_msgSend$nodeDepthThreshold
+ _objc_msgSend$priceFormattingThresholds
+ _objc_msgSend$rootNode
+ _objc_msgSend$setDepth:
+ _objc_msgSend$setPriceFormattingThresholds:
+ _objc_msgSend$setRootNode:
+ _objc_msgSend$signpostID
+ _objc_msgSend$signpostLog
+ _objc_msgSend$snippetFromHTMLBody:options:maxLength:preservingQuotedForwardedContent:priceFormattingThresholds:
+ _os_signpost_enabled
+ _os_signpost_id_make_with_pointer
+ signpostLog.log
+ signpostLog.onceToken
- -[_ECParsedHTMLNode collectDescendanceIntoArray:]
- __100+[ECMessageBodyParsingUtils snippetFromHTMLBody:options:maxLength:preservingQuotedForwardedContent:]_block_invoke.3
- ___100+[ECMessageBodyParsingUtils snippetFromHTMLBody:options:maxLength:preservingQuotedForwardedContent:]_block_invoke
- ___block_descriptor_41_ea8_32s_e39_v32?0"<ECMessageBodyElement>"8Q16^B24l
- _objc_msgSend$collectDescendanceIntoArray:
- _objc_msgSend$initWithHTML:

```
