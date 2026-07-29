## repairHomePermissions

> `/usr/sbin/repairHomePermissions`

```diff

 152.2.2.0.0
-  __TEXT.__text: 0x1c8
-  __TEXT.__auth_stubs: 0x90
+  __TEXT.__text: 0x1c0
+  __TEXT.__auth_stubs: 0xa0
   __TEXT.__objc_stubs: 0x100
   __TEXT.__gcc_except_tab: 0x2c
   __TEXT.__cstring: 0xf7
   __TEXT.__objc_methname: 0x79
   __TEXT.__unwind_info: 0x60
-  __DATA_CONST.__auth_got: 0x58
+  __DATA_CONST.__auth_got: 0x60
   __DATA_CONST.__got: 0x28
   __DATA_CONST.__cfstring: 0x140
   __DATA_CONST.__objc_imageinfo: 0x8

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: BEB9266C-90D2-39B1-878B-EBCD2364132E
+  UUID: 462F323D-DBBD-3365-A5DF-4B8ABDB55C3F
   Functions: 1
-  Symbols:   19
+  Symbols:   20
   CStrings:  0
 
Symbols:
+ _objc_retain

```
