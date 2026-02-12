## com.apple.driver.AppleHPM

> `com.apple.driver.AppleHPM`

```diff

-614.60.7.0.0
-  __TEXT.__cstring: 0x12a01
+614.80.20.0.0
+  __TEXT.__cstring: 0x13417
   __TEXT.__const: 0xd8
   __TEXT.__os_log: 0x1e8
-  __TEXT_EXEC.__text: 0x5beb8
+  __TEXT_EXEC.__text: 0x5db10
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x6c9
   __DATA.__common: 0x680

   __DATA_CONST.__auth_ptr: 0x20
   __DATA_CONST.__mod_init_func: 0x140
   __DATA_CONST.__mod_term_func: 0x140
-  __DATA_CONST.__const: 0x21120
+  __DATA_CONST.__const: 0x21598
   __DATA_CONST.__kalloc_type: 0xc40
-  UUID: 4D283953-5BE9-342D-8EA3-2FB9AD86C777
-  Functions: 1653
-  Symbols:   2561
+  UUID: EA13A121-23E5-3F01-B6BD-020FAC8D65D2
+  Functions: 1673
+  Symbols:   2581
   CStrings:  0
 
Symbols:
+ __ZN17AppleHPMInterface14setupDP1ClientEv
+ __ZN17AppleHPMInterface14setupDP2ClientEv
+ __ZN17AppleHPMInterface14setupDP3ClientEv
+ __ZN17AppleHPMInterface14setupDP4ClientEv
+ __ZN17AppleHPMInterface14setupPCIClientEv
+ __ZN17AppleHPMInterface20createUSB3PortObjectEPP24IOPortTransportStateUSB3j
+ __ZN17AppleHPMInterface20setupUSBTunnelClientEv
+ __ZN17AppleHPMInterface25setupUSBType2TunnelClientEv
+ __ZN17AppleHPMInterface28tunnelClientChangeWithParamsEP26IOTBTTunnelClientInterfacebj
+ __ZN17AppleTCController14setupDP1ClientEv
+ __ZN17AppleTCController14setupDP2ClientEv
+ __ZN17AppleTCController14setupPCIClientEv
+ __ZN17AppleTCController20createUSB3PortObjectEPP24IOPortTransportStateUSB3j
+ __ZN17AppleTCController20setupUSBTunnelClientEv
+ __ZN17AppleTCController25setupUSBType2TunnelClientEv
+ __ZN17AppleTCController28tunnelClientChangeWithParamsEP26IOTBTTunnelClientInterfacebj
+ __ZN17AppleTCController28tunnelClientChangeWithParamsEP26IOTBTTunnelClientInterfacebj_vfpthunk_
+ __ZN23AppleHPMInterfaceType1812poweredStartEv
+ __ZN23AppleHPMInterfaceType1830stopCableDiscoveryTimeoutTimerEv
+ __ZN23AppleHPMInterfaceType1830tCableDiscoveryTimeoutCallbackEP18IOTimerEventSource
+ __ZN23AppleHPMInterfaceType1830tCableDiscoveryTimeoutCallbackEP18IOTimerEventSource_vfpthunk_
+ __ZN23AppleHPMInterfaceType1831startCableDiscoveryTimeoutTimerEv
+ __ZN23AppleTCControllerType1220createUSB3PortObjectEPP24IOPortTransportStateUSB3j
+ __ZN36AppleTCControllerAssignableTransport20createUSB3PortObjectEPP24IOPortTransportStateUSB3j
- __ZN17AppleHPMInterface20createUSB3PortObjectEPP24IOPortTransportStateUSB3
- __ZN17AppleTCController20createUSB3PortObjectEPP24IOPortTransportStateUSB3
- __ZN23AppleTCControllerType1220createUSB3PortObjectEPP24IOPortTransportStateUSB3
- __ZN36AppleTCControllerAssignableTransport20createUSB3PortObjectEPP24IOPortTransportStateUSB3

```
