## AppleAccount

> `/System/Library/PrivateFrameworks/AppleAccount.framework/Versions/A/AppleAccount`

```diff

-1037.250.2.0.0
-  __TEXT.__text: 0x1f6df4
+1037.325.3.0.0
+  __TEXT.__text: 0x1f72d4
   __TEXT.__auth_stubs: 0x1030
-  __TEXT.__objc_methlist: 0xac54
+  __TEXT.__objc_methlist: 0xacac
   __TEXT.__const: 0x3b338
   __TEXT.__gcc_except_tab: 0x2358
-  __TEXT.__oslogstring: 0xf4db
-  __TEXT.__cstring: 0xe77b
+  __TEXT.__oslogstring: 0xf51b
+  __TEXT.__cstring: 0xe8eb
   __TEXT.__dlopen_cstrs: 0x2d3
   __TEXT.__constg_swiftt: 0x2d8
   __TEXT.__swift5_typeref: 0x2ed

   __TEXT.__swift5_capture: 0x90
   __TEXT.__swift_as_entry: 0x14
   __TEXT.__swift_as_ret: 0x14
-  __TEXT.__unwind_info: 0x2f80
+  __TEXT.__unwind_info: 0x2f98
   __TEXT.__eh_frame: 0x470
   __TEXT.__objc_classname: 0x1f5c
-  __TEXT.__objc_methname: 0x15577
+  __TEXT.__objc_methname: 0x15721
   __TEXT.__objc_methtype: 0x3011
-  __TEXT.__objc_stubs: 0xbc00
+  __TEXT.__objc_stubs: 0xbcc0
   __DATA_CONST.__got: 0xc90
-  __DATA_CONST.__const: 0x21b0
+  __DATA_CONST.__const: 0x21f0
   __DATA_CONST.__objc_classlist: 0x7f0
   __DATA_CONST.__objc_catlist: 0x98
   __DATA_CONST.__objc_protolist: 0x1d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4d00
+  __DATA_CONST.__objc_selrefs: 0x4d48
   __DATA_CONST.__objc_protorefs: 0x78
   __DATA_CONST.__objc_superrefs: 0x570
   __DATA_CONST.__objc_arraydata: 0xe0
   __AUTH_CONST.__auth_got: 0x828
   __AUTH_CONST.__auth_ptr: 0x250
   __AUTH_CONST.__const: 0xbfc0
-  __AUTH_CONST.__cfstring: 0xc740
+  __AUTH_CONST.__cfstring: 0xc8a0
   __AUTH_CONST.__objc_const: 0x23250
   __AUTH_CONST.__objc_intobj: 0x120
   __AUTH_CONST.__objc_dictobj: 0x28

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: CFC6ADB3-48FD-396F-A1A5-1E9753B96C90
-  Functions: 4949
-  Symbols:   11358
+  UUID: C88943E2-7CE8-392D-9DE0-35CDFBE5A9B2
+  Functions: 4956
+  Symbols:   11380
   CStrings:  0
 
Symbols:
+ -[AARequest performRequestWithSession:withFlowID:withHandler:]
+ -[AARequest performSignedRequestWithFlowID:completionHandler:]
+ -[AAURLSession _enqueueRequest:withFlowID:completion:]
+ -[AAURLSession _enqueueRequest:withFlowID:completion:].cold.1
+ -[AAURLSession _enqueueRequest:withFlowID:completion:].cold.2
+ -[AAURLSession dataTaskWithRequest:withFlowID:completion:]
+ -[AAURLSession dataTaskWithRequest:withFlowID:completion:].cold.1
+ -[AAURLSession dataTaskWithRequest:withFlowID:completion:].cold.2
+ -[AAURLSessionContext _additionalAbsintheHeadersForData:withFlowID:completion:]
+ -[AAURLSessionContext _additionalHeadersForRequest:withFlowID:completion:]
+ -[AAURLSessionContext _additionalHeadersForRequest:withFlowID:completion:].cold.1
+ -[AAURLSessionContext _sendEventForAddAbsintheHeaderWithFlowID:absintheError:]
+ -[AAiCloudLoginAccountRequester loginWithAccount:withFlowID:forDelegates:completion:]
+ -[ACAccountStore(AppleAccount) aa_loginAndUpdateiCloudAccount:flowID:delegateParams:withCompletion:]
+ -[ACAccountStore(AppleAccount) aa_loginAndUpdateiCloudAccount:flowID:delegateParams:withCompletion:].cold.1
+ -[ACAccountStore(AppleAccount) aa_loginAndUpdateiCloudAccount:flowID:delegateParams:withCompletion:].cold.2
+ GCC_except_table116
+ __100-[ACAccountStore(AppleAccount) aa_loginAndUpdateiCloudAccount:flowID:delegateParams:withCompletion:]_block_invoke.cold.1
+ __62-[AARequest performRequestWithSession:withFlowID:withHandler:]_block_invoke.80
+ __62-[AARequest performRequestWithSession:withFlowID:withHandler:]_block_invoke.cold.1
+ __62-[AARequest performRequestWithSession:withFlowID:withHandler:]_block_invoke.cold.2
+ __74-[AAURLSessionContext _additionalHeadersForRequest:withFlowID:completion:]_block_invoke.48
+ __74-[AAURLSessionContext _additionalHeadersForRequest:withFlowID:completion:]_block_invoke.cold.1
+ ___100-[ACAccountStore(AppleAccount) aa_loginAndUpdateiCloudAccount:flowID:delegateParams:withCompletion:]_block_invoke
+ ___54-[AAURLSession _enqueueRequest:withFlowID:completion:]_block_invoke
+ ___62-[AARequest performRequestWithSession:withFlowID:withHandler:]_block_invoke
+ ___74-[AAURLSessionContext _additionalHeadersForRequest:withFlowID:completion:]_block_invoke
+ ___74-[AAURLSessionContext _additionalHeadersForRequest:withFlowID:completion:]_block_invoke_2
+ ___74-[AAURLSessionContext _additionalHeadersForRequest:withFlowID:completion:]_block_invoke_3
+ ___79-[AAURLSessionContext _additionalAbsintheHeadersForData:withFlowID:completion:]_block_invoke
+ ___85-[AAiCloudLoginAccountRequester loginWithAccount:withFlowID:forDelegates:completion:]_block_invoke
+ ___block_descriptor_56_e8_32s40s48bs_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e40_v24?0"AAURLConfiguration"8"NSError"16l
+ __block_literal_global.180
+ __block_literal_global.187
+ __block_literal_global.249
+ _kAAAnalyticsEventPCSKeysUpload
+ _kAAAnalyticsEventSignInAddAbsintheHeader
+ _kAAAnalyticsPdpEligibility
+ _kAAAnalyticsPdpHealth
+ _kAAAnalyticsPdpPasswordVersionDoesMatch
+ _kAAAnalyticsPdpPrimaryRecordHealth
+ _kAAAnalyticsPdpRecoveryRecordHealth
+ _kAAAnalyticsPdpRemainingPrimaryRecordAttempts
+ _kAAAnalyticsPdpRemainingRecoveryRecordAttempts
+ _objc_msgSend$_additionalAbsintheHeadersForData:withFlowID:completion:
+ _objc_msgSend$_additionalHeadersForRequest:withFlowID:completion:
+ _objc_msgSend$_enqueueRequest:withFlowID:completion:
+ _objc_msgSend$_sendEventForAddAbsintheHeaderWithFlowID:absintheError:
+ _objc_msgSend$aa_loginAndUpdateiCloudAccount:flowID:delegateParams:withCompletion:
+ _objc_msgSend$dataTaskWithRequest:withFlowID:completion:
+ _objc_msgSend$initWithEventName:eventCategory:initData:altDSID:
+ _objc_msgSend$loginWithAccount:withFlowID:forDelegates:completion:
+ _objc_msgSend$performRequestWithSession:withFlowID:withHandler:
+ _objc_msgSend$performSignedRequestWithFlowID:completionHandler:
+ _objc_msgSend$setTaskDescription:
+ _objc_msgSend$taskDescription
- -[AAURLSession _enqueueRequest:completion:].cold.1
- -[AAURLSession _enqueueRequest:completion:].cold.2
- -[AAURLSession dataTaskWithRequest:completion:].cold.1
- -[AAURLSession dataTaskWithRequest:completion:].cold.2
- -[AAURLSessionContext _additionalAbsintheHeadersForData:completion:]
- -[AAURLSessionContext _additionalHeadersForRequest:completion:]
- -[AAURLSessionContext _additionalHeadersForRequest:completion:].cold.1
- -[ACAccountStore(AppleAccount) aa_loginAndUpdateiCloudAccount:delegateParams:withCompletion:].cold.1
- -[ACAccountStore(AppleAccount) aa_loginAndUpdateiCloudAccount:delegateParams:withCompletion:].cold.2
- __51-[AARequest performRequestWithSession:withHandler:]_block_invoke.80
- __51-[AARequest performRequestWithSession:withHandler:]_block_invoke.cold.1
- __51-[AARequest performRequestWithSession:withHandler:]_block_invoke.cold.2
- __63-[AAURLSessionContext _additionalHeadersForRequest:completion:]_block_invoke.42
- __63-[AAURLSessionContext _additionalHeadersForRequest:completion:]_block_invoke.cold.1
- __93-[ACAccountStore(AppleAccount) aa_loginAndUpdateiCloudAccount:delegateParams:withCompletion:]_block_invoke.cold.1
- ___43-[AAURLSession _enqueueRequest:completion:]_block_invoke
- ___51-[AARequest performRequestWithSession:withHandler:]_block_invoke
- ___63-[AAURLSessionContext _additionalHeadersForRequest:completion:]_block_invoke
- ___63-[AAURLSessionContext _additionalHeadersForRequest:completion:]_block_invoke_2
- ___63-[AAURLSessionContext _additionalHeadersForRequest:completion:]_block_invoke_3
- ___68-[AAURLSessionContext _additionalAbsintheHeadersForData:completion:]_block_invoke
- ___74-[AAiCloudLoginAccountRequester loginWithAccount:forDelegates:completion:]_block_invoke
- ___93-[ACAccountStore(AppleAccount) aa_loginAndUpdateiCloudAccount:delegateParams:withCompletion:]_block_invoke
- ___block_descriptor_40_e8_32bs_e28_v24?0"NSData"8"NSError"16l
- ___block_descriptor_64_e8_32s40s48s56bs_e40_v24?0"AAURLConfiguration"8"NSError"16l
- __block_literal_global.171
- __block_literal_global.178
- __block_literal_global.246
- _objc_msgSend$_additionalAbsintheHeadersForData:completion:
- _objc_msgSend$_additionalHeadersForRequest:completion:
- _objc_msgSend$_enqueueRequest:completion:
- _objc_msgSend$initWithEventName:eventCategory:initData:
- _objc_msgSend$loginWithAccount:forDelegates:completion:
- _objc_msgSend$performSignedRequestWithHandler:

```
