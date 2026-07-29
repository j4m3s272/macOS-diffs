## GPUToolsCapture

> `/System/Library/PrivateFrameworks/GPUToolsCapture.framework/Versions/A/GPUToolsCapture`

```diff

-313.2.0.0.0
-  __TEXT.__text: 0x28e620
-  __TEXT.__auth_stubs: 0x16c0
-  __TEXT.__objc_stubs: 0x17f80
+314.12.0.0.0
+  __TEXT.__text: 0x298a58
+  __TEXT.__auth_stubs: 0x16e0
+  __TEXT.__objc_stubs: 0x185e0
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0x1371c
-  __TEXT.__const: 0x79a8
-  __TEXT.__cstring: 0x26d38
-  __TEXT.__gcc_except_tab: 0x292c
-  __TEXT.__objc_methname: 0x1c260
-  __TEXT.__objc_classname: 0x1a3b
-  __TEXT.__objc_methtype: 0xb5b6
-  __TEXT.__oslogstring: 0xedb
+  __TEXT.__objc_methlist: 0x13bbc
+  __TEXT.__const: 0x4688
+  __TEXT.__cstring: 0x27b5b
+  __TEXT.__gcc_except_tab: 0x2d60
+  __TEXT.__objc_methname: 0x1ce40
+  __TEXT.__objc_classname: 0x1ab1
+  __TEXT.__objc_methtype: 0xc442
+  __TEXT.__oslogstring: 0x16fa
   __TEXT.__ustring: 0x20a
-  __TEXT.__unwind_info: 0x4560
-  __DATA_CONST.__auth_got: 0xb78
-  __DATA_CONST.__got: 0x828
+  __TEXT.__unwind_info: 0x49b0
+  __DATA_CONST.__auth_got: 0xb88
+  __DATA_CONST.__got: 0x820
   __DATA_CONST.__auth_ptr: 0x48
-  __DATA_CONST.__const: 0x2068
-  __DATA_CONST.__cfstring: 0x3b40
-  __DATA_CONST.__objc_classlist: 0x3a8
+  __DATA_CONST.__const: 0x2240
+  __DATA_CONST.__cfstring: 0x4300
+  __DATA_CONST.__objc_classlist: 0x3d8
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x4c8
+  __DATA_CONST.__objc_protolist: 0x4c0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0xf8
-  __DATA_CONST.__objc_superrefs: 0x398
+  __DATA_CONST.__objc_protorefs: 0x100
+  __DATA_CONST.__objc_superrefs: 0x3b8
   __DATA_CONST.__objc_intobj: 0xd8
   __DATA_CONST.__objc_arraydata: 0x90
   __DATA_CONST.__objc_dictobj: 0xa0
   __DATA_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__interpose: 0x80
-  __DATA.__objc_const: 0x1bf48
-  __DATA.__objc_selrefs: 0x6f78
-  __DATA.__objc_ivar: 0xae8
-  __DATA.__objc_data: 0x2490
-  __DATA.__data: 0x3b78
+  __DATA.__objc_const: 0x1ca28
+  __DATA.__objc_selrefs: 0x7200
+  __DATA.__objc_ivar: 0xb70
+  __DATA.__objc_data: 0x2670
+  __DATA.__data: 0x3ba8
   __DATA.__thread_vars: 0x48
   __DATA.__thread_bss: 0x1018
-  __DATA.__bss: 0x590
-  __DATA.__common: 0x4d
+  __DATA.__bss: 0x5b8
+  __DATA.__common: 0x55
   - /System/Library/Frameworks/ATFMTL.framework/ATFMTL
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 698F877B-764F-3882-8CAE-EBA26E39BE80
-  Functions: 8089
-  Symbols:   48607
+  UUID: FF9BBC88-5BCC-3259-8901-71DDEC2D8931
+  Functions: 8228
+  Symbols:   49406
   CStrings:  0
 
Symbols:
+ +[SparseTexturePageTable computeRequiredBufferByteCountWithDevice:descriptor:]
+ +[SparseTexturePageTable sliceCountForDescriptor:]
+ -[CaptureICBSnapshot .cxx_destruct]
+ -[CaptureICBSnapshot addRangeShapshot4:encodeRangeCopy:]
+ -[CaptureICBSnapshot addRangeShapshot:offset:encodeRangeCopy:]
+ -[CaptureICBSnapshot allocateRangeSnapshot]
+ -[CaptureICBSnapshot arg]
+ -[CaptureICBSnapshot funcIndex]
+ -[CaptureICBSnapshot initWithICB:map:traceEncoder:encodeCopy:]
+ -[CaptureICBSnapshot rangeArg]
+ -[CaptureICBSnapshot serialize]
+ -[CaptureICBSnapshotMap clearOnBarrier:]
+ -[CaptureICBSnapshotMap create:]
+ -[CaptureICBSnapshotMap dealloc]
+ -[CaptureICBSnapshotMap find:]
+ -[CaptureICBSnapshotMap init]
+ -[CaptureICBSnapshotMap remove:]
+ -[CaptureMTL4CommandBuffer addCompletionHandler:]
+ -[CaptureMTL4CommandBuffer isRecordingData]
+ -[CaptureMTL4CommandBuffer popCompletionHandlers]
+ -[CaptureMTL4CommandBuffer setAccelerationStructureDescriptorProcessEvent:]
+ -[CaptureMTL4CommandQueue _signalCompletionHandlers:count:]
+ -[CaptureMTL4ComputeCommandEncoder currentState:]
+ -[CaptureMTL4ComputeCommandEncoder dispatchWithDevicePipelineState:argumentTable:]
+ -[CaptureMTL4ComputeCommandEncoder encodeICBRangeSnapshot:encoder:src:dst:]
+ -[CaptureMTL4ComputeCommandEncoder encodeICBSnapshot:encoder:src:dst:]
+ -[CaptureMTL4ComputeCommandEncoder icbSnapshotResidencySet]
+ -[CaptureMTL4ComputeCommandEncoder takeICBSnapshot:rangeBuffer:traceEncoder:]
+ -[CaptureMTL4ComputeCommandEncoder takeICBSnapshot:traceEncoder:]
+ -[CaptureMTL4RenderCommandEncoder encodeICBRangeSnapshot:encoder:src:dst:]
+ -[CaptureMTL4RenderCommandEncoder encodeICBSnapshot:encoder:src:dst:]
+ -[CaptureMTL4RenderCommandEncoder icbSnapshotResidencySet]
+ -[CaptureMTL4RenderCommandEncoder restoreAfterIcbSnapshot]
+ -[CaptureMTL4RenderCommandEncoder takeICBSnapshot:rangeBuffer:traceEncoder:]
+ -[CaptureMTL4RenderCommandEncoder takeICBSnapshot:traceEncoder:]
+ -[CaptureMTLDevice sparsePageTables]
+ -[GTDownloadContext finalizeRequest:withData:]
+ -[GTDownloadContext finalizeRequest:withData:subIndex:]
+ -[GTDownloadContext finalizeRequest:withICB:descriptor:]
+ -[GTDownloadContext finalizeRequest:withStore:]
+ -[GTDownloadContext finalizeRequest:withStore:subIndex:]
+ -[GTMTLBufferResource .cxx_destruct]
+ -[GTMTLBufferResource inUse]
+ -[GTMTLBufferResource object]
+ -[GTMTLBufferResource setInUse:]
+ -[GTMTLBufferResource setObject:]
+ -[GTMTLCaptureResourcePool .cxx_destruct]
+ -[GTMTLCaptureResourcePool acquireBufferWithByteCount:]
+ -[GTMTLCaptureResourcePool acquireCommandAllocator]
+ -[GTMTLCaptureResourcePool initWithDevice:]
+ -[GTMTLCaptureResourcePool releaseBuffer:]
+ -[GTMTLCaptureResourcePool releaseCommandAllocator:]
+ -[GTMTLCaptureSparsePageTables .cxx_destruct]
+ -[GTMTLCaptureSparsePageTables copyTextureMappings:source:destination:operations:count:]
+ -[GTMTLCaptureSparsePageTables dumpTextureMappingsWithCallback:texture:userdata:]
+ -[GTMTLCaptureSparsePageTables heaps]
+ -[GTMTLCaptureSparsePageTables initWithDevice:]
+ -[GTMTLCaptureSparsePageTables purge]
+ -[GTMTLCaptureSparsePageTables registerTexture:descriptor:]
+ -[GTMTLCaptureSparsePageTables unregisterTexture:]
+ -[GTMTLCaptureSparsePageTables updateTextureMappings:texture:heap:operations:count:]
+ -[GTMTLCommandAllocatorResource .cxx_destruct]
+ -[GTMTLCommandAllocatorResource inUse]
+ -[GTMTLCommandAllocatorResource object]
+ -[GTMTLCommandAllocatorResource setInUse:]
+ -[GTMTLCommandAllocatorResource setObject:]
+ -[SparseTexturePageTable .cxx_destruct]
+ -[SparseTexturePageTable arraySizeWithCopyOps:fromTexture:apiOpCount:]
+ -[SparseTexturePageTable arraySizeWithUpdateOps:apiOpCount:]
+ -[SparseTexturePageTable buffer]
+ -[SparseTexturePageTable decomposePageIndex:outRegion:outLevel:outSlice:]
+ -[SparseTexturePageTable descriptor]
+ -[SparseTexturePageTable dumpPageTableWithLabel:waitOnQueue:timeoutMS:]
+ -[SparseTexturePageTable fillArrayWithCopyOps:fromTexture:apiOpCount:gpuOps:]
+ -[SparseTexturePageTable fillArrayWithUpdateOps:apiOpCount:gpuOps:]
+ -[SparseTexturePageTable initWithBuffer:descriptor:]
+ -[SparseTexturePageTable setBuffer:]
+ -[SparseTexturePageTable setDescriptor:]
+ -[SparseTexturePageTable setTextureStream:]
+ -[SparseTexturePageTable textureStream]
+ /AppleInternal/Library/BuildRoots/4~CJ8XugBRQoI8QUfUrHxSyNhveHfDlkI6wV2XC0w/Library/Caches/com.apple.xbs/TemporaryDirectory.7hqd8T/Binaries/GPUToolsDevice/install/TempContent/Objects/GPUToolsFoundation.build/GPUToolsCapture.build/DerivedSources/
+ /AppleInternal/Library/BuildRoots/4~CJ8XugBRQoI8QUfUrHxSyNhveHfDlkI6wV2XC0w/Library/Caches/com.apple.xbs/TemporaryDirectory.7hqd8T/Binaries/GPUToolsDevice/install/TempContent/Objects/GPUToolsFoundation.build/GPUToolsCapture.build/Objects-normal/arm64e/GPUToolsCapture_lto.o
+ GCC_except_table115
+ GCC_except_table16
+ GCC_except_table1613
+ GCC_except_table1666
+ GCC_except_table1667
+ GCC_except_table1668
+ GCC_except_table1669
+ GCC_except_table1670
+ GCC_except_table1671
+ GCC_except_table1672
+ GCC_except_table1673
+ GCC_except_table1674
+ GCC_except_table1675
+ GCC_except_table1676
+ GCC_except_table1677
+ GCC_except_table1678
+ GCC_except_table1679
+ GCC_except_table1759
+ GCC_except_table1760
+ GCC_except_table1764
+ GCC_except_table1765
+ GCC_except_table1766
+ GCC_except_table1767
+ GCC_except_table1768
+ GCC_except_table1982
+ GCC_except_table1983
+ GCC_except_table1985
+ GCC_except_table1987
+ GCC_except_table1995
+ GCC_except_table2077
+ GCC_except_table2083
+ GCC_except_table2084
+ GCC_except_table2085
+ GCC_except_table2087
+ GCC_except_table2091
+ GCC_except_table2092
+ GCC_except_table2094
+ GCC_except_table2164
+ GCC_except_table2200
+ GCC_except_table231
+ GCC_except_table256
+ GCC_except_table257
+ GCC_except_table30
+ GCC_except_table3047
+ GCC_except_table3055
+ GCC_except_table312
+ GCC_except_table3192
+ GCC_except_table3344
+ GCC_except_table3351
+ GCC_except_table3360
+ GCC_except_table337
+ GCC_except_table3466
+ GCC_except_table3908
+ GCC_except_table3909
+ GCC_except_table4233
+ GCC_except_table4407
+ GCC_except_table4408
+ GCC_except_table4409
+ GCC_except_table4411
+ GCC_except_table4413
+ GCC_except_table4414
+ GCC_except_table4415
+ GCC_except_table4590
+ GCC_except_table4591
+ GCC_except_table4592
+ GCC_except_table4593
+ GCC_except_table47
+ GCC_except_table4809
+ GCC_except_table4810
+ GCC_except_table4811
+ GCC_except_table4812
+ GCC_except_table4813
+ GCC_except_table4818
+ GCC_except_table4819
+ GCC_except_table4820
+ GCC_except_table4821
+ GCC_except_table4823
+ GCC_except_table4824
+ GCC_except_table4829
+ GCC_except_table4830
+ GCC_except_table4831
+ GCC_except_table4832
+ GCC_except_table4833
+ GCC_except_table4834
+ GCC_except_table4835
+ GCC_except_table4836
+ GCC_except_table4837
+ GCC_except_table4838
+ GCC_except_table4839
+ GCC_except_table4840
+ GCC_except_table4841
+ GCC_except_table4842
+ GCC_except_table4843
+ GCC_except_table4844
+ GCC_except_table4845
+ GCC_except_table4846
+ GCC_except_table4847
+ GCC_except_table4848
+ GCC_except_table4849
+ GCC_except_table4850
+ GCC_except_table4851
+ GCC_except_table4852
+ GCC_except_table4853
+ GCC_except_table4854
+ GCC_except_table4855
+ GCC_except_table4856
+ GCC_except_table4857
+ GCC_except_table4858
+ GCC_except_table4859
+ GCC_except_table4860
+ GCC_except_table4861
+ GCC_except_table4862
+ GCC_except_table4863
+ GCC_except_table4864
+ GCC_except_table4865
+ GCC_except_table4866
+ GCC_except_table4867
+ GCC_except_table4868
+ GCC_except_table4869
+ GCC_except_table649
+ GTAccelerationStructureDescriptorDownloader_processCopy.8180
+ GTAccelerationStructureDescriptorDownloader_processRefit.8181
+ GTCorePlatform_isCompositorProcess.isCompositorProcess
+ GTCorePlatform_isCompositorProcess.onceToken
+ GTFormatBytes.units
+ GTMTLCaptureEventBuffer_initializeOnce.onceToken
+ GetStream.21122
+ OBJC_IVAR_$_CaptureICBSnapshot._desc
+ OBJC_IVAR_$_CaptureICBSnapshot._device
+ OBJC_IVAR_$_CaptureICBSnapshot._icbCopy
+ OBJC_IVAR_$_CaptureICBSnapshot._icbOriginal
+ OBJC_IVAR_$_CaptureICBSnapshot._map
+ OBJC_IVAR_$_CaptureICBSnapshot._rangeCopy
+ OBJC_IVAR_$_CaptureICBSnapshot._rangeMem
+ OBJC_IVAR_$_CaptureICBSnapshot._snapshot
+ OBJC_IVAR_$_CaptureICBSnapshot._traceEncoder
+ OBJC_IVAR_$_CaptureICBSnapshotMap._pool
+ OBJC_IVAR_$_CaptureICBSnapshotMap._snapshotMap
+ OBJC_IVAR_$_CaptureMTL4CommandBuffer._accelerationStructureDescriptorProcessEventValue
+ OBJC_IVAR_$_CaptureMTL4CommandBuffer._completionHandlers
+ OBJC_IVAR_$_CaptureMTL4CommandBuffer._isRecordingData
+ OBJC_IVAR_$_CaptureMTL4CommandQueue._completionHandlerSync
+ OBJC_IVAR_$_CaptureMTL4CommandQueue._pool
+ OBJC_IVAR_$_CaptureMTL4ComputeCommandEncoder._deviceUserArgumentTable
+ OBJC_IVAR_$_CaptureMTL4ComputeCommandEncoder._deviceUserState
+ OBJC_IVAR_$_CaptureMTL4ComputeCommandEncoder._icbSnapshotMap
+ OBJC_IVAR_$_CaptureMTL4ComputeCommandEncoder._icbSnapshotResidencySet
+ OBJC_IVAR_$_CaptureMTL4RenderCommandEncoder._icbSnapshotMap
+ OBJC_IVAR_$_CaptureMTL4RenderCommandEncoder._icbSnapshotResidencySet
+ OBJC_IVAR_$_CaptureMTLDevice._sparsePageTables
+ OBJC_IVAR_$_GTMTLBufferResource._inUse
+ OBJC_IVAR_$_GTMTLBufferResource._object
+ OBJC_IVAR_$_GTMTLCaptureResourcePool._buffers
+ OBJC_IVAR_$_GTMTLCaptureResourcePool._commandAllocators
+ OBJC_IVAR_$_GTMTLCaptureResourcePool._device
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._argumentTable
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._commandBuffer
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._copyTextureMappingsPipeline
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._deallocatedTextures
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._device
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._heaps
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._residencySet
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._resourcePool
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._textureTables
+ OBJC_IVAR_$_GTMTLCaptureSparsePageTables._updateTextureMappingsPipeline
+ OBJC_IVAR_$_GTMTLCommandAllocatorResource._inUse
+ OBJC_IVAR_$_GTMTLCommandAllocatorResource._object
+ OBJC_IVAR_$_SparseTexturePageTable._buffer
+ OBJC_IVAR_$_SparseTexturePageTable._descriptor
+ OBJC_IVAR_$_SparseTexturePageTable._textureStream
+ RetainObjectForDescriptorDownloader.9850
+ StoreMTLCompileOptionsUsingEncode.17550
+ _AdvanceMTL4CommandQueue
+ _DYTraceEncode_MTL4CommandQueue_copyBufferMappingsFromBuffer_toBuffer_operations_count
+ _DYTraceEncode_MTL4CommandQueue_copyTextureMappingsFromTexture_toTexture_operations_count
+ _DYTraceEncode_MTL4CommandQueue_updateBufferMappings_heap_operations_count
+ _DYTraceEncode_MTL4CommandQueue_updateTextureMappings_heap_operations_count
+ _DYTraceEncode_MTL4ComputeCommandEncoder_executeCommandsInBuffer_indirectBuffer
+ _DYTraceEncode_MTL4ComputeCommandEncoder_executeCommandsInBuffer_withRange
+ _DYTraceEncode_MTL4RenderCommandEncoder_executeCommandsInBuffer_indirectBuffer
+ _DYTraceEncode_MTL4RenderCommandEncoder_executeCommandsInBuffer_withRange
+ _DYTraceEncode_MTLDevice_convertSparsePixelRegions_toTileRegions_withTileSize_alignmentMode_numRegions
+ _DYTraceEncode_MTLDevice_convertSparseTileRegions_toPixelRegions_withTileSize_numRegions
+ _DYTraceEncode_MTLDevice_newBufferWithLength_options_placementSparsePageSize
+ _FillBufferBindingsFromICB
+ _GTAddActiveMetalLayers
+ _GTArchiveCheckFailed
+ _GTCorePlatform_isCompositorProcess
+ _GTEncodeInterfaceOrientation
+ _GTFenum_isCreateCommandEncoder
+ _GTFileSystem_stderr
+ _GTFileSystem_stdout
+ _GTFile_isTerminal
+ _GTFormatBytes
+ _GTMTL4SMArgumentTable_initializeBindings
+ _GTMTL4SMArgumentTable_isBufferBindingInitialized
+ _GTMTL4SMArgumentTable_isSamplerStateBindingInitialized
+ _GTMTL4SMArgumentTable_isTextureBindingInitialized
+ _GTMTL4SMArgumentTable_setBufferBindingAsInitialized
+ _GTMTL4SMArgumentTable_setSamplerStateBindingAsInitialized
+ _GTMTL4SMArgumentTable_setTextureBindingAsInitialized
+ _GTMTL4SMComputeCommandEncoder_loadIndirectCommand
+ _GTMTL4SMRenderCommandEncoder_loadIndirectCommand
+ _GTMTLCaptureEventBuffer_allocateEntry
+ _GTMTLCaptureEventBuffer_getGPUExecutionOrder
+ _GTMTLCaptureEventBuffer_hasOverflowed
+ _GTMTLCaptureEventBuffer_initializeOnce
+ _GTMTLCaptureEventBuffer_recordGPUEvent_MTL3
+ _GTMTLCaptureEventBuffer_recordGPUEvent_MTL4
+ _GTMTLCaptureEventBuffer_reset
+ _GTMTLCaptureSparsePageTables_dumpTextureMappings
+ _GTMTLCaptureSparsePageTables_getPlacementSparseHeaps
+ _GTMTLCapture_shouldICBSnapshotInsertRenderMemoryBarrier
+ _GTMTLCoreSync_attachListener
+ _GTMTLCoreSync_createWithDevice
+ _GTMTLCoreSync_createWithEvent
+ _GTMTLCoreSync_logOperation
+ _GTMTLCoreSync_signalCPU
+ _GTMTLCoreSync_signalGPUWithHandler_MTL4
+ _GTMTLCoreSync_signalGPU_MTL3
+ _GTMTLCoreSync_signalGPU_MTL4
+ _GTMTLCoreSync_waitCPU
+ _GTMTLCoreSync_waitForValueCPU
+ _GTMTLCoreSync_waitForValueGPU_MTL3
+ _GTMTLCoreSync_waitForValueGPU_MTL4
+ _GTMTLCoreSync_waitGPU_MTL3
+ _GTMTLCoreSync_waitGPU_MTL4
+ _GTMTLDispatchUnrolledICB_MTL4Compute
+ _GTMTLDispatchUnrolledICB_MTL4Render
+ _GTMTLSMCommandEncoder_computePipelineState
+ _GTMTLSMCommandEncoder_renderPipelineState
+ _GTMTLSMContext_getLayers
+ _GTMTLTensorSliceToString
+ _GTResourceDownloaderRequest_markAsPresentDownload
+ _GTResourceTrackerIdentifier
+ _GTResourceTrackerLogOperation
+ _GTString_beginsWith
+ _GTTraceContext_getFlags
+ _GTTraceContext_replaceFlags
+ _GTTraceDispatch_reconstructArgumentTableState
+ _InsertDrawableTextureFenum
+ _LogDownloadRequest
+ _OBJC_CLASS_$_CaptureICBSnapshot
+ _OBJC_CLASS_$_CaptureICBSnapshotMap
+ _OBJC_CLASS_$_GTMTLBufferResource
+ _OBJC_CLASS_$_GTMTLCaptureResourcePool
+ _OBJC_CLASS_$_GTMTLCaptureSparsePageTables
+ _OBJC_CLASS_$_GTMTLCommandAllocatorResource
+ _OBJC_CLASS_$_SparseTexturePageTable
+ _OBJC_METACLASS_$_CaptureICBSnapshot
+ _OBJC_METACLASS_$_CaptureICBSnapshotMap
+ _OBJC_METACLASS_$_GTMTLBufferResource
+ _OBJC_METACLASS_$_GTMTLCaptureResourcePool
+ _OBJC_METACLASS_$_GTMTLCaptureSparsePageTables
+ _OBJC_METACLASS_$_GTMTLCommandAllocatorResource
+ _OBJC_METACLASS_$_SparseTexturePageTable
+ _ProcessNonCommandBufferFuncs
+ _SaveMTL4UpdateSparseBufferMappingOperation
+ _SaveMTL4UpdateSparseTextureMappingOperation
+ __68-[CaptureMTLRenderCommandEncoder executeCommandsInBuffer:withRange:]_block_invoke.31
+ __76-[CaptureMTL4RenderCommandEncoder takeICBSnapshot:rangeBuffer:traceEncoder:]_block_invoke.40
+ __76-[CaptureMTL4RenderCommandEncoder takeICBSnapshot:rangeBuffer:traceEncoder:]_block_invoke.44
+ __77-[CaptureMTL4ComputeCommandEncoder takeICBSnapshot:rangeBuffer:traceEncoder:]_block_invoke.40
+ __77-[CaptureMTL4ComputeCommandEncoder takeICBSnapshot:rangeBuffer:traceEncoder:]_block_invoke.44
+ __94-[CaptureMTLRenderCommandEncoder executeCommandsInBuffer:indirectBuffer:indirectBufferOffset:]_block_invoke.36
+ __95-[CaptureMTLComputeCommandEncoder executeCommandsInBuffer:indirectBuffer:indirectBufferOffset:]_block_invoke.30
+ __95-[CaptureMTLComputeCommandEncoder executeCommandsInBuffer:indirectBuffer:indirectBufferOffset:]_block_invoke.32
+ __Block_byref_object_copy_.12176
+ __Block_byref_object_copy_.4077
+ __Block_byref_object_copy_.4673
+ __Block_byref_object_copy_.7426
+ __Block_byref_object_copy_.8646
+ __Block_byref_object_dispose_.12177
+ __Block_byref_object_dispose_.4078
+ __Block_byref_object_dispose_.4674
+ __Block_byref_object_dispose_.7427
+ __Block_byref_object_dispose_.8647
+ __OBJC_$_CLASS_METHODS_SparseTexturePageTable
+ __OBJC_$_INSTANCE_METHODS_CaptureICBSnapshot
+ __OBJC_$_INSTANCE_METHODS_CaptureICBSnapshotMap
+ __OBJC_$_INSTANCE_METHODS_GTMTLBufferResource
+ __OBJC_$_INSTANCE_METHODS_GTMTLCaptureResourcePool
+ __OBJC_$_INSTANCE_METHODS_GTMTLCaptureSparsePageTables
+ __OBJC_$_INSTANCE_METHODS_GTMTLCommandAllocatorResource
+ __OBJC_$_INSTANCE_METHODS_SparseTexturePageTable
+ __OBJC_$_INSTANCE_VARIABLES_CaptureICBSnapshot
+ __OBJC_$_INSTANCE_VARIABLES_CaptureICBSnapshotMap
+ __OBJC_$_INSTANCE_VARIABLES_GTMTLBufferResource
+ __OBJC_$_INSTANCE_VARIABLES_GTMTLCaptureResourcePool
+ __OBJC_$_INSTANCE_VARIABLES_GTMTLCaptureSparsePageTables
+ __OBJC_$_INSTANCE_VARIABLES_GTMTLCommandAllocatorResource
+ __OBJC_$_INSTANCE_VARIABLES_SparseTexturePageTable
+ __OBJC_$_PROP_LIST_CaptureICBSnapshot
+ __OBJC_$_PROP_LIST_GTMTLBufferResource
+ __OBJC_$_PROP_LIST_GTMTLCommandAllocatorResource
+ __OBJC_$_PROP_LIST_SparseTexturePageTable
+ __OBJC_CLASS_RO_$_CaptureICBSnapshot
+ __OBJC_CLASS_RO_$_CaptureICBSnapshotMap
+ __OBJC_CLASS_RO_$_GTMTLBufferResource
+ __OBJC_CLASS_RO_$_GTMTLCaptureResourcePool
+ __OBJC_CLASS_RO_$_GTMTLCaptureSparsePageTables
+ __OBJC_CLASS_RO_$_GTMTLCommandAllocatorResource
+ __OBJC_CLASS_RO_$_SparseTexturePageTable
+ __OBJC_METACLASS_RO_$_CaptureICBSnapshot
+ __OBJC_METACLASS_RO_$_CaptureICBSnapshotMap
+ __OBJC_METACLASS_RO_$_GTMTLBufferResource
+ __OBJC_METACLASS_RO_$_GTMTLCaptureResourcePool
+ __OBJC_METACLASS_RO_$_GTMTLCaptureSparsePageTables
+ __OBJC_METACLASS_RO_$_GTMTLCommandAllocatorResource
+ __OBJC_METACLASS_RO_$_SparseTexturePageTable
+ __OBJC_PROTOCOL_REFERENCE_$_MTLResourceSPI
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIxPU18objcproto8NSObject11objc_objectEENS_22__unordered_map_hasherIxNS_4pairIKxS3_EENS_4hashIxEENS_8equal_toIxEELb1EEENS_21__unordered_map_equalIxS8_SC_SA_Lb1EEENS_9allocatorIS8_EEE4findIxEENS_15__hash_iteratorIPNS_11__hash_nodeIS4_PvEEEERKT_
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIxPU18objcproto8NSObject11objc_objectEENS_22__unordered_map_hasherIxNS_4pairIKxS3_EENS_4hashIxEENS_8equal_toIxEELb1EEENS_21__unordered_map_equalIxS8_SC_SA_Lb1EEENS_9allocatorIS8_EEE8__rehashILb1EEEvm
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIxPU18objcproto8NSObject11objc_objectEENS_22__unordered_map_hasherIxNS_4pairIKxS3_EENS_4hashIxEENS_8equal_toIxEELb1EEENS_21__unordered_map_equalIxS8_SC_SA_Lb1EEENS_9allocatorIS8_EEED2Ev
+ __ZNSt3__16vectorI16GTTelemetryLayerNS_9allocatorIS1_EEE20__throw_length_errorB9nqn210106Ev
+ __ZNSt3__16vectorI16GTTelemetryQueueNS_9allocatorIS1_EEE20__throw_length_errorB9nqn210106Ev
+ __ZNSt3__16vectorI16GTTelemetryQueueNS_9allocatorIS1_EEE9push_backB9nqn210106ERKS1_
+ __ZNSt3__16vectorI17GTTelemetryDeviceNS_9allocatorIS1_EEE20__throw_length_errorB9nqn210106Ev
+ __ZSt28__throw_bad_array_new_lengthB9nqn210106v
+ ___59-[CaptureMTL4CommandQueue _signalCompletionHandlers:count:]_block_invoke
+ ___69-[CaptureMTLComputeCommandEncoder executeCommandsInBuffer:withRange:]_block_invoke_2
+ ___76-[CaptureMTL4RenderCommandEncoder takeICBSnapshot:rangeBuffer:traceEncoder:]_block_invoke
+ ___77-[CaptureMTL4ComputeCommandEncoder takeICBSnapshot:rangeBuffer:traceEncoder:]_block_invoke
+ ___84-[GTMTLCaptureSparsePageTables updateTextureMappings:texture:heap:operations:count:]_block_invoke
+ ___88-[GTMTLCaptureSparsePageTables copyTextureMappings:source:destination:operations:count:]_block_invoke
+ ___94-[CaptureMTLRenderCommandEncoder executeCommandsInBuffer:indirectBuffer:indirectBufferOffset:]_block_invoke_2
+ ___DownloadPresentedDrawable_block_invoke
+ ___GTCorePlatform_isCompositorProcess_block_invoke
+ ___GTMTLCaptureEventBuffer_initializeOnce_block_invoke
+ ___GTMTLCoreSync_signalGPUWithHandler_MTL4_block_invoke
+ ___block_descriptor_33_e5_v8?0l
+ ___block_descriptor_40_e8_32s_e24_v24?0Q8"<MTLBuffer>"16l
+ ___block_descriptor_40_e8_32s_e40_v32?0"<MTLBuffer>"8Q16"<MTLBuffer>"24l
+ ___block_descriptor_40_e8_32s_e67_v24?0"<MTLIndirectCommandBuffer>"8"<MTLIndirectCommandBuffer>"16l
+ ___block_descriptor_48_e8_32s40r_e28_v16?0"<MTLCommandBuffer>"8l
+ ___block_descriptor_48_e8_32s40r_e67_v24?0"<MTLIndirectCommandBuffer>"8"<MTLIndirectCommandBuffer>"16l
+ ___block_descriptor_56_8_32s40bs_e29_v24?0"<MTLSharedEvent>"8Q16l
+ ___block_descriptor_64_e8_32s40s48s56s_e30_v16?0"<MTL4CommitFeedback>"8l
+ ___copy_constructor_8_8_s0_s8_s16_t24w24_s48_s56
+ ___copy_helper_block_8_32s40b
+ ___destroy_helper_block_8_32s40s
+ ___destructor_8_s0_s8_s16_s48_s56
+ ___strlcat_chk
+ ___strlcpy_chk
+ __block_descriptor_tmp.16209
+ __block_literal_global.10718
+ __block_literal_global.11236
+ __block_literal_global.11251
+ __block_literal_global.12182
+ __block_literal_global.12619
+ __block_literal_global.138
+ __block_literal_global.15425
+ __block_literal_global.16064
+ __block_literal_global.16310
+ __block_literal_global.16382
+ __block_literal_global.16396
+ __block_literal_global.1722
+ __block_literal_global.21515
+ __block_literal_global.297
+ __block_literal_global.3114
+ __block_literal_global.369
+ __block_literal_global.375
+ __block_literal_global.4509
+ __block_literal_global.462
+ __block_literal_global.4689
+ __block_literal_global.8368
+ __block_literal_global.8803
+ __block_literal_global.9827
+ _gContext
+ _isatty
+ _objc_msgSend$_signalCompletionHandlers:count:
+ _objc_msgSend$acquireBufferWithByteCount:
+ _objc_msgSend$acquireCommandAllocator
+ _objc_msgSend$addCompletionHandler:
+ _objc_msgSend$addRangeShapshot4:encodeRangeCopy:
+ _objc_msgSend$addRangeShapshot:offset:encodeRangeCopy:
+ _objc_msgSend$allocateRangeSnapshot
+ _objc_msgSend$arg
+ _objc_msgSend$arraySizeWithCopyOps:fromTexture:apiOpCount:
+ _objc_msgSend$arraySizeWithUpdateOps:apiOpCount:
+ _objc_msgSend$clearOnBarrier:
+ _objc_msgSend$computeRequiredBufferByteCountWithDevice:descriptor:
+ _objc_msgSend$copyTextureMappings:source:destination:operations:count:
+ _objc_msgSend$create:
+ _objc_msgSend$currentState:
+ _objc_msgSend$decomposePageIndex:outRegion:outLevel:outSlice:
+ _objc_msgSend$descriptor
+ _objc_msgSend$dispatchWithDevicePipelineState:argumentTable:
+ _objc_msgSend$dumpTextureMappingsWithCallback:texture:userdata:
+ _objc_msgSend$encodeICBRangeSnapshot:encoder:src:dst:
+ _objc_msgSend$encodeICBSnapshot:encoder:src:dst:
+ _objc_msgSend$fillArrayWithCopyOps:fromTexture:apiOpCount:gpuOps:
+ _objc_msgSend$fillArrayWithUpdateOps:apiOpCount:gpuOps:
+ _objc_msgSend$finalizeRequest:withData:
+ _objc_msgSend$finalizeRequest:withData:subIndex:
+ _objc_msgSend$finalizeRequest:withICB:descriptor:
+ _objc_msgSend$finalizeRequest:withStore:
+ _objc_msgSend$finalizeRequest:withStore:subIndex:
+ _objc_msgSend$find:
+ _objc_msgSend$funcIndex
+ _objc_msgSend$heaps
+ _objc_msgSend$icbSnapshotResidencySet
+ _objc_msgSend$inUse
+ _objc_msgSend$initWithBuffer:descriptor:
+ _objc_msgSend$initWithICB:map:traceEncoder:encodeCopy:
+ _objc_msgSend$isRecordingData
+ _objc_msgSend$placementSparsePageSize
+ _objc_msgSend$popCompletionHandlers
+ _objc_msgSend$purge
+ _objc_msgSend$rangeArg
+ _objc_msgSend$registerTexture:descriptor:
+ _objc_msgSend$releaseBuffer:
+ _objc_msgSend$releaseCommandAllocator:
+ _objc_msgSend$remove:
+ _objc_msgSend$restoreAfterIcbSnapshot
+ _objc_msgSend$serialize
+ _objc_msgSend$setAccelerationStructureDescriptorProcessEvent:
+ _objc_msgSend$setInUse:
+ _objc_msgSend$setObject:
+ _objc_msgSend$setPlacementSparsePageSize:
+ _objc_msgSend$setTextureStream:
+ _objc_msgSend$sliceCountForDescriptor:
+ _objc_msgSend$sparsePageTables
+ _objc_msgSend$takeICBSnapshot:rangeBuffer:traceEncoder:
+ _objc_msgSend$textureStream
+ _objc_msgSend$unregisterTexture:
+ _objc_msgSend$updateTextureMappings:texture:heap:operations:count:
+ _sparseMappingsCallback
+ g_ctx.11255
+ g_ctx.15426
+ initWithBaseObject:captureDevice:.completionHandlerListenerQueue
+ initWithBaseObject:captureDevice:.scheduledListenerQueue
+ name_array.17495
+ newHeapWithDescriptor:.onceToken.295
+ s_accelerationStructureDescriptorDownloaderPipelinesToken.8156
+ s_downloaderPipelines.0.8162
+ s_downloaderPipelines.1.8163
+ s_downloaderPipelines.2.8164
+ s_downloaderPipelines.3.8165
+ s_downloaderPipelines.4.8166
+ s_layerMapLock.11250
+ waitUntilSignaledValue:timeoutMS:.onceToken.14168
- -[CaptureMTL4PipelineDataSetSerializer .cxx_destruct]
- -[CaptureMTL4PipelineDataSetSerializer baseObject]
- -[CaptureMTL4PipelineDataSetSerializer conformsToProtocol:]
- -[CaptureMTL4PipelineDataSetSerializer dealloc]
- -[CaptureMTL4PipelineDataSetSerializer description]
- -[CaptureMTL4PipelineDataSetSerializer forwardingTargetForSelector:]
- -[CaptureMTL4PipelineDataSetSerializer initWithBaseObject:captureContext:]
- -[CaptureMTL4PipelineDataSetSerializer originalObject]
- -[CaptureMTL4PipelineDataSetSerializer respondsToSelector:]
- -[CaptureMTL4PipelineDataSetSerializer serializeAsArchiveAndFlushToURL:error:]
- -[CaptureMTL4PipelineDataSetSerializer serializeAsPipelinesScriptWithError:]
- -[CaptureMTL4PipelineDataSetSerializer streamReference]
- -[CaptureMTL4PipelineDataSetSerializer touch]
- -[CaptureMTL4PipelineDataSetSerializer traceContext]
- -[CaptureMTL4PipelineDataSetSerializer traceStream]
- -[CaptureMTLTexture updateDrawableStream:]
- -[GTDownloadContext objects]
- -[GTDownloadContext setObjects:]
- /AppleInternal/Library/BuildRoots/4~CHvcugDwQIi3oQzfcRqP37eS4HMTiGIM6l1fBA0/Library/Caches/com.apple.xbs/Binaries/GPUToolsDevice/install/TempContent/Objects/GPUToolsFoundation.build/GPUToolsCapture.build/DerivedSources/
- /AppleInternal/Library/BuildRoots/4~CHvcugDwQIi3oQzfcRqP37eS4HMTiGIM6l1fBA0/Library/Caches/com.apple.xbs/Binaries/GPUToolsDevice/install/TempContent/Objects/GPUToolsFoundation.build/GPUToolsCapture.build/Objects-normal/arm64e/GPUToolsCapture_lto.o
- GCC_except_table134
- GCC_except_table1584
- GCC_except_table1611
- GCC_except_table1637
- GCC_except_table1638
- GCC_except_table1639
- GCC_except_table1641
- GCC_except_table1642
- GCC_except_table1643
- GCC_except_table1644
- GCC_except_table1645
- GCC_except_table1646
- GCC_except_table1647
- GCC_except_table1648
- GCC_except_table1649
- GCC_except_table1650
- GCC_except_table1730
- GCC_except_table1731
- GCC_except_table1735
- GCC_except_table1736
- GCC_except_table1737
- GCC_except_table1738
- GCC_except_table1739
- GCC_except_table1952
- GCC_except_table1953
- GCC_except_table1955
- GCC_except_table1957
- GCC_except_table1966
- GCC_except_table2048
- GCC_except_table2054
- GCC_except_table2055
- GCC_except_table2056
- GCC_except_table2058
- GCC_except_table2062
- GCC_except_table2063
- GCC_except_table2065
- GCC_except_table2135
- GCC_except_table2171
- GCC_except_table250
- GCC_except_table275
- GCC_except_table276
- GCC_except_table3168
- GCC_except_table331
- GCC_except_table3331
- GCC_except_table3433
- GCC_except_table356
- GCC_except_table3878
- GCC_except_table3879
- GCC_except_table4203
- GCC_except_table4742
- GCC_except_table4743
- GCC_except_table4744
- GCC_except_table4745
- GCC_except_table4746
- GCC_except_table4747
- GCC_except_table4748
- GCC_except_table4749
- GCC_except_table4750
- GCC_except_table4751
- GCC_except_table4752
- GCC_except_table4757
- GCC_except_table4758
- GCC_except_table4759
- GCC_except_table4760
- GCC_except_table4761
- GCC_except_table4762
- GCC_except_table4763
- GCC_except_table4768
- GCC_except_table4769
- GCC_except_table4770
- GCC_except_table4771
- GCC_except_table4772
- GCC_except_table4773
- GCC_except_table4774
- GCC_except_table4775
- GCC_except_table4776
- GCC_except_table4777
- GCC_except_table4778
- GCC_except_table4779
- GCC_except_table4780
- GCC_except_table4781
- GCC_except_table4782
- GCC_except_table4783
- GCC_except_table4784
- GCC_except_table4785
- GCC_except_table4786
- GCC_except_table4787
- GCC_except_table4788
- GCC_except_table4789
- GCC_except_table4790
- GCC_except_table4791
- GCC_except_table4792
- GCC_except_table4793
- GCC_except_table4794
- GCC_except_table4795
- GCC_except_table4796
- GCC_except_table4797
- GCC_except_table4798
- GCC_except_table4799
- GCC_except_table4800
- GCC_except_table4801
- GCC_except_table4802
- GCC_except_table49
- GCC_except_table54
- GCC_except_table66
- GCC_except_table663
- GTAccelerationStructureDescriptorDownloader_processCopy.8086
- GTAccelerationStructureDescriptorDownloader_processRefit.8087
- GTMTLCaptureEventBuffer_add.computePipeline
- GTMTLCaptureEventBuffer_add.onceToken
- GetStream.20645
- IsCompositorProcess.isCompositorProcess
- IsCompositorProcess.onceToken
- OBJC_IVAR_$_CaptureMTL4CommandBuffer._accelerationStructureDescriptorCopyEventValue
- OBJC_IVAR_$_CaptureMTL4CommandQueue._submissionListener
- OBJC_IVAR_$_CaptureMTL4Compiler._capturePipelineDataSetSerializer
- OBJC_IVAR_$_CaptureMTL4PipelineDataSetSerializer._baseObject
- OBJC_IVAR_$_CaptureMTL4PipelineDataSetSerializer._traceContext
- OBJC_IVAR_$_CaptureMTL4PipelineDataSetSerializer._traceStream
- OBJC_IVAR_$_CaptureMTLComputeCommandEncoder._pool
- OBJC_IVAR_$_CaptureMTLRenderCommandEncoder._pool
- OBJC_IVAR_$_CaptureMTLTexture._drawableStream
- RetainObjectForDescriptorDownloader.9704
- StoreMTLCompileOptionsUsingEncode.17202
- _AllocateRangeSnapshotMemory
- _AllocateSnapshotMemory
- _CaptureClearFuncSnapshot
- _CaptureCreateFuncSnapshot
- _CaptureFindFuncSnapshot
- _CaptureRemoveFuncSnapshot
- _ColorSpaceData
- _CommandQueueForCommandBuffer
- _DNA1_BYTES
- _DecodeDYMTL4PipelineDataSetSerializerDescriptor
- _EncodeDYMTL4PipelineDataSetSerializerDescriptor
- _GTEncodeMetalLayers
- _GTMTL4SMArgumentTable_bufferBindingsMatch
- _GTMTL4SMCommandEncoder_init
- _GTMTL4SMCommandEncoder_processTraceFunc
- _GTMTLCaptureEventBuffer_add
- _GTMTLCaptureEventBuffer_getElements
- _GTMTLCoreSync_acquireSignalValue
- _GTMTLCoreSync_event
- _GTMTLCoreSync_init
- _GTMTLCoreSync_waitValue
- _GTResourceDownloaderRequest_markTextureAsDrawable
- _GTTraceContextDumpActiveDevice
- _GTTraceContextDumpUnusedCount
- _GTTraceContext_removeFlags
- _GetExecuteCommandsInBufferArgs
- _MakeMTL4PipelineDataSetSerializerDescriptor
- _OBJC_CLASS_$_CaptureMTL4PipelineDataSetSerializer
- _OBJC_CLASS_$_MTL4PipelineDataSetSerializerDescriptor
- _OBJC_METACLASS_$_CaptureMTL4PipelineDataSetSerializer
- _ProcessResourceAPIs
- _ResidencySetAllocationsContainDrawableTexture
- _ResidencySetHashContainsDrawableTexture
- _RetrieveGPUCaptureTexture
- _SaveMTL4PipelineDataSetSerializerDescriptor
- _TranslateGTMTL4PipelineDataSetSerializerDescriptor
- _UpdateAccess
- _WriteGTMTLSMLayer
- __Block_byref_object_copy_.12010
- __Block_byref_object_copy_.3962
- __Block_byref_object_copy_.4571
- __Block_byref_object_dispose_.12011
- __Block_byref_object_dispose_.3963
- __Block_byref_object_dispose_.4572
- __OBJC_$_INSTANCE_METHODS_CaptureMTL4PipelineDataSetSerializer
- __OBJC_$_INSTANCE_VARIABLES_CaptureMTL4PipelineDataSetSerializer
- __OBJC_$_PROP_LIST_CaptureMTL4PipelineDataSetSerializer
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_MTL4PipelineDataSetSerializer
- __OBJC_$_PROTOCOL_METHOD_TYPES_MTL4PipelineDataSetSerializer
- __OBJC_$_PROTOCOL_REFS_MTL4PipelineDataSetSerializer
- __OBJC_CLASS_PROTOCOLS_$_CaptureMTL4PipelineDataSetSerializer
- __OBJC_CLASS_RO_$_CaptureMTL4PipelineDataSetSerializer
- __OBJC_LABEL_PROTOCOL_$_MTL4PipelineDataSetSerializer
- __OBJC_METACLASS_RO_$_CaptureMTL4PipelineDataSetSerializer
- __OBJC_PROTOCOL_$_MTL4PipelineDataSetSerializer
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIxPU18objcproto8NSObject11objc_objectEENS_22__unordered_map_hasherIxS4_NS_4hashIxEENS_8equal_toIxEELb1EEENS_21__unordered_map_equalIxS4_S9_S7_Lb1EEENS_9allocatorIS4_EEE4findIxEENS_15__hash_iteratorIPNS_11__hash_nodeIS4_PvEEEERKT_
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIxPU18objcproto8NSObject11objc_objectEENS_22__unordered_map_hasherIxS4_NS_4hashIxEENS_8equal_toIxEELb1EEENS_21__unordered_map_equalIxS4_S9_S7_Lb1EEENS_9allocatorIS4_EEE8__rehashILb1EEEvm
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIxPU18objcproto8NSObject11objc_objectEENS_22__unordered_map_hasherIxS4_NS_4hashIxEENS_8equal_toIxEELb1EEENS_21__unordered_map_equalIxS4_S9_S7_Lb1EEENS_9allocatorIS4_EEED2Ev
- __ZNSt3__16vectorI16GTTelemetryLayerNS_9allocatorIS1_EEE20__throw_length_errorB8nn200100Ev
- __ZNSt3__16vectorI16GTTelemetryQueueNS_9allocatorIS1_EEE20__throw_length_errorB8nn200100Ev
- __ZNSt3__16vectorI16GTTelemetryQueueNS_9allocatorIS1_EEE9push_backB8nn200100ERKS1_
- __ZNSt3__16vectorI17GTTelemetryDeviceNS_9allocatorIS1_EEE20__throw_length_errorB8nn200100Ev
- __ZSt28__throw_bad_array_new_lengthB8nn200100v
- ___DownloadDrawable_block_invoke
- ___GTMTLCaptureEventBuffer_add_block_invoke
- ___IsCompositorProcess_block_invoke
- ___block_descriptor_64_e8_32s40s48s_e28_v16?0"<MTLCommandBuffer>"8l
- ___block_descriptor_80_e8_32s40s48s56s_e28_v16?0"<MTLCommandBuffer>"8l
- __block_descriptor_tmp.15901
- __block_literal_global.10550
- __block_literal_global.11068
- __block_literal_global.11083
- __block_literal_global.12016
- __block_literal_global.12462
- __block_literal_global.150
- __block_literal_global.15172
- __block_literal_global.15808
- __block_literal_global.16001
- __block_literal_global.16067
- __block_literal_global.16079
- __block_literal_global.1668
- __block_literal_global.205
- __block_literal_global.21038
- __block_literal_global.2998
- __block_literal_global.365
- __block_literal_global.371
- __block_literal_global.4394
- __block_literal_global.4582
- __block_literal_global.467
- __block_literal_global.7501
- __block_literal_global.8273
- __block_literal_global.8703
- __block_literal_global.9681
- _dna1_length
- _eventBuffer
- _objc_msgSend$objects
- _objc_msgSend$serializeAsArchiveAndFlushToURL:error:
- _objc_msgSend$serializeAsPipelinesScriptWithError:
- _objc_msgSend$setConfiguration:
- _objc_msgSend$setPipelineDataSetSerializer:
- _objc_msgSend$updateDrawableStream:
- _objc_retainAutoreleaseReturnValue
- g_ctx.11087
- g_ctx.15173
- initWithBaseObject:captureDevice:.submissionListener
- name_array.17144
- newHeapWithDescriptor:.onceToken.203
- s_accelerationStructureDescriptorDownloaderPipelinesToken.8060
- s_downloaderPipelines.0.8067
- s_downloaderPipelines.1.8068
- s_downloaderPipelines.2.8069
- s_downloaderPipelines.3.8070
- s_downloaderPipelines.4.8071
- s_layerMapLock.11082
- waitUntilSignaledValue:timeoutMS:.onceToken.13904

```
