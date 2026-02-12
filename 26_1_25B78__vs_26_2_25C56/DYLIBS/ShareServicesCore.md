## ShareServicesCore

> `/System/Library/PrivateFrameworks/ShareServicesCore.framework/Versions/A/ShareServicesCore`

```diff

-811.0.106.0.0
-  __TEXT.__text: 0x11be4
+821.0.120.0.0
+  __TEXT.__text: 0x11c24
   __TEXT.__auth_stubs: 0x580
   __TEXT.__objc_methlist: 0x11fc
   __TEXT.__const: 0x70
   __TEXT.__gcc_except_tab: 0x4d4
-  __TEXT.__cstring: 0x1abb
+  __TEXT.__cstring: 0x1ae3
   __TEXT.__oslogstring: 0x613
   __TEXT.__unwind_info: 0x4d8
   __TEXT.__objc_classname: 0x2b1
-  __TEXT.__objc_methname: 0x4075
-  __TEXT.__objc_methtype: 0xaf0
-  __TEXT.__objc_stubs: 0x3380
+  __TEXT.__objc_methname: 0x40c6
+  __TEXT.__objc_methtype: 0xb04
+  __TEXT.__objc_stubs: 0x33a0
   __DATA_CONST.__got: 0x348
   __DATA_CONST.__const: 0x100
   __DATA_CONST.__objc_classlist: 0x88
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1028
+  __DATA_CONST.__objc_selrefs: 0x1038
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x70
   __DATA_CONST.__objc_arraydata: 0x20
   __AUTH_CONST.__auth_got: 0x2d0
   __AUTH_CONST.__const: 0x9f0
-  __AUTH_CONST.__cfstring: 0xd80
+  __AUTH_CONST.__cfstring: 0xda0
   __AUTH_CONST.__objc_const: 0x1f88
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x60

   - /System/Library/PrivateFrameworks/Sharing.framework/Versions/A/Sharing
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0C16ECE0-AC81-3E8C-8EBD-C738BEB0D419
+  UUID: 81BCAD83-6C6C-3C71-A4ED-7635AF4E14BC
   Functions: 401
-  Symbols:   1366
+  Symbols:   1367
   CStrings:  0
 
Symbols:
+ -[SBLShareKitManager sharingServicePicker:sharingServicesForItems:mask:proposedSharingServices:]
+ __80-[SBLAssetsShareKitManager sharingService:shouldPrepareItems:completionHandler:]_block_invoke.656
+ __96-[SBLShareKitManager sharingServicePicker:sharingServicesForItems:mask:proposedSharingServices:]_block_invoke.284
+ __Block_byref_object_copy_.424
+ __Block_byref_object_dispose_.425
+ ___96-[SBLShareKitManager sharingServicePicker:sharingServicesForItems:mask:proposedSharingServices:]_block_invoke
+ ___96-[SBLShareKitManager sharingServicePicker:sharingServicesForItems:mask:proposedSharingServices:]_block_invoke_2
+ __block_literal_global.292
+ __block_literal_global.413
+ __block_literal_global.703
+ _objc_msgSend$audioOptions
+ _objc_msgSend$initWithConfiguration:videoOptions:audioOptions:builder:
+ _objc_msgSend$requestExportWithDestinationURL:configuration:progressHandler:completionHandler:
- -[SBLShareKitManager sharingServicePicker:sharingServicesForItems:proposedSharingServices:]
- __80-[SBLAssetsShareKitManager sharingService:shouldPrepareItems:completionHandler:]_block_invoke.651
- __91-[SBLShareKitManager sharingServicePicker:sharingServicesForItems:proposedSharingServices:]_block_invoke.281
- __Block_byref_object_copy_.419
- __Block_byref_object_dispose_.420
- ___91-[SBLShareKitManager sharingServicePicker:sharingServicesForItems:proposedSharingServices:]_block_invoke
- ___91-[SBLShareKitManager sharingServicePicker:sharingServicesForItems:proposedSharingServices:]_block_invoke_2
- __block_literal_global.289
- __block_literal_global.408
- __block_literal_global.698
- _objc_msgSend$initWithConfiguration:videoOptions:builder:
- _objc_msgSend$requestExportWithDestinationURL:configuration:initialSongResource:progressHandler:completionHandler:

```
