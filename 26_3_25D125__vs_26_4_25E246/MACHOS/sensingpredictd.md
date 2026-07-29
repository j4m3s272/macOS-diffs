## sensingpredictd

> `/usr/libexec/sensingpredictd`

```diff

-10.12.3.0.0
-  __TEXT.__text: 0x22c
-  __TEXT.__auth_stubs: 0xb0
-  __TEXT.__cstring: 0x137
-  __TEXT.__info_plist: 0x4ae
-  __TEXT.__unwind_info: 0x58
-  __DATA_CONST.__auth_got: 0x58
-  __DATA_CONST.__got: 0x8
+11.28.0.0.0
+  __TEXT.__text: 0x237c
+  __TEXT.__auth_stubs: 0x440
+  __TEXT.__const: 0x70
+  __TEXT.__swift5_entry: 0x8
+  __TEXT.__cstring: 0x1d1
+  __TEXT.__oslogstring: 0x47
+  __TEXT.__swift_as_entry: 0x8
+  __TEXT.__swift_as_ret: 0x8
+  __TEXT.__swift5_typeref: 0x61
+  __TEXT.__info_plist: 0x526
+  __TEXT.__unwind_info: 0xe8
+  __TEXT.__eh_frame: 0xb8
+  __DATA_CONST.__auth_got: 0x220
+  __DATA_CONST.__got: 0x50
+  __DATA_CONST.__auth_ptr: 0x28
+  __DATA_CONST.__const: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA.__data: 0x70
+  __DATA.__data: 0x88
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/AudioAccessoryServices.framework/Versions/A/AudioAccessoryServices
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /System/Library/PrivateFrameworks/MobileBluetooth.framework/Versions/A/MobileBluetooth
+  - /System/Library/PrivateFrameworks/SensingPredictDaemon.framework/Versions/A/SensingPredictDaemon
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E50698E3-97EC-3E1D-9E53-F917C7EE31F3
-  Functions: 1
-  Symbols:   14
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswift_Concurrency.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: 1E67F878-18B7-316C-A51B-8F381458BB63
+  Functions: 38
+  Symbols:   376
   CStrings:  0
 
Symbols:
+ 
+ /AppleInternal/Library/BuildRoots/4~CJvlugCRvboL5ZYnPUlyUkAbu9LP-nIxMzPLkLA/Library/Caches/com.apple.xbs/TemporaryDirectory.mKRkjt/Binaries/CoreSensing/install/TempContent/Objects/SensingPredict.build/sensingpredictd.build/Objects-normal/arm64e/Main.o
+ /AppleInternal/Library/BuildRoots/4~CJvlugCRvboL5ZYnPUlyUkAbu9LP-nIxMzPLkLA/Library/Caches/com.apple.xbs/TemporaryDirectory.mKRkjt/Binaries/CoreSensing/install/TempContent/Objects/SensingPredict.build/sensingpredictd.build/Objects-normal/arm64e/SandboxUtils.o
+ /AppleInternal/Library/BuildRoots/4~CJvlugCRvboL5ZYnPUlyUkAbu9LP-nIxMzPLkLA/Library/Caches/com.apple.xbs/TemporaryDirectory.mKRkjt/Binaries/CoreSensing/install/TempContent/Objects/SensingPredict.build/sensingpredictd.build/Objects-normal/arm64e/sensingpredictd.swiftmodule
+ /AppleInternal/Library/BuildRoots/4~CJvlugCRvboL5ZYnPUlyUkAbu9LP-nIxMzPLkLA/Library/Caches/com.apple.xbs/TemporaryDirectory.mKRkjt/Sources/CoreSensing/SensingPredict/sensingpredictd/
+ Main.swift
+ SandboxUtils.swift
+ _$s15sensingpredictd12SandboxUtilsV05enterB010identifier7profileySS_SStFZTf4nnd_n
+ _$s15sensingpredictd12SandboxUtilsV05enterB010identifier7profileySS_SStFZySaySPys4Int8VGSgGXEfU_
+ _$s15sensingpredictd12SandboxUtilsV17sandboxParameters33_503277BCCC2163D0A9B1034D7438B9E1LLSDyS2SGvpZ
+ _$s15sensingpredictd12SandboxUtilsV17sandboxParameters33_503277BCCC2163D0A9B1034D7438B9E1LLSDyS2SGvpZfiAFyXEfU_
+ _$s15sensingpredictd12SandboxUtilsV17sandboxParameters33_503277BCCC2163D0A9B1034D7438B9E1LL_WZ
+ _$s15sensingpredictd12SandboxUtilsV17sandboxParameters33_503277BCCC2163D0A9B1034D7438B9E1LL_Wz
+ _$s15sensingpredictd12SandboxUtilsV19withArrayOfCStrings33_503277BCCC2163D0A9B1034D7438B9E1LLyxSaySSG_xSaySPys4Int8VGSgGXEtlFZyt_Tt2g5021$s15sensingpredictd12bc48V05enterB010identifier7profileySS_SStFZySaySPys4O10VGSgGXEfU_SSSpyAHGSgTf1nnc_n
+ _$s15sensingpredictd12SandboxUtilsV7flatten33_503277BCCC2163D0A9B1034D7438B9E1LLySaySSGSDyS2SGFZTf4nd_n
+ _$s15sensingpredictd4MainV4mainyyYaKFZTf4d_n
+ _$s15sensingpredictd4MainV4mainyyYaKFZTf4d_nTQ1_
+ _$s15sensingpredictd4MainV4mainyyYaKFZTf4d_nTY0_
+ _$s15sensingpredictd4MainV4mainyyYaKFZTf4d_nTY2_
+ _$s15sensingpredictd4MainV4mainyyYaKFZTf4d_nTu
+ _$s15sensingpredictd6LoggerO5local33_503277BCCC2163D0A9B1034D7438B9E1LL2osABVvpZ
+ _$s15sensingpredictd6LoggerO5local33_503277BCCC2163D0A9B1034D7438B9E1LL_WZ
+ _$s15sensingpredictd6LoggerO5local33_503277BCCC2163D0A9B1034D7438B9E1LL_Wz
+ _$s15sensingpredictd6LoggerO6daemon33_EAB00FD9D6F0B3FF93E8CF7F659E281CLL2osABVvpZ
+ _$s15sensingpredictd6LoggerO6daemon33_EAB00FD9D6F0B3FF93E8CF7F659E281CLL_WZ
+ _$s15sensingpredictd6LoggerO6daemon33_EAB00FD9D6F0B3FF93E8CF7F659E281CLL_Wz
+ _$s20SensingPredictDaemon0C4MainO4mainyyYaFZ
+ _$s20SensingPredictDaemon0C4MainO4mainyyYaFZTu
+ _$s2os32getNullTerminatedUTF8PointerImpl_21storingStringOwnersInSVSS_SpyypGSgztF
+ _$s2os6LoggerV9logObjectSo03OS_a1_C0Cvg
+ _$s2os6LoggerV9subsystem8categoryACSS_SStcfC
+ _$s2os6LoggerVMa
+ _$sIetH_yts5Error_pIegHrzo_TR10async_MainTf3npf_n
+ _$sIetH_yts5Error_pIegHrzo_TR10async_MainTf3npf_nTQ0_
+ _$sIetH_yts5Error_pIegHrzo_TR10async_MainTf3npf_nTY1_
+ _$sIetH_yts5Error_pIegHrzo_TR10async_MainTf3npf_nTY2_
+ _$sIetH_yts5Error_pIegHrzo_TR10async_MainTf3npf_nTu
+ _$sSD11descriptionSSvg
+ _$sSD17dictionaryLiteralSDyxq_Gx_q_td_tcfCSS_SSTt0g5Tf4g_n
+ _$sSS10FoundationE36_unconditionallyBridgeFromObjectiveCySSSo8NSStringCSgFZ
+ _$sSS11utf8CStrings15ContiguousArrayVys4Int8VGvg
+ _$sSS4hash4intoys6HasherVz_tF
+ _$sSS6appendyySSF
+ _$sSS7cStringSSSPys4Int8VG_tcfC
+ _$sSS8UTF8ViewV13_foreignCountSiyF
+ _$sSSN
+ _$sSSSHsWP
+ _$sSS_SStMR
+ _$sSS_SStMd
+ _$sSa28_allocateBufferUninitialized15minimumCapacitys06_ArrayB0VyxGSi_tFZ
+ _$sSa6append10contentsOfyqd__n_t7ElementQyd__RszSTRd__lFs5UInt8V_SayAFGTgq5
+ _$sScA15unownedExecutorScevgTj
+ _$sScM6sharedScMvgZ
+ _$sScMMa
+ _$sScMScAsWP
+ _$sSo13os_log_type_ta0A0E4infoABvgZ
+ _$sSo13os_log_type_ta0A0E5debugABvgZ
+ _$sSo13os_log_type_ta0A0E7defaultABvgZ
+ _$ss11_StringGutsV16_deconstructUTF87scratchyXlSg5owner_xSi6lengthSb11usesScratchSb15allocatedMemorytSwSg_ts8_PointerRzlFSV_Tgq5
+ _$ss11_StringGutsV16_foreignCopyUTF84intoSiSgSrys5UInt8VG_tF
+ _$ss11_StringGutsV23_allocateForDeconstructyXl5owner_SVSi6lengthtyF
+ _$ss11_StringGutsV23_allocateForDeconstructyXl5owner_SVSi6lengthtyFTv_r
+ _$ss11_StringGutsV4growyySiF
+ _$ss11_StringGutsVN
+ _$ss12_ArrayBufferV20_consumeAndCreateNew14bufferIsUnique15minimumCapacity13growForAppendAByxGSb_SiSbtFSPys4Int8VGSg_Tg5
+ _$ss12_ArrayBufferV20_consumeAndCreateNew14bufferIsUnique15minimumCapacity13growForAppendAByxGSb_SiSbtFSS_Tg5
+ _$ss12_ArrayBufferV20_consumeAndCreateNew14bufferIsUnique15minimumCapacity13growForAppendAByxGSb_SiSbtFs5UInt8V_Tgq5
+ _$ss13_StringObjectV10sharedUTF8SRys5UInt8VGvg
+ _$ss15ContiguousArrayV16_createNewBuffer14bufferIsUnique15minimumCapacity13growForAppendySb_SiSbtFSPys4Int8VGSg_Tg5
+ _$ss15ContiguousArrayV16_createNewBuffer14bufferIsUnique15minimumCapacity13growForAppendySb_SiSbtFSpys4Int8VGSg_Tg5
+ _$ss17_assertionFailure__4file4line5flagss5NeverOs12StaticStringV_SSAHSus6UInt32VtF
+ _$ss18_DictionaryStorageC8allocate8capacityAByxq_GSi_tFZ
+ _$ss18_DictionaryStorageCMn
+ _$ss18_DictionaryStorageCyS2SGMR
+ _$ss18_DictionaryStorageCyS2SGMd
+ _$ss20__StaticArrayStorageCN
+ _$ss22_ContiguousArrayBufferV19_uninitializedCount15minimumCapacityAByxGSi_SitcfCs5UInt8V_Tt1gq5
+ _$ss22_ContiguousArrayBufferV20_consumeAndCreateNew14bufferIsUnique15minimumCapacity13growForAppendAByxGSb_SiSbtFSPys4Int8VGSg_Tg5Tm
+ _$ss22__RawDictionaryStorageC4find_9hashValues10_HashTableV6BucketV6bucket_Sb5foundtx_SitSHRzlFSS_Tg5
+ _$ss22__RawDictionaryStorageC4findys10_HashTableV6BucketV6bucket_Sb5foundtxSHRzlFSS_Tg5
+ _$ss23_ContiguousArrayStorageCMn
+ _$ss23_ContiguousArrayStorageCySPys4Int8VGSgGMR
+ _$ss23_ContiguousArrayStorageCySPys4Int8VGSgGMd
+ _$ss23_ContiguousArrayStorageCySSGMR
+ _$ss23_ContiguousArrayStorageCySSGMd
+ _$ss23_ContiguousArrayStorageCySS_SStGMR
+ _$ss23_ContiguousArrayStorageCySS_SStGMd
+ _$ss23_ContiguousArrayStorageCySpys4Int8VGSgGMR
+ _$ss23_ContiguousArrayStorageCySpys4Int8VGSgGMd
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMR
+ _$ss23_ContiguousArrayStorageCys5UInt8VGMd
+ _$ss27_stringCompareWithSmolCheck__9expectingSbs11_StringGutsV_ADs01_G16ComparisonResultOtF
+ _$ss32_copyCollectionToContiguousArrayys0dE0Vy7ElementQzGxSlRzlFSS8UTF8ViewV_Tgq5
+ _$ss4Int8VMn
+ _$ss4Int8VN
+ _$ss5UInt8VMn
+ _$ss6HasherV5_seedABSi_tcfC
+ _$ss6HasherV9_finalizeSiyF
+ _$sypWOc
+ _$sytN
+ _NSHomeDirectory
+ ___chkstk_darwin
+ ___stack_chk_fail
+ ___swift_allocate_value_buffer
+ ___swift_async_entry_functlets
+ ___swift_async_ret_functlets
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_project_value_buffer
+ ___swift_reflection_version
+ __os_log_impl
+ __set_user_dir_suffix
+ __swiftEmptyArrayStorage
+ __swiftEmptyDictionarySingleton
+ __swiftImmortalRefCount
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_sensingpredictd
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_sensingpredictd
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_sensingpredictd
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_sensingpredictd
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_sensingpredictd
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_sensingpredictd
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_sensingpredictd
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_sensingpredictd
+ __swift_stdlib_malloc_size
+ _bzero
+ _confstr
+ _free
+ _main
+ _malloc_size
+ _memcpy
+ _memmove
+ _objc_release
+ _objc_retainAutoreleasedReturnValue
+ _os_log_type_enabled
+ _realpath$DARWIN_EXTSN
+ _strdup
+ _swift_allocObject
+ _swift_arrayDestroy
+ _swift_arrayInitWithCopy
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_errorInMain
+ _swift_getObjectType
+ _swift_getTypeByMangledNameInContext2
+ _swift_initStackObject
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_job_run
+ _swift_once
+ _swift_release
+ _swift_retain
+ _swift_setDeallocating
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_task_alloc
+ _swift_task_asyncMainDrainQueue
+ _swift_task_create
+ _swift_task_dealloc
+ _swift_task_getMainExecutor
+ _swift_task_switch
+ _swift_unknownObjectRelease
+ _swift_unknownObjectRetain
+ _symbolic SS_SSt
+ _symbolic _____yS2SG s18_DictionaryStorageC
+ _symbolic _____ySPy_____GSgG s23_ContiguousArrayStorageC s4Int8V
+ _symbolic _____ySSG s23_ContiguousArrayStorageC
+ _symbolic _____ySS_SStG s23_ContiguousArrayStorageC
+ _symbolic _____ySpy_____GSgG s23_ContiguousArrayStorageC s4Int8V
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
- _LogControl
- _LogPrintF
- __LogCategory_Initialize
- _dispatch_main
- _fcntl
- _getenv
- _objc_autoreleasePoolPop
- _objc_autoreleasePoolPush
- _open
- radr://5614542

```
