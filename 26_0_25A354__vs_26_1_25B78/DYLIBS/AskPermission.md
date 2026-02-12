## AskPermission

> `/System/Library/PrivateFrameworks/AskPermission.framework/Versions/A/AskPermission`

```diff

-129.0.25.0.0
-  __TEXT.__text: 0x80c0
+129.1.11.2.1
+  __TEXT.__text: 0xb10c
   __TEXT.__auth_stubs: 0x2a0
-  __TEXT.__objc_methlist: 0xa44
-  __TEXT.__const: 0x72
+  __TEXT.__objc_methlist: 0xe54
+  __TEXT.__const: 0x82
   __TEXT.__gcc_except_tab: 0x390
-  __TEXT.__cstring: 0x61d
-  __TEXT.__oslogstring: 0xa18
-  __TEXT.__unwind_info: 0x2a8
-  __TEXT.__objc_classname: 0x192
-  __TEXT.__objc_methname: 0x1986
-  __TEXT.__objc_methtype: 0x604
-  __TEXT.__objc_stubs: 0x1060
-  __DATA_CONST.__got: 0x108
-  __DATA_CONST.__const: 0x1f8
-  __DATA_CONST.__objc_classlist: 0x68
+  __TEXT.__cstring: 0x825
+  __TEXT.__oslogstring: 0xc2b
+  __TEXT.__unwind_info: 0x2d8
+  __TEXT.__objc_classname: 0x1b5
+  __TEXT.__objc_methname: 0x26cb
+  __TEXT.__objc_methtype: 0x7cb
+  __TEXT.__objc_stubs: 0x16e0
+  __DATA_CONST.__got: 0x128
+  __DATA_CONST.__const: 0x1f0
+  __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x718
+  __DATA_CONST.__objc_selrefs: 0x9b0
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x30
+  __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__objc_arraydata: 0x10
   __AUTH_CONST.__auth_got: 0x160
-  __AUTH_CONST.__const: 0x2e0
-  __AUTH_CONST.__cfstring: 0xb40
-  __AUTH_CONST.__objc_const: 0x1180
+  __AUTH_CONST.__const: 0x340
+  __AUTH_CONST.__cfstring: 0xf40
+  __AUTH_CONST.__objc_const: 0x1868
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x2d0
-  __DATA.__objc_ivar: 0x5c
+  __AUTH.__objc_data: 0x320
+  __DATA.__objc_ivar: 0xd8
   __DATA.__data: 0x300
   __DATA.__bss: 0x60
   __DATA_DIRTY.__objc_data: 0x140

   - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 4A7D1938-8465-345C-AAF9-C775DA09D0A9
-  Functions: 194
-  Symbols:   699
+  UUID: 9D2AC1EE-78E4-32D3-8647-1D38336983D1
+  Functions: 274
+  Symbols:   874
   CStrings:  0
 
Symbols:
+ +[APAskToAgeRestrictionMetadata supportsSecureCoding]
+ +[APRequestHandler addExceptionRequestWithUUID:type:title:message:bundleIdentifier:adamID:distributorID:ageRatingValue:preApprove:postApprove:preDecline:postDecline:responseBundleIdentifier:metadata:withCompletion:]
+ +[APRequestHandler clearExceptionRequestsWithCompletion:]
+ +[APRequestHandler getExceptionRequestWithDistributorIdentifier:completionHandler:]
+ +[APRequestHandler getExceptionRequestWithUniqueIdentifier:completionHandler:]
+ +[APRequestHandler getExceptionRequestsWithBundleIdentifier:completionHandler:]
+ +[APRequestHandler getExceptionRequestsWithCompletion:]
+ +[APRequestHandler localApproveExceptionWithUniqueIdentifier:completionHandler:]
+ +[APRequestHandler updateExceptionRequestWithUniqueIdentifier:action:completionHandler:]
+ -[APAskToAgeRestrictionMetadata .cxx_destruct]
+ -[APAskToAgeRestrictionMetadata accountID]
+ -[APAskToAgeRestrictionMetadata ageRatingString]
+ -[APAskToAgeRestrictionMetadata allowAccountPrompt]
+ -[APAskToAgeRestrictionMetadata appBundleID]
+ -[APAskToAgeRestrictionMetadata appItemID]
+ -[APAskToAgeRestrictionMetadata appName]
+ -[APAskToAgeRestrictionMetadata appShareURL]
+ -[APAskToAgeRestrictionMetadata appVersionID]
+ -[APAskToAgeRestrictionMetadata askerName]
+ -[APAskToAgeRestrictionMetadata authenticationContextData]
+ -[APAskToAgeRestrictionMetadata clientID]
+ -[APAskToAgeRestrictionMetadata compile]
+ -[APAskToAgeRestrictionMetadata copyWithZone:]
+ -[APAskToAgeRestrictionMetadata developerID]
+ -[APAskToAgeRestrictionMetadata developerName]
+ -[APAskToAgeRestrictionMetadata developerSupportURL]
+ -[APAskToAgeRestrictionMetadata distributorBundleID]
+ -[APAskToAgeRestrictionMetadata distributorDomain]
+ -[APAskToAgeRestrictionMetadata distributorID]
+ -[APAskToAgeRestrictionMetadata distributorIconURL]
+ -[APAskToAgeRestrictionMetadata distributorName]
+ -[APAskToAgeRestrictionMetadata distributorType]
+ -[APAskToAgeRestrictionMetadata encodeWithCoder:]
+ -[APAskToAgeRestrictionMetadata initWithCoder:]
+ -[APAskToAgeRestrictionMetadata initWithDictionary:]
+ -[APAskToAgeRestrictionMetadata installTypeRawValue]
+ -[APAskToAgeRestrictionMetadata installVerificationToken]
+ -[APAskToAgeRestrictionMetadata isDistributor]
+ -[APAskToAgeRestrictionMetadata isWebApp]
+ -[APAskToAgeRestrictionMetadata itemIDFromButtonConfiguration]
+ -[APAskToAgeRestrictionMetadata oAuthToken]
+ -[APAskToAgeRestrictionMetadata originallyRequestedVersionID]
+ -[APAskToAgeRestrictionMetadata referrer]
+ -[APAskToAgeRestrictionMetadata requestedAppIconURL]
+ -[APAskToAgeRestrictionMetadata setAccountID:]
+ -[APAskToAgeRestrictionMetadata setAgeRatingString:]
+ -[APAskToAgeRestrictionMetadata setAllowAccountPrompt:]
+ -[APAskToAgeRestrictionMetadata setAppBundleID:]
+ -[APAskToAgeRestrictionMetadata setAppItemID:]
+ -[APAskToAgeRestrictionMetadata setAppName:]
+ -[APAskToAgeRestrictionMetadata setAppShareURL:]
+ -[APAskToAgeRestrictionMetadata setAppVersionID:]
+ -[APAskToAgeRestrictionMetadata setAskerName:]
+ -[APAskToAgeRestrictionMetadata setAuthenticationContextData:]
+ -[APAskToAgeRestrictionMetadata setClientID:]
+ -[APAskToAgeRestrictionMetadata setDeveloperID:]
+ -[APAskToAgeRestrictionMetadata setDeveloperName:]
+ -[APAskToAgeRestrictionMetadata setDeveloperSupportURL:]
+ -[APAskToAgeRestrictionMetadata setDistributorBundleID:]
+ -[APAskToAgeRestrictionMetadata setDistributorDomain:]
+ -[APAskToAgeRestrictionMetadata setDistributorID:]
+ -[APAskToAgeRestrictionMetadata setDistributorIconURL:]
+ -[APAskToAgeRestrictionMetadata setDistributorName:]
+ -[APAskToAgeRestrictionMetadata setDistributorType:]
+ -[APAskToAgeRestrictionMetadata setInstallTypeRawValue:]
+ -[APAskToAgeRestrictionMetadata setInstallVerificationToken:]
+ -[APAskToAgeRestrictionMetadata setIsDistributor:]
+ -[APAskToAgeRestrictionMetadata setIsWebApp:]
+ -[APAskToAgeRestrictionMetadata setItemIDFromButtonConfiguration:]
+ -[APAskToAgeRestrictionMetadata setOAuthToken:]
+ -[APAskToAgeRestrictionMetadata setOriginallyRequestedVersionID:]
+ -[APAskToAgeRestrictionMetadata setReferrer:]
+ -[APAskToAgeRestrictionMetadata setRequestedAppIconURL:]
+ -[APAskToAgeRestrictionMetadata setUrl:]
+ -[APAskToAgeRestrictionMetadata setUserInitiatedOverride:]
+ -[APAskToAgeRestrictionMetadata url]
+ -[APAskToAgeRestrictionMetadata userInitiatedOverride]
+ GCC_except_table23
+ GCC_except_table27
+ GCC_except_table29
+ GCC_except_table34
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._accountID
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._ageRatingString
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._allowAccountPrompt
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._appBundleID
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._appItemID
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._appName
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._appShareURL
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._appVersionID
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._askerName
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._authenticationContextData
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._clientID
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._developerID
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._developerName
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._developerSupportURL
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._distributorBundleID
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._distributorDomain
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._distributorID
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._distributorIconURL
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._distributorName
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._distributorType
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._installTypeRawValue
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._installVerificationToken
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._isDistributor
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._isWebApp
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._itemIDFromButtonConfiguration
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._oAuthToken
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._originallyRequestedVersionID
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._referrer
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._requestedAppIconURL
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._url
+ OBJC_IVAR_$_APAskToAgeRestrictionMetadata._userInitiatedOverride
+ _OBJC_CLASS_$_APAskToAgeRestrictionMetadata
+ _OBJC_CLASS_$_NSData
+ _OBJC_CLASS_$_NSDictionary
+ _OBJC_METACLASS_$_APAskToAgeRestrictionMetadata
+ __44-[APConnectionNotifier _newRemoteConnection]_block_invoke.95
+ __OBJC_$_CLASS_METHODS_APAskToAgeRestrictionMetadata
+ __OBJC_$_CLASS_PROP_LIST_APAskToAgeRestrictionMetadata
+ __OBJC_$_INSTANCE_METHODS_APAskToAgeRestrictionMetadata
+ __OBJC_$_INSTANCE_VARIABLES_APAskToAgeRestrictionMetadata
+ __OBJC_$_PROP_LIST_APAskToAgeRestrictionMetadata
+ __OBJC_CLASS_PROTOCOLS_$_APAskToAgeRestrictionMetadata
+ __OBJC_CLASS_RO_$_APAskToAgeRestrictionMetadata
+ __OBJC_METACLASS_RO_$_APAskToAgeRestrictionMetadata
+ ___215+[APRequestHandler addExceptionRequestWithUUID:type:title:message:bundleIdentifier:adamID:distributorID:ageRatingValue:preApprove:postApprove:preDecline:postDecline:responseBundleIdentifier:metadata:withCompletion:]_block_invoke
+ ___55+[APRequestHandler getExceptionRequestsWithCompletion:]_block_invoke
+ ___57+[APRequestHandler clearExceptionRequestsWithCompletion:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e17_v16?0"NSArray"8l
+ ___block_descriptor_48_e8_32bs_e20_v20?0B8"NSError"12l
+ _objc_msgSend$URLWithString:
+ _objc_msgSend$absoluteString
+ _objc_msgSend$accountID
+ _objc_msgSend$addExceptionRequestWithUUID:type:title:message:bundleIdentifier:adamID:distributorID:ageRatingValue:preApprove:postApprove:preDecline:postDecline:responseBundleIdentifier:metadata:withCompletion:
+ _objc_msgSend$ageRatingString
+ _objc_msgSend$allowAccountPrompt
+ _objc_msgSend$appBundleID
+ _objc_msgSend$appItemID
+ _objc_msgSend$appName
+ _objc_msgSend$appShareURL
+ _objc_msgSend$appVersionID
+ _objc_msgSend$askerName
+ _objc_msgSend$authenticationContextData
+ _objc_msgSend$base64EncodedStringWithOptions:
+ _objc_msgSend$clearExceptionRequestsWithCompletion:
+ _objc_msgSend$clientID
+ _objc_msgSend$decodeBoolForKey:
+ _objc_msgSend$decodeInt64ForKey:
+ _objc_msgSend$decodeObjectOfClass:forKey:
+ _objc_msgSend$developerID
+ _objc_msgSend$developerName
+ _objc_msgSend$developerSupportURL
+ _objc_msgSend$dictionaryWithDictionary:
+ _objc_msgSend$distributorBundleID
+ _objc_msgSend$distributorDomain
+ _objc_msgSend$distributorID
+ _objc_msgSend$distributorIconURL
+ _objc_msgSend$distributorName
+ _objc_msgSend$distributorType
+ _objc_msgSend$encodeBool:forKey:
+ _objc_msgSend$encodeInt64:forKey:
+ _objc_msgSend$encodeObject:forKey:
+ _objc_msgSend$getExceptionRequestWithDistributorIdentifier:completionHandler:
+ _objc_msgSend$getExceptionRequestWithUniqueIdentifier:completionHandler:
+ _objc_msgSend$getExceptionRequestsWithBundleIdentifier:completionHandler:
+ _objc_msgSend$getExceptionRequestsWithCompletion:
+ _objc_msgSend$initWithBase64EncodedString:options:
+ _objc_msgSend$installTypeRawValue
+ _objc_msgSend$installVerificationToken
+ _objc_msgSend$isDistributor
+ _objc_msgSend$isWebApp
+ _objc_msgSend$itemIDFromButtonConfiguration
+ _objc_msgSend$localApproveExceptionWithUniqueIdentifier:completionHandler:
+ _objc_msgSend$numberWithUnsignedLongLong:
+ _objc_msgSend$oAuthToken
+ _objc_msgSend$originallyRequestedVersionID
+ _objc_msgSend$referrer
+ _objc_msgSend$requestedAppIconURL
+ _objc_msgSend$unsignedLongLongValue
+ _objc_msgSend$updateExceptionRequestWithUniqueIdentifier:action:completionHandler:
+ _objc_msgSend$url
+ _objc_msgSend$userInitiatedOverride
- GCC_except_table12
- GCC_except_table16
- GCC_except_table18
- GCC_except_table21
- __44-[APConnectionNotifier _newRemoteConnection]_block_invoke.81
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_AskPermission

```
