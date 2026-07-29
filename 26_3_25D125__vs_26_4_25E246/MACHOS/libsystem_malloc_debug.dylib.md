## libsystem_malloc_debug.dylib

> `/System/ExclaveKit/usr/lib/system/libsystem_malloc_debug.dylib`

```diff

-792.80.2.0.0
-  __TEXT.__text: 0x4c48c
-  __TEXT.__auth_stubs: 0x200
-  __TEXT.__cstring: 0x137b0
-  __TEXT.__const: 0x228
-  __TEXT.__unwind_info: 0x358
+812.100.31.0.0
+  __TEXT.__text: 0x696f0
+  __TEXT.__auth_stubs: 0x230
+  __TEXT.__cstring: 0x1fb12
+  __TEXT.__const: 0x328
+  __TEXT.__unwind_info: 0x378
   __TEXT.__eh_frame: 0x48
   __DATA_CONST.__got: 0x10
-  __AUTH_CONST.__auth_got: 0x100
+  __AUTH_CONST.__auth_got: 0x118
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x1d8
   __AUTH.__data: 0x88

   - /System/ExclaveKit/usr/lib/system/liblibc.dylib
   - /System/ExclaveKit/usr/lib/system/liblibc_plat.dylib
   - /System/ExclaveKit/usr/lib/system/libsystem_blocks.dylib
-  UUID: 8669FD34-F0EA-3D91-BB27-2617B840CDCF
-  Functions: 359
-  Symbols:   419
+  UUID: 27667ACB-8B67-302C-B9DF-18CCAA21D4B5
+  Functions: 381
+  Symbols:   445
   CStrings:  0
 
Symbols:
+ __xzm_bin_sizes_step1
+ __xzm_bin_sizes_step2
+ __xzm_gzone_alloc_chunk
+ __xzm_gzone_free_chunk
+ __xzm_gzone_free_slot
+ __xzm_gzone_init_chunk
+ __xzm_gzone_malloc
+ __xzm_gzone_malloc_from_chunk
+ __xzm_gzone_realloc
+ __xzm_gzone_reinit_quarantine
+ __xzm_gzone_reinit_quarantine_finish
+ __xzm_gzone_reset_chunk
+ __xzm_initialize_guard_config
+ __xzm_metapool_limit_for_slab
+ __xzm_random_bits
+ __xzm_random_clear_n_bits
+ __xzm_segment_group_segment_create_guard_page
+ __xzm_segment_group_segment_span_init_run
+ __xzm_segment_group_set_guard
+ __xzm_segment_group_update_guard_chunk_generic
+ __xzm_slices_per_guard
+ _arc4random
+ _arc4random_uniform
+ _dist_u32
+ _memtag_assign_tag_contiguous
+ _mvm_guard
+ _mvm_guard_plat
+ _xrt__platform_entry_args
+ _xzm_guard_slot_set_purgeable
+ _xzm_segment_group_update_guard_chunk
- __xzm_bin_sizes
- __xzm_segment_group_bzero_chunk
- __xzm_xzone_block_memtag_retag
- _memtag_assign_tag

```
