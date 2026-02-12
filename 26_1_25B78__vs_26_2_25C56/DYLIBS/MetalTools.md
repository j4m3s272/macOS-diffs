## MetalTools

> `/System/Library/PrivateFrameworks/MetalTools.framework/Versions/A/MetalTools`

```diff

-370.63.7.0.0
-  __TEXT.__text: 0x137c7c
+370.64.2.0.0
+  __TEXT.__text: 0x138308
   __TEXT.__auth_stubs: 0xb20
-  __TEXT.__objc_methlist: 0x19ec4
+  __TEXT.__objc_methlist: 0x19f04
   __TEXT.__const: 0x2f8
-  __TEXT.__cstring: 0x33cb8
-  __TEXT.__gcc_except_tab: 0x2ba4
+  __TEXT.__cstring: 0x33e3b
+  __TEXT.__gcc_except_tab: 0x2bb0
   __TEXT.__oslogstring: 0x282e
-  __TEXT.__unwind_info: 0x5328
+  __TEXT.__unwind_info: 0x5338
   __TEXT.__objc_classname: 0x25f1
-  __TEXT.__objc_methname: 0x1f747
-  __TEXT.__objc_methtype: 0x1813b
+  __TEXT.__objc_methname: 0x1f75f
+  __TEXT.__objc_methtype: 0x1854b
   __TEXT.__objc_stubs: 0x17b00
   __DATA_CONST.__got: 0xb20
   __DATA_CONST.__const: 0xed0

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x6600
   __DATA_CONST.__objc_protorefs: 0xa0
-  __DATA_CONST.__objc_superrefs: 0x658
+  __DATA_CONST.__objc_superrefs: 0x660
   __AUTH_CONST.__auth_got: 0x5a0
-  __AUTH_CONST.__auth_ptr: 0x8
+  __AUTH_CONST.__auth_ptr: 0x38
   __AUTH_CONST.__const: 0xe30
-  __AUTH_CONST.__cfstring: 0xeee0
-  __AUTH_CONST.__objc_const: 0x48120
+  __AUTH_CONST.__cfstring: 0xef20
+  __AUTH_CONST.__objc_const: 0x48168
   __AUTH.__thread_vars: 0x18
   __AUTH.__thread_bss: 0x1
-  __DATA.__objc_ivar: 0x102c
+  __DATA.__objc_ivar: 0x1034
   __DATA.__data: 0x3a90
   __DATA.__bss: 0x88
   __DATA_DIRTY.__objc_data: 0x4a60

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9ADCBE66-F469-3957-A1EB-8AA1FC44E0A2
-  Functions: 7961
-  Symbols:   16877
+  UUID: 4B0BCBB4-2271-376E-B5C3-CC18D418FC11
+  Functions: 7968
+  Symbols:   16887
   CStrings:  0
 
Symbols:
+ -[MTLDebugDevice tensorSizeAndAlignWithDescriptor:]
+ -[MTLDebugTensor initWithBaseObject:buffer:]
+ -[MTLDebugTensor initWithBaseObject:parentTensor:]
+ -[MTLDebugTensor lockPurgeableState]
+ -[MTLDebugTensor purgeableStateValidForRendering]
+ -[MTLDebugTensor setPurgeableState:]
+ -[MTLDebugTensor unlockPurgeableState]
+ GCC_except_table225
+ GCC_except_table230
+ GCC_except_table234
+ OBJC_IVAR_$_MTLDebugTensor._purgeableStateHasBeenSet
+ OBJC_IVAR_$_MTLDebugTensor._purgeableStateToken
+ __OBJC_$_INSTANCE_VARIABLES_MTLDebugTensor
+ __validateRTDescriptorCompatibility
- -[MTL4ToolsMachineLearningPipelineState device]
- GCC_except_table169
- GCC_except_table223
- GCC_except_table228
- GCC_except_table232

```
