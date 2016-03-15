## Identifying Distracted Driving Using Sensors

###  About
A native iPhone application that quantifies distracted driving. The application uses sensors to detect driver attention, phone motion, cabin noise, speeding events, and phone position within a vehicle.

### Layout
Tabbed application (Dashboard, History, Rewards, More)

### Sensors
* Attention uses OpenCV running on Raspberry Pi to detect facial features. Determines if the driver is looking at the road ahead or not.
* Motion uses iPhone gyroscope to detect when the phone orientation is changing. This could signal that the driver is using the mobile device.
* Noise uses iPhone microphone to detect cabin noise that might distract the driver. 
* Speed uses Allstate framework and considers speeds over 80mph to be a distraction.
* Beacon uses Bluetooth Beacon to determine where in the car the user is sitting. The goal is to filter trips that are taken when the user is a passenger.

### Data Storage
* Data is stored in a local SQLite database
* A summary of each trip is available to the user (date, duration, average speed, distraction score). The distraction score is equal to the non-distracted time / total time. Points are awarded for each trip based on the amount of non-distracted driving. Badges are awarded for Attention, Motion, Noise, and Speed. There are also badges for perfect or almost perfect drives.