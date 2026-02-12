## libboringssl.dylib

> `/usr/lib/libboringssl.dylib`

```diff

-532.0.13.0.0
-  __TEXT.__text: 0xa1a38
-  __TEXT.__auth_stubs: 0x1c80
+532.40.3.0.0
+  __TEXT.__text: 0xa2498
+  __TEXT.__auth_stubs: 0x1c90
   __TEXT.__objc_methlist: 0x1dc
-  __TEXT.__cstring: 0x12075
+  __TEXT.__cstring: 0x1216e
   __TEXT.__const: 0xfed8
-  __TEXT.__oslogstring: 0x5b90
-  __TEXT.__gcc_except_tab: 0x2940
-  __TEXT.__unwind_info: 0x23d8
+  __TEXT.__oslogstring: 0x5d43
+  __TEXT.__gcc_except_tab: 0x2908
+  __TEXT.__unwind_info: 0x23f0
   __TEXT.__eh_frame: 0x130
-  __TEXT.__objc_classname: 0x240
-  __TEXT.__objc_methname: 0xe83
+  __TEXT.__objc_classname: 0x241
+  __TEXT.__objc_methname: 0xecf
   __TEXT.__objc_methtype: 0x62b
   __TEXT.__objc_stubs: 0xa0
   __DATA_CONST.__got: 0xd0
-  __DATA_CONST.__const: 0xb068
+  __DATA_CONST.__const: 0xb088
   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0xe0
   __DATA_CONST.__objc_superrefs: 0x20
-  __AUTH_CONST.__auth_got: 0xe58
+  __AUTH_CONST.__auth_got: 0xe60
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x2268
+  __AUTH_CONST.__const: 0x2278
   __AUTH_CONST.__cfstring: 0xc0
-  __AUTH_CONST.__objc_const: 0x2148
+  __AUTH_CONST.__objc_const: 0x21a8
   __AUTH.__objc_data: 0x140
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x2fc
-  __DATA.__data: 0xd00
-  __DATA.__bss: 0x540
+  __DATA.__objc_ivar: 0x308
+  __DATA.__data: 0xd08
+  __DATA.__bss: 0x548
   __DATA_DIRTY.__objc_data: 0x140
   __DATA_DIRTY.__data: 0x210
   __DATA_DIRTY.__bss: 0xca8

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: FC3A755F-2996-30D2-A387-22794A86F895
-  Functions: 3152
-  Symbols:   4644
+  UUID: 6D01FE0C-FD6E-3CCA-B625-FEC25021FC88
+  Functions: 3158
+  Symbols:   4658
   CStrings:  0
 
Symbols:
+ GCC_except_table52
+ OBJC_IVAR_$_boringssl_concrete_nw_protocol_boringssl.output_batched_bytes_written
+ OBJC_IVAR_$_boringssl_concrete_nw_protocol_boringssl.output_batching_frame
+ OBJC_IVAR_$_boringssl_concrete_nw_protocol_boringssl.output_pending_length
+ OBJC_IVAR_$_boringssl_concrete_nw_protocol_boringssl.pqtls_fallback_initiated
+ ___block_descriptor_32_e8_v12?0I8l
+ ___nw_boringssl_batching_register_batching_size_updates_block_invoke
+ ___nw_boringssl_batching_register_batching_size_updates_block_invoke_2
+ ___nw_protocol_boringssl_initiate_pqtls_fallback_block_invoke
+ __block_literal_global.134
+ __block_literal_global.149
+ __block_literal_global.157
+ __block_literal_global.160
+ __nw_protocol_boringssl_begin_connection_block_invoke.153
+ __nw_protocol_boringssl_cleanup_block_invoke.163
+ __nw_protocol_boringssl_get_input_frames_block_invoke.143
+ __nw_protocol_boringssl_get_input_frames_block_invoke.143.cold.1
+ __nw_protocol_boringssl_get_input_frames_block_invoke.143.cold.2
+ __nw_protocol_boringssl_get_input_frames_block_invoke.143.cold.3
+ __nw_protocol_boringssl_get_input_frames_block_invoke.143.cold.4
+ __nw_protocol_boringssl_get_input_frames_block_invoke.143.cold.5
+ __nw_protocol_boringssl_identifier_block_invoke.cold.1
+ __nw_protocol_boringssl_write_frames_block_invoke.138
+ __nw_protocol_boringssl_write_frames_block_invoke.138.cold.1
+ _network_config_register_boringssl_batching_size_updates
+ _nw_batching_finaltxt_size
+ _nw_batching_plaintxt_size
+ _nw_protocol_boringssl_allocate_batching_frame
+ _nw_protocol_boringssl_flush_batching_frame
+ nw_boringssl_batching_register_batching_size_updates.onceToken
+ nw_protocol_boringssl_allocate_batching_frame.cold.1
+ nw_protocol_boringssl_allocate_batching_frame.cold.2
+ nw_protocol_boringssl_allocate_batching_frame.cold.3
+ nw_protocol_boringssl_allocate_batching_frame.cold.4
+ nw_protocol_boringssl_allocate_batching_frame.cold.5
+ nw_protocol_boringssl_allocate_batching_frame.cold.6
+ nw_protocol_boringssl_disconnected.cold.2
+ nw_protocol_boringssl_error.cold.7
+ nw_protocol_boringssl_flush_batching_frame.cold.1
+ nw_protocol_boringssl_flush_batching_frame.cold.2
+ nw_protocol_boringssl_flush_batching_frame.cold.3
+ nw_protocol_boringssl_flush_batching_frame.cold.4
+ nw_protocol_boringssl_get_output_frames.cold.8
+ nw_protocol_boringssl_input_finished.cold.4
- GCC_except_table89
- OBJC_IVAR_$_boringssl_concrete_nw_protocol_boringssl.received_disconnected
- _OUTLINED_FUNCTION_45
- _OUTLINED_FUNCTION_46
- ___block_descriptor_40_e8_32r_e31_B16?0"NSObject<OS_nw_frame>"8l
- ___nw_protocol_boringssl_write_bytes_block_invoke
- __block_literal_global.130
- __block_literal_global.143
- __nw_protocol_boringssl_begin_connection_block_invoke.147
- __nw_protocol_boringssl_cleanup_block_invoke.154
- __nw_protocol_boringssl_get_input_frames_block_invoke.137
- __nw_protocol_boringssl_get_input_frames_block_invoke.137.cold.1
- __nw_protocol_boringssl_get_input_frames_block_invoke.137.cold.2
- __nw_protocol_boringssl_get_input_frames_block_invoke.137.cold.3
- __nw_protocol_boringssl_get_input_frames_block_invoke.137.cold.4
- __nw_protocol_boringssl_get_input_frames_block_invoke.137.cold.5
- __nw_protocol_boringssl_write_frames_block_invoke.133
- __nw_protocol_boringssl_write_frames_block_invoke.133.cold.1
- nw_protocol_boringssl_write_bytes.cold.10
- nw_protocol_boringssl_write_bytes.cold.11
- nw_protocol_boringssl_write_bytes.cold.12
- nw_protocol_boringssl_write_bytes.cold.13
- nw_protocol_boringssl_write_bytes.cold.14
- nw_protocol_boringssl_write_bytes.cold.5
- nw_protocol_boringssl_write_bytes.cold.6
- nw_protocol_boringssl_write_bytes.cold.7
- nw_protocol_boringssl_write_bytes.cold.8
- nw_protocol_boringssl_write_bytes.cold.9

```
