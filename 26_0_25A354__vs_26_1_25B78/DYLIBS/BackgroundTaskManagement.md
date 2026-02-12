## BackgroundTaskManagement

> `/System/Library/PrivateFrameworks/BackgroundTaskManagement.framework/Versions/A/BackgroundTaskManagement`

```diff

-336.2.0.0.0
-  __TEXT.__text: 0x21590
+337.1.10.0.0
+  __TEXT.__text: 0x21f28
   __TEXT.__auth_stubs: 0x4c0
-  __TEXT.__objc_methlist: 0x186c
+  __TEXT.__objc_methlist: 0x1904
   __TEXT.__const: 0xe0
-  __TEXT.__oslogstring: 0x1a68
-  __TEXT.__cstring: 0x1aac
-  __TEXT.__gcc_except_tab: 0xe04
-  __TEXT.__unwind_info: 0xa08
-  __TEXT.__objc_classname: 0x1ed
-  __TEXT.__objc_methname: 0x3dfc
-  __TEXT.__objc_methtype: 0x1152
-  __TEXT.__objc_stubs: 0x2b60
+  __TEXT.__oslogstring: 0x1ad0
+  __TEXT.__cstring: 0x1b12
+  __TEXT.__gcc_except_tab: 0xe6c
+  __TEXT.__unwind_info: 0xa40
+  __TEXT.__objc_classname: 0x20a
+  __TEXT.__objc_methname: 0x3fad
+  __TEXT.__objc_methtype: 0x11fa
+  __TEXT.__objc_stubs: 0x2c20
   __DATA_CONST.__got: 0x270
   __DATA_CONST.__const: 0x138
   __DATA_CONST.__objc_classlist: 0x68
   __DATA_CONST.__objc_catlist: 0x18
-  __DATA_CONST.__objc_protolist: 0x50
+  __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1048
-  __DATA_CONST.__objc_protorefs: 0x28
+  __DATA_CONST.__objc_selrefs: 0x10b8
+  __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x68
   __AUTH_CONST.__auth_got: 0x270
   __AUTH_CONST.__const: 0xb70
-  __AUTH_CONST.__cfstring: 0x13e0
-  __AUTH_CONST.__objc_const: 0x1fb8
+  __AUTH_CONST.__cfstring: 0x1400
+  __AUTH_CONST.__objc_const: 0x2020
   __AUTH_CONST.__objc_intobj: 0x18
-  __DATA.__objc_ivar: 0x110
-  __DATA.__data: 0x3d8
+  __DATA.__objc_ivar: 0x114
+  __DATA.__data: 0x438
   __DATA.__bss: 0x68
   __DATA_DIRTY.__objc_data: 0x410
   __DATA_DIRTY.__bss: 0x110

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libTLE.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 84C39FD8-695E-3A27-B99E-844D8DCEDE53
-  Functions: 817
-  Symbols:   2001
+  UUID: 73364944-8355-331D-AA6B-6D476FA50063
+  Functions: 831
+  Symbols:   2035
   CStrings:  0
 
Symbols:
+ -[BTMItem alerted]
+ -[BTMItem setAlerted:]
+ -[BTMManager forceQuitAppWithURL:]
+ -[BTMManager forceQuitAppWithURL:].cold.1
+ -[BTMManager promptUserToAlwaysAllowQuittingASN:]
+ -[BTMManager promptUserToAlwaysAllowQuittingURL:]
+ -[BTMManager registerForceQuitHandler:]
+ GCC_except_table102
+ GCC_except_table105
+ GCC_except_table108
+ GCC_except_table115
+ GCC_except_table118
+ GCC_except_table122
+ GCC_except_table125
+ GCC_except_table128
+ GCC_except_table133
+ GCC_except_table141
+ GCC_except_table144
+ GCC_except_table147
+ GCC_except_table151
+ GCC_except_table154
+ GCC_except_table159
+ GCC_except_table177
+ GCC_except_table180
+ GCC_except_table183
+ GCC_except_table191
+ GCC_except_table196
+ GCC_except_table199
+ OBJC_IVAR_$_BTMManager._forceQuitHandler
+ __31-[BTMManager noteLogoutForUID:]_block_invoke.171
+ __31-[BTMManager noteLogoutForUID:]_block_invoke.171.cold.1
+ __31-[BTMManager noteLogoutForUID:]_block_invoke.171.cold.2
+ __31-[BTMManager saveUserSettings:]_block_invoke.45
+ __31-[BTMManager saveUserSettings:]_block_invoke.45.cold.1
+ __31-[BTMManager saveUserSettings:]_block_invoke.45.cold.2
+ __33-[BTMManager launchdDidScanPath:]_block_invoke.54
+ __33-[BTMManager userSettingsForUID:]_block_invoke.39
+ __33-[BTMManager userSettingsForUID:]_block_invoke.39.cold.1
+ __33-[BTMManager userSettingsForUID:]_block_invoke.39.cold.2
+ __34-[BTMManager launchdWillScanPath:]_block_invoke.49
+ __34-[BTMManager removeSFLItem:error:]_block_invoke.155
+ __34-[BTMManager removeSFLItem:error:]_block_invoke.155.cold.1
+ __34-[BTMManager removeSFLItem:error:]_block_invoke.155.cold.2
+ __34-[BTMManager updateSFLItem:error:]_block_invoke.154
+ __34-[BTMManager updateSFLItem:error:]_block_invoke.154.cold.1
+ __34-[BTMManager updateSFLItem:error:]_block_invoke.154.cold.2
+ __36-[BTMManager userIdentifiersAndUIDs]_block_invoke.35
+ __38-[BTMManager mdmPayloadForIdentifier:]_block_invoke.160
+ __39-[BTMManager registerForceQuitHandler:]_block_invoke.cold.1
+ __39-[BTMManager registerForceQuitHandler:]_block_invoke.cold.2
+ __39-[BTMManager scheduleGarbageCollection]_block_invoke.99
+ __41-[BTMManager getAlwaysPostNotifications:]_block_invoke.182
+ __41-[BTMManager setAlwaysPostNotifications:]_block_invoke.178
+ __42-[BTMManager _getItemsMatching:uid:error:]_block_invoke.137
+ __42-[BTMManager _getItemsMatching:uid:error:]_block_invoke.137.cold.1
+ __42-[BTMManager _getItemsMatching:uid:error:]_block_invoke.137.cold.2
+ __42-[BTMManager addUserItemForURL:uid:error:]_block_invoke.147
+ __42-[BTMManager addUserItemForURL:uid:error:]_block_invoke.147.cold.1
+ __42-[BTMManager addUserItemForURL:uid:error:]_block_invoke.147.cold.2
+ __42-[BTMManager addUserItemForURL:uid:error:]_block_invoke.148
+ __42-[BTMManager fetchItemWithUUID:uid:error:]_block_invoke.132
+ __42-[BTMManager fetchItemWithUUID:uid:error:]_block_invoke.132.cold.1
+ __42-[BTMManager fetchItemWithUUID:uid:error:]_block_invoke.132.cold.2
+ __42-[BTMManager fetchSFLItemsMatching:error:]_block_invoke.149
+ __42-[BTMManager fetchSFLItemsMatching:error:]_block_invoke.149.cold.1
+ __42-[BTMManager fetchSFLItemsMatching:error:]_block_invoke.149.cold.2
+ __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.167
+ __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.167.cold.1
+ __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.167.cold.2
+ __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.166
+ __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.166.cold.1
+ __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.166.cold.2
+ __46-[BTMManager getItemWithIdentifier:uid:error:]_block_invoke.131
+ __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.168
+ __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.168.cold.1
+ __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.168.cold.2
+ __49-[BTMManager promptUserToAlwaysAllowQuittingASN:]_block_invoke.117
+ __49-[BTMManager promptUserToAlwaysAllowQuittingASN:]_block_invoke.cold.1
+ __49-[BTMManager promptUserToAlwaysAllowQuittingASN:]_block_invoke.cold.2
+ __49-[BTMManager promptUserToAlwaysAllowQuittingURL:]_block_invoke.115
+ __49-[BTMManager promptUserToAlwaysAllowQuittingURL:]_block_invoke.cold.1
+ __49-[BTMManager promptUserToAlwaysAllowQuittingURL:]_block_invoke.cold.2
+ __50-[BTMManager dumpDatabaseWithAuthorization:error:]_block_invoke.173
+ __51-[BTMManager eraseDatabaseWithAuthorization:error:]_block_invoke.177
+ __52-[BTMManager setTasksAllowedInBackground:forAppURL:]_block_invoke.106
+ __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.163
+ __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.163.cold.1
+ __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.163.cold.2
+ __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.150
+ __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.150.cold.1
+ __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.150.cold.2
+ __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.150.cold.3
+ __62-[BTMManager getTasksAllowedInBackgroundForAppURL:completion:]_block_invoke.108
+ __63-[BTMManager unregisterItemWithBundleURL:type:relativeURL:uid:]_block_invoke.98
+ __64-[BTMManager unregisterItemWithAuditToken:type:relativeURL:uid:]_block_invoke.97
+ __69-[BTMManager fetchItemWithAppURL:type:relativeURL:configuration:uid:]_block_invoke.89
+ __69-[BTMManager unregisterLaunchItemWithBundleURL:type:relativeURL:uid:]_block_invoke.67
+ __69-[BTMManager unregisterLaunchItemWithBundleURL:type:relativeURL:uid:]_block_invoke.67.cold.1
+ __69-[BTMManager unregisterLaunchItemWithBundleURL:type:relativeURL:uid:]_block_invoke.67.cold.2
+ __70-[BTMManager unregisterLaunchItemWithAuditToken:type:relativeURL:uid:]_block_invoke.70
+ __70-[BTMManager unregisterLaunchItemWithAuditToken:type:relativeURL:uid:]_block_invoke.70.cold.1
+ __70-[BTMManager unregisterLaunchItemWithAuditToken:type:relativeURL:uid:]_block_invoke.70.cold.2
+ __76-[BTMManager checkTasksAllowedInBackgroundForAppURL:shouldRegister:allowed:]_block_invoke.110
+ __76-[BTMManager registerItem:withBundleURL:type:relativeURL:configuration:uid:]_block_invoke.96
+ __77-[BTMManager registerItem:withAuditToken:type:relativeURL:configuration:uid:]_block_invoke.95
+ __79-[BTMManager getItemDisposition:withAppURL:type:relativeURL:configuration:uid:]_block_invoke.81
+ __79-[BTMManager invalidateLaunchItemWithBundleURL:type:itemURL:configuration:uid:]_block_invoke.73
+ __81-[BTMManager lightweightCheckTasksAllowedInBackgroundForAppURL:allowed:notified:]_block_invoke.112
+ __81-[BTMManager registerLaunchItemWithBundleURL:type:relativeURL:configuration:uid:]_block_invoke.59
+ __81-[BTMManager registerLaunchItemWithBundleURL:type:relativeURL:configuration:uid:]_block_invoke.59.cold.1
+ __81-[BTMManager registerLaunchItemWithBundleURL:type:relativeURL:configuration:uid:]_block_invoke.59.cold.2
+ __82-[BTMManager registerLaunchItemWithAuditToken:type:relativeURL:configuration:uid:]_block_invoke.64
+ __82-[BTMManager registerLaunchItemWithAuditToken:type:relativeURL:configuration:uid:]_block_invoke.64.cold.1
+ __82-[BTMManager registerLaunchItemWithAuditToken:type:relativeURL:configuration:uid:]_block_invoke.64.cold.2
+ __83-[BTMManager checkBackgroundAppRefreshAllowedForAppURL:shouldRegister:uid:allowed:]_block_invoke.101
+ __90-[BTMManager _canLaunchItemWithAppURL:type:relativeURL:configuration:uid:canLaunch:error:]_block_invoke.79
+ __91-[BTMManager getEffectiveDisposition:andLWCR:forAppURL:type:relativeURL:configuration:uid:]_block_invoke.85
+ __96-[BTMManager getEffectiveDisposition:andLWCR:withAuditToken:type:relativeURL:configuration:uid:]_block_invoke.88
+ __BTMGetEnablementStatusForSubsystemAndUID_block_invoke.325
+ __BTMHaveEnablementStatusForSubsystemAndUID_block_invoke.324
+ __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.331
+ __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.331.cold.1
+ __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.331.cold.2
+ __BTMSetEnablementStatusForSubsystemAndUID_block_invoke.328
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_BTMForceQuitHandlerClient
+ __OBJC_$_PROTOCOL_METHOD_TYPES_BTMForceQuitHandlerClient
+ __OBJC_CLASS_PROTOCOLS_$_BTMManager
+ __OBJC_LABEL_PROTOCOL_$_BTMForceQuitHandlerClient
+ __OBJC_PROTOCOL_$_BTMForceQuitHandlerClient
+ __OBJC_PROTOCOL_REFERENCE_$_BTMForceQuitHandlerClient
+ __RegisterParentApps_block_invoke.275
+ ___39-[BTMManager registerForceQuitHandler:]_block_invoke
+ ___49-[BTMManager promptUserToAlwaysAllowQuittingASN:]_block_invoke
+ ___49-[BTMManager promptUserToAlwaysAllowQuittingURL:]_block_invoke
+ __block_literal_global.159
+ __block_literal_global.162
+ __block_literal_global.165
+ __block_literal_global.170
+ __block_literal_global.298
+ __block_literal_global.310
+ __block_literal_global.327
+ __block_literal_global.329
+ __block_literal_global.333
+ __block_literal_global.345
+ __block_literal_global.353
+ __block_literal_global.38
+ __block_literal_global.476
+ __block_literal_global.48
+ __block_literal_global.51
+ __block_literal_global.53
+ __block_literal_global.56
+ __block_literal_global.58
+ __block_literal_global.63
+ __block_literal_global.66
+ __block_literal_global.69
+ __block_literal_global.72
+ _objc_msgSend$forceQuitAppURL:
+ _objc_msgSend$promptUserToAlwaysAllowQuittingASN:uid:reply:
+ _objc_msgSend$promptUserToAlwaysAllowQuittingURL:uid:reply:
+ _objc_msgSend$registerForceQuitHandler
+ _objc_msgSend$setExportedInterface:
+ _objc_msgSend$setExportedObject:
+ _objc_msgSend$stringWithString:
- GCC_except_table101
- GCC_except_table106
- GCC_except_table109
- GCC_except_table113
- GCC_except_table116
- GCC_except_table124
- GCC_except_table129
- GCC_except_table132
- GCC_except_table135
- GCC_except_table142
- GCC_except_table145
- GCC_except_table150
- GCC_except_table153
- GCC_except_table156
- GCC_except_table168
- GCC_except_table178
- GCC_except_table182
- GCC_except_table190
- __31-[BTMManager noteLogoutForUID:]_block_invoke.161
- __31-[BTMManager noteLogoutForUID:]_block_invoke.161.cold.1
- __31-[BTMManager noteLogoutForUID:]_block_invoke.161.cold.2
- __31-[BTMManager saveUserSettings:]_block_invoke.41
- __31-[BTMManager saveUserSettings:]_block_invoke.41.cold.1
- __31-[BTMManager saveUserSettings:]_block_invoke.41.cold.2
- __33-[BTMManager launchdDidScanPath:]_block_invoke.50
- __33-[BTMManager userSettingsForUID:]_block_invoke.35
- __33-[BTMManager userSettingsForUID:]_block_invoke.35.cold.1
- __33-[BTMManager userSettingsForUID:]_block_invoke.35.cold.2
- __34-[BTMManager launchdWillScanPath:]_block_invoke.45
- __34-[BTMManager removeSFLItem:error:]_block_invoke.145
- __34-[BTMManager removeSFLItem:error:]_block_invoke.145.cold.1
- __34-[BTMManager removeSFLItem:error:]_block_invoke.145.cold.2
- __34-[BTMManager updateSFLItem:error:]_block_invoke.144
- __34-[BTMManager updateSFLItem:error:]_block_invoke.144.cold.1
- __34-[BTMManager updateSFLItem:error:]_block_invoke.144.cold.2
- __36-[BTMManager userIdentifiersAndUIDs]_block_invoke.31
- __38-[BTMManager mdmPayloadForIdentifier:]_block_invoke.150
- __39-[BTMManager scheduleGarbageCollection]_block_invoke.95
- __41-[BTMManager getAlwaysPostNotifications:]_block_invoke.172
- __41-[BTMManager setAlwaysPostNotifications:]_block_invoke.168
- __42-[BTMManager _getItemsMatching:uid:error:]_block_invoke.127
- __42-[BTMManager _getItemsMatching:uid:error:]_block_invoke.127.cold.1
- __42-[BTMManager _getItemsMatching:uid:error:]_block_invoke.127.cold.2
- __42-[BTMManager addUserItemForURL:uid:error:]_block_invoke.137
- __42-[BTMManager addUserItemForURL:uid:error:]_block_invoke.137.cold.1
- __42-[BTMManager addUserItemForURL:uid:error:]_block_invoke.137.cold.2
- __42-[BTMManager addUserItemForURL:uid:error:]_block_invoke.138
- __42-[BTMManager fetchItemWithUUID:uid:error:]_block_invoke.122
- __42-[BTMManager fetchItemWithUUID:uid:error:]_block_invoke.122.cold.1
- __42-[BTMManager fetchItemWithUUID:uid:error:]_block_invoke.122.cold.2
- __42-[BTMManager fetchSFLItemsMatching:error:]_block_invoke.139
- __42-[BTMManager fetchSFLItemsMatching:error:]_block_invoke.139.cold.1
- __42-[BTMManager fetchSFLItemsMatching:error:]_block_invoke.139.cold.2
- __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.157
- __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.157.cold.1
- __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.157.cold.2
- __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.156
- __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.156.cold.1
- __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.156.cold.2
- __46-[BTMManager getItemWithIdentifier:uid:error:]_block_invoke.121
- __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.158
- __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.158.cold.1
- __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.158.cold.2
- __50-[BTMManager dumpDatabaseWithAuthorization:error:]_block_invoke.163
- __51-[BTMManager eraseDatabaseWithAuthorization:error:]_block_invoke.167
- __52-[BTMManager setTasksAllowedInBackground:forAppURL:]_block_invoke.102
- __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.153
- __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.153.cold.1
- __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.153.cold.2
- __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.140
- __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.140.cold.1
- __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.140.cold.2
- __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.140.cold.3
- __62-[BTMManager getTasksAllowedInBackgroundForAppURL:completion:]_block_invoke.104
- __63-[BTMManager unregisterItemWithBundleURL:type:relativeURL:uid:]_block_invoke.94
- __64-[BTMManager unregisterItemWithAuditToken:type:relativeURL:uid:]_block_invoke.93
- __69-[BTMManager fetchItemWithAppURL:type:relativeURL:configuration:uid:]_block_invoke.85
- __69-[BTMManager unregisterLaunchItemWithBundleURL:type:relativeURL:uid:]_block_invoke.63
- __69-[BTMManager unregisterLaunchItemWithBundleURL:type:relativeURL:uid:]_block_invoke.63.cold.1
- __69-[BTMManager unregisterLaunchItemWithBundleURL:type:relativeURL:uid:]_block_invoke.63.cold.2
- __70-[BTMManager unregisterLaunchItemWithAuditToken:type:relativeURL:uid:]_block_invoke.66
- __70-[BTMManager unregisterLaunchItemWithAuditToken:type:relativeURL:uid:]_block_invoke.66.cold.1
- __70-[BTMManager unregisterLaunchItemWithAuditToken:type:relativeURL:uid:]_block_invoke.66.cold.2
- __76-[BTMManager checkTasksAllowedInBackgroundForAppURL:shouldRegister:allowed:]_block_invoke.106
- __76-[BTMManager registerItem:withBundleURL:type:relativeURL:configuration:uid:]_block_invoke.92
- __77-[BTMManager registerItem:withAuditToken:type:relativeURL:configuration:uid:]_block_invoke.91
- __79-[BTMManager getItemDisposition:withAppURL:type:relativeURL:configuration:uid:]_block_invoke.77
- __79-[BTMManager invalidateLaunchItemWithBundleURL:type:itemURL:configuration:uid:]_block_invoke.69
- __81-[BTMManager lightweightCheckTasksAllowedInBackgroundForAppURL:allowed:notified:]_block_invoke.108
- __81-[BTMManager registerLaunchItemWithBundleURL:type:relativeURL:configuration:uid:]_block_invoke.55
- __81-[BTMManager registerLaunchItemWithBundleURL:type:relativeURL:configuration:uid:]_block_invoke.55.cold.1
- __81-[BTMManager registerLaunchItemWithBundleURL:type:relativeURL:configuration:uid:]_block_invoke.55.cold.2
- __82-[BTMManager registerLaunchItemWithAuditToken:type:relativeURL:configuration:uid:]_block_invoke.60
- __82-[BTMManager registerLaunchItemWithAuditToken:type:relativeURL:configuration:uid:]_block_invoke.60.cold.1
- __82-[BTMManager registerLaunchItemWithAuditToken:type:relativeURL:configuration:uid:]_block_invoke.60.cold.2
- __83-[BTMManager checkBackgroundAppRefreshAllowedForAppURL:shouldRegister:uid:allowed:]_block_invoke.97
- __90-[BTMManager _canLaunchItemWithAppURL:type:relativeURL:configuration:uid:canLaunch:error:]_block_invoke.75
- __91-[BTMManager getEffectiveDisposition:andLWCR:forAppURL:type:relativeURL:configuration:uid:]_block_invoke.81
- __96-[BTMManager getEffectiveDisposition:andLWCR:withAuditToken:type:relativeURL:configuration:uid:]_block_invoke.84
- __BTMGetEnablementStatusForSubsystemAndUID_block_invoke.309
- __BTMHaveEnablementStatusForSubsystemAndUID_block_invoke.308
- __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.315
- __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.315.cold.1
- __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.315.cold.2
- __BTMSetEnablementStatusForSubsystemAndUID_block_invoke.312
- __RegisterParentApps_block_invoke.260
- __block_literal_global.149
- __block_literal_global.152
- __block_literal_global.155
- __block_literal_global.160
- __block_literal_global.283
- __block_literal_global.295
- __block_literal_global.311
- __block_literal_global.314
- __block_literal_global.318
- __block_literal_global.337
- __block_literal_global.34
- __block_literal_global.40
- __block_literal_global.47
- __block_literal_global.474
- __block_literal_global.49
- __block_literal_global.52
- __block_literal_global.59
- __block_literal_global.62
- __block_literal_global.65
- __block_literal_global.68
- _objc_msgSend$stringByAppendingString:

```
