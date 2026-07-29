## IOAccessoryManager

> `/System/Library/CoreAccessories/PlugIns/Transports/IOAccessoryManager.transport/Contents/MacOS/IOAccessoryManager`

```diff

-1139.80.4.0.0
-  __TEXT.__text: 0x4e294
-  __TEXT.__auth_stubs: 0xfb0
-  __TEXT.__objc_stubs: 0x4800
-  __TEXT.__objc_methlist: 0x26e8
+1147.100.17.0.0
+  __TEXT.__text: 0x4c4fc
+  __TEXT.__auth_stubs: 0xfa0
+  __TEXT.__objc_stubs: 0x48a0
+  __TEXT.__objc_methlist: 0x2708
   __TEXT.__const: 0x284
-  __TEXT.__cstring: 0x32a8
+  __TEXT.__cstring: 0x32b4
   __TEXT.__oslogstring: 0xae16
   __TEXT.__objc_classname: 0x410
-  __TEXT.__objc_methname: 0x7289
+  __TEXT.__objc_methname: 0x7307
   __TEXT.__objc_methtype: 0xec9
-  __TEXT.__gcc_except_tab: 0x868
+  __TEXT.__gcc_except_tab: 0x7ec
   __TEXT.__ustring: 0x146
-  __TEXT.__unwind_info: 0x910
-  __DATA_CONST.__auth_got: 0x7e8
-  __DATA_CONST.__got: 0x328
-  __DATA_CONST.__const: 0xf08
+  __TEXT.__unwind_info: 0xab0
+  __DATA_CONST.__auth_got: 0x7e0
+  __DATA_CONST.__got: 0x330
+  __DATA_CONST.__const: 0xf28
   __DATA_CONST.__cfstring: 0x2ce0
   __DATA_CONST.__objc_classlist: 0x88
   __DATA_CONST.__objc_protolist: 0x80

   __DATA_CONST.__objc_superrefs: 0x78
   __DATA_CONST.__objc_arraydata: 0xe8
   __DATA_CONST.__objc_arrayobj: 0x30
-  __DATA_CONST.__objc_intobj: 0x30
+  __DATA_CONST.__objc_intobj: 0x60
   __DATA_CONST.__objc_dictobj: 0x50
-  __DATA.__objc_const: 0x40b8
-  __DATA.__objc_selrefs: 0x17c8
-  __DATA.__objc_ivar: 0x3b0
+  __DATA.__objc_const: 0x40e8
+  __DATA.__objc_selrefs: 0x17e0
+  __DATA.__objc_ivar: 0x3b4
   __DATA.__objc_data: 0x550
   __DATA.__data: 0x6c4
-  __DATA.__bss: 0x110
+  __DATA.__bss: 0x120
   __DATA.__common: 0x1c
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsysdiagnose.dylib
-  UUID: 84273EFE-7565-30F8-8FC3-1D88CC64C3E5
-  Functions: 1247
-  Symbols:   8996
+  UUID: B269FA07-489D-3435-A7D9-3D975ADDF937
+  Functions: 1281
+  Symbols:   9194
   CStrings:  0
 
Symbols:
+ -[ACCTransportIOAccessoryManager registeredForHIDDevice]
+ -[ACCTransportIOAccessoryManager setRegisteredForHIDDevice:]
+ -[ACCTransportIOAccessorySharedManager _shouldAllowDeviceSettings:]
+ -[ACCTransportIOAccessorySharedManager _shouldAllowDeviceSettings:].cold.1
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCSettingsState.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCSysdiagnose.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTapToRadar.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryAuthCP.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryBase.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryConfigStream.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryEA.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryListener.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryManager.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryManagerNotifications.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryOOBPairing.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryPort.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessorySharedManager.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryUserNotification.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportPluginIOAccessoryManager.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCUserDefaults.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCUserNotification.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCUserNotificationManager.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCUserNotifications.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/BootArgs.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/WeakLinker.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/acc_analytics_utilities.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/acc_platform_system_info.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/acc_policies.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/acc_restricted_mode.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/logging_IOAccessoryManager_transport.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/logging_signposts.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/logging_wrapper.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/system_info.o
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Sources/CoreAccessories/Apple/Accessory_Frameworks/CoreAccessories/
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Sources/CoreAccessories/Apple/Transport_Plugins/IOAccessoryManager/
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Sources/CoreAccessories/Apple/accessoryd/Platform_Implementations/
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Sources/CoreAccessories/Common/Common_C/
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Sources/CoreAccessories/Common/Common_CF/
+ /AppleInternal/Library/BuildRoots/4~CLdfugCrSVksfwTOehNaXtLhPxvZj6TI58L5rWM/Library/Caches/com.apple.xbs/TemporaryDirectory.is1TiO/Sources/CoreAccessories/Common/Common_ObjC/
+ GCC_except_table116
+ GCC_except_table120
+ OBJC_IVAR_$_ACCTransportIOAccessoryManager._registeredForHIDDevice
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ __72-[ACCTransportIOAccessorySharedManager IOAccessoryAuthCPServiceArrived:]_block_invoke.150
+ __72-[ACCTransportIOAccessorySharedManager IOAccessoryAuthCPServiceArrived:]_block_invoke.151
+ __75-[ACCTransportIOAccessorySharedManager IOAccessoryAuthCPServiceTerminated:]_block_invoke.158
+ __75-[ACCTransportIOAccessorySharedManager IOAccessoryAuthCPServiceTerminated:]_block_invoke.158.cold.1
+ __89-[ACCTransportIOAccessorySharedManager IOAccessoryOOBPairingDataFinishedForEndpointUUID:]_block_invoke.179
+ ___67-[ACCTransportIOAccessorySharedManager _shouldAllowDeviceSettings:]_block_invoke
+ __block_literal_global.124
+ _kACCProperties_Endpoint_RegistryEntryID
+ _objc_msgSend$_shouldAllowDeviceSettings:
+ _objc_msgSend$idbusHIDDeviceIterator
+ _objc_msgSend$registeredForHIDDevice
+ _objc_msgSend$setIdbusHIDDeviceIterator:
+ _objc_msgSend$setRegisteredForHIDDevice:
+ _shouldAllowDeviceSettings:.allowedAccessories
+ _shouldAllowDeviceSettings:.onceToken
- -[ACCTransportIOAccessoryAuthCP _fdrCertCheck].cold.13
- -[ACCTransportIOAccessoryAuthCP _fdrCertCheck].cold.14
- -[ACCTransportIOAccessoryAuthCP _fdrCertCheck].cold.15
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCSettingsState.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCSysdiagnose.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTapToRadar.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryAuthCP.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryBase.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryConfigStream.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryEA.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryListener.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryManager.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryManagerNotifications.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryOOBPairing.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryPort.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessorySharedManager.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportIOAccessoryUserNotification.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCTransportPluginIOAccessoryManager.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCUserDefaults.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCUserNotification.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCUserNotificationManager.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/ACCUserNotifications.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/BootArgs.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/WeakLinker.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/acc_analytics_utilities.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/acc_platform_system_info.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/acc_policies.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/acc_restricted_mode.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/logging_IOAccessoryManager_transport.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/logging_signposts.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/logging_wrapper.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAccessoryManager.build/Objects-normal/arm64e/system_info.o
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Sources/CoreAccessories/Apple/Accessory_Frameworks/CoreAccessories/
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Sources/CoreAccessories/Apple/Transport_Plugins/IOAccessoryManager/
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Sources/CoreAccessories/Apple/accessoryd/Platform_Implementations/
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Sources/CoreAccessories/Common/Common_C/
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Sources/CoreAccessories/Common/Common_CF/
- /AppleInternal/Library/BuildRoots/4~CHzhugBv00WZ9iyePKDRIUaBhGYQA2eXwXt9WUY/Library/Caches/com.apple.xbs/Sources/CoreAccessories/Common/Common_ObjC/
- GCC_except_table114
- GCC_except_table118
- __72-[ACCTransportIOAccessorySharedManager IOAccessoryAuthCPServiceArrived:]_block_invoke.145
- __72-[ACCTransportIOAccessorySharedManager IOAccessoryAuthCPServiceArrived:]_block_invoke.146
- __75-[ACCTransportIOAccessorySharedManager IOAccessoryAuthCPServiceTerminated:]_block_invoke.153
- __75-[ACCTransportIOAccessorySharedManager IOAccessoryAuthCPServiceTerminated:]_block_invoke.153.cold.1
- __89-[ACCTransportIOAccessorySharedManager IOAccessoryOOBPairingDataFinishedForEndpointUUID:]_block_invoke.174
- _objc_retainAutoreleaseReturnValue

```
