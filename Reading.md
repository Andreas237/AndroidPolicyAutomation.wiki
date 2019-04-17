**[Beginners Guide to Reverse Engineering Android Apps](https://www.rsaconference.com/writable/presentations/file_upload/stu-w02b-beginners-guide-to-reverse-engineering-android-apps.pdf) (2013)** Start to finish (simplified) presentation on reversing Android apps.  Introduction to [Santoku Linux](https://santoku-linux.com/about-santoku/) which is a pre-built distro with all the tools needed for Android reversing.

**[Finding Unknown Malice in 10 Seconds](https://www.usenix.org/system/files/conference/usenixsecurity15/sec15-paper-chen-kai.pdf):  Mass Vetting for New Threats at  the Google-Play Scale (2015)**  Technique to quickly scan apps and determine if they are repackaged versions of other apps. Ad libraries are whitelisted, allowing processing to focus on other libraries.  An extension of ViewDroid.

**[FlowDroid: Precise Context, Flow, Field, Object-sensitiveand Lifecycle-aware Taint Analysis for Android Apps](https://www.bodden.de/pubs/far+14flowdroid.pdf)**:

**[Google's Privacy Policy](https://policies.google.com/privacy)**: Good information on what can be collected.

**[GroddDroid: a Gorilla for Triggering Malicious Behaviors](https://hal.inria.fr/hal-01201743/document)**: Dynamic analysis with a GUI tool to simulate user input tricking malware that only
loads if not in a sandbox. 

**[Mobile and IoT Security](https://docs.google.com/presentation/d/1XiMCVVrzsVfNnWDQdvEGWo7dOgiYekIvid5DE7OGpXs/edit#slide=id.g150544670c_2_31)** Introduction malware, static and dynamic analysis tools, by Dr. Tian.

**[SmartDroid](http://faculty.cs.tamu.edu/guofei/paper/SmartDroid-SPSM12.pdf): an Automatic System for Revealing UI-basedTrigger Conditions in Android Applications (2012)**  Starting point to understand how systems use the UI to detect malice.

**[ViewDroid](http://www.cse.psu.edu/~sxz16/papers/viewdroid.pdf): Towards Obfuscation-Resilient MobileApplication Repackaging Detection (2014)** Technique to scan many apps, determining if they are repackaged, and finally determine if they are repackaged with ad libraries or malware.  An extension of SmartDroid.  Code can be found on Heqing Hunag's [page](https://sites.google.com/site/heqingpsu/).
