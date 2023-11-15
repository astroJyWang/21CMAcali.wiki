# 21CMA data (2013-07-30) calibration with the 21CMAcali pipeline

![21CMAcali_pipe_en](https://github.com/astroJyWang/21CMAcali/assets/29279462/f234e525-1cd6-4f1d-b4f9-d147dead6e76)

We go through a standard calibration with aoflagger, CASA, and wsclean;

Then follow the KillMS+DDFacet example 

https://github.com/cyriltasse/DDFacet/wiki/Creating-a-MeerKAT-DD-corrected-intrinsic-flux-image-with-DDF-kMS

If you can't open the above link, try this similar one instead

https://github.com/saopicc/DDFacet/wiki/Creating-a-MeerKAT-DD-corrected-intrinsic-flux-image-with-DDF-kMS
## 1. Temporary Result

### 1.1 How the sky is tesseled

<img src="https://github.com/astroJyWang/21CMAcali/assets/29279462/fd3c3de6-8deb-44e0-995e-cf233f6e6b75" width=70% height=70%>

### 1.2 Beam model

21CMAbeam_6144_6400_bin64_xx_re.fits

<img src="https://github.com/astroJyWang/21CMAcali/assets/29279462/5ac4aa3b-2e27-4814-aa10-aff3f4e8ddec" width=70% height=70%>

### 1.3 Full image

We have apparent flux and intrinsic flux images

upper  left: DI app; upper  right: DI int;

bottom left: DD app; bottom right: DD int.

![all4](https://github.com/astroJyWang/21CMAcali/assets/29279462/135ccbe7-6b10-46a6-98b2-7060b19e68cd)

### 1.4 DI/DD images comparison

left: DI int; right: DD int

![int2](https://github.com/astroJyWang/21CMAcali/assets/29279462/a673ac06-e84a-4758-8ad3-928308b3e386)

### 1.5 zoom in

![int2_zoomin1](https://github.com/astroJyWang/21CMAcali/assets/29279462/693fad43-9664-4ecc-a591-63735e805fca)
![int2_zoomin2](https://github.com/astroJyWang/21CMAcali/assets/29279462/9716968a-a49b-42f3-927f-cbeb69214af3)

## 0. the OLD version

### 0.1 Full image

left: direction-independent (DI), right: direction-dependent (DD)

![ds9](https://user-images.githubusercontent.com/29279462/216894834-a2059107-b63e-4e10-b026-c85e4bcac86a.png)

### 0.2 zoom in

![ds9_1](https://user-images.githubusercontent.com/29279462/216894881-b80b620c-a82c-4ab8-ae42-db7c97df003a.png)
![ds9_2](https://user-images.githubusercontent.com/29279462/216894897-24bcdd89-84b3-450e-b6ec-a53a9f01e05d.png)
