## CoreHAP

> `/System/Library/PrivateFrameworks/CoreHAP.framework/Versions/A/CoreHAP`

```diff

-1388.4.13.0.0
-  __TEXT.__text: 0x1c9300
-  __TEXT.__auth_stubs: 0x1200
-  __TEXT.__objc_methlist: 0x135d8
-  __TEXT.__const: 0x6d0
-  __TEXT.__gcc_except_tab: 0x5d14
-  __TEXT.__cstring: 0x10f41
-  __TEXT.__oslogstring: 0x1e815
-  __TEXT.__unwind_info: 0x5c60
-  __TEXT.__objc_classname: 0x2dc9
-  __TEXT.__objc_methname: 0x25efb
-  __TEXT.__objc_methtype: 0x8e29
-  __TEXT.__objc_stubs: 0x17d20
-  __DATA_CONST.__got: 0xaf0
-  __DATA_CONST.__const: 0x1d98
-  __DATA_CONST.__objc_classlist: 0x950
+1418.5.15.0.0
+  __TEXT.__text: 0x1fa2fc
+  __TEXT.__auth_stubs: 0x1240
+  __TEXT.__objc_methlist: 0x15e58
+  __TEXT.__const: 0x730
+  __TEXT.__gcc_except_tab: 0x60a0
+  __TEXT.__cstring: 0x12502
+  __TEXT.__oslogstring: 0x1f48e
+  __TEXT.__unwind_info: 0x7338
+  __TEXT.__objc_classname: 0x33d6
+  __TEXT.__objc_methname: 0x28255
+  __TEXT.__objc_methtype: 0x9353
+  __TEXT.__objc_stubs: 0x19440
+  __DATA_CONST.__got: 0xca8
+  __DATA_CONST.__const: 0x1f90
+  __DATA_CONST.__objc_classlist: 0xb00
   __DATA_CONST.__objc_catlist: 0x30
-  __DATA_CONST.__objc_protolist: 0x330
+  __DATA_CONST.__objc_protolist: 0x338
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6d48
-  __DATA_CONST.__objc_protorefs: 0xc0
-  __DATA_CONST.__objc_superrefs: 0x7d0
+  __DATA_CONST.__objc_selrefs: 0x7398
+  __DATA_CONST.__objc_protorefs: 0xc8
+  __DATA_CONST.__objc_superrefs: 0x970
   __DATA_CONST.__objc_arraydata: 0x208
-  __AUTH_CONST.__auth_got: 0x910
+  __AUTH_CONST.__auth_got: 0x938
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x43b0
-  __AUTH_CONST.__cfstring: 0xda80
-  __AUTH_CONST.__objc_const: 0x21bc0
-  __AUTH_CONST.__objc_intobj: 0x510
+  __AUTH_CONST.__const: 0x4480
+  __AUTH_CONST.__cfstring: 0xea00
+  __AUTH_CONST.__objc_const: 0x26b60
+  __AUTH_CONST.__objc_intobj: 0x540
   __AUTH_CONST.__objc_floatobj: 0x20
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH_CONST.__objc_arrayobj: 0xd8
-  __AUTH.__objc_data: 0x4dd0
-  __DATA.__objc_ivar: 0x1494
-  __DATA.__data: 0x2662
-  __DATA.__bss: 0x359
+  __AUTH.__objc_data: 0x5eb0
+  __DATA.__objc_ivar: 0x1694
+  __DATA.__data: 0x26c2
+  __DATA.__bss: 0x379
   __DATA_DIRTY.__objc_data: 0xf50
   __DATA_DIRTY.__data: 0x8
-  __DATA_DIRTY.__bss: 0xb8
+  __DATA_DIRTY.__bss: 0x88
   __DATA_DIRTY.__common: 0x20
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/Frameworks/Network.framework/Versions/A/Network
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/CloudServices.framework/Versions/A/CloudServices
+  - /System/Library/PrivateFrameworks/CoreThreadRadio.framework/Versions/A/CoreThreadRadio
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /System/Library/PrivateFrameworks/CryptoKitPrivate.framework/Versions/A/CryptoKitPrivate
   - /System/Library/PrivateFrameworks/HMFoundation.framework/Versions/A/HMFoundation

   - /System/Library/PrivateFrameworks/NetAppsUtilities.framework/Versions/A/NetAppsUtilities
   - /System/Library/PrivateFrameworks/WirelessProximity.framework/Versions/A/WirelessProximity
   - /usr/lib/libSystem.B.dylib
+  - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
+  - /usr/lib/swift/libswiftAccelerate.dylib
+  - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftMetal.dylib
+  - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: AD2D6AC7-E0C5-3932-9B10-0A8F14FC70A5
-  Functions: 7472
-  Symbols:   16708
+  - /usr/lib/swift/libswiftsimd.dylib
+  UUID: C14741F7-CF7F-371B-97AA-3CDD9D4088D9
+  Functions: 8293
+  Symbols:   18367
   CStrings:  0
 
Symbols:
+ +[HAP2ThreadNetworkUtil _addressToCIDR:withNetmask:]
+ +[HAP2ThreadNetworkUtil _interface:hasAddressesWithPrefix:]
+ +[HAP2ThreadNetworkUtil _sharedThreadClient]
+ +[HAP2ThreadNetworkUtil getCurrentNetworkInterfaces]
+ +[HAP2ThreadNetworkUtil isAddress:inNetwork:]
+ +[HAP2ThreadNetworkUtil isThreadIPv6Address:fromInterfaces:]
+ +[HAP2ThreadNetworkUtil isThreadInterface:]
+ +[HAP2ThreadNetworkUtil isThreadRadioAvailable]
+ +[HAP2ThreadNetworkUtil threadMeshLocalPrefix]
+ +[HAPAudioCodecBitDepthWrapper parsedFromData:error:]
+ +[HAPAudioStreamTier parsedFromData:error:]
+ +[HAPCameraBufferEvent parsedFromData:error:]
+ +[HAPCameraBufferEventCMAFSessionStart parsedFromData:error:]
+ +[HAPCameraBufferEventCMAFSessionStop parsedFromData:error:]
+ +[HAPCameraBufferEventCommandRequest parsedFromData:error:]
+ +[HAPCameraBufferEventCommandResponse parsedFromData:error:]
+ +[HAPCameraBufferEventCommandTypeWrapper parsedFromData:error:]
+ +[HAPCameraBufferEventMotion parsedFromData:error:]
+ +[HAPCameraBufferEventTypeWrapper parsedFromData:error:]
+ +[HAPCameraBufferInfo parsedFromData:error:]
+ +[HAPCameraBufferInfoResponse parsedFromData:error:]
+ +[HAPCameraBufferInterval parsedFromData:error:]
+ +[HAPCameraBufferTypeWrapper parsedFromData:error:]
+ +[HAPCameraBufferUploadCommandRequest parsedFromData:error:]
+ +[HAPCameraBufferUploadCommandResponse parsedFromData:error:]
+ +[HAPCameraBufferUploadCommandTypeWrapper parsedFromData:error:]
+ +[HAPCameraBufferUploadStopActionWrapper parsedFromData:error:]
+ +[HAPCameraCapabilitiesResponse parsedFromData:error:]
+ +[HAPCameraClientCSR parsedFromData:error:]
+ +[HAPCameraClientCertificate parsedFromData:error:]
+ +[HAPCameraClientCertificateStatus parsedFromData:error:]
+ +[HAPCameraKey parsedFromData:error:]
+ +[HAPCameraKeyID parsedFromData:error:]
+ +[HAPCameraRecordingPublishingPoint parsedFromData:error:]
+ +[HAPCameraSensors parsedFromData:error:]
+ +[HAPCameraVideoQualityWrapper parsedFromData:error:]
+ +[HAPCameraVideoStreamCapabilities parsedFromData:error:]
+ +[HAPCameraZones parsedFromData:error:]
+ +[HAPPolygon parsedFromData:error:]
+ +[HAPRTPStreamingControlCommandWrapper parsedFromData:error:]
+ +[HAPRTPStreamingControlRequest parsedFromData:error:]
+ +[HAPRTPStreamingControlResponse parsedFromData:error:]
+ +[HAPRTPStreamingControlStatusWrapper parsedFromData:error:]
+ +[HAPSensorConfiguration parsedFromData:error:]
+ +[HAPSensorDimensions parsedFromData:error:]
+ +[HAPSupportedAudioStreamTiers parsedFromData:error:]
+ +[HAPSupportedVideoStreamTiers parsedFromData:error:]
+ +[HAPSystemKeychainStore _systemKeychainStoreSingleton]
+ +[HAPSystemKeychainStore keyCountProvider]
+ +[HAPSystemKeychainStore keyStore]
+ +[HAPVideoCodecTypeWrapper parsedFromData:error:]
+ +[HAPVideoStreamTier parsedFromData:error:]
+ +[HAPWebRTCICECandidate parsedFromData:error:]
+ +[HAPWebRTCOfferStatusWrapper parsedFromData:error:]
+ +[HAPWebRTCProvideAnswerRequest parsedFromData:error:]
+ +[HAPWebRTCReofferRequest parsedFromData:error:]
+ +[HAPWebRTCReofferResponse parsedFromData:error:]
+ +[HAPWebRTCSFrameConfiguration parsedFromData:error:]
+ +[HAPWebRTCSolicitOfferRequest parsedFromData:error:]
+ +[HAPWebRTCSolicitOfferResponse parsedFromData:error:]
+ +[HAPWebRTCStreamingControlRequest parsedFromData:error:]
+ +[HAPWebRTCStreamingControlResponse parsedFromData:error:]
+ +[HAPWebRTCStreamingControlStatusWrapper parsedFromData:error:]
+ +[HAPWebRTCStreamingStatusWrapper parsedFromData:error:]
+ +[HAPZoneDataV2 parsedFromData:error:]
+ +[NSError(HAPError) hapErrorWithCode:OSStatus:]
+ -[HAP2AccessoryServer _directlyUpdateConnectionState:withError:]
+ -[HAP2AccessoryServer _handleDiscoveredAccessories:withCompletionHandler:]
+ -[HAP2AccessoryServer _onDemandConnectionsAreEnabled]
+ -[HAP2AccessoryServer removedAccessoryKey]
+ -[HAP2AccessoryServer setRemovedAccessoryKey:]
+ -[HAP2AccessoryServer(Paired) _updateAccessories:]
+ -[HAP2AccessoryServer(Paired) updateConnectionState:withError:]
+ -[HAP2AccessoryServer(Unpaired) getPairingsWithRemovedAccessoryKey:completion:]
+ -[HAP2AccessoryServer(Unpaired) removeUnpairedAccessoryPairing:accessoryKey:completion:]
+ -[HAP2AccessoryServer(Unpaired) updateRemovedAccessoriesWithReason:accessoryKey:completion:]
+ -[HAP2AccessoryServerController _getPairingsCharacteristicForAccessory:error:]
+ -[HAP2AccessoryServerController managesConnectionStateExternally]
+ -[HAP2AccessoryServerCoordinator allowsRemovedAccessoryKeys]
+ -[HAP2AccessoryServerSecureTransportPairVerify _createStandardSecuritySession]
+ -[HAPAccessoryServer enableRemovedAccessoryKey:completionQueue:completion:]
+ -[HAPAccessoryServer removePairingsWithRemovedAccessoryKey:queue:completion:]
+ -[HAPAccessoryServer removedAccessoryKey]
+ -[HAPAccessoryServer setRemovedAccessoryKey:]
+ -[HAPAccessoryServerBrowser clearRemovedFromHome:]
+ -[HAPAccessoryServerBrowser pairSetupSession:pairSetupType:features:error:]
+ -[HAPAccessoryServerBrowser removedAccessoryIdentifiers]
+ -[HAPAccessoryServerBrowser setRemovedAccessoryIdentifiers:]
+ -[HAPAccessoryServerBrowser wasRemovedFromHome:]
+ -[HAPAccessoryServerHAP2Adapter discoverRemovedAccessoriesWithCompletion:]
+ -[HAPAccessoryServerHAP2Adapter enableRemovedAccessoryKey:completionQueue:completion:]
+ -[HAPAccessoryServerIP _establishSecureSessionAndListPairings:queue:completion:]
+ -[HAPAccessoryServerIP _establishSecureSessionAndListPairingsWithCompletionQueue:completion:]
+ -[HAPAccessoryServerIP _sendListPairingsWithData:queue:completion:]
+ -[HAPAccessoryServerIP pendingBonjourAdd]
+ -[HAPAccessoryServerIP setPendingBonjourAdd:]
+ -[HAPAudioCodecBitDepthWrapper copyWithZone:]
+ -[HAPAudioCodecBitDepthWrapper description]
+ -[HAPAudioCodecBitDepthWrapper initWithValue:]
+ -[HAPAudioCodecBitDepthWrapper init]
+ -[HAPAudioCodecBitDepthWrapper isEqual:]
+ -[HAPAudioCodecBitDepthWrapper parseFromData:error:]
+ -[HAPAudioCodecBitDepthWrapper serializeWithError:]
+ -[HAPAudioCodecBitDepthWrapper setValue:]
+ -[HAPAudioCodecBitDepthWrapper value]
+ -[HAPAudioStreamTier .cxx_destruct]
+ -[HAPAudioStreamTier bitDepth]
+ -[HAPAudioStreamTier copyWithZone:]
+ -[HAPAudioStreamTier description]
+ -[HAPAudioStreamTier identifier]
+ -[HAPAudioStreamTier initWithIdentifier:targetAverageBitrate:sampleRate:bitDepth:packetTime:numberOfChannels:]
+ -[HAPAudioStreamTier init]
+ -[HAPAudioStreamTier isEqual:]
+ -[HAPAudioStreamTier numberOfChannels]
+ -[HAPAudioStreamTier packetTime]
+ -[HAPAudioStreamTier parseFromData:error:]
+ -[HAPAudioStreamTier sampleRate]
+ -[HAPAudioStreamTier serializeWithError:]
+ -[HAPAudioStreamTier setBitDepth:]
+ -[HAPAudioStreamTier setIdentifier:]
+ -[HAPAudioStreamTier setNumberOfChannels:]
+ -[HAPAudioStreamTier setPacketTime:]
+ -[HAPAudioStreamTier setSampleRate:]
+ -[HAPAudioStreamTier setTargetAverageBitrate:]
+ -[HAPAudioStreamTier targetAverageBitrate]
+ -[HAPCameraBufferEvent .cxx_destruct]
+ -[HAPCameraBufferEvent CMAFSessionStart]
+ -[HAPCameraBufferEvent CMAFSessionStop]
+ -[HAPCameraBufferEvent copyWithZone:]
+ -[HAPCameraBufferEvent description]
+ -[HAPCameraBufferEvent initWithSequenceNumber:type:CMAFSessionStart:CMAFSessionStop:motion:]
+ -[HAPCameraBufferEvent init]
+ -[HAPCameraBufferEvent isEqual:]
+ -[HAPCameraBufferEvent motion]
+ -[HAPCameraBufferEvent parseFromData:error:]
+ -[HAPCameraBufferEvent sequenceNumber]
+ -[HAPCameraBufferEvent serializeWithError:]
+ -[HAPCameraBufferEvent setCMAFSessionStart:]
+ -[HAPCameraBufferEvent setCMAFSessionStop:]
+ -[HAPCameraBufferEvent setMotion:]
+ -[HAPCameraBufferEvent setSequenceNumber:]
+ -[HAPCameraBufferEvent setType:]
+ -[HAPCameraBufferEvent type]
+ -[HAPCameraBufferEventCMAFSessionStart .cxx_destruct]
+ -[HAPCameraBufferEventCMAFSessionStart CMAFSessionID]
+ -[HAPCameraBufferEventCMAFSessionStart copyWithZone:]
+ -[HAPCameraBufferEventCMAFSessionStart description]
+ -[HAPCameraBufferEventCMAFSessionStart initWithCMAFSessionID:]
+ -[HAPCameraBufferEventCMAFSessionStart init]
+ -[HAPCameraBufferEventCMAFSessionStart isEqual:]
+ -[HAPCameraBufferEventCMAFSessionStart parseFromData:error:]
+ -[HAPCameraBufferEventCMAFSessionStart serializeWithError:]
+ -[HAPCameraBufferEventCMAFSessionStart setCMAFSessionID:]
+ -[HAPCameraBufferEventCMAFSessionStop .cxx_destruct]
+ -[HAPCameraBufferEventCMAFSessionStop CMAFSessionID]
+ -[HAPCameraBufferEventCMAFSessionStop copyWithZone:]
+ -[HAPCameraBufferEventCMAFSessionStop description]
+ -[HAPCameraBufferEventCMAFSessionStop initWithCMAFSessionID:]
+ -[HAPCameraBufferEventCMAFSessionStop init]
+ -[HAPCameraBufferEventCMAFSessionStop isEqual:]
+ -[HAPCameraBufferEventCMAFSessionStop parseFromData:error:]
+ -[HAPCameraBufferEventCMAFSessionStop serializeWithError:]
+ -[HAPCameraBufferEventCMAFSessionStop setCMAFSessionID:]
+ -[HAPCameraBufferEventCommandRequest .cxx_destruct]
+ -[HAPCameraBufferEventCommandRequest command]
+ -[HAPCameraBufferEventCommandRequest copyWithZone:]
+ -[HAPCameraBufferEventCommandRequest description]
+ -[HAPCameraBufferEventCommandRequest initWithCommand:sequenceNumber:limit:]
+ -[HAPCameraBufferEventCommandRequest init]
+ -[HAPCameraBufferEventCommandRequest isEqual:]
+ -[HAPCameraBufferEventCommandRequest limit]
+ -[HAPCameraBufferEventCommandRequest parseFromData:error:]
+ -[HAPCameraBufferEventCommandRequest sequenceNumber]
+ -[HAPCameraBufferEventCommandRequest serializeWithError:]
+ -[HAPCameraBufferEventCommandRequest setCommand:]
+ -[HAPCameraBufferEventCommandRequest setLimit:]
+ -[HAPCameraBufferEventCommandRequest setSequenceNumber:]
+ -[HAPCameraBufferEventCommandResponse .cxx_destruct]
+ -[HAPCameraBufferEventCommandResponse copyWithZone:]
+ -[HAPCameraBufferEventCommandResponse description]
+ -[HAPCameraBufferEventCommandResponse events]
+ -[HAPCameraBufferEventCommandResponse initWithEvents:]
+ -[HAPCameraBufferEventCommandResponse init]
+ -[HAPCameraBufferEventCommandResponse isEqual:]
+ -[HAPCameraBufferEventCommandResponse parseFromData:error:]
+ -[HAPCameraBufferEventCommandResponse serializeWithError:]
+ -[HAPCameraBufferEventCommandResponse setEvents:]
+ -[HAPCameraBufferEventCommandTypeWrapper copyWithZone:]
+ -[HAPCameraBufferEventCommandTypeWrapper description]
+ -[HAPCameraBufferEventCommandTypeWrapper initWithValue:]
+ -[HAPCameraBufferEventCommandTypeWrapper init]
+ -[HAPCameraBufferEventCommandTypeWrapper isEqual:]
+ -[HAPCameraBufferEventCommandTypeWrapper parseFromData:error:]
+ -[HAPCameraBufferEventCommandTypeWrapper serializeWithError:]
+ -[HAPCameraBufferEventCommandTypeWrapper setValue:]
+ -[HAPCameraBufferEventCommandTypeWrapper value]
+ -[HAPCameraBufferEventMotion .cxx_destruct]
+ -[HAPCameraBufferEventMotion active]
+ -[HAPCameraBufferEventMotion copyWithZone:]
+ -[HAPCameraBufferEventMotion description]
+ -[HAPCameraBufferEventMotion initWithActive:]
+ -[HAPCameraBufferEventMotion init]
+ -[HAPCameraBufferEventMotion isEqual:]
+ -[HAPCameraBufferEventMotion parseFromData:error:]
+ -[HAPCameraBufferEventMotion serializeWithError:]
+ -[HAPCameraBufferEventMotion setActive:]
+ -[HAPCameraBufferEventTypeWrapper copyWithZone:]
+ -[HAPCameraBufferEventTypeWrapper description]
+ -[HAPCameraBufferEventTypeWrapper initWithValue:]
+ -[HAPCameraBufferEventTypeWrapper init]
+ -[HAPCameraBufferEventTypeWrapper isEqual:]
+ -[HAPCameraBufferEventTypeWrapper parseFromData:error:]
+ -[HAPCameraBufferEventTypeWrapper serializeWithError:]
+ -[HAPCameraBufferEventTypeWrapper setValue:]
+ -[HAPCameraBufferEventTypeWrapper value]
+ -[HAPCameraBufferInfo .cxx_destruct]
+ -[HAPCameraBufferInfo copyWithZone:]
+ -[HAPCameraBufferInfo description]
+ -[HAPCameraBufferInfo identifier]
+ -[HAPCameraBufferInfo initWithIdentifier:type:intervals:]
+ -[HAPCameraBufferInfo init]
+ -[HAPCameraBufferInfo intervals]
+ -[HAPCameraBufferInfo isEqual:]
+ -[HAPCameraBufferInfo parseFromData:error:]
+ -[HAPCameraBufferInfo serializeWithError:]
+ -[HAPCameraBufferInfo setIdentifier:]
+ -[HAPCameraBufferInfo setIntervals:]
+ -[HAPCameraBufferInfo setType:]
+ -[HAPCameraBufferInfo type]
+ -[HAPCameraBufferInfoResponse .cxx_destruct]
+ -[HAPCameraBufferInfoResponse buffers]
+ -[HAPCameraBufferInfoResponse copyWithZone:]
+ -[HAPCameraBufferInfoResponse description]
+ -[HAPCameraBufferInfoResponse initWithVersion:buffers:]
+ -[HAPCameraBufferInfoResponse init]
+ -[HAPCameraBufferInfoResponse isEqual:]
+ -[HAPCameraBufferInfoResponse parseFromData:error:]
+ -[HAPCameraBufferInfoResponse serializeWithError:]
+ -[HAPCameraBufferInfoResponse setBuffers:]
+ -[HAPCameraBufferInfoResponse setVersion:]
+ -[HAPCameraBufferInfoResponse version]
+ -[HAPCameraBufferInterval .cxx_destruct]
+ -[HAPCameraBufferInterval copyWithZone:]
+ -[HAPCameraBufferInterval count]
+ -[HAPCameraBufferInterval description]
+ -[HAPCameraBufferInterval initWithSequenceNumber:count:]
+ -[HAPCameraBufferInterval init]
+ -[HAPCameraBufferInterval isEqual:]
+ -[HAPCameraBufferInterval parseFromData:error:]
+ -[HAPCameraBufferInterval sequenceNumber]
+ -[HAPCameraBufferInterval serializeWithError:]
+ -[HAPCameraBufferInterval setCount:]
+ -[HAPCameraBufferInterval setSequenceNumber:]
+ -[HAPCameraBufferTypeWrapper copyWithZone:]
+ -[HAPCameraBufferTypeWrapper description]
+ -[HAPCameraBufferTypeWrapper initWithValue:]
+ -[HAPCameraBufferTypeWrapper init]
+ -[HAPCameraBufferTypeWrapper isEqual:]
+ -[HAPCameraBufferTypeWrapper parseFromData:error:]
+ -[HAPCameraBufferTypeWrapper serializeWithError:]
+ -[HAPCameraBufferTypeWrapper setValue:]
+ -[HAPCameraBufferTypeWrapper value]
+ -[HAPCameraBufferUploadCommandRequest .cxx_destruct]
+ -[HAPCameraBufferUploadCommandRequest command]
+ -[HAPCameraBufferUploadCommandRequest copyWithZone:]
+ -[HAPCameraBufferUploadCommandRequest description]
+ -[HAPCameraBufferUploadCommandRequest initWithSessionID:command:start:stop:stopAction:]
+ -[HAPCameraBufferUploadCommandRequest init]
+ -[HAPCameraBufferUploadCommandRequest isEqual:]
+ -[HAPCameraBufferUploadCommandRequest parseFromData:error:]
+ -[HAPCameraBufferUploadCommandRequest serializeWithError:]
+ -[HAPCameraBufferUploadCommandRequest sessionID]
+ -[HAPCameraBufferUploadCommandRequest setCommand:]
+ -[HAPCameraBufferUploadCommandRequest setSessionID:]
+ -[HAPCameraBufferUploadCommandRequest setStart:]
+ -[HAPCameraBufferUploadCommandRequest setStop:]
+ -[HAPCameraBufferUploadCommandRequest setStopAction:]
+ -[HAPCameraBufferUploadCommandRequest start]
+ -[HAPCameraBufferUploadCommandRequest stopAction]
+ -[HAPCameraBufferUploadCommandRequest stop]
+ -[HAPCameraBufferUploadCommandResponse .cxx_destruct]
+ -[HAPCameraBufferUploadCommandResponse clipID]
+ -[HAPCameraBufferUploadCommandResponse copyWithZone:]
+ -[HAPCameraBufferUploadCommandResponse description]
+ -[HAPCameraBufferUploadCommandResponse initWithClipID:]
+ -[HAPCameraBufferUploadCommandResponse init]
+ -[HAPCameraBufferUploadCommandResponse isEqual:]
+ -[HAPCameraBufferUploadCommandResponse parseFromData:error:]
+ -[HAPCameraBufferUploadCommandResponse serializeWithError:]
+ -[HAPCameraBufferUploadCommandResponse setClipID:]
+ -[HAPCameraBufferUploadCommandTypeWrapper copyWithZone:]
+ -[HAPCameraBufferUploadCommandTypeWrapper description]
+ -[HAPCameraBufferUploadCommandTypeWrapper initWithValue:]
+ -[HAPCameraBufferUploadCommandTypeWrapper init]
+ -[HAPCameraBufferUploadCommandTypeWrapper isEqual:]
+ -[HAPCameraBufferUploadCommandTypeWrapper parseFromData:error:]
+ -[HAPCameraBufferUploadCommandTypeWrapper serializeWithError:]
+ -[HAPCameraBufferUploadCommandTypeWrapper setValue:]
+ -[HAPCameraBufferUploadCommandTypeWrapper value]
+ -[HAPCameraBufferUploadStopActionWrapper copyWithZone:]
+ -[HAPCameraBufferUploadStopActionWrapper description]
+ -[HAPCameraBufferUploadStopActionWrapper initWithValue:]
+ -[HAPCameraBufferUploadStopActionWrapper init]
+ -[HAPCameraBufferUploadStopActionWrapper isEqual:]
+ -[HAPCameraBufferUploadStopActionWrapper parseFromData:error:]
+ -[HAPCameraBufferUploadStopActionWrapper serializeWithError:]
+ -[HAPCameraBufferUploadStopActionWrapper setValue:]
+ -[HAPCameraBufferUploadStopActionWrapper value]
+ -[HAPCameraCapabilitiesResponse .cxx_destruct]
+ -[HAPCameraCapabilitiesResponse cameraSensors]
+ -[HAPCameraCapabilitiesResponse copyWithZone:]
+ -[HAPCameraCapabilitiesResponse description]
+ -[HAPCameraCapabilitiesResponse initWithVersion:videoStreamCapabilities:cameraSensors:]
+ -[HAPCameraCapabilitiesResponse init]
+ -[HAPCameraCapabilitiesResponse isEqual:]
+ -[HAPCameraCapabilitiesResponse parseFromData:error:]
+ -[HAPCameraCapabilitiesResponse serializeWithError:]
+ -[HAPCameraCapabilitiesResponse setCameraSensors:]
+ -[HAPCameraCapabilitiesResponse setVersion:]
+ -[HAPCameraCapabilitiesResponse setVideoStreamCapabilities:]
+ -[HAPCameraCapabilitiesResponse version]
+ -[HAPCameraCapabilitiesResponse videoStreamCapabilities]
+ -[HAPCameraClientCSR .cxx_destruct]
+ -[HAPCameraClientCSR CSR]
+ -[HAPCameraClientCSR copyWithZone:]
+ -[HAPCameraClientCSR description]
+ -[HAPCameraClientCSR initWithCSR:]
+ -[HAPCameraClientCSR init]
+ -[HAPCameraClientCSR isEqual:]
+ -[HAPCameraClientCSR parseFromData:error:]
+ -[HAPCameraClientCSR serializeWithError:]
+ -[HAPCameraClientCSR setCSR:]
+ -[HAPCameraClientCertificate .cxx_destruct]
+ -[HAPCameraClientCertificate CA]
+ -[HAPCameraClientCertificate clientCertificate]
+ -[HAPCameraClientCertificate copyWithZone:]
+ -[HAPCameraClientCertificate description]
+ -[HAPCameraClientCertificate initWithClientCertificate:CA:]
+ -[HAPCameraClientCertificate init]
+ -[HAPCameraClientCertificate isEqual:]
+ -[HAPCameraClientCertificate parseFromData:error:]
+ -[HAPCameraClientCertificate serializeWithError:]
+ -[HAPCameraClientCertificate setCA:]
+ -[HAPCameraClientCertificate setClientCertificate:]
+ -[HAPCameraClientCertificateStatus .cxx_destruct]
+ -[HAPCameraClientCertificateStatus copyWithZone:]
+ -[HAPCameraClientCertificateStatus description]
+ -[HAPCameraClientCertificateStatus initWithNeedsUpdate:]
+ -[HAPCameraClientCertificateStatus init]
+ -[HAPCameraClientCertificateStatus isEqual:]
+ -[HAPCameraClientCertificateStatus needsUpdate]
+ -[HAPCameraClientCertificateStatus parseFromData:error:]
+ -[HAPCameraClientCertificateStatus serializeWithError:]
+ -[HAPCameraClientCertificateStatus setNeedsUpdate:]
+ -[HAPCameraKey .cxx_destruct]
+ -[HAPCameraKey copyWithZone:]
+ -[HAPCameraKey description]
+ -[HAPCameraKey initWithKey:keyNumber:]
+ -[HAPCameraKey init]
+ -[HAPCameraKey isEqual:]
+ -[HAPCameraKey keyNumber]
+ -[HAPCameraKey key]
+ -[HAPCameraKey parseFromData:error:]
+ -[HAPCameraKey serializeWithError:]
+ -[HAPCameraKey setKey:]
+ -[HAPCameraKey setKeyNumber:]
+ -[HAPCameraKeyID .cxx_destruct]
+ -[HAPCameraKeyID copyWithZone:]
+ -[HAPCameraKeyID description]
+ -[HAPCameraKeyID initWithKeyID:]
+ -[HAPCameraKeyID init]
+ -[HAPCameraKeyID isEqual:]
+ -[HAPCameraKeyID keyID]
+ -[HAPCameraKeyID parseFromData:error:]
+ -[HAPCameraKeyID serializeWithError:]
+ -[HAPCameraKeyID setKeyID:]
+ -[HAPCameraRecordingPublishingPoint .cxx_destruct]
+ -[HAPCameraRecordingPublishingPoint URL]
+ -[HAPCameraRecordingPublishingPoint copyWithZone:]
+ -[HAPCameraRecordingPublishingPoint description]
+ -[HAPCameraRecordingPublishingPoint initWithURL:serverCertificate:]
+ -[HAPCameraRecordingPublishingPoint init]
+ -[HAPCameraRecordingPublishingPoint isEqual:]
+ -[HAPCameraRecordingPublishingPoint parseFromData:error:]
+ -[HAPCameraRecordingPublishingPoint serializeWithError:]
+ -[HAPCameraRecordingPublishingPoint serverCertificate]
+ -[HAPCameraRecordingPublishingPoint setServerCertificate:]
+ -[HAPCameraRecordingPublishingPoint setURL:]
+ -[HAPCameraSensors .cxx_destruct]
+ -[HAPCameraSensors cameraSensors]
+ -[HAPCameraSensors copyWithZone:]
+ -[HAPCameraSensors description]
+ -[HAPCameraSensors initWithCameraSensors:]
+ -[HAPCameraSensors init]
+ -[HAPCameraSensors isEqual:]
+ -[HAPCameraSensors parseFromData:error:]
+ -[HAPCameraSensors serializeWithError:]
+ -[HAPCameraSensors setCameraSensors:]
+ -[HAPCameraVideoQualityWrapper copyWithZone:]
+ -[HAPCameraVideoQualityWrapper description]
+ -[HAPCameraVideoQualityWrapper initWithValue:]
+ -[HAPCameraVideoQualityWrapper init]
+ -[HAPCameraVideoQualityWrapper isEqual:]
+ -[HAPCameraVideoQualityWrapper parseFromData:error:]
+ -[HAPCameraVideoQualityWrapper serializeWithError:]
+ -[HAPCameraVideoQualityWrapper setValue:]
+ -[HAPCameraVideoQualityWrapper value]
+ -[HAPCameraVideoStreamCapabilities .cxx_destruct]
+ -[HAPCameraVideoStreamCapabilities averageBitrate]
+ -[HAPCameraVideoStreamCapabilities copyWithZone:]
+ -[HAPCameraVideoStreamCapabilities description]
+ -[HAPCameraVideoStreamCapabilities framesPerSecond]
+ -[HAPCameraVideoStreamCapabilities height]
+ -[HAPCameraVideoStreamCapabilities identifier]
+ -[HAPCameraVideoStreamCapabilities initWithIdentifier:quality:width:height:framesPerSecond:averageBitrate:peakBitrate:]
+ -[HAPCameraVideoStreamCapabilities init]
+ -[HAPCameraVideoStreamCapabilities isEqual:]
+ -[HAPCameraVideoStreamCapabilities parseFromData:error:]
+ -[HAPCameraVideoStreamCapabilities peakBitrate]
+ -[HAPCameraVideoStreamCapabilities quality]
+ -[HAPCameraVideoStreamCapabilities serializeWithError:]
+ -[HAPCameraVideoStreamCapabilities setAverageBitrate:]
+ -[HAPCameraVideoStreamCapabilities setFramesPerSecond:]
+ -[HAPCameraVideoStreamCapabilities setHeight:]
+ -[HAPCameraVideoStreamCapabilities setIdentifier:]
+ -[HAPCameraVideoStreamCapabilities setPeakBitrate:]
+ -[HAPCameraVideoStreamCapabilities setQuality:]
+ -[HAPCameraVideoStreamCapabilities setWidth:]
+ -[HAPCameraVideoStreamCapabilities width]
+ -[HAPCameraZones .cxx_destruct]
+ -[HAPCameraZones copyWithZone:]
+ -[HAPCameraZones description]
+ -[HAPCameraZones initWithZoneDataVersion:zoneData:]
+ -[HAPCameraZones init]
+ -[HAPCameraZones isEqual:]
+ -[HAPCameraZones parseFromData:error:]
+ -[HAPCameraZones serializeWithError:]
+ -[HAPCameraZones setZoneData:]
+ -[HAPCameraZones setZoneDataVersion:]
+ -[HAPCameraZones zoneDataVersion]
+ -[HAPCameraZones zoneData]
+ -[HAPKeychainItem revision]
+ -[HAPPolygon .cxx_destruct]
+ -[HAPPolygon copyWithZone:]
+ -[HAPPolygon count]
+ -[HAPPolygon description]
+ -[HAPPolygon identifier]
+ -[HAPPolygon initWithIdentifier:count:vertices:]
+ -[HAPPolygon init]
+ -[HAPPolygon isEqual:]
+ -[HAPPolygon parseFromData:error:]
+ -[HAPPolygon serializeWithError:]
+ -[HAPPolygon setCount:]
+ -[HAPPolygon setIdentifier:]
+ -[HAPPolygon setVertices:]
+ -[HAPPolygon vertices]
+ -[HAPRTPStreamingControlCommandWrapper copyWithZone:]
+ -[HAPRTPStreamingControlCommandWrapper description]
+ -[HAPRTPStreamingControlCommandWrapper initWithValue:]
+ -[HAPRTPStreamingControlCommandWrapper init]
+ -[HAPRTPStreamingControlCommandWrapper isEqual:]
+ -[HAPRTPStreamingControlCommandWrapper parseFromData:error:]
+ -[HAPRTPStreamingControlCommandWrapper serializeWithError:]
+ -[HAPRTPStreamingControlCommandWrapper setValue:]
+ -[HAPRTPStreamingControlCommandWrapper value]
+ -[HAPRTPStreamingControlRequest .cxx_destruct]
+ -[HAPRTPStreamingControlRequest audioSSRC]
+ -[HAPRTPStreamingControlRequest audioTier]
+ -[HAPRTPStreamingControlRequest command]
+ -[HAPRTPStreamingControlRequest copyWithZone:]
+ -[HAPRTPStreamingControlRequest description]
+ -[HAPRTPStreamingControlRequest initWithSessionIdentifier:command:videoTier:videoSSRC:audioTier:audioSSRC:]
+ -[HAPRTPStreamingControlRequest init]
+ -[HAPRTPStreamingControlRequest isEqual:]
+ -[HAPRTPStreamingControlRequest parseFromData:error:]
+ -[HAPRTPStreamingControlRequest serializeWithError:]
+ -[HAPRTPStreamingControlRequest sessionIdentifier]
+ -[HAPRTPStreamingControlRequest setAudioSSRC:]
+ -[HAPRTPStreamingControlRequest setAudioTier:]
+ -[HAPRTPStreamingControlRequest setCommand:]
+ -[HAPRTPStreamingControlRequest setSessionIdentifier:]
+ -[HAPRTPStreamingControlRequest setVideoSSRC:]
+ -[HAPRTPStreamingControlRequest setVideoTier:]
+ -[HAPRTPStreamingControlRequest videoSSRC]
+ -[HAPRTPStreamingControlRequest videoTier]
+ -[HAPRTPStreamingControlResponse .cxx_destruct]
+ -[HAPRTPStreamingControlResponse copyWithZone:]
+ -[HAPRTPStreamingControlResponse description]
+ -[HAPRTPStreamingControlResponse initWithSessionIdentifier:status:]
+ -[HAPRTPStreamingControlResponse init]
+ -[HAPRTPStreamingControlResponse isEqual:]
+ -[HAPRTPStreamingControlResponse parseFromData:error:]
+ -[HAPRTPStreamingControlResponse serializeWithError:]
+ -[HAPRTPStreamingControlResponse sessionIdentifier]
+ -[HAPRTPStreamingControlResponse setSessionIdentifier:]
+ -[HAPRTPStreamingControlResponse setStatus:]
+ -[HAPRTPStreamingControlResponse status]
+ -[HAPRTPStreamingControlStatusWrapper copyWithZone:]
+ -[HAPRTPStreamingControlStatusWrapper description]
+ -[HAPRTPStreamingControlStatusWrapper initWithValue:]
+ -[HAPRTPStreamingControlStatusWrapper init]
+ -[HAPRTPStreamingControlStatusWrapper isEqual:]
+ -[HAPRTPStreamingControlStatusWrapper parseFromData:error:]
+ -[HAPRTPStreamingControlStatusWrapper serializeWithError:]
+ -[HAPRTPStreamingControlStatusWrapper setValue:]
+ -[HAPRTPStreamingControlStatusWrapper value]
+ -[HAPSensorConfiguration .cxx_destruct]
+ -[HAPSensorConfiguration copyWithZone:]
+ -[HAPSensorConfiguration description]
+ -[HAPSensorConfiguration initWithSensorDimensions:]
+ -[HAPSensorConfiguration init]
+ -[HAPSensorConfiguration isEqual:]
+ -[HAPSensorConfiguration parseFromData:error:]
+ -[HAPSensorConfiguration sensorDimensions]
+ -[HAPSensorConfiguration serializeWithError:]
+ -[HAPSensorConfiguration setSensorDimensions:]
+ -[HAPSensorDimensions .cxx_destruct]
+ -[HAPSensorDimensions copyWithZone:]
+ -[HAPSensorDimensions description]
+ -[HAPSensorDimensions height]
+ -[HAPSensorDimensions initWithWidth:height:]
+ -[HAPSensorDimensions init]
+ -[HAPSensorDimensions isEqual:]
+ -[HAPSensorDimensions parseFromData:error:]
+ -[HAPSensorDimensions serializeWithError:]
+ -[HAPSensorDimensions setHeight:]
+ -[HAPSensorDimensions setWidth:]
+ -[HAPSensorDimensions width]
+ -[HAPSupportedAudioStreamTiers .cxx_destruct]
+ -[HAPSupportedAudioStreamTiers codec]
+ -[HAPSupportedAudioStreamTiers copyWithZone:]
+ -[HAPSupportedAudioStreamTiers description]
+ -[HAPSupportedAudioStreamTiers initWithCodec:payloadType:tiers:]
+ -[HAPSupportedAudioStreamTiers init]
+ -[HAPSupportedAudioStreamTiers isEqual:]
+ -[HAPSupportedAudioStreamTiers parseFromData:error:]
+ -[HAPSupportedAudioStreamTiers payloadType]
+ -[HAPSupportedAudioStreamTiers serializeWithError:]
+ -[HAPSupportedAudioStreamTiers setCodec:]
+ -[HAPSupportedAudioStreamTiers setPayloadType:]
+ -[HAPSupportedAudioStreamTiers setTiers:]
+ -[HAPSupportedAudioStreamTiers tiers]
+ -[HAPSupportedVideoStreamTiers .cxx_destruct]
+ -[HAPSupportedVideoStreamTiers codec]
+ -[HAPSupportedVideoStreamTiers copyWithZone:]
+ -[HAPSupportedVideoStreamTiers description]
+ -[HAPSupportedVideoStreamTiers initWithCodec:payloadType:tiers:]
+ -[HAPSupportedVideoStreamTiers init]
+ -[HAPSupportedVideoStreamTiers isEqual:]
+ -[HAPSupportedVideoStreamTiers parseFromData:error:]
+ -[HAPSupportedVideoStreamTiers payloadType]
+ -[HAPSupportedVideoStreamTiers serializeWithError:]
+ -[HAPSupportedVideoStreamTiers setCodec:]
+ -[HAPSupportedVideoStreamTiers setPayloadType:]
+ -[HAPSupportedVideoStreamTiers setTiers:]
+ -[HAPSupportedVideoStreamTiers tiers]
+ -[HAPSystemKeychainStore _newLowestUUIDUsernameForHH2ControllerKey]
+ -[HAPSystemKeychainStore _preferredHH2ControllerKey]
+ -[HAPSystemKeychainStore allowsRemovedAccessoryKeys]
+ -[HAPSystemKeychainStore clearRemovedAccessoryKeysPriorToTime:error:]
+ -[HAPSystemKeychainStore cloneRemovedAccessoryKeyForName:iCloudIdentifier:error:]
+ -[HAPSystemKeychainStore dataSource]
+ -[HAPSystemKeychainStore deleteRemovedAccessoryKeyForName:error:]
+ -[HAPSystemKeychainStore hh2KeychainItemWithIdentifier:]
+ -[HAPSystemKeychainStore initWithDataSource:]
+ -[HAPSystemKeychainStore readPublicKeyForRemovedAccessoryName:iCloudIdentifier:error:]
+ -[HAPSystemKeychainStoreDefaultDataSource isHH2KeyRollEnabled]
+ -[HAPVideoCodecTypeWrapper copyWithZone:]
+ -[HAPVideoCodecTypeWrapper description]
+ -[HAPVideoCodecTypeWrapper initWithValue:]
+ -[HAPVideoCodecTypeWrapper init]
+ -[HAPVideoCodecTypeWrapper isEqual:]
+ -[HAPVideoCodecTypeWrapper parseFromData:error:]
+ -[HAPVideoCodecTypeWrapper serializeWithError:]
+ -[HAPVideoCodecTypeWrapper setValue:]
+ -[HAPVideoCodecTypeWrapper value]
+ -[HAPVideoStreamTier .cxx_destruct]
+ -[HAPVideoStreamTier copyWithZone:]
+ -[HAPVideoStreamTier description]
+ -[HAPVideoStreamTier frameRate]
+ -[HAPVideoStreamTier height]
+ -[HAPVideoStreamTier identifier]
+ -[HAPVideoStreamTier initWithIdentifier:quality:targetAverageBitrate:width:height:frameRate:]
+ -[HAPVideoStreamTier init]
+ -[HAPVideoStreamTier isEqual:]
+ -[HAPVideoStreamTier parseFromData:error:]
+ -[HAPVideoStreamTier quality]
+ -[HAPVideoStreamTier serializeWithError:]
+ -[HAPVideoStreamTier setFrameRate:]
+ -[HAPVideoStreamTier setHeight:]
+ -[HAPVideoStreamTier setIdentifier:]
+ -[HAPVideoStreamTier setQuality:]
+ -[HAPVideoStreamTier setTargetAverageBitrate:]
+ -[HAPVideoStreamTier setWidth:]
+ -[HAPVideoStreamTier targetAverageBitrate]
+ -[HAPVideoStreamTier width]
+ -[HAPWACAccessoryBrowser _completeRefreshScanWithResult:]
+ -[HAPWACAccessoryBrowser _handleRefreshScanResults:status:]
+ -[HAPWACAccessoryBrowser _refreshScanResultForSSID:completion:]
+ -[HAPWACAccessoryBrowser lastScanUptime]
+ -[HAPWACAccessoryBrowser refreshScanCompletion]
+ -[HAPWACAccessoryBrowser refreshScanResultForSSID:completion:]
+ -[HAPWACAccessoryBrowser refreshingScanSSID]
+ -[HAPWACAccessoryBrowser setLastScanUptime:]
+ -[HAPWACAccessoryBrowser setRefreshScanCompletion:]
+ -[HAPWACAccessoryBrowser setRefreshingScanSSID:]
+ -[HAPWACAccessoryBrowser timeSinceLastScan]
+ -[HAPWebRTCICECandidate .cxx_destruct]
+ -[HAPWebRTCICECandidate SDPMLineIndex]
+ -[HAPWebRTCICECandidate SDPMid]
+ -[HAPWebRTCICECandidate candidate]
+ -[HAPWebRTCICECandidate copyWithZone:]
+ -[HAPWebRTCICECandidate description]
+ -[HAPWebRTCICECandidate initWithCandidate:SDPMid:SDPMLineIndex:]
+ -[HAPWebRTCICECandidate init]
+ -[HAPWebRTCICECandidate isEqual:]
+ -[HAPWebRTCICECandidate parseFromData:error:]
+ -[HAPWebRTCICECandidate serializeWithError:]
+ -[HAPWebRTCICECandidate setCandidate:]
+ -[HAPWebRTCICECandidate setSDPMLineIndex:]
+ -[HAPWebRTCICECandidate setSDPMid:]
+ -[HAPWebRTCOfferStatusWrapper copyWithZone:]
+ -[HAPWebRTCOfferStatusWrapper description]
+ -[HAPWebRTCOfferStatusWrapper initWithValue:]
+ -[HAPWebRTCOfferStatusWrapper init]
+ -[HAPWebRTCOfferStatusWrapper isEqual:]
+ -[HAPWebRTCOfferStatusWrapper parseFromData:error:]
+ -[HAPWebRTCOfferStatusWrapper serializeWithError:]
+ -[HAPWebRTCOfferStatusWrapper setValue:]
+ -[HAPWebRTCOfferStatusWrapper value]
+ -[HAPWebRTCProvideAnswerRequest .cxx_destruct]
+ -[HAPWebRTCProvideAnswerRequest SDPAnswer]
+ -[HAPWebRTCProvideAnswerRequest additionalCandidates]
+ -[HAPWebRTCProvideAnswerRequest copyWithZone:]
+ -[HAPWebRTCProvideAnswerRequest description]
+ -[HAPWebRTCProvideAnswerRequest initWithSessionIdentifier:SDPAnswer:additionalCandidates:]
+ -[HAPWebRTCProvideAnswerRequest init]
+ -[HAPWebRTCProvideAnswerRequest isEqual:]
+ -[HAPWebRTCProvideAnswerRequest parseFromData:error:]
+ -[HAPWebRTCProvideAnswerRequest serializeWithError:]
+ -[HAPWebRTCProvideAnswerRequest sessionIdentifier]
+ -[HAPWebRTCProvideAnswerRequest setAdditionalCandidates:]
+ -[HAPWebRTCProvideAnswerRequest setSDPAnswer:]
+ -[HAPWebRTCProvideAnswerRequest setSessionIdentifier:]
+ -[HAPWebRTCReofferRequest .cxx_destruct]
+ -[HAPWebRTCReofferRequest SDPOffer]
+ -[HAPWebRTCReofferRequest SFrameConfiguration]
+ -[HAPWebRTCReofferRequest copyWithZone:]
+ -[HAPWebRTCReofferRequest description]
+ -[HAPWebRTCReofferRequest initWithSessionIdentifier:SDPOffer:SFrameConfiguration:]
+ -[HAPWebRTCReofferRequest init]
+ -[HAPWebRTCReofferRequest isEqual:]
+ -[HAPWebRTCReofferRequest parseFromData:error:]
+ -[HAPWebRTCReofferRequest serializeWithError:]
+ -[HAPWebRTCReofferRequest sessionIdentifier]
+ -[HAPWebRTCReofferRequest setSDPOffer:]
+ -[HAPWebRTCReofferRequest setSFrameConfiguration:]
+ -[HAPWebRTCReofferRequest setSessionIdentifier:]
+ -[HAPWebRTCReofferResponse .cxx_destruct]
+ -[HAPWebRTCReofferResponse SDPAnswer]
+ -[HAPWebRTCReofferResponse copyWithZone:]
+ -[HAPWebRTCReofferResponse description]
+ -[HAPWebRTCReofferResponse initWithSessionIdentifier:SDPAnswer:status:]
+ -[HAPWebRTCReofferResponse init]
+ -[HAPWebRTCReofferResponse isEqual:]
+ -[HAPWebRTCReofferResponse parseFromData:error:]
+ -[HAPWebRTCReofferResponse serializeWithError:]
+ -[HAPWebRTCReofferResponse sessionIdentifier]
+ -[HAPWebRTCReofferResponse setSDPAnswer:]
+ -[HAPWebRTCReofferResponse setSessionIdentifier:]
+ -[HAPWebRTCReofferResponse setStatus:]
+ -[HAPWebRTCReofferResponse status]
+ -[HAPWebRTCSFrameConfiguration .cxx_destruct]
+ -[HAPWebRTCSFrameConfiguration audioCipherSuite]
+ -[HAPWebRTCSFrameConfiguration baseKey]
+ -[HAPWebRTCSFrameConfiguration copyWithZone:]
+ -[HAPWebRTCSFrameConfiguration description]
+ -[HAPWebRTCSFrameConfiguration initWithAudioCipherSuite:videoCipherSuite:baseKey:keyID:ratchetBits:ratchetTime:]
+ -[HAPWebRTCSFrameConfiguration init]
+ -[HAPWebRTCSFrameConfiguration isEqual:]
+ -[HAPWebRTCSFrameConfiguration keyID]
+ -[HAPWebRTCSFrameConfiguration parseFromData:error:]
+ -[HAPWebRTCSFrameConfiguration ratchetBits]
+ -[HAPWebRTCSFrameConfiguration ratchetTime]
+ -[HAPWebRTCSFrameConfiguration serializeWithError:]
+ -[HAPWebRTCSFrameConfiguration setAudioCipherSuite:]
+ -[HAPWebRTCSFrameConfiguration setBaseKey:]
+ -[HAPWebRTCSFrameConfiguration setKeyID:]
+ -[HAPWebRTCSFrameConfiguration setRatchetBits:]
+ -[HAPWebRTCSFrameConfiguration setRatchetTime:]
+ -[HAPWebRTCSFrameConfiguration setVideoCipherSuite:]
+ -[HAPWebRTCSFrameConfiguration videoCipherSuite]
+ -[HAPWebRTCSolicitOfferRequest .cxx_destruct]
+ -[HAPWebRTCSolicitOfferRequest SFrameConfiguration]
+ -[HAPWebRTCSolicitOfferRequest copyWithZone:]
+ -[HAPWebRTCSolicitOfferRequest description]
+ -[HAPWebRTCSolicitOfferRequest initWithSFrameConfiguration:]
+ -[HAPWebRTCSolicitOfferRequest init]
+ -[HAPWebRTCSolicitOfferRequest isEqual:]
+ -[HAPWebRTCSolicitOfferRequest parseFromData:error:]
+ -[HAPWebRTCSolicitOfferRequest serializeWithError:]
+ -[HAPWebRTCSolicitOfferRequest setSFrameConfiguration:]
+ -[HAPWebRTCSolicitOfferResponse .cxx_destruct]
+ -[HAPWebRTCSolicitOfferResponse KID]
+ -[HAPWebRTCSolicitOfferResponse SDPOffer]
+ -[HAPWebRTCSolicitOfferResponse additionalCandidates]
+ -[HAPWebRTCSolicitOfferResponse copyWithZone:]
+ -[HAPWebRTCSolicitOfferResponse description]
+ -[HAPWebRTCSolicitOfferResponse initWithSessionIdentifier:SDPOffer:additionalCandidates:status:KID:]
+ -[HAPWebRTCSolicitOfferResponse init]
+ -[HAPWebRTCSolicitOfferResponse isEqual:]
+ -[HAPWebRTCSolicitOfferResponse parseFromData:error:]
+ -[HAPWebRTCSolicitOfferResponse serializeWithError:]
+ -[HAPWebRTCSolicitOfferResponse sessionIdentifier]
+ -[HAPWebRTCSolicitOfferResponse setAdditionalCandidates:]
+ -[HAPWebRTCSolicitOfferResponse setKID:]
+ -[HAPWebRTCSolicitOfferResponse setSDPOffer:]
+ -[HAPWebRTCSolicitOfferResponse setSessionIdentifier:]
+ -[HAPWebRTCSolicitOfferResponse setStatus:]
+ -[HAPWebRTCSolicitOfferResponse status]
+ -[HAPWebRTCStreamingControlRequest .cxx_destruct]
+ -[HAPWebRTCStreamingControlRequest copyWithZone:]
+ -[HAPWebRTCStreamingControlRequest description]
+ -[HAPWebRTCStreamingControlRequest initWithSessionIdentifier:]
+ -[HAPWebRTCStreamingControlRequest init]
+ -[HAPWebRTCStreamingControlRequest isEqual:]
+ -[HAPWebRTCStreamingControlRequest parseFromData:error:]
+ -[HAPWebRTCStreamingControlRequest serializeWithError:]
+ -[HAPWebRTCStreamingControlRequest sessionIdentifier]
+ -[HAPWebRTCStreamingControlRequest setSessionIdentifier:]
+ -[HAPWebRTCStreamingControlResponse .cxx_destruct]
+ -[HAPWebRTCStreamingControlResponse copyWithZone:]
+ -[HAPWebRTCStreamingControlResponse description]
+ -[HAPWebRTCStreamingControlResponse initWithSessionIdentifier:status:]
+ -[HAPWebRTCStreamingControlResponse init]
+ -[HAPWebRTCStreamingControlResponse isEqual:]
+ -[HAPWebRTCStreamingControlResponse parseFromData:error:]
+ -[HAPWebRTCStreamingControlResponse serializeWithError:]
+ -[HAPWebRTCStreamingControlResponse sessionIdentifier]
+ -[HAPWebRTCStreamingControlResponse setSessionIdentifier:]
+ -[HAPWebRTCStreamingControlResponse setStatus:]
+ -[HAPWebRTCStreamingControlResponse status]
+ -[HAPWebRTCStreamingControlStatusWrapper copyWithZone:]
+ -[HAPWebRTCStreamingControlStatusWrapper description]
+ -[HAPWebRTCStreamingControlStatusWrapper initWithValue:]
+ -[HAPWebRTCStreamingControlStatusWrapper init]
+ -[HAPWebRTCStreamingControlStatusWrapper isEqual:]
+ -[HAPWebRTCStreamingControlStatusWrapper parseFromData:error:]
+ -[HAPWebRTCStreamingControlStatusWrapper serializeWithError:]
+ -[HAPWebRTCStreamingControlStatusWrapper setValue:]
+ -[HAPWebRTCStreamingControlStatusWrapper value]
+ -[HAPWebRTCStreamingStatusWrapper copyWithZone:]
+ -[HAPWebRTCStreamingStatusWrapper description]
+ -[HAPWebRTCStreamingStatusWrapper initWithValue:]
+ -[HAPWebRTCStreamingStatusWrapper init]
+ -[HAPWebRTCStreamingStatusWrapper isEqual:]
+ -[HAPWebRTCStreamingStatusWrapper parseFromData:error:]
+ -[HAPWebRTCStreamingStatusWrapper serializeWithError:]
+ -[HAPWebRTCStreamingStatusWrapper setValue:]
+ -[HAPWebRTCStreamingStatusWrapper value]
+ -[HAPZoneDataV2 .cxx_destruct]
+ -[HAPZoneDataV2 copyWithZone:]
+ -[HAPZoneDataV2 count]
+ -[HAPZoneDataV2 description]
+ -[HAPZoneDataV2 initWithInverted:count:polygons:]
+ -[HAPZoneDataV2 init]
+ -[HAPZoneDataV2 inverted]
+ -[HAPZoneDataV2 isEqual:]
+ -[HAPZoneDataV2 parseFromData:error:]
+ -[HAPZoneDataV2 polygons]
+ -[HAPZoneDataV2 serializeWithError:]
+ -[HAPZoneDataV2 setCount:]
+ -[HAPZoneDataV2 setInverted:]
+ -[HAPZoneDataV2 setPolygons:]
+ -[_HAPAccessoryServerBTLE200 enableRemovedAccessoryKey:completionQueue:completion:]
+ -[_HAPAccessoryServerBTLE200 removedAccessoryDiscoveryCompletionHandlers]
+ GCC_except_table1019
+ GCC_except_table1021
+ GCC_except_table1128
+ GCC_except_table1134
+ GCC_except_table1147
+ GCC_except_table1152
+ GCC_except_table1163
+ GCC_except_table1165
+ GCC_except_table1167
+ GCC_except_table1169
+ GCC_except_table1295
+ GCC_except_table1301
+ GCC_except_table1303
+ GCC_except_table1516
+ GCC_except_table1724
+ GCC_except_table1726
+ GCC_except_table1731
+ GCC_except_table1737
+ GCC_except_table1739
+ GCC_except_table1745
+ GCC_except_table1747
+ GCC_except_table1751
+ GCC_except_table1762
+ GCC_except_table1766
+ GCC_except_table1776
+ GCC_except_table1784
+ GCC_except_table1791
+ GCC_except_table1795
+ GCC_except_table1799
+ GCC_except_table1804
+ GCC_except_table1840
+ GCC_except_table1960
+ GCC_except_table1966
+ GCC_except_table1968
+ GCC_except_table1970
+ GCC_except_table1980
+ GCC_except_table1982
+ GCC_except_table1989
+ GCC_except_table1991
+ GCC_except_table1996
+ GCC_except_table2013
+ GCC_except_table2020
+ GCC_except_table2022
+ GCC_except_table2024
+ GCC_except_table2028
+ GCC_except_table2031
+ GCC_except_table2035
+ GCC_except_table2037
+ GCC_except_table2040
+ GCC_except_table2045
+ GCC_except_table2047
+ GCC_except_table2049
+ GCC_except_table2053
+ GCC_except_table207
+ GCC_except_table2080
+ GCC_except_table2124
+ GCC_except_table2132
+ GCC_except_table218
+ GCC_except_table221
+ GCC_except_table224
+ GCC_except_table231
+ GCC_except_table2332
+ GCC_except_table2340
+ GCC_except_table2341
+ GCC_except_table2342
+ GCC_except_table2343
+ GCC_except_table2344
+ GCC_except_table2345
+ GCC_except_table235
+ GCC_except_table2361
+ GCC_except_table2375
+ GCC_except_table238
+ GCC_except_table241
+ GCC_except_table245
+ GCC_except_table2455
+ GCC_except_table2467
+ GCC_except_table2492
+ GCC_except_table2500
+ GCC_except_table2511
+ GCC_except_table2525
+ GCC_except_table2528
+ GCC_except_table2533
+ GCC_except_table254
+ GCC_except_table2541
+ GCC_except_table2547
+ GCC_except_table2549
+ GCC_except_table260
+ GCC_except_table2724
+ GCC_except_table2775
+ GCC_except_table2791
+ GCC_except_table2794
+ GCC_except_table2809
+ GCC_except_table2816
+ GCC_except_table2831
+ GCC_except_table2843
+ GCC_except_table2844
+ GCC_except_table2848
+ GCC_except_table2859
+ GCC_except_table2866
+ GCC_except_table2869
+ GCC_except_table2874
+ GCC_except_table2879
+ GCC_except_table2936
+ GCC_except_table2939
+ GCC_except_table2944
+ GCC_except_table2946
+ GCC_except_table2960
+ GCC_except_table2978
+ GCC_except_table2982
+ GCC_except_table2990
+ GCC_except_table2998
+ GCC_except_table3047
+ GCC_except_table3055
+ GCC_except_table3057
+ GCC_except_table3058
+ GCC_except_table3081
+ GCC_except_table3325
+ GCC_except_table3391
+ GCC_except_table3392
+ GCC_except_table3396
+ GCC_except_table3399
+ GCC_except_table3401
+ GCC_except_table3402
+ GCC_except_table3406
+ GCC_except_table3407
+ GCC_except_table3409
+ GCC_except_table3416
+ GCC_except_table3426
+ GCC_except_table3429
+ GCC_except_table3440
+ GCC_except_table3441
+ GCC_except_table3443
+ GCC_except_table3445
+ GCC_except_table3448
+ GCC_except_table3451
+ GCC_except_table3453
+ GCC_except_table3459
+ GCC_except_table3471
+ GCC_except_table3473
+ GCC_except_table3477
+ GCC_except_table3481
+ GCC_except_table3485
+ GCC_except_table3511
+ GCC_except_table3529
+ GCC_except_table3533
+ GCC_except_table3536
+ GCC_except_table3538
+ GCC_except_table3540
+ GCC_except_table3624
+ GCC_except_table3625
+ GCC_except_table3626
+ GCC_except_table3627
+ GCC_except_table3628
+ GCC_except_table3629
+ GCC_except_table3630
+ GCC_except_table3631
+ GCC_except_table3632
+ GCC_except_table3633
+ GCC_except_table3634
+ GCC_except_table3635
+ GCC_except_table3636
+ GCC_except_table3637
+ GCC_except_table3687
+ GCC_except_table3773
+ GCC_except_table3780
+ GCC_except_table3822
+ GCC_except_table3826
+ GCC_except_table3829
+ GCC_except_table3832
+ GCC_except_table3838
+ GCC_except_table3841
+ GCC_except_table3844
+ GCC_except_table3847
+ GCC_except_table3855
+ GCC_except_table3866
+ GCC_except_table3870
+ GCC_except_table3872
+ GCC_except_table3875
+ GCC_except_table3894
+ GCC_except_table3908
+ GCC_except_table3909
+ GCC_except_table3913
+ GCC_except_table3914
+ GCC_except_table3932
+ GCC_except_table3934
+ GCC_except_table3936
+ GCC_except_table3937
+ GCC_except_table3940
+ GCC_except_table3946
+ GCC_except_table3949
+ GCC_except_table3951
+ GCC_except_table3957
+ GCC_except_table3959
+ GCC_except_table3962
+ GCC_except_table3974
+ GCC_except_table3985
+ GCC_except_table3987
+ GCC_except_table3996
+ GCC_except_table4002
+ GCC_except_table4262
+ GCC_except_table4268
+ GCC_except_table4285
+ GCC_except_table4289
+ GCC_except_table4306
+ GCC_except_table4314
+ GCC_except_table4327
+ GCC_except_table4341
+ GCC_except_table4345
+ GCC_except_table4458
+ GCC_except_table462
+ GCC_except_table477
+ GCC_except_table4866
+ GCC_except_table4874
+ GCC_except_table4885
+ GCC_except_table4927
+ GCC_except_table493
+ GCC_except_table4930
+ GCC_except_table4931
+ GCC_except_table4932
+ GCC_except_table4933
+ GCC_except_table5015
+ GCC_except_table5016
+ GCC_except_table5017
+ GCC_except_table5018
+ GCC_except_table5019
+ GCC_except_table5020
+ GCC_except_table5026
+ GCC_except_table5027
+ GCC_except_table5029
+ GCC_except_table5036
+ GCC_except_table5039
+ GCC_except_table5041
+ GCC_except_table5046
+ GCC_except_table5049
+ GCC_except_table5052
+ GCC_except_table5056
+ GCC_except_table506
+ GCC_except_table5060
+ GCC_except_table5407
+ GCC_except_table5408
+ GCC_except_table541
+ GCC_except_table5427
+ GCC_except_table5437
+ GCC_except_table5440
+ GCC_except_table5445
+ GCC_except_table5448
+ GCC_except_table556
+ GCC_except_table558
+ GCC_except_table561
+ GCC_except_table564
+ GCC_except_table5713
+ GCC_except_table5717
+ GCC_except_table5751
+ GCC_except_table5755
+ GCC_except_table5757
+ GCC_except_table5759
+ GCC_except_table580
+ GCC_except_table585
+ GCC_except_table588
+ GCC_except_table5928
+ GCC_except_table5934
+ GCC_except_table5938
+ GCC_except_table5940
+ GCC_except_table5947
+ GCC_except_table595
+ GCC_except_table5963
+ GCC_except_table5996
+ GCC_except_table5997
+ GCC_except_table5998
+ GCC_except_table601
+ GCC_except_table6018
+ GCC_except_table6030
+ GCC_except_table6033
+ GCC_except_table6038
+ GCC_except_table6040
+ GCC_except_table6054
+ GCC_except_table6288
+ GCC_except_table6301
+ GCC_except_table6306
+ GCC_except_table6309
+ GCC_except_table6310
+ GCC_except_table6312
+ GCC_except_table6313
+ GCC_except_table6315
+ GCC_except_table6345
+ GCC_except_table6371
+ GCC_except_table6375
+ GCC_except_table6384
+ GCC_except_table6388
+ GCC_except_table639
+ GCC_except_table6392
+ GCC_except_table6396
+ GCC_except_table6404
+ GCC_except_table6406
+ GCC_except_table6410
+ GCC_except_table646
+ GCC_except_table6474
+ GCC_except_table6476
+ GCC_except_table6477
+ GCC_except_table6478
+ GCC_except_table6479
+ GCC_except_table6480
+ GCC_except_table6538
+ GCC_except_table6542
+ GCC_except_table6543
+ GCC_except_table6555
+ GCC_except_table6561
+ GCC_except_table6574
+ GCC_except_table6577
+ GCC_except_table6578
+ GCC_except_table6583
+ GCC_except_table6586
+ GCC_except_table6593
+ GCC_except_table6596
+ GCC_except_table6610
+ GCC_except_table6617
+ GCC_except_table6623
+ GCC_except_table6632
+ GCC_except_table6634
+ GCC_except_table6640
+ GCC_except_table6641
+ GCC_except_table6658
+ GCC_except_table6660
+ GCC_except_table6669
+ GCC_except_table6684
+ GCC_except_table6685
+ GCC_except_table6690
+ GCC_except_table6694
+ GCC_except_table6695
+ GCC_except_table6698
+ GCC_except_table6704
+ GCC_except_table6708
+ GCC_except_table6712
+ GCC_except_table6714
+ GCC_except_table6716
+ GCC_except_table6720
+ GCC_except_table675
+ GCC_except_table679
+ GCC_except_table682
+ GCC_except_table6835
+ GCC_except_table684
+ GCC_except_table6872
+ GCC_except_table6928
+ GCC_except_table6931
+ GCC_except_table6935
+ GCC_except_table6941
+ GCC_except_table6948
+ GCC_except_table6949
+ GCC_except_table696
+ GCC_except_table6965
+ GCC_except_table6969
+ GCC_except_table6970
+ GCC_except_table6971
+ GCC_except_table698
+ GCC_except_table7020
+ GCC_except_table7021
+ GCC_except_table7023
+ GCC_except_table7026
+ GCC_except_table7053
+ GCC_except_table7054
+ GCC_except_table7059
+ GCC_except_table7079
+ GCC_except_table7097
+ GCC_except_table7113
+ GCC_except_table7114
+ GCC_except_table7129
+ GCC_except_table7132
+ GCC_except_table7139
+ GCC_except_table7146
+ GCC_except_table7151
+ GCC_except_table7157
+ GCC_except_table717
+ GCC_except_table7192
+ GCC_except_table7193
+ GCC_except_table7197
+ GCC_except_table7199
+ GCC_except_table7201
+ GCC_except_table7205
+ GCC_except_table7226
+ GCC_except_table7228
+ GCC_except_table7229
+ GCC_except_table7255
+ GCC_except_table727
+ GCC_except_table737
+ GCC_except_table738
+ GCC_except_table7419
+ GCC_except_table743
+ GCC_except_table746
+ GCC_except_table7482
+ GCC_except_table7514
+ GCC_except_table7517
+ GCC_except_table754
+ GCC_except_table758
+ GCC_except_table768
+ GCC_except_table7683
+ GCC_except_table769
+ GCC_except_table7722
+ GCC_except_table7759
+ GCC_except_table7823
+ GCC_except_table7829
+ GCC_except_table7875
+ GCC_except_table7877
+ GCC_except_table7879
+ GCC_except_table7881
+ GCC_except_table7883
+ GCC_except_table7885
+ GCC_except_table7887
+ GCC_except_table7889
+ GCC_except_table7891
+ GCC_except_table7893
+ GCC_except_table7895
+ GCC_except_table7898
+ GCC_except_table7900
+ GCC_except_table7902
+ GCC_except_table7910
+ GCC_except_table7916
+ GCC_except_table7921
+ GCC_except_table7924
+ GCC_except_table7927
+ GCC_except_table7953
+ GCC_except_table7956
+ GCC_except_table7957
+ GCC_except_table796
+ GCC_except_table7976
+ GCC_except_table7977
+ GCC_except_table7978
+ GCC_except_table7980
+ GCC_except_table7981
+ GCC_except_table7983
+ GCC_except_table7984
+ GCC_except_table7985
+ GCC_except_table7987
+ GCC_except_table7988
+ GCC_except_table7990
+ GCC_except_table7994
+ GCC_except_table7995
+ GCC_except_table7999
+ GCC_except_table803
+ GCC_except_table8047
+ GCC_except_table8054
+ GCC_except_table810
+ GCC_except_table811
+ GCC_except_table8148
+ GCC_except_table8164
+ GCC_except_table8166
+ GCC_except_table8168
+ GCC_except_table8171
+ GCC_except_table8173
+ GCC_except_table8175
+ GCC_except_table8177
+ GCC_except_table8178
+ GCC_except_table8180
+ GCC_except_table8184
+ GCC_except_table8189
+ GCC_except_table830
+ GCC_except_table852
+ GCC_except_table871
+ GCC_except_table893
+ GCC_except_table897
+ GCC_except_table911
+ GCC_except_table916
+ OBJC_IVAR_$_HAP2AccessoryServer._removedAccessoryKey
+ OBJC_IVAR_$_HAPAccessoryServer._removedAccessoryKey
+ OBJC_IVAR_$_HAPAccessoryServerBrowser._removedAccessoryIdentifiers
+ OBJC_IVAR_$_HAPAccessoryServerIP._pendingBonjourAdd
+ OBJC_IVAR_$_HAPAudioCodecBitDepthWrapper._value
+ OBJC_IVAR_$_HAPAudioStreamTier._bitDepth
+ OBJC_IVAR_$_HAPAudioStreamTier._identifier
+ OBJC_IVAR_$_HAPAudioStreamTier._numberOfChannels
+ OBJC_IVAR_$_HAPAudioStreamTier._packetTime
+ OBJC_IVAR_$_HAPAudioStreamTier._sampleRate
+ OBJC_IVAR_$_HAPAudioStreamTier._targetAverageBitrate
+ OBJC_IVAR_$_HAPCameraBufferEvent._CMAFSessionStart
+ OBJC_IVAR_$_HAPCameraBufferEvent._CMAFSessionStop
+ OBJC_IVAR_$_HAPCameraBufferEvent._motion
+ OBJC_IVAR_$_HAPCameraBufferEvent._sequenceNumber
+ OBJC_IVAR_$_HAPCameraBufferEvent._type
+ OBJC_IVAR_$_HAPCameraBufferEventCMAFSessionStart._CMAFSessionID
+ OBJC_IVAR_$_HAPCameraBufferEventCMAFSessionStop._CMAFSessionID
+ OBJC_IVAR_$_HAPCameraBufferEventCommandRequest._command
+ OBJC_IVAR_$_HAPCameraBufferEventCommandRequest._limit
+ OBJC_IVAR_$_HAPCameraBufferEventCommandRequest._sequenceNumber
+ OBJC_IVAR_$_HAPCameraBufferEventCommandResponse._events
+ OBJC_IVAR_$_HAPCameraBufferEventCommandTypeWrapper._value
+ OBJC_IVAR_$_HAPCameraBufferEventMotion._active
+ OBJC_IVAR_$_HAPCameraBufferEventTypeWrapper._value
+ OBJC_IVAR_$_HAPCameraBufferInfo._identifier
+ OBJC_IVAR_$_HAPCameraBufferInfo._intervals
+ OBJC_IVAR_$_HAPCameraBufferInfo._type
+ OBJC_IVAR_$_HAPCameraBufferInfoResponse._buffers
+ OBJC_IVAR_$_HAPCameraBufferInfoResponse._version
+ OBJC_IVAR_$_HAPCameraBufferInterval._count
+ OBJC_IVAR_$_HAPCameraBufferInterval._sequenceNumber
+ OBJC_IVAR_$_HAPCameraBufferTypeWrapper._value
+ OBJC_IVAR_$_HAPCameraBufferUploadCommandRequest._command
+ OBJC_IVAR_$_HAPCameraBufferUploadCommandRequest._sessionID
+ OBJC_IVAR_$_HAPCameraBufferUploadCommandRequest._start
+ OBJC_IVAR_$_HAPCameraBufferUploadCommandRequest._stop
+ OBJC_IVAR_$_HAPCameraBufferUploadCommandRequest._stopAction
+ OBJC_IVAR_$_HAPCameraBufferUploadCommandResponse._clipID
+ OBJC_IVAR_$_HAPCameraBufferUploadCommandTypeWrapper._value
+ OBJC_IVAR_$_HAPCameraBufferUploadStopActionWrapper._value
+ OBJC_IVAR_$_HAPCameraCapabilitiesResponse._cameraSensors
+ OBJC_IVAR_$_HAPCameraCapabilitiesResponse._version
+ OBJC_IVAR_$_HAPCameraCapabilitiesResponse._videoStreamCapabilities
+ OBJC_IVAR_$_HAPCameraClientCSR._CSR
+ OBJC_IVAR_$_HAPCameraClientCertificate._CA
+ OBJC_IVAR_$_HAPCameraClientCertificate._clientCertificate
+ OBJC_IVAR_$_HAPCameraClientCertificateStatus._needsUpdate
+ OBJC_IVAR_$_HAPCameraKey._key
+ OBJC_IVAR_$_HAPCameraKey._keyNumber
+ OBJC_IVAR_$_HAPCameraKeyID._keyID
+ OBJC_IVAR_$_HAPCameraRecordingPublishingPoint._URL
+ OBJC_IVAR_$_HAPCameraRecordingPublishingPoint._serverCertificate
+ OBJC_IVAR_$_HAPCameraSensors._cameraSensors
+ OBJC_IVAR_$_HAPCameraVideoQualityWrapper._value
+ OBJC_IVAR_$_HAPCameraVideoStreamCapabilities._averageBitrate
+ OBJC_IVAR_$_HAPCameraVideoStreamCapabilities._framesPerSecond
+ OBJC_IVAR_$_HAPCameraVideoStreamCapabilities._height
+ OBJC_IVAR_$_HAPCameraVideoStreamCapabilities._identifier
+ OBJC_IVAR_$_HAPCameraVideoStreamCapabilities._peakBitrate
+ OBJC_IVAR_$_HAPCameraVideoStreamCapabilities._quality
+ OBJC_IVAR_$_HAPCameraVideoStreamCapabilities._width
+ OBJC_IVAR_$_HAPCameraZones._zoneData
+ OBJC_IVAR_$_HAPCameraZones._zoneDataVersion
+ OBJC_IVAR_$_HAPPolygon._count
+ OBJC_IVAR_$_HAPPolygon._identifier
+ OBJC_IVAR_$_HAPPolygon._vertices
+ OBJC_IVAR_$_HAPRTPStreamingControlCommandWrapper._value
+ OBJC_IVAR_$_HAPRTPStreamingControlRequest._audioSSRC
+ OBJC_IVAR_$_HAPRTPStreamingControlRequest._audioTier
+ OBJC_IVAR_$_HAPRTPStreamingControlRequest._command
+ OBJC_IVAR_$_HAPRTPStreamingControlRequest._sessionIdentifier
+ OBJC_IVAR_$_HAPRTPStreamingControlRequest._videoSSRC
+ OBJC_IVAR_$_HAPRTPStreamingControlRequest._videoTier
+ OBJC_IVAR_$_HAPRTPStreamingControlResponse._sessionIdentifier
+ OBJC_IVAR_$_HAPRTPStreamingControlResponse._status
+ OBJC_IVAR_$_HAPRTPStreamingControlStatusWrapper._value
+ OBJC_IVAR_$_HAPSensorConfiguration._sensorDimensions
+ OBJC_IVAR_$_HAPSensorDimensions._height
+ OBJC_IVAR_$_HAPSensorDimensions._width
+ OBJC_IVAR_$_HAPService._lock
+ OBJC_IVAR_$_HAPSupportedAudioStreamTiers._codec
+ OBJC_IVAR_$_HAPSupportedAudioStreamTiers._payloadType
+ OBJC_IVAR_$_HAPSupportedAudioStreamTiers._tiers
+ OBJC_IVAR_$_HAPSupportedVideoStreamTiers._codec
+ OBJC_IVAR_$_HAPSupportedVideoStreamTiers._payloadType
+ OBJC_IVAR_$_HAPSupportedVideoStreamTiers._tiers
+ OBJC_IVAR_$_HAPSystemKeychainStore._dataSource
+ OBJC_IVAR_$_HAPVideoCodecTypeWrapper._value
+ OBJC_IVAR_$_HAPVideoStreamTier._frameRate
+ OBJC_IVAR_$_HAPVideoStreamTier._height
+ OBJC_IVAR_$_HAPVideoStreamTier._identifier
+ OBJC_IVAR_$_HAPVideoStreamTier._quality
+ OBJC_IVAR_$_HAPVideoStreamTier._targetAverageBitrate
+ OBJC_IVAR_$_HAPVideoStreamTier._width
+ OBJC_IVAR_$_HAPWACAccessoryBrowser._lastScanUptime
+ OBJC_IVAR_$_HAPWACAccessoryBrowser._refreshScanCompletion
+ OBJC_IVAR_$_HAPWACAccessoryBrowser._refreshingScanSSID
+ OBJC_IVAR_$_HAPWebRTCICECandidate._SDPMLineIndex
+ OBJC_IVAR_$_HAPWebRTCICECandidate._SDPMid
+ OBJC_IVAR_$_HAPWebRTCICECandidate._candidate
+ OBJC_IVAR_$_HAPWebRTCOfferStatusWrapper._value
+ OBJC_IVAR_$_HAPWebRTCProvideAnswerRequest._SDPAnswer
+ OBJC_IVAR_$_HAPWebRTCProvideAnswerRequest._additionalCandidates
+ OBJC_IVAR_$_HAPWebRTCProvideAnswerRequest._sessionIdentifier
+ OBJC_IVAR_$_HAPWebRTCReofferRequest._SDPOffer
+ OBJC_IVAR_$_HAPWebRTCReofferRequest._SFrameConfiguration
+ OBJC_IVAR_$_HAPWebRTCReofferRequest._sessionIdentifier
+ OBJC_IVAR_$_HAPWebRTCReofferResponse._SDPAnswer
+ OBJC_IVAR_$_HAPWebRTCReofferResponse._sessionIdentifier
+ OBJC_IVAR_$_HAPWebRTCReofferResponse._status
+ OBJC_IVAR_$_HAPWebRTCSFrameConfiguration._audioCipherSuite
+ OBJC_IVAR_$_HAPWebRTCSFrameConfiguration._baseKey
+ OBJC_IVAR_$_HAPWebRTCSFrameConfiguration._keyID
+ OBJC_IVAR_$_HAPWebRTCSFrameConfiguration._ratchetBits
+ OBJC_IVAR_$_HAPWebRTCSFrameConfiguration._ratchetTime
+ OBJC_IVAR_$_HAPWebRTCSFrameConfiguration._videoCipherSuite
+ OBJC_IVAR_$_HAPWebRTCSolicitOfferRequest._SFrameConfiguration
+ OBJC_IVAR_$_HAPWebRTCSolicitOfferResponse._KID
+ OBJC_IVAR_$_HAPWebRTCSolicitOfferResponse._SDPOffer
+ OBJC_IVAR_$_HAPWebRTCSolicitOfferResponse._additionalCandidates
+ OBJC_IVAR_$_HAPWebRTCSolicitOfferResponse._sessionIdentifier
+ OBJC_IVAR_$_HAPWebRTCSolicitOfferResponse._status
+ OBJC_IVAR_$_HAPWebRTCStreamingControlRequest._sessionIdentifier
+ OBJC_IVAR_$_HAPWebRTCStreamingControlResponse._sessionIdentifier
+ OBJC_IVAR_$_HAPWebRTCStreamingControlResponse._status
+ OBJC_IVAR_$_HAPWebRTCStreamingControlStatusWrapper._value
+ OBJC_IVAR_$_HAPWebRTCStreamingStatusWrapper._value
+ OBJC_IVAR_$_HAPZoneDataV2._count
+ OBJC_IVAR_$_HAPZoneDataV2._inverted
+ OBJC_IVAR_$_HAPZoneDataV2._polygons
+ OBJC_IVAR_$__HAPAccessoryServerBTLE200._removedAccessoryDiscoveryCompletionHandlers
+ _CFPreferencesCopyAppValue
+ _CopyPairingIdentityDelegateCallback_f.16842
+ _CopyPairingIdentityDelegateCallback_f.23926
+ _CopyPairingIdentityDelegateCallback_f.3043
+ _FindPairedPeerDelegateCallback_f.3042
+ _HAPAudioCodecBitDepthAsString
+ _HAPCameraBufferEventCommandTypeAsString
+ _HAPCameraBufferEventTypeAsString
+ _HAPCameraBufferTypeAsString
+ _HAPCameraBufferUploadCommandTypeAsString
+ _HAPCameraBufferUploadStopActionAsString
+ _HAPCameraVideoQualityAsString
+ _HAPRTPStreamingControlCommandAsString
+ _HAPRTPStreamingControlStatusAsString
+ _HAPUpdateReasonToString
+ _HAPVideoCodecTypeAsString
+ _HAPWebRTCOfferStatusAsString
+ _HAPWebRTCStreamingControlStatusAsString
+ _HAPWebRTCStreamingStatusAsString
+ _OBJC_$_PROP_LIST_HAP2Accessory.306
+ _OBJC_$_PROP_LIST_HAP2AccessoryServerBrowser.436
+ _OBJC_$_PROP_LIST_HAP2AccessoryServerCoordinator.187
+ _OBJC_$_PROP_LIST_HAP2AccessoryServerPairingDriver.290
+ _OBJC_CLASS_$_CtrClient
+ _OBJC_CLASS_$_HAP2ThreadNetworkUtil
+ _OBJC_CLASS_$_HAPAudioCodecBitDepthWrapper
+ _OBJC_CLASS_$_HAPAudioStreamTier
+ _OBJC_CLASS_$_HAPCameraBufferEvent
+ _OBJC_CLASS_$_HAPCameraBufferEventCMAFSessionStart
+ _OBJC_CLASS_$_HAPCameraBufferEventCMAFSessionStop
+ _OBJC_CLASS_$_HAPCameraBufferEventCommandRequest
+ _OBJC_CLASS_$_HAPCameraBufferEventCommandResponse
+ _OBJC_CLASS_$_HAPCameraBufferEventCommandTypeWrapper
+ _OBJC_CLASS_$_HAPCameraBufferEventMotion
+ _OBJC_CLASS_$_HAPCameraBufferEventTypeWrapper
+ _OBJC_CLASS_$_HAPCameraBufferInfo
+ _OBJC_CLASS_$_HAPCameraBufferInfoResponse
+ _OBJC_CLASS_$_HAPCameraBufferInterval
+ _OBJC_CLASS_$_HAPCameraBufferTypeWrapper
+ _OBJC_CLASS_$_HAPCameraBufferUploadCommandRequest
+ _OBJC_CLASS_$_HAPCameraBufferUploadCommandResponse
+ _OBJC_CLASS_$_HAPCameraBufferUploadCommandTypeWrapper
+ _OBJC_CLASS_$_HAPCameraBufferUploadStopActionWrapper
+ _OBJC_CLASS_$_HAPCameraCapabilitiesResponse
+ _OBJC_CLASS_$_HAPCameraClientCSR
+ _OBJC_CLASS_$_HAPCameraClientCertificate
+ _OBJC_CLASS_$_HAPCameraClientCertificateStatus
+ _OBJC_CLASS_$_HAPCameraKey
+ _OBJC_CLASS_$_HAPCameraKeyID
+ _OBJC_CLASS_$_HAPCameraRecordingPublishingPoint
+ _OBJC_CLASS_$_HAPCameraSensors
+ _OBJC_CLASS_$_HAPCameraVideoQualityWrapper
+ _OBJC_CLASS_$_HAPCameraVideoStreamCapabilities
+ _OBJC_CLASS_$_HAPCameraZones
+ _OBJC_CLASS_$_HAPPolygon
+ _OBJC_CLASS_$_HAPRTPStreamingControlCommandWrapper
+ _OBJC_CLASS_$_HAPRTPStreamingControlRequest
+ _OBJC_CLASS_$_HAPRTPStreamingControlResponse
+ _OBJC_CLASS_$_HAPRTPStreamingControlStatusWrapper
+ _OBJC_CLASS_$_HAPSensorConfiguration
+ _OBJC_CLASS_$_HAPSensorDimensions
+ _OBJC_CLASS_$_HAPSupportedAudioStreamTiers
+ _OBJC_CLASS_$_HAPSupportedVideoStreamTiers
+ _OBJC_CLASS_$_HAPSystemKeychainStoreDefaultDataSource
+ _OBJC_CLASS_$_HAPVideoCodecTypeWrapper
+ _OBJC_CLASS_$_HAPVideoStreamTier
+ _OBJC_CLASS_$_HAPWebRTCICECandidate
+ _OBJC_CLASS_$_HAPWebRTCOfferStatusWrapper
+ _OBJC_CLASS_$_HAPWebRTCProvideAnswerRequest
+ _OBJC_CLASS_$_HAPWebRTCReofferRequest
+ _OBJC_CLASS_$_HAPWebRTCReofferResponse
+ _OBJC_CLASS_$_HAPWebRTCSFrameConfiguration
+ _OBJC_CLASS_$_HAPWebRTCSolicitOfferRequest
+ _OBJC_CLASS_$_HAPWebRTCSolicitOfferResponse
+ _OBJC_CLASS_$_HAPWebRTCStreamingControlRequest
+ _OBJC_CLASS_$_HAPWebRTCStreamingControlResponse
+ _OBJC_CLASS_$_HAPWebRTCStreamingControlStatusWrapper
+ _OBJC_CLASS_$_HAPWebRTCStreamingStatusWrapper
+ _OBJC_CLASS_$_HAPZoneDataV2
+ _OBJC_CLASS_$_HMFIDSDate
+ _OBJC_METACLASS_$_HAP2ThreadNetworkUtil
+ _OBJC_METACLASS_$_HAPAudioCodecBitDepthWrapper
+ _OBJC_METACLASS_$_HAPAudioStreamTier
+ _OBJC_METACLASS_$_HAPCameraBufferEvent
+ _OBJC_METACLASS_$_HAPCameraBufferEventCMAFSessionStart
+ _OBJC_METACLASS_$_HAPCameraBufferEventCMAFSessionStop
+ _OBJC_METACLASS_$_HAPCameraBufferEventCommandRequest
+ _OBJC_METACLASS_$_HAPCameraBufferEventCommandResponse
+ _OBJC_METACLASS_$_HAPCameraBufferEventCommandTypeWrapper
+ _OBJC_METACLASS_$_HAPCameraBufferEventMotion
+ _OBJC_METACLASS_$_HAPCameraBufferEventTypeWrapper
+ _OBJC_METACLASS_$_HAPCameraBufferInfo
+ _OBJC_METACLASS_$_HAPCameraBufferInfoResponse
+ _OBJC_METACLASS_$_HAPCameraBufferInterval
+ _OBJC_METACLASS_$_HAPCameraBufferTypeWrapper
+ _OBJC_METACLASS_$_HAPCameraBufferUploadCommandRequest
+ _OBJC_METACLASS_$_HAPCameraBufferUploadCommandResponse
+ _OBJC_METACLASS_$_HAPCameraBufferUploadCommandTypeWrapper
+ _OBJC_METACLASS_$_HAPCameraBufferUploadStopActionWrapper
+ _OBJC_METACLASS_$_HAPCameraCapabilitiesResponse
+ _OBJC_METACLASS_$_HAPCameraClientCSR
+ _OBJC_METACLASS_$_HAPCameraClientCertificate
+ _OBJC_METACLASS_$_HAPCameraClientCertificateStatus
+ _OBJC_METACLASS_$_HAPCameraKey
+ _OBJC_METACLASS_$_HAPCameraKeyID
+ _OBJC_METACLASS_$_HAPCameraRecordingPublishingPoint
+ _OBJC_METACLASS_$_HAPCameraSensors
+ _OBJC_METACLASS_$_HAPCameraVideoQualityWrapper
+ _OBJC_METACLASS_$_HAPCameraVideoStreamCapabilities
+ _OBJC_METACLASS_$_HAPCameraZones
+ _OBJC_METACLASS_$_HAPPolygon
+ _OBJC_METACLASS_$_HAPRTPStreamingControlCommandWrapper
+ _OBJC_METACLASS_$_HAPRTPStreamingControlRequest
+ _OBJC_METACLASS_$_HAPRTPStreamingControlResponse
+ _OBJC_METACLASS_$_HAPRTPStreamingControlStatusWrapper
+ _OBJC_METACLASS_$_HAPSensorConfiguration
+ _OBJC_METACLASS_$_HAPSensorDimensions
+ _OBJC_METACLASS_$_HAPSupportedAudioStreamTiers
+ _OBJC_METACLASS_$_HAPSupportedVideoStreamTiers
+ _OBJC_METACLASS_$_HAPSystemKeychainStoreDefaultDataSource
+ _OBJC_METACLASS_$_HAPVideoCodecTypeWrapper
+ _OBJC_METACLASS_$_HAPVideoStreamTier
+ _OBJC_METACLASS_$_HAPWebRTCICECandidate
+ _OBJC_METACLASS_$_HAPWebRTCOfferStatusWrapper
+ _OBJC_METACLASS_$_HAPWebRTCProvideAnswerRequest
+ _OBJC_METACLASS_$_HAPWebRTCReofferRequest
+ _OBJC_METACLASS_$_HAPWebRTCReofferResponse
+ _OBJC_METACLASS_$_HAPWebRTCSFrameConfiguration
+ _OBJC_METACLASS_$_HAPWebRTCSolicitOfferRequest
+ _OBJC_METACLASS_$_HAPWebRTCSolicitOfferResponse
+ _OBJC_METACLASS_$_HAPWebRTCStreamingControlRequest
+ _OBJC_METACLASS_$_HAPWebRTCStreamingControlResponse
+ _OBJC_METACLASS_$_HAPWebRTCStreamingControlStatusWrapper
+ _OBJC_METACLASS_$_HAPWebRTCStreamingStatusWrapper
+ _OBJC_METACLASS_$_HAPZoneDataV2
+ _PairSetupPromptForSetupCodeDelegateCallback_f.23928
+ _SavePairedPeerDelegateCallback_f.16834
+ _SavePairedPeerDelegateCallback_f.23923
+ _WiFiScan_b
+ __102-[HAPAccessoryServerHAP2Adapter _writeCharacteristicValues:timeout:completionQueue:completionHandler:]_block_invoke.258
+ __103-[_HAPAccessoryServerBTLE100 _handlePairingsReadForCharacteristic:readError:removing:queue:completion:]_block_invoke.368
+ __106-[_HAPAccessoryServerBTLE200 removePairingForCurrentControllerOnQueue:completion:serverPairingCompletion:]_block_invoke.793
+ __106-[_HAPAccessoryServerBTLE200 removePairingForCurrentControllerOnQueue:completion:serverPairingCompletion:]_block_invoke.794
+ __108-[HAP2AccessoryServerController _removePairingCompletionWithIdentity:cleanupLocalData:operation:completion:]_block_invoke.323
+ __108-[HAPAccessoryServerIP _performExecuteWriteValues:prepareIdentifier:timeout:expiry:queue:completionHandler:]_block_invoke.264
+ __108-[HAPAccessoryServerIP _performExecuteWriteValues:prepareIdentifier:timeout:expiry:queue:completionHandler:]_block_invoke.265
+ __115-[HAPAccessoryServerIP _handleWriteECONNResetError:writeRequests:responses:timeout:expiry:queue:completionHandler:]_block_invoke.245
+ __120-[HAPAccessoryServerIP _handleReadECONNRESETError:readCharacteristics:responses:timeout:expiry:queue:completionHandler:]_block_invoke.189
+ __41-[HAPAccessoryServerIP getAccessoryInfo:]_block_invoke.518
+ __45-[HAP2AccessoryServerController closeSession]_block_invoke.340
+ __45-[HAP2AccessoryServerController closeSession]_block_invoke.346
+ __45-[HAPAccessoryServerIP _pairSetupContinueWAC]_block_invoke.106
+ __45-[HAPAccessoryServerIP stopPairingWithError:]_block_invoke.146
+ __45-[_HAPAccessoryServerBTLE100 _pairSetupStart]_block_invoke.341
+ __46-[HAP2AccessoryServer _delegateCancelableFor:]_block_invoke.167
+ __46-[HAP2AccessoryServerBrowser _stopDiscovering]_block_invoke.189
+ __47-[HAPAccessoryServerIP identifyWithCompletion:]_block_invoke.642
+ __48-[HAPAccessoryServerIP startPairingWithRequest:]_block_invoke.142
+ __49-[HAPAccessoryServerIP _continuePairingAfterWAC:]_block_invoke.108
+ __49-[HAPAccessoryServerIP _continuePairingAfterWAC:]_block_invoke.113
+ __49-[HAPAccessoryServerIP authSession:authComplete:]_block_invoke.558
+ __50-[HAPAccessoryServerIP networkMonitorIsReachable:]_block_invoke.513
+ __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.679
+ __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.686
+ __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.692
+ __50-[_HAPAccessoryServerBTLE200 isReadyForOperation:]_block_invoke.919
+ __52-[HAP2AccessoryServer(Paired) unpairWithCompletion:]_block_invoke.66
+ __52-[HAP2AccessoryServer(Paired) unpairWithCompletion:]_block_invoke.67
+ __53-[HAPAccessoryServerHAP2Adapter _printMissingValues:]_block_invoke.267
+ __53-[HAPAccessoryServerHAP2Adapter _printMissingValues:]_block_invoke.277
+ __53-[HAPAccessoryServerIP setPairVerifyCompletionBlock:]_block_invoke.401
+ __53-[_HAPAccessoryServerBTLE200 identifyWithCompletion:]_block_invoke.832
+ __53-[_HAPAccessoryServerBTLE200 identifyWithCompletion:]_block_invoke.839
+ __54-[HAP2AccessoryServer(Paired) _getSleepIntervalValue:]_block_invoke.292
+ __54-[_HAPAccessoryServerBTLE200 startPairingWithRequest:]_block_invoke.668
+ __55-[HAP2AccessoryServerController addPairing:completion:]_block_invoke.328
+ __55-[_HAPAccessoryServerBTLE200 authSession:authComplete:]_block_invoke.1097
+ __56-[HAP2AccessoryServer(Paired) removePairing:completion:]_block_invoke.73
+ __56-[HAP2AccessoryServer(Paired) removePairing:completion:]_block_invoke.74
+ __56-[HAP2AccessoryServerController _scheduleRestartSession]_block_invoke.445
+ __57-[HAPAccessoryServerIP authSession:sendAuthExchangeData:]_block_invoke.547
+ __57-[HAPAccessoryServerIP authSession:sendAuthExchangeData:]_block_invoke_2.551
+ __59-[HAP2AccessoryServer(Paired) updateAccessoriesWithReason:]_block_invoke.86
+ __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke.466
+ __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke.472
+ __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke_2.473
+ __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.441
+ __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.446
+ __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.449
+ __59-[_HAPAccessoryServerBTLE200 peripheral:didModifyServices:]_block_invoke.1058
+ __60-[HAPAccessoryServerIP _validatePairingAuthMethod:activity:]_block_invoke.529
+ __60-[_HAPAccessoryServerBTLE200 continuePairingAfterAuthPrompt]_block_invoke.717
+ __63-[HAPAccessoryServerBrowserIP startDiscoveringAccessoryServers]_block_invoke.46
+ __63-[_HAPAccessoryServerBTLE100 _handlePairSetupExchangeWithData:]_block_invoke.344
+ __63-[_HAPAccessoryServerBTLE200 authSession:sendAuthExchangeData:]_block_invoke.1088
+ __63-[_HAPAccessoryServerBTLE200 authSession:sendAuthExchangeData:]_block_invoke_2.1091
+ __64-[HAP2AccessoryServer(Paired) _pollAccessoryOnQueueWithOptions:]_block_invoke.304
+ __64-[HAP2AccessoryServer(Paired) _pollAccessoryOnQueueWithOptions:]_block_invoke.311
+ __64-[HAP2AccessoryServer(Paired) _pollAccessoryOnQueueWithOptions:]_block_invoke.312
+ __64-[HAP2AccessoryServerController unpairedIdentifyWithCompletion:]_block_invoke.338
+ __64-[_HAPAccessoryServerBTLE200 securitySession:didCloseWithError:]_block_invoke.1115
+ __65-[HAPAccessoryServerIP _continuePairingAfterAuthPromptWithRetry:]_block_invoke.457
+ __65-[HAPAccessoryServerIP _httpClientDidCloseConnectionDueToServer:]_block_invoke.407
+ __66-[HAPSystemKeychainStore _allAccessoryPairingKeysIncludingHH2Key:]_block_invoke.405
+ __66-[_HAPAccessoryServerBTLE200 _handlePairSetupSessionExchangeData:]_block_invoke.734
+ __67-[HAP2AccessoryServerCoordinator _didDiscoverAccessory:completion:]_block_invoke.16
+ __67-[_HAPAccessoryServerBTLE200 _reallySendRequest:completionHandler:]_block_invoke.859
+ __69-[HAP2AccessoryServer(Unpaired) _handleDiscoveredRemovedAccessories:]_block_invoke.139
+ __69-[HAPAccessoryServerBrowserIP discoverAccessoryServerWithIdentifier:]_block_invoke.55
+ __71-[_HAPAccessoryServerBTLE200 _getPairingFeaturesWithCompletionHandler:]_block_invoke.707
+ __72-[HAP2AccessoryServerController _disableAllCharacteristicsNotification:]_block_invoke.401
+ __72-[HAP2AccessoryServerController _disableAllCharacteristicsNotification:]_block_invoke_2.402
+ __75-[HAP2AccessoryServerController removePairing:cleanupLocalData:completion:]_block_invoke.322
+ __75-[_HAPAccessoryServerBTLE100 peripheral:didUpdateValueForDescriptor:error:]_block_invoke.337
+ __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.756
+ __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.763
+ __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.767
+ __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke_2.771
+ __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke.598
+ __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke.600
+ __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke_2.599
+ __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke_2.601
+ __76-[HAPSystemKeychainStore allKeychainItemsForType:identifier:syncable:error:]_block_invoke.355
+ __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke.847
+ __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke.849
+ __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke_2.848
+ __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke.197
+ __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke.204
+ __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke_2.208
+ __77-[HAP2AccessoryServerController _handleAttributeDatabaseResponse:completion:]_block_invoke.218
+ __77-[HAPAccessoryServer removePairingsWithRemovedAccessoryKey:queue:completion:]_block_invoke.121
+ __77-[HAPAccessoryServer removePairingsWithRemovedAccessoryKey:queue:completion:]_block_invoke.124
+ __77-[HAPAccessoryServer removePairingsWithRemovedAccessoryKey:queue:completion:]_block_invoke.129
+ __77-[HAPAccessoryServer removePairingsWithRemovedAccessoryKey:queue:completion:]_block_invoke_2.130
+ __77-[_HAPAccessoryServerBTLE200 handleDisconnectionWithError:completionHandler:]_block_invoke.928
+ __77-[_HAPAccessoryServerBTLE200 handleDisconnectionWithError:completionHandler:]_block_invoke.933
+ __78-[HAP2AccessoryServerController _getPairingsCharacteristicForAccessory:error:]_block_invoke.298
+ __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.777
+ __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.784
+ __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.788
+ __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke_2.792
+ __79-[HAPAccessoryServerIP _queueListPairingWithCompletionQueue:completionHandler:]_block_invoke.170
+ __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1267
+ __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1268
+ __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1270
+ __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1273
+ __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke_2.1269
+ __79-[_HAPAccessoryServerBTLE200 generateBroadcastKey:queue:withCompletionHandler:]_block_invoke.944
+ __80-[HAP2AccessoryServer(Paired) enableNotificationsForCharacteristics:completion:]_block_invoke.130
+ __80-[HAP2AccessoryServer(Paired) enableNotificationsForCharacteristics:completion:]_block_invoke_2.131
+ __80-[HAP2AccessoryServer(Paired) writeValuesForCharacteristics:timeout:completion:]_block_invoke.115
+ __80-[HAP2AccessoryServer(Paired) writeValuesForCharacteristics:timeout:completion:]_block_invoke_2.116
+ __80-[HAP2AccessoryServerController _callCharacteristicCompletion:operations:error:]_block_invoke.435
+ __80-[HAP2AccessoryServerController _callCharacteristicCompletion:operations:error:]_block_invoke.439
+ __80-[HAP2AccessoryServerController _callCharacteristicCompletion:operations:error:]_block_invoke.442
+ __80-[_HAPAccessoryServerBTLE200 _generateBroadcastKey:queue:withCompletionHandler:]_block_invoke.956
+ __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.798
+ __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.799
+ __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.806
+ __81-[HAPAccessoryServerIP _establishSecureSessionAndRemovePairing:queue:completion:]_block_invoke.582
+ __82-[HAP2AccessoryServer(Paired) _handleDiscoveredAccessories:withCompletionHandler:]_block_invoke.243
+ __82-[HAP2AccessoryServer(Paired) _handleDiscoveredAccessories:withCompletionHandler:]_block_invoke.245
+ __82-[HAPAccessoryServerHAP2Adapter accessoryServer:doesRequirePermission:completion:]_block_invoke.319
+ __82-[_HAPAccessoryServerBTLE100 removePairingForCurrentControllerOnQueue:completion:]_block_invoke.376
+ __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.246
+ __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.254
+ __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.255
+ __83-[_HAPAccessoryServerBTLE200 enableRemovedAccessoryKey:completionQueue:completion:]_block_invoke.809
+ __83-[_HAPAccessoryServerBTLE200 enableRemovedAccessoryKey:completionQueue:completion:]_block_invoke.810
+ __83-[_HAPAccessoryServerBTLE200 enableRemovedAccessoryKey:completionQueue:completion:]_block_invoke.811
+ __84-[_HAPAccessoryServerBTLE200 _configureCharacteristics:queue:withCompletionHandler:]_block_invoke.647
+ __84-[_HAPAccessoryServerBTLE200 _configureCharacteristics:queue:withCompletionHandler:]_block_invoke.648
+ __85-[HAPAccessoryServerIP _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.321
+ __85-[HAPAccessoryServerIP _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.322
+ __86-[HAP2AccessoryServerController _maybeBeginCharacteristicOperations:error:completion:]_block_invoke.351
+ __86-[HAP2AccessoryServerController _maybeBeginCharacteristicOperations:error:completion:]_block_invoke.356
+ __86-[HAP2AccessoryServerController _maybeBeginCharacteristicOperations:error:completion:]_block_invoke_2.352
+ __86-[HAP2AccessoryServerController _maybeBeginCharacteristicOperations:error:completion:]_block_invoke_2.357
+ __86-[HAPAccessoryServerHAP2Adapter enableRemovedAccessoryKey:completionQueue:completion:]_block_invoke.305
+ __86-[HAPAccessoryServerHAP2Adapter enableRemovedAccessoryKey:completionQueue:completion:]_block_invoke.306
+ __86-[HAPAccessoryServerHAP2Adapter enableRemovedAccessoryKey:completionQueue:completion:]_block_invoke.307
+ __86-[HAPAccessoryServerIP _establishSecureConnectionAndFetchAttributeDatabaseWithReason:]_block_invoke.140
+ __86-[_HAPAccessoryServerBTLE100 _removePairingWithIdentifier:publicKey:queue:completion:]_block_invoke.375
+ __88-[HAP2AccessoryServer(Unpaired) removeUnpairedAccessoryPairing:accessoryKey:completion:]_block_invoke.18
+ __88-[HAP2AccessoryServer(Unpaired) removeUnpairedAccessoryPairing:accessoryKey:completion:]_block_invoke.19
+ __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.256
+ __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.257
+ __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.258
+ __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.259
+ __88-[HAPAccessoryServerIP _queueAddPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.167
+ __88-[HAPAccessoryServerIP _startAddPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.571
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.192
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.195
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.201
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.209
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.219
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.220
+ __89-[_HAPAccessoryServerBTLE100 _addPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.359
+ __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.252
+ __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.274
+ __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.281
+ __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.282
+ __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.283
+ __90-[HAP2AccessoryServerController writeValuesForCharacteristics:timeout:options:completion:]_block_invoke.248
+ __90-[HAPAccessoryServerIP _queueEnableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.171
+ __90-[HAPAccessoryServerIP _writeCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.243
+ __91-[HAP2AccessoryServerController disableNotificationsForCharacteristics:options:completion:]_block_invoke.286
+ __91-[HAP2AccessoryServerController disableNotificationsForCharacteristics:options:completion:]_block_invoke.291
+ __92-[HAP2AccessoryServer(Unpaired) updateRemovedAccessoriesWithReason:accessoryKey:completion:]_block_invoke.26
+ __92-[HAP2AccessoryServer(Unpaired) updateRemovedAccessoriesWithReason:accessoryKey:completion:]_block_invoke.27
+ __93-[HAPAccessoryServerHAP2Adapter _hap2CharacteristicTuplesForHAPCharacteristics:tuples:error:]_block_invoke.289
+ __93-[HAPAccessoryServerHAP2Adapter enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.212
+ __94-[HAP2AccessoryServerController _createOperationsToReadCharacteristics:timeout:options:error:]_block_invoke.239
+ __94-[HAPAccessoryServerHAP2Adapter _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.220
+ __94-[HAPAccessoryServerHAP2Adapter _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke_2.221
+ __97-[HAP2AccessoryServer(Paired) _readValuesForCharacteristics:timeout:options:activity:completion:]_block_invoke.263
+ __97-[HAP2AccessoryServer(Paired) _readValuesForCharacteristics:timeout:options:activity:completion:]_block_invoke_2.264
+ __97-[HAP2AccessoryServer(Paired) _readValuesForCharacteristics:timeout:options:activity:completion:]_block_invoke_3.265
+ __99-[HAPAccessoryServerIP writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.240
+ __Block_byref_object_copy_.10650
+ __Block_byref_object_copy_.11040
+ __Block_byref_object_copy_.11901
+ __Block_byref_object_copy_.12099
+ __Block_byref_object_copy_.127
+ __Block_byref_object_copy_.14015
+ __Block_byref_object_copy_.14726
+ __Block_byref_object_copy_.15518
+ __Block_byref_object_copy_.16740
+ __Block_byref_object_copy_.18116
+ __Block_byref_object_copy_.19107
+ __Block_byref_object_copy_.19334
+ __Block_byref_object_copy_.20345
+ __Block_byref_object_copy_.20986
+ __Block_byref_object_copy_.22096
+ __Block_byref_object_copy_.22921
+ __Block_byref_object_copy_.2312
+ __Block_byref_object_copy_.25924
+ __Block_byref_object_copy_.26973
+ __Block_byref_object_copy_.27142
+ __Block_byref_object_copy_.2990
+ __Block_byref_object_copy_.389
+ __Block_byref_object_copy_.4583
+ __Block_byref_object_copy_.5482
+ __Block_byref_object_copy_.5791
+ __Block_byref_object_copy_.6564
+ __Block_byref_object_copy_.6740
+ __Block_byref_object_copy_.7509
+ __Block_byref_object_copy_.861
+ __Block_byref_object_copy_.9057
+ __Block_byref_object_copy_.9391
+ __Block_byref_object_copy_.9593
+ __Block_byref_object_dispose_.10651
+ __Block_byref_object_dispose_.11041
+ __Block_byref_object_dispose_.11902
+ __Block_byref_object_dispose_.12100
+ __Block_byref_object_dispose_.128
+ __Block_byref_object_dispose_.14016
+ __Block_byref_object_dispose_.14727
+ __Block_byref_object_dispose_.15519
+ __Block_byref_object_dispose_.16741
+ __Block_byref_object_dispose_.18117
+ __Block_byref_object_dispose_.19108
+ __Block_byref_object_dispose_.19335
+ __Block_byref_object_dispose_.20346
+ __Block_byref_object_dispose_.20987
+ __Block_byref_object_dispose_.22097
+ __Block_byref_object_dispose_.22922
+ __Block_byref_object_dispose_.2313
+ __Block_byref_object_dispose_.25925
+ __Block_byref_object_dispose_.26974
+ __Block_byref_object_dispose_.27143
+ __Block_byref_object_dispose_.2991
+ __Block_byref_object_dispose_.390
+ __Block_byref_object_dispose_.4584
+ __Block_byref_object_dispose_.5483
+ __Block_byref_object_dispose_.5792
+ __Block_byref_object_dispose_.6565
+ __Block_byref_object_dispose_.6741
+ __Block_byref_object_dispose_.7510
+ __Block_byref_object_dispose_.862
+ __Block_byref_object_dispose_.9058
+ __Block_byref_object_dispose_.9392
+ __Block_byref_object_dispose_.9594
+ __OBJC_$_CLASS_METHODS_HAP2ThreadNetworkUtil
+ __OBJC_$_CLASS_METHODS_HAPAudioCodecBitDepthWrapper
+ __OBJC_$_CLASS_METHODS_HAPAudioStreamTier
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferEvent
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferEventCMAFSessionStart
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferEventCMAFSessionStop
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferEventCommandRequest
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferEventCommandResponse
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferEventCommandTypeWrapper
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferEventMotion
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferEventTypeWrapper
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferInfo
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferInfoResponse
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferInterval
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferTypeWrapper
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferUploadCommandRequest
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferUploadCommandResponse
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferUploadCommandTypeWrapper
+ __OBJC_$_CLASS_METHODS_HAPCameraBufferUploadStopActionWrapper
+ __OBJC_$_CLASS_METHODS_HAPCameraCapabilitiesResponse
+ __OBJC_$_CLASS_METHODS_HAPCameraClientCSR
+ __OBJC_$_CLASS_METHODS_HAPCameraClientCertificate
+ __OBJC_$_CLASS_METHODS_HAPCameraClientCertificateStatus
+ __OBJC_$_CLASS_METHODS_HAPCameraKey
+ __OBJC_$_CLASS_METHODS_HAPCameraKeyID
+ __OBJC_$_CLASS_METHODS_HAPCameraRecordingPublishingPoint
+ __OBJC_$_CLASS_METHODS_HAPCameraSensors
+ __OBJC_$_CLASS_METHODS_HAPCameraVideoQualityWrapper
+ __OBJC_$_CLASS_METHODS_HAPCameraVideoStreamCapabilities
+ __OBJC_$_CLASS_METHODS_HAPCameraZones
+ __OBJC_$_CLASS_METHODS_HAPPolygon
+ __OBJC_$_CLASS_METHODS_HAPRTPStreamingControlCommandWrapper
+ __OBJC_$_CLASS_METHODS_HAPRTPStreamingControlRequest
+ __OBJC_$_CLASS_METHODS_HAPRTPStreamingControlResponse
+ __OBJC_$_CLASS_METHODS_HAPRTPStreamingControlStatusWrapper
+ __OBJC_$_CLASS_METHODS_HAPSensorConfiguration
+ __OBJC_$_CLASS_METHODS_HAPSensorDimensions
+ __OBJC_$_CLASS_METHODS_HAPSupportedAudioStreamTiers
+ __OBJC_$_CLASS_METHODS_HAPSupportedVideoStreamTiers
+ __OBJC_$_CLASS_METHODS_HAPVideoCodecTypeWrapper
+ __OBJC_$_CLASS_METHODS_HAPVideoStreamTier
+ __OBJC_$_CLASS_METHODS_HAPWebRTCICECandidate
+ __OBJC_$_CLASS_METHODS_HAPWebRTCOfferStatusWrapper
+ __OBJC_$_CLASS_METHODS_HAPWebRTCProvideAnswerRequest
+ __OBJC_$_CLASS_METHODS_HAPWebRTCReofferRequest
+ __OBJC_$_CLASS_METHODS_HAPWebRTCReofferResponse
+ __OBJC_$_CLASS_METHODS_HAPWebRTCSFrameConfiguration
+ __OBJC_$_CLASS_METHODS_HAPWebRTCSolicitOfferRequest
+ __OBJC_$_CLASS_METHODS_HAPWebRTCSolicitOfferResponse
+ __OBJC_$_CLASS_METHODS_HAPWebRTCStreamingControlRequest
+ __OBJC_$_CLASS_METHODS_HAPWebRTCStreamingControlResponse
+ __OBJC_$_CLASS_METHODS_HAPWebRTCStreamingControlStatusWrapper
+ __OBJC_$_CLASS_METHODS_HAPWebRTCStreamingStatusWrapper
+ __OBJC_$_CLASS_METHODS_HAPZoneDataV2
+ __OBJC_$_CLASS_PROP_LIST_HAPSystemKeychainStore
+ __OBJC_$_INSTANCE_METHODS_HAPAudioCodecBitDepthWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPAudioStreamTier
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferEvent
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferEventCMAFSessionStart
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferEventCMAFSessionStop
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferEventCommandRequest
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferEventCommandResponse
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferEventCommandTypeWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferEventMotion
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferEventTypeWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferInfo
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferInfoResponse
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferInterval
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferTypeWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferUploadCommandRequest
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferUploadCommandResponse
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferUploadCommandTypeWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPCameraBufferUploadStopActionWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPCameraCapabilitiesResponse
+ __OBJC_$_INSTANCE_METHODS_HAPCameraClientCSR
+ __OBJC_$_INSTANCE_METHODS_HAPCameraClientCertificate
+ __OBJC_$_INSTANCE_METHODS_HAPCameraClientCertificateStatus
+ __OBJC_$_INSTANCE_METHODS_HAPCameraKey
+ __OBJC_$_INSTANCE_METHODS_HAPCameraKeyID
+ __OBJC_$_INSTANCE_METHODS_HAPCameraRecordingPublishingPoint
+ __OBJC_$_INSTANCE_METHODS_HAPCameraSensors
+ __OBJC_$_INSTANCE_METHODS_HAPCameraVideoQualityWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPCameraVideoStreamCapabilities
+ __OBJC_$_INSTANCE_METHODS_HAPCameraZones
+ __OBJC_$_INSTANCE_METHODS_HAPPolygon
+ __OBJC_$_INSTANCE_METHODS_HAPRTPStreamingControlCommandWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPRTPStreamingControlRequest
+ __OBJC_$_INSTANCE_METHODS_HAPRTPStreamingControlResponse
+ __OBJC_$_INSTANCE_METHODS_HAPRTPStreamingControlStatusWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPSensorConfiguration
+ __OBJC_$_INSTANCE_METHODS_HAPSensorDimensions
+ __OBJC_$_INSTANCE_METHODS_HAPSupportedAudioStreamTiers
+ __OBJC_$_INSTANCE_METHODS_HAPSupportedVideoStreamTiers
+ __OBJC_$_INSTANCE_METHODS_HAPSystemKeychainStoreDefaultDataSource
+ __OBJC_$_INSTANCE_METHODS_HAPVideoCodecTypeWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPVideoStreamTier
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCICECandidate
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCOfferStatusWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCProvideAnswerRequest
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCReofferRequest
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCReofferResponse
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCSFrameConfiguration
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCSolicitOfferRequest
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCSolicitOfferResponse
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCStreamingControlRequest
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCStreamingControlResponse
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCStreamingControlStatusWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPWebRTCStreamingStatusWrapper
+ __OBJC_$_INSTANCE_METHODS_HAPZoneDataV2
+ __OBJC_$_INSTANCE_VARIABLES_HAPAudioCodecBitDepthWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPAudioStreamTier
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferEvent
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferEventCMAFSessionStart
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferEventCMAFSessionStop
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferEventCommandRequest
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferEventCommandResponse
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferEventCommandTypeWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferEventMotion
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferEventTypeWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferInfo
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferInfoResponse
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferInterval
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferTypeWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferUploadCommandRequest
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferUploadCommandResponse
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferUploadCommandTypeWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraBufferUploadStopActionWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraCapabilitiesResponse
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraClientCSR
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraClientCertificate
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraClientCertificateStatus
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraKey
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraKeyID
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraRecordingPublishingPoint
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraSensors
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraVideoQualityWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraVideoStreamCapabilities
+ __OBJC_$_INSTANCE_VARIABLES_HAPCameraZones
+ __OBJC_$_INSTANCE_VARIABLES_HAPPolygon
+ __OBJC_$_INSTANCE_VARIABLES_HAPRTPStreamingControlCommandWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPRTPStreamingControlRequest
+ __OBJC_$_INSTANCE_VARIABLES_HAPRTPStreamingControlResponse
+ __OBJC_$_INSTANCE_VARIABLES_HAPRTPStreamingControlStatusWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPSensorConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_HAPSensorDimensions
+ __OBJC_$_INSTANCE_VARIABLES_HAPSupportedAudioStreamTiers
+ __OBJC_$_INSTANCE_VARIABLES_HAPSupportedVideoStreamTiers
+ __OBJC_$_INSTANCE_VARIABLES_HAPVideoCodecTypeWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPVideoStreamTier
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCICECandidate
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCOfferStatusWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCProvideAnswerRequest
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCReofferRequest
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCReofferResponse
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCSFrameConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCSolicitOfferRequest
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCSolicitOfferResponse
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCStreamingControlRequest
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCStreamingControlResponse
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCStreamingControlStatusWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPWebRTCStreamingStatusWrapper
+ __OBJC_$_INSTANCE_VARIABLES_HAPZoneDataV2
+ __OBJC_$_PROP_LIST_HAP2AccessoryServerDelegate
+ __OBJC_$_PROP_LIST_HAPAudioCodecBitDepthWrapper
+ __OBJC_$_PROP_LIST_HAPAudioStreamTier
+ __OBJC_$_PROP_LIST_HAPCameraBufferEvent
+ __OBJC_$_PROP_LIST_HAPCameraBufferEventCMAFSessionStart
+ __OBJC_$_PROP_LIST_HAPCameraBufferEventCMAFSessionStop
+ __OBJC_$_PROP_LIST_HAPCameraBufferEventCommandRequest
+ __OBJC_$_PROP_LIST_HAPCameraBufferEventCommandResponse
+ __OBJC_$_PROP_LIST_HAPCameraBufferEventCommandTypeWrapper
+ __OBJC_$_PROP_LIST_HAPCameraBufferEventMotion
+ __OBJC_$_PROP_LIST_HAPCameraBufferEventTypeWrapper
+ __OBJC_$_PROP_LIST_HAPCameraBufferInfo
+ __OBJC_$_PROP_LIST_HAPCameraBufferInfoResponse
+ __OBJC_$_PROP_LIST_HAPCameraBufferInterval
+ __OBJC_$_PROP_LIST_HAPCameraBufferTypeWrapper
+ __OBJC_$_PROP_LIST_HAPCameraBufferUploadCommandRequest
+ __OBJC_$_PROP_LIST_HAPCameraBufferUploadCommandResponse
+ __OBJC_$_PROP_LIST_HAPCameraBufferUploadCommandTypeWrapper
+ __OBJC_$_PROP_LIST_HAPCameraBufferUploadStopActionWrapper
+ __OBJC_$_PROP_LIST_HAPCameraCapabilitiesResponse
+ __OBJC_$_PROP_LIST_HAPCameraClientCSR
+ __OBJC_$_PROP_LIST_HAPCameraClientCertificate
+ __OBJC_$_PROP_LIST_HAPCameraClientCertificateStatus
+ __OBJC_$_PROP_LIST_HAPCameraKey
+ __OBJC_$_PROP_LIST_HAPCameraKeyID
+ __OBJC_$_PROP_LIST_HAPCameraRecordingPublishingPoint
+ __OBJC_$_PROP_LIST_HAPCameraSensors
+ __OBJC_$_PROP_LIST_HAPCameraVideoQualityWrapper
+ __OBJC_$_PROP_LIST_HAPCameraVideoStreamCapabilities
+ __OBJC_$_PROP_LIST_HAPCameraZones
+ __OBJC_$_PROP_LIST_HAPPolygon
+ __OBJC_$_PROP_LIST_HAPRTPStreamingControlCommandWrapper
+ __OBJC_$_PROP_LIST_HAPRTPStreamingControlRequest
+ __OBJC_$_PROP_LIST_HAPRTPStreamingControlResponse
+ __OBJC_$_PROP_LIST_HAPRTPStreamingControlStatusWrapper
+ __OBJC_$_PROP_LIST_HAPSensorConfiguration
+ __OBJC_$_PROP_LIST_HAPSensorDimensions
+ __OBJC_$_PROP_LIST_HAPSupportedAudioStreamTiers
+ __OBJC_$_PROP_LIST_HAPSupportedVideoStreamTiers
+ __OBJC_$_PROP_LIST_HAPSystemKeychainStoreDataSource
+ __OBJC_$_PROP_LIST_HAPSystemKeychainStoreDefaultDataSource
+ __OBJC_$_PROP_LIST_HAPVideoCodecTypeWrapper
+ __OBJC_$_PROP_LIST_HAPVideoStreamTier
+ __OBJC_$_PROP_LIST_HAPWebRTCICECandidate
+ __OBJC_$_PROP_LIST_HAPWebRTCOfferStatusWrapper
+ __OBJC_$_PROP_LIST_HAPWebRTCProvideAnswerRequest
+ __OBJC_$_PROP_LIST_HAPWebRTCReofferRequest
+ __OBJC_$_PROP_LIST_HAPWebRTCReofferResponse
+ __OBJC_$_PROP_LIST_HAPWebRTCSFrameConfiguration
+ __OBJC_$_PROP_LIST_HAPWebRTCSolicitOfferRequest
+ __OBJC_$_PROP_LIST_HAPWebRTCSolicitOfferResponse
+ __OBJC_$_PROP_LIST_HAPWebRTCStreamingControlRequest
+ __OBJC_$_PROP_LIST_HAPWebRTCStreamingControlResponse
+ __OBJC_$_PROP_LIST_HAPWebRTCStreamingControlStatusWrapper
+ __OBJC_$_PROP_LIST_HAPWebRTCStreamingStatusWrapper
+ __OBJC_$_PROP_LIST_HAPZoneDataV2
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_HAPSystemKeychainStoreDataSource
+ __OBJC_$_PROTOCOL_METHOD_TYPES_HAPSystemKeychainStoreDataSource
+ __OBJC_$_PROTOCOL_REFS_HAPSystemKeychainStoreDataSource
+ __OBJC_CLASS_PROTOCOLS_$_HAPAudioCodecBitDepthWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPAudioStreamTier
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferEvent
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferEventCMAFSessionStart
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferEventCMAFSessionStop
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferEventCommandRequest
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferEventCommandResponse
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferEventCommandTypeWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferEventMotion
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferEventTypeWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferInfo
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferInfoResponse
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferInterval
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferTypeWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferUploadCommandRequest
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferUploadCommandResponse
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferUploadCommandTypeWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraBufferUploadStopActionWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraCapabilitiesResponse
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraClientCSR
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraClientCertificate
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraClientCertificateStatus
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraKey
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraKeyID
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraRecordingPublishingPoint
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraSensors
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraVideoQualityWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraVideoStreamCapabilities
+ __OBJC_CLASS_PROTOCOLS_$_HAPCameraZones
+ __OBJC_CLASS_PROTOCOLS_$_HAPPolygon
+ __OBJC_CLASS_PROTOCOLS_$_HAPRTPStreamingControlCommandWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPRTPStreamingControlRequest
+ __OBJC_CLASS_PROTOCOLS_$_HAPRTPStreamingControlResponse
+ __OBJC_CLASS_PROTOCOLS_$_HAPRTPStreamingControlStatusWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPSensorConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_HAPSensorDimensions
+ __OBJC_CLASS_PROTOCOLS_$_HAPSupportedAudioStreamTiers
+ __OBJC_CLASS_PROTOCOLS_$_HAPSupportedVideoStreamTiers
+ __OBJC_CLASS_PROTOCOLS_$_HAPSystemKeychainStoreDefaultDataSource
+ __OBJC_CLASS_PROTOCOLS_$_HAPVideoCodecTypeWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPVideoStreamTier
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCICECandidate
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCOfferStatusWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCProvideAnswerRequest
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCReofferRequest
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCReofferResponse
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCSFrameConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCSolicitOfferRequest
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCSolicitOfferResponse
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCStreamingControlRequest
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCStreamingControlResponse
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCStreamingControlStatusWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPWebRTCStreamingStatusWrapper
+ __OBJC_CLASS_PROTOCOLS_$_HAPZoneDataV2
+ __OBJC_CLASS_RO_$_HAP2ThreadNetworkUtil
+ __OBJC_CLASS_RO_$_HAPAudioCodecBitDepthWrapper
+ __OBJC_CLASS_RO_$_HAPAudioStreamTier
+ __OBJC_CLASS_RO_$_HAPCameraBufferEvent
+ __OBJC_CLASS_RO_$_HAPCameraBufferEventCMAFSessionStart
+ __OBJC_CLASS_RO_$_HAPCameraBufferEventCMAFSessionStop
+ __OBJC_CLASS_RO_$_HAPCameraBufferEventCommandRequest
+ __OBJC_CLASS_RO_$_HAPCameraBufferEventCommandResponse
+ __OBJC_CLASS_RO_$_HAPCameraBufferEventCommandTypeWrapper
+ __OBJC_CLASS_RO_$_HAPCameraBufferEventMotion
+ __OBJC_CLASS_RO_$_HAPCameraBufferEventTypeWrapper
+ __OBJC_CLASS_RO_$_HAPCameraBufferInfo
+ __OBJC_CLASS_RO_$_HAPCameraBufferInfoResponse
+ __OBJC_CLASS_RO_$_HAPCameraBufferInterval
+ __OBJC_CLASS_RO_$_HAPCameraBufferTypeWrapper
+ __OBJC_CLASS_RO_$_HAPCameraBufferUploadCommandRequest
+ __OBJC_CLASS_RO_$_HAPCameraBufferUploadCommandResponse
+ __OBJC_CLASS_RO_$_HAPCameraBufferUploadCommandTypeWrapper
+ __OBJC_CLASS_RO_$_HAPCameraBufferUploadStopActionWrapper
+ __OBJC_CLASS_RO_$_HAPCameraCapabilitiesResponse
+ __OBJC_CLASS_RO_$_HAPCameraClientCSR
+ __OBJC_CLASS_RO_$_HAPCameraClientCertificate
+ __OBJC_CLASS_RO_$_HAPCameraClientCertificateStatus
+ __OBJC_CLASS_RO_$_HAPCameraKey
+ __OBJC_CLASS_RO_$_HAPCameraKeyID
+ __OBJC_CLASS_RO_$_HAPCameraRecordingPublishingPoint
+ __OBJC_CLASS_RO_$_HAPCameraSensors
+ __OBJC_CLASS_RO_$_HAPCameraVideoQualityWrapper
+ __OBJC_CLASS_RO_$_HAPCameraVideoStreamCapabilities
+ __OBJC_CLASS_RO_$_HAPCameraZones
+ __OBJC_CLASS_RO_$_HAPPolygon
+ __OBJC_CLASS_RO_$_HAPRTPStreamingControlCommandWrapper
+ __OBJC_CLASS_RO_$_HAPRTPStreamingControlRequest
+ __OBJC_CLASS_RO_$_HAPRTPStreamingControlResponse
+ __OBJC_CLASS_RO_$_HAPRTPStreamingControlStatusWrapper
+ __OBJC_CLASS_RO_$_HAPSensorConfiguration
+ __OBJC_CLASS_RO_$_HAPSensorDimensions
+ __OBJC_CLASS_RO_$_HAPSupportedAudioStreamTiers
+ __OBJC_CLASS_RO_$_HAPSupportedVideoStreamTiers
+ __OBJC_CLASS_RO_$_HAPSystemKeychainStoreDefaultDataSource
+ __OBJC_CLASS_RO_$_HAPVideoCodecTypeWrapper
+ __OBJC_CLASS_RO_$_HAPVideoStreamTier
+ __OBJC_CLASS_RO_$_HAPWebRTCICECandidate
+ __OBJC_CLASS_RO_$_HAPWebRTCOfferStatusWrapper
+ __OBJC_CLASS_RO_$_HAPWebRTCProvideAnswerRequest
+ __OBJC_CLASS_RO_$_HAPWebRTCReofferRequest
+ __OBJC_CLASS_RO_$_HAPWebRTCReofferResponse
+ __OBJC_CLASS_RO_$_HAPWebRTCSFrameConfiguration
+ __OBJC_CLASS_RO_$_HAPWebRTCSolicitOfferRequest
+ __OBJC_CLASS_RO_$_HAPWebRTCSolicitOfferResponse
+ __OBJC_CLASS_RO_$_HAPWebRTCStreamingControlRequest
+ __OBJC_CLASS_RO_$_HAPWebRTCStreamingControlResponse
+ __OBJC_CLASS_RO_$_HAPWebRTCStreamingControlStatusWrapper
+ __OBJC_CLASS_RO_$_HAPWebRTCStreamingStatusWrapper
+ __OBJC_CLASS_RO_$_HAPZoneDataV2
+ __OBJC_LABEL_PROTOCOL_$_HAPSystemKeychainStoreDataSource
+ __OBJC_METACLASS_RO_$_HAP2ThreadNetworkUtil
+ __OBJC_METACLASS_RO_$_HAPAudioCodecBitDepthWrapper
+ __OBJC_METACLASS_RO_$_HAPAudioStreamTier
+ __OBJC_METACLASS_RO_$_HAPCameraBufferEvent
+ __OBJC_METACLASS_RO_$_HAPCameraBufferEventCMAFSessionStart
+ __OBJC_METACLASS_RO_$_HAPCameraBufferEventCMAFSessionStop
+ __OBJC_METACLASS_RO_$_HAPCameraBufferEventCommandRequest
+ __OBJC_METACLASS_RO_$_HAPCameraBufferEventCommandResponse
+ __OBJC_METACLASS_RO_$_HAPCameraBufferEventCommandTypeWrapper
+ __OBJC_METACLASS_RO_$_HAPCameraBufferEventMotion
+ __OBJC_METACLASS_RO_$_HAPCameraBufferEventTypeWrapper
+ __OBJC_METACLASS_RO_$_HAPCameraBufferInfo
+ __OBJC_METACLASS_RO_$_HAPCameraBufferInfoResponse
+ __OBJC_METACLASS_RO_$_HAPCameraBufferInterval
+ __OBJC_METACLASS_RO_$_HAPCameraBufferTypeWrapper
+ __OBJC_METACLASS_RO_$_HAPCameraBufferUploadCommandRequest
+ __OBJC_METACLASS_RO_$_HAPCameraBufferUploadCommandResponse
+ __OBJC_METACLASS_RO_$_HAPCameraBufferUploadCommandTypeWrapper
+ __OBJC_METACLASS_RO_$_HAPCameraBufferUploadStopActionWrapper
+ __OBJC_METACLASS_RO_$_HAPCameraCapabilitiesResponse
+ __OBJC_METACLASS_RO_$_HAPCameraClientCSR
+ __OBJC_METACLASS_RO_$_HAPCameraClientCertificate
+ __OBJC_METACLASS_RO_$_HAPCameraClientCertificateStatus
+ __OBJC_METACLASS_RO_$_HAPCameraKey
+ __OBJC_METACLASS_RO_$_HAPCameraKeyID
+ __OBJC_METACLASS_RO_$_HAPCameraRecordingPublishingPoint
+ __OBJC_METACLASS_RO_$_HAPCameraSensors
+ __OBJC_METACLASS_RO_$_HAPCameraVideoQualityWrapper
+ __OBJC_METACLASS_RO_$_HAPCameraVideoStreamCapabilities
+ __OBJC_METACLASS_RO_$_HAPCameraZones
+ __OBJC_METACLASS_RO_$_HAPPolygon
+ __OBJC_METACLASS_RO_$_HAPRTPStreamingControlCommandWrapper
+ __OBJC_METACLASS_RO_$_HAPRTPStreamingControlRequest
+ __OBJC_METACLASS_RO_$_HAPRTPStreamingControlResponse
+ __OBJC_METACLASS_RO_$_HAPRTPStreamingControlStatusWrapper
+ __OBJC_METACLASS_RO_$_HAPSensorConfiguration
+ __OBJC_METACLASS_RO_$_HAPSensorDimensions
+ __OBJC_METACLASS_RO_$_HAPSupportedAudioStreamTiers
+ __OBJC_METACLASS_RO_$_HAPSupportedVideoStreamTiers
+ __OBJC_METACLASS_RO_$_HAPSystemKeychainStoreDefaultDataSource
+ __OBJC_METACLASS_RO_$_HAPVideoCodecTypeWrapper
+ __OBJC_METACLASS_RO_$_HAPVideoStreamTier
+ __OBJC_METACLASS_RO_$_HAPWebRTCICECandidate
+ __OBJC_METACLASS_RO_$_HAPWebRTCOfferStatusWrapper
+ __OBJC_METACLASS_RO_$_HAPWebRTCProvideAnswerRequest
+ __OBJC_METACLASS_RO_$_HAPWebRTCReofferRequest
+ __OBJC_METACLASS_RO_$_HAPWebRTCReofferResponse
+ __OBJC_METACLASS_RO_$_HAPWebRTCSFrameConfiguration
+ __OBJC_METACLASS_RO_$_HAPWebRTCSolicitOfferRequest
+ __OBJC_METACLASS_RO_$_HAPWebRTCSolicitOfferResponse
+ __OBJC_METACLASS_RO_$_HAPWebRTCStreamingControlRequest
+ __OBJC_METACLASS_RO_$_HAPWebRTCStreamingControlResponse
+ __OBJC_METACLASS_RO_$_HAPWebRTCStreamingControlStatusWrapper
+ __OBJC_METACLASS_RO_$_HAPWebRTCStreamingStatusWrapper
+ __OBJC_METACLASS_RO_$_HAPZoneDataV2
+ __OBJC_PROTOCOL_$_HAPSystemKeychainStoreDataSource
+ __OBJC_PROTOCOL_REFERENCE_$_HAP2UnpairedAccessoryServer
+ ___48-[HAPAccessoryServerIP startPairingWithRequest:]_block_invoke_4
+ ___50-[HAP2AccessoryServer(Paired) _updateAccessories:]_block_invoke
+ ___55+[HAPSystemKeychainStore _systemKeychainStoreSingleton]_block_invoke
+ ___56-[HAPSystemKeychainStore hh2KeychainItemWithIdentifier:]_block_invoke
+ ___62-[HAP2AccessoryServer(Paired) _updateAccessoriesWithActivity:]_block_invoke
+ ___62-[HAP2AccessoryServer(Paired) _updateAccessoriesWithActivity:]_block_invoke_2
+ ___62-[HAPWACAccessoryBrowser refreshScanResultForSSID:completion:]_block_invoke
+ ___63-[HAPWACAccessoryBrowser _refreshScanResultForSSID:completion:]_block_invoke
+ ___64-[HAP2AccessoryServer _directlyUpdateConnectionState:withError:]_block_invoke
+ ___65-[HAP2AccessoryServer(Unpaired) _handleUpdatedRemovedAccessories]_block_invoke
+ ___67-[HAPAccessoryServerIP _sendListPairingsWithData:queue:completion:]_block_invoke
+ ___69-[HAP2AccessoryServer(Unpaired) _handleDiscoveredRemovedAccessories:]_block_invoke
+ ___74-[HAPAccessoryServerHAP2Adapter discoverRemovedAccessoriesWithCompletion:]_block_invoke
+ ___75-[HAPAccessoryServer enableRemovedAccessoryKey:completionQueue:completion:]_block_invoke
+ ___77-[HAPAccessoryServer removePairingsWithRemovedAccessoryKey:queue:completion:]_block_invoke
+ ___77-[HAPAccessoryServer removePairingsWithRemovedAccessoryKey:queue:completion:]_block_invoke_2
+ ___77-[HAPAccessoryServer removePairingsWithRemovedAccessoryKey:queue:completion:]_block_invoke_3
+ ___78-[HAP2AccessoryServerController _getPairingsCharacteristicForAccessory:error:]_block_invoke
+ ___79-[HAP2AccessoryServer(Unpaired) getPairingsWithRemovedAccessoryKey:completion:]_block_invoke
+ ___79-[HAP2AccessoryServer(Unpaired) getPairingsWithRemovedAccessoryKey:completion:]_block_invoke_2
+ ___80-[HAPAccessoryServerIP _establishSecureSessionAndListPairings:queue:completion:]_block_invoke
+ ___80-[HAPAccessoryServerIP _establishSecureSessionAndListPairings:queue:completion:]_block_invoke_2
+ ___80-[HAPAccessoryServerIP _establishSecureSessionAndListPairings:queue:completion:]_block_invoke_3
+ ___81-[HAP2AccessoryServer(Unpaired) _handleUpdatedRemovedProtocolInformationService:]_block_invoke
+ ___82-[HAP2AccessoryServer(Unpaired) _handleUpdatedRemovedAccessoryInformationService:]_block_invoke
+ ___83-[_HAPAccessoryServerBTLE200 enableRemovedAccessoryKey:completionQueue:completion:]_block_invoke
+ ___86-[HAPAccessoryServerHAP2Adapter enableRemovedAccessoryKey:completionQueue:completion:]_block_invoke
+ ___88-[HAP2AccessoryServer(Unpaired) removeUnpairedAccessoryPairing:accessoryKey:completion:]_block_invoke
+ ___88-[HAP2AccessoryServer(Unpaired) removeUnpairedAccessoryPairing:accessoryKey:completion:]_block_invoke_2
+ ___92-[HAP2AccessoryServer(Unpaired) updateRemovedAccessoriesWithReason:accessoryKey:completion:]_block_invoke
+ ___92-[HAP2AccessoryServer(Unpaired) updateRemovedAccessoriesWithReason:accessoryKey:completion:]_block_invoke_2
+ ___93-[HAPAccessoryServerIP _establishSecureSessionAndListPairingsWithCompletionQueue:completion:]_block_invoke
+ ___block_descriptor_40_e8_32s_e51_q24?0"HAPPairingIdentity"8"HAPPairingIdentity"16l
+ ___block_descriptor_48_e8_32bs40w_e23_v20?0i8^{__CFArray=}12l
+ ___block_descriptor_48_e8_32r40w_e5_v8?0l
+ ___block_descriptor_64_e8_32s40bs48r56w_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48bs56w_e23_"<HAP2Cancelable>"8?0l
+ ___block_descriptor_64_e8_32s40s48s56bs_e17_v16?0"NSError"8l
+ ___block_descriptor_72_e8_32s40s48bs56r64r_e17_v16?0"NSError"8l
+ ___copy_helper_block_e8_32s40b48r56w
+ ___copy_helper_block_e8_32s40s48b56r64r
+ ___destroy_helper_block_e8_32s40s48r56w
+ ___gxx_personality_v0
+ __block_literal_global.10327
+ __block_literal_global.11113
+ __block_literal_global.1124
+ __block_literal_global.11897
+ __block_literal_global.12280
+ __block_literal_global.1291
+ __block_literal_global.1328
+ __block_literal_global.14286
+ __block_literal_global.1620
+ __block_literal_global.16864
+ __block_literal_global.17295
+ __block_literal_global.178
+ __block_literal_global.18643
+ __block_literal_global.19123
+ __block_literal_global.20536
+ __block_literal_global.21840
+ __block_literal_global.221
+ __block_literal_global.22118
+ __block_literal_global.2226
+ __block_literal_global.22586
+ __block_literal_global.23522
+ __block_literal_global.24958
+ __block_literal_global.252
+ __block_literal_global.25298
+ __block_literal_global.260
+ __block_literal_global.263
+ __block_literal_global.265
+ __block_literal_global.26746
+ __block_literal_global.272
+ __block_literal_global.27373
+ __block_literal_global.277
+ __block_literal_global.296
+ __block_literal_global.3058
+ __block_literal_global.351
+ __block_literal_global.4025
+ __block_literal_global.462
+ __block_literal_global.464
+ __block_literal_global.466
+ __block_literal_global.468
+ __block_literal_global.470
+ __block_literal_global.472
+ __block_literal_global.5572
+ __block_literal_global.5785
+ __block_literal_global.6577
+ __block_literal_global.6718
+ __block_literal_global.7773
+ __block_literal_global.8687
+ __block_literal_global.9147
+ __block_literal_global.921
+ __block_literal_global.935
+ __block_literal_global.9736
+ __swift_FORCE_LOAD_$_swiftAccelerate
+ __swift_FORCE_LOAD_$_swiftAccelerate_$_CoreHAP
+ __swift_FORCE_LOAD_$_swiftCoreAudio
+ __swift_FORCE_LOAD_$_swiftCoreAudio_$_CoreHAP
+ __swift_FORCE_LOAD_$_swiftMetal
+ __swift_FORCE_LOAD_$_swiftMetal_$_CoreHAP
+ __swift_FORCE_LOAD_$_swiftOSLog
+ __swift_FORCE_LOAD_$_swiftOSLog_$_CoreHAP
+ __swift_FORCE_LOAD_$_swiftQuartzCore
+ __swift_FORCE_LOAD_$_swiftQuartzCore_$_CoreHAP
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers_$_CoreHAP
+ __swift_FORCE_LOAD_$_swiftsimd
+ __swift_FORCE_LOAD_$_swiftsimd_$_CoreHAP
+ _freeifaddrs
+ _getifaddrs
+ _kCFPreferencesCurrentApplication
+ _objc_msgSend$CA
+ _objc_msgSend$CMAFSessionID
+ _objc_msgSend$CMAFSessionStart
+ _objc_msgSend$CMAFSessionStop
+ _objc_msgSend$CSR
+ _objc_msgSend$KID
+ _objc_msgSend$SDPAnswer
+ _objc_msgSend$SDPMLineIndex
+ _objc_msgSend$SDPMid
+ _objc_msgSend$SDPOffer
+ _objc_msgSend$SFrameConfiguration
+ _objc_msgSend$URL
+ _objc_msgSend$_completeRefreshScanWithResult:
+ _objc_msgSend$_createStandardSecuritySession
+ _objc_msgSend$_establishSecureSessionAndListPairings:queue:completion:
+ _objc_msgSend$_establishSecureSessionAndListPairingsWithCompletionQueue:completion:
+ _objc_msgSend$_handleRefreshScanResults:status:
+ _objc_msgSend$_interface:hasAddressesWithPrefix:
+ _objc_msgSend$_newLowestUUIDUsernameForHH2ControllerKey
+ _objc_msgSend$_preferredHH2ControllerKey
+ _objc_msgSend$_refreshScanResultForSSID:completion:
+ _objc_msgSend$_sendListPairingsWithData:queue:completion:
+ _objc_msgSend$_systemKeychainStoreSingleton
+ _objc_msgSend$_updateServerMetadata:controller:
+ _objc_msgSend$accessoryServerHasActiveClients:
+ _objc_msgSend$active
+ _objc_msgSend$additionalCandidates
+ _objc_msgSend$allowsRemovedAccessoryKeys
+ _objc_msgSend$audioCipherSuite
+ _objc_msgSend$audioSSRC
+ _objc_msgSend$audioTier
+ _objc_msgSend$averageBitrate
+ _objc_msgSend$baseKey
+ _objc_msgSend$bitDepth
+ _objc_msgSend$buffers
+ _objc_msgSend$cameraSensors
+ _objc_msgSend$candidate
+ _objc_msgSend$clientCertificate
+ _objc_msgSend$clipID
+ _objc_msgSend$codec
+ _objc_msgSend$dataSource
+ _objc_msgSend$deleteRemovedAccessoryKeyForName:error:
+ _objc_msgSend$discoverRemovedAccessoriesWithCompletion:
+ _objc_msgSend$enableRemovedAccessoryKey:completionQueue:completion:
+ _objc_msgSend$events
+ _objc_msgSend$frameRate
+ _objc_msgSend$framesPerSecond
+ _objc_msgSend$getPairingsWithRemovedAccessoryKey:completion:
+ _objc_msgSend$height
+ _objc_msgSend$initWithActive:
+ _objc_msgSend$initWithAudioCipherSuite:videoCipherSuite:baseKey:keyID:ratchetBits:ratchetTime:
+ _objc_msgSend$initWithCMAFSessionID:
+ _objc_msgSend$initWithCSR:
+ _objc_msgSend$initWithCameraSensors:
+ _objc_msgSend$initWithCandidate:SDPMid:SDPMLineIndex:
+ _objc_msgSend$initWithClientCertificate:CA:
+ _objc_msgSend$initWithClipID:
+ _objc_msgSend$initWithCodec:payloadType:tiers:
+ _objc_msgSend$initWithCommand:sequenceNumber:limit:
+ _objc_msgSend$initWithDataSource:
+ _objc_msgSend$initWithEvents:
+ _objc_msgSend$initWithIdentifier:count:vertices:
+ _objc_msgSend$initWithIdentifier:quality:targetAverageBitrate:width:height:frameRate:
+ _objc_msgSend$initWithIdentifier:quality:width:height:framesPerSecond:averageBitrate:peakBitrate:
+ _objc_msgSend$initWithIdentifier:targetAverageBitrate:sampleRate:bitDepth:packetTime:numberOfChannels:
+ _objc_msgSend$initWithIdentifier:type:intervals:
+ _objc_msgSend$initWithInverted:count:polygons:
+ _objc_msgSend$initWithKey:keyNumber:
+ _objc_msgSend$initWithKeyID:
+ _objc_msgSend$initWithNeedsUpdate:
+ _objc_msgSend$initWithSFrameConfiguration:
+ _objc_msgSend$initWithSensorDimensions:
+ _objc_msgSend$initWithSequenceNumber:count:
+ _objc_msgSend$initWithSequenceNumber:type:CMAFSessionStart:CMAFSessionStop:motion:
+ _objc_msgSend$initWithSessionID:command:start:stop:stopAction:
+ _objc_msgSend$initWithSessionIdentifier:
+ _objc_msgSend$initWithSessionIdentifier:SDPAnswer:additionalCandidates:
+ _objc_msgSend$initWithSessionIdentifier:SDPAnswer:status:
+ _objc_msgSend$initWithSessionIdentifier:SDPOffer:SFrameConfiguration:
+ _objc_msgSend$initWithSessionIdentifier:SDPOffer:additionalCandidates:status:KID:
+ _objc_msgSend$initWithSessionIdentifier:command:videoTier:videoSSRC:audioTier:audioSSRC:
+ _objc_msgSend$initWithSessionIdentifier:status:
+ _objc_msgSend$initWithURL:serverCertificate:
+ _objc_msgSend$initWithVersion:buffers:
+ _objc_msgSend$initWithVersion:videoStreamCapabilities:cameraSensors:
+ _objc_msgSend$initWithWidth:height:
+ _objc_msgSend$initWithZoneDataVersion:zoneData:
+ _objc_msgSend$intervals
+ _objc_msgSend$inverted
+ _objc_msgSend$isHH2KeyRollEnabled
+ _objc_msgSend$isThreadRadioAvailable
+ _objc_msgSend$keyID
+ _objc_msgSend$keyNumber
+ _objc_msgSend$lastScanUptime
+ _objc_msgSend$limit
+ _objc_msgSend$listPairingsWithCompletionQueue:completionHandler:
+ _objc_msgSend$managesConnectionStateExternally
+ _objc_msgSend$motion
+ _objc_msgSend$needsUpdate
+ _objc_msgSend$numberOfChannels
+ _objc_msgSend$pairSetupSession:pairSetupType:features:error:
+ _objc_msgSend$payloadType
+ _objc_msgSend$peakBitrate
+ _objc_msgSend$pendingBonjourAdd
+ _objc_msgSend$polygons
+ _objc_msgSend$quality
+ _objc_msgSend$ratchetBits
+ _objc_msgSend$ratchetTime
+ _objc_msgSend$refreshScanCompletion
+ _objc_msgSend$refreshingScanSSID
+ _objc_msgSend$removeUnpairedAccessoryPairing:accessoryKey:completion:
+ _objc_msgSend$removedAccessoryDiscoveryCompletionHandlers
+ _objc_msgSend$removedAccessoryIdentifiers
+ _objc_msgSend$removedAccessoryKey
+ _objc_msgSend$revision
+ _objc_msgSend$sensorDimensions
+ _objc_msgSend$sequenceNumber
+ _objc_msgSend$serverCertificate
+ _objc_msgSend$sessionID
+ _objc_msgSend$setActive:
+ _objc_msgSend$setAdditionalCandidates:
+ _objc_msgSend$setAudioCipherSuite:
+ _objc_msgSend$setAudioSSRC:
+ _objc_msgSend$setAudioTier:
+ _objc_msgSend$setAverageBitrate:
+ _objc_msgSend$setBaseKey:
+ _objc_msgSend$setBitDepth:
+ _objc_msgSend$setBuffers:
+ _objc_msgSend$setCA:
+ _objc_msgSend$setCMAFSessionID:
+ _objc_msgSend$setCMAFSessionStart:
+ _objc_msgSend$setCMAFSessionStop:
+ _objc_msgSend$setCSR:
+ _objc_msgSend$setCameraSensors:
+ _objc_msgSend$setCandidate:
+ _objc_msgSend$setClientCertificate:
+ _objc_msgSend$setClipID:
+ _objc_msgSend$setCodec:
+ _objc_msgSend$setCount:
+ _objc_msgSend$setEvents:
+ _objc_msgSend$setFrameRate:
+ _objc_msgSend$setFramesPerSecond:
+ _objc_msgSend$setHeight:
+ _objc_msgSend$setIntervals:
+ _objc_msgSend$setInverted:
+ _objc_msgSend$setKID:
+ _objc_msgSend$setKeyID:
+ _objc_msgSend$setKeyNumber:
+ _objc_msgSend$setLastScanUptime:
+ _objc_msgSend$setLimit:
+ _objc_msgSend$setMotion:
+ _objc_msgSend$setNeedsUpdate:
+ _objc_msgSend$setNumberOfChannels:
+ _objc_msgSend$setPayloadType:
+ _objc_msgSend$setPeakBitrate:
+ _objc_msgSend$setPendingBonjourAdd:
+ _objc_msgSend$setPolygons:
+ _objc_msgSend$setQuality:
+ _objc_msgSend$setRatchetBits:
+ _objc_msgSend$setRatchetTime:
+ _objc_msgSend$setRefreshScanCompletion:
+ _objc_msgSend$setRefreshingScanSSID:
+ _objc_msgSend$setRemovedAccessoryKey:
+ _objc_msgSend$setSDPAnswer:
+ _objc_msgSend$setSDPMLineIndex:
+ _objc_msgSend$setSDPMid:
+ _objc_msgSend$setSDPOffer:
+ _objc_msgSend$setSFrameConfiguration:
+ _objc_msgSend$setSensorDimensions:
+ _objc_msgSend$setSequenceNumber:
+ _objc_msgSend$setServerCertificate:
+ _objc_msgSend$setSessionID:
+ _objc_msgSend$setStart:
+ _objc_msgSend$setStop:
+ _objc_msgSend$setStopAction:
+ _objc_msgSend$setTargetAverageBitrate:
+ _objc_msgSend$setTiers:
+ _objc_msgSend$setURL:
+ _objc_msgSend$setVertices:
+ _objc_msgSend$setVideoCipherSuite:
+ _objc_msgSend$setVideoSSRC:
+ _objc_msgSend$setVideoStreamCapabilities:
+ _objc_msgSend$setVideoTier:
+ _objc_msgSend$setWidth:
+ _objc_msgSend$setZoneData:
+ _objc_msgSend$setZoneDataVersion:
+ _objc_msgSend$stopAction
+ _objc_msgSend$targetAverageBitrate
+ _objc_msgSend$threadMeshLocalPrefix
+ _objc_msgSend$tiers
+ _objc_msgSend$timeIntervalSince1970
+ _objc_msgSend$updateRemovedAccessoriesWithReason:accessoryKey:completion:
+ _objc_msgSend$vertices
+ _objc_msgSend$videoCipherSuite
+ _objc_msgSend$videoSSRC
+ _objc_msgSend$videoStreamCapabilities
+ _objc_msgSend$videoTier
+ _objc_msgSend$wasRemovedFromHome:
+ _objc_msgSend$width
+ _objc_msgSend$zoneData
+ _objc_msgSend$zoneDataVersion
+ _strcmp
+ _systemKeychainStoreSingleton.systemStore
+ _systemKeychainStoreSingleton.systemStoreAllocated
+ _userInfoFromOSStatus
+ hkConfig.23506
+ logCategory._hmf_once_t146
+ logCategory._hmf_once_t342
+ logCategory._hmf_once_t35.10326
+ logCategory._hmf_once_t415
+ logCategory._hmf_once_t43
+ logCategory._hmf_once_t51
+ logCategory._hmf_once_t58
+ logCategory._hmf_once_t99
+ logCategory._hmf_once_v100
+ logCategory._hmf_once_v147
+ logCategory._hmf_once_v343
+ logCategory._hmf_once_v36.10328
+ logCategory._hmf_once_v416
+ logCategory._hmf_once_v44
+ logCategory._hmf_once_v52
+ logCategory._hmf_once_v59
+ sharedInstance.onceToken.17294
- +[HAPAccessoryServerIPCacheData logCategory]
- -[HAP2AccessoryServerController _getPairingsCharacteristicForServer:error:]
- -[HAPAccessoryServerBrowser pairSetupSession:pairSetupType:features:]
- -[HAPAccessoryServerBrowserIP _doStartDiscoveringAccessoryServers]
- -[HAPAccessoryServerBrowserIP _prePopulateBrowserFromCacheWithCompletion:]
- -[HAPAccessoryServerBrowserIP cache]
- -[HAPAccessoryServerBrowserIP initWithQueue:cache:]
- -[HAPAccessoryServerBrowserIP isInitialCacheRestored]
- -[HAPAccessoryServerBrowserIP setIsInitialCacheRestored:]
- -[HAPAccessoryServerBrowserIP updateCacheForDeviceID:ipData:]
- -[HAPAccessoryServerIP _updateCacheForDevice:socketInfo:bonjour:]
- -[HAPAccessoryServerIPCacheData .cxx_destruct]
- -[HAPAccessoryServerIPCacheData bonjourDeviceInfo]
- -[HAPAccessoryServerIPCacheData debugDescription]
- -[HAPAccessoryServerIPCacheData dictionaryRepresentation]
- -[HAPAccessoryServerIPCacheData initFromDictionary:]
- -[HAPAccessoryServerIPCacheData initWithCachedIp:bonjourRecord:]
- -[HAPAccessoryServerIPCacheData setBonjourDeviceInfo:]
- -[HAPAccessoryServerIPCacheData setSocketInfo:]
- -[HAPAccessoryServerIPCacheData socketInfo]
- GCC_except_table1083
- GCC_except_table1089
- GCC_except_table1102
- GCC_except_table1107
- GCC_except_table1118
- GCC_except_table1120
- GCC_except_table1122
- GCC_except_table1124
- GCC_except_table1250
- GCC_except_table1256
- GCC_except_table1258
- GCC_except_table1471
- GCC_except_table1677
- GCC_except_table1680
- GCC_except_table1688
- GCC_except_table1690
- GCC_except_table1696
- GCC_except_table1698
- GCC_except_table1702
- GCC_except_table1706
- GCC_except_table1708
- GCC_except_table1713
- GCC_except_table1717
- GCC_except_table1727
- GCC_except_table1735
- GCC_except_table1742
- GCC_except_table1746
- GCC_except_table1750
- GCC_except_table1906
- GCC_except_table1911
- GCC_except_table1912
- GCC_except_table1914
- GCC_except_table1916
- GCC_except_table1925
- GCC_except_table1927
- GCC_except_table1931
- GCC_except_table1934
- GCC_except_table1936
- GCC_except_table1941
- GCC_except_table1958
- GCC_except_table1961
- GCC_except_table1963
- GCC_except_table1969
- GCC_except_table1972
- GCC_except_table1976
- GCC_except_table1978
- GCC_except_table1981
- GCC_except_table1988
- GCC_except_table1990
- GCC_except_table1994
- GCC_except_table2000
- GCC_except_table2008
- GCC_except_table2021
- GCC_except_table205
- GCC_except_table216
- GCC_except_table220
- GCC_except_table223
- GCC_except_table2267
- GCC_except_table2275
- GCC_except_table2276
- GCC_except_table2277
- GCC_except_table2278
- GCC_except_table2279
- GCC_except_table2280
- GCC_except_table2296
- GCC_except_table230
- GCC_except_table2310
- GCC_except_table234
- GCC_except_table236
- GCC_except_table2390
- GCC_except_table240
- GCC_except_table2402
- GCC_except_table2427
- GCC_except_table2435
- GCC_except_table244
- GCC_except_table2446
- GCC_except_table2460
- GCC_except_table2463
- GCC_except_table2468
- GCC_except_table2476
- GCC_except_table2482
- GCC_except_table2484
- GCC_except_table253
- GCC_except_table259
- GCC_except_table2658
- GCC_except_table2709
- GCC_except_table2725
- GCC_except_table2728
- GCC_except_table2742
- GCC_except_table2743
- GCC_except_table2750
- GCC_except_table2765
- GCC_except_table2777
- GCC_except_table2778
- GCC_except_table2782
- GCC_except_table2793
- GCC_except_table2800
- GCC_except_table2803
- GCC_except_table2865
- GCC_except_table2868
- GCC_except_table2873
- GCC_except_table2875
- GCC_except_table2889
- GCC_except_table2905
- GCC_except_table2907
- GCC_except_table2911
- GCC_except_table2919
- GCC_except_table2927
- GCC_except_table2984
- GCC_except_table2986
- GCC_except_table2987
- GCC_except_table3010
- GCC_except_table3254
- GCC_except_table3318
- GCC_except_table3319
- GCC_except_table3323
- GCC_except_table3326
- GCC_except_table3328
- GCC_except_table3329
- GCC_except_table3333
- GCC_except_table3334
- GCC_except_table3336
- GCC_except_table3343
- GCC_except_table3353
- GCC_except_table3356
- GCC_except_table3367
- GCC_except_table3368
- GCC_except_table3370
- GCC_except_table3372
- GCC_except_table3375
- GCC_except_table3378
- GCC_except_table3380
- GCC_except_table3383
- GCC_except_table3386
- GCC_except_table3398
- GCC_except_table3400
- GCC_except_table3404
- GCC_except_table3408
- GCC_except_table3412
- GCC_except_table3438
- GCC_except_table3460
- GCC_except_table3463
- GCC_except_table3465
- GCC_except_table3467
- GCC_except_table3542
- GCC_except_table3543
- GCC_except_table3544
- GCC_except_table3545
- GCC_except_table3546
- GCC_except_table3550
- GCC_except_table3551
- GCC_except_table3552
- GCC_except_table3553
- GCC_except_table3554
- GCC_except_table3555
- GCC_except_table3608
- GCC_except_table3703
- GCC_except_table3710
- GCC_except_table3728
- GCC_except_table3732
- GCC_except_table3735
- GCC_except_table3738
- GCC_except_table3741
- GCC_except_table3744
- GCC_except_table3747
- GCC_except_table3750
- GCC_except_table3753
- GCC_except_table3756
- GCC_except_table3761
- GCC_except_table3771
- GCC_except_table3774
- GCC_except_table3785
- GCC_except_table3793
- GCC_except_table3800
- GCC_except_table3807
- GCC_except_table3808
- GCC_except_table3812
- GCC_except_table3813
- GCC_except_table3831
- GCC_except_table3833
- GCC_except_table3836
- GCC_except_table3839
- GCC_except_table3845
- GCC_except_table3848
- GCC_except_table3856
- GCC_except_table3858
- GCC_except_table3861
- GCC_except_table3873
- GCC_except_table3884
- GCC_except_table3895
- GCC_except_table4161
- GCC_except_table4167
- GCC_except_table4184
- GCC_except_table4188
- GCC_except_table4205
- GCC_except_table4213
- GCC_except_table4226
- GCC_except_table424
- GCC_except_table4240
- GCC_except_table4244
- GCC_except_table4357
- GCC_except_table4421
- GCC_except_table4429
- GCC_except_table4440
- GCC_except_table445
- GCC_except_table4482
- GCC_except_table4485
- GCC_except_table4486
- GCC_except_table4487
- GCC_except_table4488
- GCC_except_table4570
- GCC_except_table4571
- GCC_except_table4572
- GCC_except_table4573
- GCC_except_table4574
- GCC_except_table4575
- GCC_except_table458
- GCC_except_table4581
- GCC_except_table4582
- GCC_except_table4584
- GCC_except_table4591
- GCC_except_table4594
- GCC_except_table4596
- GCC_except_table4601
- GCC_except_table4604
- GCC_except_table4607
- GCC_except_table4611
- GCC_except_table4615
- GCC_except_table4644
- GCC_except_table4645
- GCC_except_table4664
- GCC_except_table4674
- GCC_except_table4677
- GCC_except_table4682
- GCC_except_table4685
- GCC_except_table4949
- GCC_except_table495
- GCC_except_table4953
- GCC_except_table4998
- GCC_except_table5002
- GCC_except_table5004
- GCC_except_table5006
- GCC_except_table509
- GCC_except_table510
- GCC_except_table512
- GCC_except_table515
- GCC_except_table5173
- GCC_except_table5179
- GCC_except_table518
- GCC_except_table5183
- GCC_except_table5184
- GCC_except_table5185
- GCC_except_table5186
- GCC_except_table5192
- GCC_except_table5226
- GCC_except_table5227
- GCC_except_table5228
- GCC_except_table5248
- GCC_except_table5260
- GCC_except_table5263
- GCC_except_table5268
- GCC_except_table5270
- GCC_except_table5284
- GCC_except_table534
- GCC_except_table539
- GCC_except_table542
- GCC_except_table549
- GCC_except_table5518
- GCC_except_table5531
- GCC_except_table5536
- GCC_except_table5539
- GCC_except_table5540
- GCC_except_table5542
- GCC_except_table5543
- GCC_except_table5545
- GCC_except_table5575
- GCC_except_table5597
- GCC_except_table5601
- GCC_except_table5605
- GCC_except_table5610
- GCC_except_table5614
- GCC_except_table5618
- GCC_except_table5622
- GCC_except_table5626
- GCC_except_table5634
- GCC_except_table5636
- GCC_except_table5640
- GCC_except_table5702
- GCC_except_table5703
- GCC_except_table5704
- GCC_except_table5705
- GCC_except_table5706
- GCC_except_table5764
- GCC_except_table5768
- GCC_except_table5769
- GCC_except_table5781
- GCC_except_table5787
- GCC_except_table5800
- GCC_except_table5803
- GCC_except_table5804
- GCC_except_table5809
- GCC_except_table5812
- GCC_except_table5819
- GCC_except_table5822
- GCC_except_table583
- GCC_except_table5836
- GCC_except_table5843
- GCC_except_table5849
- GCC_except_table5858
- GCC_except_table5860
- GCC_except_table5866
- GCC_except_table5867
- GCC_except_table5883
- GCC_except_table5885
- GCC_except_table5894
- GCC_except_table5909
- GCC_except_table5910
- GCC_except_table5915
- GCC_except_table5919
- GCC_except_table5920
- GCC_except_table5923
- GCC_except_table5929
- GCC_except_table593
- GCC_except_table5933
- GCC_except_table5937
- GCC_except_table5945
- GCC_except_table600
- GCC_except_table6097
- GCC_except_table6153
- GCC_except_table6156
- GCC_except_table6160
- GCC_except_table6166
- GCC_except_table6173
- GCC_except_table6174
- GCC_except_table6190
- GCC_except_table6194
- GCC_except_table6195
- GCC_except_table6196
- GCC_except_table6245
- GCC_except_table6246
- GCC_except_table6248
- GCC_except_table6251
- GCC_except_table6278
- GCC_except_table6279
- GCC_except_table6284
- GCC_except_table6304
- GCC_except_table6321
- GCC_except_table6322
- GCC_except_table6323
- GCC_except_table633
- GCC_except_table6331
- GCC_except_table6336
- GCC_except_table6337
- GCC_except_table6338
- GCC_except_table6352
- GCC_except_table6355
- GCC_except_table636
- GCC_except_table6361
- GCC_except_table6379
- GCC_except_table638
- GCC_except_table6385
- GCC_except_table6394
- GCC_except_table6402
- GCC_except_table6403
- GCC_except_table6407
- GCC_except_table6415
- GCC_except_table6419
- GCC_except_table6421
- GCC_except_table6425
- GCC_except_table6446
- GCC_except_table6448
- GCC_except_table6449
- GCC_except_table650
- GCC_except_table652
- GCC_except_table6639
- GCC_except_table6702
- GCC_except_table671
- GCC_except_table6734
- GCC_except_table6737
- GCC_except_table677
- GCC_except_table681
- GCC_except_table6903
- GCC_except_table691
- GCC_except_table692
- GCC_except_table6966
- GCC_except_table697
- GCC_except_table700
- GCC_except_table703
- GCC_except_table7030
- GCC_except_table7036
- GCC_except_table708
- GCC_except_table7082
- GCC_except_table7084
- GCC_except_table7086
- GCC_except_table7088
- GCC_except_table7090
- GCC_except_table7092
- GCC_except_table7094
- GCC_except_table7100
- GCC_except_table7102
- GCC_except_table7105
- GCC_except_table7109
- GCC_except_table712
- GCC_except_table7138
- GCC_except_table7141
- GCC_except_table7142
- GCC_except_table7161
- GCC_except_table7162
- GCC_except_table7163
- GCC_except_table7165
- GCC_except_table7166
- GCC_except_table7168
- GCC_except_table7172
- GCC_except_table7173
- GCC_except_table7179
- GCC_except_table718
- GCC_except_table7180
- GCC_except_table722
- GCC_except_table7232
- GCC_except_table7239
- GCC_except_table7333
- GCC_except_table7349
- GCC_except_table7351
- GCC_except_table7353
- GCC_except_table7356
- GCC_except_table7358
- GCC_except_table7360
- GCC_except_table7362
- GCC_except_table7363
- GCC_except_table7365
- GCC_except_table7369
- GCC_except_table7374
- GCC_except_table757
- GCC_except_table765
- GCC_except_table784
- GCC_except_table806
- GCC_except_table825
- GCC_except_table847
- GCC_except_table851
- GCC_except_table865
- GCC_except_table870
- GCC_except_table974
- GCC_except_table976
- OBJC_IVAR_$_HAPAccessoryServerBrowserIP._cache
- OBJC_IVAR_$_HAPAccessoryServerBrowserIP._isInitialCacheRestored
- OBJC_IVAR_$_HAPAccessoryServerIPCacheData._bonjourDeviceInfo
- OBJC_IVAR_$_HAPAccessoryServerIPCacheData._socketInfo
- _CopyPairingIdentityDelegateCallback_f.14822
- _CopyPairingIdentityDelegateCallback_f.21767
- _CopyPairingIdentityDelegateCallback_f.2784
- _FindPairedPeerDelegateCallback_f.2783
- _HAPErrorCodeFromHAPBLEStatusErrorCode
- _OBJC_$_PROP_LIST_HAP2Accessory.292
- _OBJC_$_PROP_LIST_HAP2AccessoryServerBrowser.413
- _OBJC_$_PROP_LIST_HAP2AccessoryServerCoordinator.183
- _OBJC_$_PROP_LIST_HAP2AccessoryServerPairingDriver.269
- _OBJC_CLASS_$_HAPAccessoryServerIPCacheData
- _OBJC_METACLASS_$_HAPAccessoryServerIPCacheData
- _PairSetupPromptForSetupCodeDelegateCallback_f.21769
- _SavePairedPeerDelegateCallback_f.14814
- _SavePairedPeerDelegateCallback_f.21764
- __102-[HAPAccessoryServerHAP2Adapter _writeCharacteristicValues:timeout:completionQueue:completionHandler:]_block_invoke.237
- __103-[_HAPAccessoryServerBTLE100 _handlePairingsReadForCharacteristic:readError:removing:queue:completion:]_block_invoke.369
- __106-[_HAPAccessoryServerBTLE200 removePairingForCurrentControllerOnQueue:completion:serverPairingCompletion:]_block_invoke.796
- __106-[_HAPAccessoryServerBTLE200 removePairingForCurrentControllerOnQueue:completion:serverPairingCompletion:]_block_invoke.797
- __108-[HAP2AccessoryServerController _removePairingCompletionWithIdentity:cleanupLocalData:operation:completion:]_block_invoke.295
- __108-[HAPAccessoryServerIP _performExecuteWriteValues:prepareIdentifier:timeout:expiry:queue:completionHandler:]_block_invoke.300
- __108-[HAPAccessoryServerIP _performExecuteWriteValues:prepareIdentifier:timeout:expiry:queue:completionHandler:]_block_invoke.301
- __115-[HAPAccessoryServerIP _handleWriteECONNResetError:writeRequests:responses:timeout:expiry:queue:completionHandler:]_block_invoke.281
- __120-[HAPAccessoryServerIP _handleReadECONNRESETError:readCharacteristics:responses:timeout:expiry:queue:completionHandler:]_block_invoke.213
- __41-[HAPAccessoryServerIP getAccessoryInfo:]_block_invoke.562
- __45-[HAP2AccessoryServerController closeSession]_block_invoke.315
- __45-[HAP2AccessoryServerController closeSession]_block_invoke.321
- __45-[HAPAccessoryServerIP _pairSetupContinueWAC]_block_invoke.119
- __45-[HAPAccessoryServerIP stopPairingWithError:]_block_invoke.163
- __45-[_HAPAccessoryServerBTLE100 _pairSetupStart]_block_invoke.342
- __46-[HAP2AccessoryServer _delegateCancelableFor:]_block_invoke.165
- __46-[HAP2AccessoryServerBrowser _stopDiscovering]_block_invoke.181
- __47-[HAPAccessoryServerIP identifyWithCompletion:]_block_invoke.697
- __48-[HAPAccessoryServerIP startPairingWithRequest:]_block_invoke.159
- __49-[HAPAccessoryServerIP _continuePairingAfterWAC:]_block_invoke.121
- __49-[HAPAccessoryServerIP _continuePairingAfterWAC:]_block_invoke.126
- __49-[HAPAccessoryServerIP authSession:authComplete:]_block_invoke.605
- __50-[HAPAccessoryServerIP networkMonitorIsReachable:]_block_invoke.557
- __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.682
- __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.689
- __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.695
- __50-[_HAPAccessoryServerBTLE200 isReadyForOperation:]_block_invoke.916
- __52-[HAP2AccessoryServer(Paired) unpairWithCompletion:]_block_invoke.64
- __52-[HAP2AccessoryServer(Paired) unpairWithCompletion:]_block_invoke.65
- __53-[HAPAccessoryServerHAP2Adapter _printMissingValues:]_block_invoke.246
- __53-[HAPAccessoryServerHAP2Adapter _printMissingValues:]_block_invoke.256
- __53-[HAPAccessoryServerIP setPairVerifyCompletionBlock:]_block_invoke.446
- __53-[_HAPAccessoryServerBTLE200 identifyWithCompletion:]_block_invoke.826
- __53-[_HAPAccessoryServerBTLE200 identifyWithCompletion:]_block_invoke.833
- __54-[HAP2AccessoryServer(Paired) _getSleepIntervalValue:]_block_invoke.304
- __54-[_HAPAccessoryServerBTLE200 startPairingWithRequest:]_block_invoke.671
- __55-[HAP2AccessoryServerController addPairing:completion:]_block_invoke.300
- __55-[_HAPAccessoryServerBTLE200 authSession:authComplete:]_block_invoke.1092
- __56-[HAP2AccessoryServer(Paired) removePairing:completion:]_block_invoke.71
- __56-[HAP2AccessoryServer(Paired) removePairing:completion:]_block_invoke.72
- __56-[HAP2AccessoryServerController _scheduleRestartSession]_block_invoke.420
- __57-[HAPAccessoryServerIP authSession:sendAuthExchangeData:]_block_invoke.594
- __57-[HAPAccessoryServerIP authSession:sendAuthExchangeData:]_block_invoke_2.598
- __59-[HAP2AccessoryServer(Paired) updateAccessoriesWithReason:]_block_invoke.84
- __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke.510
- __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke.516
- __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke_2.517
- __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.485
- __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.490
- __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.493
- __59-[_HAPAccessoryServerBTLE200 peripheral:didModifyServices:]_block_invoke.1053
- __60-[HAPAccessoryServerIP _validatePairingAuthMethod:activity:]_block_invoke.576
- __60-[_HAPAccessoryServerBTLE200 continuePairingAfterAuthPrompt]_block_invoke.720
- __63-[_HAPAccessoryServerBTLE100 _handlePairSetupExchangeWithData:]_block_invoke.345
- __63-[_HAPAccessoryServerBTLE200 authSession:sendAuthExchangeData:]_block_invoke.1083
- __63-[_HAPAccessoryServerBTLE200 authSession:sendAuthExchangeData:]_block_invoke_2.1086
- __64-[HAP2AccessoryServer(Paired) _pollAccessoryOnQueueWithOptions:]_block_invoke.319
- __64-[HAP2AccessoryServer(Paired) _pollAccessoryOnQueueWithOptions:]_block_invoke.326
- __64-[HAP2AccessoryServer(Paired) _pollAccessoryOnQueueWithOptions:]_block_invoke.327
- __64-[HAP2AccessoryServerController unpairedIdentifyWithCompletion:]_block_invoke.310
- __64-[_HAPAccessoryServerBTLE200 securitySession:didCloseWithError:]_block_invoke.1110
- __65-[HAPAccessoryServerIP _continuePairingAfterAuthPromptWithRetry:]_block_invoke.501
- __65-[HAPAccessoryServerIP _httpClientDidCloseConnectionDueToServer:]_block_invoke.451
- __66-[HAPSystemKeychainStore _allAccessoryPairingKeysIncludingHH2Key:]_block_invoke.372
- __66-[_HAPAccessoryServerBTLE200 _handlePairSetupSessionExchangeData:]_block_invoke.737
- __67-[HAP2AccessoryServerCoordinator _didDiscoverAccessory:completion:]_block_invoke.13
- __67-[_HAPAccessoryServerBTLE200 _reallySendRequest:completionHandler:]_block_invoke.853
- __69-[HAPAccessoryServerBrowserIP discoverAccessoryServerWithIdentifier:]_block_invoke.61
- __71-[_HAPAccessoryServerBTLE200 _getPairingFeaturesWithCompletionHandler:]_block_invoke.710
- __72-[HAP2AccessoryServerController _disableAllCharacteristicsNotification:]_block_invoke.376
- __72-[HAP2AccessoryServerController _disableAllCharacteristicsNotification:]_block_invoke_2.377
- __75-[HAP2AccessoryServerController _getPairingsCharacteristicForServer:error:]_block_invoke.285
- __75-[HAP2AccessoryServerController removePairing:cleanupLocalData:completion:]_block_invoke.294
- __75-[_HAPAccessoryServerBTLE100 peripheral:didUpdateValueForDescriptor:error:]_block_invoke.338
- __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.759
- __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.766
- __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.770
- __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke_2.774
- __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke.651
- __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke.653
- __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke_2.652
- __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke_2.654
- __76-[HAPSystemKeychainStore allKeychainItemsForType:identifier:syncable:error:]_block_invoke.322
- __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke.841
- __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke.843
- __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke_2.842
- __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke.203
- __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke_2.207
- __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke_3.208
- __77-[HAP2AccessoryServerController _handleAttributeDatabaseResponse:completion:]_block_invoke.205
- __77-[_HAPAccessoryServerBTLE200 handleDisconnectionWithError:completionHandler:]_block_invoke.925
- __77-[_HAPAccessoryServerBTLE200 handleDisconnectionWithError:completionHandler:]_block_invoke.930
- __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.780
- __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.787
- __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.791
- __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke_2.795
- __79-[HAPAccessoryServerIP _queueListPairingWithCompletionQueue:completionHandler:]_block_invoke.187
- __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1321
- __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1322
- __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1324
- __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1327
- __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke_2.1323
- __79-[_HAPAccessoryServerBTLE200 generateBroadcastKey:queue:withCompletionHandler:]_block_invoke.941
- __80-[HAP2AccessoryServer(Paired) enableNotificationsForCharacteristics:completion:]_block_invoke.128
- __80-[HAP2AccessoryServer(Paired) enableNotificationsForCharacteristics:completion:]_block_invoke_2.129
- __80-[HAP2AccessoryServer(Paired) writeValuesForCharacteristics:timeout:completion:]_block_invoke.110
- __80-[HAP2AccessoryServer(Paired) writeValuesForCharacteristics:timeout:completion:]_block_invoke_2.111
- __80-[HAP2AccessoryServerController _callCharacteristicCompletion:operations:error:]_block_invoke.410
- __80-[HAP2AccessoryServerController _callCharacteristicCompletion:operations:error:]_block_invoke.414
- __80-[HAP2AccessoryServerController _callCharacteristicCompletion:operations:error:]_block_invoke.417
- __80-[_HAPAccessoryServerBTLE200 _generateBroadcastKey:queue:withCompletionHandler:]_block_invoke.953
- __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.801
- __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.802
- __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.809
- __81-[HAPAccessoryServerIP _establishSecureSessionAndRemovePairing:queue:completion:]_block_invoke.635
- __82-[HAP2AccessoryServer(Paired) _handleDiscoveredAccessories:withCompletionHandler:]_block_invoke.252
- __82-[HAP2AccessoryServer(Paired) _handleDiscoveredAccessories:withCompletionHandler:]_block_invoke.254
- __82-[HAPAccessoryServerHAP2Adapter accessoryServer:doesRequirePermission:completion:]_block_invoke.293
- __82-[_HAPAccessoryServerBTLE100 removePairingForCurrentControllerOnQueue:completion:]_block_invoke.378
- __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.282
- __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.290
- __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.291
- __84-[_HAPAccessoryServerBTLE200 _configureCharacteristics:queue:withCompletionHandler:]_block_invoke.650
- __84-[_HAPAccessoryServerBTLE200 _configureCharacteristics:queue:withCompletionHandler:]_block_invoke.651
- __85-[HAPAccessoryServerIP _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.357
- __85-[HAPAccessoryServerIP _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.361
- __86-[HAP2AccessoryServerController _maybeBeginCharacteristicOperations:error:completion:]_block_invoke.326
- __86-[HAP2AccessoryServerController _maybeBeginCharacteristicOperations:error:completion:]_block_invoke.331
- __86-[HAP2AccessoryServerController _maybeBeginCharacteristicOperations:error:completion:]_block_invoke_2.327
- __86-[HAP2AccessoryServerController _maybeBeginCharacteristicOperations:error:completion:]_block_invoke_2.332
- __86-[HAPAccessoryServerIP _establishSecureConnectionAndFetchAttributeDatabaseWithReason:]_block_invoke.157
- __86-[_HAPAccessoryServerBTLE100 _removePairingWithIdentifier:publicKey:queue:completion:]_block_invoke.376
- __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.292
- __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.293
- __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.294
- __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.295
- __88-[HAPAccessoryServerIP _queueAddPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.184
- __88-[HAPAccessoryServerIP _startAddPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.621
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.216
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.222
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.228
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.236
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.246
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.247
- __89-[_HAPAccessoryServerBTLE100 _addPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.360
- __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.239
- __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.243
- __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.261
- __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.268
- __90-[HAP2AccessoryServerController enableNotificationsForCharacteristics:options:completion:]_block_invoke.270
- __90-[HAP2AccessoryServerController writeValuesForCharacteristics:timeout:options:completion:]_block_invoke.235
- __90-[HAPAccessoryServerIP _queueEnableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.189
- __90-[HAPAccessoryServerIP _writeCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.270
- __91-[HAP2AccessoryServerController disableNotificationsForCharacteristics:options:completion:]_block_invoke.273
- __91-[HAP2AccessoryServerController disableNotificationsForCharacteristics:options:completion:]_block_invoke.278
- __93-[HAPAccessoryServerHAP2Adapter _hap2CharacteristicTuplesForHAPCharacteristics:tuples:error:]_block_invoke.268
- __93-[HAPAccessoryServerHAP2Adapter enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.191
- __94-[HAP2AccessoryServerController _createOperationsToReadCharacteristics:timeout:options:error:]_block_invoke.226
- __94-[HAPAccessoryServerHAP2Adapter _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.199
- __94-[HAPAccessoryServerHAP2Adapter _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke_2.200
- __97-[HAP2AccessoryServer(Paired) _readValuesForCharacteristics:timeout:options:activity:completion:]_block_invoke.275
- __97-[HAP2AccessoryServer(Paired) _readValuesForCharacteristics:timeout:options:activity:completion:]_block_invoke_2.276
- __97-[HAP2AccessoryServer(Paired) _readValuesForCharacteristics:timeout:options:activity:completion:]_block_invoke_3.277
- __99-[HAPAccessoryServerIP writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.267
- __Block_byref_object_copy_.10245
- __Block_byref_object_copy_.10531
- __Block_byref_object_copy_.11387
- __Block_byref_object_copy_.11586
- __Block_byref_object_copy_.12597
- __Block_byref_object_copy_.13354
- __Block_byref_object_copy_.13584
- __Block_byref_object_copy_.14723
- __Block_byref_object_copy_.17091
- __Block_byref_object_copy_.17318
- __Block_byref_object_copy_.18294
- __Block_byref_object_copy_.18912
- __Block_byref_object_copy_.19992
- __Block_byref_object_copy_.2060
- __Block_byref_object_copy_.20800
- __Block_byref_object_copy_.24691
- __Block_byref_object_copy_.24861
- __Block_byref_object_copy_.2731
- __Block_byref_object_copy_.382
- __Block_byref_object_copy_.4301
- __Block_byref_object_copy_.5176
- __Block_byref_object_copy_.5444
- __Block_byref_object_copy_.6218
- __Block_byref_object_copy_.6397
- __Block_byref_object_copy_.7171
- __Block_byref_object_copy_.757
- __Block_byref_object_copy_.8690
- __Block_byref_object_copy_.9011
- __Block_byref_object_copy_.9216
- __Block_byref_object_dispose_.10246
- __Block_byref_object_dispose_.10532
- __Block_byref_object_dispose_.11388
- __Block_byref_object_dispose_.11587
- __Block_byref_object_dispose_.12598
- __Block_byref_object_dispose_.13355
- __Block_byref_object_dispose_.13585
- __Block_byref_object_dispose_.14724
- __Block_byref_object_dispose_.17092
- __Block_byref_object_dispose_.17319
- __Block_byref_object_dispose_.18295
- __Block_byref_object_dispose_.18913
- __Block_byref_object_dispose_.19993
- __Block_byref_object_dispose_.2061
- __Block_byref_object_dispose_.20801
- __Block_byref_object_dispose_.24692
- __Block_byref_object_dispose_.24862
- __Block_byref_object_dispose_.2732
- __Block_byref_object_dispose_.383
- __Block_byref_object_dispose_.4302
- __Block_byref_object_dispose_.5177
- __Block_byref_object_dispose_.5445
- __Block_byref_object_dispose_.6219
- __Block_byref_object_dispose_.6398
- __Block_byref_object_dispose_.7172
- __Block_byref_object_dispose_.758
- __Block_byref_object_dispose_.8691
- __Block_byref_object_dispose_.9012
- __Block_byref_object_dispose_.9217
- __OBJC_$_CLASS_METHODS_HAPAccessoryServerIPCacheData
- __OBJC_$_INSTANCE_METHODS_HAPAccessoryServerIPCacheData
- __OBJC_$_INSTANCE_VARIABLES_HAPAccessoryServerIPCacheData
- __OBJC_$_PROP_LIST_HAPAccessoryServerIPCacheData
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_HAP2AccessoryServerDelegate
- __OBJC_CLASS_RO_$_HAPAccessoryServerIPCacheData
- __OBJC_METACLASS_RO_$_HAPAccessoryServerIPCacheData
- ___37+[HAPSystemKeychainStore systemStore]_block_invoke
- ___44+[HAPAccessoryServerIPCacheData logCategory]_block_invoke
- ___56-[HAP2AccessoryServer _updateConnectionState:withError:]_block_invoke
- ___63-[HAPAccessoryServerBrowserIP startDiscoveringAccessoryServers]_block_invoke_2
- ___63-[HAPAccessoryServerBrowserIP startDiscoveringAccessoryServers]_block_invoke_3
- ___66-[HAPAccessoryServerBrowserIP _doStartDiscoveringAccessoryServers]_block_invoke
- ___69-[HAP2AccessoryServer(Paired) _updateAccessoriesWithActivity:reason:]_block_invoke
- ___69-[HAP2AccessoryServer(Paired) _updateAccessoriesWithActivity:reason:]_block_invoke_2
- ___74-[HAPAccessoryServerBrowserIP _prePopulateBrowserFromCacheWithCompletion:]_block_invoke
- ___74-[HAPAccessoryServerBrowserIP _prePopulateBrowserFromCacheWithCompletion:]_block_invoke_2
- ___74-[HAPAccessoryServerBrowserIP _prePopulateBrowserFromCacheWithCompletion:]_block_invoke_3
- ___75-[HAP2AccessoryServerController _getPairingsCharacteristicForServer:error:]_block_invoke
- ___block_descriptor_40_e8_32s_e56_v32?0"NSString"8"HAPAccessoryServerIPCacheData"16^B24l
- ___block_descriptor_64_e8_32s40s48s56s_e29_v24?0"NSArray"8"NSError"16l
- __block_literal_global.10612
- __block_literal_global.1119
- __block_literal_global.11383
- __block_literal_global.11766
- __block_literal_global.12895
- __block_literal_global.1345
- __block_literal_global.1382
- __block_literal_global.14544
- __block_literal_global.14846
- __block_literal_global.15279
- __block_literal_global.1611
- __block_literal_global.16614
- __block_literal_global.17107
- __block_literal_global.18484
- __block_literal_global.196
- __block_literal_global.19736
- __block_literal_global.1977
- __block_literal_global.20014
- __block_literal_global.20488
- __block_literal_global.208
- __block_literal_global.21422
- __block_literal_global.22774
- __block_literal_global.231
- __block_literal_global.23110
- __block_literal_global.233
- __block_literal_global.239
- __block_literal_global.242
- __block_literal_global.24465
- __block_literal_global.25081
- __block_literal_global.257
- __block_literal_global.259
- __block_literal_global.2802
- __block_literal_global.283
- __block_literal_global.318
- __block_literal_global.3757
- __block_literal_global.406
- __block_literal_global.437
- __block_literal_global.439
- __block_literal_global.443
- __block_literal_global.445
- __block_literal_global.447
- __block_literal_global.5254
- __block_literal_global.5438
- __block_literal_global.6232
- __block_literal_global.6374
- __block_literal_global.7486
- __block_literal_global.828
- __block_literal_global.8386
- __block_literal_global.8772
- __block_literal_global.918
- __block_literal_global.9330
- __block_literal_global.9924
- _objc_msgSend$_doStartDiscoveringAccessoryServers
- _objc_msgSend$_prePopulateBrowserFromCacheWithCompletion:
- _objc_msgSend$_updateCacheForDevice:socketInfo:bonjour:
- _objc_msgSend$cache
- _objc_msgSend$deleteDataForDevice:
- _objc_msgSend$dictionaryRepresentation
- _objc_msgSend$initWithCachedIp:bonjourRecord:
- _objc_msgSend$initWithDictionary:
- _objc_msgSend$isInitialCacheRestored
- _objc_msgSend$pairSetupSession:pairSetupType:features:
- _objc_msgSend$retrieveCachedData:
- _objc_msgSend$saveData:forDevice:
- _objc_msgSend$setIsInitialCacheRestored:
- _objc_msgSend$socketInfo
- _objc_msgSend$systemStore
- _objc_msgSend$updateCacheForDeviceID:ipData:
- _objc_retainAutoreleaseReturnValue
- hkConfig.21406
- logCategory._hmf_once_t141
- logCategory._hmf_once_t2
- logCategory._hmf_once_t333
- logCategory._hmf_once_t37
- logCategory._hmf_once_t38
- logCategory._hmf_once_t411
- logCategory._hmf_once_t46
- logCategory._hmf_once_t56
- logCategory._hmf_once_t93
- logCategory._hmf_once_v142
- logCategory._hmf_once_v3
- logCategory._hmf_once_v334
- logCategory._hmf_once_v38
- logCategory._hmf_once_v39
- logCategory._hmf_once_v412
- logCategory._hmf_once_v47
- logCategory._hmf_once_v57
- logCategory._hmf_once_v94
- sharedInstance.onceToken.15278
- systemStore.systemStore
- systemStore.systemStoreAllocated

```
