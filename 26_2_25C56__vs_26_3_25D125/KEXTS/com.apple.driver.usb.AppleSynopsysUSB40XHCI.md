## com.apple.driver.usb.AppleSynopsysUSB40XHCI

> `com.apple.driver.usb.AppleSynopsysUSB40XHCI`

```diff

-679.60.2.0.0
-  __TEXT.__cstring: 0x3236
+679.80.5.0.0
+  __TEXT.__cstring: 0x325f
   __TEXT.__const: 0x8
   __TEXT.__os_log: 0xc791
-  __TEXT_EXEC.__text: 0x768ec
+  __TEXT_EXEC.__text: 0x769c0
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xc8
   __DATA.__common: 0x218

   __DATA_CONST.__got: 0xb0
   __DATA_CONST.__mod_init_func: 0x68
   __DATA_CONST.__mod_term_func: 0x68
-  __DATA_CONST.__const: 0x7788
+  __DATA_CONST.__const: 0x78e0
   __DATA_CONST.__kalloc_type: 0x340
-  UUID: DA886716-64F4-3197-A143-57A70E7D386A
-  Functions: 474
-  Symbols:   1887
+  UUID: 6C12CE9E-EE1A-3288-804C-6E5A039C9C40
+  Functions: 478
+  Symbols:   1897
   CStrings:  0
 
Symbols:
+ __ZN12AppleUSBXHCI12createTDPoolEv
+ __ZN12AppleUSBXHCI12restoreStateEv
+ __ZN12AppleUSBXHCI13portInterruptEPKN15StandardUSBXHCI18StandardUSBXHCITRBE
+ __ZN12AppleUSBXHCI24cacheCapabilityRegistersEv
+ __ZN12AppleUSBXHCI9saveStateEv
+ __ZN16AppleUSBXHCIPort12getPortSpeedEv
+ __ZN22AppleUSBHostController16applyAllTunablesEv
+ __ZNK21AppleUSB30XHCIARMPort16transportMatchesEP23IOPortTransportStateUSB
+ __ZNK22AppleUSBHostController17applyTunablesDataEP18IOMemoryDescriptorP6OSData
- __ZN12AppleUSBXHCI14messageClientsEjPvm
- __ZNK16AppleUSBXHCIPort12getPortSpeedEv

```
