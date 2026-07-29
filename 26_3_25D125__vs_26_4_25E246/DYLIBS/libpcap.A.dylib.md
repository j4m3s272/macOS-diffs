## libpcap.A.dylib

> `/usr/lib/libpcap.A.dylib`

```diff

-144.0.0.0.0
-  __TEXT.__text: 0x20c80
+146.0.0.0.0
+  __TEXT.__text: 0x20b2c
   __TEXT.__auth_stubs: 0x4f0
-  __TEXT.__const: 0xc320
+  __TEXT.__const: 0xc330
   __TEXT.__cstring: 0x6b9d
-  __TEXT.__unwind_info: 0x530
+  __TEXT.__unwind_info: 0x520
   __DATA_CONST.__got: 0x20
-  __DATA_CONST.__const: 0x14a8
+  __DATA_CONST.__const: 0x14c0
   __AUTH_CONST.__auth_got: 0x278
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x10

   __DATA.__common: 0x8
   __DATA_DIRTY.__bss: 0x545
   - /usr/lib/libSystem.B.dylib
-  UUID: 28150BE2-DF67-31E2-B909-FB09C8FA10D2
-  Functions: 495
-  Symbols:   622
+  UUID: BDD0CE49-762D-3B48-9E8B-8D602389756C
+  Functions: 522
+  Symbols:   637
   CStrings:  0
 
Symbols:
+ pcap__create_buffer.cold.1
+ pcap__create_buffer.cold.2
+ pcap__scan_buffer.cold.1
+ pcap__scan_bytes.cold.1
+ pcap__scan_bytes.cold.2
+ pcap_ensure_buffer_stack.cold.1
+ pcap_ensure_buffer_stack.cold.2
+ pcap_lex.cold.1
+ pcap_lex.cold.2
+ pcap_lex.cold.3
+ pcap_lex.cold.4
+ pcap_lex.cold.5
+ pcap_lex.cold.6
+ pcap_set_column.cold.1
+ pcap_set_lineno.cold.1

```
