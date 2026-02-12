## MobileMulticastTransfer

> `/System/Library/PrivateFrameworks/MobileMulticastTransfer.framework/Versions/A/MobileMulticastTransfer`

```diff

-153.0.1.0.0
-  __TEXT.__text: 0x2fa8c
+153.40.16.0.0
+  __TEXT.__text: 0x307e0
   __TEXT.__auth_stubs: 0xa80
-  __TEXT.__objc_methlist: 0x1568
+  __TEXT.__objc_methlist: 0x1580
   __TEXT.__const: 0x48e0
-  __TEXT.__cstring: 0xe53
-  __TEXT.__oslogstring: 0x36a9
+  __TEXT.__cstring: 0xeaf
+  __TEXT.__oslogstring: 0x385e
   __TEXT.__gcc_except_tab: 0x654
-  __TEXT.__unwind_info: 0xcf0
+  __TEXT.__unwind_info: 0xd30
   __TEXT.__objc_classname: 0x31a
-  __TEXT.__objc_methname: 0x366e
-  __TEXT.__objc_methtype: 0x159a
-  __TEXT.__objc_stubs: 0x28e0
+  __TEXT.__objc_methname: 0x3702
+  __TEXT.__objc_methtype: 0x1517
+  __TEXT.__objc_stubs: 0x2980
   __DATA_CONST.__got: 0x1f0
   __DATA_CONST.__const: 0x160
   __DATA_CONST.__objc_classlist: 0x98
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xcc0
+  __DATA_CONST.__objc_selrefs: 0xce0
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x98
   __AUTH_CONST.__auth_got: 0x550
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x2a40
-  __AUTH_CONST.__cfstring: 0x940
-  __AUTH_CONST.__objc_const: 0x4988
+  __AUTH_CONST.__const: 0x2b30
+  __AUTH_CONST.__cfstring: 0x980
+  __AUTH_CONST.__objc_const: 0x49a0
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x5f0
-  __DATA.__objc_ivar: 0x274
+  __DATA.__objc_ivar: 0x278
   __DATA.__data: 0x5a0
   __DATA.__bss: 0x38
   __DATA.__common: 0x10

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9ABBB28F-2C9F-3BBF-B6DC-55D49F4A5A49
-  Functions: 1284
-  Symbols:   2948
+  UUID: 8F20F82D-C452-31F9-852B-130DA24F3940
+  Functions: 1308
+  Symbols:   2992
   CStrings:  0
 
Symbols:
+ -[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:].cold.3
+ -[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]
+ -[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:].cold.1
+ -[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:].cold.2
+ -[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:].cold.3
+ -[MIBUNANPublisher terminateMulticastSessionWithPeer:withCompletion:]
+ -[WiFiMACAddress(MIBUExtension) initWithLinkIPv6AddressString:]
+ OBJC_IVAR_$_MIBUNWServerController._nanIPv6AddrMapping
+ __37-[MIBUNANPublisher publisherStarted:]_block_invoke.154
+ __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.138
+ __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.138.cold.1
+ __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.141
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.148
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.148.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.148.cold.2
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.152
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.152.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.157
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.157.cold.1
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.cold.4
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke_2.149
+ __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke_2.149.cold.1
+ __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.127
+ __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.127.cold.1
+ __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.127.cold.2
+ __51-[MIBUNANPublisher publisher:terminatedWithReason:]_block_invoke.165
+ __53-[MIBUNANPublisher publisher:failedToStartWithError:]_block_invoke.157
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.144
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.144.cold.1
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.144.cold.2
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke_2.145
+ __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke_2.145.cold.1
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.189
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.189.cold.1
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.189.cold.2
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.189.cold.3
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.192
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.192.cold.1
+ __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.195
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.93
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.93.cold.1
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.99
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.99.cold.1
+ __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.99.cold.2
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.110
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.110.cold.1
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.116
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.116.cold.1
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.116.cold.2
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke.cold.1
+ __70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke_2.cold.1
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.164
+ __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.164.cold.1
+ __75-[MIBUNANPublisher publisher:receivedDataBlobForMulticastSession:fromPeer:]_block_invoke.200
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.173
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.173.cold.1
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.173.cold.2
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.173.cold.3
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.176
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.176.cold.1
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.181
+ __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.185
+ ___69-[MIBUNANPublisher terminateMulticastSessionWithPeer:withCompletion:]_block_invoke
+ ___70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke
+ ___70-[MIBUNANPublisher _terminateMulticastSessionWithPeer:withCompletion:]_block_invoke_2
+ ___block_descriptor_56_e8_32s40s48bs_e8_v16?0q8l
+ __block_literal_global.109
+ __block_literal_global.112
+ __block_literal_global.129
+ __block_literal_global.171
+ __block_literal_global.176
+ __block_literal_global.188
+ __block_literal_global.191
+ __block_literal_global.194
+ __block_literal_global.197
+ __block_literal_global.199
+ _objc_msgSend$_terminateMulticastSessionWithPeer:withCompletion:
+ _objc_msgSend$initWithLinkIPv6AddressString:
+ _objc_msgSend$initWithLinkLocalIPv6Address:
+ _objc_msgSend$terminateMulticastSession:completionHandler:
+ _objc_msgSend$terminateMulticastSessionWithPeer:withCompletion:
- __37-[MIBUNANPublisher publisherStarted:]_block_invoke.135
- __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.119
- __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.119.cold.1
- __45-[MIBUNANPublisher _handleFailureDueToError:]_block_invoke.122
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.150
- __49-[MIBUNWServerController clientDeviceDidCheckIn:]_block_invoke.150.cold.1
- __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.108
- __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.108.cold.1
- __50-[MIBUNANPublisher _multicastData:withCompletion:]_block_invoke.108.cold.2
- __51-[MIBUNANPublisher publisher:terminatedWithReason:]_block_invoke.146
- __53-[MIBUNANPublisher publisher:failedToStartWithError:]_block_invoke.138
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.125
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.125.cold.1
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke.125.cold.2
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke_2.126
- __56-[MIBUNANPublisher _handleNANDataSessionExpiredForPeer:]_block_invoke_2.126.cold.1
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.170
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.170.cold.1
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.170.cold.2
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.170.cold.3
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.173
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.173.cold.1
- __61-[MIBUNANPublisher publisher:dataTerminatedForHandle:reason:]_block_invoke.176
- __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.96
- __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.96.cold.1
- __65-[MIBUNANPublisher _terminateDataSessionWithPeer:withCompletion:]_block_invoke.96.cold.2
- __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.157
- __72-[MIBUNWServerController clientDevice:didCheckOutWithError:withSummary:]_block_invoke.157.cold.1
- __75-[MIBUNANPublisher publisher:receivedDataBlobForMulticastSession:fromPeer:]_block_invoke.181
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.154
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.154.cold.1
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.154.cold.2
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.154.cold.3
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.157
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.157.cold.1
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.162
- __93-[MIBUNANPublisher publisher:dataConfirmedForHandle:localInterfaceIndex:serviceSpecificInfo:]_block_invoke.166
- __block_literal_global.104
- __block_literal_global.115
- __block_literal_global.124
- __block_literal_global.137
- __block_literal_global.169
- __block_literal_global.180

```
