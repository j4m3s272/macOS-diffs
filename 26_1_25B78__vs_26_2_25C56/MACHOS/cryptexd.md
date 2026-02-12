## cryptexd

> `/usr/libexec/cryptexd`

```diff

-589.40.18.0.0
-  __TEXT.__text: 0x625b4
-  __TEXT.__auth_stubs: 0x2130
-  __TEXT.__objc_stubs: 0x20e0
-  __TEXT.__objc_methlist: 0xc4c
+589.60.15.0.0
+  __TEXT.__text: 0x637d0
+  __TEXT.__auth_stubs: 0x2140
+  __TEXT.__objc_stubs: 0x2140
+  __TEXT.__objc_methlist: 0xc54
   __TEXT.__const: 0xac0
-  __TEXT.__gcc_except_tab: 0x1d64
-  __TEXT.__objc_methname: 0x1fa3
+  __TEXT.__gcc_except_tab: 0x1db8
+  __TEXT.__objc_methname: 0x1ff2
   __TEXT.__objc_classname: 0x149
   __TEXT.__objc_methtype: 0x596
-  __TEXT.__cstring: 0x474f
-  __TEXT.__oslogstring: 0xbb3a
-  __TEXT.__info_plist: 0x4d7
+  __TEXT.__cstring: 0x475f
+  __TEXT.__oslogstring: 0xbf39
+  __TEXT.__info_plist: 0x4d1
   __TEXT.__swift5_typeref: 0x98
   __TEXT.__constg_swiftt: 0x58
   __TEXT.__swift5_reflstr: 0x7

   __TEXT.__swift5_types: 0x4
   __TEXT.__swift_as_entry: 0x1c
   __TEXT.__swift_as_ret: 0x1c
-  __TEXT.__unwind_info: 0xf60
+  __TEXT.__unwind_info: 0xf78
   __TEXT.__eh_frame: 0x290
-  __DATA_CONST.__auth_got: 0x10a8
+  __DATA_CONST.__auth_got: 0x10b0
   __DATA_CONST.__got: 0x370
   __DATA_CONST.__auth_ptr: 0x48
   __DATA_CONST.__const: 0x3cb0
-  __DATA_CONST.__cfstring: 0x520
+  __DATA_CONST.__cfstring: 0x540
   __DATA_CONST.__objc_classlist: 0xb0
   __DATA_CONST.__objc_nlclslist: 0x40
   __DATA_CONST.__objc_protolist: 0x20

   __DATA_CONST.__subsystem: 0x18
   __DATA_CONST.__object_init: 0x8
   __DATA.__objc_const: 0x1910
-  __DATA.__objc_selrefs: 0x918
+  __DATA.__objc_selrefs: 0x930
   __DATA.__objc_ivar: 0xec
   __DATA.__objc_data: 0x760
   __DATA.__data: 0x540

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 34DAB4D6-E1CB-3C48-8C8E-9A6EC5633B98
-  Functions: 1241
-  Symbols:   7798
+  UUID: AC2B03D6-156C-3A97-BC2D-385719FCF7C1
+  Functions: 1254
+  Symbols:   7867
   CStrings:  0
 
Symbols:
+ -[CryptexSession sessionDeleteWithCleanup]
+ -[UserSpecManager createNewUserWithName:].cold.1
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.2.Internal.sdk/usr/local/lib/dyld/libamfi.a(libamfi.o)
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex.build/cryptexd.build/DerivedSources/
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex.build/cryptexd.build/DerivedSources/arm64e/normal/
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/InventoryXPC.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/aks.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/amfi.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/apfs.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/authinstall.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/bin_trampoline.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/cf-6619c7cf285e3be20286953b37e4098c.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/codex.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/collation_map.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/cryptexd.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/cryptexd.swiftmodule
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/cryptexd_objc.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/cryptexd_vers.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/daemon.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/darwin_version.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/devmode_sysctl.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/dyld_shared_region.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/event_server.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/fs.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/hdi-2dffefaf70d98cbed5ea033860ce3c43.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/hdi_graft.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/img4.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/img4_xpc.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/inventory_xpc.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/iokit.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/launch_util.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/launchd_session.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/path.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/proc.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/protex.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/python.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/quire.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/resource.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/restricted_exec_mode_sysctl.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sandboxing.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/session.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sm.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_codex.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_codex_xpc.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_collation.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_daemon.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_endpoint_lookup.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_mount.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_pipeline.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_remote_service.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_session.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_upgrade_abort.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_upgrade_lock.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/sub_upgrade_trampoline.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/upgrade_sequencer.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/upgrade_sysctl.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/usermanager.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/view.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/watchdog.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.60.15~215/cryptexd/RELEASE_ARM64E/xpc_entitlements.o
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Sources/libcryptex_executables/cryptexd/
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Sources/libcryptex_executables/cryptexd/sm/
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Sources/libcryptex_executables/cryptexd/sub/
+ /AppleInternal/Library/BuildRoots/4~CB36ugD8Sn0DPRMBrDi6qHzlME-ktxVDeioJtpc/Library/Caches/com.apple.xbs/Sources/libcryptex_executables/hlutil/
+ /AppleInternal/Library/BuildRoots/4~CB3JugCOuZ6-zCmLEs4D3WzEnJEg1NbwONR-9Os/Library/Caches/com.apple.xbs/Sources/AppleMobileFileIntegrity_libs/libamfi/
+ GCC_except_table78
+ __30-[CryptexSession setupHandler]_block_invoke.17
+ _cryptex_session_core_get_preset_user
+ _delete_user_and_homedir
+ _objc_msgSend$deleteRecordAndReturnError:
+ _objc_msgSend$removeMemberRecord:error:
+ _objc_msgSend$sessionDeleteWithCleanup
+ create_new_user.cold.1
+ create_new_user.cold.2
+ create_new_user.cold.3
+ delete_user_and_homedir.cold.1
+ delete_user_and_homedir.cold.2
+ delete_user_and_homedir.cold.3
+ delete_user_and_homedir.cold.4
+ delete_user_and_homedir.cold.5
+ session_list_elem_add.cold.1
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.1.Internal.sdk/usr/local/lib/dyld/libamfi.a(libamfi.o)
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex.build/cryptexd.build/DerivedSources/
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex.build/cryptexd.build/DerivedSources/arm64e/normal/
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/InventoryXPC.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/aks.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/amfi.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/apfs.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/authinstall.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/bin_trampoline.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/cf-caeeb419249d25df510685bca3743d08.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/codex.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/collation_map.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/cryptexd.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/cryptexd.swiftmodule
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/cryptexd_objc.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/cryptexd_vers.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/daemon.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/darwin_version.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/devmode_sysctl.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/dyld_shared_region.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/event_server.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/fs.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/hdi-3e98a00eb5753295ff6bf353588dc86d.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/hdi_graft.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/img4.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/img4_xpc.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/inventory_xpc.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/iokit.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/launch_util.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/launchd_session.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/path.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/proc.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/protex.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/python.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/quire.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/resource.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/restricted_exec_mode_sysctl.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sandboxing.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/session.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sm.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_codex.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_codex_xpc.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_collation.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_daemon.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_endpoint_lookup.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_mount.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_pipeline.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_remote_service.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_session.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_upgrade_abort.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_upgrade_lock.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/sub_upgrade_trampoline.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/upgrade_sequencer.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/upgrade_sysctl.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/usermanager.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/view.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/watchdog.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Binaries/libcryptex_executables/install/TempContent/Objects/libcryptex_executables-589.40.18~195/cryptexd/RELEASE_ARM64E/xpc_entitlements.o
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Sources/libcryptex_executables/cryptexd/
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Sources/libcryptex_executables/cryptexd/sm/
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Sources/libcryptex_executables/cryptexd/sub/
- /AppleInternal/Library/BuildRoots/4~B_5TugDBnrqQK2tsVGzL6Mo05ggFnd0flVNKBsw/Library/Caches/com.apple.xbs/Sources/libcryptex_executables/hlutil/
- /AppleInternal/Library/BuildRoots/4~B_wCugC5BK-bcBW1eq0Mkp0naJrPF5WpyWMStHw/Library/Caches/com.apple.xbs/Sources/AppleMobileFileIntegrity_libs/libamfi/
- GCC_except_table24
- GCC_except_table77
- __30-[CryptexSession setupHandler]_block_invoke.16

```
