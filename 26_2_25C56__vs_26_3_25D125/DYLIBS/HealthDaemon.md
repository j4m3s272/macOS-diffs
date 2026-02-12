## HealthDaemon

> `/System/Library/PrivateFrameworks/HealthDaemon.framework/Versions/A/HealthDaemon`

```diff

-6200.3.10.0.0
-  __TEXT.__text: 0x8045a0
+6200.4.9.0.0
+  __TEXT.__text: 0x8052e0
   __TEXT.__auth_stubs: 0x4490
-  __TEXT.__objc_methlist: 0x4330c
+  __TEXT.__objc_methlist: 0x433cc
   __TEXT.__const: 0x1de8c
-  __TEXT.__cstring: 0x7c105
+  __TEXT.__cstring: 0x7c1ee
   __TEXT.__constg_swiftt: 0x145c
   __TEXT.__swift5_typeref: 0xbb9
   __TEXT.__swift5_builtin: 0x50

   __TEXT.__swift5_proto: 0x100
   __TEXT.__swift5_protos: 0x1c
   __TEXT.__swift5_capture: 0x4d8
-  __TEXT.__oslogstring: 0x3efab
+  __TEXT.__oslogstring: 0x3f092
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_assocty: 0xf0
   __TEXT.__swift_as_entry: 0x48
   __TEXT.__swift_as_ret: 0x60
-  __TEXT.__gcc_except_tab: 0x37f10
+  __TEXT.__gcc_except_tab: 0x37e0c
   __TEXT.__ustring: 0x70
-  __TEXT.__unwind_info: 0x1c8c0
+  __TEXT.__unwind_info: 0x1c900
   __TEXT.__eh_frame: 0x2308
-  __TEXT.__objc_classname: 0xc468
-  __TEXT.__objc_methname: 0x8ce45
-  __TEXT.__objc_methtype: 0x1684e
-  __TEXT.__objc_stubs: 0x4eb00
-  __DATA_CONST.__got: 0x5420
-  __DATA_CONST.__const: 0xbf78
-  __DATA_CONST.__objc_classlist: 0x29a0
+  __TEXT.__objc_classname: 0xc4a7
+  __TEXT.__objc_methname: 0x8d0b1
+  __TEXT.__objc_methtype: 0x1685b
+  __TEXT.__objc_stubs: 0x4ec60
+  __DATA_CONST.__got: 0x5430
+  __DATA_CONST.__const: 0xbf98
+  __DATA_CONST.__objc_classlist: 0x29a8
   __DATA_CONST.__objc_catlist: 0x4a0
-  __DATA_CONST.__objc_protolist: 0x990
+  __DATA_CONST.__objc_protolist: 0x998
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x197e8
+  __DATA_CONST.__objc_selrefs: 0x19850
   __DATA_CONST.__objc_protorefs: 0x1d8
-  __DATA_CONST.__objc_superrefs: 0x1d58
+  __DATA_CONST.__objc_superrefs: 0x1d60
   __DATA_CONST.__objc_arraydata: 0x84a0
   __AUTH_CONST.__auth_got: 0x2260
   __AUTH_CONST.__auth_ptr: 0x398
-  __AUTH_CONST.__const: 0x22e08
-  __AUTH_CONST.__cfstring: 0x3cae0
-  __AUTH_CONST.__objc_const: 0x7c810
+  __AUTH_CONST.__const: 0x22eb8
+  __AUTH_CONST.__cfstring: 0x3cb00
+  __AUTH_CONST.__objc_const: 0x7c9a0
   __AUTH_CONST.__objc_arrayobj: 0x1ed8
-  __AUTH_CONST.__objc_intobj: 0x3dc8
+  __AUTH_CONST.__objc_intobj: 0x3de0
   __AUTH_CONST.__objc_doubleobj: 0x3c0
   __AUTH_CONST.__objc_dictobj: 0x118
-  __AUTH.__objc_data: 0xcef0
+  __AUTH.__objc_data: 0xcf40
   __AUTH.__data: 0x738
-  __DATA.__objc_ivar: 0x42ec
-  __DATA.__data: 0x7fb8
+  __DATA.__objc_ivar: 0x42f8
+  __DATA.__data: 0x8018
   __DATA.__common: 0x24
   __DATA.__bss: 0x18a0
-  __DATA_DIRTY.__objc_ivar: 0xe5c
+  __DATA_DIRTY.__objc_ivar: 0xe64
   __DATA_DIRTY.__objc_data: 0xe1f0
   __DATA_DIRTY.__data: 0x200
   __DATA_DIRTY.__bss: 0x380

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 75453826-F416-3873-89CF-70DD737385D0
-  Functions: 34593
-  Symbols:   70410
+  UUID: CFFE3600-CE57-305E-BB6B-17CCEBC01C3F
+  Functions: 34611
+  Symbols:   70461
   CStrings:  0
 
Symbols:
+ -[HDMirroredWorkoutSessionServer _cancelDisconnectTimerIfNeeded]
+ -[HDMirroredWorkoutSessionServer _cancelNearbyDeviceTimeoutTimerIfNeeded]
+ -[HDMirroredWorkoutSessionServer _scheduleNearbyDeviceTimeoutTimerIfNeeded]
+ -[HDMirroredWorkoutSessionServer _scheduleNearbyDeviceTimeoutTimer]
+ -[HDMirroredWorkoutSessionServer initWithProfile:configuration:sessionUUID:globalState:clientBundleIdentifier:connectedDeviceIDSIdentifier:]
+ -[HDMirroredWorkoutSessionServer nearbyDeviceTimeoutInterval]
+ -[HDMirroredWorkoutSessionServer rapportMessengerNearbyDeviceFoundWithIdentifier:]
+ -[HDMirroredWorkoutSessionServer rapportMessengerNearbyDeviceLostWithIdentifier:]
+ -[HDMirroredWorkoutSessionServer unit_test_setConnectedDeviceIDSIdentifier:]
+ -[HDRapportMessenger _handleIncomingRequest:idsIdentifier:responseHandler:]
+ -[HDRapportMessenger addNearbyDeviceObserver:]
+ -[HDRapportMessenger currentlyConnectedDeviceIDSIdentifiers]
+ -[HDRapportMessenger nearbyDeviceFoundWithIdentifier:]
+ -[HDRapportMessenger nearbyDeviceLostWithIdentifier:]
+ -[HDRapportMessenger removeNearbyDeviceObserver:]
+ -[HDRapportMessenger searchForNearbyDevices]
+ -[HDWorkoutMirroringManager _createServerWithData:idsIdentifier:completion:]
+ -[HDWorkoutMirroringManager rapportMessenger:didReceiveRequest:idsIdentifier:data:responseHandler:]
+ -[HDWorkoutSessionRapportSyncController rapportMessenger:didReceiveRequest:idsIdentifier:data:responseHandler:]
+ -[_HDProvenanceIdentifier .cxx_destruct]
+ -[_HDProvenanceIdentifier description]
+ -[_HDProvenanceIdentifier deviceID]
+ -[_HDProvenanceIdentifier initWithSourceID:deviceID:]
+ -[_HDProvenanceIdentifier sourceID]
+ OBJC_IVAR_$_HDRapportMessenger._deviceObservers
+ OBJC_IVAR_$_HDRapportMessenger._lock_isNearbyDeviceSearchActive
+ OBJC_IVAR_$__HDProvenanceIdentifier._deviceID
+ OBJC_IVAR_$__HDProvenanceIdentifier._sourceID
+ _OBJC_CLASS_$__HDProvenanceIdentifier
+ _OBJC_METACLASS_$__HDProvenanceIdentifier
+ _RPOptionSenderIDSDeviceID
+ _RPOptionTimeoutSeconds
+ __44-[HDRapportMessenger searchForNearbyDevices]_block_invoke.337
+ __44-[HDRapportMessenger searchForNearbyDevices]_block_invoke.338
+ __65-[HDWorkoutSessionRapportSyncController _sendPendingTransactions]_block_invoke.375
+ __72-[HDWorkoutCondenser _performPeriodicActivityWithBatchLimit:completion:]_block_invoke.437
+ __72-[HDWorkoutCondenser _performPeriodicActivityWithBatchLimit:completion:]_block_invoke.438
+ __81-[HDWorkoutSessionRapportSyncController sendRequest:transaction:responseHandler:]_block_invoke.367
+ __98+[HDWorkoutCondenser _getOriginalProvenancesWithWithQuantityType:workoutEntity:transaction:error:]_block_invoke.376
+ __99-[HDWorkoutMirroringManager rapportMessenger:didReceiveRequest:idsIdentifier:data:responseHandler:]_block_invoke.323
+ __OBJC_$_INSTANCE_METHODS__HDProvenanceIdentifier
+ __OBJC_$_INSTANCE_VARIABLES__HDProvenanceIdentifier
+ __OBJC_$_PROP_LIST__HDProvenanceIdentifier
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_HDRapportMessengerNearbyDeviceObserver
+ __OBJC_$_PROTOCOL_METHOD_TYPES_HDRapportMessengerNearbyDeviceObserver
+ __OBJC_$_PROTOCOL_REFS_HDRapportMessengerNearbyDeviceObserver
+ __OBJC_CLASS_RO_$__HDProvenanceIdentifier
+ __OBJC_LABEL_PROTOCOL_$_HDRapportMessengerNearbyDeviceObserver
+ __OBJC_METACLASS_RO_$__HDProvenanceIdentifier
+ __OBJC_PROTOCOL_$_HDRapportMessengerNearbyDeviceObserver
+ ___111-[HDWorkoutSessionRapportSyncController rapportMessenger:didReceiveRequest:idsIdentifier:data:responseHandler:]_block_invoke
+ ___44-[HDRapportMessenger searchForNearbyDevices]_block_invoke
+ ___53-[HDRapportMessenger nearbyDeviceLostWithIdentifier:]_block_invoke
+ ___54-[HDRapportMessenger nearbyDeviceFoundWithIdentifier:]_block_invoke
+ ___60-[HDRapportMessenger currentlyConnectedDeviceIDSIdentifiers]_block_invoke
+ ___67-[HDMirroredWorkoutSessionServer _scheduleNearbyDeviceTimeoutTimer]_block_invoke
+ ___69+[HDWorkoutCondenser _hasCorruptedSamplesOrDatums:transaction:error:]_block_invoke
+ ___75-[HDRapportMessenger _handleIncomingRequest:idsIdentifier:responseHandler:]_block_invoke
+ ___75-[HDRapportMessenger _handleIncomingRequest:idsIdentifier:responseHandler:]_block_invoke_2
+ ___98+[HDWorkoutCondenser _getOriginalProvenancesWithWithQuantityType:workoutEntity:transaction:error:]_block_invoke
+ ___99-[HDWorkoutMirroringManager rapportMessenger:didReceiveRequest:idsIdentifier:data:responseHandler:]_block_invoke
+ ___block_descriptor_32_e31_16?0"RPCompanionLinkDevice"8l
+ ___block_descriptor_40_e8_32r_e47_B104?0q8q16[16C]24d32d40q48q56d64d72d80q88^96l
+ ___block_descriptor_40_e8_32s_e50_v16?0"<HDRapportMessengerNearbyDeviceObserver>"8l
+ ___block_descriptor_40_e8_32w_e31_v16?0"RPCompanionLinkDevice"8l
+ ___block_descriptor_48_e8_32s40bs_e41_v32?0"NSData"8"NSString"16"NSError"24l
+ ___block_descriptor_48_e8_32s_e40_v16?0"HDMirroredWorkoutSessionServer"8l
+ ___block_descriptor_64_e8_32s40s48s56bs_e41_v32?0"NSData"8"NSString"16"NSError"24l
+ ___block_descriptor_80_e8_32s40s48s56s64s72bs_e38_v16?0"<HDRapportMessengerObserver>"8l
+ ___block_descriptor_88_e8_32s40s48s56s64s72s80bs_e44_v24?0"HDWorkoutSessionServer"8"NSError"16l
+ __block_literal_global.369
+ _objc_msgSend$_cancelDisconnectTimerIfNeeded
+ _objc_msgSend$_cancelNearbyDeviceTimeoutTimerIfNeeded
+ _objc_msgSend$_createServerWithData:idsIdentifier:completion:
+ _objc_msgSend$_handleIncomingRequest:idsIdentifier:responseHandler:
+ _objc_msgSend$_scheduleNearbyDeviceTimeoutTimer
+ _objc_msgSend$_scheduleNearbyDeviceTimeoutTimerIfNeeded
+ _objc_msgSend$activeDevices
+ _objc_msgSend$addNearbyDeviceObserver:
+ _objc_msgSend$currentlyConnectedDeviceIDSIdentifiers
+ _objc_msgSend$idsDeviceIdentifier
+ _objc_msgSend$initWithProfile:configuration:sessionUUID:globalState:clientBundleIdentifier:connectedDeviceIDSIdentifier:
+ _objc_msgSend$initWithSourceID:deviceID:
+ _objc_msgSend$nearbyDeviceFoundWithIdentifier:
+ _objc_msgSend$nearbyDeviceLostWithIdentifier:
+ _objc_msgSend$nearbyDeviceTimeoutInterval
+ _objc_msgSend$rapportMessenger:didReceiveRequest:idsIdentifier:data:responseHandler:
+ _objc_msgSend$rapportMessengerNearbyDeviceFoundWithIdentifier:
+ _objc_msgSend$rapportMessengerNearbyDeviceLostWithIdentifier:
+ _objc_msgSend$searchForNearbyDevices
+ _objc_msgSend$setControlFlags:
+ _objc_msgSend$setDeviceFoundHandler:
+ _objc_msgSend$setDeviceLostHandler:
- -[HDMirroredWorkoutSessionServer cancelDisconnectTimerIfNeeded]
- -[HDMirroredWorkoutSessionServer initWithProfile:configuration:sessionUUID:globalState:clientBundleIdentifier:]
- -[HDRapportMessenger _handleIncomingRequest:responseHandler:]
- -[HDWorkoutMirroringManager _createServerWithData:completion:]
- -[HDWorkoutMirroringManager rapportMessenger:didReceiveRequest:data:responseHandler:]
- -[HDWorkoutSessionRapportSyncController _cancelReceiveHeartbeatTimeout]
- -[HDWorkoutSessionRapportSyncController _lock_cancelReceiveHeartbeatTimeout]
- -[HDWorkoutSessionRapportSyncController _receiveHeartbeatDidTimeout]
- -[HDWorkoutSessionRapportSyncController _scheduleReceiveHeartbeatTimeout]
- -[HDWorkoutSessionRapportSyncController heartbeatReceiveTimeout]
- -[HDWorkoutSessionRapportSyncController rapportMessenger:didReceiveRequest:data:responseHandler:]
- -[HDWorkoutSessionRapportSyncController receivedHeartbeatWithCompletion:]
- OBJC_IVAR_$_HDWorkoutSessionRapportSyncController._receiveHeartbeatTimeoutSource
- __65-[HDWorkoutSessionRapportSyncController _sendPendingTransactions]_block_invoke.378
- __72-[HDWorkoutCondenser _performPeriodicActivityWithBatchLimit:completion:]_block_invoke.429
- __72-[HDWorkoutCondenser _performPeriodicActivityWithBatchLimit:completion:]_block_invoke.430
- __80+[HDWorkoutCondenser _getProvenancesWithQuantityType:workout:transaction:error:]_block_invoke.372
- __81-[HDWorkoutSessionRapportSyncController sendRequest:transaction:responseHandler:]_block_invoke.370
- __85-[HDWorkoutMirroringManager rapportMessenger:didReceiveRequest:data:responseHandler:]_block_invoke.323
- ___102+[HDWorkoutCondenser _condenseSamplesWithQuantityType:workout:entity:configuration:transaction:error:]_block_invoke
- ___61-[HDRapportMessenger _handleIncomingRequest:responseHandler:]_block_invoke
- ___61-[HDRapportMessenger _handleIncomingRequest:responseHandler:]_block_invoke_2
- ___73-[HDWorkoutSessionRapportSyncController _scheduleReceiveHeartbeatTimeout]_block_invoke
- ___80+[HDWorkoutCondenser _getProvenancesWithQuantityType:workout:transaction:error:]_block_invoke
- ___85-[HDWorkoutMirroringManager rapportMessenger:didReceiveRequest:data:responseHandler:]_block_invoke
- ___97-[HDWorkoutSessionRapportSyncController rapportMessenger:didReceiveRequest:data:responseHandler:]_block_invoke
- ___block_descriptor_48_e8_32s40bs_e28_v24?0"NSData"8"NSError"16l
- ___block_descriptor_56_e8_32s40s_e40_v16?0"HDMirroredWorkoutSessionServer"8l
- ___block_descriptor_64_e8_32s40s48s56bs_e28_v24?0"NSData"8"NSError"16l
- ___block_descriptor_72_e8_32s40s48s56s64bs_e38_v16?0"<HDRapportMessengerObserver>"8l
- ___block_descriptor_80_e8_32s40s48s56s64s72bs_e44_v24?0"HDWorkoutSessionServer"8"NSError"16l
- __block_literal_global.358
- __block_literal_global.372
- _objc_msgSend$_cancelReceiveHeartbeatTimeout
- _objc_msgSend$_createServerWithData:completion:
- _objc_msgSend$_handleIncomingRequest:responseHandler:
- _objc_msgSend$_lock_cancelReceiveHeartbeatTimeout
- _objc_msgSend$_receiveHeartbeatDidTimeout
- _objc_msgSend$_scheduleReceiveHeartbeatTimeout
- _objc_msgSend$cancelDisconnectTimerIfNeeded
- _objc_msgSend$heartbeatReceiveTimeout
- _objc_msgSend$initWithProfile:configuration:sessionUUID:globalState:clientBundleIdentifier:
- _objc_msgSend$rapportMessenger:didReceiveRequest:data:responseHandler:
- _objc_msgSend$receivedHeartbeatWithCompletion:

```
