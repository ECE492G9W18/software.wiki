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

## Feb 22
- Both builds of linux mounted on MicroSD cards, replacing the LXDE opencl image file with a standard LXDE from manufacturer website (same source as UBUNTU image file)
  - UBUNTU image loaded on 16 GB MicroSD
  - LXDE image loaded on 32 GB MicroSD
- Current plan going forward is to load all necessary components on both systems and test which will be faster/more effective
  - no added cost of using both, a few extra man hours required, but once the process is learned it should be simple to replicate on the other OS version
- UBUNTU desktop running with much lower CPU usage than yesterday (<10% when desktop idle, not sure why)
- Software is running with correct identification on 2 frames/second (doesn't identify on every frame, but does eventually)
  - getting 5+ fps on UBUNTU (jumps CPU usage to 65-80%)
  - VM testing of camera capture and software processing on UBUNTU with Dual-core system shows CPU core usage of 110%
- LXDE runs more smoothly and slightly faster, but has no video capture application
  - It does have internet connection functionality (I think, can't test with the school wifi due to router constraints, but the applications are there) so downloading needed programs/components should be possible
- since most of our hardware component is being replaced by linux applications, we're looking into accessing the board GPIO pins to control servo motors (hardware frame provided by robomaster student club)

## Mar 1
- writing progress report

## Mar 2 
- progress report continued
- Motor requires output from HPS GPIO, not FPGA GPIO. Must find correct pins
- OpenCV space requirements are high (5.9Gb) to high for LXDE

## Mar 4
- progress report
- finding voltage characteristics for interfaces