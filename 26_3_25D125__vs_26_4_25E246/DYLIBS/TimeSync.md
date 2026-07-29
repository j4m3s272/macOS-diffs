## TimeSync

> `/System/Library/PrivateFrameworks/TimeSync.framework/Versions/A/TimeSync`

```diff

-1420.2.0.0.0
-  __TEXT.__text: 0x5c070
+1440.24.0.0.0
+  __TEXT.__text: 0x55e2c
   __TEXT.__auth_stubs: 0x740
-  __TEXT.__objc_methlist: 0x63d8
-  __TEXT.__const: 0x2b0
-  __TEXT.__oslogstring: 0x3c00
-  __TEXT.__cstring: 0x755d
-  __TEXT.__gcc_except_tab: 0xc28
-  __TEXT.__unwind_info: 0x1800
-  __TEXT.__objc_classname: 0xa05
-  __TEXT.__objc_methname: 0xb866
-  __TEXT.__objc_methtype: 0x1839
-  __TEXT.__objc_stubs: 0x7180
-  __DATA_CONST.__got: 0x3c8
+  __TEXT.__objc_methlist: 0x64d0
+  __TEXT.__const: 0x290
+  __TEXT.__oslogstring: 0x3c58
+  __TEXT.__cstring: 0x78e3
+  __TEXT.__gcc_except_tab: 0xca8
+  __TEXT.__unwind_info: 0x1828
+  __TEXT.__objc_classname: 0xa39
+  __TEXT.__objc_methname: 0xbb1b
+  __TEXT.__objc_methtype: 0x187d
+  __TEXT.__objc_stubs: 0x7300
+  __DATA_CONST.__got: 0x3d0
   __DATA_CONST.__const: 0x638
-  __DATA_CONST.__objc_classlist: 0x338
+  __DATA_CONST.__objc_classlist: 0x340
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x60
+  __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x23c0
+  __DATA_CONST.__objc_selrefs: 0x2438
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x348
+  __DATA_CONST.__objc_superrefs: 0x350
   __AUTH_CONST.__auth_got: 0x3b8
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0xa80
-  __AUTH_CONST.__cfstring: 0x5220
-  __AUTH_CONST.__objc_const: 0xbdd8
+  __AUTH_CONST.__const: 0xa20
+  __AUTH_CONST.__cfstring: 0x5360
+  __AUTH_CONST.__objc_const: 0xc070
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0x860
-  __DATA.__data: 0x488
-  __DATA.__bss: 0xa0
-  __DATA_DIRTY.__objc_data: 0x1fe0
-  __DATA_DIRTY.__bss: 0x108
+  __DATA.__objc_ivar: 0x880
+  __DATA.__data: 0x548
+  __DATA.__bss: 0x98
+  __DATA_DIRTY.__objc_data: 0x2030
+  __DATA_DIRTY.__bss: 0x110
   __DATA_DIRTY.__common: 0x4
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: CB5771A8-5F25-3323-901D-C7E1D4EB1ACA
-  Functions: 2602
-  Symbols:   5463
+  UUID: FE022DCF-5424-3ADA-8E7B-D3AD1A50B2CD
+  Functions: 2650
+  Symbols:   5601
   CStrings:  0
 
Symbols:
+ +[TSXExternalSyncConfigData supportsSecureCoding]
+ -[TSXExternalSyncConfigData .cxx_destruct]
+ -[TSXExternalSyncConfigData encodeWithCoder:]
+ -[TSXExternalSyncConfigData initWithCoder:]
+ -[TSXExternalSyncConfigData initWithConfigData:]
+ -[TSXExternalSyncConfigData nominalTriggerDuration]
+ -[TSXExternalSyncConfigData simulationFilePath]
+ -[TSXExternalSyncConfigData syncId]
+ -[TSXExternalSyncConfigData syncMultiplier]
+ -[TSXExternalSyncConfigData timeoutNs]
+ -[TSXExternalSyncConfigData toleranceExternalTriggerNs]
+ -[TSXExternalSyncConfigData toleranceSyncOutputNs]
+ -[TSXExternalSyncConfigData triggerId]
+ -[_TSF_TSDgPTPClock pokeRemoteIPv6Destination:withDestinationAddress:]
+ OBJC_IVAR_$_TSXExternalSyncConfigData._nominalTriggerDuration
+ OBJC_IVAR_$_TSXExternalSyncConfigData._simulationFilePath
+ OBJC_IVAR_$_TSXExternalSyncConfigData._syncId
+ OBJC_IVAR_$_TSXExternalSyncConfigData._syncMultiplier
+ OBJC_IVAR_$_TSXExternalSyncConfigData._timeoutNs
+ OBJC_IVAR_$_TSXExternalSyncConfigData._toleranceExternalTriggerNs
+ OBJC_IVAR_$_TSXExternalSyncConfigData._toleranceSyncOutputNs
+ OBJC_IVAR_$_TSXExternalSyncConfigData._triggerId
+ _OBJC_CLASS_$_TSXExternalSyncConfigData
+ _OBJC_METACLASS_$_TSXExternalSyncConfigData
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ __169-[TSXDaemonServiceClient callMethodForDaemonClient:clientMethodSelector:scalarInputs:scalarInputCount:structInput:structInputSize:scalarOutputs:scalarOutputCount:error:]_block_invoke.106
+ __30-[TSXDaemonServiceClient init]_block_invoke.95
+ __44-[TSXDaemonServiceClient getMSGClock:error:]_block_invoke.130
+ __46-[TSXDaemonServiceClient stopMSGExternalSync:]_block_invoke.129
+ __47-[TSXDaemonServiceClient addMSGClockRef:error:]_block_invoke.135
+ __47-[TSXDaemonServiceClient isMSGServiceAvailable]_block_invoke.121
+ __47-[TSXDaemonServiceClient removeMSGClock:error:]_block_invoke.136
+ __47-[TSXDaemonServiceClient startMSGExternalSync:]_block_invoke.125
+ __50-[TSXDaemonServiceClient closeDaemonClient:error:]_block_invoke.101
+ __55-[TSXDaemonServiceClient propertiesForRegistryEntryID:]_block_invoke.112
+ __57-[TSXDaemonServiceClient propertyForRegistryEntryID:key:]_block_invoke.118
+ __68-[TSXDaemonServiceClient addMSGClock:withNominalSyncDuration:error:]_block_invoke.134
+ __79-[TSXDaemonServiceClient openDaemonClientWithRegistryEntryID:clientType:error:]_block_invoke.98
+ __86-[TSXDaemonServiceClient restoreMSGClockSession:withNominalSyncDuration:refCnt:error:]_block_invoke.137
+ __OBJC_$_CLASS_METHODS_TSXExternalSyncConfigData
+ __OBJC_$_CLASS_PROP_LIST_NSSecureCoding
+ __OBJC_$_CLASS_PROP_LIST_TSXExternalSyncConfigData
+ __OBJC_$_INSTANCE_METHODS_TSXExternalSyncConfigData
+ __OBJC_$_INSTANCE_VARIABLES_TSXExternalSyncConfigData
+ __OBJC_$_PROP_LIST_TSXExternalSyncConfigData
+ __OBJC_$_PROTOCOL_CLASS_METHODS_NSSecureCoding
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCoding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCoding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSSecureCoding
+ __OBJC_$_PROTOCOL_REFS_NSSecureCoding
+ __OBJC_CLASS_PROTOCOLS_$_TSXExternalSyncConfigData
+ __OBJC_CLASS_RO_$_TSXExternalSyncConfigData
+ __OBJC_LABEL_PROTOCOL_$_NSCoding
+ __OBJC_LABEL_PROTOCOL_$_NSSecureCoding
+ __OBJC_METACLASS_RO_$_TSXExternalSyncConfigData
+ __OBJC_PROTOCOL_$_NSCoding
+ __OBJC_PROTOCOL_$_NSSecureCoding
+ __block_literal_global.111
+ __block_literal_global.117
+ _if_nametoindex
+ _objc_msgSend$decodeObjectOfClass:forKey:
+ _objc_msgSend$encodeObject:forKey:
+ _objc_msgSend$initWithConfigData:
+ _objc_msgSend$nominalTriggerDuration
+ _objc_msgSend$pokeRemoteIPv6Destination:withDestinationAddress:
+ _objc_msgSend$setClasses:forSelector:argumentIndex:ofReply:
+ _objc_msgSend$simulationFilePath
+ _objc_msgSend$syncMultiplier
+ _objc_msgSend$timeoutNs
+ _objc_msgSend$toleranceExternalTriggerNs
+ _objc_msgSend$toleranceSyncOutputNs
+ _objc_msgSend$triggerId
- GCC_except_table35
- GCC_except_table65
- __169-[TSXDaemonServiceClient callMethodForDaemonClient:clientMethodSelector:scalarInputs:scalarInputCount:structInput:structInputSize:scalarOutputs:scalarOutputCount:error:]_block_invoke.103
- __30-[TSXDaemonServiceClient init]_block_invoke.92
- __44-[TSXDaemonServiceClient getMSGClock:error:]_block_invoke.133
- __46-[TSXDaemonServiceClient stopMSGExternalSync:]_block_invoke.132
- __47-[TSXDaemonServiceClient addMSGClockRef:error:]_block_invoke.138
- __47-[TSXDaemonServiceClient isMSGServiceAvailable]_block_invoke.120
- __47-[TSXDaemonServiceClient removeMSGClock:error:]_block_invoke.139
- __47-[TSXDaemonServiceClient startMSGExternalSync:]_block_invoke.126
- __50-[TSXDaemonServiceClient closeDaemonClient:error:]_block_invoke.98
- __55-[TSXDaemonServiceClient propertiesForRegistryEntryID:]_block_invoke.109
- __57-[TSXDaemonServiceClient propertyForRegistryEntryID:key:]_block_invoke.115
- __68-[TSXDaemonServiceClient addMSGClock:withNominalSyncDuration:error:]_block_invoke.137
- __79-[TSXDaemonServiceClient openDaemonClientWithRegistryEntryID:clientType:error:]_block_invoke.95
- __86-[TSXDaemonServiceClient restoreMSGClockSession:withNominalSyncDuration:refCnt:error:]_block_invoke.140
- __block_literal_global.108
- __block_literal_global.114
- __block_literal_global.119
- __block_literal_global.125
- __block_literal_global.131
- __block_literal_global.185
- _objc_retainAutoreleaseReturnValue

```
