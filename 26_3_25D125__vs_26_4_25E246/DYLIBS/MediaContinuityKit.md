## MediaContinuityKit

> `/System/Library/PrivateFrameworks/MediaContinuityKit.framework/Versions/A/MediaContinuityKit`

```diff

-40.3.0.0.0
-  __TEXT.__text: 0xd3bd8
-  __TEXT.__auth_stubs: 0x20b0
+60.1.0.0.0
+  __TEXT.__text: 0xdcbdc
+  __TEXT.__auth_stubs: 0x20c0
   __TEXT.__objc_methlist: 0x6e0
-  __TEXT.__const: 0xa894
-  __TEXT.__cstring: 0x3141
+  __TEXT.__const: 0xa774
   __TEXT.__constg_swiftt: 0x408c
-  __TEXT.__swift5_typeref: 0x2fb3
+  __TEXT.__swift5_typeref: 0x2fbd
   __TEXT.__swift5_reflstr: 0x3fe2
   __TEXT.__swift5_fieldmd: 0x3304
   __TEXT.__swift5_builtin: 0x140
   __TEXT.__swift5_assocty: 0x3a0
+  __TEXT.__cstring: 0x120e
   __TEXT.__oslogstring: 0x261d
   __TEXT.__swift5_capture: 0x7c8
   __TEXT.__swift5_proto: 0x660

   __TEXT.__swift_as_ret: 0x580
   __TEXT.__swift5_protos: 0xd4
   __TEXT.__swift5_mpenum: 0x90
-  __TEXT.__unwind_info: 0x3958
-  __TEXT.__eh_frame: 0xabec
-  __TEXT.__objc_classname: 0xe8
-  __TEXT.__objc_methname: 0x1076
-  __TEXT.__objc_methtype: 0x3ce
-  __DATA_CONST.__got: 0x630
+  __TEXT.__unwind_info: 0x3a68
+  __TEXT.__eh_frame: 0xb324
+  __TEXT.__objc_classname: 0xd82
+  __TEXT.__objc_methname: 0x23e5
+  __TEXT.__objc_methtype: 0x62b
+  __TEXT.__objc_stubs: 0xd40
+  __DATA_CONST.__got: 0x658
   __DATA_CONST.__const: 0xa0
   __DATA_CONST.__objc_classlist: 0x170
   __DATA_CONST.__objc_protolist: 0xe0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x540
   __DATA_CONST.__objc_protorefs: 0x78
-  __AUTH_CONST.__auth_got: 0x1058
-  __AUTH_CONST.__auth_ptr: 0x8a8
-  __AUTH_CONST.__const: 0x69a0
+  __AUTH_CONST.__auth_got: 0x1068
+  __AUTH_CONST.__auth_ptr: 0x8e0
+  __AUTH_CONST.__const: 0x67f0
   __AUTH_CONST.__objc_const: 0x4008
   __AUTH.__objc_data: 0xd70
-  __AUTH.__data: 0x3338
-  __DATA.__data: 0x21d0
+  __AUTH.__data: 0x3348
+  __DATA.__data: 0x2208
   __DATA.__bss: 0xb500
   __DATA.__common: 0x3a0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftRegexBuilder.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
+  - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: E9C6F194-6858-3C61-83F0-00DB7C7653E9
-  Functions: 3380
-  Symbols:   1504
+  UUID: 55F54FA2-F157-338C-919F-BFEB508465A0
+  Functions: 3368
+  Symbols:   1615
   CStrings:  0
 
Symbols:
+ _objc_msgSend$UTF8String
+ _objc_msgSend$activate
+ _objc_msgSend$addPTPInstance:error:
+ _objc_msgSend$addUnicastUDPv4EtEPortOnInterfaceNamed:withDestinationAddress:allocatedPortNumber:error:
+ _objc_msgSend$addUnicastUDPv6EtEPortOnInterfaceNamed:withDestinationAddress:allocatedPortNumber:error:
+ _objc_msgSend$addgPTPServicesWithError:
+ _objc_msgSend$answer
+ _objc_msgSend$audio
+ _objc_msgSend$bundleID
+ _objc_msgSend$bundleIdentifier
+ _objc_msgSend$captureSource
+ _objc_msgSend$clearTrafficRegistration:error:
+ _objc_msgSend$clockIdentifier
+ _objc_msgSend$clockIdentity
+ _objc_msgSend$clockWithClockIdentifier:
+ _objc_msgSend$code
+ _objc_msgSend$configuration
+ _objc_msgSend$configure:error:
+ _objc_msgSend$convertFromMachAbsoluteToDomainTime:
+ _objc_msgSend$customHeight
+ _objc_msgSend$customWidth
+ _objc_msgSend$decodeIntegerForKey:
+ _objc_msgSend$decodeObjectForKey:
+ _objc_msgSend$direction
+ _objc_msgSend$domain
+ _objc_msgSend$encodeInteger:forKey:
+ _objc_msgSend$encodeObject:forKey:
+ _objc_msgSend$exportedObject
+ _objc_msgSend$failWithError:
+ _objc_msgSend$generateMediaStreamConfigurationWithError:
+ _objc_msgSend$generateMediaStreamInitOptionsWithError:
+ _objc_msgSend$getDaemonProcessInfo
+ _objc_msgSend$grandmasterIdentity
+ _objc_msgSend$init
+ _objc_msgSend$initWithAddress:
+ _objc_msgSend$initWithAuditToken:
+ _objc_msgSend$initWithBool:
+ _objc_msgSend$initWithDelegate:delegateQueue:format:options:error:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$initWithMachServiceName:
+ _objc_msgSend$initWithMachServiceName:options:
+ _objc_msgSend$initWithMode:options:error:
+ _objc_msgSend$initWithNWConnectionClientID:options:error:
+ _objc_msgSend$initWithOffer:options:error:
+ _objc_msgSend$initWithRTPNWConnectionClientID:rtcpNWConnectionClientID:options:error:
+ _objc_msgSend$initWithSessionInfo:userInfo:frameworksToCheck:
+ _objc_msgSend$initWithStreamToken:delegate:
+ _objc_msgSend$initWithStreamToken:endpointID:delegate:
+ _objc_msgSend$initWithString:
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$initWithUniqueIdentifier:peerAddress:
+ _objc_msgSend$interfaceWithProtocol:
+ _objc_msgSend$invalidate
+ _objc_msgSend$lockState
+ _objc_msgSend$mainBundle
+ _objc_msgSend$notifyWhenClockManagerIsAvailable:
+ _objc_msgSend$notifyWhengPTPManagerIsAvailable:
+ _objc_msgSend$objectForKey:
+ _objc_msgSend$offer
+ _objc_msgSend$pause
+ _objc_msgSend$pixelFormat
+ _objc_msgSend$processIdentifier
+ _objc_msgSend$pushSampleBuffer:error:
+ _objc_msgSend$remoteObjectProxy
+ _objc_msgSend$remoteObjectProxyWithErrorHandler:
+ _objc_msgSend$removePTPInstanceWithIdentifier:error:
+ _objc_msgSend$removeUnicastUDPv4EtEPortFromInterfaceNamed:withDestinationAddress:error:
+ _objc_msgSend$removeUnicastUDPv6EtEPortFromInterfaceNamed:withDestinationAddress:error:
+ _objc_msgSend$removegPTPServicesWithError:
+ _objc_msgSend$resume
+ _objc_msgSend$resumeSessionWithCompletionHandler:
+ _objc_msgSend$sendMessageWithCategory:type:payload:error:
+ _objc_msgSend$setAnswer:withError:
+ _objc_msgSend$setByAddingObjectsFromArray:
+ _objc_msgSend$setClasses:forSelector:argumentIndex:ofReply:
+ _objc_msgSend$setCustomHeight:
+ _objc_msgSend$setCustomWidth:
+ _objc_msgSend$setDelegate:
+ _objc_msgSend$setDirection:
+ _objc_msgSend$setExportedInterface:
+ _objc_msgSend$setExportedObject:
+ _objc_msgSend$setInterruptionHandler:
+ _objc_msgSend$setInvalidationHandler:
+ _objc_msgSend$setRemoteObjectInterface:
+ _objc_msgSend$setRtpNWConnectionClientID:
+ _objc_msgSend$setStreamInputID:
+ _objc_msgSend$setSystemAudioCaptureIncludedAuditTokens:
+ _objc_msgSend$setTrafficRegistration:onInvalidationHandler:error:
+ _objc_msgSend$setVideoLayer:forMode:
+ _objc_msgSend$setVideoResolution:
+ _objc_msgSend$sharedClockManager
+ _objc_msgSend$sharedgPTPManager
+ _objc_msgSend$start
+ _objc_msgSend$startConfigurationWithCompletionHandler:
+ _objc_msgSend$startSuspendedWithUuid:config:completionHandler:
+ _objc_msgSend$startWithUuid:config:completionHandler:
+ _objc_msgSend$stop
+ _objc_msgSend$stopWithCompletionHandler:
+ _objc_msgSend$streamInputID
+ _objc_msgSend$streamToken
+ _objc_msgSend$suspend
+ _objc_msgSend$suspendSessionWithCompletionHandler:
+ _objc_msgSend$terminateSessionWithCompletion:
+ _objc_msgSend$valueForEntitlement:
+ _objc_msgSend$video
+ _objc_msgSend$videoResolution
+ _swift_bridgeObjectRelease_n
+ _swift_willThrowTypedImpl
+ _symbolic _____Sg_ABt 10Foundation4UUIDV
+ _symbolic _____Sg_ABt 18MediaContinuityKit9HistogramV
+ _symbolic _____Sg_ABt 7Network10NWEndpointO
+ _symbolic _____Sg_ABt 7Network11NWInterfaceV
+ block_copy_helper.32
+ block_copy_helper.6
+ block_copy_helper.69
+ block_copy_helper.72
+ block_copy_helper.78
+ block_copy_helper.82
+ block_copy_helper.88
+ block_descriptor.34
+ block_descriptor.71
+ block_descriptor.74
+ block_descriptor.8
+ block_descriptor.80
+ block_descriptor.84
+ block_descriptor.90
+ block_destroy_helper.33
+ block_destroy_helper.7
+ block_destroy_helper.70
+ block_destroy_helper.73
+ block_destroy_helper.79
+ block_destroy_helper.83
+ block_destroy_helper.89
+ objectdestroy.145Tm
+ objectdestroy.155Tm
+ objectdestroy.162Tm
+ objectdestroy.166Tm
+ objectdestroy.228Tm
+ objectdestroy.8Tm
- _symbolic Sb8inserted______17memberAfterInsertt 7Network9NWBrowserC10DescriptorO7OptionsV10DeviceTypeV
- block_copy_helper.31
- block_copy_helper.5
- block_copy_helper.68
- block_copy_helper.71
- block_copy_helper.77
- block_copy_helper.81
- block_copy_helper.87
- block_descriptor.33
- block_descriptor.7
- block_descriptor.70
- block_descriptor.73
- block_descriptor.79
- block_descriptor.83
- block_descriptor.89
- block_destroy_helper.32
- block_destroy_helper.6
- block_destroy_helper.69
- block_destroy_helper.72
- block_destroy_helper.78
- block_destroy_helper.82
- block_destroy_helper.88
- objectdestroy.146Tm
- objectdestroy.156Tm
- objectdestroy.163Tm
- objectdestroy.167Tm
- objectdestroy.229Tm
- objectdestroy.7Tm

```
