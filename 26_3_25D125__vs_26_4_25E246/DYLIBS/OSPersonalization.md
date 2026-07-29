## OSPersonalization

> `/System/Library/PrivateFrameworks/OSPersonalization.framework/Versions/A/OSPersonalization`

```diff

 149.0.0.0.0
-  __TEXT.__text: 0x35bc8
-  __TEXT.__auth_stubs: 0xb20
-  __TEXT.__objc_methlist: 0x15fc
-  __TEXT.__const: 0x8c97
-  __TEXT.__cstring: 0x529c
-  __TEXT.__oslogstring: 0x252f
-  __TEXT.__gcc_except_tab: 0x240
-  __TEXT.__unwind_info: 0x6b8
-  __TEXT.__objc_classname: 0x21c
-  __TEXT.__objc_methname: 0x405a
-  __TEXT.__objc_methtype: 0x4f8
-  __TEXT.__objc_stubs: 0x3860
-  __DATA_CONST.__got: 0x340
-  __DATA_CONST.__const: 0xfe8
-  __DATA_CONST.__objc_classlist: 0xc0
+  __TEXT.__text: 0x38888
+  __TEXT.__auth_stubs: 0xb30
+  __TEXT.__objc_methlist: 0x16ac
+  __TEXT.__const: 0x8d5f
+  __TEXT.__cstring: 0x562b
+  __TEXT.__oslogstring: 0x277b
+  __TEXT.__gcc_except_tab: 0x5bc
+  __TEXT.__unwind_info: 0x6e8
+  __TEXT.__objc_classname: 0x233
+  __TEXT.__objc_methname: 0x4278
+  __TEXT.__objc_methtype: 0x540
+  __TEXT.__objc_stubs: 0x3a00
+  __DATA_CONST.__got: 0x350
+  __DATA_CONST.__const: 0x1110
+  __DATA_CONST.__objc_classlist: 0xc8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1048
+  __DATA_CONST.__objc_selrefs: 0x10b0
   __DATA_CONST.__objc_superrefs: 0x68
-  __AUTH_CONST.__auth_got: 0x5a0
+  __AUTH_CONST.__auth_got: 0x5a8
   __AUTH_CONST.__auth_ptr: 0x30
   __AUTH_CONST.__const: 0xa48
-  __AUTH_CONST.__cfstring: 0x3ac0
-  __AUTH_CONST.__objc_const: 0x24e0
-  __AUTH.__objc_data: 0x640
-  __DATA.__objc_ivar: 0x1cc
+  __AUTH_CONST.__cfstring: 0x3ec0
+  __AUTH_CONST.__objc_const: 0x2610
+  __AUTH.__objc_data: 0x690
+  __DATA.__objc_ivar: 0x1d8
   __DATA.__data: 0xf0
   __DATA.__bss: 0x80
   __DATA_DIRTY.__objc_data: 0x140

   - /usr/lib/libauthinstall.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpartition2_dynamic.dylib
-  UUID: 4A3FD4B9-9A1F-34A8-A673-7C44857C54F4
-  Functions: 822
-  Symbols:   2496
+  UUID: 960254C0-DFD9-3F27-AE9C-B4EC0738D715
+  Functions: 852
+  Symbols:   2604
   CStrings:  0
 
Symbols:
+ -[OSPBuildIdentity centauriEntries]
+ -[OSPBuildIdentity setCentauriEntries:]
+ -[OSPDevice centauriParameters]
+ -[OSPDevice setCentauriParameters:]
+ -[OSPPersonalizeCentauri .cxx_destruct]
+ -[OSPPersonalizeCentauri __copyBundleWithError:]
+ -[OSPPersonalizeCentauri __personalizeBundle:productionMode:securityMode:ticket:error:]
+ -[OSPPersonalizeCentauri __personalizeBundle:productionMode:securityMode:ticket:error:].cold.1
+ -[OSPPersonalizeCentauri __personalizeBundle:productionMode:securityMode:ticket:error:].cold.2
+ -[OSPPersonalizeCentauri __personalizeBundle:productionMode:securityMode:ticket:error:].cold.3
+ -[OSPPersonalizeCentauri __personalizeBundle:productionMode:securityMode:ticket:error:].cold.4
+ -[OSPPersonalizeCentauri __writeTicket:productionMode:securityMode:error:]
+ -[OSPPersonalizeCentauri __writeTicket:productionMode:securityMode:error:].cold.1
+ -[OSPPersonalizeCentauri __writeTicket:productionMode:securityMode:error:].cold.2
+ -[OSPPersonalizeCentauri _personalizeWithProductionMode:securityMode:]
+ -[OSPPersonalizeCentauri _personalizeWithProductionMode:securityMode:].cold.1
+ -[OSPPersonalizeCentauri cleanUp]
+ -[OSPPersonalizeCentauri description]
+ -[OSPPersonalizeCentauri main]
+ -[OSPPersonalizeCentauri outputManifestRoot]
+ -[OSPPersonalizeCentauri setOutputManifestRoot:]
+ GCC_except_table5
+ OBJC_IVAR_$_OSPBuildIdentity._centauriEntries
+ OBJC_IVAR_$_OSPDevice._centauriParameters
+ OBJC_IVAR_$_OSPPersonalizeCentauri._outputManifestRoot
+ _AMAuthInstallUpdaterSetInfo
+ _OBJC_CLASS_$_OSPPersonalizeCentauri
+ _OBJC_METACLASS_$_OSPPersonalizeCentauri
+ _OSPSplunkEventTicketTypeCentauri
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_9
+ __OBJC_$_INSTANCE_METHODS_OSPPersonalizeCentauri
+ __OBJC_$_INSTANCE_VARIABLES_OSPPersonalizeCentauri
+ __OBJC_$_PROP_LIST_OSPPersonalizeCentauri
+ __OBJC_CLASS_RO_$_OSPPersonalizeCentauri
+ __OBJC_METACLASS_RO_$_OSPPersonalizeCentauri
+ __oidMldsa44EcdsaP256Sha256
+ __oidMldsa44Ed25519Sha512
+ __oidMldsa44Rsa2048Pkcs15Sha256
+ __oidMldsa44Rsa2048PssSha256
+ __oidMldsa65EcdsaBrainpoolP256r1Sha512
+ __oidMldsa65EcdsaP256Sha512
+ __oidMldsa65EcdsaP384Sha512
+ __oidMldsa65Ed25519Sha512
+ __oidMldsa65Rsa3072Pkcs15Sha512
+ __oidMldsa65Rsa3072PssSha512
+ __oidMldsa65Rsa4096Pkcs15Sha512
+ __oidMldsa65Rsa4096PssSha512
+ __oidMldsa87EcdsaBrainpoolP384r1Sha512
+ __oidMldsa87EcdsaP384Sha512
+ __oidMldsa87EcdsaP521Sha512
+ __oidMldsa87Ed448Shake256
+ __oidMldsa87Rsa3072PssSha512
+ __oidMldsa87Rsa4096PssSha512
+ _kAMAuthInstallTagApUseGlobalSigning
+ _objc_msgSend$URLByAppendingPathComponent:isDirectory:
+ _objc_msgSend$__copyBundleWithError:
+ _objc_msgSend$__personalizeBundle:productionMode:securityMode:ticket:error:
+ _objc_msgSend$__writeTicket:productionMode:securityMode:error:
+ _objc_msgSend$_personalizeWithProductionMode:securityMode:
+ _objc_msgSend$centauriEntries
+ _objc_msgSend$centauriParameters
+ _objc_msgSend$outputManifestRoot
+ _objc_msgSend$removeObject:
+ _objc_msgSend$setCentauriEntries:
+ _objc_msgSend$setCentauriParameters:
+ _objc_msgSend$setOutputManifestRoot:
+ _objc_msgSend$writeToURL:options:error:
+ _objc_terminate
+ _oidMldsa44EcdsaP256Sha256
+ _oidMldsa44Ed25519Sha512
+ _oidMldsa44Rsa2048Pkcs15Sha256
+ _oidMldsa44Rsa2048PssSha256
+ _oidMldsa65EcdsaBrainpoolP256r1Sha512
+ _oidMldsa65EcdsaP256Sha512
+ _oidMldsa65EcdsaP384Sha512
+ _oidMldsa65Ed25519Sha512
+ _oidMldsa65Rsa3072Pkcs15Sha512
+ _oidMldsa65Rsa3072PssSha512
+ _oidMldsa65Rsa4096Pkcs15Sha512
+ _oidMldsa65Rsa4096PssSha512
+ _oidMldsa87EcdsaBrainpoolP384r1Sha512
+ _oidMldsa87EcdsaP384Sha512
+ _oidMldsa87EcdsaP521Sha512
+ _oidMldsa87Ed448Shake256
+ _oidMldsa87Rsa3072PssSha512
+ _oidMldsa87Rsa4096PssSha512
- _objc_retainAutoreleaseReturnValue

```
