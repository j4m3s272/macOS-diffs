## PowerUI

> `/System/Library/PrivateFrameworks/PowerUI.framework/Versions/A/PowerUI`

```diff

-696.40.6.0.0
-  __TEXT.__text: 0xb3fd4
-  __TEXT.__auth_stubs: 0x880
-  __TEXT.__objc_methlist: 0x19e04
-  __TEXT.__const: 0x528
-  __TEXT.__cstring: 0xc930
-  __TEXT.__oslogstring: 0x8f9e
-  __TEXT.__gcc_except_tab: 0xeb4
-  __TEXT.__unwind_info: 0x17c0
-  __TEXT.__objc_classname: 0x97d
-  __TEXT.__objc_methname: 0x3ad5d
-  __TEXT.__objc_methtype: 0x3807
-  __TEXT.__objc_stubs: 0xaee0
-  __DATA_CONST.__got: 0x408
-  __DATA_CONST.__const: 0x508
-  __DATA_CONST.__objc_classlist: 0x2a8
+696.60.4.0.0
+  __TEXT.__text: 0xc47a8
+  __TEXT.__auth_stubs: 0x8b0
+  __TEXT.__objc_methlist: 0x1b0b4
+  __TEXT.__const: 0x620
+  __TEXT.__cstring: 0xd222
+  __TEXT.__oslogstring: 0xa0b0
+  __TEXT.__gcc_except_tab: 0xef0
+  __TEXT.__unwind_info: 0x1a80
+  __TEXT.__objc_classname: 0xb20
+  __TEXT.__objc_methname: 0x3bf6a
+  __TEXT.__objc_methtype: 0x3936
+  __TEXT.__objc_stubs: 0xb940
+  __DATA_CONST.__got: 0x458
+  __DATA_CONST.__const: 0x588
+  __DATA_CONST.__objc_classlist: 0x350
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4950
+  __DATA_CONST.__objc_selrefs: 0x4df0
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x280
-  __DATA_CONST.__objc_arraydata: 0x6ee0
-  __AUTH_CONST.__auth_got: 0x450
-  __AUTH_CONST.__const: 0x15f0
-  __AUTH_CONST.__cfstring: 0xac40
-  __AUTH_CONST.__objc_const: 0x32a78
-  __AUTH_CONST.__objc_intobj: 0x888
-  __AUTH_CONST.__objc_arrayobj: 0x378
-  __AUTH_CONST.__objc_dictobj: 0x2a8
+  __DATA_CONST.__objc_superrefs: 0x320
+  __DATA_CONST.__objc_arraydata: 0x70b0
+  __AUTH_CONST.__auth_got: 0x468
+  __AUTH_CONST.__auth_ptr: 0x40
+  __AUTH_CONST.__const: 0x1670
+  __AUTH_CONST.__cfstring: 0xbe20
+  __AUTH_CONST.__objc_const: 0x34e18
+  __AUTH_CONST.__objc_intobj: 0x948
+  __AUTH_CONST.__objc_arrayobj: 0x480
+  __AUTH_CONST.__objc_dictobj: 0x2d0
   __AUTH_CONST.__objc_doubleobj: 0x70
-  __AUTH.__objc_data: 0x1270
-  __DATA.__objc_ivar: 0x3a68
+  __AUTH_CONST.__objc_floatobj: 0x10
+  __AUTH.__objc_data: 0x1900
+  __DATA.__objc_ivar: 0x3c00
   __DATA.__data: 0x518
   __DATA.__bss: 0xc0
   __DATA_DIRTY.__objc_data: 0x820
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x188
+  __DATA_DIRTY.__bss: 0x1a0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation
   - /System/Library/Frameworks/CoreML.framework/Versions/A/CoreML

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F40D8B2B-A3F6-382E-9203-C14345D1EB3E
-  Functions: 9233
-  Symbols:   15840
+  UUID: 24BA621A-25D3-3B0A-AC41-172E5E6D32BB
+  Functions: 9721
+  Symbols:   16716
   CStrings:  0
 
Symbols:
+ +[PowerUITTEManager log]
+ +[PowerUITTEManager manager]
+ +[PowerUITTEManager manager].cold.1
+ +[PowerUITTEUtility calculateActualPowerWithDefaults:withStartEnergy:withCurrentEnergy:]
+ +[PowerUITTEUtility fetchPresentRemEnergy]
+ +[PowerUITTEUtility fetchPresentRemEnergy].cold.1
+ +[PowerUITTEUtility fetchPresentRemEnergy].cold.2
+ +[PowerUITTEUtility fetchPresentRemEnergy].cold.3
+ +[PowerUITTEUtility fetchPresentSOC]
+ +[PowerUITTEUtility fetchPresentSOC].cold.1
+ +[PowerUITTEUtility fetchPresentSOC].cold.2
+ +[PowerUITTEUtility fetchPresentSOC].cold.3
+ +[PowerUITTEUtility fetchPresentTemperature]
+ +[PowerUITTEUtility fetchPresentTemperature].cold.1
+ +[PowerUITTEUtility fetchPresentTemperature].cold.2
+ +[PowerUITTEUtility fetchPresentTemperature].cold.3
+ +[PowerUITTEUtility fetchWatchModelType]
+ +[PowerUITTEUtility fetchWatchModelType].cold.1
+ +[PowerUITTEUtility findTimeBuckets:]
+ +[PowerUITTEUtility getTTEDatafromSMC]
+ +[PowerUITTEUtility getTTEDatafromSMC].cold.1
+ +[PowerUITTEUtility getTTEDatafromSMC].cold.2
+ +[PowerUITTEUtility getTTEDatafromSMC].cold.3
+ +[PowerUITTEUtility getTTEDatafromSMC].cold.4
+ +[PowerUITTEUtility readPlistToDictionary:]
+ +[PowerUITTEUtility readPlistToDictionary:].cold.1
+ +[PowerUITTEUtility safeExtractDictionary:forKey:]
+ +[PowerUITTEUtility safeExtractNumber:forKey:]
+ +[PowerUITTEUtility safeFetchNumberFromDefaults:forKey:functionName:]
+ +[PowerUITTEUtility safeFetchNumberFromDefaults:forKey:functionName:].cold.1
+ +[PowerUITTEUtility safeFetchNumberFromDefaults:forKey:functionName:].cold.2
+ +[PowerUITTEUtility safeFetchNumberFromDefaults:forKey:functionName:].cold.3
+ +[PowerUITTEUtility safeFetchNumberFromDefaults:forKey:functionName:].cold.4
+ +[PowerUITTEUtility safeFetchNumberFromDefaults:forKey:functionName:].cold.5
+ +[PowerUITTEUtility safeFetchPosFloatFromDefaults:forKey:]
+ +[PowerUITTEUtility safeFetchPosFloatFromDefaults:forKey:].cold.1
+ +[PowerUITTEUtility safeFetchPosIntFromDefaults:forKey:]
+ +[PowerUITTEUtility safeFetchPosIntFromDefaults:forKey:].cold.1
+ +[PowerUITTEUtility searchValueForPlist:withKeyArray:]
+ +[PowerUITTEUtility stringForTriggerReason:]
+ +[PowerUITTEUtility writeDictionaryToPlist:withFilePath:]
+ +[PowerUITTEUtility writeDictionaryToPlist:withFilePath:].cold.1
+ +[PowerUITTEUtility writeDictionaryToPlist:withFilePath:].cold.2
+ +[TTE_Model_SeB URLOfModelInThisBundle]
+ +[TTE_Model_SeB URLOfModelInThisBundle].cold.1
+ +[TTE_Model_SeB loadContentsOfURL:configuration:completionHandler:]
+ +[TTE_Model_SeB loadWithConfiguration:completionHandler:]
+ +[TTE_Model_SeS URLOfModelInThisBundle]
+ +[TTE_Model_SeS URLOfModelInThisBundle].cold.1
+ +[TTE_Model_SeS loadContentsOfURL:configuration:completionHandler:]
+ +[TTE_Model_SeS loadWithConfiguration:completionHandler:]
+ +[TTE_Model_SeriesB URLOfModelInThisBundle]
+ +[TTE_Model_SeriesB URLOfModelInThisBundle].cold.1
+ +[TTE_Model_SeriesB loadContentsOfURL:configuration:completionHandler:]
+ +[TTE_Model_SeriesB loadWithConfiguration:completionHandler:]
+ +[TTE_Model_SeriesS URLOfModelInThisBundle]
+ +[TTE_Model_SeriesS URLOfModelInThisBundle].cold.1
+ +[TTE_Model_SeriesS loadContentsOfURL:configuration:completionHandler:]
+ +[TTE_Model_SeriesS loadWithConfiguration:completionHandler:]
+ +[TTE_Model_Ultra URLOfModelInThisBundle]
+ +[TTE_Model_Ultra URLOfModelInThisBundle].cold.1
+ +[TTE_Model_Ultra loadContentsOfURL:configuration:completionHandler:]
+ +[TTE_Model_Ultra loadWithConfiguration:completionHandler:]
+ -[PowerUINotificationManager postTTEPredictionNotification:]
+ -[PowerUINotificationManager removeAllNotificationsExceptFor:]
+ -[PowerUITTEManager .cxx_destruct]
+ -[PowerUITTEManager calculateAndUpdatePaverageOnPluginDetected]
+ -[PowerUITTEManager calculateAndUpdatePaverageOnPluginDetected].cold.1
+ -[PowerUITTEManager calculateAndUpdatePaverageOnPluginDetected].cold.2
+ -[PowerUITTEManager calculateAndUpdatePaverageOnPluginDetected].cold.3
+ -[PowerUITTEManager calculateAndUpdatePaverageOnPluginDetected].cold.4
+ -[PowerUITTEManager calculateAndUpdatePaverageOnPluginDetected].cold.5
+ -[PowerUITTEManager calculateAndUpdatePaverageOnPluginDetected].cold.6
+ -[PowerUITTEManager calculateAndUpdatePaverageOnPluginDetected].cold.7
+ -[PowerUITTEManager calculateTTEWithPower:]
+ -[PowerUITTEManager calculateTTEWithPower:].cold.1
+ -[PowerUITTEManager calculateTTEWithPower:].cold.2
+ -[PowerUITTEManager changeStateTo:]
+ -[PowerUITTEManager chargingStatus]
+ -[PowerUITTEManager context]
+ -[PowerUITTEManager correctAveragePower:]
+ -[PowerUITTEManager correctAveragePower:].cold.1
+ -[PowerUITTEManager correctAveragePower:].cold.2
+ -[PowerUITTEManager correctAveragePower:].cold.3
+ -[PowerUITTEManager correctAveragePower:].cold.4
+ -[PowerUITTEManager correctedPower]
+ -[PowerUITTEManager currentState]
+ -[PowerUITTEManager currentStatus]
+ -[PowerUITTEManager defaults]
+ -[PowerUITTEManager formatTTEToRightScale]
+ -[PowerUITTEManager getCorrectedPower]
+ -[PowerUITTEManager handleCallback:]
+ -[PowerUITTEManager handleCallback:].cold.1
+ -[PowerUITTEManager handleCallback:].cold.2
+ -[PowerUITTEManager handleCallback:].cold.3
+ -[PowerUITTEManager handleIsEnabledChangeWithFlag:]
+ -[PowerUITTEManager initWithContextStore:]
+ -[PowerUITTEManager init]
+ -[PowerUITTEManager isEnabled]
+ -[PowerUITTEManager isEngaged]
+ -[PowerUITTEManager lastNotificationTime]
+ -[PowerUITTEManager lastPluggedInDate]
+ -[PowerUITTEManager lastSOCValue]
+ -[PowerUITTEManager lastUnpluggedDate]
+ -[PowerUITTEManager log]
+ -[PowerUITTEManager monitorBatteryStateOfChargeChange]
+ -[PowerUITTEManager monitorUnpluggedChange]
+ -[PowerUITTEManager pauseChargingCheckDate]
+ -[PowerUITTEManager postPredictionNotificationWithReason:]
+ -[PowerUITTEManager postPredictionNotificationWithReason:].cold.1
+ -[PowerUITTEManager postPredictionNotification]
+ -[PowerUITTEManager queue]
+ -[PowerUITTEManager recordDischargeSessionAt:]
+ -[PowerUITTEManager recordDischargeSessionAt:].cold.1
+ -[PowerUITTEManager recordDischargeSessionAt:].cold.2
+ -[PowerUITTEManager remEnergyDischargeEnd]
+ -[PowerUITTEManager resetSessionForTTE]
+ -[PowerUITTEManager resetState]
+ -[PowerUITTEManager setChargingStatus:]
+ -[PowerUITTEManager setContext:]
+ -[PowerUITTEManager setCorrectedPower:]
+ -[PowerUITTEManager setCurrentStatus:]
+ -[PowerUITTEManager setDefaults:]
+ -[PowerUITTEManager setLastNotificationTime:]
+ -[PowerUITTEManager setLastPluggedInDate:]
+ -[PowerUITTEManager setLastSOCValue:]
+ -[PowerUITTEManager setLastUnpluggedDate:]
+ -[PowerUITTEManager setLog:]
+ -[PowerUITTEManager setPauseChargingCheckDate:]
+ -[PowerUITTEManager setQueue:]
+ -[PowerUITTEManager setRemEnergyDischargeEnd:]
+ -[PowerUITTEManager setStateDescriptions:]
+ -[PowerUITTEManager setTTE:]
+ -[PowerUITTEManager setTimer:]
+ -[PowerUITTEManager setTteFormatted:]
+ -[PowerUITTEManager setTteInMinutes:]
+ -[PowerUITTEManager setTteMonitor:]
+ -[PowerUITTEManager setTtePredictions:]
+ -[PowerUITTEManager setTtePredictor:]
+ -[PowerUITTEManager setUnpluggedTimer:]
+ -[PowerUITTEManager stateDescriptions]
+ -[PowerUITTEManager timer]
+ -[PowerUITTEManager tteFormatted]
+ -[PowerUITTEManager tteInMinutes]
+ -[PowerUITTEManager tteMonitor]
+ -[PowerUITTEManager ttePredictions]
+ -[PowerUITTEManager ttePredictor]
+ -[PowerUITTEManager unpluggedTimer]
+ -[PowerUITTEManager updateFeatureEnable]
+ -[PowerUITTEManager updateLearningTableEntry:withTimeBuckets:withPaverage:andHours:]
+ -[PowerUITTEMonitor .cxx_destruct]
+ -[PowerUITTEMonitor _tteMonitorStatus]
+ -[PowerUITTEMonitor caculateInferredTTE]
+ -[PowerUITTEMonitor context]
+ -[PowerUITTEMonitor defaults]
+ -[PowerUITTEMonitor initWithDefaultsDomain:withContextStore:]
+ -[PowerUITTEMonitor log]
+ -[PowerUITTEMonitor postAnalyticsEventAtEnd:]
+ -[PowerUITTEMonitor postAnalyticsEventAtPrediction]
+ -[PowerUITTEMonitor postAnalyticsEventDurCorrection:]
+ -[PowerUITTEMonitor reset]
+ -[PowerUITTEMonitor setContext:]
+ -[PowerUITTEMonitor setDefaults:]
+ -[PowerUITTEMonitor setLog:]
+ -[PowerUITTEMonitor setTteSessionID:]
+ -[PowerUITTEMonitor set_tteMonitorStatus:]
+ -[PowerUITTEMonitor tteSessionID]
+ -[PowerUITTEMonitor updateTTEMonitorSession:]
+ -[PowerUITTEMonitor updateTTEMonitorSession:].cold.1
+ -[PowerUITTEMonitor updateTTEMonitorSession:].cold.2
+ -[PowerUITTEMonitor updateTTEMonitorSession:].cold.3
+ -[PowerUITTEPredParam init]
+ -[PowerUITTEPredParam maxPower]
+ -[PowerUITTEPredParam minPower]
+ -[PowerUITTEPredParam setMaxPower:]
+ -[PowerUITTEPredParam setMinPower:]
+ -[PowerUITTEPredResults averagePower]
+ -[PowerUITTEPredResults confidenceWidth]
+ -[PowerUITTEPredResults init]
+ -[PowerUITTEPredResults isValid]
+ -[PowerUITTEPredResults loadResultsWithDefaults:]
+ -[PowerUITTEPredResults setAveragePower:]
+ -[PowerUITTEPredResults setConfidenceWidth:]
+ -[PowerUITTEPredResults setTtePreResultsStatus:]
+ -[PowerUITTEPredResults ttePreResultsStatus]
+ -[PowerUITTEPredictor .cxx_destruct]
+ -[PowerUITTEPredictor context]
+ -[PowerUITTEPredictor defaults]
+ -[PowerUITTEPredictor exportLearnTable]
+ -[PowerUITTEPredictor fetchLearningTable]
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:]
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.1
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.10
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.11
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.12
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.13
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.14
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.15
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.16
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.17
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.2
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.3
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.4
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.5
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.6
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.7
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.8
+ -[PowerUITTEPredictor getInputFeaturesForTTEPrediction:].cold.9
+ -[PowerUITTEPredictor getModelVersion]
+ -[PowerUITTEPredictor initWithDefaultsDomain:withContextStore:]
+ -[PowerUITTEPredictor inputFeatures]
+ -[PowerUITTEPredictor learnTableLock]
+ -[PowerUITTEPredictor loadTTELearningTable]
+ -[PowerUITTEPredictor loadTTELearningTable].cold.1
+ -[PowerUITTEPredictor loadTTELearningTable].cold.2
+ -[PowerUITTEPredictor loadTTEModelFromBundle:]
+ -[PowerUITTEPredictor loadTTEModelFromBundle:].cold.1
+ -[PowerUITTEPredictor loadTTEModelFromBundle:].cold.2
+ -[PowerUITTEPredictor loadTTEModelFromBundle:].cold.3
+ -[PowerUITTEPredictor log]
+ -[PowerUITTEPredictor modelLock]
+ -[PowerUITTEPredictor modelName]
+ -[PowerUITTEPredictor modelType]
+ -[PowerUITTEPredictor name]
+ -[PowerUITTEPredictor predictTTEAt:withReason:]
+ -[PowerUITTEPredictor predictedFeatureNames]
+ -[PowerUITTEPredictor predictedTTEWithStartTimeStamp:]
+ -[PowerUITTEPredictor predictedTTEWithStartTimeStamp:].cold.1
+ -[PowerUITTEPredictor predictedTTEWithStartTimeStamp:].cold.2
+ -[PowerUITTEPredictor predictedTTEWithStartTimeStamp:].cold.3
+ -[PowerUITTEPredictor processModelInference:]
+ -[PowerUITTEPredictor processModelInference:].cold.1
+ -[PowerUITTEPredictor reset]
+ -[PowerUITTEPredictor runModelInferenceforTTEPrediction]
+ -[PowerUITTEPredictor runModelInferenceforTTEPrediction].cold.1
+ -[PowerUITTEPredictor setContext:]
+ -[PowerUITTEPredictor setDefaults:]
+ -[PowerUITTEPredictor setInputFeatures:]
+ -[PowerUITTEPredictor setLearnTableLock:]
+ -[PowerUITTEPredictor setLog:]
+ -[PowerUITTEPredictor setModelLock:]
+ -[PowerUITTEPredictor setModelName:]
+ -[PowerUITTEPredictor setModelType:]
+ -[PowerUITTEPredictor setName:]
+ -[PowerUITTEPredictor setPredictedFeatureNames:]
+ -[PowerUITTEPredictor setTteLearningTable:]
+ -[PowerUITTEPredictor setTtePredictionModel:]
+ -[PowerUITTEPredictor setTtePredictionModelStatus:]
+ -[PowerUITTEPredictor setTtePredictionParameters:]
+ -[PowerUITTEPredictor setVersion:]
+ -[PowerUITTEPredictor tteLearningTable]
+ -[PowerUITTEPredictor ttePredictionModelStatus]
+ -[PowerUITTEPredictor ttePredictionModel]
+ -[PowerUITTEPredictor ttePredictionParameters]
+ -[PowerUITTEPredictor updateLearningTable:]
+ -[PowerUITTEPredictor updateLearningTable:].cold.1
+ -[PowerUITTEPredictor updateLearningTable:].cold.2
+ -[PowerUITTEPredictor updateLearningTable:].cold.3
+ -[PowerUITTEPredictor updateLearningTable:].cold.4
+ -[PowerUITTEPredictor updateLearningTable:].cold.5
+ -[PowerUITTEPredictor validationLastPredSessionWithValidFlag:withActiveFlag:]
+ -[PowerUITTEPredictor validationLastPredSessionWithValidFlag:withActiveFlag:].cold.1
+ -[PowerUITTEPredictor version]
+ -[TTE_Model_SeB .cxx_destruct]
+ -[TTE_Model_SeB initWithConfiguration:error:]
+ -[TTE_Model_SeB initWithContentsOfURL:configuration:error:]
+ -[TTE_Model_SeB initWithContentsOfURL:error:]
+ -[TTE_Model_SeB initWithMLModel:]
+ -[TTE_Model_SeB init]
+ -[TTE_Model_SeB model]
+ -[TTE_Model_SeB predictionFromFeatures:completionHandler:]
+ -[TTE_Model_SeB predictionFromFeatures:error:]
+ -[TTE_Model_SeB predictionFromFeatures:options:completionHandler:]
+ -[TTE_Model_SeB predictionFromFeatures:options:error:]
+ -[TTE_Model_SeB predictionFromX1:x2:x3:x4:x5:x6:x7:x8:x9:error:]
+ -[TTE_Model_SeB predictionsFromInputs:options:error:]
+ -[TTE_Model_SeBInput featureNames]
+ -[TTE_Model_SeBInput featureValueForName:]
+ -[TTE_Model_SeBInput initWithX1:x2:x3:x4:x5:x6:x7:x8:x9:]
+ -[TTE_Model_SeBInput setX1:]
+ -[TTE_Model_SeBInput setX2:]
+ -[TTE_Model_SeBInput setX3:]
+ -[TTE_Model_SeBInput setX4:]
+ -[TTE_Model_SeBInput setX5:]
+ -[TTE_Model_SeBInput setX6:]
+ -[TTE_Model_SeBInput setX7:]
+ -[TTE_Model_SeBInput setX8:]
+ -[TTE_Model_SeBInput setX9:]
+ -[TTE_Model_SeBInput x1]
+ -[TTE_Model_SeBInput x2]
+ -[TTE_Model_SeBInput x3]
+ -[TTE_Model_SeBInput x4]
+ -[TTE_Model_SeBInput x5]
+ -[TTE_Model_SeBInput x6]
+ -[TTE_Model_SeBInput x7]
+ -[TTE_Model_SeBInput x8]
+ -[TTE_Model_SeBInput x9]
+ -[TTE_Model_SeBOutput featureNames]
+ -[TTE_Model_SeBOutput featureValueForName:]
+ -[TTE_Model_SeBOutput initWithPrediction:]
+ -[TTE_Model_SeBOutput prediction]
+ -[TTE_Model_SeBOutput setPrediction:]
+ -[TTE_Model_SeS .cxx_destruct]
+ -[TTE_Model_SeS initWithConfiguration:error:]
+ -[TTE_Model_SeS initWithContentsOfURL:configuration:error:]
+ -[TTE_Model_SeS initWithContentsOfURL:error:]
+ -[TTE_Model_SeS initWithMLModel:]
+ -[TTE_Model_SeS init]
+ -[TTE_Model_SeS model]
+ -[TTE_Model_SeS predictionFromFeatures:completionHandler:]
+ -[TTE_Model_SeS predictionFromFeatures:error:]
+ -[TTE_Model_SeS predictionFromFeatures:options:completionHandler:]
+ -[TTE_Model_SeS predictionFromFeatures:options:error:]
+ -[TTE_Model_SeS predictionFromX1:x2:x3:x4:x5:x6:x7:x8:x9:error:]
+ -[TTE_Model_SeS predictionsFromInputs:options:error:]
+ -[TTE_Model_SeSInput featureNames]
+ -[TTE_Model_SeSInput featureValueForName:]
+ -[TTE_Model_SeSInput initWithX1:x2:x3:x4:x5:x6:x7:x8:x9:]
+ -[TTE_Model_SeSInput setX1:]
+ -[TTE_Model_SeSInput setX2:]
+ -[TTE_Model_SeSInput setX3:]
+ -[TTE_Model_SeSInput setX4:]
+ -[TTE_Model_SeSInput setX5:]
+ -[TTE_Model_SeSInput setX6:]
+ -[TTE_Model_SeSInput setX7:]
+ -[TTE_Model_SeSInput setX8:]
+ -[TTE_Model_SeSInput setX9:]
+ -[TTE_Model_SeSInput x1]
+ -[TTE_Model_SeSInput x2]
+ -[TTE_Model_SeSInput x3]
+ -[TTE_Model_SeSInput x4]
+ -[TTE_Model_SeSInput x5]
+ -[TTE_Model_SeSInput x6]
+ -[TTE_Model_SeSInput x7]
+ -[TTE_Model_SeSInput x8]
+ -[TTE_Model_SeSInput x9]
+ -[TTE_Model_SeSOutput featureNames]
+ -[TTE_Model_SeSOutput featureValueForName:]
+ -[TTE_Model_SeSOutput initWithPrediction:]
+ -[TTE_Model_SeSOutput prediction]
+ -[TTE_Model_SeSOutput setPrediction:]
+ -[TTE_Model_SeriesB .cxx_destruct]
+ -[TTE_Model_SeriesB initWithConfiguration:error:]
+ -[TTE_Model_SeriesB initWithContentsOfURL:configuration:error:]
+ -[TTE_Model_SeriesB initWithContentsOfURL:error:]
+ -[TTE_Model_SeriesB initWithMLModel:]
+ -[TTE_Model_SeriesB init]
+ -[TTE_Model_SeriesB model]
+ -[TTE_Model_SeriesB predictionFromFeatures:completionHandler:]
+ -[TTE_Model_SeriesB predictionFromFeatures:error:]
+ -[TTE_Model_SeriesB predictionFromFeatures:options:completionHandler:]
+ -[TTE_Model_SeriesB predictionFromFeatures:options:error:]
+ -[TTE_Model_SeriesB predictionFromX1:x2:x3:x4:x5:x6:x7:x8:x9:error:]
+ -[TTE_Model_SeriesB predictionsFromInputs:options:error:]
+ -[TTE_Model_SeriesBInput featureNames]
+ -[TTE_Model_SeriesBInput featureValueForName:]
+ -[TTE_Model_SeriesBInput initWithX1:x2:x3:x4:x5:x6:x7:x8:x9:]
+ -[TTE_Model_SeriesBInput setX1:]
+ -[TTE_Model_SeriesBInput setX2:]
+ -[TTE_Model_SeriesBInput setX3:]
+ -[TTE_Model_SeriesBInput setX4:]
+ -[TTE_Model_SeriesBInput setX5:]
+ -[TTE_Model_SeriesBInput setX6:]
+ -[TTE_Model_SeriesBInput setX7:]
+ -[TTE_Model_SeriesBInput setX8:]
+ -[TTE_Model_SeriesBInput setX9:]
+ -[TTE_Model_SeriesBInput x1]
+ -[TTE_Model_SeriesBInput x2]
+ -[TTE_Model_SeriesBInput x3]
+ -[TTE_Model_SeriesBInput x4]
+ -[TTE_Model_SeriesBInput x5]
+ -[TTE_Model_SeriesBInput x6]
+ -[TTE_Model_SeriesBInput x7]
+ -[TTE_Model_SeriesBInput x8]
+ -[TTE_Model_SeriesBInput x9]
+ -[TTE_Model_SeriesBOutput featureNames]
+ -[TTE_Model_SeriesBOutput featureValueForName:]
+ -[TTE_Model_SeriesBOutput initWithPrediction:]
+ -[TTE_Model_SeriesBOutput prediction]
+ -[TTE_Model_SeriesBOutput setPrediction:]
+ -[TTE_Model_SeriesS .cxx_destruct]
+ -[TTE_Model_SeriesS initWithConfiguration:error:]
+ -[TTE_Model_SeriesS initWithContentsOfURL:configuration:error:]
+ -[TTE_Model_SeriesS initWithContentsOfURL:error:]
+ -[TTE_Model_SeriesS initWithMLModel:]
+ -[TTE_Model_SeriesS init]
+ -[TTE_Model_SeriesS model]
+ -[TTE_Model_SeriesS predictionFromFeatures:completionHandler:]
+ -[TTE_Model_SeriesS predictionFromFeatures:error:]
+ -[TTE_Model_SeriesS predictionFromFeatures:options:completionHandler:]
+ -[TTE_Model_SeriesS predictionFromFeatures:options:error:]
+ -[TTE_Model_SeriesS predictionFromX1:x2:x3:x4:x5:x6:x7:x8:x9:error:]
+ -[TTE_Model_SeriesS predictionsFromInputs:options:error:]
+ -[TTE_Model_SeriesSInput featureNames]
+ -[TTE_Model_SeriesSInput featureValueForName:]
+ -[TTE_Model_SeriesSInput initWithX1:x2:x3:x4:x5:x6:x7:x8:x9:]
+ -[TTE_Model_SeriesSInput setX1:]
+ -[TTE_Model_SeriesSInput setX2:]
+ -[TTE_Model_SeriesSInput setX3:]
+ -[TTE_Model_SeriesSInput setX4:]
+ -[TTE_Model_SeriesSInput setX5:]
+ -[TTE_Model_SeriesSInput setX6:]
+ -[TTE_Model_SeriesSInput setX7:]
+ -[TTE_Model_SeriesSInput setX8:]
+ -[TTE_Model_SeriesSInput setX9:]
+ -[TTE_Model_SeriesSInput x1]
+ -[TTE_Model_SeriesSInput x2]
+ -[TTE_Model_SeriesSInput x3]
+ -[TTE_Model_SeriesSInput x4]
+ -[TTE_Model_SeriesSInput x5]
+ -[TTE_Model_SeriesSInput x6]
+ -[TTE_Model_SeriesSInput x7]
+ -[TTE_Model_SeriesSInput x8]
+ -[TTE_Model_SeriesSInput x9]
+ -[TTE_Model_SeriesSOutput featureNames]
+ -[TTE_Model_SeriesSOutput featureValueForName:]
+ -[TTE_Model_SeriesSOutput initWithPrediction:]
+ -[TTE_Model_SeriesSOutput prediction]
+ -[TTE_Model_SeriesSOutput setPrediction:]
+ -[TTE_Model_Ultra .cxx_destruct]
+ -[TTE_Model_Ultra initWithConfiguration:error:]
+ -[TTE_Model_Ultra initWithContentsOfURL:configuration:error:]
+ -[TTE_Model_Ultra initWithContentsOfURL:error:]
+ -[TTE_Model_Ultra initWithMLModel:]
+ -[TTE_Model_Ultra init]
+ -[TTE_Model_Ultra model]
+ -[TTE_Model_Ultra predictionFromFeatures:completionHandler:]
+ -[TTE_Model_Ultra predictionFromFeatures:error:]
+ -[TTE_Model_Ultra predictionFromFeatures:options:completionHandler:]
+ -[TTE_Model_Ultra predictionFromFeatures:options:error:]
+ -[TTE_Model_Ultra predictionFromX1:x2:x3:x4:x5:x6:x7:x8:x9:error:]
+ -[TTE_Model_Ultra predictionsFromInputs:options:error:]
+ -[TTE_Model_UltraInput featureNames]
+ -[TTE_Model_UltraInput featureValueForName:]
+ -[TTE_Model_UltraInput initWithX1:x2:x3:x4:x5:x6:x7:x8:x9:]
+ -[TTE_Model_UltraInput setX1:]
+ -[TTE_Model_UltraInput setX2:]
+ -[TTE_Model_UltraInput setX3:]
+ -[TTE_Model_UltraInput setX4:]
+ -[TTE_Model_UltraInput setX5:]
+ -[TTE_Model_UltraInput setX6:]
+ -[TTE_Model_UltraInput setX7:]
+ -[TTE_Model_UltraInput setX8:]
+ -[TTE_Model_UltraInput setX9:]
+ -[TTE_Model_UltraInput x1]
+ -[TTE_Model_UltraInput x2]
+ -[TTE_Model_UltraInput x3]
+ -[TTE_Model_UltraInput x4]
+ -[TTE_Model_UltraInput x5]
+ -[TTE_Model_UltraInput x6]
+ -[TTE_Model_UltraInput x7]
+ -[TTE_Model_UltraInput x8]
+ -[TTE_Model_UltraInput x9]
+ -[TTE_Model_UltraOutput featureNames]
+ -[TTE_Model_UltraOutput featureValueForName:]
+ -[TTE_Model_UltraOutput initWithPrediction:]
+ -[TTE_Model_UltraOutput prediction]
+ -[TTE_Model_UltraOutput setPrediction:]
+ GCC_except_table35
+ OBJC_IVAR_$_PowerUITTEManager._chargingStatus
+ OBJC_IVAR_$_PowerUITTEManager._context
+ OBJC_IVAR_$_PowerUITTEManager._correctedPower
+ OBJC_IVAR_$_PowerUITTEManager._currentState
+ OBJC_IVAR_$_PowerUITTEManager._currentStatus
+ OBJC_IVAR_$_PowerUITTEManager._defaults
+ OBJC_IVAR_$_PowerUITTEManager._lastNotificationTime
+ OBJC_IVAR_$_PowerUITTEManager._lastPluggedInDate
+ OBJC_IVAR_$_PowerUITTEManager._lastSOCValue
+ OBJC_IVAR_$_PowerUITTEManager._lastUnpluggedDate
+ OBJC_IVAR_$_PowerUITTEManager._log
+ OBJC_IVAR_$_PowerUITTEManager._pauseChargingCheckDate
+ OBJC_IVAR_$_PowerUITTEManager._queue
+ OBJC_IVAR_$_PowerUITTEManager._remEnergyDischargeEnd
+ OBJC_IVAR_$_PowerUITTEManager._stateDescriptions
+ OBJC_IVAR_$_PowerUITTEManager._timer
+ OBJC_IVAR_$_PowerUITTEManager._tteFormatted
+ OBJC_IVAR_$_PowerUITTEManager._tteInMinutes
+ OBJC_IVAR_$_PowerUITTEManager._tteMonitor
+ OBJC_IVAR_$_PowerUITTEManager._ttePredictions
+ OBJC_IVAR_$_PowerUITTEManager._ttePredictor
+ OBJC_IVAR_$_PowerUITTEManager._unpluggedTimer
+ OBJC_IVAR_$_PowerUITTEMonitor.__tteMonitorStatus
+ OBJC_IVAR_$_PowerUITTEMonitor._context
+ OBJC_IVAR_$_PowerUITTEMonitor._defaults
+ OBJC_IVAR_$_PowerUITTEMonitor._log
+ OBJC_IVAR_$_PowerUITTEMonitor._tteSessionID
+ OBJC_IVAR_$_PowerUITTEPredParam._maxPower
+ OBJC_IVAR_$_PowerUITTEPredParam._minPower
+ OBJC_IVAR_$_PowerUITTEPredResults._averagePower
+ OBJC_IVAR_$_PowerUITTEPredResults._confidenceWidth
+ OBJC_IVAR_$_PowerUITTEPredResults._ttePreResultsStatus
+ OBJC_IVAR_$_PowerUITTEPredictor._context
+ OBJC_IVAR_$_PowerUITTEPredictor._defaults
+ OBJC_IVAR_$_PowerUITTEPredictor._inputFeatures
+ OBJC_IVAR_$_PowerUITTEPredictor._learnTableLock
+ OBJC_IVAR_$_PowerUITTEPredictor._log
+ OBJC_IVAR_$_PowerUITTEPredictor._modelLock
+ OBJC_IVAR_$_PowerUITTEPredictor._modelName
+ OBJC_IVAR_$_PowerUITTEPredictor._modelType
+ OBJC_IVAR_$_PowerUITTEPredictor._name
+ OBJC_IVAR_$_PowerUITTEPredictor._predictedFeatureNames
+ OBJC_IVAR_$_PowerUITTEPredictor._tteLearningTable
+ OBJC_IVAR_$_PowerUITTEPredictor._ttePredictionModel
+ OBJC_IVAR_$_PowerUITTEPredictor._ttePredictionModelStatus
+ OBJC_IVAR_$_PowerUITTEPredictor._ttePredictionParameters
+ OBJC_IVAR_$_PowerUITTEPredictor._version
+ OBJC_IVAR_$_TTE_Model_SeB._model
+ OBJC_IVAR_$_TTE_Model_SeBInput._x1
+ OBJC_IVAR_$_TTE_Model_SeBInput._x2
+ OBJC_IVAR_$_TTE_Model_SeBInput._x3
+ OBJC_IVAR_$_TTE_Model_SeBInput._x4
+ OBJC_IVAR_$_TTE_Model_SeBInput._x5
+ OBJC_IVAR_$_TTE_Model_SeBInput._x6
+ OBJC_IVAR_$_TTE_Model_SeBInput._x7
+ OBJC_IVAR_$_TTE_Model_SeBInput._x8
+ OBJC_IVAR_$_TTE_Model_SeBInput._x9
+ OBJC_IVAR_$_TTE_Model_SeBOutput._prediction
+ OBJC_IVAR_$_TTE_Model_SeS._model
+ OBJC_IVAR_$_TTE_Model_SeSInput._x1
+ OBJC_IVAR_$_TTE_Model_SeSInput._x2
+ OBJC_IVAR_$_TTE_Model_SeSInput._x3
+ OBJC_IVAR_$_TTE_Model_SeSInput._x4
+ OBJC_IVAR_$_TTE_Model_SeSInput._x5
+ OBJC_IVAR_$_TTE_Model_SeSInput._x6
+ OBJC_IVAR_$_TTE_Model_SeSInput._x7
+ OBJC_IVAR_$_TTE_Model_SeSInput._x8
+ OBJC_IVAR_$_TTE_Model_SeSInput._x9
+ OBJC_IVAR_$_TTE_Model_SeSOutput._prediction
+ OBJC_IVAR_$_TTE_Model_SeriesB._model
+ OBJC_IVAR_$_TTE_Model_SeriesBInput._x1
+ OBJC_IVAR_$_TTE_Model_SeriesBInput._x2
+ OBJC_IVAR_$_TTE_Model_SeriesBInput._x3
+ OBJC_IVAR_$_TTE_Model_SeriesBInput._x4
+ OBJC_IVAR_$_TTE_Model_SeriesBInput._x5
+ OBJC_IVAR_$_TTE_Model_SeriesBInput._x6
+ OBJC_IVAR_$_TTE_Model_SeriesBInput._x7
+ OBJC_IVAR_$_TTE_Model_SeriesBInput._x8
+ OBJC_IVAR_$_TTE_Model_SeriesBInput._x9
+ OBJC_IVAR_$_TTE_Model_SeriesBOutput._prediction
+ OBJC_IVAR_$_TTE_Model_SeriesS._model
+ OBJC_IVAR_$_TTE_Model_SeriesSInput._x1
+ OBJC_IVAR_$_TTE_Model_SeriesSInput._x2
+ OBJC_IVAR_$_TTE_Model_SeriesSInput._x3
+ OBJC_IVAR_$_TTE_Model_SeriesSInput._x4
+ OBJC_IVAR_$_TTE_Model_SeriesSInput._x5
+ OBJC_IVAR_$_TTE_Model_SeriesSInput._x6
+ OBJC_IVAR_$_TTE_Model_SeriesSInput._x7
+ OBJC_IVAR_$_TTE_Model_SeriesSInput._x8
+ OBJC_IVAR_$_TTE_Model_SeriesSInput._x9
+ OBJC_IVAR_$_TTE_Model_SeriesSOutput._prediction
+ OBJC_IVAR_$_TTE_Model_Ultra._model
+ OBJC_IVAR_$_TTE_Model_UltraInput._x1
+ OBJC_IVAR_$_TTE_Model_UltraInput._x2
+ OBJC_IVAR_$_TTE_Model_UltraInput._x3
+ OBJC_IVAR_$_TTE_Model_UltraInput._x4
+ OBJC_IVAR_$_TTE_Model_UltraInput._x5
+ OBJC_IVAR_$_TTE_Model_UltraInput._x6
+ OBJC_IVAR_$_TTE_Model_UltraInput._x7
+ OBJC_IVAR_$_TTE_Model_UltraInput._x8
+ OBJC_IVAR_$_TTE_Model_UltraInput._x9
+ OBJC_IVAR_$_TTE_Model_UltraOutput._prediction
+ _CONVERT_TO_32BIT
+ _FIXED_TO_FLOAT_SIGNED
+ _MLModelVersionStringKey
+ _NSStringFromClass
+ _OBJC_CLASS_$_NSConstantFloatNumber
+ _OBJC_CLASS_$_NSMutableString
+ _OBJC_CLASS_$_NSPropertyListSerialization
+ _OBJC_CLASS_$_PowerUITTEManager
+ _OBJC_CLASS_$_PowerUITTEMonitor
+ _OBJC_CLASS_$_PowerUITTEPredParam
+ _OBJC_CLASS_$_PowerUITTEPredResults
+ _OBJC_CLASS_$_PowerUITTEPredictor
+ _OBJC_CLASS_$_PowerUITTEUtility
+ _OBJC_CLASS_$_TTE_Model_SeB
+ _OBJC_CLASS_$_TTE_Model_SeBInput
+ _OBJC_CLASS_$_TTE_Model_SeBOutput
+ _OBJC_CLASS_$_TTE_Model_SeS
+ _OBJC_CLASS_$_TTE_Model_SeSInput
+ _OBJC_CLASS_$_TTE_Model_SeSOutput
+ _OBJC_CLASS_$_TTE_Model_SeriesB
+ _OBJC_CLASS_$_TTE_Model_SeriesBInput
+ _OBJC_CLASS_$_TTE_Model_SeriesBOutput
+ _OBJC_CLASS_$_TTE_Model_SeriesS
+ _OBJC_CLASS_$_TTE_Model_SeriesSInput
+ _OBJC_CLASS_$_TTE_Model_SeriesSOutput
+ _OBJC_CLASS_$_TTE_Model_Ultra
+ _OBJC_CLASS_$_TTE_Model_UltraInput
+ _OBJC_CLASS_$_TTE_Model_UltraOutput
+ _OBJC_EHTYPE_$_NSException
+ _OBJC_METACLASS_$_PowerUITTEManager
+ _OBJC_METACLASS_$_PowerUITTEMonitor
+ _OBJC_METACLASS_$_PowerUITTEPredParam
+ _OBJC_METACLASS_$_PowerUITTEPredResults
+ _OBJC_METACLASS_$_PowerUITTEPredictor
+ _OBJC_METACLASS_$_PowerUITTEUtility
+ _OBJC_METACLASS_$_TTE_Model_SeB
+ _OBJC_METACLASS_$_TTE_Model_SeBInput
+ _OBJC_METACLASS_$_TTE_Model_SeBOutput
+ _OBJC_METACLASS_$_TTE_Model_SeS
+ _OBJC_METACLASS_$_TTE_Model_SeSInput
+ _OBJC_METACLASS_$_TTE_Model_SeSOutput
+ _OBJC_METACLASS_$_TTE_Model_SeriesB
+ _OBJC_METACLASS_$_TTE_Model_SeriesBInput
+ _OBJC_METACLASS_$_TTE_Model_SeriesBOutput
+ _OBJC_METACLASS_$_TTE_Model_SeriesS
+ _OBJC_METACLASS_$_TTE_Model_SeriesSInput
+ _OBJC_METACLASS_$_TTE_Model_SeriesSOutput
+ _OBJC_METACLASS_$_TTE_Model_Ultra
+ _OBJC_METACLASS_$_TTE_Model_UltraInput
+ _OBJC_METACLASS_$_TTE_Model_UltraOutput
+ __42-[PowerUITTEManager initWithContextStore:]_block_invoke.63
+ __OBJC_$_CLASS_METHODS_PowerUITTEManager
+ __OBJC_$_CLASS_METHODS_PowerUITTEUtility
+ __OBJC_$_CLASS_METHODS_TTE_Model_SeB
+ __OBJC_$_CLASS_METHODS_TTE_Model_SeS
+ __OBJC_$_CLASS_METHODS_TTE_Model_SeriesB
+ __OBJC_$_CLASS_METHODS_TTE_Model_SeriesS
+ __OBJC_$_CLASS_METHODS_TTE_Model_Ultra
+ __OBJC_$_INSTANCE_METHODS_PowerUITTEManager
+ __OBJC_$_INSTANCE_METHODS_PowerUITTEMonitor
+ __OBJC_$_INSTANCE_METHODS_PowerUITTEPredParam
+ __OBJC_$_INSTANCE_METHODS_PowerUITTEPredResults
+ __OBJC_$_INSTANCE_METHODS_PowerUITTEPredictor
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeB
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeBInput
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeBOutput
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeS
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeSInput
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeSOutput
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeriesB
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeriesBInput
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeriesBOutput
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeriesS
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeriesSInput
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_SeriesSOutput
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_Ultra
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_UltraInput
+ __OBJC_$_INSTANCE_METHODS_TTE_Model_UltraOutput
+ __OBJC_$_INSTANCE_VARIABLES_PowerUITTEManager
+ __OBJC_$_INSTANCE_VARIABLES_PowerUITTEMonitor
+ __OBJC_$_INSTANCE_VARIABLES_PowerUITTEPredParam
+ __OBJC_$_INSTANCE_VARIABLES_PowerUITTEPredResults
+ __OBJC_$_INSTANCE_VARIABLES_PowerUITTEPredictor
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeB
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeBInput
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeBOutput
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeS
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeSInput
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeSOutput
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeriesB
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeriesBInput
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeriesBOutput
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeriesS
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeriesSInput
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_SeriesSOutput
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_Ultra
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_UltraInput
+ __OBJC_$_INSTANCE_VARIABLES_TTE_Model_UltraOutput
+ __OBJC_$_PROP_LIST_PowerUITTEManager
+ __OBJC_$_PROP_LIST_PowerUITTEMonitor
+ __OBJC_$_PROP_LIST_PowerUITTEPredParam
+ __OBJC_$_PROP_LIST_PowerUITTEPredResults
+ __OBJC_$_PROP_LIST_PowerUITTEPredictor
+ __OBJC_$_PROP_LIST_TTE_Model_SeB
+ __OBJC_$_PROP_LIST_TTE_Model_SeBInput
+ __OBJC_$_PROP_LIST_TTE_Model_SeBOutput
+ __OBJC_$_PROP_LIST_TTE_Model_SeS
+ __OBJC_$_PROP_LIST_TTE_Model_SeSInput
+ __OBJC_$_PROP_LIST_TTE_Model_SeSOutput
+ __OBJC_$_PROP_LIST_TTE_Model_SeriesB
+ __OBJC_$_PROP_LIST_TTE_Model_SeriesBInput
+ __OBJC_$_PROP_LIST_TTE_Model_SeriesBOutput
+ __OBJC_$_PROP_LIST_TTE_Model_SeriesS
+ __OBJC_$_PROP_LIST_TTE_Model_SeriesSInput
+ __OBJC_$_PROP_LIST_TTE_Model_SeriesSOutput
+ __OBJC_$_PROP_LIST_TTE_Model_Ultra
+ __OBJC_$_PROP_LIST_TTE_Model_UltraInput
+ __OBJC_$_PROP_LIST_TTE_Model_UltraOutput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_SeBInput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_SeBOutput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_SeSInput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_SeSOutput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_SeriesBInput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_SeriesBOutput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_SeriesSInput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_SeriesSOutput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_UltraInput
+ __OBJC_CLASS_PROTOCOLS_$_TTE_Model_UltraOutput
+ __OBJC_CLASS_RO_$_PowerUITTEManager
+ __OBJC_CLASS_RO_$_PowerUITTEMonitor
+ __OBJC_CLASS_RO_$_PowerUITTEPredParam
+ __OBJC_CLASS_RO_$_PowerUITTEPredResults
+ __OBJC_CLASS_RO_$_PowerUITTEPredictor
+ __OBJC_CLASS_RO_$_PowerUITTEUtility
+ __OBJC_CLASS_RO_$_TTE_Model_SeB
+ __OBJC_CLASS_RO_$_TTE_Model_SeBInput
+ __OBJC_CLASS_RO_$_TTE_Model_SeBOutput
+ __OBJC_CLASS_RO_$_TTE_Model_SeS
+ __OBJC_CLASS_RO_$_TTE_Model_SeSInput
+ __OBJC_CLASS_RO_$_TTE_Model_SeSOutput
+ __OBJC_CLASS_RO_$_TTE_Model_SeriesB
+ __OBJC_CLASS_RO_$_TTE_Model_SeriesBInput
+ __OBJC_CLASS_RO_$_TTE_Model_SeriesBOutput
+ __OBJC_CLASS_RO_$_TTE_Model_SeriesS
+ __OBJC_CLASS_RO_$_TTE_Model_SeriesSInput
+ __OBJC_CLASS_RO_$_TTE_Model_SeriesSOutput
+ __OBJC_CLASS_RO_$_TTE_Model_Ultra
+ __OBJC_CLASS_RO_$_TTE_Model_UltraInput
+ __OBJC_CLASS_RO_$_TTE_Model_UltraOutput
+ __OBJC_METACLASS_RO_$_PowerUITTEManager
+ __OBJC_METACLASS_RO_$_PowerUITTEMonitor
+ __OBJC_METACLASS_RO_$_PowerUITTEPredParam
+ __OBJC_METACLASS_RO_$_PowerUITTEPredResults
+ __OBJC_METACLASS_RO_$_PowerUITTEPredictor
+ __OBJC_METACLASS_RO_$_PowerUITTEUtility
+ __OBJC_METACLASS_RO_$_TTE_Model_SeB
+ __OBJC_METACLASS_RO_$_TTE_Model_SeBInput
+ __OBJC_METACLASS_RO_$_TTE_Model_SeBOutput
+ __OBJC_METACLASS_RO_$_TTE_Model_SeS
+ __OBJC_METACLASS_RO_$_TTE_Model_SeSInput
+ __OBJC_METACLASS_RO_$_TTE_Model_SeSOutput
+ __OBJC_METACLASS_RO_$_TTE_Model_SeriesB
+ __OBJC_METACLASS_RO_$_TTE_Model_SeriesBInput
+ __OBJC_METACLASS_RO_$_TTE_Model_SeriesBOutput
+ __OBJC_METACLASS_RO_$_TTE_Model_SeriesS
+ __OBJC_METACLASS_RO_$_TTE_Model_SeriesSInput
+ __OBJC_METACLASS_RO_$_TTE_Model_SeriesSOutput
+ __OBJC_METACLASS_RO_$_TTE_Model_Ultra
+ __OBJC_METACLASS_RO_$_TTE_Model_UltraInput
+ __OBJC_METACLASS_RO_$_TTE_Model_UltraOutput
+ ___28+[PowerUITTEManager manager]_block_invoke
+ ___42-[PowerUITTEManager initWithContextStore:]_block_invoke
+ ___43-[PowerUITTEManager monitorUnpluggedChange]_block_invoke
+ ___43-[PowerUITTEManager monitorUnpluggedChange]_block_invoke_2
+ ___45-[PowerUITTEMonitor postAnalyticsEventAtEnd:]_block_invoke
+ ___51-[PowerUITTEMonitor postAnalyticsEventAtPrediction]_block_invoke
+ ___53-[PowerUITTEMonitor postAnalyticsEventDurCorrection:]_block_invoke
+ ___54-[PowerUITTEManager monitorBatteryStateOfChargeChange]_block_invoke
+ ___54-[PowerUITTEManager monitorBatteryStateOfChargeChange]_block_invoke_2
+ ___58-[TTE_Model_SeB predictionFromFeatures:completionHandler:]_block_invoke
+ ___58-[TTE_Model_SeS predictionFromFeatures:completionHandler:]_block_invoke
+ ___60-[TTE_Model_Ultra predictionFromFeatures:completionHandler:]_block_invoke
+ ___62-[PowerUINotificationManager removeAllNotificationsExceptFor:]_block_invoke
+ ___62-[TTE_Model_SeriesB predictionFromFeatures:completionHandler:]_block_invoke
+ ___62-[TTE_Model_SeriesS predictionFromFeatures:completionHandler:]_block_invoke
+ ___66-[TTE_Model_SeB predictionFromFeatures:options:completionHandler:]_block_invoke
+ ___66-[TTE_Model_SeS predictionFromFeatures:options:completionHandler:]_block_invoke
+ ___67+[TTE_Model_SeB loadContentsOfURL:configuration:completionHandler:]_block_invoke
+ ___67+[TTE_Model_SeS loadContentsOfURL:configuration:completionHandler:]_block_invoke
+ ___68-[TTE_Model_Ultra predictionFromFeatures:options:completionHandler:]_block_invoke
+ ___69+[TTE_Model_Ultra loadContentsOfURL:configuration:completionHandler:]_block_invoke
+ ___70-[TTE_Model_SeriesB predictionFromFeatures:options:completionHandler:]_block_invoke
+ ___70-[TTE_Model_SeriesS predictionFromFeatures:options:completionHandler:]_block_invoke
+ ___71+[TTE_Model_SeriesB loadContentsOfURL:configuration:completionHandler:]_block_invoke
+ ___71+[TTE_Model_SeriesS loadContentsOfURL:configuration:completionHandler:]_block_invoke
+ ___84-[PowerUITTEManager updateLearningTableEntry:withTimeBuckets:withPaverage:andHours:]_block_invoke
+ ___block_descriptor_40_e42_v24?0"NSMutableDictionary"8"NSString"16l
+ ___block_descriptor_44_e8_32s_e19_"NSDictionary"8?0l
+ ___block_descriptor_48_e8_32s40s_e17_v16?0"NSArray"8l
+ ___chkstk_darwin
+ _objc_begin_catch
+ _objc_end_catch
+ _objc_msgSend$appendFormat:
+ _objc_msgSend$appendString:
+ _objc_msgSend$averagePower
+ _objc_msgSend$bytes
+ _objc_msgSend$caculateInferredTTE
+ _objc_msgSend$calculateActualPowerWithDefaults:withStartEnergy:withCurrentEnergy:
+ _objc_msgSend$calculateAndUpdatePaverageOnPluginDetected
+ _objc_msgSend$calculateTTEWithPower:
+ _objc_msgSend$changeStateTo:
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$confidenceWidth
+ _objc_msgSend$correctAveragePower:
+ _objc_msgSend$dataWithPropertyList:format:options:error:
+ _objc_msgSend$fetchLearningTable
+ _objc_msgSend$fetchPresentRemEnergy
+ _objc_msgSend$fetchPresentSOC
+ _objc_msgSend$fetchPresentTemperature
+ _objc_msgSend$fetchWatchModelType
+ _objc_msgSend$fileURLWithPath:isDirectory:
+ _objc_msgSend$findTimeBuckets:
+ _objc_msgSend$formatTTEToRightScale
+ _objc_msgSend$getCorrectedPower
+ _objc_msgSend$getInputFeaturesForTTEPrediction:
+ _objc_msgSend$getTTEDatafromSMC
+ _objc_msgSend$handleIsEnabledChangeWithFlag:
+ _objc_msgSend$initWithDefaultsDomain:withContextStore:
+ _objc_msgSend$initWithPrediction:
+ _objc_msgSend$initWithX1:x2:x3:x4:x5:x6:x7:x8:x9:
+ _objc_msgSend$inputFeatures
+ _objc_msgSend$isValid
+ _objc_msgSend$loadResultsWithDefaults:
+ _objc_msgSend$loadTTELearningTable
+ _objc_msgSend$loadTTEModelFromBundle:
+ _objc_msgSend$maxPower
+ _objc_msgSend$minPower
+ _objc_msgSend$monitorUnpluggedChange
+ _objc_msgSend$month
+ _objc_msgSend$postAnalyticsEventAtEnd:
+ _objc_msgSend$postAnalyticsEventAtPrediction
+ _objc_msgSend$postAnalyticsEventDurCorrection:
+ _objc_msgSend$postPredictionNotificationWithReason:
+ _objc_msgSend$postTTEPredictionNotification:
+ _objc_msgSend$predictTTEAt:withReason:
+ _objc_msgSend$predictedTTEWithStartTimeStamp:
+ _objc_msgSend$prediction
+ _objc_msgSend$processModelInference:
+ _objc_msgSend$readPlistToDictionary:
+ _objc_msgSend$recordDischargeSessionAt:
+ _objc_msgSend$reset
+ _objc_msgSend$runModelInferenceforTTEPrediction
+ _objc_msgSend$safeExtractDictionary:forKey:
+ _objc_msgSend$safeExtractNumber:forKey:
+ _objc_msgSend$safeFetchNumberFromDefaults:forKey:functionName:
+ _objc_msgSend$safeFetchPosFloatFromDefaults:forKey:
+ _objc_msgSend$safeFetchPosIntFromDefaults:forKey:
+ _objc_msgSend$searchValueForPlist:withKeyArray:
+ _objc_msgSend$setAveragePower:
+ _objc_msgSend$setConfidenceWidth:
+ _objc_msgSend$setInputFeatures:
+ _objc_msgSend$setTTE:
+ _objc_msgSend$setTtePreResultsStatus:
+ _objc_msgSend$setTtePredictionModelStatus:
+ _objc_msgSend$string
+ _objc_msgSend$stringForTriggerReason:
+ _objc_msgSend$ttePreResultsStatus
+ _objc_msgSend$ttePredictionModel
+ _objc_msgSend$ttePredictionParameters
+ _objc_msgSend$updateFeatureEnable
+ _objc_msgSend$updateLearningTable:
+ _objc_msgSend$updateLearningTableEntry:withTimeBuckets:withPaverage:andHours:
+ _objc_msgSend$updateTTEMonitorSession:
+ _objc_msgSend$validationLastPredSessionWithValidFlag:withActiveFlag:
+ _objc_msgSend$writeDictionaryToPlist:withFilePath:
+ _objc_msgSend$writeToURL:options:error:
+ _objc_msgSend$x1
+ _objc_msgSend$x2
+ _objc_msgSend$x3
+ _objc_msgSend$x4
+ _objc_msgSend$x5
+ _objc_msgSend$x6
+ _objc_msgSend$x7
+ _objc_msgSend$x8
+ _objc_msgSend$x9

```
