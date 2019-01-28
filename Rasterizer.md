## Desiderata

The rasterizer should be:

- Differentiable
- Equalized (i.e. solves the density problem, described below).
- Fast

## Density Problem

![Equation for a Bezier curve](https://scontent-iad3-1.xx.fbcdn.net/v/t1.15752-9/50399574_343987236423237_4726179560092073984_n.png?_nc_cat=103&_nc_ht=scontent-iad3-1.xx&oh=0a88319125a9f728e48888183a45cf34&oe=5CCEC9C1)

The `base` rasterization method takes a `linspace` for `t`, shoves it through the `B(t)` function and we get a bunch of pixel coordinates out, which we can graph.

The problem is that, just because we feed in a `linspace`, doesn't mean we get a `linspace` out.

Rasterized using `base`    | Rasterized using `shrunk`
:-------------------------:|:-------------------------:
![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/50870629_2299120850119000_5789873346757787648_n.png?_nc_cat=101&_nc_ht=scontent-lga3-1.xx&oh=f6017e7b1bf2625bffb91fd970997649&oe=5CFA9487) | ![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/50408644_578695002598029_20346844924084224_n.png?_nc_cat=100&_nc_ht=scontent-lga3-1.xx&oh=c3ba8079e1a0b14eface6f4e3b07a325&oe=5CFED90C)

This image is the same vector glyph (i.e. the same control points) but rastered using the "base" and "shrunk" methods. Now, for the "base" raster you can actually count how many "dense" bits there are: it looks like 3 or 4. So the discriminator can infer that there are 3 or 4 Bezier curves.

Now, suppose that for a capital A, the average number of Bezier curves is 32. i.e. most designers use 32 Beziers to define a capital A. Separately, suppose that we, the fontbakers, allow all our glyphs to be generated with 256 Beziers (which is certainly something we may do).

The discriminator will just need to _count_ the number of dense blobs, and it can tell whether its real, or if we generated it. So the generator won't learn to generate things that look like capital A's, it'll just writhe around in stupidity because no shape can conceal the number of dense regions.

## Solution to Density Problem: Equalization/Speed Scaling

![](https://scontent-iad3-1.xx.fbcdn.net/v/t1.15752-9/50949596_2282608351763342_6345156070591168512_n.png?_nc_cat=104&_nc_ht=scontent-iad3-1.xx&oh=10d8660463a5fb7ef7be9380c8e14bab&oe=5CFA1261)