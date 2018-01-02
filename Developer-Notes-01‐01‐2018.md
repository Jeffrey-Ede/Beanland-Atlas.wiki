02/01/2018
***

I took the day off to relax. At least, inasmuch as I was able to stop thinking about the tilted ellipsoid reconstruction. I have concluded that implicit reconstruction is possible and that it is trivialised by breaking the reconstruction up into steps:

1. Use symmetry to calculate the affine transform needed to circularise the central spot. This should be near identity as this is already attempted experimentally by stigmatising the beams. This will sphericalise the ellipsoid. 

2. It is known that a sphere can be projected onto a cylindrical surface: this is the trick used in traditional atlas construction. In the small detector limit, the cylinderical surface is approximately flat and the previous affine transform has positioned the central spot center on the equator. The whole image can therefore be transformed to the normal perspective by shrinking a rectangle centred on the central spot to a smaller rectangle. The ratios of the larger rectangle to the smaller rectangle's can be found from the eccentricities of the ellipses.

3. Rescale all the images so that the spots are the same size.

It is notated that outside the small detector limit, the cylindrical surface can no longer be approximated to be flat. This can be corrected for by calculating the radius of the sphere from the spot separations and therefore from the centers of the ellipses. Once the radius of the sphere is known, the curvature of the cylindrical surface can be calculated and the perspective can therefore be rotated about the sphere the align the images. However, 

01/01/2018
***

Ellipse points are now extracted by rotating the conic to get rid of the rectangular xy term and then rotating back to the original ellipse. I have started implementing the homographic perpective transform. This is not difficult once I know where the points of the ellipses map to. However, this is being complicated by ellipses at different distances from the central spot having different sizes. I therefore either need to set up a set of spot-size-independent simultaneous equations or calculate the nonrmal incidence spherical homography ratios between ellipse sizes to construct the tilted ellipsoid inciding the detector.

It is possible to skirt direct calculation of the tilted ellipsoid by just using the centers of the spots. However, I'm not confident that this will adequately constrain the homography if a small number of spots are being fitted: several parameters are required to describe a tilted ellipsoid. It is also not possible to integrate to the tilted ellipsoid using the ellipse gradients as these would be underestimates and generate an ellipsoid that is too spherical. Consequently, I am considering adding simultaneous equations directly imposing the circularity of the spots and the correct distances between them. Intuitively, this is enough to constrain the homography; however, the correct sizes of the spots in the new perspective still may need to be determined. I doubt that is possible to do robustly so the question then becomes whether or not constraining spots at equidistances from the central spot to have the same size is sufficient. 