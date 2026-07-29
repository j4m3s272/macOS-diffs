## SystemMigrationNetwork

> `/System/Library/PrivateFrameworks/SystemMigrationNetwork.framework/Versions/A/SystemMigrationNetwork`

```diff

-829.80.169.0.0
-  __TEXT.__text: 0x3e734
-  __TEXT.__auth_stubs: 0x1010
-  __TEXT.__objc_methlist: 0x4520
-  __TEXT.__const: 0x100
-  __TEXT.__cstring: 0x9bf0
-  __TEXT.__gcc_except_tab: 0xdf0
+1224.101.1.0.0
+  __TEXT.__text: 0x3f69c
+  __TEXT.__auth_stubs: 0x1030
+  __TEXT.__objc_methlist: 0x4590
+  __TEXT.__const: 0x130
+  __TEXT.__cstring: 0x9203
+  __TEXT.__gcc_except_tab: 0xd1c
+  __TEXT.__ustring: 0x2c4c
   __TEXT.__oslogstring: 0xb
-  __TEXT.__unwind_info: 0xdb8
-  __TEXT.__objc_classname: 0x60f
-  __TEXT.__objc_methname: 0xac0b
-  __TEXT.__objc_methtype: 0x1337
-  __TEXT.__objc_stubs: 0x90c0
-  __DATA_CONST.__got: 0x590
-  __DATA_CONST.__const: 0x2e0
+  __TEXT.__unwind_info: 0xde8
+  __TEXT.__objc_classname: 0x610
+  __TEXT.__objc_methname: 0xae5e
+  __TEXT.__objc_methtype: 0x1346
+  __TEXT.__objc_stubs: 0x9240
+  __DATA_CONST.__got: 0x5a8
+  __DATA_CONST.__const: 0x308
   __DATA_CONST.__objc_classlist: 0x1d8
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2948
+  __DATA_CONST.__objc_selrefs: 0x29c8
   __DATA_CONST.__objc_superrefs: 0x138
   __DATA_CONST.__objc_arraydata: 0xf8
-  __AUTH_CONST.__auth_got: 0x818
-  __AUTH_CONST.__const: 0x7c0
-  __AUTH_CONST.__cfstring: 0x8ca0
-  __AUTH_CONST.__objc_const: 0x68b8
-  __AUTH_CONST.__objc_intobj: 0x2a0
+  __AUTH_CONST.__auth_got: 0x828
+  __AUTH_CONST.__const: 0x810
+  __AUTH_CONST.__cfstring: 0x9460
+  __AUTH_CONST.__objc_const: 0x68d8
+  __AUTH_CONST.__objc_intobj: 0x2b8
+  __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_arrayobj: 0xd8
-  __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x1270
-  __DATA.__objc_ivar: 0x52c
+  __DATA.__objc_ivar: 0x530
   __DATA.__data: 0x318
-  __DATA.__common: 0x12
   __DATA.__bss: 0xe0
+  __DATA.__common: 0x18
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/libParallelCompression.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 95426323-4754-3550-93F1-73F06B2AB094
-  Functions: 1522
-  Symbols:   4067
+  UUID: 66862B8D-E171-3BB4-A9BA-188D5616DDBB
+  Functions: 1531
+  Symbols:   4098
   CStrings:  0
 
Symbols:
+ +[NetworkCapabilities briefDescriptionForCapabilities:]
+ +[NetworkCapabilities descriptionForCapabilities:]
+ +[SMNAction setOfClassesToDecodeInTheResult]
+ +[SMNBundleInfoAction setOfClassesToDecodeInTheResult]
+ +[SMNKeychainTransferAction setOfClassesToDecodeInTheResult]
+ +[SMNPathInfoAction setOfClassesToDecodeInTheResult]
+ +[SMNWirelessConnectAction setOfClassesToDecodeInTheResult]
+ +[SMNWirelessDisconnectAction setOfClassesToDecodeInTheResult]
+ +[SMNWirelessInfoAction setOfClassesToDecodeInTheResult]
+ -[SMNNetworkSession lastNetworkConfigurationChangeDate]
+ -[SMNNetworkSession setLastNetworkConfigurationChangeDate:]
+ -[SMNWirelessController countNetworksPerChannel:error:]
+ -[SMNWirelessController dedicatedAcessPointSSID]
+ -[SMNWirelessController randomAccessPointPassword]
+ -[SMNWirelessController randomAccessPointSSID]
+ GCC_except_table188
+ GCC_except_table189
+ GCC_except_table211
+ OBJC_IVAR_$_SMNNetworkSession._lastNetworkConfigurationChangeDate
+ _CFArrayGetCount
+ _CFBooleanGetValue
+ _NSStringFromClass
+ _OBJC_CLASS_$_NSRegularExpression
+ _OUTLINED_FUNCTION_0
+ _SCDynamicStoreCopyValue
+ __32-[SMNNetworkSession startServer]_block_invoke.128
+ __32-[SMNNetworkSession startServer]_block_invoke.138
+ __32-[SMNNetworkSession startServer]_block_invoke_2.131
+ __37-[SMNConnection startControlWatchdog]_block_invoke.328
+ __47-[SMNConnection writeCommandToControl:payload:]_block_invoke.256
+ __55-[SMNWirelessController channelForDedicatedAccessPoint]_block_invoke.321
+ ___55-[SMNWirelessController channelForDedicatedAccessPoint]_block_invoke
+ ___block_descriptor_32_e36_B24?0"CWChannel"8"NSDictionary"16l
+ ___block_descriptor_41_e8_32s_e33_q24?0"CWChannel"8"CWChannel"16l
+ __block_literal_global.284
+ _kSCPropNetIPv6Addresses
+ _kSCPropNetLinkActive
+ _objc_msgSend$countNetworksPerChannel:error:
+ _objc_msgSend$descriptionForCapabilities:
+ _objc_msgSend$doubleValue
+ _objc_msgSend$firstMatchInString:options:range:
+ _objc_msgSend$lastNetworkConfigurationChangeDate
+ _objc_msgSend$numberOfRanges
+ _objc_msgSend$numberWithDouble:
+ _objc_msgSend$predicateWithBlock:
+ _objc_msgSend$randomAccessPointPassword
+ _objc_msgSend$randomAccessPointSSID
+ _objc_msgSend$rangeAtIndex:
+ _objc_msgSend$regularExpressionWithPattern:options:error:
+ _objc_msgSend$setLastNetworkConfigurationChangeDate:
+ _objc_msgSend$sortedArrayUsingComparator:
+ _objc_msgSend$sortedArrayUsingSelector:
+ _objc_msgSend$timeIntervalSinceDate:
- +[SMNAction descriptionForActionID:]
- -[SMNAction setOfClassesToDecodeInTheResult]
- -[SMNBundleInfoAction setOfClassesToDecodeInTheResult]
- -[SMNKeychainTransferAction setOfClassesToDecodeInTheResult]
- -[SMNPathInfoAction setOfClassesToDecodeInTheResult]
- -[SMNWirelessConnectAction setOfClassesToDecodeInTheResult]
- -[SMNWirelessDisconnectAction setOfClassesToDecodeInTheResult]
- -[SMNWirelessInfoAction setOfClassesToDecodeInTheResult]
- GCC_except_table186
- GCC_except_table187
- GCC_except_table207
- _UTTypeCopyDescription
- __32-[SMNNetworkSession startServer]_block_invoke.131
- __32-[SMNNetworkSession startServer]_block_invoke.141
- __32-[SMNNetworkSession startServer]_block_invoke_2.134
- __37-[SMNConnection startControlWatchdog]_block_invoke.331
- __47-[SMNConnection writeCommandToControl:payload:]_block_invoke.259
- _objc_msgSend$descriptionForActionID:
- _objc_msgSend$randomAcessPointPassword
- _objc_msgSend$randomAcessPointSSID
- _objc_msgSend$stringByAppendingFormat:
- _objc_retainAutoreleaseReturnValue

```
