## ScreenSharing

> `/System/Library/PrivateFrameworks/ScreenSharing.framework/Versions/A/ScreenSharing`

```diff

-737.400.0.0.0
-  __TEXT.__text: 0x122398
+754.4.0.0.0
+  __TEXT.__text: 0x1232a0
   __TEXT.__auth_stubs: 0x2960
-  __TEXT.__objc_methlist: 0xe5a0
-  __TEXT.__cstring: 0x2ae70
+  __TEXT.__objc_methlist: 0xe5d8
+  __TEXT.__cstring: 0x2b1dc
   __TEXT.__const: 0x3430
-  __TEXT.__oslogstring: 0x15f53
+  __TEXT.__oslogstring: 0x16188
   __TEXT.__gcc_except_tab: 0xf1c
   __TEXT.__ustring: 0x166
-  __TEXT.__unwind_info: 0x2988
+  __TEXT.__unwind_info: 0x29b0
   __TEXT.__objc_classname: 0xec8
-  __TEXT.__objc_methname: 0x25d05
-  __TEXT.__objc_methtype: 0x5f54
-  __TEXT.__objc_stubs: 0x1ab00
-  __DATA_CONST.__got: 0xc08
+  __TEXT.__objc_methname: 0x25e95
+  __TEXT.__objc_methtype: 0x5fab
+  __TEXT.__objc_stubs: 0x1ac40
+  __DATA_CONST.__got: 0xc20
   __DATA_CONST.__const: 0x5b0
   __DATA_CONST.__objc_classlist: 0x330
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x1c8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8978
+  __DATA_CONST.__objc_selrefs: 0x89d0
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x308
   __DATA_CONST.__objc_arraydata: 0x3b8
   __AUTH_CONST.__auth_got: 0x14c0
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x1560
+  __AUTH_CONST.__const: 0x15a0
   __AUTH_CONST.__cfstring: 0x7b40
-  __AUTH_CONST.__objc_const: 0x128c8
+  __AUTH_CONST.__objc_const: 0x12900
   __AUTH_CONST.__objc_intobj: 0xf0
   __AUTH_CONST.__objc_arrayobj: 0xc0
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH.__objc_data: 0x1f90
   __AUTH.__data: 0x18
-  __DATA.__objc_ivar: 0x107c
+  __DATA.__objc_ivar: 0x1080
   __DATA.__data: 0x1830
-  __DATA.__bss: 0x7cc
+  __DATA.__bss: 0x7dc
   __DATA.__common: 0x1
   __DATA_DIRTY.__objc_data: 0x50
   __DATA_DIRTY.__bss: 0x8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 31176CCC-E796-3D3C-9586-3A0757A622E6
-  Functions: 5488
-  Symbols:   12564
+  UUID: 1E9C53B5-D228-320D-AB90-0BF693F694B8
+  Functions: 5507
+  Symbols:   12601
   CStrings:  0
 
Symbols:
+ -[SSSessionView addDestinationToIDSFirewallsIfNecessary:]
+ -[SSSessionView idsFirewallDestination]
+ -[SSSessionView removeDestinationFromIDSFirewallsIfNecessary]
+ -[SSSessionView setIdsFirewallDestination:]
+ AddEntryToFirewall.cold.1
+ GCC_except_table388
+ GCC_except_table406
+ GCC_except_table410
+ GCC_except_table429
+ GetSafeviewFirewall.cold.1
+ GetSafeviewFirewall.firewall
+ GetSafeviewFirewall.onceToken
+ GetScreenSharingFirewall.cold.1
+ GetScreenSharingFirewall.firewall
+ GetScreenSharingFirewall.onceToken
+ OBJC_IVAR_$_SSSessionView._idsFirewallDestination
+ RemoveEntryFromFirewall.cold.1
+ _AddEntryToFirewall
+ _AddEntryToIDSFirewalls
+ _GetSafeviewFirewall
+ _GetScreenSharingFirewall
+ _OBJC_CLASS_$_IDSFirewall
+ _OBJC_CLASS_$_IDSFirewallEntry
+ _OBJC_CLASS_$_IDSURI
+ _RemoveEntryFromFirewall
+ _RemoveEntryFromIDSFirewalls
+ __24-[SSSessionView connect]_block_invoke.1493
+ __24-[SSSessionView connect]_block_invoke.1503
+ __51-[SSSessionView dismissNotificationOverlayIfNeeded]_block_invoke.1883
+ __AddEntryToFirewall_block_invoke.cold.1
+ __LSCreateDeviceTypeIdentifierWithModelCode
+ __RemoveEntryFromFirewall_block_invoke.cold.1
+ ___AddEntryToFirewall_block_invoke
+ ___GetSafeviewFirewall_block_invoke
+ ___GetScreenSharingFirewall_block_invoke
+ ___RemoveEntryFromFirewall_block_invoke
+ __block_literal_global.1496
+ __block_literal_global.7
+ _objc_msgSend$URIWithPrefixedURI:
+ _objc_msgSend$addDestinationToIDSFirewallsIfNecessary:
+ _objc_msgSend$donateEntries:withCompletion:
+ _objc_msgSend$idsFirewallDestination
+ _objc_msgSend$initWithService:queue:
+ _objc_msgSend$initWithURI:
+ _objc_msgSend$removeDestinationFromIDSFirewallsIfNecessary
+ _objc_msgSend$removeDonatedEntries:withCompletion:
+ _objc_msgSend$setIdsFirewallDestination:
+ _objc_msgSend$tokenFreeURI
- CreateComputerModelDisplayName._LSCreateDeviceTypeIdentifierWithModelCode
- CreateComputerModelDisplayName._functionIsSet
- CreateComputerModelDisplayName.cold.2
- CreateComputerModelDisplayName.lock
- GCC_except_table386
- GCC_except_table404
- GCC_except_table408
- GCC_except_table427
- __24-[SSSessionView connect]_block_invoke.1490
- __24-[SSSessionView connect]_block_invoke.1500
- __51-[SSSessionView dismissNotificationOverlayIfNeeded]_block_invoke.1880
- __block_literal_global.1493
- _dlerror

```
