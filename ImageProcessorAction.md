`ImageProcessorAction` executes the operations provided by an `ImageProcessor` asynchronously. 

Here is the sample usage:

    let grayscaleImgProc= IPGrayscale() // ImageProcessor that converts image to grayscale
    let edgeDetectImgProc = IPEdgeDetect() // ImageProcessor that runs edge detection
    let action = ImageProcessorAction([grayscaleImgProc, edgeDetectImgProc], standby: 1, camera: cameraSession)
    queue.addAction(action)

Creating an `ImageProcessorAction` in this manner will automatically wrap `grayScaleImgProc` and `edgedetectImgProc` in an `AsyncImageMultiProcessor`. The action will also handle attaching and detaching from the camera, so manually calling `camera.addImageProcessor()` is not necessary.

On execution, the action will automatically be added to the `CameraSession`, wait for `standby` frames, then asychronously run the grayscale and edge detection operations. When they are complete, the image processor will be disabled and removed from the `CameraSession` before the action finishes.

The underlying `AsyngImageProcessor` can be accessed with the `proc` field. If we wish the `ImageProcessorAction` to handle more than one frame before finishing, we can set `proc.framesToProcess` to the desired number of frames.

See the [Image Processor Framework](https://github.com/jwesor/CellScope-LAMB2/wiki/Image-Processor-Framework) for more detailed information on using `ImageProcessor`.