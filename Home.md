# About

This repo contains an implementation of the (__fantastic__) salt and pepper noise removal algorithm proposed by __(P. Syamala Jayasree et al.,  2013)__
# Example
Consider the following image:
![cat](https://github.com/HelgeffegleH/snp/blob/master/wikiImages/cat_profile_196806.jpg)

Converting it to a greyscale image, we get,
![grey](https://github.com/HelgeffegleH/snp/blob/master/wikiImages/I.bmp)

Next we introduce salt and pepper noise to the greyscale image. Salt and pepper noise is defined as pixels fully black (pepper) and fully white (salt).

## Case 1

Image distorted by `75` percent noise. That is 75 percent of pixel data lost. The human eye can easily percive the origanl image.

![75 noise](https://github.com/HelgeffegleH/snp/blob/master/wikiImages/Isnp_75_noise.bmp "75 % noise")

Image restored by `snp()`:

![75 noise restored](https://github.com/HelgeffegleH/snp/blob/master/wikiImages/Ires_75_noise.bmp "Restored from 75 noise")

## Case 2


Image distorted by `95` percent noise. That is 95 percent of pixel data lost. It is not easy to see the original image.

![95 noise](https://github.com/HelgeffegleH/snp/blob/master/wikiImages/Isnp_95_noise.bmp "95 % noise")

Image restored by `snp()`:

![95 noise restored](https://github.com/HelgeffegleH/snp/blob/master/wikiImages/Ires_95_noise.bmp "Restored from 95 noise")

# Results

The [Peak signal-to-noise-ratio](https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio "Visit wikipedia") for case 1 is `28.9179` dB and `26.6921` dB for case 2.

# Note

All images are available to be viewed in full scale, via the `wikiImages` folder. An example file is available for reproducing the result.

# Reference
* __P. Syamala JayasreeParu RajPradeep KumarRajesh SiddavatamEmail authorS. P. Ghrera, Signal, Image and Video Processing
November 2013, Volume 7, Issue 6, pp 1145–1157, A fast novel algorithm for salt and pepper image noise cancellation using cardinal B-splines__

# Links

Abstract and preview of the referenced paper is available at [springer.com](https://link.springer.com/article/10.1007/s11760-012-0368-3 "Visit springer.com").
