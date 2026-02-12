## com.apple.driver.usb.AppleSynopsysUSBXHCI

> `com.apple.driver.usb.AppleSynopsysUSBXHCI`

```diff

-679.60.2.0.0
-  __TEXT.__cstring: 0x4537
+679.80.5.0.0
+  __TEXT.__cstring: 0x4574
   __TEXT.__os_log: 0x6a34
   __TEXT.__const: 0x20
-  __TEXT_EXEC.__text: 0x4c0d4
+  __TEXT_EXEC.__text: 0x4c1c4
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xc8
   __DATA.__common: 0x2b8

   __DATA_CONST.__got: 0x118
   __DATA_CONST.__mod_init_func: 0x88
   __DATA_CONST.__mod_term_func: 0x88
-  __DATA_CONST.__const: 0xb678
+  __DATA_CONST.__const: 0xb858
   __DATA_CONST.__kalloc_type: 0x4c0
-  UUID: 4ABECB93-CDA9-3068-B435-6C4AE0224A6D
-  Functions: 602
-  Symbols:   1826
+  UUID: 3B6327A4-AB28-34E2-984F-326FBC1F0F71
+  Functions: 609
+  Symbols:   1839
   CStrings:  0
 
Symbols:
+ __ZN12AppleUSBXHCI12createTDPoolEv
+ __ZN12AppleUSBXHCI12restoreStateEv
+ __ZN12AppleUSBXHCI13portInterruptEPKN15StandardUSBXHCI18StandardUSBXHCITRBE
+ __ZN12AppleUSBXHCI24cacheCapabilityRegistersEv
+ __ZN12AppleUSBXHCI9saveStateEv
+ __ZN16AppleUSBXHCIPort12getPortSpeedEv
+ __ZN22AppleUSBHostController16applyAllTunablesEv
+ __ZNK16AppleUSBHostPort16transportMatchesEP23IOPortTransportStateUSB
+ __ZNK21AppleUSB30XHCIARMPort16transportMatchesEP23IOPortTransportStateUSB
+ __ZNK22AppleUSBHostController17applyTunablesDataEP18IOMemoryDescriptorP6OSData
- __ZN12AppleUSBXHCI14messageClientsEjPvm
- __ZNK16AppleUSBXHCIPort12getPortSpeedEv

```
