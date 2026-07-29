## SpectroKit

> `/System/Library/PrivateFrameworks/SpectroKit.framework/Versions/A/SpectroKit`

```diff

 11.11.2.0.0
-  __TEXT.__text: 0x6d14
-  __TEXT.__auth_stubs: 0x2e0
-  __TEXT.__objc_methlist: 0x394
-  __TEXT.__const: 0x18
-  __TEXT.__oslogstring: 0x1c1
-  __TEXT.__cstring: 0x6f5
-  __TEXT.__unwind_info: 0xe0
-  __TEXT.__objc_classname: 0xb
-  __TEXT.__objc_methname: 0xd47
-  __TEXT.__objc_methtype: 0xed
-  __TEXT.__objc_stubs: 0xd20
-  __DATA_CONST.__got: 0xa0
-  __DATA_CONST.__objc_classlist: 0x8
+  __TEXT.__text: 0x20df4
+  __TEXT.__auth_stubs: 0x590
+  __TEXT.__objc_methlist: 0x1f50
+  __TEXT.__const: 0xf4
+  __TEXT.__oslogstring: 0x3bb
+  __TEXT.__cstring: 0x24e0
+  __TEXT.__gcc_except_tab: 0xd40
+  __TEXT.__ustring: 0xb2
+  __TEXT.__unwind_info: 0x8a8
+  __TEXT.__objc_classname: 0x1f6
+  __TEXT.__objc_methname: 0x4800
+  __TEXT.__objc_methtype: 0x673
+  __TEXT.__objc_stubs: 0x3f80
+  __DATA_CONST.__got: 0x248
+  __DATA_CONST.__const: 0x28
+  __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x408
-  __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__objc_arraydata: 0x68
-  __AUTH_CONST.__auth_got: 0x178
-  __AUTH_CONST.__cfstring: 0x1360
-  __AUTH_CONST.__objc_const: 0x550
-  __AUTH_CONST.__objc_arrayobj: 0x48
+  __DATA_CONST.__objc_selrefs: 0x1440
+  __DATA_CONST.__objc_superrefs: 0xe0
+  __DATA_CONST.__objc_arraydata: 0x3f8
+  __AUTH_CONST.__auth_got: 0x2d8
+  __AUTH_CONST.__const: 0x1d0
+  __AUTH_CONST.__cfstring: 0x3640
+  __AUTH_CONST.__objc_const: 0x3118
+  __AUTH_CONST.__objc_intobj: 0x288
+  __AUTH_CONST.__objc_dictobj: 0x898
+  __AUTH_CONST.__objc_arrayobj: 0x78
+  __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_floatobj: 0x10
-  __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0x64
+  __AUTH.__objc_data: 0x910
+  __DATA.__objc_ivar: 0x2a0
+  __DATA.__data: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A61F1412-7055-3F45-9203-5E625AF54EF0
-  Functions: 90
-  Symbols:   301
+  UUID: AF388A9A-DE69-380B-9084-B89E9FF0BF95
+  Functions: 702
+  Symbols:   1810
   CStrings:  0
 
Symbols:
+ +[CIEXYZ1931_2deg spectralGroupWithScale:]
+ +[CIEXYZ1931_2deg spectralGroupWithScale:fileOverride:]
+ +[EDRManager findMappingEntryWithKey:withValue:forArray:]
+ +[MatrixUtils gaussJordanInvert:lambda:]
+ +[MatrixUtils invertedMatrix:]
+ +[MatrixUtils matrixMultiply:B:]
+ +[MatrixUtils print:]
+ +[MatrixUtils solveAWithC:B:]
+ +[MatrixUtils transpose:]
+ +[Spectro availableCustomCalibrationTypes]
+ +[Spectro availableCustomCalibrationTypes].cold.1
+ +[hlDriver hlStatusFromDictionary:]
+ +[hlDriver mergeDictionary:withError:]
+ +[hlDriver translateWithException:]
+ -[BinaryParser .cxx_destruct]
+ -[BinaryParser buffer]
+ -[BinaryParser getData]
+ -[BinaryParser getDoubleAtOffset:littleEndian:]
+ -[BinaryParser getFloatAtOffset:]
+ -[BinaryParser getFloatAtOffset:littleEndian:]
+ -[BinaryParser getStringAtOffset:maxLength:]
+ -[BinaryParser getUInt16AtOffset:]
+ -[BinaryParser getUInt16AtOffset:littleEndian:]
+ -[BinaryParser getUInt32AtOffset:]
+ -[BinaryParser getUInt32AtOffset:littleEndian:]
+ -[BinaryParser getUInt64AtOffset:]
+ -[BinaryParser getUInt64AtOffset:littleEndian:]
+ -[BinaryParser getUInt8AtOffset:]
+ -[BinaryParser initWithBuffer:]
+ -[BinaryParser initWithSize:]
+ -[BinaryParser init]
+ -[BinaryParser setFloat:atOffset:]
+ -[BinaryParser setFloat:atOffset:littleEndian:]
+ -[BinaryParser setString:atOffset:maxLength:]
+ -[BinaryParser setUInt16:atOffset:]
+ -[BinaryParser setUInt16:atOffset:littleEndian:]
+ -[BinaryParser setUInt32:atOffset:]
+ -[BinaryParser setUInt32:atOffset:littleEndian:]
+ -[BinaryParser setUInt64:atOffset:]
+ -[BinaryParser setUInt64:atOffset:littleEndian:]
+ -[BinaryParser setUInt8:atOffset:]
+ -[CIEXYZ1931_2deg init]
+ -[Colorimeter .cxx_destruct]
+ -[Colorimeter ambientSensitivities]
+ -[Colorimeter ambientTranformationMatrix]
+ -[Colorimeter basePath]
+ -[Colorimeter buildTranformationMatrix]
+ -[Colorimeter calculateAmbientWithRawCounts:]
+ -[Colorimeter calculateXYZWithRawCounts:]
+ -[Colorimeter computeCalibrationMatrixRectWithDeviceXYZ:sensorRGB:]
+ -[Colorimeter computeCalibrationMatrixSquareWithDeviceXYZ:sensorRGB:]
+ -[Colorimeter computeCalibrationMatrixWithDeviceXYZ:sensorRGB:]
+ -[Colorimeter edr]
+ -[Colorimeter getHighestSensitivity]
+ -[Colorimeter init]
+ -[Colorimeter sensitivities]
+ -[Colorimeter setAmbientSensitivities:]
+ -[Colorimeter setAmbientTranformationMatrix:]
+ -[Colorimeter setBasePath:]
+ -[Colorimeter setEDRFromFile:]
+ -[Colorimeter setEdr:]
+ -[Colorimeter setSensitivities:]
+ -[Colorimeter setSensitivitiesFromFile:]
+ -[Colorimeter setTranformationMatrix:]
+ -[Colorimeter tranformationMatrix]
+ -[EDRDescriptor .cxx_destruct]
+ -[EDRDescriptor EDIDName]
+ -[EDRDescriptor YxyDataValid]
+ -[EDRDescriptor comment]
+ -[EDRDescriptor creationTime]
+ -[EDRDescriptor creator]
+ -[EDRDescriptor fileVersion]
+ -[EDRDescriptor getLength]
+ -[EDRDescriptor getTimestampAsNSDate:]
+ -[EDRDescriptor init]
+ -[EDRDescriptor manufacturerID]
+ -[EDRDescriptor mfgNameFromEDID]
+ -[EDRDescriptor modelID]
+ -[EDRDescriptor modelNumber]
+ -[EDRDescriptor numColors]
+ -[EDRDescriptor numWavelengthEntries]
+ -[EDRDescriptor parse:atOffset:]
+ -[EDRDescriptor print]
+ -[EDRDescriptor programVersion]
+ -[EDRDescriptor setComment:]
+ -[EDRDescriptor setCreationTime:]
+ -[EDRDescriptor setCreator:]
+ -[EDRDescriptor setEDIDName:]
+ -[EDRDescriptor setFileVersion:]
+ -[EDRDescriptor setManufacturerID:]
+ -[EDRDescriptor setMfgNameFromEDID:]
+ -[EDRDescriptor setModelID:]
+ -[EDRDescriptor setModelNumber:]
+ -[EDRDescriptor setNumColors:]
+ -[EDRDescriptor setNumWavelengthEntries:]
+ -[EDRDescriptor setProgramVersion:]
+ -[EDRDescriptor setSignature:]
+ -[EDRDescriptor setSpectralDataValid:]
+ -[EDRDescriptor setTechnology:]
+ -[EDRDescriptor setWavelengthEnd:]
+ -[EDRDescriptor setWavelengthIncrement:]
+ -[EDRDescriptor setWavelengthStart:]
+ -[EDRDescriptor setYxyDataValid:]
+ -[EDRDescriptor signature]
+ -[EDRDescriptor spectralDataValid]
+ -[EDRDescriptor summary]
+ -[EDRDescriptor technology]
+ -[EDRDescriptor validate]
+ -[EDRDescriptor wavelengthEnd]
+ -[EDRDescriptor wavelengthIncrement]
+ -[EDRDescriptor wavelengthStart]
+ -[EDRManager .cxx_destruct]
+ -[EDRManager allParsedResources]
+ -[EDRManager calibrationsDirectory]
+ -[EDRManager currentParser]
+ -[EDRManager currentResource]
+ -[EDRManager defaultResourceName]
+ -[EDRManager findTechnologyNameFromFilename:]
+ -[EDRManager i1D3Mapping]
+ -[EDRManager initWithResourceExtension:defaultResourceName:]
+ -[EDRManager injectedResource]
+ -[EDRManager loadAllResources]
+ -[EDRManager onResourceSelectionChanged]
+ -[EDRManager overrideDirectory]
+ -[EDRManager parseMappingWithFile:]
+ -[EDRManager parseResourceData:named:]
+ -[EDRManager resourceExtension]
+ -[EDRManager resourceForName:]
+ -[EDRManager resources]
+ -[EDRManager selectResourceNamed:]
+ -[EDRManager selectedResourceName]
+ -[EDRManager selected]
+ -[EDRManager setDefaultResourceName:]
+ -[EDRManager setI1D3Mapping:]
+ -[EDRManager setInjectedResource:]
+ -[EDRManager setOnResourceSelectionChanged:]
+ -[EDRManager setOverrideDirectory:]
+ -[EDRManager setResourceExtension:]
+ -[EDRManager setResources:]
+ -[EDRManager setSelectedResourceName:]
+ -[EDRManager setTechnologyStrings:]
+ -[EDRManager technologyStrings]
+ -[EDRManager useTemporaryResourceWithData:named:]
+ -[EDRManager validateResources]
+ -[EDRMeasureDataWithYxyAndSpectral .cxx_destruct]
+ -[EDRMeasureDataWithYxyAndSpectral Yxy]
+ -[EDRMeasureDataWithYxyAndSpectral colorName]
+ -[EDRMeasureDataWithYxyAndSpectral colorType]
+ -[EDRMeasureDataWithYxyAndSpectral getLength]
+ -[EDRMeasureDataWithYxyAndSpectral init]
+ -[EDRMeasureDataWithYxyAndSpectral parse:atOffset:]
+ -[EDRMeasureDataWithYxyAndSpectral print]
+ -[EDRMeasureDataWithYxyAndSpectral rgb]
+ -[EDRMeasureDataWithYxyAndSpectral setColorName:]
+ -[EDRMeasureDataWithYxyAndSpectral setColorType:]
+ -[EDRMeasureDataWithYxyAndSpectral setRgb:]
+ -[EDRMeasureDataWithYxyAndSpectral setSignature:]
+ -[EDRMeasureDataWithYxyAndSpectral setYxy:]
+ -[EDRMeasureDataWithYxyAndSpectral signature]
+ -[EDRMeasureDataWithYxyAndSpectral validate]
+ -[EDRParser .cxx_destruct]
+ -[EDRParser descriptor]
+ -[EDRParser getAsSpectralGroup]
+ -[EDRParser getLength]
+ -[EDRParser init]
+ -[EDRParser parse:atOffset:]
+ -[EDRParser print]
+ -[EDRParser setDescriptor:]
+ -[EDRParser setSpectralArray:]
+ -[EDRParser spectralArray]
+ -[EDRParser validate]
+ -[EDRRGBType blue]
+ -[EDRRGBType getLength]
+ -[EDRRGBType green]
+ -[EDRRGBType init]
+ -[EDRRGBType parse:atOffset:]
+ -[EDRRGBType print]
+ -[EDRRGBType red]
+ -[EDRRGBType setBlue:]
+ -[EDRRGBType setGreen:]
+ -[EDRRGBType setRed:]
+ -[EDRRGBType validate]
+ -[EDRSpectral .cxx_destruct]
+ -[EDRSpectral getAsSpectral:]
+ -[EDRSpectral getLength]
+ -[EDRSpectral init]
+ -[EDRSpectral measureDataHeader]
+ -[EDRSpectral parse:atOffset:]
+ -[EDRSpectral print]
+ -[EDRSpectral setMeasureDataHeader:]
+ -[EDRSpectral setSpectralData:]
+ -[EDRSpectral setSpectralDataHeader:]
+ -[EDRSpectral spectralDataHeader]
+ -[EDRSpectral spectralData]
+ -[EDRSpectral validate]
+ -[EDRSpectralHeader .cxx_destruct]
+ -[EDRSpectralHeader getLength]
+ -[EDRSpectralHeader init]
+ -[EDRSpectralHeader numValues]
+ -[EDRSpectralHeader parse:atOffset:]
+ -[EDRSpectralHeader print]
+ -[EDRSpectralHeader setNumValues:]
+ -[EDRSpectralHeader setSignature:]
+ -[EDRSpectralHeader signature]
+ -[EDRSpectralHeader validate]
+ -[EDRYxyType Y]
+ -[EDRYxyType getLength]
+ -[EDRYxyType init]
+ -[EDRYxyType parse:atOffset:]
+ -[EDRYxyType print]
+ -[EDRYxyType setLuminanceY:]
+ -[EDRYxyType setX:]
+ -[EDRYxyType setY:]
+ -[EDRYxyType validate]
+ -[EDRYxyType x]
+ -[EDRYxyType y]
+ -[HLCommandEntry .cxx_destruct]
+ -[HLCommandEntry dump]
+ -[HLCommandEntry handler]
+ -[HLCommandEntry name]
+ -[HLCommandEntry packet]
+ -[HLCommandEntry setDump:]
+ -[HLCommandEntry setHandler:]
+ -[HLCommandEntry setName:]
+ -[HLCommandEntry setPacket:]
+ -[HLCommandPacket .cxx_destruct]
+ -[HLCommandPacket assembledPacket]
+ -[HLCommandPacket buffer]
+ -[HLCommandPacket debugLog]
+ -[HLCommandPacket initWithReportId:majorCmd:minorCmd:reportName:]
+ -[HLCommandPacket majorCmd]
+ -[HLCommandPacket minorCmd]
+ -[HLCommandPacket name]
+ -[HLCommandPacket reportBufferIncludeReportID:]
+ -[HLCommandPacket reportId]
+ -[HLCommandPacket setBuffer:]
+ -[HLCommandPacket setMajorCmd:]
+ -[HLCommandPacket setMinorCmd:]
+ -[HLCommandPacket setName:]
+ -[HLCommandPacket setPayloadByteAtOffset:value:]
+ -[HLCommandPacket setPayloadData:offset:]
+ -[HLCommandPacket setPayloadDataAtOffset:data:length:]
+ -[HLCommandPacket setPayloadUInt16AtOffset:value:bigEndian:]
+ -[HLCommandPacket setReportId:]
+ -[HLCommandProcessor .cxx_destruct]
+ -[HLCommandProcessor _flushCommands]
+ -[HLCommandProcessor addCommandWithName:packet:handler:dump:]
+ -[HLCommandProcessor commands]
+ -[HLCommandProcessor debugMode]
+ -[HLCommandProcessor execute]
+ -[HLCommandProcessor initWithWriter:reader:]
+ -[HLCommandProcessor processIncomingData:length:]
+ -[HLCommandProcessor reader]
+ -[HLCommandProcessor setCommands:]
+ -[HLCommandProcessor setDebugMode:]
+ -[HLCommandProcessor setReader:]
+ -[HLCommandProcessor setWriter:]
+ -[HLCommandProcessor writer]
+ -[HLPayloadBuilder .cxx_destruct]
+ -[HLPayloadBuilder buffer]
+ -[HLPayloadBuilder initWithBuffer:]
+ -[HLPayloadBuilder initWithSize:]
+ -[HLPayloadBuilder readFloatAtOffset:]
+ -[HLPayloadBuilder readFloatAtOffset:littleEndian:]
+ -[HLPayloadBuilder readStringAtOffset:maxLength:]
+ -[HLPayloadBuilder readUInt16AtOffset:]
+ -[HLPayloadBuilder readUInt16AtOffset:littleEndian:]
+ -[HLPayloadBuilder readUInt32AtOffset:]
+ -[HLPayloadBuilder readUInt32AtOffset:littleEndian:]
+ -[HLPayloadBuilder readUInt64AtOffset:]
+ -[HLPayloadBuilder readUInt64AtOffset:littleEndian:]
+ -[HLPayloadBuilder readUInt8AtOffset:]
+ -[HLPayloadBuilder setBuffer:]
+ -[HLPayloadBuilder setFloat:atOffset:]
+ -[HLPayloadBuilder setFloat:atOffset:littleEndian:]
+ -[HLPayloadBuilder setString:atOffset:maxLength:]
+ -[HLPayloadBuilder setUInt16:atOffset:]
+ -[HLPayloadBuilder setUInt16:atOffset:littleEndian:]
+ -[HLPayloadBuilder setUInt32:atOffset:]
+ -[HLPayloadBuilder setUInt32:atOffset:littleEndian:]
+ -[HLPayloadBuilder setUInt64:atOffset:]
+ -[HLPayloadBuilder setUInt64:atOffset:littleEndian:]
+ -[HLPayloadBuilder setUInt8:atOffset:]
+ -[HLPayloadBuilder size]
+ -[HLResponsePacket .cxx_destruct]
+ -[HLResponsePacket buffer]
+ -[HLResponsePacket debugLog:]
+ -[HLResponsePacket description]
+ -[HLResponsePacket dump]
+ -[HLResponsePacket initWithBuffer:reportName:dump:]
+ -[HLResponsePacket name]
+ -[HLResponsePacket payloadByteAtOffset:]
+ -[HLResponsePacket payloadStringAtOffset:length:]
+ -[HLResponsePacket payloadUInt16AtOffset:bigEndian:]
+ -[HLResponsePacket payloadUInt32AtOffset:bigEndian:]
+ -[HLResponsePacket setBuffer:]
+ -[HLResponsePacket setDump:]
+ -[HLResponsePacket setName:]
+ -[HLResponsePacket status]
+ -[HLUSBDevice .cxx_destruct]
+ -[HLUSBDevice closeDevice]
+ -[HLUSBDevice commandProcessor]
+ -[HLUSBDevice dealloc]
+ -[HLUSBDevice debug]
+ -[HLUSBDevice deviceCount]
+ -[HLUSBDevice handleDeviceRemoval:]
+ -[HLUSBDevice initWithDebug:]
+ -[HLUSBDevice isAttached]
+ -[HLUSBDevice onDeviceRemoved]
+ -[HLUSBDevice openDevice]
+ -[HLUSBDevice productId]
+ -[HLUSBDevice sendOutputReportWithReportID:length:data:]
+ -[HLUSBDevice setCommandProcessor:]
+ -[HLUSBDevice setDebug:]
+ -[HLUSBDevice setDeviceCount:]
+ -[HLUSBDevice setOnDeviceRemoved:]
+ -[HLUSBDevice setProductId:]
+ -[HLUSBDevice setVendorId:]
+ -[HLUSBDevice startListening]
+ -[HLUSBDevice stopListening]
+ -[HLUSBDevice vendorId]
+ -[HLUnlockResponsePacket .cxx_destruct]
+ -[HLUnlockResponsePacket convertFromLong:eebuf:]
+ -[HLUnlockResponsePacket convertToLong:outval:]
+ -[HLUnlockResponsePacket createUnlockCodeDC]
+ -[HLUnlockResponsePacket createUnlockCodeXRite]
+ -[HLUnlockResponsePacket createUnlockCode]
+ -[HLUnlockResponsePacket initWithResponse:oemKey:]
+ -[HLUnlockResponsePacket oemKey]
+ -[HLUnlockResponsePacket setOemKey:]
+ -[I1D3ExternalEPROM .cxx_destruct]
+ -[I1D3ExternalEPROM allowedModes]
+ -[I1D3ExternalEPROM ambientHeader]
+ -[I1D3ExternalEPROM ambientSensitivitiesByKey]
+ -[I1D3ExternalEPROM buffer]
+ -[I1D3ExternalEPROM checksum]
+ -[I1D3ExternalEPROM deviceKey]
+ -[I1D3ExternalEPROM header]
+ -[I1D3ExternalEPROM init]
+ -[I1D3ExternalEPROM mapVersion]
+ -[I1D3ExternalEPROM parse:atOffset:]
+ -[I1D3ExternalEPROM password]
+ -[I1D3ExternalEPROM print]
+ -[I1D3ExternalEPROM sensitivitiesByKey]
+ -[I1D3ExternalEPROM setAllowedModes:]
+ -[I1D3ExternalEPROM setAmbientHeader:]
+ -[I1D3ExternalEPROM setAmbientSensitivitiesByKey:]
+ -[I1D3ExternalEPROM setBuffer:]
+ -[I1D3ExternalEPROM setChecksum:]
+ -[I1D3ExternalEPROM setDeviceKey:]
+ -[I1D3ExternalEPROM setHeader:]
+ -[I1D3ExternalEPROM setMapVersion:]
+ -[I1D3ExternalEPROM setPassword:]
+ -[I1D3ExternalEPROM setSensitivitiesByKey:]
+ -[I1D3ExternalEPROM setSpeed:]
+ -[I1D3ExternalEPROM spectralGroupForAmbientSensitivities]
+ -[I1D3ExternalEPROM spectralGroupForRgbSensitivities]
+ -[I1D3ExternalEPROM speed]
+ -[I1D3ExternalEPROM validate]
+ -[I1D3ExternalEPROMCalibration .cxx_destruct]
+ -[I1D3ExternalEPROMCalibration calibrationDescription]
+ -[I1D3ExternalEPROMCalibration getTimestampAsNSDate:]
+ -[I1D3ExternalEPROMCalibration headerTimestamp]
+ -[I1D3ExternalEPROMCalibration init]
+ -[I1D3ExternalEPROMCalibration measMode]
+ -[I1D3ExternalEPROMCalibration parse:atOffset:]
+ -[I1D3ExternalEPROMCalibration print]
+ -[I1D3ExternalEPROMCalibration setCalibrationDescription:]
+ -[I1D3ExternalEPROMCalibration setHeaderTimestamp:]
+ -[I1D3ExternalEPROMCalibration setMeasMode:]
+ -[I1D3ExternalEPROMCalibration validate]
+ -[I1D3ExternalEPROMHeader .cxx_destruct]
+ -[I1D3ExternalEPROMHeader description]
+ -[I1D3ExternalEPROMHeader getTimestampAsNSDate:]
+ -[I1D3ExternalEPROMHeader headerDescription]
+ -[I1D3ExternalEPROMHeader headerFlags]
+ -[I1D3ExternalEPROMHeader headerTimestamp]
+ -[I1D3ExternalEPROMHeader init]
+ -[I1D3ExternalEPROMHeader parse:atOffset:]
+ -[I1D3ExternalEPROMHeader print]
+ -[I1D3ExternalEPROMHeader setHeaderDescription:]
+ -[I1D3ExternalEPROMHeader setHeaderFlags:]
+ -[I1D3ExternalEPROMHeader setHeaderTimestamp:]
+ -[I1D3ExternalEPROMHeader validate]
+ -[I1D3ExternalEPROMSpectral description]
+ -[I1D3ExternalEPROMSpectral init]
+ -[I1D3ExternalEPROMSpectral parse:atOffset:]
+ -[I1D3ExternalEPROMSpectral print]
+ -[I1D3ExternalEPROMSpectral spectralDataAsNumberArrayWithMultiplier:]
+ -[I1D3ExternalEPROMSpectral spectralDataAsNumberArray]
+ -[I1D3ExternalEPROMSpectral spectralData]
+ -[I1D3ExternalEPROMSpectral validate]
+ -[I1D3InternalEPROM .cxx_destruct]
+ -[I1D3InternalEPROM DCFlag]
+ -[I1D3InternalEPROM bootLoaderFlag]
+ -[I1D3InternalEPROM colorMunkiDisplayFlag]
+ -[I1D3InternalEPROM customerSerialNumber]
+ -[I1D3InternalEPROM darkCurrentWithIndex:]
+ -[I1D3InternalEPROM darkCurrent]
+ -[I1D3InternalEPROM deviceNumber]
+ -[I1D3InternalEPROM firstUseDate]
+ -[I1D3InternalEPROM getTimestampAsNSDate:]
+ -[I1D3InternalEPROM hardwareVersion]
+ -[I1D3InternalEPROM init]
+ -[I1D3InternalEPROM isRegistered]
+ -[I1D3InternalEPROM parse:atOffset:]
+ -[I1D3InternalEPROM pk2]
+ -[I1D3InternalEPROM print]
+ -[I1D3InternalEPROM setBootLoaderFlag:]
+ -[I1D3InternalEPROM setColorMunkiDisplayFlag:]
+ -[I1D3InternalEPROM setCustomerSerialNumber:]
+ -[I1D3InternalEPROM setDCFlag:]
+ -[I1D3InternalEPROM setDeviceNumber:]
+ -[I1D3InternalEPROM setFirstUseDate:]
+ -[I1D3InternalEPROM setHardwareVersion:]
+ -[I1D3InternalEPROM setIsRegistered:]
+ -[I1D3InternalEPROM setPk2:]
+ -[I1D3InternalEPROM setTimestampManufactureDate:]
+ -[I1D3InternalEPROM timestampManufactureDate]
+ -[I1D3InternalEPROM validate]
+ -[MatrixUtils init]
+ -[Spectral .cxx_destruct]
+ -[Spectral count]
+ -[Spectral createNormalizeWithHighestValue:]
+ -[Spectral createWeightedWithSpectra:]
+ -[Spectral data]
+ -[Spectral dumpToCSVWithFilename:]
+ -[Spectral endWavelength]
+ -[Spectral getColumns]
+ -[Spectral getHighestValue]
+ -[Spectral getLowestValue]
+ -[Spectral getRows]
+ -[Spectral getValueAtWavelength:]
+ -[Spectral initWithParam:]
+ -[Spectral integrateWithSpectra:]
+ -[Spectral matches:]
+ -[Spectral print]
+ -[Spectral setCount:]
+ -[Spectral setData:]
+ -[Spectral setDataWithParam:]
+ -[Spectral setEndWavelength:]
+ -[Spectral setStartWavelength:]
+ -[Spectral setStepSize:]
+ -[Spectral startWavelength]
+ -[Spectral stepSize]
+ -[Spectral validateSpectral:]
+ -[SpectralGroup .cxx_destruct]
+ -[SpectralGroup dumpToCSVWithFilename:]
+ -[SpectralGroup getBasisMatrixWithRequiredKeys:transpose:targetShape:]
+ -[SpectralGroup getColumns]
+ -[SpectralGroup getFirst]
+ -[SpectralGroup getRows]
+ -[SpectralGroup initWithSpectralData:]
+ -[SpectralGroup linearCombineWithTriColor:]
+ -[SpectralGroup matrixMultiplyWithSpectra:]
+ -[SpectralGroup orderedKeys]
+ -[SpectralGroup print]
+ -[SpectralGroup project:]
+ -[SpectralGroup setOrderedKeys:]
+ -[SpectralGroup setSpectralData:]
+ -[SpectralGroup solveCoefficientsWithSpectral:]
+ -[SpectralGroup spectralData]
+ -[SpectralGroup validate]
+ -[Spectro CalibriteDeviceReference]
+ -[Spectro initCalibriteWithDisplayType:]
+ -[Spectro initCalibriteWithDisplayType:].cold.1
+ -[Spectro initCalibriteWithDisplayType:].cold.2
+ -[Spectro initCalibrite]
+ -[Spectro isValidCustomCalibrationForDisplayType:]
+ -[Spectro isValidCustomCalibrationForDisplayType:].cold.1
+ -[Spectro isValidCustomCalibrationForDisplayType:].cold.2
+ -[Spectro loadEDRFileWithPath:]
+ -[Spectro loadEDRFileWithPath:].cold.1
+ -[Spectro loadEDRFileWithPath:].cold.2
+ -[Spectro loadEDRFileWithPath:].cold.3
+ -[Spectro loadEDRFileWithPath:].cold.4
+ -[Spectro setCalibriteDeviceReference:]
+ -[hlDriver .cxx_destruct]
+ -[hlDriver CIEValuesFromRGBRaw:]
+ -[hlDriver adjustForDarkregister:]
+ -[hlDriver backlightFreqHz]
+ -[hlDriver backlightFreqSyncOption]
+ -[hlDriver calibrationList]
+ -[hlDriver calibration]
+ -[hlDriver close]
+ -[hlDriver colorimeter]
+ -[hlDriver colors]
+ -[hlDriver comms]
+ -[hlDriver count]
+ -[hlDriver destroy]
+ -[hlDriver deviceInfo]
+ -[hlDriver diffuserPosition]
+ -[hlDriver edrManager]
+ -[hlDriver externalEprom]
+ -[hlDriver getDeviceName]
+ -[hlDriver i1d3SupportsAIOMode]
+ -[hlDriver init]
+ -[hlDriver initialize]
+ -[hlDriver integrationTimeMachineTicks]
+ -[hlDriver integrationTimeSecs]
+ -[hlDriver internalEprom]
+ -[hlDriver isAttached]
+ -[hlDriver isConnected]
+ -[hlDriver isOpen]
+ -[hlDriver measureAIOMode]
+ -[hlDriver measureAmbient]
+ -[hlDriver measureAuto]
+ -[hlDriver measureCRTAutoDark]
+ -[hlDriver measurePeriodMode:]
+ -[hlDriver measureRawRGB]
+ -[hlDriver measure]
+ -[hlDriver measurementMode]
+ -[hlDriver onDeviceRemoved]
+ -[hlDriver onEDRSelectionChanged:]
+ -[hlDriver open]
+ -[hlDriver overrideDeviceDefaultsForVendorId:withDeviceId:withKey:]
+ -[hlDriver postProcessAIOAutoResults:]
+ -[hlDriver postProcessCRTAutoDarkResults:]
+ -[hlDriver productKey]
+ -[hlDriver readExternalEProm]
+ -[hlDriver readInternalEProm]
+ -[hlDriver serialNumber]
+ -[hlDriver setBacklightFreqHz:]
+ -[hlDriver setBacklightFreqSyncOption:]
+ -[hlDriver setCalibration:]
+ -[hlDriver setCalibrationFromBuffer:]
+ -[hlDriver setColorimeter:]
+ -[hlDriver setColors:]
+ -[hlDriver setComms:]
+ -[hlDriver setEdrManager:]
+ -[hlDriver setExternalEprom:]
+ -[hlDriver setIntegrationTimeSecs:]
+ -[hlDriver setInternalEprom:]
+ -[hlDriver setIsConnected:]
+ -[hlDriver setMeasurementMode:]
+ -[hlDriver setOnDeviceRemoved:]
+ -[hlDriver setProductKey:]
+ -[hlDriver setSupportFilePathWithPath:]
+ -[hlDriver setTimeout:]
+ -[hlDriver timeout]
+ -[hlDriver toolkitVersion]
+ -[hlDriver validateConnect]
+ -[i1d3DriverComms .cxx_destruct]
+ -[i1d3DriverComms addCommandWithKey:major:minor:payload:handle:]
+ -[i1d3DriverComms addToCurrentResultObject:forKey:]
+ -[i1d3DriverComms checkBatchCompletionForKey:withResponse:]
+ -[i1d3DriverComms currentBatchCompletion]
+ -[i1d3DriverComms currentBatchSemaphore]
+ -[i1d3DriverComms currentExpectedKeys]
+ -[i1d3DriverComms currentReceivedKeys]
+ -[i1d3DriverComms currentResult]
+ -[i1d3DriverComms executeCommandSequence]
+ -[i1d3DriverComms hlDevice]
+ -[i1d3DriverComms init]
+ -[i1d3DriverComms processor]
+ -[i1d3DriverComms resetBatchState]
+ -[i1d3DriverComms responses]
+ -[i1d3DriverComms runCommandBatchWithTimeout:]
+ -[i1d3DriverComms setCurrentBatchCompletion:]
+ -[i1d3DriverComms setCurrentBatchSemaphore:]
+ -[i1d3DriverComms setCurrentExpectedKeys:]
+ -[i1d3DriverComms setCurrentReceivedKeys:]
+ -[i1d3DriverComms setCurrentResult:]
+ -[i1d3DriverComms setHlDevice:]
+ -[i1d3DriverComms setProcessor:]
+ -[i1d3DriverComms setResponses:]
+ -[i1d3DriverComms setSyncLock:]
+ -[i1d3DriverComms setTimeout:]
+ -[i1d3DriverComms setupCommandBatchWithCompletion:]
+ -[i1d3DriverComms startCommandSequence]
+ -[i1d3DriverComms syncLock]
+ -[i1d3DriverComms timeout]
+ GCC_except_table10
+ GCC_except_table11
+ GCC_except_table12
+ GCC_except_table13
+ GCC_except_table14
+ GCC_except_table15
+ GCC_except_table16
+ GCC_except_table17
+ GCC_except_table18
+ GCC_except_table19
+ GCC_except_table2
+ GCC_except_table20
+ GCC_except_table21
+ GCC_except_table23
+ GCC_except_table24
+ GCC_except_table27
+ GCC_except_table29
+ GCC_except_table3
+ GCC_except_table33
+ GCC_except_table36
+ GCC_except_table4
+ GCC_except_table40
+ GCC_except_table41
+ GCC_except_table42
+ GCC_except_table45
+ GCC_except_table47
+ GCC_except_table5
+ GCC_except_table51
+ GCC_except_table53
+ GCC_except_table55
+ GCC_except_table56
+ GCC_except_table57
+ GCC_except_table58
+ GCC_except_table6
+ GCC_except_table7
+ GCC_except_table8
+ GCC_except_table9
+ OBJC_IVAR_$_BinaryParser._buffer
+ OBJC_IVAR_$_Colorimeter._ambientSensitivities
+ OBJC_IVAR_$_Colorimeter._ambientTranformationMatrix
+ OBJC_IVAR_$_Colorimeter._basePath
+ OBJC_IVAR_$_Colorimeter._edr
+ OBJC_IVAR_$_Colorimeter._sensitivities
+ OBJC_IVAR_$_Colorimeter._tranformationMatrix
+ OBJC_IVAR_$_EDRDescriptor._EDIDName
+ OBJC_IVAR_$_EDRDescriptor._YxyDataValid
+ OBJC_IVAR_$_EDRDescriptor._comment
+ OBJC_IVAR_$_EDRDescriptor._creationTime
+ OBJC_IVAR_$_EDRDescriptor._creator
+ OBJC_IVAR_$_EDRDescriptor._fileVersion
+ OBJC_IVAR_$_EDRDescriptor._manufacturerID
+ OBJC_IVAR_$_EDRDescriptor._mfgNameFromEDID
+ OBJC_IVAR_$_EDRDescriptor._modelID
+ OBJC_IVAR_$_EDRDescriptor._modelNumber
+ OBJC_IVAR_$_EDRDescriptor._numColors
+ OBJC_IVAR_$_EDRDescriptor._numWavelengthEntries
+ OBJC_IVAR_$_EDRDescriptor._programVersion
+ OBJC_IVAR_$_EDRDescriptor._signature
+ OBJC_IVAR_$_EDRDescriptor._spectralDataValid
+ OBJC_IVAR_$_EDRDescriptor._technology
+ OBJC_IVAR_$_EDRDescriptor._wavelengthEnd
+ OBJC_IVAR_$_EDRDescriptor._wavelengthIncrement
+ OBJC_IVAR_$_EDRDescriptor._wavelengthStart
+ OBJC_IVAR_$_EDRManager._defaultResourceName
+ OBJC_IVAR_$_EDRManager._i1D3Mapping
+ OBJC_IVAR_$_EDRManager._injectedResource
+ OBJC_IVAR_$_EDRManager._onResourceSelectionChanged
+ OBJC_IVAR_$_EDRManager._overrideDirectory
+ OBJC_IVAR_$_EDRManager._resourceExtension
+ OBJC_IVAR_$_EDRManager._resources
+ OBJC_IVAR_$_EDRManager._selectedResourceName
+ OBJC_IVAR_$_EDRManager._technologyStrings
+ OBJC_IVAR_$_EDRMeasureDataWithYxyAndSpectral._Yxy
+ OBJC_IVAR_$_EDRMeasureDataWithYxyAndSpectral._colorName
+ OBJC_IVAR_$_EDRMeasureDataWithYxyAndSpectral._colorType
+ OBJC_IVAR_$_EDRMeasureDataWithYxyAndSpectral._rgb
+ OBJC_IVAR_$_EDRMeasureDataWithYxyAndSpectral._signature
+ OBJC_IVAR_$_EDRParser._descriptor
+ OBJC_IVAR_$_EDRParser._spectralArray
+ OBJC_IVAR_$_EDRRGBType._blue
+ OBJC_IVAR_$_EDRRGBType._green
+ OBJC_IVAR_$_EDRRGBType._red
+ OBJC_IVAR_$_EDRSpectral._measureDataHeader
+ OBJC_IVAR_$_EDRSpectral._spectralData
+ OBJC_IVAR_$_EDRSpectral._spectralDataHeader
+ OBJC_IVAR_$_EDRSpectralHeader._numValues
+ OBJC_IVAR_$_EDRSpectralHeader._signature
+ OBJC_IVAR_$_EDRYxyType._Y
+ OBJC_IVAR_$_EDRYxyType._x
+ OBJC_IVAR_$_EDRYxyType._y
+ OBJC_IVAR_$_HLCommandEntry._dump
+ OBJC_IVAR_$_HLCommandEntry._handler
+ OBJC_IVAR_$_HLCommandEntry._name
+ OBJC_IVAR_$_HLCommandEntry._packet
+ OBJC_IVAR_$_HLCommandPacket._buffer
+ OBJC_IVAR_$_HLCommandPacket._majorCmd
+ OBJC_IVAR_$_HLCommandPacket._minorCmd
+ OBJC_IVAR_$_HLCommandPacket._name
+ OBJC_IVAR_$_HLCommandPacket._reportId
+ OBJC_IVAR_$_HLCommandProcessor._commands
+ OBJC_IVAR_$_HLCommandProcessor._debugMode
+ OBJC_IVAR_$_HLCommandProcessor._reader
+ OBJC_IVAR_$_HLCommandProcessor._writer
+ OBJC_IVAR_$_HLPayloadBuilder._buffer
+ OBJC_IVAR_$_HLPayloadBuilder._size
+ OBJC_IVAR_$_HLResponsePacket._buffer
+ OBJC_IVAR_$_HLResponsePacket._dump
+ OBJC_IVAR_$_HLResponsePacket._name
+ OBJC_IVAR_$_HLUSBDevice._commandProcessor
+ OBJC_IVAR_$_HLUSBDevice._debug
+ OBJC_IVAR_$_HLUSBDevice._device
+ OBJC_IVAR_$_HLUSBDevice._deviceCount
+ OBJC_IVAR_$_HLUSBDevice._hidManager
+ OBJC_IVAR_$_HLUSBDevice._inputBuffer
+ OBJC_IVAR_$_HLUSBDevice._onDeviceRemoved
+ OBJC_IVAR_$_HLUSBDevice._productId
+ OBJC_IVAR_$_HLUSBDevice._vendorId
+ OBJC_IVAR_$_HLUnlockResponsePacket._oemKey
+ OBJC_IVAR_$_I1D3ExternalEPROM._allowedModes
+ OBJC_IVAR_$_I1D3ExternalEPROM._ambientHeader
+ OBJC_IVAR_$_I1D3ExternalEPROM._ambientSensitivitiesByKey
+ OBJC_IVAR_$_I1D3ExternalEPROM._buffer
+ OBJC_IVAR_$_I1D3ExternalEPROM._checksum
+ OBJC_IVAR_$_I1D3ExternalEPROM._deviceKey
+ OBJC_IVAR_$_I1D3ExternalEPROM._header
+ OBJC_IVAR_$_I1D3ExternalEPROM._mapVersion
+ OBJC_IVAR_$_I1D3ExternalEPROM._password
+ OBJC_IVAR_$_I1D3ExternalEPROM._sensitivitiesByKey
+ OBJC_IVAR_$_I1D3ExternalEPROM._speed
+ OBJC_IVAR_$_I1D3ExternalEPROMCalibration._calibrationDescription
+ OBJC_IVAR_$_I1D3ExternalEPROMCalibration._headerTimestamp
+ OBJC_IVAR_$_I1D3ExternalEPROMCalibration._measMode
+ OBJC_IVAR_$_I1D3ExternalEPROMCalibration.matrix
+ OBJC_IVAR_$_I1D3ExternalEPROMHeader._headerDescription
+ OBJC_IVAR_$_I1D3ExternalEPROMHeader._headerFlags
+ OBJC_IVAR_$_I1D3ExternalEPROMHeader._headerTimestamp
+ OBJC_IVAR_$_I1D3ExternalEPROMSpectral._spectralData
+ OBJC_IVAR_$_I1D3InternalEPROM._DCFlag
+ OBJC_IVAR_$_I1D3InternalEPROM._bootLoaderFlag
+ OBJC_IVAR_$_I1D3InternalEPROM._colorMunkiDisplayFlag
+ OBJC_IVAR_$_I1D3InternalEPROM._customerSerialNumber
+ OBJC_IVAR_$_I1D3InternalEPROM._deviceNumber
+ OBJC_IVAR_$_I1D3InternalEPROM._firstUseDate
+ OBJC_IVAR_$_I1D3InternalEPROM._hardwareVersion
+ OBJC_IVAR_$_I1D3InternalEPROM._isRegistered
+ OBJC_IVAR_$_I1D3InternalEPROM._pk2
+ OBJC_IVAR_$_I1D3InternalEPROM._timestampManufactureDate
+ OBJC_IVAR_$_I1D3InternalEPROM.darkCurrent
+ OBJC_IVAR_$_Spectral._count
+ OBJC_IVAR_$_Spectral._data
+ OBJC_IVAR_$_Spectral._endWavelength
+ OBJC_IVAR_$_Spectral._startWavelength
+ OBJC_IVAR_$_Spectral._stepSize
+ OBJC_IVAR_$_SpectralGroup._orderedKeys
+ OBJC_IVAR_$_SpectralGroup._spectralData
+ OBJC_IVAR_$_Spectro._CalibriteDeviceReference
+ OBJC_IVAR_$_hlDriver._backlightFreqHz
+ OBJC_IVAR_$_hlDriver._backlightFreqSyncOption
+ OBJC_IVAR_$_hlDriver._colorimeter
+ OBJC_IVAR_$_hlDriver._colors
+ OBJC_IVAR_$_hlDriver._comms
+ OBJC_IVAR_$_hlDriver._edrManager
+ OBJC_IVAR_$_hlDriver._externalEprom
+ OBJC_IVAR_$_hlDriver._integrationTimeSecs
+ OBJC_IVAR_$_hlDriver._internalEprom
+ OBJC_IVAR_$_hlDriver._isConnected
+ OBJC_IVAR_$_hlDriver._measurementMode
+ OBJC_IVAR_$_hlDriver._onDeviceRemoved
+ OBJC_IVAR_$_hlDriver._productKey
+ OBJC_IVAR_$_hlDriver._timeout
+ OBJC_IVAR_$_i1d3DriverComms._currentBatchCompletion
+ OBJC_IVAR_$_i1d3DriverComms._currentBatchSemaphore
+ OBJC_IVAR_$_i1d3DriverComms._currentExpectedKeys
+ OBJC_IVAR_$_i1d3DriverComms._currentReceivedKeys
+ OBJC_IVAR_$_i1d3DriverComms._currentResult
+ OBJC_IVAR_$_i1d3DriverComms._hlDevice
+ OBJC_IVAR_$_i1d3DriverComms._processor
+ OBJC_IVAR_$_i1d3DriverComms._responses
+ OBJC_IVAR_$_i1d3DriverComms._syncLock
+ OBJC_IVAR_$_i1d3DriverComms._timeout
+ _CALIBRATION_DESCRIPTION_SIZE
+ _CFRetain
+ _CFRunLoopGetCurrent
+ _CFSetContainsValue
+ _CFSetGetCount
+ _CFSetGetValues
+ _CUSTOMER_SERIAL_NUMBER_LENGTH
+ _DeviceRemovalCallback
+ _HARDWARE_VERSION_LENGTH
+ _HIDInputReportCallback
+ _HLSDK_VersionNumber
+ _HLSDK_VersionString
+ _I1D3_DEVICE_KEY_SIZE
+ _I1D3_PASSWORD_SIZE
+ _IOHIDDeviceRegisterInputReportCallback
+ _IOHIDDeviceScheduleWithRunLoop
+ _IOHIDDeviceSetReport
+ _IOHIDDeviceUnscheduleFromRunLoop
+ _IOHIDManagerClose
+ _IOHIDManagerCopyDevices
+ _IOHIDManagerCreate
+ _IOHIDManagerOpen
+ _IOHIDManagerRegisterDeviceRemovalCallback
+ _IOHIDManagerScheduleWithRunLoop
+ _IOHIDManagerSetDeviceMatching
+ _IOHIDManagerUnscheduleFromRunLoop
+ _MatrixUtilsErrorDomain
+ _NSDefaultRunLoopMode
+ _NSGenericException
+ _NSInternalInconsistencyException
+ _NSInvalidArgumentException
+ _NSLocalizedDescriptionKey
+ _NSRangeException
+ _NSStringFromClass
+ _OBJC_CLASS_$_BinaryParser
+ _OBJC_CLASS_$_CIEXYZ1931_2deg
+ _OBJC_CLASS_$_Colorimeter
+ _OBJC_CLASS_$_EDRDescriptor
+ _OBJC_CLASS_$_EDRManager
+ _OBJC_CLASS_$_EDRMeasureDataWithYxyAndSpectral
+ _OBJC_CLASS_$_EDRParser
+ _OBJC_CLASS_$_EDRRGBType
+ _OBJC_CLASS_$_EDRSpectral
+ _OBJC_CLASS_$_EDRSpectralHeader
+ _OBJC_CLASS_$_EDRYxyType
+ _OBJC_CLASS_$_HLCommandEntry
+ _OBJC_CLASS_$_HLCommandPacket
+ _OBJC_CLASS_$_HLCommandProcessor
+ _OBJC_CLASS_$_HLPayloadBuilder
+ _OBJC_CLASS_$_HLResponsePacket
+ _OBJC_CLASS_$_HLUSBDevice
+ _OBJC_CLASS_$_HLUnlockResponsePacket
+ _OBJC_CLASS_$_I1D3ExternalEPROM
+ _OBJC_CLASS_$_I1D3ExternalEPROMCalibration
+ _OBJC_CLASS_$_I1D3ExternalEPROMHeader
+ _OBJC_CLASS_$_I1D3ExternalEPROMSpectral
+ _OBJC_CLASS_$_I1D3InternalEPROM
+ _OBJC_CLASS_$_MatrixUtils
+ _OBJC_CLASS_$_NSConstantDictionary
+ _OBJC_CLASS_$_NSConstantDoubleNumber
+ _OBJC_CLASS_$_NSConstantIntegerNumber
+ _OBJC_CLASS_$_NSData
+ _OBJC_CLASS_$_NSError
+ _OBJC_CLASS_$_NSException
+ _OBJC_CLASS_$_NSFileManager
+ _OBJC_CLASS_$_NSJSONSerialization
+ _OBJC_CLASS_$_NSMutableData
+ _OBJC_CLASS_$_NSMutableSet
+ _OBJC_CLASS_$_NSPredicate
+ _OBJC_CLASS_$_NSRunLoop
+ _OBJC_CLASS_$_NSScanner
+ _OBJC_CLASS_$_NSSet
+ _OBJC_CLASS_$_NSURL
+ _OBJC_CLASS_$_Spectral
+ _OBJC_CLASS_$_SpectralGroup
+ _OBJC_CLASS_$_hlDriver
+ _OBJC_CLASS_$_i1d3DriverComms
+ _OBJC_EHTYPE_$_NSException
+ _OBJC_METACLASS_$_BinaryParser
+ _OBJC_METACLASS_$_CIEXYZ1931_2deg
+ _OBJC_METACLASS_$_Colorimeter
+ _OBJC_METACLASS_$_EDRDescriptor
+ _OBJC_METACLASS_$_EDRManager
+ _OBJC_METACLASS_$_EDRMeasureDataWithYxyAndSpectral
+ _OBJC_METACLASS_$_EDRParser
+ _OBJC_METACLASS_$_EDRRGBType
+ _OBJC_METACLASS_$_EDRSpectral
+ _OBJC_METACLASS_$_EDRSpectralHeader
+ _OBJC_METACLASS_$_EDRYxyType
+ _OBJC_METACLASS_$_HLCommandEntry
+ _OBJC_METACLASS_$_HLCommandPacket
+ _OBJC_METACLASS_$_HLCommandProcessor
+ _OBJC_METACLASS_$_HLPayloadBuilder
+ _OBJC_METACLASS_$_HLResponsePacket
+ _OBJC_METACLASS_$_HLUSBDevice
+ _OBJC_METACLASS_$_HLUnlockResponsePacket
+ _OBJC_METACLASS_$_I1D3ExternalEPROM
+ _OBJC_METACLASS_$_I1D3ExternalEPROMCalibration
+ _OBJC_METACLASS_$_I1D3ExternalEPROMHeader
+ _OBJC_METACLASS_$_I1D3ExternalEPROMSpectral
+ _OBJC_METACLASS_$_I1D3InternalEPROM
+ _OBJC_METACLASS_$_MatrixUtils
+ _OBJC_METACLASS_$_Spectral
+ _OBJC_METACLASS_$_SpectralGroup
+ _OBJC_METACLASS_$_hlDriver
+ _OBJC_METACLASS_$_i1d3DriverComms
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _PK2_LENGTH
+ __22-[hlDriver deviceInfo]_block_invoke.84
+ __39-[i1d3DriverComms startCommandSequence]_block_invoke.5
+ __Block_object_assign
+ __NSConcreteGlobalBlock
+ __NSConcreteStackBlock
+ __OBJC_$_CLASS_METHODS_CIEXYZ1931_2deg
+ __OBJC_$_CLASS_METHODS_EDRManager
+ __OBJC_$_CLASS_METHODS_MatrixUtils
+ __OBJC_$_CLASS_METHODS_hlDriver
+ __OBJC_$_INSTANCE_METHODS_BinaryParser
+ __OBJC_$_INSTANCE_METHODS_CIEXYZ1931_2deg
+ __OBJC_$_INSTANCE_METHODS_Colorimeter
+ __OBJC_$_INSTANCE_METHODS_EDRDescriptor
+ __OBJC_$_INSTANCE_METHODS_EDRManager
+ __OBJC_$_INSTANCE_METHODS_EDRMeasureDataWithYxyAndSpectral
+ __OBJC_$_INSTANCE_METHODS_EDRParser
+ __OBJC_$_INSTANCE_METHODS_EDRRGBType
+ __OBJC_$_INSTANCE_METHODS_EDRSpectral
+ __OBJC_$_INSTANCE_METHODS_EDRSpectralHeader
+ __OBJC_$_INSTANCE_METHODS_EDRYxyType
+ __OBJC_$_INSTANCE_METHODS_HLCommandEntry
+ __OBJC_$_INSTANCE_METHODS_HLCommandPacket
+ __OBJC_$_INSTANCE_METHODS_HLCommandProcessor
+ __OBJC_$_INSTANCE_METHODS_HLPayloadBuilder
+ __OBJC_$_INSTANCE_METHODS_HLResponsePacket
+ __OBJC_$_INSTANCE_METHODS_HLUSBDevice
+ __OBJC_$_INSTANCE_METHODS_HLUnlockResponsePacket
+ __OBJC_$_INSTANCE_METHODS_I1D3ExternalEPROM
+ __OBJC_$_INSTANCE_METHODS_I1D3ExternalEPROMCalibration
+ __OBJC_$_INSTANCE_METHODS_I1D3ExternalEPROMHeader
+ __OBJC_$_INSTANCE_METHODS_I1D3ExternalEPROMSpectral
+ __OBJC_$_INSTANCE_METHODS_I1D3InternalEPROM
+ __OBJC_$_INSTANCE_METHODS_MatrixUtils
+ __OBJC_$_INSTANCE_METHODS_Spectral
+ __OBJC_$_INSTANCE_METHODS_SpectralGroup
+ __OBJC_$_INSTANCE_METHODS_hlDriver
+ __OBJC_$_INSTANCE_METHODS_i1d3DriverComms
+ __OBJC_$_INSTANCE_VARIABLES_BinaryParser
+ __OBJC_$_INSTANCE_VARIABLES_Colorimeter
+ __OBJC_$_INSTANCE_VARIABLES_EDRDescriptor
+ __OBJC_$_INSTANCE_VARIABLES_EDRManager
+ __OBJC_$_INSTANCE_VARIABLES_EDRMeasureDataWithYxyAndSpectral
+ __OBJC_$_INSTANCE_VARIABLES_EDRParser
+ __OBJC_$_INSTANCE_VARIABLES_EDRRGBType
+ __OBJC_$_INSTANCE_VARIABLES_EDRSpectral
+ __OBJC_$_INSTANCE_VARIABLES_EDRSpectralHeader
+ __OBJC_$_INSTANCE_VARIABLES_EDRYxyType
+ __OBJC_$_INSTANCE_VARIABLES_HLCommandEntry
+ __OBJC_$_INSTANCE_VARIABLES_HLCommandPacket
+ __OBJC_$_INSTANCE_VARIABLES_HLCommandProcessor
+ __OBJC_$_INSTANCE_VARIABLES_HLPayloadBuilder
+ __OBJC_$_INSTANCE_VARIABLES_HLResponsePacket
+ __OBJC_$_INSTANCE_VARIABLES_HLUSBDevice
+ __OBJC_$_INSTANCE_VARIABLES_HLUnlockResponsePacket
+ __OBJC_$_INSTANCE_VARIABLES_I1D3ExternalEPROM
+ __OBJC_$_INSTANCE_VARIABLES_I1D3ExternalEPROMCalibration
+ __OBJC_$_INSTANCE_VARIABLES_I1D3ExternalEPROMHeader
+ __OBJC_$_INSTANCE_VARIABLES_I1D3ExternalEPROMSpectral
+ __OBJC_$_INSTANCE_VARIABLES_I1D3InternalEPROM
+ __OBJC_$_INSTANCE_VARIABLES_Spectral
+ __OBJC_$_INSTANCE_VARIABLES_SpectralGroup
+ __OBJC_$_INSTANCE_VARIABLES_hlDriver
+ __OBJC_$_INSTANCE_VARIABLES_i1d3DriverComms
+ __OBJC_$_PROP_LIST_BinaryParser
+ __OBJC_$_PROP_LIST_Colorimeter
+ __OBJC_$_PROP_LIST_EDRDescriptor
+ __OBJC_$_PROP_LIST_EDRManager
+ __OBJC_$_PROP_LIST_EDRMeasureDataWithYxyAndSpectral
+ __OBJC_$_PROP_LIST_EDRParser
+ __OBJC_$_PROP_LIST_EDRRGBType
+ __OBJC_$_PROP_LIST_EDRSpectral
+ __OBJC_$_PROP_LIST_EDRSpectralHeader
+ __OBJC_$_PROP_LIST_EDRYxyType
+ __OBJC_$_PROP_LIST_HLCommandEntry
+ __OBJC_$_PROP_LIST_HLCommandPacket
+ __OBJC_$_PROP_LIST_HLCommandProcessor
+ __OBJC_$_PROP_LIST_HLPayloadBuilder
+ __OBJC_$_PROP_LIST_HLResponsePacket
+ __OBJC_$_PROP_LIST_HLUSBDevice
+ __OBJC_$_PROP_LIST_HLUnlockResponsePacket
+ __OBJC_$_PROP_LIST_I1D3ExternalEPROM
+ __OBJC_$_PROP_LIST_I1D3ExternalEPROMCalibration
+ __OBJC_$_PROP_LIST_I1D3ExternalEPROMHeader
+ __OBJC_$_PROP_LIST_I1D3InternalEPROM
+ __OBJC_$_PROP_LIST_Spectral
+ __OBJC_$_PROP_LIST_SpectralGroup
+ __OBJC_$_PROP_LIST_hlDriver
+ __OBJC_$_PROP_LIST_i1d3DriverComms
+ __OBJC_CLASS_RO_$_BinaryParser
+ __OBJC_CLASS_RO_$_CIEXYZ1931_2deg
+ __OBJC_CLASS_RO_$_Colorimeter
+ __OBJC_CLASS_RO_$_EDRDescriptor
+ __OBJC_CLASS_RO_$_EDRManager
+ __OBJC_CLASS_RO_$_EDRMeasureDataWithYxyAndSpectral
+ __OBJC_CLASS_RO_$_EDRParser
+ __OBJC_CLASS_RO_$_EDRRGBType
+ __OBJC_CLASS_RO_$_EDRSpectral
+ __OBJC_CLASS_RO_$_EDRSpectralHeader
+ __OBJC_CLASS_RO_$_EDRYxyType
+ __OBJC_CLASS_RO_$_HLCommandEntry
+ __OBJC_CLASS_RO_$_HLCommandPacket
+ __OBJC_CLASS_RO_$_HLCommandProcessor
+ __OBJC_CLASS_RO_$_HLPayloadBuilder
+ __OBJC_CLASS_RO_$_HLResponsePacket
+ __OBJC_CLASS_RO_$_HLUSBDevice
+ __OBJC_CLASS_RO_$_HLUnlockResponsePacket
+ __OBJC_CLASS_RO_$_I1D3ExternalEPROM
+ __OBJC_CLASS_RO_$_I1D3ExternalEPROMCalibration
+ __OBJC_CLASS_RO_$_I1D3ExternalEPROMHeader
+ __OBJC_CLASS_RO_$_I1D3ExternalEPROMSpectral
+ __OBJC_CLASS_RO_$_I1D3InternalEPROM
+ __OBJC_CLASS_RO_$_MatrixUtils
+ __OBJC_CLASS_RO_$_Spectral
+ __OBJC_CLASS_RO_$_SpectralGroup
+ __OBJC_CLASS_RO_$_hlDriver
+ __OBJC_CLASS_RO_$_i1d3DriverComms
+ __OBJC_METACLASS_RO_$_BinaryParser
+ __OBJC_METACLASS_RO_$_CIEXYZ1931_2deg
+ __OBJC_METACLASS_RO_$_Colorimeter
+ __OBJC_METACLASS_RO_$_EDRDescriptor
+ __OBJC_METACLASS_RO_$_EDRManager
+ __OBJC_METACLASS_RO_$_EDRMeasureDataWithYxyAndSpectral
+ __OBJC_METACLASS_RO_$_EDRParser
+ __OBJC_METACLASS_RO_$_EDRRGBType
+ __OBJC_METACLASS_RO_$_EDRSpectral
+ __OBJC_METACLASS_RO_$_EDRSpectralHeader
+ __OBJC_METACLASS_RO_$_EDRYxyType
+ __OBJC_METACLASS_RO_$_HLCommandEntry
+ __OBJC_METACLASS_RO_$_HLCommandPacket
+ __OBJC_METACLASS_RO_$_HLCommandProcessor
+ __OBJC_METACLASS_RO_$_HLPayloadBuilder
+ __OBJC_METACLASS_RO_$_HLResponsePacket
+ __OBJC_METACLASS_RO_$_HLUSBDevice
+ __OBJC_METACLASS_RO_$_HLUnlockResponsePacket
+ __OBJC_METACLASS_RO_$_I1D3ExternalEPROM
+ __OBJC_METACLASS_RO_$_I1D3ExternalEPROMCalibration
+ __OBJC_METACLASS_RO_$_I1D3ExternalEPROMHeader
+ __OBJC_METACLASS_RO_$_I1D3ExternalEPROMSpectral
+ __OBJC_METACLASS_RO_$_I1D3InternalEPROM
+ __OBJC_METACLASS_RO_$_MatrixUtils
+ __OBJC_METACLASS_RO_$_Spectral
+ __OBJC_METACLASS_RO_$_SpectralGroup
+ __OBJC_METACLASS_RO_$_hlDriver
+ __OBJC_METACLASS_RO_$_i1d3DriverComms
+ __Unwind_Resume
+ ___16-[hlDriver open]_block_invoke
+ ___16-[hlDriver open]_block_invoke_2
+ ___17-[hlDriver close]_block_invoke
+ ___22-[hlDriver deviceInfo]_block_invoke
+ ___22-[hlDriver deviceInfo]_block_invoke_2
+ ___22-[hlDriver deviceInfo]_block_invoke_3
+ ___22-[hlDriver deviceInfo]_block_invoke_4
+ ___22-[hlDriver initialize]_block_invoke
+ ___26-[hlDriver measureAIOMode]_block_invoke
+ ___28-[hlDriver diffuserPosition]_block_invoke
+ ___29-[hlDriver readExternalEProm]_block_invoke
+ ___29-[hlDriver readInternalEProm]_block_invoke
+ ___30-[hlDriver measureCRTAutoDark]_block_invoke
+ ___30-[hlDriver measurePeriodMode:]_block_invoke
+ ___35-[HLUSBDevice handleDeviceRemoval:]_block_invoke
+ ___39-[i1d3DriverComms startCommandSequence]_block_invoke
+ ___40-[Colorimeter setSensitivitiesFromFile:]_block_invoke
+ ___57+[EDRManager findMappingEntryWithKey:withValue:forArray:]_block_invoke
+ ___64-[i1d3DriverComms addCommandWithKey:major:minor:payload:handle:]_block_invoke
+ ___NSArray0__struct
+ ___block_descriptor_32_e13_"NSData"8?0l
+ ___block_descriptor_40_e8_32s_e22_v24?0"NSString"8^B16l
+ ___block_descriptor_40_e8_32s_e5_v8?0l
+ ___block_descriptor_40_e8_32w_e18_v16?0"NSString"8l
+ ___block_descriptor_40_e8_32w_e19_B20?0C8"NSData"12l
+ ___block_descriptor_40_e8_32w_e26_v16?0"HLResponsePacket"8l
+ ___block_descriptor_44_e8_32s_e26_v16?0"HLResponsePacket"8l
+ ___block_descriptor_48_e8_32s40s_e29_B32?0"NSDictionary"8Q16^B24l
+ ___block_descriptor_48_e8_32s_e26_v16?0"HLResponsePacket"8l
+ ___block_descriptor_56_e8_32s40bs48w_e26_v16?0"HLResponsePacket"8l
+ ___block_literal_global
+ ___copy_helper_block_e8_32s
+ ___copy_helper_block_e8_32s40b48w
+ ___copy_helper_block_e8_32s40s
+ ___copy_helper_block_e8_32w
+ ___destroy_helper_block_e8_32s
+ ___destroy_helper_block_e8_32s40s
+ ___destroy_helper_block_e8_32s40s48w
+ ___destroy_helper_block_e8_32w
+ ___kCFBooleanFalse
+ ___kCFBooleanTrue
+ ___objc_personality_v0
+ __dispatch_main_q
+ _bzero
+ _dispatch_async
+ _dispatch_semaphore_create
+ _dispatch_semaphore_signal
+ _dispatch_semaphore_wait
+ _dispatch_time
+ _fmod
+ _free
+ _kCFRunLoopDefaultMode
+ _kI1D3EPROMCalDataHeaderDescriptionLength
+ _kYxyPaddingLength
+ _ldexp
+ _memcpy
+ _objc_begin_catch
+ _objc_copyWeak
+ _objc_destroyWeak
+ _objc_end_catch
+ _objc_exception_throw
+ _objc_initWeak
+ _objc_loadWeakRetained
+ _objc_msgSend$CIEValuesFromRGBRaw:
+ _objc_msgSend$CalibriteDeviceReference
+ _objc_msgSend$EDIDName
+ _objc_msgSend$JSONObjectWithData:options:error:
+ _objc_msgSend$URLByAppendingPathComponent:
+ _objc_msgSend$Y
+ _objc_msgSend$Yxy
+ _objc_msgSend$YxyDataValid
+ _objc_msgSend$addCommandWithKey:major:minor:payload:handle:
+ _objc_msgSend$addCommandWithName:packet:handler:dump:
+ _objc_msgSend$addEntriesFromDictionary:
+ _objc_msgSend$addToCurrentResultObject:forKey:
+ _objc_msgSend$adjustForDarkregister:
+ _objc_msgSend$allParsedResources
+ _objc_msgSend$allowedModes
+ _objc_msgSend$ambientHeader
+ _objc_msgSend$ambientSensitivities
+ _objc_msgSend$ambientSensitivitiesByKey
+ _objc_msgSend$ambientTranformationMatrix
+ _objc_msgSend$appendBytes:length:
+ _objc_msgSend$appendData:
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$arrayWithObject:
+ _objc_msgSend$assembledPacket
+ _objc_msgSend$backlightFreqHz
+ _objc_msgSend$backlightFreqSyncOption
+ _objc_msgSend$basePath
+ _objc_msgSend$blue
+ _objc_msgSend$boolValue
+ _objc_msgSend$buffer
+ _objc_msgSend$buildTranformationMatrix
+ _objc_msgSend$bundleForClass:
+ _objc_msgSend$bytes
+ _objc_msgSend$calculateXYZWithRawCounts:
+ _objc_msgSend$calibration
+ _objc_msgSend$calibrationsDirectory
+ _objc_msgSend$caseInsensitiveCompare:
+ _objc_msgSend$checkBatchCompletionForKey:withResponse:
+ _objc_msgSend$checksum
+ _objc_msgSend$closeDevice
+ _objc_msgSend$code
+ _objc_msgSend$colorName
+ _objc_msgSend$colorType
+ _objc_msgSend$colorimeter
+ _objc_msgSend$colors
+ _objc_msgSend$commandProcessor
+ _objc_msgSend$commands
+ _objc_msgSend$comment
+ _objc_msgSend$comms
+ _objc_msgSend$computeCalibrationMatrixRectWithDeviceXYZ:sensorRGB:
+ _objc_msgSend$computeCalibrationMatrixSquareWithDeviceXYZ:sensorRGB:
+ _objc_msgSend$computeCalibrationMatrixWithDeviceXYZ:sensorRGB:
+ _objc_msgSend$contentsOfDirectoryAtPath:error:
+ _objc_msgSend$contentsOfDirectoryAtURL:includingPropertiesForKeys:options:error:
+ _objc_msgSend$convertFromLong:eebuf:
+ _objc_msgSend$convertToLong:outval:
+ _objc_msgSend$createDirectoryAtPath:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$createUnlockCodeXRite
+ _objc_msgSend$creationTime
+ _objc_msgSend$creator
+ _objc_msgSend$currentBatchCompletion
+ _objc_msgSend$currentBatchSemaphore
+ _objc_msgSend$currentDirectoryPath
+ _objc_msgSend$currentExpectedKeys
+ _objc_msgSend$currentParser
+ _objc_msgSend$currentReceivedKeys
+ _objc_msgSend$currentResource
+ _objc_msgSend$currentResult
+ _objc_msgSend$currentRunLoop
+ _objc_msgSend$customerSerialNumber
+ _objc_msgSend$darkCurrentWithIndex:
+ _objc_msgSend$data
+ _objc_msgSend$dataUsingEncoding:
+ _objc_msgSend$dataWithBytes:length:
+ _objc_msgSend$dataWithCapacity:
+ _objc_msgSend$dataWithContentsOfFile:
+ _objc_msgSend$dataWithContentsOfURL:
+ _objc_msgSend$dataWithContentsOfURL:options:error:
+ _objc_msgSend$dataWithLength:
+ _objc_msgSend$dateWithTimeIntervalSince1970:
+ _objc_msgSend$dateWithTimeIntervalSinceNow:
+ _objc_msgSend$debug
+ _objc_msgSend$debugMode
+ _objc_msgSend$defaultManager
+ _objc_msgSend$defaultResourceName
+ _objc_msgSend$description
+ _objc_msgSend$descriptor
+ _objc_msgSend$deviceCount
+ _objc_msgSend$deviceInfo
+ _objc_msgSend$deviceKey
+ _objc_msgSend$dump
+ _objc_msgSend$dumpToCSVWithFilename:
+ _objc_msgSend$edr
+ _objc_msgSend$edrManager
+ _objc_msgSend$endWavelength
+ _objc_msgSend$enumerateLinesUsingBlock:
+ _objc_msgSend$errorWithDomain:code:userInfo:
+ _objc_msgSend$exceptionWithName:reason:userInfo:
+ _objc_msgSend$execute
+ _objc_msgSend$executeCommandSequence
+ _objc_msgSend$externalEprom
+ _objc_msgSend$fileExistsAtPath:
+ _objc_msgSend$fileExistsAtPath:isDirectory:
+ _objc_msgSend$fileURLWithPath:
+ _objc_msgSend$fileVersion
+ _objc_msgSend$filteredArrayUsingPredicate:
+ _objc_msgSend$findMappingEntryWithKey:withValue:forArray:
+ _objc_msgSend$findTechnologyNameFromFilename:
+ _objc_msgSend$firstObject
+ _objc_msgSend$gaussJordanInvert:lambda:
+ _objc_msgSend$getAsSpectral:
+ _objc_msgSend$getAsSpectralGroup
+ _objc_msgSend$getBasisMatrixWithRequiredKeys:transpose:targetShape:
+ _objc_msgSend$getBytes:range:
+ _objc_msgSend$getColumns
+ _objc_msgSend$getData
+ _objc_msgSend$getDeviceName
+ _objc_msgSend$getDoubleAtOffset:littleEndian:
+ _objc_msgSend$getFirst
+ _objc_msgSend$getFloatAtOffset:
+ _objc_msgSend$getFloatAtOffset:littleEndian:
+ _objc_msgSend$getHighestValue
+ _objc_msgSend$getLength
+ _objc_msgSend$getStringAtOffset:maxLength:
+ _objc_msgSend$getTimestampAsNSDate:
+ _objc_msgSend$getUInt16AtOffset:
+ _objc_msgSend$getUInt16AtOffset:littleEndian:
+ _objc_msgSend$getUInt32AtOffset:
+ _objc_msgSend$getUInt32AtOffset:littleEndian:
+ _objc_msgSend$getUInt64AtOffset:
+ _objc_msgSend$getUInt64AtOffset:littleEndian:
+ _objc_msgSend$getUInt8AtOffset:
+ _objc_msgSend$getValueAtWavelength:
+ _objc_msgSend$green
+ _objc_msgSend$handleDeviceRemoval:
+ _objc_msgSend$handler
+ _objc_msgSend$hasSuffix:
+ _objc_msgSend$header
+ _objc_msgSend$hlDevice
+ _objc_msgSend$i1D3Mapping
+ _objc_msgSend$indexOfObjectPassingTest:
+ _objc_msgSend$initCalibriteWithDisplayType:
+ _objc_msgSend$initWithBuffer:
+ _objc_msgSend$initWithBuffer:reportName:dump:
+ _objc_msgSend$initWithData:encoding:
+ _objc_msgSend$initWithDebug:
+ _objc_msgSend$initWithParam:
+ _objc_msgSend$initWithReportId:majorCmd:minorCmd:reportName:
+ _objc_msgSend$initWithResourceExtension:defaultResourceName:
+ _objc_msgSend$initWithResponse:oemKey:
+ _objc_msgSend$initWithSize:
+ _objc_msgSend$initWithSpectralData:
+ _objc_msgSend$initWithWriter:reader:
+ _objc_msgSend$initialize
+ _objc_msgSend$injectedResource
+ _objc_msgSend$integrateWithSpectra:
+ _objc_msgSend$integrationTimeMachineTicks
+ _objc_msgSend$integrationTimeSecs
+ _objc_msgSend$internalEprom
+ _objc_msgSend$invertedMatrix:
+ _objc_msgSend$isAttached
+ _objc_msgSend$isConnected
+ _objc_msgSend$isEqual:
+ _objc_msgSend$isEqualToNumber:
+ _objc_msgSend$isOpen
+ _objc_msgSend$isReadableFileAtPath:
+ _objc_msgSend$isValidCustomCalibrationForDisplayType:
+ _objc_msgSend$lastPathComponent
+ _objc_msgSend$loadAllResources
+ _objc_msgSend$loadEDRFileWithPath:
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$lowercaseString
+ _objc_msgSend$majorCmd
+ _objc_msgSend$manufacturerID
+ _objc_msgSend$matches:
+ _objc_msgSend$matrixMultiply:B:
+ _objc_msgSend$matrixMultiplyWithSpectra:
+ _objc_msgSend$measureAIOMode
+ _objc_msgSend$measureAuto
+ _objc_msgSend$measureCRTAutoDark
+ _objc_msgSend$measureDataHeader
+ _objc_msgSend$measureRawRGB
+ _objc_msgSend$measurementMode
+ _objc_msgSend$mergeDictionary:withError:
+ _objc_msgSend$mfgNameFromEDID
+ _objc_msgSend$minorCmd
+ _objc_msgSend$minusSet:
+ _objc_msgSend$modelID
+ _objc_msgSend$modelNumber
+ _objc_msgSend$mutableBytes
+ _objc_msgSend$name
+ _objc_msgSend$numColors
+ _objc_msgSend$numValues
+ _objc_msgSend$numWavelengthEntries
+ _objc_msgSend$numberWithBool:
+ _objc_msgSend$numberWithFloat:
+ _objc_msgSend$numberWithInteger:
+ _objc_msgSend$numberWithUnsignedChar:
+ _objc_msgSend$numberWithUnsignedInt:
+ _objc_msgSend$numberWithUnsignedInteger:
+ _objc_msgSend$numberWithUnsignedShort:
+ _objc_msgSend$objectForInfoDictionaryKey:
+ _objc_msgSend$objectForKeyedSubscript:
+ _objc_msgSend$oemKey
+ _objc_msgSend$onDeviceRemoved
+ _objc_msgSend$onEDRSelectionChanged:
+ _objc_msgSend$onResourceSelectionChanged
+ _objc_msgSend$open
+ _objc_msgSend$openDevice
+ _objc_msgSend$orderedKeys
+ _objc_msgSend$overrideDeviceDefaultsForVendorId:withDeviceId:withKey:
+ _objc_msgSend$overrideDirectory
+ _objc_msgSend$packet
+ _objc_msgSend$parse:atOffset:
+ _objc_msgSend$parseMappingWithFile:
+ _objc_msgSend$parseResourceData:named:
+ _objc_msgSend$password
+ _objc_msgSend$path
+ _objc_msgSend$pathExtension
+ _objc_msgSend$payloadByteAtOffset:
+ _objc_msgSend$payloadStringAtOffset:length:
+ _objc_msgSend$payloadUInt16AtOffset:bigEndian:
+ _objc_msgSend$payloadUInt32AtOffset:bigEndian:
+ _objc_msgSend$postProcessAIOAutoResults:
+ _objc_msgSend$postProcessCRTAutoDarkResults:
+ _objc_msgSend$predicateWithFormat:
+ _objc_msgSend$print
+ _objc_msgSend$processIncomingData:length:
+ _objc_msgSend$processor
+ _objc_msgSend$productId
+ _objc_msgSend$productKey
+ _objc_msgSend$programVersion
+ _objc_msgSend$raise:format:
+ _objc_msgSend$readExternalEProm
+ _objc_msgSend$readFloatAtOffset:littleEndian:
+ _objc_msgSend$readInternalEProm
+ _objc_msgSend$readStringAtOffset:maxLength:
+ _objc_msgSend$readUInt16AtOffset:littleEndian:
+ _objc_msgSend$readUInt32AtOffset:littleEndian:
+ _objc_msgSend$readUInt64AtOffset:littleEndian:
+ _objc_msgSend$readUInt8AtOffset:
+ _objc_msgSend$reason
+ _objc_msgSend$red
+ _objc_msgSend$removeAllObjects
+ _objc_msgSend$replaceBytesInRange:withBytes:
+ _objc_msgSend$replaceBytesInRange:withBytes:length:
+ _objc_msgSend$reportId
+ _objc_msgSend$resetBatchState
+ _objc_msgSend$resourceExtension
+ _objc_msgSend$resourceForName:
+ _objc_msgSend$resourcePath
+ _objc_msgSend$resourceURL
+ _objc_msgSend$resources
+ _objc_msgSend$responses
+ _objc_msgSend$rgb
+ _objc_msgSend$runCommandBatchWithTimeout:
+ _objc_msgSend$runMode:beforeDate:
+ _objc_msgSend$scanInteger:
+ _objc_msgSend$scanString:intoString:
+ _objc_msgSend$scanUpToString:intoString:
+ _objc_msgSend$scannerWithString:
+ _objc_msgSend$selectResourceNamed:
+ _objc_msgSend$selectedResourceName
+ _objc_msgSend$sendOutputReportWithReportID:length:data:
+ _objc_msgSend$sensitivities
+ _objc_msgSend$sensitivitiesByKey
+ _objc_msgSend$set
+ _objc_msgSend$setAllowedModes:
+ _objc_msgSend$setAmbientSensitivities:
+ _objc_msgSend$setAmbientTranformationMatrix:
+ _objc_msgSend$setBlue:
+ _objc_msgSend$setCalibration:
+ _objc_msgSend$setCalibrationFromBuffer:
+ _objc_msgSend$setCalibriteDeviceReference:
+ _objc_msgSend$setChecksum:
+ _objc_msgSend$setColorName:
+ _objc_msgSend$setColorType:
+ _objc_msgSend$setCommandProcessor:
+ _objc_msgSend$setComment:
+ _objc_msgSend$setCreationTime:
+ _objc_msgSend$setCreator:
+ _objc_msgSend$setCurrentBatchCompletion:
+ _objc_msgSend$setCurrentBatchSemaphore:
+ _objc_msgSend$setCurrentExpectedKeys:
+ _objc_msgSend$setCurrentReceivedKeys:
+ _objc_msgSend$setCurrentResult:
+ _objc_msgSend$setDataWithParam:
+ _objc_msgSend$setDescriptor:
+ _objc_msgSend$setDeviceKey:
+ _objc_msgSend$setDeviceModelString:
+ _objc_msgSend$setDump:
+ _objc_msgSend$setEDIDName:
+ _objc_msgSend$setEdr:
+ _objc_msgSend$setFileVersion:
+ _objc_msgSend$setFloat:atOffset:littleEndian:
+ _objc_msgSend$setGreen:
+ _objc_msgSend$setHandler:
+ _objc_msgSend$setI1D3Mapping:
+ _objc_msgSend$setInjectedResource:
+ _objc_msgSend$setIntegrationTimeSecs:
+ _objc_msgSend$setIsConnected:
+ _objc_msgSend$setLuminanceY:
+ _objc_msgSend$setManufacturerID:
+ _objc_msgSend$setMapVersion:
+ _objc_msgSend$setMeasureDataHeader:
+ _objc_msgSend$setMeasurementMode:
+ _objc_msgSend$setMfgNameFromEDID:
+ _objc_msgSend$setModelID:
+ _objc_msgSend$setModelNumber:
+ _objc_msgSend$setName:
+ _objc_msgSend$setNumColors:
+ _objc_msgSend$setNumValues:
+ _objc_msgSend$setNumWavelengthEntries:
+ _objc_msgSend$setObject:atIndexedSubscript:
+ _objc_msgSend$setOnDeviceRemoved:
+ _objc_msgSend$setOnResourceSelectionChanged:
+ _objc_msgSend$setPacket:
+ _objc_msgSend$setPassword:
+ _objc_msgSend$setPayloadData:offset:
+ _objc_msgSend$setProcessor:
+ _objc_msgSend$setProductId:
+ _objc_msgSend$setProductKey:
+ _objc_msgSend$setProgramVersion:
+ _objc_msgSend$setRed:
+ _objc_msgSend$setRgb:
+ _objc_msgSend$setSelectedResourceName:
+ _objc_msgSend$setSensitivities:
+ _objc_msgSend$setSignature:
+ _objc_msgSend$setSpectralArray:
+ _objc_msgSend$setSpectralData:
+ _objc_msgSend$setSpectralDataHeader:
+ _objc_msgSend$setSpectralDataValid:
+ _objc_msgSend$setSpeed:
+ _objc_msgSend$setTechnology:
+ _objc_msgSend$setTechnologyStrings:
+ _objc_msgSend$setTranformationMatrix:
+ _objc_msgSend$setUInt16:atOffset:littleEndian:
+ _objc_msgSend$setUInt32:atOffset:littleEndian:
+ _objc_msgSend$setUInt64:atOffset:littleEndian:
+ _objc_msgSend$setUInt8:atOffset:
+ _objc_msgSend$setVendorId:
+ _objc_msgSend$setWavelengthEnd:
+ _objc_msgSend$setWavelengthIncrement:
+ _objc_msgSend$setWavelengthStart:
+ _objc_msgSend$setWithArray:
+ _objc_msgSend$setX:
+ _objc_msgSend$setY:
+ _objc_msgSend$setYxy:
+ _objc_msgSend$setYxyDataValid:
+ _objc_msgSend$setupCommandBatchWithCompletion:
+ _objc_msgSend$signature
+ _objc_msgSend$solveAWithC:B:
+ _objc_msgSend$sortUsingSelector:
+ _objc_msgSend$spectralArray
+ _objc_msgSend$spectralData
+ _objc_msgSend$spectralDataAsNumberArray
+ _objc_msgSend$spectralDataAsNumberArrayWithMultiplier:
+ _objc_msgSend$spectralDataHeader
+ _objc_msgSend$spectralDataValid
+ _objc_msgSend$spectralGroupForAmbientSensitivities
+ _objc_msgSend$spectralGroupForRgbSensitivities
+ _objc_msgSend$spectralGroupWithScale:
+ _objc_msgSend$spectralGroupWithScale:fileOverride:
+ _objc_msgSend$speed
+ _objc_msgSend$startCommandSequence
+ _objc_msgSend$startListening
+ _objc_msgSend$startWavelength
+ _objc_msgSend$status
+ _objc_msgSend$stepSize
+ _objc_msgSend$stopListening
+ _objc_msgSend$stringByAppendingPathComponent:
+ _objc_msgSend$stringByAppendingString:
+ _objc_msgSend$stringByDeletingLastPathComponent
+ _objc_msgSend$stringByDeletingPathExtension
+ _objc_msgSend$stringValue
+ _objc_msgSend$stringWithContentsOfFile:encoding:error:
+ _objc_msgSend$stringWithContentsOfURL:encoding:error:
+ _objc_msgSend$subdataWithRange:
+ _objc_msgSend$substringWithRange:
+ _objc_msgSend$summary
+ _objc_msgSend$syncLock
+ _objc_msgSend$technology
+ _objc_msgSend$technologyStrings
+ _objc_msgSend$timeout
+ _objc_msgSend$tranformationMatrix
+ _objc_msgSend$translateWithException:
+ _objc_msgSend$transpose:
+ _objc_msgSend$unsignedIntValue
+ _objc_msgSend$unsignedIntegerValue
+ _objc_msgSend$useTemporaryResourceWithData:named:
+ _objc_msgSend$userInfo
+ _objc_msgSend$validate
+ _objc_msgSend$validateConnect
+ _objc_msgSend$validateSpectral:
+ _objc_msgSend$valueForKeyPath:
+ _objc_msgSend$vendorId
+ _objc_msgSend$wavelengthEnd
+ _objc_msgSend$wavelengthIncrement
+ _objc_msgSend$wavelengthStart
+ _objc_msgSend$writeToFile:atomically:encoding:error:
+ _objc_msgSend$writer
+ _objc_msgSend$x
+ _objc_msgSend$y
+ _objc_opt_respondsToSelector
+ _objc_retainBlock
+ _objc_setProperty_nonatomic_copy
+ _objc_sync_enter
+ _objc_sync_exit
+ _pow

```
