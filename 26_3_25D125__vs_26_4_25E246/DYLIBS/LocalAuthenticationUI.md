## LocalAuthenticationUI

> `/System/Library/PrivateFrameworks/LocalAuthenticationUI.framework/Versions/A/LocalAuthenticationUI`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0x1c1a4
-  __TEXT.__auth_stubs: 0x5f0
+2005.100.186.0.0
+  __TEXT.__text: 0x1c4d8
+  __TEXT.__auth_stubs: 0x5d0
   __TEXT.__objc_methlist: 0x1ff8
   __TEXT.__const: 0x998
-  __TEXT.__gcc_except_tab: 0xab0
-  __TEXT.__cstring: 0xfb3
-  __TEXT.__oslogstring: 0xe59
-  __TEXT.__dlopen_cstrs: 0xbf
-  __TEXT.__unwind_info: 0x940
+  __TEXT.__gcc_except_tab: 0xaac
+  __TEXT.__cstring: 0xf1b
+  __TEXT.__oslogstring: 0xe9e
+  __TEXT.__dlopen_cstrs: 0x4c
+  __TEXT.__unwind_info: 0x968
   __TEXT.__objc_classname: 0x3f2
-  __TEXT.__objc_methname: 0x5405
-  __TEXT.__objc_methtype: 0xeaf
+  __TEXT.__objc_methname: 0x542d
+  __TEXT.__objc_methtype: 0xecc
   __TEXT.__objc_stubs: 0x49c0
-  __DATA_CONST.__got: 0x378
-  __DATA_CONST.__const: 0xc8
+  __DATA_CONST.__got: 0x388
+  __DATA_CONST.__const: 0xb0
   __DATA_CONST.__objc_classlist: 0x68
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0xa0

   __DATA_CONST.__objc_selrefs: 0x18c8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x60
-  __AUTH_CONST.__auth_got: 0x310
+  __AUTH_CONST.__auth_got: 0x300
   __AUTH_CONST.__const: 0x9b0
   __AUTH_CONST.__cfstring: 0x7c0
-  __AUTH_CONST.__objc_const: 0x4470
+  __AUTH_CONST.__objc_const: 0x4450
   __AUTH_CONST.__objc_intobj: 0x348
   __AUTH.__objc_data: 0x410
   __DATA.__objc_ivar: 0x298
   __DATA.__data: 0x780
-  __DATA.__bss: 0xc0
+  __DATA.__bss: 0xb0
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1FB9DE1A-A5C8-3FBA-AE82-3E68C0B3F9E2
-  Functions: 705
-  Symbols:   2108
+  UUID: 194C599C-7DE2-349E-B350-4DEEEB9655AA
+  Functions: 707
+  Symbols:   2110
   CStrings:  0
 
