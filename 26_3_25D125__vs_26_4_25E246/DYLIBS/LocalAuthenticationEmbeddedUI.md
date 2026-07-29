## LocalAuthenticationEmbeddedUI

> `/System/Library/Frameworks/LocalAuthenticationEmbeddedUI.framework/Versions/A/LocalAuthenticationEmbeddedUI`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0xa968
-  __TEXT.__auth_stubs: 0x2d0
-  __TEXT.__objc_methlist: 0xe24
-  __TEXT.__const: 0x118
-  __TEXT.__gcc_except_tab: 0x24c
-  __TEXT.__cstring: 0xba6
-  __TEXT.__oslogstring: 0x668
-  __TEXT.__unwind_info: 0x420
-  __TEXT.__objc_classname: 0x253
-  __TEXT.__objc_methname: 0x2be8
-  __TEXT.__objc_methtype: 0x851
-  __TEXT.__objc_stubs: 0x2320
-  __DATA_CONST.__got: 0x200
-  __DATA_CONST.__const: 0x68
-  __DATA_CONST.__objc_classlist: 0x50
+2005.100.186.0.0
+  __TEXT.__text: 0xc624
+  __TEXT.__auth_stubs: 0x4f0
+  __TEXT.__objc_methlist: 0xf3c
+  __TEXT.__const: 0x252
+  __TEXT.__gcc_except_tab: 0x254
+  __TEXT.__cstring: 0xc7b
+  __TEXT.__oslogstring: 0x6e4
+  __TEXT.__swift5_typeref: 0x100
+  __TEXT.__swift5_capture: 0x10
+  __TEXT.__swift5_reflstr: 0x3d
+  __TEXT.__swift5_assocty: 0x18
+  __TEXT.__constg_swiftt: 0x178
+  __TEXT.__swift5_fieldmd: 0x6c
+  __TEXT.__swift5_proto: 0x4
+  __TEXT.__swift5_types: 0xc
+  __TEXT.__swift_as_entry: 0x4
+  __TEXT.__swift_as_ret: 0x4
+  __TEXT.__unwind_info: 0x4e8
+  __TEXT.__eh_frame: 0x88
+  __TEXT.__objc_classname: 0x347
+  __TEXT.__objc_methname: 0x2c27
+  __TEXT.__objc_methtype: 0x8ee
+  __TEXT.__objc_stubs: 0x2360
+  __DATA_CONST.__got: 0x258
+  __DATA_CONST.__const: 0x100
+  __DATA_CONST.__objc_classlist: 0x68
   __DATA_CONST.__objc_catlist: 0x20
-  __DATA_CONST.__objc_protolist: 0x58
+  __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd08
-  __DATA_CONST.__objc_protorefs: 0x10
+  __DATA_CONST.__objc_selrefs: 0xcf8
+  __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_arraydata: 0x50
-  __AUTH_CONST.__auth_got: 0x178
-  __AUTH_CONST.__const: 0x5a0
+  __AUTH_CONST.__auth_got: 0x288
+  __AUTH_CONST.__auth_ptr: 0x48
+  __AUTH_CONST.__const: 0x5d8
   __AUTH_CONST.__cfstring: 0xa80
-  __AUTH_CONST.__objc_const: 0x1f28
+  __AUTH_CONST.__objc_const: 0x2838
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_doubleobj: 0x30
-  __AUTH.__objc_data: 0x320
+  __AUTH.__objc_data: 0x620
+  __AUTH.__data: 0x78
   __DATA.__objc_ivar: 0x90
-  __DATA.__data: 0x420
-  __DATA.__bss: 0x78
+  __DATA.__data: 0x470
+  __DATA.__bss: 0xe0
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 210C5821-6B91-3436-8C09-C14C38937EFC
-  Functions: 325
-  Symbols:   1000
+  - /usr/lib/swift/libswiftAccelerate.dylib
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreImage.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftMetal.dylib
+  - /usr/lib/swift/libswiftOSLog.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
+  - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswift_Concurrency.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  - /usr/lib/swift/libswiftsimd.dylib
+  UUID: 183C186C-B527-3AF6-9AC3-5AAACBAA3AF9
+  Functions: 401
+  Symbols:   1118
   CStrings:  0
 
