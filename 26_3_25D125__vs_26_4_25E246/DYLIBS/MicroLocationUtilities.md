## MicroLocationUtilities

> `/System/Library/PrivateFrameworks/MicroLocationUtilities.framework/Versions/A/MicroLocationUtilities`

```diff

-35.0.1.0.0
-  __TEXT.__text: 0x7efc
-  __TEXT.__auth_stubs: 0x4b0
-  __TEXT.__objc_methlist: 0xbd8
-  __TEXT.__const: 0x90
-  __TEXT.__gcc_except_tab: 0xec
-  __TEXT.__cstring: 0x390
+59.0.1.0.15
+  __TEXT.__text: 0x8368
+  __TEXT.__auth_stubs: 0x4f0
+  __TEXT.__objc_methlist: 0xc60
+  __TEXT.__const: 0x98
+  __TEXT.__cstring: 0x3de
+  __TEXT.__gcc_except_tab: 0xe8
   __TEXT.__oslogstring: 0x3a4
-  __TEXT.__unwind_info: 0x320
-  __TEXT.__objc_classname: 0x18c
-  __TEXT.__objc_methname: 0x1518
-  __TEXT.__objc_methtype: 0x61f
-  __TEXT.__objc_stubs: 0x1420
-  __DATA_CONST.__got: 0xe0
+  __TEXT.__unwind_info: 0x378
+  __TEXT.__objc_classname: 0x1ae
+  __TEXT.__objc_methname: 0x157a
+  __TEXT.__objc_methtype: 0x97b
+  __TEXT.__objc_stubs: 0x1460
+  __DATA_CONST.__got: 0xe8
   __DATA_CONST.__const: 0x40
-  __DATA_CONST.__objc_classlist: 0x98
+  __DATA_CONST.__objc_classlist: 0xa8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x720
+  __DATA_CONST.__objc_selrefs: 0x760
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x50
-  __AUTH_CONST.__auth_got: 0x268
-  __AUTH_CONST.__const: 0x710
-  __AUTH_CONST.__cfstring: 0x2c0
-  __AUTH_CONST.__objc_const: 0x1488
-  __AUTH.__objc_data: 0x1e0
+  __DATA_CONST.__objc_superrefs: 0x58
+  __AUTH_CONST.__auth_got: 0x288
+  __AUTH_CONST.__const: 0x750
+  __AUTH_CONST.__cfstring: 0x340
+  __AUTH_CONST.__objc_const: 0x15f0
+  __AUTH.__objc_data: 0x230
   __AUTH.__data: 0x18
-  __DATA.__objc_ivar: 0x54
+  __DATA.__objc_ivar: 0x5c
   __DATA.__data: 0x2a0
-  __DATA.__bss: 0x60
-  __DATA_DIRTY.__objc_data: 0x410
+  __DATA.__bss: 0x70
+  __DATA_DIRTY.__objc_data: 0x460
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x78
+  __DATA_DIRTY.__bss: 0x88
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 99DE2C2A-77AC-37F6-84F5-23AC8892C9D6
-  Functions: 273
-  Symbols:   820
+  UUID: 483ECE84-D381-3624-9F50-13419687B69B
+  Functions: 291
+  Symbols:   864
   CStrings:  0
 
Symbols:
+ +[ULFeatureFlags featureFlagsDescription]
+ +[ULFeatureFlags pil]
+ +[ULFeatureFlags pil].cold.1
+ +[ULMemoryLoadHelper formatBytes:]
+ +[ULPlatform supportsExclave]
+ +[ULPlatform supportsExclave].cold.1
+ -[ULMemoryLoadHelper init]
+ -[ULMemoryLoadHelper load]
+ -[ULMemoryLoadHelper measure]
+ -[ULMemoryLoadHelper peakLoad]
+ -[ULMemoryLoadHelper reset]
+ OBJC_IVAR_$_ULMemoryLoadHelper._pid
+ OBJC_IVAR_$_ULMemoryLoadHelper._rusage
+ _MGGetBoolAnswer
+ _OBJC_CLASS_$_ULFeatureFlags
+ _OBJC_CLASS_$_ULMemoryLoadHelper
+ _OBJC_METACLASS_$_ULFeatureFlags
+ _OBJC_METACLASS_$_ULMemoryLoadHelper
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ __OBJC_$_CLASS_METHODS_ULFeatureFlags
+ __OBJC_$_CLASS_METHODS_ULMemoryLoadHelper
+ __OBJC_$_INSTANCE_METHODS_ULMemoryLoadHelper
+ __OBJC_$_INSTANCE_VARIABLES_ULMemoryLoadHelper
+ __OBJC_CLASS_RO_$_ULFeatureFlags
+ __OBJC_CLASS_RO_$_ULMemoryLoadHelper
+ __OBJC_METACLASS_RO_$_ULFeatureFlags
+ __OBJC_METACLASS_RO_$_ULMemoryLoadHelper
+ ___21+[ULFeatureFlags pil]_block_invoke
+ ___29+[ULPlatform supportsExclave]_block_invoke
+ __block_literal_global.53
+ __block_literal_global.55
+ __os_feature_enabled_impl
+ _getpid
+ _objc_msgSend$pil
+ _objc_msgSend$supportsExclave
+ _proc_pid_rusage
+ _proc_reset_footprint_interval
+ pil.cached_result
+ pil.onceToken
+ supportsExclave.onceToken
+ supportsExclave.supportsExclave
- __block_literal_global.50
- _objc_retainAutoreleaseReturnValue

```
