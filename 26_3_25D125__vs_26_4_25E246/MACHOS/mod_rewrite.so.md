## mod_rewrite.so

> `/usr/libexec/apache2/mod_rewrite.so`

```diff

-880.0.0.0.0
-  __TEXT.__text: 0xe9d0
-  __TEXT.__auth_stubs: 0x920
-  __TEXT.__cstring: 0x1f3c
+884.0.0.0.0
+  __TEXT.__text: 0xefe8
+  __TEXT.__auth_stubs: 0x930
+  __TEXT.__cstring: 0x1f9d
   __TEXT.__const: 0x211
-  __TEXT.__unwind_info: 0xf8
-  __DATA_CONST.__auth_got: 0x490
+  __TEXT.__unwind_info: 0xf0
+  __DATA_CONST.__auth_got: 0x498
   __DATA_CONST.__got: 0x20
   __DATA_CONST.__const: 0x128
   __DATA.__data: 0x80

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcrypto.46.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: D0A99197-CD2B-3158-BE65-85D52D549C25
-  Functions: 71
-  Symbols:   232
+  UUID: C838EACF-3DCC-34E2-91D1-56EE13AA7726
+  Functions: 72
+  Symbols:   233
   CStrings:  0
 
Symbols:
+ _ap_stat_check
+ _memchr
+ register_hooks.aszModProxy
- _ap_strcasestr
- register_hooks.aszPre

```
