## ContactsFoundation

> `/System/Library/PrivateFrameworks/ContactsFoundation.framework/Versions/A/ContactsFoundation`

```diff

-1397.100.2.0.0
-  __TEXT.__text: 0x92c80
-  __TEXT.__auth_stubs: 0x1a30
-  __TEXT.__objc_methlist: 0xa6e4
-  __TEXT.__cstring: 0x6f44
-  __TEXT.__const: 0x724
-  __TEXT.__oslogstring: 0x1fb8
-  __TEXT.__gcc_except_tab: 0x1274
+1397.200.51.0.0
+  __TEXT.__text: 0x953f8
+  __TEXT.__auth_stubs: 0x1ad0
+  __TEXT.__objc_methlist: 0xa774
+  __TEXT.__cstring: 0x6f74
+  __TEXT.__const: 0x91c
+  __TEXT.__oslogstring: 0x2168
+  __TEXT.__gcc_except_tab: 0x1264
   __TEXT.__ustring: 0x2e2
-  __TEXT.__dlopen_cstrs: 0xf8
-  __TEXT.__swift5_typeref: 0x35c
-  __TEXT.__constg_swiftt: 0x358
+  __TEXT.__dlopen_cstrs: 0xb5
+  __TEXT.__swift5_typeref: 0x400
+  __TEXT.__constg_swiftt: 0x3f0
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_reflstr: 0x10d
-  __TEXT.__swift5_fieldmd: 0x1dc
+  __TEXT.__swift5_fieldmd: 0x20c
   __TEXT.__swift5_proto: 0xc
-  __TEXT.__swift5_types: 0x2c
-  __TEXT.__swift5_capture: 0x114
-  __TEXT.__swift_as_entry: 0x2c
+  __TEXT.__swift5_types: 0x34
+  __TEXT.__swift5_capture: 0x180
+  __TEXT.__swift_as_entry: 0x30
   __TEXT.__swift_as_ret: 0x30
-  __TEXT.__unwind_info: 0x34e0
-  __TEXT.__eh_frame: 0x560
-  __TEXT.__objc_classname: 0x2546
-  __TEXT.__objc_methname: 0x1233f
-  __TEXT.__objc_methtype: 0x2edc
-  __TEXT.__objc_stubs: 0xd060
-  __DATA_CONST.__got: 0xde0
-  __DATA_CONST.__const: 0x1158
-  __DATA_CONST.__objc_classlist: 0xa70
+  __TEXT.__swift5_protos: 0x4
+  __TEXT.__unwind_info: 0x3570
+  __TEXT.__eh_frame: 0x5e0
+  __TEXT.__objc_classname: 0x2553
+  __TEXT.__objc_methname: 0x12436
+  __TEXT.__objc_methtype: 0x2ef3
+  __TEXT.__objc_stubs: 0xd0a0
+  __DATA_CONST.__got: 0xe00
+  __DATA_CONST.__const: 0x1140
+  __DATA_CONST.__objc_classlist: 0xa88
   __DATA_CONST.__objc_catlist: 0x98
   __DATA_CONST.__objc_protolist: 0x1f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x49d8
+  __DATA_CONST.__objc_selrefs: 0x4a08
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x568
   __DATA_CONST.__objc_arraydata: 0x9c88
-  __AUTH_CONST.__auth_got: 0xd28
-  __AUTH_CONST.__auth_ptr: 0x130
-  __AUTH_CONST.__const: 0x51d0
+  __AUTH_CONST.__auth_got: 0xd78
+  __AUTH_CONST.__auth_ptr: 0x168
+  __AUTH_CONST.__const: 0x5270
   __AUTH_CONST.__cfstring: 0xabc0
-  __AUTH_CONST.__objc_const: 0x15a40
+  __AUTH_CONST.__objc_const: 0x15b60
   __AUTH_CONST.__objc_dictobj: 0x2580
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH.__objc_data: 0x31e8
-  __AUTH.__data: 0x120
+  __AUTH.__objc_data: 0x33a0
+  __AUTH.__data: 0x180
   __DATA.__objc_ivar: 0x7b8
-  __DATA.__data: 0x1960
+  __DATA.__data: 0x19a0
   __DATA.__bss: 0x5d0
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x3948
-  __DATA_DIRTY.__data: 0x2b8
-  __DATA_DIRTY.__bss: 0x5c0
+  __DATA_DIRTY.__data: 0x278
+  __DATA_DIRTY.__bss: 0x5b0
   __DATA_DIRTY.__common: 0x28
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/DataDetectorsCore.framework/Versions/A/DataDetectorsCore
   - /System/Library/PrivateFrameworks/PhoneNumbers.framework/Versions/A/PhoneNumbers
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
+  - /System/Library/PrivateFrameworks/SymptomDiagnosticReporter.framework/Versions/A/SymptomDiagnosticReporter
   - /System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC
   - /System/Library/PrivateFrameworks/login.framework/Versions/A/login
   - /usr/lib/libMobileGestalt.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 892E0304-C7DF-3165-A1AF-E936D01A545F
-  Functions: 4717
-  Symbols:   10901
+  UUID: 0BB12E40-7277-3F21-BA1C-F5BFCFF0D11B
+  Functions: 4761
+  Symbols:   10934
   CStrings:  0
 
Symbols:
+ +[CNAuditTokenUtilities loggingIdentifierForAuditToken:]
+ +[CNAuditTokenUtilities loggingIdentifierForCurrentProcess]
+ +[CNBugCapture reportBugWithDomain:type:subType:name:value:]
+ _OBJC_CLASS_$_CNBugCapture
+ _OBJC_CLASS_$_CNClientLoggingIdentifier
+ _OBJC_CLASS_$_SDRDiagnosticReporter
+ _OBJC_CLASS_$__TtC18ContactsFoundation10BugCapture
+ _OBJC_METACLASS_$_CNBugCapture
+ _OBJC_METACLASS_$_CNClientLoggingIdentifier
+ _OBJC_METACLASS_$__TtC18ContactsFoundation10BugCapture
+ __CLASS_METHODS_CNClientLoggingIdentifier
+ __CLASS_METHODS__TtC18ContactsFoundation10BugCapture
+ __DATA_CNClientLoggingIdentifier
+ __DATA__TtC18ContactsFoundation10BugCapture
+ __INSTANCE_METHODS_CNClientLoggingIdentifier
+ __INSTANCE_METHODS__TtC18ContactsFoundation10BugCapture
+ __METACLASS_DATA_CNClientLoggingIdentifier
+ __METACLASS_DATA__TtC18ContactsFoundation10BugCapture
+ __OBJC_$_CLASS_METHODS_CNBugCapture
+ __OBJC_CLASS_RO_$_CNBugCapture
+ __OBJC_METACLASS_RO_$_CNBugCapture
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _kSymptomDiagnosticKeyEventName
+ _kSymptomDiagnosticKeyEventValue
+ _kSymptomDiagnosticKeyTimestamp
+ _kSymptomDiagnosticReplyReasonString
+ _kSymptomDiagnosticReplySuccess
+ _objc_msgSend$loggingIdentifierForAuditToken:
+ _objc_msgSend$loggingIdentifierForCurrentProcess
+ _objc_msgSend$reportBugWithDomain:type:subType:name:value:
+ _objectdestroyTm
+ _symbolic $s18ContactsFoundation23ClientLoggingIdentifierC19ProcessInfoProviderP
+ _symbolic Ieg_Sg
+ _symbolic SS_ypt
+ _symbolic _____ 18ContactsFoundation10BugCaptureC
+ _symbolic _____ 18ContactsFoundation23ClientLoggingIdentifierC
+ _symbolic _____XDXMT 18ContactsFoundation10BugCaptureC
+ _symbolic _____XMT 18ContactsFoundation10BugCaptureC
+ _symbolic _____ySS_yptG s23_ContiguousArrayStorageC
+ _symbolic _____ySSypG s18_DictionaryStorageC
+ _symbolic _____y_____ypG s18_DictionaryStorageC s11AnyHashableV
- -[CNFeatureFlags isSolariumEnabled]
- AppKitLibraryCore.frameworkLibrary
- IsSolariumEnabled.cold.1
- _IsSolariumEnabled
- ___AppKitLibraryCore_block_invoke
- ___getNSSolariumEnabledSymbolLoc_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- _audit_stringAppKit
- _getNSSolariumEnabledSymbolLoc
- _objc_msgSend$isSolariumEnabled
- getNSSolariumEnabledSymbolLoc.ptr

```
