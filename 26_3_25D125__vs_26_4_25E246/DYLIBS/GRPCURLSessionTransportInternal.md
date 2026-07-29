## GRPCURLSessionTransportInternal

> `/System/Library/PrivateFrameworks/GRPCURLSessionTransportInternal.framework/Versions/A/GRPCURLSessionTransportInternal`

```diff

 1.3.0.1.0
-  __TEXT.__text: 0x409d4
-  __TEXT.__auth_stubs: 0x12d0
+  __TEXT.__text: 0x40450
+  __TEXT.__auth_stubs: 0x12e0
   __TEXT.__objc_methlist: 0x2ac
-  __TEXT.__const: 0x1f7e
-  __TEXT.__swift5_typeref: 0x12dc
+  __TEXT.__const: 0x1f9e
+  __TEXT.__swift5_typeref: 0x129e
   __TEXT.__constg_swiftt: 0xdac
-  __TEXT.__swift5_reflstr: 0xa78
+  __TEXT.__swift5_reflstr: 0xa88
   __TEXT.__swift5_fieldmd: 0xd9c
   __TEXT.__swift5_builtin: 0x8c
   __TEXT.__swift5_assocty: 0xd8
   __TEXT.__swift5_proto: 0x84
   __TEXT.__swift5_types: 0x110
-  __TEXT.__cstring: 0xd48
+  __TEXT.__cstring: 0xa38
   __TEXT.__swift5_capture: 0x190
   __TEXT.__swift5_protos: 0x8
   __TEXT.__swift_as_entry: 0xa0

   __TEXT.__swift5_mpenum: 0x84
   __TEXT.__oslogstring: 0x521
   __TEXT.__swift5_types2: 0x1c
-  __TEXT.__unwind_info: 0xcd8
-  __TEXT.__eh_frame: 0x1850
-  __TEXT.__objc_classname: 0x61
-  __TEXT.__objc_methname: 0x689
-  __TEXT.__objc_methtype: 0x67a
+  __TEXT.__unwind_info: 0xd00
+  __TEXT.__eh_frame: 0x1908
+  __TEXT.__objc_classname: 0x161
+  __TEXT.__objc_methname: 0x8d6
+  __TEXT.__objc_methtype: 0x6b2
+  __TEXT.__objc_stubs: 0x2c0
   __DATA_CONST.__got: 0x2c8
   __DATA_CONST.__const: 0xa8
   __DATA_CONST.__objc_classlist: 0x18

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x200
   __DATA_CONST.__objc_protorefs: 0x28
-  __AUTH_CONST.__auth_got: 0x968
-  __AUTH_CONST.__auth_ptr: 0x458
+  __AUTH_CONST.__auth_got: 0x978
+  __AUTH_CONST.__auth_ptr: 0x450
   __AUTH_CONST.__const: 0x1c50
   __AUTH_CONST.__objc_const: 0x958
-  __AUTH.__objc_data: 0x228
-  __AUTH.__data: 0xb30
-  __DATA.__data: 0x1a88
-  __DATA.__bss: 0xf80
-  __DATA.__common: 0x20
+  __AUTH.__objc_data: 0x1d8
+  __AUTH.__data: 0x6f0
+  __DATA.__data: 0x1940
+  __DATA.__bss: 0xf00
+  __DATA.__common: 0x18
+  __DATA_DIRTY.__objc_data: 0x50
+  __DATA_DIRTY.__data: 0x578
+  __DATA_DIRTY.__common: 0x8
+  __DATA_DIRTY.__bss: 0x80
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: E433C6A7-2D7D-3C33-90D2-25115E0B9E47
-  Functions: 1037
-  Symbols:   590
+  UUID: DA8D599B-6086-3336-8366-7A333FF31E84
+  Functions: 1029
+  Symbols:   611
   CStrings:  0
 
Symbols:
+ _objc_msgSend$_CFURLRequest
+ _objc_msgSend$_trailers
+ _objc_msgSend$addValue:forHTTPHeaderField:
+ _objc_msgSend$allHeaderFields
+ _objc_msgSend$cancel
+ _objc_msgSend$close
+ _objc_msgSend$getBoundStreamsWithBufferSize:inputStream:outputStream:
+ _objc_msgSend$hasSpaceAvailable
+ _objc_msgSend$init
+ _objc_msgSend$initWithURL:cachePolicy:timeoutInterval:
+ _objc_msgSend$open
+ _objc_msgSend$resume
+ _objc_msgSend$setAssumesHTTP3Capable:
+ _objc_msgSend$setDelegate:
+ _objc_msgSend$setHTTPMethod:
+ _objc_msgSend$statusCode
+ _objc_msgSend$streamError
+ _objc_msgSend$streamStatus
+ _objc_msgSend$suspend
+ _objc_msgSend$uploadTaskWithStreamedRequest:
+ _objc_msgSend$valueForHTTPHeaderField:
+ _objc_msgSend$write:maxLength:
+ _swift_release_n
+ block_copy_helper.15
+ block_descriptor.17
+ block_destroy_helper.16
+ get_type_metadata 15Synchronization5MutexVy31GRPCURLSessionTransportInternal010URLSessionD0C5State021_5F152AE2B9124F2744E3L10EF84A69884LLOG noncopyable.10
+ get_type_metadata 15Synchronization5MutexVy31GRPCURLSessionTransportInternal27StreamingURLSessionDelegateC5State33_72E1960A3953CAEC639D6E2C019E90C5LLOG noncopyable.7
+ get_type_metadata 15Synchronization5MutexVySbG noncopyable.6
+ get_type_metadata 31GRPCURLSessionTransportInternal010URLSessionB0C5State021_5F152AE2B9124F2744E3J10EF84A69884LLO12NotConnectedV noncopyable.34
+ get_type_metadata 31GRPCURLSessionTransportInternal010URLSessionB0C5State021_5F152AE2B9124F2744E3J10EF84A69884LLO12ShuttingDownV noncopyable.36
+ get_type_metadata 31GRPCURLSessionTransportInternal010URLSessionB0C5State021_5F152AE2B9124F2744E3J10EF84A69884LLO9ConnectedV noncopyable.35
+ get_type_metadata 31GRPCURLSessionTransportInternal27StreamingURLSessionDelegateC5State33_72E1960A3953CAEC639D6E2C019E90C5LLO4IdleV noncopyable.10
+ get_type_metadata 31GRPCURLSessionTransportInternal27StreamingURLSessionDelegateC5State33_72E1960A3953CAEC639D6E2C019E90C5LLO9ReceivingV noncopyable.11
+ get_type_metadata ScIRzl15Synchronization6AtomicVySbG noncopyable.3
- _symbolic _____y_____y_____G_G 31GRPCURLSessionTransportInternal14BufferedStreamV01_C20BackPressureStrategyO 08GRPCCoreC014RPCRequestPartO AA0aB5BytesV
- _symbolic _____y_____y_____G_G 31GRPCURLSessionTransportInternal14BufferedStreamV01_C20BackPressureStrategyO 08GRPCCoreC015RPCResponsePartO AA0aB5BytesV
- block_copy_helper.14
- block_descriptor.16
- block_destroy_helper.15
- get_type_metadata 15Synchronization5MutexVy31GRPCURLSessionTransportInternal010URLSessionD0C5State021_5F152AE2B9124F2744E3L10EF84A69884LLOG.10
- get_type_metadata 15Synchronization5MutexVy31GRPCURLSessionTransportInternal27StreamingURLSessionDelegateC5State33_72E1960A3953CAEC639D6E2C019E90C5LLOG.7
- get_type_metadata 15Synchronization5MutexVySbG.6
- get_type_metadata 31GRPCURLSessionTransportInternal010URLSessionB0C5State021_5F152AE2B9124F2744E3J10EF84A69884LLO12NotConnectedV.34
- get_type_metadata 31GRPCURLSessionTransportInternal010URLSessionB0C5State021_5F152AE2B9124F2744E3J10EF84A69884LLO12ShuttingDownV.36
- get_type_metadata 31GRPCURLSessionTransportInternal010URLSessionB0C5State021_5F152AE2B9124F2744E3J10EF84A69884LLO9ConnectedV.35
- get_type_metadata 31GRPCURLSessionTransportInternal27StreamingURLSessionDelegateC5State33_72E1960A3953CAEC639D6E2C019E90C5LLO4IdleV.10
- get_type_metadata 31GRPCURLSessionTransportInternal27StreamingURLSessionDelegateC5State33_72E1960A3953CAEC639D6E2C019E90C5LLO9ReceivingV.11
- get_type_metadata ScIRzl15Synchronization6AtomicVySbG.3

```
