## ParavirtualizedGraphics

> `/System/Library/Frameworks/ParavirtualizedGraphics.framework/Versions/A/ParavirtualizedGraphics`

```diff

-63.2.3.0.0
-  __TEXT.__text: 0x81e54
-  __TEXT.__auth_stubs: 0xb50
+63.3.4.0.0
+  __TEXT.__text: 0x83584
+  __TEXT.__auth_stubs: 0xb40
   __TEXT.__objc_methlist: 0x430c
   __TEXT.__const: 0x31a1
-  __TEXT.__gcc_except_tab: 0x7524
-  __TEXT.__cstring: 0x6a38
-  __TEXT.__oslogstring: 0x2984
-  __TEXT.__unwind_info: 0x3088
+  __TEXT.__gcc_except_tab: 0x7518
+  __TEXT.__cstring: 0x6a2d
+  __TEXT.__oslogstring: 0x31b9
+  __TEXT.__unwind_info: 0x3080
   __TEXT.__objc_classname: 0x691
-  __TEXT.__objc_methname: 0xc17f
-  __TEXT.__objc_methtype: 0x4434
+  __TEXT.__objc_methname: 0xc15f
+  __TEXT.__objc_methtype: 0x44ef
   __TEXT.__objc_stubs: 0x98c0
   __DATA_CONST.__got: 0x4b0
   __DATA_CONST.__const: 0x68
   __DATA_CONST.__objc_classlist: 0x1d0
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2a38
+  __DATA_CONST.__objc_selrefs: 0x2a30
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x198
-  __AUTH_CONST.__auth_got: 0x5c0
+  __AUTH_CONST.__auth_got: 0x5b8
   __AUTH_CONST.__auth_ptr: 0x18
   __AUTH_CONST.__const: 0xb80
   __AUTH_CONST.__cfstring: 0x1c60

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 31E5ED0A-90BA-308F-8851-3AA7E63D7C2A
-  Functions: 2605
-  Symbols:   6033
+  UUID: 886A2A16-03D1-379C-B983-074730B62BBB
+  Functions: 2636
+  Symbols:   6067
   CStrings:  0
 
Symbols:
+ -[PGIOSurfaceHostDevice createSurfaceDictionaryWithDescriptor:hostData:].cold.3
+ -[PGIOSurfaceHostDevice createSurfaceDictionaryWithDescriptor:hostData:].cold.4
+ -[PGIOSurfaceHostDevice dealloc].cold.1
+ -[PGIOSurfaceHostDevice dealloc].cold.2
+ -[PGIOSurfaceHostDevice dealloc].cold.3
+ -[PGIOSurfaceHostDevice mapSurface:].cold.10
+ -[PGIOSurfaceHostDevice mapSurface:].cold.11
+ -[PGIOSurfaceHostDevice mapSurface:].cold.12
+ -[PGIOSurfaceHostDevice mapSurface:].cold.13
+ -[PGIOSurfaceHostDevice mapSurface:].cold.14
+ -[PGIOSurfaceHostDevice mapSurface:].cold.15
+ -[PGIOSurfaceHostDevice mapSurface:].cold.16
+ -[PGIOSurfaceHostDevice mapSurface:].cold.17
+ -[PGIOSurfaceHostDevice mapSurface:].cold.18
+ -[PGIOSurfaceHostDevice mapSurface:].cold.19
+ -[PGIOSurfaceHostDevice mapSurface:].cold.3
+ -[PGIOSurfaceHostDevice mapSurface:].cold.4
+ -[PGIOSurfaceHostDevice mapSurface:].cold.5
+ -[PGIOSurfaceHostDevice mapSurface:].cold.6
+ -[PGIOSurfaceHostDevice mapSurface:].cold.7
+ -[PGIOSurfaceHostDevice mapSurface:].cold.8
+ -[PGIOSurfaceHostDevice mapSurface:].cold.9
+ -[PGIOSurfaceHostDevice teardownSurfaces].cold.2
+ -[PGIOSurfaceHostDevice testSurface:].cold.1
+ -[PGIOSurfaceHostDevice testSurface:].cold.2
+ -[PGIOSurfaceHostDevice unmapSurface:].cold.3
+ -[PGIOSurfaceHostDevice unmapSurface:].cold.4
+ -[PGIOSurfaceHostDevice unmapSurface:].cold.5
+ -[PGRootFIFO .cxx_construct]
+ GCC_except_table109
+ GCC_except_table114
+ GCC_except_table135
+ OBJC_IVAR_$__PGDevice._rootFIFOMutex
+ OBJC_IVAR_$__PGDevice._rootNodeMutex
+ _OUTLINED_FUNCTION_8
+ __24-[_PGDevice createFIFO:]_block_invoke.cold.1
+ __29-[_PGDevice resumeChildFifo:]_block_invoke.50
+ __44-[PGIOSurfaceHostDevice resetWithMemoryMap:]_block_invoke.cold.1
+ __52-[PGIOSurfaceHostDevice retainSurfaceWithMappingID:]_block_invoke.cold.1
+ __98-[_PGDisplayNub _cursorGlyphVirtualOffset:mappedLength:stride:width:height:hotSpotX:hotSpotY:sum:]_block_invoke.71
+ __ZNSt3__111unique_lockINS_5mutexEE8try_lockB8ne200100Ev
+ __ZNSt3__15mutex8try_lockEv
+ __block_literal_global.145
- -[_PGDisplayNub delayFrames:]
- -[_PGDisplayNub delayFrames:].cold.1
- OBJC_IVAR_$_PGFIFO._faulted
- OBJC_IVAR_$__PGDevice._rootTaskAllocatorMutex
- __98-[_PGDisplayNub _cursorGlyphVirtualOffset:mappedLength:stride:width:height:hotSpotX:hotSpotY:sum:]_block_invoke.72
- __ZNSt3__111unique_lockINS_15recursive_mutexEE8try_lockB8ne200100Ev
- __ZNSt3__115recursive_mutex8try_lockEv
- __block_literal_global.144
- _dispatch_semaphore_wait

```
