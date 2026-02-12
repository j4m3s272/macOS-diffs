## SystemMigrationNetwork

> `/System/Library/PrivateFrameworks/SystemMigrationNetwork.framework/Versions/A/SystemMigrationNetwork`

```diff

-829.0.54.0.0
-  __TEXT.__text: 0x3dedc
+829.40.207.0.0
+  __TEXT.__text: 0x3e6bc
   __TEXT.__auth_stubs: 0x1020
-  __TEXT.__objc_methlist: 0x4470
+  __TEXT.__objc_methlist: 0x4520
   __TEXT.__const: 0x100
-  __TEXT.__cstring: 0x996f
+  __TEXT.__cstring: 0x9b15
   __TEXT.__gcc_except_tab: 0xdf0
   __TEXT.__oslogstring: 0xb
-  __TEXT.__unwind_info: 0xd78
-  __TEXT.__objc_classname: 0x60c
-  __TEXT.__objc_methname: 0xabd4
+  __TEXT.__unwind_info: 0xdb8
+  __TEXT.__objc_classname: 0x60f
+  __TEXT.__objc_methname: 0xabf7
   __TEXT.__objc_methtype: 0x1337
-  __TEXT.__objc_stubs: 0x90a0
-  __DATA_CONST.__got: 0x588
+  __TEXT.__objc_stubs: 0x90c0
+  __DATA_CONST.__got: 0x590
   __DATA_CONST.__const: 0x2e0
   __DATA_CONST.__objc_classlist: 0x1d8
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2940
-  __DATA_CONST.__objc_superrefs: 0x130
+  __DATA_CONST.__objc_selrefs: 0x2948
+  __DATA_CONST.__objc_superrefs: 0x138
   __DATA_CONST.__objc_arraydata: 0xf8
   __AUTH_CONST.__auth_got: 0x820
   __AUTH_CONST.__const: 0x7c0
-  __AUTH_CONST.__cfstring: 0x8b40
-  __AUTH_CONST.__objc_const: 0x6878
+  __AUTH_CONST.__cfstring: 0x8c40
+  __AUTH_CONST.__objc_const: 0x68b8
+  __AUTH_CONST.__objc_intobj: 0x2a0
+  __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_arrayobj: 0xd8
-  __AUTH_CONST.__objc_intobj: 0x288
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x1270
-  __DATA.__objc_ivar: 0x528
+  __DATA.__objc_ivar: 0x52c
   __DATA.__data: 0x318
-  __DATA.__common: 0x18
+  __DATA.__common: 0x12
   __DATA.__bss: 0xe0
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libParallelCompression.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 6E6D1B13-AD29-35FB-9E93-B07A96F210A9
-  Functions: 1508
-  Symbols:   4049
+  UUID: 7FD8CAE1-F03C-3123-B9E6-CB0D84C1270E
+  Functions: 1522
+  Symbols:   4068
   CStrings:  0
 
Symbols:
+ +[SMNKeychainTransferAction actionID]
+ +[SMNKeychainTransferAction actionWithPayload:]
+ +[SMNNetworkMigrationBrowser addLocalInstanceName:]
+ +[SMNNetworkMigrationBrowser addLocalInstanceName:].cold.1
+ -[SMNKeychainTransferAction .cxx_destruct]
+ -[SMNKeychainTransferAction data]
+ -[SMNKeychainTransferAction description]
+ -[SMNKeychainTransferAction initWithData:]
+ -[SMNKeychainTransferAction requestPayload]
+ -[SMNKeychainTransferAction resultData]
+ -[SMNKeychainTransferAction returnsData]
+ -[SMNKeychainTransferAction setData:]
+ -[SMNKeychainTransferAction setOfClassesToDecodeInTheResult]
+ -[SMNKeychainTransferAction setResultFromDict:]
+ -[SMNKeychainTransferAction success]
+ -[SMNNetworkMigrationBrowser .cxx_destruct]
+ -[SMNNetworkMigrationBrowser _decodedTxtRecordWithMyStringKeys:]
+ -[SMNNetworkMigrationBrowser allowLocalNetworkServer]
+ -[SMNNetworkMigrationBrowser automaticallySeeksFastestConnection]
+ -[SMNNetworkMigrationBrowser dealloc]
+ -[SMNNetworkMigrationBrowser initWithSystemAppearedBlock:andSystemDisappearedBlock:]
+ -[SMNNetworkMigrationBrowser localIdentity]
+ -[SMNNetworkMigrationBrowser secretPassword]
+ -[SMNNetworkMigrationBrowser serviceMapQueue]
+ -[SMNNetworkMigrationBrowser serviceToTxtRecordMap]
+ -[SMNNetworkMigrationBrowser session:benchmarkedSoftAP:infrastructureSample:]
+ -[SMNNetworkMigrationBrowser session:didFailConnectionToPeerNamed:]
+ -[SMNNetworkMigrationBrowser session:discoveredPeerNamed:]
+ -[SMNNetworkMigrationBrowser session:failedToResolvePeerNamed:errorCode:]
+ -[SMNNetworkMigrationBrowser session:finishedSamplingConnection:]
+ -[SMNNetworkMigrationBrowser session:newIncomingStream:]
+ -[SMNNetworkMigrationBrowser session:peerDisappeared:]
+ -[SMNNetworkMigrationBrowser session:peerNamed:updatedTxtRecord:]
+ -[SMNNetworkMigrationBrowser session:promotedNewConnectionToActive:]
+ -[SMNNetworkMigrationBrowser session:resolvedPeerNamed:txtRecord:]
+ -[SMNNetworkMigrationBrowser session:shouldAcceptPeerWithAddress:]
+ -[SMNNetworkMigrationBrowser session:streamClosing:]
+ -[SMNNetworkMigrationBrowser sessionDetectedNetworkConfigurationChanged:]
+ -[SMNNetworkMigrationBrowser sessionDeterminingFastestConnection:]
+ -[SMNNetworkMigrationBrowser sessionHasFasterConnectionAvailable:]
+ -[SMNNetworkMigrationBrowser sessionInterrupted:connection:active:didReplaceActiveConnection:]
+ -[SMNNetworkMigrationBrowser sessionIsActive:]
+ -[SMNNetworkMigrationBrowser sessionIsInterrupted:]
+ -[SMNNetworkMigrationBrowser session]
+ -[SMNNetworkMigrationBrowser setAllowLocalNetworkServer:]
+ -[SMNNetworkMigrationBrowser setAutomaticallySeeksFastestConnection:]
+ -[SMNNetworkMigrationBrowser setLocalIdentity:]
+ -[SMNNetworkMigrationBrowser setSecretPassword:]
+ -[SMNNetworkMigrationBrowser setServiceMapQueue:]
+ -[SMNNetworkMigrationBrowser setServiceToTxtRecordMap:]
+ -[SMNNetworkMigrationBrowser setSession:]
+ -[SMNNetworkMigrationBrowser setSystemAppearedBlock:]
+ -[SMNNetworkMigrationBrowser setSystemDisappearedBlock:]
+ -[SMNNetworkMigrationBrowser setUseSSL:]
+ -[SMNNetworkMigrationBrowser startWithType:]
+ -[SMNNetworkMigrationBrowser start]
+ -[SMNNetworkMigrationBrowser stop]
+ -[SMNNetworkMigrationBrowser systemAppearedBlock]
+ -[SMNNetworkMigrationBrowser systemDisappearedBlock]
+ -[SMNNetworkMigrationBrowser useSSL]
+ OBJC_IVAR_$_SMNKeychainTransferAction._data
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser._allowLocalNetworkServer
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser._automaticallySeeksFastestConnection
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser._localIdentity
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser._serviceMapQueue
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser._serviceToTxtRecordMap
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser._session
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser._systemAppearedBlock
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser._systemDisappearedBlock
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser._useSSL
+ OBJC_IVAR_$_SMNNetworkMigrationBrowser.secretPassword
+ _OBJC_CLASS_$_SMNKeychainTransferAction
+ _OBJC_METACLASS_$_SMNKeychainTransferAction
+ __OBJC_$_CLASS_METHODS_SMNKeychainTransferAction
+ __OBJC_$_CLASS_METHODS_SMNNetworkMigrationBrowser
+ __OBJC_$_INSTANCE_METHODS_SMNKeychainTransferAction
+ __OBJC_$_INSTANCE_METHODS_SMNNetworkMigrationBrowser
+ __OBJC_$_INSTANCE_VARIABLES_SMNKeychainTransferAction
+ __OBJC_$_INSTANCE_VARIABLES_SMNNetworkMigrationBrowser
+ __OBJC_$_PROP_LIST_SMNKeychainTransferAction
+ __OBJC_$_PROP_LIST_SMNNetworkMigrationBrowser
+ __OBJC_CLASS_PROTOCOLS_$_SMNNetworkMigrationBrowser
+ __OBJC_CLASS_RO_$_SMNKeychainTransferAction
+ __OBJC_METACLASS_RO_$_SMNKeychainTransferAction
+ ___51+[SMNNetworkMigrationBrowser addLocalInstanceName:]_block_invoke
+ ___54-[SMNNetworkMigrationBrowser session:peerDisappeared:]_block_invoke
+ ___66-[SMNNetworkMigrationBrowser session:resolvedPeerNamed:txtRecord:]_block_invoke
+ _objc_msgSend$setData:
- +[SMNNetworkSourceFinder addLocalInstanceName:]
- +[SMNNetworkSourceFinder addLocalInstanceName:].cold.1
- -[SMNNetworkSourceFinder .cxx_destruct]
- -[SMNNetworkSourceFinder _decodedTxtRecordWithMyStringKeys:]
- -[SMNNetworkSourceFinder allowLocalNetworkServer]
- -[SMNNetworkSourceFinder automaticallySeeksFastestConnection]
- -[SMNNetworkSourceFinder dealloc]
- -[SMNNetworkSourceFinder initWithSystemAppearedBlock:andSystemDisappearedBlock:]
- -[SMNNetworkSourceFinder localIdentity]
- -[SMNNetworkSourceFinder secretPassword]
- -[SMNNetworkSourceFinder serviceMapQueue]
- -[SMNNetworkSourceFinder serviceToTxtRecordMap]
- -[SMNNetworkSourceFinder session:benchmarkedSoftAP:infrastructureSample:]
- -[SMNNetworkSourceFinder session:didFailConnectionToPeerNamed:]
- -[SMNNetworkSourceFinder session:discoveredPeerNamed:]
- -[SMNNetworkSourceFinder session:failedToResolvePeerNamed:errorCode:]
- -[SMNNetworkSourceFinder session:finishedSamplingConnection:]
- -[SMNNetworkSourceFinder session:newIncomingStream:]
- -[SMNNetworkSourceFinder session:peerDisappeared:]
- -[SMNNetworkSourceFinder session:peerNamed:updatedTxtRecord:]
- -[SMNNetworkSourceFinder session:promotedNewConnectionToActive:]
- -[SMNNetworkSourceFinder session:resolvedPeerNamed:txtRecord:]
- -[SMNNetworkSourceFinder session:shouldAcceptPeerWithAddress:]
- -[SMNNetworkSourceFinder session:streamClosing:]
- -[SMNNetworkSourceFinder sessionDetectedNetworkConfigurationChanged:]
- -[SMNNetworkSourceFinder sessionDeterminingFastestConnection:]
- -[SMNNetworkSourceFinder sessionHasFasterConnectionAvailable:]
- -[SMNNetworkSourceFinder sessionInterrupted:connection:active:didReplaceActiveConnection:]
- -[SMNNetworkSourceFinder sessionIsActive:]
- -[SMNNetworkSourceFinder sessionIsInterrupted:]
- -[SMNNetworkSourceFinder session]
- -[SMNNetworkSourceFinder setAllowLocalNetworkServer:]
- -[SMNNetworkSourceFinder setAutomaticallySeeksFastestConnection:]
- -[SMNNetworkSourceFinder setLocalIdentity:]
- -[SMNNetworkSourceFinder setSecretPassword:]
- -[SMNNetworkSourceFinder setServiceMapQueue:]
- -[SMNNetworkSourceFinder setServiceToTxtRecordMap:]
- -[SMNNetworkSourceFinder setSession:]
- -[SMNNetworkSourceFinder setSystemAppearedBlock:]
- -[SMNNetworkSourceFinder setSystemDisappearedBlock:]
- -[SMNNetworkSourceFinder setUseSSL:]
- -[SMNNetworkSourceFinder startWithType:]
- -[SMNNetworkSourceFinder start]
- -[SMNNetworkSourceFinder stop]
- -[SMNNetworkSourceFinder systemAppearedBlock]
- -[SMNNetworkSourceFinder systemDisappearedBlock]
- -[SMNNetworkSourceFinder useSSL]
- OBJC_IVAR_$_SMNNetworkSourceFinder._allowLocalNetworkServer
- OBJC_IVAR_$_SMNNetworkSourceFinder._automaticallySeeksFastestConnection
- OBJC_IVAR_$_SMNNetworkSourceFinder._localIdentity
- OBJC_IVAR_$_SMNNetworkSourceFinder._serviceMapQueue
- OBJC_IVAR_$_SMNNetworkSourceFinder._serviceToTxtRecordMap
- OBJC_IVAR_$_SMNNetworkSourceFinder._session
- OBJC_IVAR_$_SMNNetworkSourceFinder._systemAppearedBlock
- OBJC_IVAR_$_SMNNetworkSourceFinder._systemDisappearedBlock
- OBJC_IVAR_$_SMNNetworkSourceFinder._useSSL
- OBJC_IVAR_$_SMNNetworkSourceFinder.secretPassword
- _OBJC_CLASS_$_SMNNetworkSourceFinder
- _OBJC_METACLASS_$_SMNNetworkSourceFinder
- __OBJC_$_CLASS_METHODS_SMNNetworkSourceFinder
- __OBJC_$_INSTANCE_METHODS_SMNNetworkSourceFinder
- __OBJC_$_INSTANCE_VARIABLES_SMNNetworkSourceFinder
- __OBJC_$_PROP_LIST_SMNNetworkSourceFinder
- __OBJC_CLASS_PROTOCOLS_$_SMNNetworkSourceFinder
- __OBJC_CLASS_RO_$_SMNNetworkSourceFinder
- __OBJC_METACLASS_RO_$_SMNNetworkSourceFinder
- ___47+[SMNNetworkSourceFinder addLocalInstanceName:]_block_invoke
- ___50-[SMNNetworkSourceFinder session:peerDisappeared:]_block_invoke
- ___62-[SMNNetworkSourceFinder session:resolvedPeerNamed:txtRecord:]_block_invoke

```
