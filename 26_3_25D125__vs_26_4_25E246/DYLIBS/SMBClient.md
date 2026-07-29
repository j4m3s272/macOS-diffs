## SMBClient

> `/System/Library/PrivateFrameworks/SMBClient.framework/Versions/A/SMBClient`

```diff

-532.80.3.0.0
-  __TEXT.__text: 0x20a40
-  __TEXT.__auth_stubs: 0xca0
-  __TEXT.__const: 0x880
-  __TEXT.__cstring: 0x13d5
-  __TEXT.__oslogstring: 0x30ba
-  __TEXT.__unwind_info: 0x478
-  __DATA_CONST.__got: 0xb0
-  __DATA_CONST.__const: 0x10
-  __AUTH_CONST.__auth_got: 0x650
+538.100.12.0.0
+  __TEXT.__text: 0x1fa64
+  __TEXT.__auth_stubs: 0xed0
+  __TEXT.__const: 0x8a0
+  __TEXT.__cstring: 0x14fc
+  __TEXT.__oslogstring: 0x3586
+  __TEXT.__unwind_info: 0x4c0
+  __DATA_CONST.__got: 0xc0
+  __DATA_CONST.__const: 0x70
+  __AUTH_CONST.__auth_got: 0x768
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__cfstring: 0xe20
+  __AUTH_CONST.__const: 0x60
+  __AUTH_CONST.__cfstring: 0xf20
   __DATA.__data: 0x40
   __DATA.__bss: 0x10
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork

   - /System/Library/PrivateFrameworks/Heimdal.framework/Versions/A/Heimdal
   - /System/Library/PrivateFrameworks/KerberosHelper.framework/Versions/A/KerberosHelper
   - /usr/lib/libSystem.B.dylib
-  UUID: 944AEA35-EF86-3BC4-9C62-D5B4ACED96A1
-  Functions: 574
-  Symbols:   835
+  UUID: 3FF3D2FC-B710-38D8-949B-2777994C4B44
+  Functions: 641
+  Symbols:   972
   CStrings:  0
 
Symbols:
+ AuthenticateWithURL.cold.1
+ _CFArrayCreate
+ _CFArrayCreateCopy
+ _CFSetAddValue
+ _CFSetCreateMutable
+ _CFSetGetCount
+ _CFSetGetValues
+ _CFStringCreateWithSubstring
+ _CFStringHasSuffix
+ _CFStringLowercase
+ _CFStringNormalize
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ __Block_object_assign
+ __Block_object_dispose
+ __NSConcreteStackBlock
+ ___block_descriptor_tmp
+ ___copy_helper_block_8_32r
+ ___destroy_helper_block_8_32r
+ ___smb_od_dns_srv_lookup_block_invoke
+ ___smb_od_dns_srv_lookup_block_invoke_2
+ ___smb_od_dns_srv_lookup_parallel_hostnames_block_invoke
+ ___smb_od_dns_srv_lookup_parallel_hostnames_block_invoke_2
+ __block_descriptor_tmp.22
+ __block_descriptor_tmp.24
+ __block_descriptor_tmp.25
+ __block_descriptor_tmp.4
+ __smb_od_dns_srv_lookup_block_invoke.5
+ __smb_od_dns_srv_lookup_block_invoke_2.cold.1
+ _convert_utf8_to_leunicode_normalize
+ _dispatch_get_global_queue
+ _dispatch_group_async
+ _dispatch_group_create
+ _dispatch_group_wait
+ _dispatch_queue_create
+ _dispatch_sync
+ _dispatch_time
+ _kCFTypeSetCallBacks
+ _nw_array_apply
+ _nw_endpoint_create_srv
+ _nw_endpoint_get_hostname
+ _nw_endpoint_get_port
+ _nw_endpoint_get_priority
+ _nw_endpoint_get_weight
+ _nw_parameters_create
+ _nw_path_create_evaluator_for_endpoint
+ _nw_path_evaluator_copy_path
+ _nw_path_get_status
+ _nw_release
+ _nw_resolver_cancel
+ _nw_resolver_create_srv_weighted_variant
+ _nw_resolver_create_with_path
+ _nw_resolver_set_cancel_handler
+ _nw_resolver_set_update_handler
+ _smb_CFStringCreateUpperLowerCase
+ _smb_PSSO_domain
+ _smb_od_dns_srv_lookup
+ _smb_od_dns_srv_lookup_parallel_hostnames
+ convert_utf8_to_leunicode_normalize.cold.1
+ convert_utf8_to_leunicode_normalize.cold.2
+ convert_utf8_to_leunicode_normalize.cold.3
+ convert_utf8_to_leunicode_normalize.cold.4
+ convert_utf8_to_leunicode_normalize.cold.5
+ convert_utf8_to_leunicode_normalize.cold.6
+ smb_CFStringCreateUpperLowerCase.cold.1
+ smb_CFStringCreateUpperLowerCase.cold.2
+ smb_PSSO_domain.cold.1
+ smb_PSSO_domain.cold.2
+ smb_PSSO_domain.cold.3
+ smb_PSSO_domain.cold.4
+ smb_connect.cold.4
+ smb_connect.cold.5
+ smb_od_dns_srv_lookup.cold.1
+ smb_od_dns_srv_lookup.cold.10
+ smb_od_dns_srv_lookup.cold.11
+ smb_od_dns_srv_lookup.cold.2
+ smb_od_dns_srv_lookup.cold.3
+ smb_od_dns_srv_lookup.cold.4
+ smb_od_dns_srv_lookup.cold.5
+ smb_od_dns_srv_lookup.cold.6
+ smb_od_dns_srv_lookup.cold.7
+ smb_od_dns_srv_lookup.cold.8
+ smb_od_dns_srv_lookup.cold.9
+ smb_session_security.cold.7
+ smb_session_security.cold.8
- _convert_utf8_to_leunicode
- convert_utf8_to_leunicode.cold.1
- convert_utf8_to_leunicode.cold.2
- convert_utf8_to_leunicode.cold.3

```
