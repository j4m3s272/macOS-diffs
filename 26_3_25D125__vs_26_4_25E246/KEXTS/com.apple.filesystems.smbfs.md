## com.apple.filesystems.smbfs

> `com.apple.filesystems.smbfs`

```diff

-532.80.3.0.0
-  __TEXT.__const: 0xbe5
+538.100.12.0.0
+  __TEXT.__const: 0xc25
   __TEXT.__cstring: 0x489d
-  __TEXT.__os_log: 0x15e62
-  __TEXT_EXEC.__text: 0x7e550
+  __TEXT.__os_log: 0x15eca
+  __TEXT_EXEC.__text: 0x7c634
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xdf8
   __DATA.__bss: 0x106c

   __DATA_CONST.__const: 0x78
   __DATA_CONST.__kalloc_type: 0x4d80
   __DATA_CONST.__kalloc_var: 0x460
-  UUID: 3D656905-7A30-341C-832B-E9635025B4F7
-  Functions: 763
-  Symbols:   3734
+  UUID: 7B1989CE-2419-3156-A8BE-CA372DC53561
+  Functions: 765
+  Symbols:   3737
   CStrings:  0
 
Symbols:
+ AddRemoveByteRangeLockEntry.kalloc_type_view_6272
+ AddRemoveByteRangeLockEntry.kalloc_type_view_6321
+ _OUTLINED_FUNCTION_0
+ nsmb_dev_ioctl._os_log_fmt.16
+ nsmb_dev_ioctl._os_log_fmt.18
+ nsmb_dev_ioctl._os_log_fmt.31
+ nsmb_dev_open_nolock._os_log_fmt.12
+ smb1_treeconnect_internal._os_log_fmt.30
+ smb1_treeconnect_internal._os_log_fmt.31
+ smb2_mc_add_new_interface_info_to_list._os_log_fmt.46
+ smb2_mc_add_new_interface_info_to_list.kalloc_type_view_1483
+ smb2_mc_release_connection_list.kalloc_type_view_1815
+ smb2_mc_release_interface.kalloc_type_view_1829
+ smb2_mc_release_interface.kalloc_type_view_1844
+ smb2_mc_remove_nic_if_unused._os_log_fmt.41
+ smb2_mc_remove_nic_if_unused.kalloc_type_view_975
+ smb2_mc_sockaddr_cmp._os_log_fmt.48
+ smb2_mc_update_con_list._os_log_fmt.47
+ smb2_mc_update_con_list.kalloc_type_view_1652
+ smb2_mc_update_info_with_ip.kalloc_type_view_1999
+ smb2_mc_update_new_connection._os_log_fmt.50
+ smb2_rq_decompress_read._os_log_fmt.98
+ smb2_sign._os_log_fmt.104
+ smb2_verify._os_log_fmt.107
+ smb2fs_smb_qpathinfo.kalloc_type_view_9585
+ smb2fs_smb_qpathinfo.kalloc_type_view_9627
+ smb2fs_smb_qstreaminfo.kalloc_type_view_9710
+ smb2fs_smb_qstreaminfo.kalloc_type_view_9781
+ smb2fs_smb_query_network_interface_info.kalloc_type_view_11017
+ smb2fs_smb_query_network_interface_info.kalloc_type_view_11068
+ smb2fs_smb_rename.kalloc_type_view_9919
+ smb2fs_smb_rename.kalloc_type_view_9960
+ smb2fs_smb_request_resume_key.kalloc_type_view_10016
+ smb2fs_smb_request_resume_key.kalloc_type_view_10049
+ smb2fs_smb_security_set.kalloc_type_view_10143
+ smb2fs_smb_security_set.kalloc_type_view_10174
+ smb2fs_smb_set_allocation.kalloc_type_view_10267
+ smb2fs_smb_set_allocation.kalloc_type_view_10294
+ smb2fs_smb_set_eof.kalloc_type_view_10329
+ smb2fs_smb_set_eof.kalloc_type_view_10359
+ smb2fs_smb_set_file_basic_info.kalloc_type_view_10394
+ smb2fs_smb_setfattrNT.kalloc_type_view_10448
+ smb2fs_smb_setfattrNT.kalloc_type_view_10478
+ smb2fs_smb_setfattrNT.kalloc_type_view_10482
+ smb2fs_smb_setpattrNT.kalloc_type_view_10578
+ smb2fs_smb_validate_neg_info.kalloc_type_view_10781
+ smb2fs_smb_validate_neg_info.kalloc_type_view_10983
+ smb3_get_signature._os_log_fmt.113
+ smb3_get_signature._os_log_fmt.115
+ smb3_get_signature._os_log_fmt.118
+ smb3_get_signature_blocks._os_log_fmt.123
+ smb3_get_signature_blocks._os_log_fmt.126
+ smb3_get_signature_blocks._os_log_fmt.128
+ smb3_verify._os_log_fmt.110
+ smb_iod_create.kalloc_type_view_4230
+ smb_iod_create.kalloc_type_view_4248
+ smb_iod_create.kalloc_type_view_4276
+ smb_iod_destroy.kalloc_type_view_4346
+ smb_iod_destroy.kalloc_type_view_4350
+ smb_iod_destroy.kalloc_type_view_4377
+ smb_iod_lease_dequeue.kalloc_type_view_4829
+ smb_iod_lease_enqueue.kalloc_type_view_4126
+ smb_iod_main.kalloc_type_view_3929
+ smb_iod_thread.kalloc_type_view_4032
+ smb_nt_alloc.kalloc_type_view_605
+ smb_nt_done.kalloc_type_view_633
+ smb_session_maxwrite._os_log_fmt.23
+ smb_t2_alloc.kalloc_type_view_696
+ smb_t2_done.kalloc_type_view_723
+ smbfs_clear_lockEntries.kalloc_type_view_6683
+ smbfs_clear_lockEntries.kalloc_type_view_6713
+ smbfs_do_strategy.kalloc_type_view_6748
+ smbfs_do_strategy.kalloc_type_view_6887
+ smbfs_free_locks_on_close.kalloc_type_view_6871
+ smbfs_get_lockEntry.kalloc_type_view_7078
+ smbfs_get_lockEntry.kalloc_type_view_7167
+ smbfs_getattr.kalloc_type_view_4968
+ smbfs_lease_hash_add.kalloc_type_view_6124
+ smbfs_lease_hash_remove.kalloc_type_view_6224
+ smbfs_smb_query_info.kalloc_type_view_9850
+ smbfs_smb_query_info.kalloc_type_view_9897
+ smbfs_vnop_advlock.kalloc_type_view_11006
+ smbfs_vnop_advlock.kalloc_type_view_11095
+ smbfs_vnop_compound_open.kalloc_type_view_3773
+ smbfs_vnop_getxattr.kalloc_type_view_12769
+ smbfs_vnop_getxattr.kalloc_type_view_12786
+ smbfs_vnop_reclaim.kalloc_type_view_4388
+ smbfs_vnop_reclaim.kalloc_type_view_4416
+ smbfs_vnop_rename.kalloc_type_view_9165
+ smbfs_vnop_strategy.kalloc_type_view_6933
- AddRemoveByteRangeLockEntry.kalloc_type_view_6261
- AddRemoveByteRangeLockEntry.kalloc_type_view_6299
- _attrblksize
- nsmb_dev_ioctl._os_log_fmt.12
- nsmb_dev_ioctl._os_log_fmt.17
- nsmb_dev_ioctl._os_log_fmt.19
- nsmb_dev_open_nolock._os_log_fmt.11
- smb1_treeconnect_internal._os_log_fmt.23
- smb1_treeconnect_internal._os_log_fmt.28
- smb2_mc_add_new_interface_info_to_list._os_log_fmt.45
- smb2_mc_add_new_interface_info_to_list.kalloc_type_view_1475
- smb2_mc_release_connection_list.kalloc_type_view_1807
- smb2_mc_release_interface.kalloc_type_view_1821
- smb2_mc_release_interface.kalloc_type_view_1836
- smb2_mc_remove_nic_if_unused.kalloc_type_view_970
- smb2_mc_sockaddr_cmp._os_log_fmt.47
- smb2_mc_update_con_list._os_log_fmt.46
- smb2_mc_update_con_list.kalloc_type_view_1644
- smb2_mc_update_info_with_ip.kalloc_type_view_1983
- smb2_mc_update_new_connection._os_log_fmt.48
- smb2_sign._os_log_fmt.102
- smb2_verify._os_log_fmt.104
- smb2fs_smb_qpathinfo.kalloc_type_view_9579
- smb2fs_smb_qpathinfo.kalloc_type_view_9621
- smb2fs_smb_qstreaminfo.kalloc_type_view_9704
- smb2fs_smb_qstreaminfo.kalloc_type_view_9775
- smb2fs_smb_query_network_interface_info.kalloc_type_view_11011
- smb2fs_smb_query_network_interface_info.kalloc_type_view_11062
- smb2fs_smb_rename.kalloc_type_view_9913
- smb2fs_smb_rename.kalloc_type_view_9954
- smb2fs_smb_request_resume_key.kalloc_type_view_10010
- smb2fs_smb_request_resume_key.kalloc_type_view_10043
- smb2fs_smb_security_set.kalloc_type_view_10137
- smb2fs_smb_security_set.kalloc_type_view_10168
- smb2fs_smb_set_allocation.kalloc_type_view_10261
- smb2fs_smb_set_allocation.kalloc_type_view_10288
- smb2fs_smb_set_eof.kalloc_type_view_10323
- smb2fs_smb_set_eof.kalloc_type_view_10353
- smb2fs_smb_set_file_basic_info.kalloc_type_view_10388
- smb2fs_smb_setfattrNT.kalloc_type_view_10442
- smb2fs_smb_setfattrNT.kalloc_type_view_10472
- smb2fs_smb_setfattrNT.kalloc_type_view_10476
- smb2fs_smb_setpattrNT.kalloc_type_view_10572
- smb2fs_smb_validate_neg_info.kalloc_type_view_10775
- smb2fs_smb_validate_neg_info.kalloc_type_view_10977
- smb3_get_signature._os_log_fmt.110
- smb3_get_signature._os_log_fmt.114
- smb3_get_signature._os_log_fmt.116
- smb3_get_signature_blocks._os_log_fmt.119
- smb3_get_signature_blocks._os_log_fmt.124
- smb3_get_signature_blocks._os_log_fmt.127
- smb3_verify._os_log_fmt.107
- smb_iod_create.kalloc_type_view_4225
- smb_iod_create.kalloc_type_view_4243
- smb_iod_create.kalloc_type_view_4271
- smb_iod_destroy.kalloc_type_view_4341
- smb_iod_destroy.kalloc_type_view_4345
- smb_iod_destroy.kalloc_type_view_4372
- smb_iod_lease_dequeue.kalloc_type_view_4824
- smb_iod_lease_enqueue.kalloc_type_view_4121
- smb_iod_main.kalloc_type_view_3924
- smb_iod_thread.kalloc_type_view_4027
- smb_nt_alloc.kalloc_type_view_602
- smb_nt_done.kalloc_type_view_630
- smb_session_maxwrite._os_log_fmt.21
- smb_t2_alloc.kalloc_type_view_693
- smb_t2_done.kalloc_type_view_720
- smbfs_clear_lockEntries.kalloc_type_view_6672
- smbfs_clear_lockEntries.kalloc_type_view_6702
- smbfs_do_strategy.kalloc_type_view_6745
- smbfs_do_strategy.kalloc_type_view_6884
- smbfs_free_locks_on_close.kalloc_type_view_6860
- smbfs_get_lockEntry.kalloc_type_view_7067
- smbfs_get_lockEntry.kalloc_type_view_7156
- smbfs_getattr.kalloc_type_view_4965
- smbfs_lease_hash_add.kalloc_type_view_6113
- smbfs_lease_hash_remove.kalloc_type_view_6213
- smbfs_smb_query_info.kalloc_type_view_9844
- smbfs_smb_query_info.kalloc_type_view_9891
- smbfs_vnop_advlock.kalloc_type_view_11003
- smbfs_vnop_advlock.kalloc_type_view_11092
- smbfs_vnop_compound_open.kalloc_type_view_3770
- smbfs_vnop_getxattr.kalloc_type_view_12767
- smbfs_vnop_getxattr.kalloc_type_view_12784
- smbfs_vnop_reclaim.kalloc_type_view_4385
- smbfs_vnop_reclaim.kalloc_type_view_4413
- smbfs_vnop_rename.kalloc_type_view_9162
- smbfs_vnop_strategy.kalloc_type_view_6930

```
