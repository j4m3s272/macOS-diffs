## RemoteHID

> `/System/Library/PrivateFrameworks/RemoteHID.framework/Versions/A/RemoteHID`

```diff

-207.0.0.0.0
-  __TEXT.__text: 0xbab8
-  __TEXT.__auth_stubs: 0x4a0
-  __TEXT.__objc_methlist: 0x524
+207.40.2.0.0
+  __TEXT.__text: 0xb940
+  __TEXT.__auth_stubs: 0x4d0
+  __TEXT.__objc_methlist: 0x540
   __TEXT.__const: 0x270
-  __TEXT.__gcc_except_tab: 0x668
-  __TEXT.__cstring: 0x4fc
-  __TEXT.__oslogstring: 0x942
-  __TEXT.__unwind_info: 0x368
-  __TEXT.__objc_classname: 0x72
-  __TEXT.__objc_methname: 0xdcb
-  __TEXT.__objc_methtype: 0x4b3
-  __TEXT.__objc_stubs: 0xe80
+  __TEXT.__gcc_except_tab: 0x61c
+  __TEXT.__cstring: 0x5a2
+  __TEXT.__oslogstring: 0x960
+  __TEXT.__unwind_info: 0x378
+  __TEXT.__objc_classname: 0x74
+  __TEXT.__objc_methname: 0xe01
+  __TEXT.__objc_methtype: 0x50a
+  __TEXT.__objc_stubs: 0xf40
   __DATA_CONST.__got: 0x80
-  __DATA_CONST.__const: 0x138
+  __DATA_CONST.__const: 0x178
   __DATA_CONST.__objc_classlist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3e8
+  __DATA_CONST.__objc_selrefs: 0x410
   __DATA_CONST.__objc_superrefs: 0x28
-  __AUTH_CONST.__auth_got: 0x268
-  __AUTH_CONST.__const: 0x3f0
+  __AUTH_CONST.__auth_got: 0x280
+  __AUTH_CONST.__const: 0x490
   __AUTH_CONST.__cfstring: 0x240
-  __AUTH_CONST.__objc_const: 0x830
+  __AUTH_CONST.__objc_const: 0x880
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH.__objc_data: 0xf0
   __AUTH.__data: 0x10
-  __DATA.__objc_ivar: 0x78
+  __DATA.__objc_ivar: 0x84
   __DATA.__bss: 0x18
   __DATA_DIRTY.__objc_data: 0xa0
   __DATA_DIRTY.__bss: 0x10

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7F6FC42E-E47C-3207-9411-871748AC6D5A
-  Functions: 343
-  Symbols:   707
+  UUID: 59A102D8-F452-39FA-85BA-61ABDF5E769B
+  Functions: 344
+  Symbols:   726
   CStrings:  0
 
Symbols:
+ -[HIDRemoteDeviceServer _disconnectEndpointID:]
+ -[HIDRemoteDeviceServer disconnectEndpointID:]
+ -[HIDRemoteDeviceServer getEndpoint:]
+ -[HIDRemoteEndpoint _removeDeviceID:]
+ -[HIDRemoteEndpoint _removeDeviceID:].cold.1
+ -[HIDRemoteEndpoint logRemovedDevice:]
+ GCC_except_table1
+ GCC_except_table14
+ GCC_except_table17
+ GCC_except_table22
+ GCC_except_table25
+ GCC_except_table26
+ GCC_except_table5
+ GCC_except_table68
+ GCC_except_table69
+ GCC_except_table72
+ GCC_except_table73
+ OBJC_IVAR_$_HIDRemoteDeviceAACPServer._stateHandler
+ OBJC_IVAR_$_HIDRemoteDeviceServer._lock
+ OBJC_IVAR_$_HIDRemoteEndpoint._lock
+ __37-[HIDRemoteEndpoint removeAllDevices]_block_invoke.117
+ __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.176.cold.1
+ __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.176.cold.2
+ __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.177
+ __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.182
+ __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.182.cold.1
+ __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.182.cold.2
+ __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.182.cold.3
+ __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.186
+ __64-[HIDRemoteDeviceAACPServer btSessionEventHandler:event:result:]_block_invoke.33
+ ___37-[HIDRemoteDeviceAACPServer activate]_block_invoke
+ ___block_descriptor_32_e32_v32?0"HIDRemoteDevice"8Q16^B24l
+ ___block_descriptor_32_e34_v32?0"HIDRemoteEndpoint"8Q16^B24l
+ ___block_descriptor_40_e8_32s_e34_v32?0"HIDRemoteEndpoint"8Q16^B24l
+ ___block_descriptor_40_e8_32s_e42_v32?0"NSNumber"8"HIDRemoteDevice"16^B24l
+ ___block_descriptor_40_ea8_32r_e34_v32?0"HIDRemoteEndpoint"8Q16^B24l
+ ___block_descriptor_40_ea8_32s_e103_^{os_state_data_s=I(?=b32I){os_state_data_decoder_s=[64c][64c]}[64c][0C]}16?0^{os_state_hints_s=I*II}8l
+ ___block_descriptor_40_ea8_32s_e34_v32?0"HIDRemoteEndpoint"8Q16^B24l
+ __block_literal_global.162
+ _objc_msgSend$_disconnectEndpointID:
+ _objc_msgSend$_removeDeviceID:
+ _objc_msgSend$allValues
+ _objc_msgSend$copy
+ _objc_msgSend$disconnectEndpointID:
+ _objc_msgSend$getEndpoint:
+ _objc_msgSend$logRemovedDevice:
+ _objc_msgSend$removeObjectForKey:
+ _objc_msgSend$stateHandler:
+ _os_state_add_handler
+ _os_state_remove_handler
+ _os_unfair_recursive_lock_lock_with_options
+ _os_unfair_recursive_lock_unlock
- -[HIDAACPRemoteEndpoint removeDevice:]
- -[HIDRemoteDeviceServer disconnectEndpoint:]
- -[HIDRemoteEndpoint removeDevice:]
- -[HIDRemoteEndpoint removeDevice:].cold.1
- GCC_except_table15
- GCC_except_table2
- GCC_except_table20
- GCC_except_table23
- GCC_except_table24
- GCC_except_table34
- GCC_except_table63
- GCC_except_table64
- GCC_except_table66
- GCC_except_table70
- GCC_except_table74
- GCC_except_table75
- GCC_except_table9
- __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.166
- __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.166.cold.1
- __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.166.cold.2
- __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.167
- __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.172
- __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.172.cold.1
- __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.172.cold.2
- __62-[HIDRemoteDeviceServer createRemoteDevice:deviceID:property:]_block_invoke.172.cold.3
- __64-[HIDRemoteDeviceAACPServer btSessionEventHandler:event:result:]_block_invoke.32
- ___28-[HIDRemoteEndpoint devices]_block_invoke
- ___block_descriptor_40_e8_32s_e15_v32?0816^B24l
- ___block_descriptor_40_ea8_32s_e15_v32?0816^B24l
- ___block_descriptor_48_ea8_32r40r_e15_v32?0816^B24l
- ___copy_helper_block_ea8_32r40r
- ___destroy_helper_block_ea8_32r40r
- _objc_alloc_init
- _objc_msgSend$disconnectEndpoint:
- _objc_msgSend$removeDevice:
- _objc_msgSend$unsignedLongLongValue

```
