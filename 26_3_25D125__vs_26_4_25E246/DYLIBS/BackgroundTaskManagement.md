## BackgroundTaskManagement

> `/System/Library/PrivateFrameworks/BackgroundTaskManagement.framework/Versions/A/BackgroundTaskManagement`

```diff

-337.3.2.0.0
-  __TEXT.__text: 0x21f28
-  __TEXT.__auth_stubs: 0x4c0
-  __TEXT.__objc_methlist: 0x1904
-  __TEXT.__const: 0xe0
-  __TEXT.__oslogstring: 0x1ad0
+337.4.4.0.0
+  __TEXT.__text: 0x215f8
+  __TEXT.__auth_stubs: 0x4b0
+  __TEXT.__objc_methlist: 0x190c
+  __TEXT.__const: 0xe8
+  __TEXT.__oslogstring: 0x1aee
   __TEXT.__cstring: 0x1b12
-  __TEXT.__gcc_except_tab: 0xe6c
-  __TEXT.__unwind_info: 0xa40
+  __TEXT.__gcc_except_tab: 0xe98
+  __TEXT.__unwind_info: 0xa68
   __TEXT.__objc_classname: 0x20a
-  __TEXT.__objc_methname: 0x3fad
-  __TEXT.__objc_methtype: 0x11fa
-  __TEXT.__objc_stubs: 0x2c20
+  __TEXT.__objc_methname: 0x3f8b
+  __TEXT.__objc_methtype: 0x11f8
+  __TEXT.__objc_stubs: 0x2c00
   __DATA_CONST.__got: 0x270
   __DATA_CONST.__const: 0x138
   __DATA_CONST.__objc_classlist: 0x68
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x10b8
+  __DATA_CONST.__objc_selrefs: 0x10b0
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x68
-  __AUTH_CONST.__auth_got: 0x270
-  __AUTH_CONST.__const: 0xb70
+  __AUTH_CONST.__auth_got: 0x268
+  __AUTH_CONST.__const: 0xba0
   __AUTH_CONST.__cfstring: 0x1400
-  __AUTH_CONST.__objc_const: 0x2020
+  __AUTH_CONST.__objc_const: 0x2030
   __AUTH_CONST.__objc_intobj: 0x18
   __DATA.__objc_ivar: 0x114
   __DATA.__data: 0x438

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libTLE.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7BB3D657-C9C4-3C3F-813D-E1CB09D70679
-  Functions: 831
-  Symbols:   2035
+  UUID: 92EFE219-3F5F-31DE-BF8F-A48374CC3A11
+  Functions: 856
+  Symbols:   2073
   CStrings:  0
 
Symbols:
+ -[BTMFetchResult error]
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ __31-[BTMManager noteLogoutForUID:]_block_invoke.173
+ __31-[BTMManager noteLogoutForUID:]_block_invoke.173.cold.1
+ __31-[BTMManager noteLogoutForUID:]_block_invoke.173.cold.2
+ __34-[BTMManager removeSFLItem:error:]_block_invoke.157
+ __34-[BTMManager removeSFLItem:error:]_block_invoke.157.cold.1
+ __34-[BTMManager removeSFLItem:error:]_block_invoke.157.cold.2
+ __34-[BTMManager updateSFLItem:error:]_block_invoke.156
+ __34-[BTMManager updateSFLItem:error:]_block_invoke.156.cold.1
+ __34-[BTMManager updateSFLItem:error:]_block_invoke.156.cold.2
+ __38-[BTMManager mdmPayloadForIdentifier:]_block_invoke.162
+ __41-[BTMManager getAlwaysPostNotifications:]_block_invoke.184
+ __41-[BTMManager setAlwaysPostNotifications:]_block_invoke.180
+ __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.169
+ __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.169.cold.1
+ __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.169.cold.2
+ __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.168
+ __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.168.cold.1
+ __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.168.cold.2
+ __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.170
+ __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.170.cold.1
+ __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.170.cold.2
+ __50-[BTMManager dumpDatabaseWithAuthorization:error:]_block_invoke.175
+ __51-[BTMManager eraseDatabaseWithAuthorization:error:]_block_invoke.179
+ __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.165
+ __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.165.cold.1
+ __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.165.cold.2
+ __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.152
+ __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.152.cold.1
+ __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.152.cold.2
+ __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.152.cold.3
+ __BTMGetEnablementStatusForSubsystemAndUID_block_invoke.327
+ __BTMHaveEnablementStatusForSubsystemAndUID_block_invoke.326
+ __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.333
+ __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.333.cold.1
+ __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.333.cold.2
+ __BTMSetEnablementStatusForSubsystemAndUID_block_invoke.330
+ ___block_descriptor_48_e8_32r40r_e24_v16?0"BTMFetchResult"8l
+ __block_literal_global.161
+ __block_literal_global.164
+ __block_literal_global.167
+ __block_literal_global.172
+ __block_literal_global.332
+ __block_literal_global.355
- __31-[BTMManager noteLogoutForUID:]_block_invoke.171
- __31-[BTMManager noteLogoutForUID:]_block_invoke.171.cold.1
- __31-[BTMManager noteLogoutForUID:]_block_invoke.171.cold.2
- __34-[BTMManager removeSFLItem:error:]_block_invoke.155
- __34-[BTMManager removeSFLItem:error:]_block_invoke.155.cold.1
- __34-[BTMManager removeSFLItem:error:]_block_invoke.155.cold.2
- __34-[BTMManager updateSFLItem:error:]_block_invoke.154
- __34-[BTMManager updateSFLItem:error:]_block_invoke.154.cold.1
- __34-[BTMManager updateSFLItem:error:]_block_invoke.154.cold.2
- __38-[BTMManager mdmPayloadForIdentifier:]_block_invoke.160
- __41-[BTMManager getAlwaysPostNotifications:]_block_invoke.182
- __41-[BTMManager setAlwaysPostNotifications:]_block_invoke.178
- __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.167
- __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.167.cold.1
- __43-[BTMManager removeManagedJobAtPath:error:]_block_invoke.167.cold.2
- __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.166
- __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.166.cold.1
- __43-[BTMManager submitManagedJobAtPath:error:]_block_invoke.166.cold.2
- __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.168
- __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.168.cold.1
- __46-[BTMManager removeManagedJobWithLabel:error:]_block_invoke.168.cold.2
- __50-[BTMManager dumpDatabaseWithAuthorization:error:]_block_invoke.173
- __51-[BTMManager eraseDatabaseWithAuthorization:error:]_block_invoke.177
- __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.163
- __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.163.cold.1
- __57-[BTMManager setMDMPayload:identifier:updateImmediately:]_block_invoke.163.cold.2
- __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.150
- __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.150.cold.1
- __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.150.cold.2
- __58-[BTMManager addSFLItemWithURL:type:global:managed:error:]_block_invoke.150.cold.3
- __BTMGetEnablementStatusForSubsystemAndUID_block_invoke.325
- __BTMHaveEnablementStatusForSubsystemAndUID_block_invoke.324
- __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.331
- __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.331.cold.1
- __BTMResetEnablementStatusForSubsystemAndUID_block_invoke.331.cold.2
- __BTMSetEnablementStatusForSubsystemAndUID_block_invoke.328
- __block_literal_global.159
- __block_literal_global.162
- __block_literal_global.165
- __block_literal_global.170
- __block_literal_global.327
- __block_literal_global.330
- __block_literal_global.353
- _objc_msgSend$unarchivedArrayOfObjectsOfClass:fromData:error:
- _objc_retainAutoreleaseReturnValue

```
