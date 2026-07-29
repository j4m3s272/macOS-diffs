## WiFiPeerToPeer

> `/System/Library/PrivateFrameworks/WiFiPeerToPeer.framework/Versions/A/WiFiPeerToPeer`

```diff

-840.8.0.0.0
-  __TEXT.__text: 0x247d0
-  __TEXT.__auth_stubs: 0x480
-  __TEXT.__objc_methlist: 0x33a4
-  __TEXT.__const: 0xc0
-  __TEXT.__cstring: 0x5483
-  __TEXT.__oslogstring: 0xb0e
+845.22.0.0.0
+  __TEXT.__text: 0x31df0
+  __TEXT.__auth_stubs: 0x490
+  __TEXT.__objc_methlist: 0x4164
+  __TEXT.__const: 0x130
+  __TEXT.__cstring: 0x6b34
   __TEXT.__gcc_except_tab: 0x380
-  __TEXT.__unwind_info: 0x978
-  __TEXT.__objc_classname: 0x779
-  __TEXT.__objc_methname: 0x820d
-  __TEXT.__objc_methtype: 0x1ba1
-  __TEXT.__objc_stubs: 0x41c0
-  __DATA_CONST.__got: 0x1e0
-  __DATA_CONST.__const: 0x388
-  __DATA_CONST.__objc_classlist: 0x140
-  __DATA_CONST.__objc_protolist: 0xc0
+  __TEXT.__oslogstring: 0xb97
+  __TEXT.__unwind_info: 0xbc8
+  __TEXT.__objc_classname: 0x8fa
+  __TEXT.__objc_methname: 0xa2c3
+  __TEXT.__objc_methtype: 0x20bc
+  __TEXT.__objc_stubs: 0x50a0
+  __DATA_CONST.__got: 0x238
+  __DATA_CONST.__const: 0x4f0
+  __DATA_CONST.__objc_classlist: 0x1a0
+  __DATA_CONST.__objc_protolist: 0xd0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1738
-  __DATA_CONST.__objc_protorefs: 0x90
-  __DATA_CONST.__objc_superrefs: 0x130
-  __AUTH_CONST.__auth_got: 0x250
-  __AUTH_CONST.__const: 0xec0
-  __AUTH_CONST.__cfstring: 0x3560
-  __AUTH_CONST.__objc_const: 0x5920
-  __AUTH.__objc_data: 0x1b8
-  __DATA.__objc_ivar: 0x42c
-  __DATA.__data: 0x900
-  __DATA_DIRTY.__objc_data: 0xac8
+  __DATA_CONST.__objc_selrefs: 0x1c80
+  __DATA_CONST.__objc_protorefs: 0xa0
+  __DATA_CONST.__objc_superrefs: 0x190
+  __AUTH_CONST.__auth_got: 0x258
+  __AUTH_CONST.__const: 0x11e0
+  __AUTH_CONST.__cfstring: 0x5540
+  __AUTH_CONST.__objc_const: 0x76c8
+  __AUTH_CONST.__objc_intobj: 0x18
+  __AUTH.__objc_data: 0x370
+  __DATA.__objc_ivar: 0x5bc
+  __DATA.__data: 0x9c0
+  __DATA_DIRTY.__objc_data: 0xcd0
   __DATA_DIRTY.__bss: 0x70
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: EE8579B6-CF63-36B4-B634-F40A5C0393EA
-  Functions: 1062
-  Symbols:   2664
+  UUID: 3E9AAE38-054E-36BE-90FF-1D6626D53984
+  Functions: 1337
+  Symbols:   3309
   CStrings:  0
 
Symbols:
+ +[WiFiAwareBandSchedule supportsSecureCoding]
+ +[WiFiAwareChannelSchedule supportsSecureCoding]
+ +[WiFiAwareDataPathSessionInfo supportsSecureCoding]
+ +[WiFiAwareDataPathState currentState]
+ +[WiFiAwareDataPathState queryNANDataPathState]
+ +[WiFiAwareDataPathState supportsSecureCoding]
+ +[WiFiAwareDataPathState(BoldFormatting) queryNANDataPathState]
+ +[WiFiAwareNDIInfo supportsSecureCoding]
+ +[WiFiAwareRadioSchedule supportsSecureCoding]
+ +[WiFiAwareSrvInfo supportsSecureCoding]
+ +[WiFiAwareSrvSessionInfo supportsSecureCoding]
+ +[WiFiAwareState currentState]
+ +[WiFiAwareState supportsSecureCoding]
+ +[WiFiAwareStateMonitorConfiguration supportsSecureCoding]
+ -[WiFiAwareBandSchedule .cxx_destruct]
+ -[WiFiAwareBandSchedule channels]
+ -[WiFiAwareBandSchedule copyWithZone:]
+ -[WiFiAwareBandSchedule description]
+ -[WiFiAwareBandSchedule encodeWithCoder:]
+ -[WiFiAwareBandSchedule initWithChannels:]
+ -[WiFiAwareBandSchedule initWithCoder:]
+ -[WiFiAwareChannelSchedule .cxx_destruct]
+ -[WiFiAwareChannelSchedule band]
+ -[WiFiAwareChannelSchedule bandwidth]
+ -[WiFiAwareChannelSchedule channel]
+ -[WiFiAwareChannelSchedule copyWithZone:]
+ -[WiFiAwareChannelSchedule description]
+ -[WiFiAwareChannelSchedule encodeWithCoder:]
+ -[WiFiAwareChannelSchedule initWithChannel:bandwidth:band:period:timeBitmap:]
+ -[WiFiAwareChannelSchedule initWithCoder:]
+ -[WiFiAwareChannelSchedule period]
+ -[WiFiAwareChannelSchedule timeBitmap]
+ -[WiFiAwareDataPathSessionInfo .cxx_destruct]
+ -[WiFiAwareDataPathSessionInfo copyWithZone:]
+ -[WiFiAwareDataPathSessionInfo dpId]
+ -[WiFiAwareDataPathSessionInfo dpRole]
+ -[WiFiAwareDataPathSessionInfo encodeWithCoder:]
+ -[WiFiAwareDataPathSessionInfo initWithCoder:]
+ -[WiFiAwareDataPathSessionInfo initWithDpId:dpRole:serviceId:initiatorDataAddress:peerNmiMacAddress:peerDataAddress:sessionState:]
+ -[WiFiAwareDataPathSessionInfo init]
+ -[WiFiAwareDataPathSessionInfo initiatorDataAddress]
+ -[WiFiAwareDataPathSessionInfo peerDataAddress]
+ -[WiFiAwareDataPathSessionInfo peerNmiMacAddress]
+ -[WiFiAwareDataPathSessionInfo serviceId]
+ -[WiFiAwareDataPathSessionInfo sessionState]
+ -[WiFiAwareDataPathState .cxx_destruct]
+ -[WiFiAwareDataPathState copyWithZone:]
+ -[WiFiAwareDataPathState description]
+ -[WiFiAwareDataPathState encodeWithCoder:]
+ -[WiFiAwareDataPathState establishedSessionCounter]
+ -[WiFiAwareDataPathState initWithCoder:]
+ -[WiFiAwareDataPathState initWithInterfaceName:interfaceAddr:isEnabled:totalSessionCounter:establishedSessionCounter:sessionWith24GOnlyPeerCount:rtmSessionRefCount:rtmSessionWith24GOnlyCount:rtmLowLatencySessionRefCount:ndiInfos:preferredChannelNumbers:preferredChannelClasses:ndiSessionInfos:]
+ -[WiFiAwareDataPathState interfaceAddr]
+ -[WiFiAwareDataPathState interfaceName]
+ -[WiFiAwareDataPathState isEnabled]
+ -[WiFiAwareDataPathState mapSessionStateToNumber:]
+ -[WiFiAwareDataPathState ndiInfos]
+ -[WiFiAwareDataPathState ndiSessionInfos]
+ -[WiFiAwareDataPathState preferredChannelClasses]
+ -[WiFiAwareDataPathState preferredChannelNumbers]
+ -[WiFiAwareDataPathState rtmLowLatencySessionRefCount]
+ -[WiFiAwareDataPathState rtmSessionRefCount]
+ -[WiFiAwareDataPathState rtmSessionWith24GOnlyCount]
+ -[WiFiAwareDataPathState sessionWith24GOnlyPeerCount]
+ -[WiFiAwareDataPathState stringForQosType:]
+ -[WiFiAwareDataPathState stringForSecurity:]
+ -[WiFiAwareDataPathState stringForSessionState:]
+ -[WiFiAwareDataPathState totalSessionCounter]
+ -[WiFiAwareDataPathState(BoldFormatting) descriptionWithChangedOptions:]
+ -[WiFiAwareDataPathState(BoldFormatting) descriptionWithChangedOptions:forceAllChangedOptions:]
+ -[WiFiAwareDataPathState(BoldFormatting) getFormattedDataPathStateDescription]
+ -[WiFiAwareDataSession datapathID]
+ -[WiFiAwareDataSession multicastConfiguration]
+ -[WiFiAwareDataSession setMulticastConfiguration:]
+ -[WiFiAwareDatapathConfiguration initWithDiscoveryResult:serviceType:passphrase:pmk:pmkID:serviceSpecificInfo:internetSharingConfiguration:pairingMethod:pairingCachingEnabled:pairSetupServiceSpecificInfo:connectionMode:pairingMetadata:multicastConfiguration:]
+ -[WiFiAwareDatapathConfiguration multicastConfigurationEqual:]
+ -[WiFiAwareDatapathConfiguration multicastConfiguration]
+ -[WiFiAwareDatapathConfiguration setMulticastConfiguration:]
+ -[WiFiAwareDatapathInfo .cxx_destruct]
+ -[WiFiAwareDatapathInfo activate]
+ -[WiFiAwareDatapathInfo deactivate]
+ -[WiFiAwareDatapathInfo deriveSharedSecretForProtocolName:context:derivationMethod:completion:]
+ -[WiFiAwareDatapathInfo handleError:]
+ -[WiFiAwareDatapathInfo initWithDatapathID:role:peerMacAddress:]
+ -[WiFiAwareDatapathInfo performance:]
+ -[WiFiAwareDatapathInfo remoteObjectInterface]
+ -[WiFiAwareDatapathInfo startConnectionUsingProxy:completionHandler:]
+ -[WiFiAwareMulticastConfiguration gtkKey]
+ -[WiFiAwareMulticastConfiguration igtkKey]
+ -[WiFiAwareMulticastConfiguration keyBlob]
+ -[WiFiAwareMulticastConfiguration keyExchangeOverMedium]
+ -[WiFiAwareMulticastConfiguration setGtkKey:]
+ -[WiFiAwareMulticastConfiguration setIgtkKey:]
+ -[WiFiAwareMulticastConfiguration setKeyBlob:]
+ -[WiFiAwareMulticastConfiguration setKeyExchangeOverMedium:]
+ -[WiFiAwareNDIInfo .cxx_destruct]
+ -[WiFiAwareNDIInfo copyWithZone:]
+ -[WiFiAwareNDIInfo encodeWithCoder:]
+ -[WiFiAwareNDIInfo initWithCoder:]
+ -[WiFiAwareNDIInfo initWithNdiName:ndiAddr:sessionCount:security:qosType:]
+ -[WiFiAwareNDIInfo init]
+ -[WiFiAwareNDIInfo ndiAddr]
+ -[WiFiAwareNDIInfo ndiName]
+ -[WiFiAwareNDIInfo qosType]
+ -[WiFiAwareNDIInfo security]
+ -[WiFiAwareNDIInfo sessionCount]
+ -[WiFiAwarePublisher publishKeysBlobForMulticastSession:]
+ -[WiFiAwarePublisher publishPairingRequestEndedWithSubscriber:reason:]
+ -[WiFiAwareRadioSchedule .cxx_destruct]
+ -[WiFiAwareRadioSchedule band24GHz]
+ -[WiFiAwareRadioSchedule band5GHz]
+ -[WiFiAwareRadioSchedule copyWithZone:]
+ -[WiFiAwareRadioSchedule description]
+ -[WiFiAwareRadioSchedule encodeWithCoder:]
+ -[WiFiAwareRadioSchedule infraChannelClass]
+ -[WiFiAwareRadioSchedule infraChannel]
+ -[WiFiAwareRadioSchedule initWithCoder:]
+ -[WiFiAwareRadioSchedule initWithInterfaceName:interfaceAddr:isEnabled:band24GHz:band5GHz:supportsDualBand:supportsSimultaneousDualBand:primaryChannel:secondaryChannel:infraChannel:preferredChannelsCount:preferredChannelNumbers:]
+ -[WiFiAwareRadioSchedule init]
+ -[WiFiAwareRadioSchedule interfaceAddr]
+ -[WiFiAwareRadioSchedule interfaceName]
+ -[WiFiAwareRadioSchedule isEnabled]
+ -[WiFiAwareRadioSchedule preferredChannelClasses]
+ -[WiFiAwareRadioSchedule preferredChannelNumbers]
+ -[WiFiAwareRadioSchedule preferredChannelsCount]
+ -[WiFiAwareRadioSchedule primaryChannelClass]
+ -[WiFiAwareRadioSchedule primaryChannel]
+ -[WiFiAwareRadioSchedule secondaryChannelClass]
+ -[WiFiAwareRadioSchedule secondaryChannel]
+ -[WiFiAwareRadioSchedule setInterfaceAddr:]
+ -[WiFiAwareRadioSchedule setInterfaceName:]
+ -[WiFiAwareRadioSchedule setIsEnabled:]
+ -[WiFiAwareRadioSchedule supportsDualBand]
+ -[WiFiAwareRadioSchedule supportsSimultaneousDualBand]
+ -[WiFiAwareRadioSchedule(DetailedDescription) detailedDescriptionWithChangedOptions:previousSchedule:]
+ -[WiFiAwareRadioSchedule(DetailedDescription) detailedDescriptionWithChangedOptions:previousSchedule:forceAllChangedOptions:]
+ -[WiFiAwareSrvInfo .cxx_destruct]
+ -[WiFiAwareSrvInfo copyWithZone:]
+ -[WiFiAwareSrvInfo description]
+ -[WiFiAwareSrvInfo encodeWithCoder:]
+ -[WiFiAwareSrvInfo initWithCoder:]
+ -[WiFiAwareSrvInfo initWithInterfaceName:interfaceAddr:isEnabled:publishServiceCount:subscribeServiceCount:srvSessionCount:srvSessionInfos:]
+ -[WiFiAwareSrvInfo init]
+ -[WiFiAwareSrvInfo interfaceAddr]
+ -[WiFiAwareSrvInfo interfaceName]
+ -[WiFiAwareSrvInfo isEnabled]
+ -[WiFiAwareSrvInfo publishServiceCount]
+ -[WiFiAwareSrvInfo srvSessionCount]
+ -[WiFiAwareSrvInfo srvSessionInfos]
+ -[WiFiAwareSrvInfo subscribeServiceCount]
+ -[WiFiAwareSrvInfo(DetailedDescription) detailedDescriptionWithChangedOptions:previousSrvInfo:]
+ -[WiFiAwareSrvSessionInfo .cxx_destruct]
+ -[WiFiAwareSrvSessionInfo copyWithZone:]
+ -[WiFiAwareSrvSessionInfo description]
+ -[WiFiAwareSrvSessionInfo encodeWithCoder:]
+ -[WiFiAwareSrvSessionInfo initWithCoder:]
+ -[WiFiAwareSrvSessionInfo initWithSrvId:srvType:srvName:srvHash:ndiInfos:numofPeers:]
+ -[WiFiAwareSrvSessionInfo ndiInfos]
+ -[WiFiAwareSrvSessionInfo numofPeers]
+ -[WiFiAwareSrvSessionInfo srvHash]
+ -[WiFiAwareSrvSessionInfo srvId]
+ -[WiFiAwareSrvSessionInfo srvName]
+ -[WiFiAwareSrvSessionInfo srvType]
+ -[WiFiAwareState .cxx_destruct]
+ -[WiFiAwareState ambtt]
+ -[WiFiAwareState anchorMasterRankM]
+ -[WiFiAwareState anchorMasterRankR]
+ -[WiFiAwareState anchorMaster]
+ -[WiFiAwareState clusterId]
+ -[WiFiAwareState copyWithZone:]
+ -[WiFiAwareState description]
+ -[WiFiAwareState encodeWithCoder:]
+ -[WiFiAwareState hopCount]
+ -[WiFiAwareState immediateMasterRankM]
+ -[WiFiAwareState immediateMasterRankR]
+ -[WiFiAwareState immediateMaster]
+ -[WiFiAwareState initInternal]
+ -[WiFiAwareState initWithCoder:]
+ -[WiFiAwareState initWithInterfaceName:interfaceAddr:isEnabled:isFWElection:nanRole:hopCount:clusterId:selfRankM:selfRankR:immediateMaster:immediateMasterRankM:immediateMasterRankR:anchorMaster:anchorMasterRankM:anchorMasterRankR:ambtt:tsf:]
+ -[WiFiAwareState init]
+ -[WiFiAwareState interfaceAddr]
+ -[WiFiAwareState interfaceName]
+ -[WiFiAwareState isEnabled]
+ -[WiFiAwareState isFWElection]
+ -[WiFiAwareState nanRole]
+ -[WiFiAwareState selfRankM]
+ -[WiFiAwareState selfRankR]
+ -[WiFiAwareState tsf]
+ -[WiFiAwareState(BoldFormatting) descriptionWithChangedOptions:]
+ -[WiFiAwareState(BoldFormatting) descriptionWithChangedOptions:forceAllChangedOptions:]
+ -[WiFiAwareStateMonitor .cxx_destruct]
+ -[WiFiAwareStateMonitor availUpdatedHandler]
+ -[WiFiAwareStateMonitor beginAvailabilityMonitoring]
+ -[WiFiAwareStateMonitor beginDataPathMonitoring]
+ -[WiFiAwareStateMonitor beginMonitoring]
+ -[WiFiAwareStateMonitor beginSrvInfoMonitoring]
+ -[WiFiAwareStateMonitor dpStateUpdatedHandler]
+ -[WiFiAwareStateMonitor endAvailabilityMonitoring]
+ -[WiFiAwareStateMonitor endDataPathMonitoring]
+ -[WiFiAwareStateMonitor endMonitoring]
+ -[WiFiAwareStateMonitor endSrvInfoMonitoring]
+ -[WiFiAwareStateMonitor exportedInterface]
+ -[WiFiAwareStateMonitor exportedObject]
+ -[WiFiAwareStateMonitor getFormattedDataPathStateDescription:]
+ -[WiFiAwareStateMonitor getFormattedRadioScheduleDescription:]
+ -[WiFiAwareStateMonitor getFormattedSrvInfoDescription:]
+ -[WiFiAwareStateMonitor getFormattedStateDescription:]
+ -[WiFiAwareStateMonitor handleConnectionEstablishedWithProxy:]
+ -[WiFiAwareStateMonitor init]
+ -[WiFiAwareStateMonitor lastDataPathStateChangedOptions]
+ -[WiFiAwareStateMonitor lastRadioScheduleChangedOptions]
+ -[WiFiAwareStateMonitor lastRadioSchedule]
+ -[WiFiAwareStateMonitor lastSrvInfoChangedOptions]
+ -[WiFiAwareStateMonitor lastSrvInfo]
+ -[WiFiAwareStateMonitor lastStateChangedOptions]
+ -[WiFiAwareStateMonitor queryNANAvail]
+ -[WiFiAwareStateMonitor queryNANDataPathState]
+ -[WiFiAwareStateMonitor queryNANEnabled]
+ -[WiFiAwareStateMonitor queryNANSrv]
+ -[WiFiAwareStateMonitor queryNANState]
+ -[WiFiAwareStateMonitor setAvailUpdatedHandler:]
+ -[WiFiAwareStateMonitor setDpStateUpdatedHandler:]
+ -[WiFiAwareStateMonitor setLastDataPathStateChangedOptions:]
+ -[WiFiAwareStateMonitor setLastRadioSchedule:]
+ -[WiFiAwareStateMonitor setLastRadioScheduleChangedOptions:]
+ -[WiFiAwareStateMonitor setLastSrvInfo:]
+ -[WiFiAwareStateMonitor setLastSrvInfoChangedOptions:]
+ -[WiFiAwareStateMonitor setLastStateChangedOptions:]
+ -[WiFiAwareStateMonitor setSrvInfoUpdatedHandler:]
+ -[WiFiAwareStateMonitor setStateUpdatedHandler:]
+ -[WiFiAwareStateMonitor srvInfoUpdatedHandler]
+ -[WiFiAwareStateMonitor startConnectionUsingProxy:completionHandler:]
+ -[WiFiAwareStateMonitor stateUpdatedHandler]
+ -[WiFiAwareStateMonitor updatedNANAvailability:]
+ -[WiFiAwareStateMonitor updatedNANAvailabilityWithChangedOptions:changedOptions:]
+ -[WiFiAwareStateMonitor updatedNANAvailabilityWithChangedOptions:changedOptions:forceAllChangedOptions:]
+ -[WiFiAwareStateMonitor updatedNANDpState:]
+ -[WiFiAwareStateMonitor updatedNANDpStateWithChangedOptions:changedOptions:]
+ -[WiFiAwareStateMonitor updatedNANDpStateWithChangedOptions:changedOptions:forceAllChangedOptions:]
+ -[WiFiAwareStateMonitor updatedNANSrvInfo:]
+ -[WiFiAwareStateMonitor updatedNANSrvInfoWithChangedOptions:changedOptions:]
+ -[WiFiAwareStateMonitor updatedNANSrvInfoWithChangedOptions:changedOptions:forceAllChangedOptions:]
+ -[WiFiAwareStateMonitor updatedNANState:]
+ -[WiFiAwareStateMonitor updatedNANStateWithChangedOptions:changedOptions:]
+ -[WiFiAwareStateMonitor updatedNANStateWithChangedOptions:changedOptions:forceAllChangedOptions:]
+ -[WiFiAwareStateMonitorConfiguration copyWithZone:]
+ -[WiFiAwareStateMonitorConfiguration description]
+ -[WiFiAwareStateMonitorConfiguration encodeWithCoder:]
+ -[WiFiAwareStateMonitorConfiguration initWithCoder:]
+ -[WiFiAwareStateMonitorConfiguration init]
+ -[WiFiAwareStateMonitorConfiguration options]
+ -[WiFiAwareStateMonitorConfiguration setOptions:]
+ GCC_except_table21
+ GCC_except_table27
+ GCC_except_table31
+ GCC_except_table35
+ GCC_except_table39
+ GCC_except_table43
+ GCC_except_table44
+ OBJC_IVAR_$_WiFiAwareBandSchedule._channels
+ OBJC_IVAR_$_WiFiAwareChannelSchedule._band
+ OBJC_IVAR_$_WiFiAwareChannelSchedule._bandwidth
+ OBJC_IVAR_$_WiFiAwareChannelSchedule._channel
+ OBJC_IVAR_$_WiFiAwareChannelSchedule._period
+ OBJC_IVAR_$_WiFiAwareChannelSchedule._timeBitmap
+ OBJC_IVAR_$_WiFiAwareDataPathSessionInfo._dpId
+ OBJC_IVAR_$_WiFiAwareDataPathSessionInfo._dpRole
+ OBJC_IVAR_$_WiFiAwareDataPathSessionInfo._initiatorDataAddress
+ OBJC_IVAR_$_WiFiAwareDataPathSessionInfo._peerDataAddress
+ OBJC_IVAR_$_WiFiAwareDataPathSessionInfo._peerNmiMacAddress
+ OBJC_IVAR_$_WiFiAwareDataPathSessionInfo._serviceId
+ OBJC_IVAR_$_WiFiAwareDataPathSessionInfo._sessionState
+ OBJC_IVAR_$_WiFiAwareDataPathState._establishedSessionCounter
+ OBJC_IVAR_$_WiFiAwareDataPathState._interfaceAddr
+ OBJC_IVAR_$_WiFiAwareDataPathState._interfaceName
+ OBJC_IVAR_$_WiFiAwareDataPathState._isEnabled
+ OBJC_IVAR_$_WiFiAwareDataPathState._ndiInfos
+ OBJC_IVAR_$_WiFiAwareDataPathState._ndiSessionInfos
+ OBJC_IVAR_$_WiFiAwareDataPathState._preferredChannelClasses
+ OBJC_IVAR_$_WiFiAwareDataPathState._preferredChannelNumbers
+ OBJC_IVAR_$_WiFiAwareDataPathState._rtmLowLatencySessionRefCount
+ OBJC_IVAR_$_WiFiAwareDataPathState._rtmSessionRefCount
+ OBJC_IVAR_$_WiFiAwareDataPathState._rtmSessionWith24GOnlyCount
+ OBJC_IVAR_$_WiFiAwareDataPathState._sessionWith24GOnlyPeerCount
+ OBJC_IVAR_$_WiFiAwareDataPathState._totalSessionCounter
+ OBJC_IVAR_$_WiFiAwareDataSession._multicastConfiguration
+ OBJC_IVAR_$_WiFiAwareDatapathConfiguration._multicastConfiguration
+ OBJC_IVAR_$_WiFiAwareDatapathInfo._datapathID
+ OBJC_IVAR_$_WiFiAwareDatapathInfo._peerMacAddress
+ OBJC_IVAR_$_WiFiAwareDatapathInfo._role
+ OBJC_IVAR_$_WiFiAwareDatapathInfo._xpcConnection
+ OBJC_IVAR_$_WiFiAwareMulticastConfiguration._gtkKey
+ OBJC_IVAR_$_WiFiAwareMulticastConfiguration._igtkKey
+ OBJC_IVAR_$_WiFiAwareMulticastConfiguration._keyBlob
+ OBJC_IVAR_$_WiFiAwareMulticastConfiguration._keyExchangeOverMedium
+ OBJC_IVAR_$_WiFiAwareNDIInfo._ndiAddr
+ OBJC_IVAR_$_WiFiAwareNDIInfo._ndiName
+ OBJC_IVAR_$_WiFiAwareNDIInfo._qosType
+ OBJC_IVAR_$_WiFiAwareNDIInfo._security
+ OBJC_IVAR_$_WiFiAwareNDIInfo._sessionCount
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._band24GHz
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._band5GHz
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._infraChannel
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._infraChannelClass
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._interfaceAddr
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._interfaceName
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._isEnabled
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._preferredChannelClasses
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._preferredChannelNumbers
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._preferredChannelsCount
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._primaryChannel
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._primaryChannelClass
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._secondaryChannel
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._secondaryChannelClass
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._supportsDualBand
+ OBJC_IVAR_$_WiFiAwareRadioSchedule._supportsSimultaneousDualBand
+ OBJC_IVAR_$_WiFiAwareSrvInfo._interfaceAddr
+ OBJC_IVAR_$_WiFiAwareSrvInfo._interfaceName
+ OBJC_IVAR_$_WiFiAwareSrvInfo._isEnabled
+ OBJC_IVAR_$_WiFiAwareSrvInfo._publishServiceCount
+ OBJC_IVAR_$_WiFiAwareSrvInfo._srvSessionCount
+ OBJC_IVAR_$_WiFiAwareSrvInfo._srvSessionInfos
+ OBJC_IVAR_$_WiFiAwareSrvInfo._subscribeServiceCount
+ OBJC_IVAR_$_WiFiAwareSrvSessionInfo._ndiInfos
+ OBJC_IVAR_$_WiFiAwareSrvSessionInfo._numofPeers
+ OBJC_IVAR_$_WiFiAwareSrvSessionInfo._srvHash
+ OBJC_IVAR_$_WiFiAwareSrvSessionInfo._srvId
+ OBJC_IVAR_$_WiFiAwareSrvSessionInfo._srvName
+ OBJC_IVAR_$_WiFiAwareSrvSessionInfo._srvType
+ OBJC_IVAR_$_WiFiAwareState._ambtt
+ OBJC_IVAR_$_WiFiAwareState._anchorMaster
+ OBJC_IVAR_$_WiFiAwareState._anchorMasterRankM
+ OBJC_IVAR_$_WiFiAwareState._anchorMasterRankR
+ OBJC_IVAR_$_WiFiAwareState._clusterId
+ OBJC_IVAR_$_WiFiAwareState._hopCount
+ OBJC_IVAR_$_WiFiAwareState._immediateMaster
+ OBJC_IVAR_$_WiFiAwareState._immediateMasterRankM
+ OBJC_IVAR_$_WiFiAwareState._immediateMasterRankR
+ OBJC_IVAR_$_WiFiAwareState._interfaceAddr
+ OBJC_IVAR_$_WiFiAwareState._interfaceName
+ OBJC_IVAR_$_WiFiAwareState._isEnabled
+ OBJC_IVAR_$_WiFiAwareState._isFWElection
+ OBJC_IVAR_$_WiFiAwareState._nanRole
+ OBJC_IVAR_$_WiFiAwareState._selfRankM
+ OBJC_IVAR_$_WiFiAwareState._selfRankR
+ OBJC_IVAR_$_WiFiAwareState._tsf
+ OBJC_IVAR_$_WiFiAwareStateMonitor._availUpdatedHandler
+ OBJC_IVAR_$_WiFiAwareStateMonitor._dpStateUpdatedHandler
+ OBJC_IVAR_$_WiFiAwareStateMonitor._lastDataPathStateChangedOptions
+ OBJC_IVAR_$_WiFiAwareStateMonitor._lastRadioSchedule
+ OBJC_IVAR_$_WiFiAwareStateMonitor._lastRadioScheduleChangedOptions
+ OBJC_IVAR_$_WiFiAwareStateMonitor._lastSrvInfo
+ OBJC_IVAR_$_WiFiAwareStateMonitor._lastSrvInfoChangedOptions
+ OBJC_IVAR_$_WiFiAwareStateMonitor._lastStateChangedOptions
+ OBJC_IVAR_$_WiFiAwareStateMonitor._remoteProxy
+ OBJC_IVAR_$_WiFiAwareStateMonitor._srvInfoUpdatedHandler
+ OBJC_IVAR_$_WiFiAwareStateMonitor._stateUpdatedHandler
+ OBJC_IVAR_$_WiFiAwareStateMonitor._xpcConnection
+ OBJC_IVAR_$_WiFiAwareStateMonitorConfiguration._options
+ _AWDLTrafficRegistrationServiceContinuityRealTimeGroup
+ _NSStringFromClass
+ _OBJC_CLASS_$_NSConstantIntegerNumber
+ _OBJC_CLASS_$_NSNull
+ _OBJC_CLASS_$_WiFiAwareBandSchedule
+ _OBJC_CLASS_$_WiFiAwareChannelSchedule
+ _OBJC_CLASS_$_WiFiAwareDataPathSessionInfo
+ _OBJC_CLASS_$_WiFiAwareDataPathState
+ _OBJC_CLASS_$_WiFiAwareDatapathInfo
+ _OBJC_CLASS_$_WiFiAwareNDIInfo
+ _OBJC_CLASS_$_WiFiAwareRadioSchedule
+ _OBJC_CLASS_$_WiFiAwareSrvInfo
+ _OBJC_CLASS_$_WiFiAwareSrvSessionInfo
+ _OBJC_CLASS_$_WiFiAwareState
+ _OBJC_CLASS_$_WiFiAwareStateMonitor
+ _OBJC_CLASS_$_WiFiAwareStateMonitorConfiguration
+ _OBJC_METACLASS_$_WiFiAwareBandSchedule
+ _OBJC_METACLASS_$_WiFiAwareChannelSchedule
+ _OBJC_METACLASS_$_WiFiAwareDataPathSessionInfo
+ _OBJC_METACLASS_$_WiFiAwareDataPathState
+ _OBJC_METACLASS_$_WiFiAwareDatapathInfo
+ _OBJC_METACLASS_$_WiFiAwareNDIInfo
+ _OBJC_METACLASS_$_WiFiAwareRadioSchedule
+ _OBJC_METACLASS_$_WiFiAwareSrvInfo
+ _OBJC_METACLASS_$_WiFiAwareSrvSessionInfo
+ _OBJC_METACLASS_$_WiFiAwareState
+ _OBJC_METACLASS_$_WiFiAwareStateMonitor
+ _OBJC_METACLASS_$_WiFiAwareStateMonitorConfiguration
+ _WiFiAwareQoSTypeToString
+ _WiFiAwareSecurityTypeToString
+ __125-[WiFiAwareRadioSchedule(DetailedDescription) detailedDescriptionWithChangedOptions:previousSchedule:forceAllChangedOptions:]_block_invoke.266
+ __77-[WiFiAwarePublisher generateDiversifiedPINForDataSession:completionHandler:]_block_invoke.130
+ __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.152
+ __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.153
+ __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.166
+ __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.170
+ __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.172
+ __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke_2.171
+ __79-[WiFiAwarePublisher generateStatisticsReportForDataSession:completionHandler:]_block_invoke.125
+ __81-[AWDLServiceDiscoveryManager getActiveTrafficRegistrationWithCompletionHandler:]_block_invoke.194
+ __82-[AWDLServiceDiscoveryManager setTrafficRegistration:onInvalidationHandler:error:]_block_invoke.175
+ __95-[WiFiAwareSrvInfo(DetailedDescription) detailedDescriptionWithChangedOptions:previousSrvInfo:]_block_invoke.192
+ __95-[WiFiAwareSrvInfo(DetailedDescription) detailedDescriptionWithChangedOptions:previousSrvInfo:]_block_invoke.201
+ __OBJC_$_CLASS_METHODS_WiFiAwareBandSchedule
+ __OBJC_$_CLASS_METHODS_WiFiAwareChannelSchedule
+ __OBJC_$_CLASS_METHODS_WiFiAwareDataPathSessionInfo
+ __OBJC_$_CLASS_METHODS_WiFiAwareDataPathState(BoldFormatting)
+ __OBJC_$_CLASS_METHODS_WiFiAwareNDIInfo
+ __OBJC_$_CLASS_METHODS_WiFiAwareRadioSchedule
+ __OBJC_$_CLASS_METHODS_WiFiAwareSrvInfo
+ __OBJC_$_CLASS_METHODS_WiFiAwareSrvSessionInfo
+ __OBJC_$_CLASS_METHODS_WiFiAwareState
+ __OBJC_$_CLASS_METHODS_WiFiAwareStateMonitorConfiguration
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareBandSchedule
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareChannelSchedule
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareDataPathSessionInfo
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareDataPathState
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareNDIInfo
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareRadioSchedule
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareSrvInfo
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareSrvSessionInfo
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareState
+ __OBJC_$_CLASS_PROP_LIST_WiFiAwareStateMonitorConfiguration
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareBandSchedule
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareChannelSchedule
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareDataPathSessionInfo
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareDataPathState(BoldFormatting)
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareDatapathInfo
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareNDIInfo
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareRadioSchedule(DetailedDescription)
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareSrvInfo(DetailedDescription)
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareSrvSessionInfo
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareState(BoldFormatting)
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareStateMonitor
+ __OBJC_$_INSTANCE_METHODS_WiFiAwareStateMonitorConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareBandSchedule
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareChannelSchedule
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareDataPathSessionInfo
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareDataPathState
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareDatapathInfo
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareNDIInfo
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareRadioSchedule
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareSrvInfo
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareSrvSessionInfo
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareState
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareStateMonitor
+ __OBJC_$_INSTANCE_VARIABLES_WiFiAwareStateMonitorConfiguration
+ __OBJC_$_PROP_LIST_WiFiAwareBandSchedule
+ __OBJC_$_PROP_LIST_WiFiAwareChannelSchedule
+ __OBJC_$_PROP_LIST_WiFiAwareDataPathSessionInfo
+ __OBJC_$_PROP_LIST_WiFiAwareDataPathState
+ __OBJC_$_PROP_LIST_WiFiAwareDatapathInfo
+ __OBJC_$_PROP_LIST_WiFiAwareNDIInfo
+ __OBJC_$_PROP_LIST_WiFiAwareRadioSchedule
+ __OBJC_$_PROP_LIST_WiFiAwareSrvInfo
+ __OBJC_$_PROP_LIST_WiFiAwareSrvSessionInfo
+ __OBJC_$_PROP_LIST_WiFiAwareState
+ __OBJC_$_PROP_LIST_WiFiAwareStateMonitor
+ __OBJC_$_PROP_LIST_WiFiAwareStateMonitorConfiguration
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_WiFiAwareDatapathInfoXPC
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_WiFiAwareStateMonitorXPCDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_WiFiAwareDatapathInfoXPC
+ __OBJC_$_PROTOCOL_METHOD_TYPES_WiFiAwareStateMonitorXPCDelegate
+ __OBJC_$_PROTOCOL_REFS_WiFiAwareDatapathInfoXPC
+ __OBJC_$_PROTOCOL_REFS_WiFiAwareStateMonitorXPCDelegate
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareBandSchedule
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareChannelSchedule
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareDataPathSessionInfo
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareDataPathState
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareDatapathInfo
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareNDIInfo
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareRadioSchedule
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareSrvInfo
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareSrvSessionInfo
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareState
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareStateMonitor
+ __OBJC_CLASS_PROTOCOLS_$_WiFiAwareStateMonitorConfiguration
+ __OBJC_CLASS_RO_$_WiFiAwareBandSchedule
+ __OBJC_CLASS_RO_$_WiFiAwareChannelSchedule
+ __OBJC_CLASS_RO_$_WiFiAwareDataPathSessionInfo
+ __OBJC_CLASS_RO_$_WiFiAwareDataPathState
+ __OBJC_CLASS_RO_$_WiFiAwareDatapathInfo
+ __OBJC_CLASS_RO_$_WiFiAwareNDIInfo
+ __OBJC_CLASS_RO_$_WiFiAwareRadioSchedule
+ __OBJC_CLASS_RO_$_WiFiAwareSrvInfo
+ __OBJC_CLASS_RO_$_WiFiAwareSrvSessionInfo
+ __OBJC_CLASS_RO_$_WiFiAwareState
+ __OBJC_CLASS_RO_$_WiFiAwareStateMonitor
+ __OBJC_CLASS_RO_$_WiFiAwareStateMonitorConfiguration
+ __OBJC_LABEL_PROTOCOL_$_WiFiAwareDatapathInfoXPC
+ __OBJC_LABEL_PROTOCOL_$_WiFiAwareStateMonitorXPCDelegate
+ __OBJC_METACLASS_RO_$_WiFiAwareBandSchedule
+ __OBJC_METACLASS_RO_$_WiFiAwareChannelSchedule
+ __OBJC_METACLASS_RO_$_WiFiAwareDataPathSessionInfo
+ __OBJC_METACLASS_RO_$_WiFiAwareDataPathState
+ __OBJC_METACLASS_RO_$_WiFiAwareDatapathInfo
+ __OBJC_METACLASS_RO_$_WiFiAwareNDIInfo
+ __OBJC_METACLASS_RO_$_WiFiAwareRadioSchedule
+ __OBJC_METACLASS_RO_$_WiFiAwareSrvInfo
+ __OBJC_METACLASS_RO_$_WiFiAwareSrvSessionInfo
+ __OBJC_METACLASS_RO_$_WiFiAwareState
+ __OBJC_METACLASS_RO_$_WiFiAwareStateMonitor
+ __OBJC_METACLASS_RO_$_WiFiAwareStateMonitorConfiguration
+ __OBJC_PROTOCOL_$_WiFiAwareDatapathInfoXPC
+ __OBJC_PROTOCOL_$_WiFiAwareStateMonitorXPCDelegate
+ __OBJC_PROTOCOL_REFERENCE_$_WiFiAwareDatapathInfoXPC
+ __OBJC_PROTOCOL_REFERENCE_$_WiFiAwareStateMonitorXPCDelegate
+ ___125-[WiFiAwareRadioSchedule(DetailedDescription) detailedDescriptionWithChangedOptions:previousSchedule:forceAllChangedOptions:]_block_invoke
+ ___30+[WiFiAwareState currentState]_block_invoke
+ ___30+[WiFiAwareState currentState]_block_invoke_2
+ ___36-[WiFiAwareStateMonitor queryNANSrv]_block_invoke
+ ___36-[WiFiAwareStateMonitor queryNANSrv]_block_invoke_2
+ ___37-[WiFiAwareDatapathInfo performance:]_block_invoke
+ ___38-[WiFiAwareStateMonitor queryNANAvail]_block_invoke
+ ___38-[WiFiAwareStateMonitor queryNANAvail]_block_invoke_2
+ ___38-[WiFiAwareStateMonitor queryNANState]_block_invoke
+ ___38-[WiFiAwareStateMonitor queryNANState]_block_invoke_2
+ ___40-[WiFiAwareStateMonitor queryNANEnabled]_block_invoke
+ ___40-[WiFiAwareStateMonitor queryNANEnabled]_block_invoke_2
+ ___47+[WiFiAwareDataPathState queryNANDataPathState]_block_invoke
+ ___47+[WiFiAwareDataPathState queryNANDataPathState]_block_invoke_2
+ ___63+[WiFiAwareDataPathState(BoldFormatting) queryNANDataPathState]_block_invoke
+ ___63+[WiFiAwareDataPathState(BoldFormatting) queryNANDataPathState]_block_invoke_2
+ ___87-[WiFiAwareState(BoldFormatting) descriptionWithChangedOptions:forceAllChangedOptions:]_block_invoke
+ ___95-[WiFiAwareDataPathState(BoldFormatting) descriptionWithChangedOptions:forceAllChangedOptions:]_block_invoke
+ ___95-[WiFiAwareDatapathInfo deriveSharedSecretForProtocolName:context:derivationMethod:completion:]_block_invoke
+ ___95-[WiFiAwareSrvInfo(DetailedDescription) detailedDescriptionWithChangedOptions:previousSrvInfo:]_block_invoke
+ ___95-[WiFiAwareSrvInfo(DetailedDescription) detailedDescriptionWithChangedOptions:previousSrvInfo:]_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e24_v16?0"WiFiAwareState"8l
+ ___block_descriptor_40_e8_32bs_e26_v16?0"WiFiAwareSrvInfo"8l
+ ___block_descriptor_40_e8_32bs_e32_v16?0"WiFiAwareDataPathState"8l
+ ___block_descriptor_40_e8_32bs_e32_v16?0"WiFiAwareRadioSchedule"8l
+ ___block_descriptor_40_e8_32bs_e36_v16?0"<WiFiAwareDatapathInfoXPC>"8l
+ ___block_descriptor_40_e8_32bs_e41_"NSString"24?0"NSString"8"NSString"16l
+ ___block_descriptor_40_e8_32bs_e8_v12?0B8l
+ ___block_descriptor_40_e8_32s_e18_B16?0"NSString"8l
+ ___block_descriptor_41_e8_32bs_e41_"NSString"24?0"NSString"8"NSString"16l
+ ___block_descriptor_41_e8_32s_e18_B16?0"NSString"8l
+ ___block_descriptor_41_e8_32s_e41_"NSString"24?0"NSString"8"NSString"16l
+ ___block_descriptor_48_e8_32s40bs_e46_B24?0"WiFiAwareSrvSessionInfo"8"NSString"16l
+ ___block_descriptor_64_e8_32s40s48bs_e36_v16?0"<WiFiAwareDatapathInfoXPC>"8l
+ __block_literal_global.196
+ __block_literal_global.198
+ __block_literal_global.200
+ __block_literal_global.202
+ __block_literal_global.204
+ __block_literal_global.244
+ __block_literal_global.277
+ __block_literal_global.283
+ __block_literal_global.286
+ __block_literal_global.291
+ __block_literal_global.304
+ __block_literal_global.400
+ __block_literal_global.530
+ __block_literal_global.644
+ __block_literal_global.646
+ __block_literal_global.649
+ _objc_msgSend$allKeys
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$availUpdatedHandler
+ _objc_msgSend$band
+ _objc_msgSend$band24GHz
+ _objc_msgSend$band5GHz
+ _objc_msgSend$beginMonitoring
+ _objc_msgSend$channel
+ _objc_msgSend$channels
+ _objc_msgSend$containsString:
+ _objc_msgSend$createDatapathInfoWithDatapathID:role:peerMacAddress:completion:
+ _objc_msgSend$deactivate
+ _objc_msgSend$decodeInt64ForKey:
+ _objc_msgSend$decodeIntForKey:
+ _objc_msgSend$deleteCharactersInRange:
+ _objc_msgSend$deriveSharedSecretForProtocolName:context:derivationMethod:completion:
+ _objc_msgSend$descriptionWithChangedOptions:
+ _objc_msgSend$descriptionWithChangedOptions:forceAllChangedOptions:
+ _objc_msgSend$detailedDescriptionWithChangedOptions:previousSchedule:forceAllChangedOptions:
+ _objc_msgSend$detailedDescriptionWithChangedOptions:previousSrvInfo:
+ _objc_msgSend$dpId
+ _objc_msgSend$dpRole
+ _objc_msgSend$dpStateUpdatedHandler
+ _objc_msgSend$encodeInt64:forKey:
+ _objc_msgSend$encodeInt:forKey:
+ _objc_msgSend$endMonitoring
+ _objc_msgSend$establishedSessionCounter
+ _objc_msgSend$getFormattedDataPathStateDescription
+ _objc_msgSend$gtkKey
+ _objc_msgSend$hasPrefix:
+ _objc_msgSend$hasSuffix:
+ _objc_msgSend$igtkKey
+ _objc_msgSend$infraChannel
+ _objc_msgSend$initWithChannel:bandwidth:band:period:timeBitmap:
+ _objc_msgSend$initWithChannels:
+ _objc_msgSend$initWithDiscoveryResult:serviceType:passphrase:pmk:pmkID:serviceSpecificInfo:internetSharingConfiguration:pairingMethod:pairingCachingEnabled:pairSetupServiceSpecificInfo:connectionMode:pairingMetadata:multicastConfiguration:
+ _objc_msgSend$initWithDpId:dpRole:serviceId:initiatorDataAddress:peerNmiMacAddress:peerDataAddress:sessionState:
+ _objc_msgSend$initWithInterfaceName:interfaceAddr:isEnabled:band24GHz:band5GHz:supportsDualBand:supportsSimultaneousDualBand:primaryChannel:secondaryChannel:infraChannel:preferredChannelsCount:preferredChannelNumbers:
+ _objc_msgSend$initWithInterfaceName:interfaceAddr:isEnabled:isFWElection:nanRole:hopCount:clusterId:selfRankM:selfRankR:immediateMaster:immediateMasterRankM:immediateMasterRankR:anchorMaster:anchorMasterRankM:anchorMasterRankR:ambtt:tsf:
+ _objc_msgSend$initWithInterfaceName:interfaceAddr:isEnabled:publishServiceCount:subscribeServiceCount:srvSessionCount:srvSessionInfos:
+ _objc_msgSend$initWithInterfaceName:interfaceAddr:isEnabled:totalSessionCounter:establishedSessionCounter:sessionWith24GOnlyPeerCount:rtmSessionRefCount:rtmSessionWith24GOnlyCount:rtmLowLatencySessionRefCount:ndiInfos:preferredChannelNumbers:preferredChannelClasses:ndiSessionInfos:
+ _objc_msgSend$initWithNdiName:ndiAddr:sessionCount:security:qosType:
+ _objc_msgSend$initWithSrvId:srvType:srvName:srvHash:ndiInfos:numofPeers:
+ _objc_msgSend$interfaceAddr
+ _objc_msgSend$keyBlob
+ _objc_msgSend$keyExchangeOverMedium
+ _objc_msgSend$lastDataPathStateChangedOptions
+ _objc_msgSend$lastRadioSchedule
+ _objc_msgSend$lastRadioScheduleChangedOptions
+ _objc_msgSend$lastSrvInfo
+ _objc_msgSend$lastSrvInfoChangedOptions
+ _objc_msgSend$lastStateChangedOptions
+ _objc_msgSend$mutableCopy
+ _objc_msgSend$ndiAddr
+ _objc_msgSend$ndiInfos
+ _objc_msgSend$ndiName
+ _objc_msgSend$ndiSessionInfos
+ _objc_msgSend$null
+ _objc_msgSend$numofPeers
+ _objc_msgSend$objectAtIndexedSubscript:
+ _objc_msgSend$objectForKeyedSubscript:
+ _objc_msgSend$pairingRequestEndedForPublisher:bySubscriber:reason:
+ _objc_msgSend$peerDataAddress
+ _objc_msgSend$peerNmiMacAddress
+ _objc_msgSend$performance:
+ _objc_msgSend$period
+ _objc_msgSend$preferredChannelClasses
+ _objc_msgSend$preferredChannelNumbers
+ _objc_msgSend$preferredChannelsCount
+ _objc_msgSend$primaryChannel
+ _objc_msgSend$publisher:getKeysBlobForMulticastSession:
+ _objc_msgSend$qosType
+ _objc_msgSend$queryNANAvailWithCompletionHandler:
+ _objc_msgSend$queryNANDataPathState
+ _objc_msgSend$queryNANDataPathStateWithCompletionHandler:
+ _objc_msgSend$queryNANEnabledWithCompletionHandler:
+ _objc_msgSend$queryNANSrvWithCompletionHandler:
+ _objc_msgSend$queryNANStateWithCompletionHandler:
+ _objc_msgSend$rangeOfString:
+ _objc_msgSend$rangeOfString:options:
+ _objc_msgSend$rtmLowLatencySessionRefCount
+ _objc_msgSend$rtmSessionRefCount
+ _objc_msgSend$rtmSessionWith24GOnlyCount
+ _objc_msgSend$secondaryChannel
+ _objc_msgSend$security
+ _objc_msgSend$serviceId
+ _objc_msgSend$sessionCount
+ _objc_msgSend$sessionState
+ _objc_msgSend$sessionWith24GOnlyPeerCount
+ _objc_msgSend$setGtkKey:
+ _objc_msgSend$setIgtkKey:
+ _objc_msgSend$setKeyBlob:
+ _objc_msgSend$setKeyExchangeOverMedium:
+ _objc_msgSend$setLastDataPathStateChangedOptions:
+ _objc_msgSend$setLastRadioSchedule:
+ _objc_msgSend$setLastRadioScheduleChangedOptions:
+ _objc_msgSend$setLastSrvInfo:
+ _objc_msgSend$setLastSrvInfoChangedOptions:
+ _objc_msgSend$setLastStateChangedOptions:
+ _objc_msgSend$setObject:forKeyedSubscript:
+ _objc_msgSend$sortedArrayUsingSelector:
+ _objc_msgSend$srvHash
+ _objc_msgSend$srvId
+ _objc_msgSend$srvInfoUpdatedHandler
+ _objc_msgSend$srvName
+ _objc_msgSend$srvSessionInfos
+ _objc_msgSend$srvType
+ _objc_msgSend$startMonitoringNANStateWithConfiguration:completionHandler:
+ _objc_msgSend$stringForQosType:
+ _objc_msgSend$stringForSecurity:
+ _objc_msgSend$stringForSessionState:
+ _objc_msgSend$stringValue
+ _objc_msgSend$substringToIndex:
+ _objc_msgSend$supportsDualBand
+ _objc_msgSend$supportsSimultaneousDualBand
+ _objc_msgSend$timeBitmap
+ _objc_msgSend$totalSessionCounter
+ _objc_msgSend$updatedNANAvailabilityWithChangedOptions:changedOptions:
+ _objc_msgSend$updatedNANDpStateWithChangedOptions:changedOptions:
+ _objc_msgSend$updatedNANSrvInfoWithChangedOptions:changedOptions:
+ _objc_msgSend$updatedNANStateWithChangedOptions:changedOptions:
+ _objc_opt_new
- +[WiFiAwareDatapathPerformanceReport performanceFor:datapathType:peerMacAddress:]
- -[WiFiAwareDatapathConfiguration initWithDiscoveryResult:serviceType:passphrase:pmk:pmkID:serviceSpecificInfo:internetSharingConfiguration:pairingMethod:pairingCachingEnabled:pairSetupServiceSpecificInfo:connectionMode:pairingMetadata:]
- GCC_except_table22
- GCC_except_table26
- GCC_except_table30
- GCC_except_table34
- GCC_except_table38
- GCC_except_table42
- GCC_except_table46
- __77-[WiFiAwarePublisher generateDiversifiedPINForDataSession:completionHandler:]_block_invoke.125
- __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.140
- __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.141
- __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.154
- __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.158
- __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke.160
- __79-[AWDLServiceDiscoveryManager _usingAWDLDiscoveryManagerProxy:onSuccess:error:]_block_invoke_2.159
- __79-[WiFiAwarePublisher generateStatisticsReportForDataSession:completionHandler:]_block_invoke.120
- __81-[AWDLServiceDiscoveryManager getActiveTrafficRegistrationWithCompletionHandler:]_block_invoke.182
- __82-[AWDLServiceDiscoveryManager setTrafficRegistration:onInvalidationHandler:error:]_block_invoke.163
- ___81+[WiFiAwareDatapathPerformanceReport performanceFor:datapathType:peerMacAddress:]_block_invoke
- ___block_descriptor_49_e8_32s_e40_v24?0"<WiFiP2PXPCProtocol>"8?<v?>16l
- __block_literal_global.184
- __block_literal_global.186
- __block_literal_global.188
- __block_literal_global.190
- __block_literal_global.192
- __block_literal_global.232
- __block_literal_global.292
- __block_literal_global.388
- __block_literal_global.632
- __block_literal_global.634
- __block_literal_global.637
- _objc_msgSend$initWithDiscoveryResult:serviceType:passphrase:pmk:pmkID:serviceSpecificInfo:internetSharingConfiguration:pairingMethod:pairingCachingEnabled:pairSetupServiceSpecificInfo:connectionMode:pairingMetadata:
- _objc_msgSend$queryPerformanceReportFor:datapathType:peerMacAddress:completion:
- _objc_retainAutoreleaseReturnValue

```
