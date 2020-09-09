Please, take as reference for the gesture databases' the **Kinect v2 joint tracking system**:

![jointtrackingsystem](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Joints.png)

**Note:** Plase pay attention to the orientation of the human diagram. In the image used as reference to locate the location of the left and right sides of the body are human-like. However, for matter of a better illustration, the images used for examples of the gestures are mirror-oriented. Also, for the matter of development, consider the reference frame.

So far, the officially supported gesture databases are the following:

## Default Gesture Database

Defined as **KinectronicsDefaultGestureDatabase.cs** at [Kinectronics/GestureDataBases](https://github.com/JMRMEDEV/Kinectronics/tree/master/Kinectronics/GestureDataBases)

- **State:** Stable.
- **Gestures supported:** 12.
- **Uses Upper Boddy:** Yes.
- **Uses Lower Boddy:** No.
- **Uses Hand State:** Yes.

### Gesture Definition

1. **Arms45DownPosition**

**Description:** Requires both arms oriented 45 degrees downwards with closed hands. The hand tips must be between the spine-mid and spine-base. 

![Arms45DownPosition](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/Arms45DownPosition.png)

2. **Arms45UpPosition**

**Description:** Requires both arms oriented 45 degrees upwards with closed hands. The wrists must be at least at the height of the head.

![Arms45UpPosition](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/Arms45UpPosition.png)

3. **ArmsFrontPosition_L**

**Description:** Requires Left arm extended, pointing to the front. Open Hand.

![ArmsFrontPosition_L](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsFrontPosition_L.png)

4. **ArmsFrontPosition_R**

**Description:** Requires Right arm extended, pointing to the front. Open Hand.

![ArmsFrontPosition_R](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsFrontPosition_R.png)

5. **ArmsHRectanglePosition_L**

**Description:** Requires Left Arm, making a 90 degrees angle between the forearm and the arm and the height of the wrist at least at the head's height. Open Hand.

![ArmsHRectanglePosition_L](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsHRectanglePosition_L.png)

6. **ArmsHRectanglePosition_R**

**Description:** Requires Left Arm, making a 90 degrees angle between the forearm and the arm and the height of the wrist at least at the head's height. Open Hand.

![ArmsHRectanglePosition_R](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsHRectanglePosition_R.png)

7. **ArmsRectanglePosition_L**

**Description:** Combination of **ArmsHRectanglePosition_L** and **ArmsSidePosition_R**. Requires both hands closed.

![ArmsRectanglePosition_L](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsRectanglePosition_L.png)

8. **ArmsRectanglePosition_R**

**Description:** Combination of **ArmsHRectanglePosition_R** and **ArmsSidePosition_L**. Requires both hands closed.

![ArmsRectanglePosition_R](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsRectanglePosition_R.png)

9. **ArmsSidePosition_L**

**Description:** Requires Left Hand oriented to the Left Side of the user, in a straight position. Open Hand.

![ArmsSidePosition_L](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsSidePosition_L.png)

10. **ArmsSidePosition_R**

**Description:** Requires Left Hand oriented to the Right Side of the user, in a straight position. Open Hand.

![ArmsSidePosition_R](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsSidePosition_R.png)

11. **ArmsSquarePosition_L**

**Description:** Combination of **ArmsFrontPosition_L** and **ArmsSidePosition_R**. Requires both hands closed.

![ArmsSquarePosition_L](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsSquarePosition_L.png)

12. **ArmsSquarePosition_R**

**Description:** Combination of **ArmsFrontPosition_R** and **ArmsSidePosition_L**. Requires both hands closed.

![ArmsSquarePosition_R](https://github.com/JMRMEDEV/Kinectronics/blob/master/RepositoryMedia/Gesture%20Data%20Bases/DefaultGestureDataBase/ArmsSquarePosition_R.png)

