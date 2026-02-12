## MatterPlugin

> `/System/Library/PrivateFrameworks/MatterPlugin.framework/Versions/A/MatterPlugin`

```diff

-68.1.1.0.0
-  __TEXT.__text: 0x4d2e8
+73.0.0.0.0
+  __TEXT.__text: 0x4fc38
   __TEXT.__auth_stubs: 0x5d0
-  __TEXT.__objc_methlist: 0x46e4
+  __TEXT.__objc_methlist: 0x484c
   __TEXT.__const: 0xf8
-  __TEXT.__cstring: 0x123d
-  __TEXT.__oslogstring: 0x53f4
-  __TEXT.__gcc_except_tab: 0x1d14
-  __TEXT.__unwind_info: 0x1188
-  __TEXT.__objc_classname: 0x9a2
-  __TEXT.__objc_methname: 0x77ce
-  __TEXT.__objc_methtype: 0x15d8
-  __TEXT.__objc_stubs: 0x5ae0
-  __DATA_CONST.__got: 0x440
-  __DATA_CONST.__const: 0x210
-  __DATA_CONST.__objc_classlist: 0x218
+  __TEXT.__cstring: 0x1337
+  __TEXT.__oslogstring: 0x56da
+  __TEXT.__gcc_except_tab: 0x1f00
+  __TEXT.__unwind_info: 0x1220
+  __TEXT.__objc_classname: 0x9c0
+  __TEXT.__objc_methname: 0x79b7
+  __TEXT.__objc_methtype: 0x15e8
+  __TEXT.__objc_stubs: 0x5d00
+  __DATA_CONST.__got: 0x458
+  __DATA_CONST.__const: 0x1c0
+  __DATA_CONST.__objc_classlist: 0x220
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1b98
-  __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x180
+  __DATA_CONST.__objc_selrefs: 0x1c20
+  __DATA_CONST.__objc_protorefs: 0x28
+  __DATA_CONST.__objc_superrefs: 0x188
   __DATA_CONST.__objc_arraydata: 0x40
   __AUTH_CONST.__auth_got: 0x2f8
-  __AUTH_CONST.__const: 0xa00
-  __AUTH_CONST.__cfstring: 0x1980
-  __AUTH_CONST.__objc_const: 0x6798
+  __AUTH_CONST.__const: 0xa40
+  __AUTH_CONST.__cfstring: 0x1a40
+  __AUTH_CONST.__objc_const: 0x69b8
   __AUTH_CONST.__objc_intobj: 0x438
   __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH.__objc_data: 0x1400
-  __DATA.__objc_ivar: 0x36c
+  __AUTH.__objc_data: 0x1450
+  __DATA.__objc_ivar: 0x384
   __DATA.__data: 0x600
   __DATA.__bss: 0x80
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0xf0
-  __DATA_DIRTY.__bss: 0x70
+  __DATA_DIRTY.__bss: 0x80
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Matter.framework/Versions/A/Matter

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9C7904C3-1C03-396A-BC23-9C8DDE58DE99
-  Functions: 1645
-  Symbols:   3580
+  UUID: 1DB23B4D-CC5E-3087-88E1-0EBAA3933F59
+  Functions: 1689
+  Symbols:   3671
   CStrings:  0
 
Symbols:
+ +[MTRPluginClient isRemoteModeForHome:]
+ +[MTRPluginRemoteSessionManager sharedInstance]
+ +[MTRPluginRemoteSessionManager sharedInstance].cold.1
+ -[MTRPluginClient _currentTargetForControllerUUID:nodeID:]
+ -[MTRPluginClient forwardInvocation:]
+ -[MTRPluginProtobufMessage clientSessionID]
+ -[MTRPluginProtobufMessage setClientSessionID:]
+ -[MTRPluginRemoteClient homeUUID]
+ -[MTRPluginRemoteClient initWithHomeUUID:queue:]
+ -[MTRPluginRemoteClient registeredNodeIDs]
+ -[MTRPluginRemoteClient sessionID]
+ -[MTRPluginRemoteClient setHomeUUID:]
+ -[MTRPluginRemoteClient setRegisteredNodeIDs:]
+ -[MTRPluginRemoteClient setSessionID:]
+ -[MTRPluginRemoteSessionManager .cxx_destruct]
+ -[MTRPluginRemoteSessionManager _recomputeStateForcingRegistration:]
+ -[MTRPluginRemoteSessionManager addPluginClient:]
+ -[MTRPluginRemoteSessionManager bufferedExecutionTimers]
+ -[MTRPluginRemoteSessionManager description]
+ -[MTRPluginRemoteSessionManager device:receivedAttributeReport:]
+ -[MTRPluginRemoteSessionManager device:receivedAttributeReport:].cold.1
+ -[MTRPluginRemoteSessionManager device:receivedEventReport:]
+ -[MTRPluginRemoteSessionManager device:receivedEventReport:].cold.1
+ -[MTRPluginRemoteSessionManager forwardInvocation:]
+ -[MTRPluginRemoteSessionManager init]
+ -[MTRPluginRemoteSessionManager pluginClients]
+ -[MTRPluginRemoteSessionManager queue]
+ -[MTRPluginRemoteSessionManager recomputeStateForcingRegistration:]
+ -[MTRPluginRemoteSessionManager remoteSessions]
+ -[MTRPluginRemoteSessionManager removePluginClient:]
+ -[MTRPluginRemoteSessionManager respondsToSelector:]
+ -[MTRPluginRemoteSessionManager setBufferedExecutionTimers:]
+ -[MTRPluginRemoteSessionManager setPluginClients:]
+ -[MTRPluginRemoteSessionManager setQueue:]
+ -[MTRPluginRemoteSessionManager setRemoteSessions:]
+ GCC_except_table25
+ OBJC_IVAR_$_MTRPluginProtobufMessage._clientSessionID
+ OBJC_IVAR_$_MTRPluginRemoteClient._homeUUID
+ OBJC_IVAR_$_MTRPluginRemoteClient._registeredNodeIDs
+ OBJC_IVAR_$_MTRPluginRemoteClient._sessionID
+ OBJC_IVAR_$_MTRPluginRemoteSessionManager._bufferedExecutionTimers
+ OBJC_IVAR_$_MTRPluginRemoteSessionManager._pluginClients
+ OBJC_IVAR_$_MTRPluginRemoteSessionManager._queue
+ OBJC_IVAR_$_MTRPluginRemoteSessionManager._remoteSessions
+ _MTRAssociateControllerUUIDWithClientInfo
+ _MTRAssociateNodeIDWithHomeUUID
+ _MTRGetAssociatedClientSessionIDForControllerUUID
+ _MTRGetAssociatedClientTypeForControllerUUID
+ _MTRGetAssociatedHomeUUIDForNodeID
+ _OBJC_CLASS_$_MTRPluginRemoteSessionManager
+ _OBJC_CLASS_$_NSException
+ _OBJC_CLASS_$_NSHashTable
+ _OBJC_METACLASS_$_MTRPluginRemoteSessionManager
+ __116-[MTRPluginRemoteClient deviceController:nodeID:readAttributeWithEndpointID:clusterID:attributeID:params:withReply:]_block_invoke.74
+ __205-[MTRPluginLocalClient deviceController:nodeID:invokeCommandWithEndpointID:clusterID:commandID:commandFields:expectedValues:expectedValueInterval:timedInvokeTimeout:serverSideProcessingTimeout:completion:]_block_invoke.35
+ __206-[MTRPluginRemoteClient deviceController:nodeID:invokeCommandWithEndpointID:clusterID:commandID:commandFields:expectedValues:expectedValueInterval:timedInvokeTimeout:serverSideProcessingTimeout:completion:]_block_invoke.89
+ __51-[MTRPluginRemoteSessionManager forwardInvocation:]_block_invoke.143
+ __51-[MTRPluginRemoteSessionManager forwardInvocation:]_block_invoke.154
+ __67-[MTRPluginRemoteClient deviceController:nodeID:getStateWithReply:]_block_invoke.67
+ __72-[MTRPluginRemoteClient deviceController:updateControllerConfiguration:]_block_invoke.63
+ __74-[MTRPluginLocalClient deviceController:nodeID:invokeCommands:completion:]_block_invoke.41
+ __75-[MTRPluginRemoteClient deviceController:nodeID:invokeCommands:completion:]_block_invoke.93
+ __78-[MTRPluginRemoteClient deviceController:nodeID:readAttributePaths:withReply:]_block_invoke.82
+ __79-[MTRPluginRemoteClient deviceController:nodeID:getDeviceCachePrimedWithReply:]_block_invoke.69
+ __80-[MTRPluginRemoteClient deviceController:nodeID:getEstimatedStartTimeWithReply:]_block_invoke.70
+ __85-[MTRPluginLocalClient deviceController:nodeID:downloadLogOfType:timeout:completion:]_block_invoke.45
+ __86-[MTRPluginRemoteClient deviceController:nodeID:downloadLogOfType:timeout:completion:]_block_invoke.96
+ __90-[MTRPluginRemoteClient deviceController:nodeID:getEstimatedSubscriptionLatencyWithReply:]_block_invoke.71
+ __OBJC_$_CLASS_METHODS_MTRPluginClient
+ __OBJC_$_CLASS_METHODS_MTRPluginRemoteSessionManager
+ __OBJC_$_INSTANCE_METHODS_MTRPluginRemoteSessionManager
+ __OBJC_$_INSTANCE_VARIABLES_MTRPluginRemoteSessionManager
+ __OBJC_$_PROP_LIST_MTRPluginRemoteSessionManager
+ __OBJC_CLASS_PROTOCOLS_$_MTRPluginRemoteSessionManager
+ __OBJC_CLASS_RO_$_MTRPluginRemoteSessionManager
+ __OBJC_METACLASS_RO_$_MTRPluginRemoteSessionManager
+ __OBJC_PROTOCOL_REFERENCE_$_MTRXPCClientProtocol_MTRDevice
+ __OBJC_PROTOCOL_REFERENCE_$_MTRXPCClientProtocol_MTRDeviceController
+ ___47+[MTRPluginRemoteSessionManager sharedInstance]_block_invoke
+ ___49-[MTRPluginRemoteSessionManager addPluginClient:]_block_invoke
+ ___51-[MTRPluginRemoteSessionManager forwardInvocation:]_block_invoke
+ ___52-[MTRPluginRemoteSessionManager removePluginClient:]_block_invoke
+ ___60-[MTRPluginRemoteSessionManager device:receivedEventReport:]_block_invoke
+ ___64-[MTRPluginRemoteSessionManager device:receivedAttributeReport:]_block_invoke
+ ___67-[MTRPluginRemoteSessionManager recomputeStateForcingRegistration:]_block_invoke
+ ___68-[MTRPluginRemoteSessionManager _recomputeStateForcingRegistration:]_block_invoke
+ ___block_descriptor_41_e8_32s_e5_v8?0l
+ __block_literal_global.108
+ __block_literal_global.27
+ __block_literal_global.99
+ _objc_msgSend$_currentTargetForControllerUUID:nodeID:
+ _objc_msgSend$_recomputeStateForcingRegistration:
+ _objc_msgSend$addPluginClient:
+ _objc_msgSend$bufferedExecutionTimers
+ _objc_msgSend$clientSessionID
+ _objc_msgSend$getArgument:atIndex:
+ _objc_msgSend$initWithHomeUUID:queue:
+ _objc_msgSend$isEqualToSet:
+ _objc_msgSend$isRemoteModeForHome:
+ _objc_msgSend$pluginClients
+ _objc_msgSend$raise:format:
+ _objc_msgSend$recomputeStateForcingRegistration:
+ _objc_msgSend$remoteSessions
+ _objc_msgSend$removePluginClient:
+ _objc_msgSend$setBufferedExecutionTimers:
+ _objc_msgSend$setClientSessionID:
+ _objc_msgSend$setPluginClients:
+ _objc_msgSend$setRemoteSessions:
+ _objc_msgSend$unionSet:
+ _objc_msgSend$weakObjectsHashTable
+ swizzlePrewarm.onceToken.106
- -[MTRPluginClient setUpdateControllerConfigurationTimer:]
- -[MTRPluginClient updateControllerConfigurationTimer]
- -[MTRPluginRemoteClient client]
- -[MTRPluginRemoteClient initWithClient:queue:]
- -[MTRPluginRemoteClient setClient:]
- OBJC_IVAR_$_MTRPluginClient._updateControllerConfigurationTimer
- OBJC_IVAR_$_MTRPluginRemoteClient._client
- __116-[MTRPluginRemoteClient deviceController:nodeID:readAttributeWithEndpointID:clusterID:attributeID:params:withReply:]_block_invoke.71
- __205-[MTRPluginLocalClient deviceController:nodeID:invokeCommandWithEndpointID:clusterID:commandID:commandFields:expectedValues:expectedValueInterval:timedInvokeTimeout:serverSideProcessingTimeout:completion:]_block_invoke.38
- __206-[MTRPluginRemoteClient deviceController:nodeID:invokeCommandWithEndpointID:clusterID:commandID:commandFields:expectedValues:expectedValueInterval:timedInvokeTimeout:serverSideProcessingTimeout:completion:]_block_invoke.86
- __57-[MTRPluginLocalClient _registerDevice:addedViaDelegate:]_block_invoke.27
- __67-[MTRPluginRemoteClient deviceController:nodeID:getStateWithReply:]_block_invoke.64
- __72-[MTRPluginRemoteClient deviceController:updateControllerConfiguration:]_block_invoke.61
- __74-[MTRPluginLocalClient deviceController:nodeID:invokeCommands:completion:]_block_invoke.44
- __75-[MTRPluginRemoteClient deviceController:nodeID:invokeCommands:completion:]_block_invoke.90
- __78-[MTRPluginRemoteClient deviceController:nodeID:readAttributePaths:withReply:]_block_invoke.79
- __79-[MTRPluginRemoteClient deviceController:nodeID:getDeviceCachePrimedWithReply:]_block_invoke.66
- __80-[MTRPluginRemoteClient deviceController:nodeID:getEstimatedStartTimeWithReply:]_block_invoke.67
- __85-[MTRPluginLocalClient deviceController:nodeID:downloadLogOfType:timeout:completion:]_block_invoke.48
- __86-[MTRPluginRemoteClient deviceController:nodeID:downloadLogOfType:timeout:completion:]_block_invoke.93
- __90-[MTRPluginRemoteClient deviceController:nodeID:getEstimatedSubscriptionLatencyWithReply:]_block_invoke.68
- ___42-[MTRPluginLocalClient _unregisterDevice:]_block_invoke
- ___block_descriptor_49_e8_32s40s_e5_v8?0l
- __block_literal_global.105
- __block_literal_global.24
- __block_literal_global.96
- _objc_msgSend$initWithClient:queue:
- _objc_msgSend$setUpdateControllerConfigurationTimer:
- _objc_msgSend$updateControllerConfigurationTimer
- swizzlePrewarm.onceToken.103

```
