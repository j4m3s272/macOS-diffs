## libcoretls.dylib

> `/usr/lib/libcoretls.dylib`

```diff

-186.0.0.0.0
-  __TEXT.__text: 0x11f10
-  __TEXT.__auth_stubs: 0x710
+187.80.1.0.0
+  __TEXT.__text: 0x12090
+  __TEXT.__auth_stubs: 0x730
   __TEXT.__const: 0x2f0
-  __TEXT.__cstring: 0x3e08
+  __TEXT.__cstring: 0x3e3a
   __TEXT.__dlopen_cstrs: 0x58
-  __TEXT.__unwind_info: 0x3f8
+  __TEXT.__unwind_info: 0x408
   __DATA_CONST.__got: 0x20
-  __DATA_CONST.__const: 0x8f0
-  __AUTH_CONST.__auth_got: 0x388
+  __DATA_CONST.__const: 0x910
+  __AUTH_CONST.__auth_got: 0x398
   __AUTH_CONST.__auth_ptr: 0x18
   __AUTH_CONST.__const: 0x4a8
   __AUTH_CONST.__cfstring: 0x20

   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
-  UUID: 0887208D-B8FA-3119-925C-250E7B9FD446
-  Functions: 363
-  Symbols:   530
+  UUID: 81475C9C-FFE8-3187-BF0F-BFD411A6B5DF
+  Functions: 367
+  Symbols:   537
   CStrings:  0
 
Symbols:
+ ___strncpy_chk
+ ___tls_metric_calling_library_block_invoke
+ __block_descriptor_tmp.307
+ __block_descriptor_tmp.309
+ __block_descriptor_tmp.43
+ __block_descriptor_tmp.50
+ _soft_analytics_send_event_lazy
+ _strnlen
+ _tls_handshake_create_for_caller
+ _tls_metric_calling_library
+ soft_analytics_send_event_lazy.cold.1
- __block_descriptor_tmp.303
- __block_descriptor_tmp.305
- __block_descriptor_tmp.46
- tls_metric_insecure_dh_param.cold.2

```
