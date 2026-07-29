## nfsd

> `/sbin/nfsd`

```diff

-339.0.0.0.0
-  __TEXT.__text: 0xe774
-  __TEXT.__auth_stubs: 0xa50
-  __TEXT.__const: 0x90
-  __TEXT.__cstring: 0x3d32
-  __TEXT.__unwind_info: 0x1b8
-  __DATA_CONST.__auth_got: 0x528
-  __DATA_CONST.__got: 0x68
+343.100.5.0.0
+  __TEXT.__text: 0xf5bc
+  __TEXT.__auth_stubs: 0xb40
+  __TEXT.__const: 0xa0
+  __TEXT.__cstring: 0x4429
+  __TEXT.__unwind_info: 0x1f8
+  __DATA_CONST.__auth_got: 0x5a0
+  __DATA_CONST.__got: 0x78
   __DATA_CONST.__auth_ptr: 0x10
-  __DATA_CONST.__const: 0xd8
+  __DATA_CONST.__const: 0x198
   __DATA_CONST.__cfstring: 0xc0
-  __DATA.__data: 0x66
-  __DATA.__common: 0x628
-  __DATA.__bss: 0x428
+  __DATA.__data: 0x60c
+  __DATA.__common: 0x630
+  __DATA.__bss: 0x610
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/DiskArbitration.framework/Versions/A/DiskArbitration
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /System/Library/PrivateFrameworks/oncrpc.framework/Versions/A/oncrpc
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libutil.dylib
-  UUID: 8C600915-DF72-35E0-99DE-2654D9BFEE9E
-  Functions: 112
-  Symbols:   181
+  UUID: 503CF149-11CC-34B2-9A1E-0CAA0FC53C06
+  Functions: 134
+  Symbols:   199
   CStrings:  0
 
Symbols:
+ __NSConcreteGlobalBlock
+ __NSConcreteStackBlock
+ __dispatch_source_type_timer
+ __newrpclib_netid2socparms
+ __newrpclib_svc_getnetid
+ _analytics_send_event_lazy
+ _dispatch_resume
+ _dispatch_source_cancel
+ _dispatch_source_create
+ _dispatch_source_set_event_handler
+ _dispatch_source_set_timer
+ _getenv
+ _memcmp
+ _xpc_dictionary_create_empty
+ _xpc_dictionary_set_bool
+ _xpc_dictionary_set_int64
+ _xpc_dictionary_set_string
+ _xpc_dictionary_set_uint64

```
