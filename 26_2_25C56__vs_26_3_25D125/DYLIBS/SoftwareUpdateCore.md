## SoftwareUpdateCore

> `/System/Library/PrivateFrameworks/SoftwareUpdateCore.framework/Versions/A/SoftwareUpdateCore`

```diff

-2422.60.14.0.2
-  __TEXT.__text: 0xb0f4c
-  __TEXT.__auth_stubs: 0x690
-  __TEXT.__objc_methlist: 0x765c
-  __TEXT.__const: 0x150
-  __TEXT.__cstring: 0x14b38
-  __TEXT.__oslogstring: 0xb5a6
+2422.80.9.0.2
+  __TEXT.__text: 0xb5c2c
+  __TEXT.__auth_stubs: 0xa70
+  __TEXT.__objc_methlist: 0x774c
+  __TEXT.__const: 0x182
+  __TEXT.__cstring: 0x14b7a
+  __TEXT.__oslogstring: 0xb6f3
   __TEXT.__gcc_except_tab: 0x744
-  __TEXT.__unwind_info: 0x1680
-  __TEXT.__objc_classname: 0x711
-  __TEXT.__objc_methname: 0x14e9f
+  __TEXT.__constg_swiftt: 0x50
+  __TEXT.__swift5_typeref: 0x43
+  __TEXT.__swift5_fieldmd: 0x10
+  __TEXT.__swift5_types: 0x4
+  __TEXT.__unwind_info: 0x16e8
+  __TEXT.__objc_classname: 0x74e
+  __TEXT.__objc_methname: 0x1502a
   __TEXT.__objc_methtype: 0xf5e
-  __TEXT.__objc_stubs: 0xde40
-  __DATA_CONST.__got: 0x8c0
-  __DATA_CONST.__const: 0x1450
-  __DATA_CONST.__objc_classlist: 0x1d8
+  __TEXT.__objc_stubs: 0xdf80
+  __DATA_CONST.__got: 0xa00
+  __DATA_CONST.__const: 0x14c8
+  __DATA_CONST.__objc_classlist: 0x1f8
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4190
-  __DATA_CONST.__objc_superrefs: 0x1c0
+  __DATA_CONST.__objc_selrefs: 0x41f8
+  __DATA_CONST.__objc_superrefs: 0x1c8
   __DATA_CONST.__objc_arraydata: 0xe8
-  __AUTH_CONST.__auth_got: 0x358
-  __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x12c0
+  __AUTH_CONST.__auth_got: 0x548
+  __AUTH_CONST.__auth_ptr: 0x48
+  __AUTH_CONST.__const: 0x12e8
   __AUTH_CONST.__cfstring: 0x12660
-  __AUTH_CONST.__objc_const: 0xa458
+  __AUTH_CONST.__objc_const: 0xa720
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_intobj: 0x90
-  __AUTH.__objc_data: 0x550
-  __DATA.__objc_ivar: 0x978
-  __DATA.__data: 0x360
-  __DATA.__bss: 0x38
+  __AUTH.__objc_data: 0x660
+  __AUTH.__data: 0xc0
+  __DATA.__objc_ivar: 0x988
+  __DATA.__data: 0x398
+  __DATA.__bss: 0x70
   __DATA_DIRTY.__objc_data: 0xd20
   __DATA_DIRTY.__bss: 0x88
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/DiskArbitration.framework/Versions/A/DiskArbitration
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
+  - /System/Library/PrivateFrameworks/AppleIntelligenceReporting.framework/Versions/A/AppleIntelligenceReporting
   - /System/Library/PrivateFrameworks/CacheDelete.framework/Versions/A/CacheDelete
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0483CA5F-9F64-3594-AF89-C342D52E6EF9
-  Functions: 2952
-  Symbols:   6949
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: 289D3CF0-5BD6-3E75-B0BE-6AB78F492485
+  Functions: 3000
+  Symbols:   7195
   CStrings:  0
 
Symbols:
+ $s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLC8reporter26AppleIntelligenceReporting13EventReporterCSgvpZ.0
+ +[SUCoreSpace getFreeSpace:]
+ -[SUCoreBiomeEventPayloadPSUSState .cxx_destruct]
+ -[SUCoreBiomeEventPayloadPSUSState errors]
+ -[SUCoreBiomeEventPayloadPSUSState init]
+ -[SUCoreBiomeEventPayloadPSUSState psusOpType]
+ -[SUCoreBiomeEventPayloadPSUSState setErrors:]
+ -[SUCoreBiomeEventPayloadPSUSState setPsusOpType:]
+ -[SUCoreBiomeEventPayloadPSUSState setUpdateType:]
+ -[SUCoreBiomeEventPayloadPSUSState updateType]
+ -[SUCoreDescriptor preSUStagingCacheDeleteLevel]
+ -[SUCoreDescriptor setPreSUStagingCacheDeleteLevel:]
+ -[SUCoreScan _biomePayloadForUpdate:error:]
+ -[SUCoreUpdateDownloader _biomePayloadForUpdate:error:]
+ -[SUCoreUpdateDownloader _emitNotPerformingPSUSDownloadToBiome:]
+ -[SUCoreUpdateDownloader _isPreSUStagingEnabled:]
+ -[SUCoreUpdateDownloader _shouldStageOptionalPSUSAssets:]
+ GCC_except_table119
+ OBJC_IVAR_$_SUCoreBiomeEventPayloadPSUSState._errors
+ OBJC_IVAR_$_SUCoreBiomeEventPayloadPSUSState._psusOpType
+ OBJC_IVAR_$_SUCoreBiomeEventPayloadPSUSState._updateType
+ OBJC_IVAR_$_SUCoreDescriptor._preSUStagingCacheDeleteLevel
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLC27_emitAppleIntelligenceEvent12eventPayload12functionName0J5BlockySo011SUCoreBiomemO4BaseCSg_SSy0kL9Reporting0M8ReporterC_AL0klM0OtKXEtFZ04$s18ab23Core11AIRReporter33_109efghi9LLC26emitkl25Event12eventPayloadySo011s8BiomemO4u24CSg_tFZy0kL9Reporting0M8W17C_AJ0klM0OtKXEfU_Tf1nncn_nTf4nnd_n
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLC27_emitAppleIntelligenceEvent12eventPayload12functionName0J5BlockySo011SUCoreBiomemO4BaseCSg_SSy0kL9Reporting0M8ReporterC_AL0klM0OtKXEtFZ04$s18ab23Core11AIRReporter33_109efghi9LLC29emitkl28EndEvent12eventPayloadySo011s8BiomenP4u24CSg_tFZy0kL9Reporting0N8W17C_AJ0klN0OtKXEfU_Tf1nncn_nTf4nnd_n
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLC27_emitAppleIntelligenceEvent12eventPayload12functionName0J5BlockySo011SUCoreBiomemO4BaseCSg_SSy0kL9Reporting0M8ReporterC_AL0klM0OtKXEtFZ04$s18ab23Core11AIRReporter33_109efghi9LLC31emitkl30StartEvent12eventPayloadySo011s8BiomenP4u24CSg_tFZy0kL9Reporting0N8W17C_AJ0klN0OtKXEfU_Tf1nncn_nTf4nnd_n
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLC8reporter_WZ
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLC8reporter_Wz
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLCMF
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLCMXX
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLCMa
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLCMf
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLCMm
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLCMn
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLCN
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLCfD
+ _$s18SoftwareUpdateCore6logger33_109DF3E415A26EAA056866113706C948LL2os6LoggerVvp
+ _$s18SoftwareUpdateCore6logger33_109DF3E415A26EAA056866113706C948LL_WZ
+ _$s18SoftwareUpdateCore6logger33_109DF3E415A26EAA056866113706C948LL_Wz
+ _$s18SoftwareUpdateCoreMXM
+ _$s26AppleIntelligenceReporting07GeneralaB5ErrorC5errorACs0E0_p_tcfC
+ _$s26AppleIntelligenceReporting07GeneralaB5ErrorCMa
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV0F4TypeO33softwareUpdateControllerPSUSEventyAeC08SoftwareiJ9PSUSStateVcAEmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV0F4TypeOMa
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV18SoftwareUpdateCoreE4fromACSo011SUCoreBiomeF16PayloadPSUSStateC_tc33_109DF3E415A26EAA056866113706C948LlfC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV0H4TypeO11incrementalyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV0H4TypeO12notSpecifiedyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV0H4TypeO16criticalCellularyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV0H4TypeO4fullyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV0H4TypeO7unknownyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV0H4TypeO8criticalyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV0H4TypeO9emergencyyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV0H4TypeOMa
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV13OperationTypeO12psusDownloadyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV13OperationTypeO13psusDetermineyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV13OperationTypeO7unknownyA2GmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV13OperationTypeOMa
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateV9operation6updateA2E13OperationTypeO_AE0hN0OtcfC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateVMa
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateVMn
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateVN
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateVSEAAMc
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateVSQAAMc
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV33SoftwareUpdateControllerPSUSStateVSeAAMc
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV9SubsystemO24softwareUpdateControlleryA2EmFWC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV9SubsystemOMa
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventV9subsystem17useCaseIdentifier18resourceSpecifiers19assetSetIdentifiers6errors4typeA2C9SubsystemO_AA0ab3UseI0VSgSaySSGSgAPSayAA07GeneralaB5ErrorCGAC0F4TypeOtcfC
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVMa
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVMn
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVN
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVSEAAMc
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVSQAAMc
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVSeAAMc
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVSgMR
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVSgMd
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVSgWOb
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVSgWOc
+ _$s26AppleIntelligenceReporting0aB18AssetDeliveryEventVSgWOhTm
+ _$s26AppleIntelligenceReporting0aB5EventO13assetDeliveryyAcA0ab5AssetfD0VcACmFWC
+ _$s26AppleIntelligenceReporting0aB5EventOMa
+ _$s26AppleIntelligenceReporting0aB5EventOMn
+ _$s26AppleIntelligenceReporting0aB5EventON
+ _$s26AppleIntelligenceReporting0aB5EventOSEAAMc
+ _$s26AppleIntelligenceReporting0aB5EventOSeAAMc
+ _$s26AppleIntelligenceReporting0aB7UseCaseVMa
+ _$s26AppleIntelligenceReporting0aB7UseCaseVMn
+ _$s26AppleIntelligenceReporting0aB7UseCaseVSgMR
+ _$s26AppleIntelligenceReporting0aB7UseCaseVSgMd
+ _$s26AppleIntelligenceReporting0abC5ErrorOACs0D0AAWL
+ _$s26AppleIntelligenceReporting0abC5ErrorOACs0D0AAWl
+ _$s26AppleIntelligenceReporting0abC5ErrorOMa
+ _$s26AppleIntelligenceReporting0abC5ErrorOs0D0AAMc
+ _$s26AppleIntelligenceReporting13EventReporterC04emitab3EndD09eventInfo05startD10IdentifieryAA0abD0O_AA14UUIDIdentifierVSgtAA0abC5ErrorOYKF
+ _$s26AppleIntelligenceReporting13EventReporterC04emitab5StartD09eventInfoAA14UUIDIdentifierVAA0abD0O_tAA0abC5ErrorOYKF
+ _$s26AppleIntelligenceReporting13EventReporterC04emitabD09eventInfoyAA0abD0O_tAA0abC5ErrorOYKF
+ _$s26AppleIntelligenceReporting13EventReporterCACyKcfC
+ _$s26AppleIntelligenceReporting13EventReporterCMa
+ _$s26AppleIntelligenceReporting13EventReporterCMm
+ _$s26AppleIntelligenceReporting13EventReporterCMn
+ _$s26AppleIntelligenceReporting13EventReporterCMo
+ _$s26AppleIntelligenceReporting13EventReporterCN
+ _$s26AppleIntelligenceReporting14UUIDIdentifierVMa
+ _$s26AppleIntelligenceReporting14UUIDIdentifierVMn
+ _$s26AppleIntelligenceReporting14UUIDIdentifierVSgMR
+ _$s26AppleIntelligenceReporting14UUIDIdentifierVSgMd
+ _$s2os32getNullTerminatedUTF8PointerImpl_21storingStringOwnersInSVSS_SpyypGSgztF
+ _$s2os6LoggerV9logObjectSo03OS_a1_C0Cvg
+ _$s2os6LoggerV9subsystem8categoryACSS_SStcfC
+ _$s2os6LoggerVMa
+ _$sBoWV
+ _$sSS10FoundationE36_unconditionallyBridgeFromObjectiveCySSSo8NSStringCSgFZ
+ _$sSS8UTF8ViewV13_foreignCountSiyF
+ _$sSa10FoundationE36_unconditionallyBridgeFromObjectiveCySayxGSo7NSArrayCSgFZ
+ _$sSa6append10contentsOfyqd__n_t7ElementQyd__RszSTRd__lFs5UInt8V_SayAFGTgq5
+ _$sSo11SUCoreBiomeC18SoftwareUpdateCoreE11recordEventyySo0abG11PayloadBaseCFZTo
+ _$sSo11SUCoreBiomeC18SoftwareUpdateCoreE14recordEndEventyySo0abH11PayloadBaseCFZTo
+ _$sSo11SUCoreBiomeC18SoftwareUpdateCoreE16recordStartEventyySo0abH11PayloadBaseCFZTo
+ _$sSo11SUCoreBiomeC18SoftwareUpdateCoreEABycfC
+ _$sSo11SUCoreBiomeC18SoftwareUpdateCoreEABycfc
+ _$sSo11SUCoreBiomeC18SoftwareUpdateCoreEABycfcTo
+ _$sSo11SUCoreBiomeCML
+ _$sSo11SUCoreBiomeCMa
+ _$sSo13os_log_type_ta0A0E4infoABvgZ
+ _$sSo13os_log_type_ta0A0E5errorABvgZ
+ _$sSo8NSObjectCSgMR
+ _$sSo8NSObjectCSgMd
+ _$ss11_StringGutsV16_deconstructUTF87scratchyXlSg5owner_xSi6lengthSb11usesScratchSb15allocatedMemorytSwSg_ts8_PointerRzlFSV_Tgq5
+ _$ss11_StringGutsV16_foreignCopyUTF84intoSiSgSrys5UInt8VG_tF
+ _$ss11_StringGutsV23_allocateForDeconstructyXl5owner_SVSi6lengthtyF
+ _$ss11_StringGutsV23_allocateForDeconstructyXl5owner_SVSi6lengthtyFTv_r
+ _$ss11_StringGutsVN
+ _$ss12_ArrayBufferV20_consumeAndCreateNew14bufferIsUnique15minimumCapacity13growForAppendAByxGSb_SiSbtFs5UInt8V_Tgq5
+ _$ss13_StringObjectV10sharedUTF8SRys5UInt8VGvg
+ _$ss15ContiguousArrayV034_makeUniqueAndReserveCapacityIfNotD0yyFyXl_Ts5
+ _$ss15ContiguousArrayV12_endMutationyyFyXl_Ts5
+ _$ss15ContiguousArrayV15reserveCapacityyySiFyXl_Ts5
+ _$ss15ContiguousArrayV36_reserveCapacityAssumingUniqueBuffer8oldCountySi_tFyXl_Ts5
+ _$ss15ContiguousArrayV37_appendElementAssumeUniqueAndCapacity_03newD0ySi_xntFyXl_Ts5
+ _$ss20__StaticArrayStorageCN
+ _$ss22_ContiguousArrayBufferV19_uninitializedCount15minimumCapacityAByxGSi_SitcfCs5UInt8V_Tt1gq5
+ _$ss23_ContiguousArrayStorageCMn
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMR
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMd
+ _$ss32_copyCollectionToContiguousArrayys0dE0Vy7ElementQzGxSlRzlFSS8UTF8ViewV_Tgq5
+ _$ss5ErrorMp
+ _$ss5Error_pMR
+ _$ss5Error_pMd
+ _$ss5UInt8VMn
+ _$ss9_typeName_9qualifiedSSypXp_SbtF
+ _$sypN
+ _$sypWOc
+ _KSUAssetPreSUStagingCacheDeleteLevelKey
+ _OBJC_CLASS_$_SUCoreBiome
+ _OBJC_CLASS_$_SUCoreBiomeEventPayloadBase
+ _OBJC_CLASS_$_SUCoreBiomeEventPayloadPSUSState
+ _OBJC_CLASS_$__TtCs12_SwiftObject
+ _OBJC_METACLASS_$_SUCoreBiome
+ _OBJC_METACLASS_$_SUCoreBiomeEventPayloadBase
+ _OBJC_METACLASS_$_SUCoreBiomeEventPayloadPSUSState
+ _OBJC_METACLASS_$__TtCs12_SwiftObject
+ __36-[SUCoreScan _clearCurrentOperation]_block_invoke.861
+ __39-[SUCoreMobileAsset _reportDownloaded:]_block_invoke.1229
+ __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke.585
+ __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke_2.586
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1106
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1110
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1117
+ __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke.1167
+ __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke_2.1168
+ __57-[SUCoreUpdateDownloader actionDownloadPSUSAssets:error:]_block_invoke.493
+ __61-[SUCoreUpdateDownloader actionReportDownloadProgress:error:]_block_invoke.548
+ __63+[SUCoreSpace mobileAssetResumeWithCompletionQueue:completion:]_block_invoke.504
+ __CLASS_METHODS_SUCoreBiome
+ __DATA_SUCoreBiome
+ __DATA__TtC18SoftwareUpdateCoreP33_109DF3E415A26EAA056866113706C94811AIRReporter
+ __INSTANCE_METHODS_SUCoreBiome
+ __METACLASS_DATA_SUCoreBiome
+ __METACLASS_DATA__TtC18SoftwareUpdateCoreP33_109DF3E415A26EAA056866113706C94811AIRReporter
+ __OBJC_$_INSTANCE_METHODS_SUCoreBiomeEventPayloadPSUSState
+ __OBJC_$_INSTANCE_VARIABLES_SUCoreBiomeEventPayloadPSUSState
+ __OBJC_$_PROP_LIST_SUCoreBiomeEventPayloadPSUSState
+ __OBJC_CLASS_RO_$_SUCoreBiomeEventPayloadBase
+ __OBJC_CLASS_RO_$_SUCoreBiomeEventPayloadPSUSState
+ __OBJC_METACLASS_RO_$_SUCoreBiomeEventPayloadBase
+ __OBJC_METACLASS_RO_$_SUCoreBiomeEventPayloadPSUSState
+ ___63-[SUCoreScan _shouldPerformPSUSScanFromFoundDescriptor:policy:]_block_invoke
+ ___64-[SUCoreUpdateDownloader _emitNotPerformingPSUSDownloadToBiome:]_block_invoke
+ ___NSArray0__struct
+ ___swift_allocate_value_buffer
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_project_value_buffer
+ ___swift_reflection_version
+ __swiftEmptyArrayStorage
+ __swiftImmortalRefCount
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_SoftwareUpdateCore
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_SoftwareUpdateCore
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_SoftwareUpdateCore
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_SoftwareUpdateCore
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_SoftwareUpdateCore
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_SoftwareUpdateCore
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_SoftwareUpdateCore
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_SoftwareUpdateCore
+ __swift_stdlib_bridgeErrorToNSError
+ __swift_stdlib_malloc_size
+ _kSUCoreControllerPreSUStagingCacheDeleteAmountPurgedKey
+ _kSUCoreControllerPreSUStagingCacheDeleteAmountRequestedKey
+ _kSUCoreControllerPreSUStagingCacheDeleteLevelKey
+ _kSUCoreControllerPreSUStagingEffectiveCacheDeleteLevelKey
+ _kSUCoreControllerPreSUStagingMaxOptionalSizeKey
+ _malloc_size
+ _memcpy
+ _memmove
+ _objc_allocWithZone
+ _objc_msgSend$_biomePayloadForUpdate:error:
+ _objc_msgSend$_emitNotPerformingPSUSDownloadToBiome:
+ _objc_msgSend$_isPreSUStagingEnabled:
+ _objc_msgSend$_shouldStageOptionalPSUSAssets:
+ _objc_msgSend$getFreeSpace:
+ _objc_msgSend$preSUStagingCacheDeleteLevel
+ _objc_msgSend$recordEndEvent:
+ _objc_msgSend$recordStartEvent:
+ _objc_msgSend$safeIntForKey:defaultValue:
+ _objc_msgSend$setErrors:
+ _objc_msgSend$setPsusOpType:
+ _objc_msgSend$setUpdateType:
+ _objc_opt_self
+ _swift_allocError
+ _swift_allocObject
+ _swift_arrayDestroy
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_deallocClassInstance
+ _swift_deletedMethodError
+ _swift_dynamicCastObjCClass
+ _swift_errorRelease
+ _swift_errorRetain
+ _swift_getObjCClassFromMetadata
+ _swift_getObjCClassMetadata
+ _swift_getObjectType
+ _swift_getTypeByMangledNameInContext2
+ _swift_getWitnessTable
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_once
+ _swift_release
+ _swift_retain
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_unknownObjectRetain
+ _symbolic So8NSObjectCSg
+ _symbolic _____ 18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLC
+ _symbolic _____Sg 26AppleIntelligenceReporting0aB18AssetDeliveryEventV
+ _symbolic _____Sg 26AppleIntelligenceReporting0aB7UseCaseV
+ _symbolic _____Sg 26AppleIntelligenceReporting14UUIDIdentifierV
+ _symbolic ______p s5ErrorP
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
- -[SUCoreUpdateDownloader _isPreSUStagingEnabled]
- -[SUCoreUpdateDownloader _shouldStageOptionalPSUSAssets]
- GCC_except_table118
- __36-[SUCoreScan _clearCurrentOperation]_block_invoke.858
- __39-[SUCoreMobileAsset _reportDownloaded:]_block_invoke.1226
- __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke.581
- __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke_2.582
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1103
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1107
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1114
- __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke.1164
- __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke_2.1165
- __57-[SUCoreUpdateDownloader actionDownloadPSUSAssets:error:]_block_invoke.489
- __61-[SUCoreUpdateDownloader actionReportDownloadProgress:error:]_block_invoke.544
- __63+[SUCoreSpace mobileAssetResumeWithCompletionQueue:completion:]_block_invoke.505
- _objc_msgSend$_isPreSUStagingEnabled
- _objc_msgSend$_shouldStageOptionalPSUSAssets

```
