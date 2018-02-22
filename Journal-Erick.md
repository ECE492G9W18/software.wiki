## Feb 20
- Achieved internet connectivity on DE1-SoC (non protected EAP networks) using bridge router
- Created Project Task Dependencies Diagram
- Met with Yiding to discuss OpenCL, OpenCV, Caffe, and next steps
- To Do: Image rocketboard project (https://rocketboards.org/foswiki/Projects/OpenCLUsbCameraOnDE1SOC) to DE1-SoC and test with webcam
- Download/install/build supplementary execution software (OpenCV/Caffe/Python/Tensor flow)

## Feb 21
- New linux build on board, cannot access usb camera or ethernet
- reverted to old build, captured video for software testing
  - video sampling at ~5 frames/sec (webcam), capture only 1 frame
  - this build has excessive CPU usage (75%+ idle), runs slowly
- will purchase another MicroSD and write new linux build for parallel development
  - new build runs much faster and has python, but requires more work for internet/video
