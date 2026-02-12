## com.apple.driver.usb.AppleEmbeddedUSBXHCIPCI

> `com.apple.driver.usb.AppleEmbeddedUSBXHCIPCI`

```diff

-679.60.2.0.0
-  __TEXT.__cstring: 0xfd1
+679.80.5.0.0
+  __TEXT.__cstring: 0xfe1
   __TEXT.__os_log: 0x892
   __TEXT.__const: 0x8
-  __TEXT_EXEC.__text: 0x8854
+  __TEXT_EXEC.__text: 0x8824
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xc8
   __DATA.__common: 0x88

   __DATA_CONST.__got: 0xb8
   __DATA_CONST.__mod_init_func: 0x18
   __DATA_CONST.__mod_term_func: 0x18
-  __DATA_CONST.__const: 0x2760
+  __DATA_CONST.__const: 0x27d0
   __DATA_CONST.__kalloc_type: 0xc0
-  UUID: DD428842-AFE4-3F4B-BF1E-40990A788E85
-  Functions: 120
-  Symbols:   711
+  UUID: 66F9C251-42BC-3753-8A75-F68978F99E2D
+  Functions: 114
+  Symbols:   715
   CStrings:  0
 
Symbols:
+ __ZN12AppleUSBXHCI12createTDPoolEv
+ __ZN12AppleUSBXHCI12restoreStateEv
+ __ZN12AppleUSBXHCI13portInterruptEPKN15StandardUSBXHCI18StandardUSBXHCITRBE
+ __ZN12AppleUSBXHCI24cacheCapabilityRegistersEv
+ __ZN12AppleUSBXHCI9saveStateEv
+ __ZN22AppleUSBHostController16applyAllTunablesEv
+ __ZN22AppleUSBHostController6attachEP9IOService
+ __ZNK22AppleUSBHostController17applyTunablesDataEP18IOMemoryDescriptorP6OSData
- __ZN12AppleUSBXHCI14messageClientsEjPvm

```
