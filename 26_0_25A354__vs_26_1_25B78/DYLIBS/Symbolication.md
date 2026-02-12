## Symbolication

> `/System/Library/PrivateFrameworks/Symbolication.framework/Versions/A/Symbolication`

```diff

-64572.138.1.0.0
-  __TEXT.__text: 0xbd340
+64572.149.1.0.0
+  __TEXT.__text: 0xbd880
   __TEXT.__auth_stubs: 0x2230
-  __TEXT.__objc_methlist: 0x6818
-  __TEXT.__const: 0x2b6
-  __TEXT.__cstring: 0x10528
+  __TEXT.__objc_methlist: 0x6828
+  __TEXT.__const: 0x2e6
+  __TEXT.__cstring: 0x10598
   __TEXT.__gcc_except_tab: 0x5230
-  __TEXT.__oslogstring: 0x17ac
+  __TEXT.__oslogstring: 0x185c
   __TEXT.__ustring: 0x2c
   __TEXT.__swift5_typeref: 0x402
   __TEXT.__swift5_capture: 0x120

   __TEXT.__swift5_reflstr: 0x311
   __TEXT.__swift5_fieldmd: 0x2a8
   __TEXT.__swift5_types: 0x14
-  __TEXT.__unwind_info: 0x2a98
+  __TEXT.__unwind_info: 0x2aa0
   __TEXT.__objc_classname: 0x8aa
-  __TEXT.__objc_methname: 0xfa04
-  __TEXT.__objc_methtype: 0x60b7
-  __TEXT.__objc_stubs: 0x9d00
+  __TEXT.__objc_methname: 0xfaac
+  __TEXT.__objc_methtype: 0x60c5
+  __TEXT.__objc_stubs: 0x9d20
   __DATA_CONST.__got: 0x488
   __DATA_CONST.__const: 0xe70
   __DATA_CONST.__objc_classlist: 0x2f8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x36d0
+  __DATA_CONST.__objc_selrefs: 0x36d8
   __DATA_CONST.__objc_superrefs: 0x218
   __DATA_CONST.__objc_arraydata: 0x870
   __AUTH_CONST.__auth_got: 0x1130
   __AUTH_CONST.__auth_ptr: 0x78
   __AUTH_CONST.__const: 0x4220
-  __AUTH_CONST.__cfstring: 0xdc60
-  __AUTH_CONST.__objc_const: 0xc270
+  __AUTH_CONST.__cfstring: 0xdc80
+  __AUTH_CONST.__objc_const: 0xc2f0
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_intobj: 0x18

   __AUTH.__data: 0x50
   __AUTH.__thread_vars: 0x30
   __AUTH.__thread_bss: 0x8
-  __DATA.__objc_ivar: 0xc9c
+  __DATA.__objc_ivar: 0xcac
   __DATA.__data: 0xdc8
   __DATA.__bss: 0x428
   __DATA.__common: 0x49

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 87E74A7D-2E52-3B79-ACE4-AB9DE32D0037
-  Functions: 3251
-  Symbols:   7699
+  UUID: BFBEE880-FB72-39D1-A7BC-9F4997945173
+  Functions: 3253
+  Symbols:   7706
   CStrings:  0
 
Symbols:
+ -[VMUSampler sampleThread:withOptions:]
+ -[VMUTaskMemoryScanner _recordFakeRootRefsForMallocBlock:indexInSwiftTaskAllocationBlockIndexes:recorder:]
+ GCC_except_table149
+ GCC_except_table180
+ OBJC_IVAR_$_VMUTaskMemoryScanner._swiftTaskAllocationBlockIndexes
+ OBJC_IVAR_$_VMUTaskMemoryScanner._swiftTaskAllocationBlockIndexesCount
+ OBJC_IVAR_$_VMUTaskMemoryScanner._swiftTaskAllocationBlockIndexesSize
+ OBJC_IVAR_$_VMUTaskMemoryScanner._swiftTaskAllocationsFakeRootNode
+ __39-[VMUTaskMemoryScanner _fixupBlockIsas]_block_invoke.221
+ __39-[VMUTaskMemoryScanner _fixupBlockIsas]_block_invoke.230
+ __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke.328
+ __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke.331
+ __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke_2.329
+ __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke_2.332
+ __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke_3.330
+ __56-[VMUTaskMemoryScanner processSnapshotGraphWithOptions:]_block_invoke.361
+ __56-[VMUTaskMemoryScanner processSnapshotGraphWithOptions:]_block_invoke.376
+ __56-[VMUTaskMemoryScanner processSnapshotGraphWithOptions:]_block_invoke.393
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.192
+ __block_literal_global.232
+ __block_literal_global.266
+ __block_literal_global.288
+ __block_literal_global.314
+ _objc_msgSend$sampleThread:withOptions:
- GCC_except_table136
- GCC_except_table148
- GCC_except_table179
- __39-[VMUTaskMemoryScanner _fixupBlockIsas]_block_invoke.216
- __39-[VMUTaskMemoryScanner _fixupBlockIsas]_block_invoke.225
- __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke.313
- __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke.319
- __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke_2.320
- __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke_2.323
- __55-[VMUTaskMemoryScanner scanNodesWithReferenceRecorder:]_block_invoke_3.321
- __56-[VMUTaskMemoryScanner processSnapshotGraphWithOptions:]_block_invoke.352
- __56-[VMUTaskMemoryScanner processSnapshotGraphWithOptions:]_block_invoke.367
- __56-[VMUTaskMemoryScanner processSnapshotGraphWithOptions:]_block_invoke.384
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.187
- __block_literal_global.227
- __block_literal_global.261
- __block_literal_global.283
- __block_literal_global.308

```
