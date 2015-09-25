Welcome to the LineFollowerCrappie wiki!

The line follower is based on the idea of HSV-color - using openCV 2.4.11 - segmentation and extraction of edges for detection of a yellowish (or any colour) yarn on a black background, typically an office floor. The camera used at present is a raspberry pi 2 standard camera, which unfortunately has a large delay that makes real-time applications difficult. 

The platform is an RP5 CH02 Arexx robot with treads, currently controlled with an Arduino board using software from a different project (called serial.h in the current repo). 

Motor commands and given such that robot attempts to keep the edge in the middle of the image, using a simple PID controller. Other control strategies could be possible, but only if the camera delay problem can be fixed. Due to the delays in the camera, the tracking is most often lost when the path is curved. For this reason a hierarchical state machine has been imple mented that attempts to regain tracking using turn-and-search strategy. The top-level state machine is currently switching between manual and automatic control, preparing for a manual game control hand-over. The state machine can be extended to handle more complex behaviours like roaming and other tasks. 
