## FrontBoardServices

> `/System/Library/PrivateFrameworks/FrontBoardServices.framework/Versions/A/FrontBoardServices`

```diff

-1000.0.0.0.0
-  __TEXT.__text: 0xa2678
+1000.1.4.0.0
+  __TEXT.__text: 0xa3070
   __TEXT.__auth_stubs: 0xec0
-  __TEXT.__objc_methlist: 0x8458
+  __TEXT.__objc_methlist: 0x8480
   __TEXT.__const: 0x240
-  __TEXT.__cstring: 0xa959
-  __TEXT.__oslogstring: 0x364e
-  __TEXT.__gcc_except_tab: 0x1ee8
-  __TEXT.__unwind_info: 0x2890
+  __TEXT.__cstring: 0xa96c
+  __TEXT.__oslogstring: 0x3767
+  __TEXT.__gcc_except_tab: 0x1f18
+  __TEXT.__unwind_info: 0x28b0
   __TEXT.__objc_classname: 0x13ff
-  __TEXT.__objc_methname: 0xfcf0
-  __TEXT.__objc_methtype: 0x3580
-  __TEXT.__objc_stubs: 0xa640
+  __TEXT.__objc_methname: 0xfd3b
+  __TEXT.__objc_methtype: 0x358e
+  __TEXT.__objc_stubs: 0xa660
   __DATA_CONST.__got: 0x6e8
   __DATA_CONST.__const: 0xc60
   __DATA_CONST.__objc_classlist: 0x488
   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x220
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3b68
+  __DATA_CONST.__objc_selrefs: 0x3b78
   __DATA_CONST.__objc_protorefs: 0x70
   __DATA_CONST.__objc_superrefs: 0x318
   __AUTH_CONST.__auth_got: 0x770
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x2e60
-  __AUTH_CONST.__cfstring: 0x9ae0
-  __AUTH_CONST.__objc_const: 0xfec0
+  __AUTH_CONST.__const: 0x2ec0
+  __AUTH_CONST.__cfstring: 0x9b00
+  __AUTH_CONST.__objc_const: 0xfeb8
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH.__objc_data: 0xd20
   __DATA.__objc_ivar: 0xa58

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 433AEB08-B764-3873-9BF3-E3481C3C239B
-  Functions: 4096
-  Symbols:   8826
+  UUID: 957B89EC-5FAD-314C-A7A5-AB91D8C3A62B
+  Functions: 4103
+  Symbols:   8838
   CStrings:  0
 
Symbols:
+ -[FBSOrientationObserver _getAndSetFreshestUpdateGivenUpdate:forced:]
+ -[FBSOrientationObserver _lock_getAndSetFreshestUpdateGivenUpdate:forced:]
+ -[FBSOrientationObserverClient _connectionInterrupted:]
+ -[FBSOrientationObserverClient _server:registerOrientationInterest:]
+ -[FBSSystemService _initWithEndpoint:]
+ -[FBSSystemService initWithEndpoint:].cold.1
+ -[FBSSystemService initWithEndpoint:].cold.2
+ GCC_except_table24
+ ___58-[FBSOrientationObserver handleOrientationResetForClient:]_block_invoke
+ ___68-[FBSOrientationObserverClient _server:registerOrientationInterest:]_block_invoke
+ ___block_descriptor_40_e8_32w_e42_v24?0"FBSOrientationUpdate"8"NSError"16l
+ ___block_descriptor_40_e8_32w_e5_v8?0l
+ ___block_descriptor_48_e8_32bs40w_e30_v16?0"FBSOrientationUpdate"8l
+ ___block_descriptor_48_e8_32s40w_e5_v8?0l
+ ___copy_helper_block_e8_32s40w
+ __block_literal_global.64
+ _objc_msgSend$_connectionInterrupted:
+ _objc_msgSend$_getAndSetFreshestUpdateGivenUpdate:forced:
+ _objc_msgSend$_lock_getAndSetFreshestUpdateGivenUpdate:forced:
+ _objc_msgSend$_server:registerOrientationInterest:
- -[FBSOrientationObserver _getAndSetFreshestUpdateGivenUpdate:]
- -[FBSOrientationObserver _lock_getAndSetFreshestUpdateGivenUpdate:]
- ___60-[FBSOrientationObserverClient registerOrientationInterest:]_block_invoke
- ___block_descriptor_40_e8_32s_e42_v24?0"FBSOrientationUpdate"8"NSError"16l
- ___block_descriptor_48_e8_32s40bs_e30_v16?0"FBSOrientationUpdate"8l
- __block_literal_global.50
- _objc_msgSend$_getAndSetFreshestUpdateGivenUpdate:
- _objc_msgSend$_lock_getAndSetFreshestUpdateGivenUpdate:
- _objc_msgSend$initWithEndpoint:

```
