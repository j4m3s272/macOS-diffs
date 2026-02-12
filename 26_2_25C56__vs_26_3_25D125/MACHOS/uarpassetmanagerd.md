## uarpassetmanagerd

> `/usr/libexec/uarpassetmanagerd`

```diff

-1338.60.22.0.0
-  __TEXT.__text: 0x2643c
-  __TEXT.__auth_stubs: 0x4e0
-  __TEXT.__objc_stubs: 0x2260
-  __TEXT.__objc_methlist: 0x1124
-  __TEXT.__cstring: 0x28df
-  __TEXT.__oslogstring: 0x174b
-  __TEXT.__objc_methname: 0x285b
-  __TEXT.__objc_classname: 0x2db
-  __TEXT.__objc_methtype: 0x80f
-  __TEXT.__gcc_except_tab: 0x1a0
-  __TEXT.__info_plist: 0x3f3
-  __TEXT.__unwind_info: 0x378
-  __DATA_CONST.__auth_got: 0x280
-  __DATA_CONST.__got: 0x180
-  __DATA_CONST.__const: 0x1fd0
-  __DATA_CONST.__cfstring: 0x2820
-  __DATA_CONST.__objc_classlist: 0x78
+1338.80.37.0.0
+  __TEXT.__text: 0x29ff0
+  __TEXT.__auth_stubs: 0x510
+  __TEXT.__objc_stubs: 0x24a0
+  __TEXT.__objc_methlist: 0x129c
+  __TEXT.__cstring: 0x2b0c
+  __TEXT.__oslogstring: 0x1965
+  __TEXT.__objc_methname: 0x2b94
+  __TEXT.__objc_classname: 0x2fe
+  __TEXT.__objc_methtype: 0x829
+  __TEXT.__gcc_except_tab: 0x1ac
+  __TEXT.__info_plist: 0x3fa
+  __TEXT.__unwind_info: 0x3b0
+  __DATA_CONST.__auth_got: 0x298
+  __DATA_CONST.__got: 0x190
+  __DATA_CONST.__const: 0x2368
+  __DATA_CONST.__cfstring: 0x29a0
+  __DATA_CONST.__objc_classlist: 0x80
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x28
-  __DATA_CONST.__objc_superrefs: 0x70
+  __DATA_CONST.__objc_superrefs: 0x78
   __DATA_CONST.__objc_intobj: 0x18
-  __DATA.__objc_const: 0x2b50
-  __DATA.__objc_selrefs: 0xad0
-  __DATA.__objc_ivar: 0x160
-  __DATA.__objc_data: 0x4b0
+  __DATA.__objc_const: 0x2d48
+  __DATA.__objc_selrefs: 0xb70
+  __DATA.__objc_ivar: 0x17c
+  __DATA.__objc_data: 0x500
   __DATA.__data: 0x480
   __DATA.__bss: 0x40
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: B32DE640-AFEF-3149-9EFE-12FF7F4AA792
-  Functions: 431
-  Symbols:   5003
+  UUID: B83EB583-D52B-3DD9-98A5-1805CA34B736
+  Functions: 466
+  Symbols:   5446
   CStrings:  0
 
Symbols:
+ +[UARPAssetSubscriptionMobileAssetSU supportsSecureCoding]
+ -[UARPAssetManagerController handleNotification:]
+ -[UARPAssetManagerServiceInstance checkForUpdate:]
+ -[UARPAssetManagerServiceInstance createPersonality:]
+ -[UARPAssetManagerServiceInstance softwareUpdateAudienceChange]
+ -[UARPAssetManagerServiceInstance unregisterForSubscription:]
+ -[UARPAssetManagerServiceInstanceMobileAsset createPersonality:]
+ -[UARPAssetManagerServiceInstanceMobileAsset softwareUpdateAudienceChange]
+ -[UARPAssetManagerServiceManager checkForUpdate:]
+ -[UARPAssetManagerServiceManager softwareUpdateAudienceChange]
+ -[UARPAssetSubscriptionMobileAsset pallasServerURL]
+ -[UARPAssetSubscriptionMobileAsset setPallasServerURL:]
+ -[UARPAssetSubscriptionMobileAssetSU .cxx_destruct]
+ -[UARPAssetSubscriptionMobileAssetSU activeVersion]
+ -[UARPAssetSubscriptionMobileAssetSU copyWithZone:]
+ -[UARPAssetSubscriptionMobileAssetSU description]
+ -[UARPAssetSubscriptionMobileAssetSU encodeWithCoder:]
+ -[UARPAssetSubscriptionMobileAssetSU forceInstall]
+ -[UARPAssetSubscriptionMobileAssetSU hash]
+ -[UARPAssetSubscriptionMobileAssetSU initWithAppleModelNumber:hwFusing:domain:activeVersion:internalVersion:internalVariant:]
+ -[UARPAssetSubscriptionMobileAssetSU initWithCoder:]
+ -[UARPAssetSubscriptionMobileAssetSU internalVariant]
+ -[UARPAssetSubscriptionMobileAssetSU internalVersion]
+ -[UARPAssetSubscriptionMobileAssetSU isEqual:]
+ -[UARPAssetSubscriptionMobileAssetSU isEqualForAnyDomain:]
+ -[UARPAssetSubscriptionMobileAssetSU setForceInstall:]
+ -[UARPAssetSubscriptionMobileAssetSU setInternalVariant:]
+ -[UARPAssetSubscriptionMobileAssetSU setSoftwareUpdateDefaultAssetAudience:]
+ -[UARPAssetSubscriptionMobileAssetSU softwareUpdateDefaultAssetAudience]
+ -[UARPSettingsAccessory forceInstall]
+ -[UARPSettingsAccessory setForceInstall:]
+ -[UARPSettingsAccessory setSoftwareUpdateAssetType:]
+ -[UARPSettingsAccessory setSoftwareUpdateEraseInstall:]
+ -[UARPSettingsAccessory softwareUpdateAssetType]
+ -[UARPSettingsAccessory softwareUpdateEraseInstall]
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUDPreferences.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUDeveloperSettingsDatabase.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUDeveloperSettingsUtils.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUHelperInstance.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUHelperStrings.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUInternalSettingsStrings.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUStrings.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/NSUserDefaults+AUHelper.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/SandboxingSupport.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetCacheRecord.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerController.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerListener.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceInstance-1b885c18014ea7ed16ea34900715d54c.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceInstanceMobileAsset.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceManager.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceTypes.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerSettingsListener.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerStrings.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetSubscription.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetSubscriptionMobileAsset.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetSubscriptionMobileAssetSU.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAsyncAssetManagerUtils.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPDeploymentRule.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPDeploymentRuleConfig.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPError.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPSandboxExtension.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPSettingsAccessory.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/main.o
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AUDeveloperSettings/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AsyncAssetManager/uarpassetmanagerd/Common/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AsyncAssetManager/uarpassetmanagerd/Common/Cache/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AsyncAssetManager/uarpassetmanagerd/Common/MobileAssetSubscriptions/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AsyncAssetManager/uarpassetmanagerd/Daemon/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AsyncAssetManager/uarpassetmanagerd/Daemon/ServiceManager/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/CommonCode/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/CoreUARP/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/MobileAccessoryUpdater/AUHelper/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/MobileAccessoryUpdater/AUHelper/helpers/
+ /AppleInternal/Library/BuildRoots/4~CHTIugAkIhWVh49Ejqraw0qQNK47wRBg5I5XwNk/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/MobileAccessoryUpdater/fud/
+ OBJC_IVAR_$_UARPAssetSubscriptionMobileAsset._pallasServerURL
+ OBJC_IVAR_$_UARPAssetSubscriptionMobileAssetSU._activeVersion
+ OBJC_IVAR_$_UARPAssetSubscriptionMobileAssetSU._forceInstall
+ OBJC_IVAR_$_UARPAssetSubscriptionMobileAssetSU._internalVariant
+ OBJC_IVAR_$_UARPAssetSubscriptionMobileAssetSU._internalVersion
+ OBJC_IVAR_$_UARPAssetSubscriptionMobileAssetSU._softwareUpdateDefaultAssetAudience
+ OBJC_IVAR_$_UARPSettingsAccessory._forceInstall
+ OBJC_IVAR_$_UARPSettingsAccessory._softwareUpdateAssetType
+ OBJC_IVAR_$_UARPSettingsAccessory._softwareUpdateEraseInstall
+ UARPAssetSubscriptionMobileAssetSU.m
+ _MAGetPallasAudience
+ _OBJC_CLASS_$_NSUUID
+ _OBJC_CLASS_$_UARPAssetSubscriptionMobileAssetSU
+ _OBJC_METACLASS_$_UARPAssetSubscriptionMobileAssetSU
+ __44-[UARPAssetManagerServiceInstance copyCache]_block_invoke.373
+ __46-[UARPAssetManagerServiceInstance primeCache:]_block_invoke.400
+ __46-[UARPAssetManagerServiceInstance queryIsBusy]_block_invoke.385
+ __50-[UARPAssetManagerController initWithIdleTimeout:]_block_invoke.301
+ __50-[UARPAssetManagerServiceInstance checkForUpdate:]_block_invoke.382
+ __52-[UARPAssetManagerServiceInstance copySubscriptions]_block_invoke.377
+ __59-[UARPAssetManagerServiceInstance registerForSubscription:]_block_invoke.381
+ __60-[UARPAssetManagerServiceInstance clearAssetCacheForDomain:]_block_invoke.398
+ __61-[UARPAssetManagerServiceInstance checkCacheForSubscription:]_block_invoke.367
+ __61-[UARPAssetManagerServiceInstance checkCacheForSubscription:]_block_invoke.371
+ __OBJC_$_CLASS_METHODS_UARPAssetSubscriptionMobileAssetSU
+ __OBJC_$_INSTANCE_METHODS_UARPAssetSubscriptionMobileAssetSU
+ __OBJC_$_INSTANCE_VARIABLES_UARPAssetSubscriptionMobileAssetSU
+ __OBJC_$_PROP_LIST_UARPAssetSubscriptionMobileAssetSU
+ __OBJC_CLASS_RO_$_UARPAssetSubscriptionMobileAssetSU
+ __OBJC_METACLASS_RO_$_UARPAssetSubscriptionMobileAssetSU
+ ___50-[UARPAssetManagerServiceInstance checkForUpdate:]_block_invoke
+ ___61-[UARPAssetManagerServiceInstance unregisterForSubscription:]_block_invoke
+ ___block_descriptor_40_e8_32w_e33_v16?0"NSObject<OS_xpc_object>"8l
+ ___block_descriptor_41_e8_32s_e5_v8?0l
+ ___os_log_helper_16_2_4_8_32_8_64_8_64_8_64
+ __xpc_event_key_name
+ _compareOSVersion
+ _kAUDeveloperSettingsPallasURLOverrideKey
+ _kAUSettingsLocationPallasSUDefault
+ _kAccessoryForceInstallKey
+ _kPallasInternalAssetVariantKey
+ _kPallasSoftwareUpdateAssetTypeKey
+ _kPallasSoftwareUpdateEraseInstallKey
+ _kUARPAssetSubscriptionMobileAssetEncoderKeyActiveVersion
+ _kUARPAssetSubscriptionMobileAssetEncoderKeyForceInstall
+ _kUARPAssetSubscriptionMobileAssetEncoderKeyInternalVariant
+ _kUARPAssetSubscriptionMobileAssetEncoderKeyInternalVersion
+ _kUARPAssetSubscriptionMobileAssetEncoderKeyPallasServerURL
+ _kUARPAssetSubscriptionMobileAssetEncoderKeySUDefaultAudience
+ _loadProfilePallasURLOverrideSetting
+ _mobileAssetNewerThanRestoreVersion
+ _mobileAssetPrefixForSubscription
+ _notify_post
+ _objc_msgSend$assetManagerService
+ _objc_msgSend$checkForAssetUpdate:
+ _objc_msgSend$checkForUpdate:
+ _objc_msgSend$createPersonality:
+ _objc_msgSend$forceInstall
+ _objc_msgSend$handleNotification:
+ _objc_msgSend$initWithAppleModelNumber:hwFusing:domain:activeVersion:internalVersion:internalVariant:
+ _objc_msgSend$initWithUUIDString:
+ _objc_msgSend$internalVariant
+ _objc_msgSend$internalVersion
+ _objc_msgSend$pallasServerURL
+ _objc_msgSend$restoreVersion
+ _objc_msgSend$setForceInstall:
+ _objc_msgSend$setInternalVariant:
+ _objc_msgSend$setPallasServerURL:
+ _objc_msgSend$setSoftwareUpdateAssetType:
+ _objc_msgSend$setSoftwareUpdateDefaultAssetAudience:
+ _objc_msgSend$setSoftwareUpdateEraseInstall:
+ _objc_msgSend$softwareUpdateAudienceChange
+ _objc_msgSend$softwareUpdateDefaultAssetAudience
+ _objc_msgSend$unsubscribeForAsset:
+ _setPallasAudienceForSubscription
+ _xpc_set_event_stream_handler
- -[UARPAssetManagerServiceInstance checkForUpdate]
- -[UARPAssetManagerServiceManager checkForUpdate]
- -[UARPAssetSubscriptionMobileAsset internalAsset]
- -[UARPAssetSubscriptionMobileAsset setInternalAsset:]
- -[UARPAssetSubscriptionMobileAsset setSoftwareUpdateAsset:]
- -[UARPAssetSubscriptionMobileAsset softwareUpdateAsset]
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUDPreferences.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUDeveloperSettingsDatabase.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUDeveloperSettingsUtils.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUHelperInstance.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUHelperStrings.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUInternalSettingsStrings.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/AUStrings.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/NSUserDefaults+AUHelper.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/SandboxingSupport.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetCacheRecord.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerController.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerListener.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceInstance-fb8379ddd98d62afc3c108e69175c016.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceInstanceMobileAsset.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceManager.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceTypes.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerSettingsListener.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerStrings.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetSubscription.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetSubscriptionMobileAsset.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAsyncAssetManagerUtils.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPDeploymentRule.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPDeploymentRuleConfig.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPError.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPSandboxExtension.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPSettingsAccessory.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/main.o
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AUDeveloperSettings/
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AsyncAssetManager/uarpassetmanagerd/Common/
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AsyncAssetManager/uarpassetmanagerd/Common/Cache/
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AsyncAssetManager/uarpassetmanagerd/Daemon/
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/AsyncAssetManager/uarpassetmanagerd/Daemon/ServiceManager/
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/CommonCode/
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/CoreUARP/
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/MobileAccessoryUpdater/AUHelper/
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/MobileAccessoryUpdater/AUHelper/helpers/
- /AppleInternal/Library/BuildRoots/4~CB4JugAbm2c9ffeDIBO6vsyPw88qkSv8PqleHP4/Library/Caches/com.apple.xbs/Sources/AppleAccessoryManager/MobileAccessoryUpdater/fud/
- OBJC_IVAR_$_UARPAssetSubscriptionMobileAsset._internalAsset
- OBJC_IVAR_$_UARPAssetSubscriptionMobileAsset._softwareUpdateAsset
- __44-[UARPAssetManagerServiceInstance copyCache]_block_invoke.372
- __46-[UARPAssetManagerServiceInstance primeCache:]_block_invoke.402
- __46-[UARPAssetManagerServiceInstance queryIsBusy]_block_invoke.384
- __49-[UARPAssetManagerServiceInstance checkForUpdate]_block_invoke.381
- __52-[UARPAssetManagerServiceInstance copySubscriptions]_block_invoke.376
- __59-[UARPAssetManagerServiceInstance registerForSubscription:]_block_invoke.380
- __60-[UARPAssetManagerServiceInstance clearAssetCacheForDomain:]_block_invoke.397
- __61-[UARPAssetManagerServiceInstance checkCacheForSubscription:]_block_invoke.366
- __61-[UARPAssetManagerServiceInstance checkCacheForSubscription:]_block_invoke.370
- ___49-[UARPAssetManagerServiceInstance checkForUpdate]_block_invoke
- ___block_descriptor_40_e8_32s_e5_v8?0l
- _getPallasAudienceForAccessory
- _kPallasInternalAssetVariant
- _kUARPAssetSubscriptionMobileAssetEncoderKeyInternalAsset
- _kUARPAssetSubscriptionMobileAssetEncoderKeySUAsset
- _mobileAssetPrefixForAppleModelNumber
- _objc_msgSend$checkForUpdate
- _objc_msgSend$internalAsset
- _objc_msgSend$setInternalAsset:

```
