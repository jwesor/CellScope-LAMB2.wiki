# Image Capture
Image capture is done with `IPImageCapture`.

To use as an action, create an `ImgCaptureAction`. This requires a `CameraSession` and an `ImageFileWriter`. Whenever the `ImgCaptureAction` is executed, it will grab the next camera frame and save it as an image file.

The save method is determined by the `ImageFileWriter` used. Currently, two options exist: `PhotoAlbum` and `ImageDocumentSeriesWriter`.

### PhotoAlbum
`PhotoAlbum` will save the image to the iOS photo gallery.

    let album = PhotoAlbum(name: "album_name")
    let captureImgAction = ImgCaptureAction(camera: camera, writer: album)

### ImageDocumentSeriesWriter
`ImageDocumentSeriesWriter` saves the image into the app's documents directory, which can be accessed through iTunes.

    let dir = DocumentDirectory("folder_name")
    let docwriter = ImageDocumentSeriesWriter(name: "img_name", directory: dir)
    let captureImgAction = ImgCaptureAction(camera: camera, writer: docwriter)

This method will save images in the folder specified by the `DocumentDirectory`. The images will be named "img_name_0.png", "img_name_1.png", "img_name_2.png", and so on.