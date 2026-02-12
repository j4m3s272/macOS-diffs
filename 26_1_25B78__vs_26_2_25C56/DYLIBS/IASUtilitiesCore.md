## IASUtilitiesCore

> `/System/Library/PrivateFrameworks/IASUtilitiesCore.framework/Versions/A/IASUtilitiesCore`

```diff

-659.0.0.0.0
-  __TEXT.__text: 0x3cd7c
-  __TEXT.__auth_stubs: 0x11a0
-  __TEXT.__objc_methlist: 0x1b54
+661.0.0.0.0
+  __TEXT.__text: 0x3d1f8
+  __TEXT.__auth_stubs: 0x1180
+  __TEXT.__objc_methlist: 0x1b9c
   __TEXT.__const: 0x1789
-  __TEXT.__cstring: 0x55fd
-  __TEXT.__gcc_except_tab: 0x564
-  __TEXT.__oslogstring: 0xc34
-  __TEXT.__unwind_info: 0xc90
-  __TEXT.__objc_classname: 0x2c2
-  __TEXT.__objc_methname: 0x3dbf
-  __TEXT.__objc_methtype: 0xd7c
-  __TEXT.__objc_stubs: 0x32c0
-  __DATA_CONST.__got: 0x280
+  __TEXT.__cstring: 0x561c
+  __TEXT.__gcc_except_tab: 0x56c
+  __TEXT.__oslogstring: 0xc67
+  __TEXT.__unwind_info: 0xca8
+  __TEXT.__objc_classname: 0x2c3
+  __TEXT.__objc_methname: 0x3e8d
+  __TEXT.__objc_methtype: 0xd8e
+  __TEXT.__objc_stubs: 0x3360
+  __DATA_CONST.__got: 0x278
   __DATA_CONST.__const: 0x1680
   __DATA_CONST.__objc_classlist: 0xc0
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1038
+  __DATA_CONST.__objc_selrefs: 0x1070
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x90
   __DATA_CONST.__objc_arraydata: 0x30
-  __AUTH_CONST.__auth_got: 0x8e0
-  __AUTH_CONST.__auth_ptr: 0x40
+  __AUTH_CONST.__auth_got: 0x8d0
+  __AUTH_CONST.__auth_ptr: 0x50
   __AUTH_CONST.__const: 0x530
-  __AUTH_CONST.__cfstring: 0x1680
-  __AUTH_CONST.__objc_const: 0x2b48
+  __AUTH_CONST.__cfstring: 0x16c0
+  __AUTH_CONST.__objc_const: 0x2b78
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x578
-  __DATA.__objc_ivar: 0x22c
+  __DATA.__objc_ivar: 0x230
   __DATA.__data: 0xb9a
   __DATA.__bss: 0xb5
   __DATA.__common: 0x20

   - /usr/lib/liblzma.5.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 4167DB6E-A203-3D18-8E01-1748A0A5BF09
-  Functions: 1602
-  Symbols:   3355
+  UUID: BF635A87-F87B-3074-B522-BDFA437CD8D1
+  Functions: 1612
+  Symbols:   3368
   CStrings:  0
 
Symbols:
+ -[IASAuthenticationManager _authenticateHeadless]
+ -[IASAuthenticationManager _authenticateWithCLI:]
+ -[IASAuthenticationManager _authenticateWithDelegatedAccount]
+ -[IASAuthenticationManager _authenticateWithKeytab]
+ -[IASAuthenticationManager _usernameFromPrincipal:]
+ -[IASAuthenticationManager setUserDefaults:]
+ -[IASAuthenticationManager userDefaults]
+ OBJC_IVAR_$_IASAuthenticationManager._userDefaults
+ _AKSGetKeyBagStats
+ _OBJC_CLASS_$_NSUserDefaults
+ _OUTLINED_FUNCTION_75
+ _objc_msgSend$_authenticateHeadless
+ _objc_msgSend$_authenticateWithCLI:
+ _objc_msgSend$_authenticateWithDelegatedAccount
+ _objc_msgSend$_authenticateWithKeytab
+ _objc_msgSend$_usernameFromPrincipal:
+ _objc_msgSend$addSuiteNamed:
+ _objc_msgSend$componentsSeparatedByString:
+ _objc_msgSend$stringForKey:
+ _seconds_to_day
- -[IASAuthenticationManager _authenticateWithKeytabIfSet]
- _CFPreferencesCopyAppValue
- _CFPreferencesCopyValue
- _kCFPreferencesAnyUser
- _kCFPreferencesCurrentHost
- _objc_msgSend$_authenticateWithKeytabIfSet
- _objc_msgSend$hasSuffix:
- _objc_msgSend$substringToIndex:

```
