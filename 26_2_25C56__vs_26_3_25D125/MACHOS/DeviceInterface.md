## DeviceInterface

> `/System/Library/Templates/Data/Library/Apple/System/Library/PrivateFrameworks/DeviceInterface.framework/Versions/A/DeviceInterface`

```diff

-228.60.11.0.0
-  __TEXT.__text: 0x78aac
-  __TEXT.__auth_stubs: 0x6a0
-  __TEXT.__objc_methlist: 0x624c
+228.80.8.0.0
+  __TEXT.__text: 0x7d538
+  __TEXT.__auth_stubs: 0x6d0
+  __TEXT.__objc_methlist: 0x63cc
   __TEXT.__const: 0x64
-  __TEXT.__cstring: 0x7dc4
-  __TEXT.__gcc_except_tab: 0x4c0
-  __TEXT.__unwind_info: 0x11b8
+  __TEXT.__cstring: 0x8121
+  __TEXT.__gcc_except_tab: 0x4d4
+  __TEXT.__unwind_info: 0x11d8
   __TEXT.__eh_frame: 0xfc
-  __TEXT.__objc_classname: 0xf21
-  __TEXT.__objc_methname: 0xd5e5
-  __TEXT.__objc_methtype: 0x584c
-  __TEXT.__objc_stubs: 0x66a0
-  __DATA_CONST.__got: 0x50
+  __TEXT.__objc_classname: 0xf48
+  __TEXT.__objc_methname: 0xd832
+  __TEXT.__objc_methtype: 0x550a
+  __TEXT.__objc_stubs: 0x69e0
+  __DATA_CONST.__got: 0x60
   __DATA_CONST.__const: 0x68
-  __DATA_CONST.__objc_classlist: 0x340
-  __DATA_CONST.__objc_protolist: 0x70
+  __DATA_CONST.__objc_classlist: 0x348
+  __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2368
-  __AUTH_CONST.__auth_got: 0x360
+  __DATA_CONST.__objc_selrefs: 0x2440
+  __AUTH_CONST.__auth_got: 0x378
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x870
-  __AUTH_CONST.__cfstring: 0x6e0
-  __AUTH_CONST.__objc_const: 0xd750
-  __AUTH.__objc_data: 0x2080
-  __AUTH.__data: 0x508
+  __AUTH_CONST.__const: 0x880
+  __AUTH_CONST.__cfstring: 0x720
+  __AUTH_CONST.__objc_const: 0xd8a0
+  __AUTH.__objc_data: 0x20d0
+  __AUTH.__data: 0x510
   __DATA.__objc_protorefs: 0x20
-  __DATA.__objc_classrefs: 0x3d0
-  __DATA.__objc_superrefs: 0x330
-  __DATA.__objc_ivar: 0xb34
-  __DATA.__data: 0x5d0
+  __DATA.__objc_classrefs: 0x3d8
+  __DATA.__objc_superrefs: 0x338
+  __DATA.__objc_ivar: 0xb40
+  __DATA.__data: 0x630
   __DATA.__bss: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpcap.A.dylib
-  UUID: 79BA6A3C-0DC7-3F89-8C04-C5C8E61CA4FE
-  Functions: 2584
-  Symbols:   5236
+  UUID: BDEFFF65-1F4F-3952-801B-79DF28DE3241
+  Functions: 2620
+  Symbols:   5318
   CStrings:  0
 
Symbols:
+ -[DebugUSBDeviceInterfaceListenerIOUSBHost handleInterestNotificationForService:messageType:messageArgument:]
+ -[DebugUSBDeviceInterfaceListenerIOUSBHost interestNotificationMap]
+ -[DebugUSBInterfaceIOUSBHost abortTransfersOnEndpoint:]
+ -[DebugUSBInterfaceIOUSBHostClient abortTransfersOnEndpoint:]
+ -[DebugUSBInterfaceListenerIOUSBHost handleInterestNotificationForService:messageType:messageArgument:]
+ -[DebugUSBInterfaceListenerIOUSBHost interestNotificationMap]
+ -[DeviceInterfaceClientXPCServer initWithListener:andManager:]
+ -[DeviceInterfaceClientXPCServer startListeningForDevices]
+ -[DockChannelInterfaceKISPAM agent0InterruptControl]
+ -[DockChannelInterfaceKISPAM applyPPMDockChannelWorkaround:enable:]
+ -[DockChannelInterfaceKISPAM enablePPM]
+ -[DockChannelInterfaceKISPAM ppmState]
+ -[DockChannelInterfaceKISPAM setAgent0InterruptControl:]
+ -[DockChannelInterfaceKISPAM setPpmState:]
+ -[DockChannelPPMState .cxx_destruct]
+ -[DockChannelPPMState connectedChannels]
+ -[DockChannelPPMState copyWithZone:]
+ -[DockChannelPPMState description]
+ -[DockChannelPPMState enabledChannelsMask]
+ -[DockChannelPPMState enabledChannels]
+ -[DockChannelPPMState hash]
+ -[DockChannelPPMState initWithPPMAvailable:]
+ -[DockChannelPPMState initWithPPMAvailable:ppmInitialized:enabledChannels:connectedChannels:throttledChannels:]
+ -[DockChannelPPMState init]
+ -[DockChannelPPMState isEqual:]
+ -[DockChannelPPMState ppmAvailable]
+ -[DockChannelPPMState ppmInitialized]
+ -[DockChannelPPMState stateByConnectingChannel:]
+ -[DockChannelPPMState stateByConnectingChannels:]
+ -[DockChannelPPMState stateByDisablingChannel:]
+ -[DockChannelPPMState stateByDisablingChannels:]
+ -[DockChannelPPMState stateByDisconnectingChannel:]
+ -[DockChannelPPMState stateByDisconnectingChannels:]
+ -[DockChannelPPMState stateByEnablingChannel:]
+ -[DockChannelPPMState stateByEnablingChannels:]
+ -[DockChannelPPMState stateByInitializingPPM]
+ -[DockChannelPPMState stateByThrottlingChannel:]
+ -[DockChannelPPMState stateByThrottlingChannels:]
+ -[DockChannelPPMState stateByUnthrottlingChannel:]
+ -[DockChannelPPMState stateByUnthrottlingChannels:]
+ -[DockChannelPPMState throttledChannels]
+ -[DockChannelProbeHubListenerIOUSBHost handleInterestNotificationForService:messageType:messageArgument:]
+ -[DockChannelProbeHubListenerIOUSBHost interestNotificationByServiceID]
+ -[DockChannelSerialInterfaceController namesByInterfaceID]
+ -[DockChannelSerialInterfaceListenerIOUserDockChannelSerial handleInterestNotificationForService:messageType:messageArgument:]
+ -[DockChannelSerialInterfaceListenerIOUserDockChannelSerial interestNotificationMap]
+ -[KISInterfaceDebugUSBBuffer performCleanup]
+ -[KISInterfaceDebugUSBInputPipe abortReads]
+ -[KISInterfaceDebugUSBInputPipe dealloc]
+ -[KISInterfaceDebugUSBInputPipe initWithInterfaceManager:interfaceID:endpointAddress:bufferCount:bufferSize:]
+ -[KISInterfaceDebugUSBInputPipe interfaceID]
+ -[KISInterfaceDebugUSBInputPipe interfaceInactive]
+ -[KISInterfaceDebugUSBInputPipe interfaceManagerClient]
+ -[KISInterfaceDebugUSBInputPipe interfaceManager]
+ -[KISInterfaceDebugUSBInputPipe interface]
+ -[KISInterfaceDebugUSBInputPipe lock]
+ -[KISInterfaceDebugUSBInputPipe performCleanup]
+ -[KISInterfaceDebugUSBInputPipe readsActive]
+ -[KISInterfaceDebugUSBInputPipe setInterfaceInactive:]
+ -[KISInterfaceDebugUSBInputPipe setInterfaceManagerClient:]
+ -[KISInterfaceDebugUSBInputPipe setReadsActive:]
+ -[KISInterfaceDebugUSBInputPipe startReads]
+ -[KISInterfaceDebugUSBInputPipe stopReads]
+ -[RSMChannelSystemInterfaceListenerAppleRSMChannel handleInterestNotificationForService:messageType:messageArgument:]
+ -[RSMChannelSystemInterfaceListenerAppleRSMChannel interestNotificationMap]
+ GCC_except_table20
+ OBJC_IVAR_$_DebugUSBDeviceInterfaceListenerIOUSBHost._interestNotificationMap
+ OBJC_IVAR_$_DebugUSBInterfaceListenerIOUSBHost._interestNotificationMap
+ OBJC_IVAR_$_DockChannelInterfaceKISPAM._agent0InterruptControl
+ OBJC_IVAR_$_DockChannelInterfaceKISPAM._ppmState
+ OBJC_IVAR_$_DockChannelPPMState._connectedChannels
+ OBJC_IVAR_$_DockChannelPPMState._enabledChannels
+ OBJC_IVAR_$_DockChannelPPMState._ppmAvailable
+ OBJC_IVAR_$_DockChannelPPMState._ppmInitialized
+ OBJC_IVAR_$_DockChannelPPMState._throttledChannels
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._interestNotificationByServiceID
+ OBJC_IVAR_$_DockChannelSerialInterfaceController._namesByInterfaceID
+ OBJC_IVAR_$_DockChannelSerialInterfaceListenerIOUserDockChannelSerial._interestNotificationMap
+ OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._interface
+ OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._interfaceID
+ OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._interfaceInactive
+ OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._interfaceManager
+ OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._interfaceManagerClient
+ OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._lock
+ OBJC_IVAR_$_KISInterfaceDebugUSBInputPipe._readsActive
+ OBJC_IVAR_$_RSMChannelSystemInterfaceListenerAppleRSMChannel._interestNotificationMap
+ _NSCocoaErrorDomain
+ _NSStringFromClass
+ _OBJC_CLASS_$_DockChannelPPMState
+ _OBJC_METACLASS_$_DockChannelPPMState
+ _SANDBOX_CHECK_NO_REPORT
+ __43-[TADFUTransportClient initWithConnection:]_block_invoke.68
+ __43-[TADFUTransportClient initWithConnection:]_block_invoke.73
+ __OBJC_$_INSTANCE_METHODS_DockChannelPPMState
+ __OBJC_$_INSTANCE_VARIABLES_DockChannelPPMState
+ __OBJC_$_PROP_LIST_DockChannelPPMState
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCopying
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCopying
+ __OBJC_CLASS_PROTOCOLS_$_DockChannelPPMState
+ __OBJC_CLASS_RO_$_DockChannelPPMState
+ __OBJC_LABEL_PROTOCOL_$_NSCopying
+ __OBJC_METACLASS_RO_$_DockChannelPPMState
+ __OBJC_PROTOCOL_$_NSCopying
+ ___57-[DockChannelInterfaceKISPAM handleHangUpEventOnChannel:]_block_invoke
+ ___58-[DeviceInterfaceClientXPCServer startListeningForDevices]_block_invoke
+ ___58-[DockChannelInterfaceKISPAM handleConnectEventOnChannel:]_block_invoke
+ ___74-[DockChannelInterfaceKISPAM handleWatermarkEventOnChannel:highWatermark:]_block_invoke
+ ___block_descriptor_40_e8_32r_e17_v16?0"NSError"8l
+ ___block_descriptor_40_e8_32r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48w_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48w
+ ___destroy_helper_block_e8_32s40s48w
+ _debug_usb_device_interface_listener_iousbhost_services_interest_callback
+ _debug_usb_interface_client_abort_transfers
+ _debug_usb_interface_iousbhost_abort_transfers
+ _debug_usb_interface_listener_iousbhost_services_interest_callback
+ _device_interface_client_transport_server_create_with_listener_and_manager
+ _dock_channel_probe_hub_listener_iousbhost_hub_services_interest_callback
+ _dock_channel_serial_interface_listener_iouserdockchannelserial_services_interest_callback
+ _getpid
+ _objc_msgSend$abortReads
+ _objc_msgSend$abortTransfersOnEndpoint:
+ _objc_msgSend$abortWithOption:error:
+ _objc_msgSend$applyPPMDockChannelWorkaround:enable:
+ _objc_msgSend$connectedChannels
+ _objc_msgSend$currentConnection
+ _objc_msgSend$domain
+ _objc_msgSend$enablePPM
+ _objc_msgSend$enabledChannels
+ _objc_msgSend$enabledChannelsMask
+ _objc_msgSend$hash
+ _objc_msgSend$initWithInterfaceManager:interfaceID:endpointAddress:bufferCount:bufferSize:
+ _objc_msgSend$initWithPPMAvailable:
+ _objc_msgSend$initWithPPMAvailable:ppmInitialized:enabledChannels:connectedChannels:throttledChannels:
+ _objc_msgSend$isEqualToSet:
+ _objc_msgSend$minusSet:
+ _objc_msgSend$mutableCopy
+ _objc_msgSend$nameComponents
+ _objc_msgSend$ppmAvailable
+ _objc_msgSend$ppmInitialized
+ _objc_msgSend$ppmState
+ _objc_msgSend$serviceName
+ _objc_msgSend$setByAddingObject:
+ _objc_msgSend$startReads
+ _objc_msgSend$stateByConnectingChannel:
+ _objc_msgSend$stateByDisablingChannel:
+ _objc_msgSend$stateByDisconnectingChannel:
+ _objc_msgSend$stateByEnablingChannel:
+ _objc_msgSend$stateByEnablingChannels:
+ _objc_msgSend$stateByInitializingPPM
+ _objc_msgSend$stateByThrottlingChannel:
+ _objc_msgSend$stateByUnthrottlingChannel:
+ _objc_msgSend$stopReads
+ _objc_msgSend$throttledChannels
+ _objc_msgSend$unionSet:
+ _rsm_channel_system_interface_listener_applersmchannel_services_interest_callback
+ _sandbox_check
- -[DebugUSBDeviceInterfaceIOUSBHostClient externalInterfacePointer]
- -[DebugUSBDeviceInterfaceIOUSBHostClient externalInterface]
- -[DebugUSBDeviceInterfaceListenerIOUSBHost terminationIterator]
- -[DebugUSBInterfaceIOUSBHostClient externalInterfacePointer]
- -[DebugUSBInterfaceIOUSBHostClient externalInterface]
- -[DebugUSBInterfaceListenerIOUSBHost terminationIterator]
- -[DeviceInterface externalInterface]
- -[DeviceInterfaceClientXPCServer activeConnection]
- -[DeviceInterfaceClientXPCServer initWithManager:]
- -[DeviceInterfaceClientXPCServer pingActiveClient]
- -[DeviceInterfaceClientXPCServer pingAllClients]
- -[DeviceInterfaceClientXPCServer setActiveConnection:]
- -[DockChannelInfo cachedRSTAT]
- -[DockChannelInfo setCachedRSTAT:]
- -[DockChannelInterfaceKISPAM applyPPMDockChannelWorkaround:]
- -[DockChannelInterfaceKISPAM dockChannelsWithBackPressure]
- -[DockChannelInterfaceKISPAM dockChannelsWithPush]
- -[DockChannelInterfaceKISPAM enablePPM:]
- -[DockChannelInterfaceKISPAM platformRequiresPolling]
- -[DockChannelInterfaceKISPAM ppmEnabledDockChannels]
- -[DockChannelInterfaceKISPAM ppmEnabled]
- -[DockChannelInterfaceKISPAM setDockChannelsWithBackPressure:]
- -[DockChannelInterfaceKISPAM setDockChannelsWithPush:]
- -[DockChannelInterfaceKISPAM setPlatformRequiresPolling:]
- -[DockChannelInterfaceKISPAM setPpmEnabled:]
- -[DockChannelInterfaceKISPAM setPpmEnabledDockChannels:]
- -[DockChannelProbeHubListenerIOUSBHost hubTerminationIterator]
- -[DockChannelSerialInterfaceController nameComponentsForSerialInterface:]
- -[DockChannelSerialInterfaceListenerIOUserDockChannelSerial terminationIterator]
- -[ExternalInterfaceKISClient externalInterfacePointer]
- -[ExternalInterfaceKISClient externalInterface]
- -[KISInterfaceDebugUSBClient externalInterfacePointer]
- -[KISInterfaceDebugUSBClient externalInterface]
- -[KISInterfaceDebugUSBInputPipe initWithInterfaceClient:endpointAddress:bufferCount:bufferSize:]
- -[RSMChannelSystemInterfaceListenerAppleRSMChannel terminationIterator]
- GCC_except_table7
- OBJC_IVAR_$_DebugUSBDeviceInterfaceIOUSBHostClient._externalInterface
- OBJC_IVAR_$_DebugUSBDeviceInterfaceListenerIOUSBHost._terminationIterator
- OBJC_IVAR_$_DebugUSBInterfaceIOUSBHostClient._externalInterface
- OBJC_IVAR_$_DebugUSBInterfaceListenerIOUSBHost._terminationIterator
- OBJC_IVAR_$_DeviceInterface._externalInterface
- OBJC_IVAR_$_DeviceInterfaceClientXPCServer._activeConnection
- OBJC_IVAR_$_DockChannelInfo._cachedRSTAT
- OBJC_IVAR_$_DockChannelInterfaceKISPAM._dockChannelsWithBackPressure
- OBJC_IVAR_$_DockChannelInterfaceKISPAM._dockChannelsWithPush
- OBJC_IVAR_$_DockChannelInterfaceKISPAM._platformRequiresPolling
- OBJC_IVAR_$_DockChannelInterfaceKISPAM._ppmEnabled
- OBJC_IVAR_$_DockChannelInterfaceKISPAM._ppmEnabledDockChannels
- OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._hubTerminationIterator
- OBJC_IVAR_$_DockChannelSerialInterfaceListenerIOUserDockChannelSerial._terminationIterator
- OBJC_IVAR_$_ExternalInterfaceKISClient._externalInterface
- OBJC_IVAR_$_KISInterfaceDebugUSBClient._externalInterface
- OBJC_IVAR_$_RSMChannelSystemInterfaceListenerAppleRSMChannel._terminationIterator
- __69-[DeviceInterfaceClientXPCServer listener:shouldAcceptNewConnection:]_block_invoke.83
- ___48-[DeviceInterfaceClientXPCServer pingAllClients]_block_invoke
- ___50-[DeviceInterfaceClientXPCServer pingActiveClient]_block_invoke
- ___block_descriptor_40_e8_32s_e17_v16?0"NSError"8l
- ___block_descriptor_72_e8_32s40s48s56w_e5_v8?0l
- ___copy_helper_block_e8_32s40s48s56w
- ___destroy_helper_block_e8_32s40s48s56w
- _debug_usb_device_interface_listener_iousbhost_services_terminated
- _debug_usb_interface_listener_iousbhost_services_terminated
- _dock_channel_probe_hub_listener_iousbhost_hub_services_terminated
- _dock_channel_serial_interface_listener_iouserdockchannelserial_services_terminated
- _objc_msgSend$applyPPMDockChannelWorkaround:
- _objc_msgSend$enablePPM:
- _objc_msgSend$externalInterfacePointer
- _objc_msgSend$initWithInterfaceClient:endpointAddress:bufferCount:bufferSize:
- _objc_msgSend$nameComponentsForSerialInterface:
- _objc_msgSend$platformRequiresPolling
- _objc_msgSend$ppmEnabled
- _objc_msgSend$setActiveConnection:
- _objc_msgSend$testClientPing
- _rsm_channel_system_interface_listener_applersmchannel_terminated

```
