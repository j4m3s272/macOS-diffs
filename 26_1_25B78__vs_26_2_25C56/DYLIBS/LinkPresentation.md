## LinkPresentation

> `/System/iOSSupport/System/Library/Frameworks/LinkPresentation.framework/Versions/A/LinkPresentation`

```diff

-288.1.4.0.0
-  __TEXT.__text: 0xed59c
+288.6.0.0.0
+  __TEXT.__text: 0xeed60
   __TEXT.__auth_stubs: 0x1b70
-  __TEXT.__objc_methlist: 0xfb04
-  __TEXT.__cstring: 0x8560
-  __TEXT.__gcc_except_tab: 0x1f7a8
-  __TEXT.__const: 0x1d04
+  __TEXT.__objc_methlist: 0xfcac
+  __TEXT.__cstring: 0x85c0
+  __TEXT.__gcc_except_tab: 0x1fbd4
+  __TEXT.__const: 0x1d14
   __TEXT.__ustring: 0x440
   __TEXT.__oslogstring: 0x36ab
   __TEXT.__dlopen_cstrs: 0x6a6

   __TEXT.__swift_as_entry: 0x8
   __TEXT.__swift_as_ret: 0x8
   __TEXT.__swift5_assocty: 0xa8
-  __TEXT.__unwind_info: 0x7298
+  __TEXT.__unwind_info: 0x7378
   __TEXT.__eh_frame: 0x4a0
-  __TEXT.__objc_classname: 0x20ae
-  __TEXT.__objc_methname: 0x1f65c
-  __TEXT.__objc_methtype: 0x3ea0
-  __TEXT.__objc_stubs: 0x16960
-  __DATA_CONST.__got: 0xd18
-  __DATA_CONST.__const: 0x23b0
-  __DATA_CONST.__objc_classlist: 0x820
+  __TEXT.__objc_classname: 0x20e2
+  __TEXT.__objc_methname: 0x1f731
+  __TEXT.__objc_methtype: 0x3eb5
+  __TEXT.__objc_stubs: 0x16a80
+  __DATA_CONST.__got: 0xd20
+  __DATA_CONST.__const: 0x2408
+  __DATA_CONST.__objc_classlist: 0x830
   __DATA_CONST.__objc_catlist: 0x98
-  __DATA_CONST.__objc_protolist: 0x230
+  __DATA_CONST.__objc_protolist: 0x238
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6ff0
+  __DATA_CONST.__objc_selrefs: 0x7028
   __DATA_CONST.__objc_protorefs: 0xb0
-  __DATA_CONST.__objc_superrefs: 0x5c8
+  __DATA_CONST.__objc_superrefs: 0x5d0
   __DATA_CONST.__objc_arraydata: 0x15e8
   __AUTH_CONST.__auth_got: 0xdd0
-  __AUTH_CONST.__auth_ptr: 0x2d8
+  __AUTH_CONST.__auth_ptr: 0x2e0
   __AUTH_CONST.__const: 0x1b50
-  __AUTH_CONST.__cfstring: 0xca20
-  __AUTH_CONST.__objc_const: 0x2b6c8
+  __AUTH_CONST.__cfstring: 0xcb20
+  __AUTH_CONST.__objc_const: 0x2bda0
   __AUTH_CONST.__objc_intobj: 0x360
   __AUTH_CONST.__objc_arrayobj: 0x5b8
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_doubleobj: 0x80
-  __AUTH.__objc_data: 0x2c50
+  __AUTH.__objc_data: 0x2cf0
   __AUTH.__data: 0x2f8
-  __DATA.__objc_ivar: 0x16bc
-  __DATA.__data: 0x1ab8
+  __DATA.__objc_ivar: 0x16d0
+  __DATA.__data: 0x1b18
   __DATA.__bss: 0x1210
   __DATA.__common: 0x1d8
   __DATA_DIRTY.__objc_data: 0x2618

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 03002CBA-58E2-3839-90D9-75934442B2B3
-  Functions: 6145
-  Symbols:   16037
+  UUID: CDC2AE25-5EE7-3BA9-9D26-D901CEA5CEC3
+  Functions: 6177
+  Symbols:   16128
   CStrings:  0
 
Symbols:
+ +[LPPresentationSpecializations isSong:]
+ +[LPSongMetadata keyPathsForValuesAffecting_dummyPropertyForObservation]
+ +[LPSongMetadata supportsSecureCoding]
+ +[LPSongMetadataProviderSpecialization generateSpecializedMetadataForCompleteMetadata:withContext:completionHandler:]
+ +[LPSongMetadataProviderSpecialization specialization]
+ -[LPLinkMetadata albumURL]
+ -[LPLinkMetadata artistURL]
+ -[LPLinkMetadata setAlbumURL:]
+ -[LPLinkMetadata setArtistURL:]
+ -[LPLinkMetadataPreviewTransformer hostForPreviewSummary]
+ -[LPSongMetadata .cxx_destruct]
+ -[LPSongMetadata album]
+ -[LPSongMetadata artist]
+ -[LPSongMetadata copyWithZone:]
+ -[LPSongMetadata encodeWithCoder:]
+ -[LPSongMetadata initWithCoder:]
+ -[LPSongMetadata isEqual:]
+ -[LPSongMetadata name]
+ -[LPSongMetadata setAlbum:]
+ -[LPSongMetadata setArtist:]
+ -[LPSongMetadata setName:]
+ -[LPSongMetadata(Transformer) canGeneratePresentationPropertiesForURL:]
+ -[LPSongMetadata(Transformer) presentationPropertiesForTransformer:]
+ -[LPSongMetadata(Transformer) previewImageForTransformer:]
+ -[LPSongMetadata(Transformer) previewSummaryForTransformer:]
+ -[NSString(LPInternal) _lp_simplifiedStringByDeduplicatingDelimiterSeparatedSubstrings:]
+ GCC_except_table1005
+ GCC_except_table1007
+ GCC_except_table1008
+ GCC_except_table1015
+ GCC_except_table1016
+ GCC_except_table1017
+ GCC_except_table1018
+ GCC_except_table1032
+ GCC_except_table1034
+ GCC_except_table1035
+ GCC_except_table1042
+ GCC_except_table1044
+ GCC_except_table1045
+ GCC_except_table1052
+ GCC_except_table1053
+ GCC_except_table1054
+ GCC_except_table1055
+ GCC_except_table1068
+ GCC_except_table1070
+ GCC_except_table1071
+ GCC_except_table1085
+ GCC_except_table1086
+ GCC_except_table1087
+ GCC_except_table1088
+ GCC_except_table1105
+ GCC_except_table1108
+ GCC_except_table1110
+ GCC_except_table1111
+ GCC_except_table1126
+ GCC_except_table1127
+ GCC_except_table1128
+ GCC_except_table1129
+ GCC_except_table1138
+ GCC_except_table1140
+ GCC_except_table1142
+ GCC_except_table169
+ GCC_except_table170
+ GCC_except_table183
+ GCC_except_table212
+ GCC_except_table246
+ GCC_except_table247
+ GCC_except_table259
+ GCC_except_table260
+ GCC_except_table261
+ GCC_except_table275
+ GCC_except_table277
+ GCC_except_table290
+ GCC_except_table291
+ GCC_except_table304
+ GCC_except_table306
+ GCC_except_table323
+ GCC_except_table324
+ GCC_except_table325
+ GCC_except_table354
+ GCC_except_table355
+ GCC_except_table356
+ GCC_except_table357
+ GCC_except_table377
+ GCC_except_table378
+ GCC_except_table379
+ GCC_except_table380
+ GCC_except_table398
+ GCC_except_table399
+ GCC_except_table400
+ GCC_except_table401
+ GCC_except_table419
+ GCC_except_table421
+ GCC_except_table422
+ GCC_except_table435
+ GCC_except_table437
+ GCC_except_table480
+ GCC_except_table511
+ GCC_except_table512
+ GCC_except_table513
+ GCC_except_table514
+ GCC_except_table534
+ GCC_except_table535
+ GCC_except_table536
+ GCC_except_table537
+ GCC_except_table559
+ GCC_except_table560
+ GCC_except_table561
+ GCC_except_table562
+ GCC_except_table586
+ GCC_except_table587
+ GCC_except_table588
+ GCC_except_table589
+ GCC_except_table609
+ GCC_except_table610
+ GCC_except_table611
+ GCC_except_table612
+ GCC_except_table632
+ GCC_except_table633
+ GCC_except_table634
+ GCC_except_table635
+ GCC_except_table653
+ GCC_except_table654
+ GCC_except_table655
+ GCC_except_table656
+ GCC_except_table672
+ GCC_except_table673
+ GCC_except_table674
+ GCC_except_table675
+ GCC_except_table697
+ GCC_except_table698
+ GCC_except_table699
+ GCC_except_table700
+ GCC_except_table718
+ GCC_except_table720
+ GCC_except_table721
+ GCC_except_table723
+ GCC_except_table741
+ GCC_except_table743
+ GCC_except_table744
+ GCC_except_table746
+ GCC_except_table762
+ GCC_except_table764
+ GCC_except_table765
+ GCC_except_table767
+ GCC_except_table784
+ GCC_except_table786
+ GCC_except_table787
+ GCC_except_table789
+ GCC_except_table831
+ GCC_except_table833
+ GCC_except_table834
+ GCC_except_table836
+ GCC_except_table856
+ GCC_except_table857
+ GCC_except_table858
+ GCC_except_table859
+ GCC_except_table871
+ GCC_except_table873
+ GCC_except_table874
+ GCC_except_table876
+ GCC_except_table895
+ GCC_except_table896
+ GCC_except_table897
+ GCC_except_table898
+ GCC_except_table907
+ GCC_except_table908
+ GCC_except_table909
+ GCC_except_table910
+ GCC_except_table925
+ GCC_except_table926
+ GCC_except_table927
+ GCC_except_table928
+ GCC_except_table940
+ GCC_except_table942
+ GCC_except_table943
+ GCC_except_table945
+ GCC_except_table957
+ GCC_except_table958
+ GCC_except_table959
+ GCC_except_table960
+ GCC_except_table983
+ GCC_except_table985
+ GCC_except_table986
+ GCC_except_table993
+ GCC_except_table994
+ GCC_except_table995
+ GCC_except_table996
+ OBJC_IVAR_$_LPLinkMetadata._albumURL
+ OBJC_IVAR_$_LPLinkMetadata._artistURL
+ OBJC_IVAR_$_LPSongMetadata._album
+ OBJC_IVAR_$_LPSongMetadata._artist
+ OBJC_IVAR_$_LPSongMetadata._name
+ _OBJC_CLASS_$_LPSongMetadata
+ _OBJC_CLASS_$_LPSongMetadataProviderSpecialization
+ _OBJC_METACLASS_$_LPSongMetadata
+ _OBJC_METACLASS_$_LPSongMetadataProviderSpecialization
+ __OBJC_$_CLASS_METHODS_LPSongMetadata
+ __OBJC_$_CLASS_METHODS_LPSongMetadataProviderSpecialization
+ __OBJC_$_INSTANCE_METHODS_LPSongMetadata(Transformer)
+ __OBJC_$_INSTANCE_VARIABLES_LPSongMetadata
+ __OBJC_$_PROP_LIST_LPSongMetadata
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LPSongMetadata
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LPSongMetadata
+ __OBJC_$_PROTOCOL_REFS_LPSongMetadata
+ __OBJC_CLASS_PROTOCOLS_$_LPSongMetadata(Transformer)
+ __OBJC_CLASS_RO_$_LPSongMetadata
+ __OBJC_CLASS_RO_$_LPSongMetadataProviderSpecialization
+ __OBJC_LABEL_PROTOCOL_$_LPSongMetadata
+ __OBJC_METACLASS_RO_$_LPSongMetadata
+ __OBJC_METACLASS_RO_$_LPSongMetadataProviderSpecialization
+ __OBJC_PROTOCOL_$_LPSongMetadata
+ ___117+[LPSongMetadataProviderSpecialization generateSpecializedMetadataForCompleteMetadata:withContext:completionHandler:]_block_invoke
+ ___117+[LPSongMetadataProviderSpecialization generateSpecializedMetadataForCompleteMetadata:withContext:completionHandler:]_block_invoke_2
+ ___117+[LPSongMetadataProviderSpecialization generateSpecializedMetadataForCompleteMetadata:withContext:completionHandler:]_block_invoke_3
+ ___block_descriptor_56_ea8_32bs40r48r_e36_v24?0"LPLinkMetadata"8"NSError"16lr40l8r48l8s32l8
+ ___block_descriptor_96_ea8_32s40bs48r56r64r72r80r88r_e5_v8?0lr48l8r56l8r64l8r72l8r80l8r88l8s32l8s40l8
+ __block_literal_global.1987
+ _createMetadataProviderForSongMetadata
+ _objc_msgSend$_lp_simplifiedStringByDeduplicatingDelimiterSeparatedSubstrings:
+ _objc_msgSend$albumURL
+ _objc_msgSend$artistURL
+ _objc_msgSend$hostForPreviewSummary
+ _objc_msgSend$isSong:
+ _objc_msgSend$setAlbumURL:
+ _objc_msgSend$setAllowedSpecializedProviders:
+ _objc_msgSend$setArtistURL:
+ _objc_msgSend$startFetchingMetadataForURL:completionHandler:
- GCC_except_table1001
- GCC_except_table1003
- GCC_except_table1004
- GCC_except_table1011
- GCC_except_table1012
- GCC_except_table1013
- GCC_except_table1014
- GCC_except_table1028
- GCC_except_table1030
- GCC_except_table1031
- GCC_except_table1038
- GCC_except_table1040
- GCC_except_table1041
- GCC_except_table1048
- GCC_except_table1049
- GCC_except_table1050
- GCC_except_table1051
- GCC_except_table1064
- GCC_except_table1066
- GCC_except_table1067
- GCC_except_table1077
- GCC_except_table1082
- GCC_except_table1083
- GCC_except_table1084
- GCC_except_table1101
- GCC_except_table1102
- GCC_except_table1103
- GCC_except_table1104
- GCC_except_table1121
- GCC_except_table1123
- GCC_except_table1125
- GCC_except_table194
- GCC_except_table195
- GCC_except_table196
- GCC_except_table197
- GCC_except_table225
- GCC_except_table226
- GCC_except_table238
- GCC_except_table239
- GCC_except_table241
- GCC_except_table253
- GCC_except_table255
- GCC_except_table256
- GCC_except_table258
- GCC_except_table269
- GCC_except_table271
- GCC_except_table272
- GCC_except_table283
- GCC_except_table285
- GCC_except_table286
- GCC_except_table296
- GCC_except_table298
- GCC_except_table299
- GCC_except_table318
- GCC_except_table319
- GCC_except_table321
- GCC_except_table350
- GCC_except_table351
- GCC_except_table352
- GCC_except_table353
- GCC_except_table373
- GCC_except_table374
- GCC_except_table375
- GCC_except_table376
- GCC_except_table394
- GCC_except_table395
- GCC_except_table396
- GCC_except_table397
- GCC_except_table415
- GCC_except_table416
- GCC_except_table417
- GCC_except_table418
- GCC_except_table430
- GCC_except_table431
- GCC_except_table432
- GCC_except_table433
- GCC_except_table458
- GCC_except_table507
- GCC_except_table508
- GCC_except_table509
- GCC_except_table510
- GCC_except_table530
- GCC_except_table531
- GCC_except_table532
- GCC_except_table533
- GCC_except_table555
- GCC_except_table556
- GCC_except_table557
- GCC_except_table558
- GCC_except_table582
- GCC_except_table583
- GCC_except_table584
- GCC_except_table585
- GCC_except_table605
- GCC_except_table606
- GCC_except_table607
- GCC_except_table608
- GCC_except_table628
- GCC_except_table629
- GCC_except_table630
- GCC_except_table631
- GCC_except_table649
- GCC_except_table650
- GCC_except_table651
- GCC_except_table652
- GCC_except_table668
- GCC_except_table669
- GCC_except_table670
- GCC_except_table671
- GCC_except_table693
- GCC_except_table694
- GCC_except_table695
- GCC_except_table696
- GCC_except_table714
- GCC_except_table715
- GCC_except_table716
- GCC_except_table717
- GCC_except_table737
- GCC_except_table738
- GCC_except_table739
- GCC_except_table740
- GCC_except_table758
- GCC_except_table759
- GCC_except_table760
- GCC_except_table761
- GCC_except_table780
- GCC_except_table781
- GCC_except_table782
- GCC_except_table783
- GCC_except_table827
- GCC_except_table828
- GCC_except_table829
- GCC_except_table830
- GCC_except_table852
- GCC_except_table853
- GCC_except_table854
- GCC_except_table855
- GCC_except_table867
- GCC_except_table868
- GCC_except_table869
- GCC_except_table870
- GCC_except_table891
- GCC_except_table892
- GCC_except_table893
- GCC_except_table894
- GCC_except_table903
- GCC_except_table904
- GCC_except_table905
- GCC_except_table906
- GCC_except_table921
- GCC_except_table922
- GCC_except_table923
- GCC_except_table924
- GCC_except_table936
- GCC_except_table937
- GCC_except_table938
- GCC_except_table939
- GCC_except_table953
- GCC_except_table954
- GCC_except_table955
- GCC_except_table956
- GCC_except_table978
- GCC_except_table979
- GCC_except_table981
- GCC_except_table989
- GCC_except_table990
- GCC_except_table991
- GCC_except_table992
- __block_literal_global.1956

```
