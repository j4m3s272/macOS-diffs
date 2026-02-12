## NetworkServiceProxy

> `/System/Library/PrivateFrameworks/NetworkServiceProxy.framework/Versions/A/NetworkServiceProxy`

```diff

-906.0.1.0.0
-  __TEXT.__text: 0x552f4
-  __TEXT.__auth_stubs: 0xc70
-  __TEXT.__objc_methlist: 0x4aac
+921.40.2.0.1
+  __TEXT.__text: 0x58238
+  __TEXT.__auth_stubs: 0xbf0
+  __TEXT.__objc_methlist: 0x4c34
   __TEXT.__const: 0x368
   __TEXT.__gcc_except_tab: 0xe0
-  __TEXT.__cstring: 0x5197
-  __TEXT.__oslogstring: 0x2d76
-  __TEXT.__unwind_info: 0xe48
-  __TEXT.__objc_classname: 0x606
-  __TEXT.__objc_methname: 0x95ad
-  __TEXT.__objc_methtype: 0x12d7
-  __TEXT.__objc_stubs: 0x5120
-  __DATA_CONST.__got: 0x3e0
-  __DATA_CONST.__const: 0x5e0
+  __TEXT.__cstring: 0x5617
+  __TEXT.__oslogstring: 0x3108
+  __TEXT.__unwind_info: 0xe68
+  __TEXT.__objc_classname: 0x607
+  __TEXT.__objc_methname: 0x9ac9
+  __TEXT.__objc_methtype: 0x1391
+  __TEXT.__objc_stubs: 0x53c0
+  __DATA_CONST.__got: 0x3f0
+  __DATA_CONST.__const: 0x600
   __DATA_CONST.__objc_classlist: 0x198
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x22b0
+  __DATA_CONST.__objc_selrefs: 0x23c0
   __DATA_CONST.__objc_superrefs: 0x178
   __DATA_CONST.__objc_arraydata: 0x48
-  __AUTH_CONST.__auth_got: 0x650
+  __AUTH_CONST.__auth_got: 0x610
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x870
-  __AUTH_CONST.__cfstring: 0x4a00
-  __AUTH_CONST.__objc_const: 0x65c8
+  __AUTH_CONST.__const: 0x8d0
+  __AUTH_CONST.__cfstring: 0x4ac0
+  __AUTH_CONST.__objc_const: 0x6798
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0xe88
-  __DATA.__objc_ivar: 0x2c8
+  __DATA.__objc_ivar: 0x2e0
   __DATA.__data: 0x268
   __DATA.__common: 0x1
   __DATA.__bss: 0x10
-  __DATA_DIRTY.__objc_ivar: 0x234
+  __DATA_DIRTY.__objc_ivar: 0x240
   __DATA_DIRTY.__objc_data: 0x168
   __DATA_DIRTY.__bss: 0xa8
   __DATA_DIRTY.__common: 0x20

   - /usr/lib/libboringssl.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E152F743-9063-3FF7-9227-B79DA4BEF682
-  Functions: 1692
-  Symbols:   3372
+  UUID: A47C66A2-A3EB-3741-A973-544C4FCB7932
+  Functions: 1725
+  Symbols:   3430
   CStrings:  0
 
Symbols:
+ +[PrivacyProxyClient bootstrapDNSAgentUUID]
+ +[PrivacyProxyClient dnsAgentUUID]
+ +[PrivacyProxyClient getProxiedContentMapEnabledForIdentifier:queue:completionHandler:]
+ +[PrivacyProxyClient multiHopFallbackProxyAgentUUID]
+ +[PrivacyProxyClient multiHopProxyAgentUUID]
+ +[PrivacyProxyClient singleHopFallbackProxyAgentUUID]
+ +[PrivacyProxyClient singleHopProxyAgentUUID]
+ -[NSPConfiguration ignorePlatformBinary]
+ -[NSPConfiguration setIgnorePlatformBinary:]
+ -[NSPPrivacyProxyProxyInfo hasProxyIndex]
+ -[NSPPrivacyProxyProxyInfo proxyIndex]
+ -[NSPPrivacyProxyProxyInfo setHasProxyIndex:]
+ -[NSPPrivacyProxyProxyInfo setProxyIndex:]
+ -[NSPPrivacyProxyTokenKey hasMetadataSize]
+ -[NSPPrivacyProxyTokenKey hasTokenType]
+ -[NSPPrivacyProxyTokenKey metadataSize]
+ -[NSPPrivacyProxyTokenKey setHasMetadataSize:]
+ -[NSPPrivacyProxyTokenKey setHasTokenType:]
+ -[NSPPrivacyProxyTokenKey setMetadataSize:]
+ -[NSPPrivacyProxyTokenKey setTokenType:]
+ -[NSPPrivacyProxyTokenKey tokenType]
+ -[NSPPrivateAccessTokenChallenge challengeDataForTokenType:issuerName:redemptionContext:originInfo:credentialContext:]
+ -[NSPPrivateAccessTokenChallenge credentialContext]
+ -[NSPPrivateAccessTokenChallenge initARCChallengeWithIssuerName:redemptionContext:originNames:credentialContext:]
+ -[NSPPrivateAccessTokenChallenge initWithType:issuerName:redemptionContext:originNames:credentialContext:]
+ -[NSPPrivateAccessTokenChallenge redemptionContext]
+ -[NSPPrivateAccessTokenFetcher fetchTokenAndAuxiliaryAuthenticationWithQueue:completionHandler:]
+ -[NSPPrivateAccessTokenFetcher initWithChallenge:tokenKey:auxiliaryAuthenticationChallenge:auxiliaryAuthenticationKey:auxiliaryAuthenticationLabel:]
+ -[NSPPrivateAccessTokenFetcher metadataSize]
+ -[NSPPrivateAccessTokenFetcher setMetadataSize:]
+ -[NSPPrivateAccessTokenRequest initWithChallenge:tokenKey:tokenKeyID:originNameKey:selectedOrigin:blindedMessage:]
+ -[NSPPrivateAccessTokenResponse initWithChallenge:nonce:tokenKey:keyID:authenticator:]
+ -[NSPServerClient fetchPrivateAccessTokenAndAuxAuthWithFetcher:allowRetry:completionHandler:]
+ -[NSPServerClient getAgentUUIDForType:]
+ OBJC_IVAR_$_NSPConfiguration._ignorePlatformBinary
+ OBJC_IVAR_$_NSPPrivateAccessTokenChallenge._credentialContext
+ OBJC_IVAR_$_NSPPrivateAccessTokenChallenge._redemptionContext
+ OBJC_IVAR_$_NSPPrivateAccessTokenFetcher._auxiliaryAuthenticationChallengeData
+ OBJC_IVAR_$_NSPPrivateAccessTokenFetcher._auxiliaryAuthenticationKey
+ OBJC_IVAR_$_NSPPrivateAccessTokenFetcher._auxiliaryAuthenticationLabel
+ OBJC_IVAR_$_NSPPrivateAccessTokenFetcher._metadataSize
+ _OBJC_CLASS_$_ARCAwaitingActivation
+ _OBJC_CLASS_$_ATHMAwaitingActivation
+ _OBJC_CLASS_$_PBRequest
+ _OBJC_METACLASS_$_PBRequest
+ __70-[NSPPrivateAccessTokenFetcher fetchTokenWithQueue:completionHandler:]_block_invoke.171
+ __74-[NSPPrivateAccessTokenFetcher fetchTokenPairWithQueue:completionHandler:]_block_invoke.173
+ __80-[NSPPrivateAccessTokenFetcher fetchLinkedTokenPairWithQueue:completionHandler:]_block_invoke.177
+ __80-[NSPPrivateAccessTokenFetcher handleTokenResponse:withQueue:completionHandler:]_block_invoke.217
+ __83-[NSPPrivateAccessTokenFetcher checkRemainingCostQuotaWithQueue:completionHandler:]_block_invoke.218
+ __87-[NSPPrivateAccessTokenFetcher generateTokenRequestForKey:withQueue:completionHandler:]_block_invoke.198
+ __87-[NSPPrivateAccessTokenFetcher generateTokenRequestForKey:withQueue:completionHandler:]_block_invoke.202
+ __96-[NSPPrivateAccessTokenFetcher fetchTokenAndAuxiliaryAuthenticationWithQueue:completionHandler:]_block_invoke.178
+ ___87+[PrivacyProxyClient getProxiedContentMapEnabledForIdentifier:queue:completionHandler:]_block_invoke
+ ___87+[PrivacyProxyClient getProxiedContentMapEnabledForIdentifier:queue:completionHandler:]_block_invoke_2
+ ___93-[NSPServerClient fetchPrivateAccessTokenAndAuxAuthWithFetcher:allowRetry:completionHandler:]_block_invoke
+ ___96-[NSPPrivateAccessTokenFetcher fetchTokenAndAuxiliaryAuthenticationWithQueue:completionHandler:]_block_invoke
+ ___block_descriptor_48_e8_32s40bs_e39_v32?0"NSData"8"NSData"16"NSError"24l
+ ___block_descriptor_56_e8_32s40s48bs_e38_v24?0"PrivacyProxyInfo"8"NSError"16l
+ _objc_msgSend$activateWithResponseData:error:
+ _objc_msgSend$arrayWithObjects:count:
+ _objc_msgSend$credentialContext
+ _objc_msgSend$fetchPrivateAccessTokenAndAuxAuthWithFetcher:allowRetry:completionHandler:
+ _objc_msgSend$getAgentUUIDForType:
+ _objc_msgSend$getCredentialDataError:
+ _objc_msgSend$getPrivacyProxyInfoWithCompletionHandler:
+ _objc_msgSend$ignorePlatformBinary
+ _objc_msgSend$initWithKeyCommitmentsData:nbuckets:deploymentID:error:
+ _objc_msgSend$initWithRequestContext:serverPublicKey:error:
+ _objc_msgSend$keyId
+ _objc_msgSend$metadataSize
+ _objc_msgSend$presentationData
+ _objc_msgSend$redemptionContext
+ _objc_msgSend$requestData
+ _objc_msgSend$setIgnorePlatformBinary:
+ _objc_msgSend$setMetadataSize:
+ _objc_msgSend$setTokenType:
+ _objc_msgSend$subdataWithRange:
+ _objc_msgSend$tokenContent
+ _objc_msgSend$verifyAndGetKeyIDFromKeyCommitmentsData:numBuckets:deploymentID:
+ _xpc_dictionary_get_uuid
- -[NSPPrivateAccessTokenChallenge challengeDataForTokenType:issuerName:redemptionNonce:originInfo:]
- -[NSPPrivateAccessTokenChallenge initWithType:issuerName:redemptionNonce:originNames:]
- -[NSPPrivateAccessTokenRequest initWithChallenge:tokenKey:originNameKey:selectedOrigin:blindedMessage:]
- OBJC_IVAR_$_NSPPrivateAccessTokenChallenge._redemptionNonce
- __70-[NSPPrivateAccessTokenFetcher fetchTokenWithQueue:completionHandler:]_block_invoke.164
- __74-[NSPPrivateAccessTokenFetcher fetchTokenPairWithQueue:completionHandler:]_block_invoke.166
- __80-[NSPPrivateAccessTokenFetcher fetchLinkedTokenPairWithQueue:completionHandler:]_block_invoke.170
- __80-[NSPPrivateAccessTokenFetcher handleTokenResponse:withQueue:completionHandler:]_block_invoke.202
- __80-[NSPPrivateAccessTokenFetcher handleTokenResponse:withQueue:completionHandler:]_block_invoke.204
- __80-[NSPPrivateAccessTokenFetcher handleTokenResponse:withQueue:completionHandler:]_block_invoke.208
- __83-[NSPPrivateAccessTokenFetcher checkRemainingCostQuotaWithQueue:completionHandler:]_block_invoke.209
- __87-[NSPPrivateAccessTokenFetcher generateTokenRequestForKey:withQueue:completionHandler:]_block_invoke.183
- __87-[NSPPrivateAccessTokenFetcher generateTokenRequestForKey:withQueue:completionHandler:]_block_invoke.187
- __87-[NSPPrivateAccessTokenFetcher generateTokenRequestForKey:withQueue:completionHandler:]_block_invoke.191
- _ccaes_gcm_decrypt_mode
- _ccgcm_one_shot
- _cchkdf_expand
- _cchkdf_extract
- _cchpke_initiator_export
- _cchpke_params_sizeof_aead_key
- _cchpke_params_sizeof_aead_nonce
- _cchpke_params_sizeof_kdf_hash
- _ccsha256_di

```
