## DeepVideoProcessingCore

> `/System/Library/PrivateFrameworks/DeepVideoProcessingCore.framework/Versions/A/DeepVideoProcessingCore`

```diff

-2.9.0.0.0
-  __TEXT.__text: 0x76c90
-  __TEXT.__auth_stubs: 0xd20
-  __TEXT.__objc_methlist: 0x5094
-  __TEXT.__const: 0x6b0
-  __TEXT.__cstring: 0x6004
-  __TEXT.__oslogstring: 0x3340
-  __TEXT.__gcc_except_tab: 0x2dc
-  __TEXT.__unwind_info: 0x1290
+2.10.0.0.0
+  __TEXT.__text: 0x72b84
+  __TEXT.__auth_stubs: 0xd10
+  __TEXT.__objc_methlist: 0x50b4
+  __TEXT.__const: 0x6a0
+  __TEXT.__cstring: 0x653e
+  __TEXT.__oslogstring: 0x33ab
+  __TEXT.__gcc_except_tab: 0x2e0
+  __TEXT.__unwind_info: 0x12e0
   __TEXT.__objc_classname: 0x6cb
-  __TEXT.__objc_methname: 0x13c2b
-  __TEXT.__objc_methtype: 0x77a0
-  __TEXT.__objc_stubs: 0x7760
+  __TEXT.__objc_methname: 0x13c81
+  __TEXT.__objc_methtype: 0x77ae
+  __TEXT.__objc_stubs: 0x77e0
   __DATA_CONST.__got: 0x388
   __DATA_CONST.__const: 0x68
   __DATA_CONST.__objc_classlist: 0x280
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x29c8
+  __DATA_CONST.__objc_selrefs: 0x29d8
   __DATA_CONST.__objc_superrefs: 0x258
   __DATA_CONST.__objc_arraydata: 0x60
-  __AUTH_CONST.__auth_got: 0x6a8
+  __AUTH_CONST.__auth_got: 0x6a0
   __AUTH_CONST.__auth_ptr: 0x20
   __AUTH_CONST.__const: 0x420
-  __AUTH_CONST.__cfstring: 0x30e0
-  __AUTH_CONST.__objc_const: 0x111a8
+  __AUTH_CONST.__cfstring: 0x3220
+  __AUTH_CONST.__objc_const: 0x11208
   __AUTH_CONST.__objc_intobj: 0x180
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0x1900
-  __DATA.__objc_ivar: 0x1500
+  __DATA.__objc_ivar: 0x150c
   __DATA.__data: 0x260
   __DATA.__bss: 0x8
   __DATA.__common: 0x10

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 4501FBE4-7F77-3200-A63E-82953133946F
-  Functions: 2505
-  Symbols:   5912
+  UUID: 275CE9EE-1613-3C01-9D3A-660CF7EB0F84
+  Functions: 2564
+  Symbols:   5990
   CStrings:  0
 
Symbols:
+ -[FRCProcessor processWithFrameRateParams:error:].cold.2
+ -[ImageProcessor preserveCMAttachmentFirstFrame:secondFrame:]
+ -[ImageProcessor restoreCMAttachmentToFirstFrame:secondFrame:]
+ -[VSRProcessor matchScaledBufferResolution:scaleFactor:]
+ OBJC_IVAR_$_ImageProcessor._anchorFrameCMAttachment
+ OBJC_IVAR_$_ImageProcessor._isFullRange
+ OBJC_IVAR_$_VSRProcessor._scaleFactor
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_40
+ __71+[VSRProcessor downloadMobileAssetWithInputType:withCompletionHandler:]_block_invoke.237
+ _objc_msgSend$bufferHeight
+ _objc_msgSend$bufferWidth
+ _objc_msgSend$matchScaledBufferResolution:scaleFactor:
+ _objc_msgSend$restoreCMAttachmentToFirstFrame:secondFrame:
- __71+[VSRProcessor downloadMobileAssetWithInputType:withCompletionHandler:]_block_invoke.225
- _objc_retainAutoreleaseReturnValue

```
