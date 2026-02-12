## Translation

> `/System/Library/Frameworks/Translation.framework/Versions/A/Translation`

```diff

-350.0.0.0.0
-  __TEXT.__text: 0x545dc
+355.3.0.0.0
+  __TEXT.__text: 0x55d08
   __TEXT.__auth_stubs: 0xec0
-  __TEXT.__objc_methlist: 0x52c0
-  __TEXT.__const: 0x94c
-  __TEXT.__cstring: 0x2f0e
-  __TEXT.__oslogstring: 0x48e6
-  __TEXT.__gcc_except_tab: 0xb1c
-  __TEXT.__ustring: 0x14
+  __TEXT.__objc_methlist: 0x53d8
+  __TEXT.__const: 0xa78
+  __TEXT.__cstring: 0x2f9e
+  __TEXT.__oslogstring: 0x4aa6
+  __TEXT.__gcc_except_tab: 0xb5c
+  __TEXT.__ustring: 0x90
   __TEXT.__constg_swiftt: 0x26c
   __TEXT.__swift5_typeref: 0x3f9
   __TEXT.__swift5_reflstr: 0x242

   __TEXT.__swift5_capture: 0x174
   __TEXT.__swift_as_entry: 0x44
   __TEXT.__swift_as_ret: 0x48
-  __TEXT.__unwind_info: 0x1890
+  __TEXT.__unwind_info: 0x18d8
   __TEXT.__eh_frame: 0x780
-  __TEXT.__objc_classname: 0xafe
-  __TEXT.__objc_methname: 0xaed1
-  __TEXT.__objc_methtype: 0x1c1a
-  __TEXT.__objc_stubs: 0x6340
+  __TEXT.__objc_classname: 0xb36
+  __TEXT.__objc_methname: 0xb2a6
+  __TEXT.__objc_methtype: 0x1c3a
+  __TEXT.__objc_stubs: 0x6560
   __DATA_CONST.__got: 0x500
-  __DATA_CONST.__const: 0x5e8
-  __DATA_CONST.__objc_classlist: 0x2b8
+  __DATA_CONST.__const: 0x5f0
+  __DATA_CONST.__objc_classlist: 0x2c8
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2428
+  __DATA_CONST.__objc_selrefs: 0x24c8
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x258
-  __DATA_CONST.__objc_arraydata: 0x78
+  __DATA_CONST.__objc_superrefs: 0x268
+  __DATA_CONST.__objc_arraydata: 0xf0
   __AUTH_CONST.__auth_got: 0x770
   __AUTH_CONST.__auth_ptr: 0x288
-  __AUTH_CONST.__const: 0x26c8
-  __AUTH_CONST.__cfstring: 0x3240
-  __AUTH_CONST.__objc_const: 0xa730
-  __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH_CONST.__objc_intobj: 0x78
+  __AUTH_CONST.__const: 0x2788
+  __AUTH_CONST.__cfstring: 0x34c0
+  __AUTH_CONST.__objc_const: 0xaa40
+  __AUTH_CONST.__objc_arrayobj: 0x90
+  __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x1128
+  __AUTH.__objc_data: 0x11c8
   __AUTH.__data: 0x458
-  __DATA.__objc_ivar: 0x7b8
+  __DATA.__objc_ivar: 0x7e0
   __DATA.__data: 0xa30
-  __DATA.__bss: 0xa10
+  __DATA.__bss: 0xa00
   __DATA.__common: 0x48
   __DATA_DIRTY.__objc_data: 0x9d8
   __DATA_DIRTY.__data: 0x28
-  __DATA_DIRTY.__bss: 0x78
+  __DATA_DIRTY.__bss: 0x88
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/NaturalLanguage.framework/Versions/A/NaturalLanguage
   - /System/Library/Frameworks/Speech.framework/Versions/A/Speech
+  - /System/Library/PrivateFrameworks/EmojiFoundation.framework/Versions/A/EmojiFoundation
   - /System/Library/PrivateFrameworks/ToolKit.framework/Versions/A/ToolKit
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: BFC0C6FA-C468-3566-823B-415BA09A2740
-  Functions: 2521
-  Symbols:   5045
+  UUID: 4BC452B4-A252-37F0-ACEC-D121A0C30888
+  Functions: 2551
+  Symbols:   5126
   CStrings:  0
 
Symbols:
+ +[_LTCombinedTranslationResult _translatedTextWithAttributesForResult:].cold.3
+ +[_LTGenmojiReplacementManager rareEmojiPlaceholderCandidates]
+ +[_LTLanguageStatusObservation describeObservations:]
+ -[NSAttributedString(TranslationAdditions) lt_containsSubstringWithAttribute:]
+ -[_LTGenmojiReplacementInfo .cxx_destruct]
+ -[_LTGenmojiReplacementInfo initWithOriginalRange:replacementRange:requestID:originalSubstring:placeholderString:]
+ -[_LTGenmojiReplacementInfo originalRange]
+ -[_LTGenmojiReplacementInfo originalSubstring]
+ -[_LTGenmojiReplacementInfo placeholderString]
+ -[_LTGenmojiReplacementInfo replacementRange]
+ -[_LTGenmojiReplacementInfo requestUniqueID]
+ -[_LTGenmojiReplacementInfo setSourceAttributes:]
+ -[_LTGenmojiReplacementInfo sourceAttributes]
+ -[_LTGenmojiReplacementManager .cxx_destruct]
+ -[_LTGenmojiReplacementManager addReplacementInfo:]
+ -[_LTGenmojiReplacementManager init]
+ -[_LTGenmojiReplacementManager replacementInfoForRequestID:]
+ -[_LTTextTranslationRequest _replaceAdaptiveImageGlyphsIfNeededForText:requestUniqueID:]
+ -[_LTTextTranslationRequest _replaceAdaptiveImageGlyphsIfNeededForText:requestUniqueID:].cold.1
+ -[_LTTextTranslationRequest _replaceAdaptiveImageGlyphsIfNeededForText:requestUniqueID:].cold.2
+ -[_LTTextTranslationRequest preserveGenmoji]
+ -[_LTTextTranslationRequest setPreserveGenmoji:]
+ -[_LTTranslationResult replacementInfos]
+ -[_LTTranslationResult setReplacementInfos:]
+ GCC_except_table138
+ GCC_except_table66
+ GCC_except_table70
+ GCC_except_table75
+ OBJC_IVAR_$__LTGenmojiReplacementInfo._originalRange
+ OBJC_IVAR_$__LTGenmojiReplacementInfo._originalSubstring
+ OBJC_IVAR_$__LTGenmojiReplacementInfo._placeholderString
+ OBJC_IVAR_$__LTGenmojiReplacementInfo._replacementRange
+ OBJC_IVAR_$__LTGenmojiReplacementInfo._requestUniqueID
+ OBJC_IVAR_$__LTGenmojiReplacementInfo._sourceAttributes
+ OBJC_IVAR_$__LTGenmojiReplacementManager._infoMap
+ OBJC_IVAR_$__LTTextTranslationRequest._genmojiReplacementManager
+ OBJC_IVAR_$__LTTextTranslationRequest._preserveGenmoji
+ OBJC_IVAR_$__LTTranslationResult._replacementInfos
+ _OBJC_CLASS_$__LTGenmojiReplacementInfo
+ _OBJC_CLASS_$__LTGenmojiReplacementManager
+ _OBJC_METACLASS_$__LTGenmojiReplacementInfo
+ _OBJC_METACLASS_$__LTGenmojiReplacementManager
+ __88-[_LTTextTranslationRequest _replaceAdaptiveImageGlyphsIfNeededForText:requestUniqueID:]_block_invoke.231
+ __88-[_LTTextTranslationRequest _replaceAdaptiveImageGlyphsIfNeededForText:requestUniqueID:]_block_invoke.231.cold.1
+ __93-[_LTLanguageStatusMulticaster _startWithConnectionIdentifier:taskHint:useDedicatedMachPort:]_block_invoke.29
+ __94-[_LTLanguageStatusMulticaster _cancelWithConnectionIdentifier:taskHint:useDedicatedMachPort:]_block_invoke.35
+ __LTTranslationAdaptiveImageAttributeKey
+ __OBJC_$_CLASS_METHODS__LTGenmojiReplacementManager
+ __OBJC_$_CLASS_PROP_LIST__LTGenmojiReplacementManager
+ __OBJC_$_INSTANCE_METHODS__LTGenmojiReplacementInfo
+ __OBJC_$_INSTANCE_METHODS__LTGenmojiReplacementManager
+ __OBJC_$_INSTANCE_VARIABLES__LTGenmojiReplacementInfo
+ __OBJC_$_INSTANCE_VARIABLES__LTGenmojiReplacementManager
+ __OBJC_$_PROP_LIST__LTGenmojiReplacementInfo
+ __OBJC_CLASS_RO_$__LTGenmojiReplacementInfo
+ __OBJC_CLASS_RO_$__LTGenmojiReplacementManager
+ __OBJC_METACLASS_RO_$__LTGenmojiReplacementInfo
+ __OBJC_METACLASS_RO_$__LTGenmojiReplacementManager
+ ___53+[_LTLanguageStatusObservation describeObservations:]_block_invoke
+ ___78-[NSAttributedString(TranslationAdditions) lt_containsSubstringWithAttribute:]_block_invoke
+ ___88-[_LTTextTranslationRequest _replaceAdaptiveImageGlyphsIfNeededForText:requestUniqueID:]_block_invoke
+ ___block_descriptor_40_e8_32r_e27_v40?08{_NSRange=QQ}16^B32l
+ ___block_descriptor_40_e8_32s_e42_v40?0"EMFEmojiToken"8{_NSRange=QQ}16^B32l
+ ___block_descriptor_40_e8_32s_e48_"NSString"16?0"_LTLanguageStatusObservation"8l
+ ___block_descriptor_72_e8_32s40s48s56s64r_e27_v40?08{_NSRange=QQ}16^B32l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$_enumerateEmojiTokensInRange:block:
+ _objc_msgSend$_replaceAdaptiveImageGlyphsIfNeededForText:requestUniqueID:
+ _objc_msgSend$addReplacementInfo:
+ _objc_msgSend$attributesAtIndex:effectiveRange:
+ _objc_msgSend$describeObservations:
+ _objc_msgSend$enumerateAttribute:inRange:options:usingBlock:
+ _objc_msgSend$initWithOriginalRange:replacementRange:requestID:originalSubstring:placeholderString:
+ _objc_msgSend$lt_containsSubstringWithAttribute:
+ _objc_msgSend$numberWithInteger:
+ _objc_msgSend$originalSubstring
+ _objc_msgSend$placeholderString
+ _objc_msgSend$preserveGenmoji
+ _objc_msgSend$rareEmojiPlaceholderCandidates
+ _objc_msgSend$replacementInfoForRequestID:
+ _objc_msgSend$replacementInfos
+ _objc_msgSend$requestUniqueID
+ _objc_msgSend$setReplacementInfos:
- GCC_except_table131
- GCC_except_table58
- GCC_except_table64
- GCC_except_table69
- __93-[_LTLanguageStatusMulticaster _startWithConnectionIdentifier:taskHint:useDedicatedMachPort:]_block_invoke.28
- __94-[_LTLanguageStatusMulticaster _cancelWithConnectionIdentifier:taskHint:useDedicatedMachPort:]_block_invoke.34
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.33

```
