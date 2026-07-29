## mod_authnz_ldap.so

> `/usr/libexec/apache2/mod_authnz_ldap.so`

```diff

-880.0.0.0.0
-  __TEXT.__text: 0xe260
-  __TEXT.__auth_stubs: 0x380
-  __TEXT.__cstring: 0x28b6
+884.0.0.0.0
+  __TEXT.__text: 0xf5ac
+  __TEXT.__auth_stubs: 0x370
+  __TEXT.__cstring: 0x2c2a
   __TEXT.__unwind_info: 0x88
-  __DATA_CONST.__auth_got: 0x1c0
+  __DATA_CONST.__auth_got: 0x1b8
   __DATA_CONST.__got: 0x10
   __DATA_CONST.__auth_ptr: 0x8
-  __DATA_CONST.__const: 0x380
+  __DATA_CONST.__const: 0x390
   __DATA.__data: 0x88
   __DATA.__bss: 0x50
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcrypto.46.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: 972B2B92-FAF6-30A5-B98F-F9DED6449408
-  Functions: 28
-  Symbols:   108
+  UUID: E86F4A5C-2983-39C5-97A6-D94F0A59218F
+  Functions: 29
+  Symbols:   109
   CStrings:  0
 
Symbols:
+ _authz_ldapsearch_provider
+ _ldapsearch_check_authorization
- ___strcat_chk

```
