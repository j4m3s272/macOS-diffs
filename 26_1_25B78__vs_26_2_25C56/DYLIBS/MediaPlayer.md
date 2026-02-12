## MediaPlayer

> `/System/iOSSupport/System/Library/Frameworks/MediaPlayer.framework/Versions/A/MediaPlayer`

```diff

-4025.200.19.0.0
-  __TEXT.__text: 0x21578c
-  __TEXT.__auth_stubs: 0x3680
-  __TEXT.__objc_methlist: 0x210a4
-  __TEXT.__const: 0x4090
-  __TEXT.__cstring: 0x29a25
-  __TEXT.__oslogstring: 0xf500
-  __TEXT.__gcc_except_tab: 0xab80
+4025.340.1.0.0
+  __TEXT.__text: 0x216520
+  __TEXT.__auth_stubs: 0x3690
+  __TEXT.__objc_methlist: 0x21134
+  __TEXT.__const: 0x40a0
+  __TEXT.__cstring: 0x29b35
+  __TEXT.__oslogstring: 0xf5b0
+  __TEXT.__gcc_except_tab: 0xab90
   __TEXT.__dlopen_cstrs: 0x25c
   __TEXT.__ustring: 0x1dc
   __TEXT.__constg_swiftt: 0x29c

   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_types2: 0x4
-  __TEXT.__unwind_info: 0x9bc8
+  __TEXT.__unwind_info: 0x9be0
   __TEXT.__eh_frame: 0x518
   __TEXT.__objc_classname: 0x4ae8
-  __TEXT.__objc_methname: 0x501c5
-  __TEXT.__objc_methtype: 0xac14
-  __TEXT.__objc_stubs: 0x266a0
+  __TEXT.__objc_methname: 0x5061e
+  __TEXT.__objc_methtype: 0xaccf
+  __TEXT.__objc_stubs: 0x26880
   __DATA_CONST.__got: 0x1d58
-  __DATA_CONST.__const: 0xaa30
+  __DATA_CONST.__const: 0xaa70
   __DATA_CONST.__objc_classlist: 0x1108
   __DATA_CONST.__objc_catlist: 0xa0
   __DATA_CONST.__objc_protolist: 0x360
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xfe68
+  __DATA_CONST.__objc_selrefs: 0xff18
   __DATA_CONST.__objc_protorefs: 0xa8
   __DATA_CONST.__objc_superrefs: 0xba8
   __DATA_CONST.__objc_arraydata: 0x818
-  __AUTH_CONST.__auth_got: 0x1b58
-  __AUTH_CONST.__auth_ptr: 0x178
+  __AUTH_CONST.__auth_got: 0x1b60
+  __AUTH_CONST.__auth_ptr: 0x188
   __AUTH_CONST.__const: 0x47f0
-  __AUTH_CONST.__cfstring: 0x1fd60
-  __AUTH_CONST.__objc_const: 0x37ba0
+  __AUTH_CONST.__cfstring: 0x1fe20
+  __AUTH_CONST.__objc_const: 0x37c10
   __AUTH_CONST.__objc_intobj: 0x330
   __AUTH_CONST.__objc_arrayobj: 0xe70
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH.__objc_data: 0x6f80
   __AUTH.__data: 0xd8
-  __DATA.__objc_ivar: 0x21ec
+  __DATA.__objc_ivar: 0x21f0
   __DATA.__data: 0x2b88
   __DATA.__bss: 0x1bc0
   __DATA.__common: 0x18

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: B0CBB52D-3DA7-394E-96AF-C05C0C74FB6D
-  Functions: 13425
-  Symbols:   31011
+  UUID: 25A17B3E-0229-3C7E-BD9D-677EBEE2FFC8
+  Functions: 13438
+  Symbols:   31047
   CStrings:  0
 
Symbols:
+ +[MPModelAlbum __MPModelPropertyAlbumPortraitArtwork__MAPPING_MISSING__]
+ +[MPModelAlbum __portraitArtworkCatalogBlock_KEY]
+ +[MPModelLyrics __MPModelPropertyLyricsHasDownloadedCatalogLyrics__MAPPING_MISSING__]
+ +[MPModelLyrics __hasDownloadedCatalogLyrics_KEY]
+ -[MPAVItem hasDownloadedCatalogLyrics]
+ -[MPCloudController reconcileAvailabilityForItemSagaIDs:completion:]
+ -[MPMediaItem(MPArtworkCatalog) albumArtworkCatalog]
+ -[MPMediaItem(MPArtworkCatalog) itemArtworkCatalog]
+ -[MPModelAlbum .cxx_destruct]
+ -[MPModelAlbum editorialNotes]
+ -[MPModelAlbum portraitArtworkCatalog]
+ -[MPModelAlbum setEditorialNotes:]
+ GCC_except_table164
+ GCC_except_table170
+ GCC_except_table173
+ GCC_except_table177
+ GCC_except_table315
+ OBJC_IVAR_$_MPModelAlbum._editorialNotes
+ _CMSpeedRampMapTimeFromTargetToSource
+ _MPMediaItemPropertyContentRatingLevel
+ _MPModelPropertyAlbumPortraitArtwork
+ _MPModelPropertyLyricsHasDownloadedCatalogLyrics
+ _MPNowPlayingContentItemUserInfoKeyHasDownloadedCatalogLyrics
+ __79+[MPMediaItemAnimatedArtwork validateAssetFileURL:forRequestedSize:completion:]_block_invoke.958
+ __OBJC_$_INSTANCE_VARIABLES_MPModelAlbum
+ ____MPMRInitPropertyLyricsMap_block_invoke_3
+ __block_literal_global.704
+ __block_literal_global.951
+ _objc_msgSend$deprioritizeCloudAlbumArtworkForPersistentID:
+ _objc_msgSend$deprioritizePurchaseHistoryAlbumArtworkForPersistentID:
+ _objc_msgSend$deprioritizeSubscriptionAlbumArtworkForPersistentID:
+ _objc_msgSend$getValue:
+ _objc_msgSend$hasDownloadedCatalogLyrics
+ _objc_msgSend$importCloudAlbumArtworkForPersistentID:artworkVariantType:completionHandler:
+ _objc_msgSend$importPurchaseHistoryAlbumArtworkForPersistentID:artworkVariantType:completionHandler:
+ _objc_msgSend$importSubscriptionAlbumArtworkForPersistentID:artworkVariantType:completionHandler:
+ _objc_msgSend$importSubscriptionContainerArtworkForPersistentID:artworkVariantType:completionHandler:
+ _objc_msgSend$itemArtworkCatalog
+ _objc_msgSend$loadArtworkInfoForCloudAlbumPersistentID:completionHandler:
+ _objc_msgSend$loadArtworkInfoForPurchaseHistoryAlbumPersistentID:completionHandler:
+ _objc_msgSend$loadArtworkInfoForSubscriptionAlbumPersistentID:completionHandler:
+ _objc_msgSend$reconcileAvailabilityForItemSagaIDs:completion:
+ _objc_msgSend$setHasDownloadedCatalogLyrics:
+ _objc_msgSend$speedRamp
- GCC_except_table172
- GCC_except_table175
- GCC_except_table178
- GCC_except_table314
- __79+[MPMediaItemAnimatedArtwork validateAssetFileURL:forRequestedSize:completion:]_block_invoke.955
- __block_literal_global.687
- __block_literal_global.701
- __block_literal_global.948
- _objc_msgSend$importSubscriptionContainerArtworkForPersistentID:completionHandler:

```
