## SafariPlatformSupport

> `/System/Library/PrivateFrameworks/SafariPlatformSupport.framework/Versions/A/SafariPlatformSupport`

```diff

-622.2.11.11.9
-  __TEXT.__text: 0x7dcc
+623.1.14.11.9
+  __TEXT.__text: 0x7ff0
   __TEXT.__auth_stubs: 0x280
-  __TEXT.__objc_methlist: 0x970
+  __TEXT.__objc_methlist: 0x9b8
   __TEXT.__cstring: 0x7c6
   __TEXT.__const: 0x68
   __TEXT.__gcc_except_tab: 0xf8
-  __TEXT.__oslogstring: 0x7e3
+  __TEXT.__oslogstring: 0x841
   __TEXT.__dlopen_cstrs: 0x5a
-  __TEXT.__unwind_info: 0x288
-  __TEXT.__objc_classname: 0x3b7
-  __TEXT.__objc_methname: 0x1b74
-  __TEXT.__objc_methtype: 0x6bb
-  __TEXT.__objc_stubs: 0x16e0
+  __TEXT.__unwind_info: 0x2a0
+  __TEXT.__objc_classname: 0x3b8
+  __TEXT.__objc_methname: 0x1cfa
+  __TEXT.__objc_methtype: 0x700
+  __TEXT.__objc_stubs: 0x1760
   __DATA_CONST.__got: 0x110
-  __DATA_CONST.__const: 0x80
+  __DATA_CONST.__const: 0xa0
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x718
+  __DATA_CONST.__objc_selrefs: 0x748
   __DATA_CONST.__objc_protorefs: 0x60
   __DATA_CONST.__objc_superrefs: 0x20
   __DATA_CONST.__objc_arraydata: 0x40
   __AUTH_CONST.__auth_got: 0x150
-  __AUTH_CONST.__const: 0x540
+  __AUTH_CONST.__const: 0x580
   __AUTH_CONST.__cfstring: 0x4e0
-  __AUTH_CONST.__objc_const: 0xcc0
+  __AUTH_CONST.__objc_const: 0xd28
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0x280
-  __DATA.__objc_ivar: 0x80
+  __DATA.__objc_ivar: 0x88
   __DATA.__data: 0x550
-  __DATA.__bss: 0xa8
+  __DATA.__bss: 0xb0
   __DATA_DIRTY.__objc_data: 0x50
   __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1BC78E29-9DE7-39B3-A515-8547B7B63760
-  Functions: 205
-  Symbols:   707
+  UUID: F2335E0C-0BBF-3EE2-B322-D1906A0157F0
+  Functions: 213
+  Symbols:   725
   CStrings:  0
 
Symbols:
+ -[SPCompletionListRemoteViewController hasDeliveredOneTimeCodesDidChange:]
+ -[SPSafariPlatformSupport deliveredOneTimeCodeAvailabilityObserver]
+ -[SPSafariPlatformSupport displayOTPAutoFillRelativeToRect:ofView:oneTimeCodeMode:completionHandler:].cold.3
+ -[SPSafariPlatformSupport hasDeliveredOneTimeCodes]
+ -[SPSafariPlatformSupport setDeliveredOneTimeCodeAvailabilityObserver:]
+ -[SPSafariPlatformSupport setHasDeliveredOneTimeCodes:]
+ GCC_except_table41
+ OBJC_IVAR_$_SPSafariPlatformSupport._deliveredOneTimeCodeAvailabilityObserver
+ OBJC_IVAR_$_SPSafariPlatformSupport._hasDeliveredOneTimeCodes
+ __101-[SPSafariPlatformSupport displayOTPAutoFillRelativeToRect:ofView:oneTimeCodeMode:completionHandler:]_block_invoke.37
+ __101-[SPSafariPlatformSupport displayOTPAutoFillRelativeToRect:ofView:oneTimeCodeMode:completionHandler:]_block_invoke.37.cold.1
+ __54-[SPSafariPlatformSupport showOtherPasswordsSelected:]_block_invoke.86
+ __68-[SPSafariPlatformSupport showExternalCredentialListWithIdentifier:]_block_invoke.103
+ __78-[SPSafariPlatformSupport showExternalCredentialAuthenticationWithIdentifier:]_block_invoke.115
+ __88-[SPSafariPlatformSupport _observeNotificationsForTextField:keyWindow:isForOneTimeCode:]_block_invoke.57
+ __88-[SPSafariPlatformSupport _observeNotificationsForTextField:keyWindow:isForOneTimeCode:]_block_invoke.61
+ ___71-[SPSafariPlatformSupport setDeliveredOneTimeCodeAvailabilityObserver:]_block_invoke
+ ___block_descriptor_32_e32_v16?0"NSRemoteViewController"8l
+ __block_literal_global.120
+ __block_literal_global.17
+ __block_literal_global.276
+ __block_literal_global.36
+ __block_literal_global.66
+ _objc_msgSend$deliveredOneTimeCodeAvailabilityObserver
+ _objc_msgSend$safariPlatformSupport:hasDeliveredOneTimeCodesForAutoFillDidChange:
+ _objc_msgSend$setDeliveredOneTimeCodeAvailabilityObserver:
+ _objc_msgSend$setHasDeliveredOneTimeCodes:
+ displayOTPAutoFillRelativeToRect:ofView:oneTimeCodeMode:completionHandler:.onceToken
- GCC_except_table40
- __101-[SPSafariPlatformSupport displayOTPAutoFillRelativeToRect:ofView:oneTimeCodeMode:completionHandler:]_block_invoke.cold.1
- __54-[SPSafariPlatformSupport showOtherPasswordsSelected:]_block_invoke.83
- __68-[SPSafariPlatformSupport showExternalCredentialListWithIdentifier:]_block_invoke.98
- __78-[SPSafariPlatformSupport showExternalCredentialAuthenticationWithIdentifier:]_block_invoke.110
- __88-[SPSafariPlatformSupport _observeNotificationsForTextField:keyWindow:isForOneTimeCode:]_block_invoke.51
- __88-[SPSafariPlatformSupport _observeNotificationsForTextField:keyWindow:isForOneTimeCode:]_block_invoke.58
- __block_literal_global.15
- __block_literal_global.257
- __block_literal_global.63

```
