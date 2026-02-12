## MediaPlayer

> `/System/iOSSupport/System/Library/Frameworks/MediaPlayer.framework/Versions/A/MediaPlayer`

```diff

-4025.140.1.0.0
-  __TEXT.__text: 0x215848
-  __TEXT.__auth_stubs: 0x3660
-  __TEXT.__objc_methlist: 0x21044
+4025.200.19.0.0
+  __TEXT.__text: 0x21578c
+  __TEXT.__auth_stubs: 0x3680
+  __TEXT.__objc_methlist: 0x210a4
   __TEXT.__const: 0x4090
-  __TEXT.__cstring: 0x29a35
+  __TEXT.__cstring: 0x29a25
   __TEXT.__oslogstring: 0xf500
   __TEXT.__gcc_except_tab: 0xab80
   __TEXT.__dlopen_cstrs: 0x25c

   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_types2: 0x4
-  __TEXT.__unwind_info: 0x9bc0
+  __TEXT.__unwind_info: 0x9bc8
   __TEXT.__eh_frame: 0x518
   __TEXT.__objc_classname: 0x4ae8
-  __TEXT.__objc_methname: 0x50097
+  __TEXT.__objc_methname: 0x501c5
   __TEXT.__objc_methtype: 0xac14
-  __TEXT.__objc_stubs: 0x268c0
-  __DATA_CONST.__got: 0x1d50
+  __TEXT.__objc_stubs: 0x266a0
+  __DATA_CONST.__got: 0x1d58
   __DATA_CONST.__const: 0xaa30
   __DATA_CONST.__objc_classlist: 0x1108
   __DATA_CONST.__objc_catlist: 0xa0
   __DATA_CONST.__objc_protolist: 0x360
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xfe20
+  __DATA_CONST.__objc_selrefs: 0xfe68
   __DATA_CONST.__objc_protorefs: 0xa8
   __DATA_CONST.__objc_superrefs: 0xba8
   __DATA_CONST.__objc_arraydata: 0x818
-  __AUTH_CONST.__auth_got: 0x1b48
+  __AUTH_CONST.__auth_got: 0x1b58
   __AUTH_CONST.__auth_ptr: 0x178
   __AUTH_CONST.__const: 0x47f0
-  __AUTH_CONST.__cfstring: 0x1fda0
-  __AUTH_CONST.__objc_const: 0x37b08
+  __AUTH_CONST.__cfstring: 0x1fd60
+  __AUTH_CONST.__objc_const: 0x37ba0
   __AUTH_CONST.__objc_intobj: 0x330
   __AUTH_CONST.__objc_arrayobj: 0xe70
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH.__objc_data: 0x6f80
   __AUTH.__data: 0xd8
-  __DATA.__objc_ivar: 0x21e4
+  __DATA.__objc_ivar: 0x21ec
   __DATA.__data: 0x2b88
   __DATA.__bss: 0x1bc0
   __DATA.__common: 0x18

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 1000F1D3-3A29-3840-9518-2E73DDFD8006
-  Functions: 13417
-  Symbols:   31015
+  UUID: B0CBB52D-3DA7-394E-96AF-C05C0C74FB6D
+  Functions: 13425
+  Symbols:   31011
   CStrings:  0
 
Symbols:
+ -[MPAVItem setTransitionInfo:]
+ -[MPAVItem transitionInfo]
+ -[MPAVOutputDeviceRoute supportsRemoteControl]
+ -[MPAVRoute isB494BRoute]
+ -[MPNowPlayingContentItem setTransitionInfo:]
+ -[MPNowPlayingContentItem transitionInfo]
+ -[_MPNowPlayingInfoTransportableSessionRequest isPreflight]
+ GCC_except_table314
+ OBJC_IVAR_$_MPAVItem._transitionInfo
+ OBJC_IVAR_$__MPNowPlayingInfoTransportableSessionRequest._isPreflight
+ _MRContentItemCopyTransitionInfo
+ _MRContentItemSetTransitionInfo
+ _OBJC_CLASS_$_MRCBProductInfo
+ ___45-[MPNowPlayingContentItem setTransitionInfo:]_block_invoke_2
+ ___block_descriptor_80_e8_32s40s48s56bs_e29_v24?0"UIImage"8"NSError"16ls56l8s32l8s40l8s48l8
+ ___block_descriptor_88_e8_32s40s48s56s64bs_e17_v16?0"NSError"8ls32l8s40l8s48l8s56l8s64l8
+ _objc_msgSend$isAirPodsDeviceWithModelID:
+ _objc_msgSend$isBeatsDeviceWithModelID:
+ _objc_msgSend$isPreflight
+ _objc_msgSend$isW1DeviceWithModelID:
+ _objc_msgSend$isW2DeviceWithModelID:
+ _objc_msgSend$isW3DeviceWithModelID:
+ _objc_msgSend$setTransitionInfo:
+ _objc_msgSend$transitionInfo
- GCC_except_table312
- ___block_descriptor_72_e8_32s40s48bs_e29_v24?0"UIImage"8"NSError"16ls48l8s32l8s40l8
- ___block_descriptor_80_e8_32s40s48s56bs_e17_v16?0"NSError"8ls32l8s40l8s48l8s56l8
- __block_literal_global.52
- _objc_msgSend$isB298Route
- _objc_msgSend$isB364Route
- _objc_msgSend$isB372Route
- _objc_msgSend$isB419Route
- _objc_msgSend$isB444Route
- _objc_msgSend$isB465Route
- _objc_msgSend$isB494Route
- _objc_msgSend$isB498Route
- _objc_msgSend$isB507Route
- _objc_msgSend$isB515Route
- _objc_msgSend$isB607Route
- _objc_msgSend$isB688Route
- _objc_msgSend$isB698CRoute
- _objc_msgSend$isB698Route
- _objc_msgSend$isB735ERoute
- _objc_msgSend$isB735MRoute
- _objc_msgSend$isB768CHERoute
- _objc_msgSend$isB768CHMRoute
- _objc_msgSend$isB768ERoute
- _objc_msgSend$isB768MRoute
- _objc_msgSend$isBeatsSoloRoute
- _objc_msgSend$isBeatsStudioProRoute
- _objc_msgSend$isBeatsStudioRoute
- _objc_msgSend$isBeatsXRoute
- _objc_msgSend$isPowerbeatsRoute

```
