## Hydra

> `/System/Library/PrivateFrameworks/Hydra.framework/Versions/C/Hydra`

```diff

-5.1.12.0.0
-  __TEXT.__text: 0xbbec
+5.1.14.0.0
+  __TEXT.__text: 0xbfc8
   __TEXT.__auth_stubs: 0x390
-  __TEXT.__objc_methlist: 0x125c
-  __TEXT.__gcc_except_tab: 0xf9c
-  __TEXT.__cstring: 0x9e0
+  __TEXT.__objc_methlist: 0x12b4
+  __TEXT.__gcc_except_tab: 0xffc
+  __TEXT.__cstring: 0x9e9
   __TEXT.__const: 0x1d0
   __TEXT.__oslogstring: 0x4a
-  __TEXT.__unwind_info: 0x698
+  __TEXT.__unwind_info: 0x6d8
   __TEXT.__objc_classname: 0x16e
-  __TEXT.__objc_methname: 0x2a44
-  __TEXT.__objc_methtype: 0xc7d
-  __TEXT.__objc_stubs: 0x2340
+  __TEXT.__objc_methname: 0x2b17
+  __TEXT.__objc_methtype: 0xc92
+  __TEXT.__objc_stubs: 0x2380
   __DATA_CONST.__got: 0x1a8
   __DATA_CONST.__const: 0x40
   __DATA_CONST.__objc_classlist: 0x78
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xcf8
+  __DATA_CONST.__objc_selrefs: 0xd30
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x70
   __DATA_CONST.__objc_arraydata: 0x8
   __AUTH_CONST.__auth_got: 0x1d8
-  __AUTH_CONST.__const: 0x3f0
+  __AUTH_CONST.__const: 0x420
   __AUTH_CONST.__cfstring: 0x12c0
-  __AUTH_CONST.__objc_const: 0x2618
+  __AUTH_CONST.__objc_const: 0x2650
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x4b0
-  __DATA.__objc_ivar: 0x204
+  __DATA.__objc_ivar: 0x208
   __DATA.__data: 0x248
   __DATA.__bss: 0x24
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A4A7DE25-F716-3489-829E-5A12791F42A9
-  Functions: 392
-  Symbols:   1227
+  UUID: 5134DE09-B4DE-3E6A-8688-BFD817AA27D6
+  Functions: 399
+  Symbols:   1243
   CStrings:  0
 
Symbols:
+ -[HYDRenderer getHorizontalCameraOffset]
+ -[HYDRenderer loadAssets:withParams:]
+ -[HYDRenderer loadAssets:withParams:].cold.1
+ -[HYDRenderer loadAssetsAsync:withParams:complete:]
+ -[HYDRenderer setHorizontalCameraOffset:]
+ -[HYDRenderingServiceProxy horizontalOffset]
+ -[HYDRenderingServiceProxy setHorizontalOffset:]
+ GCC_except_table29
+ GCC_except_table38
+ GCC_except_table46
+ GCC_except_table52
+ GCC_except_table54
+ GCC_except_table55
+ GCC_except_table56
+ GCC_except_table67
+ GCC_except_table69
+ GCC_except_table70
+ GCC_except_table75
+ GCC_except_table78
+ OBJC_IVAR_$_HYDRenderingServiceProxy._horizontalOffset
+ __105-[HYDRenderingServiceProxy renderFrame:camera:renderParams:viewSize:secondary:progressive:renderingDone:]_block_invoke.176
+ ___48-[HYDRenderingServiceProxy setHorizontalOffset:]_block_invoke
+ ___51-[HYDRenderer loadAssetsAsync:withParams:complete:]_block_invoke
+ ___block_descriptor_40_ea8_32r_e8_v16?0d8l
+ __block_literal_global.101
+ __block_literal_global.106
+ __block_literal_global.111
+ __block_literal_global.95
+ _objc_msgSend$horizontalOffset
+ _objc_msgSend$loadAssets:withParams:
+ _objc_msgSend$loadAssetsAsync:withParams:complete:
+ _objc_msgSend$setHorizontalCameraOffset:withReply:
+ _objc_msgSend$setHorizontalOffset:
- -[HYDRenderer loadAssets:limitFileSizeTo:].cold.1
- GCC_except_table33
- GCC_except_table34
- GCC_except_table40
- GCC_except_table58
- GCC_except_table59
- GCC_except_table74
- __105-[HYDRenderingServiceProxy renderFrame:camera:renderParams:viewSize:secondary:progressive:renderingDone:]_block_invoke.171
- ___56-[HYDRenderer loadAssetsAsync:limitFileSizeTo:complete:]_block_invoke
- __block_literal_global.104
- __block_literal_global.109
- __block_literal_global.93
- __block_literal_global.99
- _objc_msgSend$loadAssets:limitFileSizeTo:
- _objc_msgSend$loadAssetsAsync:limitFileSizeTo:complete:
- _objc_msgSend$loadStageAsync:limitFileSizeTo:completeCallback:

```
