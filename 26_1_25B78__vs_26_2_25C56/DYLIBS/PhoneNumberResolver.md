## PhoneNumberResolver

> `/System/Library/PrivateFrameworks/PhoneNumberResolver.framework/Versions/A/PhoneNumberResolver`

```diff

-39.20.9.7.3
-  __TEXT.__text: 0x79b8
-  __TEXT.__auth_stubs: 0x350
-  __TEXT.__objc_methlist: 0x380
+40.22.10.16.1
+  __TEXT.__text: 0x70b4
+  __TEXT.__auth_stubs: 0x340
+  __TEXT.__objc_methlist: 0x370
   __TEXT.__const: 0xb0
-  __TEXT.__gcc_except_tab: 0x198
-  __TEXT.__cstring: 0x396
-  __TEXT.__oslogstring: 0x820
+  __TEXT.__gcc_except_tab: 0x130
+  __TEXT.__cstring: 0x3c6
+  __TEXT.__oslogstring: 0x767
   __TEXT.__unwind_info: 0x1f0
   __TEXT.__objc_classname: 0xa1
-  __TEXT.__objc_methname: 0xed4
+  __TEXT.__objc_methname: 0xeb1
   __TEXT.__objc_methtype: 0x222
   __TEXT.__objc_stubs: 0xfc0
-  __DATA_CONST.__got: 0xf8
+  __DATA_CONST.__got: 0xf0
   __DATA_CONST.__const: 0x60
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x460
   __DATA_CONST.__objc_superrefs: 0x28
-  __DATA_CONST.__objc_arraydata: 0xc8
-  __AUTH_CONST.__auth_got: 0x1b8
+  __DATA_CONST.__objc_arraydata: 0xb8
+  __AUTH_CONST.__auth_got: 0x1b0
   __AUTH_CONST.__const: 0x370
-  __AUTH_CONST.__cfstring: 0x8c0
+  __AUTH_CONST.__cfstring: 0x8e0
   __AUTH_CONST.__objc_const: 0x638
   __AUTH_CONST.__objc_arrayobj: 0x48
-  __AUTH_CONST.__objc_dictobj: 0x140
+  __AUTH_CONST.__objc_dictobj: 0x118
   __AUTH_CONST.__objc_intobj: 0x18
   __DATA.__objc_ivar: 0x40
   __DATA.__data: 0x8

   - /System/Library/PrivateFrameworks/PhoneNumbers.framework/Versions/A/PhoneNumbers
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: B7139166-55B2-3779-803E-780CE55215CF
-  Functions: 137
-  Symbols:   452
+  UUID: 8EBB5FA8-12F6-374E-9BE9-19C31D7EE4A3
+  Functions: 130
+  Symbols:   442
   CStrings:  0
 
Symbols:
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:]
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.1
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.2
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.3
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.4
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.5
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.6
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.7
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.8
+ -[PNRResourceManager _bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.9
+ -[PNRResourceManager lookupAssetSliceForPhoneNumber:logId:withResult:]
+ -[PNRResourceManager lookupISOCountryCodeFromNumber:logId:withResult:]
+ -[PNRResourceManager lookupStringForPhoneNumber:inSlice:countryCodeOfDevice:logId:withResult:]
+ -[PNRResourceManager openAssetSliceFileUsingLogId:withResult:]
+ -[PNRResourceManager openIntlFileUsingLogId:withResult:]
+ -[PNRResourceManager openPNRFilesForSlice:logId:withResult:]
+ -[PNRStringsFileReaderResult aggregateStringWhileInCountry:forLanguage:]
+ -[PNRStringsFileReaderResult shouldOrderCityFirstForLanguage:]
+ OBJC_IVAR_$_PNRResourceManager._maCache
+ __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.73
+ __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.77
+ __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.77.cold.1
+ __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.81
+ __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.81.cold.1
+ ___60-[PNRResourceManager openPNRFilesForSlice:logId:withResult:]_block_invoke
+ ___70-[PNRResourceManager lookupAssetSliceForPhoneNumber:logId:withResult:]_block_invoke
+ ___70-[PNRResourceManager lookupISOCountryCodeFromNumber:logId:withResult:]_block_invoke
+ ___94-[PNRResourceManager lookupStringForPhoneNumber:inSlice:countryCodeOfDevice:logId:withResult:]_block_invoke
+ ___block_descriptor_64_e8_32s40bs48r56r_e30_v24?0"NSString"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s56bs64r_e43_v32?0"NSString"8"NSString"16"NSError"24l
+ ___block_descriptor_88_e8_32s40s48s56s64s72bs80r_e33_v32?0"NSString"8q16"NSError"24l
+ ___block_descriptor_88_e8_32s40s48s56s64s72bs80r_e43_v32?0"NSString"8"NSString"16"NSError"24l
+ ___copy_helper_block_e8_32s40b48r56r
+ ___copy_helper_block_e8_32s40s48s56b64r
+ ___copy_helper_block_e8_32s40s48s56s64s72b80r
+ ___destroy_helper_block_e8_32s40s48r56r
+ ___destroy_helper_block_e8_32s40s48s56s64r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80r
+ _objc_msgSend$_bestStringForInCountryPhoneNumber:slice:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:
+ _objc_msgSend$aggregateStringWhileInCountry:forLanguage:
+ _objc_msgSend$characterDirectionForLanguage:
+ _objc_msgSend$groupingSeparator
+ _objc_msgSend$languageCode
+ _objc_msgSend$lookupAssetSliceForPhoneNumber:logId:withResult:
+ _objc_msgSend$lookupISOCountryCodeFromNumber:logId:withResult:
+ _objc_msgSend$lookupStringForPhoneNumber:inSlice:countryCodeOfDevice:logId:withResult:
+ _objc_msgSend$openAssetSliceFileUsingLogId:withResult:
+ _objc_msgSend$openIntlFileUsingLogId:withResult:
+ _objc_msgSend$openPNRFilesForSlice:logId:withResult:
+ _objc_msgSend$shouldOrderCityFirstForLanguage:
+ _objc_msgSend$substringWithRange:
- +[PNRUtils _countryCodeFromInternationalCode:result:]
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:]
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.1
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.2
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.3
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.4
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.5
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.6
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.7
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.8
- -[PNRResourceManager _bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:].cold.9
- -[PNRResourceManager lookupCCForPhoneNumber:logId:withResult:]
- -[PNRResourceManager lookupISOCountryCodeFromNANPNumber:logId:withResult:]
- -[PNRResourceManager lookupStringForPhoneNumber:inCC:countryCodeOfDevice:logId:withResult:]
- -[PNRResourceManager openCountryCodeFileUsingLogId:withResult:]
- -[PNRResourceManager openNANPFileUsingLogId:withResult:]
- -[PNRResourceManager openPNRFilesForPrefix:logId:withResult:]
- -[PNRStringsFileReaderResult aggregateStringWhileInCountry:forLanguage:ccOfNumber:]
- -[PNRStringsFileReaderResult shouldOrderCityFirstForLanguage:phoneNumberInCC:]
- GCC_except_table36
- OBJC_IVAR_$_PNRResourceManager._maURLCache
- _NSUnderlyingErrorKey
- __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.76
- __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.76.cold.1
- __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.80
- __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.80.cold.1
- __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.82
- __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.82.cold.1
- __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.83
- __87-[PNRPhoneNumberResolver resolveFullyQualifiedPhoneNumber:inCountry:logId:resultBlock:]_block_invoke.83.cold.1
- __PNCopyCountryCodeForInternationalCode
- ___61-[PNRResourceManager openPNRFilesForPrefix:logId:withResult:]_block_invoke
- ___62-[PNRResourceManager lookupCCForPhoneNumber:logId:withResult:]_block_invoke
- ___74-[PNRResourceManager lookupISOCountryCodeFromNANPNumber:logId:withResult:]_block_invoke
- ___91-[PNRResourceManager lookupStringForPhoneNumber:inCC:countryCodeOfDevice:logId:withResult:]_block_invoke
- ___block_descriptor_104_e8_32s40s48s56s64r72r80r88r96r_e30_v24?0"NSString"8"NSError"16l
- ___block_descriptor_104_e8_32s40s48s56s64s72r80r88r96r_e33_v32?0"NSString"8q16"NSError"24l
- ___block_descriptor_64_e8_32s40r48r56r_e30_v24?0"NSString"8"NSError"16l
- ___block_descriptor_72_e8_32s40s48r56r64r_e30_v24?0"NSString"8"NSError"16l
- ___copy_helper_block_e8_32s40r48r56r
- ___copy_helper_block_e8_32s40s48r56r64r
- ___copy_helper_block_e8_32s40s48s56s64r72r80r88r96r
- ___copy_helper_block_e8_32s40s48s56s64s72r80r88r96r
- ___destroy_helper_block_e8_32s40r48r56r
- ___destroy_helper_block_e8_32s40s48r56r64r
- ___destroy_helper_block_e8_32s40s48s56s64r72r80r88r96r
- ___destroy_helper_block_e8_32s40s48s56s64s72r80r88r96r
- _objc_msgSend$_bestStringForInCountryPhoneNumber:phoneNumberCC:countryOfDevice:countryTrieData:countryStrings:logId:resultBlock:
- _objc_msgSend$_countryCodeFromInternationalCode:result:
- _objc_msgSend$aggregateStringWhileInCountry:forLanguage:ccOfNumber:
- _objc_msgSend$code
- _objc_msgSend$domain
- _objc_msgSend$initWithDomain:code:userInfo:
- _objc_msgSend$lookupCCForPhoneNumber:logId:withResult:
- _objc_msgSend$lookupISOCountryCodeFromNANPNumber:logId:withResult:
- _objc_msgSend$lookupStringForPhoneNumber:inCC:countryCodeOfDevice:logId:withResult:
- _objc_msgSend$openCountryCodeFileUsingLogId:withResult:
- _objc_msgSend$openNANPFileUsingLogId:withResult:
- _objc_msgSend$openPNRFilesForPrefix:logId:withResult:
- _objc_msgSend$shouldOrderCityFirstForLanguage:phoneNumberInCC:

```
