## CallKit

> `/System/Library/Frameworks/CallKit.framework/Versions/A/CallKit`

```diff

-1367.100.1.0.0
-  __TEXT.__text: 0x6f66c
-  __TEXT.__auth_stubs: 0x720
-  __TEXT.__objc_methlist: 0x8eac
-  __TEXT.__const: 0x120
-  __TEXT.__cstring: 0x619e
-  __TEXT.__oslogstring: 0x343a
+1367.200.51.1.4
+  __TEXT.__text: 0x6f840
+  __TEXT.__auth_stubs: 0x740
+  __TEXT.__objc_methlist: 0x8ec4
+  __TEXT.__const: 0x130
+  __TEXT.__cstring: 0x61f3
+  __TEXT.__oslogstring: 0x346c
   __TEXT.__gcc_except_tab: 0x6f4
-  __TEXT.__unwind_info: 0x1c00
+  __TEXT.__unwind_info: 0x1c18
   __TEXT.__objc_classname: 0x1456
-  __TEXT.__objc_methname: 0x116fc
-  __TEXT.__objc_methtype: 0x3d4f
-  __TEXT.__objc_stubs: 0xa7a0
+  __TEXT.__objc_methname: 0x117ec
+  __TEXT.__objc_methtype: 0x3d75
+  __TEXT.__objc_stubs: 0xa800
   __DATA_CONST.__got: 0x4a8
   __DATA_CONST.__const: 0x1d8
   __DATA_CONST.__objc_classlist: 0x3e8
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x1f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3340
+  __DATA_CONST.__objc_selrefs: 0x3360
   __DATA_CONST.__objc_protorefs: 0xb8
   __DATA_CONST.__objc_superrefs: 0x368
   __DATA_CONST.__objc_arraydata: 0x18
-  __AUTH_CONST.__auth_got: 0x3a0
+  __AUTH_CONST.__auth_got: 0x3b0
   __AUTH_CONST.__const: 0x11a0
-  __AUTH_CONST.__cfstring: 0x40e0
-  __AUTH_CONST.__objc_const: 0xe990
+  __AUTH_CONST.__cfstring: 0x4140
+  __AUTH_CONST.__objc_const: 0xe9a0
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH.__objc_data: 0x12c0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 049A1851-B1CF-3488-884E-EDD5DB27A899
-  Functions: 3171
-  Symbols:   7011
+  UUID: E003B1E4-D90E-3D89-9AEF-AD99656692EC
+  Functions: 3173
+  Symbols:   7018
   CStrings:  0
 
Symbols:
+ -[CXCallUpdate setShouldSilentlyRegisterIMAVCall:]
+ -[CXCallUpdate shouldSilentlyRegisterIMAVCall]
+ -[CXSetScreeningCallAction initWithCallUUID:screeningMode:]
+ -[CXSetScreeningCallAction screeningMode]
+ OBJC_IVAR_$_CXCallUpdate._shouldSilentlyRegisterIMAVCall
+ OBJC_IVAR_$_CXSetScreeningCallAction._screeningMode
+ __os_signpost_emit_with_name_impl
+ _objc_msgSend$screeningMode
+ _objc_msgSend$setShouldSilentlyRegisterIMAVCall:
+ _objc_msgSend$shouldSilentlyRegisterIMAVCall
+ _os_signpost_enabled
- -[CXSetScreeningCallAction receptionist]
- -[CXSetScreeningCallAction setReceptionist:]
- OBJC_IVAR_$_CXSetScreeningCallAction._receptionist
- OBJC_IVAR_$_CXSetScreeningCallAction._screening

```
