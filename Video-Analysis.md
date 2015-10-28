# Video Analysis

### Output of the Program
It will return a csv/JSON(will be decided ASAP) of the `RedX`, `GreenX`, and `BlueX` of each ROI. 

The values will be taken from the average of each ROI (e.g. the RedX of the right cheek is the average RedX of all of the pixels of the right cheek).

It is still undecided whether there will be a measurement for each frame, or whether the the values should be averaged over the period of time (only one RedX etc.)

## Pieces from Papers About to Detecting Color Change in People's Faces

### [Color Analysis of Facial Skin: Detection of Emotional State](http://www.cs.utep.edu/ofuentes/papers/emotionSkin_final.pdf)

Different levels of hemoglobin and its oxygenation
generate different skin color hues: colors range
from blue to yellow depending on the levels of hemoglobin,
and green to read depending on oxygenation.

Another example,
when a person experiences embarrassment, the skin
appears more reddish

We focused on 3 regions of interest (ROIs) to analyze
the skin color of the face; corresponding to the forehead
and both cheeks. To keep track of the ROIs along the entire
video, we used the facial feature detector and tracker
proposed by [Saragih et al. [16]](https://github.com/kylemcdonald/FaceTracker). Their tracker is able to
detect and track the location of the eyes, eyebrows, nose,
mouth and face contour as shown in Figure 3. We kept always
the same relative location of the ROIs along the entire
video based on the location of the face components.

The indices are
based on a color opponent model where each index represents
how far the color of interest is to the other color components.
The indices are computed using equations 1, 2 and
3 for the Red, Green and blue indices respectively, where p
is each pixel in a ROI and R, G and B the red, green and
blue component of each pixel respectively:
```
RedX(p) = 2pR − pG − pB (1)
GreenX(p) = 2pG − pR − pB (2)
BlueX(p) = 2pB − pR − pG (3)
```

For each ROI, we processed each pixel using equations
1, 2 and 3 and computed the mean value

We resampled
the frame rate from 30 fps to 3 fps to reduce the noise caused
by the subject movements, and also to reduce the size of the
training data
