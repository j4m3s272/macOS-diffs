## TypistFramework

> `/System/Library/PrivateFrameworks/TypistFramework.framework/Versions/A/TypistFramework`

```diff

-471.0.0.0.0
-  __TEXT.__text: 0x11420
+474.0.0.0.0
+  __TEXT.__text: 0x12748
   __TEXT.__auth_stubs: 0x810
-  __TEXT.__objc_methlist: 0x12f4
+  __TEXT.__objc_methlist: 0x13c4
   __TEXT.__const: 0x1c2
-  __TEXT.__gcc_except_tab: 0x168
-  __TEXT.__cstring: 0x2b82
-  __TEXT.__ustring: 0x972
+  __TEXT.__gcc_except_tab: 0x180
+  __TEXT.__cstring: 0x2a12
+  __TEXT.__ustring: 0xa18
   __TEXT.__oslogstring: 0xc
   __TEXT.__swift5_typeref: 0xaa
   __TEXT.__constg_swiftt: 0xb0

   __TEXT.__swift5_fieldmd: 0x94
   __TEXT.__swift5_proto: 0x4
   __TEXT.__swift5_types: 0x10
-  __TEXT.__unwind_info: 0x440
+  __TEXT.__unwind_info: 0x468
   __TEXT.__eh_frame: 0x48
-  __TEXT.__objc_classname: 0x2bb
-  __TEXT.__objc_methname: 0x3205
-  __TEXT.__objc_methtype: 0x7a6
+  __TEXT.__objc_classname: 0x2c7
+  __TEXT.__objc_methname: 0x32d0
+  __TEXT.__objc_methtype: 0x7b4
   __TEXT.__objc_stubs: 0x21a0
   __DATA_CONST.__got: 0x1e0
   __DATA_CONST.__const: 0xe8
-  __DATA_CONST.__objc_classlist: 0xa8
+  __DATA_CONST.__objc_classlist: 0xb0
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe30
+  __DATA_CONST.__objc_selrefs: 0xe68
   __DATA_CONST.__objc_classrefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x48
-  __DATA_CONST.__objc_arraydata: 0x1fa8
+  __DATA_CONST.__objc_superrefs: 0x50
+  __DATA_CONST.__objc_arraydata: 0x1fa0
   __AUTH_CONST.__auth_got: 0x418
   __AUTH_CONST.__auth_ptr: 0x68
-  __AUTH_CONST.__const: 0x788
-  __AUTH_CONST.__cfstring: 0x9c80
-  __AUTH_CONST.__objc_const: 0x20c0
+  __AUTH_CONST.__const: 0x7b8
+  __AUTH_CONST.__cfstring: 0x9b20
+  __AUTH_CONST.__objc_const: 0x2220
   __AUTH_CONST.__objc_doubleobj: 0x50
   __AUTH_CONST.__objc_intobj: 0x1308
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH.__objc_data: 0x548
+  __AUTH_CONST.__objc_arrayobj: 0x48
+  __AUTH.__objc_data: 0x598
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x124
+  __DATA.__objc_ivar: 0x134
   __DATA.__data: 0x1e0
   __DATA.__bss: 0x1b0
   __DATA_DIRTY.__objc_data: 0x168

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 49B924CC-8FE0-3E6F-8582-7C7039AE6CAA
-  Functions: 482
-  Symbols:   1272
+  UUID: E6ACC3BC-C0EB-34C8-AAE2-17EFC36A87F2
+  Functions: 500
+  Symbols:   1303
   CStrings:  0
 
Symbols:
+ +[TYUsagePair usagePairWithUsagePage:usage:]
+ -[TYRecapCommand initWithCommandType:eventStream:commandDescription:]
+ -[TYUsagePair description]
+ -[TYUsagePair initWithUsagePage:usage:]
+ -[TYUsagePair setUsage:]
+ -[TYUsagePair setUsagePage:]
+ -[TYUsagePair usagePage]
+ -[TYUsagePair usage]
+ -[TYUsagePairs _usagePairs]
+ -[TYUsagePairs addUsagePairs:]
+ -[TYUsagePairs eventStream]
+ -[TYUsagePairs setEventStream:]
+ -[TYUsagePairs set_usagePairs:]
+ -[TYUsagePairs usagePairs]
+ -[TypistHWKeyboard _usagePairsForText:]
+ -[TypistHWKeyboard generateEventStream:]
+ GCC_except_table28
+ OBJC_IVAR_$_TYUsagePair._usage
+ OBJC_IVAR_$_TYUsagePair._usagePage
+ OBJC_IVAR_$_TYUsagePairs.__usagePairs
+ OBJC_IVAR_$_TYUsagePairs._eventStream
+ _OBJC_CLASS_$_TYUsagePair
+ _OBJC_METACLASS_$_TYUsagePair
+ __70-[TypistHWKeyboard pressAndHoldKeys:forDuration:withValidation:after:]_block_invoke.277
+ __OBJC_$_CLASS_METHODS_TYUsagePair
+ __OBJC_$_INSTANCE_METHODS_TYUsagePair
+ __OBJC_$_INSTANCE_VARIABLES_TYUsagePair
+ __OBJC_$_PROP_LIST_TYUsagePair
+ __OBJC_CLASS_RO_$_TYUsagePair
+ __OBJC_METACLASS_RO_$_TYUsagePair
+ ___33-[TypistHWKeyboard pressKeycode:]_block_invoke
+ ___34-[TypistHWKeyboard pressKeycodes:]_block_invoke
+ ___39-[TypistHWKeyboard _usagePairsForText:]_block_invoke
+ ___block_descriptor_42_e8_32s_e34_v16?0"<RCPEventStreamComposer>"8l
+ ___block_descriptor_56_e8_32s40s_e34_v16?0"<RCPEventStreamComposer>"8l
+ ___block_descriptor_64_e8_32s40s48s56s_e34_v16?0"<RCPEventStreamComposer>"8l
+ ___block_descriptor_72_e8_32s40s48s56s64r_e34_v16?0"<RCPEventStreamComposer>"8l
+ ___copy_helper_block_e8_32s40s48s56s
+ ___copy_helper_block_e8_32s40s48s56s64r
+ ___destroy_helper_block_e8_32s40s48s56s
+ ___destroy_helper_block_e8_32s40s48s56s64r
+ __block_literal_global.282
+ __block_literal_global.477
+ __block_literal_global.491
+ __block_literal_global.493
+ __block_literal_global.678
+ _objc_msgSend$_usagePairs
+ _objc_msgSend$_usagePairsForText:
+ _objc_msgSend$addUsagePairs:
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$description
+ _objc_msgSend$generateEventStream:
+ _objc_msgSend$initWithUsagePage:usage:
+ _objc_msgSend$numberWithUnsignedChar:
+ _objc_msgSend$removeLastObject
+ _objc_msgSend$setUsage:
+ _objc_msgSend$set_usagePairs:
+ _objc_msgSend$usage
+ _objc_msgSend$usagePairWithUsagePage:usage:
- -[TypistHWKeyboard _subsequentKeyPressPairForCharacter:]
- GCC_except_table10
- __49-[TypistHWKeyboard(RecapSPIs) usagePairsForText:]_block_invoke.25
- ___44-[TypistHWKeyboard generateKeystrokeStream:]_block_invoke
- ___49-[TypistHWKeyboard(RecapSPIs) usagePairsForText:]_block_invoke
- ___block_descriptor_40_e8_32s_e25_v32?0"NSString"8Q16^B24l
- ___block_descriptor_48_e8_32r40r_e25_v32?0"NSString"8Q16^B24l
- ___block_descriptor_48_e8_32s40s_e34_v16?0"<RCPEventStreamComposer>"8l
- __block_literal_global.309
- __block_literal_global.504
- __block_literal_global.518
- __block_literal_global.520
- __block_literal_global.705
- _objc_msgSend$_generateKeystrokeStream:appendTypeInterval:
- _objc_msgSend$_subsequentKeyPressPairForCharacter:
- _objc_msgSend$_usagePages
- _objc_msgSend$_usages
- _objc_msgSend$arrayByExcludingObjectsInArray:
- _objc_msgSend$hasPrefix:
- _objc_msgSend$scanHexInt:
- _objc_msgSend$scannerWithString:
- _objc_msgSend$substringFromIndex:
- _objc_msgSend$unsignedIntegerValue
- _objc_msgSend$usagePages
- _objc_msgSend$usagePairsForText:
- _objc_msgSend$usages

```
