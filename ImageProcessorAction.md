`ImageProcessorAction` executes the operations provided by an `ImageProcessor` asynchronously. 

Here is the sample usage:
    let grayscaleImgProc= IPGrayscale()
    let edgeDetectImgProc = IPEdgeDetect()
    let action = ImageProcessorAction([grayscaleImgProc, edgeDetectImgProc], standby: 1, camera: camera)
    queue.addAction(action)

Creating an `ImageProcessorAction` in this manner will automatically wrap `grayScaleImgProc` and `edgedetectImgProc` in an `AsyncImageMultiProcessor`. On execution, it will automatically be added to the `CameraSession` given by `camera`, wait for `standby` frames, then asychronously run the grayscale and edge detection operations. When they are complete, the image processor will be disabled and removed from the `CameraSession` before the action finishes.

The underlying `AsyngImageProcessor` can be accessed with the `proc` field. If we wish the `ImageProcessorAction` to handle more than one frame before finishing, we can set `proc.framesToProcess` to the desired number of frames.

See the [Image Processor Framework](https://github.com/jwesor/CellScope-LAMB2/wiki/Image-Processor-Framework) for more detailed information on using `ImageProcessor`.