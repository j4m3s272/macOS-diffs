## Hydra

> `/System/Library/PrivateFrameworks/Hydra.framework/Versions/C/Hydra`

```diff

-5.1.15.0.0
-  __TEXT.__text: 0xbfc8
-  __TEXT.__auth_stubs: 0x390
-  __TEXT.__objc_methlist: 0x12b4
-  __TEXT.__gcc_except_tab: 0xffc
+5.1.16.0.0
+  __TEXT.__text: 0xc378
+  __TEXT.__auth_stubs: 0x380
+  __TEXT.__objc_methlist: 0x12a4
+  __TEXT.__gcc_except_tab: 0xff8
   __TEXT.__cstring: 0x9e9
-  __TEXT.__const: 0x1d0
+  __TEXT.__const: 0x1b8
   __TEXT.__oslogstring: 0x4a
-  __TEXT.__unwind_info: 0x6d8
+  __TEXT.__unwind_info: 0x708
   __TEXT.__objc_classname: 0x16e
-  __TEXT.__objc_methname: 0x2b17
+  __TEXT.__objc_methname: 0x2b34
   __TEXT.__objc_methtype: 0xc98
   __TEXT.__objc_stubs: 0x2380
   __DATA_CONST.__got: 0x1a8

   __DATA_CONST.__objc_classlist: 0x78
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd30
+  __DATA_CONST.__objc_selrefs: 0xd38
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x70
   __DATA_CONST.__objc_arraydata: 0x8
-  __AUTH_CONST.__auth_got: 0x1d8
+  __AUTH_CONST.__auth_got: 0x1d0
   __AUTH_CONST.__const: 0x420
   __AUTH_CONST.__cfstring: 0x12c0
-  __AUTH_CONST.__objc_const: 0x2650
+  __AUTH_CONST.__objc_const: 0x2648
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x4b0
   __DATA.__objc_ivar: 0x208

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 6CB9F918-614F-3745-AF93-95E3F225A9C3
-  Functions: 399
-  Symbols:   1243
+  UUID: 980E5DC9-34CC-3CFB-86FB-966DFC25A3D3
+  Functions: 402
+  Symbols:   1245
   CStrings:  0
 
Symbols:
+ -[HYDRenderer shutdownRenderer]
+ -[HYDRenderingServiceProxy shutdownServiceProxy]
+ _OUTLINED_FUNCTION_0
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ __105-[HYDRenderingServiceProxy renderFrame:camera:renderParams:viewSize:secondary:progressive:renderingDone:]_block_invoke.175
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIU8__strongP12HYDSceneNodeEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS8_m
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__16vectorIU8__strongP12HYDSceneNodeNS_9allocatorIS3_EEE16__destroy_vectorclB9nqe210106Ev
+ __ZNSt3__16vectorIU8__strongP12HYDSceneNodeNS_9allocatorIS3_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIU8__strongP12HYDSceneNodeNS_9allocatorIS3_EEE9push_backB9nqe210106ERU8__strongKS2_
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ __block_literal_global.100
+ __block_literal_global.105
+ __block_literal_global.110
+ __block_literal_global.94
+ _objc_msgSend$shutdownServiceProxy
- -[HYDRenderer shutdown]
- -[HYDRenderingServiceProxy shutdown]
- __105-[HYDRenderingServiceProxy renderFrame:camera:renderParams:viewSize:secondary:progressive:renderingDone:]_block_invoke.176
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIU8__strongP12HYDSceneNodeEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS8_m
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__16vectorIU8__strongP12HYDSceneNodeNS_9allocatorIS3_EEE16__destroy_vectorclB8ne200100Ev
- __ZNSt3__16vectorIU8__strongP12HYDSceneNodeNS_9allocatorIS3_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIU8__strongP12HYDSceneNodeNS_9allocatorIS3_EEE9push_backB8ne200100ERU8__strongKS2_
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- __block_literal_global.101
- __block_literal_global.106
- __block_literal_global.111
- __block_literal_global.95
- _objc_msgSend$shutdown
- _objc_retainAutoreleaseReturnValue

```
