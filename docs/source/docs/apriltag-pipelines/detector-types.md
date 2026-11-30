# AprilTag Detectors

The AprilTag pipeline offers NAPA, AprilTag, and ArUco in its Algorithm selector. Each one has its advantages / disadvantages, which are detailed below.

:::{note}
Note that all three detectors find AprilTag markers. Switching algorithms preserves the pipeline settings.
:::

## AprilTag

The AprilTag detector is based on the [AprilTag](https://april.eecs.umich.edu/software/apriltag.html) library from the University of Michigan and we recommend it for most use cases. It is (to our understanding) most accurate detector, but is also ~2x slower than ArUco. This was the detector used by teams in the 2023 season and is well tested.

## ArUco

The ArUco detector is based on the [ArUco](https://docs.opencv.org/4.8.0/d9/d6a/group__aruco.html) library implementation from OpenCV. It is ~2x higher fps and ~2x lower latency than the AprilTag detector, but is less accurate. We recommend this detector for teams that need to run at a higher framerate or have a lower powered device. This detector was new for the 2024 season.

## NAPA

NAPA is the default detector in this fork. Min Tag Size controls the smallest tag side, in pixels, it searches for; lower values take longer. NAPA uses the camera calibration to fit tag edges through the lens model. If its native library fails to load, the pipeline uses AprilTag and shows an alert. The separate NAPA JNI artifact must be available to the build.
