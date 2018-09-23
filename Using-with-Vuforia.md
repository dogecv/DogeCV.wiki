(WIP Documentation)

**USING EXISITING VUFOIRA OPMODE**
* Replace `VuforiaLocalizer` with `Dogeforia`
* Create a DogeCV Like normal, but feed in the parameters `0,false` at the end of `init()`, as such: 
```java
detector.init(hardwareMap.appContext,CameraViewDisplay.getInstance(), 0, true); // This disables the built in camera and view
```
* Set up the detector as normal
* Add in these commands at the very end of init:
```java
vuforia.setDogeCVDetector(detector);
vuforia.enableDogeCV();
vuforia.showDebug();
vuforia.start();
```
* Make sure to call `vuforia.stop();` at the end of the opmode or on `stop`