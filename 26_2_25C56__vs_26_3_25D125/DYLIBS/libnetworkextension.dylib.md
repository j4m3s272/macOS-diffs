## libnetworkextension.dylib

> `/usr/lib/libnetworkextension.dylib`

```diff

-2205.60.9.0.1
-  __TEXT.__text: 0x33174
-  __TEXT.__auth_stubs: 0x18a0
+2205.81.1.0.0
+  __TEXT.__text: 0x33194
+  __TEXT.__auth_stubs: 0x1b00
   __TEXT.__objc_methlist: 0x24c
   __TEXT.__const: 0x25c
   __TEXT.__cstring: 0x29cb
   __TEXT.__oslogstring: 0x8072
-  __TEXT.__unwind_info: 0x728
+  __TEXT.__unwind_info: 0x730
   __TEXT.__objc_classname: 0x53
   __TEXT.__objc_methname: 0x8d6
   __TEXT.__objc_methtype: 0x20e

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x2c8
   __DATA_CONST.__objc_superrefs: 0x10
-  __AUTH_CONST.__auth_got: 0xc58
+  __AUTH_CONST.__auth_got: 0xd88
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x10e0
   __AUTH_CONST.__cfstring: 0x6e0

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: D063431E-BAD3-391F-A5DB-6907AF801D04
+  UUID: 9E226E7C-93C2-377B-AE1B-8E06D6DC711C
   Functions: 617
-  Symbols:   1459
+  Symbols:   1497
   CStrings:  0
 
Symbols:
+ _nw_protocol_connect
+ _nw_protocol_connect_is_valid
+ _nw_protocol_connected
+ _nw_protocol_connected_is_valid
+ _nw_protocol_disconnect
+ _nw_protocol_disconnect_is_valid
+ _nw_protocol_disconnected
+ _nw_protocol_disconnected_is_valid
+ _nw_protocol_error
+ _nw_protocol_error_is_valid
+ _nw_protocol_finalize_output_frames
+ _nw_protocol_finalize_output_frames_is_valid
+ _nw_protocol_get_flow_id
+ _nw_protocol_get_input_frames
+ _nw_protocol_get_input_frames_is_valid
+ _nw_protocol_get_input_handler
+ _nw_protocol_get_local_endpoint
+ _nw_protocol_get_output_frames
+ _nw_protocol_get_output_frames_is_valid
+ _nw_protocol_get_output_handler
+ _nw_protocol_get_parameters
+ _nw_protocol_get_path
+ _nw_protocol_get_remote_endpoint
+ _nw_protocol_input_available
+ _nw_protocol_input_available_is_valid
+ _nw_protocol_input_finished
+ _nw_protocol_input_finished_is_valid
+ _nw_protocol_output_available
+ _nw_protocol_output_available_is_valid
+ _nw_protocol_output_finished
+ _nw_protocol_output_finished_is_valid
+ _nw_protocol_remove_input_handler
+ _nw_protocol_remove_input_handler_is_valid
+ _nw_protocol_reset
+ _nw_protocol_reset_is_valid
+ _nw_protocol_set_flow_id_from_protocol
+ _nw_protocol_set_input_handler
+ _nw_protocol_set_output_handler

```
