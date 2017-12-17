17/12/2017
***

Today I finished adapting Christoph Dalitz's gradient-based symmetry detection algorithm so that it works on Windows and is functionalised (can be involked by function call). I have also namespaced the code, added default arguments to the functional prototype and added detailed comments to the main portions of the code I adjusted. I then added additional header definitions so that I could compile a static dll (.lib and .dll). The adapted solution has been uploaded to GitHub in a separate directory to the main project. Unfortunately, the algorithm is outrageously slow; almost impressively so, and I will therefore not be using it to register the symmetry of the central spot. Instead, I have started writing a simpler registration algorithm that uses rotational symmetry.

16/12/2017
***

Most of the day was spent sleeping. Nevertheless, I have continued adding some functionality to the symmetry classification functions. Of particular note is the combination of `ba::atlas_sym_4()` and `ba::atlas_sym_6()` into the single function `ba::atlas_sym_4_or_6()` due to the similarity of the possible symmetries. The next step will be to heuristicise the symmetry registration using estimated symmetry axes so that it is more more robust. This will be achieved by registering the symmetry of the central spot and combining this with knowledge of the spot positions on the aligned diffraction pattern tomorrow.

15/12/2017
***

My supervisor has instructed me to switch back to correcting global atlas distortions using its symmetry as these corrections will make it easier for him to feed data into his simulations. I have therefore spend most of the day tidying up and documenting the dark field decoupling functions so that I can smoothly transition back to working on them once I have finished the symmetry-based distortion corrections. Dr Beanland now acknowledges the dark-field decoupled Bragg profile induced distortions and the need to correct them. Standard aberrations; such as coma, will also need to be corrected.

I spent the rest of the day working on the symmetry quantification functions `ba::get_mirror_between_sym()`, `ba::get_rotational_between_sym()` and `ba::get_rotational_in_sym()`. These now all work. I'm now working on the local mirror rotational symmetry quatification function `ba::get_mir_rot_in_sym()`. This function is a bit different from the other 3, which utilise Fourier domain sums of squared difference for symmetry registration, as it relies on knowlege of a mirror line to perform the reflection in and will therefore be executed after the other symmetry quantification functions.

As a note, I may be able to substantially improve some of the symmetry and other registration procedures using SURF, ORB or other feature-based detection algorithms. These can be applied independently of the images' relative homography and are an interesting alternative to Fourier analysis. I didn't seriously consider them before as the don't give quantitive results like Fourier analysis; however, their homography independence is impressive. They will therefore be considered as a potential optimisation in the future. 

14/12/2017
***

This morning I wrote a post-processing function that identifies any gaps in the Beanland atlas after it's creation so that they can be infilled before it is fed to the simulation. The rest of the day was spent preparing homographic perspective warping utility functions. The commensuration algorithm is now:

1. Calculate differences between any pairs of spots with significant overlap. Statistical analysis will be done to find the maximum permissable distance between spots that constitutes significant overlap.

2. Use the differences between the overlapping regions of the spots to estimate their angular separation. The idea is to estimate the orientation of the spot's planes using the shape of the difference spectrum and to use the shape of the Gaussian blurred autocorrelation of the differences to calculate their separation. I'm working on this now.

3. Homographically warp the spots into alignment, scaling intensities using the proportions of the beam the regions of the spot are exposed to in the old and new perspective.

4. Homomorphically correct the stigmatism and any other distorting effects.

5. Use all the relative homographies and homomorphisms to calculate the homographic perspective warps and homomorphisms that need to be applied to align the Bragg peaks with the perpendicular to the plane.
 
6. Create a Beanland atlas where the pixels values are decided by the nearest spot to each position.

7. Divide the homographically and homomorphically corrected Bragg peaks by their corresponding "smallest spot" Beanland atlas values to decouple them from the dark field.

