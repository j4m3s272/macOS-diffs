## AppleAccount

> `/System/Library/PrivateFrameworks/AppleAccount.framework/Versions/A/AppleAccount`

```diff

-1037.125.6.0.0
-  __TEXT.__text: 0x1f5784
+1037.250.2.0.0
+  __TEXT.__text: 0x1f6df4
   __TEXT.__auth_stubs: 0x1030
-  __TEXT.__objc_methlist: 0xab7c
-  __TEXT.__cstring: 0xe64b
+  __TEXT.__objc_methlist: 0xac54
   __TEXT.__const: 0x3b338
   __TEXT.__gcc_except_tab: 0x2358
-  __TEXT.__oslogstring: 0xf2bb
+  __TEXT.__oslogstring: 0xf4db
+  __TEXT.__cstring: 0xe77b
   __TEXT.__dlopen_cstrs: 0x2d3
   __TEXT.__constg_swiftt: 0x2d8
   __TEXT.__swift5_typeref: 0x2ed

   __TEXT.__swift5_capture: 0x90
   __TEXT.__swift_as_entry: 0x14
   __TEXT.__swift_as_ret: 0x14
-  __TEXT.__unwind_info: 0x2f40
+  __TEXT.__unwind_info: 0x2f80
   __TEXT.__eh_frame: 0x470
-  __TEXT.__objc_classname: 0x1f44
-  __TEXT.__objc_methname: 0x1524d
-  __TEXT.__objc_methtype: 0x2f77
-  __TEXT.__objc_stubs: 0xba40
+  __TEXT.__objc_classname: 0x1f5c
+  __TEXT.__objc_methname: 0x15577
+  __TEXT.__objc_methtype: 0x3011
+  __TEXT.__objc_stubs: 0xbc00
   __DATA_CONST.__got: 0xc90
-  __DATA_CONST.__const: 0x21a0
-  __DATA_CONST.__objc_classlist: 0x7e8
+  __DATA_CONST.__const: 0x21b0
+  __DATA_CONST.__objc_classlist: 0x7f0
   __DATA_CONST.__objc_catlist: 0x98
   __DATA_CONST.__objc_protolist: 0x1d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4c70
+  __DATA_CONST.__objc_selrefs: 0x4d00
   __DATA_CONST.__objc_protorefs: 0x78
-  __DATA_CONST.__objc_superrefs: 0x568
+  __DATA_CONST.__objc_superrefs: 0x570
   __DATA_CONST.__objc_arraydata: 0xe0
   __AUTH_CONST.__auth_got: 0x828
   __AUTH_CONST.__auth_ptr: 0x250
   __AUTH_CONST.__const: 0xbfc0
-  __AUTH_CONST.__cfstring: 0xc600
-  __AUTH_CONST.__objc_const: 0x23178
+  __AUTH_CONST.__cfstring: 0xc740
+  __AUTH_CONST.__objc_const: 0x23250
   __AUTH_CONST.__objc_intobj: 0x120
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x108
-  __AUTH.__objc_data: 0x9f8
+  __AUTH.__objc_data: 0xa48
   __AUTH.__data: 0x1d8
-  __DATA.__objc_ivar: 0xb78
-  __DATA.__data: 0x1b10
+  __DATA.__objc_ivar: 0xb7c
+  __DATA.__data: 0x1b50
   __DATA.__bss: 0xf80
   __DATA.__common: 0xa20
   __DATA_DIRTY.__objc_data: 0x4740
-  __DATA_DIRTY.__data: 0xa0
+  __DATA_DIRTY.__data: 0x90
   __DATA_DIRTY.__bss: 0x240
   __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 493330C0-98DB-35AD-9B74-E73ED65AD203
-  Functions: 4921
-  Symbols:   11297
+  UUID: CFC6ADB3-48FD-396F-A1A5-1E9753B96C90
+  Functions: 4949
+  Symbols:   11358
   CStrings:  0
 
Symbols:
+ -[AAPrivacyConsentManager .cxx_destruct]
+ -[AAPrivacyConsentManager accountManager]
+ -[AAPrivacyConsentManager createAuthenticationController]
+ -[AAPrivacyConsentManager createConsentConfigurationWithVersion:]
+ -[AAPrivacyConsentManager getConsentStatusForAccount:completion:]
+ -[AAPrivacyConsentManager getConsentStatusForAccount:completion:].cold.1
+ -[AAPrivacyConsentManager getCurrentConsentVersionWithError:]
+ -[AAPrivacyConsentManager getCurrentConsentVersionWithError:].cold.1
+ -[AAPrivacyConsentManager getStoredConsentVersionForAccount:]
+ -[AAPrivacyConsentManager getStoredConsentVersionForAccount:].cold.1
+ -[AAPrivacyConsentManager initWithAccountManager:]
+ -[AAPrivacyConsentManager init]
+ -[AAPrivacyConsentManager performConsentUpdateWithController:configInfo:altDSID:completion:]
+ -[AAPrivacyConsentManager recordConsentAcknowledgmentForAccount:completion:]
+ -[AAPrivacyConsentManager recordConsentAcknowledgmentForAccount:completion:].cold.1
+ -[AAPrivacyConsentManager setAccountManager:]
+ -[AAPrivacyConsentManager shouldPresentConsentForAccount:currentVersion:storedVersion:error:]
+ -[AAPrivacyConsentManager shouldPresentConsentUIForAccount:completion:]
+ -[AAPrivacyConsentManager shouldPresentConsentUIForAccount:completion:].cold.1
+ -[AAPrivacyConsentManager updateIdMSConsentVersion:forAccount:completion:]
+ -[AAPrivacyConsentManager updateLocalConsentVersion:forAccount:]
+ -[AAPrivacyConsentManager updateLocalConsentVersion:forAccount:].cold.1
+ -[AAPrivacyConsentManager updateLocalConsentVersion:forAccount:].cold.2
+ OBJC_IVAR_$_AAPrivacyConsentManager._accountManager
+ _AAPrivacyConsentErrorDomain
+ _OBJC_CLASS_$_AAPrivacyConsentManager
+ _OBJC_METACLASS_$_AAPrivacyConsentManager
+ __76-[AAPrivacyConsentManager recordConsentAcknowledgmentForAccount:completion:]_block_invoke.cold.1
+ __92-[AAPrivacyConsentManager performConsentUpdateWithController:configInfo:altDSID:completion:]_block_invoke.cold.1
+ __OBJC_$_INSTANCE_METHODS_AAPrivacyConsentManager
+ __OBJC_$_INSTANCE_VARIABLES_AAPrivacyConsentManager
+ __OBJC_$_PROP_LIST_AAPrivacyConsentManager
+ __OBJC_CLASS_RO_$_AAPrivacyConsentManager
+ __OBJC_METACLASS_RO_$_AAPrivacyConsentManager
+ ___76-[AAPrivacyConsentManager recordConsentAcknowledgmentForAccount:completion:]_block_invoke
+ ___92-[AAPrivacyConsentManager performConsentUpdateWithController:configInfo:altDSID:completion:]_block_invoke
+ _objc_msgSend$accountManager
+ _objc_msgSend$appleAccountConsentVersionForAccount:
+ _objc_msgSend$authKitAccountWithAltDSID:error:
+ _objc_msgSend$createAuthenticationController
+ _objc_msgSend$createConsentConfigurationWithVersion:
+ _objc_msgSend$getCurrentConsentVersionWithError:
+ _objc_msgSend$getStoredConsentVersionForAccount:
+ _objc_msgSend$initWithAccountManager:
+ _objc_msgSend$performConsentUpdateWithController:configInfo:altDSID:completion:
+ _objc_msgSend$setAppleAccountConsentVersion:forAccount:error:
+ _objc_msgSend$setConfigurationInfo:forIdentifier:forAltDSID:completion:
+ _objc_msgSend$shouldPresentConsentForAccount:currentVersion:storedVersion:error:
+ _objc_msgSend$updateIdMSConsentVersion:forAccount:completion:
+ _objc_msgSend$updateLocalConsentVersion:forAccount:

```
