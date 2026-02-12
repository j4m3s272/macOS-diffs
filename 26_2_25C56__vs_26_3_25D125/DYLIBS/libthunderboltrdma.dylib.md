## libthunderboltrdma.dylib

> `/usr/lib/rdma/libthunderboltrdma.dylib`

```diff

-28.61.1.0.0
-  __TEXT.__text: 0x347c
-  __TEXT.__auth_stubs: 0x240
+28.80.9.0.0
+  __TEXT.__text: 0x3adc
+  __TEXT.__auth_stubs: 0x210
   __TEXT.__init_offsets: 0x4
-  __TEXT.__const: 0x30
-  __TEXT.__oslogstring: 0xb65
-  __TEXT.__cstring: 0x70
-  __TEXT.__unwind_info: 0xb8
+  __TEXT.__const: 0x20
+  __TEXT.__oslogstring: 0xa8f
+  __TEXT.__cstring: 0x3f
+  __TEXT.__unwind_info: 0xc8
   __DATA_CONST.__got: 0x8
   __DATA_CONST.__const: 0x48
-  __AUTH_CONST.__auth_got: 0x120
+  __AUTH_CONST.__auth_got: 0x108
   __AUTH_CONST.__const: 0x2a8
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/rdma/libibverbs.dylib
-  UUID: D41B1E6D-6348-3098-A102-88DDEC1D6373
-  Functions: 27
-  Symbols:   67
+  UUID: 7FC6C201-08C5-33B4-B901-CFE32D960D8F
+  Functions: 89
+  Symbols:   128
   CStrings:  0
 
Symbols:
+ _OUTLINED_FUNCTION_0
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ _ibv_cmd_create_qp
+ _ring_add
+ _ring_allocate
+ _ring_get_completions_to_check
+ _ring_indicies_err
+ _ring_init
+ _ring_mark_complete
+ _ring_subtract
+ _tbt_poll_qp_recv
+ _tbt_poll_qp_send
+ tbt_create_cq.cold.1
+ tbt_create_qp.cold.1
+ tbt_create_qp.cold.2
+ tbt_create_qp.cold.3
+ tbt_create_qp.cold.4
+ tbt_create_qp.cold.5
+ tbt_create_qp.cold.6
+ tbt_create_qp.cold.7
+ tbt_dereg_mr.cold.1
+ tbt_dereg_mr.cold.2
+ tbt_destroy_cq.cold.1
+ tbt_destroy_qp.cold.1
+ tbt_modify_qp.cold.1
+ tbt_modify_qp.cold.2
+ tbt_modify_qp.cold.3
+ tbt_modify_qp.cold.4
+ tbt_modify_qp.cold.5
+ tbt_modify_qp.cold.6
+ tbt_modify_qp.cold.7
+ tbt_poll_qp_recv.cold.1
+ tbt_poll_qp_recv.cold.2
+ tbt_post_recv.cold.1
+ tbt_post_send.cold.1
+ tbt_qp_init_to_rtr.cold.1
+ tbt_qp_init_to_rtr.cold.2
+ tbt_qp_init_to_rtr.cold.3
+ tbt_qp_init_to_rtr.cold.4
+ tbt_qp_init_to_rtr.cold.5
+ tbt_qp_init_to_rtr.cold.6
+ tbt_qp_init_to_rtr.cold.7
+ tbt_qp_reset_to_init.cold.1
+ tbt_qp_reset_to_init.cold.2
+ tbt_qp_rtr_to_rts.cold.1
+ tbt_qp_rtr_to_rts.cold.2
+ tbt_qp_rtr_to_rts.cold.3
+ tbt_qp_rtr_to_rts.cold.4
+ tbt_qp_rtr_to_rts.cold.5
+ tbt_qp_rtr_to_rts.cold.6
+ tbt_qp_rtr_to_rts.cold.7
+ tbt_qp_to_error.cold.1
+ tbt_qp_to_reset.cold.1
+ tbt_query_device_ex.cold.1
+ tbt_reg_mr.cold.1
+ tbt_reg_mr.cold.2
- ___verbs_log
- _bzero
- _ibv_cmd_create_qp_ex2
- _memcpy
- _tbt_create_qp_ex

```
