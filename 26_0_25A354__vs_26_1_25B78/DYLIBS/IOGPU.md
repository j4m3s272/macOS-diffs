## IOGPU

> `/System/Library/PrivateFrameworks/IOGPU.framework/Versions/A/IOGPU`

```diff

-128.3.0.0.0
-  __TEXT.__text: 0x2ab90
+129.2.10.0.0
+  __TEXT.__text: 0x2af00
   __TEXT.__auth_stubs: 0xe10
-  __TEXT.__objc_methlist: 0x511c
-  __TEXT.__cstring: 0x6253
+  __TEXT.__objc_methlist: 0x516c
+  __TEXT.__cstring: 0x62c3
   __TEXT.__const: 0x518
   __TEXT.__gcc_except_tab: 0x438
   __TEXT.__oslogstring: 0x8ae
-  __TEXT.__unwind_info: 0xd78
+  __TEXT.__unwind_info: 0xd80
   __TEXT.__objc_classname: 0x64b
-  __TEXT.__objc_methname: 0xc14c
-  __TEXT.__objc_methtype: 0x71e1
-  __TEXT.__objc_stubs: 0x3420
+  __TEXT.__objc_methname: 0xc1fb
+  __TEXT.__objc_methtype: 0x71e3
+  __TEXT.__objc_stubs: 0x3440
   __DATA_CONST.__got: 0x438
   __DATA_CONST.__const: 0x3a0
   __DATA_CONST.__objc_classlist: 0x178
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2a48
+  __DATA_CONST.__objc_selrefs: 0x2a68
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x138
   __AUTH_CONST.__auth_got: 0x720
   __AUTH_CONST.__auth_ptr: 0x30
   __AUTH_CONST.__const: 0x8f0
   __AUTH_CONST.__cfstring: 0x1400
-  __AUTH_CONST.__objc_const: 0x82c8
+  __AUTH_CONST.__objc_const: 0x82f8
   __AUTH.__objc_data: 0x730
-  __DATA.__objc_ivar: 0x3cc
+  __DATA.__objc_ivar: 0x3d0
   __DATA.__data: 0x7f0
   __DATA.__bss: 0x28
   __DATA_DIRTY.__objc_data: 0x780

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: DAA8E305-606C-3908-A210-3E8781A9A911
-  Functions: 1508
-  Symbols:   3123
+  UUID: 3B17FC22-C98C-34E6-8F68-12EC26759B9A
+  Functions: 1515
+  Symbols:   3132
   CStrings:  0
 
Symbols:
+ -[IOGPUMemoryInfo getAnnotationListAndEmitResourceInfo]
+ -[IOGPUMetalBuffer emitResourceInfoTraceEvent]
+ -[IOGPUMetalResource attachedResourceInfoTraceEmitter]
+ -[IOGPUMetalResource emitResourceInfoTraceEvent]
+ -[IOGPUMetalResource emitResourceInfoTraceEvent].cold.1
+ -[IOGPUMetalResource setAttachedResourceInfoTraceEmitter:]
+ -[IOGPUMetalTexture emitResourceInfoTraceEvent]
+ OBJC_IVAR_$_IOGPUMetalResource.attachedResourceInfoTraceEmitter
+ _objc_msgSend$emitResourceInfoTraceEvent

```
