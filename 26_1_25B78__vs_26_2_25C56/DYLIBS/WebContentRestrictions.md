## WebContentRestrictions

> `/System/Library/PrivateFrameworks/WebContentRestrictions.framework/Versions/A/WebContentRestrictions`

```diff

-39.40.2.0.0
-  __TEXT.__text: 0xfabc
-  __TEXT.__auth_stubs: 0x9f0
-  __TEXT.__objc_methlist: 0x660
+39.60.4.0.0
+  __TEXT.__text: 0xef5c
+  __TEXT.__auth_stubs: 0xa00
+  __TEXT.__objc_methlist: 0x620
   __TEXT.__const: 0x640
-  __TEXT.__cstring: 0x12db
+  __TEXT.__cstring: 0x10eb
   __TEXT.__gcc_except_tab: 0x84
-  __TEXT.__oslogstring: 0x296
+  __TEXT.__oslogstring: 0x2b6
   __TEXT.__swift5_typeref: 0x10c
   __TEXT.__constg_swiftt: 0x220
   __TEXT.__swift5_reflstr: 0x107

   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_proto: 0x34
-  __TEXT.__unwind_info: 0x428
+  __TEXT.__unwind_info: 0x418
   __TEXT.__eh_frame: 0x528
-  __TEXT.__objc_classname: 0xad
-  __TEXT.__objc_methname: 0x1779
-  __TEXT.__objc_methtype: 0x2a8
-  __TEXT.__objc_stubs: 0x1560
-  __DATA_CONST.__got: 0x190
+  __TEXT.__objc_classname: 0xa0
+  __TEXT.__objc_methname: 0x14c2
+  __TEXT.__objc_methtype: 0x24c
+  __TEXT.__objc_stubs: 0x1320
+  __DATA_CONST.__got: 0x178
   __DATA_CONST.__const: 0xe8
-  __DATA_CONST.__objc_classlist: 0x50
+  __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x608
+  __DATA_CONST.__objc_selrefs: 0x588
   __DATA_CONST.__objc_superrefs: 0x20
   __DATA_CONST.__objc_arraydata: 0x78
-  __AUTH_CONST.__auth_got: 0x508
+  __AUTH_CONST.__auth_got: 0x510
   __AUTH_CONST.__auth_ptr: 0x168
   __AUTH_CONST.__const: 0x550
-  __AUTH_CONST.__cfstring: 0x13e0
-  __AUTH_CONST.__objc_const: 0xb20
+  __AUTH_CONST.__cfstring: 0x1020
+  __AUTH_CONST.__objc_const: 0xac0
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x60
-  __AUTH.__objc_data: 0x310
+  __AUTH.__objc_data: 0x2c0
   __AUTH.__data: 0x168
-  __DATA.__objc_ivar: 0x5c
+  __DATA.__objc_ivar: 0x60
   __DATA.__data: 0x138
   __DATA.__bss: 0x690
   __DATA_DIRTY.__objc_data: 0x50

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/FamilyControls.framework/Versions/A/FamilyControls
   - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
-  - /System/Library/PrivateFrameworks/SystemAdministration.framework/Versions/A/SystemAdministration
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftCore.dylib

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: D6B3C5E2-9212-3884-8237-BB49A099C321
-  Functions: 336
-  Symbols:   1065
+  UUID: 8376C32B-759D-37FD-928A-99992B9DE008
+  Functions: 332
+  Symbols:   1038
   CStrings:  0
 
Symbols:
+ +[WCRBrowserEngineClient _appleAllowList:]
+ +[WCRBrowserEngineClient _blockPageForURL:inLanguage:withAllowButton:]
+ +[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]
+ -[WCRBrowserEngineClient appleAllowList]
+ -[WCRBrowserEngineClient setAppleAllowList:]
+ GCC_except_table37
+ OBJC_IVAR_$_WCRBrowserEngineClient._appleAllowList
+ __195+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.56
+ __195+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.57
+ __195+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.58
+ __195+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.59
+ __195+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.60
+ __195+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.61
+ ___195+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke
+ ___195+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke_2
+ ___195+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke_3
+ _objc_msgSend$_appleAllowList:
+ _objc_msgSend$_blockPageForURL:inLanguage:withAllowButton:
+ _objc_msgSend$_evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:appleAllowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:
+ _objc_msgSend$_lp_simplifiedDisplayString
+ _objc_opt_respondsToSelector
- +[WCRBlockPage _allowedWebSitesHTML:]
- +[WCRBlockPage _css:]
- +[WCRBlockPage _fileContentWithName:inLanguage:extension:]
- +[WCRBlockPage _javascript:]
- +[WCRBlockPage _xssSafeStringFromString:]
- +[WCRBlockPage blockPageForUser:inLanguage:withUserVisibleURLString:withFormPostToURLString:withFormRestrictedPageURLString:withFormRestrictedPageTitle:withAllowedWebsites:isAllowedWebsitesOnlyBlock:isNetworkAccount:allowsOverrides:]
- +[WCRBlockPage createBlockPageFromTemplate:inLanguage:withUserVisibleURLString:isAllowedWebsitesOnlyBlock:withAllowedWebsites:withFormPostToURLString:withFormRestrictedPageURLString:withFormRestrictedPageTitle:]
- +[WCRBrowserEngineClient _blockPageForURL:forUser:inLanguage:isAllowedWebsitesOnlyBlock:withAllowedWebsites:withAllowButton:]
- +[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]
- -[WCRAppleAllowList contains:]
- GCC_except_table35
- _OBJC_CLASS_$_ADMUser
- _OBJC_CLASS_$_NSMutableString
- _OBJC_CLASS_$_WCRBlockPage
- _OBJC_METACLASS_$_WCRBlockPage
- __180+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.56
- __180+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.57
- __180+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.58
- __180+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.59
- __180+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke.60
- __OBJC_$_CLASS_METHODS_WCRBlockPage
- __OBJC_CLASS_RO_$_WCRBlockPage
- __OBJC_METACLASS_RO_$_WCRBlockPage
- ___180+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke
- ___180+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke_2
- ___180+[WCRBrowserEngineClient _evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:]_block_invoke_3
- _objc_msgSend$_allowedWebSitesHTML:
- _objc_msgSend$_allowedWebsitesOnly:
- _objc_msgSend$_blockPageForURL:forUser:inLanguage:isAllowedWebsitesOnlyBlock:withAllowedWebsites:withAllowButton:
- _objc_msgSend$_css:
- _objc_msgSend$_evaluateURL:inMode:usingBloomFilter:userSettings:language:allowList:denyList:allowedWebsitesOnlyList:macOSExemptURLList:withCompletion:onCompletionQueue:
- _objc_msgSend$_fileContentWithName:inLanguage:extension:
- _objc_msgSend$_javascript:
- _objc_msgSend$_xssSafeStringFromString:
- _objc_msgSend$appendFormat:
- _objc_msgSend$appendString:
- _objc_msgSend$base64StringFromString:
- _objc_msgSend$blockPageForUser:inLanguage:withUserVisibleURLString:withFormPostToURLString:withFormRestrictedPageURLString:withFormRestrictedPageTitle:withAllowedWebsites:isAllowedWebsitesOnlyBlock:isNetworkAccount:allowsOverrides:
- _objc_msgSend$containsObject:
- _objc_msgSend$createBlockPageFromTemplate:inLanguage:withUserVisibleURLString:isAllowedWebsitesOnlyBlock:withAllowedWebsites:withFormPostToURLString:withFormRestrictedPageURLString:withFormRestrictedPageTitle:
- _objc_msgSend$currentUser
- _objc_msgSend$hasMobileHomeDirectory
- _objc_msgSend$isExternalAccount
- _objc_msgSend$length
- _objc_msgSend$string
- _objc_msgSend$stringByReplacingOccurrencesOfString:withString:options:range:
- _objc_msgSend$stringWithString:
- _objc_msgSend$substringToIndex:

```
