## Week of 2019-01-21
* [Android Unique IDs Best Practices](https://developer.android.com/training/articles/user-data-ids)
  * Best Practices
    * Recommend using *Instance ID* for a unique identifier of an application, rather than a device ID.
      Recommendation 2 is to create a unique *Global Unique ID* (_GUID_) at install time.
    * *Avoid Hardware IDs* such as IMEI or Android ID (SSAID)
    * *Advertising ID* should be used for user profiling
      * _Limited Ad Tracking_ flag should be respected/used to avoid collecting PII
    * *Use Instance ID or GUID whenever possible* except to detect payment fraud and for telephony.
    * *SafetyNet API* is the easiest way to determine if a device genuine without infringing on privacy.
  * Working with instance and GUID:
    * Persist as long as the app is installed
    * Provide better privacy than non-resettable hardware IDs
    * Come with key/pair for signing
    * Creating a GUID (Kotlin): `var uniqueID = UUID.randomUUID().toString()`
    * Unix timestamp at installation provides the best seed for random generators
  * Other interesting Info
    * ID Scope
    * Recommendations for which ID to use where


## Week of 2019-01-14
* CICI Examples
  * Added GPS example changing accuracy
  * Droidifying
    * Figure 2: Define Randomized Device ID
      * obtain International Mobile Equipment Identity (IMEI):
        * Must add READ_PHONE_STATE permission to the manifest
        * `string id = getImei()` // [ref here](https://developer.android.com/reference/android/telephony/TelephonyManager#getImei(int))
      * obtain Type Allocation Code (TAC) [see here](https://en.wikipedia.org/wiki/International_Mobile_Equipment_Identity)
      * 6 digit pseudorandom number (serial)
      * `return checksum = TAC + serial + checksum(TAC,serial)`
    * Figure 3: PRI for limiting the accelerometer
      * Info on max values of the accelerometer [here](https://stackoverflow.com/questions/12739143/android-accelerometer-max-values)
      * Android page on the accelerometer, and all motion sensors [here](https://developer.android.com/guide/topics/sensors/sensors_motion#sensors-motion-accel)
    * Figure 4: PRI to encrypt data
      * Kotlin doesn't have any native encryption libraries


## Week of 2019-01-07
* Android Reading:
  * Android Studio Workflow [here](https://developer.android.com/studio/workflow) is *_very_* helpful
  * [Android Security Tips](https://developer.android.com/training/articles/security-tips)
  * [Android Security in general](https://developer.android.com/work/dpc/security)
* Android Studio:
  * Created DecompileTestProject app
  * Added `<uses-permission.../>` to the manifest.  *This is an example of a permission that will be added/removed later*
    These need to be formatted.
* File Manipulation:
  * `unzip app-debug.apk` in ~/Downloads/decompile_test/app-debug/
    * didn't find the `stings.xml` file I was looking for.  Need to try re-compiling and find a different form of the APK
* Working with the Manifest
  * AndroidPermissionsWorksheet.xlsx: creating a list of permissions that may be added/removed
  * Perission_Patching_Example.docx: Demonstrates how permissions would be added/removed


*_To Do_*:
* Draft swap code based on [this paper](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-tian.pdf).





## Week of 2018-12-17
### Tools used
The tools explored so far (APKTool and baksmali) are both necessary for de-compiling Android apps, exploring their source code and dalvik details, and then recompilation.  Both are easy to use for their specific tasks, however knowledge of Android is necessary to make meaningful changes to an app.
