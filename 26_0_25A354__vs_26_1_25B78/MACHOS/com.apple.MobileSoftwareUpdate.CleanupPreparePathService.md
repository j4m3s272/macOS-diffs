## com.apple.MobileSoftwareUpdate.CleanupPreparePathService

> `/System/Library/PrivateFrameworks/MobileSoftwareUpdate.framework/Versions/A/XPCServices/com.apple.MobileSoftwareUpdate.CleanupPreparePathService.xpc/Contents/MacOS/com.apple.MobileSoftwareUpdate.CleanupPreparePathService`

```diff

-2422.1.2.0.0
-  __TEXT.__text: 0xa48a0
-  __TEXT.__auth_stubs: 0x1b40
+2422.41.2.0.0
+  __TEXT.__text: 0xa880c
+  __TEXT.__auth_stubs: 0x1b60
   __TEXT.__objc_stubs: 0x4d20
-  __TEXT.__objc_methlist: 0x1eac
-  __TEXT.__cstring: 0x1a19a
+  __TEXT.__objc_methlist: 0x1ee4
+  __TEXT.__cstring: 0x1a391
   __TEXT.__const: 0x77b20
   __TEXT.__oslogstring: 0x1a0e
-  __TEXT.__objc_classname: 0x264
-  __TEXT.__gcc_except_tab: 0x514
-  __TEXT.__objc_methname: 0x54f8
-  __TEXT.__objc_methtype: 0x100f
+  __TEXT.__objc_classname: 0x266
+  __TEXT.__gcc_except_tab: 0x518
+  __TEXT.__objc_methname: 0x5563
+  __TEXT.__objc_methtype: 0x1029
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0x1300
+  __TEXT.__unwind_info: 0x1328
   __TEXT.__eh_frame: 0x318
-  __DATA_CONST.__auth_got: 0xdb0
+  __DATA_CONST.__auth_got: 0xdc0
   __DATA_CONST.__got: 0x388
   __DATA_CONST.__auth_ptr: 0x70
-  __DATA_CONST.__const: 0x2b08
-  __DATA_CONST.__cfstring: 0xd180
+  __DATA_CONST.__const: 0x2b28
+  __DATA_CONST.__cfstring: 0xd280
   __DATA_CONST.__objc_classlist: 0xd8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_classrefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xc8
-  __DATA_CONST.__objc_intobj: 0x1e0
-  __DATA_CONST.__objc_arraydata: 0x760
-  __DATA_CONST.__objc_dictobj: 0x1e0
+  __DATA_CONST.__objc_intobj: 0x1f8
+  __DATA_CONST.__objc_arraydata: 0x770
+  __DATA_CONST.__objc_dictobj: 0x208
   __DATA_CONST.__objc_arrayobj: 0x108
-  __DATA.__objc_const: 0x2708
-  __DATA.__objc_selrefs: 0x1808
-  __DATA.__objc_ivar: 0x1c4
+  __DATA.__objc_const: 0x2738
+  __DATA.__objc_selrefs: 0x1810
+  __DATA.__objc_ivar: 0x1c8
   __DATA.__objc_data: 0x870
-  __DATA.__data: 0x568
-  __DATA.__bss: 0x2a0
+  __DATA.__data: 0x570
+  __DATA.__bss: 0x2a8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/CoreTelephony.framework/Versions/A/CoreTelephony

   - /usr/lib/liblzma.5.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpartition2_dynamic.dylib
-  UUID: 1E9BC65B-6A5D-33F2-A1FC-108FDF199A32
-  Functions: 1883
-  Symbols:   9103
+  UUID: 97063A9C-0666-315A-9A2F-3A5989E7E4C8
+  Functions: 1893
+  Symbols:   9158
   CStrings:  0
 
Symbols:
+ +[MSUSFRTargetController sfrController:].cold.1
+ +[MSUTargetController pushController:].cold.1
+ +[UMEventRecorder enableTesting]
+ -[MSUFreeSpaceManager setEntitledReservation:unentitledReserveAmount:error:]
+ -[MSUSFRTargetController .cxx_destruct]
+ -[MSUTargetController .cxx_destruct]
+ -[MSUTargetController parentController]
+ -[MSUTargetController setParentController:]
+ -[UMEventRecorder addPersistentAttributes:]
+ /AppleInternal/Library/BuildRoots/4~B_5OugDNaSfQ29IwLvqMiMuF75JeMrJDaRI5VCs/Library/Caches/com.apple.xbs/Sources/ramrod/MSUBootFirmwareUpdater/
+ /AppleInternal/Library/BuildRoots/4~B_5OugDNaSfQ29IwLvqMiMuF75JeMrJDaRI5VCs/Library/Caches/com.apple.xbs/Sources/ramrod/ramrod/
+ /AppleInternal/Library/BuildRoots/4~B_5OugDNaSfQ29IwLvqMiMuF75JeMrJDaRI5VCs/Library/Caches/com.apple.xbs/Sources/ramrod/ramrod/macOS/
+ /AppleInternal/Library/BuildRoots/4~B_5OugDNaSfQ29IwLvqMiMuF75JeMrJDaRI5VCs/Library/Caches/com.apple.xbs/Sources/ramrod/restored/AsyncCheckpoint/
+ /AppleInternal/Library/BuildRoots/4~B_wDugAIDy5BGZi2HJvRonWn55ScPElhqDFkWUE/Library/Caches/com.apple.xbs/Sources/bless_libraries/bless2/libbless2/
+ /AppleInternal/Library/BuildRoots/4~B_wdugD767OGCDKuA2TW-ZeP0e_S0AX3i7tG1Sk/Library/Caches/com.apple.xbs/Sources/PurpleRestore_libpartition/libusbrestore/
+ /AppleInternal/Library/BuildRoots/4~B_wdugD767OGCDKuA2TW-ZeP0e_S0AX3i7tG1Sk/Library/Caches/com.apple.xbs/Sources/PurpleRestore_libpartition/ramrod/
+ /AppleInternal/Library/BuildRoots/4~CAQiugDMpqjWi8P_TLuNCCPwAuqB-S1rxzb-cIc/Library/Caches/com.apple.xbs/Sources/UpdateMetrics/UpdateMetrics/
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventCheckpoint.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventCleanup.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventRecorder.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventShim.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventSubmitter.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(DevNodeWriter.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(IODualSPIWriter.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(IOServiceWriter.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(MSUBootFirmwareError.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(MSUBootFirmwareUpdater.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(PCIeNANDBootWriter.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(MSUBootObjectCopier.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(MSUCheckpointAsyncBlockContext.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(MSUCheckpointAsyncContext.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_checkpoint.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_error.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_iokit_helpers.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_lib.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_log.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_nvram.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_splat.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_ticket.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_update.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libbless2.a(bless2.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libbless2.a(log.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libpartition.a(AMRestorePartition.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/libpartition.a(partition.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/Symbols/BuiltProducts/libBuildInfo.a(BIDeviceInformation.o)
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUApplicationManager.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUAssetStager.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUFreeSpaceManager.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSULogAnnotatedSum.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUResultState.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUSFRTargetController.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUTargetController.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MobileSoftwareUpdateConstants.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MobileSoftwareUpdatePreferences.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/NeRDSPI.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/boot_policy_support.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/cleanup_prepare_path_handlers.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/cleanup_prepare_path_service.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/clientServerIPC.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/common-1b7daefa292c874f401bb7a1f4a00516.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/common-6a8dd7573e57da24842b821a893fe080.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/gestalt_interface.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/log.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/msu_log.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/msu_nvram.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/restore_log.o
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/BuildInfo/
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/CleanupPreparePathService/
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/UpdateBrainService/
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/UpdateBrainService/MSUAssetStager/
+ /AppleInternal/Library/BuildRoots/4~CAQjugC95RuAYsCkk-vYbfYDskBz9MtTgLug7-s/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/UpdateBrainService/MSUBrain/
+ GCC_except_table209
+ GCC_except_table39
+ OBJC_IVAR_$_MSUTargetController._parentController
+ __56-[UMEventRecorder submitEventsInBackground:withOptions:]_block_invoke.697
+ ___40+[MSUSFRTargetController sfrController:]_block_invoke
+ ___TESTING
+ ___block_descriptor_44_e8_32s_e8_I16?0*8l
+ ___copy_helper_block_e8_32s
+ ___destroy_helper_block_e8_32s
+ __block_literal_global.434
+ __block_literal_global.437
+ __block_literal_global.489
+ __block_literal_global.767
+ _objc_msgSend$addPersistentAttributes:
+ _objc_msgSend$parentController
+ _objc_msgSend$setParentController:
+ _objc_retainAutoreleaseReturnValue
+ _objc_unsafeClaimAutoreleasedReturnValue
+ sfrController:.onceToken
- -[MSUFreeSpaceManager setEntitledReservation:error:]
- -[MSUSFRTargetController dealloc]
- -[MSUSFRTargetController promoteFallbackRecovery:error:].cold.4
- /AppleInternal/Library/BuildRoots/4~B66iugBlOXgf778E7gTNNe9aho0_sVMQ1DfwDUE/Library/Caches/com.apple.xbs/Sources/ramrod/MSUBootFirmwareUpdater/
- /AppleInternal/Library/BuildRoots/4~B66iugBlOXgf778E7gTNNe9aho0_sVMQ1DfwDUE/Library/Caches/com.apple.xbs/Sources/ramrod/ramrod/
- /AppleInternal/Library/BuildRoots/4~B66iugBlOXgf778E7gTNNe9aho0_sVMQ1DfwDUE/Library/Caches/com.apple.xbs/Sources/ramrod/ramrod/macOS/
- /AppleInternal/Library/BuildRoots/4~B66iugBlOXgf778E7gTNNe9aho0_sVMQ1DfwDUE/Library/Caches/com.apple.xbs/Sources/ramrod/restored/AsyncCheckpoint/
- /AppleInternal/Library/BuildRoots/4~B6r8ugAJ8xpkGtlJmnWylW2Nx3NxZJAbOSdOMPg/Library/Caches/com.apple.xbs/Sources/bless_libraries/bless2/libbless2/
- /AppleInternal/Library/BuildRoots/4~B6sYugDmWgs6cjhIzZm0fGYKSNARjIfzo8SQulw/Library/Caches/com.apple.xbs/Sources/PurpleRestore_libpartition/libusbrestore/
- /AppleInternal/Library/BuildRoots/4~B6sYugDmWgs6cjhIzZm0fGYKSNARjIfzo8SQulw/Library/Caches/com.apple.xbs/Sources/PurpleRestore_libpartition/ramrod/
- /AppleInternal/Library/BuildRoots/4~B7a_ugA_KAtt0HmoWM_DJyXOB5eRdL19kQYdICw/Library/Caches/com.apple.xbs/Sources/UpdateMetrics/UpdateMetrics/
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventCheckpoint.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventCleanup.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventRecorder.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventShim.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/lib/libUpdateMetrics.a(UMEventSubmitter.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(DevNodeWriter.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(IODualSPIWriter.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(IOServiceWriter.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(MSUBootFirmwareError.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(MSUBootFirmwareUpdater.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libMSUBootFirmwareUpdater.a(PCIeNANDBootWriter.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(MSUBootObjectCopier.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(MSUCheckpointAsyncBlockContext.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(MSUCheckpointAsyncContext.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_checkpoint.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_error.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_iokit_helpers.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_lib.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_log.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_nvram.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_splat.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_ticket.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libRamrodUpdateBrain.a(ramrod_update.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libbless2.a(bless2.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libbless2.a(log.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libpartition.a(AMRestorePartition.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.Internal.sdk/usr/local/lib/libpartition.a(partition.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/Symbols/BuiltProducts/libBuildInfo.a(BIDeviceInformation.o)
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUApplicationManager.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUAssetStager.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUFreeSpaceManager.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSULogAnnotatedSum.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUResultState.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUSFRTargetController.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MSUTargetController.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MobileSoftwareUpdateConstants.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/MobileSoftwareUpdatePreferences.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/NeRDSPI.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/boot_policy_support.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/cleanup_prepare_path_handlers.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/cleanup_prepare_path_service.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/clientServerIPC.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/common-d61b1b9f75541fa6af9b96231e2b5816.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/common-eb6685b05079f95c1f3ca217f92fb580.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/gestalt_interface.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/log.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/msu_log.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/msu_nvram.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Binaries/MobileSoftwareUpdate/install/TempContent/Objects/MobileSoftwareUpdate.build/CleanupPreparePathService.build/Objects-normal/arm64e/restore_log.o
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/BuildInfo/
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/CleanupPreparePathService/
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/UpdateBrainService/
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/UpdateBrainService/MSUAssetStager/
- /AppleInternal/Library/BuildRoots/4~B7bBugB1is6ZXIH4U_SmqKXj32L_ECbD1REAtrs/Library/Caches/com.apple.xbs/Sources/MobileSoftwareUpdate/UpdateBrainService/MSUBrain/
- GCC_except_table0
- GCC_except_table210
- GCC_except_table38
- __56-[UMEventRecorder submitEventsInBackground:withOptions:]_block_invoke.679
- ___block_descriptor_44_e8_32o_e8_I16?0*8l
- __block_literal_global.148
- __block_literal_global.201
- __block_literal_global.749
- _objc_msgSend$dictionaryWithObject:forKey:
- _objc_msgSend$lastObject
- _objc_msgSend$removeLastObject
- _sGlobalTargetObjectStack

```