Symbols:
+ -[LAUIAuthenticationSheetController filterUsersMeetingRequirements:]
+ -[LAUIAuthenticationSheetController setSmartCardAvailable:]
+ -[LAUIAuthenticationSheetController setWatchAvailable:]
+ GCC_except_table28
+ GCC_except_table34
+ GCC_except_table40
+ _LAAuthenticatorAnyOwner
+ _LACErrorCodeInternal
+ _OBJC_CLASS_$_NSMutableArray
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ __49-[LAUIAuthenticationSheetController _configureUI]_block_invoke.77
+ __50-[LAUIAuthenticationSheetController _startTouchID]_block_invoke.187
+ __50-[LAUIAuthenticationSheetController _startTouchID]_block_invoke.190
+ __60-[LAUIAuthenticationSheetController event:eventHints:reply:]_block_invoke.211
+ __60-[LAUIAuthenticationSheetController event:eventHints:reply:]_block_invoke.211.cold.1
+ __60-[LAUIAuthenticationSheetController event:eventHints:reply:]_block_invoke.216
+ __60-[LAUIAuthenticationSheetController event:eventHints:reply:]_block_invoke.219
+ __63-[LAUIAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.105
+ __63-[LAUIAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.105.cold.1
+ __63-[LAUIAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.105.cold.2
+ __63-[LAUIAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.109
+ __72-[LAUIAuthenticationSheetController didSubmitUnverifiedData:completion:]_block_invoke.197
+ __75-[LAUIAuthenticationSheetController _setupUserPasswordFieldWithCompletion:]_block_invoke.130
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__114__split_bufferIN17LAUI_CA_utilities38animation_completion_handler_containerERNS_9allocatorIS2_EEE17__destruct_at_endB9nqe210106EPS2_
+ __ZNSt3__119__allocator_destroyB9nqe210106INS_9allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEEENS_16reverse_iteratorIPS3_EES7_EEvRT_T0_T1_
+ __ZNSt3__119__allocator_destroyB9nqe210106INS_9allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEEEPS3_S5_EEvRT_T0_T1_
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEEEPS4_EEED2B9nqe210106Ev
+ __ZNSt3__134__uninitialized_allocator_relocateB9nqe210106INS_9allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEEEPS3_EEvRT_T0_S8_S8_
+ __ZNSt3__16vectorIN17LAUI_CA_utilities38animation_completion_handler_containerENS_9allocatorIS2_EEE16__destroy_vectorclB9nqe210106Ev
+ __ZNSt3__16vectorIN17LAUI_CA_utilities38animation_completion_handler_containerENS_9allocatorIS2_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIN17LAUI_CA_utilities38animation_completion_handler_containerENS_9allocatorIS2_EEE22__base_destruct_at_endB9nqe210106EPS2_
+ __ZNSt3__16vectorIU8__strongP12CAShapeLayerNS_9allocatorIS3_EEE16__destroy_vectorclB9nqe210106Ev
+ __ZNSt3__16vectorIU8__strongP12CAShapeLayerNS_9allocatorIS3_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIU8__strongU13block_pointerFvbENS_9allocatorIS3_EEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorIU8__strongU13block_pointerFvbENS_9allocatorIS3_EEE16__destroy_vectorclB9nqe210106Ev
+ __ZNSt3__16vectorIU8__strongU13block_pointerFvbENS_9allocatorIS3_EEE16__init_with_sizeB9nqe210106IPS3_S8_EEvT_T0_m
+ __ZNSt3__16vectorIU8__strongU13block_pointerFvbENS_9allocatorIS3_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__19allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEE17allocate_at_leastB9nqe210106Em
+ __ZNSt3__19allocatorIU8__strongP12CAShapeLayerE17allocate_at_leastB9nqe210106Em
+ __ZNSt3__19allocatorIU8__strongU13block_pointerFvbEE17allocate_at_leastB9nqe210106Em
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ __block_literal_global.175
+ _objc_msgSend$initWithState:availabilityHelper:contextProvider:
+ _objc_msgSend$unsignedIntValue
- -[LAUIAuthenticationSheetController isAdminRequired]
- -[LAUIAuthenticationSheetController setSmartCardActivated:]
- -[LAUIAuthenticationSheetController setWatchActivated:]
- GCC_except_table29
- GCC_except_table41
- SharedUtilsLibraryCore.frameworkLibrary
- __49-[LAUIAuthenticationSheetController _configureUI]_block_invoke.75
- __50-[LAUIAuthenticationSheetController _startTouchID]_block_invoke.186
- __50-[LAUIAuthenticationSheetController _startTouchID]_block_invoke.189
- __60-[LAUIAuthenticationSheetController event:eventHints:reply:]_block_invoke.210
- __60-[LAUIAuthenticationSheetController event:eventHints:reply:]_block_invoke.210.cold.1
- __60-[LAUIAuthenticationSheetController event:eventHints:reply:]_block_invoke.213
- __60-[LAUIAuthenticationSheetController event:eventHints:reply:]_block_invoke.218
- __63-[LAUIAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.103
- __63-[LAUIAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.103.cold.1
- __63-[LAUIAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.103.cold.2
- __63-[LAUIAuthenticationSheetController _beginSheetWithCompletion:]_block_invoke.107
- __72-[LAUIAuthenticationSheetController didSubmitUnverifiedData:completion:]_block_invoke.196
- __75-[LAUIAuthenticationSheetController _setupUserPasswordFieldWithCompletion:]_block_invoke.128
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__114__split_bufferIN17LAUI_CA_utilities38animation_completion_handler_containerERNS_9allocatorIS2_EEE17__destruct_at_endB8ne200100EPS2_
- __ZNSt3__119__allocator_destroyB8ne200100INS_9allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEEENS_16reverse_iteratorIPS3_EES7_EEvRT_T0_T1_
- __ZNSt3__119__allocator_destroyB8ne200100INS_9allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEEEPS3_S5_EEvRT_T0_T1_
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEEEPS4_EEED2B8ne200100Ev
- __ZNSt3__134__uninitialized_allocator_relocateB8ne200100INS_9allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEEEPS3_EEvRT_T0_S8_S8_
- __ZNSt3__16vectorIN17LAUI_CA_utilities38animation_completion_handler_containerENS_9allocatorIS2_EEE16__destroy_vectorclB8ne200100Ev
- __ZNSt3__16vectorIN17LAUI_CA_utilities38animation_completion_handler_containerENS_9allocatorIS2_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIN17LAUI_CA_utilities38animation_completion_handler_containerENS_9allocatorIS2_EEE22__base_destruct_at_endB8ne200100EPS2_
- __ZNSt3__16vectorIU8__strongP12CAShapeLayerNS_9allocatorIS3_EEE16__destroy_vectorclB8ne200100Ev
- __ZNSt3__16vectorIU8__strongP12CAShapeLayerNS_9allocatorIS3_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIU8__strongU13block_pointerFvbENS_9allocatorIS3_EEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorIU8__strongU13block_pointerFvbENS_9allocatorIS3_EEE16__destroy_vectorclB8ne200100Ev
- __ZNSt3__16vectorIU8__strongU13block_pointerFvbENS_9allocatorIS3_EEE16__init_with_sizeB8ne200100IPS3_S8_EEvT_T0_m
- __ZNSt3__16vectorIU8__strongU13block_pointerFvbENS_9allocatorIS3_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__19allocatorIN17LAUI_CA_utilities38animation_completion_handler_containerEE17allocate_at_leastB8ne200100Em
- __ZNSt3__19allocatorIU8__strongP12CAShapeLayerE17allocate_at_leastB8ne200100Em
- __ZNSt3__19allocatorIU8__strongU13block_pointerFvbEE17allocate_at_leastB8ne200100Em
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- ___SharedUtilsLibraryCore_block_invoke
- ___getLAErrorHelperClass_block_invoke
- __block_literal_global.180
- __getLAErrorHelperClass_block_invoke.cold.1
- _audit_stringSharedUtils
- _getLAErrorHelperClass
- _objc_getClass
- _objc_msgSend$internalErrorWithMessage:
- _objc_msgSend$setAvailability:
- _objc_retainAutoreleaseReturnValue
- getLAErrorHelperClass.softClass

```
