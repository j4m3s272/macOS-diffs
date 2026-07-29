## HIDRMUI

> `/System/Library/PrivateFrameworks/HIDRMUI.framework/Versions/A/HIDRMUI`

```diff

-71.80.2.0.0
-  __TEXT.__text: 0x7e2c
-  __TEXT.__auth_stubs: 0x330
-  __TEXT.__objc_methlist: 0x7b4
-  __TEXT.__const: 0x98
-  __TEXT.__gcc_except_tab: 0x498
-  __TEXT.__cstring: 0x667
-  __TEXT.__ustring: 0x110
-  __TEXT.__oslogstring: 0x6cc
-  __TEXT.__unwind_info: 0x2a0
-  __TEXT.__objc_classname: 0xd1
-  __TEXT.__objc_methname: 0x1441
-  __TEXT.__objc_methtype: 0x241
-  __TEXT.__objc_stubs: 0x1240
-  __DATA_CONST.__got: 0x110
-  __DATA_CONST.__const: 0xd8
+85.0.0.0.0
+  __TEXT.__text: 0x8a7c
+  __TEXT.__auth_stubs: 0x340
+  __TEXT.__objc_methlist: 0x814
+  __TEXT.__const: 0xa0
+  __TEXT.__gcc_except_tab: 0x47c
+  __TEXT.__cstring: 0x956
+  __TEXT.__ustring: 0x1bc
+  __TEXT.__oslogstring: 0x7e8
+  __TEXT.__unwind_info: 0x300
+  __TEXT.__objc_classname: 0xd2
+  __TEXT.__objc_methname: 0x162f
+  __TEXT.__objc_methtype: 0x26a
+  __TEXT.__objc_stubs: 0x1400
+  __DATA_CONST.__got: 0x140
+  __DATA_CONST.__const: 0xf8
   __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5d0
+  __DATA_CONST.__objc_selrefs: 0x630
   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__objc_arraydata: 0x30
-  __AUTH_CONST.__auth_got: 0x1a8
-  __AUTH_CONST.__const: 0x250
-  __AUTH_CONST.__cfstring: 0x560
-  __AUTH_CONST.__objc_const: 0xc88
-  __AUTH_CONST.__objc_intobj: 0x18
+  __AUTH_CONST.__auth_got: 0x1b0
+  __AUTH_CONST.__const: 0x2f0
+  __AUTH_CONST.__cfstring: 0x920
+  __AUTH_CONST.__objc_const: 0xce8
+  __AUTH_CONST.__objc_intobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x230
-  __DATA.__objc_ivar: 0x94
+  __DATA.__objc_ivar: 0x9c
   __DATA.__data: 0x120
-  __DATA.__bss: 0x68
+  __DATA.__bss: 0x78
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/IconServices.framework/Versions/A/IconServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 72C7AF2A-0ABF-3717-A88E-D4B028A972B7
-  Functions: 228
-  Symbols:   632
+  UUID: 3133E19B-33E9-3290-B85D-7365D9BD220E
+  Functions: 249
+  Symbols:   685
   CStrings:  0
 
Symbols:
+ +[HIDRMUIUserAuthorizationManager launchTTRForNotificationType:andDeviceName:]
+ +[HIDRMUIUserAuthorizationManager shouldShowInternalUI]
+ +[HIDRMUIUserAuthorizationManager shouldShowInternalUI].cold.1
+ +[HIDRMUIUserAuthorizationRequest requestWithDeviceName:requiresPairing:requestedFromSettings:]
+ -[AuthRequestWrapper characterLockoutExpirationTimestamp]
+ -[AuthRequestWrapper setCharacterLockoutExpirationTimestamp:]
+ -[HIDRMUIUserAuthorizationRequest initWithDeviceName:requiresPairing:requestedFromSettings:]
+ -[HIDRMUIUserAuthorizationRequest requestedFromSettings]
+ -[HIDRMUIUserAuthorizationRequest setRequestedFromSettings:]
+ GCC_except_table16
+ GCC_except_table23
+ GCC_except_table28
+ GCC_except_table30
+ GCC_except_table43
+ GCC_except_table72
+ OBJC_IVAR_$_AuthRequestWrapper._characterLockoutExpirationTimestamp
+ OBJC_IVAR_$_HIDRMUIUserAuthorizationRequest._requestedFromSettings
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_NSDateFormatter
+ _OBJC_CLASS_$_NSURLComponents
+ _OBJC_CLASS_$_NSURLQueryItem
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ __70+[HIDRMUIUserAuthorizationManager userNotificationForType:deviceName:]_block_invoke.55
+ __70+[HIDRMUIUserAuthorizationManager userNotificationForType:deviceName:]_block_invoke.55.cold.1
+ __70+[HIDRMUIUserAuthorizationManager userNotificationForType:deviceName:]_block_invoke.61
+ __70+[HIDRMUIUserAuthorizationManager userNotificationForType:deviceName:]_block_invoke.61.cold.1
+ __70+[HIDRMUIUserAuthorizationManager userNotificationForType:deviceName:]_block_invoke.cold.2
+ __74-[HIDRMUIUserAuthorizationManager addUserAuthorizationRequest:completion:]_block_invoke.177
+ __74-[HIDRMUIUserAuthorizationManager addUserAuthorizationRequest:completion:]_block_invoke.178
+ __78+[HIDRMUIUserAuthorizationManager launchTTRForNotificationType:andDeviceName:]_block_invoke.cold.1
+ ___55+[HIDRMUIUserAuthorizationManager shouldShowInternalUI]_block_invoke
+ ___78+[HIDRMUIUserAuthorizationManager launchTTRForNotificationType:andDeviceName:]_block_invoke
+ ___block_descriptor_32_e34_v24?0"NSDictionary"8"NSError"16l
+ ___block_descriptor_56_e8_32s_e40_v24?0"IOUserNotification"8"NSError"16l
+ ___block_descriptor_64_e8_32s40bs48r56w_e40_v24?0"IOUserNotification"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s56r64r_e5_v8?0l
+ ___copy_helper_block_e8_32s40b48r56w
+ ___copy_helper_block_e8_32s40s48s56r64r
+ ___destroy_helper_block_e8_32s40s48r56w
+ ___destroy_helper_block_e8_32s40s48s56r64r
+ ___kCFBooleanFalse
+ ___kCFBooleanTrue
+ __block_literal_global.157
+ _objc_msgSend$URL
+ _objc_msgSend$addButtonWithTitle:andIdentifier:
+ _objc_msgSend$characterLockoutExpirationTimestamp
+ _objc_msgSend$date
+ _objc_msgSend$dateWithTimeIntervalSinceNow:
+ _objc_msgSend$hasSelectedButtonWithIdentifier:
+ _objc_msgSend$initWithDeviceName:requiresPairing:requestedFromSettings:
+ _objc_msgSend$launchTTRForNotificationType:andDeviceName:
+ _objc_msgSend$queryItemWithName:value:
+ _objc_msgSend$requestWithDeviceName:requiresPairing:requestedFromSettings:
+ _objc_msgSend$requestedFromSettings
+ _objc_msgSend$setAdditionalConfiguration:
+ _objc_msgSend$setCharacterLockoutExpirationTimestamp:
+ _objc_msgSend$setDateFormat:
+ _objc_msgSend$setHost:
+ _objc_msgSend$setQueryItems:
+ _objc_msgSend$setScheme:
+ _objc_msgSend$shouldShowInternalUI
+ _objc_msgSend$stringByAppendingString:
+ _objc_msgSend$stringFromDate:
+ _objc_msgSend$timeIntervalSinceNow
+ _objc_retainBlock
+ _os_variant_has_internal_ui
+ shouldShowInternalUI.onceToken
+ shouldShowInternalUI.showInternalUI
- -[HIDRMUIUserAuthorizationManager handleInputCharacter:forUserAuthorizationRequest:error:].cold.3
- GCC_except_table12
- GCC_except_table13
- GCC_except_table18
- GCC_except_table33
- GCC_except_table56
- GCC_except_table9
- __70+[HIDRMUIUserAuthorizationManager userNotificationForType:deviceName:]_block_invoke.41
- __70+[HIDRMUIUserAuthorizationManager userNotificationForType:deviceName:]_block_invoke.41.cold.1
- __74-[HIDRMUIUserAuthorizationManager addUserAuthorizationRequest:completion:]_block_invoke.81
- ___block_descriptor_40_e40_v24?0"IOUserNotification"8"NSError"16l
- ___block_descriptor_64_e8_32s40s48bs56r_e40_v24?0"IOUserNotification"8"NSError"16l
- ___copy_helper_block_e8_32s40s48b56r
- ___destroy_helper_block_e8_32s40s48s56r
- _objc_msgSend$componentsJoinedByString:
- _objc_msgSend$componentsSeparatedByString:
- _objc_msgSend$firstObject
- _objc_msgSend$lastObject
- _objc_msgSend$mutableCopy
- _objc_msgSend$removeLastObject
- _objc_msgSend$stringByAppendingFormat:
- _objc_retainAutoreleaseReturnValue

```
