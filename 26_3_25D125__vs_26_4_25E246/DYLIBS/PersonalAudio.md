## PersonalAudio

> `/System/Library/PrivateFrameworks/PersonalAudio.framework/Versions/A/PersonalAudio`

```diff

-496.4.8.0.0
-  __TEXT.__text: 0x16a6c
-  __TEXT.__auth_stubs: 0x360
-  __TEXT.__objc_methlist: 0xd50
-  __TEXT.__const: 0x120
-  __TEXT.__gcc_except_tab: 0x428
-  __TEXT.__cstring: 0x12a1
-  __TEXT.__oslogstring: 0xb8e
-  __TEXT.__dlopen_cstrs: 0x178
-  __TEXT.__unwind_info: 0x5a8
+496.16.0.0.0
+  __TEXT.__text: 0x15d9c
+  __TEXT.__auth_stubs: 0x340
+  __TEXT.__objc_methlist: 0xe70
+  __TEXT.__const: 0x118
+  __TEXT.__gcc_except_tab: 0x344
+  __TEXT.__cstring: 0x11c8
+  __TEXT.__oslogstring: 0xdb9
+  __TEXT.__dlopen_cstrs: 0x11a
+  __TEXT.__unwind_info: 0x5e0
   __TEXT.__objc_classname: 0xdb
-  __TEXT.__objc_methname: 0x2eb1
-  __TEXT.__objc_methtype: 0x40b
-  __TEXT.__objc_stubs: 0x2c60
-  __DATA_CONST.__got: 0x168
-  __DATA_CONST.__const: 0x310
+  __TEXT.__objc_methname: 0x316d
+  __TEXT.__objc_methtype: 0x419
+  __TEXT.__objc_stubs: 0x2c80
+  __DATA_CONST.__got: 0x160
+  __DATA_CONST.__const: 0x208
   __DATA_CONST.__objc_classlist: 0x50
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xde0
+  __DATA_CONST.__objc_selrefs: 0xe20
   __DATA_CONST.__objc_superrefs: 0x40
   __DATA_CONST.__objc_arraydata: 0x40
-  __AUTH_CONST.__auth_got: 0x1c0
-  __AUTH_CONST.__const: 0x9c0
-  __AUTH_CONST.__cfstring: 0x16e0
-  __AUTH_CONST.__objc_const: 0xf78
+  __AUTH_CONST.__auth_got: 0x1b0
+  __AUTH_CONST.__const: 0x850
+  __AUTH_CONST.__cfstring: 0x1480
+  __AUTH_CONST.__objc_const: 0x1038
   __AUTH_CONST.__objc_doubleobj: 0x80
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__data: 0x10
-  __DATA.__objc_ivar: 0xa0
+  __DATA.__objc_ivar: 0xa8
   __DATA.__data: 0xc0
-  __DATA.__bss: 0xa8
+  __DATA.__bss: 0x68
   __DATA_DIRTY.__objc_data: 0x320
   __DATA_DIRTY.__data: 0x8
-  __DATA_DIRTY.__bss: 0xd8
+  __DATA_DIRTY.__bss: 0xc8
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth

   - /usr/lib/libAccessibility.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2F6C3931-58FB-34C3-8371-3B45B7DF26A6
-  Functions: 457
-  Symbols:   1218
+  UUID: C170F39C-B019-3E3C-AC51-B1BA38E76D4E
+  Functions: 444
+  Symbols:   1149
   CStrings:  0
 
Symbols:
+ -[PAConfiguration audiogramValidForPSE]
+ -[PAConfiguration setAudiogramValidForPSE:]
+ -[PADatabaseManager _currentConfigurations]
+ -[PADatabaseManager contentDidUpdateRemotely:]
+ -[PADatabaseManager currentPMEConfiguration]
+ -[PADatabaseManager currentPSEConfiguration]
+ -[PADatabaseManager savePMEConfiguration:pseConfiguration:]
+ -[PADatabaseManager updatePersonalAudioSettings]
+ -[PAEnrollmentNode isEnrollingPSE]
+ -[PAEnrollmentNode setIsEnrollingPSE:]
+ -[PAHMSManager ppeRegionSupportedForAddress:]
+ -[PAHMSManager regionSupportsHearingAssistForAddress:]
+ -[PASettings customTransparencyConfigurationByRouteUID]
+ -[PASettings customTransparencyConfigurationForRouteUID:]
+ -[PASettings customTransparencyConfiguration]
+ -[PASettings personalMediaAutomationMockAudiogramAvailable]
+ -[PASettings personalMediaAutomationMockNonYodelRegion]
+ -[PASettings personalMediaAutomationMockTransparencyAvailable]
+ -[PASettings personalMediaAutomationMockTransparencyCustomized]
+ -[PASettings setCustomTransparencyConfiguration:]
+ -[PASettings setCustomTransparencyConfiguration:forRouteUID:]
+ -[PASettings setCustomTransparencyConfigurationByRouteUID:]
+ -[PASettings setPersonalMediaAutomationMockAudiogramAvailable:]
+ -[PASettings setPersonalMediaAutomationMockNonYodelRegion:]
+ -[PASettings setPersonalMediaAutomationMockTransparencyAvailable:]
+ -[PASettings setPersonalMediaAutomationMockTransparencyCustomized:]
+ GCC_except_table17
+ GCC_except_table50
+ GCC_except_table51
+ OBJC_IVAR_$_PAConfiguration._audiogramValidForPSE
+ OBJC_IVAR_$_PAEnrollmentNode._isEnrollingPSE
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _PARegionSupportsHearingAid
+ __53-[PAAccessoryManager sendPMEConfigurationToAccessory]_block_invoke.48
+ __53-[PAAccessoryManager sendPMEConfigurationToAccessory]_block_invoke.53
+ __53-[PAAccessoryManager sendPMEConfigurationToAccessory]_block_invoke_2.cold.1
+ __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke.49
+ __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke.51
+ __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke.53
+ __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke.56
+ __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke_2.55
+ __AXSAutomationEnabled
+ ___43-[PADatabaseManager _currentConfigurations]_block_invoke
+ ___45-[PAHMSManager ppeRegionSupportedForAddress:]_block_invoke
+ ___59-[PADatabaseManager savePMEConfiguration:pseConfiguration:]_block_invoke
+ ___block_descriptor_72_e8_32s40s48r56r64r_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48r56r64r
+ ___destroy_helper_block_e8_32s40s48r56r64r
+ __block_literal_global.39
+ __block_literal_global.50
+ __block_literal_global.56
+ __block_literal_global.58
+ __block_literal_global.60
+ __block_literal_global.82
+ _objc_autorelease
+ _objc_msgSend$_currentConfigurations
+ _objc_msgSend$audiogramValidForPSE
+ _objc_msgSend$currentPMEConfiguration
+ _objc_msgSend$currentPSEConfiguration
+ _objc_msgSend$customTransparencyConfiguration
+ _objc_msgSend$customTransparencyConfigurationByRouteUID
+ _objc_msgSend$customTransparencyConfigurationForRouteUID:
+ _objc_msgSend$decodeBoolForKey:
+ _objc_msgSend$encodeBool:forKey:
+ _objc_msgSend$hearingAssistRegionStatus
+ _objc_msgSend$hearingProtectionPPERegionStatus
+ _objc_msgSend$isEnrollingPSE
+ _objc_msgSend$personalMediaAutomationMockTransparencyAvailable
+ _objc_msgSend$pmeHysteresisTimer
+ _objc_msgSend$setAudiogramConfiguration:
+ _objc_msgSend$setAudiogramValidForPSE:
+ _objc_msgSend$setCustomTransparencyConfiguration:
+ _objc_msgSend$setCustomTransparencyConfiguration:forRouteUID:
+ _objc_msgSend$setCustomTransparencyConfigurationByRouteUID:
+ _objc_msgSend$setIsEnrollingPSE:
+ _objc_msgSend$setObject:forKeyedSubscript:
+ _objc_msgSend$setPmeHysteresisTimer:
+ _objc_msgSend$updatePersonalAudioSettings
- -[PADatabaseManager currentConfiguration]
- -[PADatabaseManager saveConfiguration:]
- GCC_except_table34
- GCC_except_table35
- GCC_except_table37
- GCC_except_table48
- GCC_except_table49
- GCC_except_table7
- GCC_except_table8
- _OBJC_CLASS_$_BluetoothManager
- _PAAudioRouteBluetoothProductIdentifierAirPods
- _PAAudioRouteBluetoothProductIdentifierAirPods2
- _PAAudioRouteBluetoothProductIdentifierAirPodsPro
- _PAAudioRouteBluetoothProductIdentifierB463
- _PAAudioRouteBluetoothProductIdentifierB494
- _PAAudioRouteBluetoothProductIdentifierB494b
- _PAAudioRouteBluetoothProductIdentifierB498
- _PAAudioRouteBluetoothProductIdentifierB515
- _PAAudioRouteBluetoothProductIdentifierB515c
- _PAAudioRouteBluetoothProductIdentifierB607
- _PAAudioRouteBluetoothProductIdentifierB688
- _PAAudioRouteBluetoothProductIdentifierB698
- _PAAudioRouteBluetoothProductIdentifierB698C
- _PAAudioRouteBluetoothProductIdentifierB768che
- _PAAudioRouteBluetoothProductIdentifierB768e
- _PAAudioRouteBluetoothProductIdentifierB768m
- _PAAudioRouteBluetoothProductIdentifierB788
- _PAAudioRouteBluetoothProductIdentifierBeatsSolo
- _PAAudioRouteBluetoothProductIdentifierBeatsSoloPro
- _PAAudioRouteBluetoothProductIdentifierBeatsStudio
- _PAAudioRouteBluetoothProductIdentifierBeatsStudio2
- _PAAudioRouteBluetoothProductIdentifierBeatsX
- _PAAudioRouteBluetoothProductIdentifierPowerbeats
- _PAAudioRouteBluetoothProductIdentifierPowerbeats2
- _PAAudioRouteBluetoothProductIdentifierPowerbeats4
- _PAAudioRouteBluetoothProductIdentifierPowerbeatsPro
- __53-[PAAccessoryManager sendPMEConfigurationToAccessory]_block_invoke.50
- __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke.121
- __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke.123
- __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke.125
- __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke.128
- __73+[PAAudiogramUtilities normalizedOffsetsFromLeftOffsets:andRightOffsets:]_block_invoke_2.127
- ___39-[PADatabaseManager saveConfiguration:]_block_invoke
- ___41-[PADatabaseManager currentConfiguration]_block_invoke
- ___block_descriptor_32_e32_B32?0"BluetoothDevice"8Q16^B24l
- ___block_descriptor_40_e8_32bs_e22_v16?0"NSDictionary"8l
- ___block_descriptor_40_e8_32bs_e5_v8?0l
- ___block_descriptor_40_e8_32r_e15_v32?0816^B24l
- ___block_descriptor_40_e8_32s_e22_B24?0"NSString"8^B16l
- ___block_descriptor_40_e8_32s_e32_B32?0"BluetoothDevice"8Q16^B24l
- ___block_descriptor_48_e8_32s40s_e29_v32?0"NSDictionary"8Q16^B24l
- ___block_descriptor_64_e8_32s40s48r56r_e5_v8?0l
- ___block_descriptor_65_e8_32s40s48s56s_e15_v32?0816^B24l
- ___copy_helper_block_e8_32b
- ___copy_helper_block_e8_32s40s48r56r
- ___destroy_helper_block_e8_32s40s48r56r
- ___getHURouteKeyAudioRouteName_HeadphoneSymbolLoc_block_invoke
- ___getHURouteKeyAudioRouteName_HeadsetSymbolLoc_block_invoke
- ___getHURouteKeyAudioRouteSubTypeSymbolLoc_block_invoke
- ___getHURouteKeyRouteCurrentlyPickedSymbolLoc_block_invoke
- ___getHURouteKeyRouteNameSymbolLoc_block_invoke
- ___getHURouteKeyRouteUIDSymbolLoc_block_invoke
- ___getHUUtilitiesClass_block_invoke
- ___paAvailableBluetoothDevicesSupportingTransparencyAccommodations_block_invoke
- ___paAvailableBluetoothDevicesSupportingTransparencyAccommodations_block_invoke_2
- ___paCurrentBluetoothDeviceSupportingANCAndHeadphoneAccommodations_block_invoke
- ___paCurrentBluetoothDeviceSupportingTransparencyAccommodationsAsync_block_invoke
- ___paCurrentBluetoothDeviceSupportingTransparencyAccommodations_block_invoke
- ___paCurrentRouteSupportingAudioAccommodationsAsync_block_invoke
- ___paCurrentRouteSupportsAudioAccommodationsAsync_block_invoke
- ___paHeadphoneRouteAvailable_block_invoke
- ___paPairedDevicesSupportingTransparencyAccommodations_block_invoke
- ___paRoutesOfSubtypeOrProduct_block_invoke
- ___paRoutesOfSubtypeOrProduct_block_invoke_2
- __block_literal_global.130
- __block_literal_global.176
- __block_literal_global.27
- __block_literal_global.40
- __block_literal_global.49
- __block_literal_global.55
- __block_literal_global.80
- __getHUUtilitiesClass_block_invoke.cold.1
- __os_feature_enabled_impl
- __paHeadphoneRouteAvailable_block_invoke.cold.1
- __paHeadphoneRouteAvailable_block_invoke.cold.2
- __paHeadphoneRouteAvailable_block_invoke.cold.3
- __paRoutesOfSubtypeOrProduct_block_invoke.157
- __paRoutesOfSubtypeOrProduct_block_invoke.cold.1
- __paRoutesOfSubtypeOrProduct_block_invoke.cold.2
- _getHURouteKeyRouteUID
- _getHUUtilitiesClass
- _objc_enumerationMutation
- _objc_msgSend$addObject:
- _objc_msgSend$address
- _objc_msgSend$connectedDevices
- _objc_msgSend$containsString:
- _objc_msgSend$countByEnumeratingWithState:objects:count:
- _objc_msgSend$currentConfiguration
- _objc_msgSend$currentPickableAudioRoutes
- _objc_msgSend$featureCapability:
- _objc_msgSend$getAACPCapabilityInteger:
- _objc_msgSend$hasPrefix:
- _objc_msgSend$indexOfObjectPassingTest:
- _objc_msgSend$indexesOfObjectsPassingTest:
- _objc_msgSend$isAppleAudioDevice
- _objc_msgSend$isTemporaryPaired
- _objc_msgSend$objectsAtIndexes:
- _objc_msgSend$objectsPassingTest:
- _objc_msgSend$pairedDevices
- _objc_msgSend$productId
- _objc_msgSend$setListeningMode:
- _objc_msgSend$sharedUtilities
- _objc_msgSend$stringByReplacingOccurrencesOfString:withString:
- _objc_msgSend$vendorId
- _objc_retainAutorelease
- _objc_retainAutoreleaseReturnValue
- _paAnyRouteSupportsAudioAccommodations
- _paAvailableBluetoothDevicesSupportingTransparencyAccommodations
- _paBluetoothDeviceSupportsSSL
- _paCurrentBluetoothDeviceSupportingANCAndHeadphoneAccommodations
- _paCurrentBluetoothDeviceSupportingTransparencyAccommodations
- _paCurrentBluetoothDeviceSupportingTransparencyAccommodationsAsync
- _paCurrentBluetoothDeviceSupportingTransparencyAccommodations_CC
- _paCurrentRouteSupportingAudioAccommodations
- _paCurrentRouteSupportingAudioAccommodationsAsync
- _paCurrentRouteSupportingTransparencyAccommodations
- _paCurrentRouteSupportsAudioAccommodations
- _paCurrentRouteSupportsAudioAccommodationsAsync
- _paCurrentRouteSupportsTransparencyAccommodations
- _paHeadphoneRouteAvailable
- _paPairedDeviceSupportsTransparencyAccommodations
- _paPairedDevicesSupportingTransparencyAccommodations
- _paProductsIdentifiersSupportingTransparencyAccommodations
- _paRouteOfSubtypeOrProduct
- _paRoutesOfSubtypeOrProduct
- _paSupportedWirelessRoutes
- _setCurrentDeviceToTransparencyMode
- getHURouteKeyAudioRouteName_HeadphoneSymbolLoc.ptr
- getHURouteKeyAudioRouteName_HeadsetSymbolLoc.ptr
- getHURouteKeyAudioRouteSubTypeSymbolLoc.ptr
- getHURouteKeyRouteCurrentlyPickedSymbolLoc.ptr
- getHURouteKeyRouteNameSymbolLoc.ptr
- getHURouteKeyRouteUID.cold.1
- getHURouteKeyRouteUIDSymbolLoc.ptr
- getHUUtilitiesClass.softClass
- paProductsIdentifiersSupportingTransparencyAccommodations.AudioRouteProductIDs
- paSupportedWirelessRoutes.AudioRouteProductIDs

```