Symbols:
+ +[LAContextHelper createContext]
+ -[LAAuthenticationSheetController _configureSheetWindow]
+ -[LAAuthenticationSheetController _sheetWindow]
+ -[LAAuthenticationSheetController authenticateWithCompletion:]
+ -[LAAuthenticationSheetController initWithViewModel:]
+ -[LAAuthenticationSheetController viewWillAppear]
+ GCC_except_table10
+ GCC_except_table108
+ GCC_except_table16
+ GCC_except_table20
+ GCC_except_table68
+ GCC_except_table80
+ GCC_except_table81
+ GCC_except_table85
+ GCC_except_table89
+ GCC_except_table98
+ GCC_except_table99
+ OBJC_IVAR_$_LAAuthenticationSheetController._clientWindow
+ OBJC_IVAR_$_LAAuthenticationSheetController._containerWindow
+ _LACErrorCodeNotInteractive
+ _LACErrorCodeRequestFailed
+ _LACLogAuthorization
+ _LACLogSheet
+ _OBJC_CLASS_$_LAContextHelper
+ _OBJC_CLASS_$__TtC29LocalAuthenticationEmbeddedUI17LAContextProvider
+ _OBJC_CLASS_$__TtC29LocalAuthenticationEmbeddedUI36LAAuthenticationSheetControllerProxy
+ _OBJC_METACLASS_$_LAContextHelper
+ _OBJC_METACLASS_$__TtC29LocalAuthenticationEmbeddedUI17LAContextProvider
+ _OBJC_METACLASS_$__TtC29LocalAuthenticationEmbeddedUI36LAAuthenticationSheetControllerProxy
+ _OBJC_METACLASS_$__TtC29LocalAuthenticationEmbeddedUIP33_817226E5434289A0A61FA01D19921EAF29LAAuthenticationSheetDelegate
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _PROTOCOLS__TtC29LocalAuthenticationEmbeddedUI17LAContextProvider.2
+ _PROTOCOLS__TtC29LocalAuthenticationEmbeddedUIP33_817226E5434289A0A61FA01D19921EAF29LAAuthenticationSheetDelegate.17
+ __61-[LAAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.134
+ __61-[LAAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.134.cold.1
+ __61-[LAAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.134.cold.2
+ __61-[LAAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.139
+ __73-[LAAuthenticationSheetController _setupUserPasswordFieldWithCompletion:]_block_invoke.167
+ __Block_copy
+ __Block_release
+ __DATA__TtC29LocalAuthenticationEmbeddedUI17LAContextProvider
+ __DATA__TtC29LocalAuthenticationEmbeddedUI36LAAuthenticationSheetControllerProxy
+ __DATA__TtC29LocalAuthenticationEmbeddedUIP33_817226E5434289A0A61FA01D19921EAF29LAAuthenticationSheetDelegate
+ __INSTANCE_METHODS__TtC29LocalAuthenticationEmbeddedUI17LAContextProvider
+ __INSTANCE_METHODS__TtC29LocalAuthenticationEmbeddedUI36LAAuthenticationSheetControllerProxy
+ __INSTANCE_METHODS__TtC29LocalAuthenticationEmbeddedUIP33_817226E5434289A0A61FA01D19921EAF29LAAuthenticationSheetDelegate
+ __IVARS__TtC29LocalAuthenticationEmbeddedUI36LAAuthenticationSheetControllerProxy
+ __IVARS__TtC29LocalAuthenticationEmbeddedUIP33_817226E5434289A0A61FA01D19921EAF29LAAuthenticationSheetDelegate
+ __METACLASS_DATA__TtC29LocalAuthenticationEmbeddedUI17LAContextProvider
+ __METACLASS_DATA__TtC29LocalAuthenticationEmbeddedUI36LAAuthenticationSheetControllerProxy
+ __METACLASS_DATA__TtC29LocalAuthenticationEmbeddedUIP33_817226E5434289A0A61FA01D19921EAF29LAAuthenticationSheetDelegate
+ __OBJC_$_CLASS_METHODS_LAContextHelper
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACContextObserver
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACContextObserver
+ __OBJC_$_PROTOCOL_REFS_LACContextObserver
+ __OBJC_CLASS_RO_$_LAContextHelper
+ __OBJC_LABEL_PROTOCOL_$_LACContextObserver
+ __OBJC_METACLASS_RO_$_LAContextHelper
+ __OBJC_PROTOCOL_$_LACContextObserver
+ __PROTOCOLS__TtC29LocalAuthenticationEmbeddedUI17LAContextProvider
+ __PROTOCOLS__TtC29LocalAuthenticationEmbeddedUIP33_817226E5434289A0A61FA01D19921EAF29LAAuthenticationSheetDelegate
+ ___62-[LAAuthenticationSheetController authenticateWithCompletion:]_block_invoke
+ ___swift_async_entry_functlets
+ ___swift_async_ret_functlets
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_project_boxed_opaque_existential_0
+ ___swift_reflection_version
+ __block_literal_global.110
+ __block_literal_global.117
+ __swiftEmptyArrayStorage
+ __swiftEmptyDictionarySingleton
+ __swift_FORCE_LOAD_$_swiftAccelerate
+ __swift_FORCE_LOAD_$_swiftAccelerate_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftCoreImage
+ __swift_FORCE_LOAD_$_swiftCoreImage_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftMetal
+ __swift_FORCE_LOAD_$_swiftMetal_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftOSLog
+ __swift_FORCE_LOAD_$_swiftOSLog_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftQuartzCore
+ __swift_FORCE_LOAD_$_swiftQuartzCore_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_LocalAuthenticationEmbeddedUI
+ __swift_FORCE_LOAD_$_swiftsimd
+ __swift_FORCE_LOAD_$_swiftsimd_$_LocalAuthenticationEmbeddedUI
+ __swift_dead_method_stub
+ __swift_stdlib_reportUnimplementedInitializer
+ _associated conformance 29LocalAuthenticationEmbeddedUI36LAAuthenticationSheetControllerProxyCs12IdentifiableAA2IDsADP_SH
+ _block_copy_helper
+ _block_descriptor
+ _block_destroy_helper
+ _objc_allocWithZone
+ _objc_msgSend$_configureSheetWindow
+ _objc_msgSend$_sheetWindow
+ _objc_msgSend$authenticateWithCompletion:
+ _objc_msgSend$createContext
+ _objc_msgSend$init
+ _objc_msgSend$initWithViewModel:
+ _objc_msgSend$setContextProvider:
+ _swift_allocError
+ _swift_allocObject
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_continuation_await
+ _swift_continuation_init
+ _swift_continuation_throwingResume
+ _swift_continuation_throwingResumeWithError
+ _swift_deallocObject
+ _swift_deletedMethodError
+ _swift_errorRelease
+ _swift_errorRetain
+ _swift_getTypeByMangledNameInContext2
+ _swift_isaMask
+ _swift_lookUpClassMethod
+ _swift_release
+ _swift_retain
+ _swift_task_alloc
+ _swift_task_dealloc
+ _swift_task_switch
+ _swift_willThrow
+ _symbolic $ss12IdentifiableP
+ _symbolic SO
+ _symbolic Sccyyt______pG s5ErrorP
+ _symbolic So31LAAuthenticationSheetControllerCSg
+ _symbolic So33LACUIAuthenticationSheetViewModelCSg
+ _symbolic So8NSObjectC
+ _symbolic _____ 29LocalAuthenticationEmbeddedUI17LAContextProviderC
+ _symbolic _____ 29LocalAuthenticationEmbeddedUI29LAAuthenticationSheetDelegate33_817226E5434289A0A61FA01D19921EAFLLC
+ _symbolic _____ 29LocalAuthenticationEmbeddedUI36LAAuthenticationSheetControllerProxyC
+ _symbolic ______p s5ErrorP
+ _symbolic ______ypt s11AnyHashableV
+ _symbolic _____ySDy_____ypG______pGIegg_ s6ResultOsRi_zRi0_zrlE s11AnyHashableV s5ErrorP
+ _symbolic _____ySDy_____ypG______pGSg s6ResultOsRi_zRi0_zrlE s11AnyHashableV s5ErrorP
+ _symbolic _____y_____ypG s18_DictionaryStorageC s11AnyHashableV
+ block_copy_helper.2
+ block_descriptor.4
+ block_destroy_helper.3
- -[LACUISecureTextField placeholder]
- -[LACUISecureTextField setPlaceholder:]
- -[LACUISecureTextField setText:]
- -[LACUISecureTextField text]
- GCC_except_table102
- GCC_except_table12
- GCC_except_table17
- GCC_except_table21
- GCC_except_table56
- GCC_except_table74
- GCC_except_table75
- GCC_except_table79
- GCC_except_table83
- GCC_except_table92
- GCC_except_table93
- OBJC_IVAR_$_LAAuthenticationSheetController._sheet
- OBJC_IVAR_$_LAAuthenticationSheetController._window
- _LACLogUIAuthenticationSheet
- _OBJC_CLASS_$_LACUISecureTextField
- _OBJC_CLASS_$_LAErrorHelper
- _OBJC_CLASS_$_NSSecureTextField
- _OBJC_METACLASS_$_LACUISecureTextField
- _OBJC_METACLASS_$_NSSecureTextField
- __61-[LAAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.132
- __61-[LAAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.132.cold.1
- __61-[LAAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.132.cold.2
- __61-[LAAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.137
- __73-[LAAuthenticationSheetController _setupUserPasswordFieldWithCompletion:]_block_invoke.165
- __OBJC_$_INSTANCE_METHODS_LACUISecureTextField
- __OBJC_$_PROP_LIST_LACUISecureTextField
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_LAContextObserver
- __OBJC_$_PROTOCOL_METHOD_TYPES_LAContextObserver
- __OBJC_$_PROTOCOL_REFS_LAContextObserver
- __OBJC_CLASS_RO_$_LACUISecureTextField
- __OBJC_LABEL_PROTOCOL_$_LAContextObserver
- __OBJC_METACLASS_RO_$_LACUISecureTextField
- __OBJC_PROTOCOL_$_LAContextObserver
- __block_literal_global.111
- __block_literal_global.118
- __block_literal_global.142
- _objc_msgSend$errorWithCode:message:
- _objc_msgSend$internalErrorWithMessage:
- _objc_msgSend$placeholderString
- _objc_msgSend$setStringValue:
- _objc_msgSend$stringValue
- _objc_retainAutoreleaseReturnValue

```
