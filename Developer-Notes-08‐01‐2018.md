10/01/2018
***

A procedure to correct aberrions is noted to roughly be:

1. Use k-means clustering to separate the image's Scharr filtrate into 2 intensity groups. It's probably going to be best to cluster by absolute rather than squared differences if there are outliers

2. Perform aberration correction

3. Calculate the variance of the image's Laplacian of a Gaussian filtrate for the high-value Scharr filtrate cluster values.

4. Repeat steps 2 and 3 in an extrema locating algorithm until the the extrema is found.

09/01/2018
***

This morning I finished implementing the C++ operated MATLAB engine functionality that fits the cubic Bezier profile. The afternoon was then spent reading about aberrations. Tomorrow I intend to start write a MATLAB script to perform the weighted hyper-renormalisation needed to fit the ellipses. The weighted hyper-renormalisation has already been drafted in C++ using Eigen; however, this code has not been tested and I want to transfer the few function that rely on Eigen to MATLAB to reduce the number of external dependencies.

08/01/2018
***

This morning I finished correcting the indexing in the cubic Bezier profiling functions. It turns out that the descrepancies were being caused by my circle generator being different from OpenCV's: I allow the outermost 4 pixels of circles to be cropped to fit more data on images. The rest of the day was spent getting the MATLAB engine operational. It is now working and I am in the process of packaging Bezier profiling data so that it can be fed to the MATLAB engine. I have set it up so that multiple engines will be able to share the same MATLAB session.