## com.apple.DriverKit-AppleBCMWLAN

> `/System/Library/DriverExtensions/com.apple.DriverKit-AppleBCMWLAN.dext/com.apple.DriverKit-AppleBCMWLAN`

```diff

-1531.1.0.0.0
-  __TEXT.__text: 0x2b3c18
+1533.4.0.0.0
+  __TEXT.__text: 0x2b3a94
   __TEXT.__auth_stubs: 0x2560
   __TEXT.__init_offsets: 0x1c0
-  __TEXT.__cstring: 0x7ffaf
+  __TEXT.__cstring: 0x7ff0c
   __TEXT.__const: 0x3d160
-  __TEXT.__unwind_info: 0x5ec8
+  __TEXT.__unwind_info: 0x5ed0
   __TEXT.__eh_frame: 0x38
   __TEXT.__oslogstring: 0x1e8e
   __DATA_CONST.__auth_got: 0x12b0
   __DATA_CONST.__got: 0x108
-  __DATA_CONST.__const: 0x20c80
+  __DATA_CONST.__const: 0x20ce0
   __DATA_CONST.__osclassinfo: 0x390
   __DATA.__data: 0x388
   __DATA.__bss: 0x960

   - /System/DriverKit/System/Library/PrivateFrameworks/IOFileValidation.framework/IOFileValidation
   - /System/DriverKit/System/Library/PrivateFrameworks/OLYHALDriverKit.framework/OLYHALDriverKit
   - /System/DriverKit/usr/lib/libc++.dylib
-  UUID: A97E73DB-90B4-3827-B166-4AECB9972AD5
-  Functions: 13160
-  Symbols:   16389
+  UUID: 674BD0F4-25A0-350D-A0FD-F1AC2A211058
+  Functions: 13164
+  Symbols:   16394
   CStrings:  0
 
Symbols:
+ _ZN16AppleBCMWLANCore30parseAMPDUStatsGlobalContainerEP6OSData.cold.17
+ _ZN28AppleBCMWLANKeepAliveOffload24setTCPAliveOffloadConfigEhP34IOUserNetworkKeepAliveOffloadFrameP10ether_addrS3_.cold.7
+ _ZN28AppleBCMWLANKeepAliveOffload24setTCPAliveOffloadConfigEhP34IOUserNetworkKeepAliveOffloadFrameP10ether_addrS3_.cold.8
+ __ZN16AppleBCMWLANCore10is4387C3UpEv
+ __ZN17IOUserNetworkWLAN21restoreMulticastStateEv
+ __ZThn64_N17IOUserNetworkWLAN21restoreMulticastStateEv
+ ___ZN16AppleBCMWLANCore18SetPowerState_ImplEj_block_invoke.2255
+ ___ZN16AppleBCMWLANCore18SetPowerState_ImplEj_block_invoke.2255.cold.1
+ __block_descriptor_tmp.124
+ __block_descriptor_tmp.1955
+ __block_descriptor_tmp.2253
+ __block_descriptor_tmp.2257
+ __block_descriptor_tmp.2275
+ __block_descriptor_tmp.2310
+ __block_descriptor_tmp.2642
+ __block_descriptor_tmp.2679
+ __block_descriptor_tmp.3151
+ __block_descriptor_tmp.3228
+ __block_descriptor_tmp.3245
+ __block_descriptor_tmp.3248
+ __block_descriptor_tmp.3254
+ __block_descriptor_tmp.3292
+ __block_literal_global.2277
+ __block_literal_global.2312
- __ZN16AppleBCMWLANCore8is4388UpEv
- ___ZN16AppleBCMWLANCore18SetPowerState_ImplEj_block_invoke.2253
- ___ZN16AppleBCMWLANCore18SetPowerState_ImplEj_block_invoke.2253.cold.1
- __block_descriptor_tmp.126
- __block_descriptor_tmp.1953
- __block_descriptor_tmp.2251
- __block_descriptor_tmp.2255
- __block_descriptor_tmp.2273
- __block_descriptor_tmp.2308
- __block_descriptor_tmp.2640
- __block_descriptor_tmp.2677
- __block_descriptor_tmp.3149
- __block_descriptor_tmp.3226
- __block_descriptor_tmp.3241
- __block_descriptor_tmp.3246
- __block_descriptor_tmp.3252
- __block_descriptor_tmp.3290
- __block_literal_global.2275
- __block_literal_global.2310

```
