## JetEngine

> `/System/iOSSupport/System/Library/PrivateFrameworks/JetEngine.framework/Versions/A/JetEngine`

```diff

-9.3.4.0.0
-  __TEXT.__text: 0x44a9e8
-  __TEXT.__auth_stubs: 0x4fd0
+9.4.21.0.0
+  __TEXT.__text: 0x452f04
+  __TEXT.__auth_stubs: 0x50f0
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0x1ccc
-  __TEXT.__const: 0x98700
-  __TEXT.__cstring: 0x135b6
-  __TEXT.__oslogstring: 0x6ec
-  __TEXT.__gcc_except_tab: 0xd0
-  __TEXT.__swift5_typeref: 0xe1bc
-  __TEXT.__swift5_fieldmd: 0xb2b4
-  __TEXT.__constg_swiftt: 0xcdac
+  __TEXT.__objc_methlist: 0x1cfc
+  __TEXT.__const: 0x98f50
+  __TEXT.__gcc_except_tab: 0xfc
+  __TEXT.__cstring: 0x10bc6
+  __TEXT.__oslogstring: 0x73c
+  __TEXT.__swift5_typeref: 0xe598
+  __TEXT.__swift5_fieldmd: 0xb5dc
+  __TEXT.__constg_swiftt: 0xd030
   __TEXT.__swift5_builtin: 0x438
-  __TEXT.__swift5_reflstr: 0x6e4b
-  __TEXT.__swift5_assocty: 0x1760
-  __TEXT.__swift5_protos: 0x2a0
-  __TEXT.__swift5_proto: 0x1f20
-  __TEXT.__swift5_types: 0xf5c
-  __TEXT.__swift5_capture: 0x68c4
-  __TEXT.__swift_as_entry: 0x8a8
-  __TEXT.__swift_as_ret: 0x914
+  __TEXT.__swift5_reflstr: 0x70eb
+  __TEXT.__swift5_assocty: 0x17a8
+  __TEXT.__swift5_protos: 0x2a8
+  __TEXT.__swift5_proto: 0x1f78
+  __TEXT.__swift5_types: 0xf94
+  __TEXT.__swift5_capture: 0x6954
+  __TEXT.__swift_as_entry: 0x8c0
+  __TEXT.__swift_as_ret: 0x940
   __TEXT.__swift5_mpenum: 0x280
-  __TEXT.__unwind_info: 0x10098
-  __TEXT.__eh_frame: 0x23efc
-  __TEXT.__objc_classname: 0x36a
-  __TEXT.__objc_methname: 0x487b
-  __TEXT.__objc_methtype: 0xa97
-  __TEXT.__objc_stubs: 0x1520
-  __DATA_CONST.__got: 0xe98
-  __DATA_CONST.__const: 0xd90
-  __DATA_CONST.__objc_classlist: 0x468
+  __TEXT.__unwind_info: 0x10570
+  __TEXT.__eh_frame: 0x24200
+  __TEXT.__objc_classname: 0x1f7a
+  __TEXT.__objc_methname: 0x604d
+  __TEXT.__objc_methtype: 0x1279
+  __TEXT.__objc_stubs: 0x4aa0
+  __DATA_CONST.__got: 0xe40
+  __DATA_CONST.__const: 0x1060
+  __DATA_CONST.__objc_classlist: 0x488
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x1a0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x17c0
+  __DATA_CONST.__objc_selrefs: 0x17f0
   __DATA_CONST.__objc_protorefs: 0x108
-  __DATA_CONST.__objc_superrefs: 0xa0
-  __AUTH_CONST.__auth_got: 0x27f8
-  __AUTH_CONST.__auth_ptr: 0x24d8
-  __AUTH_CONST.__const: 0x2be68
-  __AUTH_CONST.__cfstring: 0x1180
-  __AUTH_CONST.__objc_const: 0x9928
+  __DATA_CONST.__objc_superrefs: 0xa8
+  __AUTH_CONST.__auth_got: 0x2888
+  __AUTH_CONST.__auth_ptr: 0x2508
+  __AUTH_CONST.__const: 0x2c230
+  __AUTH_CONST.__cfstring: 0x11c0
+  __AUTH_CONST.__objc_const: 0x9c40
   __AUTH_CONST.__objc_intobj: 0x30
-  __AUTH.__objc_data: 0x24a8
-  __AUTH.__data: 0x72d0
-  __DATA.__objc_ivar: 0xd8
-  __DATA.__data: 0xcb20
-  __DATA.__bss: 0x320a0
-  __DATA.__common: 0x7e8
+  __AUTH.__objc_data: 0x2548
+  __AUTH.__data: 0x7500
+  __DATA.__objc_ivar: 0xdc
+  __DATA.__data: 0xc970
+  __DATA.__bss: 0x32a20
+  __DATA.__common: 0x558
   __DATA_DIRTY.__objc_data: 0x50
-  __DATA_DIRTY.__data: 0x618
-  __DATA_DIRTY.__bss: 0x290
+  __DATA_DIRTY.__data: 0x5e8
+  __DATA_DIRTY.__bss: 0x210
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/swift/libswiftAccelerate.dylib
-  - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftDarwin.dylib

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: C93A2BB0-8700-3EA4-8403-9A5B33597C5E
-  Functions: 20768
-  Symbols:   8002
+  UUID: 07538B17-741C-3E7E-BF72-22A43D9205ED
+  Functions: 20781
+  Symbols:   8529
   CStrings:  0
 
Symbols:
+ -[JEURLSessionPreconnecter .cxx_destruct]
+ -[JEURLSessionPreconnecter initWithURLSession:]
+ -[JEURLSessionPreconnecter preconnectWithRequest:completionHandler:error:]
+ BrotliAllocate.cold.1
+ GCC_except_table1
+ OBJC_IVAR_$_JEURLSessionPreconnecter._session
+ _NSLocalizedFailureReasonErrorKey
+ _OBJC_CLASS_$_AMSMetricsLoadURLOverlay
+ _OBJC_CLASS_$_JEURLSessionPreconnecter
+ _OBJC_METACLASS_$_JEURLSessionPreconnecter
+ __DATA__TtC9JetEngine21JetPackReloadObserver
+ __DATA__TtC9JetEngine21NotificationsListener
+ __DATA__TtCC9JetEngine21JetPackReloadObserver13ListenerToken
+ __IVARS__TtC9JetEngine21JetPackReloadObserver
+ __IVARS__TtC9JetEngine21NotificationsListener
+ __IVARS__TtCC9JetEngine21JetPackReloadObserver13ListenerToken
+ __METACLASS_DATA__TtC9JetEngine21JetPackReloadObserver
+ __METACLASS_DATA__TtC9JetEngine21NotificationsListener
+ __METACLASS_DATA__TtCC9JetEngine21JetPackReloadObserver13ListenerToken
+ __OBJC_$_INSTANCE_METHODS_JEURLSessionPreconnecter
+ __OBJC_$_INSTANCE_VARIABLES_JEURLSessionPreconnecter
+ __OBJC_CLASS_RO_$_JEURLSessionPreconnecter
+ __OBJC_METACLASS_RO_$_JEURLSessionPreconnecter
+ ___swift_memcpy105_8
+ ___swift_memcpy146_8
+ _associated conformance 9JetEngine22PushChannelStateRecordV10CodingKeys33_7674369818C74462B0012F4D78C73DD4LLOSHAASQ
+ _associated conformance 9JetEngine22PushChannelStateRecordV10CodingKeys33_7674369818C74462B0012F4D78C73DD4LLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 9JetEngine22PushChannelStateRecordV10CodingKeys33_7674369818C74462B0012F4D78C73DD4LLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 9JetEngine22ReloadNotificationTypeOSHAASQ
+ _associated conformance 9JetEngine26AppleServicesPropertyScopeV014loadURLOverlayE0O10CodingKeysOSHAASQ
+ _associated conformance 9JetEngine26AppleServicesPropertyScopeV014loadURLOverlayE0O10CodingKeysOs0I3KeyAAs23CustomStringConvertible
+ _associated conformance 9JetEngine26AppleServicesPropertyScopeV014loadURLOverlayE0O10CodingKeysOs0I3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 9JetEngine3BagV0C15SoftwareVersionOSHAASQ
+ _associated conformance 9JetEngine7JSErrorV4KindOSHAASQ
+ _notify_post
+ _objc_msgSend$JSGlobalContextRef
+ _objc_msgSend$JSONObjectWithData:options:error:
+ _objc_msgSend$JSValueRef
+ _objc_msgSend$URL
+ _objc_msgSend$URLForDirectory:inDomain:appropriateForURL:create:error:
+ _objc_msgSend$URLForKey:
+ _objc_msgSend$URLForResource:withExtension:
+ _objc_msgSend$URLWithSize:
+ _objc_msgSend$URLWithSize:cropStyle:format:
+ _objc_msgSend$URLWithSize:cropStyle:format:quality:
+ _objc_msgSend$__swift_objectForKeyedSubscript:
+ _objc_msgSend$__swift_setObject:forKeyedSubscript:
+ _objc_msgSend$_calculatedExpiration
+ _objc_msgSend$_incompleteTaskMetrics
+ _objc_msgSend$_setDebuggerRunLoop:
+ _objc_msgSend$_timingDataOptions
+ _objc_msgSend$acquireWithError:
+ _objc_msgSend$addBagKey:valueType:
+ _objc_msgSend$addErrorBlock:
+ _objc_msgSend$addFinishBlock:
+ _objc_msgSend$addObserver:forKeyPath:options:context:
+ _objc_msgSend$addObserver:selector:name:object:
+ _objc_msgSend$addOperation:
+ _objc_msgSend$addPropertiesWithDictionary:
+ _objc_msgSend$addSubsystem:category:
+ _objc_msgSend$addSuccessBlock:
+ _objc_msgSend$allItems
+ _objc_msgSend$allObjects
+ _objc_msgSend$ams_DSID
+ _objc_msgSend$ams_accountFlagValueForAccountFlag:
+ _objc_msgSend$ams_activeiTunesAccount
+ _objc_msgSend$ams_configurationWithProcessInfo:bag:
+ _objc_msgSend$ams_configureWithClientInfo:bag:
+ _objc_msgSend$ams_cookiesForURL:
+ _objc_msgSend$ams_iTunesAccountWithDSID:
+ _objc_msgSend$ams_localiTunesAccount
+ _objc_msgSend$ams_setAccountFlagValue:forAccountFlag:
+ _objc_msgSend$ams_sharedAccountStore
+ _objc_msgSend$ams_sharedAccountStoreForMediaType:
+ _objc_msgSend$ams_storefront
+ _objc_msgSend$ams_storefrontForMediaType:
+ _objc_msgSend$arrayForKey:
+ _objc_msgSend$artworkDictionary
+ _objc_msgSend$artworkSize
+ _objc_msgSend$attributeWithDomain:name:
+ _objc_msgSend$attributesOfItemAtPath:error:
+ _objc_msgSend$bag
+ _objc_msgSend$bagForProfile:profileVersion:
+ _objc_msgSend$bagForProfile:profileVersion:processInfo:
+ _objc_msgSend$bagValueWithKey:valueType:valuePromise:
+ _objc_msgSend$beginDate
+ _objc_msgSend$blockOperationWithBlock:
+ _objc_msgSend$boolForEntitlement:
+ _objc_msgSend$boolForKey:
+ _objc_msgSend$buildWithError:
+ _objc_msgSend$bundleIdentifier
+ _objc_msgSend$cacheBytecodeWithError:
+ _objc_msgSend$cachedValuesForKeys:observationToken:updateHandler:
+ _objc_msgSend$callWithArguments:
+ _objc_msgSend$charValue
+ _objc_msgSend$code
+ _objc_msgSend$colorWithKind:
+ _objc_msgSend$compareWithValue:andExchangeWithValue:
+ _objc_msgSend$compressStreamWithOperation:availableIn:nextIn:availableOut:nextOut:
+ _objc_msgSend$connectEndDate
+ _objc_msgSend$connectStartDate
+ _objc_msgSend$constructWithArguments:
+ _objc_msgSend$containerId
+ _objc_msgSend$contentsOfDirectoryAtPath:error:
+ _objc_msgSend$context
+ _objc_msgSend$copyItemAtPath:toPath:error:
+ _objc_msgSend$countOfRequestBodyBytesSent
+ _objc_msgSend$countOfRequestHeaderBytesSent
+ _objc_msgSend$countOfResponseBodyBytesReceived
+ _objc_msgSend$countOfResponseHeaderBytesReceived
+ _objc_msgSend$createDirectoryAtPath:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$createDirectoryAtURL:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$createFileAtPath:contents:attributes:
+ _objc_msgSend$createSnapshotWithCompletion:
+ _objc_msgSend$crossDeviceSync
+ _objc_msgSend$currentArguments
+ _objc_msgSend$currentContext
+ _objc_msgSend$currentProcess
+ _objc_msgSend$currentRequest
+ _objc_msgSend$currentThis
+ _objc_msgSend$currentThread
+ _objc_msgSend$data
+ _objc_msgSend$dataTaskPromiseWithRequest:
+ _objc_msgSend$dataTaskPromiseWithRequest:activity:
+ _objc_msgSend$dataTaskWithRequest:completionHandler:
+ _objc_msgSend$dataWithJSONObject:options:error:
+ _objc_msgSend$dataWithPropertyList:format:options:error:
+ _objc_msgSend$dateFromString:
+ _objc_msgSend$decimalValue
+ _objc_msgSend$decompressStreamWithAvailableIn:nextIn:availableOut:nextOut:
+ _objc_msgSend$decrement
+ _objc_msgSend$defaultCenter
+ _objc_msgSend$defaultManager
+ _objc_msgSend$defaultSessionConfiguration
+ _objc_msgSend$defaultSignatureVerifier
+ _objc_msgSend$defineProperty:descriptor:
+ _objc_msgSend$deleteProperty:
+ _objc_msgSend$description
+ _objc_msgSend$diagnosticsSubmissionAllowed
+ _objc_msgSend$dictionaryForKey:
+ _objc_msgSend$dictionaryForPosting
+ _objc_msgSend$domain
+ _objc_msgSend$domainLookupEndDate
+ _objc_msgSend$domainLookupStartDate
+ _objc_msgSend$doubleForKey:
+ _objc_msgSend$downloadTaskWithRequest:completionHandler:
+ _objc_msgSend$durationNanoseconds
+ _objc_msgSend$endDate
+ _objc_msgSend$endEvent
+ _objc_msgSend$enqueueEvent:
+ _objc_msgSend$environment
+ _objc_msgSend$errorWithDomain:code:userInfo:
+ _objc_msgSend$escapedPatternForString:
+ _objc_msgSend$evaluateJSScript:
+ _objc_msgSend$exception
+ _objc_msgSend$exceptionHandler
+ _objc_msgSend$executableURL
+ _objc_msgSend$expirationDate
+ _objc_msgSend$expiresDate
+ _objc_msgSend$failingBagValueWithKey:valueType:error:
+ _objc_msgSend$fetchStartDate
+ _objc_msgSend$fileExistsAtPath:
+ _objc_msgSend$fileExistsAtPath:isDirectory:
+ _objc_msgSend$fileHandleForWritingToURL:error:
+ _objc_msgSend$fileURLWithPathComponents:
+ _objc_msgSend$finishWithError:
+ _objc_msgSend$finishWithResult:
+ _objc_msgSend$firstMatchInString:options:range:
+ _objc_msgSend$floatValue
+ _objc_msgSend$flush
+ _objc_msgSend$flushEvents:
+ _objc_msgSend$frozenBagValueWithKey:value:valueType:
+ _objc_msgSend$generateEventFieldsForKeys:date:
+ _objc_msgSend$globalObject
+ _objc_msgSend$hasProperty:
+ _objc_msgSend$hostName
+ _objc_msgSend$hours
+ _objc_msgSend$iTunesStoreIdentifier
+ _objc_msgSend$identifierForKey:
+ _objc_msgSend$identifierIfExistsForKey:
+ _objc_msgSend$identifierStoreWithAccount:bagNamespace:bag:
+ _objc_msgSend$increment
+ _objc_msgSend$infoDictionary
+ _objc_msgSend$init
+ _objc_msgSend$initWithBag:
+ _objc_msgSend$initWithBag:caller:keyProfile:
+ _objc_msgSend$initWithBlock:
+ _objc_msgSend$initWithBool:
+ _objc_msgSend$initWithCharactersNoCopy:length:deallocator:
+ _objc_msgSend$initWithClientIdentifier:bag:
+ _objc_msgSend$initWithClientIdentifier:keychainAccessGroup:bag:
+ _objc_msgSend$initWithConfiguration:
+ _objc_msgSend$initWithContainerID:bag:
+ _objc_msgSend$initWithData:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithExplanation:target:attributes:
+ _objc_msgSend$initWithInitialValue:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$initWithLongLong:
+ _objc_msgSend$initWithOverlayDictionary:
+ _objc_msgSend$initWithPath:
+ _objc_msgSend$initWithPattern:options:error:
+ _objc_msgSend$initWithRequest:
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$initWithTask:metrics:
+ _objc_msgSend$initWithTokenService:
+ _objc_msgSend$initWithTokenService:bag:
+ _objc_msgSend$initWithTopic:
+ _objc_msgSend$initWithURL:
+ _objc_msgSend$initWithURLSession:
+ _objc_msgSend$initWithUnderlyingDictionary:
+ _objc_msgSend$initWithUnsignedInteger:
+ _objc_msgSend$initWithUnsignedLongLong:
+ _objc_msgSend$initWithVirtualMachine:
+ _objc_msgSend$intValue
+ _objc_msgSend$integerForKey:
+ _objc_msgSend$internalInstanceUsingBag:
+ _objc_msgSend$invalidate
+ _objc_msgSend$invalidateSyncWithError:
+ _objc_msgSend$invokeMethod:withArguments:
+ _objc_msgSend$isActiveITunesAccountRequired
+ _objc_msgSend$isArray
+ _objc_msgSend$isBoolean
+ _objc_msgSend$isConstrained
+ _objc_msgSend$isDate
+ _objc_msgSend$isEqualTo:
+ _objc_msgSend$isEqualToDictionary:
+ _objc_msgSend$isEqualToNumber:
+ _objc_msgSend$isEqualToObject:
+ _objc_msgSend$isExpired
+ _objc_msgSend$isFinished
+ _objc_msgSend$isInstanceOf:
+ _objc_msgSend$isNull
+ _objc_msgSend$isNumber
+ _objc_msgSend$isObject
+ _objc_msgSend$isOperatingSystemAtLeastVersion:
+ _objc_msgSend$isReusedConnection
+ _objc_msgSend$isString
+ _objc_msgSend$isUndefined
+ _objc_msgSend$isUsingBytecodeCache
+ _objc_msgSend$isValid
+ _objc_msgSend$isValidJSONObject:
+ _objc_msgSend$itemDictionary
+ _objc_msgSend$keyEnumerator
+ _objc_msgSend$keyWithName:crossDeviceSync:
+ _objc_msgSend$loadURLEventPromiseWithContext:
+ _objc_msgSend$localizations
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$localizedStringForKey:value:table:localization:
+ _objc_msgSend$localizedStringForStatusCode:
+ _objc_msgSend$localizedStringsForTable:localization:
+ _objc_msgSend$lock
+ _objc_msgSend$longLongValue
+ _objc_msgSend$mainBundle
+ _objc_msgSend$mainRunLoop
+ _objc_msgSend$managedValueWithValue:andOwner:
+ _objc_msgSend$monitorsLifecycleEvents
+ _objc_msgSend$moveItemAtURL:toURL:error:
+ _objc_msgSend$mutableCopyWithZone:
+ _objc_msgSend$nonretainedObjectValue
+ _objc_msgSend$numberOfRanges
+ _objc_msgSend$objCType
+ _objc_msgSend$objectForInfoDictionaryKey:
+ _objc_msgSend$originalRequest
+ _objc_msgSend$path
+ _objc_msgSend$pathname
+ _objc_msgSend$pattern
+ _objc_msgSend$performLookupWithBundleIdentifiers:itemIdentifiers:
+ _objc_msgSend$performSelector:withObject:
+ _objc_msgSend$performTreatments:
+ _objc_msgSend$port
+ _objc_msgSend$postNotificationName:object:
+ _objc_msgSend$postNotificationName:object:userInfo:
+ _objc_msgSend$preconnectWithRequest:completionHandler:error:
+ _objc_msgSend$preferredLocalizationsFromArray:forPreferences:
+ _objc_msgSend$processLogArchiveWithPath:startDate:endDate:errorOut:
+ _objc_msgSend$processStream:signatureVerifier:options:error:
+ _objc_msgSend$profile
+ _objc_msgSend$profileVersion
+ _objc_msgSend$promiseForEnqueueingEvents:
+ _objc_msgSend$promiseWithResult:
+ _objc_msgSend$promiseWithTimeout:
+ _objc_msgSend$propertyForBodyKey:
+ _objc_msgSend$propertyListWithData:options:format:error:
+ _objc_msgSend$protocolHandler
+ _objc_msgSend$rangeAtIndex:
+ _objc_msgSend$rangeOfFirstMatchInString:options:range:
+ _objc_msgSend$rangeWithName:
+ _objc_msgSend$readData
+ _objc_msgSend$reason
+ _objc_msgSend$registerBagKeySet:forProfile:profileVersion:
+ _objc_msgSend$removeFromRunLoop:forMode:
+ _objc_msgSend$removeItemAtPath:error:
+ _objc_msgSend$removeItemAtURL:error:
+ _objc_msgSend$removeObject:
+ _objc_msgSend$removeObserver:
+ _objc_msgSend$removeObserver:forKeyPath:context:
+ _objc_msgSend$removeObserver:name:object:
+ _objc_msgSend$removeObserverWithToken:
+ _objc_msgSend$removePropertiesForKeys:
+ _objc_msgSend$replacingSnapshotIfNeeded
+ _objc_msgSend$request
+ _objc_msgSend$requestByEncodingRequest:parameters:
+ _objc_msgSend$requestStartDate
+ _objc_msgSend$reset
+ _objc_msgSend$resetInterval
+ _objc_msgSend$resolveWithTimeout:
+ _objc_msgSend$resourceFetchType
+ _objc_msgSend$response
+ _objc_msgSend$responseCorrelationId
+ _objc_msgSend$responseEndDate
+ _objc_msgSend$responseHeaders
+ _objc_msgSend$responseStartDate
+ _objc_msgSend$responseStatusCode
+ _objc_msgSend$resultWithCompletion:
+ _objc_msgSend$resume
+ _objc_msgSend$scheduleInRunLoop:forMode:
+ _objc_msgSend$scriptOfType:memoryMappedFromASCIIFile:withSourceURL:andBytecodeCache:inVirtualMachine:error:
+ _objc_msgSend$searchForServicesOfType:inDomain:
+ _objc_msgSend$seconds
+ _objc_msgSend$secureConnectionStartDate
+ _objc_msgSend$serverTimeFromDate:
+ _objc_msgSend$serverTimeFromTimeInterval:
+ _objc_msgSend$session
+ _objc_msgSend$sessionWithConfiguration:
+ _objc_msgSend$setAccount:
+ _objc_msgSend$setAlwaysIncludeAuthKitHeaders:
+ _objc_msgSend$setAlwaysIncludeMMeClientInfoAndDeviceHeaders:
+ _objc_msgSend$setAnisetteType:
+ _objc_msgSend$setAnonymous:
+ _objc_msgSend$setAttributes:ofItemAtPath:error:
+ _objc_msgSend$setBag:
+ _objc_msgSend$setBeginEventProcessingBlock:
+ _objc_msgSend$setCalendar:
+ _objc_msgSend$setClientInfo:
+ _objc_msgSend$setData:
+ _objc_msgSend$setDataSegmentFound:
+ _objc_msgSend$setDateFormat:
+ _objc_msgSend$setDateStyle:
+ _objc_msgSend$setDelegate:
+ _objc_msgSend$setDialogOptions:
+ _objc_msgSend$setDisableResponseDecoding:
+ _objc_msgSend$setDoesRelativeDateFormatting:
+ _objc_msgSend$setDomain:
+ _objc_msgSend$setEndEventProcessingBlock:
+ _objc_msgSend$setError:
+ _objc_msgSend$setException:
+ _objc_msgSend$setExceptionHandler:
+ _objc_msgSend$setExcludeIdentifierHeadersForAccount:
+ _objc_msgSend$setExpirationDate:
+ _objc_msgSend$setFileEntryFound:
+ _objc_msgSend$setFormatterBehavior:
+ _objc_msgSend$setFormattingContext:
+ _objc_msgSend$setGsTokenIdentifier:
+ _objc_msgSend$setIncludeClientVersions:
+ _objc_msgSend$setInspectable:
+ _objc_msgSend$setIntervalCompletionProcessingBlock:
+ _objc_msgSend$setInvalidationHandler:
+ _objc_msgSend$setIsActiveITunesAccountRequired:
+ _objc_msgSend$setKeyForIdentifier:
+ _objc_msgSend$setLoadURLOverlay:
+ _objc_msgSend$setLocale:
+ _objc_msgSend$setLocalizedDateFormatFromTemplate:
+ _objc_msgSend$setMaximumFractionDigits:
+ _objc_msgSend$setMescalType:
+ _objc_msgSend$setMinimumFractionDigits:
+ _objc_msgSend$setMonitorsLifecycleEvents:
+ _objc_msgSend$setName:
+ _objc_msgSend$setNumberStyle:
+ _objc_msgSend$setPlatform:
+ _objc_msgSend$setPreventSampling:
+ _objc_msgSend$setProcessInfo:
+ _objc_msgSend$setProfile:
+ _objc_msgSend$setProfileVersion:
+ _objc_msgSend$setProtocolHandler:
+ _objc_msgSend$setQuality:
+ _objc_msgSend$setQualityOfService:
+ _objc_msgSend$setRequestEncoding:
+ _objc_msgSend$setResetInterval:
+ _objc_msgSend$setResponseBody:
+ _objc_msgSend$setResponseDecoder:
+ _objc_msgSend$setSession:
+ _objc_msgSend$setSizeHint:
+ _objc_msgSend$setSubsystemCategoryFilter:
+ _objc_msgSend$setTimeStyle:
+ _objc_msgSend$setTimeZone:
+ _objc_msgSend$setUrlKnownToBeTrusted:
+ _objc_msgSend$setValue:atIndex:
+ _objc_msgSend$setValue:forProperty:
+ _objc_msgSend$setVersion:
+ _objc_msgSend$set_maxCacheableEntrySizeRatio:
+ _objc_msgSend$set_preconnect:
+ _objc_msgSend$set_timingDataOptions:
+ _objc_msgSend$sharedSession
+ _objc_msgSend$sharedURLCache
+ _objc_msgSend$shortValue
+ _objc_msgSend$shouldCollectMetricsPromiseForContext:
+ _objc_msgSend$signatureVerifierWithCertificate:
+ _objc_msgSend$signpostId
+ _objc_msgSend$statusCode
+ _objc_msgSend$stop
+ _objc_msgSend$stringForKey:
+ _objc_msgSend$stringFromByteCount:countStyle:
+ _objc_msgSend$stringFromDate:
+ _objc_msgSend$stringFromNumber:
+ _objc_msgSend$stringValue
+ _objc_msgSend$task
+ _objc_msgSend$taskMetrics
+ _objc_msgSend$temporaryDirectory
+ _objc_msgSend$threadDictionary
+ _objc_msgSend$toBool
+ _objc_msgSend$toDate
+ _objc_msgSend$toDictionary
+ _objc_msgSend$toDouble
+ _objc_msgSend$toInt32
+ _objc_msgSend$toNumber
+ _objc_msgSend$toObject
+ _objc_msgSend$toPoint
+ _objc_msgSend$toRange
+ _objc_msgSend$toRect
+ _objc_msgSend$toSize
+ _objc_msgSend$toString
+ _objc_msgSend$toUInt32
+ _objc_msgSend$tokenService
+ _objc_msgSend$transactionMetrics
+ _objc_msgSend$underlyingDictionary
+ _objc_msgSend$underlyingErrors
+ _objc_msgSend$uninitializedToken
+ _objc_msgSend$unionBagKeySet:
+ _objc_msgSend$unlock
+ _objc_msgSend$unsafeIgnoreSignatureVerifier
+ _objc_msgSend$unsignedCharValue
+ _objc_msgSend$unsignedIntValue
+ _objc_msgSend$unsignedIntegerValue
+ _objc_msgSend$unsignedLongLongValue
+ _objc_msgSend$unsignedShortValue
+ _objc_msgSend$userAgentForProcessInfo:
+ _objc_msgSend$valueAtIndex:
+ _objc_msgSend$valueForHTTPHeaderField:
+ _objc_msgSend$valueForProperty:
+ _objc_msgSend$valuePromise
+ _objc_msgSend$valueWithBool:inContext:
+ _objc_msgSend$valueWithDouble:inContext:
+ _objc_msgSend$valueWithError:
+ _objc_msgSend$valueWithInt32:inContext:
+ _objc_msgSend$valueWithJSValueRef:inContext:
+ _objc_msgSend$valueWithNewErrorFromMessage:inContext:
+ _objc_msgSend$valueWithNewObjectInContext:
+ _objc_msgSend$valueWithNewPromiseInContext:fromExecutor:
+ _objc_msgSend$valueWithNonretainedObject:
+ _objc_msgSend$valueWithNullInContext:
+ _objc_msgSend$valueWithObject:inContext:
+ _objc_msgSend$valueWithPoint:inContext:
+ _objc_msgSend$valueWithRange:inContext:
+ _objc_msgSend$valueWithRect:inContext:
+ _objc_msgSend$valueWithSize:inContext:
+ _objc_msgSend$valueWithUInt32:inContext:
+ _objc_msgSend$valueWithUndefinedInContext:
+ _objc_msgSend$virtualMachine
+ _objc_msgSend$weakObjectsHashTable
+ _objc_msgSend$writeStream:toDirectory:error:
+ _objc_msgSend$writeToFile:blockSize:error:
+ _swift_task_immediate
+ _swift_task_isCurrentExecutorWithFlags
+ _symbolic $s9JetEngine11BagProviderP
+ _symbolic $s9JetEngine21PushChannelStateStoreP
+ _symbolic S2SIeghgg_
+ _symbolic S2SytIeghnnr_
+ _symbolic SDySS_____G 9JetEngine21NotificationsListenerC
+ _symbolic SDy__________G 10Foundation4UUIDV 9JetEngine0C18PackReloadObserverC13ListenerEntry33_5061A21CB35A734507373825AFBA7679LLV
+ _symbolic SS8fileName_SS8cacheKeyt
+ _symbolic SSSgIegn_
+ _symbolic SS_____Ieggy_ s5Int32V
+ _symbolic Say_____GSg 10Foundation3URLV
+ _symbolic So13AMSURLSessionCSg
+ _symbolic So24JEURLSessionPreconnecterC
+ _symbolic _____ 10Foundation4UUIDV
+ _symbolic _____ 9JetEngine0A18PackReloadObserverC
+ _symbolic _____ 9JetEngine0A18PackReloadObserverC0E5State33_5061A21CB35A734507373825AFBA7679LLV
+ _symbolic _____ 9JetEngine0A18PackReloadObserverC13ListenerEntry33_5061A21CB35A734507373825AFBA7679LLV
+ _symbolic _____ 9JetEngine0A18PackReloadObserverC13ListenerTokenC
+ _symbolic _____ 9JetEngine0A22PackReloadNotificationV
+ _symbolic _____ 9JetEngine21NotificationsListenerC
+ _symbolic _____ 9JetEngine22PushChannelStateRecordV
+ _symbolic _____ 9JetEngine22PushChannelStateRecordV10CodingKeys33_7674369818C74462B0012F4D78C73DD4LLO
+ _symbolic _____ 9JetEngine22ReloadNotificationTypeO
+ _symbolic _____ 9JetEngine26AppleServicesPropertyScopeV014loadURLOverlayE0O
+ _symbolic _____ 9JetEngine26AppleServicesPropertyScopeV014loadURLOverlayE0O10CodingKeysO
+ _symbolic _____ 9JetEngine27PushChannelStateSQLiteStoreV
+ _symbolic _____ 9JetEngine3BagV0C15SoftwareVersionO
+ _symbolic _____ 9JetEngine7JSErrorV4KindO
+ _symbolic _____11columnIndex_t s5Int32V
+ _symbolic _____Sg 9JetEngine0A36PackSandboxExtensionFileStreamSourceV
+ _symbolic _____SgXw 9JetEngine0A18PackReloadObserverC
+ _symbolic _____SgXwz_Xx 9JetEngine0A18PackReloadObserverC
+ _symbolic _____Sg_ABt s6MirrorV12DisplayStyleO
+ _symbolic _____Sg______p______pIegnrzo_ 9JetEngine10JSONObjectV AA39MetricsEventLinterConfigurationProviderP s5ErrorP
+ _symbolic ___________t 10Foundation4UUIDV 9JetEngine0C18PackReloadObserverC13ListenerEntry33_5061A21CB35A734507373825AFBA7679LLV
+ _symbolic ______pSg 9JetEngine11BagProviderP
+ _symbolic _____ySDySS_____GG 2os21OSAllocatedUnfairLockV s5Int32V
+ _symbolic _____ySDySS_____G_____G s13ManagedBufferCsRi__rlE s5Int32V So16os_unfair_lock_sV
+ _symbolic _____ySS8fileName_SS8cacheKeytG s23_ContiguousArrayStorageC
+ _symbolic _____ySSSg_G 9JetEngine7PromiseC8Observer029_379DCD89C1164EFF4D1BDB8B7B92K1ALLO
+ _symbolic _____ySS_____G s18_DictionaryStorageC 9JetEngine21NotificationsListenerC
+ _symbolic _____ySS_______ptG s23_ContiguousArrayStorageC 9JetEngine23InspectableMetricsEventP
+ _symbolic _____ySaySS8fileName_SS8cacheKeytGG 2os21OSAllocatedUnfairLockV
+ _symbolic _____ySaySS8fileName_SS8cacheKeytG_____G s13ManagedBufferCsRi__rlE So16os_unfair_lock_sV
+ _symbolic _____ySbG 15Synchronization5_CellVAARi_zrlE
+ _symbolic _____y_____G 15Synchronization5_CellVAARi_zrlE So16os_unfair_lock_sV
+ _symbolic _____y_____G 2os21OSAllocatedUnfairLockV 9JetEngine0E18PackReloadObserverC0I5State33_5061A21CB35A734507373825AFBA7679LLV
+ _symbolic _____y_____G s22KeyedDecodingContainerV 9JetEngine22PushChannelStateRecordV10CodingKeys33_7674369818C74462B0012F4D78C73DD4LLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 9JetEngine26AppleServicesPropertyScopeV014loadURLOverlayH0O10CodingKeysO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 9JetEngine22PushChannelStateRecordV10CodingKeys33_7674369818C74462B0012F4D78C73DD4LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 9JetEngine26AppleServicesPropertyScopeV014loadURLOverlayH0O10CodingKeysO
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 9JetEngine0D18PackReloadObserverC13ListenerEntry33_5061A21CB35A734507373825AFBA7679LLV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 9JetEngine22PushChannelStateRecordV
+ _symbolic _____y__________G s13ManagedBufferCsRi__rlE 9JetEngine0C18PackReloadObserverC0G5State33_5061A21CB35A734507373825AFBA7679LLV So16os_unfair_lock_sV
+ _symbolic _____y__________G s18_DictionaryStorageC 10Foundation4UUIDV 9JetEngine0E18PackReloadObserverC13ListenerEntry33_5061A21CB35A734507373825AFBA7679LLV
+ _symbolic _____y_____ySSSg_GG s23_ContiguousArrayStorageC 9JetEngine7PromiseC8Observer029_379DCD89C1164EFF4D1BDB8B7B92N1ALLO
+ _symbolic _____y_____y_____Sg_GG s23_ContiguousArrayStorageC 9JetEngine7PromiseC8Observer029_379DCD89C1164EFF4D1BDB8B7B92N1ALLO AC10JSONObjectV
+ _symbolic _____yySSYbcG s23_ContiguousArrayStorageC
+ _symbolic _____yySS_SStYbcSgG 2os21OSAllocatedUnfairLockV
+ _symbolic _____yySS_SStYbcSg_____G s13ManagedBufferCsRi__rlE So16os_unfair_lock_sV
+ _symbolic xq_Ri_zRi0_zRi__Ri0__r0_lySSytIseghnr_Sg
+ _symbolic ySSYbc
+ _symbolic yt_____y______pGIegno_ 9JetEngine7PromiseC AA39MetricsEventLinterConfigurationProviderP
+ _type_layout_string 9JetEngine0A18PackReloadObserverC0E5State33_5061A21CB35A734507373825AFBA7679LLV
+ _type_layout_string 9JetEngine0A18PackReloadObserverC13ListenerEntry33_5061A21CB35A734507373825AFBA7679LLV
+ _type_layout_string 9JetEngine22PushChannelStateRecordV
+ _type_layout_string 9JetEngine27PushChannelStateSQLiteStoreV
+ block_copy_helper.20
+ block_copy_helper.21
+ block_copy_helper.264
+ block_copy_helper.273
+ block_copy_helper.282
+ block_copy_helper.290
+ block_copy_helper.298
+ block_copy_helper.304
+ block_copy_helper.312
+ block_copy_helper.319
+ block_copy_helper.350
+ block_copy_helper.358
+ block_copy_helper.366
+ block_copy_helper.374
+ block_copy_helper.381
+ block_copy_helper.389
+ block_copy_helper.399
+ block_copy_helper.414
+ block_copy_helper.436
+ block_copy_helper.448
+ block_copy_helper.45
+ block_copy_helper.456
+ block_copy_helper.464
+ block_copy_helper.472
+ block_copy_helper.480
+ block_copy_helper.488
+ block_copy_helper.496
+ block_copy_helper.504
+ block_copy_helper.512
+ block_copy_helper.520
+ block_copy_helper.523
+ block_copy_helper.53
+ block_copy_helper.70
+ block_copy_helper.76
+ block_descriptor.22
+ block_descriptor.23
+ block_descriptor.266
+ block_descriptor.275
+ block_descriptor.284
+ block_descriptor.292
+ block_descriptor.300
+ block_descriptor.306
+ block_descriptor.314
+ block_descriptor.321
+ block_descriptor.352
+ block_descriptor.360
+ block_descriptor.368
+ block_descriptor.376
+ block_descriptor.383
+ block_descriptor.391
+ block_descriptor.401
+ block_descriptor.416
+ block_descriptor.438
+ block_descriptor.450
+ block_descriptor.458
+ block_descriptor.466
+ block_descriptor.47
+ block_descriptor.474
+ block_descriptor.482
+ block_descriptor.490
+ block_descriptor.498
+ block_descriptor.506
+ block_descriptor.514
+ block_descriptor.522
+ block_descriptor.525
+ block_descriptor.55
+ block_descriptor.72
+ block_descriptor.78
+ block_destroy_helper.21
+ block_destroy_helper.22
+ block_destroy_helper.265
+ block_destroy_helper.274
+ block_destroy_helper.283
+ block_destroy_helper.291
+ block_destroy_helper.299
+ block_destroy_helper.305
+ block_destroy_helper.313
+ block_destroy_helper.320
+ block_destroy_helper.351
+ block_destroy_helper.359
+ block_destroy_helper.367
+ block_destroy_helper.375
+ block_destroy_helper.382
+ block_destroy_helper.390
+ block_destroy_helper.400
+ block_destroy_helper.415
+ block_destroy_helper.437
+ block_destroy_helper.449
+ block_destroy_helper.457
+ block_destroy_helper.46
+ block_destroy_helper.465
+ block_destroy_helper.473
+ block_destroy_helper.481
+ block_destroy_helper.489
+ block_destroy_helper.497
+ block_destroy_helper.505
+ block_destroy_helper.513
+ block_destroy_helper.521
+ block_destroy_helper.524
+ block_destroy_helper.54
+ block_destroy_helper.71
+ block_destroy_helper.77
+ get_type_metadata 15Synchronization5MutexVySDy9JetEngine12DiskPropertyOAD06CachedeF033_3D988632E755F3184F7A0396680788AELLVGG noncopyable.2
+ objectdestroy.24Tm
+ objectdestroy.256Tm
+ objectdestroy.259Tm
+ objectdestroy.317Tm
+ objectdestroy.348Tm
+ objectdestroy.362Tm
+ objectdestroy.372Tm
+ objectdestroy.389Tm
+ objectdestroy.403Tm
+ objectdestroy.431Tm
+ objectdestroy.50Tm
+ objectdestroy.73Tm
- ___swift_memcpy145_8
- ___swift_memcpy96_8
- __swift_FORCE_LOAD_$_swiftCompression
- __swift_FORCE_LOAD_$_swiftCompression_$_JetEngine
- _associated conformance 9JetEngine20SQLiteStatementErrorOSHAASQ
- _malloc
- _objc_claimAutoreleasedReturnValue
- _objc_release_x10
- _objc_retain_x4
- _objc_retain_x5
- _objc_retain_x7
- _swift_deallocBox
- _symbolic SSSg______pIegHozo_ s5ErrorP
- _symbolic ____________pt s11AnyHashableV 9JetEngine15PipelineBackoffP
- _symbolic _____z_Xx 9JetEngine0A9PackAssetV
- _symbolic ySSYbcSg
- _type_layout_string 9JetEngine7JSStackC7OptionsV
- block_copy_helper.281
- block_copy_helper.289
- block_copy_helper.297
- block_copy_helper.303
- block_copy_helper.311
- block_copy_helper.318
- block_copy_helper.345
- block_copy_helper.349
- block_copy_helper.354
- block_copy_helper.357
- block_copy_helper.365
- block_copy_helper.373
- block_copy_helper.380
- block_copy_helper.388
- block_copy_helper.398
- block_copy_helper.413
- block_copy_helper.435
- block_copy_helper.44
- block_copy_helper.447
- block_copy_helper.455
- block_copy_helper.46
- block_copy_helper.463
- block_copy_helper.471
- block_copy_helper.479
- block_copy_helper.487
- block_copy_helper.495
- block_copy_helper.503
- block_copy_helper.511
- block_copy_helper.519
- block_copy_helper.52
- block_copy_helper.533
- block_copy_helper.69
- block_copy_helper.75
- block_descriptor.283
- block_descriptor.291
- block_descriptor.299
- block_descriptor.305
- block_descriptor.313
- block_descriptor.320
- block_descriptor.347
- block_descriptor.351
- block_descriptor.356
- block_descriptor.359
- block_descriptor.367
- block_descriptor.375
- block_descriptor.382
- block_descriptor.390
- block_descriptor.400
- block_descriptor.415
- block_descriptor.437
- block_descriptor.449
- block_descriptor.457
- block_descriptor.46
- block_descriptor.465
- block_descriptor.473
- block_descriptor.48
- block_descriptor.481
- block_descriptor.489
- block_descriptor.497
- block_descriptor.505
- block_descriptor.513
- block_descriptor.521
- block_descriptor.535
- block_descriptor.54
- block_descriptor.71
- block_descriptor.77
- block_destroy_helper.282
- block_destroy_helper.290
- block_destroy_helper.298
- block_destroy_helper.304
- block_destroy_helper.312
- block_destroy_helper.319
- block_destroy_helper.346
- block_destroy_helper.350
- block_destroy_helper.355
- block_destroy_helper.358
- block_destroy_helper.366
- block_destroy_helper.374
- block_destroy_helper.381
- block_destroy_helper.389
- block_destroy_helper.399
- block_destroy_helper.414
- block_destroy_helper.436
- block_destroy_helper.448
- block_destroy_helper.45
- block_destroy_helper.456
- block_destroy_helper.464
- block_destroy_helper.47
- block_destroy_helper.472
- block_destroy_helper.480
- block_destroy_helper.488
- block_destroy_helper.496
- block_destroy_helper.504
- block_destroy_helper.512
- block_destroy_helper.520
- block_destroy_helper.53
- block_destroy_helper.534
- block_destroy_helper.70
- block_destroy_helper.76
- get_type_metadata 15Synchronization5MutexVySDy9JetEngine12DiskPropertyOAD06CachedeF033_3D988632E755F3184F7A0396680788AELLVGG.2
- objectdestroy.13Tm
- objectdestroy.26Tm
- objectdestroy.316Tm
- objectdestroy.337Tm
- objectdestroy.340Tm
- objectdestroy.354Tm
- objectdestroy.35Tm
- objectdestroy.364Tm
- objectdestroy.381Tm
- objectdestroy.395Tm
- objectdestroy.40Tm
- objectdestroy.420Tm
- objectdestroy.49Tm
- objectdestroy.72Tm

```
