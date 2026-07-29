## mobileactivationd

> `/usr/libexec/mobileactivationd`

```diff

-1068.80.3.0.0
-  __TEXT.__text: 0x63090
-  __TEXT.__auth_stubs: 0x1090
-  __TEXT.__objc_stubs: 0x2280
-  __TEXT.__objc_methlist: 0x864
-  __TEXT.__const: 0xdce8
-  __TEXT.__gcc_except_tab: 0x12a4
-  __TEXT.__objc_methname: 0x26c8
-  __TEXT.__oslogstring: 0x12f5
-  __TEXT.__cstring: 0xbb7e
+1076.100.28.0.0
+  __TEXT.__text: 0x64b44
+  __TEXT.__auth_stubs: 0x1100
+  __TEXT.__objc_stubs: 0x2480
+  __TEXT.__objc_methlist: 0x8ec
+  __TEXT.__const: 0xdd18
+  __TEXT.__gcc_except_tab: 0x1358
+  __TEXT.__objc_methname: 0x285c
+  __TEXT.__oslogstring: 0x13dc
+  __TEXT.__cstring: 0xc11f
   __TEXT.__objc_classname: 0x10f
-  __TEXT.__objc_methtype: 0x8db
+  __TEXT.__objc_methtype: 0x908
   __TEXT.__ustring: 0x4
-  __TEXT.__dlopen_cstrs: 0x207
-  __TEXT.__unwind_info: 0xca8
-  __DATA_CONST.__auth_got: 0x858
-  __DATA_CONST.__got: 0x408
+  __TEXT.__dlopen_cstrs: 0x267
+  __TEXT.__unwind_info: 0xda8
+  __DATA_CONST.__auth_got: 0x890
+  __DATA_CONST.__got: 0x430
   __DATA_CONST.__auth_ptr: 0x60
-  __DATA_CONST.__const: 0x5a20
-  __DATA_CONST.__cfstring: 0x9b20
+  __DATA_CONST.__const: 0x5a88
+  __DATA_CONST.__cfstring: 0xa040
   __DATA_CONST.__objc_classlist: 0x38
-  __DATA_CONST.__objc_catlist: 0x8
+  __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x28
-  __DATA_CONST.__objc_intobj: 0x210
-  __DATA_CONST.__objc_arraydata: 0x4a8
+  __DATA_CONST.__objc_intobj: 0x228
+  __DATA_CONST.__objc_arraydata: 0x4f0
   __DATA_CONST.__objc_arrayobj: 0x78
-  __DATA.__objc_const: 0xe00
-  __DATA.__objc_selrefs: 0xac8
-  __DATA.__objc_ivar: 0x84
+  __DATA.__objc_const: 0xeb8
+  __DATA.__objc_selrefs: 0xb58
+  __DATA.__objc_ivar: 0x88
   __DATA.__objc_data: 0x230
-  __DATA.__data: 0x43a
-  __DATA.__bss: 0x265
+  __DATA.__data: 0x45a
+  __DATA.__bss: 0x268
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CryptoTokenKit.framework/Versions/A/CryptoTokenKit

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbootpolicy.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: DA92C6F1-C092-3996-BD91-B6915E6032C1
-  Functions: 1301
-  Symbols:   8776
+  UUID: 61D55266-1562-3919-99D8-224C0F0F996B
+  Functions: 1428
+  Symbols:   9309
   CStrings:  0
 
Symbols:
+ +[NSString(MobileActivation) stringWithUTF8StringData:]
+ -[DeviceType is_factory_restored]
+ -[MobileActivationMacOSDaemon _deactivateDeviceWithOptions:withError:]
+ -[MobileActivationMacOSDaemon _deactivateDeviceWithOptions:withError:].cold.1
+ -[MobileActivationMacOSDaemon _deactivateDeviceWithOptions:withError:].cold.2
+ -[MobileActivationMacOSDaemon getUCRTSalvageStateWithCompletionBlock:]
+ -[NSData(MobileActivation) hexString]
+ -[NSData(MobileActivation) lastByteEqualTo:]
+ -[NSData(MobileActivation) lastByte]
+ -[NSString(MobileActivation) dataFromHexString:]
+ /AppleInternal/Library/BuildRoots/4~CKcWugC7Fq1CUPrf4tCOMUXfWA9ymJTXdYDQglQ/Library/Caches/com.apple.xbs/TemporaryDirectory.AJCkvJ/Sources/libDER/libDER/
+ /AppleInternal/Library/BuildRoots/4~CKcYugAx3Nc0IiUK3xQvaNtsYx0qlXHGASTjoTM/Library/Caches/com.apple.xbs/TemporaryDirectory.BmgmiA/Sources/CoreTrust/Source/
+ /AppleInternal/Library/BuildRoots/4~CKcdugD1DH8WMkEQwPHFKD8k3MOctCZlXQ9ev6Q/Library/Caches/com.apple.xbs/TemporaryDirectory.tEtrIE/Sources/AppleKeyStore_libs/
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/amd/libDER.a(DER_Decode.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(AppleAnchors.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(CMS.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(CTEvaluate.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(CTEvaluateBAA.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(CryptoUtils.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(DERUtils.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(X509Certificate.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(X509Chain.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(X509Policy.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libCoreTrust.a(iCDPAnchors.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libaks.a(acl_keys.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libaks.a(der_utils.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libaks.a(firebloom_hacks.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libaks.a(libaks_client.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libaks.a(libaks_internal.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.4.Internal.sdk/usr/local/lib/libaks.a(libaks_ref_key.o)
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAAASMFiOSRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAAMFiRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAASCRTRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAAUCRTRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAAVMRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/FactoryUCRTRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/GestaltHlpr.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/MobileActivationError.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/MobileActivationErrorPrivate.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/NSData+MobileActivation.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/NSDateFormatter+MobileActivation.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/NSString+MobileActivation.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/NetworkProvider.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAAASMFiOSRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAAMFiRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAASCRTRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAAUCRTRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAAVMRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAIphoneActivationPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAIphoneDeviceCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAUCRTRootCAP384PEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAUCRTRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAUCRTSubCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/RaptorActivationPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/RaptorDeviceCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/UCRTRootCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/UCRTSubCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/activationSupportMacOS.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/activation_support_shared.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/authkit.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/baa.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/baa_oids.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/bridge.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/bridge_support.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/common.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/coretrust.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/crypto.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/data_ark.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/device_tree.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/dsp.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/env.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/env_darwin.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/findmy.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/iPhoneActivationPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/iPhoneCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/iPhoneDeviceCAPEM.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/identity_support.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/keylist.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/libaks_keymanagement.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/log.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/main.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/mobileInBoxUpdater.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/mobileactivationdMacOS.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/msu_data_accessor.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/path_support_shared.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/requests.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/requests_network.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/requests_support.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/root_certificates.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/runtime_environment.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/security_keymanagement.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/signpost.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/splunk_logging.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/sysctl_.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/sysctl__darwin.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/trial.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/vm_host_support.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/vm_libavp.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/vm_support.o
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Sources/MobileActivation/certs/Activation/PROD/
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Sources/MobileActivation/certs/Activation/QA/
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Sources/MobileActivation/certs/BAA/PROD/
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Sources/MobileActivation/certs/BAA/QA/
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Sources/MobileActivation/certs/UCRT/PROD/
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Sources/MobileActivation/certs/UCRT/QA/
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Sources/MobileActivation/mobileactivationdMacOS/
+ /AppleInternal/Library/BuildRoots/4~CKclugCEvzes47YECgypZwZirE6_4wLDBreUlGA/Library/Caches/com.apple.xbs/TemporaryDirectory.Y4zjwt/Sources/MobileActivation/shared/
+ GCC_except_table52
+ GCC_except_table57
+ GCC_except_table67
+ GCC_except_table80
+ MobileInBoxUpdateLibraryCore.frameworkLibrary
+ NSData+MobileActivation.m
+ NSString+MobileActivation.m
+ OBJC_IVAR_$_DeviceType._is_factory_restored
+ _ACMContextCredentialGetPropertyEx
+ _CFPreferencesSynchronize
+ _CMSAttributeParseAppleHashAgilityV2
+ _CMSGetCertificateUsingIssuerSerialNumber
+ _CMSParseEncapsulatedContent
+ _CMSParseSignedData
+ _CTConvertAsciiHexToUint64
+ _LibCall_ACMSecContextCopyCredentialsArrayEx
+ _LibCall_ACMSecCredentialsArrayDelete
+ _LibSer_ContextCredentialGetPropertyEx_Deserialize
+ _LibSer_ContextCredentialGetPropertyEx_GetSize
+ _LibSer_ContextCredentialGetPropertyEx_Serialize
+ _MobileInBoxUpdateLibraryCore
+ _NSRangeException
+ _OBJC_CLASS_$_NSException
+ _OBJC_CLASS_$_NSLocale
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_42
+ _OUTLINED_FUNCTION_43
+ _OUTLINED_FUNCTION_47
+ _OUTLINED_FUNCTION_50
+ _OUTLINED_FUNCTION_51
+ _OUTLINED_FUNCTION_52
+ _OUTLINED_FUNCTION_53
+ _OUTLINED_FUNCTION_56
+ _OUTLINED_FUNCTION_57
+ _OUTLINED_FUNCTION_58
+ _OUTLINED_FUNCTION_59
+ _OUTLINED_FUNCTION_61
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_63
+ _OUTLINED_FUNCTION_64
+ _OUTLINED_FUNCTION_65
+ _OUTLINED_FUNCTION_66
+ _OUTLINED_FUNCTION_67
+ _OUTLINED_FUNCTION_68
+ _SALVAGE_STATE_KBB_SHARED_SERIAL
+ _SALVAGE_STATE_KBB_UNIQUE_SERIAL
+ __116-[MobileActivationMacOSDaemon _issueClientCertificateWithReferenceKey:rkData:baaCertificateType:options:completion:]_block_invoke_2.cold.1
+ __61-[MobileActivationMacOSDaemon issueUCRT:withCompletionBlock:]_block_invoke.422
+ __61-[MobileActivationMacOSDaemon issueUCRT:withCompletionBlock:]_block_invoke_2.456
+ __61-[MobileActivationMacOSDaemon issueUCRT:withCompletionBlock:]_block_invoke_2.458
+ __72-[MobileActivationMacOSDaemon createActivationInfo:withCompletionBlock:]_block_invoke.376
+ __80-[MobileActivationMacOSDaemon handleActivationInfo:options:withCompletionBlock:]_block_invoke.383
+ __95-[MobileActivationMacOSDaemon copyAttestationDictionaryWithCompletionBlock:options:completion:]_block_invoke.398
+ __96-[MobileActivationMacOSDaemon _handleActivationInfo:activationData:options:withCompletionBlock:]_block_invoke.191
+ __96-[MobileActivationMacOSDaemon _handleActivationInfo:activationData:options:withCompletionBlock:]_block_invoke.202
+ __96-[MobileActivationMacOSDaemon _handleActivationInfo:activationData:options:withCompletionBlock:]_block_invoke_2.203
+ __MergedGlobals
+ __OBJC_$_CATEGORY_CLASS_METHODS_NSString_$_MobileActivation
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSData_$_MobileActivation
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSString_$_MobileActivation
+ __OBJC_$_CATEGORY_NSData_$_MobileActivation
+ __OBJC_$_CATEGORY_NSString_$_MobileActivation
+ ___70-[MobileActivationMacOSDaemon getUCRTSalvageStateWithCompletionBlock:]_block_invoke
+ ___MobileInBoxUpdateLibraryCore_block_invoke
+ ___block_descriptor_111_e8_32s40s48s56s64s72s80bs88r96r_e5_v8?0l
+ ___block_descriptor_127_e8_32s40s48s56s64s72s80s88s96bs104r112r_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56s64s72s80b88r96r
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96b104r112r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88r96r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104r112r
+ ___getMIBUClientClass_block_invoke
+ __block_descriptor_tmp.170
+ __block_literal_global.172
+ __block_literal_global.194
+ __block_literal_global.4
+ __block_literal_global.420
+ __block_literal_global.452
+ __block_literal_global.460
+ __getMIBUClientClass_block_invoke.cold.1
+ __getMIBUClientClass_block_invoke.cold.2
+ __scheduleXPCActivity_block_invoke.22
+ __scheduleXPCActivity_block_invoke.28
+ __scheduleXPCActivity_block_invoke_2.29
+ __scheduleXPCActivity_block_invoke_2.29.cold.1
+ _audit_stringMobileInBoxUpdate
+ _copySalvageState
+ _deactivationRequiredForSalavagedDevice
+ _envCopyString
+ _envCopyStringDarwin
+ _envSetGlobalInterface
+ _gEnvInterface
+ _gSysctlInterface
+ _geteuid
+ _isRunningAsRoot
+ _isRunningInPalletUpdateMode
+ _isRunningInRecoveryFromEnv
+ _isRunningInRecoveryFromSysctl
+ _is_factory_restored
+ _kCFPreferencesAnyUser
+ _kCFPreferencesCurrentHost
+ _kMACertifySBOverrideURL
+ _kMACertifySessionOverrideURL
+ _kMADeviceRegionCountryCode
+ _kMADeviceRegionRegionInfo
+ _kMADeviceRegionSoftwareBehaviors
+ _kMAIsFactoryRestoredOverride
+ _kMAIsInPalletUpdateModeOverride
+ _kMAOptionsBAAMatterSubjectDN
+ _kMAOptionsBAAMatterSubjectDNAppleHome
+ _kMAOptionsBAAMatterSubjectDNAppleKeychain
+ _kMAOptionsBAAOIDMatterSubjectDN
+ _kMAOptionsRebootAfterDeactivation
+ _kMARuntimeEnvironmentOSEnvironmentRecoveryValue
+ _kMARuntimeEnvironmentOSEnvironmentSysctlKey
+ _kMAShiptoCountryCode
+ _kMAUCRTSLVGDate
+ _kMAUCRTSLVGState
+ _kMAUCRTSLVGStateKBBSharedSerial
+ _kMAUCRTSLVGStateKBBUniqueSerial
+ _kMAUCRTSLVGStateKGB
+ _kMAUCRTSLVGStateUnavailable
+ _objc_autorelease
+ _objc_initWeak
+ _objc_msgSend$_deactivateDeviceWithOptions:withError:
+ _objc_msgSend$appendBytes:length:
+ _objc_msgSend$dataWithCapacity:
+ _objc_msgSend$dateFromString:
+ _objc_msgSend$dictionary
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$intValue
+ _objc_msgSend$isInPalletUpdateMode:
+ _objc_msgSend$is_factory_restored
+ _objc_msgSend$lastByte
+ _objc_msgSend$lastByteEqualTo:
+ _objc_msgSend$localeWithLocaleIdentifier:
+ _objc_msgSend$raise:format:
+ _objc_msgSend$setDateFormat:
+ _objc_msgSend$setLocale:
+ _objc_msgSend$stringWithUTF8StringData:
+ _os_unfair_lock_lock
+ _os_unfair_lock_unlock
+ _readUserDefaults
+ _reboot3
+ _removeUserDefaults
+ _salvagedFlagSetInCertificate
+ _strtoul
+ _synchronizeUserDefaults
+ _sysctlCopyData
+ _sysctlCopyDataDarwin
+ _sysctlSetGlobalInterface
+ _writeUserDefaults
+ env.m
+ env_darwin.m
+ getMIBUClientClass.softClass
+ isRunningInPalletUpdateMode.cold.1
+ mobileInBoxUpdater.m
+ runtime_environment.m
+ sysctl_.m
+ sysctl__darwin.m
- -[MobileActivationMacOSDaemon deactivateDeviceWithOptions:completion:].cold.1
- /AppleInternal/Library/BuildRoots/4~CG9ougCLx6gJB-FkfaPFHDBRrHDiCJBn_mpHKhQ/Library/Caches/com.apple.xbs/Sources/libDER/libDER/
- /AppleInternal/Library/BuildRoots/4~CG9pugCJvWX6EXIFXTKg2JZJADgBcsXnsMQO2oQ/Library/Caches/com.apple.xbs/Sources/CoreTrust/Source/
- /AppleInternal/Library/BuildRoots/4~CHK8ugDZwyAqHl-3QEeGGlLERnKM36j5j21jJgU/Library/Caches/com.apple.xbs/Sources/AppleKeyStore_libs/
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/amd/libDER.a(DER_Decode.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(AppleAnchors.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(CMS.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(CTEvaluate.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(CTEvaluateBAA.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(CryptoUtils.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(DERUtils.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(X509Certificate.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(X509Chain.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(X509Policy.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libCoreTrust.a(iCDPAnchors.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libaks.a(acl_keys.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libaks.a(der_utils.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libaks.a(firebloom_hacks.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libaks.a(libaks_client.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libaks.a(libaks_internal.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.3.Internal.sdk/usr/local/lib/libaks.a(libaks_ref_key.o)
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAAASMFiOSRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAAMFiRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAASCRTRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAAUCRTRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/BAAVMRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/FactoryUCRTRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/GestaltHlpr.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/MobileActivationError.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/MobileActivationErrorPrivate.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/NSDateFormatter+MobileActivation.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/NetworkProvider.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAAASMFiOSRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAAMFiRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAASCRTRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAAUCRTRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QABAAVMRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAIphoneActivationPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAIphoneDeviceCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAUCRTRootCAP384PEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAUCRTRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/QAUCRTSubCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/RaptorActivationPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/RaptorDeviceCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/UCRTRootCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/UCRTSubCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/activationSupportMacOS.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/activation_support_shared.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/authkit.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/baa.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/baa_oids.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/bridge.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/bridge_support.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/common.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/coretrust.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/crypto.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/data_ark.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/device_tree.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/dsp.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/findmy.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/iPhoneActivationPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/iPhoneCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/iPhoneDeviceCAPEM.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/identity_support.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/keylist.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/libaks_keymanagement.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/log.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/main.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/mobileactivationdMacOS.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/msu_data_accessor.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/path_support_shared.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/requests.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/requests_network.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/requests_support.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/root_certificates.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/security_keymanagement.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/signpost.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/splunk_logging.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/trial.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/vm_host_support.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/vm_libavp.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Binaries/MobileActivation/install/TempContent/Objects/MobileActivation.build/mobileactivationdMacOS.build/Objects-normal/arm64e/vm_support.o
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Sources/MobileActivation/certs/Activation/PROD/
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Sources/MobileActivation/certs/Activation/QA/
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Sources/MobileActivation/certs/BAA/PROD/
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Sources/MobileActivation/certs/BAA/QA/
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Sources/MobileActivation/certs/UCRT/PROD/
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Sources/MobileActivation/certs/UCRT/QA/
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Sources/MobileActivation/mobileactivationdMacOS/
- /AppleInternal/Library/BuildRoots/4~CHK9ugCqMmgfZz51RsAhZ7xa1GBJmvi8Bufjat4/Library/Caches/com.apple.xbs/Sources/MobileActivation/shared/
- GCC_except_table49
- GCC_except_table5
- GCC_except_table54
- GCC_except_table64
- GCC_except_table75
- __61-[MobileActivationMacOSDaemon issueUCRT:withCompletionBlock:]_block_invoke.410
- __61-[MobileActivationMacOSDaemon issueUCRT:withCompletionBlock:]_block_invoke_2.444
- __61-[MobileActivationMacOSDaemon issueUCRT:withCompletionBlock:]_block_invoke_2.446
- __72-[MobileActivationMacOSDaemon createActivationInfo:withCompletionBlock:]_block_invoke.355
- __80-[MobileActivationMacOSDaemon handleActivationInfo:options:withCompletionBlock:]_block_invoke.362
- __95-[MobileActivationMacOSDaemon copyAttestationDictionaryWithCompletionBlock:options:completion:]_block_invoke.389
- __96-[MobileActivationMacOSDaemon _handleActivationInfo:activationData:options:withCompletionBlock:]_block_invoke.190
- __96-[MobileActivationMacOSDaemon _handleActivationInfo:activationData:options:withCompletionBlock:]_block_invoke.201
- __96-[MobileActivationMacOSDaemon _handleActivationInfo:activationData:options:withCompletionBlock:]_block_invoke_2.202
- ___block_descriptor_103_e8_32s40s48s56s64s72s80bs88r_e5_v8?0l
- ___block_descriptor_119_e8_32s40s48s56s64s72s80s88s96bs104r_e5_v8?0l
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96b104r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104r
- ___isRunningInRecovery_block_invoke
- __block_descriptor_tmp.159
- __block_literal_global.161
- __block_literal_global.193
- __block_literal_global.3
- __block_literal_global.396
- __block_literal_global.428
- __block_literal_global.436
- __connect
- __initialized
- __scheduleXPCActivity_block_invoke.19
- __scheduleXPCActivity_block_invoke.25
- __scheduleXPCActivity_block_invoke_2.26
- __scheduleXPCActivity_block_invoke_2.26.cold.1
- _kMAManufacturingData
- _kMAManufacturingDataCountryCode
- _kMARegionDataForGestaltCountryCode
- _kMARegionDataForGestaltRegionInfo
- _kMARegionDataForGestaltSotwareBehaviors
- _objc_retainAutoreleaseReturnValue
- isRunningInRecovery.cold.1
- isRunningInRecovery.onceToken
- isRunningInRecovery.retval

```
