## MobileMulticastTransfer

> `/System/Library/PrivateFrameworks/MobileMulticastTransfer.framework/Versions/A/MobileMulticastTransfer`

```diff

-153.80.10.0.0
-  __TEXT.__text: 0x30f50
-  __TEXT.__auth_stubs: 0xa80
-  __TEXT.__objc_methlist: 0x1580
-  __TEXT.__const: 0x48e0
-  __TEXT.__cstring: 0xee6
-  __TEXT.__oslogstring: 0x38cc
-  __TEXT.__gcc_except_tab: 0x6d0
-  __TEXT.__unwind_info: 0xd50
-  __TEXT.__objc_classname: 0x31a
-  __TEXT.__objc_methname: 0x3787
-  __TEXT.__objc_methtype: 0x1517
-  __TEXT.__objc_stubs: 0x2a80
-  __DATA_CONST.__got: 0x200
-  __DATA_CONST.__const: 0x160
-  __DATA_CONST.__objc_classlist: 0x98
+176.100.41.0.0
+  __TEXT.__text: 0x3ac4c
+  __TEXT.__auth_stubs: 0xa90
+  __TEXT.__objc_methlist: 0x1698
+  __TEXT.__const: 0x4940
+  __TEXT.__cstring: 0x100e
+  __TEXT.__oslogstring: 0x4fcd
+  __TEXT.__gcc_except_tab: 0x944
+  __TEXT.__unwind_info: 0xed8
+  __TEXT.__objc_classname: 0x332
+  __TEXT.__objc_methname: 0x3dfe
+  __TEXT.__objc_methtype: 0x15f7
+  __TEXT.__objc_stubs: 0x2f00
+  __DATA_CONST.__got: 0x248
+  __DATA_CONST.__const: 0x180
+  __DATA_CONST.__objc_classlist: 0xa0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd20
+  __DATA_CONST.__objc_selrefs: 0xe80
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x98
-  __AUTH_CONST.__auth_got: 0x550
+  __AUTH_CONST.__auth_got: 0x558
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x2ba0
-  __AUTH_CONST.__cfstring: 0x9a0
-  __AUTH_CONST.__objc_const: 0x4980
-  __AUTH_CONST.__objc_intobj: 0x60
-  __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x5f0
-  __DATA.__objc_ivar: 0x274
+  __AUTH_CONST.__const: 0x3940
+  __AUTH_CONST.__cfstring: 0xae0
+  __AUTH_CONST.__objc_const: 0x4cf0
+  __AUTH_CONST.__objc_intobj: 0x78
+  __AUTH_CONST.__objc_doubleobj: 0x20
+  __AUTH.__objc_data: 0x640
+  __DATA.__objc_ivar: 0x2b8
   __DATA.__data: 0x5a0
   __DATA.__bss: 0x38
   __DATA.__common: 0x10

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1B1D64BE-DDF5-331B-960C-4035BBA453BB
-  Functions: 1313
-  Symbols:   3015
+  UUID: 527334A0-9A5C-3178-8A1B-7E4D1E3E5495
+  Functions: 1581
+  Symbols:   3595
   CStrings:  0
 
Symbols:
+ -[MIBUEncodedFileInfo .cxx_destruct]
+ -[MIBUEncodedFileInfo fileHandle]
+ -[MIBUEncodedFileInfo fileNumber]
+ -[MIBUEncodedFileInfo setFileHandle:]
+ -[MIBUEncodedFileInfo setFileNumber:]
+ -[MIBUEncodedFileInfo setSourceBlockNumber:]
+ -[MIBUEncodedFileInfo sourceBlockNumber]
+ -[MIBUNANPublisher _handleMulticastPeerCleanUpTimerFired]
+ -[MIBUNANPublisher _startMulticastPeerCleanUpTimer]
+ -[MIBUNANPublisher _startMulticastPeerCleanUpTimer].cold.1
+ -[MIBUNANPublisher _stopMulticastPeerCleanUpTimer]
+ -[MIBUNANPublisher _stopMulticastPeerCleanUpTimer].cold.1
+ -[MIBUNANPublisher _stopMulticastPeerCleanUpTimer].cold.2
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:].cold.1
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:].cold.2
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:].cold.3
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:].cold.4
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:].cold.5
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:].cold.6
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:].cold.7
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:].cold.8
+ -[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:].cold.9
+ -[MIBUNANPublisher peerTimeout]
+ -[MIBUNANPublisher publisher:getKeysBlobForMulticastSession:]
+ -[MIBUNANPublisher publisher:getKeysBlobForMulticastSession:].cold.1
+ -[MIBUNANPublisher publisher:getKeysBlobForMulticastSession:].cold.2
+ -[MIBUNANPublisher setPeerTimeout:]
+ -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:]
+ -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:].cold.1
+ -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:].cold.2
+ -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:].cold.3
+ -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:].cold.4
+ -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:].cold.5
+ -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:].cold.6
+ -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:].cold.7
+ -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:].cold.8
+ -[MIBUNWClientController _activateProgressTimer]
+ -[MIBUNWClientController _activateProgressTimer].cold.1
+ -[MIBUNWClientController _createNANTCPConnectionUsingInterface:].cold.4
+ -[MIBUNWClientController _deactivateProgressTimer]
+ -[MIBUNWClientController _deactivateProgressTimer].cold.1
+ -[MIBUNWClientController _disableFirewall].cold.4
+ -[MIBUNWClientController _handlePacketConsumerCompletion].cold.2
+ -[MIBUNWClientController _handleProgressTimerTick]
+ -[MIBUNWClientController _handleProgressTimerTick].cold.1
+ -[MIBUNWClientController _pingThroughMulticast:]
+ -[MIBUNWClientController _pingThroughMulticast:].cold.1
+ -[MIBUNWClientController _receivedVeryFirstPacketArray].cold.2
+ -[MIBUNWClientController _startMulticastReceiverUsingInterface:].cold.4
+ -[MIBUNWClientController _stopMulticastReceiver].cold.2
+ -[MIBUNWClientController _stopMulticast]
+ -[MIBUNWClientController _stopMulticast].cold.1
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.1
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.10
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.2
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.3
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.4
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.5
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.6
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.7
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.8
+ -[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:].cold.9
+ -[MIBUNWClientController multicastSocketDidStop:withError:].cold.2
+ -[MIBUNWClientController multicastSocketDidStop:withError:].cold.3
+ -[MIBUNWClientController multicastSocketDidStop:withError:].cold.4
+ -[MIBUNWClientController nanSubscriber:didReceiveData:].cold.1
+ -[MIBUNWClientController nanSubscriber:didReceiveData:].cold.2
+ -[MIBUNWClientController nanSubscriberDetectedMulticastError:].cold.1
+ -[MIBUNWClientController nanSubscriberDetectedMulticastError:].cold.2
+ -[MIBUNWClientController nanSubscriberDidStart:withPeerIPAddress:usingInterface:forRetry:].cold.1
+ -[MIBUNWClientController nanSubscriberDidStop:withError:willRetry:].cold.1
+ -[MIBUNWClientController nanSubscriberDidTerminateDataSession:].cold.1
+ -[MIBUNWClientController pingThroughMulticast:].cold.2
+ -[MIBUNWClientController stopMulticast].cold.1
+ -[MIBUNWClientController stopMulticast].cold.2
+ -[MIBUNWClientController stopMulticast].cold.3
+ -[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:].cold.3
+ -[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:].cold.4
+ -[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:].cold.5
+ -[MIBUNWServerController _setupFileSenderLoop].cold.2
+ -[MIBUNWServerController _startMulticastUsingInterface:]
+ -[MIBUNWServerController _startMulticastUsingInterface:].cold.1
+ -[MIBUNWServerController _startMulticastUsingInterface:].cold.2
+ -[MIBUNWServerController _startMulticastUsingInterface:].cold.3
+ -[MIBUNWServerController _startMulticastUsingInterface:].cold.4
+ -[MIBUNWServerController _startMulticastUsingInterface:].cold.5
+ -[MIBUNWServerController _startMulticastUsingInterface:].cold.6
+ -[MIBUNWServerController _stopWithReason:].cold.10
+ -[MIBUNWServerController _stopWithReason:].cold.2
+ -[MIBUNWServerController _stopWithReason:].cold.3
+ -[MIBUNWServerController _stopWithReason:].cold.4
+ -[MIBUNWServerController _stopWithReason:].cold.5
+ -[MIBUNWServerController _stopWithReason:].cold.6
+ -[MIBUNWServerController _stopWithReason:].cold.7
+ -[MIBUNWServerController _stopWithReason:].cold.8
+ -[MIBUNWServerController _stopWithReason:].cold.9
+ -[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:controllerDelegate:]
+ -[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:controllerDelegate:].cold.1
+ -[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:controllerDelegate:].cold.2
+ -[MIBUNWServerController multicastSocketDidStart:].cold.1
+ -[MIBUNWServerController multicastSocketDidStop:withError:].cold.1
+ -[MIBUNWServerController multicastSocketDidStop:withError:].cold.2
+ -[MIBUNWServerController multicastSocketDidStop:withError:].cold.3
+ -[MIBUNWServerController nanPublisher:didCreateDataSessionWithPeer:usingInterface:].cold.1
+ -[MIBUNWServerController nanPublisher:didDestoryDataSessionWithPeer:].cold.1
+ -[MIBUNWServerController nanPublisher:didGenerateSecurityKeys:]
+ -[MIBUNWServerController nanPublisherDidStart:usingInterface:forRetry:]
+ -[MIBUNWServerController peerTimeout]
+ -[MIBUNWServerController setPeerTimeout:]
+ -[MIBUNWServerDevice _checkOutWithError:withSummary:]
+ -[MIBUNWServerDevice checkOutWithError:withSummary:].cold.1
+ -[MIBUNWServerDevice checkOutWithError:withSummary:].cold.2
+ -[MIBUNWServerDevice checkOutWithError:withSummary:].cold.3
+ -[MIBUNWServerDevice checkOutWithError:withSummary:].cold.4
+ -[MIBUNWServerDevice checkOutWithError:withSummary:].cold.5
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:]
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.1
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.10
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.11
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.2
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.3
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.4
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.5
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.6
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.7
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.8
+ -[MIBURaptorQPacketConsumer _assembleWithCompletion:].cold.9
+ -[MIBURaptorQPacketConsumer _bootstrap].cold.5
+ -[MIBURaptorQPacketConsumer _bootstrap].cold.6
+ -[MIBURaptorQPacketConsumer _bootstrap].cold.7
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.10
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.11
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.12
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.13
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.4
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.5
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.6
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.7
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.8
+ -[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:].cold.9
+ -[MIBURaptorQPacketConsumer assembleWithCompletion:]
+ -[MIBURaptorQPacketConsumer initWithBasicParametersArray:extendedParametersArray:threshold:fileRanges:outputFiles:]
+ -[MIBURaptorQPacketConsumer initWithBasicParametersArray:extendedParametersArray:threshold:fileRanges:outputFiles:].cold.1
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.1
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.10
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.11
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.2
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.3
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.4
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.5
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.6
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.7
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.8
+ -[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:].cold.9
+ -[MIBURaptorQPacketProvider _bootstrap].cold.7
+ -[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]
+ -[MIBURaptorQPacketProvider _splitInputFileIfNeeded:].cold.1
+ -[MIBURaptorQPacketProvider _splitInputFileIfNeeded:].cold.2
+ -[MIBURaptorQPacketProvider _splitInputFileIfNeeded:].cold.3
+ -[MIBURaptorQPacketProvider _splitInputFileIfNeeded:].cold.4
+ -[MIBURaptorQPacketProvider _splitInputFileIfNeeded:].cold.5
+ -[MIBURaptorQPacketProvider _splitInputFileIfNeeded:].cold.6
+ -[MIBURaptorQPacketProvider _splitInputFileIfNeeded:].cold.7
+ -[MIBURaptorQPacketProvider _splitInputFileIfNeeded:].cold.8
+ -[MIBURaptorQPacketProvider fileRangeTable]
+ -[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFiles:]
+ -[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFiles:].cold.1
+ -[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFiles:].cold.2
+ -[MIBURaptorQPacketProvider rqBasicParametersArray]
+ -[MIBURaptorQPacketProvider rqExtendedParametersArray]
+ -[SKRaptorQDecoder fileSize]
+ GCC_except_table28
+ GCC_except_table34
+ GCC_except_table39
+ GCC_except_table41
+ GCC_except_table53
+ GCC_except_table63
+ GCC_except_table66
+ GCC_except_table76
+ GCC_except_table8
+ GCC_except_table81
+ OBJC_IVAR_$_MIBUEncodedFileInfo._fileHandle
+ OBJC_IVAR_$_MIBUEncodedFileInfo._fileNumber
+ OBJC_IVAR_$_MIBUEncodedFileInfo._sourceBlockNumber
+ OBJC_IVAR_$_MIBUNANPublisher._multicastPeers
+ OBJC_IVAR_$_MIBUNANPublisher._peerCleanUpTimer
+ OBJC_IVAR_$_MIBUNANPublisher._peerLastContact
+ OBJC_IVAR_$_MIBUNANPublisher._peerTimeout
+ OBJC_IVAR_$_MIBUNWClientController._progressTimer
+ OBJC_IVAR_$_MIBUNWServerController._multicastSecurity
+ OBJC_IVAR_$_MIBUNWServerController._peerTimeout
+ OBJC_IVAR_$_MIBUNWServerController._rateAdapter
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._basicParametersArray
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._extendedParametersArray
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._fileCompletionStatus
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._fileRanges
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._multiFileMode
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._outputFiles
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._packetCountsPerFile
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._partOutputFiles
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._partOutputFilesSizes
+ OBJC_IVAR_$_MIBURaptorQPacketConsumer._raptorQDecoders
+ OBJC_IVAR_$_MIBURaptorQPacketProvider._encoderSummaries
+ OBJC_IVAR_$_MIBURaptorQPacketProvider._fileRangeTable
+ OBJC_IVAR_$_MIBURaptorQPacketProvider._inputFiles
+ OBJC_IVAR_$_MIBURaptorQPacketProvider._rqBasicParametersArray
+ OBJC_IVAR_$_MIBURaptorQPacketProvider._rqExtendedParametersArray
+ _NSCocoaErrorDomain
+ _NSFileSize
+ _NSStringFromRange
+ _OBJC_CLASS_$_MIBUEncodedFileInfo
+ _OBJC_CLASS_$_NSMutableData
+ _OBJC_CLASS_$_NSMutableOrderedSet
+ _OBJC_CLASS_$_NSValue
+ _OBJC_CLASS_$_WiFiAwareDeviceCapabilities
+ _OBJC_METACLASS_$_MIBUEncodedFileInfo
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ __115-[MIBURaptorQPacketConsumer initWithBasicParametersArray:extendedParametersArray:threshold:fileRanges:outputFiles:]_block_invoke.cold.1
+ __140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke.59
+ __140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke.59.cold.1
+ __140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke.64
+ __140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke.64.cold.1
+ __140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke.69
+ __140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke.69.cold.1
+ __140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke.72
+ __140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke.72.cold.1
+ __140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke.cold.1
+ __166-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:]_block_invoke.58
+ __166-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:]_block_invoke.58.cold.1
+ __166-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:]_block_invoke.62
+ __166-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:]_block_invoke.62.cold.1
+ __166-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:]_block_invoke.67
+ __166-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:]_block_invoke.67.cold.1
+ __166-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:]_block_invoke.cold.1
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.22
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.22.cold.1
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.25
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.25.cold.1
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.28
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.28.cold.1
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.32
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.32.cold.1
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.35
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.35.cold.1
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.39
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.39.cold.1
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.42
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.42.cold.1
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.46
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.46.cold.1
+ __195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke.cold.1
+ __201-[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:controllerDelegate:]_block_invoke.5
+ __201-[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:controllerDelegate:]_block_invoke.5.cold.1
+ __201-[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:controllerDelegate:]_block_invoke.cold.1
+ __35-[MIBUNANPublisher _startPublisher]_block_invoke.84
+ __35-[MIBUNANPublisher _startPublisher]_block_invoke.84.cold.1
+ __37-[MIBUNANPublisher publisherStarted:]_block_invoke.183
+ __39-[MIBUNWClientController stopMulticast]_block_invoke.51
+ __39-[MIBUNWClientController stopMulticast]_block_invoke.54
+ __39-[MIBUNWClientController stopMulticast]_block_invoke.54.cold.1
+ __39-[MIBUNWClientController stopMulticast]_block_invoke.cold.1
+ __39-[MIBUNWClientController stopMulticast]_block_invoke_2.cold.1
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.20
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.20.cold.1
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.25
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.25.cold.1
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.30
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.30.cold.1
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.33
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.33.cold.1
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.36
+ __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.36.cold.1
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.39
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.39.cold.1
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.42
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.44
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.44.cold.1
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.47
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.47.cold.1
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.52
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.52.cold.1
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.56
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.56.cold.1
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.59
+ __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.59.cold.1
+ __40-[MIBUNWClientController _stopMulticast]_block_invoke.cold.1
+ __42-[MIBUNWClientController _disableFirewall]_block_invoke.184
+ __42-[MIBUNWClientController _disableFirewall]_block_invoke.184.cold.1
+ __42-[MIBUNWClientController _disableFirewall]_block_invoke.187
+ __42-[MIBUNWClientController _disableFirewall]_block_invoke.187.cold.1
+ __42-[MIBUNWServerController _startNANService]_block_invoke.67
+ __42-[MIBUNWServerController _startNANService]_block_invoke.67.cold.1
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.17
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.17.cold.1
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.20
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.20.cold.1
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.23
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.23.cold.1
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.26
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.26.cold.1
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.29
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.29.cold.1
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.32
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.32.cold.1
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.35
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.35.cold.1
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.38
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.38.cold.1
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.41
+ __42-[MIBUNWServerController _stopWithReason:]_block_invoke.41.cold.1
+ __43-[MIBUNWServerController _startTCPListener]_block_invoke.57
+ __43-[MIBUNWServerController _startTCPListener]_block_invoke.57.cold.1
+ __43-[MIBUNWServerController _startTCPListener]_block_invoke.61
+ __43-[MIBUNWServerController _startTCPListener]_block_invoke.61.cold.1
+ __44-[MIBUNANPublisher _stopPublisherForReason:]_block_invoke.90
+ __44-[MIBUNANPublisher _stopPublisherForReason:]_block_invoke.90.cold.1
+ __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.143
+ __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.143.cold.1
+ __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.146
+ __45-[MIBUNWServerDevice _handleIncomingMessage:]_block_invoke.54
+ __45-[MIBUNWServerDevice _handleIncomingMessage:]_block_invoke.54.cold.1
+ __46-[MIBUNWServerController _setupFileSenderLoop]_block_invoke.101
+ __46-[MIBUNWServerController _setupFileSenderLoop]_block_invoke.101.cold.1
+ __46-[MIBUNWServerController _setupFileSenderLoop]_block_invoke.104
+ __47-[MIBUNWClientController pingThroughMulticast:]_block_invoke.59
+ __47-[MIBUNWClientController pingThroughMulticast:]_block_invoke.60
+ __47-[MIBUNWClientController pingThroughMulticast:]_block_invoke.60.cold.1
+ __48-[MIBUNWClientController _activateProgressTimer]_block_invoke.99
+ __48-[MIBUNWClientController _activateProgressTimer]_block_invoke.cold.1
+ __48-[MIBUNWClientController _pingThroughMulticast:]_block_invoke.121
+ __48-[MIBUNWClientController _pingThroughMulticast:]_block_invoke.121.cold.1
+ __48-[MIBUNWClientController _pingThroughMulticast:]_block_invoke.121.cold.2
+ __48-[MIBUNWClientController _pingThroughMulticast:]_block_invoke.cold.1
+ __48-[MIBUNWClientController _pingThroughMulticast:]_block_invoke_2.cold.1
+ __48-[MIBUNWClientController _stopMulticastReceiver]_block_invoke.94
+ __48-[MIBUNWClientController _stopMulticastReceiver]_block_invoke.94.cold.1
+ __49-[MIBUNWServerController _tearDownFileSenderLoop]_block_invoke.107
+ __49-[MIBUNWServerController _tearDownFileSenderLoop]_block_invoke.107.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.196
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.196.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.199
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.199.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.202
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.202.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.202.cold.2
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.202.cold.3
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.206
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.206.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.209
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.209.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.212
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.212.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.215
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.215.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.218
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.218.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.221
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.221.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.226
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.226.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.cold.5
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.cold.6
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.cold.7
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.cold.8
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.cold.9
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke_2.203
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke_2.203.cold.1
+ __49-[MIBUNWServerController clientDeviceDidConnect:]_block_invoke.174
+ __49-[MIBUNWServerController clientDeviceDidConnect:]_block_invoke.174.cold.1
+ __49-[MIBUNWServerController clientListenerDidStart:]_block_invoke.159
+ __49-[MIBUNWServerController clientListenerDidStart:]_block_invoke.159.cold.1
+ __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.132
+ __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.132.cold.1
+ __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.132.cold.2
+ __50-[MIBUNANPublisher _stopMulticastPeerCleanUpTimer]_block_invoke.167
+ __50-[MIBUNANPublisher _stopMulticastPeerCleanUpTimer]_block_invoke.167.cold.1
+ __50-[MIBUNANPublisher _stopMulticastPeerCleanUpTimer]_block_invoke.170
+ __50-[MIBUNANPublisher _stopMulticastPeerCleanUpTimer]_block_invoke.cold.1
+ __50-[MIBUNWClientController _deactivateProgressTimer]_block_invoke.cold.1
+ __50-[MIBUNWClientController _handleProgressTimerTick]_block_invoke.cold.1
+ __50-[MIBUNWServerController multicastSocketDidStart:]_block_invoke.cold.1
+ __51-[MIBUNANPublisher _startMulticastPeerCleanUpTimer]_block_invoke.161
+ __51-[MIBUNANPublisher _startMulticastPeerCleanUpTimer]_block_invoke.163
+ __51-[MIBUNANPublisher _startMulticastPeerCleanUpTimer]_block_invoke.cold.1
+ __51-[MIBUNANPublisher publisher:terminatedWithReason:]_block_invoke.194
+ __51-[MIBUNWClientController _updateControllerProgress]_block_invoke.105
+ __51-[MIBUNWClientController _updateControllerProgress]_block_invoke.105.cold.1
+ __51-[MIBUNWClientController _updateControllerProgress]_block_invoke.108
+ __51-[MIBUNWClientController _updateControllerProgress]_block_invoke.108.cold.1
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.179
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.179.cold.1
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.182
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.182.cold.1
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.182.cold.2
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.182.cold.3
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.186
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.186.cold.1
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.191
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.191.cold.1
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.cold.3
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke_2.183
+ __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke_2.183.cold.1
+ __52-[MIBUNWServerDevice checkOutWithError:withSummary:]_block_invoke.29
+ __52-[MIBUNWServerDevice checkOutWithError:withSummary:]_block_invoke.29.cold.1
+ __52-[MIBUNWServerDevice checkOutWithError:withSummary:]_block_invoke.32
+ __52-[MIBUNWServerDevice checkOutWithError:withSummary:]_block_invoke.32.cold.1
+ __52-[MIBUNWServerDevice checkOutWithError:withSummary:]_block_invoke.cold.1
+ __52-[MIBUNWServerDevice checkOutWithError:withSummary:]_block_invoke_2.cold.1
+ __53-[MIBUNANPublisher publisher:failedToStartWithError:]_block_invoke.186
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.100
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.100.cold.1
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.103
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.103.cold.1
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.106
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.106.cold.1
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.85
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.85.cold.1
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.88
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.88.cold.1
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.91
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.91.cold.1
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.94
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.94.cold.1
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.97
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.97.cold.1
+ __53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke.cold.1
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.84
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.84.cold.1
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.87
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.87.cold.1
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.92
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.92.cold.1
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.95
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.95.cold.1
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.98
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.98.cold.1
+ __53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke.cold.1
+ __54-[MIBUNWServerController _calculateEffectiveBandwidth]_block_invoke.112
+ __54-[MIBUNWServerController _calculateEffectiveBandwidth]_block_invoke.112.cold.1
+ __54-[MIBUNWServerController _sendPackets:withCompletion:]_block_invoke.153
+ __55-[MIBUNWClientController _receivedVeryFirstPacketArray]_block_invoke.142
+ __55-[MIBUNWClientController _receivedVeryFirstPacketArray]_block_invoke.142.cold.1
+ __55-[MIBUNWClientController nanSubscriber:didReceiveData:]_block_invoke.cold.1
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.149
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.149.cold.1
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.149.cold.2
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke_2.150
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke_2.150.cold.1
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.81
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.81.cold.1
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.84
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.84.cold.1
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.87
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.87.cold.1
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.91
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.91.cold.1
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.94
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.94.cold.1
+ __56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke.cold.1
+ __56-[MIBURaptorQPacketConsumer _assembleUsingSummaryReport]_block_invoke.111
+ __56-[MIBURaptorQPacketConsumer _assembleUsingSummaryReport]_block_invoke.111.cold.1
+ __56-[MIBURaptorQPacketConsumer _assembleUsingSummaryReport]_block_invoke.114
+ __56-[MIBURaptorQPacketConsumer _assembleUsingSummaryReport]_block_invoke.114.cold.1
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.41
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.43
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.43.cold.1
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.53
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.53.cold.1
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.56
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.59
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.59.cold.1
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.62
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.62.cold.1
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.71
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.71.cold.1
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.74
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.74.cold.1
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.77
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.77.cold.1
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.80
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.80.cold.1
+ __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke_2.cold.1
+ __57-[MIBUNANPublisher _handleMulticastPeerCleanUpTimerFired]_block_invoke.174
+ __57-[MIBUNANPublisher _handleMulticastPeerCleanUpTimerFired]_block_invoke.174.cold.1
+ __57-[MIBUNANPublisher _handleMulticastPeerCleanUpTimerFired]_block_invoke.177
+ __57-[MIBUNANPublisher _handleMulticastPeerCleanUpTimerFired]_block_invoke.cold.1
+ __57-[MIBUNANPublisher _handleMulticastPeerCleanUpTimerFired]_block_invoke.cold.2
+ __57-[MIBUNANPublisher _handleMulticastPeerCleanUpTimerFired]_block_invoke_2.cold.1
+ __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.157
+ __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.157.cold.1
+ __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.160
+ __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.160.cold.1
+ __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.163
+ __58-[MIBUNWServerController clientListenerDidStop:withError:]_block_invoke.164
+ __58-[MIBUNWServerController clientListenerDidStop:withError:]_block_invoke.164.cold.1
+ __59-[MIBUNWClientController multicastSocketDidStop:withError:]_block_invoke.202
+ __59-[MIBUNWClientController multicastSocketDidStop:withError:]_block_invoke.202.cold.1
+ __59-[MIBUNWClientController multicastSocketDidStop:withError:]_block_invoke.205
+ __59-[MIBUNWClientController multicastSocketDidStop:withError:]_block_invoke.205.cold.1
+ __59-[MIBUNWServerController multicastSocketDidStop:withError:]_block_invoke.255
+ __59-[MIBUNWServerController multicastSocketDidStop:withError:]_block_invoke.255.cold.1
+ __59-[MIBUNWServerController multicastSocketDidStop:withError:]_block_invoke.cold.1
+ __60-[MIBUNWClientController _handleInboundPackets:arrivalTime:]_block_invoke.131
+ __60-[MIBUNWClientController _handleInboundPackets:arrivalTime:]_block_invoke.131.cold.1
+ __60-[MIBUNWClientController _handleInboundPackets:arrivalTime:]_block_invoke.134
+ __60-[MIBUNWClientController _handleInboundPackets:arrivalTime:]_block_invoke.134.cold.1
+ __60-[MIBUNWClientController _handleInboundPackets:arrivalTime:]_block_invoke.cold.2
+ __60-[MIBUNWClientController _handleInboundPackets:arrivalTime:]_block_invoke.cold.3
+ __60-[MIBUNWClientController _handleInboundPackets:arrivalTime:]_block_invoke.cold.4
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.215
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.215.cold.1
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.215.cold.2
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.215.cold.3
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.218
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.218.cold.1
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.221
+ __61-[MIBUNANPublisher publisher:getKeysBlobForMulticastSession:]_block_invoke.233
+ __61-[MIBUNANPublisher publisher:getKeysBlobForMulticastSession:]_block_invoke.233.cold.1
+ __61-[MIBUNANPublisher publisher:getKeysBlobForMulticastSession:]_block_invoke.cold.1
+ __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.66
+ __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.66.cold.1
+ __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.69
+ __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.69.cold.1
+ __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.72
+ __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.72.cold.1
+ __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.76
+ __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.76.cold.1
+ __62-[MIBUNWClientController nanSubscriberDetectedMulticastError:]_block_invoke.cold.1
+ __63-[MIBUNWClientController nanSubscriberDidTerminateDataSession:]_block_invoke.218
+ __63-[MIBUNWClientController nanSubscriberDidTerminateDataSession:]_block_invoke.cold.1
+ __64-[MIBUNWClientController _createNANTCPConnectionUsingInterface:]_block_invoke.173
+ __64-[MIBUNWClientController _createNANTCPConnectionUsingInterface:]_block_invoke.173.cold.1
+ __64-[MIBUNWClientController _createNANTCPConnectionUsingInterface:]_block_invoke.176
+ __64-[MIBUNWClientController _createNANTCPConnectionUsingInterface:]_block_invoke.176.cold.1
+ __64-[MIBUNWClientController _startMulticastReceiverUsingInterface:]_block_invoke.86
+ __64-[MIBUNWClientController _startMulticastReceiverUsingInterface:]_block_invoke.86.cold.1
+ __64-[MIBUNWClientController _startMulticastReceiverUsingInterface:]_block_invoke.89
+ __64-[MIBUNWClientController _startMulticastReceiverUsingInterface:]_block_invoke.89.cold.1
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.104
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.104.cold.1
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.104.cold.2
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.98
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.98.cold.1
+ __67-[MIBUNWClientController nanSubscriberDidStop:withError:willRetry:]_block_invoke.213
+ __67-[MIBUNWClientController nanSubscriberDidStop:withError:willRetry:]_block_invoke.cold.1
+ __67-[MIBUNWServerController clientListener:didReceiveNewClientDevice:]_block_invoke.169
+ __67-[MIBUNWServerController clientListener:didReceiveNewClientDevice:]_block_invoke.169.cold.1
+ __69-[MIBUNWServerController nanPublisher:didDestoryDataSessionWithPeer:]_block_invoke.cold.1
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.115
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.115.cold.1
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.121
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.121.cold.1
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.121.cold.2
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.233
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.233.cold.1
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.237
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.237.cold.1
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.240
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.240.cold.1
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.243
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.243.cold.1
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.cold.3
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.cold.4
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke_2.234
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke_2.234.cold.1
+ __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.135
+ __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.135.cold.1
+ __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.138
+ __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.142
+ __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.142.cold.1
+ __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.145
+ __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.145.cold.1
+ __73-[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFiles:]_block_invoke.32
+ __73-[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFiles:]_block_invoke.32.cold.1
+ __73-[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFiles:]_block_invoke.cold.1
+ __74-[MIBUNWServerController _adjustBatchSizeWithPacketDroppedInLastInterval:]_block_invoke.124
+ __74-[MIBUNWServerController _adjustBatchSizeWithPacketDroppedInLastInterval:]_block_invoke.124.cold.1
+ __75-[MIBUNANPublisher publisher:receivedDataBlobForMulticastSession:fromPeer:]_block_invoke.226
+ __75-[MIBUNANPublisher publisher:receivedDataBlobForMulticastSession:fromPeer:]_block_invoke.226.cold.1
+ __75-[MIBUNANPublisher publisher:receivedDataBlobForMulticastSession:fromPeer:]_block_invoke_2.cold.1
+ __75-[MIBURaptorQPacketProvider _providePacketsOfCount:withCompletion:inQueue:]_block_invoke.63
+ __79-[MIBURaptorQPacketConsumer consumePackets:arrivalTime:withCompletion:inQueue:]_block_invoke.9
+ __83-[MIBUNWServerController nanPublisher:didCreateDataSessionWithPeer:usingInterface:]_block_invoke.cold.1
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.128
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.128.cold.1
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.134
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.134.cold.1
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.140
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.140.cold.1
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.143
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.143.cold.1
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.149
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.149.cold.1
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.152
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.152.cold.1
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.155
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.155.cold.1
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.158
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.158.cold.1
+ __87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke.cold.1
+ __90-[MIBUNWClientController nanSubscriberDidStart:withPeerIPAddress:usingInterface:forRetry:]_block_invoke.210
+ __90-[MIBUNWClientController nanSubscriberDidStart:withPeerIPAddress:usingInterface:forRetry:]_block_invoke.cold.1
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.202
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.202.cold.1
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.202.cold.2
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.202.cold.3
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.202.cold.4
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.205
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.205.cold.1
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.208
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.209
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke_2.210
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke_2.210.cold.1
+ __OBJC_$_INSTANCE_METHODS_MIBUEncodedFileInfo
+ __OBJC_$_INSTANCE_VARIABLES_MIBUEncodedFileInfo
+ __OBJC_$_PROP_LIST_MIBUEncodedFileInfo
+ __OBJC_CLASS_RO_$_MIBUEncodedFileInfo
+ __OBJC_METACLASS_RO_$_MIBUEncodedFileInfo
+ ___115-[MIBURaptorQPacketConsumer initWithBasicParametersArray:extendedParametersArray:threshold:fileRanges:outputFiles:]_block_invoke
+ ___140-[MIBUNANPublisher initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:]_block_invoke
+ ___166-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:]_block_invoke
+ ___195-[MIBUNWClientController initWithPacketConsumer:hostPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:controllerDelegate:dataCollector:]_block_invoke
+ ___201-[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:serviceName:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:controllerDelegate:]_block_invoke
+ ___34-[MIBUNWClientController progress]_block_invoke
+ ___39-[MIBUNWClientController stopMulticast]_block_invoke_2
+ ___40-[MIBUNWClientController _stopMulticast]_block_invoke
+ ___48-[MIBUNWClientController _activateProgressTimer]_block_invoke
+ ___48-[MIBUNWClientController _pingThroughMulticast:]_block_invoke
+ ___48-[MIBUNWClientController _pingThroughMulticast:]_block_invoke_2
+ ___50-[MIBUNANPublisher _stopMulticastPeerCleanUpTimer]_block_invoke
+ ___50-[MIBUNWClientController _deactivateProgressTimer]_block_invoke
+ ___50-[MIBUNWClientController _handleProgressTimerTick]_block_invoke
+ ___50-[MIBUNWServerController multicastSocketDidStart:]_block_invoke
+ ___51-[MIBUNANPublisher _startMulticastPeerCleanUpTimer]_block_invoke
+ ___52-[MIBUNWServerDevice checkOutWithError:withSummary:]_block_invoke
+ ___52-[MIBUNWServerDevice checkOutWithError:withSummary:]_block_invoke_2
+ ___52-[MIBURaptorQPacketConsumer assembleWithCompletion:]_block_invoke
+ ___53-[MIBURaptorQPacketConsumer _assembleWithCompletion:]_block_invoke
+ ___53-[MIBURaptorQPacketProvider _splitInputFileIfNeeded:]_block_invoke
+ ___55-[MIBUNWClientController nanSubscriber:didReceiveData:]_block_invoke
+ ___56-[MIBUNWServerController _startMulticastUsingInterface:]_block_invoke
+ ___56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke_2
+ ___57-[MIBUNANPublisher _handleMulticastPeerCleanUpTimerFired]_block_invoke
+ ___57-[MIBUNANPublisher _handleMulticastPeerCleanUpTimerFired]_block_invoke_2
+ ___59-[MIBUNWServerController multicastSocketDidStop:withError:]_block_invoke
+ ___61-[MIBUNANPublisher publisher:getKeysBlobForMulticastSession:]_block_invoke
+ ___62-[MIBUNWClientController nanSubscriberDetectedMulticastError:]_block_invoke
+ ___69-[MIBUNWServerController nanPublisher:didDestoryDataSessionWithPeer:]_block_invoke
+ ___71-[MIBUNWServerController nanPublisherDidStart:usingInterface:forRetry:]_block_invoke
+ ___73-[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFiles:]_block_invoke
+ ___75-[MIBUNANPublisher publisher:receivedDataBlobForMulticastSession:fromPeer:]_block_invoke_2
+ ___83-[MIBUNWServerController nanPublisher:didCreateDataSessionWithPeer:usingInterface:]_block_invoke
+ ___87-[MIBURaptorQPacketConsumer reassembleFileFromParts:toOutputFile:maxBytesToRead:error:]_block_invoke
+ ___block_descriptor_32_e17_v16?0"NSError"8l
+ ___block_descriptor_40_e8_32r_e47_B40?0"NSObject<OS_dispatch_data>"8Q16r^v24Q32l
+ ___block_descriptor_40_e8_32w_e17_v16?0"NSTimer"8l
+ ___block_descriptor_48_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_48_e8_32s40s_e8_v12?0B8l
+ ___block_descriptor_48_e8_32s40w_e17_v16?0"NSTimer"8l
+ ___copy_helper_block_e8_32s40w
+ ___destroy_helper_block_e8_32s40w
+ ___kCFBooleanFalse
+ ___kCFBooleanTrue
+ __block_literal_global.100
+ __block_literal_global.105
+ __block_literal_global.107
+ __block_literal_global.117
+ __block_literal_global.130
+ __block_literal_global.157
+ __block_literal_global.162
+ __block_literal_global.163
+ __block_literal_global.168
+ __block_literal_global.169
+ __block_literal_global.171
+ __block_literal_global.173
+ __block_literal_global.176
+ __block_literal_global.179
+ __block_literal_global.181
+ __block_literal_global.182
+ __block_literal_global.185
+ __block_literal_global.186
+ __block_literal_global.189
+ __block_literal_global.193
+ __block_literal_global.195
+ __block_literal_global.198
+ __block_literal_global.201
+ __block_literal_global.204
+ __block_literal_global.205
+ __block_literal_global.207
+ __block_literal_global.208
+ __block_literal_global.209
+ __block_literal_global.211
+ __block_literal_global.212
+ __block_literal_global.214
+ __block_literal_global.217
+ __block_literal_global.220
+ __block_literal_global.222
+ __block_literal_global.223
+ __block_literal_global.225
+ __block_literal_global.228
+ __block_literal_global.230
+ __block_literal_global.232
+ __block_literal_global.235
+ __block_literal_global.236
+ __block_literal_global.239
+ __block_literal_global.242
+ __block_literal_global.245
+ __block_literal_global.250
+ __block_literal_global.252
+ __block_literal_global.254
+ __block_literal_global.257
+ __block_literal_global.261
+ __block_literal_global.263
+ __block_literal_global.266
+ __block_literal_global.27
+ __block_literal_global.30
+ __block_literal_global.58
+ __block_literal_global.59
+ __block_literal_global.71
+ __block_literal_global.74
+ __block_literal_global.79
+ __block_literal_global.82
+ __block_literal_global.88
+ __block_literal_global.90
+ __block_literal_global.94
+ __block_literal_global.97
+ __block_literal_global.99
+ __os_log_debug_impl
+ _objc_msgSend$_activateProgressTimer
+ _objc_msgSend$_assembleWithCompletion:
+ _objc_msgSend$_checkOutWithError:withSummary:
+ _objc_msgSend$_deactivateProgressTimer
+ _objc_msgSend$_handleMulticastPeerCleanUpTimerFired
+ _objc_msgSend$_handleProgressTimerTick
+ _objc_msgSend$_pingThroughMulticast:
+ _objc_msgSend$_splitInputFileIfNeeded:
+ _objc_msgSend$_startMulticastPeerCleanUpTimer
+ _objc_msgSend$_startMulticastUsingInterface:
+ _objc_msgSend$_stopMulticastPeerCleanUpTimer
+ _objc_msgSend$appendBytes:length:
+ _objc_msgSend$appendData:
+ _objc_msgSend$appendFormat:
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$arrayWithObjects:count:
+ _objc_msgSend$assembleWithCompletion:
+ _objc_msgSend$boolValue
+ _objc_msgSend$configuration
+ _objc_msgSend$currentDeviceCapabilities
+ _objc_msgSend$dataWithCapacity:
+ _objc_msgSend$dateByAddingTimeInterval:
+ _objc_msgSend$discoveryInterfaceName
+ _objc_msgSend$doubleValue
+ _objc_msgSend$earlierDate:
+ _objc_msgSend$fileHandle
+ _objc_msgSend$fileHandleForReadingAtPath:
+ _objc_msgSend$fileHandleForWritingAtPath:
+ _objc_msgSend$fileNumber
+ _objc_msgSend$firstObject
+ _objc_msgSend$initWithServiceName:groupAddress:countryCode:channelName:band:bandwidth:rateAdapter:multicastSecurity:publisherDelegate:
+ _objc_msgSend$initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:rateAdapter:multicastKeysBlob:subscriberDelegate:dataCollector:
+ _objc_msgSend$multicastConfiguration
+ _objc_msgSend$nanPublisher:didGenerateSecurityKeys:
+ _objc_msgSend$nanPublisherDidStart:usingInterface:forRetry:
+ _objc_msgSend$objectForKeyedSubscript:
+ _objc_msgSend$rangeValue
+ _objc_msgSend$readDataOfLength:
+ _objc_msgSend$reassembleFileFromParts:toOutputFile:maxBytesToRead:error:
+ _objc_msgSend$serverController:didReceiveMulticastSecurityKeys:
+ _objc_msgSend$setFileHandle:
+ _objc_msgSend$setFileNumber:
+ _objc_msgSend$setKeyBlob:
+ _objc_msgSend$setKeyExchangeOverMedium:
+ _objc_msgSend$setPeerTimeout:
+ _objc_msgSend$setSourceBlockNumber:
+ _objc_msgSend$sourceBlockNumber
+ _objc_msgSend$stringByDeletingPathExtension
+ _objc_msgSend$stringWithString:
+ _objc_msgSend$subarrayWithRange:
+ _objc_msgSend$unsignedLongLongValue
+ _objc_msgSend$valueWithRange:
+ _objc_msgSend$writeData:
+ _os_variant_has_internal_content
+ oalloc.cold.1
- -[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:]
- -[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:].cold.1
- -[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:].cold.2
- -[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:].cold.3
- -[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:].cold.4
- -[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:].cold.5
- -[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:].cold.6
- -[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:].cold.7
- -[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:].cold.8
- -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:]
- -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:].cold.1
- -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:].cold.2
- -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:].cold.3
- -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:].cold.4
- -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:].cold.5
- -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:].cold.6
- -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:].cold.7
- -[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:].cold.8
- -[MIBUNWClientController _activateReceiveTimer]
- -[MIBUNWClientController _activateReceiveTimer].cold.1
- -[MIBUNWClientController _checkOutWithError:]
- -[MIBUNWClientController _checkOutWithError:].cold.1
- -[MIBUNWClientController _checkOutWithError:].cold.2
- -[MIBUNWClientController _checkOutWithError:].cold.3
- -[MIBUNWClientController _checkOutWithError:].cold.4
- -[MIBUNWClientController _createTCPConnectionWithAddr:andPort:]
- -[MIBUNWClientController _createTCPConnectionWithAddr:andPort:].cold.1
- -[MIBUNWClientController _createTCPConnectionWithAddr:andPort:].cold.2
- -[MIBUNWClientController _createTCPConnectionWithAddr:andPort:].cold.3
- -[MIBUNWClientController _handleReceiveTimerTick]
- -[MIBUNWClientController _handleReceiveTimerTick].cold.1
- -[MIBUNWClientController _resetReceiveTimerWithInterval:]
- -[MIBUNWClientController _resetReceiveTimerWithInterval:].cold.1
- -[MIBUNWClientController _resetReceiveTimerWithInterval:].cold.2
- -[MIBUNWClientController _stopMulticast:]
- -[MIBUNWClientController _stopMulticast:].cold.1
- -[MIBUNWClientController checkOutWithError:]
- -[MIBUNWClientController initWithPacketConsumer:hostPort:tcpAddress:tcpPort:groupAddress:groupPort:interfaceName:serviceName:countryCode:channelName:band:bandwidth:enableRateAdapter:controllerDelegate:dataCollector:]
- -[MIBUNWClientController setPingInterval:]
- -[MIBUNWClientController setPingInterval:].cold.1
- -[MIBUNWServerController _startMulticast]
- -[MIBUNWServerController _startMulticast].cold.1
- -[MIBUNWServerController _startMulticast].cold.2
- -[MIBUNWServerController _startMulticast].cold.3
- -[MIBUNWServerController _startMulticast].cold.4
- -[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:interfaceName:serviceName:countryCode:channelName:band:bandwidth:enableRateAdapter:controllerDelegate:]
- -[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:interfaceName:serviceName:countryCode:channelName:band:bandwidth:enableRateAdapter:controllerDelegate:].cold.1
- -[MIBUNWServerController nanPublisherDidStart:forRetry:]
- -[MIBURaptorQPacketConsumer _assemble]
- -[MIBURaptorQPacketConsumer _assemble].cold.1
- -[MIBURaptorQPacketConsumer assemble]
- -[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFile:]
- -[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFile:].cold.1
- GCC_except_table19
- GCC_except_table22
- GCC_except_table31
- GCC_except_table33
- GCC_except_table48
- GCC_except_table51
- GCC_except_table54
- OBJC_IVAR_$_MIBUNWClientController._receiveTimer
- OBJC_IVAR_$_MIBUNWClientController._tcpPingInterval
- OBJC_IVAR_$_MIBUNWClientController._tcpUnicastDevice
- OBJC_IVAR_$_MIBUNWClientController._timerQueue
- OBJC_IVAR_$_MIBUNWServerController._enableRA
- OBJC_IVAR_$_MIBUNWServerController._interfaceName
- OBJC_IVAR_$_MIBURaptorQPacketConsumer._outputFile
- OBJC_IVAR_$_MIBURaptorQPacketProvider._encoderSummary
- OBJC_IVAR_$_MIBURaptorQPacketProvider._inputFile
- __138-[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:]_block_invoke.58
- __138-[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:]_block_invoke.58.cold.1
- __138-[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:]_block_invoke.63
- __138-[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:]_block_invoke.63.cold.1
- __138-[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:]_block_invoke.68
- __138-[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:]_block_invoke.68.cold.1
- __138-[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:]_block_invoke.cold.1
- __154-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:]_block_invoke.58
- __154-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:]_block_invoke.58.cold.1
- __154-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:]_block_invoke.62
- __154-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:]_block_invoke.62.cold.1
- __154-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:]_block_invoke.67
- __154-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:]_block_invoke.67.cold.1
- __154-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:]_block_invoke.cold.1
- __203-[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:interfaceName:serviceName:countryCode:channelName:band:bandwidth:enableRateAdapter:controllerDelegate:]_block_invoke.cold.1
- __35-[MIBUNANPublisher _startPublisher]_block_invoke.79
- __35-[MIBUNANPublisher _startPublisher]_block_invoke.79.cold.1
- __37-[MIBUNANPublisher publisherStarted:]_block_invoke.154
- __38-[MIBURaptorQPacketConsumer _assemble]_block_invoke.cold.1
- __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.12
- __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.12.cold.1
- __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.9
- __39-[MIBURaptorQPacketConsumer _bootstrap]_block_invoke.9.cold.1
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.10
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.12
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.12.cold.1
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.17
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.17.cold.1
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.20
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.20.cold.1
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.23
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.23.cold.1
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.7
- __39-[MIBURaptorQPacketProvider _bootstrap]_block_invoke.7.cold.1
- __41-[MIBUNWClientController _stopMulticast:]_block_invoke.cold.1
- __41-[MIBUNWServerController _startMulticast]_block_invoke.51
- __41-[MIBUNWServerController _startMulticast]_block_invoke.51.cold.1
- __41-[MIBUNWServerController _startMulticast]_block_invoke.54
- __41-[MIBUNWServerController _startMulticast]_block_invoke.54.cold.1
- __41-[MIBUNWServerController _startMulticast]_block_invoke.58
- __41-[MIBUNWServerController _startMulticast]_block_invoke.58.cold.1
- __41-[MIBUNWServerController _startMulticast]_block_invoke.cold.1
- __42-[MIBUNWClientController _disableFirewall]_block_invoke.146
- __42-[MIBUNWClientController _disableFirewall]_block_invoke.146.cold.1
- __42-[MIBUNWClientController setPingInterval:]_block_invoke.cold.1
- __42-[MIBUNWServerController _startNANService]_block_invoke.37
- __42-[MIBUNWServerController _startNANService]_block_invoke.37.cold.1
- __43-[MIBUNWServerController _startTCPListener]_block_invoke.27
- __43-[MIBUNWServerController _startTCPListener]_block_invoke.27.cold.1
- __43-[MIBUNWServerController _startTCPListener]_block_invoke.31
- __43-[MIBUNWServerController _startTCPListener]_block_invoke.31.cold.1
- __44-[MIBUNANPublisher _stopPublisherForReason:]_block_invoke.85
- __44-[MIBUNANPublisher _stopPublisherForReason:]_block_invoke.85.cold.1
- __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.138
- __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.138.cold.1
- __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.141
- __45-[MIBUNWClientController _checkOutWithError:]_block_invoke.46
- __45-[MIBUNWClientController _checkOutWithError:]_block_invoke.46.cold.1
- __45-[MIBUNWClientController _checkOutWithError:]_block_invoke.cold.1
- __45-[MIBUNWClientController _checkOutWithError:]_block_invoke_2.cold.1
- __45-[MIBUNWServerDevice _handleIncomingMessage:]_block_invoke.39
- __45-[MIBUNWServerDevice _handleIncomingMessage:]_block_invoke.39.cold.1
- __46-[MIBUNWServerController _setupFileSenderLoop]_block_invoke.65
- __47-[MIBUNWClientController _activateReceiveTimer]_block_invoke.cold.1
- __47-[MIBUNWClientController pingThroughMulticast:]_block_invoke.94
- __47-[MIBUNWClientController pingThroughMulticast:]_block_invoke.94.cold.1
- __47-[MIBUNWClientController pingThroughMulticast:]_block_invoke.94.cold.2
- __47-[MIBUNWClientController pingThroughMulticast:]_block_invoke_2.cold.1
- __49-[MIBUNWClientController _handleReceiveTimerTick]_block_invoke.cold.1
- __49-[MIBUNWServerController _tearDownFileSenderLoop]_block_invoke.68
- __49-[MIBUNWServerController _tearDownFileSenderLoop]_block_invoke.68.cold.1
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.145
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.145.cold.1
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.148
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.148.cold.1
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.148.cold.2
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.152
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.152.cold.1
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.157
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.157.cold.1
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke_2.149
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke_2.149.cold.1
- __49-[MIBUNWServerController clientDeviceDidConnect:]_block_invoke.129
- __49-[MIBUNWServerController clientDeviceDidConnect:]_block_invoke.129.cold.1
- __49-[MIBUNWServerController clientListenerDidStart:]_block_invoke.114
- __49-[MIBUNWServerController clientListenerDidStart:]_block_invoke.114.cold.1
- __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.127
- __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.127.cold.1
- __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.127.cold.2
- __51-[MIBUNANPublisher publisher:terminatedWithReason:]_block_invoke.165
- __51-[MIBUNWClientController _updateControllerProgress]_block_invoke.78
- __51-[MIBUNWClientController _updateControllerProgress]_block_invoke.78.cold.1
- __51-[MIBUNWClientController _updateControllerProgress]_block_invoke.81
- __51-[MIBUNWClientController _updateControllerProgress]_block_invoke.81.cold.1
- __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.134
- __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.134.cold.1
- __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.137
- __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.137.cold.1
- __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke.137.cold.2
- __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke_2.138
- __52-[MIBUNWServerController clientDeviceDidDisconnect:]_block_invoke_2.138.cold.1
- __53-[MIBUNANPublisher publisher:failedToStartWithError:]_block_invoke.157
- __54-[MIBUNWServerController _calculateEffectiveBandwidth]_block_invoke.73
- __54-[MIBUNWServerController _calculateEffectiveBandwidth]_block_invoke.73.cold.1
- __54-[MIBUNWServerController _sendPackets:withCompletion:]_block_invoke.108
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.144
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.144.cold.1
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.144.cold.2
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke_2.145
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke_2.145.cold.1
- __56-[MIBURaptorQPacketConsumer _assembleUsingSummaryReport]_block_invoke.29
- __56-[MIBURaptorQPacketConsumer _assembleUsingSummaryReport]_block_invoke.29.cold.1
- __56-[MIBURaptorQPacketConsumer _assembleUsingSummaryReport]_block_invoke.32
- __56-[MIBURaptorQPacketConsumer _assembleUsingSummaryReport]_block_invoke.32.cold.1
- __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.22
- __56-[MIBURaptorQPacketConsumer _consumePacket:arrivalTime:]_block_invoke.22.cold.1
- __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.120
- __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.120.cold.1
- __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.120.cold.2
- __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.123
- __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.123.cold.1
- __57-[MIBUNWClientController _handlePacketConsumerCompletion]_block_invoke.126
- __57-[MIBUNWClientController _resetReceiveTimerWithInterval:]_block_invoke.71
- __57-[MIBUNWClientController _resetReceiveTimerWithInterval:]_block_invoke.71.cold.1
- __57-[MIBUNWClientController _resetReceiveTimerWithInterval:]_block_invoke.74
- __57-[MIBUNWClientController _resetReceiveTimerWithInterval:]_block_invoke.cold.1
- __58-[MIBUNWServerController clientListenerDidStop:withError:]_block_invoke.119
- __58-[MIBUNWServerController clientListenerDidStop:withError:]_block_invoke.119.cold.1
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.189
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.189.cold.1
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.189.cold.2
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.189.cold.3
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.192
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.192.cold.1
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.195
- __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.30
- __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.30.cold.1
- __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.33
- __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.33.cold.1
- __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.36
- __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.36.cold.1
- __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.39
- __61-[MIBURaptorQPacketProvider _provideOnePacketWithCompletion:]_block_invoke.39.cold.1
- __63-[MIBUNWClientController _createTCPConnectionWithAddr:andPort:]_block_invoke.140
- __63-[MIBUNWClientController _createTCPConnectionWithAddr:andPort:]_block_invoke.140.cold.1
- __63-[MIBUNWClientController _createTCPConnectionWithAddr:andPort:]_block_invoke.cold.1
- __64-[MIBUNWClientController _createNANTCPConnectionUsingInterface:]_block_invoke.133
- __64-[MIBUNWClientController _createNANTCPConnectionUsingInterface:]_block_invoke.133.cold.1
- __64-[MIBUNWClientController _startMulticastReceiverUsingInterface:]_block_invoke.62
- __64-[MIBUNWClientController _startMulticastReceiverUsingInterface:]_block_invoke.62.cold.1
- __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.93
- __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.93.cold.1
- __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.99
- __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.99.cold.1
- __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.99.cold.2
- __67-[MIBUNWServerController clientListener:didReceiveNewClientDevice:]_block_invoke.124
- __67-[MIBUNWServerController clientListener:didReceiveNewClientDevice:]_block_invoke.124.cold.1
- __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.110
- __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.110.cold.1
- __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.116
- __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.116.cold.1
- __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.116.cold.2
- __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.164
- __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.164.cold.1
- __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.168
- __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.168.cold.1
- __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke_2.165
- __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke_2.165.cold.1
- __72-[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFile:]_block_invoke.cold.1
- __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.100
- __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.100.cold.1
- __73-[MIBUNWServerController _handleFetchCompletionWithResult:atEOF:packets:]_block_invoke.96
- __74-[MIBUNWServerController _adjustBatchSizeWithPacketDroppedInLastInterval:]_block_invoke.85
- __74-[MIBUNWServerController _adjustBatchSizeWithPacketDroppedInLastInterval:]_block_invoke.85.cold.1
- __75-[MIBUNANPublisher publisher:receivedDataBlobForMulticastSession:fromPeer:]_block_invoke.200
- __75-[MIBURaptorQPacketProvider _providePacketsOfCount:withCompletion:inQueue:]_block_invoke.27
- __79-[MIBURaptorQPacketConsumer consumePackets:arrivalTime:withCompletion:inQueue:]_block_invoke.4
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.173
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.173.cold.1
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.173.cold.2
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.173.cold.3
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.176
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.176.cold.1
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.181
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.185
- ___138-[MIBUNANPublisher initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:]_block_invoke
- ___154-[MIBUNANSubscriber initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:]_block_invoke
- ___203-[MIBUNWServerController initWithPacketProvider:hostAddress:hostPort:nanPort:groupAddress:groupPort:interfaceName:serviceName:countryCode:channelName:band:bandwidth:enableRateAdapter:controllerDelegate:]_block_invoke
- ___37-[MIBURaptorQPacketConsumer assemble]_block_invoke
- ___38-[MIBURaptorQPacketConsumer _assemble]_block_invoke
- ___41-[MIBUNWClientController _stopMulticast:]_block_invoke
- ___41-[MIBUNWServerController _startMulticast]_block_invoke
- ___42-[MIBUNWClientController setPingInterval:]_block_invoke
- ___44-[MIBUNWClientController checkOutWithError:]_block_invoke
- ___45-[MIBUNWClientController _checkOutWithError:]_block_invoke
- ___45-[MIBUNWClientController _checkOutWithError:]_block_invoke_2
- ___47-[MIBUNWClientController _activateReceiveTimer]_block_invoke
- ___47-[MIBUNWClientController pingThroughMulticast:]_block_invoke_2
- ___49-[MIBUNWClientController _handleReceiveTimerTick]_block_invoke
- ___56-[MIBUNWServerController nanPublisherDidStart:forRetry:]_block_invoke
- ___57-[MIBUNWClientController _resetReceiveTimerWithInterval:]_block_invoke
- ___63-[MIBUNWClientController _createTCPConnectionWithAddr:andPort:]_block_invoke
- ___72-[MIBURaptorQPacketProvider initWithPayloadSize:repairFactor:inputFile:]_block_invoke
- ___block_descriptor_48_e8_32s40s_e17_v16?0"NSTimer"8l
- __block_literal_global.112
- __block_literal_global.118
- __block_literal_global.121
- __block_literal_global.122
- __block_literal_global.129
- __block_literal_global.135
- __block_literal_global.140
- __block_literal_global.143
- __block_literal_global.153
- __block_literal_global.156
- __block_literal_global.164
- __block_literal_global.167
- __block_literal_global.172
- __block_literal_global.194
- __block_literal_global.75
- _dispatch_get_global_queue
- _objc_msgSend$_activateReceiveTimer
- _objc_msgSend$_assemble
- _objc_msgSend$_checkOutWithError:
- _objc_msgSend$_createTCPConnectionWithAddr:andPort:
- _objc_msgSend$_handleReceiveTimerTick
- _objc_msgSend$_resetReceiveTimerWithInterval:
- _objc_msgSend$_startMulticast
- _objc_msgSend$_stopMulticast:
- _objc_msgSend$assemble
- _objc_msgSend$checkOutWithError:withSummary:
- _objc_msgSend$devicePingPayload
- _objc_msgSend$initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:publisherDelegate:
- _objc_msgSend$initWithServiceName:groupAddress:groupPort:countryCode:channelName:band:bandwidth:enableRateAdapter:subscriberDelegate:dataCollector:
- _objc_msgSend$nanPublisherDidStart:forRetry:
- _objc_msgSend$pingThroughMulticast:
- _objc_msgSend$pingWithPayload:
- _objc_msgSend$summaryReport
- _objc_retainAutoreleaseReturnValue

```
