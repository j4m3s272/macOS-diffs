## IconServices

> `/System/Library/PrivateFrameworks/IconServices.framework/Versions/A/IconServices`

```diff

-742.400.0.0.0
-  __TEXT.__text: 0x82af4
-  __TEXT.__auth_stubs: 0x1630
-  __TEXT.__delay_helper: 0xc8
-  __TEXT.__objc_methlist: 0x7634
+742.402.0.0.0
+  __TEXT.__text: 0x82f30
+  __TEXT.__auth_stubs: 0x1650
+  __TEXT.__delay_helper: 0xdc
+  __TEXT.__objc_methlist: 0x7694
   __TEXT.__const: 0x9534
   __TEXT.__gcc_except_tab: 0x6f8
-  __TEXT.__cstring: 0x4e1b
-  __TEXT.__oslogstring: 0x32f1
-  __TEXT.__unwind_info: 0x1cd0
+  __TEXT.__cstring: 0x4ec1
+  __TEXT.__oslogstring: 0x3352
+  __TEXT.__unwind_info: 0x1cd8
   __TEXT.__eh_frame: 0x88
-  __TEXT.__objc_classname: 0x14dd
-  __TEXT.__objc_methname: 0xd7c0
-  __TEXT.__objc_methtype: 0x1e9e
-  __TEXT.__objc_stubs: 0xaf40
-  __DATA_CONST.__got: 0x798
+  __TEXT.__objc_classname: 0x14ed
+  __TEXT.__objc_methname: 0xd8e0
+  __TEXT.__objc_methtype: 0x1eb5
+  __TEXT.__objc_stubs: 0xb020
+  __DATA_CONST.__got: 0x7a0
   __DATA_CONST.__const: 0x6b0
   __DATA_CONST.__objc_classlist: 0x5c0
-  __DATA_CONST.__objc_catlist: 0xe0
+  __DATA_CONST.__objc_catlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x148
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3660
+  __DATA_CONST.__objc_selrefs: 0x36a8
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x480
   __DATA_CONST.__objc_arraydata: 0xb0
-  __AUTH_CONST.__auth_got: 0xb30
+  __AUTH_CONST.__auth_got: 0xb40
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x1aa8
-  __AUTH_CONST.__cfstring: 0x5800
-  __AUTH_CONST.__objc_const: 0x16818
+  __AUTH_CONST.__const: 0x1ac8
+  __AUTH_CONST.__cfstring: 0x5880
+  __AUTH_CONST.__objc_const: 0x16868
   __AUTH_CONST.__objc_intobj: 0x690
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__objc_doubleobj: 0x30

   __AUTH.__data: 0x8
   __DATA.__objc_ivar: 0x768
   __DATA.__data: 0x2118
-  __DATA.__bss: 0x740
+  __DATA.__bss: 0x748
   __DATA_DIRTY.__objc_data: 0x2c60
   __DATA_DIRTY.__data: 0x4
   __DATA_DIRTY.__bss: 0x230

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 835BA4FA-7752-3D2B-912C-7DA821A9F985
-  Functions: 2948
-  Symbols:   8132
+  UUID: 2FA3FD61-D58D-3452-B857-1E5B2270EF22
+  Functions: 2956
+  Symbols:   8156
   CStrings:  0
 
Symbols:
+ +[IFImage(ISPlaceholderImage) _placeholderImageWithImageDescriptor:markAsPlaceholder:fallbackTypeID:referenceIcon:variant:]
+ +[IFImage(ISPlaceholderImage) _placeholderImageWithImageDescriptor:markAsPlaceholder:fallbackTypeID:referenceIcon:variant:].cold.1
+ -[CIColor(IconServicesAdditions) compontentsOnlyHash]
+ -[IFColor(IconServicesAdditions) isCacheCompatibleColorSpace]
+ -[ISDefaults isDebugPlaceholderIconsEnabled]
+ -[ISDefaults isInternalBuild]
+ -[ISDefaults isInternalBuild].cold.1
+ -[ISRecordResourceProvider(RecipeAdditions) _IS_shouldTreatLikeApp]
+ -[ISResourceProvider(RecipeAdditions) _IS_shouldTreatLikeApp]
+ -[ISStaticResources cacheMissIconResourceForPlatform:variant:]
+ -[ISStaticResources cacheMissIconResourceForPlatform:variant:].cold.1
+ -[ISStaticResources cacheMissIconResourceForVariant:]
+ -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:variant:]
+ -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:variant:].cold.1
+ -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:variant:].cold.2
+ -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:variant:].cold.3
+ -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:variant:].cold.4
+ -[ISStaticResources genericAppIconResourceForPlatform:variant:]
+ -[ISStaticResources genericAppIconResourceForPlatform:variant:].cold.1
+ _CGColorGetColorSpace
+ _CGColorSpaceGetName
+ __OBJC_$_CATEGORY_CIColor_$_IconServicesAdditions
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_CIColor_$_IconServicesAdditions
+ __OBJC_$_CLASS_METHODS_ISResourceProvider(Convenience|RecipeAdditions)
+ __OBJC_$_INSTANCE_METHODS_IFColor(FolderAdditions|IconServicesAdditions)
+ __OBJC_$_INSTANCE_METHODS_ISRecordResourceProvider(RecipeAdditions)
+ __OBJC_$_INSTANCE_METHODS_ISResourceProvider(Convenience|RecipeAdditions)
+ ___29-[ISDefaults isInternalBuild]_block_invoke
+ __block_literal_global.118
+ _kCGColorSpaceExtendedSRGB
+ _objc_msgSend$_IS_shouldTreatLikeApp
+ _objc_msgSend$_placeholderImageWithImageDescriptor:markAsPlaceholder:fallbackTypeID:referenceIcon:variant:
+ _objc_msgSend$cacheMissIconResourceForPlatform:variant:
+ _objc_msgSend$cacheMissIconResourceForVariant:
+ _objc_msgSend$components
+ _objc_msgSend$fallbackResourceForHint:descriptor:referenceObj:variant:
+ _objc_msgSend$genericAppIconResourceForPlatform:variant:
+ _objc_msgSend$isDebugPlaceholderIconsEnabled
+ _objc_msgSend$isInternalBuild
+ _objc_msgSend$numberOfComponents
+ _objc_msgSend$numberWithUnsignedLong:
+ isInternalBuild.isInternal
+ isInternalBuild.once
- +[IFImage(ISPlaceholderImage) _placeholderImageWithImageDescriptor:markAsPlaceholder:fallbackTypeID:referenceIcon:].cold.1
- +[ISResourceProvider(Convenience) placeholderIconResourceProvider]
- -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:]
- -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:].cold.1
- -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:].cold.2
- -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:].cold.3
- -[ISStaticResources fallbackResourceForHint:descriptor:referenceObj:].cold.4
- -[ISStaticResources genericAppIconResourceForPlatform:]
- -[ISStaticResources genericAppIconResourceForPlatform:].cold.1
- -[ISStaticResources placeholderIconResourceForPlatform:]
- -[ISStaticResources placeholderIconResourceForPlatform:].cold.1
- -[ISStaticResources placeholderIconResource]
- __OBJC_$_CLASS_METHODS_ISResourceProvider(Convenience)
- __OBJC_$_INSTANCE_METHODS_ISRecordResourceProvider
- __OBJC_$_INSTANCE_METHODS_ISResourceProvider(Convenience)
- _objc_msgSend$fallbackResourceForHint:descriptor:referenceObj:
- _objc_msgSend$genericAppIconResourceForPlatform:
- _objc_msgSend$placeholderIconResourceForPlatform:
- _objc_msgSend$placeholderIconResourceProvider

```
