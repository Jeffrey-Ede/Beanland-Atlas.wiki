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