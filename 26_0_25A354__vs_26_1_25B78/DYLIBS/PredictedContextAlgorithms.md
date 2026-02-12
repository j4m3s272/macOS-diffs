## PredictedContextAlgorithms

> `/System/Library/PrivateFrameworks/PredictedContextAlgorithms.framework/Versions/A/PredictedContextAlgorithms`

```diff

-31.0.0.0.0
-  __TEXT.__text: 0x96970
-  __TEXT.__auth_stubs: 0xec0
-  __TEXT.__objc_methlist: 0x6abc
-  __TEXT.__const: 0xbe4
-  __TEXT.__cstring: 0x33cc
-  __TEXT.__oslogstring: 0x6352
-  __TEXT.__swift5_typeref: 0x2d0
+37.0.0.0.0
+  __TEXT.__text: 0x97cd0
+  __TEXT.__auth_stubs: 0xed0
+  __TEXT.__objc_methlist: 0x6b0c
+  __TEXT.__const: 0xd04
+  __TEXT.__cstring: 0x3429
+  __TEXT.__oslogstring: 0x670f
+  __TEXT.__swift5_typeref: 0x2e0
   __TEXT.__swift5_reflstr: 0x14d
   __TEXT.__swift5_assocty: 0x30
-  __TEXT.__constg_swiftt: 0x4a0
+  __TEXT.__constg_swiftt: 0x4a8
   __TEXT.__swift5_fieldmd: 0x250
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_capture: 0xa0

   __TEXT.__swift_as_ret: 0x20
   __TEXT.__gcc_except_tab: 0x10b8
   __TEXT.__ustring: 0xbe
-  __TEXT.__unwind_info: 0x1950
-  __TEXT.__eh_frame: 0x600
+  __TEXT.__unwind_info: 0x1968
+  __TEXT.__eh_frame: 0x628
   __TEXT.__objc_classname: 0x925
-  __TEXT.__objc_methname: 0xd3d8
-  __TEXT.__objc_methtype: 0x173f
-  __TEXT.__objc_stubs: 0x8a60
+  __TEXT.__objc_methname: 0xd524
+  __TEXT.__objc_methtype: 0x1756
+  __TEXT.__objc_stubs: 0x8b20
   __DATA_CONST.__got: 0x688
   __DATA_CONST.__const: 0x918
   __DATA_CONST.__objc_classlist: 0x370
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2ed8
+  __DATA_CONST.__objc_selrefs: 0x2f18
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x298
   __DATA_CONST.__objc_arraydata: 0xf0
-  __AUTH_CONST.__auth_got: 0x778
+  __AUTH_CONST.__auth_got: 0x780
   __AUTH_CONST.__auth_ptr: 0x190
   __AUTH_CONST.__const: 0xb00
-  __AUTH_CONST.__cfstring: 0x42a0
-  __AUTH_CONST.__objc_const: 0xac88
+  __AUTH_CONST.__cfstring: 0x4360
+  __AUTH_CONST.__objc_const: 0xacb8
   __AUTH_CONST.__objc_doubleobj: 0x180
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_intobj: 0xf0
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x858
+  __AUTH.__objc_data: 0x860
   __AUTH.__data: 0x1b0
-  __DATA.__objc_ivar: 0x734
-  __DATA.__data: 0x258
+  __DATA.__objc_ivar: 0x738
+  __DATA.__data: 0x368
   __DATA.__bss: 0x4a0
   __DATA.__common: 0x10
   __DATA_DIRTY.__objc_data: 0x1e00
-  __DATA_DIRTY.__data: 0x4b0
+  __DATA_DIRTY.__data: 0x3a8
   __DATA_DIRTY.__common: 0x34
   __DATA_DIRTY.__bss: 0x5c0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: AF03E5E7-CF7E-3B2A-9591-A4093A29441E
-  Functions: 2839
-  Symbols:   6377
+  UUID: 6D576F29-AF2E-3DD5-A112-885573E1EE68
+  Functions: 2848
+  Symbols:   6433
   CStrings:  0
 
Symbols:
+ -[PCOutOfPatternLogic _requestRetrainIfNeededWithReason:]
+ -[PCOutOfPatternLogic isAwaitingRetrain]
+ -[PCOutOfPatternLogic isWaitingRetrain]
+ -[PCOutOfPatternLogic resetAwaitingRetrainWithCurrentLocation:inputSignals:]
+ -[PCOutOfPatternLogic setIsAwaitingRetrain:]
+ -[PCWorkoutPredictionAlgorithm _buildWorkoutTypeLocationMapping:]
+ -[PCWorkoutPredictionAlgorithm _hasUserWorkedOutForActivityType:nearCurrentVisit:workoutTypeLocationMap:]
+ -[PCWorkoutPredictionAlgorithm generateWorkoutPredictionsFromProbabilities:atTime:currentVisit:embeddings:clusters:]
+ OBJC_IVAR_$_PCOutOfPatternLogic._isAwaitingRetrain
+ _$s14NeuralNetworks10ScalarTypeOSgMR
+ _$s14NeuralNetworks10ScalarTypeOSgMd
+ _$s14NeuralNetworks10SequentialVyAA6Conv1DVAA4ReLUVGMR
+ _$s14NeuralNetworks10SequentialVyAA6Conv1DVAA4ReLUVGMd
+ _$s14NeuralNetworks10SequentialVyACyAA6Conv1DVAA4ReLUVGAA7FlattenVGMR
+ _$s14NeuralNetworks10SequentialVyACyAA6Conv1DVAA4ReLUVGAA7FlattenVGMd
+ _$s14NeuralNetworks10SequentialVyACyACyAA6Conv1DVAA4ReLUVGAA7FlattenVGAA5DenseVGMR
+ _$s14NeuralNetworks10SequentialVyACyACyAA6Conv1DVAA4ReLUVGAA7FlattenVGAA5DenseVGMd
+ _$s14NeuralNetworks10SequentialVyACyACyACyAA6Conv1DVAA4ReLUVGAA7FlattenVGAA5DenseVGAA7ReshapeVGMR
+ _$s14NeuralNetworks10SequentialVyACyACyACyAA6Conv1DVAA4ReLUVGAA7FlattenVGAA5DenseVGAA7ReshapeVGMd
+ _$s14NeuralNetworks13ComputeDeviceV7bnnsCPUACSgvgZ
+ _$s14NeuralNetworks13ComputeDeviceVSgMR
+ _$s14NeuralNetworks13ComputeDeviceVSgMd
+ _$s14NeuralNetworks13LossReductionOSgMR
+ _$s14NeuralNetworks13LossReductionOSgMd
+ _$s14NeuralNetworks18RegularizationKindOSgMR
+ _$s14NeuralNetworks18RegularizationKindOSgMd
+ _$s14NeuralNetworks20GradientClippingModeOSgMR
+ _$s14NeuralNetworks20GradientClippingModeOSgMd
+ _$s14NeuralNetworks4AdamVyAA10SequentialVyAEyAEyAEyAA6Conv1DVAA4ReLUVGAA7FlattenVGAA5DenseVGAA7ReshapeVGGMR
+ _$s14NeuralNetworks4AdamVyAA10SequentialVyAEyAEyAEyAA6Conv1DVAA4ReLUVGAA7FlattenVGAA5DenseVGAA7ReshapeVGGMd
+ _$s14NeuralNetworks6TensorV15withUnsafeBytesyxxSWKXEKlF
+ _$s18CreateMLComponents13OneHotEncoderV11TransformerVySS_GMR
+ _$s18CreateMLComponents13OneHotEncoderV11TransformerVySS_GMd
+ _$s18CreateMLComponents13OneHotEncoderV11TransformerVySS_GSgMR
+ _$s18CreateMLComponents13OneHotEncoderV11TransformerVySS_GSgMd
+ _$s18CreateMLComponents14OrdinalEncoderV11TransformerVySS_GMR
+ _$s18CreateMLComponents14OrdinalEncoderV11TransformerVySS_GMd
+ _$s18CreateMLComponents14OrdinalEncoderV11TransformerVySS_GSgMR
+ _$s18CreateMLComponents14OrdinalEncoderV11TransformerVySS_GSgMd
+ _$s18CreateMLComponents14OrdinalEncoderVySSGMR
+ _$s18CreateMLComponents14OrdinalEncoderVySSGMd
+ _$s28PCNeuralNetworkSupportBridge0A8NetModelC17predictFromTensor8xPredict01xJ6Matrix9timestepsSaySaySaySfGGGAJ_AISitFAJSWXEfU_
+ _$s28PCNeuralNetworkSupportBridge0A8NetModelC17predictFromTensor8xPredict01xJ6Matrix9timestepsSaySaySaySfGGGAJ_AISitFAJSWXEfU_TA
+ _$s28PCNeuralNetworkSupportBridge0A8NetModelC20getBNNSComputeDevice14NeuralNetworks07ComputeI0VyF
+ _$s28PCNeuralNetworkSupportBridge0A8NetModelC20getBNNSComputeDevice14NeuralNetworks07ComputeI0VyFTj
+ _$s28PCNeuralNetworkSupportBridge0A8NetModelC20getBNNSComputeDevice14NeuralNetworks07ComputeI0VyFTq
+ _$sSSSgMR
+ _$sSSSgMd
+ _$sSaySSSgGMR
+ _$sSaySSSgGMd
+ _$sSaySaySaySfGGGMR
+ _$sSaySaySaySfGGGMd
+ _$sSaySaySfGGMR
+ _$sSaySaySfGGMd
+ _$sSaySfGMR
+ _$sSaySfGMd
+ _$sSaySiGMR
+ _$sSaySiGMd
+ _$sScPSgMR
+ _$sScPSgMd
+ _$ss22KeyedDecodingContainerVy28PCNeuralNetworkSupportBridge0D8NetModelC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMR
+ _$ss22KeyedDecodingContainerVy28PCNeuralNetworkSupportBridge0D8NetModelC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMd
+ _$ss22KeyedDecodingContainerVy28PCNeuralNetworkSupportBridge15NeuralNetConfigC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMR
+ _$ss22KeyedDecodingContainerVy28PCNeuralNetworkSupportBridge15NeuralNetConfigC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMd
+ _$ss22KeyedEncodingContainerVy28PCNeuralNetworkSupportBridge0D8NetModelC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMR
+ _$ss22KeyedEncodingContainerVy28PCNeuralNetworkSupportBridge0D8NetModelC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMd
+ _$ss22KeyedEncodingContainerVy28PCNeuralNetworkSupportBridge15NeuralNetConfigC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMR
+ _$ss22KeyedEncodingContainerVy28PCNeuralNetworkSupportBridge15NeuralNetConfigC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMd
+ _$ss23_ContiguousArrayStorageCy14NeuralNetworks6TensorVGMR
+ _$ss23_ContiguousArrayStorageCy14NeuralNetworks6TensorVGMd
+ _$ss23_ContiguousArrayStorageCySSGMR
+ _$ss23_ContiguousArrayStorageCySSGMd
+ _$ss23_ContiguousArrayStorageCySSSgGMR
+ _$ss23_ContiguousArrayStorageCySSSgGMd
+ _$ss23_ContiguousArrayStorageCySaySaySfGGGMR
+ _$ss23_ContiguousArrayStorageCySaySaySfGGGMd
+ _$ss23_ContiguousArrayStorageCySaySfGGMR
+ _$ss23_ContiguousArrayStorageCySaySfGGMd
+ _$ss23_ContiguousArrayStorageCySfGMR
+ _$ss23_ContiguousArrayStorageCySfGMd
+ _$ss23_ContiguousArrayStorageCySiGMR
+ _$ss23_ContiguousArrayStorageCySiGMd
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMR
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMd
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.17
+ __block_literal_global.20
+ _kLocationFilteringMaxDistanceMiles
+ _objc_msgSend$_buildWorkoutTypeLocationMapping:
+ _objc_msgSend$_hasUserWorkedOutForActivityType:nearCurrentVisit:workoutTypeLocationMap:
+ _objc_msgSend$_requestRetrainIfNeededWithReason:
+ _objc_msgSend$containsValueForKey:
+ _objc_msgSend$generateWorkoutPredictionsFromProbabilities:atTime:currentVisit:embeddings:clusters:
+ _objc_msgSend$isAwaitingRetrain
+ _objc_msgSend$isWaitingRetrain
+ _objc_msgSend$resetAwaitingRetrainWithCurrentLocation:inputSignals:
+ _objc_msgSend$setIsAwaitingRetrain:
+ _symbolic SaySaySaySfGGG
- -[PCWorkoutPredictionAlgorithm generateWorkoutPredictionsFromProbabilities:atTime:embeddings:clusters:]
- _$s14NeuralNetworks10ScalarTypeOSgMD
- _$s14NeuralNetworks10SequentialVyAA6Conv1DVAA4ReLUVGMD
- _$s14NeuralNetworks10SequentialVyACyAA6Conv1DVAA4ReLUVGAA7FlattenVGMD
- _$s14NeuralNetworks10SequentialVyACyACyAA6Conv1DVAA4ReLUVGAA7FlattenVGAA5DenseVGMD
- _$s14NeuralNetworks10SequentialVyACyACyACyAA6Conv1DVAA4ReLUVGAA7FlattenVGAA5DenseVGAA7ReshapeVGMD
- _$s14NeuralNetworks13ComputeDeviceVSgMD
- _$s14NeuralNetworks13LossReductionOSgMD
- _$s14NeuralNetworks18RegularizationKindOSgMD
- _$s14NeuralNetworks20GradientClippingModeOSgMD
- _$s14NeuralNetworks4AdamVyAA10SequentialVyAEyAEyAEyAA6Conv1DVAA4ReLUVGAA7FlattenVGAA5DenseVGAA7ReshapeVGGMD
- _$s14NeuralNetworks6TensorV7scalars2asSayxGxm_tAA0C6ScalarRzlF
- _$s18CreateMLComponents13OneHotEncoderV11TransformerVySS_GMD
- _$s18CreateMLComponents13OneHotEncoderV11TransformerVySS_GSgMD
- _$s18CreateMLComponents14OrdinalEncoderV11TransformerVySS_GMD
- _$s18CreateMLComponents14OrdinalEncoderV11TransformerVySS_GSgMD
- _$s18CreateMLComponents14OrdinalEncoderVySSGMD
- _$sSSSgMD
- _$sSa6append10contentsOfyqd__n_t7ElementQyd__RszSTRd__lFSaySaySfGG_SayAFGTg5
- _$sSaySSSgGMD
- _$sSaySaySfGGMD
- _$sSaySfGMD
- _$sSaySiGMD
- _$sScPSgMD
- _$ss22KeyedDecodingContainerVy28PCNeuralNetworkSupportBridge0D8NetModelC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMD
- _$ss22KeyedDecodingContainerVy28PCNeuralNetworkSupportBridge15NeuralNetConfigC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMD
- _$ss22KeyedEncodingContainerVy28PCNeuralNetworkSupportBridge0D8NetModelC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMD
- _$ss22KeyedEncodingContainerVy28PCNeuralNetworkSupportBridge15NeuralNetConfigC10CodingKeys33_5E3324A45488CAD9EFDF1E72CC9262A7LLOGMD
- _$ss23_ContiguousArrayStorageCy14NeuralNetworks6TensorVGMD
- _$ss23_ContiguousArrayStorageCySSGMD
- _$ss23_ContiguousArrayStorageCySSSgGMD
- _$ss23_ContiguousArrayStorageCySaySaySfGGGMD
- _$ss23_ContiguousArrayStorageCySaySfGGMD
- _$ss23_ContiguousArrayStorageCySfGMD
- _$ss23_ContiguousArrayStorageCySiGMD
- _$ss23_ContiguousArrayStorageCys5UInt8VGMD
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.11
- _objc_msgSend$generateWorkoutPredictionsFromProbabilities:atTime:embeddings:clusters:
- _objc_msgSend$isDominantPlaceForVisits:startDate:endDate:
- _objc_msgSend$predicateWithStartDate:endDate:distanceThreshold:

```
