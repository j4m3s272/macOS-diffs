## CoreBrightness

> `/System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

```diff

-2079.80.77.0.4
-  __TEXT.__text: 0x10b3d0
-  __TEXT.__auth_stubs: 0x1e30
-  __TEXT.__objc_methlist: 0x9b0c
-  __TEXT.__const: 0x11274
-  __TEXT.__gcc_except_tab: 0x1a78
-  __TEXT.__cstring: 0xa874
-  __TEXT.__oslogstring: 0x13a49
+2079.101.1.0.0
+  __TEXT.__text: 0x112620
+  __TEXT.__auth_stubs: 0x1de0
+  __TEXT.__objc_methlist: 0xa30c
+  __TEXT.__const: 0x11894
+  __TEXT.__cstring: 0xac7c
+  __TEXT.__gcc_except_tab: 0x1ad0
+  __TEXT.__oslogstring: 0x14fe9
   __TEXT.__dlopen_cstrs: 0x10d
-  __TEXT.__swift5_typeref: 0x44e
+  __TEXT.__swift5_typeref: 0x430
   __TEXT.__constg_swiftt: 0x190
   __TEXT.__swift5_reflstr: 0x197
   __TEXT.__swift5_assocty: 0x60

   __TEXT.__swift5_proto: 0x6c
   __TEXT.__swift5_types: 0x28
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x38c0
-  __TEXT.__eh_frame: 0x428
-  __TEXT.__objc_classname: 0xe07
-  __TEXT.__objc_methname: 0x12031
-  __TEXT.__objc_methtype: 0x441b
-  __TEXT.__objc_stubs: 0xe7c0
-  __DATA_CONST.__got: 0x4e8
-  __DATA_CONST.__const: 0xe58
-  __DATA_CONST.__objc_classlist: 0x4d8
+  __TEXT.__unwind_info: 0x3ae0
+  __TEXT.__eh_frame: 0x3b0
+  __TEXT.__objc_classname: 0xfd2
+  __TEXT.__objc_methname: 0x1324f
+  __TEXT.__objc_methtype: 0x5074
+  __TEXT.__objc_stubs: 0xf6c0
+  __DATA_CONST.__got: 0x500
+  __DATA_CONST.__const: 0x1030
+  __DATA_CONST.__objc_classlist: 0x520
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x130
+  __DATA_CONST.__objc_protolist: 0x140
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4488
+  __DATA_CONST.__objc_selrefs: 0x4778
   __DATA_CONST.__objc_protorefs: 0x60
-  __DATA_CONST.__objc_superrefs: 0x460
-  __DATA_CONST.__objc_arraydata: 0x778
-  __AUTH_CONST.__auth_got: 0xf30
-  __AUTH_CONST.__auth_ptr: 0x1c8
-  __AUTH_CONST.__const: 0x2540
-  __AUTH_CONST.__cfstring: 0xc2e0
-  __AUTH_CONST.__objc_const: 0x201a8
-  __AUTH_CONST.__objc_intobj: 0x768
+  __DATA_CONST.__objc_superrefs: 0x4b0
+  __DATA_CONST.__objc_arraydata: 0xb18
+  __AUTH_CONST.__auth_got: 0xf08
+  __AUTH_CONST.__auth_ptr: 0x1d8
+  __AUTH_CONST.__const: 0x2630
+  __AUTH_CONST.__cfstring: 0xd000
+  __AUTH_CONST.__objc_const: 0x228e0
+  __AUTH_CONST.__objc_intobj: 0xba0
   __AUTH_CONST.__objc_floatobj: 0x130
-  __AUTH_CONST.__objc_arrayobj: 0x258
-  __AUTH_CONST.__objc_dictobj: 0x3e8
+  __AUTH_CONST.__objc_arrayobj: 0x2a0
+  __AUTH_CONST.__objc_dictobj: 0x488
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH.__objc_data: 0x1130
+  __AUTH.__objc_data: 0xe88
   __AUTH.__data: 0x1a8
-  __DATA.__objc_ivar: 0x13b8
-  __DATA.__data: 0x58ea8
+  __DATA.__objc_ivar: 0x14d8
+  __DATA.__data: 0x58fd8
   __DATA.__bss: 0xfa0
   __DATA.__common: 0x18
-  __DATA_DIRTY.__objc_data: 0x1fe0
+  __DATA_DIRTY.__objc_data: 0x2558
   __DATA_DIRTY.__data: 0x68
-  __DATA_DIRTY.__bss: 0xd0
+  __DATA_DIRTY.__bss: 0xe0
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/CoreDisplay.framework/Versions/A/CoreDisplay
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
+  - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: E345B534-B2E6-306B-A3DD-294655DCEA09
-  Functions: 5564
-  Symbols:   11951
+  UUID: C2271915-D67F-3895-A911-58EF8907C63D
+  Functions: 5823
+  Symbols:   12685
   CStrings:  0
 
