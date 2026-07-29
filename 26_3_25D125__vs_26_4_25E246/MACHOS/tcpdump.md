## tcpdump

> `/usr/sbin/tcpdump`

```diff

-156.0.0.0.0
-  __TEXT.__text: 0x98f18
-  __TEXT.__auth_stubs: 0xcf0
-  __TEXT.__const: 0xc89
-  __TEXT.__cstring: 0x37ed8
+158.0.0.0.0
+  __TEXT.__text: 0x98290
+  __TEXT.__auth_stubs: 0xcd0
+  __TEXT.__const: 0xc39
+  __TEXT.__cstring: 0x37f12
   __TEXT.__oslogstring: 0xa8
-  __TEXT.__unwind_info: 0xaa0
-  __DATA_CONST.__auth_got: 0x678
+  __TEXT.__unwind_info: 0xae0
+  __DATA_CONST.__auth_got: 0x668
   __DATA_CONST.__got: 0x40
-  __DATA_CONST.__const: 0x22928
+  __DATA_CONST.__const: 0x22910
   __DATA.__data: 0x3890
   __DATA.__bss: 0x161b29
   __DATA.__common: 0x458

   - /usr/lib/libcrypto.46.dylib
   - /usr/lib/libpcap.A.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: 4E153418-9CA2-3308-81A1-65A0C6B0194E
-  Functions: 881
-  Symbols:   2286
+  UUID: 2AA504F0-9921-3C19-9660-5ADA035147D4
+  Functions: 907
+  Symbols:   2284
   CStrings:  0
 
Symbols:
+ compress_savefile.cold.1
- _getpid
- _kill
- _str_kev_net_nd6

```
