## kernel.release.t6041

> `/System/Library/Kernels/kernel.release.t6041`

```diff

-12377.81.4.0.0
-  __TEXT.__const: 0x365a0
+12377.101.15.0.0
+  __TEXT.__const: 0x36eb0
   __TEXT.__copyio_vectors: 0x150
-  __TEXT.__cstring: 0x9c33f
-  __TEXT.__os_log: 0x3c700
+  __TEXT.__cstring: 0xa1c8e
+  __TEXT.__os_log: 0x3dcc9
   __TEXT.__eh_frame: 0x7e0
-  __DATA_CONST.__auth_ptr: 0x10
-  __DATA_CONST.__mod_init_func: 0x2d8
-  __DATA_CONST.__const: 0x127070
-  __DATA_CONST.__hib_const: 0x2f8
-  __DATA_CONST.__sdt_cstring: 0x6e24
-  __DATA_CONST.__sdt: 0x11520
-  __DATA_CONST.__kalloc_type: 0x17080
-  __DATA_CONST.__assert: 0x5f0
-  __DATA_CONST.__kalloc_var: 0x8070
+  __DATA_CONST.__hib_const: 0x310
+  __DATA_CONST.__sdt_cstring: 0x6e0d
+  __DATA_CONST.__sdt: 0xe370
+  __DATA_CONST.__kalloc_type: 0x171c0
+  __DATA_CONST.__const: 0x12d3a8
+  __DATA_CONST.__assert: 0x94c
+  __DATA_CONST.__kalloc_var: 0x7e40
   __DATA_CONST.__kern_brk_desc: 0x60
+  __DATA_CONST.__mod_init_func: 0x2d8
+  __DATA_CONST.__auth_ptr: 0x10
   __DATA_SPTM.__const: 0x54000
-  __TEXT_EXEC.__text: 0x966368
-  __TEXT_EXEC.__hib_text: 0x1844
-  __TEXT_EXEC.__commpage_text: 0x2dc
-  __TEXT_BOOT_EXEC.__bootcode: 0x52ac
-  __KLD.__text: 0xb1c8
+  __TEXT_EXEC.__hib_text: 0x17e8
+  __TEXT_EXEC.__text: 0x961868
+  __TEXT_EXEC.__commpage_text: 0x330
+  __TEXT_BOOT_EXEC.__bootcode: 0x5330
+  __KLD.__text: 0xaf48
   __LASTDATA_CONST.__mod_init_func: 0x8
   __LAST.__pinst: 0x8
   __LAST.__last: 0x0
+  __KLDDATA.__cstring: 0x71f
+  __KLDDATA.__const: 0x96c0
   __KLDDATA.__mod_init_func: 0x8
   __KLDDATA.__mod_term_func: 0x8
-  __KLDDATA.__cstring: 0x71f
-  __KLDDATA.__const: 0x95d0
   __KLDDATA.__bss: 0x1
-  __DATA.__data: 0x24441
+  __DATA.__data: 0x20441
   __DATA.__lock_grp: 0x16a98
-  __DATA.__percpu: 0x6418
-  __DATA.__common: 0x88160
-  __DATA.__bss: 0x475a0
+  __DATA.__percpu: 0x6730
+  __DATA.__common: 0x8f600
+  __DATA.__bss: 0x538e8
   __HIBDATA.__data: 0x31
   __HIBDATA.__bss: 0x670
   __HIBDATA.__common: 0x108
   __BOOTDATA.__data: 0x18000
-  __BOOTDATA.__static_if: 0x57d0
-  __BOOTDATA.__init: 0x5bcf8
-  __BOOTDATA.__init_entry_set: 0x129a8
+  __BOOTDATA.__init: 0x5be80
+  __BOOTDATA.__init_entry_set: 0x13440
   __BOOTDATA.__static_ifinit: 0x8
+  __BOOTDATA.__static_if: 0x0
   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
   __PLK_TEXT_EXEC.__text: 0x0

   __PLK_DATA_CONST.__data: 0x0
   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
-  __LINKINFO.__symbolsets: 0x4ec90
-  __CTF.__ctf: 0xdccf5
-  UUID: 88E7829C-4E75-3DA3-ADBC-238D6D0D5BDF
-  Functions: 22019
-  Symbols:   6814
+  __LINKINFO.__symbolsets: 0x4fb06
+  __CTF.__ctf: 0xdb211
+  UUID: 33687DBB-5A09-3B64-8A89-D02A7FD41C53
+  Functions: 22490
+  Symbols:   6893
   CStrings:  0
 
Symbols:
+ _IOFreeDataShareable
+ _IOMallocDataShareable
+ _IOMallocDataShareable_external
+ _IOMallocZeroDataShareable
+ _IOMallocZeroDataShareable_external
+ __ZN18IOMemoryDescriptor9withVNodeEP5vnodeyyj
+ _apt_disable_panic_handler
+ _apt_get_panic_trace
+ _apt_get_panic_trace_carveout_info
+ _apt_get_panic_trace_header
+ _file_vnode_ext
+ _ifnet_get_rx_steering_rules
+ _kpc_set_running_external
+ _mach_vm_deallocate_external
+ _ml_satisfies_x86_64_requirements
+ _ml_static_vtop
+ _necp_with_inp_domain_name
+ _pmap_acquire_iommu_scratch_area
+ _pmap_alloc_iommu_page
+ _pmap_cache_attributes
+ _pmap_ce_allocate_acceleration_buffer
+ _pmap_ce_free_acceleration_buffer
+ _pmap_create_aligned_buffer
+ _pmap_destroy_aligned_buffer
+ _pmap_free_iommu_page
+ _pmap_ref_iommu_table
+ _pmap_register_iommu_mapping
+ _pmap_release_iommu_scratch_area
+ _pmap_unregister_iommu_mapping
+ _proc_persona_get
+ _proc_set_sandbox_info_callbacks
+ _sched_perfcontrol_thread_group_preferred_psets_set
+ _sptm_gen3dart_clamp_tlimits
+ _sptm_gen3dart_clear_all_interrupts
+ _sptm_gen3dart_clear_err
+ _sptm_gen3dart_clear_exception
+ _sptm_gen3dart_clear_perf_interrupts
+ _sptm_gen3dart_disable_all_interrupts
+ _sptm_gen3dart_disable_translation
+ _sptm_gen3dart_enable_translation
+ _sptm_gen3dart_init
+ _sptm_gen3dart_map
+ _sptm_gen3dart_map_table
+ _sptm_gen3dart_powerdown
+ _sptm_gen3dart_powerup
+ _sptm_gen3dart_query_tlb
+ _sptm_gen3dart_read_smmu_stt_index
+ _sptm_gen3dart_set_smmu_window
+ _sptm_gen3dart_test_translation
+ _sptm_gen3dart_unmap
+ _sptm_gen3dart_unmap_table
+ _stackshot_update_lock_state
+ _stackshot_update_passcode_status
+ _tb_connection_get_context
+ _tb_connection_set_context
+ _tb_endpoint_create_with_data_f
+ _tb_message_copy_buffer
+ _tb_message_decode_buf
+ _tb_message_encode_buf
+ _tb_message_raw_decode_buf
+ _tb_message_raw_decode_range_bool
+ _tb_message_raw_decode_range_f32
+ _tb_message_raw_decode_range_f64
+ _tb_message_raw_decode_range_s16
+ _tb_message_raw_decode_range_s32
+ _tb_message_raw_decode_range_s64
+ _tb_message_raw_decode_range_s8
+ _tb_message_raw_decode_range_u16
+ _tb_message_raw_decode_range_u32
+ _tb_message_raw_decode_range_u64
+ _tb_message_raw_decode_range_u8
+ _tb_message_raw_encode_buf
+ _tb_message_raw_encode_range_bool
+ _tb_message_raw_encode_range_f32
+ _tb_message_raw_encode_range_f64
+ _tb_message_raw_encode_range_s16
+ _tb_message_raw_encode_range_s32
+ _tb_message_raw_encode_range_s64
+ _tb_message_raw_encode_range_s8
+ _tb_message_raw_encode_range_u16
+ _tb_message_raw_encode_range_u32
+ _tb_message_raw_encode_range_u64
+ _tb_message_raw_encode_range_u8
+ _tb_service_connection_create_f
+ _tb_service_connection_create_with_endpoint_f
+ _vnode_isshadow
- _IOFreeDataSharable
- _IOMallocDataSharable
- _IOMallocDataSharable_external
- _IOMallocZeroDataSharable
- _IOMallocZeroDataSharable_external
- _kpc_get_shadow_counters
- _tb_message_encode_buffer

```
