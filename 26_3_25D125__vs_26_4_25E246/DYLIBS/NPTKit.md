## NPTKit

> `/System/Library/PrivateFrameworks/NPTKit.framework/Versions/A/NPTKit`

```diff

-192.0.1.0.0
-  __TEXT.__text: 0x3467c
+203.1.0.0.0
+  __TEXT.__text: 0x35ed8
   __TEXT.__auth_stubs: 0xe80
-  __TEXT.__objc_methlist: 0x252c
+  __TEXT.__objc_methlist: 0x237c
   __TEXT.__const: 0x624
-  __TEXT.__cstring: 0x2cb0
-  __TEXT.__gcc_except_tab: 0x8ac
-  __TEXT.__oslogstring: 0xe04
+  __TEXT.__cstring: 0x2800
+  __TEXT.__gcc_except_tab: 0x7ac
+  __TEXT.__oslogstring: 0x12f4
   __TEXT.__constg_swiftt: 0x124
   __TEXT.__swift5_typeref: 0x64f
   __TEXT.__swift5_builtin: 0x14

   __TEXT.__swift_as_ret: 0x54
   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_proto: 0xc
-  __TEXT.__unwind_info: 0xc48
+  __TEXT.__unwind_info: 0xdf0
   __TEXT.__eh_frame: 0x898
-  __TEXT.__objc_classname: 0x301
-  __TEXT.__objc_methname: 0x58a5
-  __TEXT.__objc_methtype: 0xed3
-  __TEXT.__objc_stubs: 0x5d00
-  __DATA_CONST.__got: 0x318
-  __DATA_CONST.__const: 0x430
-  __DATA_CONST.__objc_classlist: 0xe0
+  __TEXT.__objc_classname: 0x38f
+  __TEXT.__objc_methname: 0x573e
+  __TEXT.__objc_methtype: 0x1201
+  __TEXT.__objc_stubs: 0x5e20
+  __DATA_CONST.__got: 0x2e0
+  __DATA_CONST.__const: 0x418
+  __DATA_CONST.__objc_classlist: 0xd8
   __DATA_CONST.__objc_catlist: 0x68
-  __DATA_CONST.__objc_protolist: 0x70
+  __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1ab8
+  __DATA_CONST.__objc_selrefs: 0x1a38
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x70
+  __DATA_CONST.__objc_superrefs: 0x68
   __DATA_CONST.__objc_arraydata: 0x168
   __AUTH_CONST.__auth_got: 0x750
   __AUTH_CONST.__auth_ptr: 0xc0
-  __AUTH_CONST.__const: 0x1348
+  __AUTH_CONST.__const: 0x14a8
   __AUTH_CONST.__cfstring: 0x41e0
-  __AUTH_CONST.__objc_const: 0x7f58
+  __AUTH_CONST.__objc_const: 0x79b0
   __AUTH_CONST.__objc_intobj: 0x2b8
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH.__objc_data: 0x50
   __AUTH.__data: 0x258
-  __DATA.__objc_ivar: 0x364
-  __DATA.__data: 0x658
+  __DATA.__objc_ivar: 0x358
+  __DATA.__data: 0x5f8
   __DATA.__common: 0x30
   __DATA.__bss: 0x180
-  __DATA_DIRTY.__objc_data: 0x780
+  __DATA_DIRTY.__objc_data: 0x730
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: EB6C0277-F72D-371F-B451-AC0FA7334227
-  Functions: 1217
-  Symbols:   2761
+  UUID: 0B127EA3-3EE0-3A25-ACB6-B7624D149A92
+  Functions: 1190
+  Symbols:   2723
   CStrings:  0
 
Symbols:
+ -[NPTPing _cancelTimer]
+ -[NPTPing _completePingWithError:]
+ -[NPTPing _receiveReply]
+ -[NPTPing _sendPing]
+ -[NPTPing _setupDNSResolverForHostname:]
+ -[NPTPing _setupSocketAndConnection]
+ -[NPTPing _setupTimerWithCurrentSequenceNumber:]
+ -[NPTPing _startPinging:withNumberOfPings:forceipv6:completion:]
+ -[NPTPing _stop]
+ -[NPTPing checksumForData:]
+ -[NPTPing createPingErrorWithCode:message:]
+ -[NPTPing forceIPv6]
+ -[NPTPing hostname]
+ -[NPTPing init]
+ -[NPTPing intermediateResult]
+ -[NPTPing maxPings]
+ -[NPTPing parseICMP4Reply:identifier:]
+ -[NPTPing parseICMP6Reply:identifier:]
+ -[NPTPing pings]
+ -[NPTPing processIPv4Address:forHostname:]
+ -[NPTPing processIPv6Address:forHostname:]
+ -[NPTPing resolvedAddress]
+ -[NPTPing setForceIPv6:]
+ -[NPTPing setHostname:]
+ -[NPTPing setMaxPings:]
+ -[NPTPing setPings:]
+ -[NPTPing setResolvedAddress:]
+ -[NPTPing setStopped:]
+ -[NPTPing startPingingToHost:withNumberOfPings:forceipv6:completion:]
+ -[NPTPing stopped]
+ -[NPTPing updatePingObjectWithReplyInfo:]
+ GCC_except_table18
+ GCC_except_table31
+ GCC_except_table40
+ GCC_except_table42
+ OBJC_IVAR_$_NPTPing._forceIPv6
+ OBJC_IVAR_$_NPTPing._hostname
+ OBJC_IVAR_$_NPTPing._maxPings
+ OBJC_IVAR_$_NPTPing._pings
+ OBJC_IVAR_$_NPTPing._resolvedAddress
+ OBJC_IVAR_$_NPTPing._stopped
+ OBJC_IVAR_$_NPTPing.connection
+ OBJC_IVAR_$_NPTPing.destAddr
+ OBJC_IVAR_$_NPTPing.networkQueue
+ OBJC_IVAR_$_NPTPing.rawSocket
+ OBJC_IVAR_$_NPTPing.resolver
+ OBJC_IVAR_$_NPTPing.sequenceNumber
+ OBJC_IVAR_$_NPTPing.timeoutTimer
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ __24-[NPTPing _receiveReply]_block_invoke.53
+ __40-[NPTPing _setupDNSResolverForHostname:]_block_invoke.16
+ ___20-[NPTPing _sendPing]_block_invoke
+ ___24-[NPTPing _receiveReply]_block_invoke
+ ___29-[NPTPing intermediateResult]_block_invoke
+ ___34-[NPTPing _completePingWithError:]_block_invoke
+ ___36-[NPTPing _setupSocketAndConnection]_block_invoke
+ ___40-[NPTPing _setupDNSResolverForHostname:]_block_invoke
+ ___48-[NPTPing _setupTimerWithCurrentSequenceNumber:]_block_invoke
+ ___64-[NPTPing _startPinging:withNumberOfPings:forceipv6:completion:]_block_invoke
+ ___69-[NPTPing startPingingToHost:withNumberOfPings:forceipv6:completion:]_block_invoke
+ ___block_descriptor_40_e8_32s_e101_v36?0"NSObject<OS_dispatch_data>"8"NSObject<OS_nw_content_context>"16B24"NSObject<OS_nw_error>"28l
+ ___block_descriptor_40_e8_32s_e31_v16?0"NSObject<OS_nw_error>"8l
+ ___block_descriptor_40_e8_32s_e34_v20?0i8"NSObject<OS_nw_error>"12l
+ ___block_descriptor_40_e8_32s_e47_B40?0"NSObject<OS_dispatch_data>"8Q16r^v24Q32l
+ ___block_descriptor_43_e8_32s_e5_v8?0l
+ ___block_descriptor_48_e8_32s40r_e5_v8?0l
+ ___block_descriptor_48_e8_32s40s_e34_v20?0i8"NSObject<OS_nw_array>"12l
+ ___block_descriptor_56_e8_32s40s48bs_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48r_e35_B24?0Q8"NSObject<OS_nw_object>"16l
+ ___block_descriptor_65_e8_32s40s48bs_e5_v8?0l
+ ___copy_helper_block_e8_32s40r
+ ___copy_helper_block_e8_32s40s48r
+ ___destroy_helper_block_e8_32s40r
+ __nw_content_context_default_message
+ _connect
+ _dispatch_data_apply
+ _dispatch_data_create
+ _dispatch_data_get_size
+ _dispatch_sync
+ _getpid
+ _inet_ntop
+ _nw_array_apply
+ _nw_connection_cancel
+ _nw_connection_create_with_connected_socket
+ _nw_connection_receive
+ _nw_connection_send
+ _nw_connection_set_queue
+ _nw_connection_set_state_changed_handler
+ _nw_connection_start
+ _nw_endpoint_create_host
+ _nw_endpoint_get_address
+ _nw_endpoint_get_type
+ _nw_ip_options_set_version
+ _nw_parameters_copy_default_protocol_stack
+ _nw_parameters_create
+ _nw_protocol_stack_copy_internet_protocol
+ _nw_resolver_cancel
+ _nw_resolver_create_with_endpoint
+ _nw_resolver_set_update_handler
+ _objc_msgSend$UTF8String
+ _objc_msgSend$_cancelTimer
+ _objc_msgSend$_completePingWithError:
+ _objc_msgSend$_receiveReply
+ _objc_msgSend$_sendPing
+ _objc_msgSend$_setupDNSResolverForHostname:
+ _objc_msgSend$_setupSocketAndConnection
+ _objc_msgSend$_setupTimerWithCurrentSequenceNumber:
+ _objc_msgSend$_startPinging:withNumberOfPings:forceipv6:completion:
+ _objc_msgSend$_stop
+ _objc_msgSend$activateWithCompletion:
+ _objc_msgSend$activeDevices
+ _objc_msgSend$appendBytes:length:
+ _objc_msgSend$archivedDataWithRootObject:requiringSecureCoding:error:
+ _objc_msgSend$checksumForData:
+ _objc_msgSend$createPingErrorWithCode:message:
+ _objc_msgSend$date
+ _objc_msgSend$getBytes:length:
+ _objc_msgSend$getPrivilegedFileHandleForPacketCaptureWithCompletionHandler:
+ _objc_msgSend$getPrivilegedFileHandleForPath:completionHandler:
+ _objc_msgSend$hostname
+ _objc_msgSend$idsDeviceIdentifier
+ _objc_msgSend$initWithDictionary:
+ _objc_msgSend$initWithMachServiceName:options:
+ _objc_msgSend$interfaceWithProtocol:
+ _objc_msgSend$lastObject
+ _objc_msgSend$localizedFailureReason
+ _objc_msgSend$maxPings
+ _objc_msgSend$parseICMP4Reply:identifier:
+ _objc_msgSend$parseICMP6Reply:identifier:
+ _objc_msgSend$processIPv4Address:forHostname:
+ _objc_msgSend$processIPv6Address:forHostname:
+ _objc_msgSend$registerEventID:options:handler:
+ _objc_msgSend$registerRequestID:options:handler:
+ _objc_msgSend$remoteObjectProxyWithErrorHandler:
+ _objc_msgSend$removeAllObjects
+ _objc_msgSend$replaceBytesInRange:withBytes:
+ _objc_msgSend$sendEventID:event:options:completion:
+ _objc_msgSend$sendRequestID:request:options:responseHandler:
+ _objc_msgSend$setClasses:forSelector:argumentIndex:ofReply:
+ _objc_msgSend$setControlFlags:
+ _objc_msgSend$setDestinationDevice:
+ _objc_msgSend$setDeviceChangedHandler:
+ _objc_msgSend$setDeviceFoundHandler:
+ _objc_msgSend$setDeviceLostHandler:
+ _objc_msgSend$setDisconnectHandler:
+ _objc_msgSend$setForceIPv6:
+ _objc_msgSend$setHostname:
+ _objc_msgSend$setInterruptionHandler:
+ _objc_msgSend$setInvalidationHandler:
+ _objc_msgSend$setMaxPings:
+ _objc_msgSend$setRemoteObjectInterface:
+ _objc_msgSend$setServiceType:
+ _objc_msgSend$setStopped:
+ _objc_msgSend$startLocalPerformanceTestWith:completionHandler:
+ _objc_msgSend$startPingingToHost:withNumberOfPings:forceipv6:completion:
+ _objc_msgSend$stopLocalPerformanceTest:
+ _objc_msgSend$stopped
+ _objc_msgSend$testServiceWithArguments:completionHandler:
+ _objc_msgSend$timeIntervalSince1970
+ _objc_msgSend$updatePingObjectWithReplyInfo:
+ _objc_retainBlock
+ _strerror
- +[SimplePing icmpHeaderOffsetInIPv4Packet:]
- -[NPTPing cancel]
- -[NPTPing canceled]
- -[NPTPing initWithNetworkActivityParent:pingTarget:]
- -[NPTPing sendPing]
- -[NPTPing setCanceled:]
- -[NPTPing simplePing:didFailToSendPacket:sequenceNumber:error:]
- -[NPTPing simplePing:didFailToSendPacket:sequenceNumber:error:].cold.1
- -[NPTPing simplePing:didFailWithError:]
- -[NPTPing simplePing:didFailWithError:].cold.1
- -[NPTPing simplePing:didReceivePingResponsePacket:sequenceNumber:]
- -[NPTPing simplePing:didReceiveUnexpectedPacket:]
- -[NPTPing simplePing:didReceiveUnexpectedPacket:].cold.1
- -[NPTPing simplePing:didSendPacket:sequenceNumber:]
- -[NPTPing simplePing:didStartWithAddress:]
- -[NPTPing simplePing:didTimeOut:sequenceNumber:error:]
- -[NPTPing simplePing:didTimeOut:sequenceNumber:error:].cold.1
- -[NPTPing startWithNumberOfPings:forcingIPv4:forcingIPv6:]
- -[NPTPing startWithNumberOfPings:forcingIPv4:forcingIPv6:completion:]
- -[SimplePing .cxx_destruct]
- -[SimplePing addressStyle]
- -[SimplePing copyWithZone:]
- -[SimplePing dealloc]
- -[SimplePing delegate]
- -[SimplePing didFailWithError:]
- -[SimplePing didFailWithHostStreamError:]
- -[SimplePing hostAddressFamily]
- -[SimplePing hostAddress]
- -[SimplePing hostName]
- -[SimplePing hostResolutionDone]
- -[SimplePing host]
- -[SimplePing identifier]
- -[SimplePing initWithHostName:]
- -[SimplePing isInvalidated]
- -[SimplePing nextSequenceNumberHasWrapped]
- -[SimplePing nextSequenceNumber]
- -[SimplePing packetDidFailToSendDelegate:error:]
- -[SimplePing pingPacketWithType:payload:requiresChecksum:]
- -[SimplePing readData]
- -[SimplePing sendPingWithData:]
- -[SimplePing setAddressStyle:]
- -[SimplePing setDelegate:]
- -[SimplePing setHost:]
- -[SimplePing setHostAddress:]
- -[SimplePing setIsInvalidated:]
- -[SimplePing setNextSequenceNumber:]
- -[SimplePing setNextSequenceNumberHasWrapped:]
- -[SimplePing setSocket:]
- -[SimplePing setTimeoutTimer:]
- -[SimplePing setupTimer:currentSequenceNumber:]
- -[SimplePing socket]
- -[SimplePing startWithHostAddress]
- -[SimplePing startWithHostAddress].cold.1
- -[SimplePing start]
- -[SimplePing stopHostResolution]
- -[SimplePing stopSocket]
- -[SimplePing stop]
- -[SimplePing timeOutHandler:sequenceNumber:]
- -[SimplePing timeoutTimer]
- -[SimplePing validatePing4ResponsePacket:sequenceNumber:]
- -[SimplePing validatePing6ResponsePacket:sequenceNumber:]
- -[SimplePing validatePingResponsePacket:sequenceNumber:]
- -[SimplePing validateSequenceNumber:]
- GCC_except_table6
- OBJC_IVAR_$_NPTPing._canceled
- OBJC_IVAR_$_NPTPing.activityParent
- OBJC_IVAR_$_NPTPing.pingCount
- OBJC_IVAR_$_NPTPing.pinger
- OBJC_IVAR_$_NPTPing.pings
- OBJC_IVAR_$_SimplePing._addressStyle
- OBJC_IVAR_$_SimplePing._delegate
- OBJC_IVAR_$_SimplePing._host
- OBJC_IVAR_$_SimplePing._hostAddress
- OBJC_IVAR_$_SimplePing._hostName
- OBJC_IVAR_$_SimplePing._identifier
- OBJC_IVAR_$_SimplePing._isInvalidated
- OBJC_IVAR_$_SimplePing._nextSequenceNumber
- OBJC_IVAR_$_SimplePing._nextSequenceNumberHasWrapped
- OBJC_IVAR_$_SimplePing._socket
- OBJC_IVAR_$_SimplePing._timeoutTimer
- _CFAutorelease
- _CFHostCreateWithName
- _CFHostGetAddressing
- _CFHostScheduleWithRunLoop
- _CFHostSetClient
- _CFHostStartInfoResolution
- _CFHostUnscheduleFromRunLoop
- _CFRelease
- _CFRetain
- _CFRunLoopAddSource
- _CFRunLoopPerformBlock
- _CFRunLoopWakeUp
- _CFSocketCreateRunLoopSource
- _CFSocketCreateWithNative
- _CFSocketGetNative
- _CFSocketGetSocketFlags
- _CFSocketInvalidate
- _HostResolveCallback
- _NSPOSIXErrorDomain
- _OBJC_CLASS_$_NSData
- _OBJC_CLASS_$_NSURLConnection
- _OBJC_CLASS_$_SimplePing
- _OBJC_METACLASS_$_SimplePing
- _SocketReadCallback
- __47-[SimplePing setupTimer:currentSequenceNumber:]_block_invoke.12
- __OBJC_$_CLASS_METHODS_SimplePing
- __OBJC_$_CLASS_PROP_LIST_NPTPing
- __OBJC_$_INSTANCE_METHODS_SimplePing
- __OBJC_$_INSTANCE_VARIABLES_SimplePing
- __OBJC_$_PROP_LIST_SimplePing
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_SimplePingDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_SimplePingDelegate
- __OBJC_$_PROTOCOL_REFS_SimplePingDelegate
- __OBJC_CLASS_PROTOCOLS_$_SimplePing
- __OBJC_CLASS_RO_$_SimplePing
- __OBJC_LABEL_PROTOCOL_$_SimplePingDelegate
- __OBJC_METACLASS_RO_$_SimplePing
- __OBJC_PROTOCOL_$_SimplePingDelegate
- ___19-[SimplePing start]_block_invoke
- ___24-[SimplePing stopSocket]_block_invoke
- ___32-[SimplePing stopHostResolution]_block_invoke
- ___39-[NPTPing simplePing:didFailWithError:]_block_invoke
- ___47-[SimplePing setupTimer:currentSequenceNumber:]_block_invoke
- ___assert_rtn
- ___block_descriptor_40_e5_v8?0l
- ___block_descriptor_48_e8_32s40s_e5_v8?0l
- ___block_descriptor_50_e8_32s40w_e5_v8?0l
- ___copy_helper_block_e8_32s40w
- _arc4random
- _free
- _kCFErrorDomainCFNetwork
- _kCFGetAddrInfoFailureKey
- _kCFRunLoopDefaultMode
- _kCFStreamErrorDomainNetDB
- _malloc_type_malloc
- _objc_msgSend$addressStyle
- _objc_msgSend$canceled
- _objc_msgSend$didFailWithError:
- _objc_msgSend$didFailWithHostStreamError:
- _objc_msgSend$host
- _objc_msgSend$hostAddress
- _objc_msgSend$hostAddressFamily
- _objc_msgSend$hostName
- _objc_msgSend$hostResolutionDone
- _objc_msgSend$icmpHeaderOffsetInIPv4Packet:
- _objc_msgSend$initWithData:
- _objc_msgSend$initWithHostName:
- _objc_msgSend$initWithNetworkActivityParent:pingTarget:
- _objc_msgSend$isInvalidated
- _objc_msgSend$nextSequenceNumber
- _objc_msgSend$nextSequenceNumberHasWrapped
- _objc_msgSend$packetDidFailToSendDelegate:error:
- _objc_msgSend$pingPacketWithType:payload:requiresChecksum:
- _objc_msgSend$readData
- _objc_msgSend$replaceBytesInRange:withBytes:length:
- _objc_msgSend$resourceLoaderRunLoop
- _objc_msgSend$sendPing
- _objc_msgSend$sendPingWithData:
- _objc_msgSend$setAddressStyle:
- _objc_msgSend$setCanceled:
- _objc_msgSend$setHost:
- _objc_msgSend$setHostAddress:
- _objc_msgSend$setIsInvalidated:
- _objc_msgSend$setNextSequenceNumber:
- _objc_msgSend$setNextSequenceNumberHasWrapped:
- _objc_msgSend$setSocket:
- _objc_msgSend$setTimeoutTimer:
- _objc_msgSend$setupTimer:currentSequenceNumber:
- _objc_msgSend$simplePing:didFailToSendPacket:sequenceNumber:error:
- _objc_msgSend$simplePing:didFailWithError:
- _objc_msgSend$simplePing:didReceivePingResponsePacket:sequenceNumber:
- _objc_msgSend$simplePing:didReceiveUnexpectedPacket:
- _objc_msgSend$simplePing:didSendPacket:sequenceNumber:
- _objc_msgSend$simplePing:didStartWithAddress:
- _objc_msgSend$simplePing:didTimeOut:sequenceNumber:error:
- _objc_msgSend$socket
- _objc_msgSend$start
- _objc_msgSend$startWithHostAddress
- _objc_msgSend$startWithNumberOfPings:forcingIPv4:forcingIPv6:completion:
- _objc_msgSend$stopHostResolution
- _objc_msgSend$stopSocket
- _objc_msgSend$timeOutHandler:sequenceNumber:
- _objc_msgSend$timeoutTimer
- _objc_msgSend$validatePing4ResponsePacket:sequenceNumber:
- _objc_msgSend$validatePing6ResponsePacket:sequenceNumber:
- _objc_msgSend$validatePingResponsePacket:sequenceNumber:
- _objc_msgSend$validateSequenceNumber:
- _objc_retainAutoreleaseReturnValue
- _objc_setProperty_nonatomic
- _recvfrom
- _sendto
- _setsockopt

```
