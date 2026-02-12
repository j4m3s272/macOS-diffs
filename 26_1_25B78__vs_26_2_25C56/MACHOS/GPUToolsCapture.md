## GPUToolsCapture

> `/System/Library/PrivateFrameworks/GPUToolsCapture.framework/Versions/A/GPUToolsCapture`

```diff

-311.2.0.0.0
-  __TEXT.__text: 0x28d7a8
+312.4.0.0.0
+  __TEXT.__text: 0x28e608
   __TEXT.__auth_stubs: 0x16c0
-  __TEXT.__objc_stubs: 0x17c80
+  __TEXT.__objc_stubs: 0x17f80
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0x1352c
-  __TEXT.__const: 0x79b8
-  __TEXT.__cstring: 0x26c36
-  __TEXT.__gcc_except_tab: 0x2918
-  __TEXT.__objc_methname: 0x1c147
+  __TEXT.__objc_methlist: 0x1371c
+  __TEXT.__const: 0x79a8
+  __TEXT.__cstring: 0x26d38
+  __TEXT.__gcc_except_tab: 0x292c
+  __TEXT.__objc_methname: 0x1c260
   __TEXT.__objc_classname: 0x1a3b
-  __TEXT.__objc_methtype: 0xb58c
+  __TEXT.__objc_methtype: 0xb5b6
   __TEXT.__oslogstring: 0xedb
   __TEXT.__ustring: 0x20a
-  __TEXT.__unwind_info: 0x44d8
+  __TEXT.__unwind_info: 0x4560
   __DATA_CONST.__auth_got: 0xb78
   __DATA_CONST.__got: 0x828
   __DATA_CONST.__auth_ptr: 0x48
-  __DATA_CONST.__const: 0x1fd8
+  __DATA_CONST.__const: 0x2068
   __DATA_CONST.__cfstring: 0x3b40
   __DATA_CONST.__objc_classlist: 0x3a8
   __DATA_CONST.__objc_catlist: 0x10

   __DATA_CONST.__objc_dictobj: 0xa0
   __DATA_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__interpose: 0x80
-  __DATA.__objc_const: 0x1be38
-  __DATA.__objc_selrefs: 0x6f50
-  __DATA.__objc_ivar: 0xacc
+  __DATA.__objc_const: 0x1bf48
+  __DATA.__objc_selrefs: 0x6f78
+  __DATA.__objc_ivar: 0xae8
   __DATA.__objc_data: 0x2490
   __DATA.__data: 0x3b78
   __DATA.__thread_vars: 0x48

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 19856AA6-08FE-31E7-8D1C-534F9C5F3C12
-  Functions: 8042
-  Symbols:   48335
+  UUID: 3163D6D2-F306-3BBE-B5DD-49E779443915
+  Functions: 8088
+  Symbols:   48602
   CStrings:  0
 
Symbols:
+ -[CaptureMTL4Archive captureDevice]
+ -[CaptureMTL4Archive initWithBaseObject:captureDevice:]
+ -[CaptureMTL4Archive newComputePipelineStateWithDescriptor:dynamicLinkingDescriptor:error:]
+ -[CaptureMTL4Archive newComputePipelineStateWithDescriptor:error:]
+ -[CaptureMTL4Archive newRenderPipelineStateWithDescriptor:dynamicLinkingDescriptor:error:]
+ -[CaptureMTL4Archive newRenderPipelineStateWithDescriptor:error:]
+ -[CaptureMTL4BinaryFunction initWithBaseObject:captureArchive:]
+ -[CaptureMTL4Compiler newRenderPipelineStateBySpecializationWithDescriptor:pipeline:completionHandler:]
+ -[CaptureMTL4Compiler newRenderPipelineStateBySpecializationWithDescriptor:pipeline:error:]
+ -[CaptureMTL4ComputeCommandEncoder commandBatchIdOffset]
+ -[CaptureMTL4ComputeCommandEncoder commandBatchIdRangeMin:max:]
+ -[CaptureMTL4ComputeCommandEncoder setToolsDispatchBufferSPI:atIndex:]
+ -[CaptureMTL4ComputeCommandEncoder stages]
+ -[CaptureMTL4MachineLearningCommandEncoder commandBatchIdOffset]
+ -[CaptureMTL4MachineLearningCommandEncoder commandBatchIdRangeMin:max:]
+ -[CaptureMTL4RenderCommandEncoder commandBatchIdOffset]
+ -[CaptureMTL4RenderCommandEncoder commandBatchIdRangeMin:max:]
+ -[CaptureMTL4RenderCommandEncoder setToolsDispatchBufferSPI:atIndex:stages:]
+ -[CaptureMTLComputeCommandEncoder setToolsDispatchBufferSPI:atIndex:]
+ -[CaptureMTLComputePipelineState captureReflection]
+ -[CaptureMTLComputePipelineState initWithBaseObject:descriptor:captureArchive:]
+ -[CaptureMTLComputePipelineState initWithBaseObject:descriptor:dynamicLinkingDescriptor:captureArchive:]
+ -[CaptureMTLComputePipelineState newComputePipelineStateWithAdditionalBinaryFunctions:resourceIndices:error:]
+ -[CaptureMTLComputePipelineState setCaptureReflection:]
+ -[CaptureMTLDevice compileVisibleFunction:withDescriptor:completionHandler:]
+ -[CaptureMTLDevice mtlTensorFromGpuResourceID:]
+ -[CaptureMTLDevice newComputePipelineStateWithDescriptor:completionHandler:]
+ -[CaptureMTLDevice newPrecompiledComputePipelineStateWithDescriptor:options:pipelineCache:completionHandler:]
+ -[CaptureMTLDevice newPrecompiledRenderPipelineStateWithDescriptor:options:pipelineCache:completionHandler:]
+ -[CaptureMTLDevice newRenderPipelineStateWithTileDescriptor:completionHandler:]
+ -[CaptureMTLDevice queryTimestampFrequency]
+ -[CaptureMTLDevice sizeOfCounterHeapEntry:]
+ -[CaptureMTLDevice supportsNonUniformThreadgroupSize]
+ -[CaptureMTLFunction reflectionWithOptions:completionHandler:]
+ -[CaptureMTLIndirectRenderCommand setToolsDispatchBufferSPI:atIndex:stages:]
+ -[CaptureMTLLibrary reflectionForFunctionWithName:]
+ -[CaptureMTLLogState addLogHandler:]
+ -[CaptureMTLRenderCommandEncoder addSplitHandler:]
+ -[CaptureMTLRenderCommandEncoder setToolsDispatchBufferSPI:atIndex:stages:]
+ -[CaptureMTLRenderPipelineState captureReflection]
+ -[CaptureMTLRenderPipelineState initWithBaseObject:descriptor:captureArchive:]
+ -[CaptureMTLRenderPipelineState initWithBaseObject:descriptor:dynamicLinkingDescriptor:captureArchive:]
+ -[CaptureMTLRenderPipelineState setCaptureReflection:]
+ -[CaptureMTLTensor internalMTLBuffer]
+ /AppleInternal/Library/BuildRoots/4~CB4AugDoAD3CHWXSvmA1qv8D6La_0gJSLyNeQN0/Library/Caches/com.apple.xbs/Binaries/GPUToolsDevice/install/TempContent/Objects/GPUToolsFoundation.build/GPUToolsCapture.build/DerivedSources/
+ /AppleInternal/Library/BuildRoots/4~CB4AugDoAD3CHWXSvmA1qv8D6La_0gJSLyNeQN0/Library/Caches/com.apple.xbs/Binaries/GPUToolsDevice/install/TempContent/Objects/GPUToolsFoundation.build/GPUToolsCapture.build/Objects-normal/arm64e/GPUToolsCapture_lto.o
+ GCC_except_table1584
+ GCC_except_table1611
+ GCC_except_table1637
+ GCC_except_table1638
+ GCC_except_table1639
+ GCC_except_table1640
+ GCC_except_table1641
+ GCC_except_table1642
+ GCC_except_table1643
+ GCC_except_table1644
+ GCC_except_table1645
+ GCC_except_table1646
+ GCC_except_table1647
+ GCC_except_table1648
+ GCC_except_table1649
+ GCC_except_table1650
+ GCC_except_table1730
+ GCC_except_table1731
+ GCC_except_table1735
+ GCC_except_table1736
+ GCC_except_table1737
+ GCC_except_table1738
+ GCC_except_table1739
+ GCC_except_table1952
+ GCC_except_table1953
+ GCC_except_table1955
+ GCC_except_table1957
+ GCC_except_table1966
+ GCC_except_table2048
+ GCC_except_table2054
+ GCC_except_table2055
+ GCC_except_table2056
+ GCC_except_table2058
+ GCC_except_table2062
+ GCC_except_table2063
+ GCC_except_table2065
+ GCC_except_table2135
+ GCC_except_table2171
+ GCC_except_table3168
+ GCC_except_table3331
+ GCC_except_table3433
+ GCC_except_table3878
+ GCC_except_table3879
+ GCC_except_table4203
+ GCC_except_table4763
+ GCC_except_table4768
+ GCC_except_table4769
+ GCC_except_table4770
+ GCC_except_table4771
+ GCC_except_table4772
+ GCC_except_table4773
+ GCC_except_table4774
+ GCC_except_table4775
+ GCC_except_table4777
+ GCC_except_table4778
+ GCC_except_table4779
+ GCC_except_table4780
+ GCC_except_table4781
+ GCC_except_table4782
+ GCC_except_table4783
+ GCC_except_table4784
+ GCC_except_table4785
+ GCC_except_table4786
+ GCC_except_table4787
+ GCC_except_table4788
+ GCC_except_table4789
+ GCC_except_table4790
+ GCC_except_table4791
+ GCC_except_table4792
+ GCC_except_table4793
+ GCC_except_table4794
+ GCC_except_table4795
+ GCC_except_table4796
+ GCC_except_table4797
+ GCC_except_table4798
+ GCC_except_table4799
+ GCC_except_table4800
+ GCC_except_table4801
+ GCC_except_table4802
+ GCC_except_table4803
+ GCC_except_table4804
+ GCC_except_table4805
+ GCC_except_table4806
+ GCC_except_table4807
+ GCC_except_table4808
+ GCC_except_table4822
+ GCC_except_table663
+ GTAccelerationStructureDescriptorDownloader_processCopy.8086
+ GTAccelerationStructureDescriptorDownloader_processRefit.8087
+ GetStream.20645
+ OBJC_IVAR_$_CaptureMTL4Archive._captureDevice
+ OBJC_IVAR_$_CaptureMTL4BinaryFunction._captureArchive
+ OBJC_IVAR_$_CaptureMTL4CommandQueue._lastCommittedCaptureCommandBuffer
+ OBJC_IVAR_$_CaptureMTLComputePipelineState._captureArchive
+ OBJC_IVAR_$_CaptureMTLComputePipelineState._captureReflection
+ OBJC_IVAR_$_CaptureMTLRenderPipelineState._captureArchive
+ OBJC_IVAR_$_CaptureMTLRenderPipelineState._captureReflection
+ OBJC_IVAR_$_CaptureMTLTensor._captureBuffer
+ OBJC_IVAR_$_CaptureMTLTensor._parentTensor
+ RetainObjectForDescriptorDownloader.9704
+ StoreMTLCompileOptionsUsingEncode.17202
+ _DYTraceEncode_MTL4MachineLearningPipelineState_allocatedSize
+ _GTFenum_isMTL4SampledAccelerationStructureCall
+ _GTFenum_isMTL4SampledBlitCall
+ _SaveMTL4CopySparseBufferMappingOperation
+ _SaveMTL4CopySparseTextureMappingOperation
+ _SaveMTLShaderSamplingProgramInfo
+ __Block_byref_object_copy_.12010
+ __Block_byref_object_copy_.3962
+ __Block_byref_object_copy_.4571
+ __Block_byref_object_dispose_.12011
+ __Block_byref_object_dispose_.3963
+ __Block_byref_object_dispose_.4572
+ ___103-[CaptureMTL4Compiler newRenderPipelineStateBySpecializationWithDescriptor:pipeline:completionHandler:]_block_invoke
+ ___76-[CaptureMTLDevice newComputePipelineStateWithDescriptor:completionHandler:]_block_invoke
+ ___79-[CaptureMTLDevice newRenderPipelineStateWithTileDescriptor:completionHandler:]_block_invoke
+ ___block_descriptor_56_e8_32s40s48bs_e46_v24?0"<MTLRenderPipelineState>"8"NSError"16l
+ ___block_descriptor_64_e8_32s40s48s56bs_e46_v24?0"<MTLRenderPipelineState>"8"NSError"16l
+ ___block_descriptor_64_e8_32s40s48s56bs_e47_v24?0"<MTLComputePipelineState>"8"NSError"16l
+ __block_descriptor_tmp.15901
+ __block_literal_global.10550
+ __block_literal_global.11068
+ __block_literal_global.11083
+ __block_literal_global.12016
+ __block_literal_global.12462
+ __block_literal_global.15172
+ __block_literal_global.15808
+ __block_literal_global.16067
+ __block_literal_global.16079
+ __block_literal_global.1668
+ __block_literal_global.205
+ __block_literal_global.21038
+ __block_literal_global.2998
+ __block_literal_global.4394
+ __block_literal_global.4582
+ __block_literal_global.467
+ __block_literal_global.7501
+ __block_literal_global.8273
+ __block_literal_global.8703
+ __block_literal_global.9681
+ _objc_msgSend$addLogHandler:
+ _objc_msgSend$addSplitHandler:
+ _objc_msgSend$commandBatchIdOffset
+ _objc_msgSend$commandBatchIdRangeMin:max:
+ _objc_msgSend$compileVisibleFunction:withDescriptor:completionHandler:
+ _objc_msgSend$initWithBaseObject:captureArchive:
+ _objc_msgSend$initWithBaseObject:descriptor:captureArchive:
+ _objc_msgSend$initWithBaseObject:descriptor:dynamicLinkingDescriptor:captureArchive:
+ _objc_msgSend$internalMTLBuffer
+ _objc_msgSend$mtlTensorFromGpuResourceID:
+ _objc_msgSend$newComputePipelineStateWithAdditionalBinaryFunctions:resourceIndices:error:
+ _objc_msgSend$newComputePipelineStateWithDescriptor:completionHandler:
+ _objc_msgSend$newComputePipelineStateWithDescriptor:dynamicLinkingDescriptor:error:
+ _objc_msgSend$newComputePipelineStateWithDescriptor:error:
+ _objc_msgSend$newPrecompiledComputePipelineStateWithDescriptor:options:pipelineCache:completionHandler:
+ _objc_msgSend$newPrecompiledRenderPipelineStateWithDescriptor:options:pipelineCache:completionHandler:
+ _objc_msgSend$newRenderPipelineStateBySpecializationWithDescriptor:pipeline:completionHandler:
+ _objc_msgSend$newRenderPipelineStateBySpecializationWithDescriptor:pipeline:error:
+ _objc_msgSend$newRenderPipelineStateWithDescriptor:dynamicLinkingDescriptor:error:
+ _objc_msgSend$newRenderPipelineStateWithTileDescriptor:completionHandler:
+ _objc_msgSend$queryTimestampFrequency
+ _objc_msgSend$reflectionWithOptions:completionHandler:
+ _objc_msgSend$setCaptureReflection:
+ _objc_msgSend$setToolsDispatchBufferSPI:atIndex:
+ _objc_msgSend$setToolsDispatchBufferSPI:atIndex:stages:
+ _objc_msgSend$sizeOfCounterHeapEntry:
+ _objc_msgSend$stages
+ g_ctx.11087
+ g_ctx.15173
+ name_array.17144
+ newHeapWithDescriptor:.onceToken.203
+ s_accelerationStructureDescriptorDownloaderPipelinesToken.8060
+ s_downloaderPipelines.0.8067
+ s_downloaderPipelines.1.8068
+ s_downloaderPipelines.2.8069
+ s_downloaderPipelines.3.8070
+ s_downloaderPipelines.4.8071
+ s_layerMapLock.11082
+ waitUntilSignaledValue:timeoutMS:.onceToken.13904
- -[CaptureMTL4Archive initWithBaseObject:captureContext:]
- -[CaptureMTL4BinaryFunction initWithBaseObject:captureContext:]
- -[CaptureMTLComputePipelineState setReflection:]
- -[CaptureMTLRenderPipelineState setReflection:]
- /AppleInternal/Library/BuildRoots/4~B_w8ugC9fsri_rOeuct6l6EzEzJ7oSSK1Id8Rvk/Library/Caches/com.apple.xbs/Binaries/GPUToolsDevice/install/TempContent/Objects/GPUToolsFoundation.build/GPUToolsCapture.build/DerivedSources/
- /AppleInternal/Library/BuildRoots/4~B_w8ugC9fsri_rOeuct6l6EzEzJ7oSSK1Id8Rvk/Library/Caches/com.apple.xbs/Binaries/GPUToolsDevice/install/TempContent/Objects/GPUToolsFoundation.build/GPUToolsCapture.build/Objects-normal/arm64e/GPUToolsCapture_lto.o
- GCC_except_table1564
- GCC_except_table1591
- GCC_except_table1617
- GCC_except_table1618
- GCC_except_table1619
- GCC_except_table1620
- GCC_except_table1621
- GCC_except_table1622
- GCC_except_table1623
- GCC_except_table1624
- GCC_except_table1625
- GCC_except_table1626
- GCC_except_table1627
- GCC_except_table1628
- GCC_except_table1629
- GCC_except_table1630
- GCC_except_table1710
- GCC_except_table1711
- GCC_except_table1715
- GCC_except_table1716
- GCC_except_table1717
- GCC_except_table1718
- GCC_except_table1719
- GCC_except_table1931
- GCC_except_table1932
- GCC_except_table1934
- GCC_except_table1936
- GCC_except_table1945
- GCC_except_table2027
- GCC_except_table2033
- GCC_except_table2034
- GCC_except_table2035
- GCC_except_table2037
- GCC_except_table2041
- GCC_except_table2042
- GCC_except_table2044
- GCC_except_table2114
- GCC_except_table2151
- GCC_except_table3128
- GCC_except_table3290
- GCC_except_table3392
- GCC_except_table3836
- GCC_except_table3837
- GCC_except_table4158
- GCC_except_table4696
- GCC_except_table4697
- GCC_except_table4698
- GCC_except_table4699
- GCC_except_table4700
- GCC_except_table4701
- GCC_except_table4702
- GCC_except_table4703
- GCC_except_table4704
- GCC_except_table4705
- GCC_except_table4706
- GCC_except_table4711
- GCC_except_table4712
- GCC_except_table4713
- GCC_except_table4714
- GCC_except_table4715
- GCC_except_table4716
- GCC_except_table4717
- GCC_except_table4722
- GCC_except_table4723
- GCC_except_table4724
- GCC_except_table4725
- GCC_except_table4726
- GCC_except_table4727
- GCC_except_table4728
- GCC_except_table4729
- GCC_except_table4730
- GCC_except_table4731
- GCC_except_table4732
- GCC_except_table4733
- GCC_except_table4734
- GCC_except_table4735
- GCC_except_table4736
- GCC_except_table4737
- GCC_except_table4738
- GCC_except_table4739
- GCC_except_table4740
- GCC_except_table4741
- GCC_except_table4753
- GCC_except_table4754
- GCC_except_table4755
- GCC_except_table4756
- GCC_except_table658
- GTAccelerationStructureDescriptorDownloader_processCopy.8050
- GTAccelerationStructureDescriptorDownloader_processRefit.8051
- GetStream.20573
- OBJC_IVAR_$_CaptureMTLComputePipelineState._reflection
- OBJC_IVAR_$_CaptureMTLRenderPipelineState._reflection
- RetainObjectForDescriptorDownloader.9663
- StoreMTLCompileOptionsUsingEncode.17122
- _DYTraceEncode_MTL4CommandQueue_copyBufferMappingsFromBuffer_toBuffer_operations_count
- _DYTraceEncode_MTL4CommandQueue_copyTextureMappingsFromTexture_toTexture_operations_count
- _DYTraceEncode_MTLCommandBuffer_sampledComputeCommandEncoderWithDescriptor_programInfoBuffer_capacity
- __Block_byref_object_copy_.11957
- __Block_byref_object_copy_.3976
- __Block_byref_object_copy_.4578
- __Block_byref_object_dispose_.11958
- __Block_byref_object_dispose_.3977
- __Block_byref_object_dispose_.4579
- __block_descriptor_tmp.15823
- __block_literal_global.10510
- __block_literal_global.11021
- __block_literal_global.11036
- __block_literal_global.11963
- __block_literal_global.12407
- __block_literal_global.15099
- __block_literal_global.15730
- __block_literal_global.15923
- __block_literal_global.15989
- __block_literal_global.1674
- __block_literal_global.198
- __block_literal_global.20966
- __block_literal_global.3008
- __block_literal_global.4404
- __block_literal_global.4589
- __block_literal_global.463
- __block_literal_global.7468
- __block_literal_global.8236
- __block_literal_global.8665
- __block_literal_global.9640
- _objc_msgSend$lastCommittedCommandBuffer
- _objc_msgSend$parentTensor
- _objc_msgSend$setReflection:
- g_ctx.11040
- g_ctx.15100
- name_array.17064
- newHeapWithDescriptor:.onceToken.196
- s_accelerationStructureDescriptorDownloaderPipelinesToken.8024
- s_downloaderPipelines.0.8031
- s_downloaderPipelines.1.8032
- s_downloaderPipelines.2.8033
- s_downloaderPipelines.3.8034
- s_downloaderPipelines.4.8035
- s_layerMapLock.11035
- waitUntilSignaledValue:timeoutMS:.onceToken.13830

```
