## DeviceIdentity

> `/System/Library/PrivateFrameworks/DeviceIdentity.framework/Versions/A/DeviceIdentity`

```diff

-1068.80.3.0.0
-  __TEXT.__text: 0x20280
-  __TEXT.__auth_stubs: 0x800
-  __TEXT.__objc_methlist: 0x3ec
-  __TEXT.__const: 0xabda
-  __TEXT.__cstring: 0x4027
-  __TEXT.__gcc_except_tab: 0x968
+1076.100.28.0.0
+  __TEXT.__text: 0x20064
+  __TEXT.__auth_stubs: 0x830
+  __TEXT.__objc_methlist: 0x444
+  __TEXT.__const: 0xabfa
+  __TEXT.__cstring: 0x417d
+  __TEXT.__gcc_except_tab: 0xe58
   __TEXT.__dlopen_cstrs: 0x11f
   __TEXT.__ustring: 0x4
-  __TEXT.__oslogstring: 0x702
-  __TEXT.__unwind_info: 0x410
-  __TEXT.__objc_classname: 0x77
-  __TEXT.__objc_methname: 0x13d4
-  __TEXT.__objc_methtype: 0x26e
-  __TEXT.__objc_stubs: 0xfe0
-  __DATA_CONST.__got: 0x258
-  __DATA_CONST.__const: 0x35b0
+  __TEXT.__oslogstring: 0x627
+  __TEXT.__unwind_info: 0x428
+  __TEXT.__objc_classname: 0x6e
+  __TEXT.__objc_methname: 0x14d1
+  __TEXT.__objc_methtype: 0x297
+  __TEXT.__objc_stubs: 0x10a0
+  __DATA_CONST.__got: 0x268
+  __DATA_CONST.__const: 0x35c8
   __DATA_CONST.__objc_classlist: 0x10
-  __DATA_CONST.__objc_catlist: 0x8
+  __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5c8
+  __DATA_CONST.__objc_selrefs: 0x618
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__objc_arraydata: 0x4a8
-  __AUTH_CONST.__auth_got: 0x410
+  __DATA_CONST.__objc_arraydata: 0x4f0
+  __AUTH_CONST.__auth_got: 0x428
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x330
-  __AUTH_CONST.__cfstring: 0x41a0
-  __AUTH_CONST.__objc_const: 0x6b8
+  __AUTH_CONST.__const: 0x2b0
+  __AUTH_CONST.__cfstring: 0x43e0
+  __AUTH_CONST.__objc_const: 0x730
   __AUTH_CONST.__objc_intobj: 0x138
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __DATA.__objc_ivar: 0x50
+  __AUTH.__data: 0x10
+  __DATA.__objc_ivar: 0x54
   __DATA.__data: 0xf8
   __DATA.__bss: 0xb0
   __DATA_DIRTY.__objc_data: 0xa0
-  __DATA_DIRTY.__bss: 0x70
+  __DATA_DIRTY.__bss: 0x60
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CryptoTokenKit.framework/Versions/A/CryptoTokenKit
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbootpolicy.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A23B463C-3032-317C-93A8-178354D82EF9
-  Functions: 328
-  Symbols:   1170
+  UUID: 61CFE0D9-60AC-32A1-9ADE-E10F1CFF6B6B
+  Functions: 339
+  Symbols:   1199
   CStrings:  0
 
Symbols:
+ +[NSString(MobileActivation) stringWithUTF8StringData:]
+ -[DeviceTypeDeviceIdentity is_factory_restored]
+ -[NSData(MobileActivation) lastByteEqualTo:]
+ -[NSData(MobileActivation) lastByte]
+ -[NSString(MobileActivation) dataFromHexString:]
+ DeviceIdentityIssueClientCertificateWithCompletion.cold.1
+ GCC_except_table17
+ GCC_except_table30
+ OBJC_IVAR_$_DeviceTypeDeviceIdentity._is_factory_restored
+ _CTConvertAsciiHexToUint64
+ _NSRangeException
+ _OBJC_CLASS_$_NSException
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_36
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_47
+ _OUTLINED_FUNCTION_49
+ _OUTLINED_FUNCTION_62
+ __DeviceIdentityCopyAttestationDictionary_block_invoke.114
+ __DeviceIdentityIssueClientCertificateWithCompletion_block_invoke.156
+ __DeviceIdentityIssueClientCertificateWithCompletion_block_invoke.156.cold.1
+ __OBJC_$_CATEGORY_CLASS_METHODS_NSString_$_MobileActivation
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSString_$_MobileActivation
+ __OBJC_$_CATEGORY_NSString_$_MobileActivation
+ __block_descriptor_tmp.170
+ __block_literal_global.172
+ __block_literal_global.308
+ __block_literal_global.4
+ __copyRTCResetCountWithError_block_invoke.68
+ _envCopyString
+ _envCopyStringDarwin
+ _gEnvInterface
+ _isRunningInRecoveryFromEnv
+ _kMAIsFactoryRestoredOverride
+ _kMAOptionsBAAMatterSubjectDN
+ _kMAOptionsBAAMatterSubjectDNAppleHome
+ _kMAOptionsBAAMatterSubjectDNAppleKeychain
+ _kMAOptionsBAAOIDMatterSubjectDN
+ _objc_autorelease
+ _objc_msgSend$appendBytes:length:
+ _objc_msgSend$dataWithCapacity:
+ _objc_msgSend$lastByte
+ _objc_msgSend$lastByteEqualTo:
+ _objc_msgSend$raise:format:
+ _objc_msgSend$substringFromIndex:
+ _os_unfair_lock_lock
+ _os_unfair_lock_unlock
+ _strtoul
- GCC_except_table18
- GCC_except_table38
- _OUTLINED_FUNCTION_12
- _OUTLINED_FUNCTION_27
- _OUTLINED_FUNCTION_28
- _OUTLINED_FUNCTION_30
- _OUTLINED_FUNCTION_38
- _OUTLINED_FUNCTION_5
- _OUTLINED_FUNCTION_9
- __DeviceIdentityCopyAttestationDictionary_block_invoke.113
- __DeviceIdentityIssueClientCertificateWithCompletion_block_invoke.154
- __DeviceIdentityIssueClientCertificateWithCompletion_block_invoke.155.cold.1
- __DeviceIdentityIssueClientCertificateWithCompletion_block_invoke.247
- __DeviceIdentityIssueClientCertificateWithCompletion_block_invoke.295
- ___DeviceIdentityIssueClientCertificateWithCompletion_block_invoke_4
- ___block_descriptor_282_e8_32s40s48s56s64s72s80s88s96s104s112s120s128bs136r144r152r160r168r176r184r192r200r208r216r224r232r240r248r256r264r272r_e5_v8?0l
- ___block_descriptor_314_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s136s144s152s160bs168r176r184r192r200r208r216r224r232r240r248r256r264r272r280r288r296r304r_e5_v8?0l
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120s128b136r144r152r160r168r176r184r192r200r208r216r224r232r240r248r256r264r272r
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s136s144s152s160b168r176r184r192r200r208r216r224r232r240r248r256r264r272r280r288r296r304r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s136r144r152r160r168r176r184r192r200r208r216r224r232r240r248r256r264r272r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s136s144s152s160s168r176r184r192r200r208r216r224r232r240r248r256r264r272r280r288r296r304r
- ___isRunningInRecovery_block_invoke
- __block_descriptor_tmp.159
- __block_literal_global.10
- __block_literal_global.161
- __block_literal_global.3
- __block_literal_global.311
- __copyRTCResetCountWithError_block_invoke.67
- _copyDeviceIdentitySerialQueue
- _objc_retainAutoreleaseReturnValue
- copyDeviceIdentitySerialQueue.cold.1
- isRunningInRecovery.cold.1
- isRunningInRecovery.onceToken
- isRunningInRecovery.retval

```
