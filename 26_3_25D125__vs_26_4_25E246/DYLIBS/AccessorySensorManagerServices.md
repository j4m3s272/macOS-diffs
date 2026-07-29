## AccessorySensorManagerServices

> `/System/Library/PrivateFrameworks/AccessorySensorManagerServices.framework/Versions/A/AccessorySensorManagerServices`

```diff

-10.12.3.0.0
-  __TEXT.__text: 0x14e8
-  __TEXT.__auth_stubs: 0x190
-  __TEXT.__objc_methlist: 0x1c4
+11.28.0.0.0
+  __TEXT.__text: 0x3b24
+  __TEXT.__auth_stubs: 0x1b0
+  __TEXT.__objc_methlist: 0x46c
   __TEXT.__const: 0x60
-  __TEXT.__cstring: 0x4be
-  __TEXT.__unwind_info: 0x100
-  __TEXT.__objc_classname: 0x88
-  __TEXT.__objc_methname: 0x3e5
-  __TEXT.__objc_methtype: 0x1b8
-  __TEXT.__objc_stubs: 0x2a0
-  __DATA_CONST.__got: 0x28
-  __DATA_CONST.__const: 0x28
-  __DATA_CONST.__objc_classlist: 0x10
+  __TEXT.__gcc_except_tab: 0x58
+  __TEXT.__cstring: 0x124e
+  __TEXT.__unwind_info: 0x220
+  __TEXT.__objc_classname: 0xcb
+  __TEXT.__objc_methname: 0xa60
+  __TEXT.__objc_methtype: 0x303
+  __TEXT.__objc_stubs: 0x4c0
+  __DATA_CONST.__got: 0x40
+  __DATA_CONST.__const: 0x58
+  __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x110
+  __DATA_CONST.__objc_selrefs: 0x210
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x8
-  __AUTH_CONST.__auth_got: 0xd0
-  __AUTH_CONST.__const: 0x120
+  __DATA_CONST.__objc_superrefs: 0x10
+  __AUTH_CONST.__auth_got: 0xe8
+  __AUTH_CONST.__const: 0x260
   __AUTH_CONST.__cfstring: 0x60
-  __AUTH_CONST.__objc_const: 0x3b0
-  __AUTH.__objc_data: 0xa0
-  __DATA.__objc_ivar: 0x1c
-  __DATA.__data: 0x1f0
-  __DATA.__bss: 0x30
+  __AUTH_CONST.__objc_const: 0xa70
+  __DATA.__objc_ivar: 0x44
+  __DATA.__data: 0x260
+  __DATA.__bss: 0x20
+  __DATA_DIRTY.__objc_data: 0x140
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
+  - /System/Library/PrivateFrameworks/AccessorySensorManagerDefines_Private.framework/Versions/A/AccessorySensorManagerDefines_Private
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0EA22B4A-6298-3CFF-9E80-65C9E6764BD5
-  Functions: 63
-  Symbols:   189
+  UUID: 8F909949-46C0-3206-9601-5DE90F4CE447
+  Functions: 163
+  Symbols:   367
   CStrings:  0
 
Symbols:
+ +[ASMInertialOdometryServices supportsSecureCoding]
+ +[ASMPeripheralInertialOdometryConfig supportsSecureCoding]
+ -[ASMInertialOdometryServices .cxx_destruct]
+ -[ASMInertialOdometryServices _clearInertialOdometryAvailabilityMap]
+ -[ASMInertialOdometryServices _ensureXPCStarted]
+ -[ASMInertialOdometryServices _ensureXPCStarted].cold.1
+ -[ASMInertialOdometryServices _interrupted]
+ -[ASMInertialOdometryServices _interrupted].cold.1
+ -[ASMInertialOdometryServices _invalidated]
+ -[ASMInertialOdometryServices _invalidated].cold.1
+ -[ASMInertialOdometryServices _invalidated].cold.2
+ -[ASMInertialOdometryServices _recordInertialOdometryAvailability:forPeripheral:]
+ -[ASMInertialOdometryServices clientID]
+ -[ASMInertialOdometryServices description]
+ -[ASMInertialOdometryServices dispatchQueue]
+ -[ASMInertialOdometryServices encodeWithCoder:]
+ -[ASMInertialOdometryServices inertialOdometryAvailabilityChanged:forPeripheral:]
+ -[ASMInertialOdometryServices inertialOdometryAvailabilityHandler]
+ -[ASMInertialOdometryServices inertialOdometryDataReceived:]
+ -[ASMInertialOdometryServices inertialOdometryDataReceivedHandler]
+ -[ASMInertialOdometryServices initWithCoder:]
+ -[ASMInertialOdometryServices init]
+ -[ASMInertialOdometryServices interruptionHandler]
+ -[ASMInertialOdometryServices invalidate]
+ -[ASMInertialOdometryServices invalidationHandler]
+ -[ASMInertialOdometryServices isInertialOdometryAvailableForPeripheral:]
+ -[ASMInertialOdometryServices isSystemContext]
+ -[ASMInertialOdometryServices isSystemContext].cold.1
+ -[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithBtAddress:config:completion:]
+ -[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithIdentifier:config:completion:]
+ -[ASMInertialOdometryServices setClientID:]
+ -[ASMInertialOdometryServices setDispatchQueue:]
+ -[ASMInertialOdometryServices setInertialOdometryAvailabilityHandler:]
+ -[ASMInertialOdometryServices setInertialOdometryDataReceivedHandler:]
+ -[ASMInertialOdometryServices setInterruptionHandler:]
+ -[ASMInertialOdometryServices setInvalidationHandler:]
+ -[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithBtAddress:]
+ -[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithIdentifier:]
+ -[ASMInertialOdometryServices subscribeToInertialOdometryData]
+ -[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithBtAddress:]
+ -[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithIdentifier:]
+ -[ASMInertialOdometryServices unsubscribeFromInertialOdometryData]
+ -[ASMPeripheralConfig copyWithZone:]
+ -[ASMPeripheralInertialOdometryConfig description]
+ -[ASMPeripheralInertialOdometryConfig encodeWithCoder:]
+ -[ASMPeripheralInertialOdometryConfig initWithCoder:]
+ GCC_except_table34
+ GCC_except_table35
+ GCC_except_table36
+ OBJC_IVAR_$_ASMInertialOdometryServices._clientID
+ OBJC_IVAR_$_ASMInertialOdometryServices._dispatchQueue
+ OBJC_IVAR_$_ASMInertialOdometryServices._inertialOdometryAvailabilityHandler
+ OBJC_IVAR_$_ASMInertialOdometryServices._inertialOdometryAvailabilityMap
+ OBJC_IVAR_$_ASMInertialOdometryServices._inertialOdometryDataReceivedHandler
+ OBJC_IVAR_$_ASMInertialOdometryServices._interruptionHandler
+ OBJC_IVAR_$_ASMInertialOdometryServices._invalidateCalled
+ OBJC_IVAR_$_ASMInertialOdometryServices._invalidateDone
+ OBJC_IVAR_$_ASMInertialOdometryServices._invalidationHandler
+ OBJC_IVAR_$_ASMInertialOdometryServices._xpcCnx
+ _OBJC_CLASS_$_ASMInertialOdometryServices
+ _OBJC_CLASS_$_ASMPeripheralInertialOdometryConfig
+ _OBJC_CLASS_$_NSMutableDictionary
+ _OBJC_CLASS_$_NSNumber
+ _OBJC_METACLASS_$_ASMInertialOdometryServices
+ _OBJC_METACLASS_$_ASMPeripheralInertialOdometryConfig
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ __41-[ASMInertialOdometryServices invalidate]_block_invoke.cold.1
+ __48-[ASMInertialOdometryServices _ensureXPCStarted]_block_invoke.14
+ __49-[ASMPeripheralControlServices _ensureXPCStarted]_block_invoke.14
+ __60-[ASMInertialOdometryServices inertialOdometryDataReceived:]_block_invoke.cold.1
+ __62-[ASMInertialOdometryServices subscribeToInertialOdometryData]_block_invoke.cold.1
+ __62-[ASMInertialOdometryServices subscribeToInertialOdometryData]_block_invoke.cold.2
+ __62-[ASMInertialOdometryServices subscribeToInertialOdometryData]_block_invoke.cold.3
+ __62-[ASMInertialOdometryServices subscribeToInertialOdometryData]_block_invoke_2.cold.1
+ __66-[ASMInertialOdometryServices unsubscribeFromInertialOdometryData]_block_invoke.cold.1
+ __66-[ASMInertialOdometryServices unsubscribeFromInertialOdometryData]_block_invoke.cold.2
+ __66-[ASMInertialOdometryServices unsubscribeFromInertialOdometryData]_block_invoke.cold.3
+ __66-[ASMInertialOdometryServices unsubscribeFromInertialOdometryData]_block_invoke_2.cold.1
+ __90-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke.cold.1
+ __90-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke.cold.2
+ __90-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke.cold.3
+ __90-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke_2.cold.1
+ __91-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke.cold.1
+ __91-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke.cold.2
+ __91-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke.cold.3
+ __91-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke_2.cold.1
+ __94-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke.cold.1
+ __94-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke.cold.2
+ __94-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke.cold.3
+ __94-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke_2.cold.1
+ __95-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithBtAddress:config:completion:]_block_invoke.cold.1
+ __95-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithBtAddress:config:completion:]_block_invoke.cold.2
+ __95-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithBtAddress:config:completion:]_block_invoke.cold.3
+ __95-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithBtAddress:config:completion:]_block_invoke_2.cold.1
+ __95-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke.cold.1
+ __95-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke.cold.2
+ __95-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke.cold.3
+ __95-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke_2.cold.1
+ __96-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithIdentifier:config:completion:]_block_invoke.cold.1
+ __96-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithIdentifier:config:completion:]_block_invoke.cold.2
+ __96-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithIdentifier:config:completion:]_block_invoke.cold.3
+ __96-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithIdentifier:config:completion:]_block_invoke_2.cold.1
+ __OBJC_$_CLASS_METHODS_ASMInertialOdometryServices
+ __OBJC_$_CLASS_METHODS_ASMPeripheralInertialOdometryConfig
+ __OBJC_$_CLASS_PROP_LIST_ASMInertialOdometryServices
+ __OBJC_$_CLASS_PROP_LIST_ASMPeripheralInertialOdometryConfig
+ __OBJC_$_INSTANCE_METHODS_ASMInertialOdometryServices
+ __OBJC_$_INSTANCE_METHODS_ASMPeripheralInertialOdometryConfig
+ __OBJC_$_INSTANCE_VARIABLES_ASMInertialOdometryServices
+ __OBJC_$_PROP_LIST_ASMInertialOdometryServices
+ __OBJC_CLASS_PROTOCOLS_$_ASMInertialOdometryServices
+ __OBJC_CLASS_PROTOCOLS_$_ASMPeripheralInertialOdometryConfig
+ __OBJC_CLASS_RO_$_ASMInertialOdometryServices
+ __OBJC_CLASS_RO_$_ASMPeripheralInertialOdometryConfig
+ __OBJC_METACLASS_RO_$_ASMInertialOdometryServices
+ __OBJC_METACLASS_RO_$_ASMPeripheralInertialOdometryConfig
+ __Unwind_Resume
+ ___41-[ASMInertialOdometryServices invalidate]_block_invoke
+ ___46-[ASMInertialOdometryServices isSystemContext]_block_invoke
+ ___48-[ASMInertialOdometryServices _ensureXPCStarted]_block_invoke
+ ___60-[ASMInertialOdometryServices inertialOdometryDataReceived:]_block_invoke
+ ___62-[ASMInertialOdometryServices subscribeToInertialOdometryData]_block_invoke
+ ___62-[ASMInertialOdometryServices subscribeToInertialOdometryData]_block_invoke_2
+ ___66-[ASMInertialOdometryServices unsubscribeFromInertialOdometryData]_block_invoke
+ ___66-[ASMInertialOdometryServices unsubscribeFromInertialOdometryData]_block_invoke_2
+ ___81-[ASMInertialOdometryServices inertialOdometryAvailabilityChanged:forPeripheral:]_block_invoke
+ ___90-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke
+ ___90-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke_2
+ ___91-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke
+ ___91-[ASMInertialOdometryServices subscribeToInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke_2
+ ___94-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke
+ ___94-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithBtAddress:]_block_invoke_2
+ ___95-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithBtAddress:config:completion:]_block_invoke
+ ___95-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithBtAddress:config:completion:]_block_invoke_2
+ ___95-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke
+ ___95-[ASMInertialOdometryServices unsubscribeFromInertialOdometryAvailabilityChangeWithIdentifier:]_block_invoke_2
+ ___96-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithIdentifier:config:completion:]_block_invoke
+ ___96-[ASMInertialOdometryServices modifyPeripheralInertialOdometryWithIdentifier:config:completion:]_block_invoke_2
+ ___block_descriptor_32_e17_v16?0"NSError"8l
+ ___block_descriptor_48_e8_32s40s_e5_v8?0l
+ ___block_descriptor_49_e8_32s40s_e5_v8?0l
+ ___copy_helper_block_e8_32s40s
+ ___destroy_helper_block_e8_32s40s
+ ___objc_personality_v0
+ __block_literal_global.54
+ __block_literal_global.59
+ __block_literal_global.63
+ __block_literal_global.70
+ __block_literal_global.75
+ __block_literal_global.79
+ __block_literal_global.83
+ __block_literal_global.85
+ _gLogCategory_ASMInertialOdometryServices
+ _objc_alloc_init
+ _objc_msgSend$_clearInertialOdometryAvailabilityMap
+ _objc_msgSend$_recordInertialOdometryAvailability:forPeripheral:
+ _objc_msgSend$allocWithZone:
+ _objc_msgSend$intValue
+ _objc_msgSend$isInertialOdometryAvailableForPeripheral:
+ _objc_msgSend$modifyInertialOdometryWithBtAddress:configuration:btAddress:completion:
+ _objc_msgSend$modifyInertialOdometryWithIdentifier:configuration:identifier:completion:
+ _objc_msgSend$numberWithChar:
+ _objc_msgSend$objectForKeyedSubscript:
+ _objc_msgSend$removeAllObjects
+ _objc_msgSend$setObject:forKeyedSubscript:
+ _objc_msgSend$subscribeToInertialOdometryAvailabilityChangeWithBtAddress:forPeripheral:
+ _objc_msgSend$subscribeToInertialOdometryAvailabilityChangeWithIdentifier:forPeripheral:
+ _objc_msgSend$subscribeToInertialOdometryData:
+ _objc_msgSend$unsubscribeFromInertialOdometryAvailabilityChangeWithBtAddress:forPeripheral:
+ _objc_msgSend$unsubscribeFromInertialOdometryAvailabilityChangeWithIdentifier:forPeripheral:
+ _objc_msgSend$unsubscribeFromInertialOdometryData:
+ _objc_sync_enter
+ _objc_sync_exit
- ASMXPCGetNextClientID.cold.1
- ASMXPCGetNextClientID.sNext
- ASMXPCGetNextClientID.sOnce
- ASMXPCGetNextConnectionID.cold.1
- ASMXPCGetNextConnectionID.sNext
- ASMXPCGetNextConnectionID.sOnce
- _ASMErrorDomain
- _ASMErrorF
- _ASMXPCGetNextConnectionID
- _NSErrorV
- _RandomBytes
- __49-[ASMPeripheralControlServices _ensureXPCStarted]_block_invoke.8
- ___ASMXPCGetNextClientID_block_invoke
- ___ASMXPCGetNextConnectionID_block_invoke
- __block_literal_global.3
- _objc_retainAutoreleaseReturnValue

```
