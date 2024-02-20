# Camera access
We'll show you how to connect to the cameras and how to retrieve their images for further processing.

## The cameras

We're using two types of cameras during this project:

|AXIS TPZ|D-Link|
|--------|-------|
|<img src="https://github.com/PXLAIRobotics/researchproject-2324/blob/main/images/axis-m5525-e.webp" alt="drawing" width="200"/>|<img src="https://github.com/PXLAIRobotics/researchproject-2324/blob/main/images/dlink-dcs-4602ev.png" alt="drawing" width="200"/>
|PTZ IP camera|Fixed IP camera|
|High resolution|Medium resolution|
|High framerate|Medium framerate|

## Prerequisites
* The device that wants to retrieve the camera images (laptop) must be connected to the same network as the camera

`SSID: PXL AI Hub`

## Retrieving images
To get the frames of the camera, it is advised to use the `requests` library. It enables us to retrieve all bytes in the camera stream and combine it to images. Afterwards, it's simple to decode the byte information into a jpg image with built-in OpenCV functions.

Access to the cameras is password protected, so we need to get past an authentication step. The authentication method is slightly different for the two camera types that are being used.

Sample code for both cameras can be found below. This sample code implements a simple example that shows the camera images in an OpenCV window. Once it is retrieved the image can also be used for computer vision operations.

[AXIS camera (sample code)](https://github.com/PXLAIRobotics/researchproject-2324/blob/main/camera_samples/axis_cam.py)

[D-Link camera (sample code)](https://github.com/PXLAIRobotics/researchproject-2324/blob/main/camera_samples/dlink_cam.py)

## D-Link cameras

As multiple D-Link cameras are set up, every camera will have its own IP and password. Information about all available cameras will be provided soon.

