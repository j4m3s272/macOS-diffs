## Rapport

> `/System/Library/PrivateFrameworks/Rapport.framework/Versions/A/Rapport`

```diff

-716.400.31.0.0
-  __TEXT.__text: 0xa8578
-  __TEXT.__auth_stubs: 0x1c40
+716.500.113.0.0
+  __TEXT.__text: 0xa99a4
+  __TEXT.__auth_stubs: 0x1c30
   __TEXT.__objc_methlist: 0x8f5c
-  __TEXT.__const: 0x3a68
-  __TEXT.__cstring: 0x14e84
-  __TEXT.__gcc_except_tab: 0x16f4
+  __TEXT.__const: 0x3ad8
+  __TEXT.__cstring: 0x14a8c
+  __TEXT.__gcc_except_tab: 0x16e0
   __TEXT.__oslogstring: 0x85d
   __TEXT.__swift5_typeref: 0x7e3
   __TEXT.__swift5_capture: 0x118

   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x26b0
-  __TEXT.__eh_frame: 0x900
-  __TEXT.__objc_classname: 0xae6
-  __TEXT.__objc_methname: 0x10ee1
-  __TEXT.__objc_methtype: 0x2bbe
-  __TEXT.__objc_stubs: 0x90a0
+  __TEXT.__unwind_info: 0x2aa0
+  __TEXT.__eh_frame: 0x8c8
+  __TEXT.__objc_classname: 0xc31
+  __TEXT.__objc_methname: 0x110f3
+  __TEXT.__objc_methtype: 0x2d34
+  __TEXT.__objc_stubs: 0x91c0
   __DATA_CONST.__got: 0x440
   __DATA_CONST.__const: 0x10f0
   __DATA_CONST.__objc_classlist: 0x2a8
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x150
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3b08
+  __DATA_CONST.__objc_selrefs: 0x3ad8
   __DATA_CONST.__objc_protorefs: 0xe8
   __DATA_CONST.__objc_superrefs: 0x1e0
   __DATA_CONST.__objc_arraydata: 0xb0
-  __AUTH_CONST.__auth_got: 0xe30
+  __AUTH_CONST.__auth_got: 0xe28
   __AUTH_CONST.__auth_ptr: 0x270
   __AUTH_CONST.__const: 0x2bd0
-  __AUTH_CONST.__cfstring: 0x5220
-  __AUTH_CONST.__objc_const: 0x109f0
+  __AUTH_CONST.__cfstring: 0x5240
+  __AUTH_CONST.__objc_const: 0x10a10
   __AUTH_CONST.__objc_intobj: 0x2b8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH.__objc_data: 0x850
   __AUTH.__data: 0x8e8
-  __DATA.__objc_ivar: 0x113c
+  __DATA.__objc_ivar: 0x1140
   __DATA.__data: 0x1eb0
-  __DATA.__bss: 0x2b30
+  __DATA.__bss: 0x2b20
   __DATA.__common: 0x70
   __DATA_DIRTY.__objc_data: 0x14a0
   __DATA_DIRTY.__data: 0x200
-  __DATA_DIRTY.__bss: 0x14
+  __DATA_DIRTY.__bss: 0x30
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CryptoKit.framework/Versions/A/CryptoKit

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A235CA98-5DF7-3A46-81CD-3F9ADA683036
-  Functions: 4625
-  Symbols:   8327
+  UUID: F135A4EF-AD5C-33AF-898C-327F9A9AD6DE
+  Functions: 4703
+  Symbols:   8420
   CStrings:  0
 
Symbols:
+ -[RPConnection _clientPairVerifyCompleted:].cold.1
+ -[RPConnection _clientPairVerifyCompleted:].cold.2
+ -[RPConnection _identityProofsAdd:update:].cold.1
+ OBJC_IVAR_$_RPConnection._startTimeoutSeconds
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __37-[RPConnection _clientPairSetupStart]_block_invoke.265
+ __37-[RPConnection _clientPairSetupStart]_block_invoke.278
+ __38-[RPConnection _clientConnectStartBLE]_block_invoke.226
+ __38-[RPConnection _clientPairVerifyStart]_block_invoke.305
+ __38-[RPConnection _clientPairVerifyStart]_block_invoke.309
+ __38-[RPConnection _clientPairVerifyStart]_block_invoke.313
+ __44-[RPConnection _configureForSessionPairing:]_block_invoke.736
+ __47-[RPConnection _serverPairSetupWithData:start:]_block_invoke.374
+ __65-[RPConnection _identityProofsVerifyHomeKitSignature:identifier:]_block_invoke.589
+ __66-[RPConnection _sendEncryptedEventID:data:xid:options:completion:]_block_invoke.433
+ __88-[RPConnection _sendEncryptedRequestID:request:xpcID:options:sendEntry:responseHandler:]_block_invoke.457
+ _objc_msgSend$dateFromString:
+ _objc_msgSend$getMeCard:queue:
+ _objc_msgSend$pairingValueUIVisibleUpdated:
+ _objc_msgSend$persistentDomainForName:
+ _objc_msgSend$rp_setQueue:
+ _objc_msgSend$setDateFormat:
+ _objc_msgSend$standardUserDefaults
+ _objc_msgSend$startPairingReceiverController:
+ _objc_msgSend$stringFromDate:
+ block_copy_helper.51
+ block_descriptor.53
+ block_destroy_helper.52
- __37-[RPConnection _clientPairSetupStart]_block_invoke.259
- __37-[RPConnection _clientPairSetupStart]_block_invoke.272
- __38-[RPConnection _clientConnectStartBLE]_block_invoke.220
- __38-[RPConnection _clientPairVerifyStart]_block_invoke.299
- __38-[RPConnection _clientPairVerifyStart]_block_invoke.303
- __38-[RPConnection _clientPairVerifyStart]_block_invoke.307
- __44-[RPConnection _configureForSessionPairing:]_block_invoke.724
- __47-[RPConnection _serverPairSetupWithData:start:]_block_invoke.368
- __65-[RPConnection _identityProofsVerifyHomeKitSignature:identifier:]_block_invoke.583
- __66-[RPConnection _sendEncryptedEventID:data:xid:options:completion:]_block_invoke.427
- __88-[RPConnection _sendEncryptedRequestID:request:xpcID:options:sendEntry:responseHandler:]_block_invoke.451
- block_copy_helper.50
- block_descriptor.52
- block_destroy_helper.51

```
