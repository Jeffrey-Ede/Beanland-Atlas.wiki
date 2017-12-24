24/12/2017
***

As mentioned in my previous post, I'm just casually coding today and over the next 2 days due to Christmas. Today I fiddled with `ba::fourier_pearson_corr()`, trying to get it working. Hopefully, it and the other functions prototyped in `template_matching.h` will be operational before I go to sleep.

23/12/2017
***

Today I restructured the headers by splitting `atlas_construction.h` into separate headers for each C++ file, decreasing compile times considerably. The separate headers are all included in `beanland_atlas.h` so that the end user will be able to access all the functions using a single header.

It's Christmas so I can't go into the university to work for the next couple of days. I will therefore just be casually augmenting or enhancing existing code. Nevertheless, I will continue posting brief desriptions of what I do each day.

22/12/2017
***

Today I implemented template matching using Pearson's product moment correlation coefficent (unnormalised) between 2 images of the same size in the Fourier domain. I'm now partitioning atlas_construction.h into separate headers for each source file to decrease compilation time.

21/12/2017
***

After writing yesterday's post, I added the function `ba::get_avg_feature_size()` to extract the average feature size in an image by calculating the weighted centroid of the 1D Fourier spectrum created by summing the components of the image's 2D Fourier spectrum in quadrature. The function is effective; however, brightness does not always increase around dynamical diffraction effect symmetry centers. Consequently,  I think a less local, less heuristic method needs to be used. The function will therefore only be used when estimating homographic warp corrections from autocorrelations during atlas commensuration.

Followingly, this morning I added options to `ba::est_global_sym()` that allow it to be imbued with knowledge of the symmetry being searched for so that a larger portion of the images' gradients can be used. This is possible because the symmetry space is calculated from 2 perpendicular Scharr filtrates: The gradients perpendicular to symmetry lines are expected to sum to zero if they are summed along equidistances from them. For mirror symmetry, this particularly enhances the symmetry space at the edges as points are much less susceptible to local asymmetry. Unfortunately, it doesn't enhance internal rotational symmetry detection if the symmetry point is near the edge of the image.

Nevertheless, I have devised a method to register the presence of internal rotational symmetry by registering non-central k-space surveys against each other. However, this doesn't give the absolute position of the symmetry point, only relative positions. I therefore considered using pre-whitened phase correlation to enhance the detection of the internal rotational symmetry center near the edges of a survey. However, phase correlation seems to be Nyquist limited to only detecting shifts of up to half an image. Consequently, I have started implementing Pearson's normalised product moment correlation coefficient in the Fourier domain. This is not normally possible for 2 images that are the same size as the kernel image will go over the sides of the other image; however, I have devised a procedure that will linearly map the incorrect values caused by this onto the correct values.

20/12/2017
***

NOTE: In my developer notes, I refer to the dark patterns in diffraction pattern spots as a "dark field". Since this term also has another meaning, I will henceforth by referring to these patterns using the more common expression "dynamical diffraction effects".

Today I developed and tested the gradient-based symmetry detection method I proposed yesterday. It does accurately detect the symmetry point; however, this is obscured by symmetry detections made near the edges of the image as there are fewer features to base the registration on. Unfortunately, it is not possible to just ignore the edge regions as the symmetry center may lie close to the egdes. It can therefore only be thresholded to reduce the possible symmetry center locations by about half, maybe a bit more once the data is commensurated. This is an improvement; however, because it does not constrain the edge pixels where the sum of squared differences method is most likely to produce a false positive, it isn't very valuable. Consequently, I will only implementing it for radial outwards internal mirror symmetry and internal rotational symmetry where shifts in the symmetry center are especially large. 

Fortunately, a more direct way to detect the outer spot symmetry centers has occured to me. I expect the outer dynamical diffraction effect symmetry centers to be the brightest region in the pattern. Therefore, if I pass a circular averaging filter accross the image, the highest average will correspond to the position of the symmetry center. The difficulty lies in determining the averaging filter size as it must be at least at least a couple of times the feature size. Fortunately, I have already written code that sum the components of 2D Fourier transforms in quadrature to produce 1D spectrums that I can extract the average feature size from the weighted centroids of.

19/12/2017
***

The overconstrained system of symmetry-center determining equations has now been constructed and tested. This system uses the relative registrations of surveys and therefore has infinitely many solutions unless local symmetry registrations, where an affinely transformed survey is registered against itself, are provided. However, these affine tranformations can produce a large shift in the symmetry center position, considerably increasing the probability of the sum of squared differeces making a false positive registration as it has so few pixels to base the registration on. Consequently, I have started implementing a gradient-based symmetry center detector to heuristicise the registrations. 

The idea is simple: the sum of the gradients in a symmetric shape centred on the center of symmetry will sum to zero. The heuristicism will be applied to the local rotational symmetry and local mirror rotational symmetries as these produce large shifts in the symmetry regestration. I was not initially intending to apply it to the local mirror symmetry registration as the affine transform is not likely to experience as large a shift. However, it will not take long to heuristicise the local mirror symmetry calculation, and it would be an improvement, so it will be applied to this as well. In fact, since I have to use the gradient-based method to find the symmetry centers of all the surveys anyway, it will be applied to all the registrations.

Additionally, I added another overload to `ba::pearson_corr()` that calculates Pearson's normalised product moment correlation coefficient between the non-black pixels of 2 same-size OpenCV mats.

18/12/2017
***

I started the day by completing most of the functionality needed to find the central spot dark field's center of symmetry. This will be done by registering the central spot's survey against rotations of itself. Unfortunately, this center of symmetry is of no immediate use: I will not be using it to deduce the outer k-space survey's symmetries as it doesn't help reduce calculations. Frankly, it was only added at my supervisor's insistence. Nevertheless, it may be useful once I have commensurated the atlas data: I can probably use it to guide some of the homomorphic warps. Alternatively, it might be useful when correcting skew, pin-cushion or other global distortions.

The rest of the day was spent using the `Eigen` algebra library to dynamically construct the overconstrained set of simultaneous equations needed to extract k-space survey symmetry centers from the relative survey registrations (untested). I have also adjusted the structure of the symmetry functions so that all the processing is done by a single function, rather than it being special cased based on the number of equidistant spots. This is now possible because a single line of spots is no longer being considered. The only special case is whether or not there are mirror lines between spots 2 apart; not 1 apart, for 4 and 6 equidistant spot patterns.

An amusing thought just occured to me: in the special case where survey spots always have the same separation and form a periodic array, it may be possible to use some elaborate Fourier analysis to deconvolute the effects of the dark field decoupled Bragg profile and aberrations. The corrections would likely be crude at best; however, that could still be a considerable improvement.