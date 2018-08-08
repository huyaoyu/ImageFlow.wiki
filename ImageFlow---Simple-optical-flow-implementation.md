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

* __dataDir__: A string represents the folder for the data. 
* __startingIdx__: An integer represents the starting index in the list recorded in "File B".
* __idxStep__: An integer represents the moving step in the list recorded in "File B".
* __idxNumberRequest__: An integer represents the requested number of steps to be performed. The user could specify a un-reasonable large number to just let the program process all the images starting from "startingIdx" with a step size of "idxStep".
* __poseFilename__: A string represents the filename of File B.
* __poseName__: A string represents the variable name of the list recorded in File B. File B contains only one list. poseName is the variable name of that very list.
* __poseData__: A string represents the filename of File C.
* __outDir__: A string shows the output directory.
* __imageDir__: A string shows the image directory, Folder A.
* __depthDir__: A string shows the directory which contains all the depth files, Folder B.
* __depthSuffix__: A string represents a suffix in the filenames of the depth files. We were generating these depth files and naming them after each image. So there is a uniform suffix for each depth file.
* __depthExt__: A string represents the extension part of the filename of a depth file, including the period in front of the extension.
* __camera__: A dictionary like parameter which contains the focal length and the image size. All the values are in pixel units.
* __imageMagnitudeFactor__: A floating point number represents the magnification factor for the output optical flow image. Sometimes the camera poses are so similar to each other that the optical flow image looks very dark. We just use this parameter to boost up the brightness of the optical flow image. All the raw result data written to the file system is __NOT__ scaled. When the user is using the --mf command from the command line, this imageMagnitudeFactor gets overwritten.
* __iamgeWaitTimeMS__: An integer specifies the amount of time that the program waits while it is showing the resultant optical flow image on the screen. The unit is millisecond.
* __distanceRange__: An integer represents a threshold distance from the camera. This value is used when the user wants ImageFlow to generate 3D point clouds for detailed inspection. The point clouds will be generated in the PLY format, which could be imported by software like the MeshLab. Point clouds are only generated if the user specifies --debug on the command line.
* __flagDegree__: True or False. The pixel movement will be computed as moving direction and magnitude. For the direction, the user could choose use degree as the unit for the saved result and the optical flow image. Or the user could choose radian as the unit. Specify True for degree unit.

## name file (File B) ##

The user needs a JSON file which holds the "names" of the images as a list. This JSON file contains only one parameter. The identifier of this parameter is specified by "__poseName__" in File A. The value of the parameter must be a list of strings. These strings are the actuall names for the input images. A sample File B could be find in the sample folder.

## Folders ##

All the forlders specified in File A except "__dataDir__" are relative paths. They are relative to "__dataDir__".

## Command line arguments ##

The user could invoke ImageFlow.py and specify some command line arguments at the mean time. There are three command lien arguments.

* __--input \<input_filename\>__: The filename of File A, with its full path or relative path. If this argument is not specified in the command line, a default input file with a filename of "IFInput.json" will be used.
* __--mf \<magnitude_factor\>__: The magnification factor at runtime the user specified to overwrite "__imageMagnitudeFactor__" in File A.
* __--debug__: Use this argument to make ImageFlow to output all debugging data into "__outDir__" with the 3D point clouds included.

