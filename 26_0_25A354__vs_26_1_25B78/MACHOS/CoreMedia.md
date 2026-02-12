## CoreMedia

> `/System/Library/Spotlight/CoreMedia.mdimporter/Contents/MacOS/CoreMedia`

```diff

-3255.79.5.9.0
-  __TEXT.__text: 0x0
+3285.11.5.5.0
+  __TEXT.__text: 0x2c80
+  __TEXT.__auth_stubs: 0x4d0
+  __TEXT.__cstring: 0x7a
+  __TEXT.__const: 0x118
+  __TEXT.__unwind_info: 0x88
+  __DATA_CONST.__auth_got: 0x268
+  __DATA_CONST.__got: 0x270
+  __DATA_CONST.__cfstring: 0x80
+  __DATA.__data: 0x38
+  __DATA.__bss: 0x30
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreMedia.framework/Versions/A/CoreMedia

   - /System/Library/Frameworks/MediaToolbox.framework/Versions/A/MediaToolbox
   - /System/Library/Frameworks/VideoToolbox.framework/Versions/A/VideoToolbox
   - /usr/lib/libSystem.B.dylib
-  UUID: F604440D-29CF-338A-B158-49C7067B81B5
-  Functions: 0
-  Symbols:   0
+  UUID: 5BB263EE-3353-3930-8724-D5F7F4E1CC48
+  Functions: 11
+  Symbols:   158
   CStrings:  0
 
Symbols:
+ _AudioFormatGetProperty
+ _AudioFormatGetPropertyInfo
+ _CFArrayAppendValue
+ _CFArrayContainsValue
+ _CFArrayCreate
+ _CFArrayCreateMutable
+ _CFArrayGetCount
+ _CFArrayGetValueAtIndex
+ _CFBundleCopyLocalizationsForPreferences
+ _CFBundleCopyLocalizedString
+ _CFBundleGetBundleWithIdentifier
+ _CFCalendarComposeAbsoluteTime
+ _CFCalendarCopyCurrent
+ _CFDataGetBytePtr
+ _CFDataGetLength
+ _CFDataGetTypeID
+ _CFDateCreate
+ _CFDictionaryAddValue
+ _CFDictionaryApplyFunction
+ _CFDictionaryContainsKey
+ _CFDictionaryCreate
+ _CFDictionaryCreateMutable
+ _CFDictionaryGetCount
+ _CFDictionaryGetKeysAndValues
+ _CFDictionaryGetValue
+ _CFDictionarySetValue
+ _CFEqual
+ _CFGetTypeID
+ _CFNumberCreate
+ _CFNumberGetTypeID
+ _CFNumberGetValue
+ _CFPlugInAddInstanceForFactory
+ _CFPlugInRemoveInstanceForFactory
+ _CFRelease
+ _CFRetain
+ _CFStringAppend
+ _CFStringCompare
+ _CFStringCreateMutable
+ _CFStringCreateWithFormat
+ _CFStringCreateWithSubstring
+ _CFStringGetCString
+ _CFStringGetIntValue
+ _CFStringGetLength
+ _CFStringGetTypeID
+ _CFStringTokenizerAdvanceToNextToken
+ _CFStringTokenizerCreate
+ _CFStringTokenizerGetCurrentTokenRange
+ _CFURLCreateWithFileSystemPath
+ _CFUUIDCreateFromString
+ _CFUUIDCreateFromUUIDBytes
+ _CFUUIDGetConstantUUIDWithBytes
+ _CMAudioFormatDescriptionGetChannelLayout
+ _CMAudioFormatDescriptionGetFormatList
+ _CMAudioFormatDescriptionGetStreamBasicDescription
+ _CMBaseObjectGetVTable
+ _CMByteStreamCreateForFileURL
+ _CMFormatDescriptionGetMediaSubType
+ _CMTimeMakeFromDictionary
+ _FigCFArrayContainsValue
+ _FigCFStringGetCStringPtrAndBufferToFree
+ _FigComputeMovieDimensions
+ _FigFormatReaderCreateForStream
+ _FigFormatReaderGetFigBaseObject
+ _FigThreadRunOnce
+ _FigTrackReaderGetFigBaseObject
+ _FigVideoFormatDescriptionContainsAlphaChannel
+ _MTCopyStringForColorInfo
+ _MTCopyStringsForMediaTypeAndSubType
+ _MTRegisterProfessionalVideoWorkflowFormatReaders
+ _MetadataImporterPluginFactory
+ _VTCopyRAWProcessorExtensionProperties
+ _VTCopyVideoDecoderExtensionProperties
+ _VTRegisterProfessionalVideoWorkflowVideoDecoders
+ ___CFConstantStringClassReference
+ ___stack_chk_fail
+ ___stack_chk_guard
+ __kMDItemAdamID
+ _free
+ _kCFAllocatorDefault
+ _kCFAllocatorSystemDefault
+ _kCFBooleanFalse
+ _kCFBooleanTrue
+ _kCFTypeArrayCallBacks
+ _kCFTypeDictionaryKeyCallBacks
+ _kCFTypeDictionaryValueCallBacks
+ _kFigFileType_AppleM4A
+ _kFigFileType_AppleM4V
+ _kFigFileType_AppleProtectedMPEG4Audio
+ _kFigFileType_AppleProtectedMPEG4Video
+ _kFigFileType_MPEG4Audio
+ _kFigFormatReaderProperty_Duration
+ _kFigFormatReaderProperty_MediaExtensionInfo
+ _kFigFormatReaderProperty_QuickTimeMetadataReader
+ _kFigFormatReaderProperty_QuickTimeUserDataReader
+ _kFigFormatReaderProperty_iTunesMetadataReader
+ _kFigMediaExtensionInfo_NameKey
+ _kFigMetadataItemProperty_Key
+ _kFigQuickTimeMetadataKey_Album
+ _kFigQuickTimeMetadataKey_Artist
+ _kFigQuickTimeMetadataKey_Author
+ _kFigQuickTimeMetadataKey_Comment
+ _kFigQuickTimeMetadataKey_Copyright
+ _kFigQuickTimeMetadataKey_Description
+ _kFigQuickTimeMetadataKey_Director
+ _kFigQuickTimeMetadataKey_DisplayName
+ _kFigQuickTimeMetadataKey_Information
+ _kFigQuickTimeMetadataKey_Keywords
+ _kFigQuickTimeMetadataKey_Location_ISO6709
+ _kFigQuickTimeMetadataKey_Producer
+ _kFigQuickTimeMetadataKey_Software
+ _kFigQuickTimeMetadataKeyspace
+ _kFigTrackProperty_Enabled
+ _kFigTrackProperty_EstimatedDataRate
+ _kFigTrackProperty_FormatDescriptionArray
+ _kFigTrackProperty_TrackName
+ _kFigUserDataKeyspace
+ _kFigiTunesMetadataShortKeyspace
+ _kMDItemAlbum
+ _kMDItemAudioBitRate
+ _kMDItemAudioChannelCount
+ _kMDItemAudioEncodingApplication
+ _kMDItemAudioTrackNumber
+ _kMDItemAuthors
+ _kMDItemCodecs
+ _kMDItemComment
+ _kMDItemComposer
+ _kMDItemCopyright
+ _kMDItemDescription
+ _kMDItemDirector
+ _kMDItemDurationSeconds
+ _kMDItemEncodingApplications
+ _kMDItemGenre
+ _kMDItemInformation
+ _kMDItemKeywords
+ _kMDItemLatitude
+ _kMDItemLongitude
+ _kMDItemMediaExtensions
+ _kMDItemMediaTypes
+ _kMDItemMusicalGenre
+ _kMDItemOriginalFormat
+ _kMDItemOriginalSource
+ _kMDItemPerformers
+ _kMDItemPixelHeight
+ _kMDItemPixelWidth
+ _kMDItemProducer
+ _kMDItemProfileName
+ _kMDItemPurchaseDate
+ _kMDItemRecordingYear
+ _kMDItemStreamable
+ _kMDItemTempo
+ _kMDItemTitle
+ _kMDItemTotalBitRate
+ _kMDItemVideoBitRate
+ _kVTExtensionProperties_ExtensionNameKey
+ _malloc_type_calloc
+ _malloc_type_malloc
+ _sscanf
+ radr://5614542

```
