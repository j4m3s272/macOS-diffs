## ParavirtualizedANE

> `/System/Library/PrivateFrameworks/ParavirtualizedANE.framework/Versions/A/ParavirtualizedANE`

```diff

-380.100.0.0.0
-  __TEXT.__text: 0x1ca04
-  __TEXT.__auth_stubs: 0x450
-  __TEXT.__objc_methlist: 0x638
+380.200.3.0.0
+  __TEXT.__text: 0x1cd88
+  __TEXT.__auth_stubs: 0x480
+  __TEXT.__objc_methlist: 0x644
   __TEXT.__const: 0x188
-  __TEXT.__cstring: 0xe08
-  __TEXT.__oslogstring: 0x4e6b
-  __TEXT.__gcc_except_tab: 0x3754
-  __TEXT.__unwind_info: 0x618
+  __TEXT.__cstring: 0xe14
+  __TEXT.__oslogstring: 0x4e76
+  __TEXT.__gcc_except_tab: 0x376c
+  __TEXT.__unwind_info: 0x650
   __TEXT.__objc_classname: 0x2f
-  __TEXT.__objc_methname: 0x1ee7
-  __TEXT.__objc_methtype: 0x902
-  __TEXT.__objc_stubs: 0x1f60
-  __DATA_CONST.__got: 0x178
+  __TEXT.__objc_methname: 0x1f42
+  __TEXT.__objc_methtype: 0x916
+  __TEXT.__objc_stubs: 0x1fc0
+  __DATA_CONST.__got: 0x188
+  __DATA_CONST.__const: 0x20
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x878
+  __DATA_CONST.__objc_selrefs: 0x890
   __DATA_CONST.__objc_superrefs: 0x10
-  __AUTH_CONST.__auth_got: 0x238
-  __AUTH_CONST.__const: 0xb0
+  __AUTH_CONST.__auth_got: 0x250
+  __AUTH_CONST.__const: 0x130
   __AUTH_CONST.__cfstring: 0xfc0
   __AUTH_CONST.__objc_const: 0x380
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH.__objc_data: 0xa0
   __DATA.__objc_ivar: 0x30
   __DATA.__data: 0x10
-  __DATA.__bss: 0x20
+  __DATA.__bss: 0x60
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: CE337C70-D724-3BFF-83F9-F76C6A6B1295
-  Functions: 434
-  Symbols:   959
+  UUID: 65511654-37EF-3BB5-BB36-89CE4B4DEC4C
+  Functions: 445
+  Symbols:   990
   CStrings:  0
 
Symbols:
+ -[_ANEVirtualPlatformClient doModelAttributeUpdateDictionary:dictionary:].cold.3
+ -[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classes:topLevelClass:length:]
+ -[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classes:topLevelClass:length:].cold.1
+ -[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classes:topLevelClass:length:].cold.2
+ -[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classes:topLevelClass:length:].cold.3
+ -[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classes:topLevelClass:length:].cold.4
+ -[_ANEVirtualPlatformClient getOptionsDictFromInputDict:]
+ -[_ANEVirtualPlatformClient getOptionsDictFromInputDict:].cold.1
+ -[_ANEVirtualPlatformClient getOptionsDictFromInputDict:].cold.2
+ -[_ANEVirtualPlatformClient getOptionsDictFromInputDict:].cold.3
+ -[_ANEVirtualPlatformClient loadModelNewInstance:].cold.17
+ -[_ANEVirtualPlatformClient validateNetworkCreateMLIR:].cold.4
+ GCC_except_table105
+ GCC_except_table107
+ GCC_except_table108
+ GCC_except_table109
+ GCC_except_table111
+ GCC_except_table124
+ GCC_except_table125
+ GCC_except_table131
+ GCC_except_table133
+ GCC_except_table139
+ GCC_except_table140
+ GCC_except_table141
+ GCC_except_table34
+ GCC_except_table45
+ GCC_except_table56
+ GCC_except_table57
+ GCC_except_table64
+ GCC_except_table69
+ GCC_except_table79
+ GCC_except_table87
+ _CFDataGetTypeID
+ _NSStringFromClass
+ _OBJC_CLASS_$_NSArray
+ _OBJC_CLASS_$_NSSet
+ __NSConcreteGlobalBlock
+ __ZZ55-[_ANEVirtualPlatformClient validateNetworkCreateMLIR:]E22validationParamClasses
+ __ZZ55-[_ANEVirtualPlatformClient validateNetworkCreateMLIR:]E9onceToken
+ __ZZ57-[_ANEVirtualPlatformClient getOptionsDictFromInputDict:]E18optionsDictClasses
+ __ZZ57-[_ANEVirtualPlatformClient getOptionsDictFromInputDict:]E9onceToken
+ __ZZ71-[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classType:length:]E9dictTypes
+ __ZZ71-[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classType:length:]E9onceToken
+ __ZZ73-[_ANEVirtualPlatformClient doModelAttributeUpdateDictionary:dictionary:]E16modelAttrClasses
+ __ZZ73-[_ANEVirtualPlatformClient doModelAttributeUpdateDictionary:dictionary:]E9onceToken
+ ___55-[_ANEVirtualPlatformClient validateNetworkCreateMLIR:]_block_invoke
+ ___57-[_ANEVirtualPlatformClient getOptionsDictFromInputDict:]_block_invoke
+ ___71-[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classType:length:]_block_invoke
+ ___73-[_ANEVirtualPlatformClient doModelAttributeUpdateDictionary:dictionary:]_block_invoke
+ ___block_descriptor_32_e5_v8?0l
+ ___block_literal_global
+ __block_literal_global.256
+ __block_literal_global.268
+ __block_literal_global.363
+ _objc_msgSend$decodeObjectOfClasses:forKey:
+ _objc_msgSend$getObjectFromIOSurfaceID:classes:topLevelClass:length:
+ _objc_msgSend$getOptionsDictFromInputDict:
+ _objc_msgSend$setWithObject:
+ _objc_msgSend$setWithObjects:
+ _objc_opt_isKindOfClass
- -[_ANEVirtualPlatformClient compileModelDictionary:].cold.4
- -[_ANEVirtualPlatformClient evaluateWithModelDictionary:].cold.8
- -[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classType:length:].cold.2
- -[_ANEVirtualPlatformClient getObjectFromIOSurfaceID:classType:length:].cold.3
- -[_ANEVirtualPlatformClient getOptionsFromDictionary:]
- -[_ANEVirtualPlatformClient getOptionsFromDictionary:].cold.1
- -[_ANEVirtualPlatformClient getOptionsFromDictionary:].cold.2
- -[_ANEVirtualPlatformClient sessionHintWithModel:].cold.2
- GCC_except_table119
- GCC_except_table120
- GCC_except_table121
- GCC_except_table128
- GCC_except_table129
- GCC_except_table130
- GCC_except_table136
- GCC_except_table21
- GCC_except_table35
- GCC_except_table47
- GCC_except_table55
- GCC_except_table58
- GCC_except_table59
- GCC_except_table63
- GCC_except_table68
- GCC_except_table77
- GCC_except_table83
- GCC_except_table96
- GCC_except_table97
- _objc_msgSend$decodeObjectOfClass:forKey:
- _objc_msgSend$getOptionsFromDictionary:

```
