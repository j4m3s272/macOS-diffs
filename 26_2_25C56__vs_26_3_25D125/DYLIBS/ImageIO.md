## ImageIO

> `/System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO`

```diff

-2784.2.5.4.1
-  __TEXT.__text: 0x294d58
-  __TEXT.__auth_stubs: 0x49c0
+2784.3.7.0.0
+  __TEXT.__text: 0x299ba4
+  __TEXT.__auth_stubs: 0x4a70
   __TEXT.__objc_methlist: 0xd20
-  __TEXT.__const: 0x119b8
-  __TEXT.__gcc_except_tab: 0x1bab4
-  __TEXT.__cstring: 0x6cf65
+  __TEXT.__const: 0x12ac0
+  __TEXT.__gcc_except_tab: 0x1bba4
+  __TEXT.__cstring: 0x6d2e7
   __TEXT.__oslogstring: 0x17
   __TEXT.__ustring: 0x30
-  __TEXT.__unwind_info: 0xabf8
+  __TEXT.__unwind_info: 0xacf8
   __TEXT.__eh_frame: 0xb0
   __TEXT.__objc_classname: 0xe0
   __TEXT.__objc_methname: 0x2c62
   __TEXT.__objc_methtype: 0x24c0
   __TEXT.__objc_stubs: 0x24c0
   __DATA_CONST.__got: 0x5d8
-  __DATA_CONST.__const: 0x477b0
+  __DATA_CONST.__const: 0x477f0
   __DATA_CONST.__objc_classlist: 0x50
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0xad0
   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x24f8
-  __AUTH_CONST.__auth_ptr: 0x68
-  __AUTH_CONST.__const: 0x3c1d0
+  __AUTH_CONST.__auth_got: 0x2550
+  __AUTH_CONST.__auth_ptr: 0x70
+  __AUTH_CONST.__const: 0x3c4d8
   __AUTH_CONST.__cfstring: 0x35bc0
   __AUTH_CONST.__objc_const: 0x1020
   __AUTH_CONST.__objc_doubleobj: 0x20

   __AUTH.__objc_data: 0x320
   __AUTH.__data: 0x1d0
   __DATA.__objc_ivar: 0x9c
-  __DATA.__data: 0x2380
-  __DATA.__bss: 0x4dd8
-  __DATA.__common: 0x7b0
+  __DATA.__data: 0x2360
+  __DATA.__bss: 0x5068
+  __DATA.__common: 0x7c0
   __DATA_DIRTY.__data: 0x140
   __DATA_DIRTY.__crash_info: 0x148
   __DATA_DIRTY.__bss: 0xaf0

   - /usr/lib/libexpat.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: B15B7ABF-05AF-39AC-8FA9-71C505245BE3
-  Functions: 9751
-  Symbols:   23624
+  UUID: 9D6E6D46-26AC-3DDA-8282-3BE501ACB3E2
+  Functions: 9838
+  Symbols:   23765
   CStrings:  0
 
Symbols:
+ BuildHuffmanTable.cold.7
+ GetColorPalette.cold.1
+ PaletteCompareColorsForQsort.cold.1
+ ProcessRows.cold.10
+ ProcessRows.cold.11
+ WebPAccumulateRGB.cold.1
+ WebPAccumulateRGB.cold.2
+ WebPAccumulateRGB.cold.3
+ WebPAccumulateRGB.cold.4
+ WebPAccumulateRGB.cold.5
+ WebPAccumulateRGB.cold.6
+ WebPAccumulateRGBA.cold.1
+ WebPAccumulateRGBA.cold.10
+ WebPAccumulateRGBA.cold.11
+ WebPAccumulateRGBA.cold.12
+ WebPAccumulateRGBA.cold.13
+ WebPAccumulateRGBA.cold.14
+ WebPAccumulateRGBA.cold.15
+ WebPAccumulateRGBA.cold.16
+ WebPAccumulateRGBA.cold.17
+ WebPAccumulateRGBA.cold.18
+ WebPAccumulateRGBA.cold.2
+ WebPAccumulateRGBA.cold.3
+ WebPAccumulateRGBA.cold.4
+ WebPAccumulateRGBA.cold.5
+ WebPAccumulateRGBA.cold.6
+ WebPAccumulateRGBA.cold.7
+ WebPAccumulateRGBA.cold.8
+ WebPAccumulateRGBA.cold.9
+ WebPAnimDecoderGetNext.cold.2
+ WebPAnimDecoderGetNext.cold.3
+ WebPAnimDecoderRestoreCanvas.cold.1
+ WebPAnimDecoderRestoreCanvas.cold.2
+ WebPCopyPixels.cold.1
+ WebPCopyPixels.cold.2
+ WebPCopyPixels.cold.3
+ WebPDecodeYUV.cold.1
+ WebPSafeCalloc.cold.1
+ WebPSafeMalloc.cold.1
+ _ConvertBGRToY_C
+ _ConvertBGRToY_NEON
+ _ConvertRGBToY_C
+ _ConvertRGBToY_NEON
+ _Decode
+ _GetColorPalette
+ _ImportYUVAFromRGBALastLine_C
+ _ImportYUVAFromRGBA_C
+ _InitGetCoeffs_body_last_cpuinfo_used
+ _IsValidColorspace
+ _PaletteCompareColorsForQsort
+ _VP8CheckSignature
+ _VP8DspInit_body_last_cpuinfo_used
+ _VP8FiltersInit_body_last_cpuinfo_used
+ _VP8LDspInit_body_last_cpuinfo_used
+ _WebPAccumulateRGB
+ _WebPAccumulateRGBA
+ _WebPAnimDecoderGetDemuxer
+ _WebPAnimDecoderReset
+ _WebPConvertBGRToY
+ _WebPConvertRGBToY
+ _WebPCopyDecBuffer
+ _WebPCopyPixels
+ _WebPDecodeARGB
+ _WebPDecodeARGBInto
+ _WebPDecodeBGR
+ _WebPDecodeBGRA
+ _WebPDecodeBGRInto
+ _WebPDecodeRGB
+ _WebPDecodeRGBA
+ _WebPDecodeYUV
+ _WebPDecodeYUVInto
+ _WebPDemuxNextChunk
+ _WebPDemuxNextFrame
+ _WebPDemuxPrevChunk
+ _WebPDemuxPrevFrame
+ _WebPFree
+ _WebPGetColorPalette
+ _WebPGetDecoderVersion
+ _WebPGetDemuxVersion
+ _WebPGetInfo
+ _WebPImportYUVAFromRGBA
+ _WebPImportYUVAFromRGBALastLine
+ _WebPInitAlphaProcessing_body_last_cpuinfo_used
+ _WebPInitConvertARGBToYUV_body_last_cpuinfo_used
+ _WebPInitGammaTables
+ _WebPInitGammaTables_body_last_cpuinfo_used
+ _WebPInitSamplers_body_last_cpuinfo_used
+ _WebPInitUpsamplers_body_last_cpuinfo_used
+ _WebPInitYUV444Converters_body_last_cpuinfo_used
+ _WebPMalloc
+ _WebPRescalerDspInit_body_last_cpuinfo_used
+ _WebPSafeCalloc
+ _WebPSafeFree
+ _WebPSafeMalloc
+ _WebPSetWorkerInterface
+ _WebPValidateDecoderConfig
+ _ZN12JP2_original13JP2ReadPlugin10initializeEP13IIODictionary.cold.1
+ _ZN12JP2_original13JP2ReadPlugin10initializeEP13IIODictionary.cold.2
+ _ZN12JP2_original13JP2ReadPlugin10initializeEP13IIODictionary.cold.3
+ _ZN12JP2_original13JP2ReadPlugin10initializeEP13IIODictionary.cold.4
+ _ZN12JP2_original13JP2ReadPlugin10initializeEP13IIODictionary.cold.5
+ _ZN12JP2_original13JP2ReadPlugin19checkImageHeaderBoxEP10IIOScannery.cold.1
+ _ZN12JP2_original13JP2ReadPlugin19checkImageHeaderBoxEP10IIOScannery.cold.2
+ _ZN12JP2_original13JP2ReadPlugin19checkImageHeaderBoxEP10IIOScannery.cold.3
+ _ZN12JP2_original13JP2ReadPlugin19checkImageHeaderBoxEP10IIOScannery.cold.4
+ _ZN12JP2_original13JP2ReadPlugin26checkCodingStyleDefaultBoxEP10IIOScanner.cold.1
+ _ZN12JP2_original13JP2ReadPlugin26checkCodingStyleDefaultBoxEP10IIOScanner.cold.2
+ _ZN12JP2_original13JP2ReadPlugin26checkColorSpecificationBoxEP10IIOScanneryPj.cold.1
+ _ZN12JP2_original13JP2ReadPlugin27checkContinousCodestreamBoxEP10IIOScannery.cold.1
+ _ZN13JP2ReadPlugin10initializeEP13IIODictionary.cold.6
+ _ZN13JP2ReadPlugin14decodeImageImpEP18IIODecodeParameter12IIOImageTypePP11__IOSurfacePP10__CVBufferPP15CGImageBlockSet.cold.1
+ __ZN12JP2_original13GlobalJP2InfoC1ERKS0_
+ __ZN12JP2_original13GlobalJP2InfoC2ERKS0_
+ __ZN12JP2_original13GlobalJP2InfoD1Ev
+ __ZN12JP2_original13JP2ReadPlugin10initializeEP13IIODictionary
+ __ZN12JP2_original13JP2ReadPlugin11hasNoLengthEt
+ __ZN12JP2_original13JP2ReadPlugin11validateJ2KEP10IIOScanneryPb
+ __ZN12JP2_original13JP2ReadPlugin11validateJP2EP10IIOScanner
+ __ZN12JP2_original13JP2ReadPlugin12decodeBlocksEPNS_13GlobalJP2InfoERNSt3__16vectorI20IIODecodeFrameParamsNS3_9allocatorIS5_EEEE
+ __ZN12JP2_original13JP2ReadPlugin13decodeJP2ProgEPvj6CGRectj
+ __ZN12JP2_original13JP2ReadPlugin13isValidJP2000Ev
+ __ZN12JP2_original13JP2ReadPlugin14decodeImageImpEP18IIODecodeParameter12IIOImageTypePP11__IOSurfacePP10__CVBufferPP15CGImageBlockSet
+ __ZN12JP2_original13JP2ReadPlugin14decodeJP2BlockEPv6CGRect
+ __ZN12JP2_original13JP2ReadPlugin15checkPaletteBoxEP10IIOScanneryj
+ __ZN12JP2_original13JP2ReadPlugin16checkFileTypeBoxEP10IIOScannery
+ __ZN12JP2_original13JP2ReadPlugin17checkJP2HeaderBoxEP10IIOScannery
+ __ZN12JP2_original13JP2ReadPlugin19checkImageHeaderBoxEP10IIOScannery
+ __ZN12JP2_original13JP2ReadPlugin19saveDataToXPCObjectEPv
+ __ZN12JP2_original13JP2ReadPlugin20fixPremultipliedDataE6CGRectPh
+ __ZN12JP2_original13JP2ReadPlugin21checkImageTileSizeBoxEP10IIOScanner
+ __ZN12JP2_original13JP2ReadPlugin21loadDataFromXPCObjectEPv
+ __ZN12JP2_original13JP2ReadPlugin22createColorSpaceForJP2EP12JP2ImageInfob
+ __ZN12JP2_original13JP2ReadPlugin25decodeImageImpProgressiveEP18IIODecodeParameter12IIOImageTypePP11__IOSurfacePP10__CVBufferPP15CGImageBlockSet
+ __ZN12JP2_original13JP2ReadPlugin26checkCodingStyleDefaultBoxEP10IIOScanner
+ __ZN12JP2_original13JP2ReadPlugin26checkColorSpecificationBoxEP10IIOScanneryPj
+ __ZN12JP2_original13JP2ReadPlugin27checkContinousCodestreamBoxEP10IIOScannery
+ __ZN12JP2_original13JP2ReadPluginC1EP11CGImagePlusjxj
+ __ZN12JP2_original13JP2ReadPluginC1EP18ReadPluginInitDataj
+ __ZN12JP2_original13JP2ReadPluginD0Ev
+ __ZN12JP2_original13JP2ReadPluginD1Ev
+ __ZN12JP2_original13JP2ReadPluginD2Ev
+ __ZN12JP2_original14IIO_Reader_JP210testHeaderEPKhmPK10__CFString16IIOHeaderOptions
+ __ZN12JP2_original14IIO_Reader_JP213initThumbnailEP13CGImagePluginmm
+ __ZN12JP2_original14IIO_Reader_JP214compareOptionsEPK14__CFDictionaryS3_
+ __ZN12JP2_original14IIO_Reader_JP216createReadPluginEP11CGImagePlusjx
+ __ZN12JP2_original14IIO_Reader_JP216createReadPluginEP18ReadPluginInitData
+ __ZN12JP2_original14IIO_Reader_JP216updateGlobalInfoEP19IIOImageReadSessionPhm
+ __ZN12JP2_original14IIO_Reader_JP220createGlobalInfoDataEP19IIOImageReadSession
+ __ZN12JP2_original14IIO_Reader_JP222hasCustomThumbnailProcEv
+ __ZN12JP2_original14IIO_Reader_JP227hasCustomCompareOptionsProcEv
+ __ZN12JP2_original14IIO_Reader_JP2C1Ev
+ __ZN12JP2_original14IIO_Reader_JP2D0Ev
+ __ZN12JP2_original14IIO_Reader_JP2D1Ev
+ __ZN12JP2_original14JP2WritePlugin13writeOneImageEP7CGImageP13IIODictionaryS4_j
+ __ZN12JP2_original14JP2WritePlugin8writeOneEP25IIOImagePixelDataProviderP13IIODictionaryS4_j
+ __ZN12JP2_original14JP2WritePlugin9WriteProcEPvS1_S1_S1_
+ __ZN12JP2_original14JP2WritePluginD0Ev
+ __ZN12JP2_original14JP2WritePluginD1Ev
+ __ZN12JP2_original21CGImagePluginInfo_jp2E
+ __ZN13JP2ReadPlugin14decodeJP2BlockENSt3__14spanIhLm18446744073709551615EEE6CGRect
+ __ZN14WebPReadPlugin18decodeAnimatedWebPEP8WebPDataPhm
+ __ZN19IIOImageDestination25adjustWriteModesForWriterE23CGImagePluginWriteModesP7CGImagei17CGColorSpaceModel16CGImageAlphaInfojP12CGColorSpaceP13IIODictionary
+ __ZTIN12JP2_original13JP2ReadPluginE
+ __ZTIN12JP2_original14IIO_Reader_JP2E
+ __ZTIN12JP2_original14JP2WritePluginE
+ __ZTSN12JP2_original13JP2ReadPluginE
+ __ZTSN12JP2_original14IIO_Reader_JP2E
+ __ZTSN12JP2_original14JP2WritePluginE
+ __ZTVN12JP2_original13JP2ReadPluginE
+ __ZTVN12JP2_original14IIO_Reader_JP2E
+ __ZTVN12JP2_original14JP2WritePluginE
+ __ZZN12JP2_original13JP2ReadPlugin14decodeImageImpEP18IIODecodeParameter12IIOImageTypePP11__IOSurfacePP10__CVBufferPP15CGImageBlockSetE10permuteMap
+ __ZZN12JP2_original13JP2ReadPlugin14decodeImageImpEP18IIODecodeParameter12IIOImageTypePP11__IOSurfacePP10__CVBufferPP15CGImageBlockSetE10permuteMap_0
+ __cg_original_JP2CompressorProcessImage
+ __cg_original_JP2CompressorSetDisplayResolution
+ __cg_original_JP2CompressorSetup
+ __cg_original_JP2CompressorTearDown
+ __cg_original_JP2DecompressBlock
+ __cg_original_JP2DecompressLayer
+ __cg_original_JP2GetDisplayResolution
+ __cg_original_JP2GetMaxQualityLayers
+ __cg_original_JP2GetPalette
+ __cg_original_JP2InitCompressionSettings
+ __cg_original_JP2ResetSource
+ __cg_original_JP2SetupDecompressor
+ __cg_original_JP2TearDownDecompressor
+ _kGammaTablesOk
+ _kGammaToLinearTab
+ _kInvAlpha
+ _kLinearToGammaTab
+ _pow
- CopyCanvas.cold.1
- GCC_except_table173
- InitGetCoeffs.InitGetCoeffs_body_last_cpuinfo_used
- VP8DspInit.VP8DspInit_body_last_cpuinfo_used
- VP8FiltersInit.VP8FiltersInit_body_last_cpuinfo_used
- VP8LDspInit.VP8LDspInit_body_last_cpuinfo_used
- WebPInitAlphaProcessing.WebPInitAlphaProcessing_body_last_cpuinfo_used
- WebPInitConvertARGBToYUV.WebPInitConvertARGBToYUV_body_last_cpuinfo_used
- WebPInitSamplers.WebPInitSamplers_body_last_cpuinfo_used
- WebPInitUpsamplers.WebPInitUpsamplers_body_last_cpuinfo_used
- WebPInitYUV444Converters.WebPInitYUV444Converters_body_last_cpuinfo_used
- WebPRescalerDspInit.WebPRescalerDspInit_body_last_cpuinfo_used
- _ConvertBGR24ToY_C
- _ConvertBGR24ToY_NEON
- _ConvertRGB24ToY_C
- _ConvertRGB24ToY_NEON
- _ConvertToYUVA
- _CopyCanvas
- _WebPConvertBGR24ToY
- _WebPConvertRGB24ToY
- __ZL21releaseGlobalWebPInfoPv
- __ZN13GlobalJP2InfoC1ERKS_
- __ZN13GlobalJP2InfoC2ERKS_
- __ZN13GlobalJP2InfoD1Ev
- __ZN13JP2ReadPlugin12decodeBlocksEP13GlobalJP2InfoRNSt3__16vectorI20IIODecodeFrameParamsNS2_9allocatorIS4_EEEE
- __ZN13JP2ReadPlugin13decodeJP2ProgEPvj6CGRectj
- __ZN13JP2ReadPlugin14decodeJP2BlockEPv6CGRect
- __ZN13JP2ReadPlugin20fixPremultipliedDataE6CGRectPh
- __ZN13JP2ReadPlugin25decodeImageImpProgressiveEP18IIODecodeParameter12IIOImageTypePP11__IOSurfacePP10__CVBufferPP15CGImageBlockSet
- __ZN14GlobalWebPInfo14setFrameBufferEPhmjjj
- __ZN14GlobalWebPInfo15copyFrameBufferEPPhPmPj
- __ZN14GlobalWebPInfo16clearFrameBufferEv
- __ZN14GlobalWebPInfo19hasValidFrameBufferEj
- __ZN14GlobalWebPInfoD2Ev
- __ZN14IIO_Reader_JP216updateGlobalInfoEP19IIOImageReadSessionPhm
- __ZN14IIO_Reader_JP220createGlobalInfoDataEP19IIOImageReadSession
- __ZN14WebPReadPlugin24copyDecodedFrameToBufferEPhS0_jjji
- __ZN14WebPReadPlugin27decodeAnimatedWebPOptimizedEP8WebPDataPhm
- __ZN19IIOImageDestination25adjustWriteModesForWriterE23CGImagePluginWriteModesi17CGColorSpaceModel16CGImageAlphaInfojP12CGColorSpaceP13IIODictionary
- __ZNK14GlobalWebPInfo19getCachedFrameIndexEv
- ___memcpy_chk
- __cg_JP2DecompressLayer
- __cg_JP2GetMaxQualityLayers

```
