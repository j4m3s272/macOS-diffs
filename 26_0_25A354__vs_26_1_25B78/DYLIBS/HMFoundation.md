## HMFoundation

> `/System/Library/PrivateFrameworks/HMFoundation.framework/Versions/A/HMFoundation`

```diff

-886.1.1.0.0
-  __TEXT.__text: 0x8ca50
-  __TEXT.__auth_stubs: 0x1df0
-  __TEXT.__objc_methlist: 0x7574
-  __TEXT.__const: 0x25e8
+893.0.0.0.0
+  __TEXT.__text: 0x8f130
+  __TEXT.__auth_stubs: 0x1e10
+  __TEXT.__objc_methlist: 0x76cc
+  __TEXT.__const: 0x27a8
   __TEXT.__dlopen_cstrs: 0x10a
-  __TEXT.__cstring: 0x306e
-  __TEXT.__swift5_typeref: 0x9e7
+  __TEXT.__cstring: 0x2f96
+  __TEXT.__swift5_typeref: 0x9e3
   __TEXT.__swift5_capture: 0x600
   __TEXT.__swift_as_entry: 0x168
   __TEXT.__swift_as_ret: 0x194
-  __TEXT.__constg_swiftt: 0xd38
   __TEXT.__swift5_reflstr: 0x373
+  __TEXT.__swift5_assocty: 0x18
+  __TEXT.__constg_swiftt: 0xd38
   __TEXT.__swift5_fieldmd: 0x670
-  __TEXT.__swift5_types: 0x9c
-  __TEXT.__swift5_proto: 0x3c
   __TEXT.__swift5_protos: 0x1c
-  __TEXT.__oslogstring: 0x3e0c
-  __TEXT.__swift5_assocty: 0x18
-  __TEXT.__gcc_except_tab: 0x1b2c
+  __TEXT.__swift5_proto: 0x3c
+  __TEXT.__swift5_types: 0x9c
+  __TEXT.__oslogstring: 0x3e91
+  __TEXT.__gcc_except_tab: 0x1b98
   __TEXT.__ustring: 0x8
-  __TEXT.__unwind_info: 0x2da8
+  __TEXT.__unwind_info: 0x2e28
   __TEXT.__eh_frame: 0x2ec0
-  __TEXT.__objc_classname: 0x1037
-  __TEXT.__objc_methname: 0xc0a6
-  __TEXT.__objc_methtype: 0x2612
-  __TEXT.__objc_stubs: 0x8e40
-  __DATA_CONST.__got: 0x7c0
-  __DATA_CONST.__const: 0x7f8
-  __DATA_CONST.__objc_classlist: 0x450
+  __TEXT.__objc_classname: 0x1068
+  __TEXT.__objc_methname: 0xc3b0
+  __TEXT.__objc_methtype: 0x2661
+  __TEXT.__objc_stubs: 0x91a0
+  __DATA_CONST.__got: 0x7c8
+  __DATA_CONST.__const: 0x7b0
+  __DATA_CONST.__objc_classlist: 0x458
   __DATA_CONST.__objc_catlist: 0xa8
-  __DATA_CONST.__objc_protolist: 0x190
+  __DATA_CONST.__objc_protolist: 0x198
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2fa0
-  __DATA_CONST.__objc_protorefs: 0x28
+  __DATA_CONST.__objc_selrefs: 0x30a0
+  __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x378
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0xf08
+  __AUTH_CONST.__auth_got: 0xf18
   __AUTH_CONST.__auth_ptr: 0x230
-  __AUTH_CONST.__const: 0x3110
-  __AUTH_CONST.__cfstring: 0x4960
-  __AUTH_CONST.__objc_const: 0xdc38
-  __AUTH_CONST.__objc_intobj: 0x60
+  __AUTH_CONST.__const: 0x31f0
+  __AUTH_CONST.__cfstring: 0x4820
+  __AUTH_CONST.__objc_const: 0xdd68
+  __AUTH_CONST.__objc_intobj: 0x90
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x1090
+  __AUTH.__objc_data: 0x10e0
   __AUTH.__thread_vars: 0x18
   __AUTH.__thread_bss: 0x8
   __DATA.__objc_ivar: 0x184
-  __DATA.__data: 0x20f8
+  __DATA.__data: 0x21a8
   __DATA.__bss: 0x484
-  __DATA_DIRTY.__objc_ivar: 0x560
+  __DATA_DIRTY.__objc_ivar: 0x564
   __DATA_DIRTY.__objc_data: 0x1a40
-  __DATA_DIRTY.__data: 0x308
+  __DATA_DIRTY.__data: 0x2b8
   __DATA_DIRTY.__bss: 0x5c8
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: A59470DA-FA67-3145-AFFD-8FA3E45A1CC3
-  Functions: 3408
-  Symbols:   6639
+  UUID: A4610BA4-05CF-3396-BDD8-850C5CE97920
+  Functions: 3453
+  Symbols:   6739
   CStrings:  0
 
Symbols:
+ -[HMFKeyValueDatabase .cxx_destruct]
+ -[HMFKeyValueDatabase _cancelSyncTimer]
+ -[HMFKeyValueDatabase _startDelayedSyncTimerIfNeeded]
+ -[HMFKeyValueDatabase _syncWithoutTimerHandling:]
+ -[HMFKeyValueDatabase containsKey:]
+ -[HMFKeyValueDatabase dealloc]
+ -[HMFKeyValueDatabase dictionary]
+ -[HMFKeyValueDatabase diskRepresentation]
+ -[HMFKeyValueDatabase inMemoryDictionary]
+ -[HMFKeyValueDatabase init]
+ -[HMFKeyValueDatabase keys]
+ -[HMFKeyValueDatabase memoryMonitor:didReceiveMemoryEvent:]
+ -[HMFKeyValueDatabase queue]
+ -[HMFKeyValueDatabase removeAllEntriesWithError:]
+ -[HMFKeyValueDatabase setDiskRepresentation:]
+ -[HMFKeyValueDatabase setInMemoryDictionary:]
+ -[HMFKeyValueDatabase setQueue:]
+ -[HMFKeyValueDatabase setSyncDelayInSeconds:]
+ -[HMFKeyValueDatabase setSyncTimer:]
+ -[HMFKeyValueDatabase setValue:forKey:error:]
+ -[HMFKeyValueDatabase sync:]
+ -[HMFKeyValueDatabase syncDelayInSeconds]
+ -[HMFKeyValueDatabase syncTimer]
+ -[HMFKeyValueDatabase valueForKey:error:]
+ -[HMFKeyValueDatabase values]
+ -[NSData(FastEncoding) hmf_containsObject:forSetAtOffset:]
+ -[NSData(FastEncoding) hmf_enumerateObjectsForSetAtOffset:usingBlock:]
+ -[NSData(FastEncoding) hmf_keysForDictionaryAtOffset:]
+ -[NSData(FastEncoding) hmf_keysForDictionary]
+ -[NSData(FastEncoding) hmf_member:forSetAtOffset:]
+ -[NSData(FastEncoding) hmf_objectAtIndex:]
+ -[NSData(FastEncoding) hmf_objectForKey:]
+ -[NSData(FastEncoding) hmf_readFastEncodableObjectAtOffset:]
+ -[NSData(FastEncoding) hmf_readObject]
+ -[NSData(FastEncoding) hmf_readSetAtOffset:]
+ -[NSData(FastEncoding) hmf_valuesForDictionaryAtOffset:]
+ -[NSData(FastEncoding) hmf_valuesForDictionary]
+ -[NSData(MemoryMapping) hmf_copyAsMemoryMappedData]
+ -[NSDictionary(HMFoundation) hmf_copyAsMemoryMappedData]
+ -[NSMutableData(FastEncoding) hmf_appendFastEncodableObject:]
+ -[NSMutableData(FastEncoding) hmf_appendSet:]
+ OBJC_IVAR_$_HMFMemoryMonitor._lock
+ _HMFKeyValueDatabaseErrorDomain
+ _HMFObjectInstanceKey
+ _HMFProductInfoCharismaBOSVersion
+ _HMFProductInfoCheerBOSVersion
+ _HMFProductInfoDiscoveryBOSVersion
+ _HMFProductInfoLuckBOSVersion
+ _HMFProductInfoNapiliBOSVersion
+ _NSClassFromString
+ _OBJC_CLASS_$_HMFKeyValueDatabase
+ _OBJC_CLASS_$_NSTimer
+ _OBJC_METACLASS_$_HMFKeyValueDatabase
+ __53-[HMFKeyValueDatabase _startDelayedSyncTimerIfNeeded]_block_invoke.23
+ __OBJC_$_CLASS_METHODS_NSData(HMFCalendarCreation|HMFZeroing|HMFoundation|FastEncoding|MemoryMapping|HMFTimeZoneCreation)
+ __OBJC_$_INSTANCE_METHODS_HMFKeyValueDatabase
+ __OBJC_$_INSTANCE_METHODS_NSData(HMFCalendarCreation|HMFZeroing|HMFoundation|FastEncoding|MemoryMapping|HMFTimeZoneCreation)
+ __OBJC_$_INSTANCE_VARIABLES_HMFKeyValueDatabase
+ __OBJC_$_PROP_LIST_HMFKeyValueDatabase
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_HMFFastEncodable
+ __OBJC_$_PROTOCOL_METHOD_TYPES_HMFFastEncodable
+ __OBJC_$_PROTOCOL_REFS_HMFFastEncodable
+ __OBJC_CLASS_PROTOCOLS_$_HMFKeyValueDatabase
+ __OBJC_CLASS_PROTOCOLS_$_NSData(HMFCalendarCreation|HMFZeroing|HMFoundation|FastEncoding|MemoryMapping|HMFTimeZoneCreation)
+ __OBJC_CLASS_RO_$_HMFKeyValueDatabase
+ __OBJC_LABEL_PROTOCOL_$_HMFFastEncodable
+ __OBJC_METACLASS_RO_$_HMFKeyValueDatabase
+ __OBJC_PROTOCOL_$_HMFFastEncodable
+ __OBJC_PROTOCOL_REFERENCE_$_HMFFastEncodable
+ ___27-[HMFKeyValueDatabase keys]_block_invoke
+ ___28-[HMFKeyValueDatabase sync:]_block_invoke
+ ___29-[HMFKeyValueDatabase values]_block_invoke
+ ___30-[HMFKeyValueDatabase dealloc]_block_invoke
+ ___33-[HMFKeyValueDatabase dictionary]_block_invoke
+ ___41-[HMFKeyValueDatabase valueForKey:error:]_block_invoke
+ ___45-[HMFKeyValueDatabase setValue:forKey:error:]_block_invoke
+ ___45-[NSMutableData(FastEncoding) hmf_appendSet:]_block_invoke
+ ___45-[NSMutableData(FastEncoding) hmf_appendSet:]_block_invoke_2
+ ___49-[HMFKeyValueDatabase removeAllEntriesWithError:]_block_invoke
+ ___53-[HMFKeyValueDatabase _startDelayedSyncTimerIfNeeded]_block_invoke
+ ___53-[HMFKeyValueDatabase _startDelayedSyncTimerIfNeeded]_block_invoke_2
+ ___53-[HMFKeyValueDatabase _startDelayedSyncTimerIfNeeded]_block_invoke_3
+ ___58-[NSData(FastEncoding) hmf_containsObject:forSetAtOffset:]_block_invoke
+ ___59-[HMFKeyValueDatabase memoryMonitor:didReceiveMemoryEvent:]_block_invoke
+ ___block_descriptor_40_e8_32s_e17_v16?0"NSTimer"8l
+ ___block_descriptor_48_e8_32s_e15_i24?0r^v8r^v16l
+ ___block_descriptor_56_e8_32s40r48r_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48r_e5_v8?0l
+ ___copy_helper_block_e8_32s40r48r
+ ___destroy_helper_block_e8_32s40r48r
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.146
+ _dispatch_sync
+ _kHMFKeyValueDatabaseQueueSpecificKey
+ _objc_msgSend$_cancelSyncTimer
+ _objc_msgSend$_startDelayedSyncTimerIfNeeded
+ _objc_msgSend$_syncWithoutTimerHandling:
+ _objc_msgSend$addEntriesFromDictionary:
+ _objc_msgSend$allKeysForObject:
+ _objc_msgSend$dataWithContentsOfURL:options:error:
+ _objc_msgSend$diskRepresentation
+ _objc_msgSend$hmf_appendFastEncodableObject:
+ _objc_msgSend$hmf_appendSet:
+ _objc_msgSend$hmf_containsObject:forSetAtOffset:
+ _objc_msgSend$hmf_copyAsMemoryMappedData
+ _objc_msgSend$hmf_encodeForFastEncoder
+ _objc_msgSend$hmf_keysForDictionary
+ _objc_msgSend$hmf_keysForDictionaryAtOffset:
+ _objc_msgSend$hmf_objectAtIndex:forArrayAtOffset:
+ _objc_msgSend$hmf_objectForKey:
+ _objc_msgSend$hmf_objectForKey:forDictionaryAtOffset:
+ _objc_msgSend$hmf_readFastEncodableObjectAtOffset:
+ _objc_msgSend$hmf_readObject
+ _objc_msgSend$hmf_readSetAtOffset:
+ _objc_msgSend$hmf_valuesForDictionaryAtOffset:
+ _objc_msgSend$inMemoryDictionary
+ _objc_msgSend$initWithFastEncodedData:
+ _objc_msgSend$numberWithUnsignedLong:
+ _objc_msgSend$removeItemAtURL:error:
+ _objc_msgSend$scheduledTimerWithTimeInterval:repeats:block:
+ _objc_msgSend$setDiskRepresentation:
+ _objc_msgSend$setInMemoryDictionary:
+ _objc_msgSend$setSyncTimer:
+ _objc_msgSend$syncDelayInSeconds
+ _objc_msgSend$syncTimer
+ _objc_msgSend$temporaryDirectory
+ _objc_msgSend$valueForKey:error:
+ _objc_msgSend$writeToURL:options:error:
- +[HMFMessageFilter canInitWithMessage:]
- +[HMFMessageFilter policyClasses]
- -[HMFMemoryMonitor lastProcessMemoryStateUpdateTime]
- -[HMFMemoryMonitor lastProcessMemoryState]
- -[HMFMemoryMonitor setLastProcessMemoryState:]
- -[HMFMemoryMonitor setLastProcessMemoryStateUpdateTime:]
- -[HMFMemoryMonitor setSystemMemoryState:]
- -[HMFMemoryMonitor systemMemoryState]
- -[HMFMessageFilter .cxx_destruct]
- -[HMFMessageFilter acceptWithPolicies:error:]
- -[HMFMessageFilter attributeDescriptions]
- -[HMFMessageFilter initWithMessage:]
- -[HMFMessageFilter init]
- -[HMFMessageFilter logIdentifier]
- -[HMFMessageFilter message]
- OBJC_IVAR_$_HMFMessageFilter._message
- _HMFMemoryMonitorProcessMemoryPressureNotification
- _HMFMemoryMonitorSystemMemoryStateDidChangeNotification
- _HMFProcessMemoryStateToString
- _HMFProcessMemoryStateUpdateKey
- _HMFSystemMemoryStateToString
- _HMFSystemMemoryStateUpdateKey
- __OBJC_$_CLASS_METHODS_NSData(HMFCalendarCreation|HMFZeroing|HMFoundation|FastEncoding|HMFTimeZoneCreation)
- __OBJC_$_CLASS_PROP_LIST_HMFMessageFilter
- __OBJC_$_INSTANCE_METHODS_HMFMessageFilter
- __OBJC_$_INSTANCE_METHODS_NSData(HMFCalendarCreation|HMFZeroing|HMFoundation|FastEncoding|HMFTimeZoneCreation)
- __OBJC_$_INSTANCE_VARIABLES_HMFMessageFilter
- __OBJC_CLASS_PROTOCOLS_$_NSData(HMFCalendarCreation|HMFZeroing|HMFoundation|FastEncoding|HMFTimeZoneCreation)
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- _objc_msgSend$acceptWithPolicies:error:
- _objc_msgSend$canInitWithMessage:
- _objc_msgSend$initWithMessage:
- _objc_msgSend$lastProcessMemoryState
- _objc_msgSend$lastProcessMemoryStateUpdateTime
- _objc_msgSend$policyClasses
- _objc_msgSend$requiredPolicyOfClass:fromPolicies:error:

```
