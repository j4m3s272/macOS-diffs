## libnetworkextension.dylib

> `/usr/lib/libnetworkextension.dylib`

```diff

-2205.81.1.0.0
-  __TEXT.__text: 0x33194
+2226.101.1.0.0
+  __TEXT.__text: 0x33500
   __TEXT.__auth_stubs: 0x1b00
   __TEXT.__objc_methlist: 0x24c
   __TEXT.__const: 0x25c
-  __TEXT.__cstring: 0x29cb
-  __TEXT.__oslogstring: 0x8072
-  __TEXT.__unwind_info: 0x730
+  __TEXT.__cstring: 0x2a1c
+  __TEXT.__oslogstring: 0x8128
+  __TEXT.__unwind_info: 0x740
   __TEXT.__objc_classname: 0x53
   __TEXT.__objc_methname: 0x8d6
   __TEXT.__objc_methtype: 0x20e
   __TEXT.__objc_stubs: 0x780
   __DATA_CONST.__got: 0x180
-  __DATA_CONST.__const: 0xfd8
+  __DATA_CONST.__const: 0x1040
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x2c8
   __DATA_CONST.__objc_superrefs: 0x10
   __AUTH_CONST.__auth_got: 0xd88
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x10e0
+  __AUTH_CONST.__const: 0x1130
   __AUTH_CONST.__cfstring: 0x6e0
   __AUTH_CONST.__objc_const: 0x548
   __AUTH.__objc_data: 0x1e0
   __DATA.__objc_ivar: 0x2c
   __DATA.__data: 0x48
-  __DATA.__bss: 0xc80
+  __DATA.__bss: 0xc88
   __DATA.__common: 0x3d
   __DATA_DIRTY.__data: 0x8
-  __DATA_DIRTY.__bss: 0x1ba
+  __DATA_DIRTY.__bss: 0x1b6
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Network.framework/Versions/A/Network

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9E226E7C-93C2-377B-AE1B-8E06D6DC711C
-  Functions: 617
-  Symbols:   1497
+  UUID: 0A20FD69-AF19-3458-B64F-54BFD3A6DC95
+  Functions: 622
+  Symbols:   1506
   CStrings:  0
 
Symbols:
+ _NEFlowDirectorSetCFILVerdictCallback
+ ___NEFlowDirectorSetCFILVerdictCallback_block_invoke
+ ___flow_director_handle_cfil_verdict_block_invoke
+ __block_descriptor_tmp.137
+ __block_descriptor_tmp.139
+ __block_descriptor_tmp.141.222
+ __block_descriptor_tmp.149
+ __block_descriptor_tmp.151
+ __block_descriptor_tmp.169
+ __block_descriptor_tmp.173
+ __block_descriptor_tmp.179
+ __block_descriptor_tmp.18.330
+ __block_descriptor_tmp.180
+ __block_descriptor_tmp.187
+ __block_descriptor_tmp.195
+ __block_descriptor_tmp.196.281
+ __block_descriptor_tmp.197
+ __block_descriptor_tmp.201
+ __block_descriptor_tmp.205
+ __block_descriptor_tmp.209
+ __block_descriptor_tmp.21.626
+ __block_descriptor_tmp.225
+ __block_descriptor_tmp.229
+ __block_descriptor_tmp.232.123
+ __block_descriptor_tmp.234
+ __block_descriptor_tmp.235.121
+ __block_descriptor_tmp.239
+ __block_descriptor_tmp.241
+ __block_descriptor_tmp.243.125
+ __block_descriptor_tmp.246
+ __block_descriptor_tmp.249
+ __block_descriptor_tmp.251
+ __block_descriptor_tmp.26.522
+ __block_descriptor_tmp.27.523
+ __block_descriptor_tmp.287
+ __block_descriptor_tmp.290
+ __block_descriptor_tmp.293
+ __block_descriptor_tmp.299
+ __block_descriptor_tmp.303
+ __block_descriptor_tmp.309
+ __block_descriptor_tmp.312
+ __block_descriptor_tmp.314
+ __block_descriptor_tmp.322
+ __block_descriptor_tmp.329
+ __block_descriptor_tmp.43.545
+ __block_descriptor_tmp.45.546
+ __block_descriptor_tmp.49.532
+ __block_descriptor_tmp.50.530
+ __block_descriptor_tmp.508
+ __block_descriptor_tmp.55.615
+ __block_descriptor_tmp.56.616
+ __block_descriptor_tmp.60.573
+ __block_descriptor_tmp.76.505
+ __block_descriptor_tmp.9.637
+ __block_literal_global.138
+ __block_literal_global.189
+ __block_literal_global.199
+ __block_literal_global.207
+ __block_literal_global.289
+ __block_literal_global.292
+ __block_literal_global.306
+ __block_literal_global.506
+ __flow_director_handle_cfil_verdict_block_invoke.203
+ __flow_director_handle_data_block_invoke.194
+ __flow_start_connection_waiting_timer_block_invoke.236
+ __flow_startup_block_invoke.226
+ __flow_startup_block_invoke.228
+ __get_flow_divert_token_from_session_manager_block_invoke.310
+ __get_flow_divert_token_from_session_manager_block_invoke.318
+ __get_flow_divert_token_from_session_manager_block_invoke_2.311
+ _flow_director_handle_cfil_verdict
+ ne_session_trim_domain.domain_buffer.219
- __block_descriptor_tmp.136
- __block_descriptor_tmp.143
- __block_descriptor_tmp.146
- __block_descriptor_tmp.148
- __block_descriptor_tmp.163
- __block_descriptor_tmp.170
- __block_descriptor_tmp.176
- __block_descriptor_tmp.177
- __block_descriptor_tmp.178
- __block_descriptor_tmp.18.329
- __block_descriptor_tmp.189
- __block_descriptor_tmp.193
- __block_descriptor_tmp.194
- __block_descriptor_tmp.198
- __block_descriptor_tmp.21.622
- __block_descriptor_tmp.211.288
- __block_descriptor_tmp.213.119
- __block_descriptor_tmp.217
- __block_descriptor_tmp.219
- __block_descriptor_tmp.221
- __block_descriptor_tmp.224.127
- __block_descriptor_tmp.228
- __block_descriptor_tmp.232.125
- __block_descriptor_tmp.235.122
- __block_descriptor_tmp.238
- __block_descriptor_tmp.240
- __block_descriptor_tmp.26.523
- __block_descriptor_tmp.27.524
- __block_descriptor_tmp.286
- __block_descriptor_tmp.289
- __block_descriptor_tmp.292
- __block_descriptor_tmp.298
- __block_descriptor_tmp.302
- __block_descriptor_tmp.307
- __block_descriptor_tmp.311
- __block_descriptor_tmp.313
- __block_descriptor_tmp.321
- __block_descriptor_tmp.328
- __block_descriptor_tmp.43.546
- __block_descriptor_tmp.45.547
- __block_descriptor_tmp.48.498
- __block_descriptor_tmp.50.531
- __block_descriptor_tmp.509
- __block_descriptor_tmp.55.611
- __block_descriptor_tmp.56.612
- __block_descriptor_tmp.60.574
- __block_descriptor_tmp.76.506
- __block_descriptor_tmp.9.633
- __block_literal_global.140
- __block_literal_global.186
- __block_literal_global.196
- __block_literal_global.288
- __block_literal_global.291
- __block_literal_global.304
- __block_literal_global.507
- __flow_director_handle_data_block_invoke.191
- __flow_start_connection_waiting_timer_block_invoke.225
- __flow_startup_block_invoke.214
- __flow_startup_block_invoke.216
- __get_flow_divert_token_from_session_manager_block_invoke.309
- __get_flow_divert_token_from_session_manager_block_invoke.317
- __get_flow_divert_token_from_session_manager_block_invoke_2.310
- ne_session_trim_domain.domain_buffer.222

```
