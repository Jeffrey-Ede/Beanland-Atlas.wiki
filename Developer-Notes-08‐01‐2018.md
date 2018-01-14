14/01/2018
***

The ellipse fitting functionality has now all been written and is awaiting testing. I just finished writing the initial ellipse parameter estimation by fitting asymmetric triangles to spot's radial intensity profiles and have set up the ellipse fitting call hierarchy. I expect the main issues arising during testing to be to do with communication with the MATLAB engine: many of the ellipse fitting functions are written in MATLAB.

13/01/2018
***

Most of the day has been spent sleeping. Nevertheless, I have implemented a better minimum point-to-ellipse distance calculator and now negate distances to points inside the ellipse.

12/01/2018
***

All the ellipse fitting functionality has now been implemented (untested). It is performed via two weighted hyper-renormalisations in the following procedure:

1. Calculate the magnitude of the image's Scharr filtrate and identify the rough location of the ellipse

2. Use unweighted k = 2 k-means clustering to identify the the high Scharr filtrate values in the region and use these to weight the first hyper-renormalisation.

3. Calculate the distances of all points in the region from the estimated ellipse using an iterative procedure for each point. Weight the k = 3 k-means clustering of these distances by their intensity values of the pixels.

4. Use weighted hyper-renormalisation to fit an ellipse to the pixels between the lowest and highest distance clusters of the k = 3 k-means clustering.

11/01/2018
***

This morning was spent considering the system of equations needed to correct distortions. The rest of the day was spent thinking about the best way to construct D-LACBED patterns without an objective lens so that superconductors can be studied.

10/01/2018 - 2nd post
***

This morning was spent transferring the conic section weighted hyper-renormalisation code from C++ to MATLAB (untested). I hope to use the high-accuracy ellipses to remove the stereographic asymmetry from the dynamic diffraction effect decoupled Bragg profiles: if the stereographic asymmetry is not corrected, it flattens the monotonically decreasing Bezier surfaces that I'm fitting to them. In the afternoon I moved on to implementing blurriness quantification functionality that can be used for aberration correction. Following up on today's earlier post, the blurriness quantification I've implemented is:

1. Calculate the image's Scharr filtrate

2. Use k-means clustering with k = 2 to identify the higher Scharr filtrate values

3. Perform morphological operations to remove stray pixels and to slightly increase the area around the selected values. At this moment, this means performing 1 erosion follwed by 2 dilations.

4. Calculate the variance of the Laplacian at the positions marked on the Scharr filtrate. This selection is performed because aberration corrections may otherwise be encouraged to introduce Laplacian variance increasing gradiation to smooth areas of the image.

10/01/2018 - 1st post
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