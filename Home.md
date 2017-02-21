**Corner Detection Parameters:**
N = 5000;
L = 7;
filterSize = 7;
thresh = 2;
_Notes: Using Sobel filters_
       _Disabling Gaussian blur_

**Tracker Parameters:**
trackerdiameterx = 16;
trackerdiametery = 16;
tau = 5000000; 
tAct = 0.005; 
tInact = 0.001; 
tFree = 0.0005; 
alpha_pos = 0.1;
timewindow = 100000; 
timescale = 1000000;
_Notes: Computing tracker's velocity as difference between the current tracker position and the mean position in timewindow. In the mean only the positions when the tracker was active are included_

**Trained Models:**
Using -s 4: nu-SVR (regressor), with RBF kernel type
Default parameters:
-g: gamma = 1/num_features = 0.16
-r: coef0 = 0
-c: cost = 1
-n: nu = 0.5

**Results**
Using a part of the training dataset, we get the following predictions:

![](/home/vvasco/dev/egomotion/datasets/testing data/egomotion split/vx.jpg)
![](/home/vvasco/dev/egomotion/datasets/testing data/egomotion split/vy.jpg)

The velocities used for training look very noisy 