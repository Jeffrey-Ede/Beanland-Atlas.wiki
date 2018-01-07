07/01/2018
***

I have continued making minor corrections to the cubic Bezier profiling code. There are no longer any indexing errors; however, some of the intensity ratios seem a bit off so I am still testing the code. 

06/01/2018
***

I have tested most of the c++ cubic Bezier profiling code. There is still an indexing error that I have to correct; however, other than that, everthing seems to be working.

05/01/2018
***

I have devised a method to construct monotonically decreasing Bezier curves by coupling their explicit parametric x and y equations to constrain the relative positions of their control points. Additional bounding constraints are then imposed using a trust region algorithm. I have implemented Matlab functions that takes ratios of the parametric y equations and uses them to construct the overconstrained system of simultaneous equations needed to construct the condenser lens profile. It is now just a matter of converting the Matlab code into c++ functionality.

04/01/2018
***

This morning and early afternoon were spent reading; considering the best way to determing the condenser lens profile. The profile will be found from the ratio of overlapping spot intensities. It must be symmetric about its center, monotonically decrease with radius and have a gradient that monotonically decreases with radius. To fulfill these criteria I have decided to fit a constrained cubic Bezier curve. However, constrained non-linear regression is time-consuming in C++ without introducing esoteric external dependencies: libraries like Eigen require at least some step by step input. Consequently, I have decided to write the regression in Matlab, then transfer it to C++. I've extracted the data needed to perform the regression and am working on this now.

03/01/2018
***

This morning I wrote a utility function that finds the direction of elongations using the inverse square law. The rest of the day has so far being spent thinking about whether the stereographic transform is necessary. It is not clear whether or not it is necessary to accurately compare the separate surveys. Intuitively, I think it is: for instance, I would be surprised if the radial outwards symmetries held in the presence of significant curvature. As I'm unsure I'm going to move onto condenser lens and possibly aberration corrections, then come back to this once I've checked the relevant equations.

02/01/2018
***

I took the day off to relax. At least, inasmuch as I was able to stop thinking about the tilted ellipsoid reconstruction. I have concluded that implicit reconstruction is possible and that it is trivialised by breaking the reconstruction up into steps:

1. Use symmetry to calculate the affine transform needed to circularise the central spot. This should be near identity as this is already attempted experimentally by stigmatising the beams. This will sphericalise the ellipsoid. 

2. It is known that a sphere can be projected onto a cylindrical surface: this is the trick used in traditional atlas construction. In the small detector limit, the cylinderical surface is approximately flat and the previous affine transform has positioned the central spot center on the equator. The whole image can therefore be transformed to the normal perspective by stereographic transform.

3. Rescale all the images so that the spots are the appropriate sizes.

It is notated that outside the small detector limit, the cylindrical surface can no longer be approximated to be flat. This can be corrected for by calculating the radius of the sphere from the spot separations and therefore from the centers of the ellipses. Once the radius of the sphere is known, the curvature of the cylindrical surface can be calculated and the perspective can therefore be rotated about the sphere the align the images.

01/01/2018
***

Ellipse points are now extracted by rotating the conic to get rid of the rectangular xy term and then rotating back to the original ellipse. I have started implementing the homographic perpective transform. This is not difficult once I know where the points of the ellipses map to. However, this is being complicated by ellipses at different distances from the central spot having different sizes. I therefore either need to set up a set of spot-size-independent simultaneous equations or calculate the nonrmal incidence spherical homography ratios between ellipse sizes to construct the tilted ellipsoid inciding the detector.

It is possible to skirt direct calculation of the tilted ellipsoid by just using the centers of the spots. However, I'm not confident that this will adequately constrain the homography if a small number of spots are being fitted: several parameters are required to describe a tilted ellipsoid. It is also not possible to integrate to the tilted ellipsoid using the ellipse gradients as these would be underestimates and generate an ellipsoid that is too spherical. Consequently, I am considering adding simultaneous equations directly imposing the circularity of the spots and the correct distances between them. Intuitively, this is enough to constrain the homography; however, the correct sizes of the spots in the new perspective still may need to be determined. I doubt that is possible to do robustly so the question then becomes whether or not constraining spots at equidistances from the central spot to have the same size is sufficient. 