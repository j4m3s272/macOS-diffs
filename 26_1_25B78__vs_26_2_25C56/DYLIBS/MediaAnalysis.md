## MediaAnalysis

> `/System/Library/PrivateFrameworks/MediaAnalysis.framework/Versions/A/MediaAnalysis`

```diff

-375.10.1.0.0
-  __TEXT.__text: 0x3dab48
+380.2.1.0.0
+  __TEXT.__text: 0x3dacf4
   __TEXT.__auth_stubs: 0x3930
   __TEXT.__objc_methlist: 0x1c630
   __TEXT.__const: 0x14ab0

   __TEXT.__unwind_info: 0x10018
   __TEXT.__eh_frame: 0x6e0
   __TEXT.__objc_classname: 0x4254
-  __TEXT.__objc_methname: 0x3ac70
-  __TEXT.__objc_methtype: 0xc7b6
+  __TEXT.__objc_methname: 0x3ac7c
+  __TEXT.__objc_methtype: 0xc818
   __TEXT.__objc_stubs: 0x27c20
   __DATA_CONST.__got: 0x1a38
   __DATA_CONST.__const: 0x2f08

   __DATA_CONST.__objc_superrefs: 0xe98
   __DATA_CONST.__objc_arraydata: 0xd50
   __AUTH_CONST.__auth_got: 0x1cb0
-  __AUTH_CONST.__auth_ptr: 0x210
+  __AUTH_CONST.__auth_ptr: 0x220
   __AUTH_CONST.__const: 0x7b00
   __AUTH_CONST.__cfstring: 0x15a20
   __AUTH_CONST.__objc_const: 0x36cf8

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: D163C634-009E-3AD2-84C7-366ABAEF4835
+  UUID: 9253E41D-D09D-3CAD-9EF8-B4451948D886
   Functions: 13036
   Symbols:   33673
   CStrings:  0
Symbols:
+ __101-[VCPMediaAnalyzer findTimeRangesFor:inURLAsset:withOptions:andProgressHandler:andCompletionHandler:]_block_invoke.1031
+ __101-[VCPMediaAnalyzer findTimeRangesFor:inURLAsset:withOptions:andProgressHandler:andCompletionHandler:]_block_invoke.1035
+ __105-[PHPhotoLibrary(MediaAnalysis) mad_performChangesAndWait:activity:cancelBlock:extendTimeoutBlock:error:]_block_invoke.679
+ __105-[PHPhotoLibrary(MediaAnalysis) mad_performChangesAndWait:activity:cancelBlock:extendTimeoutBlock:error:]_block_invoke.680
+ __112-[VCPMediaAnalyzer _analyzeOndemand:forAnalysisTypes:withExistingAnalysis:andOptions:storeAnalysis:cancelBlock:]_block_invoke.929
+ __112-[VCPMediaAnalyzer _analyzeOndemand:forAnalysisTypes:withExistingAnalysis:andOptions:storeAnalysis:cancelBlock:]_block_invoke.930
+ __112-[VCPMediaAnalyzer _analyzeOndemand:forAnalysisTypes:withExistingAnalysis:andOptions:storeAnalysis:cancelBlock:]_block_invoke.933
+ __42-[VCPMobileAssetManager queryMobileAssets]_block_invoke.554
+ __42-[VCPMobileAssetManager queryMobileAssets]_block_invoke.556
+ __48-[VCPMobileAssetManager purgeAllInstalledAssets]_block_invoke.570
+ __56-[VCPMediaAnalyzer _setupMediaAnalysisServiceConnection]_block_invoke.896
+ __56-[VCPMediaAnalyzer _setupMediaAnalysisServiceConnection]_block_invoke.897
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.701
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.704
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.709
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.715
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.727
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.732
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.733
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.735
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.746
+ __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.749
+ __65-[VCPMobileAssetManager downloadMobileAssetIfNeeded:petWatchDog:]_block_invoke.561
+ __65-[VCPMobileAssetManager downloadMobileAssetIfNeeded:petWatchDog:]_block_invoke.563
+ __67-[VCPMediaAnalyzer _getDatabaseSandboxExtensionForPhotoLibraryURL:]_block_invoke.912
+ __69-[VCPMediaAnalyzer analyzeOndemand:pairedURL:forAnalysisTypes:error:]_block_invoke.940
+ __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.715
+ __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.722
+ __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.734
+ __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.741
+ __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.746
+ __84-[VCPMediaAnalyzer _getSandboxExtensionForMediaAnalysisDatabaseWithPhotoLibraryURL:]_block_invoke.901
+ __98-[VCPMediaAnalyzer requestAnalysis:forAssets:withOptions:andProgressHandler:andCompletionHandler:]_block_invoke.985
+ __98-[VCPMediaAnalyzer requestAnalysis:forAssets:withOptions:andProgressHandler:andCompletionHandler:]_block_invoke.988
+ __Block_byref_object_copy_.699
+ __Block_byref_object_dispose_.700
+ __block_literal_global.1022
+ __block_literal_global.1040
+ __block_literal_global.552
+ __block_literal_global.895
+ __block_literal_global.939
+ __block_literal_global.942
+ __block_literal_global.962
+ __block_literal_global.992
+ __block_literal_global.997
- __101-[VCPMediaAnalyzer findTimeRangesFor:inURLAsset:withOptions:andProgressHandler:andCompletionHandler:]_block_invoke.1022
- __101-[VCPMediaAnalyzer findTimeRangesFor:inURLAsset:withOptions:andProgressHandler:andCompletionHandler:]_block_invoke.1026
- __105-[PHPhotoLibrary(MediaAnalysis) mad_performChangesAndWait:activity:cancelBlock:extendTimeoutBlock:error:]_block_invoke.670
- __105-[PHPhotoLibrary(MediaAnalysis) mad_performChangesAndWait:activity:cancelBlock:extendTimeoutBlock:error:]_block_invoke.671
- __112-[VCPMediaAnalyzer _analyzeOndemand:forAnalysisTypes:withExistingAnalysis:andOptions:storeAnalysis:cancelBlock:]_block_invoke.920
- __112-[VCPMediaAnalyzer _analyzeOndemand:forAnalysisTypes:withExistingAnalysis:andOptions:storeAnalysis:cancelBlock:]_block_invoke.921
- __112-[VCPMediaAnalyzer _analyzeOndemand:forAnalysisTypes:withExistingAnalysis:andOptions:storeAnalysis:cancelBlock:]_block_invoke.924
- __42-[VCPMobileAssetManager queryMobileAssets]_block_invoke.545
- __42-[VCPMobileAssetManager queryMobileAssets]_block_invoke.547
- __48-[VCPMobileAssetManager purgeAllInstalledAssets]_block_invoke.561
- __56-[VCPMediaAnalyzer _setupMediaAnalysisServiceConnection]_block_invoke.887
- __56-[VCPMediaAnalyzer _setupMediaAnalysisServiceConnection]_block_invoke.888
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.692
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.695
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.700
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.706
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.714
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.718
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.724
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.726
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.737
- __58-[VCPPhotoAnalyzer analyzeImage:performedAnalyses:cancel:]_block_invoke.740
- __65-[VCPMobileAssetManager downloadMobileAssetIfNeeded:petWatchDog:]_block_invoke.552
- __65-[VCPMobileAssetManager downloadMobileAssetIfNeeded:petWatchDog:]_block_invoke.554
- __67-[VCPMediaAnalyzer _getDatabaseSandboxExtensionForPhotoLibraryURL:]_block_invoke.903
- __69-[VCPMediaAnalyzer analyzeOndemand:pairedURL:forAnalysisTypes:error:]_block_invoke.931
- __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.706
- __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.713
- __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.725
- __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.732
- __74-[VCPMovieAnalyzer analyzeVideoSegment:timerange:forAnalysisTypes:cancel:]_block_invoke.737
- __84-[VCPMediaAnalyzer _getSandboxExtensionForMediaAnalysisDatabaseWithPhotoLibraryURL:]_block_invoke.892
- __98-[VCPMediaAnalyzer requestAnalysis:forAssets:withOptions:andProgressHandler:andCompletionHandler:]_block_invoke.976
- __98-[VCPMediaAnalyzer requestAnalysis:forAssets:withOptions:andProgressHandler:andCompletionHandler:]_block_invoke.979
- __Block_byref_object_copy_.690
- __Block_byref_object_dispose_.691
- __block_literal_global.1013
- __block_literal_global.1031
- __block_literal_global.543
- __block_literal_global.886
- __block_literal_global.930
- __block_literal_global.933
- __block_literal_global.983

```
