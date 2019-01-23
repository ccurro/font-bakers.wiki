## "Density" Problem

![Equation for a Bezier curve](https://scontent-iad3-1.xx.fbcdn.net/v/t1.15752-9/50399574_343987236423237_4726179560092073984_n.png?_nc_cat=103&_nc_ht=scontent-iad3-1.xx&oh=0a88319125a9f728e48888183a45cf34&oe=5CCEC9C1)

The `base` rasterization method takes a `linspace` for `t`, shoves it through the `B(t)` function and we get a bunch of pixel coordinates out, which we can graph.

The problem is that, just because we feed in a `linspace`, doesn't mean we get a `linspace` out.

Rasterized using `base`    | Rasterized using `shrunk`
:-------------------------:|:-------------------------:
![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/50705142_373816283405210_165669606004883456_n.png?_nc_cat=105&_nc_ht=scontent-lga3-1.xx&oh=50f7359c781003145b9c758d33a72860&oe=5CB39434) | ![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/50734545_1108503592643641_1597350980796547072_n.png?_nc_cat=108&_nc_ht=scontent-lga3-1.xx&oh=6dd53d56c34a2de127f96777d2608b74&oe=5CBCED6B)

This image is the same vector glyph (i.e. the same control points) but rastered using the "base" and "shrunk" methods. Now, for the "base" raster you can actually count how many "dense" bits there are: it looks like 3 or 4. So the discriminator can infer that there are 3 or 4 Bezier curves.

Now, suppose that for a capital A, the average number of Bezier curves is 32. i.e. most designers use 32 Beziers to define a capital A. Separately, suppose that we, the fontbakers, allow all our glyphs to be generated with 256 Beziers (which is certainly something we may do).

The discriminator will just need to _count_ the number of dense blobs, and it can tell whether its real, or if we generated it. So the generator won't learn to generate things that look like capital A's, it'll just writhe around in stupidity because no shape can conceal the number of dense regions.