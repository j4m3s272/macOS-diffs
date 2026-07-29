## SharedUtils

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/SharedUtils.framework/Versions/A/SharedUtils`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0x8800
-  __TEXT.__auth_stubs: 0x3a0
-  __TEXT.__objc_methlist: 0xdc4
+2005.100.186.0.0
+  __TEXT.__text: 0x5ccc
+  __TEXT.__auth_stubs: 0x380
+  __TEXT.__objc_methlist: 0xaa4
   __TEXT.__const: 0x1d8
-  __TEXT.__cstring: 0x5f4
-  __TEXT.__oslogstring: 0x642
-  __TEXT.__gcc_except_tab: 0x1bc
-  __TEXT.__unwind_info: 0x350
-  __TEXT.__objc_classname: 0x3fd
-  __TEXT.__objc_methname: 0x1c44
-  __TEXT.__objc_methtype: 0x10ff
-  __TEXT.__objc_stubs: 0x11c0
-  __DATA_CONST.__got: 0x1d0
+  __TEXT.__cstring: 0x4dd
+  __TEXT.__oslogstring: 0x3a5
+  __TEXT.__gcc_except_tab: 0xec
+  __TEXT.__unwind_info: 0x280
+  __TEXT.__objc_classname: 0x352
+  __TEXT.__objc_methname: 0x1654
+  __TEXT.__objc_methtype: 0xeff
+  __TEXT.__objc_stubs: 0xd20
+  __DATA_CONST.__got: 0x190
   __DATA_CONST.__const: 0xa0
-  __DATA_CONST.__objc_classlist: 0xa0
-  __DATA_CONST.__objc_protolist: 0xf8
+  __DATA_CONST.__objc_classlist: 0x78
+  __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x860
-  __DATA_CONST.__objc_protorefs: 0x90
-  __DATA_CONST.__objc_superrefs: 0x50
-  __AUTH_CONST.__auth_got: 0x1e0
+  __DATA_CONST.__objc_selrefs: 0x710
+  __DATA_CONST.__objc_protorefs: 0x80
+  __DATA_CONST.__objc_superrefs: 0x28
+  __AUTH_CONST.__auth_got: 0x1d0
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x3d0
-  __AUTH_CONST.__cfstring: 0x680
-  __AUTH_CONST.__objc_const: 0x19b0
-  __AUTH_CONST.__objc_intobj: 0x60
-  __DATA.__objc_ivar: 0x70
-  __DATA.__data: 0xba8
+  __AUTH_CONST.__const: 0x2f0
+  __AUTH_CONST.__cfstring: 0x600
+  __AUTH_CONST.__objc_const: 0x1200
+  __AUTH_CONST.__objc_intobj: 0x48
+  __DATA.__objc_ivar: 0x30
+  __DATA.__data: 0xa28
   __DATA.__bss: 0x30
-  __DATA_DIRTY.__objc_data: 0x640
-  __DATA_DIRTY.__bss: 0x88
+  __DATA_DIRTY.__objc_data: 0x4b0
+  __DATA_DIRTY.__bss: 0x78
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/CryptoTokenKit.framework/Versions/A/CryptoTokenKit

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpam.2.dylib
-  UUID: 1010CEBB-3A26-32E7-8878-1BC821F39A2A
-  Functions: 249
-  Symbols:   902
+  UUID: 55EF96CB-F144-3F00-B240-4A2620075064
+  Functions: 172
+  Symbols:   693
   CStrings:  0
 
Symbols:
+ _OUTLINED_FUNCTION_3
+ __OBJC_$_PROP_LIST_LACUIMechanism
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACContextExternalizingXPC
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACContextExternalizingXPC
+ __OBJC_$_PROTOCOL_REFS_LACContextExternalizingXPC
+ __OBJC_LABEL_PROTOCOL_$_LACContextExternalizingXPC
+ __OBJC_PROTOCOL_$_LACContextExternalizingXPC
+ ___30-[LAPasscodeHelper dumpStatus]_block_invoke_2
- +[LAErrorHelper errorWithCode:withUnderlyingErrors:]
- +[LAErrorHelper errorWithCode:withUnderlyingErrors:].cold.1
- +[LAInstanceIDGenerator sharedInstance]
- +[LAInstanceIDGenerator sharedInstance].cold.1
- -[LABaseService .cxx_destruct]
- -[LABaseService _assertRunningInCorrectQueue]
- -[LABaseService _disconnectClient:]
- -[LABaseService _disconnectClient:].cold.1
- -[LABaseService _disconnectClient:].cold.2
- -[LABaseService _disconnectClient:].cold.3
- -[LABaseService clientsCount]
- -[LABaseService dealloc]
- -[LABaseService dealloc].cold.1
- -[LABaseService endpoint]
- -[LABaseService exportedInterface]
- -[LABaseService exportedInterface].cold.1
- -[LABaseService exportedObject]
- -[LABaseService init]
- -[LABaseService init].cold.1
- -[LABaseService listener:shouldAcceptNewConnection:]
- -[LABaseService listener:shouldAcceptNewConnection:].cold.1
- -[LABaseService manager]
- -[LABaseService queue]
- -[LABaseService serviceID]
- -[LABaseService setManager:]
- -[LABaseServiceManager .cxx_destruct]
- -[LABaseServiceManager _shutdownSessionsWithServiceType:]
- -[LABaseServiceManager allowsMultipleClientsForServiceType:]
- -[LABaseServiceManager bootstrapServiceWithType:clientConnection:completionHandler:]
- -[LABaseServiceManager bootstrapServiceWithType:clientConnection:completionHandler:].cold.1
- -[LABaseServiceManager bootstrapSessionServiceType:clientID:clientConnection:completionHandler:]
- -[LABaseServiceManager bootstrapSessionServiceType:clientID:clientConnection:completionHandler:].cold.1
- -[LABaseServiceManager bootstrapSessionServiceType:clientID:completionHandler:]
- -[LABaseServiceManager exportedInterface]
- -[LABaseServiceManager init]
- -[LABaseServiceManager sessionsCount]
- -[LABaseServiceManager shutdownSessionsWithMatchingID:]
- -[LADefaultServiceSession .cxx_destruct]
- -[LADefaultServiceSession clientID]
- -[LADefaultServiceSession dealloc]
- -[LADefaultServiceSession dealloc].cold.1
- -[LADefaultServiceSession initWithService:serviceType:client:]
- -[LADefaultServiceSession initWithService:serviceType:client:].cold.1
- -[LADefaultServiceSession serviceType]
- -[LADefaultServiceSession service]
- -[LADefaultServiceSession sessionID]
- -[LAInstanceIDGenerator .cxx_destruct]
- -[LAInstanceIDGenerator init]
- -[LAInstanceIDGenerator nextInstanceIDInDomain:]
- -[LAPasscodeHelper accountBlockedForUserID:]
- -[LAPasscodeHelper backoffTimeIntervalForUserID:]
- -[LAPasscodeHelper createStash:mode:manifest:]
- -[LAPasscodeHelper deviceOwners]
- -[LAPasscodeHelper failedAttemptsForUserID:]
- -[LAPasscodeHelper isPasscodeSetForUser:error:]
- -[LAPasscodeHelper isPasscodeSetWithError:]
- -[LAPasscodeHelper maxUnlockAttemptsForUserID:]
- -[LAPasscodeHelper nonHiddenDeviceOwners]
- -[LAServiceAdapter .cxx_destruct]
- -[LAServiceAdapter exportedInterface]
- -[LAServiceAdapter exportedObject]
- -[LAServiceAdapter initWithExportedInterface:exportedObject:queue:]
- -[LAServiceAdapter queue]
- GCC_except_table11
- GCC_except_table22
- GCC_except_table6
- OBJC_IVAR_$_LABaseService._clients
- OBJC_IVAR_$_LABaseService._endpoint
- OBJC_IVAR_$_LABaseService._listener
- OBJC_IVAR_$_LABaseService._queue
- OBJC_IVAR_$_LABaseService._serviceID
- OBJC_IVAR_$_LABaseService._terminating
- OBJC_IVAR_$_LABaseService.manager
- OBJC_IVAR_$_LABaseServiceManager._sessions
- OBJC_IVAR_$_LADefaultServiceSession._clientID
- OBJC_IVAR_$_LADefaultServiceSession._service
- OBJC_IVAR_$_LADefaultServiceSession._serviceType
- OBJC_IVAR_$_LADefaultServiceSession._sessionID
- OBJC_IVAR_$_LAInstanceIDGenerator._currentIDs
- OBJC_IVAR_$_LAServiceAdapter._exportedInterface
- OBJC_IVAR_$_LAServiceAdapter._exportedObject
- OBJC_IVAR_$_LAServiceAdapter._queue
- _LACLogService
- _LALogTypeForInternalError
- _NSMultipleUnderlyingErrorsKey
- _OBJC_CLASS_$_LABaseService
- _OBJC_CLASS_$_LABaseServiceManager
- _OBJC_CLASS_$_LACWeakBox
- _OBJC_CLASS_$_LADefaultServiceSession
- _OBJC_CLASS_$_LAInstanceIDGenerator
- _OBJC_CLASS_$_LAServiceAdapter
- _OBJC_CLASS_$_NSUUID
- _OBJC_CLASS_$_NSXPCListener
- _OBJC_METACLASS_$_LABaseService
- _OBJC_METACLASS_$_LABaseServiceManager
- _OBJC_METACLASS_$_LADefaultServiceSession
- _OBJC_METACLASS_$_LAInstanceIDGenerator
- _OBJC_METACLASS_$_LAServiceAdapter
- __30-[LAPasscodeHelper dumpStatus]_block_invoke.17
- __52-[LABaseService listener:shouldAcceptNewConnection:]_block_invoke.cold.1
- __96-[LABaseServiceManager bootstrapSessionServiceType:clientID:clientConnection:completionHandler:]_block_invoke.cold.1
- __96-[LABaseServiceManager bootstrapSessionServiceType:clientID:clientConnection:completionHandler:]_block_invoke.cold.2
- __96-[LABaseServiceManager bootstrapSessionServiceType:clientID:clientConnection:completionHandler:]_block_invoke.cold.3
- __OBJC_$_CLASS_METHODS_LAInstanceIDGenerator
- __OBJC_$_CLASS_PROP_LIST_LAInstanceIDGenerator
- __OBJC_$_INSTANCE_METHODS_LABaseService
- __OBJC_$_INSTANCE_METHODS_LABaseServiceManager
- __OBJC_$_INSTANCE_METHODS_LADefaultServiceSession
- __OBJC_$_INSTANCE_METHODS_LAInstanceIDGenerator
- __OBJC_$_INSTANCE_METHODS_LAServiceAdapter
- __OBJC_$_INSTANCE_VARIABLES_LABaseService
- __OBJC_$_INSTANCE_VARIABLES_LABaseServiceManager
- __OBJC_$_INSTANCE_VARIABLES_LADefaultServiceSession
- __OBJC_$_INSTANCE_VARIABLES_LAInstanceIDGenerator
- __OBJC_$_INSTANCE_VARIABLES_LAServiceAdapter
- __OBJC_$_PROP_LIST_LABaseService
- __OBJC_$_PROP_LIST_LABaseServiceManager
- __OBJC_$_PROP_LIST_LADefaultServiceSession
- __OBJC_$_PROP_LIST_LAService
- __OBJC_$_PROP_LIST_LAServiceSession
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACContextExternalizing
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LAService
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LAServiceManager
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LAServiceSession
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_LACContextExternalizing
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_NSXPCListenerDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_LACContextExternalizing
- __OBJC_$_PROTOCOL_METHOD_TYPES_LAService
- __OBJC_$_PROTOCOL_METHOD_TYPES_LAServiceManager
- __OBJC_$_PROTOCOL_METHOD_TYPES_LAServiceSession
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSXPCListenerDelegate
- __OBJC_$_PROTOCOL_REFS_LACContextExternalizing
- __OBJC_$_PROTOCOL_REFS_LAService
- __OBJC_$_PROTOCOL_REFS_LAServiceManager
- __OBJC_$_PROTOCOL_REFS_LAServiceSession
- __OBJC_$_PROTOCOL_REFS_NSXPCListenerDelegate
- __OBJC_CLASS_PROTOCOLS_$_LABaseService
- __OBJC_CLASS_PROTOCOLS_$_LABaseServiceManager
- __OBJC_CLASS_PROTOCOLS_$_LADefaultServiceSession
- __OBJC_CLASS_RO_$_LABaseService
- __OBJC_CLASS_RO_$_LABaseServiceManager
- __OBJC_CLASS_RO_$_LADefaultServiceSession
- __OBJC_CLASS_RO_$_LAInstanceIDGenerator
- __OBJC_CLASS_RO_$_LAServiceAdapter
- __OBJC_LABEL_PROTOCOL_$_LACContextExternalizing
- __OBJC_LABEL_PROTOCOL_$_LAService
- __OBJC_LABEL_PROTOCOL_$_LAServiceManager
- __OBJC_LABEL_PROTOCOL_$_LAServiceSession
- __OBJC_LABEL_PROTOCOL_$_NSXPCListenerDelegate
- __OBJC_METACLASS_RO_$_LABaseService
- __OBJC_METACLASS_RO_$_LABaseServiceManager
- __OBJC_METACLASS_RO_$_LADefaultServiceSession
- __OBJC_METACLASS_RO_$_LAInstanceIDGenerator
- __OBJC_METACLASS_RO_$_LAServiceAdapter
- __OBJC_PROTOCOL_$_LACContextExternalizing
- __OBJC_PROTOCOL_$_LAService
- __OBJC_PROTOCOL_$_LAServiceManager
- __OBJC_PROTOCOL_$_LAServiceSession
- __OBJC_PROTOCOL_$_NSXPCListenerDelegate
- __OBJC_PROTOCOL_REFERENCE_$_LAServiceManager
- __OBJC_PROTOCOL_REFERENCE_$_NSObject
- ___39+[LAInstanceIDGenerator sharedInstance]_block_invoke
- ___52-[LABaseService listener:shouldAcceptNewConnection:]_block_invoke
- ___96-[LABaseServiceManager bootstrapSessionServiceType:clientID:clientConnection:completionHandler:]_block_invoke
- ___NSDictionary0__struct
- ___block_descriptor_40_e8_32s_e15_"NSString"8?0l
- ___block_descriptor_40_e8_32s_e21_"NSMutableArray"8?0l
- ___block_descriptor_48_e8_32r40w_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48bs56w_e33_v24?0"<LAService>"8"NSError"16l
- ___copy_helper_block_e8_32r40w
- ___copy_helper_block_e8_32s40s48b56w
- ___destroy_helper_block_e8_32r40w
- ___destroy_helper_block_e8_32s40s48s56w
- _objc_msgSend$_assertRunningInCorrectQueue
- _objc_msgSend$_disconnectClient:
- _objc_msgSend$_shutdownSessionsWithServiceType:
- _objc_msgSend$allValues
- _objc_msgSend$allowsMultipleClientsForServiceType:
- _objc_msgSend$anonymousListener
- _objc_msgSend$bootstrapServiceWithType:clientConnection:completionHandler:
- _objc_msgSend$bootstrapSessionServiceType:clientID:clientConnection:completionHandler:
- _objc_msgSend$clientID
- _objc_msgSend$createStash:mode:manifest:
- _objc_msgSend$currentConnection
- _objc_msgSend$doesNotRecognizeSelector:
- _objc_msgSend$endpoint
- _objc_msgSend$errorWithCode:
- _objc_msgSend$exportedInterface
- _objc_msgSend$exportedObject
- _objc_msgSend$failedAttemptsForUserID:
- _objc_msgSend$initWithReceiver:
- _objc_msgSend$initWithService:serviceType:client:
- _objc_msgSend$interruptionHandler
- _objc_msgSend$isPasscodeSetWithError:
- _objc_msgSend$maxUnlockAttemptsForUserID:
- _objc_msgSend$nonHiddenDeviceOwners
- _objc_msgSend$numberWithUnsignedInteger:
- _objc_msgSend$objectAtIndexedSubscript:
- _objc_msgSend$queue
- _objc_msgSend$service
- _objc_msgSend$serviceID
- _objc_msgSend$serviceType
- _objc_msgSend$sessionID
- _objc_msgSend$setDelegate:
- _objc_msgSend$setExportedInterface:
- _objc_msgSend$setExportedObject:
- _objc_msgSend$setManager:
- _objc_msgSend$setWithObject:
- _objc_msgSend$shutdownSessionsWithMatchingID:
- _objc_msgSend$unsignedIntegerValue
- _objc_retainAutoreleaseReturnValue

```
