## AccessorySetupKit

> `/System/Library/Frameworks/AccessorySetupKit.framework/Versions/A/AccessorySetupKit`

```diff

-320.40.0.0.0
-  __TEXT.__text: 0x134b8
-  __TEXT.__auth_stubs: 0xc10
-  __TEXT.__objc_methlist: 0x16a0
-  __TEXT.__const: 0x426
-  __TEXT.__cstring: 0x25a7
-  __TEXT.__gcc_except_tab: 0x338
-  __TEXT.__swift5_typeref: 0x291
-  __TEXT.__oslogstring: 0x24b
-  __TEXT.__constg_swiftt: 0x224
-  __TEXT.__swift5_reflstr: 0xb1
-  __TEXT.__swift5_fieldmd: 0xb4
+321.9.0.0.0
+  __TEXT.__text: 0x15a84
+  __TEXT.__auth_stubs: 0xc60
+  __TEXT.__objc_methlist: 0x18d0
+  __TEXT.__const: 0x4b2
+  __TEXT.__cstring: 0x284a
+  __TEXT.__gcc_except_tab: 0x34c
+  __TEXT.__constg_swiftt: 0x26c
+  __TEXT.__swift5_typeref: 0x295
+  __TEXT.__swift5_reflstr: 0x109
+  __TEXT.__swift5_fieldmd: 0xcc
   __TEXT.__swift5_assocty: 0x48
-  __TEXT.__swift5_capture: 0xa0
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_proto: 0x24
   __TEXT.__swift5_types: 0x10
-  __TEXT.__unwind_info: 0x4c8
-  __TEXT.__objc_classname: 0x251
-  __TEXT.__objc_methname: 0x444d
-  __TEXT.__objc_methtype: 0xf0d
-  __TEXT.__objc_stubs: 0x2540
-  __DATA_CONST.__got: 0x2c0
+  __TEXT.__oslogstring: 0x24b
+  __TEXT.__swift5_capture: 0xc0
+  __TEXT.__unwind_info: 0x548
+  __TEXT.__objc_classname: 0x285
+  __TEXT.__objc_methname: 0x476c
+  __TEXT.__objc_methtype: 0xfbe
+  __TEXT.__objc_stubs: 0x2760
+  __DATA_CONST.__got: 0x2e8
   __DATA_CONST.__const: 0x400
-  __DATA_CONST.__objc_classlist: 0x80
+  __DATA_CONST.__objc_classlist: 0x90
   __DATA_CONST.__objc_protolist: 0x98
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1188
+  __DATA_CONST.__objc_selrefs: 0x1248
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0x48
+  __DATA_CONST.__objc_superrefs: 0x58
   __DATA_CONST.__objc_arraydata: 0x18
-  __AUTH_CONST.__auth_got: 0x618
+  __AUTH_CONST.__auth_got: 0x640
   __AUTH_CONST.__auth_ptr: 0x170
-  __AUTH_CONST.__const: 0x300
-  __AUTH_CONST.__cfstring: 0xac0
-  __AUTH_CONST.__objc_const: 0x2160
+  __AUTH_CONST.__const: 0x350
+  __AUTH_CONST.__cfstring: 0xb60
+  __AUTH_CONST.__objc_const: 0x2418
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x768
-  __AUTH.__data: 0x60
-  __DATA.__objc_ivar: 0x150
-  __DATA.__data: 0x800
+  __AUTH.__objc_data: 0x860
+  __AUTH.__data: 0x58
+  __DATA.__objc_ivar: 0x164
+  __DATA.__data: 0x830
   __DATA.__bss: 0x490
   __DATA.__common: 0x18
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 666CB3AA-E3A6-381B-905B-EC00B0A972B8
-  Functions: 531
-  Symbols:   1347
+  UUID: DE1622FF-04E0-3D3C-841F-2981C24B72B7
+  Functions: 593
+  Symbols:   1443
   CStrings:  0
 
Symbols:
+ +[ASDiscoveredAccessory supportsSecureCoding]
+ +[ASDiscoveredDisplayItem supportsSecureCoding]
+ -[ASAccessory setWifiAwarePairedDeviceID:]
+ -[ASAccessorySession _finishDiscovery:]
+ -[ASAccessorySession _updatePickerWithDiscoveredDisplayItems:completionHandler:]
+ -[ASAccessorySession finishPickerDiscovery:]
+ -[ASAccessorySession pickerDidReport:]
+ -[ASAccessorySession updatePickerShowingDiscoveredDisplayItems:completionHandler:]
+ -[ASDiscoveredAccessory .cxx_destruct]
+ -[ASDiscoveredAccessory bluetoothAdvertisementData]
+ -[ASDiscoveredAccessory bluetoothRSSI]
+ -[ASDiscoveredAccessory copyWithZone:]
+ -[ASDiscoveredAccessory descriptionWithLevel:]
+ -[ASDiscoveredAccessory description]
+ -[ASDiscoveredAccessory encodeWithCoder:]
+ -[ASDiscoveredAccessory encodeWithXPCObject:]
+ -[ASDiscoveredAccessory initWithCoder:]
+ -[ASDiscoveredAccessory initWithCoder:].cold.1
+ -[ASDiscoveredAccessory initWithDADevice:bundleID:]
+ -[ASDiscoveredAccessory initWithXPCObject:error:]
+ -[ASDiscoveredAccessory initWithXPCObject:error:].cold.1
+ -[ASDiscoveredAccessory isEqual:]
+ -[ASDiscoveredAccessory setBluetoothAdvertisementData:]
+ -[ASDiscoveredAccessory setBluetoothRSSI:]
+ -[ASDiscoveredDisplayItem .cxx_destruct]
+ -[ASDiscoveredDisplayItem accessory]
+ -[ASDiscoveredDisplayItem copyWithZone:]
+ -[ASDiscoveredDisplayItem descriptionWithLevel:]
+ -[ASDiscoveredDisplayItem encodeWithCoder:]
+ -[ASDiscoveredDisplayItem encodeWithXPCObject:]
+ -[ASDiscoveredDisplayItem initWithCoder:]
+ -[ASDiscoveredDisplayItem initWithCoder:].cold.1
+ -[ASDiscoveredDisplayItem initWithName:productImage:accessory:]
+ -[ASDiscoveredDisplayItem initWithXPCObject:error:]
+ -[ASDiscoveredDisplayItem initWithXPCObject:error:].cold.1
+ -[ASDiscoveredDisplayItem isEqual:]
+ -[ASDiscoveredDisplayItem setAccessory:]
+ -[ASPickerDisplayItem setName:]
+ -[ASPickerDisplayItem setProductImage:]
+ -[ASPickerDisplaySettings options]
+ -[ASPickerDisplaySettings setOptions:]
+ GCC_except_table20
+ GCC_except_table25
+ GCC_except_table31
+ GCC_except_table58
+ GCC_except_table61
+ OBJC_IVAR_$_ASAccessorySession._discoveredAccessories
+ OBJC_IVAR_$_ASDiscoveredAccessory._bluetoothAdvertisementData
+ OBJC_IVAR_$_ASDiscoveredAccessory._bluetoothRSSI
+ OBJC_IVAR_$_ASDiscoveredDisplayItem._accessory
+ OBJC_IVAR_$_ASPickerDisplaySettings._options
+ _ASPickerDisplaySettingsDiscoveryTimeoutUnbounded
+ _OBJC_CLASS_$_ASDiscoveredAccessory
+ _OBJC_CLASS_$_ASDiscoveredDisplayItem
+ _OBJC_CLASS_$_DAEvent
+ _OBJC_CLASS_$_NSKeyedArchiver
+ _OBJC_CLASS_$_NSKeyedUnarchiver
+ _OBJC_CLASS_$_NSSet
+ _OBJC_METACLASS_$_ASDiscoveredAccessory
+ _OBJC_METACLASS_$_ASDiscoveredDisplayItem
+ _OUTLINED_FUNCTION_1
+ _PROTOCOLS__TtC17AccessorySetupKit17ASUIClientWrapper.37
+ __44-[ASAccessorySession finishPickerDiscovery:]_block_invoke.cold.1
+ __44-[ASAccessorySession finishPickerDiscovery:]_block_invoke.cold.2
+ __82-[ASAccessorySession updatePickerShowingDiscoveredDisplayItems:completionHandler:]_block_invoke.cold.1
+ __82-[ASAccessorySession updatePickerShowingDiscoveredDisplayItems:completionHandler:]_block_invoke.cold.2
+ __82-[ASAccessorySession updatePickerShowingDiscoveredDisplayItems:completionHandler:]_block_invoke.cold.3
+ __OBJC_$_CLASS_METHODS_ASDiscoveredAccessory
+ __OBJC_$_CLASS_METHODS_ASDiscoveredDisplayItem
+ __OBJC_$_CLASS_PROP_LIST_ASDiscoveredAccessory
+ __OBJC_$_INSTANCE_METHODS_ASDiscoveredAccessory
+ __OBJC_$_INSTANCE_METHODS_ASDiscoveredDisplayItem
+ __OBJC_$_INSTANCE_VARIABLES_ASDiscoveredAccessory
+ __OBJC_$_INSTANCE_VARIABLES_ASDiscoveredDisplayItem
+ __OBJC_$_PROP_LIST_ASDiscoveredAccessory
+ __OBJC_$_PROP_LIST_ASDiscoveredDisplayItem
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_ASUIClientProto
+ __OBJC_$_PROTOCOL_METHOD_TYPES_ASUIClientProto
+ __OBJC_$_PROTOCOL_REFS_ASUIClientProto
+ __OBJC_CLASS_PROTOCOLS_$_ASDiscoveredAccessory
+ __OBJC_CLASS_RO_$_ASDiscoveredAccessory
+ __OBJC_CLASS_RO_$_ASDiscoveredDisplayItem
+ __OBJC_LABEL_PROTOCOL_$_ASUIClientProto
+ __OBJC_METACLASS_RO_$_ASDiscoveredAccessory
+ __OBJC_METACLASS_RO_$_ASDiscoveredDisplayItem
+ __OBJC_PROTOCOL_$_ASUIClientProto
+ ___44-[ASAccessorySession finishPickerDiscovery:]_block_invoke
+ ___82-[ASAccessorySession updatePickerShowingDiscoveredDisplayItems:completionHandler:]_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$_finishDiscovery:
+ _objc_msgSend$_updatePickerWithDiscoveredDisplayItems:completionHandler:
+ _objc_msgSend$accessory
+ _objc_msgSend$archivedDataWithRootObject:requiringSecureCoding:error:
+ _objc_msgSend$bluetoothAdvertisementData
+ _objc_msgSend$bluetoothRSSI
+ _objc_msgSend$intValue
+ _objc_msgSend$numberWithInt:
+ _objc_msgSend$options
+ _objc_msgSend$setBluetoothAdvertisementData:
+ _objc_msgSend$setBluetoothRSSI:
+ _objc_msgSend$setDescriptor:
+ _objc_msgSend$setDisplayName:
+ _objc_msgSend$setIdentifier:
+ _objc_msgSend$setState:
+ _objc_msgSend$setWithArray:
+ _objc_msgSend$unarchivedObjectOfClasses:fromData:error:
+ _symbolic Sb
+ block_copy_helper.71
+ block_copy_helper.77
+ block_copy_helper.81
+ block_copy_helper.88
+ block_descriptor.73
+ block_descriptor.79
+ block_descriptor.83
+ block_descriptor.90
+ block_destroy_helper.72
+ block_destroy_helper.78
+ block_destroy_helper.82
+ block_destroy_helper.89
- GCC_except_table19
- GCC_except_table24
- GCC_except_table30
- GCC_except_table51
- GCC_except_table54
- _PROTOCOLS__TtC17AccessorySetupKit17ASUIClientWrapper.31
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_ASUIClient
- __OBJC_$_PROTOCOL_METHOD_TYPES_ASUIClient
- __OBJC_$_PROTOCOL_REFS_ASUIClient
- __OBJC_LABEL_PROTOCOL_$_ASUIClient
- __OBJC_PROTOCOL_$_ASUIClient
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- block_copy_helper.55
- block_copy_helper.58
- block_copy_helper.64
- block_copy_helper.75
- block_descriptor.57
- block_descriptor.60
- block_descriptor.66
- block_descriptor.77
- block_destroy_helper.56
- block_destroy_helper.59
- block_destroy_helper.65
- block_destroy_helper.76

```
