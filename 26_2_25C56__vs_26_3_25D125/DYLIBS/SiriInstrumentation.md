## SiriInstrumentation

> `/System/Library/PrivateFrameworks/SiriInstrumentation.framework/Versions/A/SiriInstrumentation`

```diff

-3510.5.1.0.0
-  __TEXT.__text: 0xaebb58
-  __TEXT.__auth_stubs: 0xed0
-  __TEXT.__objc_methlist: 0xd48f4
-  __TEXT.__const: 0x12290
-  __TEXT.__cstring: 0x7aaee
-  __TEXT.__swift5_typeref: 0x18e8
+3515.7.1.0.0
+  __TEXT.__text: 0xb1afe8
+  __TEXT.__auth_stubs: 0xee0
+  __TEXT.__objc_methlist: 0xd58c4
+  __TEXT.__const: 0x12790
+  __TEXT.__constg_swiftt: 0x6580
+  __TEXT.__swift5_typeref: 0x190c
+  __TEXT.__swift5_builtin: 0x3ae8
   __TEXT.__swift5_reflstr: 0x212
   __TEXT.__swift5_assocty: 0x120
-  __TEXT.__constg_swiftt: 0x64e0
-  __TEXT.__swift5_builtin: 0x3a84
-  __TEXT.__swift5_proto: 0xf28
-  __TEXT.__swift5_types: 0xc04
+  __TEXT.__swift5_proto: 0xf44
+  __TEXT.__swift5_types: 0xc18
+  __TEXT.__cstring: 0x7bbb3
   __TEXT.__swift5_fieldmd: 0x3e8
   __TEXT.__oslogstring: 0x95
   __TEXT.__swift5_protos: 0x14
-  __TEXT.__unwind_info: 0x2aa18
+  __TEXT.__unwind_info: 0x2b350
   __TEXT.__eh_frame: 0x24d8
-  __TEXT.__objc_classname: 0x15cbd
-  __TEXT.__objc_methname: 0x126607
-  __TEXT.__objc_methtype: 0x28fbb
-  __TEXT.__objc_stubs: 0x6a880
-  __DATA_CONST.__got: 0x4d50
-  __DATA_CONST.__const: 0x35238
-  __DATA_CONST.__objc_classlist: 0x4c38
+  __TEXT.__objc_classname: 0x15dc0
+  __TEXT.__objc_methname: 0x1281ea
+  __TEXT.__objc_methtype: 0x293fc
+  __TEXT.__objc_stubs: 0x6b180
+  __DATA_CONST.__got: 0x4d88
+  __DATA_CONST.__const: 0x358c0
+  __DATA_CONST.__objc_classlist: 0x4c70
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x37280
+  __DATA_CONST.__objc_selrefs: 0x37760
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x7698
-  __AUTH_CONST.__auth_got: 0x770
-  __AUTH_CONST.__auth_ptr: 0x1b08
-  __AUTH_CONST.__const: 0x22048
-  __AUTH_CONST.__cfstring: 0x6a4a0
-  __AUTH_CONST.__objc_const: 0x11fc10
+  __DATA_CONST.__objc_superrefs: 0x7700
+  __AUTH_CONST.__auth_got: 0x778
+  __AUTH_CONST.__auth_ptr: 0x1b30
+  __AUTH_CONST.__const: 0x1c0e0
+  __AUTH_CONST.__cfstring: 0x6b0c0
+  __AUTH_CONST.__objc_const: 0x120f50
   __AUTH_CONST.__objc_intobj: 0xb70
-  __AUTH.__objc_data: 0x112d8
-  __DATA.__objc_ivar: 0xe590
-  __DATA.__data: 0x2270
-  __DATA.__bss: 0x18f00
+  __AUTH.__objc_data: 0x11508
+  __DATA.__objc_ivar: 0xe6a0
+  __DATA.__data: 0x2a48
+  __DATA.__bss: 0x19180
   __DATA.__common: 0x38
   __DATA_DIRTY.__objc_data: 0x1e9a8
   __DATA_DIRTY.__data: 0x388

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 665393FD-B50B-3444-B276-9651FAC4306F
-  Functions: 77001
-  Symbols:   120614
+  UUID: 8AA2E680-1456-3C34-A898-508067DD05F8
+  Functions: 77844
+  Symbols:   121156
   CStrings:  0
 
Symbols:
+ +[CHSchemaCHClientEvent(InnerEventContainer) getInnerTypeStringByTag:]
+ -[CHSchemaCHClientEvent .cxx_destruct]
+ -[CHSchemaCHClientEvent conversationQualityInferenceGenerated]
+ -[CHSchemaCHClientEvent deleteConversationQualityInferenceGenerated]
+ -[CHSchemaCHClientEvent deleteEventMetadata]
+ -[CHSchemaCHClientEvent deleteUserAlignmentInferenceGenerated]
+ -[CHSchemaCHClientEvent dictionaryRepresentation]
+ -[CHSchemaCHClientEvent eventMetadata]
+ -[CHSchemaCHClientEvent hasConversationQualityInferenceGenerated]
+ -[CHSchemaCHClientEvent hasEventMetadata]
+ -[CHSchemaCHClientEvent hasUserAlignmentInferenceGenerated]
+ -[CHSchemaCHClientEvent hash]
+ -[CHSchemaCHClientEvent initWithDictionary:]
+ -[CHSchemaCHClientEvent initWithJSON:]
+ -[CHSchemaCHClientEvent isEqual:]
+ -[CHSchemaCHClientEvent jsonData]
+ -[CHSchemaCHClientEvent qualifiedMessageName]
+ -[CHSchemaCHClientEvent readFrom:]
+ -[CHSchemaCHClientEvent setConversationQualityInferenceGenerated:]
+ -[CHSchemaCHClientEvent setEventMetadata:]
+ -[CHSchemaCHClientEvent setHasConversationQualityInferenceGenerated:]
+ -[CHSchemaCHClientEvent setHasEventMetadata:]
+ -[CHSchemaCHClientEvent setHasUserAlignmentInferenceGenerated:]
+ -[CHSchemaCHClientEvent setUserAlignmentInferenceGenerated:]
+ -[CHSchemaCHClientEvent userAlignmentInferenceGenerated]
+ -[CHSchemaCHClientEvent whichEvent_Type]
+ -[CHSchemaCHClientEvent writeTo:]
+ -[CHSchemaCHClientEvent(InnerEventContainer) innerEvent]
+ -[CHSchemaCHClientEvent(InnerEventContainer) whichInnerEventType]
+ -[CHSchemaCHClientEvent(InstrumentationAdditions) getAnyEventType]
+ -[CHSchemaCHClientEvent(IsolationLevel) clockIsolationLevel]
+ -[CHSchemaCHClientEvent(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[CHSchemaCHClientEvent(SensitiveConditions) suppressMessageUnderConditions]
+ -[CHSchemaCHClientEventMetadata .cxx_destruct]
+ -[CHSchemaCHClientEventMetadata chId]
+ -[CHSchemaCHClientEventMetadata deleteChId]
+ -[CHSchemaCHClientEventMetadata deleteRequestId]
+ -[CHSchemaCHClientEventMetadata deleteSessionId]
+ -[CHSchemaCHClientEventMetadata dictionaryRepresentation]
+ -[CHSchemaCHClientEventMetadata hasChId]
+ -[CHSchemaCHClientEventMetadata hasRequestId]
+ -[CHSchemaCHClientEventMetadata hasSessionId]
+ -[CHSchemaCHClientEventMetadata hash]
+ -[CHSchemaCHClientEventMetadata initWithDictionary:]
+ -[CHSchemaCHClientEventMetadata initWithJSON:]
+ -[CHSchemaCHClientEventMetadata isEqual:]
+ -[CHSchemaCHClientEventMetadata jsonData]
+ -[CHSchemaCHClientEventMetadata readFrom:]
+ -[CHSchemaCHClientEventMetadata requestId]
+ -[CHSchemaCHClientEventMetadata sessionId]
+ -[CHSchemaCHClientEventMetadata setChId:]
+ -[CHSchemaCHClientEventMetadata setHasChId:]
+ -[CHSchemaCHClientEventMetadata setHasRequestId:]
+ -[CHSchemaCHClientEventMetadata setHasSessionId:]
+ -[CHSchemaCHClientEventMetadata setRequestId:]
+ -[CHSchemaCHClientEventMetadata setSessionId:]
+ -[CHSchemaCHClientEventMetadata writeTo:]
+ -[CHSchemaCHClientEventMetadata(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[CHSchemaCHClientEventMetadata(SensitiveConditions) suppressMessageUnderConditions]
+ -[CHSchemaCHConversationQualityInferenceGenerated .cxx_destruct]
+ -[CHSchemaCHConversationQualityInferenceGenerated conversationQualityInferenceMetadata]
+ -[CHSchemaCHConversationQualityInferenceGenerated deleteConversationQualityInferenceMetadata]
+ -[CHSchemaCHConversationQualityInferenceGenerated deleteEvaluatorMetadata]
+ -[CHSchemaCHConversationQualityInferenceGenerated dictionaryRepresentation]
+ -[CHSchemaCHConversationQualityInferenceGenerated evaluatorMetadata]
+ -[CHSchemaCHConversationQualityInferenceGenerated hasConversationQualityInferenceMetadata]
+ -[CHSchemaCHConversationQualityInferenceGenerated hasEvaluatorMetadata]
+ -[CHSchemaCHConversationQualityInferenceGenerated hash]
+ -[CHSchemaCHConversationQualityInferenceGenerated initWithDictionary:]
+ -[CHSchemaCHConversationQualityInferenceGenerated initWithJSON:]
+ -[CHSchemaCHConversationQualityInferenceGenerated isEqual:]
+ -[CHSchemaCHConversationQualityInferenceGenerated jsonData]
+ -[CHSchemaCHConversationQualityInferenceGenerated readFrom:]
+ -[CHSchemaCHConversationQualityInferenceGenerated setConversationQualityInferenceMetadata:]
+ -[CHSchemaCHConversationQualityInferenceGenerated setEvaluatorMetadata:]
+ -[CHSchemaCHConversationQualityInferenceGenerated setHasConversationQualityInferenceMetadata:]
+ -[CHSchemaCHConversationQualityInferenceGenerated setHasEvaluatorMetadata:]
+ -[CHSchemaCHConversationQualityInferenceGenerated writeTo:]
+ -[CHSchemaCHConversationQualityInferenceGenerated(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[CHSchemaCHConversationQualityInferenceGenerated(SensitiveConditions) suppressMessageUnderConditions]
+ -[CHSchemaCHConversationQualityInferenceMetadata .cxx_destruct]
+ -[CHSchemaCHConversationQualityInferenceMetadata addIssueCategory:]
+ -[CHSchemaCHConversationQualityInferenceMetadata clearIssueCategory]
+ -[CHSchemaCHConversationQualityInferenceMetadata conversationQualityComplexity]
+ -[CHSchemaCHConversationQualityInferenceMetadata deleteConversationQualityComplexity]
+ -[CHSchemaCHConversationQualityInferenceMetadata deleteIssueCategory]
+ -[CHSchemaCHConversationQualityInferenceMetadata deleteIssueDetected]
+ -[CHSchemaCHConversationQualityInferenceMetadata deleteRationale]
+ -[CHSchemaCHConversationQualityInferenceMetadata dictionaryRepresentation]
+ -[CHSchemaCHConversationQualityInferenceMetadata hasConversationQualityComplexity]
+ -[CHSchemaCHConversationQualityInferenceMetadata hasIssueDetected]
+ -[CHSchemaCHConversationQualityInferenceMetadata hasRationale]
+ -[CHSchemaCHConversationQualityInferenceMetadata hash]
+ -[CHSchemaCHConversationQualityInferenceMetadata initWithDictionary:]
+ -[CHSchemaCHConversationQualityInferenceMetadata initWithJSON:]
+ -[CHSchemaCHConversationQualityInferenceMetadata isEqual:]
+ -[CHSchemaCHConversationQualityInferenceMetadata issueCategoryAtIndex:]
+ -[CHSchemaCHConversationQualityInferenceMetadata issueCategoryCount]
+ -[CHSchemaCHConversationQualityInferenceMetadata issueCategorys]
+ -[CHSchemaCHConversationQualityInferenceMetadata issueDetected]
+ -[CHSchemaCHConversationQualityInferenceMetadata jsonData]
+ -[CHSchemaCHConversationQualityInferenceMetadata rationale]
+ -[CHSchemaCHConversationQualityInferenceMetadata readFrom:]
+ -[CHSchemaCHConversationQualityInferenceMetadata setConversationQualityComplexity:]
+ -[CHSchemaCHConversationQualityInferenceMetadata setHasConversationQualityComplexity:]
+ -[CHSchemaCHConversationQualityInferenceMetadata setHasIssueDetected:]
+ -[CHSchemaCHConversationQualityInferenceMetadata setHasRationale:]
+ -[CHSchemaCHConversationQualityInferenceMetadata setIssueCategorys:]
+ -[CHSchemaCHConversationQualityInferenceMetadata setIssueDetected:]
+ -[CHSchemaCHConversationQualityInferenceMetadata setRationale:]
+ -[CHSchemaCHConversationQualityInferenceMetadata writeTo:]
+ -[CHSchemaCHConversationQualityInferenceMetadata(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[CHSchemaCHConversationQualityInferenceMetadata(SensitiveConditions) suppressMessageUnderConditions]
+ -[CHSchemaCHEvaluatorMetadata .cxx_destruct]
+ -[CHSchemaCHEvaluatorMetadata deleteDynamicEvaluatorTaskName]
+ -[CHSchemaCHEvaluatorMetadata deletePromptIdentifier]
+ -[CHSchemaCHEvaluatorMetadata deletePromptVersion]
+ -[CHSchemaCHEvaluatorMetadata dictionaryRepresentation]
+ -[CHSchemaCHEvaluatorMetadata dynamicEvaluatorTaskName]
+ -[CHSchemaCHEvaluatorMetadata hasDynamicEvaluatorTaskName]
+ -[CHSchemaCHEvaluatorMetadata hasPromptIdentifier]
+ -[CHSchemaCHEvaluatorMetadata hasPromptVersion]
+ -[CHSchemaCHEvaluatorMetadata hash]
+ -[CHSchemaCHEvaluatorMetadata initWithDictionary:]
+ -[CHSchemaCHEvaluatorMetadata initWithJSON:]
+ -[CHSchemaCHEvaluatorMetadata isEqual:]
+ -[CHSchemaCHEvaluatorMetadata jsonData]
+ -[CHSchemaCHEvaluatorMetadata promptIdentifier]
+ -[CHSchemaCHEvaluatorMetadata promptVersion]
+ -[CHSchemaCHEvaluatorMetadata readFrom:]
+ -[CHSchemaCHEvaluatorMetadata setDynamicEvaluatorTaskName:]
+ -[CHSchemaCHEvaluatorMetadata setHasDynamicEvaluatorTaskName:]
+ -[CHSchemaCHEvaluatorMetadata setHasPromptIdentifier:]
+ -[CHSchemaCHEvaluatorMetadata setHasPromptVersion:]
+ -[CHSchemaCHEvaluatorMetadata setPromptIdentifier:]
+ -[CHSchemaCHEvaluatorMetadata setPromptVersion:]
+ -[CHSchemaCHEvaluatorMetadata writeTo:]
+ -[CHSchemaCHEvaluatorMetadata(SensitiveConditions) suppressMessageUnderConditions]
+ -[CHSchemaCHUserAlignmentInferenceGenerated .cxx_destruct]
+ -[CHSchemaCHUserAlignmentInferenceGenerated deleteEvaluatorMetadata]
+ -[CHSchemaCHUserAlignmentInferenceGenerated deleteUserAlignmentInferenceMetadata]
+ -[CHSchemaCHUserAlignmentInferenceGenerated dictionaryRepresentation]
+ -[CHSchemaCHUserAlignmentInferenceGenerated evaluatorMetadata]
+ -[CHSchemaCHUserAlignmentInferenceGenerated hasEvaluatorMetadata]
+ -[CHSchemaCHUserAlignmentInferenceGenerated hasUserAlignmentInferenceMetadata]
+ -[CHSchemaCHUserAlignmentInferenceGenerated hash]
+ -[CHSchemaCHUserAlignmentInferenceGenerated initWithDictionary:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated initWithJSON:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated isEqual:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated jsonData]
+ -[CHSchemaCHUserAlignmentInferenceGenerated readFrom:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated setEvaluatorMetadata:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated setHasEvaluatorMetadata:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated setHasUserAlignmentInferenceMetadata:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated setUserAlignmentInferenceMetadata:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated userAlignmentInferenceMetadata]
+ -[CHSchemaCHUserAlignmentInferenceGenerated writeTo:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[CHSchemaCHUserAlignmentInferenceGenerated(SensitiveConditions) suppressMessageUnderConditions]
+ -[CHSchemaCHUserAlignmentInferenceMetadata .cxx_destruct]
+ -[CHSchemaCHUserAlignmentInferenceMetadata addIssueCategory:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata clearIssueCategory]
+ -[CHSchemaCHUserAlignmentInferenceMetadata confidenceScore]
+ -[CHSchemaCHUserAlignmentInferenceMetadata deleteConfidenceScore]
+ -[CHSchemaCHUserAlignmentInferenceMetadata deleteIssueCategory]
+ -[CHSchemaCHUserAlignmentInferenceMetadata deleteRationale]
+ -[CHSchemaCHUserAlignmentInferenceMetadata deleteUserAlignmentResult]
+ -[CHSchemaCHUserAlignmentInferenceMetadata dictionaryRepresentation]
+ -[CHSchemaCHUserAlignmentInferenceMetadata hasConfidenceScore]
+ -[CHSchemaCHUserAlignmentInferenceMetadata hasRationale]
+ -[CHSchemaCHUserAlignmentInferenceMetadata hasUserAlignmentResult]
+ -[CHSchemaCHUserAlignmentInferenceMetadata hash]
+ -[CHSchemaCHUserAlignmentInferenceMetadata initWithDictionary:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata initWithJSON:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata isEqual:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata issueCategoryAtIndex:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata issueCategoryCount]
+ -[CHSchemaCHUserAlignmentInferenceMetadata issueCategorys]
+ -[CHSchemaCHUserAlignmentInferenceMetadata jsonData]
+ -[CHSchemaCHUserAlignmentInferenceMetadata rationale]
+ -[CHSchemaCHUserAlignmentInferenceMetadata readFrom:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata setConfidenceScore:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata setHasConfidenceScore:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata setHasRationale:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata setHasUserAlignmentResult:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata setIssueCategorys:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata setRationale:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata setUserAlignmentResult:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata userAlignmentResult]
+ -[CHSchemaCHUserAlignmentInferenceMetadata writeTo:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata(SensitiveConditions) applySensitiveConditionsPolicy:]
+ -[CHSchemaCHUserAlignmentInferenceMetadata(SensitiveConditions) suppressMessageUnderConditions]
+ -[ODDSiriSchemaODDAssetSetStatusDimensions deleteStatusReason]
+ -[ODDSiriSchemaODDAssetSetStatusDimensions hasStatusReason]
+ -[ODDSiriSchemaODDAssetSetStatusDimensions setHasStatusReason:]
+ -[ODDSiriSchemaODDAssetSetStatusDimensions setStatusReason:]
+ -[ODDSiriSchemaODDAssetSetStatusDimensions statusReason]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus countFactoryAssetInBytes]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus countFactoryAssets]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus countPSUSAssetsMobileAsset]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteCountFactoryAssetInBytes]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteCountFactoryAssets]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteCountPSUSAssetsMobileAsset]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteInvocationsCountWhileAvailable]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteNumberOfMobileAssetAlters]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteNumberOfMobileAssetEliminates]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteNumberOfMobileAssetScans]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteSizeInBytesPSUSAssets]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus deleteTotalBytesDownloaded]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasCountFactoryAssetInBytes]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasCountFactoryAssets]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasCountPSUSAssetsMobileAsset]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasInvocationsCountWhileAvailable]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasNumberOfMobileAssetAlters]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasNumberOfMobileAssetEliminates]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasNumberOfMobileAssetScans]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasSizeInBytesPSUSAssets]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus hasTotalBytesDownloaded]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus invocationsCountWhileAvailable]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus numberOfMobileAssetAlters]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus numberOfMobileAssetEliminates]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus numberOfMobileAssetScans]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setCountFactoryAssetInBytes:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setCountFactoryAssets:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setCountPSUSAssetsMobileAsset:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasCountFactoryAssetInBytes:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasCountFactoryAssets:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasCountPSUSAssetsMobileAsset:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasInvocationsCountWhileAvailable:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasNumberOfMobileAssetAlters:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasNumberOfMobileAssetEliminates:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasNumberOfMobileAssetScans:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasSizeInBytesPSUSAssets:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setHasTotalBytesDownloaded:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setInvocationsCountWhileAvailable:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setNumberOfMobileAssetAlters:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setNumberOfMobileAssetEliminates:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setNumberOfMobileAssetScans:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setSizeInBytesPSUSAssets:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus setTotalBytesDownloaded:]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus sizeInBytesPSUSAssets]
+ -[ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus totalBytesDownloaded]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions deleteDurationFromBootToFirstRequestSeconds]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions deleteDurationFromClassCUnlockToFirstRequestSeconds]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions deleteDurationFromSoftwareUpdateToFirstRequestSeconds]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions durationFromBootToFirstRequestSeconds]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions durationFromClassCUnlockToFirstRequestSeconds]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions durationFromSoftwareUpdateToFirstRequestSeconds]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions hasDurationFromBootToFirstRequestSeconds]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions hasDurationFromClassCUnlockToFirstRequestSeconds]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions hasDurationFromSoftwareUpdateToFirstRequestSeconds]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions setDurationFromBootToFirstRequestSeconds:]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions setDurationFromClassCUnlockToFirstRequestSeconds:]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions setDurationFromSoftwareUpdateToFirstRequestSeconds:]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions setHasDurationFromBootToFirstRequestSeconds:]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions setHasDurationFromClassCUnlockToFirstRequestSeconds:]
+ -[ODDSiriSchemaODDRequestsWithoutAssetsDimensions setHasDurationFromSoftwareUpdateToFirstRequestSeconds:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus countFactoryAssetInBytes]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus countFactoryAssets]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus countPSUSAssetsMobileAsset]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteCountFactoryAssetInBytes]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteCountFactoryAssets]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteCountPSUSAssetsMobileAsset]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteInvocationsCountWhileAvailable]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteNumberOfMobileAssetAlters]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteNumberOfMobileAssetEliminates]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteNumberOfMobileAssetScans]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteSizeInBytesPSUSAssets]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus deleteTotalBytesDownloaded]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasCountFactoryAssetInBytes]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasCountFactoryAssets]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasCountPSUSAssetsMobileAsset]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasInvocationsCountWhileAvailable]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasNumberOfMobileAssetAlters]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasNumberOfMobileAssetEliminates]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasNumberOfMobileAssetScans]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasSizeInBytesPSUSAssets]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus hasTotalBytesDownloaded]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus invocationsCountWhileAvailable]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus numberOfMobileAssetAlters]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus numberOfMobileAssetEliminates]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus numberOfMobileAssetScans]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setCountFactoryAssetInBytes:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setCountFactoryAssets:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setCountPSUSAssetsMobileAsset:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasCountFactoryAssetInBytes:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasCountFactoryAssets:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasCountPSUSAssetsMobileAsset:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasInvocationsCountWhileAvailable:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasNumberOfMobileAssetAlters:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasNumberOfMobileAssetEliminates:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasNumberOfMobileAssetScans:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasSizeInBytesPSUSAssets:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setHasTotalBytesDownloaded:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setInvocationsCountWhileAvailable:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setNumberOfMobileAssetAlters:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setNumberOfMobileAssetEliminates:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setNumberOfMobileAssetScans:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setSizeInBytesPSUSAssets:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus setTotalBytesDownloaded:]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus sizeInBytesPSUSAssets]
+ -[SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus totalBytesDownloaded]
+ -[UAFSchemaUAFAsset deletePromotedOSBuild]
+ -[UAFSchemaUAFAsset deleteSourceOSBuild]
+ -[UAFSchemaUAFAsset hasPromotedOSBuild]
+ -[UAFSchemaUAFAsset hasSourceOSBuild]
+ -[UAFSchemaUAFAsset promotedOSBuild]
+ -[UAFSchemaUAFAsset setHasPromotedOSBuild:]
+ -[UAFSchemaUAFAsset setHasSourceOSBuild:]
+ -[UAFSchemaUAFAsset setPromotedOSBuild:]
+ -[UAFSchemaUAFAsset setSourceOSBuild:]
+ -[UAFSchemaUAFAsset sourceOSBuild]
+ -[UAFSchemaUAFAssetSet deleteIsfromFactory]
+ -[UAFSchemaUAFAssetSet hasIsfromFactory]
+ -[UAFSchemaUAFAssetSet isfromFactory]
+ -[UAFSchemaUAFAssetSet setHasIsfromFactory:]
+ -[UAFSchemaUAFAssetSet setIsfromFactory:]
+ -[UAFSchemaUAFAssetSetSubscription addAlteredAssetSets:]
+ -[UAFSchemaUAFAssetSetSubscription addEliminatedAssetSets:]
+ -[UAFSchemaUAFAssetSetSubscription alteredAssetSetsAtIndex:]
+ -[UAFSchemaUAFAssetSetSubscription alteredAssetSetsCount]
+ -[UAFSchemaUAFAssetSetSubscription alteredAssetSets]
+ -[UAFSchemaUAFAssetSetSubscription clearAlteredAssetSets]
+ -[UAFSchemaUAFAssetSetSubscription clearEliminatedAssetSets]
+ -[UAFSchemaUAFAssetSetSubscription deleteAlteredAssetSets]
+ -[UAFSchemaUAFAssetSetSubscription deleteEliminatedAssetSets]
+ -[UAFSchemaUAFAssetSetSubscription eliminatedAssetSetsAtIndex:]
+ -[UAFSchemaUAFAssetSetSubscription eliminatedAssetSetsCount]
+ -[UAFSchemaUAFAssetSetSubscription eliminatedAssetSets]
+ -[UAFSchemaUAFAssetSetSubscription setAlteredAssetSets:]
+ -[UAFSchemaUAFAssetSetSubscription setEliminatedAssetSets:]
+ OBJC_IVAR_$_CHSchemaCHClientEvent._conversationQualityInferenceGenerated
+ OBJC_IVAR_$_CHSchemaCHClientEvent._eventMetadata
+ OBJC_IVAR_$_CHSchemaCHClientEvent._hasConversationQualityInferenceGenerated
+ OBJC_IVAR_$_CHSchemaCHClientEvent._hasEventMetadata
+ OBJC_IVAR_$_CHSchemaCHClientEvent._hasUserAlignmentInferenceGenerated
+ OBJC_IVAR_$_CHSchemaCHClientEvent._userAlignmentInferenceGenerated
+ OBJC_IVAR_$_CHSchemaCHClientEvent._whichEvent_Type
+ OBJC_IVAR_$_CHSchemaCHClientEventMetadata._chId
+ OBJC_IVAR_$_CHSchemaCHClientEventMetadata._hasChId
+ OBJC_IVAR_$_CHSchemaCHClientEventMetadata._hasRequestId
+ OBJC_IVAR_$_CHSchemaCHClientEventMetadata._hasSessionId
+ OBJC_IVAR_$_CHSchemaCHClientEventMetadata._requestId
+ OBJC_IVAR_$_CHSchemaCHClientEventMetadata._sessionId
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceGenerated._conversationQualityInferenceMetadata
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceGenerated._evaluatorMetadata
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceGenerated._hasConversationQualityInferenceMetadata
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceGenerated._hasEvaluatorMetadata
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceMetadata._conversationQualityComplexity
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceMetadata._has
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceMetadata._hasRationale
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceMetadata._issueCategorys
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceMetadata._issueDetected
+ OBJC_IVAR_$_CHSchemaCHConversationQualityInferenceMetadata._rationale
+ OBJC_IVAR_$_CHSchemaCHEvaluatorMetadata._dynamicEvaluatorTaskName
+ OBJC_IVAR_$_CHSchemaCHEvaluatorMetadata._hasDynamicEvaluatorTaskName
+ OBJC_IVAR_$_CHSchemaCHEvaluatorMetadata._hasPromptIdentifier
+ OBJC_IVAR_$_CHSchemaCHEvaluatorMetadata._hasPromptVersion
+ OBJC_IVAR_$_CHSchemaCHEvaluatorMetadata._promptIdentifier
+ OBJC_IVAR_$_CHSchemaCHEvaluatorMetadata._promptVersion
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceGenerated._evaluatorMetadata
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceGenerated._hasEvaluatorMetadata
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceGenerated._hasUserAlignmentInferenceMetadata
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceGenerated._userAlignmentInferenceMetadata
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceMetadata._confidenceScore
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceMetadata._has
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceMetadata._hasRationale
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceMetadata._issueCategorys
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceMetadata._rationale
+ OBJC_IVAR_$_CHSchemaCHUserAlignmentInferenceMetadata._userAlignmentResult
+ OBJC_IVAR_$_ODDSiriSchemaODDAssetSetStatusDimensions._statusReason
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._countFactoryAssetInBytes
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._countFactoryAssets
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._countPSUSAssetsMobileAsset
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._invocationsCountWhileAvailable
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._numberOfMobileAssetAlters
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._numberOfMobileAssetEliminates
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._numberOfMobileAssetScans
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._sizeInBytesPSUSAssets
+ OBJC_IVAR_$_ODDSiriSchemaODDIntelligenceFeatureReportingAvailabilityStatus._totalBytesDownloaded
+ OBJC_IVAR_$_ODDSiriSchemaODDRequestsWithoutAssetsDimensions._durationFromBootToFirstRequestSeconds
+ OBJC_IVAR_$_ODDSiriSchemaODDRequestsWithoutAssetsDimensions._durationFromClassCUnlockToFirstRequestSeconds
+ OBJC_IVAR_$_ODDSiriSchemaODDRequestsWithoutAssetsDimensions._durationFromSoftwareUpdateToFirstRequestSeconds
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._countFactoryAssetInBytes
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._countFactoryAssets
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._countPSUSAssetsMobileAsset
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._invocationsCountWhileAvailable
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._numberOfMobileAssetAlters
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._numberOfMobileAssetEliminates
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._numberOfMobileAssetScans
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._sizeInBytesPSUSAssets
+ OBJC_IVAR_$_SADSchemaSADIntelligenceFeatureAvailabilityDetailedStatus._totalBytesDownloaded
+ OBJC_IVAR_$_UAFSchemaUAFAsset._hasPromotedOSBuild
+ OBJC_IVAR_$_UAFSchemaUAFAsset._hasSourceOSBuild
+ OBJC_IVAR_$_UAFSchemaUAFAsset._promotedOSBuild
+ OBJC_IVAR_$_UAFSchemaUAFAsset._sourceOSBuild
+ OBJC_IVAR_$_UAFSchemaUAFAssetSet._isfromFactory
+ OBJC_IVAR_$_UAFSchemaUAFAssetSetSubscription._alteredAssetSets
+ OBJC_IVAR_$_UAFSchemaUAFAssetSetSubscription._eliminatedAssetSets
+ _CHSchemaCHClientEventMetadataReadFrom
+ _CHSchemaCHClientEventReadFrom
+ _CHSchemaCHConversationQualityInferenceGeneratedReadFrom
+ _CHSchemaCHConversationQualityInferenceMetadataReadFrom
+ _CHSchemaCHEvaluatorMetadataReadFrom
+ _CHSchemaCHUserAlignmentInferenceGeneratedReadFrom
+ _CHSchemaCHUserAlignmentInferenceMetadataReadFrom
+ _OBJC_CLASS_$_CHSchemaCHClientEvent
+ _OBJC_CLASS_$_CHSchemaCHClientEventMetadata
+ _OBJC_CLASS_$_CHSchemaCHConversationQualityInferenceGenerated
+ _OBJC_CLASS_$_CHSchemaCHConversationQualityInferenceMetadata
+ _OBJC_CLASS_$_CHSchemaCHEvaluatorMetadata
+ _OBJC_CLASS_$_CHSchemaCHUserAlignmentInferenceGenerated
+ _OBJC_CLASS_$_CHSchemaCHUserAlignmentInferenceMetadata
+ _OBJC_METACLASS_$_CHSchemaCHClientEvent
+ _OBJC_METACLASS_$_CHSchemaCHClientEventMetadata
+ _OBJC_METACLASS_$_CHSchemaCHConversationQualityInferenceGenerated
+ _OBJC_METACLASS_$_CHSchemaCHConversationQualityInferenceMetadata
+ _OBJC_METACLASS_$_CHSchemaCHEvaluatorMetadata
+ _OBJC_METACLASS_$_CHSchemaCHUserAlignmentInferenceGenerated
+ _OBJC_METACLASS_$_CHSchemaCHUserAlignmentInferenceMetadata
+ __OBJC_$_CLASS_METHODS_CHSchemaCHClientEvent(InstrumentationAdditions|SensitiveConditions|InnerEventContainer|IsolationLevel)
+ __OBJC_$_CLASS_METHODS_SISchemaTopLevelUnionType(AnyEvent|Component|IsolationLevel)
+ __OBJC_$_INSTANCE_METHODS_CHSchemaCHClientEvent(InstrumentationAdditions|SensitiveConditions|InnerEventContainer|IsolationLevel)
+ __OBJC_$_INSTANCE_METHODS_CHSchemaCHClientEventMetadata(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_CHSchemaCHConversationQualityInferenceGenerated(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_CHSchemaCHConversationQualityInferenceMetadata(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_CHSchemaCHEvaluatorMetadata(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_CHSchemaCHUserAlignmentInferenceGenerated(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_CHSchemaCHUserAlignmentInferenceMetadata(SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SISchemaAnyEvent(Tailing|Factory|Introspection|Mapping|SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SISchemaClientEventMetadata(Tailing|SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SISchemaConversationTrace(Tailing|SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SISchemaOrderedAnyEvent(Introspection|InstrumentationAdditions|SensitiveConditions)
+ __OBJC_$_INSTANCE_METHODS_SISchemaTopLevelUnionType(AnyEvent|Component|IsolationLevel)
+ __OBJC_$_INSTANCE_METHODS_SISchemaUUID(Extensions|Tailing|SensitiveConditions)
+ __OBJC_$_INSTANCE_VARIABLES_CHSchemaCHClientEvent
+ __OBJC_$_INSTANCE_VARIABLES_CHSchemaCHClientEventMetadata
+ __OBJC_$_INSTANCE_VARIABLES_CHSchemaCHConversationQualityInferenceGenerated
+ __OBJC_$_INSTANCE_VARIABLES_CHSchemaCHConversationQualityInferenceMetadata
+ __OBJC_$_INSTANCE_VARIABLES_CHSchemaCHEvaluatorMetadata
+ __OBJC_$_INSTANCE_VARIABLES_CHSchemaCHUserAlignmentInferenceGenerated
+ __OBJC_$_INSTANCE_VARIABLES_CHSchemaCHUserAlignmentInferenceMetadata
+ __OBJC_$_PROP_LIST_CHSchemaCHClientEventMetadata
+ __OBJC_$_PROP_LIST_CHSchemaCHConversationQualityInferenceGenerated
+ __OBJC_$_PROP_LIST_CHSchemaCHConversationQualityInferenceMetadata
+ __OBJC_$_PROP_LIST_CHSchemaCHEvaluatorMetadata
+ __OBJC_$_PROP_LIST_CHSchemaCHUserAlignmentInferenceGenerated
+ __OBJC_$_PROP_LIST_CHSchemaCHUserAlignmentInferenceMetadata
+ __OBJC_CLASS_PROTOCOLS_$_CHSchemaCHClientEvent(InstrumentationAdditions|SensitiveConditions|InnerEventContainer|IsolationLevel)
+ __OBJC_CLASS_RO_$_CHSchemaCHClientEvent
+ __OBJC_CLASS_RO_$_CHSchemaCHClientEventMetadata
+ __OBJC_CLASS_RO_$_CHSchemaCHConversationQualityInferenceGenerated
+ __OBJC_CLASS_RO_$_CHSchemaCHConversationQualityInferenceMetadata
+ __OBJC_CLASS_RO_$_CHSchemaCHEvaluatorMetadata
+ __OBJC_CLASS_RO_$_CHSchemaCHUserAlignmentInferenceGenerated
+ __OBJC_CLASS_RO_$_CHSchemaCHUserAlignmentInferenceMetadata
+ __OBJC_METACLASS_RO_$_CHSchemaCHClientEvent
+ __OBJC_METACLASS_RO_$_CHSchemaCHClientEventMetadata
+ __OBJC_METACLASS_RO_$_CHSchemaCHConversationQualityInferenceGenerated
+ __OBJC_METACLASS_RO_$_CHSchemaCHConversationQualityInferenceMetadata
+ __OBJC_METACLASS_RO_$_CHSchemaCHEvaluatorMetadata
+ __OBJC_METACLASS_RO_$_CHSchemaCHUserAlignmentInferenceGenerated
+ __OBJC_METACLASS_RO_$_CHSchemaCHUserAlignmentInferenceMetadata
+ _objc_msgSend$addAlteredAssetSets:
+ _objc_msgSend$addEliminatedAssetSets:
+ _objc_msgSend$addIssueCategory:
+ _objc_msgSend$alteredAssetSets
+ _objc_msgSend$chId
+ _objc_msgSend$clearAlteredAssetSets
+ _objc_msgSend$clearEliminatedAssetSets
+ _objc_msgSend$clearIssueCategory
+ _objc_msgSend$conversationQualityComplexity
+ _objc_msgSend$conversationQualityInferenceGenerated
+ _objc_msgSend$conversationQualityInferenceMetadata
+ _objc_msgSend$countFactoryAssetInBytes
+ _objc_msgSend$countFactoryAssets
+ _objc_msgSend$countPSUSAssetsMobileAsset
+ _objc_msgSend$deleteChId
+ _objc_msgSend$deleteConversationQualityInferenceGenerated
+ _objc_msgSend$deleteConversationQualityInferenceMetadata
+ _objc_msgSend$deleteEvaluatorMetadata
+ _objc_msgSend$deleteRationale
+ _objc_msgSend$deleteUserAlignmentInferenceGenerated
+ _objc_msgSend$deleteUserAlignmentInferenceMetadata
+ _objc_msgSend$durationFromBootToFirstRequestSeconds
+ _objc_msgSend$durationFromClassCUnlockToFirstRequestSeconds
+ _objc_msgSend$durationFromSoftwareUpdateToFirstRequestSeconds
+ _objc_msgSend$dynamicEvaluatorTaskName
+ _objc_msgSend$eliminatedAssetSets
+ _objc_msgSend$evaluatorMetadata
+ _objc_msgSend$invocationsCountWhileAvailable
+ _objc_msgSend$isfromFactory
+ _objc_msgSend$issueCategorys
+ _objc_msgSend$issueDetected
+ _objc_msgSend$numberOfMobileAssetAlters
+ _objc_msgSend$numberOfMobileAssetEliminates
+ _objc_msgSend$numberOfMobileAssetScans
+ _objc_msgSend$promotedOSBuild
+ _objc_msgSend$promptIdentifier
+ _objc_msgSend$rationale
+ _objc_msgSend$setAlteredAssetSets:
+ _objc_msgSend$setChId:
+ _objc_msgSend$setConversationQualityComplexity:
+ _objc_msgSend$setConversationQualityInferenceGenerated:
+ _objc_msgSend$setConversationQualityInferenceMetadata:
+ _objc_msgSend$setCountFactoryAssetInBytes:
+ _objc_msgSend$setCountFactoryAssets:
+ _objc_msgSend$setCountPSUSAssetsMobileAsset:
+ _objc_msgSend$setDurationFromBootToFirstRequestSeconds:
+ _objc_msgSend$setDurationFromClassCUnlockToFirstRequestSeconds:
+ _objc_msgSend$setDurationFromSoftwareUpdateToFirstRequestSeconds:
+ _objc_msgSend$setDynamicEvaluatorTaskName:
+ _objc_msgSend$setEliminatedAssetSets:
+ _objc_msgSend$setEvaluatorMetadata:
+ _objc_msgSend$setInvocationsCountWhileAvailable:
+ _objc_msgSend$setIsfromFactory:
+ _objc_msgSend$setIssueDetected:
+ _objc_msgSend$setNumberOfMobileAssetAlters:
+ _objc_msgSend$setNumberOfMobileAssetEliminates:
+ _objc_msgSend$setNumberOfMobileAssetScans:
+ _objc_msgSend$setPromotedOSBuild:
+ _objc_msgSend$setPromptIdentifier:
+ _objc_msgSend$setRationale:
+ _objc_msgSend$setSizeInBytesPSUSAssets:
+ _objc_msgSend$setSourceOSBuild:
+ _objc_msgSend$setTotalBytesDownloaded:
+ _objc_msgSend$setUserAlignmentInferenceGenerated:
+ _objc_msgSend$setUserAlignmentInferenceMetadata:
+ _objc_msgSend$setUserAlignmentResult:
+ _objc_msgSend$sizeInBytesPSUSAssets
+ _objc_msgSend$sourceOSBuild
+ _objc_msgSend$totalBytesDownloaded
+ _objc_msgSend$userAlignmentInferenceGenerated
+ _objc_msgSend$userAlignmentInferenceMetadata
+ _objc_msgSend$userAlignmentResult
+ _qname_CHSchemaCHClientEvent_WhichEvent_Type_None
+ _qname_CHSchemaCHClientEvent_WhichEvent_Type_conversationQualityInferenceGenerated
+ _qname_CHSchemaCHClientEvent_WhichEvent_Type_userAlignmentInferenceGenerated
+ _symbolic _____ So29CHSchemaCHUserAlignmentResultV
+ _symbolic _____ So32CHSchemaCHConversationComplexityV
+ _symbolic _____ So36CHSchemaCHUserAlignmentIssueCategoryV
+ _symbolic _____ So38CHSchemaCHUserAlignmentConfidenceScoreV
+ _symbolic _____ So42CHSchemaCHConversationQualityIssueCategoryV
+ _symbolic _____ySSG s23_ContiguousArrayStorageC
+ _symbolic _____ySSShy_____GG s17_NativeDictionaryV So30SISchemaDeviceSensitivityStateV
+ _symbolic _____ySay_____GShy_____GG s17_NativeDictionaryV s6UInt32V So30SISchemaDeviceSensitivityStateV
- _OUTLINED_FUNCTION_145
- _OUTLINED_FUNCTION_146
- _OUTLINED_FUNCTION_147
- _OUTLINED_FUNCTION_148
- _OUTLINED_FUNCTION_149
- _OUTLINED_FUNCTION_150
- _OUTLINED_FUNCTION_151
- _OUTLINED_FUNCTION_152
- __OBJC_$_CLASS_METHODS_SISchemaTopLevelUnionType(IsolationLevel|AnyEvent|Component)
- __OBJC_$_INSTANCE_METHODS_SISchemaAnyEvent(Mapping|SensitiveConditions|Tailing|Factory|Introspection)
- __OBJC_$_INSTANCE_METHODS_SISchemaClientEventMetadata(SensitiveConditions|Tailing)
- __OBJC_$_INSTANCE_METHODS_SISchemaConversationTrace(SensitiveConditions|Tailing)
- __OBJC_$_INSTANCE_METHODS_SISchemaOrderedAnyEvent(InstrumentationAdditions|SensitiveConditions|Introspection)
- __OBJC_$_INSTANCE_METHODS_SISchemaTopLevelUnionType(IsolationLevel|AnyEvent|Component)
- __OBJC_$_INSTANCE_METHODS_SISchemaUUID(Extensions|SensitiveConditions|Tailing)
- _symbolic _____ySS_Shy_____GtG s23_ContiguousArrayStorageC So30SISchemaDeviceSensitivityStateV
- _symbolic _____ySay_____G_Shy_____GtG s23_ContiguousArrayStorageC s6UInt32V So30SISchemaDeviceSensitivityStateV

```
