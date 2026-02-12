## SoftwareUpdate

> `/System/Library/PrivateFrameworks/SoftwareUpdate.framework/Versions/A/SoftwareUpdate`

```diff

-2219.0.60.0.0
-  __TEXT.__text: 0x82e5c
-  __TEXT.__auth_stubs: 0x1030
-  __TEXT.__objc_methlist: 0x6588
-  __TEXT.__const: 0x668
-  __TEXT.__gcc_except_tab: 0x1378
-  __TEXT.__cstring: 0x85b9
-  __TEXT.__oslogstring: 0xb4c1
-  __TEXT.__dof_SoftwareU: 0xc9e
+2219.40.41.0.1
+  __TEXT.__text: 0x82c38
+  __TEXT.__auth_stubs: 0x1040
+  __TEXT.__objc_methlist: 0x65bc
+  __TEXT.__const: 0x660
+  __TEXT.__gcc_except_tab: 0x1344
+  __TEXT.__cstring: 0x86af
+  __TEXT.__oslogstring: 0xb61c
+  __TEXT.__dof_SoftwareU: 0xc20
   __TEXT.__unwind_info: 0x21c0
   __TEXT.__eh_frame: 0x48
-  __TEXT.__objc_classname: 0x886
-  __TEXT.__objc_methname: 0x11a88
-  __TEXT.__objc_methtype: 0x1cc6
-  __TEXT.__objc_stubs: 0xc220
-  __DATA_CONST.__got: 0x788
-  __DATA_CONST.__const: 0xa80
-  __DATA_CONST.__objc_classlist: 0x240
-  __DATA_CONST.__objc_catlist: 0x50
+  __TEXT.__objc_classname: 0x870
+  __TEXT.__objc_methname: 0x11bee
+  __TEXT.__objc_methtype: 0x1cbb
+  __TEXT.__objc_stubs: 0xc240
+  __DATA_CONST.__got: 0x780
+  __DATA_CONST.__const: 0xa98
+  __DATA_CONST.__objc_classlist: 0x238
+  __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3f90
+  __DATA_CONST.__objc_selrefs: 0x3fc0
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x1e8
   __DATA_CONST.__objc_arraydata: 0x70
-  __AUTH_CONST.__auth_got: 0x828
+  __AUTH_CONST.__auth_got: 0x830
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x2a60
-  __AUTH_CONST.__cfstring: 0x7520
-  __AUTH_CONST.__objc_const: 0x8b88
+  __AUTH_CONST.__cfstring: 0x75c0
+  __AUTH_CONST.__objc_const: 0x8ab8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_intobj: 0xc0
-  __AUTH.__objc_data: 0x848
+  __AUTH.__objc_data: 0x7f8
   __DATA.__objc_ivar: 0x7b0
   __DATA.__data: 0x5c0
   __DATA.__bss: 0xb0

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpartition2_dynamic.dylib
-  UUID: 807ED8A8-4813-35D0-A045-317C2FFCD322
-  Functions: 3215
-  Symbols:   7125
+  UUID: 7D339312-D58D-3EA9-9917-882C049410A2
+  Functions: 3225
+  Symbols:   7131
   CStrings:  0
 
Symbols:
+ +[SUOSUDDMConfiguration postConfigurationChangedNotification]
+ +[SUOSUDDMConfiguration postConfigurationChangedNotification].cold.1
+ -[SUHelperProxy setInstalledPrintersPlistContent:]
+ -[SUHelperProxy setInstalledPrintersPlistContent:].cold.1
+ -[SUHelperProxy setInstalledPrintersPlistContent:].cold.2
+ -[SUOSUDDMConfiguration notifyToken]
+ -[SUOSUDDMConfiguration reloadConfiguration]
+ -[SUOSUDDMConfiguration reloadConfiguration].cold.1
+ -[SUOSUDDMConfiguration setNotifyToken:]
+ -[SUPreferenceManager automaticallyInstallBackgroundSecurityImprovements]
+ -[SUPreferenceManager clearPendingSplatRollbackPostRebootNotificationVersion]
+ -[SUPreferenceManager clearPendingSplatRollbackPostRebootNotificationVersion].cold.1
+ -[SUPreferenceManager migratePreferencesAfterUpdate]
+ -[SUPreferenceManager migratePreferencesAfterUpdate].cold.1
+ -[SUPreferenceManager setAutomaticallyInstallBackgroundSecurityImprovements:]
+ -[SUSharedPrefs(AnyUserPrefs) appleConnectSSOToken]
+ -[SUSharedPrefs(AnyUserPrefs) appleConnectUsername]
+ -[SUSharedPrefs(AnyUserPrefs) externalUpdateWaitTime]
+ -[SUSharedPrefs(AnyUserPrefs) firstOfferDatesByProductKey]
+ -[SUSharedPrefs(AnyUserPrefs) installDatesByProductBuildVersion]
+ -[SUSharedPrefs(AnyUserPrefs) pendingSplatRollbackPostRebootNotificationVersion]
+ -[SUSharedPrefs(AnyUserPrefs) setInstallDateForProductBuildVersion:]
+ -[SUSharedPrefs(AnyUserPrefs) setPendingSplatRollbackPostRebootNotificationVersion:]
+ -[SUSharedPrefs(AnyUserPrefs) splatEnabled]
+ -[SUSharedPrefs(AnyUserPrefs) splatManaged]
+ OBJC_IVAR_$_SUOSUDDMConfiguration._notifyToken
+ _SUPendingSplatRollbackPostRebootNotificationVersionKey
+ _SUPrefSplatEnabled
+ _SUTelemetryEventTypeBootstrapTokenError
+ _SUTelemetryPreferencesEventKeyInstallSplatIsEnabled
+ _SUTelemetryPreferencesEventKeyInstallSplatIsManaged
+ __20-[SUScan _scanMain:]_block_invoke.40
+ __20-[SUScan _scanMain:]_block_invoke.41
+ __20-[SUScan _scanMain:]_block_invoke.41.cold.1
+ __20-[SUScan _scanMain:]_block_invoke.42
+ __20-[SUScan _scanMain:]_block_invoke.42.cold.1
+ __20-[SUScan _scanMain:]_block_invoke.42.cold.2
+ __20-[SUScan _scanMain:]_block_invoke.42.cold.3
+ __20-[SUScan _scanMain:]_block_invoke.60
+ __20-[SUScan _scanMain:]_block_invoke.62
+ __20-[SUScan _scanMain:]_block_invoke.62.cold.1
+ __20-[SUScan _scanMain:]_block_invoke.63
+ __20-[SUScan _scanMain:]_block_invoke.71
+ __20-[SUScan _scanMain:]_block_invoke.75
+ __20-[SUScan _scanMain:]_block_invoke.75.cold.1
+ __20-[SUScan _scanMain:]_block_invoke.78
+ __20-[SUScan _scanMain:]_block_invoke.81
+ __20-[SUScan _scanMain:]_block_invoke_2.64
+ __20-[SUScan _scanMain:]_block_invoke_2.66
+ __20-[SUScan _scanMain:]_block_invoke_2.73
+ __20-[SUScan _scanMain:]_block_invoke_2.80
+ __29-[SUOSUDDMConfiguration init]_block_invoke.cold.1
+ __44-[SUPreferenceManager _newResumedConnection]_block_invoke.37
+ __44-[SUPreferenceManager _newResumedConnection]_block_invoke.37.cold.1
+ ___29-[SUOSUDDMConfiguration init]_block_invoke
+ ___50-[SUHelperProxy setInstalledPrintersPlistContent:]_block_invoke
+ __block_literal_global.495
+ _notify_cancel
+ _objc_msgSend$automaticallyInstallConfigDataAndSecurityUpdates
+ _objc_msgSend$firstOfferDatesByProductKey
+ _objc_msgSend$installDatesByProductBuildVersion
+ _objc_msgSend$migratePreferencesAfterUpdate
+ _objc_msgSend$reloadConfiguration
+ _objc_msgSend$setAutomaticallyInstallBackgroundSecurityImprovements:
+ _objc_msgSend$setDdmConfiguration:
+ _objc_msgSend$setInstalledPrintersPlistContent:
+ _objc_msgSend$splatEnabled
+ _objc_msgSend$splatManaged
+ _suhelperd_client_set_installed_printers_plist_content
- +[SUPrinterScan runMakequeues]
- +[SUPrinterScan runMakequeues].cold.1
- -[NSTask(Timeout) _runWithTimeout:]
- -[SUHelperProxy makeQueues]
- -[SUHelperProxy moveInstalledPrintersToLibraryFromPath:]
- -[SUPreferenceManager _migratePreferencesWithError:]
- -[SUPreferenceManager migratePreferencesIfNecessary]
- -[SUPreferenceManager migratePreferencesIfNecessary].cold.1
- -[SUSharedPrefs ddmConfiguration]
- -[SUSharedPrefs setDdmConfiguration:]
- -[SUSharedPrefs(AnyUserPrefs) _firstOfferDates]
- -[SUSharedPrefs(AnyUserPrefs) splatDisabled]
- -[SUUpdateServiceClient migratePreferencesWithReply:]
- -[SUUpdateServiceClient migratePreferencesWithReply:].cold.1
- -[SUUpdateServiceDaemon migratePreferencesWithReply:]
- GCC_except_table69
- OBJC_IVAR_$_SUSharedPrefs._ddmConfiguration
- _NSFileOwnerAccountName
- _OBJC_CLASS_$_SUPrinterScan
- _OBJC_METACLASS_$_SUPrinterScan
- _SUOSUkDDMStatePersistencePath
- _SUScanPrefAutoUpdateRestartRequired
- __20-[SUScan _scanMain:]_block_invoke.45
- __20-[SUScan _scanMain:]_block_invoke.46
- __20-[SUScan _scanMain:]_block_invoke.46.cold.1
- __20-[SUScan _scanMain:]_block_invoke.47
- __20-[SUScan _scanMain:]_block_invoke.47.cold.1
- __20-[SUScan _scanMain:]_block_invoke.47.cold.2
- __20-[SUScan _scanMain:]_block_invoke.47.cold.3
- __20-[SUScan _scanMain:]_block_invoke.67.cold.1
- __20-[SUScan _scanMain:]_block_invoke.68
- __20-[SUScan _scanMain:]_block_invoke.70
- __20-[SUScan _scanMain:]_block_invoke.76
- __20-[SUScan _scanMain:]_block_invoke.77
- __20-[SUScan _scanMain:]_block_invoke.80
- __20-[SUScan _scanMain:]_block_invoke.80.cold.1
- __20-[SUScan _scanMain:]_block_invoke.83
- __20-[SUScan _scanMain:]_block_invoke.86
- __20-[SUScan _scanMain:]_block_invoke_2.69
- __20-[SUScan _scanMain:]_block_invoke_2.71
- __20-[SUScan _scanMain:]_block_invoke_2.78
- __20-[SUScan _scanMain:]_block_invoke_2.85
- __44-[SUPreferenceManager _newResumedConnection]_block_invoke.38
- __44-[SUPreferenceManager _newResumedConnection]_block_invoke.38.cold.1
- __52-[SUPreferenceManager _migratePreferencesWithError:]_block_invoke.32
- __52-[SUPreferenceManager _migratePreferencesWithError:]_block_invoke.cold.1
- __OBJC_$_CATEGORY_INSTANCE_METHODS_NSTask_$_Timeout
- __OBJC_$_CATEGORY_NSTask_$_Timeout
- __OBJC_$_CLASS_METHODS_SUPrinterScan
- __OBJC_CLASS_RO_$_SUPrinterScan
- __OBJC_METACLASS_RO_$_SUPrinterScan
- ___27-[SUHelperProxy makeQueues]_block_invoke
- ___52-[SUPreferenceManager _migratePreferencesWithError:]_block_invoke
- ___56-[SUHelperProxy moveInstalledPrintersToLibraryFromPath:]_block_invoke
- __block_literal_global.477
- _objc_msgSend$_firstOfferDates
- _objc_msgSend$_migratePreferencesWithError:
- _objc_msgSend$_runWithTimeout:
- _objc_msgSend$enableRapidSecurityResponse
- _objc_msgSend$makeQueues
- _objc_msgSend$migratePreferencesWithReply:
- _objc_msgSend$moveInstalledPrintersToLibraryFromPath:
- _objc_msgSend$setStandardOutput:
- _objc_msgSend$terminationReason
- _suhelperd_client_make_queues
- _suhelperd_client_move_installed_printers_to_library

```