Symbols:
+ +[CBSILState sharedInstance]
+ -[BrightnessSequenceQueue dealloc]
+ -[BrightnessUpdate contrastPreservation]
+ -[BrightnessUpdate dealloc]
+ -[BrightnessUpdate setContrastPreservation:]
+ -[CBAABiOSCurveWrapper aab]
+ -[CBAABiOSCurveWrapper copyWithZone:]
+ -[CBAABiOSCurveWrapper dealloc]
+ -[CBAABiOSCurveWrapper description]
+ -[CBAABiOSCurveWrapper initWithAAB:]
+ -[CBAABiOSCurveWrapper resetToGoodCurve]
+ -[CBAABiOSCurveWrapper reset]
+ -[CBAABiOSCurveWrapper transferStateFrom:]
+ -[CBABCurve copyWithZone:]
+ -[CBABCurve initWithConfiguration:andCurvePrefsKey:]
+ -[CBABCurve initWithConfiguration:andCurvePrefsKey:].cold.1
+ -[CBABCurve initWithUUID:andCurvePrefsKey:]
+ -[CBABCurve initWithUUID:vendorID:andProductID:andCurvePrefsKey:]
+ -[CBABCurve reset]
+ -[CBABCurve transferStateFrom:]
+ -[CBAutoBrightnessModuleSKL copyPropertyForKey:].cold.1
+ -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:andRingLight:].cold.3
+ -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:andRingLight:].cold.4
+ -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:andRingLight:].cold.5
+ -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:andRingLight:].cold.6
+ -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:andRingLight:].cold.7
+ -[CBAutoBrightnessModuleSKL storeAllBespokeModeCurvesToPreferences]
+ -[CBAutoBrightnessModuleSKL storeBespokeModeCurveToPreferences:]
+ -[CBAutoBrightnessModuleSKL storeBespokeModeCurveToPreferences:].cold.1
+ -[CBAutoBrightnessModuleSKL storeCurrentBespokeModeCurveToPreferences]
+ -[CBAutoBrightnessModuleSKL storeCurveToPreferences:underKey:]
+ -[CBAutoBrightnessModuleSKL storeCurveToPreferences:underKey:].cold.1
+ -[CBBacklightNode copyMarketingTable]
+ -[CBBacklightNode getBacklightCalibration:]
+ -[CBBacklightNode getGlobalScalarTo:].cold.10
+ -[CBBacklightNode getGlobalScalarTo:].cold.3
+ -[CBBacklightNode getGlobalScalarTo:].cold.4
+ -[CBBacklightNode getGlobalScalarTo:].cold.5
+ -[CBBacklightNode getGlobalScalarTo:].cold.6
+ -[CBBacklightNode getGlobalScalarTo:].cold.7
+ -[CBBacklightNode getGlobalScalarTo:].cold.8
+ -[CBBacklightNode getGlobalScalarTo:].cold.9
+ -[CBBespokeModeBase aab]
+ -[CBBespokeModeBase dealloc]
+ -[CBBespokeModeBase initWithType:andAAB:]
+ -[CBBespokeModeBase setAab:]
+ -[CBBespokeModeBase type]
+ -[CBBespokeModeDefault initWithAAB:]
+ -[CBBespokeModeGame initWithAAB:]
+ -[CBBespokeModeManager currentAAB]
+ -[CBBespokeModeManager currentAAB].cold.1
+ -[CBBespokeModeManager currentAAB].cold.2
+ -[CBBespokeModeManager currentModeType]
+ -[CBBespokeModeManager currentMode]
+ -[CBBespokeModeManager dealloc]
+ -[CBBespokeModeManager executeTransitionToMode:]
+ -[CBBespokeModeManager executeTransitionToMode:].cold.1
+ -[CBBespokeModeManager getModeTransitionRampTime]
+ -[CBBespokeModeManager handleCurveResetToGoodCurve]
+ -[CBBespokeModeManager handleCurveReset]
+ -[CBBespokeModeManager handleGameModeTransitionNotification:withWorkingAAB:]
+ -[CBBespokeModeManager initWithAAB:andInitialMode:]
+ -[CBBespokeModeManager initWithAAB:andInitialMode:].cold.1
+ -[CBBespokeModeManager initWithAAB:andInitialMode:].cold.2
+ -[CBBespokeModeManager initWithAAB:andInitialMode:].cold.3
+ -[CBBespokeModeManager initWithAAB:andInitialMode:].cold.4
+ -[CBBespokeModeManager initWithAAB:andInitialMode:].cold.5
+ -[CBBespokeModeManager initWithAAB:andInitialMode:].cold.6
+ -[CBBespokeModeManager initWithAAB:andInitialMode:].cold.7
+ -[CBBespokeModeManager initializeRampTimesFromPreferences]
+ -[CBBespokeModeManager initializeRampTimesFromPreferences].cold.1
+ -[CBBespokeModeManager loadCurrentModeAABToWorkingAAB:]
+ -[CBBespokeModeManager modeOfType:]
+ -[CBBespokeModeManager modeToString:]
+ -[CBBespokeModeManager previousModeType]
+ -[CBBespokeModeManager previousMode]
+ -[CBBespokeModeManager registerDefaultModesWithAAB:]
+ -[CBBespokeModeManager registerMode:]
+ -[CBBespokeModeManager registeredModeTypes]
+ -[CBBespokeModeManager registeredModes]
+ -[CBBespokeModeManager saveWorkingAAB:toMode:]
+ -[CBBespokeModeManager saveWorkingAABToCurrentMode:]
+ -[CBBespokeModeManager setCustomRampTimeGameModeEntry:]
+ -[CBBespokeModeManager setCustomRampTimeGameModeEntry:].cold.1
+ -[CBBespokeModeManager setCustomRampTimeGameModeExit:]
+ -[CBBespokeModeManager setCustomRampTimeGameModeExit:].cold.1
+ -[CBBespokeModeManager transitionToMode:withWorkingAAB:]
+ -[CBBespokeModeManager transitionToMode:withWorkingAAB:].cold.1
+ -[CBBootArgsConfigProvider loadData:toDestination:]
+ -[CBBootArgsConfigProvider loadUint16Array:toDestination:]
+ -[CBBrightnessProxySKL setIndicatorBrightness:]
+ -[CBBrightnessProxySKL setIndicatorBrightnessLimit:]
+ -[CBColorModuleShared setFirstSampleNoColor]
+ -[CBCombinedConfigProvider loadData:toDestination:]
+ -[CBCombinedConfigProvider loadData:toDestination:].cold.1
+ -[CBCombinedConfigProvider loadUint16Array:toDestination:]
+ -[CBCombinedConfigProvider loadUint16Array:toDestination:].cold.1
+ -[CBDictConfigProvider loadData:toDestination:]
+ -[CBDictConfigProvider loadUint16Array:toDestination:]
+ -[CBDisplayContainerSKL _setContainerProperty:forKey:].cold.2
+ -[CBDisplayContainerSKL _setContainerProperty:forKey:].cold.3
+ -[CBDisplayContainerSKL setupBrightnessModules].cold.2
+ -[CBDisplayContainerSKL setupBrightnessModules].cold.3
+ -[CBDisplayModuleSKL initialiseIndicatorBrightnessModule]
+ -[CBDisplayModuleSKL requestIndicatorBrightnessRampStop]
+ -[CBDisplayModuleSKL requestIndicatorBrightnessRampStop].cold.1
+ -[CBDisplayModuleSKL requestIndicatorBrightnessRamp]
+ -[CBDisplayModuleiOS initWithBacklight:andContext:].cold.6
+ -[CBIndicatorAnalyticsModule copyPropertyForKey:]
+ -[CBIndicatorAnalyticsModule copyPropertyForKey:withParameter:]
+ -[CBIndicatorAnalyticsModule dealloc]
+ -[CBIndicatorAnalyticsModule handleNotificationForKey:withProperty:]
+ -[CBIndicatorAnalyticsModule indicatorStatsTimerCallback]
+ -[CBIndicatorAnalyticsModule initWithQueue:andIndicatorModule:]
+ -[CBIndicatorAnalyticsModule initWithQueue:andIndicatorModule:andDDFactorMapping:andLuxMapping:andNitsMapping:andDDFactorEdges:andLuxEdges:andNitsEdges:andTimerIntervalMs:]
+ -[CBIndicatorAnalyticsModule initWithQueue:andIndicatorModule:andDDFactorMapping:andLuxMapping:andNitsMapping:andDDFactorEdges:andLuxEdges:andNitsEdges:andTimerIntervalMs:].cold.1
+ -[CBIndicatorAnalyticsModule setProperty:forKey:]
+ -[CBIndicatorAnalyticsModule startTimer]
+ -[CBIndicatorAnalyticsModule start]
+ -[CBIndicatorAnalyticsModule stopTimer]
+ -[CBIndicatorAnalyticsModule stop]
+ -[CBIndicatorAnalyticsModule submit]
+ -[CBIndicatorBrightnessModule addHIDServiceClient:]
+ -[CBIndicatorBrightnessModule calculate20JNDContrastIndicatorForSDRBrightness:andLux:]
+ -[CBIndicatorBrightnessModule calculate22JNDContrastIndicatorForSDRBrightness:andLux:]
+ -[CBIndicatorBrightnessModule calculate60JNDContrastIndicatorForSDRBrightness:andLux:]
+ -[CBIndicatorBrightnessModule calculateJumpTargetForFastStart]
+ -[CBIndicatorBrightnessModule copyPropertyForKey:]
+ -[CBIndicatorBrightnessModule copyPropertyForKey:withParameter:]
+ -[CBIndicatorBrightnessModule currentDigitalDimmingFactor]
+ -[CBIndicatorBrightnessModule currentIndicatorBrightness]
+ -[CBIndicatorBrightnessModule currentUIBrightness]
+ -[CBIndicatorBrightnessModule dealloc]
+ -[CBIndicatorBrightnessModule determineJumpTarget]
+ -[CBIndicatorBrightnessModule endRamp]
+ -[CBIndicatorBrightnessModule forceBrightnessTransaction]
+ -[CBIndicatorBrightnessModule forceBrightnessTransaction].cold.1
+ -[CBIndicatorBrightnessModule handleHIDEvent:from:]
+ -[CBIndicatorBrightnessModule handleHIDEvent:from:].cold.1
+ -[CBIndicatorBrightnessModule handleHIDEvent:from:].cold.2
+ -[CBIndicatorBrightnessModule handleHIDEvent:from:].cold.3
+ -[CBIndicatorBrightnessModule handleNotificationForKey:withProperty:]
+ -[CBIndicatorBrightnessModule handleRampDecisionForTargetIB:indicatorUpdatedOutsideOfRamp:]
+ -[CBIndicatorBrightnessModule indicatorBrightnessFollowsMIB]
+ -[CBIndicatorBrightnessModule initWithQueue:min:max:andContrastBoostMax:]
+ -[CBIndicatorBrightnessModule initWithQueue:min:max:contrastBoostMax:andFrameInfoProvider:]
+ -[CBIndicatorBrightnessModule initWithQueue:min:max:contrastBoostMax:frameInfoProvider:andCurrentTimeFunction:]
+ -[CBIndicatorBrightnessModule isEXBrightDispatching]
+ -[CBIndicatorBrightnessModule isRampRunning]
+ -[CBIndicatorBrightnessModule jumpTo:]
+ -[CBIndicatorBrightnessModule processTransaction]
+ -[CBIndicatorBrightnessModule rampTo:]
+ -[CBIndicatorBrightnessModule rampTo:indicatorUpdatedOutsideOfRamp:]
+ -[CBIndicatorBrightnessModule rampTo:indicatorUpdatedOutsideOfRamp:].cold.1
+ -[CBIndicatorBrightnessModule rampTo:indicatorUpdatedOutsideOfRamp:].cold.2
+ -[CBIndicatorBrightnessModule rampTo:indicatorUpdatedOutsideOfRamp:].cold.3
+ -[CBIndicatorBrightnessModule rampTo:indicatorUpdatedOutsideOfRamp:].cold.4
+ -[CBIndicatorBrightnessModule rampTo:indicatorUpdatedOutsideOfRamp:].cold.5
+ -[CBIndicatorBrightnessModule removeHIDServiceClient:]
+ -[CBIndicatorBrightnessModule sendRampFinishedNotificationAOD]
+ -[CBIndicatorBrightnessModule sendRampFinishedNotificationActive]
+ -[CBIndicatorBrightnessModule sendRampFinishedNotification]
+ -[CBIndicatorBrightnessModule sendRampIsRunningNotificationAOD]
+ -[CBIndicatorBrightnessModule sendRampIsRunningNotificationActive]
+ -[CBIndicatorBrightnessModule sendRampIsRunningNotificationActive].cold.1
+ -[CBIndicatorBrightnessModule sendRampIsRunningNotification]
+ -[CBIndicatorBrightnessModule setAppliedHeadroom:]
+ -[CBIndicatorBrightnessModule setAppliedHeadroom:].cold.1
+ -[CBIndicatorBrightnessModule setLux:]
+ -[CBIndicatorBrightnessModule setLux:].cold.1
+ -[CBIndicatorBrightnessModule setMinimumIndicatorBrightness:]
+ -[CBIndicatorBrightnessModule setMinimumIndicatorBrightness:].cold.1
+ -[CBIndicatorBrightnessModule setProperty:forKey:]
+ -[CBIndicatorBrightnessModule setProperty:forKey:].cold.1
+ -[CBIndicatorBrightnessModule setProperty:forKey:].cold.2
+ -[CBIndicatorBrightnessModule setRampSpeed:]
+ -[CBIndicatorBrightnessModule setRampSpeed:].cold.1
+ -[CBIndicatorBrightnessModule setSDRBrightness:]
+ -[CBIndicatorBrightnessModule setSDRBrightness:].cold.1
+ -[CBIndicatorBrightnessModule setSilEnabled:]
+ -[CBIndicatorBrightnessModule setSilState:]
+ -[CBIndicatorBrightnessModule setSilState:].cold.1
+ -[CBIndicatorBrightnessModule setSilState:].cold.2
+ -[CBIndicatorBrightnessModule shortcutRamp]
+ -[CBIndicatorBrightnessModule shouldJumpToMIB]
+ -[CBIndicatorBrightnessModule startMonitoringForRTPLC]
+ -[CBIndicatorBrightnessModule start]
+ -[CBIndicatorBrightnessModule stopMonitoringForRTPLC]
+ -[CBIndicatorBrightnessModule stop]
+ -[CBIndicatorBrightnessModule updateMaxContrastBoostedBrightness:]
+ -[CBIndicatorBrightnessModule updateMaxContrastBoostedBrightnessGated:]
+ -[CBIndicatorBrightnessModule updateRamp]
+ -[CBIndicatorBrightnessModule updateRamp].cold.1
+ -[CBIndicatorBrightnessModule updateRamp].cold.2
+ -[CBIndicatorBrightnessModule updateRamp].cold.3
+ -[CBSILState SILStateString]
+ -[CBSILState SILState]
+ -[CBSILState dealloc]
+ -[CBSILState init]
+ -[CBSILState isSILActive]
+ -[CBSILState setSILState:]
+ -[CBSliderCommitTelemetryMacOS cancelTelemetryPublishDelayTimer]
+ -[CBSliderCommitTelemetryMacOS copyPropertyForKey:]
+ -[CBSliderCommitTelemetryMacOS copyPropertyForKey:withParameter:]
+ -[CBSliderCommitTelemetryMacOS dealloc]
+ -[CBSliderCommitTelemetryMacOS fillEntry:withTimestamp:andAABUpdateReason:]
+ -[CBSliderCommitTelemetryMacOS getLastFilledEntry]
+ -[CBSliderCommitTelemetryMacOS getNextEntryAndAdvanceBufferIndex]
+ -[CBSliderCommitTelemetryMacOS handleNotificationForKey:withProperty:]
+ -[CBSliderCommitTelemetryMacOS initWithQueue:andDisplayContainer:andVariant:]
+ -[CBSliderCommitTelemetryMacOS initWithQueue:andDisplayContainer:andVariant:].cold.1
+ -[CBSliderCommitTelemetryMacOS initWithQueue:andDisplayContainer:andVariant:].cold.2
+ -[CBSliderCommitTelemetryMacOS logAllFilledEntries]
+ -[CBSliderCommitTelemetryMacOS reportCommit:]
+ -[CBSliderCommitTelemetryMacOS sendNotificationForKey:withValue:]
+ -[CBSliderCommitTelemetryMacOS setProperty:forKey:]
+ -[CBSliderCommitTelemetryMacOS sliderInfoToNSDictionary:]
+ -[CBSliderCommitTelemetryMacOS start]
+ -[CBSliderCommitTelemetryMacOS stop]
+ -[TMDisplayModule dealloc]
+ CBU_IsSecureIndicatorSupported.cold.1
+ CBU_IsSecureIndicatorSupported.onceToken
+ CBU_IsSecureIndicatorSupported.supported
+ DisplayCreateWithCapabilitiesAndID.cold.1
+ DisplayCreateWithCapabilitiesAndID.cold.2
+ GCC_except_table117
+ GCC_except_table128
+ GCC_except_table134
+ GCC_except_table189
+ GCC_except_table190
+ GCC_except_table192
+ GCC_except_table221
+ GCC_except_table236
+ GCC_except_table59
+ GCC_except_table63
+ GCC_except_table73
+ GCC_except_table82
+ GCC_except_table91
+ GCC_except_table94
+ OBJC_IVAR_$_BrightnessUpdate._contrastPreservation
+ OBJC_IVAR_$_CBAABiOSCurveWrapper._aab
+ OBJC_IVAR_$_CBABCurve._curvePrefsKey
+ OBJC_IVAR_$_CBAutoBrightnessModuleSKL._bespokeEnabled
+ OBJC_IVAR_$_CBAutoBrightnessModuleSKL._bespokeManager
+ OBJC_IVAR_$_CBAutoBrightnessModuleSKL._gameModeState
+ OBJC_IVAR_$_CBAutoBrightnessModuleSKL._gameModeToken
+ OBJC_IVAR_$_CBBespokeModeBase._aab
+ OBJC_IVAR_$_CBBespokeModeBase._type
+ OBJC_IVAR_$_CBBespokeModeManager._activeTransitionRampTime
+ OBJC_IVAR_$_CBBespokeModeManager._currentModeType
+ OBJC_IVAR_$_CBBespokeModeManager._logHandle
+ OBJC_IVAR_$_CBBespokeModeManager._modes
+ OBJC_IVAR_$_CBBespokeModeManager._previousModeType
+ OBJC_IVAR_$_CBBespokeModeManager._rampTimeGameModeEntry
+ OBJC_IVAR_$_CBBespokeModeManager._rampTimeGameModeExit
+ OBJC_IVAR_$_CBDisplayContainerSKL._sliderCommitTelemetryModule
+ OBJC_IVAR_$_CBDisplayModuleSKL._indicatorBrightnessModule
+ OBJC_IVAR_$_CBDisplayModuleiOS._indicatorBrightnessModule
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._ddFactorEdgeMapping
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._indicatorModule
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._lastSessionDuration
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._luxEdgeMapping
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._nitsEdgeMapping
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._sessionStart
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._stats
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._timer
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._timerIntervalMs
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._timerIsSuspended
+ OBJC_IVAR_$_CBIndicatorAnalyticsModule._trustedLux
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._aodOn
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._contentHeadroom
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._contrastIndicatorEnabled
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._currentIndicatorBrightness
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._currentTimeFunction
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._enforceMIB
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._firstMIBReceived
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._forcedBrightnessUpdate
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._frameInfoProvider
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._hdrContent
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._indicatorBrightnessFollowsMIB
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._jumpOnRestart
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._lastAppliedDimmingFactor
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._lastReportedUIBrightness
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._lastSILOffTimestampUs
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._lastSILOnTimestampUs
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._logHandle
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._lux
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._maxBrightness
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._maxContrastBoostedBrightness
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._mib
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._mibAnalytics
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._mibCompensationFactor
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._mibServices
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._minBrightness
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._nextUpdate
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._notificationBlock
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._ramp
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._rampSpeed
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._rtplcApplied
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._rtplcCap
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._rtplcMonitoring
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._sdrBrightness
+ OBJC_IVAR_$_CBIndicatorBrightnessModule._targetIndicatorBrightness
+ OBJC_IVAR_$_CBSILState._SILState
+ OBJC_IVAR_$_CBSliderCommitTelemetryMacOS._bufferEntriesFilled
+ OBJC_IVAR_$_CBSliderCommitTelemetryMacOS._bufferIndex
+ OBJC_IVAR_$_CBSliderCommitTelemetryMacOS._bufferLogHandle
+ OBJC_IVAR_$_CBSliderCommitTelemetryMacOS._displayContainer
+ OBJC_IVAR_$_CBSliderCommitTelemetryMacOS._entryBuffer
+ OBJC_IVAR_$_CBSliderCommitTelemetryMacOS._initialAABStateUpdateArrived
+ OBJC_IVAR_$_CBSliderCommitTelemetryMacOS._loggingQueue
+ OBJC_IVAR_$_CBSliderCommitTelemetryMacOS._telemetryPublishDelaySeconds
+ OBJC_IVAR_$_CBSliderCommitTelemetryMacOS._telemetryPublishDelayTimer
+ _CBU_IsBespokeEnabled
+ _CBU_IsBespokeSupported
+ _CBU_IsSecureIndicatorSupported
+ _OBJC_CLASS_$_CBAABiOSCurveWrapper
+ _OBJC_CLASS_$_CBBespokeModeBase
+ _OBJC_CLASS_$_CBBespokeModeDefault
+ _OBJC_CLASS_$_CBBespokeModeGame
+ _OBJC_CLASS_$_CBBespokeModeManager
+ _OBJC_CLASS_$_CBIndicatorAnalyticsModule
+ _OBJC_CLASS_$_CBIndicatorBrightnessModule
+ _OBJC_CLASS_$_CBSILState
+ _OBJC_CLASS_$_CBSliderCommitTelemetryMacOS
+ _OBJC_CLASS_$_NSTimeZone
+ _OBJC_METACLASS_$_CBAABiOSCurveWrapper
+ _OBJC_METACLASS_$_CBBespokeModeBase
+ _OBJC_METACLASS_$_CBBespokeModeDefault
+ _OBJC_METACLASS_$_CBBespokeModeGame
+ _OBJC_METACLASS_$_CBBespokeModeManager
+ _OBJC_METACLASS_$_CBIndicatorAnalyticsModule
+ _OBJC_METACLASS_$_CBIndicatorBrightnessModule
+ _OBJC_METACLASS_$_CBSILState
+ _OBJC_METACLASS_$_CBSliderCommitTelemetryMacOS
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_30
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ _SLSGetAppearanceThemeLegacy
+ _Z25mach_time_to_microsecondsy.cold.1
+ _ZN4AABC25scheduleWithDispatchQueueEPU28objcproto17OS_dispatch_queue8NSObject.cold.4
+ __25-[CBSBIM startMonitoring]_block_invoke.61
+ __30-[CBDisplayContainerSKL start]_block_invoke.33
+ __30-[CBDisplayContainerSKL start]_block_invoke.33.cold.1
+ __34-[TMDisplayModule setupNextUpdate]_block_invoke.269
+ __41-[CBDisplayContainerSKL setupColorModule]_block_invoke.187
+ __41-[CBDisplayContainerSKL setupColorModule]_block_invoke.190
+ __44-[CBDisplayContainerSKL copyPropertyForKey:]_block_invoke.143
+ __44-[CBDisplayContainerSKL copyPropertyForKey:]_block_invoke_2.144
+ __44-[CBDisplayContainerSKL setProperty:forKey:]_block_invoke.124
+ __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.204
+ __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.206
+ __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.209
+ __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.209.cold.1
+ __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke_2.207
+ __51-[CBDisplayModuleiOS initWithBacklight:andContext:]_block_invoke.33
+ __51-[CBDisplayModuleiOS initWithBacklight:andContext:]_block_invoke_2.34
+ __52-[CBDisplayModuleiOS handleDisplayBrightnessUpdate:]_block_invoke.370
+ __52-[CBIndicatorBrightnessModule isEXBrightDispatching]_block_invoke.cold.1
+ __54-[CBIndicatorBrightnessModule startMonitoringForRTPLC]_block_invoke.67
+ __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.539
+ __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.539.cold.1
+ __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.547
+ __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.547.cold.1
+ __DisplaySetLogicalBrightnessLegacy.cold.5
+ __DisplaySetProperty_block_invoke.496
+ __OBJC_$_CLASS_METHODS_CBSILState
+ __OBJC_$_INSTANCE_METHODS_CBAABiOSCurveWrapper
+ __OBJC_$_INSTANCE_METHODS_CBBespokeModeBase
+ __OBJC_$_INSTANCE_METHODS_CBBespokeModeDefault
+ __OBJC_$_INSTANCE_METHODS_CBBespokeModeGame
+ __OBJC_$_INSTANCE_METHODS_CBBespokeModeManager
+ __OBJC_$_INSTANCE_METHODS_CBIndicatorAnalyticsModule
+ __OBJC_$_INSTANCE_METHODS_CBIndicatorBrightnessModule
+ __OBJC_$_INSTANCE_METHODS_CBSILState
+ __OBJC_$_INSTANCE_METHODS_CBSliderCommitTelemetryMacOS
+ __OBJC_$_INSTANCE_VARIABLES_CBAABiOSCurveWrapper
+ __OBJC_$_INSTANCE_VARIABLES_CBBespokeModeBase
+ __OBJC_$_INSTANCE_VARIABLES_CBBespokeModeManager
+ __OBJC_$_INSTANCE_VARIABLES_CBIndicatorAnalyticsModule
+ __OBJC_$_INSTANCE_VARIABLES_CBIndicatorBrightnessModule
+ __OBJC_$_INSTANCE_VARIABLES_CBSILState
+ __OBJC_$_INSTANCE_VARIABLES_CBSliderCommitTelemetryMacOS
+ __OBJC_$_PROP_LIST_CBAABiOSCurveWrapper
+ __OBJC_$_PROP_LIST_CBBespokeMode
+ __OBJC_$_PROP_LIST_CBBespokeModeBase
+ __OBJC_$_PROP_LIST_CBIndicatorAnalyticsModule
+ __OBJC_$_PROP_LIST_CBIndicatorBrightnessModule
+ __OBJC_$_PROP_LIST_CBSILState
+ __OBJC_$_PROP_LIST_CBSliderCommitTelemetryMacOS
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CBAABCurveProtocol
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CBBespokeMode
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_CBAABCurveProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CBAABCurveProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CBBespokeMode
+ __OBJC_$_PROTOCOL_REFS_CBAABCurveProtocol
+ __OBJC_$_PROTOCOL_REFS_CBBespokeMode
+ __OBJC_CLASS_PROTOCOLS_$_CBAABiOSCurveWrapper
+ __OBJC_CLASS_PROTOCOLS_$_CBABCurve
+ __OBJC_CLASS_PROTOCOLS_$_CBBespokeModeBase
+ __OBJC_CLASS_PROTOCOLS_$_CBIndicatorAnalyticsModule
+ __OBJC_CLASS_PROTOCOLS_$_CBIndicatorBrightnessModule
+ __OBJC_CLASS_PROTOCOLS_$_CBSliderCommitTelemetryMacOS
+ __OBJC_CLASS_RO_$_CBAABiOSCurveWrapper
+ __OBJC_CLASS_RO_$_CBBespokeModeBase
+ __OBJC_CLASS_RO_$_CBBespokeModeDefault
+ __OBJC_CLASS_RO_$_CBBespokeModeGame
+ __OBJC_CLASS_RO_$_CBBespokeModeManager
+ __OBJC_CLASS_RO_$_CBIndicatorAnalyticsModule
+ __OBJC_CLASS_RO_$_CBIndicatorBrightnessModule
+ __OBJC_CLASS_RO_$_CBSILState
+ __OBJC_CLASS_RO_$_CBSliderCommitTelemetryMacOS
+ __OBJC_LABEL_PROTOCOL_$_CBAABCurveProtocol
+ __OBJC_LABEL_PROTOCOL_$_CBBespokeMode
+ __OBJC_METACLASS_RO_$_CBAABiOSCurveWrapper
+ __OBJC_METACLASS_RO_$_CBBespokeModeBase
+ __OBJC_METACLASS_RO_$_CBBespokeModeDefault
+ __OBJC_METACLASS_RO_$_CBBespokeModeGame
+ __OBJC_METACLASS_RO_$_CBBespokeModeManager
+ __OBJC_METACLASS_RO_$_CBIndicatorAnalyticsModule
+ __OBJC_METACLASS_RO_$_CBIndicatorBrightnessModule
+ __OBJC_METACLASS_RO_$_CBSILState
+ __OBJC_METACLASS_RO_$_CBSliderCommitTelemetryMacOS
+ __OBJC_PROTOCOL_$_CBAABCurveProtocol
+ __OBJC_PROTOCOL_$_CBBespokeMode
+ __Z15nextBufferIndexmm
+ __Z17localizeTimestampx
+ __Z19previousBufferIndexm
+ __Z25mach_time_to_microsecondsy
+ __ZL29aabUpdateStrategyTypeToString23CBAABUpdateStrategyType
+ __ZN14CoreBrightnessL11sbimLimits1E
+ __ZN3AABaSERKS_
+ __ZN4AABC30createOutlierRemovalDictionaryEPN3AAB24OutlierRemovalParametersE
+ __ZN4AABC32readOutlierRemovalFromDictionaryEPK14__CFDictionaryPN3AAB24OutlierRemovalParametersE
+ __ZNKSt3__110__val_exprINS_9_BinaryOpINS_7greaterIfEENS_8valarrayIfEES5_EEE3maxB9nqe210106Ev
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIfEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE16__init_with_sizeB9nqe210106IPfS5_EEvT_T0_m
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE18__assign_with_sizeB9nqe210106IPfS5_EEvT_T0_l
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE9push_backB9nqe210106EOf
+ __ZNSt3__16vectorIfNS_9allocatorIfEEE9push_backB9nqe210106ERKf
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___172-[CBIndicatorAnalyticsModule initWithQueue:andIndicatorModule:andDDFactorMapping:andLuxMapping:andNitsMapping:andDDFactorEdges:andLuxEdges:andNitsEdges:andTimerIntervalMs:]_block_invoke
+ ___28+[CBSILState sharedInstance]_block_invoke
+ ___36-[CBIndicatorAnalyticsModule submit]_block_invoke
+ ___36-[CBIndicatorAnalyticsModule submit]_block_invoke_2
+ ___36-[CBSliderCommitTelemetryMacOS stop]_block_invoke
+ ___45-[CBIndicatorBrightnessModule setSilEnabled:]_block_invoke
+ ___49-[CBIndicatorBrightnessModule processTransaction]_block_invoke
+ ___52-[CBDisplayModuleSKL requestIndicatorBrightnessRamp]_block_invoke
+ ___52-[CBIndicatorBrightnessModule isEXBrightDispatching]_block_invoke
+ ___54-[CBIndicatorBrightnessModule startMonitoringForRTPLC]_block_invoke
+ ___57-[CBDisplayModuleSKL initialiseIndicatorBrightnessModule]_block_invoke
+ ___65-[CBSliderCommitTelemetryMacOS sendNotificationForKey:withValue:]_block_invoke
+ ___66-[CBIndicatorBrightnessModule updateMaxContrastBoostedBrightness:]_block_invoke
+ ___70-[CBSliderCommitTelemetryMacOS handleNotificationForKey:withProperty:]_block_invoke
+ ___70-[CBSliderCommitTelemetryMacOS handleNotificationForKey:withProperty:]_block_invoke_2
+ ___73-[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:andRingLight:]_block_invoke
+ ___CBU_IsSecureIndicatorSupported_block_invoke
+ ___ZN4AABC25scheduleWithDispatchQueueEPU28objcproto17OS_dispatch_queue8NSObject_block_invoke.383
+ ___ZN4AABC25scheduleWithDispatchQueueEPU28objcproto17OS_dispatch_queue8NSObject_block_invoke.383.cold.1
+ ____DisplayUpdateSlider_block_invoke.796
+ ____DisplayUpdateSlider_block_invoke.798
+ ___block_descriptor_33_e15_v32?08Q16^B24l
+ ___block_descriptor_40_e26_"NSMutableDictionary"8?0l
+ ___block_descriptor_48_e8_32o40o_e66_v64?0Q8Q16Q24"NSString"32"NSString"40"NSString"48"NSNumber"56l
+ ___block_descriptor_48_e8_32o40r_e8_v12?0i8l
+ ___block_descriptor_48_e8_32r40r_e11_v24?0816l
+ ___block_descriptor_80_e8_32o40o48o56o64o72o_e19_"NSDictionary"8?0l
+ ___block_descriptor_80_e8_32o40r_e5_v8?0l
+ ___copy_helper_block_e8_32o40o48o56o64o72o
+ ___destroy_helper_block_e8_32o40o48o56o64o72o
+ __block_descriptor_tmp.106
+ __block_descriptor_tmp.79
+ __block_descriptor_tmp.93
+ __block_descriptor_tmp.97
+ __block_literal_global.108
+ __block_literal_global.114
+ __block_literal_global.469
+ __block_literal_global.542
+ __block_literal_global.565
+ __block_literal_global.81
+ __block_literal_global.95
+ _aabUpdateStrategyTypeToString
+ _bespokeEnabled
+ _dispatch_suspend
+ _index_for_value_uint32
+ _kCBPAABBmin
+ _kCBPAABFirstPaneltypeIndex
+ _kCBPAABINominal
+ _kCBPAABIThreshold
+ _kCBPAABPABIndex
+ _kCBPAABPabScalerIndex
+ _kCBPAABSlope
+ _kCFAbsoluteTimeIntervalSince1970
+ _kIODisplayCurrentForMaxBacklightKey
+ _kIODisplayCurrentForMidBacklightKey
+ _kIODisplayHardwareMaxCurrentKey
+ _kIODisplayPanelMaxBrightnessKey
+ _kIODisplayPanelMidBrightnessKey
+ _kIODisplayPanelMinBrightnessKey
+ _kIODisplayPanelmA2NitsScaleFactor
+ _kIODisplayProductMaxBrightnessKey
+ _kIODisplayProductMidBrightnessKey
+ _kIODisplayProductMinBrightnessKey
+ _log2
+ _mach_time_now_in_microseconds
+ _notify_register_check
+ _objc_msgSend$SILState
+ _objc_msgSend$SILStateString
+ _objc_msgSend$UUID
+ _objc_msgSend$aab
+ _objc_msgSend$acknowledgePowerBudget:forClientId:error:
+ _objc_msgSend$calculate20JNDContrastIndicatorForSDRBrightness:andLux:
+ _objc_msgSend$calculate22JNDContrastIndicatorForSDRBrightness:andLux:
+ _objc_msgSend$calculate60JNDContrastIndicatorForSDRBrightness:andLux:
+ _objc_msgSend$calculateJumpTargetForFastStart
+ _objc_msgSend$cancelTelemetryPublishDelayTimer
+ _objc_msgSend$clientId
+ _objc_msgSend$contrastPreservation
+ _objc_msgSend$copyMarketingTable
+ _objc_msgSend$copyPowerBudgetForRequest:forClient:error:
+ _objc_msgSend$currentAAB
+ _objc_msgSend$currentBrightness
+ _objc_msgSend$currentDigitalDimmingFactor
+ _objc_msgSend$currentIndicatorBrightness
+ _objc_msgSend$currentMode
+ _objc_msgSend$currentModeType
+ _objc_msgSend$currentUIBrightness
+ _objc_msgSend$determineJumpTarget
+ _objc_msgSend$dict
+ _objc_msgSend$endRamp
+ _objc_msgSend$executeTransitionToMode:
+ _objc_msgSend$fillEntry:withTimestamp:andAABUpdateReason:
+ _objc_msgSend$finishRamp
+ _objc_msgSend$forceBrightnessTransaction
+ _objc_msgSend$getBacklightCalibration:
+ _objc_msgSend$getModeTransitionRampTime
+ _objc_msgSend$getNextEntryAndAdvanceBufferIndex
+ _objc_msgSend$handleCurveReset
+ _objc_msgSend$handleCurveResetToGoodCurve
+ _objc_msgSend$handleGameModeTransitionNotification:withWorkingAAB:
+ _objc_msgSend$handleRampDecisionForTargetIB:indicatorUpdatedOutsideOfRamp:
+ _objc_msgSend$indicatorBrightnessFollowsMIB
+ _objc_msgSend$indicatorStatsTimerCallback
+ _objc_msgSend$initWithAAB:
+ _objc_msgSend$initWithAAB:andInitialMode:
+ _objc_msgSend$initWithConfiguration:andCurvePrefsKey:
+ _objc_msgSend$initWithFirstDim:andSecondDim:andThirdDim:
+ _objc_msgSend$initWithPlatform:andAgent:
+ _objc_msgSend$initWithQueue:andDisplayContainer:andVariant:
+ _objc_msgSend$initWithQueue:andIndicatorModule:
+ _objc_msgSend$initWithQueue:andIndicatorModule:andDDFactorMapping:andLuxMapping:andNitsMapping:andDDFactorEdges:andLuxEdges:andNitsEdges:andTimerIntervalMs:
+ _objc_msgSend$initWithQueue:min:max:andContrastBoostMax:
+ _objc_msgSend$initWithQueue:min:max:contrastBoostMax:andFrameInfoProvider:
+ _objc_msgSend$initWithQueue:min:max:contrastBoostMax:frameInfoProvider:andCurrentTimeFunction:
+ _objc_msgSend$initWithStartingBrightness:targetBrightness:rampSpeed:andCurrentTime:
+ _objc_msgSend$initWithUUID:vendorID:andProductID:andCurvePrefsKey:
+ _objc_msgSend$initialiseIndicatorBrightnessModule
+ _objc_msgSend$initializeRampTimesFromPreferences
+ _objc_msgSend$insertNewEternalRampFrequency:startRamp:identifier:progressCallback:
+ _objc_msgSend$isCPMSSupported
+ _objc_msgSend$isEXBrightDispatching
+ _objc_msgSend$isRampRunning
+ _objc_msgSend$isSILActive
+ _objc_msgSend$jumpTo:
+ _objc_msgSend$loadCurrentModeAABToWorkingAAB:
+ _objc_msgSend$loadUint16Array:toDestination:
+ _objc_msgSend$localTimeZone
+ _objc_msgSend$logAllFilledEntries
+ _objc_msgSend$modeOfType:
+ _objc_msgSend$modeToString:
+ _objc_msgSend$nitsFromWatts:controlRange:forClient:
+ _objc_msgSend$processTransaction
+ _objc_msgSend$pushNumberWeighted:withWeight:forFirstDimValue:andSecondDimValue:
+ _objc_msgSend$rampTo:indicatorUpdatedOutsideOfRamp:
+ _objc_msgSend$registerClientWithDescription:error:
+ _objc_msgSend$registerDefaultModesWithAAB:
+ _objc_msgSend$registerMode:
+ _objc_msgSend$registeredModeTypes
+ _objc_msgSend$registeredModes
+ _objc_msgSend$reportCommit:
+ _objc_msgSend$requestIndicatorBrightnessRamp
+ _objc_msgSend$requestIndicatorBrightnessRampStop
+ _objc_msgSend$resetToGoodCurve
+ _objc_msgSend$saveWorkingAAB:toMode:
+ _objc_msgSend$saveWorkingAABToCurrentMode:
+ _objc_msgSend$secondsFromGMT
+ _objc_msgSend$sendRampFinishedNotification
+ _objc_msgSend$sendRampFinishedNotificationAOD
+ _objc_msgSend$sendRampFinishedNotificationActive
+ _objc_msgSend$sendRampIsRunningNotification
+ _objc_msgSend$sendRampIsRunningNotificationAOD
+ _objc_msgSend$sendRampIsRunningNotificationActive
+ _objc_msgSend$setAab:
+ _objc_msgSend$setAppliedHeadroom:
+ _objc_msgSend$setClientId:
+ _objc_msgSend$setCustomRampTimeGameModeEntry:
+ _objc_msgSend$setCustomRampTimeGameModeExit:
+ _objc_msgSend$setFirstSampleNoColor
+ _objc_msgSend$setGetCurrentPower:
+ _objc_msgSend$setIsContinuous:
+ _objc_msgSend$setLimit:
+ _objc_msgSend$setMinimumIndicatorBrightness:
+ _objc_msgSend$setNotificationCallback:
+ _objc_msgSend$setPowerBudgetUpdateMinimumPeriod:
+ _objc_msgSend$setPowerLevels:
+ _objc_msgSend$setRampSpeed:
+ _objc_msgSend$setSILState:
+ _objc_msgSend$setSdr:
+ _objc_msgSend$setSilEnabled:
+ _objc_msgSend$setSilState:
+ _objc_msgSend$sharedCPMSAgent
+ _objc_msgSend$shortcutRamp
+ _objc_msgSend$shouldJumpToMIB
+ _objc_msgSend$sliderInfoToNSDictionary:
+ _objc_msgSend$startMonitoringForRTPLC
+ _objc_msgSend$startTimer
+ _objc_msgSend$stopMonitoringForRTPLC
+ _objc_msgSend$storeAllBespokeModeCurvesToPreferences
+ _objc_msgSend$storeBespokeModeCurveToPreferences:
+ _objc_msgSend$storeCurrentBespokeModeCurveToPreferences
+ _objc_msgSend$storeCurveToPreferences:underKey:
+ _objc_msgSend$supportedBudgets
+ _objc_msgSend$timeOfLastUpdate
+ _objc_msgSend$transferStateFrom:
+ _objc_msgSend$transitionToMode:withWorkingAAB:
+ _objc_msgSend$updateMaxContrastBoostedBrightness:
+ _objc_msgSend$updateMaxContrastBoostedBrightnessGated:
+ _objc_msgSend$updateRampWithTimestamp:
+ _objc_msgSend$userSliderCommit:
+ _objc_msgSend$version
+ _objc_msgSend$wattsFromNits:controlRange:forClient:
+ _swift_willThrowTypedImpl
+ _wmemchr
+ block_copy_helper.35
+ block_copy_helper.47
+ block_descriptor.37
+ block_descriptor.49
+ block_destroy_helper.36
+ block_destroy_helper.48
+ get_type_metadata 15Synchronization5MutexVySo9CPMSAgentCG noncopyable.12
+ mach_time_now_in_microseconds.cold.1
- -[CBABCurve copyUsingCurveConfiguration]
- -[CBABCurve initWithConfiguration:]
- -[CBABCurve initWithConfiguration:].cold.1
- -[CBABCurve initWithUUID:]
- -[CBABCurve initWithUUID:vendorID:andProductID:]
- -[CBAutoBrightnessModuleSKL storeCurveToPreferences:]
- -[CBAutoBrightnessModuleSKL storeCurveToPreferences:].cold.1
- -[CBBacklightNode getScalerFor:andIndex:scaledBy:toDestination:]
- -[CBColorModuleShared initAmmolite].cold.5
- -[CBColorModuleShared initAmmolite].cold.6
- GCC_except_table118
- GCC_except_table129
- GCC_except_table136
- GCC_except_table184
- GCC_except_table194
- GCC_except_table196
- GCC_except_table216
- GCC_except_table227
- GCC_except_table231
- GCC_except_table50
- GCC_except_table52
- GCC_except_table56
- GCC_except_table58
- GCC_except_table62
- GCC_except_table67
- GCC_except_table75
- GCC_except_table86
- GCC_except_table90
- GCC_except_table92
- GCC_except_table93
- OBJC_IVAR_$_TMDisplayModule._currentUpdateIndex
- OBJC_IVAR_$_TMDisplayModule._updates
- _DisplayCreate
- _DisplayCreateWithCapabilities
- _DisplayCreateWithID
- __25-[CBSBIM startMonitoring]_block_invoke.51
- __30-[CBDisplayContainerSKL start]_block_invoke.15
- __30-[CBDisplayContainerSKL start]_block_invoke.15.cold.1
- __34-[TMDisplayModule setupNextUpdate]_block_invoke.252
- __41-[CBDisplayContainerSKL setupColorModule]_block_invoke.160
- __41-[CBDisplayContainerSKL setupColorModule]_block_invoke.163
- __44-[CBDisplayContainerSKL copyPropertyForKey:]_block_invoke.116
- __44-[CBDisplayContainerSKL copyPropertyForKey:]_block_invoke_2.117
- __44-[CBDisplayContainerSKL setProperty:forKey:]_block_invoke.102
- __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.177
- __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.179
- __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke_2.180
- __51-[CBDisplayModuleiOS initWithBacklight:andContext:]_block_invoke_2.28
- __52-[CBDisplayModuleiOS handleDisplayBrightnessUpdate:]_block_invoke.343
- __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.536
- __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.536.cold.1
- __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.544
- __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.544.cold.1
- __DisplayBrightnessThreadInit.cold.1
- __DisplayBrightnessThreadInit.cold.2
- __DisplayBrightnessThreadInit.cold.3
- __DisplayBrightnessThreadInit.cold.4
- __DisplayBrightnessThreadInit.cold.5
- __DisplayBrightnessThreadInit.cold.6
- __DisplayBrightnessThreadInit.cold.7
- __DisplayBrightnessThreadInit.cold.8
- __DisplayBrightnessThreadInit.cold.9
- __DisplaySetPhysicalBrightnessLegacyOnThread.cold.1
- __DisplaySetProperty_block_invoke.541
- __DisplaySetProperty_block_invoke.cold.30
- __ZN4AABC30createOutlierRemovalDictionaryEPNS_24OutlierRemovalParametersE
- __ZN4AABC32readOutlierRemovalFromDictionaryEPK14__CFDictionaryPNS_24OutlierRemovalParametersE
- __ZNKSt3__110__val_exprINS_9_BinaryOpINS_7greaterIfEENS_8valarrayIfEES5_EEE3maxB8ne200100Ev
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIfEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__16vectorIfNS_9allocatorIfEEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorIfNS_9allocatorIfEEE16__init_with_sizeB8ne200100IPfS5_EEvT_T0_m
- __ZNSt3__16vectorIfNS_9allocatorIfEEE18__assign_with_sizeB8ne200100IPfS5_EEvT_T0_l
- __ZNSt3__16vectorIfNS_9allocatorIfEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIfNS_9allocatorIfEEE9push_backB8ne200100EOf
- __ZNSt3__16vectorIfNS_9allocatorIfEEE9push_backB8ne200100ERKf
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- ___DisplayBrightnessThreadInit
- ___DisplaySetPhysicalBrightnessLegacyOnThread
- ____DisplayUpdateSlider_block_invoke.846
- ____DisplayUpdateSlider_block_invoke.848
- ___brightnessDict
- ___brightnessPort
- ___displayThreadInit
- __block_descriptor_tmp.100
- __block_descriptor_tmp.81
- __block_descriptor_tmp.91
- __block_literal_global.102
- __block_literal_global.440
- __block_literal_global.536
- __block_literal_global.539
- __block_literal_global.83
- __block_literal_global.93
- _brightnessThread
- _mach_msg_receive
- _mach_port_allocate
- _mach_port_get_attributes
- _mach_port_insert_right
- _mach_port_set_attributes
- _objc_msgSend$copyUsingCurveConfiguration
- _objc_msgSend$getScalerFor:andIndex:scaledBy:toDestination:
- _objc_msgSend$initWithConfiguration:
- _objc_msgSend$initWithUUID:vendorID:andProductID:
- _objc_msgSend$storeCurveToPreferences:
- _pthread_attr_destroy
- _pthread_attr_init
- _pthread_attr_setdetachstate
- _pthread_create
- _pthread_mutex_init
- _swift_release_n
- _symbolic SS______t So14CBPMBudgetTypea
- _symbolic _____ySS______tG s23_ContiguousArrayStorageC So14CBPMBudgetTypea
- block_copy_helper.34
- block_copy_helper.46
- block_descriptor.36
- block_descriptor.48
- block_destroy_helper.35
- block_destroy_helper.47
- brightnessThread.cold.1
- get_type_metadata 15Synchronization5MutexVySo9CPMSAgentCG.12

```
