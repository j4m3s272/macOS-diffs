## AVFCapture

> `/System/Library/PrivateFrameworks/AVFCapture.framework/Versions/A/AVFCapture`

```diff

-665.61.14.0.0
-  __TEXT.__text: 0x197de0
-  __TEXT.__auth_stubs: 0x28a0
-  __TEXT.__objc_methlist: 0x15c34
-  __TEXT.__cstring: 0x2a4a9
+665.81.8.0.0
+  __TEXT.__text: 0x198d78
+  __TEXT.__auth_stubs: 0x28b0
+  __TEXT.__objc_methlist: 0x15c8c
+  __TEXT.__cstring: 0x2a679
   __TEXT.__const: 0x1272
-  __TEXT.__gcc_except_tab: 0x2d88
-  __TEXT.__oslogstring: 0xce2c
-  __TEXT.__dlopen_cstrs: 0x21f
+  __TEXT.__gcc_except_tab: 0x2e04
+  __TEXT.__oslogstring: 0xcea3
+  __TEXT.__dlopen_cstrs: 0x275
   __TEXT.__ustring: 0x112
   __TEXT.__swift5_typeref: 0xf7
   __TEXT.__swift5_proto: 0x4

   __TEXT.__swift5_reflstr: 0x24
   __TEXT.__swift5_fieldmd: 0x50
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x6630
-  __TEXT.__objc_classname: 0x2872
-  __TEXT.__objc_methname: 0x3157c
-  __TEXT.__objc_methtype: 0x50ab
-  __TEXT.__objc_stubs: 0x1b100
+  __TEXT.__unwind_info: 0x6690
+  __TEXT.__objc_classname: 0x2874
+  __TEXT.__objc_methname: 0x3161a
+  __TEXT.__objc_methtype: 0x50b9
+  __TEXT.__objc_stubs: 0x1b1a0
   __DATA_CONST.__got: 0x2b38
-  __DATA_CONST.__const: 0x15e8
+  __DATA_CONST.__const: 0x1620
   __DATA_CONST.__objc_classlist: 0x8f8
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8948
+  __DATA_CONST.__objc_selrefs: 0x8970
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x750
   __DATA_CONST.__objc_arraydata: 0x2a8
-  __AUTH_CONST.__auth_got: 0x1460
+  __AUTH_CONST.__auth_got: 0x1468
   __AUTH_CONST.__auth_ptr: 0x38
-  __AUTH_CONST.__const: 0x2f20
-  __AUTH_CONST.__cfstring: 0x14fa0
-  __AUTH_CONST.__objc_const: 0x22970
+  __AUTH_CONST.__const: 0x2f60
+  __AUTH_CONST.__cfstring: 0x15000
+  __AUTH_CONST.__objc_const: 0x229b0
   __AUTH_CONST.__objc_intobj: 0xa50
   __AUTH_CONST.__objc_arrayobj: 0x270
   __AUTH_CONST.__objc_dictobj: 0x50

   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH.__objc_data: 0x25a0
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x2378
-  __DATA.__data: 0xfe0
-  __DATA.__bss: 0xa30
+  __DATA.__objc_ivar: 0x237c
+  __DATA.__data: 0xfe8
+  __DATA.__bss: 0xa70
   __DATA.__common: 0x1a0
   __DATA_DIRTY.__objc_data: 0x3430
   __DATA_DIRTY.__bss: 0x6d8

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: B136C50F-B6FC-3380-90C6-A104148027A0
-  Functions: 9709
-  Symbols:   21556
+  UUID: 4493D9E7-AA30-3E42-BD19-112C4C95C107
+  Functions: 9736
+  Symbols:   21607
   CStrings:  0
 
Symbols:
+ +[AVControlCenterModuleState _getSpecialCMIOControlsSupportedStreamIDForUniqueDeviceID:cmioExtensionBundleID:]
+ -[AVCaptureDeviceFormat_Tundra supportedDynamicAspectRatios]
+ -[AVCaptureDeviceFormat_Tundra videoFieldOfViewForAspectRatio:geometricDistortionCorrected:]
+ -[AVCaptureDevice_Tundra(DynamicAspectRatio) dynamicAspectRatio]
+ -[AVCaptureDevice_Tundra(DynamicAspectRatio) dynamicDimensions]
+ -[AVCaptureDevice_Tundra(DynamicAspectRatio) setDynamicAspectRatio:completionHandler:]
+ -[AVCaptureOutputInternal .cxx_destruct]
+ -[AVControlCenterModuleState canShowRingLightUI]
+ -[AVControlCenterModuleState initForBundleID:].cold.1
+ AVCaptureClientHasEntitlement.checkSetVideoEffectsOnceToken
+ AVCaptureClientHasEntitlement.setVideoEffectsAllowed
+ GCC_except_table164
+ GCC_except_table175
+ GCC_except_table181
+ GCC_except_table189
+ GCC_except_table192
+ GCC_except_table203
+ GCC_except_table213
+ GCC_except_table228
+ GCC_except_table261
+ GCC_except_table270
+ GCC_except_table279
+ GCC_except_table294
+ GCC_except_table308
+ GCC_except_table311
+ GCC_except_table332
+ GCC_except_table338
+ GCC_except_table344
+ GCC_except_table346
+ GCC_except_table361
+ GCC_except_table367
+ GCC_except_table376
+ GCC_except_table397
+ GCC_except_table408
+ GCC_except_table410
+ GCC_except_table412
+ GCC_except_table419
+ GCC_except_table433
+ GCC_except_table456
+ GCC_except_table466
+ GCC_except_table478
+ GCC_except_table493
+ GCC_except_table496
+ GCC_except_table523
+ GCC_except_table527
+ GCC_except_table538
+ GCC_except_table546
+ GCC_except_table554
+ GCC_except_table565
+ GCC_except_table573
+ GCC_except_table580
+ GCC_except_table590
+ GCC_except_table604
+ GCC_except_table618
+ GCC_except_table629
+ GCC_except_table639
+ GCC_except_table653
+ GCC_except_table669
+ GCC_except_table688
+ GCC_except_table709
+ GCC_except_table712
+ GCC_except_table740
+ GCC_except_table744
+ GCC_except_table746
+ GCC_except_table774
+ GCC_except_table786
+ GCC_except_table788
+ GCC_except_table790
+ GCC_except_table796
+ GCC_except_table800
+ GCC_except_table843
+ GCC_except_table852
+ GCC_except_table934
+ GCC_except_table942
+ GCC_except_table950
+ OBJC_IVAR_$_AVControlCenterModuleState._appleDisplayCameraWithDeskViewSupport
+ SystemStatusLibraryCore.frameworkLibrary
+ _AVCaptureEntitlementSetVideoEffects
+ _OUTLINED_FUNCTION_12
+ __110-[AVControlCenterModuleState updateActiveReactions:currentRenderPTS:requestedTriggers:forCaptureDeviceWithID:]_block_invoke.237
+ __110-[AVControlCenterModuleState updateActiveReactions:currentRenderPTS:requestedTriggers:forCaptureDeviceWithID:]_block_invoke.240
+ __57-[AVControlCenterModuleState cmioPropertyListener:count:]_block_invoke.219
+ __64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke.232
+ __66-[AVControlCenterModuleState setupDeviceBasedModuleStatesIfNeeded]_block_invoke.287
+ __66-[AVControlCenterModuleState setupDeviceBasedModuleStatesIfNeeded]_block_invoke.294
+ __AVControlCenterModulesPrewarm_block_invoke.578
+ __OBJC_$_CLASS_METHODS_AVCaptureDevice_Tundra(DeviceHistoryInternal|ServerConnection|DockKit|DynamicAspectRatio|CameraLensSmudgeDetection|AVCaptureDeviceSmartFraming)
+ __OBJC_$_INSTANCE_METHODS_AVCaptureDevice_Tundra(DeviceHistoryInternal|ServerConnection|DockKit|DynamicAspectRatio|CameraLensSmudgeDetection|AVCaptureDeviceSmartFraming)
+ ___46-[AVControlCenterModuleState initForBundleID:]_block_invoke
+ ___46-[AVControlCenterModuleState initForBundleID:]_block_invoke_2
+ ___53-[AVCaptureFigVideoDevice isVideoFrameDurationLocked]_block_invoke
+ ___56-[AVCaptureFigVideoDevice isFollowingExternalSyncDevice]_block_invoke
+ ___67-[AVCaptureFigVideoDevice resetDeviceClockAndInputPortsToHostClock]_block_invoke
+ ___67-[AVCaptureFigVideoDevice resetDeviceClockAndInputPortsToHostClock]_block_invoke_2
+ ___67-[AVCaptureFigVideoDevice resetDeviceClockAndInputPortsToHostClock]_block_invoke_3
+ ___SystemStatusLibraryCore_block_invoke
+ ___block_descriptor_32_e33_v16?0"STMediaStatusDomainData"8l
+ ___getSTMediaStatusDomainClass_block_invoke
+ __block_literal_global.1042
+ __block_literal_global.200
+ __block_literal_global.243
+ __block_literal_global.400
+ __block_literal_global.402
+ __block_literal_global.410
+ __block_literal_global.415
+ __block_literal_global.440
+ __block_literal_global.445
+ __block_literal_global.447
+ __block_literal_global.449
+ __block_literal_global.451
+ __block_literal_global.571
+ __block_literal_global.581
+ __block_literal_global.605
+ __getSTMediaStatusDomainClass_block_invoke.cold.1
+ __getSTMediaStatusDomainClass_block_invoke.cold.2
+ _audit_stringSystemStatus
+ _getSTMediaStatusDomainClass
+ _objc_msgSend$_getSpecialCMIOControlsSupportedStreamIDForUniqueDeviceID:cmioExtensionBundleID:
+ _objc_msgSend$activityAttribution
+ _objc_msgSend$attributedEntity
+ _objc_msgSend$cameraAttributions
+ _objc_msgSend$canShowRingLightUI
+ _objc_msgSend$observeDataWithBlock:
+ _objc_storeWeak
+ _sActiveCameraBundleIDs
+ _sActiveCameraBundleIDsLock
+ _sMediaDomain
+ getSTMediaStatusDomainClass.softClass
+ initForBundleID:.onceToken
- +[AVControlCenterModuleState _getSpecialCMIOControlsSupportedStreamIDForUniqueDeviceID:]
- GCC_except_table166
- GCC_except_table187
- GCC_except_table193
- GCC_except_table205
- GCC_except_table208
- GCC_except_table224
- GCC_except_table247
- GCC_except_table256
- GCC_except_table265
- GCC_except_table274
- GCC_except_table280
- GCC_except_table303
- GCC_except_table306
- GCC_except_table327
- GCC_except_table333
- GCC_except_table336
- GCC_except_table339
- GCC_except_table351
- GCC_except_table362
- GCC_except_table371
- GCC_except_table392
- GCC_except_table403
- GCC_except_table405
- GCC_except_table407
- GCC_except_table414
- GCC_except_table428
- GCC_except_table451
- GCC_except_table461
- GCC_except_table473
- GCC_except_table488
- GCC_except_table491
- GCC_except_table518
- GCC_except_table522
- GCC_except_table533
- GCC_except_table541
- GCC_except_table549
- GCC_except_table555
- GCC_except_table568
- GCC_except_table575
- GCC_except_table585
- GCC_except_table599
- GCC_except_table613
- GCC_except_table624
- GCC_except_table634
- GCC_except_table648
- GCC_except_table664
- GCC_except_table683
- GCC_except_table704
- GCC_except_table707
- GCC_except_table735
- GCC_except_table739
- GCC_except_table741
- GCC_except_table769
- GCC_except_table781
- GCC_except_table783
- GCC_except_table785
- GCC_except_table791
- GCC_except_table795
- GCC_except_table838
- GCC_except_table847
- GCC_except_table929
- GCC_except_table937
- GCC_except_table945
- __110-[AVControlCenterModuleState updateActiveReactions:currentRenderPTS:requestedTriggers:forCaptureDeviceWithID:]_block_invoke.225
- __110-[AVControlCenterModuleState updateActiveReactions:currentRenderPTS:requestedTriggers:forCaptureDeviceWithID:]_block_invoke.228
- __57-[AVControlCenterModuleState cmioPropertyListener:count:]_block_invoke.209
- __64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke.220
- __66-[AVControlCenterModuleState setupDeviceBasedModuleStatesIfNeeded]_block_invoke.273
- __66-[AVControlCenterModuleState setupDeviceBasedModuleStatesIfNeeded]_block_invoke.280
- __AVControlCenterModulesPrewarm_block_invoke.562
- __OBJC_$_CLASS_METHODS_AVCaptureDevice_Tundra(DeviceHistoryInternal|ServerConnection|DockKit|CameraLensSmudgeDetection|AVCaptureDeviceSmartFraming)
- __OBJC_$_INSTANCE_METHODS_AVCaptureDevice_Tundra(DeviceHistoryInternal|ServerConnection|DockKit|CameraLensSmudgeDetection|AVCaptureDeviceSmartFraming)
- __block_literal_global.1030
- __block_literal_global.224
- __block_literal_global.399
- __block_literal_global.412
- __block_literal_global.434
- __block_literal_global.442
- __block_literal_global.444
- __block_literal_global.446
- __block_literal_global.448
- __block_literal_global.555
- __block_literal_global.565
- __block_literal_global.589
- _objc_msgSend$_getSpecialCMIOControlsSupportedStreamIDForUniqueDeviceID:

```
