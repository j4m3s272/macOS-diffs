## UserNotificationsSettings

> `/System/Library/PrivateFrameworks/UserNotificationsSettings.framework/Versions/A/UserNotificationsSettings`

```diff

-640.0.1.0.0
-  __TEXT.__text: 0xa2ec
+640.1.20.0.0
+  __TEXT.__text: 0xa7e8
   __TEXT.__auth_stubs: 0x340
-  __TEXT.__objc_methlist: 0xc0c
+  __TEXT.__objc_methlist: 0xc28
   __TEXT.__const: 0x80
   __TEXT.__cstring: 0x927
   __TEXT.__gcc_except_tab: 0x94
-  __TEXT.__oslogstring: 0x904
-  __TEXT.__unwind_info: 0x330
+  __TEXT.__oslogstring: 0x9b6
+  __TEXT.__unwind_info: 0x338
   __TEXT.__objc_classname: 0x252
-  __TEXT.__objc_methname: 0x20cb
-  __TEXT.__objc_methtype: 0x690
-  __TEXT.__objc_stubs: 0x1260
+  __TEXT.__objc_methname: 0x2115
+  __TEXT.__objc_methtype: 0x6b9
+  __TEXT.__objc_stubs: 0x1280
   __DATA_CONST.__got: 0x168
   __DATA_CONST.__const: 0xa0
   __DATA_CONST.__objc_classlist: 0x60
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x680
+  __DATA_CONST.__objc_selrefs: 0x688
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x50
   __AUTH_CONST.__auth_got: 0x1b0
-  __AUTH_CONST.__const: 0x4f0
+  __AUTH_CONST.__const: 0x540
   __AUTH_CONST.__cfstring: 0x8c0
-  __AUTH_CONST.__objc_const: 0x1ba8
+  __AUTH_CONST.__objc_const: 0x1bb0
   __AUTH.__objc_data: 0xa0
   __DATA.__objc_ivar: 0x90
   __DATA.__data: 0x300

   - /System/Library/Frameworks/UserNotifications.framework/Versions/A/UserNotifications
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 71B62299-B5AA-361A-9B26-DFA538875B83
-  Functions: 304
-  Symbols:   820
+  UUID: BAFC8891-3DB1-3BD7-B14B-69C367C2D09E
+  Functions: 310
+  Symbols:   830
   CStrings:  0
 
Symbols:
+ -[UNNotificationSettingsCenter revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]
+ -[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]
+ GCC_except_table73
+ __120-[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.22
+ __120-[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]_block_invoke.22.cold.1
+ __120-[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]_block_invoke_2.cold.1
+ __65-[UNUserNotificationSettingsServiceConnection setSourceSettings:]_block_invoke.33
+ __70-[UNUserNotificationSettingsServiceConnection _queue_ensureConnection]_block_invoke.51
+ __70-[UNUserNotificationSettingsServiceConnection _queue_ensureConnection]_block_invoke_2.52
+ __73-[UNUserNotificationSettingsServiceConnection notificationSystemSettings]_block_invoke.41
+ __87-[UNUserNotificationSettingsServiceConnection notificationSettingsForSourceIdentifier:]_block_invoke.27
+ ___120-[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]_block_invoke
+ ___120-[UNUserNotificationSettingsServiceConnection revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:]_block_invoke_2
+ ___block_descriptor_56_e8_32s40s48bs_e5_v8?0l
+ __block_literal_global.26
+ __block_literal_global.38
+ __block_literal_global.40
+ __block_literal_global.46
+ __block_literal_global.48
+ _objc_msgSend$revokeAuthorizationForNotificationSourceIdentifier:withCompletionHandler:
- GCC_except_table69
- __65-[UNUserNotificationSettingsServiceConnection setSourceSettings:]_block_invoke.28
- __70-[UNUserNotificationSettingsServiceConnection _queue_ensureConnection]_block_invoke.46
- __70-[UNUserNotificationSettingsServiceConnection _queue_ensureConnection]_block_invoke_2.47
- __73-[UNUserNotificationSettingsServiceConnection notificationSystemSettings]_block_invoke.36
- __87-[UNUserNotificationSettingsServiceConnection notificationSettingsForSourceIdentifier:]_block_invoke.22
- __block_literal_global.30
- __block_literal_global.33
- __block_literal_global.41
- __block_literal_global.43

```
