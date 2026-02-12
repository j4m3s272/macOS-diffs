## UARPUpdaterServiceDisplay

> `/System/Library/PrivateFrameworks/MobileAccessoryUpdater.framework/XPCServices/UARPUpdaterServiceDisplay.xpc/Contents/MacOS/UARPUpdaterServiceDisplay`

```diff

-102.40.3.0.0
-  __TEXT.__text: 0x12ffc
-  __TEXT.__auth_stubs: 0x850
-  __TEXT.__objc_stubs: 0x1d80
-  __TEXT.__objc_methlist: 0xb48
-  __TEXT.__const: 0x88
-  __TEXT.__gcc_except_tab: 0x8c0
-  __TEXT.__objc_methname: 0x22e5
-  __TEXT.__cstring: 0x1927
-  __TEXT.__oslogstring: 0x269d
-  __TEXT.__objc_classname: 0x145
-  __TEXT.__objc_methtype: 0xa42
-  __TEXT.__unwind_info: 0x398
-  __DATA_CONST.__auth_got: 0x438
-  __DATA_CONST.__got: 0x1a0
-  __DATA_CONST.__const: 0x410
-  __DATA_CONST.__cfstring: 0xce0
-  __DATA_CONST.__objc_classlist: 0x50
+113.80.9.0.0
+  __TEXT.__text: 0x10b48
+  __TEXT.__auth_stubs: 0x900
+  __TEXT.__objc_stubs: 0x1a00
+  __TEXT.__objc_methlist: 0xa60
+  __TEXT.__const: 0x90
+  __TEXT.__gcc_except_tab: 0x81c
+  __TEXT.__objc_methname: 0x2151
+  __TEXT.__cstring: 0x1638
+  __TEXT.__oslogstring: 0x2419
+  __TEXT.__objc_classname: 0x114
+  __TEXT.__objc_methtype: 0x9a9
+  __TEXT.__unwind_info: 0x298
+  __DATA_CONST.__auth_got: 0x490
+  __DATA_CONST.__got: 0x1b8
+  __DATA_CONST.__const: 0x290
+  __DATA_CONST.__cfstring: 0xd40
+  __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x38
+  __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_intobj: 0xc0
-  __DATA_CONST.__objc_arraydata: 0x48
-  __DATA_CONST.__objc_arrayobj: 0x90
+  __DATA_CONST.__objc_arraydata: 0x10
+  __DATA_CONST.__objc_arrayobj: 0x18
   __DATA_CONST.__objc_doubleobj: 0x20
-  __DATA.__objc_const: 0x17b0
-  __DATA.__objc_selrefs: 0xa48
-  __DATA.__objc_ivar: 0xc8
-  __DATA.__objc_data: 0x320
+  __DATA.__objc_const: 0x1578
+  __DATA.__objc_selrefs: 0x968
+  __DATA.__objc_ivar: 0xa8
+  __DATA.__objc_data: 0x280
   __DATA.__data: 0x1e0
   __DATA.__bss: 0x20
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/Network.framework/Versions/A/Network
+  - /System/Library/PrivateFrameworks/AUSettings.framework/Versions/A/AUSettings
   - /System/Library/PrivateFrameworks/CoreUARP.framework/Versions/A/CoreUARP
   - /System/Library/PrivateFrameworks/IASUtilities.framework/Versions/A/IASUtilities
-  - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
   - /System/Library/PrivateFrameworks/MobileDevice.framework/Versions/A/MobileDevice
   - /System/Library/PrivateFrameworks/OSUpdate.framework/Versions/A/OSUpdate
   - /System/Library/PrivateFrameworks/RemoteServiceDiscovery.framework/Versions/A/RemoteServiceDiscovery

   - /System/Library/PrivateFrameworks/SoftwareUpdate.framework/Versions/A/SoftwareUpdate
   - /System/Library/PrivateFrameworks/SoftwareUpdateCoreSupport.framework/Versions/A/SoftwareUpdateCoreSupport
   - /System/Library/PrivateFrameworks/StorageKit.framework/Versions/A/StorageKit
+  - /System/Library/PrivateFrameworks/UARPAssetManager.framework/Versions/A/UARPAssetManager
   - /System/Library/PrivateFrameworks/UARPUpdaterService.framework/Versions/A/UARPUpdaterService
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: EFE42853-5C80-3875-8615-61D115913BFF
-  Functions: 312
-  Symbols:   230
+  UUID: 8060E01E-FA29-3BD3-ABA2-BED80DDB904E
+  Functions: 262
+  Symbols:   235
   CStrings:  0
 
Symbols:
+ _AMAuthInstallSupportGetValueForKeyPathInDict
+ _AMRestorableDeviceGetSecurityDomain
+ _AMRestorableDeviceSetLogFileURL
+ _CFArrayGetCount
+ _CFArrayGetValueAtIndex
+ _CFDictionaryCreateMutable
+ _CFDictionaryGetCount
+ _CFDictionaryGetKeysAndValues
+ _CFDictionaryGetValue
+ _CFDictionaryRemoveValue
+ _CFDictionarySetValue
+ _CFStringCreateWithFormat
+ _CFURLCreateCopyAppendingPathComponent
+ _IORegistryEntryGetParentEntry
+ _IORegistryEntryInPlane
+ _NSURLFileSizeKey
+ _OBJC_CLASS_$_AUDeveloperSettingsDatabase
+ _OBJC_CLASS_$_NSData
+ _OBJC_CLASS_$_NSFileManager
+ _OBJC_CLASS_$_NSURL
+ _OBJC_CLASS_$_UARPAssetManagerClient
+ _OBJC_CLASS_$_UARPEndpointPersonalityMobileAsset
+ _createEndpointPersonality
+ _kCFNull
+ _kCFTypeDictionaryKeyCallBacks
+ _kCFTypeDictionaryValueCallBacks
+ _kUARPAssetAvailabilityXPCEventName
+ _malloc_type_calloc
- OBJC_IVAR_$_MobileAssetUpdater._asset
- OBJC_IVAR_$_MobileAssetUpdater._assetType
- OBJC_IVAR_$_MobileAssetUpdater._lock
- OBJC_IVAR_$_MobileAssetUpdater._log
- OBJC_IVAR_$_MobileAssetUpdater._query
- _ASServerURLForAssetType
- _CFPreferencesCopyAppValue
- _MAGetPallasAudience
- _MAPurgeAllExceptGivenIds
- _MAPurgeCatalogs
- _MASetPallasAudienceForType
- _OBJC_CLASS_$_DisplayMobileAssetUpdater
- _OBJC_CLASS_$_MAAsset
- _OBJC_CLASS_$_MAAssetQuery
- _OBJC_CLASS_$_MADownloadOptions
- _OBJC_CLASS_$_MobileAssetUpdater
- _OBJC_CLASS_$_NSCharacterSet
- _OBJC_CLASS_$_NSLock
- _OBJC_CLASS_$_NSPredicate
- _OBJC_CLASS_$_NSProcessInfo
- _OBJC_METACLASS_$_DisplayMobileAssetUpdater
- _OBJC_METACLASS_$_MobileAssetUpdater
- _SUOSUUpdateStatusDownloadingPhase

```
