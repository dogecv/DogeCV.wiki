**STATUS:** COMPETITION READY
**LAST UPDATED:** 02/12/2019 DogeCV 2019.1

# How To
This is a tutorial for how to use a webcam with any detector in DogeCV. As this system's backend relies on Vuforia's webcam integration, you'll need to have a Vuforia key available.

_If you have not done so already, you'll need to add the webcam to `hardwareMap`. Doing so is no different than any motor or servo, simply make sure to write down whatever you name it._

To access the camera, DogeCV needs a `WebcamName` from the `hardwareMap`. Use the line below to obtain it, replacing the name with whatever you called your camera in the config:

```java
WebcamName webcamName = hardwareMap.get(WebcamName.class, "--YOUR NAME--");
```
You will also need to feed DogeCV a Vuforia license key, _before_ calling `detector.init()`. If you don't already have one, [this video](https://www.youtube.com/watch?v=X0ddVTQy4gQ&feature=youtu.be) explains how to get one. Then, simply add the following to your code:

```java
detector.VUFORIA_KEY = "--INSERT YOUR KEY HERE. THEY'RE FREE FOR FTC STUDENTS--";
```

Finally, in the method parameters for `detector.init()`, you'll need to give DogeCV the `WebcamName` object. (The boolean is for detecting VuMarks. See that wiki page for more info).

```java
detector.init(hardwareMap.appContext,CameraViewDisplay.getInstance(), DogeCV.CameraMode.WEBCAM, false, webcamName);
```

And that's it!

### Todo
- More stability testing
- Work on scaling a little more

### Known Issues
 - None yet. Please report them if you find any!
### Credits
 - Levi

# Details
The way the webcam integration is currently set up, it takes the Vuforia webcam feed, skips Vuforia's normal image processing, and feeds that image straight to DogeCV. To see more, take a look at the `OpenCVPipeline` constructor method, and the `Dogeforia` class.

# Changelogs
- **2019.1**
  - Major re-work of Webcam integration
- **2018.2**
  - Initial implementation of Dogeforia