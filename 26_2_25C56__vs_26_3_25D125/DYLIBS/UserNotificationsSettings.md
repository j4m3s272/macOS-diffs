## UserNotificationsSettings

> `/System/Library/PrivateFrameworks/UserNotificationsSettings.framework/Versions/A/UserNotificationsSettings`

```diff

-640.2.11.0.0
-  __TEXT.__text: 0xa7e8
+640.3.17.0.0
+  __TEXT.__text: 0xb070
   __TEXT.__auth_stubs: 0x340
-  __TEXT.__objc_methlist: 0xc28
+  __TEXT.__objc_methlist: 0xc48
   __TEXT.__const: 0x80
-  __TEXT.__cstring: 0x927
+  __TEXT.__cstring: 0x9b8
   __TEXT.__gcc_except_tab: 0x94
-  __TEXT.__oslogstring: 0x9b6
-  __TEXT.__unwind_info: 0x338
+  __TEXT.__oslogstring: 0xa8e
+  __TEXT.__unwind_info: 0x358
   __TEXT.__objc_classname: 0x252
-  __TEXT.__objc_methname: 0x2115
-  __TEXT.__objc_methtype: 0x6b9
-  __TEXT.__objc_stubs: 0x1280
+  __TEXT.__objc_methname: 0x2185
+  __TEXT.__objc_methtype: 0x6f4
+  __TEXT.__objc_stubs: 0x12a0
   __DATA_CONST.__got: 0x168
-  __DATA_CONST.__const: 0xa0
+  __DATA_CONST.__const: 0xb0
   __DATA_CONST.__objc_classlist: 0x60
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x688
+  __DATA_CONST.__objc_selrefs: 0x698
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x50
   __AUTH_CONST.__auth_got: 0x1b0
-  __AUTH_CONST.__const: 0x540
-  __AUTH_CONST.__cfstring: 0x8c0
+  __AUTH_CONST.__const: 0x600
+  __AUTH_CONST.__cfstring: 0x920
   __AUTH_CONST.__objc_const: 0x1bb0
   __AUTH.__objc_data: 0xa0
   __DATA.__objc_ivar: 0x90

   - /System/Library/Frameworks/UserNotifications.framework/Versions/A/UserNotifications
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E1B5E674-7C2A-3012-A642-DA77B5EDBC69
-  Functions: 310
-  Symbols:   830
+  UUID: 9ED12CBF-5E02-36C4-A3E6-278544D66695
+  Functions: 319
+  Symbols:   848
   CStrings:  0
 
Symbols:
+ -[UNNotificationSettingsCenter notificationSourcesWithFilter:sort:maxCount:completionHandler:]
+ -[UNUserNotificationSettingsServiceConnection notificationSourcesWithFilter:sort:maxCount:completionHandler:]
+ GCC_except_table80
+ _UNNotificationSourceSortOrderDefault
+ _UNNotificationSourceSortOrderWeeklyNotificationAverage
+ __109-[UNUserNotificationSettingsServiceConnection notificationSourcesWithFilter:sort:maxCount:completionHandler:]_block_invoke.20
+ __109-[UNUserNotificationSettingsServiceConnection notificationSourcesWithFilter:sort:maxCount:completionHandler:]_block_invoke.20.cold.1
+ __109-[UNUserNotificationSettingsServiceConnection notificationSourcesWithFilter:sort:maxCount:completionHandler:]_block_invoke_2.cold.1
+ __120-[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.30
+ __120-[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.30.cold.1
+ __126-[UNUserNotificationSettingsServiceConnection authorizationWithOptions:forNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.25
+ __126-[UNUserNotificationSettingsServiceConnection authorizationWithOptions:forNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.25.cold.1
+ __65-[UNUserNotificationSettingsServiceConnection setSourceSettings:]_block_invoke.41
+ __70-[UNUserNotificationSettingsServiceConnection _queue_ensureConnection]_block_invoke.59
+ __70-[UNUserNotificationSettingsServiceConnection _queue_ensureConnection]_block_invoke_2.60
+ __73-[UNUserNotificationSettingsServiceConnection notificationSystemSettings]_block_invoke.49
+ __77-[UNUserNotificationSettingsServiceConnection notificationSourcesWithFilter:]_block_invoke.14.cold.1
+ __87-[UNUserNotificationSettingsServiceConnection notificationSettingsForSourceIdentifier:]_block_invoke.35
+ ___109-[UNUserNotificationSettingsServiceConnection notificationSourcesWithFilter:sort:maxCount:completionHandler:]_block_invoke
+ ___109-[UNUserNotificationSettingsServiceConnection notificationSourcesWithFilter:sort:maxCount:completionHandler:]_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e17_v16?0"NSError"8l
+ ___block_descriptor_40_e8_32bs_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_40_e8_32r_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e5_v8?0l
+ ___copy_helper_block_e8_32b
+ ___copy_helper_block_e8_32s40s48s56s64b
+ ___destroy_helper_block_e8_32s40s48s56s64s
+ __block_literal_global.24
+ __block_literal_global.29
+ __block_literal_global.34
+ __block_literal_global.43
+ __block_literal_global.54
+ __block_literal_global.56
+ _objc_msgSend$getNotificationSourcesWithFilter:sort:maxCount:completionHandler:
+ _objc_msgSend$remoteObjectProxyWithErrorHandler:
- GCC_except_table73
- __120-[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.22
- __120-[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.22.cold.1
- __126-[UNUserNotificationSettingsServiceConnection authorizationWithOptions:forNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.17
- __126-[UNUserNotificationSettingsServiceConnection authorizationWithOptions:forNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.17.cold.1
- __65-[UNUserNotificationSettingsServiceConnection setSourceSettings:]_block_invoke.33
- __70-[UNUserNotificationSettingsServiceConnection _queue_ensureConnection]_block_invoke.51
- __70-[UNUserNotificationSettingsServiceConnection _queue_ensureConnection]_block_invoke_2.52
- __73-[UNUserNotificationSettingsServiceConnection notificationSystemSettings]_block_invoke.41
- __87-[UNUserNotificationSettingsServiceConnection notificationSettingsForSourceIdentifier:]_block_invoke.27
- __block_literal_global.16
- __block_literal_global.21
- __block_literal_global.26
- __block_literal_global.35
- __block_literal_global.38
- __block_literal_global.40
- _objc_msgSend$getNotificationSourcesWithFilter:completionHandler:

```
