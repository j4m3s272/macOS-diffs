## SiriUIBridge

> `/System/Library/PrivateFrameworks/SiriUIBridge.framework/Versions/A/SiriUIBridge`

```diff

-3500.14.1.0.0
-  __TEXT.__text: 0x19d10
-  __TEXT.__auth_stubs: 0xdb0
-  __TEXT.__objc_methlist: 0x1078
-  __TEXT.__const: 0x468
-  __TEXT.__cstring: 0xccb
-  __TEXT.__constg_swiftt: 0x764
-  __TEXT.__swift5_typeref: 0x6bc
+3520.29.1.0.0
+  __TEXT.__text: 0x26b10
+  __TEXT.__auth_stubs: 0xe20
+  __TEXT.__objc_methlist: 0x17cc
+  __TEXT.__const: 0x4e0
+  __TEXT.__cstring: 0x113a
+  __TEXT.__constg_swiftt: 0x814
+  __TEXT.__swift5_typeref: 0x8ae
   __TEXT.__swift5_builtin: 0x50
-  __TEXT.__swift5_types: 0x2c
-  __TEXT.__swift5_fieldmd: 0x1d4
-  __TEXT.__swift5_reflstr: 0x1fb
+  __TEXT.__swift5_types: 0x34
+  __TEXT.__swift5_fieldmd: 0x200
+  __TEXT.__swift5_reflstr: 0x20b
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__oslogstring: 0xd03
-  __TEXT.__swift5_capture: 0x790
-  __TEXT.__unwind_info: 0x798
-  __TEXT.__eh_frame: 0xa0
-  __TEXT.__objc_classname: 0x374
-  __TEXT.__objc_methname: 0x1987
-  __TEXT.__objc_methtype: 0x8f7
-  __TEXT.__objc_stubs: 0x6a0
-  __DATA_CONST.__got: 0x270
-  __DATA_CONST.__const: 0x220
-  __DATA_CONST.__objc_classlist: 0xe0
-  __DATA_CONST.__objc_protolist: 0xa8
+  __TEXT.__swift5_capture: 0x8c8
+  __TEXT.__oslogstring: 0xdf3
+  __TEXT.__unwind_info: 0x938
+  __TEXT.__eh_frame: 0x1b8
+  __TEXT.__objc_classname: 0x707
+  __TEXT.__objc_methname: 0x22fd
+  __TEXT.__objc_methtype: 0xf59
+  __TEXT.__objc_stubs: 0x1180
+  __DATA_CONST.__got: 0x2d0
+  __DATA_CONST.__const: 0x2c0
+  __DATA_CONST.__objc_classlist: 0x140
+  __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5a0
+  __DATA_CONST.__objc_selrefs: 0x6f8
   __DATA_CONST.__objc_protorefs: 0x50
-  __DATA_CONST.__objc_superrefs: 0x58
-  __AUTH_CONST.__auth_got: 0x6e0
+  __DATA_CONST.__objc_superrefs: 0xa0
+  __AUTH_CONST.__auth_got: 0x718
   __AUTH_CONST.__auth_ptr: 0x1b0
-  __AUTH_CONST.__const: 0x1ea8
-  __AUTH_CONST.__cfstring: 0x300
-  __AUTH_CONST.__objc_const: 0x21d8
-  __AUTH.__objc_data: 0x768
-  __AUTH.__data: 0x68
-  __DATA.__objc_ivar: 0x94
-  __DATA.__data: 0x6a8
-  __DATA_DIRTY.__objc_data: 0x750
-  __DATA_DIRTY.__data: 0x3c8
+  __AUTH_CONST.__const: 0x22a8
+  __AUTH_CONST.__cfstring: 0x580
+  __AUTH_CONST.__objc_const: 0x3028
+  __AUTH.__objc_data: 0x808
+  __AUTH.__data: 0x108
+  __DATA.__objc_ivar: 0xf8
+  __DATA.__data: 0x648
+  __DATA_DIRTY.__objc_data: 0xa70
+  __DATA_DIRTY.__data: 0x4d8
   __DATA_DIRTY.__common: 0x68
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftDispatch.dylib

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 358219C5-61DC-3025-BE03-1ED5D0D39C83
-  Functions: 1080
-  Symbols:   1171
+  UUID: E27E9120-4EF3-39B9-9F36-377008490F10
+  Functions: 1402
+  Symbols:   1650
   CStrings:  0
 
Symbols:
+ +[SUIBSessionRetrieved supportsSecureCoding]
+ +[SUIBSessionRetrievedPayload supportsSecureCoding]
+ +[SUIBSystemTurnInterruptionEndedContext supportsSecureCoding]
+ +[SUIBSystemTurnInterruptionStartedContext supportsSecureCoding]
+ +[SUIBUserSpeechPresence supportsSecureCoding]
+ +[SUIBUserTurnEndedContext supportsSecureCoding]
+ +[SUIBUserTurnFinalizedContext supportsSecureCoding]
+ -[SUIBSessionRetrieved .cxx_destruct]
+ -[SUIBSessionRetrieved description]
+ -[SUIBSessionRetrieved encodeWithCoder:]
+ -[SUIBSessionRetrieved hash]
+ -[SUIBSessionRetrieved initWithBuilder:]
+ -[SUIBSessionRetrieved initWithCoder:]
+ -[SUIBSessionRetrieved isEqual:]
+ -[SUIBSessionRetrieved outcome]
+ -[SUIBSessionRetrieved retrievedPayload]
+ -[SUIBSessionRetrievedMutation .cxx_destruct]
+ -[SUIBSessionRetrievedMutation init]
+ -[SUIBSessionRetrievedMutation outcome]
+ -[SUIBSessionRetrievedMutation retrievedPayload]
+ -[SUIBSessionRetrievedMutation setOutcome:]
+ -[SUIBSessionRetrievedMutation setRetrievedPayload:]
+ -[SUIBSessionRetrievedPayload .cxx_destruct]
+ -[SUIBSessionRetrievedPayload description]
+ -[SUIBSessionRetrievedPayload encodeWithCoder:]
+ -[SUIBSessionRetrievedPayload errorDescription]
+ -[SUIBSessionRetrievedPayload hash]
+ -[SUIBSessionRetrievedPayload initWithBuilder:]
+ -[SUIBSessionRetrievedPayload initWithCoder:]
+ -[SUIBSessionRetrievedPayload isEqual:]
+ -[SUIBSessionRetrievedPayload messages]
+ -[SUIBSessionRetrievedPayload outcome]
+ -[SUIBSessionRetrievedPayload sessionId]
+ -[SUIBSessionRetrievedPayloadMutation .cxx_destruct]
+ -[SUIBSessionRetrievedPayloadMutation errorDescription]
+ -[SUIBSessionRetrievedPayloadMutation init]
+ -[SUIBSessionRetrievedPayloadMutation messages]
+ -[SUIBSessionRetrievedPayloadMutation outcome]
+ -[SUIBSessionRetrievedPayloadMutation sessionId]
+ -[SUIBSessionRetrievedPayloadMutation setErrorDescription:]
+ -[SUIBSessionRetrievedPayloadMutation setMessages:]
+ -[SUIBSessionRetrievedPayloadMutation setOutcome:]
+ -[SUIBSessionRetrievedPayloadMutation setSessionId:]
+ -[SUIBSystemTurnInterruptionEndedContext .cxx_destruct]
+ -[SUIBSystemTurnInterruptionEndedContext copyWithZone:]
+ -[SUIBSystemTurnInterruptionEndedContext description]
+ -[SUIBSystemTurnInterruptionEndedContext encodeWithCoder:]
+ -[SUIBSystemTurnInterruptionEndedContext hash]
+ -[SUIBSystemTurnInterruptionEndedContext initWithBuilder:]
+ -[SUIBSystemTurnInterruptionEndedContext initWithCoder:]
+ -[SUIBSystemTurnInterruptionEndedContext init]
+ -[SUIBSystemTurnInterruptionEndedContext isEqual:]
+ -[SUIBSystemTurnInterruptionEndedContext mitigationResultToString:]
+ -[SUIBSystemTurnInterruptionEndedContext mitigationResult]
+ -[SUIBSystemTurnInterruptionEndedContext userTurnID]
+ -[SUIBSystemTurnInterruptionEndedContextMutation .cxx_destruct]
+ -[SUIBSystemTurnInterruptionEndedContextMutation mitigationResult]
+ -[SUIBSystemTurnInterruptionEndedContextMutation setMitigationResult:]
+ -[SUIBSystemTurnInterruptionEndedContextMutation setUserTurnID:]
+ -[SUIBSystemTurnInterruptionEndedContextMutation userTurnID]
+ -[SUIBSystemTurnInterruptionStartedContext .cxx_destruct]
+ -[SUIBSystemTurnInterruptionStartedContext copyWithZone:]
+ -[SUIBSystemTurnInterruptionStartedContext description]
+ -[SUIBSystemTurnInterruptionStartedContext encodeWithCoder:]
+ -[SUIBSystemTurnInterruptionStartedContext hash]
+ -[SUIBSystemTurnInterruptionStartedContext initWithBuilder:]
+ -[SUIBSystemTurnInterruptionStartedContext initWithCoder:]
+ -[SUIBSystemTurnInterruptionStartedContext init]
+ -[SUIBSystemTurnInterruptionStartedContext isEqual:]
+ -[SUIBSystemTurnInterruptionStartedContext userTurnID]
+ -[SUIBSystemTurnInterruptionStartedContextMutation .cxx_destruct]
+ -[SUIBSystemTurnInterruptionStartedContextMutation setUserTurnID:]
+ -[SUIBSystemTurnInterruptionStartedContextMutation userTurnID]
+ -[SUIBUserSpeechPresence .cxx_destruct]
+ -[SUIBUserSpeechPresence copyWithZone:]
+ -[SUIBUserSpeechPresence encodeWithCoder:]
+ -[SUIBUserSpeechPresence hash]
+ -[SUIBUserSpeechPresence initWithCoder:]
+ -[SUIBUserSpeechPresence init]
+ -[SUIBUserSpeechPresence isEqual:]
+ -[SUIBUserSpeechPresence isInvocationUser]
+ -[SUIBUserSpeechPresence isSameUser]
+ -[SUIBUserSpeechPresence setIsInvocationUser:]
+ -[SUIBUserSpeechPresence setIsSameUser:]
+ -[SUIBUserSpeechPresence setUserTurnID:]
+ -[SUIBUserSpeechPresence userTurnID]
+ -[SUIBUserTurnEndedContext .cxx_destruct]
+ -[SUIBUserTurnEndedContext copyWithZone:]
+ -[SUIBUserTurnEndedContext description]
+ -[SUIBUserTurnEndedContext encodeWithCoder:]
+ -[SUIBUserTurnEndedContext hash]
+ -[SUIBUserTurnEndedContext initWithCoder:]
+ -[SUIBUserTurnEndedContext init]
+ -[SUIBUserTurnEndedContext isEqual:]
+ -[SUIBUserTurnEndedContext mitigationResultToString:]
+ -[SUIBUserTurnEndedContext mitigationResult]
+ -[SUIBUserTurnEndedContext setMitigationResult:]
+ -[SUIBUserTurnEndedContext setUserTurnID:]
+ -[SUIBUserTurnEndedContext userTurnID]
+ -[SUIBUserTurnFinalizedContext .cxx_destruct]
+ -[SUIBUserTurnFinalizedContext copyWithZone:]
+ -[SUIBUserTurnFinalizedContext decisionToString:]
+ -[SUIBUserTurnFinalizedContext decision]
+ -[SUIBUserTurnFinalizedContext description]
+ -[SUIBUserTurnFinalizedContext encodeWithCoder:]
+ -[SUIBUserTurnFinalizedContext hash]
+ -[SUIBUserTurnFinalizedContext initWithCoder:]
+ -[SUIBUserTurnFinalizedContext init]
+ -[SUIBUserTurnFinalizedContext isEqual:]
+ -[SUIBUserTurnFinalizedContext setDecision:]
+ -[SUIBUserTurnFinalizedContext setUserTurnID:]
+ -[SUIBUserTurnFinalizedContext userTurnID]
+ OBJC_IVAR_$_SUIBSessionRetrieved._outcome
+ OBJC_IVAR_$_SUIBSessionRetrieved._retrievedPayload
+ OBJC_IVAR_$_SUIBSessionRetrievedMutation._outcome
+ OBJC_IVAR_$_SUIBSessionRetrievedMutation._retrievedPayload
+ OBJC_IVAR_$_SUIBSessionRetrievedPayload._errorDescription
+ OBJC_IVAR_$_SUIBSessionRetrievedPayload._messages
+ OBJC_IVAR_$_SUIBSessionRetrievedPayload._outcome
+ OBJC_IVAR_$_SUIBSessionRetrievedPayload._sessionId
+ OBJC_IVAR_$_SUIBSessionRetrievedPayloadMutation._errorDescription
+ OBJC_IVAR_$_SUIBSessionRetrievedPayloadMutation._messages
+ OBJC_IVAR_$_SUIBSessionRetrievedPayloadMutation._outcome
+ OBJC_IVAR_$_SUIBSessionRetrievedPayloadMutation._sessionId
+ OBJC_IVAR_$_SUIBSystemTurnInterruptionEndedContext._mitigationResult
+ OBJC_IVAR_$_SUIBSystemTurnInterruptionEndedContext._userTurnID
+ OBJC_IVAR_$_SUIBSystemTurnInterruptionEndedContextMutation._mitigationResult
+ OBJC_IVAR_$_SUIBSystemTurnInterruptionEndedContextMutation._userTurnID
+ OBJC_IVAR_$_SUIBSystemTurnInterruptionStartedContext._userTurnID
+ OBJC_IVAR_$_SUIBSystemTurnInterruptionStartedContextMutation._userTurnID
+ OBJC_IVAR_$_SUIBUserSpeechPresence._isInvocationUser
+ OBJC_IVAR_$_SUIBUserSpeechPresence._isSameUser
+ OBJC_IVAR_$_SUIBUserSpeechPresence._userTurnID
+ OBJC_IVAR_$_SUIBUserTurnEndedContext._mitigationResult
+ OBJC_IVAR_$_SUIBUserTurnEndedContext._userTurnID
+ OBJC_IVAR_$_SUIBUserTurnFinalizedContext._decision
+ OBJC_IVAR_$_SUIBUserTurnFinalizedContext._userTurnID
+ _NSStringFromClass
+ _OBJC_CLASS_$_SUIBSessionRetrieved
+ _OBJC_CLASS_$_SUIBSessionRetrievedMutation
+ _OBJC_CLASS_$_SUIBSessionRetrievedPayload
+ _OBJC_CLASS_$_SUIBSessionRetrievedPayloadMutation
+ _OBJC_CLASS_$_SUIBSystemTurnInterruptionEndedContext
+ _OBJC_CLASS_$_SUIBSystemTurnInterruptionEndedContextMutation
+ _OBJC_CLASS_$_SUIBSystemTurnInterruptionStartedContext
+ _OBJC_CLASS_$_SUIBSystemTurnInterruptionStartedContextMutation
+ _OBJC_CLASS_$_SUIBUserSpeechPresence
+ _OBJC_CLASS_$_SUIBUserTurnEndedContext
+ _OBJC_CLASS_$_SUIBUserTurnFinalizedContext
+ _OBJC_CLASS_$__TtC12SiriUIBridge18UIBridgeServiceSRD
+ _OBJC_METACLASS_$_SUIBSessionRetrieved
+ _OBJC_METACLASS_$_SUIBSessionRetrievedMutation
+ _OBJC_METACLASS_$_SUIBSessionRetrievedPayload
+ _OBJC_METACLASS_$_SUIBSessionRetrievedPayloadMutation
+ _OBJC_METACLASS_$_SUIBSystemTurnInterruptionEndedContext
+ _OBJC_METACLASS_$_SUIBSystemTurnInterruptionEndedContextMutation
+ _OBJC_METACLASS_$_SUIBSystemTurnInterruptionStartedContext
+ _OBJC_METACLASS_$_SUIBSystemTurnInterruptionStartedContextMutation
+ _OBJC_METACLASS_$_SUIBUserSpeechPresence
+ _OBJC_METACLASS_$_SUIBUserTurnEndedContext
+ _OBJC_METACLASS_$_SUIBUserTurnFinalizedContext
+ _OBJC_METACLASS_$__TtC12SiriUIBridge18UIBridgeServiceSRD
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
+ _OUTLINED_FUNCTION_114
+ _OUTLINED_FUNCTION_115
+ _OUTLINED_FUNCTION_116
+ _OUTLINED_FUNCTION_117
+ _OUTLINED_FUNCTION_118
+ _OUTLINED_FUNCTION_119
+ _OUTLINED_FUNCTION_120
+ _OUTLINED_FUNCTION_121
+ _OUTLINED_FUNCTION_122
+ _OUTLINED_FUNCTION_123
+ _OUTLINED_FUNCTION_124
+ _OUTLINED_FUNCTION_125
+ _OUTLINED_FUNCTION_126
+ _OUTLINED_FUNCTION_127
+ _OUTLINED_FUNCTION_128
+ _OUTLINED_FUNCTION_129
+ _OUTLINED_FUNCTION_130
+ _OUTLINED_FUNCTION_131
+ _OUTLINED_FUNCTION_132
+ _OUTLINED_FUNCTION_133
+ _OUTLINED_FUNCTION_134
+ _OUTLINED_FUNCTION_135
+ _OUTLINED_FUNCTION_136
+ _OUTLINED_FUNCTION_137
+ _OUTLINED_FUNCTION_138
+ _OUTLINED_FUNCTION_139
+ _OUTLINED_FUNCTION_140
+ _OUTLINED_FUNCTION_141
+ _OUTLINED_FUNCTION_142
+ _OUTLINED_FUNCTION_59
+ _OUTLINED_FUNCTION_60
+ _OUTLINED_FUNCTION_61
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_63
+ _OUTLINED_FUNCTION_64
+ _OUTLINED_FUNCTION_65
+ _OUTLINED_FUNCTION_66
+ _OUTLINED_FUNCTION_67
+ _OUTLINED_FUNCTION_68
+ _OUTLINED_FUNCTION_69
+ _OUTLINED_FUNCTION_70
+ _OUTLINED_FUNCTION_71
+ _OUTLINED_FUNCTION_72
+ _OUTLINED_FUNCTION_73
+ _OUTLINED_FUNCTION_74
+ _OUTLINED_FUNCTION_75
+ _OUTLINED_FUNCTION_76
+ _OUTLINED_FUNCTION_77
+ _OUTLINED_FUNCTION_78
+ _OUTLINED_FUNCTION_79
+ _OUTLINED_FUNCTION_80
+ _OUTLINED_FUNCTION_81
+ _OUTLINED_FUNCTION_82
+ _OUTLINED_FUNCTION_83
+ _OUTLINED_FUNCTION_84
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
+ _PROTOCOLS__TtC12SiriUIBridge18UIBridgeServiceSRD.68
+ _PROTOCOLS__TtC12SiriUIBridge26UIBridgeConnectionListener.12
+ __DATA__TtC12SiriUIBridge18UIBridgeServiceSRD
+ __DATA__TtC12SiriUIBridge24ProgressUpdateTranslator
+ __INSTANCE_METHODS__TtC12SiriUIBridge18UIBridgeServiceSRD
+ __IVARS__TtC12SiriUIBridge18UIBridgeServiceSRD
+ __METACLASS_DATA__TtC12SiriUIBridge18UIBridgeServiceSRD
+ __METACLASS_DATA__TtC12SiriUIBridge24ProgressUpdateTranslator
+ __OBJC_$_CLASS_METHODS_SUIBSessionRetrieved
+ __OBJC_$_CLASS_METHODS_SUIBSessionRetrievedPayload
+ __OBJC_$_CLASS_METHODS_SUIBSystemTurnInterruptionEndedContext
+ __OBJC_$_CLASS_METHODS_SUIBSystemTurnInterruptionStartedContext
+ __OBJC_$_CLASS_METHODS_SUIBUserSpeechPresence
+ __OBJC_$_CLASS_METHODS_SUIBUserTurnEndedContext
+ __OBJC_$_CLASS_METHODS_SUIBUserTurnFinalizedContext
+ __OBJC_$_CLASS_PROP_LIST_SUIBSessionRetrieved
+ __OBJC_$_CLASS_PROP_LIST_SUIBSessionRetrievedPayload
+ __OBJC_$_CLASS_PROP_LIST_SUIBSystemTurnInterruptionEndedContext
+ __OBJC_$_CLASS_PROP_LIST_SUIBSystemTurnInterruptionStartedContext
+ __OBJC_$_CLASS_PROP_LIST_SUIBUserSpeechPresence
+ __OBJC_$_CLASS_PROP_LIST_SUIBUserTurnEndedContext
+ __OBJC_$_CLASS_PROP_LIST_SUIBUserTurnFinalizedContext
+ __OBJC_$_INSTANCE_METHODS_SUIBSessionRetrieved
+ __OBJC_$_INSTANCE_METHODS_SUIBSessionRetrievedMutation
+ __OBJC_$_INSTANCE_METHODS_SUIBSessionRetrievedPayload
+ __OBJC_$_INSTANCE_METHODS_SUIBSessionRetrievedPayloadMutation
+ __OBJC_$_INSTANCE_METHODS_SUIBSystemTurnInterruptionEndedContext
+ __OBJC_$_INSTANCE_METHODS_SUIBSystemTurnInterruptionEndedContextMutation
+ __OBJC_$_INSTANCE_METHODS_SUIBSystemTurnInterruptionStartedContext
+ __OBJC_$_INSTANCE_METHODS_SUIBSystemTurnInterruptionStartedContextMutation
+ __OBJC_$_INSTANCE_METHODS_SUIBUserSpeechPresence
+ __OBJC_$_INSTANCE_METHODS_SUIBUserTurnEndedContext
+ __OBJC_$_INSTANCE_METHODS_SUIBUserTurnFinalizedContext
+ __OBJC_$_INSTANCE_VARIABLES_SUIBSessionRetrieved
+ __OBJC_$_INSTANCE_VARIABLES_SUIBSessionRetrievedMutation
+ __OBJC_$_INSTANCE_VARIABLES_SUIBSessionRetrievedPayload
+ __OBJC_$_INSTANCE_VARIABLES_SUIBSessionRetrievedPayloadMutation
+ __OBJC_$_INSTANCE_VARIABLES_SUIBSystemTurnInterruptionEndedContext
+ __OBJC_$_INSTANCE_VARIABLES_SUIBSystemTurnInterruptionEndedContextMutation
+ __OBJC_$_INSTANCE_VARIABLES_SUIBSystemTurnInterruptionStartedContext
+ __OBJC_$_INSTANCE_VARIABLES_SUIBSystemTurnInterruptionStartedContextMutation
+ __OBJC_$_INSTANCE_VARIABLES_SUIBUserSpeechPresence
+ __OBJC_$_INSTANCE_VARIABLES_SUIBUserTurnEndedContext
+ __OBJC_$_INSTANCE_VARIABLES_SUIBUserTurnFinalizedContext
+ __OBJC_$_PROP_LIST_SUIBSessionRetrieved
+ __OBJC_$_PROP_LIST_SUIBSessionRetrievedMutation
+ __OBJC_$_PROP_LIST_SUIBSessionRetrievedPayload
+ __OBJC_$_PROP_LIST_SUIBSessionRetrievedPayloadMutation
+ __OBJC_$_PROP_LIST_SUIBSystemTurnInterruptionEndedContext
+ __OBJC_$_PROP_LIST_SUIBSystemTurnInterruptionEndedContextMutation
+ __OBJC_$_PROP_LIST_SUIBSystemTurnInterruptionStartedContext
+ __OBJC_$_PROP_LIST_SUIBSystemTurnInterruptionStartedContextMutation
+ __OBJC_$_PROP_LIST_SUIBUserSpeechPresence
+ __OBJC_$_PROP_LIST_SUIBUserTurnEndedContext
+ __OBJC_$_PROP_LIST_SUIBUserTurnFinalizedContext
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCopying
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCopying
+ __OBJC_CLASS_PROTOCOLS_$_SUIBSessionRetrieved
+ __OBJC_CLASS_PROTOCOLS_$_SUIBSessionRetrievedPayload
+ __OBJC_CLASS_PROTOCOLS_$_SUIBSystemTurnInterruptionEndedContext
+ __OBJC_CLASS_PROTOCOLS_$_SUIBSystemTurnInterruptionStartedContext
+ __OBJC_CLASS_PROTOCOLS_$_SUIBUserSpeechPresence
+ __OBJC_CLASS_PROTOCOLS_$_SUIBUserTurnEndedContext
+ __OBJC_CLASS_PROTOCOLS_$_SUIBUserTurnFinalizedContext
+ __OBJC_CLASS_RO_$_SUIBSessionRetrieved
+ __OBJC_CLASS_RO_$_SUIBSessionRetrievedMutation
+ __OBJC_CLASS_RO_$_SUIBSessionRetrievedPayload
+ __OBJC_CLASS_RO_$_SUIBSessionRetrievedPayloadMutation
+ __OBJC_CLASS_RO_$_SUIBSystemTurnInterruptionEndedContext
+ __OBJC_CLASS_RO_$_SUIBSystemTurnInterruptionEndedContextMutation
+ __OBJC_CLASS_RO_$_SUIBSystemTurnInterruptionStartedContext
+ __OBJC_CLASS_RO_$_SUIBSystemTurnInterruptionStartedContextMutation
+ __OBJC_CLASS_RO_$_SUIBUserSpeechPresence
+ __OBJC_CLASS_RO_$_SUIBUserTurnEndedContext
+ __OBJC_CLASS_RO_$_SUIBUserTurnFinalizedContext
+ __OBJC_LABEL_PROTOCOL_$_NSCopying
+ __OBJC_METACLASS_RO_$_SUIBSessionRetrieved
+ __OBJC_METACLASS_RO_$_SUIBSessionRetrievedMutation
+ __OBJC_METACLASS_RO_$_SUIBSessionRetrievedPayload
+ __OBJC_METACLASS_RO_$_SUIBSessionRetrievedPayloadMutation
+ __OBJC_METACLASS_RO_$_SUIBSystemTurnInterruptionEndedContext
+ __OBJC_METACLASS_RO_$_SUIBSystemTurnInterruptionEndedContextMutation
+ __OBJC_METACLASS_RO_$_SUIBSystemTurnInterruptionStartedContext
+ __OBJC_METACLASS_RO_$_SUIBSystemTurnInterruptionStartedContextMutation
+ __OBJC_METACLASS_RO_$_SUIBUserSpeechPresence
+ __OBJC_METACLASS_RO_$_SUIBUserTurnEndedContext
+ __OBJC_METACLASS_RO_$_SUIBUserTurnFinalizedContext
+ __OBJC_PROTOCOL_$_NSCopying
+ __PROTOCOLS__TtC12SiriUIBridge18UIBridgeServiceSRD
+ __PROTOCOL_INSTANCE_METHODS_OPT__TtP12SiriUIBridge38UIBridgeServiceDelegateWrapperProtocol_
+ __PROTOCOL_INSTANCE_METHODS__TtP12SiriUIBridge38UIBridgeServiceDelegateWrapperProtocol_
+ __PROTOCOL_METHOD_TYPES__TtP12SiriUIBridge38UIBridgeServiceDelegateWrapperProtocol_
+ ___46-[SUIBSystemTurnInterruptionEndedContext init]_block_invoke
+ ___48-[SUIBSystemTurnInterruptionStartedContext init]_block_invoke
+ ___56-[SUIBSystemTurnInterruptionEndedContext initWithCoder:]_block_invoke
+ ___58-[SUIBSystemTurnInterruptionStartedContext initWithCoder:]_block_invoke
+ ___NSArray0__struct
+ ___block_descriptor_32_e56_v16?0"SUIBSystemTurnInterruptionEndedContextMutation"8l
+ ___block_descriptor_32_e58_v16?0"SUIBSystemTurnInterruptionStartedContextMutation"8l
+ ___block_descriptor_40_e8_32s_e58_v16?0"SUIBSystemTurnInterruptionStartedContextMutation"8l
+ ___block_descriptor_48_e8_32s_e56_v16?0"SUIBSystemTurnInterruptionEndedContextMutation"8l
+ ___swift_memcpy0_1
+ ___swift_noop_void_return
+ _free
+ _objc_msgSend$UUIDString
+ _objc_msgSend$_setQueue:
+ _objc_msgSend$allocWithZone:
+ _objc_msgSend$connectionInterrupted
+ _objc_msgSend$connectionInvalidated
+ _objc_msgSend$count
+ _objc_msgSend$decision
+ _objc_msgSend$decisionToString:
+ _objc_msgSend$decodeBoolForKey:
+ _objc_msgSend$decodeIntegerForKey:
+ _objc_msgSend$decodeObjectOfClasses:forKey:
+ _objc_msgSend$encodeBool:forKey:
+ _objc_msgSend$encodeInteger:forKey:
+ _objc_msgSend$errorDescription
+ _objc_msgSend$extendRequestTimeoutBy:forRequestID:
+ _objc_msgSend$floatForKey:
+ _objc_msgSend$hash
+ _objc_msgSend$init
+ _objc_msgSend$initWithArray:
+ _objc_msgSend$initWithDelegate:
+ _objc_msgSend$initWithDelegate:delegateQueue:
+ _objc_msgSend$initWithMachServiceName:
+ _objc_msgSend$initWithMachServiceName:options:
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$interfaceWithProtocol:
+ _objc_msgSend$invalidate
+ _objc_msgSend$isEqual:
+ _objc_msgSend$isInvocationUser
+ _objc_msgSend$isSameUser
+ _objc_msgSend$messages
+ _objc_msgSend$mitigationResult
+ _objc_msgSend$mitigationResultToString:
+ _objc_msgSend$notifyClientWithBlock:
+ _objc_msgSend$notifySpeechDetectedIsUndirected
+ _objc_msgSend$notifyTypingStartedWith:
+ _objc_msgSend$numberWithBool:
+ _objc_msgSend$objectForKey:
+ _objc_msgSend$outcome
+ _objc_msgSend$preheat
+ _objc_msgSend$processIdentifier
+ _objc_msgSend$remoteObjectProxy
+ _objc_msgSend$resume
+ _objc_msgSend$resumeConnectionWithBridgeProxy:
+ _objc_msgSend$retrievedPayload
+ _objc_msgSend$sessionId
+ _objc_msgSend$setClasses:forSelector:argumentIndex:ofReply:
+ _objc_msgSend$setDecision:
+ _objc_msgSend$setDelegate:
+ _objc_msgSend$setExportedInterface:
+ _objc_msgSend$setExportedObject:
+ _objc_msgSend$setInterruptionHandler:
+ _objc_msgSend$setInvalidationHandler:
+ _objc_msgSend$setIsInvocationUser:
+ _objc_msgSend$setIsSameUser:
+ _objc_msgSend$setMitigationResult:
+ _objc_msgSend$setRemoteObjectInterface:
+ _objc_msgSend$setUserTurnID:
+ _objc_msgSend$setWithObjects:
+ _objc_msgSend$siriDismissed
+ _objc_msgSend$siriPrompted
+ _objc_msgSend$siriWillPrompt
+ _objc_msgSend$startAttendingWithReason:deviceId:
+ _objc_msgSend$stopAttendingForReason:
+ _objc_msgSend$uiBridgeServiceDetectedSiriDirectedSpeech
+ _objc_msgSend$uiBridgeServiceDetectedSpeechStart
+ _objc_msgSend$uiBridgeServiceDetectedSpeechStart:
+ _objc_msgSend$uiBridgeServiceDidDetectLanguageMismatch:
+ _objc_msgSend$uiBridgeServiceDidDetectUserSpeechWithContext:
+ _objc_msgSend$uiBridgeServiceDidEndSystemTurnInterruptionWithContext:
+ _objc_msgSend$uiBridgeServiceDidEndUserTurnWithContext:
+ _objc_msgSend$uiBridgeServiceDidFinalizeUserTurnWithContext:
+ _objc_msgSend$uiBridgeServiceDidReceiveTasks:
+ _objc_msgSend$uiBridgeServiceDidStartAttending
+ _objc_msgSend$uiBridgeServiceDidStartAttendingWithRootRequestId:
+ _objc_msgSend$uiBridgeServiceDidStartSystemTurnInterruptionWithContext:
+ _objc_msgSend$uiBridgeServiceDidStopAttendingUnexpectedlyWithReason:
+ _objc_msgSend$uiBridgeServiceReceivedNLRoutingDecision:
+ _objc_msgSend$uiBridgeServiceReceivedRequestProgress:
+ _objc_msgSend$uiBridgeServiceReceivedSessionRetrieved:
+ _objc_msgSend$uiBridgeServiceReceivedShowAssetsDownloadPrompt
+ _objc_msgSend$uiBridgeServiceReceivedSiriResponse:
+ _objc_msgSend$uiBridgeServiceReceivedSpeechMitigationResult:
+ _objc_msgSend$uiBridgeServiceTaskDidCancel:
+ _objc_msgSend$uiBridgeServiceTaskDidEnd:
+ _objc_msgSend$uiBridgeServiceWillStartAttending
+ _objc_msgSend$userTurnID
+ _objc_msgSend$valueForEntitlement:
+ _objc_opt_isKindOfClass
+ _swift_coroFrameAlloc
+ _swift_endAccess
+ _symbolic So20SUIBSessionRetrievedC
+ _symbolic So20SUIBSessionRetrievedCm
+ _symbolic So22SUIBUserSpeechPresenceC
+ _symbolic So22SUIBUserSpeechPresenceCm
+ _symbolic So24SUIBUserTurnEndedContextC
+ _symbolic So24SUIBUserTurnEndedContextCm
+ _symbolic So27SUIBSessionRetrievedPayloadCm
+ _symbolic So28SUIBUserTurnFinalizedContextC
+ _symbolic So28SUIBUserTurnFinalizedContextCm
+ _symbolic So38SUIBSystemTurnInterruptionEndedContextC
+ _symbolic So38SUIBSystemTurnInterruptionEndedContextCm
+ _symbolic So40SUIBSystemTurnInterruptionStartedContextC
+ _symbolic So40SUIBSystemTurnInterruptionStartedContextCm
+ _symbolic _____ 12SiriUIBridge0B10ServiceSRDC
+ _symbolic _____ 12SiriUIBridge24ProgressUpdateTranslatorC
+ _symbolic _____ 12SiriUIBridge6LoggerO
+ _symbolic _____SgXw 12SiriUIBridge0B10ServiceSRDC
+ _symbolic _____SgXwz_Xx 12SiriUIBridge0B10ServiceSRDC
+ _symbolic _____Xo 12SiriUIBridge0B10ServiceSRDC
+ _symbolic ______pSgXw 12SiriUIBridge0B30ServiceDelegateWrapperProtocolP
+ _symbolic ______pSgXw So27SUIBUIBridgeServiceProtocolP
+ block_copy_helper.105
+ block_copy_helper.111
+ block_copy_helper.117
+ block_copy_helper.123
+ block_copy_helper.128
+ block_copy_helper.129
+ block_copy_helper.135
+ block_copy_helper.139
+ block_copy_helper.141
+ block_copy_helper.147
+ block_copy_helper.150
+ block_copy_helper.153
+ block_copy_helper.159
+ block_copy_helper.161
+ block_copy_helper.165
+ block_copy_helper.171
+ block_copy_helper.177
+ block_copy_helper.180
+ block_copy_helper.183
+ block_copy_helper.189
+ block_copy_helper.191
+ block_copy_helper.195
+ block_copy_helper.201
+ block_copy_helper.210
+ block_copy_helper.218
+ block_copy_helper.37
+ block_copy_helper.38
+ block_copy_helper.43
+ block_copy_helper.49
+ block_copy_helper.61
+ block_copy_helper.79
+ block_copy_helper.8
+ block_copy_helper.81
+ block_copy_helper.93
+ block_copy_helper.98
+ block_copy_helper.99
+ block_descriptor.10
+ block_descriptor.100
+ block_descriptor.101
+ block_descriptor.107
+ block_descriptor.113
+ block_descriptor.119
+ block_descriptor.125
+ block_descriptor.130
+ block_descriptor.131
+ block_descriptor.137
+ block_descriptor.141
+ block_descriptor.143
+ block_descriptor.149
+ block_descriptor.152
+ block_descriptor.155
+ block_descriptor.161
+ block_descriptor.163
+ block_descriptor.167
+ block_descriptor.173
+ block_descriptor.179
+ block_descriptor.182
+ block_descriptor.185
+ block_descriptor.191
+ block_descriptor.193
+ block_descriptor.197
+ block_descriptor.203
+ block_descriptor.212
+ block_descriptor.220
+ block_descriptor.39
+ block_descriptor.40
+ block_descriptor.45
+ block_descriptor.51
+ block_descriptor.63
+ block_descriptor.81
+ block_descriptor.83
+ block_descriptor.95
+ block_destroy_helper.100
+ block_destroy_helper.106
+ block_destroy_helper.112
+ block_destroy_helper.118
+ block_destroy_helper.124
+ block_destroy_helper.129
+ block_destroy_helper.130
+ block_destroy_helper.136
+ block_destroy_helper.140
+ block_destroy_helper.142
+ block_destroy_helper.148
+ block_destroy_helper.151
+ block_destroy_helper.154
+ block_destroy_helper.160
+ block_destroy_helper.162
+ block_destroy_helper.166
+ block_destroy_helper.172
+ block_destroy_helper.178
+ block_destroy_helper.181
+ block_destroy_helper.184
+ block_destroy_helper.190
+ block_destroy_helper.192
+ block_destroy_helper.196
+ block_destroy_helper.202
+ block_destroy_helper.211
+ block_destroy_helper.219
+ block_destroy_helper.38
+ block_destroy_helper.39
+ block_destroy_helper.44
+ block_destroy_helper.50
+ block_destroy_helper.62
+ block_destroy_helper.80
+ block_destroy_helper.82
+ block_destroy_helper.9
+ block_destroy_helper.94
+ block_destroy_helper.99
+ objectdestroy.43Tm
- _OBJC_CLASS_$__TtC12SiriUIBridge15UIBridgeService
- _OBJC_METACLASS_$__TtC12SiriUIBridge15UIBridgeService
- _PROTOCOLS__TtC12SiriUIBridge15UIBridgeService.32
- _PROTOCOLS__TtC12SiriUIBridge26UIBridgeConnectionListener.2
- __DATA__TtC12SiriUIBridge15UIBridgeService
- __INSTANCE_METHODS__TtC12SiriUIBridge15UIBridgeService
- __IVARS__TtC12SiriUIBridge15UIBridgeService
- __METACLASS_DATA__TtC12SiriUIBridge15UIBridgeService
- __PROTOCOLS__TtC12SiriUIBridge15UIBridgeService
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_SiriUIBridge
- _symbolic _____ 12SiriUIBridge0B7ServiceC
- _symbolic _____SgXw 12SiriUIBridge0B7ServiceC
- _symbolic _____SgXwz_Xx 12SiriUIBridge0B7ServiceC
- _symbolic _____Xo 12SiriUIBridge0B7ServiceC
- block_copy_helper.103
- block_copy_helper.109
- block_copy_helper.114
- block_copy_helper.115
- block_copy_helper.125
- block_copy_helper.136
- block_copy_helper.142
- block_copy_helper.144
- block_copy_helper.148
- block_copy_helper.152
- block_copy_helper.154
- block_copy_helper.160
- block_copy_helper.166
- block_copy_helper.178
- block_copy_helper.184
- block_copy_helper.190
- block_copy_helper.196
- block_copy_helper.244
- block_copy_helper.25
- block_copy_helper.91
- block_copy_helper.95
- block_descriptor.105
- block_descriptor.111
- block_descriptor.116
- block_descriptor.117
- block_descriptor.127
- block_descriptor.138
- block_descriptor.144
- block_descriptor.146
- block_descriptor.150
- block_descriptor.154
- block_descriptor.156
- block_descriptor.162
- block_descriptor.168
- block_descriptor.180
- block_descriptor.186
- block_descriptor.192
- block_descriptor.198
- block_descriptor.246
- block_descriptor.27
- block_descriptor.93
- block_descriptor.97
- block_destroy_helper.104
- block_destroy_helper.110
- block_destroy_helper.115
- block_destroy_helper.116
- block_destroy_helper.126
- block_destroy_helper.137
- block_destroy_helper.143
- block_destroy_helper.145
- block_destroy_helper.149
- block_destroy_helper.153
- block_destroy_helper.155
- block_destroy_helper.161
- block_destroy_helper.167
- block_destroy_helper.179
- block_destroy_helper.185
- block_destroy_helper.191
- block_destroy_helper.197
- block_destroy_helper.245
- block_destroy_helper.26
- block_destroy_helper.92
- block_destroy_helper.96
- objectdestroy.32Tm

```
