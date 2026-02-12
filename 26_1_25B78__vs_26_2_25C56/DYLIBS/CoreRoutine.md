## CoreRoutine

> `/System/Library/PrivateFrameworks/CoreRoutine.framework/Versions/A/CoreRoutine`

```diff

-1069.0.3.0.0
-  __TEXT.__text: 0x66100
+1070.0.3.0.0
+  __TEXT.__text: 0x662bc
   __TEXT.__auth_stubs: 0x490
-  __TEXT.__objc_methlist: 0x7670
+  __TEXT.__objc_methlist: 0x7688
   __TEXT.__const: 0x278
-  __TEXT.__oslogstring: 0x2e88
-  __TEXT.__cstring: 0x60f2
+  __TEXT.__oslogstring: 0x2eab
+  __TEXT.__cstring: 0x6178
   __TEXT.__gcc_except_tab: 0x368
   __TEXT.__unwind_info: 0x1c40
   __TEXT.__objc_classname: 0xeda
-  __TEXT.__objc_methname: 0xdf88
-  __TEXT.__objc_methtype: 0x24f2
-  __TEXT.__objc_stubs: 0x6dc0
+  __TEXT.__objc_methname: 0xe0a8
+  __TEXT.__objc_methtype: 0x24f6
+  __TEXT.__objc_stubs: 0x6e00
   __DATA_CONST.__got: 0x470
   __DATA_CONST.__const: 0x4e0
   __DATA_CONST.__objc_classlist: 0x420
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2620
+  __DATA_CONST.__objc_selrefs: 0x2630
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x3f0
   __DATA_CONST.__objc_arraydata: 0x98
   __AUTH_CONST.__auth_got: 0x258
   __AUTH_CONST.__const: 0x1300
-  __AUTH_CONST.__cfstring: 0x5340
-  __AUTH_CONST.__objc_const: 0xd528
+  __AUTH_CONST.__cfstring: 0x5380
+  __AUTH_CONST.__objc_const: 0xd588
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x1220
-  __DATA.__objc_ivar: 0x784
+  __DATA.__objc_ivar: 0x78c
   __DATA.__data: 0x2f0
   __DATA_DIRTY.__objc_ivar: 0x120
   __DATA_DIRTY.__objc_data: 0x1720

   - /System/Library/PrivateFrameworks/GeoServices.framework/Versions/A/GeoServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7CC96DE3-7E81-3224-B408-25B18F9CFA84
-  Functions: 2676
-  Symbols:   5646
+  UUID: 9D189413-7D2D-3D4E-AD42-66206787D69B
+  Functions: 2678
+  Symbols:   5652
   CStrings:  0
 
Symbols:
+ -[RTBluePOIModel featureToHashedApMappingDataURL]
+ -[RTBluePOIModel initWithIdentifier:featureToHashedApMapping:featureToHashedApMappingDataURL:url:]
+ -[RTBluePOITile hashedApToModelMappingDataURL]
+ -[RTBluePOITile initWithIdentifier:apToModelMapping:date:downloadKey:geoCacheInfo:geoTileKey:hashedApToModelMapping:hashedApToModelMappingDataURL:hashSalt:modelCalibrationParameters:models:modelURLs:pointsOfInterest:singlePOIMuid:size:]
+ OBJC_IVAR_$_RTBluePOIModel._featureToHashedApMappingDataURL
+ OBJC_IVAR_$_RTBluePOITile._hashedApToModelMappingDataURL
+ _objc_msgSend$featureToHashedApMappingDataURL
+ _objc_msgSend$hashedApToModelMappingDataURL
+ _objc_msgSend$initWithIdentifier:apToModelMapping:date:downloadKey:geoCacheInfo:geoTileKey:hashedApToModelMapping:hashedApToModelMappingDataURL:hashSalt:modelCalibrationParameters:models:modelURLs:pointsOfInterest:singlePOIMuid:size:
+ _objc_msgSend$initWithIdentifier:featureToHashedApMapping:featureToHashedApMappingDataURL:url:
- -[RTBluePOIModel initWithIdentifier:featureToHashedApMapping:url:]
- -[RTBluePOITile initWithIdentifier:apToModelMapping:date:downloadKey:geoCacheInfo:geoTileKey:hashedApToModelMapping:hashSalt:modelCalibrationParameters:models:modelURLs:pointsOfInterest:singlePOIMuid:size:]
- _objc_msgSend$initWithIdentifier:apToModelMapping:date:downloadKey:geoCacheInfo:geoTileKey:hashedApToModelMapping:hashSalt:modelCalibrationParameters:models:modelURLs:pointsOfInterest:singlePOIMuid:size:
- _objc_msgSend$initWithIdentifier:featureToHashedApMapping:url:

```
