## AppStoreComponentsDaemonKit

> `/System/Library/PrivateFrameworks/AppStoreComponentsDaemonKit.framework/Versions/A/AppStoreComponentsDaemonKit`

```diff

-8.3.1.0.0
-  __TEXT.__text: 0xe6534
-  __TEXT.__auth_stubs: 0x3660
-  __TEXT.__objc_methlist: 0x4368
-  __TEXT.__const: 0x63b0
-  __TEXT.__cstring: 0x89cc
-  __TEXT.__oslogstring: 0x1b2d
+8.4.15.0.0
+  __TEXT.__text: 0xeb6c8
+  __TEXT.__auth_stubs: 0x3640
+  __TEXT.__objc_methlist: 0x4340
+  __TEXT.__const: 0x63f0
+  __TEXT.__cstring: 0x619c
+  __TEXT.__oslogstring: 0x1afc
   __TEXT.__gcc_except_tab: 0x2c
   __TEXT.__constg_swiftt: 0x1890
-  __TEXT.__swift5_typeref: 0x2efd
+  __TEXT.__swift5_typeref: 0x2edf
   __TEXT.__swift5_fieldmd: 0x1574
   __TEXT.__swift5_builtin: 0x1cc
   __TEXT.__swift5_reflstr: 0x10d6

   __TEXT.__swift5_capture: 0x14dc
   __TEXT.__swift5_proto: 0x3e0
   __TEXT.__swift5_types: 0x20c
-  __TEXT.__swift_as_entry: 0x17c
-  __TEXT.__swift_as_ret: 0x1bc
+  __TEXT.__swift_as_entry: 0x180
+  __TEXT.__swift_as_ret: 0x1c0
   __TEXT.__swift5_mpenum: 0x24
   __TEXT.__swift5_protos: 0x38
-  __TEXT.__unwind_info: 0x3268
-  __TEXT.__eh_frame: 0x64cc
-  __TEXT.__objc_classname: 0x78d
-  __TEXT.__objc_methname: 0x726b
-  __TEXT.__objc_methtype: 0x11ef
-  __TEXT.__objc_stubs: 0x35e0
+  __TEXT.__unwind_info: 0x3220
+  __TEXT.__eh_frame: 0x6544
+  __TEXT.__objc_classname: 0x1646
+  __TEXT.__objc_methname: 0x8355
+  __TEXT.__objc_methtype: 0x1d8c
+  __TEXT.__objc_stubs: 0x4ea0
   __DATA_CONST.__got: 0xc50
-  __DATA_CONST.__const: 0x558
-  __DATA_CONST.__objc_classlist: 0x300
+  __DATA_CONST.__const: 0x578
+  __DATA_CONST.__objc_classlist: 0x2f8
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x198
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1c28
+  __DATA_CONST.__objc_selrefs: 0x1c58
   __DATA_CONST.__objc_protorefs: 0x128
-  __DATA_CONST.__objc_superrefs: 0x1d0
+  __DATA_CONST.__objc_superrefs: 0x1c8
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x1b40
+  __AUTH_CONST.__auth_got: 0x1b30
   __AUTH_CONST.__auth_ptr: 0xd58
   __AUTH_CONST.__const: 0x5168
-  __AUTH_CONST.__cfstring: 0x3520
-  __AUTH_CONST.__objc_const: 0x9748
+  __AUTH_CONST.__cfstring: 0x35c0
+  __AUTH_CONST.__objc_const: 0x9750
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x1528
+  __AUTH.__objc_data: 0xad0
   __AUTH.__data: 0x2c8
-  __DATA.__objc_ivar: 0x360
-  __DATA.__data: 0x1ce8
+  __DATA.__objc_ivar: 0x370
+  __DATA.__data: 0x1650
   __DATA.__bss: 0x4d80
   __DATA.__common: 0x68
-  __DATA_DIRTY.__objc_data: 0x1178
-  __DATA_DIRTY.__data: 0x1c08
+  __DATA_DIRTY.__objc_data: 0x1b80
+  __DATA_DIRTY.__data: 0x2138
   __DATA_DIRTY.__bss: 0x15e0
   __DATA_DIRTY.__common: 0xf8
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftAccelerate.dylib
-  - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 92532CBE-FFF1-3095-AAD3-8A737215EA91
-  Functions: 4034
-  Symbols:   4377
+  UUID: 651039B9-4605-330F-BE12-A5A247AEB010
+  Functions: 4038
+  Symbols:   4579
   CStrings:  0
 
Symbols:
+ +[ASCEligibility isFreeform:]
+ +[ASCIconTextOfferMetadata supportsSecureCoding]
+ +[ASCOfferMetadata offerMetadataWithTitle:subtitle:imageName:]
+ +[ASCOfferMetadata resumeMetadata:]
+ -[ASCAppOffer initWithID:titles:subtitles:flags:ageRating:metrics:baseBuyParams:metricsBuyParams:metricsOverlay:additionalHeaders:preflightPackageURL:bundleID:itemName:vendorName:capabilities:]
+ -[ASCAppOffer metricsOverlay]
+ -[ASCIconTextOfferMetadata .cxx_destruct]
+ -[ASCIconTextOfferMetadata animationName]
+ -[ASCIconTextOfferMetadata baseImageName]
+ -[ASCIconTextOfferMetadata description]
+ -[ASCIconTextOfferMetadata encodeWithCoder:]
+ -[ASCIconTextOfferMetadata hash]
+ -[ASCIconTextOfferMetadata imageNameForSize:]
+ -[ASCIconTextOfferMetadata initWithCoder:]
+ -[ASCIconTextOfferMetadata initWithCoder:].cold.1
+ -[ASCIconTextOfferMetadata initWithCoder:].cold.2
+ -[ASCIconTextOfferMetadata initWithTitle:subtitle:imageName:animationName:]
+ -[ASCIconTextOfferMetadata isEqual:]
+ -[ASCIconTextOfferMetadata isIconOnly]
+ -[ASCIconTextOfferMetadata isTextAndIcon]
+ -[ASCIconTextOfferMetadata isTextOnly]
+ -[ASCIconTextOfferMetadata subtitle]
+ -[ASCIconTextOfferMetadata title]
+ -[ASCOfferMetadata isIconOnly]
+ -[ASCOfferMetadata isTextAndIcon]
+ -[ASCOfferMetadata isTextOnly]
+ OBJC_IVAR_$_ASCAppOffer._metricsOverlay
+ OBJC_IVAR_$_ASCIconTextOfferMetadata._animationName
+ OBJC_IVAR_$_ASCIconTextOfferMetadata._baseImageName
+ OBJC_IVAR_$_ASCIconTextOfferMetadata._subtitle
+ OBJC_IVAR_$_ASCIconTextOfferMetadata._title
+ OBJC_IVAR_$_ASCOfferMetadata._icon
+ OBJC_IVAR_$_ASCOfferMetadata._iconAndText
+ OBJC_IVAR_$_ASCOfferMetadata._text
+ _ASCLockupContextSpringboard
+ _OBJC_CLASS_$_ASCIconTextOfferMetadata
+ _OBJC_METACLASS_$_ASCIconTextOfferMetadata
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ __OBJC_$_CLASS_METHODS_ASCIconTextOfferMetadata
+ __OBJC_$_INSTANCE_METHODS_ASCIconTextOfferMetadata
+ __OBJC_$_INSTANCE_VARIABLES_ASCIconTextOfferMetadata
+ __OBJC_$_INSTANCE_VARIABLES_ASCOfferMetadata
+ __OBJC_$_PROP_LIST_ASCIconTextOfferMetadata
+ __OBJC_CLASS_RO_$_ASCIconTextOfferMetadata
+ __OBJC_METACLASS_RO_$_ASCIconTextOfferMetadata
+ _objc_msgSend$_setQueue:
+ _objc_msgSend$actionWithTitle:
+ _objc_msgSend$actionWithTitle:identifier:
+ _objc_msgSend$adamId
+ _objc_msgSend$addButtonAction:
+ _objc_msgSend$addSubsystem:category:
+ _objc_msgSend$additionalQueryParams
+ _objc_msgSend$ams_DSID
+ _objc_msgSend$ams_accountID
+ _objc_msgSend$ams_configurationWithProcessInfo:bag:
+ _objc_msgSend$ams_cookiesForURL:
+ _objc_msgSend$ams_firstName
+ _objc_msgSend$ams_isManagedAppleID
+ _objc_msgSend$ams_lastName
+ _objc_msgSend$ams_setDSID:
+ _objc_msgSend$ams_setFirstName:
+ _objc_msgSend$ams_setLastName:
+ _objc_msgSend$ams_setManagedAppleID:
+ _objc_msgSend$ams_sharedAccountStoreForClient:
+ _objc_msgSend$applicationIsInstalled:
+ _objc_msgSend$asc_frameworkBundle
+ _objc_msgSend$attributes
+ _objc_msgSend$auditToken
+ _objc_msgSend$bagForProfile:profileVersion:processInfo:
+ _objc_msgSend$beginDate
+ _objc_msgSend$bootstrapDidBeginWithTag:
+ _objc_msgSend$bootstrapDidEndWithTag:
+ _objc_msgSend$bundleURL
+ _objc_msgSend$cancellationHandler
+ _objc_msgSend$code
+ _objc_msgSend$currentConnection
+ _objc_msgSend$currentProcess
+ _objc_msgSend$debugPackageURL
+ _objc_msgSend$defaultManager
+ _objc_msgSend$defaultWorkspace
+ _objc_msgSend$description
+ _objc_msgSend$disableShutdownTimer
+ _objc_msgSend$domain
+ _objc_msgSend$doubleValue
+ _objc_msgSend$enableWebInspector
+ _objc_msgSend$expirationDate
+ _objc_msgSend$expiresDate
+ _objc_msgSend$fetchMediaToken
+ _objc_msgSend$generateEventFieldsForKeys:
+ _objc_msgSend$getAllIAPsForActiveAccountWithResultHandler:
+ _objc_msgSend$identifierForKey:
+ _objc_msgSend$identifierStoreWithAccount:bagNamespace:bag:
+ _objc_msgSend$indeterminateProgressMetadata
+ _objc_msgSend$init
+ _objc_msgSend$initWithAccountStore:
+ _objc_msgSend$initWithArtwork:mediaPlatform:
+ _objc_msgSend$initWithBool:
+ _objc_msgSend$initWithClientIdentifier:bag:
+ _objc_msgSend$initWithDeviceCornerRadiusFactor:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithID:titles:subtitles:flags:ageRating:metrics:baseBuyParams:metricsBuyParams:metricsOverlay:additionalHeaders:preflightPackageURL:bundleID:itemName:vendorName:capabilities:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$initWithMachServiceName:
+ _objc_msgSend$initWithName:identifier:
+ _objc_msgSend$initWithRequest:
+ _objc_msgSend$initWithTitle:message:
+ _objc_msgSend$initWithTitle:subtitle:imageName:animationName:
+ _objc_msgSend$initWithType:clientIdentifier:clientVersion:bag:
+ _objc_msgSend$initWithURL:bag:
+ _objc_msgSend$initWithURLTemplate:width:height:decoration:preferredCrop:preferredFormat:
+ _objc_msgSend$initWithUnsignedLongLong:
+ _objc_msgSend$initWithVideoURL:preview:
+ _objc_msgSend$initWithVideos:mediaPlatform:
+ _objc_msgSend$integerValue
+ _objc_msgSend$invalidate
+ _objc_msgSend$invalidateMediaToken
+ _objc_msgSend$isInstalled
+ _objc_msgSend$isLaunchProhibited
+ _objc_msgSend$isOperatingSystemAtLeastVersion:
+ _objc_msgSend$isPausable
+ _objc_msgSend$isPlaceholder
+ _objc_msgSend$itemID
+ _objc_msgSend$jsCallDidBeginWithTag:
+ _objc_msgSend$jsCallDidEndWithTag:
+ _objc_msgSend$jsStackBootstrapDidBeginWithTag:
+ _objc_msgSend$jsStackBootstrapDidEndWithTag:
+ _objc_msgSend$keyWithName:crossDeviceSync:
+ _objc_msgSend$launchApp:withResultHandler:
+ _objc_msgSend$launchCorrelationKeyWithTag:withString:
+ _objc_msgSend$launchMessagesExtensionForApp:withResultHandler:
+ _objc_msgSend$lockupRequestWithCountryCodeOverride:
+ _objc_msgSend$lockupWithSignpostTags:
+ _objc_msgSend$metricsActivityByMergingFields:uniquingFieldsWithBlock:
+ _objc_msgSend$metricsOverlay
+ _objc_msgSend$numberValue
+ _objc_msgSend$offer:didChangeState:withMetadata:flags:
+ _objc_msgSend$offer:didChangeStatusText:
+ _objc_msgSend$offerContextByAddingFlags:
+ _objc_msgSend$offerMetadataWithTitle:subtitle:imageName:
+ _objc_msgSend$openSensitiveURL:
+ _objc_msgSend$operatingSystemVersion
+ _objc_msgSend$path
+ _objc_msgSend$pause
+ _objc_msgSend$perform
+ _objc_msgSend$performAuthentication
+ _objc_msgSend$postNotificationName:object:
+ _objc_msgSend$predicateByAddingTag:
+ _objc_msgSend$preferInternalJS
+ _objc_msgSend$present
+ _objc_msgSend$processLogArchiveWithPath:startDate:endDate:errorOut:
+ _objc_msgSend$progress
+ _objc_msgSend$progressMetadataWithValue:cancellable:
+ _objc_msgSend$promiseWithTimeout:
+ _objc_msgSend$redownloadMetadata
+ _objc_msgSend$redownloadParams
+ _objc_msgSend$refreshIAPsForActiveAccountWithCompletionHandler:
+ _objc_msgSend$requestDidBeginWithTag:
+ _objc_msgSend$requestDidEndWithTag:
+ _objc_msgSend$requiredFieldNames
+ _objc_msgSend$responseDictionary
+ _objc_msgSend$resultWithCompletion:
+ _objc_msgSend$resume
+ _objc_msgSend$resumeMetadata:
+ _objc_msgSend$rootViewModelParseDidBeginWithTag:
+ _objc_msgSend$rootViewModelParseDidEndWithTag:
+ _objc_msgSend$selectedActionIdentifier
+ _objc_msgSend$serverTimeFromDate:
+ _objc_msgSend$setAccount:
+ _objc_msgSend$setAccountMediaType:
+ _objc_msgSend$setAdditionalHeaders:
+ _objc_msgSend$setAdditionalPlatforms:
+ _objc_msgSend$setAdditionalQueryParams:
+ _objc_msgSend$setAnonymous:
+ _objc_msgSend$setAppDistributionCountryCodeOverride:
+ _objc_msgSend$setBeginEventProcessingBlock:
+ _objc_msgSend$setBundleID:
+ _objc_msgSend$setBundleIdentifiers:
+ _objc_msgSend$setBuyParameters:
+ _objc_msgSend$setCalendar:
+ _objc_msgSend$setClientID:
+ _objc_msgSend$setClientInfo:
+ _objc_msgSend$setCreatesJobs:
+ _objc_msgSend$setDateStyle:
+ _objc_msgSend$setDefaultMediaTypeForCurrentProcess:
+ _objc_msgSend$setDelegate:
+ _objc_msgSend$setDeviceRebootProcessingBlock:
+ _objc_msgSend$setDialogObserver:
+ _objc_msgSend$setDoesRelativeDateFormatting:
+ _objc_msgSend$setEmitEventProcessingBlock:
+ _objc_msgSend$setEndEventProcessingBlock:
+ _objc_msgSend$setExportedInterface:
+ _objc_msgSend$setExportedObject:
+ _objc_msgSend$setExtensionsToEnable:
+ _objc_msgSend$setFlushDelayEnabled:
+ _objc_msgSend$setFormatterBehavior:
+ _objc_msgSend$setFormattingContext:
+ _objc_msgSend$setIOSBinaryMacOSCompatible:
+ _objc_msgSend$setIncludeAccountMatchStatus:
+ _objc_msgSend$setInvalidationHandler:
+ _objc_msgSend$setIsActiveITunesAccountRequired:
+ _objc_msgSend$setIsDSIDLess:
+ _objc_msgSend$setIsRedownload:
+ _objc_msgSend$setIsUpdate:
+ _objc_msgSend$setItemID:
+ _objc_msgSend$setItemIdentifiers:
+ _objc_msgSend$setItemName:
+ _objc_msgSend$setJsVersion:
+ _objc_msgSend$setLocale:
+ _objc_msgSend$setLocalizedDateFormatFromTemplate:
+ _objc_msgSend$setMetricsOverlay:
+ _objc_msgSend$setMinimumFractionDigits:
+ _objc_msgSend$setNumberStyle:
+ _objc_msgSend$setOverlaysLoadTimeout:
+ _objc_msgSend$setOverlaysRateLimitRequestsPerSecond:
+ _objc_msgSend$setOverlaysRateLimitTimeWindow:
+ _objc_msgSend$setPaymentViewServiceListener:
+ _objc_msgSend$setPreflightURLString:
+ _objc_msgSend$setStorefrontLocaleID:
+ _objc_msgSend$setSubsystemCategoryFilter:
+ _objc_msgSend$setTimeStyle:
+ _objc_msgSend$setTopic:
+ _objc_msgSend$setUsername:
+ _objc_msgSend$setVendorName:
+ _objc_msgSend$sharedInstance
+ _objc_msgSend$sharedManager
+ _objc_msgSend$shrinkFootprintWhenIdle
+ _objc_msgSend$signpostId
+ _objc_msgSend$stringFromByteCount:countStyle:
+ _objc_msgSend$stringFromDate:
+ _objc_msgSend$stringFromNumber:
+ _objc_msgSend$supportsSecureCoding
+ _objc_msgSend$temporaryDirectory
+ _objc_msgSend$textMetadataWithTitle:subtitle:
+ _objc_msgSend$toDictionary
+ _objc_msgSend$tokenString
+ _objc_msgSend$type
+ _objc_msgSend$unsignedLongLongValue
+ _objc_msgSend$userHasPairedGameController
+ _objc_msgSend$userInfo
+ _objc_msgSend$username
+ _objc_msgSend$valueForEntitlement:
+ _objc_msgSend$valueWithNewObjectInContext:
+ _objc_msgSend$valueWithNullInContext:
+ _objc_msgSend$valueWithObject:inContext:
+ _objc_msgSend$valueWithUndefinedInContext:
+ _objc_msgSend$virtualMachine
+ _symbolic _____Sg s11AnyHashableV
+ block_copy_helper.15
+ block_copy_helper.22
+ block_descriptor.17
+ block_descriptor.24
+ block_destroy_helper.16
+ block_destroy_helper.23
+ objectdestroy.19Tm
+ objectdestroy.32Tm
- +[ASCIconOfferMetadata supportsSecureCoding]
- +[ASCOfferMetadata iconMetadataWithImageName:animationName:]
- +[ASCTextOfferMetadata supportsSecureCoding]
- -[ASCAppOffer initWithID:titles:subtitles:flags:ageRating:metrics:baseBuyParams:metricsBuyParams:additionalHeaders:preflightPackageURL:bundleID:itemName:vendorName:capabilities:]
- -[ASCIconOfferMetadata .cxx_destruct]
- -[ASCIconOfferMetadata animationName]
- -[ASCIconOfferMetadata baseImageName]
- -[ASCIconOfferMetadata description]
- -[ASCIconOfferMetadata encodeWithCoder:]
- -[ASCIconOfferMetadata hash]
- -[ASCIconOfferMetadata imageNameForSize:]
- -[ASCIconOfferMetadata initWithBaseImageName:animationName:]
- -[ASCIconOfferMetadata initWithCoder:]
- -[ASCIconOfferMetadata initWithCoder:].cold.1
- -[ASCIconOfferMetadata initWithCoder:].cold.2
- -[ASCIconOfferMetadata isEqual:]
- -[ASCIconOfferMetadata isIcon]
- -[ASCTextOfferMetadata .cxx_destruct]
- -[ASCTextOfferMetadata description]
- -[ASCTextOfferMetadata encodeWithCoder:]
- -[ASCTextOfferMetadata hash]
- -[ASCTextOfferMetadata initWithCoder:]
- -[ASCTextOfferMetadata initWithCoder:].cold.1
- -[ASCTextOfferMetadata initWithTitle:subtitle:]
- -[ASCTextOfferMetadata isEqual:]
- -[ASCTextOfferMetadata isText]
- -[ASCTextOfferMetadata subtitle]
- -[ASCTextOfferMetadata title]
- OBJC_IVAR_$_ASCIconOfferMetadata._animationName
- OBJC_IVAR_$_ASCIconOfferMetadata._baseImageName
- OBJC_IVAR_$_ASCTextOfferMetadata._subtitle
- OBJC_IVAR_$_ASCTextOfferMetadata._title
- _OBJC_CLASS_$_ASCIconOfferMetadata
- _OBJC_CLASS_$_ASCTextOfferMetadata
- _OBJC_METACLASS_$_ASCIconOfferMetadata
- _OBJC_METACLASS_$_ASCTextOfferMetadata
- __OBJC_$_CLASS_METHODS_ASCIconOfferMetadata
- __OBJC_$_CLASS_METHODS_ASCTextOfferMetadata
- __OBJC_$_INSTANCE_METHODS_ASCIconOfferMetadata
- __OBJC_$_INSTANCE_METHODS_ASCTextOfferMetadata
- __OBJC_$_INSTANCE_VARIABLES_ASCIconOfferMetadata
- __OBJC_$_INSTANCE_VARIABLES_ASCTextOfferMetadata
- __OBJC_$_PROP_LIST_ASCIconOfferMetadata
- __OBJC_$_PROP_LIST_ASCTextOfferMetadata
- __OBJC_CLASS_RO_$_ASCIconOfferMetadata
- __OBJC_CLASS_RO_$_ASCTextOfferMetadata
- __OBJC_METACLASS_RO_$_ASCIconOfferMetadata
- __OBJC_METACLASS_RO_$_ASCTextOfferMetadata
- __swift_FORCE_LOAD_$_swiftCompression
- __swift_FORCE_LOAD_$_swiftCompression_$_AppStoreComponentsDaemonKit
- _objc_msgSend$iconMetadataWithImageName:animationName:
- _objc_msgSend$initWithBaseImageName:animationName:
- _objc_msgSend$initWithID:titles:subtitles:flags:ageRating:metrics:baseBuyParams:metricsBuyParams:additionalHeaders:preflightPackageURL:bundleID:itemName:vendorName:capabilities:
- _objc_msgSend$initWithTitle:subtitle:
- _symbolic Sb8inserted______17memberAfterInsertt 8AppState0A5OfferV5FlagsV
- block_copy_helper.13
- block_descriptor.15
- block_destroy_helper.14
- objectdestroy.18Tm

```
