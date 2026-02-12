## AOSUI

> `/System/Library/PrivateFrameworks/AOSUI.framework/Versions/A/AOSUI`

```diff

-896.0.0.0.0
-  __TEXT.__text: 0x128de4
+898.125.2.0.0
+  __TEXT.__text: 0x129000
   __TEXT.__auth_stubs: 0x12f0
-  __TEXT.__objc_methlist: 0x10bec
-  __TEXT.__const: 0x2c8
-  __TEXT.__cstring: 0x12761
-  __TEXT.__oslogstring: 0xc9fd
+  __TEXT.__objc_methlist: 0x10c0c
+  __TEXT.__const: 0x2d8
+  __TEXT.__cstring: 0x12780
+  __TEXT.__oslogstring: 0xca48
   __TEXT.__gcc_except_tab: 0x1900
   __TEXT.__ustring: 0x132
   __TEXT.__dlopen_cstrs: 0x1f4
-  __TEXT.__unwind_info: 0x46c0
+  __TEXT.__unwind_info: 0x46d0
   __TEXT.__objc_classname: 0x2176
-  __TEXT.__objc_methname: 0x2a9d0
-  __TEXT.__objc_methtype: 0x75f1
-  __TEXT.__objc_stubs: 0x1a900
+  __TEXT.__objc_methname: 0x2aa3f
+  __TEXT.__objc_methtype: 0x7607
+  __TEXT.__objc_stubs: 0x1a940
   __DATA_CONST.__got: 0x1858
   __DATA_CONST.__const: 0xe70
   __DATA_CONST.__objc_classlist: 0x6a0
   __DATA_CONST.__objc_catlist: 0x60
   __DATA_CONST.__objc_protolist: 0x260
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x96a0
+  __DATA_CONST.__objc_selrefs: 0x96b8
   __DATA_CONST.__objc_protorefs: 0x58
-  __DATA_CONST.__objc_superrefs: 0x470
+  __DATA_CONST.__objc_superrefs: 0x478
   __DATA_CONST.__objc_arraydata: 0x108
   __AUTH_CONST.__auth_got: 0x988
   __AUTH_CONST.__const: 0x4280
   __AUTH_CONST.__cfstring: 0xc880
-  __AUTH_CONST.__objc_const: 0x2f328
+  __AUTH_CONST.__objc_const: 0x2f350
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH.__objc_data: 0x35c0
   __AUTH.__data: 0x9e8
-  __DATA.__objc_ivar: 0x1498
+  __DATA.__objc_ivar: 0x149c
   __DATA.__data: 0x22a0
   __DATA.__bss: 0x2b0
   __DATA.__common: 0x28

   - /usr/lib/libDiagnosticMessagesClient.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F4D24099-1B09-3D29-9AA7-08D530FA794D
-  Functions: 7207
-  Symbols:   16972
+  UUID: 19C9AB00-B9DA-3DCF-B87D-BD1C85B00F0E
+  Functions: 7211
+  Symbols:   16980
   CStrings:  0
 
Symbols:
+ -[AOSUISignInDataclassManager .cxx_destruct]
+ -[AOSUISignInDataclassManager _aaDataclassManager]
+ -[AOSUISignInDataclassManager _populateDataclassesToEnableAnyway:dataclassActionsForMerge:userDefaultDisabledDataclasses:appNames:fromServices:forAccount:]
+ -[AOSUISignInDataclassManager _populateDataclassesToEnableAnyway:dataclassActionsForMerge:userDefaultDisabledDataclasses:appNames:fromServices:forAccount:].cold.1
+ -[AOSUISignInDataclassManager _populateDataclassesToEnableAnyway:dataclassActionsForMerge:userDefaultDisabledDataclasses:appNames:fromServices:forAccount:].cold.2
+ -[AOSUISignInDataclassManager _populateDataclassesToEnableAnyway:dataclassActionsForMerge:userDefaultDisabledDataclasses:appNames:fromServices:forAccount:].cold.3
+ -[AOSUISignInDataclassManager initWithAADataclassManager:]
+ OBJC_IVAR_$_AOSUISignInDataclassManager._aaDataclassManager
+ __77-[AOSUISignInDataclassManager _enableDataClass:forAccount:window:completion:]_block_invoke.66
+ __77-[AOSUISignInDataclassManager _enableDataClass:forAccount:window:completion:]_block_invoke.77
+ __88-[AOSUISignInDataclassManager enableDataclassesAfterSignInForAccount:window:completion:]_block_invoke.42
+ __88-[AOSUISignInDataclassManager enableDataclassesAfterSignInForAccount:window:completion:]_block_invoke.59
+ __97-[AOSUISignInDataclassManager enableFindMyAfterSignInForAccount:window:shouldAvoidUI:completion:]_block_invoke.92
+ __97-[AOSUISignInDataclassManager enableFindMyAfterSignInForAccount:window:shouldAvoidUI:completion:]_block_invoke.92.cold.1
+ __97-[AOSUISignInDataclassManager enableFindMyAfterSignInForAccount:window:shouldAvoidUI:completion:]_block_invoke.92.cold.2
+ __97-[AOSUISignInDataclassManager enableFindMyAfterSignInForAccount:window:shouldAvoidUI:completion:]_block_invoke.94
+ __OBJC_$_INSTANCE_VARIABLES_AOSUISignInDataclassManager
+ _objc_msgSend$_aaDataclassManager
+ _objc_msgSend$_populateDataclassesToEnableAnyway:dataclassActionsForMerge:userDefaultDisabledDataclasses:appNames:fromServices:forAccount:
+ _objc_msgSend$userDefaultsDisabledDataclasses
- -[AOSUISignInDataclassManager _populateDataclassesToEnableAnyway:dataclassActionsForMerge:appNames:fromServices:forAccount:]
- -[AOSUISignInDataclassManager _populateDataclassesToEnableAnyway:dataclassActionsForMerge:appNames:fromServices:forAccount:].cold.1
- -[AOSUISignInDataclassManager _populateDataclassesToEnableAnyway:dataclassActionsForMerge:appNames:fromServices:forAccount:].cold.2
- GCC_except_table17
- __77-[AOSUISignInDataclassManager _enableDataClass:forAccount:window:completion:]_block_invoke.65
- __77-[AOSUISignInDataclassManager _enableDataClass:forAccount:window:completion:]_block_invoke.76
- __88-[AOSUISignInDataclassManager enableDataclassesAfterSignInForAccount:window:completion:]_block_invoke.41
- __88-[AOSUISignInDataclassManager enableDataclassesAfterSignInForAccount:window:completion:]_block_invoke.58
- __97-[AOSUISignInDataclassManager enableFindMyAfterSignInForAccount:window:shouldAvoidUI:completion:]_block_invoke.91
- __97-[AOSUISignInDataclassManager enableFindMyAfterSignInForAccount:window:shouldAvoidUI:completion:]_block_invoke.91.cold.1
- __97-[AOSUISignInDataclassManager enableFindMyAfterSignInForAccount:window:shouldAvoidUI:completion:]_block_invoke.91.cold.2
- __97-[AOSUISignInDataclassManager enableFindMyAfterSignInForAccount:window:shouldAvoidUI:completion:]_block_invoke.93
- _objc_msgSend$_populateDataclassesToEnableAnyway:dataclassActionsForMerge:appNames:fromServices:forAccount:

```
