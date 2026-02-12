## CarPlay

> `/System/iOSSupport/System/Library/Frameworks/CarPlay.framework/Versions/A/CarPlay`

```diff

-488.18.3.2.1
-  __TEXT.__text: 0x44ed4
+488.29.1.0.0
+  __TEXT.__text: 0x46108
   __TEXT.__auth_stubs: 0x980
-  __TEXT.__objc_methlist: 0x7088
-  __TEXT.__const: 0x2ca
-  __TEXT.__cstring: 0x403b
-  __TEXT.__oslogstring: 0x179b
+  __TEXT.__objc_methlist: 0x7280
+  __TEXT.__const: 0x2da
+  __TEXT.__cstring: 0x431b
+  __TEXT.__oslogstring: 0x184e
   __TEXT.__gcc_except_tab: 0x660
-  __TEXT.__constg_swiftt: 0xcc
+  __TEXT.__constg_swiftt: 0xf4
   __TEXT.__swift5_typeref: 0x4f
-  __TEXT.__swift5_reflstr: 0x43
-  __TEXT.__swift5_fieldmd: 0x40
+  __TEXT.__swift5_reflstr: 0x6c
+  __TEXT.__swift5_fieldmd: 0x4c
   __TEXT.__swift5_proto: 0x4
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0x16d8
-  __TEXT.__objc_classname: 0xf71
-  __TEXT.__objc_methname: 0xdfa9
-  __TEXT.__objc_methtype: 0x226c
-  __TEXT.__objc_stubs: 0x8060
-  __DATA_CONST.__got: 0x578
-  __DATA_CONST.__const: 0x1a28
-  __DATA_CONST.__objc_classlist: 0x350
+  __TEXT.__unwind_info: 0x16e8
+  __TEXT.__objc_classname: 0xf89
+  __TEXT.__objc_methname: 0xe5af
+  __TEXT.__objc_methtype: 0x22f0
+  __TEXT.__objc_stubs: 0x82e0
+  __DATA_CONST.__got: 0x580
+  __DATA_CONST.__const: 0x1a68
+  __DATA_CONST.__objc_classlist: 0x358
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x200
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2e78
+  __DATA_CONST.__objc_selrefs: 0x2f88
   __DATA_CONST.__objc_protorefs: 0xf8
-  __DATA_CONST.__objc_superrefs: 0x2a0
+  __DATA_CONST.__objc_superrefs: 0x2a8
   __AUTH_CONST.__auth_got: 0x4d0
   __AUTH_CONST.__auth_ptr: 0x30
   __AUTH_CONST.__const: 0x7a1
-  __AUTH_CONST.__cfstring: 0x3f80
-  __AUTH_CONST.__objc_const: 0x1a720
+  __AUTH_CONST.__cfstring: 0x40e0
+  __AUTH_CONST.__objc_const: 0x1ab28
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x1b00
-  __AUTH.__data: 0x160
-  __DATA.__objc_ivar: 0x7c0
+  __AUTH.__objc_data: 0x1b50
+  __AUTH.__data: 0x190
+  __DATA.__objc_ivar: 0x7e4
   __DATA.__data: 0x17b0
   __DATA.__bss: 0x2b0
   __DATA.__common: 0x20

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: C14E5850-D3AB-323A-A199-2AB99028FE8B
-  Functions: 2396
-  Symbols:   6584
+  UUID: 9A5B1C80-68BA-3302-9E70-A6EBB3288BE8
+  Functions: 2444
+  Symbols:   6674
   CStrings:  0
 
Symbols:
+ -[CPNavigationManager navigatingCount]
+ -[CPNavigationManager navigationAidedDrivingActive]
+ -[CPNavigationManager routeSharingUserEnabled]
+ -[CPNavigationManager routeSharingVehicleEnabled]
+ -[CPNavigationManager routeSource]
+ -[CPNavigationManager setNavigatingCount:]
+ -[CPNavigationManager setSystemInfo:]
+ -[CPNavigationManager systemInfo]
+ -[CPNavigationManager userRouteSharingStatus]
+ -[CPNavigationManager vehicleStateManager:didUpdateNavigationAidedDrivingActive:]
+ -[CPNavigationManager vehicleStateManager:didUpdateRouteSharingActive:]
+ -[CPNavigationManager vehicleStateManager:didUpdateRouteSharingActive:].cold.1
+ -[CPNavigationManager vehicleStateManager:didUpdateRouteSharingUserEnabled:]
+ -[CPNavigationManager vehicleStateManager:didUpdateRouteSharingUserEnabled:].cold.1
+ -[CPNavigationManager vehicleStateManager:didUpdateRouteSharingVehicleEnabled:]
+ -[CPNavigationManager vehicleStateManager:didUpdateRouteSharingVehicleEnabled:].cold.1
+ -[CPNavigationManager vehicleStateManager:didUpdateRouteSource:]
+ -[CPNavigationManager vehicleStateManager:didUpdateRouteSource:].cold.1
+ -[CPNavigationManager vehicleStateManager:didUpdateSystemInfo:]
+ -[CPNavigationManager vehicleStateManager:didUpdateSystemInfo:].cold.1
+ -[CPNavigationSystemInfo .cxx_destruct]
+ -[CPNavigationSystemInfo brand]
+ -[CPNavigationSystemInfo initWithModel:brand:manufacturer:navigationName:nadFeatureLongName:nadFeatureShortName:]
+ -[CPNavigationSystemInfo manufacturer]
+ -[CPNavigationSystemInfo model]
+ -[CPNavigationSystemInfo name]
+ -[CPNavigationSystemInfo navigationAidedDrivingFeatureName]
+ -[CPNavigationSystemInfo navigationAidedDrivingFeatureShortName]
+ -[CPNavigationSystemInfo navigationName]
+ -[CPNavigationSystemInfo(SwiftRouteBridge) initWithBridge:]
+ -[CPRouteInfo routeLineUnavailableForRegion]
+ -[CPRouteInfo setRouteLineUnavailableForRegion:]
+ OBJC_IVAR_$_CPNavigationManager._navigatingCount
+ OBJC_IVAR_$_CPNavigationManager._navigationAidedDrivingActive
+ OBJC_IVAR_$_CPNavigationManager._systemInfo
+ OBJC_IVAR_$_CPNavigationSystemInfo._brand
+ OBJC_IVAR_$_CPNavigationSystemInfo._manufacturer
+ OBJC_IVAR_$_CPNavigationSystemInfo._model
+ OBJC_IVAR_$_CPNavigationSystemInfo._navigationAidedDrivingFeatureName
+ OBJC_IVAR_$_CPNavigationSystemInfo._navigationAidedDrivingFeatureShortName
+ OBJC_IVAR_$_CPNavigationSystemInfo._navigationName
+ OBJC_IVAR_$_CPRouteInfo._routeLineUnavailableForRegion
+ _$s7CarPlay17RouteSharingStateC11userEnabledSbvMTq
+ _$s7CarPlay17RouteSharingStateC11userEnabledSbvsTq
+ _$s7CarPlay17RouteSharingStateC29routeLineUnavailableForRegionSbvMTq
+ _$s7CarPlay17RouteSharingStateC29routeLineUnavailableForRegionSbvW
+ _$s7CarPlay17RouteSharingStateC29routeLineUnavailableForRegionSbvgTq
+ _$s7CarPlay17RouteSharingStateC29routeLineUnavailableForRegionSbvpWvd
+ _$s7CarPlay17RouteSharingStateC29routeLineUnavailableForRegionSbvsTq
+ _$sSo21CPVehicleStateManagerC7CarPlayE10clearRoute33_8CF23B4C98753B3B7E23CE4A41E0DBB4LLyyFTf4d_n
+ _$sSo21CPVehicleStateManagerC7CarPlayE10systemInfoSo024CPBridgeNavigationSystemG0_pSgvgTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE11routeSourceSo013CPBridgeRouteG0VvgTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE15clearNavigation33_8CF23B4C98753B3B7E23CE4A41E0DBB4LLyyFTf4d_n
+ _$sSo21CPVehicleStateManagerC7CarPlayE15clearNavigation33_8CF23B4C98753B3B7E23CE4A41E0DBB4LLyyFTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE18routeSharingActiveSbvgTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE23routeSharingUserEnabledSbvgTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE26routeSharingVehicleEnabledSbvgTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE29routeLineUnavailableForRegionSbvgTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE29routeLineUnavailableForRegionSbvsTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE30willReleaseNavigationOwnership9lastOwnerySb_tF
+ _$sSo21CPVehicleStateManagerC7CarPlayE30willReleaseNavigationOwnership9lastOwnerySb_tFTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE31didUpdateUserRouteSharingStatusyyFTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE35setupInvalidateClearNavigationBatch33_8CF23B4C98753B3B7E23CE4A41E0DBB4LLyyFTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE4send08guidanceB0ySo016CPBridgeGuidanceB0V_tFTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE4send13rerouteReasonySo015CPBridgeRerouteH0V_tFTo
+ _$sSo21CPVehicleStateManagerC7CarPlayE4send9routeLineySo013CPBridgeRouteH0_pSg_tFTo
+ _NSStringFromCPRouteSource
+ _OBJC_CLASS_$_CPNavigationSystemInfo
+ _OBJC_METACLASS_$_CPNavigationSystemInfo
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __51-[CPNavigationManager initWithIdentifier:delegate:]_block_invoke.103
+ __51-[CPNavigationManager initWithIdentifier:delegate:]_block_invoke.103.cold.1
+ __51-[CPNavigationManager initWithIdentifier:delegate:]_block_invoke.96
+ __51-[CPNavigationManager initWithIdentifier:delegate:]_block_invoke.96.cold.1
+ __OBJC_$_INSTANCE_METHODS_CPNavigationSystemInfo(SwiftRouteBridge)
+ __OBJC_$_INSTANCE_VARIABLES_CPNavigationSystemInfo
+ __OBJC_$_PROP_LIST_CPNavigationSystemInfo
+ __OBJC_CLASS_RO_$_CPNavigationSystemInfo
+ __OBJC_METACLASS_RO_$_CPNavigationSystemInfo
+ __block_literal_global.119
+ __block_literal_global.122
+ __block_literal_global.126
+ __block_literal_global.128
+ _objc_msgSend$brand
+ _objc_msgSend$cpBridgedBrand
+ _objc_msgSend$cpBridgedNavigationName
+ _objc_msgSend$didUpdateNavigationAidedDrivingActive:
+ _objc_msgSend$didUpdateRouteSharingUserEnabled:
+ _objc_msgSend$didUpdateRouteSharingVehicleEnabled:
+ _objc_msgSend$didUpdateRouteSource:
+ _objc_msgSend$didUpdateSystemInfo:
+ _objc_msgSend$initWithBridge:
+ _objc_msgSend$initWithModel:brand:manufacturer:navigationName:nadFeatureLongName:nadFeatureShortName:
+ _objc_msgSend$routeLineUnavailableForRegion
+ _objc_msgSend$routeSharingActive
+ _objc_msgSend$routeSharingUserEnabled
+ _objc_msgSend$routeSharingVehicleEnabled
+ _objc_msgSend$routeSource
+ _objc_msgSend$sendRerouteReason:
+ _objc_msgSend$setNavigatingCount:
+ _objc_msgSend$setRouteLineUnavailableForRegion:
+ _objc_msgSend$setSystemInfo:
+ _objc_msgSend$systemInfo
- -[CPNavigationManager vehicleStateManager:didUpdateRouteSharingEnabled:]
- -[CPNavigationManager vehicleStateManager:didUpdateRouteSharingEnabled:].cold.1
- OBJC_IVAR_$_CPNavigationManager._routeSharingActive
- _$sSo21CPVehicleStateManagerC7CarPlayE14clearRouteLine33_8CF23B4C98753B3B7E23CE4A41E0DBB4LLyyFTo
- _$sSo21CPVehicleStateManagerC7CarPlayE30willReleaseNavigationOwnershipyyF
- _$sSo21CPVehicleStateManagerC7CarPlayE30willReleaseNavigationOwnershipyyFTo
- _$sSo21CPVehicleStateManagerC7CarPlayE4sendyySo016CPBridgeGuidanceB0VFTo
- _$sSo21CPVehicleStateManagerC7CarPlayE4sendyySo17CPBridgeRouteLine_pSgFTo
- __51-[CPNavigationManager initWithIdentifier:delegate:]_block_invoke.91
- __51-[CPNavigationManager initWithIdentifier:delegate:]_block_invoke.91.cold.1
- __51-[CPNavigationManager initWithIdentifier:delegate:]_block_invoke.98
- __51-[CPNavigationManager initWithIdentifier:delegate:]_block_invoke.98.cold.1
- __block_literal_global.117
- __block_literal_global.121
- __block_literal_global.123

```
