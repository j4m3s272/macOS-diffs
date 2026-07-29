## httpd

> `/usr/sbin/httpd`

```diff

-880.0.0.0.0
-  __TEXT.__text: 0x785e8
+884.0.0.0.0
+  __TEXT.__text: 0x7879c
   __TEXT.__auth_stubs: 0x1680
-  __TEXT.__cstring: 0xdcd4
+  __TEXT.__cstring: 0xe00d
   __TEXT.__const: 0x11f0
   __TEXT.__info_plist: 0x236
-  __TEXT.__unwind_info: 0x760
+  __TEXT.__unwind_info: 0x778
   __DATA_CONST.__auth_got: 0xb40
   __DATA_CONST.__got: 0x98
   __DATA_CONST.__auth_ptr: 0x48
   __DATA_CONST.__const: 0x1fb0
-  __DATA.__data: 0x31cc
+  __DATA.__data: 0x31e4
   __DATA.__thread_vars: 0x18
   __DATA.__thread_bss: 0x8
   __DATA.__common: 0x40b0

   - /usr/lib/libpcre2-8.0.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: BA6A2598-BA0C-3D28-B1AE-FB70B23BE763
-  Functions: 1282
-  Symbols:   3811
+  UUID: 204A6C6F-5230-348C-80B7-D65756B59356
+  Functions: 1289
+  Symbols:   3819
   CStrings:  0
 
Symbols:
+ _ap_hack_ap_set_listentcpdeferaccept
+ _ap_hack_ap_set_time_process_request
+ _ap_hack_ap_stat_check
+ _ap_listentcpdeferaccept
+ _ap_set_listentcpdeferaccept
+ _ap_set_time_process_request
+ _ap_stat_check
+ _merge_response_headers
+ _stat_check
- _use_range_x

```
