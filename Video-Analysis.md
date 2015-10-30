### Output of the Program
It will return a csv/JSON(will be decided ASAP) of the `RedX`, `GreenX`, and `BlueX` of each ROI. 

The values will be taken from the average of each ROI (e.g. the RedX of the right cheek is the average RedX of all of the pixels of the right cheek).

It is still undecided whether there will be a measurement for each frame, or whether the the values should be averaged over the period of time (only one RedX etc.)

## Pieces from Papers About to Detecting Color Change in People's Faces

### [Remote Heart Rate Measurement From Face Videos Under Realistic Situations](http://www.cv-foundation.org/openaccess/content_cvpr_2014/papers/Li_Remote_Heart_Rate_2014_CVPR_paper.pdf)

Recently, some investigations [2, 10, 12, 13] have shown
that HR can be measured from face videos under well controlled
laboratory conditions. But in realistic situations the
4321
task is more difficult because many factors could contaminate
the pulse signal measured from face area. For example,
in a HCI scenario of video watching or game playing,
both environmental illumination variations and subjects’
motions can be expected to affect the gray value of
the face region. Illumination variations include all forms of
noise caused by the change of environment, like the blink
of indoor lights, the flash of reflected light from a computer
screen and the inner noise of the digital camera.

**We propose a framework to reduce the impact
of afore-mentioned interferences for remote HR measurement.
We use face tracking to solve the problem of rigid
head movements; and use the green value of background as
a reference to reduce the interference of illumination variations;
then segment and shear the signal to reduce the noise
caused by sudden non-rigid movements. We demonstrate
that our method can significantly reduce the impact of aforementioned
interferences and increase the accuracy of HR
measurement under realistic HCI situations.**

Many
past works that attempt for remote heart rate monitoring include
the use of photoplethysmography (PPG). The
blood volume of micro-vascular all over the body changes
together with cardiac pulse.


***this mentions the paper below:*** 
several papers proposed color-based
methods for remote HR measurement using ordinary commercial
cameras . Poh et al. explored
the possibility to measure HR from face videos recorded
by a web-cam

A motion-based method was proposed by Balakrishnan
et al. recently. Balakrishnan et al. tracked subtle head
oscillations caused by cardiovascular circulation, and used
PCA to extract the pulse signal from the trajectories of multiple
tracked feature points. The method achieved promising
performance on their self-collected videos. Since the
method relies on motion tracking, subjects must avoid voluntary
movement in their experiment. Balakrishnan et al.
indicated that measuring HR on moving subjects would be
a valuable future direction

#### Method
1. We need to get the ROI which
includes the raw pulse signal from the face video, and deal
with the problem of rigid head movement. (track the face)

*  The average
green value of the ROI in each frame is computed as
the raw pulse signal

*  Normalized Least Mean Squares
(NLMS) filter is employed to find the optimized coef-
ficient of the model. The aim of the third step is to reduce
interferences caused by sudden non-rigid motions. We divide
the pulse signal into segments and discard segments
contaminated by sudden non-rigid movements.

*  Several temporal filters are applied for excluding powers
of frequencies that are out of HR range, and Welch’s
power spectral density estimation method [22] is employed
to estimate the HR frequency. Details of each step are explained
more in the paper.

---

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

---