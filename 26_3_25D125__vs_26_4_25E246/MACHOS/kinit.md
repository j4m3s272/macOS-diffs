## kinit

> `/usr/bin/kinit`

```diff

-710.0.1.0.0
+710.100.4.0.0
   __TEXT.__text: 0x4ce8
   __TEXT.__auth_stubs: 0x830
   __TEXT.__const: 0x38

   __TEXT.__unwind_info: 0x80
   __DATA_CONST.__auth_got: 0x418
   __DATA_CONST.__got: 0x48
-  __DATA.__data: 0x648
+  __DATA.__data: 0x640
   __DATA.__common: 0xb8
   __DATA.__bss: 0x34
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/Heimdal.framework/Versions/A/Heimdal
   - /usr/lib/libSystem.B.dylib
-  UUID: 302148BC-5500-3EFF-A7FE-568241B6100B
+  UUID: 7BADFA03-91E4-35E4-9FC4-2C20A8609AD0
   Functions: 23
   Symbols:   375
   CStrings:  0
Symbols:
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libroken-application.a(get_window_size.o)
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libroken-application.a(getarg.o)
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libroken-application.a(rand.o)
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libroken-application.a(simple_exec.o)
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libvers.a(print_version.o)
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Binaries/HeimdalExecutables/install/TempContent/Objects/Heimdal.build/kinit.build/DerivedSources/
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Binaries/HeimdalExecutables/install/TempContent/Objects/Heimdal.build/kinit.build/Objects-normal/arm64e/kinit.o
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Binaries/HeimdalExecutables/install/TempContent/Objects/Heimdal.build/kinit.build/Objects-normal/arm64e/kinit_vers.o
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Sources/HeimdalExecutables/kuser/
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Sources/HeimdalExecutables/lib/roken/
+ /AppleInternal/Library/BuildRoots/4~CKcfugCWFAzsWmAbvvdyoCF8o3-rS2a-c_MGREo/Library/Caches/com.apple.xbs/TemporaryDirectory.47sVWG/Sources/HeimdalExecutables/lib/vers/
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libroken-application.a(get_window_size.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libroken-application.a(getarg.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libroken-application.a(rand.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libroken-application.a(simple_exec.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Binaries/HeimdalExecutables/install/Symbols/BuiltProducts/libvers.a(print_version.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Binaries/HeimdalExecutables/install/TempContent/Objects/Heimdal.build/kinit.build/DerivedSources/
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Binaries/HeimdalExecutables/install/TempContent/Objects/Heimdal.build/kinit.build/Objects-normal/arm64e/kinit.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Binaries/HeimdalExecutables/install/TempContent/Objects/Heimdal.build/kinit.build/Objects-normal/arm64e/kinit_vers.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Sources/HeimdalExecutables/kuser/
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Sources/HeimdalExecutables/lib/roken/
- /AppleInternal/Library/BuildRoots/4~CHK9ugC6vVrcmFMxJFK2tx5nAn7NlbS-a-1IjUY/Library/Caches/com.apple.xbs/Sources/HeimdalExecutables/lib/vers/

```
