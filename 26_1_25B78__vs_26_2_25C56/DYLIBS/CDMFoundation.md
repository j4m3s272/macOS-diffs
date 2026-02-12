## CDMFoundation

> `/System/Library/PrivateFrameworks/CDMFoundation.framework/Versions/A/CDMFoundation`

```diff

 3500.79.2.0.0
-  __TEXT.__text: 0x29ec04
+  __TEXT.__text: 0x29de54
   __TEXT.__auth_stubs: 0x9960
   __TEXT.__objc_methlist: 0x7f4c
   __TEXT.__const: 0xd307

   __TEXT.__swift_as_ret: 0x270
   __TEXT.__gcc_except_tab: 0xc988
   __TEXT.__ustring: 0x164
-  __TEXT.__unwind_info: 0x7a88
+  __TEXT.__unwind_info: 0x7a90
   __TEXT.__eh_frame: 0x7e14
   __TEXT.__objc_classname: 0x15a7
   __TEXT.__objc_methname: 0x16461
-  __TEXT.__objc_methtype: 0x2ff2
+  __TEXT.__objc_methtype: 0x301c
   __TEXT.__objc_stubs: 0x10100
   __DATA_CONST.__got: 0x2778
   __DATA_CONST.__const: 0xc50

   __DATA_CONST.__objc_superrefs: 0x3f8
   __DATA_CONST.__objc_arraydata: 0xa0
   __AUTH_CONST.__auth_got: 0x4cc8
-  __AUTH_CONST.__auth_ptr: 0x1070
+  __AUTH_CONST.__auth_ptr: 0x1078
   __AUTH_CONST.__const: 0xbc68
   __AUTH_CONST.__cfstring: 0x7e00
   __AUTH_CONST.__objc_const: 0x11f50

   __AUTH.__data: 0x12e8
   __DATA.__objc_ivar: 0x744
   __DATA.__data: 0x26c0
-  __DATA.__bss: 0xb760
+  __DATA.__bss: 0xb770
   __DATA.__common: 0x370
   __DATA_DIRTY.__objc_data: 0x4780
   __DATA_DIRTY.__data: 0x3c50
-  __DATA_DIRTY.__bss: 0x6bd0
+  __DATA_DIRTY.__bss: 0x6bc0
   __DATA_DIRTY.__common: 0x4b0
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 9EF22362-61DD-3C9B-A986-4A2311872CF6
-  Functions: 11828
-  Symbols:   14985
+  UUID: C26BEF80-F864-3012-A235-223D42F0F66D
+  Functions: 11830
+  Symbols:   14993
   CStrings:  0
 
Symbols:
+ _OUTLINED_FUNCTION_478
+ _OUTLINED_FUNCTION_489
+ __100+[CDMDataDispatcher dispatchCdmRequestData:requestId:withCurrentServiceGraph:dataDispatcherContext:]_block_invoke.382
+ __141+[CDMServiceGraphNode initWithName:forHandler:usingFunction:withError:cancellationBlock:requestId:dataDispatcherContext:serviceMetricsArray:]_block_invoke.369
+ __141+[CDMServiceGraphNode initWithName:forHandler:usingFunction:withError:cancellationBlock:requestId:dataDispatcherContext:serviceMetricsArray:]_block_invoke.371
+ __141+[CDMServiceGraphNode initWithName:forHandler:usingFunction:withError:cancellationBlock:requestId:dataDispatcherContext:serviceMetricsArray:]_block_invoke.383
+ __26-[CDMXPCClient connection]_block_invoke.437
+ __32-[CDMMDSServiceGraph buildGraph]_block_invoke.603
+ __32-[CDMMDSServiceGraph buildGraph]_block_invoke.607
+ __32-[CDMMDSServiceGraph buildGraph]_block_invoke.608
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.627
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.629
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.642
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.643
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.644
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.646
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.647
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.657
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.658
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.661
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.665
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.672
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.682
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.685
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.686
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.688
+ __32-[CDMNLUServiceGraph buildGraph]_block_invoke.690
+ __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.609
+ __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.612
+ __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.613
+ __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.614
+ __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.615
+ __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.620
+ __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.635
+ __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.638
+ __35-[CDMXPCClient areAssetsAvailable:]_block_invoke.442
+ __37-[CDMServiceGraph buildGraphInternal]_block_invoke.414
+ __38-[CDMEmbeddingServiceGraph buildGraph]_block_invoke.524
+ __39-[CDMHelloWorldServiceGraph buildGraph]_block_invoke.599
+ __39-[CDMHelloWorldServiceGraph buildGraph]_block_invoke.614
+ __41-[CDMSsuInferenceServiceGraph buildGraph]_block_invoke.594
+ __41-[CDMSsuInferenceServiceGraph buildGraph]_block_invoke.598
+ __42-[CDMCATIChildService setup:assetVersion:]_block_invoke.416
+ __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.547
+ __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.548
+ __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.555
+ __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.559
+ __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.566
+ __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.567
+ __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.573
+ __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke_2.574
+ __44-[CDMXPCClient doHandleCommand:forCallback:]_block_invoke.465
+ __44-[CDMXPCClient warmupWithCompletionHandler:]_block_invoke.446
+ __45-[CDMServiceCenter handleWarmup:forCallback:]_block_invoke.522
+ __46-[CDMCATIChildService buildMultiturnFeatures:]_block_invoke.448
+ __46-[CDMServiceCenter handleCommand:forCallback:]_block_invoke.500
+ __46-[CDMServiceCenter handleCommand:forCallback:]_block_invoke.506
+ __46-[CDMServiceCenter handleCommand:forCallback:]_block_invoke.511
+ __46-[CDMServiceCenter handleCommand:forCallback:]_block_invoke.513
+ __47-[CDMXPCClient waitForDataDispatcherCompletion]_block_invoke.461
+ __48-[CDMXPCClient setup:nullableCompletionHandler:]_block_invoke.447
+ __61+[CDMDataDispatcher dispatchUaaPData:withResponse:requestId:]_block_invoke.446
+ __63-[CDMXPCClient processCDMNluRequest:nullableCompletionHandler:]_block_invoke.454
+ __74-[CDMServiceGraph addNodeWithName:bindService:aneEnabled:requestId:block:]_block_invoke.452
+ __74-[CDMServiceGraph addNodeWithName:bindService:aneEnabled:requestId:block:]_block_invoke.454
+ __76+[CDMServiceGraph dispatchServiceGraphRequestLogging:dataDispatcherContext:]_block_invoke.479
+ __76-[CDMCATIChildService buildLegacyBloomFilterAndExactMatchDictForInvocation:]_block_invoke.444
+ __77+[CDMDataDispatcher dispatchCdmResponseData:requestId:dataDispatcherContext:]_block_invoke.392
+ __77+[CDMDataDispatcher dispatchSpanizationData:requestId:dataDispatcherContext:]_block_invoke.424
+ __83+[CDMSSUService(SystemEvent) fetchVoiceShortcutsWithMatcher:assetCollection:block:]_block_invoke.418
+ __83-[CDMCATIChildService constructWeightMatrixForInference:numModels:guids:modelType:]_block_invoke.431
+ __87+[CDMServiceGraph dispatchServiceGraphResponseLogging:requestId:dataDispatcherContext:]_block_invoke.486
+ __89+[CDMDataDispatcher dispatchCurrentTurnTokenizationData:requestId:dataDispatcherContext:]_block_invoke.402
+ __Block_byref_object_copy_.10440
+ __Block_byref_object_copy_.1113
+ __Block_byref_object_copy_.2137
+ __Block_byref_object_copy_.2225
+ __Block_byref_object_copy_.2855
+ __Block_byref_object_copy_.3439
+ __Block_byref_object_copy_.471
+ __Block_byref_object_copy_.501
+ __Block_byref_object_copy_.5176
+ __Block_byref_object_copy_.6583
+ __Block_byref_object_copy_.8106
+ __Block_byref_object_copy_.8685
+ __Block_byref_object_dispose_.10441
+ __Block_byref_object_dispose_.1114
+ __Block_byref_object_dispose_.2138
+ __Block_byref_object_dispose_.2226
+ __Block_byref_object_dispose_.2856
+ __Block_byref_object_dispose_.3440
+ __Block_byref_object_dispose_.472
+ __Block_byref_object_dispose_.502
+ __Block_byref_object_dispose_.5177
+ __Block_byref_object_dispose_.6584
+ __Block_byref_object_dispose_.8107
+ __Block_byref_object_dispose_.8686
+ __block_literal_global.10020
+ __block_literal_global.10335
+ __block_literal_global.10670
+ __block_literal_global.10826
+ __block_literal_global.11096
+ __block_literal_global.1182
+ __block_literal_global.1361
+ __block_literal_global.2159
+ __block_literal_global.324
+ __block_literal_global.326
+ __block_literal_global.404
+ __block_literal_global.406
+ __block_literal_global.406.8192
+ __block_literal_global.409
+ __block_literal_global.433
+ __block_literal_global.4395
+ __block_literal_global.446
+ __block_literal_global.4510
+ __block_literal_global.456
+ __block_literal_global.460
+ __block_literal_global.463
+ __block_literal_global.4642
+ __block_literal_global.467
+ __block_literal_global.475
+ __block_literal_global.494
+ __block_literal_global.5456
+ __block_literal_global.596
+ __block_literal_global.598
+ __block_literal_global.600
+ __block_literal_global.602
+ __block_literal_global.665
+ __block_literal_global.6705
+ __block_literal_global.7517
+ __block_literal_global.7701
+ __block_literal_global.7786
+ __block_literal_global.8259
+ __block_literal_global.8304
+ __block_literal_global.9802
+ getNameStringToEnumDict.onceToken.7785
+ getNameStringToEnumDict.onceToken.8303
- _OUTLINED_FUNCTION_479
- __100+[CDMDataDispatcher dispatchCdmRequestData:requestId:withCurrentServiceGraph:dataDispatcherContext:]_block_invoke.373
- __141+[CDMServiceGraphNode initWithName:forHandler:usingFunction:withError:cancellationBlock:requestId:dataDispatcherContext:serviceMetricsArray:]_block_invoke.360
- __141+[CDMServiceGraphNode initWithName:forHandler:usingFunction:withError:cancellationBlock:requestId:dataDispatcherContext:serviceMetricsArray:]_block_invoke.362
- __141+[CDMServiceGraphNode initWithName:forHandler:usingFunction:withError:cancellationBlock:requestId:dataDispatcherContext:serviceMetricsArray:]_block_invoke.374
- __26-[CDMXPCClient connection]_block_invoke.428
- __32-[CDMMDSServiceGraph buildGraph]_block_invoke.594
- __32-[CDMMDSServiceGraph buildGraph]_block_invoke.598
- __32-[CDMMDSServiceGraph buildGraph]_block_invoke.599
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.618
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.620
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.621
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.622
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.626
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.633
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.634
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.637
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.638
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.652
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.656
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.663
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.664
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.667
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.670
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.677
- __32-[CDMNLUServiceGraph buildGraph]_block_invoke.681
- __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.600
- __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.603
- __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.604
- __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.605
- __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.606
- __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.608
- __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.611
- __35-[CDMNLUPreprocessGraph buildGraph]_block_invoke.629
- __35-[CDMXPCClient areAssetsAvailable:]_block_invoke.433
- __37-[CDMServiceGraph buildGraphInternal]_block_invoke.405
- __38-[CDMEmbeddingServiceGraph buildGraph]_block_invoke.515
- __39-[CDMHelloWorldServiceGraph buildGraph]_block_invoke.590
- __39-[CDMHelloWorldServiceGraph buildGraph]_block_invoke.605
- __41-[CDMSsuInferenceServiceGraph buildGraph]_block_invoke.585
- __41-[CDMSsuInferenceServiceGraph buildGraph]_block_invoke.589
- __42-[CDMCATIChildService setup:assetVersion:]_block_invoke.407
- __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.538
- __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.539
- __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.546
- __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.550
- __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.557
- __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.558
- __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke.564
- __44-[CDMServiceCenter handleSetup:forCallback:]_block_invoke_2.565
- __44-[CDMXPCClient doHandleCommand:forCallback:]_block_invoke.456
- __44-[CDMXPCClient warmupWithCompletionHandler:]_block_invoke.437
- __45-[CDMServiceCenter handleWarmup:forCallback:]_block_invoke.513
- __46-[CDMCATIChildService buildMultiturnFeatures:]_block_invoke.439
- __46-[CDMServiceCenter handleCommand:forCallback:]_block_invoke.491
- __46-[CDMServiceCenter handleCommand:forCallback:]_block_invoke.497
- __46-[CDMServiceCenter handleCommand:forCallback:]_block_invoke.502
- __46-[CDMServiceCenter handleCommand:forCallback:]_block_invoke.504
- __47-[CDMXPCClient waitForDataDispatcherCompletion]_block_invoke.452
- __48-[CDMXPCClient setup:nullableCompletionHandler:]_block_invoke.438
- __61+[CDMDataDispatcher dispatchUaaPData:withResponse:requestId:]_block_invoke.437
- __63-[CDMXPCClient processCDMNluRequest:nullableCompletionHandler:]_block_invoke.445
- __74-[CDMServiceGraph addNodeWithName:bindService:aneEnabled:requestId:block:]_block_invoke.443
- __74-[CDMServiceGraph addNodeWithName:bindService:aneEnabled:requestId:block:]_block_invoke.445
- __76+[CDMServiceGraph dispatchServiceGraphRequestLogging:dataDispatcherContext:]_block_invoke.470
- __76-[CDMCATIChildService buildLegacyBloomFilterAndExactMatchDictForInvocation:]_block_invoke.435
- __77+[CDMDataDispatcher dispatchCdmResponseData:requestId:dataDispatcherContext:]_block_invoke.383
- __77+[CDMDataDispatcher dispatchSpanizationData:requestId:dataDispatcherContext:]_block_invoke.415
- __83+[CDMSSUService(SystemEvent) fetchVoiceShortcutsWithMatcher:assetCollection:block:]_block_invoke.409
- __83-[CDMCATIChildService constructWeightMatrixForInference:numModels:guids:modelType:]_block_invoke.422
- __87+[CDMServiceGraph dispatchServiceGraphResponseLogging:requestId:dataDispatcherContext:]_block_invoke.477
- __89+[CDMDataDispatcher dispatchCurrentTurnTokenizationData:requestId:dataDispatcherContext:]_block_invoke.393
- __Block_byref_object_copy_.10444
- __Block_byref_object_copy_.1112
- __Block_byref_object_copy_.2139
- __Block_byref_object_copy_.2226
- __Block_byref_object_copy_.2856
- __Block_byref_object_copy_.3440
- __Block_byref_object_copy_.462
- __Block_byref_object_copy_.496
- __Block_byref_object_copy_.5175
- __Block_byref_object_copy_.6584
- __Block_byref_object_copy_.8107
- __Block_byref_object_copy_.8686
- __Block_byref_object_dispose_.10445
- __Block_byref_object_dispose_.1113
- __Block_byref_object_dispose_.2140
- __Block_byref_object_dispose_.2227
- __Block_byref_object_dispose_.2857
- __Block_byref_object_dispose_.3441
- __Block_byref_object_dispose_.463
- __Block_byref_object_dispose_.497
- __Block_byref_object_dispose_.5176
- __Block_byref_object_dispose_.6585
- __Block_byref_object_dispose_.8108
- __Block_byref_object_dispose_.8687
- __block_literal_global.10024
- __block_literal_global.10339
- __block_literal_global.10674
- __block_literal_global.10830
- __block_literal_global.11100
- __block_literal_global.1181
- __block_literal_global.1360
- __block_literal_global.2161
- __block_literal_global.315
- __block_literal_global.317
- __block_literal_global.391
- __block_literal_global.395
- __block_literal_global.397
- __block_literal_global.397.8193
- __block_literal_global.424
- __block_literal_global.437
- __block_literal_global.4394
- __block_literal_global.447
- __block_literal_global.4509
- __block_literal_global.451
- __block_literal_global.454
- __block_literal_global.461
- __block_literal_global.4641
- __block_literal_global.466
- __block_literal_global.485
- __block_literal_global.5455
- __block_literal_global.587
- __block_literal_global.589
- __block_literal_global.591
- __block_literal_global.593
- __block_literal_global.656
- __block_literal_global.6706
- __block_literal_global.7518
- __block_literal_global.7702
- __block_literal_global.7787
- __block_literal_global.8260
- __block_literal_global.8305
- __block_literal_global.9806
- getNameStringToEnumDict.onceToken.7786
- getNameStringToEnumDict.onceToken.8304

```
