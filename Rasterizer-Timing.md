These are the current times for the rasterizer as a layer in a sequential model. These times were for one back propagation, 70 glyphs, 64x64 resolution, and 32 steps. These are not averaged times, the next step will be to average over 100 samples. 


| Method        | CPU           | GPU   |
| ------------- |-------------:| -----:|
| base          |5.299 s  |1.245 s |
| half-base      | N/A     |   1.125 s |
| batched base |      |     |
| batched half-base | | |