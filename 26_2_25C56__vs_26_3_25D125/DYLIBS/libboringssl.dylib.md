## libboringssl.dylib

> `/usr/lib/libboringssl.dylib`

```diff

-532.60.5.0.0
-  __TEXT.__text: 0xa2ee4
-  __TEXT.__auth_stubs: 0x1ca0
+532.80.2.0.0
+  __TEXT.__text: 0xa3870
+  __TEXT.__auth_stubs: 0x1cb0
   __TEXT.__objc_methlist: 0x1dc
-  __TEXT.__cstring: 0x121dd
+  __TEXT.__cstring: 0x1222c
   __TEXT.__const: 0xfff8
-  __TEXT.__oslogstring: 0x5d43
+  __TEXT.__oslogstring: 0x5d7f
   __TEXT.__gcc_except_tab: 0x2948
   __TEXT.__unwind_info: 0x2420
   __TEXT.__eh_frame: 0x130
   __TEXT.__objc_classname: 0x241
-  __TEXT.__objc_methname: 0xecf
+  __TEXT.__objc_methname: 0xf00
   __TEXT.__objc_methtype: 0x62b
   __TEXT.__objc_stubs: 0xa0
-  __DATA_CONST.__got: 0xd0
+  __DATA_CONST.__got: 0xf8
   __DATA_CONST.__const: 0xb088
   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0xe0
   __DATA_CONST.__objc_superrefs: 0x20
-  __AUTH_CONST.__auth_got: 0xe68
+  __AUTH_CONST.__auth_got: 0xe70
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x2278
   __AUTH_CONST.__cfstring: 0xc0
-  __AUTH_CONST.__objc_const: 0x21a8
+  __AUTH_CONST.__objc_const: 0x21e8
   __AUTH.__objc_data: 0x140
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x308
-  __DATA.__data: 0xd10
+  __DATA.__objc_ivar: 0x310
+  __DATA.__data: 0xd20
   __DATA.__bss: 0x548
   __DATA_DIRTY.__objc_data: 0x140
   __DATA_DIRTY.__data: 0x210

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: EB30E467-82CE-3C95-971D-7BCBD5FBC585
-  Functions: 3173
-  Symbols:   4683
+  UUID: 166556D2-BD49-3C6C-BAE1-A7A6CB9106B9
+  Functions: 3177
+  Symbols:   4697
   CStrings:  0
 
Symbols:
+ GCC_except_table137
+ GCC_except_table172
+ OBJC_IVAR_$_boringssl_concrete_boringssl_ctx.certificate_signature_algorithm
+ OBJC_IVAR_$_boringssl_concrete_boringssl_ctx.old_ats_enforced
+ _SecCertificateCopySignatureAlgorithm
+ _TLS_METRIC_CERTIFICATE_SIGNATURE_ALGORITHM
+ _TLS_METRIC_LEGACY_ATS_PFS
+ __block_literal_global.88
+ __boringssl_context_certificate_request_callback_block_invoke.225
+ __boringssl_context_copy_global_trust_queue_for_qos_block_invoke.197
+ __boringssl_context_evaluate_trust_async_external_block_invoke.212
+ __boringssl_context_evaluate_trust_async_internal_block_invoke.200
+ __boringssl_context_evaluate_trust_async_internal_block_invoke.206
+ __boringssl_context_new_session_handler_block_invoke.264
+ __boringssl_context_update_encryption_level_block_invoke.236
+ __boringssl_context_update_encryption_level_block_invoke.239
+ _boringssl_context_get_old_ats_enforced
+ _boringssl_context_get_peer_leaf_cert_signature_algorithm
+ _boringssl_context_set_old_ats_enforced
+ _boringssl_helper_SecKeyAlgorithm_to_metrics_reported_value
+ _kSecKeyAlgorithmECDSASignatureMessageX962SHA224
+ _kSecKeyAlgorithmECDSASignatureMessageX962SHA512
+ _kSecKeyAlgorithmEdDSASignatureMessageCurve25519SHA512
+ _kSecKeyAlgorithmEdDSASignatureMessageCurve448SHAKE256
+ _kSecKeyAlgorithmRSASignatureMessagePKCS1v15SHA224
- GCC_except_table133
- GCC_except_table46
- __block_literal_global.84
- __boringssl_context_certificate_request_callback_block_invoke.223
- __boringssl_context_copy_global_trust_queue_for_qos_block_invoke.195
- __boringssl_context_evaluate_trust_async_external_block_invoke.210
- __boringssl_context_evaluate_trust_async_internal_block_invoke.198
- __boringssl_context_evaluate_trust_async_internal_block_invoke.204
- __boringssl_context_new_session_handler_block_invoke.262
- __boringssl_context_update_encryption_level_block_invoke.234
- __boringssl_context_update_encryption_level_block_invoke.237

```
