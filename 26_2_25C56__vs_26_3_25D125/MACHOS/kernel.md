## kernel

> `/System/Library/Kernels/kernel`

```diff

-12377.61.12.0.0
-  __TEXT.__text: 0x8b0690
+12377.81.4.0.0
+  __TEXT.__text: 0x8b0600
   __TEXT.__const: 0x42d20
-  __TEXT.__os_log: 0x45d1b
-  __TEXT.__cstring: 0x9ae3d
+  __TEXT.__os_log: 0x45e6b
+  __TEXT.__cstring: 0x9ae5d
   __TEXT.__eh_frame: 0x118
-  __DATA.__lock_grp: 0x16430
+  __DATA.__lock_grp: 0x162e8
   __DATA.__data: 0x723d0
-  __DATA.__percpu: 0x3948
-  __DATA.__common: 0x1938f0
+  __DATA.__percpu: 0x3978
+  __DATA.__common: 0x1b4900
   __DATA.__bss: 0x76580
   __DATA_CONST.__got: 0x58
   __DATA_CONST.__mod_init_func: 0x2c8
-  __DATA_CONST.__const: 0x9df80
+  __DATA_CONST.__const: 0x9e040
   __DATA_CONST.__kalloc_type: 0x170c0
   __DATA_CONST.__kalloc_var: 0x7e90
   __DATA_CONST.__assert: 0x618
   __DATA_CONST.__kern_brk_desc: 0x60
   __DATA_CONST.__sdt_cstring: 0x6e02
-  __DATA_CONST.__sdt: 0x11790
+  __DATA_CONST.__sdt: 0x117a8
   __KLDDATA.__mod_init_func: 0x8
   __KLDDATA.__mod_term_func: 0x8
   __KLDDATA.__init: 0x22ae8
-  __KLDDATA.__init_entry_set: 0x127f8
-  __KLDDATA.__const: 0x8e30
+  __KLDDATA.__init_entry_set: 0x12810
+  __KLDDATA.__const: 0x8e90
   __KLDDATA.__static_ifinit: 0x8
   __KLDDATA.__cstring: 0x79c
   __KLDDATA.__static_if: 0x88c8

   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
   __LINKINFO.__symbolsets: 0x4ce54
-  __CTF.__ctf: 0xbe504
-  UUID: 0FE6505A-553D-31F6-970A-A1FC7D110BC4
-  Functions: 26033
-  Symbols:   23593
+  __CTF.__ctf: 0xbe67c
+  UUID: 989FDD9F-41D3-365E-990C-9626CD1C3779
+  Functions: 26042
+  Symbols:   23602
   CStrings:  0
 
Symbols:
+ _IOPMNetworkStackWillSleepFromAOT
+ _log_hexdump
+ _pset_array_actual
+ _pset_for_id_checked
+ _pset_update_processor_state
+ _pulled_thread_queue_enqueue
+ _pulled_thread_queue_flush
+ _pulled_thread_queue_needs_smr_cpu_down
+ _pulled_thread_queue_prepare
+ _sched_boot_pset
+ _sched_rt_spill_policy
+ _sched_rt_steal_policy
+ _tcp_allow_syn_prio
+ _vm_map_copy_extra_adjustments
- _pset0
- _pset_create_grp
- _pset_create_lock
- _pset_find
- _pset_node_lock

```
