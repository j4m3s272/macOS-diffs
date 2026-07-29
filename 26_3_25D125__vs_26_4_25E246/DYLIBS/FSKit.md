## FSKit

> `/System/Library/Frameworks/FSKit.framework/Versions/A/FSKit`

```diff

-737.80.2.0.0
-  __TEXT.__text: 0x4688c
-  __TEXT.__auth_stubs: 0xb20
-  __TEXT.__objc_methlist: 0x4a54
-  __TEXT.__const: 0x3b8
-  __TEXT.__gcc_except_tab: 0xd6c
-  __TEXT.__oslogstring: 0x301a
-  __TEXT.__cstring: 0x42ff
+737.101.2.0.0
+  __TEXT.__text: 0x4751c
+  __TEXT.__auth_stubs: 0xba0
+  __TEXT.__objc_methlist: 0x4e9c
+  __TEXT.__const: 0x408
+  __TEXT.__gcc_except_tab: 0xde4
+  __TEXT.__oslogstring: 0x31ce
+  __TEXT.__cstring: 0x459f
   __TEXT.__swift5_typeref: 0x1d1
   __TEXT.__swift5_capture: 0x58
   __TEXT.__swift5_reflstr: 0x16

   __TEXT.__swift5_types: 0x8
   __TEXT.__swift_as_entry: 0x8
   __TEXT.__swift_as_ret: 0x8
-  __TEXT.__unwind_info: 0x1350
+  __TEXT.__unwind_info: 0x1398
   __TEXT.__eh_frame: 0x138
-  __TEXT.__objc_classname: 0x8e9
-  __TEXT.__objc_methname: 0x9b0b
-  __TEXT.__objc_methtype: 0x32db
-  __TEXT.__objc_stubs: 0x5800
-  __DATA_CONST.__got: 0x3f0
-  __DATA_CONST.__const: 0x2a8
-  __DATA_CONST.__objc_classlist: 0x250
+  __TEXT.__objc_classname: 0x9bd
+  __TEXT.__objc_methname: 0x9da4
+  __TEXT.__objc_methtype: 0x3055
+  __TEXT.__objc_stubs: 0x5b80
+  __DATA_CONST.__got: 0x3f8
+  __DATA_CONST.__const: 0x2c8
+  __DATA_CONST.__objc_classlist: 0x278
   __DATA_CONST.__objc_catlist: 0x28
-  __DATA_CONST.__objc_protolist: 0x140
+  __DATA_CONST.__objc_protolist: 0x138
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x24b8
-  __DATA_CONST.__objc_protorefs: 0xe0
-  __DATA_CONST.__objc_superrefs: 0x1c0
-  __DATA_CONST.__objc_arraydata: 0x30
-  __AUTH_CONST.__auth_got: 0x5a0
+  __DATA_CONST.__objc_selrefs: 0x25b8
+  __DATA_CONST.__objc_protorefs: 0xd8
+  __DATA_CONST.__objc_superrefs: 0x1f0
+  __DATA_CONST.__objc_arraydata: 0x2d8
+  __AUTH_CONST.__auth_got: 0x5e0
   __AUTH_CONST.__auth_ptr: 0x80
-  __AUTH_CONST.__const: 0x1568
-  __AUTH_CONST.__cfstring: 0x2300
-  __AUTH_CONST.__objc_const: 0x7f20
-  __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH.__objc_data: 0x1040
+  __AUTH_CONST.__const: 0x14f8
+  __AUTH_CONST.__cfstring: 0x26c0
+  __AUTH_CONST.__objc_const: 0x8590
+  __AUTH_CONST.__objc_intobj: 0x48
+  __AUTH_CONST.__objc_dictobj: 0x2a8
+  __AUTH_CONST.__objc_arrayobj: 0x48
+  __AUTH.__objc_data: 0x10e0
   __AUTH.__data: 0x80
-  __DATA.__objc_ivar: 0x4a4
-  __DATA.__data: 0xf48
+  __DATA.__objc_ivar: 0x4e8
+  __DATA.__data: 0xef8
   __DATA.__bss: 0x310
-  __DATA_DIRTY.__objc_data: 0x820
+  __DATA_DIRTY.__objc_data: 0x910
   __DATA_DIRTY.__data: 0x20
-  __DATA_DIRTY.__bss: 0x88
+  __DATA_DIRTY.__bss: 0x90
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/ExtensionFoundation.framework/Versions/A/ExtensionFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
-  - /System/Library/PrivateFrameworks/LiveFS.framework/Versions/A/LiveFS
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: CBFB7BC9-C6A2-39C3-B873-22B2059E5E75
-  Functions: 2070
-  Symbols:   4444
+  UUID: 25434E84-C5B2-3E48-B87F-037C013AC884
+  Functions: 2185
+  Symbols:   4695
   CStrings:  0
 
Symbols:
+ +[FSActivationOption optionWithName:argumentType:defaultValue:]
+ +[FSActivationOptionSyntax allOptionNames:]
+ +[FSActivationOptionSyntax argTypeFromDictionary:]
+ +[FSActivationOptionSyntax parseOptionFromData:]
+ +[FSActivationOptionSyntax stringForOption:inOptions:]
+ +[FSActivationOptionSyntax stringFromDictionary:key:]
+ +[FSActivationOptionSyntax systemMountOptions]
+ +[FSItemAttributes requestWithFSAttributes:]
+ +[FSKitConstants(project) fskitdLiveFSMachServiceName]
+ +[FSKitConstants(project) fskitdMachServiceName]
+ +[FSMachPort newByCopyingPort:]
+ +[FSMachPort supportsSecureCoding]
+ +[FSMemoryMap newWithPort:address:andSize:]
+ +[FSModuleExtension(Project) fskitdIsClient:]
+ +[FSModuleExtension(Project) fskitdIsClient:].cold.1
+ +[FSSharedMutableBuffer bufferWithCapacity:]
+ +[FSSharedMutableBuffer bufferWithLength:]
+ +[FSSharedMutableBuffer dataWithCapacity:]
+ +[FSSharedMutableBuffer dataWithLength:]
+ +[FSSharedMutableBuffer newByCopyingPort:]
+ +[FSSharedMutableBuffer supportsSecureCoding]
+ +[FSUserClient defaultClient]
+ -[FSActivationOption .cxx_destruct]
+ -[FSActivationOption argumentType]
+ -[FSActivationOption defaultValue]
+ -[FSActivationOption name]
+ -[FSActivationOption setArgumentType:]
+ -[FSActivationOption setDefaultValue:]
+ -[FSActivationOption setName:]
+ -[FSActivationOptionSyntax .cxx_destruct]
+ -[FSActivationOptionSyntax initWithAttributeData:]
+ -[FSActivationOptionSyntax initWithOptions:]
+ -[FSActivationOptionSyntax optionWithName:]
+ -[FSActivationOptionSyntax options]
+ -[FSActivationOptionSyntax setOptions:]
+ -[FSActivationOptionSyntax validateOptions:]
+ -[FSActivationOptionSyntax validateOptions:].cold.1
+ -[FSActivationOptionSyntax validateOptions:].cold.2
+ -[FSActivationOptionSyntax validateOptions:].cold.3
+ -[FSBlockDeviceResource isSSD]
+ -[FSClient hasEntitlement]
+ -[FSClient(Project) currentContainers:]
+ -[FSClient(Project) currentContainersSync:]
+ -[FSClient(Project) currentResourceIDs:]
+ -[FSClient(Project) currentResourceIDsSync:]
+ -[FSClient(Project) currentTasks:]
+ -[FSClient(Project) currentTasksSync:]
+ -[FSItemAttributes _setInhibitKernelOffloadedIO:]
+ -[FSItemAttributes getFSAttributes:]
+ -[FSItemAttributes initWithFSAttributes:]
+ -[FSItemAttributes sequenceNumber]
+ -[FSItemAttributes setSequenceNumberIfNeeded]
+ -[FSItemGetAttributesRequest initWithWantedFSAttributes:]
+ -[FSMachPort classForCoder]
+ -[FSMachPort dealloc]
+ -[FSMachPort dealloc].cold.1
+ -[FSMachPort encodeWithCoder:]
+ -[FSMachPort initWithCoder:]
+ -[FSMachPort initWithCoder:].cold.1
+ -[FSMachPort initWithPort:]
+ -[FSMachPort machPort]
+ -[FSMemoryMap address]
+ -[FSMemoryMap dealloc]
+ -[FSMemoryMap dealloc].cold.1
+ -[FSMemoryMap initWithPort:address:andSize:]
+ -[FSMemoryMap port]
+ -[FSMemoryMap setPort:]
+ -[FSMemoryMap size]
+ -[FSMessageReceiver dealloc]
+ -[FSMessageReceiver dealloc].cold.1
+ -[FSModuleIdentity fsShortName]
+ -[FSModuleInstance description]
+ -[FSServiceUserClient clearMetaBlocks:ranges:rangesCount:wait:]
+ -[FSServiceUserClient clearMetaBlocks:ranges:rangesCount:wait:].cold.1
+ -[FSServiceUserClient clearMetaBlocks:ranges:rangesCount:wait:].cold.2
+ -[FSServiceUserClient closeFileDescriptorForKernel:]
+ -[FSServiceUserClient createVolumePort]
+ -[FSServiceUserClient flushMeta:wait:]
+ -[FSServiceUserClient flushMeta:wait:].cold.1
+ -[FSServiceUserClient flushMeta:wait:].cold.2
+ -[FSServiceUserClient getVolumePort]
+ -[FSServiceUserClient init]
+ -[FSServiceUserClient openFileDescriptorForKernel:flags:]
+ -[FSServiceUserClient purgeMetaBlocks:ranges:rangesCount:]
+ -[FSServiceUserClient purgeMetaBlocks:ranges:rangesCount:].cold.1
+ -[FSServiceUserClient purgeMetaBlocks:ranges:rangesCount:].cold.2
+ -[FSServiceUserClient readMeta:buffer:offset:length:]
+ -[FSServiceUserClient readMeta:buffer:offset:length:].cold.1
+ -[FSServiceUserClient readMeta:buffer:offset:length:].cold.2
+ -[FSServiceUserClient readMetaWithRA:buffer:offset:length:raList:raListCount:]
+ -[FSServiceUserClient readMetaWithRA:buffer:offset:length:raList:raListCount:].cold.1
+ -[FSServiceUserClient readMetaWithRA:buffer:offset:length:raList:raListCount:].cold.2
+ -[FSServiceUserClient writeMeta:buffer:offset:length:]
+ -[FSServiceUserClient writeMeta:buffer:offset:length:].cold.1
+ -[FSServiceUserClient writeMeta:buffer:offset:length:].cold.2
+ -[FSServiceUserClient writeMetaDelayed:buffer:offset:length:]
+ -[FSServiceUserClient writeMetaDelayed:buffer:offset:length:].cold.1
+ -[FSServiceUserClient writeMetaDelayed:buffer:offset:length:].cold.2
+ -[FSServiceUserClient writeMetaSubBlock:offset:length:subBlockBuffer:subBlockOffset:subBlockLength:]
+ -[FSServiceUserClient writeMetaSubBlock:offset:length:subBlockBuffer:subBlockOffset:subBlockLength:].cold.1
+ -[FSServiceUserClient writeMetaSubBlock:offset:length:subBlockBuffer:subBlockOffset:subBlockLength:].cold.2
+ -[FSServiceUserClient writeMetaSubBlock:offset:length:subBlockBuffer:subBlockOffset:subBlockLength:].cold.3
+ -[FSSharedMutableBuffer .cxx_destruct]
+ -[FSSharedMutableBuffer bytes]
+ -[FSSharedMutableBuffer capacity]
+ -[FSSharedMutableBuffer classForCoder]
+ -[FSSharedMutableBuffer createDispatchData]
+ -[FSSharedMutableBuffer createMappingAt:options:startingAtOffset:forLength:completionHandler:]
+ -[FSSharedMutableBuffer createMappingForVMAAt:options:startingAtOffset:forLength:completionHandler:]
+ -[FSSharedMutableBuffer dealloc]
+ -[FSSharedMutableBuffer dealloc].cold.1
+ -[FSSharedMutableBuffer detachBytes]
+ -[FSSharedMutableBuffer detachBytes].cold.1
+ -[FSSharedMutableBuffer encodeWithCoder:]
+ -[FSSharedMutableBuffer ensureMappedIOMD]
+ -[FSSharedMutableBuffer ensureMappedMB:]
+ -[FSSharedMutableBuffer ensureMappedMB:].cold.1
+ -[FSSharedMutableBuffer ensureMapped]
+ -[FSSharedMutableBuffer initWithCapacity:]
+ -[FSSharedMutableBuffer initWithCapacity:andLength:]
+ -[FSSharedMutableBuffer initWithCapacity:andLength:].cold.1
+ -[FSSharedMutableBuffer initWithCapacity:andLength:].cold.2
+ -[FSSharedMutableBuffer initWithCapacity:andLength:].cold.3
+ -[FSSharedMutableBuffer initWithCoder:]
+ -[FSSharedMutableBuffer initWithCoder:].cold.1
+ -[FSSharedMutableBuffer initWithCoder:].cold.2
+ -[FSSharedMutableBuffer initWithLength:]
+ -[FSSharedMutableBuffer initWithMachPort:capacity:length:wrapsIOWMD:]
+ -[FSSharedMutableBuffer isIOWMD]
+ -[FSSharedMutableBuffer length]
+ -[FSSharedMutableBuffer memMap]
+ -[FSSharedMutableBuffer mp]
+ -[FSSharedMutableBuffer mutableBytes]
+ -[FSSharedMutableBuffer setCapacity:]
+ -[FSSharedMutableBuffer setIsIOWMD:]
+ -[FSSharedMutableBuffer setLength:]
+ -[FSSharedMutableBuffer setMemMap:]
+ -[FSSharedMutableBuffer setMp:]
+ -[FSSharedMutableBuffer setVma:]
+ -[FSSharedMutableBuffer vma]
+ -[FSTaskOptionsBundle initWithOptionString:count:optionDictionary:operationType:errorHandler:]
+ -[FSTaskOptionsBundle parseAndValidateActivateOptions:activationSyntax:]
+ -[FSTaskOptionsBundle parseAndValidateActivateOptions:activationSyntax:].cold.1
+ -[FSTaskOptionsBundle parseAndValidateActivateOptions:activationSyntax:].cold.2
+ -[FSUserClient callStructMethod:inStruct:inSize:outStruct:outStructSize:]
+ -[FSUserClient checkUserClientPort]
+ -[FSUserClient configureUserClient:pid:pidversion:supportBlockResource:]
+ -[FSUserClient configureUserClient:pid:pidversion:supportBlockResource:].cold.1
+ -[FSUserClient dealloc]
+ -[FSUserClient getConnPort]
+ -[FSUserClient getUserClientPortForService:]
+ -[FSUserClient getUserClientPort]
+ -[FSUserClient init]
+ -[FSUserClient setMainMachPort:forDomain:]
+ -[FSVolumeConnector setVolumeRequestedMountOptions:]
+ -[FSVolumeConnector volumeRequestedMountOptions]
+ GCC_except_table100
+ GCC_except_table107
+ GCC_except_table111
+ GCC_except_table116
+ GCC_except_table15
+ GCC_except_table24
+ GCC_except_table29
+ GCC_except_table39
+ GCC_except_table40
+ GCC_except_table5
+ GCC_except_table60
+ GCC_except_table67
+ GCC_except_table77
+ GCC_except_table82
+ GCC_except_table91
+ GCC_except_table94
+ GCC_except_table97
+ OBJC_IVAR_$_FSActivationOption._argumentType
+ OBJC_IVAR_$_FSActivationOption._defaultValue
+ OBJC_IVAR_$_FSActivationOption._name
+ OBJC_IVAR_$_FSActivationOptionSyntax._options
+ OBJC_IVAR_$_FSBlockDeviceResource._isSSD
+ OBJC_IVAR_$_FSMachPort._machPort
+ OBJC_IVAR_$_FSMemoryMap._address
+ OBJC_IVAR_$_FSMemoryMap._port
+ OBJC_IVAR_$_FSMemoryMap._size
+ OBJC_IVAR_$_FSServiceUserClient.volumePort
+ OBJC_IVAR_$_FSSharedMutableBuffer._capacity
+ OBJC_IVAR_$_FSSharedMutableBuffer._isIOWMD
+ OBJC_IVAR_$_FSSharedMutableBuffer._length
+ OBJC_IVAR_$_FSSharedMutableBuffer._memMap
+ OBJC_IVAR_$_FSSharedMutableBuffer._mp
+ OBJC_IVAR_$_FSSharedMutableBuffer._vma
+ OBJC_IVAR_$_FSUserClient.ourPort
+ OBJC_IVAR_$_FSVolumeConnector._volumeRequestedMountOptions
+ _CFBooleanGetTypeID
+ _CFBooleanGetValue
+ _IOConnectCallStructMethod
+ _IOConnectSetNotificationPort
+ _IOServiceClose
+ _IOServiceMatching
+ _IOServiceOpen
+ _OBJC_CLASS_$_FSActivationOption
+ _OBJC_CLASS_$_FSActivationOptionSyntax
+ _OBJC_CLASS_$_FSMachPort
+ _OBJC_CLASS_$_FSMemoryMap
+ _OBJC_CLASS_$_FSServiceUserClient
+ _OBJC_CLASS_$_FSSharedMutableBuffer
+ _OBJC_CLASS_$_FSUserClient
+ _OBJC_CLASS_$_NSConstantDictionary
+ _OBJC_CLASS_$_NSConstantIntegerNumber
+ _OBJC_METACLASS_$_FSActivationOption
+ _OBJC_METACLASS_$_FSActivationOptionSyntax
+ _OBJC_METACLASS_$_FSMachPort
+ _OBJC_METACLASS_$_FSMemoryMap
+ _OBJC_METACLASS_$_FSServiceUserClient
+ _OBJC_METACLASS_$_FSSharedMutableBuffer
+ _OBJC_METACLASS_$_FSUserClient
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ _SecTaskCreateFromSelf
+ __106-[FSVolumeConnector renameItemIn:named:item:toDirectory:newName:toItem:usingFlags:requestID:replyHandler:]_block_invoke.494
+ __25-[FSClient setupHandlers]_block_invoke.24
+ __25-[FSClient setupHandlers]_block_invoke_2.25
+ __31-[FSBlockDeviceResource revoke]_block_invoke.80
+ __31-[FSBlockDeviceResource revoke]_block_invoke.80.cold.1
+ __41-[FSClient(Private) installedExtensions:]_block_invoke.60
+ __46-[FSModuleHost(Project) extensionPointRecords]_block_invoke.154
+ __52-[FSVolumeConnector reclaim:requestID:replyHandler:]_block_invoke.444
+ __55-[FSClient(Private) startFSCKWithDevice:volumes:error:]_block_invoke.117
+ __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.282
+ __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.282.cold.1
+ __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.282.cold.2
+ __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.285
+ __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.288
+ __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.288.cold.1
+ __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.291
+ __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.291.cold.1
+ __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke_2.286
+ __57-[FSModuleConnector unloadResource:options:replyHandler:]_block_invoke.299
+ __57-[FSVolumeConnector listXattrsOf:requestID:replyHandler:]_block_invoke.479
+ __63-[FSVolumeConnector readSymbolicLinkOf:requestID:replyHandler:]_block_invoke.466
+ __64-[FSVolumeConnector lookupIn:name:flags:requestID:replyHandler:]_block_invoke.428
+ __64-[FSVolumeConnector lookupIn:name:flags:requestID:replyHandler:]_block_invoke.432
+ __64-[FSVolumeConnector lookupIn:name:flags:requestID:replyHandler:]_block_invoke_2.433
+ __66-[FSModuleConnector activateVolume:resource:options:replyHandler:]_block_invoke.303
+ __66-[FSModuleConnector activateVolume:resource:options:replyHandler:]_block_invoke_2.306
+ __66-[FSModuleConnector activateVolume:resource:options:replyHandler:]_block_invoke_2.306.cold.1
+ __67-[FSVolumeConnector setFileAttributesOf:to:requestID:replyHandler:]_block_invoke.457
+ __69-[FSModuleConnector checkWithOptions:connection:taskID:replyHandler:]_block_invoke.266
+ __69-[FSModuleConnector checkWithOptions:connection:taskID:replyHandler:]_block_invoke_2.cold.1
+ __70-[FSModuleConnector formatWithOptions:connection:taskID:replyHandler:]_block_invoke.272
+ __70-[FSModuleConnector formatWithOptions:connection:taskID:replyHandler:]_block_invoke.273
+ __71-[FSVolumeConnector blockmapFile:range:flags:operationID:replyHandler:]_block_invoke.307
+ __71-[FSVolumeConnector endIO:range:status:flags:operationID:replyHandler:]_block_invoke.314
+ __72-[FSVolumeConnector writeTo:atOffset:fromBuffer:requestID:replyHandler:]_block_invoke.445
+ __73-[FSModuleHost(Project) _updateProviderListForFilteredFSModuleInstances:]_block_invoke.194
+ __73-[FSModuleHost(Project) _updateProviderListForFilteredFSModuleInstances:]_block_invoke_2.196
+ __73-[FSVolumeConnector makeLinkOf:named:inDirectory:requestID:replyHandler:]_block_invoke.473
+ __73-[FSVolumeConnector readFrom:atOffset:intoBuffer:requestID:replyHandler:]_block_invoke.452
+ __74-[FSClient(Private) validateVolumeName:usingBundle:volumeID:replyHandler:]_block_invoke.100
+ __75-[FSVolumeConnector createIn:named:type:attributes:requestID:replyHandler:]_block_invoke.422
+ __76-[FSVolumeConnector setOtherAttributeOf:named:value:requestID:replyHandler:]_block_invoke.406
+ __76-[FSVolumeConnector setOtherAttributeOf:named:value:requestID:replyHandler:]_block_invoke.412
+ __76-[FSVolumeConnector setOtherAttributeOf:named:value:requestID:replyHandler:]_block_invoke.412.cold.1
+ __76-[FSVolumeConnector setOtherAttributeOf:named:value:requestID:replyHandler:]_block_invoke.419
+ __77-[FSVolumeConnector removeItem:from:named:usingFlags:requestID:replyHandler:]_block_invoke.441
+ __78-[FSClient(Private) installedExtensionWithShortName:synchronous:replyHandler:]_block_invoke.64
+ __78-[FSClient(Private) installedExtensionWithShortName:synchronous:replyHandler:]_block_invoke.64.cold.1
+ __78-[FSClient(Private) installedExtensionWithShortName:synchronous:replyHandler:]_block_invoke_3.cold.1
+ __82-[FSVolumeConnector removeDirectory:from:named:usingFlags:requestID:replyHandler:]_block_invoke.440
+ __83+[FSBlockDeviceResource(Project) openWithBSDName:writable:auditToken:replyHandler:]_block_invoke.216
+ __83+[FSBlockDeviceResource(Project) openWithBSDName:writable:auditToken:replyHandler:]_block_invoke.216.cold.1
+ __84-[FSVolumeConnector makeSymlinkIn:named:contents:attributes:requestID:replyHandler:]_block_invoke.470
+ __96-[FSVolumeConnector makeCloneOf:named:inDirectory:attributes:usingFlags:requestID:replyHandler:]_block_invoke.487
+ __OBJC_$_CLASS_METHODS_FSActivationOption
+ __OBJC_$_CLASS_METHODS_FSActivationOptionSyntax
+ __OBJC_$_CLASS_METHODS_FSMachPort
+ __OBJC_$_CLASS_METHODS_FSMemoryMap
+ __OBJC_$_CLASS_METHODS_FSSharedMutableBuffer
+ __OBJC_$_CLASS_METHODS_FSUserClient
+ __OBJC_$_CLASS_PROP_LIST_FSMachPort
+ __OBJC_$_CLASS_PROP_LIST_FSSharedMutableBuffer
+ __OBJC_$_INSTANCE_METHODS_FSActivationOption
+ __OBJC_$_INSTANCE_METHODS_FSActivationOptionSyntax
+ __OBJC_$_INSTANCE_METHODS_FSMachPort
+ __OBJC_$_INSTANCE_METHODS_FSMemoryMap
+ __OBJC_$_INSTANCE_METHODS_FSServiceUserClient
+ __OBJC_$_INSTANCE_METHODS_FSSharedMutableBuffer
+ __OBJC_$_INSTANCE_METHODS_FSUserClient
+ __OBJC_$_INSTANCE_VARIABLES_FSActivationOption
+ __OBJC_$_INSTANCE_VARIABLES_FSActivationOptionSyntax
+ __OBJC_$_INSTANCE_VARIABLES_FSMachPort
+ __OBJC_$_INSTANCE_VARIABLES_FSMemoryMap
+ __OBJC_$_INSTANCE_VARIABLES_FSServiceUserClient
+ __OBJC_$_INSTANCE_VARIABLES_FSSharedMutableBuffer
+ __OBJC_$_INSTANCE_VARIABLES_FSUserClient
+ __OBJC_$_PROP_LIST_FSActivationOption
+ __OBJC_$_PROP_LIST_FSActivationOptionSyntax
+ __OBJC_$_PROP_LIST_FSMachPort
+ __OBJC_$_PROP_LIST_FSMemoryMap
+ __OBJC_$_PROP_LIST_FSSharedMutableBuffer
+ __OBJC_CLASS_PROTOCOLS_$_FSMachPort
+ __OBJC_CLASS_PROTOCOLS_$_FSSharedMutableBuffer
+ __OBJC_CLASS_RO_$_FSActivationOption
+ __OBJC_CLASS_RO_$_FSActivationOptionSyntax
+ __OBJC_CLASS_RO_$_FSMachPort
+ __OBJC_CLASS_RO_$_FSMemoryMap
+ __OBJC_CLASS_RO_$_FSServiceUserClient
+ __OBJC_CLASS_RO_$_FSSharedMutableBuffer
+ __OBJC_CLASS_RO_$_FSUserClient
+ __OBJC_METACLASS_RO_$_FSActivationOption
+ __OBJC_METACLASS_RO_$_FSActivationOptionSyntax
+ __OBJC_METACLASS_RO_$_FSMachPort
+ __OBJC_METACLASS_RO_$_FSMemoryMap
+ __OBJC_METACLASS_RO_$_FSServiceUserClient
+ __OBJC_METACLASS_RO_$_FSSharedMutableBuffer
+ __OBJC_METACLASS_RO_$_FSUserClient
+ ___34-[FSClient(Project) currentTasks:]_block_invoke
+ ___38-[FSClient(Project) currentTasksSync:]_block_invoke
+ ___39-[FSClient(Project) currentContainers:]_block_invoke
+ ___40-[FSClient(Project) currentResourceIDs:]_block_invoke
+ ___40-[FSClient(Project) currentResourceIDs:]_block_invoke_2
+ ___41-[FSSharedMutableBuffer ensureMappedIOMD]_block_invoke
+ ___43-[FSClient(Project) currentContainersSync:]_block_invoke
+ ___43-[FSSharedMutableBuffer createDispatchData]_block_invoke
+ ___44-[FSClient(Project) currentResourceIDsSync:]_block_invoke
+ ___44-[FSClient(Project) currentResourceIDsSync:]_block_invoke_2
+ ___69-[FSModuleConnector checkWithOptions:connection:taskID:replyHandler:]_block_invoke_2
+ ___block_descriptor_32_e32_16?0"LSExtensionPointRecord"8l
+ ___block_descriptor_40_e8_32bs_e38_v24?0"FSItemAttributes"8"NSError"16l
+ ___block_descriptor_40_e8_32r_e25_v32?0"NSString"8Q16^B24l
+ ___block_descriptor_40_e8_32r_e5_v8?0l
+ ___block_descriptor_48_e8_32bs40r_e38_v24?0"FSItemAttributes"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e24_v20?0i8"FSMemoryMap"12l
+ ___copy_helper_block_e8_32b40r
+ ___strlcpy_chk
+ __block_literal_global.164
+ __block_literal_global.188
+ __block_literal_global.190
+ __block_literal_global.269
+ __block_literal_global.275
+ __block_literal_global.305
+ __block_literal_global.313
+ __block_literal_global.80
+ __nextAttributeSeqno
+ __os_log_default
+ _dispatch_data_create
+ _gDefaultClient
+ _mach_port_mod_refs
+ _objc_msgSend$FSClientXPCProtocol
+ _objc_msgSend$_setInhibitKernelOffloadedIO:
+ _objc_msgSend$address
+ _objc_msgSend$allOptionNames:
+ _objc_msgSend$argTypeFromDictionary:
+ _objc_msgSend$argumentType
+ _objc_msgSend$callStructMethod:inStruct:inSize:outStruct:outStructSize:
+ _objc_msgSend$caseInsensitiveCompare:
+ _objc_msgSend$checkUserClientPort
+ _objc_msgSend$componentsSeparatedByString:
+ _objc_msgSend$createMappingAt:options:startingAtOffset:forLength:completionHandler:
+ _objc_msgSend$createMappingForVMAAt:options:startingAtOffset:forLength:completionHandler:
+ _objc_msgSend$createVolumePort
+ _objc_msgSend$delayedMetadataWriteFrom:startingAt:length:error:
+ _objc_msgSend$ensureMappedIOMD
+ _objc_msgSend$fileURLWithPath:isDirectory:
+ _objc_msgSend$fskitdMachServiceName
+ _objc_msgSend$getConnPort
+ _objc_msgSend$getFSAttributes:
+ _objc_msgSend$getUserClientPort
+ _objc_msgSend$getUserClientPortForService:
+ _objc_msgSend$hasEntitlement
+ _objc_msgSend$initWithAttributeData:
+ _objc_msgSend$initWithFSAttributes:
+ _objc_msgSend$initWithMachPort:capacity:length:wrapsIOWMD:
+ _objc_msgSend$initWithOptionString:count:optionDictionary:operationType:errorHandler:
+ _objc_msgSend$initWithOptions:
+ _objc_msgSend$initWithPort:
+ _objc_msgSend$initWithPort:address:andSize:
+ _objc_msgSend$initWithWantedFSAttributes:
+ _objc_msgSend$integerValue
+ _objc_msgSend$isSSD
+ _objc_msgSend$metadataReadInto:startingAt:length:error:
+ _objc_msgSend$metadataWriteFrom:startingAt:length:error:
+ _objc_msgSend$moduleExtensionForAppex:
+ _objc_msgSend$newWithPort:address:andSize:
+ _objc_msgSend$optionWithName:
+ _objc_msgSend$optionWithName:argumentType:defaultValue:
+ _objc_msgSend$parseAndValidateActivateOptions:activationSyntax:
+ _objc_msgSend$parseOptionFromData:
+ _objc_msgSend$rangeOfString:
+ _objc_msgSend$readInto:startingAt:length:completionHandler:
+ _objc_msgSend$requestWithFSAttributes:
+ _objc_msgSend$requestedMountOptions
+ _objc_msgSend$sequenceNumber
+ _objc_msgSend$set
+ _objc_msgSend$setArgumentType:
+ _objc_msgSend$setDefaultValue:
+ _objc_msgSend$setOptions:
+ _objc_msgSend$setSequenceNumberIfNeeded
+ _objc_msgSend$stringByTrimmingCharactersInSet:
+ _objc_msgSend$stringForOption:inOptions:
+ _objc_msgSend$stringFromDictionary:key:
+ _objc_msgSend$systemMountOptions
+ _objc_msgSend$validateOptions:
+ _objc_msgSend$whitespaceCharacterSet
+ _objc_msgSend$withMutableBytes:
+ _objc_msgSend$writeFrom:startingAt:length:completionHandler:
+ _objc_msgSend$writeFrom:startingAt:length:error:
- +[FSItemAttributes requestWithLIAttributes:]
- +[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]
- +[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.1
- +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]
- +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.1
- +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.2
- +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.3
- +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.4
- +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.5
- +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:mountOptions:]
- +[FSKitDiskArbHelper getFileProviderID]
- +[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]
- +[stolenUSBLocalStorageClient newManager]
- -[FSClient setupConnection].cold.2
- -[FSClient(Private) currentContainers:]
- -[FSClient(Private) currentContainersSync:]
- -[FSClient(Private) currentResourceIDs:]
- -[FSClient(Private) currentResourceIDsSync:]
- -[FSClient(Private) currentTasks:]
- -[FSClient(Private) currentTasksSync:]
- -[FSClient(Private) installedExtensionWithBundleID:synchronous:replyHandler:]
- -[FSItemAttributes getLIAttributes:]
- -[FSItemAttributes initWithLIAttributes:]
- -[FSItemAttributes setAttributeSeqno:]
- -[FSItemGetAttributesRequest initWithWantedLIAttributes:]
- -[FSModuleExtension(Project) fskitdIsClient:]
- -[FSModuleExtension(Project) fskitdIsClient:].cold.1
- -[FSTaskMessageSTDIOWithProgress drawTwiddleBar]
- -[FSTaskOptionsBundle initWithOptionString:count:optionDictionary:errorHandler:]
- -[stolenUSBLocalStorageClient loadVolumes:ofType:withError:]
- -[stolenUSBLocalStorageClient loadVolumes:ofType:withError:].cold.1
- GCC_except_table110
- GCC_except_table115
- GCC_except_table119
- GCC_except_table124
- GCC_except_table22
- GCC_except_table4
- GCC_except_table59
- GCC_except_table66
- GCC_except_table87
- GCC_except_table89
- GCC_except_table93
- GCC_except_table95
- GCC_except_table99
- OBJC_IVAR_$_FSVolumeConnector._nextAttributeSeqno
- OBJC_IVAR_$_LiveFSClient.conn
- _NSLog
- _OBJC_CLASS_$_FSKitDiskArbHelper
- _OBJC_CLASS_$_LiveFSClient
- _OBJC_CLASS_$_LiveFSMachPort
- _OBJC_CLASS_$_LiveFSMountClient
- _OBJC_CLASS_$_LiveFSServiceUserClient
- _OBJC_CLASS_$_stolenUSBLocalStorageClient
- _OBJC_METACLASS_$_FSKitDiskArbHelper
- _OBJC_METACLASS_$_LiveFSClient
- _OBJC_METACLASS_$_stolenUSBLocalStorageClient
- __106-[FSVolumeConnector renameItemIn:named:item:toDirectory:newName:toItem:usingFlags:requestID:replyHandler:]_block_invoke.491
- __25-[FSClient setupHandlers]_block_invoke.56
- __25-[FSClient setupHandlers]_block_invoke_2.57
- __27-[FSClient setupConnection]_block_invoke.52
- __31-[FSBlockDeviceResource revoke]_block_invoke.77
- __31-[FSBlockDeviceResource revoke]_block_invoke.77.cold.1
- __41-[FSClient(Private) installedExtensions:]_block_invoke.89
- __52-[FSVolumeConnector reclaim:requestID:replyHandler:]_block_invoke.443
- __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.269
- __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.274
- __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.274.cold.1
- __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.274.cold.2
- __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.280
- __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.280.cold.1
- __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.283
- __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke.283.cold.1
- __55-[FSModuleConnector loadResource:options:replyHandler:]_block_invoke_2.278
- __57-[FSModuleConnector unloadResource:options:replyHandler:]_block_invoke.291
- __57-[FSVolumeConnector listXattrsOf:requestID:replyHandler:]_block_invoke.478
- __60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke.13
- __60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke.16
- __60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke_2.14
- __60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke_2.20
- __60-[stolenUSBLocalStorageClient loadVolumes:ofType:withError:]_block_invoke.2
- __63-[FSVolumeConnector readSymbolicLinkOf:requestID:replyHandler:]_block_invoke.465
- __64-[FSVolumeConnector lookupIn:name:flags:requestID:replyHandler:]_block_invoke.427
- __64-[FSVolumeConnector lookupIn:name:flags:requestID:replyHandler:]_block_invoke.431
- __64-[FSVolumeConnector lookupIn:name:flags:requestID:replyHandler:]_block_invoke_2.432
- __66-[FSModuleConnector activateVolume:resource:options:replyHandler:]_block_invoke.295
- __66-[FSModuleConnector activateVolume:resource:options:replyHandler:]_block_invoke_2.298
- __66-[FSModuleConnector activateVolume:resource:options:replyHandler:]_block_invoke_2.298.cold.1
- __67-[FSVolumeConnector setFileAttributesOf:to:requestID:replyHandler:]_block_invoke.456
- __69-[FSModuleConnector checkWithOptions:connection:taskID:replyHandler:]_block_invoke.258
- __70-[FSModuleConnector formatWithOptions:connection:taskID:replyHandler:]_block_invoke.264
- __70-[FSModuleConnector formatWithOptions:connection:taskID:replyHandler:]_block_invoke.265
- __71-[FSVolumeConnector blockmapFile:range:flags:operationID:replyHandler:]_block_invoke.306
- __71-[FSVolumeConnector endIO:range:status:flags:operationID:replyHandler:]_block_invoke.313
- __72-[FSVolumeConnector writeTo:atOffset:fromBuffer:requestID:replyHandler:]_block_invoke.444
- __73-[FSModuleHost(Project) _updateProviderListForFilteredFSModuleInstances:]_block_invoke.187
- __73-[FSModuleHost(Project) _updateProviderListForFilteredFSModuleInstances:]_block_invoke_2.189
- __73-[FSVolumeConnector makeLinkOf:named:inDirectory:requestID:replyHandler:]_block_invoke.472
- __73-[FSVolumeConnector readFrom:atOffset:intoBuffer:requestID:replyHandler:]_block_invoke.451
- __75-[FSVolumeConnector createIn:named:type:attributes:requestID:replyHandler:]_block_invoke.420
- __76-[FSVolumeConnector setOtherAttributeOf:named:value:requestID:replyHandler:]_block_invoke.405
- __76-[FSVolumeConnector setOtherAttributeOf:named:value:requestID:replyHandler:]_block_invoke.411
- __76-[FSVolumeConnector setOtherAttributeOf:named:value:requestID:replyHandler:]_block_invoke.411.cold.1
- __76-[FSVolumeConnector setOtherAttributeOf:named:value:requestID:replyHandler:]_block_invoke.418
- __77-[FSVolumeConnector removeItem:from:named:usingFlags:requestID:replyHandler:]_block_invoke.440
- __82-[FSVolumeConnector removeDirectory:from:named:usingFlags:requestID:replyHandler:]_block_invoke.439
- __83+[FSBlockDeviceResource(Project) openWithBSDName:writable:auditToken:replyHandler:]_block_invoke.209
- __83+[FSBlockDeviceResource(Project) openWithBSDName:writable:auditToken:replyHandler:]_block_invoke.209.cold.1
- __84-[FSVolumeConnector makeSymlinkIn:named:contents:attributes:requestID:replyHandler:]_block_invoke.468
- __96-[FSVolumeConnector makeCloneOf:named:inDirectory:attributes:usingFlags:requestID:replyHandler:]_block_invoke.484
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.31
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.31.cold.1
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.31.cold.2
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.31.cold.3
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.36
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.36.cold.1
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.36.cold.2
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.37
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.37.cold.1
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.37.cold.2
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.39
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.39.cold.1
- __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.cold.1
- __OBJC_$_CLASS_METHODS_FSKitDiskArbHelper
- __OBJC_$_CLASS_METHODS_stolenUSBLocalStorageClient
- __OBJC_$_INSTANCE_METHODS_stolenUSBLocalStorageClient
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LiveFSMounter
- __OBJC_$_PROTOCOL_METHOD_TYPES_LiveFSMounter
- __OBJC_CLASS_RO_$_FSKitDiskArbHelper
- __OBJC_CLASS_RO_$_stolenUSBLocalStorageClient
- __OBJC_LABEL_PROTOCOL_$_LiveFSMounter
- __OBJC_METACLASS_RO_$_FSKitDiskArbHelper
- __OBJC_METACLASS_RO_$_stolenUSBLocalStorageClient
- __OBJC_PROTOCOL_$_LiveFSMounter
- __OBJC_PROTOCOL_REFERENCE_$_LiveFSMounter
- ___27-[FSClient setupConnection]_block_invoke
- ___34-[FSClient(Private) currentTasks:]_block_invoke
- ___38-[FSClient(Private) currentTasksSync:]_block_invoke
- ___39-[FSClient(Private) currentContainers:]_block_invoke
- ___40-[FSClient(Private) currentResourceIDs:]_block_invoke
- ___40-[FSClient(Private) currentResourceIDs:]_block_invoke_2
- ___43-[FSClient(Private) currentContainersSync:]_block_invoke
- ___44-[FSClient(Private) currentResourceIDsSync:]_block_invoke
- ___44-[FSClient(Private) currentResourceIDsSync:]_block_invoke_2
- ___55-[FSClient(Private) startFSCKWithDevice:volumes:error:]_block_invoke_2
- ___60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke
- ___60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke_2
- ___60-[stolenUSBLocalStorageClient loadVolumes:ofType:withError:]_block_invoke
- ___77-[FSClient(Private) installedExtensionWithBundleID:synchronous:replyHandler:]_block_invoke
- ___77-[FSClient(Private) installedExtensionWithBundleID:synchronous:replyHandler:]_block_invoke_2
- ___77-[FSClient(Private) installedExtensionWithBundleID:synchronous:replyHandler:]_block_invoke_3
- ___98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke
- ___block_descriptor_148_e8_32s40s48s56s64s72s80s88s96r104r_e36_v32?0"FSVolumeDescription"8Q16^B24l
- ___block_descriptor_40_e8_32bs_e38_v24?0"FSModuleIdentity"8"NSError"16l
- ___block_descriptor_40_e8_32r_e38_v24?0"FSModuleIdentity"8"NSError"16l
- ___block_descriptor_48_e8_32r40r_e29_v24?0"NSError"8"NSArray"16l
- ___block_descriptor_48_e8_32s40r_e34_v32?0"FSTaskDescription"8Q16^B24l
- ___block_descriptor_56_e8_32s40bs48r_e38_v24?0"FSItemAttributes"8"NSError"16l
- ___block_descriptor_56_e8_32s40r48r_e29_v24?0"NSArray"8"NSError"16l
- ___block_descriptor_56_e8_32s40s48r_e17_v16?0"NSError"8l
- ___block_descriptor_64_e8_32s40s48r56r_e39_v24?0"FSTaskDescription"8"NSError"16l
- ___copy_helper_block_e8_32s40b48r
- ___copy_helper_block_e8_32s40s48r56r
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r
- ___destroy_helper_block_e8_32s40s48r56r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r
- __block_literal_global.181
- __block_literal_global.183
- __block_literal_global.261
- __block_literal_global.267
- __block_literal_global.297
- __block_literal_global.309
- __block_literal_global.78
- _objc_msgSend$DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:
- _objc_msgSend$DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:
- _objc_msgSend$addDisk:fileSystemType:reply:
- _objc_msgSend$audit_token
- _objc_msgSend$currentTasksSync:
- _objc_msgSend$firstObject
- _objc_msgSend$forgetVolume:withFlags:
- _objc_msgSend$getFileProviderID
- _objc_msgSend$getLIAttributes:
- _objc_msgSend$initWithLIAttributes:
- _objc_msgSend$initWithOptionString:count:optionDictionary:errorHandler:
- _objc_msgSend$initWithWantedLIAttributes:
- _objc_msgSend$installedExtensionWithBundleID:replyHandler:
- _objc_msgSend$installedExtensionWithBundleID:synchronous:replyHandler:
- _objc_msgSend$installedExtensionWithShortName:replyHandler:
- _objc_msgSend$isIndeterminate
- _objc_msgSend$loadVolumes:ofType:withError:
- _objc_msgSend$mountVolume:fileSystem:displayName:provider:domainError:on:how:options:auditToken:
- _objc_msgSend$newClientForProvider:
- _objc_msgSend$newConnectionForService:
- _objc_msgSend$newManager
- _objc_msgSend$requestWithLIAttributes:
- _objc_msgSend$secureResourceWithURL:readonly:
- _objc_msgSend$setAttributeSeqno:
- _objc_msgSend$setInhibitKernelOffloadedIO:
- _objc_msgSend$setTaskUpdateHandler:replyHandler:
- _objc_msgSend$switchToFSKit:
- _objc_msgSend$taskResource
- _objc_msgSend$token
- _objc_msgSend$volumeName
- _objc_msgSend$waitForPreviousTasksToComplete:client:
- _objc_retainAutoreleaseReturnValue

```
