## StatusKit

> `/System/Library/PrivateFrameworks/StatusKit.framework/Versions/A/StatusKit`

```diff

-116.400.11.0.0
-  __TEXT.__text: 0x1c6ac
-  __TEXT.__auth_stubs: 0x340
-  __TEXT.__objc_methlist: 0x1a18
-  __TEXT.__const: 0xa8
-  __TEXT.__gcc_except_tab: 0xbec
-  __TEXT.__oslogstring: 0x3f4a
-  __TEXT.__cstring: 0xffa
-  __TEXT.__unwind_info: 0x880
-  __TEXT.__objc_classname: 0x3c2
-  __TEXT.__objc_methname: 0x3f4d
-  __TEXT.__objc_methtype: 0xc1d
-  __TEXT.__objc_stubs: 0x1f80
-  __DATA_CONST.__got: 0x140
-  __DATA_CONST.__const: 0xb8
-  __DATA_CONST.__objc_classlist: 0xb8
+116.500.152.0.0
+  __TEXT.__text: 0x235d0
+  __TEXT.__auth_stubs: 0x4e0
+  __TEXT.__objc_methlist: 0x1ff8
+  __TEXT.__const: 0x192
+  __TEXT.__gcc_except_tab: 0xec0
+  __TEXT.__oslogstring: 0x4aef
+  __TEXT.__cstring: 0x1814
+  __TEXT.__swift5_typeref: 0x30
+  __TEXT.__constg_swiftt: 0x7c
+  __TEXT.__swift5_reflstr: 0x22
+  __TEXT.__swift5_fieldmd: 0x50
+  __TEXT.__swift5_proto: 0x8
+  __TEXT.__swift5_types: 0x8
+  __TEXT.__unwind_info: 0xb40
+  __TEXT.__objc_classname: 0x483
+  __TEXT.__objc_methname: 0x4ee3
+  __TEXT.__objc_methtype: 0x1019
+  __TEXT.__objc_stubs: 0x26e0
+  __DATA_CONST.__got: 0x198
+  __DATA_CONST.__const: 0x128
+  __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_catlist: 0x8
-  __DATA_CONST.__objc_protolist: 0x68
+  __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xbb8
+  __DATA_CONST.__objc_selrefs: 0xe68
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0xb8
-  __DATA_CONST.__objc_arraydata: 0x68
-  __AUTH_CONST.__auth_got: 0x1b0
-  __AUTH_CONST.__const: 0xa40
-  __AUTH_CONST.__cfstring: 0xc00
-  __AUTH_CONST.__objc_const: 0x2790
-  __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0x15c
-  __DATA.__data: 0x4e0
-  __DATA_DIRTY.__objc_data: 0x6e0
-  __DATA_DIRTY.__bss: 0x110
+  __DATA_CONST.__objc_superrefs: 0xd8
+  __DATA_CONST.__objc_arraydata: 0xc0
+  __AUTH_CONST.__auth_got: 0x280
+  __AUTH_CONST.__auth_ptr: 0x30
+  __AUTH_CONST.__const: 0xbb0
+  __AUTH_CONST.__cfstring: 0x1060
+  __AUTH_CONST.__objc_const: 0x3168
+  __AUTH_CONST.__objc_dictobj: 0x28
+  __AUTH_CONST.__objc_arrayobj: 0x18
+  __AUTH.__objc_data: 0x208
+  __AUTH.__data: 0xb8
+  __DATA.__objc_ivar: 0x1c4
+  __DATA.__data: 0x558
+  __DATA.__common: 0x8
+  __DATA.__bss: 0x120
+  __DATA_DIRTY.__objc_data: 0x780
+  __DATA_DIRTY.__bss: 0x120
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/IDS.framework/Versions/A/IDS
   - /System/Library/PrivateFrameworks/IDSFoundation.framework/Versions/A/IDSFoundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E4A305FA-9073-3619-B141-089A0C3EF898
-  Functions: 739
-  Symbols:   1628
+  - /usr/lib/swift/libswiftCompression.dylib
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftOSLog.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: A6EF1EAB-0C40-3DC9-B753-E76F8FC5DC85
+  Functions: 934
+  Symbols:   2098
   CStrings:  0
 
Symbols:
+ +[SKFeatureFlagProvider logger]
+ +[SKFeatureFlagProvider logger].cold.1
+ +[SKPresence clientIdentifierPrefixByCodeSigningIdentifier]
+ +[SKPresence clientIdentifierPrefixForServiceIdentifier:]
+ +[SKPresence clientPrefixedPresenceIdentifierForPresenceIdentifier:serviceIdentifier:]
+ +[SKPresenceChannel logger]
+ +[SKPresenceChannel logger].cold.1
+ +[SKPresenceChannel supportsSecureCoding]
+ +[SKPresenceServerRoutablePayload logger]
+ +[SKPresenceServerRoutablePayload logger].cold.1
+ +[SKPresenceServerRoutablePayload supportsSecureCoding]
+ +[SKPresenceValidationToken supportsSecureCoding]
+ +[SKStatusSubscriptionValidationTokenResult supportsSecureCoding]
+ -[NSString(StatusKitAgent) clientIdentifierPrefixFromPresenceIdentifier]
+ -[SKFeatureFlagProvider isFeatureEnabled:]
+ -[SKFeatureFlagProvider isFeatureEnabled:].cold.1
+ -[SKPresence activeChannel]
+ -[SKPresence assertPresenceOnChannel:withPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:]
+ -[SKPresence assertPresenceOnChannel:withPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:].cold.1
+ -[SKPresence assertPresenceWithPresencePayload:persistentPayload:assertionOptions:completion:]
+ -[SKPresence assertPresenceWithPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:]
+ -[SKPresence createChannelWithCompletion:]
+ -[SKPresence devicesChangedForPresenceIdentifier:presentDevices:persistentDevices:completion:]
+ -[SKPresence donateTrustedHandle:completion:]
+ -[SKPresence donateTrustedHandles:completion:]
+ -[SKPresence featureFlagProvider]
+ -[SKPresence initWithPresenceIdentifier:options:listenerEndpoint:featureFlagProvider:]
+ -[SKPresence initWithPresenceIdentifier:options:listenerEndpoint:featureFlagProvider:].cold.1
+ -[SKPresence initWithPresenceIdentifier:options:listenerEndpoint:featureFlagProvider:].cold.2
+ -[SKPresence isActive]
+ -[SKPresence lastDaemonReconnectionTime]
+ -[SKPresence listenerEndpoint]
+ -[SKPresence persistentDevices]
+ -[SKPresence persistentPayload]
+ -[SKPresence presencePayload]
+ -[SKPresence retainTransientSubscriptionAssertionOnChannel:completion:]
+ -[SKPresence retainTransientSubscriptionAssertionOnChannel:completion:].cold.1
+ -[SKPresence rollToChannel:completion:]
+ -[SKPresence rollToChannel:completion:].cold.1
+ -[SKPresence setActiveChannel:]
+ -[SKPresence setFeatureFlagProvider:]
+ -[SKPresence setFilterOverride:completion:]
+ -[SKPresence setLastDaemonReconnectionTime:]
+ -[SKPresence setListenerEndpoint:]
+ -[SKPresence setPersistentPayload:]
+ -[SKPresence setPersistentPayload:completion:]
+ -[SKPresence setPersistentPayloadOnChannel:payload:completion:]
+ -[SKPresence setPresencePayload:]
+ -[SKPresence validateToken:completion:]
+ -[SKPresence validationToken]
+ -[SKPresenceChannel .cxx_destruct]
+ -[SKPresenceChannel cachedDateCreated]
+ -[SKPresenceChannel copyWithZone:]
+ -[SKPresenceChannel data]
+ -[SKPresenceChannel dateCreated]
+ -[SKPresenceChannel dateCreated].cold.1
+ -[SKPresenceChannel dateCreated].cold.2
+ -[SKPresenceChannel dateCreated].cold.3
+ -[SKPresenceChannel description]
+ -[SKPresenceChannel encodeWithCoder:]
+ -[SKPresenceChannel hash]
+ -[SKPresenceChannel initWithCoder:]
+ -[SKPresenceChannel initWithData:]
+ -[SKPresenceChannel isEqual:]
+ -[SKPresenceChannel setCachedDateCreated:]
+ -[SKPresenceDaemonConnection initWithPresenceDaemonDelegate:connectionDelegate:listenerEndpoint:]
+ -[SKPresenceDaemonConnection listenerEndpoint]
+ -[SKPresenceDaemonConnection setListenerEndpoint:]
+ -[SKPresencePayload initWithData:priority:]
+ -[SKPresencePayload initWithData:priority:ttlSeconds:]
+ -[SKPresencePayload priority]
+ -[SKPresencePayload ttlSeconds]
+ -[SKPresencePayload(DictionaryPayloads) initWithDictionary:priority:]
+ -[SKPresencePayload(DictionaryPayloads) initWithDictionary:priority:ttlSeconds:]
+ -[SKPresencePayload(DictionaryPayloads) initWithDictionary:priority:ttlSeconds:].cold.1
+ -[SKPresenceServerRoutablePayload .cxx_destruct]
+ -[SKPresenceServerRoutablePayload description]
+ -[SKPresenceServerRoutablePayload encodeWithCoder:]
+ -[SKPresenceServerRoutablePayload hash]
+ -[SKPresenceServerRoutablePayload initWithCoder:]
+ -[SKPresenceServerRoutablePayload initWithData:routingUUID:payloadKeyData:]
+ -[SKPresenceServerRoutablePayload isEqual:]
+ -[SKPresenceServerRoutablePayload payloadData]
+ -[SKPresenceServerRoutablePayload payloadKeyData]
+ -[SKPresenceServerRoutablePayload routingUUID]
+ -[SKPresenceValidationToken .cxx_destruct]
+ -[SKPresenceValidationToken channelIdentifierToken]
+ -[SKPresenceValidationToken copyWithZone:]
+ -[SKPresenceValidationToken description]
+ -[SKPresenceValidationToken encodeWithCoder:]
+ -[SKPresenceValidationToken hash]
+ -[SKPresenceValidationToken initWithChannelIdentifierToken:serverTime:]
+ -[SKPresenceValidationToken initWithChannelIdentifierToken:serverTime:version:]
+ -[SKPresenceValidationToken initWithCoder:]
+ -[SKPresenceValidationToken isEqual:]
+ -[SKPresenceValidationToken isEqualToPresenceValidationToken:]
+ -[SKPresenceValidationToken serverTime]
+ -[SKPresenceValidationToken version]
+ -[SKPresentDevice initWithHandle:deviceIdentifier:deviceTokenURI:payload:assertionTime:serverOriginatedTime:selfHandle:selfDevice:isPresent:sequenceNumber:]
+ -[SKPresentDevice initWithHandle:deviceIdentifier:deviceTokenURI:payload:assertionTime:serverOriginatedTime:selfHandle:selfDevice:isPresent:sequenceNumber:].cold.1
+ -[SKPresentDevice initWithHandle:deviceIdentifier:deviceTokenURI:payload:assertionTime:serverOriginatedTime:selfHandle:selfDevice:isPresent:sequenceNumber:].cold.2
+ -[SKPresentDevice initWithHandle:deviceIdentifier:deviceTokenURI:payload:assertionTime:serverOriginatedTime:selfHandle:selfDevice:isPresent:sequenceNumber:].cold.3
+ -[SKPresentDevice isPresent]
+ -[SKPresentDevice sequenceNumber]
+ -[SKPresentDevice serverOriginatedTime]
+ -[SKPresentDevice setSequenceNumber:]
+ -[SKStatusPublishingDaemonConnection initWithPublishingDaemonDelegate:connectionDelegate:listenerEndpoint:]
+ -[SKStatusPublishingDaemonConnection listenerEndpoint]
+ -[SKStatusPublishingDaemonConnection setListenerEndpoint:]
+ -[SKStatusPublishingService initWithStatusTypeIdentifier:listenerEndpoint:]
+ -[SKStatusPublishingService listenerEndpoint]
+ -[SKStatusPublishingService setListenerEndpoint:]
+ -[SKStatusSubscriptionDaemonConnection initWithSubscriptionDaemonDelegate:connectionDelegate:listenerEndpoint:]
+ -[SKStatusSubscriptionDaemonConnection listenerEndpoint]
+ -[SKStatusSubscriptionDaemonConnection setListenerEndpoint:]
+ -[SKStatusSubscriptionService initWithStatusTypeIdentifier:listenerEndpoint:]
+ -[SKStatusSubscriptionService listenerEndpoint]
+ -[SKStatusSubscriptionService setListenerEndpoint:]
+ -[SKStatusSubscriptionValidationTokenResult encodeWithCoder:]
+ -[SKStatusSubscriptionValidationTokenResult initInvalidWithUnmatchedField:isExpectedFailure:]
+ -[SKStatusSubscriptionValidationTokenResult initUnknown]
+ -[SKStatusSubscriptionValidationTokenResult initValid]
+ -[SKStatusSubscriptionValidationTokenResult initWithCoder:]
+ -[SKStatusSubscriptionValidationTokenResult isExpectedFailure]
+ -[SKStatusSubscriptionValidationTokenResult unmatchedField]
+ -[SKStatusSubscriptionValidationTokenResult validity]
+ GCC_except_table103
+ GCC_except_table12
+ GCC_except_table121
+ GCC_except_table139
+ GCC_except_table14
+ GCC_except_table144
+ GCC_except_table145
+ GCC_except_table150
+ GCC_except_table153
+ GCC_except_table18
+ GCC_except_table2
+ GCC_except_table200
+ GCC_except_table207
+ GCC_except_table21
+ GCC_except_table26
+ GCC_except_table29
+ GCC_except_table32
+ GCC_except_table35
+ GCC_except_table36
+ GCC_except_table40
+ GCC_except_table45
+ GCC_except_table51
+ GCC_except_table55
+ GCC_except_table56
+ GCC_except_table58
+ GCC_except_table63
+ GCC_except_table70
+ GCC_except_table79
+ GCC_except_table81
+ GCC_except_table83
+ GCC_except_table87
+ GCC_except_table9
+ GCC_except_table90
+ GCC_except_table93
+ GCC_except_table96
+ GCC_except_table99
+ OBJC_IVAR_$_SKPresence._activeChannel
+ OBJC_IVAR_$_SKPresence._featureFlagProvider
+ OBJC_IVAR_$_SKPresence._lastDaemonReconnectionTime
+ OBJC_IVAR_$_SKPresence._listenerEndpoint
+ OBJC_IVAR_$_SKPresence._persistentPayload
+ OBJC_IVAR_$_SKPresence._presencePayload
+ OBJC_IVAR_$_SKPresenceChannel._cachedDateCreated
+ OBJC_IVAR_$_SKPresenceChannel._data
+ OBJC_IVAR_$_SKPresenceDaemonConnection._listenerEndpoint
+ OBJC_IVAR_$_SKPresencePayload._priority
+ OBJC_IVAR_$_SKPresencePayload._ttlSeconds
+ OBJC_IVAR_$_SKPresenceServerRoutablePayload._payloadData
+ OBJC_IVAR_$_SKPresenceServerRoutablePayload._payloadKeyData
+ OBJC_IVAR_$_SKPresenceServerRoutablePayload._routingUUID
+ OBJC_IVAR_$_SKPresenceValidationToken._channelIdentifierToken
+ OBJC_IVAR_$_SKPresenceValidationToken._serverTime
+ OBJC_IVAR_$_SKPresenceValidationToken._version
+ OBJC_IVAR_$_SKPresentDevice._isPresent
+ OBJC_IVAR_$_SKPresentDevice._sequenceNumber
+ OBJC_IVAR_$_SKPresentDevice._serverOriginatedTime
+ OBJC_IVAR_$_SKStatusPublishingDaemonConnection._listenerEndpoint
+ OBJC_IVAR_$_SKStatusPublishingService._listenerEndpoint
+ OBJC_IVAR_$_SKStatusSubscriptionDaemonConnection._listenerEndpoint
+ OBJC_IVAR_$_SKStatusSubscriptionService._listenerEndpoint
+ OBJC_IVAR_$_SKStatusSubscriptionValidationTokenResult._isExpectedFailure
+ OBJC_IVAR_$_SKStatusSubscriptionValidationTokenResult._unmatchedField
+ OBJC_IVAR_$_SKStatusSubscriptionValidationTokenResult._validity
+ SKCurrentProcessCodeSigningIdentifier.cold.1
+ SKCurrentProcessCodeSigningIdentifier.cold.2
+ SKCurrentProcessCodeSigningIdentifier.cold.3
+ SKValidateIdentifierMeetsBlastdoorRequirements.cold.1
+ SKValidateIdentifierMeetsBlastdoorRequirements.cold.2
+ _$s10Foundation4UUIDV2eeoiySbAC_ACtFZ
+ _$s10Foundation4UUIDV36_unconditionallyBridgeFromObjectiveCyACSo6NSUUIDCSgFZ
+ _$s10Foundation4UUIDVACs23CustomStringConvertibleAAWL
+ _$s10Foundation4UUIDVACs23CustomStringConvertibleAAWl
+ _$s10Foundation4UUIDVMa
+ _$s10Foundation4UUIDVMn
+ _$s10Foundation4UUIDVs23CustomStringConvertibleAAMc
+ _$s9StatusKit14SKDeviceCircleO11descriptionSSvg
+ _$s9StatusKit14SKDeviceCircleO11descriptionSSvpMV
+ _$s9StatusKit14SKDeviceCircleO2eeoiySbAC_ACtFZ
+ _$s9StatusKit14SKDeviceCircleO2eeoiySbAC_ACtFZTf4nnd_n
+ _$s9StatusKit14SKDeviceCircleO4homeyAC10Foundation4UUIDVcACmFWC
+ _$s9StatusKit14SKDeviceCircleO6familyyA2CmFWC
+ _$s9StatusKit14SKDeviceCircleO8personalyA2CmFWC
+ _$s9StatusKit14SKDeviceCircleOMF
+ _$s9StatusKit14SKDeviceCircleOMa
+ _$s9StatusKit14SKDeviceCircleOMaTm
+ _$s9StatusKit14SKDeviceCircleOMf
+ _$s9StatusKit14SKDeviceCircleOMl
+ _$s9StatusKit14SKDeviceCircleOMn
+ _$s9StatusKit14SKDeviceCircleOMr
+ _$s9StatusKit14SKDeviceCircleON
+ _$s9StatusKit14SKDeviceCircleOSQAAMc
+ _$s9StatusKit14SKDeviceCircleOSQAAMcMK
+ _$s9StatusKit14SKDeviceCircleOSQAASQ2eeoiySbx_xtFZTW
+ _$s9StatusKit14SKDeviceCircleOWOc
+ _$s9StatusKit14SKDeviceCircleOWOh
+ _$s9StatusKit14SKDeviceCircleOWV
+ _$s9StatusKit14SKDeviceCircleO_ACtMR
+ _$s9StatusKit14SKDeviceCircleO_ACtMd
+ _$s9StatusKit14SKDeviceCircleOs23CustomStringConvertibleAAMc
+ _$s9StatusKit14SKDeviceCircleOs23CustomStringConvertibleAAMcMK
+ _$s9StatusKit14SKDeviceCircleOs23CustomStringConvertibleAAsADP11descriptionSSvgTW
+ _$s9StatusKit14SKDeviceCircleOwet
+ _$s9StatusKit14SKDeviceCircleOwst
+ _$s9StatusKit14SKDeviceCircleOwup
+ _$s9StatusKit18SKDeviceCircleObjCC04homeD04uuidACXD10Foundation4UUIDV_tFZ
+ _$s9StatusKit18SKDeviceCircleObjCC04homeD04uuidACXD10Foundation4UUIDV_tFZTo
+ _$s9StatusKit18SKDeviceCircleObjCC06deviceD0AA0cD0Ovg
+ _$s9StatusKit18SKDeviceCircleObjCC06deviceD0AA0cD0OvpMV
+ _$s9StatusKit18SKDeviceCircleObjCC06deviceD0AA0cD0OvpWvd
+ _$s9StatusKit18SKDeviceCircleObjCC06deviceD0AcA0cD0O_tcfC
+ _$s9StatusKit18SKDeviceCircleObjCC06deviceD0AcA0cD0O_tcfCTj
+ _$s9StatusKit18SKDeviceCircleObjCC06deviceD0AcA0cD0O_tcfCTq
+ _$s9StatusKit18SKDeviceCircleObjCC06deviceD0AcA0cD0O_tcfc
+ _$s9StatusKit18SKDeviceCircleObjCC06familyD0ACXDyFZ
+ _$s9StatusKit18SKDeviceCircleObjCC06familyD0ACXDyFZTo
+ _$s9StatusKit18SKDeviceCircleObjCC08personalD0ACXDyFZ
+ _$s9StatusKit18SKDeviceCircleObjCC08personalD0ACXDyFZTm
+ _$s9StatusKit18SKDeviceCircleObjCC08personalD0ACXDyFZTo
+ _$s9StatusKit18SKDeviceCircleObjCC08personalD0ACXDyFZToTm
+ _$s9StatusKit18SKDeviceCircleObjCC11descriptionSSvg
+ _$s9StatusKit18SKDeviceCircleObjCC11descriptionSSvgTo
+ _$s9StatusKit18SKDeviceCircleObjCC7isEqualySbypSgF
+ _$s9StatusKit18SKDeviceCircleObjCC7isEqualySbypSgFTo
+ _$s9StatusKit18SKDeviceCircleObjCCACycfC
+ _$s9StatusKit18SKDeviceCircleObjCCACycfc
+ _$s9StatusKit18SKDeviceCircleObjCCACycfcTo
+ _$s9StatusKit18SKDeviceCircleObjCCMF
+ _$s9StatusKit18SKDeviceCircleObjCCMU
+ _$s9StatusKit18SKDeviceCircleObjCCMa
+ _$s9StatusKit18SKDeviceCircleObjCCMf
+ _$s9StatusKit18SKDeviceCircleObjCCMl
+ _$s9StatusKit18SKDeviceCircleObjCCMn
+ _$s9StatusKit18SKDeviceCircleObjCCMo
+ _$s9StatusKit18SKDeviceCircleObjCCMr
+ _$s9StatusKit18SKDeviceCircleObjCCMu
+ _$s9StatusKit18SKDeviceCircleObjCCN
+ _$s9StatusKit18SKDeviceCircleObjCCfD
+ _$s9StatusKit18SKDeviceCircleObjCCfETo
+ _$s9StatusKitMXM
+ _$sBOWV
+ _$sSQ2eeoiySbx_xtFZTq
+ _$sSQMp
+ _$sSS10FoundationE19_bridgeToObjectiveCSo8NSStringCyF
+ _$sSS6appendyySSF
+ _$ss018_bridgeAnyObjectToB0yypyXlSgF
+ _$ss23CustomStringConvertibleMp
+ _$ss23CustomStringConvertibleP11descriptionSSvgTj
+ _$ss23CustomStringConvertibleP11descriptionSSvgTq
+ _$sypN
+ _$sypSgMR
+ _$sypSgMd
+ _$sypSgWOc
+ _$sypSgWOhTm
+ _CFErrorCopyDescription
+ _CFRelease
+ _NSDebugDescriptionErrorKey
+ _OBJC_CLASS_$_NSConstantDictionary
+ _OBJC_CLASS_$_NSDictionary
+ _OBJC_CLASS_$_NSError
+ _OBJC_CLASS_$_NSJSONSerialization
+ _OBJC_CLASS_$_SKDeviceCircleObjC
+ _OBJC_CLASS_$_SKFeatureFlagProvider
+ _OBJC_CLASS_$_SKPresenceChannel
+ _OBJC_CLASS_$_SKPresenceServerRoutablePayload
+ _OBJC_CLASS_$_SKPresenceValidationToken
+ _OBJC_CLASS_$_SKStatusSubscriptionValidationTokenResult
+ _OBJC_METACLASS_$_SKDeviceCircleObjC
+ _OBJC_METACLASS_$_SKFeatureFlagProvider
+ _OBJC_METACLASS_$_SKPresenceChannel
+ _OBJC_METACLASS_$_SKPresenceServerRoutablePayload
+ _OBJC_METACLASS_$_SKPresenceValidationToken
+ _OBJC_METACLASS_$_SKStatusSubscriptionValidationTokenResult
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ _SKCurrentProcessCodeSigningIdentifier
+ _SKHelperSHA256StringForData
+ _SKIsRunningInStatusKitAgent
+ _SKValidateIdentifierMeetsBlastdoorRequirements
+ _SecTaskCopySigningIdentifier
+ _SecTaskCreateFromSelf
+ __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.28
+ __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.28.cold.1
+ __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.28.cold.2
+ __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.28.cold.3
+ __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.28.cold.4
+ __124-[SKStatusSubscriptionService allStatusSubscriptionsWithPersistentSubscriptionAssertionForApplicationIdentifier:completion:]_block_invoke.20
+ __124-[SKStatusSubscriptionService allStatusSubscriptionsWithPersistentSubscriptionAssertionForApplicationIdentifier:completion:]_block_invoke.20.cold.1
+ __126-[SKPresence assertPresenceOnChannel:withPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:]_block_invoke.110
+ __126-[SKPresence assertPresenceOnChannel:withPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:]_block_invoke.110.cold.1
+ __126-[SKPresence assertPresenceOnChannel:withPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:]_block_invoke.cold.1
+ __28-[SKPresence invitedHandles]_block_invoke.120
+ __28-[SKPresence presentDevices]_block_invoke.118
+ __29-[SKPresence validationToken]_block_invoke.138
+ __29-[SKPresence validationToken]_block_invoke.cold.1
+ __31-[SKPresence persistentDevices]_block_invoke.146
+ __31-[SKPresence persistentDevices]_block_invoke.cold.1
+ __38-[SKPresence fetchPresenceCapability:]_block_invoke.148
+ __39-[SKPresence rollToChannel:completion:]_block_invoke.160
+ __39-[SKPresence rollToChannel:completion:]_block_invoke.160.cold.1
+ __39-[SKPresence rollToChannel:completion:]_block_invoke.cold.1
+ __39-[SKPresence validateToken:completion:]_block_invoke.142
+ __39-[SKPresence validateToken:completion:]_block_invoke.142.cold.1
+ __39-[SKPresence validateToken:completion:]_block_invoke.cold.1
+ __40-[SKPresence rollChannelWithCompletion:]_block_invoke.137
+ __40-[SKPresence rollChannelWithCompletion:]_block_invoke.137.cold.1
+ __42-[SKPresence _attemptReconnectingToDaemon]_block_invoke.193
+ __42-[SKPresence _attemptReconnectingToDaemon]_block_invoke_2.196
+ __42-[SKPresence createChannelWithCompletion:]_block_invoke.153
+ __42-[SKPresence createChannelWithCompletion:]_block_invoke.153.cold.1
+ __42-[SKPresence createChannelWithCompletion:]_block_invoke.cold.1
+ __43-[SKPresence setFilterOverride:completion:]_block_invoke.112
+ __43-[SKPresence setFilterOverride:completion:]_block_invoke.112.cold.1
+ __43-[SKPresence setFilterOverride:completion:]_block_invoke.cold.1
+ __43-[SKPresenceDaemonConnection xpcConnection]_block_invoke.9
+ __44-[SKPresence releasePresenceWithCompletion:]_block_invoke.111
+ __44-[SKPresence releasePresenceWithCompletion:]_block_invoke.111.cold.1
+ __46-[SKPresence donateTrustedHandles:completion:]_block_invoke.136
+ __46-[SKPresence donateTrustedHandles:completion:]_block_invoke.136.cold.1
+ __46-[SKPresence donateTrustedHandles:completion:]_block_invoke.cold.1
+ __46-[SKPresence removeInvitedHandles:completion:]_block_invoke.135
+ __46-[SKPresence removeInvitedHandles:completion:]_block_invoke.135.cold.1
+ __48-[SKPresence _isHandleInvited:fromSenderHandle:]_block_invoke.123
+ __51-[SKStatusPublishingDaemonConnection xpcConnection]_block_invoke.9
+ __53-[SKStatusSubscriptionDaemonConnection xpcConnection]_block_invoke.9
+ __54-[SKPresence _registerForDelegateCallbacksIfNecessary]_block_invoke.161
+ __54-[SKPresence _registerForDelegateCallbacksIfNecessary]_block_invoke.161.cold.1
+ __57-[SKPresence _inviteHandles:fromSenderHandle:completion:]_block_invoke.134
+ __57-[SKPresence _inviteHandles:fromSenderHandle:completion:]_block_invoke.134.cold.1
+ __57-[SKStatusSubscriptionService personalStatusSubscription]_block_invoke.11
+ __57-[SKStatusSubscriptionService personalStatusSubscription]_block_invoke.11.cold.1
+ __58-[SKPresence initialCloudKitImportReceivedWithCompletion:]_block_invoke.189
+ __59-[SKPresence _isHandleInvited:fromSenderHandle:completion:]_block_invoke.125
+ __59-[SKStatusSubscriptionService statusSubscriptionForHandle:]_block_invoke.7
+ __59-[SKStatusSubscriptionService statusSubscriptionForHandle:]_block_invoke.7.cold.1
+ __61-[SKPresence hasInitialCloudKitImportOccurredWithCompletion:]_block_invoke.91
+ __61-[SKPresence hasInitialCloudKitImportOccurredWithCompletion:]_block_invoke.91.cold.1
+ __63-[SKPresence setPersistentPayloadOnChannel:payload:completion:]_block_invoke.147
+ __63-[SKPresence setPersistentPayloadOnChannel:payload:completion:]_block_invoke.147.cold.1
+ __63-[SKPresence setPersistentPayloadOnChannel:payload:completion:]_block_invoke.cold.1
+ __66-[SKPresence releaseTransientSubscriptionAssertionWithCompletion:]_block_invoke.117
+ __66-[SKPresence releaseTransientSubscriptionAssertionWithCompletion:]_block_invoke.117.cold.1
+ __67-[SKPresence _fetchHandleInvitability:fromSenderHandle:completion:]_block_invoke.129
+ __68-[SKPresence invitedHandlesChangedForPresenceIdentifier:completion:]_block_invoke.182
+ __70-[SKStatusSubscriptionService statusSubscriptionForHandle:completion:]_block_invoke.10
+ __70-[SKStatusSubscriptionService statusSubscriptionForHandle:completion:]_block_invoke.10.cold.1
+ __71-[SKPresence retainTransientSubscriptionAssertionOnChannel:completion:]_block_invoke.116
+ __71-[SKPresence retainTransientSubscriptionAssertionOnChannel:completion:]_block_invoke.116.cold.1
+ __71-[SKPresence retainTransientSubscriptionAssertionOnChannel:completion:]_block_invoke.cold.1
+ __71-[SKStatusSubscriptionService _registerForDelegateCallbacksIfNecessary]_block_invoke.33
+ __71-[SKStatusSubscriptionService _registerForDelegateCallbacksIfNecessary]_block_invoke.33.cold.1
+ __72-[SKStatusSubscriptionService personalStatusSubscriptionWithCompletion:]_block_invoke.12
+ __72-[SKStatusSubscriptionService personalStatusSubscriptionWithCompletion:]_block_invoke.12.cold.1
+ __73-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveAssertions]_block_invoke.13
+ __73-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveAssertions]_block_invoke.13.cold.1
+ __73-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveAssertions]_block_invoke.13.cold.2
+ __73-[SKStatusSubscriptionService subscriptionInvitationReceived:completion:]_block_invoke.50
+ __75-[SKStatusSubscriptionService subscriptionReceivedStatusUpdate:completion:]_block_invoke.47
+ __75-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:error:]_block_invoke.23
+ __75-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:error:]_block_invoke.23.cold.1
+ __75-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:error:]_block_invoke.23.cold.2
+ __76-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveSubscriptions]_block_invoke.18
+ __76-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveSubscriptions]_block_invoke.18.cold.1
+ __76-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveSubscriptions]_block_invoke.18.cold.2
+ __80-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:completion:]_block_invoke.27
+ __80-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:completion:]_block_invoke.27.cold.1
+ __80-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:completion:]_block_invoke.27.cold.2
+ __83-[SKStatusSubscriptionService subscriptionStateChangedForSubscriptions:completion:]_block_invoke.42
+ __84-[SKStatusSubscriptionService _allStatusSubscriptionsIncludingPersonalSubscription:]_block_invoke.19
+ __84-[SKStatusSubscriptionService _allStatusSubscriptionsIncludingPersonalSubscription:]_block_invoke.19.cold.1
+ __84-[SKStatusSubscriptionService _allStatusSubscriptionsIncludingPersonalSubscription:]_block_invoke.19.cold.2
+ __94-[SKPresence devicesChangedForPresenceIdentifier:presentDevices:persistentDevices:completion:]_block_invoke.176
+ __94-[SKPresence devicesChangedForPresenceIdentifier:presentDevices:persistentDevices:completion:]_block_invoke.cold.1
+ __94-[SKPresence devicesChangedForPresenceIdentifier:presentDevices:persistentDevices:completion:]_block_invoke.cold.2
+ __CLASS_METHODS_SKDeviceCircleObjC
+ __DATA_SKDeviceCircleObjC
+ __INSTANCE_METHODS_SKDeviceCircleObjC
+ __IVARS_SKDeviceCircleObjC
+ __METACLASS_DATA_SKDeviceCircleObjC
+ __OBJC_$_CLASS_METHODS_SKFeatureFlagProvider
+ __OBJC_$_CLASS_METHODS_SKPresenceChannel
+ __OBJC_$_CLASS_METHODS_SKPresenceServerRoutablePayload
+ __OBJC_$_CLASS_METHODS_SKPresenceValidationToken
+ __OBJC_$_CLASS_METHODS_SKStatusSubscriptionValidationTokenResult
+ __OBJC_$_CLASS_PROP_LIST_SKPresenceChannel
+ __OBJC_$_CLASS_PROP_LIST_SKPresenceServerRoutablePayload
+ __OBJC_$_CLASS_PROP_LIST_SKPresenceValidationToken
+ __OBJC_$_CLASS_PROP_LIST_SKStatusSubscriptionValidationTokenResult
+ __OBJC_$_INSTANCE_METHODS_SKFeatureFlagProvider
+ __OBJC_$_INSTANCE_METHODS_SKPresenceChannel
+ __OBJC_$_INSTANCE_METHODS_SKPresenceServerRoutablePayload
+ __OBJC_$_INSTANCE_METHODS_SKPresenceValidationToken
+ __OBJC_$_INSTANCE_METHODS_SKStatusSubscriptionValidationTokenResult
+ __OBJC_$_INSTANCE_VARIABLES_SKPresenceChannel
+ __OBJC_$_INSTANCE_VARIABLES_SKPresenceServerRoutablePayload
+ __OBJC_$_INSTANCE_VARIABLES_SKPresenceValidationToken
+ __OBJC_$_INSTANCE_VARIABLES_SKStatusSubscriptionValidationTokenResult
+ __OBJC_$_PROP_LIST_SKPresenceChannel
+ __OBJC_$_PROP_LIST_SKPresenceServerRoutablePayload
+ __OBJC_$_PROP_LIST_SKPresenceValidationToken
+ __OBJC_$_PROP_LIST_SKStatusSubscriptionValidationTokenResult
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SKFeatureFlagProviding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SKFeatureFlagProviding
+ __OBJC_CLASS_PROTOCOLS_$_SKFeatureFlagProvider
+ __OBJC_CLASS_PROTOCOLS_$_SKPresenceChannel
+ __OBJC_CLASS_PROTOCOLS_$_SKPresenceServerRoutablePayload
+ __OBJC_CLASS_PROTOCOLS_$_SKPresenceValidationToken
+ __OBJC_CLASS_PROTOCOLS_$_SKStatusSubscriptionValidationTokenResult
+ __OBJC_CLASS_RO_$_SKFeatureFlagProvider
+ __OBJC_CLASS_RO_$_SKPresenceChannel
+ __OBJC_CLASS_RO_$_SKPresenceServerRoutablePayload
+ __OBJC_CLASS_RO_$_SKPresenceValidationToken
+ __OBJC_CLASS_RO_$_SKStatusSubscriptionValidationTokenResult
+ __OBJC_LABEL_PROTOCOL_$_SKFeatureFlagProviding
+ __OBJC_METACLASS_RO_$_SKFeatureFlagProvider
+ __OBJC_METACLASS_RO_$_SKPresenceChannel
+ __OBJC_METACLASS_RO_$_SKPresenceServerRoutablePayload
+ __OBJC_METACLASS_RO_$_SKPresenceValidationToken
+ __OBJC_METACLASS_RO_$_SKStatusSubscriptionValidationTokenResult
+ __OBJC_PROTOCOL_$_SKFeatureFlagProviding
+ __PROPERTIES_SKDeviceCircleObjC
+ ___126-[SKPresence assertPresenceOnChannel:withPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:]_block_invoke
+ ___27+[SKPresenceChannel logger]_block_invoke
+ ___29-[SKPresence validationToken]_block_invoke
+ ___31+[SKFeatureFlagProvider logger]_block_invoke
+ ___31-[SKPresence persistentDevices]_block_invoke
+ ___39-[SKPresence rollToChannel:completion:]_block_invoke
+ ___39-[SKPresence validateToken:completion:]_block_invoke
+ ___41+[SKPresenceServerRoutablePayload logger]_block_invoke
+ ___42-[SKPresence _attemptReconnectingToDaemon]_block_invoke_3
+ ___42-[SKPresence createChannelWithCompletion:]_block_invoke
+ ___43-[SKPresence setFilterOverride:completion:]_block_invoke
+ ___46-[SKPresence donateTrustedHandles:completion:]_block_invoke
+ ___63-[SKPresence setPersistentPayloadOnChannel:payload:completion:]_block_invoke
+ ___71-[SKPresence retainTransientSubscriptionAssertionOnChannel:completion:]_block_invoke
+ ___94-[SKPresence devicesChangedForPresenceIdentifier:presentDevices:persistentDevices:completion:]_block_invoke
+ ___block_descriptor_48_e8_32bs40w_e20_v24?0q8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e39_v24?0"SKPresenceChannel"8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e47_v24?0"SKPresenceValidationToken"8"NSError"16l
+ ___block_descriptor_48_e8_32s40w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48s_e30_v16?0"<SKPresenceDelegate>"8l
+ ___block_descriptor_64_e8_32s40s48bs56w_e63_v24?0"SKStatusSubscriptionValidationTokenResult"8"NSError"16l
+ ___block_descriptor_64_e8_32s40s48s56bs_e17_v16?0"NSError"8l
+ ___block_descriptor_88_e8_32s40s48s56s64s72bs80w_e17_v16?0"NSError"8l
+ ___chkstk_darwin
+ ___copy_helper_block_e8_32s40s48s
+ ___copy_helper_block_e8_32s40s48s56b
+ ___copy_helper_block_e8_32s40s48s56s64s72b80w
+ ___destroy_helper_block_e8_32s40s48s56s
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80w
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_reflection_version
+ __block_literal_global.195
+ __block_literal_global.198
+ __block_literal_global.204
+ __block_literal_global.208
+ __swift_FORCE_LOAD_$_swiftCompression
+ __swift_FORCE_LOAD_$_swiftCompression_$_StatusKit
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_StatusKit
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_StatusKit
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_StatusKit
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_StatusKit
+ __swift_FORCE_LOAD_$_swiftOSLog
+ __swift_FORCE_LOAD_$_swiftOSLog_$_StatusKit
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_StatusKit
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_StatusKit
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_StatusKit
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_StatusKit
+ __swift_stdlib_reportUnimplementedInitializer
+ _kCFAllocatorDefault
+ _objc_allocWithZone
+ _objc_msgSend$JSONObjectWithData:options:error:
+ _objc_msgSend$activeChannel
+ _objc_msgSend$appendString:
+ _objc_msgSend$assertPresenceForIdentifier:onChannel:withPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:
+ _objc_msgSend$assertPresenceOnChannel:withPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:
+ _objc_msgSend$assertPresenceWithPresencePayload:persistentPayload:assertionOptions:completion:
+ _objc_msgSend$assertPresenceWithPresencePayload:persistentPayload:serverRoutablePayload:assertionOptions:completion:
+ _objc_msgSend$boolValue
+ _objc_msgSend$channelIdentifierToken
+ _objc_msgSend$clientIdentifierPrefixByCodeSigningIdentifier
+ _objc_msgSend$clientIdentifierPrefixForServiceIdentifier:
+ _objc_msgSend$clientPrefixedPresenceIdentifierForPresenceIdentifier:serviceIdentifier:
+ _objc_msgSend$createChannelWithCompletion:
+ _objc_msgSend$data
+ _objc_msgSend$dateByAddingTimeInterval:
+ _objc_msgSend$dateWithTimeIntervalSinceReferenceDate:
+ _objc_msgSend$decodeDoubleForKey:
+ _objc_msgSend$decodeIntegerForKey:
+ _objc_msgSend$dictionaryWithObjects:forKeys:count:
+ _objc_msgSend$donateTrustedHandles:completion:
+ _objc_msgSend$donateTrustedHandles:presenceIdentifier:completion:
+ _objc_msgSend$doubleValue
+ _objc_msgSend$encodeDouble:forKey:
+ _objc_msgSend$encodeInteger:forKey:
+ _objc_msgSend$errorWithDomain:code:userInfo:
+ _objc_msgSend$featureFlagProvider
+ _objc_msgSend$hasSuffix:
+ _objc_msgSend$initWithChannelIdentifierToken:serverTime:version:
+ _objc_msgSend$initWithData:priority:
+ _objc_msgSend$initWithData:priority:ttlSeconds:
+ _objc_msgSend$initWithData:routingUUID:payloadKeyData:
+ _objc_msgSend$initWithDictionary:priority:
+ _objc_msgSend$initWithDictionary:priority:ttlSeconds:
+ _objc_msgSend$initWithListenerEndpoint:
+ _objc_msgSend$initWithPresenceDaemonDelegate:connectionDelegate:listenerEndpoint:
+ _objc_msgSend$initWithPresenceIdentifier:options:listenerEndpoint:featureFlagProvider:
+ _objc_msgSend$initWithPublishingDaemonDelegate:connectionDelegate:listenerEndpoint:
+ _objc_msgSend$initWithStatusTypeIdentifier:listenerEndpoint:
+ _objc_msgSend$initWithSubscriptionDaemonDelegate:connectionDelegate:listenerEndpoint:
+ _objc_msgSend$isActive
+ _objc_msgSend$isEqualToDate:
+ _objc_msgSend$isEqualToPresenceValidationToken:
+ _objc_msgSend$isFeatureEnabled:
+ _objc_msgSend$isPresent
+ _objc_msgSend$mutableCopy
+ _objc_msgSend$now
+ _objc_msgSend$objectForKeyedSubscript:
+ _objc_msgSend$payloadKeyData
+ _objc_msgSend$persistentDevicesForPresenceIdentifier:onChannel:completion:
+ _objc_msgSend$persistentPayload
+ _objc_msgSend$presence:persistentDevicesChanged:
+ _objc_msgSend$presence:presentDevicesChanged:
+ _objc_msgSend$presenceAssertionOptions
+ _objc_msgSend$presentDevicesForPresenceIdentifier:onChannel:completion:
+ _objc_msgSend$retainTransientSubscriptionAssertionForPresenceIdentifier:onChannel:completion:
+ _objc_msgSend$retainTransientSubscriptionAssertionOnChannel:completion:
+ _objc_msgSend$rollChannelFromChannel:toChannel:completion:
+ _objc_msgSend$routingUUID
+ _objc_msgSend$serverOriginatedTime
+ _objc_msgSend$serverTime
+ _objc_msgSend$setActiveChannel:
+ _objc_msgSend$setFilterOverride:onChannel:presenceIdentifier:completion:
+ _objc_msgSend$setPersistentPayload:
+ _objc_msgSend$setPersistentPayload:onChannel:presenceIdentifier:completion:
+ _objc_msgSend$setPersistentPayloadOnChannel:payload:completion:
+ _objc_msgSend$setPresencePayload:
+ _objc_msgSend$timeIntervalSinceDate:
+ _objc_msgSend$ttlSeconds
+ _objc_msgSend$validateToken:presenceIdentifier:completion:
+ _objc_msgSend$validationTokenForPresenceIdentifier:completion:
+ _objc_msgSend$validity
+ _objc_msgSend$version
+ _os_variant_allows_internal_security_policies
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_cvw_assignWithCopy
+ _swift_cvw_assignWithTake
+ _swift_cvw_destroy
+ _swift_cvw_initEnumMetadataSinglePayloadWithLayoutString
+ _swift_cvw_initWithCopy
+ _swift_cvw_initWithTake
+ _swift_cvw_initializeBufferWithCopyOfBuffer
+ _swift_cvw_singlePayloadEnumGeneric_destructiveInjectEnumTag
+ _swift_cvw_singlePayloadEnumGeneric_getEnumTag
+ _swift_dynamicCast
+ _swift_getEnumTagSinglePayloadGeneric
+ _swift_getObjCClassMetadata
+ _swift_getObjectType
+ _swift_getSingletonMetadata
+ _swift_getTypeByMangledNameInContext2
+ _swift_getWitnessTable
+ _swift_lookUpClassMethod
+ _swift_storeEnumTagSinglePayloadGeneric
+ _swift_unknownObjectRelease
+ _swift_unknownObjectRetain
+ _swift_updateClassMetadata2
+ _symbolic So8NSObjectC
+ _symbolic _____ 10Foundation4UUIDV
+ _symbolic _____ 9StatusKit14SKDeviceCircleO
+ _symbolic _____ 9StatusKit18SKDeviceCircleObjCC
+ _symbolic ______AAt 9StatusKit14SKDeviceCircleO
+ _symbolic ypSg
- +[SKPresence clientID]
- +[SKPresence clientPrefixedPresenceIdentifierForPresenceIdentifier:]
- -[NSString(StatusKitAgent) clientIDFromPresenceIdentifier]
- -[SKPresence initWithPresenceIdentifier:options:].cold.1
- -[SKPresence initWithPresenceIdentifier:options:].cold.2
- -[SKPresence payload]
- -[SKPresence presentHandlesChangedForPresenceIdentifier:completion:]
- -[SKPresence setPayload:]
- -[SKPresenceDaemonConnection setXPCConnection:]
- -[SKPresenceDaemonConnection setXpcConnection:]
- -[SKPresencePayload(DictionaryPayloads) initWithDictionary:].cold.1
- -[SKPresentDevice initWithHandle:deviceIdentifier:deviceTokenURI:payload:assertionTime:selfHandle:selfDevice:]
- -[SKPresentDevice initWithHandle:deviceIdentifier:deviceTokenURI:payload:assertionTime:selfHandle:selfDevice:].cold.1
- -[SKPresentDevice initWithHandle:deviceIdentifier:deviceTokenURI:payload:assertionTime:selfHandle:selfDevice:].cold.2
- -[SKPresentDevice initWithHandle:deviceIdentifier:deviceTokenURI:payload:assertionTime:selfHandle:selfDevice:].cold.3
- -[SKStatusPublishingDaemonConnection setXPCConnection:]
- -[SKStatusPublishingDaemonConnection setXpcConnection:]
- -[SKStatusSubscriptionDaemonConnection setXPCConnection:]
- -[SKStatusSubscriptionDaemonConnection setXpcConnection:]
- GCC_except_table1
- GCC_except_table10
- GCC_except_table102
- GCC_except_table107
- GCC_except_table112
- GCC_except_table115
- GCC_except_table13
- GCC_except_table15
- GCC_except_table17
- GCC_except_table24
- GCC_except_table28
- GCC_except_table30
- GCC_except_table31
- GCC_except_table33
- GCC_except_table34
- GCC_except_table44
- GCC_except_table47
- GCC_except_table49
- GCC_except_table52
- GCC_except_table57
- GCC_except_table60
- GCC_except_table68
- GCC_except_table69
- GCC_except_table7
- GCC_except_table73
- GCC_except_table78
- GCC_except_table80
- GCC_except_table85
- OBJC_IVAR_$_SKPresence._payload
- ValidateClientIsInAllowlistForServiceName.cold.1
- ValidateClientIsInAllowlistForServiceName.cold.2
- ValidateClientIsInAllowlistForServiceName.cold.3
- ValidateClientIsInAllowlistForServiceName.presenceClients
- ValidateClientIsInAllowlistForServiceName.presenceClientsToken
- ValidateClientIsInAllowlistForServiceName.statusClients
- ValidateClientIsInAllowlistForServiceName.statusClientsToken
- ValidateIdentifierMeetsBlastdoorRequirements.cold.1
- ValidateIdentifierMeetsBlastdoorRequirements.cold.2
- _ValidateClientIsInAllowlistForServiceName
- _ValidateIdentifierMeetsBlastdoorRequirements
- __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.25
- __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.25.cold.1
- __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.25.cold.2
- __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.25.cold.3
- __123-[SKStatusSubscriptionService validatePersonalStatusSubscriptionMatchesSubscriptionValidationTokens:fromSender:completion:]_block_invoke.25.cold.4
- __124-[SKStatusSubscriptionService allStatusSubscriptionsWithPersistentSubscriptionAssertionForApplicationIdentifier:completion:]_block_invoke.17
- __124-[SKStatusSubscriptionService allStatusSubscriptionsWithPersistentSubscriptionAssertionForApplicationIdentifier:completion:]_block_invoke.17.cold.1
- __28-[SKPresence invitedHandles]_block_invoke.47
- __28-[SKPresence presentDevices]_block_invoke.45
- __38-[SKPresence fetchPresenceCapability:]_block_invoke.64
- __40-[SKPresence rollChannelWithCompletion:]_block_invoke.63
- __40-[SKPresence rollChannelWithCompletion:]_block_invoke.63.cold.1
- __42-[SKPresence _attemptReconnectingToDaemon]_block_invoke.95
- __42-[SKPresence _attemptReconnectingToDaemon]_block_invoke_2.98
- __43-[SKPresenceDaemonConnection xpcConnection]_block_invoke.7
- __44-[SKPresence releasePresenceWithCompletion:]_block_invoke.42
- __44-[SKPresence releasePresenceWithCompletion:]_block_invoke.42.cold.1
- __46-[SKPresence removeInvitedHandles:completion:]_block_invoke.62
- __46-[SKPresence removeInvitedHandles:completion:]_block_invoke.62.cold.1
- __48-[SKPresence _isHandleInvited:fromSenderHandle:]_block_invoke.50
- __51-[SKStatusPublishingDaemonConnection xpcConnection]_block_invoke.7
- __53-[SKStatusSubscriptionDaemonConnection xpcConnection]_block_invoke.7
- __54-[SKPresence _registerForDelegateCallbacksIfNecessary]_block_invoke.69
- __54-[SKPresence _registerForDelegateCallbacksIfNecessary]_block_invoke.69.cold.1
- __57-[SKPresence _inviteHandles:fromSenderHandle:completion:]_block_invoke.61
- __57-[SKPresence _inviteHandles:fromSenderHandle:completion:]_block_invoke.61.cold.1
- __57-[SKStatusSubscriptionService personalStatusSubscription]_block_invoke.8
- __57-[SKStatusSubscriptionService personalStatusSubscription]_block_invoke.8.cold.1
- __58-[SKPresence initialCloudKitImportReceivedWithCompletion:]_block_invoke.92
- __59-[SKPresence _isHandleInvited:fromSenderHandle:completion:]_block_invoke.52
- __59-[SKStatusSubscriptionService statusSubscriptionForHandle:]_block_invoke.4
- __59-[SKStatusSubscriptionService statusSubscriptionForHandle:]_block_invoke.4.cold.1
- __61-[SKPresence hasInitialCloudKitImportOccurredWithCompletion:]_block_invoke.30
- __61-[SKPresence hasInitialCloudKitImportOccurredWithCompletion:]_block_invoke.30.cold.1
- __65-[SKPresence retainTransientSubscriptionAssertionWithCompletion:]_block_invoke.43
- __65-[SKPresence retainTransientSubscriptionAssertionWithCompletion:]_block_invoke.43.cold.1
- __65-[SKPresence retainTransientSubscriptionAssertionWithCompletion:]_block_invoke.cold.1
- __66-[SKPresence releaseTransientSubscriptionAssertionWithCompletion:]_block_invoke.44
- __66-[SKPresence releaseTransientSubscriptionAssertionWithCompletion:]_block_invoke.44.cold.1
- __67-[SKPresence _fetchHandleInvitability:fromSenderHandle:completion:]_block_invoke.56
- __68-[SKPresence invitedHandlesChangedForPresenceIdentifier:completion:]_block_invoke.85
- __68-[SKPresence presentHandlesChangedForPresenceIdentifier:completion:]_block_invoke.80
- __68-[SKPresence presentHandlesChangedForPresenceIdentifier:completion:]_block_invoke.cold.1
- __70-[SKStatusSubscriptionService statusSubscriptionForHandle:completion:]_block_invoke.7
- __70-[SKStatusSubscriptionService statusSubscriptionForHandle:completion:]_block_invoke.7.cold.1
- __71-[SKStatusSubscriptionService _registerForDelegateCallbacksIfNecessary]_block_invoke.30
- __71-[SKStatusSubscriptionService _registerForDelegateCallbacksIfNecessary]_block_invoke.30.cold.1
- __72-[SKStatusSubscriptionService personalStatusSubscriptionWithCompletion:]_block_invoke.9
- __72-[SKStatusSubscriptionService personalStatusSubscriptionWithCompletion:]_block_invoke.9.cold.1
- __73-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveAssertions]_block_invoke.10
- __73-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveAssertions]_block_invoke.10.cold.1
- __73-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveAssertions]_block_invoke.10.cold.2
- __73-[SKStatusSubscriptionService subscriptionInvitationReceived:completion:]_block_invoke.47
- __75-[SKStatusSubscriptionService subscriptionReceivedStatusUpdate:completion:]_block_invoke.44
- __75-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:error:]_block_invoke.20
- __75-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:error:]_block_invoke.20.cold.1
- __75-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:error:]_block_invoke.20.cold.2
- __76-[SKPresence assertPresenceWithPresencePayload:assertionOptions:completion:]_block_invoke.41
- __76-[SKPresence assertPresenceWithPresencePayload:assertionOptions:completion:]_block_invoke.41.cold.1
- __76-[SKPresence assertPresenceWithPresencePayload:assertionOptions:completion:]_block_invoke.cold.1
- __76-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveSubscriptions]_block_invoke.15
- __76-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveSubscriptions]_block_invoke.15.cold.1
- __76-[SKStatusSubscriptionService allStatusSubscriptionsWithActiveSubscriptions]_block_invoke.15.cold.2
- __80-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:completion:]_block_invoke.24
- __80-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:completion:]_block_invoke.24.cold.1
- __80-[SKStatusSubscriptionService subscriptionValidationTokensForHandle:completion:]_block_invoke.24.cold.2
- __83-[SKStatusSubscriptionService subscriptionStateChangedForSubscriptions:completion:]_block_invoke.39
- __84-[SKStatusSubscriptionService _allStatusSubscriptionsIncludingPersonalSubscription:]_block_invoke.16
- __84-[SKStatusSubscriptionService _allStatusSubscriptionsIncludingPersonalSubscription:]_block_invoke.16.cold.1
- __84-[SKStatusSubscriptionService _allStatusSubscriptionsIncludingPersonalSubscription:]_block_invoke.16.cold.2
- ___65-[SKPresence retainTransientSubscriptionAssertionWithCompletion:]_block_invoke
- ___68-[SKPresence presentHandlesChangedForPresenceIdentifier:completion:]_block_invoke
- ___76-[SKPresence assertPresenceWithPresencePayload:assertionOptions:completion:]_block_invoke
- ___ValidateClientIsInAllowlistForServiceName_block_invoke
- ___ValidateClientIsInAllowlistForServiceName_block_invoke_2
- ___block_descriptor_64_e8_32s40s48bs56w_e20_v24?0q8"NSError"16l
- __block_literal_global.100
- __block_literal_global.104
- __block_literal_global.108
- __block_literal_global.23
- __block_literal_global.58
- __block_literal_global.97
- _objc_msgSend$assertPresenceForIdentifier:withPresencePayload:assertionOptions:completion:
- _objc_msgSend$clientID
- _objc_msgSend$clientPrefixedPresenceIdentifierForPresenceIdentifier:
- _objc_msgSend$initWithPresenceDaemonDelegate:connectionDelegate:
- _objc_msgSend$initWithPublishingDaemonDelegate:connectionDelegate:
- _objc_msgSend$initWithSubscriptionDaemonDelegate:connectionDelegate:
- _objc_msgSend$payload
- _objc_msgSend$presentDevicesForPresenceIdentifier:completion:
- _objc_msgSend$retainTransientSubscriptionAssertionForPresenceIdentifier:completion:
- _objc_msgSend$retainTransientSubscriptionAssertionWithCompletion:
- _objc_msgSend$setPayload:
- _objc_msgSend$setXpcConnection:
- _objc_msgSend$stringWithUTF8String:
- _objc_retainAutoreleaseReturnValue
- _xpc_copy_entitlement_for_self
- _xpc_string_get_string_ptr

```
