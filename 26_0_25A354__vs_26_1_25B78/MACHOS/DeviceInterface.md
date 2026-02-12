## DeviceInterface

> `/System/Library/Templates/Data/Library/Apple/System/Library/PrivateFrameworks/DeviceInterface.framework/Versions/A/DeviceInterface`

```diff

-228.0.5.0.0
-  __TEXT.__text: 0x74128
+228.40.11.0.0
+  __TEXT.__text: 0x74694
   __TEXT.__auth_stubs: 0x690
-  __TEXT.__objc_methlist: 0x5c04
+  __TEXT.__objc_methlist: 0x5e3c
   __TEXT.__const: 0x64
-  __TEXT.__cstring: 0x8c8e
-  __TEXT.__gcc_except_tab: 0x460
-  __TEXT.__unwind_info: 0x1138
+  __TEXT.__cstring: 0x7b47
+  __TEXT.__gcc_except_tab: 0x4e4
+  __TEXT.__unwind_info: 0x1120
   __TEXT.__eh_frame: 0xfc
-  __TEXT.__objc_classname: 0xd34
-  __TEXT.__objc_methname: 0xd0cd
-  __TEXT.__objc_methtype: 0x5a27
-  __TEXT.__objc_stubs: 0x64a0
+  __TEXT.__objc_classname: 0xe24
+  __TEXT.__objc_methname: 0xcff3
+  __TEXT.__objc_methtype: 0x56f4
+  __TEXT.__objc_stubs: 0x6480
   __DATA_CONST.__got: 0x50
   __DATA_CONST.__const: 0x60
-  __DATA_CONST.__objc_classlist: 0x2d8
-  __DATA_CONST.__objc_catlist: 0x8
-  __DATA_CONST.__objc_protolist: 0x58
+  __DATA_CONST.__objc_classlist: 0x320
+  __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2328
+  __DATA_CONST.__objc_selrefs: 0x22d0
   __AUTH_CONST.__auth_got: 0x358
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x7c0
-  __AUTH_CONST.__cfstring: 0x600
-  __AUTH_CONST.__objc_const: 0xc268
-  __AUTH.__objc_data: 0x1c70
-  __AUTH.__data: 0x500
+  __AUTH_CONST.__const: 0x870
+  __AUTH_CONST.__cfstring: 0x660
+  __AUTH_CONST.__objc_const: 0xcc60
+  __AUTH.__objc_data: 0x1f40
+  __AUTH.__data: 0x510
   __DATA.__objc_protorefs: 0x20
-  __DATA.__objc_classrefs: 0x378
-  __DATA.__objc_superrefs: 0x2c8
-  __DATA.__objc_ivar: 0xa54
-  __DATA.__data: 0x4b0
-  __DATA.__bss: 0x40
+  __DATA.__objc_classrefs: 0x3b0
+  __DATA.__objc_superrefs: 0x310
+  __DATA.__objc_ivar: 0xa98
+  __DATA.__data: 0x510
+  __DATA.__bss: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpcap.A.dylib
-  UUID: 1B84E654-06B2-348F-9884-C74BD1A1F48C
-  Functions: 2455
-  Symbols:   4918
+  UUID: 7046BDC4-3615-3E21-8A12-4DF99AE141E2
+  Functions: 2505
+  Symbols:   5059
   CStrings:  0
 
Symbols:
+ +[RSMChannelState channelTypeFromConfigDoorbell:]
+ +[RSMChannelState deviceToHostBufferLengthFromConfigDoorbell:bufferLength:]
+ +[RSMChannelState headOffsetFromOffsetDoorbell:bufferLength:headOffset:]
+ +[RSMChannelState hostToDeviceBufferLengthFromConfigDoorbell:bufferLength:]
+ +[RSMChannelState oppositeTailOffsetFromOffsetDoorbell:bufferLength:oppositeTailOffset:]
+ +[RSMChannelState wraparoundSupportedFromConfigDoorbell:]
+ -[AppleRSMChannelQueue .cxx_destruct]
+ -[AppleRSMChannelQueue bufferAvailable]
+ -[AppleRSMChannelQueue bufferData:]
+ -[AppleRSMChannelQueue bufferSize]
+ -[AppleRSMChannelQueue bufferType]
+ -[AppleRSMChannelQueue buffer]
+ -[AppleRSMChannelQueue callback]
+ -[AppleRSMChannelQueue channelService]
+ -[AppleRSMChannelQueue consumerIndex]
+ -[AppleRSMChannelQueue dispatchSource]
+ -[AppleRSMChannelQueue eventQueueType]
+ -[AppleRSMChannelQueue eventQueue]
+ -[AppleRSMChannelQueue initWithChannelService:bufferType:eventQueueType:portType:]
+ -[AppleRSMChannelQueue notificationPort]
+ -[AppleRSMChannelQueue performCleanup]
+ -[AppleRSMChannelQueue portType]
+ -[AppleRSMChannelQueue processEvent:]
+ -[AppleRSMChannelQueue processEventQueue]
+ -[AppleRSMChannelQueue producerIndex]
+ -[AppleRSMChannelQueue setCallback:]
+ -[AppleRSMChannelQueue setConsumerIndex:]
+ -[AppleRSMChannelQueue setProducerIndex:]
+ -[AppleRSMChannelQueue startNotificationsWithCallbackBlock:]
+ -[AppleRSMChannelQueue stopNotifications]
+ -[AppleRSMChannelReceiveQueue commitData:]
+ -[AppleRSMChannelReceiveQueue completeCommandProducerIndex]
+ -[AppleRSMChannelReceiveQueue copyDataFromBuffer:length:]
+ -[AppleRSMChannelReceiveQueue initWithChannelService:]
+ -[AppleRSMChannelReceiveQueue partialCommandBytesCommitted]
+ -[AppleRSMChannelReceiveQueue partialCommandBytesRemaining]
+ -[AppleRSMChannelReceiveQueue processEvent:]
+ -[AppleRSMChannelReceiveQueue setCompleteCommandProducerIndex:]
+ -[AppleRSMChannelReceiveQueue setPartialCommandBytesCommitted:]
+ -[AppleRSMChannelReceiveQueue setPartialCommandBytesRemaining:]
+ -[AppleRSMChannelService .cxx_destruct]
+ -[AppleRSMChannelService channelID]
+ -[AppleRSMChannelService dealloc]
+ -[AppleRSMChannelService initWithService:queue:]
+ -[AppleRSMChannelService interfaceID]
+ -[AppleRSMChannelService mapBufferType:address:size:]
+ -[AppleRSMChannelService publishChannel]
+ -[AppleRSMChannelService queue]
+ -[AppleRSMChannelService serviceConnection]
+ -[AppleRSMChannelService service]
+ -[AppleRSMChannelService setNotificationPort:type:]
+ -[AppleRSMChannelService setServiceConnection:]
+ -[AppleRSMChannelService unmapBufferType:address:]
+ -[AppleRSMChannelService updateRXProducerIndex:]
+ -[AppleRSMChannelService updateTXConsumerIndex:]
+ -[AppleRSMChannelTransmitQueue commitData:commandBytes:]
+ -[AppleRSMChannelTransmitQueue completeCommandConsumerIndex]
+ -[AppleRSMChannelTransmitQueue copyDataToBuffer:length:]
+ -[AppleRSMChannelTransmitQueue initWithChannelService:]
+ -[AppleRSMChannelTransmitQueue partialCommandBytesCommitted]
+ -[AppleRSMChannelTransmitQueue partialCommandBytesRemaining]
+ -[AppleRSMChannelTransmitQueue processEvent:]
+ -[AppleRSMChannelTransmitQueue setCompleteCommandConsumerIndex:]
+ -[AppleRSMChannelTransmitQueue setPartialCommandBytesCommitted:]
+ -[AppleRSMChannelTransmitQueue setPartialCommandBytesRemaining:]
+ -[DockChannelInterfaceKISPAM applyPPMDockChannelWorkaround:]
+ -[RSMChannelBuffer available]
+ -[RSMChannelBuffer baseAddress]
+ -[RSMChannelBuffer headOffset]
+ -[RSMChannelBuffer initWithBaseAddress:length:wraparoundSupported:headOffset:tailOffset:]
+ -[RSMChannelBuffer length]
+ -[RSMChannelBuffer setHeadOffset:]
+ -[RSMChannelBuffer setTailOffset:]
+ -[RSMChannelBuffer tailOffset]
+ -[RSMChannelBuffer wraparoundSupported]
+ -[RSMChannelDeviceToHostBuffer advanceTail:]
+ -[RSMChannelDeviceToHostBuffer tailAddressForOffset:]
+ -[RSMChannelHostToDeviceBuffer advanceCompleteCommandHead:]
+ -[RSMChannelHostToDeviceBuffer advanceHead:]
+ -[RSMChannelHostToDeviceBuffer completeCommandHeadOffset]
+ -[RSMChannelHostToDeviceBuffer headAddress]
+ -[RSMChannelHostToDeviceBuffer initWithBaseAddress:length:wraparoundSupported:headOffset:tailOffset:]
+ -[RSMChannelInterfaceListenerRSM handleRSMProtocolChangeOnInterface:protocol:majorVersion:minorVersion:token:doorbells:doorbellCount:]
+ -[RSMChannelInterfaceRSM createSystemInterfaceForChannel:]
+ -[RSMChannelInterfaceRSM doorbellsUpdated]
+ -[RSMChannelInterfaceRSM doorbells]
+ -[RSMChannelInterfaceRSM handleCommandCompletion:data:length:]
+ -[RSMChannelInterfaceRSM handleCommandResponse:data:length:]
+ -[RSMChannelInterfaceRSM handleDoorbellUpdate:doorbellCount:]
+ -[RSMChannelInterfaceRSM handleSystemInterfaceAdded:]
+ -[RSMChannelInterfaceRSM handleSystemInterfaceDataAvailable:]
+ -[RSMChannelInterfaceRSM handleSystemInterfaceRemoved:]
+ -[RSMChannelInterfaceRSM handleSystemInterfaceSpaceAvailable:]
+ -[RSMChannelInterfaceRSM initWithRSMInterfaceID:rsmManager:systemInterfaceManager:systemInterfaceController:queue:protocolToken:doorbells:doorbellCount:majorVersion:]
+ -[RSMChannelInterfaceRSM interfaceID]
+ -[RSMChannelInterfaceRSM processDoorbells:]
+ -[RSMChannelInterfaceRSM protocolImplementation]
+ -[RSMChannelInterfaceRSM queue]
+ -[RSMChannelInterfaceRSM readCommandsForChannel:]
+ -[RSMChannelInterfaceRSM rsmInterfaceClient]
+ -[RSMChannelInterfaceRSM rsmInterface]
+ -[RSMChannelInterfaceRSM runWorkloop]
+ -[RSMChannelInterfaceRSM sendCommandsForChannel:]
+ -[RSMChannelInterfaceRSM setDoorbellsUpdated:]
+ -[RSMChannelInterfaceRSM setRsmInterface:]
+ -[RSMChannelInterfaceRSM setRsmInterfaceClient:]
+ -[RSMChannelInterfaceRSM setSystemInterfaceManagerClient:]
+ -[RSMChannelInterfaceRSM syncReceivedCommandsForChannel:]
+ -[RSMChannelInterfaceRSM systemInterfaceController]
+ -[RSMChannelInterfaceRSM systemInterfaceManagerClient]
+ -[RSMChannelInterfaceRSM systemInterfaceManager]
+ -[RSMChannelInterfaceRSM teardownSystemInterfaceForChannel:]
+ -[RSMChannelInterfaceStatus initWithRSMChannelInterface:majorVersion:minorVersion:]
+ -[RSMChannelInterfaceStatus interface]
+ -[RSMChannelInterfaceStatus majorVersion]
+ -[RSMChannelInterfaceStatus minorVersion]
+ -[RSMChannelProtocolShimRSM cleanupClient:]
+ -[RSMChannelProtocolShimRSM createClientWithDescription:]
+ -[RSMChannelProtocolShimRSM getID:]
+ -[RSMChannelProtocolShimRSM handleCommandCompletion:data:length:]
+ -[RSMChannelProtocolShimRSM handleCommandResponse:data:length:]
+ -[RSMChannelProtocolShimRSM hostMajorVersion]
+ -[RSMChannelProtocolShimRSM hostMinorVersion]
+ -[RSMChannelProtocolShimRSM initWithRSMInterfaceID:rsmManager:protocolToken:hostMajorVersion:hostMinorVersion:]
+ -[RSMChannelProtocolShimRSM interfaceID]
+ -[RSMChannelProtocolShimRSM performCleanup]
+ -[RSMChannelProtocolShimRSM protocolToken]
+ -[RSMChannelProtocolShimRSM rsmInterfaceClient]
+ -[RSMChannelProtocolShimRSM rsmInterface]
+ -[RSMChannelProtocolShimRSM rsmManagerClient]
+ -[RSMChannelProtocolShimRSM rsmManager]
+ -[RSMChannelProtocolShimRSM setRsmInterface:]
+ -[RSMChannelProtocolShimRSM setRsmInterfaceClient:]
+ -[RSMChannelProtocolShimRSM setRsmManagerClient:]
+ -[RSMChannelProtocolShimRSM startWithCompletion:]
+ -[RSMChannelProtocolShimRSM stopWithCompletion:]
+ -[RSMChannelProtocolV1 channelCount]
+ -[RSMChannelProtocolV1 configDoorbellForChannel:]
+ -[RSMChannelProtocolV1 d2hBufferBaseAddressDoorbellForChannel:]
+ -[RSMChannelProtocolV1 d2hBufferOffsetDoorbellForChannel:]
+ -[RSMChannelProtocolV1 errorReportString]
+ -[RSMChannelProtocolV1 h2dBufferBaseAddressDoorbellForChannel:]
+ -[RSMChannelProtocolV1 h2dBufferOffsetDoorbellForChannel:]
+ -[RSMChannelProtocolV1 init]
+ -[RSMChannelProtocolV1 setValidatedDoorbellCount:]
+ -[RSMChannelProtocolV1 validateDoorbells:doorbellCount:]
+ -[RSMChannelProtocolV1 validatedDoorbellCount]
+ -[RSMChannelProtocolV2 channelCount]
+ -[RSMChannelProtocolV2 configDoorbellForChannel:]
+ -[RSMChannelProtocolV2 d2hBufferBaseAddressDoorbellForChannel:]
+ -[RSMChannelProtocolV2 d2hBufferOffsetDoorbellForChannel:]
+ -[RSMChannelProtocolV2 errorReportString]
+ -[RSMChannelProtocolV2 failedSequenceNumberIncrement]
+ -[RSMChannelProtocolV2 failedSequenceNumberMatch]
+ -[RSMChannelProtocolV2 h2dBufferBaseAddressDoorbellForChannel:]
+ -[RSMChannelProtocolV2 h2dBufferOffsetDoorbellForChannel:]
+ -[RSMChannelProtocolV2 init]
+ -[RSMChannelProtocolV2 previousSequenceNumber]
+ -[RSMChannelProtocolV2 setFailedSequenceNumberIncrement:]
+ -[RSMChannelProtocolV2 setFailedSequenceNumberMatch:]
+ -[RSMChannelProtocolV2 setPreviousSequenceNumber:]
+ -[RSMChannelProtocolV2 setValidatedDoorbellCount:]
+ -[RSMChannelProtocolV2 validateDoorbells:doorbellCount:]
+ -[RSMChannelProtocolV2 validatedDoorbellCount]
+ -[RSMChannelState .cxx_destruct]
+ -[RSMChannelState channelConfig]
+ -[RSMChannelState channelID]
+ -[RSMChannelState channelType]
+ -[RSMChannelState deviceToHostBuffer]
+ -[RSMChannelState getReadInfoForIncrementalOffset:readOffset:readLength:]
+ -[RSMChannelState getWriteInfoForAvailableBytes:writeLength:wraparoundWriteLength:]
+ -[RSMChannelState hostToDeviceBuffer]
+ -[RSMChannelState initWithChannelID:channelConfig:d2hBufferBaseAddress:h2dBufferBaseAddress:d2hBufferOffset:h2dBufferOffset:]
+ -[RSMChannelState makeHostToDeviceBufferOffsetDoorbell]
+ -[RSMChannelStatus .cxx_destruct]
+ -[RSMChannelStatus deviceToHostBufferLastTailUpdate]
+ -[RSMChannelStatus deviceToHostHeadPointerIsValid:]
+ -[RSMChannelStatus hostToDeviceOppositeTailNeedsUpdate]
+ -[RSMChannelStatus initWithChannelID:channelConfig:d2hBufferBaseAddress:h2dBufferBaseAddress:d2hBufferOffset:h2dBufferOffset:locationID:interfaceID:]
+ -[RSMChannelStatus newHostToDeviceBufferOffsetDoorbellValue]
+ -[RSMChannelStatus pendingReadsLength]
+ -[RSMChannelStatus pendingReads]
+ -[RSMChannelStatus pendingWrites]
+ -[RSMChannelStatus previousDeviceToHostHeadPointerOffset]
+ -[RSMChannelStatus processD2HOffset:]
+ -[RSMChannelStatus setPendingReads:]
+ -[RSMChannelStatus setPendingReadsLength:]
+ -[RSMChannelStatus setPendingWrites:]
+ -[RSMChannelStatus setPreviousDeviceToHostHeadPointerOffset:]
+ -[RSMChannelStatus setSystemInterface:]
+ -[RSMChannelStatus state]
+ -[RSMChannelStatus systemInterfaceUID]
+ -[RSMChannelStatus systemInterface]
+ -[RSMChannelStatus updateHostToDeviceOppositeTailFromDoorbellValue:]
+ -[RSMChannelSystemInterfaceAppleRSMChannel channelService]
+ -[RSMChannelSystemInterfaceAppleRSMChannel clients]
+ -[RSMChannelSystemInterfaceAppleRSMChannel initWithService:queue:]
+ -[RSMChannelSystemInterfaceAppleRSMChannel publishChannel]
+ -[RSMChannelSystemInterfaceAppleRSMChannel registerClient:]
+ -[RSMChannelSystemInterfaceAppleRSMChannel rxCommitData:]
+ -[RSMChannelSystemInterfaceAppleRSMChannel rxCopyDataFromBuffer:length:]
+ -[RSMChannelSystemInterfaceAppleRSMChannel rxQueue]
+ -[RSMChannelSystemInterfaceAppleRSMChannel txCommitData:commandBytes:]
+ -[RSMChannelSystemInterfaceAppleRSMChannel txCopyDataToBuffer:length:]
+ -[RSMChannelSystemInterfaceAppleRSMChannel txDataAvailable:]
+ -[RSMChannelSystemInterfaceAppleRSMChannel txQueue]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient channelID:]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient context]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient publishChannel]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient registerCallbacks:]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient rxCommitData:]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient rxCopyDataFromBuffer:length:]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient setContext:]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient txCommitData:commandBytes:]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient txCopyDataToBuffer:length:]
+ -[RSMChannelSystemInterfaceAppleRSMChannelClient txDataAvailable:]
+ -[RSMChannelSystemInterfaceListenerAppleRSMChannel deviceQueue]
+ -[RSMChannelSystemInterfaceListenerAppleRSMChannel initWithDeviceQueue:]
+ -[RSMChannelSystemInterfaceWrapper .cxx_destruct]
+ -[RSMChannelSystemInterfaceWrapper channelID]
+ -[RSMChannelSystemInterfaceWrapper dealloc]
+ -[RSMChannelSystemInterfaceWrapper initWithInterfaceID:managerClient:]
+ -[RSMChannelSystemInterfaceWrapper interfaceID]
+ -[RSMChannelSystemInterfaceWrapper managerClient]
+ -[RSMChannelSystemInterfaceWrapper owner]
+ -[RSMChannelSystemInterfaceWrapper performCleanup]
+ -[RSMChannelSystemInterfaceWrapper publishChannel]
+ -[RSMChannelSystemInterfaceWrapper registerCallbacks:]
+ -[RSMChannelSystemInterfaceWrapper rxCommitData:]
+ -[RSMChannelSystemInterfaceWrapper rxCopyDataFromBuffer:bufferLength:]
+ -[RSMChannelSystemInterfaceWrapper rxSpaceAvailable]
+ -[RSMChannelSystemInterfaceWrapper setSystemInterface:]
+ -[RSMChannelSystemInterfaceWrapper setSystemInterfaceClient:]
+ -[RSMChannelSystemInterfaceWrapper systemInterfaceClient]
+ -[RSMChannelSystemInterfaceWrapper systemInterface]
+ -[RSMChannelSystemInterfaceWrapper txCommitData:completedCommandBytes:]
+ -[RSMChannelSystemInterfaceWrapper txCopyDataToBuffer:bufferLength:]
+ -[RSMChannelSystemInterfaceWrapper txDataAvailable]
+ -[RSMInterfaceKIS currentDoorbellCount]
+ -[RSMInterfaceKIS currentProtocolMajorVersion]
+ -[RSMInterfaceKIS currentProtocolMinorVersion]
+ -[RSMInterfaceKIS getProtocol:majorVersion:minorVersion:token:doorbells:doorbellCount:]
+ -[RSMInterfaceKIS setCurrentDoorbellCount:]
+ -[RSMInterfaceKIS setCurrentProtocolMajorVersion:]
+ -[RSMInterfaceKIS setCurrentProtocolMinorVersion:]
+ -[RSMInterfaceKISClient getProtocol:majorVersion:minorVersion:token:doorbells:doorbellCount:]
+ -[RSMInterfaceWrapper getProtocol:majorVersion:minorVersion:token:doorbells:doorbellCount:]
+ -[TADFUInterfaceListenerRSM handleRSMProtocolChangeOnInterface:protocol:majorVersion:minorVersion:token:doorbells:doorbellCount:]
+ -[TADFUInterfaceRSM initWithRSMInterfaceID:rsmManager:protocolToken:doorbells:doorbellCount:]
+ GCC_except_table47
+ GCC_except_table60
+ GCC_except_table73
+ GCC_except_table85
+ OBJC_IVAR_$_AppleRSMChannelQueue._buffer
+ OBJC_IVAR_$_AppleRSMChannelQueue._bufferSize
+ OBJC_IVAR_$_AppleRSMChannelQueue._bufferType
+ OBJC_IVAR_$_AppleRSMChannelQueue._callback
+ OBJC_IVAR_$_AppleRSMChannelQueue._channelService
+ OBJC_IVAR_$_AppleRSMChannelQueue._consumerIndex
+ OBJC_IVAR_$_AppleRSMChannelQueue._dispatchSource
+ OBJC_IVAR_$_AppleRSMChannelQueue._eventQueue
+ OBJC_IVAR_$_AppleRSMChannelQueue._eventQueueType
+ OBJC_IVAR_$_AppleRSMChannelQueue._notificationPort
+ OBJC_IVAR_$_AppleRSMChannelQueue._portType
+ OBJC_IVAR_$_AppleRSMChannelQueue._producerIndex
+ OBJC_IVAR_$_AppleRSMChannelReceiveQueue._completeCommandProducerIndex
+ OBJC_IVAR_$_AppleRSMChannelReceiveQueue._partialCommandBytesCommitted
+ OBJC_IVAR_$_AppleRSMChannelReceiveQueue._partialCommandBytesRemaining
+ OBJC_IVAR_$_AppleRSMChannelService._channelID
+ OBJC_IVAR_$_AppleRSMChannelService._interfaceID
+ OBJC_IVAR_$_AppleRSMChannelService._queue
+ OBJC_IVAR_$_AppleRSMChannelService._service
+ OBJC_IVAR_$_AppleRSMChannelService._serviceConnection
+ OBJC_IVAR_$_AppleRSMChannelTransmitQueue._completeCommandConsumerIndex
+ OBJC_IVAR_$_AppleRSMChannelTransmitQueue._partialCommandBytesCommitted
+ OBJC_IVAR_$_AppleRSMChannelTransmitQueue._partialCommandBytesRemaining
+ OBJC_IVAR_$_RSMChannelBuffer._baseAddress
+ OBJC_IVAR_$_RSMChannelBuffer._headOffset
+ OBJC_IVAR_$_RSMChannelBuffer._length
+ OBJC_IVAR_$_RSMChannelBuffer._tailOffset
+ OBJC_IVAR_$_RSMChannelBuffer._wraparoundSupported
+ OBJC_IVAR_$_RSMChannelHostToDeviceBuffer._completeCommandHeadOffset
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._doorbells
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._doorbellsUpdated
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._interfaceID
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._protocolImplementation
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._queue
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._rsmInterface
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._rsmInterfaceClient
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._systemInterfaceController
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._systemInterfaceManager
+ OBJC_IVAR_$_RSMChannelInterfaceRSM._systemInterfaceManagerClient
+ OBJC_IVAR_$_RSMChannelInterfaceStatus._interface
+ OBJC_IVAR_$_RSMChannelInterfaceStatus._majorVersion
+ OBJC_IVAR_$_RSMChannelInterfaceStatus._minorVersion
+ OBJC_IVAR_$_RSMChannelProtocolShimRSM._hostMajorVersion
+ OBJC_IVAR_$_RSMChannelProtocolShimRSM._hostMinorVersion
+ OBJC_IVAR_$_RSMChannelProtocolShimRSM._interfaceID
+ OBJC_IVAR_$_RSMChannelProtocolShimRSM._protocolToken
+ OBJC_IVAR_$_RSMChannelProtocolShimRSM._rsmInterface
+ OBJC_IVAR_$_RSMChannelProtocolShimRSM._rsmInterfaceClient
+ OBJC_IVAR_$_RSMChannelProtocolShimRSM._rsmManager
+ OBJC_IVAR_$_RSMChannelProtocolShimRSM._rsmManagerClient
+ OBJC_IVAR_$_RSMChannelProtocolV1._validatedDoorbellCount
+ OBJC_IVAR_$_RSMChannelProtocolV1.channelCount
+ OBJC_IVAR_$_RSMChannelProtocolV2._failedSequenceNumberIncrement
+ OBJC_IVAR_$_RSMChannelProtocolV2._failedSequenceNumberMatch
+ OBJC_IVAR_$_RSMChannelProtocolV2._previousSequenceNumber
+ OBJC_IVAR_$_RSMChannelProtocolV2._validatedDoorbellCount
+ OBJC_IVAR_$_RSMChannelProtocolV2.channelCount
+ OBJC_IVAR_$_RSMChannelState._channelConfig
+ OBJC_IVAR_$_RSMChannelState._channelID
+ OBJC_IVAR_$_RSMChannelState._channelType
+ OBJC_IVAR_$_RSMChannelState._deviceToHostBuffer
+ OBJC_IVAR_$_RSMChannelState._hostToDeviceBuffer
+ OBJC_IVAR_$_RSMChannelStatus._deviceToHostBufferLastTailUpdate
+ OBJC_IVAR_$_RSMChannelStatus._pendingReads
+ OBJC_IVAR_$_RSMChannelStatus._pendingReadsLength
+ OBJC_IVAR_$_RSMChannelStatus._pendingWrites
+ OBJC_IVAR_$_RSMChannelStatus._previousDeviceToHostHeadPointerOffset
+ OBJC_IVAR_$_RSMChannelStatus._state
+ OBJC_IVAR_$_RSMChannelStatus._systemInterface
+ OBJC_IVAR_$_RSMChannelStatus._systemInterfaceUID
+ OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._channelService
+ OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._clients
+ OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rxQueue
+ OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._txQueue
+ OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannelClient._context
+ OBJC_IVAR_$_RSMChannelSystemInterfaceListenerAppleRSMChannel._deviceQueue
+ OBJC_IVAR_$_RSMChannelSystemInterfaceWrapper._channelID
+ OBJC_IVAR_$_RSMChannelSystemInterfaceWrapper._interfaceID
+ OBJC_IVAR_$_RSMChannelSystemInterfaceWrapper._managerClient
+ OBJC_IVAR_$_RSMChannelSystemInterfaceWrapper._owner
+ OBJC_IVAR_$_RSMChannelSystemInterfaceWrapper._systemInterface
+ OBJC_IVAR_$_RSMChannelSystemInterfaceWrapper._systemInterfaceClient
+ OBJC_IVAR_$_RSMInterfaceKIS._currentDoorbellCount
+ OBJC_IVAR_$_RSMInterfaceKIS._currentProtocolMajorVersion
+ OBJC_IVAR_$_RSMInterfaceKIS._currentProtocolMinorVersion
+ _OBJC_CLASS_$_AppleRSMChannelQueue
+ _OBJC_CLASS_$_AppleRSMChannelReceiveQueue
+ _OBJC_CLASS_$_AppleRSMChannelService
+ _OBJC_CLASS_$_AppleRSMChannelTransmitQueue
+ _OBJC_CLASS_$_RSMChannelBuffer
+ _OBJC_CLASS_$_RSMChannelDeviceToHostBuffer
+ _OBJC_CLASS_$_RSMChannelHostToDeviceBuffer
+ _OBJC_CLASS_$_RSMChannelInterfaceStatus
+ _OBJC_CLASS_$_RSMChannelProtocolShimRSM
+ _OBJC_CLASS_$_RSMChannelProtocolV1
+ _OBJC_CLASS_$_RSMChannelProtocolV2
+ _OBJC_CLASS_$_RSMChannelState
+ _OBJC_CLASS_$_RSMChannelStatus
+ _OBJC_CLASS_$_RSMChannelSystemInterfaceWrapper
+ _OBJC_METACLASS_$_AppleRSMChannelQueue
+ _OBJC_METACLASS_$_AppleRSMChannelReceiveQueue
+ _OBJC_METACLASS_$_AppleRSMChannelService
+ _OBJC_METACLASS_$_AppleRSMChannelTransmitQueue
+ _OBJC_METACLASS_$_RSMChannelBuffer
+ _OBJC_METACLASS_$_RSMChannelDeviceToHostBuffer
+ _OBJC_METACLASS_$_RSMChannelHostToDeviceBuffer
+ _OBJC_METACLASS_$_RSMChannelInterfaceStatus
+ _OBJC_METACLASS_$_RSMChannelProtocolShimRSM
+ _OBJC_METACLASS_$_RSMChannelProtocolV1
+ _OBJC_METACLASS_$_RSMChannelProtocolV2
+ _OBJC_METACLASS_$_RSMChannelState
+ _OBJC_METACLASS_$_RSMChannelStatus
+ _OBJC_METACLASS_$_RSMChannelSystemInterfaceWrapper
+ __59-[RSMInterfaceKIS initWithKISInterfaceID:kisManager:queue:]_block_invoke.97
+ __60-[AppleRSMChannelQueue startNotificationsWithCallbackBlock:]_block_invoke.49
+ __60-[RSMChannelInterfaceRSM handleCommandResponse:data:length:]_block_invoke.161
+ __64-[RSMChannelSystemInterfaceAppleRSMChannel startWithCompletion:]_block_invoke.173
+ __OBJC_$_CLASS_METHODS_RSMChannelState
+ __OBJC_$_INSTANCE_METHODS_AppleRSMChannelQueue
+ __OBJC_$_INSTANCE_METHODS_AppleRSMChannelReceiveQueue
+ __OBJC_$_INSTANCE_METHODS_AppleRSMChannelService
+ __OBJC_$_INSTANCE_METHODS_AppleRSMChannelTransmitQueue
+ __OBJC_$_INSTANCE_METHODS_RSMChannelBuffer
+ __OBJC_$_INSTANCE_METHODS_RSMChannelDeviceToHostBuffer
+ __OBJC_$_INSTANCE_METHODS_RSMChannelHostToDeviceBuffer
+ __OBJC_$_INSTANCE_METHODS_RSMChannelInterfaceStatus
+ __OBJC_$_INSTANCE_METHODS_RSMChannelProtocolShimRSM
+ __OBJC_$_INSTANCE_METHODS_RSMChannelProtocolV1
+ __OBJC_$_INSTANCE_METHODS_RSMChannelProtocolV2
+ __OBJC_$_INSTANCE_METHODS_RSMChannelState
+ __OBJC_$_INSTANCE_METHODS_RSMChannelStatus
+ __OBJC_$_INSTANCE_METHODS_RSMChannelSystemInterfaceWrapper
+ __OBJC_$_INSTANCE_VARIABLES_AppleRSMChannelQueue
+ __OBJC_$_INSTANCE_VARIABLES_AppleRSMChannelReceiveQueue
+ __OBJC_$_INSTANCE_VARIABLES_AppleRSMChannelService
+ __OBJC_$_INSTANCE_VARIABLES_AppleRSMChannelTransmitQueue
+ __OBJC_$_INSTANCE_VARIABLES_RSMChannelBuffer
+ __OBJC_$_INSTANCE_VARIABLES_RSMChannelHostToDeviceBuffer
+ __OBJC_$_INSTANCE_VARIABLES_RSMChannelInterfaceStatus
+ __OBJC_$_INSTANCE_VARIABLES_RSMChannelProtocolShimRSM
+ __OBJC_$_INSTANCE_VARIABLES_RSMChannelProtocolV1
+ __OBJC_$_INSTANCE_VARIABLES_RSMChannelProtocolV2
+ __OBJC_$_INSTANCE_VARIABLES_RSMChannelState
+ __OBJC_$_INSTANCE_VARIABLES_RSMChannelStatus
+ __OBJC_$_INSTANCE_VARIABLES_RSMChannelSystemInterfaceWrapper
+ __OBJC_$_PROP_LIST_AppleRSMChannelQueue
+ __OBJC_$_PROP_LIST_AppleRSMChannelReceiveQueue
+ __OBJC_$_PROP_LIST_AppleRSMChannelService
+ __OBJC_$_PROP_LIST_AppleRSMChannelTransmitQueue
+ __OBJC_$_PROP_LIST_RSMChannelBuffer
+ __OBJC_$_PROP_LIST_RSMChannelHostToDeviceBuffer
+ __OBJC_$_PROP_LIST_RSMChannelInterfaceStatus
+ __OBJC_$_PROP_LIST_RSMChannelProtocol
+ __OBJC_$_PROP_LIST_RSMChannelProtocolShimRSM
+ __OBJC_$_PROP_LIST_RSMChannelProtocolV1
+ __OBJC_$_PROP_LIST_RSMChannelProtocolV2
+ __OBJC_$_PROP_LIST_RSMChannelState
+ __OBJC_$_PROP_LIST_RSMChannelStatus
+ __OBJC_$_PROP_LIST_RSMChannelSystemInterfaceWrapper
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_RSMChannelProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_RSMChannelProtocol
+ __OBJC_$_PROTOCOL_REFS_RSMChannelProtocol
+ __OBJC_CLASS_PROTOCOLS_$_RSMChannelProtocolShimRSM
+ __OBJC_CLASS_PROTOCOLS_$_RSMChannelProtocolV1
+ __OBJC_CLASS_PROTOCOLS_$_RSMChannelProtocolV2
+ __OBJC_CLASS_RO_$_AppleRSMChannelQueue
+ __OBJC_CLASS_RO_$_AppleRSMChannelReceiveQueue
+ __OBJC_CLASS_RO_$_AppleRSMChannelService
+ __OBJC_CLASS_RO_$_AppleRSMChannelTransmitQueue
+ __OBJC_CLASS_RO_$_RSMChannelBuffer
+ __OBJC_CLASS_RO_$_RSMChannelDeviceToHostBuffer
+ __OBJC_CLASS_RO_$_RSMChannelHostToDeviceBuffer
+ __OBJC_CLASS_RO_$_RSMChannelInterfaceStatus
+ __OBJC_CLASS_RO_$_RSMChannelProtocolShimRSM
+ __OBJC_CLASS_RO_$_RSMChannelProtocolV1
+ __OBJC_CLASS_RO_$_RSMChannelProtocolV2
+ __OBJC_CLASS_RO_$_RSMChannelState
+ __OBJC_CLASS_RO_$_RSMChannelStatus
+ __OBJC_CLASS_RO_$_RSMChannelSystemInterfaceWrapper
+ __OBJC_LABEL_PROTOCOL_$_RSMChannelProtocol
+ __OBJC_METACLASS_RO_$_AppleRSMChannelQueue
+ __OBJC_METACLASS_RO_$_AppleRSMChannelReceiveQueue
+ __OBJC_METACLASS_RO_$_AppleRSMChannelService
+ __OBJC_METACLASS_RO_$_AppleRSMChannelTransmitQueue
+ __OBJC_METACLASS_RO_$_RSMChannelBuffer
+ __OBJC_METACLASS_RO_$_RSMChannelDeviceToHostBuffer
+ __OBJC_METACLASS_RO_$_RSMChannelHostToDeviceBuffer
+ __OBJC_METACLASS_RO_$_RSMChannelInterfaceStatus
+ __OBJC_METACLASS_RO_$_RSMChannelProtocolShimRSM
+ __OBJC_METACLASS_RO_$_RSMChannelProtocolV1
+ __OBJC_METACLASS_RO_$_RSMChannelProtocolV2
+ __OBJC_METACLASS_RO_$_RSMChannelState
+ __OBJC_METACLASS_RO_$_RSMChannelStatus
+ __OBJC_METACLASS_RO_$_RSMChannelSystemInterfaceWrapper
+ __OBJC_PROTOCOL_$_RSMChannelProtocol
+ ___129-[TADFUInterfaceListenerRSM handleRSMProtocolChangeOnInterface:protocol:majorVersion:minorVersion:token:doorbells:doorbellCount:]_block_invoke
+ ___134-[RSMChannelInterfaceListenerRSM handleRSMProtocolChangeOnInterface:protocol:majorVersion:minorVersion:token:doorbells:doorbellCount:]_block_invoke
+ ___41-[AppleRSMChannelQueue stopNotifications]_block_invoke
+ ___42-[AppleRSMChannelReceiveQueue commitData:]_block_invoke
+ ___53-[RSMChannelInterfaceRSM handleSystemInterfaceAdded:]_block_invoke
+ ___55-[RSMChannelInterfaceRSM handleSystemInterfaceRemoved:]_block_invoke
+ ___56-[AppleRSMChannelTransmitQueue commitData:commandBytes:]_block_invoke
+ ___59-[RSMChannelSystemInterfaceAppleRSMChannel registerClient:]_block_invoke
+ ___60-[AppleRSMChannelQueue startNotificationsWithCallbackBlock:]_block_invoke
+ ___60-[RSMChannelInterfaceRSM handleCommandResponse:data:length:]_block_invoke
+ ___60-[RSMChannelSystemInterfaceAppleRSMChannel txDataAvailable:]_block_invoke
+ ___61-[RSMChannelInterfaceRSM handleDoorbellUpdate:doorbellCount:]_block_invoke
+ ___61-[RSMChannelInterfaceRSM handleSystemInterfaceDataAvailable:]_block_invoke
+ ___62-[RSMChannelInterfaceRSM handleSystemInterfaceSpaceAvailable:]_block_invoke
+ ___64-[RSMChannelSystemInterfaceAppleRSMChannel startWithCompletion:]_block_invoke
+ ___64-[RSMChannelSystemInterfaceAppleRSMChannel startWithCompletion:]_block_invoke_2
+ ___87-[RSMInterfaceKIS getProtocol:majorVersion:minorVersion:token:doorbells:doorbellCount:]_block_invoke
+ ___block_descriptor_42_e8_32w_e5_v8?0l
+ ___block_descriptor_52_e8_32s40r_e5_v8?0l
+ ___block_descriptor_54_e8_32s40w_e5_v8?0l
+ ___block_descriptor_60_e8_32s40r48r_e5_v8?0l
+ ___block_descriptor_72_e8_32w_e5_v8?0l
+ ___block_descriptor_74_e8_32w_e5_v8?0l
+ ___block_descriptor_88_e8_32s_e5_v8?0l
+ ___copy_helper_block_e8_32s40r48r
+ ___destroy_helper_block_e8_32s40r48r
+ _dispatch_source_set_cancel_handler
+ _objc_msgSend$advanceCompleteCommandHead:
+ _objc_msgSend$advanceHead:
+ _objc_msgSend$advanceTail:
+ _objc_msgSend$applyPPMDockChannelWorkaround:
+ _objc_msgSend$bufferAvailable
+ _objc_msgSend$bufferData:
+ _objc_msgSend$bufferSize
+ _objc_msgSend$callback
+ _objc_msgSend$channelConfig
+ _objc_msgSend$channelID:
+ _objc_msgSend$channelService
+ _objc_msgSend$channelType
+ _objc_msgSend$channelTypeFromConfigDoorbell:
+ _objc_msgSend$commitData:
+ _objc_msgSend$commitData:commandBytes:
+ _objc_msgSend$completeCommandHeadOffset
+ _objc_msgSend$configDoorbellForChannel:
+ _objc_msgSend$consumerIndex
+ _objc_msgSend$copyDataFromBuffer:length:
+ _objc_msgSend$copyDataToBuffer:length:
+ _objc_msgSend$createSystemInterfaceForChannel:
+ _objc_msgSend$currentDoorbellCount
+ _objc_msgSend$currentProtocolMajorVersion
+ _objc_msgSend$currentProtocolMinorVersion
+ _objc_msgSend$d2hBufferBaseAddressDoorbellForChannel:
+ _objc_msgSend$d2hBufferOffsetDoorbellForChannel:
+ _objc_msgSend$deviceToHostBuffer
+ _objc_msgSend$deviceToHostBufferLengthFromConfigDoorbell:bufferLength:
+ _objc_msgSend$deviceToHostHeadPointerIsValid:
+ _objc_msgSend$errorReportString
+ _objc_msgSend$eventQueue
+ _objc_msgSend$getProtocol:majorVersion:minorVersion:token:doorbells:doorbellCount:
+ _objc_msgSend$getReadInfoForIncrementalOffset:readOffset:readLength:
+ _objc_msgSend$getWriteInfoForAvailableBytes:writeLength:wraparoundWriteLength:
+ _objc_msgSend$h2dBufferBaseAddressDoorbellForChannel:
+ _objc_msgSend$h2dBufferOffsetDoorbellForChannel:
+ _objc_msgSend$handleCommandCompletion:data:length:
+ _objc_msgSend$handleCommandResponse:data:length:
+ _objc_msgSend$handleDoorbellUpdate:doorbellCount:
+ _objc_msgSend$handleRSMProtocolChangeOnInterface:protocol:majorVersion:minorVersion:token:doorbells:doorbellCount:
+ _objc_msgSend$handleSystemInterfaceAdded:
+ _objc_msgSend$handleSystemInterfaceDataAvailable:
+ _objc_msgSend$handleSystemInterfaceRemoved:
+ _objc_msgSend$handleSystemInterfaceSpaceAvailable:
+ _objc_msgSend$headAddress
+ _objc_msgSend$headOffsetFromOffsetDoorbell:bufferLength:headOffset:
+ _objc_msgSend$hostToDeviceBuffer
+ _objc_msgSend$hostToDeviceBufferLengthFromConfigDoorbell:bufferLength:
+ _objc_msgSend$hostToDeviceOppositeTailNeedsUpdate
+ _objc_msgSend$initWithBaseAddress:length:wraparoundSupported:headOffset:tailOffset:
+ _objc_msgSend$initWithChannelID:channelConfig:d2hBufferBaseAddress:h2dBufferBaseAddress:d2hBufferOffset:h2dBufferOffset:
+ _objc_msgSend$initWithChannelID:channelConfig:d2hBufferBaseAddress:h2dBufferBaseAddress:d2hBufferOffset:h2dBufferOffset:locationID:interfaceID:
+ _objc_msgSend$initWithChannelService:
+ _objc_msgSend$initWithDeviceQueue:
+ _objc_msgSend$initWithInterfaceID:managerClient:
+ _objc_msgSend$initWithRSMChannelInterface:majorVersion:minorVersion:
+ _objc_msgSend$initWithRSMInterfaceID:rsmManager:protocolToken:doorbells:doorbellCount:
+ _objc_msgSend$initWithRSMInterfaceID:rsmManager:protocolToken:hostMajorVersion:hostMinorVersion:
+ _objc_msgSend$initWithRSMInterfaceID:rsmManager:systemInterfaceManager:systemInterfaceController:queue:protocolToken:doorbells:doorbellCount:majorVersion:
+ _objc_msgSend$majorVersion
+ _objc_msgSend$makeHostToDeviceBufferOffsetDoorbell
+ _objc_msgSend$mapBufferType:address:size:
+ _objc_msgSend$minorVersion
+ _objc_msgSend$newHostToDeviceBufferOffsetDoorbellValue
+ _objc_msgSend$notificationPort
+ _objc_msgSend$oppositeTailOffsetFromOffsetDoorbell:bufferLength:oppositeTailOffset:
+ _objc_msgSend$pendingReads
+ _objc_msgSend$pendingReadsLength
+ _objc_msgSend$pendingWrites
+ _objc_msgSend$processD2HOffset:
+ _objc_msgSend$processEvent:
+ _objc_msgSend$processEventQueue
+ _objc_msgSend$producerIndex
+ _objc_msgSend$publishChannel
+ _objc_msgSend$queue
+ _objc_msgSend$readCommandsForChannel:
+ _objc_msgSend$runWorkloop
+ _objc_msgSend$rxCommitData:
+ _objc_msgSend$rxCopyDataFromBuffer:bufferLength:
+ _objc_msgSend$rxCopyDataFromBuffer:length:
+ _objc_msgSend$rxSpaceAvailable
+ _objc_msgSend$sendCommandsForChannel:
+ _objc_msgSend$setConsumerIndex:
+ _objc_msgSend$setNotificationPort:type:
+ _objc_msgSend$setPendingReads:
+ _objc_msgSend$setPendingReadsLength:
+ _objc_msgSend$setPendingWrites:
+ _objc_msgSend$setProducerIndex:
+ _objc_msgSend$setSystemInterface:
+ _objc_msgSend$startNotificationsWithCallbackBlock:
+ _objc_msgSend$state
+ _objc_msgSend$stopNotifications
+ _objc_msgSend$syncReceivedCommandsForChannel:
+ _objc_msgSend$systemInterface
+ _objc_msgSend$systemInterfaceManagerClient
+ _objc_msgSend$systemInterfaceUID
+ _objc_msgSend$tailAddressForOffset:
+ _objc_msgSend$teardownSystemInterfaceForChannel:
+ _objc_msgSend$txCommitData:commandBytes:
+ _objc_msgSend$txCommitData:completedCommandBytes:
+ _objc_msgSend$txCopyDataToBuffer:bufferLength:
+ _objc_msgSend$txCopyDataToBuffer:length:
+ _objc_msgSend$txDataAvailable
+ _objc_msgSend$unmapBufferType:address:
+ _objc_msgSend$updateHostToDeviceOppositeTailFromDoorbellValue:
+ _objc_msgSend$updateRXProducerIndex:
+ _objc_msgSend$updateTXConsumerIndex:
+ _objc_msgSend$validateDoorbells:doorbellCount:
+ _objc_msgSend$wraparoundSupported
+ _objc_msgSend$wraparoundSupportedFromConfigDoorbell:
+ _rsm_channel_interface_rsm_handle_command_completion
+ _rsm_channel_interface_rsm_handle_command_response
+ _rsm_channel_interface_rsm_handle_system_interface_added
+ _rsm_channel_interface_rsm_handle_system_interface_data_available
+ _rsm_channel_interface_rsm_handle_system_interface_removed
+ _rsm_channel_interface_rsm_handle_system_interface_space_available
+ _rsm_channel_protocol_shim_rsm_handle_command_completion
+ _rsm_channel_protocol_shim_rsm_handle_command_response
+ _rsm_channel_protocom_shim_rsm_create
+ _rsm_channel_system_interface_applersmchannel_client_functions
+ _rsm_channel_system_interface_applersmchannel_publish_channel
+ _rsm_channel_system_interface_applersmchannel_register_callbacks
+ _rsm_channel_system_interface_applersmchannel_rx_commit_data
+ _rsm_channel_system_interface_applersmchannel_rx_copy_data_from_buffer
+ _rsm_channel_system_interface_applersmchannel_tx_commit_data
+ _rsm_channel_system_interface_applersmchannel_tx_copy_data_to_buffer
+ _rsm_channel_system_interface_applersmchannel_tx_data_available
+ _rsm_channel_system_interface_client_publish_channel
+ _rsm_channel_system_interface_client_register_callbacks
+ _rsm_channel_system_interface_client_rx_commit_data
+ _rsm_channel_system_interface_client_rx_copy_data_from_buffer
+ _rsm_channel_system_interface_client_tx_commit_data
+ _rsm_channel_system_interface_client_tx_copy_data_to_buffer
+ _rsm_channel_system_interface_client_tx_data_available
+ _rsm_interface_client_register_command_callbacks
+ _rsm_interface_kis_register_command_callbacks
- +[RSMChannelInformation create_uid_for_channel_id:withInterfaceID:andLocationID:]
- -[AppleKISKernelPacket .cxx_destruct]
- -[AppleKISKernelPacket channelID]
- -[AppleKISKernelPacket initWithChannelID:payload:]
- -[AppleKISKernelPacket payload]
- -[AppleKISKernelPacket printPacket]
- -[AppleKISKernelPacket setChannelID:]
- -[AppleKISKernelPacket setPayload:]
- -[DockChannelInterfaceKISPAM applyEnablePPMDockChannelWorkaround:]
- -[DockChannelInterfaceKISPAM getPlatformMinimumPPWInterval:]
- -[NSMutableArray(Queue) dequeue]
- -[NSMutableArray(Queue) empty]
- -[NSMutableArray(Queue) enqueue:]
- -[RSMChannelClass .cxx_destruct]
- -[RSMChannelClass canUseWraparound]
- -[RSMChannelClass channelConfiguration]
- -[RSMChannelClass channelID]
- -[RSMChannelClass d2hBufferBaseAddress]
- -[RSMChannelClass getChannelType]
- -[RSMChannelClass getReadInfo:outReadLength:maxPacketSize:]
- -[RSMChannelClass getWriteData:outBuffer:outWraparoundLength:outPointerDoorbellValue:packet:]
- -[RSMChannelClass h2dBufferBaseAddress]
- -[RSMChannelClass handleRead:readBufferLength:]
- -[RSMChannelClass inBufferInfo]
- -[RSMChannelClass inBufferLastTailUpdate]
- -[RSMChannelClass initWithConfig:channelConfiguration:h2dBufferBaseAddress:d2hBufferBaseAddress:h2dBufferOffset:d2hBufferOffset:rsm:]
- -[RSMChannelClass isThereDataToReadInDUTChannel]
- -[RSMChannelClass outBufferInfo]
- -[RSMChannelClass ringD2HDoorbell:]
- -[RSMChannelClass rsm]
- -[RSMChannelClass sendData:]
- -[RSMChannelClass setChannelConfiguration:]
- -[RSMChannelClass setChannelID:]
- -[RSMChannelClass setD2hBufferBaseAddress:]
- -[RSMChannelClass setH2dBufferBaseAddress:]
- -[RSMChannelClass setInBufferInfo:]
- -[RSMChannelClass setInBufferLastTailUpdate:]
- -[RSMChannelClass setOutBufferInfo:]
- -[RSMChannelClass setReadDoorbell:]
- -[RSMChannelClass setRsm:]
- -[RSMChannelClass writeBufferSpaceAvailable]
- -[RSMChannelClass writeNotification:]
- -[RSMChannelInformation .cxx_destruct]
- -[RSMChannelInformation active]
- -[RSMChannelInformation channelIDUID]
- -[RSMChannelInformation channelID]
- -[RSMChannelInformation dutPacketsToSendForChannel]
- -[RSMChannelInformation initWithChannelID:locationID:interfaceID:]
- -[RSMChannelInformation interfaceClient]
- -[RSMChannelInformation interfaceID]
- -[RSMChannelInformation interface]
- -[RSMChannelInformation locationID]
- -[RSMChannelInformation rsmChannelClass]
- -[RSMChannelInformation setActive:]
- -[RSMChannelInformation setChannelID:]
- -[RSMChannelInformation setChannelIDUID:]
- -[RSMChannelInformation setDutPacketsToSendForChannel:]
- -[RSMChannelInformation setInterface:]
- -[RSMChannelInformation setInterfaceClient:]
- -[RSMChannelInformation setInterfaceID:]
- -[RSMChannelInformation setLocationID:]
- -[RSMChannelInformation setRsmChannelClass:]
- -[RSMChannelInformation setSystemInterfacePacketsToSendForChannel:]
- -[RSMChannelInformation systemInterfacePacketsToSendForChannel]
- -[RSMChannelInterfaceListenerRSM handleRSMProtocolChangeOnInterface:protocol:version:token:doorbells:]
- -[RSMChannelInterfaceRSM channelCount]
- -[RSMChannelInterfaceRSM channel_added:]
- -[RSMChannelInterfaceRSM channel_removed:]
- -[RSMChannelInterfaceRSM createChannel:channelConfig:h2dBufferBaseAddress:d2hBufferBaseAddress:h2dBufferOffset:d2hBufferOffset:locationID:]
- -[RSMChannelInterfaceRSM createPacketToSend:channelID:spaceAvailable:maxPacketSize:]
- -[RSMChannelInterfaceRSM create_channel:channelType:endpointType:rxBufferSize:rxEventQueueSize:txBufferSize:txEventQueueSize:maxTXPayload:locationID:]
- -[RSMChannelInterfaceRSM dealloc]
- -[RSMChannelInterfaceRSM deviceClientPointer]
- -[RSMChannelInterfaceRSM deviceID]
- -[RSMChannelInterfaceRSM devicePointer]
- -[RSMChannelInterfaceRSM doesPacketFitInBuffer:packetToSend:spaceAvailable:maxPacketSize:]
- -[RSMChannelInterfaceRSM handleDataAvailableFromChannelID:]
- -[RSMChannelInterfaceRSM handleSpaceAvailableFromChannelID:]
- -[RSMChannelInterfaceRSM handle_command_response:]
- -[RSMChannelInterfaceRSM initWithDevice:rsmManager:rsmChannelSystemInterfaceManager:rsmChannelSystemInterfaceController:queue:protocolToken:doorbells:]
- -[RSMChannelInterfaceRSM localQueue]
- -[RSMChannelInterfaceRSM processValidatedConfiguration:]
- -[RSMChannelInterfaceRSM process_doorbells:readData:]
- -[RSMChannelInterfaceRSM readDataFromDUT:maxPacketSize:]
- -[RSMChannelInterfaceRSM readTXFromSystemInterface:]
- -[RSMChannelInterfaceRSM remove_channel_with_channel_id:]
- -[RSMChannelInterfaceRSM rsmChannelSystemInterfaceController]
- -[RSMChannelInterfaceRSM rsmChannelSystemInterfaceManagerClient]
- -[RSMChannelInterfaceRSM rsmChannelSystemInterfaceManager]
- -[RSMChannelInterfaceRSM rsmInterfaceID]
- -[RSMChannelInterfaceRSM schedule_workloop:]
- -[RSMChannelInterfaceRSM sendPendingDataToDUT:packets:spaceAvailable:channelClass:]
- -[RSMChannelInterfaceRSM setChannelCount:]
- -[RSMChannelInterfaceRSM setChannels:]
- -[RSMChannelInterfaceRSM setDeviceClientPointer:]
- -[RSMChannelInterfaceRSM setDevicePointer:]
- -[RSMChannelInterfaceRSM setLocalQueue:]
- -[RSMChannelInterfaceRSM setRsmChannelSystemInterfaceController:]
- -[RSMChannelInterfaceRSM setRsmChannelSystemInterfaceManager:]
- -[RSMChannelInterfaceRSM setRsmChannelSystemInterfaceManagerClient:]
- -[RSMChannelInterfaceRSM setRsmInterfaceID:]
- -[RSMChannelInterfaceRSM setRsmManager:]
- -[RSMChannelInterfaceRSM writeRx:channelInfo:]
- -[RSMChannelInterfaceRSMClient .cxx_destruct]
- -[RSMChannelInterfaceRSMClient clientDescription]
- -[RSMChannelInterfaceRSMClient externalInterfacePointer]
- -[RSMChannelInterfaceRSMClient externalInterface]
- -[RSMChannelInterfaceRSMClient initWithInterface:description:]
- -[RSMChannelInterfaceRSMClient interface]
- -[RSMChannelSystemInterfaceAppleRSMChannel createRSMChannelInterfaceClient:]
- -[RSMChannelSystemInterfaceAppleRSMChannel dataAvailableClients]
- -[RSMChannelSystemInterfaceAppleRSMChannel enableNotifications]
- -[RSMChannelSystemInterfaceAppleRSMChannel getChannelID:]
- -[RSMChannelSystemInterfaceAppleRSMChannel getUInt64PropertyFromRegistry:value:]
- -[RSMChannelSystemInterfaceAppleRSMChannel initWithService:andManager:]
- -[RSMChannelSystemInterfaceAppleRSMChannel interfaceID]
- -[RSMChannelSystemInterfaceAppleRSMChannel manager]
- -[RSMChannelSystemInterfaceAppleRSMChannel mapBuffers]
- -[RSMChannelSystemInterfaceAppleRSMChannel packetsBufferLock]
- -[RSMChannelSystemInterfaceAppleRSMChannel packetsBuffer]
- -[RSMChannelSystemInterfaceAppleRSMChannel readTx:fromChannel:]
- -[RSMChannelSystemInterfaceAppleRSMChannel registerClientForDataAvailableUpdates:]
- -[RSMChannelSystemInterfaceAppleRSMChannel registerForClient]
- -[RSMChannelSystemInterfaceAppleRSMChannel registryChannelIDUID]
- -[RSMChannelSystemInterfaceAppleRSMChannel registryChannelID]
- -[RSMChannelSystemInterfaceAppleRSMChannel rsmChannelInterfaceManagerClient]
- -[RSMChannelSystemInterfaceAppleRSMChannel rsmChannelInterfaceManager]
- -[RSMChannelSystemInterfaceAppleRSMChannel rsm_channel_interface]
- -[RSMChannelSystemInterfaceAppleRSMChannel rsm_channel_interface_client]
- -[RSMChannelSystemInterfaceAppleRSMChannel rsm_channel_interface_id]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxBufferAvailable]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxBufferData:]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxBufferSize]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxBuffer]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxConsumerIndex]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxDispatchSource]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxEventQueueCallback]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxEventQueue]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxPort]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxProducerIndex]
- -[RSMChannelSystemInterfaceAppleRSMChannel rxTxDispatchQueue]
- -[RSMChannelSystemInterfaceAppleRSMChannel serverReadTransmittedData:]
- -[RSMChannelSystemInterfaceAppleRSMChannel serverUpdateReceiveState]
- -[RSMChannelSystemInterfaceAppleRSMChannel serverUpdateTransmitState]
- -[RSMChannelSystemInterfaceAppleRSMChannel serverWriteReceivedData:withChannelData:]
- -[RSMChannelSystemInterfaceAppleRSMChannel service]
- -[RSMChannelSystemInterfaceAppleRSMChannel setPacketsBuffer:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setPacketsBufferLock:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRegistryChannelID:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRegistryChannelIDUID:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRsm_channel_interface:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRsm_channel_interface_client:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRsm_channel_interface_id:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRxBuffer:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRxBufferSize:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRxConsumerIndex:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRxDispatchSource:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRxEventQueue:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRxPort:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRxProducerIndex:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setRxTxDispatchQueue:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setTxBuffer:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setTxBufferSize:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setTxConsumerIndex:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setTxDispatchSource:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setTxEventQueue:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setTxPort:]
- -[RSMChannelSystemInterfaceAppleRSMChannel setTxProducerIndex:]
- -[RSMChannelSystemInterfaceAppleRSMChannel txBufferData:]
- -[RSMChannelSystemInterfaceAppleRSMChannel txBufferSize]
- -[RSMChannelSystemInterfaceAppleRSMChannel txBuffer]
- -[RSMChannelSystemInterfaceAppleRSMChannel txConsumerIndex]
- -[RSMChannelSystemInterfaceAppleRSMChannel txDispatchSource]
- -[RSMChannelSystemInterfaceAppleRSMChannel txEventQueueCallback]
- -[RSMChannelSystemInterfaceAppleRSMChannel txEventQueue]
- -[RSMChannelSystemInterfaceAppleRSMChannel txPort]
- -[RSMChannelSystemInterfaceAppleRSMChannel txProducerIndex]
- -[RSMChannelSystemInterfaceAppleRSMChannel unmapBuffers]
- -[RSMChannelSystemInterfaceAppleRSMChannel writeRXBuffer:withChannelData:]
- -[RSMChannelSystemInterfaceAppleRSMChannel writeRx:toChannel:]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient createRSMChannelInterfaceClient:]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient dataAvailableCallbackContext]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient externalInterfacePointer]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient externalInterface]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient getChannelID:]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient readTx:fromChannel:]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient registerDataAvailableCallbacks:]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient registerForClient]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient setDataAvailableCallbackContext:]
- -[RSMChannelSystemInterfaceAppleRSMChannelClient writeRx:toChannel:]
- -[RSMChannelSystemInterfaceListenerAppleRSMChannel initWithRSMChannelInterfaceManager:]
- -[RSMChannelSystemInterfaceListenerAppleRSMChannel rsmChannelInterfaceManager]
- -[RSMHostChannelBuffer available]
- -[RSMHostChannelBuffer bufferLength]
- -[RSMHostChannelBuffer empty]
- -[RSMHostChannelBuffer headOffset]
- -[RSMHostChannelBuffer mod:]
- -[RSMHostChannelBuffer setBufferLength:]
- -[RSMHostChannelBuffer setHeadOffset:]
- -[RSMHostChannelBuffer setHeadOffsetFromDoorbell:]
- -[RSMHostChannelBuffer setTailOffset:]
- -[RSMHostChannelBuffer setTailOffsetFromDoorbell:]
- -[RSMHostChannelBuffer tailOffset]
- -[RSMHostChannelBuffer used]
- -[RSMInterfaceKIS getProtocol:version:token:doorbells:]
- -[RSMInterfaceKISClient externalInterfacePointer]
- -[RSMInterfaceKISClient externalInterface]
- -[RSMInterfaceKISClient getProtocol:version:token:doorbells:]
- -[RSMInterfaceWrapper getProtocol:version:token:doorbells:]
- -[TADFUInterfaceListenerRSM handleRSMProtocolChangeOnInterface:protocol:version:token:doorbells:]
- -[TADFUInterfaceRSM initWithRSMInterfaceID:rsmManager:protocolToken:doorbells:]
- -[TADFUInterfaceRSMClient externalInterfacePointer]
- -[TADFUInterfaceRSMClient externalInterface]
- OBJC_IVAR_$_AppleKISKernelPacket._channelID
- OBJC_IVAR_$_AppleKISKernelPacket._payload
- OBJC_IVAR_$_RSMChannelClass._channelConfiguration
- OBJC_IVAR_$_RSMChannelClass._channelID
- OBJC_IVAR_$_RSMChannelClass._d2hBufferBaseAddress
- OBJC_IVAR_$_RSMChannelClass._h2dBufferBaseAddress
- OBJC_IVAR_$_RSMChannelClass._inBufferInfo
- OBJC_IVAR_$_RSMChannelClass._inBufferLastTailUpdate
- OBJC_IVAR_$_RSMChannelClass._outBufferInfo
- OBJC_IVAR_$_RSMChannelClass._rsm
- OBJC_IVAR_$_RSMChannelInformation._active
- OBJC_IVAR_$_RSMChannelInformation._channelID
- OBJC_IVAR_$_RSMChannelInformation._channelIDUID
- OBJC_IVAR_$_RSMChannelInformation._dutPacketsToSendForChannel
- OBJC_IVAR_$_RSMChannelInformation._interface
- OBJC_IVAR_$_RSMChannelInformation._interfaceClient
- OBJC_IVAR_$_RSMChannelInformation._interfaceID
- OBJC_IVAR_$_RSMChannelInformation._locationID
- OBJC_IVAR_$_RSMChannelInformation._rsmChannelClass
- OBJC_IVAR_$_RSMChannelInformation._systemInterfacePacketsToSendForChannel
- OBJC_IVAR_$_RSMChannelInterfaceRSM._channelCount
- OBJC_IVAR_$_RSMChannelInterfaceRSM._deviceClientPointer
- OBJC_IVAR_$_RSMChannelInterfaceRSM._deviceID
- OBJC_IVAR_$_RSMChannelInterfaceRSM._devicePointer
- OBJC_IVAR_$_RSMChannelInterfaceRSM._localQueue
- OBJC_IVAR_$_RSMChannelInterfaceRSM._rsmChannelSystemInterfaceController
- OBJC_IVAR_$_RSMChannelInterfaceRSM._rsmChannelSystemInterfaceManager
- OBJC_IVAR_$_RSMChannelInterfaceRSM._rsmChannelSystemInterfaceManagerClient
- OBJC_IVAR_$_RSMChannelInterfaceRSM._rsmInterfaceID
- OBJC_IVAR_$_RSMChannelInterfaceRSMClient._clientDescription
- OBJC_IVAR_$_RSMChannelInterfaceRSMClient._externalInterface
- OBJC_IVAR_$_RSMChannelInterfaceRSMClient._interface
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._dataAvailableClients
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._interfaceID
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._manager
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._packetsBuffer
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._packetsBufferLock
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._registryChannelID
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._registryChannelIDUID
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rsmChannelInterfaceManager
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rsmChannelInterfaceManagerClient
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rsm_channel_interface
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rsm_channel_interface_client
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rsm_channel_interface_id
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rxBuffer
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rxBufferSize
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rxConsumerIndex
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rxDispatchSource
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rxEventQueue
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rxPort
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rxProducerIndex
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._rxTxDispatchQueue
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._service
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._txBuffer
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._txBufferSize
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._txConsumerIndex
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._txDispatchSource
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._txEventQueue
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._txPort
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannel._txProducerIndex
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannelClient._dataAvailableCallbackContext
- OBJC_IVAR_$_RSMChannelSystemInterfaceAppleRSMChannelClient._externalInterface
- OBJC_IVAR_$_RSMChannelSystemInterfaceListenerAppleRSMChannel._rsmChannelInterfaceManager
- OBJC_IVAR_$_RSMHostChannelBuffer._bufferLength
- OBJC_IVAR_$_RSMHostChannelBuffer._headOffset
- OBJC_IVAR_$_RSMHostChannelBuffer._tailOffset
- OBJC_IVAR_$_RSMInterfaceKISClient._externalInterface
- OBJC_IVAR_$_TADFUInterfaceRSMClient._externalInterface
- _OBJC_CLASS_$_AppleKISKernelPacket
- _OBJC_CLASS_$_RSMChannelClass
- _OBJC_CLASS_$_RSMChannelInformation
- _OBJC_CLASS_$_RSMChannelInterfaceRSMClient
- _OBJC_CLASS_$_RSMHostChannelBuffer
- _OBJC_METACLASS_$_AppleKISKernelPacket
- _OBJC_METACLASS_$_RSMChannelClass
- _OBJC_METACLASS_$_RSMChannelInformation
- _OBJC_METACLASS_$_RSMChannelInterfaceRSMClient
- _OBJC_METACLASS_$_RSMHostChannelBuffer
- __59-[RSMInterfaceKIS initWithKISInterfaceID:kisManager:queue:]_block_invoke.108
- __63-[RSMChannelSystemInterfaceAppleRSMChannel enableNotifications]_block_invoke.92
- __OBJC_$_CATEGORY_NSMutableArray_$_Queue
- __OBJC_$_CLASS_METHODS_RSMChannelInformation
- __OBJC_$_INSTANCE_METHODS_AppleKISKernelPacket
- __OBJC_$_INSTANCE_METHODS_NSMutableArray(Queue|Queue)
- __OBJC_$_INSTANCE_METHODS_RSMChannelClass
- __OBJC_$_INSTANCE_METHODS_RSMChannelInformation
- __OBJC_$_INSTANCE_METHODS_RSMChannelInterfaceRSMClient
- __OBJC_$_INSTANCE_METHODS_RSMHostChannelBuffer
- __OBJC_$_INSTANCE_VARIABLES_AppleKISKernelPacket
- __OBJC_$_INSTANCE_VARIABLES_RSMChannelClass
- __OBJC_$_INSTANCE_VARIABLES_RSMChannelInformation
- __OBJC_$_INSTANCE_VARIABLES_RSMChannelInterfaceRSMClient
- __OBJC_$_INSTANCE_VARIABLES_RSMHostChannelBuffer
- __OBJC_$_PROP_LIST_AppleKISKernelPacket
- __OBJC_$_PROP_LIST_RSMChannelClass
- __OBJC_$_PROP_LIST_RSMChannelInformation
- __OBJC_$_PROP_LIST_RSMChannelInterfaceRSMClient
- __OBJC_$_PROP_LIST_RSMHostChannelBuffer
- __OBJC_CLASS_RO_$_AppleKISKernelPacket
- __OBJC_CLASS_RO_$_RSMChannelClass
- __OBJC_CLASS_RO_$_RSMChannelInformation
- __OBJC_CLASS_RO_$_RSMChannelInterfaceRSMClient
- __OBJC_CLASS_RO_$_RSMHostChannelBuffer
- __OBJC_METACLASS_RO_$_AppleKISKernelPacket
- __OBJC_METACLASS_RO_$_RSMChannelClass
- __OBJC_METACLASS_RO_$_RSMChannelInformation
- __OBJC_METACLASS_RO_$_RSMChannelInterfaceRSMClient
- __OBJC_METACLASS_RO_$_RSMHostChannelBuffer
- ___102-[RSMChannelInterfaceListenerRSM handleRSMProtocolChangeOnInterface:protocol:version:token:doorbells:]_block_invoke
- ___40-[RSMChannelInterfaceRSM channel_added:]_block_invoke
- ___42-[RSMChannelInterfaceRSM channel_removed:]_block_invoke
- ___44-[RSMChannelInterfaceRSM schedule_workloop:]_block_invoke
- ___50-[RSMChannelInterfaceRSM handle_command_response:]_block_invoke
- ___55-[RSMInterfaceKIS getProtocol:version:token:doorbells:]_block_invoke
- ___62-[RSMChannelSystemInterfaceAppleRSMChannel writeRx:toChannel:]_block_invoke
- ___63-[RSMChannelSystemInterfaceAppleRSMChannel enableNotifications]_block_invoke
- ___63-[RSMChannelSystemInterfaceAppleRSMChannel readTx:fromChannel:]_block_invoke
- ___82-[RSMChannelSystemInterfaceAppleRSMChannel registerClientForDataAvailableUpdates:]_block_invoke
- ___97-[TADFUInterfaceListenerRSM handleRSMProtocolChangeOnInterface:protocol:version:token:doorbells:]_block_invoke
- ___block_descriptor_57_e8_32s40s48r_e5_v8?0l
- ___block_descriptor_68_e8_32s40w_e5_v8?0l
- ___block_descriptor_72_e8_32s40s_e5_v8?0l
- ___block_descriptor_72_e8_32s40w_e5_v8?0l
- _dispatch_resume
- _objc_msgSend$appendData:
- _objc_msgSend$applyEnablePPMDockChannelWorkaround:
- _objc_msgSend$canUseWraparound
- _objc_msgSend$channelConfiguration
- _objc_msgSend$channelIDUID
- _objc_msgSend$channel_added:
- _objc_msgSend$channel_removed:
- _objc_msgSend$createChannel:channelConfig:h2dBufferBaseAddress:d2hBufferBaseAddress:h2dBufferOffset:d2hBufferOffset:locationID:
- _objc_msgSend$createPacketToSend:channelID:spaceAvailable:maxPacketSize:
- _objc_msgSend$createRSMChannelInterfaceClient:
- _objc_msgSend$create_channel:channelType:endpointType:rxBufferSize:rxEventQueueSize:txBufferSize:txEventQueueSize:maxTXPayload:locationID:
- _objc_msgSend$create_uid_for_channel_id:withInterfaceID:andLocationID:
- _objc_msgSend$currentProtocolVersion
- _objc_msgSend$dataAvailableCallbackContext
- _objc_msgSend$dequeue
- _objc_msgSend$deviceClientPointer
- _objc_msgSend$deviceID
- _objc_msgSend$doesPacketFitInBuffer:packetToSend:spaceAvailable:maxPacketSize:
- _objc_msgSend$dutPacketsToSendForChannel
- _objc_msgSend$empty
- _objc_msgSend$enableNotifications
- _objc_msgSend$enqueue:
- _objc_msgSend$firstObject
- _objc_msgSend$getChannelID:
- _objc_msgSend$getChannelType
- _objc_msgSend$getPlatformMinimumPPWInterval:
- _objc_msgSend$getProtocol:version:token:doorbells:
- _objc_msgSend$getReadInfo:outReadLength:maxPacketSize:
- _objc_msgSend$getUInt64PropertyFromRegistry:value:
- _objc_msgSend$getWriteData:outBuffer:outWraparoundLength:outPointerDoorbellValue:packet:
- _objc_msgSend$handleDataAvailableFromChannelID:
- _objc_msgSend$handleRSMProtocolChangeOnInterface:protocol:version:token:doorbells:
- _objc_msgSend$handleRead:readBufferLength:
- _objc_msgSend$handleSpaceAvailableFromChannelID:
- _objc_msgSend$handle_command_response:
- _objc_msgSend$inBufferInfo
- _objc_msgSend$initWithChannelID:locationID:interfaceID:
- _objc_msgSend$initWithChannelID:payload:
- _objc_msgSend$initWithConfig:channelConfiguration:h2dBufferBaseAddress:d2hBufferBaseAddress:h2dBufferOffset:d2hBufferOffset:rsm:
- _objc_msgSend$initWithDevice:rsmManager:rsmChannelSystemInterfaceManager:rsmChannelSystemInterfaceController:queue:protocolToken:doorbells:
- _objc_msgSend$initWithRSMChannelInterfaceManager:
- _objc_msgSend$initWithRSMInterfaceID:rsmManager:protocolToken:doorbells:
- _objc_msgSend$initWithService:andManager:
- _objc_msgSend$interfaceClient
- _objc_msgSend$isThereDataToReadInDUTChannel
- _objc_msgSend$localQueue
- _objc_msgSend$locationID
- _objc_msgSend$numberWithShort:
- _objc_msgSend$objectAtIndex:
- _objc_msgSend$outBufferInfo
- _objc_msgSend$payload
- _objc_msgSend$processValidatedConfiguration:
- _objc_msgSend$process_doorbells:readData:
- _objc_msgSend$readDataFromDUT:maxPacketSize:
- _objc_msgSend$readTXFromSystemInterface:
- _objc_msgSend$readTx:fromChannel:
- _objc_msgSend$registerClientForDataAvailableUpdates:
- _objc_msgSend$registerDataAvailableCallbacks:
- _objc_msgSend$registerForClient
- _objc_msgSend$removeObjectAtIndex:
- _objc_msgSend$remove_channel_with_channel_id:
- _objc_msgSend$ringD2HDoorbell:
- _objc_msgSend$rsm
- _objc_msgSend$rsmChannelClass
- _objc_msgSend$rsmChannelInterfaceManager
- _objc_msgSend$rsmChannelSystemInterfaceManagerClient
- _objc_msgSend$rxBuffer
- _objc_msgSend$rxBufferAvailable
- _objc_msgSend$rxBufferData:
- _objc_msgSend$rxBufferSize
- _objc_msgSend$rxConsumerIndex
- _objc_msgSend$rxEventQueue
- _objc_msgSend$rxEventQueueCallback
- _objc_msgSend$rxPort
- _objc_msgSend$rxProducerIndex
- _objc_msgSend$schedule_workloop:
- _objc_msgSend$sendData:
- _objc_msgSend$serverReadTransmittedData:
- _objc_msgSend$serverUpdateReceiveState
- _objc_msgSend$serverUpdateTransmitState
- _objc_msgSend$serverWriteReceivedData:withChannelData:
- _objc_msgSend$setBufferLength:
- _objc_msgSend$setChannelCount:
- _objc_msgSend$setChannelID:
- _objc_msgSend$setChannels:
- _objc_msgSend$setHeadOffsetFromDoorbell:
- _objc_msgSend$setInBufferLastTailUpdate:
- _objc_msgSend$setInterface:
- _objc_msgSend$setInterfaceClient:
- _objc_msgSend$setInterfaceID:
- _objc_msgSend$setPayload:
- _objc_msgSend$setReadDoorbell:
- _objc_msgSend$setRsmChannelClass:
- _objc_msgSend$setRxConsumerIndex:
- _objc_msgSend$setTailOffsetFromDoorbell:
- _objc_msgSend$setTxConsumerIndex:
- _objc_msgSend$setTxProducerIndex:
- _objc_msgSend$systemInterfacePacketsToSendForChannel
- _objc_msgSend$txBuffer
- _objc_msgSend$txBufferData:
- _objc_msgSend$txBufferSize
- _objc_msgSend$txConsumerIndex
- _objc_msgSend$txEventQueue
- _objc_msgSend$txEventQueueCallback
- _objc_msgSend$txPort
- _objc_msgSend$txProducerIndex
- _objc_msgSend$writeBufferSpaceAvailable
- _objc_msgSend$writeNotification:
- _objc_msgSend$writeRXBuffer:withChannelData:
- _objc_msgSend$writeRx:channelInfo:
- _objc_msgSend$writeRx:toChannel:
- _rsm_channel_interface_handle_channel_added
- _rsm_channel_interface_handle_channel_removed
- _rsm_channel_interface_rsm_client_functions
- _rsm_channel_interface_rsm_client_handle_data_available
- _rsm_channel_interface_rsm_client_handle_space_available
- _rsm_channel_interface_rsm_handle_command_completion_received
- _rsm_channel_interface_rsm_handle_command_response_received
- _rsm_channel_system_interface_applersmchannel_create_rsm_channel_interface_client
- _rsm_channel_system_interface_applersmchannel_read_tx
- _rsm_channel_system_interface_applersmchannel_register_data_available_callbacks
- _rsm_channel_system_interface_applersmchannel_register_for_client
- _rsm_channel_system_interface_applersmchannel_write_rx
- _rsm_channel_system_interface_client_create_rsm_channel_interface_client
- _rsm_channel_system_interface_client_functions
- _rsm_channel_system_interface_client_read_tx
- _rsm_channel_system_interface_client_register_data_available_callbacks
- _rsm_channel_system_interface_client_register_for_client
- _rsm_channel_system_interface_client_write_rx
- _rsm_interface_client_register_command_received_callbacks
- _rsm_interface_kis_register_command_received_callbacks

```
