## AVConference

> `/System/Library/PrivateFrameworks/AVConference.framework/Versions/A/AVConference`

```diff

-2190.4.1.0.0
-  __TEXT.__text: 0x78a3b0
+2195.5.1.0.0
+  __TEXT.__text: 0x72e410
   __TEXT.__auth_stubs: 0x54a0
-  __TEXT.__objc_methlist: 0x351e0
-  __TEXT.__const: 0x18600
-  __TEXT.__cstring: 0x8c26c
-  __TEXT.__oslogstring: 0x114865
-  __TEXT.__gcc_except_tab: 0x2ecc
+  __TEXT.__objc_methlist: 0x35248
+  __TEXT.__const: 0x17e40
+  __TEXT.__cstring: 0x8c9cf
+  __TEXT.__oslogstring: 0x117d84
+  __TEXT.__gcc_except_tab: 0x2ed4
   __TEXT.__ustring: 0x2d4
-  __TEXT.__unwind_info: 0x10860
+  __TEXT.__unwind_info: 0x109e8
   __TEXT.__objc_classname: 0x4ebf
-  __TEXT.__objc_methname: 0x7c42b
-  __TEXT.__objc_methtype: 0x27ef9
-  __TEXT.__objc_stubs: 0x4d340
+  __TEXT.__objc_methname: 0x7c5df
+  __TEXT.__objc_methtype: 0x27f8b
+  __TEXT.__objc_stubs: 0x4d440
   __DATA_CONST.__got: 0x1650
-  __DATA_CONST.__const: 0x3640
+  __DATA_CONST.__const: 0x3668
   __DATA_CONST.__objc_classlist: 0x12e0
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x490
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x16348
+  __DATA_CONST.__objc_selrefs: 0x16380
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x10c8
   __DATA_CONST.__objc_arraydata: 0x25e0
   __AUTH_CONST.__auth_got: 0x2a68
   __AUTH_CONST.__auth_ptr: 0x148
-  __AUTH_CONST.__const: 0x7b48
-  __AUTH_CONST.__cfstring: 0x25a40
-  __AUTH_CONST.__objc_const: 0x631f0
+  __AUTH_CONST.__const: 0x7b68
+  __AUTH_CONST.__cfstring: 0x25be0
+  __AUTH_CONST.__objc_const: 0x632c0
   __AUTH_CONST.__objc_intobj: 0x44a0
   __AUTH_CONST.__objc_arrayobj: 0x1b18
   __AUTH_CONST.__objc_floatobj: 0x30

   __AUTH_CONST.__objc_dictobj: 0x2d0
   __AUTH.__objc_data: 0xeb0
   __AUTH.__data: 0x8
-  __DATA.__objc_ivar: 0x6c64
+  __DATA.__objc_ivar: 0x6c7c
   __DATA.__data: 0x7940
   __DATA.__bss: 0x948
   __DATA.__common: 0x9

   - /usr/lib/libspindump.dylib
   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
-  UUID: A3FAFFEF-7BCA-3F93-A4A9-4AE4457253D2
-  Functions: 31482
-  Symbols:   61618
+  UUID: D0D1EB96-F261-3ACE-84CE-248B8569BA59
+  Functions: 32108
+  Symbols:   64329
   CStrings:  0
 
Symbols:
+ +[VCHardwareSettings supportsOutOfProcessAudioDecodingForFormat:]
+ -[VCAudioRelayIOController initWithRelayType:relayIOType:].cold.1
+ -[VCAudioRelayIOController initWithRelayType:relayIOType:].cold.2
+ -[VCAudioRelayIOController initWithRelayType:relayIOType:].cold.3
+ -[VCAudioRelayIOController initWithRelayType:relayIOType:].cold.4
+ -[VCConnectionManagerIDS updateLocalLinkTechnology:]
+ -[VCHardwareSettingsEmbedded supportsOutOfProcessAudioDecodingForFormat:]
+ -[VCHardwareSettingsMac supportsOutOfProcessAudioDecodingForFormat:]
+ -[VCSessionParticipantLocal qualityTierTableForStreamToken:withRedundancyEnabled:]
+ -[VCSessionUplinkBandwidthAllocatorOneToOne enableRedundancy:forStreamToken:]
+ -[VCSessionUplinkBandwidthAllocatorOneToOne enableRedundancy:forStreamToken:updateNow:]
+ -[VCSessionUplinkBandwidthAllocatorOneToOne enableRedundancy:forStreamToken:updateNow:].cold.1
+ -[VCSessionUplinkBandwidthAllocatorOneToOne enableRedundancy:forStreamToken:updateNow:].cold.2
+ -[VCSessionUplinkBandwidthAllocatorOneToOne init].cold.4
+ -[VCTransportSessionIDS handleLocalLinkTechnologyChanged:]
+ GCC_except_table105
+ GCC_except_table116
+ GCC_except_table117
+ GCC_except_table139
+ GCC_except_table143
+ GCC_except_table144
+ GCC_except_table76
+ OBJC_IVAR_$_VCConnectionIDS._localLinkTechnology
+ OBJC_IVAR_$_VCSession._isECNCapableByABTest
+ OBJC_IVAR_$_VCSession._isECNForcedByCarrier
+ OBJC_IVAR_$_VCSession._supportECNForDTCommSlice
+ OBJC_IVAR_$_VCSessionUplinkBandwidthAllocatorOneToOne._bandwidthAllocationTable
+ OBJC_IVAR_$_VCSessionUplinkBandwidthAllocatorOneToOne._redundancyGroupsEnabled
+ OBJC_IVAR_$_VCVideoReceiverDefault._remoteFramesLock
+ OBJC_IVAR_$_VCVideoStream._videoReceiverFeedbackDelegateStrong
+ OBJC_IVAR_$_VCVideoStream._videoReceiverFeedbackDelegateWeak
+ SoundDec_Create.cold.7
+ VCAudioIOControllerIOState_Finalize.cold.1
+ VCAudioIOControllerIOState_Initialize.cold.1
+ VCAudioIOControllerIOState_Initialize.cold.2
+ VCAudioIOControllerIOState_Initialize.cold.3
+ VCAudioIOControllerIOState_Initialize.cold.4
+ VCAudioIOControllerIOState_Initialize.cold.5
+ _OUTLINED_FUNCTION_57
+ _OUTLINED_FUNCTION_58
+ _OUTLINED_FUNCTION_59
+ _OUTLINED_FUNCTION_60
+ _OUTLINED_FUNCTION_61
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_63
+ _OUTLINED_FUNCTION_64
+ _OUTLINED_FUNCTION_65
+ _OUTLINED_FUNCTION_66
+ _OUTLINED_FUNCTION_67
+ _OUTLINED_FUNCTION_68
+ _OUTLINED_FUNCTION_69
+ _OUTLINED_FUNCTION_70
+ _RTCPAddXRPacket.cold.1
+ _RTCPAddXRPacket.cold.2
+ _RTCPAddXRPacket.cold.3
+ _RTCPAddXRPacket.cold.4
+ _RTCPAddXRPacket.cold.5
+ _VCAudioIOControllerIOState_Finalize
+ _VCAudioIOControllerIOState_Initialize
+ _VCConnectionIDS_LocalLinkTechnology
+ _VCConnectionIDS_SetLocalLinkTechnology
+ _VCConnection_IsL4SModeEnabled
+ _VCConnection_IsLocalUltraConstrained
+ _VCConnection_IsRemoteUltraConstrained
+ _VCECNEnabledForDTCommSlice
+ _VCFeatureFlagManager_UseOutOfProcessAudioDecodingForFormat
+ _VCStatisticsCollectorQueue_Dequeue.cold.1
+ _VideoTransmitter_GetStreamIndexFromAttachment.cold.1
+ __28-[VCSession dispatchedStart]_block_invoke.638
+ __28-[VCSession dispatchedStart]_block_invoke.639
+ __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.633
+ __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.634
+ __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke_2.635
+ __49-[VCSession vcSessionParticipantDidStopReacting:]_block_invoke.301
+ __50-[VCSession dispatchedParticipant:didStart:error:]_block_invoke.648
+ __51-[VCSession vcSessionParticipant:reactionDidStart:]_block_invoke.296
+ __53-[VCSession dispatchedStopWithError:didRemoteCancel:]_block_invoke.647
+ __59-[VCScreenCaptureManager stopScreenShareAndNotifyDelegate:]_block_invoke.cold.1
+ __63-[VCSession vcSessionParticipant:audioPaused:didSucceed:error:]_block_invoke.246
+ __63-[VCSession vcSessionParticipant:videoPaused:didSucceed:error:]_block_invoke.256
+ __64-[VCSession vcSessionParticipant:audioEnabled:didSucceed:error:]_block_invoke.216
+ __64-[VCSession vcSessionParticipant:videoEnabled:didSucceed:error:]_block_invoke.228
+ __65-[VCConnectionManager checkMediaQualityDegradedForParticipantID:]_block_invoke.213
+ __65-[VCSession vcSessionParticipant:screenEnabled:didSucceed:error:]_block_invoke.233
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.229
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.229.cold.1
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.229.cold.2
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.229.cold.3
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.229.cold.4
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.230
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.238
+ __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke_2.231
+ __69-[VCScreenCaptureManager picker:pickedContentFilter:forStream:error:]_block_invoke.cold.1
+ __69-[VCSession rateController:targetBitrateDidChange:rateChangeCounter:]_block_invoke.314
+ __69-[VCSession updateParticipantConfigurations:sessionPresentationInfo:]_block_invoke.370
+ __82-[VCSession(OneToOne) dispatchedSetOneToOneModeEnabled:isLocal:configurationDict:]_block_invoke.89
+ __83-[VCSession vcSessionParticipant:mediaMixingDidChangeForMediaType:mixingMediaType:]_block_invoke.286
+ __84-[VCSession vcSessionParticipant:mediaStateDidChange:forMediaType:didSucceed:error:]_block_invoke.283
+ __85-[VCSession(OneToOne) completionHandlerOneToOneEnabled:didSucceed:configurationDict:]_block_invoke.73
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_VCSessionUplinkBandwidthAllocator
+ __RTCPAddReportPacket
+ __RTCPAddXRPacket
+ __RTCPProcessCustomReportPacket
+ __RecvMessageUDP_block_invoke.9
+ __SoundDec_PrepareAudioConverter_block_invoke.cold.1
+ __VCConnectionIDS_IsL4SModeEnabled
+ __VCConnectionIDS_IsLocalUltraConstrained
+ __VCConnectionIDS_IsRemoteUltraConstrained
+ __VCConnectionLegacy_IsL4SModeEnabled
+ __VCConnectionLegacy_IsLocalUltraConstrained
+ __VCConnectionLegacy_IsRemoteUltraConstrained
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__110unique_ptrI9DFTSetupsNS_14default_deleteIS1_EEED1B9nqe210106Ev
+ __ZNSt3__115allocate_sharedB9nqe210106IN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS4_EEEENS1_23shared_instance_managerIS4_E8observerEEENS_9allocatorISB_EEJS7_SA_ELi0EEENS_10shared_ptrIT_EERKT0_DpOT1_
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorI32tagVCAudioHALPluginTimestampInfoEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
+ __ZNSt3__119__shared_weak_count16__release_sharedB9nqe210106Ev
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__16vectorI24CAStreamBasicDescriptionNS_9allocatorIS1_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorI24CAStreamBasicDescriptionNS_9allocatorIS1_EEE9push_backB9nqe210106EOS1_
+ __ZNSt3__16vectorI32tagVCAudioHALPluginTimestampInfoNS_9allocatorIS1_EEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorI32tagVCAudioHALPluginTimestampInfoNS_9allocatorIS1_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorI32tagVCAudioHALPluginTimestampInfoNS_9allocatorIS1_EEEC2B9nqe210106EmRKS1_
+ __ZNSt3__16vectorINS_8weak_ptrIN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS5_EEEENS2_23shared_instance_managerIS5_E8observerEEEEENS_9allocatorISD_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__19allocatorINS_8weak_ptrIN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS5_EEEENS2_23shared_instance_managerIS5_E8observerEEEEEE17allocate_at_leastB9nqe210106Em
+ __ZNSt3__19remove_ifB9nqe210106INS_11__wrap_iterIPNS_8weak_ptrIN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS6_EEEENS3_23shared_instance_managerIS6_E8observerEEEEEEEZNSB_14remove_expiredEvEUlRKT_E_EESH_SH_SH_T0_
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___51-[VCVideoCaptureServer copyRealtimeStatsDictionary]_block_invoke
+ ___59-[VCScreenCaptureManager stopScreenShareAndNotifyDelegate:]_block_invoke
+ ___SoundDec_PrepareAudioConverter_block_invoke
+ ___VCVideoStream_DidReceiveRemoteFrame_block_invoke.915
+ ___VideoTransmitter_TransmitEncodedFrame_block_invoke.cold.1
+ __block_descriptor_tmp.10
+ __block_descriptor_tmp.34
+ __block_literal_global.1056
+ __block_literal_global.140
+ __block_literal_global.147
+ __block_literal_global.166
+ __block_literal_global.201
+ __block_literal_global.249
+ __block_literal_global.436
+ __block_literal_global.49
+ __block_literal_global.76
+ __block_literal_global.87
+ __block_literal_global.96
+ _objc_msgSend$enableRedundancy:forStreamToken:
+ _objc_msgSend$enableRedundancy:forStreamToken:updateNow:
+ _objc_msgSend$handleLocalLinkTechnologyChanged:
+ _objc_msgSend$localLinkTechnology
+ _objc_msgSend$qualityTierTableForStreamToken:withRedundancyEnabled:
+ _objc_msgSend$setCompanionSettingsVideoDataOutput:
+ _objc_msgSend$supportsOutOfProcessAudioDecodingForFormat:
+ _objc_msgSend$updateLocalLinkTechnology:
+ _objc_msgSend$updateVideoDataOutputVideoSettingResolution:requestHeight:captureFormat:
+ _reportingSelfTerminateSyncSymptom
- -[VCAudioManager initWithAudioSessionMode:].cold.10
- -[VCAudioManager initWithAudioSessionMode:].cold.11
- -[VCAudioManager initWithAudioSessionMode:].cold.8
- -[VCAudioManager initWithAudioSessionMode:].cold.9
- -[VCSessionParticipantLocal calculateUplinkTotalBitrateForMediaStreams:]
- -[VCSessionParticipantLocal qualityTierTableForStreamToken:]
- GCC_except_table121
- GCC_except_table134
- GCC_except_table141
- GCC_except_table145
- GCC_except_table146
- GCC_except_table90
- OBJC_IVAR_$_VCSessionParticipantLocal._redundancyEnabledStreamGroups
- OBJC_IVAR_$_VCSessionUplinkBandwidthAllocatorOneToOne._bandwithAllocationTable
- OBJC_IVAR_$_VCSessionUplinkBandwidthAllocatorOneToOne._redundancyEnabled
- PrepareOFTCRC32.cold.1
- RTCPPackSendControlParameter.cold.1
- RTPSendRTCP.cold.21
- RTPSendRTCP.cold.22
- RTPSendRTCP.cold.23
- RTPSendRTCP.cold.24
- RTPSendRTCP.cold.25
- SoundDec_AudioConverterInstantiate.cold.1
- VCConnectionHealthMonitor_ReportConnectionHealthWithStatsHistory.cold.1
- VCConnectionHealthMonitor_ReportConnectionHealthWithStatsHistory.cold.2
- VCSDInfoIsSrcDstInfoMatchedWithIP.cold.2
- VTP_SendOnePacketWithSocket.cold.2
- _RTPGetRTPSocketForMediaQueue.cold.3
- _RTPSetReceiveStatusFlags.cold.4
- _RTPTransport_PacketExtensionLength.cold.4
- _SoundDec_AudioConverterInstantiate
- _VCStatisticsHistory_GetStatsHistoryElementIndex.cold.1
- _VCVideoPacketBuffer_AssembleFrame.cold.14
- _VTP_SendWithSourceDestinationInfo.cold.8
- _VideoReceiver_DequeueAndDecode.cold.17
- _VideoReceiver_NoVideoDisplayedTimeoutCallback.cold.2
- __28-[VCSession dispatchedStart]_block_invoke.635
- __28-[VCSession dispatchedStart]_block_invoke.636
- __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.627
- __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke.631
- __48-[VCSession dispatchedAddParticipantWithConfig:]_block_invoke_2.632
- __49-[VCSession vcSessionParticipantDidStopReacting:]_block_invoke.298
- __50-[VCSession dispatchedParticipant:didStart:error:]_block_invoke.645
- __51-[VCSession vcSessionParticipant:reactionDidStart:]_block_invoke.293
- __53-[VCSession dispatchedStopWithError:didRemoteCancel:]_block_invoke.644
- __63-[VCSession vcSessionParticipant:audioPaused:didSucceed:error:]_block_invoke.243
- __63-[VCSession vcSessionParticipant:videoPaused:didSucceed:error:]_block_invoke.253
- __64-[VCSession vcSessionParticipant:audioEnabled:didSucceed:error:]_block_invoke.213
- __64-[VCSession vcSessionParticipant:videoEnabled:didSucceed:error:]_block_invoke.225
- __65-[VCConnectionManager checkMediaQualityDegradedForParticipantID:]_block_invoke.210
- __65-[VCSession vcSessionParticipant:screenEnabled:didSucceed:error:]_block_invoke.230
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227.cold.1
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227.cold.2
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227.cold.3
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.227.cold.4
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.228
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke.234
- __69-[AVConferenceXPCServer(XPCManagement) _xpc_handle_incoming_request:]_block_invoke_2.229
- __69-[VCSession rateController:targetBitrateDidChange:rateChangeCounter:]_block_invoke.311
- __69-[VCSession updateParticipantConfigurations:sessionPresentationInfo:]_block_invoke.367
- __82-[VCSession(OneToOne) dispatchedSetOneToOneModeEnabled:isLocal:configurationDict:]_block_invoke.86
- __83-[VCSession vcSessionParticipant:mediaMixingDidChangeForMediaType:mixingMediaType:]_block_invoke.283
- __84-[VCSession vcSessionParticipant:mediaStateDidChange:forMediaType:didSucceed:error:]_block_invoke.280
- __85-[VCSession(OneToOne) completionHandlerOneToOneEnabled:didSucceed:configurationDict:]_block_invoke.70
- __AVCStatisticsCollector_AddActualBitrateInfo
- __RecvMessageUDP_block_invoke.8
- __VRDump_VideoReceiverDumpEventType_EventNameForType
- __ZN13MultiRadixFFT23CplxOutOfPlaceTransformEPK15DSPSplitComplexPS0_i
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__110unique_ptrI9DFTSetupsNS_14default_deleteIS1_EEED1B8ne200100Ev
- __ZNSt3__115allocate_sharedB8ne200100IN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS4_EEEENS1_23shared_instance_managerIS4_E8observerEEENS_9allocatorISB_EEJS7_SA_ELi0EEENS_10shared_ptrIT_EERKT0_DpOT1_
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorI32tagVCAudioHALPluginTimestampInfoEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
- __ZNSt3__119__shared_weak_count16__release_sharedB8ne200100Ev
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__16vectorI24CAStreamBasicDescriptionNS_9allocatorIS1_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorI24CAStreamBasicDescriptionNS_9allocatorIS1_EEE9push_backB8ne200100EOS1_
- __ZNSt3__16vectorI32tagVCAudioHALPluginTimestampInfoNS_9allocatorIS1_EEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorI32tagVCAudioHALPluginTimestampInfoNS_9allocatorIS1_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorI32tagVCAudioHALPluginTimestampInfoNS_9allocatorIS1_EEEC2B8ne200100EmRKS1_
- __ZNSt3__16vectorINS_8weak_ptrIN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS5_EEEENS2_23shared_instance_managerIS5_E8observerEEEEENS_9allocatorISD_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIfNS_9allocatorIfEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__19allocatorINS_8weak_ptrIN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS5_EEEENS2_23shared_instance_managerIS5_E8observerEEEEEE17allocate_at_leastB8ne200100Em
- __ZNSt3__19remove_ifB8ne200100INS_11__wrap_iterIPNS_8weak_ptrIN5caulk17lifetime_observedINS_10unique_ptrI9DFTSetupsNS_14default_deleteIS6_EEEENS3_23shared_instance_managerIS6_E8observerEEEEEEEZNSB_14remove_expiredEvEUlRKT_E_EESH_SH_SH_T0_
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- __ZZN9GKMLTBaseC1EvE9step_size
- ___VCVideoStream_DidReceiveRemoteFrame_block_invoke.912
- __block_descriptor_tmp.28
- __block_literal_global.1051
- __block_literal_global.141
- __block_literal_global.160
- __block_literal_global.164
- __block_literal_global.183
- __block_literal_global.207
- __block_literal_global.37
- __block_literal_global.433
- __block_literal_global.46
- __block_literal_global.81
- __block_literal_global.84
- _nw_interface_get_l4s_mode
- _objc_msgSend$qualityTierTableForStreamToken:

```
