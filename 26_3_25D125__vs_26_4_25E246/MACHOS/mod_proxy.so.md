## mod_proxy.so

> `/usr/libexec/apache2/mod_proxy.so`

```diff

-880.0.0.0.0
-  __TEXT.__text: 0x280d8
-  __TEXT.__auth_stubs: 0x1130
-  __TEXT.__cstring: 0x4ce0
+884.0.0.0.0
+  __TEXT.__text: 0x28168
+  __TEXT.__auth_stubs: 0x1140
+  __TEXT.__cstring: 0x4d42
   __TEXT.__unwind_info: 0x1b8
-  __DATA_CONST.__auth_got: 0x898
+  __DATA_CONST.__auth_got: 0x8a0
   __DATA_CONST.__got: 0x80
   __DATA_CONST.__auth_ptr: 0x8
   __DATA_CONST.__const: 0x560

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcrypto.46.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: E3664BF5-07D9-3864-979A-6DECDB1AD3DC
-  Functions: 194
-  Symbols:   449
+  UUID: E31CCE58-3A9A-310D-803D-9082577157E1
+  Functions: 195
+  Symbols:   450
   CStrings:  0
 
Symbols:
+ _worker_matches
+ register_hooks.aszModRewrite
- register_hooks.aszSucc

```
