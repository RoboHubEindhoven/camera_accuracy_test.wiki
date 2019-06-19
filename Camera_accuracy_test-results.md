# Camera_accuracy_test results

To measure the accuracy of our vision system we did an test with the UR3. The UR3 moved in a crossed pattern above an object and scanned at 40 stopping points within the cross pattern. The scanning is done using the **_post_processing_test_measuring_precision.py_** and the **_post_processing_v2_measuring_precision.py_** script in the camera_accuracy_test package. The image below shows how our test looked like:

![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/accuracy_test.png)

How the package works will be shown **_camera_accuracy_package_**. 

The **_ post_processing_v2_measuring_precision.py_** publishes a tf every time it scanned. All the tf's will be saved in a file. For our accuracy test we compare all the x and y values of all the taken tf's.

To determine our accuracy, we plodded our tf's x and y values. 

![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/big_nut_accuracy.png)

As you can see, the accuracy in x and y direction is differently. To determine the accuracy value we calculate a standard diviation in both directions. Standard deviation is a measure of how spread the data is, meaning the amount of variation of a set of data around the mean. Standard deviation is expressed with the symbol σ. To visualize the sigma we show an example plot below:

 ![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/deviation.png)

As we can see 68.2 percent deviation is represented as σ. For a deviation of 95.4 percent we are going to find 2σ. This is meaning that 95 percent of the measurements are between the +/- outcome value around the mean. This value will be given for the x and y accuracy of the system. You can find more information about deviations [here](https://en.wikipedia.org/wiki/Standard_deviation).

## Results

For the results will be shown for every used RoboCup object as an 2d plot of the scanned center points and give the calculate second deviation. 

### Axis
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/axis_accuracy.png)

2σ deviation x = 14.04 mm

2σ deviation y = 40.93 mm

### Bearing
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/bearing_accuracy.png)

2σ deviation x = 0.89 mm

2σ deviation y = 1.38 mm

### Bearing box
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/bearing_box_accuracy.png)

2σ deviation x = 9.79 mm

2σ deviation y = 8.95 mm

### Big aluminum profile
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/big_alu_profile_accuracy.png)

2σ deviation x = 21.78 mm

2σ deviation y = 6.15 mm

### Big black profile
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/big_black_accuracy.png)

2σ deviation x = 0.86 mm

2σ deviation y = 0.86 mm

### Big nut
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/big_nut_accuracy.png)

2σ deviation x = 0.83 mm

2σ deviation y = 0.71 mm

### Bolt
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/bolt_accuracy.png)

2σ deviation x = 2.52 mm

2σ deviation y = 2.05 mm

### Distance tube
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/distance_tube_accuracy.png)

2σ deviation x = 1.30 mm

2σ deviation y = 3.98 mm

### Motor
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/motor_accuracy.png)

2σ deviation x = 1.92 mm

2σ deviation y = 3.29 mm

### R20
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/R20_accuracy.png)

2σ deviation x = 0.87 mm

2σ deviation y = 1.44 mm

### Small aluminum profile
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/small_alu_profile_accuracy.png)

2σ deviation x = 8.45 mm

2σ deviation y = 1.42 mm

### Small nut
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/small_nut_accuracy.png)

2σ deviation x = 0.98 mm

2σ deviation y = 1.31 mm

## Conclusion
As we can see there is a difference between the accuracy of objects. Black colored objects and the nuts have a really nice result! The nuts have, the same as the black objects, a dark absorbing colored surface. Due to this it wont reflect much light, and the contours are really nice visible for the vision system. A picture of a black object an a nut is shown below:
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/objects2.jpeg)

On the other hand, the aluminum profiles and the shiny objects resulted in less accuracy. We will explain them separately. To visualize it for you we added the picture below:
![](https://github.com/RoboHubEindhoven/suii/blob/master/suii_vision/scripts/images/objects.jpeg)

For the aluminum profile, the combination of the shape and the color made it difficult for the 2D vision solution. The light that shone on top of the profile, creating a shadow within the profile, causing a black surface between the profile. This causes the vision solution to see it as two seperate objects. 

The shiney objects, like the axis, makes it hard to get the right filter values. As you can see it has a lot of darker and brighter areas. Due to this problem the vision solution gives not one stable outcome and determines the center points all over the axis in the length direction.

For our purpose this system is accurate enough! It can pick all the objects for the manipulation test. For the precision pick and place test we need to fit objects through a hole. All the required objects for this test are black, except for the profiles. These can be the gray aluminum. Because the inaccuracy is mainly in the x axis, it will be solved through picking. Our gripper will push the profile in the middle of the gripper again, causing it to be placed very well on the robots back!

To improve the system we need to go for a 3D vision solution. This will be created next year! In these point cloud solutions we are not as light depended as we are know and won't counter the problems we currently have.