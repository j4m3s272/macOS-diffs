## LaunchServices

> `/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/LaunchServices.framework/Versions/A/LaunchServices`

```diff

-1444.2.11.200.0
-  __TEXT.__text: 0x23d42c
+1444.3.6.0.0
+  __TEXT.__text: 0x23dd50
   __TEXT.__auth_stubs: 0x3c90
-  __TEXT.__objc_methlist: 0xdad4
+  __TEXT.__objc_methlist: 0xdafc
   __TEXT.__const: 0xa38
-  __TEXT.__cstring: 0x2f360
-  __TEXT.__oslogstring: 0x1ee65
-  __TEXT.__gcc_except_tab: 0x324f4
+  __TEXT.__cstring: 0x2f384
+  __TEXT.__oslogstring: 0x1efb7
+  __TEXT.__gcc_except_tab: 0x325d8
   __TEXT.__ustring: 0x1be
   __TEXT.__dof_LSFSNode: 0x2b6
-  __TEXT.__unwind_info: 0xcff8
+  __TEXT.__unwind_info: 0xd020
   __TEXT.__eh_frame: 0x60
   __TEXT.__objc_classname: 0x1f89
-  __TEXT.__objc_methname: 0x1ec99
-  __TEXT.__objc_methtype: 0xa36d
-  __TEXT.__objc_stubs: 0x110c0
+  __TEXT.__objc_methname: 0x1ed45
+  __TEXT.__objc_methtype: 0xa3e1
+  __TEXT.__objc_stubs: 0x11100
   __DATA_CONST.__got: 0xd30
   __DATA_CONST.__const: 0x3b68
   __DATA_CONST.__objc_classlist: 0x6b0
   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0x150
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6830
+  __DATA_CONST.__objc_selrefs: 0x6840
   __DATA_CONST.__objc_protorefs: 0x98
   __DATA_CONST.__objc_superrefs: 0x568
   __DATA_CONST.__objc_arraydata: 0x220
   __AUTH_CONST.__auth_got: 0x1e60
   __AUTH_CONST.__auth_ptr: 0x68
-  __AUTH_CONST.__const: 0x9e20
+  __AUTH_CONST.__const: 0x9e50
   __AUTH_CONST.__cfstring: 0x1c820
-  __AUTH_CONST.__objc_const: 0x141d0
+  __AUTH_CONST.__objc_const: 0x141d8
   __AUTH_CONST.__objc_intobj: 0x780
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_dictobj: 0x78

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/system/libxpc.dylib
-  UUID: 46F0A865-E5E3-334B-9761-7693EA7E1902
-  Functions: 10256
-  Symbols:   22650
+  UUID: 9AFF1770-4AA1-3B52-9E33-6F91E1849A9E
+  Functions: 10262
+  Symbols:   22661
   CStrings:  0
 
Symbols:
+ -[LSApplicationExtensionRecord compatibilityObject]
+ -[LSApplicationExtensionRecord compatibilityObject].cold.1
+ -[_LSDReadClient _getRedactedPluginProxy:appexRecord:UUID:node:bundleIdentifier:platform:error:]
+ -[_LSDReadClient getRedactedPluginProxyForSystemAppexWithUUID:node:bundleIdentifier:platform:completionHandler:]
+ __51-[LSApplicationExtensionRecord compatibilityObject]_block_invoke.38
+ __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.104
+ __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.86
+ __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.91
+ __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.96
+ __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.99
+ __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke_2.100
+ __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke_2.92
+ __ZL17_LSPutAnnotationsPK6AEDescPK13audit_token_tPS_PU15__autoreleasingP7NSError
+ __ZL20_LSCreateAnnotationsPK9AEKeyDescPK26LSApplicationParameters_V1PK13audit_token_tP6AEDescPU15__autoreleasingP7NSError
+ __ZL39init_AEGenerateAnnotationsForAuditTokenPK6AEDescPK13audit_token_tbPS_
+ __ZL43softLink_AEGenerateAnnotationsForAuditToken
+ ___108+[LSApplicationExtensionRecord(Redaction) redactedAppexRecordWithUUID:node:bundleIdentifier:platform:error:]_block_invoke_2
+ ___51-[LSApplicationExtensionRecord compatibilityObject]_block_invoke
+ ___block_descriptor_48_ea8_32r40r_e38_v24?0"LSPlugInKitProxy"8"NSError"16l
+ _objc_msgSend$_getRedactedPluginProxy:appexRecord:UUID:node:bundleIdentifier:platform:error:
+ _objc_msgSend$getRedactedPluginProxyForSystemAppexWithUUID:node:bundleIdentifier:platform:completionHandler:
- __108+[LSApplicationExtensionRecord(Redaction) redactedAppexRecordWithUUID:node:bundleIdentifier:platform:error:]_block_invoke.174
- __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.100
- __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.82
- __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.87
- __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.92
- __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke.95
- __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke_2.88
- __70-[_LSDReadClient mapBundleIdentifiers:orMachOUUIDs:completionHandler:]_block_invoke_2.96
- __ZL17_LSPutAnnotationsPK6AEDescPS_PU15__autoreleasingP7NSError
- __ZL20_LSCreateAnnotationsPK9AEKeyDescPK26LSApplicationParameters_V1P6AEDescPU15__autoreleasingP7NSError
- __ZL26init_AEGenerateAnnotationsPK6AEDescPS_
- __ZL30softLink_AEGenerateAnnotations

```
