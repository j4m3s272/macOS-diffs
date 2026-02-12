## iCloudQuotaUI

> `/System/Library/PrivateFrameworks/iCloudQuotaUI.framework/Versions/A/iCloudQuotaUI`

```diff

-301.23.0.24.0
-  __TEXT.__text: 0xa4308
+301.23.1.6.0
+  __TEXT.__text: 0xa8f30
   __TEXT.__auth_stubs: 0x26b0
-  __TEXT.__objc_methlist: 0x1c8c
-  __TEXT.__const: 0x6754
+  __TEXT.__objc_methlist: 0x1dac
+  __TEXT.__const: 0x7a04
   __TEXT.__gcc_except_tab: 0x670
-  __TEXT.__cstring: 0x4bda
-  __TEXT.__oslogstring: 0x315b
+  __TEXT.__cstring: 0x4e7a
+  __TEXT.__oslogstring: 0x325b
   __TEXT.__dlopen_cstrs: 0x218
   __TEXT.__swift5_typeref: 0x7900
   __TEXT.__swift5_reflstr: 0x15a2
   __TEXT.__swift5_assocty: 0x948
-  __TEXT.__constg_swiftt: 0x2234
+  __TEXT.__constg_swiftt: 0x2224
   __TEXT.__swift5_fieldmd: 0x1934
   __TEXT.__swift5_capture: 0x82c
   __TEXT.__swift5_proto: 0x414

   __TEXT.__swift_as_entry: 0x90
   __TEXT.__swift_as_ret: 0x78
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__unwind_info: 0x27e8
+  __TEXT.__unwind_info: 0x2810
   __TEXT.__eh_frame: 0x1570
-  __TEXT.__objc_classname: 0x2ec
-  __TEXT.__objc_methname: 0x6224
-  __TEXT.__objc_methtype: 0xdc5
-  __TEXT.__objc_stubs: 0x49e0
-  __DATA_CONST.__got: 0xa98
-  __DATA_CONST.__const: 0x448
-  __DATA_CONST.__objc_classlist: 0x118
+  __TEXT.__objc_classname: 0x2fc
+  __TEXT.__objc_methname: 0x6461
+  __TEXT.__objc_methtype: 0xdd6
+  __TEXT.__objc_stubs: 0x4b60
+  __DATA_CONST.__got: 0xaa0
+  __DATA_CONST.__const: 0x5a0
+  __DATA_CONST.__objc_classlist: 0x120
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1b28
+  __DATA_CONST.__objc_selrefs: 0x1be0
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x58
+  __DATA_CONST.__objc_superrefs: 0x60
   __DATA_CONST.__objc_arraydata: 0x478
   __AUTH_CONST.__auth_got: 0x1368
   __AUTH_CONST.__auth_ptr: 0xc18
-  __AUTH_CONST.__const: 0x4b10
-  __AUTH_CONST.__cfstring: 0x2da0
-  __AUTH_CONST.__objc_const: 0x4ce8
+  __AUTH_CONST.__const: 0x4cd8
+  __AUTH_CONST.__cfstring: 0x2f00
+  __AUTH_CONST.__objc_const: 0x4ed0
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x398
   __AUTH_CONST.__objc_arrayobj: 0xf0
-  __AUTH.__objc_data: 0x990
-  __AUTH.__data: 0x1b20
-  __DATA.__objc_ivar: 0x1d8
-  __DATA.__data: 0x20d0
+  __AUTH.__objc_data: 0x9f0
+  __AUTH.__data: 0x1ab0
+  __DATA.__objc_ivar: 0x1e8
+  __DATA.__data: 0x20e0
   __DATA.__bss: 0x8fd0
   __DATA.__common: 0x270
-  __DATA_DIRTY.__objc_data: 0x2d0
-  __DATA_DIRTY.__data: 0x40
+  __DATA_DIRTY.__objc_data: 0x370
+  __DATA_DIRTY.__data: 0x30
   __DATA_DIRTY.__bss: 0x38
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 936A9B57-7F2E-3ADA-BEA0-C8F84ED04FDE
-  Functions: 3779
-  Symbols:   3372
+  UUID: A13887D7-63F7-30BC-A6F7-D51D579D47CE
+  Functions: 3805
+  Symbols:   3427
   CStrings:  0
 
Symbols:
+ +[ICQInAppAlert supportsSecureCoding]
+ +[ICQInAppMessage(Examples) quotaAlmostFullWithAlertForOffer:]
+ -[ICQInAppAction inAppAlert]
+ -[ICQInAppAction setInAppAlert:]
+ -[ICQInAppAlert .cxx_destruct]
+ -[ICQInAppAlert actionsForICQLinks:inOffer:]
+ -[ICQInAppAlert actions]
+ -[ICQInAppAlert description]
+ -[ICQInAppAlert encodeWithCoder:]
+ -[ICQInAppAlert initQuotaAlmostFullAlertWithUpgradeLink:]
+ -[ICQInAppAlert initWithCoder:]
+ -[ICQInAppAlert initWithOffer:alertKey:]
+ -[ICQInAppAlert initWithOffer:alertKey:].cold.1
+ -[ICQInAppAlert isEqual:]
+ -[ICQInAppAlert message]
+ -[ICQInAppAlert title]
+ -[ICQInAppAlert updateActionsWithOffer:]
+ -[ICQLinkInAppAction addAlertFromLink:offer:]
+ -[ICQLinkInAppAction performActionWithContext:].cold.1
+ OBJC_IVAR_$_ICQInAppAction._inAppAlert
+ OBJC_IVAR_$_ICQInAppAlert._actions
+ OBJC_IVAR_$_ICQInAppAlert._message
+ OBJC_IVAR_$_ICQInAppAlert._title
+ _OBJC_CLASS_$_ICQInAppAlert
+ _OBJC_CLASS_$__TtC13iCloudQuotaUI25ICQUISwiftHelperFunctions
+ _OBJC_METACLASS_$_ICQInAppAlert
+ _OBJC_METACLASS_$__TtC13iCloudQuotaUI25ICQUISwiftHelperFunctions
+ __CLASS_METHODS__TtC13iCloudQuotaUI25ICQUISwiftHelperFunctions
+ __INSTANCE_METHODS__TtC13iCloudQuotaUI25ICQUISwiftHelperFunctions
+ __OBJC_$_CLASS_METHODS_ICQInAppAlert
+ __OBJC_$_CLASS_PROP_LIST_ICQInAppAlert
+ __OBJC_$_INSTANCE_METHODS_ICQInAppAlert
+ __OBJC_$_INSTANCE_VARIABLES_ICQInAppAlert
+ __OBJC_$_PROP_LIST_ICQInAppAlert
+ __OBJC_CLASS_PROTOCOLS_$_ICQInAppAlert
+ __OBJC_CLASS_RO_$_ICQInAppAlert
+ __OBJC_METACLASS_RO_$_ICQInAppAlert
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$actionsForICQLinks:inOffer:
+ _objc_msgSend$addAlertFromLink:offer:
+ _objc_msgSend$alertSpecificationForAlertKey:
+ _objc_msgSend$inAppAlert
+ _objc_msgSend$initQuotaAlmostFullAlertWithUpgradeLink:
+ _objc_msgSend$initWithOffer:alertKey:
+ _objc_msgSend$initWithTitle:type:icqActionType:
+ _objc_msgSend$isEqualToArray:
+ _objc_msgSend$linkForButtonIndex:
+ _objc_msgSend$platformColorFromString:
+ _objc_msgSend$setInAppAlert:
+ _objc_msgSend$updateActionsWithOffer:
+ _objc_msgSend$valueForKey:
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- _objc_msgSend$colorNamed:

```
