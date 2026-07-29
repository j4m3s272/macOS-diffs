## APTransport

> `/System/Library/PrivateFrameworks/APTransport.framework/Versions/A/APTransport`

```diff

-935.7.1.0.0
-  __TEXT.__text: 0x839a0
-  __TEXT.__auth_stubs: 0x2db0
-  __TEXT.__objc_methlist: 0x116c
-  __TEXT.__cstring: 0x2192f
-  __TEXT.__const: 0x328
-  __TEXT.__gcc_except_tab: 0x558
+940.23.1.0.0
+  __TEXT.__text: 0x814d4
+  __TEXT.__auth_stubs: 0x2dd0
+  __TEXT.__objc_methlist: 0x117c
+  __TEXT.__cstring: 0x21a1b
+  __TEXT.__const: 0x3d0
+  __TEXT.__gcc_except_tab: 0x544
   __TEXT.__dlopen_cstrs: 0xfe
-  __TEXT.__unwind_info: 0x1f60
+  __TEXT.__unwind_info: 0x1f80
   __TEXT.__objc_classname: 0x174
-  __TEXT.__objc_methname: 0x3c37
-  __TEXT.__objc_methtype: 0xa80
-  __TEXT.__objc_stubs: 0x3460
+  __TEXT.__objc_methname: 0x3c23
+  __TEXT.__objc_methtype: 0xa91
+  __TEXT.__objc_stubs: 0x3400
   __DATA_CONST.__got: 0x360
-  __DATA_CONST.__const: 0x18a0
+  __DATA_CONST.__const: 0x18a8
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1048
+  __DATA_CONST.__objc_selrefs: 0x1038
   __DATA_CONST.__objc_superrefs: 0x40
   __DATA_CONST.__objc_arraydata: 0x28
-  __AUTH_CONST.__auth_got: 0x16e8
-  __AUTH_CONST.__const: 0x3230
-  __AUTH_CONST.__cfstring: 0x50e0
+  __AUTH_CONST.__auth_got: 0x16f8
+  __AUTH_CONST.__const: 0x3200
+  __AUTH_CONST.__cfstring: 0x5140
   __AUTH_CONST.__objc_const: 0x1918
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH.__objc_data: 0x140
   __AUTH.__data: 0x278
   __DATA.__objc_ivar: 0x158
-  __DATA.__data: 0xc10
+  __DATA.__data: 0xdd0
   __DATA.__bss: 0xd0
   __DATA_DIRTY.__objc_data: 0x190
   __DATA_DIRTY.__data: 0x930

   - /usr/lib/libIOReport.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 63F3A363-B0CA-3E76-B39A-4A2598747A1C
-  Functions: 3621
-  Symbols:   6000
+  UUID: E8F4B7C3-CDC8-36FA-8A22-599951C14BCD
+  Functions: 3892
+  Symbols:   6273
   CStrings:  0
 
Symbols:
+ -[APBonjourCacheManager _updateDeviceMap:deviceIdentifier:deviceAdded:]
+ OBJC_IVAR_$_APBonjourCacheManager._p2pDeviceMap
+ _CFDictionaryGetValueIfPresent
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_30
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _OUTLINED_FUNCTION_36
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_40
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_42
+ _OUTLINED_FUNCTION_43
+ _OUTLINED_FUNCTION_44
+ _OUTLINED_FUNCTION_45
+ _OUTLINED_FUNCTION_46
+ _OUTLINED_FUNCTION_47
+ _OUTLINED_FUNCTION_48
+ _OUTLINED_FUNCTION_49
+ _OUTLINED_FUNCTION_50
+ _OUTLINED_FUNCTION_51
+ _OUTLINED_FUNCTION_52
+ _OUTLINED_FUNCTION_53
+ _OUTLINED_FUNCTION_54
+ _OUTLINED_FUNCTION_55
+ _OUTLINED_FUNCTION_56
+ _OUTLINED_FUNCTION_57
+ _OUTLINED_FUNCTION_58
+ __41-[APBonjourCacheManager _recheckDevices:]_block_invoke.119
+ ___block_descriptor_88_e8_32o40o48o56r_e5_v8?0l
+ __block_descriptor_tmp.10
+ __block_descriptor_tmp.13
+ __block_descriptor_tmp.19
+ _browser_removeDeviceIfNoServicesRemain
+ _gLogCategory_AsyncCnxBTLE
+ _gLogCategory_AsyncCnxQueryManager
+ _gLogCategory_HTTPClientBTLE
+ _gLogCategory_HTTPClientQueryManager
+ _objc_msgSend$_updateDeviceMap:deviceIdentifier:deviceAdded:
+ _usleep
+ browser_removeDeviceIfNoServicesRemain.cold.1
+ browser_removeDeviceIfNoServicesRemain.cold.2
+ browser_removeDeviceIfNoServicesRemain.cold.3
+ browser_removeDeviceIfNoServicesRemain.cold.4
+ browser_removeDeviceIfNoServicesRemain.cold.5
+ browser_setModeInternal.cold.38
+ tcpunbuf_requestAndSendData.cold.5
+ tcpunbuf_requestAndSendData.cold.6
- APTPackageMusicDataCreateWithBBuf.cold.6
- APTransportPackageTCPCreateWithBBuf.cold.6
- OBJC_IVAR_$_APBonjourCacheManager._removedItems
- _APAdvertiserInfoAddAirPlayData.cold.4
- __APTNANDataSessionGenerateDiversifiedPIN
- ____APTNANDataSessionGenerateDiversifiedPIN_block_invoke
- ___block_descriptor_64_e8_32o40r48r_e21_v24?0q8"NSString"16l
- ___block_descriptor_80_e8_32o40o48o56r_e5_v8?0l
- __block_descriptor_tmp.6
- __block_descriptor_tmp.9
- __stream_handleEventFromSendConnection_block_invoke.cold.3
- _objc_msgSend$data
- _objc_msgSend$generateDiversifiedPINWithCompletionHandler:
- _objc_msgSend$handledPairingRequest
- _objc_msgSend$localDataAddress
- session_createStreamName.cold.3
- session_createStreamWithIDInternal.cold.11
- streamAggregate_copyFormattedAsyncPackageForBBuf.cold.4
- stream_copyFormattedAsyncPackageForBBuf.cold.5
- udpconnection_createUDPParameters.cold.11
- udpconnection_handleNWConnectionStateChange.cold.7

```
