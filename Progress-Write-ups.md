# Journal

## Week of 2019-01-07
* Android Studio:
  * Created DecompileTestProject app
  * Added `<uses-permission.../>` to the manifest.  *This is an example of a permission that will be added/removed later*
    These need to be formatted.
* File Manipulation:
  * `unzip app-debug.apk` in ~/Downloads/decompile_test/app-debug/
    * didn't find the `stings.xml` file I was looking for.  Need to try re-compiling and find a different form of the APK


*_To Do_*:
* Draft swap code based on [this paper](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-tian.pdf).

## Week of 2018-12-17
### Tools used
The tools explored so far (APKTool and baksmali) are both necessary for de-compiling Android apps, exploring their source code and dalvik details, and then recompilation.  Both are easy to use for their specific tasks, however knowledge of Android is necessary to make meaningful changes to an app.
