## CoreWiFi

> `/System/Library/PrivateFrameworks/CoreWiFi.framework/Versions/A/CoreWiFi`

```diff

-980.16.0.0.0
-  __TEXT.__text: 0x386154
+983.6.0.0.0
+  __TEXT.__text: 0x38df3c
   __TEXT.__auth_stubs: 0x1bc0
-  __TEXT.__objc_methlist: 0xff98
+  __TEXT.__objc_methlist: 0x10208
   __TEXT.__const: 0x37a0
-  __TEXT.__oslogstring: 0x18d23
-  __TEXT.__cstring: 0x22290
-  __TEXT.__gcc_except_tab: 0x11e18
+  __TEXT.__oslogstring: 0x1960c
+  __TEXT.__cstring: 0x224d0
+  __TEXT.__gcc_except_tab: 0x12284
   __TEXT.__dlopen_cstrs: 0x86a
   __TEXT.__ustring: 0x4
   __TEXT.__swift5_typeref: 0x8eb

   __TEXT.__swift5_proto: 0x284
   __TEXT.__swift5_types: 0xb0
   __TEXT.__swift5_builtin: 0x14
-  __TEXT.__unwind_info: 0x3750
+  __TEXT.__unwind_info: 0x3790
   __TEXT.__eh_frame: 0x520
-  __TEXT.__objc_classname: 0xefe
-  __TEXT.__objc_methname: 0x256ad
-  __TEXT.__objc_methtype: 0x36d9
-  __TEXT.__objc_stubs: 0x1aa20
+  __TEXT.__objc_classname: 0xefb
+  __TEXT.__objc_methname: 0x2610f
+  __TEXT.__objc_methtype: 0x3782
+  __TEXT.__objc_stubs: 0x1af80
   __DATA_CONST.__got: 0x958
-  __DATA_CONST.__const: 0xf10
+  __DATA_CONST.__const: 0xf18
   __DATA_CONST.__objc_classlist: 0x398
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7d90
+  __DATA_CONST.__objc_selrefs: 0x7ec8
   __DATA_CONST.__objc_protorefs: 0x88
   __DATA_CONST.__objc_superrefs: 0x328
-  __DATA_CONST.__objc_arraydata: 0x1778
+  __DATA_CONST.__objc_arraydata: 0x1780
   __AUTH_CONST.__auth_got: 0xdf0
-  __AUTH_CONST.__auth_ptr: 0x300
-  __AUTH_CONST.__const: 0x69d0
-  __AUTH_CONST.__cfstring: 0x17460
-  __AUTH_CONST.__objc_const: 0x14d50
+  __AUTH_CONST.__auth_ptr: 0x310
+  __AUTH_CONST.__const: 0x6a60
+  __AUTH_CONST.__cfstring: 0x17660
+  __AUTH_CONST.__objc_const: 0x14fc0
   __AUTH_CONST.__objc_intobj: 0x37e0
   __AUTH_CONST.__objc_arrayobj: 0x480
   __AUTH_CONST.__objc_dictobj: 0x230
   __AUTH.__objc_data: 0xdb8
   __AUTH.__data: 0x330
-  __DATA.__objc_ivar: 0x1220
+  __DATA.__objc_ivar: 0x1250
   __DATA.__data: 0x13e8
   __DATA.__bss: 0x5808
   __DATA_DIRTY.__objc_data: 0x1568

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 19AC1E08-47A3-3498-AB54-E3EA88AE2EA2
-  Functions: 8115
-  Symbols:   17420
+  UUID: 67779CE3-D626-37AA-B082-B0EDB25F6FC5
+  Functions: 8185
+  Symbols:   17552
   CStrings:  0
 
Symbols:
+ -[CWFHostAPConfiguration h2eonly]
+ -[CWFHostAPConfiguration mfpc]
+ -[CWFHostAPConfiguration setH2eonly:]
+ -[CWFHostAPConfiguration setMfpc:]
+ -[CWFHostAPConfiguration setTransitiondisabledflags:]
+ -[CWFHostAPConfiguration transitiondisabledflags]
+ -[CWFInterface cancelWiFiNetworkSharingAskToShareProxCardHandler]
+ -[CWFInterface cancelWiFiNetworkSharingAskToShareUserNotificationHandler]
+ -[CWFInterface cancelWiFiNetworkSharingAuthorizationProxCardHandler]
+ -[CWFInterface setCancelWiFiNetworkSharingAskToShareProxCardHandler:]
+ -[CWFInterface setCancelWiFiNetworkSharingAskToShareUserNotificationHandler:]
+ -[CWFInterface setCancelWiFiNetworkSharingAuthorizationProxCardHandler:]
+ -[CWFInterface(WiFiNetworkSharing) resetWiFiNetworkSharingForBundleID:accessoryID:error:]
+ -[CWFWiFiNetworkSharingManager __addAskToShareFromAppTimestampWithClientID:]
+ -[CWFWiFiNetworkSharingManager __addAskToShareFromAppexTimestampWithClientID:networkID:]
+ -[CWFWiFiNetworkSharingManager __addAuthorizationTimestampWithClientID:]
+ -[CWFWiFiNetworkSharingManager __askToShareNetworkForCurrentNetworkWithClientID:onDemand:forNetworkEvent:]
+ -[CWFWiFiNetworkSharingManager __authorizationLevelForClientID:isAuthorizedForDeviceAccess:]
+ -[CWFWiFiNetworkSharingManager __canAskToShareCurrentNetworkForClientID:onDemand:forNetworkEvent:]
+ -[CWFWiFiNetworkSharingManager __canAskToShareKnownNetwork:metadata:authorizationStatus:onDemand:forNetworkEvent:]
+ -[CWFWiFiNetworkSharingManager __cancelAskToShareProxCardForClientID:]
+ -[CWFWiFiNetworkSharingManager __cancelAskToShareUserNotificationForClientID:]
+ -[CWFWiFiNetworkSharingManager __cancelAuthorizationProxCardForClientID:]
+ -[CWFWiFiNetworkSharingManager __presentAskToShareUserNotificationForClientID:network:accessoryName:]
+ -[CWFWiFiNetworkSharingManager __removeMostRecentTimestampForAskToShareFromAppexWithClientID:networkID:]
+ -[CWFWiFiNetworkSharingManager __sendNetworkListUpdateEventForClientID:force:]
+ -[CWFWiFiNetworkSharingManager cancelAskToShareProxCardHandler]
+ -[CWFWiFiNetworkSharingManager cancelAskToShareUserNotificationHandler]
+ -[CWFWiFiNetworkSharingManager cancelAuthorizationProxCardHandler]
+ -[CWFWiFiNetworkSharingManager resetMetadataForBundleID:accessoryID:]
+ -[CWFWiFiNetworkSharingManager setCancelAskToShareProxCardHandler:]
+ -[CWFWiFiNetworkSharingManager setCancelAskToShareUserNotificationHandler:]
+ -[CWFWiFiNetworkSharingManager setCancelAuthorizationProxCardHandler:]
+ -[CWFWiFiNetworkSharingNetworkMetadata acknowledgedNetworksListUpdateCounterWhenModified]
+ -[CWFWiFiNetworkSharingNetworkMetadata acknowledgedNetworksListUpdateCounterWhenShared]
+ -[CWFWiFiNetworkSharingNetworkMetadata setAcknowledgedNetworksListUpdateCounterWhenModified:]
+ -[CWFWiFiNetworkSharingNetworkMetadata setAcknowledgedNetworksListUpdateCounterWhenShared:]
+ -[CWFWiFiNetworkSharingStore resetMetadataForBundleID:accessoryID:]
+ -[CWFWiFiUserAgent __removeAskToShareNotificationWithError:status:debugReason:]
+ -[CWFWiFiUserAgent askToShareProxCardClientID]
+ -[CWFWiFiUserAgent authorizationProxCardClientID]
+ -[CWFWiFiUserAgent setAskToShareProxCardClientID:]
+ -[CWFWiFiUserAgent setAuthorizationProxCardClientID:]
+ -[CWFXPCClient cancelWiFiNetworkSharingAskToShareProxCardForClientID:]
+ -[CWFXPCClient cancelWiFiNetworkSharingAskToShareProxCardHandler]
+ -[CWFXPCClient cancelWiFiNetworkSharingAskToShareUserNotificationForClientID:]
+ -[CWFXPCClient cancelWiFiNetworkSharingAskToShareUserNotificationHandler]
+ -[CWFXPCClient cancelWiFiNetworkSharingAuthorizationProxCardForClientID:]
+ -[CWFXPCClient cancelWiFiNetworkSharingAuthorizationProxCardHandler]
+ -[CWFXPCClient setCancelWiFiNetworkSharingAskToShareProxCardHandler:]
+ -[CWFXPCClient setCancelWiFiNetworkSharingAskToShareUserNotificationHandler:]
+ -[CWFXPCClient setCancelWiFiNetworkSharingAuthorizationProxCardHandler:]
+ -[CWFXPCConnection cancelWiFiNetworkSharingAskToShareProxCardForClientID:]
+ -[CWFXPCConnection cancelWiFiNetworkSharingAskToShareUserNotificationForClientID:]
+ -[CWFXPCConnection cancelWiFiNetworkSharingAuthorizationProxCardForClientID:]
+ -[CWFXPCConnection resetWiFiNetworkSharingForBundleID:accessoryID:requestParams:reply:]
+ -[CWFXPCRequestProxy __resetWiFiNetworkSharing:]
+ GCC_except_table122
+ GCC_except_table138
+ GCC_except_table142
+ GCC_except_table154
+ GCC_except_table166
+ GCC_except_table23
+ GCC_except_table318
+ GCC_except_table427
+ GCC_except_table479
+ GCC_except_table481
+ GCC_except_table500
+ GCC_except_table792
+ GCC_except_table795
+ GCC_except_table798
+ GCC_except_table94
+ GCC_except_table95
+ OBJC_IVAR_$_CWFHostAPConfiguration._h2eonly
+ OBJC_IVAR_$_CWFHostAPConfiguration._mfpc
+ OBJC_IVAR_$_CWFHostAPConfiguration._transitiondisabledflags
+ OBJC_IVAR_$_CWFWiFiNetworkSharingManager._cancelAskToShareProxCardHandler
+ OBJC_IVAR_$_CWFWiFiNetworkSharingManager._cancelAskToShareUserNotificationHandler
+ OBJC_IVAR_$_CWFWiFiNetworkSharingManager._cancelAuthorizationProxCardHandler
+ OBJC_IVAR_$_CWFWiFiNetworkSharingNetworkMetadata._acknowledgedNetworksListUpdateCounterWhenModified
+ OBJC_IVAR_$_CWFWiFiNetworkSharingNetworkMetadata._acknowledgedNetworksListUpdateCounterWhenShared
+ OBJC_IVAR_$_CWFWiFiUserAgent._askToShareProxCardClientID
+ OBJC_IVAR_$_CWFWiFiUserAgent._authorizationProxCardClientID
+ OBJC_IVAR_$_CWFXPCClient._cancelWiFiNetworkSharingAskToShareProxCardHandler
+ OBJC_IVAR_$_CWFXPCClient._cancelWiFiNetworkSharingAskToShareUserNotificationHandler
+ OBJC_IVAR_$_CWFXPCClient._cancelWiFiNetworkSharingAuthorizationProxCardHandler
+ _CWFXPCWiFiNetworkSharingBundleIDKey
+ __101-[CWFWiFiNetworkSharingManager __presentAskToShareUserNotificationForClientID:network:accessoryName:]_block_invoke.77
+ __28-[CWFWiFiUserAgent activate]_block_invoke.127
+ __28-[CWFWiFiUserAgent activate]_block_invoke.133
+ __28-[CWFWiFiUserAgent activate]_block_invoke.134
+ __28-[CWFWiFiUserAgent activate]_block_invoke.139
+ __28-[CWFWiFiUserAgent activate]_block_invoke.140
+ __28-[CWFWiFiUserAgent activate]_block_invoke.155
+ __28-[CWFWiFiUserAgent activate]_block_invoke.156
+ __28-[CWFWiFiUserAgent activate]_block_invoke.160
+ __28-[CWFWiFiUserAgent activate]_block_invoke.161
+ __28-[CWFWiFiUserAgent activate]_block_invoke.166
+ __28-[CWFWiFiUserAgent activate]_block_invoke.167
+ __28-[CWFWiFiUserAgent activate]_block_invoke.177
+ __28-[CWFWiFiUserAgent activate]_block_invoke.183
+ __28-[CWFWiFiUserAgent activate]_block_invoke.190
+ __28-[CWFWiFiUserAgent activate]_block_invoke.198
+ __28-[CWFWiFiUserAgent activate]_block_invoke.199
+ __28-[CWFWiFiUserAgent activate]_block_invoke.200
+ __28-[CWFWiFiUserAgent activate]_block_invoke.207
+ __28-[CWFWiFiUserAgent activate]_block_invoke.210
+ __39-[CWFWiFiUserAgent __setupEventHandler]_block_invoke.15
+ __39-[CWFWiFiUserAgent __setupEventHandler]_block_invoke.9
+ __39-[CWFWiFiUserAgent __setupEventHandler]_block_invoke_2.13
+ __42-[CWFAssetSetManager __startAssetTracking]_block_invoke.438
+ __42-[CWFAssetSetManager __startAssetTracking]_block_invoke.439
+ __42-[CWFAssetSetManager __startAssetTracking]_block_invoke.440
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.333
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.342
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.351
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.357
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.361
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.365
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_2.334
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_2.343
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_2.352
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_3.335
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_3.344
+ __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_3.353
+ __43-[CWFWiFiUserAgent __setupCloudSyncManager]_block_invoke.69
+ __43-[CWFWiFiUserAgent __setupCloudSyncManager]_block_invoke.70
+ __43-[CWFWiFiUserAgent __setupCloudSyncManager]_block_invoke.74
+ __44-[CWFWiFiUserAgent __setupNearbySyncManager]_block_invoke.48
+ __44-[CWFWiFiUserAgent __setupNearbySyncManager]_block_invoke.61
+ __47-[CWFXPCRequestProxy updateJoinStatusWithIPv4:]_block_invoke.370
+ __47-[CWFXPCRequestProxy updateJoinStatusWithIPv6:]_block_invoke.371
+ __49-[CWFXPCRequestProxy __removeUnusedKnownNetworks]_block_invoke.573
+ __53-[CWFXPCRequestProxy __stopHostAPMode:XPCConnection:]_block_invoke.512
+ __54-[CWFXPCRequestProxy __startHostAPMode:XPCConnection:]_block_invoke.503
+ __54-[CWFXPCRequestProxy __updateRecommendedKnownNetworks]_block_invoke.391
+ __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.58
+ __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.64
+ __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.65
+ __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.70
+ __61-[CWFAssetSetManager rootMonitorDetectedAdd:deleted:updated:]_block_invoke.422
+ __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke.394
+ __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke.399
+ __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke.400
+ __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke_2.395
+ __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke_2.401
+ __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke_3.398
+ __76-[CWFWiFiNetworkSharingManager __presentAskToShareProxCardForAccessoryName:]_block_invoke.73
+ __78-[CWFWiFiNetworkSharingManager __sendNetworkListUpdateEventForClientID:force:]_block_invoke.23
+ __79-[CWFWiFiNetworkSharingManager __presentAuthorizationProxCardForAccessoryName:]_block_invoke.93
+ __79-[CWFWiFiNetworkSharingManager __presentAuthorizationProxCardForAccessoryName:]_block_invoke.94
+ __79-[CWFXPCRequestProxy __getKnownNetworkInfoForLocalNetworkPrompt:XPCConnection:]_block_invoke.540
+ __80-[CWFXPCRequestProxy __privateMACSettingChangedForNetworkProfile:interfaceName:]_block_invoke.487
+ __81-[CWFXPCRequestProxy __updateCurrentKnownBSSWithIPConfigurationForInterfaceName:]_block_invoke.466
+ __CWFAutoJoinSortDescriptors_block_invoke.3217
+ __CWFAutoJoinSortDescriptors_block_invoke_2.3218
+ ___101-[CWFWiFiNetworkSharingManager __presentAskToShareUserNotificationForClientID:network:accessoryName:]_block_invoke
+ ___39-[CWFWiFiUserAgent __setupEventHandler]_block_invoke_3
+ ___42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_4
+ ___42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_5
+ ___67-[CWFWiFiNetworkSharingStore resetMetadataForBundleID:accessoryID:]_block_invoke
+ ___70-[CWFWiFiNetworkSharingManager __cancelAskToShareProxCardForClientID:]_block_invoke
+ ___70-[CWFXPCClient cancelWiFiNetworkSharingAskToShareProxCardForClientID:]_block_invoke
+ ___73-[CWFWiFiNetworkSharingManager __cancelAuthorizationProxCardForClientID:]_block_invoke
+ ___73-[CWFXPCClient cancelWiFiNetworkSharingAuthorizationProxCardForClientID:]_block_invoke
+ ___74-[CWFXPCConnection cancelWiFiNetworkSharingAskToShareProxCardForClientID:]_block_invoke
+ ___77-[CWFXPCConnection cancelWiFiNetworkSharingAuthorizationProxCardForClientID:]_block_invoke
+ ___78-[CWFWiFiNetworkSharingManager __cancelAskToShareUserNotificationForClientID:]_block_invoke
+ ___78-[CWFWiFiNetworkSharingManager __sendNetworkListUpdateEventForClientID:force:]_block_invoke
+ ___78-[CWFXPCClient cancelWiFiNetworkSharingAskToShareUserNotificationForClientID:]_block_invoke
+ ___82-[CWFXPCConnection cancelWiFiNetworkSharingAskToShareUserNotificationForClientID:]_block_invoke
+ ___87-[CWFXPCConnection resetWiFiNetworkSharingForBundleID:accessoryID:requestParams:reply:]_block_invoke
+ ___89-[CWFInterface(WiFiNetworkSharing) resetWiFiNetworkSharingForBundleID:accessoryID:error:]_block_invoke
+ ___89-[CWFInterface(WiFiNetworkSharing) resetWiFiNetworkSharingForBundleID:accessoryID:error:]_block_invoke_2
+ ___block_descriptor_40_e8_32w_e39_v16?0"CWFWiFiNetworkSharingClientID"8l
+ ___block_descriptor_41_e8_32s_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48r_e39_v32?0"NSString"8"NSDictionary"16^B24l
+ ___block_descriptor_56_e8_32s40s48s_e20_v24?0"NSError"8q16l
+ ___os_log_helper_16_2_3_8_66_8_0_8_66
+ ___os_log_helper_16_2_4_8_66_8_66_8_0_8_66
+ __block_literal_global.110
+ __block_literal_global.115
+ __block_literal_global.123
+ __block_literal_global.2599
+ __block_literal_global.3220
+ __block_literal_global.3227
+ __block_literal_global.3229
+ __block_literal_global.3235
+ __block_literal_global.3243
+ __block_literal_global.3245
+ __block_literal_global.393
+ __block_literal_global.397
+ __block_literal_global.403
+ __block_literal_global.405
+ __block_literal_global.409
+ __block_literal_global.411
+ __block_literal_global.413
+ __block_literal_global.42
+ __block_literal_global.471
+ __block_literal_global.883
+ __block_literal_global.885
+ __block_literal_global.887
+ __block_literal_global.892
+ _objc_msgSend$__addAskToShareFromAppTimestampWithClientID:
+ _objc_msgSend$__addAskToShareFromAppexTimestampWithClientID:networkID:
+ _objc_msgSend$__addAuthorizationTimestampWithClientID:
+ _objc_msgSend$__askToShareNetworkForCurrentNetworkWithClientID:onDemand:forNetworkEvent:
+ _objc_msgSend$__authorizationLevelForClientID:isAuthorizedForDeviceAccess:
+ _objc_msgSend$__canAskToShareCurrentNetworkForClientID:onDemand:forNetworkEvent:
+ _objc_msgSend$__canAskToShareKnownNetwork:metadata:authorizationStatus:onDemand:forNetworkEvent:
+ _objc_msgSend$__cancelAskToShareProxCardForClientID:
+ _objc_msgSend$__cancelAskToShareUserNotificationForClientID:
+ _objc_msgSend$__cancelAuthorizationProxCardForClientID:
+ _objc_msgSend$__presentAskToShareUserNotificationForClientID:network:accessoryName:
+ _objc_msgSend$__removeAskToShareNotificationWithError:status:debugReason:
+ _objc_msgSend$__removeMostRecentTimestampForAskToShareFromAppexWithClientID:networkID:
+ _objc_msgSend$__resetWiFiNetworkSharing:
+ _objc_msgSend$__sendNetworkListUpdateEventForClientID:force:
+ _objc_msgSend$acknowledgedNetworksListUpdateCounterWhenModified
+ _objc_msgSend$acknowledgedNetworksListUpdateCounterWhenShared
+ _objc_msgSend$askToShareProxCardClientID
+ _objc_msgSend$authorizationProxCardClientID
+ _objc_msgSend$cancelAskToShareProxCardHandler
+ _objc_msgSend$cancelAskToShareUserNotificationHandler
+ _objc_msgSend$cancelAuthorizationProxCardHandler
+ _objc_msgSend$cancelWiFiNetworkSharingAskToShareProxCardForClientID:
+ _objc_msgSend$cancelWiFiNetworkSharingAskToShareProxCardHandler
+ _objc_msgSend$cancelWiFiNetworkSharingAskToShareUserNotificationForClientID:
+ _objc_msgSend$cancelWiFiNetworkSharingAskToShareUserNotificationHandler
+ _objc_msgSend$cancelWiFiNetworkSharingAuthorizationProxCardForClientID:
+ _objc_msgSend$cancelWiFiNetworkSharingAuthorizationProxCardHandler
+ _objc_msgSend$h2eonly
+ _objc_msgSend$mfpc
+ _objc_msgSend$presentAskToShareProxCardCompletionHandler
+ _objc_msgSend$presentAuthorizationProxCardCompletionHandler
+ _objc_msgSend$removeAllEntries
+ _objc_msgSend$resetMetadataForBundleID:accessoryID:
+ _objc_msgSend$resetWiFiNetworkSharingForBundleID:accessoryID:requestParams:reply:
+ _objc_msgSend$setAcknowledgedNetworksListUpdateCounterWhenModified:
+ _objc_msgSend$setAcknowledgedNetworksListUpdateCounterWhenShared:
+ _objc_msgSend$setAskToShareProxCardClientID:
+ _objc_msgSend$setAuthorizationProxCardClientID:
+ _objc_msgSend$setCancelAskToShareProxCardHandler:
+ _objc_msgSend$setCancelAskToShareUserNotificationHandler:
+ _objc_msgSend$setCancelAuthorizationProxCardHandler:
+ _objc_msgSend$setCancelWiFiNetworkSharingAskToShareProxCardHandler:
+ _objc_msgSend$setCancelWiFiNetworkSharingAskToShareUserNotificationHandler:
+ _objc_msgSend$setCancelWiFiNetworkSharingAuthorizationProxCardHandler:
+ _objc_msgSend$setH2eonly:
+ _objc_msgSend$setLaunchAngelConnection:
+ _objc_msgSend$setMfpc:
+ _objc_msgSend$setPresentAuthorizationProxCardCompletionHandler:
+ _objc_msgSend$setShouldAuthenticateDefaultAction:
+ _objc_msgSend$setShouldShowSubordinateIcon:
+ _objc_msgSend$setTransitiondisabledflags:
+ _objc_msgSend$transitiondisabledflags
- -[CWFWiFiNetworkSharingManager __askToShareNetworkForCurrentNetworkWithClientID:onDemand:]
- -[CWFWiFiNetworkSharingManager __canAskToShareCurrentNetworkForClientID:onDemand:]
- -[CWFWiFiNetworkSharingManager __canAskToShareKnownNetwork:metadata:authorizationStatus:onDemand:]
- -[CWFWiFiNetworkSharingManager __presentAskToShareUserNotificationForNetwork:accessoryName:]
- -[CWFWiFiNetworkSharingManager __sendNetworkListUpdateEventForClientID:]
- -[CWFWiFiNetworkSharingManager __updateRateLimitAskToShareFromAppRequestTimestampCacheForClientID:]
- -[CWFWiFiNetworkSharingManager __updateRateLimitAskToShareFromAppexRequestTimestampCacheForClientID:networkID:]
- -[CWFWiFiNetworkSharingManager __updateRateLimitAuthorizationRequestTimestampCacheForClientID:]
- -[CWFWiFiUserAgent __cancelRecommendedNetworkNotificationTimeout]
- -[CWFWiFiUserAgent __scheduleRecommendedNetworkNotificationTimeout]
- GCC_except_table119
- GCC_except_table135
- GCC_except_table312
- GCC_except_table328
- GCC_except_table331
- GCC_except_table421
- GCC_except_table473
- GCC_except_table475
- GCC_except_table494
- GCC_except_table52
- GCC_except_table558
- GCC_except_table620
- GCC_except_table66
- GCC_except_table765
- GCC_except_table768
- GCC_except_table80
- GCC_except_table91
- OBJC_IVAR_$_CWFWiFiUserAgent._wifiNetworkSharingAskToShareNotificationStatusTimer
- __28-[CWFWiFiUserAgent activate]_block_invoke.119
- __28-[CWFWiFiUserAgent activate]_block_invoke.123
- __28-[CWFWiFiUserAgent activate]_block_invoke.124
- __28-[CWFWiFiUserAgent activate]_block_invoke.125
- __28-[CWFWiFiUserAgent activate]_block_invoke.126
- __28-[CWFWiFiUserAgent activate]_block_invoke.147
- __28-[CWFWiFiUserAgent activate]_block_invoke.148
- __28-[CWFWiFiUserAgent activate]_block_invoke.152
- __28-[CWFWiFiUserAgent activate]_block_invoke.153
- __28-[CWFWiFiUserAgent activate]_block_invoke.158
- __28-[CWFWiFiUserAgent activate]_block_invoke.159
- __28-[CWFWiFiUserAgent activate]_block_invoke.165
- __28-[CWFWiFiUserAgent activate]_block_invoke.169
- __28-[CWFWiFiUserAgent activate]_block_invoke.174
- __28-[CWFWiFiUserAgent activate]_block_invoke.182
- __39-[CWFWiFiUserAgent __setupEventHandler]_block_invoke.3
- __39-[CWFWiFiUserAgent __setupEventHandler]_block_invoke.6
- __39-[CWFWiFiUserAgent __setupEventHandler]_block_invoke_2.4
- __42-[CWFAssetSetManager __startAssetTracking]_block_invoke.429
- __42-[CWFAssetSetManager __startAssetTracking]_block_invoke.430
- __42-[CWFAssetSetManager __startAssetTracking]_block_invoke.431
- __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.335
- __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.344
- __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.348
- __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.352
- __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke.356
- __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_2.336
- __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_3.328
- __42-[CWFXPCRequestProxy __setupEventHandlers]_block_invoke_3.337
- __43-[CWFWiFiUserAgent __setupCloudSyncManager]_block_invoke.60
- __43-[CWFWiFiUserAgent __setupCloudSyncManager]_block_invoke.61
- __43-[CWFWiFiUserAgent __setupCloudSyncManager]_block_invoke.65
- __44-[CWFWiFiUserAgent __setupNearbySyncManager]_block_invoke.39
- __44-[CWFWiFiUserAgent __setupNearbySyncManager]_block_invoke.43
- __47-[CWFXPCRequestProxy updateJoinStatusWithIPv4:]_block_invoke.361
- __47-[CWFXPCRequestProxy updateJoinStatusWithIPv6:]_block_invoke.362
- __49-[CWFXPCRequestProxy __removeUnusedKnownNetworks]_block_invoke.566
- __53-[CWFXPCRequestProxy __stopHostAPMode:XPCConnection:]_block_invoke.505
- __54-[CWFXPCRequestProxy __startHostAPMode:XPCConnection:]_block_invoke.496
- __54-[CWFXPCRequestProxy __updateRecommendedKnownNetworks]_block_invoke.382
- __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.56
- __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.61
- __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.62
- __57-[CWFWiFiNetworkSharingManager __startAskToShareScanning]_block_invoke.68
- __61-[CWFAssetSetManager rootMonitorDetectedAdd:deleted:updated:]_block_invoke.413
- __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke.387
- __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke.392
- __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke.393
- __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke_2.388
- __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke_2.394
- __62-[CWFXPCRequestProxy __handleKnownNetworkProfileChangedEvent:]_block_invoke_3.391
- __72-[CWFWiFiNetworkSharingManager __sendNetworkListUpdateEventForClientID:]_block_invoke.23
- __76-[CWFWiFiNetworkSharingManager __presentAskToShareProxCardForAccessoryName:]_block_invoke.69
- __79-[CWFWiFiNetworkSharingManager __presentAuthorizationProxCardForAccessoryName:]_block_invoke.91
- __79-[CWFWiFiNetworkSharingManager __presentAuthorizationProxCardForAccessoryName:]_block_invoke.92
- __79-[CWFXPCRequestProxy __getKnownNetworkInfoForLocalNetworkPrompt:XPCConnection:]_block_invoke.533
- __80-[CWFXPCRequestProxy __privateMACSettingChangedForNetworkProfile:interfaceName:]_block_invoke.480
- __81-[CWFXPCRequestProxy __updateCurrentKnownBSSWithIPConfigurationForInterfaceName:]_block_invoke.459
- __92-[CWFWiFiNetworkSharingManager __presentAskToShareUserNotificationForNetwork:accessoryName:]_block_invoke.73
- __CWFAutoJoinSortDescriptors_block_invoke.3205
- __CWFAutoJoinSortDescriptors_block_invoke_2.3206
- ___65-[CWFWiFiUserAgent __cancelRecommendedNetworkNotificationTimeout]_block_invoke
- ___67-[CWFWiFiUserAgent __scheduleRecommendedNetworkNotificationTimeout]_block_invoke
- ___67-[CWFWiFiUserAgent __scheduleRecommendedNetworkNotificationTimeout]_block_invoke_2
- ___72-[CWFWiFiNetworkSharingManager __sendNetworkListUpdateEventForClientID:]_block_invoke
- ___92-[CWFWiFiNetworkSharingManager __presentAskToShareUserNotificationForNetwork:accessoryName:]_block_invoke
- ___block_descriptor_48_e8_32s40s_e20_v24?0"NSError"8q16l
- __block_literal_global.104
- __block_literal_global.112
- __block_literal_global.117
- __block_literal_global.151
- __block_literal_global.2587
- __block_literal_global.3203
- __block_literal_global.3208
- __block_literal_global.3217
- __block_literal_global.3221
- __block_literal_global.3223
- __block_literal_global.3231
- __block_literal_global.375
- __block_literal_global.433
- __block_literal_global.462
- __block_literal_global.877
- __block_literal_global.879
- __block_literal_global.881
- __block_literal_global.886
- _objc_msgSend$__askToShareNetworkForCurrentNetworkWithClientID:onDemand:
- _objc_msgSend$__canAskToShareCurrentNetworkForClientID:onDemand:
- _objc_msgSend$__canAskToShareKnownNetwork:metadata:authorizationStatus:onDemand:
- _objc_msgSend$__cancelRecommendedNetworkNotificationTimeout
- _objc_msgSend$__presentAskToShareUserNotificationForNetwork:accessoryName:
- _objc_msgSend$__scheduleRecommendedNetworkNotificationTimeout
- _objc_msgSend$__sendNetworkListUpdateEventForClientID:
- _objc_msgSend$__updateRateLimitAskToShareFromAppRequestTimestampCacheForClientID:
- _objc_msgSend$__updateRateLimitAskToShareFromAppexRequestTimestampCacheForClientID:networkID:
- _objc_msgSend$__updateRateLimitAuthorizationRequestTimestampCacheForClientID:

```
