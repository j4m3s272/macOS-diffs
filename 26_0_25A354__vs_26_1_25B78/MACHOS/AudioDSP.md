## AudioDSP

> `/System/Library/Components/AudioDSP.component/Contents/MacOS/AudioDSP`

```diff

-819.111.0.0.0
-  __TEXT.__text: 0x5d34c8
-  __TEXT.__auth_stubs: 0x4510
+819.209.0.0.0
+  __TEXT.__text: 0x5d8dac
+  __TEXT.__auth_stubs: 0x4650
   __TEXT.__objc_stubs: 0x1740
   __TEXT.__objc_methlist: 0x45c
-  __TEXT.__gcc_except_tab: 0x3d240
-  __TEXT.__const: 0xdac90
-  __TEXT.__cstring: 0x397d5
-  __TEXT.__oslogstring: 0x36c29
+  __TEXT.__gcc_except_tab: 0x3d780
+  __TEXT.__const: 0xdafa0
+  __TEXT.__cstring: 0x3a036
+  __TEXT.__oslogstring: 0x36f27
   __TEXT.__objc_methname: 0x1405
   __TEXT.__objc_classname: 0x108
   __TEXT.__objc_methtype: 0xc64
-  __TEXT.__unwind_info: 0x165b8
+  __TEXT.__unwind_info: 0x16628
   __TEXT.__eh_frame: 0x50
-  __DATA_CONST.__auth_got: 0x2298
+  __DATA_CONST.__auth_got: 0x2338
   __DATA_CONST.__got: 0x518
-  __DATA_CONST.__auth_ptr: 0x330
-  __DATA_CONST.__const: 0x331d8
-  __DATA_CONST.__cfstring: 0x237c0
+  __DATA_CONST.__auth_ptr: 0x328
+  __DATA_CONST.__const: 0x332b8
+  __DATA_CONST.__cfstring: 0x239e0
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA.__objc_selrefs: 0x6e0
   __DATA.__objc_ivar: 0x4c
   __DATA.__objc_data: 0x1e0
-  __DATA.__data: 0x39b8
+  __DATA.__data: 0x39c8
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x2468
   __DATA.__common: 0x3cc

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3E8F454F-F494-3EB7-9E68-CA16E79C1075
-  Functions: 19795
-  Symbols:   1477
+  UUID: AED773A1-EDD0-37CE-AEBC-2FD8917E9BC5
+  Functions: 19835
+  Symbols:   1497
   CStrings:  0
 
Symbols:
+ _CADSPGraphCalculateExpectedNumberOfOutputPCMFramesWithFlags
+ __ZN2IR15FFTFilterKernelIfE10accumulateERKS1_f
+ __ZN2IR15FFTFilterKernelIfE10initializeEjjb
+ __ZN2IR15FFTFilterKernelIfE11storeCoeffsEPKfjP17MultiRadixRealFFT
+ __ZN2IR15FFTFilterKernelIfE5resetEv
+ __ZN2IR15FFTFilterKernelIfE5scaleEf
+ __ZN2IR15FFTFilterKernelIfE9overwriteERKS1_f
+ __ZN2IR15FFTFilterKernelIfEC1ERKS1_
+ __ZN2IR15FFTFilterKernelIfEC1Ev
+ __ZN2IR15FFTFilterKernelIfED1Ev
+ __ZN2IR17FixedIntegerDelayIDF16_E5resetEv
+ __ZN2IR17FixedIntegerDelayIDF16_E7processEPKDF16_PDF16_j
+ __ZN2IR17FixedIntegerDelayIDF16_EC1Ejb
+ __ZN2IR17FixedIntegerDelayIfE5resetEv
+ __ZN2IR17FixedIntegerDelayIfE7processEPKfPfj
+ __ZN2IR17FixedIntegerDelayIfEC1Ejb
+ __ZN2IR6IRDataC1ERKNS_16IRDataAttributesEN10applesauce2CF7DataRefERKNSt3__16vectorIfNS7_9allocatorIfEEEE
+ __ZN2IR6IRDataD1Ev
+ __ZNK2IR6IRData22getInterpolatedAuxDataERKNS_13IRCoordinatesENSt3__14spanIfLm18446744073709551615EEENS_21IRInterpolationMethodE
+ _vDSP_DFT_Interleaved_CreateSetup
+ _vDSP_DFT_Interleaved_DestroySetup
+ _vDSP_DFT_Interleaved_Execute
- _CADSPGraphCalculateExpectedNumberOfOutputPCMFrames
- __ZNK2IR6IRData31getInterpolatedTimeDomainCoeffsERKNS_13IRCoordinatesERNSt3__16vectorINS5_IfNS4_9allocatorIfEEEENS6_IS8_EEEERS8_NS_21IRInterpolationMethodE

```
