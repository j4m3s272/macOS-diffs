## AddressBookCore

> `/System/Library/PrivateFrameworks/AddressBookCore.framework/Versions/A/AddressBookCore`

```diff

-2732.200.21.0.0
-  __TEXT.__text: 0xefefc
+2732.300.11.1.1
+  __TEXT.__text: 0xf00cc
   __TEXT.__auth_stubs: 0x1060
-  __TEXT.__objc_methlist: 0x12b54
-  __TEXT.__const: 0x1d4
-  __TEXT.__cstring: 0xc93e
-  __TEXT.__gcc_except_tab: 0x412c
-  __TEXT.__oslogstring: 0x57ef
+  __TEXT.__objc_methlist: 0x12b4c
+  __TEXT.__const: 0x1e4
+  __TEXT.__cstring: 0xc936
+  __TEXT.__gcc_except_tab: 0x414c
+  __TEXT.__oslogstring: 0x5987
   __TEXT.__dlopen_cstrs: 0x239
-  __TEXT.__unwind_info: 0x5558
+  __TEXT.__unwind_info: 0x5550
   __TEXT.__objc_classname: 0x2d0e
-  __TEXT.__objc_methname: 0x2375f
+  __TEXT.__objc_methname: 0x23732
   __TEXT.__objc_methtype: 0x3644
-  __TEXT.__objc_stubs: 0x1e2a0
+  __TEXT.__objc_stubs: 0x1e280
   __DATA_CONST.__got: 0x1820
   __DATA_CONST.__const: 0x2310
   __DATA_CONST.__objc_classlist: 0xb28
   __DATA_CONST.__objc_catlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x1f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x92b8
+  __DATA_CONST.__objc_selrefs: 0x92b0
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x698
   __DATA_CONST.__objc_arraydata: 0x148
   __AUTH_CONST.__auth_got: 0x840
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x5b20
-  __AUTH_CONST.__cfstring: 0xe360
+  __AUTH_CONST.__cfstring: 0xe340
   __AUTH_CONST.__objc_const: 0x19f18
   __AUTH_CONST.__objc_arrayobj: 0xc0
   __AUTH_CONST.__objc_intobj: 0x210

   __DATA.__objc_ivar: 0xb7c
   __DATA.__data: 0x1af8
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0xc68
+  __DATA.__bss: 0xc88
   __DATA_DIRTY.__objc_data: 0x15e0
   __DATA_DIRTY.__data: 0x58
-  __DATA_DIRTY.__bss: 0x418
+  __DATA_DIRTY.__bss: 0x3f8
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7AB245D8-C63E-333E-8ECB-A9802FFA71BD
+  UUID: E4227697-A965-3740-9A69-EE1CAA73CCA0
   Functions: 7299
-  Symbols:   17930
+  Symbols:   17929
   CStrings:  0
 
Symbols:
+ -[ABAccountRepository replaceAccountWithIdentifier:options:]
+ -[ABAccountRepository replaceAccountWithIdentifier:options:].cold.1
+ -[ABAccountRepository setDefaultAccountPreference:]
+ -[ABAccountRepository setEnabled:forAccountWithIdentifier:].cold.3
+ GCC_except_table106
+ GCC_except_table111
+ GCC_except_table116
+ GCC_except_table137
+ GCC_except_table71
+ GCC_except_table88
+ __42-[ABAccountRepository defaultableAccounts]_block_invoke.67
+ __60-[ABAccountRepository replaceAccountWithIdentifier:options:]_block_invoke.cold.1
+ __69-[ABAccountRepository runWithLockLoadingExistingAccountsIfNecessary:]_block_invoke.77
+ __69-[ABAccountRepository runWithLockLoadingExistingAccountsIfNecessary:]_block_invoke.77.cold.1
+ __69-[ABAccountRepository runWithLockLoadingExistingAccountsIfNecessary:]_block_invoke.77.cold.2
+ ___60-[ABAccountRepository replaceAccountWithIdentifier:options:]_block_invoke
+ __block_literal_global.91
+ _objc_msgSend$replaceAccountWithIdentifier:options:
+ builtInProperties.cn_once_object_7
+ builtInProperties.cn_once_token_7
+ valueSanitizer.cn_once_object_8
+ valueSanitizer.cn_once_token_8
- -[ABAccountRepository replaceAccountWithIdentifier:]
- -[ABAccountRepository replaceAccountWithIdentifier:shouldPostResetNotification:]
- -[ABAccountRepository replaceAccountWithIdentifier:shouldPostResetNotification:].cold.1
- -[ABAccountRepository replaceAccountWithIdentifier:shouldPostResetNotification:].cold.2
- -[ABAccountRepository replaceSourceWithUid:]
- GCC_except_table108
- GCC_except_table118
- GCC_except_table133
- GCC_except_table139
- GCC_except_table90
- __42-[ABAccountRepository defaultableAccounts]_block_invoke.73
- __69-[ABAccountRepository runWithLockLoadingExistingAccountsIfNecessary:]_block_invoke.82
- __69-[ABAccountRepository runWithLockLoadingExistingAccountsIfNecessary:]_block_invoke.82.cold.1
- __69-[ABAccountRepository runWithLockLoadingExistingAccountsIfNecessary:]_block_invoke.82.cold.2
- __80-[ABAccountRepository replaceAccountWithIdentifier:shouldPostResetNotification:]_block_invoke.cold.1
- ___80-[ABAccountRepository replaceAccountWithIdentifier:shouldPostResetNotification:]_block_invoke
- __block_literal_global.80
- __block_literal_global.96
- _objc_msgSend$replaceAccountWithIdentifier:
- _objc_msgSend$replaceAccountWithIdentifier:shouldPostResetNotification:
- builtInProperties.cn_once_object_2
- builtInProperties.cn_once_token_2
- valueSanitizer.cn_once_object_3
- valueSanitizer.cn_once_token_3

```
