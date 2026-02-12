## CryptoTokenKit

> `/System/Library/Frameworks/CryptoTokenKit.framework/Versions/A/CryptoTokenKit`

```diff

-805.40.3.0.0
-  __TEXT.__text: 0x5ae58
-  __TEXT.__auth_stubs: 0x12b0
+805.60.5.0.0
+  __TEXT.__text: 0x5b960
+  __TEXT.__auth_stubs: 0x12f0
   __TEXT.__delay_helper: 0x1b4
-  __TEXT.__objc_methlist: 0x4678
-  __TEXT.__const: 0x6f9
+  __TEXT.__objc_methlist: 0x4698
+  __TEXT.__const: 0x711
   __TEXT.__oslogstring: 0x3703
-  __TEXT.__cstring: 0x3640
+  __TEXT.__cstring: 0x3650
   __TEXT.__gcc_except_tab: 0x15b4
-  __TEXT.__swift5_typeref: 0x248
-  __TEXT.__swift5_fieldmd: 0xfc
+  __TEXT.__swift5_typeref: 0x26a
+  __TEXT.__swift5_capture: 0x300
   __TEXT.__constg_swiftt: 0x2d4
-  __TEXT.__swift5_reflstr: 0x3f
   __TEXT.__swift5_builtin: 0x14
+  __TEXT.__swift5_reflstr: 0x3f
+  __TEXT.__swift5_fieldmd: 0xfc
   __TEXT.__swift5_proto: 0x28
   __TEXT.__swift5_types: 0x1c
-  __TEXT.__swift5_capture: 0x2e4
-  __TEXT.__unwind_info: 0x1940
-  __TEXT.__eh_frame: 0x6a0
+  __TEXT.__unwind_info: 0x1978
+  __TEXT.__eh_frame: 0x720
   __TEXT.__objc_classname: 0xbcf
-  __TEXT.__objc_methname: 0x918b
-  __TEXT.__objc_methtype: 0x2138
-  __TEXT.__objc_stubs: 0x6460
+  __TEXT.__objc_methname: 0x91bc
+  __TEXT.__objc_methtype: 0x215d
+  __TEXT.__objc_stubs: 0x64a0
   __DATA_CONST.__got: 0x710
   __DATA_CONST.__const: 0x4e0
   __DATA_CONST.__objc_classlist: 0x2f8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2188
+  __DATA_CONST.__objc_selrefs: 0x21a0
   __DATA_CONST.__objc_protorefs: 0x98
   __DATA_CONST.__objc_superrefs: 0x278
   __DATA_CONST.__objc_arraydata: 0x8
-  __AUTH_CONST.__auth_got: 0x968
-  __AUTH_CONST.__auth_ptr: 0x120
-  __AUTH_CONST.__const: 0x2680
+  __AUTH_CONST.__auth_got: 0x988
+  __AUTH_CONST.__auth_ptr: 0x140
+  __AUTH_CONST.__const: 0x26f8
   __AUTH_CONST.__cfstring: 0x2580
-  __AUTH_CONST.__objc_const: 0x87e0
+  __AUTH_CONST.__objc_const: 0x87e8
   __AUTH_CONST.__objc_intobj: 0x288
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x478

   __DATA.__objc_ivar: 0x560
   __DATA.__data: 0xf00
   __DATA.__bss: 0x67d
-  __DATA.__common: 0x18
+  __DATA.__common: 0x28
   __DATA_DIRTY.__objc_data: 0x19a0
   __DATA_DIRTY.__bss: 0x2a8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 68DD567A-8B27-3A18-A9B2-EF9918B95D0E
-  Functions: 2239
-  Symbols:   5077
+  UUID: 8F5660D8-0697-31C9-943F-3D93D2172A19
+  Functions: 2256
+  Symbols:   5096
   CStrings:  0
 
Symbols:
+ -[TKSmartCardSlot escape:reply:]
+ -[TKSmartCardSlotEngine sendEscape:reply:]
+ GCC_except_table115
+ GCC_except_table144
+ GCC_except_table152
+ GCC_except_table163
+ GCC_except_table184
+ GCC_except_table189
+ GCC_except_table192
+ GCC_except_table96
+ _OUTLINED_FUNCTION_16
+ __30-[TKSmartCardSlotEngine reset]_block_invoke.220
+ __32-[TKSmartCardSlot makeSmartCard]_block_invoke.229
+ __34-[TKSmartCardSlotEngine terminate]_block_invoke.254
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke.330
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke.332
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke.334
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke.339
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke.339.cold.1
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke.340
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.331
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.331.cold.1
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.333
+ __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.333.cold.1
+ __37-[TKSmartCard transmitRequest:reply:]_block_invoke.363
+ __37-[TKSmartCardSlotEngine cardPresent:]_block_invoke.231
+ __37-[TKSmartCardSlotEngine cardPresent:]_block_invoke.234
+ __37-[TKSmartCardSlotEngine cardPresent:]_block_invoke.235
+ __37-[TKSmartCardSlotEngine setProtocol:]_block_invoke.224
+ __38-[TKSmartCardSlotEngine leaveSession:]_block_invoke.242
+ __39-[TKSmartCard releaseSessionWithReply:]_block_invoke.320
+ __39-[TKSmartCard releaseSessionWithReply:]_block_invoke.325
+ __39-[TKSmartCard releaseSessionWithReply:]_block_invoke_2.326
+ __43-[TKSmartCard sendIns:p1:p2:data:le:reply:]_block_invoke.409
+ __43-[TKSmartCardSessionEngine transmit:reply:]_block_invoke.421
+ __43-[TKSmartCardSessionEngine transmit:reply:]_block_invoke.424
+ __46-[TKSmartCardSlotEngine scheduleIdlePowerDown]_block_invoke.228
+ __52-[TKSmartCardSlot simulateCardReinsertionWithError:]_block_invoke.242
+ __55-[TKSmartCardSlot connectToEndpoint:synchronous:reply:]_block_invoke.219
+ __55-[TKSmartCardSlot connectToEndpoint:synchronous:reply:]_block_invoke.219.cold.1
+ __55-[TKSmartCardSlot connectToEndpoint:synchronous:reply:]_block_invoke.222
+ __55-[TKSmartCardSlot connectToEndpoint:synchronous:reply:]_block_invoke.222.cold.1
+ __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.240
+ __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.240.cold.1
+ __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.240.cold.2
+ __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.241
+ __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.241.cold.1
+ __72-[TKSmartCardSlotEngine reserveProtocols:reservationId:exclusive:reply:]_block_invoke.247
+ __85-[TKSmartCard transmitChunkedIns:p1:p2:data:fromOffset:realLe:chained:isCase4:reply:]_block_invoke.397
+ ___32-[TKSmartCardSlot escape:reply:]_block_invoke
+ __block_literal_global.219
+ __block_literal_global.222
+ __block_literal_global.228
+ __block_literal_global.232
+ __block_literal_global.233
+ __block_literal_global.237
+ __block_literal_global.256
+ __block_literal_global.328
+ __block_literal_global.337
+ __block_literal_global.358
+ __block_literal_global.373
+ __block_literal_global.378
+ __block_literal_global.380
+ __block_literal_global.420
+ __block_literal_global.423
+ __block_literal_global.428
+ __block_literal_global.456
+ __block_literal_global.941
+ __swift_FORCE_LOAD_$_swiftCryptoTokenKit
+ _objc_msgSend$engine:escape:
+ _objc_msgSend$sendEscape:reply:
+ _swift_allocBox
+ _swift_projectBox
+ _symbolic B0
+ _symbolic x
+ _symbolic xSgz_x_lXX
+ _symbolic x______pIegrzo_ s5ErrorP
+ block_copy_helper.1
+ block_descriptor.3
+ block_destroy_helper.2
- GCC_except_table113
- GCC_except_table142
- GCC_except_table151
- GCC_except_table161
- GCC_except_table182
- GCC_except_table187
- GCC_except_table190
- GCC_except_table94
- __30-[TKSmartCardSlotEngine reset]_block_invoke.218
- __32-[TKSmartCardSlot makeSmartCard]_block_invoke.227
- __34-[TKSmartCardSlotEngine terminate]_block_invoke.252
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.327
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.329
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.331
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.336
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.336.cold.1
- __37-[TKSmartCard querySessionWithReply:]_block_invoke.337
- __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.328
- __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.328.cold.1
- __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.330
- __37-[TKSmartCard querySessionWithReply:]_block_invoke_2.330.cold.1
- __37-[TKSmartCard transmitRequest:reply:]_block_invoke.360
- __37-[TKSmartCardSlotEngine cardPresent:]_block_invoke.229
- __37-[TKSmartCardSlotEngine cardPresent:]_block_invoke.232
- __37-[TKSmartCardSlotEngine cardPresent:]_block_invoke.233
- __37-[TKSmartCardSlotEngine setProtocol:]_block_invoke.222
- __38-[TKSmartCardSlotEngine leaveSession:]_block_invoke.240
- __39-[TKSmartCard releaseSessionWithReply:]_block_invoke.317
- __39-[TKSmartCard releaseSessionWithReply:]_block_invoke.322
- __39-[TKSmartCard releaseSessionWithReply:]_block_invoke_2.323
- __43-[TKSmartCard sendIns:p1:p2:data:le:reply:]_block_invoke.406
- __43-[TKSmartCardSessionEngine transmit:reply:]_block_invoke.419
- __43-[TKSmartCardSessionEngine transmit:reply:]_block_invoke.422
- __46-[TKSmartCardSlotEngine scheduleIdlePowerDown]_block_invoke.226
- __52-[TKSmartCardSlot simulateCardReinsertionWithError:]_block_invoke.240
- __55-[TKSmartCardSlot connectToEndpoint:synchronous:reply:]_block_invoke.217
- __55-[TKSmartCardSlot connectToEndpoint:synchronous:reply:]_block_invoke.217.cold.1
- __55-[TKSmartCardSlot connectToEndpoint:synchronous:reply:]_block_invoke.218
- __55-[TKSmartCardSlot connectToEndpoint:synchronous:reply:]_block_invoke.218.cold.1
- __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.238
- __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.238.cold.1
- __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.238.cold.2
- __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.239
- __58-[TKSmartCardSlotEngine connectCardSessionWithParameters:]_block_invoke.239.cold.1
- __72-[TKSmartCardSlotEngine reserveProtocols:reservationId:exclusive:reply:]_block_invoke.245
- __85-[TKSmartCard transmitChunkedIns:p1:p2:data:fromOffset:realLe:chained:isCase4:reply:]_block_invoke.394
- __block_literal_global.217
- __block_literal_global.220
- __block_literal_global.224
- __block_literal_global.230
- __block_literal_global.231
- __block_literal_global.235
- __block_literal_global.254
- __block_literal_global.325
- __block_literal_global.334
- __block_literal_global.370
- __block_literal_global.375
- __block_literal_global.377
- __block_literal_global.418
- __block_literal_global.421
- __block_literal_global.424
- __block_literal_global.454
- __block_literal_global.938

```
