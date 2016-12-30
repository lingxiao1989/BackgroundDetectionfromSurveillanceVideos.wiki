##CSE 571 project: Background Detection from Surveillance Videos
Team members: Xiao Ling, Yongning Wu

## Project description

In the Step 1, we are trying to build a robust robot that could recognize the background (related unmoved scene) of a video. In this step We are assuming the camera to be static. There are many possible method to achieve this goal, by far we are trying to make a pixel-by-pixel classifier to calculate the possibility of each pixel for being a background. 

[Link to the example video on Github](https://github.com/lingxiao1989/BackgroundDetectionfromSurveillanceVideos/tree/master/VideoData)

[Link to the example video on YouTube](https://www.youtube.com/watch?v=UqDOl9iBtZQ)
#
In the step 2, we used a Haar cascade vehicle classifier to mark out the vehicle foreground regions prior to the background & foreground separation step. The marked regions will be signed with a higher weight in the possibilities of being a foreground. This step can help us achieve a more accurate and smooth.

[Link to the Haar cascade method on openCV]
(http://docs.opencv.org/trunk/d7/d8b/tutorial_py_face_detection.html)
#  
In the step 3, we summarized the result and annotated the backgrounds & foregrounds from the original videos.


## Project result
From the step 1, we used the EM method to generate the background. Each iteration makes the background more clear. 
![](https://github.com/lingxiao1989/BackgroundDetectionfromSurveillanceVideos/blob/master/Wiki/New Bitmap Image (2).bmp)

#
From the step 2, we included the prior knowledge of vehicle regions. 
![](https://github.com/lingxiao1989/BackgroundDetectionfromSurveillanceVideos/blob/master/Wiki/New Bitmap Image (3).bmp)

#
From the step 3, we receive the foregrounds.
![](https://github.com/lingxiao1989/BackgroundDetectionfromSurveillanceVideos/blob/master/Wiki/New Bitmap Image (4).bmp)

#
[Link to the a result video]
(https://drive.google.com/open?id=0B7cTIA5_EE3zMHZVTW1XbTFoanc)