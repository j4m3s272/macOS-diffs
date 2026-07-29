## mobileassetd

> `/usr/libexec/mobileassetd`

```diff

-1837.80.27.0.1
-  __TEXT.__text: 0x63c4
-  __TEXT.__stubs: 0x270
-  __TEXT.__objc_stubs: 0xb20
-  __TEXT.__objc_methlist: 0x1f0
-  __TEXT.__const: 0xe8
-  __TEXT.__cstring: 0x5a7
-  __TEXT.__oslogstring: 0x13b7
-  __TEXT.__gcc_except_tab: 0x1cc
-  __TEXT.__objc_methname: 0x746
-  __TEXT.__objc_classname: 0x29
-  __TEXT.__objc_methtype: 0xcf
-  __TEXT.__info_plist: 0x3e7
-  __TEXT.__unwind_info: 0x170
-  __DATA_CONST.__got: 0x280
-  __DATA_CONST.__const: 0x180
-  __DATA_CONST.__cfstring: 0x960
-  __DATA_CONST.__objc_classlist: 0x10
+1837.101.1.0.0
+  __TEXT.__text: 0xe0
+  __TEXT.__auth_stubs: 0x80
+  __TEXT.__const: 0x50
+  __TEXT.__oslogstring: 0x21
+  __TEXT.__info_plist: 0x652
+  __TEXT.__unwind_info: 0x58
+  __DATA_CONST.__auth_got: 0x40
+  __DATA_CONST.__got: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__objc_intobj: 0x60
-  __DATA_CONST.__objc_arraydata: 0x10
-  __DATA_CONST.__objc_arrayobj: 0x18
-  __DATA.__objc_const: 0x230
-  __DATA.__objc_selrefs: 0x2f8
-  __DATA.__objc_ivar: 0x4
-  __DATA.__objc_data: 0xa0
-  __DATA.__bss: 0x58
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
-  - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
-  - /System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag
+  - /System/Library/PrivateFrameworks/MobileAssetDaemon.framework/Versions/A/MobileAssetDaemon
   - /System/Library/PrivateFrameworks/SoftwareUpdateCoreSupport.framework/Versions/A/SoftwareUpdateCoreSupport
-  - /usr/lib/libMobileGestalt.dylib
+  - /System/Library/PrivateFrameworks/StreamingExtractor.framework/Versions/A/StreamingExtractor
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: AA309E2A-4FAC-398B-B533-C84BE830730C
-  Functions: 81
-  Symbols:   89
+  UUID: 96928BA8-0B43-3558-B1DA-3958EE830F1F
+  Functions: 1
+  Symbols:   13
   CStrings:  0
 
Symbols:
+ _CFBundleGetIdentifier
+ _CFBundleGetMainBundle
+ ___NSDictionary0__struct
+ __os_log_default
+ _mobileassetd_main
- _CFPreferencesCopyAppValue
- _MKBGetDeviceLockState
- _NSDebugDescriptionErrorKey
- _NSFileGroupOwnerAccountID
- _NSFileOwnerAccountID
- _NSFilePosixPermissions
- _NSPOSIXErrorDomain
- _NSStringFromClass
- _NSUnderlyingErrorKey
- _OBJC_CLASS_$_NSConstantArray
- _OBJC_CLASS_$_NSConstantIntegerNumber
- _OBJC_CLASS_$_NSData
- _OBJC_CLASS_$_NSDate
- _OBJC_CLASS_$_NSDictionary
- _OBJC_CLASS_$_NSError
- _OBJC_CLASS_$_NSFileManager
- _OBJC_CLASS_$_NSMutableArray
- _OBJC_CLASS_$_NSMutableDictionary
- _OBJC_CLASS_$_NSNumber
- _OBJC_CLASS_$_NSObject
- _OBJC_CLASS_$_NSPropertyListSerialization
- _OBJC_CLASS_$_NSSet
- _OBJC_CLASS_$_NSString
- _OBJC_CLASS_$_NSURL
- _OBJC_CLASS_$_NSUUID
- _OBJC_CLASS_$_SUCore
- _OBJC_CLASS_$_SUCoreDevice
- _OBJC_CLASS_$_SUCoreRestoreVersion
- _OBJC_METACLASS_$_NSObject
- __Block_object_assign
- __Block_object_dispose
- __NSConcreteGlobalBlock
- __NSConcreteStackBlock
- __NSGetMachExecuteHeader
- __Unwind_Resume
- ___CFConstantStringClassReference
- ___MABrainStartupTransaction
- ___error
- ___kCFBooleanTrue
- ___objc_personality_v0
- ___sandbox_ms
- __objc_empty_cache
- _close
- _dispatch_once
- _dispatch_queue_create
- _dispatch_sync
- _dlclose
- _dlerror
- _dlopen
- _dlsym
- _free
- _fsctl
- _getpid
- _graftdmg
- _kMKBUserSessionIDKey
- _lstat
- _malloc_type_malloc
- _objc_alloc
- _objc_alloc_init
- _objc_autoreleaseReturnValue
- _objc_msgSend
- _objc_msgSendSuper2
- _objc_opt_class
- _objc_opt_isKindOfClass
- _objc_release
- _objc_retain
- _objc_retainAutorelease
- _objc_retainAutoreleaseReturnValue
- _objc_retainAutoreleasedReturnValue
- _objc_retainBlock
- _objc_storeStrong
- _open
- _os_log_create
- _os_variant_has_internal_content
- _rename
- _strerror
- _sysctlbyname
- _ungraftdmg
- _uuid_clear
- _uuid_copy
- _uuid_unparse_lower

```
