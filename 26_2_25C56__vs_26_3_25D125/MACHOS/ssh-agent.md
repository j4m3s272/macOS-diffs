## ssh-agent

> `/usr/bin/ssh-agent`

```diff

-354.0.3.0.0
-  __TEXT.__text: 0x181a8
-  __TEXT.__auth_stubs: 0xcc0
+354.80.3.0.0
+  __TEXT.__text: 0x18720
+  __TEXT.__auth_stubs: 0xc10
   __TEXT.__const: 0x1bfa0
-  __TEXT.__cstring: 0x37f5
-  __TEXT.__info_plist: 0x4b4
-  __TEXT.__unwind_info: 0x3d0
-  __DATA_CONST.__auth_got: 0x660
+  __TEXT.__cstring: 0x3966
+  __TEXT.__info_plist: 0x4b5
+  __TEXT.__unwind_info: 0x3e8
+  __DATA_CONST.__auth_got: 0x608
   __DATA_CONST.__got: 0x48
   __DATA_CONST.__auth_ptr: 0x18
   __DATA_CONST.__const: 0x968

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 93888FAC-668E-3415-895C-7E076796C3B3
-  Functions: 304
-  Symbols:   224
+  UUID: 351DABD7-32BC-3C26-9AB5-28948247EA1B
+  Functions: 309
+  Symbols:   213
   CStrings:  0
 
Symbols:
+ _arc4random_uniform
+ _closedir
+ _connect
+ _gethostname
+ _getpwuid
+ _getsockopt
+ _lstat
+ _memcmp
+ _mkdir
+ _opendir
+ _readdir
- _EC_GROUP_get_curve_name
- _EC_KEY_METHOD_free
- _EC_KEY_METHOD_get_init
- _EC_KEY_METHOD_get_sign
- _EC_KEY_METHOD_new
- _EC_KEY_METHOD_set_init
- _EC_KEY_METHOD_set_sign
- _EC_KEY_OpenSSL
- _EC_KEY_get_method
- _EC_KEY_set_method
- _RSA_get_default_method
- _RSA_get_method
- _RSA_meth_dup
- _RSA_meth_free
- _RSA_meth_get_finish
- _RSA_meth_set1_name
- _RSA_meth_set_finish
- _RSA_meth_set_priv_enc
- _RSA_set_method
- _RSA_size
- _mmap
- _munmap

```
