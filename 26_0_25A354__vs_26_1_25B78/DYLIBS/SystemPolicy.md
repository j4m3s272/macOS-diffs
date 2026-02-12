## SystemPolicy

> `/System/Library/PrivateFrameworks/SystemPolicy.framework/Versions/A/SystemPolicy`

```diff

-726.0.11.0.0
-  __TEXT.__text: 0x18b2c
-  __TEXT.__auth_stubs: 0x850
-  __TEXT.__objc_methlist: 0x17c8
-  __TEXT.__const: 0xb4
-  __TEXT.__cstring: 0x16ba
-  __TEXT.__gcc_except_tab: 0x1cc
-  __TEXT.__oslogstring: 0x1372
-  __TEXT.__unwind_info: 0x758
-  __TEXT.__objc_classname: 0x2e2
-  __TEXT.__objc_methname: 0x3ccb
-  __TEXT.__objc_methtype: 0xbf4
-  __TEXT.__objc_stubs: 0x2320
-  __DATA_CONST.__got: 0x2d0
-  __DATA_CONST.__const: 0x130
-  __DATA_CONST.__objc_classlist: 0x108
+726.40.17.0.0
+  __TEXT.__text: 0x1a810
+  __TEXT.__auth_stubs: 0x8c0
+  __TEXT.__objc_methlist: 0x18a8
+  __TEXT.__const: 0xc4
+  __TEXT.__cstring: 0x17cf
+  __TEXT.__gcc_except_tab: 0x21c
+  __TEXT.__oslogstring: 0x14fd
+  __TEXT.__dlopen_cstrs: 0x62
+  __TEXT.__unwind_info: 0x7c0
+  __TEXT.__objc_classname: 0x309
+  __TEXT.__objc_methname: 0x3e93
+  __TEXT.__objc_methtype: 0xc7b
+  __TEXT.__objc_stubs: 0x2480
+  __DATA_CONST.__got: 0x2e0
+  __DATA_CONST.__const: 0x150
+  __DATA_CONST.__objc_classlist: 0x118
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe68
+  __DATA_CONST.__objc_selrefs: 0xee0
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0xc0
+  __DATA_CONST.__objc_superrefs: 0xd0
   __DATA_CONST.__objc_arraydata: 0x490
-  __AUTH_CONST.__auth_got: 0x440
+  __AUTH_CONST.__auth_got: 0x478
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x860
-  __AUTH_CONST.__cfstring: 0x2200
-  __AUTH_CONST.__objc_const: 0x3430
+  __AUTH_CONST.__const: 0x910
+  __AUTH_CONST.__cfstring: 0x2220
+  __AUTH_CONST.__objc_const: 0x3640
   __AUTH_CONST.__objc_arrayobj: 0x198
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_intobj: 0x30
-  __DATA.__objc_ivar: 0x288
+  __AUTH.__objc_data: 0xa0
+  __DATA.__objc_ivar: 0x298
   __DATA.__data: 0x248
-  __DATA.__bss: 0xa0
+  __DATA.__bss: 0xd0
   __DATA_DIRTY.__objc_data: 0xa50
   __DATA_DIRTY.__bss: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libmis.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0D125E97-EF63-3CCE-AB39-7AC70D8DDF52
-  Functions: 748
-  Symbols:   1805
+  UUID: 57F744F0-78CE-347F-9191-0A70BFF42C34
+  Functions: 789
+  Symbols:   1899
   CStrings:  0
 
Symbols:
+ +[SPFilePolicy dragIsAllowedToTarget:fromQuarantinedVolume:withError:]
+ +[SPFilePolicy dragIsAllowedToTarget:fromQuarantinedVolume:withError:].cold.1
+ +[SPFilePolicy dragIsAllowedToTarget:fromQuarantinedVolume:withError:].cold.2
+ +[SPFilePolicy dragIsAllowedToTarget:fromQuarantinedVolume:withError:].cold.3
+ +[SPFilePolicy getAllowedUrls]
+ +[SPLog downloads]
+ +[SPLog downloads].cold.1
+ +[SPScriptScanEvaluation supportsSecureCoding]
+ -[PolicyScanTarget quarantineFlags]
+ -[SPExecutionPolicy setDownloadURL:andDataURL:forURL:]
+ -[SPScriptScanEvaluation .cxx_destruct]
+ -[SPScriptScanEvaluation allowed]
+ -[SPScriptScanEvaluation encodeWithCoder:]
+ -[SPScriptScanEvaluation initWithCoder:]
+ -[SPScriptScanEvaluation setAllowed:]
+ -[SPScriptScanner .cxx_destruct]
+ -[SPScriptScanner dealloc]
+ -[SPScriptScanner getScriptScanEvaluationFor:scriptData:scanResult:]
+ -[SPScriptScanner init]
+ GCC_except_table48
+ OBJC_IVAR_$_PolicyScanTarget._quarantineFlags
+ OBJC_IVAR_$_SPScriptScanEvaluation.allowed
+ OBJC_IVAR_$_SPScriptScanner._connection
+ OBJC_IVAR_$_SPScriptScanner._interface
+ SafariSafeBrowsingLibraryCore.frameworkLibrary
+ _NSURLFileResourceIdentifierKey
+ _NSUnderlyingErrorKey
+ _OBJC_CLASS_$_SPScriptScanEvaluation
+ _OBJC_CLASS_$_SPScriptScanner
+ _OBJC_METACLASS_$_SPScriptScanEvaluation
+ _OBJC_METACLASS_$_SPScriptScanner
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ __OBJC_$_CLASS_METHODS_SPScriptScanEvaluation
+ __OBJC_$_CLASS_PROP_LIST_SPScriptScanEvaluation
+ __OBJC_$_INSTANCE_METHODS_SPScriptScanEvaluation
+ __OBJC_$_INSTANCE_METHODS_SPScriptScanner
+ __OBJC_$_INSTANCE_VARIABLES_SPScriptScanEvaluation
+ __OBJC_$_INSTANCE_VARIABLES_SPScriptScanner
+ __OBJC_$_PROP_LIST_SPScriptScanEvaluation
+ __OBJC_CLASS_PROTOCOLS_$_SPScriptScanEvaluation
+ __OBJC_CLASS_RO_$_SPScriptScanEvaluation
+ __OBJC_CLASS_RO_$_SPScriptScanner
+ __OBJC_METACLASS_RO_$_SPScriptScanEvaluation
+ __OBJC_METACLASS_RO_$_SPScriptScanner
+ ___18+[SPLog downloads]_block_invoke
+ ___30+[SPFilePolicy getAllowedUrls]_block_invoke
+ ___30+[SPFilePolicy getAllowedUrls]_block_invoke_2
+ ___54-[SPExecutionPolicy setDownloadURL:andDataURL:forURL:]_block_invoke
+ ___68-[SPScriptScanner getScriptScanEvaluationFor:scriptData:scanResult:]_block_invoke
+ ___SafariSafeBrowsingLibraryCore_block_invoke
+ ___block_descriptor_40_e5_v8?0l
+ ___block_descriptor_40_e8_32s_e22_v24?0"NSString"8^B16l
+ ___block_descriptor_48_e8_32s40r_e37_v24?0"SSBLookupResult"8"NSError"16l
+ ___block_descriptor_56_e8_32s40s48s_e28_v24?08?<v?"NSError">16l
+ ___copy_helper_block_e8_32s40r
+ ___getSSBLookupContextClass_block_invoke
+ __block_literal_global.119
+ __block_literal_global.22
+ __block_literal_global.78
+ __getSSBLookupContextClass_block_invoke.cold.1
+ __qtn_file_apply_to_path
+ __qtn_file_get_identifier
+ __qtn_file_set_flags
+ _audit_stringSafariSafeBrowsing
+ _checkURLMountQuarantineState
+ _copyFileHashForData
+ _dispatch_semaphore_create
+ _dispatch_semaphore_signal
+ _dispatch_semaphore_wait
+ _getQuarantineFlagsForURL
+ _getQuarantineIdentifierForURL
+ _objc_getClass
+ _objc_msgSend$downloads
+ _objc_msgSend$enumerateObjectsUsingBlock:
+ _objc_msgSend$fileURLWithPath:isDirectory:
+ _objc_msgSend$getAllowedUrls
+ _objc_msgSend$getScriptScanEvaluationFor:scriptHash:scanResult:withReply:
+ _objc_msgSend$isKnownToBeUnsafe
+ _objc_msgSend$isMalware
+ _objc_msgSend$isPhishing
+ _objc_msgSend$isUnwantedSoftware
+ _objc_msgSend$lookUpURL:completionHandler:
+ _objc_msgSend$sendShellFallbackExecutionMetric:withReply:
+ _objc_msgSend$stringWithCString:
+ _setQuarantineFlagsForURL
+ downloads.sLog
+ downloads.sLogInit
+ getAllowedUrls.dragWhitelist
+ getAllowedUrls.once
+ getQuarantineIdentifierForURL.cold.1
+ getSSBLookupContextClass.softClass
+ setQuarantineFlagsForURL.cold.1
+ setQuarantineFlagsForURL.cold.2
+ setQuarantineFlagsForURL.cold.3
- __block_literal_global.113
- __block_literal_global.77
- _objc_msgSend$sendShellFallbackExecutionMetric:

```
