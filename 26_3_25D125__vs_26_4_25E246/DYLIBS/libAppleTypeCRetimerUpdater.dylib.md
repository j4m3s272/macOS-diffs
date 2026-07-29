## libAppleTypeCRetimerUpdater.dylib

> `/usr/lib/updaters/libAppleTypeCRetimerUpdater.dylib`

```diff

-1338.80.37.0.0
-  __TEXT.__text: 0x458c0
-  __TEXT.__auth_stubs: 0x9d0
-  __TEXT.__objc_methlist: 0x42d4
-  __TEXT.__cstring: 0x799c
-  __TEXT.__const: 0x5b0
-  __TEXT.__gcc_except_tab: 0x14c
-  __TEXT.__oslogstring: 0x14e9
-  __TEXT.__unwind_info: 0x1578
+1345.101.1.0.0
+  __TEXT.__text: 0x459fc
+  __TEXT.__auth_stubs: 0xa20
+  __TEXT.__objc_methlist: 0x42f4
+  __TEXT.__cstring: 0x7c80
+  __TEXT.__const: 0x570
+  __TEXT.__gcc_except_tab: 0x138
+  __TEXT.__oslogstring: 0x1252
+  __TEXT.__unwind_info: 0x1540
   __TEXT.__objc_classname: 0x1af5
-  __TEXT.__objc_methname: 0x5326
-  __TEXT.__objc_methtype: 0x131b
-  __TEXT.__objc_stubs: 0x4180
-  __DATA_CONST.__got: 0x428
-  __DATA_CONST.__const: 0x1838
+  __TEXT.__objc_methname: 0x53b8
+  __TEXT.__objc_methtype: 0x131e
+  __TEXT.__objc_stubs: 0x4200
+  __DATA_CONST.__got: 0x430
+  __DATA_CONST.__const: 0x1858
   __DATA_CONST.__objc_classlist: 0x3c8
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1528
+  __DATA_CONST.__objc_selrefs: 0x1550
   __DATA_CONST.__objc_superrefs: 0x380
-  __AUTH_CONST.__auth_got: 0x4f8
-  __AUTH_CONST.__const: 0x560
-  __AUTH_CONST.__cfstring: 0x5c60
-  __AUTH_CONST.__objc_const: 0x9200
+  __AUTH_CONST.__auth_got: 0x520
+  __AUTH_CONST.__const: 0x530
+  __AUTH_CONST.__cfstring: 0x5ce0
+  __AUTH_CONST.__objc_const: 0x9260
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH.__objc_data: 0x25d0
-  __DATA.__objc_ivar: 0x650
-  __DATA.__data: 0x310
-  __DATA.__bss: 0x1a90
-  __DATA.__common: 0x9
+  __DATA.__objc_ivar: 0x658
+  __DATA.__data: 0x390
+  __DATA.__bss: 0x1ae0
+  __DATA.__common: 0x11
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
-  - /usr/lib/libauthinstall.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 093EBACD-1EF8-317E-9BAA-B0F841A1F5D2
-  Functions: 2249
-  Symbols:   4858
+  UUID: 37A7FEA0-A871-3EA6-AC71-12B86888ECDC
+  Functions: 2338
+  Symbols:   4983
   CStrings:  0
 
Symbols:
+ -[ATCRTAPHardwareID flavorField]
+ -[ATCRTAPHardwareID stripHWModelSuffix:]
+ -[AppleTypeCRetimerBoardIDFile flavor]
+ -[AppleTypeCRetimerBoardIDFile initWithBoardID:chipID:portNumber:securityDomain:flavor:]
+ OBJC_IVAR_$_ATCRTAPHardwareID._flavorField
+ OBJC_IVAR_$_AppleTypeCRetimerBoardIDFile._flavor
+ UARPArrayOfExpiredFilesIgnoringSubFolders.cold.1
+ UARPArrayOfExpiredFilesIgnoringSubFolders.cold.2
+ UARPStringChipRecordCacheFilepath.cold.1
+ UARPStringChipRecordCacheFilepath.onceToken
+ UARPStringChipRecordCacheFilepath.path
+ _MobileGestalt_copy_hwModelDescriptionForPowerPerf
+ _MobileGestalt_get_current_device
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ _UARPArrayOfExpiredFilesIgnoringSubFolders
+ _UARPIsSupportFileLifespanExpired
+ _UARPStringChipRecordCacheFilepath
+ __DefaultRuneLocale
+ __Z17las_tunableh_initPKh
+ __Z17las_tunableh_inityyyyyyyy
+ __Z31las_tunableh_module_get_addressPK19las_tunableh_module
+ ___UARPStringChipRecordCacheFilepath_block_invoke
+ ___maskrune
+ ___tolower
+ __block_literal_global.1011
+ __block_literal_global.1013
+ __block_literal_global.1021
+ __block_literal_global.1026
+ __block_literal_global.1031
+ __block_literal_global.923
+ __block_literal_global.925
+ __block_literal_global.930
+ __block_literal_global.935
+ __block_literal_global.940
+ __device
+ __tunableh
+ _b2p_mbuf_total_data_length
+ _b2p_send_command_mbuf
+ _b2p_send_data_mbuf
+ _ccaes_ecb_decrypt_mode
+ _ccaes_ecb_encrypt_mode
+ _ccecb_one_shot
+ _kUARPStringChipMetadata
+ _kUARPStringPersonalizationOptionProductType
+ _las_tunableh
+ _las_tunableh_apply
+ _las_tunableh_apply_fig
+ _las_tunableh_apply_next
+ _las_tunableh_apply_null_callback
+ _las_tunableh_asserted
+ _las_tunableh_check_device
+ _las_tunableh_code_cipher
+ _las_tunableh_device_flavor_from_name
+ _las_tunableh_device_get_board_id
+ _las_tunableh_device_get_board_rev
+ _las_tunableh_device_get_chip_id
+ _las_tunableh_device_get_chip_number
+ _las_tunableh_device_get_chip_rev_major
+ _las_tunableh_device_get_chip_rev_minor
+ _las_tunableh_device_get_chip_security_domain
+ _las_tunableh_device_get_chip_variant
+ _las_tunableh_device_get_flavor
+ _las_tunableh_device_has_chip_number
+ _las_tunableh_device_set_board_id
+ _las_tunableh_device_set_chip_id
+ _las_tunableh_device_set_chip_number
+ _las_tunableh_device_set_chip_security_domain
+ _las_tunableh_fig_get_expression
+ _las_tunableh_fig_get_mask
+ _las_tunableh_fig_get_reg
+ _las_tunableh_fig_get_reg_offset
+ _las_tunableh_fig_get_reg_size
+ _las_tunableh_fig_get_value
+ _las_tunableh_figs_count
+ _las_tunableh_figs_count_apply_fig
+ _las_tunableh_figs_count_callback
+ _las_tunableh_get_apply_callback
+ _las_tunableh_get_apply_fig
+ _las_tunableh_get_cipher
+ _las_tunableh_get_cookie
+ _las_tunableh_get_device
+ _las_tunableh_get_fig
+ _las_tunableh_get_figs
+ _las_tunableh_get_module
+ _las_tunableh_get_plaintext
+ _las_tunableh_get_read
+ _las_tunableh_get_write
+ _las_tunableh_init_plaintext
+ _las_tunableh_initialized
+ _las_tunableh_module_evaluate
+ _las_tunableh_module_get_address
+ _las_tunableh_module_get_apply_callback
+ _las_tunableh_module_get_apply_fig
+ _las_tunableh_module_get_apply_retained
+ _las_tunableh_module_get_cookie
+ _las_tunableh_module_get_read
+ _las_tunableh_module_get_user_info
+ _las_tunableh_module_get_write
+ _las_tunableh_module_read
+ _las_tunableh_module_set_address
+ _las_tunableh_module_set_apply_callback
+ _las_tunableh_module_set_apply_fig
+ _las_tunableh_module_set_apply_retained
+ _las_tunableh_module_set_cookie
+ _las_tunableh_module_set_read
+ _las_tunableh_module_set_user_info
+ _las_tunableh_module_set_write
+ _las_tunableh_module_writable
+ _las_tunableh_print_fig
+ _las_tunableh_read
+ _las_tunableh_reg_get_offset
+ _las_tunableh_reg_get_size
+ _las_tunableh_set_apply_callback
+ _las_tunableh_set_apply_fig
+ _las_tunableh_set_cookie
+ _las_tunableh_set_device
+ _las_tunableh_set_figs
+ _las_tunableh_set_module
+ _las_tunableh_set_read
+ _las_tunableh_set_write
+ _las_tunableh_write
+ _objc_msgSend$fileExistsAtPath:isDirectory:
+ _objc_msgSend$flavorField
+ _objc_msgSend$initWithBoardID:chipID:portNumber:securityDomain:flavor:
+ _objc_msgSend$initWithUnsignedInteger:
+ _objc_msgSend$lowercaseString
+ _objc_msgSend$skipDescendants
+ _objc_msgSend$stringByAppendingString:
+ _objc_msgSend$stripHWModelSuffix:
+ _printf
+ _show_mbuf_chain
+ _strncasecmp
+ _strnlen
+ las_tunableh_device_flavor_from_name.suffixes
- -[AppleTypeCRetimerBoardIDFile initWithBoardID:chipID:portNumber:securityDomain:]
- GCC_except_table5
- TSSRequestLogToken.cold.1
- TSSRequestLogToken.logToken
- TSSRequestLogToken.onceToken
- TSSRequestWithSigningServer.cold.1
- TSSRequestWithSigningServer.cold.2
- TSSRequestWithSigningServer.cold.3
- TSSRequestWithSigningServer.cold.4
- TSSRequestWithSigningServer.cold.5
- UARPPersonalizationTSSRequestWithSigningServer.cold.1
- UARPPersonalizationTSSRequestWithSigningServer.cold.2
- UARPPersonalizationTSSRequestWithSigningServerAuthListed.cold.1
- UARPPersonalizationTSSRequestWithSigningServerSSO.cold.1
- _AMAuthInstallApCreatePersonalizedResponse
- _AMAuthInstallCreate
- _AMAuthInstallLogSetHandler
- _AMAuthInstallSetSigningServerURL
- _AMAuthInstallSsoEnable
- _AMAuthInstallSsoInitialize
- _TSSRequestLogToken
- _TSSRequestPersonalizationLogger
- _TSSRequestWithSigningServer
- _UARPPersonalizationTSSRequestWithSigningServer
- _UARPPersonalizationTSSRequestWithSigningServerAuthListed
- _UARPPersonalizationTSSRequestWithSigningServerSSO
- _UARPPersonalizationTSSResponseLazyManifest
- ___Block_byref_object_copy_
- ___Block_byref_object_dispose_
- ___TSSRequestLogToken_block_invoke
- ___UARPPersonalizationTSSResponseLazyManifest_block_invoke
- ___block_descriptor_40_e8_32r_e25_v32?0"NSString"816^B24l
- ___copy_helper_block_e8_32r
- ___destroy_helper_block_e8_32r
- __block_literal_global.1008
- __block_literal_global.1010
- __block_literal_global.1018
- __block_literal_global.1023
- __block_literal_global.920
- __block_literal_global.922
- __block_literal_global.927
- __block_literal_global.932
- __block_literal_global.937
- _objc_msgSend$URLWithString:
- _objc_msgSend$containsString:
- _objc_msgSend$enumerateKeysAndObjectsUsingBlock:
- _objc_msgSend$initWithBoardID:chipID:portNumber:securityDomain:
- _objc_retainAutoreleaseReturnValue

```
