10/12/2017
***

Following up on yesterday's post, the spot profiles could naively be found by inverse Fourier transforming the square root of the Fourier transform of the convolution made by elementwise multiplying the overlaping portions of the spots between images. The problem is that the spot profiles are scaled by the dark field profile, which is generally different for overlapping spots in different positions. The spot contents therefore need to be rescaled by their hitherto unknown dark field profile before convolution. The following procedure will therefore be implemented:

1. Find a spot with high brightness and high brightness autocorrelation. The brightness profile of this spot will be undistorted or almost undistorded by the dark field. It's normalised profile can therefore be used to approximate the average de-domification metric.

2. Use the de-domified Bragg peaks to construct the Beanland atlas.

3. Decouple the Bragg peaks from the dark field by dividing them by their Beanland atlas profiles. Parts of the convolution of the average dark-field decoupled Bragg peak with itself can then be calculated by elementwise multiplication of overlapping dark-field decoupled regions. The convolution can then be infilled using the Navier-Stokes equations, allowing the average dark field decoupled Bragg profile to be found from the inverse Fourier transform of the positive square root of the Fourier transform of the convolution.

4. Use the resulting de-domification metric to reconstruct the Beanland atlas.

5. Repeat steps 2-4 until the Pearson product moment correlation coefficient between de-domification metrics converges to a maximum value.

The average de-domification metric will then have been found and any significant differences between overlapping regions be caused by variations in the Bragg profile. These could be constructed using a local convolution; however, it is unlikely that there will be enough data. The approach will therefore be to:

6. Homomorphically warp the mean dedomification metric to minimise differences between overlap

7. Use the homomorphically warped de-domification metrics to construct the Bragg profile corrected Beanland atlas!

Of course, this is just a rough outline of the procedure. I will likely be able to refine or simplify it a bit before implementation. The main changes I am considering are 

* Averaging multiple bright, high autocorrelation spots at the start to get a better estimate for the mean Bragg profile.

* I'm not sure how important the convolution based refinement is. If multiple spots give a good enough initial estimate of the Bragg profile, I may be able move straight to homomorphic warps. I don't like depending on a convolution that may have so few pre-infilling data points.

On a side note, I think "de-domification" makes this whole process sound a lot less serious than it should. I'm also concerned that it might sound anti-mosque. Henceforth, the process will therefore be refered to as "Bragg profile correction". 

09/12/2017
***

I have come to a realisation: A couple of weeks ago I suggested implementing a Bragg peak de-domification procedure. This _is_ necessary because the Beanland atlas is built upon the assumption that spots give flat, not domed, overlapping windows into k space as they are moved around. Fortunately, this domification is easy to correct: I just have to look at the differences between the overlapping regions of spots. This correction must be made before Navier-Stokes homomorphic warp flow corrections because the domification produces extreme dark field distortions that are not subject to the dark field symmetry.  

The domification problem could be largely avoided by only using the central portion of the Bragg spots; however, the application of the de-domification goes further than allowing a larger portion of the spot to be used. In the absence of distortions, the domification is the same for every Bragg peak. Therefore, any change in the domification gives a direct measure of the change in the distortion of the spot beam, which asymmetrically distorts the atlas if it is not corrected. It will be interesting to look at the domifications of each of the different spots on the diffraction patterns to see any variations between spots.

08/12/2017
***

I have implemented a Fourier domain sum of squared differences to register symmetry between and in the k-space surveys. Normally this would not be possible between two images of the same size due to the images not fully overlapping as one image is convolved with the other; however, I have invented a method that linearly maps the incorrect values caused by the lack of overlap to the correct values. The results are excellent: the sum of squared differences registration points often give Pearson normalised product moment correlation coefficients of over 0.8 when there is symmetry. Tomorrow I will start using it to quantify the symmetry of the central spot dark field.

To achieve these results, the surveys are convolved with Gaussians to reduce any edge effects arising from one or more of the spots having a much longer exposure than the other spots. However, I am not happy with this: it unnecessarily reduces the high frequency components in the rest of the image. I am therefore considering convolving the survey with a Laplacian of a Gaussian to reveal the edges and then weigthing the sum of the original survey with the Gaussian blurred survey using this. The concern is that a particularly sharp edge would prevent the weighted mean from being effective. I will therefore take the logarithm of the Laplacian of a Gaussian convolution before using it to weight the mean.

07/12/2017
***

Most of the day was spent teaching. Nevertheless, significant progress has been made on the utility functions. Since phase correlation is unreliable, I tried Gaussian low-pass filtering the images first in case some of the sharper image aquisition artifacts, which I do not remove during routine testing due to time constraints, were not being sufficiently whitened. Strangely, this actually decreased the performance of the registration. Consequently, I had to aquire the OpenCV source code and hack it to extract the phase correlation spectrum; the OpenCV algorithm I was using only profered the registration point. It turns out that the rippling effects in the atlas surveys have a rather periodic phase, resulting in periodic false phase correlation maxima; something that is difficult to avoid as phase correlation is not very sensitive to absolute brightness. I have therefore started implementing a sum of squared differences method in the Fourier domain. Initial results are very promising: there are no false positives and it accurately calculates the registration point. The downside is that it is considerably more computationally expensive: one of the images has to be padded to up to 8 times it's size. Fortunately, individual images are small.

