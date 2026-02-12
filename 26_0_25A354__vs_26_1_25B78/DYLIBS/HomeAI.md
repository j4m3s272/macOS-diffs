## HomeAI

> `/System/Library/PrivateFrameworks/HomeAI.framework/Versions/A/HomeAI`

```diff

-348.1.1.0.0
-  __TEXT.__text: 0x169c68
+351.2.1.0.0
+  __TEXT.__text: 0x16a014
   __TEXT.__auth_stubs: 0x19e0
   __TEXT.__init_offsets: 0x10
-  __TEXT.__objc_methlist: 0x9754
+  __TEXT.__objc_methlist: 0x975c
   __TEXT.__const: 0x482d
-  __TEXT.__cstring: 0xd567
-  __TEXT.__gcc_except_tab: 0xc250
-  __TEXT.__oslogstring: 0x71d1
+  __TEXT.__cstring: 0xd552
+  __TEXT.__gcc_except_tab: 0xc23c
+  __TEXT.__oslogstring: 0x7222
   __TEXT.__unwind_info: 0x4dd0
   __TEXT.__eh_frame: 0x254
   __TEXT.__objc_classname: 0x178c
-  __TEXT.__objc_methname: 0x157bb
+  __TEXT.__objc_methname: 0x157f2
   __TEXT.__objc_methtype: 0x458a
   __TEXT.__objc_stubs: 0xe040
   __DATA_CONST.__got: 0xb68

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4378
+  __DATA_CONST.__objc_selrefs: 0x4388
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x580
   __DATA_CONST.__objc_arraydata: 0x618
   __AUTH_CONST.__auth_got: 0xd08
   __AUTH_CONST.__auth_ptr: 0x70
   __AUTH_CONST.__const: 0x7650
-  __AUTH_CONST.__cfstring: 0x8500
-  __AUTH_CONST.__objc_const: 0x143f0
+  __AUTH_CONST.__cfstring: 0x84e0
+  __AUTH_CONST.__objc_const: 0x143d0
   __AUTH_CONST.__objc_intobj: 0x540
   __AUTH_CONST.__objc_arrayobj: 0x360
   __AUTH_CONST.__objc_doubleobj: 0x1b0

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 14FF8C3D-4783-38ED-9493-5BE6EF2327CF
-  Functions: 5192
-  Symbols:   12279
+  UUID: D58A71D8-AB60-35EA-8DD8-FAA4FAAAE2A7
+  Functions: 5195
+  Symbols:   12281
   CStrings:  0
 
Symbols:
+ -[HMIExternalPersonManager handleDataChanged]
+ -[HMIExternalPersonManager initWithUUID:homeUUID:watchdogTimer:]
+ -[HMIHomePersonManager handleDataChanged]
+ -[HMIHomePersonManager initWithUUID:homeUUID:watchdogTimer:]
+ -[HMIPersonDataSourceDisk removeFaceprintsWithUUIDs:completion:]
+ -[HMIPersonManager handleDataChanged]
+ -[HMIVideoAnalyzerServer analyzeFragment:configuration:]
+ __113-[HMIUpdatePersonsModelTask subsampleFacesForPersons:withFaceObservationsMap:dataSource:vnUUIDToFaceCropUUIDMap:]_block_invoke.239
+ __56-[HMIVideoAnalyzerServer analyzeFragment:configuration:]_block_invoke.253
+ __60-[HMIUpdatePersonsModelTask limitEnforcedSubsetFromPersons:]_block_invoke.235
+ ___56-[HMIVideoAnalyzerServer analyzeFragment:configuration:]_block_invoke
+ __block_literal_global.234
+ __block_literal_global.237
+ _objc_msgSend$analyzeFragment:configuration:
+ _objc_msgSend$initWithUUID:homeUUID:watchdogTimer:
- -[HMIPersonManager initWithUUID:]
- -[HMIVideoAnalyzerServer handleAssetData:withOptions:completionHandler:]
- -[HMIVideoAnalyzerServer handleAssetData:withOptions:completionHandler:].cold.1
- _HMIGetMemoryState
- __113-[HMIUpdatePersonsModelTask subsampleFacesForPersons:withFaceObservationsMap:dataSource:vnUUIDToFaceCropUUIDMap:]_block_invoke.241
- __60-[HMIUpdatePersonsModelTask limitEnforcedSubsetFromPersons:]_block_invoke.237
- __72-[HMIVideoAnalyzerServer handleAssetData:withOptions:completionHandler:]_block_invoke.253
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_HMIPersonManagerDataSource
- ___72-[HMIVideoAnalyzerServer handleAssetData:withOptions:completionHandler:]_block_invoke
- __block_literal_global.236
- __block_literal_global.239
- __block_literal_global.57
- _objc_msgSend$handleAssetData:withOptions:completionHandler:
- _objc_msgSend$initWithUUID:homeUUID:

```
