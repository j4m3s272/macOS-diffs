## com.apple.driver.usb.AppleUSBXHCIPCI

> `com.apple.driver.usb.AppleUSBXHCIPCI`

```diff

-1493.60.8.0.1
-  __TEXT.__cstring: 0x2f41
+1504.81.1.0.0
+  __TEXT.__cstring: 0x2f5a
   __TEXT.__os_log: 0x1809
   __TEXT.__const: 0x10
-  __TEXT_EXEC.__text: 0x1ed48
+  __TEXT_EXEC.__text: 0x1ee3c
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x20c
   __DATA.__common: 0x3a8
-  __DATA_CONST.__auth_got: 0x338
+  __DATA_CONST.__auth_got: 0x328
   __DATA_CONST.__got: 0x110
   __DATA_CONST.__mod_init_func: 0x80
   __DATA_CONST.__mod_term_func: 0x80
-  __DATA_CONST.__const: 0x2bc38
+  __DATA_CONST.__const: 0x2be00
   __DATA_CONST.__kalloc_type: 0x5c0
-  UUID: 7559A41B-8F16-3471-9209-B8253C8615A9
-  Functions: 615
-  Symbols:   1748
+  UUID: 27D43CF6-8666-39A1-BCBF-DFD6B98CFF34
+  Functions: 591
+  Symbols:   1733
   CStrings:  0
 
Symbols:
+ __ZN12AppleUSBXHCI12createTDPoolEv
+ __ZN12AppleUSBXHCI12restoreStateEv
+ __ZN12AppleUSBXHCI13portInterruptEPKN15StandardUSBXHCI18StandardUSBXHCITRBE
+ __ZN12AppleUSBXHCI24cacheCapabilityRegistersEv
+ __ZN12AppleUSBXHCI9saveStateEv
+ __ZN16AppleUSBXHCIPort12getPortSpeedEv
+ __ZN22AppleUSBHostController16applyAllTunablesEv
+ __ZN22AppleUSBHostController6attachEP9IOService
+ __ZNK16AppleUSBHostPort16transportMatchesEP23IOPortTransportStateUSB
+ __ZNK22AppleUSBHostController17applyTunablesDataEP18IOMemoryDescriptorP6OSData
- __ZN12AppleUSBXHCI14messageClientsEjPvm
- __ZN18AppleUSBXHCITDPool5getTDEv
- __ZN18AppleUSBXHCITDPool8returnTDEP14AppleUSBXHCITD
- __ZNK16AppleUSBXHCIPort12getPortSpeedEv

```
