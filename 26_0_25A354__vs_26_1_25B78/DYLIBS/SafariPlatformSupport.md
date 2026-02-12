## SafariPlatformSupport

> `/System/Library/PrivateFrameworks/SafariPlatformSupport.framework/Versions/A/SafariPlatformSupport`

```diff

-622.1.22.11.14
-  __TEXT.__text: 0x7adc
+622.2.11.11.9
+  __TEXT.__text: 0x7dcc
   __TEXT.__auth_stubs: 0x280
-  __TEXT.__objc_methlist: 0x948
-  __TEXT.__cstring: 0x7ae
+  __TEXT.__objc_methlist: 0x970
+  __TEXT.__cstring: 0x7c6
   __TEXT.__const: 0x68
-  __TEXT.__gcc_except_tab: 0xf0
-  __TEXT.__oslogstring: 0x7bb
+  __TEXT.__gcc_except_tab: 0xf8
+  __TEXT.__oslogstring: 0x7e3
   __TEXT.__dlopen_cstrs: 0x5a
-  __TEXT.__unwind_info: 0x268
+  __TEXT.__unwind_info: 0x288
   __TEXT.__objc_classname: 0x3b7
-  __TEXT.__objc_methname: 0x1ae4
-  __TEXT.__objc_methtype: 0x6af
-  __TEXT.__objc_stubs: 0x1660
-  __DATA_CONST.__got: 0x108
+  __TEXT.__objc_methname: 0x1b74
+  __TEXT.__objc_methtype: 0x6bb
+  __TEXT.__objc_stubs: 0x16e0
+  __DATA_CONST.__got: 0x110
   __DATA_CONST.__const: 0x80
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6f8
+  __DATA_CONST.__objc_selrefs: 0x718
   __DATA_CONST.__objc_protorefs: 0x60
   __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_arraydata: 0x38
+  __DATA_CONST.__objc_arraydata: 0x40
   __AUTH_CONST.__auth_got: 0x150
-  __AUTH_CONST.__const: 0x520
-  __AUTH_CONST.__cfstring: 0x4c0
+  __AUTH_CONST.__const: 0x540
+  __AUTH_CONST.__cfstring: 0x4e0
   __AUTH_CONST.__objc_const: 0xcc0
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0x280
   __DATA.__objc_ivar: 0x80
   __DATA.__data: 0x550
-  __DATA.__bss: 0xa0
+  __DATA.__bss: 0xa8
   __DATA_DIRTY.__objc_data: 0x50
   __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E2C5013B-D298-3C73-92DE-2F7270F523A8
-  Functions: 199
-  Symbols:   694
+  UUID: 1BC78E29-9DE7-39B3-A515-8547B7B63760
+  Functions: 205
+  Symbols:   707
   CStrings:  0
 
Symbols:
+ -[SPSafariPlatformSupport _isTextFieldEmpty:]
+ -[SPSafariPlatformSupport _stringFromPossibleFieldEditor:]
+ -[SPSafariPlatformSupport _stringFromPossibleFieldEditor:].cold.1
+ -[SPSafariPlatformSupport _updateRemoteWindowForUserNameOrPasswordChange]
+ GCC_except_table10
+ GCC_except_table28
+ GCC_except_table40
+ _OBJC_CLASS_$_NSText
+ __54-[SPSafariPlatformSupport showOtherPasswordsSelected:]_block_invoke.83
+ __58-[SPSafariPlatformSupport _stringFromPossibleFieldEditor:]_block_invoke.cold.1
+ __68-[SPSafariPlatformSupport showExternalCredentialListWithIdentifier:]_block_invoke.98
+ __78-[SPSafariPlatformSupport showExternalCredentialAuthenticationWithIdentifier:]_block_invoke.110
+ __88-[SPSafariPlatformSupport _observeNotificationsForTextField:keyWindow:isForOneTimeCode:]_block_invoke.51
+ __88-[SPSafariPlatformSupport _observeNotificationsForTextField:keyWindow:isForOneTimeCode:]_block_invoke.54
+ ___58-[SPSafariPlatformSupport _stringFromPossibleFieldEditor:]_block_invoke
+ ___73-[SPSafariPlatformSupport _updateRemoteWindowForUserNameOrPasswordChange]_block_invoke
+ __block_literal_global.257
+ __block_literal_global.63
+ _objc_msgSend$_isTextFieldEmpty:
+ _objc_msgSend$_stringFromPossibleFieldEditor:
+ _objc_msgSend$_updateRemoteWindowForUserNameOrPasswordChange
+ _objc_msgSend$setPartialUsername:inSecureTextField:isTextFieldEmpty:completionHandler:
+ _objc_msgSend$setPartialUsername:inSecureTextField:isTextFieldEmpty:webViewURL:completionHandler:
+ _objc_msgSend$stringValue
+ _stringFromPossibleFieldEditor:.onceToken
- GCC_except_table25
- GCC_except_table37
- GCC_except_table9
- __54-[SPSafariPlatformSupport showOtherPasswordsSelected:]_block_invoke.76
- __68-[SPSafariPlatformSupport showExternalCredentialListWithIdentifier:]_block_invoke.91
- __78-[SPSafariPlatformSupport showExternalCredentialAuthenticationWithIdentifier:]_block_invoke.103
- __88-[SPSafariPlatformSupport _observeNotificationsForTextField:keyWindow:isForOneTimeCode:]_block_invoke.50
- __88-[SPSafariPlatformSupport _observeNotificationsForTextField:keyWindow:isForOneTimeCode:]_block_invoke.53
- ___58-[SPSafariPlatformSupport updatePartialUsername:inWindow:]_block_invoke
- __block_literal_global.243
- _objc_msgSend$setPartialUsername:inSecureTextField:completionHandler:
- _objc_msgSend$setPartialUsername:inSecureTextField:webViewURL:completionHandler:

```
