## SiriInstrumentation

> `/System/Library/PrivateFrameworks/SiriInstrumentation.framework/Versions/A/SiriInstrumentation`

```diff

-3515.7.1.0.0
-  __TEXT.__text: 0xb1afe8
-  __TEXT.__auth_stubs: 0xee0
-  __TEXT.__objc_methlist: 0xd58c4
-  __TEXT.__const: 0x12790
-  __TEXT.__constg_swiftt: 0x6580
-  __TEXT.__swift5_typeref: 0x190c
-  __TEXT.__swift5_builtin: 0x3ae8
+3520.67.1.0.0
+  __TEXT.__text: 0xb6a9c0
+  __TEXT.__auth_stubs: 0xf50
+  __TEXT.__objc_methlist: 0xd8df4
+  __TEXT.__const: 0x130d4
+  __TEXT.__swift5_typeref: 0x1a26
+  __TEXT.__cstring: 0x7dd7c
+  __TEXT.__constg_swiftt: 0x6920
   __TEXT.__swift5_reflstr: 0x212
+  __TEXT.__swift5_fieldmd: 0x42c
+  __TEXT.__swift5_builtin: 0x3cf0
   __TEXT.__swift5_assocty: 0x120
-  __TEXT.__swift5_proto: 0xf44
-  __TEXT.__swift5_types: 0xc18
-  __TEXT.__cstring: 0x7bbb3
-  __TEXT.__swift5_fieldmd: 0x3e8
-  __TEXT.__oslogstring: 0x95
-  __TEXT.__swift5_protos: 0x14
-  __TEXT.__unwind_info: 0x2b350
-  __TEXT.__eh_frame: 0x24d8
-  __TEXT.__objc_classname: 0x15dc0
-  __TEXT.__objc_methname: 0x1281ea
-  __TEXT.__objc_methtype: 0x293fc
-  __TEXT.__objc_stubs: 0x6b180
-  __DATA_CONST.__got: 0x4d88
-  __DATA_CONST.__const: 0x358c0
-  __DATA_CONST.__objc_classlist: 0x4c70
+  __TEXT.__swift5_proto: 0xfc8
+  __TEXT.__swift5_types: 0xc80
+  __TEXT.__oslogstring: 0xc1
+  __TEXT.__swift5_protos: 0x1c
+  __TEXT.__unwind_info: 0x2db50
+  __TEXT.__eh_frame: 0x3980
+  __TEXT.__objc_classname: 0x1624d
+  __TEXT.__objc_methname: 0x12d476
+  __TEXT.__objc_methtype: 0x29e85
+  __TEXT.__objc_stubs: 0x6d080
+  __DATA_CONST.__got: 0x4e28
+  __DATA_CONST.__const: 0x37188
+  __DATA_CONST.__objc_classlist: 0x4d30
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x37760
+  __DATA_CONST.__objc_selrefs: 0x38728
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x7700
-  __AUTH_CONST.__auth_got: 0x778
-  __AUTH_CONST.__auth_ptr: 0x1b30
-  __AUTH_CONST.__const: 0x1c0e0
-  __AUTH_CONST.__cfstring: 0x6b0c0
-  __AUTH_CONST.__objc_const: 0x120f50
+  __DATA_CONST.__objc_superrefs: 0x7878
+  __AUTH_CONST.__auth_got: 0x7b0
+  __AUTH_CONST.__auth_ptr: 0x1c10
+  __AUTH_CONST.__const: 0x1cfe0
+  __AUTH_CONST.__cfstring: 0x6d240
+  __AUTH_CONST.__objc_const: 0x125010
   __AUTH_CONST.__objc_intobj: 0xb70
-  __AUTH.__objc_data: 0x11508
-  __DATA.__objc_ivar: 0xe6a0
-  __DATA.__data: 0x2a48
-  __DATA.__bss: 0x19180
-  __DATA.__common: 0x38
-  __DATA_DIRTY.__objc_data: 0x1e9a8
-  __DATA_DIRTY.__data: 0x388
-  __DATA_DIRTY.__common: 0x18
+  __AUTH.__objc_data: 0x11170
+  __DATA.__objc_ivar: 0xea50
+  __DATA.__data: 0x2b10
+  __DATA.__bss: 0x19e80
+  __DATA.__common: 0x20
+  __DATA_DIRTY.__objc_data: 0x1f4e0
+  __DATA_DIRTY.__data: 0x3b0
+  __DATA_DIRTY.__common: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/Dendrite.framework/Versions/A/Dendrite

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 8AA2E680-1456-3C34-A898-508067DD05F8
-  Functions: 77844
-  Symbols:   121156
+  UUID: B95E0E6A-6B00-340E-B95D-1BAA1208775C
+  Functions: 79265
+  Symbols:   123035
   CStrings:  0
 
Symbols:
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEnded addEntityMetrics:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEnded clearEntityMetrics]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEnded deleteEntityMetrics]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEnded entityMetricsAtIndex:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEnded entityMetricsCount]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEnded entityMetrics]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEnded setEntityMetrics:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric deleteEntityCategory]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric deleteNumEntities]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric dictionaryRepresentation]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric entityCategory]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric hasEntityCategory]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric hasNumEntities]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric hash]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric initWithDictionary:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric initWithJSON:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric isEqual:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric jsonData]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric numEntities]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric readFrom:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric setEntityCategory:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric setHasEntityCategory:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric setHasNumEntities:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric setNumEntities:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric writeTo:]
+ -[ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric(SensitiveConditions) suppressMessageUnderConditions]
+ -[DUSchemaDUEvent deleteSpeechDatasetsRecord]
+ -[DUSchemaDUEvent hasSpeechDatasetsRecord]
+ -[DUSchemaDUEvent setHasSpeechDatasetsRecord:]
+ -[DUSchemaDUEvent setSpeechDatasetsRecord:]
+ -[DUSchemaDUEvent speechDatasetsRecord]
+ -[DUSchemaDUSpeechDatasetsRecord .cxx_destruct]
+ -[DUSchemaDUSpeechDatasetsRecord datasetsCapturedTimestampMs]
+ -[DUSchemaDUSpeechDatasetsRecord deleteDatasetsCapturedTimestampMs]
+ -[DUSchemaDUSpeechDatasetsRecord deleteInteractionId]
+ -[DUSchemaDUSpeechDatasetsRecord dictionaryRepresentation]
+ -[DUSchemaDUSpeechDatasetsRecord hasDatasetsCapturedTimestampMs]
+ -[DUSchemaDUSpeechDatasetsRecord hasInteractionId]
+ -[DUSchemaDUSpeechDatasetsRecord hash]
+ -[DUSchemaDUSpeechDatasetsRecord initWithDictionary:]
+ -[DUSchemaDUSpeechDatasetsRecord initWithJSON:]
+ -[DUSchemaDUSpeechDatasetsRecord interactionId]
+ -[DUSchemaDUSpeechDatasetsRecord isEqual:]
+ -[DUSchemaDUSpeechDatasetsRecord jsonData]
+ -[DUSchemaDUSpeechDatasetsRecord readFrom:]
+ -[DUSchemaDUSpeechDatasetsRecord setDatasetsCapturedTimestampMs:]
+ -[DUSchemaDUSpeechDatasetsRecord setHasDatasetsCapturedTimestampMs:]
+ -[DUSchemaDUSpeechDatasetsRecord setHasInteractionId:]
+ -[DUSchemaDUSpeechDatasetsRecord setInteractionId:]
+ -[DUSchemaDUSpeechDatasetsRecord writeTo:]
+ -[DUSchemaDUSpeechDatasetsRecord(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[DUSchemaDUSpeechDatasetsRecord(SensitiveConditions) suppressMessageUnderConditions]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded .cxx_destruct]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded deleteExecutorAppIntentMetrics]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded deleteResult]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded executorAppIntentMetrics]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded hasExecutorAppIntentMetrics]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded hasResult]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded result]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded setExecutorAppIntentMetrics:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded setHasExecutorAppIntentMetrics:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded setHasResult:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded setResult:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallEnded(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed .cxx_destruct]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed addErrors:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed clearErrors]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed deleteErrorKind]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed deleteErrors]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed errorKind]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed errorsAtIndex:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed errorsCount]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed errors]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed hasErrorKind]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed setErrorKind:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed setErrors:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed setHasErrorKind:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallFailed(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ExecutorSiriSchemaExecutorAppIntentCallStarted(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics .cxx_destruct]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics addExecutorAppIntentSegments:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics clearExecutorAppIntentSegments]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics connectionDurationInNanoSeconds]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics deleteConnectionDurationInNanoSeconds]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics deleteExecutorAppIntentSegments]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics deleteExecutorAppIntentTargetType]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics deleteIsAppBroughtToForeground]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics deleteIsProcessLaunchRequired]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics deleteStartedLiveActivity]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics dictionaryRepresentation]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics executorAppIntentSegmentsAtIndex:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics executorAppIntentSegmentsCount]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics executorAppIntentSegments]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics executorAppIntentTargetType]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics hasConnectionDurationInNanoSeconds]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics hasExecutorAppIntentTargetType]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics hasIsAppBroughtToForeground]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics hasIsProcessLaunchRequired]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics hasStartedLiveActivity]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics hash]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics initWithDictionary:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics initWithJSON:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics isAppBroughtToForeground]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics isEqual:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics isProcessLaunchRequired]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics jsonData]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics readFrom:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setConnectionDurationInNanoSeconds:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setExecutorAppIntentSegments:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setExecutorAppIntentTargetType:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setHasConnectionDurationInNanoSeconds:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setHasExecutorAppIntentTargetType:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setHasIsAppBroughtToForeground:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setHasIsProcessLaunchRequired:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setHasStartedLiveActivity:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setIsAppBroughtToForeground:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setIsProcessLaunchRequired:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics setStartedLiveActivity:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics startedLiveActivity]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics writeTo:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ExecutorSiriSchemaExecutorAppIntentMetrics(SensitiveConditions) suppressMessageUnderConditions]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment .cxx_destruct]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment deleteExecutorAppIntentAttribution]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment deleteExecutorAppIntentTask]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment deleteMachTimeEnd]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment deleteMachTimeStart]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment deleteRequestUUID]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment deleteSessionUUID]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment dictionaryRepresentation]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment executorAppIntentAttribution]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment executorAppIntentTask]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment hasExecutorAppIntentAttribution]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment hasExecutorAppIntentTask]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment hasMachTimeEnd]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment hasMachTimeStart]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment hasRequestUUID]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment hasSessionUUID]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment hash]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment initWithDictionary:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment initWithJSON:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment isEqual:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment jsonData]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment machTimeEnd]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment machTimeStart]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment readFrom:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment requestUUID]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment sessionUUID]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setExecutorAppIntentAttribution:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setExecutorAppIntentTask:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setHasExecutorAppIntentAttribution:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setHasExecutorAppIntentTask:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setHasMachTimeEnd:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setHasMachTimeStart:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setHasRequestUUID:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setHasSessionUUID:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setMachTimeEnd:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setMachTimeStart:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setRequestUUID:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment setSessionUUID:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment writeTo:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ExecutorSiriSchemaExecutorAppIntentSegment(SensitiveConditions) suppressMessageUnderConditions]
+ -[IFPlatformRequestSchemaIFPlatformRequestClientEvent deleteIfPlatformRequestStructuredError]
+ -[IFPlatformRequestSchemaIFPlatformRequestClientEvent hasIfPlatformRequestStructuredError]
+ -[IFPlatformRequestSchemaIFPlatformRequestClientEvent ifPlatformRequestStructuredError]
+ -[IFPlatformRequestSchemaIFPlatformRequestClientEvent setHasIfPlatformRequestStructuredError:]
+ -[IFPlatformRequestSchemaIFPlatformRequestClientEvent setIfPlatformRequestStructuredError:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError .cxx_destruct]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError addErrors:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError clearErrors]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError deleteErrors]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError dictionaryRepresentation]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError errorsAtIndex:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError errorsCount]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError errors]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError hash]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError initWithDictionary:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError initWithJSON:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError isEqual:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError jsonData]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError readFrom:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError setErrors:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError writeTo:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[IFPlatformRequestSchemaIFPlatformRequestStructuredError(SensitiveConditions) suppressMessageUnderConditions]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals .cxx_destruct]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals addModelSelectedOptions:]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals clearModelSelectedOptions]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals deleteIsModelConfirmation]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals deleteIsModelDisambiguation]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals deleteModelSelectedOptions]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals deleteModelVersion]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals hasIsModelConfirmation]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals hasIsModelDisambiguation]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals hasModelVersion]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals isModelConfirmation]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals isModelDisambiguation]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals modelSelectedOptionsAtIndex:]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals modelSelectedOptionsCount]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals modelSelectedOptions]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals modelVersion]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals setHasIsModelConfirmation:]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals setHasIsModelDisambiguation:]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals setHasModelVersion:]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals setIsModelConfirmation:]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals setIsModelDisambiguation:]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals setModelSelectedOptions:]
+ -[INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals setModelVersion:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals .cxx_destruct]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals addModelSelectedOptions:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals clearModelSelectedOptions]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals deleteIsModelConfirmation]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals deleteIsModelDisambiguation]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals deleteModelSelectedOptions]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals deleteModelVersionStr]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals deleteUserPersona]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals hasIsModelConfirmation]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals hasIsModelDisambiguation]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals hasModelVersionStr]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals hasUserPersona]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals isModelConfirmation]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals isModelDisambiguation]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals modelSelectedOptionsAtIndex:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals modelSelectedOptionsCount]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals modelSelectedOptions]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals modelVersionStr]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals setHasIsModelConfirmation:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals setHasIsModelDisambiguation:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals setHasModelVersionStr:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals setHasUserPersona:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals setIsModelConfirmation:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals setIsModelDisambiguation:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals setModelSelectedOptions:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals setModelVersionStr:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals setUserPersona:]
+ -[INFERENCESchemaINFERENCEMusicTrainingIndependentSignals userPersona]
+ -[LRSchemaLRDataClassificationManifest .cxx_destruct]
+ -[LRSchemaLRDataClassificationManifest addExplainabilityIdentifiers:]
+ -[LRSchemaLRDataClassificationManifest classifiedString]
+ -[LRSchemaLRDataClassificationManifest clearExplainabilityIdentifiers]
+ -[LRSchemaLRDataClassificationManifest deleteClassifiedString]
+ -[LRSchemaLRDataClassificationManifest deleteExplainabilityIdentifiers]
+ -[LRSchemaLRDataClassificationManifest deleteIsRedacted]
+ -[LRSchemaLRDataClassificationManifest deleteMetadata]
+ -[LRSchemaLRDataClassificationManifest dictionaryRepresentation]
+ -[LRSchemaLRDataClassificationManifest explainabilityIdentifiersAtIndex:]
+ -[LRSchemaLRDataClassificationManifest explainabilityIdentifiersCount]
+ -[LRSchemaLRDataClassificationManifest explainabilityIdentifiers]
+ -[LRSchemaLRDataClassificationManifest hasClassifiedString]
+ -[LRSchemaLRDataClassificationManifest hasIsRedacted]
+ -[LRSchemaLRDataClassificationManifest hasMetadata]
+ -[LRSchemaLRDataClassificationManifest hash]
+ -[LRSchemaLRDataClassificationManifest initWithDictionary:]
+ -[LRSchemaLRDataClassificationManifest initWithJSON:]
+ -[LRSchemaLRDataClassificationManifest isEqual:]
+ -[LRSchemaLRDataClassificationManifest isRedacted]
+ -[LRSchemaLRDataClassificationManifest jsonData]
+ -[LRSchemaLRDataClassificationManifest metadata]
+ -[LRSchemaLRDataClassificationManifest readFrom:]
+ -[LRSchemaLRDataClassificationManifest setClassifiedString:]
+ -[LRSchemaLRDataClassificationManifest setExplainabilityIdentifiers:]
+ -[LRSchemaLRDataClassificationManifest setHasClassifiedString:]
+ -[LRSchemaLRDataClassificationManifest setHasIsRedacted:]
+ -[LRSchemaLRDataClassificationManifest setHasMetadata:]
+ -[LRSchemaLRDataClassificationManifest setIsRedacted:]
+ -[LRSchemaLRDataClassificationManifest setMetadata:]
+ -[LRSchemaLRDataClassificationManifest writeTo:]
+ -[LRSchemaLRDataClassificationManifest(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[LRSchemaLRDataClassificationManifest(SensitiveConditions) suppressMessageUnderConditions]
+ -[LRSchemaLRDataClassificationMetadata deleteGeneral]
+ -[LRSchemaLRDataClassificationMetadata deleteKind]
+ -[LRSchemaLRDataClassificationMetadata deleteOnDevice]
+ -[LRSchemaLRDataClassificationMetadata deletePartOfARequest]
+ -[LRSchemaLRDataClassificationMetadata deleteSensor]
+ -[LRSchemaLRDataClassificationMetadata deleteTool]
+ -[LRSchemaLRDataClassificationMetadata dictionaryRepresentation]
+ -[LRSchemaLRDataClassificationMetadata general]
+ -[LRSchemaLRDataClassificationMetadata hasGeneral]
+ -[LRSchemaLRDataClassificationMetadata hasKind]
+ -[LRSchemaLRDataClassificationMetadata hasOnDevice]
+ -[LRSchemaLRDataClassificationMetadata hasPartOfARequest]
+ -[LRSchemaLRDataClassificationMetadata hasSensor]
+ -[LRSchemaLRDataClassificationMetadata hasTool]
+ -[LRSchemaLRDataClassificationMetadata hash]
+ -[LRSchemaLRDataClassificationMetadata initWithDictionary:]
+ -[LRSchemaLRDataClassificationMetadata initWithJSON:]
+ -[LRSchemaLRDataClassificationMetadata isEqual:]
+ -[LRSchemaLRDataClassificationMetadata jsonData]
+ -[LRSchemaLRDataClassificationMetadata kind]
+ -[LRSchemaLRDataClassificationMetadata onDevice]
+ -[LRSchemaLRDataClassificationMetadata partOfARequest]
+ -[LRSchemaLRDataClassificationMetadata readFrom:]
+ -[LRSchemaLRDataClassificationMetadata sensor]
+ -[LRSchemaLRDataClassificationMetadata setGeneral:]
+ -[LRSchemaLRDataClassificationMetadata setHasGeneral:]
+ -[LRSchemaLRDataClassificationMetadata setHasKind:]
+ -[LRSchemaLRDataClassificationMetadata setHasOnDevice:]
+ -[LRSchemaLRDataClassificationMetadata setHasPartOfARequest:]
+ -[LRSchemaLRDataClassificationMetadata setHasSensor:]
+ -[LRSchemaLRDataClassificationMetadata setHasTool:]
+ -[LRSchemaLRDataClassificationMetadata setKind:]
+ -[LRSchemaLRDataClassificationMetadata setOnDevice:]
+ -[LRSchemaLRDataClassificationMetadata setPartOfARequest:]
+ -[LRSchemaLRDataClassificationMetadata setSensor:]
+ -[LRSchemaLRDataClassificationMetadata setTool:]
+ -[LRSchemaLRDataClassificationMetadata tool]
+ -[LRSchemaLRDataClassificationMetadata whichProvenance_Type]
+ -[LRSchemaLRDataClassificationMetadata writeTo:]
+ -[LRSchemaLRDataClassificationMetadata(SensitiveConditions) suppressMessageUnderConditions]
+ -[LRSchemaLRRedactionSummaryReported addDataClassificationManifests:]
+ -[LRSchemaLRRedactionSummaryReported clearDataClassificationManifests]
+ -[LRSchemaLRRedactionSummaryReported dataClassificationManifestsAtIndex:]
+ -[LRSchemaLRRedactionSummaryReported dataClassificationManifestsCount]
+ -[LRSchemaLRRedactionSummaryReported dataClassificationManifests]
+ -[LRSchemaLRRedactionSummaryReported deleteDataClassificationManifests]
+ -[LRSchemaLRRedactionSummaryReported setDataClassificationManifests:]
+ -[MTSchemaMTFrameworkRequestSent deleteModelVersion]
+ -[MTSchemaMTFrameworkRequestSent hasModelVersion]
+ -[MTSchemaMTFrameworkRequestSent modelVersion]
+ -[MTSchemaMTFrameworkRequestSent setHasModelVersion:]
+ -[MTSchemaMTFrameworkRequestSent setModelVersion:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported .cxx_destruct]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported addDigests:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported clearDigests]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported deleteDigests]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported deleteFixedDimensions]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported dictionaryRepresentation]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported digestsAtIndex:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported digestsCount]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported digests]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported fixedDimensions]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported hasFixedDimensions]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported hash]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported initWithDictionary:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported initWithJSON:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported isEqual:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported jsonData]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported readFrom:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported setDigests:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported setFixedDimensions:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported setHasFixedDimensions:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported writeTo:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ODDSiriSchemaODDAssetBringUpDigestsReported(SensitiveConditions) suppressMessageUnderConditions]
+ -[ODDSiriSchemaODDAssetBringUpStatus .cxx_destruct]
+ -[ODDSiriSchemaODDAssetBringUpStatus assetBringUpErrorCode]
+ -[ODDSiriSchemaODDAssetBringUpStatus assetBringUpErrorDescription]
+ -[ODDSiriSchemaODDAssetBringUpStatus assetBringUpErrorDomain]
+ -[ODDSiriSchemaODDAssetBringUpStatus assetBringUpState]
+ -[ODDSiriSchemaODDAssetBringUpStatus assetBringUpType]
+ -[ODDSiriSchemaODDAssetBringUpStatus assetSetIdentifier]
+ -[ODDSiriSchemaODDAssetBringUpStatus assetSetName]
+ -[ODDSiriSchemaODDAssetBringUpStatus countOfAssetsInAssetSet]
+ -[ODDSiriSchemaODDAssetBringUpStatus countOfPSUSAssetsPromotedInCurrentOS]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteAssetBringUpErrorCode]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteAssetBringUpErrorDescription]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteAssetBringUpErrorDomain]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteAssetBringUpState]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteAssetBringUpType]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteAssetSetIdentifier]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteAssetSetName]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteCountOfAssetsInAssetSet]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteCountOfPSUSAssetsPromotedInCurrentOS]
+ -[ODDSiriSchemaODDAssetBringUpStatus deletePreviousBuildVersion]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteTimeInSecondsSinceSoftwareUpdate]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteTotalSizeOfAssetsInAssetSet]
+ -[ODDSiriSchemaODDAssetBringUpStatus deleteUafAssetSource]
+ -[ODDSiriSchemaODDAssetBringUpStatus dictionaryRepresentation]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasAssetBringUpErrorCode]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasAssetBringUpErrorDescription]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasAssetBringUpErrorDomain]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasAssetBringUpState]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasAssetBringUpType]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasAssetSetIdentifier]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasAssetSetName]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasCountOfAssetsInAssetSet]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasCountOfPSUSAssetsPromotedInCurrentOS]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasPreviousBuildVersion]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasTimeInSecondsSinceSoftwareUpdate]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasTotalSizeOfAssetsInAssetSet]
+ -[ODDSiriSchemaODDAssetBringUpStatus hasUafAssetSource]
+ -[ODDSiriSchemaODDAssetBringUpStatus hash]
+ -[ODDSiriSchemaODDAssetBringUpStatus initWithDictionary:]
+ -[ODDSiriSchemaODDAssetBringUpStatus initWithJSON:]
+ -[ODDSiriSchemaODDAssetBringUpStatus isEqual:]
+ -[ODDSiriSchemaODDAssetBringUpStatus jsonData]
+ -[ODDSiriSchemaODDAssetBringUpStatus previousBuildVersion]
+ -[ODDSiriSchemaODDAssetBringUpStatus readFrom:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setAssetBringUpErrorCode:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setAssetBringUpErrorDescription:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setAssetBringUpErrorDomain:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setAssetBringUpState:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setAssetBringUpType:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setAssetSetIdentifier:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setAssetSetName:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setCountOfAssetsInAssetSet:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setCountOfPSUSAssetsPromotedInCurrentOS:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasAssetBringUpErrorCode:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasAssetBringUpErrorDescription:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasAssetBringUpErrorDomain:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasAssetBringUpState:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasAssetBringUpType:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasAssetSetIdentifier:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasAssetSetName:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasCountOfAssetsInAssetSet:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasCountOfPSUSAssetsPromotedInCurrentOS:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasPreviousBuildVersion:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasTimeInSecondsSinceSoftwareUpdate:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasTotalSizeOfAssetsInAssetSet:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setHasUafAssetSource:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setPreviousBuildVersion:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setTimeInSecondsSinceSoftwareUpdate:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setTotalSizeOfAssetsInAssetSet:]
+ -[ODDSiriSchemaODDAssetBringUpStatus setUafAssetSource:]
+ -[ODDSiriSchemaODDAssetBringUpStatus timeInSecondsSinceSoftwareUpdate]
+ -[ODDSiriSchemaODDAssetBringUpStatus totalSizeOfAssetsInAssetSet]
+ -[ODDSiriSchemaODDAssetBringUpStatus uafAssetSource]
+ -[ODDSiriSchemaODDAssetBringUpStatus writeTo:]
+ -[ODDSiriSchemaODDAssetBringUpStatus(SensitiveConditions) suppressMessageUnderConditions]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions deleteIsAmbiguousRequest]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions deleteIsGenAIAware]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions deleteIsSuitableForGenAI]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions hasIsAmbiguousRequest]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions hasIsGenAIAware]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions hasIsSuitableForGenAI]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions isAmbiguousRequest]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions isGenAIAware]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions isSuitableForGenAI]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions setHasIsAmbiguousRequest:]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions setHasIsGenAIAware:]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions setHasIsSuitableForGenAI:]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions setIsAmbiguousRequest:]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions setIsGenAIAware:]
+ -[ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions setIsSuitableForGenAI:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts .cxx_destruct]
+ -[ODDSiriSchemaODDAssistantVoicesCounts deleteNeuralFallbackCount]
+ -[ODDSiriSchemaODDAssistantVoicesCounts deleteTurnCounts]
+ -[ODDSiriSchemaODDAssistantVoicesCounts deleteVocalizerFallbackCount]
+ -[ODDSiriSchemaODDAssistantVoicesCounts dictionaryRepresentation]
+ -[ODDSiriSchemaODDAssistantVoicesCounts hasNeuralFallbackCount]
+ -[ODDSiriSchemaODDAssistantVoicesCounts hasTurnCounts]
+ -[ODDSiriSchemaODDAssistantVoicesCounts hasVocalizerFallbackCount]
+ -[ODDSiriSchemaODDAssistantVoicesCounts hash]
+ -[ODDSiriSchemaODDAssistantVoicesCounts initWithDictionary:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts initWithJSON:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts isEqual:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts jsonData]
+ -[ODDSiriSchemaODDAssistantVoicesCounts neuralFallbackCount]
+ -[ODDSiriSchemaODDAssistantVoicesCounts readFrom:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts setHasNeuralFallbackCount:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts setHasTurnCounts:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts setHasVocalizerFallbackCount:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts setNeuralFallbackCount:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts setTurnCounts:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts setVocalizerFallbackCount:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts turnCounts]
+ -[ODDSiriSchemaODDAssistantVoicesCounts vocalizerFallbackCount]
+ -[ODDSiriSchemaODDAssistantVoicesCounts writeTo:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ODDSiriSchemaODDAssistantVoicesCounts(SensitiveConditions) suppressMessageUnderConditions]
+ -[ODDSiriSchemaODDAssistantVoicesDigest .cxx_destruct]
+ -[ODDSiriSchemaODDAssistantVoicesDigest counts]
+ -[ODDSiriSchemaODDAssistantVoicesDigest deleteCounts]
+ -[ODDSiriSchemaODDAssistantVoicesDigest deleteDimensions]
+ -[ODDSiriSchemaODDAssistantVoicesDigest deleteTuples]
+ -[ODDSiriSchemaODDAssistantVoicesDigest dictionaryRepresentation]
+ -[ODDSiriSchemaODDAssistantVoicesDigest dimensions]
+ -[ODDSiriSchemaODDAssistantVoicesDigest hasCounts]
+ -[ODDSiriSchemaODDAssistantVoicesDigest hasDimensions]
+ -[ODDSiriSchemaODDAssistantVoicesDigest hasTuples]
+ -[ODDSiriSchemaODDAssistantVoicesDigest hash]
+ -[ODDSiriSchemaODDAssistantVoicesDigest initWithDictionary:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest initWithJSON:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest isEqual:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest jsonData]
+ -[ODDSiriSchemaODDAssistantVoicesDigest readFrom:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest setCounts:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest setDimensions:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest setHasCounts:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest setHasDimensions:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest setHasTuples:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest setTuples:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest tuples]
+ -[ODDSiriSchemaODDAssistantVoicesDigest writeTo:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ODDSiriSchemaODDAssistantVoicesDigest(SensitiveConditions) suppressMessageUnderConditions]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported .cxx_destruct]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported addDigests:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported clearDigests]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported deleteDigests]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported deleteFixedDimensions]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported dictionaryRepresentation]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported digestsAtIndex:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported digestsCount]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported digests]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported fixedDimensions]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported hasFixedDimensions]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported hash]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported initWithDictionary:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported initWithJSON:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported isEqual:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported jsonData]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported readFrom:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported setDigests:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported setFixedDimensions:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported setHasFixedDimensions:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported writeTo:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ODDSiriSchemaODDAssistantVoicesDigestsReported(SensitiveConditions) suppressMessageUnderConditions]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions .cxx_destruct]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions addErrorCodes:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions assistantDimensions]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions clearErrorCodes]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions clientId]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions deleteAssistantDimensions]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions deleteClientId]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions deleteErrorCodes]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions deleteSynthesisSource]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions deleteTtsStatus]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions deleteVoiceName]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions deleteVoiceType]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions dictionaryRepresentation]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions errorCodesAtIndex:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions errorCodesCount]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions errorCodes]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions hasAssistantDimensions]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions hasClientId]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions hasSynthesisSource]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions hasTtsStatus]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions hasVoiceName]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions hasVoiceType]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions hash]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions initWithDictionary:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions initWithJSON:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions isEqual:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions jsonData]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions readFrom:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setAssistantDimensions:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setClientId:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setErrorCodes:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setHasAssistantDimensions:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setHasClientId:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setHasSynthesisSource:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setHasTtsStatus:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setHasVoiceName:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setHasVoiceType:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setSynthesisSource:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setTtsStatus:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setVoiceName:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions setVoiceType:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions synthesisSource]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions ttsStatus]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions voiceName]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions voiceType]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions writeTo:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[ODDSiriSchemaODDAssistantVoicesDimensions(SensitiveConditions) suppressMessageUnderConditions]
+ -[ODDSiriSchemaODDAssistantVoicesTuples .cxx_destruct]
+ -[ODDSiriSchemaODDAssistantVoicesTuples addAutoMOS:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples addCustomerPerceivedLatencyInSec:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples addSpeakingDurationInSec:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples autoMOSAtIndex:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples autoMOSCount]
+ -[ODDSiriSchemaODDAssistantVoicesTuples autoMOSs]
+ -[ODDSiriSchemaODDAssistantVoicesTuples clearAutoMOS]
+ -[ODDSiriSchemaODDAssistantVoicesTuples clearCustomerPerceivedLatencyInSec]
+ -[ODDSiriSchemaODDAssistantVoicesTuples clearSpeakingDurationInSec]
+ -[ODDSiriSchemaODDAssistantVoicesTuples customerPerceivedLatencyInSecAtIndex:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples customerPerceivedLatencyInSecCount]
+ -[ODDSiriSchemaODDAssistantVoicesTuples customerPerceivedLatencyInSecs]
+ -[ODDSiriSchemaODDAssistantVoicesTuples deleteAutoMOS]
+ -[ODDSiriSchemaODDAssistantVoicesTuples deleteCustomerPerceivedLatencyInSec]
+ -[ODDSiriSchemaODDAssistantVoicesTuples deleteSpeakingDurationInSec]
+ -[ODDSiriSchemaODDAssistantVoicesTuples dictionaryRepresentation]
+ -[ODDSiriSchemaODDAssistantVoicesTuples hash]
+ -[ODDSiriSchemaODDAssistantVoicesTuples initWithDictionary:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples initWithJSON:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples isEqual:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples jsonData]
+ -[ODDSiriSchemaODDAssistantVoicesTuples readFrom:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples setAutoMOSs:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples setCustomerPerceivedLatencyInSecs:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples setSpeakingDurationInSecs:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples speakingDurationInSecAtIndex:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples speakingDurationInSecCount]
+ -[ODDSiriSchemaODDAssistantVoicesTuples speakingDurationInSecs]
+ -[ODDSiriSchemaODDAssistantVoicesTuples writeTo:]
+ -[ODDSiriSchemaODDAssistantVoicesTuples(SensitiveConditions) suppressMessageUnderConditions]
+ -[ODDSiriSchemaODDAttentionInvocationCounts .cxx_destruct]
+ -[ODDSiriSchemaODDAttentionInvocationCounts acousticMitigatorAcceptPostAcousticMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts addNearMissCheckerScoreList:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts addNearMissPitchList:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts addNearMissSNRList:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts addNearMissWithRetryList:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts addNearMissWithTriggerPhraseList:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts clearNearMissCheckerScoreList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts clearNearMissPitchList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts clearNearMissSNRList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts clearNearMissWithRetryList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts clearNearMissWithTriggerPhraseList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts contextualMitigatorAcceptPostContextualMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteAcousticMitigatorAcceptPostAcousticMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteContextualMitigatorAcceptPostContextualMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteEstimatedSiriMissCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteFalseWakeWithAcousticMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteFalseWakeWithContextualMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteFalseWakeWithLwSpkidMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteHasMultiKeyboards]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteLwSpkidMitigatorAcceptPostLwSpkidMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteNearMissCheckerScoreList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteNearMissPitchList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteNearMissSNRList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteNearMissWithRetryList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteNearMissWithTriggerPhraseList]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deletePhsRejectCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteSecondPassAcceptCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteSecondPassRejectCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts deleteSiriActivationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts estimatedSiriMissCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts falseWakeWithAcousticMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts falseWakeWithContextualMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts falseWakeWithLwSpkidMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasAcousticMitigatorAcceptPostAcousticMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasContextualMitigatorAcceptPostContextualMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasEstimatedSiriMissCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasFalseWakeWithAcousticMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasFalseWakeWithContextualMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasFalseWakeWithLwSpkidMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasHasMultiKeyboards]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasLwSpkidMitigatorAcceptPostLwSpkidMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasMultiKeyboards]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasPhsRejectCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasSecondPassAcceptCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasSecondPassRejectCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts hasSiriActivationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts lwSpkidMitigatorAcceptPostLwSpkidMitigationCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissCheckerScoreListAtIndex:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissCheckerScoreListCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissCheckerScoreLists]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissPitchListAtIndex:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissPitchListCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissPitchLists]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissSNRListAtIndex:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissSNRListCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissSNRLists]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissWithRetryListAtIndex:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissWithRetryListCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissWithRetryLists]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissWithTriggerPhraseListAtIndex:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissWithTriggerPhraseListCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts nearMissWithTriggerPhraseLists]
+ -[ODDSiriSchemaODDAttentionInvocationCounts phsRejectCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts secondPassAcceptCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts secondPassRejectCount]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setAcousticMitigatorAcceptPostAcousticMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setContextualMitigatorAcceptPostContextualMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setEstimatedSiriMissCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setFalseWakeWithAcousticMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setFalseWakeWithContextualMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setFalseWakeWithLwSpkidMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasAcousticMitigatorAcceptPostAcousticMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasContextualMitigatorAcceptPostContextualMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasEstimatedSiriMissCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasFalseWakeWithAcousticMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasFalseWakeWithContextualMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasFalseWakeWithLwSpkidMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasHasMultiKeyboards:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasLwSpkidMitigatorAcceptPostLwSpkidMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasMultiKeyboards:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasPhsRejectCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasSecondPassAcceptCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasSecondPassRejectCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setHasSiriActivationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setLwSpkidMitigatorAcceptPostLwSpkidMitigationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setNearMissCheckerScoreLists:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setNearMissPitchLists:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setNearMissSNRLists:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setNearMissWithRetryLists:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setNearMissWithTriggerPhraseLists:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setPhsRejectCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setSecondPassAcceptCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setSecondPassRejectCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts setSiriActivationCount:]
+ -[ODDSiriSchemaODDAttentionInvocationCounts siriActivationCount]
+ -[ODDSiriSchemaODDExecutionMetadataReported deleteScheduleType]
+ -[ODDSiriSchemaODDExecutionMetadataReported hasScheduleType]
+ -[ODDSiriSchemaODDExecutionMetadataReported scheduleType]
+ -[ODDSiriSchemaODDExecutionMetadataReported setHasScheduleType:]
+ -[ODDSiriSchemaODDExecutionMetadataReported setScheduleType:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteTotalNumberOfBytesDownloaded]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasTotalNumberOfBytesDownloaded]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasTotalNumberOfBytesDownloaded:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setTotalNumberOfBytesDownloaded:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus totalNumberOfBytesDownloaded]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions deleteOrchMode]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions hasOrchMode]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions orchMode]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions setHasOrchMode:]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions setOrchMode:]
+ -[ODDSiriSchemaODDSiriClientEvent assetBringUpDigestsReported]
+ -[ODDSiriSchemaODDSiriClientEvent assistantVoicesDigestsReported]
+ -[ODDSiriSchemaODDSiriClientEvent deleteAssetBringUpDigestsReported]
+ -[ODDSiriSchemaODDSiriClientEvent deleteAssistantVoicesDigestsReported]
+ -[ODDSiriSchemaODDSiriClientEvent hasAssetBringUpDigestsReported]
+ -[ODDSiriSchemaODDSiriClientEvent hasAssistantVoicesDigestsReported]
+ -[ODDSiriSchemaODDSiriClientEvent setAssetBringUpDigestsReported:]
+ -[ODDSiriSchemaODDSiriClientEvent setAssistantVoicesDigestsReported:]
+ -[ODDSiriSchemaODDSiriClientEvent setHasAssetBringUpDigestsReported:]
+ -[ODDSiriSchemaODDSiriClientEvent setHasAssistantVoicesDigestsReported:]
+ -[ODDSiriSchemaODDVoiceProperties deleteVoiceName]
+ -[ODDSiriSchemaODDVoiceProperties hasVoiceName]
+ -[ODDSiriSchemaODDVoiceProperties setHasVoiceName:]
+ -[ODDSiriSchemaODDVoiceProperties setVoiceName:]
+ -[ODDSiriSchemaODDVoiceProperties voiceName]
+ -[ORCHSchemaORCHRequestFailed .cxx_destruct]
+ -[ORCHSchemaORCHRequestFailed deleteError]
+ -[ORCHSchemaORCHRequestFailed error]
+ -[ORCHSchemaORCHRequestFailed hasError]
+ -[ORCHSchemaORCHRequestFailed setError:]
+ -[ORCHSchemaORCHRequestFailed setHasError:]
+ -[ORCHSchemaORCHRequestFailed(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[PNRODSchemaPNRODClientEvent deletePnrodSiriMetricsAndDims]
+ -[PNRODSchemaPNRODClientEvent hasPnrodSiriMetricsAndDims]
+ -[PNRODSchemaPNRODClientEvent pnrodSiriMetricsAndDims]
+ -[PNRODSchemaPNRODClientEvent setHasPnrodSiriMetricsAndDims:]
+ -[PNRODSchemaPNRODClientEvent setPnrodSiriMetricsAndDims:]
+ -[PNRODSchemaPNRODDimension .cxx_destruct]
+ -[PNRODSchemaPNRODDimension deleteDimensionNameIndex]
+ -[PNRODSchemaPNRODDimension deleteDimensionValueBoolean]
+ -[PNRODSchemaPNRODDimension deleteDimensionValueFloat]
+ -[PNRODSchemaPNRODDimension deleteDimensionValueInteger]
+ -[PNRODSchemaPNRODDimension deleteModelIdentifier]
+ -[PNRODSchemaPNRODDimension deleteToolId]
+ -[PNRODSchemaPNRODDimension dictionaryRepresentation]
+ -[PNRODSchemaPNRODDimension dimensionNameIndex]
+ -[PNRODSchemaPNRODDimension dimensionValueBoolean]
+ -[PNRODSchemaPNRODDimension dimensionValueFloat]
+ -[PNRODSchemaPNRODDimension dimensionValueInteger]
+ -[PNRODSchemaPNRODDimension hasDimensionNameIndex]
+ -[PNRODSchemaPNRODDimension hasDimensionValueBoolean]
+ -[PNRODSchemaPNRODDimension hasDimensionValueFloat]
+ -[PNRODSchemaPNRODDimension hasDimensionValueInteger]
+ -[PNRODSchemaPNRODDimension hasModelIdentifier]
+ -[PNRODSchemaPNRODDimension hasToolId]
+ -[PNRODSchemaPNRODDimension hash]
+ -[PNRODSchemaPNRODDimension initWithDictionary:]
+ -[PNRODSchemaPNRODDimension initWithJSON:]
+ -[PNRODSchemaPNRODDimension isEqual:]
+ -[PNRODSchemaPNRODDimension jsonData]
+ -[PNRODSchemaPNRODDimension modelIdentifier]
+ -[PNRODSchemaPNRODDimension readFrom:]
+ -[PNRODSchemaPNRODDimension setDimensionNameIndex:]
+ -[PNRODSchemaPNRODDimension setDimensionValueBoolean:]
+ -[PNRODSchemaPNRODDimension setDimensionValueFloat:]
+ -[PNRODSchemaPNRODDimension setDimensionValueInteger:]
+ -[PNRODSchemaPNRODDimension setHasDimensionNameIndex:]
+ -[PNRODSchemaPNRODDimension setHasDimensionValueBoolean:]
+ -[PNRODSchemaPNRODDimension setHasDimensionValueFloat:]
+ -[PNRODSchemaPNRODDimension setHasDimensionValueInteger:]
+ -[PNRODSchemaPNRODDimension setHasModelIdentifier:]
+ -[PNRODSchemaPNRODDimension setHasToolId:]
+ -[PNRODSchemaPNRODDimension setModelIdentifier:]
+ -[PNRODSchemaPNRODDimension setToolId:]
+ -[PNRODSchemaPNRODDimension toolId]
+ -[PNRODSchemaPNRODDimension writeTo:]
+ -[PNRODSchemaPNRODDimension(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[PNRODSchemaPNRODDimension(SensitiveConditions) suppressMessageUnderConditions]
+ -[PNRODSchemaPNRODFailureInfo addErrors:]
+ -[PNRODSchemaPNRODFailureInfo clearErrors]
+ -[PNRODSchemaPNRODFailureInfo deleteErrors]
+ -[PNRODSchemaPNRODFailureInfo errorsAtIndex:]
+ -[PNRODSchemaPNRODFailureInfo errorsCount]
+ -[PNRODSchemaPNRODFailureInfo errors]
+ -[PNRODSchemaPNRODFailureInfo setErrors:]
+ -[PNRODSchemaPNRODMetricDuration deleteMetricsNameIndex]
+ -[PNRODSchemaPNRODMetricDuration hasMetricsNameIndex]
+ -[PNRODSchemaPNRODMetricDuration metricsNameIndex]
+ -[PNRODSchemaPNRODMetricDuration setHasMetricsNameIndex:]
+ -[PNRODSchemaPNRODMetricDuration setMetricsNameIndex:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims .cxx_destruct]
+ -[PNRODSchemaPnRODSiriMetricsAndDims componentIndex]
+ -[PNRODSchemaPnRODSiriMetricsAndDims componentInvocationId]
+ -[PNRODSchemaPnRODSiriMetricsAndDims deleteComponentIndex]
+ -[PNRODSchemaPnRODSiriMetricsAndDims deleteComponentInvocationId]
+ -[PNRODSchemaPnRODSiriMetricsAndDims deleteDimensionValue]
+ -[PNRODSchemaPnRODSiriMetricsAndDims deleteFailureInfo]
+ -[PNRODSchemaPnRODSiriMetricsAndDims deleteMetricDuration]
+ -[PNRODSchemaPnRODSiriMetricsAndDims deleteTurnId]
+ -[PNRODSchemaPnRODSiriMetricsAndDims dictionaryRepresentation]
+ -[PNRODSchemaPnRODSiriMetricsAndDims dimensionValue]
+ -[PNRODSchemaPnRODSiriMetricsAndDims failureInfo]
+ -[PNRODSchemaPnRODSiriMetricsAndDims hasComponentIndex]
+ -[PNRODSchemaPnRODSiriMetricsAndDims hasComponentInvocationId]
+ -[PNRODSchemaPnRODSiriMetricsAndDims hasDimensionValue]
+ -[PNRODSchemaPnRODSiriMetricsAndDims hasFailureInfo]
+ -[PNRODSchemaPnRODSiriMetricsAndDims hasMetricDuration]
+ -[PNRODSchemaPnRODSiriMetricsAndDims hasTurnId]
+ -[PNRODSchemaPnRODSiriMetricsAndDims hash]
+ -[PNRODSchemaPnRODSiriMetricsAndDims initWithDictionary:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims initWithJSON:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims isEqual:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims jsonData]
+ -[PNRODSchemaPnRODSiriMetricsAndDims metricDuration]
+ -[PNRODSchemaPnRODSiriMetricsAndDims readFrom:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setComponentIndex:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setComponentInvocationId:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setDimensionValue:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setFailureInfo:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setHasComponentIndex:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setHasComponentInvocationId:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setHasDimensionValue:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setHasFailureInfo:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setHasMetricDuration:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setHasTurnId:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setMetricDuration:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims setTurnId:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims turnId]
+ -[PNRODSchemaPnRODSiriMetricsAndDims writeTo:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[PNRODSchemaPnRODSiriMetricsAndDims(SensitiveConditions) suppressMessageUnderConditions]
+ -[RESOLVESchemaRESOLVEClientEventMetadata .cxx_destruct]
+ -[RESOLVESchemaRESOLVEClientEventMetadata deleteResolveId]
+ -[RESOLVESchemaRESOLVEClientEventMetadata dictionaryRepresentation]
+ -[RESOLVESchemaRESOLVEClientEventMetadata hasResolveId]
+ -[RESOLVESchemaRESOLVEClientEventMetadata hash]
+ -[RESOLVESchemaRESOLVEClientEventMetadata initWithDictionary:]
+ -[RESOLVESchemaRESOLVEClientEventMetadata initWithJSON:]
+ -[RESOLVESchemaRESOLVEClientEventMetadata isEqual:]
+ -[RESOLVESchemaRESOLVEClientEventMetadata jsonData]
+ -[RESOLVESchemaRESOLVEClientEventMetadata readFrom:]
+ -[RESOLVESchemaRESOLVEClientEventMetadata resolveId]
+ -[RESOLVESchemaRESOLVEClientEventMetadata setHasResolveId:]
+ -[RESOLVESchemaRESOLVEClientEventMetadata setResolveId:]
+ -[RESOLVESchemaRESOLVEClientEventMetadata writeTo:]
+ -[RESOLVESchemaRESOLVEClientEventMetadata(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[RESOLVESchemaRESOLVEClientEventMetadata(SensitiveConditions) suppressMessageUnderConditions]
+ -[SADSchemaSADAssetBringUpState .cxx_destruct]
+ -[SADSchemaSADAssetBringUpState assetBringUpErrorCode]
+ -[SADSchemaSADAssetBringUpState assetBringUpErrorDescription]
+ -[SADSchemaSADAssetBringUpState assetBringUpErrorDomain]
+ -[SADSchemaSADAssetBringUpState assetBringUpState]
+ -[SADSchemaSADAssetBringUpState assetBringUpType]
+ -[SADSchemaSADAssetBringUpState assetSetIdentifier]
+ -[SADSchemaSADAssetBringUpState assetType]
+ -[SADSchemaSADAssetBringUpState countOfAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState countOfFactoryAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState countOfOTAAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState countOfPSUSAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState countOfPSUSAssetsPromotedInCurrentOS]
+ -[SADSchemaSADAssetBringUpState currentBuildVersion]
+ -[SADSchemaSADAssetBringUpState deleteAssetBringUpErrorCode]
+ -[SADSchemaSADAssetBringUpState deleteAssetBringUpErrorDescription]
+ -[SADSchemaSADAssetBringUpState deleteAssetBringUpErrorDomain]
+ -[SADSchemaSADAssetBringUpState deleteAssetBringUpState]
+ -[SADSchemaSADAssetBringUpState deleteAssetBringUpType]
+ -[SADSchemaSADAssetBringUpState deleteAssetSetIdentifier]
+ -[SADSchemaSADAssetBringUpState deleteAssetType]
+ -[SADSchemaSADAssetBringUpState deleteCountOfAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState deleteCountOfFactoryAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState deleteCountOfOTAAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState deleteCountOfPSUSAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState deleteCountOfPSUSAssetsPromotedInCurrentOS]
+ -[SADSchemaSADAssetBringUpState deleteCurrentBuildVersion]
+ -[SADSchemaSADAssetBringUpState deletePreviousBuildVersion]
+ -[SADSchemaSADAssetBringUpState deleteTimeInSecondsSinceSoftwareUpdate]
+ -[SADSchemaSADAssetBringUpState deleteTotalSizeOfAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState deleteTotalSizeOfFactoryAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState deleteTotalSizeOfOTAAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState deleteTotalSizeOfPSUSAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState dictionaryRepresentation]
+ -[SADSchemaSADAssetBringUpState hasAssetBringUpErrorCode]
+ -[SADSchemaSADAssetBringUpState hasAssetBringUpErrorDescription]
+ -[SADSchemaSADAssetBringUpState hasAssetBringUpErrorDomain]
+ -[SADSchemaSADAssetBringUpState hasAssetBringUpState]
+ -[SADSchemaSADAssetBringUpState hasAssetBringUpType]
+ -[SADSchemaSADAssetBringUpState hasAssetSetIdentifier]
+ -[SADSchemaSADAssetBringUpState hasAssetType]
+ -[SADSchemaSADAssetBringUpState hasCountOfAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState hasCountOfFactoryAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState hasCountOfOTAAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState hasCountOfPSUSAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState hasCountOfPSUSAssetsPromotedInCurrentOS]
+ -[SADSchemaSADAssetBringUpState hasCurrentBuildVersion]
+ -[SADSchemaSADAssetBringUpState hasPreviousBuildVersion]
+ -[SADSchemaSADAssetBringUpState hasTimeInSecondsSinceSoftwareUpdate]
+ -[SADSchemaSADAssetBringUpState hasTotalSizeOfAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState hasTotalSizeOfFactoryAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState hasTotalSizeOfOTAAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState hasTotalSizeOfPSUSAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState hash]
+ -[SADSchemaSADAssetBringUpState initWithDictionary:]
+ -[SADSchemaSADAssetBringUpState initWithJSON:]
+ -[SADSchemaSADAssetBringUpState isEqual:]
+ -[SADSchemaSADAssetBringUpState jsonData]
+ -[SADSchemaSADAssetBringUpState previousBuildVersion]
+ -[SADSchemaSADAssetBringUpState readFrom:]
+ -[SADSchemaSADAssetBringUpState setAssetBringUpErrorCode:]
+ -[SADSchemaSADAssetBringUpState setAssetBringUpErrorDescription:]
+ -[SADSchemaSADAssetBringUpState setAssetBringUpErrorDomain:]
+ -[SADSchemaSADAssetBringUpState setAssetBringUpState:]
+ -[SADSchemaSADAssetBringUpState setAssetBringUpType:]
+ -[SADSchemaSADAssetBringUpState setAssetSetIdentifier:]
+ -[SADSchemaSADAssetBringUpState setAssetType:]
+ -[SADSchemaSADAssetBringUpState setCountOfAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setCountOfFactoryAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setCountOfOTAAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setCountOfPSUSAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setCountOfPSUSAssetsPromotedInCurrentOS:]
+ -[SADSchemaSADAssetBringUpState setCurrentBuildVersion:]
+ -[SADSchemaSADAssetBringUpState setHasAssetBringUpErrorCode:]
+ -[SADSchemaSADAssetBringUpState setHasAssetBringUpErrorDescription:]
+ -[SADSchemaSADAssetBringUpState setHasAssetBringUpErrorDomain:]
+ -[SADSchemaSADAssetBringUpState setHasAssetBringUpState:]
+ -[SADSchemaSADAssetBringUpState setHasAssetBringUpType:]
+ -[SADSchemaSADAssetBringUpState setHasAssetSetIdentifier:]
+ -[SADSchemaSADAssetBringUpState setHasAssetType:]
+ -[SADSchemaSADAssetBringUpState setHasCountOfAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setHasCountOfFactoryAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setHasCountOfOTAAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setHasCountOfPSUSAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setHasCountOfPSUSAssetsPromotedInCurrentOS:]
+ -[SADSchemaSADAssetBringUpState setHasCurrentBuildVersion:]
+ -[SADSchemaSADAssetBringUpState setHasPreviousBuildVersion:]
+ -[SADSchemaSADAssetBringUpState setHasTimeInSecondsSinceSoftwareUpdate:]
+ -[SADSchemaSADAssetBringUpState setHasTotalSizeOfAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setHasTotalSizeOfFactoryAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setHasTotalSizeOfOTAAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setHasTotalSizeOfPSUSAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setPreviousBuildVersion:]
+ -[SADSchemaSADAssetBringUpState setTimeInSecondsSinceSoftwareUpdate:]
+ -[SADSchemaSADAssetBringUpState setTotalSizeOfAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setTotalSizeOfFactoryAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setTotalSizeOfOTAAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState setTotalSizeOfPSUSAssetsInAssetSet:]
+ -[SADSchemaSADAssetBringUpState timeInSecondsSinceSoftwareUpdate]
+ -[SADSchemaSADAssetBringUpState totalSizeOfAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState totalSizeOfFactoryAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState totalSizeOfOTAAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState totalSizeOfPSUSAssetsInAssetSet]
+ -[SADSchemaSADAssetBringUpState writeTo:]
+ -[SADSchemaSADAssetBringUpState(SensitiveConditions) suppressMessageUnderConditions]
+ -[SADSchemaSADClientEvent assetBringUpState]
+ -[SADSchemaSADClientEvent deleteAssetBringUpState]
+ -[SADSchemaSADClientEvent hasAssetBringUpState]
+ -[SADSchemaSADClientEvent setAssetBringUpState:]
+ -[SADSchemaSADClientEvent setHasAssetBringUpState:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteTotalNumberOfBytesDownloaded]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasTotalNumberOfBytesDownloaded]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasTotalNumberOfBytesDownloaded:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setTotalNumberOfBytesDownloaded:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus totalNumberOfBytesDownloaded]
+ -[SIRISETUPSchemaSIRISETUPClientEvent coreFollowUpPosted]
+ -[SIRISETUPSchemaSIRISETUPClientEvent deleteCoreFollowUpPosted]
+ -[SIRISETUPSchemaSIRISETUPClientEvent deleteOnboardingStarted]
+ -[SIRISETUPSchemaSIRISETUPClientEvent hasCoreFollowUpPosted]
+ -[SIRISETUPSchemaSIRISETUPClientEvent hasOnboardingStarted]
+ -[SIRISETUPSchemaSIRISETUPClientEvent onboardingStarted]
+ -[SIRISETUPSchemaSIRISETUPClientEvent setCoreFollowUpPosted:]
+ -[SIRISETUPSchemaSIRISETUPClientEvent setHasCoreFollowUpPosted:]
+ -[SIRISETUPSchemaSIRISETUPClientEvent setHasOnboardingStarted:]
+ -[SIRISETUPSchemaSIRISETUPClientEvent setOnboardingStarted:]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted .cxx_destruct]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted actionURL]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted deleteActionURL]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted dictionaryRepresentation]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted hasActionURL]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted hash]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted initWithDictionary:]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted initWithJSON:]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted isEqual:]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted jsonData]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted readFrom:]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted setActionURL:]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted setHasActionURL:]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted writeTo:]
+ -[SIRISETUPSchemaSIRISETUPCoreFollowUpPosted(SensitiveConditions) suppressMessageUnderConditions]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted deleteMode]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted dictionaryRepresentation]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted hasMode]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted hash]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted initWithDictionary:]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted initWithJSON:]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted isEqual:]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted jsonData]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted mode]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted readFrom:]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted setHasMode:]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted setMode:]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted writeTo:]
+ -[SIRISETUPSchemaSIRISETUPOnboardingStarted(SensitiveConditions) suppressMessageUnderConditions]
+ -[SISchemaErrorInfo .cxx_destruct]
+ -[SISchemaErrorInfo code]
+ -[SISchemaErrorInfo deleteCode]
+ -[SISchemaErrorInfo deleteDomain]
+ -[SISchemaErrorInfo dictionaryRepresentation]
+ -[SISchemaErrorInfo domain]
+ -[SISchemaErrorInfo hasCode]
+ -[SISchemaErrorInfo hasDomain]
+ -[SISchemaErrorInfo hash]
+ -[SISchemaErrorInfo initWithDictionary:]
+ -[SISchemaErrorInfo initWithJSON:]
+ -[SISchemaErrorInfo isEqual:]
+ -[SISchemaErrorInfo jsonData]
+ -[SISchemaErrorInfo readFrom:]
+ -[SISchemaErrorInfo setCode:]
+ -[SISchemaErrorInfo setDomain:]
+ -[SISchemaErrorInfo setHasCode:]
+ -[SISchemaErrorInfo setHasDomain:]
+ -[SISchemaErrorInfo writeTo:]
+ -[SISchemaErrorInfo(SensitiveConditions) suppressMessageUnderConditions]
+ -[SISchemaFreeFormText .cxx_destruct]
+ -[SISchemaFreeFormText deleteExplainabilityIdentifier]
+ -[SISchemaFreeFormText deleteText]
+ -[SISchemaFreeFormText dictionaryRepresentation]
+ -[SISchemaFreeFormText explainabilityIdentifier]
+ -[SISchemaFreeFormText hasExplainabilityIdentifier]
+ -[SISchemaFreeFormText hasText]
+ -[SISchemaFreeFormText hash]
+ -[SISchemaFreeFormText initWithDictionary:]
+ -[SISchemaFreeFormText initWithJSON:]
+ -[SISchemaFreeFormText isEqual:]
+ -[SISchemaFreeFormText jsonData]
+ -[SISchemaFreeFormText readFrom:]
+ -[SISchemaFreeFormText setExplainabilityIdentifier:]
+ -[SISchemaFreeFormText setHasExplainabilityIdentifier:]
+ -[SISchemaFreeFormText setHasText:]
+ -[SISchemaFreeFormText setText:]
+ -[SISchemaFreeFormText text]
+ -[SISchemaFreeFormText writeTo:]
+ -[SISchemaFreeFormText(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[SISchemaFreeFormText(SensitiveConditions) suppressMessageUnderConditions]
+ -[SISchemaUEISiriWasUnavailable addSiriUnavailabilityReasons:]
+ -[SISchemaUEISiriWasUnavailable clearSiriUnavailabilityReasons]
+ -[SISchemaUEISiriWasUnavailable deleteOrchestrationMode]
+ -[SISchemaUEISiriWasUnavailable deleteSiriUnavailabilityReasons]
+ -[SISchemaUEISiriWasUnavailable hasOrchestrationMode]
+ -[SISchemaUEISiriWasUnavailable orchestrationMode]
+ -[SISchemaUEISiriWasUnavailable setHasOrchestrationMode:]
+ -[SISchemaUEISiriWasUnavailable setOrchestrationMode:]
+ -[SISchemaUEISiriWasUnavailable setSiriUnavailabilityReasons:]
+ -[SISchemaUEISiriWasUnavailable siriUnavailabilityReasonsAtIndex:]
+ -[SISchemaUEISiriWasUnavailable siriUnavailabilityReasonsCount]
+ -[SISchemaUEISiriWasUnavailable siriUnavailabilityReasons]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata .cxx_destruct]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata deleteIfRequestId]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata deleteSkimmerId]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata dictionaryRepresentation]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata hasIfRequestId]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata hasSkimmerId]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata hash]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata ifRequestId]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata initWithDictionary:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata initWithJSON:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata isEqual:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata jsonData]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata readFrom:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata setHasIfRequestId:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata setHasSkimmerId:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata setIfRequestId:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata setSkimmerId:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata skimmerId]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata writeTo:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[SKIMMERSchemaSKIMMERClientEventMetadata(SensitiveConditions) suppressMessageUnderConditions]
+ -[STSchemaSTGlobalSearchResult .cxx_destruct]
+ -[STSchemaSTGlobalSearchResult deletePegasusDomain]
+ -[STSchemaSTGlobalSearchResult hasPegasusDomain]
+ -[STSchemaSTGlobalSearchResult pegasusDomain]
+ -[STSchemaSTGlobalSearchResult setHasPegasusDomain:]
+ -[STSchemaSTGlobalSearchResult setPegasusDomain:]
+ -[STSchemaTopicalityAttributes(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[TMSSchemaTMSClientEventMetadata .cxx_destruct]
+ -[TMSSchemaTMSClientEventMetadata deleteTrpId]
+ -[TMSSchemaTMSClientEventMetadata dictionaryRepresentation]
+ -[TMSSchemaTMSClientEventMetadata hasTrpId]
+ -[TMSSchemaTMSClientEventMetadata hash]
+ -[TMSSchemaTMSClientEventMetadata initWithDictionary:]
+ -[TMSSchemaTMSClientEventMetadata initWithJSON:]
+ -[TMSSchemaTMSClientEventMetadata isEqual:]
+ -[TMSSchemaTMSClientEventMetadata jsonData]
+ -[TMSSchemaTMSClientEventMetadata readFrom:]
+ -[TMSSchemaTMSClientEventMetadata setHasTrpId:]
+ -[TMSSchemaTMSClientEventMetadata setTrpId:]
+ -[TMSSchemaTMSClientEventMetadata trpId]
+ -[TMSSchemaTMSClientEventMetadata writeTo:]
+ -[TMSSchemaTMSClientEventMetadata(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[TMSSchemaTMSClientEventMetadata(SensitiveConditions) suppressMessageUnderConditions]
+ -[TTSSchemaTTSRequestReceivedTier1 deleteTextToSpeak]
+ -[TTSSchemaTTSRequestReceivedTier1 hasTextToSpeak]
+ -[TTSSchemaTTSRequestReceivedTier1 setHasTextToSpeak:]
+ -[TTSSchemaTTSRequestReceivedTier1 setTextToSpeak:]
+ -[TTSSchemaTTSRequestReceivedTier1 textToSpeak]
+ -[TTSSchemaTTSSpeechEnded addErrors:]
+ -[TTSSchemaTTSSpeechEnded clearErrors]
+ -[TTSSchemaTTSSpeechEnded deleteErrors]
+ -[TTSSchemaTTSSpeechEnded errorsAtIndex:]
+ -[TTSSchemaTTSSpeechEnded errorsCount]
+ -[TTSSchemaTTSSpeechEnded errors]
+ -[TTSSchemaTTSSpeechEnded setErrors:]
+ -[TTSSchemaTTSSpeechEnded(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[TTSSchemaTTSSpeechFailed addErrors:]
+ -[TTSSchemaTTSSpeechFailed clearErrors]
+ -[TTSSchemaTTSSpeechFailed deleteErrors]
+ -[TTSSchemaTTSSpeechFailed errorsAtIndex:]
+ -[TTSSchemaTTSSpeechFailed errorsCount]
+ -[TTSSchemaTTSSpeechFailed errors]
+ -[TTSSchemaTTSSpeechFailed setErrors:]
+ -[TTSSchemaTTSSpeechFailed(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[TTSSchemaTTSSpeechStarted deleteTextToSpeak]
+ -[TTSSchemaTTSSpeechStarted hasTextToSpeak]
+ -[TTSSchemaTTSSpeechStarted setHasTextToSpeak:]
+ -[TTSSchemaTTSSpeechStarted setTextToSpeak:]
+ -[TTSSchemaTTSSpeechStarted textToSpeak]
+ -[TTSSchemaTTSSynthesisStarted deleteTextToSpeak]
+ -[TTSSchemaTTSSynthesisStarted hasTextToSpeak]
+ -[TTSSchemaTTSSynthesisStarted setHasTextToSpeak:]
+ -[TTSSchemaTTSSynthesisStarted setTextToSpeak:]
+ -[TTSSchemaTTSSynthesisStarted textToSpeak]
+ OBJC_IVAR_$_ASRSpeechProfileSchemaASRSpeechProfileUpdateEnded._entityMetrics
+ OBJC_IVAR_$_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric._entityCategory
+ OBJC_IVAR_$_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric._has
+ OBJC_IVAR_$_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric._numEntities
+ OBJC_IVAR_$_DUSchemaDUEvent._hasSpeechDatasetsRecord
+ OBJC_IVAR_$_DUSchemaDUEvent._speechDatasetsRecord
+ OBJC_IVAR_$_DUSchemaDUSpeechDatasetsRecord._datasetsCapturedTimestampMs
+ OBJC_IVAR_$_DUSchemaDUSpeechDatasetsRecord._has
+ OBJC_IVAR_$_DUSchemaDUSpeechDatasetsRecord._hasInteractionId
+ OBJC_IVAR_$_DUSchemaDUSpeechDatasetsRecord._interactionId
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentCallEnded._executorAppIntentMetrics
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentCallEnded._hasExecutorAppIntentMetrics
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentCallEnded._result
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentCallFailed._errorKind
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentCallFailed._errors
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentMetrics._connectionDurationInNanoSeconds
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentMetrics._executorAppIntentSegments
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentMetrics._executorAppIntentTargetType
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentMetrics._has
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentMetrics._isAppBroughtToForeground
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentMetrics._isProcessLaunchRequired
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentMetrics._startedLiveActivity
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentSegment._executorAppIntentAttribution
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentSegment._executorAppIntentTask
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentSegment._has
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentSegment._hasRequestUUID
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentSegment._hasSessionUUID
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentSegment._machTimeEnd
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentSegment._machTimeStart
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentSegment._requestUUID
+ OBJC_IVAR_$_ExecutorSiriSchemaExecutorAppIntentSegment._sessionUUID
+ OBJC_IVAR_$_GATSchemaGATRequestEnded._has
+ OBJC_IVAR_$_IFPlatformRequestSchemaIFPlatformRequestClientEvent._hasIfPlatformRequestStructuredError
+ OBJC_IVAR_$_IFPlatformRequestSchemaIFPlatformRequestClientEvent._ifPlatformRequestStructuredError
+ OBJC_IVAR_$_IFPlatformRequestSchemaIFPlatformRequestStructuredError._errors
+ OBJC_IVAR_$_INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals._hasModelVersion
+ OBJC_IVAR_$_INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals._isModelConfirmation
+ OBJC_IVAR_$_INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals._isModelDisambiguation
+ OBJC_IVAR_$_INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals._modelSelectedOptions
+ OBJC_IVAR_$_INFERENCESchemaINFERENCECommsAppSelectionTrainingAppIndependentSignals._modelVersion
+ OBJC_IVAR_$_INFERENCESchemaINFERENCEMusicTrainingIndependentSignals._hasModelVersionStr
+ OBJC_IVAR_$_INFERENCESchemaINFERENCEMusicTrainingIndependentSignals._isModelConfirmation
+ OBJC_IVAR_$_INFERENCESchemaINFERENCEMusicTrainingIndependentSignals._isModelDisambiguation
+ OBJC_IVAR_$_INFERENCESchemaINFERENCEMusicTrainingIndependentSignals._modelSelectedOptions
+ OBJC_IVAR_$_INFERENCESchemaINFERENCEMusicTrainingIndependentSignals._modelVersionStr
+ OBJC_IVAR_$_INFERENCESchemaINFERENCEMusicTrainingIndependentSignals._userPersona
+ OBJC_IVAR_$_LRSchemaLRDataClassificationManifest._classifiedString
+ OBJC_IVAR_$_LRSchemaLRDataClassificationManifest._explainabilityIdentifiers
+ OBJC_IVAR_$_LRSchemaLRDataClassificationManifest._has
+ OBJC_IVAR_$_LRSchemaLRDataClassificationManifest._hasClassifiedString
+ OBJC_IVAR_$_LRSchemaLRDataClassificationManifest._hasMetadata
+ OBJC_IVAR_$_LRSchemaLRDataClassificationManifest._isRedacted
+ OBJC_IVAR_$_LRSchemaLRDataClassificationManifest._metadata
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._general
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._has
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._hasGeneral
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._hasOnDevice
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._hasSensor
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._hasTool
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._kind
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._onDevice
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._partOfARequest
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._sensor
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._tool
+ OBJC_IVAR_$_LRSchemaLRDataClassificationMetadata._whichProvenance_Type
+ OBJC_IVAR_$_LRSchemaLRRedactionSummaryReported._dataClassificationManifests
+ OBJC_IVAR_$_MTSchemaMTFrameworkRequestSent._hasModelVersion
+ OBJC_IVAR_$_MTSchemaMTFrameworkRequestSent._modelVersion
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpDigestsReported._digests
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpDigestsReported._fixedDimensions
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpDigestsReported._hasFixedDimensions
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._assetBringUpErrorCode
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._assetBringUpErrorDescription
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._assetBringUpErrorDomain
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._assetBringUpState
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._assetBringUpType
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._assetSetIdentifier
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._assetSetName
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._countOfAssetsInAssetSet
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._countOfPSUSAssetsPromotedInCurrentOS
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._has
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._hasAssetBringUpErrorDescription
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._hasAssetBringUpErrorDomain
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._hasAssetSetIdentifier
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._hasAssetSetName
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._hasPreviousBuildVersion
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._previousBuildVersion
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._timeInSecondsSinceSoftwareUpdate
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._totalSizeOfAssetsInAssetSet
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetBringUpStatus._uafAssetSource
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions._isAmbiguousRequest
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions._isGenAIAware
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantThirdPartyGenAIDimensions._isSuitableForGenAI
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesCounts._has
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesCounts._hasTurnCounts
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesCounts._neuralFallbackCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesCounts._turnCounts
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesCounts._vocalizerFallbackCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDigest._counts
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDigest._dimensions
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDigest._hasCounts
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDigest._hasDimensions
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDigest._hasTuples
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDigest._tuples
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDigestsReported._digests
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDigestsReported._fixedDimensions
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDigestsReported._hasFixedDimensions
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._assistantDimensions
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._clientId
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._errorCodes
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._has
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._hasAssistantDimensions
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._hasVoiceName
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._synthesisSource
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._ttsStatus
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._voiceName
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesDimensions._voiceType
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesTuples._autoMOSs
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesTuples._customerPerceivedLatencyInSecs
+ OBJC_IVAR_$_ODDSiriSchemaODDAssistantVoicesTuples._speakingDurationInSecs
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._acousticMitigatorAcceptPostAcousticMitigationCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._contextualMitigatorAcceptPostContextualMitigationCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._estimatedSiriMissCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._falseWakeWithAcousticMitigationCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._falseWakeWithContextualMitigationCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._falseWakeWithLwSpkidMitigationCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._hasMultiKeyboards
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._lwSpkidMitigatorAcceptPostLwSpkidMitigationCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._nearMissCheckerScoreLists
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._nearMissPitchLists
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._nearMissSNRLists
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._nearMissWithRetryLists
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._nearMissWithTriggerPhraseLists
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._phsRejectCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._secondPassAcceptCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._secondPassRejectCount
+ OBJC_IVAR_$_ODDSiriSchemaODDAttentionInvocationCounts._siriActivationCount
+ OBJC_IVAR_$_ODDSiriSchemaODDExecutionMetadataReported._scheduleType
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._totalNumberOfBytesDownloaded
+ OBJC_IVAR_$_ODDSiriSchemaODDRequestsWithoutAssetsDimensions._orchMode
+ OBJC_IVAR_$_ODDSiriSchemaODDSiriClientEvent._assetBringUpDigestsReported
+ OBJC_IVAR_$_ODDSiriSchemaODDSiriClientEvent._assistantVoicesDigestsReported
+ OBJC_IVAR_$_ODDSiriSchemaODDSiriClientEvent._hasAssetBringUpDigestsReported
+ OBJC_IVAR_$_ODDSiriSchemaODDSiriClientEvent._hasAssistantVoicesDigestsReported
+ OBJC_IVAR_$_ODDSiriSchemaODDVoiceProperties._hasVoiceName
+ OBJC_IVAR_$_ODDSiriSchemaODDVoiceProperties._voiceName
+ OBJC_IVAR_$_ORCHSchemaORCHRequestFailed._error
+ OBJC_IVAR_$_ORCHSchemaORCHRequestFailed._hasError
+ OBJC_IVAR_$_PNRODSchemaPNRODClientEvent._hasPnrodSiriMetricsAndDims
+ OBJC_IVAR_$_PNRODSchemaPNRODClientEvent._pnrodSiriMetricsAndDims
+ OBJC_IVAR_$_PNRODSchemaPNRODDimension._dimensionNameIndex
+ OBJC_IVAR_$_PNRODSchemaPNRODDimension._dimensionValueBoolean
+ OBJC_IVAR_$_PNRODSchemaPNRODDimension._dimensionValueFloat
+ OBJC_IVAR_$_PNRODSchemaPNRODDimension._dimensionValueInteger
+ OBJC_IVAR_$_PNRODSchemaPNRODDimension._has
+ OBJC_IVAR_$_PNRODSchemaPNRODDimension._hasModelIdentifier
+ OBJC_IVAR_$_PNRODSchemaPNRODDimension._hasToolId
+ OBJC_IVAR_$_PNRODSchemaPNRODDimension._modelIdentifier
+ OBJC_IVAR_$_PNRODSchemaPNRODDimension._toolId
+ OBJC_IVAR_$_PNRODSchemaPNRODFailureInfo._errors
+ OBJC_IVAR_$_PNRODSchemaPNRODMetricDuration._metricsNameIndex
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._componentIndex
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._componentInvocationId
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._dimensionValue
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._failureInfo
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._has
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._hasComponentInvocationId
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._hasDimensionValue
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._hasFailureInfo
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._hasMetricDuration
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._hasTurnId
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._metricDuration
+ OBJC_IVAR_$_PNRODSchemaPnRODSiriMetricsAndDims._turnId
+ OBJC_IVAR_$_RESOLVESchemaRESOLVEClientEventMetadata._hasResolveId
+ OBJC_IVAR_$_RESOLVESchemaRESOLVEClientEventMetadata._resolveId
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._assetBringUpErrorCode
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._assetBringUpErrorDescription
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._assetBringUpErrorDomain
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._assetBringUpState
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._assetBringUpType
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._assetSetIdentifier
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._assetType
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._countOfAssetsInAssetSet
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._countOfFactoryAssetsInAssetSet
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._countOfOTAAssetsInAssetSet
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._countOfPSUSAssetsInAssetSet
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._countOfPSUSAssetsPromotedInCurrentOS
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._currentBuildVersion
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._has
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._hasAssetBringUpErrorDescription
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._hasAssetBringUpErrorDomain
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._hasAssetSetIdentifier
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._hasAssetType
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._hasCurrentBuildVersion
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._hasPreviousBuildVersion
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._previousBuildVersion
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._timeInSecondsSinceSoftwareUpdate
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._totalSizeOfAssetsInAssetSet
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._totalSizeOfFactoryAssetsInAssetSet
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._totalSizeOfOTAAssetsInAssetSet
+ OBJC_IVAR_$_SADSchemaSADAssetBringUpState._totalSizeOfPSUSAssetsInAssetSet
+ OBJC_IVAR_$_SADSchemaSADClientEvent._assetBringUpState
+ OBJC_IVAR_$_SADSchemaSADClientEvent._hasAssetBringUpState
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._totalNumberOfBytesDownloaded
+ OBJC_IVAR_$_SIRISETUPSchemaSIRISETUPClientEvent._coreFollowUpPosted
+ OBJC_IVAR_$_SIRISETUPSchemaSIRISETUPClientEvent._hasCoreFollowUpPosted
+ OBJC_IVAR_$_SIRISETUPSchemaSIRISETUPClientEvent._hasOnboardingStarted
+ OBJC_IVAR_$_SIRISETUPSchemaSIRISETUPClientEvent._onboardingStarted
+ OBJC_IVAR_$_SIRISETUPSchemaSIRISETUPCoreFollowUpPosted._actionURL
+ OBJC_IVAR_$_SIRISETUPSchemaSIRISETUPCoreFollowUpPosted._hasActionURL
+ OBJC_IVAR_$_SIRISETUPSchemaSIRISETUPOnboardingStarted._has
+ OBJC_IVAR_$_SIRISETUPSchemaSIRISETUPOnboardingStarted._mode
+ OBJC_IVAR_$_SISchemaErrorInfo._code
+ OBJC_IVAR_$_SISchemaErrorInfo._domain
+ OBJC_IVAR_$_SISchemaErrorInfo._has
+ OBJC_IVAR_$_SISchemaErrorInfo._hasDomain
+ OBJC_IVAR_$_SISchemaFreeFormText._explainabilityIdentifier
+ OBJC_IVAR_$_SISchemaFreeFormText._hasExplainabilityIdentifier
+ OBJC_IVAR_$_SISchemaFreeFormText._hasText
+ OBJC_IVAR_$_SISchemaFreeFormText._text
+ OBJC_IVAR_$_SISchemaUEISiriWasUnavailable._orchestrationMode
+ OBJC_IVAR_$_SISchemaUEISiriWasUnavailable._siriUnavailabilityReasons
+ OBJC_IVAR_$_SKIMMERSchemaSKIMMERClientEventMetadata._hasIfRequestId
+ OBJC_IVAR_$_SKIMMERSchemaSKIMMERClientEventMetadata._hasSkimmerId
+ OBJC_IVAR_$_SKIMMERSchemaSKIMMERClientEventMetadata._ifRequestId
+ OBJC_IVAR_$_SKIMMERSchemaSKIMMERClientEventMetadata._skimmerId
+ OBJC_IVAR_$_STSchemaSTGlobalSearchRequestEnded._has
+ OBJC_IVAR_$_STSchemaSTGlobalSearchResult._hasPegasusDomain
+ OBJC_IVAR_$_STSchemaSTGlobalSearchResult._pegasusDomain
+ OBJC_IVAR_$_STSchemaSTSpotlightRequestEnded._has
+ OBJC_IVAR_$_TMSSchemaTMSClientEventMetadata._hasTrpId
+ OBJC_IVAR_$_TMSSchemaTMSClientEventMetadata._trpId
+ OBJC_IVAR_$_TTSSchemaTTSRequestReceivedTier1._hasTextToSpeak
+ OBJC_IVAR_$_TTSSchemaTTSRequestReceivedTier1._textToSpeak
+ OBJC_IVAR_$_TTSSchemaTTSSpeechEnded._errors
+ OBJC_IVAR_$_TTSSchemaTTSSpeechFailed._errors
+ OBJC_IVAR_$_TTSSchemaTTSSpeechStarted._hasTextToSpeak
+ OBJC_IVAR_$_TTSSchemaTTSSpeechStarted._textToSpeak
+ OBJC_IVAR_$_TTSSchemaTTSSynthesisStarted._hasTextToSpeak
+ OBJC_IVAR_$_TTSSchemaTTSSynthesisStarted._textToSpeak
+ _ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetricReadFrom
+ _DUSchemaDUSpeechDatasetsRecordReadFrom
+ _ExecutorSiriSchemaExecutorAppIntentMetricsReadFrom
+ _ExecutorSiriSchemaExecutorAppIntentSegmentReadFrom
+ _IFPlatformRequestSchemaIFPlatformRequestStructuredErrorReadFrom
+ _LRSchemaLRDataClassificationManifestReadFrom
+ _LRSchemaLRDataClassificationMetadataReadFrom
+ _OBJC_CLASS_$_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric
+ _OBJC_CLASS_$_DUSchemaDUSpeechDatasetsRecord
+ _OBJC_CLASS_$_ExecutorSiriSchemaExecutorAppIntentMetrics
+ _OBJC_CLASS_$_ExecutorSiriSchemaExecutorAppIntentSegment
+ _OBJC_CLASS_$_IFPlatformRequestSchemaIFPlatformRequestStructuredError
+ _OBJC_CLASS_$_LRSchemaLRDataClassificationManifest
+ _OBJC_CLASS_$_LRSchemaLRDataClassificationMetadata
+ _OBJC_CLASS_$_ODDSiriSchemaODDAssetBringUpDigestsReported
+ _OBJC_CLASS_$_ODDSiriSchemaODDAssetBringUpStatus
+ _OBJC_CLASS_$_ODDSiriSchemaODDAssistantVoicesCounts
+ _OBJC_CLASS_$_ODDSiriSchemaODDAssistantVoicesDigest
+ _OBJC_CLASS_$_ODDSiriSchemaODDAssistantVoicesDigestsReported
+ _OBJC_CLASS_$_ODDSiriSchemaODDAssistantVoicesDimensions
+ _OBJC_CLASS_$_ODDSiriSchemaODDAssistantVoicesTuples
+ _OBJC_CLASS_$_PNRODSchemaPNRODDimension
+ _OBJC_CLASS_$_PNRODSchemaPnRODSiriMetricsAndDims
+ _OBJC_CLASS_$_RESOLVESchemaRESOLVEClientEventMetadata
+ _OBJC_CLASS_$_SADSchemaSADAssetBringUpState
+ _OBJC_CLASS_$_SIRISETUPSchemaSIRISETUPCoreFollowUpPosted
+ _OBJC_CLASS_$_SIRISETUPSchemaSIRISETUPOnboardingStarted
+ _OBJC_CLASS_$_SISchemaErrorInfo
+ _OBJC_CLASS_$_SISchemaFreeFormText
+ _OBJC_CLASS_$_SKIMMERSchemaSKIMMERClientEventMetadata
+ _OBJC_CLASS_$_TMSSchemaTMSClientEventMetadata
+ _OBJC_METACLASS_$_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric
+ _OBJC_METACLASS_$_DUSchemaDUSpeechDatasetsRecord
+ _OBJC_METACLASS_$_ExecutorSiriSchemaExecutorAppIntentMetrics
+ _OBJC_METACLASS_$_ExecutorSiriSchemaExecutorAppIntentSegment
+ _OBJC_METACLASS_$_IFPlatformRequestSchemaIFPlatformRequestStructuredError
+ _OBJC_METACLASS_$_LRSchemaLRDataClassificationManifest
+ _OBJC_METACLASS_$_LRSchemaLRDataClassificationMetadata
+ _OBJC_METACLASS_$_ODDSiriSchemaODDAssetBringUpDigestsReported
+ _OBJC_METACLASS_$_ODDSiriSchemaODDAssetBringUpStatus
+ _OBJC_METACLASS_$_ODDSiriSchemaODDAssistantVoicesCounts
+ _OBJC_METACLASS_$_ODDSiriSchemaODDAssistantVoicesDigest
+ _OBJC_METACLASS_$_ODDSiriSchemaODDAssistantVoicesDigestsReported
+ _OBJC_METACLASS_$_ODDSiriSchemaODDAssistantVoicesDimensions
+ _OBJC_METACLASS_$_ODDSiriSchemaODDAssistantVoicesTuples
+ _OBJC_METACLASS_$_PNRODSchemaPNRODDimension
+ _OBJC_METACLASS_$_PNRODSchemaPnRODSiriMetricsAndDims
+ _OBJC_METACLASS_$_RESOLVESchemaRESOLVEClientEventMetadata
+ _OBJC_METACLASS_$_SADSchemaSADAssetBringUpState
+ _OBJC_METACLASS_$_SIRISETUPSchemaSIRISETUPCoreFollowUpPosted
+ _OBJC_METACLASS_$_SIRISETUPSchemaSIRISETUPOnboardingStarted
+ _OBJC_METACLASS_$_SISchemaErrorInfo
+ _OBJC_METACLASS_$_SISchemaFreeFormText
+ _OBJC_METACLASS_$_SKIMMERSchemaSKIMMERClientEventMetadata
+ _OBJC_METACLASS_$_TMSSchemaTMSClientEventMetadata
+ _ODDSiriSchemaODDAssetBringUpDigestsReportedReadFrom
+ _ODDSiriSchemaODDAssetBringUpStatusReadFrom
+ _ODDSiriSchemaODDAssistantVoicesCountsReadFrom
+ _ODDSiriSchemaODDAssistantVoicesDigestReadFrom
+ _ODDSiriSchemaODDAssistantVoicesDigestsReportedReadFrom
+ _ODDSiriSchemaODDAssistantVoicesDimensionsReadFrom
+ _ODDSiriSchemaODDAssistantVoicesTuplesReadFrom
+ _PNRODSchemaPNRODDimensionReadFrom
+ _PNRODSchemaPnRODSiriMetricsAndDimsReadFrom
+ _RESOLVESchemaRESOLVEClientEventMetadataReadFrom
+ _SADSchemaSADAssetBringUpStateReadFrom
+ _SIRISETUPSchemaSIRISETUPCoreFollowUpPostedReadFrom
+ _SIRISETUPSchemaSIRISETUPOnboardingStartedReadFrom
+ _SISchemaErrorInfoReadFrom
+ _SISchemaFreeFormTextReadFrom
+ _SKIMMERSchemaSKIMMERClientEventMetadataReadFrom
+ _TMSSchemaTMSClientEventMetadataReadFrom
+ __OBJC_$_CLASS_METHODS_SISchemaTopLevelUnionType(IsolationLevel|AnyEvent|Component)
+ __OBJC_$_INSTANCE_METHODS_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_DUSchemaDUSpeechDatasetsRecord(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_ExecutorSiriSchemaExecutorAppIntentMetrics(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_ExecutorSiriSchemaExecutorAppIntentSegment(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_IFPlatformRequestSchemaIFPlatformRequestStructuredError(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_LRSchemaLRDataClassificationManifest(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_LRSchemaLRDataClassificationMetadata(SiriInstrumentation|SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_ODDSiriSchemaODDAssetBringUpDigestsReported(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_ODDSiriSchemaODDAssetBringUpStatus(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_ODDSiriSchemaODDAssistantVoicesCounts(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_ODDSiriSchemaODDAssistantVoicesDigest(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_ODDSiriSchemaODDAssistantVoicesDigestsReported(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_ODDSiriSchemaODDAssistantVoicesDimensions(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_ODDSiriSchemaODDAssistantVoicesTuples(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_PNRODSchemaPNRODDimension(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_PNRODSchemaPnRODSiriMetricsAndDims(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_RESOLVESchemaRESOLVEClientEventMetadata(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SADSchemaSADAssetBringUpState(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SIRISETUPSchemaSIRISETUPCoreFollowUpPosted(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SIRISETUPSchemaSIRISETUPOnboardingStarted(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SISchemaAnyEvent(Mapping|SensitiveConditions|Factory|Introspection|Tailing)
+ __OBJC_$_INSTANCE_METHODS_SISchemaClientEventMetadata(SensitiveConditions|Tailing)
+ __OBJC_$_INSTANCE_METHODS_SISchemaConversationTrace(SensitiveConditions|Tailing)
+ __OBJC_$_INSTANCE_METHODS_SISchemaErrorInfo(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SISchemaFreeFormText(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SISchemaInstrumentationMessage(SensitiveConditions|Introspection|Tailing)
+ __OBJC_$_INSTANCE_METHODS_SISchemaOrderedAnyEvent(InstrumentationAdditions|SensitiveConditions|Introspection)
+ __OBJC_$_INSTANCE_METHODS_SISchemaTopLevelUnionType(IsolationLevel|AnyEvent|Component)
+ __OBJC_$_INSTANCE_METHODS_SISchemaUUID(SensitiveConditions|Extensions|Tailing)
+ __OBJC_$_INSTANCE_METHODS_SKIMMERSchemaSKIMMERClientEventMetadata(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_TMSSchemaTMSClientEventMetadata(SensitiveConditions)
+ __OBJC_$_INSTANCE_VARIABLES_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric
+ __OBJC_$_INSTANCE_VARIABLES_DUSchemaDUSpeechDatasetsRecord
+ __OBJC_$_INSTANCE_VARIABLES_ExecutorSiriSchemaExecutorAppIntentMetrics
+ __OBJC_$_INSTANCE_VARIABLES_ExecutorSiriSchemaExecutorAppIntentSegment
+ __OBJC_$_INSTANCE_VARIABLES_IFPlatformRequestSchemaIFPlatformRequestStructuredError
+ __OBJC_$_INSTANCE_VARIABLES_LRSchemaLRDataClassificationManifest
+ __OBJC_$_INSTANCE_VARIABLES_LRSchemaLRDataClassificationMetadata
+ __OBJC_$_INSTANCE_VARIABLES_ODDSiriSchemaODDAssetBringUpDigestsReported
+ __OBJC_$_INSTANCE_VARIABLES_ODDSiriSchemaODDAssetBringUpStatus
+ __OBJC_$_INSTANCE_VARIABLES_ODDSiriSchemaODDAssistantVoicesCounts
+ __OBJC_$_INSTANCE_VARIABLES_ODDSiriSchemaODDAssistantVoicesDigest
+ __OBJC_$_INSTANCE_VARIABLES_ODDSiriSchemaODDAssistantVoicesDigestsReported
+ __OBJC_$_INSTANCE_VARIABLES_ODDSiriSchemaODDAssistantVoicesDimensions
+ __OBJC_$_INSTANCE_VARIABLES_ODDSiriSchemaODDAssistantVoicesTuples
+ __OBJC_$_INSTANCE_VARIABLES_PNRODSchemaPNRODDimension
+ __OBJC_$_INSTANCE_VARIABLES_PNRODSchemaPnRODSiriMetricsAndDims
+ __OBJC_$_INSTANCE_VARIABLES_RESOLVESchemaRESOLVEClientEventMetadata
+ __OBJC_$_INSTANCE_VARIABLES_SADSchemaSADAssetBringUpState
+ __OBJC_$_INSTANCE_VARIABLES_SIRISETUPSchemaSIRISETUPCoreFollowUpPosted
+ __OBJC_$_INSTANCE_VARIABLES_SIRISETUPSchemaSIRISETUPOnboardingStarted
+ __OBJC_$_INSTANCE_VARIABLES_SISchemaErrorInfo
+ __OBJC_$_INSTANCE_VARIABLES_SISchemaFreeFormText
+ __OBJC_$_INSTANCE_VARIABLES_SKIMMERSchemaSKIMMERClientEventMetadata
+ __OBJC_$_INSTANCE_VARIABLES_TMSSchemaTMSClientEventMetadata
+ __OBJC_$_PROP_LIST_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric
+ __OBJC_$_PROP_LIST_DUSchemaDUSpeechDatasetsRecord
+ __OBJC_$_PROP_LIST_ExecutorSiriSchemaExecutorAppIntentMetrics
+ __OBJC_$_PROP_LIST_ExecutorSiriSchemaExecutorAppIntentSegment
+ __OBJC_$_PROP_LIST_IFPlatformRequestSchemaIFPlatformRequestStructuredError
+ __OBJC_$_PROP_LIST_LRSchemaLRDataClassificationManifest
+ __OBJC_$_PROP_LIST_ODDSiriSchemaODDAssetBringUpDigestsReported
+ __OBJC_$_PROP_LIST_ODDSiriSchemaODDAssetBringUpStatus
+ __OBJC_$_PROP_LIST_ODDSiriSchemaODDAssistantVoicesCounts
+ __OBJC_$_PROP_LIST_ODDSiriSchemaODDAssistantVoicesDigest
+ __OBJC_$_PROP_LIST_ODDSiriSchemaODDAssistantVoicesDigestsReported
+ __OBJC_$_PROP_LIST_ODDSiriSchemaODDAssistantVoicesDimensions
+ __OBJC_$_PROP_LIST_ODDSiriSchemaODDAssistantVoicesTuples
+ __OBJC_$_PROP_LIST_PNRODSchemaPNRODDimension
+ __OBJC_$_PROP_LIST_PNRODSchemaPnRODSiriMetricsAndDims
+ __OBJC_$_PROP_LIST_RESOLVESchemaRESOLVEClientEventMetadata
+ __OBJC_$_PROP_LIST_SADSchemaSADAssetBringUpState
+ __OBJC_$_PROP_LIST_SIRISETUPSchemaSIRISETUPCoreFollowUpPosted
+ __OBJC_$_PROP_LIST_SIRISETUPSchemaSIRISETUPOnboardingStarted
+ __OBJC_$_PROP_LIST_SISchemaErrorInfo
+ __OBJC_$_PROP_LIST_SISchemaFreeFormText
+ __OBJC_$_PROP_LIST_SKIMMERSchemaSKIMMERClientEventMetadata
+ __OBJC_$_PROP_LIST_TMSSchemaTMSClientEventMetadata
+ __OBJC_CLASS_RO_$_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric
+ __OBJC_CLASS_RO_$_DUSchemaDUSpeechDatasetsRecord
+ __OBJC_CLASS_RO_$_ExecutorSiriSchemaExecutorAppIntentMetrics
+ __OBJC_CLASS_RO_$_ExecutorSiriSchemaExecutorAppIntentSegment
+ __OBJC_CLASS_RO_$_IFPlatformRequestSchemaIFPlatformRequestStructuredError
+ __OBJC_CLASS_RO_$_LRSchemaLRDataClassificationManifest
+ __OBJC_CLASS_RO_$_LRSchemaLRDataClassificationMetadata
+ __OBJC_CLASS_RO_$_ODDSiriSchemaODDAssetBringUpDigestsReported
+ __OBJC_CLASS_RO_$_ODDSiriSchemaODDAssetBringUpStatus
+ __OBJC_CLASS_RO_$_ODDSiriSchemaODDAssistantVoicesCounts
+ __OBJC_CLASS_RO_$_ODDSiriSchemaODDAssistantVoicesDigest
+ __OBJC_CLASS_RO_$_ODDSiriSchemaODDAssistantVoicesDigestsReported
+ __OBJC_CLASS_RO_$_ODDSiriSchemaODDAssistantVoicesDimensions
+ __OBJC_CLASS_RO_$_ODDSiriSchemaODDAssistantVoicesTuples
+ __OBJC_CLASS_RO_$_PNRODSchemaPNRODDimension
+ __OBJC_CLASS_RO_$_PNRODSchemaPnRODSiriMetricsAndDims
+ __OBJC_CLASS_RO_$_RESOLVESchemaRESOLVEClientEventMetadata
+ __OBJC_CLASS_RO_$_SADSchemaSADAssetBringUpState
+ __OBJC_CLASS_RO_$_SIRISETUPSchemaSIRISETUPCoreFollowUpPosted
+ __OBJC_CLASS_RO_$_SIRISETUPSchemaSIRISETUPOnboardingStarted
+ __OBJC_CLASS_RO_$_SISchemaErrorInfo
+ __OBJC_CLASS_RO_$_SISchemaFreeFormText
+ __OBJC_CLASS_RO_$_SKIMMERSchemaSKIMMERClientEventMetadata
+ __OBJC_CLASS_RO_$_TMSSchemaTMSClientEventMetadata
+ __OBJC_METACLASS_RO_$_ASRSpeechProfileSchemaASRSpeechProfileUpdateEntityMetric
+ __OBJC_METACLASS_RO_$_DUSchemaDUSpeechDatasetsRecord
+ __OBJC_METACLASS_RO_$_ExecutorSiriSchemaExecutorAppIntentMetrics
+ __OBJC_METACLASS_RO_$_ExecutorSiriSchemaExecutorAppIntentSegment
+ __OBJC_METACLASS_RO_$_IFPlatformRequestSchemaIFPlatformRequestStructuredError
+ __OBJC_METACLASS_RO_$_LRSchemaLRDataClassificationManifest
+ __OBJC_METACLASS_RO_$_LRSchemaLRDataClassificationMetadata
+ __OBJC_METACLASS_RO_$_ODDSiriSchemaODDAssetBringUpDigestsReported
+ __OBJC_METACLASS_RO_$_ODDSiriSchemaODDAssetBringUpStatus
+ __OBJC_METACLASS_RO_$_ODDSiriSchemaODDAssistantVoicesCounts
+ __OBJC_METACLASS_RO_$_ODDSiriSchemaODDAssistantVoicesDigest
+ __OBJC_METACLASS_RO_$_ODDSiriSchemaODDAssistantVoicesDigestsReported
+ __OBJC_METACLASS_RO_$_ODDSiriSchemaODDAssistantVoicesDimensions
+ __OBJC_METACLASS_RO_$_ODDSiriSchemaODDAssistantVoicesTuples
+ __OBJC_METACLASS_RO_$_PNRODSchemaPNRODDimension
+ __OBJC_METACLASS_RO_$_PNRODSchemaPnRODSiriMetricsAndDims
+ __OBJC_METACLASS_RO_$_RESOLVESchemaRESOLVEClientEventMetadata
+ __OBJC_METACLASS_RO_$_SADSchemaSADAssetBringUpState
+ __OBJC_METACLASS_RO_$_SIRISETUPSchemaSIRISETUPCoreFollowUpPosted
+ __OBJC_METACLASS_RO_$_SIRISETUPSchemaSIRISETUPOnboardingStarted
+ __OBJC_METACLASS_RO_$_SISchemaErrorInfo
+ __OBJC_METACLASS_RO_$_SISchemaFreeFormText
+ __OBJC_METACLASS_RO_$_SKIMMERSchemaSKIMMERClientEventMetadata
+ __OBJC_METACLASS_RO_$_TMSSchemaTMSClientEventMetadata
+ __objc_autoreleasePoolPop
+ __objc_autoreleasePoolPush
+ _objc_msgSend$acousticMitigatorAcceptPostAcousticMitigationCount
+ _objc_msgSend$actionURL
+ _objc_msgSend$addAutoMOS:
+ _objc_msgSend$addCustomerPerceivedLatencyInSec:
+ _objc_msgSend$addDataClassificationManifests:
+ _objc_msgSend$addEntityMetrics:
+ _objc_msgSend$addErrors:
+ _objc_msgSend$addExecutorAppIntentSegments:
+ _objc_msgSend$addExplainabilityIdentifiers:
+ _objc_msgSend$addModelSelectedOptions:
+ _objc_msgSend$addNearMissCheckerScoreList:
+ _objc_msgSend$addNearMissPitchList:
+ _objc_msgSend$addNearMissSNRList:
+ _objc_msgSend$addNearMissWithRetryList:
+ _objc_msgSend$addNearMissWithTriggerPhraseList:
+ _objc_msgSend$addSiriUnavailabilityReasons:
+ _objc_msgSend$addSpeakingDurationInSec:
+ _objc_msgSend$assetBringUpDigestsReported
+ _objc_msgSend$assetBringUpErrorCode
+ _objc_msgSend$assetBringUpErrorDescription
+ _objc_msgSend$assetBringUpErrorDomain
+ _objc_msgSend$assetBringUpState
+ _objc_msgSend$assetBringUpType
+ _objc_msgSend$assetSetIdentifier
+ _objc_msgSend$assistantVoicesDigestsReported
+ _objc_msgSend$autoMOSs
+ _objc_msgSend$classifiedString
+ _objc_msgSend$clearAutoMOS
+ _objc_msgSend$clearCustomerPerceivedLatencyInSec
+ _objc_msgSend$clearDataClassificationManifests
+ _objc_msgSend$clearEntityMetrics
+ _objc_msgSend$clearErrors
+ _objc_msgSend$clearExecutorAppIntentSegments
+ _objc_msgSend$clearExplainabilityIdentifiers
+ _objc_msgSend$clearModelSelectedOptions
+ _objc_msgSend$clearNearMissCheckerScoreList
+ _objc_msgSend$clearNearMissPitchList
+ _objc_msgSend$clearNearMissSNRList
+ _objc_msgSend$clearNearMissWithRetryList
+ _objc_msgSend$clearNearMissWithTriggerPhraseList
+ _objc_msgSend$clearSiriUnavailabilityReasons
+ _objc_msgSend$clearSpeakingDurationInSec
+ _objc_msgSend$componentInvocationId
+ _objc_msgSend$connectionDurationInNanoSeconds
+ _objc_msgSend$contextualMitigatorAcceptPostContextualMitigationCount
+ _objc_msgSend$coreFollowUpPosted
+ _objc_msgSend$countOfAssetsInAssetSet
+ _objc_msgSend$countOfFactoryAssetsInAssetSet
+ _objc_msgSend$countOfOTAAssetsInAssetSet
+ _objc_msgSend$countOfPSUSAssetsInAssetSet
+ _objc_msgSend$countOfPSUSAssetsPromotedInCurrentOS
+ _objc_msgSend$currentBuildVersion
+ _objc_msgSend$customerPerceivedLatencyInSecs
+ _objc_msgSend$dataClassificationManifests
+ _objc_msgSend$datasetsCapturedTimestampMs
+ _objc_msgSend$decodeDataObject
+ _objc_msgSend$deleteActiveExperiments
+ _objc_msgSend$deleteAllocation
+ _objc_msgSend$deleteAllocations
+ _objc_msgSend$deleteAnyEventPayload
+ _objc_msgSend$deleteAssetBringUpDigestsReported
+ _objc_msgSend$deleteAssetBringUpState
+ _objc_msgSend$deleteAssistantVoicesDigestsReported
+ _objc_msgSend$deleteComponentInvocationId
+ _objc_msgSend$deleteCoreFollowUpPosted
+ _objc_msgSend$deleteCounterfactualAllocation
+ _objc_msgSend$deleteDimensionValue
+ _objc_msgSend$deleteExecutorAppIntentMetrics
+ _objc_msgSend$deleteExplainabilityIdentifier
+ _objc_msgSend$deleteIfPlatformRequestStructuredError
+ _objc_msgSend$deleteMetricDuration
+ _objc_msgSend$deleteOnboardingStarted
+ _objc_msgSend$deletePnrodSiriMetricsAndDims
+ _objc_msgSend$deleteRequestUUID
+ _objc_msgSend$deleteResolveId
+ _objc_msgSend$deleteRollouts
+ _objc_msgSend$deleteSessionUUID
+ _objc_msgSend$deleteSkimmerId
+ _objc_msgSend$deleteSpeechDatasetsRecord
+ _objc_msgSend$deleteTextToSpeak
+ _objc_msgSend$dimensionNameIndex
+ _objc_msgSend$dimensionValue
+ _objc_msgSend$dimensionValueBoolean
+ _objc_msgSend$dimensionValueFloat
+ _objc_msgSend$dimensionValueInteger
+ _objc_msgSend$entityMetrics
+ _objc_msgSend$errorKind
+ _objc_msgSend$errors
+ _objc_msgSend$estimatedSiriMissCount
+ _objc_msgSend$executorAppIntentAttribution
+ _objc_msgSend$executorAppIntentMetrics
+ _objc_msgSend$executorAppIntentSegments
+ _objc_msgSend$executorAppIntentTargetType
+ _objc_msgSend$executorAppIntentTask
+ _objc_msgSend$explainabilityIdentifier
+ _objc_msgSend$explainabilityIdentifiers
+ _objc_msgSend$falseWakeWithAcousticMitigationCount
+ _objc_msgSend$falseWakeWithContextualMitigationCount
+ _objc_msgSend$falseWakeWithLwSpkidMitigationCount
+ _objc_msgSend$formattedJsonBody
+ _objc_msgSend$getEventType
+ _objc_msgSend$hasMultiKeyboards
+ _objc_msgSend$ifPlatformRequestStructuredError
+ _objc_msgSend$init
+ _objc_msgSend$initWithNSUUID:
+ _objc_msgSend$initWithTimestamp:messageUUID:topLevelUnionType:
+ _objc_msgSend$innerEvent
+ _objc_msgSend$isAmbiguousRequest
+ _objc_msgSend$isAppBroughtToForeground
+ _objc_msgSend$isGenAIAware
+ _objc_msgSend$isProcessLaunchRequired
+ _objc_msgSend$isRedacted
+ _objc_msgSend$isSuitableForGenAI
+ _objc_msgSend$lwSpkidMitigatorAcceptPostLwSpkidMitigationCount
+ _objc_msgSend$machTimeEnd
+ _objc_msgSend$machTimeStart
+ _objc_msgSend$metricDuration
+ _objc_msgSend$metricsNameIndex
+ _objc_msgSend$modelSelectedOptions
+ _objc_msgSend$modelVersionStr
+ _objc_msgSend$nearMissCheckerScoreLists
+ _objc_msgSend$nearMissPitchLists
+ _objc_msgSend$nearMissSNRLists
+ _objc_msgSend$nearMissWithRetryLists
+ _objc_msgSend$nearMissWithTriggerPhraseLists
+ _objc_msgSend$neuralFallbackCount
+ _objc_msgSend$onDevice
+ _objc_msgSend$onboardingStarted
+ _objc_msgSend$orchMode
+ _objc_msgSend$orchestrationMode
+ _objc_msgSend$partOfARequest
+ _objc_msgSend$phsRejectCount
+ _objc_msgSend$pnrodSiriMetricsAndDims
+ _objc_msgSend$previousBuildVersion
+ _objc_msgSend$readFrom:
+ _objc_msgSend$readInt32
+ _objc_msgSend$readString
+ _objc_msgSend$readUint64
+ _objc_msgSend$requestUUID
+ _objc_msgSend$resolveId
+ _objc_msgSend$scheduleType
+ _objc_msgSend$secondPassAcceptCount
+ _objc_msgSend$secondPassRejectCount
+ _objc_msgSend$sensor
+ _objc_msgSend$sessionUUID
+ _objc_msgSend$setAcousticMitigatorAcceptPostAcousticMitigationCount:
+ _objc_msgSend$setActionURL:
+ _objc_msgSend$setAssetBringUpDigestsReported:
+ _objc_msgSend$setAssetBringUpErrorCode:
+ _objc_msgSend$setAssetBringUpErrorDescription:
+ _objc_msgSend$setAssetBringUpErrorDomain:
+ _objc_msgSend$setAssetBringUpState:
+ _objc_msgSend$setAssetBringUpType:
+ _objc_msgSend$setAssetSetIdentifier:
+ _objc_msgSend$setAssistantVoicesDigestsReported:
+ _objc_msgSend$setClassifiedString:
+ _objc_msgSend$setComponentInvocationId:
+ _objc_msgSend$setConnectionDurationInNanoSeconds:
+ _objc_msgSend$setContextualMitigatorAcceptPostContextualMitigationCount:
+ _objc_msgSend$setCoreFollowUpPosted:
+ _objc_msgSend$setCountOfAssetsInAssetSet:
+ _objc_msgSend$setCountOfFactoryAssetsInAssetSet:
+ _objc_msgSend$setCountOfOTAAssetsInAssetSet:
+ _objc_msgSend$setCountOfPSUSAssetsInAssetSet:
+ _objc_msgSend$setCountOfPSUSAssetsPromotedInCurrentOS:
+ _objc_msgSend$setCurrentBuildVersion:
+ _objc_msgSend$setDataClassificationManifests:
+ _objc_msgSend$setDatasetsCapturedTimestampMs:
+ _objc_msgSend$setDimensionNameIndex:
+ _objc_msgSend$setDimensionValue:
+ _objc_msgSend$setDimensionValueBoolean:
+ _objc_msgSend$setDimensionValueFloat:
+ _objc_msgSend$setDimensionValueInteger:
+ _objc_msgSend$setEntityMetrics:
+ _objc_msgSend$setErrorKind:
+ _objc_msgSend$setErrors:
+ _objc_msgSend$setEstimatedSiriMissCount:
+ _objc_msgSend$setExecutorAppIntentAttribution:
+ _objc_msgSend$setExecutorAppIntentMetrics:
+ _objc_msgSend$setExecutorAppIntentSegments:
+ _objc_msgSend$setExecutorAppIntentTargetType:
+ _objc_msgSend$setExecutorAppIntentTask:
+ _objc_msgSend$setExplainabilityIdentifier:
+ _objc_msgSend$setExplainabilityIdentifiers:
+ _objc_msgSend$setFalseWakeWithAcousticMitigationCount:
+ _objc_msgSend$setFalseWakeWithContextualMitigationCount:
+ _objc_msgSend$setFalseWakeWithLwSpkidMitigationCount:
+ _objc_msgSend$setHasMultiKeyboards:
+ _objc_msgSend$setIfPlatformRequestStructuredError:
+ _objc_msgSend$setIsAmbiguousRequest:
+ _objc_msgSend$setIsAppBroughtToForeground:
+ _objc_msgSend$setIsGenAIAware:
+ _objc_msgSend$setIsProcessLaunchRequired:
+ _objc_msgSend$setIsRedacted:
+ _objc_msgSend$setIsSuitableForGenAI:
+ _objc_msgSend$setLwSpkidMitigatorAcceptPostLwSpkidMitigationCount:
+ _objc_msgSend$setMachTimeEnd:
+ _objc_msgSend$setMachTimeStart:
+ _objc_msgSend$setMetricDuration:
+ _objc_msgSend$setMetricsNameIndex:
+ _objc_msgSend$setModelVersionStr:
+ _objc_msgSend$setNeuralFallbackCount:
+ _objc_msgSend$setOnDevice:
+ _objc_msgSend$setOnboardingStarted:
+ _objc_msgSend$setOrchMode:
+ _objc_msgSend$setOrchestrationMode:
+ _objc_msgSend$setPartOfARequest:
+ _objc_msgSend$setPhsRejectCount:
+ _objc_msgSend$setPnrodSiriMetricsAndDims:
+ _objc_msgSend$setPreviousBuildVersion:
+ _objc_msgSend$setRequestUUID:
+ _objc_msgSend$setResolveId:
+ _objc_msgSend$setScheduleType:
+ _objc_msgSend$setSecondPassAcceptCount:
+ _objc_msgSend$setSecondPassRejectCount:
+ _objc_msgSend$setSensor:
+ _objc_msgSend$setSessionUUID:
+ _objc_msgSend$setSiriActivationCount:
+ _objc_msgSend$setSkimmerId:
+ _objc_msgSend$setSpeechDatasetsRecord:
+ _objc_msgSend$setStartedLiveActivity:
+ _objc_msgSend$setTextToSpeak:
+ _objc_msgSend$setTimeInSecondsSinceSoftwareUpdate:
+ _objc_msgSend$setTotalNumberOfBytesDownloaded:
+ _objc_msgSend$setTotalSizeOfAssetsInAssetSet:
+ _objc_msgSend$setTotalSizeOfFactoryAssetsInAssetSet:
+ _objc_msgSend$setTotalSizeOfOTAAssetsInAssetSet:
+ _objc_msgSend$setTotalSizeOfPSUSAssetsInAssetSet:
+ _objc_msgSend$setTtsStatus:
+ _objc_msgSend$setUafAssetSource:
+ _objc_msgSend$setVocalizerFallbackCount:
+ _objc_msgSend$siriActivationCount
+ _objc_msgSend$siriUnavailabilityReasons
+ _objc_msgSend$skimmerId
+ _objc_msgSend$speakingDurationInSecs
+ _objc_msgSend$speechDatasetsRecord
+ _objc_msgSend$startedLiveActivity
+ _objc_msgSend$textToSpeak
+ _objc_msgSend$timeInSecondsSinceSoftwareUpdate
+ _objc_msgSend$topLevelUnionType
+ _objc_msgSend$totalNumberOfBytesDownloaded
+ _objc_msgSend$totalSizeOfAssetsInAssetSet
+ _objc_msgSend$totalSizeOfFactoryAssetsInAssetSet
+ _objc_msgSend$totalSizeOfOTAAssetsInAssetSet
+ _objc_msgSend$totalSizeOfPSUSAssetsInAssetSet
+ _objc_msgSend$ttsStatus
+ _objc_msgSend$uafAssetSource
+ _objc_msgSend$vocalizerFallbackCount
+ _objc_msgSend$whichInnerEventType
+ _objc_msgSend$whichProvenance_Type
+ _objc_msgSend$writeInt32:forTag:
+ _objc_msgSend$writeString:forTag:
+ _objc_msgSend$writeTo:
+ _objc_msgSend$writeUint64:forTag:
+ _qname_DUSchemaDUEvent_WhichEvent_Type_speechDatasetsRecord
+ _qname_IFPlatformRequestSchemaIFPlatformRequestClientEvent_WhichEvent_Type_ifPlatformRequestStructuredError
+ _qname_ODDSiriSchemaODDSiriClientEvent_WhichEvent_Type_assetBringUpDigestsReported
+ _qname_ODDSiriSchemaODDSiriClientEvent_WhichEvent_Type_assistantVoicesDigestsReported
+ _qname_PNRODSchemaPNRODClientEvent_WhichEvent_Type_pnrodSiriMetricsAndDims
+ _qname_SADSchemaSADClientEvent_WhichEvent_Type_assetBringUpState
+ _qname_SIRISETUPSchemaSIRISETUPClientEvent_WhichEvent_Type_coreFollowUpPosted
+ _qname_SIRISETUPSchemaSIRISETUPClientEvent_WhichEvent_Type_onboardingStarted
+ _swift_bridgeObjectRelease_n
+ _swift_setDeallocating
+ _swift_willThrowTypedImpl
+ _symbolic $s19SiriInstrumentation21RemoteSyncableMessageP
+ _symbolic $s19SiriInstrumentation33MessageContainsTextClassificationP
+ _symbolic SSSg
+ _symbolic _____ So018ExecutorSiriSchemaA13AppIntentTaskV
+ _symbolic _____ So018ExecutorSiriSchemaA15AppIntentResultV
+ _symbolic _____ So018ExecutorSiriSchemaA18AppIntentErrorKindV
+ _symbolic _____ So018ExecutorSiriSchemaA19AppIntentTargetTypeV
+ _symbolic _____ So018ExecutorSiriSchemaA20AppIntentAttributionV
+ _symbolic _____ So18LRSchemaLRDataKindV
+ _symbolic _____ So22SISchemaIntercomTargetV
+ _symbolic _____ So24LRSchemaLRDataProvenanceV
+ _symbolic _____ So24SAMSchemaSAMResponseTypeV
+ _symbolic _____ So24SISchemaUEISonicResponseV
+ _symbolic _____ So26IFTMGRSchemaIFTMGRTurnTypeV
+ _symbolic _____ So28LRSchemaLRToolDataProvenanceV
+ _symbolic _____ So28SADSchemaSADAssetBringUpTypeV
+ _symbolic _____ So28SAMSchemaWKAClassifierOutputV
+ _symbolic _____ So30LRSchemaLRSensorDataProvenanceV
+ _symbolic _____ So30ODDSiriSchemaODDTTSFinalStatusV
+ _symbolic _____ So31ORCHSchemaORCHOrchestrationModeV
+ _symbolic _____ So32IFTMGRSchemaIFTMGRSpeechTurnTypeV
+ _symbolic _____ So32SAMSchemaWKARoleCallFinishReasonV
+ _symbolic _____ So36LRSchemaLROnDeviceInfoDataProvenanceV
+ _symbolic _____ So36ODDSiriSchemaODDAssistantTTSClientIdV
+ _symbolic _____ So37ODDSiriSchemaODDExtensionScheduleTypeV
+ _symbolic _____ So39IFTMGRSchemaIFTMGRUserTurnEndedDecisionV
+ _symbolic _____ So41IFTMGRSchemaIFTMGRUserTurnCancelledReasonV
+ _symbolic _____ So50FLOWSchemaFLOWAppleMusicVoiceUserSubscriptionStateV
+ _symbolic _____ So55FLOWSchemaFLOWAppleMusicVoicePreviewOfferNotShownReasonV
+ _symbolic _____ySSSgG s23_ContiguousArrayStorageC
- -[GATSchemaGATClientEvent confirmationSnippetPresented]
- -[GATSchemaGATClientEvent confirmationSnippetUserActioned]
- -[GATSchemaGATClientEvent deleteConfirmationSnippetPresented]
- -[GATSchemaGATClientEvent deleteConfirmationSnippetUserActioned]
- -[GATSchemaGATClientEvent hasConfirmationSnippetPresented]
- -[GATSchemaGATClientEvent hasConfirmationSnippetUserActioned]
- -[GATSchemaGATClientEvent setConfirmationSnippetPresented:]
- -[GATSchemaGATClientEvent setConfirmationSnippetUserActioned:]
- -[GATSchemaGATClientEvent setHasConfirmationSnippetPresented:]
- -[GATSchemaGATClientEvent setHasConfirmationSnippetUserActioned:]
- OBJC_IVAR_$_GATSchemaGATClientEvent._confirmationSnippetPresented
- OBJC_IVAR_$_GATSchemaGATClientEvent._confirmationSnippetUserActioned
- OBJC_IVAR_$_GATSchemaGATClientEvent._hasConfirmationSnippetPresented
- OBJC_IVAR_$_GATSchemaGATClientEvent._hasConfirmationSnippetUserActioned
- _OUTLINED_FUNCTION_129
- _OUTLINED_FUNCTION_130
- _OUTLINED_FUNCTION_131
- _OUTLINED_FUNCTION_132
- _OUTLINED_FUNCTION_133
- _OUTLINED_FUNCTION_134
- _OUTLINED_FUNCTION_135
- _OUTLINED_FUNCTION_136
- _OUTLINED_FUNCTION_137
- _OUTLINED_FUNCTION_138
- _OUTLINED_FUNCTION_139
- _OUTLINED_FUNCTION_140
- _OUTLINED_FUNCTION_141
- _OUTLINED_FUNCTION_142
- _OUTLINED_FUNCTION_143
- _OUTLINED_FUNCTION_144
- __OBJC_$_CLASS_METHODS_SISchemaTopLevelUnionType(AnyEvent|Component|IsolationLevel)
- __OBJC_$_INSTANCE_METHODS_SISchemaAnyEvent(Tailing|Factory|Introspection|Mapping|SensitiveConditions)
- __OBJC_$_INSTANCE_METHODS_SISchemaClientEventMetadata(Tailing|SensitiveConditions)
- __OBJC_$_INSTANCE_METHODS_SISchemaConversationTrace(Tailing|SensitiveConditions)
- __OBJC_$_INSTANCE_METHODS_SISchemaInstrumentationMessage(Tailing|SensitiveConditions|Introspection)
- __OBJC_$_INSTANCE_METHODS_SISchemaOrderedAnyEvent(Introspection|InstrumentationAdditions|SensitiveConditions)
- __OBJC_$_INSTANCE_METHODS_SISchemaTopLevelUnionType(AnyEvent|Component|IsolationLevel)
- __OBJC_$_INSTANCE_METHODS_SISchemaUUID(Extensions|Tailing|SensitiveConditions)
- _objc_msgSend$confirmationSnippetPresented
- _objc_msgSend$confirmationSnippetUserActioned
- _objc_msgSend$deleteConfirmationSnippetPresented
- _objc_msgSend$deleteConfirmationSnippetUserActioned
- _objc_msgSend$setConfirmationSnippetPresented:
- _objc_msgSend$setConfirmationSnippetUserActioned:
- _qname_GATSchemaGATClientEvent_WhichEvent_Type_confirmationSnippetPresented
- _qname_GATSchemaGATClientEvent_WhichEvent_Type_confirmationSnippetUserActioned

```
