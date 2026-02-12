## pam_opendirectory.so.2

> `/usr/lib/pam/pam_opendirectory.so.2`

```diff

-217.0.1.0.0
-  __TEXT.__text: 0x204c
-  __TEXT.__auth_stubs: 0x340
+217.40.3.0.0
+  __TEXT.__text: 0x2070
+  __TEXT.__auth_stubs: 0x360
   __TEXT.__objc_stubs: 0x100
+  __TEXT.__init_offsets: 0x4
   __TEXT.__cstring: 0xb11
   __TEXT.__const: 0x4e
   __TEXT.__objc_methname: 0x77
   __TEXT.__unwind_info: 0xa8
-  __DATA_CONST.__auth_got: 0x1a8
+  __DATA_CONST.__auth_got: 0x1b8
   __DATA_CONST.__got: 0x68
   __DATA_CONST.__cfstring: 0x120
   __DATA_CONST.__objc_imageinfo: 0x8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpam.2.dylib
-  UUID: EB206935-DC00-3F0C-B04B-000D13E925CA
-  Functions: 22
-  Symbols:   107
+  UUID: E1EBAE18-1771-376A-B08F-A9A5F1235989
+  Functions: 24
+  Symbols:   111
   CStrings:  0
 
Symbols:
+ __pam_fork_child_handler
+ __pam_init_fork_detection
+ _os_trace_set_mode
+ _pthread_atfork

```
