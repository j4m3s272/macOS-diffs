## GameController

> `/System/iOSSupport/System/Library/Frameworks/GameController.framework/Versions/A/GameController`

```diff

-13.0.39.0.0
-  __TEXT.__text: 0x103cd0
-  __TEXT.__auth_stubs: 0x1c40
+13.1.8.0.0
+  __TEXT.__text: 0x103338
+  __TEXT.__auth_stubs: 0x1c20
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xfd9c
-  __TEXT.__const: 0x3c54
-  __TEXT.__cstring: 0xa009
-  __TEXT.__gcc_except_tab: 0x57a0
-  __TEXT.__oslogstring: 0x9698
+  __TEXT.__objc_methlist: 0xfd2c
+  __TEXT.__const: 0x3d34
+  __TEXT.__cstring: 0xa069
+  __TEXT.__gcc_except_tab: 0x5780
+  __TEXT.__oslogstring: 0x9608
   __TEXT.__swift5_typeref: 0x574
   __TEXT.__swift5_reflstr: 0x22f
   __TEXT.__swift5_assocty: 0x2c8

   __TEXT.__swift5_types: 0x60
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_capture: 0xc4
-  __TEXT.__unwind_info: 0x5310
+  __TEXT.__unwind_info: 0x52b0
   __TEXT.__eh_frame: 0xf8
-  __TEXT.__objc_classname: 0x4164
-  __TEXT.__objc_methname: 0x18eef
-  __TEXT.__objc_methtype: 0x7a5d
+  __TEXT.__objc_classname: 0x416b
+  __TEXT.__objc_methname: 0x18e31
+  __TEXT.__objc_methtype: 0x7b53
   __TEXT.__objc_stubs: 0xf160
-  __DATA_CONST.__got: 0xb88
-  __DATA_CONST.__const: 0x2d18
+  __DATA_CONST.__got: 0xb90
+  __DATA_CONST.__const: 0x2d00
   __DATA_CONST.__objc_classlist: 0x990
   __DATA_CONST.__objc_catlist: 0xb8
   __DATA_CONST.__objc_protolist: 0x7d8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5250
+  __DATA_CONST.__objc_selrefs: 0x5248
   __DATA_CONST.__objc_protorefs: 0x4e8
   __DATA_CONST.__objc_superrefs: 0x8c8
   __DATA_CONST.__objc_arraydata: 0x570
-  __AUTH_CONST.__auth_got: 0xe38
+  __AUTH_CONST.__auth_got: 0xe28
   __AUTH_CONST.__auth_ptr: 0x298
-  __AUTH_CONST.__const: 0x1f78
-  __AUTH_CONST.__cfstring: 0xb3a0
-  __AUTH_CONST.__objc_const: 0x48d50
+  __AUTH_CONST.__const: 0x1f58
+  __AUTH_CONST.__cfstring: 0xb480
+  __AUTH_CONST.__objc_const: 0x48d58
   __AUTH_CONST.__objc_intobj: 0x14a0
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x4b60
   __AUTH.__data: 0xe0
-  __DATA.__objc_ivar: 0x17a8
+  __DATA.__objc_ivar: 0x17a0
   __DATA.__data: 0x5da0
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x1f00
+  __DATA.__bss: 0x1ef0
   __DATA.__common: 0x78
   __DATA_DIRTY.__objc_data: 0x15e0
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x220
+  __DATA_DIRTY.__bss: 0x218
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 01D155ED-3284-38D7-A1E5-D3A92852FF80
-  Functions: 7345
-  Symbols:   19847
+  UUID: 84FD4BF5-24DA-3B7D-A735-D313BA0D84BC
+  Functions: 7332
+  Symbols:   19846
   CStrings:  0
 
Symbols:
+ +[_GCHIDEventDeliveryMonitor sharedInstance]
+ +[_GCHIDEventDeliveryMonitor sharedInstance].cold.1
+ +[_GCSonyAccessControllerProfile logicalDevice:getSystemButtonName:sfSymbolName:needsMFiCompatibility:]
+ -[GCControllerAxisInput value].cold.1
+ -[GCControllerButtonInput isPressed].cold.1
+ -[GCControllerButtonInput isTouched].cold.1
+ -[GCControllerButtonInput value].cold.1
+ -[GCDeviceSessionConfiguration disableShareGestures]
+ -[GCDeviceSessionConfiguration setDisableShareGestures:]
+ -[GCMouseInput _handleButtonEventType:buttonMask:]
+ -[GCMouseInput handleMouseMovementEventWithDelta:]
+ -[GCMouseInput handleScrollEventWithDelta:]
+ -[_GCControllerManagerAppClient _onqueue_onHIDServiceAdded:]
+ -[_GCControllerManagerAppClient _onqueue_onHIDServiceRemoved:]
+ -[_GCDefaultLogicalDevice updateAdaptiveTriggersForActiveClient]
+ -[_GCDefaultLogicalDevice updateAdaptiveTriggersForActiveClient].cold.1
+ -[_GCDefaultLogicalDevice updateSystemGestureStateForSettings].cold.1
+ -[_GCDevicePhysicalInput popTransactionNotExceedingTimestamp:]
+ -[_GCDevicePhysicalInputFacade nextInputStateNotExceedingTimestamp:]
+ -[_GCHIDEventDeliveryMonitor .cxx_destruct]
+ -[_GCHIDEventDeliveryMonitor dealloc]
+ -[_GCHIDEventDeliveryMonitor deferringTarget]
+ -[_GCHIDEventDeliveryMonitor init]
+ -[_GCHIDEventDeliveryMonitor observer:deliveryChainDidUpdate:]
+ -[_GCRacingWheelManager activateWithSession:environment:]
+ -[_GCRacingWheelManager invalidateWithSession:environment:]
+ GCC_except_table127
+ GCC_except_table42
+ OBJC_IVAR_$_GCController._spatial
+ OBJC_IVAR_$_GCDeviceSessionConfiguration._disableShareGestures
+ OBJC_IVAR_$__GCHIDEventDeliveryMonitor._deferringTarget
+ OBJC_IVAR_$__GCHIDEventDeliveryMonitor._deliveryChain
+ OBJC_IVAR_$__GCHIDEventDeliveryMonitor._deliveryChainObserver
+ OBJC_IVAR_$__GCHIDEventDeliveryMonitor._state
+ _$s14GameController32GCPhysicalInputElementCollectionVySo014GCDirectionPadE0_pGMR
+ _$s14GameController32GCPhysicalInputElementCollectionVySo014GCDirectionPadE0_pGMd
+ _$s14GameController32GCPhysicalInputElementCollectionVySo06GCAxisE0_pGMR
+ _$s14GameController32GCPhysicalInputElementCollectionVySo06GCAxisE0_pGMd
+ _$s14GameController32GCPhysicalInputElementCollectionVySo08GCButtonE0_pGMR
+ _$s14GameController32GCPhysicalInputElementCollectionVySo08GCButtonE0_pGMd
+ _$s14GameController32GCPhysicalInputElementCollectionVySo08GCSwitchE0_pGMR
+ _$s14GameController32GCPhysicalInputElementCollectionVySo08GCSwitchE0_pGMd
+ _$sSS_SaySo13GCSJSONObject_pGtMR
+ _$sSS_SaySo13GCSJSONObject_pGtMd
+ _$sSay8Dispatch0A13WorkItemFlagsVGMR
+ _$sSay8Dispatch0A13WorkItemFlagsVGMd
+ _$sSaySo13GCSControllerCGMR
+ _$sSaySo13GCSControllerCGMd
+ _$sSaySo13GCSJSONObject_pGMR
+ _$sSaySo13GCSJSONObject_pGMd
+ _$sSo13GCAxisElement_pMR
+ _$sSo13GCAxisElement_pMd
+ _$sSo15GCButtonElement_pMR
+ _$sSo15GCButtonElement_pMd
+ _$sSo15GCSwitchElement_pMR
+ _$sSo15GCSwitchElement_pMd
+ _$sSo21GCDirectionPadElement_pMR
+ _$sSo21GCDirectionPadElement_pMd
+ _$sSo22GCPhysicalInputElement_pMR
+ _$sSo22GCPhysicalInputElement_pMd
+ _$sSo9NSCopying_So14NSSecureCodingSo8NSObjectpMR
+ _$sSo9NSCopying_So14NSSecureCodingSo8NSObjectpMd
+ _$ss15LazyMapSequenceVys0a6FilterC0VyABySo12NSEnumeratorCSo22GCPhysicalInputElement_pSgGGSoAG_pGMR
+ _$ss15LazyMapSequenceVys0a6FilterC0VyABySo12NSEnumeratorCSo22GCPhysicalInputElement_pSgGGSoAG_pGMd
+ _$ss18_DictionaryStorageCySS10Foundation4UUIDVGMR
+ _$ss18_DictionaryStorageCySS10Foundation4UUIDVGMd
+ _$ss18_DictionaryStorageCySSSaySo13GCSJSONObject_pGGMR
+ _$ss18_DictionaryStorageCySSSaySo13GCSJSONObject_pGGMd
+ _$ss18_DictionaryStorageCySSSo20GCSCompatibilityModeaGMR
+ _$ss18_DictionaryStorageCySSSo20GCSCompatibilityModeaGMd
+ _$ss23_ContiguousArrayStorageCySSGMR
+ _$ss23_ContiguousArrayStorageCySSGMd
+ _$ss23_ContiguousArrayStorageCySS_SaySo13GCSJSONObject_pGtGMR
+ _$ss23_ContiguousArrayStorageCySS_SaySo13GCSJSONObject_pGtGMd
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMR
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMd
+ _$ss23_ContiguousArrayStorageCyyXlGMR
+ _$ss23_ContiguousArrayStorageCyyXlGMd
+ _$sypSgMR
+ _$sypSgMd
+ _CFSetRemoveAllValues
+ _OBJC_CLASS_$_BKSHIDEventDeferringEnvironment
+ _OBJC_CLASS_$_BKSHIDEventDeliveryChainObserver
+ _OBJC_CLASS_$_BKSHIDEventDisplay
+ _OBJC_CLASS_$_GCIONotificationPort
+ _OBJC_CLASS_$__GCHIDEventDeliveryMonitor
+ _OBJC_METACLASS_$__GCHIDEventDeliveryMonitor
+ _ZN18HapticSharedMemory11readCommandER13HapticCommand.cold.2
+ _ZN18HapticSharedMemory11readCommandER13HapticCommand.cold.3
+ _ZN18HapticSharedMemory5clearEv.cold.1
+ __40+[_GCLegacyDeviceSession sharedInstance]_block_invoke.100
+ __40+[_GCLegacyDeviceSession sharedInstance]_block_invoke.100.cold.1
+ __43-[GCControllerButtonInput _setValue:queue:]_block_invoke.89.cold.1
+ __43-[GCControllerButtonInput _setValue:queue:]_block_invoke.90.cold.1
+ __43-[GCControllerButtonInput _setValue:queue:]_block_invoke.cold.1
+ __45-[GCControllerButtonInput _setTouched:queue:]_block_invoke.cold.1
+ __48-[GCKeyboardInput(PubSub) _handleKeyboardEvent:]_block_invoke.cold.1
+ __49-[_GCControllerManagerAppClient _connectToDaemon]_block_invoke.134
+ __49-[_GCControllerManagerAppClient _connectToDaemon]_block_invoke.134.cold.1
+ __52-[_GCControllerManagerAppClient startVideoRecording]_block_invoke.191
+ __52-[_GCControllerManagerAppClient startVideoRecording]_block_invoke.191.cold.1
+ __52-[_GCControllerManagerAppClient startVideoRecording]_block_invoke.191.cold.2
+ __55-[GCControllerDirectionPad _fireValueChangedWithQueue:]_block_invoke.cold.1
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.137
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.137.cold.1
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.139
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.139.cold.1
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.141
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.141.cold.1
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.143
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.143.cold.1
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.145
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.145.cold.1
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.147
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.147.cold.1
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.149
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.149.cold.1
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.151
+ __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.151.cold.1
+ __57-[_GCRacingWheelManager activateWithSession:environment:]_block_invoke.92
+ __57-[_GCRacingWheelManager activateWithSession:environment:]_block_invoke_2.cold.1
+ __58-[GCMouseInput(PubSub) handleMouseMovementEventWithDelta:]_block_invoke.286
+ __58-[GCMouseInput(PubSub) handleMouseMovementEventWithDelta:]_block_invoke.cold.1
+ __59-[_GCRacingWheelManager invalidateWithSession:environment:]_block_invoke_2.cold.1
+ __71-[_GCControllerManagerAppClient(ControllerService) publishControllers:]_block_invoke.438
+ __80-[_GCControllerManagerAppClient stopVideoRecordingWithClipBuffering:controller:]_block_invoke.199
+ __80-[_GCControllerManagerAppClient stopVideoRecordingWithClipBuffering:controller:]_block_invoke.199.cold.1
+ __80-[_GCControllerManagerAppClient stopVideoRecordingWithClipBuffering:controller:]_block_invoke.199.cold.2
+ __ControllerAxisInputSetValue_block_invoke.cold.1
+ __OBJC_$_INSTANCE_METHODS__GCHIDEventDeliveryMonitor
+ __OBJC_$_INSTANCE_VARIABLES__GCHIDEventDeliveryMonitor
+ __OBJC_$_PROP_LIST__GCHIDEventDeliveryMonitor
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_BKSHIDEventDeliveryChainObserving
+ __OBJC_$_PROTOCOL_METHOD_TYPES_BKSHIDEventDeliveryChainObserving
+ __OBJC_$_PROTOCOL_REFS_BKSHIDEventDeliveryChainObserving
+ __OBJC_CLASS_PROTOCOLS_$__GCHIDEventDeliveryMonitor
+ __OBJC_CLASS_RO_$__GCHIDEventDeliveryMonitor
+ __OBJC_LABEL_PROTOCOL_$_BKSHIDEventDeliveryChainObserving
+ __OBJC_METACLASS_RO_$__GCHIDEventDeliveryMonitor
+ __OBJC_PROTOCOL_$_BKSHIDEventDeliveryChainObserving
+ __ZN18HapticSharedMemory5clearEv
+ ___34-[_GCHIDEventDeliveryMonitor init]_block_invoke
+ ___44+[_GCHIDEventDeliveryMonitor sharedInstance]_block_invoke
+ ___57-[_GCRacingWheelManager activateWithSession:environment:]_block_invoke
+ ___57-[_GCRacingWheelManager activateWithSession:environment:]_block_invoke_2
+ ___59-[_GCRacingWheelManager invalidateWithSession:environment:]_block_invoke
+ ___59-[_GCRacingWheelManager invalidateWithSession:environment:]_block_invoke_2
+ ___block_descriptor_40_e8_32s_e22_v16?0"NSDictionary"8ls32l8
+ ___block_descriptor_40_e8_32w_e26_v16?0"<_GCButtonEvent>"8lw32l8
+ ___block_descriptor_40_e8_32w_e26_v16?0"<_GCMotionEvent>"8lw32l8
+ ___block_descriptor_40_e8_32w_e26_v16?0"<_GCScrollEvent>"8lw32l8
+ ___block_descriptor_40_e8_32w_e27_v16?0"<_GCGamepadEvent>"8lw32l8
+ ___block_descriptor_40_e8_32w_e27_v16?0"<_GCPointerEvent>"8lw32l8
+ ___block_descriptor_40_e8_32w_e28_v16?0"<_GCKeyboardEvent>"8lw32l8
+ ___block_descriptor_40_e8_32w_e29_v16?0"<_GCDigitizerEvent>"8lw32l8
+ ___block_descriptor_40_e8_32w_e30_v16?0"<_GCCollectionEvent>"8lw32l8
+ ___block_descriptor_68_e8_32s40s48bs_e5_v8?0ls48l8s32l8s40l8
+ ___block_descriptor_69_e8_32s40s48bs_e5_v8?0ls48l8s32l8s40l8
+ ___block_descriptor_70_e8_32s40s48bs_e5_v8?0ls48l8s32l8s40l8
+ ___block_descriptor_72_e8_32s40s48bs_e5_v8?0ls48l8s32l8s40l8
+ ___block_descriptor_73_e8_32s40s48bs_e5_v8?0ls48l8s32l8s40l8
+ ___block_descriptor_80_e8_32s40s48bs_e5_v8?0ls48l8s32l8s40l8
+ ___block_descriptor_80_e8_32s40s48s_e5_v8?0ls32l8s40l8s48l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.152
+ __block_literal_global.434
+ __block_literal_global.448
+ __gc_log_signpost
+ _objc_msgSend$addCancellationHandler:onQueue:
+ _objc_msgSend$addChainObserver:
+ _objc_msgSend$deferringPath
+ _objc_msgSend$deferringTarget
+ _objc_msgSend$disableShareGestures
+ _objc_msgSend$futureWithLabel:block:
+ _objc_msgSend$initWithDisplay:environment:
+ _objc_msgSend$keyboardFocusEnvironment
+ _objc_msgSend$monitorControllerEventsInBackground
+ _objc_msgSend$nullDisplay
+ _objc_msgSend$pid
+ _objc_msgSend$popTransactionNotExceedingTimestamp:
+ _objc_msgSend$port
+ _objc_msgSend$setDisableShareGestures:
+ _objc_msgSend$setMonitorControllerEventsInBackground:
+ _objc_msgSend$setQueue:
- +[GCApplicationStateMonitor sharedInstance]
- +[GCApplicationStateMonitor sharedInstance].cold.1
- -[GCApplicationStateMonitor .cxx_destruct]
- -[GCApplicationStateMonitor addObserver:forProcessIdentifier:]
- -[GCApplicationStateMonitor dealloc]
- -[GCApplicationStateMonitor frontmostApplicationIdentifier]
- -[GCApplicationStateMonitor frontmostApplication]
- -[GCApplicationStateMonitor init]
- -[GCApplicationStateMonitor initializeForegroundMonitor]
- -[GCApplicationStateMonitor initializeStateMonitor]
- -[GCApplicationStateMonitor onFrontmostApplicationChanged:]
- -[GCApplicationStateMonitor removeObserver:]
- -[GCApplicationStateMonitor removeObserver:forProcessIdentifier:]
- -[GCApplicationStateMonitor setFrontmostApplication:]
- -[GCApplicationStateMonitor setFrontmostApplication:].cold.1
- -[GCApplicationStateMonitor setFrontmostApplication:].cold.2
- -[GCApplicationStateMonitor setFrontmostApplication:].cold.3
- -[GCApplicationStateMonitor setFrontmostApplicationIdentifier:]
- -[GCApplicationStateMonitor updateInterestedBundleIDs]
- -[GCMouseInput(PubSub) _handleButtonEventType:buttonMask:]
- -[GCMouseInput(PubSub) handleMouseMovementEventWithDelta:]
- -[GCMouseInput(PubSub) handleScrollEventWithDelta:]
- -[_GCControllerManagerAppClient controllersQueue]
- -[_GCControllerManagerAppClient onHIDServiceAdded:]
- -[_GCControllerManagerAppClient onHIDServiceRemoved:]
- -[_GCDefaultLogicalDevice applicationBackgrounded:]
- -[_GCDefaultLogicalDevice applicationBackgrounded:].cold.1
- -[_GCDefaultLogicalDevice applicationForegrounded:]
- -[_GCDefaultLogicalDevice applicationForegrounded:].cold.1
- -[_GCDefaultLogicalDevice setActiveApplicationPID:].cold.1
- -[_GCDefaultLogicalDevice stopObservingClientStateChanges:]
- -[_GCDefaultLogicalDevice stopObservingClientStateChanges:].cold.1
- -[_GCDefaultLogicalDevice stopObservingClientStateChangesForAllClients]
- -[_GCHapticServerManager readClientDataForStartTime:endTime:].cold.2
- -[_GCHapticServerManager readListCommand:client:renderTime:].cold.5
- -[_GCRacingWheelManager initWithDeviceSessionConfiguration:queue:environment:].cold.1
- DeviceMatched.cold.4
- GCC_except_table132
- GCC_except_table136
- OBJC_IVAR_$_GCApplicationStateMonitor._bksStateMonitor
- OBJC_IVAR_$_GCApplicationStateMonitor._frontmostApplication
- OBJC_IVAR_$_GCApplicationStateMonitor._frontmostApplicationIdentifier
- OBJC_IVAR_$_GCApplicationStateMonitor._observerToPIDs
- OBJC_IVAR_$_GCApplicationStateMonitor._pidToBundleIdentifier
- OBJC_IVAR_$_GCApplicationStateMonitor._pidToObservers
- OBJC_IVAR_$_GCApplicationStateMonitor._queue
- OBJC_IVAR_$__GCControllerManagerAppClient._controllersQueue
- _$s14GameController32GCPhysicalInputElementCollectionVySo014GCDirectionPadE0_pGMD
- _$s14GameController32GCPhysicalInputElementCollectionVySo06GCAxisE0_pGMD
- _$s14GameController32GCPhysicalInputElementCollectionVySo08GCButtonE0_pGMD
- _$s14GameController32GCPhysicalInputElementCollectionVySo08GCSwitchE0_pGMD
- _$sSS_SaySo13GCSJSONObject_pGtMD
- _$sSay8Dispatch0A13WorkItemFlagsVGMD
- _$sSaySo13GCSControllerCGMD
- _$sSaySo13GCSJSONObject_pGMD
- _$sSo13GCAxisElement_pMD
- _$sSo15GCButtonElement_pMD
- _$sSo15GCSwitchElement_pMD
- _$sSo21GCDirectionPadElement_pMD
- _$sSo22GCPhysicalInputElement_pMD
- _$sSo9NSCopying_So14NSSecureCodingSo8NSObjectpMD
- _$ss15LazyMapSequenceVys0a6FilterC0VyABySo12NSEnumeratorCSo22GCPhysicalInputElement_pSgGGSoAG_pGMD
- _$ss18_DictionaryStorageCySS10Foundation4UUIDVGMD
- _$ss18_DictionaryStorageCySSSaySo13GCSJSONObject_pGGMD
- _$ss18_DictionaryStorageCySSSo20GCSCompatibilityModeaGMD
- _$ss23_ContiguousArrayStorageCySSGMD
- _$ss23_ContiguousArrayStorageCySS_SaySo13GCSJSONObject_pGtGMD
- _$ss23_ContiguousArrayStorageCys5UInt8VGMD
- _$ss23_ContiguousArrayStorageCyyXlGMD
- _$sypSgMD
- _BKSApplicationStateProcessIDKey
- _CFSetCreateCopy
- _NSLog
- _OBJC_CLASS_$_GCApplicationStateMonitor
- _OBJC_METACLASS_$_GCApplicationStateMonitor
- __40+[_GCLegacyDeviceSession sharedInstance]_block_invoke.99
- __40+[_GCLegacyDeviceSession sharedInstance]_block_invoke.99.cold.1
- __43+[GCApplicationStateMonitor sharedInstance]_block_invoke.cold.1
- __44-[GCApplicationStateMonitor removeObserver:]_block_invoke.cold.1
- __49-[_GCControllerManagerAppClient _connectToDaemon]_block_invoke.135.cold.1
- __49-[_GCControllerManagerAppClient _connectToDaemon]_block_invoke.136
- __51-[GCApplicationStateMonitor initializeStateMonitor]_block_invoke.92
- __51-[GCApplicationStateMonitor initializeStateMonitor]_block_invoke.cold.1
- __52-[_GCControllerManagerAppClient startVideoRecording]_block_invoke.192
- __52-[_GCControllerManagerAppClient startVideoRecording]_block_invoke.192.cold.1
- __52-[_GCControllerManagerAppClient startVideoRecording]_block_invoke.192.cold.2
- __53-[GCApplicationStateMonitor setFrontmostApplication:]_block_invoke_2.cold.1
- __54-[GCApplicationStateMonitor updateInterestedBundleIDs]_block_invoke.cold.1
- __54-[GCApplicationStateMonitor updateInterestedBundleIDs]_block_invoke.cold.2
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.138
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.138.cold.1
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.140
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.140.cold.1
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.142
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.142.cold.1
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.144
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.144.cold.1
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.146
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.146.cold.1
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.148
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.148.cold.1
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.150
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.150.cold.1
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.152
- __56-[_GCControllerManagerAppClient _resumeDaemonConnection]_block_invoke.152.cold.1
- __59-[GCApplicationStateMonitor onFrontmostApplicationChanged:]_block_invoke.cold.1
- __62-[GCApplicationStateMonitor addObserver:forProcessIdentifier:]_block_invoke.94
- __62-[GCApplicationStateMonitor addObserver:forProcessIdentifier:]_block_invoke.cold.1
- __62-[GCApplicationStateMonitor addObserver:forProcessIdentifier:]_block_invoke.cold.2
- __62-[GCApplicationStateMonitor addObserver:forProcessIdentifier:]_block_invoke_2.cold.1
- __62-[GCApplicationStateMonitor addObserver:forProcessIdentifier:]_block_invoke_2.cold.2
- __65-[GCApplicationStateMonitor removeObserver:forProcessIdentifier:]_block_invoke.cold.1
- __65-[GCApplicationStateMonitor removeObserver:forProcessIdentifier:]_block_invoke.cold.2
- __65-[GCApplicationStateMonitor removeObserver:forProcessIdentifier:]_block_invoke.cold.3
- __65-[GCApplicationStateMonitor removeObserver:forProcessIdentifier:]_block_invoke.cold.4
- __65-[GCApplicationStateMonitor removeObserver:forProcessIdentifier:]_block_invoke.cold.5
- __71-[_GCControllerManagerAppClient(ControllerService) publishControllers:]_block_invoke.443
- __78-[_GCRacingWheelManager initWithDeviceSessionConfiguration:queue:environment:]_block_invoke.87
- __78-[_GCRacingWheelManager initWithDeviceSessionConfiguration:queue:environment:]_block_invoke.cold.1
- __80-[_GCControllerManagerAppClient stopVideoRecordingWithClipBuffering:controller:]_block_invoke.201
- __80-[_GCControllerManagerAppClient stopVideoRecordingWithClipBuffering:controller:]_block_invoke.201.cold.1
- __80-[_GCControllerManagerAppClient stopVideoRecordingWithClipBuffering:controller:]_block_invoke.201.cold.2
- __OBJC_$_CLASS_METHODS_GCApplicationStateMonitor
- __OBJC_$_INSTANCE_METHODS_GCApplicationStateMonitor
- __OBJC_$_INSTANCE_VARIABLES_GCApplicationStateMonitor
- __OBJC_$_PROP_LIST_GCApplicationStateMonitor
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_GCApplicationStateObserver
- __OBJC_$_PROTOCOL_METHOD_TYPES_GCApplicationStateObserver
- __OBJC_$_PROTOCOL_REFS_GCApplicationStateObserver
- __OBJC_CLASS_PROTOCOLS_$_GCApplicationStateMonitor
- __OBJC_CLASS_RO_$_GCApplicationStateMonitor
- __OBJC_LABEL_PROTOCOL_$_GCApplicationStateObserver
- __OBJC_METACLASS_RO_$_GCApplicationStateMonitor
- __OBJC_PROTOCOL_$_GCApplicationStateObserver
- ___43+[GCApplicationStateMonitor sharedInstance]_block_invoke
- ___44-[GCApplicationStateMonitor removeObserver:]_block_invoke
- ___49-[_GCControllerManagerAppClient _connectToDaemon]_block_invoke_3
- ___51-[GCApplicationStateMonitor initializeStateMonitor]_block_invoke
- ___51-[_GCControllerManagerAppClient onHIDServiceAdded:]_block_invoke
- ___53-[GCApplicationStateMonitor setFrontmostApplication:]_block_invoke
- ___53-[GCApplicationStateMonitor setFrontmostApplication:]_block_invoke_2
- ___54-[GCApplicationStateMonitor updateInterestedBundleIDs]_block_invoke
- ___58-[GCMouseInput(PubSub) handleMouseMovementEventWithDelta:]_block_invoke_2
- ___59-[GCApplicationStateMonitor onFrontmostApplicationChanged:]_block_invoke
- ___60-[_GCControllerManagerAppClient _onqueue_publishController:]_block_invoke
- ___62-[GCApplicationStateMonitor addObserver:forProcessIdentifier:]_block_invoke
- ___62-[GCApplicationStateMonitor addObserver:forProcessIdentifier:]_block_invoke_2
- ___62-[_GCControllerManagerAppClient _onqueue_unpublishController:]_block_invoke
- ___65-[GCApplicationStateMonitor removeObserver:forProcessIdentifier:]_block_invoke
- ___78-[_GCRacingWheelManager initWithDeviceSessionConfiguration:queue:environment:]_block_invoke
- ___block_descriptor_40_e26_v16?0"<_GCButtonEvent>"8lu32l8
- ___block_descriptor_40_e26_v16?0"<_GCMotionEvent>"8lu32l8
- ___block_descriptor_40_e26_v16?0"<_GCScrollEvent>"8lu32l8
- ___block_descriptor_40_e27_v16?0"<_GCGamepadEvent>"8lu32l8
- ___block_descriptor_40_e27_v16?0"<_GCPointerEvent>"8lu32l8
- ___block_descriptor_40_e29_v16?0"<_GCDigitizerEvent>"8lu32l8
- ___block_descriptor_40_e30_v16?0"<_GCCollectionEvent>"8lu32l8
- ___block_descriptor_40_e8_32w_e22_v16?0"NSDictionary"8lw32l8
- ___block_descriptor_48_e8_32s_e22_v16?0"NSDictionary"8ls32l8
- ___block_descriptor_52_e8_32s40w_e5_v8?0lw40l8s32l8
- ___block_descriptor_56_e8_32s40r48w_e22_v16?0"NSDictionary"8lw48l8r40l8s32l8
- ___block_descriptor_64_e8_32s40s48s56r_e5_v8?0ls32l8s40l8r56l8s48l8
- ___block_descriptor_64_e8_32s40s_e5_v8?0ls32l8s40l8
- ___block_descriptor_84_e8_32s40s48s56bs_e5_v8?0ls32l8s40l8s56l8s48l8
- ___block_descriptor_85_e8_32s40s48s56bs_e5_v8?0ls56l8s32l8s40l8s48l8
- ___block_descriptor_86_e8_32s40s48s56bs_e5_v8?0ls56l8s32l8s40l8s48l8
- ___block_descriptor_88_e8_32s40s48s56bs_e5_v8?0ls32l8s40l8s56l8s48l8
- ___block_descriptor_89_e8_32s40s48s56bs_e5_v8?0ls56l8s32l8s40l8s48l8
- ___getGCSignpostLogger_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.151
- __block_literal_global.432
- __block_literal_global.444
- __block_literal_global.62
- __dispatch_queue_attr_concurrent
- _dispatch_barrier_async
- _dispatch_barrier_sync
- _gcSignpostLogger
- _getGCSignpostLogger
- _objc_msgSend$_handleButtonEventType:buttonMask:
- _objc_msgSend$addObserver:forProcessIdentifier:
- _objc_msgSend$applicationBackgrounded:
- _objc_msgSend$applicationForegrounded:
- _objc_msgSend$frontmostApplication
- _objc_msgSend$handleMouseMovementEventWithDelta:
- _objc_msgSend$handleScrollEventWithDelta:
- _objc_msgSend$hasButtonThief
- _objc_msgSend$initializeForegroundMonitor
- _objc_msgSend$initializeStateMonitor
- _objc_msgSend$removeObserver:forProcessIdentifier:
- _objc_msgSend$setFrontmostApplication:
- _objc_msgSend$stopObservingClientStateChanges:
- _objc_msgSend$stopObservingClientStateChangesForAllClients
- _objc_msgSend$updateInterestedBundleIDs
- _objc_msgSend$weakToStrongObjectsMapTable
- getGCSignpostLogger.cold.1
- getGCSignpostLogger.onceToken
- sharedInstance.sharedStateMonitor

```
