## MPSNDArray

> `/System/Library/Frameworks/MetalPerformanceShaders.framework/Versions/A/Frameworks/MPSNDArray.framework/Versions/A/MPSNDArray`

```diff

-129.2.0.0.0
-  __TEXT.__text: 0x1093c8
-  __TEXT.__auth_stubs: 0xa40
-  __TEXT.__objc_methlist: 0x6aac
-  __TEXT.__const: 0x83bc8
-  __TEXT.__gcc_except_tab: 0x3ef8
-  __TEXT.__cstring: 0xf0c0
-  __TEXT.__unwind_info: 0x18a8
+129.3.8.1.0
+  __TEXT.__text: 0x10ff50
+  __TEXT.__auth_stubs: 0xa90
+  __TEXT.__objc_methlist: 0x6ab4
+  __TEXT.__const: 0x89588
+  __TEXT.__gcc_except_tab: 0x41c8
+  __TEXT.__cstring: 0xf864
+  __TEXT.__unwind_info: 0x18c0
   __TEXT.__eh_frame: 0x68
   __TEXT.__objc_classname: 0x1c59
-  __TEXT.__objc_methname: 0x6ce6
-  __TEXT.__objc_methtype: 0x1ec3
-  __TEXT.__objc_stubs: 0x3400
-  __DATA_CONST.__got: 0x2f0
-  __DATA_CONST.__const: 0xec90
+  __TEXT.__objc_methname: 0x6ddc
+  __TEXT.__objc_methtype: 0x1ef1
+  __TEXT.__objc_stubs: 0x34a0
+  __DATA_CONST.__got: 0x340
+  __DATA_CONST.__const: 0xef30
   __DATA_CONST.__objc_classlist: 0x848
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1568
+  __DATA_CONST.__objc_selrefs: 0x1588
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x820
-  __AUTH_CONST.__auth_got: 0x530
+  __AUTH_CONST.__auth_got: 0x558
   __AUTH_CONST.__auth_ptr: 0x50
-  __AUTH_CONST.__const: 0x3f60
-  __AUTH_CONST.__cfstring: 0x6c00
-  __AUTH_CONST.__objc_const: 0xe8b8
+  __AUTH_CONST.__const: 0x4008
+  __AUTH_CONST.__cfstring: 0x7040
+  __AUTH_CONST.__objc_const: 0xe918
   __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0x6ac
+  __DATA.__objc_ivar: 0x6b8
   __DATA.__data: 0x9c4
-  __DATA.__bss: 0x5d8
+  __DATA.__bss: 0x600
   __DATA_DIRTY.__objc_data: 0x5280
-  __DATA_DIRTY.__bss: 0x88
+  __DATA_DIRTY.__bss: 0x78
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOSurface.framework/Versions/A/IOSurface
   - /System/Library/Frameworks/Metal.framework/Versions/A/Metal
   - /System/Library/Frameworks/MetalPerformanceShaders.framework/Versions/A/Frameworks/MPSCore.framework/Versions/A/MPSCore
+  - /System/Library/Frameworks/MetalPerformanceShaders.framework/Versions/A/Frameworks/MPSHost.framework/Versions/A/MPSHost
   - /System/Library/Frameworks/MetalPerformanceShaders.framework/Versions/A/Frameworks/MPSMatrix.framework/Versions/A/MPSMatrix
   - /System/Library/PrivateFrameworks/MetalTools.framework/Versions/A/MetalTools
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2B1A2A36-F3B6-3B4E-BDC8-45175E603214
-  Functions: 2254
-  Symbols:   5307
+  UUID: B3D5A27E-7131-3748-A1B3-7F30448339E0
+  Functions: 2260
+  Symbols:   5336
   CStrings:  0
 
Symbols:
+ -[MPSNDArrayConvolution2D encodePreProcessingToCommandEncoder:commandBuffer:sourceArrays:destinationArray:kernelDAGObject:]
+ -[MPSNDArrayConvolution2DGradientWithInput encodePreProcessingToCommandEncoder:commandBuffer:sourceArrays:sourceGradientArray:destinationArray:kernelDAGObject:]
+ -[MPSNDArrayMultiaryGradientKernel encodePreProcessingToCommandEncoder:commandBuffer:sourceArrays:sourceGradientArray:destinationArray:kernelDAGObject:]
+ -[MPSNDArrayQuantizedConvolution encodePreProcessingToCommandEncoder:commandBuffer:sourceArrays:destinationArray:kernelDAGObject:]
+ -[MPSNDArrayScaledDotProductAttention encodePreProcessingToCommandEncoder:commandBuffer:sourceArrays:destinationArray:kernelDAGObject:]
+ -[MPSNDArrayScaledDotProductAttention initWithDevice:kernelType:sourceCount:]
+ GCC_except_table100
+ GCC_except_table102
+ GCC_except_table128
+ GCC_except_table149
+ GCC_except_table41
+ GCC_except_table44
+ GCC_except_table45
+ GCC_except_table50
+ GCC_except_table56
+ GCC_except_table65
+ GCC_except_table69
+ GCC_except_table88
+ OBJC_IVAR_$_MPSNDArrayConvolution2D._srcDataFormat
+ _MergedGlobals.1
+ _MergedGlobals.13
+ _OBJC_CLASS_$_MPSNDArrayConvolution2DGradientWithInputHost
+ _OBJC_CLASS_$_MPSNDArrayConvolution2DGradientWithWeightsHost
+ _OBJC_CLASS_$_MPSNDArrayConvolution2DHost
+ _OBJC_CLASS_$_MPSNDArrayDepthwiseConvolutionKernelHost
+ _OBJC_CLASS_$_MPSNDArrayHammingDistanceKernelHost
+ _OBJC_CLASS_$_MPSNDArrayMatrixMultiplicationGradientHost
+ _OBJC_CLASS_$_MPSNDArrayMatrixMultiplicationHost
+ _OBJC_CLASS_$_MPSNDArrayMultiaryBaseHost
+ _OBJC_CLASS_$_MPSNDArrayQuantizedScaledDotProductAttentionHost
+ _OBJC_CLASS_$_MPSNDArrayScaledDotProductAttentionHost
+ __Z12setDTypeEnum11MPSDataType
+ __Z25_A18HeuristicFor10CoreGPUR22MPSNDArrayA18MatMulKeyP32MPSMatMulAutoTuningParametersA18
+ __ZL10splitAliasPU27objcproto16MTLCommandBuffer11objc_objectPK10MPSNDArrayDv16_jmS4_
+ __ZL15canAliasToShapePK10MPSNDArrayDv16_jmRS2_Rb
+ __ZL27getWinogradA18PrecisionModeP9MPSKernel11MPSDataTypeS1_S1_
+ __ZN12MPSKernelDAG12getDimSizeOpEmRKNSt3__16vectorIlNS0_9allocatorIlEEEE11MPSDataTypePKc
+ __ZN12MPSKernelDAG13greaterThanOpEP10BaseTensorS1_RKNSt3__16vectorIlNS2_9allocatorIlEEEE11MPSDataTypePKc
+ __ZN12MPSKernelDAG13subtractionOpEP10BaseTensorS1_RKNSt3__16vectorIlNS2_9allocatorIlEEEE11MPSDataTypePKc
+ __ZN12MPSKernelDAG15getCoordValueOpEmRKNSt3__16vectorIlNS0_9allocatorIlEEEE11MPSDataTypePKc
+ __ZN12MPSKernelDAG6castOpEP10BaseTensorRKNSt3__16vectorIlNS2_9allocatorIlEEEE11MPSDataTypePKc
+ __ZN12MPSKernelDAG8selectOpEP10BaseTensorS1_S1_RKNSt3__16vectorIlNS2_9allocatorIlEEEE11MPSDataTypePKc
+ __ZN29MPSNDArrayScanDeviceBehaviorsD0Ev
+ __ZN29MPSNDArrayScanDeviceBehaviorsD1Ev
+ __ZNK29MPSNDArrayScanDeviceBehaviors10getThreadsEv
+ __ZNK29MPSNDArrayScanDeviceBehaviors17EncodeNDArrayScanEPU35objcproto24MTLComputeCommandEncoder11objc_objectPU27objcproto16MTLCommandBuffer11objc_objectPK23NDArrayMultiaryCallInfoP9MPSDeviceP10MPSLibraryP8NSStringm23MPSNDArrayScanOperationmbb
+ __ZNK30MPSNDArrayMatMulDeviceBehavior30EncodeArrayMultiplyI4I2IntoF16EPKvPU35objcproto24MTLComputeCommandEncoder11objc_objectPU27objcproto16MTLCommandBuffer11objc_objectPK23NDArrayMultiaryCallInfo
+ __ZNK33MPSNDArrayMatMulA18DeviceBehavior33GetKernelDispatchParametersForKeyEP9MPSKernelR22MPSNDArrayA18MatMulKeyP32MPSMatMulAutoTuningParametersA18
+ __ZNK35MPSNDArrayConvolutionDeviceBehavior29DoInputsNeedPhysicalTransposeEP10MPSNDArrayP28NDArrayConvolutionEncodeData
+ __ZNK38MPSNDArrayConvolutionDeviceBehaviorA1429DoInputsNeedPhysicalTransposeEP10MPSNDArrayP28NDArrayConvolutionEncodeData
+ __ZNK38MPSNDArrayConvolutionDeviceBehaviorA1829DoInputsNeedPhysicalTransposeEP10MPSNDArrayP28NDArrayConvolutionEncodeData
+ __ZNSt3__16vectorIiNS_9allocatorIiEEE20__throw_length_errorB8ne200100Ev
+ __ZTV29MPSNDArrayScanDeviceBehaviors
+ __ZZ135-[MPSNDArrayScaledDotProductAttention encodePreProcessingToCommandEncoder:commandBuffer:sourceArrays:destinationArray:kernelDAGObject:]ENK3$_0clEP10MPSNDArray
+ __ZZNK30MPSNDArrayMatMulDeviceBehavior30EncodeArrayMultiplyI4I2IntoF16EPKvPU35objcproto24MTLComputeCommandEncoder11objc_objectPU27objcproto16MTLCommandBuffer11objc_objectPK23NDArrayMultiaryCallInfoE5table
+ ____ZL20MPSSDPAForceFallbackv_block_invoke
+ ____ZL28MPSSDPAAllowReducedPrecisionv_block_invoke
+ ____ZN33MPSNDArrayMatMulA18DeviceBehaviorC2EP9MPSDevicey_block_invoke
+ ___block_descriptor_40_e5_v8?0l
+ __block_literal_global.205
+ __block_literal_global.208
+ __block_literal_global.211
+ __block_literal_global.253
+ __block_literal_global.284
+ __block_literal_global.316
+ __block_literal_global.319
+ __block_literal_global.343
+ __block_literal_global.404
+ __block_literal_global.440
+ _matmulA18CTable
+ _matmulA18GTable
+ _matmulI4A18CTable
+ _matmulI4A18GTable
+ _objc_msgSend$encodePreProcessingToCommandEncoder:commandBuffer:sourceArrays:sourceGradientArray:destinationArray:kernelDAGObject:
+ _objc_msgSend$initWithDevice:kernelType:maskType:
+ _objc_msgSend$normFusionDescriptor
+ _objc_msgSend$supportsPostfixForDevice:environment:
+ _objc_msgSend$supportsPrefixForDevice:environment:
- -[MPSNDArrayMatrixMultiplication advanceAutoTuneIteration]
- -[MPSNDArrayMatrixMultiplication autoTuneIteration]
- -[MPSNDArrayMatrixMultiplication logNextAutoTuneParams]
- -[MPSNDArrayMatrixMultiplication setAutoTuneIteration:]
- -[MPSNDArrayMatrixMultiplication setLogNextAutoTuneParams:]
- GCC_except_table101
- GCC_except_table103
- GCC_except_table105
- GCC_except_table124
- GCC_except_table14
- GCC_except_table145
- GCC_except_table30
- GCC_except_table38
- GCC_except_table39
- GCC_except_table42
- GCC_except_table46
- GCC_except_table51
- GCC_except_table52
- GCC_except_table55
- GCC_except_table61
- GCC_except_table63
- GCC_except_table66
- GCC_except_table94
- _MergedGlobals.3
- _MergedGlobals.5
- __Z43EncodeQuantizedMatrixMultiplicationFallbackPKvPU35objcproto24MTLComputeCommandEncoder11objc_objectPU27objcproto16MTLCommandBuffer11objc_objectPK23NDArrayMultiaryCallInfo
- __ZL14matmulA18Table
- __ZL15canAliasToShapePK10MPSNDArrayDv16_jm
- __ZL16EncodeScanCommonPU35objcproto24MTLComputeCommandEncoder11objc_objectPU27objcproto16MTLCommandBuffer11objc_objectPK23NDArrayMultiaryCallInfoP9MPSDeviceP10MPSLibraryP8NSStringmjmbb
- __ZL28MPSNDArraySDPALogCommandLineP24MPSNDArrayMultiaryKernelPK23NDArrayMultiaryCallInfoNSt3__112basic_stringIcNS4_11char_traitsIcEENS4_9allocatorIcEEEE
- __ZL30IsOptimizedInt4KernelSupportedPK39MPSNDArrayQuantizedMatrixMultiplicationPK23NDArrayMultiaryCallInfo
- __ZN23MPSNDArrayScanBehaviorsD0Ev
- __ZN23MPSNDArrayScanBehaviorsD1Ev
- __ZNK10BaseTensor19GetDebugDescriptionERNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEE
- __ZNK13BaseOperation22GetNodeIdForBaseTensorERNSt3__13mapIPK10BaseTensorDv2_iNS0_4lessIS4_EENS0_9allocatorINS0_4pairIKS4_S5_EEEEEERiS4_b
- __ZNK13BaseOperation23DebugDescriptionPrivateERNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEERNS0_3mapIPK10BaseTensorDv2_iNS0_4lessISB_EENS4_INS0_4pairIKSB_SC_EEEEEERi
- __ZNK23MPSNDArrayScanBehaviors10getThreadsEv
- __ZNK30MPSNDArrayMatMulDeviceBehavior21EncodeArrayMultiplyI4EPKvPU35objcproto24MTLComputeCommandEncoder11objc_objectPU27objcproto16MTLCommandBuffer11objc_objectPK23NDArrayMultiaryCallInfo
- __ZNSt3__16__treeINS_12__value_typeIPK10BaseTensorDv2_iEENS_19__map_value_compareIS4_S6_NS_4lessIS4_EELb1EEENS_9allocatorIS6_EEE7destroyEPNS_11__tree_nodeIS6_PvEE
- __ZNSt3__19to_stringEl
- __ZTV23MPSNDArrayScanBehaviors
- __ZZNK30MPSNDArrayMatMulDeviceBehavior21EncodeArrayMultiplyI4EPKvPU35objcproto24MTLComputeCommandEncoder11objc_objectPU27objcproto16MTLCommandBuffer11objc_objectPK23NDArrayMultiaryCallInfoE5table
- ____ZL22MPSSDPAForceMatrixUnitv_block_invoke
- __block_literal_global.178
- __block_literal_global.181
- __block_literal_global.184
- __block_literal_global.223
- __block_literal_global.298
- __block_literal_global.301
- __block_literal_global.326
- __block_literal_global.422
- _winogradA18DTableSize
- _winogradA18GTableSize
- _winogradA19PTableSize

```
