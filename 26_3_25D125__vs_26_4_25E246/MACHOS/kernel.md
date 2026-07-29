## kernel

> `/System/Library/Kernels/kernel`

```diff

-12377.81.4.0.0
-  __TEXT.__text: 0x8b0600
-  __TEXT.__const: 0x42d20
-  __TEXT.__os_log: 0x45e6b
-  __TEXT.__cstring: 0x9ae5d
+12377.101.15.0.0
+  __TEXT.__text: 0x8cac30
+  __TEXT.__const: 0x44d10
+  __TEXT.__os_log: 0x477fb
+  __TEXT.__cstring: 0x9ea32
   __TEXT.__eh_frame: 0x118
-  __DATA.__lock_grp: 0x162e8
-  __DATA.__data: 0x723d0
-  __DATA.__percpu: 0x3978
-  __DATA.__common: 0x1b4900
-  __DATA.__bss: 0x76580
-  __DATA_CONST.__got: 0x58
-  __DATA_CONST.__mod_init_func: 0x2c8
-  __DATA_CONST.__const: 0x9e040
-  __DATA_CONST.__kalloc_type: 0x170c0
-  __DATA_CONST.__kalloc_var: 0x7e90
-  __DATA_CONST.__assert: 0x618
+  __DATA.__lock_grp: 0x15f10
+  __DATA.__data: 0x83510
+  __DATA.__percpu: 0x3de8
+  __DATA.__common: 0x1bcd70
+  __DATA.__bss: 0x7e560
+  __DATA_CONST.__const: 0xa0e58
+  __DATA_CONST.__kalloc_type: 0x17040
+  __DATA_CONST.__kalloc_var: 0x7c60
+  __DATA_CONST.__assert: 0x960
   __DATA_CONST.__kern_brk_desc: 0x60
-  __DATA_CONST.__sdt_cstring: 0x6e02
-  __DATA_CONST.__sdt: 0x117a8
-  __KLDDATA.__mod_init_func: 0x8
-  __KLDDATA.__mod_term_func: 0x8
-  __KLDDATA.__init: 0x22ae8
-  __KLDDATA.__init_entry_set: 0x12810
-  __KLDDATA.__const: 0x8e90
+  __DATA_CONST.__sdt_cstring: 0x6deb
+  __DATA_CONST.__sdt: 0xea48
+  __DATA_CONST.__mod_init_func: 0x2c8
+  __DATA_CONST.__got: 0x58
+  __KLDDATA.__init: 0x22ac0
+  __KLDDATA.__init_entry_set: 0x13218
+  __KLDDATA.__const: 0x8f90
   __KLDDATA.__static_ifinit: 0x8
   __KLDDATA.__cstring: 0x79c
-  __KLDDATA.__static_if: 0x88c8
+  __KLDDATA.__mod_init_func: 0x8
+  __KLDDATA.__mod_term_func: 0x8
+  __KLDDATA.__static_if: 0x0
   __KLDDATA.__bss: 0x1
-  __HIB.__text: 0x457c
+  __HIB.__text: 0x459c
   __HIB.__bootPT: 0x6000
-  __HIB.__desc: 0x8b000
+  __HIB.__desc: 0x9c000
   __HIB.__data: 0x4070
   __HIB.__const: 0x104
-  __HIB.__cstring: 0x139
+  __HIB.__cstring: 0x153
   __HIB.__bss: 0x200
   __HIB.__common: 0x114
   __VECTORS.__recover: 0x150

   __LASTDATA_CONST.__mod_init_func: 0x8
   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
-  __LINKINFO.__symbolsets: 0x4ce54
-  __CTF.__ctf: 0xbe67c
-  UUID: 989FDD9F-41D3-365E-990C-9626CD1C3779
-  Functions: 26042
-  Symbols:   23602
+  __LINKINFO.__symbolsets: 0x4d662
+  __CTF.__ctf: 0xda08a
+  UUID: CE4B4839-1FE7-3C56-9FDE-3CB2D9E284B3
+  Functions: 26432
+  Symbols:   23773
   CStrings:  0
 
Symbols:
+ _CPC_EVENT_INVALID
+ _IOFreeDataShareable
+ _IOMallocDataShareable
+ _IOMallocDataShareable_external
+ _IOMallocZeroDataShareable
+ _IOMallocZeroDataShareable_external
+ _IOVnodeIsEntitlementPresentWithAnyValue
+ _KHEAP_DATA_PRIVATE
+ _KT_GO_SLAB
+ _PE_device_is_simulated
+ __ZN11IOServicePH22servicesWithPowerStateEb
+ __ZN12IOUserServer10Panic_ImplEPKc
+ __ZN12IOUserServer12Panic_InvokeE5IORPCP15OSMetaClassBasePFiS2_PKcE
+ __ZN12IOUserServer16launchUserServerEP9IOServiceS1_P8OSStringPK8OSSymbolP8OSNumberbP6OSData
+ __ZN12IOUserServer22servicesWithPowerStateEb
+ __ZN12IOUserServer28emergencyPanicCoreDumpEnableEv
+ __ZN12IOUserServer5PanicEPKcPFiP15OSMetaClassBase5IORPCE
+ __ZN14IODTNVRAMDiags11logVariableE18NVRAMPartitionType16IONVRAMOperationPKcPvS4_
+ __ZN14IOPMrootDomain15getAssertionLogEP20IOPMAssertionLogData
+ __ZN14IOPMrootDomain25handleRegisterPowerDriverEP9IOService
+ __ZN14IOPMrootDomain31setAssertionLogNotificationPortEP8ipc_port
+ __ZN14IOPMrootDomain36setAssertionLogNotificationThresholdEy
+ __ZN18IOMemoryDescriptor9withVNodeEP5vnodeyyj
+ __ZN20RootDomainUserClient21secureGetAssertionLogEP20IOPMAssertionLogData
+ __ZN20RootDomainUserClient24registerNotificationPortEP8ipc_portjj
+ __ZN20RootDomainUserClient37secureSetAssertionLogNotificationPortEP8ipc_port
+ __ZN20RootDomainUserClient42secureSetAssertionLogNotificationThresholdEy
+ __ZN25IOGeneralMemoryDescriptor19memoryReferenceProtEj
+ __ZN25IOGeneralMemoryDescriptor21memoryReferenceCreateEjP8ipc_portyyPP17IOMemoryReference
+ __ZN9IOService33driverMaxCapabilityForDomainStateEPS_m
+ __ZN9IOService34serviceMaxCapabilityForDomainStateEm
+ ___vm_fault_busy_retry_count_early_storage
+ ___vm_fault_copy_busy_retry_count_early_storage
+ ___vm_fault_excl_busy_count_early_storage
+ ___vm_fault_page_excl_blocked_obj_count_early_storage
+ ___vm_fault_page_excl_busy_copy_count_early_storage
+ ___vm_fault_page_excl_busy_count_early_storage
+ ___vm_fault_page_excl_clean_count_early_storage
+ ___vm_fault_page_excl_pager_not_ready_count_early_storage
+ ___vm_page_external_count_early_storage
+ ___vm_page_internal_count_early_storage
+ ___vm_page_purgeable_count_early_storage
+ ___vm_page_purgeable_wired_count_early_storage
+ __ca_event_format_compressor_age
+ __ca_event_format_ipc_sec_policy_violation
+ __ca_event_format_os_fault_with_ustack
+ __cpc_cyclics_lock
+ __cpc_x86_64_cpmu_counter_count
+ __cpc_x86_64_cpmu_fixed_count
+ __experiment_compressor_ripeness_age_s
+ _act_clear_telemetry_ast
+ _act_set_telemetry_ast
+ _act_set_telemetry_ast_page_grab
+ _act_set_telemetry_ast_vm_fault
+ _boot_cpu_id
+ _c_debug_events
+ _c_page_replacement_lock
+ _c_pages_swap_by_reason
+ _c_pages_swapped_by_reason
+ _c_report_age_enabled
+ _c_seg_sleep
+ _c_segment_pages_compressed_incore
+ _c_segment_pages_compressed_incore_late_swapout
+ _c_segment_ripeness_age_s
+ _c_segments_incore_limit
+ _cause_maintenance_ipi
+ _cfil_check_filter_control_unit
+ _convert_flowkey_to_inet_td
+ _cpc_active_regs
+ _cpc_call_cancel
+ _cpc_call_destroy
+ _cpc_call_enter
+ _cpc_call_init
+ _cpc_counter_call
+ _cpc_counter_set_value
+ _cpc_counter_update
+ _cpc_counters_resync
+ _cpc_cpmu_counter_update
+ _cpc_cpmu_counters
+ _cpc_cpmu_deadlines
+ _cpc_cpmu_supported
+ _cpc_cpu_transition
+ _cpc_cycles
+ _cpc_cycles_instrs
+ _cpc_cycles_instrs_raw_approx
+ _cpc_cycles_instrs_raw_approx_x86_64
+ _cpc_cycles_instrs_spec
+ _cpc_cyclic_activate
+ _cpc_cyclic_alloc
+ _cpc_cyclic_cancel
+ _cpc_cyclic_destroy
+ _cpc_deadlines_sync
+ _cpc_early_init
+ _cpc_find_event
+ _cpc_hw_broadcast
+ _cpc_hw_configure
+ _cpc_hw_counter
+ _cpc_hw_counts
+ _cpc_hw_disable_pmis
+ _cpc_hw_max_period
+ _cpc_hw_pmi_count
+ _cpc_hw_reenable_pmis
+ _cpc_hw_slot_disable
+ _cpc_hw_slot_reenable
+ _cpc_hw_unit_count
+ _cpc_hw_update
+ _cpc_instrs
+ _cpc_lock_grp
+ _cpc_machine_regs_apply
+ _cpc_machine_regs_base
+ _cpc_machine_regs_event_select
+ _cpc_machine_regs_init
+ _cpc_machine_regs_reset
+ _cpc_set_alloc
+ _cpc_set_apply
+ _cpc_set_destroy
+ _cpc_set_remove
+ _cpc_sharing_available
+ _cpc_sharing_is_exclusive
+ _cpc_sharing_set_exclusive_locked
+ _cpc_sharing_start
+ _cpc_sharing_stop
+ _cpc_task_set_owner
+ _cpc_task_terminate
+ _cv_notif_port_required_enforced
+ _debug_log
+ _eng_sample_hide_status
+ _eval_start_mat
+ _exit_with_fatal_exception_and_notify
+ _fdesc_getbackingvnode
+ _file_vnode_ext
+ _flow_divert_handle_cfil_verdict
+ _flow_divert_handle_close_from_cfil
+ _flow_divert_handle_pass_from_cfil
+ _fsw_get_rx_steering_rules
+ _get_task_crashinfo_voucher
+ _guard_proxy_disable_flag
+ _if_copy_lpw_stats
+ _if_max_magic_search_len
+ _ifnet_get_rx_steering_rules
+ _inp_log_handle
+ _inp_log_init
+ _inp_log_message
+ _inp_log_pair_message
+ _ip_is_report_crash_service_port_locked
+ _ipc_bootstrap_port_label_alloc
+ _ipc_bootstrap_port_label_dealloc
+ _ipc_bootstrap_port_label_get_info
+ _ipc_bootstrap_port_label_zone
+ _ipc_exception_send_allowed
+ _ipc_is_valid_exception_port
+ _ipc_sec_policy_array
+ _is_net_lpw_mode
+ _kalloc_is_data_private
+ _kdp_vm_entry_lock_read_count
+ _kmem_is_ptr_range
+ _kmem_range
+ _kmem_slab
+ _kmem_validate_range_for_overwrite
+ _kpc_config_arch_flags
+ _kpc_config_arch_process
+ _kpc_set_running_external
+ _kpc_set_running_kernel
+ _ledger_credit_nopreempt
+ _ledger_credit_scalable
+ _ledger_credit_sched
+ _ledger_debit_nopreempt
+ _ledger_debit_scalable
+ _ledger_reset
+ _ledger_set_blocking
+ _ledger_tab_open
+ _ledger_tab_settle
+ _ledger_tab_settle_ack_ipi
+ _ledger_tab_settle_all
+ _ledger_template_finalize
+ _llc_memory_error_notification
+ _log_queue_set_available_slots
+ _lq_available_slots
+ _mac_proc_get_sandbox_profile
+ _mac_vnode_check_lookup_postflight
+ _mach_memory_entry_size
+ _mach_memory_info_redacted
+ _mach_memory_object_control_memory_entry_64
+ _mach_vm_deallocate_external
+ _mach_vm_reallocate
+ _maintenance_ack_ipi
+ _memorystatus_set_proc_entitlement_flags
+ _microstackshot_cpc_cyclic
+ _microstackshot_pmi_counter
+ _microstackshot_pmi_period
+ _mount_skip_rsrc_lookup
+ _necp_client_qualify_flow
+ _necp_with_inp_domain_name_locked
+ _ool_port_array_enforced
+ _os_log_adjust_buffering_capacity
+ _os_user_fault_send_ca_event
+ _packet_has_magic_pattern
+ _panic_on_proc_crash
+ _panic_on_proc_exit
+ _panic_on_proc_spawn_fail
+ _percpu_slot_vm_page_pcpu
+ _pmap_ce_allocate_acceleration_buffer
+ _pmap_ce_free_acceleration_buffer
+ _pmap_ledgers_panic
+ _pmap_ledgers_panic_leeway
+ _ports_used_include_boundif
+ _proc_sdk_26_4_or_later
+ _proc_set_sandbox_info_callbacks
+ _processor_clear_pending_AST_URGENT
+ _processor_set_pending_AST_URGENT
+ _processor_state_update_from_new_thread
+ _processor_state_update_from_running_thread
+ _pset_cluster_id
+ _pset_create_smp
+ _pset_node_add_pset
+ _pset_node_for_pset_type
+ _pset_node_is_empty
+ _pset_nodes
+ _psignal_try_thread_with_reason_locked
+ _sample_start_mat
+ _sched_boot_pset_node
+ _sched_num_psets
+ _sentinel_object
+ _sfi_class_ledger_name
+ _socket_tracker_lookup_locked
+ _stackshot_update_lock_state
+ _stackshot_update_passcode_status
+ _sysctl_get_ports_used_include_boundif
+ _sysctl_inp_log_port
+ _task_clear_ipc_containment_vessel
+ _task_clear_script_restrictions
+ _task_has_fatal_vm_guards
+ _task_has_ipc_containment_vessel
+ _task_has_script_restrictions
+ _task_set_ast_synthesize_async_fault_mach_exception
+ _task_set_conclave_mem_limit_internal
+ _task_set_ipc_containment_vessel
+ _task_set_script_restrictions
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
+ _tb_transport_get_transport_private
+ _tb_validate_f32
+ _tb_validate_f32_v2
+ _tb_validate_f64
+ _tb_validate_f64_v2
+ _tcp_log_bind
+ _tcp_log_bind_anon_port
+ _tcp_log_handle
+ _tcp_log_local_port_excluded
+ _tcp_log_local_port_included
+ _tcp_log_remote_port_excluded
+ _tcp_log_remote_port_included
+ _telemetry_handle_ast
+ _telemetry_memory_usage_setup
+ _telemetry_pagein_emit
+ _telemetry_pagein_read
+ _telemetry_pagein_setup
+ _telemetry_pagein_start
+ _thread_bound_pset_id
+ _thread_get_block_hint
+ _thread_ledger_template
+ _thread_resume2
+ _thread_resume_internal
+ _thread_suspend2
+ _thread_suspend_internal
+ _udp_log_handle
+ _use_panic_on_proc_crash
+ _use_panic_on_proc_exit
+ _use_panic_on_proc_spawn_fail
+ _vm32_vm_reallocate
+ _vm_analytics_daily_thread_call
+ _vm_analytics_daily_tick
+ _vm_compressor_pages_swapped
+ _vm_compressor_scavenger_enabled
+ _vm_compressor_swapout_conditions_met
+ _vm_fault_busy_retry_count
+ _vm_fault_copy_busy_retry_count
+ _vm_fault_excl_busy_count
+ _vm_fault_page_excl_blocked_obj_count
+ _vm_fault_page_excl_busy_copy_count
+ _vm_fault_page_excl_busy_count
+ _vm_fault_page_excl_clean_count
+ _vm_fault_page_excl_pager_not_ready_count
+ _vm_fault_unwire_object_pages
+ _vm_fault_wire_object_pages
+ _vm_fault_wire_resident_pages
+ _vm_lock_contention_debug
+ _vm_map_copy_overwrite_can_page_copy
+ _vm_map_create_with_page_shift
+ _vm_map_destroy_options
+ _vm_map_entry_lock_allocate_object
+ _vm_map_entry_lock_resolve_symmetric_cow
+ _vm_map_find_entry_ex_locked
+ _vm_map_find_entry_sh_locked
+ _vm_map_footprint_query_page_info
+ _vm_map_found_entry_clip_end_ilocked
+ _vm_map_found_entry_ex_pop_curr
+ _vm_map_found_entry_ex_unlock
+ _vm_map_found_entry_sh_unlock
+ _vm_map_lock_ctx_from_locked_entries
+ _vm_map_locked_entry_simplify
+ _vm_map_lookup
+ _vm_map_lookup_object_and_lock_entry
+ _vm_map_lookup_or_next
+ _vm_map_query_volatile_and_iunlock
+ _vm_map_range_atomic_next
+ _vm_map_range_atomic_peek
+ _vm_map_range_atomic_reset
+ _vm_map_range_ex_atomic_pop
+ _vm_map_range_ex_lock
+ _vm_map_range_ex_lock_add_flags
+ _vm_map_range_ex_lock_remove_flags
+ _vm_map_range_ex_pop
+ _vm_map_range_ex_pop_with_error
+ _vm_map_range_ex_stream_pop
+ _vm_map_range_ex_stream_pop_with_error
+ _vm_map_range_ex_to_sh
+ _vm_map_range_ex_unlock
+ _vm_map_range_lock_clip_end
+ _vm_map_range_lock_clip_start
+ _vm_map_range_next
+ _vm_map_range_next_with_error
+ _vm_map_range_sh_lock
+ _vm_map_range_sh_lock_add_flags
+ _vm_map_range_sh_lock_remove_flags
+ _vm_map_range_sh_unlock
+ _vm_map_range_stream_drop
+ _vm_map_range_stream_drop_without_advance
+ _vm_map_range_stream_next
+ _vm_map_range_stream_next_with_error
+ _vm_map_reallocate
+ _vm_map_region_resolve_done
+ _vm_map_region_resolve_entry
+ _vm_map_relocate
+ _vm_map_set_lock_contention_debug
+ _vm_map_should_shadow_to_change_copy_strategy
+ _vm_map_stabilize_object_for_share
+ _vm_map_synthesize_guard_exception
+ _vm_object_no_shadowing
+ _vm_object_no_shadowing_extra_refs
+ _vm_object_pageout_clean_but_shadowing
+ _vm_object_pageout_clean_no_shadowing
+ _vm_object_shadow_set_shadowed
+ _vm_page_grab_prime
+ _vm_page_hash_insert
+ _vm_page_insert_flush_accounting
+ _vm_page_shared_region_count
+ _vm_page_swap_count
+ _vm_pageout_scan_handle_reusable_page
+ _vm_reallocate
+ _vm_reclaim_sampling_period_critical_abs
+ _vm_reclaim_sampling_period_critical_ns
+ _vm_reclaim_sampling_period_normal_abs
+ _vm_reclaim_sampling_period_normal_ns
+ _vm_reclaim_sampling_period_pressure_abs
+ _vm_reclaim_sampling_period_pressure_ns
+ _vm_swapfile_create_thread
+ _vm_swapfile_gc_thread
+ _vm_swapout_cond
+ _vm_swapout_is_running
+ _vm_swapout_wakeup
+ _vme_packing_params
+ _vmn_packing_params
+ _vmrl_stackshot_collect_final_blocking_rels
+ _vmrl_stackshot_collect_intermediary_info
+ _vnode_chmod_chown_busy
+ _vnode_chmod_chown_unbusy
+ _vnode_get_ids
+ _vnode_memoryentry
- _IOFreeDataSharable
- _IOMallocDataSharable
- _IOMallocDataSharable_external
- _IOMallocZeroDataSharable
- _IOMallocZeroDataSharable_external
- _KHEAP_DATA_BUFFERS
- _SENDING_NOTIFICATION__THIS_COALITION_IS_CAUSING_TOO_MUCH_IO
- _SENDING_NOTIFICATION__THIS_PROCESS_IS_CAUSING_TOO_MANY_WAKEUPS
- _SENDING_NOTIFICATION__THIS_PROCESS_IS_CAUSING_TOO_MUCH_IO
- _SENDING_NOTIFICATION__THIS_THREAD_IS_CONSUMING_TOO_MUCH_CPU
- __ZN12IOUserServer16launchUserServerEP9IOServiceP8OSStringPK8OSSymbolP8OSNumberbPP24IOUserServerCheckInTokenP6OSData
- __ZN14IODTNVRAMDiags11logVariableE18NVRAMPartitionType16IONVRAMOperationPKcPv
- __ZN9IOService33driverMaxCapabilityForDomainStateEm
- __ca_event_format_reply_port_semantics_violations
- __ca_event_format_set_exception
- __vm_map_store_entry_link
- __vm_map_store_entry_unlink
- _act_set_astledger_async
- _act_set_io_telemetry_ast
- _act_set_macf_telemetry_ast
- _bank_voucher_attr_control
- _bootstrap_port_enforcement_enabled
- _c_master_lock
- _c_overage_swapped_limit
- _c_seg_filled_contention_nsec_max
- _c_seg_wait_on_busy
- _coalition_io_rate_exceeded
- _coalition_ledgers
- _cpc_hw_acquire
- _cpc_hw_in_use
- _cpc_hw_release
- _cpc_is_secure
- _first_free_is_valid_ll
- _get_task_resident_size
- _ipc_policy_violations_rb
- _ipc_telemetry_lock
- _ipc_telemetry_lock_grp
- _kalloc_is_data_buffers
- _kdp_lck_rw_lock_is_acquired_exclusive
- _kexts_enroll_data_shared_jump_key
- _kmem_large_ranges
- _kmem_needs_data_share_range
- _kmem_page_meta_t
- _kmem_ranges
- _kpc_actionid
- _kpc_arch_init
- _kpc_context_switch_active
- _kpc_controls_counter
- _kpc_get_shadow_counters
- _kpc_multiple_clients
- _kpc_pmi_handler
- _kpc_register_cpu
- _kpc_set_config_arch
- _kpc_set_period_arch
- _kpc_set_running
- _kpc_set_running_arch
- _kpc_set_sw_inc
- _kpc_supported
- _kpc_task_get_forced_all_ctrs
- _kpc_unregister_cpu
- _lck_rw_lock_count_dec
- _lck_rw_lock_count_inc
- _lck_rw_lock_exclusive_b
- _lck_rw_lock_exclusive_check_contended
- _lck_rw_lock_shared_b
- _lck_rw_lock_would_yield_exclusive
- _lck_rw_lock_would_yield_shared
- _lck_rw_lock_yield_exclusive
- _lck_rw_lock_yield_shared
- _lck_rw_set_promotion_locked
- _ledger_credit_nocheck
- _ledger_credit_thread
- _ledger_debit_nocheck
- _ledger_debit_thread
- _ledger_entry_add
- _ledger_entry_add_with_flags
- _ledger_entry_setactive
- _ledger_lck_grp
- _ledger_panic_on_negative
- _ledger_reset_callback_state
- _ledger_set_action
- _ledger_set_callback
- _ledger_template_complete
- _ledger_template_complete_secure_alloc
- _ledger_template_create
- _ledger_template_dereference
- _ledger_track_credit_only
- _ledger_track_maximum
- _ledger_zero_balance
- _log_queue_set_max_slots
- _lq_max_slots
- _master_cpu
- _mt_acquire_counters
- _mt_core_reset_values
- _mt_core_set_snap
- _mt_core_snap
- _mt_core_supported
- _mt_count_pmis
- _mt_cpu_down
- _mt_cpu_up
- _mt_cpu_update_count
- _mt_cur_cpu
- _mt_cur_cpu_cycles
- _mt_cur_cpu_cycles_instrs_speculative
- _mt_cur_cpu_instrs
- _mt_debug
- _mt_early_init
- _mt_fixed_counts
- _mt_lock_grp
- _mt_microstackshot_ctr
- _mt_microstackshot_ctx
- _mt_microstackshot_period
- _mt_microstackshot_pmi_handler
- _mt_microstackshot_start
- _mt_microstackshot_start_arch
- _mt_microstackshot_stop
- _mt_microstackshots
- _mt_mtc_update_count
- _mt_mtc_update_fixed_counts
- _mt_ownership_change
- _mt_owns_counters
- _mt_perfcontrol
- _mt_pmis
- _mt_release_counters
- _mt_retrograde
- _mt_update_fixed_counts
- _percpu_slot_free_pages
- _percpu_slot_start_color
- _pmap_ledger_verify_size
- _proc_is_traced
- _proc_set_thread_policy_with_tid
- _processor_list_lock
- _processor_set_stack_usage
- _processor_set_threads
- _processor_state_update_from_thread
- _pset_create
- _pset_for_id_checked
- _pset_node0
- _pset_node_root
- _rb_head_RB_FIND
- _rb_head_RB_GETCOLOR
- _rb_head_RB_GETPARENT
- _rb_head_RB_INSERT
- _rb_head_RB_INSERT_COLOR
- _rb_head_RB_MINMAX
- _rb_head_RB_NEXT
- _rb_head_RB_NFIND
- _rb_head_RB_REMOVE
- _rb_head_RB_REMOVE_COLOR
- _rb_head_RB_SETCOLOR
- _rb_head_RB_SETPARENT
- _rb_node_compare
- _sched_init
- _sched_rt_spill_policy
- _sched_rt_steal_policy
- _sfi_get_ledger_alias_for_class
- _sfi_ledger_entry_add
- _start_of_eval_period_nsec
- _start_of_eval_period_sec
- _start_of_sample_period_nsec
- _start_of_sample_period_sec
- _task_conclave_mem_limit_exceeded
- _task_footprint_exceeded
- _task_io_rate_exceeded
- _task_ledger_settle_dirty_time_locked
- _task_set_conclave_mem_limit
- _task_wakeups_monitor_ustackshots_trigger_pct
- _task_wakeups_rate_exceeded
- _tb_message_decode_buffer
- _telemetry_ast
- _telemetry_timestamp
- _thread_bound_cluster_id
- _update_first_free_ll
- _update_first_free_rb
- _update_holes_on_entry_creation
- _update_holes_on_entry_deletion
- _vm_analytics_tick
- _vm_compressor_compute_elapsed_msecs
- _vm_fault_wire
- _vm_map_combine_hole
- _vm_map_copy_remap
- _vm_map_delete_hole
- _vm_map_entry_packing_params
- _vm_map_is_sealed
- _vm_map_lock_read_to_write
- _vm_map_lookup_and_lock_object
- _vm_map_lookup_entry
- _vm_map_lookup_entry_or_next
- _vm_map_partial_reap
- _vm_map_pmap_enter_enable
- _vm_map_pmap_enter_print
- _vm_map_query_volatile
- _vm_map_set_32bit
- _vm_map_set_64bit
- _vm_map_set_page_shift
- _vm_map_simplify
- _vm_map_simplify_entry
- _vm_map_store_copy_reset
- _vm_map_store_copy_reset_ll
- _vm_map_store_copy_reset_rb
- _vm_map_store_entry_link
- _vm_map_store_entry_link_ll
- _vm_map_store_entry_link_rb
- _vm_map_store_entry_unlink
- _vm_map_store_entry_unlink_ll
- _vm_map_store_entry_unlink_rb
- _vm_map_store_find_space
- _vm_map_store_has_RB_support
- _vm_map_store_init
- _vm_map_store_init_ll
- _vm_map_store_init_rb
- _vm_map_store_lookup_entry
- _vm_map_store_lookup_entry_rb
- _vm_map_store_update_first_free
- _vm_map_try_lock
- _vm_map_try_lock_read
- _vm_map_verify
- _vm_object_lock_check_contended
- _vm_object_pageout
- _vm_page_lck_grp_alloc
- _vm_page_replace
- _vm_reclaim_sampling_period_abs
- _vm_reclaim_sampling_period_ns
- _vm_ripe_target_age
- _vm_swapout_ripe_segments
- _vm_swapout_thread_id
- _vm_swapout_thread_running
- _vm_swapout_wake_pending

```
