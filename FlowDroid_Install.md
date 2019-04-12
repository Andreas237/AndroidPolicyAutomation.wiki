# Installing FlowDroid
2019-03-19

### Instructions in order
  1. Install [Maven](#Maven "Goto Maven")
  2. Install [Android](#Android-Studio "Goto Android-Studio") Studio and SDK Manager
  3. Clone into [DroidBench](#DroidBench "Goto DroidBench")
  4. Clone into [FlowDroid](#FlowDroid "Goto FlowDroid")
  5. Run the [CLI-Only](#CLI-Only "Goto CLI-Only") if you like
  6. [Build-with-Maven](#Build-with-Maven "Goto Build-with-Maven")
  7. [Usage](#Usage "Goto Usage")





## Maven

Install [Apache Maven](https://maven.apache.org/) in order to build the full FlowDroid suite.  This can be skipped if running the [command line only](#CLI-Only "Goto CLI-Only") version.





## Android-Studio

FlowDroid uses several of the SDKs available with Android Studio.  Download Android Studio from the [official website](https://developer.android.com/studio/).

After you've install Android Studio start it up and enter the **_Configure_** > **_SDK Manager_** menu.  Download SDKs 16-20 at the minimum.  Building FlowDroid with Maven references these SDKs during testing.





## DroidBench

Clone into [DroidBench](https://github.com/secure-software-engineering/DroidBench).  DroidBench is the test suite for FlowDroid.





## FlowDroid

Clone into the [FlowDroid repository](https://github.com/secure-software-engineering/FlowDroid) on Github.  This downloads the necessary `.jar` files needed to run FlowDroid from the CLI, and build with Maven.





### Sources and Sinks

A default file is provided in the `<FlowDroid Directory>/soot-infoflow-android/` directory.  You can reference any source-sink file.





## CLI-Only
_Optional_

Run the following command:
```
java -jar soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
    -a <APK File to Analyze> \
    -p <Android JAR folder> \
    -s <SourcesSinks file>
```

Finding your **_Android Jar Folder_** described in [Build-with-Maven](#Build-with-Maven "Goto Build-with-Maven").





## Build-with-Maven

Set `ANDRROID_JARS` for your environment. Find your Android SDKs folder by starting Android Studio, going to  **_Configure_** > **_SDK Manager_**, noting the **_SDK Location_**, and then appending `/platforms`.  This is where the SDKs were downloaded.


Next you need to set `DROIDBENCH` for your environment.  Notice that wherever you cloned DroidBench there is a directory called `apks/`.


Finally, from `<FlowDroid Directory>`, where `pom.xml` is located, run:
```
export ANDRROID_JARS=<android sdk location/platforms
export DROIDBENCH=<path to droidbench>/apks
mvn install
```

On my Macbook Pro 2015 it took about 15 minutes to run.  You will find newly compiled `.jar` in
```
<FlowDroid Directory>/soot-infoflow-android/target
```



## Usage

Run the `jar` against an `apk`, let FlowDroid know where your Android SDKs are, and where the sources and sinks file is.
```
java -Xmx1024m -jar ~/Development/Libraries/FlowDroid/soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
-a ~/Development/APKs/iRobot_com.irobot.home.apk \
-p ~/Library/Android/sdk/platforms \
-s ~/Development/Libraries/FlowDroid/soot-infoflow-android/SourcesAndSinks.txt \
-o ~/Downloads/iRobot_com.txt
```

FlowDroid provides a `--help` command

```java -jar soot-infoflow-cmd-jar-with-dependencies.jar --help```