8. Use differences of Gaussians identify ripples in the dark-field decoupled Bragg peaks caused by the not-yet-corrected contribution of the dark field decoupled Bragg peak profiles to the smallest spot Beanland atlas. Remove ripples rising above; not below, images created by moving Gaussian blurring filters outwards from; not through, the centre of the spots. 

8. Average the homographically and homomorphically corrected, dark field decoupled Bragg peaks to estimate the dark field decoupled Bragg profile.

9. Itereratively reconstruct the smallest spot Beanland atlas, now imbuing its construction with knowledge of the dark field decoupled Bragg profile to improve the estimate of the dark field decoupled Bragg profile.

10. Register the atlas symmetry and use this to homomorphically correct the remaining global distortions.

13/12/2017
***

Most of the day was spent refining the spot position extraction algorithm. Highlights included:

* Removing spots that don't lie on the lattice created by an initial estimate of the lattice vectors
* Least squares fitting lattice vectors to the remaining spots
* Estimating the position of the remaining spots using the refined lattice vectors

I know, it's riveting stuff. Anyway, once I finished refining the spot positions, I moved on to homographic perspective warps! I have simplified the algorithm further, realising that:

* The ratio of the intensities of overlapping portions of spots is proportional to the cosine of their angular separation on the Ewald sphere (Note: confirm with Dr Beanland that the sphere I'm talking about is the Ewald sphere and not some other sphere)
* I can use the full size of the overlapping spots to calculate their relative positions on the Ewald sphere. I only need to crop them when decoupling the Bragg peaks from the dark field. This is a huge improvement: being able to only move the spots slowly during data aquisition so that they have small separations would have been an awkward constraint
* I don't need to perform the convolutions. I can now simply take the mean of the perspective warped spots' dark field decoupled profiles when iteratively improving them.

Unfortunately, homographic perspective warping functions that I can find online only geometrically warp images, interpolating the warped images intensity values from the pre-warp image's. They do not correct the intensity values. I have therefore started writing my own homographic perspective warping functions that will rescale instensity values as spots are warped to new positions on the Ewald sphere. Since I have only just started working on the homography, I might be able to make some further simplifications and will therefore not post the full, simplified algorithm online until tomorrow when I have had a chance to review it.

On a defining note, the purpose of the homographic perspective warps is to align and scale Bragg peaks so that their contributions to the Beanland atlas are no longer incommensurate. For clarity, this entire process will henceforth be referred to as "Beanland commensuration". This is distinct from "Bragg profile correction", which just describes scaling spot contributions to the Beanland atlas by their dark field decoupled Bragg profiles and is a part of the commensuration.

12/12/2017 - Post 2
***

The rest of the afternoon was spent adding error correction to the spot finding routine and implementing functionality that locates the outer spots. These will be used to calculate the radius of the Ewald sphere so that homographic perspective warps can be applied to align the Bragg peaks during the dark field decoupling. I have also added some Rodrigues vector utility to ease the homographic warping. I have prototyped the Ewald sphere radius calculating function `ba::ewald_radius()` and will start adding functionality tomorrow. Additionally, I have added a preprocessing routine that converts the input image stack type to 32-bit floating point, regardless of it's original type, and changed pointer types accordingly. Unfortunately, this does come at the price of increasing peak memory usage by almost 20%, from roughtly 620 MB to 720 MB for 1128 images. However, I think it's worth it as 32 bit should be enough to hold any input image and I was already converting to 32 bit for most of the calculations.

Expanding on my earlier comment about cutting down ripples before calculating elements of the dark field decoupling convolution, this technique may allow for the use of larger portions of spots. The main problem with using larger portions of spots is that their dark field decoupled radii of curvature decrease at their edges, making the homographic perspective warping correction more difficult. Howevever, as already discussed, it may be possible to correct the tilting errors this introduces by considering overlap with neighbouring spots. In that case, the above-Gaussian cut down may allow large portions of spots to be used for the full decoupling calculation. It's possible that this will be worth doing, even if there is considerable overlap between smaller regions of the spots, as it will mean more pixels will be used for the alignment calculations.

12/12/2017 - Post 1
***

This morning I tested and debugged the code written to perform steps 1 and 2 of the algorithm I posted yesterday. It is now working. I then templated a utility function to print vectors before successfully implementing step 3 of the algorithm. To perform step 3 I took the maximum pixel value at each point in the spot in the hope that there would, due to the varied positioning of the spot, be enough correct high intensity values for the pixel values to construct the dark field decoupled Bragg field envelope function. Unfortunately, there is not enough data and I don't think the extra data required to make this approach effective is realistic: at least 10 times more.

The algorith will therefore be revised and simplified again. To do this, consider that the problem is divided into 3 main parts:

1. Tilt the Bragg peaks so that they all point in the same direction
2. Scale the Bragg peak heights so that they are all the same
3. Scale the Bragg peaks so that their surfaces are flat

The most difficult step is number 3, which, in both the envelope construction and convolution based approaches, I tried to complete alongside steps 1 and 2. However, the problem can be simplified, at least approximately, using the following procedure:

1. Extract just the small central region of the spots as this is the flattest
2. The remaining curvature of the dark field decoupled Bragg profiles will exaggerate the relative angles of spots. However, by considering overlap with multiple neighbouring spots on different sides, this can be corrected for
3. Calculate relative tilts by maximising Pearson's normalised product moment correlation coefficient, then scale data to minimise the sum of differences between overlapping regions
4. Calculate the inverse Fourier transfom of the positive square root of the Fourier transform of the convolution made by multiplying together the overlapping regions of the full-sized spots once they have been decoupled from the dark field. Dark field decoupling can now be performed explicitely via division by the small spot Beanland atlas as angular and scaling effects have largely been removed. 
5. It is noted that the slight remaining curvature of the spots will produce artificial lows in the Beanland atlas which will appear as waves in the dark field decoupled Bragg profiles. These will be smushed by Gaussian low pass filtering the dark field decoupled Bragg peaks and replacing anything rising above the blurred profile with the blurred values before calculating each profile's contribution to the convolution. An alternative is to cut down everything rising above local minima; however, there is variance in that data that must be contended with. Just smushing everything above the blurred values mainly reduces ripples, whereas cutting down everything above local minima would start intoducing new ripples.
6. Repeat the procedure, now scaling the small spots by their slight curvature at the start, until convergence.

This procedure does have a limitation: it depends on there being overlap between the small inner regions of the spots. However, I don't think this is that big a deal. This data is aquired naturally when the spots are being moved as long as the camera is operating at a reasonable frame rate. If the spot jerks too suddenly and there is no overlap with the small inner regions of a spot, it's correction parameters can be corrected using knowlege of the spot time series. It can be assumed that the spot correction parameters are varying smoothly as the spots are moved. Thus, the known correction parameters of adjacent spots in the time series can be used to fill in the overlapless spot's.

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

9. Apply the final combination of dark field decoupled Bragg profile and individual spot homomorphic warps to construct the spot's Bragg profile corrected contribution to the Beanland atlas.

9. Repeat steps 1 - 9 for all spots.

This afternoon I implemented steps 1 and 2 (untested) and am implementing step 3. 

In addition, this morning I spent some time debugging and improving the robustness of the symmetry registration function. It now computes a number of Pearson normalised product moment correlation coefficients around the registration point. I also plan for it to compute a centroid around the registration point to give sub-pixel registration if that is needed in the future. 

I also spent a couple of hours around lunch time debugging one of my debugging utility functions that displays images. The problem occurs in `ba::create_spot_maps()` and, as far as I can tell, is a problem caused by the OpenCV mat data not being wrapped rather than there being something wrong with the utility function. Possibly due to the OpenMP acceleration. In any case, the mat data structures are properly wrapped once they are passed to the calling lexical scope and there are no problems with their data. Consequently, I do not believe there is any real issue.