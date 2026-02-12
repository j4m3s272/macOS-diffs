## MPSNDArray

> `/System/Library/Frameworks/MetalPerformanceShaders.framework/Versions/A/Frameworks/MPSNDArray.framework/Versions/A/MPSNDArray`

```diff

-129.1.5.0.0
-  __TEXT.__text: 0x108e58
+129.2.0.0.0
+  __TEXT.__text: 0x1093c8
   __TEXT.__auth_stubs: 0xa40
-  __TEXT.__objc_methlist: 0x6a84
+  __TEXT.__objc_methlist: 0x6aac
   __TEXT.__const: 0x83bc8
-  __TEXT.__gcc_except_tab: 0x3e80
-  __TEXT.__cstring: 0xef80
+  __TEXT.__gcc_except_tab: 0x3ef8
+  __TEXT.__cstring: 0xf0c0
   __TEXT.__unwind_info: 0x18a8
   __TEXT.__eh_frame: 0x68
   __TEXT.__objc_classname: 0x1c59
-  __TEXT.__objc_methname: 0x6c77
-  __TEXT.__objc_methtype: 0x1ea9
-  __TEXT.__objc_stubs: 0x33e0
+  __TEXT.__objc_methname: 0x6ce6
+  __TEXT.__objc_methtype: 0x1ec3
+  __TEXT.__objc_stubs: 0x3400
   __DATA_CONST.__got: 0x2f0
   __DATA_CONST.__const: 0xec90
   __DATA_CONST.__objc_classlist: 0x848
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1550
+  __DATA_CONST.__objc_selrefs: 0x1568
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x820
   __AUTH_CONST.__auth_got: 0x530
   __AUTH_CONST.__auth_ptr: 0x50
   __AUTH_CONST.__const: 0x3f60
-  __AUTH_CONST.__cfstring: 0x6be0
-  __AUTH_CONST.__objc_const: 0xe888
+  __AUTH_CONST.__cfstring: 0x6c00
+  __AUTH_CONST.__objc_const: 0xe8b8
   __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0x6a8
+  __DATA.__objc_ivar: 0x6ac
   __DATA.__data: 0x9c4
   __DATA.__bss: 0x5d8
   __DATA_DIRTY.__objc_data: 0x5280

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3166E394-54D7-3253-AF81-8673A7A35E44
-  Functions: 2251
-  Symbols:   5303
+  UUID: 2B1A2A36-F3B6-3B4E-BDC8-45175E603214
+  Functions: 2254
+  Symbols:   5307
   CStrings:  0
 
Symbols:
+ -[MPSNDArrayQuantizedScaledDotProductAttention initWithDevice:kernelType:maskType:qQuantizationDescriptor:kQuantizationDescriptor:vQuantizationDescriptor:]
+ -[MPSNDArrayQuantizedScaledDotProductAttention initWithDevice:kernelType:maskType:qQuantizationDescriptor:kQuantizationDescriptor:vQuantizationDescriptor:sourceCount:]
+ -[MPSNDArrayScaledDotProductAttention initWithDevice:kernelType:maskType:]
+ -[MPSNDArrayScaledDotProductAttention initWithDevice:kernelType:maskType:sourceCount:]
+ -[MPSNDArrayScaledDotProductAttention maskType]
+ -[MPSNDArrayScaledDotProductAttention setMaskType:]
+ GCC_except_table30
+ GCC_except_table38
+ GCC_except_table53
+ GCC_except_table55
+ GCC_except_table62
+ GCC_except_table63
+ __block_literal_global.178
+ __block_literal_global.181
+ __block_literal_global.184
+ __block_literal_global.223
+ _objc_msgSend$initWithDevice:kernelType:maskType:qQuantizationDescriptor:kQuantizationDescriptor:vQuantizationDescriptor:
+ _objc_msgSend$initWithDevice:kernelType:maskType:qQuantizationDescriptor:kQuantizationDescriptor:vQuantizationDescriptor:sourceCount:
+ _objc_msgSend$initWithDevice:kernelType:maskType:sourceCount:
+ _objc_msgSend$maskType
- -[MPSNDArrayQuantizedScaledDotProductAttention initWithDevice:kernelType:qQuantizationDescriptor:kQuantizationDescriptor:vQuantizationDescriptor:]
- -[MPSNDArrayQuantizedScaledDotProductAttention initWithDevice:kernelType:qQuantizationDescriptor:kQuantizationDescriptor:vQuantizationDescriptor:sourceCount:]
- -[MPSNDArrayScaledDotProductAttention initWithDevice:kernelType:sourceCount:]
- GCC_except_table29
- GCC_except_table50
- __block_literal_global.170
- __block_literal_global.173
- __block_literal_global.176
- __block_literal_global.215
- _objc_msgSend$initWithDevice:kernelType:qQuantizationDescriptor:kQuantizationDescriptor:vQuantizationDescriptor:
- _objc_msgSend$initWithDevice:kernelType:qQuantizationDescriptor:kQuantizationDescriptor:vQuantizationDescriptor:sourceCount:
- _objc_msgSend$initWithDevice:kernelType:sourceCount:

```