I have also been experimenting with affine and homomorphic warps as the Navier-Stokes affine or homomorphic flow can be used to correct the aberrations. These must be found iteratively using an enhanced correlation coefficent (ECC) or similar method; something that is only possible if the images have been properly registered. Otherwise the ECC won't converge. Fortunately, ECCs can be converged much more quickly for smaller images. The surveys will therefore be divided into small patches of known registration to be warp-corrected independently. The affine or homomorphic warp parameter flows can then each be infilled independently. The question that now needs to be asked is if the warp flows are affine, can I model them with a homomorphic warp flow? I think they can be: affine warps are just a special case of homomorphic warps.

06/12/2017
***
The preprocessing continues... This morning I finished the functions that extract the k space surveys and rotate them so that they are all at the same angle to an OpenCV row going through the brightest spot in the aligned diffraction pattern. This included writing a coupled sorting function to order the relevant surveys indices and their original angles to the brightest spot intersecting rows in the ascending order of those angles taken clockwise from that line so that they can meaningfully be indexed. 

After a morning of preprocessing, I moved on to utility! Besides restructuring and documenting the symmetry extraction function prototypes, I spent most of the afternoon preparing the the symmetry resgistration function. This is the most important utilty function: it will guide the Pearson correlation. The difficulty lies in handling the padding aquired during rotation and incomplete k-space coverage. In an attempt to preserve the data, I tried padding and Hanning the rotated surveys before registering them using phase correlation. However, I was unsatisfied with the results: the non-uniform padding caused the registration to occasionally jitter. A problem that was further exacibated by it not being possible to pad an integer multiple of the image size: the cyclicity of the Fourier transform could not be properly restrained. I have therefore resorted to brute-forcing the extraction of the largest possible paddingless rectangular regions of interest from the rotated surveys. These can be reliably phase correlated without Hanning, which quells registration with the outermost image features, before Pearson product moment correlating the entire surveys around the registration point.

Tomorrow I am teaching; however, I will endeavor to finish the brute force paddingless region of interest extraction and, hopefully, produce some quantitave mirror symmetry product moment correlation. My concern is that if the aberrations are too large, high correlation images may be quantified as low correlation. This is a problem as aberration correction relies on there being at least one detectable symmetry. I think I am going to have to utilise at least some affine survey transformation during symmetry quantification to get around this: I can record the symmetry for whatever affine tranformation produces the highest correlation. As long as the tranform is affine, and any rotations are small, it will not be able to produce false symmetries. Taylor series can be used to navigate the affine transformation Pearson product moment correlation sea. Once the symmetries have been detected, the aberrations can be completely corrected by using the Navier-Stokes equations to infill local affine transformation spaces. The only problem is that it may be necessary to Gaussian blur the warp space(s) to prevent choppiness, possibly adding an additional calculation of the local affine transformation spaces and atlas reconstruction. However, this isn't that big a deal as the hundreds of Fourier tranforms needed to quantify the symmetry will not have to be repeated.

05/12/2017
***

Almost all the Fourier analysis needed to identify the 29 realisable (of the 31 possible) diffraction symmetry groups has been written, as has a large amount of supporting code for affine tranformationa and statistical analysis. The nature of the symmetry is only about 100 lines of code away from being identified from the Pearson normalised product moment correlation coefficents. However, I want to achieve more than that: the atlas can be reduced using its axes of symmetry. Or, following an alternative line of thinking, be filled in to a greater extent using the symmetry. 

Additionally, I suspect that the distortion of the features can be used to correct the aberrations of the microscope using simple locally affine warps. The difficulty lies in the non-locality of the aberration correction. Just warping 2 features so that they match does not mean that they will be scaled correctly in proportion to the surrounding atlas. Indeed, even if 2 features do match, that doesn't mean that they do not need to be warped. Fortunately, I have already used the Navier-Stokes equations to infill and remove the diffuse electron background from the Bragg peaks. I can also use the Navier-Stokes equations to infill the warp space.

The applicability of Pearson's coefficient is remarkable: it allows the strengths of the various possible symmetries to be compared on a quantitative basis, independent of any scaling or offset of the k-space surveys intensities. At the moment, all possible symmetry comparisons are made; however, this can be quite intensive. For instance, by the Hockey-Stick identity, comparing 6 different k-space surveys against each other for mirror symmetry in every possible way requires 6x5+5x4+... = 70 comparisons. Each one of those comparisons requires 3 Fourier transfoms (phase correlation) in addition to the relevant affine transformation. Therefore, in the future, depending on the quality of the dataset, the number of comparisons could be reduced. 3 comparisons, at a minimum, can be used to fulfill the most demanding Pearson coefficient calculations (for more than 2 surveys).

04/12/2017
***

I have added Fast Marching Method and no infilling options, in addition to the Navier-Stokes infilling method, to remove the diffuse electron background. During development I will be working without diffuse background subtraction as it is really slow. Unsurprisingly so when you consider the how big the masked Bragg peak regions are: isophotes and gradient vectors have to be Navier-Stokes extrapolated all the way across the masked Bragg peaks.

The next step is to identify the atlas symmetry. I have devised and am implementing the following algorithm to quantify the atlas symmetry: Identify the number of spots that are nearest to and equidistant from the brightest spot of the aligned diffraction pattern. Now, look at all the possible combinations of rotation and reflection. Both of the surveys relative to each other and in the surveys themselves. Each of these symmetries is quantified by performing its affine transformation, phase correlating the affinely transformed image with its partner and then calculating the Pearson normalised product moment correlation coefficient at the point of highest phase correlation. Pearson's normalised product moment correlation coefficent is used because it is independent of the scaling and offset of either of the 2 images being compared. It's my favorite statistic. 