## MobileKeyBag

> `/System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag`

```diff

-674.0.3.0.0
-  __TEXT.__text: 0x12ab0
-  __TEXT.__auth_stubs: 0xd80
+674.40.3.0.0
+  __TEXT.__text: 0xefc4
+  __TEXT.__auth_stubs: 0xce0
   __TEXT.__objc_methlist: 0x424
-  __TEXT.__cstring: 0x6260
+  __TEXT.__cstring: 0x3c9f
   __TEXT.__const: 0x490
-  __TEXT.__gcc_except_tab: 0x43c
-  __TEXT.__dlopen_cstrs: 0x66
   __TEXT.__oslogstring: 0x28
-  __TEXT.__unwind_info: 0x650
+  __TEXT.__gcc_except_tab: 0x40c
+  __TEXT.__unwind_info: 0x5b8
   __TEXT.__objc_classname: 0x2a
-  __TEXT.__objc_methname: 0xdb2
+  __TEXT.__objc_methname: 0xc47
   __TEXT.__objc_methtype: 0x7f0
-  __TEXT.__objc_stubs: 0x960
-  __DATA_CONST.__got: 0xb8
-  __DATA_CONST.__const: 0x420
+  __TEXT.__objc_stubs: 0x720
+  __DATA_CONST.__got: 0xa8
+  __DATA_CONST.__const: 0x1c8
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x378
+  __DATA_CONST.__objc_selrefs: 0x2e8
   __DATA_CONST.__objc_protorefs: 0x8
-  __AUTH_CONST.__auth_got: 0x6d0
-  __AUTH_CONST.__auth_ptr: 0x28
-  __AUTH_CONST.__const: 0x460
-  __AUTH_CONST.__cfstring: 0x2ec0
+  __AUTH_CONST.__auth_got: 0x680
+  __AUTH_CONST.__auth_ptr: 0x20
+  __AUTH_CONST.__const: 0x330
+  __AUTH_CONST.__cfstring: 0x28a0
   __AUTH_CONST.__objc_const: 0x288
-  __AUTH.__data: 0x40
   __DATA.__data: 0x2e0
-  __DATA.__bss: 0x100
+  __DATA.__bss: 0xe0
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x50
   __DATA_DIRTY.__bss: 0x21

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 34A231C4-0178-3E47-A014-8EC831F0C23E
-  Functions: 430
-  Symbols:   998
+  UUID: BA0A2FC6-F4AB-3F48-817D-85F1DF800D6E
+  Functions: 363
+  Symbols:   866
   CStrings:  0
 
Symbols:
+ _KBChangeSystemNonSeSecret
- GCC_except_table1
- GCC_except_table2
- GCC_except_table3
- KBSaveKeyBag.cold.1
- SystemAdministrationLibrary.cold.1
- SystemAdministrationLibraryCore.frameworkLibrary
- _AKSIdentityGetPrimary
- _CFStringGetCStringPtr
- _CFUUIDCreateFromUUIDBytes
- _CopyPersistedReports
- _KBChangeSystemSecret
- _OBJC_CLASS_$_NSAssertionHandler
- _OBJC_CLASS_$_NSString
- _SystemAdministrationLibrary
- ___SystemAdministrationLibraryCore_block_invoke
- ___analytics_is_event_persisted_block_invoke
- ___analytics_persistance_test_block_invoke
- ___analytics_persistance_test_block_invoke_2
- ___analytics_send_backup_key_drain_block_invoke
- ___analytics_send_db_add_block_invoke
- ___analytics_send_db_filekey_found_block_invoke
- ___analytics_send_db_filekey_not_found_block_invoke
- ___analytics_send_db_get_block_invoke
- ___analytics_send_forgotten_passcode_event_block_invoke
- ___analytics_send_fv_status_block_invoke
- ___analytics_send_kek_stats_block_invoke
- ___analytics_send_nfc_hardware_state_block_invoke
- ___analytics_send_passcode_status_block_invoke
- ___analytics_send_passphrase_change_block_invoke
- ___analytics_send_seshat_debug_block_invoke
- ___analytics_send_sharing_status_block_invoke
- ___analytics_send_sidp_recovery_block_invoke
- ___analytics_send_stash_presence_block_invoke
- ___analytics_send_user_keybag_block_invoke
- ___analytics_submit_persisted_events_block_invoke
- ___block_descriptor_40_e8_32r_e5_v8?0l
- ___copy_helper_block_8_32r
- ___destroy_helper_block_8_32r
- ___getADMARDConfigClass_block_invoke
- ___getADMInternetServicesClass_block_invoke
- ___getADMUserClass_block_invoke
- __analytics_persistance_test_block_invoke.69
- __analytics_persistance_test_block_invoke.73
- __block_descriptor_tmp.115
- __block_descriptor_tmp.125
- __block_descriptor_tmp.200
- __block_descriptor_tmp.209
- __block_descriptor_tmp.23
- __block_descriptor_tmp.36
- __block_descriptor_tmp.41
- __block_descriptor_tmp.44
- __block_descriptor_tmp.50
- __block_descriptor_tmp.61
- __block_descriptor_tmp.65
- __block_descriptor_tmp.67
- __block_descriptor_tmp.69
- __block_descriptor_tmp.72
- __block_descriptor_tmp.74
- __block_descriptor_tmp.79
- __block_descriptor_tmp.80
- __block_descriptor_tmp.89
- __block_literal_global.76
- __getADMARDConfigClass_block_invoke.cold.1
- __getADMInternetServicesClass_block_invoke.cold.1
- __getADMUserClass_block_invoke.cold.1
- __sl_dlopen
- _analytics_is_event_persisted
- _analytics_iterate_persisted_eventsWithBlock
- _analytics_persist_event
- _analytics_persistance_report_get_id
- _analytics_persistance_test
- _analytics_send_backup_key_drain
- _analytics_send_db_add
- _analytics_send_db_filekey_found
- _analytics_send_db_filekey_not_found
- _analytics_send_db_get
- _analytics_send_event_lazy
- _analytics_send_forgotten_passcode_event
- _analytics_send_fv_status
- _analytics_send_kek_stats
- _analytics_send_nfc_hardware_state
- _analytics_send_passcode_status
- _analytics_send_passphrase_change
- _analytics_send_persisted_forgotten_passcode_event
- _analytics_send_persisted_sidp_recovery
- _analytics_send_seshat_debug
- _analytics_send_sharing_status
- _analytics_send_sidp_recovery
- _analytics_send_stash_presence
- _analytics_send_user_keybag
- _analytics_submit_persisted_events
- _analytics_submit_persisted_eventsWithBlock
- _audit_stringSystemAdministration
- _getADMARDConfigClass
- _getADMInternetServicesClass
- _getADMUserClass
- _is_user_primary
- _objc_enumerationMutation
- _objc_getClass
- _objc_msgSend$allLocalUsers
- _objc_msgSend$countByEnumeratingWithState:objects:count:
- _objc_msgSend$currentHandler
- _objc_msgSend$handleFailureInFunction:file:lineNumber:description:
- _objc_msgSend$hasMobileHomeDirectory
- _objc_msgSend$isARDOn
- _objc_msgSend$isGuestUser
- _objc_msgSend$isHidden
- _objc_msgSend$isLocal
- _objc_msgSend$isNSCProtocolEnabled:
- _objc_msgSend$isSMBCompatible
- _objc_msgSend$remoteAEServerEnabled
- _objc_msgSend$screensharingEnabled
- _objc_msgSend$sharedARDConfig
- _objc_msgSend$sharedInternetServices
- _objc_msgSend$shouldDisplayUser:
- _objc_msgSend$sshServerEnabled
- _objc_msgSend$stringWithUTF8String:
- _persisted_keys_table
- _seshat_supports_upgraded_jcop_kud_policy
- _sharing_report_status
- _xpc_dictionary_create
- _xpc_dictionary_set_bool
- _xpc_dictionary_set_uint64
- getADMARDConfigClass.softClass
- getADMInternetServicesClass.softClass
- getADMUserClass.softClass

```
