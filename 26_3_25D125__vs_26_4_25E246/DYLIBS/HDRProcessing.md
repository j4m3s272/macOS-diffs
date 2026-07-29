## HDRProcessing

> `/System/Library/PrivateFrameworks/HDRProcessing.framework/Versions/A/HDRProcessing`

```diff

-1.450.57.0.0
-  __TEXT.__text: 0x9850c
-  __TEXT.__auth_stubs: 0x980
+1.505.54.0.0
+  __TEXT.__text: 0x982a0
+  __TEXT.__auth_stubs: 0x9a0
   __TEXT.__objc_methlist: 0x2030
-  __TEXT.__const: 0x4868
-  __TEXT.__gcc_except_tab: 0x2a14
-  __TEXT.__oslogstring: 0xf387
-  __TEXT.__cstring: 0x5f94
-  __TEXT.__unwind_info: 0x1300
+  __TEXT.__const: 0x47c0
+  __TEXT.__gcc_except_tab: 0x2a30
+  __TEXT.__oslogstring: 0x105f1
+  __TEXT.__cstring: 0x607e
+  __TEXT.__unwind_info: 0x1318
   __TEXT.__objc_classname: 0x1f93
-  __TEXT.__objc_methname: 0x9769
-  __TEXT.__objc_methtype: 0x31d28
+  __TEXT.__objc_methname: 0x97ac
+  __TEXT.__objc_methtype: 0x31eb6
   __TEXT.__objc_stubs: 0x4240
   __DATA_CONST.__got: 0x2b0
-  __DATA_CONST.__const: 0x518
+  __DATA_CONST.__const: 0x520
   __DATA_CONST.__objc_classlist: 0xf8
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x1378
   __DATA_CONST.__objc_superrefs: 0xd8
   __DATA_CONST.__objc_arraydata: 0x30
-  __AUTH_CONST.__auth_got: 0x4d0
+  __AUTH_CONST.__auth_got: 0x4e0
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x400
-  __AUTH_CONST.__cfstring: 0x4880
-  __AUTH_CONST.__objc_const: 0x6578
+  __AUTH_CONST.__cfstring: 0x4920
+  __AUTH_CONST.__objc_const: 0x6598
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH.__objc_data: 0x3c0
-  __DATA.__objc_ivar: 0x900
+  __DATA.__objc_ivar: 0x904
   __DATA.__data: 0x940
   __DATA.__common: 0x78
   __DATA.__bss: 0x1120

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 3B1E4063-F533-3115-824E-4D5856A100E0
-  Functions: 1171
-  Symbols:   3232
+  UUID: BFA9862E-0E39-384E-BC7A-C875803D05C7
+  Functions: 1175
+  Symbols:   3237
   CStrings:  0
 
Symbols:
+ -[HistBasedToneMapping getHistStatFromLayer:HDRMode:HDRProfile:transferFunction:temporalMode:iirAlpha:frameNumber:]
+ -[HistBasedToneMapping normalizeHistData:hdrProfile:transferFunction:]
+ -[HistBasedToneMapping normalizeHistDataForDoViInput:]
+ -[MSRHDRProcessing populateMSRColorConfigStageB02HLG:DMConfig:hdrControl:]
+ -[MSRHDRProcessingByCapabilities populateMSRColorConfigStageB02HLG:DMConfig:hdrControl:]
+ -[MSRHDRProcessingT3 populateMSRColorConfigStageB02HLG:DMConfig:hdrControl:]
+ .str.16
+ .str.45
+ .str.46
+ GCC_except_table100
+ GCC_except_table104
+ GCC_except_table110
+ GCC_except_table115
+ GCC_except_table118
+ GCC_except_table33
+ OBJC_IVAR_$_HDRProcessor._displayAveragePixelThresholdExist
+ _GetColorConfigDumpPath
+ _MGGetBoolAnswer
+ _chmod
+ _mkdir
+ _objc_msgSend$getHistStatFromLayer:HDRMode:HDRProfile:transferFunction:temporalMode:iirAlpha:frameNumber:
+ _objc_msgSend$normalizeHistData:hdrProfile:transferFunction:
+ _objc_msgSend$normalizeHistDataForDoViInput:
+ _objc_msgSend$populateMSRColorConfigStageB02HLG:DMConfig:hdrControl:
+ _smpte_st_2094_50_setupTmPreset
+ _stat
- -[HistBasedToneMapping getHistStatFromLayer:HDRMode:transferFunction:temporalMode:iirAlpha:frameNumber:]
- -[HistBasedToneMapping normalizeHistData:transferFunction:]
- -[HistBasedToneMapping normalizeHistDataForDoViInput]
- -[MSRHDRProcessing populateMSRColorConfigStageB02HLG:hdrControl:]
- -[MSRHDRProcessingByCapabilities populateMSRColorConfigStageB02HLG:hdrControl:]
- -[MSRHDRProcessingT3 populateMSRColorConfigStageB02HLG:hdrControl:]
- .str.11
- .str.19
- GCC_except_table103
- GCC_except_table108
- GCC_except_table113
- GCC_except_table117
- GCC_except_table75
- GCC_except_table97
- __ZL10descendingPKvS0_
- _memset_pattern16
- _objc_msgSend$getHistStatFromLayer:HDRMode:transferFunction:temporalMode:iirAlpha:frameNumber:
- _objc_msgSend$normalizeHistData:transferFunction:
- _objc_msgSend$normalizeHistDataForDoViInput
- _objc_msgSend$populateMSRColorConfigStageB02HLG:hdrControl:
- _objc_retainAutoreleaseReturnValue

```
