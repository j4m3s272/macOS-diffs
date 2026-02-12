## AppStoreComponents

> `/System/iOSSupport/System/Library/PrivateFrameworks/AppStoreComponents.framework/Versions/A/AppStoreComponents`

```diff

-8.0.36.0.0
-  __TEXT.__text: 0x675a4
+8.1.8.0.0
+  __TEXT.__text: 0x67c6c
   __TEXT.__auth_stubs: 0x1590
-  __TEXT.__objc_methlist: 0x63ec
-  __TEXT.__const: 0x17b4
+  __TEXT.__objc_methlist: 0x6414
+  __TEXT.__const: 0x1854
+  __TEXT.__cstring: 0x34d2
+  __TEXT.__oslogstring: 0x2d95
   __TEXT.__gcc_except_tab: 0x7c8
-  __TEXT.__cstring: 0x3442
   __TEXT.__dlopen_cstrs: 0x108
-  __TEXT.__oslogstring: 0x2d95
   __TEXT.__constg_swiftt: 0x634
   __TEXT.__swift5_typeref: 0x3b8
-  __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__swift5_reflstr: 0x9f0
   __TEXT.__swift5_fieldmd: 0x928
+  __TEXT.__swift5_builtin: 0x3c
+  __TEXT.__swift5_reflstr: 0x9e0
   __TEXT.__swift5_assocty: 0x1c8
   __TEXT.__swift5_proto: 0xe8
   __TEXT.__swift5_types: 0x94
-  __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_capture: 0x1d0
-  __TEXT.__unwind_info: 0x1d70
+  __TEXT.__swift5_protos: 0xc
+  __TEXT.__unwind_info: 0x1d78
   __TEXT.__objc_classname: 0xcd9
-  __TEXT.__objc_methname: 0xd46e
-  __TEXT.__objc_methtype: 0x1e34
-  __TEXT.__objc_stubs: 0x9840
+  __TEXT.__objc_methname: 0xd50e
+  __TEXT.__objc_methtype: 0x1e37
+  __TEXT.__objc_stubs: 0x9860
   __DATA_CONST.__got: 0x6d8
   __DATA_CONST.__const: 0x15f8
   __DATA_CONST.__objc_classlist: 0x390
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2de8
+  __DATA_CONST.__objc_selrefs: 0x2df8
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x338
   __DATA_CONST.__objc_arraydata: 0x60
   __AUTH_CONST.__auth_got: 0xad8
-  __AUTH_CONST.__auth_ptr: 0x368
+  __AUTH_CONST.__auth_ptr: 0x358
   __AUTH_CONST.__const: 0x1988
-  __AUTH_CONST.__cfstring: 0x4380
-  __AUTH_CONST.__objc_const: 0xbb30
+  __AUTH_CONST.__cfstring: 0x43e0
+  __AUTH_CONST.__objc_const: 0xbb90
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH.__objc_data: 0x1f0
   __AUTH.__data: 0xc0
-  __DATA.__objc_ivar: 0x634
-  __DATA.__data: 0x11a0
+  __DATA.__objc_ivar: 0x63c
+  __DATA.__data: 0x11f8
   __DATA.__bss: 0x1690
   __DATA.__common: 0x28
   __DATA_DIRTY.__objc_data: 0x20f0
-  __DATA_DIRTY.__data: 0x5d8
+  __DATA_DIRTY.__data: 0x580
   __DATA_DIRTY.__bss: 0x900
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 94F7AA2B-D05F-340E-9F0D-6089CDB3E11E
-  Functions: 2856
-  Symbols:   6118
+  UUID: 8FD1A0F4-5916-35C9-B73C-5302D25841FF
+  Functions: 2859
+  Symbols:   6124
   CStrings:  0
 
Symbols:
+ -[ASCLockupBatchRequest _initWithIDs:kind:context:clientID:enableAppDistribution:mediaQueryParams:platformOverride:countryCodeOverride:]
+ -[ASCLockupBatchRequest countryCodeOverride]
+ -[ASCLockupPresenter showLoadingState]
+ -[ASCLockupRequest _lockupRequestWithCountryCodeOverride:]
+ -[ASCLockupRequest countryCodeOverride]
+ -[ASCLockupRequest(AppDistributionInstall) lockupRequestWithCountryCodeOverride:]
+ GCC_except_table22
+ OBJC_IVAR_$_ASCLockupBatchRequest._countryCodeOverride
+ OBJC_IVAR_$_ASCLockupRequest._countryCodeOverride
+ __OBJC_$_INSTANCE_METHODS_ASCLockup(Ad|BundleID|BuyParams|DeveloperName|DisplayContext|ExtendedAttributes|Genre|Media|MiniProductPage|ProductVariants|SafariExtension|ShortName|ASCSignpostTags|SingleSignOn|ASCDeprecated)
+ ___block_descriptor_73_e8_32s40s48s56s64s_e38_v32?0"ASCPair"8"NSMutableSet"16^B24ls32l8s40l8s48l8s56l8s64l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$_initWithIDs:kind:context:clientID:enableAppDistribution:mediaQueryParams:platformOverride:countryCodeOverride:
+ _objc_msgSend$_lockupRequestWithCountryCodeOverride:
+ _objc_msgSend$countryCodeOverride
+ _objc_msgSend$showLoadingState
- -[ASCLockupBatchRequest _initWithIDs:kind:context:clientID:enableAppDistribution:mediaQueryParams:platformOverride:]
- -[ASCLockupPresenter clearContent]
- -[ASCLockupPresenter showPlaceholderContent]
- GCC_except_table20
- __OBJC_$_INSTANCE_METHODS_ASCLockup(ASCDeprecated|Ad|BundleID|BuyParams|DeveloperName|DisplayContext|ExtendedAttributes|Genre|Media|MiniProductPage|ProductVariants|SafariExtension|ShortName|ASCSignpostTags|SingleSignOn)
- ___block_descriptor_65_e8_32s40s48s56s_e38_v32?0"ASCPair"8"NSMutableSet"16^B24ls32l8s40l8s48l8s56l8
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- _objc_msgSend$_initWithIDs:kind:context:clientID:enableAppDistribution:mediaQueryParams:platformOverride:
- _objc_msgSend$clearContent
- _objc_msgSend$showPlaceholderContent

```
