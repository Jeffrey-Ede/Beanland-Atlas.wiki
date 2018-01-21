21/01/2018
***

Today was spent resting. I also did some minor testing, getting the masked Pearson overlap registration working. Now I just need to add some refinements to get the registration to sub-pixel accuracy. Initially, I was troubled by this as a lack of mask pixels may mean that some elements of the Pearson sea may be missing. However, it has occured to me that I can simply infill the sea using the Navier-Stokes equations and then take a centroid about the maximum.

20/01/2018
***

I spent most of the day sleeping. Nevertheless, I wrote a short function that uses the Navier-Stokes equations to interpolate each pixel from its neighbours using a range on the scale of the average feature size in the image (which is estimated from its Fourier transform). The idea is that doing so allows almost noise-free features to be reconstructed without as significant a blurring effect as a Gaussian or similar filter.

19/01/2018
***

This morning and early afternoon were spent writing statistical tests and creating C++-MATLAB interfacing code. I then continued working on the masked Pearson chi-squareds needed to register the overlapping portions of spots. The next step is to profile the outlines of the spots by quantifying overlap amounts for various radial extents of the spots.

18/01/2018
***

Today I performed more extensive fitting of cubic Bezier surfaces of revolution to the dynamical diffraction effect decoupled Bragg profiles. The effect of outliers on sum of squared differences fitting make it difficult to be conclusive; nevertheless, I think the curvature of the profile is only significant near the edges; maybe only in the outer 10% of pixels, if that. The profiles are almost certainly almost completely flat in the inner 70% of the spots. I think it it worth checking experimentally using an amorphous material to know for sure. The profile may be completely flat. Regardless, it is noted that if the spot peripheries do have significantly curved dynamical diffraction effect decoupled envelopes I have devised a procedure that can use this to correct all aberrations (well, up to a very high order) and other effects affecting the images.

Afterwards I moved on to testing the use of a machine learning enhanced feature detector to register the overlapping regions of spots against each other. It's interesting: when it work, it works; when it doesn't, it doesn't. It appears that the overlapping regions are often too thin for the feature extractor to work and the method is therefore unreliable. I think this type of feature extraction will be more useful later when there are larger portions of image to work with. As the feature extraction approach is not reliable, I have switched to a Pearson product moment based registration and I am working on that now.

17/01/2018
***

I've now written a MATLAB script to detect 2mm symmetry where spots overlap by minimising the sum of squared differences of ratios of dynamical diffraction effect decoupled Bragg envelope ratios reflected in the mirror lines from unity. The idea is to use the position of the 2mm symmetry centers to infer the positions of the spots. I'm using a spline interpolation to get the pixels in the mirror as the interpolation method needs to be able to cope with the high gradiation between pixels and will finish that off tomorrow. 

The distortion effects make it impossible to fully align the images using template matching procedures as the distortions change the positions of the spots. In extreme cases this can lead to discrepancies between the calculated relative positions of overlapping spots that are as high as 5 px. This means that the resolution gain as a result of the corrections will be absolutely spectacular. It does not matter whether the spots are affected by a sloping dynamical diffraction effect decoupled Bragg profile or not: in the event of a top hat envelope, they can just be aligned using standard template matching techniques. Indeed, I'm considering using standard template matching techniques on the overlapping regions of the spots and then performing refinements using the 2mm overlap symmetry maximisation approach: it could considerably reduce the computational resources need to perform what is currently a very computationally intensive procedure.

Other notes:

* I may not need to perform the hyper-renormalisations: The diffraction sphere curvature field will be distinct from the other distortions and I suspect that there will be more than enough degrees of freedom available to decouple it. However, I can't be sure until I figure out how many degrees of freedom I need to spend to correct the aberrations. It may be worth performing the hyper-renomalisations simply to free up another few degrees of freedom for aberration corrections. 

* I can use the Navier-Stokes equations when preprocessing the data to remove noise spikes. I can use differences of Gaussians (or any other sensible procedure) to identify pixels that are significantly decoupled from their surroundings and then infill these using the Navier-Stokes equations. This won't even be particularly computationally expensive if the regions being infilled are small, which they often are.

16/01/2018
***

Today I continued writing functionality to extract the relative positions of the dynamical diffraction effect decoupled Bragg envelopes. I have decided that the best way is to take ratios of the smaller overlapping intensities to the higher and use the fact that, at the mirror line between the overlapping spot's dynamical diffraction effect decoupled Bragg envelopes, the ratio of the intensities is expected to be 1.0. I haven't decided whether or not it is best to perform a trust-region fit using entire ratio spectrums or to use a weighted sum of squared differences decomposition yet: The sum of squared differences decomposition is certainly more straightforward; however, I worry that it is excessively susceptible to how I locate the most similar intensity ratio and therefore noise. Both methods have the problem that in the case of little overlap the envelope shift may go off the edge of the overlap region and there be no extrapolation-free information about it. That's not too difficult to adjust for though: I can just set those equation's weights to zero rather than reconstruct the equation system. 

15/01/2018
***

Today I started writing the affine transformations needed to ensure that overlapping spot dynamical diffraction effect patterns are aligned. This is necessary as the stigmatism may differ slightly between successive images. Once that is done, I will move on to using the fact that diffraction pattern spots are distributed symmetrically about pattern centers to deduce the distortion field affecting the images. To do so will require accurate information about the positions of the spot centres; something that can be ascertained from the hyper-renormalisations and how well they are profiled by the estimated dynamical diffraction effect decoupled profiles.