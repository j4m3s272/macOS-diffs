## libsystem_containermanager.dylib

> `/usr/lib/system/libsystem_containermanager.dylib`

```diff

-725.0.13.0.0
-  __TEXT.__text: 0x2c9cc
-  __TEXT.__auth_stubs: 0xae0
+725.40.12.0.0
+  __TEXT.__text: 0x2d974
+  __TEXT.__auth_stubs: 0xaf0
   __TEXT.__const: 0x298
-  __TEXT.__cstring: 0x38aa
-  __TEXT.__oslogstring: 0x4434
-  __TEXT.__unwind_info: 0x690
+  __TEXT.__cstring: 0x38de
+  __TEXT.__oslogstring: 0x4e7b
+  __TEXT.__unwind_info: 0x698
   __DATA_CONST.__got: 0x88
-  __DATA_CONST.__const: 0xc50
-  __AUTH_CONST.__auth_got: 0x570
-  __AUTH_CONST.__const: 0x1530
-  __AUTH.__data: 0x3e0
-  __DATA.__data: 0x40
-  __DATA.__bss: 0x450
+  __DATA_CONST.__const: 0xc98
+  __AUTH_CONST.__auth_got: 0x578
+  __AUTH_CONST.__const: 0x1550
+  __AUTH.__data: 0x438
+  __DATA.__data: 0x48
+  __DATA.__bss: 0x4b8
   __DATA_DIRTY.__data: 0x8
   __DATA_DIRTY.__bss: 0x1a0
   - /usr/lib/system/libcopyfile.dylib
   - /usr/lib/system/libdispatch.dylib
   - /usr/lib/system/libdyld.dylib
+  - /usr/lib/system/libquarantine.dylib
   - /usr/lib/system/libremovefile.dylib
   - /usr/lib/system/libsystem_blocks.dylib
   - /usr/lib/system/libsystem_c.dylib

   - /usr/lib/system/libsystem_sandbox.dylib
   - /usr/lib/system/libsystem_trace.dylib
   - /usr/lib/system/libxpc.dylib
-  UUID: 029BBE3D-7F39-3157-B26D-20B43466473B
-  Functions: 585
-  Symbols:   1099
+  UUID: 4AA81635-2296-3F01-93AE-0089169C0344
+  Functions: 590
+  Symbols:   1123
   CStrings:  0
 
Symbols:
+ _CMQUARANTINESEAM_DEFAULT
+ ___container_codesign_get_current_identifier_block_invoke
+ __block_descriptor_tmp.1.328
+ __block_descriptor_tmp.1.414
+ __block_descriptor_tmp.1.489
+ __block_descriptor_tmp.1011
+ __block_descriptor_tmp.1037
+ __block_descriptor_tmp.1067
+ __block_descriptor_tmp.11.929
+ __block_descriptor_tmp.12.737
+ __block_descriptor_tmp.12.805
+ __block_descriptor_tmp.13.1090
+ __block_descriptor_tmp.13.492
+ __block_descriptor_tmp.15.806
+ __block_descriptor_tmp.15.922
+ __block_descriptor_tmp.16.1092
+ __block_descriptor_tmp.167
+ __block_descriptor_tmp.171
+ __block_descriptor_tmp.180.1149
+ __block_descriptor_tmp.2.416
+ __block_descriptor_tmp.200
+ __block_descriptor_tmp.21.791
+ __block_descriptor_tmp.21.988
+ __block_descriptor_tmp.28.1093
+ __block_descriptor_tmp.3.1000
+ __block_descriptor_tmp.3.1044
+ __block_descriptor_tmp.3.419
+ __block_descriptor_tmp.3.479
+ __block_descriptor_tmp.3.731
+ __block_descriptor_tmp.3.769
+ __block_descriptor_tmp.3.802
+ __block_descriptor_tmp.3.919
+ __block_descriptor_tmp.30.637
+ __block_descriptor_tmp.31.1098
+ __block_descriptor_tmp.324
+ __block_descriptor_tmp.34.1097
+ __block_descriptor_tmp.38.1100
+ __block_descriptor_tmp.4.1075
+ __block_descriptor_tmp.4.421
+ __block_descriptor_tmp.4.774
+ __block_descriptor_tmp.4.933
+ __block_descriptor_tmp.409
+ __block_descriptor_tmp.463
+ __block_descriptor_tmp.565
+ __block_descriptor_tmp.573
+ __block_descriptor_tmp.6.1004
+ __block_descriptor_tmp.6.1053
+ __block_descriptor_tmp.6.734
+ __block_descriptor_tmp.6.938
+ __block_descriptor_tmp.643
+ __block_descriptor_tmp.693
+ __block_descriptor_tmp.7.1071
+ __block_descriptor_tmp.7.446
+ __block_descriptor_tmp.7.777
+ __block_descriptor_tmp.7.804
+ __block_descriptor_tmp.761
+ __block_descriptor_tmp.798
+ __block_descriptor_tmp.8.450
+ __block_descriptor_tmp.8.474
+ __block_descriptor_tmp.9.736
+ __block_descriptor_tmp.906
+ __block_descriptor_tmp.953
+ __block_descriptor_tmp.974
+ __block_literal_global.10.472
+ __block_literal_global.1150
+ __block_literal_global.258
+ __block_literal_global.392
+ __block_literal_global.477
+ __block_literal_global.563
+ __block_literal_global.571
+ __block_literal_global.641
+ __block_literal_global.790
+ __block_literal_global.936
+ __container_traverse_parse_attrreference_buf
+ __qtn_error
+ __qtn_file_alloc
+ __qtn_file_apply_to_path
+ __qtn_file_free
+ __qtn_file_get_flags
+ __qtn_file_init
+ __qtn_file_init_with_path
+ __qtn_file_set_flags
+ __qtn_file_set_identifier
+ __qtn_file_set_metadata
+ __qtn_file_set_timestamp
+ _container_audit_token_copy_executable_name_with_pid
+ _container_codesign_get_current_identifier
+ _container_seam_quarantine_reset
+ _container_seam_quarantine_set_common
+ _gCMQuarantineCustomSeamStore
+ _gCMQuarantineSeam
+ _proc_pidpath
+ container_codesign_get_current_identifier.identifier
+ container_codesign_get_current_identifier.onceToken
- __block_descriptor_tmp.1.323
- __block_descriptor_tmp.1.408
- __block_descriptor_tmp.1.483
- __block_descriptor_tmp.1015
- __block_descriptor_tmp.1045
- __block_descriptor_tmp.11.907
- __block_descriptor_tmp.12.717
- __block_descriptor_tmp.12.783
- __block_descriptor_tmp.13.1067
- __block_descriptor_tmp.13.486
- __block_descriptor_tmp.15.784
- __block_descriptor_tmp.15.900
- __block_descriptor_tmp.16.1069
- __block_descriptor_tmp.166
- __block_descriptor_tmp.170.1125
- __block_descriptor_tmp.197
- __block_descriptor_tmp.2.410
- __block_descriptor_tmp.21.769
- __block_descriptor_tmp.21.966
- __block_descriptor_tmp.28.1070
- __block_descriptor_tmp.3.1022
- __block_descriptor_tmp.3.413
- __block_descriptor_tmp.3.473
- __block_descriptor_tmp.3.714
- __block_descriptor_tmp.3.747
- __block_descriptor_tmp.3.780
- __block_descriptor_tmp.3.897
- __block_descriptor_tmp.3.978
- __block_descriptor_tmp.30.628
- __block_descriptor_tmp.31.1075
- __block_descriptor_tmp.319
- __block_descriptor_tmp.34.1074
- __block_descriptor_tmp.38.1077
- __block_descriptor_tmp.397
- __block_descriptor_tmp.4.1053
- __block_descriptor_tmp.4.415
- __block_descriptor_tmp.4.752
- __block_descriptor_tmp.4.911
- __block_descriptor_tmp.457
- __block_descriptor_tmp.547
- __block_descriptor_tmp.564
- __block_descriptor_tmp.6.1031
- __block_descriptor_tmp.6.715
- __block_descriptor_tmp.6.916
- __block_descriptor_tmp.6.982
- __block_descriptor_tmp.634
- __block_descriptor_tmp.677
- __block_descriptor_tmp.7.1049
- __block_descriptor_tmp.7.440
- __block_descriptor_tmp.7.755
- __block_descriptor_tmp.7.782
- __block_descriptor_tmp.739
- __block_descriptor_tmp.776
- __block_descriptor_tmp.8.444
- __block_descriptor_tmp.8.468
- __block_descriptor_tmp.884
- __block_descriptor_tmp.9.716
- __block_descriptor_tmp.931
- __block_descriptor_tmp.952
- __block_descriptor_tmp.989
- __block_literal_global.10.466
- __block_literal_global.1126
- __block_literal_global.386
- __block_literal_global.471
- __block_literal_global.545
- __block_literal_global.562
- __block_literal_global.632
- __block_literal_global.768
- __block_literal_global.914
- _container_codesign_copy_current_identifier

```
