## libxpc.dylib

> `/usr/lib/system/libxpc.dylib`

```diff

-3089.0.11.0.0
-  __TEXT.__text: 0x3e138
-  __TEXT.__auth_stubs: 0x12d0
+3089.41.2.0.0
+  __TEXT.__text: 0x4466c
+  __TEXT.__auth_stubs: 0x12f0
   __TEXT.__delay_stubs: 0xdc
   __TEXT.__delay_helper: 0x148
   __TEXT.__objc_methlist: 0x374
-  __TEXT.__const: 0x640
-  __TEXT.__cstring: 0x7c0e
-  __TEXT.__oslogstring: 0x169b
+  __TEXT.__const: 0x650
+  __TEXT.__cstring: 0x7f51
+  __TEXT.__oslogstring: 0x3186
   __TEXT.__dof_libxpc: 0xa5d
-  __TEXT.__unwind_info: 0x1330
+  __TEXT.__unwind_info: 0x13f8
   __TEXT.__objc_classname: 0x243
   __TEXT.__objc_methname: 0x1e2
   __TEXT.__objc_methtype: 0xb5
   __TEXT.__objc_stubs: 0x100
-  __DATA_CONST.__got: 0x1e8
-  __DATA_CONST.__const: 0x1280
+  __DATA_CONST.__got: 0x1f0
+  __DATA_CONST.__const: 0x1260
   __DATA_CONST.__objc_classlist: 0x120
   __DATA_CONST.__objc_nlclslist: 0xe8
   __DATA_CONST.__objc_protolist: 0xf8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x100
   __DATA_CONST.__objc_superrefs: 0x58
-  __AUTH_CONST.__auth_got: 0x998
+  __AUTH_CONST.__auth_got: 0x9a8
   __AUTH_CONST.__auth_ptr: 0x28
-  __AUTH_CONST.__const: 0x2638
+  __AUTH_CONST.__const: 0x2618
   __AUTH_CONST.__objc_const: 0x2338
   __AUTH.__objc_data: 0x50
-  __DATA.__data: 0xbac
+  __DATA.__data: 0xcfc
   __DATA.__crash_info: 0x148
   __DATA.__common: 0x10
   __DATA.__bss: 0xa0
   __DATA_DIRTY.__objc_data: 0xaf0
   __DATA_DIRTY.__data: 0x4
   __DATA_DIRTY.__common: 0x8
-  __DATA_DIRTY.__bss: 0x100
+  __DATA_DIRTY.__bss: 0xf8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/PrivateFrameworks/XPCSupport.framework/Versions/A/XPCSupport
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/system/libsystem_sandbox.dylib
   - /usr/lib/system/libsystem_trace.dylib
   - /usr/lib/system/libunwind.dylib
-  UUID: 0CEC3289-F166-35F6-8CEF-DE3D17EB0228
-  Functions: 1826
-  Symbols:   3165
+  UUID: 8346BE50-DE08-3606-9FB6-9A352975661D
+  Functions: 1950
+  Symbols:   3192
   CStrings:  0
 
Symbols:
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ ___create_with_format_and_arguments_block_invoke.17
+ ___create_with_format_and_arguments_block_invoke.21
+ ___create_with_format_and_arguments_block_invoke.23
+ ___create_with_format_and_arguments_block_invoke.28
+ ___create_with_format_and_arguments_block_invoke.33
+ ___create_with_format_and_arguments_block_invoke.38
+ ___create_with_format_and_arguments_block_invoke.43
+ ___create_with_format_and_arguments_block_invoke.47
+ ___create_with_format_and_arguments_block_invoke.52
+ ___create_with_format_and_arguments_block_invoke.56
+ ___create_with_format_and_arguments_block_invoke.64
+ ___create_with_format_and_arguments_block_invoke.69
+ ___create_with_format_and_arguments_block_invoke.69.cold.1
+ ___create_with_format_and_arguments_block_invoke.69.cold.2
+ ___create_with_format_and_arguments_block_invoke.73
+ __block_descriptor_tmp.130
+ __block_descriptor_tmp.22
+ __block_descriptor_tmp.31
+ __block_descriptor_tmp.36
+ __block_descriptor_tmp.41
+ __block_descriptor_tmp.46
+ __block_descriptor_tmp.63
+ __block_descriptor_tmp.72
+ __block_descriptor_tmp.8
+ __block_literal_global.132
+ __os_crash_msg
+ __os_log_default
+ __os_log_send_and_compose_impl
+ __os_transaction_log_snapshot
+ __xpc_allocate_buffer
+ __xpc_connection_cancelation_description
+ __xpc_connection_cancelation_get_description
+ _fmtcheck
+ _os_transaction_log_snapshot.cold.1
+ _xpc_connection_cancel.cold.1
+ xpc_data_create.cold.1
- ____create_with_format_and_arguments_block_invoke_2
- ____xpc_is_being_debugged_block_invoke
- ___create_with_format_and_arguments_block_invoke.20
- ___create_with_format_and_arguments_block_invoke.22
- ___create_with_format_and_arguments_block_invoke.27
- ___create_with_format_and_arguments_block_invoke.32
- ___create_with_format_and_arguments_block_invoke.37
- ___create_with_format_and_arguments_block_invoke.42
- ___create_with_format_and_arguments_block_invoke.46
- ___create_with_format_and_arguments_block_invoke.51
- ___create_with_format_and_arguments_block_invoke.55
- ___create_with_format_and_arguments_block_invoke.63
- ___create_with_format_and_arguments_block_invoke.68
- ___create_with_format_and_arguments_block_invoke.68.cold.1
- ___create_with_format_and_arguments_block_invoke.68.cold.2
- ___create_with_format_and_arguments_block_invoke.72
- __block_descriptor_tmp.113
- __block_descriptor_tmp.121
- __block_descriptor_tmp.18
- __block_descriptor_tmp.25
- __block_descriptor_tmp.40
- __block_descriptor_tmp.49
- __block_descriptor_tmp.54
- __block_descriptor_tmp.67
- __block_descriptor_tmp.7
- __block_literal_global.115
- __block_literal_global.123
- __os_assert_log
- _os_transaction_log_active.cold.1
- _xpc_event_stream_check_in
- _xpc_event_stream_check_in2
- _xpc_is_being_debugged.cold.1
- _xpc_is_being_debugged.pred

```
