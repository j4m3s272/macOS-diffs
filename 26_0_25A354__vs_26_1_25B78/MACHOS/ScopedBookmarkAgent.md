## ScopedBookmarkAgent

> `/System/Library/CoreServices/ScopedBookmarkAgent`

```diff

-578.1.0.0.0
-  __TEXT.__text: 0xbbc8
-  __TEXT.__auth_stubs: 0xa50
-  __TEXT.__objc_stubs: 0xb80
-  __TEXT.__objc_methlist: 0x170
-  __TEXT.__gcc_except_tab: 0xfe0
+579.1.4.0.0
+  __TEXT.__text: 0xc2f8
+  __TEXT.__auth_stubs: 0xa80
+  __TEXT.__objc_stubs: 0xba0
+  __TEXT.__objc_methlist: 0x1d8
+  __TEXT.__gcc_except_tab: 0x1110
   __TEXT.__const: 0x8c
-  __TEXT.__cstring: 0xf80
-  __TEXT.__objc_methname: 0x8ac
-  __TEXT.__oslogstring: 0x150b
-  __TEXT.__objc_classname: 0xe
-  __TEXT.__objc_methtype: 0xef
-  __TEXT.__unwind_info: 0x2e8
-  __DATA_CONST.__auth_got: 0x538
-  __DATA_CONST.__got: 0x228
+  __TEXT.__objc_methname: 0x9fe
+  __TEXT.__cstring: 0x1006
+  __TEXT.__oslogstring: 0x1538
+  __TEXT.__objc_classname: 0x18
+  __TEXT.__objc_methtype: 0x130
+  __TEXT.__unwind_info: 0x310
+  __DATA_CONST.__auth_got: 0x550
+  __DATA_CONST.__got: 0x220
   __DATA_CONST.__auth_ptr: 0x10
   __DATA_CONST.__const: 0x140
-  __DATA_CONST.__cfstring: 0x7c0
-  __DATA_CONST.__objc_classlist: 0x8
+  __DATA_CONST.__cfstring: 0x840
+  __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_superrefs: 0x8
+  __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__objc_intobj: 0x18
   __DATA_CONST.__objc_arraydata: 0x28
   __DATA_CONST.__objc_arrayobj: 0x48
-  __DATA.__objc_const: 0x250
-  __DATA.__objc_selrefs: 0x2f8
-  __DATA.__objc_ivar: 0x34
-  __DATA.__objc_data: 0x50
+  __DATA.__objc_const: 0x450
+  __DATA.__objc_selrefs: 0x308
+  __DATA.__objc_ivar: 0x54
+  __DATA.__objc_data: 0xa0
   __DATA.__data: 0x28
   __DATA.__bss: 0x28
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A73ED51B-23E0-3EC6-8114-842FD1B2E57F
-  Functions: 170
-  Symbols:   1322
+  UUID: B8F6408B-54BC-3E3A-AC01-F446C0890438
+  Functions: 179
+  Symbols:   1394
   CStrings:  0
 
Symbols:
+ -[AppInfo .cxx_destruct]
+ -[AppInfo appScopeKey]
+ -[AppInfo auditToken]
+ -[AppInfo bundleIdentifier]
+ -[AppInfo initWithAuditToken:manager:]
+ -[AppInfo revocableAppScopeKey]
+ -[AppInfo signingIdentifier]
+ -[AppInfo teamIdentifier]
+ -[KeyManager appInfoForAuditToken:]
+ -[KeyManager appInfoForAuditToken:].cold.1
+ -[KeyManager appInfoForAuditToken:].cold.2
+ -[KeyManager getSigningIdentifier:bundleIdentifier:teamIdentifier:forAuditToken:]
+ /AppleInternal/Library/BuildRoots/4~B_wkugAO-6FhiMgG82BUMLvV_xVQIyJ7pvGfZQk/Library/Caches/com.apple.xbs/Binaries/CoreServicesInternalScopedBookmarksAgent/install/TempContent/Objects/CoreServicesInternal.build/ScopedBookmarkAgent.build/Objects-normal/arm64e/KeyManager.o
+ /AppleInternal/Library/BuildRoots/4~B_wkugAO-6FhiMgG82BUMLvV_xVQIyJ7pvGfZQk/Library/Caches/com.apple.xbs/Binaries/CoreServicesInternalScopedBookmarksAgent/install/TempContent/Objects/CoreServicesInternal.build/ScopedBookmarkAgent.build/Objects-normal/arm64e/Logging.o
+ /AppleInternal/Library/BuildRoots/4~B_wkugAO-6FhiMgG82BUMLvV_xVQIyJ7pvGfZQk/Library/Caches/com.apple.xbs/Binaries/CoreServicesInternalScopedBookmarksAgent/install/TempContent/Objects/CoreServicesInternal.build/ScopedBookmarkAgent.build/Objects-normal/arm64e/Revocable.o
+ /AppleInternal/Library/BuildRoots/4~B_wkugAO-6FhiMgG82BUMLvV_xVQIyJ7pvGfZQk/Library/Caches/com.apple.xbs/Binaries/CoreServicesInternalScopedBookmarksAgent/install/TempContent/Objects/CoreServicesInternal.build/ScopedBookmarkAgent.build/Objects-normal/arm64e/ScopedBookmarksAgent.o
+ /AppleInternal/Library/BuildRoots/4~B_wkugAO-6FhiMgG82BUMLvV_xVQIyJ7pvGfZQk/Library/Caches/com.apple.xbs/Sources/CoreServicesInternalScopedBookmarksAgent/Source/
+ /AppleInternal/Library/BuildRoots/4~B_wkugAO-6FhiMgG82BUMLvV_xVQIyJ7pvGfZQk/Library/Caches/com.apple.xbs/Sources/CoreServicesInternalScopedBookmarksAgent/Source/Bookmarks/ScopedBookmarksAgent/
+ GCC_except_table16
+ GCC_except_table23
+ GCC_except_table30
+ GCC_except_table32
+ GCC_except_table33
+ GCC_except_table35
+ GCC_except_table36
+ GCC_except_table37
+ OBJC_IVAR_$_AppInfo._appScopeKey
+ OBJC_IVAR_$_AppInfo._auditToken
+ OBJC_IVAR_$_AppInfo._bundleIdentifier
+ OBJC_IVAR_$_AppInfo._lock
+ OBJC_IVAR_$_AppInfo._manager
+ OBJC_IVAR_$_AppInfo._revocableAppScopeKey
+ OBJC_IVAR_$_AppInfo._signingIdentifier
+ OBJC_IVAR_$_AppInfo._teamIdentifier
+ _OBJC_CLASS_$_AppInfo
+ _OBJC_METACLASS_$_AppInfo
+ _SecRequirementCreateWithString
+ _ZL18peer_event_handlerPU24objcproto13OS_xpc_object8NSObjectS1_.cold.33
+ __OBJC_$_INSTANCE_METHODS_AppInfo
+ __OBJC_$_INSTANCE_VARIABLES_AppInfo
+ __OBJC_$_PROP_LIST_AppInfo
+ __OBJC_CLASS_RO_$_AppInfo
+ __OBJC_METACLASS_RO_$_AppInfo
+ __Z32CreateRevocableClientFromAppInfoP7AppInfo
+ _kSecCodeInfoTeamIdentifier
+ _objc_copyStruct
+ _objc_getProperty
+ _objc_msgSend$appInfoForAuditToken:
+ _objc_msgSend$appScopeKey
+ _objc_msgSend$bundleIdentifier
+ _objc_msgSend$getSigningIdentifier:bundleIdentifier:teamIdentifier:forAuditToken:
+ _objc_msgSend$initWithAuditToken:manager:
+ _objc_msgSend$revocableAppScopeKey
+ _objc_msgSend$signingIdentifier
+ _objc_msgSend$teamIdentifier
+ _stat
- -[KeyManager getSigningIdentifier:bundleIdentifier:forAuditToken:]
- -[KeyManager scopeKeyForAuditToken:revocable:]
- -[KeyManager scopeKeyForAuditToken:revocable:].cold.1
- -[KeyManager scopeKeyForAuditToken:revocable:].cold.2
- /AppleInternal/Library/BuildRoots/4~B6sfugAMAcHx3a2KHMbxp_W8QNqdbksG-X31zUM/Library/Caches/com.apple.xbs/Binaries/CoreServicesInternalScopedBookmarksAgent/install/TempContent/Objects/CoreServicesInternal.build/ScopedBookmarkAgent.build/Objects-normal/arm64e/KeyManager.o
- /AppleInternal/Library/BuildRoots/4~B6sfugAMAcHx3a2KHMbxp_W8QNqdbksG-X31zUM/Library/Caches/com.apple.xbs/Binaries/CoreServicesInternalScopedBookmarksAgent/install/TempContent/Objects/CoreServicesInternal.build/ScopedBookmarkAgent.build/Objects-normal/arm64e/Logging.o
- /AppleInternal/Library/BuildRoots/4~B6sfugAMAcHx3a2KHMbxp_W8QNqdbksG-X31zUM/Library/Caches/com.apple.xbs/Binaries/CoreServicesInternalScopedBookmarksAgent/install/TempContent/Objects/CoreServicesInternal.build/ScopedBookmarkAgent.build/Objects-normal/arm64e/Revocable.o
- /AppleInternal/Library/BuildRoots/4~B6sfugAMAcHx3a2KHMbxp_W8QNqdbksG-X31zUM/Library/Caches/com.apple.xbs/Binaries/CoreServicesInternalScopedBookmarksAgent/install/TempContent/Objects/CoreServicesInternal.build/ScopedBookmarkAgent.build/Objects-normal/arm64e/ScopedBookmarksAgent.o
- /AppleInternal/Library/BuildRoots/4~B6sfugAMAcHx3a2KHMbxp_W8QNqdbksG-X31zUM/Library/Caches/com.apple.xbs/Sources/CoreServicesInternalScopedBookmarksAgent/Source/
- /AppleInternal/Library/BuildRoots/4~B6sfugAMAcHx3a2KHMbxp_W8QNqdbksG-X31zUM/Library/Caches/com.apple.xbs/Sources/CoreServicesInternalScopedBookmarksAgent/Source/Bookmarks/ScopedBookmarksAgent/
- GCC_except_table14
- GCC_except_table24
- GCC_except_table28
- _NSURLFileIdentifierKey
- __Z30CreateRevocableClientFromToken13audit_token_t
- __kCFURLVolumeDeviceIDKey
- _audit_token_to_pidversion
- _objc_msgSend$getResourceValue:forKey:error:
- _objc_msgSend$getSigningIdentifier:bundleIdentifier:forAuditToken:
- _objc_msgSend$intValue
- _objc_msgSend$scopeKeyForAuditToken:revocable:
- _objc_msgSend$setValue:forKey:
- _objc_msgSend$unsignedLongLongValue
- _objc_msgSend$valueForKey:

```
