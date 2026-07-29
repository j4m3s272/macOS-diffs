## MetadataUtilities

> `/System/Library/PrivateFrameworks/MetadataUtilities.framework/Versions/A/MetadataUtilities`

```diff

-2400.22.400.0.0
-  __TEXT.__text: 0x54394
-  __TEXT.__auth_stubs: 0x1870
-  __TEXT.__objc_methlist: 0x47c
-  __TEXT.__const: 0x3cf6
-  __TEXT.__oslogstring: 0xf1f
-  __TEXT.__cstring: 0x70ea
+2418.4.13.404.0
+  __TEXT.__text: 0x59b84
+  __TEXT.__auth_stubs: 0x1a20
+  __TEXT.__objc_methlist: 0x494
+  __TEXT.__const: 0x3d5e
+  __TEXT.__cstring: 0x739e
+  __TEXT.__oslogstring: 0x1478
   __TEXT.__ustring: 0x9a
+  __TEXT.__gcc_except_tab: 0x18
   __TEXT.__dlopen_cstrs: 0x54
-  __TEXT.__unwind_info: 0x998
+  __TEXT.__unwind_info: 0xb38
   __TEXT.__objc_classname: 0xdc
-  __TEXT.__objc_methname: 0xfc2
-  __TEXT.__objc_methtype: 0x641
-  __TEXT.__objc_stubs: 0x8c0
-  __DATA_CONST.__got: 0x138
-  __DATA_CONST.__const: 0x11e0
+  __TEXT.__objc_methname: 0x102c
+  __TEXT.__objc_methtype: 0x6bb
+  __TEXT.__objc_stubs: 0x940
+  __DATA_CONST.__got: 0x150
+  __DATA_CONST.__const: 0x12a0
   __DATA_CONST.__objc_classlist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3c8
+  __DATA_CONST.__objc_selrefs: 0x3e8
   __DATA_CONST.__objc_superrefs: 0x58
   __DATA_CONST.__objc_arraydata: 0x370
-  __AUTH_CONST.__auth_got: 0xc40
+  __AUTH_CONST.__auth_got: 0xd20
   __AUTH_CONST.__auth_ptr: 0x70
-  __AUTH_CONST.__const: 0xf58
-  __AUTH_CONST.__cfstring: 0x5040
-  __AUTH_CONST.__objc_const: 0x1158
+  __AUTH_CONST.__const: 0x10a8
+  __AUTH_CONST.__cfstring: 0x5080
+  __AUTH_CONST.__objc_const: 0x1178
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH.__objc_data: 0x168
   __AUTH.__data: 0x58
   __AUTH.__thread_vars: 0x18
   __AUTH.__thread_bss: 0x28
-  __DATA.__objc_ivar: 0x144
-  __DATA.__data: 0x206f4
-  __DATA.__bss: 0x26c
-  __DATA.__common: 0x8d8
+  __DATA.__objc_ivar: 0x148
+  __DATA.__data: 0x20740
+  __DATA.__bss: 0x314
+  __DATA.__common: 0x868
   __DATA_DIRTY.__objc_data: 0x208
-  __DATA_DIRTY.__data: 0x169
-  __DATA_DIRTY.__common: 0x38
-  __DATA_DIRTY.__bss: 0x320
+  __DATA_DIRTY.__data: 0x170
+  __DATA_DIRTY.__bss: 0x2d8
+  __DATA_DIRTY.__common: 0xd0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/CoreNLP.framework/Versions/A/CoreNLP

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 27A67D0A-EBEB-38D8-A119-8EAAF3AFDEAF
-  Functions: 1217
-  Symbols:   2303
+  UUID: 0DFEA3CB-1A37-390A-956D-D956B8688AC6
+  Functions: 1391
+  Symbols:   2582
   CStrings:  0
 
Symbols:
+ -[_MDMutablePlistBytes initWithCapacity:owner:]
+ -[_MDMutablePlistBytes initWithCapacity:useMalloc:zone:owner:]
+ -[_MDMutablePlistBytes initWithCapacity:useMalloc:zone:owner:].cold.1
+ GCC_except_table0
+ MDFdTokenOwnerCreate.cold.1
+ MDFdTokenOwnerCreate.cold.2
+ MDFdTokenOwnerCreate.g_next_md_fd_token
+ MDFdTokenOwnerCreateForQuery.cold.1
+ MDFdTokenOwnerCreateForQuery.cold.2
+ MDFdTokenOwnerCreateForQuery.onceToken
+ MDFdTokenOwnerCreateForQuery.sLogDir
+ OBJC_IVAR_$__MDPlistBytes._owner
+ _CFAllocatorCreate
+ _CFDictionaryRemoveValue
+ _CFSetRemoveValue
+ _MDFdTokenEnabled.onceToken
+ _MDFdTokenEnabled.sTokenEnabled
+ _MDFdTokenOwnerCreate
+ _MDFdTokenOwnerCreateForQuery
+ _MDFdTokenOwnerGetToken
+ _MDFdTokenOwnerGetTypeID.__MDFdTokenOwnerClass
+ _MDFdTokenOwnerGetTypeID.onceToken
+ _MDMeCardHash
+ _MDNLCreateTokenArray
+ _NLTaggerCreate
+ _NLTaggerEnumerateTokens
+ _NLTaggerSetLocaleForRange
+ _NLTaggerSetString
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_9
+ __MDJournalReaderProcessWithBytes_block_invoke_2.15
+ __MDPlistBytesCreateMutableWithOwner
+ __MDStoreOIDArrayCreateMutableCopyWithOwner
+ __MDStoreOIDArrayCreateMutableWithOwner
+ __MDZoneAllocatorCreate
+ __Unwind_Resume
+ __ZNKSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEE4findIyEENS_21__hash_const_iteratorIPNS_11__hash_nodeIS2_PvEEEERKT_
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEE11__do_rehashILb1EEEvm
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEE13__move_assignERSG_NS_17integral_constantIbLb1EEE
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEE25__emplace_unique_key_argsIyJRKS6_EEENS4_INS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEEbEERKT_DpOT0_
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEE25__emplace_unique_key_argsIyJRS5_RyEEENS4_INS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEEbEERKT_DpOT0_
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEE25__emplace_unique_key_argsIyJS6_EEENS4_INS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEEbEERKT_DpOT0_
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEE4findIyEENS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEERKT_
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEE5clearEv
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEE8__rehashILb1EEEvm
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyNS_4pairIKyyEENS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS6_SA_S8_Lb1EEENS_9allocatorIS6_EEED2Ev
+ __ZSt28__throw_bad_array_new_lengthB9nqn210106v
+ ___MDFdTokenOwnerCreateForQuery_block_invoke
+ ___MDFdTokenOwnerFinalize
+ ___MDFdTokenOwnerInit
+ ___MDNLCreateTokenArray_block_invoke
+ ___MDQueryParserTeardown
+ ____MDFdTokenEnabled_block_invoke
+ ____MDFdTokenOwnerGetTypeID_block_invoke
+ ___block_descriptor_48_e8_32r_e22_v40?0{?={?=qq}Q}8^B32l
+ ___copy_helper_block_e8_32r
+ ___destroy_helper_block_e8_32r
+ ___fd_isAppleInternal_block_invoke
+ ___objc_personality_v0
+ ___query_zone_init_block_invoke
+ ___registerForCloning_block_invoke
+ ___sprintf_chk
+ __block_descriptor_tmp.19
+ __block_descriptor_tmp.196
+ __block_descriptor_tmp.198
+ __block_descriptor_tmp.205
+ __block_descriptor_tmp.206
+ __block_descriptor_tmp.45
+ __block_descriptor_tmp.49
+ __block_descriptor_tmp.539
+ __block_descriptor_tmp.541
+ __block_descriptor_tmp.545
+ __block_descriptor_tmp.612
+ __block_descriptor_tmp.621
+ __block_descriptor_tmp.626
+ __block_descriptor_tmp.629
+ __block_descriptor_tmp.644
+ __block_descriptor_tmp.648
+ __block_descriptor_tmp.652
+ __block_descriptor_tmp.656
+ __block_descriptor_tmp.660
+ __block_descriptor_tmp.664
+ __block_descriptor_tmp.668
+ __block_descriptor_tmp.672
+ __block_descriptor_tmp.676
+ __block_descriptor_tmp.680
+ __block_descriptor_tmp.693
+ __block_descriptor_tmp.697
+ __block_descriptor_tmp.701
+ __block_descriptor_tmp.705
+ __block_descriptor_tmp.76
+ __block_literal_global.113
+ __block_literal_global.133
+ __block_literal_global.135
+ __block_literal_global.16
+ __block_literal_global.208
+ __block_literal_global.51
+ __block_literal_global.614
+ __block_literal_global.624
+ __block_literal_global.628
+ __block_literal_global.631
+ __block_literal_global.86
+ __fd_cancel_pending_unlink
+ __fd_disable_preallocate
+ __fd_enable_preallocate
+ __fd_forbid_write
+ __fd_permit_write
+ __fd_unlink_with_origin
+ __get_proximities_block_invoke.197
+ __mach_vm_allocate_with_owner
+ __mach_vm_deallocate
+ __md_fd_token_resolve_fd
+ __md_fd_token_valid
+ __md_fd_token_write
+ __md_log_release_fd
+ __md_log_retain_fd
+ __md_utf8_cstr
+ __rescheduleAutomaticCooldown_Locked_block_invoke.625
+ _cleanup_prefix
+ _confstr
+ _copyFileIfTargetWritable
+ _copyFileNoClone
+ _copyFileNoFallback
+ _fchmodat
+ _fd_assert_not_unlinked
+ _fd_chmod
+ _fd_close_inactive
+ _fd_cooldown
+ _fd_copyfile
+ _fd_copyfile_change_guard_and_update_assertion
+ _fd_copyfile_no_fallback
+ _fd_create_sibling
+ _fd_create_sibling_protected
+ _fd_create_sibling_with_prefix
+ _fd_create_sibling_with_prefix_protected
+ _fd_create_sibling_with_suffix
+ _fd_create_sibling_with_suffix_protected
+ _fd_drop_assertion
+ _fd_dump
+ _fd_dup
+ _fd_error_callback
+ _fd_fastpromote
+ _fd_flags
+ _fd_get_no_cache
+ _fd_guarded_mmap
+ _fd_guarded_munmap
+ _fd_hold_assertion
+ _fd_invalidate
+ _fd_isAppleInternal
+ _fd_lseek
+ _fd_make_readonly
+ _fd_mark_purgable
+ _fd_no_cache
+ _fd_parent_fd
+ _fd_protection_class
+ _fd_read_advise
+ _fd_rename
+ _fd_rename_over_and_release
+ _fd_reparent
+ _fd_retain
+ _fd_set_error_callback
+ _fd_system_status_busy
+ _fd_system_status_set_busy
+ _fd_transfer_assertion
+ _fd_truncate_and_make_readonly
+ _fd_unlink
+ _fd_update_assertion
+ _fd_validfs
+ _fd_warmup
+ _fd_write
+ _fd_zero_fill_on_sync
+ _fd_zero_truncate
+ _freeQueue
+ _freeSemaphore
+ _gCPUCount
+ _gMDFdTokenOwnerTypeID
+ _gQueryParserInitLock
+ _g_md_token_map
+ _g_md_token_map_lock
+ _guarded_write_np
+ _init_parser.cold.1
+ _kCIQueryZoneAllocator
+ _kNLTagSchemeLemma
+ _kNLTagSchemeNamedEntity
+ _kNLTagSchemeTokenType
+ _localtime
+ _mach_make_memory_entry_64
+ _mach_memory_entry_ownership
+ _mach_port_deallocate
+ _mach_vm_allocate_with_owner.cold.1
+ _mach_vm_deallocate
+ _mach_vm_map
+ _malloc_set_zone_name
+ _malloc_zone_free
+ _map_guard_lock
+ _md_fd_token_write.cold.1
+ _md_fd_token_write.cold.2
+ _md_fd_token_write.cold.3
+ _md_fd_token_write.s_md_fd_lock
+ _objc_msgSend$allValues
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$initWithCapacity:owner:
+ _objc_msgSend$initWithCapacity:useMalloc:zone:owner:
+ _prot_write
+ _prot_write_guarded
+ _queryZone
+ _query_zone_init
+ _registerForCloning
+ _rename_prefix
+ _renameat
+ _renameatx_np
+ _sTotal
+ _strerror
+ _strftime
+ _strlcat
+ _sync_invalidate_fd
+ _sync_invalidate_mapping
+ _sysctl
+ _timespec_get
+ _unregisterForCloning
+ _utf8_encodelen
+ _x_unlinkat
+ _zone_allocate
+ _zone_deallocate
+ _zone_preferredSize
+ _zone_reallocate
+ fd_assert_not_unlinked.cold.1
+ fd_copyfile_change_guard_and_update_assertion.cold.1
+ fd_create_sibling_protected.cold.1
+ fd_drop_assertion.cold.1
+ fd_drop_assertion.cold.2
+ fd_dump.cold.1
+ fd_error_callback.cold.1
+ fd_fastpromote.cold.1
+ fd_hold_assertion.cold.1
+ fd_hold_assertion.cold.2
+ fd_invalidate.cold.1
+ fd_isAppleInternal.cold.1
+ fd_isAppleInternal.internal
+ fd_isAppleInternal.onceToken
+ fd_make_readonly.cold.1
+ fd_write.cold.1
+ parse_mobile_journal.cold.1
+ query_zone_init.cold.1
+ query_zone_init.onceToken
+ registerForCloning.allow_TM_NoCOW
+ registerForCloning.cold.1
+ registerForCloning.once
- -[_MDMutablePlistBytes initWithCapacity:useMalloc:zone:].cold.1
- __ZN13MDTriePayload17initMDTriePayloadEPKhjjdb
- __ZNKSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE4findIyEENS_21__hash_const_iteratorIPNS_11__hash_nodeIS2_PvEEEERKT_
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE11__do_rehashILb1EEEvm
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE13__move_assignERSD_NS_17integral_constantIbLb1EEE
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE25__emplace_unique_key_argsIyJNS_4pairIKyyEEEEENSF_INS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEEbEERKT_DpOT0_
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE25__emplace_unique_key_argsIyJRKNS_4pairIKyyEEEEENSF_INS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEEbEERKT_DpOT0_
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE25__emplace_unique_key_argsIyJRKyRyEEENS_4pairINS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEEbEERKT_DpOT0_
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE4findIyEENS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEERKT_
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE5clearEv
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE8__rehashILb1EEEvm
- __ZNSt3__112__hash_tableINS_17__hash_value_typeIyyEENS_22__unordered_map_hasherIyS2_NS_4hashIyEENS_8equal_toIyEELb1EEENS_21__unordered_map_equalIyS2_S7_S5_Lb1EEENS_9allocatorIS2_EEED2Ev
- __ZSt28__throw_bad_array_new_lengthB8nn200100v
- ____init_parser_block_invoke
- ___init_parser_block_invoke.cold.1
- __block_descriptor_tmp.13
- __block_descriptor_tmp.193
- __block_descriptor_tmp.195
- __block_descriptor_tmp.199
- __block_descriptor_tmp.203
- __block_descriptor_tmp.42
- __block_descriptor_tmp.43
- __block_descriptor_tmp.535
- __block_descriptor_tmp.540
- __block_descriptor_tmp.542
- __block_descriptor_tmp.546
- __block_descriptor_tmp.613
- __block_descriptor_tmp.623
- __block_descriptor_tmp.627
- __block_descriptor_tmp.630
- __block_descriptor_tmp.645
- __block_descriptor_tmp.649
- __block_descriptor_tmp.653
- __block_descriptor_tmp.657
- __block_descriptor_tmp.661
- __block_descriptor_tmp.665
- __block_descriptor_tmp.669
- __block_descriptor_tmp.673
- __block_descriptor_tmp.677
- __block_descriptor_tmp.681
- __block_descriptor_tmp.694
- __block_descriptor_tmp.698
- __block_descriptor_tmp.702
- __block_descriptor_tmp.706
- __block_descriptor_tmp.73
- __block_literal_global.108
- __block_literal_global.128
- __block_literal_global.130
- __block_literal_global.205
- __block_literal_global.45
- __block_literal_global.615
- __block_literal_global.625
- __block_literal_global.629
- __block_literal_global.632
- __block_literal_global.85
- __get_proximities_block_invoke.194
- __rescheduleAutomaticCooldown_Locked_block_invoke.626
- _init_parser.once
- copyObject.cold.23

```
