## CoreUtils

> `/System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils`

```diff

-810.20.0.0.0
-  __TEXT.__text: 0x11c7a4
-  __TEXT.__auth_stubs: 0x2ac0
-  __TEXT.__objc_methlist: 0xa130
-  __TEXT.__cstring: 0x216c8
-  __TEXT.__const: 0x2194
-  __TEXT.__gcc_except_tab: 0x1d68
-  __TEXT.__oslogstring: 0x1032
-  __TEXT.__unwind_info: 0x3848
-  __TEXT.__objc_classname: 0xce3
-  __TEXT.__objc_methname: 0x17024
-  __TEXT.__objc_methtype: 0x491c
-  __TEXT.__objc_stubs: 0xa7e0
-  __DATA_CONST.__got: 0x660
-  __DATA_CONST.__const: 0x14a8
-  __DATA_CONST.__objc_classlist: 0x360
+820.46.0.0.0
+  __TEXT.__text: 0x1176d0
+  __TEXT.__auth_stubs: 0x2a80
+  __TEXT.__objc_methlist: 0x9db0
+  __TEXT.__cstring: 0x1e2f4
+  __TEXT.__const: 0x2224
+  __TEXT.__gcc_except_tab: 0x1a10
+  __TEXT.__oslogstring: 0x2866
+  __TEXT.__unwind_info: 0x3850
+  __TEXT.__objc_classname: 0xc7a
+  __TEXT.__objc_methname: 0x16f45
+  __TEXT.__objc_methtype: 0x489a
+  __TEXT.__objc_stubs: 0xa660
+  __DATA_CONST.__got: 0x648
+  __DATA_CONST.__const: 0x1438
+  __DATA_CONST.__objc_classlist: 0x338
   __DATA_CONST.__objc_catlist: 0x48
-  __DATA_CONST.__objc_protolist: 0x150
+  __DATA_CONST.__objc_protolist: 0x148
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5050
+  __DATA_CONST.__objc_selrefs: 0x5018
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x248
+  __DATA_CONST.__objc_superrefs: 0x238
   __DATA_CONST.__objc_arraydata: 0x8
-  __AUTH_CONST.__auth_got: 0x1570
+  __AUTH_CONST.__auth_got: 0x1550
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x3ec8
-  __AUTH_CONST.__cfstring: 0x3f00
-  __AUTH_CONST.__objc_const: 0x13ed0
-  __AUTH_CONST.__objc_intobj: 0x180
+  __AUTH_CONST.__const: 0x3e98
+  __AUTH_CONST.__cfstring: 0x3ea0
+  __AUTH_CONST.__objc_const: 0x13748
+  __AUTH_CONST.__objc_intobj: 0x108
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x1cc0
-  __AUTH.__data: 0x8d8
-  __DATA.__objc_ivar: 0x1534
-  __DATA.__data: 0x3190
-  __DATA.__bss: 0x10b0
+  __AUTH.__objc_data: 0x1b30
+  __AUTH.__data: 0x918
+  __DATA.__objc_ivar: 0x14c8
+  __DATA.__data: 0x3048
+  __DATA.__bss: 0x1148
   __DATA.__common: 0x2a
   __DATA_DIRTY.__objc_data: 0x500
-  __DATA_DIRTY.__data: 0x118
+  __DATA_DIRTY.__data: 0xa8
   __DATA_DIRTY.__bss: 0x241
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: C49B2699-C314-30D9-B4BD-8C8BD41238AD
-  Functions: 5721
-  Symbols:   11808
+  UUID: B6ECB9CF-DC74-3D6E-AD7D-0441729179E9
+  Functions: 5642
+  Symbols:   11646
   CStrings:  0
 
Symbols:
+ -[CUBLEAdvertiser setUseCase:]
+ -[CUBLEAdvertiser useCase]
+ -[CUNANDataSession pairedResultWaitHandler]
+ -[CUNANDataSession pairingClient]
+ -[CUNANDataSession peerMACAddressData]
+ -[CUNANDataSession setPairedResultWaitHandler:]
+ -[CUNANDataSession setPairingClient:]
+ -[CUNANDataSession setPeerMACAddressData:]
+ -[CUNANPublisher pairingClient]
+ -[CUNANPublisher setPairingClient:]
+ -[CUSPAKEProver initWithPasswordCString:rfc9383:]
+ -[CUSPAKEProver initWithPasswordPtr:passwordLength:rfc9383:]
+ -[CUSPAKEProver initWithPasswordString:rfc9383:]
+ -[CUSPAKEVerifier initWithPasswordCString:rfc9383:]
+ -[CUSPAKEVerifier initWithPasswordPtr:passwordLength:rfc9383:]
+ -[CUSPAKEVerifier initWithPasswordString:rfc9383:]
+ -[CUUserNotificationCustomAction index]
+ -[CUUserNotificationCustomAction setIndex:]
+ -[CUUserNotificationSession mockActions]
+ -[CUUserNotificationSession setMockActions:]
+ -[CUVoiceRequest setSpeechRequest:]
+ -[CUVoiceRequest speechRequest]
+ -[CUVoiceSession _processQueuedRequests]
+ ACAccountStoreFunction.8114
+ AKAccountManagerFunction.8103
+ AVFoundationLibrary.sLib.9326
+ AVFoundationLibrary.sOnce.9321
+ AccountsLibrary.sLib.8117
+ AccountsLibrary.sOnce.8111
+ AppleAccountLibrary.sLib.8120
+ AppleAccountLibrary.sOnce.8107
+ AssistantServicesLibrary.sLib
+ AssistantServicesLibrary.sOnce
+ AudioUnitLibrary.sLib.565
+ AudioUnitLibrary.sOnce.564
+ AuthKitLibrary.sLib.8106
+ AuthKitLibrary.sOnce.8100
+ CBAdvertisementDataManufacturerDataKeyFunction.1248
+ CBCentralManagerFunction.1295
+ CBCentralManagerFunction.1882
+ CBManagerIsPrivilegedDaemonKeyFunction.1271
+ CBManagerNeedsRestrictedStateOperationFunction.1290
+ CBPeripheralManagerFunction.1874
+ CWWiFiClientFunction.14109
+ CoreAnalyticsLibrary.sLib.8493
+ CoreAnalyticsLibrary.sOnce.8491
+ CoreAudioLibrary.sLib.548
+ CoreAudioLibrary.sOnce.546
+ CoreBluetoothLibrary.sLib.1078
+ CoreBluetoothLibrary.sLib.1236
+ CoreBluetoothLibrary.sLib.1877
+ CoreBluetoothLibrary.sOnce.1076
+ CoreBluetoothLibrary.sOnce.1234
+ CoreBluetoothLibrary.sOnce.1871
+ CoreHAPLibrary.sLib.5628
+ CoreHAPLibrary.sOnce.5621
+ CoreServicesLibrary.sLib.13370
+ CoreServicesLibrary.sLib.730
+ CoreServicesLibrary.sLib.8146
+ CoreServicesLibrary.sOnce.13369
+ CoreServicesLibrary.sOnce.729
+ CoreServicesLibrary.sOnce.8145
+ CoreUtilsShimsLibrary.sLib
+ CoreUtilsShimsLibrary.sOnce
+ CoreWLANLibrary.sLib.14114
+ CoreWLANLibrary.sOnce.14104
+ GCC_except_table1214
+ GCC_except_table1295
+ GCC_except_table1301
+ GCC_except_table1302
+ GCC_except_table1305
+ GCC_except_table1352
+ GCC_except_table1353
+ GCC_except_table1384
+ GCC_except_table1387
+ GCC_except_table1393
+ GCC_except_table1398
+ GCC_except_table1401
+ GCC_except_table1451
+ GCC_except_table1452
+ GCC_except_table1985
+ GCC_except_table2025
+ GCC_except_table2056
+ GCC_except_table2235
+ GCC_except_table2236
+ GCC_except_table2259
+ GCC_except_table2299
+ GCC_except_table2374
+ GCC_except_table2398
+ GCC_except_table2435
+ GCC_except_table2439
+ GCC_except_table2502
+ GCC_except_table2503
+ GCC_except_table2505
+ GCC_except_table2506
+ GCC_except_table2508
+ GCC_except_table2513
+ GCC_except_table2516
+ GCC_except_table2519
+ GCC_except_table2525
+ GCC_except_table2532
+ GCC_except_table2535
+ GCC_except_table2604
+ GCC_except_table2924
+ GCC_except_table2925
+ GCC_except_table2984
+ GCC_except_table3055
+ GCC_except_table3059
+ GCC_except_table3103
+ GCC_except_table3106
+ GCC_except_table3107
+ GCC_except_table3109
+ GCC_except_table3132
+ GCC_except_table3137
+ GCC_except_table3141
+ GCC_except_table3454
+ GCC_except_table3890
+ GCC_except_table4212
+ GCC_except_table4220
+ GCC_except_table4228
+ GCC_except_table4380
+ GCC_except_table4384
+ GCC_except_table4386
+ GCC_except_table4388
+ GCC_except_table4411
+ GCC_except_table4488
+ GCC_except_table4490
+ GCC_except_table4492
+ GCC_except_table4494
+ GCC_except_table4496
+ GCC_except_table4500
+ GCC_except_table4502
+ GCC_except_table4514
+ GCC_except_table4521
+ GCC_except_table4524
+ GCC_except_table4528
+ GCC_except_table4533
+ GCC_except_table4537
+ GCC_except_table4545
+ GCC_except_table4548
+ GCC_except_table4551
+ GCC_except_table4559
+ GCC_except_table4573
+ GCC_except_table4577
+ GCC_except_table4579
+ GCC_except_table5214
+ GCC_except_table5224
+ GCC_except_table5233
+ GCC_except_table5478
+ GCC_except_table5479
+ GCC_except_table5492
+ GCC_except_table652
+ GCC_except_table753
+ GCC_except_table770
+ GCC_except_table773
+ GCC_except_table975
+ HAPSystemKeychainStoreFunction.5624
+ IOBluetoothDeviceFunction.1834
+ IOBluetoothLibrary.sLib.1837
+ IOBluetoothLibrary.sOnce.1831
+ MobileDeviceLibrary.sLib.4058
+ MobileDeviceLibrary.sOnce.4056
+ OBJC_IVAR_$_CUBLEAdvertiser._useCase
+ OBJC_IVAR_$_CUNANDataSession._pairedResultWaitHandler
+ OBJC_IVAR_$_CUNANDataSession._pairingClient
+ OBJC_IVAR_$_CUNANDataSession._peerMACAddressData
+ OBJC_IVAR_$_CUNANPublisher._pairingClient
+ OBJC_IVAR_$_CUSPAKEProver._rfc9383
+ OBJC_IVAR_$_CUSPAKEVerifier._rfc9383
+ OBJC_IVAR_$_CUSystemMonitor._monitorID
+ OBJC_IVAR_$_CUSystemMonitorImp._monitorID
+ OBJC_IVAR_$_CUUserNotificationCustomAction._index
+ OBJC_IVAR_$_CUUserNotificationSession._actionsNextIndex
+ OBJC_IVAR_$_CUUserNotificationSession._mockActions
+ OBJC_IVAR_$_CUVoiceRequest._speechRequest
+ OBJC_IVAR_$_CUVoiceSession._speechSynthesizer
+ SiriTTSServiceLibrary.sLib
+ SiriTTSServiceLibrary.sOnce
+ WiFiAwareInternetSharingConfigurationFunction.4763
+ WiFiAwarePairingMetadataFunction.4754
+ WiFiPeerToPeerLibrary.sLib.4699
+ WiFiPeerToPeerLibrary.sLib.5035
+ WiFiPeerToPeerLibrary.sLib.9851
+ WiFiPeerToPeerLibrary.sOnce.4694
+ WiFiPeerToPeerLibrary.sOnce.5031
+ WiFiPeerToPeerLibrary.sOnce.9850
+ _AFPreferencesFunction
+ _AVAudioSessionFunction
+ _AWDLTrafficRegistrationServiceContinuityRealTimeGroupFunction
+ _BonjourBrowser_SetNANMockID
+ _CBAdvertisementDataIsExtendedFunction
+ _CBAdvertisementDataLeBluetoothDeviceAddressKeyFunction
+ _CBAdvertisementDataNonAppleMfgKeyFunction
+ _CBOptionUseCaseFunction
+ _NetTransportFinalize.11801
+ _NetTransportFinalize.11809
+ _NetTransportInitialize.11802
+ _NetTransportInitialize.11812
+ _NetTransportRead.11798
+ _NetTransportRead.11811
+ _NetTransportWriteV.11797
+ _NetTransportWriteV.11810
+ _SecTrustCopyKey
+ _SiriTTSDaemonSessionFunction
+ _SiriTTSSpeechRequestFunction
+ _SiriTTSSynthesisVoiceFunction
+ __34-[CUSystemMonitorImp _manateeRead]_block_invoke.180
+ __34-[CUSystemMonitorImp _manateeRead]_block_invoke_2.183
+ __39-[CUSystemMonitorImp _regionMonitorGet]_block_invoke.285
+ __40-[CUSystemMonitorImp _familyGetMembers:]_block_invoke.143
+ __40-[CUSystemMonitorImp _familyGetMembers:]_block_invoke_2.146
+ __40-[CUVoiceSession _processQueuedRequests]_block_invoke.67
+ __42-[CUSystemMonitor activateWithCompletion:]_block_invoke.820
+ __42-[CUSystemMonitor activateWithCompletion:]_block_invoke.821
+ __43-[CUSystemMonitorImp _meDeviceMonitorStart]_block_invoke.190
+ __43-[CUSystemMonitorImp _meDeviceMonitorStart]_block_invoke.194
+ __43-[CUSystemMonitorImp _meDeviceMonitorStart]_block_invoke.198
+ __43-[CUSystemMonitorImp _meDeviceMonitorStart]_block_invoke.200
+ __43-[CUSystemMonitorImp _systemUIMonitorStart]_block_invoke.424
+ __43-[CUSystemMonitorImp _systemUIMonitorStart]_block_invoke.431
+ __47-[CUHomeKitManager _findPairedPeerWithContext:]_block_invoke.223
+ __47-[CUHomeKitManager _findPairedPeerWithContext:]_block_invoke.229
+ __47-[CUHomeKitManager _findPairedPeerWithContext:]_block_invoke_2.230
+ __47-[CUSystemMonitorImp _firstUnlockMonitorCheck:]_block_invoke.437
+ __47-[CUSystemMonitorImp _firstUnlockMonitorCheck:]_block_invoke.442
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.226
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.228
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.236
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.243
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.250
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_2.239
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_2.246
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_2.253
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_3.242
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_3.249
+ __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_3.256
+ __49-[CUSystemMonitorImp _powerUnlimitedMonitorStart]_block_invoke.266
+ __49-[CUUserNotificationSession _runRequestAddStart:]_block_invoke.83
+ __51-[CUSystemMonitorImp _bluetoothAddressMonitorStart]_block_invoke.104
+ __52-[CUSystemMonitorImp _locationsOfInterestDidChange:]_block_invoke.305
+ __66-[CUNANDataSession generateStatisticsReportWithCompletionHandler:]_block_invoke.44
+ __66-[CUNANDataSession generateStatisticsReportWithCompletionHandler:]_block_invoke_2.45
+ __AVFoundationLibrary_block_invoke.9324
+ __AccountsLibrary_block_invoke.8116
+ __AppleAccountLibrary_block_invoke.8119
+ __AudioUnitLibrary_block_invoke.568
+ __AuthKitLibrary_block_invoke.8105
+ __Block_byref_object_copy_.10391
+ __Block_byref_object_copy_.10899
+ __Block_byref_object_copy_.12291
+ __Block_byref_object_copy_.1883
+ __Block_byref_object_copy_.2468
+ __Block_byref_object_copy_.3914
+ __Block_byref_object_copy_.4024
+ __Block_byref_object_copy_.4704
+ __Block_byref_object_copy_.5057
+ __Block_byref_object_copy_.5576
+ __Block_byref_object_copy_.5907
+ __Block_byref_object_copy_.8841
+ __Block_byref_object_dispose_.10392
+ __Block_byref_object_dispose_.10900
+ __Block_byref_object_dispose_.12292
+ __Block_byref_object_dispose_.1884
+ __Block_byref_object_dispose_.2469
+ __Block_byref_object_dispose_.3915
+ __Block_byref_object_dispose_.4025
+ __Block_byref_object_dispose_.4705
+ __Block_byref_object_dispose_.5058
+ __Block_byref_object_dispose_.5577
+ __Block_byref_object_dispose_.5908
+ __Block_byref_object_dispose_.8842
+ __BonjourBrowser_NANEndpointRemove
+ __CoreAnalyticsLibrary_block_invoke.8525
+ __CoreAudioLibrary_block_invoke.553
+ __CoreBluetoothLibrary_block_invoke.1081
+ __CoreBluetoothLibrary_block_invoke.1239
+ __CoreBluetoothLibrary_block_invoke.1876
+ __CoreHAPLibrary_block_invoke.5626
+ __CoreServicesLibrary_block_invoke.13373
+ __CoreServicesLibrary_block_invoke.733
+ __CoreServicesLibrary_block_invoke.8148
+ __CoreWLANLibrary_block_invoke.14112
+ __IOBluetoothLibrary_block_invoke.1836
+ __MobileDeviceLibrary_block_invoke.4062
+ __WiFiPeerToPeerLibrary_block_invoke.4697
+ __WiFiPeerToPeerLibrary_block_invoke.5033
+ __WiFiPeerToPeerLibrary_block_invoke.9854
+ ___30-[CUVoiceSession stopSpeaking]_block_invoke
+ ___40-[CUVoiceSession _processQueuedRequests]_block_invoke
+ ___52-[CUUserNotificationSession _updateActionCategories]_block_invoke_2
+ ___AssistantServicesLibrary_block_invoke
+ ___BonjourBrowser_NANEnsureStarted_block_invoke.152
+ ___BonjourBrowser_NANEnsureStarted_block_invoke.156
+ ___CoreUtilsShimsLibrary_block_invoke
+ ___SiriTTSServiceLibrary_block_invoke
+ ___block_descriptor_32_e11_q24?0816l
+ ___block_descriptor_40_e8_32s_e47_v32?0"CUUserNotificationCustomAction"8Q16^B24l
+ ___block_descriptor_64_e8_32s40s48bs_e40_v24?0"HMFPairingIdentity"8"NSError"16l
+ ___block_descriptor_80_e8_32s40s48s56s64bs_e5_v8?0l
+ ___initValAWDLTrafficRegistrationServiceContinuityRealTimeGroup_block_invoke
+ ___initValCBAdvertisementDataIsExtended_block_invoke
+ ___initValCBAdvertisementDataLeBluetoothDeviceAddressKey_block_invoke
+ ___initValCBAdvertisementDataNonAppleMfgKey_block_invoke
+ ___initValCBOptionUseCase_block_invoke
+ __block_descriptor_tmp.11614
+ __block_descriptor_tmp.14200
+ __block_descriptor_tmp.334
+ __block_descriptor_tmp.5.14209
+ __block_descriptor_tmp.560
+ __block_descriptor_tmp.7.11620
+ __block_literal_global.10188
+ __block_literal_global.10426
+ __block_literal_global.10478
+ __block_literal_global.107
+ __block_literal_global.1077
+ __block_literal_global.10843
+ __block_literal_global.1114
+ __block_literal_global.1118
+ __block_literal_global.1121
+ __block_literal_global.1124
+ __block_literal_global.1127
+ __block_literal_global.1131
+ __block_literal_global.1136
+ __block_literal_global.11395
+ __block_literal_global.1144
+ __block_literal_global.1155
+ __block_literal_global.11567
+ __block_literal_global.11626
+ __block_literal_global.1163
+ __block_literal_global.1166
+ __block_literal_global.1169
+ __block_literal_global.1172
+ __block_literal_global.1177
+ __block_literal_global.1183
+ __block_literal_global.1187
+ __block_literal_global.119
+ __block_literal_global.1191
+ __block_literal_global.1195
+ __block_literal_global.1199
+ __block_literal_global.1205
+ __block_literal_global.1208
+ __block_literal_global.121
+ __block_literal_global.1211
+ __block_literal_global.1214
+ __block_literal_global.1219
+ __block_literal_global.1226
+ __block_literal_global.1229
+ __block_literal_global.1232
+ __block_literal_global.1235
+ __block_literal_global.1235.8063
+ __block_literal_global.1238
+ __block_literal_global.131
+ __block_literal_global.131.9342
+ __block_literal_global.13248
+ __block_literal_global.133
+ __block_literal_global.137
+ __block_literal_global.14105
+ __block_literal_global.14203
+ __block_literal_global.145
+ __block_literal_global.148
+ __block_literal_global.157
+ __block_literal_global.160
+ __block_literal_global.1616
+ __block_literal_global.162
+ __block_literal_global.164
+ __block_literal_global.164.8143
+ __block_literal_global.166
+ __block_literal_global.170
+ __block_literal_global.178
+ __block_literal_global.1814
+ __block_literal_global.182
+ __block_literal_global.182.9483
+ __block_literal_global.185
+ __block_literal_global.185.9506
+ __block_literal_global.189
+ __block_literal_global.189.9481
+ __block_literal_global.193
+ __block_literal_global.196
+ __block_literal_global.202
+ __block_literal_global.205
+ __block_literal_global.208
+ __block_literal_global.208.8129
+ __block_literal_global.210
+ __block_literal_global.211
+ __block_literal_global.212
+ __block_literal_global.214
+ __block_literal_global.22
+ __block_literal_global.220
+ __block_literal_global.222
+ __block_literal_global.224
+ __block_literal_global.230
+ __block_literal_global.238
+ __block_literal_global.241
+ __block_literal_global.245
+ __block_literal_global.248
+ __block_literal_global.252
+ __block_literal_global.255
+ __block_literal_global.2567
+ __block_literal_global.258
+ __block_literal_global.260.10877
+ __block_literal_global.262.8124
+ __block_literal_global.264
+ __block_literal_global.268
+ __block_literal_global.270
+ __block_literal_global.2706
+ __block_literal_global.281
+ __block_literal_global.283
+ __block_literal_global.294
+ __block_literal_global.296
+ __block_literal_global.2968
+ __block_literal_global.312
+ __block_literal_global.316.8085
+ __block_literal_global.317
+ __block_literal_global.3175
+ __block_literal_global.320
+ __block_literal_global.331
+ __block_literal_global.334
+ __block_literal_global.343
+ __block_literal_global.357
+ __block_literal_global.359
+ __block_literal_global.361
+ __block_literal_global.365.9103
+ __block_literal_global.367
+ __block_literal_global.368
+ __block_literal_global.369
+ __block_literal_global.371
+ __block_literal_global.3804
+ __block_literal_global.381
+ __block_literal_global.388.9861
+ __block_literal_global.389
+ __block_literal_global.391
+ __block_literal_global.394
+ __block_literal_global.397
+ __block_literal_global.400
+ __block_literal_global.403
+ __block_literal_global.403.9859
+ __block_literal_global.4057
+ __block_literal_global.406
+ __block_literal_global.409
+ __block_literal_global.415
+ __block_literal_global.417
+ __block_literal_global.418
+ __block_literal_global.42.11554
+ __block_literal_global.434
+ __block_literal_global.436
+ __block_literal_global.437
+ __block_literal_global.4388
+ __block_literal_global.439
+ __block_literal_global.439.8049
+ __block_literal_global.44.8198
+ __block_literal_global.442
+ __block_literal_global.445
+ __block_literal_global.449
+ __block_literal_global.451
+ __block_literal_global.471
+ __block_literal_global.4721
+ __block_literal_global.477
+ __block_literal_global.493
+ __block_literal_global.4949
+ __block_literal_global.499
+ __block_literal_global.503
+ __block_literal_global.547
+ __block_literal_global.5639
+ __block_literal_global.6427
+ __block_literal_global.6785
+ __block_literal_global.70.8200
+ __block_literal_global.7192
+ __block_literal_global.7467
+ __block_literal_global.770
+ __block_literal_global.7836
+ __block_literal_global.786
+ __block_literal_global.802
+ __block_literal_global.8196
+ __block_literal_global.825
+ __block_literal_global.84.8201
+ __block_literal_global.8492
+ __block_literal_global.9148
+ __block_literal_global.9335
+ __block_literal_global.9509
+ __block_literal_global.954
+ __block_literal_global.9813
+ __initValCBAdvertisementDataManufacturerDataKey_block_invoke.1246
+ __initValCBManagerIsPrivilegedDaemonKey_block_invoke.1269
+ __initValCBManagerNeedsRestrictedStateOperation_block_invoke.1287
+ __logger_block_invoke.11571
+ __logger_block_invoke.14211
+ __logger_block_invoke.4681
+ __logger_block_invoke.4953
+ __logger_block_invoke.7196
+ __logger_block_invoke.7471
+ __logger_block_invoke.8044
+ __logger_block_invoke.9798
+ _ccspake_reduce_w_RFC9383
+ _classAFPreferences
+ _classAVAudioSession
+ _classSiriTTSDaemonSession
+ _classSiriTTSSpeechRequest
+ _classSiriTTSSynthesisVoice
+ _constantValAWDLTrafficRegistrationServiceContinuityRealTimeGroup
+ _constantValCBAdvertisementDataIsExtended
+ _constantValCBAdvertisementDataLeBluetoothDeviceAddressKey
+ _constantValCBAdvertisementDataNonAppleMfgKey
+ _constantValCBOptionUseCase
+ _getAFPreferencesClass
+ _getAVAudioSessionClass
+ _getAWDLTrafficRegistrationServiceContinuityRealTimeGroup
+ _getCBAdvertisementDataIsExtended
+ _getCBAdvertisementDataLeBluetoothDeviceAddressKey
+ _getCBAdvertisementDataNonAppleMfgKey
+ _getCBOptionUseCase
+ _getSiriTTSDaemonSessionClass
+ _getSiriTTSSpeechRequestClass
+ _getSiriTTSSynthesisVoiceClass
+ _initAFPreferences
+ _initAVAudioSession
+ _initSiriTTSDaemonSession
+ _initSiriTTSSpeechRequest
+ _initSiriTTSSynthesisVoice
+ _initValAWDLTrafficRegistrationServiceContinuityRealTimeGroup
+ _initValCBAdvertisementDataIsExtended
+ _initValCBAdvertisementDataLeBluetoothDeviceAddressKey
+ _initValCBAdvertisementDataNonAppleMfgKey
+ _initValCBOptionUseCase
+ _objc_msgSend$_processQueuedRequests
+ _objc_msgSend$cancelWithRequest:
+ _objc_msgSend$enumerateObjectsUsingBlock:
+ _objc_msgSend$index
+ _objc_msgSend$initWithLanguage:name:
+ _objc_msgSend$initWithPasswordPtr:passwordLength:rfc9383:
+ _objc_msgSend$initWithText:voice:
+ _objc_msgSend$outputVoice
+ _objc_msgSend$setCategory:mode:routeSharingPolicy:options:error:
+ _objc_msgSend$setDidStartSpeaking:
+ _objc_msgSend$setDisableCompactVoice:
+ _objc_msgSend$setIndex:
+ _objc_msgSend$setMockID:
+ _objc_msgSend$setOwner:
+ _objc_msgSend$setPlaybackVolume:
+ _objc_msgSend$setPrivacySensitive:
+ _objc_msgSend$setSpeechRequest:
+ _objc_msgSend$sharedPreferences
+ _objc_msgSend$sortedArrayUsingComparator:
+ _objc_msgSend$speakWithSpeechRequest:didFinish:
+ _objc_msgSend$speechRequest
+ _objc_msgSend$text
+ _softLinkOnceAWDLTrafficRegistrationServiceContinuityRealTimeGroup
+ _softLinkOnceCBAdvertisementDataIsExtended
+ _softLinkOnceCBAdvertisementDataLeBluetoothDeviceAddressKey
+ _softLinkOnceCBAdvertisementDataNonAppleMfgKey
+ _softLinkOnceCBOptionUseCase
+ classACAccountStore.8112
+ classAKAccountManager.8101
+ classCBCentralManager.1293
+ classCBCentralManager.1880
+ classCBPeripheralManager.1872
+ classCWWiFiClient.14107
+ classHAPSystemKeychainStore.5622
+ classIOBluetoothDevice.1832
+ classWiFiAwareInternetSharingConfiguration.4761
+ classWiFiAwarePairingMetadata.4752
+ constantValCBAdvertisementDataManufacturerDataKey.1244
+ constantValCBManagerIsPrivilegedDaemonKey.1267
+ constantValCBManagerNeedsRestrictedStateOperation.1285
+ gCFArrayType.12070
+ gCFBooleanType.12071
+ gCFDataType.12072
+ gCFDateType.12073
+ gCFDictionaryType.12074
+ gCFNumberType.12069
+ gCFStringType.12075
+ getACAccountStoreClass.8108
+ getAKAccountManagerClass.8096
+ getCBAdvertisementDataManufacturerDataKey.1240
+ getCBCentralManagerClass.1272
+ getCBCentralManagerClass.1862
+ getCBManagerIsPrivilegedDaemonKey.1263
+ getCBManagerNeedsRestrictedStateOperation.1273
+ getCBPeripheralManagerClass.1864
+ getCWWiFiClientClass.14089
+ getHAPSystemKeychainStoreClass.5618
+ getIOBluetoothDeviceClass.1813
+ getWiFiAwareInternetSharingConfigurationClass.4731
+ getWiFiAwarePairingMetadataClass.4737
+ initACAccountStore.8110
+ initAKAccountManager.8099
+ initAMDeviceConnect.4076
+ initAMDeviceCopyValue.4070
+ initAMDeviceCreateCopy.4164
+ initAMDeviceDisconnect.4055
+ initAMDeviceStartSession.4074
+ initAMDeviceStopSession.4065
+ initAnalyticsSendEvent.8507
+ initAudioObjectGetPropertyData.545
+ initAudioUnitGetParameter.571
+ initAudioUnitSetParameter.563
+ initCBCentralManager.1292
+ initCBCentralManager.1879
+ initCBPeripheralManager.1870
+ initCWWiFiClient.14103
+ initHAPSystemKeychainStore.5620
+ initIOBluetoothDevice.1830
+ initIOBluetoothRegisterForNotifications.1868
+ initIOBluetoothRemoveRegistrationForNotifications.1859
+ initValCBAdvertisementDataManufacturerDataKey.1242
+ initValCBManagerIsPrivilegedDaemonKey.1265
+ initValCBManagerNeedsRestrictedStateOperation.1283
+ initWiFiAwareInternetSharingConfiguration.4759
+ initWiFiAwarePairingMetadata.4750
+ logger.11520
+ logger.4677
+ logger.4946
+ logger.7189
+ logger.7463
+ logger.8037
+ logger.9793
+ sCUOSLogCreateOnce_logger.11566
+ sCUOSLogCreateOnce_logger.14204
+ sCUOSLogCreateOnce_logger.4678
+ sCUOSLogCreateOnce_logger.4948
+ sCUOSLogCreateOnce_logger.7191
+ sCUOSLogCreateOnce_logger.7466
+ sCUOSLogCreateOnce_logger.8041
+ sCUOSLogCreateOnce_logger.9795
+ sCUOSLogHandle_logger.11568
+ sCUOSLogHandle_logger.14205
+ sCUOSLogHandle_logger.4679
+ sCUOSLogHandle_logger.4950
+ sCUOSLogHandle_logger.7193
+ sCUOSLogHandle_logger.7468
+ sCUOSLogHandle_logger.8042
+ sCUOSLogHandle_logger.9796
+ softLinkAMDeviceConnect.4037
+ softLinkAMDeviceCopyValue.4046
+ softLinkAMDeviceCreateCopy.4144
+ softLinkAMDeviceDisconnect.4051
+ softLinkAMDeviceStartSession.4039
+ softLinkAMDeviceStopSession.4050
+ softLinkAnalyticsSendEvent.8504
+ softLinkAudioObjectGetPropertyData.543
+ softLinkAudioUnitGetParameter.559
+ softLinkAudioUnitSetParameter.561
+ softLinkIOBluetoothRegisterForNotifications.1866
+ softLinkIOBluetoothRemoveRegistrationForNotifications.1848
+ softLinkOnceCBAdvertisementDataManufacturerDataKey.1243
+ softLinkOnceCBManagerIsPrivilegedDaemonKey.1266
+ softLinkOnceCBManagerNeedsRestrictedStateOperation.1284
- -[CUFileClient .cxx_destruct]
- -[CUFileClient _activateWithCompletion:]
- -[CUFileClient _completeQuery:response:error:]
- -[CUFileClient _invalidate]
- -[CUFileClient _invalidated]
- -[CUFileClient _reportError:where:]
- -[CUFileClient _runCLinkActivate]
- -[CUFileClient _runPrepare]
- -[CUFileClient _runQueries]
- -[CUFileClient _runQueryResponse:query:error:]
- -[CUFileClient _runSendQuery:]
- -[CUFileClient _runSessionStartRequest]
- -[CUFileClient _runSessionStartResponse:error:]
- -[CUFileClient _run]
- -[CUFileClient _sendKeepAlive:]
- -[CUFileClient _sendSessionStop]
- -[CUFileClient _sessionTimerFired]
- -[CUFileClient activateWithCompletion:]
- -[CUFileClient dealloc]
- -[CUFileClient destinationID]
- -[CUFileClient dispatchQueue]
- -[CUFileClient init]
- -[CUFileClient invalidate]
- -[CUFileClient invalidationHandler]
- -[CUFileClient label]
- -[CUFileClient performQuery:]
- -[CUFileClient serviceType]
- -[CUFileClient setDestinationID:]
- -[CUFileClient setDispatchQueue:]
- -[CUFileClient setInvalidationHandler:]
- -[CUFileClient setLabel:]
- -[CUFileClient setServiceType:]
- -[CUFileItem description]
- -[CUFileItem encodeWithDictionary:]
- -[CUFileItem initWithDictionary:error:]
- -[CUFileItem setName:]
- -[CUFileItem setSize:]
- -[CUFileItem setType:]
- -[CUFileQuery .cxx_destruct]
- -[CUFileQuery completionHandler]
- -[CUFileQuery description]
- -[CUFileQuery encodeWithDictionary:]
- -[CUFileQuery initWithDictionary:error:]
- -[CUFileQuery path]
- -[CUFileQuery setCompletionHandler:]
- -[CUFileQuery setPath:]
- -[CUFileResponse .cxx_destruct]
- -[CUFileResponse description]
- -[CUFileResponse encodeWithDictionary:]
- -[CUFileResponse fileItems]
- -[CUFileResponse flags]
- -[CUFileResponse initWithDictionary:error:]
- -[CUFileResponse setFileItems:]
- -[CUFileResponse setFlags:]
- -[CUFileServer .cxx_destruct]
- -[CUFileServer _activateWithCompletion:]
- -[CUFileServer _handleKeepAlive:responseHandler:]
- -[CUFileServer _handleQuery:responseHandler:]
- -[CUFileServer _handleQuery:session:]
- -[CUFileServer _handleRequestFiles:responseHandler:]
- -[CUFileServer _handleSessionStart:responseHandler:]
- -[CUFileServer _handleSessionStop:responseHandler:]
- -[CUFileServer _invalidate]
- -[CUFileServer _invalidated]
- -[CUFileServer _sessionInvalidate:]
- -[CUFileServer _sessionTimerFired]
- -[CUFileServer _update]
- -[CUFileServer activateWithCompletion:]
- -[CUFileServer dealloc]
- -[CUFileServer dispatchQueue]
- -[CUFileServer init]
- -[CUFileServer invalidate]
- -[CUFileServer invalidationHandler]
- -[CUFileServer label]
- -[CUFileServer rootDirectoryURL]
- -[CUFileServer serviceType]
- -[CUFileServer setDispatchQueue:]
- -[CUFileServer setInvalidationHandler:]
- -[CUFileServer setLabel:]
- -[CUFileServer setRootDirectoryURL:]
- -[CUFileServer setServiceType:]
- -[CUFileServerSession dirStream]
- -[CUFileServerSession lastRequestTicks]
- -[CUFileServerSession sessionID]
- -[CUFileServerSession setDirStream:]
- -[CUFileServerSession setLastRequestTicks:]
- -[CUFileServerSession setSessionID:]
- -[CUSPAKEProver initWithPasswordCString:]
- -[CUSPAKEProver initWithPasswordPtr:passwordLength:]
- -[CUSPAKEProver initWithPasswordString:]
- -[CUSPAKEVerifier initWithPasswordCString:]
- -[CUSPAKEVerifier initWithPasswordPtr:passwordLength:]
- -[CUSPAKEVerifier initWithPasswordString:]
- ACAccountStoreFunction.7960
- AKAccountManagerFunction.7945
- AccountsLibrary.sLib.7963
- AccountsLibrary.sOnce.7957
- AppleAccountLibrary.sLib.7966
- AppleAccountLibrary.sOnce.7953
- AudioUnitLibrary.sLib.563
- AudioUnitLibrary.sOnce.562
- AuthKitLibrary.sLib.7948
- AuthKitLibrary.sOnce.7942
- CBCentralManagerFunction.1300
- CBCentralManagerFunction.1873
- CBManagerIsPrivilegedDaemonKeyFunction.1276
- CBManagerNeedsRestrictedStateOperationFunction.1295
- CBPeripheralManagerFunction.1865
- CWWiFiClientFunction.14250
- CoreAnalyticsLibrary.sLib.8409
- CoreAnalyticsLibrary.sOnce.8407
- CoreAudioLibrary.sLib.546
- CoreAudioLibrary.sOnce.544
- CoreBluetoothLibrary.sLib.1084
- CoreBluetoothLibrary.sLib.1249
- CoreBluetoothLibrary.sLib.1868
- CoreBluetoothLibrary.sOnce.1082
- CoreBluetoothLibrary.sOnce.1247
- CoreBluetoothLibrary.sOnce.1862
- CoreHAPLibrary.sLib.5718
- CoreHAPLibrary.sOnce.5711
- CoreServicesLibrary.sLib.13457
- CoreServicesLibrary.sLib.729
- CoreServicesLibrary.sLib.8051
- CoreServicesLibrary.sOnce.13456
- CoreServicesLibrary.sOnce.727
- CoreServicesLibrary.sOnce.8050
- CoreUtilsUILibrary.sLib
- CoreUtilsUILibrary.sOnce
- CoreWLANLibrary.sLib.14255
- CoreWLANLibrary.sOnce.14245
- GCC_except_table1206
- GCC_except_table1287
- GCC_except_table1293
- GCC_except_table1294
- GCC_except_table1297
- GCC_except_table1370
- GCC_except_table1371
- GCC_except_table1402
- GCC_except_table1405
- GCC_except_table1411
- GCC_except_table1416
- GCC_except_table1419
- GCC_except_table1469
- GCC_except_table1470
- GCC_except_table1507
- GCC_except_table1538
- GCC_except_table1561
- GCC_except_table1563
- GCC_except_table1568
- GCC_except_table1580
- GCC_except_table1582
- GCC_except_table1594
- GCC_except_table2081
- GCC_except_table2121
- GCC_except_table2151
- GCC_except_table2322
- GCC_except_table2323
- GCC_except_table2346
- GCC_except_table2386
- GCC_except_table2461
- GCC_except_table2485
- GCC_except_table2526
- GCC_except_table2589
- GCC_except_table2590
- GCC_except_table2592
- GCC_except_table2593
- GCC_except_table2595
- GCC_except_table2600
- GCC_except_table2603
- GCC_except_table2606
- GCC_except_table2609
- GCC_except_table2612
- GCC_except_table2619
- GCC_except_table2622
- GCC_except_table2691
- GCC_except_table3011
- GCC_except_table3012
- GCC_except_table3071
- GCC_except_table3142
- GCC_except_table3146
- GCC_except_table3190
- GCC_except_table3193
- GCC_except_table3194
- GCC_except_table3196
- GCC_except_table3480
- GCC_except_table3916
- GCC_except_table4211
- GCC_except_table4219
- GCC_except_table4227
- GCC_except_table4379
- GCC_except_table4383
- GCC_except_table4385
- GCC_except_table4387
- GCC_except_table4410
- GCC_except_table4484
- GCC_except_table4489
- GCC_except_table4491
- GCC_except_table4493
- GCC_except_table4495
- GCC_except_table4499
- GCC_except_table4501
- GCC_except_table4513
- GCC_except_table4520
- GCC_except_table4522
- GCC_except_table4525
- GCC_except_table4529
- GCC_except_table4534
- GCC_except_table4544
- GCC_except_table4546
- GCC_except_table4550
- GCC_except_table4553
- GCC_except_table4560
- GCC_except_table4574
- GCC_except_table4578
- GCC_except_table5198
- GCC_except_table5207
- GCC_except_table5275
- GCC_except_table5286
- GCC_except_table5296
- GCC_except_table5305
- GCC_except_table5568
- GCC_except_table5569
- GCC_except_table5582
- GCC_except_table661
- GCC_except_table748
- GCC_except_table763
- GCC_except_table765
- GCC_except_table967
- HAPSystemKeychainStoreFunction.5715
- IOBluetoothDeviceFunction.1825
- IOBluetoothLibrary.sLib.1828
- IOBluetoothLibrary.sOnce.1822
- MobileDeviceLibrary.sLib.4149
- MobileDeviceLibrary.sOnce.4147
- OBJC_IVAR_$_CUFileClient._activateCalled
- OBJC_IVAR_$_CUFileClient._activateCompletion
- OBJC_IVAR_$_CUFileClient._clinkActivated
- OBJC_IVAR_$_CUFileClient._clinkClient
- OBJC_IVAR_$_CUFileClient._currentQuery
- OBJC_IVAR_$_CUFileClient._destinationID
- OBJC_IVAR_$_CUFileClient._dispatchQueue
- OBJC_IVAR_$_CUFileClient._invalidateCalled
- OBJC_IVAR_$_CUFileClient._invalidateDone
- OBJC_IVAR_$_CUFileClient._invalidationHandler
- OBJC_IVAR_$_CUFileClient._label
- OBJC_IVAR_$_CUFileClient._lastRequestTicks
- OBJC_IVAR_$_CUFileClient._queryArray
- OBJC_IVAR_$_CUFileClient._serviceType
- OBJC_IVAR_$_CUFileClient._sessionID
- OBJC_IVAR_$_CUFileClient._sessionTimer
- OBJC_IVAR_$_CUFileClient._state
- OBJC_IVAR_$_CUFileClient._ucat
- OBJC_IVAR_$_CUFileQuery._completionHandler
- OBJC_IVAR_$_CUFileQuery._path
- OBJC_IVAR_$_CUFileResponse._fileItems
- OBJC_IVAR_$_CUFileResponse._flags
- OBJC_IVAR_$_CUFileServer._activateCalled
- OBJC_IVAR_$_CUFileServer._clinkClient
- OBJC_IVAR_$_CUFileServer._dispatchQueue
- OBJC_IVAR_$_CUFileServer._invalidateCalled
- OBJC_IVAR_$_CUFileServer._invalidateDone
- OBJC_IVAR_$_CUFileServer._invalidationHandler
- OBJC_IVAR_$_CUFileServer._ioQueue
- OBJC_IVAR_$_CUFileServer._label
- OBJC_IVAR_$_CUFileServer._lastSessionID
- OBJC_IVAR_$_CUFileServer._rootDirectoryURL
- OBJC_IVAR_$_CUFileServer._rootPath
- OBJC_IVAR_$_CUFileServer._serviceType
- OBJC_IVAR_$_CUFileServer._sessionMap
- OBJC_IVAR_$_CUFileServer._sessionTimer
- OBJC_IVAR_$_CUFileServer._ucat
- OBJC_IVAR_$_CUFileServerSession._dirPath
- OBJC_IVAR_$_CUFileServerSession._dirStream
- OBJC_IVAR_$_CUFileServerSession._lastRequestTicks
- OBJC_IVAR_$_CUFileServerSession._sessionID
- RapportLibrary.sLib.5735
- RapportLibrary.sOnce.5729
- WiFiAwareInternetSharingConfigurationFunction.4851
- WiFiAwarePairingMetadataFunction.4840
- WiFiPeerToPeerLibrary.sLib.4787
- WiFiPeerToPeerLibrary.sLib.5126
- WiFiPeerToPeerLibrary.sLib.9702
- WiFiPeerToPeerLibrary.sOnce.4782
- WiFiPeerToPeerLibrary.sOnce.5121
- WiFiPeerToPeerLibrary.sOnce.9701
- _NetTransportFinalize.11816
- _NetTransportFinalize.11824
- _NetTransportInitialize.11817
- _NetTransportInitialize.11827
- _NetTransportRead.11813
- _NetTransportRead.11826
- _NetTransportWriteV.11812
- _NetTransportWriteV.11825
- _OBJC_CLASS_$_CUFileClient
- _OBJC_CLASS_$_CUFileQuery
- _OBJC_CLASS_$_CUFileResponse
- _OBJC_CLASS_$_CUFileServer
- _OBJC_CLASS_$_CUFileServerSession
- _OBJC_METACLASS_$_CUFileClient
- _OBJC_METACLASS_$_CUFileQuery
- _OBJC_METACLASS_$_CUFileResponse
- _OBJC_METACLASS_$_CUFileServer
- _OBJC_METACLASS_$_CUFileServerSession
- _ParseEscapedString
- _RPCompanionLinkClientFunction
- _RPCompanionLinkDeviceFunction
- _RPOptionTimeoutSecondsFunction
- _SecTrustCopyPublicKey
- _SerialStreamCreate
- _SerialStreamGetTypeID
- _SerialStreamInvalidate
- _SerialStreamRead
- _SerialStreamReadLine
- _SerialStreamReadLineSync
- _SerialStreamReadSync
- _SerialStreamSetConfig
- _SerialStreamSetDispatchQueue
- _SerialStreamWrite
- _SerialStreamWriteSync
- __37-[CUFileServer _handleQuery:session:]_block_invoke.224
- __40-[CUFileServer _activateWithCompletion:]_block_invoke.181
- __40-[CUFileServer _activateWithCompletion:]_block_invoke_2.182
- __40-[CUFileServer _activateWithCompletion:]_block_invoke_3.184
- __43-[CUSystemMonitorImp _meDeviceMonitorStart]_block_invoke.252
- __43-[CUSystemMonitorImp _meDeviceMonitorStart]_block_invoke.257
- __43-[CUSystemMonitorImp _meDeviceMonitorStart]_block_invoke_2.260
- __43-[CUSystemMonitorImp _systemUIMonitorStart]_block_invoke.579
- __45-[CUFileServer _handleQuery:responseHandler:]_block_invoke.210
- __47-[CUHomeKitManager _findPairedPeerWithContext:]_block_invoke.221
- __47-[CUHomeKitManager _findPairedPeerWithContext:]_block_invoke.227
- __47-[CUHomeKitManager _findPairedPeerWithContext:]_block_invoke_2.228
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.304
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.306
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.314
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.321
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke.328
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_2.317
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_2.324
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_2.331
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_3.320
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_3.327
- __47-[CUSystemMonitorImp _netInterfaceMonitorStart]_block_invoke_3.334
- __49-[CUUserNotificationSession _runRequestAddStart:]_block_invoke.74
- __66-[CUNANDataSession generateStatisticsReportWithCompletionHandler:]_block_invoke.42
- __66-[CUNANDataSession generateStatisticsReportWithCompletionHandler:]_block_invoke_2.43
- __AccountsLibrary_block_invoke.7962
- __AppleAccountLibrary_block_invoke.7965
- __AudioUnitLibrary_block_invoke.566
- __AuthKitLibrary_block_invoke.7947
- __Block_byref_object_copy_.10243
- __Block_byref_object_copy_.10751
- __Block_byref_object_copy_.12393
- __Block_byref_object_copy_.1874
- __Block_byref_object_copy_.2469
- __Block_byref_object_copy_.2723
- __Block_byref_object_copy_.4008
- __Block_byref_object_copy_.4114
- __Block_byref_object_copy_.4792
- __Block_byref_object_copy_.5148
- __Block_byref_object_copy_.5664
- __Block_byref_object_copy_.6001
- __Block_byref_object_copy_.8754
- __Block_byref_object_dispose_.10244
- __Block_byref_object_dispose_.10752
- __Block_byref_object_dispose_.12394
- __Block_byref_object_dispose_.1875
- __Block_byref_object_dispose_.2470
- __Block_byref_object_dispose_.2724
- __Block_byref_object_dispose_.4009
- __Block_byref_object_dispose_.4115
- __Block_byref_object_dispose_.4793
- __Block_byref_object_dispose_.5149
- __Block_byref_object_dispose_.5665
- __Block_byref_object_dispose_.6002
- __Block_byref_object_dispose_.8755
- __CoreAnalyticsLibrary_block_invoke.8442
- __CoreAudioLibrary_block_invoke.551
- __CoreBluetoothLibrary_block_invoke.1087
- __CoreBluetoothLibrary_block_invoke.1252
- __CoreBluetoothLibrary_block_invoke.1867
- __CoreHAPLibrary_block_invoke.5717
- __CoreServicesLibrary_block_invoke.13460
- __CoreServicesLibrary_block_invoke.732
- __CoreServicesLibrary_block_invoke.8053
- __CoreWLANLibrary_block_invoke.14253
- __IOBluetoothLibrary_block_invoke.1827
- __MobileDeviceLibrary_block_invoke.4153
- __OBJC_$_INSTANCE_METHODS_CUFileClient
- __OBJC_$_INSTANCE_METHODS_CUFileQuery
- __OBJC_$_INSTANCE_METHODS_CUFileResponse
- __OBJC_$_INSTANCE_METHODS_CUFileServer
- __OBJC_$_INSTANCE_METHODS_CUFileServerSession
- __OBJC_$_INSTANCE_VARIABLES_CUFileClient
- __OBJC_$_INSTANCE_VARIABLES_CUFileQuery
- __OBJC_$_INSTANCE_VARIABLES_CUFileResponse
- __OBJC_$_INSTANCE_VARIABLES_CUFileServer
- __OBJC_$_INSTANCE_VARIABLES_CUFileServerSession
- __OBJC_$_PROP_LIST_CUFileClient
- __OBJC_$_PROP_LIST_CUFileQuery
- __OBJC_$_PROP_LIST_CUFileResponse
- __OBJC_$_PROP_LIST_CUFileServer
- __OBJC_$_PROP_LIST_CUFileServerSession
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CUDictionaryCodable
- __OBJC_$_PROTOCOL_METHOD_TYPES_CUDictionaryCodable
- __OBJC_CLASS_PROTOCOLS_$_CUFileClient
- __OBJC_CLASS_PROTOCOLS_$_CUFileItem
- __OBJC_CLASS_PROTOCOLS_$_CUFileQuery
- __OBJC_CLASS_PROTOCOLS_$_CUFileResponse
- __OBJC_CLASS_PROTOCOLS_$_CUFileServer
- __OBJC_CLASS_RO_$_CUFileClient
- __OBJC_CLASS_RO_$_CUFileQuery
- __OBJC_CLASS_RO_$_CUFileResponse
- __OBJC_CLASS_RO_$_CUFileServer
- __OBJC_CLASS_RO_$_CUFileServerSession
- __OBJC_LABEL_PROTOCOL_$_CUDictionaryCodable
- __OBJC_METACLASS_RO_$_CUFileClient
- __OBJC_METACLASS_RO_$_CUFileQuery
- __OBJC_METACLASS_RO_$_CUFileResponse
- __OBJC_METACLASS_RO_$_CUFileServer
- __OBJC_METACLASS_RO_$_CUFileServerSession
- __OBJC_PROTOCOL_$_CUDictionaryCodable
- __RapportLibrary_block_invoke.5733
- __SerialStreamReadLineSyncCompletion
- __SerialStreamReadSyncCompletion
- __SerialStreamWriteSyncCompletion
- __WiFiPeerToPeerLibrary_block_invoke.4785
- __WiFiPeerToPeerLibrary_block_invoke.5124
- __WiFiPeerToPeerLibrary_block_invoke.9705
- ___23-[CUFileServer _update]_block_invoke
- ___26-[CUFileClient invalidate]_block_invoke
- ___26-[CUFileServer invalidate]_block_invoke
- ___27-[CUFileClient _runPrepare]_block_invoke
- ___27-[CUFileServer _invalidate]_block_invoke
- ___29-[CUFileClient performQuery:]_block_invoke
- ___30-[CUFileClient _runSendQuery:]_block_invoke
- ___31-[CUFileClient _sendKeepAlive:]_block_invoke
- ___32-[CUFileClient _sendSessionStop]_block_invoke
- ___33-[CUFileClient _runCLinkActivate]_block_invoke
- ___33-[CUFileClient _runCLinkActivate]_block_invoke_2
- ___34-[CUSystemMonitorImp _manateeRead]_block_invoke_5
- ___34-[CUSystemMonitorImp _manateeRead]_block_invoke_6
- ___37-[CUFileServer _handleQuery:session:]_block_invoke
- ___37-[CUFileServer _handleQuery:session:]_block_invoke_2
- ___39-[CUFileClient _runSessionStartRequest]_block_invoke
- ___39-[CUFileClient activateWithCompletion:]_block_invoke
- ___39-[CUFileServer activateWithCompletion:]_block_invoke
- ___39-[CUSystemMonitorImp _regionMonitorGet]_block_invoke_2
- ___40-[CUFileClient _activateWithCompletion:]_block_invoke
- ___40-[CUFileServer _activateWithCompletion:]_block_invoke
- ___40-[CUFileServer _activateWithCompletion:]_block_invoke_2
- ___40-[CUFileServer _activateWithCompletion:]_block_invoke_3
- ___40-[CUFileServer _activateWithCompletion:]_block_invoke_4
- ___40-[CUFileServer _activateWithCompletion:]_block_invoke_5
- ___40-[CUSystemMonitorImp _familyGetMembers:]_block_invoke_3
- ___40-[CUSystemMonitorImp _familyGetMembers:]_block_invoke_4
- ___42-[CUSystemMonitor activateWithCompletion:]_block_invoke_2
- ___42-[CUSystemMonitor activateWithCompletion:]_block_invoke_3
- ___43-[CUSystemMonitorImp _meDeviceMonitorStart]_block_invoke_2
- ___43-[CUSystemMonitorImp _systemUIMonitorStart]_block_invoke_2
- ___45-[CUFileServer _handleQuery:responseHandler:]_block_invoke
- ___45-[CUFileServer _handleQuery:responseHandler:]_block_invoke_2
- ___47-[CUFileClient _runSessionStartResponse:error:]_block_invoke
- ___47-[CUSystemMonitorImp _firstUnlockMonitorCheck:]_block_invoke_3
- ___47-[CUSystemMonitorImp _firstUnlockMonitorCheck:]_block_invoke_4
- ___49-[CUFileServer _handleKeepAlive:responseHandler:]_block_invoke
- ___49-[CUSystemMonitorImp _powerUnlimitedMonitorStart]_block_invoke_3
- ___51-[CUFileServer _handleSessionStop:responseHandler:]_block_invoke
- ___51-[CUSystemMonitorImp _bluetoothAddressMonitorStart]_block_invoke_3
- ___52-[CUFileServer _handleRequestFiles:responseHandler:]_block_invoke
- ___52-[CUSystemMonitorImp _locationsOfInterestDidChange:]_block_invoke_2
- ___BonjourBrowser_NANEnsureStarted_block_invoke.150
- ___BonjourBrowser_NANEnsureStarted_block_invoke.154
- ___CoreUtilsUILibrary_block_invoke
- ___block_descriptor_40_e8_32bs_e36_v24?0"CUFileResponse"8"NSError"16l
- ___block_descriptor_40_e8_32s_e46_v32?0"NSNumber"8"CUFileServerSession"16^B24l
- ___block_descriptor_40_e8_32s_e51_v32?0"NSDictionary"8"NSDictionary"16"NSError"24l
- ___block_descriptor_40_e8_32s_e57_v32?0"NSString"8"CUUserNotificationCustomAction"16^B24l
- ___block_descriptor_40_e8_32s_e88_v32?0"NSDictionary"8"NSDictionary"16?<v?"NSDictionary""NSDictionary""NSError">24l
- ___block_descriptor_48_e8_32s40bs_e17_v16?0"NSError"8l
- ___block_descriptor_48_e8_32s40r_e5_v8?0l
- ___block_descriptor_48_e8_32s40s_e51_v32?0"NSDictionary"8"NSDictionary"16"NSError"24l
- ___block_descriptor_56_e8_32s40bs_e40_v24?0"HMFPairingIdentity"8"NSError"16l
- ___block_descriptor_56_e8_32s40s48r_e5_v8?0l
- ___initValRPOptionTimeoutSeconds_block_invoke
- __block_descriptor_tmp.11452
- __block_descriptor_tmp.11501
- __block_descriptor_tmp.14352
- __block_descriptor_tmp.331
- __block_descriptor_tmp.42.11448
- __block_descriptor_tmp.5.14361
- __block_descriptor_tmp.558
- __block_descriptor_tmp.7.11507
- __block_literal_global.10038
- __block_literal_global.10278
- __block_literal_global.10328
- __block_literal_global.10697
- __block_literal_global.1083
- __block_literal_global.111
- __block_literal_global.11284
- __block_literal_global.11436
- __block_literal_global.11513
- __block_literal_global.11790
- __block_literal_global.12160
- __block_literal_global.1248
- __block_literal_global.1281
- __block_literal_global.1284
- __block_literal_global.1287
- __block_literal_global.1290
- __block_literal_global.1294
- __block_literal_global.1299
- __block_literal_global.1307
- __block_literal_global.1318
- __block_literal_global.1326
- __block_literal_global.1329
- __block_literal_global.1332
- __block_literal_global.1335
- __block_literal_global.134
- __block_literal_global.1340
- __block_literal_global.1346
- __block_literal_global.1348
- __block_literal_global.1352
- __block_literal_global.1356
- __block_literal_global.136
- __block_literal_global.1360
- __block_literal_global.1364
- __block_literal_global.1370
- __block_literal_global.1373
- __block_literal_global.1376
- __block_literal_global.1379
- __block_literal_global.1384
- __block_literal_global.1391
- __block_literal_global.1394
- __block_literal_global.1397
- __block_literal_global.1400
- __block_literal_global.1403
- __block_literal_global.142
- __block_literal_global.14246
- __block_literal_global.14355
- __block_literal_global.154
- __block_literal_global.155
- __block_literal_global.1612
- __block_literal_global.163
- __block_literal_global.163.728
- __block_literal_global.169
- __block_literal_global.174
- __block_literal_global.176
- __block_literal_global.1805
- __block_literal_global.181
- __block_literal_global.184
- __block_literal_global.188
- __block_literal_global.195
- __block_literal_global.197
- __block_literal_global.198
- __block_literal_global.201
- __block_literal_global.207
- __block_literal_global.209
- __block_literal_global.237
- __block_literal_global.239
- __block_literal_global.246
- __block_literal_global.2568
- __block_literal_global.2750
- __block_literal_global.277
- __block_literal_global.279
- __block_literal_global.286.7995
- __block_literal_global.288
- __block_literal_global.298
- __block_literal_global.300
- __block_literal_global.302.7976
- __block_literal_global.3069
- __block_literal_global.307
- __block_literal_global.308
- __block_literal_global.323
- __block_literal_global.326
- __block_literal_global.3272
- __block_literal_global.328
- __block_literal_global.330
- __block_literal_global.333
- __block_literal_global.338
- __block_literal_global.340
- __block_literal_global.341
- __block_literal_global.342
- __block_literal_global.350.9014
- __block_literal_global.353
- __block_literal_global.378
- __block_literal_global.384
- __block_literal_global.384.9718
- __block_literal_global.386
- __block_literal_global.387
- __block_literal_global.390
- __block_literal_global.390.9715
- __block_literal_global.3900
- __block_literal_global.393
- __block_literal_global.393.9712
- __block_literal_global.395
- __block_literal_global.396
- __block_literal_global.399.9709
- __block_literal_global.401
- __block_literal_global.404
- __block_literal_global.407
- __block_literal_global.410
- __block_literal_global.413
- __block_literal_global.4148
- __block_literal_global.416
- __block_literal_global.419
- __block_literal_global.423
- __block_literal_global.425
- __block_literal_global.430
- __block_literal_global.44.11443
- __block_literal_global.44.8111
- __block_literal_global.444
- __block_literal_global.447
- __block_literal_global.4478
- __block_literal_global.455
- __block_literal_global.457
- __block_literal_global.473
- __block_literal_global.476
- __block_literal_global.476.7882
- __block_literal_global.4809
- __block_literal_global.492
- __block_literal_global.494
- __block_literal_global.495
- __block_literal_global.498
- __block_literal_global.500
- __block_literal_global.502
- __block_literal_global.502.7867
- __block_literal_global.5037
- __block_literal_global.506
- __block_literal_global.508
- __block_literal_global.516
- __block_literal_global.518
- __block_literal_global.545
- __block_literal_global.5730
- __block_literal_global.584
- __block_literal_global.586
- __block_literal_global.596
- __block_literal_global.598
- __block_literal_global.613
- __block_literal_global.615
- __block_literal_global.6525
- __block_literal_global.6880
- __block_literal_global.70.8113
- __block_literal_global.7286
- __block_literal_global.769
- __block_literal_global.7735
- __block_literal_global.783
- __block_literal_global.799
- __block_literal_global.8109
- __block_literal_global.824
- __block_literal_global.84.8114
- __block_literal_global.8408
- __block_literal_global.9010
- __block_literal_global.9363
- __block_literal_global.953
- __block_literal_global.9664
- __initValCBManagerIsPrivilegedDaemonKey_block_invoke.1274
- __initValCBManagerNeedsRestrictedStateOperation_block_invoke.1293
- __logger_block_invoke.12164
- __logger_block_invoke.14363
- __logger_block_invoke.4767
- __logger_block_invoke.5041
- __logger_block_invoke.7290
- __logger_block_invoke.7952
- __logger_block_invoke.9650
- _classRPCompanionLinkClient
- _classRPCompanionLinkDevice
- _closedir
- _constantValRPOptionTimeoutSeconds
- _curve25519_donna
- _gLogCategory_CUFileClient
- _gLogCategory_CUFileServer
- _gLogCategory_CUSystemMonitor
- _gProgramPath
- _getRPCompanionLinkClientClass
- _getRPCompanionLinkDeviceClass
- _getRPOptionTimeoutSeconds
- _initRPCompanionLinkClient
- _initRPCompanionLinkDevice
- _initValRPOptionTimeoutSeconds
- _kCurve25519BasePoint
- _lstat
- _objc_msgSend$URLByAppendingPathComponent:isDirectory:
- _objc_msgSend$_completeQuery:response:error:
- _objc_msgSend$_handleKeepAlive:responseHandler:
- _objc_msgSend$_handleQuery:responseHandler:
- _objc_msgSend$_handleQuery:session:
- _objc_msgSend$_handleRequestFiles:responseHandler:
- _objc_msgSend$_handleSessionStart:responseHandler:
- _objc_msgSend$_handleSessionStop:responseHandler:
- _objc_msgSend$_reportError:where:
- _objc_msgSend$_runCLinkActivate
- _objc_msgSend$_runPrepare
- _objc_msgSend$_runQueries
- _objc_msgSend$_runQueryResponse:query:error:
- _objc_msgSend$_runSendQuery:
- _objc_msgSend$_runSessionStartRequest
- _objc_msgSend$_runSessionStartResponse:error:
- _objc_msgSend$_sendKeepAlive:
- _objc_msgSend$_sendSessionStop
- _objc_msgSend$_sessionInvalidate:
- _objc_msgSend$_sessionTimerFired
- _objc_msgSend$dirStream
- _objc_msgSend$encodeWithDictionary:
- _objc_msgSend$fileSystemRepresentation
- _objc_msgSend$initWithDictionary:error:
- _objc_msgSend$initWithPasswordPtr:passwordLength:
- _objc_msgSend$lastRequestTicks
- _objc_msgSend$registerRequestID:options:handler:
- _objc_msgSend$sendRequestID:request:options:responseHandler:
- _objc_msgSend$setDestinationDevice:
- _objc_msgSend$setDirStream:
- _objc_msgSend$setFileItems:
- _objc_msgSend$setLastRequestTicks:
- _objc_msgSend$setSessionID:
- _objc_msgSend$setSize:
- _objc_retainAutoreleaseReturnValue
- _opendir
- _readdir
- _softLinkOnceRPOptionTimeoutSeconds
- classACAccountStore.7958
- classAKAccountManager.7943
- classCBCentralManager.1298
- classCBCentralManager.1871
- classCBPeripheralManager.1863
- classCWWiFiClient.14248
- classHAPSystemKeychainStore.5713
- classIOBluetoothDevice.1823
- classWiFiAwareInternetSharingConfiguration.4849
- classWiFiAwarePairingMetadata.4838
- constantValCBManagerIsPrivilegedDaemonKey.1272
- constantValCBManagerNeedsRestrictedStateOperation.1291
- gCFArrayType.12084
- gCFBooleanType.12085
- gCFDataType.12086
- gCFDateType.12087
- gCFDictionaryType.12088
- gCFNumberType.12083
- gCFStringType.12089
- getACAccountStoreClass.7954
- getAKAccountManagerClass.7935
- getCBCentralManagerClass.1278
- getCBCentralManagerClass.1853
- getCBManagerIsPrivilegedDaemonKey.1268
- getCBManagerNeedsRestrictedStateOperation.1279
- getCBPeripheralManagerClass.1855
- getCWWiFiClientClass.14230
- getHAPSystemKeychainStoreClass.5708
- getIOBluetoothDeviceClass.1804
- getWiFiAwareInternetSharingConfigurationClass.4819
- getWiFiAwarePairingMetadataClass.4825
- initACAccountStore.7956
- initAKAccountManager.7941
- initAMDeviceConnect.4170
- initAMDeviceCopyValue.4162
- initAMDeviceCreateCopy.4260
- initAMDeviceDisconnect.4146
- initAMDeviceStartSession.4167
- initAMDeviceStopSession.4156
- initAnalyticsSendEvent.8423
- initAudioObjectGetPropertyData.543
- initAudioUnitGetParameter.569
- initAudioUnitSetParameter.561
- initCBCentralManager.1297
- initCBCentralManager.1870
- initCBPeripheralManager.1861
- initCWWiFiClient.14244
- initHAPSystemKeychainStore.5710
- initIOBluetoothDevice.1821
- initIOBluetoothRegisterForNotifications.1859
- initIOBluetoothRemoveRegistrationForNotifications.1850
- initValCBManagerIsPrivilegedDaemonKey.1270
- initValCBManagerNeedsRestrictedStateOperation.1289
- initWiFiAwareInternetSharingConfiguration.4847
- initWiFiAwarePairingMetadata.4836
- logger.12156
- logger.4763
- logger.5034
- logger.7283
- logger.7932
- logger.9645
- sCUOSLogCreateOnce_logger.12159
- sCUOSLogCreateOnce_logger.14356
- sCUOSLogCreateOnce_logger.4764
- sCUOSLogCreateOnce_logger.5036
- sCUOSLogCreateOnce_logger.7285
- sCUOSLogCreateOnce_logger.7949
- sCUOSLogCreateOnce_logger.9647
- sCUOSLogHandle_logger.12161
- sCUOSLogHandle_logger.14357
- sCUOSLogHandle_logger.4765
- sCUOSLogHandle_logger.5038
- sCUOSLogHandle_logger.7287
- sCUOSLogHandle_logger.7950
- sCUOSLogHandle_logger.9648
- softLinkAMDeviceConnect.4128
- softLinkAMDeviceCopyValue.4137
- softLinkAMDeviceCreateCopy.4240
- softLinkAMDeviceDisconnect.4142
- softLinkAMDeviceStartSession.4130
- softLinkAMDeviceStopSession.4141
- softLinkAnalyticsSendEvent.8420
- softLinkAudioObjectGetPropertyData.541
- softLinkAudioUnitGetParameter.557
- softLinkAudioUnitSetParameter.559
- softLinkIOBluetoothRegisterForNotifications.1857
- softLinkIOBluetoothRemoveRegistrationForNotifications.1839
- softLinkOnceCBManagerIsPrivilegedDaemonKey.1271
- softLinkOnceCBManagerNeedsRestrictedStateOperation.1290

```
