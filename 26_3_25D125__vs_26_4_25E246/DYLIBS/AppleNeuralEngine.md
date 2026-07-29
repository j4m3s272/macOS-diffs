## AppleNeuralEngine

> `/System/Library/PrivateFrameworks/AppleNeuralEngine.framework/Versions/A/AppleNeuralEngine`

```diff

-380.200.3.0.0
-  __TEXT.__text: 0x4b828
-  __TEXT.__auth_stubs: 0xa10
-  __TEXT.__objc_methlist: 0x260c
-  __TEXT.__const: 0x290
-  __TEXT.__oslogstring: 0x81be
-  __TEXT.__cstring: 0x2de3
-  __TEXT.__gcc_except_tab: 0x52d8
-  __TEXT.__unwind_info: 0x1108
+380.502.1.0.0
+  __TEXT.__text: 0x4af50
+  __TEXT.__auth_stubs: 0xa00
+  __TEXT.__objc_methlist: 0x263c
+  __TEXT.__const: 0x288
+  __TEXT.__oslogstring: 0x82ac
+  __TEXT.__cstring: 0x2e63
+  __TEXT.__gcc_except_tab: 0x525c
+  __TEXT.__unwind_info: 0x11a8
   __TEXT.__objc_classname: 0x2ef
-  __TEXT.__objc_methname: 0x5fa7
-  __TEXT.__objc_methtype: 0x24a8
-  __TEXT.__objc_stubs: 0x4480
+  __TEXT.__objc_methname: 0x5feb
+  __TEXT.__objc_methtype: 0x24ac
+  __TEXT.__objc_stubs: 0x44a0
   __DATA_CONST.__got: 0x2a0
   __DATA_CONST.__const: 0x180
   __DATA_CONST.__objc_classlist: 0x110
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1658
+  __DATA_CONST.__objc_selrefs: 0x1670
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0xc8
   __DATA_CONST.__objc_arraydata: 0x118
-  __AUTH_CONST.__auth_got: 0x520
+  __AUTH_CONST.__auth_got: 0x518
   __AUTH_CONST.__auth_ptr: 0x30
-  __AUTH_CONST.__const: 0x9d0
-  __AUTH_CONST.__cfstring: 0x3780
+  __AUTH_CONST.__const: 0xa30
+  __AUTH_CONST.__cfstring: 0x3aa0
   __AUTH_CONST.__objc_const: 0x3658
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_intobj: 0x30

   __AUTH.__objc_data: 0x50
   __DATA.__objc_ivar: 0x200
   __DATA.__data: 0x3c0
-  __DATA.__bss: 0x158
+  __DATA.__bss: 0x160
   __DATA_DIRTY.__objc_data: 0xa50
   __DATA_DIRTY.__data: 0x10
   __DATA_DIRTY.__bss: 0xf8

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsandbox.1.dylib
-  UUID: E000D745-83E1-301F-B7D3-F50A68D134A9
-  Functions: 1451
-  Symbols:   3163
+  UUID: 342FCCB6-AE2A-3DBA-91A1-44B2D3E5A82D
+  Functions: 1471
+  Symbols:   3211
   CStrings:  0
 
Symbols:
+ +[_ANEDataReporter reportTelemetryToCoreAnalytics:payload:]
+ +[_ANEDeviceInfo aneSubTypeAndVariant]
+ +[_ANEDeviceInfo aneSubTypeAndVariant].cold.1
+ +[_ANEDeviceInfo aneSubTypeAndVariant].cold.2
+ +[_ANEStrings mlirExtension]
+ -[_ANEVirtualClient aneSubTypeAndVariant]
+ GCC_except_table121
+ GCC_except_table128
+ GCC_except_table25
+ GCC_except_table36
+ GCC_except_table45
+ GCC_except_table54
+ GCC_except_table60
+ GCC_except_table66
+ GCC_except_table71
+ GCC_except_table80
+ GCC_except_table96
+ GCC_except_table98
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _OUTLINED_FUNCTION_36
+ __38+[_ANEDeviceInfo aneSubTypeAndVariant]_block_invoke.cold.1
+ __42+[_ANEDeviceInfo aneSubTypeProductVariant]_block_invoke.141
+ __ZNKSt9type_infoeqB9nqe210106ERKS_
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B9nqe210106ILi0EEEPKc
+ __ZNSt3__119__shared_weak_count16__release_sharedB9nqe210106Ev
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZZ38+[_ANEDeviceInfo aneSubTypeAndVariant]E10aneArchStr
+ ___38+[_ANEDeviceInfo aneSubTypeAndVariant]_block_invoke
+ ___59+[_ANEDataReporter reportTelemetryToCoreAnalytics:payload:]_block_invoke
+ ___block_descriptor_48_e8_32s40s_e19_"NSDictionary"8?0l
+ ___block_descriptor_48_ea8_32s_e8_v16?0q8l
+ ___copy_helper_block_e8_32s40s
+ ___destroy_helper_block_e8_32s40s
+ __block_literal_global.140
+ __block_literal_global.143
+ __block_literal_global.148
+ __block_literal_global.234
+ __block_literal_global.239
+ __block_literal_global.250
+ __block_literal_global.264
+ __block_literal_global.269
+ _objc_msgSend$aneSubTypeAndVariant
+ _objc_msgSend$stringWithString:
- GCC_except_table103
- GCC_except_table120
- GCC_except_table127
- GCC_except_table24
- GCC_except_table28
- GCC_except_table29
- GCC_except_table30
- GCC_except_table57
- GCC_except_table64
- GCC_except_table69
- GCC_except_table75
- GCC_except_table97
- __42+[_ANEDeviceInfo aneSubTypeProductVariant]_block_invoke.68
- __ZNKSt9type_infoeqB8ne200100ERKS_
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B8ne200100ILi0EEEPKc
- __ZNSt3__119__shared_weak_count16__release_sharedB8ne200100Ev
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __block_literal_global.231
- __block_literal_global.236
- __block_literal_global.247
- __block_literal_global.261
- __block_literal_global.266
- __block_literal_global.67
- __block_literal_global.70
- __block_literal_global.75
- _objc_msgSend$stringByAppendingString:
- _objc_retainAutoreleaseReturnValue

```
