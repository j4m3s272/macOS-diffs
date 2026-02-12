## CoreRoutine

> `/System/Library/PrivateFrameworks/CoreRoutine.framework/Versions/A/CoreRoutine`

```diff

-1062.3.1.0.0
-  __TEXT.__text: 0x65b10
-  __TEXT.__auth_stubs: 0x4a0
-  __TEXT.__objc_methlist: 0x7658
+1069.0.3.0.0
+  __TEXT.__text: 0x66100
+  __TEXT.__auth_stubs: 0x490
+  __TEXT.__objc_methlist: 0x7670
   __TEXT.__const: 0x278
   __TEXT.__oslogstring: 0x2e88
-  __TEXT.__cstring: 0x6095
-  __TEXT.__gcc_except_tab: 0x36c
+  __TEXT.__cstring: 0x60f2
+  __TEXT.__gcc_except_tab: 0x368
   __TEXT.__unwind_info: 0x1c40
   __TEXT.__objc_classname: 0xeda
-  __TEXT.__objc_methname: 0xdeaf
-  __TEXT.__objc_methtype: 0x24ee
+  __TEXT.__objc_methname: 0xdf88
+  __TEXT.__objc_methtype: 0x24f2
   __TEXT.__objc_stubs: 0x6dc0
   __DATA_CONST.__got: 0x470
   __DATA_CONST.__const: 0x4e0

   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2618
+  __DATA_CONST.__objc_selrefs: 0x2620
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x3f0
   __DATA_CONST.__objc_arraydata: 0x98
-  __AUTH_CONST.__auth_got: 0x260
+  __AUTH_CONST.__auth_got: 0x258
   __AUTH_CONST.__const: 0x1300
-  __AUTH_CONST.__cfstring: 0x5300
-  __AUTH_CONST.__objc_const: 0xd4d8
+  __AUTH_CONST.__cfstring: 0x5340
+  __AUTH_CONST.__objc_const: 0xd528
+  __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x1220
-  __DATA.__objc_ivar: 0x77c
+  __DATA.__objc_ivar: 0x784
   __DATA.__data: 0x2f0
   __DATA_DIRTY.__objc_ivar: 0x120
   __DATA_DIRTY.__objc_data: 0x1720

   - /System/Library/PrivateFrameworks/GeoServices.framework/Versions/A/GeoServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: DDE4879D-40B1-3D1E-9AF7-2EB032D8E4BB
-  Functions: 2674
-  Symbols:   5643
+  UUID: 7CC96DE3-7E81-3224-B408-25B18F9CFA84
+  Functions: 2676
+  Symbols:   5646
   CStrings:  0
 
Symbols:
+ -[RTLocalBluePOIResult distanceToNearestAOILowerBound]
+ -[RTLocalBluePOIResult initWithPOIConfidences:aoiConfidences:distanceToNearestAOILowerBound:referenceLocation:queryTime:]
+ -[RTMapItem initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:geoMapItemIdentifier:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:]
+ OBJC_IVAR_$_RTLocalBluePOIResult._distanceToNearestAOILowerBound
+ OBJC_IVAR_$_RTMapItem._geoMapItemIdentifier
+ _objc_msgSend$distanceToNearestAOILowerBound
+ _objc_msgSend$initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:geoMapItemIdentifier:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:
+ _objc_msgSend$initWithPOIConfidences:aoiConfidences:distanceToNearestAOILowerBound:referenceLocation:queryTime:
+ _objc_msgSend$mapsIdentifierString
- -[RTMapItem initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:]
- __os_log_fault_impl
- _objc_msgSend$archivedDataWithRootObject:requiringSecureCoding:error:
- _objc_msgSend$initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:
- _objc_msgSend$initWithMUID:coordinate:
- _objc_msgSend$initWithPOIConfidences:aoiConfidences:referenceLocation:queryTime:

```
