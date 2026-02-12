## Portrait

> `/System/iOSSupport/System/Library/PrivateFrameworks/Portrait.framework/Versions/A/Portrait`

```diff

-492.40.6.0.0
-  __TEXT.__text: 0xa1b78
-  __TEXT.__auth_stubs: 0x1500
+492.60.5.0.1
+  __TEXT.__text: 0xa5268
+  __TEXT.__auth_stubs: 0x1540
   __TEXT.__delay_stubs: 0x2ec
   __TEXT.__delay_helper: 0x230
-  __TEXT.__objc_methlist: 0x99ac
-  __TEXT.__const: 0x21260
-  __TEXT.__cstring: 0x72b4
-  __TEXT.__oslogstring: 0x4c3b
-  __TEXT.__gcc_except_tab: 0x18a0
+  __TEXT.__objc_methlist: 0x9e94
+  __TEXT.__const: 0x21320
+  __TEXT.__cstring: 0x749a
+  __TEXT.__oslogstring: 0x4da1
+  __TEXT.__gcc_except_tab: 0x1ad4
   __TEXT.__ustring: 0x30
-  __TEXT.__unwind_info: 0x21c8
-  __TEXT.__objc_classname: 0x13cd
-  __TEXT.__objc_methname: 0x1b084
-  __TEXT.__objc_methtype: 0x594e
-  __TEXT.__objc_stubs: 0xffe0
-  __DATA_CONST.__got: 0x968
-  __DATA_CONST.__const: 0xa78
-  __DATA_CONST.__objc_classlist: 0x580
+  __TEXT.__unwind_info: 0x2260
+  __TEXT.__objc_classname: 0x1489
+  __TEXT.__objc_methname: 0x1c153
+  __TEXT.__objc_methtype: 0x5b9f
+  __TEXT.__objc_stubs: 0x10740
+  __DATA_CONST.__got: 0x998
+  __DATA_CONST.__const: 0xaa0
+  __DATA_CONST.__objc_classlist: 0x5b8
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5118
+  __DATA_CONST.__objc_selrefs: 0x53b8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_classrefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x4f0
+  __DATA_CONST.__objc_superrefs: 0x518
   __DATA_CONST.__objc_arraydata: 0x878
   __DATA_CONST.__vfx_script_tbl: 0x50
   __DATA_CONST.__vfx_script_tbx: 0x48
-  __AUTH_CONST.__auth_got: 0xb20
-  __AUTH_CONST.__const: 0x400
-  __AUTH_CONST.__cfstring: 0x56e0
-  __AUTH_CONST.__objc_const: 0x1d240
+  __AUTH_CONST.__auth_got: 0xb40
+  __AUTH_CONST.__const: 0x420
+  __AUTH_CONST.__cfstring: 0x5940
+  __AUTH_CONST.__objc_const: 0x1e218
   __AUTH_CONST.__objc_intobj: 0xbb8
   __AUTH_CONST.__objc_arrayobj: 0x1c8
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH_CONST.__objc_dictobj: 0x168
-  __AUTH.__objc_data: 0x13b0
+  __AUTH.__objc_data: 0x1540
   __AUTH.__data: 0x9e0
-  __DATA.__objc_ivar: 0x17b4
+  __DATA.__objc_ivar: 0x18e8
   __DATA.__data: 0x808
-  __DATA.__bss: 0x190
-  __DATA_DIRTY.__objc_data: 0x2350
+  __DATA.__bss: 0x1a0
+  __DATA_DIRTY.__objc_data: 0x23f0
   __DATA_DIRTY.__data: 0x4
   __DATA_DIRTY.__bss: 0xcc8
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 74D82244-4518-3EC9-A0CC-664D6C2F9C67
-  Functions: 4113
-  Symbols:   10972
+  UUID: 2EFA0DCB-EBD3-39CE-A7EB-3DBF425C157A
+  Functions: 4234
+  Symbols:   11293
   CStrings:  0
 
Symbols:
+ +[PTEffectColorTemperatureEstimation RGBFromNormalizedColorTemperature:]
+ +[PTEffectUtil applyDeadZoneOnValue:deadZoneFactor:valueRange:newValue:edgeEMACoefficient:]
+ +[PTEffectUtil applyStepFunctionOnValue:min:max:levels:]
+ -[PTEffectDebugLayer initWithMetalContext:effectRelighting:ringLightEstimation:effectDescritor:renderState:util:colorConversion:msrColorPyramid:vfxRenderEffect:depthConverter:disparityFixedFocus:faceDisparityArray:focusDisparityRaw:focusDisparityModifiers:]
+ -[PTEffectDescriptor ringLightConfig]
+ -[PTEffectFaceLuxEstimation .cxx_destruct]
+ -[PTEffectFaceLuxEstimation computeFaceLux:frameIndex:]
+ -[PTEffectFaceLuxEstimation computeFaceLux:frameIndex:].cold.1
+ -[PTEffectFaceLuxEstimation computeFaceLux:frameIndex:].cold.2
+ -[PTEffectFaceLuxEstimation computeFaceLux:frameIndex:].cold.3
+ -[PTEffectFaceLuxEstimation faceLuxLevel:inColorBuffer:frameIndex:]
+ -[PTEffectFaceLuxEstimation faceLuxLevel:inColorBuffer:frameIndex:].cold.1
+ -[PTEffectFaceLuxEstimation faceLuxLevel:inColorBuffer:frameIndex:].cold.2
+ -[PTEffectFaceLuxEstimation faceLuxLevelFromAEStats:globalLuxLevel:frameIndex:]
+ -[PTEffectFaceLuxEstimation faceLuxLevelFromAEStats:globalLuxLevel:frameIndex:].cold.1
+ -[PTEffectFaceLuxEstimation faceLuxLevelFromAEStats:globalLuxLevel:frameIndex:].cold.2
+ -[PTEffectFaceLuxEstimation faceLuxLevelFromAEStats:globalLuxLevel:frameIndex:].cold.3
+ -[PTEffectFaceLuxEstimation initWithMetalContext:humanDetections:effectDescriptor:]
+ -[PTEffectFaceLuxEstimation initWithMetalContext:humanDetections:effectDescriptor:].cold.1
+ -[PTEffectFaceLuxEstimation initWithMetalContext:humanDetections:effectDescriptor:].cold.2
+ -[PTEffectFaceLuxEstimation initWithMetalContext:humanDetections:effectDescriptor:].cold.3
+ -[PTEffectFaceLuxEstimation largestFaceRect]
+ -[PTEffectFaceLuxEstimation lumaFromAEStats:]
+ -[PTEffectFaceLuxEstimation lumaFromAEStats:].cold.1
+ -[PTEffectFaceLuxEstimation rgbFromAEStats:]
+ -[PTEffectFaceLuxEstimation rgbFromAEStats:].cold.1
+ -[PTEffectRenderRequest inRingLightInput]
+ -[PTEffectRenderRequest outRingLightControl]
+ -[PTEffectRenderRequest outRingLightOutput]
+ -[PTEffectRenderRequest ringLightInput]
+ -[PTEffectRenderRequest ringLightOutput]
+ -[PTEffectRenderRequest setInRingLightInput:]
+ -[PTEffectRenderRequest setOutRingLightOutput:]
+ -[PTEffectRenderRequest setRingLightInput:]
+ -[PTEffectRenderRequest setRingLightOutput:]
+ -[PTEffectRenderer isRenderRequiredForRequest:].cold.1
+ -[PTEffectRingLightConfig .cxx_destruct]
+ -[PTEffectRingLightConfig EMAFactorPerFrame]
+ -[PTEffectRingLightConfig deadZoneFactorPerFrame]
+ -[PTEffectRingLightConfig deviceMaxScreenNits]
+ -[PTEffectRingLightConfig deviceScreenSizeInches]
+ -[PTEffectRingLightConfig diagonalScreenSizeInches]
+ -[PTEffectRingLightConfig effectDisableAtLux]
+ -[PTEffectRingLightConfig effectEnableAtLux]
+ -[PTEffectRingLightConfig effectMaxAtLux]
+ -[PTEffectRingLightConfig effectMinAtLux]
+ -[PTEffectRingLightConfig init]
+ -[PTEffectRingLightConfig isEqual:]
+ -[PTEffectRingLightConfig maxNitsMaxEffectStrength]
+ -[PTEffectRingLightConfig maxNitsMinEffectStrength]
+ -[PTEffectRingLightConfig minNitsMaxEffectStrength]
+ -[PTEffectRingLightConfig minNitsMinEffectStrength]
+ -[PTEffectRingLightConfig ringLightAdaptiveSettings]
+ -[PTEffectRingLightConfig setDeadZoneFactorPerFrame:]
+ -[PTEffectRingLightConfig setDeviceMaxScreenNits:]
+ -[PTEffectRingLightConfig setDeviceScreenSizeInches:]
+ -[PTEffectRingLightConfig setDiagonalScreenSizeInches:]
+ -[PTEffectRingLightConfig setEMAFactorPerFrame:]
+ -[PTEffectRingLightConfig setEffectDisableAtLux:]
+ -[PTEffectRingLightConfig setEffectEnableAtLux:]
+ -[PTEffectRingLightConfig setEffectMaxAtLux:]
+ -[PTEffectRingLightConfig setEffectMinAtLux:]
+ -[PTEffectRingLightConfig setMaxNitsMaxEffectStrength:]
+ -[PTEffectRingLightConfig setMaxNitsMinEffectStrength:]
+ -[PTEffectRingLightConfig setMinNitsMaxEffectStrength:]
+ -[PTEffectRingLightConfig setMinNitsMinEffectStrength:]
+ -[PTEffectRingLightConfig setRingLightAdaptiveSettings:]
+ -[PTEffectRingLightEstimation .cxx_destruct]
+ -[PTEffectRingLightEstimation computeNormalizedEffectStrength]
+ -[PTEffectRingLightEstimation detectAdaptiveBehavior:]
+ -[PTEffectRingLightEstimation estimateScreenNits:]
+ -[PTEffectRingLightEstimation faceLuxLevelFiltered]
+ -[PTEffectRingLightEstimation faceLuxLevel]
+ -[PTEffectRingLightEstimation initWithMetalContext:humanDetections:effectDescriptor:]
+ -[PTEffectRingLightEstimation initWithMetalContext:humanDetections:effectDescriptor:].cold.1
+ -[PTEffectRingLightEstimation mapEffectStrengthToRingLightWidth:]
+ -[PTEffectRingLightEstimation mapEffectStrengthToScreenNits:]
+ -[PTEffectRingLightEstimation reset]
+ -[PTEffectRingLightEstimation updateDefaults:]
+ -[PTEffectRingLightEstimation updateDefaults:].cold.1
+ -[PTEffectRingLightEstimation updateFaceLuxLevelFiltered:frameIndex:]
+ -[PTEffectRingLightEstimation updateNitsBasedOnEffectStrength]
+ -[PTEffectRingLightInput .cxx_destruct]
+ -[PTEffectRingLightInput ambientColorEstimationMode]
+ -[PTEffectRingLightInput currentRingLightWidth]
+ -[PTEffectRingLightInput currentScreenNits]
+ -[PTEffectRingLightInput enabled]
+ -[PTEffectRingLightInput init]
+ -[PTEffectRingLightInput ringLightEffectStrength]
+ -[PTEffectRingLightInput ringLightMetadataFile]
+ -[PTEffectRingLightInput ringLightUserColorTemperatureNormalized]
+ -[PTEffectRingLightInput screenNitsEstimationMode]
+ -[PTEffectRingLightInput setAmbientColorEstimationMode:]
+ -[PTEffectRingLightInput setCurrentRingLightWidth:]
+ -[PTEffectRingLightInput setCurrentScreenNits:]
+ -[PTEffectRingLightInput setEnabled:]
+ -[PTEffectRingLightInput setRingLightEffectStrength:]
+ -[PTEffectRingLightInput setRingLightMetadataFile:]
+ -[PTEffectRingLightInput setRingLightUserColorTemperatureNormalized:]
+ -[PTEffectRingLightInput setScreenNitsEstimationMode:]
+ -[PTEffectRingLightInput setUserScreenBrightnessChangeFrom:]
+ -[PTEffectRingLightInput setUserScreenBrightnessChangeTo:]
+ -[PTEffectRingLightInput userScreenBrightnessChangeFrom]
+ -[PTEffectRingLightInput userScreenBrightnessChangeTo]
+ -[PTEffectRingLightOutput .cxx_destruct]
+ -[PTEffectRingLightOutput recommendedColorTemperatureNormalized]
+ -[PTEffectRingLightOutput ringLightAdaptiveSettings]
+ -[PTEffectRingLightOutput ringLightWidth]
+ -[PTEffectRingLightOutput screenNitsFloor]
+ -[PTEffectRingLightOutput setRecommendedColorTemperatureNormalized:]
+ -[PTEffectRingLightOutput setRingLightAdaptiveSettings:]
+ -[PTEffectRingLightOutput setRingLightWidth:]
+ -[PTEffectRingLightOutput setScreenNitsFloor:]
+ -[PTMedianFilter dealloc]
+ -[PTMedianFilter filter:]
+ -[PTMedianFilter initWithFilterWidth:]
+ -[PTMedianFilter reset]
+ -[PTPixelBufferUtil readPixelBufferFromFile:pixelFormat:ciOptions:enforceSRGB:]
+ -[PTPixelBufferUtil readPixelBufferFromFile:pixelFormat:ciOptions:enforceSRGB:].cold.1
+ -[PTPixelBufferUtil readPixelBufferFromFile:pixelFormat:ciOptions:enforceSRGB:].cold.2
+ -[PTPixelBufferUtil readPixelBufferFromFile:pixelFormat:ciOptions:enforceSRGB:].cold.3
+ -[PTPixelBufferUtil readPixelBufferFromFile:pixelFormat:ciOptions:enforceSRGB:].cold.4
+ GCC_except_table104
+ GCC_except_table31
+ GCC_except_table66
+ GCC_except_table67
+ GCC_except_table68
+ GCC_except_table73
+ GCC_except_table74
+ GCC_except_table77
+ GCC_except_table79
+ GCC_except_table80
+ GCC_except_table82
+ GCC_except_table84
+ GCC_except_table85
+ GCC_except_table86
+ GCC_except_table87
+ GCC_except_table88
+ GCC_except_table89
+ GCC_except_table90
+ GCC_except_table91
+ OBJC_IVAR_$_PTEffectDebugLayer._ringLightEstimation
+ OBJC_IVAR_$_PTEffectDebugLayer._ringLightEstimationLuxGraph
+ OBJC_IVAR_$_PTEffectDebugLayer._ringLightEstimationScreenNitsGraph
+ OBJC_IVAR_$_PTEffectDescriptor._ringLightConfig
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._MSRResize
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._aeThumbnailLuma
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._aeThumbnailRGB
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._chroma
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._faceLuxBuffer
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._faceLuxEstimation
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._faceLuxEstimationFromAEStats
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._humanDetections
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._lastFrameIndexWithFaceRect
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._lowResYUV
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._luma
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._lumaFromAEStats
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._metalContext
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._personSemanticsNetwork
+ OBJC_IVAR_$_PTEffectFaceLuxEstimation._rgbFromAEStats
+ OBJC_IVAR_$_PTEffectRenderRequest._ringLightInput
+ OBJC_IVAR_$_PTEffectRenderRequest._ringLightOutput
+ OBJC_IVAR_$_PTEffectRenderer._ringLightEstimation
+ OBJC_IVAR_$_PTEffectRingLightConfig._EMAFactorPerFrame
+ OBJC_IVAR_$_PTEffectRingLightConfig._deadZoneFactorPerFrame
+ OBJC_IVAR_$_PTEffectRingLightConfig._deviceMaxScreenNits
+ OBJC_IVAR_$_PTEffectRingLightConfig._deviceScreenSizeInches
+ OBJC_IVAR_$_PTEffectRingLightConfig._effectDisableAtLux
+ OBJC_IVAR_$_PTEffectRingLightConfig._effectEnableAtLux
+ OBJC_IVAR_$_PTEffectRingLightConfig._effectMaxAtLux
+ OBJC_IVAR_$_PTEffectRingLightConfig._effectMinAtLux
+ OBJC_IVAR_$_PTEffectRingLightConfig._maxNitsMaxEffectStrength
+ OBJC_IVAR_$_PTEffectRingLightConfig._maxNitsMinEffectStrength
+ OBJC_IVAR_$_PTEffectRingLightConfig._minNitsMaxEffectStrength
+ OBJC_IVAR_$_PTEffectRingLightConfig._minNitsMinEffectStrength
+ OBJC_IVAR_$_PTEffectRingLightConfig._ringLightAdaptiveSettings
+ OBJC_IVAR_$_PTEffectRingLightEstimation._EMAFactorPerFrame
+ OBJC_IVAR_$_PTEffectRingLightEstimation._currentRingLightWidth
+ OBJC_IVAR_$_PTEffectRingLightEstimation._currentScreenNits
+ OBJC_IVAR_$_PTEffectRingLightEstimation._deadZoneFactorPerFrame
+ OBJC_IVAR_$_PTEffectRingLightEstimation._effectDisableAtLux
+ OBJC_IVAR_$_PTEffectRingLightEstimation._effectEnableAtLux
+ OBJC_IVAR_$_PTEffectRingLightEstimation._effectEnabled
+ OBJC_IVAR_$_PTEffectRingLightEstimation._effectMaxAtLux
+ OBJC_IVAR_$_PTEffectRingLightEstimation._effectMinAtLux
+ OBJC_IVAR_$_PTEffectRingLightEstimation._effectStrength
+ OBJC_IVAR_$_PTEffectRingLightEstimation._effectStrengthData
+ OBJC_IVAR_$_PTEffectRingLightEstimation._faceLuxEstimation
+ OBJC_IVAR_$_PTEffectRingLightEstimation._faceLuxLevel
+ OBJC_IVAR_$_PTEffectRingLightEstimation._faceLuxLevelFiltered
+ OBJC_IVAR_$_PTEffectRingLightEstimation._frameIndex
+ OBJC_IVAR_$_PTEffectRingLightEstimation._globalLuxLevelFilter
+ OBJC_IVAR_$_PTEffectRingLightEstimation._lastFrameTimeSecondsScreenNitsEstimation
+ OBJC_IVAR_$_PTEffectRingLightEstimation._maxNits
+ OBJC_IVAR_$_PTEffectRingLightEstimation._maxNitsMaxEffectStrength
+ OBJC_IVAR_$_PTEffectRingLightEstimation._maxNitsMinEffectStrength
+ OBJC_IVAR_$_PTEffectRingLightEstimation._minNits
+ OBJC_IVAR_$_PTEffectRingLightEstimation._minNitsMaxEffectStrength
+ OBJC_IVAR_$_PTEffectRingLightEstimation._minNitsMinEffectStrength
+ OBJC_IVAR_$_PTEffectRingLightEstimation._ringlightConfig
+ OBJC_IVAR_$_PTEffectRingLightEstimation._screenNitsDeadzone
+ OBJC_IVAR_$_PTEffectRingLightInput._ambientColorEstimationMode
+ OBJC_IVAR_$_PTEffectRingLightInput._currentRingLightWidth
+ OBJC_IVAR_$_PTEffectRingLightInput._currentScreenNits
+ OBJC_IVAR_$_PTEffectRingLightInput._enabled
+ OBJC_IVAR_$_PTEffectRingLightInput._ringLightEffectStrength
+ OBJC_IVAR_$_PTEffectRingLightInput._ringLightMetadataFile
+ OBJC_IVAR_$_PTEffectRingLightInput._ringLightUserColorTemperatureNormalized
+ OBJC_IVAR_$_PTEffectRingLightInput._screenNitsEstimationMode
+ OBJC_IVAR_$_PTEffectRingLightInput._userScreenBrightnessChangeFrom
+ OBJC_IVAR_$_PTEffectRingLightInput._userScreenBrightnessChangeTo
+ OBJC_IVAR_$_PTEffectRingLightOutput._recommendedColorTemperatureNormalized
+ OBJC_IVAR_$_PTEffectRingLightOutput._ringLightAdaptiveSettings
+ OBJC_IVAR_$_PTEffectRingLightOutput._ringLightWidth
+ OBJC_IVAR_$_PTEffectRingLightOutput._screenNitsFloor
+ OBJC_IVAR_$_PTMedianFilter._data
+ OBJC_IVAR_$_PTMedianFilter._dataSorted
+ OBJC_IVAR_$_PTMedianFilter._frameIndex
+ OBJC_IVAR_$_PTMedianFilter._width
+ PTAEStatsParseFaceRects.cold.1
+ _CFAutorelease
+ _CGColorCreateGenericRGB
+ _CGColorSpaceSupportsOutput
+ _OBJC_CLASS_$_PTEffectColorTemperatureEstimation
+ _OBJC_CLASS_$_PTEffectFaceLuxEstimation
+ _OBJC_CLASS_$_PTEffectRingLightConfig
+ _OBJC_CLASS_$_PTEffectRingLightEstimation
+ _OBJC_CLASS_$_PTEffectRingLightInput
+ _OBJC_CLASS_$_PTEffectRingLightOutput
+ _OBJC_CLASS_$_PTMedianFilter
+ _OBJC_METACLASS_$_PTEffectColorTemperatureEstimation
+ _OBJC_METACLASS_$_PTEffectFaceLuxEstimation
+ _OBJC_METACLASS_$_PTEffectRingLightConfig
+ _OBJC_METACLASS_$_PTEffectRingLightEstimation
+ _OBJC_METACLASS_$_PTEffectRingLightInput
+ _OBJC_METACLASS_$_PTEffectRingLightOutput
+ _OBJC_METACLASS_$_PTMedianFilter
+ _PTAEStatsContainsPoint
+ _PTAEStatsLargestFaceRectIndex
+ _PTAEStatsParseFaceRects
+ _PTAEStatsThumbnailToLuma
+ _PTAEStatsThumbnailToRGB
+ __79-[PTEffectFaceLuxEstimation faceLuxLevelFromAEStats:globalLuxLevel:frameIndex:]_block_invoke.cold.1
+ __OBJC_$_CLASS_METHODS_PTEffectColorTemperatureEstimation
+ __OBJC_$_INSTANCE_METHODS_PTEffectFaceLuxEstimation
+ __OBJC_$_INSTANCE_METHODS_PTEffectRingLightConfig
+ __OBJC_$_INSTANCE_METHODS_PTEffectRingLightEstimation
+ __OBJC_$_INSTANCE_METHODS_PTEffectRingLightInput
+ __OBJC_$_INSTANCE_METHODS_PTEffectRingLightOutput
+ __OBJC_$_INSTANCE_METHODS_PTMedianFilter
+ __OBJC_$_INSTANCE_VARIABLES_PTEffectFaceLuxEstimation
+ __OBJC_$_INSTANCE_VARIABLES_PTEffectRingLightConfig
+ __OBJC_$_INSTANCE_VARIABLES_PTEffectRingLightEstimation
+ __OBJC_$_INSTANCE_VARIABLES_PTEffectRingLightInput
+ __OBJC_$_INSTANCE_VARIABLES_PTEffectRingLightOutput
+ __OBJC_$_INSTANCE_VARIABLES_PTMedianFilter
+ __OBJC_$_PROP_LIST_PTEffectRingLightConfig
+ __OBJC_$_PROP_LIST_PTEffectRingLightInput
+ __OBJC_$_PROP_LIST_PTEffectRingLightOutput
+ __OBJC_CLASS_RO_$_PTEffectColorTemperatureEstimation
+ __OBJC_CLASS_RO_$_PTEffectFaceLuxEstimation
+ __OBJC_CLASS_RO_$_PTEffectRingLightConfig
+ __OBJC_CLASS_RO_$_PTEffectRingLightEstimation
+ __OBJC_CLASS_RO_$_PTEffectRingLightInput
+ __OBJC_CLASS_RO_$_PTEffectRingLightOutput
+ __OBJC_CLASS_RO_$_PTMedianFilter
+ __OBJC_METACLASS_RO_$_PTEffectColorTemperatureEstimation
+ __OBJC_METACLASS_RO_$_PTEffectFaceLuxEstimation
+ __OBJC_METACLASS_RO_$_PTEffectRingLightConfig
+ __OBJC_METACLASS_RO_$_PTEffectRingLightEstimation
+ __OBJC_METACLASS_RO_$_PTEffectRingLightInput
+ __OBJC_METACLASS_RO_$_PTEffectRingLightOutput
+ __OBJC_METACLASS_RO_$_PTMedianFilter
+ ___46-[PTEffectRingLightEstimation updateDefaults:]_block_invoke
+ ___79-[PTEffectFaceLuxEstimation faceLuxLevelFromAEStats:globalLuxLevel:frameIndex:]_block_invoke
+ ___block_descriptor_44_e8_32s_e5_v8?0ls32l8
+ __block_literal_global.224
+ __block_literal_global.242
+ _awbRGBNeutral
+ _compareFloats
+ _kCIImageColorSpace
+ _objc_msgSend$EMAFactorPerFrame
+ _objc_msgSend$applyDeadZoneOnValue:deadZoneFactor:valueRange:newValue:edgeEMACoefficient:
+ _objc_msgSend$applyStepFunctionOnValue:min:max:levels:
+ _objc_msgSend$bindInputPixelBuffer:
+ _objc_msgSend$computeFaceLux:frameIndex:
+ _objc_msgSend$computeNormalizedEffectStrength
+ _objc_msgSend$currentRingLightWidth
+ _objc_msgSend$deadZoneFactorPerFrame
+ _objc_msgSend$detectAdaptiveBehavior:
+ _objc_msgSend$deviceMaxScreenNits
+ _objc_msgSend$deviceScreenSizeInches
+ _objc_msgSend$effectDisableAtLux
+ _objc_msgSend$effectEnableAtLux
+ _objc_msgSend$effectMaxAtLux
+ _objc_msgSend$effectMinAtLux
+ _objc_msgSend$estimateScreenNits:
+ _objc_msgSend$faceLuxLevelFromAEStats:globalLuxLevel:frameIndex:
+ _objc_msgSend$filter:
+ _objc_msgSend$initWithFilterWidth:
+ _objc_msgSend$initWithMetalContext:effectRelighting:ringLightEstimation:effectDescritor:renderState:util:colorConversion:msrColorPyramid:vfxRenderEffect:depthConverter:disparityFixedFocus:faceDisparityArray:focusDisparityRaw:focusDisparityModifiers:
+ _objc_msgSend$initWithMetalContext:humanDetections:effectDescriptor:
+ _objc_msgSend$largestFaceRect
+ _objc_msgSend$lumaFromAEStats:
+ _objc_msgSend$mapEffectStrengthToRingLightWidth:
+ _objc_msgSend$mapEffectStrengthToScreenNits:
+ _objc_msgSend$maxNitsMaxEffectStrength
+ _objc_msgSend$maxNitsMinEffectStrength
+ _objc_msgSend$metadataDictionary
+ _objc_msgSend$minNitsMaxEffectStrength
+ _objc_msgSend$minNitsMinEffectStrength
+ _objc_msgSend$pixelBufferToLumaChroma:pixelBuffer:outLuma:outChroma:read:write:
+ _objc_msgSend$readPixelBufferFromFile:pixelFormat:ciOptions:enforceSRGB:
+ _objc_msgSend$ringLightAdaptiveSettings
+ _objc_msgSend$ringLightConfig
+ _objc_msgSend$ringLightInput
+ _objc_msgSend$ringLightOutput
+ _objc_msgSend$screenNitsEstimationMode
+ _objc_msgSend$setDeadZoneFactorPerFrame:
+ _objc_msgSend$setDeviceMaxScreenNits:
+ _objc_msgSend$setDeviceScreenSizeInches:
+ _objc_msgSend$setEMAFactorPerFrame:
+ _objc_msgSend$setEffectDisableAtLux:
+ _objc_msgSend$setEffectEnableAtLux:
+ _objc_msgSend$setEffectMaxAtLux:
+ _objc_msgSend$setEffectMinAtLux:
+ _objc_msgSend$setMaxNitsMaxEffectStrength:
+ _objc_msgSend$setMaxNitsMinEffectStrength:
+ _objc_msgSend$setMinNitsMaxEffectStrength:
+ _objc_msgSend$setMinNitsMinEffectStrength:
+ _objc_msgSend$setRingLightAdaptiveSettings:
+ _objc_msgSend$setRingLightInput:
+ _objc_msgSend$setRingLightOutput:
+ _objc_msgSend$setRingLightWidth:
+ _objc_msgSend$setScreenNitsFloor:
+ _objc_msgSend$shortValue
+ _objc_msgSend$updateDefaults:
+ _objc_msgSend$updateFaceLuxLevelFiltered:frameIndex:
+ _objc_msgSend$updateNitsBasedOnEffectStrength
+ _objc_msgSend$userScreenBrightnessChangeFrom
+ _objc_msgSend$userScreenBrightnessChangeTo
+ _qsort
+ awbRGBNeutral.cold.1
+ faceLuxLevelFromAEStats:globalLuxLevel:frameIndex:.onceToken
+ updateDefaults:.onceToken
- -[PTEffectDebugLayer initWithMetalContext:effectRelighting:effectDescritor:renderState:util:colorConversion:msrColorPyramid:vfxRenderEffect:depthConverter:disparityFixedFocus:faceDisparityArray:focusDisparityRaw:focusDisparityModifiers:]
- -[PTEffectRenderRequest ambientLightSensor]
- -[PTEffectRenderRequest setAmbientLightSensor:]
- -[PTPixelBufferUtil readPixelBufferFromFile:pixelFormat:ciOptions:].cold.1
- -[PTPixelBufferUtil readPixelBufferFromFile:pixelFormat:ciOptions:].cold.2
- -[PTPixelBufferUtil readPixelBufferFromFile:pixelFormat:ciOptions:].cold.3
- -[PTPixelBufferUtil readPixelBufferFromFile:pixelFormat:ciOptions:].cold.4
- GCC_except_table35
- GCC_except_table38
- GCC_except_table41
- GCC_except_table45
- GCC_except_table47
- GCC_except_table48
- GCC_except_table50
- GCC_except_table52
- GCC_except_table53
- GCC_except_table56
- GCC_except_table58
- GCC_except_table59
- GCC_except_table72
- OBJC_IVAR_$_PTEffectRenderRequest._ambientLightSensor
- __block_literal_global.138
- __block_literal_global.156
- _objc_msgSend$initWithMetalContext:effectRelighting:effectDescritor:renderState:util:colorConversion:msrColorPyramid:vfxRenderEffect:depthConverter:disparityFixedFocus:faceDisparityArray:focusDisparityRaw:focusDisparityModifiers:

```
