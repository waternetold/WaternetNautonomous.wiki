Product currently in use: https://www.sparkfun.com/products/retired/10736

Follow this guide from "Setting up the software"
https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/tutorial 

In Arduino/Razor_AHRS/Razor_AHRS.ino uncomment the following line, this is the hardware version that we are using:
`#define HW__VERSION_CODE 10736`

**Accelerator**
My Accelerator calibration results were (these are 5 independent measurements):
accel x,y,z (min/max) = -266.00/274.00  -258.00/266.00  -298.00/265.00 

accel x,y,z (min/max) = -265.00/279.00  -270.00/270.00  -295.00/248.00

accel x,y,z (min/max) = -267.00/270.00  -259.00/277.00  -294.00/237.00

accel x,y,z (min/max) = -264.00/280.00  -258.00/266.00  -296.00/258.00

accel x,y,z (min/max) = -282.00/271.00  -256.00/268.00  -303.00/253.00


**avg: x,y,z (min/max) = -267.00/275.00  -260.00/269.00  -297.00/252.00 **

**Magnetometer**
The extended magnetometer calibration was used using processing to calibrate the magnetometer in the office of Waternet.
Maybe needs to be redone in the vicinity of the Nautonomous, maybe the aluminum can distort the signal?
After about 2 minutes the screen says, max samples reached. And the result was:

**#define CALIBRATION__MAGN_USE_EXTENDED true**
**const float magn_ellipsoid_center[3] = {-283.813, 141.321, 688.046};**
**const float magn_ellipsoid_transform[3][3] = {{0.833180, 0.0225213, -0.0279958}, {0.0225213, 0.863878, 0.0235058}, {-0.0279958, 0.0235058, 0.992378}};**

**Gyroscope**
My results were as follows (these are 5 independent measurements):
gyro x,y,z (current/average) = 7.00/9.45  -13.00/-13.15  -2.00/-1.67  

gyro x,y,z (current/average) = 8.00/9.20  -14.00/-13.29  -2.00/-1.57  

gyro x,y,z (current/average) = 9.00/9.11  -13.00/-13.28  -2.00/-1.53  

gyro x,y,z (current/average) = 8.00/9.17  -12.00/-13.34  -1.00/-1.69  

gyro x,y,z (current/average) = 12.00/9.14  -13.00/-13.27  -2.00/-1.64 


**avg: x,y,z  = 9.21    -13.27    -1.62**

Important: Clone the software for the razor for arduino here (https://github.com/KristofRobot/razor_imu_9dof) instead of the github above, fill in the calibration values and upload the code, this repo has a different output method that is only allowed by the ROS module.

So the sensor calibration part looks like:
`// SENSOR CALIBRATION`
`/*****************************************************************/`
`// How to calibrate? Read the tutorial at http://dev.qu.tu-berlin.de/projects/sf-razor-9dof-ahrs`
`// Put MIN/MAX and OFFSET readings for your board here!`
`// Accelerometer`
`// "accel x,y,z (min/max) = X_MIN/X_MAX  Y_MIN/Y_MAX  Z_MIN/Z_MAX"`
`float ACCEL_X_MIN = -267;`
`float ACCEL_X_MAX = 275;`
`float ACCEL_Y_MIN = -260;`
`float ACCEL_Y_MAX = 269;`
`float ACCEL_Z_MIN = -297;`
`float ACCEL_Z_MAX = 252;`

`// Magnetometer (standard calibration mode)`
`// "magn x,y,z (min/max) = X_MIN/X_MAX  Y_MIN/Y_MAX  Z_MIN/Z_MAX"`
`float MAGN_X_MIN = -600;`
`float MAGN_X_MAX = 600;`
`float MAGN_Y_MIN = -600;`
`float MAGN_Y_MAX = 600;`
`float MAGN_Z_MIN = -600;`
`float MAGN_Z_MAX = 600;`

`// Magnetometer (extended calibration mode)`
`// Set to true to use extended magnetometer calibration (compensates hard & soft iron errors)`
`boolean CALIBRATION__MAGN_USE_EXTENDED = true;`
`float magn_ellipsoid_center[3] = {-283.813, 141.321, 688.046}; `
`float magn_ellipsoid_transform[3][3] = {{0.833180, 0.0225213, -0.0279958}, {0.0225213, 0.863878, 0.0235058}, {-0.0279958, 0.0235058, 0.992378}};`

`// Gyroscope`
`// "gyro x,y,z (current/average) = .../OFFSET_X  .../OFFSET_Y  .../OFFSET_Z`
`float GYRO_AVERAGE_OFFSET_X = 9.21;`
`float GYRO_AVERAGE_OFFSET_Y = -13.27;`
`float GYRO_AVERAGE_OFFSET_Z = -1.62;`

