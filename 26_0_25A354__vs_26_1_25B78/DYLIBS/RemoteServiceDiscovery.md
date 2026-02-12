## RemoteServiceDiscovery

> `/System/Library/PrivateFrameworks/RemoteServiceDiscovery.framework/Versions/A/RemoteServiceDiscovery`

```diff

-202.0.1.0.0
-  __TEXT.__text: 0xef50
-  __TEXT.__auth_stubs: 0x880
-  __TEXT.__objc_methlist: 0x36c
+202.40.12.0.0
+  __TEXT.__text: 0x10138
+  __TEXT.__auth_stubs: 0x900
+  __TEXT.__objc_methlist: 0x4a0
   __TEXT.__const: 0xa8
-  __TEXT.__cstring: 0x12bc
-  __TEXT.__gcc_except_tab: 0x3bc
-  __TEXT.__oslogstring: 0x1bbc
-  __TEXT.__unwind_info: 0x500
-  __TEXT.__objc_classname: 0x99
-  __TEXT.__objc_methname: 0x94d
-  __TEXT.__objc_methtype: 0x169
-  __TEXT.__objc_stubs: 0x760
-  __DATA_CONST.__got: 0xe8
+  __TEXT.__cstring: 0x136a
+  __TEXT.__gcc_except_tab: 0x3e8
+  __TEXT.__oslogstring: 0x1c9e
+  __TEXT.__unwind_info: 0x550
+  __TEXT.__objc_classname: 0xbe
+  __TEXT.__objc_methname: 0xa99
+  __TEXT.__objc_methtype: 0x1fb
+  __TEXT.__objc_stubs: 0x900
+  __DATA_CONST.__got: 0x100
   __DATA_CONST.__const: 0xf8
-  __DATA_CONST.__objc_classlist: 0x30
+  __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_catlist: 0x8
+  __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x218
-  __DATA_CONST.__objc_superrefs: 0x30
-  __AUTH_CONST.__auth_got: 0x450
+  __DATA_CONST.__objc_selrefs: 0x288
+  __DATA_CONST.__objc_superrefs: 0x38
+  __AUTH_CONST.__auth_got: 0x490
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x7e0
-  __AUTH_CONST.__objc_const: 0xb68
-  __DATA.__objc_ivar: 0xbc
+  __AUTH_CONST.__const: 0x920
+  __AUTH_CONST.__cfstring: 0x20
+  __AUTH_CONST.__objc_const: 0xd90
+  __DATA.__objc_ivar: 0xcc
+  __DATA.__data: 0x60
   __DATA.__bss: 0x10
-  __DATA_DIRTY.__objc_data: 0x1e0
+  __DATA_DIRTY.__objc_data: 0x230
   __DATA_DIRTY.__bss: 0x50
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libFDR.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 16263EC3-BBEB-3CC4-9C20-0B77AE5404E1
-  Functions: 450
-  Symbols:   935
+  UUID: 3D7DAE11-4705-320D-B9DA-740D6ED35813
+  Functions: 484
+  Symbols:   1010
   CStrings:  0
 
Symbols:
+ +[RemoteDeviceQuery wildcard]
+ -[OS_remote_device(RemoteDeviceCommon) copyProperty:allowSensitive:]
+ -[OS_remote_device(RemoteDeviceCommon) device_alias]
+ -[OS_remote_device(RemoteDeviceCommon) device_name]
+ -[OS_remote_device(RemoteDeviceCommon) hasServiceWithName:peerMessage:]
+ -[OS_remote_device(RemoteDeviceCommon) hasServiceWithName:peerMessage:].cold.1
+ -[RemoteDeviceQuery availableService]
+ -[RemoteDeviceQuery dealloc]
+ -[RemoteDeviceQuery description]
+ -[RemoteDeviceQuery init]
+ -[RemoteDeviceQuery matches:forMessage:log:]
+ -[RemoteDeviceQuery name]
+ -[RemoteDeviceQuery setAvailableService:]
+ -[RemoteDeviceQuery setName:]
+ -[RemoteDeviceQuery setType:]
+ -[RemoteDeviceQuery setUuid:]
+ -[RemoteDeviceQuery type]
+ -[RemoteDeviceQuery uuid]
+ -[SocketRemoteXpcProxy activate].cold.1
+ -[SocketRemoteXpcProxy activate].cold.2
+ GCC_except_table101
+ GCC_except_table106
+ GCC_except_table110
+ GCC_except_table141
+ GCC_except_table146
+ GCC_except_table187
+ GCC_except_table223
+ GCC_except_table225
+ GCC_except_table391
+ GCC_except_table74
+ GCC_except_table76
+ GCC_except_table85
+ GCC_except_table87
+ GCC_except_table94
+ GCC_except_table96
+ OBJC_IVAR_$_RemoteDeviceQuery._availableService
+ OBJC_IVAR_$_RemoteDeviceQuery._name
+ OBJC_IVAR_$_RemoteDeviceQuery._type
+ OBJC_IVAR_$_RemoteDeviceQuery._uuid
+ _OBJC_CLASS_$_NSString
+ _OBJC_CLASS_$_RemoteDeviceQuery
+ _OBJC_METACLASS_$_RemoteDeviceQuery
+ __OBJC_$_CLASS_METHODS_RemoteDeviceQuery
+ __OBJC_$_INSTANCE_METHODS_OS_remote_device(RemoteDeviceCommon)
+ __OBJC_$_INSTANCE_METHODS_RemoteDeviceQuery
+ __OBJC_$_INSTANCE_VARIABLES_RemoteDeviceQuery
+ __OBJC_$_PROP_LIST_RemoteDeviceCommon
+ __OBJC_$_PROP_LIST_RemoteDeviceQuery
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_RemoteDeviceCommon
+ __OBJC_$_PROTOCOL_METHOD_TYPES_RemoteDeviceCommon
+ __OBJC_CLASS_PROTOCOLS_$_OS_remote_device(RemoteDeviceCommon)
+ __OBJC_CLASS_RO_$_RemoteDeviceQuery
+ __OBJC_LABEL_PROTOCOL_$_RemoteDeviceCommon
+ __OBJC_METACLASS_RO_$_RemoteDeviceQuery
+ __OBJC_PROTOCOL_$_RemoteDeviceCommon
+ ___CFConstantStringClassReference
+ ____remote_device_browse_matching_common_block_invoke
+ ___block_descriptor_40_e8_32bs_e29_v20?0"OS_remote_device"8B16l
+ ___block_descriptor_40_e8_32bs_e47_q24?0"OS_remote_device"8"OS_remote_device"16l
+ ___block_descriptor_40_e8_32bs_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs48bs_e29_v20?0"OS_remote_device"8B16l
+ ___block_descriptor_57_e8_32s40s48bs_e29_v20?0"OS_remote_device"8B16l
+ ___copy_helper_block_e8_32s40b48b
+ ___remote_device_browse_matching_common_block_invoke.419
+ ___remote_device_browse_matching_common_block_invoke.419.cold.1
+ ___remote_device_browse_matching_common_block_invoke.419.cold.2
+ ___remote_device_browse_matching_common_block_invoke.cold.1
+ ___remote_device_browse_matching_common_block_invoke.cold.2
+ ___remote_device_browse_present_matching_block_invoke
+ ___remote_device_comparator_cast_block_invoke
+ ___remote_device_start_browsing_block_invoke.412
+ ___remote_device_start_browsing_block_invoke.412.cold.1
+ ___remote_service_accept_block_invoke.426
+ ___remote_service_connect_socket_impl_block_invoke.376
+ ___remote_service_connect_socket_impl_block_invoke.377
+ ___remote_service_connect_socket_impl_block_invoke.cold.7
+ __block_literal_global.275
+ __block_literal_global.305
+ __block_literal_global.310
+ __block_literal_global.313
+ __block_literal_global.319
+ __block_literal_global.322
+ __block_literal_global.325
+ __block_literal_global.329
+ __block_literal_global.358
+ __block_literal_global.361
+ __block_literal_global.388
+ __block_literal_global.391
+ __block_literal_global.394
+ __block_literal_global.414
+ __block_literal_global.431
+ __remote_device_browse_matching_common
+ __remote_device_create_from_client_description_block_invoke.398
+ __remote_service_listen_with_device_block_invoke.280
+ __remote_socket_poll_connect_async_block_invoke.1.cold.1
+ __remote_socket_poll_connect_async_block_invoke.4
+ __remote_socket_poll_connect_async_block_invoke.5
+ __remote_socket_poll_connect_async_block_invoke.5.cold.1
+ __remote_socket_poll_connect_async_block_invoke.5.cold.2
+ __xpc_dictionary_set_device_type_with_str
+ __xpc_dictionary_set_uuid_with_str
+ _malloc_type_calloc
+ _objc_enumerationMutation
+ _objc_msgSend$availableService
+ _objc_msgSend$copyProperty:allowSensitive:
+ _objc_msgSend$countByEnumeratingWithState:objects:count:
+ _objc_msgSend$device_alias
+ _objc_msgSend$device_name
+ _objc_msgSend$hasServiceWithName:peerMessage:
+ _objc_msgSend$matches:forMessage:log:
+ _objc_msgSend$name
+ _objc_msgSend$setAvailableService:
+ _objc_msgSend$setName:
+ _objc_msgSend$sortUsingComparator:
+ _objc_msgSend$stringWithFormat:
+ _objc_msgSend$wildcard
+ _objc_unsafeClaimAutoreleasedReturnValue
+ _remote_device_browse_matching_common.cold.1
+ _remote_device_browse_present_matching
+ _remote_device_copy_device_matching
+ _remote_device_matches
+ _strcasestr
+ _strtoull
+ _uuid_compare
+ _uuid_parse
+ _uuid_unparse
+ _xpc_dictionary_set_uuid_with_str.cold.1
+ remote_device_copy_device_matching.cold.1
+ remote_device_copy_device_matching.cold.2
+ remote_socket_poll_connect_async.cold.2
- GCC_except_table100
- GCC_except_table113
- GCC_except_table133
- GCC_except_table142
- GCC_except_table178
- GCC_except_table214
- GCC_except_table216
- GCC_except_table382
- GCC_except_table78
- GCC_except_table80
- GCC_except_table84
- GCC_except_table86
- GCC_except_table88
- GCC_except_table90
- GCC_except_table95
- __OBJC_$_INSTANCE_METHODS_OS_remote_device
- __OBJC_$_PROP_LIST_OS_remote_device
- ___block_descriptor_56_e8_32s40s48bs_e29_v20?0"OS_remote_device"8B16l
- ___remote_device_start_browsing_block_invoke.399
- ___remote_device_start_browsing_block_invoke.399.cold.1
- ___remote_service_accept_block_invoke.404
- ___remote_service_connect_socket_impl_block_invoke.363
- ___remote_service_connect_socket_impl_block_invoke.364
- __block_literal_global.261
- __block_literal_global.292
- __block_literal_global.297
- __block_literal_global.300
- __block_literal_global.303
- __block_literal_global.306
- __block_literal_global.309
- __block_literal_global.312
- __block_literal_global.345
- __block_literal_global.348
- __block_literal_global.375
- __block_literal_global.378
- __block_literal_global.381
- __block_literal_global.401
- __block_literal_global.409
- __remote_device_create_from_client_description_block_invoke.385
- __remote_device_start_browsing_matching_block_invoke.230
- __remote_device_start_browsing_matching_block_invoke.230.cold.1
- __remote_device_start_browsing_matching_block_invoke.230.cold.2
- __remote_device_start_browsing_matching_block_invoke.230.cold.3
- __remote_device_start_browsing_matching_block_invoke.cold.2
- __remote_service_listen_with_device_block_invoke.267
- __remote_socket_poll_connect_async_block_invoke.2
- __remote_socket_poll_connect_async_block_invoke.2.cold.1
- __remote_socket_poll_connect_async_block_invoke.2.cold.2
- __remote_socket_poll_connect_async_block_invoke.cold.1
- remote_device_copy_device_with_name.cold.1
- remote_device_copy_device_with_name.cold.2
- remote_device_copy_device_with_uuid.cold.1
- remote_device_copy_device_with_uuid.cold.2
- remote_device_start_browsing_matching.cold.1

```
