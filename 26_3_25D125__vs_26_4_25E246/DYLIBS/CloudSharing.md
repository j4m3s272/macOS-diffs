## CloudSharing

> `/System/Library/PrivateFrameworks/CloudSharing.framework/Versions/A/CloudSharing`

```diff

-215.1.11.0.0
-  __TEXT.__text: 0x26a90
-  __TEXT.__auth_stubs: 0x6a0
-  __TEXT.__objc_methlist: 0x374
+215.4.5.0.0
+  __TEXT.__text: 0x3033c
+  __TEXT.__auth_stubs: 0x690
+  __TEXT.__objc_methlist: 0x3bc
   __TEXT.__const: 0x37c
-  __TEXT.__cstring: 0xb67
-  __TEXT.__constg_swiftt: 0x190
+  __TEXT.__cstring: 0xb7
+  __TEXT.__constg_swiftt: 0x1a0
   __TEXT.__swift5_typeref: 0x449
   __TEXT.__swift5_builtin: 0x50
   __TEXT.__swift5_reflstr: 0x23

   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_proto: 0x18
   __TEXT.__swift5_types: 0x14
-  __TEXT.__swift5_capture: 0xdf0
-  __TEXT.__oslogstring: 0xc74
-  __TEXT.__unwind_info: 0x370
+  __TEXT.__swift5_capture: 0xf20
+  __TEXT.__oslogstring: 0xce4
+  __TEXT.__unwind_info: 0x390
   __TEXT.__eh_frame: 0xe0
-  __TEXT.__objc_classname: 0x1c
-  __TEXT.__objc_methname: 0x1694
-  __TEXT.__objc_methtype: 0xb1
-  __TEXT.__objc_stubs: 0x2e0
+  __TEXT.__objc_classname: 0x74
+  __TEXT.__objc_methname: 0x189b
+  __TEXT.__objc_methtype: 0xb58
+  __TEXT.__objc_stubs: 0x7c0
   __DATA_CONST.__got: 0xe0
   __DATA_CONST.__const: 0x78
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x298
+  __DATA_CONST.__objc_selrefs: 0x2c8
   __DATA_CONST.__objc_protorefs: 0x8
-  __AUTH_CONST.__auth_got: 0x358
+  __AUTH_CONST.__auth_got: 0x350
   __AUTH_CONST.__auth_ptr: 0x120
-  __AUTH_CONST.__const: 0x2998
-  __AUTH_CONST.__objc_const: 0x280
+  __AUTH_CONST.__const: 0x2d08
+  __AUTH_CONST.__objc_const: 0x290
   __AUTH.__objc_data: 0x48
   __DATA.__data: 0x160
   __DATA.__bss: 0x310
-  __DATA_DIRTY.__objc_data: 0x1c0
+  __DATA_DIRTY.__objc_data: 0x1d0
   __DATA_DIRTY.__data: 0x50
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 6B35A67A-643F-3484-A2CF-A947C0AA5C0B
-  Functions: 658
-  Symbols:   512
+  UUID: 210AE6C5-F63F-3757-9946-F264C81126F1
+  Functions: 698
+  Symbols:   577
   CStrings:  0
 
Symbols:
+ +[CSCloudSharing addParticipantsToShareWithFileOrFolderURL:share:oneTimeParticipantCount:optionsGroups:completionHandler:]
+ +[CSCloudSharing shareFileOrFolderURL:oneTimeParticipantCount:optionsGroups:completionHandler:]
+ _objc_autoreleaseReturnValue
+ _objc_msgSend$addObject:
+ _objc_msgSend$addParticipantsToShare:containerSetupInfo:emailAddresses:phoneNumbers:optionsGroups:withReply:
+ _objc_msgSend$addParticipantsToShare:containerSetupInfo:emailAddresses:phoneNumbers:permissionType:allowOthersToInvite:withReply:
+ _objc_msgSend$addParticipantsToShare:containerSetupInfo:emailAddresses:phoneNumbers:withReply:
+ _objc_msgSend$addParticipantsToShareWithURLWrapper:share:emailAddresses:phoneNumbers:optionsGroups:withReply:
+ _objc_msgSend$addParticipantsToShareWithURLWrapper:share:emailAddresses:phoneNumbers:permissionType:allowOthersToInvite:withReply:
+ _objc_msgSend$addParticipantsToShareWithURLWrapper:share:oneTimeParticipantCount:optionsGroups:withReply:
+ _objc_msgSend$addToCloudKitSharing:containerSetupInfo:emailAddresses:phoneNumbers:accessType:permissionType:allowOthersToInvite:withReply:
+ _objc_msgSend$addToCloudKitSharing:containerSetupInfo:emailAddresses:phoneNumbers:optionsGroups:withReply:
+ _objc_msgSend$addToShareFromSharingURL:containerSetupInfo:emailAddresses:phoneNumbers:accessType:permissionType:allowOthersToInvite:withReply:
+ _objc_msgSend$callForAddParticipantsToShareWithFileOrFolderURL:share:oneTimeParticipantCount:optionsGroups:reply:
+ _objc_msgSend$callForFileSharing:oneTimeParticipantCount:optionsGroups:reply:
+ _objc_msgSend$code
+ _objc_msgSend$coordinateReadingItemAtURL:options:error:byAccessor:
+ _objc_msgSend$currentUserSharingStatusFor:withReply:
+ _objc_msgSend$domain
+ _objc_msgSend$existingShareForFileWithURLWrapper:withReply:
+ _objc_msgSend$forciblyShareFolder:emailAddresses:phoneNumbers:accessType:permissionType:allowOthersToInvite:withReply:
+ _objc_msgSend$forciblyShareFolder:emailAddresses:phoneNumbers:optionsGroups:withReply:
+ _objc_msgSend$getMetadataFromShareFromSharingURL:containerSetupInfo:withReply:
+ _objc_msgSend$init
+ _objc_msgSend$initWithServiceName:
+ _objc_msgSend$interfaceWithProtocol:
+ _objc_msgSend$mailContentFromSharingURL:share:fileURL:appName:appIconData:withReply:
+ _objc_msgSend$remoteObjectProxyWithErrorHandler:
+ _objc_msgSend$removeFromShare:containerSetupInfo:withReply:
+ _objc_msgSend$removeFromShareForFileURL:withReply:
+ _objc_msgSend$removeFromShareFromSharingURL:containerSetupInfo:withReply:
+ _objc_msgSend$resume
+ _objc_msgSend$setClasses:forSelector:argumentIndex:ofReply:
+ _objc_msgSend$setRemoteObjectInterface:
+ _objc_msgSend$sharingStatusFor:withReply:
+ _objc_msgSend$sharingStatusForWithURLWrapper:withReply:
+ _objc_msgSend$startFileSharingWithURLWrapper:emailAddresses:phoneNumbers:accessType:permissionType:allowOthersToInvite:withReply:
+ _objc_msgSend$startFileSharingWithURLWrapper:emailAddresses:phoneNumbers:optionsGroups:withReply:
+ _objc_msgSend$startFileSharingWithURLWrapper:oneTimeParticipantCount:optionsGroups:withReply:
+ _objc_msgSend$updateShare:containerSetupInfo:withReply:
+ _objc_msgSend$userNameAndEmailWithURLWrapper:containerSetupInfo:withReply:
+ _objc_msgSend$wrapperWithURL:readonly:error:
+ block_copy_helper.378
+ block_copy_helper.384
+ block_copy_helper.394
+ block_copy_helper.400
+ block_copy_helper.417
+ block_copy_helper.424
+ block_copy_helper.440
+ block_copy_helper.447
+ block_copy_helper.462
+ block_copy_helper.469
+ block_copy_helper.485
+ block_copy_helper.492
+ block_copy_helper.508
+ block_copy_helper.515
+ block_copy_helper.531
+ block_copy_helper.538
+ block_copy_helper.554
+ block_copy_helper.561
+ block_copy_helper.577
+ block_copy_helper.584
+ block_copy_helper.600
+ block_copy_helper.607
+ block_copy_helper.623
+ block_copy_helper.630
+ block_copy_helper.646
+ block_copy_helper.653
+ block_copy_helper.668
+ block_copy_helper.675
+ block_copy_helper.691
+ block_copy_helper.698
+ block_copy_helper.713
+ block_copy_helper.720
+ block_copy_helper.735
+ block_copy_helper.742
+ block_copy_helper.757
+ block_copy_helper.764
+ block_copy_helper.780
+ block_copy_helper.787
+ block_copy_helper.803
+ block_copy_helper.810
+ block_copy_helper.825
+ block_copy_helper.832
+ block_copy_helper.848
+ block_copy_helper.855
+ block_copy_helper.871
+ block_copy_helper.878
+ block_copy_helper.894
+ block_copy_helper.901
+ block_copy_helper.917
+ block_copy_helper.924
+ block_copy_helper.940
+ block_copy_helper.947
+ block_copy_helper.962
+ block_copy_helper.969
+ block_copy_helper.976
+ block_descriptor.380
+ block_descriptor.386
+ block_descriptor.396
+ block_descriptor.402
+ block_descriptor.419
+ block_descriptor.426
+ block_descriptor.442
+ block_descriptor.449
+ block_descriptor.464
+ block_descriptor.471
+ block_descriptor.487
+ block_descriptor.494
+ block_descriptor.510
+ block_descriptor.517
+ block_descriptor.533
+ block_descriptor.540
+ block_descriptor.556
+ block_descriptor.563
+ block_descriptor.579
+ block_descriptor.586
+ block_descriptor.602
+ block_descriptor.609
+ block_descriptor.625
+ block_descriptor.632
+ block_descriptor.648
+ block_descriptor.655
+ block_descriptor.670
+ block_descriptor.677
+ block_descriptor.693
+ block_descriptor.700
+ block_descriptor.715
+ block_descriptor.722
+ block_descriptor.737
+ block_descriptor.744
+ block_descriptor.759
+ block_descriptor.766
+ block_descriptor.782
+ block_descriptor.789
+ block_descriptor.805
+ block_descriptor.812
+ block_descriptor.827
+ block_descriptor.834
+ block_descriptor.850
+ block_descriptor.857
+ block_descriptor.873
+ block_descriptor.880
+ block_descriptor.896
+ block_descriptor.903
+ block_descriptor.919
+ block_descriptor.926
+ block_descriptor.942
+ block_descriptor.949
+ block_descriptor.964
+ block_descriptor.971
+ block_descriptor.978
+ block_destroy_helper.379
+ block_destroy_helper.385
+ block_destroy_helper.395
+ block_destroy_helper.401
+ block_destroy_helper.418
+ block_destroy_helper.425
+ block_destroy_helper.441
+ block_destroy_helper.448
+ block_destroy_helper.463
+ block_destroy_helper.470
+ block_destroy_helper.486
+ block_destroy_helper.493
+ block_destroy_helper.509
+ block_destroy_helper.516
+ block_destroy_helper.532
+ block_destroy_helper.539
+ block_destroy_helper.555
+ block_destroy_helper.562
+ block_destroy_helper.578
+ block_destroy_helper.585
+ block_destroy_helper.601
+ block_destroy_helper.608
+ block_destroy_helper.624
+ block_destroy_helper.631
+ block_destroy_helper.647
+ block_destroy_helper.654
+ block_destroy_helper.669
+ block_destroy_helper.676
+ block_destroy_helper.692
+ block_destroy_helper.699
+ block_destroy_helper.714
+ block_destroy_helper.721
+ block_destroy_helper.736
+ block_destroy_helper.743
+ block_destroy_helper.758
+ block_destroy_helper.765
+ block_destroy_helper.781
+ block_destroy_helper.788
+ block_destroy_helper.804
+ block_destroy_helper.811
+ block_destroy_helper.826
+ block_destroy_helper.833
+ block_destroy_helper.849
+ block_destroy_helper.856
+ block_destroy_helper.872
+ block_destroy_helper.879
+ block_destroy_helper.895
+ block_destroy_helper.902
+ block_destroy_helper.918
+ block_destroy_helper.925
+ block_destroy_helper.941
+ block_destroy_helper.948
+ block_destroy_helper.963
+ block_destroy_helper.970
+ block_destroy_helper.977
- _objc_retainAutoreleaseReturnValue
- block_copy_helper.385
- block_copy_helper.392
- block_copy_helper.408
- block_copy_helper.415
- block_copy_helper.430
- block_copy_helper.437
- block_copy_helper.453
- block_copy_helper.460
- block_copy_helper.476
- block_copy_helper.483
- block_copy_helper.499
- block_copy_helper.506
- block_copy_helper.522
- block_copy_helper.529
- block_copy_helper.545
- block_copy_helper.552
- block_copy_helper.568
- block_copy_helper.575
- block_copy_helper.591
- block_copy_helper.598
- block_copy_helper.613
- block_copy_helper.620
- block_copy_helper.636
- block_copy_helper.643
- block_copy_helper.658
- block_copy_helper.665
- block_copy_helper.680
- block_copy_helper.687
- block_copy_helper.702
- block_copy_helper.709
- block_copy_helper.725
- block_copy_helper.732
- block_copy_helper.748
- block_copy_helper.755
- block_copy_helper.770
- block_copy_helper.777
- block_copy_helper.793
- block_copy_helper.800
- block_copy_helper.816
- block_copy_helper.823
- block_copy_helper.839
- block_copy_helper.846
- block_copy_helper.862
- block_copy_helper.869
- block_copy_helper.884
- block_copy_helper.891
- block_copy_helper.898
- block_descriptor.387
- block_descriptor.394
- block_descriptor.410
- block_descriptor.417
- block_descriptor.432
- block_descriptor.439
- block_descriptor.455
- block_descriptor.462
- block_descriptor.478
- block_descriptor.485
- block_descriptor.501
- block_descriptor.508
- block_descriptor.524
- block_descriptor.531
- block_descriptor.547
- block_descriptor.554
- block_descriptor.570
- block_descriptor.577
- block_descriptor.593
- block_descriptor.600
- block_descriptor.615
- block_descriptor.622
- block_descriptor.638
- block_descriptor.645
- block_descriptor.660
- block_descriptor.667
- block_descriptor.682
- block_descriptor.689
- block_descriptor.704
- block_descriptor.711
- block_descriptor.727
- block_descriptor.734
- block_descriptor.750
- block_descriptor.757
- block_descriptor.772
- block_descriptor.779
- block_descriptor.795
- block_descriptor.802
- block_descriptor.818
- block_descriptor.825
- block_descriptor.841
- block_descriptor.848
- block_descriptor.864
- block_descriptor.871
- block_descriptor.886
- block_descriptor.893
- block_descriptor.900
- block_destroy_helper.386
- block_destroy_helper.393
- block_destroy_helper.409
- block_destroy_helper.416
- block_destroy_helper.431
- block_destroy_helper.438
- block_destroy_helper.454
- block_destroy_helper.461
- block_destroy_helper.477
- block_destroy_helper.484
- block_destroy_helper.500
- block_destroy_helper.507
- block_destroy_helper.523
- block_destroy_helper.530
- block_destroy_helper.546
- block_destroy_helper.553
- block_destroy_helper.569
- block_destroy_helper.576
- block_destroy_helper.592
- block_destroy_helper.599
- block_destroy_helper.614
- block_destroy_helper.621
- block_destroy_helper.637
- block_destroy_helper.644
- block_destroy_helper.659
- block_destroy_helper.666
- block_destroy_helper.681
- block_destroy_helper.688
- block_destroy_helper.703
- block_destroy_helper.710
- block_destroy_helper.726
- block_destroy_helper.733
- block_destroy_helper.749
- block_destroy_helper.756
- block_destroy_helper.771
- block_destroy_helper.778
- block_destroy_helper.794
- block_destroy_helper.801
- block_destroy_helper.817
- block_destroy_helper.824
- block_destroy_helper.840
- block_destroy_helper.847
- block_destroy_helper.863
- block_destroy_helper.870
- block_destroy_helper.885
- block_destroy_helper.892
- block_destroy_helper.899

```
