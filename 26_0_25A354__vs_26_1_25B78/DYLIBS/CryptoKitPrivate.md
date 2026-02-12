## CryptoKitPrivate

> `/System/Library/PrivateFrameworks/CryptoKitPrivate.framework/Versions/A/CryptoKitPrivate`

```diff

-324.0.18.0.0
-  __TEXT.__text: 0x8df54
+324.40.4.0.0
+  __TEXT.__text: 0x8ee74
   __TEXT.__auth_stubs: 0x1d30
-  __TEXT.__objc_methlist: 0x994
-  __TEXT.__const: 0x4df0
+  __TEXT.__objc_methlist: 0x9e4
+  __TEXT.__const: 0x51d0
   __TEXT.__cstring: 0x2655
-  __TEXT.__swift5_typeref: 0x1546
-  __TEXT.__swift5_reflstr: 0x1d1b
+  __TEXT.__swift5_typeref: 0x1520
+  __TEXT.__swift5_reflstr: 0x1d3b
   __TEXT.__swift5_assocty: 0x2f8
-  __TEXT.__constg_swiftt: 0x205c
-  __TEXT.__swift5_fieldmd: 0x22d4
+  __TEXT.__constg_swiftt: 0x2084
+  __TEXT.__swift5_fieldmd: 0x2304
   __TEXT.__swift5_builtin: 0x140
   __TEXT.__swift5_proto: 0x28c
   __TEXT.__swift5_types: 0x290
   __TEXT.__swift5_protos: 0x2c
   __TEXT.__swift5_capture: 0x70
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__unwind_info: 0x19e8
-  __TEXT.__eh_frame: 0x4788
+  __TEXT.__unwind_info: 0x19f8
+  __TEXT.__eh_frame: 0x46b0
   __TEXT.__objc_classname: 0x1a9
-  __TEXT.__objc_methname: 0x1364
-  __TEXT.__objc_methtype: 0x4ad
-  __TEXT.__objc_stubs: 0x7e0
+  __TEXT.__objc_methname: 0x1490
+  __TEXT.__objc_methtype: 0x498
+  __TEXT.__objc_stubs: 0x840
   __DATA_CONST.__got: 0x4a8
   __DATA_CONST.__const: 0xb8
   __DATA_CONST.__objc_classlist: 0x138
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x460
+  __DATA_CONST.__objc_selrefs: 0x488
   __DATA_CONST.__objc_superrefs: 0x78
   __AUTH_CONST.__auth_got: 0xea0
   __AUTH_CONST.__auth_ptr: 0xa10
   __AUTH_CONST.__const: 0x4198
   __AUTH_CONST.__cfstring: 0x80
-  __AUTH_CONST.__objc_const: 0x21d8
+  __AUTH_CONST.__objc_const: 0x2208
   __AUTH.__objc_data: 0x1f8
   __AUTH.__data: 0x480
-  __DATA.__objc_ivar: 0x8c
-  __DATA.__data: 0x15c8
+  __DATA.__objc_ivar: 0x90
+  __DATA.__data: 0x15f0
   __DATA.__bss: 0x4980
   __DATA.__common: 0x100
-  __DATA_DIRTY.__objc_data: 0x1008
-  __DATA_DIRTY.__data: 0x1090
+  __DATA_DIRTY.__objc_data: 0x1030
+  __DATA_DIRTY.__data: 0x1048
   __DATA_DIRTY.__common: 0x18
   __DATA_DIRTY.__bss: 0x180
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 57E55A7E-C60B-3204-B038-00D32B1A12C3
-  Functions: 2121
-  Symbols:   1300
+  UUID: 33E879A5-1C5E-32E4-ADFB-9C2EB7F1FDBC
+  Functions: 2135
+  Symbols:   1303
   CStrings:  0
 
Symbols:
+ +[ATHMAwaitingActivation verifyAndGetKeyIDFromKeyCommitmentsData:numBuckets:deploymentID:]
+ -[ATHMAwaitingActivation activateWithResponseData:error:]
+ -[ATHMAwaitingActivation initWithKeyCommitmentsData:nbuckets:deploymentID:error:]
+ -[ATHMPresentation deploymentID]
+ -[ATHMTestServer initWithNumBuckets:deploymentID:error:]
+ -[ATHMTestServer respondWithRequestData:metadata:error:]
+ OBJC_IVAR_$_ATHMPresentation._deploymentID
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$getKeyIDWithKeyCommitmentsData:
+ _objc_msgSend$initWithKeyCommitmentsData:numBuckets:deploymentID:error:
+ _objc_msgSend$initWithNumBuckets:deploymentID:
+ _objc_msgSend$numBuckets
+ _objc_msgSend$verifyWithKeyCommitmentsData:numBuckets:deploymentID:
+ _symbolic _____y______y_____GG 16CryptoKitPrivate4ATHMO13TokenResponseV AA04CoreA11HashToCurveV 0aB04P256O
+ _symbolic _____y______y_____GG 16CryptoKitPrivate4ATHMO6ClientV AA04CoreA11HashToCurveV 0aB04P256O
+ _symbolic _____y______y_____GG 16CryptoKitPrivate4ATHMO6ServerV AA04CoreA11HashToCurveV 0aB04P256O
+ _symbolic _____y_____y_____GG s23_ContiguousArrayStorageC 16CryptoKitPrivate04CoreD11GroupScalarV 0dE04P256O
- +[ATHMAwaitingActivation verifyKeyCommitmentsData:]
- -[ATHMAwaitingActivation activateWithResponseData:nbuckets:error:]
- -[ATHMAwaitingActivation initWithKeyCommitmentsData:error:]
- -[ATHMTestServer initWithError:]
- -[ATHMTestServer respondWithRequestData:metadata:nbuckets:error:]
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- _objc_msgSend$initWithKeyCommitmentsData:error:
- _objc_msgSend$verifyWithKeyCommitmentsData:
- _symbolic Say_____y_____GG 16CryptoKitPrivate04CoreA11GroupScalarV 0aB04P384O
- _symbolic _____y______y_____GG 16CryptoKitPrivate4ATHMO13TokenResponseV AA04CoreA11HashToCurveV 0aB04P384O
- _symbolic _____y______y_____GG 16CryptoKitPrivate4ATHMO6ClientV AA04CoreA11HashToCurveV 0aB04P384O
- _symbolic _____y______y_____GG 16CryptoKitPrivate4ATHMO6ServerV AA04CoreA11HashToCurveV 0aB04P384O
- _symbolic _____y_____y_____GG 16CryptoKitPrivate6ProverV AA04CoreA11HashToCurveV 0aB04P384O
- _symbolic _____y_____y_____GG s23_ContiguousArrayStorageC 16CryptoKitPrivate04CoreD11GroupScalarV 0dE04P384O

```
