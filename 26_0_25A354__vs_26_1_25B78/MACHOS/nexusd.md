## nexusd

> `/usr/libexec/nexusd`

```diff

-800.15.0.0.0
-  __TEXT.__text: 0xc94
-  __TEXT.__auth_stubs: 0x340
-  __TEXT.__cstring: 0x74
+810.19.0.0.0
+  __TEXT.__text: 0x648
+  __TEXT.__auth_stubs: 0x240
+  __TEXT.__cstring: 0x1d
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__const: 0x30
+  __TEXT.__const: 0x1a
   __TEXT.__constg_swiftt: 0x28
   __TEXT.__swift5_typeref: 0x10
   __TEXT.__swift5_fieldmd: 0x10
   __TEXT.__swift5_types: 0x4
-  __TEXT.__gcc_except_tab: 0xc4
-  __TEXT.__oslogstring: 0x184
-  __TEXT.__objc_classname: 0x1
-  __TEXT.__info_plist: 0x4c9
-  __TEXT.__unwind_info: 0x98
-  __DATA_CONST.__auth_got: 0x1a8
-  __DATA_CONST.__got: 0x48
+  __TEXT.__info_plist: 0x4c8
+  __TEXT.__unwind_info: 0x78
+  __DATA_CONST.__auth_got: 0x120
+  __DATA_CONST.__got: 0x30
   __DATA_CONST.__auth_ptr: 0x10
-  __DATA_CONST.__const: 0xd8
+  __DATA_CONST.__const: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA.__data: 0x20
-  __DATA.__bss: 0x10
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
+  - /System/Library/PrivateFrameworks/CoreUtilsSwift.framework/Versions/A/CoreUtilsSwift
   - /System/Library/PrivateFrameworks/Nexus.framework/Versions/A/Nexus
   - /System/Library/PrivateFrameworks/NexusDaemon.framework/Versions/A/NexusDaemon
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
-  - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswift_DarwinFoundation3.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 97B7DA78-F70E-381C-80B5-76618EB7A3CB
-  Functions: 15
-  Symbols:   79
+  UUID: 7D664BD1-EB54-35FB-AE01-F51691BECE8C
+  Functions: 8
+  Symbols:   57
   CStrings:  0
 
Symbols:
+ _$s11NexusDaemon8NXDaemonC13dispatchQueue11environmentACSo03OS_D6_queueC_14CoreUtilsSwift19CUEnvironmentValuesVtcfc
+ _$s14CoreUtilsSwift19CUEnvironmentValuesV13dispatchQueueSo03OS_F13_queue_serialCvg
+ _$s14CoreUtilsSwift19CUEnvironmentValuesV13dispatchQueueSo03OS_F13_queue_serialCvs
+ _$s14CoreUtilsSwift19CUEnvironmentValuesVACycfC
+ _$s14CoreUtilsSwift19CUEnvironmentValuesVMa
+ _$s5Nexus11NXConstantsO12logSubsystemSSvgZ
+ _$s5Nexus11NXConstantsO14daemonBundleIDSSvgZ
+ _$sSS11utf8CStrings15ContiguousArrayVys4Int8VGvg
+ _$sSo24OS_dispatch_queue_serialC8DispatchE10AttributesVMa
+ _$sSo24OS_dispatch_queue_serialC8DispatchE10AttributesVMn
+ _$sSo24OS_dispatch_queue_serialC8DispatchE10AttributesVs10SetAlgebraACMc
+ _$sSo24OS_dispatch_queue_serialC8DispatchE5label3qos10attributes20autoreleaseFrequency6targetABSS_AC0E3QoSVAbCE10AttributesVSo0a1_b1_C0CACE011AutoreleaseJ0OANSgtcfC
+ _CUEnterSandbox
+ _OBJC_CLASS_$_OS_dispatch_queue_serial
+ _swift_bridgeObjectRelease
- _$s11NexusDaemon25NXDaemonEnvironmentDarwinVAA0cD0AAWP
- _$s11NexusDaemon25NXDaemonEnvironmentDarwinVACycfC
- _$s11NexusDaemon25NXDaemonEnvironmentDarwinVMa
- _$s11NexusDaemon8NXDaemonC13dispatchQueue11environmentACSo03OS_D6_queueC_AA0C11Environment_ptcfc
- _$sSo17OS_dispatch_queueC8DispatchE10AttributesVMa
- _$sSo17OS_dispatch_queueC8DispatchE10AttributesVMn
- _$sSo17OS_dispatch_queueC8DispatchE10AttributesVs10SetAlgebraACMc
- _$sSo17OS_dispatch_queueC8DispatchE5label3qos10attributes20autoreleaseFrequency6targetABSS_AC0D3QoSVAbCE10AttributesVAbCE011AutoreleaseI0OABSgtcfC
- _OBJC_CLASS_$_OS_dispatch_queue
- __NSConcreteGlobalBlock
- __NSConcreteStackBlock
- __Unwind_Resume
- ___error
- ___objc_personality_v0
- ___stack_chk_fail
- ___stack_chk_guard
- __os_log_error_impl
- __set_user_dir_suffix
- __swift_FORCE_LOAD_$_swiftOSLog
- _bzero
- _confstr
- _dispatch_once
- _free
- _getenv
- _getpwuid
- _getuid
- _objc_release
- _objc_retain
- _objc_retainAutoreleaseReturnValue
- _objc_retainAutoreleasedReturnValue
- _objc_retainBlock
- _objc_terminate
- _os_log_create
- _os_log_type_enabled
- _realpath$DARWIN_EXTSN
- _sandbox_init_with_parameters
- _swift_allocBox

```
