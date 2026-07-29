## FRC

> `/System/Library/PrivateFrameworks/FRC.framework/Versions/A/FRC`

```diff

-230.0.0.0.0
-  __TEXT.__text: 0x34a44
-  __TEXT.__auth_stubs: 0xc40
-  __TEXT.__objc_methlist: 0x2e4c
-  __TEXT.__const: 0x560
-  __TEXT.__cstring: 0x5670
-  __TEXT.__oslogstring: 0x76e
-  __TEXT.__gcc_except_tab: 0x12c
-  __TEXT.__unwind_info: 0x9a0
-  __TEXT.__objc_classname: 0x340
-  __TEXT.__objc_methname: 0xb32e
-  __TEXT.__objc_methtype: 0x3574
-  __TEXT.__objc_stubs: 0x56c0
-  __DATA_CONST.__got: 0x408
-  __DATA_CONST.__const: 0x210
-  __DATA_CONST.__objc_classlist: 0x140
+242.0.0.0.0
+  __TEXT.__text: 0x3e2ec
+  __TEXT.__auth_stubs: 0xd40
+  __TEXT.__objc_methlist: 0x36bc
+  __TEXT.__const: 0x5b0
+  __TEXT.__cstring: 0x5e9e
+  __TEXT.__oslogstring: 0xbf2
+  __TEXT.__gcc_except_tab: 0x270
+  __TEXT.__unwind_info: 0xc10
+  __TEXT.__objc_classname: 0x3cc
+  __TEXT.__objc_methname: 0xcea4
+  __TEXT.__objc_methtype: 0x3cb6
+  __TEXT.__objc_stubs: 0x64c0
+  __DATA_CONST.__got: 0x448
+  __DATA_CONST.__const: 0x230
+  __DATA_CONST.__objc_classlist: 0x170
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1c68
-  __DATA_CONST.__objc_superrefs: 0x108
-  __AUTH_CONST.__auth_got: 0x630
+  __DATA_CONST.__objc_selrefs: 0x2108
+  __DATA_CONST.__objc_superrefs: 0x130
+  __AUTH_CONST.__auth_got: 0x6b0
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x468
-  __AUTH_CONST.__cfstring: 0x3220
-  __AUTH_CONST.__objc_const: 0x8268
-  __AUTH.__objc_data: 0xf0
-  __DATA.__objc_ivar: 0xa44
+  __AUTH_CONST.__const: 0x658
+  __AUTH_CONST.__cfstring: 0x3780
+  __AUTH_CONST.__objc_const: 0x9868
+  __AUTH.__objc_data: 0x2d0
+  __DATA.__objc_ivar: 0xc58
   __DATA.__data: 0x140
-  __DATA.__bss: 0x10
+  __DATA.__bss: 0x40
   __DATA_DIRTY.__objc_data: 0xb90
   __DATA_DIRTY.__bss: 0x8
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation

   - /System/Library/Frameworks/CoreMedia.framework/Versions/A/CoreMedia
   - /System/Library/Frameworks/CoreVideo.framework/Versions/A/CoreVideo
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/IOSurface.framework/Versions/A/IOSurface
   - /System/Library/Frameworks/Metal.framework/Versions/A/Metal
   - /System/Library/Frameworks/Vision.framework/Versions/A/Vision

   - /System/Library/PrivateFrameworks/IOSurfaceAccelerator.framework/Versions/A/IOSurfaceAccelerator
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 34458FC2-E2EC-37CA-96F2-C80C0C38C15F
-  Functions: 1098
-  Symbols:   3114
+  UUID: B3E15A03-1833-3443-8A74-D7F61EDD8A81
+  Functions: 1373
+  Symbols:   3715
   CStrings:  0
 
Symbols:
+ -[Backwarp commandQueue]
+ -[Backwarp encodeToCommandBuffer:source:flow:destination:]
+ -[Backwarp setCommandQueue:]
+ -[Correlation commandQueue]
+ -[Correlation encode5x5ToCommandBuffer:first:second:flow:destination:]
+ -[Correlation encodeToCommandBuffer:first:second:destination:scaleInput:]
+ -[Correlation setCommandQueue:]
+ -[E5Model .cxx_destruct]
+ -[E5Model IOSurfaceSharedEvent]
+ -[E5Model allocateBufferObjects]
+ -[E5Model allocateBufferObjects].cold.1
+ -[E5Model allocateBufferObjects].cold.2
+ -[E5Model allocateBufferObjects].cold.3
+ -[E5Model allocateBufferObjects].cold.4
+ -[E5Model allocateBufferObjects].cold.5
+ -[E5Model allocateBufferObjects].cold.6
+ -[E5Model bindPorts]
+ -[E5Model bindPorts].cold.1
+ -[E5Model bindPorts].cold.2
+ -[E5Model buildLibraryForModel:]
+ -[E5Model buildLibraryForModel:].cold.1
+ -[E5Model buildLibraryForModel:].cold.2
+ -[E5Model buildLibraryForModel:].cold.3
+ -[E5Model buildLibraryForModel:].cold.4
+ -[E5Model buildLibraryForModel:].cold.5
+ -[E5Model buildLibraryForModel:].cold.6
+ -[E5Model buildLibraryFromE5BundleForModel:]
+ -[E5Model buildLibraryFromE5BundleForModel:].cold.1
+ -[E5Model createFunctionListFromLibrary]
+ -[E5Model dealloc]
+ -[E5Model deviceType]
+ -[E5Model encodeStream]
+ -[E5Model encodeStream].cold.1
+ -[E5Model encodeStream].cold.2
+ -[E5Model encodeStream].cold.3
+ -[E5Model encodeStream].cold.4
+ -[E5Model encodeStream].cold.5
+ -[E5Model encodeStream].cold.6
+ -[E5Model executeAsync:]
+ -[E5Model executeAsync:].cold.1
+ -[E5Model executeAsync:].cold.2
+ -[E5Model executeSync]
+ -[E5Model executeSync].cold.1
+ -[E5Model firstInputSurface]
+ -[E5Model functionName:]
+ -[E5Model getPortNames]
+ -[E5Model getPortNames].cold.1
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:]
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.1
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.10
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.11
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.2
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.3
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.4
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.5
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.6
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.7
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.8
+ -[E5Model getPortShape:width:height:channels:bytesPerComponent:].cold.9
+ -[E5Model initWithModel:]
+ -[E5Model initWithModel:].cold.1
+ -[E5Model initializeFunction:]
+ -[E5Model initializeFunction:].cold.1
+ -[E5Model initializeFunction:].cold.2
+ -[E5Model initializeFunction:].cold.3
+ -[E5Model initializeFunction:].cold.4
+ -[E5Model initializeFunction:].cold.5
+ -[E5Model initializeFunction:].cold.6
+ -[E5Model initializeFunctionForUsage:]
+ -[E5Model initializeLibrary:]
+ -[E5Model initializeLibrary:].cold.1
+ -[E5Model inputIOSurface:]
+ -[E5Model inputIOSurfaceByName:]
+ -[E5Model inputSize:]
+ -[E5Model modelName]
+ -[E5Model outputIOSurface:]
+ -[E5Model outputIOSurfaceByName:]
+ -[E5Model outputSize:]
+ -[E5Model releaseBufferObjects]
+ -[E5Model releaseE5Resoruces]
+ -[E5Model resetStream:]
+ -[E5Model resetStream:].cold.1
+ -[E5Model secondInputSurface]
+ -[E5Model setDeviceType:]
+ -[E5Model setFirstInputSurfac:]
+ -[E5Model setFirstInputSurface:]
+ -[E5Model setIOSurfaceSharedEvent:]
+ -[E5Model setInputIOSurface:index:]
+ -[E5Model setInputIOSurface:index:].cold.1
+ -[E5Model setOutputIOSurface:index:]
+ -[E5Model setOutputIOSurface:index:].cold.1
+ -[E5Model setSecondInputSurfac:]
+ -[E5Model setSecondInputSurface:]
+ -[FRCBlit copyLinearBuffer:toLinearBuffer:commandBuffer:]
+ -[FRCBlit copyLinearBuffer:toTexture:commandBuffer:]
+ -[FRCBlit copyTexture:toLinearBuffer:commandBuffer:]
+ -[FRCFrameSynthesizer initWithUsage:qualityMode:bypassFrameStats:]
+ -[FRCFrameSynthesizer initWithUsage:qualityMode:normalizationMode:]
+ -[FRCImageProcessor commandQueue]
+ -[FRCImageProcessor setCommandQueue:]
+ -[FRCMetalBase commandQueue]
+ -[FRCMetalBase setCommandQueue:]
+ -[FRCOpticalFlowEstimator matchFlow:callback:]
+ -[FRCOpticalFlowEstimator matchFlow:toFullSizeFlow:callback:]
+ -[FRCOpticalFlowEstimator opticalFlowFrom:to:flow:completionHandler:]
+ -[FRCOpticalFlowEstimatorConfiguration commandQueue]
+ -[FRCOpticalFlowEstimatorConfiguration inputDownsampling]
+ -[FRCOpticalFlowEstimatorConfiguration setCommandQueue:]
+ -[FRCOpticalFlowEstimatorConfiguration setInputDownsampling:]
+ -[FRCOpticalFlowEstimatorConfiguration setWaitForCompletion:]
+ -[FRCOpticalFlowEstimatorConfiguration waitForCompletion]
+ -[FlowUpscaler .cxx_destruct]
+ -[FlowUpscaler EnableGpuWaitForComplete]
+ -[FlowUpscaler allocateHRFlowBufferWithHrWidth:hrHeight:]
+ -[FlowUpscaler allocateHRFlowBufferWithHrWidth:hrHeight:].cold.1
+ -[FlowUpscaler allocateInternalBuffersWithLrWidth:lrHeight:hrWidth:hrHeight:]
+ -[FlowUpscaler commandBufferWait:flag:]
+ -[FlowUpscaler dealloc]
+ -[FlowUpscaler encodeComputeRGBandFlowEdgeToCommandBuffer:rgb:flow:destination:edgeThresh:]
+ -[FlowUpscaler encodeDeblockToCommandBuffer:flow:output:upscaleFactor:]
+ -[FlowUpscaler encodeDilateEdgeMapToCommandBuffer:input:destination:]
+ -[FlowUpscaler encodeDownscaleImageToCommandBuffer:input:output:]
+ -[FlowUpscaler encodeHighUpscaleToCommandBuffer:lrFlow:rgbFlowEdge:hrImage:flow1:flow2:rgb1:rgb2:internalResult:hrFlow:]
+ -[FlowUpscaler encodeLowResClusterToCommandBuffer:lrFlow:lrImage:rgbFlowEdge:flow1:flow2:rgb1:rgb2:internalResult:]
+ -[FlowUpscaler flowUpscalingFromImage:inputFlow:outputFlow:completionHandler:]
+ -[FlowUpscaler initWithLrWidth:lrHeight:hrWidth:hrHeight:]
+ -[FlowUpscaler initWithLrWidth:lrHeight:hrWidth:hrHeight:].cold.1
+ -[FlowUpscaler initWithLrWidth:lrHeight:hrWidth:hrHeight:].cold.2
+ -[FlowUpscaler releaseBufferAndTexture]
+ -[FlowUpscaler releaseResources]
+ -[FlowUpscaler setEnableGpuWaitForComplete:]
+ -[FlowUpscaler upscaleRefinedFloV2With:RGB:lrFlow:output:]
+ -[MotionBlur .cxx_destruct]
+ -[MotionBlur computePipelineStateFor:withConstants:]
+ -[MotionBlur computeVelocityMapWithDisplacement:outVelocity:outNeighborMaxVelocity:tileMax:]
+ -[MotionBlur encodeNeighborMaxFlowWithCommandBuffer:tileMax:searchRange:neighborMax:]
+ -[MotionBlur encodeNeighborMaxFlowWithCommandBuffer:tileMax:searchRange:neighborMax:].cold.1
+ -[MotionBlur encodeTileMaxVelocityWithCommandBuffer:velocity:tileSize:tileMax:]
+ -[MotionBlur encodeTileMaxVelocityWithCommandBuffer:velocity:tileSize:tileMax:].cold.1
+ -[MotionBlur encodeVelocityForMotionBlurWithCommandBuffer:displacement:velocity:timeScale:tileSize:searchRange:]
+ -[MotionBlur encodeVelocityForMotionBlurWithCommandBuffer:displacement:velocity:timeScale:tileSize:searchRange:].cold.1
+ -[MotionBlur initWithDevice:commandQueue:library:pipelineLibrary:timeScale:tileSize:searchRange:]
+ -[MotionBlurOpticalFlowEstimator .cxx_destruct]
+ -[MotionBlurOpticalFlowEstimator allocateResources]
+ -[MotionBlurOpticalFlowEstimator computeOpticalFlowFrom:]
+ -[MotionBlurOpticalFlowEstimator computeOpticalFlowFrom:flow:completionHandler:]
+ -[MotionBlurOpticalFlowEstimator computeOpticalFlowFrom:flow:completionHandler:].cold.1
+ -[MotionBlurOpticalFlowEstimator computeOpticalFlowFrom:flow:completionHandler:].cold.2
+ -[MotionBlurOpticalFlowEstimator createReferenceFrameBufferwithWidth:height:]
+ -[MotionBlurOpticalFlowEstimator dealloc]
+ -[MotionBlurOpticalFlowEstimator flowHeight]
+ -[MotionBlurOpticalFlowEstimator flowWidth]
+ -[MotionBlurOpticalFlowEstimator initWithWidth:height:]
+ -[MotionBlurOpticalFlowEstimator initWithWidth:height:commandQueue:]
+ -[MotionBlurOpticalFlowEstimator initWithWidth:height:commandQueue:e5Model:]
+ -[MotionBlurOpticalFlowEstimator initWithWidth:height:commandQueue:e5Model:].cold.1
+ -[MotionBlurOpticalFlowEstimator initWithWidth:height:e5Model:]
+ -[MotionBlurOpticalFlowEstimator initWithWidth:height:useE5Model:]
+ -[MotionBlurOpticalFlowEstimator releaseResources]
+ -[MotionBlurOpticalFlowEstimator reset]
+ -[MotionBlurOpticalFlowEstimator setFlowHeight:]
+ -[MotionBlurOpticalFlowEstimator setFlowWidth:]
+ -[MotionBlurOpticalFlowEstimator setModelFromDefaults]
+ -[MotionBlurOpticalFlowEstimator setUpscaleFlow:]
+ -[MotionBlurOpticalFlowEstimator setUsage:]
+ -[MotionBlurOpticalFlowEstimator swapFrameBufferReference]
+ -[MotionBlurOpticalFlowEstimator upscaleFlow]
+ -[MotionBlurOpticalFlowEstimator usage]
+ -[MotionBlurProcessor .cxx_destruct]
+ -[MotionBlurProcessor createTextureBufferForTilesWithWidth:height:]
+ -[MotionBlurProcessor createTextureBufferWithWidth:height:]
+ -[MotionBlurProcessor createWithWidth:height:pixelFormat:]
+ -[MotionBlurProcessor initWithDevice:width:height:]
+ -[MotionBlurProcessor searchRange]
+ -[MotionBlurProcessor tileSize]
+ -[MotionBlurProcessor timeScale]
+ -[NeuFlow .cxx_destruct]
+ -[NeuFlow adaptationLayerFeature0]
+ -[NeuFlow adaptationLayerFeature1]
+ -[NeuFlow adaptationLayerInputConcatenatedCostVolume]
+ -[NeuFlow adaptationLayerInputFlow]
+ -[NeuFlow adaptationLayerOutputFlow]
+ -[NeuFlow allocateResources]
+ -[NeuFlow allocateTextures]
+ -[NeuFlow baseLayerHeight]
+ -[NeuFlow baseLayerWidth]
+ -[NeuFlow checkDefaults]
+ -[NeuFlow computeBaseFlowWithIteration:]
+ -[NeuFlow computeCorrelationForAdaptationLayerToCommandBuffer:]
+ -[NeuFlow computeCorrelationToCommandBufferSurface:iterationCount:]
+ -[NeuFlow computeCorrelationWithFirstFeature:secondFeature:flow:warpedFeature:correleation:toCommandBuffer:]
+ -[NeuFlow computeCorrelationWithFirstFeatureSurface:secondFeatureSurface:flowSurface:correleationSurface:toCommandBufferSurface:]
+ -[NeuFlow computeFlowWithIterationAsync:toCommandBuffer:]
+ -[NeuFlow computeFlowWithIterationSync:]
+ -[NeuFlow contextChannels]
+ -[NeuFlow createNetworkModules]
+ -[NeuFlow dealloc]
+ -[NeuFlow executeANEPart1]
+ -[NeuFlow executeANEPart2]
+ -[NeuFlow executeAdaptationLayer]
+ -[NeuFlow featureChannels]
+ -[NeuFlow firstInput]
+ -[NeuFlow initWithMode:]
+ -[NeuFlow initWithMode:].cold.1
+ -[NeuFlow initWithMode:].cold.2
+ -[NeuFlow init]
+ -[NeuFlow initialContext]
+ -[NeuFlow initialFeature0]
+ -[NeuFlow initialFeature1]
+ -[NeuFlow initialFlow]
+ -[NeuFlow initializeModels]
+ -[NeuFlow initializeModels].cold.1
+ -[NeuFlow initializeModels].cold.2
+ -[NeuFlow initializeModels].cold.3
+ -[NeuFlow opticalFlowFirstFrame:secondFrame:flow:]
+ -[NeuFlow opticalFlowFirstFrame:secondFrame:flow:callback:]
+ -[NeuFlow releaseResources]
+ -[NeuFlow secondInput]
+ -[NeuFlow secondStageInputCorrelation]
+ -[NeuFlow secondStageInputFlow]
+ -[NeuFlow secondStageInputInitialContext]
+ -[NeuFlow secondStageInputUpdatedContext]
+ -[NeuFlow secondStageOutputContext]
+ -[NeuFlow secondStageOutputFlow]
+ -[NeuFlow setAdaptationLayerInputFlow:]
+ -[NeuFlow setSecondStageInputInitialContext:]
+ -[NeuFlow setTotalIteration:]
+ -[NeuFlow switchUsageTo:]
+ -[NeuFlow totalIteration]
+ -[NeuFlow warpedFeature]
+ -[OpticalFlow blit]
+ -[OpticalFlow commandQueue]
+ -[OpticalFlow correlation]
+ -[OpticalFlow estimateFlowFromFirstFeatures:secondFeature:storage:outputFlow:callback:]
+ -[OpticalFlow estimateFlowLevel:withEstimator:firstFeatures:secondFeatures:correlation:upscaledFlow:warpedImage:prevFlow:outputFlow:callback:waitForComplete:]
+ -[OpticalFlow estimateStageFlowFromFirstFeatures:secondFeature:storage:baseStage:startLevel:lastLevel:startFlow:outputFlow:callback:]
+ -[OpticalFlow opticalFlowFirstFrame:secondFrame:flow:callback:]
+ -[OpticalFlow postProcessFlow:outputFlow:callback:]
+ -[OpticalFlow reshuffleFlow:previousFlow:destination:callback:waitForComplete:]
+ -[OpticalFlow setCommandQueue:]
+ -[OpticalFlow updateCompletion]
+ -[OpticalFlow updateFlowSizeForLevel3]
+ -[OpticalFlow waitForAllTaskCompletionAsynchronously]
+ -[OpticalFlowE5 allocateResources]
+ -[OpticalFlowE5 checkFlowLevel]
+ -[OpticalFlowE5 copyLinearBufferToTexturebyBLITSource:to:]
+ -[OpticalFlowE5 encodeConvertLinearBuffer:toPixelBuffer:commandBuffer:]
+ -[OpticalFlowE5 isE5OnlyResulution]
+ -[OpticalFlowE5 opticalFlowFirstFrame:secondFrame:flow:callback:]
+ -[OpticalFlowE5 opticalFlowFirstFrame:secondFrame:originalFirst:originalSecond:flow:callback:]
+ -[OpticalFlowE5 releaseResources]
+ -[OpticalFlowE5 upscaleFinalFlow:outFlow:commandBuffer:]
+ -[Synthesis commandQueue]
+ -[Synthesis initWithMode:mtlDevice:commandQueue:]
+ -[Synthesis setCommandQueue:]
+ GCC_except_table20
+ GCC_except_table25
+ GCC_except_table28
+ GCC_except_table30
+ GetLog.logger
+ GetLog.onceToken
+ OBJC_IVAR_$_Backwarp._backwarp2CKernel
+ OBJC_IVAR_$_Backwarp._backwarpLossWithFlowMagnitude2CKernel
+ OBJC_IVAR_$_Correlation._correlation5x5SIMDKernel
+ OBJC_IVAR_$_Correlation._correlationWithScaleSIMDKernel
+ OBJC_IVAR_$_E5Model._IOSurfaceSharedEvent
+ OBJC_IVAR_$_E5Model._completionEvent
+ OBJC_IVAR_$_E5Model._dependentEvent
+ OBJC_IVAR_$_E5Model._deviceType
+ OBJC_IVAR_$_E5Model._firstInputSurface
+ OBJC_IVAR_$_E5Model._function
+ OBJC_IVAR_$_E5Model._functionNames
+ OBJC_IVAR_$_E5Model._inputBufferObject
+ OBJC_IVAR_$_E5Model._inputPortNames
+ OBJC_IVAR_$_E5Model._inputSurfaces
+ OBJC_IVAR_$_E5Model._input_ports
+ OBJC_IVAR_$_E5Model._library
+ OBJC_IVAR_$_E5Model._logger
+ OBJC_IVAR_$_E5Model._modelName
+ OBJC_IVAR_$_E5Model._networkInputSize
+ OBJC_IVAR_$_E5Model._networkOutputSize
+ OBJC_IVAR_$_E5Model._num_input_ports
+ OBJC_IVAR_$_E5Model._num_output_ports
+ OBJC_IVAR_$_E5Model._operation
+ OBJC_IVAR_$_E5Model._outputBufferObject
+ OBJC_IVAR_$_E5Model._outputPortNames
+ OBJC_IVAR_$_E5Model._outputSurfaces
+ OBJC_IVAR_$_E5Model._output_ports
+ OBJC_IVAR_$_E5Model._secondInputSurface
+ OBJC_IVAR_$_E5Model._signPostId
+ OBJC_IVAR_$_E5Model._stream
+ OBJC_IVAR_$_FRCBlit._linearBufferToLinearBuffer
+ OBJC_IVAR_$_FRCBlit._linearBufferToTextureOneComponent
+ OBJC_IVAR_$_FRCBlit._linearBufferToTextureTwoComponent
+ OBJC_IVAR_$_FRCBlit._rgTextureToLinearBuffer
+ OBJC_IVAR_$_FRCBlit._rgbaTextureToLinearBuffer
+ OBJC_IVAR_$_FRCBlit._textureArrayToLinearBuffer
+ OBJC_IVAR_$_FRCFrameInterpolator._commandQueue
+ OBJC_IVAR_$_FRCFrameInterpolator._device
+ OBJC_IVAR_$_FRCFrameSynthesizer._commandQueue
+ OBJC_IVAR_$_FRCFrameSynthesizer._device
+ OBJC_IVAR_$_FRCImageProcessor._commandQueue
+ OBJC_IVAR_$_FRCOpticalFlowEstimator._completion_semaphore
+ OBJC_IVAR_$_FRCOpticalFlowEstimator._waitForCompletion
+ OBJC_IVAR_$_FRCOpticalFlowEstimatorConfiguration._commandQueue
+ OBJC_IVAR_$_FRCOpticalFlowEstimatorConfiguration._inputDownsampling
+ OBJC_IVAR_$_FRCOpticalFlowEstimatorConfiguration._waitForCompletion
+ OBJC_IVAR_$_FlowUpscaler._EnableGpuWaitForComplete
+ OBJC_IVAR_$_FlowUpscaler._combinedRGBFlowEdge
+ OBJC_IVAR_$_FlowUpscaler._combinedRGBFlowEdgeTexture
+ OBJC_IVAR_$_FlowUpscaler._computeRgbFlowEdgeKernel
+ OBJC_IVAR_$_FlowUpscaler._deblockKernel
+ OBJC_IVAR_$_FlowUpscaler._dilateEdgeMap
+ OBJC_IVAR_$_FlowUpscaler._dilateEdgeMapKernel
+ OBJC_IVAR_$_FlowUpscaler._dilateEdgeMapTexture
+ OBJC_IVAR_$_FlowUpscaler._downscaleImageKernel
+ OBJC_IVAR_$_FlowUpscaler._downscalePackedImageKernel
+ OBJC_IVAR_$_FlowUpscaler._flow1
+ OBJC_IVAR_$_FlowUpscaler._flow1Texture
+ OBJC_IVAR_$_FlowUpscaler._flow2
+ OBJC_IVAR_$_FlowUpscaler._flow2Texture
+ OBJC_IVAR_$_FlowUpscaler._flowUpscaleHighresUpscaleKernel
+ OBJC_IVAR_$_FlowUpscaler._flowUpscaleLowresClusterKernel
+ OBJC_IVAR_$_FlowUpscaler._internalHrFlow
+ OBJC_IVAR_$_FlowUpscaler._internalHrFlowTexture
+ OBJC_IVAR_$_FlowUpscaler._internalResult
+ OBJC_IVAR_$_FlowUpscaler._internalResultTexture
+ OBJC_IVAR_$_FlowUpscaler._logger
+ OBJC_IVAR_$_FlowUpscaler._lrFlowHeight
+ OBJC_IVAR_$_FlowUpscaler._lrFlowWidth
+ OBJC_IVAR_$_FlowUpscaler._lrRgb
+ OBJC_IVAR_$_FlowUpscaler._lrRgbTexture
+ OBJC_IVAR_$_FlowUpscaler._rgb1
+ OBJC_IVAR_$_FlowUpscaler._rgb1Texture
+ OBJC_IVAR_$_FlowUpscaler._rgb2
+ OBJC_IVAR_$_FlowUpscaler._rgb2Texture
+ OBJC_IVAR_$_FlowUpscaler._signPostId
+ OBJC_IVAR_$_MotionBlur._commandQueue
+ OBJC_IVAR_$_MotionBlur._device
+ OBJC_IVAR_$_MotionBlur._flowToVelocityKernel
+ OBJC_IVAR_$_MotionBlur._library
+ OBJC_IVAR_$_MotionBlur._logger
+ OBJC_IVAR_$_MotionBlur._neighborMaxVelocityKernel
+ OBJC_IVAR_$_MotionBlur._pipelineLibrary
+ OBJC_IVAR_$_MotionBlur._searchRange
+ OBJC_IVAR_$_MotionBlur._tileMaxVelocityKernel
+ OBJC_IVAR_$_MotionBlur._tileSize
+ OBJC_IVAR_$_MotionBlur._timeScale
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._colorPixelBufferRGBA
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._device
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._downscaledColorBuffers
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._flowHeight
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._flowUpscaler
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._flowWidth
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._frameIndex
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._imageScaler
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._inputHeight
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._inputWidth
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._logger
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._opticalFlowConfiguration
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._opticalFlowEstimator
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._preScaledFlowTexture
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._preUpscaledFlow
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._prevColorPixelBufferRGBA
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._tmpPixelBufferRGBA
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._upscaleFlow
+ OBJC_IVAR_$_MotionBlurOpticalFlowEstimator._usage
+ OBJC_IVAR_$_MotionBlurProcessor._device
+ OBJC_IVAR_$_MotionBlurProcessor._height
+ OBJC_IVAR_$_MotionBlurProcessor._logger
+ OBJC_IVAR_$_MotionBlurProcessor._searchRange
+ OBJC_IVAR_$_MotionBlurProcessor._tileSize
+ OBJC_IVAR_$_MotionBlurProcessor._timeScale
+ OBJC_IVAR_$_MotionBlurProcessor._width
+ OBJC_IVAR_$_NeuFlow._adaptationCorrelationTexture
+ OBJC_IVAR_$_NeuFlow._ane1
+ OBJC_IVAR_$_NeuFlow._ane2
+ OBJC_IVAR_$_NeuFlow._ane3
+ OBJC_IVAR_$_NeuFlow._baseLayerHeight
+ OBJC_IVAR_$_NeuFlow._baseLayerWidth
+ OBJC_IVAR_$_NeuFlow._contextChannels
+ OBJC_IVAR_$_NeuFlow._correlationBuffer
+ OBJC_IVAR_$_NeuFlow._correlationTexture
+ OBJC_IVAR_$_NeuFlow._feature0Texture
+ OBJC_IVAR_$_NeuFlow._feature1Texture
+ OBJC_IVAR_$_NeuFlow._featureChannels
+ OBJC_IVAR_$_NeuFlow._flowTexture
+ OBJC_IVAR_$_NeuFlow._logger
+ OBJC_IVAR_$_NeuFlow._sharedEvent
+ OBJC_IVAR_$_NeuFlow._sharedEventListener
+ OBJC_IVAR_$_NeuFlow._signalValue
+ OBJC_IVAR_$_NeuFlow._synchronizationQueue
+ OBJC_IVAR_$_NeuFlow._totalIteration
+ OBJC_IVAR_$_NeuFlow._warpedFeature
+ OBJC_IVAR_$_Normalization._bypassStatistics
+ OBJC_IVAR_$_Normalization._denormalizeToMonochromeKernel
+ OBJC_IVAR_$_Normalization._normalizeMonochromeToPlanarKernel
+ OBJC_IVAR_$_OpticalFlow._taskCompletionSemaphore
+ OBJC_IVAR_$_OpticalFlow._taskCompletionUpdateQueue
+ OBJC_IVAR_$_OpticalFlow._taskCompletionWaitQueue
+ OBJC_IVAR_$_OpticalFlow._totalTasks
+ OBJC_IVAR_$_OpticalFlow._totalTasksCompleted
+ OBJC_IVAR_$_OpticalFlowE5._alignFlowSize
+ OBJC_IVAR_$_OpticalFlowE5._flowOutputLevel
+ OBJC_IVAR_$_OpticalFlowE5._level3Flow
+ OBJC_IVAR_$_OpticalFlowE5._networkInputSize
+ OBJC_IVAR_$_OpticalFlowE5._networkOutputSize
+ OBJC_IVAR_$_OpticalFlowE5._opticalFlowModel
+ OBJC_IVAR_$_OpticalFlowE5._sharedEvent
+ OBJC_IVAR_$_OpticalFlowE5._sharedEventListener
+ OBJC_IVAR_$_OpticalFlowE5._signalValue
+ OBJC_IVAR_$_OpticalFlowE5._synchronizationQueue
+ _CFRetain
+ _FRCGetE5UsageFromSize
+ _IORegistryEntryCreateCFProperty
+ _IORegistryEntryFromPath
+ _IOSurfaceGetBytesPerRow
+ _IOSurfaceGetHeight
+ _OBJC_CLASS_$_E5Model
+ _OBJC_CLASS_$_FlowUpscaler
+ _OBJC_CLASS_$_IOSurfaceSharedEventListener
+ _OBJC_CLASS_$_MotionBlur
+ _OBJC_CLASS_$_MotionBlurOpticalFlowEstimator
+ _OBJC_CLASS_$_MotionBlurProcessor
+ _OBJC_CLASS_$_NSRegularExpression
+ _OBJC_CLASS_$_NeuFlow
+ _OBJC_METACLASS_$_E5Model
+ _OBJC_METACLASS_$_FlowUpscaler
+ _OBJC_METACLASS_$_MotionBlur
+ _OBJC_METACLASS_$_MotionBlurOpticalFlowEstimator
+ _OBJC_METACLASS_$_MotionBlurProcessor
+ _OBJC_METACLASS_$_NeuFlow
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ __110-[OpticalFlow estimateTwoWayFlowFromFirstFeatures:secondFeature:storage:outputForwardFlow:outputBackwardFlow:]_block_invoke.51
+ __124-[OpticalFlow flowAdaptationFirstFrame:secondFrame:inputFlowForward:inputFlowBackward:outputFlowForward:outputFlowBackward:]_block_invoke.60
+ __133-[OpticalFlow estimateStageFlowFromFirstFeatures:secondFeature:storage:baseStage:startLevel:lastLevel:startFlow:outputFlow:callback:]_block_invoke.44
+ __24-[E5Model executeAsync:]_block_invoke.cold.1
+ __24-[E5Model executeAsync:]_block_invoke.cold.2
+ __51-[OpticalFlow postProcessFlow:outputFlow:callback:]_block_invoke.38
+ __89-[Normalization normalizeFramesFirstInput:secondInput:firstOutput:secondOutput:callback:]_block_invoke.94
+ __OBJC_$_INSTANCE_METHODS_E5Model
+ __OBJC_$_INSTANCE_METHODS_FlowUpscaler
+ __OBJC_$_INSTANCE_METHODS_MotionBlur
+ __OBJC_$_INSTANCE_METHODS_MotionBlurOpticalFlowEstimator
+ __OBJC_$_INSTANCE_METHODS_MotionBlurProcessor
+ __OBJC_$_INSTANCE_METHODS_NeuFlow
+ __OBJC_$_INSTANCE_VARIABLES_E5Model
+ __OBJC_$_INSTANCE_VARIABLES_FlowUpscaler
+ __OBJC_$_INSTANCE_VARIABLES_MotionBlur
+ __OBJC_$_INSTANCE_VARIABLES_MotionBlurOpticalFlowEstimator
+ __OBJC_$_INSTANCE_VARIABLES_MotionBlurProcessor
+ __OBJC_$_INSTANCE_VARIABLES_NeuFlow
+ __OBJC_$_PROP_LIST_Backwarp
+ __OBJC_$_PROP_LIST_E5Model
+ __OBJC_$_PROP_LIST_FRCMetalBase
+ __OBJC_$_PROP_LIST_FlowUpscaler
+ __OBJC_$_PROP_LIST_MotionBlurOpticalFlowEstimator
+ __OBJC_$_PROP_LIST_NeuFlow
+ __OBJC_CLASS_RO_$_E5Model
+ __OBJC_CLASS_RO_$_FlowUpscaler
+ __OBJC_CLASS_RO_$_MotionBlur
+ __OBJC_CLASS_RO_$_MotionBlurOpticalFlowEstimator
+ __OBJC_CLASS_RO_$_MotionBlurProcessor
+ __OBJC_CLASS_RO_$_NeuFlow
+ __OBJC_METACLASS_RO_$_E5Model
+ __OBJC_METACLASS_RO_$_FlowUpscaler
+ __OBJC_METACLASS_RO_$_MotionBlur
+ __OBJC_METACLASS_RO_$_MotionBlurOpticalFlowEstimator
+ __OBJC_METACLASS_RO_$_MotionBlurProcessor
+ __OBJC_METACLASS_RO_$_NeuFlow
+ ___133-[OpticalFlow estimateStageFlowFromFirstFeatures:secondFeature:storage:baseStage:startLevel:lastLevel:startFlow:outputFlow:callback:]_block_invoke
+ ___158-[OpticalFlow estimateFlowLevel:withEstimator:firstFeatures:secondFeatures:correlation:upscaledFlow:warpedImage:prevFlow:outputFlow:callback:waitForComplete:]_block_invoke
+ ___24-[E5Model executeAsync:]_block_invoke
+ ___31-[OpticalFlow updateCompletion]_block_invoke
+ ___46-[FRCOpticalFlowEstimator opticalFlowFrom:to:]_block_invoke
+ ___51-[OpticalFlow postProcessFlow:outputFlow:callback:]_block_invoke
+ ___53-[OpticalFlow waitForAllTaskCompletionAsynchronously]_block_invoke
+ ___53-[OpticalFlow waitForAllTaskCompletionAsynchronously]_block_invoke_2
+ ___54-[FRCLivePhotoMetadataReader parseStillImageMetadata:]_block_invoke
+ ___58-[FlowUpscaler upscaleRefinedFloV2With:RGB:lrFlow:output:]_block_invoke
+ ___59-[NeuFlow opticalFlowFirstFrame:secondFrame:flow:callback:]_block_invoke
+ ___60-[FRCLivePhotoMetadataReader createMetadataAdaptorForAsset:]_block_invoke
+ ___63-[OpticalFlow opticalFlowFirstFrame:secondFrame:flow:callback:]_block_invoke
+ ___69-[FRCOpticalFlowEstimator opticalFlowFrom:to:flow:completionHandler:]_block_invoke
+ ___71-[OpticalFlowE5 encodeConvertLinearBuffer:toPixelBuffer:commandBuffer:]_block_invoke
+ ___78-[FlowUpscaler flowUpscalingFromImage:inputFlow:outputFlow:completionHandler:]_block_invoke
+ ___79-[OpticalFlow reshuffleFlow:previousFlow:destination:callback:waitForComplete:]_block_invoke
+ ___84-[OpticalFlow opticalFlowFirstFrame:secondFrame:flowForward:flowBackward:reUseFlow:]_block_invoke
+ ___87-[OpticalFlow estimateFlowFromFirstFeatures:secondFeature:storage:outputFlow:callback:]_block_invoke
+ ___87-[OpticalFlow estimateFlowFromFirstFeatures:secondFeature:storage:outputFlow:callback:]_block_invoke_2
+ ___94-[OpticalFlowE5 opticalFlowFirstFrame:secondFrame:originalFirst:originalSecond:flow:callback:]_block_invoke
+ ___GetLog_block_invoke
+ ___NSDictionary0__struct
+ ___block_descriptor_40_e5_v8?0l
+ ___block_descriptor_40_e8_32bs_e5_v8?0l
+ ___block_descriptor_41_e8_32bs_e5_v8?0l
+ ___block_descriptor_48_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_48_e8_32s40r_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e5_v8?0l
+ ___block_descriptor_48_e8_32s_e14_v28?0Q8Q16i24l
+ ___block_descriptor_49_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_64_e8_32s_e33_v24?0"IOSurfaceSharedEvent"8Q16l
+ ___copy_helper_block_e8_32s40b
+ ___copy_helper_block_e8_32s40r
+ ___destroy_helper_block_e8_32s40r
+ __os_signpost_emit_with_name_impl
+ _createBufferFromFile
+ _createFP16TextureFromIOSurface
+ _dispatch_async
+ _e5rt_async_event_create_from_iosurface_shared_event
+ _e5rt_async_event_set_active_future_value
+ _e5rt_buffer_object_create_from_iosurface
+ _e5rt_e5_compiler_options_set_mil_entry_points
+ _e5rt_execution_stream_submit_async
+ _e5rt_program_library_get_function_names
+ _e5rt_program_library_get_num_functions
+ _getSoCGeneration
+ _gettimeofday
+ _isCopyNecessaryForCVtoTextureArray
+ _kIOMainPortDefault
+ _objc_msgSend$EnableGpuWaitForComplete
+ _objc_msgSend$IOSurfaceSharedEvent
+ _objc_msgSend$adaptationLayerFeature0
+ _objc_msgSend$adaptationLayerFeature1
+ _objc_msgSend$adaptationLayerInputConcatenatedCostVolume
+ _objc_msgSend$adaptationLayerOutputFlow
+ _objc_msgSend$allocateHRFlowBufferWithHrWidth:hrHeight:
+ _objc_msgSend$allocateInternalBuffersWithLrWidth:lrHeight:hrWidth:hrHeight:
+ _objc_msgSend$allocateTextures
+ _objc_msgSend$blit
+ _objc_msgSend$checkFlowLevel
+ _objc_msgSend$commandBufferWait:flag:
+ _objc_msgSend$commandQueue
+ _objc_msgSend$compare:
+ _objc_msgSend$computeCorrelationForAdaptationLayerToCommandBuffer:
+ _objc_msgSend$computeCorrelationToCommandBufferSurface:iterationCount:
+ _objc_msgSend$computeCorrelationWithFirstFeature:secondFeature:flow:warpedFeature:correleation:toCommandBuffer:
+ _objc_msgSend$computeCorrelationWithFirstFeatureSurface:secondFeatureSurface:flowSurface:correleationSurface:toCommandBufferSurface:
+ _objc_msgSend$computeFlowWithIterationAsync:toCommandBuffer:
+ _objc_msgSend$computeFlowWithIterationSync:
+ _objc_msgSend$computePipelineStateFor:withConstants:
+ _objc_msgSend$copyLinearBuffer:toLinearBuffer:commandBuffer:
+ _objc_msgSend$copyLinearBuffer:toTexture:commandBuffer:
+ _objc_msgSend$copyTexture:toLinearBuffer:commandBuffer:
+ _objc_msgSend$correlation
+ _objc_msgSend$createFunctionListFromLibrary
+ _objc_msgSend$createNetworkModules
+ _objc_msgSend$createWithWidth:height:pixelFormat:
+ _objc_msgSend$description
+ _objc_msgSend$encode5x5ToCommandBuffer:first:second:flow:destination:
+ _objc_msgSend$encodeComputeRGBandFlowEdgeToCommandBuffer:rgb:flow:destination:edgeThresh:
+ _objc_msgSend$encodeConvertLinearBuffer:toPixelBuffer:commandBuffer:
+ _objc_msgSend$encodeDeblockToCommandBuffer:flow:output:upscaleFactor:
+ _objc_msgSend$encodeDilateEdgeMapToCommandBuffer:input:destination:
+ _objc_msgSend$encodeDownscaleImageToCommandBuffer:input:output:
+ _objc_msgSend$encodeHighUpscaleToCommandBuffer:lrFlow:rgbFlowEdge:hrImage:flow1:flow2:rgb1:rgb2:internalResult:hrFlow:
+ _objc_msgSend$encodeLowResClusterToCommandBuffer:lrFlow:lrImage:rgbFlowEdge:flow1:flow2:rgb1:rgb2:internalResult:
+ _objc_msgSend$encodeNeighborMaxFlowWithCommandBuffer:tileMax:searchRange:neighborMax:
+ _objc_msgSend$encodeStream
+ _objc_msgSend$encodeTileMaxVelocityWithCommandBuffer:velocity:tileSize:tileMax:
+ _objc_msgSend$encodeToCommandBuffer:first:second:destination:scaleInput:
+ _objc_msgSend$encodeToCommandBuffer:source:flow:destination:
+ _objc_msgSend$encodeVelocityForMotionBlurWithCommandBuffer:displacement:velocity:timeScale:tileSize:searchRange:
+ _objc_msgSend$estimateFlowFromFirstFeatures:secondFeature:storage:outputFlow:callback:
+ _objc_msgSend$estimateFlowLevel:withEstimator:firstFeatures:secondFeatures:correlation:upscaledFlow:warpedImage:prevFlow:outputFlow:callback:waitForComplete:
+ _objc_msgSend$estimateStageFlowFromFirstFeatures:secondFeature:storage:baseStage:startLevel:lastLevel:startFlow:outputFlow:callback:
+ _objc_msgSend$executeANEPart1
+ _objc_msgSend$executeANEPart2
+ _objc_msgSend$executeAdaptationLayer
+ _objc_msgSend$executeAsync:
+ _objc_msgSend$executeSync
+ _objc_msgSend$firstInput
+ _objc_msgSend$firstInputSurface
+ _objc_msgSend$firstMatchInString:options:range:
+ _objc_msgSend$flowUpscalingFromImage:inputFlow:outputFlow:completionHandler:
+ _objc_msgSend$functionName:
+ _objc_msgSend$getPortShape:width:height:channels:bytesPerComponent:
+ _objc_msgSend$initWithCapacity:
+ _objc_msgSend$initWithData:encoding:
+ _objc_msgSend$initWithLrWidth:lrHeight:hrWidth:hrHeight:
+ _objc_msgSend$initWithMode:mtlDevice:commandQueue:
+ _objc_msgSend$initWithModel:
+ _objc_msgSend$initWithUsage:qualityMode:normalizationMode:
+ _objc_msgSend$initWithWidth:height:commandQueue:e5Model:
+ _objc_msgSend$initWithWidth:height:e5Model:
+ _objc_msgSend$initWithWidth:height:useE5Model:
+ _objc_msgSend$initialContext
+ _objc_msgSend$initialFeature0
+ _objc_msgSend$initialFeature1
+ _objc_msgSend$initialFlow
+ _objc_msgSend$initializeFunction:
+ _objc_msgSend$initializeFunctionForUsage:
+ _objc_msgSend$initializeLibrary:
+ _objc_msgSend$initializeModels
+ _objc_msgSend$inputDownsampling
+ _objc_msgSend$inputIOSurface:
+ _objc_msgSend$inputSize:
+ _objc_msgSend$isE5OnlyResulution
+ _objc_msgSend$linearTextureArrayAlignmentBytes
+ _objc_msgSend$linearTextureArrayAlignmentSlice
+ _objc_msgSend$loadTracksWithMediaType:completionHandler:
+ _objc_msgSend$localizedCaseInsensitiveContainsString:
+ _objc_msgSend$matchFlow:toFullSizeFlow:callback:
+ _objc_msgSend$modelName
+ _objc_msgSend$newComputePipelineStateWithDescriptor:error:
+ _objc_msgSend$opticalFlowFirstFrame:secondFrame:flow:callback:
+ _objc_msgSend$opticalFlowFirstFrame:secondFrame:originalFirst:originalSecond:flow:callback:
+ _objc_msgSend$opticalFlowFrom:to:
+ _objc_msgSend$opticalFlowFrom:to:flow:completionHandler:
+ _objc_msgSend$outputIOSurface:
+ _objc_msgSend$outputSize:
+ _objc_msgSend$postProcessFlow:outputFlow:callback:
+ _objc_msgSend$rangeAtIndex:
+ _objc_msgSend$regularExpressionWithPattern:options:error:
+ _objc_msgSend$releaseBufferAndTexture
+ _objc_msgSend$releaseE5Resoruces
+ _objc_msgSend$reshuffleFlow:previousFlow:destination:callback:waitForComplete:
+ _objc_msgSend$secondInput
+ _objc_msgSend$secondInputSurface
+ _objc_msgSend$secondStageInputCorrelation
+ _objc_msgSend$secondStageInputFlow
+ _objc_msgSend$secondStageInputUpdatedContext
+ _objc_msgSend$secondStageOutputContext
+ _objc_msgSend$secondStageOutputFlow
+ _objc_msgSend$setAdaptationLayerInputFlow:
+ _objc_msgSend$setCommandQueue:
+ _objc_msgSend$setDeviceType:
+ _objc_msgSend$setE5Model:
+ _objc_msgSend$setIOSurfaceSharedEvent:
+ _objc_msgSend$setInputIOSurface:index:
+ _objc_msgSend$setLabel:
+ _objc_msgSend$setMipmapLevelCount:
+ _objc_msgSend$setMode:
+ _objc_msgSend$setModelFromDefaults
+ _objc_msgSend$setObject:atIndexedSubscript:
+ _objc_msgSend$setOutputPixelFormat:
+ _objc_msgSend$setPipelineLibrary:
+ _objc_msgSend$setSecondStageInputInitialContext:
+ _objc_msgSend$setStreamingMode:
+ _objc_msgSend$substringWithRange:
+ _objc_msgSend$updateCompletion
+ _objc_msgSend$updateFlowSizeForLevel3
+ _objc_msgSend$upscaleFinalFlow:outFlow:commandBuffer:
+ _objc_msgSend$upscaleRefinedFloV2With:RGB:lrFlow:output:
+ _objc_msgSend$waitForAllTaskCompletionAsynchronously
+ _objc_msgSend$waitForCompletion
+ _object_getClassName
+ _os_signpost_enabled
+ _os_signpost_id_generate
- -[FRCOpticalFlowEstimator matchFlow:]
- -[FRCOpticalFlowEstimator matchFlow:toFullSizeFlow:]
- -[OpticalFlow estimateFlowLevel:withEstimator:firstFeatures:secondFeatures:correlation:upscaledFlow:warpedImage:prevFlow:outputFlow:waitForComplete:]
- -[OpticalFlow estimateStageFlowFromFirstFeatures:secondFeature:storage:baseStage:startLevel:lastLevel:startFlow:outputFlow:]
- -[OpticalFlow postProcessFlow:outputFlow:]
- -[OpticalFlow reshuffleFlow:previousFlow:destination:waitForComplete:]
- -[OpticalFlowE5 allocateBufferObjects]
- -[OpticalFlowE5 bindPorts]
- -[OpticalFlowE5 buildLibraryForModel:]
- -[OpticalFlowE5 buildLibraryForModel:].cold.1
- -[OpticalFlowE5 buildLibraryFromE5BundleForModel:]
- -[OpticalFlowE5 buildLibraryFromE5BundleForModel:].cold.1
- -[OpticalFlowE5 createFP16TextureFromIOSurface:width:height:channels:]
- -[OpticalFlowE5 encodeConvertLinearBuffer:toPixelBuffer:]
- -[OpticalFlowE5 executeModel]
- -[OpticalFlowE5 executeModel].cold.1
- -[OpticalFlowE5 getPortNames]
- -[OpticalFlowE5 initializeModel:]
- -[OpticalFlowE5 initializeModel:].cold.1
- -[OpticalFlowE5 opticalFlowFirstFrame:secondFrame:originalFirst:originalSecond:flow:]
- -[OpticalFlowE5 releaseBufferObjects]
- -[OpticalFlowE5 resetStream:]
- GCC_except_table29
- OBJC_IVAR_$_FRCOpticalFlowEstimator._bypassInputNormalization
- OBJC_IVAR_$_OpticalFlowE5._backwarp
- OBJC_IVAR_$_OpticalFlowE5._fidelityWeightBufferObject
- OBJC_IVAR_$_OpticalFlowE5._function
- OBJC_IVAR_$_OpticalFlowE5._inputBufferObject
- OBJC_IVAR_$_OpticalFlowE5._inputPortNames
- OBJC_IVAR_$_OpticalFlowE5._inputSize
- OBJC_IVAR_$_OpticalFlowE5._input_ports
- OBJC_IVAR_$_OpticalFlowE5._library
- OBJC_IVAR_$_OpticalFlowE5._num_input_ports
- OBJC_IVAR_$_OpticalFlowE5._operation
- OBJC_IVAR_$_OpticalFlowE5._outputBufferObject
- OBJC_IVAR_$_OpticalFlowE5._outputPortName
- OBJC_IVAR_$_OpticalFlowE5._outputSize
- OBJC_IVAR_$_OpticalFlowE5._output_port
- OBJC_IVAR_$_OpticalFlowE5._stream
- OBJC_IVAR_$_OpticalFlowE5._subsampledOriginalFirst
- OBJC_IVAR_$_OpticalFlowE5._subsampledOriginalSecond
- _FRCGetUsageFromSizeE5
- __110-[OpticalFlow estimateTwoWayFlowFromFirstFeatures:secondFeature:storage:outputForwardFlow:outputBackwardFlow:]_block_invoke.42
- __124-[OpticalFlow flowAdaptationFirstFrame:secondFrame:inputFlowForward:inputFlowBackward:outputFlowForward:outputFlowBackward:]_block_invoke.49
- __89-[Normalization normalizeFramesFirstInput:secondInput:firstOutput:secondOutput:callback:]_block_invoke.88
- ___149-[OpticalFlow estimateFlowLevel:withEstimator:firstFeatures:secondFeatures:correlation:upscaledFlow:warpedImage:prevFlow:outputFlow:waitForComplete:]_block_invoke
- ___42-[OpticalFlow postProcessFlow:outputFlow:]_block_invoke
- _e5rt_async_event_create
- _getPortShape
- _objc_msgSend$bundleWithIdentifier:
- _objc_msgSend$createFP16TextureFromIOSurface:width:height:channels:
- _objc_msgSend$encodeConvertLinearBuffer:toPixelBuffer:
- _objc_msgSend$encodeUnormNormalize:destination:toCommandBuffer:
- _objc_msgSend$estimateFlowLevel:withEstimator:firstFeatures:secondFeatures:correlation:upscaledFlow:warpedImage:prevFlow:outputFlow:waitForComplete:
- _objc_msgSend$estimateStageFlowFromFirstFeatures:secondFeature:storage:baseStage:startLevel:lastLevel:startFlow:outputFlow:
- _objc_msgSend$executeModel
- _objc_msgSend$initializeModel:
- _objc_msgSend$matchFlow:toFullSizeFlow:
- _objc_msgSend$opticalFlowFirstFrame:secondFrame:flow:
- _objc_msgSend$opticalFlowFirstFrame:secondFrame:originalFirst:originalSecond:flow:
- _objc_msgSend$postProcessFlow:outputFlow:
- _objc_msgSend$releaseAdaptationLayerStorage
- _objc_msgSend$reshuffleFlow:previousFlow:destination:waitForComplete:
- _objc_retainAutoreleaseReturnValue
- getPortShape.cold.1

```
