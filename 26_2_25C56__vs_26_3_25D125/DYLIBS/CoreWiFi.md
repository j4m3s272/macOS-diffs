## CoreWiFi

> `/System/Library/PrivateFrameworks/CoreWiFi.framework/Versions/A/CoreWiFi`

```diff

-983.6.0.0.0
-  __TEXT.__text: 0x38df3c
+990.7.0.0.0
+  __TEXT.__text: 0x390048
   __TEXT.__auth_stubs: 0x1bc0
-  __TEXT.__objc_methlist: 0x10208
+  __TEXT.__objc_methlist: 0x10238
   __TEXT.__const: 0x37a0
-  __TEXT.__oslogstring: 0x1960c
-  __TEXT.__cstring: 0x224d0
-  __TEXT.__gcc_except_tab: 0x12284
+  __TEXT.__oslogstring: 0x19b03
+  __TEXT.__cstring: 0x249c0
+  __TEXT.__gcc_except_tab: 0x12300
   __TEXT.__dlopen_cstrs: 0x86a
   __TEXT.__ustring: 0x4
   __TEXT.__swift5_typeref: 0x8eb

   __TEXT.__swift5_proto: 0x284
   __TEXT.__swift5_types: 0xb0
   __TEXT.__swift5_builtin: 0x14
-  __TEXT.__unwind_info: 0x3790
+  __TEXT.__unwind_info: 0x3798
   __TEXT.__eh_frame: 0x520
   __TEXT.__objc_classname: 0xefb
-  __TEXT.__objc_methname: 0x2610f
+  __TEXT.__objc_methname: 0x261e6
   __TEXT.__objc_methtype: 0x3782
-  __TEXT.__objc_stubs: 0x1af80
+  __TEXT.__objc_stubs: 0x1b000
   __DATA_CONST.__got: 0x958
   __DATA_CONST.__const: 0xf18
   __DATA_CONST.__objc_classlist: 0x398
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7ec8
+  __DATA_CONST.__objc_selrefs: 0x7ee8
   __DATA_CONST.__objc_protorefs: 0x88
   __DATA_CONST.__objc_superrefs: 0x328
-  __DATA_CONST.__objc_arraydata: 0x1780
+  __DATA_CONST.__objc_arraydata: 0x1c30
   __AUTH_CONST.__auth_got: 0xdf0
   __AUTH_CONST.__auth_ptr: 0x310
-  __AUTH_CONST.__const: 0x6a60
-  __AUTH_CONST.__cfstring: 0x17660
-  __AUTH_CONST.__objc_const: 0x14fc0
+  __AUTH_CONST.__const: 0x6a30
+  __AUTH_CONST.__cfstring: 0x18a60
+  __AUTH_CONST.__objc_const: 0x15020
   __AUTH_CONST.__objc_intobj: 0x37e0
   __AUTH_CONST.__objc_arrayobj: 0x480
   __AUTH_CONST.__objc_dictobj: 0x230
   __AUTH.__objc_data: 0xdb8
   __AUTH.__data: 0x330
-  __DATA.__objc_ivar: 0x1250
+  __DATA.__objc_ivar: 0x1258
   __DATA.__data: 0x13e8
   __DATA.__bss: 0x5808
   __DATA_DIRTY.__objc_data: 0x1568

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 67779CE3-D626-37AA-B082-B0EDB25F6FC5
-  Functions: 8185
-  Symbols:   17552
+  UUID: 95033076-93B0-3EF4-98CD-67321A17A916
+  Functions: 8192
+  Symbols:   17564
   CStrings:  0
 
Symbols:
+ -[CWFWiFiNetworkSharingManager __didCompleteAskToShareScan]
+ -[CWFWiFiNetworkSharingManager setWaitingForAuthorizationUI:]
+ -[CWFWiFiNetworkSharingManager setWaitingForUpdatedAuthLevel:]
+ -[CWFWiFiNetworkSharingManager waitingForAuthorizationUI]
+ -[CWFWiFiNetworkSharingManager waitingForUpdatedAuthLevel]
+ GCC_except_table129
+ GCC_except_table306
+ GCC_except_table372
+ GCC_except_table374
+ GCC_except_table502
+ GCC_except_table567
+ OBJC_IVAR_$_CWFWiFiNetworkSharingManager._waitingForAuthorizationUI
+ OBJC_IVAR_$_CWFWiFiNetworkSharingManager._waitingForUpdatedAuthLevel
+ __101-[CWFWiFiNetworkSharingManager __presentAskToShareUserNotificationForClientID:network:accessoryName:]_block_invoke.73
+ __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.61
+ __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.62
+ __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.67
+ __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.68
+ __59-[CWFWiFiNetworkSharingManager __didCompleteAskToShareScan]_block_invoke.60
+ __76-[CWFWiFiNetworkSharingManager __completeAskToShareFromAppWithError:status:]_block_invoke.33
+ __76-[CWFWiFiNetworkSharingManager __presentAskToShareProxCardForAccessoryName:]_block_invoke.69
+ __78-[CWFWiFiNetworkSharingManager __sendNetworkListUpdateEventForClientID:force:]_block_invoke.21
+ __79-[CWFWiFiNetworkSharingManager __presentAuthorizationProxCardForAccessoryName:]_block_invoke.89
+ __79-[CWFWiFiNetworkSharingManager __presentAuthorizationProxCardForAccessoryName:]_block_invoke.90
+ ___59-[CWFWiFiNetworkSharingManager __didCompleteAskToShareScan]_block_invoke
+ ___block_descriptor_56_e8_32s40s_e29_v24?0"NSError"8"NSArray"16l
+ ___os_log_helper_16_2_3_8_66_4_0_4_0
+ ___os_log_helper_16_2_4_8_32_8_64_4_0_8_64
+ ___os_log_helper_16_2_6_8_32_4_0_8_64_4_0_8_64_4_0
+ ___os_log_helper_16_2_7_8_32_8_64_8_64_8_64_8_64_4_0_8_64
+ __block_literal_global.103
+ __block_literal_global.106
+ __block_literal_global.111
+ __block_literal_global.116
+ __block_literal_global.119
+ _objc_msgSend$__didCompleteAskToShareScan
+ _objc_msgSend$setWaitingForAuthorizationUI:
+ _objc_msgSend$setWaitingForUpdatedAuthLevel:
+ _objc_msgSend$waitingForAuthorizationUI
+ _objc_msgSend$waitingForUpdatedAuthLevel
- -[CWFWiFiNetworkSharingManager __activateDeviceAccessSessionWithCompletion:]
- GCC_except_table122
- GCC_except_table364
- GCC_except_table369
- GCC_except_table371
- GCC_except_table500
- GCC_except_table67
- GCC_except_table95
- __101-[CWFWiFiNetworkSharingManager __presentAskToShareUserNotificationForClientID:network:accessoryName:]_block_invoke.77
- __55-[CWFWiFiNetworkSharingManager activateWithCompletion:]_block_invoke.8
- __55-[CWFWiFiNetworkSharingManager activateWithCompletion:]_block_invoke.9
- __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.58
- __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.63
- __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.64
- __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.65
- __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.70
- __76-[CWFWiFiNetworkSharingManager __completeAskToShareFromAppWithError:status:]_block_invoke.35
- __76-[CWFWiFiNetworkSharingManager __presentAskToShareProxCardForAccessoryName:]_block_invoke.73
- __78-[CWFWiFiNetworkSharingManager __sendNetworkListUpdateEventForClientID:force:]_block_invoke.23
- __79-[CWFWiFiNetworkSharingManager __presentAuthorizationProxCardForAccessoryName:]_block_invoke.93
- __79-[CWFWiFiNetworkSharingManager __presentAuthorizationProxCardForAccessoryName:]_block_invoke.94
- ___block_descriptor_41_e8_32s_e5_v8?0l
- ___block_descriptor_48_e8_32s40s_e29_v24?0"NSError"8"NSArray"16l
- __block_literal_global.107
- __block_literal_global.110
- __block_literal_global.115
- __block_literal_global.120
- __block_literal_global.123
- _objc_msgSend$__activateDeviceAccessSessionWithCompletion:

```
