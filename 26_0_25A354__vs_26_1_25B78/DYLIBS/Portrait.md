## Portrait

> `/System/iOSSupport/System/Library/PrivateFrameworks/Portrait.framework/Versions/A/Portrait`

```diff

-492.0.0.0.0
-  __TEXT.__text: 0xa1368
-  __TEXT.__auth_stubs: 0x14e0
+492.40.6.0.0
+  __TEXT.__text: 0xa1b78
+  __TEXT.__auth_stubs: 0x1500
   __TEXT.__delay_stubs: 0x2ec
   __TEXT.__delay_helper: 0x230
-  __TEXT.__objc_methlist: 0x9924
-  __TEXT.__const: 0x21250
-  __TEXT.__cstring: 0x727d
-  __TEXT.__oslogstring: 0x4bd2
-  __TEXT.__gcc_except_tab: 0x1874
+  __TEXT.__objc_methlist: 0x99ac
+  __TEXT.__const: 0x21260
+  __TEXT.__cstring: 0x72b4
+  __TEXT.__oslogstring: 0x4c3b
+  __TEXT.__gcc_except_tab: 0x18a0
   __TEXT.__ustring: 0x30
-  __TEXT.__unwind_info: 0x2188
-  __TEXT.__objc_classname: 0x13a7
-  __TEXT.__objc_methname: 0x1aefd
-  __TEXT.__objc_methtype: 0x58fe
-  __TEXT.__objc_stubs: 0xff60
+  __TEXT.__unwind_info: 0x21c8
+  __TEXT.__objc_classname: 0x13cd
+  __TEXT.__objc_methname: 0x1b084
+  __TEXT.__objc_methtype: 0x594e
+  __TEXT.__objc_stubs: 0xffe0
   __DATA_CONST.__got: 0x968
   __DATA_CONST.__const: 0xa78
   __DATA_CONST.__objc_classlist: 0x580
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5100
+  __DATA_CONST.__objc_selrefs: 0x5118
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_classrefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x4f0
   __DATA_CONST.__objc_arraydata: 0x878
   __DATA_CONST.__vfx_script_tbl: 0x50
   __DATA_CONST.__vfx_script_tbx: 0x48
-  __AUTH_CONST.__auth_got: 0xb10
+  __AUTH_CONST.__auth_got: 0xb20
   __AUTH_CONST.__const: 0x400
   __AUTH_CONST.__cfstring: 0x56e0
-  __AUTH_CONST.__objc_const: 0x1cf90
+  __AUTH_CONST.__objc_const: 0x1d240
   __AUTH_CONST.__objc_intobj: 0xbb8
   __AUTH_CONST.__objc_arrayobj: 0x1c8
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH_CONST.__objc_dictobj: 0x168
   __AUTH.__objc_data: 0x13b0
   __AUTH.__data: 0x9e0
-  __DATA.__objc_ivar: 0x177c
+  __DATA.__objc_ivar: 0x17b4
   __DATA.__data: 0x808
-  __DATA.__bss: 0x18c
+  __DATA.__bss: 0x190
   __DATA_DIRTY.__objc_data: 0x2350
   __DATA_DIRTY.__data: 0x4
   __DATA_DIRTY.__bss: 0xcc8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3BBC448F-60A0-36FA-BCB8-4E6A3627E25D
-  Functions: 4099
-  Symbols:   10933
+  UUID: 74D82244-4518-3EC9-A0CC-664D6C2F9C67
+  Functions: 4113
+  Symbols:   10972
   CStrings:  0
 
Symbols:
+ -[PTEffectPersonSegmentation dealloc]
+ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:]
+ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:].cold.1
+ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:].cold.2
+ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:].cold.3
+ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:].cold.4
+ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:].cold.5
+ -[PTEffectPersonSegmentation lazyInstantiateRotatedNetwork]
+ -[PTEffectPersonSegmentation lazyInstantiateRotatedNetwork].cold.1
+ -[PTEffectPersonSegmentation rotateInput:rotationDegrees:]
+ -[PTEffectPersonSegmentation rotateInput:rotationDegrees:].cold.1
+ -[PTEffectPersonSegmentation rotateOutput:segmentationOutput:rotationDegrees:]
+ -[PTEffectPersonSegmentation rotatedNetworkState]
+ -[PTEffectPersonSegmentation runPersonSegmentationToOutPersonSegmentationMatteBuffer:inColor:transform:inSegmentationRGBA:inSegmentationRGBATexture:outUpscaledSegmentation:]
+ -[PTEffectPersonSegmentation runPersonSegmentationToOutPersonSegmentationMatteBuffer:inColor:transform:inSegmentationRGBA:inSegmentationRGBATexture:outUpscaledSegmentation:].cold.1
+ -[PTEffectPersonSegmentation setRotatedNetworkState:]
+ -[PTEffectPersonSegmentationViSegHQVisionCore outputPixelBuffer]
+ -[PTEffectPersonSegmentationViSegHQVisionCore segmentationSize]
+ -[PTEffectPersonSegmentationViSegHQVisionCoreE5 outputPixelBuffer]
+ -[PTEffectPersonSegmentationViSegHQVisionCoreE5 segmentationSize]
+ -[PTEffectPersonSegmentationVision colorSize]
+ -[PTEffectPersonSegmentationVision outputPixelBuffer]
+ -[PTEffectPersonSegmentationVision segmentationSize]
+ -[PTEffectReactionProvider initWithEffectDescriptor:sharedResources:externalHandDetectionsEnabled:]
+ -[PTHandGestureDetector externalCamera]
+ -[PTHandGestureDetector initWithFrameSize:asyncInitQueue:externalHandDetectionsEnabled:externalCamera:]
+ OBJC_IVAR_$_PTEffect._pixelRotationSession
+ OBJC_IVAR_$_PTEffectPersonSegmentation._asyncInitQueue
+ OBJC_IVAR_$_PTEffectPersonSegmentation._colorSize
+ OBJC_IVAR_$_PTEffectPersonSegmentation._lastRotation
+ OBJC_IVAR_$_PTEffectPersonSegmentation._personSegmentationProvider
+ OBJC_IVAR_$_PTEffectPersonSegmentation._personSegmentationProviderRotated
+ OBJC_IVAR_$_PTEffectPersonSegmentation._ptUtil
+ OBJC_IVAR_$_PTEffectPersonSegmentation._rotated180InputPixelBuffer
+ OBJC_IVAR_$_PTEffectPersonSegmentation._rotatedInputPixelBuffer
+ OBJC_IVAR_$_PTEffectPersonSegmentation._rotatedNetworkState
+ OBJC_IVAR_$_PTEffectPersonSegmentation._unrotated180OutputSegmentation
+ OBJC_IVAR_$_PTEffectPersonSegmentation._unrotatedOutputSegmentation
+ OBJC_IVAR_$_PTEffectPersonSegmentationViSegHQVisionCore._segmentationSize
+ OBJC_IVAR_$_PTEffectPersonSegmentationViSegHQVisionCoreE5._segmentationSize
+ OBJC_IVAR_$_PTEffectPersonSegmentationVision._colorSize
+ OBJC_IVAR_$_PTHandGestureDetector._externalCamera
+ _VTPixelRotationSessionInvalidate
+ _VTPixelTransferSessionInvalidate
+ __103-[PTHandGestureDetector initWithFrameSize:asyncInitQueue:externalHandDetectionsEnabled:externalCamera:]_block_invoke.cold.1
+ __59-[PTEffectPersonSegmentation lazyInstantiateRotatedNetwork]_block_invoke.cold.1
+ __59-[PTEffectPersonSegmentation lazyInstantiateRotatedNetwork]_block_invoke.cold.2
+ __59-[PTEffectPersonSegmentation lazyInstantiateRotatedNetwork]_block_invoke.cold.3
+ __OBJC_$_PROP_LIST_PTEffectPersonSegmentation
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_PTEffectPersonSegmentationProvider
+ __OBJC_$_PROTOCOL_METHOD_TYPES_PTEffectPersonSegmentationProvider
+ __OBJC_$_PROTOCOL_REFS_PTEffectPersonSegmentationProvider
+ __OBJC_LABEL_PROTOCOL_$_PTEffectPersonSegmentationProvider
+ __OBJC_PROTOCOL_$_PTEffectPersonSegmentationProvider
+ ___103-[PTHandGestureDetector initWithFrameSize:asyncInitQueue:externalHandDetectionsEnabled:externalCamera:]_block_invoke
+ ___59-[PTEffectPersonSegmentation lazyInstantiateRotatedNetwork]_block_invoke
+ ___block_descriptor_112_ea8_32s40r48w_e5_v8?0lw48l8r40l8s32l8
+ _objc_msgSend$initWithEffectDescriptor:sharedResources:externalHandDetectionsEnabled:
+ _objc_msgSend$initWithFrameSize:asyncInitQueue:externalHandDetectionsEnabled:externalCamera:
+ _objc_msgSend$initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:
+ _objc_msgSend$lazyInstantiateRotatedNetwork
+ _objc_msgSend$rotateInput:rotationDegrees:
+ _objc_msgSend$rotateOutput:segmentationOutput:rotationDegrees:
+ _objc_msgSend$rotatedNetworkState
+ _objc_msgSend$runPersonSegmentationToOutPersonSegmentationMatteBuffer:inColor:transform:inSegmentationRGBA:inSegmentationRGBATexture:outUpscaledSegmentation:
+ _objc_msgSend$setRotatedNetworkState:
+ _sPTEffectResourcesLock
- -[PTBackgroundReplacement replaceBackground:inColor:inColorPyramid:inSegmentation:effectRenderRequest:outColor:frameIndex:].cold.4
- -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:cvmNetwork:effectQuality:prewarmOnly:sharedResources:]
- -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:cvmNetwork:effectQuality:prewarmOnly:sharedResources:].cold.1
- -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:cvmNetwork:effectQuality:prewarmOnly:sharedResources:].cold.2
- -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:cvmNetwork:effectQuality:prewarmOnly:sharedResources:].cold.3
- -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:cvmNetwork:effectQuality:prewarmOnly:sharedResources:].cold.4
- -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:cvmNetwork:effectQuality:prewarmOnly:sharedResources:].cold.5
- -[PTEffectPersonSegmentation runPersonSegmentationToOutPersonSegmentationMatteBuffer:inColor:inSegmentationRGBA:inSegmentationRGBATexture:outUpscaledSegmentation:]
- -[PTEffectPersonSegmentation runPersonSegmentationToOutPersonSegmentationMatteBuffer:inColor:inSegmentationRGBA:inSegmentationRGBATexture:outUpscaledSegmentation:].cold.1
- -[PTEffectPersonSegmentationViSegHQVisionCore outputPixelbuffer]
- -[PTEffectPersonSegmentationViSegHQVisionCoreE5 outputPixelbuffer]
- -[PTEffectReactionProvider initWithFrameSize:sharedResources:asyncInitQueue:externalHandDetectionsEnabled:]
- -[PTEffectRenderer render:waitUntilCompleted:gpuCompleted:].cold.12
- -[PTEffectResources segmentationSize]
- -[PTEffectResources setSegmentationSize:]
- -[PTHandGestureDetector initWithFrameSize:asyncInitQueue:externalHandDetectionsEnabled:]
- OBJC_IVAR_$_PTEffectPersonSegmentation._personSegmentation
- OBJC_IVAR_$_PTEffectResources._segmentationSize
- __88-[PTHandGestureDetector initWithFrameSize:asyncInitQueue:externalHandDetectionsEnabled:]_block_invoke.cold.1
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_PTEffectPersonSegmentation
- __OBJC_$_PROTOCOL_METHOD_TYPES_PTEffectPersonSegmentation
- __OBJC_$_PROTOCOL_REFS_PTEffectPersonSegmentation
- __OBJC_LABEL_PROTOCOL_$_PTEffectPersonSegmentation
- __OBJC_PROTOCOL_$_PTEffectPersonSegmentation
- ___88-[PTHandGestureDetector initWithFrameSize:asyncInitQueue:externalHandDetectionsEnabled:]_block_invoke
- ___block_descriptor_120_ea8_32s40s48r56w_e5_v8?0lw56l8s32l8r48l8s40l8
- _objc_msgSend$initWithFrameSize:asyncInitQueue:externalHandDetectionsEnabled:
- _objc_msgSend$initWithFrameSize:sharedResources:asyncInitQueue:externalHandDetectionsEnabled:
- _objc_msgSend$initWithMetalContext:colorSize:msrColorPyramid:cvmNetwork:effectQuality:prewarmOnly:sharedResources:
- _objc_msgSend$runPersonSegmentationToOutPersonSegmentationMatteBuffer:inColor:inSegmentationRGBA:inSegmentationRGBATexture:outUpscaledSegmentation:
- _objc_msgSend$setSegmentationSize:

```
