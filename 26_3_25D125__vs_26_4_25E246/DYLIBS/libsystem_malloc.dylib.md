## libsystem_malloc.dylib

> `/usr/lib/system/libsystem_malloc.dylib`

```diff

-792.80.2.0.0
-  __TEXT.__text: 0x3e69c
-  __TEXT.__auth_stubs: 0x770
-  __TEXT.__const: 0x5a3
-  __TEXT.__cstring: 0xa7a0
+812.100.31.0.0
+  __TEXT.__text: 0x41a34
+  __TEXT.__auth_stubs: 0x7a0
+  __TEXT.__const: 0x5bc
+  __TEXT.__cstring: 0xb90a
   __TEXT.__dof_magmalloc: 0xa96
-  __TEXT.__unwind_info: 0x940
+  __TEXT.__unwind_info: 0x970
   __TEXT.__eh_frame: 0x48
   __DATA_CONST.__got: 0xb0
-  __DATA_CONST.__const: 0x848
-  __AUTH_CONST.__auth_got: 0x3b8
+  __DATA_CONST.__const: 0xa28
+  __AUTH_CONST.__auth_got: 0x3d0
   __AUTH_CONST.__auth_ptr: 0x40
   __AUTH_CONST.__const: 0x6d0
   __AUTH.__data: 0x128
   __AUTH.__v_zone: 0x4000
-  __DATA.__data: 0xe1
+  __DATA.__data: 0xe0
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x214d
+  __DATA.__bss: 0x213d
   __DATA.__common: 0x7c
   __DATA_DIRTY.__data: 0x28
-  __DATA_DIRTY.__bss: 0xa9
+  __DATA_DIRTY.__bss: 0xa1
   __DATA_DIRTY.__common: 0x20c
   - /usr/lib/system/libcompiler_rt.dylib
   - /usr/lib/system/libcorecrypto.dylib

   - /usr/lib/system/libsystem_kernel.dylib
   - /usr/lib/system/libsystem_platform.dylib
   - /usr/lib/system/libsystem_pthread.dylib
-  UUID: 221D1476-49F1-3370-A1DE-82991ACDB932
-  Functions: 869
-  Symbols:   1360
+  UUID: 2AD21BE3-FFDB-31D5-A3D7-2F7F672D6E92
+  Functions: 902
+  Symbols:   1410
   CStrings:  0
 
Symbols:
+ __block_descriptor_tmp.203
+ __block_descriptor_tmp.211
+ __block_descriptor_tmp.246
+ __block_descriptor_tmp.285
+ __block_descriptor_tmp.288
+ __block_descriptor_tmp.291
+ __block_descriptor_tmp.292
+ __block_descriptor_tmp.38
+ __block_descriptor_tmp.52
+ __block_literal_global.287
+ __block_literal_global.290
+ __malloc_config_check_development_only_env_bool
+ __malloc_progname_needs_mac_26_0_bincompat
+ __xzm_bin_sizes_step2
+ __xzm_browser_process_config
+ __xzm_gzone_alloc_chunk
+ __xzm_gzone_free_all_slots
+ __xzm_gzone_free_chunk
+ __xzm_gzone_free_slot
+ __xzm_gzone_init_chunk
+ __xzm_gzone_malloc_from_chunk
+ __xzm_gzone_realloc
+ __xzm_gzone_reinit_quarantine
+ __xzm_gzone_reinit_quarantine_finish
+ __xzm_initialize_guard_config
+ __xzm_print_block_invoke.186
+ __xzm_print_block_invoke.206
+ __xzm_print_block_invoke.212
+ __xzm_print_block_invoke.247
+ __xzm_print_block_invoke.39
+ __xzm_reclaim_force_sync
+ __xzm_segment_group_cache_invalidate
+ __xzm_segment_group_clear_chunk
+ __xzm_segment_group_segment_create_guard_page
+ _dyld_get_program_sdk_version_token
+ _dyld_version_token_at_least
+ _mach_vm_purgable_control
+ _malloc_config_from_input
+ _memtag_assign_tag_contiguous
+ _mvm_guard
+ _mvm_guard_plat
+ _no_guard_objects_processes
+ _set_tiny_meta_header_in_use
+ _xzm_guard_slot_mark_free
+ _xzm_guard_slot_mark_used
+ _xzm_guard_slot_set_purgeable
+ _xzm_gzone_free_all_slots.cold.1
+ _xzm_gzone_free_chunk.cold.1
+ _xzm_gzone_free_chunk.cold.2
+ _xzm_gzone_free_slot.cold.1
+ _xzm_gzone_free_slot.cold.2
+ _xzm_gzone_free_slot.cold.3
+ _xzm_gzone_free_slot.cold.4
+ _xzm_gzone_init_chunk.cold.1
+ _xzm_gzone_init_chunk.cold.2
+ _xzm_gzone_init_chunk.cold.3
+ _xzm_gzone_malloc_from_chunk.cold.1
+ _xzm_gzone_malloc_from_chunk.cold.2
+ _xzm_gzone_malloc_from_chunk.cold.3
+ _xzm_gzone_malloc_from_chunk.cold.4
+ _xzm_initialize_xzone_data.cold.2
+ _xzm_malloc_large_huge.cold.4
+ _xzm_reclaim_force_sync.cold.1
+ _xzm_reclaim_force_sync.cold.2
+ _xzm_segment_group_update_guard_chunk
+ xzm_guard_slot_set_purgeable.cold.1
+ xzm_malloc_zone_destroy.cold.6
+ xzm_malloc_zone_free_definite_size_slow.cold.3
+ xzm_malloc_zone_free_definite_size_slow.cold.4
+ xzm_malloc_zone_free_slow.cold.4
+ xzm_malloc_zone_free_slow.cold.5
+ xzm_malloc_zone_malloc_type_realloc_slow.cold.10
+ xzm_malloc_zone_malloc_type_realloc_slow.cold.11
+ xzm_malloc_zone_malloc_type_realloc_slow.cold.6
+ xzm_malloc_zone_malloc_type_realloc_slow.cold.7
+ xzm_malloc_zone_malloc_type_realloc_slow.cold.8
+ xzm_malloc_zone_malloc_type_realloc_slow.cold.9
+ xzm_malloc_zone_size.cold.2
+ xzm_malloc_zone_try_free_default_slow.cold.3
+ xzm_malloc_zone_try_free_default_slow.cold.4
+ xzm_ptr_lookup_4test.cold.3
+ xzm_realloc.cold.3
+ xzm_reclaim_mark_free_locked.cold.3
- _ZAP_GO_DOWN
- __block_descriptor_tmp.176
- __block_descriptor_tmp.184
- __block_descriptor_tmp.212
- __block_descriptor_tmp.217
- __block_descriptor_tmp.248
- __block_descriptor_tmp.254
- __block_descriptor_tmp.255
- __block_descriptor_tmp.37
- __block_descriptor_tmp.51
- __block_literal_global.250
- __block_literal_global.253
- __xzm_bin_sizes
- __xzm_print_block_invoke.159
- __xzm_print_block_invoke.179
- __xzm_print_block_invoke.185
- __xzm_print_block_invoke.213
- __xzm_print_block_invoke.38
- __xzm_segment_group_segment_create_guard
- __xzm_xzone_block_memtag_retag
- _malloc_nano_on_xzone
- _malloc_nano_on_xzone_override
- _malloc_xzone_enabled
- _malloc_xzone_nano_override
- _memtag_assign_tag
- _purgeable_zone_use_xzm
- _secure_allocator_boot_arg
- _xzm_create_mzones
- _xzm_reclaim_sync_and_resize
- _xzm_segment_group_segment_create_guard.cold.1
- xzm_reclaim_force_sync.cold.1
- xzm_reclaim_force_sync.cold.2
- xzm_reclaim_sync_and_resize.cold.1
- xzm_segment_group_alloc_chunk.cold.4

```
