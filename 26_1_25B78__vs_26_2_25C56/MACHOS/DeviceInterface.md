## DeviceInterface

> `/System/Library/Templates/Data/Library/Apple/System/Library/PrivateFrameworks/DeviceInterface.framework/Versions/A/DeviceInterface`

```diff

-228.40.11.0.0
-  __TEXT.__text: 0x74694
-  __TEXT.__auth_stubs: 0x690
-  __TEXT.__objc_methlist: 0x5e3c
+228.60.11.0.0
+  __TEXT.__text: 0x78aac
+  __TEXT.__auth_stubs: 0x6a0
+  __TEXT.__objc_methlist: 0x624c
   __TEXT.__const: 0x64
-  __TEXT.__cstring: 0x7b47
-  __TEXT.__gcc_except_tab: 0x4e4
-  __TEXT.__unwind_info: 0x1120
+  __TEXT.__cstring: 0x7dc4
+  __TEXT.__gcc_except_tab: 0x4c0
+  __TEXT.__unwind_info: 0x11b8
   __TEXT.__eh_frame: 0xfc
-  __TEXT.__objc_classname: 0xe24
-  __TEXT.__objc_methname: 0xcff3
-  __TEXT.__objc_methtype: 0x56f4
-  __TEXT.__objc_stubs: 0x6480
+  __TEXT.__objc_classname: 0xf21
+  __TEXT.__objc_methname: 0xd5e5
+  __TEXT.__objc_methtype: 0x584c
+  __TEXT.__objc_stubs: 0x66a0
   __DATA_CONST.__got: 0x50
-  __DATA_CONST.__const: 0x60
-  __DATA_CONST.__objc_classlist: 0x320
-  __DATA_CONST.__objc_protolist: 0x60
+  __DATA_CONST.__const: 0x68
+  __DATA_CONST.__objc_classlist: 0x340
+  __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x22d0
-  __AUTH_CONST.__auth_got: 0x358
-  __AUTH_CONST.__auth_ptr: 0x8
+  __DATA_CONST.__objc_selrefs: 0x2368
+  __AUTH_CONST.__auth_got: 0x360
+  __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x870
-  __AUTH_CONST.__cfstring: 0x660
-  __AUTH_CONST.__objc_const: 0xcc60
-  __AUTH.__objc_data: 0x1f40
-  __AUTH.__data: 0x510
+  __AUTH_CONST.__cfstring: 0x6e0
+  __AUTH_CONST.__objc_const: 0xd750
+  __AUTH.__objc_data: 0x2080
+  __AUTH.__data: 0x508
   __DATA.__objc_protorefs: 0x20
-  __DATA.__objc_classrefs: 0x3b0
-  __DATA.__objc_superrefs: 0x310
-  __DATA.__objc_ivar: 0xa98
-  __DATA.__data: 0x510
+  __DATA.__objc_classrefs: 0x3d0
+  __DATA.__objc_superrefs: 0x330
+  __DATA.__objc_ivar: 0xb34
+  __DATA.__data: 0x5d0
   __DATA.__bss: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpcap.A.dylib
-  UUID: 7046BDC4-3615-3E21-8A12-4DF99AE141E2
-  Functions: 2505
-  Symbols:   5059
+  UUID: 79BA6A3C-0DC7-3F89-8C04-C5C8E61CA4FE
+  Functions: 2584
+  Symbols:   5236
   CStrings:  0
 
Symbols:
+ +[DockChannelProbeHubState hubPortMatchingDictionaryForLocation:]
+ -[DockChannelInterfaceProbeSerialState requestSerialInterfaceWithSuffix:permanent:]
+ -[DockChannelInterfaceProbeSerialState revokeRequestSerialInterfaceWithSuffix:]
+ -[DockChannelProbeHubListenerIOUSBHost .cxx_destruct]
+ -[DockChannelProbeHubListenerIOUSBHost active]
+ -[DockChannelProbeHubListenerIOUSBHost deviceQueue]
+ -[DockChannelProbeHubListenerIOUSBHost discoveryCallback]
+ -[DockChannelProbeHubListenerIOUSBHost discoveryContext]
+ -[DockChannelProbeHubListenerIOUSBHost handleDiscoveredHubPortService:]
+ -[DockChannelProbeHubListenerIOUSBHost handleDiscoveredHubService:]
+ -[DockChannelProbeHubListenerIOUSBHost handlePinServiceRemoval:]
+ -[DockChannelProbeHubListenerIOUSBHost handleTerminatedHubService:]
+ -[DockChannelProbeHubListenerIOUSBHost hubDiscoveryIterator]
+ -[DockChannelProbeHubListenerIOUSBHost hubMatchingDictionary]
+ -[DockChannelProbeHubListenerIOUSBHost hubStateByServiceID]
+ -[DockChannelProbeHubListenerIOUSBHost hubTerminationIterator]
+ -[DockChannelProbeHubListenerIOUSBHost initWithSystemServiceController:nexusController:serialManager:serialController:deviceQueue:]
+ -[DockChannelProbeHubListenerIOUSBHost nameForService:]
+ -[DockChannelProbeHubListenerIOUSBHost nexusController]
+ -[DockChannelProbeHubListenerIOUSBHost notificationPort]
+ -[DockChannelProbeHubListenerIOUSBHost notificationQueue]
+ -[DockChannelProbeHubListenerIOUSBHost performCleanup]
+ -[DockChannelProbeHubListenerIOUSBHost probeStateByPinServiceID]
+ -[DockChannelProbeHubListenerIOUSBHost serialController]
+ -[DockChannelProbeHubListenerIOUSBHost serialManager]
+ -[DockChannelProbeHubListenerIOUSBHost serviceWrapperForService:]
+ -[DockChannelProbeHubListenerIOUSBHost setActive:]
+ -[DockChannelProbeHubListenerIOUSBHost setDiscoveryCallback:]
+ -[DockChannelProbeHubListenerIOUSBHost setDiscoveryContext:]
+ -[DockChannelProbeHubListenerIOUSBHost setTerminationCallback:]
+ -[DockChannelProbeHubListenerIOUSBHost setTerminationContext:]
+ -[DockChannelProbeHubListenerIOUSBHost startListeningOnQueue:]
+ -[DockChannelProbeHubListenerIOUSBHost stopListening]
+ -[DockChannelProbeHubListenerIOUSBHost systemServiceController]
+ -[DockChannelProbeHubListenerIOUSBHost terminationCallback]
+ -[DockChannelProbeHubListenerIOUSBHost terminationContext]
+ -[DockChannelProbeHubState .cxx_destruct]
+ -[DockChannelProbeHubState hubPortDiscoveryIterator]
+ -[DockChannelProbeHubState hubPortMatchingDictionary]
+ -[DockChannelProbeHubState initWithOwner:serviceID:location:]
+ -[DockChannelProbeHubState location]
+ -[DockChannelProbeHubState notificationPort]
+ -[DockChannelProbeHubState owner]
+ -[DockChannelProbeHubState serviceID]
+ -[DockChannelProbeHubState startListeningForHubPortsOnNotificationPort:]
+ -[DockChannelProbeHubState stopListeningForHubPorts]
+ -[DockChannelProbeInterface initWithProbeID:baseName:permanentSuffixes:permanentSuffixCount:serialManager:serialController:queue:]
+ -[DockChannelProbeInterface requestSerialInterfaceWithSuffix:permanent:client:]
+ -[DockChannelProbeInterface revokeAllSerialInterfaceRequestsForClient:]
+ -[DockChannelProbeInterface revokeRequestSerialInterfaceWithSuffix:client:]
+ -[DockChannelProbeInterfaceClient requestSerialInterfaceWithSuffix:permanent:]
+ -[DockChannelProbeInterfaceClient revokeAllSerialInterfaceRequests]
+ -[DockChannelProbeInterfaceClient revokeRequestSerialInterfaceWithSuffix:]
+ -[DockChannelProbeNexus probeIDByPinServiceID]
+ -[DockChannelSerialInterfaceController .cxx_destruct]
+ -[DockChannelSerialInterfaceController cancelRequestForInterfaceWithBase:suffix:client:]
+ -[DockChannelSerialInterfaceController cleanupClient:]
+ -[DockChannelSerialInterfaceController clients]
+ -[DockChannelSerialInterfaceController createClientWithDescription:]
+ -[DockChannelSerialInterfaceController createControllerPointer]
+ -[DockChannelSerialInterfaceController handleSerialInterfaceAdded:]
+ -[DockChannelSerialInterfaceController handleSerialInterfaceRemoved:]
+ -[DockChannelSerialInterfaceController implementation]
+ -[DockChannelSerialInterfaceController initWithImplementation:serialInterfaceManager:]
+ -[DockChannelSerialInterfaceController interfaceStateByName]
+ -[DockChannelSerialInterfaceController lock]
+ -[DockChannelSerialInterfaceController nameComponentsForSerialInterface:]
+ -[DockChannelSerialInterfaceController performCleanup]
+ -[DockChannelSerialInterfaceController requestInterfaceWithBase:suffix:nexusID:nexusLocation:portID:portLocation:client:]
+ -[DockChannelSerialInterfaceController serialInterfaceManagerClient]
+ -[DockChannelSerialInterfaceController serialInterfaceManager]
+ -[DockChannelSerialInterfaceController start]
+ -[DockChannelSerialInterfaceController stop]
+ -[DockChannelSerialInterfaceControllerClient .cxx_destruct]
+ -[DockChannelSerialInterfaceControllerClient clientDescription]
+ -[DockChannelSerialInterfaceControllerClient controller]
+ -[DockChannelSerialInterfaceControllerClient initWithController:description:]
+ -[DockChannelSerialInterfaceControllerClient requestInterfaceWithBase:suffix:nexusID:nexusLocation:portID:portLocation:]
+ -[DockChannelSerialInterfaceControllerClient revokeRequestForInterfaceWithBase:suffix:]
+ -[DockChannelSerialInterfaceControllerClient serialInterfacesRequested]
+ -[DockChannelSerialInterfaceControllerIOUserDockChannelSerial createInterfaceWithBase:suffix:nexusID:nexusLocation:portID:portLocation:]
+ -[DockChannelSerialInterfaceControllerIOUserDockChannelSerial terminateInterfaceWithBase:suffix:]
+ -[DockChannelSerialInterfaceControllerInterfaceNameComponents .cxx_destruct]
+ -[DockChannelSerialInterfaceControllerInterfaceNameComponents base]
+ -[DockChannelSerialInterfaceControllerInterfaceNameComponents initWithBase:suffix:]
+ -[DockChannelSerialInterfaceControllerInterfaceNameComponents name]
+ -[DockChannelSerialInterfaceControllerInterfaceNameComponents suffix]
+ -[DockChannelSerialInterfaceControllerInterfaceState .cxx_destruct]
+ -[DockChannelSerialInterfaceControllerInterfaceState clients]
+ -[DockChannelSerialInterfaceControllerInterfaceState initWithNameComponents:nexusID:nexusLocation:portID:portLocation:]
+ -[DockChannelSerialInterfaceControllerInterfaceState nameComponents]
+ -[DockChannelSerialInterfaceControllerInterfaceState nexusID]
+ -[DockChannelSerialInterfaceControllerInterfaceState nexusLocation]
+ -[DockChannelSerialInterfaceControllerInterfaceState portID]
+ -[DockChannelSerialInterfaceControllerInterfaceState portLocation]
+ -[DockChannelSerialInterfaceControllerInterfaceState setStatus:]
+ -[DockChannelSerialInterfaceControllerInterfaceState status]
+ -[KISInterfaceSnifferListener handleKISInterfaceAdded:]
+ -[KISInterfaceSnifferListener handleKISInterfaceRemoved:]
+ -[KISInterfaceSnifferListener initWithKISInterfaceManager:]
+ -[KISInterfaceSnifferListener initWithKISInterfaceManagerClient:]
+ -[KISInterfaceSnifferListener interfaceKISManagerClient]
+ -[KISInterfaceSnifferListener interfaceKISManager]
+ -[KISSnifferInterface cleanupClient:]
+ -[KISSnifferInterface createClientWithDescription:]
+ -[KISSnifferInterface createSaveFilePath:kisInterfaceID:]
+ -[KISSnifferInterface dumper]
+ -[KISSnifferInterface filename]
+ -[KISSnifferInterface getID:]
+ -[KISSnifferInterface getLocation:]
+ -[KISSnifferInterface initWithKISInterfaceID:kisManager:]
+ -[KISSnifferInterface initWithKISInterfaceID:kisManager:filePath:]
+ -[KISSnifferInterface interfaceID]
+ -[KISSnifferInterface kisInterfaceClient]
+ -[KISSnifferInterface kisInterface]
+ -[KISSnifferInterface kisManagerClient]
+ -[KISSnifferInterface kisManager]
+ -[KISSnifferInterface locationID]
+ -[KISSnifferInterface pcap]
+ -[KISSnifferInterface performCleanup]
+ -[KISSnifferInterface service]
+ -[KISSnifferInterface setKisInterface:]
+ -[KISSnifferInterface setKisInterfaceClient:]
+ -[KISSnifferInterface setKisManagerClient:]
+ -[KISSnifferInterface startWithCompletion:]
+ -[KISSnifferInterface stopWithCompletion:]
+ -[ProbeSerialInterfaceState .cxx_destruct]
+ -[ProbeSerialInterfaceState initWithInterface:interfaceID:suffix:]
+ -[ProbeSerialInterfaceState suffix]
+ -[RSMChannelInterfaceRSM handleDoorbellUpdate:doorbellCount:protocolToken:]
+ GCC_except_table29
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._active
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._deviceQueue
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._hubDiscoveryIterator
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._hubMatchingDictionary
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._hubStateByServiceID
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._hubTerminationIterator
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._nexusController
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._notificationPort
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._notificationQueue
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._probeStateByPinServiceID
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._serialController
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._serialManager
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost._systemServiceController
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost.discoveryCallback
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost.discoveryContext
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost.terminationCallback
+ OBJC_IVAR_$_DockChannelProbeHubListenerIOUSBHost.terminationContext
+ OBJC_IVAR_$_DockChannelProbeHubState._hubPortDiscoveryIterator
+ OBJC_IVAR_$_DockChannelProbeHubState._hubPortMatchingDictionary
+ OBJC_IVAR_$_DockChannelProbeHubState._location
+ OBJC_IVAR_$_DockChannelProbeHubState._notificationPort
+ OBJC_IVAR_$_DockChannelProbeHubState._owner
+ OBJC_IVAR_$_DockChannelProbeHubState._serviceID
+ OBJC_IVAR_$_DockChannelProbeNexus._probeIDByPinServiceID
+ OBJC_IVAR_$_DockChannelSerialInterfaceController._clients
+ OBJC_IVAR_$_DockChannelSerialInterfaceController._implementation
+ OBJC_IVAR_$_DockChannelSerialInterfaceController._interfaceStateByName
+ OBJC_IVAR_$_DockChannelSerialInterfaceController._lock
+ OBJC_IVAR_$_DockChannelSerialInterfaceController._serialInterfaceManager
+ OBJC_IVAR_$_DockChannelSerialInterfaceController._serialInterfaceManagerClient
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerClient._clientDescription
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerClient._controller
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerClient._serialInterfacesRequested
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceNameComponents._base
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceNameComponents._name
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceNameComponents._suffix
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceState._clients
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceState._nameComponents
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceState._nexusID
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceState._nexusLocation
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceState._portID
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceState._portLocation
+ OBJC_IVAR_$_DockChannelSerialInterfaceControllerInterfaceState._status
+ OBJC_IVAR_$_KISInterfaceSnifferListener._interfaceKISManager
+ OBJC_IVAR_$_KISInterfaceSnifferListener._interfaceKISManagerClient
+ OBJC_IVAR_$_KISSnifferInterface._dumper
+ OBJC_IVAR_$_KISSnifferInterface._filename
+ OBJC_IVAR_$_KISSnifferInterface._interfaceID
+ OBJC_IVAR_$_KISSnifferInterface._kisInterface
+ OBJC_IVAR_$_KISSnifferInterface._kisInterfaceClient
+ OBJC_IVAR_$_KISSnifferInterface._kisManager
+ OBJC_IVAR_$_KISSnifferInterface._kisManagerClient
+ OBJC_IVAR_$_KISSnifferInterface._locationID
+ OBJC_IVAR_$_KISSnifferInterface._pcap
+ OBJC_IVAR_$_KISSnifferInterface._service
+ OBJC_IVAR_$_ProbeSerialInterfaceState._suffix
+ _CFPreferencesCopyAppValue
+ _OBJC_CLASS_$_DockChannelProbeHubListenerIOUSBHost
+ _OBJC_CLASS_$_DockChannelProbeHubState
+ _OBJC_CLASS_$_DockChannelSerialInterfaceController
+ _OBJC_CLASS_$_DockChannelSerialInterfaceControllerClient
+ _OBJC_CLASS_$_DockChannelSerialInterfaceControllerInterfaceNameComponents
+ _OBJC_CLASS_$_DockChannelSerialInterfaceControllerInterfaceState
+ _OBJC_CLASS_$_KISSnifferInterface
+ _OBJC_CLASS_$_ProbeSerialInterfaceState
+ _OBJC_METACLASS_$_DockChannelProbeHubListenerIOUSBHost
+ _OBJC_METACLASS_$_DockChannelProbeHubState
+ _OBJC_METACLASS_$_DockChannelSerialInterfaceController
+ _OBJC_METACLASS_$_DockChannelSerialInterfaceControllerClient
+ _OBJC_METACLASS_$_DockChannelSerialInterfaceControllerInterfaceNameComponents
+ _OBJC_METACLASS_$_DockChannelSerialInterfaceControllerInterfaceState
+ _OBJC_METACLASS_$_KISSnifferInterface
+ _OBJC_METACLASS_$_ProbeSerialInterfaceState
+ __50-[DockChannelProbeNexus removeProbeWithID:client:]_block_invoke.32
+ __OBJC_$_CLASS_METHODS_DockChannelProbeHubState
+ __OBJC_$_INSTANCE_METHODS_DockChannelProbeHubListenerIOUSBHost
+ __OBJC_$_INSTANCE_METHODS_DockChannelProbeHubState
+ __OBJC_$_INSTANCE_METHODS_DockChannelSerialInterfaceController
+ __OBJC_$_INSTANCE_METHODS_DockChannelSerialInterfaceControllerClient
+ __OBJC_$_INSTANCE_METHODS_DockChannelSerialInterfaceControllerInterfaceNameComponents
+ __OBJC_$_INSTANCE_METHODS_DockChannelSerialInterfaceControllerInterfaceState
+ __OBJC_$_INSTANCE_METHODS_KISSnifferInterface
+ __OBJC_$_INSTANCE_METHODS_ProbeSerialInterfaceState
+ __OBJC_$_INSTANCE_VARIABLES_DockChannelProbeHubListenerIOUSBHost
+ __OBJC_$_INSTANCE_VARIABLES_DockChannelProbeHubState
+ __OBJC_$_INSTANCE_VARIABLES_DockChannelSerialInterfaceController
+ __OBJC_$_INSTANCE_VARIABLES_DockChannelSerialInterfaceControllerClient
+ __OBJC_$_INSTANCE_VARIABLES_DockChannelSerialInterfaceControllerInterfaceNameComponents
+ __OBJC_$_INSTANCE_VARIABLES_DockChannelSerialInterfaceControllerInterfaceState
+ __OBJC_$_INSTANCE_VARIABLES_KISSnifferInterface
+ __OBJC_$_INSTANCE_VARIABLES_ProbeSerialInterfaceState
+ __OBJC_$_PROP_LIST_DockChannelProbeHubListenerIOUSBHost
+ __OBJC_$_PROP_LIST_DockChannelProbeHubState
+ __OBJC_$_PROP_LIST_DockChannelSerialInterfaceController
+ __OBJC_$_PROP_LIST_DockChannelSerialInterfaceControllerClient
+ __OBJC_$_PROP_LIST_DockChannelSerialInterfaceControllerInterfaceNameComponents
+ __OBJC_$_PROP_LIST_DockChannelSerialInterfaceControllerInterfaceState
+ __OBJC_$_PROP_LIST_KISSnifferInterface
+ __OBJC_$_PROP_LIST_ProbeSerialInterfaceState
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_DockChannelProbeHubStateDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_DockChannelSerialInterfaceControllerImplementation
+ __OBJC_$_PROTOCOL_METHOD_TYPES_DockChannelProbeHubStateDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_DockChannelSerialInterfaceControllerImplementation
+ __OBJC_$_PROTOCOL_REFS_DockChannelProbeHubStateDelegate
+ __OBJC_$_PROTOCOL_REFS_DockChannelSerialInterfaceControllerImplementation
+ __OBJC_CLASS_PROTOCOLS_$_DockChannelProbeHubListenerIOUSBHost
+ __OBJC_CLASS_PROTOCOLS_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerial
+ __OBJC_CLASS_PROTOCOLS_$_KISSnifferInterface
+ __OBJC_CLASS_RO_$_DockChannelProbeHubListenerIOUSBHost
+ __OBJC_CLASS_RO_$_DockChannelProbeHubState
+ __OBJC_CLASS_RO_$_DockChannelSerialInterfaceController
+ __OBJC_CLASS_RO_$_DockChannelSerialInterfaceControllerClient
+ __OBJC_CLASS_RO_$_DockChannelSerialInterfaceControllerInterfaceNameComponents
+ __OBJC_CLASS_RO_$_DockChannelSerialInterfaceControllerInterfaceState
+ __OBJC_CLASS_RO_$_KISSnifferInterface
+ __OBJC_CLASS_RO_$_ProbeSerialInterfaceState
+ __OBJC_LABEL_PROTOCOL_$_DockChannelProbeHubStateDelegate
+ __OBJC_LABEL_PROTOCOL_$_DockChannelSerialInterfaceControllerImplementation
+ __OBJC_METACLASS_RO_$_DockChannelProbeHubListenerIOUSBHost
+ __OBJC_METACLASS_RO_$_DockChannelProbeHubState
+ __OBJC_METACLASS_RO_$_DockChannelSerialInterfaceController
+ __OBJC_METACLASS_RO_$_DockChannelSerialInterfaceControllerClient
+ __OBJC_METACLASS_RO_$_DockChannelSerialInterfaceControllerInterfaceNameComponents
+ __OBJC_METACLASS_RO_$_DockChannelSerialInterfaceControllerInterfaceState
+ __OBJC_METACLASS_RO_$_KISSnifferInterface
+ __OBJC_METACLASS_RO_$_ProbeSerialInterfaceState
+ __OBJC_PROTOCOL_$_DockChannelProbeHubStateDelegate
+ __OBJC_PROTOCOL_$_DockChannelSerialInterfaceControllerImplementation
+ ___136-[DockChannelSerialInterfaceControllerIOUserDockChannelSerial createInterfaceWithBase:suffix:nexusID:nexusLocation:portID:portLocation:]_block_invoke
+ ___53-[DockChannelProbeHubListenerIOUSBHost stopListening]_block_invoke
+ ___55-[KISInterfaceSnifferListener handleKISInterfaceAdded:]_block_invoke
+ ___57-[KISInterfaceSnifferListener handleKISInterfaceRemoved:]_block_invoke
+ ___62-[DockChannelProbeHubListenerIOUSBHost startListeningOnQueue:]_block_invoke
+ ___64-[DockChannelProbeHubListenerIOUSBHost handlePinServiceRemoval:]_block_invoke
+ ___75-[RSMChannelInterfaceRSM handleDoorbellUpdate:doorbellCount:protocolToken:]_block_invoke
+ ___97-[DockChannelSerialInterfaceControllerIOUserDockChannelSerial terminateInterfaceWithBase:suffix:]_block_invoke
+ ___chkstk_darwin
+ _dock_channel_probe_hub_listener_iousbhost_create
+ _dock_channel_probe_hub_listener_iousbhost_hub_services_discovered
+ _dock_channel_probe_hub_listener_iousbhost_hub_services_terminated
+ _dock_channel_probe_hub_state_handle_hub_port_added
+ _dock_channel_probe_interface_client_request_serial_interface
+ _dock_channel_probe_interface_client_revoke_all_serial_interface_requests
+ _dock_channel_probe_interface_client_revoke_request_serial_interface
+ _dock_channel_serial_interface_controller_client_objc_functions
+ _dock_channel_serial_interface_controller_client_objc_request_interface
+ _dock_channel_serial_interface_controller_client_objc_revoke_request_interface
+ _dock_channel_serial_interface_controller_client_request_interface
+ _dock_channel_serial_interface_controller_client_revoke_request_interface
+ _dock_channel_serial_interface_controller_objc_cleanup
+ _dock_channel_serial_interface_controller_objc_cleanup_client
+ _dock_channel_serial_interface_controller_objc_create_client
+ _dock_channel_serial_interface_controller_objc_functions
+ _dock_channel_serial_interface_controller_objc_start
+ _dock_channel_serial_interface_controller_objc_stop
+ _dock_channel_serial_interface_controller_serial_interface_added
+ _dock_channel_serial_interface_controller_serial_interface_removed
+ _getFilePath
+ _objc_msgSend$base
+ _objc_msgSend$cancelRequestForInterfaceWithBase:suffix:client:
+ _objc_msgSend$copy
+ _objc_msgSend$createControllerPointer
+ _objc_msgSend$createInterfaceWithBase:suffix:nexusID:nexusLocation:portID:portLocation:
+ _objc_msgSend$createSaveFilePath:kisInterfaceID:
+ _objc_msgSend$handleDiscoveredHubPortService:
+ _objc_msgSend$handleDiscoveredHubService:
+ _objc_msgSend$handleDoorbellUpdate:doorbellCount:protocolToken:
+ _objc_msgSend$handleSerialInterfaceAdded:
+ _objc_msgSend$handleSerialInterfaceRemoved:
+ _objc_msgSend$handleTerminatedHubService:
+ _objc_msgSend$hubPortMatchingDictionaryForLocation:
+ _objc_msgSend$initWithImplementation:serialInterfaceManager:
+ _objc_msgSend$initWithInterface:interfaceID:suffix:
+ _objc_msgSend$initWithKISInterfaceID:kisManager:
+ _objc_msgSend$initWithKISInterfaceID:kisManager:filePath:
+ _objc_msgSend$initWithKISInterfaceManager:
+ _objc_msgSend$initWithNameComponents:nexusID:nexusLocation:portID:portLocation:
+ _objc_msgSend$initWithOwner:serviceID:location:
+ _objc_msgSend$initWithProbeID:baseName:permanentSuffixes:permanentSuffixCount:serialManager:serialController:queue:
+ _objc_msgSend$interfaceKISManager
+ _objc_msgSend$isEqualToNumber:
+ _objc_msgSend$locationID
+ _objc_msgSend$name
+ _objc_msgSend$nameComponentsForSerialInterface:
+ _objc_msgSend$nexusLocation
+ _objc_msgSend$portID
+ _objc_msgSend$portLocation
+ _objc_msgSend$probeIDByPinServiceID
+ _objc_msgSend$requestInterfaceWithBase:suffix:nexusID:nexusLocation:portID:portLocation:
+ _objc_msgSend$requestInterfaceWithBase:suffix:nexusID:nexusLocation:portID:portLocation:client:
+ _objc_msgSend$requestSerialInterfaceWithSuffix:permanent:
+ _objc_msgSend$requestSerialInterfaceWithSuffix:permanent:client:
+ _objc_msgSend$revokeAllSerialInterfaceRequests
+ _objc_msgSend$revokeAllSerialInterfaceRequestsForClient:
+ _objc_msgSend$revokeRequestForInterfaceWithBase:suffix:
+ _objc_msgSend$revokeRequestSerialInterfaceWithSuffix:
+ _objc_msgSend$revokeRequestSerialInterfaceWithSuffix:client:
+ _objc_msgSend$serialInterfacesRequested
+ _objc_msgSend$serviceWrapperForService:
+ _objc_msgSend$setStatus:
+ _objc_msgSend$startListeningForHubPortsOnNotificationPort:
+ _objc_msgSend$status
+ _objc_msgSend$stopListeningForHubPorts
+ _objc_msgSend$terminateInterfaceWithBase:suffix:
- -[DockChannelInterfaceProbeSerialState cleanupSerialInterfaceWithSuffix:]
- -[DockChannelInterfaceProbeSerialState createSerialInterfaceWithSuffix:rxQueueLogSize:txQueueLogSize:permanent:]
- -[DockChannelProbeInterface cleanupAllSerialInterfacesForClient:]
- -[DockChannelProbeInterface cleanupSerialInterface:client:]
- -[DockChannelProbeInterface createSerialInterface:suffix:rxQueueLogSize:txQueueLogSize:client:]
- -[DockChannelProbeInterface initWithProbeID:baseName:serialManager:serialController:queue:]
- -[DockChannelProbeInterfaceClient cleanupAllSerialInterfaces]
- -[DockChannelProbeInterfaceClient cleanupSerialInterface:]
- -[DockChannelProbeInterfaceClient createSerialInterface:suffix:rxQueueLogSize:txQueueLogSize:]
- -[DockChannelProbeNexus probeIDArrayByPinServiceID]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerial cleanupAllInterfacesForClient:]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerial cleanupClient:]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerial cleanupInterfaceWithBase:suffix:client:]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerial clients]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerial createClientWithDescription:]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerial createInterfaceWithBase:suffix:rxQueueLogSize:txQueueLogSize:nexusID:nexusLocation:portID:portLocation:client:]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient .cxx_destruct]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient callbacksForBase]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient cleanupAllInterfaces]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient cleanupInterfaceWithBase:suffix:]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient clientDescription]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient controller]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient createInterfaceWithBase:suffix:rxQueueLogSize:txQueueLogSize:nexusID:nexusLocation:portID:portLocation:]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient initWithController:description:]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient listening]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient setCallbacksForBase:]
- -[DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient setListening:]
- -[KISInterfaceSniffer cleanupClient:]
- -[KISInterfaceSniffer createClientWithDescription:]
- -[KISInterfaceSniffer createSaveFilePath:]
- -[KISInterfaceSniffer dumper]
- -[KISInterfaceSniffer filename]
- -[KISInterfaceSniffer getID:]
- -[KISInterfaceSniffer initWithInterface:]
- -[KISInterfaceSniffer initWithInterface:filePath:]
- -[KISInterfaceSniffer interfaceID]
- -[KISInterfaceSniffer pcap]
- -[KISInterfaceSniffer performCleanup]
- -[KISInterfaceSniffer service]
- -[KISInterfaceSniffer startWithCompletion:]
- -[KISInterfaceSniffer stopWithCompletion:]
- -[KISInterfaceSnifferListener handleInterfaceSnifferAdded:]
- -[KISInterfaceSnifferListener handleInterfaceSnifferRemoved:]
- -[KISInterfaceSnifferListener initWithInterfaceSnifferManager:]
- -[KISInterfaceSnifferListener initWithInterfaceSnifferManagerClient:]
- -[KISInterfaceSnifferListener interfaceSnifferManagerClient]
- -[KISInterfaceSnifferListener interfaceSnifferManager]
- -[RSMChannelInterfaceRSM handleDoorbellUpdate:doorbellCount:]
- -[SerialInterfaceNameComponents .cxx_destruct]
- -[SerialInterfaceNameComponents base]
- -[SerialInterfaceNameComponents initWithBase:suffix:]
- -[SerialInterfaceNameComponents name]
- -[SerialInterfaceNameComponents suffix]
- -[SerialInterfaceState .cxx_destruct]
- -[SerialInterfaceState initWithInterface:interfaceID:nameComponents:]
- -[SerialInterfaceState nameComponents]
- GCC_except_table24
- GCC_except_table34
- OBJC_IVAR_$_DockChannelProbeNexus._probeIDArrayByPinServiceID
- OBJC_IVAR_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerial._clients
- OBJC_IVAR_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient._callbacksForBase
- OBJC_IVAR_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient._clientDescription
- OBJC_IVAR_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient._controller
- OBJC_IVAR_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient._listening
- OBJC_IVAR_$_KISInterfaceSniffer._dumper
- OBJC_IVAR_$_KISInterfaceSniffer._filename
- OBJC_IVAR_$_KISInterfaceSniffer._interfaceID
- OBJC_IVAR_$_KISInterfaceSniffer._pcap
- OBJC_IVAR_$_KISInterfaceSniffer._service
- OBJC_IVAR_$_KISInterfaceSnifferListener._interfaceSnifferManager
- OBJC_IVAR_$_KISInterfaceSnifferListener._interfaceSnifferManagerClient
- OBJC_IVAR_$_SerialInterfaceNameComponents._base
- OBJC_IVAR_$_SerialInterfaceNameComponents._name
- OBJC_IVAR_$_SerialInterfaceNameComponents._suffix
- OBJC_IVAR_$_SerialInterfaceState._nameComponents
- _OBJC_CLASS_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient
- _OBJC_CLASS_$_KISInterfaceSniffer
- _OBJC_CLASS_$_SerialInterfaceNameComponents
- _OBJC_CLASS_$_SerialInterfaceState
- _OBJC_METACLASS_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient
- _OBJC_METACLASS_$_KISInterfaceSniffer
- _OBJC_METACLASS_$_SerialInterfaceNameComponents
- _OBJC_METACLASS_$_SerialInterfaceState
- __50-[DockChannelProbeNexus removeProbeWithID:client:]_block_invoke.33
- __OBJC_$_INSTANCE_METHODS_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient
- __OBJC_$_INSTANCE_METHODS_KISInterfaceSniffer
- __OBJC_$_INSTANCE_METHODS_SerialInterfaceNameComponents
- __OBJC_$_INSTANCE_METHODS_SerialInterfaceState
- __OBJC_$_INSTANCE_VARIABLES_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient
- __OBJC_$_INSTANCE_VARIABLES_KISInterfaceSniffer
- __OBJC_$_INSTANCE_VARIABLES_SerialInterfaceNameComponents
- __OBJC_$_INSTANCE_VARIABLES_SerialInterfaceState
- __OBJC_$_PROP_LIST_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient
- __OBJC_$_PROP_LIST_KISInterfaceSniffer
- __OBJC_$_PROP_LIST_SerialInterfaceNameComponents
- __OBJC_$_PROP_LIST_SerialInterfaceState
- __OBJC_CLASS_PROTOCOLS_$_KISInterfaceSniffer
- __OBJC_CLASS_RO_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient
- __OBJC_CLASS_RO_$_KISInterfaceSniffer
- __OBJC_CLASS_RO_$_SerialInterfaceNameComponents
- __OBJC_CLASS_RO_$_SerialInterfaceState
- __OBJC_METACLASS_RO_$_DockChannelSerialInterfaceControllerIOUserDockChannelSerialClient
- __OBJC_METACLASS_RO_$_KISInterfaceSniffer
- __OBJC_METACLASS_RO_$_SerialInterfaceNameComponents
- __OBJC_METACLASS_RO_$_SerialInterfaceState
- ___102-[DockChannelSerialInterfaceControllerIOUserDockChannelSerial cleanupInterfaceWithBase:suffix:client:]_block_invoke
- ___173-[DockChannelSerialInterfaceControllerIOUserDockChannelSerial createInterfaceWithBase:suffix:rxQueueLogSize:txQueueLogSize:nexusID:nexusLocation:portID:portLocation:client:]_block_invoke
- ___59-[KISInterfaceSnifferListener handleInterfaceSnifferAdded:]_block_invoke
- ___61-[KISInterfaceSnifferListener handleInterfaceSnifferRemoved:]_block_invoke
- ___61-[RSMChannelInterfaceRSM handleDoorbellUpdate:doorbellCount:]_block_invoke
- ___77-[DockChannelSerialInterfaceControllerIOUserDockChannelSerial cleanupClient:]_block_invoke
- ___91-[DockChannelSerialInterfaceControllerIOUserDockChannelSerial createClientWithDescription:]_block_invoke
- ___93-[DockChannelSerialInterfaceControllerIOUserDockChannelSerial cleanupAllInterfacesForClient:]_block_invoke
- _dock_channel_probe_interface_client_cleanup_all_serial_interfaces
- _dock_channel_probe_interface_client_cleanup_serial_interface
- _dock_channel_probe_interface_client_create_serial_interface
- _dock_channel_serial_interface_controller_client_cleanup_all_interfaces
- _dock_channel_serial_interface_controller_client_cleanup_interface
- _dock_channel_serial_interface_controller_client_create_interface
- _dock_channel_serial_interface_controller_client_iouserdockchannelserial_functions
- _dock_channel_serial_interface_controller_iouserdockchannelserial_cleanup
- _dock_channel_serial_interface_controller_iouserdockchannelserial_cleanup_all_interfaces
- _dock_channel_serial_interface_controller_iouserdockchannelserial_cleanup_client
- _dock_channel_serial_interface_controller_iouserdockchannelserial_cleanup_interface
- _dock_channel_serial_interface_controller_iouserdockchannelserial_create_client
- _dock_channel_serial_interface_controller_iouserdockchannelserial_create_interface
- _dock_channel_serial_interface_controller_iouserdockchannelserial_functions
- _dock_channel_serial_interface_controller_iouserdockchannelserial_start
- _dock_channel_serial_interface_controller_iouserdockchannelserial_stop
- _objc_msgSend$addObjectsFromArray:
- _objc_msgSend$arrayWithArray:
- _objc_msgSend$cleanupAllInterfaces
- _objc_msgSend$cleanupAllInterfacesForClient:
- _objc_msgSend$cleanupAllSerialInterfaces
- _objc_msgSend$cleanupAllSerialInterfacesForClient:
- _objc_msgSend$cleanupInterfaceWithBase:suffix:
- _objc_msgSend$cleanupInterfaceWithBase:suffix:client:
- _objc_msgSend$cleanupSerialInterface:
- _objc_msgSend$cleanupSerialInterface:client:
- _objc_msgSend$cleanupSerialInterfaceWithSuffix:
- _objc_msgSend$createInterfaceWithBase:suffix:rxQueueLogSize:txQueueLogSize:nexusID:nexusLocation:portID:portLocation:
- _objc_msgSend$createInterfaceWithBase:suffix:rxQueueLogSize:txQueueLogSize:nexusID:nexusLocation:portID:portLocation:client:
- _objc_msgSend$createSaveFilePath:
- _objc_msgSend$createSerialInterface:suffix:rxQueueLogSize:txQueueLogSize:
- _objc_msgSend$createSerialInterface:suffix:rxQueueLogSize:txQueueLogSize:client:
- _objc_msgSend$createSerialInterfaceWithSuffix:rxQueueLogSize:txQueueLogSize:permanent:
- _objc_msgSend$handleDoorbellUpdate:doorbellCount:
- _objc_msgSend$handleInterfaceSnifferAdded:
- _objc_msgSend$handleInterfaceSnifferRemoved:
- _objc_msgSend$initWithInterface:
- _objc_msgSend$initWithInterface:filePath:
- _objc_msgSend$initWithInterface:interfaceID:nameComponents:
- _objc_msgSend$initWithInterfaceSnifferManager:
- _objc_msgSend$initWithInterfaceSnifferManagerClient:
- _objc_msgSend$initWithProbeID:baseName:serialManager:serialController:queue:
- _objc_msgSend$interfaceSnifferManagerClient
- _objc_msgSend$nameComponents
- _objc_msgSend$probeIDArrayByPinServiceID

```
