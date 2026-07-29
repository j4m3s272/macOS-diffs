## FindMyDevice

> `/System/Library/PrivateFrameworks/FindMyDevice.framework/Versions/A/FindMyDevice`

```diff

-455.23.11.19.3
-  __TEXT.__text: 0x16edc
-  __TEXT.__auth_stubs: 0x300
-  __TEXT.__objc_methlist: 0x1a84
-  __TEXT.__cstring: 0x38f1
-  __TEXT.__const: 0xc0
-  __TEXT.__gcc_except_tab: 0x2c4
-  __TEXT.__oslogstring: 0x16b5
-  __TEXT.__unwind_info: 0x558
-  __TEXT.__objc_classname: 0x49a
-  __TEXT.__objc_methname: 0x3a32
-  __TEXT.__objc_methtype: 0xb24
-  __TEXT.__objc_stubs: 0x28a0
-  __DATA_CONST.__got: 0x130
-  __DATA_CONST.__const: 0xcb8
-  __DATA_CONST.__objc_classlist: 0xd0
+455.24.7.18.33
+  __TEXT.__text: 0x17198
+  __TEXT.__auth_stubs: 0x2f0
+  __TEXT.__objc_methlist: 0x1b6c
+  __TEXT.__cstring: 0x394b
+  __TEXT.__const: 0xc8
+  __TEXT.__gcc_except_tab: 0x2c0
+  __TEXT.__oslogstring: 0x17a1
+  __TEXT.__unwind_info: 0x6e0
+  __TEXT.__objc_classname: 0x4d1
+  __TEXT.__objc_methname: 0x3b87
+  __TEXT.__objc_methtype: 0xb26
+  __TEXT.__objc_stubs: 0x29c0
+  __DATA_CONST.__got: 0x138
+  __DATA_CONST.__const: 0xcf0
+  __DATA_CONST.__objc_classlist: 0xe0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe08
+  __DATA_CONST.__objc_selrefs: 0xe60
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0xb0
-  __AUTH_CONST.__auth_got: 0x190
+  __AUTH_CONST.__auth_got: 0x188
   __AUTH_CONST.__const: 0x980
-  __AUTH_CONST.__cfstring: 0x3e40
-  __AUTH_CONST.__objc_const: 0x4740
+  __AUTH_CONST.__cfstring: 0x3f00
+  __AUTH_CONST.__objc_const: 0x4a90
   __AUTH_CONST.__objc_intobj: 0x48
-  __AUTH.__objc_data: 0x5a0
-  __DATA.__objc_ivar: 0x194
+  __AUTH.__objc_data: 0x640
+  __DATA.__objc_ivar: 0x19c
   __DATA.__data: 0x8b8
   __DATA.__common: 0x8
   __DATA.__bss: 0xf8

   - /System/Library/PrivateFrameworks/InternationalSupport.framework/Versions/A/InternationalSupport
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F26DE403-88C3-3450-B672-1F007890EB8F
-  Functions: 679
-  Symbols:   2212
+  UUID: 7ECC33D8-B38D-39AC-BDE9-6B89F01D74C7
+  Functions: 698
+  Symbols:   2283
   CStrings:  0
 
Symbols:
+ +[FMDRepairDevice objectForThisDevice]
+ +[FMDRepairDeviceLookupContext fromDevices:]
+ +[FMDRepairDeviceLookupContext supportsSecureCoding]
+ +[FMDRepairDeviceLookupResult supportsSecureCoding]
+ -[FMDFMMAccountInfo fmRegion]
+ -[FMDFMMAccountInfo setFmRegion:]
+ -[FMDFMMManager enableRepairWithContext:completion:]
+ -[FMDFMMManager getRepairStateWithContext:reply:]
+ -[FMDRepairDeviceLookupContext devicesToLookUp]
+ -[FMDRepairDeviceLookupContext encodeWithCoder:]
+ -[FMDRepairDeviceLookupContext initWithCoder:]
+ -[FMDRepairDeviceLookupResult devicesInRepairMode]
+ -[FMDRepairDeviceLookupResult encodeWithCoder:]
+ -[FMDRepairDeviceLookupResult initWithCoder:]
+ -[FMNSXPCConnection _cachedRemoteObjectProxy]
+ -[FMNSXPCConnection set_cachedRemoteObjectProxy:]
+ OBJC_IVAR_$_FMDFMMAccountInfo._fmRegion
+ OBJC_IVAR_$_FMNSXPCConnection.__cachedRemoteObjectProxy
+ _OBJC_CLASS_$_FMDRepairDeviceLookupContext
+ _OBJC_CLASS_$_FMDRepairDeviceLookupResult
+ _OBJC_METACLASS_$_FMDRepairDeviceLookupContext
+ _OBJC_METACLASS_$_FMDRepairDeviceLookupResult
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __56-[FMDSharedConfiguration forceDownloadWithLocale:reply:]_block_invoke.121
+ __OBJC_$_CLASS_METHODS_FMDRepairDeviceLookupContext
+ __OBJC_$_CLASS_METHODS_FMDRepairDeviceLookupResult
+ __OBJC_$_CLASS_PROP_LIST_FMDRepairDeviceLookupContext
+ __OBJC_$_CLASS_PROP_LIST_FMDRepairDeviceLookupResult
+ __OBJC_$_INSTANCE_METHODS_FMDRepairDeviceLookupContext
+ __OBJC_$_INSTANCE_METHODS_FMDRepairDeviceLookupResult
+ __OBJC_$_PROP_LIST_FMDRepairDeviceLookupContext
+ __OBJC_$_PROP_LIST_FMDRepairDeviceLookupResult
+ __OBJC_CLASS_PROTOCOLS_$_FMDRepairDeviceLookupContext
+ __OBJC_CLASS_PROTOCOLS_$_FMDRepairDeviceLookupResult
+ __OBJC_CLASS_RO_$_FMDRepairDeviceLookupContext
+ __OBJC_CLASS_RO_$_FMDRepairDeviceLookupResult
+ __OBJC_METACLASS_RO_$_FMDRepairDeviceLookupContext
+ __OBJC_METACLASS_RO_$_FMDRepairDeviceLookupResult
+ ___NSArray0__struct
+ _kFMDAccountDataclassPropFMRegionKey
+ _kFMDCoreFollowUpRepairTimestampKey
+ _kFMDFMMAdditionalAccountInfoFMRegionKey
+ _kFMDRepairIntentCommandKey
+ _kFMDRepairIntentCommandRepair
+ _kFMDRepairIntentCommandRepairTeardown
+ _kFMDRepairIntentDeviceKey
+ _objc_msgSend$_cachedRemoteObjectProxy
+ _objc_msgSend$compare:
+ _objc_msgSend$expiryDateWithContents:
+ _objc_msgSend$fmRegion
+ _objc_msgSend$forceDownloadWithReply:
+ _objc_msgSend$initWithClientIdentifier:isThisDevice:
+ _objc_msgSend$now
+ _objc_msgSend$setFmRegion:
+ _objc_msgSend$set_cachedRemoteObjectProxy:
- __51-[FMDSharedConfiguration downloadWithLocale:reply:]_block_invoke.118
- ___56-[FMDSharedConfiguration forceDownloadWithLocale:reply:]_block_invoke_2
- _objc_retainAutoreleaseReturnValue

```
