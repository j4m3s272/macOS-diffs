## MatterSupport

> `/System/Library/Frameworks/MatterSupport.framework/Versions/A/MatterSupport`

```diff

-1388.4.13.0.0
-  __TEXT.__text: 0x338b4
-  __TEXT.__auth_stubs: 0xef0
-  __TEXT.__objc_methlist: 0x1eb0
-  __TEXT.__const: 0x31f0
-  __TEXT.__cstring: 0x181e
-  __TEXT.__swift5_typeref: 0x979
+1418.5.15.0.0
+  __TEXT.__text: 0x3138c
+  __TEXT.__auth_stubs: 0xee0
+  __TEXT.__objc_methlist: 0x1cc0
+  __TEXT.__const: 0x3240
+  __TEXT.__swift5_typeref: 0x985
   __TEXT.__constg_swiftt: 0x74c
   __TEXT.__swift5_reflstr: 0x2ea
   __TEXT.__swift5_fieldmd: 0x78c
   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift5_assocty: 0x60
-  __TEXT.__swift5_proto: 0x2b8
+  __TEXT.__cstring: 0x1159
+  __TEXT.__swift5_proto: 0x2c0
   __TEXT.__swift5_types: 0xb8
   __TEXT.__swift5_capture: 0x254
-  __TEXT.__oslogstring: 0x22b5
+  __TEXT.__oslogstring: 0x1d44
   __TEXT.__swift_as_entry: 0x68
   __TEXT.__swift_as_ret: 0x48
-  __TEXT.__gcc_except_tab: 0x170
-  __TEXT.__unwind_info: 0x1078
-  __TEXT.__eh_frame: 0x1120
-  __TEXT.__objc_classname: 0x694
-  __TEXT.__objc_methname: 0x304f
-  __TEXT.__objc_methtype: 0xedd
-  __TEXT.__objc_stubs: 0x1ee0
-  __DATA_CONST.__got: 0x370
-  __DATA_CONST.__const: 0x150
-  __DATA_CONST.__objc_classlist: 0x120
+  __TEXT.__gcc_except_tab: 0x168
+  __TEXT.__unwind_info: 0x1018
+  __TEXT.__eh_frame: 0x1178
+  __TEXT.__objc_classname: 0x756
+  __TEXT.__objc_methname: 0x2d19
+  __TEXT.__objc_methtype: 0xe20
+  __TEXT.__objc_stubs: 0x1cc0
+  __DATA_CONST.__got: 0x368
+  __DATA_CONST.__const: 0x148
+  __DATA_CONST.__objc_classlist: 0x110
   __DATA_CONST.__objc_catlist: 0x20
-  __DATA_CONST.__objc_protolist: 0x140
+  __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9c0
+  __DATA_CONST.__objc_selrefs: 0x908
   __DATA_CONST.__objc_protorefs: 0x40
-  __DATA_CONST.__objc_superrefs: 0xe8
-  __AUTH_CONST.__auth_got: 0x788
+  __DATA_CONST.__objc_superrefs: 0xd8
+  __AUTH_CONST.__auth_got: 0x780
   __AUTH_CONST.__auth_ptr: 0x1e0
-  __AUTH_CONST.__const: 0x1c60
-  __AUTH_CONST.__cfstring: 0x13e0
-  __AUTH_CONST.__objc_const: 0x3aa8
-  __AUTH_CONST.__objc_intobj: 0x78
-  __AUTH.__objc_data: 0x9d8
+  __AUTH_CONST.__const: 0x1c10
+  __AUTH_CONST.__cfstring: 0x11e0
+  __AUTH_CONST.__objc_const: 0x3770
+  __AUTH_CONST.__objc_intobj: 0x48
+  __AUTH.__objc_data: 0x938
   __AUTH.__data: 0x358
-  __DATA.__objc_ivar: 0x158
-  __DATA.__data: 0x14e8
-  __DATA.__bss: 0x5770
+  __DATA.__objc_ivar: 0x140
+  __DATA.__data: 0x13d0
+  __DATA.__bss: 0x5860
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0x370
   __DATA_DIRTY.__bss: 0x20

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: F02FDD13-8365-3E02-8686-A580684F22AF
-  Functions: 1429
-  Symbols:   1888
+  UUID: E694B0DA-E8D5-3CDB-AC45-11ABD1C94BA3
+  Functions: 1378
+  Symbols:   1793
   CStrings:  0
 
Symbols:
+ -[MTSSystemCommissionerPairing initWithUUID:nodeID:vendorID:productID:deviceType:serialNumber:name:setupPayload:]
+ GCC_except_table343
+ GCC_except_table415
+ GCC_except_table416
+ GCC_except_table452
+ GCC_except_table453
+ GCC_except_table454
+ __block_literal_global.1731
+ __block_literal_global.2168
+ __block_literal_global.2303
+ __block_literal_global.389
+ __block_literal_global.457
+ __block_literal_global.550
+ __block_literal_global.794
+ _objc_msgSend$initWithUUID:nodeID:vendorID:productID:deviceType:serialNumber:name:setupPayload:
+ _symbolic _____Sg_ABt 13MatterSupport0A16AddDeviceRequestV0D8CriteriaO
+ logCategory._hmf_once_t13.2175
+ logCategory._hmf_once_t16
+ logCategory._hmf_once_v14.2176
+ logCategory._hmf_once_v17
+ objectdestroy.35Tm
- +[MTSNetworkCredentialManager logCategory]
- +[MTSNetworkCredentialManager threadCredentialManagementEndpoint:]
- +[MTSNetworkCredentialManager threadCredentialManagementImplicitlyEnabledForDeviceType:]
- +[MTSNetworkCredentialManager threadCredentialManagementSupportedForCommissionee:]
- +[MTSThreadNetworkCredential supportsSecureCoding]
- -[MTSNetworkCredentialManager .cxx_destruct]
- -[MTSNetworkCredentialManager dealloc]
- -[MTSNetworkCredentialManager initWithServerProxy:]
- -[MTSNetworkCredentialManager init]
- -[MTSNetworkCredentialManager retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
- -[MTSNetworkCredentialManager retrievePreferredThreadCredentialsWithCompletionHandler:]
- -[MTSNetworkCredentialManager serverProxy]
- -[MTSNetworkCredentialManager setThreadCredentialManagementEnabled:forPairingWithUUID:completionHandler:]
- -[MTSSystemCommissionerPairing initWithUUID:nodeID:vendorID:productID:deviceType:serialNumber:name:setupPayload:threadCredentialManagementEnabled:]
- -[MTSSystemCommissionerPairing threadCredentialManagementEnabled]
- -[MTSThreadNetworkCredential .cxx_destruct]
- -[MTSThreadNetworkCredential borderAgentEUI]
- -[MTSThreadNetworkCredential borderAgentID]
- -[MTSThreadNetworkCredential copyWithZone:]
- -[MTSThreadNetworkCredential dataset]
- -[MTSThreadNetworkCredential encodeWithCoder:]
- -[MTSThreadNetworkCredential hash]
- -[MTSThreadNetworkCredential initWithCoder:]
- -[MTSThreadNetworkCredential initWithDataset:borderAgentEUI:borderAgentID:]
- -[MTSThreadNetworkCredential isEqual:]
- -[MTSXPCClientProxy hasThreadCredentialsEntitlement]
- -[MTSXPCClientProxy retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
- -[MTSXPCClientProxy updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:]
- -[MTSXPCServer clientProxy:retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
- -[MTSXPCServer clientProxy:updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:]
- -[MTSXPCServer networkCredentialServer]
- -[MTSXPCServer setNetworkCredentialServer:]
- -[MTSXPCServerProxy retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
- -[MTSXPCServerProxy updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:]
- GCC_except_table374
- GCC_except_table451
- GCC_except_table489
- GCC_except_table491
- GCC_except_table492
- GCC_except_table493
- OBJC_IVAR_$_MTSNetworkCredentialManager._serverProxy
- OBJC_IVAR_$_MTSSystemCommissionerPairing._threadCredentialManagementEnabled
- OBJC_IVAR_$_MTSThreadNetworkCredential._borderAgentEUI
- OBJC_IVAR_$_MTSThreadNetworkCredential._borderAgentID
- OBJC_IVAR_$_MTSThreadNetworkCredential._dataset
- OBJC_IVAR_$_MTSXPCServer._networkCredentialServer
- _MTSXPCEntitlementNameThreadCredentials
- _OBJC_CLASS_$_MTSNetworkCredentialManager
- _OBJC_CLASS_$_MTSThreadNetworkCredential
- _OBJC_METACLASS_$_MTSNetworkCredentialManager
- _OBJC_METACLASS_$_MTSThreadNetworkCredential
- __OBJC_$_CLASS_METHODS_MTSNetworkCredentialManager
- __OBJC_$_CLASS_METHODS_MTSThreadNetworkCredential
- __OBJC_$_CLASS_PROP_LIST_MTSThreadNetworkCredential
- __OBJC_$_INSTANCE_METHODS_MTSNetworkCredentialManager
- __OBJC_$_INSTANCE_METHODS_MTSThreadNetworkCredential
- __OBJC_$_INSTANCE_VARIABLES_MTSNetworkCredentialManager
- __OBJC_$_INSTANCE_VARIABLES_MTSThreadNetworkCredential
- __OBJC_$_PROP_LIST_MTSNetworkCredentialManager
- __OBJC_$_PROP_LIST_MTSThreadNetworkCredential
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_MTSNetworkCredentialServerInterface
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_MTSXPCNetworkCredentialClientProxyDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_MTSNetworkCredentialServerInterface
- __OBJC_$_PROTOCOL_METHOD_TYPES_MTSXPCNetworkCredentialClientProxyDelegate
- __OBJC_CLASS_PROTOCOLS_$_MTSNetworkCredentialManager
- __OBJC_CLASS_PROTOCOLS_$_MTSThreadNetworkCredential
- __OBJC_CLASS_RO_$_MTSNetworkCredentialManager
- __OBJC_CLASS_RO_$_MTSThreadNetworkCredential
- __OBJC_LABEL_PROTOCOL_$_MTSNetworkCredentialClientInterface
- __OBJC_LABEL_PROTOCOL_$_MTSNetworkCredentialServerInterface
- __OBJC_LABEL_PROTOCOL_$_MTSXPCNetworkCredentialClientProxyDelegate
- __OBJC_METACLASS_RO_$_MTSNetworkCredentialManager
- __OBJC_METACLASS_RO_$_MTSThreadNetworkCredential
- __OBJC_PROTOCOL_$_MTSNetworkCredentialClientInterface
- __OBJC_PROTOCOL_$_MTSNetworkCredentialServerInterface
- __OBJC_PROTOCOL_$_MTSXPCNetworkCredentialClientProxyDelegate
- ___103-[MTSNetworkCredentialManager retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]_block_invoke
- ___105-[MTSNetworkCredentialManager setThreadCredentialManagementEnabled:forPairingWithUUID:completionHandler:]_block_invoke
- ___112-[MTSXPCServerProxy updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:]_block_invoke
- ___42+[MTSNetworkCredentialManager logCategory]_block_invoke
- ___87-[MTSNetworkCredentialManager retrievePreferredThreadCredentialsWithCompletionHandler:]_block_invoke
- ___93-[MTSXPCServerProxy retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]_block_invoke
- ___block_descriptor_56_e8_32s40s48bs_e48_v24?0"MTSThreadNetworkCredential"8"NSError"16l
- __block_literal_global.1425
- __block_literal_global.1950
- __block_literal_global.2394
- __block_literal_global.2532
- __block_literal_global.408
- __block_literal_global.475
- __block_literal_global.565
- __block_literal_global.818
- _objc_msgSend$borderAgentEUI
- _objc_msgSend$borderAgentID
- _objc_msgSend$children
- _objc_msgSend$clientProxy:retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:
- _objc_msgSend$clientProxy:updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:
- _objc_msgSend$dataset
- _objc_msgSend$deviceTypeID
- _objc_msgSend$deviceTypes
- _objc_msgSend$endpointID
- _objc_msgSend$hasThreadCredentialsEntitlement
- _objc_msgSend$initWithUUID:nodeID:vendorID:productID:deviceType:serialNumber:name:setupPayload:threadCredentialManagementEnabled:
- _objc_msgSend$networkCredentialServer
- _objc_msgSend$numberWithBool:
- _objc_msgSend$retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:
- _objc_msgSend$rootEndpoint
- _objc_msgSend$threadCredentialManagementEnabled
- _objc_msgSend$threadCredentialManagementEndpoint:
- _objc_msgSend$updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:
- logCategory._hmf_once_t15.2400
- logCategory._hmf_once_t18
- logCategory._hmf_once_t9
- logCategory._hmf_once_v10
- logCategory._hmf_once_v16.2401
- logCategory._hmf_once_v19
- objectdestroy.31Tm

```
