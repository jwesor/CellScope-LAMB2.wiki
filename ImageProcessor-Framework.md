# ImageProcessor Framework

An `ImageProcessor` represents an abstract, modular unit that can be attached to a `CameraSession`, which will allow it to run operations on the video frames coming from the camera. The default implementation of `ImageProcessor` does nothing and should be extended.

#### Usage
`processImage()` and `updateDisplayOverlay()` are called by the `CameraSession` and receive a `cv::Mat` that is the current frame from the camera. A class that inherits from `ImageProcessor` should implement these methods. `processImage()` is intended for image processing operations, and `updateDisplayOverlay()` for drawing visual elements in the frame.

Any changes to the camera frame that an `ImageProcessor` makes in `processImage()` or `updateDisplayOverlay()` will be passed on to the `ImageProcessor`s that follow it.

The `enabled` property can be set to false to make disable the `ImageProcessor` without removing it from the `CameraSession`. A disabled `ImageProcessor` will not be called by the `CameraSession` until `enabled` is set back to true.

#### Region of Interest
If the `roi` property is set to true, `processImage()` and `updateDisplayOverlay()` will receive a subset of the full camera frame. The location and dimensions of the subset can be set by the properties `roiX`, `roiY`, `roiWidth`, `roiHeight`.