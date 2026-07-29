## PackageKit

> `/System/Library/PrivateFrameworks/PackageKit.framework/Versions/A/PackageKit`

```diff

-1491.80.2.0.0
-  __TEXT.__text: 0x866ec
-  __TEXT.__auth_stubs: 0x2100
-  __TEXT.__objc_methlist: 0x7844
-  __TEXT.__const: 0x330
-  __TEXT.__cstring: 0x11adf
+1491.100.13.0.0
+  __TEXT.__text: 0x86a24
+  __TEXT.__auth_stubs: 0x2110
+  __TEXT.__objc_methlist: 0x785c
+  __TEXT.__const: 0x360
   __TEXT.__constg_swiftt: 0x188
   __TEXT.__swift5_typeref: 0x7c
   __TEXT.__swift5_reflstr: 0x21
   __TEXT.__swift5_fieldmd: 0x5c
   __TEXT.__swift5_types: 0x8
-  __TEXT.__gcc_except_tab: 0x1434
+  __TEXT.__cstring: 0x11b96
+  __TEXT.__gcc_except_tab: 0x144c
   __TEXT.__oslogstring: 0x19
   __TEXT.__dof_PackageKi: 0x1ba4
-  __TEXT.__unwind_info: 0x1fa0
-  __TEXT.__eh_frame: 0x40
-  __TEXT.__objc_classname: 0x1091
-  __TEXT.__objc_methname: 0x11e01
-  __TEXT.__objc_methtype: 0x255a
-  __TEXT.__objc_stubs: 0xe000
+  __TEXT.__unwind_info: 0x2078
+  __TEXT.__objc_classname: 0x1098
+  __TEXT.__objc_methname: 0x11f08
+  __TEXT.__objc_methtype: 0x257a
+  __TEXT.__objc_stubs: 0xe020
   __DATA_CONST.__got: 0x998
-  __DATA_CONST.__const: 0xc38
+  __DATA_CONST.__const: 0xc40
   __DATA_CONST.__objc_classlist: 0x448
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4568
+  __DATA_CONST.__objc_selrefs: 0x4578
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x3a8
   __DATA_CONST.__objc_arraydata: 0x68
-  __AUTH_CONST.__auth_got: 0x1090
+  __AUTH_CONST.__auth_got: 0x1098
   __AUTH_CONST.__auth_ptr: 0x30
   __AUTH_CONST.__const: 0x17a0
-  __AUTH_CONST.__cfstring: 0xb640
-  __AUTH_CONST.__objc_const: 0xbbd8
-  __AUTH_CONST.__objc_intobj: 0x450
+  __AUTH_CONST.__cfstring: 0xb760
+  __AUTH_CONST.__objc_const: 0xbc00
+  __AUTH_CONST.__objc_intobj: 0x468
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH.__objc_data: 0x1ad8
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x9d4
+  __DATA.__objc_ivar: 0x9d8
   __DATA.__data: 0x7e0
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x180
+  __DATA.__bss: 0x178
   __DATA_DIRTY.__objc_ivar: 0x30
   __DATA_DIRTY.__objc_data: 0x1018
   __DATA_DIRTY.__data: 0x32

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: ACA62330-6D04-3864-A299-DCE781E23A52
-  Functions: 2804
-  Symbols:   7512
+  UUID: 6980813D-6493-376B-BBFF-647CD59F5ACF
+  Functions: 2807
+  Symbols:   7523
   CStrings:  0
 
Symbols:
+ +[PKBundleComponent _enumerateDirectoryWithFileDescriptor:basePath:intoArray:]
+ +[PKMutableLeopardPackage(Creation) _intendedPayloadEncodingForMinimumOSVersion:compressionHint:]
+ +[PKMutableLeopardPackage(Creation) _intendedPayloadEncodingForPackageInfo:compressionHint:]
+ -[PKFileReference validatedFileDescriptorWithOpenOptions:error:]
+ -[PKInformSystemPolicyInstallOperation initWithRequest:sandbox:analyzer:beforeScripts:]
+ -[PKPackage extractFilesInPayloadWithRelativePaths:toPath:error:]
+ OBJC_IVAR_$_PKInformSystemPolicyInstallOperation._isBeforeInstallScripts
+ _CFHashBytes
+ _PKMutablePackageOptionCompressionHint
+ _PKMutablePackageOptionDisablePayloadCompression
+ _PKProductArchiverOptionCompressionHint
+ _PKProductArchiverOptionDisablePayloadCompression
+ __75-[PKProductArchiver _writePackageAtPath:toArchive:atPath:outPackage:error:]_block_invoke.58
+ __75-[PKProductArchiver _writePackageAtPath:toArchive:atPath:outPackage:error:]_block_invoke.60
+ __86-[PKPayloadCopier _startPBlockCompressorWithEncoder:decoder:blockSize:signalWhenDone:]_block_invoke.159
+ __86-[PKPayloadCopier _startPBlockCompressorWithEncoder:decoder:blockSize:signalWhenDone:]_block_invoke_2.164
+ __OBJC_$_INSTANCE_VARIABLES_PKInformSystemPolicyInstallOperation
+ __PKPayloadCopierBOMCopierCopyFileStartedHandler_block_invoke.137
+ ___86-[PKPayloadCopier _startPBlockCompressorWithEncoder:decoder:blockSize:signalWhenDone:]_block_invoke
+ ___86-[PKPayloadCopier _startPBlockCompressorWithEncoder:decoder:blockSize:signalWhenDone:]_block_invoke_2
+ _objc_msgSend$_enumerateDirectoryWithFileDescriptor:basePath:intoArray:
+ _objc_msgSend$_intendedPayloadEncodingForMinimumOSVersion:compressionHint:
+ _objc_msgSend$_intendedPayloadEncodingForPackageInfo:compressionHint:
+ _objc_msgSend$trustPackagePayload:withDestinationTarget:withHashMap:withUserConsent:afterPreInstallScript:error:
- +[PKMutableLeopardPackage(Creation) _intendedPayloadEncodingForMinimumOSVersion:]
- +[PKMutableLeopardPackage(Creation) _intendedPayloadEncodingForPackageInfo:]
- -[PKFileReference referencesSameFileAs:]
- -[PKInformSystemPolicyInstallOperation initWithRequest:sandbox:analyzer:]
- __62-[PKPayloadCopier _startLZMABlockCompressorAndSignalWhenDone:]_block_invoke.153
- __62-[PKPayloadCopier _startLZMABlockCompressorAndSignalWhenDone:]_block_invoke_2.158
- __75-[PKProductArchiver _writePackageAtPath:toArchive:atPath:outPackage:error:]_block_invoke.51
- __75-[PKProductArchiver _writePackageAtPath:toArchive:atPath:outPackage:error:]_block_invoke.53
- __PKPayloadCopierBOMCopierCopyFileStartedHandler_block_invoke.131
- ___62-[PKPayloadCopier _startLZMABlockCompressorAndSignalWhenDone:]_block_invoke
- ___62-[PKPayloadCopier _startLZMABlockCompressorAndSignalWhenDone:]_block_invoke_2
- _objc_msgSend$_intendedPayloadEncodingForMinimumOSVersion:
- _objc_msgSend$_intendedPayloadEncodingForPackageInfo:
- _objc_msgSend$enableTransactions

```
