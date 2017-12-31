31/12/2017
***

I didn't do much today: I spent the day in bed. Nevertheless, I finished writing the hyper-normalisation conic fitting algorithm I started yesterday (untested). I'm about to write to write a utility function that extracts 4 extreme points on the ellipse from the conic equation so that they can be used to calculate homography. The next step will then be to implement the weighted median sum of squared difference utility function so that outliers can be removed from the hyper-renormalisation.

30/12/2017
***

Today I considered 12 different ellipse fitting algorithms and modifications I can make to them. Surprisingly, the 4 ellipse-specific algorithms I considered are apallingly unreliable: they tend to produce ellipses that are either way too small or a bit too large. Consequently, I am going to fit to a conic equation. I think the best algorithm is either FNS with the hyper-accurate correction or hyper-renormalisation. However, these algorithms implicitely assume Gaussian errors with a mean of zero, whereas it is important that I weight contributions by Scharr filtrate amplitudes. I have therefore started implementing a weighted non-linear least-squares to fit an overconstrained system of conic equations. To improve robustness the data will be fit twice, where the second fit is performed only using pixels whose squared distances from the first ellipse are smaller than the weighted median squared distance.

Change that: I have figured out how to weight the hyper-renormalisation. I have also realised that I can apply a weighted median squared distance outlier-remover using the initial hyper-renormalisation ellipse, just like the one I was going to use in the squared differences decomposition. This is a relief: hyper-renormalisation is so much better when there are only small portions of prominent Scharr filtrate. 

29/12/2017
***

This morning I 1) wrote function skeletons for the atlas symmetry-based distortion-correcting homomorphic warps and 2) implemented a basic intensity-corrected homomorphic perpective warping function. It is at this point that I decided that it is no longer possible to make progress on the distortion corrections until I finish the commensuration as 1) this is preventing me from properly testing my code and 2) the homomorphic distortion corrections are sensitive to the commensuration, even sharing utility functions. Consequently, unable to make progress until the data is commensurated, I have switched back to the commensuration. In particular, I spent this afternoon writing utility functions to parameterise the elliptical shapes of the spots and I will be continuing with this tomorrow.

Ebulliently, I have realised that the commensuration will allow me to dramatically enhance the Navier-Stokes background correction. My supervisor had a brilliant idea! At the moment, Navier-Stokes infilling is used to subtract the background from each image individually and is limited by noise. However, after commensuration, it will be possible to homomorphically warp the Navier-Stokes inflows from the combined background onto all of the images. Even more excitingly, the tilts extracted from the commensuration may make it possible for the Kikuchi lines from multiple images to be combined. If so, it will be possible to generate enhanced Kikuchi line profiles to correct the images with. Indeed, it may even be possible to use the Kikuchi lines to enhance the commensuration. The commensuration will also, more straightforwardly, allow for the enhanced profiling of the Airy rings created by amorphous material on the sample surface. The full correction could be made by homomorphically warping the Navier-Stokes inflow from the enhanced profiles.

28/12/2017
***

I spent most of today in bed with a high temperature. Neverthless, now that I have finished the untestable-before-commensuration symmetry quantification, the next step is to use the atlas symmetry to determine the homomorphic warps needed to correct distortions. This process was the initial motiviation for the commensuration and is dependent on and very sensitive to it. Consequently, it will also impossible to properly test this code until the data is commensurated. Nevertheless, in deference to my supervisor's instruction to complete this before the commensuration, I will endeavor to start these distortion corrections tomorrow. This is difficult as the details of the distortion correction warps are dependent on the commensuration and I have therefore spent most of today thinking about this. 

27/12/2017
***

This morning I finished getting the symmetry quantification fuctions for both symmetry between and in surveys, including the bright field, operational. The rest of the day was spent reading.

26/12/2017
***

### Reflections

Over Christmas I have just been casually coding and have therefore spent considerable time reflecting on the direction of the project. These are some of my conclusions:

1. Diffraction pattern symmetry groups can be determined entirely by comparing dark field dynamical diffraction effect patterns against each other. There is no need to use the bright field dynamical diffraction effects symmetry, which can be deduced from the dark field dynamical diffraction effects patterns, other than to generate as many simultaneous equations as possible when finding its symmetry center as part of the distortion corrections.

2. Approximately linear intensity variations across spots are likely predominantly caused by the electron beam inciding upon the detector at an angle, not coma. Moreover, this effect is independent of disk size. In the best-case high effective sample-to-detector radius of curvature limit, stigmatising the diffraction beams can only affinely transform one of them to the normal incidence perspective. This means that all the k-space surveys are incommensurate with each other and cannot be properly compared to detect symmetry until this corrected.  
Noteworthily, the homomorphic warps needed to commensurate disks within surveys and surveys with each other were initially motivated by this need to commensurate the data before performing symmetry measurements, not the corrections themselves. The presence of periodic artifacts introduced by the incommensuration makes many registration techniques that could otherwise be used to identify the symmetries, such as phase correlation, ineffective. My supervisor is aware of this and instructed me to register the symmetry to correct distortions before commensuration nonetheless. Consequently, I have been optimising the algorithm so that symmetries might be detected in the presence of the incommensuration artifacts, rather than commensurating the data so that I can properly test my code first.

3. One of the reasons that spots cannot be commensurated by simple averaging is that this would introduce edge effects at the boundaries of overlapping spots. One of my first ideas to correct this, which I quickly dismissed as it should be unnecessary after the full commensuration algorithm, was to use Poisson's heat flow equation to blend overlapping spots smoothly. However, I think there may be more merit to this idea than first supposed: even after the full commensuration algorithm there will likely be some small discrepancies so Poisson's equation could be applied as a final step.

4. It was not initially my intention to explicitly correct aberrations as they will be implicitely corrected, to some extent, by virtue of their inclusion in the dynamical diffraction effect decoupled Bragg profiles during commensuration. However, it is noted that aberrations will produce obvious warps in otherwise smooth dynamical diffraction effect decoupled Bragg profiles so it should be possible to use this to correct them.

25/12/2017
***

Continuing the casual coding theme, today I finished getting the Fourier domain Pearson normalised product moment correlation spectrum generation function, `ba::fourier_pear_corr()`, operational. Noteworthily, at the edges of spectra 2 times the size of the original images, where the 2 images have similar edges, "normalised" Pearson coefficients can be as high as 1.02, rather than the expected maximum of 1.00. However, I cannot see any obvious problem with the pointer manipulations; perhaps this is an artifact of the boundary condition used for the Fourier transforms? Regardless, the Pearson correlation spectra are qualitatively correct and this minor discrepancy can only be seen in extreme spectra.

The next function on my casual coding agenda is `ba::biggest_not_black()`: my largest paddingless region of interest generator. I have noticed that the regions of interest it generates sometimes have a small amount of padding in their corners.