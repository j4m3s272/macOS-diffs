## MediaRemote

> `/System/Library/PrivateFrameworks/MediaRemote.framework/Versions/A/MediaRemote`

```diff

-4025.240.1.0.0
-  __TEXT.__text: 0x30f0cc
+4025.340.1.0.0
+  __TEXT.__text: 0x3105c4
   __TEXT.__auth_stubs: 0x1460
-  __TEXT.__objc_methlist: 0x2a104
+  __TEXT.__objc_methlist: 0x2a204
   __TEXT.__const: 0x580
-  __TEXT.__cstring: 0x2a437
+  __TEXT.__cstring: 0x2a5f9
   __TEXT.__oslogstring: 0xc603
-  __TEXT.__gcc_except_tab: 0x5830
+  __TEXT.__gcc_except_tab: 0x5940
   __TEXT.__dlopen_cstrs: 0x212
   __TEXT.__ustring: 0x796
-  __TEXT.__unwind_info: 0xa8f0
-  __TEXT.__objc_classname: 0x4ba2
-  __TEXT.__objc_methname: 0x4ac2c
-  __TEXT.__objc_methtype: 0x8b29
-  __TEXT.__objc_stubs: 0x26640
+  __TEXT.__unwind_info: 0xa958
+  __TEXT.__objc_classname: 0x4bcc
+  __TEXT.__objc_methname: 0x4ade9
+  __TEXT.__objc_methtype: 0x8ba7
+  __TEXT.__objc_stubs: 0x26760
   __DATA_CONST.__got: 0x13b0
-  __DATA_CONST.__const: 0x4408
-  __DATA_CONST.__objc_classlist: 0x1150
+  __DATA_CONST.__const: 0x4770
+  __DATA_CONST.__objc_classlist: 0x1158
   __DATA_CONST.__objc_catlist: 0x60
   __DATA_CONST.__objc_protolist: 0x228
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe7d0
+  __DATA_CONST.__objc_selrefs: 0xe848
   __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0xf88
+  __DATA_CONST.__objc_superrefs: 0xf90
   __DATA_CONST.__objc_arraydata: 0x260
   __AUTH_CONST.__auth_got: 0xa40
-  __AUTH_CONST.__auth_ptr: 0x8
+  __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x9ca0
-  __AUTH_CONST.__cfstring: 0x22640
-  __AUTH_CONST.__objc_const: 0x44400
+  __AUTH_CONST.__cfstring: 0x22840
+  __AUTH_CONST.__objc_const: 0x44508
   __AUTH_CONST.__objc_arrayobj: 0x180
-  __AUTH_CONST.__objc_intobj: 0x498
+  __AUTH_CONST.__objc_intobj: 0x4b0
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x7f30
-  __DATA.__objc_ivar: 0x3138
+  __AUTH.__objc_data: 0x7fd0
+  __DATA.__objc_ivar: 0x3140
   __DATA.__data: 0x1a40
   __DATA.__bss: 0x760
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0x2df0
+  __DATA_DIRTY.__objc_data: 0x2da0
   __DATA_DIRTY.__data: 0x48
   __DATA_DIRTY.__bss: 0x4d8
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio

   - /usr/lib/libAccessibility.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2BEFD362-C54F-3378-89CB-CBFE0A8E9891
-  Functions: 19738
-  Symbols:   35886
+  UUID: 1BEEEA15-A39C-3276-B170-7C83B432635F
+  Functions: 19758
+  Symbols:   35932
   CStrings:  0
 
Symbols:
+ -[MRActiveSystemEndpointAssertion acquireAssertion]
+ -[MRActiveSystemEndpointAssertion dealloc]
+ -[MRActiveSystemEndpointAssertion handleDidRestoreConnectionNotification:]
+ -[MRActiveSystemEndpointAssertion init]
+ -[MRActiveSystemEndpointAssertion isValid]
+ -[MRActiveSystemEndpointAssertion releaseAssertion]
+ -[MRCriticalSectionMonitor .cxx_destruct]
+ -[MRCriticalSectionMonitor _handleCriticalSectionDidBecomeCritical:]
+ -[MRCriticalSectionMonitor _handleCriticalSectionDidStopBeingCritical:]
+ -[MRCriticalSectionMonitor _handleMediaRemoteDeath:]
+ -[MRCriticalSectionMonitor _notifyIsCritical:]
+ -[MRCriticalSectionMonitor _updateCriticalState:]
+ -[MRCriticalSectionMonitor dealloc]
+ -[MRCriticalSectionMonitor delegateQueue]
+ -[MRCriticalSectionMonitor delegate]
+ -[MRCriticalSectionMonitor initWithDelegate:delegateQueue:]
+ -[MRCriticalSectionMonitor isCritical]
+ -[MRCriticalSectionMonitor isObserving]
+ -[MRCriticalSectionMonitor setCritical:]
+ -[MRCriticalSectionMonitor setDelegate:]
+ -[MRCriticalSectionMonitor setDelegateQueue:]
+ -[MRCriticalSectionMonitor setObserving:]
+ -[MRCriticalSectionMonitor startObserving]
+ -[MRCriticalSectionMonitor stopObserving]
+ -[MRPlaybackQueueSubscriptionController debugDescription]
+ OBJC_IVAR_$_MRActiveSystemEndpointAssertion._valid
+ OBJC_IVAR_$_MRCriticalSectionMonitor._critical
+ OBJC_IVAR_$_MRCriticalSectionMonitor._delegate
+ OBJC_IVAR_$_MRCriticalSectionMonitor._delegateQueue
+ OBJC_IVAR_$_MRCriticalSectionMonitor._observing
+ _OBJC_CLASS_$_MRActiveSystemEndpointAssertion
+ _OBJC_CLASS_$_MRCriticalSectionMonitor
+ _OBJC_METACLASS_$_MRActiveSystemEndpointAssertion
+ _OBJC_METACLASS_$_MRCriticalSectionMonitor
+ __74-[MRPlaybackQueueSubscriptionController augmentCommandOptions:forCommand:]_block_invoke.59
+ __74-[MRPlaybackQueueSubscriptionController augmentCommandOptions:forCommand:]_block_invoke.60
+ __74-[MRPlaybackQueueSubscriptionController augmentCommandOptions:forCommand:]_block_invoke.61
+ __MRCriticalSectionMonitorDidBecomeCriticalNotification
+ __MRCriticalSectionMonitorDidStopBeingCriticalNotification
+ __MRDictionaryCalculateDeltas_block_invoke.647
+ __MRMediaRemoteRequestDeviceUID_block_invoke.485
+ __MRMediaRemoteRequestIsGroupLeader_block_invoke.511
+ __OBJC_$_INSTANCE_METHODS_MRActiveSystemEndpointAssertion
+ __OBJC_$_INSTANCE_METHODS_MRCriticalSectionMonitor
+ __OBJC_$_INSTANCE_VARIABLES_MRActiveSystemEndpointAssertion
+ __OBJC_$_INSTANCE_VARIABLES_MRCriticalSectionMonitor
+ __OBJC_$_PROP_LIST_MRActiveSystemEndpointAssertion
+ __OBJC_$_PROP_LIST_MRCriticalSectionMonitor
+ __OBJC_CLASS_RO_$_MRActiveSystemEndpointAssertion
+ __OBJC_CLASS_RO_$_MRCriticalSectionMonitor
+ __OBJC_METACLASS_RO_$_MRActiveSystemEndpointAssertion
+ __OBJC_METACLASS_RO_$_MRCriticalSectionMonitor
+ ___46-[MRCriticalSectionMonitor _notifyIsCritical:]_block_invoke
+ ___57-[MRPlaybackQueueSubscriptionController debugDescription]_block_invoke
+ ___MRMediaRemoteGetDeviceUIDWithRetryIntervals_block_invoke.490
+ ___MRMediaRemoteGetDeviceUIDWithRetryIntervals_block_invoke.493
+ ___MRMediaRemoteGetDeviceUIDWithRetryIntervals_block_invoke.493.cold.1
+ ___MRMediaRemoteGetDeviceUIDWithRetryIntervals_block_invoke.494
+ __block_literal_global.488
+ __block_literal_global.640
+ __block_literal_global.643
+ __block_literal_global.676
+ __block_literal_global.710
+ _objc_msgSend$_notifyIsCritical:
+ _objc_msgSend$_updateCriticalState:
+ _objc_msgSend$acquireAssertion
+ _objc_msgSend$criticalSectionMonitorDidBecomeCritical:
+ _objc_msgSend$criticalSectionMonitorDidStopBeingCritical:
+ _objc_msgSend$isObserving
+ _objc_msgSend$setCritical:
+ _objc_msgSend$setObserving:
+ _objc_msgSend$stopObserving
- -[MRNotification .cxx_destruct]
- -[MRNotification _createNotificationMessage:userInfo:]
- -[MRNotification initWithNotification:userInfo:]
- -[MRNotification notification]
- -[MRNotification setXpcMessage:]
- -[MRNotification userInfo]
- -[MRNotification xpcMessage]
- OBJC_IVAR_$_MRNotification._notification
- OBJC_IVAR_$_MRNotification._userInfo
- OBJC_IVAR_$_MRNotification._xpcMessage
- _OBJC_CLASS_$_MRNotification
- _OBJC_METACLASS_$_MRNotification
- __74-[MRPlaybackQueueSubscriptionController augmentCommandOptions:forCommand:]_block_invoke.35
- __74-[MRPlaybackQueueSubscriptionController augmentCommandOptions:forCommand:]_block_invoke.36
- __74-[MRPlaybackQueueSubscriptionController augmentCommandOptions:forCommand:]_block_invoke.37
- __MRDictionaryCalculateDeltas_block_invoke.617
- __MRMediaRemoteRequestDeviceUID_block_invoke.455
- __MRMediaRemoteRequestIsGroupLeader_block_invoke.481
- __OBJC_$_INSTANCE_METHODS_MRNotification
- __OBJC_$_INSTANCE_VARIABLES_MRNotification
- __OBJC_$_PROP_LIST_MRNotification
- __OBJC_CLASS_RO_$_MRNotification
- __OBJC_METACLASS_RO_$_MRNotification
- ___MRMediaRemoteGetDeviceUIDWithRetryIntervals_block_invoke.460
- ___MRMediaRemoteGetDeviceUIDWithRetryIntervals_block_invoke.463
- ___MRMediaRemoteGetDeviceUIDWithRetryIntervals_block_invoke.463.cold.1
- ___MRMediaRemoteGetDeviceUIDWithRetryIntervals_block_invoke.464
- __block_literal_global.458
- __block_literal_global.610
- __block_literal_global.613
- __block_literal_global.646
- __block_literal_global.680

```
