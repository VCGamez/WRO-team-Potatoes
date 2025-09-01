# WRO-team-Potatoes
This is a documentation and description of our team's autonomous car


Autonomous Line Following and Obstacle Avoidance Car
This project implements an autonomous car that uses an Intel RealSense camera and Raspberry Pi GPIO-controlled motors and servo to follow a colored line and avoid obstacles. The car detects colored lines and obstacles, decides on steering angles, and controls the servo motor accordingly. The system also provides real-time camera feedback with visual overlays.

Table of Contents
-Overview
-Hardware Components
-Software Components
-How It Works
-Camera Views
-Setup and Usage
-Future Improvements
-License

Overview
This autonomous car project uses computer vision to follow a blue line on the ground and detect red and green obstacles. Based on the detected colors and distances, it adjusts the steering servo angle to navigate the track and avoid obstacles. The car can move forward, backward, or stop, but the current version can also run in a simulation mode where it only displays camera footage and intended actions without moving.


Hardware Components
Component: Description (format)
-Raspberry Pi: Main controller running the Python code and controlling GPIO pins for motors and servo.
-Intel RealSense Camera: Provides RGB and depth streams for color detection and distance measurement.
-DC Motors: Drive the car forward and backward, controlled via GPIO pins using PWM for speed control.
-Servo Motor: Controls the steering angle of the car's front wheels.
-Motor Driver (e.g., L298N): Interfaces Raspberry Pi GPIO pins to the motors, allowing direction and speed control.
-Power Supply: Powers the Raspberry Pi, motors, and servo.


Software Components
Module/Library: Purpose (format)
-pyrealsense2: Interface with Intel RealSense camera streams (color and depth).
-OpenCV (cv2): Image processing, color detection, contour finding, edge detection, and display.
-numpy: Numerical operations on image arrays.
-gpiozero: Simplified GPIO control for Raspberry Pi pins (motors and servo).
-time: Timing and delays.


How It Works
Camera Input: The RealSense camera streams color and depth images at 640x480 resolution.

Color Detection: The system converts the color image to HSV color space.
It detects blue color for line following, red and green colors for obstacle detection.

Line Following: The blue mask is split into left and right halves in the top half of the image.
The car steers left or right based on where the blue line is detected.

Obstacle Detection: Red and green masks are analyzed for contours.
The depth image is used to estimate the distance to the largest detected obstacle.
If an obstacle is close, the car adjusts the servo angle to avoid it (hard right for red, hard left for green).
Servo Control: The servo angle is set between 0° (hard right) and 180° (hard left) based on line and obstacle detection.

Motor Control: The car moves forward, backward, or stops based on obstacle proximity.
(In simulation mode, motor commands are replaced by printed status messages.)

Visual Feedback: The main camera feed shows the current view with overlays and status messages.
Additional windows show red and green color masks and edge detection outlines.


Camera Views
Main Camera Feed: Shows the real-time RGB image with overlays including edges and bounding boxes around detected obstacles. Displays a status message indicating the car's intended action.

Red Color Detection: Binary mask highlighting red areas detected in the frame.

Green Color Detection: Binary mask highlighting green areas detected in the frame.

Edge Detection: Shows edges detected in the scene outlined in orange.


Setup and Usage

Prerequisites
-Raspberry Pi with GPIO pins and Python 3 installed.
-Intel RealSense camera connected and configured.
-Motor driver and motors connected to GPIO pins as per wiring.
-Servo motor connected to PWM GPIO pin.
-Required Python libraries installed: "pip install pyrealsense2 numpy opencv-python gpiozero"

Running the Code
-Full Control Mode (with motors):
Run the original script to control motors and servo based on camera input.

-Simulation Mode (no movement):
Run the modified script to display camera footage and print intended actions without moving the car.

Controls
Press 'q' to quit the program and safely release resources.


Future Improvements
-Implement PID control for smoother steering.
-Add more robust obstacle classification and avoidance strategies.
-Improve line detection under varying lighting conditions.
-Add logging and data visualization for debugging.


License
none


Acknowledgments
-Intel RealSense SDK and community.
-gpiozero library for easy GPIO control.
-OpenCV for powerful image processing tools.
(these things are so important to us)







