## WiFiAnalytics

> `/System/Library/PrivateFrameworks/WiFiAnalytics.framework/Versions/A/WiFiAnalytics`

```diff

-775.65.0.0.0
-  __TEXT.__text: 0x13e664
+780.7.0.0.0
+  __TEXT.__text: 0x1406cc
   __TEXT.__auth_stubs: 0xe50
-  __TEXT.__objc_methlist: 0xf1e8
-  __TEXT.__const: 0x310
+  __TEXT.__objc_methlist: 0xf2f0
+  __TEXT.__const: 0x3a0
   __TEXT.__dlopen_cstrs: 0x56
-  __TEXT.__cstring: 0x11f5e
-  __TEXT.__oslogstring: 0xe4ba
+  __TEXT.__cstring: 0x1213f
+  __TEXT.__oslogstring: 0xe741
   __TEXT.__constg_swiftt: 0x1e0
   __TEXT.__swift5_typeref: 0x14b
   __TEXT.__swift5_reflstr: 0xb1
   __TEXT.__swift5_fieldmd: 0x88
   __TEXT.__swift5_capture: 0x2d0
   __TEXT.__swift5_types: 0x4
-  __TEXT.__gcc_except_tab: 0x2cc0
-  __TEXT.__unwind_info: 0x2798
+  __TEXT.__gcc_except_tab: 0x2db4
+  __TEXT.__unwind_info: 0x27c0
   __TEXT.__eh_frame: 0x548
-  __TEXT.__objc_classname: 0xe8c
-  __TEXT.__objc_methname: 0x1f32b
-  __TEXT.__objc_methtype: 0x3df0
-  __TEXT.__objc_stubs: 0xcb20
-  __DATA_CONST.__got: 0x718
+  __TEXT.__objc_classname: 0xec1
+  __TEXT.__objc_methname: 0x1f510
+  __TEXT.__objc_methtype: 0x3e14
+  __TEXT.__objc_stubs: 0xcca0
+  __DATA_CONST.__got: 0x730
   __DATA_CONST.__const: 0xe78
-  __DATA_CONST.__objc_classlist: 0x3e8
+  __DATA_CONST.__objc_classlist: 0x400
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8188
+  __DATA_CONST.__objc_selrefs: 0x8200
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x2c8
+  __DATA_CONST.__objc_superrefs: 0x2d8
   __DATA_CONST.__objc_arraydata: 0x490
   __AUTH_CONST.__auth_got: 0x738
   __AUTH_CONST.__auth_ptr: 0x40
-  __AUTH_CONST.__const: 0x26c0
-  __AUTH_CONST.__cfstring: 0xd1e0
-  __AUTH_CONST.__objc_const: 0x14f80
-  __AUTH_CONST.__objc_intobj: 0x258
+  __AUTH_CONST.__const: 0x26f0
+  __AUTH_CONST.__cfstring: 0xd420
+  __AUTH_CONST.__objc_const: 0x15258
+  __AUTH_CONST.__objc_intobj: 0x240
   __AUTH_CONST.__objc_arrayobj: 0x5d0
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x430
-  __DATA.__objc_ivar: 0xf7c
-  __DATA.__data: 0x3a0
+  __AUTH.__objc_data: 0x458
+  __DATA.__objc_ivar: 0xf8c
+  __DATA.__data: 0x3f0
   __DATA.__bss: 0x1c
   __DATA.__common: 0x11d0
-  __DATA_DIRTY.__objc_data: 0x2530
-  __DATA_DIRTY.__data: 0x98
+  __DATA_DIRTY.__objc_data: 0x25f8
+  __DATA_DIRTY.__data: 0x48
   __DATA_DIRTY.__bss: 0x150
   __DATA_DIRTY.__common: 0x28
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 1225B6C8-97DF-3049-B89A-566D42AF924B
-  Functions: 5673
-  Symbols:   10033
+  UUID: DF598D38-5812-39D3-8F47-BBE2166F9E4B
+  Functions: 5695
+  Symbols:   10094
   CStrings:  0
 
Symbols:
+ +[PoliciesPruningMO(CoreDataProperties) fetchRequest]
+ -[AnalyticsProcessor updateRoamPoliciesForSourceBss:andRoam:withReason:andRefDate:withError:]
+ -[AnalyticsProcessor updateRoamPoliciesForSourceBss:andRoam:withReason:withError:]
+ -[AnalyticsProcessor updateRoamPoliciesForSourceBssAndRoamWithReason:withError:]
+ -[PoliciesMO setRelationOn:to:withError:]
+ -[PoliciesRoamingMO setBSSto:orBssid:onContainer:withError:]
+ -[PoliciesRoamingMO setRoamto:withError:]
+ -[WAPCStoreSize .cxx_destruct]
+ -[WAPCStoreSize currentSize]
+ -[WAPCStoreSize description]
+ -[WAPCStoreSize initWithMaxStoreSize:]
+ -[WAPCStoreSize limit]
+ -[WAPCStoreSize noError]
+ -[WAPCStoreSize setCurrentSize:]
+ -[WAPCStoreSize setLimit:]
+ -[WAPCStoreSize setNoError:]
+ -[WAPCStoreSize setStoreNeedsPruning:]
+ -[WAPCStoreSize storeNeedsPruning]
+ -[WA_AP_BssesToProcess .cxx_destruct]
+ -[WA_AP_BssesToProcess bssesToProcess]
+ -[WA_AP_BssesToProcess queryFrom]
+ -[WA_AP_BssesToProcess setBssesToProcess:]
+ -[WA_AP_BssesToProcess setQueryFrom:]
+ GCC_except_table105
+ GCC_except_table87
+ GCC_except_table88
+ OBJC_IVAR_$_WAPCStoreSize._currentSize
+ OBJC_IVAR_$_WAPCStoreSize._limit
+ OBJC_IVAR_$_WAPCStoreSize._noError
+ OBJC_IVAR_$_WAPCStoreSize._storeNeedsPruning
+ OBJC_IVAR_$_WA_AP_BssesToProcess._bssesToProcess
+ OBJC_IVAR_$_WA_AP_BssesToProcess._queryFrom
+ _OBJC_CLASS_$_PoliciesPruningMO
+ _OBJC_CLASS_$_WAPCStoreSize
+ _OBJC_CLASS_$_WA_AP_BssesToProcess
+ _OBJC_METACLASS_$_PoliciesPruningMO
+ _OBJC_METACLASS_$_WAPCStoreSize
+ _OBJC_METACLASS_$_WA_AP_BssesToProcess
+ __47-[WAPersistentContainer batchDelete:withError:]_block_invoke.312
+ __56-[AnalyticsProcessor processDeferredPoliciesWithReason:]_block_invoke.260
+ __56-[AnalyticsProcessor processDeferredPoliciesWithReason:]_block_invoke.261
+ __OBJC_$_CLASS_METHODS_PoliciesPruningMO(CoreDataProperties)
+ __OBJC_$_INSTANCE_METHODS_PoliciesMO
+ __OBJC_$_INSTANCE_METHODS_PoliciesRoamingMO
+ __OBJC_$_INSTANCE_METHODS_WAPCStoreSize
+ __OBJC_$_INSTANCE_METHODS_WA_AP_BssesToProcess
+ __OBJC_$_INSTANCE_VARIABLES_WAPCStoreSize
+ __OBJC_$_INSTANCE_VARIABLES_WA_AP_BssesToProcess
+ __OBJC_$_PROP_LIST_WAPCStoreSize
+ __OBJC_$_PROP_LIST_WA_AP_BssesToProcess
+ __OBJC_CLASS_RO_$_PoliciesPruningMO
+ __OBJC_CLASS_RO_$_WAPCStoreSize
+ __OBJC_CLASS_RO_$_WA_AP_BssesToProcess
+ __OBJC_METACLASS_RO_$_PoliciesPruningMO
+ __OBJC_METACLASS_RO_$_WAPCStoreSize
+ __OBJC_METACLASS_RO_$_WA_AP_BssesToProcess
+ ___56-[AnalyticsProcessor processDeferredPoliciesWithReason:]_block_invoke_2
+ ___93-[AnalyticsProcessor updateRoamPoliciesForSourceBss:andRoam:withReason:andRefDate:withError:]_block_invoke
+ ___block_descriptor_72_e8_32s40s48r56r64r_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48r56r64r
+ ___destroy_helper_block_e8_32s40s48r56r64r
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.267
+ _objc_msgSend$currentSize
+ _objc_msgSend$destinationEntity
+ _objc_msgSend$initWithMaxStoreSize:
+ _objc_msgSend$limit
+ _objc_msgSend$noError
+ _objc_msgSend$queryFrom
+ _objc_msgSend$setBSSto:orBssid:onContainer:withError:
+ _objc_msgSend$setCurrentSize:
+ _objc_msgSend$setLimit:
+ _objc_msgSend$setNeedsPruning:
+ _objc_msgSend$setNoError:
+ _objc_msgSend$setQueryFrom:
+ _objc_msgSend$setRoamto:withError:
+ _objc_msgSend$setStoreNeedsPruning:
+ _objc_msgSend$setTimeSinceLastPruning:
+ _objc_msgSend$storeNeedsPruning
+ _objc_msgSend$updateRoamPoliciesForSourceBss:andRoam:withReason:andRefDate:withError:
+ _objc_msgSend$updateRoamPoliciesForSourceBss:andRoam:withReason:withError:
+ _objc_msgSend$updateRoamPoliciesForSourceBssAndRoamWithReason:withError:
- -[AnalyticsProcessor bssesToProcess]
- -[AnalyticsProcessor lastQueryFrom]
- -[AnalyticsProcessor setBssesToProcess:]
- -[AnalyticsProcessor setLastQueryFrom:]
- -[AnalyticsProcessor updateRoamPoliciesForSourceBss:andRoam:withReason:andRefDate:]
- -[AnalyticsProcessor updateRoamPoliciesForSourceBssAndRoamWithReason:]
- GCC_except_table109
- GCC_except_table111
- GCC_except_table115
- GCC_except_table123
- GCC_except_table129
- GCC_except_table48
- GCC_except_table61
- GCC_except_table63
- GCC_except_table73
- GCC_except_table92
- OBJC_IVAR_$_AnalyticsProcessor._bssesToProcess
- OBJC_IVAR_$_AnalyticsProcessor._lastQueryFrom
- __47-[WAPersistentContainer batchDelete:withError:]_block_invoke.266
- ___83-[AnalyticsProcessor updateRoamPoliciesForSourceBss:andRoam:withReason:andRefDate:]_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.242
- _objc_msgSend$backgroundStoreMoHandlerMOC
- _objc_msgSend$lastQueryFrom
- _objc_msgSend$networkDeploymentMetricCheckAndSubmitWithReason:
- _objc_msgSend$setLastQueryFrom:
- _objc_msgSend$setRoam:
- _objc_msgSend$updateRoamPoliciesForSourceBss:andRoam:withReason:andRefDate:
- _objc_msgSend$updateRoamPoliciesForSourceBssAndRoamWithReason:

```
