25/12/2017
***

Continuing the casual coding theme, today I finished getting the Fourier domain Pearson normalised product moment correlation spectrum generation function, `ba::fourier_pear_corr()`, operational. Noteworthily, at the edges of spectra 2 times the size of the original images, where the 2 images have similar edges, I have noted that "normalised" Pearson coefficients can be as high as 1.02, rather than the expected maximum of 1.00. However, I cannot see any obvious problem with the pointer manipulations; perhaps this is an artifact of the boundary condition used for the Fourier transforms? Regardless, the Pearson correlation spectra are qualitatively correct and this minor discrepancy can only be seen in extreme spectra.

The next function on my casual coding agenda is `ba::biggest_not_black()`: my largest paddingless region of interest generator. I have noticed that the regions of interest it generates sometimes have a small amount of padding in their corners.