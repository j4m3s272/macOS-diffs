## NearbyInteraction

> `/System/Library/Frameworks/NearbyInteraction.framework/Versions/A/NearbyInteraction`

```diff

-507.0.5.0.0
-  __TEXT.__text: 0x344fc
-  __TEXT.__auth_stubs: 0x760
-  __TEXT.__objc_methlist: 0x3c18
-  __TEXT.__gcc_except_tab: 0x531c
-  __TEXT.__cstring: 0x4e1c
-  __TEXT.__const: 0x4c0
+524.0.7.0.0
+  __TEXT.__text: 0x3493c
+  __TEXT.__auth_stubs: 0x740
+  __TEXT.__objc_methlist: 0x3c80
+  __TEXT.__gcc_except_tab: 0x548c
+  __TEXT.__cstring: 0x4e8e
+  __TEXT.__const: 0x4d0
   __TEXT.__oslogstring: 0xe6b
   __TEXT.__swift5_typeref: 0x83
   __TEXT.__swift5_reflstr: 0x4b

   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift5_proto: 0x28
   __TEXT.__swift5_types: 0x10
-  __TEXT.__unwind_info: 0x1e68
+  __TEXT.__unwind_info: 0x1e90
   __TEXT.__eh_frame: 0x130
   __TEXT.__objc_classname: 0x5a4
-  __TEXT.__objc_methname: 0x86cb
-  __TEXT.__objc_methtype: 0x13e8
-  __TEXT.__objc_stubs: 0x49e0
+  __TEXT.__objc_methname: 0x87ec
+  __TEXT.__objc_methtype: 0x13ee
+  __TEXT.__objc_stubs: 0x4a80
   __DATA_CONST.__got: 0x280
-  __DATA_CONST.__const: 0x568
+  __DATA_CONST.__const: 0x570
   __DATA_CONST.__objc_classlist: 0x190
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1bc8
+  __DATA_CONST.__objc_selrefs: 0x1bf8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x178
-  __DATA_CONST.__objc_arraydata: 0x30
-  __AUTH_CONST.__auth_got: 0x3c0
+  __DATA_CONST.__objc_arraydata: 0x40
+  __AUTH_CONST.__auth_got: 0x3b0
   __AUTH_CONST.__auth_ptr: 0xc0
   __AUTH_CONST.__const: 0xb38
-  __AUTH_CONST.__cfstring: 0x5440
-  __AUTH_CONST.__objc_const: 0x6ea8
-  __AUTH_CONST.__objc_intobj: 0x258
+  __AUTH_CONST.__cfstring: 0x5520
+  __AUTH_CONST.__objc_const: 0x6f38
+  __AUTH_CONST.__objc_intobj: 0x2b8
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x370
-  __DATA.__objc_ivar: 0x484
+  __DATA.__objc_ivar: 0x490
   __DATA.__data: 0x3d0
   __DATA.__common: 0x12d
   __DATA.__bss: 0x590

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 5AC6DA46-BC25-30A4-AFCC-9A13F54ADDC9
-  Functions: 1432
-  Symbols:   3654
+  UUID: 42AAC940-AA8F-367D-8694-BFD365BEE21A
+  Functions: 1446
+  Symbols:   3679
   CStrings:  0
 
Symbols:
+ +[NIDiscoveryToken(Finding_Project) generateFindingTokenWithServiceID:deviceName:]
+ +[NIPlatformInfo supportsDLTDoA]
+ -[NIDeviceCapabilities initWithFineRangingSupport:aoaSupport:extendedDistanceMeasurementSupport:syntheticApertureSupport:dltdoaSupport:]
+ -[NIDeviceCapabilities initWithFineRangingSupport:coarseRangingSupport:aoaSupport:extendedDistanceMeasurementSupport:syntheticApertureSupport:dltdoaSupport:]
+ -[NINearbyObject rawRange]
+ -[NINearbyObject setRawRange:]
+ -[NINearbyObject setVioMajorRelocalization:]
+ -[NINearbyObject setVioTrackingState:]
+ -[NINearbyObject vioMajorRelocalization]
+ -[NINearbyObject vioTrackingState]
+ OBJC_IVAR_$_NINearbyObject._rawRange
+ OBJC_IVAR_$_NINearbyObject._vioMajorRelocalization
+ OBJC_IVAR_$_NINearbyObject._vioTrackingState
+ _NIPlatformSupportsDLTDOAKey
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ __18-[NISession pause]_block_invoke.919
+ __27-[NISession discoveryToken]_block_invoke.909
+ __34-[NISession runWithConfiguration:]_block_invoke.913
+ __34-[NISession runWithConfiguration:]_block_invoke.918
+ __41-[NISession _serverConnectionInterrupted]_block_invoke.952
+ __47-[NISession didUpdateAlgorithmState:forObject:]_block_invoke.1044
+ __48-[NISession _initAndConnectToServerWithOptions:]_block_invoke.852
+ __48-[NISession _initAndConnectToServerWithOptions:]_block_invoke.854
+ __56-[NISession(CarKey) processDCKMessage:responseCallback:]_block_invoke.1477
+ __57-[NISession uwbSessionInterruptionReasonEnded:timestamp:]_block_invoke.982
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B9nqe210106ILi0EEEPKc
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorI33UWBSessionInterruptionBookkeepingEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorImEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorItEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__16vectorI33UWBSessionInterruptionBookkeepingNS_9allocatorIS1_EEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorI33UWBSessionInterruptionBookkeepingNS_9allocatorIS1_EEE18__assign_with_sizeB9nqe210106IPS1_S6_EEvT_T0_l
+ __ZNSt3__16vectorI33UWBSessionInterruptionBookkeepingNS_9allocatorIS1_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIhNS_9allocatorIhEEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorIhNS_9allocatorIhEEE16__init_with_sizeB9nqe210106IPKhS6_EEvT_T0_m
+ __ZNSt3__16vectorIhNS_9allocatorIhEEE16__init_with_sizeB9nqe210106IPhS5_EEvT_T0_m
+ __ZNSt3__16vectorIhNS_9allocatorIhEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIhNS_9allocatorIhEEEC2B9nqe210106Em
+ __ZNSt3__16vectorImNS_9allocatorImEEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorImNS_9allocatorImEEE16__init_with_sizeB9nqe210106IPKmS6_EEvT_T0_m
+ __ZNSt3__16vectorImNS_9allocatorImEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorItNS_9allocatorItEEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorItNS_9allocatorItEEE16__init_with_sizeB9nqe210106IPtS5_EEvT_T0_m
+ __ZNSt3__16vectorItNS_9allocatorItEEE20__throw_length_errorB9nqe210106Ev
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ __block_literal_global.1435
+ __block_literal_global.1439
+ __block_literal_global.1443
+ __block_literal_global.1447
+ __block_literal_global.1451
+ __block_literal_global.1583
+ __block_literal_global.1585
+ __block_literal_global.1590
+ __block_literal_global.1595
+ __block_literal_global.1597
+ __block_literal_global.1621
+ __block_literal_global.1623
+ _objc_msgSend$initWithFineRangingSupport:aoaSupport:extendedDistanceMeasurementSupport:syntheticApertureSupport:dltdoaSupport:
+ _objc_msgSend$initWithFineRangingSupport:coarseRangingSupport:aoaSupport:extendedDistanceMeasurementSupport:syntheticApertureSupport:dltdoaSupport:
+ _objc_msgSend$reasonsPrivate
+ _objc_msgSend$supportsDLTDoA
+ _objc_msgSend$vioMajorRelocalization
+ _objc_msgSend$vioTrackingState
+ _objc_msgSend$worldTransformForObject:
- -[NIDeviceCapabilities initWithFineRangingSupport:aoaSupport:extendedDistanceMeasurementSupport:syntheticApertureSupport:]
- -[NIDeviceCapabilities initWithFineRangingSupport:coarseRangingSupport:aoaSupport:extendedDistanceMeasurementSupport:syntheticApertureSupport:]
- GCC_except_table100
- __18-[NISession pause]_block_invoke.916
- __27-[NISession discoveryToken]_block_invoke.906
- __34-[NISession runWithConfiguration:]_block_invoke.910
- __34-[NISession runWithConfiguration:]_block_invoke.915
- __41-[NISession _serverConnectionInterrupted]_block_invoke.949
- __47-[NISession didUpdateAlgorithmState:forObject:]_block_invoke.1041
- __48-[NISession _initAndConnectToServerWithOptions:]_block_invoke.849
- __48-[NISession _initAndConnectToServerWithOptions:]_block_invoke.851
- __56-[NISession(CarKey) processDCKMessage:responseCallback:]_block_invoke.1474
- __57-[NISession uwbSessionInterruptionReasonEnded:timestamp:]_block_invoke.979
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B8ne200100ILi0EEEPKc
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorI33UWBSessionInterruptionBookkeepingEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorImEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorItEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS5_m
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__16vectorI33UWBSessionInterruptionBookkeepingNS_9allocatorIS1_EEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorI33UWBSessionInterruptionBookkeepingNS_9allocatorIS1_EEE18__assign_with_sizeB8ne200100IPS1_S6_EEvT_T0_l
- __ZNSt3__16vectorI33UWBSessionInterruptionBookkeepingNS_9allocatorIS1_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIhNS_9allocatorIhEEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorIhNS_9allocatorIhEEE16__init_with_sizeB8ne200100IPKhS6_EEvT_T0_m
- __ZNSt3__16vectorIhNS_9allocatorIhEEE16__init_with_sizeB8ne200100IPhS5_EEvT_T0_m
- __ZNSt3__16vectorIhNS_9allocatorIhEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIhNS_9allocatorIhEEEC2B8ne200100Em
- __ZNSt3__16vectorImNS_9allocatorImEEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorImNS_9allocatorImEEE16__init_with_sizeB8ne200100IPKmS6_EEvT_T0_m
- __ZNSt3__16vectorImNS_9allocatorImEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorItNS_9allocatorItEEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorItNS_9allocatorItEEE16__init_with_sizeB8ne200100IPtS5_EEvT_T0_m
- __ZNSt3__16vectorItNS_9allocatorItEEE20__throw_length_errorB8ne200100Ev
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- __block_literal_global.1432
- __block_literal_global.1436
- __block_literal_global.1440
- __block_literal_global.1444
- __block_literal_global.1448
- __block_literal_global.1580
- __block_literal_global.1582
- __block_literal_global.1587
- __block_literal_global.1592
- __block_literal_global.1594
- __block_literal_global.1618
- __block_literal_global.1620
- _objc_msgSend$initWithFineRangingSupport:aoaSupport:extendedDistanceMeasurementSupport:syntheticApertureSupport:
- _objc_msgSend$initWithFineRangingSupport:coarseRangingSupport:aoaSupport:extendedDistanceMeasurementSupport:syntheticApertureSupport:
- _objc_retainAutoreleaseReturnValue

```
