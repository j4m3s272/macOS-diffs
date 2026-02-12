## WiFiPeerToPeer

> `/System/Library/PrivateFrameworks/WiFiPeerToPeer.framework/Versions/A/WiFiPeerToPeer`

```diff

-825.80.0.0.0
-  __TEXT.__text: 0x24050
+830.8.0.0.0
+  __TEXT.__text: 0x24250
   __TEXT.__auth_stubs: 0x480
-  __TEXT.__objc_methlist: 0x338c
-  __TEXT.__const: 0xa0
-  __TEXT.__cstring: 0x5401
-  __TEXT.__oslogstring: 0x7e2
+  __TEXT.__objc_methlist: 0x33a4
+  __TEXT.__const: 0xb0
+  __TEXT.__cstring: 0x5467
+  __TEXT.__oslogstring: 0x85f
   __TEXT.__gcc_except_tab: 0x380
-  __TEXT.__unwind_info: 0x970
+  __TEXT.__unwind_info: 0x978
   __TEXT.__objc_classname: 0x779
-  __TEXT.__objc_methname: 0x8196
-  __TEXT.__objc_methtype: 0x1bcb
-  __TEXT.__objc_stubs: 0x41a0
+  __TEXT.__objc_methname: 0x820d
+  __TEXT.__objc_methtype: 0x1ba1
+  __TEXT.__objc_stubs: 0x41c0
   __DATA_CONST.__got: 0x1e0
-  __DATA_CONST.__const: 0x3a8
+  __DATA_CONST.__const: 0x388
   __DATA_CONST.__objc_classlist: 0x140
   __DATA_CONST.__objc_protolist: 0xc0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1728
+  __DATA_CONST.__objc_selrefs: 0x1738
   __DATA_CONST.__objc_protorefs: 0x90
   __DATA_CONST.__objc_superrefs: 0x130
   __AUTH_CONST.__auth_got: 0x250
-  __AUTH_CONST.__const: 0xe90
+  __AUTH_CONST.__const: 0xec0
   __AUTH_CONST.__cfstring: 0x3500
-  __AUTH_CONST.__objc_const: 0x5918
-  __AUTH.__objc_data: 0x1e0
+  __AUTH_CONST.__objc_const: 0x5920
+  __AUTH.__objc_data: 0x1b8
   __DATA.__objc_ivar: 0x42c
   __DATA.__data: 0x900
-  __DATA_DIRTY.__objc_data: 0xaa0
+  __DATA_DIRTY.__objc_data: 0xac8
   __DATA_DIRTY.__bss: 0x70
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: ABBCF77D-75DD-3576-8E66-DBAC9C85AA66
-  Functions: 1061
-  Symbols:   2662
+  UUID: 555D4A38-62B5-3AB0-B956-56681EAE3C63
+  Functions: 1062
+  Symbols:   2664
   CStrings:  0
 
Symbols:
+ +[WiFiAwareDatapathPerformanceReport performanceFor:datapathType:peerMacAddress:]
+ -[WiFiAwareDataSession datapathPairingDidSucceedWithPairingKeyStoreID:deviceID:]
+ -[WiFiAwarePublisher publishPairingDidSucceedWithPairingKeyStoreID:deviceID:]
+ GCC_except_table47
+ __115-[WiFiAwareDataSession datapathPairingRequestStartedWithPairingMethod:pairingAuthenticationInputCompletionHandler:]_block_invoke.128
+ __115-[WiFiAwareDataSession datapathPairingRequestStartedWithPairingMethod:pairingAuthenticationInputCompletionHandler:]_block_invoke.131
+ __115-[WiFiAwareDataSession datapathPairingRequestStartedWithPairingMethod:pairingAuthenticationInputCompletionHandler:]_block_invoke.137
+ __77-[WiFiAwarePublisher generateDiversifiedPINForDataSession:completionHandler:]_block_invoke.125
+ __79-[WiFiAwarePublisher generateStatisticsReportForDataSession:completionHandler:]_block_invoke.120
+ ___81+[WiFiAwareDatapathPerformanceReport performanceFor:datapathType:peerMacAddress:]_block_invoke
+ ___block_descriptor_49_e8_32s_e40_v24?0"<WiFiP2PXPCProtocol>"8?<v?>16l
+ _objc_msgSend$pairingRequestCompletedForDataSession:pairingKeyStoreID:deviceID:
+ _objc_msgSend$pairingRequestCompletedForPublisher:pairingKeyStoreID:deviceID:
+ _objc_msgSend$queryPerformanceReportFor:datapathType:peerMacAddress:completion:
- +[WiFiAwareDatapathPerformanceReport performanceFor:datapathType:]
- -[WiFiAwareDataSession datapathConfirmedForPeerDataAddress:serviceSpecificInfo:pairingKeyStoreID:]
- GCC_except_table48
- __115-[WiFiAwareDataSession datapathPairingRequestStartedWithPairingMethod:pairingAuthenticationInputCompletionHandler:]_block_invoke.130
- __115-[WiFiAwareDataSession datapathPairingRequestStartedWithPairingMethod:pairingAuthenticationInputCompletionHandler:]_block_invoke.133
- __115-[WiFiAwareDataSession datapathPairingRequestStartedWithPairingMethod:pairingAuthenticationInputCompletionHandler:]_block_invoke.139
- __77-[WiFiAwarePublisher generateDiversifiedPINForDataSession:completionHandler:]_block_invoke.122
- __79-[WiFiAwarePublisher generateStatisticsReportForDataSession:completionHandler:]_block_invoke.117
- ___66+[WiFiAwareDatapathPerformanceReport performanceFor:datapathType:]_block_invoke
- ___block_descriptor_41_e40_v24?0"<WiFiP2PXPCProtocol>"8?<v?>16l
- _objc_msgSend$dataSession:confirmedForPeerDataAddress:serviceSpecificInfo:pairingKeyStoreID:
- _objc_msgSend$queryPerformanceReportFor:datapathType:completion:

```
