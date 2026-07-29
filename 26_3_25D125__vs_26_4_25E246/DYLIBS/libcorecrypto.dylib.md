## libcorecrypto.dylib

> `/usr/lib/system/libcorecrypto.dylib`

```diff

-1922.80.7.0.0
-  __TEXT.__text: 0x85da8
+1922.101.2.0.0
+  __TEXT.__text: 0x86e30
   __TEXT.__auth_stubs: 0x230
-  __TEXT.__cstring: 0x5f96
-  __TEXT.__const: 0x1e338
+  __TEXT.__cstring: 0x5e92
+  __TEXT.__const: 0x1e4d8
   __TEXT.__fips_hmacs: 0x20
   __TEXT.__oslogstring: 0x60
-  __TEXT.__unwind_info: 0x1958
+  __TEXT.__unwind_info: 0x1988
   __TEXT.__eh_frame: 0x350
   __DATA_CONST.__got: 0x10
   __DATA_CONST.__const: 0x21a8
   __AUTH_CONST.__auth_got: 0x118
   __AUTH_CONST.__auth_ptr: 0x1f0
   __AUTH_CONST.__const: 0x1ea8
-  __AUTH.__data: 0xb8
+  __AUTH.__data: 0x118
   __DATA.__data: 0x6858
   __DATA.__bss: 0xed0
   __DATA.__common: 0x8

   __DATA_DIRTY.__bss: 0xa30
   - /usr/lib/system/libcompiler_rt.dylib
   - /usr/lib/system/libdispatch.dylib
-  - /usr/lib/system/libdyld.dylib
-  - /usr/lib/system/libmacho.dylib
   - /usr/lib/system/libsystem_blocks.dylib
   - /usr/lib/system/libsystem_c.dylib
   - /usr/lib/system/libsystem_kernel.dylib

   - /usr/lib/system/libsystem_platform.dylib
   - /usr/lib/system/libsystem_pthread.dylib
   - /usr/lib/system/libsystem_trace.dylib
-  UUID: A6FB5220-05F1-36A3-93CA-E45F15C98D3A
-  Functions: 2436
-  Symbols:   2934
+  UUID: D1EC203E-9B2E-391B-8DE3-7C58F0589437
+  Functions: 2477
+  Symbols:   2989
   CStrings:  0
 
Symbols:
+ _OUTLINED_FUNCTION_7
+ _ccec_sign_composite_hedged
+ _ccmlkem_ntt_basemul_cache_compute
+ _ccshake256_internal
+ _ccsigma_exclave_pairing_session_info
+ _ccsigma_session_clear
+ _ccsigma_session_export
+ _ccsigma_session_import
+ _ccsigma_session_init
+ _ccsigma_session_open
+ _ccsigma_session_seal
+ _ccxof_absorb_internal
+ _ccxof_squeeze_internal
+ _ep_session_advance_seqnum
+ _ep_session_clear
+ _ep_session_derive
+ _ep_session_duplex_init
+ _ep_session_export_to_bytes
+ _ep_session_get_seqnum
+ _ep_session_info
+ _ep_session_init_from_bytes
+ _ep_session_open
+ _ep_session_seal
+ _ep_session_serialized_nbytes
+ _ep_session_set_seqnum
- _ccmlkem_ntt_basemul
- _fipspost_post_tdes_ecb

```
