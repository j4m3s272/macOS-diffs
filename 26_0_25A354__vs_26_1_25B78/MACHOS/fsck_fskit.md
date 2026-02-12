## fsck_fskit

> `/sbin/fsck_fskit`

```diff

-751.0.0.0.0
-  __TEXT.__text: 0x2228
-  __TEXT.__auth_stubs: 0x1f0
+751.40.1.0.1
+  __TEXT.__text: 0x2284
+  __TEXT.__auth_stubs: 0x240
   __TEXT.__objc_stubs: 0x660
   __TEXT.__const: 0x20
-  __TEXT.__gcc_except_tab: 0x23c
-  __TEXT.__cstring: 0x580
+  __TEXT.__gcc_except_tab: 0x248
+  __TEXT.__cstring: 0x589
   __TEXT.__oslogstring: 0xc
   __TEXT.__objc_methname: 0x4e6
   __TEXT.__unwind_info: 0xb0
-  __DATA_CONST.__auth_got: 0x108
+  __DATA_CONST.__auth_got: 0x130
   __DATA_CONST.__got: 0xb8
   __DATA_CONST.__const: 0x220
   __DATA_CONST.__cfstring: 0x220

   - /System/Library/PrivateFrameworks/LiveFS.framework/Versions/A/LiveFS
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2267CC88-AE75-3B5E-AA5F-D00B9B4C5D20
+  UUID: 7D473D16-2D94-3639-91DD-74165A624F25
   Functions: 34
-  Symbols:   60
+  Symbols:   65
   CStrings:  0
 
Symbols:
+ ___error
+ _getenv
+ _getuid
+ _setreuid
+ _strtoul

```
