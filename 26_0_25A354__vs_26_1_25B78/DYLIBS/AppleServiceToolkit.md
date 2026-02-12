## AppleServiceToolkit

> `/System/Library/PrivateFrameworks/AppleServiceToolkit.framework/Versions/A/AppleServiceToolkit`

```diff

-212.0.0.0.0
-  __TEXT.__text: 0x31aa8
+212.41.1.0.0
+  __TEXT.__text: 0x319f4
   __TEXT.__auth_stubs: 0x550
-  __TEXT.__objc_methlist: 0x37d4
+  __TEXT.__objc_methlist: 0x37bc
   __TEXT.__const: 0x170
-  __TEXT.__cstring: 0x2a23
+  __TEXT.__cstring: 0x2a08
   __TEXT.__oslogstring: 0x2104
   __TEXT.__gcc_except_tab: 0x1408
-  __TEXT.__unwind_info: 0xc78
-  __TEXT.__objc_classname: 0x73b
-  __TEXT.__objc_methname: 0x76d2
-  __TEXT.__objc_methtype: 0x1aa4
-  __TEXT.__objc_stubs: 0x5920
+  __TEXT.__unwind_info: 0xc88
+  __TEXT.__objc_classname: 0x739
+  __TEXT.__objc_methname: 0x767c
+  __TEXT.__objc_methtype: 0x1aa1
+  __TEXT.__objc_stubs: 0x58e0
   __DATA_CONST.__got: 0x330
-  __DATA_CONST.__const: 0x3e8
+  __DATA_CONST.__const: 0x3d0
   __DATA_CONST.__objc_classlist: 0x1f8
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1c08
+  __DATA_CONST.__objc_selrefs: 0x1c00
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x1a8
   __DATA_CONST.__objc_arraydata: 0x110
   __AUTH_CONST.__auth_got: 0x2b8
   __AUTH_CONST.__const: 0xb30
-  __AUTH_CONST.__cfstring: 0x29c0
-  __AUTH_CONST.__objc_const: 0x6250
+  __AUTH_CONST.__cfstring: 0x29a0
+  __AUTH_CONST.__objc_const: 0x6200
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_intobj: 0x210
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x11f8
-  __DATA.__objc_ivar: 0x39c
+  __DATA.__objc_ivar: 0x394
   __DATA.__data: 0x800
   __DATA.__bss: 0x138
   __DATA_DIRTY.__objc_data: 0x1b8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 44332A56-0C4C-372B-B4DD-EA948C41857B
-  Functions: 1256
-  Symbols:   3221
+  UUID: 03EFADDD-4ECC-3BEA-8BE2-E86A2B06170B
+  Functions: 1254
+  Symbols:   3215
   CStrings:  0
 
Symbols:
+ -[ASTRepairSessionProvider dealloc]
+ -[ASTSessionInfo initWithIsGuided:deviceSerialNumber:sessionType:]
+ -[ASTSessionInfo isGuidedSessionType]
+ _objc_msgSend$initWithIsGuided:deviceSerialNumber:sessionType:
+ _objc_msgSend$isGuidedSessionType
- -[ASTRepairSession connection]
- -[ASTRepairSession setConnection:]
- -[ASTSessionInfo _descriptionForQueuedSuiteType:]
- -[ASTSessionInfo initWithQueuedSuiteType:isGuided:deviceSerialNumber:sessionType:]
- -[ASTSessionInfo queuedSuiteType]
- OBJC_IVAR_$_ASTRepairSession._connection
- OBJC_IVAR_$_ASTSessionInfo._queuedSuiteType
- _objc_msgSend$_descriptionForQueuedSuiteType:
- _objc_msgSend$initWithQueuedSuiteType:isGuided:deviceSerialNumber:sessionType:
- _objc_msgSend$isGuided
- _objc_msgSend$queuedSuiteType

```
