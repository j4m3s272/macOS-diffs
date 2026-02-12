## AppStoreComponentsDaemonKit

> `/System/Library/PrivateFrameworks/AppStoreComponentsDaemonKit.framework/Versions/A/AppStoreComponentsDaemonKit`

```diff

-8.0.36.0.0
-  __TEXT.__text: 0xdfd08
-  __TEXT.__auth_stubs: 0x35c0
-  __TEXT.__objc_methlist: 0x41c8
-  __TEXT.__const: 0x56c0
-  __TEXT.__cstring: 0x87cc
+8.1.8.0.0
+  __TEXT.__text: 0xe5374
+  __TEXT.__auth_stubs: 0x3640
+  __TEXT.__objc_methlist: 0x4220
+  __TEXT.__const: 0x6300
+  __TEXT.__cstring: 0x88ec
   __TEXT.__oslogstring: 0x1ab4
   __TEXT.__gcc_except_tab: 0x2c
-  __TEXT.__constg_swiftt: 0x1814
-  __TEXT.__swift5_typeref: 0x2ed7
+  __TEXT.__constg_swiftt: 0x1890
+  __TEXT.__swift5_typeref: 0x2efd
   __TEXT.__swift5_builtin: 0x1cc
-  __TEXT.__swift5_reflstr: 0x1056
-  __TEXT.__swift5_fieldmd: 0x1518
+  __TEXT.__swift5_reflstr: 0x10d6
+  __TEXT.__swift5_fieldmd: 0x1574
   __TEXT.__swift5_assocty: 0x668
   __TEXT.__swift5_proto: 0x3dc
-  __TEXT.__swift5_types: 0x204
-  __TEXT.__swift_as_entry: 0x16c
-  __TEXT.__swift_as_ret: 0x1b4
-  __TEXT.__swift5_capture: 0x149c
-  __TEXT.__swift5_protos: 0x38
+  __TEXT.__swift5_types: 0x20c
+  __TEXT.__swift5_capture: 0x14dc
+  __TEXT.__swift_as_entry: 0x17c
+  __TEXT.__swift_as_ret: 0x1bc
   __TEXT.__swift5_mpenum: 0x24
-  __TEXT.__unwind_info: 0x31b8
-  __TEXT.__eh_frame: 0x628c
-  __TEXT.__objc_classname: 0x745
-  __TEXT.__objc_methname: 0x6ed8
-  __TEXT.__objc_methtype: 0x11a3
-  __TEXT.__objc_stubs: 0x34c0
+  __TEXT.__swift5_protos: 0x38
+  __TEXT.__unwind_info: 0x3220
+  __TEXT.__eh_frame: 0x6454
+  __TEXT.__objc_classname: 0x75c
+  __TEXT.__objc_methname: 0x704c
+  __TEXT.__objc_methtype: 0x11bd
+  __TEXT.__objc_stubs: 0x3540
   __DATA_CONST.__got: 0xc48
   __DATA_CONST.__const: 0x548
   __DATA_CONST.__objc_classlist: 0x2f8
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x198
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1b78
+  __DATA_CONST.__objc_selrefs: 0x1bb0
   __DATA_CONST.__objc_protorefs: 0x128
   __DATA_CONST.__objc_superrefs: 0x1c8
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x1af0
-  __AUTH_CONST.__auth_ptr: 0xd28
-  __AUTH_CONST.__const: 0x4fa0
-  __AUTH_CONST.__cfstring: 0x32c0
-  __AUTH_CONST.__objc_const: 0x94a0
+  __AUTH_CONST.__auth_got: 0x1b30
+  __AUTH_CONST.__auth_ptr: 0xd50
+  __AUTH_CONST.__const: 0x5158
+  __AUTH_CONST.__cfstring: 0x3420
+  __AUTH_CONST.__objc_const: 0x9568
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x1528
+  __AUTH.__objc_data: 0x14d8
   __AUTH.__data: 0x2c8
-  __DATA.__objc_ivar: 0x34c
-  __DATA.__data: 0x16f0
+  __DATA.__objc_ivar: 0x354
+  __DATA.__data: 0x1cd8
   __DATA.__bss: 0x4d80
-  __DATA.__common: 0x80
-  __DATA_DIRTY.__objc_data: 0x1128
-  __DATA_DIRTY.__data: 0x2048
+  __DATA.__common: 0x68
+  __DATA_DIRTY.__objc_data: 0x1178
+  __DATA_DIRTY.__data: 0x1c08
   __DATA_DIRTY.__bss: 0x15e0
-  __DATA_DIRTY.__common: 0xe0
+  __DATA_DIRTY.__common: 0xf8
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppIntents.framework/Versions/A/AppIntents
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 4FC0D94B-C522-3984-8D99-E8533F2CBB37
-  Functions: 3968
-  Symbols:   4308
+  UUID: 9E80FC0E-8DEC-3419-8E8D-43F5BA5A5122
+  Functions: 4006
+  Symbols:   4330
   CStrings:  0
 
Symbols:
+ +[ASCLockupRequest(AppDistributionInstall) _requestWithID:kind:context:appVersionId:distributorId:]
+ -[ASCLockupBatchRequest _initWithIDs:kind:context:clientID:enableAppDistribution:mediaQueryParams:platformOverride:countryCodeOverride:]
+ -[ASCLockupBatchRequest countryCodeOverride]
+ -[ASCLockupRequest _lockupRequestWithCountryCodeOverride:]
+ -[ASCLockupRequest countryCodeOverride]
+ -[ASCLockupRequest(AppDistributionInstall) _initWithID:kind:context:appVersionId:distributorId:]
+ -[ASCLockupRequest(AppDistributionInstall) lockupRequestWithAppVersionId:distributorId:]
+ -[ASCLockupRequest(AppDistributionInstall) lockupRequestWithCountryCodeOverride:]
+ OBJC_IVAR_$_ASCLockupBatchRequest._countryCodeOverride
+ OBJC_IVAR_$_ASCLockupRequest._countryCodeOverride
+ __IVARS__TtC27AppStoreComponentsDaemonKit18LazyAsyncExpensive
+ __OBJC_$_CLASS_METHODS_ASCLockupRequest(AppDistribution|AppDistributionInstall|ForOverlaysOnly|MediaClientID|PlatformOverride)
+ __OBJC_$_INSTANCE_METHODS_ASCLockup(Ad|BundleID|BuyParams|DeveloperName|DisplayContext|ExtendedAttributes|Genre|Media|MiniProductPage|ProductVariants|SafariExtension|ShortName|ASCSignpostTags|SingleSignOn|ASCDeprecated)
+ __OBJC_$_INSTANCE_METHODS_ASCLockupRequest(AppDistribution|AppDistributionInstall|ForOverlaysOnly|MediaClientID|PlatformOverride)
+ ___block_descriptor_73_e8_32s40s48s56s64s_e38_v32?0"ASCPair"8"NSMutableSet"16^B24l
+ ___copy_helper_block_e8_32s40s48s56s64s
+ ___destroy_helper_block_e8_32s40s48s56s64s
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$_initWithID:kind:context:appVersionId:distributorId:
+ _objc_msgSend$_initWithIDs:kind:context:clientID:enableAppDistribution:mediaQueryParams:platformOverride:countryCodeOverride:
+ _objc_msgSend$_lockupRequestWithCountryCodeOverride:
+ _objc_msgSend$countryCodeOverride
+ _objc_msgSend$lockupRequestWithAppVersionId:distributorId:
+ _symbolic ShySo8NSNumberCGSgIeAgHr_
+ _symbolic _____ 27AppStoreComponentsDaemonKit18LazyAsyncExpensiveC
+ _symbolic _____ 27AppStoreComponentsDaemonKit39ASDContingentPricingSubscriptionManagerC5State33_D9E03E4480FEA50667E941DD5B832D35LLV
+ _symbolic _____ 8AppState6AdamIDV
+ _symbolic _____Sg 10Foundation13URLComponentsV
+ _symbolic _____Sg 8AppState6AdamIDV
+ _symbolic _____y_____G 2os21OSAllocatedUnfairLockV 27AppStoreComponentsDaemonKit39ASDContingentPricingSubscriptionManagerC5State33_D9E03E4480FEA50667E941DD5B832D35LLV
+ _symbolic _____y__________G s13ManagedBufferCsRi__rlE 27AppStoreComponentsDaemonKit39ASDContingentPricingSubscriptionManagerC5State33_D9E03E4480FEA50667E941DD5B832D35LLV So16os_unfair_lock_sV
+ _type_layout_string 27AppStoreComponentsDaemonKit39ASDContingentPricingSubscriptionManagerC5State33_D9E03E4480FEA50667E941DD5B832D35LLV
+ block_copy_helper.11
+ block_descriptor.13
+ block_destroy_helper.12
- -[ASCLockupBatchRequest _initWithIDs:kind:context:clientID:enableAppDistribution:mediaQueryParams:platformOverride:]
- __OBJC_$_CLASS_METHODS_ASCLockupRequest(AppDistribution|ForOverlaysOnly|MediaClientID|PlatformOverride)
- __OBJC_$_INSTANCE_METHODS_ASCLockup(ASCDeprecated|Ad|BundleID|BuyParams|DeveloperName|DisplayContext|ExtendedAttributes|Genre|Media|MiniProductPage|ProductVariants|SafariExtension|ShortName|ASCSignpostTags|SingleSignOn)
- __OBJC_$_INSTANCE_METHODS_ASCLockupRequest(AppDistribution|ForOverlaysOnly|MediaClientID|PlatformOverride)
- ___block_descriptor_65_e8_32s40s48s56s_e38_v32?0"ASCPair"8"NSMutableSet"16^B24l
- ___copy_helper_block_e8_32s40s48s56s
- ___destroy_helper_block_e8_32s40s48s56s
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- _objc_msgSend$_initWithIDs:kind:context:clientID:enableAppDistribution:mediaQueryParams:platformOverride:
- _symbolic _____yShySo8NSNumberCGG 2os21OSAllocatedUnfairLockV
- _symbolic _____yShySo8NSNumberCG_____G s13ManagedBufferCsRi__rlE So16os_unfair_lock_sV
- block_copy_helper.18
- block_copy_helper.9
- block_descriptor.11
- block_descriptor.20
- block_destroy_helper.10
- block_destroy_helper.19

```
