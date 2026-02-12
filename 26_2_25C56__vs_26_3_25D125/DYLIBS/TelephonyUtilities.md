## TelephonyUtilities

> `/System/Library/PrivateFrameworks/TelephonyUtilities.framework/Versions/A/TelephonyUtilities`

```diff

-1576.300.31.1.1
-  __TEXT.__text: 0x1830f4
+1576.400.41.0.0
+  __TEXT.__text: 0x1836b0
   __TEXT.__auth_stubs: 0x1e90
-  __TEXT.__objc_methlist: 0x1a648
-  __TEXT.__cstring: 0x11ad8
+  __TEXT.__objc_methlist: 0x1a670
+  __TEXT.__cstring: 0x11b38
   __TEXT.__const: 0x1208
-  __TEXT.__oslogstring: 0x117c2
+  __TEXT.__oslogstring: 0x11842
   __TEXT.__gcc_except_tab: 0x1518
   __TEXT.__ustring: 0xde
   __TEXT.__dlopen_cstrs: 0x535

   __TEXT.__swift_as_ret: 0x84
   __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x5810
+  __TEXT.__unwind_info: 0x5820
   __TEXT.__eh_frame: 0x1378
   __TEXT.__objc_classname: 0x27f0
-  __TEXT.__objc_methname: 0x3c45f
+  __TEXT.__objc_methname: 0x3c4c6
   __TEXT.__objc_methtype: 0x8327
-  __TEXT.__objc_stubs: 0x20900
+  __TEXT.__objc_stubs: 0x20960
   __DATA_CONST.__got: 0xdd0
-  __DATA_CONST.__const: 0x18c0
+  __DATA_CONST.__const: 0x18c8
   __DATA_CONST.__objc_classlist: 0x838
   __DATA_CONST.__objc_catlist: 0xb8
   __DATA_CONST.__objc_protolist: 0x428
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xaf18
+  __DATA_CONST.__objc_selrefs: 0xaf30
   __DATA_CONST.__objc_protorefs: 0x108
   __DATA_CONST.__objc_superrefs: 0x6c0
   __DATA_CONST.__objc_arraydata: 0x6f8
   __AUTH_CONST.__auth_got: 0xf58
   __AUTH_CONST.__auth_ptr: 0x338
   __AUTH_CONST.__const: 0x4a50
-  __AUTH_CONST.__cfstring: 0x11aa0
-  __AUTH_CONST.__objc_const: 0x28678
+  __AUTH_CONST.__cfstring: 0x11b20
+  __AUTH_CONST.__objc_const: 0x286a8
   __AUTH_CONST.__objc_intobj: 0x300
   __AUTH_CONST.__objc_arrayobj: 0x228
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH.__objc_data: 0x2010
   __AUTH.__data: 0x588
-  __DATA.__objc_ivar: 0x1808
+  __DATA.__objc_ivar: 0x180c
   __DATA.__data: 0x3438
   __DATA.__bss: 0x1230
   __DATA.__common: 0x28

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 80B919BF-CC64-3119-B721-F8CA81623CCF
-  Functions: 9906
-  Symbols:   20206
+  UUID: FAD6628E-5063-3023-B191-659E83C0E0BE
+  Functions: 9913
+  Symbols:   20218
   CStrings:  0
 
Symbols:
+ -[TUCall canAnswerCall]
+ -[TUCall setCanAnswerCall:]
+ -[TUCallNotificationManager canAnswerCallChangedForCall:]
+ -[TUFeatureFlags isSameWiFiNetworkPingCheckEnabled]
+ -[TUProxyCall setCanAnswerCall:]
+ OBJC_IVAR_$_TUCall._canAnswerCall
+ _OBJC_$_CLASS_PROP_LIST_TUFeatureFlags.638
+ _OBJC_$_PROP_LIST_TUFeatureFlags.642
+ _TUCallCanAnswerCallChangedNotification
+ _TUIsSameWiFiNetworkPingCheckEnabled
+ __64-[TUProxyCall remoteVideoClient:remoteVideoAttributesDidChange:]_block_invoke.69
+ __65-[TUProxyCall remoteVideoClient:remoteScreenAttributesDidChange:]_block_invoke.68
+ __83-[TUCall initWithUniqueProxyIdentifier:endpointOnCurrentDevice:notificationCenter:]_block_invoke.268
+ ___32-[TUProxyCall setCanAnswerCall:]_block_invoke
+ ___32-[TUProxyCall setCanAnswerCall:]_block_invoke_2
+ ___block_descriptor_786_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s136s144s152s160s168s176s184s192s200s208s216s224s232s240s248s256s264s272s280s288s296s304s312s320s328s336s344s352s360s368s376s_e5_v8?0l
+ __block_literal_global.2013
+ __block_literal_global.2019
+ __block_literal_global.366
+ _objc_msgSend$canAnswerCall
+ _objc_msgSend$canAnswerCallChangedForCall:
+ _objc_msgSend$isSameWiFiNetworkPingCheckEnabled
- -[TUFeatureFlags sharePlayWithAirplayEnabled]
- _OBJC_$_CLASS_PROP_LIST_TUFeatureFlags.639
- _OBJC_$_PROP_LIST_TUFeatureFlags.643
- __64-[TUProxyCall remoteVideoClient:remoteVideoAttributesDidChange:]_block_invoke.64
- __65-[TUProxyCall remoteVideoClient:remoteScreenAttributesDidChange:]_block_invoke.63
- __83-[TUCall initWithUniqueProxyIdentifier:endpointOnCurrentDevice:notificationCenter:]_block_invoke.265
- ___block_descriptor_784_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s136s144s152s160s168s176s184s192s200s208s216s224s232s240s248s256s264s272s280s288s296s304s312s320s328s336s344s352s360s368s376s_e5_v8?0l
- __block_literal_global.1999
- __block_literal_global.2005
- __block_literal_global.268
- __block_literal_global.363

```
