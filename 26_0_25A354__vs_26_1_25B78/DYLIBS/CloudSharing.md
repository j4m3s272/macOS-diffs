## CloudSharing

> `/System/Library/PrivateFrameworks/CloudSharing.framework/Versions/A/CloudSharing`

```diff

-215.0.0.0.0
-  __TEXT.__text: 0x1c7a8
-  __TEXT.__auth_stubs: 0x660
-  __TEXT.__objc_methlist: 0x348
-  __TEXT.__const: 0x2f8
-  __TEXT.__cstring: 0xa27
-  __TEXT.__constg_swiftt: 0x188
-  __TEXT.__swift5_typeref: 0x343
+215.1.8.0.0
+  __TEXT.__text: 0x20e00
+  __TEXT.__auth_stubs: 0x6a0
+  __TEXT.__objc_methlist: 0x374
+  __TEXT.__const: 0x36c
+  __TEXT.__cstring: 0xb67
+  __TEXT.__constg_swiftt: 0x190
+  __TEXT.__swift5_typeref: 0x34d
   __TEXT.__swift5_builtin: 0x50
   __TEXT.__swift5_reflstr: 0x23
   __TEXT.__swift5_fieldmd: 0x3c
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_proto: 0x18
   __TEXT.__swift5_types: 0x14
-  __TEXT.__swift5_capture: 0x448
-  __TEXT.__oslogstring: 0xb4c
-  __TEXT.__unwind_info: 0x2c0
-  __TEXT.__eh_frame: 0x48
+  __TEXT.__swift5_capture: 0x498
+  __TEXT.__oslogstring: 0xcac
+  __TEXT.__unwind_info: 0x2d0
+  __TEXT.__eh_frame: 0xc8
   __TEXT.__objc_classname: 0x1c
-  __TEXT.__objc_methname: 0x1532
+  __TEXT.__objc_methname: 0x1694
   __TEXT.__objc_methtype: 0xb1
-  __TEXT.__objc_stubs: 0x2c0
-  __DATA_CONST.__got: 0xd0
+  __TEXT.__objc_stubs: 0x2e0
+  __DATA_CONST.__got: 0xe0
   __DATA_CONST.__const: 0x78
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x268
+  __DATA_CONST.__objc_selrefs: 0x298
   __DATA_CONST.__objc_protorefs: 0x8
-  __AUTH_CONST.__auth_got: 0x338
+  __AUTH_CONST.__auth_got: 0x358
   __AUTH_CONST.__auth_ptr: 0x118
-  __AUTH_CONST.__const: 0x12a0
-  __AUTH_CONST.__objc_const: 0x278
+  __AUTH_CONST.__const: 0x1408
+  __AUTH_CONST.__objc_const: 0x280
   __AUTH.__objc_data: 0x48
-  __DATA.__data: 0x110
+  __DATA.__data: 0x158
   __DATA.__bss: 0x310
-  __DATA_DIRTY.__objc_data: 0x1b8
-  __DATA_DIRTY.__data: 0x70
+  __DATA_DIRTY.__objc_data: 0x1c0
+  __DATA_DIRTY.__data: 0x58
   __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
+  - /System/Library/Frameworks/FileProvider.framework/Versions/A/FileProvider
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/SharedWithYouCore.framework/Versions/A/SharedWithYouCore
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 84597F0E-DDC1-3A16-BA10-C917D0EEE63D
-  Functions: 406
-  Symbols:   347
+  UUID: 18119157-B4A1-3C47-917A-55C1282C9FE8
+  Functions: 432
+  Symbols:   366
   CStrings:  0
 
Symbols:
+ +[CSCloudSharing addParticipantsToShareWithFileOrFolderURL:share:emailAddresses:phoneNumbers:optionsGroups:completionHandler:]
+ _NSPOSIXErrorDomain
+ _OBJC_CLASS_$_FPSandboxingURLWrapper
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ _objc_msgSend$callForAddParticipantsToShareWithFileOrFolderURL:share:emailAddresses:phoneNumbers:optionsGroups:reply:
+ _swift_arrayDestroy
+ _swift_getObjCClassFromMetadata
+ _symbolic ______pSg s5ErrorP
+ block_copy_helper.130
+ block_copy_helper.148
+ block_copy_helper.159
+ block_copy_helper.169
+ block_copy_helper.180
+ block_copy_helper.191
+ block_copy_helper.202
+ block_copy_helper.213
+ block_copy_helper.224
+ block_copy_helper.235
+ block_copy_helper.246
+ block_copy_helper.256
+ block_copy_helper.267
+ block_copy_helper.277
+ block_copy_helper.287
+ block_copy_helper.297
+ block_copy_helper.308
+ block_copy_helper.319
+ block_copy_helper.329
+ block_copy_helper.340
+ block_copy_helper.351
+ block_copy_helper.362
+ block_copy_helper.373
+ block_copy_helper.383
+ block_copy_helper.390
+ block_copy_helper.393
+ block_descriptor.132
+ block_descriptor.150
+ block_descriptor.161
+ block_descriptor.171
+ block_descriptor.182
+ block_descriptor.193
+ block_descriptor.204
+ block_descriptor.215
+ block_descriptor.226
+ block_descriptor.237
+ block_descriptor.248
+ block_descriptor.258
+ block_descriptor.269
+ block_descriptor.279
+ block_descriptor.289
+ block_descriptor.299
+ block_descriptor.310
+ block_descriptor.321
+ block_descriptor.331
+ block_descriptor.342
+ block_descriptor.353
+ block_descriptor.364
+ block_descriptor.375
+ block_descriptor.385
+ block_descriptor.392
+ block_descriptor.395
+ block_destroy_helper.131
+ block_destroy_helper.149
+ block_destroy_helper.160
+ block_destroy_helper.170
+ block_destroy_helper.181
+ block_destroy_helper.192
+ block_destroy_helper.203
+ block_destroy_helper.214
+ block_destroy_helper.225
+ block_destroy_helper.236
+ block_destroy_helper.247
+ block_destroy_helper.257
+ block_destroy_helper.268
+ block_destroy_helper.278
+ block_destroy_helper.288
+ block_destroy_helper.298
+ block_destroy_helper.309
+ block_destroy_helper.320
+ block_destroy_helper.330
+ block_destroy_helper.341
+ block_destroy_helper.352
+ block_destroy_helper.363
+ block_destroy_helper.374
+ block_destroy_helper.384
+ block_destroy_helper.391
+ block_destroy_helper.394
- ___swift_instantiateConcreteTypeFromMangledName
- block_copy_helper.147
- block_copy_helper.157
- block_copy_helper.168
- block_copy_helper.179
- block_copy_helper.190
- block_copy_helper.201
- block_copy_helper.212
- block_copy_helper.223
- block_copy_helper.233
- block_copy_helper.244
- block_copy_helper.254
- block_copy_helper.264
- block_copy_helper.274
- block_copy_helper.285
- block_copy_helper.296
- block_copy_helper.306
- block_copy_helper.317
- block_copy_helper.328
- block_copy_helper.339
- block_copy_helper.350
- block_copy_helper.360
- block_copy_helper.363
- block_descriptor.149
- block_descriptor.159
- block_descriptor.170
- block_descriptor.181
- block_descriptor.192
- block_descriptor.203
- block_descriptor.214
- block_descriptor.225
- block_descriptor.235
- block_descriptor.246
- block_descriptor.256
- block_descriptor.266
- block_descriptor.276
- block_descriptor.287
- block_descriptor.298
- block_descriptor.308
- block_descriptor.319
- block_descriptor.330
- block_descriptor.341
- block_descriptor.352
- block_descriptor.362
- block_descriptor.365
- block_destroy_helper.148
- block_destroy_helper.158
- block_destroy_helper.169
- block_destroy_helper.180
- block_destroy_helper.191
- block_destroy_helper.202
- block_destroy_helper.213
- block_destroy_helper.224
- block_destroy_helper.234
- block_destroy_helper.245
- block_destroy_helper.255
- block_destroy_helper.265
- block_destroy_helper.275
- block_destroy_helper.286
- block_destroy_helper.297
- block_destroy_helper.307
- block_destroy_helper.318
- block_destroy_helper.329
- block_destroy_helper.340
- block_destroy_helper.351
- block_destroy_helper.361
- block_destroy_helper.364

```
