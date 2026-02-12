## DocumentManagerExecutables

> `/System/iOSSupport/System/Library/AccessibilityBundles/DocumentManagerExecutables.axbundle/Contents/MacOS/DocumentManagerExecutables`

```diff

-3004.3.0.0.0
-  __TEXT.__text: 0xf6c
-  __TEXT.__auth_stubs: 0x1e0
-  __TEXT.__objc_methlist: 0x1bc
-  __TEXT.__cstring: 0x332
-  __TEXT.__const: 0x10
-  __TEXT.__gcc_except_tab: 0x2c
-  __TEXT.__unwind_info: 0xe0
-  __TEXT.__objc_classname: 0x14e
-  __TEXT.__objc_methname: 0x55c
-  __TEXT.__objc_methtype: 0x5d
-  __TEXT.__objc_stubs: 0x560
-  __DATA_CONST.__got: 0x50
-  __DATA_CONST.__const: 0xd8
-  __DATA_CONST.__objc_classlist: 0x48
+3005.4.5.0.0
+  __TEXT.__text: 0x5aa4
+  __TEXT.__auth_stubs: 0x390
+  __TEXT.__objc_methlist: 0x994
+  __TEXT.__const: 0x20
+  __TEXT.__gcc_except_tab: 0x150
+  __TEXT.__cstring: 0x1228
+  __TEXT.__unwind_info: 0x2b8
+  __TEXT.__objc_classname: 0x785
+  __TEXT.__objc_methname: 0xe5e
+  __TEXT.__objc_methtype: 0x9a
+  __TEXT.__objc_stubs: 0x1060
+  __DATA_CONST.__got: 0x128
+  __DATA_CONST.__const: 0x2b8
+  __DATA_CONST.__objc_classlist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1b8
-  __DATA_CONST.__objc_superrefs: 0x10
-  __AUTH_CONST.__auth_got: 0x100
-  __AUTH_CONST.__const: 0x80
-  __AUTH_CONST.__cfstring: 0x400
-  __AUTH_CONST.__objc_const: 0x510
+  __DATA_CONST.__objc_selrefs: 0x4e8
+  __DATA_CONST.__objc_superrefs: 0x80
+  __AUTH_CONST.__auth_got: 0x1d8
+  __AUTH_CONST.__const: 0x100
+  __AUTH_CONST.__cfstring: 0x16a0
+  __AUTH_CONST.__objc_const: 0x1b40
+  __AUTH.__objc_data: 0xc30
+  __DATA.__objc_ivar: 0x4
   __DATA_DIRTY.__objc_data: 0x2d0
   __DATA_DIRTY.__bss: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/FileProvider.framework/Versions/A/FileProvider
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/PrivateFrameworks/AXMediaUtilities.framework/Versions/A/AXMediaUtilities
+  - /System/Library/PrivateFrameworks/AXRuntime.framework/Versions/A/AXRuntime
   - /System/Library/PrivateFrameworks/AccessibilityUtilities.framework/Versions/A/AccessibilityUtilities
   - /System/iOSSupport/System/Library/Frameworks/UIKit.framework/Versions/A/UIKit
   - /System/iOSSupport/System/Library/PrivateFrameworks/AccessibilityUIUtilities.framework/Versions/A/AccessibilityUIUtilities
+  - /System/iOSSupport/System/Library/PrivateFrameworks/DocumentManager.framework/Versions/A/DocumentManager
   - /System/iOSSupport/System/Library/PrivateFrameworks/UIAccessibility.framework/Versions/A/UIAccessibility
   - /usr/lib/libAXSafeCategoryBundle.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F096F6DC-8500-3C62-B4FB-500F408ACED4
-  Functions: 38
-  Symbols:   186
+  UUID: 530D9378-CFB5-3224-9A0F-BCD3875D4E5C
+  Functions: 190
+  Symbols:   700
   CStrings:  0
 
Symbols:
+ +[DOCCopyableLabelAccessibility _accessibilityPerformValidations:]
+ +[DOCCopyableLabelAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCCopyableLabelAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCFilenameViewControllerAccessibility _accessibilityPerformValidations:]
+ +[DOCFilenameViewControllerAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCFilenameViewControllerAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCItemCollectionCellAccessibility _accessibilityPerformValidations:]
+ +[DOCItemCollectionCellAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCItemCollectionCellAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCItemCollectionGridCellAccessibility _accessibilityPerformValidations:]
+ +[DOCItemCollectionGridCellAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCItemCollectionGridCellAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCItemCollectionListCellAccessibility _accessibilityPerformValidations:]
+ +[DOCItemCollectionListCellAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCItemCollectionListCellAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCItemCollectionOutlineCellAccessibility _accessibilityPerformValidations:]
+ +[DOCItemCollectionOutlineCellAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCItemCollectionOutlineCellAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCItemCollectionViewAccessibility _accessibilityPerformValidations:]
+ +[DOCItemCollectionViewAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCItemCollectionViewAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCItemInfoOpenButtonAccessibility _accessibilityPerformValidations:]
+ +[DOCItemInfoOpenButtonAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCItemInfoOpenButtonAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCItemRenameTextViewAccessibility _accessibilityPerformValidations:]
+ +[DOCItemRenameTextViewAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCItemRenameTextViewAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCMetadataKeyValueRowAccessibility _accessibilityPerformValidations:]
+ +[DOCMetadataKeyValueRowAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCMetadataKeyValueRowAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCPickerFilenameViewAccessibility _accessibilityPerformValidations:]
+ +[DOCPickerFilenameViewAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCPickerFilenameViewAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCProgressIndicatorViewAccessibility _accessibilityPerformValidations:]
+ +[DOCProgressIndicatorViewAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCProgressIndicatorViewAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCPromptHeaderViewAccessibility _accessibilityPerformValidations:]
+ +[DOCPromptHeaderViewAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCPromptHeaderViewAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCSearchControllerAccessibility _accessibilityPerformValidations:]
+ +[DOCSearchControllerAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCSearchControllerAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCSidebarHeaderCellAccessibility _accessibilityPerformValidations:]
+ +[DOCSidebarHeaderCellAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCSidebarHeaderCellAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCSidebarItemCellAccessibility _accessibilityPerformValidations:]
+ +[DOCSidebarItemCellAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCSidebarItemCellAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[DOCSidebarViewControllerAccessibility _accessibilityPerformValidations:]
+ +[DOCSidebarViewControllerAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[DOCSidebarViewControllerAccessibility(SafeCategory) safeCategoryTargetClassName]
+ +[UIBarButtonItemAccessibility__DocumentManager__UIKit _accessibilityPerformValidations:]
+ +[UIBarButtonItemAccessibility__DocumentManager__UIKit(SafeCategory) safeCategoryBaseClass]
+ +[UIBarButtonItemAccessibility__DocumentManager__UIKit(SafeCategory) safeCategoryTargetClassName]
+ +[UIDocumentBrowserActionBarButtonAccessibility _accessibilityPerformValidations:]
+ +[UIDocumentBrowserActionBarButtonAccessibility(SafeCategory) safeCategoryBaseClass]
+ +[UIDocumentBrowserActionBarButtonAccessibility(SafeCategory) safeCategoryTargetClassName]
+ -[AXDocumentCustomAction .cxx_destruct]
+ -[AXDocumentCustomAction action]
+ -[AXDocumentCustomAction setAction:]
+ -[DOCCopyableLabelAccessibility _axBehavesAsLink]
+ -[DOCCopyableLabelAccessibility _axCopyDetail]
+ -[DOCCopyableLabelAccessibility _axHasCopyGesture]
+ -[DOCCopyableLabelAccessibility accessibilityActivate]
+ -[DOCCopyableLabelAccessibility accessibilityCustomActions]
+ -[DOCCopyableLabelAccessibility accessibilityTraits]
+ -[DOCFilenameViewControllerAccessibility _accessibilityLoadAccessibilityInformation]
+ -[DOCFilenameViewControllerAccessibility loadView]
+ -[DOCItemCollectionCellAccessibility _accessibilityItemCollectionViewController]
+ -[DOCItemCollectionCellAccessibility _axAttrTitle]
+ -[DOCItemCollectionCellAccessibility _axCustomActionsFromUIMenu:]
+ -[DOCItemCollectionCellAccessibility accessibilityCustomActions]
+ -[DOCItemCollectionCellAccessibility accessibilityIdentifier]
+ -[DOCItemCollectionCellAccessibility accessibilityScrollToVisible]
+ -[DOCItemCollectionCellAccessibility accessibilityTraits]
+ -[DOCItemCollectionCellAccessibility accessibilityValue]
+ -[DOCItemCollectionCellAccessibility isAccessibilityElement]
+ -[DOCItemCollectionGridCellAccessibility _accessibilityIsFolder]
+ -[DOCItemCollectionGridCellAccessibility _accessibilitySubviewIsVisible:]
+ -[DOCItemCollectionGridCellAccessibility _axAttrTitle]
+ -[DOCItemCollectionGridCellAccessibility accessibilityActivationPoint]
+ -[DOCItemCollectionGridCellAccessibility accessibilityDropPointDescriptors]
+ -[DOCItemCollectionGridCellAccessibility accessibilityLabel]
+ -[DOCItemCollectionGridCellAccessibility accessibilityUserInputLabels]
+ -[DOCItemCollectionListCellAccessibility _accessibilityIsFolder]
+ -[DOCItemCollectionListCellAccessibility _axAttrTitle]
+ -[DOCItemCollectionListCellAccessibility accessibilityLabel]
+ -[DOCItemCollectionListCellAccessibility accessibilityUserInputLabels]
+ -[DOCItemCollectionOutlineCellAccessibility accessibilityLabel]
+ -[DOCItemCollectionViewAccessibility _accessibilityOpaqueElementScrollsContentIntoView]
+ -[DOCItemCollectionViewAccessibility _accessibilitySupplementaryFooterViews]
+ -[DOCItemCollectionViewAccessibility accessibilityIdentifier]
+ -[DOCItemCollectionViewAccessibility accessibilityValue]
+ -[DOCItemInfoOpenButtonAccessibility accessibilityLabel]
+ -[DOCItemInfoOpenButtonAccessibility accessibilityTraits]
+ -[DOCItemInfoOpenButtonAccessibility isAccessibilityElement]
+ -[DOCItemRenameTextViewAccessibility _accessibilityLoadAccessibilityInformation]
+ -[DOCItemRenameTextViewAccessibility _accessibilitySortPriority]
+ -[DOCItemRenameTextViewAccessibility _axIsClearButtonInstalled]
+ -[DOCItemRenameTextViewAccessibility _axMarkupClearButton]
+ -[DOCItemRenameTextViewAccessibility didMoveToSuperview]
+ -[DOCItemRenameTextViewAccessibility installClearButton]
+ -[DOCItemRenameTextViewAccessibility isAccessibilityElement]
+ -[DOCMetadataKeyValueRowAccessibility _axMenuButton]
+ -[DOCMetadataKeyValueRowAccessibility accessibilityActivate]
+ -[DOCMetadataKeyValueRowAccessibility accessibilityCustomActions]
+ -[DOCMetadataKeyValueRowAccessibility accessibilityLabel]
+ -[DOCMetadataKeyValueRowAccessibility isAccessibilityElement]
+ -[DOCPickerFilenameViewAccessibility _accessibilityLoadAccessibilityInformation]
+ -[DOCPickerFilenameViewAccessibility updateTagButtonAccessibility:]
+ -[DOCProgressIndicatorViewAccessibility _accessibilityAutomationType]
+ -[DOCProgressIndicatorViewAccessibility accessibilityLabel]
+ -[DOCProgressIndicatorViewAccessibility accessibilityTraits]
+ -[DOCProgressIndicatorViewAccessibility accessibilityValue]
+ -[DOCProgressIndicatorViewAccessibility isAccessibilityElement]
+ -[DOCPromptHeaderViewAccessibility accessibilityLabel]
+ -[DOCSearchControllerAccessibility searchBarTextDidEndEditing:]
+ -[DOCSidebarHeaderCellAccessibility accessibilityActivationPoint]
+ -[DOCSidebarHeaderCellAccessibility accessibilityLabel]
+ -[DOCSidebarHeaderCellAccessibility accessibilityTraits]
+ -[DOCSidebarHeaderCellAccessibility isAccessibilityElement]
+ -[DOCSidebarItemCellAccessibility _accessibilityRoleDescription]
+ -[DOCSidebarItemCellAccessibility _accessibilitySupplementaryFooterViews]
+ -[DOCSidebarItemCellAccessibility accessibilityCustomActions]
+ -[DOCSidebarItemCellAccessibility accessibilityLabel]
+ -[DOCSidebarItemCellAccessibility accessibilityTraits]
+ -[DOCSidebarItemCellAccessibility accessibilityValue]
+ -[DOCSidebarViewControllerAccessibility _accessibilityLoadAccessibilityInformation]
+ -[DOCSidebarViewControllerAccessibility viewDidLoad]
+ -[UIBarButtonItemAccessibility__DocumentManager__UIKit accessibilityLabel]
+ -[UIDocumentBrowserActionBarButtonAccessibility accessibilityLabel]
+ GCC_except_table15
+ GCC_except_table18
+ GCC_except_table4
+ GCC_except_table5
+ OBJC_IVAR_$_AXDocumentCustomAction._action
+ _AXDoesRequestingClientDeserveAutomation
+ _AXFormatFloatWithPercentage
+ _AXPerformBlockOnMainThreadAfterDelay
+ _AXServerCache
+ _AX_CGRectGetCenter
+ _NSAttachmentAttributeName
+ _NSClassFromString
+ _OBJC_CLASS_$_AXDocumentCustomAction
+ _OBJC_CLASS_$_DOCCopyableLabelAccessibility
+ _OBJC_CLASS_$_DOCFilenameViewControllerAccessibility
+ _OBJC_CLASS_$_DOCItemCollectionCellAccessibility
+ _OBJC_CLASS_$_DOCItemCollectionGridCellAccessibility
+ _OBJC_CLASS_$_DOCItemCollectionListCellAccessibility
+ _OBJC_CLASS_$_DOCItemCollectionOutlineCellAccessibility
+ _OBJC_CLASS_$_DOCItemCollectionViewAccessibility
+ _OBJC_CLASS_$_DOCItemInfoOpenButtonAccessibility
+ _OBJC_CLASS_$_DOCItemRenameTextViewAccessibility
+ _OBJC_CLASS_$_DOCMetadataKeyValueRowAccessibility
+ _OBJC_CLASS_$_DOCPickerFilenameViewAccessibility
+ _OBJC_CLASS_$_DOCProgressIndicatorViewAccessibility
+ _OBJC_CLASS_$_DOCPromptHeaderViewAccessibility
+ _OBJC_CLASS_$_DOCSearchControllerAccessibility
+ _OBJC_CLASS_$_DOCSidebarHeaderCellAccessibility
+ _OBJC_CLASS_$_DOCSidebarItemCellAccessibility
+ _OBJC_CLASS_$_DOCSidebarViewControllerAccessibility
+ _OBJC_CLASS_$_FPItem
+ _OBJC_CLASS_$_NSArray
+ _OBJC_CLASS_$_NSMutableArray
+ _OBJC_CLASS_$_NSMutableSet
+ _OBJC_CLASS_$_NSScanner
+ _OBJC_CLASS_$_NSSortDescriptor
+ _OBJC_CLASS_$_NSString
+ _OBJC_CLASS_$_NSTextAttachment
+ _OBJC_CLASS_$_UIAccessibilityCustomAction
+ _OBJC_CLASS_$_UIAccessibilityLocationDescriptor
+ _OBJC_CLASS_$_UIAction
+ _OBJC_CLASS_$_UIBarButtonItemAccessibility__DocumentManager__UIKit
+ _OBJC_CLASS_$_UICollectionView
+ _OBJC_CLASS_$_UICollectionViewCell
+ _OBJC_CLASS_$_UICollectionViewListCell
+ _OBJC_CLASS_$_UIDocumentBrowserAction
+ _OBJC_CLASS_$_UIDocumentBrowserActionBarButtonAccessibility
+ _OBJC_CLASS_$_UILabel
+ _OBJC_CLASS_$_UIView
+ _OBJC_CLASS_$_UIViewController
+ _OBJC_CLASS_$___DOCCopyableLabelAccessibility_super
+ _OBJC_CLASS_$___DOCFilenameViewControllerAccessibility_super
+ _OBJC_CLASS_$___DOCItemCollectionCellAccessibility_super
+ _OBJC_CLASS_$___DOCItemCollectionGridCellAccessibility_super
+ _OBJC_CLASS_$___DOCItemCollectionListCellAccessibility_super
+ _OBJC_CLASS_$___DOCItemCollectionOutlineCellAccessibility_super
+ _OBJC_CLASS_$___DOCItemCollectionViewAccessibility_super
+ _OBJC_CLASS_$___DOCItemInfoOpenButtonAccessibility_super
+ _OBJC_CLASS_$___DOCItemRenameTextViewAccessibility_super
+ _OBJC_CLASS_$___DOCMetadataKeyValueRowAccessibility_super
+ _OBJC_CLASS_$___DOCPickerFilenameViewAccessibility_super
+ _OBJC_CLASS_$___DOCProgressIndicatorViewAccessibility_super
+ _OBJC_CLASS_$___DOCPromptHeaderViewAccessibility_super
+ _OBJC_CLASS_$___DOCSearchControllerAccessibility_super
+ _OBJC_CLASS_$___DOCSidebarHeaderCellAccessibility_super
+ _OBJC_CLASS_$___DOCSidebarItemCellAccessibility_super
+ _OBJC_CLASS_$___DOCSidebarViewControllerAccessibility_super
+ _OBJC_CLASS_$___UIBarButtonItemAccessibility__DocumentManager__UIKit_super
+ _OBJC_CLASS_$___UIDocumentBrowserActionBarButtonAccessibility_super
+ _OBJC_METACLASS_$_AXDocumentCustomAction
+ _OBJC_METACLASS_$_DOCCopyableLabelAccessibility
+ _OBJC_METACLASS_$_DOCFilenameViewControllerAccessibility
+ _OBJC_METACLASS_$_DOCItemCollectionCellAccessibility
+ _OBJC_METACLASS_$_DOCItemCollectionGridCellAccessibility
+ _OBJC_METACLASS_$_DOCItemCollectionListCellAccessibility
+ _OBJC_METACLASS_$_DOCItemCollectionOutlineCellAccessibility
+ _OBJC_METACLASS_$_DOCItemCollectionViewAccessibility
+ _OBJC_METACLASS_$_DOCItemInfoOpenButtonAccessibility
+ _OBJC_METACLASS_$_DOCItemRenameTextViewAccessibility
+ _OBJC_METACLASS_$_DOCMetadataKeyValueRowAccessibility
+ _OBJC_METACLASS_$_DOCPickerFilenameViewAccessibility
+ _OBJC_METACLASS_$_DOCProgressIndicatorViewAccessibility
+ _OBJC_METACLASS_$_DOCPromptHeaderViewAccessibility
+ _OBJC_METACLASS_$_DOCSearchControllerAccessibility
+ _OBJC_METACLASS_$_DOCSidebarHeaderCellAccessibility
+ _OBJC_METACLASS_$_DOCSidebarItemCellAccessibility
+ _OBJC_METACLASS_$_DOCSidebarViewControllerAccessibility
+ _OBJC_METACLASS_$_UIAccessibilityCustomAction
+ _OBJC_METACLASS_$_UIBarButtonItemAccessibility__DocumentManager__UIKit
+ _OBJC_METACLASS_$_UIDocumentBrowserActionBarButtonAccessibility
+ _OBJC_METACLASS_$___DOCCopyableLabelAccessibility_super
+ _OBJC_METACLASS_$___DOCFilenameViewControllerAccessibility_super
+ _OBJC_METACLASS_$___DOCItemCollectionCellAccessibility_super
+ _OBJC_METACLASS_$___DOCItemCollectionGridCellAccessibility_super
+ _OBJC_METACLASS_$___DOCItemCollectionListCellAccessibility_super
+ _OBJC_METACLASS_$___DOCItemCollectionOutlineCellAccessibility_super
+ _OBJC_METACLASS_$___DOCItemCollectionViewAccessibility_super
+ _OBJC_METACLASS_$___DOCItemInfoOpenButtonAccessibility_super
+ _OBJC_METACLASS_$___DOCItemRenameTextViewAccessibility_super
+ _OBJC_METACLASS_$___DOCMetadataKeyValueRowAccessibility_super
+ _OBJC_METACLASS_$___DOCPickerFilenameViewAccessibility_super
+ _OBJC_METACLASS_$___DOCProgressIndicatorViewAccessibility_super
+ _OBJC_METACLASS_$___DOCPromptHeaderViewAccessibility_super
+ _OBJC_METACLASS_$___DOCSearchControllerAccessibility_super
+ _OBJC_METACLASS_$___DOCSidebarHeaderCellAccessibility_super
+ _OBJC_METACLASS_$___DOCSidebarItemCellAccessibility_super
+ _OBJC_METACLASS_$___DOCSidebarViewControllerAccessibility_super
+ _OBJC_METACLASS_$___UIBarButtonItemAccessibility__DocumentManager__UIKit_super
+ _OBJC_METACLASS_$___UIDocumentBrowserActionBarButtonAccessibility_super
+ _UIAXFileTypeDescriptionForFileExtension
+ _UIAXStringForAllChildren
+ _UIAccessibilityLayoutChangedNotification
+ _UIAccessibilityPostNotification
+ _UIAccessibilityScreenChangedNotification
+ _UIAccessibilityTraitHeader
+ _UIAccessibilityTraitNotEnabled
+ _UIAccessibilityTraitUpdatesFrequently
+ __OBJC_$_CLASS_METHODS_DOCCopyableLabelAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCFilenameViewControllerAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCItemCollectionCellAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCItemCollectionGridCellAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCItemCollectionListCellAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCItemCollectionOutlineCellAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCItemCollectionViewAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCItemInfoOpenButtonAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCItemRenameTextViewAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCMetadataKeyValueRowAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCPickerFilenameViewAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCProgressIndicatorViewAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCPromptHeaderViewAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCSearchControllerAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCSidebarHeaderCellAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCSidebarItemCellAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_DOCSidebarViewControllerAccessibility(SafeCategory)
+ __OBJC_$_CLASS_METHODS_UIBarButtonItemAccessibility__DocumentManager__UIKit(SafeCategory)
+ __OBJC_$_CLASS_METHODS_UIDocumentBrowserActionBarButtonAccessibility(SafeCategory)
+ __OBJC_$_INSTANCE_METHODS_AXDocumentCustomAction
+ __OBJC_$_INSTANCE_METHODS_DOCCopyableLabelAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCFilenameViewControllerAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCItemCollectionCellAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCItemCollectionGridCellAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCItemCollectionListCellAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCItemCollectionOutlineCellAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCItemCollectionViewAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCItemInfoOpenButtonAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCItemRenameTextViewAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCMetadataKeyValueRowAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCPickerFilenameViewAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCProgressIndicatorViewAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCPromptHeaderViewAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCSearchControllerAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCSidebarHeaderCellAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCSidebarItemCellAccessibility
+ __OBJC_$_INSTANCE_METHODS_DOCSidebarViewControllerAccessibility
+ __OBJC_$_INSTANCE_METHODS_UIBarButtonItemAccessibility__DocumentManager__UIKit
+ __OBJC_$_INSTANCE_METHODS_UIDocumentBrowserActionBarButtonAccessibility
+ __OBJC_$_INSTANCE_VARIABLES_AXDocumentCustomAction
+ __OBJC_$_PROP_LIST_AXDocumentCustomAction
+ __OBJC_CLASS_RO_$_AXDocumentCustomAction
+ __OBJC_CLASS_RO_$_DOCCopyableLabelAccessibility
+ __OBJC_CLASS_RO_$_DOCFilenameViewControllerAccessibility
+ __OBJC_CLASS_RO_$_DOCItemCollectionCellAccessibility
+ __OBJC_CLASS_RO_$_DOCItemCollectionGridCellAccessibility
+ __OBJC_CLASS_RO_$_DOCItemCollectionListCellAccessibility
+ __OBJC_CLASS_RO_$_DOCItemCollectionOutlineCellAccessibility
+ __OBJC_CLASS_RO_$_DOCItemCollectionViewAccessibility
+ __OBJC_CLASS_RO_$_DOCItemInfoOpenButtonAccessibility
+ __OBJC_CLASS_RO_$_DOCItemRenameTextViewAccessibility
+ __OBJC_CLASS_RO_$_DOCMetadataKeyValueRowAccessibility
+ __OBJC_CLASS_RO_$_DOCPickerFilenameViewAccessibility
+ __OBJC_CLASS_RO_$_DOCProgressIndicatorViewAccessibility
+ __OBJC_CLASS_RO_$_DOCPromptHeaderViewAccessibility
+ __OBJC_CLASS_RO_$_DOCSearchControllerAccessibility
+ __OBJC_CLASS_RO_$_DOCSidebarHeaderCellAccessibility
+ __OBJC_CLASS_RO_$_DOCSidebarItemCellAccessibility
+ __OBJC_CLASS_RO_$_DOCSidebarViewControllerAccessibility
+ __OBJC_CLASS_RO_$_UIBarButtonItemAccessibility__DocumentManager__UIKit
+ __OBJC_CLASS_RO_$_UIDocumentBrowserActionBarButtonAccessibility
+ __OBJC_CLASS_RO_$___DOCCopyableLabelAccessibility_super
+ __OBJC_CLASS_RO_$___DOCFilenameViewControllerAccessibility_super
+ __OBJC_CLASS_RO_$___DOCItemCollectionCellAccessibility_super
+ __OBJC_CLASS_RO_$___DOCItemCollectionGridCellAccessibility_super
+ __OBJC_CLASS_RO_$___DOCItemCollectionListCellAccessibility_super
+ __OBJC_CLASS_RO_$___DOCItemCollectionOutlineCellAccessibility_super
+ __OBJC_CLASS_RO_$___DOCItemCollectionViewAccessibility_super
+ __OBJC_CLASS_RO_$___DOCItemInfoOpenButtonAccessibility_super
+ __OBJC_CLASS_RO_$___DOCItemRenameTextViewAccessibility_super
+ __OBJC_CLASS_RO_$___DOCMetadataKeyValueRowAccessibility_super
+ __OBJC_CLASS_RO_$___DOCPickerFilenameViewAccessibility_super
+ __OBJC_CLASS_RO_$___DOCProgressIndicatorViewAccessibility_super
+ __OBJC_CLASS_RO_$___DOCPromptHeaderViewAccessibility_super
+ __OBJC_CLASS_RO_$___DOCSearchControllerAccessibility_super
+ __OBJC_CLASS_RO_$___DOCSidebarHeaderCellAccessibility_super
+ __OBJC_CLASS_RO_$___DOCSidebarItemCellAccessibility_super
+ __OBJC_CLASS_RO_$___DOCSidebarViewControllerAccessibility_super
+ __OBJC_CLASS_RO_$___UIBarButtonItemAccessibility__DocumentManager__UIKit_super
+ __OBJC_CLASS_RO_$___UIDocumentBrowserActionBarButtonAccessibility_super
+ __OBJC_METACLASS_RO_$_AXDocumentCustomAction
+ __OBJC_METACLASS_RO_$_DOCCopyableLabelAccessibility
+ __OBJC_METACLASS_RO_$_DOCFilenameViewControllerAccessibility
+ __OBJC_METACLASS_RO_$_DOCItemCollectionCellAccessibility
+ __OBJC_METACLASS_RO_$_DOCItemCollectionGridCellAccessibility
+ __OBJC_METACLASS_RO_$_DOCItemCollectionListCellAccessibility
+ __OBJC_METACLASS_RO_$_DOCItemCollectionOutlineCellAccessibility
+ __OBJC_METACLASS_RO_$_DOCItemCollectionViewAccessibility
+ __OBJC_METACLASS_RO_$_DOCItemInfoOpenButtonAccessibility
+ __OBJC_METACLASS_RO_$_DOCItemRenameTextViewAccessibility
+ __OBJC_METACLASS_RO_$_DOCMetadataKeyValueRowAccessibility
+ __OBJC_METACLASS_RO_$_DOCPickerFilenameViewAccessibility
+ __OBJC_METACLASS_RO_$_DOCProgressIndicatorViewAccessibility
+ __OBJC_METACLASS_RO_$_DOCPromptHeaderViewAccessibility
+ __OBJC_METACLASS_RO_$_DOCSearchControllerAccessibility
+ __OBJC_METACLASS_RO_$_DOCSidebarHeaderCellAccessibility
+ __OBJC_METACLASS_RO_$_DOCSidebarItemCellAccessibility
+ __OBJC_METACLASS_RO_$_DOCSidebarViewControllerAccessibility
+ __OBJC_METACLASS_RO_$_UIBarButtonItemAccessibility__DocumentManager__UIKit
+ __OBJC_METACLASS_RO_$_UIDocumentBrowserActionBarButtonAccessibility
+ __OBJC_METACLASS_RO_$___DOCCopyableLabelAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCFilenameViewControllerAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCItemCollectionCellAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCItemCollectionGridCellAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCItemCollectionListCellAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCItemCollectionOutlineCellAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCItemCollectionViewAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCItemInfoOpenButtonAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCItemRenameTextViewAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCMetadataKeyValueRowAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCPickerFilenameViewAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCProgressIndicatorViewAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCPromptHeaderViewAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCSearchControllerAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCSidebarHeaderCellAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCSidebarItemCellAccessibility_super
+ __OBJC_METACLASS_RO_$___DOCSidebarViewControllerAccessibility_super
+ __OBJC_METACLASS_RO_$___UIBarButtonItemAccessibility__DocumentManager__UIKit_super
+ __OBJC_METACLASS_RO_$___UIDocumentBrowserActionBarButtonAccessibility_super
+ ___46-[DOCCopyableLabelAccessibility _axCopyDetail]_block_invoke
+ ___56-[DOCItemRenameTextViewAccessibility didMoveToSuperview]_block_invoke
+ ___60-[DOCItemCollectionGridCellAccessibility accessibilityLabel]_block_invoke
+ ___60-[DOCItemCollectionListCellAccessibility accessibilityLabel]_block_invoke
+ ___61-[DOCSidebarItemCellAccessibility accessibilityCustomActions]_block_invoke
+ ___63-[DOCSearchControllerAccessibility searchBarTextDidEndEditing:]_block_invoke
+ ___64-[DOCItemCollectionCellAccessibility accessibilityCustomActions]_block_invoke
+ ___64-[DOCItemCollectionCellAccessibility accessibilityCustomActions]_block_invoke_2
+ ___65-[DOCItemCollectionCellAccessibility _axCustomActionsFromUIMenu:]_block_invoke
+ ___65-[DOCItemCollectionCellAccessibility _axCustomActionsFromUIMenu:]_block_invoke_2
+ ___65-[DOCSidebarHeaderCellAccessibility accessibilityActivationPoint]_block_invoke
+ ___73-[DOCSidebarItemCellAccessibility _accessibilitySupplementaryFooterViews]_block_invoke
+ ___76-[DOCItemCollectionViewAccessibility _accessibilitySupplementaryFooterViews]_block_invoke
+ ___80-[DOCItemCollectionCellAccessibility _accessibilityItemCollectionViewController]_block_invoke
+ ___84-[DOCFilenameViewControllerAccessibility _accessibilityLoadAccessibilityInformation]_block_invoke
+ ___AXStringForVariables
+ ___Block_byref_object_copy_
+ ___Block_byref_object_dispose_
+ ___NSArray0__struct
+ ___UIAccessibilitySafeClass
+ ___block_descriptor_32_e11_B24?08Q16l
+ ___block_descriptor_32_e12_B24?08^B16l
+ ___block_descriptor_32_e15_B32?08Q16^B24l
+ ___block_descriptor_32_e8_B16?08l
+ ___block_descriptor_40_e8_32r_e27_v40?08{_NSRange=QQ}16^B32lr32l8
+ ___block_descriptor_40_e8_32s_e37_B16?0"UIAccessibilityCustomAction"8ls32l8
+ ___block_descriptor_40_e8_32s_e5_v8?0ls32l8
+ ___block_descriptor_40_e8_32w_e15_"NSString"8?0lw32l8
+ ___block_descriptor_40_e8_32w_e37_B16?0"UIAccessibilityCustomAction"8lw32l8
+ ___block_descriptor_48_e8_32s40r_e5_v8?0ls32l8r40l8
+ ___block_descriptor_48_e8_32s40s_e5_v8?0ls32l8s40l8
+ ___block_descriptor_56_e8_32s40s48r_e5_v8?0lr48l8s32l8s40l8
+ __block_literal_global.288
+ __block_literal_global.297
+ _accessibilityUIKitLocalizedString
+ _objc_alloc
+ _objc_msgSend$_accessibilityAncestorIsKindOf:
+ _objc_msgSend$_accessibilityFindSubviewDescendant:
+ _objc_msgSend$_accessibilityFindViewAncestor:startWithSelf:
+ _objc_msgSend$_accessibilityIndexPath
+ _objc_msgSend$_accessibilityIsFolder
+ _objc_msgSend$_accessibilityItemCollectionViewController
+ _objc_msgSend$_accessibilityShowContextMenuWithTargetPointValue:
+ _objc_msgSend$_accessibilityStringForLabelKeyValues:
+ _objc_msgSend$_accessibilitySubviewIsVisible:
+ _objc_msgSend$_accessibilityViewAncestorIsKindOf:
+ _objc_msgSend$_accessibilityViewController
+ _objc_msgSend$_accessibilityViewIsVisible
+ _objc_msgSend$_accessibilityViewIsVisibleIgnoringAXOverrides:stoppingBeforeContainer:
+ _objc_msgSend$_axAttrTitle
+ _objc_msgSend$_axBehavesAsLink
+ _objc_msgSend$_axCustomActionsFromUIMenu:
+ _objc_msgSend$_axHasCopyGesture
+ _objc_msgSend$_axIsClearButtonInstalled
+ _objc_msgSend$_axMarkupClearButton
+ _objc_msgSend$_axMenuButton
+ _objc_msgSend$_setAccessibilityLabelBlock:
+ _objc_msgSend$accessibilityActivate
+ _objc_msgSend$accessibilityActivationPoint
+ _objc_msgSend$accessibilityCustomActions
+ _objc_msgSend$accessibilityLabel
+ _objc_msgSend$addObject:
+ _objc_msgSend$addObjectsFromArray:
+ _objc_msgSend$array
+ _objc_msgSend$arrayWithObject:
+ _objc_msgSend$arrayWithObjects:count:
+ _objc_msgSend$attributedText
+ _objc_msgSend$axArrayByIgnoringNilElementsWithCount:
+ _objc_msgSend$axFilterObjectsUsingBlock:
+ _objc_msgSend$axSafelyAddObjectsFromArray:
+ _objc_msgSend$ax_removeObjectsFromArrayUsingBlock:
+ _objc_msgSend$bounds
+ _objc_msgSend$containsObject:
+ _objc_msgSend$containsString:
+ _objc_msgSend$contentView
+ _objc_msgSend$contextMenuForItemsAt:
+ _objc_msgSend$convertPoint:toView:
+ _objc_msgSend$convertPoint:toWindow:
+ _objc_msgSend$copyDetail
+ _objc_msgSend$count
+ _objc_msgSend$delegate
+ _objc_msgSend$didTapWithLabel:
+ _objc_msgSend$enumerateAttribute:inRange:options:usingBlock:
+ _objc_msgSend$filename
+ _objc_msgSend$folderType
+ _objc_msgSend$fp_appContainerBundleIdentifier
+ _objc_msgSend$hasActiveDrop
+ _objc_msgSend$initWithKey:ascending:
+ _objc_msgSend$initWithName:actionHandler:
+ _objc_msgSend$initWithName:point:inView:
+ _objc_msgSend$initWithName:target:selector:
+ _objc_msgSend$isCloudItem
+ _objc_msgSend$isDownloaded
+ _objc_msgSend$isEnabled
+ _objc_msgSend$isEqualToString:
+ _objc_msgSend$isFolder
+ _objc_msgSend$isHidden
+ _objc_msgSend$isSelected
+ _objc_msgSend$localizedScannerWithString:
+ _objc_msgSend$localizedStringWithFormat:
+ _objc_msgSend$localizedTitle
+ _objc_msgSend$menu
+ _objc_msgSend$objectForKeyedSubscript:
+ _objc_msgSend$pathExtension
+ _objc_msgSend$performWithSender:target:
+ _objc_msgSend$safeDoubleForKey:
+ _objc_msgSend$safeStringForKey:
+ _objc_msgSend$safeUIViewForKey:
+ _objc_msgSend$safeValueForKeyPath:
+ _objc_msgSend$scanInt:
+ _objc_msgSend$scrollViewWillBeginDragging:
+ _objc_msgSend$sendActionsForControlEvents:
+ _objc_msgSend$setAccessibilityIdentifier:
+ _objc_msgSend$setAction:
+ _objc_msgSend$setObject:forKeyedSubscript:
+ _objc_msgSend$sortedArrayUsingDescriptors:
+ _objc_msgSend$string
+ _objc_msgSend$stringWithFormat:
+ _objc_msgSend$subviews
+ _objc_msgSend$title
+ _objc_msgSend$updateTagButtonAccessibility:
+ _objc_msgSend$validateClass:conformsToProtocol:
+ _objc_msgSend$view
+ _objc_msgSend$window
+ _objc_opt_isKindOfClass
+ _objc_opt_new
+ _objc_opt_respondsToSelector
+ _objc_release_x1
+ _objc_release_x24
+ _objc_release_x25
+ _objc_release_x26
+ _objc_release_x28
+ _objc_release_x8
+ _objc_release_x9
+ _objc_retain_x19
+ _objc_retain_x22
+ _objc_retain_x23
+ _objc_retain_x8
+ _objc_storeStrong
- __block_literal_global.285
- __block_literal_global.294

```
