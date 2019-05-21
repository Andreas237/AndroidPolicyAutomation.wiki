## Week of 2019-05-19
* Tuesday: 
  * Testing FlowDroid build instructions on Kali Laptop
    * Cloned into FlowDroid and DroidBench
    * Finding Android Studio SDK installation: `~/Android/Sdk/platforms`
    * DroidBench folder: `~/Libraries/DroidBench`
    * FlowDroid folder: `~/Libraries/FlowDroid`
    * **Project Log** on 2019-03-17 Monday has details on troubleshooting steps.  Going through these
      * Got SDKs 17-19:  `mvn install`  failed
      * Running `mvn -DskipTests install`: success; 
      * tried `export DROIDBENCH=~/Libraries/DroidBench/apks` and `mvn install`:  `mvn install`  failed
      * Checking out `DroidBench`->`develop` branch and `FlowDroid`->`master` branch: `mvn install` failed
* Monday: Read and worked on my app.  Computer crashed while trying to run it, but it compiles...

## Week of 2019-05-12
* Thursday
  * Work on getting my Activity to write `get_name.xml` field contents to the DB.
    * No need to work with content provider (yet)
    * Need a path from `MainActivity` to `LeakyActivity`.
    * *Read Only Access* flag was set again.  Unsure how this happens
    * Android documentation on `Button` [here](https://developer.android.com/reference/android/widget/Button) is how I launch my activity.
    * Added button to page, but am getting an error despite copy pasta from Android docs...
* Wednesday
  * Read a [Vogella on Intents](https://www.vogella.com/tutorials/AndroidIntent/article.html)
  * Eventually got the project running.  
  * Lab closed after my midterm.  Attempted to work from home, but the project won't build. Kotlin-gradle plugin version, Gradle version. Running Android Studio as root solved some of the issues: updates weren't saving due to write permissions.  Strange since studio was opened as the user in the users home directory.

## Week of 2019-04-28
* Friday
  * Had the team call
  * Sent the weekly update
  * Created a new layout for my app.  need to capture user input per Yuan's suggestion on today's call.
* Thursday
  * Finished Android UI Udacity course
  * Picked up where I left off with Android App Dev on Udacity
  * Gather rootkit for Note4 because I can't remember the pin...
* Wednesday
  * Doubled the memory and the below command is still crashing, despite working on Monday with half the memory.
  * Command:
    ```
    java -Xmx2048m -jar ~/Development/Libraries/FlowDroid/soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
    -a ~/Development/ResearchAsst2019/AndroidPolicyAutomation/APKs/LibriVox_app.librivox.android.apk \
    -p ~/Library/Android/sdk/platforms \
    -s ~/Development/Libraries/FlowDroid/soot-infoflow-android/SourcesAndSinks.txt \
    -sp
    -md 10 \
    -process-multiple-dex \
    --cgalgo RTA \
    -o ~/Downloads/LibriVox_app.xml
    ```
      * Mod: `-sp` maybe sequential processing prevent crashing. Result: 70 sources and 306 sinks; 21 leaks found
* Tuesday
  * Modifying `.xml` source-sink to reflect leaks found in the `.txt` version.
    * Confusion:
      * First sink in `Ibotta_com.xml`: has `java.io.BufferedOutputStream` but in SourceSink file that doesn't exist.  Can find `java.io.__` with `byte[],int,int` as input types
      First source in `Ibotta_com.xml`: has `java.net.HttpURLConnection` but in SourceSink file that doesn't exist.
  * Attempted to find leaks in RT_News app.  With depth `-md 10` and 2048MB of memory the solver ran out of memory.
  * Command:
    ```
    java -Xmx2048m -jar ~/Development/Libraries/FlowDroid/soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
    -a ~/Development/ResearchAsst2019/AndroidPolicyAutomation/APKs/RT_News_com.rt.mobile.english.apk \
    -p ~/Library/Android/sdk/platforms \
    -s ~/Development/Libraries/FlowDroid/soot-infoflow-android/SourcesAndSinks.txt \
    --cgalgo RTA \
    -o ~/Downloads/RT_news.xml
    ```
      * Mod: removed call graph portion: completed, but no leaks found
      * Mod: added `--enablereflection` and `-process-multiple-dex`: completed no leaks found
      * Mod: added `--cgalgo RTA`, changed `-md 5`: crashed
      * Mod: removed source-sink, `--enablereflection`, `-md 5`: crashed
* Monday
  * Summary: changing max depth `-md 10` and call graph `--cgalgo CHA`/`--cgalgo RTA` options found leaks in `PACT` which it didn't previously find.  `.dot` files can be fed into [GraphViz](https://graphviz.org/) to generate an image.  How to generate `.dot` files is unknown.
  * Explore FlowDroid Options:
    * Mod path length: when running FlowDroid shows "Running with a maximum access path length of 5" which we should increase..
    * Regerate output for:
      * RT_News: decompiled, no leaks found
      * PACT: decompiled, with `-md 10`
        * `--cgalgo CHA` 1 leak
        * `--cgalgo VTA` 0 leak
        * `--cgalgo RTA` 1 leak
        * `--cgalgo SPARK` 0 leak
        * `--cgalgo GEOM` 0 leak
      * Command:
      ```
      java -Xmx2048m -jar ~/Development/Libraries/FlowDroid/soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
      -a ~/Development/ResearchAsst2019/AndroidPolicyAutomation/APKs/RT_News_com.rt.mobile.english.apk \
      -p ~/Library/Android/sdk/platforms \
      -s ~/Development/Libraries/FlowDroid/soot-infoflow-android/SourcesAndSinks.txt \
      -md 5 \
      -process-multiple-dex \
      --cgalgo RTA \
      -o ~/Downloads/RT_news_CHA.xml
      ```
        * Options in addition to `-a`, `-p`, `-s` are skipped: `-r`, `-cp`, `-process-multiple-dex`

## Week of 2019-04-21
  * Thursday
    * Explore FlowDroid Options **_(Only tested on LibreVox!  Test against other apps to verify leak count)_**:
      * `sourcesAndSinks.xml`: found **0** leaks in all the apps. Must use `.txt`
      * Mod `--cgalgo AUTO`: Another XML file. Has a bit more content, not sure why I want it
        * Mod `--cgalgo CHA`:
        * Mod `--cgalgo VTA`:
        * Mod `--cgalgo RTA`:
        * Mod `--cgalgo SPARK`:
        * Mod `--cgalgo GEOM`:
      * Mod `--enablereflection`: follow reflective methods.
        * Found same number of leaks
      * Mod `--paths`: Follow taint propogation paths, not just source-sink
        * Found fewer leaks than when using `--cgalgo AUTO`
      * Command:
      ```
      java -Xmx1024m -jar ~/Development/Libraries/FlowDroid/soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
      -a ~/Development/ResearchAsst2019/AndroidPolicyAutomation/APKs/RT_News_com.rt.mobile.english.apk \
      -p ~/Library/Android/sdk/platforms \
      -s ~/Development/Libraries/FlowDroid/soot-infoflow-android/SourcesAndSinks.txt \
      --enablereflection \
      --paths \  
      ```
  * Wednesday:
    * Add Extend one source/sink found in RT_News (nothing found means easier to work with).
      * Formatted all `.xml` files in the *FlowDroid_Output** folder.  See that README for details.
      * Extracted RT_News
      * Looked for `manifest.xml`, but it isn't generated using `**dex2jar**`.
        * `**Apktool**` can get the manifest, so adding that to the decompile script.
        * Decompiled all the APKs withe the new script.
      * //TODO: review manifests, find a usage of a manifest permission in the source, add that to the source/sink.
  * Tuesday:
    * Sink Analysis
      * Used `grep -n -R "java\.net\.HttpURLConnection" .` to check if an app is using a URL connection to send data
      * **LibreVox** use HTTP connection in com/google/android/gms/ads in a number of ways.  *NEXT*: Check if these are caught in the Source/Sink analysis
      * **Shopkick** uses HttpURLConnection extensively.  *NECT*: check the files it's called in.
    * Ibotta analysis
      * *bolts*
        * Deprecated [Facebook library](https://github.com/facebookarchive/Bolts-Java) for simplifying development.  
      * *androidx*
        * Per [this legitimate Google blog](https://android-developers.googleblog.com/2018/05/hello-world-androidx.html) AndroidX is a UX backward compatibility package.
        * This package is also in **LibreVox** and **Shopkick**, so I am assuming it is a fairly standard package.
  * Monday:
    * Ibotta analysis
      * *Butterknife* is a UI lib that seems uninteresting
      * *ch* has `GeoHashQuery.java` (part of Firebase?), `geohash.java` (Maven), `BoundingBox.java` (JavaFX API), `WGS84Point.java` which add functionality to make geolocating easier. These seem like they'll be implemented elsewhere to geolocate the user.

## Week of 2019-04-14
  * Friday
    * Updated [Scripts](https://github.com/Andreas237/AndroidPolicyAutomation/tree/master/Scripts) to show how the project should look to run the decompile script.
    * Regex to find leaks in Ibotta:
      * From `~/Development/ResearchAsst2019/AndroidPolicyAutomation/ExtractedJars/Ibotta_com.ibotta.android` check for HTTP connection found (first "Source") using
      `grep -n -R "java\.net\.HttpURLConnection" .`
  * Wednesday
    * Read [GroddDroid: a Gorilla for Triggering Malicious Behaviors](http://kharon.gforge.inria.fr/grodddroid.html)
      * Simulates UI input since some malware is loaded dynamically based on UI inputs
      * References packages that are commonly used as sinks.
    * [GPFInder](http://kharon.gforge.inria.fr/gpfinder.html) will be interesting once it is available
    * Continue decompilation automation
      * `clean.sh` and `decompile.sh` working.
      * Started reading sources code in Ibotta to get a sense of the structure
        and look at sketchy packages.
  * Tuesday
    * Make Ibotta output readable
    * Updating `decompile.sh` to have documentation and work more generally.
    * Updated through **Part 1**

## Week of 2019-04-07
  * Friday
    * Review the output of tests so far.  Do they contain information on what packages had leaks? If so those packages will be added to my `SourceSinksViews.xml` as test/practice cases.
    * Backtrack on apps we've FlowDroided, look into their source manually and find patterns. Are there any similarities, and any UI involved?
      * Dr Tian "demystifying hidden privacy settings" reduces the number of possible paths from one view to the next
      * Add src/snk for more views?  Add some from .txt to .xml from easiest out file
  * Thursday
    * Sources and Sinks: continued reading on them.  Having trouble understanding how to build one.
  * Wednesday
    * Read about taint analysis + sources and sinks
  * Tuesday
    * Read papers referencing SmartDroid, the goal being to find a newer/available tool for analysis.
        * Taint Analysis Papers to follow-up on [DroidInfer](https://www.cs.rpi.edu/~milanova/docs/DroidInfer.pdf) [Android Taint Flow Analysis for App Sets](https://www.cs.cmu.edu/~wklieber/papers/soap2014-didfail.pdf)
        * [LibD](http://delivery.acm.org.libproxy.uccs.edu/10.1145/3100000/3097409/p335-li.pdf?ip=128.198.6.196&id=3097409&acc=ACTIVE%20SERVICE&key=B63ACEF81C6334F5%2EBE54B6F0117A5174%2E4D4702B0C3E38B35%2E4D4702B0C3E38B35&__acm__=1554829735_168c522d2044be4737667c3c9724dc08): seems interesting for finding similarities in 3rd party libraries.
        * [DroidBot](http://delivery.acm.org.libproxy.uccs.edu/10.1145/3100000/3098352/p23-li.pdf?ip=128.198.6.196&id=3098352&acc=ACTIVE%20SERVICE&key=B63ACEF81C6334F5%2EBE54B6F0117A5174%2E4D4702B0C3E38B35%2E4D4702B0C3E38B35&__acm__=1554831001_d7656c603e672b9d0ff73a2bbf6ba037) for generating UI testing.
        * [Static Reference Analysis for GUI Objects in AndroidSoftware](http://delivery.acm.org.libproxy.uccs.edu/10.1145/2550000/2544159/p143-rountev.pdf?ip=128.198.6.196&id=2544159&acc=ACTIVE%20SERVICE&key=B63ACEF81C6334F5%2EBE54B6F0117A5174%2E4D4702B0C3E38B35%2E4D4702B0C3E38B35&__acm__=1554831184_b25614db23a0e8dc1d4027feef912c4b) Static GUI analysis tool for Android with high precision.
    * [Monkey](https://developer.android.com/studio/test/monkey) Android Test Suite simulates user input
    * Runs with XML source/sink:
      1 ```
        java -Xmx1024m -jar ~/Development/Libraries/FlowDroid/soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
        -a ~/Development/APKs/LibriVox_app.librivox.android.apk \
        -p ~/Library/Android/sdk/platforms \
        -s ~/Development/Libraries/FlowDroid/soot-infoflow-android/testAPKs/SourceSinkDefinitions/sourcesAndSinks.xml \
        -o ~/Downloads/LibriVox_app.txt
        ```
      2 Leaks by app: **nothing interesting to report**
        ~~
        * Ibotta
        * Shopkick
        * RT News
        * Huawei Health
        * PACT Health
        * LibreVox 0
        * iRobot 0
        ~~
  * Monday
    * Run FlowDroid on APKs:  
        1
          ```
          java -Xmx1024m -jar ~/Development/Libraries/FlowDroid/soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
          -a ~/Development/APKs/iRobot_com.irobot.home.apk \
          -p ~/Library/Android/sdk/platforms \
          -s ~/Development/Libraries/FlowDroid/soot-infoflow-android/SourcesAndSinks.txt \
          -o ~/Downloads/iRobot_com.txt
          ```
        2 Leaks by app:
          * Ibotta 4
          * Shopkick 15
          * RT News 0
          * Huawei Health 5
          * PACT Health 0
          * LibreVox 13
          * iRobot 3
      * Thoughts: Each app has a number of classes which FlowDroid ignores. Maybes these are good starting points.
      * Save output from FlowDroid
    * Used the generic Source-Sink file, not XML.  Only changed memory used


## Week of 2019-03-31
  * __SourcesAndSinks.txt__
    * Lots commented out. Most due to duplicate results of some sort or another
    * Easy to read, but I'm not familiar enough with all the packages to know what they are pulling for
    * _Next Step_:
      1. Find a package that takes user input, not already in the file
      2. Write Source/sink entry for that package
  * __AndroidCallbacks.txt__
    * Not a lot of detail on what the file is, but reading `Issues` shows that it is mandatory
    * Referenced [`android.view.inputmethod`](https://developer.android.com/reference/android/view/inputmethod/package-summary)
      * Not typically used, instead it recommends apps use `TextView` and `EditText`
      * _Next Step_:
        1. Check where `TextView`/`EditText` is in the SourceSink/AndroidCallbacks files
        2. Add `TextView`/`EditText` to SourceSink/AndroidCallbacks if not there

## Week of 2019-03-24
  * Spring Break.
  * FlowDroid running, completed the _Install_ page
    * Install instructions not working for Dr. Zhuang.  Need to try start-finish on my machine and troubleshoot.

## Week of 2019-03-17
* Friday
  * Ran against Huawei health and am working on understanding the output.
  * Using `java -jar soot-infoflow-cmd-jar-with-dependencies.jar --help` has a ton of info
  * My command
  ```
  java -jar ~/Development/Libraries/FlowDroid/soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
  -a ~/Development/ResearchAsst2019/AndroidPolicyAutomation/TestApks/Health_com.huawei.health.apk \
  -p ~/Library/Android/sdk/platforms \
  -s ~/Development/Libraries/FlowDroid/soot-infoflow-android/SourcesAndSinks.txt
  ```
* Wednesday
  * Submitting an issue with my command formatted as:
  ```
  java -jar <path to FlowDroid>/soot-infoflow-android-classes.jar soot.jimple.infoflow.android.TestApps.Test \
  -a <APK path> \
  -p <path to Android SDK>/platforms \
  -s <path to sources and sinks>/SourcesAndSinks.txt
  ```
* Tuesday
  * Couldn't get the command to run...  Tried a variety of ways, looked through the other issues.  Source of soot for cmd is very clear; android version clearly lacks the class.  It is evident in `pom.xml` so I am missing something.
  * Added [FlowDroid Install](https://github.com/Andreas237/AndroidPolicyAutomation/wiki/FlowDroid_Install) page
* Monday
  * Submitting an issue with the Maven build.   After reading through the surefire reports there are a number of APKs referenced in FlowDroid that aren't in the latest DroidBench.
  [Issue here](https://github.com/secure-software-engineering/FlowDroid/issues/136).
  * Contributor recommended using the **_develop_** build for **DroidBench**.  Switched to that, but received an old error after trying `mvn install`.
  * Replaced the **_pom.xml_** that I updated with the current pom in **FlowDroid**.  **_Failed: realized that the files the tests are looking for are in a `DroidBench/apk/` however FlowDroid is looking in `DroidBench/`.  Moved all the files to `DroidBench/`, running the install again.  ~~Will update the FlowDroid code ([see here](https://github.com/secure-software-engineering/FlowDroid/tree/master/soot-infoflow-android/test/soot/jimple/infoflow/android/test/droidBench)) if this works.~~
  * Appended `/apk` to `export DROIDBENCH=~/Development/Libraries/DroidBench/apk`
  * Need to install Android SDKs 17-19.  Do so in **Android Studio** > **Configure**, updated the path to the jars `export ANDROID_JARS=~/Library/Android/sdk/platforms`
  * **_mvn install_ success**
## Week of 2019-03-10
* Thursday
  * Troubleshoot Maven build, reading through closed issues.  Nothing yet.
* Wednesday
  * Maven Install
    * Set JAVA_HOME in ~/.bash_profile.  Undo if the error doesn't advance. WORKED!  Now Soot error
    * Soot error popping up now.  Apparently the instructions on the main page are incorrect...  To note:
      * [FlowDroid Issue regarding old Soot](https://github.com/secure-software-engineering/FlowDroid/issues/102) recommends [mainpage commands](https://github.com/secure-software-engineering/FlowDroid#running-the-command-line-tool).
      * Downloaded FlowDroid 2.7.1 jars [here](https://github.com/secure-software-engineering/FlowDroid/releases).
    * Maven Install seems to have succeeded.  I was following the wrong steps before...
      1. Install [Android Studio](https://developer.android.com/studio/), and the SDK in particular
      2. Clone the [FlowDroid repo](https://github.com/secure-software-engineering/FlowDroid)
      3. Clone [DroidBench repo](https://github.com/secure-software-engineering/DroidBench)
      4. Do the exports:
        * `export ANDROID_JARS=~/Library/Android/sdk/platforms`
        * `export DROIDBENCH=~/Development/Libraries/DroidBench/apk`
        * `export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_191.jdk/Contents/Home/`
      5. Follow the **Building The Tool With Maven** instructions
        * Error: surefire plugin. Attempt: update version to ~~latest~~ 2.22.1 in CentralRepo. Resolved.
        * **FAILED- re-run `mv install` from `~/Development/Libraries/FlowDroid**`
  * CLI Run
    * Worked.  Use this command
    `java -jar ~/Development/Libraries/FlowDroid/soot-infoflow-cmd/target/soot-infoflow-cmd-jar-with-dependencies.jar \
    -a ~/Development/ResearchAsst2019/AndroidPolicyAutomation/TestApks/Health_com.huawei.health.apk \
    -p ~/Library/Android/sdk/platforms/ -s ~/Development/Libraries/FlowDroid_SourcesSinks_TraintWrappers_Callbacks/SourcesAndSinks.txt`
  * References
    * [FlowDroid](https://github.com/secure-software-engineering/FlowDroid) front page
    * [SureFire](https://search.maven.org/artifact/org.apache.maven.plugins/maven-surefire-plugin/2.22.1/maven-plugin) plugin  
    * [Issue #112](https://github.com/secure-software-engineering/FlowDroid/issues/112): can't execute FlowDroid 2.70



* Tuesday
  * Error from yesterday was with my version of **Java**: the command *__javax__* was deprecated in v9 and beyond.  [Open JavaFX](https://openjfx.io/index.html) is the recommended path forward. This didn't work, and the same error is occurring.  Older versions of Java still have the problem reported. Will test several solutions tomorrow.
* Monday:
  * Command `soot-inflow andreasslovacek$ java -Xmx4g -cp sootclasses-trunk-jar-with-dependencies.jar:soot-infoflow.jar:soot-infoflow-android.jar:slf4j-api-1.7.5.jar:slf4j-simple-1.7.5.jar:axml-2.0.jar soot.jimple.infoflow.android.TestApps.Test "~/Development/ResearchAsst2019/AndroidPolicyAutomation/TestApks/Health_com.huawei.health.apk" ~/Library/Android/sdk/platforms` from `~/Development/Libraries/soot-inflow` throws a new exception
  * to do: troubleshoot `slf4j`
  * [Related issue in Github](https://github.com/Sable/soot/issues/1051)
  * Also read this https://github.com/ylimit/APK_CG/issues/1

## Week of 2019-03-03
* Thursday:
  * Continuing with the [directions](https://github.com/secure-software-engineering/soot-infoflow-android/wiki)
    * **Running FlowDroid**
    * From directory where soot-inflow **.jars** are: java -Xmx4g -cp soot-trunk.jar:soot-infoflow.jar:soot-infoflow-android.jar:slf4j-api-1.7.5.jar:slf4j-simple-1.7.5.jar:axml-2.0.jar soot.jimple.infoflow.android.TestApps.Test "~/Development/ResearchAsst2019/AndroidPolicyAutomation/TestApks/Health_com.huawei.health.apk" ~/Library/Android/sdk/platforms
    * Missing a **.jar**, _Error: Unable to initialize main class soot.jimple.infoflow.android.TestApps.Test_
  * Started reading the FlowDroid paper
    * Pros
      * DroidBench gives it a good measure
  * Call with Dr. Tian and Dr. Zhuang
    * Will update tomorrow, gist: learn FlowDroid

* Tuesday:
  * Watched a video on how to use Soot
  * Installing FlowDroid based on [these instructions](https://github.com/secure-software-engineering/soot-infoflow-android/wiki)

* Monday:
  * Modified Jianfeng's script to take a file as input.  Another script is needed to parse the output into JSON. Emailed Jianfeng requesting that.
  * Started reading on [FlowDroid](https://blogs.uni-paderborn.de/sse/tools/flowdroid/). I haven't used static analysis tools so it's a bit overwhelming.  I understand the purpose of it, but need to see it in action.  The related [these](http://tuprints.ulb.tu-darmstadt.de/5937/7/Thesis.pdf) has a bunch of clarifying information.  Tomorrow I'll try to apply it to an app.
  * Found tools [DroidBench](https://github.com/secure-software-engineering/DroidBench) and [DroidSafe](https://mit-pac.github.io/droidsafe-src/).  They both seem helpful, but I need to focus on FlowDroid first.

## Week of 2019-02-25
* Find "dangerous APIs."
  * [*Permissions*](https://developer.android.com/guide/topics/permissions/overview) are meant to protect user privacy. _"Android apps must request permission to access sensitive user data... Depending on the feature, the system might grant the permission automatically or might prompt the user to approve the request."_
    * Permissions granted in _manifest_
    * Permissions that _"don't pose much risk to user privacy"_ are granted automatically, otherwise the user is prompted.
    * _Dangerous__ permissions like __SEND_SMS__ require explicit permission from the user.
  * Could use [Lint](https://developer.android.com/studio/write/lint) for static Analysis.  It offers security checks and is designed for Android.
  * [List of dangerous permissions](https://stackoverflow.com/questions/36936914/list-of-android-permissions-normal-permissions-and-dangerous-permissions-in-api) from stackoverflow.  Won't be useful is they aren't in the manifest...  Must find their use in UI code.
  * Android Reading:
    * [Buttons and the functions behind them](https://developer.android.com/guide/topics/ui/controls/button)
    * [Android Permission Best Practices](https://developer.android.com/training/permissions/usage-notes)
    * [Android Static Analysis](https://developer.android.com/studio/write/lint) (in Android Studio)
    * [Android Packages](https://developer.android.com/reference/packages.html) **find the API packages!**
    * [Android Requesting App Permissions](https://developer.android.com/training/permissions/requesting#normal-dangerous) How, when where
* Try Jianfeng's script against some policy docs. Result:
  * Copied privacy policies to _ExamplePolicies/_
    * Skipped Sleep Health App since it is iPhone only
  * Need to get AllenNLP on my Mac, but pip is a mess.  Going to re-install OSx... Messed up my python installation when I started working with HomeBrew and MacPorts.  Going with virtualenv only this time.
* Android Studio:
  * Starting on Udacity [_Developing Android Apps_](https://classroom.udacity.com/courses/ud851) since it's more developer focused.
    * Created the app shell _FavoriteToys_


## Week of 2019-02-18
* Updated [Tools](https://github.com/Andreas237/AndroidPolicyAutomation/wiki/Tools): reviewed Dr. Tian's presentation again to find tools I may have missed.  Looked into [Santoku Linux](https://santoku-linux.com/about-santoku/) as an all-in-one toolbox.
* Updated [Project Log](https://github.com/Andreas237/AndroidPolicyAutomation/wiki/ProjectLog): Formatted prior work, and updated links
* Added the [Reading List](https://github.com/Andreas237/AndroidPolicyAutomation/wiki/Reading): Cited the papers, added summary information etc..
* Generally updated the content.
* Worked through Android UI tutorials.
* Phone call with Dr. Tian, Dr. Zhuang, and A. Slovacek:
  * Apps to review:
    * [Huawei Health](https://play.google.com/store/apps/details?id=com.huawei.health)
    * [Postpartum Depression ACT](https://play.google.com/store/apps/details?id=com.pactforcure.app), provided by UNC for research
    * [Samsung Health](https://www.samsung.com/us/account/privacy-policy/)
    * [Sleep Health App](https://www.sleephealth.org/sleephealthapp/), which is a research app
  * Where to look for privacy policies:
    * When an app is installed it should display a privacy policy (CA, USA now requires it)
    * Check the app provider's website
    * Google: app name + privacy policy
  * Discussion:
    * Don't need to limit ourselves to research apps (hence Huawei and Samsung)
    * Use Jianfeng's policy tool
    * Only look at non-obfuscated apps
    * Goal: find policies that are violated with the UI
    * Identifying Code to Review:
      * Look for code that will help from the paper's we read
        * open source
        * email authors
      * Look into UI resources (from papers)
    * Issues: reach out to Dr. Tian


## Week 2019-02-11
* Read up on [Google's privacy policy](https://policies.google.com/privacy). What can they, and conceivably others, collect?
  * They see everything.  Check out your [activity log](https://myactivity.google.com/myactivity)...
* Get an app.
  * Tried using [BlueStacks](https://www.bluestacks.com) for Mac, but kept getting the error "not compatible with your device"
  * [ApkExtractor](https://play.google.com/store/apps/details?id=com.ext.ui&hl=en_US) from Google Play worked.  Downloaded it to the phone, and extract the APKs for [_RT News_](https://play.google.com/store/apps/details?id=com.rt.mobile.english) and _ApkExtractor_
* Get the `.jar` and `.class` files from the apps
  * [Dex2Jar](https://github.com/pxb1988/dex2jar) did the charm.  [Apktool](https://ibotpeaches.github.io/Apktool/) works nicely as well
  * Android_Research/ExtractedJars/{FileName_Directory} with:
    `>> unzip RT_News.jar`
    `>> unzip Apk_Extractor.jar`
    * RT News has a lot of content
    * APK Extractor is simpler, seems less well documented

* Learn how apps are built
  * Google created a [Udacity course](https://classroom.udacity.com/courses/ud834) to explain the process of creating an app in Android Studio.  It describes the files in decent detail, and technically curt, however they do have a bit of meaningless conversation.

## Week of 2019-01-21
* [Android Unique IDs Best Practices](https://developer.android.com/training/articles/user-data-ids)
  * Best Practices
    * Recommend using *Instance ID* for a unique identifier of an application, rather than a device ID.
      Recommendation 2 is to create a unique *Global Unique ID* (_GUID_) at install time.
    * **Avoid Hardware IDs** such as IMEI or Android ID (SSAID)
    * **Advertising ID** should be used for user profiling
      * _Limited Ad Tracking_ flag should be respected/used to avoid collecting PII
    * **Use Instance ID or GUID whenever possible** except to detect payment fraud and for telephony.
    * **SafetyNet API** is the easiest way to determine if a device genuine without infringing on privacy.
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
  * Android Studio Workflow [here](https://developer.android.com/studio/workflow) is **_very_** helpful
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


**To Do**:
* Draft swap code based on [this paper](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-tian.pdf).





## Week of 2018-12-17
### Tools used
The tools explored so far (APKTool and baksmali) are both necessary for de-compiling Android apps, exploring their source code and dalvik details, and then recompilation.  Both are easy to use for their specific tasks, however knowledge of Android is necessary to make meaningful changes to an app.
