## MobileInBoxUpdate

> `/System/Library/PrivateFrameworks/MobileInBoxUpdate.framework/Versions/A/MobileInBoxUpdate`

```diff

-153.80.10.0.0
-  __TEXT.__text: 0x2e97c
-  __TEXT.__auth_stubs: 0x910
-  __TEXT.__objc_methlist: 0x1500
-  __TEXT.__const: 0x5eb8
-  __TEXT.__cstring: 0x149a
-  __TEXT.__oslogstring: 0x1fdf
-  __TEXT.__gcc_except_tab: 0x1bc
-  __TEXT.__swift5_typeref: 0x98
-  __TEXT.__swift5_fieldmd: 0x20
-  __TEXT.__constg_swiftt: 0x38
+176.100.41.0.0
+  __TEXT.__text: 0x33758
+  __TEXT.__auth_stubs: 0xc10
+  __TEXT.__objc_methlist: 0x17b8
+  __TEXT.__const: 0x5f58
+  __TEXT.__cstring: 0x1625
+  __TEXT.__oslogstring: 0x2419
+  __TEXT.__gcc_except_tab: 0x238
+  __TEXT.__swift5_typeref: 0xdc
+  __TEXT.__swift5_fieldmd: 0x30
+  __TEXT.__constg_swiftt: 0x64
   __TEXT.__swift5_capture: 0x20
-  __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0x8c0
+  __TEXT.__swift5_types: 0x8
+  __TEXT.__unwind_info: 0xba8
   __TEXT.__eh_frame: 0x80
-  __TEXT.__objc_classname: 0x21c
-  __TEXT.__objc_methname: 0x2aea
-  __TEXT.__objc_methtype: 0x5a9
-  __TEXT.__objc_stubs: 0x28c0
-  __DATA_CONST.__got: 0x288
-  __DATA_CONST.__const: 0x3b90
-  __DATA_CONST.__objc_classlist: 0xc0
+  __TEXT.__objc_classname: 0x2f0
+  __TEXT.__objc_methname: 0x2e3b
+  __TEXT.__objc_methtype: 0x698
+  __TEXT.__objc_stubs: 0x2ac0
+  __DATA_CONST.__got: 0x2b0
+  __DATA_CONST.__const: 0x3bc8
+  __DATA_CONST.__objc_classlist: 0xc8
   __DATA_CONST.__objc_catlist: 0x8
-  __DATA_CONST.__objc_protolist: 0x28
+  __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd98
+  __DATA_CONST.__objc_selrefs: 0xe68
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x80
-  __DATA_CONST.__objc_arraydata: 0x258
-  __AUTH_CONST.__auth_got: 0x498
-  __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x2560
-  __AUTH_CONST.__cfstring: 0x1920
-  __AUTH_CONST.__objc_const: 0x24d0
-  __AUTH_CONST.__objc_intobj: 0x1158
-  __AUTH_CONST.__objc_arrayobj: 0x318
+  __DATA_CONST.__objc_arraydata: 0x268
+  __AUTH_CONST.__auth_got: 0x618
+  __AUTH_CONST.__auth_ptr: 0x40
+  __AUTH_CONST.__const: 0x2888
+  __AUTH_CONST.__cfstring: 0x1ac0
+  __AUTH_CONST.__objc_const: 0x2820
+  __AUTH_CONST.__objc_intobj: 0x11e8
+  __AUTH_CONST.__objc_arrayobj: 0x348
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x740
-  __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x178
-  __DATA.__data: 0x1500
+  __AUTH.__objc_data: 0x7f0
+  __AUTH.__data: 0x50
+  __DATA.__objc_ivar: 0x1ac
+  __DATA.__data: 0x15f8
   __DATA.__bss: 0x50
   __DATA_DIRTY.__objc_data: 0xa0
   __DATA_DIRTY.__common: 0x10

   - /usr/lib/libamsupport.dylib
   - /usr/lib/libauthinstall.dylib
   - /usr/lib/libobjc.A.dylib
+  - /usr/lib/swift/libswiftAppleArchive.dylib
+  - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftSystem.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: F28EF2DF-23DA-3AFD-9FB5-AE8C3B19E669
-  Functions: 1159
-  Symbols:   3088
+  - /usr/lib/swift/libswift_Concurrency.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: 5BD1EDE8-F93A-37B0-A4E5-304C9684916E
+  Functions: 1316
+  Symbols:   3410
   CStrings:  0
 
Symbols:
+ +[MIBUDeviceStatus supportsSecureCoding]
+ +[MIBUPersonalizationManager requestTatsuTicketForDevice:error:].cold.21
+ +[MIBUPersonalizationManager requestTatsuTicketForDevice:error:].cold.22
+ +[MIBUPersonalizationManager requestTatsuTicketForDevice:error:].cold.23
+ +[MIBUPersonalizationManager requestTatsuTicketForDevice:error:].cold.24
+ +[MIBUPersonalizationManager requestTatsuTicketForResponse:error:]
+ -[MIBUClient acquireDarkWakeAssertionIfNeeded:].cold.2
+ -[MIBUClient installFactoryAsset:]
+ -[MIBUClient installFactoryAsset:].cold.1
+ -[MIBUClient installFactoryAsset:].cold.2
+ -[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]
+ -[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]
+ -[MIBUClient vendApTicketForTargetOSIfNeeded:outError:].cold.1
+ -[MIBUClient vendApTicketForTargetOSIfNeeded:outError:].cold.2
+ -[MIBUDeviceBase apNonce]
+ -[MIBUDeviceBase boardID]
+ -[MIBUDeviceBase chipID]
+ -[MIBUDeviceBase ecid]
+ -[MIBUDeviceBase entitlement]
+ -[MIBUDeviceBase productionMode]
+ -[MIBUDeviceBase securityDomain]
+ -[MIBUDeviceBase securityMode]
+ -[MIBUDeviceBase sepNonce]
+ -[MIBUDeviceBase setApNonce:]
+ -[MIBUDeviceBase setBoardID:]
+ -[MIBUDeviceBase setChipID:]
+ -[MIBUDeviceBase setEcid:]
+ -[MIBUDeviceBase setEntitlement:]
+ -[MIBUDeviceBase setProductionMode:]
+ -[MIBUDeviceBase setSecurityDomain:]
+ -[MIBUDeviceBase setSecurityMode:]
+ -[MIBUDeviceBase setSepNonce:]
+ -[MIBUDeviceBase setSerialNumber:]
+ -[MIBUDeviceBase setSikaFuse:]
+ -[MIBUDeviceBase setSikaFuseExists:]
+ -[MIBUDeviceBase setSuppressLogging:]
+ -[MIBUDeviceBase setUidMode:]
+ -[MIBUDeviceBase sikaFuseExists]
+ -[MIBUDeviceBase sikaFuse]
+ -[MIBUDeviceBase suppressLogging]
+ -[MIBUDeviceBase uidMode]
+ -[MIBUDeviceNFC _startDiagWithEntitlement:error:]
+ -[MIBUDeviceNFC _startDiagWithEntitlement:error:].cold.1
+ -[MIBUDeviceNFC _startDiagWithEntitlement:error:].cold.2
+ -[MIBUDeviceNFC _startDiagWithEntitlement:error:].cold.3
+ -[MIBUDeviceNFC _startDiagWithEntitlement:error:].cold.4
+ -[MIBUDeviceNFC _startDiagWithEntitlement:error:].cold.5
+ -[MIBUDeviceNFC _startDiagWithEntitlement:error:].cold.6
+ -[MIBUDeviceNFC setSerialNumber:]
+ -[MIBUDeviceNFC startDiagnostics:]
+ -[MIBUDeviceNFC updateDeviceStatus:]
+ -[MIBUDeviceNFC updateDeviceStatus:].cold.1
+ -[MIBUDeviceStatus description]
+ -[MIBUDeviceStatus encodeWithCoder:]
+ -[MIBUDeviceStatus initWithCoder:]
+ -[MIBUNFCCommand _deserializeSSUpdate].cold.19
+ -[MIBUNFCCommand _deserializeSSUpdate].cold.20
+ -[MIBUNFCCommand _serializeSSUpdate].cold.29
+ -[MIBUNFCCommand _serializeSSUpdate].cold.30
+ -[MIBUNFCCommand _serializeSSUpdate].cold.31
+ -[MIBUTestPreferences factoryAssetPaths]
+ -[MIBUTestPreferences fakeBootManifestHash]
+ -[MIBUTestPreferences softwareUpdateDownloadPath]
+ -[MIBUTestPreferences useAppleConnectSsoToken]
+ GCC_except_table27
+ GCC_except_table34
+ GCC_except_table49
+ GCC_except_table55
+ GCC_except_table61
+ GCC_except_table77
+ GCC_except_table84
+ GCC_except_table91
+ GCC_except_table98
+ OBJC_IVAR_$_MIBUDeviceBase._apNonce
+ OBJC_IVAR_$_MIBUDeviceBase._boardID
+ OBJC_IVAR_$_MIBUDeviceBase._chipID
+ OBJC_IVAR_$_MIBUDeviceBase._ecid
+ OBJC_IVAR_$_MIBUDeviceBase._entitlement
+ OBJC_IVAR_$_MIBUDeviceBase._productionMode
+ OBJC_IVAR_$_MIBUDeviceBase._securityDomain
+ OBJC_IVAR_$_MIBUDeviceBase._securityMode
+ OBJC_IVAR_$_MIBUDeviceBase._sepNonce
+ OBJC_IVAR_$_MIBUDeviceBase._sikaFuse
+ OBJC_IVAR_$_MIBUDeviceBase._sikaFuseExists
+ OBJC_IVAR_$_MIBUDeviceBase._suppressLogging
+ OBJC_IVAR_$_MIBUDeviceBase._uidMode
+ _AMAuthInstallSetSigningServerTimeout
+ _AMAuthInstallSsoSetToken
+ _CMSAttributeParseAppleHashAgilityV2
+ _CMSGetCertificateUsingIssuerSerialNumber
+ _CMSParseEncapsulatedContent
+ _CMSParseSignedData
+ _NSStringFromSelector
+ _OBJC_CLASS_$__TtC17MobileInBoxUpdate22MIBUAppleArchiveHelper
+ _OBJC_METACLASS_$__TtC17MobileInBoxUpdate22MIBUAppleArchiveHelper
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ __109-[MIBUDeserializer _deserializeError:withErrorCodeTag:errorDomainTag:errorDescriptionTag:underlyingErrorTag:]_block_invoke.62
+ __109-[MIBUDeserializer _deserializeError:withErrorCodeTag:errorDomainTag:errorDescriptionTag:underlyingErrorTag:]_block_invoke.62.cold.1
+ __109-[MIBUDeserializer _deserializeError:withErrorCodeTag:errorDomainTag:errorDescriptionTag:underlyingErrorTag:]_block_invoke.65
+ __109-[MIBUDeserializer _deserializeError:withErrorCodeTag:errorDomainTag:errorDescriptionTag:underlyingErrorTag:]_block_invoke.65.cold.1
+ __23-[MIBUClient shutdown:]_block_invoke.136
+ __23-[MIBUClient shutdown:]_block_invoke.136.cold.1
+ __23-[MIBUClient shutdown:]_block_invoke.136.cold.2
+ __23-[MIBUClient shutdown:]_block_invoke.139
+ __23-[MIBUClient shutdown:]_block_invoke.139.cold.1
+ __23-[MIBUClient shutdown:]_block_invoke_2.140
+ __23-[MIBUClient shutdown:]_block_invoke_2.140.cold.1
+ __24-[MIBUReaderService run]_block_invoke.36.cold.2
+ __24-[MIBUReaderService run]_block_invoke.39
+ __24-[MIBUReaderService run]_block_invoke.39.cold.1
+ __26-[MIBUDeviceNFC shutdown:]_block_invoke.89
+ __26-[MIBUDeviceNFC shutdown:]_block_invoke.89.cold.1
+ __26-[MIBUDeviceNFC shutdown:]_block_invoke.92
+ __26-[MIBUDeviceNFC shutdown:]_block_invoke.92.cold.1
+ __26-[MIBUReaderService start]_block_invoke.26
+ __26-[MIBUReaderService start]_block_invoke.26.cold.1
+ __27-[MIBUDeviceNFC endSession]_block_invoke.103
+ __27-[MIBUDeviceNFC endSession]_block_invoke.103.cold.1
+ __28-[MIBUClient connectToWiFi:]_block_invoke.95
+ __28-[MIBUClient connectToWiFi:]_block_invoke.95.cold.1
+ __28-[MIBUClient connectToWiFi:]_block_invoke.95.cold.2
+ __28-[MIBUClient connectToWiFi:]_block_invoke.98
+ __28-[MIBUClient connectToWiFi:]_block_invoke.98.cold.1
+ __28-[MIBUClient connectToWiFi:]_block_invoke_2.99
+ __28-[MIBUClient connectToWiFi:]_block_invoke_2.99.cold.1
+ __29-[MIBUDeviceNFC startSession]_block_invoke.30
+ __29-[MIBUDeviceNFC startSession]_block_invoke.30.cold.1
+ __30-[MIBUClient stopWiFiMonitor:]_block_invoke.104
+ __30-[MIBUClient stopWiFiMonitor:]_block_invoke.104.cold.1
+ __30-[MIBUClient stopWiFiMonitor:]_block_invoke.104.cold.2
+ __30-[MIBUClient stopWiFiMonitor:]_block_invoke.107
+ __30-[MIBUClient stopWiFiMonitor:]_block_invoke.107.cold.1
+ __30-[MIBUClient stopWiFiMonitor:]_block_invoke_2.108
+ __30-[MIBUClient stopWiFiMonitor:]_block_invoke_2.108.cold.1
+ __30-[MIBUNFCReaderSession start:]_block_invoke.25
+ __30-[MIBUNFCReaderSession start:]_block_invoke.25.cold.1
+ __30-[MIBUNFCReaderSession start:]_block_invoke.25.cold.2
+ __30-[MIBUNFCReaderSession start:]_block_invoke.25.cold.3
+ __30-[MIBUNFCReaderSession start:]_block_invoke.25.cold.4
+ __30-[MIBUNFCReaderSession start:]_block_invoke.25.cold.5
+ __30-[MIBUNFCReaderSession start:]_block_invoke.31
+ __30-[MIBUNFCReaderSession start:]_block_invoke.31.cold.1
+ __30-[MIBUNFCReaderSession start:]_block_invoke.37
+ __30-[MIBUNFCReaderSession start:]_block_invoke.37.cold.1
+ __30-[MIBUNFCReaderSession start:]_block_invoke.43
+ __30-[MIBUNFCReaderSession start:]_block_invoke.43.cold.1
+ __30-[MIBUReaderService terminate]_block_invoke.31
+ __30-[MIBUReaderService terminate]_block_invoke.31.cold.1
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.39
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.39.cold.1
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.39.cold.2
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.43
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.43.cold.1
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.48
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.48.cold.1
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.51
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.51.cold.1
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.51.cold.2
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.55
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.55.cold.1
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.44
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.44.cold.1
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.52
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.52.cold.1
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.56
+ __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.56.cold.1
+ __32-[MIBUNFCCommand _initWithAPDU:]_block_invoke.140
+ __32-[MIBUNFCCommand _initWithAPDU:]_block_invoke.140.cold.1
+ __32-[MIBUNFCCommand _initWithAPDU:]_block_invoke.143
+ __32-[MIBUNFCCommand _initWithAPDU:]_block_invoke.143.cold.1
+ __34-[MIBUClient installFactoryAsset:]_block_invoke.113
+ __34-[MIBUClient installFactoryAsset:]_block_invoke.113.cold.1
+ __34-[MIBUClient installFactoryAsset:]_block_invoke.116
+ __34-[MIBUClient installFactoryAsset:]_block_invoke.116.cold.1
+ __34-[MIBUClient installFactoryAsset:]_block_invoke.116.cold.2
+ __34-[MIBUClient installFactoryAsset:]_block_invoke.119
+ __34-[MIBUClient installFactoryAsset:]_block_invoke.119.cold.1
+ __34-[MIBUClient installFactoryAsset:]_block_invoke.cold.1
+ __34-[MIBUClient installFactoryAsset:]_block_invoke_2.120
+ __34-[MIBUClient installFactoryAsset:]_block_invoke_2.120.cold.1
+ __34-[MIBUClient installFactoryAsset:]_block_invoke_2.cold.1
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke.62
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke.62.cold.1
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke.65
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke.65.cold.1
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke.65.cold.2
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke.68
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke.68.cold.1
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke_2.69
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke_2.69.cold.1
+ __35-[MIBUClient isInPalletUpdateMode:]_block_invoke_2.cold.1
+ __36-[MIBUDeviceNFC configureNFC:error:]_block_invoke.75
+ __36-[MIBUDeviceNFC configureNFC:error:]_block_invoke.75.cold.1
+ __36-[MIBUDeviceNFC updateDeviceStatus:]_block_invoke.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.242
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.242.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.245
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.245.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.248
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.248.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.256
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.256.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.264
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.264.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.272
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.272.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.280
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.280.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.288
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.288.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.296
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.296.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.304
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.304.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.312
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.312.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.320
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.320.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.328
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.328.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.336
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.336.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.344
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.344.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.352
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.352.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.360
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.360.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.368
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.368.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.376
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.376.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.384
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.384.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.392
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.392.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.400
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.400.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.408
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.408.cold.1
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.416
+ __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.416.cold.1
+ __37-[MIBUNFCCommand _serializeChallenge]_block_invoke.217
+ __37-[MIBUNFCCommand _serializeChallenge]_block_invoke.217.cold.1
+ __37-[MIBUNFCCommand _serializeHeartbeat]_block_invoke.166
+ __37-[MIBUNFCCommand _serializeHeartbeat]_block_invoke.166.cold.1
+ __37-[MIBUNFCCommand _serializeHeartbeat]_block_invoke.174
+ __37-[MIBUNFCCommand _serializeHeartbeat]_block_invoke.174.cold.1
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.471
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.471.cold.1
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.474
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.474.cold.1
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.477
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.477.cold.1
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.480
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.480.cold.1
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.483
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.483.cold.1
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.486
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.486.cold.1
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.489
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.489.cold.1
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.492
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.492.cold.1
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.495
+ __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.495.cold.1
+ __38-[MIBUNFCCommand _serializeRetryAfter]_block_invoke.153
+ __38-[MIBUNFCCommand _serializeRetryAfter]_block_invoke.153.cold.1
+ __39-[MIBUNFCCommand _deserializeChallenge]_block_invoke.464
+ __39-[MIBUNFCCommand _deserializeChallenge]_block_invoke.464.cold.1
+ __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.432
+ __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.432.cold.1
+ __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.435
+ __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.435.cold.1
+ __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.438
+ __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.438.cold.1
+ __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.441
+ __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.441.cold.1
+ __39-[MIBUNFCCommand _initWithCommandCode:]_block_invoke.105
+ __39-[MIBUNFCCommand _initWithCommandCode:]_block_invoke.105.cold.1
+ __40-[MIBUNFCCommand _deserializeRetryAfter]_block_invoke.424
+ __40-[MIBUNFCCommand _deserializeRetryAfter]_block_invoke.424.cold.1
+ __40-[MIBUNFCCommand _deserializeRetryAfter]_block_invoke.427
+ __40-[MIBUNFCCommand _deserializeRetryAfter]_block_invoke.427.cold.1
+ __40-[MIBUNFCCommand _serializeConfigureNFC]_block_invoke.184
+ __40-[MIBUNFCCommand _serializeConfigureNFC]_block_invoke.184.cold.1
+ __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.191
+ __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.191.cold.1
+ __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.199
+ __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.199.cold.1
+ __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.207
+ __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.207.cold.1
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.32
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.32.cold.1
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.35
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.35.cold.1
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.38
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.38.cold.1
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.41
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.41.cold.1
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.44
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.44.cold.1
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.48
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.48.cold.1
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.51
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.51.cold.1
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.54
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.54.cold.1
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.57
+ __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.57.cold.1
+ __42-[MIBUNFCCommand _deserializeConfigureNFC]_block_invoke.446
+ __42-[MIBUNFCCommand _deserializeConfigureNFC]_block_invoke.446.cold.1
+ __42-[MIBUNFCCommand _deserializeConfigureNFC]_block_invoke.449
+ __42-[MIBUNFCCommand _deserializeConfigureNFC]_block_invoke.449.cold.1
+ __42-[MIBUNFCCommand _deserializeTatsuPayload]_block_invoke.456
+ __42-[MIBUNFCCommand _deserializeTatsuPayload]_block_invoke.456.cold.1
+ __42-[MIBUNFCCommand _deserializeTatsuPayload]_block_invoke.459
+ __42-[MIBUNFCCommand _deserializeTatsuPayload]_block_invoke.459.cold.1
+ __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke.77
+ __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke.77.cold.1
+ __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke.77.cold.2
+ __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke.80
+ __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke_2.81
+ __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke_2.81.cold.1
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke.149
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke.149.cold.1
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke.152
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke.152.cold.1
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke.152.cold.2
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke.155
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke.155.cold.1
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke_2.156
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke_2.156.cold.1
+ __47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke_2.cold.1
+ __49-[MIBUClient terminateInBoxUpdateWithCompletion:]_block_invoke.89
+ __49-[MIBUClient terminateInBoxUpdateWithCompletion:]_block_invoke.89.cold.1
+ __49-[MIBUClient terminateInBoxUpdateWithCompletion:]_block_invoke.89.cold.2
+ __49-[MIBUClient terminateInBoxUpdateWithCompletion:]_block_invoke.92
+ __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.20
+ __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.20.cold.1
+ __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.23
+ __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.23.cold.1
+ __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.26
+ __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.26.cold.1
+ __49-[MIBUDeviceNFC _startDiagWithEntitlement:error:]_block_invoke.49
+ __49-[MIBUDeviceNFC _startDiagWithEntitlement:error:]_block_invoke.49.cold.1
+ __49-[MIBUDeviceNFC _startDiagWithEntitlement:error:]_block_invoke.56
+ __49-[MIBUDeviceNFC _startDiagWithEntitlement:error:]_block_invoke.56.cold.1
+ __49-[MIBUDeviceNFC _startDiagWithEntitlement:error:]_block_invoke.59
+ __49-[MIBUDeviceNFC _startDiagWithEntitlement:error:]_block_invoke.59.cold.1
+ __49-[MIBUDeviceNFC _startDiagWithEntitlement:error:]_block_invoke.cold.1
+ __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.125
+ __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.125.cold.1
+ __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.125.cold.2
+ __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.128
+ __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.128.cold.1
+ __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke_2.129
+ __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke_2.129.cold.1
+ __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.80
+ __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.80.cold.1
+ __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.86
+ __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.86.cold.1
+ __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.92
+ __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.92.cold.1
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke.161
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke.161.cold.1
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke.164
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke.164.cold.1
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke.164.cold.2
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke.167
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke.167.cold.1
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke.cold.1
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke_2.168
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke_2.168.cold.1
+ __55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke_2.cold.1
+ __62-[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]_block_invoke.173
+ __62-[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]_block_invoke.173.cold.1
+ __62-[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]_block_invoke.cold.1
+ __62-[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]_block_invoke.cold.2
+ __62-[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]_block_invoke_2.174
+ __62-[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]_block_invoke_2.174.cold.1
+ __62-[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]_block_invoke_2.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.109
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.109.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.115
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.115.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.118
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.118.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.124
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.124.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.17
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.17.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.55
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.55.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.58
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.58.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.61
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.61.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.67
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.67.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.70
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.70.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.73
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.73.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.76
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.76.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.82
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.82.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.88
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.88.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.91
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.91.cold.1
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.97
+ __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.97.cold.1
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.135
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.135.cold.1
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.141
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.141.cold.1
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.147
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.147.cold.1
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.153
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.153.cold.1
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.159
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.159.cold.1
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.165
+ __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.165.cold.1
+ __CLASS_METHODS__TtC17MobileInBoxUpdate22MIBUAppleArchiveHelper
+ __DATA__TtC17MobileInBoxUpdate22MIBUAppleArchiveHelper
+ __INSTANCE_METHODS__TtC17MobileInBoxUpdate22MIBUAppleArchiveHelper
+ __METACLASS_DATA__TtC17MobileInBoxUpdate22MIBUAppleArchiveHelper
+ __OBJC_$_CLASS_METHODS_MIBUDeviceStatus
+ __OBJC_$_CLASS_PROP_LIST_MIBUDeviceStatus
+ __OBJC_$_CLASS_PROP_LIST_NSSecureCoding
+ __OBJC_$_PROTOCOL_CLASS_METHODS_NSSecureCoding
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCoding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCoding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSSecureCoding
+ __OBJC_$_PROTOCOL_REFS_NSSecureCoding
+ __OBJC_CLASS_PROTOCOLS_$_MIBUDeviceStatus
+ __OBJC_LABEL_PROTOCOL_$_NSCoding
+ __OBJC_LABEL_PROTOCOL_$_NSSecureCoding
+ __OBJC_PROTOCOL_$_NSCoding
+ __OBJC_PROTOCOL_$_NSSecureCoding
+ ___34-[MIBUClient installFactoryAsset:]_block_invoke
+ ___34-[MIBUClient installFactoryAsset:]_block_invoke_2
+ ___35-[MIBUClient isInPalletUpdateMode:]_block_invoke_2
+ ___36-[MIBUDeviceNFC updateDeviceStatus:]_block_invoke
+ ___47-[MIBUClient acquireDarkWakeAssertionIfNeeded:]_block_invoke_2
+ ___49-[MIBUDeviceNFC _startDiagWithEntitlement:error:]_block_invoke
+ ___55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke
+ ___55-[MIBUClient vendApTicketForTargetOSIfNeeded:outError:]_block_invoke_2
+ ___62-[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]_block_invoke
+ ___62-[MIBUClient requestAndVerifyTatsuTicketWithApNonce:outError:]_block_invoke_2
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ __block_literal_global.105
+ __block_literal_global.107
+ __block_literal_global.111
+ __block_literal_global.122
+ __block_literal_global.131
+ __block_literal_global.134
+ __block_literal_global.135
+ __block_literal_global.137
+ __block_literal_global.142
+ __block_literal_global.143
+ __block_literal_global.145
+ __block_literal_global.147
+ __block_literal_global.148
+ __block_literal_global.154
+ __block_literal_global.155
+ __block_literal_global.157
+ __block_literal_global.158
+ __block_literal_global.160
+ __block_literal_global.161
+ __block_literal_global.163
+ __block_literal_global.166
+ __block_literal_global.167
+ __block_literal_global.168
+ __block_literal_global.175
+ __block_literal_global.176
+ __block_literal_global.178
+ __block_literal_global.186
+ __block_literal_global.188
+ __block_literal_global.190
+ __block_literal_global.193
+ __block_literal_global.201
+ __block_literal_global.209
+ __block_literal_global.211
+ __block_literal_global.219
+ __block_literal_global.221
+ __block_literal_global.244
+ __block_literal_global.247
+ __block_literal_global.25
+ __block_literal_global.250
+ __block_literal_global.258
+ __block_literal_global.266
+ __block_literal_global.274
+ __block_literal_global.282
+ __block_literal_global.290
+ __block_literal_global.298
+ __block_literal_global.306
+ __block_literal_global.314
+ __block_literal_global.322
+ __block_literal_global.330
+ __block_literal_global.338
+ __block_literal_global.346
+ __block_literal_global.354
+ __block_literal_global.362
+ __block_literal_global.370
+ __block_literal_global.378
+ __block_literal_global.386
+ __block_literal_global.394
+ __block_literal_global.402
+ __block_literal_global.410
+ __block_literal_global.429
+ __block_literal_global.431
+ __block_literal_global.434
+ __block_literal_global.437
+ __block_literal_global.440
+ __block_literal_global.453
+ __block_literal_global.455
+ __block_literal_global.458
+ __block_literal_global.461
+ __block_literal_global.468
+ __block_literal_global.470
+ __block_literal_global.473
+ __block_literal_global.476
+ __block_literal_global.479
+ __block_literal_global.482
+ __block_literal_global.485
+ __block_literal_global.488
+ __block_literal_global.491
+ __block_literal_global.494
+ __block_literal_global.497
+ __block_literal_global.50
+ __block_literal_global.53
+ __block_literal_global.56
+ __block_literal_global.69
+ __block_literal_global.83
+ __swiftEmptyArrayStorage
+ __swiftImmortalRefCount
+ __swift_FORCE_LOAD_$_swiftAppleArchive
+ __swift_FORCE_LOAD_$_swiftAppleArchive_$_MobileInBoxUpdate
+ __swift_FORCE_LOAD_$_swiftCompression
+ __swift_FORCE_LOAD_$_swiftCompression_$_MobileInBoxUpdate
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_MobileInBoxUpdate
+ __swift_stdlib_bridgeErrorToNSError
+ __swift_stdlib_malloc_size
+ _kMIBUClientLPMOptionDelayStartInMinutes
+ _kMIBUClientLPMOptionScanDelayStart
+ _kMIBUNFCCommandMulticastKeysBlobKey
+ _kMIBUNFCCommandRQFIFileRangesKey
+ _kMIBUNFCCommandRQSUFileRangesKey
+ _malloc_size
+ _memcpy
+ _memmove
+ _objc_msgSend$_startDiagWithEntitlement:error:
+ _objc_msgSend$createDirectoryAtPath:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$dataWithContentsOfFile:options:error:
+ _objc_msgSend$decodeObjectOfClass:forKey:
+ _objc_msgSend$decodePropertyListForKey:
+ _objc_msgSend$enableDarkWakeWithReply:
+ _objc_msgSend$encodeObject:forKey:
+ _objc_msgSend$initWithServiceName:
+ _objc_msgSend$installFactoryAssetWithReply:
+ _objc_msgSend$isInPalletUpdateModeWithReply:
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$requestAndVerifyTatsuTicketWithApNonce:reply:
+ _objc_msgSend$startServerWithWebPort:webRoot:waitTillDone:with:
+ _objc_msgSend$stopServer
+ _objc_msgSend$useAppleConnectSsoToken
+ _objc_msgSend$vendApTicketForTargetOS:reply:
+ _swift_arrayDestroy
+ _swift_bridgeObjectRetain
+ _swift_getTypeByMangledNameInContextInMetadataState2
+ _swift_getWitnessTable
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_unknownObjectRetain
+ _symbolic Say_____G 12AppleArchive0B5FlagsV
+ _symbolic So8NSObjectCSg
+ _symbolic _____ 17MobileInBoxUpdate22MIBUAppleArchiveHelperC
+ _symbolic _____Sg 6System8FilePathV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 12AppleArchive0E5FlagsV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
- -[MIBUDeviceNFC startDiag:].cold.1
- -[MIBUDeviceNFC startDiag:].cold.2
- -[MIBUDeviceNFC startDiag:].cold.3
- -[MIBUDeviceNFC startDiag:].cold.4
- GCC_except_table30
- GCC_except_table45
- GCC_except_table51
- GCC_except_table66
- __109-[MIBUDeserializer _deserializeError:withErrorCodeTag:errorDomainTag:errorDescriptionTag:underlyingErrorTag:]_block_invoke.60
- __109-[MIBUDeserializer _deserializeError:withErrorCodeTag:errorDomainTag:errorDescriptionTag:underlyingErrorTag:]_block_invoke.60.cold.1
- __109-[MIBUDeserializer _deserializeError:withErrorCodeTag:errorDomainTag:errorDescriptionTag:underlyingErrorTag:]_block_invoke.63
- __109-[MIBUDeserializer _deserializeError:withErrorCodeTag:errorDomainTag:errorDescriptionTag:underlyingErrorTag:]_block_invoke.63.cold.1
- __23-[MIBUClient shutdown:]_block_invoke.111
- __23-[MIBUClient shutdown:]_block_invoke.111.cold.1
- __23-[MIBUClient shutdown:]_block_invoke.111.cold.2
- __23-[MIBUClient shutdown:]_block_invoke.114
- __23-[MIBUClient shutdown:]_block_invoke.114.cold.1
- __23-[MIBUClient shutdown:]_block_invoke_2.115
- __23-[MIBUClient shutdown:]_block_invoke_2.115.cold.1
- __24-[MIBUReaderService run]_block_invoke.33
- __24-[MIBUReaderService run]_block_invoke.33.cold.1
- __24-[MIBUReaderService run]_block_invoke.33.cold.2
- __26-[MIBUDeviceNFC shutdown:]_block_invoke.75
- __26-[MIBUDeviceNFC shutdown:]_block_invoke.75.cold.1
- __26-[MIBUDeviceNFC shutdown:]_block_invoke.78
- __26-[MIBUDeviceNFC shutdown:]_block_invoke.78.cold.1
- __26-[MIBUReaderService start]_block_invoke.23
- __26-[MIBUReaderService start]_block_invoke.23.cold.1
- __27-[MIBUDeviceNFC endSession]_block_invoke.89
- __27-[MIBUDeviceNFC endSession]_block_invoke.89.cold.1
- __27-[MIBUDeviceNFC startDiag:]_block_invoke.47
- __27-[MIBUDeviceNFC startDiag:]_block_invoke.47.cold.1
- __27-[MIBUDeviceNFC startDiag:]_block_invoke.50
- __27-[MIBUDeviceNFC startDiag:]_block_invoke.50.cold.1
- __27-[MIBUDeviceNFC startDiag:]_block_invoke.cold.1
- __28-[MIBUClient connectToWiFi:]_block_invoke.82
- __28-[MIBUClient connectToWiFi:]_block_invoke.82.cold.1
- __28-[MIBUClient connectToWiFi:]_block_invoke.82.cold.2
- __28-[MIBUClient connectToWiFi:]_block_invoke.85
- __28-[MIBUClient connectToWiFi:]_block_invoke.85.cold.1
- __28-[MIBUClient connectToWiFi:]_block_invoke_2.86
- __28-[MIBUClient connectToWiFi:]_block_invoke_2.86.cold.1
- __29-[MIBUDeviceNFC startSession]_block_invoke.27
- __29-[MIBUDeviceNFC startSession]_block_invoke.27.cold.1
- __30-[MIBUClient stopWiFiMonitor:]_block_invoke.91
- __30-[MIBUClient stopWiFiMonitor:]_block_invoke.91.cold.1
- __30-[MIBUClient stopWiFiMonitor:]_block_invoke.91.cold.2
- __30-[MIBUClient stopWiFiMonitor:]_block_invoke.94
- __30-[MIBUClient stopWiFiMonitor:]_block_invoke.94.cold.1
- __30-[MIBUClient stopWiFiMonitor:]_block_invoke_2.95
- __30-[MIBUClient stopWiFiMonitor:]_block_invoke_2.95.cold.1
- __30-[MIBUNFCReaderSession start:]_block_invoke.22
- __30-[MIBUNFCReaderSession start:]_block_invoke.22.cold.1
- __30-[MIBUNFCReaderSession start:]_block_invoke.22.cold.2
- __30-[MIBUNFCReaderSession start:]_block_invoke.22.cold.3
- __30-[MIBUNFCReaderSession start:]_block_invoke.22.cold.4
- __30-[MIBUNFCReaderSession start:]_block_invoke.22.cold.5
- __30-[MIBUNFCReaderSession start:]_block_invoke.28
- __30-[MIBUNFCReaderSession start:]_block_invoke.28.cold.1
- __30-[MIBUNFCReaderSession start:]_block_invoke.34
- __30-[MIBUNFCReaderSession start:]_block_invoke.34.cold.1
- __30-[MIBUNFCReaderSession start:]_block_invoke.40
- __30-[MIBUNFCReaderSession start:]_block_invoke.40.cold.1
- __30-[MIBUReaderService terminate]_block_invoke.28
- __30-[MIBUReaderService terminate]_block_invoke.28.cold.1
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.33
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.33.cold.1
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.33.cold.2
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.37
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.37.cold.1
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.42
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.42.cold.1
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.45
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.45.cold.1
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.45.cold.2
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.49
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke.49.cold.1
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.38
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.38.cold.1
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.46
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.46.cold.1
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.50
- __32-[MIBUClient isInBoxUpdateMode:]_block_invoke_2.50.cold.1
- __32-[MIBUNFCCommand _initWithAPDU:]_block_invoke.104
- __32-[MIBUNFCCommand _initWithAPDU:]_block_invoke.104.cold.1
- __32-[MIBUNFCCommand _initWithAPDU:]_block_invoke.107
- __32-[MIBUNFCCommand _initWithAPDU:]_block_invoke.107.cold.1
- __35-[MIBUClient isInPalletUpdateMode:]_block_invoke.56
- __35-[MIBUClient isInPalletUpdateMode:]_block_invoke.56.cold.1
- __36-[MIBUDeviceNFC configureNFC:error:]_block_invoke.61
- __36-[MIBUDeviceNFC configureNFC:error:]_block_invoke.61.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.218
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.218.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.221
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.221.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.247
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.247.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.255
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.255.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.263
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.263.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.271
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.271.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.279
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.279.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.287
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.287.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.295
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.295.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.303
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.303.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.311
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.311.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.319
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.319.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.327
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.327.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.335
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.335.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.343
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.343.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.351
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.351.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.359
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.359.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.367
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.367.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.375
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.375.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.383
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.383.cold.1
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.391
- __36-[MIBUNFCCommand _serializeSSUpdate]_block_invoke.391.cold.1
- __37-[MIBUNFCCommand _serializeChallenge]_block_invoke.211
- __37-[MIBUNFCCommand _serializeChallenge]_block_invoke.211.cold.1
- __37-[MIBUNFCCommand _serializeHeartbeat]_block_invoke.160
- __37-[MIBUNFCCommand _serializeHeartbeat]_block_invoke.160.cold.1
- __37-[MIBUNFCCommand _serializeHeartbeat]_block_invoke.168
- __37-[MIBUNFCCommand _serializeHeartbeat]_block_invoke.168.cold.1
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.446
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.446.cold.1
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.449
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.449.cold.1
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.452
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.452.cold.1
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.455
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.455.cold.1
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.458
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.458.cold.1
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.461
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.461.cold.1
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.464
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.464.cold.1
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.467
- __38-[MIBUNFCCommand _deserializeSSUpdate]_block_invoke.467.cold.1
- __38-[MIBUNFCCommand _serializeRetryAfter]_block_invoke.147
- __38-[MIBUNFCCommand _serializeRetryAfter]_block_invoke.147.cold.1
- __39-[MIBUNFCCommand _deserializeChallenge]_block_invoke.439
- __39-[MIBUNFCCommand _deserializeChallenge]_block_invoke.439.cold.1
- __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.407
- __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.407.cold.1
- __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.410
- __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.410.cold.1
- __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.413
- __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.413.cold.1
- __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.416
- __39-[MIBUNFCCommand _deserializeHeartbeat]_block_invoke.416.cold.1
- __39-[MIBUNFCCommand _initWithCommandCode:]_block_invoke.99
- __39-[MIBUNFCCommand _initWithCommandCode:]_block_invoke.99.cold.1
- __40-[MIBUNFCCommand _deserializeRetryAfter]_block_invoke.399
- __40-[MIBUNFCCommand _deserializeRetryAfter]_block_invoke.399.cold.1
- __40-[MIBUNFCCommand _deserializeRetryAfter]_block_invoke.402
- __40-[MIBUNFCCommand _deserializeRetryAfter]_block_invoke.402.cold.1
- __40-[MIBUNFCCommand _serializeConfigureNFC]_block_invoke.178
- __40-[MIBUNFCCommand _serializeConfigureNFC]_block_invoke.178.cold.1
- __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.185
- __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.185.cold.1
- __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.193
- __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.193.cold.1
- __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.201
- __41-[MIBUNFCCommand _serializeTatsuPayload:]_block_invoke.201.cold.1
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.30
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.30.cold.1
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.33
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.33.cold.1
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.36
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.36.cold.1
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.39
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.39.cold.1
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.42
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.42.cold.1
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.46
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.46.cold.1
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.49
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.49.cold.1
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.52
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.52.cold.1
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.55
- __42-[MIBUDeserializer _valueForTag:withData:]_block_invoke.55.cold.1
- __42-[MIBUNFCCommand _deserializeConfigureNFC]_block_invoke.421
- __42-[MIBUNFCCommand _deserializeConfigureNFC]_block_invoke.421.cold.1
- __42-[MIBUNFCCommand _deserializeConfigureNFC]_block_invoke.424
- __42-[MIBUNFCCommand _deserializeConfigureNFC]_block_invoke.424.cold.1
- __42-[MIBUNFCCommand _deserializeTatsuPayload]_block_invoke.431
- __42-[MIBUNFCCommand _deserializeTatsuPayload]_block_invoke.431.cold.1
- __42-[MIBUNFCCommand _deserializeTatsuPayload]_block_invoke.434
- __42-[MIBUNFCCommand _deserializeTatsuPayload]_block_invoke.434.cold.1
- __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke.64
- __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke.64.cold.1
- __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke.64.cold.2
- __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke.67
- __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke_2.68
- __45-[MIBUClient eapConfigurationWithCompletion:]_block_invoke_2.68.cold.1
- __49-[MIBUClient terminateInBoxUpdateWithCompletion:]_block_invoke.76
- __49-[MIBUClient terminateInBoxUpdateWithCompletion:]_block_invoke.76.cold.1
- __49-[MIBUClient terminateInBoxUpdateWithCompletion:]_block_invoke.76.cold.2
- __49-[MIBUClient terminateInBoxUpdateWithCompletion:]_block_invoke.79
- __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.18
- __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.18.cold.1
- __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.21
- __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.21.cold.1
- __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.24
- __49-[MIBUDeserializer _deserializeNextTag:withData:]_block_invoke.24.cold.1
- __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.100
- __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.100.cold.1
- __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.100.cold.2
- __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.103
- __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke.103.cold.1
- __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke_2.104
- __52-[MIBUClient setLowPowerModeWithOptions:completion:]_block_invoke_2.104.cold.1
- __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.77
- __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.77.cold.1
- __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.83
- __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.83.cold.1
- __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.89
- __52-[MIBUNFCReaderSession readerSession:didDetectTags:]_block_invoke.89.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.101
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.101.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.107
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.107.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.15
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.15.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.53
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.53.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.56
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.56.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.59
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.59.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.65
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.65.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.68
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.68.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.71
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.71.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.74
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.74.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.80
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.80.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.92
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.92.cold.1
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.98
- __64+[MIBUPersonalizationManager requestTatsuTicketForDevice:error:]_block_invoke.98.cold.1
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.118
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.118.cold.1
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.124
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.124.cold.1
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.130
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.130.cold.1
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.136
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.136.cold.1
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.142
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.142.cold.1
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.148
- __67+[MIBUPersonalizationManager _createBaseAMAIObjectForDevice:error:]_block_invoke.148.cold.1
- ___27-[MIBUDeviceNFC startDiag:]_block_invoke
- __block_literal_global.100
- __block_literal_global.102
- __block_literal_global.108
- __block_literal_global.113
- __block_literal_global.123
- __block_literal_global.132
- __block_literal_global.14
- __block_literal_global.141
- __block_literal_global.144
- __block_literal_global.162
- __block_literal_global.17
- __block_literal_global.171
- __block_literal_global.180
- __block_literal_global.182
- __block_literal_global.184
- __block_literal_global.187
- __block_literal_global.195
- __block_literal_global.20
- __block_literal_global.203
- __block_literal_global.205
- __block_literal_global.213
- __block_literal_global.215
- __block_literal_global.217
- __block_literal_global.220
- __block_literal_global.23
- __block_literal_global.249
- __block_literal_global.257
- __block_literal_global.26
- __block_literal_global.265
- __block_literal_global.273
- __block_literal_global.281
- __block_literal_global.289
- __block_literal_global.29
- __block_literal_global.297
- __block_literal_global.305
- __block_literal_global.313
- __block_literal_global.321
- __block_literal_global.329
- __block_literal_global.337
- __block_literal_global.345
- __block_literal_global.353
- __block_literal_global.361
- __block_literal_global.369
- __block_literal_global.377
- __block_literal_global.385
- __block_literal_global.393
- __block_literal_global.395
- __block_literal_global.398
- __block_literal_global.401
- __block_literal_global.404
- __block_literal_global.406
- __block_literal_global.409
- __block_literal_global.412
- __block_literal_global.415
- __block_literal_global.428
- __block_literal_global.430
- __block_literal_global.433
- __block_literal_global.436
- __block_literal_global.438
- __block_literal_global.44
- __block_literal_global.441
- __block_literal_global.454
- __block_literal_global.457
- __block_literal_global.460
- __block_literal_global.469
- __block_literal_global.62
- __block_literal_global.80
- _kMIBUNFCCommandInterfaceNameKey

```
