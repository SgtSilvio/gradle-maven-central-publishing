# Changelog

## 0.6.0

_2026-10-27_

### ℹ️ Miscellaneous
- Updated dependencies


## 0.5.0

_2026-03-07_

### ✨ Improvements
- Added missing input path sensitivity in `MavenCentralUploadTask`

### ℹ️ Miscellaneous
- Updated dependencies


## 0.4.1

_2025-06-11_

### ✨ Improvements
- Improve compatibility with older Kotlin/Gradle versions


## 0.4.0

_2025-03-31_

### ✨ Improvements
- The `publish` lifecycle task now depends on the `publishToMavenCentral` task


## 0.3.0

_2025-03-31_

### ✨ Improvements
- Exclude unnecessary `maven-metadata.xml` files in bundle
- Added `MavenCentralUploadTask.waitUntilFullyPublished` with convention `false`: The task will already treat the `PUBLISHING` state as successful, as validation is already passed and moving to the `PUBLISHED` state can take a lot of time.
- Added configurable `MavenCentralUploadTask.statusRequestInterval` with convention 1s


## 0.2.0

_2025-03-30_

### ✨ Improvements
- Treat 3 request errors as temporary while waiting on a deployment state

### 🐞 Bug fixes
- Add missing root path to `MavenCentralUploadTask.baseUrl` convention


## 0.1.0

_2025-03-29_
