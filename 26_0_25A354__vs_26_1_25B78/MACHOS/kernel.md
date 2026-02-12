## kernel

> `/System/Library/Kernels/kernel`

```diff

-12377.1.9.0.0
-  __TEXT.__text: 0x8ad0a0
+12377.41.6.0.0
+  __TEXT.__text: 0x8afa90
   __TEXT.__const: 0x42a60
-  __TEXT.__os_log: 0x45b6b
-  __TEXT.__cstring: 0x99f8c
+  __TEXT.__os_log: 0x45cdb
+  __TEXT.__cstring: 0x9ac50
   __TEXT.__eh_frame: 0x118
-  __DATA.__lock_grp: 0x161a0
-  __DATA.__data: 0x72340
+  __DATA.__lock_grp: 0x16430
+  __DATA.__data: 0x723d0
   __DATA.__percpu: 0x3948
-  __DATA.__common: 0x1937b0
+  __DATA.__common: 0x1938a0
   __DATA.__bss: 0x76580
   __DATA_CONST.__got: 0x58
   __DATA_CONST.__mod_init_func: 0x2c8
-  __DATA_CONST.__const: 0x9cc20
-  __DATA_CONST.__kalloc_type: 0x170c0
-  __DATA_CONST.__kalloc_var: 0x7df0
+  __DATA_CONST.__const: 0x9db90
+  __DATA_CONST.__kalloc_type: 0x17080
+  __DATA_CONST.__kalloc_var: 0x7e90
   __DATA_CONST.__assert: 0x618
   __DATA_CONST.__kern_brk_desc: 0x60
   __DATA_CONST.__sdt_cstring: 0x6df5
-  __DATA_CONST.__sdt: 0x11670
+  __DATA_CONST.__sdt: 0x11718
   __KLDDATA.__mod_init_func: 0x8
   __KLDDATA.__mod_term_func: 0x8
-  __KLDDATA.__init: 0x229e0
-  __KLDDATA.__init_entry_set: 0x12198
-  __KLDDATA.__const: 0x8ec0
+  __KLDDATA.__init: 0x22ad0
+  __KLDDATA.__init_entry_set: 0x12690
+  __KLDDATA.__const: 0x8e70
   __KLDDATA.__static_ifinit: 0x8
   __KLDDATA.__cstring: 0x79c
-  __KLDDATA.__static_if: 0x88c8
+  __KLDDATA.__static_if: 0x88e0
   __KLDDATA.__bss: 0x1
   __HIB.__text: 0x457c
   __HIB.__bootPT: 0x6000

   __LASTDATA_CONST.__mod_init_func: 0x8
   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
-  __LINKINFO.__symbolsets: 0x4cd94
-  __CTF.__ctf: 0xb81be
-  UUID: F28561B8-A49B-34DF-B5DB-54BB28CAB7BB
-  Functions: 26005
-  Symbols:   23558
+  __LINKINFO.__symbolsets: 0x4ce54
+  __CTF.__ctf: 0xb8457
+  UUID: 375EF211-CCBA-3A63-9670-924A3BF74221
+  Functions: 26023
+  Symbols:   23573
   CStrings:  0
 
Symbols:
+ _IOMallocDataSharable
+ _IOMallocDataSharable_external
+ _IOMallocZeroDataSharable
+ _IOMallocZeroDataSharable_external
+ __ZN12IOUserServer16launchUserServerEP9IOServiceP8OSStringPK8OSSymbolP8OSNumberbPP24IOUserServerCheckInTokenP6OSData
+ __ZN22IODTNVRAMFormatHandler11handleEphDMEv
+ _ast_check_async_thread
+ _c_seg_coalesce
+ _fe_stats_update
+ _mac_task_check_get_movable_control_port_during_spawn
+ _osenvironment_is_device_recovery
+ _task_is_immovable
+ _task_is_immovable_no_assert
+ _task_set_ctrl_port_default
+ _tcp_rst_rlc_compress
+ _udp6_port_unreach_rlc_compress
+ _udp_port_unreach_rlc_state
+ _udp_port_unreach_rlc_ts
+ _vfs_context_orig_dataless_materialization_is_prevented
+ _vm_object_pl_req_wait
+ _vnode_isappendonly
- __ZN12IOUserServer16launchUserServerEP8OSStringPK8OSSymbolP8OSNumberbPP24IOUserServerCheckInTokenP6OSData
- __ZN16IONVRAMV3Handler11handleEphDMEv
- _c_seg_major_compact
- _memorystatus_freeze_last_pid_thawed
- _memorystatus_freeze_last_pid_thawed_ts
- _task_copyout_control_port

```
