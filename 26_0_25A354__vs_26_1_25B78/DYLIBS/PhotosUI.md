## PhotosUI

> `/System/iOSSupport/System/Library/Frameworks/PhotosUI.framework/Versions/A/PhotosUI`

```diff

-801.43.240.0.0
-  __TEXT.__text: 0x2c148
-  __TEXT.__auth_stubs: 0xd20
-  __TEXT.__objc_methlist: 0x380c
-  __TEXT.__const: 0x1970
-  __TEXT.__swift5_typeref: 0x44a
-  __TEXT.__swift5_fieldmd: 0x538
-  __TEXT.__constg_swiftt: 0x728
-  __TEXT.__swift5_builtin: 0xc8
-  __TEXT.__swift5_reflstr: 0x4ca
-  __TEXT.__swift5_assocty: 0x258
-  __TEXT.__swift5_protos: 0x8
-  __TEXT.__swift5_proto: 0xf0
-  __TEXT.__swift5_types: 0x84
+811.0.106.0.0
+  __TEXT.__text: 0x2e574
+  __TEXT.__auth_stubs: 0xdc0
+  __TEXT.__objc_methlist: 0x38dc
+  __TEXT.__const: 0x1c90
+  __TEXT.__swift5_typeref: 0x51e
+  __TEXT.__swift5_fieldmd: 0x5a8
+  __TEXT.__constg_swiftt: 0x6fc
+  __TEXT.__swift5_builtin: 0xf0
+  __TEXT.__swift5_reflstr: 0x55a
+  __TEXT.__swift5_assocty: 0x288
+  __TEXT.__swift5_protos: 0xc
+  __TEXT.__swift5_proto: 0x108
+  __TEXT.__swift5_types: 0x8c
   __TEXT.__swift5_capture: 0x10
-  __TEXT.__cstring: 0x443a
+  __TEXT.__cstring: 0x44f9
   __TEXT.__gcc_except_tab: 0x308
-  __TEXT.__oslogstring: 0xde5
-  __TEXT.__unwind_info: 0xee0
-  __TEXT.__objc_classname: 0x869
-  __TEXT.__objc_methname: 0xa045
-  __TEXT.__objc_methtype: 0x1b39
-  __TEXT.__objc_stubs: 0x65c0
-  __DATA_CONST.__got: 0x628
-  __DATA_CONST.__const: 0xc98
-  __DATA_CONST.__objc_classlist: 0x1a8
+  __TEXT.__oslogstring: 0xe27
+  __TEXT.__unwind_info: 0xfa0
+  __TEXT.__objc_classname: 0x86b
+  __TEXT.__objc_methname: 0xa390
+  __TEXT.__objc_methtype: 0x1b10
+  __TEXT.__objc_stubs: 0x6600
+  __DATA_CONST.__got: 0x640
+  __DATA_CONST.__const: 0xcf0
+  __DATA_CONST.__objc_classlist: 0x1a0
   __DATA_CONST.__objc_catlist: 0x18
-  __DATA_CONST.__objc_protolist: 0x138
+  __DATA_CONST.__objc_protolist: 0x140
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x23d0
+  __DATA_CONST.__objc_selrefs: 0x2450
   __DATA_CONST.__objc_protorefs: 0x78
   __DATA_CONST.__objc_superrefs: 0x100
   __DATA_CONST.__objc_arraydata: 0x28
-  __AUTH_CONST.__auth_got: 0x6a0
-  __AUTH_CONST.__auth_ptr: 0x178
-  __AUTH_CONST.__const: 0xa60
-  __AUTH_CONST.__cfstring: 0x21c0
-  __AUTH_CONST.__objc_const: 0x60c8
+  __AUTH_CONST.__auth_got: 0x6f0
+  __AUTH_CONST.__auth_ptr: 0x1a8
+  __AUTH_CONST.__const: 0xb20
+  __AUTH_CONST.__cfstring: 0x2300
+  __AUTH_CONST.__objc_const: 0x61e0
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH.__objc_data: 0x1110
+  __AUTH.__objc_data: 0x1130
   __AUTH.__data: 0x1e8
-  __DATA.__objc_ivar: 0x354
-  __DATA.__data: 0x1140
+  __DATA.__objc_ivar: 0x384
+  __DATA.__data: 0x1240
   __DATA.__common: 0x121
-  __DATA.__bss: 0x1cb0
+  __DATA.__bss: 0x1fb0
   __DATA_DIRTY.__objc_data: 0x480
-  __DATA_DIRTY.__data: 0x2b8
+  __DATA_DIRTY.__data: 0xf8
   __DATA_DIRTY.__bss: 0x200
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 2A0E0FFC-6AD0-3368-B98F-791D68B042C7
-  Functions: 1883
-  Symbols:   3425
+  UUID: B0E256EA-8FDA-33DA-80F5-43B67A97C901
+  Functions: 1967
+  Symbols:   3489
   CStrings:  0
 
Symbols:
+ -[PHPickerConfiguration _primaryButtonType]
+ -[PHPickerConfiguration _secondaryButtonType]
+ -[PHPickerConfiguration _setPrimaryButtonType:]
+ -[PHPickerConfiguration _setSecondaryButtonType:]
+ -[PHPickerConfiguration prompt]
+ -[PHPickerConfiguration setPrompt:]
+ -[PHPickerConfiguration setTitle:]
+ -[PHPickerConfiguration title]
+ -[PHPickerUpdateConfiguration _didSetPrimaryButtonType]
+ -[PHPickerUpdateConfiguration _didSetPrompt]
+ -[PHPickerUpdateConfiguration _didSetSecondaryButtonType]
+ -[PHPickerUpdateConfiguration _didSetSharedAlbumSheetConfiguration]
+ -[PHPickerUpdateConfiguration _didSetTitle]
+ -[PHPickerUpdateConfiguration _primaryButtonType]
+ -[PHPickerUpdateConfiguration _secondaryButtonType]
+ -[PHPickerUpdateConfiguration _setPrimaryButtonType:]
+ -[PHPickerUpdateConfiguration _setSecondaryButtonType:]
+ -[PHPickerUpdateConfiguration _setSharedAlbumSheetConfiguration:]
+ -[PHPickerUpdateConfiguration prompt]
+ -[PHPickerUpdateConfiguration setPrompt:]
+ -[PHPickerUpdateConfiguration setTitle:]
+ -[PHPickerUpdateConfiguration title]
+ -[PHPickerViewController _finishPickingWithResults:action:error:]
+ -[PHPickerViewController _overrideSelectedItemsWithIdentifiers:]
+ -[PHPickerViewController _pickerDidFinishPicking:action:error:]
+ -[PHPickerViewController deselectItemsWithIdentifiers:]
+ -[PHPickerViewController moveItemWithIdentifier:afterItemWithIdentifier:]
+ -[PUPickerExtensionHostContext _pickerDidFinishPicking:action:error:]
+ -[PUPickerExtensionVendorContext _deselectItemsWithIdentifiers:]
+ -[PUPickerExtensionVendorContext _moveItemWithIdentifier:afterIdentifier:]
+ -[PUPickerExtensionVendorContext _overrideSelectedItemsWithIdentifiers:]
+ GCC_except_table566
+ GCC_except_table589
+ GCC_except_table913
+ GCC_except_table916
+ GCC_except_table918
+ GCC_except_table991
+ OBJC_IVAR_$_PHPickerConfiguration.__primaryButtonType
+ OBJC_IVAR_$_PHPickerConfiguration.__secondaryButtonType
+ OBJC_IVAR_$_PHPickerConfiguration._prompt
+ OBJC_IVAR_$_PHPickerConfiguration._title
+ OBJC_IVAR_$_PHPickerUpdateConfiguration.__didSetPrimaryButtonType
+ OBJC_IVAR_$_PHPickerUpdateConfiguration.__didSetPrompt
+ OBJC_IVAR_$_PHPickerUpdateConfiguration.__didSetSecondaryButtonType
+ OBJC_IVAR_$_PHPickerUpdateConfiguration.__didSetSharedAlbumSheetConfiguration
+ OBJC_IVAR_$_PHPickerUpdateConfiguration.__didSetTitle
+ OBJC_IVAR_$_PHPickerUpdateConfiguration.__primaryButtonType
+ OBJC_IVAR_$_PHPickerUpdateConfiguration.__secondaryButtonType
+ OBJC_IVAR_$_PHPickerUpdateConfiguration._prompt
+ OBJC_IVAR_$_PHPickerUpdateConfiguration._title
+ _OBJC_CLASS_$_PFMediaUtilities
+ _OUTLINED_FUNCTION_47
+ _OUTLINED_FUNCTION_48
+ _OUTLINED_FUNCTION_49
+ _OUTLINED_FUNCTION_50
+ _OUTLINED_FUNCTION_51
+ _OUTLINED_FUNCTION_52
+ _OUTLINED_FUNCTION_53
+ _OUTLINED_FUNCTION_54
+ _OUTLINED_FUNCTION_55
+ __44-[PHPickerViewController _popViewController]_block_invoke.827
+ __OBJC_$_INSTANCE_METHODS__TtC8PhotosUIP33_E2E20DF4EAC1FCE07E5336962A6E0BEF23_PHPickerOverlayStorage(PhotosUI)
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_PHPickerViewControllerDelegate_Private
+ __OBJC_$_PROTOCOL_METHOD_TYPES_PHPickerViewControllerDelegate_Private
+ __OBJC_$_PROTOCOL_REFS_PHPickerViewControllerDelegate_Private
+ __OBJC_CLASS_PROTOCOLS_$__TtC8PhotosUIP33_E2E20DF4EAC1FCE07E5336962A6E0BEF23_PHPickerOverlayStorage(PhotosUI)
+ __OBJC_LABEL_PROTOCOL_$_PHPickerViewControllerDelegate_Private
+ __OBJC_PROTOCOL_$_PHPickerViewControllerDelegate_Private
+ ___64-[PUPickerExtensionVendorContext _deselectItemsWithIdentifiers:]_block_invoke
+ ___69-[PUPickerExtensionHostContext _pickerDidFinishPicking:action:error:]_block_invoke
+ ___72-[PUPickerExtensionVendorContext _overrideSelectedItemsWithIdentifiers:]_block_invoke
+ ___74-[PUPickerExtensionVendorContext _moveItemWithIdentifier:afterIdentifier:]_block_invoke
+ ___block_descriptor_64_e8_32s40s48s_e5_v8?0ls32l8s40l8s48l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_instantiateGenericMetadata
+ ___swift_memcpy120_8
+ ___swift_memcpy32_8
+ ___swift_memcpy576_8
+ __block_literal_global.1071
+ __block_literal_global.1217
+ __block_literal_global.1273
+ __block_literal_global.1373
+ __block_literal_global.15.1669
+ __block_literal_global.1509
+ __block_literal_global.1674
+ __block_literal_global.751
+ __block_literal_global.826
+ __block_literal_global.876
+ _associated conformance 8PhotosUI24HashableRawRepresentable33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLVyxGSHAASQ
+ _associated conformance So26_PHPickerPrimaryButtonTypeVSHSCSQ
+ _associated conformance So28_PHPickerSecondaryButtonTypeVSHSCSQ
+ _bzero
+ _extensionAuxiliaryHostProtocol.__interface.1670
+ _extensionAuxiliaryHostProtocol.interface.1067
+ _extensionAuxiliaryHostProtocol.onceToken.1066
+ _extensionAuxiliaryHostProtocol.onceToken.1370
+ _extensionAuxiliaryHostProtocol.onceToken.1668
+ _extensionAuxiliaryVendorProtocol.__interface.1675
+ _extensionAuxiliaryVendorProtocol.interface.1072
+ _extensionAuxiliaryVendorProtocol.onceToken.1070
+ _extensionAuxiliaryVendorProtocol.onceToken.1372
+ _extensionAuxiliaryVendorProtocol.onceToken.1673
+ _get_enum_tag_for_layout_string SSSgSg
+ _get_enum_tag_for_layout_string So37_PHPickerShareAlbumSheetConfigurationCSgSg
+ _objc_msgSend$_deselectItemsWithIdentifiers:
+ _objc_msgSend$_finishPickingWithResults:action:error:
+ _objc_msgSend$_moveItemWithIdentifier:afterIdentifier:
+ _objc_msgSend$_overrideSelectedItemsWithIdentifiers:
+ _objc_msgSend$_pickerDidFinishPicking:action:error:
+ _objc_msgSend$_primaryButtonType
+ _objc_msgSend$_secondaryButtonType
+ _objc_msgSend$deselectItemsWithIdentifiers:
+ _objc_msgSend$moveItemWithIdentifier:afterItemWithIdentifier:
+ _objc_msgSend$protectedTemporaryItemsSubdirectoryName
+ _objc_msgSend$px_mainScreen
+ _objc_msgSend$setAccessibilityLabel:
+ _swift_checkMetadataState
+ _swift_cvw_allocateGenericValueMetadataWithLayoutString
+ _swift_cvw_initStructMetadataWithLayoutString
+ _swift_cvw_initWithTake
+ _swift_getAssociatedTypeWitness
+ _swift_getGenericMetadata
+ _swift_getTypeByMangledNameInContextInMetadataState2
+ _symbolic $s8PhotosUI38_PHPickerViewControllerPrivateDelegateP
+ _symbolic 8RawValueSYQz
+ _symbolic SSSgSg
+ _symbolic So37_PHPickerShareAlbumSheetConfigurationCSgSg
+ _symbolic _____ 8PhotosUI24HashableRawRepresentable33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLV
+ _symbolic _____ So26_PHPickerPrimaryButtonTypeV
+ _symbolic _____ So28_PHPickerSecondaryButtonTypeV
+ _symbolic _____Sg So26_PHPickerPrimaryButtonTypeV
+ _symbolic _____Sg So28_PHPickerSecondaryButtonTypeV
+ _symbolic ______pSgXw 8PhotosUI38_PHPickerViewControllerPrivateDelegateP
+ _symbolic _____y_____G 8PhotosUI24HashableRawRepresentable33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLV So20PHPickerCapabilitiesV
+ _symbolic _____y_____G 8PhotosUI24HashableRawRepresentable33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLV So21NSDirectionalRectEdgeV
+ _symbolic _____y_____G 8PhotosUI24HashableRawRepresentable33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLV So23_PHPickerCollectionTypeV
+ _symbolic _____y_____G 8PhotosUI24HashableRawRepresentable33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLV So28_PHPickerPrivateCapabilitiesV
+ _symbolic _____y_____G 8PhotosUI24HashableRawRepresentable33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLV So33_PHPickerCollectionSuggestionTypeV
+ _symbolic _____y_____GSg 8PhotosUI24HashableRawRepresentable33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLV So21NSDirectionalRectEdgeV
+ _type_layout_string So21NSDirectionalRectEdgeV
- -[PHPickerUpdateConfiguration set_sharedAlbumSheetConfiguration:]
- -[PHPickerViewController _finishPickingWithResults:error:]
- -[PHPickerViewController _pickerDidFinishPicking:error:]
- -[PHPickerViewController _pickerDidPerformCancelAction]
- -[PHPickerViewController _pickerDidPerformConfirmationAction]
- -[PHPickerViewController _updateSelectedAssetsWithIdentifiers:]
- -[PUPickerExtensionHostContext _pickerDidFinishPicking:error:]
- -[PUPickerExtensionHostContext _pickerDidPerformCancelAction]
- -[PUPickerExtensionHostContext _pickerDidPerformConfirmationAction]
- -[PUPickerExtensionVendorContext _deselectAssetsWithIdentifiers:]
- -[PUPickerExtensionVendorContext _moveAssetWithIdentifier:afterIdentifier:]
- -[PUPickerExtensionVendorContext _updateSelectedAssetsWithIdentifiers:]
- -[_PHPickerSuggestionGroup _initWithSuggestions:defaultSuggestionIndex:isForWallpaper:isForBackdrop:]
- -[_PHPickerSuggestionGroup isForBackdrop]
- GCC_except_table570
- GCC_except_table593
- GCC_except_table890
- GCC_except_table900
- GCC_except_table905
- GCC_except_table976
- OBJC_IVAR_$__PHPickerSuggestionGroup._isForBackdrop
- _PROTOCOLS__TtC8PhotosUIP33_E2E20DF4EAC1FCE07E5336962A6E0BEF23_PHPickerOverlayStorage.100
- __44-[PHPickerViewController _popViewController]_block_invoke.763
- __DATA__TtC8PhotosUIP33_E2E20DF4EAC1FCE07E5336962A6E0BEF49_PHPickerConfigurationStorageForNonEquatableTypes
- __INSTANCE_METHODS__TtC8PhotosUIP33_E2E20DF4EAC1FCE07E5336962A6E0BEF23_PHPickerOverlayStorage
- __IVARS__TtC8PhotosUIP33_E2E20DF4EAC1FCE07E5336962A6E0BEF49_PHPickerConfigurationStorageForNonEquatableTypes
- __METACLASS_DATA__TtC8PhotosUIP33_E2E20DF4EAC1FCE07E5336962A6E0BEF49_PHPickerConfigurationStorageForNonEquatableTypes
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_PHPickerViewControllerDelegate_Internal
- __OBJC_$_PROTOCOL_METHOD_TYPES_PHPickerViewControllerDelegate_Internal
- __OBJC_$_PROTOCOL_REFS_PHPickerViewControllerDelegate_Internal
- __OBJC_LABEL_PROTOCOL_$_PHPickerViewControllerDelegate_Internal
- __OBJC_PROTOCOL_$_PHPickerViewControllerDelegate_Internal
- __OBJC_PROTOCOL_REFERENCE_$_PHPickerViewControllerDelegate_Internal
- __PROTOCOLS__TtC8PhotosUIP33_E2E20DF4EAC1FCE07E5336962A6E0BEF23_PHPickerOverlayStorage
- ___61-[PUPickerExtensionHostContext _pickerDidPerformCancelAction]_block_invoke
- ___62-[PUPickerExtensionHostContext _pickerDidFinishPicking:error:]_block_invoke
- ___65-[PUPickerExtensionVendorContext _deselectAssetsWithIdentifiers:]_block_invoke
- ___67-[PUPickerExtensionHostContext _pickerDidPerformConfirmationAction]_block_invoke
- ___71-[PUPickerExtensionVendorContext _updateSelectedAssetsWithIdentifiers:]_block_invoke
- ___75-[PUPickerExtensionVendorContext _moveAssetWithIdentifier:afterIdentifier:]_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_memcpy392_8
- ___swift_memcpy56_8
- __block_literal_global.1076
- __block_literal_global.1224
- __block_literal_global.1280
- __block_literal_global.1380
- __block_literal_global.15.1684
- __block_literal_global.1516
- __block_literal_global.1689
- __block_literal_global.689
- __block_literal_global.762
- __block_literal_global.848
- _associated conformance 8PhotosUI49_PHPickerConfigurationStorageForNonEquatableTypes33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLCSHAASQ
- _extensionAuxiliaryHostProtocol.__interface.1685
- _extensionAuxiliaryHostProtocol.interface.1071
- _extensionAuxiliaryHostProtocol.onceToken.1070
- _extensionAuxiliaryHostProtocol.onceToken.1377
- _extensionAuxiliaryHostProtocol.onceToken.1683
- _extensionAuxiliaryVendorProtocol.__interface.1690
- _extensionAuxiliaryVendorProtocol.interface.1077
- _extensionAuxiliaryVendorProtocol.onceToken.1075
- _extensionAuxiliaryVendorProtocol.onceToken.1379
- _extensionAuxiliaryVendorProtocol.onceToken.1688
- _objc_msgSend$_deselectAssetsWithIdentifiers:
- _objc_msgSend$_finishPickingWithResults:error:
- _objc_msgSend$_initWithSuggestions:defaultSuggestionIndex:isForWallpaper:isForBackdrop:
- _objc_msgSend$_moveAssetWithIdentifier:afterIdentifier:
- _objc_msgSend$_pickerDidFinishPicking:error:
- _objc_msgSend$_pickerDidPerformCancelAction
- _objc_msgSend$_pickerDidPerformConfirmationAction
- _objc_msgSend$_updateSelectedAssetsWithIdentifiers:
- _objc_msgSend$deselectAssetsWithIdentifiers:
- _objc_msgSend$moveAssetWithIdentifier:afterAssetWithIdentifier:
- _symbolic So37_PHPickerShareAlbumSheetConfigurationCSg
- _symbolic _____ 8PhotosUI49_PHPickerConfigurationStorageForNonEquatableTypes33_E2E20DF4EAC1FCE07E5336962A6E0BEFLLC
- _symbolic _____Sg So21NSDirectionalRectEdgeV
- _type_layout_string So33_PHPickerCollectionSuggestionTypeV

```
