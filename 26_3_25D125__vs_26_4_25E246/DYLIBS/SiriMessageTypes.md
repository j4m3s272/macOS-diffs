## SiriMessageTypes

> `/System/Library/PrivateFrameworks/SiriMessageTypes.framework/Versions/A/SiriMessageTypes`

```diff

-3505.1.1.0.0
-  __TEXT.__text: 0x12f154
-  __TEXT.__auth_stubs: 0x1070
-  __TEXT.__objc_methlist: 0x2380
-  __TEXT.__const: 0x1d9c8
-  __TEXT.__cstring: 0x7a4e
+3520.42.1.0.0
+  __TEXT.__text: 0x13375c
+  __TEXT.__auth_stubs: 0x1050
+  __TEXT.__objc_methlist: 0x2770
+  __TEXT.__const: 0x1dbd0
   __TEXT.__oslogstring: 0x13ec
-  __TEXT.__swift5_typeref: 0x51f7
-  __TEXT.__constg_swiftt: 0x8d0c
-  __TEXT.__swift5_reflstr: 0x4848
-  __TEXT.__swift5_fieldmd: 0x8ad4
+  __TEXT.__cstring: 0x507a
+  __TEXT.__swift5_typeref: 0x523d
+  __TEXT.__constg_swiftt: 0x8dd0
+  __TEXT.__swift5_reflstr: 0x4868
+  __TEXT.__swift5_fieldmd: 0x8b34
   __TEXT.__swift5_builtin: 0x1b8
-  __TEXT.__swift5_assocty: 0x5d0
-  __TEXT.__swift5_proto: 0x18e8
-  __TEXT.__swift5_types: 0xa68
+  __TEXT.__swift5_assocty: 0x5e8
+  __TEXT.__swift5_proto: 0x1908
+  __TEXT.__swift5_types: 0xa74
   __TEXT.__swift5_protos: 0x3c
   __TEXT.__swift5_mpenum: 0xa4
   __TEXT.__swift5_capture: 0x30
-  __TEXT.__unwind_info: 0x8758
-  __TEXT.__eh_frame: 0x8b10
-  __TEXT.__objc_classname: 0x379
-  __TEXT.__objc_methname: 0x2996
-  __TEXT.__objc_methtype: 0x85b
-  __TEXT.__objc_stubs: 0x1880
-  __DATA_CONST.__got: 0x508
-  __DATA_CONST.__const: 0xda8
-  __DATA_CONST.__objc_classlist: 0x5a8
-  __DATA_CONST.__objc_protolist: 0x60
+  __TEXT.__unwind_info: 0x8680
+  __TEXT.__eh_frame: 0x8c18
+  __TEXT.__objc_classname: 0x2b34
+  __TEXT.__objc_methname: 0x3e7c
+  __TEXT.__objc_methtype: 0x9fb
+  __TEXT.__objc_stubs: 0x2020
+  __DATA_CONST.__got: 0x530
+  __DATA_CONST.__const: 0xe90
+  __DATA_CONST.__objc_classlist: 0x5d0
+  __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8c0
+  __DATA_CONST.__objc_selrefs: 0x9e0
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x80
-  __DATA_CONST.__objc_arraydata: 0x90
-  __AUTH_CONST.__auth_got: 0x840
-  __AUTH_CONST.__auth_ptr: 0x988
-  __AUTH_CONST.__const: 0xd888
-  __AUTH_CONST.__cfstring: 0xc60
-  __AUTH_CONST.__objc_const: 0x8ed8
-  __AUTH_CONST.__objc_intobj: 0xd8
-  __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH.__objc_data: 0x2400
-  __AUTH.__data: 0x29b8
-  __DATA.__objc_ivar: 0x294
-  __DATA.__data: 0x3bf8
-  __DATA.__bss: 0x25ac0
-  __DATA.__common: 0x1b0
-  __DATA_DIRTY.__objc_data: 0xbc50
-  __DATA_DIRTY.__data: 0x5ac8
+  __DATA_CONST.__objc_superrefs: 0x98
+  __DATA_CONST.__objc_arraydata: 0x130
+  __AUTH_CONST.__auth_got: 0x830
+  __AUTH_CONST.__auth_ptr: 0x998
+  __AUTH_CONST.__const: 0xd9d0
+  __AUTH_CONST.__cfstring: 0xe20
+  __AUTH_CONST.__objc_const: 0x97e0
+  __AUTH_CONST.__objc_intobj: 0x1c8
+  __AUTH_CONST.__objc_dictobj: 0xc8
+  __AUTH.__objc_data: 0x23b0
+  __AUTH.__data: 0x2a48
+  __DATA.__objc_ivar: 0x30c
+  __DATA.__data: 0x3888
+  __DATA.__bss: 0x25d60
+  __DATA.__common: 0x1b8
+  __DATA_DIRTY.__objc_data: 0xbf30
+  __DATA_DIRTY.__data: 0x5f28
   __DATA_DIRTY.__common: 0x810
-  __DATA_DIRTY.__bss: 0xb800
+  __DATA_DIRTY.__bss: 0xb980
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 6D381612-3D7A-30CF-B6EE-FB9E90854207
-  Functions: 13912
-  Symbols:   6275
+  UUID: DB00BD7D-D76F-33F9-A0F6-0D899784B302
+  Functions: 14219
+  Symbols:   7037
   CStrings:  0
 
Symbols:
+ +[SMTAnnouncementContext newWithBuilder:]
+ +[SMTAnnouncementContext supportsSecureCoding]
+ +[SMTSpeechDetectionMetadata newWithBuilder:]
+ +[SMTSpeechDetectionMetadata supportsSecureCoding]
+ -[SMTAnnouncementContext .cxx_destruct]
+ -[SMTAnnouncementContext copyWithZone:]
+ -[SMTAnnouncementContext encodeWithCoder:]
+ -[SMTAnnouncementContext initWithBuilder:]
+ -[SMTAnnouncementContext initWithCoder:]
+ -[SMTAnnouncementContext isSameAppIdAsLastAnnounce]
+ -[SMTAnnouncementContext lastAnnouncementTimestamp]
+ -[SMTAnnouncementContext notificationType]
+ -[SMTAnnouncementContext platform]
+ -[SMTAnnouncementContextMutating .cxx_destruct]
+ -[SMTAnnouncementContextMutating isSameAppIdAsLastAnnounce]
+ -[SMTAnnouncementContextMutating lastAnnouncementTimestamp]
+ -[SMTAnnouncementContextMutating notificationType]
+ -[SMTAnnouncementContextMutating platform]
+ -[SMTAnnouncementContextMutating setIsSameAppIdAsLastAnnounce:]
+ -[SMTAnnouncementContextMutating setLastAnnouncementTimestamp:]
+ -[SMTAnnouncementContextMutating setNotificationType:]
+ -[SMTAnnouncementContextMutating setPlatform:]
+ -[SMTRequestContextData announcementContext]
+ -[SMTRequestContextDataMutating announcementContext]
+ -[SMTRequestContextDataMutating setAnnouncementContext:]
+ -[SMTSiriIntendedInfo neuralCombinerMitigationDecision]
+ -[SMTSpeechDetectionMetadata _descriptionWithIndent:]
+ -[SMTSpeechDetectionMetadata copyWithZone:]
+ -[SMTSpeechDetectionMetadata description]
+ -[SMTSpeechDetectionMetadata didDetectPostVTSilence]
+ -[SMTSpeechDetectionMetadata didTRPArrivalTimeout]
+ -[SMTSpeechDetectionMetadata encodeWithCoder:]
+ -[SMTSpeechDetectionMetadata hash]
+ -[SMTSpeechDetectionMetadata initWithBuilder:]
+ -[SMTSpeechDetectionMetadata initWithCoder:]
+ -[SMTSpeechDetectionMetadata init]
+ -[SMTSpeechDetectionMetadata isEqual:]
+ -[SMTSpeechDetectionMetadata noSpeechTokensDetectedInRequest]
+ -[SMTSpeechDetectionMetadata(SMTSpeechDetectionMetadataMutability) mutatedCopyWithMutator:]
+ -[SMTSpeechDetectionUpdate isInvocationUser]
+ -[SMTSpeechDetectionUpdate isManualMode]
+ -[SMTSpeechDetectionUpdate isSameUser]
+ -[SMTSpeechDetectionUpdate speechMetadata]
+ -[SMTTCUPackage speechEmotionType]
+ -[SMTTCUPackage speechSNR]
+ -[SMTTCUPackage speechVocalEffortType]
+ -[_SMTSiriIntendedInfoMutation getNeuralCombinerMitigationDecision]
+ -[_SMTSiriIntendedInfoMutation setNeuralCombinerMitigationDecision:]
+ -[_SMTSpeechDetectionMetadataMutation .cxx_destruct]
+ -[_SMTSpeechDetectionMetadataMutation getDidDetectPostVTSilence]
+ -[_SMTSpeechDetectionMetadataMutation getDidTRPArrivalTimeout]
+ -[_SMTSpeechDetectionMetadataMutation getNoSpeechTokensDetectedInRequest]
+ -[_SMTSpeechDetectionMetadataMutation initWithBase:]
+ -[_SMTSpeechDetectionMetadataMutation isDirty]
+ -[_SMTSpeechDetectionMetadataMutation setDidDetectPostVTSilence:]
+ -[_SMTSpeechDetectionMetadataMutation setDidTRPArrivalTimeout:]
+ -[_SMTSpeechDetectionMetadataMutation setNoSpeechTokensDetectedInRequest:]
+ -[_SMTSpeechDetectionUpdateMutation getIsInvocationUser]
+ -[_SMTSpeechDetectionUpdateMutation getIsManualMode]
+ -[_SMTSpeechDetectionUpdateMutation getIsSameUser]
+ -[_SMTSpeechDetectionUpdateMutation getSpeechMetadata]
+ -[_SMTSpeechDetectionUpdateMutation setIsInvocationUser:]
+ -[_SMTSpeechDetectionUpdateMutation setIsManualMode:]
+ -[_SMTSpeechDetectionUpdateMutation setIsSameUser:]
+ -[_SMTSpeechDetectionUpdateMutation setSpeechMetadata:]
+ -[_SMTTCUPackageMutation getSpeechEmotionType]
+ -[_SMTTCUPackageMutation getSpeechSNR]
+ -[_SMTTCUPackageMutation getSpeechVocalEffortType]
+ -[_SMTTCUPackageMutation setSpeechEmotionType:]
+ -[_SMTTCUPackageMutation setSpeechSNR:]
+ -[_SMTTCUPackageMutation setSpeechVocalEffortType:]
+ OBJC_IVAR_$_SMTAnnouncementContext._isSameAppIdAsLastAnnounce
+ OBJC_IVAR_$_SMTAnnouncementContext._lastAnnouncementTimestamp
+ OBJC_IVAR_$_SMTAnnouncementContext._notificationType
+ OBJC_IVAR_$_SMTAnnouncementContext._platform
+ OBJC_IVAR_$_SMTAnnouncementContextMutating._isSameAppIdAsLastAnnounce
+ OBJC_IVAR_$_SMTAnnouncementContextMutating._lastAnnouncementTimestamp
+ OBJC_IVAR_$_SMTAnnouncementContextMutating._notificationType
+ OBJC_IVAR_$_SMTAnnouncementContextMutating._platform
+ OBJC_IVAR_$_SMTRequestContextData._announcementContext
+ OBJC_IVAR_$_SMTRequestContextDataMutating._announcementContext
+ OBJC_IVAR_$_SMTSiriIntendedInfo._neuralCombinerMitigationDecision
+ OBJC_IVAR_$_SMTSpeechDetectionMetadata._didDetectPostVTSilence
+ OBJC_IVAR_$_SMTSpeechDetectionMetadata._didTRPArrivalTimeout
+ OBJC_IVAR_$_SMTSpeechDetectionMetadata._noSpeechTokensDetectedInRequest
+ OBJC_IVAR_$_SMTSpeechDetectionUpdate._isInvocationUser
+ OBJC_IVAR_$_SMTSpeechDetectionUpdate._isManualMode
+ OBJC_IVAR_$_SMTSpeechDetectionUpdate._isSameUser
+ OBJC_IVAR_$_SMTSpeechDetectionUpdate._speechMetadata
+ OBJC_IVAR_$_SMTTCUPackage._speechEmotionType
+ OBJC_IVAR_$_SMTTCUPackage._speechSNR
+ OBJC_IVAR_$_SMTTCUPackage._speechVocalEffortType
+ OBJC_IVAR_$__SMTSiriIntendedInfoMutation._neuralCombinerMitigationDecision
+ OBJC_IVAR_$__SMTSpeechDetectionMetadataMutation._base
+ OBJC_IVAR_$__SMTSpeechDetectionMetadataMutation._didDetectPostVTSilence
+ OBJC_IVAR_$__SMTSpeechDetectionMetadataMutation._didTRPArrivalTimeout
+ OBJC_IVAR_$__SMTSpeechDetectionMetadataMutation._mutationFlags
+ OBJC_IVAR_$__SMTSpeechDetectionMetadataMutation._noSpeechTokensDetectedInRequest
+ OBJC_IVAR_$__SMTSpeechDetectionUpdateMutation._isInvocationUser
+ OBJC_IVAR_$__SMTSpeechDetectionUpdateMutation._isManualMode
+ OBJC_IVAR_$__SMTSpeechDetectionUpdateMutation._isSameUser
+ OBJC_IVAR_$__SMTSpeechDetectionUpdateMutation._speechMetadata
+ OBJC_IVAR_$__SMTTCUPackageMutation._speechEmotionType
+ OBJC_IVAR_$__SMTTCUPackageMutation._speechSNR
+ OBJC_IVAR_$__SMTTCUPackageMutation._speechVocalEffortType
+ SMTSpeechEmotionTypeGetFromName.map
+ SMTSpeechEmotionTypeGetFromName.onceToken
+ SMTSpeechVocalEffortTypeGetFromName.map
+ SMTSpeechVocalEffortTypeGetFromName.onceToken
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_SMTAnnouncementContext
+ _OBJC_CLASS_$_SMTAnnouncementContextMutating
+ _OBJC_CLASS_$_SMTSpeechDetectionMetadata
+ _OBJC_CLASS_$__SMTSpeechDetectionMetadataMutation
+ _OBJC_CLASS_$__TtC16SiriMessageTypes30ListenerSelectionResultMessage
+ _OBJC_METACLASS_$_SMTAnnouncementContext
+ _OBJC_METACLASS_$_SMTAnnouncementContextMutating
+ _OBJC_METACLASS_$_SMTSpeechDetectionMetadata
+ _OBJC_METACLASS_$__SMTSpeechDetectionMetadataMutation
+ _OBJC_METACLASS_$__TtC16SiriMessageTypes30ListenerSelectionResultMessage
+ _OUTLINED_FUNCTION_100
+ _OUTLINED_FUNCTION_101
+ _OUTLINED_FUNCTION_102
+ _OUTLINED_FUNCTION_103
+ _OUTLINED_FUNCTION_104
+ _OUTLINED_FUNCTION_105
+ _OUTLINED_FUNCTION_106
+ _OUTLINED_FUNCTION_107
+ _OUTLINED_FUNCTION_108
+ _OUTLINED_FUNCTION_109
+ _OUTLINED_FUNCTION_110
+ _OUTLINED_FUNCTION_111
+ _OUTLINED_FUNCTION_112
+ _OUTLINED_FUNCTION_113
+ _OUTLINED_FUNCTION_85
+ _OUTLINED_FUNCTION_86
+ _OUTLINED_FUNCTION_87
+ _OUTLINED_FUNCTION_88
+ _OUTLINED_FUNCTION_89
+ _OUTLINED_FUNCTION_90
+ _OUTLINED_FUNCTION_91
+ _OUTLINED_FUNCTION_92
+ _OUTLINED_FUNCTION_93
+ _OUTLINED_FUNCTION_94
+ _OUTLINED_FUNCTION_95
+ _OUTLINED_FUNCTION_96
+ _OUTLINED_FUNCTION_97
+ _OUTLINED_FUNCTION_98
+ _OUTLINED_FUNCTION_99
+ _SAInputOriginRemoteRequestValue
+ _SMTSpeechDetectionMetadataKey
+ _SMTSpeechEmotionTypeGetFromName
+ _SMTSpeechEmotionTypeGetIsValid
+ _SMTSpeechEmotionTypeGetIsValidAndSpecified
+ _SMTSpeechEmotionTypeGetName
+ _SMTSpeechVocalEffortTypeGetFromName
+ _SMTSpeechVocalEffortTypeGetIsValid
+ _SMTSpeechVocalEffortTypeGetIsValidAndSpecified
+ _SMTSpeechVocalEffortTypeGetName
+ __DATA__TtC16SiriMessageTypes30ListenerSelectionResultMessage
+ __INSTANCE_METHODS__TtC16SiriMessageTypes30ListenerSelectionResultMessage
+ __IVARS__TtC16SiriMessageTypes30ListenerSelectionResultMessage
+ __METACLASS_DATA__TtC16SiriMessageTypes30ListenerSelectionResultMessage
+ __MergedGlobals
+ __OBJC_$_CLASS_METHODS_SMTAnnouncementContext
+ __OBJC_$_CLASS_METHODS_SMTSpeechDetectionMetadata
+ __OBJC_$_CLASS_PROP_LIST_SMTAnnouncementContext
+ __OBJC_$_CLASS_PROP_LIST_SMTSpeechDetectionMetadata
+ __OBJC_$_INSTANCE_METHODS_SMTAnnouncementContext
+ __OBJC_$_INSTANCE_METHODS_SMTAnnouncementContextMutating
+ __OBJC_$_INSTANCE_METHODS_SMTSpeechDetectionMetadata(SMTSpeechDetectionMetadataMutability)
+ __OBJC_$_INSTANCE_METHODS__SMTSpeechDetectionMetadataMutation
+ __OBJC_$_INSTANCE_VARIABLES_SMTAnnouncementContext
+ __OBJC_$_INSTANCE_VARIABLES_SMTAnnouncementContextMutating
+ __OBJC_$_INSTANCE_VARIABLES_SMTSpeechDetectionMetadata
+ __OBJC_$_INSTANCE_VARIABLES__SMTSpeechDetectionMetadataMutation
+ __OBJC_$_PROP_LIST_SMTAnnouncementContext
+ __OBJC_$_PROP_LIST_SMTAnnouncementContextMutating
+ __OBJC_$_PROP_LIST_SMTSpeechDetectionMetadata
+ __OBJC_$_PROP_LIST__SMTSpeechDetectionMetadataMutation
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SMTSpeechDetectionMetadataMutating
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SMTSpeechDetectionMetadataMutating
+ __OBJC_$_PROTOCOL_REFS_SMTSpeechDetectionMetadataMutating
+ __OBJC_CLASS_PROTOCOLS_$_SMTAnnouncementContext
+ __OBJC_CLASS_PROTOCOLS_$_SMTSpeechDetectionMetadata
+ __OBJC_CLASS_PROTOCOLS_$__SMTSpeechDetectionMetadataMutation
+ __OBJC_CLASS_RO_$_SMTAnnouncementContext
+ __OBJC_CLASS_RO_$_SMTAnnouncementContextMutating
+ __OBJC_CLASS_RO_$_SMTSpeechDetectionMetadata
+ __OBJC_CLASS_RO_$__SMTSpeechDetectionMetadataMutation
+ __OBJC_LABEL_PROTOCOL_$_SMTSpeechDetectionMetadataMutating
+ __OBJC_METACLASS_RO_$_SMTAnnouncementContext
+ __OBJC_METACLASS_RO_$_SMTAnnouncementContextMutating
+ __OBJC_METACLASS_RO_$_SMTSpeechDetectionMetadata
+ __OBJC_METACLASS_RO_$__SMTSpeechDetectionMetadataMutation
+ __OBJC_PROTOCOL_$_SMTSpeechDetectionMetadataMutating
+ __PROPERTIES__TtC16SiriMessageTypes30ListenerSelectionResultMessage
+ ___31-[SMTTCUPackage initWithCoder:]_block_invoke
+ ___39-[SMTAnnouncementContext copyWithZone:]_block_invoke
+ ___40-[SMTAnnouncementContext initWithCoder:]_block_invoke
+ ___44-[SMTSpeechDetectionMetadata initWithCoder:]_block_invoke
+ ___SMTSpeechEmotionTypeGetFromName_block_invoke
+ ___SMTSpeechVocalEffortTypeGetFromName_block_invoke
+ ___block_descriptor_132_e8_32s40s48s56s64s_e33_v16?0"<SMTTCUPackageMutating>"8l
+ ___block_descriptor_35_e46_v16?0"<SMTSpeechDetectionMetadataMutating>"8l
+ ___block_descriptor_40_e8_32s_e40_v16?0"SMTAnnouncementContextMutating"8l
+ ___block_descriptor_76_e8_32s40s_e44_v16?0"<SMTSpeechDetectionUpdateMutating>"8l
+ ___block_descriptor_91_e8_32s40s48s_e58_v16?0"SMTRequestDispatcherSessionConfigurationMutating"8l
+ ___block_descriptor_96_e8_32s_e39_v16?0"<SMTSiriIntendedInfoMutating>"8l
+ __block_literal_global.1249
+ __block_literal_global.171
+ __block_literal_global.242
+ __block_literal_global.646
+ __block_literal_global.672
+ __block_literal_global.870
+ _associated conformance 16SiriMessageTypes023ListenerSelectionResultB0C10CodingKeys33_A9F7349BB7A60085F0A16ABFB3594E69LLOSHAASQ
+ _associated conformance 16SiriMessageTypes023ListenerSelectionResultB0C10CodingKeys33_A9F7349BB7A60085F0A16ABFB3594E69LLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 16SiriMessageTypes023ListenerSelectionResultB0C10CodingKeys33_A9F7349BB7A60085F0A16ABFB3594E69LLOs0G3KeyAAs28CustomDebugStringConvertible
+ _objc_msgSend$altitude
+ _objc_msgSend$announcementContext
+ _objc_msgSend$archivedDataWithRootObject:requiringSecureCoding:error:
+ _objc_msgSend$containsValueForKey:
+ _objc_msgSend$coordinate
+ _objc_msgSend$course
+ _objc_msgSend$courseAccuracy
+ _objc_msgSend$decodeInt64ForKey:
+ _objc_msgSend$description
+ _objc_msgSend$didDetectPostVTSilence
+ _objc_msgSend$didTRPArrivalTimeout
+ _objc_msgSend$encodeInt64:forKey:
+ _objc_msgSend$encodedData
+ _objc_msgSend$getDidDetectPostVTSilence
+ _objc_msgSend$getDidTRPArrivalTimeout
+ _objc_msgSend$getIsInvocationUser
+ _objc_msgSend$getIsManualMode
+ _objc_msgSend$getIsSameUser
+ _objc_msgSend$getNoSpeechTokensDetectedInRequest
+ _objc_msgSend$getSpeechEmotionType
+ _objc_msgSend$getSpeechMetadata
+ _objc_msgSend$getSpeechSNR
+ _objc_msgSend$getSpeechVocalEffortType
+ _objc_msgSend$hasSufficientAudioProcessed
+ _objc_msgSend$homeMembers
+ _objc_msgSend$horizontalAccuracy
+ _objc_msgSend$initForReadingFromData:error:
+ _objc_msgSend$initRequiringSecureCoding:
+ _objc_msgSend$initWithCoordinate:altitude:horizontalAccuracy:verticalAccuracy:course:courseAccuracy:speed:speedAccuracy:timestamp:
+ _objc_msgSend$initWithData:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$isInvocationUser
+ _objc_msgSend$isManualMode
+ _objc_msgSend$isSameAppIdAsLastAnnounce
+ _objc_msgSend$isSameUser
+ _objc_msgSend$lastAnnouncementTimestamp
+ _objc_msgSend$multiUserPitchComposition
+ _objc_msgSend$noSpeechTokensDetectedInRequest
+ _objc_msgSend$notificationType
+ _objc_msgSend$personaIdentifier
+ _objc_msgSend$platform
+ _objc_msgSend$setDidDetectPostVTSilence:
+ _objc_msgSend$setDidTRPArrivalTimeout:
+ _objc_msgSend$setIsInvocationUser:
+ _objc_msgSend$setIsManualMode:
+ _objc_msgSend$setIsSameAppIdAsLastAnnounce:
+ _objc_msgSend$setIsSameUser:
+ _objc_msgSend$setLastAnnouncementTimestamp:
+ _objc_msgSend$setNeuralCombinerMitigationDecision:
+ _objc_msgSend$setNoSpeechTokensDetectedInRequest:
+ _objc_msgSend$setNotificationType:
+ _objc_msgSend$setPlatform:
+ _objc_msgSend$setSpeechEmotionType:
+ _objc_msgSend$setSpeechMetadata:
+ _objc_msgSend$setSpeechSNR:
+ _objc_msgSend$setSpeechVocalEffortType:
+ _objc_msgSend$speechEmotionType
+ _objc_msgSend$speechMetadata
+ _objc_msgSend$speechSNR
+ _objc_msgSend$speechVocalEffortType
+ _objc_msgSend$speed
+ _objc_msgSend$speedAccuracy
+ _objc_msgSend$timestamp
+ _objc_msgSend$userClassified
+ _objc_msgSend$verticalAccuracy
+ _objc_msgSend$voiceProfilesAreInFlight
+ _symbolic _____ 16SiriMessageTypes023ListenerSelectionResultB0C
+ _symbolic _____ 16SiriMessageTypes023ListenerSelectionResultB0C10CodingKeys33_A9F7349BB7A60085F0A16ABFB3594E69LLO
+ _symbolic _____ 16SiriMessageTypes023ListenerSelectionResultB0C7BuilderV
+ _symbolic _____y_____G s22KeyedDecodingContainerV 16SiriMessageTypes023ListenerSelectionResultE0C10CodingKeys33_A9F7349BB7A60085F0A16ABFB3594E69LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 16SiriMessageTypes023ListenerSelectionResultE0C10CodingKeys33_A9F7349BB7A60085F0A16ABFB3594E69LLO
- -[SMTRequestDispatcherSessionConfiguration isFullPlannerEnabled]
- -[SMTRequestDispatcherSessionConfiguration isPQAEnabled]
- -[SMTRequestDispatcherSessionConfigurationMutating isFullPlannerEnabled]
- -[SMTRequestDispatcherSessionConfigurationMutating isPQAEnabled]
- -[SMTRequestDispatcherSessionConfigurationMutating setIsFullPlannerEnabled:]
- -[SMTRequestDispatcherSessionConfigurationMutating setIsPQAEnabled:]
- OBJC_IVAR_$_SMTRequestDispatcherSessionConfiguration._isFullPlannerEnabled
- OBJC_IVAR_$_SMTRequestDispatcherSessionConfiguration._isPQAEnabled
- OBJC_IVAR_$_SMTRequestDispatcherSessionConfigurationMutating._isFullPlannerEnabled
- OBJC_IVAR_$_SMTRequestDispatcherSessionConfigurationMutating._isPQAEnabled
- ___block_descriptor_65_e8_32s_e44_v16?0"<SMTSpeechDetectionUpdateMutating>"8l
- ___block_descriptor_88_e8_32s_e39_v16?0"<SMTSiriIntendedInfoMutating>"8l
- ___block_descriptor_93_e8_32s40s48s_e58_v16?0"SMTRequestDispatcherSessionConfigurationMutating"8l
- ___swift_coroFrameAllocStub
- __block_literal_global.130
- __block_literal_global.212
- __block_literal_global.610
- __block_literal_global.961
- _malloc
- _objc_msgSend$initWithTcuId:requestId:tcuState:speechEvent:voiceTriggerPhraseType:siriIntendedInfo:prevTCUIds:startAudioTimeStampInMs:endAudioTimeStampInMs:speechPackage:
- _objc_msgSend$isFullPlannerEnabled
- _objc_msgSend$isPQAEnabled
- _objc_msgSend$setIsFullPlannerEnabled:
- _objc_msgSend$setIsPQAEnabled:

```
