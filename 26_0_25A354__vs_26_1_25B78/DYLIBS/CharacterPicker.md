## CharacterPicker

> `/System/Library/PrivateFrameworks/CharacterPicker.framework/Versions/A/CharacterPicker`

```diff

-278.200.0.0.0
-  __TEXT.__text: 0x5c81c
-  __TEXT.__auth_stubs: 0x1170
-  __TEXT.__objc_methlist: 0x7114
-  __TEXT.__cstring: 0x34ad
-  __TEXT.__const: 0x6e1
-  __TEXT.__gcc_except_tab: 0x908
-  __TEXT.__oslogstring: 0x1180
+287.2.0.0.0
+  __TEXT.__text: 0x5d920
+  __TEXT.__auth_stubs: 0x1140
+  __TEXT.__objc_methlist: 0x7244
+  __TEXT.__cstring: 0x34ec
+  __TEXT.__const: 0x6d9
+  __TEXT.__gcc_except_tab: 0x81c
+  __TEXT.__oslogstring: 0x1320
   __TEXT.__ustring: 0x28
   __TEXT.__dlopen_cstrs: 0x34a
-  __TEXT.__unwind_info: 0x18b8
-  __TEXT.__objc_classname: 0xb8b
-  __TEXT.__objc_methname: 0x13487
-  __TEXT.__objc_methtype: 0x4543
-  __TEXT.__objc_stubs: 0xdec0
-  __DATA_CONST.__got: 0x790
-  __DATA_CONST.__const: 0x630
-  __DATA_CONST.__objc_classlist: 0x300
-  __DATA_CONST.__objc_catlist: 0x28
+  __TEXT.__unwind_info: 0x1918
+  __TEXT.__objc_classname: 0xbca
+  __TEXT.__objc_methname: 0x13690
+  __TEXT.__objc_methtype: 0x45db
+  __TEXT.__objc_stubs: 0xe160
+  __DATA_CONST.__got: 0x7b8
+  __DATA_CONST.__const: 0x658
+  __DATA_CONST.__objc_classlist: 0x310
+  __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xe0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4c50
+  __DATA_CONST.__objc_selrefs: 0x4d10
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x238
+  __DATA_CONST.__objc_superrefs: 0x250
   __DATA_CONST.__objc_arraydata: 0x438
-  __AUTH_CONST.__auth_got: 0x8d0
+  __AUTH_CONST.__auth_got: 0x8b8
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x1690
-  __AUTH_CONST.__cfstring: 0x3c00
-  __AUTH_CONST.__objc_const: 0xc9c8
+  __AUTH_CONST.__const: 0x16d0
+  __AUTH_CONST.__cfstring: 0x3c60
+  __AUTH_CONST.__objc_const: 0xcae8
   __AUTH_CONST.__objc_arrayobj: 0x258
   __AUTH_CONST.__objc_intobj: 0x120
   __AUTH_CONST.__objc_dictobj: 0x3e8
-  __AUTH.__objc_data: 0x1e00
-  __DATA.__objc_ivar: 0x798
+  __AUTH.__objc_data: 0x1ea0
+  __DATA.__objc_ivar: 0x790
   __DATA.__data: 0xb50
-  __DATA.__bss: 0x3f0
+  __DATA.__bss: 0x3e8
   __DATA_DIRTY.__bss: 0x80
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 28F0B852-3386-3444-9108-1462526D0B02
-  Functions: 2583
-  Symbols:   6833
+  UUID: 6886CAF2-32B9-3CB8-9E75-5F3AEBD1B837
+  Functions: 2614
+  Symbols:   6903
   CStrings:  0
 
Symbols:
+ +[CPKCalculatedGeometry _geometryForCombinedEmoji]
+ +[CPKCalculatedGeometry _geometryForCombinedEmoji].cold.1
+ +[CPKCalculatedGeometry _geometryForPlainEmoji]
+ +[CPKCalculatedGeometry _geometryForPlainEmoji].cold.1
+ +[CPKCapsuleHighlightLayer highlightSize]
+ +[CPKEmojiGraphics _defaultCombinedEmojiGraphics]
+ +[CPKEmojiGraphics _defaultCombinedEmojiGraphics].cold.1
+ +[CPKEmojiGraphics _defaultPlainEmojiGraphics]
+ +[CPKEmojiGraphics _defaultPlainEmojiGraphics].cold.1
+ +[CPKEmojiGraphics defaultEmojiGraphics]
+ +[CPKHorizontalPopupMenu menuForCharacter:fontSize:cellSize:]
+ +[NSBezierPath(CPKCapsuleHighlight) capsulePathWithRect:]
+ -[CPKCalculatedGeometry highlightRectForCellRect:]
+ -[CPKCapsuleHighlightLayer initWithHighlightType:viewBounds:]
+ -[CPKCapsuleHighlightLayer initWithSize:viewBounds:]
+ -[CPKCategoryButton isSelected]
+ -[CPKCategoryButton updateLayer]
+ -[CPKCategoryButton wantsLayer]
+ -[CPKCategoryButton wantsUpdateLayer]
+ -[CPKCellDrawingInfo needsDrawing]
+ -[CPKCellDrawingInfo setNeedsDrawing:]
+ -[CPKCharacterCellView accessibilityLabel]
+ -[CPKCharactersSectionStaticView _createCellDrawingInfosFromIndex:toIndex:]
+ -[CPKCharactersSectionStaticView _drawSelectionHighlight]
+ -[CPKCharactersSectionStaticView _setNeedsHighlightDisplayAtIndex:]
+ -[CPKDraggableView updateLayer]
+ -[CPKDraggableView wantsLayerUpdate]
+ -[CPKDraggableView wantsLayer]
+ -[CPKGenmojiListener didRequestDismissalForPresentedWindowNumber:]
+ -[CPKHorizontalPopupMenuButton contentSize]
+ -[CPKHorizontalPopupMenuButton dealloc]
+ -[CPKHorizontalPopupMenuButton determinate]
+ -[CPKHorizontalPopupMenuButton initWithFrame:]
+ -[CPKHorizontalPopupMenuButton parentView]
+ -[CPKHorizontalPopupMenuButton setContentSize:]
+ -[CPKHorizontalPopupMenuButton setDeterminate:]
+ -[CPKHorizontalPopupMenuButton setParentView:]
+ -[CPKHorizontalPopupMenuButton updateLayer]
+ -[CPKHorizontalPopupMenuButton wantsLayer]
+ -[CPKHorizontalPopupMenuButton wantsUpdateLayer]
+ -[CPKPopover closePresentedWindow]
+ -[CPKPopover notifyPresentedWindowToCancel]
+ -[CPKPopover notifyPresentedWindowToCancel].cold.1
+ -[CPKPopover popoverController]
+ -[CPKPopover presentedWindowNumber]
+ -[CPKPopover shouldCloseForMouseDownEventAtLocation:]
+ -[CPKPopover shouldCloseForMouseDownEventAtLocation:].cold.1
+ -[CPKPopoverController _lastPhasedInitialization].cold.1
+ -[CPKPopoverController addTitleAndBackButton]
+ -[CPKPopoverController didRequestDismissal:presentedWindowNumber:]
+ -[CPKPopoverController extendContentTopBy:]
+ -[CPKPopoverController isRemotelyPresentingWindow:]
+ -[CPKPopoverController popHeaderSubview:]
+ -[CPKPopoverController pushHeaderSubview:]
+ -[CPKPopoverController removeTitleAndBackButton]
+ -[CPKState presentedWindowNumber]
+ -[CPKState setPresentedWindowNumber:]
+ -[CPKWindow setWindowHeaderView:]
+ -[CPKWindow windowHeaderView]
+ -[CPKWindowHeaderView closeButton]
+ -[CPKWindowHeaderView connectTargetActionsToCPKWindow:]
+ -[CPKWindowHeaderView createCloseButton]
+ -[CPKWindowHeaderView dealloc]
+ -[CPKWindowHeaderView initWithFrame:]
+ -[CPKWindowHeaderView setCloseButton:]
+ -[CPKWindowHeaderView setShowCVButton:]
+ -[CPKWindowHeaderView showCVButton]
+ -[CPKWindowPrivateStorage setSmallWindowHeaderView:]
+ -[CPKWindowPrivateStorage smallWindowHeaderView]
+ -[NSWindow(GlassMaterialContextFixUp) cpk_glassMaterialContext]
+ -[RemoteGenerationViewService awakeFromRemoteView]
+ -[RemoteGenerationViewService didRequestDismissal:presentedWindowNumber:]
+ GCC_except_table108
+ GCC_except_table11
+ GCC_except_table41
+ GCC_except_table69
+ OBJC_IVAR_$_CPKCategoryButton.highlightLayer
+ OBJC_IVAR_$_CPKCellDrawingInfo._needsDrawing
+ OBJC_IVAR_$_CPKDraggableView._highlightLayer
+ OBJC_IVAR_$_CPKHorizontalPopupMenuButton._contentSize
+ OBJC_IVAR_$_CPKHorizontalPopupMenuButton._determinate
+ OBJC_IVAR_$_CPKHorizontalPopupMenuButton._highlightLayer
+ OBJC_IVAR_$_CPKHorizontalPopupMenuButton._parentView
+ OBJC_IVAR_$_CPKPopoverController._headerView
+ OBJC_IVAR_$_CPKPopoverController._titleView
+ OBJC_IVAR_$_CPKState._presentedWindowNumber
+ OBJC_IVAR_$_CPKWindow._windowHeaderView
+ OBJC_IVAR_$_CPKWindowHeaderView._closeButton
+ OBJC_IVAR_$_CPKWindowHeaderView._showCVButton
+ OBJC_IVAR_$_CPKWindowPrivateStorage._smallWindowHeaderView
+ _CPKCapsuleHighlightColor
+ _CPKCapsuleHighlightTypeSize
+ _CPKPopoverDidRequestGenmojiCancellation
+ _NSFontTextStyleHeadline
+ _NSFontWeightSemibold
+ _OBJC_CLASS_$_CALayer
+ _OBJC_CLASS_$_CPKCapsuleHighlightLayer
+ _OBJC_CLASS_$_CPKHeaderView
+ _OBJC_CLASS_$_CPKHorizontalPopupMenuButton
+ _OBJC_CLASS_$_CPKWindowHeaderView
+ _OBJC_CLASS_$_NSRemoteView
+ _OBJC_METACLASS_$_CALayer
+ _OBJC_METACLASS_$_CPKCapsuleHighlightLayer
+ _OBJC_METACLASS_$_CPKHeaderView
+ _OBJC_METACLASS_$_CPKHorizontalPopupMenuButton
+ _OBJC_METACLASS_$_CPKWindowHeaderView
+ _OUTLINED_FUNCTION_6
+ _WindowIsRelatedToPopover.cold.10
+ _WindowIsRelatedToPopover.cold.8
+ _WindowIsRelatedToPopover.cold.9
+ __30-[CPKPopover _popoverDidOpen:]_block_invoke.415
+ __40+[CPKDefaultDataSource setRecentString:]_block_invoke.cold.1
+ __48-[CPKPopover _insertSelectedCharacter:toTarget:]_block_invoke.396
+ __48-[CPKPopover _insertSelectedCharacter:toTarget:]_block_invoke.396.cold.1
+ __73-[RemoteGenerationViewService didRequestDismissal:presentedWindowNumber:]_block_invoke.cold.1
+ __OBJC_$_CATEGORY_CLASS_METHODS_NSBezierPath_$_CPKCapsuleHighlight
+ __OBJC_$_CATEGORY_NSBezierPath_$_CPKCapsuleHighlight
+ __OBJC_$_CLASS_METHODS_CPKCapsuleHighlightLayer
+ __OBJC_$_INSTANCE_METHODS_CPKCapsuleHighlightLayer
+ __OBJC_$_INSTANCE_METHODS_CPKHorizontalPopupMenuButton
+ __OBJC_$_INSTANCE_METHODS_CPKWindowHeaderView
+ __OBJC_$_INSTANCE_VARIABLES_CPKHorizontalPopupMenuButton
+ __OBJC_$_INSTANCE_VARIABLES_CPKWindowHeaderView
+ __OBJC_$_PROP_LIST_CPKHorizontalPopupMenuButton
+ __OBJC_$_PROP_LIST_CPKWindowHeaderView
+ __OBJC_CLASS_RO_$_CPKCapsuleHighlightLayer
+ __OBJC_CLASS_RO_$_CPKHeaderView
+ __OBJC_CLASS_RO_$_CPKHorizontalPopupMenuButton
+ __OBJC_CLASS_RO_$_CPKWindowHeaderView
+ __OBJC_METACLASS_RO_$_CPKCapsuleHighlightLayer
+ __OBJC_METACLASS_RO_$_CPKHeaderView
+ __OBJC_METACLASS_RO_$_CPKHorizontalPopupMenuButton
+ __OBJC_METACLASS_RO_$_CPKWindowHeaderView
+ ___40+[CPKDefaultDataSource setRecentString:]_block_invoke
+ ___46+[CPKEmojiGraphics _defaultPlainEmojiGraphics]_block_invoke
+ ___47+[CPKCalculatedGeometry _geometryForPlainEmoji]_block_invoke
+ ___49+[CPKEmojiGraphics _defaultCombinedEmojiGraphics]_block_invoke
+ ___50+[CPKCalculatedGeometry _geometryForCombinedEmoji]_block_invoke
+ ___73-[RemoteGenerationViewService didRequestDismissal:presentedWindowNumber:]_block_invoke
+ ___block_descriptor_40_e53_v24?0"NSError"8"<CPKGenerationUIRemoteProtocol>"16l
+ ___block_descriptor_56_e8_32o40o48o_e5_v8?0l
+ __block_literal_global.10
+ __block_literal_global.12
+ __block_literal_global.14
+ __block_literal_global.2
+ __block_literal_global.278
+ __block_literal_global.322
+ __block_literal_global.398
+ __block_literal_global.72
+ __block_literal_global.75
+ __block_literal_global.77
+ _defaultCombinedEmojiGraphics.macOSDefaultEmojiGraphicsCombined
+ _defaultCombinedEmojiGraphics.onceToken
+ _defaultPlainEmojiGraphics.macOSDefaultEmojiGraphics
+ _defaultPlainEmojiGraphics.onceToken
+ _geometryForCombinedEmoji._onceToken
+ _geometryForCombinedEmoji.geometry
+ _geometryForPlainEmoji._onceToken
+ _geometryForPlainEmoji.geometry
+ _kCACornerCurveContinuous
+ _objc_msgSend$_bezierPathWithRoundedRect:radius:continuousCorners:
+ _objc_msgSend$_createCellDrawingInfosFromIndex:toIndex:
+ _objc_msgSend$_defaultCombinedEmojiGraphics
+ _objc_msgSend$_defaultPlainEmojiGraphics
+ _objc_msgSend$_drawSelectionHighlight
+ _objc_msgSend$_geometryForCombinedEmoji
+ _objc_msgSend$_geometryForPlainEmoji
+ _objc_msgSend$_setNeedsHighlightDisplayAtIndex:
+ _objc_msgSend$addTitleAndBackButton
+ _objc_msgSend$auditToken
+ _objc_msgSend$bridge
+ _objc_msgSend$capsulePathWithRect:
+ _objc_msgSend$closeButton
+ _objc_msgSend$closePresentedWindow
+ _objc_msgSend$configurationWithPointSize:weight:scale:
+ _objc_msgSend$connectTargetActionsToCPKWindow:
+ _objc_msgSend$contentSize
+ _objc_msgSend$cpk_glassMaterialContext
+ _objc_msgSend$createCloseButton
+ _objc_msgSend$dateWithTimeIntervalSinceReferenceDate:
+ _objc_msgSend$defaultEmojiGraphics
+ _objc_msgSend$didRequestDismissal:presentedWindowNumber:
+ _objc_msgSend$didRequestDismissalForPresentedWindowNumber:
+ _objc_msgSend$didUseCharacter:completionHandler:
+ _objc_msgSend$extendContentTopBy:
+ _objc_msgSend$highlightRectForCellRect:
+ _objc_msgSend$imageWithSymbolConfiguration:
+ _objc_msgSend$initWithHighlightType:viewBounds:
+ _objc_msgSend$initWithSize:viewBounds:
+ _objc_msgSend$insertSublayer:below:
+ _objc_msgSend$isRemotelyPresentingWindow:
+ _objc_msgSend$isSelected
+ _objc_msgSend$labelColor
+ _objc_msgSend$masksToBounds
+ _objc_msgSend$menuForCharacter:fontSize:cellSize:
+ _objc_msgSend$needsDrawing
+ _objc_msgSend$notifyPresentedWindowToCancel
+ _objc_msgSend$now
+ _objc_msgSend$popHeaderSubview:
+ _objc_msgSend$popoverController
+ _objc_msgSend$preferredFontForTextStyle:options:
+ _objc_msgSend$presentedWindowNumber
+ _objc_msgSend$pushHeaderSubview:
+ _objc_msgSend$registerKey:defaultObject:owner:
+ _objc_msgSend$removeTitleAndBackButton
+ _objc_msgSend$separatorColor
+ _objc_msgSend$serviceAuditToken
+ _objc_msgSend$setBorderShape:
+ _objc_msgSend$setCornerCurve:
+ _objc_msgSend$setMasksToBounds:
+ _objc_msgSend$setNeedsDrawing:
+ _objc_msgSend$setPresentedWindowNumber:
+ _objc_msgSend$setSmallWindowHeaderView:
+ _objc_msgSend$sheetParent
+ _objc_msgSend$shouldCloseForMouseDownEventAtLocation:
+ _objc_msgSend$smallWindowHeaderView
+ _objc_msgSend$timeIntervalSinceDate:
+ _objc_msgSend$unemphasizedSelectedTextBackgroundColor
+ _objc_msgSend$windowHeaderView
+ accessibilityActionNames._SupportedActions.235
+ accessibilityAttributeNames._SupportedAttributes.229
+ geometryForImageGlyphs.geometry
+ geometryForSymbols.geometry
- +[CPKCalculatedGeometry geometryForEmojiWithCombinedSetting:]
- +[CPKCalculatedGeometry geometryForEmojiWithCombinedSetting:].cold.1
- +[CPKCalculatedGeometry geometryForEmojiWithCombinedSetting:].cold.2
- +[CPKEmojiGraphics macOSDefaultEmojiGraphicsWithCombinedSetting:]
- +[CPKEmojiGraphics macOSDefaultEmojiGraphicsWithCombinedSetting:].cold.1
- +[CPKEmojiGraphics macOSDefaultEmojiGraphicsWithCombinedSetting:].cold.2
- +[CPKEmojiGraphics macOSDefaultEmojiGraphics]
- +[CPKHorizontalPopupMenu menuForCharacter:fontSize:cellSize:drawingBlock:]
- -[CPKCalculatedGeometry setDrawCellSize:]
- -[CPKCellDrawingInfo drawIt]
- -[CPKCellDrawingInfo setDrawIt:]
- -[CPKCharactersSectionView highlightedByMouse]
- -[CPKCharactersSectionView setHighlightedByMouse:]
- -[CPKDraggableView drawRect:]
- -[CPKDraggableView highlightFrame]
- -[CPKGenmojiButtonCell bezelStyle]
- -[CPKHorizontalPopupMenu drawingBlock]
- -[CPKHorizontalPopupMenu setDrawingBlock:]
- -[CPKHorizontalPopupMenuCell contentSize]
- -[CPKHorizontalPopupMenuCell continueTracking:at:inView:]
- -[CPKHorizontalPopupMenuCell dealloc]
- -[CPKHorizontalPopupMenuCell determinate]
- -[CPKHorizontalPopupMenuCell drawWithFrame:inView:]
- -[CPKHorizontalPopupMenuCell init]
- -[CPKHorizontalPopupMenuCell parentView]
- -[CPKHorizontalPopupMenuCell setContentSize:]
- -[CPKHorizontalPopupMenuCell setDeterminate:]
- -[CPKHorizontalPopupMenuCell setParentView:]
- -[CPKHorizontalPopupMenuCell startTrackingAt:inView:]
- -[CPKInlineAttachmentView didCloseMenu:withEvent:]
- -[CPKInlineAttachmentView willOpenMenu:withEvent:]
- -[CPKPopoverController contextMenuDisplayDidUpdate:]
- -[CPKPrivateStorage setTempRetainer:]
- -[CPKPrivateStorage tempRetainer]
- -[CPKState isShowingContextMenu]
- -[CPKState setIsShowingContextMenu:]
- -[CPKStickersDataSource deadlockTimer]
- -[CPKStickersDataSource setDeadlockTimer:]
- -[CPKWindow setShowCVButton:]
- -[CPKWindow showCVButton]
- -[CPKWindowPrivateStorage setSmallViewCharacterViewerButton:]
- -[CPKWindowPrivateStorage setSmallViewCloseButton:]
- -[CPKWindowPrivateStorage setSmallViewTitleField:]
- -[CPKWindowPrivateStorage smallViewCharacterViewerButton]
- -[CPKWindowPrivateStorage smallViewCloseButton]
- -[CPKWindowPrivateStorage smallViewTitleField]
- -[NSWindow(GlassMaterialContextFixUp) fixUpGlassMaterialContext]
- GCC_except_table103
- GCC_except_table45
- GCC_except_table65
- OBJC_IVAR_$_CPKCalculatedGeometry._drawCellSize
- OBJC_IVAR_$_CPKCellDrawingInfo._drawIt
- OBJC_IVAR_$_CPKCharactersSectionView._highlightedByMouse
- OBJC_IVAR_$_CPKHorizontalPopupMenu._drawingBlock
- OBJC_IVAR_$_CPKHorizontalPopupMenuCell._contentSize
- OBJC_IVAR_$_CPKHorizontalPopupMenuCell._determinate
- OBJC_IVAR_$_CPKHorizontalPopupMenuCell._parentView
- OBJC_IVAR_$_CPKPopoverController._backButton
- OBJC_IVAR_$_CPKPopoverController._titleLabel
- OBJC_IVAR_$_CPKPrivateStorage._tempRetainer
- OBJC_IVAR_$_CPKState._isShowingContextMenu
- OBJC_IVAR_$_CPKStickersDataSource._deadlockTimer
- OBJC_IVAR_$_CPKWindow._showCVButton
- OBJC_IVAR_$_CPKWindowPrivateStorage._smallViewCharacterViewerButton
- OBJC_IVAR_$_CPKWindowPrivateStorage._smallViewCloseButton
- OBJC_IVAR_$_CPKWindowPrivateStorage._smallViewTitleField
- _ITKCenterOfRect
- _OBJC_CLASS_$_CPKGenmojiButtonCell
- _OBJC_CLASS_$_CPKHorizontalPopupMenuCell
- _OBJC_METACLASS_$_CPKGenmojiButtonCell
- _OBJC_METACLASS_$_CPKHorizontalPopupMenuCell
- _ObserveEvent.cold.3
- __30-[CPKPopover _popoverDidOpen:]_block_invoke.412
- __38-[CPKStickersDataSource numberOfItems]_block_invoke.132
- __38-[CPKStickersDataSource numberOfItems]_block_invoke.cold.1
- __OBJC_$_INSTANCE_METHODS_CPKGenmojiButtonCell
- __OBJC_$_INSTANCE_METHODS_CPKHorizontalPopupMenuCell
- __OBJC_$_INSTANCE_VARIABLES_CPKHorizontalPopupMenuCell
- __OBJC_$_PROP_LIST_CPKHorizontalPopupMenuCell
- __OBJC_CLASS_RO_$_CPKGenmojiButtonCell
- __OBJC_CLASS_RO_$_CPKHorizontalPopupMenuCell
- __OBJC_METACLASS_RO_$_CPKGenmojiButtonCell
- __OBJC_METACLASS_RO_$_CPKHorizontalPopupMenuCell
- ___38-[CPKStickersDataSource numberOfItems]_block_invoke
- ___61+[CPKCalculatedGeometry geometryForEmojiWithCombinedSetting:]_block_invoke
- ___61+[CPKCalculatedGeometry geometryForEmojiWithCombinedSetting:]_block_invoke_2
- ___65+[CPKEmojiGraphics macOSDefaultEmojiGraphicsWithCombinedSetting:]_block_invoke
- ___65+[CPKEmojiGraphics macOSDefaultEmojiGraphicsWithCombinedSetting:]_block_invoke_2
- ___69-[CPKCharactersSectionView showSkinToneVariantsPopupAtIndex:byMouse:]_block_invoke
- ___block_descriptor_48_e8_32s40s_e52_v48?0"NSString"8{CGRect={CGPoint=dd}{CGSize=dd}}16l
- __block_literal_global.11
- __block_literal_global.13
- __block_literal_global.15
- __block_literal_global.276
- __block_literal_global.3
- __block_literal_global.318
- __block_literal_global.65
- __block_literal_global.67
- _kCPKSearchViewPadding
- _loadRecentsAndFavoritesForDataSource:recentsOnly:asDictionaryNotAsEntity:callAsync:usingBlock:._FirstLoading
- _objc_autoreleasePoolPop
- _objc_autoreleasePoolPush
- _objc_msgSend$alternateImage
- _objc_msgSend$attachedSheet
- _objc_msgSend$configurationWithScale:
- _objc_msgSend$deadlockTimer
- _objc_msgSend$drawIt
- _objc_msgSend$drawingBlock
- _objc_msgSend$fixUpGlassMaterialContext
- _objc_msgSend$geometryForEmojiWithCombinedSetting:
- _objc_msgSend$highlightFrame
- _objc_msgSend$highlightGap
- _objc_msgSend$isShowingContextMenu
- _objc_msgSend$macOSDefaultEmojiGraphics
- _objc_msgSend$macOSDefaultEmojiGraphicsWithCombinedSetting:
- _objc_msgSend$menuForCharacter:fontSize:cellSize:drawingBlock:
- _objc_msgSend$mouseDragged:
- _objc_msgSend$parentMenu
- _objc_msgSend$quaternaryLabelColor
- _objc_msgSend$selectedTextBackgroundColor
- _objc_msgSend$setCell:
- _objc_msgSend$setDeadlockTimer:
- _objc_msgSend$setDrawCellSize:
- _objc_msgSend$setDrawIt:
- _objc_msgSend$setDrawingBlock:
- _objc_msgSend$setHighlightedByMouse:
- _objc_msgSend$setIsShowingContextMenu:
- _objc_msgSend$setShowCVButton:
- _objc_msgSend$setSmallViewCharacterViewerButton:
- _objc_msgSend$setSmallViewCloseButton:
- _objc_msgSend$setSmallViewTitleField:
- _objc_msgSend$setStroke
- _objc_msgSend$setSymbolConfiguration:
- _objc_msgSend$setTempRetainer:
- _objc_msgSend$skintonePopupOpened
- _objc_msgSend$smallViewCharacterViewerButton
- _objc_msgSend$smallViewCloseButton
- _objc_msgSend$smallViewTitleField
- _objc_msgSend$tempRetainer
- _objc_msgSend$titleBarFontOfSize:
- accessibilityActionNames._SupportedActions.231
- accessibilityAttributeNames._SupportedAttributes.225
- geometryForEmojiWithCombinedSetting:.__geometryForEmoji
- geometryForEmojiWithCombinedSetting:.__geometryForEmojiCombined
- geometryForEmojiWithCombinedSetting:._onceToken
- geometryForEmojiWithCombinedSetting:._onceToken.9
- geometryForImageGlyphs.__geometryForImageGlyphs
- geometryForSymbols.__geometryForSymbols
- macOSDefaultEmojiGraphicsWithCombinedSetting:.__macOSDefaultEmojiGraphics
- macOSDefaultEmojiGraphicsWithCombinedSetting:.__macOSDefaultEmojiGraphicsCombined
- macOSDefaultEmojiGraphicsWithCombinedSetting:._onceToken
- macOSDefaultEmojiGraphicsWithCombinedSetting:._onceToken.1

```
