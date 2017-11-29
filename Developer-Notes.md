29/11/2017
***

Diffraction patterns have successfully been aligned by phase correlatimg the product of 1) the images' cross correlations with an annuluses and 2) the images' cross correlations with a circle. Images are no longer Hanning filtered as it was found that this made phase correlation ineffective for diffraction patterns with spots ath the edge of the image. Phase correlations are pixel perfect and could easily be improved to give sub-pixel accuracy. Fortunately phase correlation is sufficient, avoiding the additional Fourier transforms and window calculations that would be needed to find the sums of squared differences.

Tomorrow I'm teaching. Nevertheless, I'll endeavor to extract the positions of spots in the aligned images. This will be done on the CPU as the sorting operations needed to find maxima are way faster on the CPU than on the GPU, except for when applied to extremely large data sets (typically more than 10<sup>6</sup> data). Optimistically, I'll also extract the spots from the image stack to create a raw Beanland atlas. I have already written most of the atlas construction code.

28/11/2017
***

The plan was to align images by phase correlating their cross correlations with an annulus in the Fourier domain. Unfortunately, Sobel gradient texture and microscope abberations are preventing this approach from being effective. This complicates the method.

The new approach involves cross correlating micrographs with circles and then using the resulting impulse to scale the annular cross correlation, removing texturing. Matching will now be done on this using a windowed sum of squared differences as this can be calculated in the Fourier domain, albeit at the cost of 7 Fourier transforms. Phase correlation of the impulsed annular cross correlations may then be used to scale the sums of squared differences if it improves accuracy. The impulsed annular cross correlations will be Gaussian blurred, as an additional safeguard, to remove texturing from seabed effects.

Image centroids, recursively refined, may be calculated CPU side and passed to the GPU before it finishes calculations to further weight the calculation of their alignment.