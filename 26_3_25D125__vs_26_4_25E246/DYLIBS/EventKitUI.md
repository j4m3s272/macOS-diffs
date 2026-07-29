## EventKitUI

> `/System/iOSSupport/System/Library/Frameworks/EventKitUI.framework/Versions/A/EventKitUI`

```diff

-1529.2.3.0.0
-  __TEXT.__text: 0x1d2bb4
-  __TEXT.__auth_stubs: 0x2240
-  __TEXT.__objc_methlist: 0x1ed4c
-  __TEXT.__const: 0x2874
-  __TEXT.__cstring: 0xd4e1
-  __TEXT.__oslogstring: 0x759d
-  __TEXT.__gcc_except_tab: 0x42b0
+1529.4.12.0.0
+  __TEXT.__text: 0x1e9280
+  __TEXT.__auth_stubs: 0x2320
+  __TEXT.__objc_methlist: 0x1ee5c
+  __TEXT.__const: 0x2844
+  __TEXT.__cstring: 0xc336
+  __TEXT.__oslogstring: 0x760d
+  __TEXT.__gcc_except_tab: 0x3e14
   __TEXT.__ustring: 0x862
   __TEXT.__dlopen_cstrs: 0x226
-  __TEXT.__constg_swiftt: 0x1870
-  __TEXT.__swift5_typeref: 0xd4e
+  __TEXT.__constg_swiftt: 0x18f4
+  __TEXT.__swift5_typeref: 0xde0
   __TEXT.__swift5_fieldmd: 0xc58
   __TEXT.__swift5_types: 0xf8
-  __TEXT.__swift5_capture: 0x4a8
+  __TEXT.__swift5_capture: 0x4b8
   __TEXT.__swift5_reflstr: 0x145d
   __TEXT.__swift5_assocty: 0x248
   __TEXT.__swift5_builtin: 0xf0
-  __TEXT.__swift5_proto: 0xe4
+  __TEXT.__swift5_proto: 0xe8
   __TEXT.__swift_as_entry: 0x10
   __TEXT.__swift_as_ret: 0x10
-  __TEXT.__unwind_info: 0x7518
-  __TEXT.__eh_frame: 0x5d0
-  __TEXT.__objc_classname: 0x4170
-  __TEXT.__objc_methname: 0x44824
-  __TEXT.__objc_methtype: 0xbe78
-  __TEXT.__objc_stubs: 0x30fa0
-  __DATA_CONST.__got: 0x1840
-  __DATA_CONST.__const: 0x4588
-  __DATA_CONST.__objc_classlist: 0xc48
+  __TEXT.__unwind_info: 0x7db8
+  __TEXT.__eh_frame: 0x5e4
+  __TEXT.__objc_classname: 0x46ca
+  __TEXT.__objc_methname: 0x4571b
+  __TEXT.__objc_methtype: 0xc02b
+  __TEXT.__objc_stubs: 0x316a0
+  __DATA_CONST.__got: 0x1858
+  __DATA_CONST.__const: 0x4590
+  __DATA_CONST.__objc_classlist: 0xc50
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x5f8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf280
+  __DATA_CONST.__objc_selrefs: 0xf2b0
   __DATA_CONST.__objc_protorefs: 0xd8
   __DATA_CONST.__objc_superrefs: 0x8a8
   __DATA_CONST.__objc_arraydata: 0x1b8
-  __AUTH_CONST.__auth_got: 0x1130
-  __AUTH_CONST.__auth_ptr: 0x300
+  __AUTH_CONST.__auth_got: 0x11a0
+  __AUTH_CONST.__auth_ptr: 0x308
   __AUTH_CONST.__const: 0x27a8
-  __AUTH_CONST.__cfstring: 0xac60
-  __AUTH_CONST.__objc_const: 0x30150
+  __AUTH_CONST.__cfstring: 0xaca0
+  __AUTH_CONST.__objc_const: 0x30300
   __AUTH_CONST.__objc_arrayobj: 0x1e0
   __AUTH_CONST.__objc_intobj: 0x480
   __AUTH_CONST.__objc_doubleobj: 0x70
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_floatobj: 0x10
-  __AUTH.__objc_data: 0x7af8
-  __AUTH.__data: 0xbc8
-  __DATA.__objc_ivar: 0x251c
-  __DATA.__data: 0x4980
-  __DATA.__bss: 0x15f0
+  __AUTH.__objc_data: 0x7b48
+  __AUTH.__data: 0xbc0
+  __DATA.__objc_ivar: 0x2530
+  __DATA.__data: 0x49b8
+  __DATA.__bss: 0x1698
   __DATA.__common: 0x218
   __DATA_DIRTY.__objc_data: 0x13b0
   __DATA_DIRTY.__bss: 0x20

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: BA036BC3-0962-3E5C-B381-A615EEAA9A3D
-  Functions: 11700
-  Symbols:   24698
+  UUID: CF4E89D1-28BF-38E9-A8C5-9B718BCFAD57
+  Functions: 11737
+  Symbols:   24822
   CStrings:  0
 
Symbols:
+ +[EKEventURLRichDetailItem _shouldBeVisibleWithEvent:normalizedURL:]
+ +[EKEventURLRichDetailItem titleForCell]
+ +[EKEventURLRichDetailItem titleForExtendedViewController]
+ +[EKEventURLTextDetailItem _SGSuggestionsServiceClass]
+ +[EKEventURLTextDetailItem titleForCell]
+ +[EKEventURLTextDetailItem titleForExtendedViewController]
+ -[EKEventDetailConferenceCell _normalizedEventURL]
+ -[EKEventDetailConferenceCell cachedNormalizedEventURL]
+ -[EKEventDetailConferenceCell setCachedNormalizedEventURL:]
+ -[EKEventURLAndNotesInlineEditItem _editItemForIndex:]
+ -[EKEventURLInlineEditItem numberOfSubitems]
+ -[EKEventURLRichDetailItem .cxx_destruct]
+ -[EKEventURLRichDetailItem _createEventDetailCell]
+ -[EKEventURLRichDetailItem cellForSubitemAtIndex:]
+ -[EKEventURLRichDetailItem conferenceCell:requestPresentShareSheetWithActivityItems:withPopoverSourceView:]
+ -[EKEventURLRichDetailItem conferenceCellShouldPresentShareSheet:]
+ -[EKEventURLRichDetailItem conferenceCellUpdated:]
+ -[EKEventURLRichDetailItem configureWithEvent:calendar:preview:]
+ -[EKEventURLRichDetailItem detailItemVisibilityChanged]
+ -[EKEventURLRichDetailItem owningViewController]
+ -[EKEventURLRichDetailItem reset]
+ -[EKEventURLRichDetailItem section]
+ -[EKEventURLRichDetailItem textForCopyAction]
+ -[EKEventURLRichDetailItem textForExtendedViewController]
+ -[EKEventURLTextDetailItem .cxx_destruct]
+ -[EKEventURLTextDetailItem _createEventDetailCell]
+ -[EKEventURLTextDetailItem attributedTextFromEventBlock]
+ -[EKEventURLTextDetailItem configureWithEvent:calendar:preview:]
+ -[EKEventURLTextDetailItem linkWithLaunchInfo]
+ -[EKEventURLTextDetailItem linkWithURL]
+ -[EKEventURLTextDetailItem reset]
+ -[EKEventURLTextDetailItem textForCopyAction]
+ -[EKEventURLTextDetailItem textForExtendedViewController]
+ -[EKEventURLTextDetailItem textView:primaryActionForTextItem:defaultAction:]
+ OBJC_IVAR_$_EKEventDetailConferenceCell._cachedNormalizedEventURL
+ OBJC_IVAR_$_EKEventDetailTextCell._forceTruncation
+ OBJC_IVAR_$_EKEventURLRichDetailItem._cell
+ OBJC_IVAR_$_EKEventURLRichDetailItem._normalizedURL
+ OBJC_IVAR_$_EKEventURLRichDetailItem._visibilityChanged
+ OBJC_IVAR_$_EKEventURLTextDetailItem._cell
+ OBJC_IVAR_$_EKEventURLTextDetailItem._launchInfo
+ OBJC_IVAR_$_EKEventURLTextDetailItem._url
+ _CUIKTruncateAttributedStringForAvailableSpace
+ _CUIKTruncateStringForAvailableSpace
+ _EKUIEventDetailsContext_AppIntentTriggered
+ _OBJC_CLASS_$_EKEventURLRichDetailItem
+ _OBJC_CLASS_$_EKEventURLTextDetailItem
+ _OBJC_METACLASS_$_EKEventURLRichDetailItem
+ _OBJC_METACLASS_$_EKEventURLTextDetailItem
+ _OUTLINED_FUNCTION_2
+ _PROTOCOLS__TtCV10EventKitUI26_AppExtensionEventHostView15HostCoordinator.83
+ _PROTOCOLS__TtCV10EventKitUI30_AppExtensionEventEditHostView15HostCoordinator.70
+ _PROTOCOLS__TtCV10EventKitUI36_AppExtensionCalendarChooserHostView15HostCoordinator.52
+ _PROTOCOLS__TtCV10EventKitUI39_AppExtensionEventGenericDetailHostView15HostCoordinator.67
+ __76-[EKEventURLTextDetailItem textView:primaryActionForTextItem:defaultAction:]_block_invoke.43
+ __76-[EKEventURLTextDetailItem textView:primaryActionForTextItem:defaultAction:]_block_invoke_2.45
+ __MergedGlobals
+ __OBJC_$_CLASS_METHODS_EKEventURLRichDetailItem
+ __OBJC_$_CLASS_METHODS_EKEventURLTextDetailItem
+ __OBJC_$_INSTANCE_METHODS_EKEventURLRichDetailItem
+ __OBJC_$_INSTANCE_METHODS_EKEventURLTextDetailItem
+ __OBJC_$_INSTANCE_VARIABLES_EKEventURLRichDetailItem
+ __OBJC_$_INSTANCE_VARIABLES_EKEventURLTextDetailItem
+ __OBJC_$_PROP_LIST_EKEventURLRichDetailItem
+ __OBJC_$_PROP_LIST_EKEventURLTextDetailItem
+ __OBJC_CLASS_PROTOCOLS_$_EKEventURLRichDetailItem
+ __OBJC_CLASS_PROTOCOLS_$_EKEventURLTextDetailItem
+ __OBJC_CLASS_RO_$_EKEventURLRichDetailItem
+ __OBJC_CLASS_RO_$_EKEventURLTextDetailItem
+ __OBJC_METACLASS_RO_$_EKEventURLRichDetailItem
+ __OBJC_METACLASS_RO_$_EKEventURLTextDetailItem
+ ___37-[EKEventDetailConferenceCell update]_block_invoke_5
+ ___37-[EKEventDetailConferenceCell update]_block_invoke_6
+ ___56-[EKEventURLTextDetailItem attributedTextFromEventBlock]_block_invoke
+ ___64-[EKEventURLTextDetailItem configureWithEvent:calendar:preview:]_block_invoke
+ ___64-[EKEventURLTextDetailItem configureWithEvent:calendar:preview:]_block_invoke_2
+ ___76-[EKEventURLTextDetailItem textView:primaryActionForTextItem:defaultAction:]_block_invoke
+ ___76-[EKEventURLTextDetailItem textView:primaryActionForTextItem:defaultAction:]_block_invoke_2
+ ___isPlatformVersionAtLeast
+ __availability_version_check
+ __initializeAvailabilityCheck
+ __isPlatformVersionAtLeast.cold.1
+ __isPlatformVersionAtLeast.cold.2
+ _compatibilityInitializeAvailabilityCheck
+ _dispatch_once_f
+ _dlsym
+ _fclose
+ _fopen
+ _fread
+ _fseek
+ _ftell
+ _initializeAvailabilityCheck
+ _objc_msgSend$CGSizeValue
+ _objc_msgSend$_normalizedEventURL
+ _objc_msgSend$_shouldBeVisibleWithEvent:normalizedURL:
+ _objc_msgSend$cachedNormalizedEventURL
+ _objc_msgSend$calendarInEventStore:
+ _objc_msgSend$classesForSelector:argumentIndex:ofReply:
+ _objc_msgSend$connection
+ _objc_msgSend$deletedObjectIDs
+ _objc_msgSend$displayDetailsForURL:isEventURL:completionHandler:
+ _objc_msgSend$effectiveUserIdentifier
+ _objc_msgSend$ekui_affineTransform
+ _objc_msgSend$eventEditViewController:didCompleteWithAction:waitUntil:
+ _objc_msgSend$eventViewEventEditViewCompletedWithAction:eventID:waitUntilTimestamp:
+ _objc_msgSend$eventViewEventEditViewPresented:
+ _objc_msgSend$eventViewNavigationDoneButtonTapped
+ _objc_msgSend$genericViewBottomStatusButtonTapped:
+ _objc_msgSend$genericViewLeftBarButtonTapped:
+ _objc_msgSend$genericViewRightBarButtonTapped:
+ _objc_msgSend$initWithData:
+ _objc_msgSend$initWithTitle:viewID:leftBarButtonActions:rightBarButtonActions:
+ _objc_msgSend$initWithUnsignedInt:
+ _objc_msgSend$insertedObjectIDs
+ _objc_msgSend$interfaceWithProtocol:
+ _objc_msgSend$isLegacyEKUIClient
+ _objc_msgSend$isReadable
+ _objc_msgSend$isTemporary
+ _objc_msgSend$largeDetent
+ _objc_msgSend$makeXPCConnectionWithError:
+ _objc_msgSend$mimicSaveAndCommitEvent:oldToNewObjectIDMap:insertedObjectIDs:updatedObjectIDs:deletedObjectIDs:
+ _objc_msgSend$processIdentifier
+ _objc_msgSend$realAuthorizationStatusForEntityType:preferredConnection:
+ _objc_msgSend$redactedMimicSaveEvent:oldToNewObjectIDMap:serializedDictionary:objectIDToChangeSetDictionaryMap:objectIDToPersistentDictionaryMap:
+ _objc_msgSend$remoteCalendarChooserSelectionChanged:allSelected:
+ _objc_msgSend$remoteObjectProxy
+ _objc_msgSend$respondsToSelector:
+ _objc_msgSend$resume
+ _objc_msgSend$rightBarButtonActions
+ _objc_msgSend$setCachedNormalizedEventURL:
+ _objc_msgSend$setClasses:forSelector:argumentIndex:ofReply:
+ _objc_msgSend$setDetents:
+ _objc_msgSend$setExportedInterface:
+ _objc_msgSend$setExportedObject:
+ _objc_msgSend$setInsetsLayoutMarginsFromSafeArea:
+ _objc_msgSend$setInterruptionHandler:
+ _objc_msgSend$setInvalidationHandler:
+ _objc_msgSend$setRemoteObjectInterface:
+ _objc_msgSend$setupEventEditViewWithSerializedEventDictionary:objectIDToChangeSetDictionaryMap:objectIDToPersistentDictionaryMap:eventOccurrenceDate:
+ _objc_msgSend$setupEventViewContextWithNavBarExistence:
+ _objc_msgSend$setupEventViewWithSerializedEventDictionary:objectIDToChangeSetDictionaryMap:objectIDToPersistentDictionaryMap:eventOccurrenceDate:
+ _objc_msgSend$setupGenericViewContextWithViewID:
+ _objc_msgSend$setupViewContextWithViewHierarchy:layoutDirection:sizeCategory:sourceAccountManagement:sourceBundleID:
+ _objc_msgSend$setupViewContextWithViewHierarchy:layoutDirection:sizeCategory:sourceAccountManagement:sourceBundleID:isLegacyClient:
+ _objc_msgSend$updateCalendarChooserViewWithChangedViewConfigurationDictionary:
+ _objc_msgSend$updateEventEditViewWithChangedViewConfigurationDictionary:
+ _objc_msgSend$updateEventViewWithChangedViewConfigurationDictionary:
+ _objc_msgSend$updatedObjectIDs
+ _objc_msgSend$waitUntilDatabaseUpdatedToTimestamp:completion:
+ _rewind
+ _swift_unknownObjectRelease_n
+ _symbolic ScA_pSg
+ _symbolic _____yAAyAAy__________y_____GG_____G_____G 7SwiftUI15ModifiedContentV 08EventKitB0013_AppExtensionE21GenericDetailHostViewV AA24_BackgroundStyleModifierV AA5ColorV AA30_SafeAreaRegionsIgnoringLayoutV AA14_TaskModifier2V
+ _symbolic _____yAAy__________G_____G 7SwiftUI15ModifiedContentV 08EventKitB0013_AppExtensionE12EditHostViewV AA30_SafeAreaRegionsIgnoringLayoutV AA14_TaskModifier2V
+ _symbolic _____yAAy__________G_____G 7SwiftUI15ModifiedContentV 08EventKitB0013_AppExtensionE8HostViewV AA30_SafeAreaRegionsIgnoringLayoutV AA14_TaskModifier2V
+ _symbolic _____yAAy__________G_____G 7SwiftUI15ModifiedContentV 08EventKitB036_AppExtensionCalendarChooserHostViewV AA30_SafeAreaRegionsIgnoringLayoutV AA14_TaskModifier2V
+ _symbolic _____y_____yAAy__________y_____GG_____G_Qo_ 7SwiftUI4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AA15ModifiedContentV 08EventKitB0013_AppExtensionk17GenericDetailHostC0V AA24_BackgroundStyleModifierV AA5ColorV AA30_SafeAreaRegionsIgnoringLayoutV
+ _symbolic _____y_____y__________G_Qo_ 7SwiftUI4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AA15ModifiedContentV 08EventKitB0013_AppExtensionk4HostC0V AA30_SafeAreaRegionsIgnoringLayoutV
+ _symbolic _____y_____y__________G_Qo_ 7SwiftUI4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AA15ModifiedContentV 08EventKitB0013_AppExtensionk8EditHostC0V AA30_SafeAreaRegionsIgnoringLayoutV
+ _symbolic _____y_____y__________G_Qo_ 7SwiftUI4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AA15ModifiedContentV 08EventKitB0032_AppExtensionCalendarChooserHostC0V AA30_SafeAreaRegionsIgnoringLayoutV
+ _symbolic _____y_____y_____y__________G_Qo______y_____GG 7SwiftUI19_ConditionalContentV AA4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AA08ModifiedD0V 08EventKitB0013_AppExtensionl4HostE0V AA30_SafeAreaRegionsIgnoringLayoutV AA6VStackV AA4TextV
+ _symbolic _____y_____y_____y__________G_Qo______y_____G_G 7SwiftUI19_ConditionalContentV7StorageO AA4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQO AA08ModifiedD0V 08EventKitB0013_AppExtensionm4HostF0V AA30_SafeAreaRegionsIgnoringLayoutV AA6VStackV AA4TextV
+ _symbolic qd__
+ block_copy_helper.23
+ block_copy_helper.29
+ block_copy_helper.35
+ block_copy_helper.38
+ block_copy_helper.41
+ block_copy_helper.44
+ block_copy_helper.50
+ block_copy_helper.53
+ block_copy_helper.56
+ block_copy_helper.59
+ block_copy_helper.60
+ block_copy_helper.66
+ block_copy_helper.72
+ block_copy_helper.80
+ block_copy_helper.93
+ block_descriptor.25
+ block_descriptor.31
+ block_descriptor.37
+ block_descriptor.40
+ block_descriptor.43
+ block_descriptor.46
+ block_descriptor.52
+ block_descriptor.55
+ block_descriptor.58
+ block_descriptor.61
+ block_descriptor.62
+ block_descriptor.68
+ block_descriptor.74
+ block_descriptor.82
+ block_descriptor.95
+ block_destroy_helper.24
+ block_destroy_helper.30
+ block_destroy_helper.36
+ block_destroy_helper.39
+ block_destroy_helper.42
+ block_destroy_helper.45
+ block_destroy_helper.51
+ block_destroy_helper.54
+ block_destroy_helper.57
+ block_destroy_helper.60
+ block_destroy_helper.61
+ block_destroy_helper.67
+ block_destroy_helper.73
+ block_destroy_helper.81
+ block_destroy_helper.94
+ get_underlying_type_ref 7SwiftUI4ViewPAAEAcAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQOQr.14
+ get_underlying_witness 7SwiftUI4ViewPAAEAcAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQOqd__AaBHC.15
+ get_witness_table 7SwiftUI19_ConditionalContentVyAA4ViewPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQOyAA08ModifiedD0Vy08EventKitB0013_AppExtensionl4HostE0VAA30_SafeAreaRegionsIgnoringLayoutVG_Qo_AA6VStackVyAA4TextVGGAaDHPqd__AaDHD2_ATHO_AyaDHPyHCHC.85
+ get_witness_table qd__7SwiftUI4ViewHD2_AaBPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQOyAA15ModifiedContentVy08EventKitB0013_AppExtensionk8EditHostC0VAA30_SafeAreaRegionsIgnoringLayoutVG_Qo_HO.73
+ get_witness_table qd__7SwiftUI4ViewHD2_AaBPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQOyAA15ModifiedContentVy08EventKitB0032_AppExtensionCalendarChooserHostC0VAA30_SafeAreaRegionsIgnoringLayoutVG_Qo_HO.55
+ get_witness_table qd__7SwiftUI4ViewHD2_AaBPAAE4task4name8priority4file4line_QrSSSg_ScPSSSiyyYaYAcntFQOyAA15ModifiedContentVyAKy08EventKitB0013_AppExtensionk17GenericDetailHostC0VAA24_BackgroundStyleModifierVyAA5ColorVGGAA30_SafeAreaRegionsIgnoringLayoutVG_Qo_HO.70
+ objectdestroy.45Tm
- +[EKEventURLDetailItem _SGSuggestionsServiceClass]
- +[EKEventURLDetailItem titleForCell]
- +[EKEventURLDetailItem titleForExtendedViewController]
- -[EKEventURLDetailItem .cxx_destruct]
- -[EKEventURLDetailItem _createEventDetailCell]
- -[EKEventURLDetailItem attributedTextFromEventBlock]
- -[EKEventURLDetailItem configureWithEvent:calendar:preview:]
- -[EKEventURLDetailItem linkWithLaunchInfo]
- -[EKEventURLDetailItem linkWithURL]
- -[EKEventURLDetailItem reset]
- -[EKEventURLDetailItem textForCopyAction]
- -[EKEventURLDetailItem textForExtendedViewController]
- -[EKEventURLDetailItem textView:primaryActionForTextItem:defaultAction:]
- OBJC_IVAR_$_EKEventURLDetailItem._cell
- OBJC_IVAR_$_EKEventURLDetailItem._launchInfo
- OBJC_IVAR_$_EKEventURLDetailItem._url
- _OBJC_CLASS_$_EKEventURLDetailItem
- _OBJC_METACLASS_$_EKEventURLDetailItem
- _PROTOCOLS__TtCV10EventKitUI26_AppExtensionEventHostView15HostCoordinator.78
- _PROTOCOLS__TtCV10EventKitUI30_AppExtensionEventEditHostView15HostCoordinator.68
- _PROTOCOLS__TtCV10EventKitUI36_AppExtensionCalendarChooserHostView15HostCoordinator.50
- _PROTOCOLS__TtCV10EventKitUI39_AppExtensionEventGenericDetailHostView15HostCoordinator.65
- __72-[EKEventURLDetailItem textView:primaryActionForTextItem:defaultAction:]_block_invoke.43
- __72-[EKEventURLDetailItem textView:primaryActionForTextItem:defaultAction:]_block_invoke_2.45
- __OBJC_$_CLASS_METHODS_EKEventURLDetailItem
- __OBJC_$_INSTANCE_METHODS_EKEventURLDetailItem
- __OBJC_$_INSTANCE_VARIABLES_EKEventURLDetailItem
- __OBJC_$_PROP_LIST_EKEventURLDetailItem
- __OBJC_CLASS_PROTOCOLS_$_EKEventURLDetailItem
- __OBJC_CLASS_RO_$_EKEventURLDetailItem
- __OBJC_METACLASS_RO_$_EKEventURLDetailItem
- ___52-[EKEventURLDetailItem attributedTextFromEventBlock]_block_invoke
- ___60-[EKEventURLDetailItem configureWithEvent:calendar:preview:]_block_invoke
- ___60-[EKEventURLDetailItem configureWithEvent:calendar:preview:]_block_invoke_2
- ___72-[EKEventURLDetailItem textView:primaryActionForTextItem:defaultAction:]_block_invoke
- ___72-[EKEventURLDetailItem textView:primaryActionForTextItem:defaultAction:]_block_invoke_2
- _objc_claimAutoreleasedReturnValue
- _objc_msgSend$realAuthorizationStatusForEntityType:
- _objc_retain_x10
- _objc_retain_x5
- _objc_retain_x6
- _objc_retain_x7
- _symbolic _____yAAyAAy__________y_____GG_____G_____G 7SwiftUI15ModifiedContentV 08EventKitB0013_AppExtensionE21GenericDetailHostViewV AA24_BackgroundStyleModifierV AA5ColorV AA30_SafeAreaRegionsIgnoringLayoutV AA05_TaskO0V
- _symbolic _____yAAy__________G_____G 7SwiftUI15ModifiedContentV 08EventKitB0013_AppExtensionE12EditHostViewV AA30_SafeAreaRegionsIgnoringLayoutV AA13_TaskModifierV
- _symbolic _____yAAy__________G_____G 7SwiftUI15ModifiedContentV 08EventKitB0013_AppExtensionE8HostViewV AA30_SafeAreaRegionsIgnoringLayoutV AA13_TaskModifierV
- _symbolic _____yAAy__________G_____G 7SwiftUI15ModifiedContentV 08EventKitB036_AppExtensionCalendarChooserHostViewV AA30_SafeAreaRegionsIgnoringLayoutV AA13_TaskModifierV
- _symbolic _____y_____G s23_ContiguousArrayStorageC 7SwiftUI4EdgeO3SetV
- _symbolic _____y_____yABy__________G_____G_____y_____GG 7SwiftUI19_ConditionalContentV AA08ModifiedD0V 08EventKitB0013_AppExtensionF8HostViewV AA30_SafeAreaRegionsIgnoringLayoutV AA13_TaskModifierV AA6VStackV AA4TextV
- _symbolic _____y_____yABy__________G_____G_____y_____G_G 7SwiftUI19_ConditionalContentV7StorageO AA08ModifiedD0V 08EventKitB0013_AppExtensionG8HostViewV AA30_SafeAreaRegionsIgnoringLayoutV AA13_TaskModifierV AA6VStackV AA4TextV
- block_copy_helper.21
- block_copy_helper.27
- block_copy_helper.33
- block_copy_helper.36
- block_copy_helper.39
- block_copy_helper.42
- block_copy_helper.48
- block_copy_helper.51
- block_copy_helper.54
- block_copy_helper.55
- block_copy_helper.57
- block_copy_helper.61
- block_copy_helper.67
- block_copy_helper.77
- block_copy_helper.88
- block_descriptor.23
- block_descriptor.29
- block_descriptor.35
- block_descriptor.38
- block_descriptor.41
- block_descriptor.44
- block_descriptor.50
- block_descriptor.53
- block_descriptor.56
- block_descriptor.57
- block_descriptor.59
- block_descriptor.63
- block_descriptor.69
- block_descriptor.79
- block_descriptor.90
- block_destroy_helper.22
- block_destroy_helper.28
- block_destroy_helper.34
- block_destroy_helper.37
- block_destroy_helper.40
- block_destroy_helper.43
- block_destroy_helper.49
- block_destroy_helper.52
- block_destroy_helper.55
- block_destroy_helper.56
- block_destroy_helper.58
- block_destroy_helper.62
- block_destroy_helper.68
- block_destroy_helper.78
- block_destroy_helper.89
- get_witness_table 7SwiftUI15ModifiedContentVyACy08EventKitB0013_AppExtensionE12EditHostViewVAA30_SafeAreaRegionsIgnoringLayoutVGAA13_TaskModifierVGAA0K0HPAiaMHPAfaMHPyHC_AhA0kR0HPyHCHC_AkaNHPyHCHC.70
- get_witness_table 7SwiftUI15ModifiedContentVyACy08EventKitB036_AppExtensionCalendarChooserHostViewVAA30_SafeAreaRegionsIgnoringLayoutVGAA13_TaskModifierVGAA0L0HPAiaMHPAfaMHPyHC_AhA0lS0HPyHCHC_AkaNHPyHCHC.52
- get_witness_table 7SwiftUI15ModifiedContentVyACyACy08EventKitB0013_AppExtensionE21GenericDetailHostViewVAA24_BackgroundStyleModifierVyAA5ColorVGGAA30_SafeAreaRegionsIgnoringLayoutVGAA05_TaskO0VGAA0L0HPAoaSHPAlaSHPAfaSHPyHC_AkA0lO0HPyHCHC_AnaTHPyHCHC_AqaTHPyHCHC.67
- get_witness_table 7SwiftUI19_ConditionalContentVyAA08ModifiedD0VyAEy08EventKitB0013_AppExtensionF8HostViewVAA30_SafeAreaRegionsIgnoringLayoutVGAA13_TaskModifierVGAA6VStackVyAA4TextVGGAA0K0HPAnaUHPAkaUHPAhaUHPyHC_AjA0kR0HPyHCHC_AmaVHPyHCHC_AsaUHPyHCHC.80
- objectdestroy.40Tm

```
