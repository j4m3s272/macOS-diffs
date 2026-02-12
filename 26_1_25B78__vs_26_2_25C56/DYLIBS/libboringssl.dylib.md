## libboringssl.dylib

> `/usr/lib/libboringssl.dylib`

```diff

-532.40.3.0.0
-  __TEXT.__text: 0xa2498
-  __TEXT.__auth_stubs: 0x1c90
+532.60.5.0.0
+  __TEXT.__text: 0xa2ee4
+  __TEXT.__auth_stubs: 0x1ca0
   __TEXT.__objc_methlist: 0x1dc
-  __TEXT.__cstring: 0x1216e
-  __TEXT.__const: 0xfed8
+  __TEXT.__cstring: 0x121dd
+  __TEXT.__const: 0xfff8
   __TEXT.__oslogstring: 0x5d43
-  __TEXT.__gcc_except_tab: 0x2908
-  __TEXT.__unwind_info: 0x23f0
+  __TEXT.__gcc_except_tab: 0x2948
+  __TEXT.__unwind_info: 0x2420
   __TEXT.__eh_frame: 0x130
   __TEXT.__objc_classname: 0x241
   __TEXT.__objc_methname: 0xecf

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0xe0
   __DATA_CONST.__objc_superrefs: 0x20
-  __AUTH_CONST.__auth_got: 0xe60
+  __AUTH_CONST.__auth_got: 0xe68
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x2278
   __AUTH_CONST.__cfstring: 0xc0

   __AUTH.__objc_data: 0x140
   __AUTH.__data: 0x28
   __DATA.__objc_ivar: 0x308
-  __DATA.__data: 0xd08
+  __DATA.__data: 0xd10
   __DATA.__bss: 0x548
   __DATA_DIRTY.__objc_data: 0x140
   __DATA_DIRTY.__data: 0x210

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 6D01FE0C-FD6E-3CCA-B625-FEC25021FC88
-  Functions: 3158
-  Symbols:   4658
+  UUID: EB30E467-82CE-3C95-971D-7BCBD5FBC585
+  Functions: 3173
+  Symbols:   4683
   CStrings:  0
 
Symbols:
+ GCC_except_table104
+ GCC_except_table133
+ GCC_except_table23
+ _SSL_CREDENTIAL_set1_signing_algorithm_prefs
+ _SSL_set1_group_ids
+ _SSL_set_compliance_policy
+ _SSL_set_signing_algorithm_prefs
+ _SSL_set_verify_algorithm_prefs
+ _TLS_METRIC_PQTLS_USED
+ __ZL15check_group_idsN4bssl4SpanIKtEE
+ __ZL16compare_uint16_tPKvS0_
+ __ZL16set_sigalg_prefsPN4bssl5ArrayItEENS_4SpanIKtEE
+ __ZN10fips202205L13kTLS12CiphersE
+ __ZN10fips202205L7kGroupsE
+ __ZN10fips202205L8kSigAlgsE
+ __ZN4bssl19ssl_group_id_to_nidEt
+ __ZN9wpa202304L13kTLS12CiphersE
+ __ZN9wpa202304L7kGroupsE
+ __ZN9wpa202304L8kSigAlgsE
+ __ZZN4bsslL28ssl_write_client_cipher_listEPKNS_13SSL_HANDSHAKEEP6cbb_stNS_23ssl_client_hello_type_tEE12kCiphersCNSA
+ __block_literal_global.84
+ __block_literal_global.86
+ __boringssl_context_start_handshake_timer_block_invoke.33
+ __boringssl_session_apply_protocol_options_for_transport_block_invoke.20
+ __boringssl_session_apply_protocol_options_for_transport_block_invoke.23
+ __boringssl_session_apply_protocol_options_for_transport_block_invoke.23.cold.1
+ __boringssl_session_apply_protocol_options_for_transport_block_invoke.25
+ __boringssl_session_apply_protocol_options_for_transport_block_invoke_2.21
+ __boringssl_session_apply_protocol_options_for_transport_block_invoke_2.21.cold.1
+ _boringssl_ciphers_copy_supported_list_for_groups
+ _boringssl_context_set_cnsa_compliance_policy
+ _boringssl_metrics_create_biome_connection_event
+ _boringssl_session_get_used_pqtls
+ _strstr
+ boringssl_ciphers_copy_supported_list_for_groups.cold.1
+ boringssl_ciphers_copy_supported_list_for_groups.cold.2
+ boringssl_metrics_create_biome_connection_event.cold.1
- GCC_except_table100
- GCC_except_table132
- GCC_except_table167
- GCC_except_table30
- __block_literal_global.80
- __block_literal_global.82
- __boringssl_context_start_handshake_timer_block_invoke.32
- __boringssl_session_apply_protocol_options_for_transport_block_invoke.19
- __boringssl_session_apply_protocol_options_for_transport_block_invoke.21
- __boringssl_session_apply_protocol_options_for_transport_block_invoke.21.cold.1
- __boringssl_session_apply_protocol_options_for_transport_block_invoke.24
- __boringssl_session_apply_protocol_options_for_transport_block_invoke_2.cold.1
- boringssl_ciphers_copy_default_ciphersuites.cold.1
- boringssl_ciphers_copy_default_ciphersuites.cold.2

```
