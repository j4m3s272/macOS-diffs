## IconServices

> `/System/Library/PrivateFrameworks/IconServices.framework/Versions/A/IconServices`

```diff

-729.0.0.0.0
-  __TEXT.__text: 0x80164
+738.0.0.0.0
+  __TEXT.__text: 0x82a54
   __TEXT.__auth_stubs: 0x1630
   __TEXT.__delay_helper: 0xc8
-  __TEXT.__objc_methlist: 0x7434
-  __TEXT.__const: 0x9544
-  __TEXT.__gcc_except_tab: 0x6c8
-  __TEXT.__cstring: 0x4c48
-  __TEXT.__oslogstring: 0x309c
-  __TEXT.__unwind_info: 0x1c30
+  __TEXT.__objc_methlist: 0x764c
+  __TEXT.__const: 0x9534
+  __TEXT.__gcc_except_tab: 0x6e8
+  __TEXT.__cstring: 0x4e10
+  __TEXT.__oslogstring: 0x327d
+  __TEXT.__unwind_info: 0x1cc8
   __TEXT.__eh_frame: 0x88
-  __TEXT.__objc_classname: 0x148c
-  __TEXT.__objc_methname: 0xd68d
-  __TEXT.__objc_methtype: 0x1dd9
-  __TEXT.__objc_stubs: 0xae40
-  __DATA_CONST.__got: 0x7a0
-  __DATA_CONST.__const: 0x6b8
-  __DATA_CONST.__objc_classlist: 0x5b0
+  __TEXT.__objc_classname: 0x14b8
+  __TEXT.__objc_methname: 0xd6ef
+  __TEXT.__objc_methtype: 0x1e41
+  __TEXT.__objc_stubs: 0xaee0
+  __DATA_CONST.__got: 0x798
+  __DATA_CONST.__const: 0x6b0
+  __DATA_CONST.__objc_classlist: 0x5c0
   __DATA_CONST.__objc_catlist: 0xe0
   __DATA_CONST.__objc_protolist: 0x140
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3630
+  __DATA_CONST.__objc_selrefs: 0x3640
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__objc_superrefs: 0x470
+  __DATA_CONST.__objc_superrefs: 0x480
   __DATA_CONST.__objc_arraydata: 0xb0
   __AUTH_CONST.__auth_got: 0xb30
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x1a48
-  __AUTH_CONST.__cfstring: 0x5520
-  __AUTH_CONST.__objc_const: 0x15f48
+  __AUTH_CONST.__const: 0x1aa8
+  __AUTH_CONST.__cfstring: 0x5800
+  __AUTH_CONST.__objc_const: 0x16760
   __AUTH_CONST.__objc_intobj: 0x690
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH.__objc_data: 0xd20
   __AUTH.__data: 0x8
-  __DATA.__objc_ivar: 0x764
+  __DATA.__objc_ivar: 0x774
   __DATA.__data: 0x20b8
-  __DATA.__bss: 0x750
-  __DATA_DIRTY.__objc_data: 0x2bc0
+  __DATA.__bss: 0x740
+  __DATA_DIRTY.__objc_data: 0x2c60
   __DATA_DIRTY.__data: 0x4
-  __DATA_DIRTY.__bss: 0x220
+  __DATA_DIRTY.__bss: 0x230
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 274D9358-21EE-388B-9CBB-12FD02B160E2
-  Functions: 2905
-  Symbols:   8018
+  UUID: 975D7EC4-C43F-3F5D-91E2-7BB8083392F2
+  Functions: 2952
+  Symbols:   8122
   CStrings:  0
 
Symbols:
+ +[ISIconLayerElement supportsSecureCoding]
+ +[ISIconLayerGroup supportsSecureCoding]
+ +[ISLayeredIcon supportsSecureCoding]
+ -[ISCompositingDescriptor digest:size:]
+ -[ISCompositingDescriptor digest]
+ -[ISCompositingDescriptor encapsulationShape].cold.1
+ -[ISDynamicIconStackResource .cxx_destruct]
+ -[ISDynamicIconStackResource _compositingDescriptorWithSize:scale:]
+ -[ISDynamicIconStackResource _compositingDescriptorWithSize:scale:].cold.1
+ -[ISDynamicIconStackResource baseIconStackForSize:scale:]
+ -[ISDynamicIconStackResource compositingDescriptor]
+ -[ISDynamicIconStackResource generationReport]
+ -[ISDynamicIconStackResource iconStackForSize:scale:]
+ -[ISDynamicIconStackResource iconStackForSize:scale:].cold.1
+ -[ISDynamicIconStackResource icrCompositor]
+ -[ISDynamicIconStackResource imageForSize:scale:]
+ -[ISDynamicIconStackResource initWithTypeIdentifier:layerGroups:]
+ -[ISDynamicIconStackResource layerDataForSize:scale:]
+ -[ISDynamicIconStackResource layerGroups]
+ -[ISDynamicIconStackResource platform]
+ -[ISDynamicIconStackResource setCompositingDescriptor:]
+ -[ISDynamicIconStackResource setGenerationReport:]
+ -[ISDynamicIconStackResource setIcrCompositor:]
+ -[ISDynamicIconStackResource typeIdentifier]
+ -[ISICRCompositor .cxx_destruct]
+ -[ISICRCompositor _fallbackImageForSize:scale:]
+ -[ISICRCompositor _finalizedIconForCompositingDescriptor:]
+ -[ISICRCompositor _keyForCompositingDescriptor:]
+ -[ISICRCompositor compositingDescriptor]
+ -[ISICRCompositor finalizedIcons]
+ -[ISICRCompositor iconStack]
+ -[ISICRCompositor imageForCompositingDescriptor:]
+ -[ISICRCompositor initWithIconStackBlock:]
+ -[ISICRCompositor layerDataForCompositingDescriptor:]
+ -[ISICRCompositor layerDataForCompositingDescriptor:].cold.1
+ -[ISICRCompositor setCompositingDescriptor:]
+ -[ISICRCompositor setIconStack:]
+ -[ISIconLayerElement cuiLayerImageForAppearance:size:scale:frame:]
+ -[ISIconLayerElement description]
+ -[ISIconLayerElement digest]
+ -[ISIconLayerElement encodeWithCoder:]
+ -[ISIconLayerElement hash]
+ -[ISIconLayerElement initWithCoder:]
+ -[ISIconLayerElement isEqual:]
+ -[ISIconLayerGroup _IS_cuiShadowStyleFromStyle:]
+ -[ISIconLayerGroup _IS_cuiShadowStyleFromStyle:].cold.1
+ -[ISIconLayerGroup cuiGroupForAppearance:]
+ -[ISIconLayerGroup description]
+ -[ISIconLayerGroup digest]
+ -[ISIconLayerGroup encodeWithCoder:]
+ -[ISIconLayerGroup hash]
+ -[ISIconLayerGroup initWithCoder:]
+ -[ISIconLayerGroup isEqual:]
+ -[ISLayeredIcon _generateImageWithDescriptor:].cold.2
+ -[ISLayeredIcon description]
+ -[ISLayeredIcon encodeWithCoder:]
+ -[ISLayeredIcon hash]
+ -[ISLayeredIcon imageForDescriptor:]
+ -[ISLayeredIcon initWithCoder:]
+ -[ISLayeredIcon isEqual:]
+ -[ISLayeredIcon makeResourceProvider]
+ OBJC_IVAR_$_ISDynamicIconStackResource._compositingDescriptor
+ OBJC_IVAR_$_ISDynamicIconStackResource._icrCompositor
+ OBJC_IVAR_$_ISDynamicIconStackResource._layerGroups
+ OBJC_IVAR_$_ISDynamicIconStackResource._typeIdentifier
+ OBJC_IVAR_$_ISDynamicIconStackResource.generationReport
+ OBJC_IVAR_$_ISDynamicIconStackResource.platform
+ OBJC_IVAR_$_ISICRCompositor._compositingDescriptor
+ OBJC_IVAR_$_ISICRCompositor._finalizedIcons
+ OBJC_IVAR_$_ISICRCompositor._iconStack
+ _OBJC_CLASS_$_ISDynamicIconStackResource
+ _OBJC_CLASS_$_ISICRCompositor
+ _OBJC_METACLASS_$_ISDynamicIconStackResource
+ _OBJC_METACLASS_$_ISICRCompositor
+ __57-[ISConcreteIcon generateImageWithDescriptor:completion:]_block_invoke.24
+ __OBJC_$_CLASS_METHODS_ISIconLayerElement
+ __OBJC_$_CLASS_METHODS_ISIconLayerGroup
+ __OBJC_$_CLASS_METHODS_ISLayeredIcon
+ __OBJC_$_CLASS_PROP_LIST_ISIconLayerElement
+ __OBJC_$_CLASS_PROP_LIST_ISIconLayerGroup
+ __OBJC_$_INSTANCE_METHODS_ISDynamicIconStackResource
+ __OBJC_$_INSTANCE_METHODS_ISICRCompositor
+ __OBJC_$_INSTANCE_VARIABLES_ISDynamicIconStackResource
+ __OBJC_$_INSTANCE_VARIABLES_ISICRCompositor
+ __OBJC_$_PROP_LIST_ISDynamicIconStackResource
+ __OBJC_$_PROP_LIST_ISICRCompositor
+ __OBJC_CLASS_PROTOCOLS_$_ISDynamicIconStackResource
+ __OBJC_CLASS_PROTOCOLS_$_ISIconLayerElement
+ __OBJC_CLASS_PROTOCOLS_$_ISIconLayerGroup
+ __OBJC_CLASS_RO_$_ISDynamicIconStackResource
+ __OBJC_CLASS_RO_$_ISICRCompositor
+ __OBJC_METACLASS_RO_$_ISDynamicIconStackResource
+ __OBJC_METACLASS_RO_$_ISICRCompositor
+ ___33-[ISIconLayerElement description]_block_invoke
+ ___65-[ISDynamicIconStackResource initWithTypeIdentifier:layerGroups:]_block_invoke
+ ___block_descriptor_40_e8_32s_e24_v32?0"IFImage"8Q16^B24l
+ ___block_descriptor_40_e8_32w_e45_"CUINamedIconLayerStack"32?0{CGSize=dd}8d24l
+ _objc_msgSend$_finalizedIconForCompositingDescriptor:
+ _objc_msgSend$_keyForCompositingDescriptor:
+ _objc_msgSend$baseIconStackForSize:scale:
+ _objc_msgSend$blurs
+ _objc_msgSend$combineSpeculars
+ _objc_msgSend$cuiGroupForAppearance:
+ _objc_msgSend$cuiLayerImageForAppearance:size:scale:frame:
+ _objc_msgSend$enumerateObjectsUsingBlock:
+ _objc_msgSend$fillColors
+ _objc_msgSend$iconStack
+ _objc_msgSend$icrCompositor
+ _objc_msgSend$imageForCompositingDescriptor:
+ _objc_msgSend$initWithIconStackBlock:
+ _objc_msgSend$initWithLayers:
+ _objc_msgSend$layerDataForCompositingDescriptor:
+ _objc_msgSend$opacities
+ _objc_msgSend$shadowStyles
+ _objc_msgSend$shadows
+ _objc_msgSend$speculars
+ _objc_msgSend$translucencies
- -[ISIconFactory initWithBundleIdentifier:imageLayers:]
- -[ISIconFactory initWithTypeIdentifier:iconLayers:]
- -[ISIconLayerElement fills]
- -[ISIconLayerElement setFills:]
- -[ISLayeredIcon _IS_cuiShadowStyleFromStyle:]
- -[ISLayeredIcon _IS_cuiShadowStyleFromStyle:].cold.1
- -[ISLayeredIcon _init]
- -[ISLayeredIcon baseStackForDescriptor:]
- -[ISLayeredIcon baseStackForDescriptor:].cold.1
- -[ISLayeredIcon bundleIdentifier]
- -[ISLayeredIcon bundlePlatform]
- -[ISLayeredIcon iconLayers]
- -[ISLayeredIcon iconStackForDescriptor:]
- -[ISLayeredIcon imageLayers]
- -[ISLayeredIcon initWithBundleIdentifier:imageLayers:]
- -[ISLayeredIcon initWithTypeIdentifier:iconLayers:]
- -[ISLayeredIcon setBundlePlatform:]
- OBJC_IVAR_$_ISIconLayerElement._fills
- OBJC_IVAR_$_ISLayeredIcon._bundleIdentifier
- OBJC_IVAR_$_ISLayeredIcon._bundlePlatform
- OBJC_IVAR_$_ISLayeredIcon._iconLayers
- OBJC_IVAR_$_ISLayeredIcon._imageLayers
- __57-[ISConcreteIcon generateImageWithDescriptor:completion:]_block_invoke.23
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_IconServices
- _objc_msgSend$_IF_arrayForKeys:
- _objc_msgSend$baseStackForDescriptor:
- _objc_msgSend$bundlePlatform
- _objc_msgSend$hasLightEffects
- _objc_msgSend$iconLayers
- _objc_msgSend$iconStackForDescriptor:
- _objc_msgSend$imageLayers
- _objc_msgSend$initWithBundleIdentifier:imageLayers:
- _objc_msgSend$initWithTypeIdentifier:iconLayers:
- _objc_msgSend$setBundlePlatform:
- _objc_msgSend$setHasEffects:
- _objc_msgSend$setHasOverlappingChildSpecularsCombined:
- _objc_msgSend$setLayerGroups:
- _objc_msgSend$setLayers:
- _objc_msgSend$setShadow:

```
