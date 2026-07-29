## DeviceInterface

> `/System/Library/Templates/Data/Library/Apple/System/Library/PrivateFrameworks/DeviceInterface.framework/Versions/A/DeviceInterface`

```diff

-228.80.8.0.0
-  __TEXT.__text: 0x7d538
+228.100.16.0.0
+  __TEXT.__text: 0x7da8c
   __TEXT.__auth_stubs: 0x6d0
-  __TEXT.__objc_methlist: 0x63cc
+  __TEXT.__objc_methlist: 0x654c
   __TEXT.__const: 0x64
-  __TEXT.__cstring: 0x8121
-  __TEXT.__gcc_except_tab: 0x4d4
-  __TEXT.__unwind_info: 0x11d8
+  __TEXT.__cstring: 0x7de5
+  __TEXT.__gcc_except_tab: 0x4ec
+  __TEXT.__unwind_info: 0x1218
   __TEXT.__eh_frame: 0xfc
-  __TEXT.__objc_classname: 0xf48
-  __TEXT.__objc_methname: 0xd832
-  __TEXT.__objc_methtype: 0x550a
-  __TEXT.__objc_stubs: 0x69e0
+  __TEXT.__objc_classname: 0xf57
+  __TEXT.__objc_methname: 0xe2ad
+  __TEXT.__objc_methtype: 0x5c37
+  __TEXT.__objc_stubs: 0x6d80
   __DATA_CONST.__got: 0x60
   __DATA_CONST.__const: 0x68
-  __DATA_CONST.__objc_classlist: 0x348
-  __DATA_CONST.__objc_protolist: 0x78
+  __DATA_CONST.__objc_classlist: 0x358
+  __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2440
+  __DATA_CONST.__objc_selrefs: 0x25b8
   __AUTH_CONST.__auth_got: 0x378
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x880
-  __AUTH_CONST.__cfstring: 0x720
-  __AUTH_CONST.__objc_const: 0xd8a0
-  __AUTH.__objc_data: 0x20d0
-  __AUTH.__data: 0x510
+  __AUTH_CONST.__const: 0x8b0
+  __AUTH_CONST.__cfstring: 0x760
+  __AUTH_CONST.__objc_const: 0xdba8
+  __AUTH.__objc_data: 0x2170
+  __AUTH.__data: 0x540
   __DATA.__objc_protorefs: 0x20
-  __DATA.__objc_classrefs: 0x3d8
-  __DATA.__objc_superrefs: 0x338
-  __DATA.__objc_ivar: 0xb40
-  __DATA.__data: 0x630
+  __DATA.__objc_classrefs: 0x3f0
+  __DATA.__objc_superrefs: 0x348
+  __DATA.__objc_ivar: 0xb78
+  __DATA.__data: 0x5d0
   __DATA.__bss: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpcap.A.dylib
-  UUID: BDEFFF65-1F4F-3952-801B-79DF28DE3241
-  Functions: 2620
-  Symbols:   5318
+  UUID: 2AC84D31-C0B2-3559-B937-EE990A593904
+  Functions: 2667
+  Symbols:   5419
   CStrings:  0
 
Symbols:
+ -[DebugUSBInterfaceIOUSBHost getTransportQueue]
+ -[DebugUSBInterfaceIOUSBHost transportQueue]
+ -[DebugUSBInterfaceIOUSBHostClient getTransportQueue]
+ -[DockChannelInterfaceKISPAM kisInterfaceCallbacksForPush]
+ -[DockChannelInterfaceKISPAM kisInterfaceCallbacks]
+ -[DockChannelInterfaceKISPAM setKisInterfaceCallbacks:]
+ -[DockChannelInterfaceKISPAM setKisInterfaceCallbacksForPush:]
+ -[ExternalInterfaceKIS .cxx_destruct]
+ -[ExternalInterfaceKIS kisInterfaceCallbacks]
+ -[ExternalInterfaceKIS lock]
+ -[ExternalInterfaceKIS resetSyncTransferResponseStatus]
+ -[ExternalInterfaceKIS setKisInterfaceCallbacks:]
+ -[ExternalInterfaceKIS setTransferResponseBuffer:]
+ -[ExternalInterfaceKIS setTransferResponseLength:]
+ -[ExternalInterfaceKIS setTransferResponsePending:]
+ -[ExternalInterfaceKIS setTransferResponseResult:]
+ -[ExternalInterfaceKIS setTransferResponseSemaphore:]
+ -[ExternalInterfaceKIS transferResponseBuffer]
+ -[ExternalInterfaceKIS transferResponseLength]
+ -[ExternalInterfaceKIS transferResponsePending]
+ -[ExternalInterfaceKIS transferResponseResult]
+ -[ExternalInterfaceKIS transferResponseSemaphore]
+ -[KISInterfaceCallbackHandler client]
+ -[KISInterfaceCallbackHandler commandCompletionCallback]
+ -[KISInterfaceCallbackHandler context]
+ -[KISInterfaceCallbackHandler initWithCommandCompletionCallback:responseCallback:context:client:]
+ -[KISInterfaceCallbackHandler invalidateHandler]
+ -[KISInterfaceCallbackHandler invokeCommandCompletionCallback:data:length:]
+ -[KISInterfaceCallbackHandler invokeResponseCallback:data:length:]
+ -[KISInterfaceCallbackHandler responseCallback]
+ -[KISInterfaceCallbackHandler setClient:]
+ -[KISInterfaceCallbackHandler setCommandCompletionCallback:]
+ -[KISInterfaceCallbackHandler setContext:]
+ -[KISInterfaceCallbackHandler setResponseCallback:]
+ -[KISInterfaceDebugUSB clientsByPushPortal]
+ -[KISInterfaceDebugUSB enablePortal:enable:callbacks:client:]
+ -[KISInterfaceDebugUSB handleCommandCompletion:fromEndpoint:buffer:bytesTransferred:]
+ -[KISInterfaceDebugUSB initWithDebugUSBDevice:deviceManager:debugUSBInterface:interfaceManager:kisSnifferController:]
+ -[KISInterfaceDebugUSB kisSnifferControllerClient]
+ -[KISInterfaceDebugUSB kisSnifferController]
+ -[KISInterfaceDebugUSB pendingCommandsByBuffer]
+ -[KISInterfaceDebugUSB pendingCommandsMap]
+ -[KISInterfaceDebugUSB processExplore:data:length:]
+ -[KISInterfaceDebugUSB processFullExplore:length:responseHeaderPointer:]
+ -[KISInterfaceDebugUSB processInitialExplore:length:responseHeaderPointer:]
+ -[KISInterfaceDebugUSB processInputFromPipeForPush:result:data:bytes:]
+ -[KISInterfaceDebugUSB processReadWatchdog:data:length:]
+ -[KISInterfaceDebugUSB processReadWatchdogStatus:]
+ -[KISInterfaceDebugUSB processSetupHardware:data:length:]
+ -[KISInterfaceDebugUSB processWatchdogChangePart1:]
+ -[KISInterfaceDebugUSB processWriteWatchdog:data:length:]
+ -[KISInterfaceDebugUSB readMemoryFromAddress:length:sequenceID:endpointAddress:portal:payloadWriteFlags:callbacks:client:]
+ -[KISInterfaceDebugUSB readRegistersFromIndex:count:sequenceID:endpointAddress:portal:callbacks:client:]
+ -[KISInterfaceDebugUSB registerClient:forPushPortal:]
+ -[KISInterfaceDebugUSB responsePacketIsValid:length:isPushEndpoint:]
+ -[KISInterfaceDebugUSB responsePortalStatusIsValid:length:]
+ -[KISInterfaceDebugUSB sendCommand:length:endpoint:timeout:callbacks:client:]
+ -[KISInterfaceDebugUSB setKisSnifferControllerClient:]
+ -[KISInterfaceDebugUSB transportQueue]
+ -[KISInterfaceDebugUSB writeMemoryFromAddress:length:data:sequenceID:endpointAddress:portal:payloadWriteFlags:callbacks:client:]
+ -[KISInterfaceDebugUSB writeRegistersFromIndex:count:registers:sequenceID:endpointAddress:portal:callbacks:client:]
+ -[KISInterfaceDebugUSBClient callbackForPushPortal]
+ -[KISInterfaceDebugUSBClient enablePortal:enable:callbacks:]
+ -[KISInterfaceDebugUSBClient pushPortalContext]
+ -[KISInterfaceDebugUSBClient readMemoryFromAddress:withLength:sequenceID:endpointAddress:toPortal:payloadWriteFlags:callbacks:]
+ -[KISInterfaceDebugUSBClient readRegistersFromIndex:count:sequenceID:endpointAddress:portal:callbacks:]
+ -[KISInterfaceDebugUSBClient registerCallback:forPushPortal:]
+ -[KISInterfaceDebugUSBClient sendCommand:length:onEndpoint:timeout:callbacks:]
+ -[KISInterfaceDebugUSBClient setCallbackForPushPortal:]
+ -[KISInterfaceDebugUSBClient setPushPortalContext:]
+ -[KISInterfaceDebugUSBClient writeMemoryFromAddress:withLength:withData:sequenceID:endpointAddress:toPortal:payloadWriteFlags:callbacks:]
+ -[KISInterfaceDebugUSBClient writeRegistersFromIndex:count:registers:sequenceID:endpointAddress:toPortal:callbacks:]
+ -[KISInterfaceDebugUSBInputPipe processInputBlock]
+ -[KISInterfaceDebugUSBInputPipe setProcessInputBlock:]
+ -[KISInterfaceDebugUSBInputPipe startReadsWithHandler:]
+ -[KISInterfaceListenerDebugUSB initWithDebugUSBInterfaceManager:andDebugUSBDeviceManager:withKISSnifferController:]
+ -[KISInterfaceListenerDebugUSB initWithDebugUSBInterfaceManagerClient:andDebugUSBDeviceManager:withKISSnifferController:]
+ -[KISInterfaceListenerDebugUSB kisSnifferController]
+ -[KISInterfacePendingCommandsMap .cxx_destruct]
+ -[KISInterfacePendingCommandsMap addCallbackHandler:forCommandKey:]
+ -[KISInterfacePendingCommandsMap callbackHandlerForKey:]
+ -[KISInterfacePendingCommandsMap callbackHandlersByPendingCommands]
+ -[KISInterfacePendingCommandsMap init]
+ -[KISInterfacePendingCommandsMap invalidateAllCallbackHandlersForClient:]
+ -[KISInterfacePendingCommandsMap pendingValidCallbackHandlersByClient]
+ -[KISInterfacePendingCommandsMap removeAllCallbackHandlers]
+ -[KISInterfacePendingCommandsMap removeCallbackHandlerFromMap:forKey:]
+ -[KISInterfacePendingCommandsMap validCallbackHandlersForClient:]
+ -[KISSnifferController .cxx_destruct]
+ -[KISSnifferController cleanUpClient:]
+ -[KISSnifferController clients]
+ -[KISSnifferController createClientWithDescription:kisInterfaceID:locationID:]
+ -[KISSnifferController enabled]
+ -[KISSnifferController initWithSnifferEnabled:]
+ -[KISSnifferController lock]
+ -[KISSnifferController performCleanup]
+ -[KISSnifferController start]
+ -[KISSnifferController stop]
+ -[KISSnifferController tapCommand:pcapDumper:locationID:data:length:direction:]
+ -[KISSnifferControllerClient .cxx_destruct]
+ -[KISSnifferControllerClient clientDescription]
+ -[KISSnifferControllerClient clientKISInterfaceID]
+ -[KISSnifferControllerClient clientLocationID]
+ -[KISSnifferControllerClient controller]
+ -[KISSnifferControllerClient createSaveFilePath:kisInterfaceID:]
+ -[KISSnifferControllerClient dumper]
+ -[KISSnifferControllerClient filename]
+ -[KISSnifferControllerClient initWithController:description:kisInterfaceID:locationID:]
+ -[KISSnifferControllerClient pcap]
+ -[KISSnifferControllerClient performCleanup]
+ -[KISSnifferControllerClient writeCommandToPcap:length:]
+ -[KISSnifferControllerClient writeResponseToPcap:length:]
+ -[RSMChannelInterfaceRSM syncCommandsForChannel:]
+ -[RSMChannelStatus completeCommandHeadNeedsUpdate]
+ -[RSMChannelStatus lastSentBaseSequenceIDPAR]
+ -[RSMChannelStatus lastSentBaseSequenceIDPAW]
+ -[RSMChannelStatus pendingConfigWrite]
+ -[RSMChannelStatus setCompleteCommandHeadNeedsUpdate:]
+ -[RSMChannelStatus setLastSentBaseSequenceIDPAR:]
+ -[RSMChannelStatus setLastSentBaseSequenceIDPAW:]
+ -[RSMChannelStatus setPendingConfigWrite:]
+ -[RSMChannelStatus toggleBaseSequenceIDPAR]
+ -[RSMChannelStatus toggleBaseSequenceIDPAW]
+ -[RSMInterfaceKIS kisInterfaceCallbacksForPush]
+ -[RSMInterfaceKIS kisInterfaceCallbacks]
+ -[RSMInterfaceKIS setKisInterfaceCallbacks:]
+ -[RSMInterfaceKIS setKisInterfaceCallbacksForPush:]
+ -[TADFUInterfaceRSM handleCommandReceived:data:length:]
+ -[TADFUInterfaceRSM isTerminating]
+ -[TADFUInterfaceRSM lastSentSequenceIDForDownloadData]
+ -[TADFUInterfaceRSM pendingWrites]
+ -[TADFUInterfaceRSM setIsTerminating:]
+ -[TADFUInterfaceRSM setLastSentSequenceIDForDownloadData:]
+ -[TADFUInterfaceRSM setPendingWrites:]
+ -[TADFUInterfaceRSM setWritesLock:]
+ -[TADFUInterfaceRSM setWritesSemaphore:]
+ -[TADFUInterfaceRSM writesLock]
+ -[TADFUInterfaceRSM writesSemaphore]
+ OBJC_IVAR_$_DebugUSBInterfaceIOUSBHost._transportQueue
+ OBJC_IVAR_$_DockChannelInterfaceKISPAM._kisInterfaceCallbacks
+ OBJC_IVAR_$_DockChannelInterfaceKISPAM._kisInterfaceCallbacksForPush
+ OBJC_IVAR_$_ExternalInterfaceKIS._kisInterfaceCallbacks
+ OBJC_IVAR_$_ExternalInterfaceKIS._lock
+ OBJC_IVAR_$_ExternalInterfaceKIS._transferResponseBuffer
+ OBJC_IVAR_$_ExternalInterfaceKIS._transferResponseLength
+ OBJC_IVAR_$_ExternalInterfaceKIS._transferResponsePending
+ OBJC_IVAR_$_ExternalInterfaceKIS._transferResponseResult
+ OBJC_IVAR_$_ExternalInterfaceKIS._transferResponseSemaphore
+ OBJC_IVAR_$_KISInterfaceCallbackHandler._client
+ OBJC_IVAR_$_KISInterfaceCallbackHandler._commandCompletionCallback
+ OBJC_IVAR_$_KISInterfaceCallbackHandler._context
+ OBJC_IVAR_$_KISInterfaceCallbackHandler._responseCallback
+ OBJC_IVAR_$_KISInterfaceDebugUSB._clientsByPushPortal
+ OBJC_IVAR_$_KISInterfaceDebugUSB._kisSnifferController
+ OBJC_IVAR_$_KISInterfaceDebugUSB._kisSnifferControllerClient
+ OBJC_IVAR_$_KISInterfaceDebugUSB._pendingCommandsByBuffer
+ OBJC_IVAR_$_KISInterfaceDebugUSB._pendingCommandsMap
+ OBJC_IVAR_$_KISInterfaceDebugUSB._transportQueue
+ OBJC_IVAR_$_KISInterfaceDebugUSBClient._callbackForPushPortal
+ OBJC_IVAR_$_KISInterfaceDebugUSBClient._pushPortalContext
+ OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._processInputBlock
+ OBJC_IVAR_$_KISInterfaceListenerDebugUSB._kisSnifferController
+ OBJC_IVAR_$_KISInterfacePendingCommandsMap._callbackHandlersByPendingCommands
+ OBJC_IVAR_$_KISInterfacePendingCommandsMap._pendingValidCallbackHandlersByClient
+ OBJC_IVAR_$_KISSnifferController._clients
+ OBJC_IVAR_$_KISSnifferController._enabled
+ OBJC_IVAR_$_KISSnifferController._lock
+ OBJC_IVAR_$_KISSnifferControllerClient._clientDescription
+ OBJC_IVAR_$_KISSnifferControllerClient._clientKISInterfaceID
+ OBJC_IVAR_$_KISSnifferControllerClient._clientLocationID
+ OBJC_IVAR_$_KISSnifferControllerClient._controller
+ OBJC_IVAR_$_KISSnifferControllerClient._dumper
+ OBJC_IVAR_$_KISSnifferControllerClient._filename
+ OBJC_IVAR_$_KISSnifferControllerClient._pcap
+ OBJC_IVAR_$_RSMChannelStatus._completeCommandHeadNeedsUpdate
+ OBJC_IVAR_$_RSMChannelStatus._lastSentBaseSequenceIDPAR
+ OBJC_IVAR_$_RSMChannelStatus._lastSentBaseSequenceIDPAW
+ OBJC_IVAR_$_RSMChannelStatus._pendingConfigWrite
+ OBJC_IVAR_$_RSMInterfaceKIS._kisInterfaceCallbacks
+ OBJC_IVAR_$_RSMInterfaceKIS._kisInterfaceCallbacksForPush
+ OBJC_IVAR_$_TADFUInterfaceRSM._isTerminating
+ OBJC_IVAR_$_TADFUInterfaceRSM._lastSentSequenceIDForDownloadData
+ OBJC_IVAR_$_TADFUInterfaceRSM._pendingWrites
+ OBJC_IVAR_$_TADFUInterfaceRSM._writesLock
+ OBJC_IVAR_$_TADFUInterfaceRSM._writesSemaphore
+ _OBJC_CLASS_$_KISInterfaceCallbackHandler
+ _OBJC_CLASS_$_KISInterfacePendingCommandsMap
+ _OBJC_CLASS_$_KISSnifferController
+ _OBJC_CLASS_$_KISSnifferControllerClient
+ _OBJC_CLASS_$_NSMapTable
+ _OBJC_METACLASS_$_KISInterfaceCallbackHandler
+ _OBJC_METACLASS_$_KISInterfacePendingCommandsMap
+ _OBJC_METACLASS_$_KISSnifferController
+ _OBJC_METACLASS_$_KISSnifferControllerClient
+ __59-[RSMInterfaceKIS initWithKISInterfaceID:kisManager:queue:]_block_invoke.94
+ __60-[RSMChannelInterfaceRSM handleCommandResponse:data:length:]_block_invoke.190
+ __60-[RSMChannelInterfaceRSM handleCommandResponse:data:length:]_block_invoke.191
+ __63-[KISInterfaceDebugUSB setupAsyncReadsOnEndpoint:pushEndpoint:]_block_invoke.16
+ __OBJC_$_INSTANCE_METHODS_KISInterfaceCallbackHandler
+ __OBJC_$_INSTANCE_METHODS_KISInterfacePendingCommandsMap
+ __OBJC_$_INSTANCE_METHODS_KISSnifferController
+ __OBJC_$_INSTANCE_METHODS_KISSnifferControllerClient
+ __OBJC_$_INSTANCE_VARIABLES_KISInterfaceCallbackHandler
+ __OBJC_$_INSTANCE_VARIABLES_KISInterfacePendingCommandsMap
+ __OBJC_$_INSTANCE_VARIABLES_KISSnifferController
+ __OBJC_$_INSTANCE_VARIABLES_KISSnifferControllerClient
+ __OBJC_$_PROP_LIST_KISInterfaceCallbackHandler
+ __OBJC_$_PROP_LIST_KISInterfacePendingCommandsMap
+ __OBJC_$_PROP_LIST_KISSnifferController
+ __OBJC_$_PROP_LIST_KISSnifferControllerClient
+ __OBJC_CLASS_RO_$_KISInterfaceCallbackHandler
+ __OBJC_CLASS_RO_$_KISInterfacePendingCommandsMap
+ __OBJC_CLASS_RO_$_KISSnifferController
+ __OBJC_CLASS_RO_$_KISSnifferControllerClient
+ __OBJC_METACLASS_RO_$_KISInterfaceCallbackHandler
+ __OBJC_METACLASS_RO_$_KISInterfacePendingCommandsMap
+ __OBJC_METACLASS_RO_$_KISSnifferController
+ __OBJC_METACLASS_RO_$_KISSnifferControllerClient
+ ___63-[KISInterfaceDebugUSB setupAsyncReadsOnEndpoint:pushEndpoint:]_block_invoke
+ ___block_descriptor_40_e8_32w_e81_v32?0"KISInterfaceDebugUSBInputPipe"8i16"KISInterfaceDebugUSBInputBuffer"20I28l
+ _debug_usb_interface_client_transport_queue
+ _debug_usb_interface_iousbhost_transport_queue
+ _dock_channel_interface_kis_ppm_portal_callback
+ _external_interface_kis_command_completion_callback
+ _external_interface_kis_response_callback
+ _kis_interface_client_register_callback_for_push_portal
+ _kis_interface_client_send_command
+ _kis_interface_debug_usb_component_info_ide_response_callback
+ _kis_interface_debug_usb_explore_ide_response_callback
+ _kis_interface_debug_usb_read_watchdog_dcm_response_callback
+ _kis_interface_debug_usb_register_callback_for_push_portal
+ _kis_interface_debug_usb_send_command
+ _kis_interface_debug_usb_set_up_hardware_dcm_response_callback
+ _kis_interface_debug_usb_write_watchdog_dcm_response_callback
+ _kis_sniffer_controller_cleanup
+ _kis_sniffer_controller_cleanup_client
+ _kis_sniffer_controller_client_pcap_functions
+ _kis_sniffer_controller_client_pcap_write_command_to_pcap
+ _kis_sniffer_controller_client_pcap_write_response_to_pcap
+ _kis_sniffer_controller_client_write_command_to_pcap
+ _kis_sniffer_controller_client_write_response_to_pcap
+ _kis_sniffer_controller_create
+ _kis_sniffer_controller_create_client
+ _kis_sniffer_controller_pcap_cleanup
+ _kis_sniffer_controller_pcap_cleanup_client
+ _kis_sniffer_controller_pcap_create_client
+ _kis_sniffer_controller_pcap_functions
+ _kis_sniffer_controller_pcap_start
+ _kis_sniffer_controller_pcap_stop
+ _kis_sniffer_controller_start
+ _kis_sniffer_controller_stop
+ _objc_msgSend$addCallbackHandler:forCommandKey:
+ _objc_msgSend$callbackForPushPortal
+ _objc_msgSend$callbackHandlerForKey:
+ _objc_msgSend$cleanUpClient:
+ _objc_msgSend$completeCommandHeadNeedsUpdate
+ _objc_msgSend$createClientWithDescription:kisInterfaceID:locationID:
+ _objc_msgSend$enablePortal:enable:callbacks:
+ _objc_msgSend$enablePortal:enable:callbacks:client:
+ _objc_msgSend$enabled
+ _objc_msgSend$getTransportQueue
+ _objc_msgSend$handleCommandCompletion:fromEndpoint:buffer:bytesTransferred:
+ _objc_msgSend$handleCommandReceived:data:length:
+ _objc_msgSend$initWithCommandCompletionCallback:responseCallback:context:client:
+ _objc_msgSend$initWithController:description:kisInterfaceID:locationID:
+ _objc_msgSend$initWithDebugUSBDevice:deviceManager:debugUSBInterface:interfaceManager:kisSnifferController:
+ _objc_msgSend$initWithDebugUSBInterfaceManager:andDebugUSBDeviceManager:withKISSnifferController:
+ _objc_msgSend$initWithDebugUSBInterfaceManagerClient:andDebugUSBDeviceManager:withKISSnifferController:
+ _objc_msgSend$initWithSnifferEnabled:
+ _objc_msgSend$invalidateAllCallbackHandlersForClient:
+ _objc_msgSend$invalidateHandler
+ _objc_msgSend$invokeCommandCompletionCallback:data:length:
+ _objc_msgSend$invokeResponseCallback:data:length:
+ _objc_msgSend$kisSnifferController
+ _objc_msgSend$mapTableWithKeyOptions:valueOptions:
+ _objc_msgSend$pendingConfigWrite
+ _objc_msgSend$processExplore:data:length:
+ _objc_msgSend$processFullExplore:length:responseHeaderPointer:
+ _objc_msgSend$processInitialExplore:length:responseHeaderPointer:
+ _objc_msgSend$processInputFromPipeForPush:result:data:bytes:
+ _objc_msgSend$processReadWatchdog:data:length:
+ _objc_msgSend$processReadWatchdogStatus:
+ _objc_msgSend$processSetupHardware:data:length:
+ _objc_msgSend$processWatchdogChangePart1:
+ _objc_msgSend$processWriteWatchdog:data:length:
+ _objc_msgSend$pushPortalContext
+ _objc_msgSend$readMemoryFromAddress:length:sequenceID:endpointAddress:portal:payloadWriteFlags:callbacks:client:
+ _objc_msgSend$readMemoryFromAddress:withLength:sequenceID:endpointAddress:toPortal:payloadWriteFlags:callbacks:
+ _objc_msgSend$readRegistersFromIndex:count:sequenceID:endpointAddress:portal:callbacks:
+ _objc_msgSend$readRegistersFromIndex:count:sequenceID:endpointAddress:portal:callbacks:client:
+ _objc_msgSend$registerCallback:forPushPortal:
+ _objc_msgSend$registerClient:forPushPortal:
+ _objc_msgSend$removeAllCallbackHandlers
+ _objc_msgSend$removeCallbackHandlerFromMap:forKey:
+ _objc_msgSend$resetSyncTransferResponseStatus
+ _objc_msgSend$responsePacketIsValid:length:isPushEndpoint:
+ _objc_msgSend$responsePortalStatusIsValid:length:
+ _objc_msgSend$sendCommand:length:endpoint:timeout:callbacks:client:
+ _objc_msgSend$sendCommand:length:onEndpoint:timeout:callbacks:
+ _objc_msgSend$setCompleteCommandHeadNeedsUpdate:
+ _objc_msgSend$setPendingConfigWrite:
+ _objc_msgSend$setTransferResponsePending:
+ _objc_msgSend$setTransferResponseResult:
+ _objc_msgSend$startReadsWithHandler:
+ _objc_msgSend$syncCommandsForChannel:
+ _objc_msgSend$tapCommand:pcapDumper:locationID:data:length:direction:
+ _objc_msgSend$toggleBaseSequenceIDPAR
+ _objc_msgSend$toggleBaseSequenceIDPAW
+ _objc_msgSend$transferResponseBuffer
+ _objc_msgSend$transferResponseLength
+ _objc_msgSend$transferResponsePending
+ _objc_msgSend$transferResponseSemaphore
+ _objc_msgSend$validCallbackHandlersForClient:
+ _objc_msgSend$writeCommandToPcap:length:
+ _objc_msgSend$writeMemoryFromAddress:length:data:sequenceID:endpointAddress:portal:payloadWriteFlags:callbacks:client:
+ _objc_msgSend$writeMemoryFromAddress:withLength:withData:sequenceID:endpointAddress:toPortal:payloadWriteFlags:callbacks:
+ _objc_msgSend$writeRegistersFromIndex:count:registers:sequenceID:endpointAddress:portal:callbacks:client:
+ _objc_msgSend$writeRegistersFromIndex:count:registers:sequenceID:endpointAddress:toPortal:callbacks:
+ _objc_msgSend$writeResponseToPcap:length:
+ _rsm_interface_kis_rpm_portal_callback
+ _rsm_interface_kis_rsm_endpoint_command_completion_callback
+ _rsm_interface_kis_rsm_endpoint_response_callback
- -[DockChannelInterfaceKISPAM isWatchdogAvailable]
- -[KISInterfaceDebugUSB clientsByEndpoint]
- -[KISInterfaceDebugUSB enablePortal:enable:]
- -[KISInterfaceDebugUSB handleAsyncCommandCompletion:fromEndpoint:buffer:bytesTransferred:]
- -[KISInterfaceDebugUSB handleDataForInterfaceFromEndpoint:result:data:length:]
- -[KISInterfaceDebugUSB initWithDebugUSBDevice:deviceManager:debugUSBInterface:interfaceManager:]
- -[KISInterfaceDebugUSB processFullExplore:data:length:]
- -[KISInterfaceDebugUSB processHardwareV1Part1:data:length:]
- -[KISInterfaceDebugUSB processHardwareV1Part2:data:length:]
- -[KISInterfaceDebugUSB processInitialExplore:data:length:]
- -[KISInterfaceDebugUSB processWatchdogChange:data:length:]
- -[KISInterfaceDebugUSB processWatchdogChangePart1:data:length:]
- -[KISInterfaceDebugUSB processWatchdogChangePart2:data:length:]
- -[KISInterfaceDebugUSB processWatchdogChangePart3:data:length:]
- -[KISInterfaceDebugUSB readMemoryFromAddress:length:sequenceID:endpointAddress:portal:payloadWriteFlags:]
- -[KISInterfaceDebugUSB readRegistersFromIndex:count:sequenceID:endpointAddress:portal:]
- -[KISInterfaceDebugUSB registerClient:forEndpoint:]
- -[KISInterfaceDebugUSB sendCommand:length:andReadResponse:responseLength:endpoint:commandResult:responseResult:timeout:]
- -[KISInterfaceDebugUSB sendCommandAsync:length:endpoint:timeout:]
- -[KISInterfaceDebugUSB setTransferResponseBuffer:]
- -[KISInterfaceDebugUSB setTransferResponseFirstWord:]
- -[KISInterfaceDebugUSB setTransferResponseLength:]
- -[KISInterfaceDebugUSB setTransferResponsePending:]
- -[KISInterfaceDebugUSB setTransferResponseResult:]
- -[KISInterfaceDebugUSB setTransferResponseSemaphore:]
- -[KISInterfaceDebugUSB transferCommand:length:endpoint:timeout:]
- -[KISInterfaceDebugUSB transferResponseBuffer]
- -[KISInterfaceDebugUSB transferResponseFirstWord]
- -[KISInterfaceDebugUSB transferResponseLength]
- -[KISInterfaceDebugUSB transferResponsePending]
- -[KISInterfaceDebugUSB transferResponseResult]
- -[KISInterfaceDebugUSB transferResponseSemaphore]
- -[KISInterfaceDebugUSB transferSemaphore]
- -[KISInterfaceDebugUSB writeMemoryFromAddress:length:data:sequenceID:endpointAddress:portal:payloadWriteFlags:]
- -[KISInterfaceDebugUSB writeRegistersFromIndex:count:registers:sequenceID:endpointAddress:portal:]
- -[KISInterfaceDebugUSBClient clearWatchdogStatus:]
- -[KISInterfaceDebugUSBClient commandCompletion]
- -[KISInterfaceDebugUSBClient enablePortal:enable:]
- -[KISInterfaceDebugUSBClient endpointContext]
- -[KISInterfaceDebugUSBClient readMemoryFromAddress:withLength:sequenceID:endpointAddress:toPortal:payloadWriteFlags:]
- -[KISInterfaceDebugUSBClient readRegistersFromIndex:count:sequenceID:endpointAddress:portal:]
- -[KISInterfaceDebugUSBClient registerCallbacks:forEndpoint:]
- -[KISInterfaceDebugUSBClient responseCallback]
- -[KISInterfaceDebugUSBClient sendCommand:length:andReadResponse:responseLength:endpoint:commandResult:responseResult:timeout:]
- -[KISInterfaceDebugUSBClient sendCommandAsync:length:onEndpoint:timeout:]
- -[KISInterfaceDebugUSBClient setCommandCompletion:]
- -[KISInterfaceDebugUSBClient setEndpointContext:]
- -[KISInterfaceDebugUSBClient setResponseCallback:]
- -[KISInterfaceDebugUSBClient writeMemoryFromAddress:withLength:withData:sequenceID:endpointAddress:toPortal:payloadWriteFlags:]
- -[KISInterfaceDebugUSBClient writeRegistersFromIndex:count:registers:sequenceID:endpointAddress:toPortal:]
- -[KISInterfaceDebugUSBInputPipe delegate]
- -[KISInterfaceDebugUSBInputPipe readsActive]
- -[KISInterfaceDebugUSBInputPipe setDelegate:]
- -[KISInterfaceDebugUSBInputPipe setReadsActive:]
- -[KISInterfaceDebugUSBInputPipe startReads]
- -[KISInterfaceListenerDebugUSB initWithDebugUSBInterfaceManager:andDebugUSBDeviceManager:]
- -[KISInterfaceListenerDebugUSB initWithDebugUSBInterfaceManagerClient:andDebugUSBDeviceManager:]
- -[KISInterfaceSnifferListener .cxx_destruct]
- -[KISInterfaceSnifferListener active]
- -[KISInterfaceSnifferListener discoveryCallback]
- -[KISInterfaceSnifferListener discoveryContext]
- -[KISInterfaceSnifferListener handleKISInterfaceAdded:]
- -[KISInterfaceSnifferListener handleKISInterfaceRemoved:]
- -[KISInterfaceSnifferListener initWithKISInterfaceManager:]
- -[KISInterfaceSnifferListener initWithKISInterfaceManagerClient:]
- -[KISInterfaceSnifferListener interfaceKISManagerClient]
- -[KISInterfaceSnifferListener interfaceKISManager]
- -[KISInterfaceSnifferListener interfacesByID]
- -[KISInterfaceSnifferListener notificationQueue]
- -[KISInterfaceSnifferListener performCleanup]
- -[KISInterfaceSnifferListener setDiscoveryCallback:]
- -[KISInterfaceSnifferListener setDiscoveryContext:]
- -[KISInterfaceSnifferListener setTerminationCallback:]
- -[KISInterfaceSnifferListener setTerminationContext:]
- -[KISInterfaceSnifferListener startListeningOnQueue:]
- -[KISInterfaceSnifferListener stopListening]
- -[KISInterfaceSnifferListener terminationCallback]
- -[KISInterfaceSnifferListener terminationContext]
- -[KISSnifferInterface cleanupClient:]
- -[KISSnifferInterface createClientWithDescription:]
- -[KISSnifferInterface createSaveFilePath:kisInterfaceID:]
- -[KISSnifferInterface dumper]
- -[KISSnifferInterface filename]
- -[KISSnifferInterface getID:]
- -[KISSnifferInterface getLocation:]
- -[KISSnifferInterface initWithKISInterfaceID:kisManager:]
- -[KISSnifferInterface initWithKISInterfaceID:kisManager:filePath:]
- -[KISSnifferInterface interfaceID]
- -[KISSnifferInterface kisInterfaceClient]
- -[KISSnifferInterface kisInterface]
- -[KISSnifferInterface kisManagerClient]
- -[KISSnifferInterface kisManager]
- -[KISSnifferInterface locationID]
- -[KISSnifferInterface pcap]
- -[KISSnifferInterface performCleanup]
- -[KISSnifferInterface service]
- -[KISSnifferInterface setKisInterface:]
- -[KISSnifferInterface setKisInterfaceClient:]
- -[KISSnifferInterface setKisManagerClient:]
- -[KISSnifferInterface startWithCompletion:]
- -[KISSnifferInterface stopWithCompletion:]
- -[RSMChannelInterfaceRSM syncReceivedCommandsForChannel:]
- -[RSMInterfaceKIS dcmEndpoint]
- -[RSMInterfaceKIS isWatchdogAvailable]
- OBJC_IVAR_$_KISInterfaceDebugUSB._clientsByEndpoint
- OBJC_IVAR_$_KISInterfaceDebugUSB._transferResponseBuffer
- OBJC_IVAR_$_KISInterfaceDebugUSB._transferResponseFirstWord
- OBJC_IVAR_$_KISInterfaceDebugUSB._transferResponseLength
- OBJC_IVAR_$_KISInterfaceDebugUSB._transferResponsePending
- OBJC_IVAR_$_KISInterfaceDebugUSB._transferResponseResult
- OBJC_IVAR_$_KISInterfaceDebugUSB._transferResponseSemaphore
- OBJC_IVAR_$_KISInterfaceDebugUSB._transferSemaphore
- OBJC_IVAR_$_KISInterfaceDebugUSBClient._commandCompletion
- OBJC_IVAR_$_KISInterfaceDebugUSBClient._endpointContext
- OBJC_IVAR_$_KISInterfaceDebugUSBClient._responseCallback
- OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._delegate
- OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._readsActive
- OBJC_IVAR_$_KISInterfaceSnifferListener._active
- OBJC_IVAR_$_KISInterfaceSnifferListener._interfaceKISManager
- OBJC_IVAR_$_KISInterfaceSnifferListener._interfaceKISManagerClient
- OBJC_IVAR_$_KISInterfaceSnifferListener._interfacesByID
- OBJC_IVAR_$_KISInterfaceSnifferListener._notificationQueue
- OBJC_IVAR_$_KISInterfaceSnifferListener.discoveryCallback
- OBJC_IVAR_$_KISInterfaceSnifferListener.discoveryContext
- OBJC_IVAR_$_KISInterfaceSnifferListener.terminationCallback
- OBJC_IVAR_$_KISInterfaceSnifferListener.terminationContext
- OBJC_IVAR_$_KISSnifferInterface._dumper
- OBJC_IVAR_$_KISSnifferInterface._filename
- OBJC_IVAR_$_KISSnifferInterface._interfaceID
- OBJC_IVAR_$_KISSnifferInterface._kisInterface
- OBJC_IVAR_$_KISSnifferInterface._kisInterfaceClient
- OBJC_IVAR_$_KISSnifferInterface._kisManager
- OBJC_IVAR_$_KISSnifferInterface._kisManagerClient
- OBJC_IVAR_$_KISSnifferInterface._locationID
- OBJC_IVAR_$_KISSnifferInterface._pcap
- OBJC_IVAR_$_KISSnifferInterface._service
- OBJC_IVAR_$_RSMInterfaceKIS._dcmEndpoint
- _OBJC_CLASS_$_KISInterfaceSnifferListener
- _OBJC_CLASS_$_KISSnifferInterface
- _OBJC_METACLASS_$_KISInterfaceSnifferListener
- _OBJC_METACLASS_$_KISSnifferInterface
- __59-[RSMInterfaceKIS initWithKISInterfaceID:kisManager:queue:]_block_invoke.97
- __60-[RSMChannelInterfaceRSM handleCommandResponse:data:length:]_block_invoke.161
- __OBJC_$_INSTANCE_METHODS_KISInterfaceSnifferListener
- __OBJC_$_INSTANCE_METHODS_KISSnifferInterface
- __OBJC_$_INSTANCE_VARIABLES_KISInterfaceSnifferListener
- __OBJC_$_INSTANCE_VARIABLES_KISSnifferInterface
- __OBJC_$_PROP_LIST_KISInterfaceSnifferListener
- __OBJC_$_PROP_LIST_KISSnifferInterface
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_KISInterfaceDebugUSBInputPipeDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_KISInterfaceDebugUSBInputPipeDelegate
- __OBJC_$_PROTOCOL_REFS_KISInterfaceDebugUSBInputPipeDelegate
- __OBJC_CLASS_PROTOCOLS_$_KISInterfaceSnifferListener
- __OBJC_CLASS_PROTOCOLS_$_KISSnifferInterface
- __OBJC_CLASS_RO_$_KISInterfaceSnifferListener
- __OBJC_CLASS_RO_$_KISSnifferInterface
- __OBJC_LABEL_PROTOCOL_$_KISInterfaceDebugUSBInputPipeDelegate
- __OBJC_METACLASS_RO_$_KISInterfaceSnifferListener
- __OBJC_METACLASS_RO_$_KISSnifferInterface
- __OBJC_PROTOCOL_$_KISInterfaceDebugUSBInputPipeDelegate
- ___44-[KISInterfaceSnifferListener stopListening]_block_invoke
- ___55-[KISInterfaceSnifferListener handleKISInterfaceAdded:]_block_invoke
- ___57-[KISInterfaceSnifferListener handleKISInterfaceRemoved:]_block_invoke
- __block_literal_global.5
- _command_completion_callback
- _kis_interface_client_clear_watchdog_status
- _kis_interface_client_register_callbacks_for_endpoint
- _kis_interface_client_send_command_async
- _kis_interface_client_transfer
- _kis_interface_debug_usb_clear_watchdog_status
- _kis_interface_debug_usb_register_callbacks_for_endpoint
- _kis_interface_debug_usb_send_command_async
- _kis_interface_debug_usb_transfer
- _kis_interface_listener_handle_sniffer_interface_added
- _kis_interface_listener_handle_sniffer_interface_removed
- _kis_interface_listener_sniffer_create_with_manager
- _kis_interface_listener_sniffer_create_with_manager_client
- _kis_interface_sniffer_create
- _kis_interface_sniffer_create_with_path
- _kis_interface_sniffer_tap_command
- _objc_msgSend$commandCompletion
- _objc_msgSend$dumper
- _objc_msgSend$enablePortal:enable:
- _objc_msgSend$endpointContext
- _objc_msgSend$handleAsyncCommandCompletion:fromEndpoint:buffer:bytesTransferred:
- _objc_msgSend$handleDataForInterfaceFromEndpoint:result:data:length:
- _objc_msgSend$initWithDebugUSBDevice:deviceManager:debugUSBInterface:interfaceManager:
- _objc_msgSend$initWithDebugUSBInterfaceManager:andDebugUSBDeviceManager:
- _objc_msgSend$initWithDebugUSBInterfaceManagerClient:andDebugUSBDeviceManager:
- _objc_msgSend$initWithKISInterfaceID:kisManager:
- _objc_msgSend$initWithKISInterfaceID:kisManager:filePath:
- _objc_msgSend$initWithKISInterfaceManager:
- _objc_msgSend$interfaceKISManager
- _objc_msgSend$kisInterfaceClient
- _objc_msgSend$locationID
- _objc_msgSend$processFullExplore:data:length:
- _objc_msgSend$processHardwareV1Part1:data:length:
- _objc_msgSend$processHardwareV1Part2:data:length:
- _objc_msgSend$processInitialExplore:data:length:
- _objc_msgSend$processWatchdogChange:data:length:
- _objc_msgSend$processWatchdogChangePart1:data:length:
- _objc_msgSend$processWatchdogChangePart2:data:length:
- _objc_msgSend$processWatchdogChangePart3:data:length:
- _objc_msgSend$readMemoryFromAddress:length:sequenceID:endpointAddress:portal:payloadWriteFlags:
- _objc_msgSend$readMemoryFromAddress:withLength:sequenceID:endpointAddress:toPortal:payloadWriteFlags:
- _objc_msgSend$readRegistersFromIndex:count:sequenceID:endpointAddress:portal:
- _objc_msgSend$registerCallbacks:forEndpoint:
- _objc_msgSend$registerClient:forEndpoint:
- _objc_msgSend$responseCallback
- _objc_msgSend$sendCommand:length:andReadResponse:responseLength:endpoint:commandResult:responseResult:timeout:
- _objc_msgSend$sendCommandAsync:length:endpoint:timeout:
- _objc_msgSend$sendCommandAsync:length:onEndpoint:timeout:
- _objc_msgSend$startReads
- _objc_msgSend$syncReceivedCommandsForChannel:
- _objc_msgSend$transferCommand:length:endpoint:timeout:
- _objc_msgSend$writeMemoryFromAddress:length:data:sequenceID:endpointAddress:portal:payloadWriteFlags:
- _objc_msgSend$writeMemoryFromAddress:withLength:withData:sequenceID:endpointAddress:toPortal:payloadWriteFlags:
- _objc_msgSend$writeRegistersFromIndex:count:registers:sequenceID:endpointAddress:portal:
- _objc_msgSend$writeRegistersFromIndex:count:registers:sequenceID:endpointAddress:toPortal:
- _response_callback
- _rsm_command_completion_callback
- _rsm_response_callback

```
