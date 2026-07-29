## mod_http2.so

> `/usr/libexec/apache2/mod_http2.so`

```diff

-880.0.0.0.0
-  __TEXT.__text: 0x59178
-  __TEXT.__auth_stubs: 0x1050
-  __TEXT.__cstring: 0x78fe
+884.0.0.0.0
+  __TEXT.__text: 0x5a518
+  __TEXT.__auth_stubs: 0x10a0
+  __TEXT.__cstring: 0x7cb4
   __TEXT.__const: 0x450
-  __TEXT.__unwind_info: 0x3b0
-  __DATA_CONST.__auth_got: 0x828
+  __TEXT.__unwind_info: 0x3c0
+  __DATA_CONST.__auth_got: 0x850
   __DATA_CONST.__got: 0xb0
   __DATA_CONST.__auth_ptr: 0x30
-  __DATA_CONST.__const: 0x508
-  __DATA.__data: 0x1070
+  __DATA_CONST.__const: 0x558
+  __DATA.__data: 0x1078
   __DATA.__bss: 0x144
   __DATA.__common: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcrypto.46.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: ED029C2D-E797-34DF-B757-7A455994FC98
-  Functions: 535
-  Symbols:   860
+  UUID: 843E711C-7CB2-3825-A129-478F8C6B94BC
+  Functions: 544
+  Symbols:   874
   CStrings:  0
 
Symbols:
+ _apr_table_set
+ _h2_conf_set_max_hd_block_len
+ _h2_conf_set_max_stream_errors
+ _h2_mplx_c1_all_streams_send_win_exhausted
+ _h2_send_flow_blocked
+ _h2_session_ev_bad_client
+ _m_stream_send_win_exh
+ _mpm_can_waitio
+ _nghttp2_option_set_max_send_header_block_length
+ _nghttp2_session_callbacks_set_on_frame_not_send_callback
+ _nghttp2_session_get_remote_window_size
+ _nghttp2_session_get_stream_remote_window_size
+ _nghttp2_session_set_local_window_size
+ _on_frame_not_send_cb
- _nghttp2_submit_window_update

```
