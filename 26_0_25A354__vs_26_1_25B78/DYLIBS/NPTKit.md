## NPTKit

> `/System/Library/PrivateFrameworks/NPTKit.framework/Versions/A/NPTKit`

```diff

-190.0.0.0.0
-  __TEXT.__text: 0x33e28
-  __TEXT.__auth_stubs: 0xe60
-  __TEXT.__objc_methlist: 0x24fc
-  __TEXT.__const: 0x514
+192.0.1.0.0
+  __TEXT.__text: 0x34670
+  __TEXT.__auth_stubs: 0xe80
+  __TEXT.__objc_methlist: 0x252c
+  __TEXT.__const: 0x624
   __TEXT.__cstring: 0x2cb0
-  __TEXT.__gcc_except_tab: 0x8c4
+  __TEXT.__gcc_except_tab: 0x8ac
   __TEXT.__oslogstring: 0xe04
   __TEXT.__constg_swiftt: 0x124
   __TEXT.__swift5_typeref: 0x64f

   __TEXT.__swift_as_ret: 0x54
   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_proto: 0xc
-  __TEXT.__unwind_info: 0xc38
+  __TEXT.__unwind_info: 0xc48
   __TEXT.__eh_frame: 0x898
-  __TEXT.__objc_classname: 0x300
-  __TEXT.__objc_methname: 0x5804
+  __TEXT.__objc_classname: 0x301
+  __TEXT.__objc_methname: 0x58a5
   __TEXT.__objc_methtype: 0xed3
-  __TEXT.__objc_stubs: 0x5c60
-  __DATA_CONST.__got: 0x310
-  __DATA_CONST.__const: 0x418
+  __TEXT.__objc_stubs: 0x5d00
+  __DATA_CONST.__got: 0x318
+  __DATA_CONST.__const: 0x430
   __DATA_CONST.__objc_classlist: 0xe0
   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1a90
+  __DATA_CONST.__objc_selrefs: 0x1ab8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x70
   __DATA_CONST.__objc_arraydata: 0x168
-  __AUTH_CONST.__auth_got: 0x740
+  __AUTH_CONST.__auth_got: 0x750
   __AUTH_CONST.__auth_ptr: 0xc0
-  __AUTH_CONST.__const: 0x1318
+  __AUTH_CONST.__const: 0x1348
   __AUTH_CONST.__cfstring: 0x41e0
-  __AUTH_CONST.__objc_const: 0x7f18
+  __AUTH_CONST.__objc_const: 0x7f58
   __AUTH_CONST.__objc_intobj: 0x2b8
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH.__objc_data: 0x50
   __AUTH.__data: 0x258
-  __DATA.__objc_ivar: 0x360
+  __DATA.__objc_ivar: 0x364
   __DATA.__data: 0x658
   __DATA.__common: 0x30
   __DATA.__bss: 0x180

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A42FCE2D-5538-32E2-BBB7-248E46D8CE42
-  Functions: 1208
-  Symbols:   2743
+  UUID: E3274318-0B23-3CBE-B1DD-4FEA95EE24A8
+  Functions: 1217
+  Symbols:   2761
   CStrings:  0
 
Symbols:
+ -[SimplePing isInvalidated]
+ -[SimplePing setIsInvalidated:]
+ -[SimplePing setTimeoutTimer:]
+ -[SimplePing timeoutTimer]
+ OBJC_IVAR_$_SimplePing._isInvalidated
+ OBJC_IVAR_$_SimplePing._timeoutTimer
+ _CFRetain
+ _CFRunLoopPerformBlock
+ _CFRunLoopWakeUp
+ _OBJC_CLASS_$_NSURLConnection
+ ___15-[NPTPing stop]_block_invoke
+ ___24-[SimplePing stopSocket]_block_invoke
+ ___32-[SimplePing stopHostResolution]_block_invoke
+ ___39-[NPTPing simplePing:didFailWithError:]_block_invoke
+ ___block_descriptor_40_e5_v8?0l
+ ___block_descriptor_48_e8_32s40s_e5_v8?0l
+ ___block_descriptor_50_e8_32s40w_e5_v8?0l
+ ___copy_helper_block_e8_32s40w
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$isInvalidated
+ _objc_msgSend$resourceLoaderRunLoop
+ _objc_msgSend$setIsInvalidated:
+ _objc_msgSend$setTimeoutTimer:
+ _objc_msgSend$timeoutTimer
- OBJC_IVAR_$_SimplePing.timeoutTimer
- _CFRunLoopGetCurrent
- ___block_descriptor_50_e8_32s40s_e5_v8?0l
- ___swift_instantiateConcreteTypeFromMangledName
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_NPTKit

```
