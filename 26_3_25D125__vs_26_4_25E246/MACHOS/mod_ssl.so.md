## mod_ssl.so

> `/usr/libexec/apache2/mod_ssl.so`

```diff

-880.0.0.0.0
-  __TEXT.__text: 0x3a580
-  __TEXT.__auth_stubs: 0x1e60
-  __TEXT.__cstring: 0x8c7e
+884.0.0.0.0
+  __TEXT.__text: 0x3a57c
+  __TEXT.__auth_stubs: 0x1e70
+  __TEXT.__cstring: 0x8e82
   __TEXT.__const: 0x47
-  __TEXT.__unwind_info: 0x208
-  __DATA_CONST.__auth_got: 0xf30
-  __DATA_CONST.__got: 0x68
+  __TEXT.__unwind_info: 0x218
+  __DATA_CONST.__auth_got: 0xf38
+  __DATA_CONST.__got: 0x60
   __DATA_CONST.__auth_ptr: 0x28
-  __DATA_CONST.__const: 0xdd0
+  __DATA_CONST.__const: 0xdf8
   __DATA.__data: 0xbc
   __DATA.__bss: 0x2038
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcrypto.46.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: 06BC70F1-502E-3172-AA10-C137B10EF858
-  Functions: 359
-  Symbols:   881
+  UUID: 493EBFB2-1FDA-3B00-A614-52F406DDBEC3
+  Functions: 361
+  Symbols:   882
   CStrings:  0
 
Symbols:
+ _ap_escape_logitem
+ _apr_md5_final
+ _apr_md5_init
+ _apr_md5_update
+ _apr_pmemdup
+ _create_sni_policy_hash
+ _hash_sni_policy_auth
+ _hash_sni_policy_pk
+ _md5_strarray_cmp
+ _md5_strarray_hash
+ _qsort
+ _ssl_check_vhost_sni_policy
+ _ssl_cmd_SSLVHostSNIPolicy
- _SSL_set_accept_state
- _ap_array_same_str_set
- _ap_array_str_contains
- _ap_filter_flush
- _ap_find_token
- _apr_brigade_write
- _apr_table_mergen
- _ssl_auth_compatible
- _ssl_ctx_compatible
- _ssl_pk_server_compatible
- _ssl_server_compatible
- _upgrade_connection

```
