## HSTouchHIDService

> `/System/Library/HIDPlugins/ServicePlugins/HSTouchHIDService.plugin/Contents/MacOS/HSTouchHIDService`

```diff

-9420.2.0.0.0
-  __TEXT.__text: 0xc69e0
-  __TEXT.__auth_stubs: 0x16f0
-  __TEXT.__objc_stubs: 0x5f40
-  __TEXT.__init_offsets: 0x11f0
-  __TEXT.__objc_methlist: 0x4808
-  __TEXT.__const: 0x3e4e
-  __TEXT.__gcc_except_tab: 0xcf30
-  __TEXT.__cstring: 0xada3
-  __TEXT.__oslogstring: 0x3267
-  __TEXT.__objc_methname: 0x6af3
-  __TEXT.__objc_classname: 0xb5c
-  __TEXT.__objc_methtype: 0x52ab
-  __TEXT.__unwind_info: 0x4158
-  __DATA_CONST.__auth_got: 0xb88
-  __DATA_CONST.__got: 0x228
-  __DATA_CONST.__const: 0x1b50
-  __DATA_CONST.__cfstring: 0x6980
-  __DATA_CONST.__objc_classlist: 0x380
+9430.5.0.0.0
+  __TEXT.__text: 0xcb1b8
+  __TEXT.__auth_stubs: 0x1720
+  __TEXT.__objc_stubs: 0x67e0
+  __TEXT.__init_offsets: 0x1210
+  __TEXT.__objc_methlist: 0x4c40
+  __TEXT.__const: 0x3e6e
+  __TEXT.__gcc_except_tab: 0xd660
+  __TEXT.__cstring: 0xb32e
+  __TEXT.__oslogstring: 0x37f3
+  __TEXT.__objc_methname: 0x762e
+  __TEXT.__objc_classname: 0xbb7
+  __TEXT.__objc_methtype: 0x5879
+  __TEXT.__unwind_info: 0x4340
+  __DATA_CONST.__auth_got: 0xba0
+  __DATA_CONST.__got: 0x230
+  __DATA_CONST.__const: 0x1c40
+  __DATA_CONST.__cfstring: 0x6cc0
+  __DATA_CONST.__objc_classlist: 0x3a0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x298
-  __DATA_CONST.__objc_intobj: 0x600
+  __DATA_CONST.__objc_superrefs: 0x2b0
+  __DATA_CONST.__objc_intobj: 0x618
   __DATA_CONST.__objc_doubleobj: 0xc0
   __DATA_CONST.__objc_arraydata: 0x588
   __DATA_CONST.__objc_arrayobj: 0x150
   __DATA_CONST.__objc_floatobj: 0x20
   __DATA_CONST.__objc_dictobj: 0x258
-  __DATA.__objc_const: 0x8708
-  __DATA.__objc_selrefs: 0x1c88
-  __DATA.__objc_ivar: 0x598
-  __DATA.__objc_data: 0x2300
+  __DATA.__objc_const: 0x8f30
+  __DATA.__objc_selrefs: 0x1ec8
+  __DATA.__objc_ivar: 0x61c
+  __DATA.__objc_data: 0x2440
   __DATA.__data: 0x14d0
   __DATA.__bss: 0xc0
   __DATA.__common: 0x890

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9252E0B5-B893-338A-9A19-492CD3281FE7
-  Functions: 4622
-  Symbols:   29696
+  UUID: D76A8685-9992-3F43-A209-A18138068DC6
+  Functions: 4733
+  Symbols:   30467
   CStrings:  0
 
Symbols:
+ +[HSTHelpers findAncestorHIDDeviceForService:]
+ +[HSTHelpers findAncestorHIDDeviceForService:].cold.1
+ -[DeviceInfoManager .cxx_destruct]
+ -[DeviceInfoManager colorID]
+ -[DeviceInfoManager dealloc]
+ -[DeviceInfoManager deregisterForDeviceManagementMatching]
+ -[DeviceInfoManager dictionary]
+ -[DeviceInfoManager fetchDeviceInfo]
+ -[DeviceInfoManager handleDeviceManagementMatching:]
+ -[DeviceInfoManager hardwareID]
+ -[DeviceInfoManager hidElementMatchingUsagePage:usage:]
+ -[DeviceInfoManager initWithService:callback:]
+ -[DeviceInfoManager locationID]
+ -[DeviceInfoManager manufacturer]
+ -[DeviceInfoManager mtfwVersion]
+ -[DeviceInfoManager populateDeviceInfoFrom:]
+ -[DeviceInfoManager powerFWVersion]
+ -[DeviceInfoManager productID]
+ -[DeviceInfoManager product]
+ -[DeviceInfoManager queue]
+ -[DeviceInfoManager radioFWVersion]
+ -[DeviceInfoManager registerForDeviceManagementMatching]
+ -[DeviceInfoManager registerForDeviceManagementMatching].cold.1
+ -[DeviceInfoManager registerForDeviceManagementMatching].cold.2
+ -[DeviceInfoManager registryNumberPropertyForKey:]
+ -[DeviceInfoManager registryPropertyForKey:]
+ -[DeviceInfoManager registryStringPropertyForKey:]
+ -[DeviceInfoManager serialNumber]
+ -[DeviceInfoManager setColorID:]
+ -[DeviceInfoManager setHardwareID:]
+ -[DeviceInfoManager setLocationID:]
+ -[DeviceInfoManager setManufacturer:]
+ -[DeviceInfoManager setMtfwVersion:]
+ -[DeviceInfoManager setPowerFWVersion:]
+ -[DeviceInfoManager setProduct:]
+ -[DeviceInfoManager setProductID:]
+ -[DeviceInfoManager setQueue:]
+ -[DeviceInfoManager setRadioFWVersion:]
+ -[DeviceInfoManager setSerialNumber:]
+ -[DeviceInfoManager setStfwVersion:]
+ -[DeviceInfoManager setVendorID:]
+ -[DeviceInfoManager stfwVersion]
+ -[DeviceInfoManager vendorID]
+ -[HSTTelemetryAnalyticsStage .cxx_construct]
+ -[HSTTelemetryAnalyticsStage .cxx_destruct]
+ -[HSTTelemetryAnalyticsStage _handleFrame:]
+ -[HSTTelemetryAnalyticsStage _initializeReportIdMap]
+ -[HSTTelemetryAnalyticsStage _logPathReports]
+ -[HSTTelemetryAnalyticsStage _sendAnalyticsEvent:payload:]
+ -[HSTTelemetryAnalyticsStage _setupPeriodicTimer]
+ -[HSTTelemetryAnalyticsStage _trackReportID:]
+ -[HSTTelemetryAnalyticsStage dealloc]
+ -[HSTTelemetryAnalyticsStage handleConsume:]
+ -[HSTTelemetryAnalyticsStage initWithQueue:]
+ -[MTTrackpadUberAlg algButtonStateManager]
+ -[MTTrackpadUberAlg cacheAndUpdateDeviceButtonState:currentDeviceTimestampSec:isTouching:]
+ -[MTTrackpadUberAlg canDelayClicks]
+ -[MTTrackpadUberAlg setAlgButtonStateManager:]
+ -[MTTrackpadUberAlg updateClickDelayState:]
+ -[TrackpadAlgButtonStateManager cacheDeviceButtonState:shouldDelayClick:shouldSecondaryClick:currentDeviceTimestampSec:isTouching:]
+ -[TrackpadAlgButtonStateManager cachedDeviceButtonState]
+ -[TrackpadAlgButtonStateManager clearState]
+ -[TrackpadAlgButtonStateManager currentlyDelayingClick]
+ -[TrackpadAlgButtonStateManager debug]
+ -[TrackpadAlgButtonStateManager delayDownClick:until:]
+ -[TrackpadAlgButtonStateManager delayedButtonState]
+ -[TrackpadAlgButtonStateManager delayedDownClickIsQueued]
+ -[TrackpadAlgButtonStateManager delayedDownClickTimestampSec]
+ -[TrackpadAlgButtonStateManager downClickDelaySec]
+ -[TrackpadAlgButtonStateManager fwDeviceButtonState]
+ -[TrackpadAlgButtonStateManager handleButtonStateChange:currentDeviceButtonState:shouldDelayClick:shouldSecondaryClick:currentDeviceTimestampSec:]
+ -[TrackpadAlgButtonStateManager init]
+ -[TrackpadAlgButtonStateManager newClickBlockedDueToExistingDelay]
+ -[TrackpadAlgButtonStateManager setCachedDeviceButtonState:]
+ -[TrackpadAlgButtonStateManager setCurrentlyDelayingClick:]
+ -[TrackpadAlgButtonStateManager setDelayedButtonState:]
+ -[TrackpadAlgButtonStateManager setDelayedDownClickTimestampSec:]
+ -[TrackpadAlgButtonStateManager setFwDeviceButtonState:]
+ -[TrackpadAlgButtonStateManager setNewClickBlockedDueToExistingDelay:]
+ -[TrackpadAlgButtonStateManager setUpClickOccuredDuringDelay:]
+ -[TrackpadAlgButtonStateManager upClickOccuredDuringDelay]
+ -[TrackpadAlgButtonStateManager updateCachedButtonState:currentDeviceTimestampSec:isTouching:]
+ -[TrackpadAlgButtonStateManager updateFwButtonStateTo:]
+ -[TrackpadFirmwareManager deviceInfoManager]
+ -[TrackpadFirmwareManager handleCancelEvent:]
+ -[TrackpadFirmwareManager handleGetPropertyEvent:]
+ -[TrackpadFirmwareManager queue]
+ -[TrackpadFirmwareManager setDeviceInfoManager:]
+ -[TrackpadFirmwareManager setQueue:]
+ /AppleInternal/Library/BuildRoots/4~CH89ugBgKxRh20ueuDiejpNk-7EJnvfd2gPjKJg/Library/Caches/com.apple.xbs/Sources/HIDSensingPipeline/HIDSensingPipeline/
+ /AppleInternal/Library/BuildRoots/4~CH89ugBgKxRh20ueuDiejpNk-7EJnvfd2gPjKJg/Library/Caches/com.apple.xbs/Sources/HIDSensingPipeline/HIDSensingUtil/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSMachPortListener.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSObserverStage.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSPUtil.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSPlaybackStage.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSPreferenceStage.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRecordingPlaybackStage+Remote.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRecordingPlaybackStage.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRecordingStage.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRemoteObject+Additions.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRemoteObject.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSServerStage.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSServiceDirectory.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSSocketListener.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSStage+Util.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSStage.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSStageProxy.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingUtil.a(HSCoder.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingUtil.a(HSSocket.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libHIDSensingUtil.a(HSTime.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(Contact.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTBackboardBridge.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTCREventGenerator.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTCircularBuffer.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTContactStabilizer.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTCoreAnalytics.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTEvent.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTFrame+Python.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTFrame.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTFrameParser.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTHIDEventGenerator.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTHIDEventStatistics.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTHIDEvents.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTPencilVirtualService.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTPipeline_vers.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTRecordingManager.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTSensingAlgs.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTServerStage.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTTipOffsetFilter.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(Types.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTActionEvent_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordCyclingTrackpad_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordCycling_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordGestureSet_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordIntegrating_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordTable_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTFingerEllipseTip_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTFingerToPathMap_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceBehavior_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceConfig.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceFilter_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceManagement_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceThresholding_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTGestureConfig_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTHIDEventAppend.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTHandMotion_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTHandStatistics_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTPListGestureConfig_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTParameterFactory_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTParserPath_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTPathStates_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTRestZoneIntegrator_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTSlideGesture_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTSurfaceDimensions_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTTapDragManager_.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTTrackpadUberAlg.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(TrackpadAlgButtonStateManager.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(USBKey.o)
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTPipeline.build/DerivedSources/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/DerivedSources/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuationManager.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuationMultipliers.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuationTone.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuationWaveform.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuatorLimits.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/CoreAccessoryManager.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/DeviceInfoManager.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/EmbeddedTrackpadFirmwareManager.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/EmbeddedTrackpadHIDEventProcessor.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/FirmwareUtil.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSMousePipelineCreation.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTFirmwareManager.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTHelpers.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTPipelineCreation.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTSAPipelineCreation.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTTelemetryAnalyticsStage.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTouchHIDService.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTouchHIDService_vers.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTrackpadDefs.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTrackpadPipelineCreation.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MTGestureConfigGenerator.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MTPluginLogging.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MTPreferences.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MacOSTrackpadHIDEventProcessor.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MacTrackpadBridge.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MomentumCurve.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MouseBridge.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/PeppyHIDService.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/PointerBridge.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/PointerHIDEventProcessor.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/PointerSettings.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadActuatorStage.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadAlgStage.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadBridge.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadFirmwareManager.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadHIDEventProcessor.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadMomentumGeneratorStage.o
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/HIDSensingTouch/HSTPipeline/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/HIDSensingTouch/HSTPipeline/Helpers/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/HIDSensingTouch/HSTouchHIDService/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/Alg/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/Alg/Parser/Force/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/Alg/Parser/Gestures/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/Alg/Parser/PathsNHands/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PostAlg/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PostAlg/EventProcessors/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PostAlg/TrackpadActuatorStage/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PreAlg/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PreAlg/Bridges/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PreAlg/Bridges/Managers/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PreAlg/FirmwareManagers/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/Plugin/
+ /AppleInternal/Library/BuildRoots/4~CH9AugD785uk0xSytG-LI3nZdoOFfhbflu8ee_Y/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/Plugin/Parser/
+ DeviceInfoManager.mm
+ GCC_except_table194
+ GCC_except_table206
+ GCC_except_table218
+ GCC_except_table223
+ GCC_except_table224
+ GCC_except_table244
+ GCC_except_table248
+ GCC_except_table249
+ GCC_except_table250
+ HSTHelpers.mm
+ HSTTelemetryAnalyticsStage.mm
+ OBJC_IVAR_$_DeviceInfoManager._callback
+ OBJC_IVAR_$_DeviceInfoManager._colorID
+ OBJC_IVAR_$_DeviceInfoManager._dmMatchedIterator
+ OBJC_IVAR_$_DeviceInfoManager._dmMatchedNotifierPortRef
+ OBJC_IVAR_$_DeviceInfoManager._hardwareID
+ OBJC_IVAR_$_DeviceInfoManager._locationID
+ OBJC_IVAR_$_DeviceInfoManager._manufacturer
+ OBJC_IVAR_$_DeviceInfoManager._mtfwVersion
+ OBJC_IVAR_$_DeviceInfoManager._powerFWVersion
+ OBJC_IVAR_$_DeviceInfoManager._product
+ OBJC_IVAR_$_DeviceInfoManager._productID
+ OBJC_IVAR_$_DeviceInfoManager._queue
+ OBJC_IVAR_$_DeviceInfoManager._radioFWVersion
+ OBJC_IVAR_$_DeviceInfoManager._serialNumber
+ OBJC_IVAR_$_DeviceInfoManager._service
+ OBJC_IVAR_$_DeviceInfoManager._stfwVersion
+ OBJC_IVAR_$_DeviceInfoManager._vendorID
+ OBJC_IVAR_$_HSTTelemetryAnalyticsStage._periodicTimer
+ OBJC_IVAR_$_HSTTelemetryAnalyticsStage._queue
+ OBJC_IVAR_$_HSTTelemetryAnalyticsStage._receivedMask
+ OBJC_IVAR_$_HSTTelemetryAnalyticsStage._reportIdToBitMap
+ OBJC_IVAR_$_MTTrackpadUberAlg._algButtonStateManager
+ OBJC_IVAR_$_MTTrackpadUberAlg._shouldDelayClick
+ OBJC_IVAR_$_TrackpadAlgButtonStateManager._cachedDeviceButtonState
+ OBJC_IVAR_$_TrackpadAlgButtonStateManager._currentlyDelayingClick
+ OBJC_IVAR_$_TrackpadAlgButtonStateManager._delayedButtonState
+ OBJC_IVAR_$_TrackpadAlgButtonStateManager._delayedDownClickTimestampSec
+ OBJC_IVAR_$_TrackpadAlgButtonStateManager._downClickDelaySec
+ OBJC_IVAR_$_TrackpadAlgButtonStateManager._fwDeviceButtonState
+ OBJC_IVAR_$_TrackpadAlgButtonStateManager._newClickBlockedDueToExistingDelay
+ OBJC_IVAR_$_TrackpadAlgButtonStateManager._upClickOccuredDuringDelay
+ OBJC_IVAR_$_TrackpadFirmwareManager._deviceInfoManager
+ OBJC_IVAR_$_TrackpadFirmwareManager._queue
+ TrackpadAlgButtonStateManager.mm
+ _AnalyticsSendEventLazy
+ _IOObjectConformsTo
+ _IORegistryEntryCreateIterator
+ _OBJC_CLASS_$_DeviceInfoManager
+ _OBJC_CLASS_$_HIDDevice
+ _OBJC_CLASS_$_HSTHelpers
+ _OBJC_CLASS_$_HSTTelemetryAnalyticsStage
+ _OBJC_CLASS_$_TrackpadAlgButtonStateManager
+ _OBJC_METACLASS_$_DeviceInfoManager
+ _OBJC_METACLASS_$_HSTHelpers
+ _OBJC_METACLASS_$_HSTTelemetryAnalyticsStage
+ _OBJC_METACLASS_$_TrackpadAlgButtonStateManager
+ __29-[HSTouchHIDService activate]_block_invoke.185
+ __36-[DeviceInfoManager fetchDeviceInfo]_block_invoke.49
+ __Block_byref_object_copy_.434
+ __Block_byref_object_dispose_.435
+ __OBJC_$_CLASS_METHODS_HSTHelpers
+ __OBJC_$_INSTANCE_METHODS_DeviceInfoManager
+ __OBJC_$_INSTANCE_METHODS_HSTTelemetryAnalyticsStage
+ __OBJC_$_INSTANCE_METHODS_TrackpadAlgButtonStateManager
+ __OBJC_$_INSTANCE_VARIABLES_DeviceInfoManager
+ __OBJC_$_INSTANCE_VARIABLES_HSTTelemetryAnalyticsStage
+ __OBJC_$_INSTANCE_VARIABLES_TrackpadAlgButtonStateManager
+ __OBJC_$_PROP_LIST_DeviceInfoManager
+ __OBJC_$_PROP_LIST_TrackpadAlgButtonStateManager
+ __OBJC_CLASS_RO_$_DeviceInfoManager
+ __OBJC_CLASS_RO_$_HSTHelpers
+ __OBJC_CLASS_RO_$_HSTTelemetryAnalyticsStage
+ __OBJC_CLASS_RO_$_TrackpadAlgButtonStateManager
+ __OBJC_METACLASS_RO_$_DeviceInfoManager
+ __OBJC_METACLASS_RO_$_HSTHelpers
+ __OBJC_METACLASS_RO_$_HSTTelemetryAnalyticsStage
+ __OBJC_METACLASS_RO_$_TrackpadAlgButtonStateManager
+ __ZL17dmMatchedCallbackPvj
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIhhEENS_22__unordered_map_hasherIhS2_NS_4hashIhEENS_8equal_toIhEELb1EEENS_21__unordered_map_equalIhS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE11__do_rehashILb1EEEvm
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIhhEENS_22__unordered_map_hasherIhS2_NS_4hashIhEENS_8equal_toIhEELb1EEENS_21__unordered_map_equalIhS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE25__emplace_unique_key_argsIhJRKNS_21piecewise_construct_tENS_5tupleIJRKhEEENSI_IJEEEEEENS_4pairINS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEEbEERKT_DpOT0_
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIhhEENS_22__unordered_map_hasherIhS2_NS_4hashIhEENS_8equal_toIhEELb1EEENS_21__unordered_map_equalIhS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE4findIhEENS_15__hash_iteratorIPNS_11__hash_nodeIS2_PvEEEERKT_
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIhhEENS_22__unordered_map_hasherIhS2_NS_4hashIhEENS_8equal_toIhEELb1EEENS_21__unordered_map_equalIhS2_S7_S5_Lb1EEENS_9allocatorIS2_EEE8__rehashILb1EEEvm
+ __ZNSt3__112__hash_tableINS_17__hash_value_typeIhhEENS_22__unordered_map_hasherIhS2_NS_4hashIhEENS_8equal_toIhEELb1EEENS_21__unordered_map_equalIhS2_S7_S5_Lb1EEENS_9allocatorIS2_EEED2Ev
+ __ZZ52-[HSTTelemetryAnalyticsStage _initializeReportIdMap]E9reportIds
+ ___36-[DeviceInfoManager fetchDeviceInfo]_block_invoke
+ ___44-[DeviceInfoManager populateDeviceInfoFrom:]_block_invoke
+ ___45-[TrackpadFirmwareManager _handleResetEvent:]_block_invoke
+ ___49-[HSTTelemetryAnalyticsStage _setupPeriodicTimer]_block_invoke
+ ___58-[HSTTelemetryAnalyticsStage _sendAnalyticsEvent:payload:]_block_invoke
+ ___block_descriptor_40_ea8_32s_e19_"NSDictionary"8?0l
+ ___block_descriptor_40_ea8_32s_e22_v16?0"NSDictionary"8l
+ ___block_descriptor_40_ea8_32s_e35_v32?0"NSString"8"NSObject"16^B24l
+ ___block_descriptor_48_ea8_32s40s_e39_v32?0"NSString"8"NSDictionary"16^B24l
+ ___block_descriptor_56_ea8_32s40s48s_e37_v32?0"NSString"8"HIDElement"16^B24l
+ ___copy_helper_block_ea8_32s40s48s
+ ___destroy_helper_block_ea8_32s40s48s
+ _objc_msgSend$_initializeReportIdMap
+ _objc_msgSend$_logPathReports
+ _objc_msgSend$_sendAnalyticsEvent:payload:
+ _objc_msgSend$_setupPeriodicTimer
+ _objc_msgSend$_trackReportID:
+ _objc_msgSend$algButtonStateManager
+ _objc_msgSend$cacheAndUpdateDeviceButtonState:currentDeviceTimestampSec:isTouching:
+ _objc_msgSend$cacheDeviceButtonState:shouldDelayClick:shouldSecondaryClick:currentDeviceTimestampSec:isTouching:
+ _objc_msgSend$cachedDeviceButtonState
+ _objc_msgSend$canDelayClicks
+ _objc_msgSend$colorID
+ _objc_msgSend$commitElements:direction:error:
+ _objc_msgSend$currentlyDelayingClick
+ _objc_msgSend$dataValue
+ _objc_msgSend$delayDownClick:until:
+ _objc_msgSend$delayedButtonState
+ _objc_msgSend$delayedDownClickIsQueued
+ _objc_msgSend$delayedDownClickTimestampSec
+ _objc_msgSend$deviceInfoManager
+ _objc_msgSend$downClickDelaySec
+ _objc_msgSend$elementsMatching:
+ _objc_msgSend$enumerateKeysAndObjectsUsingBlock:
+ _objc_msgSend$fetchDeviceInfo
+ _objc_msgSend$findAncestorHIDDeviceForService:
+ _objc_msgSend$firstObject
+ _objc_msgSend$fwDeviceButtonState
+ _objc_msgSend$handleButtonStateChange:currentDeviceButtonState:shouldDelayClick:shouldSecondaryClick:currentDeviceTimestampSec:
+ _objc_msgSend$hardwareID
+ _objc_msgSend$hidElementMatchingUsagePage:usage:
+ _objc_msgSend$initWithData:encoding:
+ _objc_msgSend$initWithService:callback:
+ _objc_msgSend$integerValue
+ _objc_msgSend$isTouching
+ _objc_msgSend$locationID
+ _objc_msgSend$manufacturer
+ _objc_msgSend$mtfwVersion
+ _objc_msgSend$newClickBlockedDueToExistingDelay
+ _objc_msgSend$numberWithInteger:
+ _objc_msgSend$openWithOptions:error:
+ _objc_msgSend$populateDeviceInfoFrom:
+ _objc_msgSend$powerFWVersion
+ _objc_msgSend$product
+ _objc_msgSend$productID
+ _objc_msgSend$radioFWVersion
+ _objc_msgSend$registryNumberPropertyForKey:
+ _objc_msgSend$registryStringPropertyForKey:
+ _objc_msgSend$setAlgButtonStateManager:
+ _objc_msgSend$setCachedDeviceButtonState:
+ _objc_msgSend$setColorID:
+ _objc_msgSend$setCurrentlyDelayingClick:
+ _objc_msgSend$setDelayedButtonState:
+ _objc_msgSend$setDelayedDownClickTimestampSec:
+ _objc_msgSend$setDeviceInfoManager:
+ _objc_msgSend$setFwDeviceButtonState:
+ _objc_msgSend$setHardwareID:
+ _objc_msgSend$setMtfwVersion:
+ _objc_msgSend$setNewClickBlockedDueToExistingDelay:
+ _objc_msgSend$setPowerFWVersion:
+ _objc_msgSend$setProductID:
+ _objc_msgSend$setRadioFWVersion:
+ _objc_msgSend$setStfwVersion:
+ _objc_msgSend$setUpClickOccuredDuringDelay:
+ _objc_msgSend$stfwVersion
+ _objc_msgSend$subdataWithRange:
+ _objc_msgSend$upClickOccuredDuringDelay
+ _objc_msgSend$updateCachedButtonState:currentDeviceTimestampSec:isTouching:
+ _objc_msgSend$updateClickDelayState:
+ _objc_msgSend$updateFwButtonStateTo:
+ _objc_msgSend$vendorID
- /AppleInternal/Library/BuildRoots/4~CCwXugCp_vSDRpCkERhsruBKOspWQctIoANd5sY/Library/Caches/com.apple.xbs/Sources/HIDSensingPipeline/HIDSensingPipeline/
- /AppleInternal/Library/BuildRoots/4~CCwXugCp_vSDRpCkERhsruBKOspWQctIoANd5sY/Library/Caches/com.apple.xbs/Sources/HIDSensingPipeline/HIDSensingUtil/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSMachPortListener.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSObserverStage.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSPUtil.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSPlaybackStage.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSPreferenceStage.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRecordingPlaybackStage+Remote.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRecordingPlaybackStage.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRecordingStage.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRemoteObject+Additions.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSRemoteObject.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSServerStage.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSServiceDirectory.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSSocketListener.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSStage+Util.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSStage.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingPipeline.a(HSStageProxy.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingUtil.a(HSCoder.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingUtil.a(HSSocket.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/libHIDSensingUtil.a(HSTime.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(Contact.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTBackboardBridge.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTCREventGenerator.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTCircularBuffer.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTContactStabilizer.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTCoreAnalytics.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTEvent.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTFrame+Python.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTFrame.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTFrameParser.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTHIDEventGenerator.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTHIDEventStatistics.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTHIDEvents.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTPencilVirtualService.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTPipeline_vers.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTRecordingManager.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTSensingAlgs.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTServerStage.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTTipOffsetFilter.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libHSTPipeline.a(Types.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTActionEvent_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordCyclingTrackpad_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordCycling_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordGestureSet_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordIntegrating_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTChordTable_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTFingerEllipseTip_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTFingerToPathMap_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceBehavior_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceConfig.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceFilter_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceManagement_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTForceThresholding_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTGestureConfig_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTHIDEventAppend.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTHandMotion_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTHandStatistics_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTPListGestureConfig_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTParameterFactory_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTParserPath_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTPathStates_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTRestZoneIntegrator_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTSlideGesture_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTSurfaceDimensions_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTTapDragManager_.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(MTTrackpadUberAlg.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/Symbols/BuiltProducts/libTrackpadHostAlg.a(USBKey.o)
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTPipeline.build/DerivedSources/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/DerivedSources/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuationManager.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuationMultipliers.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuationTone.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuationWaveform.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/ActuatorLimits.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/CoreAccessoryManager.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/EmbeddedTrackpadFirmwareManager.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/EmbeddedTrackpadHIDEventProcessor.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/FirmwareUtil.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSMousePipelineCreation.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTFirmwareManager.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTPipelineCreation.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTSAPipelineCreation.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTouchHIDService.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTouchHIDService_vers.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTrackpadDefs.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/HSTrackpadPipelineCreation.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MTGestureConfigGenerator.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MTPluginLogging.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MTPreferences.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MacOSTrackpadHIDEventProcessor.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MacTrackpadBridge.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MomentumCurve.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/MouseBridge.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/PeppyHIDService.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/PointerBridge.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/PointerHIDEventProcessor.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/PointerSettings.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadActuatorStage.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadAlgStage.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadBridge.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadFirmwareManager.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadHIDEventProcessor.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Binaries/Multitouch_executables/install/TempContent/Objects/MultitouchSoftware.build/HSTouchHIDService.build/Objects-normal/arm64e/TrackpadMomentumGeneratorStage.o
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/HIDSensingTouch/HSTPipeline/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/HIDSensingTouch/HSTouchHIDService/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/Alg/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/Alg/Parser/Force/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/Alg/Parser/Gestures/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/Alg/Parser/PathsNHands/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PostAlg/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PostAlg/EventProcessors/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PostAlg/TrackpadActuatorStage/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PreAlg/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PreAlg/Bridges/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PreAlg/Bridges/Managers/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/MT2TPHIDService/HSTrackpad/PreAlg/FirmwareManagers/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/Plugin/
- /AppleInternal/Library/BuildRoots/4~CCwZugC2eqXBLVuHcg7W7d5xPWxHDje4gt9tJnU/Library/Caches/com.apple.xbs/Sources/Multitouch_executables/Plugin/Parser/
- GCC_except_table186
- GCC_except_table187
- GCC_except_table204
- GCC_except_table210
- GCC_except_table216
- GCC_except_table236
- GCC_except_table237
- GCC_except_table238
- GCC_except_table239
- GCC_except_table240
- GCC_except_table241
- GCC_except_table242
- __29-[HSTouchHIDService activate]_block_invoke.183
- __Block_byref_object_copy_.433
- __Block_byref_object_dispose_.434

```
