11/12/2017
***
The dark field decoupled Bragg profile extraction algorithm has been revised and is currently being implemented. The new algorithm is:

1. Extract all the instances of a given spot and align them.

2. Average consecutive peaks that are in the same position, then Gaussian blur all peaks to remove unwanted high frequency components.

3. Use the higher intensity components in the aligned channels to infer an initial estimate for the dark field decoupled Bragg profile by constructing an envelope function. The low pass filtering dramatically reduces the probability of outlying high intensities distorting the envelope.

4. Correct Bragg profiles using the estimated dark field decoupled Bragg profile.

5. Inspect differences between overlapping instances of the spot and apply homomorphic warp corrections.

6. Just applying the homomorphic warp corrections, obtain a new estimate for the dark field decoupled Bragg profile.

7. Apply the homomorphic warp enhanced dark field decoupled bragg profile correction and the homomorphic warp corrections at the same time.

8. Repeat steps 5 - 7 until the overlap differences converge to a minimum value.

9. Apply the final combination of dark field decoupled Bragg profile and individual spot homomorphic warps to construct the spot's Bragg profile corrected contribution to the Beanland atals.

9. Repeat steps 1 - 9 for all spots.

This afternoon I implemented steps 1 and 2 (untested) and am implementing step 3. 

In addition, this morning I spent some time debugging and improving the robustness of the symmetry registration function. It now computes a number of Pearson normalised product moment correlation coefficients around the registration point. I also plan for it to compute a centroid around the registration point to give sub-pixel registration if that is needed in the future. 

I also spent a couple of hours around lunch time debugging one of my debugging utility functions that displays images. The problem occurs in `ba::create_spot_maps()` and, as far as I can tell, is a problem caused by the OpenCV mat data not being wrapped rather than there being something wrong with the utility function. Possibly due to the OpenMP acceleration. In any case, the mat data structures are properly wrapped once they are passed to the calling lexical scope and there are no problems with their data. Consequently, I do not believe there is any real issue.