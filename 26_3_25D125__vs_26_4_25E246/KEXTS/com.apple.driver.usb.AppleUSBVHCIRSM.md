## com.apple.driver.usb.AppleUSBVHCIRSM

> `com.apple.driver.usb.AppleUSBVHCIRSM`

```diff

-1504.81.1.0.0
+1504.100.61.0.0
   __TEXT.__cstring: 0xb00
   __TEXT.__os_log: 0x195
-  __TEXT_EXEC.__text: 0x2328
+  __TEXT_EXEC.__text: 0x2108
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xc8
   __DATA.__common: 0x60

   __DATA_CONST.__mod_term_func: 0x10
   __DATA_CONST.__const: 0x1010
   __DATA_CONST.__kalloc_type: 0x80
-  UUID: 43F9214E-9DD4-3989-AE79-AB453A3F0E31
+  UUID: 1806DEF6-7184-39C1-A84D-AD3A12609616
   Functions: 60
   Symbols:   516
   CStrings:  0
Symbols:
+ __ZN12AppleUSBVHCI15createPipeGatedEPN22AppleUSBHostController14CreatePipeArgsERP13IOUSBHostPipe
+ __ZN22AppleUSBHostController10createPipeEPKN11StandardUSB18EndpointDescriptorEPKNS0_23ConfigurationDescriptorEP15IOUSBHostDeviceP18IOUSBHostInterface
- __ZN12AppleUSBVHCI15createPipeGatedERN13IOUSBHostPipe22StandardUSBDescriptorsEP15IOUSBHostDeviceP18IOUSBHostInterfaceRPS0_
- __ZN22AppleUSBHostController10createPipeERN13IOUSBHostPipe22StandardUSBDescriptorsEP15IOUSBHostDeviceP18IOUSBHostInterface

```
