## APFS

> `/System/Library/PrivateFrameworks/APFS.framework/Versions/A/APFS`

```diff

-2632.80.1.0.1
-  __TEXT.__text: 0x561d8
-  __TEXT.__auth_stubs: 0xd10
-  __TEXT.__const: 0x8490
-  __TEXT.__cstring: 0xe413
-  __TEXT.__oslogstring: 0x1114
+2811.101.1.0.0
+  __TEXT.__text: 0x58b10
+  __TEXT.__auth_stubs: 0xdc0
+  __TEXT.__const: 0x85b0
+  __TEXT.__cstring: 0xebd0
+  __TEXT.__oslogstring: 0x17be
   __TEXT.__gcc_except_tab: 0x1c
-  __TEXT.__unwind_info: 0x9b0
-  __DATA_CONST.__got: 0x78
-  __DATA_CONST.__const: 0x508
-  __AUTH_CONST.__auth_got: 0x690
-  __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x3a0
-  __AUTH_CONST.__cfstring: 0x1360
-  __DATA.__data: 0xb8
+  __TEXT.__unwind_info: 0x9f0
+  __DATA_CONST.__got: 0x88
+  __DATA_CONST.__const: 0x520
+  __AUTH_CONST.__auth_got: 0x6e8
+  __AUTH_CONST.__auth_ptr: 0x28
+  __AUTH_CONST.__const: 0x400
+  __AUTH_CONST.__cfstring: 0x14c0
+  __DATA.__data: 0xc0
   __DATA.__bss: 0x60
   __DATA.__common: 0x420
-  __DATA_DIRTY.__data: 0x168
+  __DATA_DIRTY.__data: 0x148
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libutil.dylib
-  UUID: 8010C20B-559E-3505-9412-C217A769354D
-  Functions: 868
-  Symbols:   1189
+  UUID: 86DD0616-A944-3596-8742-36F86E537A74
+  Functions: 940
+  Symbols:   1285
   CStrings:  0
 
Symbols:
+ APFSPurgeExtentIteratorCopyState.cold.1
+ APFSPurgeExtentIteratorCopyState.cold.2
+ APFSPurgeExtentIteratorCreate.cold.1
+ APFSPurgeExtentIteratorCreate.cold.10
+ APFSPurgeExtentIteratorCreate.cold.2
+ APFSPurgeExtentIteratorCreate.cold.3
+ APFSPurgeExtentIteratorCreate.cold.4
+ APFSPurgeExtentIteratorCreate.cold.5
+ APFSPurgeExtentIteratorCreate.cold.6
+ APFSPurgeExtentIteratorCreate.cold.7
+ APFSPurgeExtentIteratorCreate.cold.8
+ APFSPurgeExtentIteratorCreate.cold.9
+ APFSPurgeExtentIteratorCreateWithState.cold.1
+ APFSPurgeExtentIteratorCreateWithState.cold.10
+ APFSPurgeExtentIteratorCreateWithState.cold.11
+ APFSPurgeExtentIteratorCreateWithState.cold.12
+ APFSPurgeExtentIteratorCreateWithState.cold.13
+ APFSPurgeExtentIteratorCreateWithState.cold.14
+ APFSPurgeExtentIteratorCreateWithState.cold.15
+ APFSPurgeExtentIteratorCreateWithState.cold.2
+ APFSPurgeExtentIteratorCreateWithState.cold.3
+ APFSPurgeExtentIteratorCreateWithState.cold.4
+ APFSPurgeExtentIteratorCreateWithState.cold.5
+ APFSPurgeExtentIteratorCreateWithState.cold.6
+ APFSPurgeExtentIteratorCreateWithState.cold.7
+ APFSPurgeExtentIteratorCreateWithState.cold.8
+ APFSPurgeExtentIteratorCreateWithState.cold.9
+ APFSPurgeExtentIteratorIterate.cold.1
+ APFSPurgeExtentIteratorIterate.cold.2
+ _APFSPurgeExtentIteratorCopyState
+ _APFSPurgeExtentIteratorCreate
+ _APFSPurgeExtentIteratorCreateWithState
+ _APFSPurgeExtentIteratorDestroy
+ _APFSPurgeExtentIteratorIterate
+ _CFSetAddValue
+ _CFSetContainsValue
+ _CFSetCreateMutable
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ __APFSPurgeExtentIteratorAssertValid.cold.1
+ __APFSPurgeExtentIteratorAssertValid.cold.2
+ __APFSPurgeExtentIteratorAssertValid.cold.3
+ __APFSPurgeExtentIteratorAssertValid.cold.4
+ __APFSPurgeExtentIteratorAssertValid.cold.5
+ __APFSPurgeExtentIteratorCreate.cold.1
+ __APFSPurgeExtentIteratorCreate.cold.10
+ __APFSPurgeExtentIteratorCreate.cold.2
+ __APFSPurgeExtentIteratorCreate.cold.3
+ __APFSPurgeExtentIteratorCreate.cold.4
+ __APFSPurgeExtentIteratorCreate.cold.5
+ __APFSPurgeExtentIteratorCreate.cold.6
+ __APFSPurgeExtentIteratorCreate.cold.7
+ __APFSPurgeExtentIteratorCreate.cold.8
+ __APFSPurgeExtentIteratorCreate.cold.9
+ __Block_object_assign
+ __Block_object_dispose
+ __NSConcreteStackBlock
+ ___APFSPurgeExtentIteratorAssertValid
+ ___APFSPurgeExtentIteratorCreate
+ ___APFSPurgeExtentIteratorIterate_block_invoke
+ ___assert_rtn
+ ___copy_helper_block_8_32b
+ ___destroy_helper_block_8_32b
+ ___iterate_purge_directory_block_invoke
+ __block_descriptor_tmp.173
+ __block_descriptor_tmp.217
+ __include_codes_in_dsym
+ __os_assert_log
+ __os_crash
+ _cf_dict_get_value
+ _cf_unwrap_uint64
+ _ffsctl
+ _fgetattrlist
+ _free_purgeable_extents_iterator
+ _fts_read_fd_
+ _fts_set
+ _get_purgeable_extents_state
+ _inloc_cmp
+ _iterate_purge
+ _kAPFSPurgeExtentIteratorBatchSize
+ _kAPFSPurgeExtentIteratorOptions
+ _kAPFSPurgeExtentIteratorUrgency
+ _kCFTypeSetCallBacks
+ _lookup_jobj_ext
+ _make_purgeable_extents_iterator
+ _oc_finish_async_read
+ _set_purgeable_extents_state
+ _spaceman_info_internal
+ fd_is_eapfs.req
+ get_urgencies.MAP
+ iterate_purge.cold.1
+ iterate_purge.cold.2
- _apfs_cstrncmp
- _btree_node_copy
- _fd_dev_hint
- _fd_dev_hint_flush
- _lookup_jobj_in_snap
- _obj_exchange_phys

```
