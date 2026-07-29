## MediaRemote

> `/System/Library/PrivateFrameworks/MediaRemote.framework/Versions/A/MediaRemote`

```diff

-4025.400.3.0.0
-  __TEXT.__text: 0x310c40
-  __TEXT.__auth_stubs: 0x1460
-  __TEXT.__objc_methlist: 0x2a204
-  __TEXT.__const: 0x580
-  __TEXT.__cstring: 0x2a6ac
-  __TEXT.__oslogstring: 0xc64b
-  __TEXT.__gcc_except_tab: 0x5a30
+4025.540.1.0.0
+  __TEXT.__text: 0x31e5d8
+  __TEXT.__auth_stubs: 0x14a0
+  __TEXT.__objc_methlist: 0x2a594
+  __TEXT.__const: 0x578
+  __TEXT.__cstring: 0x2a91d
+  __TEXT.__oslogstring: 0xc71f
+  __TEXT.__gcc_except_tab: 0x57a8
   __TEXT.__dlopen_cstrs: 0x212
-  __TEXT.__ustring: 0x796
-  __TEXT.__unwind_info: 0xa968
-  __TEXT.__objc_classname: 0x4bcc
-  __TEXT.__objc_methname: 0x4ade9
-  __TEXT.__objc_methtype: 0x8ba7
-  __TEXT.__objc_stubs: 0x26760
-  __DATA_CONST.__got: 0x13b0
-  __DATA_CONST.__const: 0x4770
-  __DATA_CONST.__objc_classlist: 0x1158
+  __TEXT.__ustring: 0x7b8
+  __TEXT.__unwind_info: 0xc428
+  __TEXT.__objc_classname: 0x4c3b
+  __TEXT.__objc_methname: 0x4b3a3
+  __TEXT.__objc_methtype: 0x8c28
+  __TEXT.__objc_stubs: 0x26a80
+  __DATA_CONST.__got: 0x13c0
+  __DATA_CONST.__const: 0x4808
+  __DATA_CONST.__objc_classlist: 0x1168
   __DATA_CONST.__objc_catlist: 0x60
-  __DATA_CONST.__objc_protolist: 0x228
+  __DATA_CONST.__objc_protolist: 0x230
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe848
+  __DATA_CONST.__objc_selrefs: 0xe970
   __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0xf90
+  __DATA_CONST.__objc_superrefs: 0xfa8
   __DATA_CONST.__objc_arraydata: 0x260
-  __AUTH_CONST.__auth_got: 0xa40
+  __AUTH_CONST.__auth_got: 0xa60
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x9cd0
-  __AUTH_CONST.__cfstring: 0x22900
-  __AUTH_CONST.__objc_const: 0x44508
+  __AUTH_CONST.__const: 0x9dd0
+  __AUTH_CONST.__cfstring: 0x22b60
+  __AUTH_CONST.__objc_const: 0x449f0
   __AUTH_CONST.__objc_arrayobj: 0x180
-  __AUTH_CONST.__objc_intobj: 0x4b0
+  __AUTH_CONST.__objc_intobj: 0x4c8
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x7fd0
-  __DATA.__objc_ivar: 0x3140
-  __DATA.__data: 0x1a40
-  __DATA.__bss: 0x760
+  __AUTH.__objc_data: 0x7f80
+  __DATA.__objc_ivar: 0x3174
+  __DATA.__data: 0x1aa0
+  __DATA.__bss: 0x738
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0x2da0
+  __DATA_DIRTY.__objc_data: 0x2e90
   __DATA_DIRTY.__data: 0x48
-  __DATA_DIRTY.__bss: 0x4d8
+  __DATA_DIRTY.__bss: 0x528
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVRouting.framework/Versions/A/AVRouting
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /usr/lib/libAccessibility.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 17EEA984-D5B9-343B-9848-44A685308626
-  Functions: 19758
-  Symbols:   35935
+  UUID: 610F7BBD-722E-3C2A-9733-F9B214546031
+  Functions: 20027
+  Symbols:   36399
   CStrings:  0
 
Symbols:
+ +[MRAVEndpoint(Intent_Grouping) addOutputDevicesWithUIDs:toGroupContainingOutputDeviceWithUID:details:queue:completion:]
+ +[MRAVEndpoint(Intent_Grouping) moveOutputDevicesWithUIDs:toGroupContainingOutputDeviceWithUID:details:queue:completion:]
+ +[MRAVEndpoint(Intent_Grouping) pauseOutputDeviceUIDs:behavior:details:queue:completion:]
+ +[MRAVEndpoint(Intent_Grouping) pauseOutputDeviceUIDs:details:queue:completion:]
+ +[MRAVEndpoint(Intent_Playback) prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:]
+ +[MRAVEndpoint(Intent_Playback) prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:].cold.1
+ +[MRAVEndpoint(Intent_Playback) prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:].cold.2
+ +[MRAVEndpoint(Intent_Playback) sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]
+ +[MRAVEndpoint(Intent_Playback) sendCommand:withOptions:toNewEndpointContainingOutputDeviceUIDs:nowPlayingClient:timeout:queue:completion:]
+ +[MRAVEndpoint(Intent_Volume) changeVolume:action:outputDeviceUIDs:timeout:details:completion:]
+ +[MRAVEndpoint(Intent_Volume) volumeCapabilitiesForOutputDeviceUID:timeout:details:completion:]
+ +[MRAVEndpoint(Intent_Volume) volumeForOutputDeviceUID:timeout:details:completion:]
+ +[MRAVOutputDevice alternativeLocalDeviceUIDPlaceholder]
+ +[MRAVOutputDevice localDeviceUIDPlaceholder]
+ +[MRAppEntityPath supportsSecureCoding]
+ +[_MRContentItemMetadataProtobuf entityPathsType]
+ -[MRAVOutputContext dealloc]
+ -[MRAVOutputContext init]
+ -[MRAVReconnaissanceSession beginSearchWithTimeout:endpointsAndMissingOutputDevicesCompletion:]
+ -[MRAVRoutingDiscoverySessionWrapper _shouldNotify]
+ -[MRAppEntityPath .cxx_destruct]
+ -[MRAppEntityPath bundleIdentifier]
+ -[MRAppEntityPath copyWithZone:]
+ -[MRAppEntityPath description]
+ -[MRAppEntityPath encodeWithCoder:]
+ -[MRAppEntityPath hash]
+ -[MRAppEntityPath initWithBundleIdentifier:typeIdentifier:instanceIdentifier:]
+ -[MRAppEntityPath initWithCoder:]
+ -[MRAppEntityPath initWithProtobuf:]
+ -[MRAppEntityPath instanceIdentifier]
+ -[MRAppEntityPath isEqual:]
+ -[MRAppEntityPath protobuf]
+ -[MRAppEntityPath setBundleIdentifier:]
+ -[MRAppEntityPath setInstanceIdentifier:]
+ -[MRAppEntityPath setTypeIdentifier:]
+ -[MRAppEntityPath typeIdentifier]
+ -[MRContentItemMetadata entityPaths]
+ -[MRContentItemMetadata setEntityPaths:]
+ -[MRExternalOutputContextDataSource initializeVolumeCapabilitiesForLegacyClients]
+ -[MRExternalOutputContextDataSource initializeVolumeCapabilitiesForLegacyClients].cold.1
+ -[MRGroupTopologyModificationRequest outputDevicesUIDsString]
+ -[MRMediaRemoteService activeCallIdentifierDidChange:]
+ -[MRMediaRemoteService callAgent]
+ -[MRMediaRemoteService handleAgentMessage:]
+ -[MRMediaRemoteService handleGetNumberOfActiveCallsMessage:]
+ -[MRMediaRemoteService hasRegisteredAgents]
+ -[MRMediaRemoteService registerCallAgent:queue:]
+ -[MRMediaRemoteService setCallAgent:]
+ -[MRMediaRemoteService setHasRegisteredAgents:]
+ -[MROutputContextController initVolume]
+ -[MRRollingWindowActivityTracker _onQueue_stopActivityTracking]
+ -[MRRollingWindowActivityTracker initWithActivityName:maxAllowedTime:windowDuration:repeats:handler:]
+ -[MRRollingWindowActivityTracker repeats]
+ -[MRSharedSettings supportNowPlayingDrivenAgent]
+ -[MRUserSettings nowPlayingAppStackFailedCanBeNowPlayingInterval]
+ -[_MRAppEntityPathProtobuf .cxx_destruct]
+ -[_MRAppEntityPathProtobuf bundleIdentifier]
+ -[_MRAppEntityPathProtobuf copyTo:]
+ -[_MRAppEntityPathProtobuf copyWithZone:]
+ -[_MRAppEntityPathProtobuf description]
+ -[_MRAppEntityPathProtobuf dictionaryRepresentation]
+ -[_MRAppEntityPathProtobuf hasBundleIdentifier]
+ -[_MRAppEntityPathProtobuf hasInstanceIdentifier]
+ -[_MRAppEntityPathProtobuf hasTypeIdentifier]
+ -[_MRAppEntityPathProtobuf hash]
+ -[_MRAppEntityPathProtobuf instanceIdentifier]
+ -[_MRAppEntityPathProtobuf isEqual:]
+ -[_MRAppEntityPathProtobuf mergeFrom:]
+ -[_MRAppEntityPathProtobuf readFrom:]
+ -[_MRAppEntityPathProtobuf setBundleIdentifier:]
+ -[_MRAppEntityPathProtobuf setInstanceIdentifier:]
+ -[_MRAppEntityPathProtobuf setTypeIdentifier:]
+ -[_MRAppEntityPathProtobuf typeIdentifier]
+ -[_MRAppEntityPathProtobuf writeTo:]
+ -[_MRCommandOptionsProtobuf hasUserActionTimestamp]
+ -[_MRCommandOptionsProtobuf setHasUserActionTimestamp:]
+ -[_MRCommandOptionsProtobuf setUserActionTimestamp:]
+ -[_MRCommandOptionsProtobuf userActionTimestamp]
+ -[_MRContentItemMetadataProtobuf addEntityPaths:]
+ -[_MRContentItemMetadataProtobuf clearEntityPaths]
+ -[_MRContentItemMetadataProtobuf entityPathsAtIndex:]
+ -[_MRContentItemMetadataProtobuf entityPathsCount]
+ -[_MRContentItemMetadataProtobuf entityPaths]
+ -[_MRContentItemMetadataProtobuf setEntityPaths:]
+ GCC_except_table325
+ GCC_except_table352
+ GCC_except_table45
+ OBJC_IVAR_$_MRAVConcreteRoutingDiscoverySession._reloadCoalescingSource
+ OBJC_IVAR_$_MRAVOutputContext._reloadCoalescingSource
+ OBJC_IVAR_$_MRAppEntityPath._bundleIdentifier
+ OBJC_IVAR_$_MRAppEntityPath._instanceIdentifier
+ OBJC_IVAR_$_MRAppEntityPath._typeIdentifier
+ OBJC_IVAR_$_MRContentItemMetadata._entityPaths
+ OBJC_IVAR_$_MRMediaRemoteService._callAgent
+ OBJC_IVAR_$_MRMediaRemoteService._hasRegisteredAgents
+ OBJC_IVAR_$_MROutputContextController._initializationGroup
+ OBJC_IVAR_$_MRRollingWindowActivityTracker._repeats
+ OBJC_IVAR_$__MRAppEntityPathProtobuf._bundleIdentifier
+ OBJC_IVAR_$__MRAppEntityPathProtobuf._instanceIdentifier
+ OBJC_IVAR_$__MRAppEntityPathProtobuf._typeIdentifier
+ OBJC_IVAR_$__MRCommandOptionsProtobuf._userActionTimestamp
+ OBJC_IVAR_$__MRContentItemMetadataProtobuf._entityPaths
+ _MRAVEndpointGetIntentServiceReplyDispatchQueue.cold.1
+ _MRAVEndpointGetIntentServiceReplyDispatchQueue.onceToken
+ _MRAVEndpointGetIntentServiceReplyDispatchQueue.queue
+ _MRAVEndpointResolveOutputDeviceUID
+ _MRAVEndpointResolveOutputDeviceUIDs
+ _MRAVOutputDeviceAppleDisplayModelID
+ _MRAVOutputDeviceB515DWiredModelID
+ _MRAVOutputDeviceStudioDisplayXDRModelID
+ _MRMediaRemoteRegisterAgentHandlers
+ _MRMediaRemoteServiceNotifyAgentAvailable
+ _OBJC_CLASS_$_MRAppEntityPath
+ _OBJC_CLASS_$__MRAppEntityPathProtobuf
+ _OBJC_METACLASS_$_MRAppEntityPath
+ _OBJC_METACLASS_$__MRAppEntityPathProtobuf
+ _OUTLINED_FUNCTION_44
+ _OUTLINED_FUNCTION_45
+ _OUTLINED_FUNCTION_46
+ _OUTLINED_FUNCTION_47
+ _OUTLINED_FUNCTION_48
+ _OUTLINED_FUNCTION_49
+ _OUTLINED_FUNCTION_50
+ _OUTLINED_FUNCTION_51
+ _OUTLINED_FUNCTION_52
+ _OUTLINED_FUNCTION_53
+ _OUTLINED_FUNCTION_54
+ _OUTLINED_FUNCTION_55
+ __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.746
+ __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.750
+ __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.751
+ __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.754
+ __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.760
+ __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.767
+ __122+[MRAVEndpoint(Intent_Playback) prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:]_block_invoke.73
+ __122+[MRAVEndpoint(Intent_Playback) prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:]_block_invoke.cold.1
+ __122-[MRAVEndpoint willStartingPlaybackToOutputDevicesInterruptPlayback:originatingOutputDeviceUID:duration:queue:completion:]_block_invoke.719
+ __122-[MRAVEndpoint willStartingPlaybackToOutputDevicesInterruptPlayback:originatingOutputDeviceUID:duration:queue:completion:]_block_invoke.726
+ __122-[MRAVEndpoint willStartingPlaybackToOutputDevicesInterruptPlayback:originatingOutputDeviceUID:duration:queue:completion:]_block_invoke.733
+ __123+[MRAVEndpoint(Intent_Playback) sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]_block_invoke.32
+ __123+[MRAVEndpoint(Intent_Playback) sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]_block_invoke.cold.1
+ __139+[MRAVEndpoint(Intent_Playback) sendCommand:withOptions:toNewEndpointContainingOutputDeviceUIDs:nowPlayingClient:timeout:queue:completion:]_block_invoke.46
+ __139+[MRAVEndpoint(Intent_Playback) sendCommand:withOptions:toNewEndpointContainingOutputDeviceUIDs:nowPlayingClient:timeout:queue:completion:]_block_invoke.cold.1
+ __32-[MRAVOutputDevice containsUID:]_block_invoke.256
+ __39-[MROutputContextController initVolume]_block_invoke.336
+ __39-[MROutputContextController initVolume]_block_invoke.340
+ __39-[MROutputContextController initVolume]_block_invoke.344
+ __50-[MRContentItem setNowPlayingInfo:policy:request:]_block_invoke.109
+ __50-[MRContentItem setNowPlayingInfo:policy:request:]_block_invoke.113
+ __52-[MRAVEndpoint outputDeviceVolume:queue:completion:]_block_invoke.544
+ __52-[MRAVEndpoint outputDeviceVolume:queue:completion:]_block_invoke.548
+ __52-[MRAVEndpoint outputDeviceVolume:queue:completion:]_block_invoke.551.cold.1
+ __55-[MRAVReconnaissanceSession _onQueue_processSearchLoop]_block_invoke.65
+ __55-[MRAVReconnaissanceSession _onQueue_processSearchLoop]_block_invoke.67
+ __57-[MRAVEndpoint outputDeviceVolumeMuted:queue:completion:]_block_invoke.589
+ __57-[MRAVEndpoint outputDeviceVolumeMuted:queue:completion:]_block_invoke.595
+ __57-[MRAVEndpoint outputDeviceVolumeMuted:queue:completion:]_block_invoke.598.cold.1
+ __60-[MRAVConcreteRoutingDiscoverySession _onReloadQueue_reload]_block_invoke.39
+ __60-[MRAVEndpoint waitForPlaybackWithTimeout:queue:completion:]_block_invoke.606
+ __60-[MRAVEndpoint waitForPlaybackWithTimeout:queue:completion:]_block_invoke.607
+ __60-[MRAVEndpoint waitForPlaybackWithTimeout:queue:completion:]_block_invoke.614
+ __60-[MRAVEndpoint waitForPlaybackWithTimeout:queue:completion:]_block_invoke_2.615
+ __61-[MRAVConcreteRoutingDiscoverySession availableOutputDevices]_block_invoke.30
+ __61-[MRAVConcreteRoutingDiscoverySession initWithConfiguration:]_block_invoke.8
+ __65-[MRUserSettings nowPlayingAppStackFailedCanBeNowPlayingInterval]_block_invoke.cold.1
+ __66-[MRAVReconnaissanceSession beginSearchWithTimeout:mapCompletion:]_block_invoke.38
+ __66-[MRAVRoutingDiscoverySessionWrapper addEndpointsChangedCallback:]_block_invoke.4
+ __66-[MRNowPlayingPlayerClient setSupportedCommands:queue:completion:]_block_invoke.84
+ __66-[MRNowPlayingPlayerClient setSupportedCommands:queue:completion:]_block_invoke.87
+ __66-[MRNowPlayingPlayerClient setSupportedCommands:queue:completion:]_block_invoke.91
+ __66-[MRNowPlayingPlayerClient setSupportedCommands:queue:completion:]_block_invoke.94
+ __67+[MRAVEndpoint directEndpointForOutputDeviceUIDs:queue:completion:]_block_invoke.670
+ __67+[MRAVEndpoint hostedEndpointForOutputDeviceUIDs:queue:completion:]_block_invoke.661
+ __69-[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoCallbacks:]_block_invoke.28
+ __70+[MRAVEndpoint findMyGroupLeaderWithTimeout:details:queue:completion:]_block_invoke.703
+ __75-[MRNowPlayingPlayerClient preProcessChangePlaybackRateCommandWithOptions:]_block_invoke.33
+ __75-[MRNowPlayingPlayerClient preProcessChangePlaybackRateCommandWithOptions:]_block_invoke.38
+ __75-[MRNowPlayingPlayerClient preProcessChangePlaybackRateCommandWithOptions:]_block_invoke.42
+ __76+[MRAVEndpoint createEndpointWithOutputDeviceUIDs:details:queue:completion:]_block_invoke.680
+ __76+[MRAVEndpoint createEndpointWithOutputDeviceUIDs:details:queue:completion:]_block_invoke.685
+ __76-[MRAVEndpoint setOutputDeviceVolume:outputDevice:details:queue:completion:]_block_invoke.529
+ __76-[MRAVEndpoint setOutputDeviceVolume:outputDevice:details:queue:completion:]_block_invoke.532
+ __77-[MRAVEndpoint muteOutputDeviceVolume:outputDevice:details:queue:completion:]_block_invoke.570
+ __79-[MRAVEndpoint adjustOutputDeviceVolume:outputDevice:details:queue:completion:]_block_invoke.558
+ __83+[MRAVEndpoint(Intent_Volume) volumeForOutputDeviceUID:timeout:details:completion:]_block_invoke.114
+ __83+[MRAVEndpoint(Intent_Volume) volumeForOutputDeviceUID:timeout:details:completion:]_block_invoke.cold.1
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.129
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.139
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.146
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.156
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.168
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.190
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_2.133
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_2.153
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_2.160
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_2.172
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_3.161
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_3.173
+ __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_4.186
+ __83-[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoAnimatedArtworkCallback:]_block_invoke.40
+ __83-[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoAnimatedArtworkCallback:]_block_invoke.46
+ __83-[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoAnimatedArtworkCallback:]_block_invoke_2.41
+ __84+[MRAVEndpoint createEndpointWithOutputDeviceUIDs:details:queue:groupUIDCompletion:]_block_invoke.697
+ __89+[MRAVEndpoint(Intent_Grouping) pauseOutputDeviceUIDs:behavior:details:queue:completion:]_block_invoke.86
+ __93-[MRAVConcreteRoutingDiscoverySession _onReloadQueue_createOutputDevicesFromAVOutputDevices:]_block_invoke.49
+ __95+[MRAVEndpoint(Intent_Volume) changeVolume:action:outputDeviceUIDs:timeout:details:completion:]_block_invoke.123
+ __95+[MRAVEndpoint(Intent_Volume) changeVolume:action:outputDeviceUIDs:timeout:details:completion:]_block_invoke.cold.1
+ __95+[MRAVEndpoint(Intent_Volume) volumeCapabilitiesForOutputDeviceUID:timeout:details:completion:]_block_invoke.106
+ __95+[MRAVEndpoint(Intent_Volume) volumeCapabilitiesForOutputDeviceUID:timeout:details:completion:]_block_invoke.cold.1
+ __96-[MRAVOutputContext _notifyChangesInOutputDevicesWithAdded:removed:updated:previous:newDevices:]_block_invoke.157
+ __MRAVEndpointGetIntentServiceReplyDispatchQueue
+ __MRAppEntityPathProtobufReadFrom
+ __OBJC_$_CLASS_METHODS_MRAVEndpoint(Deprecated|Intent_Playback|Intent_Grouping|Intent_Volume)
+ __OBJC_$_CLASS_METHODS_MRAppEntityPath
+ __OBJC_$_CLASS_PROP_LIST_MRAppEntityPath
+ __OBJC_$_INSTANCE_METHODS_MRAVEndpoint(Deprecated|Intent_Playback|Intent_Grouping|Intent_Volume)
+ __OBJC_$_INSTANCE_METHODS_MRAppEntityPath
+ __OBJC_$_INSTANCE_METHODS__MRAppEntityPathProtobuf
+ __OBJC_$_INSTANCE_VARIABLES_MRAppEntityPath
+ __OBJC_$_INSTANCE_VARIABLES__MRAppEntityPathProtobuf
+ __OBJC_$_PROP_LIST_MRAppEntityPath
+ __OBJC_$_PROP_LIST__MRAppEntityPathProtobuf
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_MRCallAgentDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_MRCallAgentDelegate
+ __OBJC_$_PROTOCOL_REFS_MRCallAgentDelegate
+ __OBJC_CLASS_PROTOCOLS_$_MRAppEntityPath
+ __OBJC_CLASS_PROTOCOLS_$_MRMediaRemoteService
+ __OBJC_CLASS_PROTOCOLS_$__MRAppEntityPathProtobuf
+ __OBJC_CLASS_RO_$_MRAppEntityPath
+ __OBJC_CLASS_RO_$__MRAppEntityPathProtobuf
+ __OBJC_LABEL_PROTOCOL_$_MRCallAgentDelegate
+ __OBJC_METACLASS_RO_$_MRAppEntityPath
+ __OBJC_METACLASS_RO_$__MRAppEntityPathProtobuf
+ __OBJC_PROTOCOL_$_MRCallAgentDelegate
+ ___120+[MRAVEndpoint(Intent_Grouping) addOutputDevicesWithUIDs:toGroupContainingOutputDeviceWithUID:details:queue:completion:]_block_invoke
+ ___121+[MRAVEndpoint(Intent_Grouping) moveOutputDevicesWithUIDs:toGroupContainingOutputDeviceWithUID:details:queue:completion:]_block_invoke
+ ___122+[MRAVEndpoint(Intent_Playback) prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:]_block_invoke
+ ___123+[MRAVEndpoint(Intent_Playback) sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]_block_invoke
+ ___123+[MRAVEndpoint(Intent_Playback) sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]_block_invoke_2
+ ___139+[MRAVEndpoint(Intent_Playback) sendCommand:withOptions:toNewEndpointContainingOutputDeviceUIDs:nowPlayingClient:timeout:queue:completion:]_block_invoke
+ ___25-[MRAVOutputContext init]_block_invoke
+ ___39-[MROutputContextController initVolume]_block_invoke
+ ___42-[MRContentItemMetadata initWithProtobuf:]_block_invoke_2
+ ___43-[MRMediaRemoteService handleAgentMessage:]_block_invoke
+ ___46-[MRContentItemMetadata protobufWithEncoding:]_block_invoke_2
+ ___49-[MRContentItemMetadata dictionaryRepresentation]_block_invoke_2
+ ___64-[MRAVRoutingDiscoverySessionWrapper addEndpointsAddedCallback:]_block_invoke
+ ___64-[MRAVRoutingDiscoverySessionWrapper addEndpointsAddedCallback:]_block_invoke_2
+ ___65-[MRUserSettings nowPlayingAppStackFailedCanBeNowPlayingInterval]_block_invoke
+ ___66-[MRAVRoutingDiscoverySessionWrapper addEndpointsChangedCallback:]_block_invoke
+ ___66-[MRAVRoutingDiscoverySessionWrapper addEndpointsRemovedCallback:]_block_invoke
+ ___67-[MRAVRoutingDiscoverySessionWrapper addEndpointsModifiedCallback:]_block_invoke
+ ___68-[MRAVRoutingDiscoverySessionWrapper addOutputDevicesAddedCallback:]_block_invoke_2
+ ___68-[MRAVRoutingDiscoverySessionWrapper addOutputDevicesAddedCallback:]_block_invoke_3
+ ___70-[MRAVRoutingDiscoverySessionWrapper addOutputDevicesChangedCallback:]_block_invoke_2
+ ___70-[MRAVRoutingDiscoverySessionWrapper addOutputDevicesChangedCallback:]_block_invoke_3
+ ___70-[MRAVRoutingDiscoverySessionWrapper addOutputDevicesRemovedCallback:]_block_invoke_2
+ ___71-[MRAVRoutingDiscoverySessionWrapper addOutputDevicesModifiedCallback:]_block_invoke_2
+ ___83+[MRAVEndpoint(Intent_Volume) volumeForOutputDeviceUID:timeout:details:completion:]_block_invoke
+ ___89+[MRAVEndpoint(Intent_Grouping) pauseOutputDeviceUIDs:behavior:details:queue:completion:]_block_invoke
+ ___95+[MRAVEndpoint(Intent_Volume) changeVolume:action:outputDeviceUIDs:timeout:details:completion:]_block_invoke
+ ___95+[MRAVEndpoint(Intent_Volume) volumeCapabilitiesForOutputDeviceUID:timeout:details:completion:]_block_invoke
+ ___95-[MRAVReconnaissanceSession beginSearchWithTimeout:endpointsAndMissingOutputDevicesCompletion:]_block_invoke
+ ___95-[MRAVReconnaissanceSession beginSearchWithTimeout:endpointsAndMissingOutputDevicesCompletion:]_block_invoke_2
+ ___95-[MRAVReconnaissanceSession beginSearchWithTimeout:endpointsAndMissingOutputDevicesCompletion:]_block_invoke_3
+ ___MRAVEndpointResolveOutputDeviceUIDs_block_invoke
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.123
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.123.cold.1
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.124
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.130
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.136
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke_2.140
+ ___MRHandlePlaybackQueueRequest_block_invoke.111
+ ___MRSetNowPlayingInfo_block_invoke.54
+ ___MRSetNowPlayingInfo_block_invoke.59
+ ____MRAVEndpointGetIntentServiceReplyDispatchQueue_block_invoke
+ ___block_descriptor_32_e35_"NSString"16?0"MRAppEntityPath"8l
+ ___block_descriptor_32_e51_"MRAppEntityPath"16?0"_MRAppEntityPathProtobuf"8l
+ ___block_descriptor_32_e51_"_MRAppEntityPathProtobuf"16?0"MRAppEntityPath"8l
+ ___block_descriptor_48_e8_32s40bs_e63_v40?0"NSDictionary"8"NSArray"16"MRAVEndpoint"24"NSError"32l
+ ___block_descriptor_64_e8_32s40s48s56bs_e20_v20?0I8"NSError"12l
+ ___block_descriptor_64_e8_32s40s48s56bs_e20_v20?0f8"NSError"12l
+ ___block_descriptor_92_e8_32s40s48s56s64s72bs_e17_v16?0"NSError"8l
+ ___onQueue_MRHandlePlaybackQueueRequest_block_invoke.85
+ ___onQueue_MRLoadContentItemAssets_block_invoke.79
+ __block_literal_global.138
+ __block_literal_global.159
+ __block_literal_global.175
+ __block_literal_global.196
+ __block_literal_global.199
+ __block_literal_global.202
+ __block_literal_global.228
+ __block_literal_global.232
+ __block_literal_global.259
+ __block_literal_global.261
+ __block_literal_global.265
+ __block_literal_global.269
+ __block_literal_global.274
+ __block_literal_global.314
+ __block_literal_global.336
+ __block_literal_global.348
+ __block_literal_global.349
+ __block_literal_global.36
+ __block_literal_global.577
+ __block_literal_global.579
+ __block_literal_global.620
+ __block_literal_global.70
+ __block_literal_global.76
+ __block_literal_global.93
+ __dispatch_source_type_data_or
+ _dispatch_resume
+ _dispatch_source_cancel
+ _dispatch_source_create
+ _dispatch_source_merge_data
+ _dispatch_source_set_event_handler
+ _kMRMediaRemoteOptionUserActionTimestamp
+ _objc_msgSend$_onQueue_stopActivityTracking
+ _objc_msgSend$_shouldNotify
+ _objc_msgSend$addEntityPaths:
+ _objc_msgSend$alternativeLocalDeviceUIDPlaceholder
+ _objc_msgSend$callAgent
+ _objc_msgSend$calloutQueue
+ _objc_msgSend$carPlayBannersEnabled
+ _objc_msgSend$clearEntityPaths
+ _objc_msgSend$entityPaths
+ _objc_msgSend$entityPathsAtIndex:
+ _objc_msgSend$entityPathsCount
+ _objc_msgSend$handleAgentMessage:
+ _objc_msgSend$handleGetNumberOfActiveCallsMessage:
+ _objc_msgSend$hasRegisteredAgents
+ _objc_msgSend$initWithActivityName:maxAllowedTime:windowDuration:repeats:handler:
+ _objc_msgSend$initWithBundleIdentifier:typeIdentifier:instanceIdentifier:
+ _objc_msgSend$initializeVolumeCapabilitiesForLegacyClients
+ _objc_msgSend$instanceIdentifier
+ _objc_msgSend$localDeviceUIDPlaceholder
+ _objc_msgSend$numberOfActiveCalls
+ _objc_msgSend$outputDevicesUIDsString
+ _objc_msgSend$pauseOutputDeviceUIDs:behavior:details:queue:completion:
+ _objc_msgSend$registerCallAgent:queue:
+ _objc_msgSend$repeats
+ _objc_msgSend$setCallAgent:
+ _objc_msgSend$setEntityPaths:
+ _objc_msgSend$setHasRegisteredAgents:
+ _objc_msgSend$setTypeIdentifier:
+ _objc_msgSend$typeIdentifier
+ nowPlayingAppStackFailedCanBeNowPlayingInterval.__interval
+ nowPlayingAppStackFailedCanBeNowPlayingInterval.__once
- +[MRAVEndpoint addOutputDevicesWithUIDs:toGroupContainingOutputDeviceWithUID:details:queue:completion:]
- +[MRAVEndpoint moveOutputDevicesWithUIDs:toGroupContainingOutputDeviceWithUID:details:queue:completion:]
- +[MRAVEndpoint pauseOutputDeviceUIDs:details:queue:completion:]
- +[MRAVEndpoint prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:]
- +[MRAVEndpoint prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:].cold.1
- +[MRAVEndpoint prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:].cold.2
- +[MRAVEndpoint sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]
- +[MRAVEndpoint sendCommand:withOptions:toNewEndpointContainingOutputDeviceUIDs:nowPlayingClient:timeout:queue:completion:]
- -[MRExternalOutputContextDataSource initializeVolumeCapabilitiesForLegacyCleints]
- -[MRExternalOutputContextDataSource initializeVolumeCapabilitiesForLegacyCleints].cold.1
- -[MROutputContextController _inititalizeVolume]
- -[MROutputContextController setLocalVolume:].cold.3
- -[MROutputContextController setLocalVolumeMuted:].cold.3
- -[MRRollingWindowActivityTracker initWithActivityName:maxAllowedTime:windowDuration:handler:]
- GCC_except_table314
- GCC_except_table369
- GCC_except_table86
- OBJC_IVAR_$_MRAVConcreteRoutingDiscoverySession._reloadRateLimiter
- OBJC_IVAR_$_MRMediaRemoteService.agentEndpoint
- _MRMediaRemoteAgentNotifyCallChanged
- _MRMediaRemoteAgentSetEndpoint
- _MRMediaRemoteServiceAgentNotifyCallChanged
- _MRMediaRemoteServiceSetAgentEndpoint
- __105+[MRAVEndpoint prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:]_block_invoke.756
- __105+[MRAVEndpoint prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:]_block_invoke.cold.1
- __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.791
- __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.795
- __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.796
- __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.799
- __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.805
- __105-[MRAVEndpoint _willStartingPlaybackToOutputDeviceInterruptPlayback:duration:requestID:queue:completion:]_block_invoke.812
- __106+[MRAVEndpoint sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]_block_invoke.723
- __106+[MRAVEndpoint sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]_block_invoke.cold.1
- __122+[MRAVEndpoint sendCommand:withOptions:toNewEndpointContainingOutputDeviceUIDs:nowPlayingClient:timeout:queue:completion:]_block_invoke.736
- __122+[MRAVEndpoint sendCommand:withOptions:toNewEndpointContainingOutputDeviceUIDs:nowPlayingClient:timeout:queue:completion:]_block_invoke.cold.1
- __122-[MRAVEndpoint willStartingPlaybackToOutputDevicesInterruptPlayback:originatingOutputDeviceUID:duration:queue:completion:]_block_invoke.769
- __122-[MRAVEndpoint willStartingPlaybackToOutputDevicesInterruptPlayback:originatingOutputDeviceUID:duration:queue:completion:]_block_invoke.776
- __122-[MRAVEndpoint willStartingPlaybackToOutputDevicesInterruptPlayback:originatingOutputDeviceUID:duration:queue:completion:]_block_invoke.781
- __32-[MRAVOutputDevice containsUID:]_block_invoke.253
- __47-[MROutputContextController _inititalizeVolume]_block_invoke.336
- __47-[MROutputContextController _inititalizeVolume]_block_invoke.340
- __47-[MROutputContextController _inititalizeVolume]_block_invoke.344
- __50-[MRContentItem setNowPlayingInfo:policy:request:]_block_invoke.111
- __50-[MRContentItem setNowPlayingInfo:policy:request:]_block_invoke.115
- __52-[MRAVEndpoint outputDeviceVolume:queue:completion:]_block_invoke.547
- __52-[MRAVEndpoint outputDeviceVolume:queue:completion:]_block_invoke.554
- __52-[MRAVEndpoint outputDeviceVolume:queue:completion:]_block_invoke.554.cold.1
- __55-[MRAVReconnaissanceSession _onQueue_processSearchLoop]_block_invoke.57
- __55-[MRAVReconnaissanceSession _onQueue_processSearchLoop]_block_invoke.60
- __57-[MRAVEndpoint outputDeviceVolumeMuted:queue:completion:]_block_invoke.592
- __57-[MRAVEndpoint outputDeviceVolumeMuted:queue:completion:]_block_invoke.601
- __57-[MRAVEndpoint outputDeviceVolumeMuted:queue:completion:]_block_invoke.601.cold.1
- __60-[MRAVConcreteRoutingDiscoverySession _onReloadQueue_reload]_block_invoke.43
- __60-[MRAVEndpoint waitForPlaybackWithTimeout:queue:completion:]_block_invoke.609
- __60-[MRAVEndpoint waitForPlaybackWithTimeout:queue:completion:]_block_invoke.610
- __60-[MRAVEndpoint waitForPlaybackWithTimeout:queue:completion:]_block_invoke.617
- __60-[MRAVEndpoint waitForPlaybackWithTimeout:queue:completion:]_block_invoke_2.618
- __61-[MRAVConcreteRoutingDiscoverySession availableOutputDevices]_block_invoke.34
- __61-[MRAVConcreteRoutingDiscoverySession initWithConfiguration:]_block_invoke.12
- __63+[MRAVEndpoint pauseOutputDeviceUIDs:details:queue:completion:]_block_invoke.708
- __66-[MRAVReconnaissanceSession beginSearchWithTimeout:mapCompletion:]_block_invoke.31
- __66-[MRNowPlayingPlayerClient setSupportedCommands:queue:completion:]_block_invoke.86
- __66-[MRNowPlayingPlayerClient setSupportedCommands:queue:completion:]_block_invoke.89
- __66-[MRNowPlayingPlayerClient setSupportedCommands:queue:completion:]_block_invoke.93
- __66-[MRNowPlayingPlayerClient setSupportedCommands:queue:completion:]_block_invoke.96
- __67+[MRAVEndpoint directEndpointForOutputDeviceUIDs:queue:completion:]_block_invoke.673
- __67+[MRAVEndpoint hostedEndpointForOutputDeviceUIDs:queue:completion:]_block_invoke.664
- __68-[MRAVEndpoint modifyTopologyWithRequest:withReplyQueue:completion:]_block_invoke.cold.1
- __69-[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoCallbacks:]_block_invoke.30
- __70+[MRAVEndpoint findMyGroupLeaderWithTimeout:details:queue:completion:]_block_invoke.740
- __74-[MRAVOutputContextModification modifyWithOutputContext:queue:completion:]_block_invoke.cold.1
- __75-[MRNowPlayingPlayerClient preProcessChangePlaybackRateCommandWithOptions:]_block_invoke.35
- __75-[MRNowPlayingPlayerClient preProcessChangePlaybackRateCommandWithOptions:]_block_invoke.40
- __75-[MRNowPlayingPlayerClient preProcessChangePlaybackRateCommandWithOptions:]_block_invoke.44
- __76+[MRAVEndpoint createEndpointWithOutputDeviceUIDs:details:queue:completion:]_block_invoke.683
- __76+[MRAVEndpoint createEndpointWithOutputDeviceUIDs:details:queue:completion:]_block_invoke.688
- __76-[MRAVEndpoint setOutputDeviceVolume:outputDevice:details:queue:completion:]_block_invoke.535
- __76-[MRAVEndpoint setOutputDeviceVolume:outputDevice:details:queue:completion:]_block_invoke.538
- __77-[MRAVEndpoint muteOutputDeviceVolume:outputDevice:details:queue:completion:]_block_invoke.576
- __79-[MRAVEndpoint adjustOutputDeviceVolume:outputDevice:details:queue:completion:]_block_invoke.561
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.131
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.141
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.148
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.158
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.170
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke.192
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_2.135
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_2.155
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_2.162
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_2.174
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_3.163
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_3.175
- __83-[MRNowPlayingPlayerClient _handePlaybackSessionMigrateRequest:request:completion:]_block_invoke_4.188
- __83-[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoAnimatedArtworkCallback:]_block_invoke.42
- __83-[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoAnimatedArtworkCallback:]_block_invoke.48
- __83-[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoAnimatedArtworkCallback:]_block_invoke_2.43
- __84+[MRAVEndpoint createEndpointWithOutputDeviceUIDs:details:queue:groupUIDCompletion:]_block_invoke.700
- __93-[MRAVConcreteRoutingDiscoverySession _onReloadQueue_createOutputDevicesFromAVOutputDevices:]_block_invoke.53
- __96-[MRAVOutputContext _notifyChangesInOutputDevicesWithAdded:removed:updated:previous:newDevices:]_block_invoke.155
- __OBJC_$_CLASS_METHODS_MRAVEndpoint
- __OBJC_$_INSTANCE_METHODS_MRAVEndpoint(Deprecated)
- ___103+[MRAVEndpoint addOutputDevicesWithUIDs:toGroupContainingOutputDeviceWithUID:details:queue:completion:]_block_invoke
- ___104+[MRAVEndpoint moveOutputDevicesWithUIDs:toGroupContainingOutputDeviceWithUID:details:queue:completion:]_block_invoke
- ___105+[MRAVEndpoint prepareGroupForPlaybackWithOutputDeviceUIDs:forBundleID:timeout:details:queue:completion:]_block_invoke
- ___106+[MRAVEndpoint sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]_block_invoke
- ___106+[MRAVEndpoint sendCommand:withOptions:toEachEndpointContainingOutputDeviceUIDs:timeout:queue:completion:]_block_invoke_2
- ___122+[MRAVEndpoint sendCommand:withOptions:toNewEndpointContainingOutputDeviceUIDs:nowPlayingClient:timeout:queue:completion:]_block_invoke
- ___47-[MROutputContextController _inititalizeVolume]_block_invoke
- ___54-[MRAVConcreteRoutingDiscoverySession _scheduleReload]_block_invoke
- ___63+[MRAVEndpoint pauseOutputDeviceUIDs:details:queue:completion:]_block_invoke
- ___70-[MRAVOutputContext _scheduleOutputContextDeviceDidChangeNotification]_block_invoke
- ___71-[MRAVOutputContext _scheduleOutputContextDevicesDidChangeNotification]_block_invoke
- ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.125
- ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.125.cold.1
- ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.126
- ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.132
- ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.138
- ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke_2.142
- ___MRHandlePlaybackQueueRequest_block_invoke.113
- ___MRSetNowPlayingInfo_block_invoke.56
- ___MRSetNowPlayingInfo_block_invoke.61
- ____MRServiceHandleAgentMessage_block_invoke
- ___block_descriptor_56_e8_32s_e5_v8?0l
- ___block_descriptor_84_e8_32s40s48s56s64bs_e17_v16?0"NSError"8l
- ___onQueue_MRHandlePlaybackQueueRequest_block_invoke.87
- ___onQueue_MRLoadContentItemAssets_block_invoke.81
- __block_literal_global.132
- __block_literal_global.167
- __block_literal_global.183
- __block_literal_global.197
- __block_literal_global.200
- __block_literal_global.208
- __block_literal_global.213
- __block_literal_global.230
- __block_literal_global.233
- __block_literal_global.253
- __block_literal_global.256
- __block_literal_global.258
- __block_literal_global.262
- __block_literal_global.275
- __block_literal_global.287
- __block_literal_global.312
- __block_literal_global.329
- __block_literal_global.35
- __block_literal_global.55
- __block_literal_global.580
- __block_literal_global.582
- __block_literal_global.623
- __block_literal_global.727
- __block_literal_global.82
- _objc_msgSend$initWithActivityName:maxAllowedTime:windowDuration:handler:
- _objc_msgSend$initializeVolumeCapabilitiesForLegacyCleints
- _objc_msgSend$sharedSystemAudioLocalEndpoint
- _objc_msgSend$update
- _objc_retainAutoreleaseReturnValue

```
