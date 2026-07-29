## kernel.release.t8142

> `/System/Library/Kernels/kernel.release.t8142`

```diff

-12377.81.4.0.0
-  __TEXT.__const: 0x36d90
+12377.101.15.0.0
+  __TEXT.__const: 0x37a80
   __TEXT.__copyio_vectors: 0x340
-  __TEXT.__cstring: 0xa6d7a
-  __TEXT.__os_log: 0x3c88c
+  __TEXT.__cstring: 0xad45b
+  __TEXT.__os_log: 0x3de2f
   __TEXT.__eh_frame: 0x7e0
-  __DATA_CONST.__auth_ptr: 0x10
-  __DATA_CONST.__mod_init_func: 0x2e0
-  __DATA_CONST.__const: 0x1301b8
-  __DATA_CONST.__hib_const: 0x2f8
-  __DATA_CONST.__sdt_cstring: 0x6e50
-  __DATA_CONST.__sdt: 0x115f8
-  __DATA_CONST.__kalloc_type: 0x17400
-  __DATA_CONST.__assert: 0x8fc
-  __DATA_CONST.__kalloc_var: 0x8340
+  __DATA_CONST.__hib_const: 0x310
+  __DATA_CONST.__sdt_cstring: 0x6e39
+  __DATA_CONST.__sdt: 0xe508
+  __DATA_CONST.__kalloc_type: 0x17740
+  __DATA_CONST.__const: 0x132658
+  __DATA_CONST.__assert: 0xc44
+  __DATA_CONST.__kalloc_var: 0x8110
   __DATA_CONST.__exclaves_bt: 0x78
   __DATA_CONST.__kern_brk_desc: 0x60
+  __DATA_CONST.__mod_init_func: 0x2e0
+  __DATA_CONST.__auth_ptr: 0x10
   __DATA_SPTM.__const: 0x54000
-  __TEXT_EXEC.__text: 0x9a3790
-  __TEXT_EXEC.__hib_text: 0x1844
-  __TEXT_EXEC.__commpage_text: 0x2dc
-  __TEXT_BOOT_EXEC.__bootcode: 0x51d0
-  __KLD.__text: 0xafe8
+  __TEXT_EXEC.__hib_text: 0x17c8
+  __TEXT_EXEC.__text: 0x9a1718
+  __TEXT_EXEC.__commpage_text: 0x330
+  __TEXT_BOOT_EXEC.__bootcode: 0x5250
+  __KLD.__text: 0xad68
   __LASTDATA_CONST.__mod_init_func: 0x8
   __LAST.__pinst: 0x8
   __LAST.__last: 0x0
+  __KLDDATA.__cstring: 0x71f
+  __KLDDATA.__const: 0x9838
   __KLDDATA.__mod_init_func: 0x8
   __KLDDATA.__mod_term_func: 0x8
-  __KLDDATA.__cstring: 0x71f
-  __KLDDATA.__const: 0x96d8
   __KLDDATA.__bss: 0x1
-  __DATA.__data: 0x24441
-  __DATA.__lock_grp: 0x17100
-  __DATA.__percpu: 0x6f68
-  __DATA.__common: 0x963e0
-  __DATA.__bss: 0x9d850
+  __DATA.__data: 0x244c1
+  __DATA.__lock_grp: 0x16fb8
+  __DATA.__percpu: 0x7880
+  __DATA.__common: 0x9b220
+  __DATA.__bss: 0xa9b68
   __HIBDATA.__data: 0x31
   __HIBDATA.__bss: 0x670
   __HIBDATA.__common: 0x108
   __BOOTDATA.__data: 0x18000
-  __BOOTDATA.__static_if: 0x5850
-  __BOOTDATA.__init: 0x5bd90
-  __BOOTDATA.__init_entry_set: 0x132d8
+  __BOOTDATA.__init: 0x5bf30
+  __BOOTDATA.__init_entry_set: 0x13de8
   __BOOTDATA.__static_ifinit: 0x8
+  __BOOTDATA.__static_if: 0x0
   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
   __PLK_TEXT_EXEC.__text: 0x0

   __PLK_DATA_CONST.__data: 0x0
   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
-  __LINKINFO.__symbolsets: 0x4ec90
-  __CTF.__ctf: 0xf7351
-  UUID: 51320342-43DC-33BB-8D07-0B25F34F248D
-  Functions: 22673
-  Symbols:   6814
+  __LINKINFO.__symbolsets: 0x4fb06
+  __CTF.__ctf: 0xfe291
+  UUID: 1D059380-2A90-3F17-A637-0C99B0A4F292
+  Functions: 23156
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
