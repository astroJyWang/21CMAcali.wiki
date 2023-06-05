# 21CMA data (2013-07-30) calibration with the 21CMAcali pipeline

we go through a standard calibration with aoflagger, CASA, and wsclean;

then follow the KillMS+DDFacet example 

https://github.com/cyriltasse/DDFacet/wiki/Creating-a-MeerKAT-DD-corrected-intrinsic-flux-image-with-DDF-kMS

## 1. A temporary result  

### 1.1 Full image

left: direction-independent (DI), right: direction-dependent (DD)

![ds9](https://user-images.githubusercontent.com/29279462/216894834-a2059107-b63e-4e10-b026-c85e4bcac86a.png)

### 1.2 zoom in

![ds9_1](https://user-images.githubusercontent.com/29279462/216894881-b80b620c-a82c-4ab8-ae42-db7c97df003a.png)
![ds9_2](https://user-images.githubusercontent.com/29279462/216894897-24bcdd89-84b3-450e-b6ec-a53a9f01e05d.png)

## 2. Beam model added version

### 2.1 beam model

21CMAbeam_6144_6400_bin64_xx_re.fits

![beam](https://github.com/astroJyWang/21CMAcali/assets/29279462/953d23cd-303b-40b5-bdb6-36aa212b7ba4)


### 2.2 Full image

we have apparent flux and intrinsic flux images

upper  left: DI app; upper  right: DI int;

bottom left: DD app; bottom right: DD int.

![ds9](https://github.com/astroJyWang/21CMAcali/assets/29279462/ac00b435-113f-49e0-be2b-240613a687c5)

### 2.3 DD images comparison

left: DD app; right: DD int

![ds9_5deg](https://github.com/astroJyWang/21CMAcali/assets/29279462/f5c2acff-cd49-4074-897a-e0e4b2174539)

### 2.4 zoom in

![ds9_zoom_in1](https://github.com/astroJyWang/21CMAcali/assets/29279462/8f61ce6f-3d6f-4c73-a6da-fe9d2ca18524)

![ds9_zoom_in2](https://github.com/astroJyWang/21CMAcali/assets/29279462/b2b19a4c-dbff-41b3-bcd7-47bd0c87b7b1)
