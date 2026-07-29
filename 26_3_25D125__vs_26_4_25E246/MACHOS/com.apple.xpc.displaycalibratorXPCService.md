## com.apple.xpc.displaycalibratorXPCService

> `/System/Library/CoreServices/Pro Display Calibrator.app/Contents/XPCServices/com.apple.xpc.displaycalibratorXPCService.xpc/Contents/MacOS/com.apple.xpc.displaycalibratorXPCService`

```diff

-212.24.0.0.0
-  __TEXT.__text: 0x7afc
-  __TEXT.__auth_stubs: 0x560
-  __TEXT.__objc_stubs: 0x20
-  __TEXT.__const: 0x9e
-  __TEXT.__oslogstring: 0x4f1
-  __TEXT.__cstring: 0xad4
-  __TEXT.__objc_methname: 0x16
-  __TEXT.__unwind_info: 0x190
-  __DATA_CONST.__auth_got: 0x2b8
-  __DATA_CONST.__got: 0x68
-  __DATA_CONST.__auth_ptr: 0x8
-  __DATA_CONST.__const: 0x328
-  __DATA_CONST.__cfstring: 0x100
+212.31.0.0.0
+  __TEXT.__text: 0x10804
+  __TEXT.__auth_stubs: 0x8d0
+  __TEXT.__objc_stubs: 0x80
+  __TEXT.__objc_methlist: 0x5c
+  __TEXT.__const: 0x2ca
+  __TEXT.__oslogstring: 0x5f4
+  __TEXT.__cstring: 0x1512
+  __TEXT.__objc_methname: 0x1fc
+  __TEXT.__swift5_typeref: 0x5d
+  __TEXT.__objc_classname: 0x4a
+  __TEXT.__objc_methtype: 0xd8
+  __TEXT.__constg_swiftt: 0x38
+  __TEXT.__swift5_fieldmd: 0x10
+  __TEXT.__swift5_types: 0x4
+  __TEXT.__unwind_info: 0x270
+  __DATA_CONST.__auth_got: 0x470
+  __DATA_CONST.__got: 0xf8
+  __DATA_CONST.__auth_ptr: 0x40
+  __DATA_CONST.__const: 0x498
+  __DATA_CONST.__cfstring: 0x460
+  __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA.__objc_selrefs: 0x8
-  __DATA.__data: 0x10
+  __DATA.__objc_const: 0x48
+  __DATA.__objc_selrefs: 0x50
+  __DATA.__objc_data: 0xb0
+  __DATA.__data: 0x88
   __DATA.__bss: 0xb0
   __DATA.__common: 0x4
   - /System/Library/Frameworks/CoreDisplay.framework/Versions/A/CoreDisplay

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/PrivateFrameworks/AmbientDisplay.framework/Versions/A/AmbientDisplay
+  - /System/Library/PrivateFrameworks/ProDisplayLibrary.framework/Versions/A/ProDisplayLibrary
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9526AA6D-3F24-3EC8-98E9-3B017FED3FB7
-  Functions: 170
-  Symbols:   176
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftOSLog.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  - /usr/lib/swift/libswiftsimd.dylib
+  UUID: 5365C565-C979-34CB-BA96-7590538A7528
+  Functions: 283
+  Symbols:   273
   CStrings:  0
 
Symbols:
+ _DisplayHID_GetTemperatureJ427
+ _IOHIDDeviceActivate
+ _IOHIDDeviceCancel
+ _IOHIDDeviceSetDispatchQueue
+ _J427_ApplyBLU
+ _J427_ApplyCCM
+ _J427_ApplyPRC
+ _J427_CommitCalibration
+ _J427_CommitCalibrationWithInfo
+ _J427_ConnectTrinity
+ _J427_ControlBSC
+ _J427_ControlDither
+ _J427_ControlLumLossThermalComp
+ _J427_ControlTrinityCabalCCM
+ _J427_ControlUnityDegamma
+ _J427_ControlWhitePoint2DT
+ _J427_Disable2DT
+ _J427_Disable2DU
+ _J427_DisableBIST
+ _J427_DisableCycling
+ _J427_DisableOverdrive
+ _J427_DisconnectTrinity
+ _J427_Enable2DT
+ _J427_Enable2DU
+ _J427_EnableBIST
+ _J427_FlashBLU
+ _J427_FlashCCM
+ _J427_FlashDegammaLUT
+ _J427_FlashPRC
+ _J427_PackBLU
+ _J427_PackBLUCompact
+ _J427_PackCCM
+ _J427_PackCalibrationInfo
+ _J427_PackPRC
+ _J427_Set18x32Pattern
+ _J427_SetAllLuma
+ _J427_SetAllLumaWithTCEnabled
+ _J427_SetBISTPattern
+ _J427_SetBISTPattern27
+ _J427_SetRefreshRate
+ _J427_SoftReset
+ _J427_StageAndApplyBLU
+ _J427_StageAndApplyBLUCompact
+ _J427_StageAndApplyCCM
+ _J427_StageAndApplyPRC
+ _J427_StageBLUData
+ _J427_StageCCMData
+ _J427_StagePRCData
+ _NSLog
+ _OBJC_CLASS_$_NSObject
+ _OBJC_CLASS_$__TtC41com_apple_xpc_displaycalibratorXPCService24ProDisplayLibraryWrapper
+ _OBJC_METACLASS_$_NSObject
+ _OBJC_METACLASS_$__TtC41com_apple_xpc_displaycalibratorXPCService24ProDisplayLibraryWrapper
+ _ProDisplayLibrary_PackBLU
+ _ProDisplayLibrary_PackBLU_Swift
+ _ProDisplayLibrary_PackCCM
+ _ProDisplayLibrary_PackCCM_Swift
+ _ProDisplayLibrary_PackCalibrationInfo
+ _ProDisplayLibrary_PackCalibrationInfo_Swift
+ _ProDisplayLibrary_PackPRC
+ _ProDisplayLibrary_PackPRC_Swift
+ _ProDisplayLibrary_dateFromTimeValue_Swift
+ _ProDisplay_CommitUserCalibrationJ427
+ _ProDisplay_CreateHIDDeviceForContainerID_J427
+ _ProDisplay_DateFromTimeValue
+ _ProDisplay_DeleteCalibrationInfo_J427
+ _ProDisplay_GetCalibrationInfo_J427
+ _ProDisplay_PackCalibrationInfofromPDLJ427
+ _ProDisplay_RegisterHIDCallback_J427
+ ___memcpy_chk
+ __objc_empty_cache
+ __swiftEmptyArrayStorage
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftOSLog
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftsimd
+ _malloc
+ _malloc_size
+ _memmove
+ _objc_allocWithZone
+ _objc_autoreleaseReturnValue
+ _objc_msgSendSuper2
+ _objc_opt_self
+ _swift_allocObject
+ _swift_arrayInitWithCopy
+ _swift_arrayInitWithTakeBackToFront
+ _swift_arrayInitWithTakeFrontToBack
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_errorRelease
+ _swift_getTypeByMangledNameInContext2
+ _swift_getWitnessTable
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_release
+ _time
- ___stderrp
- ___stdoutp
- _fprintf
- _objc_retainAutoreleaseReturnValue

```
