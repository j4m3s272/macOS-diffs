## com.apple.security.sandbox

> `com.apple.security.sandbox`

```diff

-2680.0.50.0.0
-  __TEXT.__os_log: 0x1f49
-  __TEXT.__const: 0x1f0ef
-  __TEXT.__cstring: 0x7836
-  __TEXT_EXEC.__text: 0x4d830
+2680.41.1.0.0
+  __TEXT.__os_log: 0x1f74
+  __TEXT.__const: 0x1ee9f
+  __TEXT.__cstring: 0x78bb
+  __TEXT_EXEC.__text: 0x4de0c
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x2c8
   __DATA.__bss: 0x7f128
-  __DATA_CONST.__auth_got: 0xa00
+  __DATA_CONST.__auth_got: 0xa08
   __DATA_CONST.__got: 0xf0
   __DATA_CONST.__auth_ptr: 0x8
-  __DATA_CONST.__const: 0x3cc8
-  __DATA_CONST.__kalloc_type: 0x1340
+  __DATA_CONST.__const: 0x3cd0
+  __DATA_CONST.__kalloc_type: 0x13c0
   __DATA_CONST.__kalloc_var: 0x4b0
-  UUID: B862F17B-2E14-3364-87AB-F8A5FEC1B4D6
-  Functions: 921
-  Symbols:   1966
+  UUID: 4E37CA33-A768-3C7D-A16B-4631E60CC381
+  Functions: 923
+  Symbols:   1972
   CStrings:  0
 
Symbols:
+ __block_descriptor_tmp.1.2403
+ __block_descriptor_tmp.1016
+ __block_descriptor_tmp.11.2641
+ __block_descriptor_tmp.11.3057
+ __block_descriptor_tmp.12.1499
+ __block_descriptor_tmp.12.2598
+ __block_descriptor_tmp.13.1579
+ __block_descriptor_tmp.13.1739
+ __block_descriptor_tmp.1353
+ __block_descriptor_tmp.14.852
+ __block_descriptor_tmp.1406
+ __block_descriptor_tmp.1468
+ __block_descriptor_tmp.15.2650
+ __block_descriptor_tmp.15.3032
+ __block_descriptor_tmp.1575
+ __block_descriptor_tmp.16.1017
+ __block_descriptor_tmp.1737
+ __block_descriptor_tmp.21.3047
+ __block_descriptor_tmp.23.2617
+ __block_descriptor_tmp.23.2672
+ __block_descriptor_tmp.2411
+ __block_descriptor_tmp.2494
+ __block_descriptor_tmp.25.1474
+ __block_descriptor_tmp.2595
+ __block_descriptor_tmp.2632
+ __block_descriptor_tmp.2697
+ __block_descriptor_tmp.3041
+ __block_descriptor_tmp.31
+ __block_descriptor_tmp.329
+ __block_descriptor_tmp.332
+ __block_descriptor_tmp.5.2422
+ __block_descriptor_tmp.5.3046
+ __block_descriptor_tmp.68.2758
+ __block_descriptor_tmp.7.1429
+ __block_descriptor_tmp.7.1738
+ __block_descriptor_tmp.8.2637
+ __block_descriptor_tmp.8.3052
+ __block_descriptor_tmp.846
+ __block_descriptor_tmp.890
+ __block_descriptor_tmp.9.2514
+ __block_literal_global.1351
+ __block_literal_global.2402
+ __block_literal_global.2596
+ __block_literal_global.2648
+ __block_literal_global.2669
+ _block_invoke._os_log_fmt.2614
+ _match_sandcastle_home_directory
+ _match_sandcastle_unregistered_appbundle
+ _vnode_getname
+ approval_do_callout._os_log_fmt.100
+ approval_do_callout._os_log_fmt.102
+ approval_response_wait._os_log_fmt.105
+ derive_socket_info.kalloc_type_view_1925
+ free_queued_events.kalloc_type_view_1465
+ handle_microstackshot.kalloc_type_view_1842
+ hook_vnode_check_swap._os_log_fmt.244
+ macl_lock_group.1414
+ match_sandcastle_unregistered_appbundle.kalloc_type_view_682
+ match_sandcastle_unregistered_appbundle.kalloc_type_view_690
+ operation_names.2713
+ pending_approval_entry_create.kalloc_type_view_1459
+ pending_approval_entry_create.kalloc_type_view_1467
+ pending_approval_entry_release.kalloc_type_view_1438
+ pending_swap_list.2435
+ re_cache_init.kalloc_type_view_2167
+ sandbox_lock_grp.1473
+ schedule_microstackshot.kalloc_type_view_1673
+ schedule_microstackshot.kalloc_type_view_1686
+ schedule_microstackshot.kalloc_type_view_1700
+ submit_queued_events_to_sandboxd.kalloc_type_view_1549
+ syscall_enable_root_translation._os_log_fmt.311
+ syscall_set_userland_profile._os_log_fmt.308
+ thread_ustackshot_destroy.kalloc_type_view_1619
+ variables_populate.kalloc_type_view_2346
- __block_descriptor_tmp.1.2400
- __block_descriptor_tmp.1017
- __block_descriptor_tmp.11.3046
- __block_descriptor_tmp.12.1498
- __block_descriptor_tmp.12.2595
- __block_descriptor_tmp.12.2640
- __block_descriptor_tmp.13.1578
- __block_descriptor_tmp.13.1738
- __block_descriptor_tmp.1352
- __block_descriptor_tmp.14.853
- __block_descriptor_tmp.1405
- __block_descriptor_tmp.1467
- __block_descriptor_tmp.15.3019
- __block_descriptor_tmp.1574
- __block_descriptor_tmp.16.1018
- __block_descriptor_tmp.1736
- __block_descriptor_tmp.20.2610
- __block_descriptor_tmp.21.3034
- __block_descriptor_tmp.23.2662
- __block_descriptor_tmp.2408
- __block_descriptor_tmp.2491
- __block_descriptor_tmp.25.1473
- __block_descriptor_tmp.2592
- __block_descriptor_tmp.2623
- __block_descriptor_tmp.2685
- __block_descriptor_tmp.27.2611
- __block_descriptor_tmp.3028
- __block_descriptor_tmp.327
- __block_descriptor_tmp.330
- __block_descriptor_tmp.5.2419
- __block_descriptor_tmp.5.2628
- __block_descriptor_tmp.5.3033
- __block_descriptor_tmp.68.2745
- __block_descriptor_tmp.7.1428
- __block_descriptor_tmp.7.1737
- __block_descriptor_tmp.8.2632
- __block_descriptor_tmp.8.3041
- __block_descriptor_tmp.847
- __block_descriptor_tmp.891
- __block_descriptor_tmp.9.2511
- __block_literal_global.1350
- __block_literal_global.2399
- __block_literal_global.2593
- __block_literal_global.2637
- __block_literal_global.2659
- _block_invoke._os_log_fmt.2607
- approval_do_callout._os_log_fmt.101
- approval_do_callout._os_log_fmt.99
- approval_response_wait._os_log_fmt.103
- derive_socket_info.kalloc_type_view_1920
- free_queued_events.kalloc_type_view_1461
- handle_microstackshot.kalloc_type_view_1838
- macl_lock_group.1413
- operation_names.2701
- pending_approval_entry_create.kalloc_type_view_1425
- pending_approval_entry_create.kalloc_type_view_1433
- pending_approval_entry_release.kalloc_type_view_1404
- pending_swap_list.2432
- re_cache_init.kalloc_type_view_2162
- sandbox_lock_grp.1472
- schedule_microstackshot.kalloc_type_view_1669
- schedule_microstackshot.kalloc_type_view_1682
- schedule_microstackshot.kalloc_type_view_1696
- submit_queued_events_to_sandboxd.kalloc_type_view_1545
- syscall_enable_root_translation._os_log_fmt.309
- syscall_set_userland_profile._os_log_fmt.307
- thread_ustackshot_destroy.kalloc_type_view_1615
- variables_populate.kalloc_type_view_2341

```
