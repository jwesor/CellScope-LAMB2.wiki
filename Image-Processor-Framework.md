# Image Processor Framework

An `ImageProcessor` represents an abstract, modular unit that can be attached to a `CameraSession`, which will allow it to run operations on the video frames coming from the camera. The default implementation of `ImageProcessor` does nothing and should be extended.

#### Usage
An `ImageProcessor` can be added to a `CameraSession` with `addImageProcessor()` or `addAsyncImageProcessor()`.
On every camera frame, the `CameraSession` will call `processImage()` and `updateDisplayOverlay()` for each attached `ImageProcessor` and pass in a `cv::Mat` that is the current camera frame. A class that inherits from `ImageProcessor` should implement these methods. `processImage()` is intended for image processing operations, and `updateDisplayOverlay()` for drawing visual elements in the frame.

Any changes to the camera frame that an `ImageProcessor` makes in `processImage()` or `updateDisplayOverlay()` will be passed on to the `ImageProcessor`s that follow it.

The `enabled` property can be set to false to make disable the `ImageProcessor` without removing it from the `CameraSession`. A disabled `ImageProcessor` will not be called by the `CameraSession` until `enabled` is set back to true.

#### Region of Interest
If the `roi` property is set to true, `processImage()` and `updateDisplayOverlay()` will receive a subset of the full camera frame. The location and dimensions of the subset can be set by the properties `roiX`, `roiY`, `roiWidth`, `roiHeight`.

### AsyncImageProcessor
Computation-heavy image processing operations, when done on the camera thread, will cause the framerate to drop. `AsyncImageProcessor` runs `processImage()` asynchronously. Instead of processing every single frame, it will only grab a frame from the camera whenever it finishes processing an older frame. (`updateDisplayOverlay()`, which is intended for fast UI updates, is asynchronous.) Unlike a regular `ImageProcessor`, `AsyncImageProcessor` is isolated; the operations done on the image will not be passed to other processors.

### ImageMultiProcessor and AsyncImageMultiProcessor
Both `ImageMultiProcessor` and `AsyncImageMultiProcessor` will run a sequence of other `ImageProcessor`s in sequence as a single one, which are added with `addImageProcessor()`. `AsyncImageMultiProcessor` is isolated, and `ImageMultiProcessor` is isolated only if the `isolated` property is set to true.

We can make a regular `ImageProcessor` run asynchronously by wrapping it in an `AsyncImageMultiProcessor`. Consequently, the only class we should have to extend is `ImageProcessor`.