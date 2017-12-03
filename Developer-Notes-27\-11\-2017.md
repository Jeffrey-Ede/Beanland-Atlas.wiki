03/12/2017
***

Individual portions of k space surveyed by each of the spots have been combined into an atlas. Results are good; however, I haven't implemented a function to refine the spot lattice vectors yet, meaning that the outermost spots don't get located very accurately. That's a problem as accurate diffuse background removal will be depend on the accuracy of the spot location. A lattice vector refinement algorithm is therefore high on the priorities list.

The Navier-Stokes equations are being used to subtract the diffuse electron background from the images. This is done by masking the positions of the spots and then using the Navier-Stokes equations to infill the the diffuse background in the masked regions. The Navier-Stokes infilled image is then subtracted from the original to remove the background. It is really effective; however, it also incredibly computationally intensive: it takes multiple times as long as the rest of the algorithm combined. That's with OpenMP acceleration. Before release, I will therefore add Fast Marching Method and no background removal options.

Imperitively, I need to implement an aberration correction an cropping algorithm to prepare the altases to be compared against simulations. The main algorithm I need to develop to do this will be based on phase correlating rotated images with themselves to get their rotational symmetry. Mirror symmetry is already found by Fourier transforming a spectrum of Pearson product moment correlation coefficients for various mirror line orientations. However, OpenMP multi-threading has been added ad hot to accelerate the Pearson coefficient's calculations so I need to check the code to make sure that no race conditions have been introduced.

02/12/2017
***

Individual spot k space maps have been extracted! My gosh: that was fiddly. I'm combine them into an atlas in a moment. I will then either start creating a Qt user interface for the project or start writing the aberration correction code, depending on my mood. I've decided: I'll write the aberration correction code first. I have designed a fun algorithm with multiple layers of Fourier transforms of Fourier transforms.

The functions have been namespaced. I'm using `namespace ba` where the `ba` is short for "Beanland atlas". I have also split the functions across multiple headers; however, I fear that I may have been too enthusiastic. I do think that it is important to contain larger portions of the project in separate headers but do not think that putting definitions, static declarations and includes into separate files, like they have been at the moment, makes sense. While it does improve the structure, I think it makes the headers harder to use overall. That aside, namespacing makes the project feel so slick!

01/12/2017
***

The ArrayFire Fourier analysis used to cross correlate the aligned images average values was restructured so that it is all in the same function; not in a separate function outside the main function's lexical scope. Cross correlation maxima very accurately locate the positions of the spots. However, as a safeguard, spot lattice vectors are calculated before finding the outermost spots and are used to guide their location. At the moment, I'm writing code to perform that location. Spot positions will then be inspected for outliers which, in the unlikely event that there are any, will be corrected before using the remaining spot positions to extract spots from the images. 

Developer helper functions have been written to display arrays as images, etc.. It's all too easy to underestimate how much a few good utility functions can increase productivity; I'm already feeling the improvement. As the project is growing larger, I have split the single project header into multiple headers. Currently all the function prototypes are still in the main header; however, as the project grows even larger, I will start to separate the function prototypes associated with large portions of the project (such all those used to align the diffraction patterns) into separate headers. One decision I question is not giving the functions their own namespace: this limits the reusability of the code. I think I will namespace the functions when I redistribute them across multiple headers.

30/11/2017
***

Just finished teaching. I am in the process of extracting the spot locations from the aligned images' average values and have written ArrayFire code to do the Fourier analysis. FFTW could also have been used because the Fourier analysis only involves about 10 Fourier transforms. Even though individual FFTW r2c transforms take longer than ArrayFire or clFFT r2c transforms, FFTW plans take less time to bake. ArrayFire was used mainly because ArrayFire has already been used to accelerate the priming of images for phase correlation by multiplying their annular and circular cross correlations together. 

There is a small disadvantage to using ArrayFire FFTs though: I found out today that they only work for arrays that have sizes that are powers of 2! clFFT will therefore be used for significant GPU accelerated Fourier analysis in the future. Fortunately, the power of 2 constrain isn't a significant drawback for the current code as the CPU cores are largely inactive during the GPU accelerated Fourier analysis. I can therefore thread the resizing of the next image to be processed through secondary cores while one core coordinates the Fourier analysis by using an OpenMP parallelised sectioning construct.

As a final note, I have written the Fourier analysis that primes images for alignment in a separate function. Unfortunately, I suspect this is preventing the kernels it is implementing from nurturing the ArrayFire abstract syntax tree. I think the ArrayFire memory manager is freeing the cached Fourier analysis kernels as soon as the coordinating CPU core returns from the function as they leave its lexical scope. This is not too big a deal as I can just implement the code inside the main function to make sure the kernels get cached. It's just unfortunate that I have to put the code mid function as this will obscure the flow of the code. I will check to see if there is any c++ construct that I can use to implement this functionally without leaving the outer lexical scope.

29/11/2017
***

Diffraction patterns have successfully been aligned by phase correlatimg the product of 1) the images' cross correlations with an annuluses and 2) the images' cross correlations with a circle. Images are no longer Hanning filtered as it was found that this made phase correlation ineffective for diffraction patterns with spots ath the edge of the image. Phase correlations are pixel perfect and could easily be improved to give sub-pixel accuracy. Fortunately phase correlation is sufficient, avoiding the additional Fourier transforms and window calculations that would be needed to find the sums of squared differences.

Tomorrow I'm teaching. Nevertheless, I'll endeavor to extract the positions of spots in the aligned images. This will be done on the CPU as the sorting operations needed to find maxima are way faster on the CPU than on the GPU, except for when applied to extremely large data sets (typically more than 10<sup>6</sup> data). Optimistically, I'll also extract the spots from the image stack to create a raw Beanland atlas. I have already written most of the atlas construction code.

28/11/2017
***

The plan was to align images by phase correlating their cross correlations with an annulus in the Fourier domain. Unfortunately, Sobel gradient texture and microscope abberations are preventing this approach from being effective. This complicates the method.

The new approach involves cross correlating micrographs with circles and then using the resulting impulse to scale the annular cross correlation, removing texturing. Matching will now be done on this using a windowed sum of squared differences as this can be calculated in the Fourier domain, albeit at the cost of 7 Fourier transforms. Phase correlation of the impulsed annular cross correlations may then be used to scale the sums of squared differences if it improves accuracy. The impulsed annular cross correlations will be Gaussian blurred, as an additional safeguard, to remove texturing effects.

Image centroids, recursively refined, may be calculated CPU side and passed to the GPU before it finishes calculations to further weight the calculation of their alignment.