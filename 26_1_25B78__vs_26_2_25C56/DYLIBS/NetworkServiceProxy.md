## NetworkServiceProxy

> `/System/Library/PrivateFrameworks/NetworkServiceProxy.framework/Versions/A/NetworkServiceProxy`

```diff

-921.40.2.0.1
-  __TEXT.__text: 0x58238
+921.60.4.0.1
+  __TEXT.__text: 0x585e8
   __TEXT.__auth_stubs: 0xbf0
-  __TEXT.__objc_methlist: 0x4c34
+  __TEXT.__objc_methlist: 0x4c64
   __TEXT.__const: 0x368
   __TEXT.__gcc_except_tab: 0xe0
-  __TEXT.__cstring: 0x5617
+  __TEXT.__cstring: 0x5645
   __TEXT.__oslogstring: 0x3108
-  __TEXT.__unwind_info: 0xe68
+  __TEXT.__unwind_info: 0xe70
   __TEXT.__objc_classname: 0x607
-  __TEXT.__objc_methname: 0x9ac9
-  __TEXT.__objc_methtype: 0x1391
-  __TEXT.__objc_stubs: 0x53c0
-  __DATA_CONST.__got: 0x3f0
+  __TEXT.__objc_methname: 0x9b33
+  __TEXT.__objc_methtype: 0x13eb
+  __TEXT.__objc_stubs: 0x53e0
+  __DATA_CONST.__got: 0x3f8
   __DATA_CONST.__const: 0x600
   __DATA_CONST.__objc_classlist: 0x198
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x23c0
+  __DATA_CONST.__objc_selrefs: 0x23e0
   __DATA_CONST.__objc_superrefs: 0x178
   __DATA_CONST.__objc_arraydata: 0x48
   __AUTH_CONST.__auth_got: 0x610
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x8d0
-  __AUTH_CONST.__cfstring: 0x4ac0
-  __AUTH_CONST.__objc_const: 0x6798
+  __AUTH_CONST.__cfstring: 0x4ae0
+  __AUTH_CONST.__objc_const: 0x67d8
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28

   __DATA.__data: 0x268
   __DATA.__common: 0x1
   __DATA.__bss: 0x10
-  __DATA_DIRTY.__objc_ivar: 0x240
+  __DATA_DIRTY.__objc_ivar: 0x244
   __DATA_DIRTY.__objc_data: 0x168
   __DATA_DIRTY.__bss: 0xa8
   __DATA_DIRTY.__common: 0x20

   - /usr/lib/libboringssl.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A47C66A2-A3EB-3741-A973-544C4FCB7932
-  Functions: 1725
-  Symbols:   3430
+  UUID: EE9D378E-EC69-3579-A6BE-AB346361ECFD
+  Functions: 1730
+  Symbols:   3436
   CStrings:  0
 
Symbols:
+ -[NSPPrivacyProxyProxiedContentMap allowFailover]
+ -[NSPPrivacyProxyProxiedContentMap hasAllowFailover]
+ -[NSPPrivacyProxyProxiedContentMap setAllowFailover:]
+ -[NSPPrivacyProxyProxiedContentMap setHasAllowFailover:]
+ __80-[NSPPrivateAccessTokenFetcher handleTokenResponse:withQueue:completionHandler:]_block_invoke.218
+ __83-[NSPPrivateAccessTokenFetcher checkRemainingCostQuotaWithQueue:completionHandler:]_block_invoke.219
+ __87-[NSPPrivateAccessTokenFetcher generateTokenRequestForKey:withQueue:completionHandler:]_block_invoke.197
+ __87-[NSPPrivateAccessTokenFetcher generateTokenRequestForKey:withQueue:completionHandler:]_block_invoke.201
+ ___block_descriptor_56_e8_32s40s48bs_e31_v28?0"NSData"8I16"NSError"20l
+ _kSecUseDataProtectionKeychain
+ _objc_msgSend$setAllowFailover:
- __80-[NSPPrivateAccessTokenFetcher handleTokenResponse:withQueue:completionHandler:]_block_invoke.217
- __83-[NSPPrivateAccessTokenFetcher checkRemainingCostQuotaWithQueue:completionHandler:]_block_invoke.218
- __87-[NSPPrivateAccessTokenFetcher generateTokenRequestForKey:withQueue:completionHandler:]_block_invoke.198
- __87-[NSPPrivateAccessTokenFetcher generateTokenRequestForKey:withQueue:completionHandler:]_block_invoke.202
- ___block_descriptor_56_e8_32s40s48bs_e28_v24?0"NSData"8"NSError"16l

```
