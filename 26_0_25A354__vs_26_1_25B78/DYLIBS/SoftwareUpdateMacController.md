## SoftwareUpdateMacController

> `/System/Library/PrivateFrameworks/SoftwareUpdateMacController.framework/Versions/A/SoftwareUpdateMacController`

```diff

-238.0.2.0.0
-  __TEXT.__text: 0xaad40
-  __TEXT.__auth_stubs: 0x340
-  __TEXT.__objc_methlist: 0x54bc
-  __TEXT.__const: 0x180
-  __TEXT.__cstring: 0x13daa
-  __TEXT.__oslogstring: 0x118c2
+238.40.2.0.0
+  __TEXT.__text: 0xab2a0
+  __TEXT.__auth_stubs: 0x350
+  __TEXT.__objc_methlist: 0x5534
+  __TEXT.__const: 0x188
+  __TEXT.__cstring: 0x13e76
+  __TEXT.__oslogstring: 0x1192b
   __TEXT.__gcc_except_tab: 0x6c4
-  __TEXT.__unwind_info: 0xe38
-  __TEXT.__objc_classname: 0x56c
-  __TEXT.__objc_methname: 0x12f43
-  __TEXT.__objc_methtype: 0x11bc
-  __TEXT.__objc_stubs: 0xc220
+  __TEXT.__unwind_info: 0xe40
+  __TEXT.__objc_classname: 0x56d
+  __TEXT.__objc_methname: 0x13098
+  __TEXT.__objc_methtype: 0x1219
+  __TEXT.__objc_stubs: 0xc2e0
   __DATA_CONST.__got: 0x590
-  __DATA_CONST.__const: 0x16c0
+  __DATA_CONST.__const: 0x16d0
   __DATA_CONST.__objc_classlist: 0x100
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3938
+  __DATA_CONST.__objc_selrefs: 0x3970
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0xb0
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x1b0
+  __AUTH_CONST.__auth_got: 0x1b8
   __AUTH_CONST.__const: 0x11e0
-  __AUTH_CONST.__cfstring: 0xe460
-  __AUTH_CONST.__objc_const: 0x8cd0
+  __AUTH_CONST.__cfstring: 0xe520
+  __AUTH_CONST.__objc_const: 0x8d88
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x1e0
-  __DATA.__objc_ivar: 0x72c
+  __DATA.__objc_ivar: 0x738
   __DATA.__data: 0x660
   __DATA.__bss: 0x18
   __DATA_DIRTY.__objc_data: 0x820

   - /System/Library/PrivateFrameworks/SoftwareUpdateCoreSupport.framework/Versions/A/SoftwareUpdateCoreSupport
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0EEA0205-7CAA-3B5A-B90B-931579672BBF
-  Functions: 2049
-  Symbols:   5523
+  UUID: 8A426BB6-AB2A-35A5-975E-03AE4B5E8CFC
+  Functions: 2058
+  Symbols:   5544
   CStrings:  0
 
Symbols:
+ -[SUMacController actionDownloadPSUSCompleted:error:]
+ -[SUMacController preSUStagingFinished:]
+ -[SUMacControllerDescriptor assignPreSUStagingOutcome:withError:]
+ -[SUMacControllerDescriptor preSUStagingError]
+ -[SUMacControllerDescriptor preSUStagingOutcome]
+ -[SUMacControllerDescriptor setPreSUStagingError:]
+ -[SUMacControllerDescriptor setPreSUStagingOutcome:]
+ -[SUMacControllerEventInfo preSUStagingOutcome]
+ -[SUMacControllerEventInfo setPreSUStagingOutcome:]
+ GCC_except_table259
+ GCC_except_table303
+ OBJC_IVAR_$_SUMacControllerDescriptor._preSUStagingError
+ OBJC_IVAR_$_SUMacControllerDescriptor._preSUStagingOutcome
+ OBJC_IVAR_$_SUMacControllerEventInfo._preSUStagingOutcome
+ _SUMAC_A_DownloadPSUSCompleted
+ _SUMAC_E_DownloadPSUSCompleted
+ _objc_msgSend$actionDownloadPSUSCompleted:error:
+ _objc_msgSend$assignPreSUStagingOutcome:withError:
+ _objc_msgSend$preSUStagingError
+ _objc_msgSend$preSUStagingOutcome
+ _objc_msgSend$setPreSUStagingError:
+ _objc_msgSend$setPreSUStagingOutcome:
+ _objc_setProperty_atomic
- GCC_except_table19
- GCC_except_table258
- GCC_except_table301

```
