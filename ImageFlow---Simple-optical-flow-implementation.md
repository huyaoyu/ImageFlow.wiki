Welcome to the ImageFlow wiki!

# Overview #

ImageFlow is a simple program written in Python to compute the optical flow between two images. We are using it to facilitate our research. 

The images are obtained from the [Unreal Engine](https://www.unrealengine.com/en-US/blog) and the [AirSim](https://github.com/Microsoft/AirSim) package. Each image should be associated with a camera pose and a depth map. The user specifies the input information through a JSON file. The outputs will be written to folders which are arranged in a pattern similar to the filenames of the input images.

# Example usage #

The data is arranged in such a way that it consists of several different files and folders. We design it to fit our needs, so maybe it is a little bit complex.

The user needs

* A JSON file as the top-level input (File A)
* A JSON file holds the "names" of the images as a list (File B)
* A camera pose file in NumPy binary format (.npy) (File C)
* A folder contains the images (Folder A)
* A folder contains the depth information (Folder B)

## Input JSON (File A) ##
Inputs are fed into ImageFlow through a JSON file. The user could find a sample input file with the name “IFInput.json” at the root of this package. The content of IFInput.json is really straightforward and detailed definitions are as follows:

* dataDir: A string represents the folder for the data. 
* startingIdx: An integer represents the starting index in the list recorded in "File B".
* idxStep: An integer represents the moving step in the list recorded in "File B".
* idxNumberRequest: An integer represents the requested number of steps to be performed. The user could specify a un-reasonable large number to just let the program process all the images starting from "startingIdx" with a step size of "idxStep".
* poseFilename: A string represents the filename of File B.
* poseName: A string represents the variable name of the list recorded in File B. File B contains only one list. poseName is the variable name of that very list.
* poseData: A string represents the filename of File C.
* outDir: A string shows the output directory.
* imageDir: A string shows the image directory.
* depthDir: A string shows the directory which contains all the depth file.
* depthSuffix: A string represents a suffix in the filenames of the depth files. We were generating these depth files and naming them after each image. So there is a uniform suffix for each depth file.
* depthExt: A string represents the extension part of the filename of a depth file, including the period in front of the extension.
* camera: A dictionary like parameter which contains the focal length and the image size. All the values are in pixel units.
* imageMagnitudeFactor: A floating point number represents the magnification factor for the output optical flow image. Sometimes the camera poses are so similar to each other that the optical flow image looks very dark. We just use this parameter to boost up the brightness of the optical flow image. All the raw result data written to the file system is _NOT_ scaled. When the user is using the --mf command from the command line, this imageMagnitudeFactor gets overwritten.
* iamgeWaitTimeMS: An integer specifies the amount of time that the program waits while it is showing the resultant optical flow image on the screen. The unit is millisecond.
* distanceRange: An integer represents a threshold distance from the camera. This value is used when the user wants ImageFlow to generate 3D point clouds for detailed inspection. The point clouds will be generated in the PLY format, which could be imported by software like the MeshLab. Point clouds are only generated if the user specifies --debug on the command line.

