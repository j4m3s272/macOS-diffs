## VoiceMemos

> `/System/iOSSupport/System/Library/PrivateFrameworks/VoiceMemos.framework/Versions/A/VoiceMemos`

```diff

-1349.0.0.0.0
-  __TEXT.__text: 0x47fd0
+1356.0.0.0.0
+  __TEXT.__text: 0x47ff8
   __TEXT.__auth_stubs: 0xbd0
   __TEXT.__objc_methlist: 0x3d64
   __TEXT.__gcc_except_tab: 0x1850
-  __TEXT.__const: 0x288
-  __TEXT.__cstring: 0x637f
+  __TEXT.__const: 0x290
+  __TEXT.__cstring: 0x63cd
   __TEXT.__oslogstring: 0x2987
   __TEXT.__ustring: 0x22
   __TEXT.__unwind_info: 0x1958
   __TEXT.__objc_classname: 0x811
-  __TEXT.__objc_methname: 0xbbc3
-  __TEXT.__objc_methtype: 0x14e6
+  __TEXT.__objc_methname: 0xbbea
+  __TEXT.__objc_methtype: 0x14f5
   __TEXT.__objc_stubs: 0x8f80
   __DATA_CONST.__got: 0x670
   __DATA_CONST.__const: 0x1d48

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3324E2D9-4974-3542-90F3-C519F778516A
+  UUID: C20B82B9-89F7-3493-B9CE-AA43BDA762F3
   Functions: 1892
-  Symbols:   4771
+  Symbols:   4772
   CStrings:  0
 
Symbols:
+ +[RCSavedRecordingsModel _determineImportabilityOfRecordingWithAudioAsset:preferredFormat:forceRewrite:completionHandler:]
+ +[RCSavedRecordingsModel _determineImportabilityOfRecordingWithAudioAsset:preferredFormat:forceRewrite:completionHandler:].cold.1
+ -[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:forceRewrite:completionHandler:]
+ -[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:forceRewrite:completionHandler:].cold.1
+ -[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:forceRewrite:completionHandler:]
+ -[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:forceRewrite:completionHandler:].cold.1
+ __122+[RCSavedRecordingsModel _determineImportabilityOfRecordingWithAudioAsset:preferredFormat:forceRewrite:completionHandler:]_block_invoke.cold.1
+ __127-[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:forceRewrite:completionHandler:]_block_invoke.103
+ __127-[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:forceRewrite:completionHandler:]_block_invoke.cold.1
+ __143-[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:forceRewrite:completionHandler:]_block_invoke.108
+ __143-[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:forceRewrite:completionHandler:]_block_invoke.cold.1
+ __143-[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:forceRewrite:completionHandler:]_block_invoke.cold.2
+ ___122+[RCSavedRecordingsModel _determineImportabilityOfRecordingWithAudioAsset:preferredFormat:forceRewrite:completionHandler:]_block_invoke
+ ___127-[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:forceRewrite:completionHandler:]_block_invoke
+ ___143-[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:forceRewrite:completionHandler:]_block_invoke
+ ___block_descriptor_81_e8_32s40s48s56s64s72bs_e49_v40?0q8"AVURLAsset"16"NSString"24"NSString"32ls32l8s72l8s40l8s48l8s56l8s64l8
+ _kRCAssetWriterFragmentInterval
+ _objc_msgSend$_determineImportabilityOfRecordingWithAudioAsset:preferredFormat:forceRewrite:completionHandler:
+ _objc_msgSend$_importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:forceRewrite:completionHandler:
+ _objc_msgSend$_importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:forceRewrite:completionHandler:
- +[RCSavedRecordingsModel _determineImportabilityOfRecordingWithAudioAsset:preferredFormat:completionHandler:]
- +[RCSavedRecordingsModel _determineImportabilityOfRecordingWithAudioAsset:preferredFormat:completionHandler:].cold.1
- -[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:completionHandler:]
- -[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:completionHandler:].cold.1
- -[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:completionHandler:]
- -[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:completionHandler:].cold.1
- __109+[RCSavedRecordingsModel _determineImportabilityOfRecordingWithAudioAsset:preferredFormat:completionHandler:]_block_invoke.cold.1
- __114-[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:completionHandler:]_block_invoke.103
- __114-[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:completionHandler:]_block_invoke.cold.1
- __130-[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:completionHandler:]_block_invoke.108
- __130-[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:completionHandler:]_block_invoke.cold.1
- __130-[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:completionHandler:]_block_invoke.cold.2
- ___109+[RCSavedRecordingsModel _determineImportabilityOfRecordingWithAudioAsset:preferredFormat:completionHandler:]_block_invoke
- ___114-[RCSavedRecordingsModel _importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:completionHandler:]_block_invoke
- ___130-[RCSavedRecordingsModel _importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:completionHandler:]_block_invoke
- ___block_descriptor_80_e8_32s40s48s56s64s72bs_e49_v40?0q8"AVURLAsset"16"NSString"24"NSString"32ls32l8s72l8s40l8s48l8s56l8s64l8
- _objc_msgSend$_determineImportabilityOfRecordingWithAudioAsset:preferredFormat:completionHandler:
- _objc_msgSend$_importImportableRecordingWithAudioAsset:name:date:uniqueID:presetName:outputFileType:completionHandler:
- _objc_msgSend$_importRecordingWithSourceAudioURL:name:date:uniqueID:preferredFormat:completionHandler:

```
