## libswiftCoreNFC.dylib

> `/System/iOSSupport/usr/lib/swift/libswiftCoreNFC.dylib`

```diff

 3.1.0.0.0
-  __TEXT.__text: 0x5260
-  __TEXT.__auth_stubs: 0x3a0
-  __TEXT.__objc_methlist: 0x55c
+  __TEXT.__text: 0x5228
+  __TEXT.__auth_stubs: 0x390
+  __TEXT.__objc_methlist: 0x56c
   __TEXT.__const: 0x748
-  __TEXT.__swift5_typeref: 0x2e8
+  __TEXT.__swift5_typeref: 0x2e0
   __TEXT.__swift5_capture: 0x1a0
-  __TEXT.__cstring: 0x30e
   __TEXT.__constg_swiftt: 0x1e0
   __TEXT.__swift5_reflstr: 0x1a0
   __TEXT.__swift5_fieldmd: 0x20c
   __TEXT.__swift5_builtin: 0x3c
+  __TEXT.__cstring: 0xa7
   __TEXT.__swift5_types: 0x2c
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x280
-  __TEXT.__objc_classname: 0x90
-  __TEXT.__objc_methname: 0xed7
-  __TEXT.__objc_methtype: 0x906
+  __TEXT.__unwind_info: 0x260
+  __TEXT.__objc_classname: 0xd1
+  __TEXT.__objc_methname: 0xef2
+  __TEXT.__objc_methtype: 0xafe
+  __TEXT.__objc_stubs: 0x4a0
   __DATA_CONST.__got: 0x28
   __DATA_CONST.__const: 0x38
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x328
+  __DATA_CONST.__objc_selrefs: 0x330
   __DATA_CONST.__objc_protorefs: 0x58
   __AUTH_CONST.__auth_got: 0x1d0
-  __AUTH_CONST.__auth_ptr: 0x50
+  __AUTH_CONST.__auth_ptr: 0x40
   __AUTH_CONST.__const: 0xcf8
-  __AUTH_CONST.__objc_const: 0x19c0
+  __AUTH_CONST.__objc_const: 0x1a08
   __AUTH.__objc_data: 0xf0
   __AUTH.__data: 0x30
-  __DATA.__data: 0x480
+  __DATA.__data: 0x470
   __DATA.__common: 0x1
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/iOSSupport/System/Library/Frameworks/CoreNFC.framework/Versions/A/CoreNFC

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: BB11033E-D986-3B75-B57B-C54A7570BE48
-  Functions: 311
-  Symbols:   737
+  UUID: B1D039C8-86CD-3036-BBE7-24B868731899
+  Functions: 308
+  Symbols:   766
   CStrings:  0
 
Symbols:
+ _objc_msgSend$asNFCFeliCaTag
+ _objc_msgSend$asNFCISO15693Tag
+ _objc_msgSend$asNFCISO7816Tag
+ _objc_msgSend$asNFCMiFareTag
+ _objc_msgSend$authenticateWithRequestFlags:cryptoSuiteIdentifier:message:completionHandler:
+ _objc_msgSend$challengeWithRequestFlags:cryptoSuiteIdentifier:message:completionHandler:
+ _objc_msgSend$connectToTag:completionHandler:
+ _objc_msgSend$connectedTag
+ _objc_msgSend$customCommandWithRequestFlag:customCommandCode:customRequestParameters:completionHandler:
+ _objc_msgSend$extendedFastReadMultipleBlocksWithRequestFlag:blockRange:completionHandler:
+ _objc_msgSend$extendedGetMultipleBlockSecurityStatusWithRequestFlag:blockRange:completionHandler:
+ _objc_msgSend$extendedReadSingleBlockWithRequestFlags:blockNumber:completionHandler:
+ _objc_msgSend$extendedWriteMultipleBlocksWithRequestFlags:blockRange:dataBlocks:completionHandler:
+ _objc_msgSend$fastReadMultipleBlocksWithRequestFlag:blockRange:completionHandler:
+ _objc_msgSend$getSystemInfoAndUIDWithRequestFlag:completionHandler:
+ _objc_msgSend$initWithPollingOption:swiftDelegate:queue:
+ _objc_msgSend$integerValue
+ _objc_msgSend$isAvailable
+ _objc_msgSend$keyUpdateWithRequestFlags:keyIdentifier:message:completionHandler:
+ _objc_msgSend$pollingWithSystemCode:requestCode:timeSlot:completionHandler:
+ _objc_msgSend$readBufferWithRequestFlags:completionHandler:
+ _objc_msgSend$readMultipleBlocksWithRequestFlags:blockRange:completionHandler:
+ _objc_msgSend$readSingleBlockWithRequestFlags:blockNumber:completionHandler:
+ _objc_msgSend$readWithoutEncryptionWithServiceCodeList:blockList:completionHandler:
+ _objc_msgSend$requestResponseWithCompletionHandler:
+ _objc_msgSend$requestServiceV2WithNodeCodeList:completionHandler:
+ _objc_msgSend$requestServiceWithNodeCodeList:completionHandler:
+ _objc_msgSend$requestSpecificationVersionWithCompletionHandler:
+ _objc_msgSend$requestSystemCodeWithCompletionHandler:
+ _objc_msgSend$resetModeWithCompletionHandler:
+ _objc_msgSend$sendCommandAPDU:completionHandler:
+ _objc_msgSend$sendFeliCaCommandPacket:completionHandler:
+ _objc_msgSend$sendMiFareCommand:completionHandler:
+ _objc_msgSend$sendMiFareISO7816Command:completionHandler:
+ _objc_msgSend$sendRequestWithFlag:commandCode:data:completionHandler:
+ _objc_msgSend$wellKnownTypeTextPayloadWithLocale:
+ _objc_msgSend$writeWithoutEncryptionWithServiceCodeList:blockList:blockData:completionHandler:
- _$s10Foundation6LocaleVMn
- _$s10Foundation6LocaleVSgMR
- _$s10Foundation6LocaleVSgMd
- _$s10Foundation6LocaleVSgWOb
- _$sSo14NFCISO15693TagP7CoreNFCE12authenticate12requestFlags21cryptoSuiteIdentifier7message13resultHandlerySo0A11RequestFlagV_Si10Foundation4DataVys6ResultOySo0a8ResponseO0V_AMts5Error_pGctFTm
- _$sSo14NFCISO15693TagP7CoreNFCE18readMultipleBlocks12requestFlags10blockRange13resultHandlerySo0A11RequestFlagV_So8_NSRangeVys6ResultOySay10Foundation4DataVGs5Error_pGctFTm
- ___chkstk_darwin
- _symbolic _____Sg 10Foundation6LocaleV

```
