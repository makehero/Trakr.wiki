## Overview
Under project settings >> advanced you will find a section for **"Screenshot modification"** This guide will use a live example to explain the options for "Remove elements" and "Mask elements".

![Advanced project settings](https://raw.githubusercontent.com/makehero/Trakr/master/assets/project_advanced_modify.png)

## To start
We have created a project to capture the screenshot for the home page of a website. As you can see below, for a first time visitor, the website presents an email sign-up overlay box. This is unhelpful in terms of a visual overview of the page.

![Email Signup overlay](https://raw.githubusercontent.com/makehero/Trakr/master/assets/overlay.png)

This is where "Remove elements" option comes in.

## Remove elements
You will be able to use [CSS selectors](https://www.w3schools.com/cssref/css_selectors.asp) to specify elements to be removed from the screenshot being captured. In this case the overlay with the email sign-up box. Upon close inspection of the HTML markup, we can target the overlay element with the following CSS selector `div.popupS-open`. 

![Remove elements](https://raw.githubusercontent.com/makehero/Trakr/master/assets/remove_elements.png)

As the result, the screenshot will be taken without the overlay now.

![No overlay](https://raw.githubusercontent.com/makehero/Trakr/master/assets/non-overlay.png)

## Mask elements
If you had paid close attention to the screenshot captured above, the website also has a number of advertising banners on the page. Generally speaking, advertising banners should be excluded from testing because they will rotate as well as providing false positive changes in our comparisons.

![Advertising banner](https://raw.githubusercontent.com/makehero/Trakr/master/assets/ads.png)

We can use the "Remove elements" option to remove the advertising banner, however, for example, purposes let's look at "Masking elements".

![Mask elements](https://raw.githubusercontent.com/makehero/Trakr/master/assets/mask_elements.png)

Masking elements do not remove the elements from the screenshot completely. It simply adds a "mask" so that they will not be taken into consideration when we perform image comparison. In this case, after inspecting the element, we can apply the CSS selector `.box-ad` to mask all of the advertising banner areas on the page.

![Masked Ads](https://raw.githubusercontent.com/makehero/Trakr/master/assets/ad_blocked.png)

As you can see, now the advertising banner area now has a mask applied to it, therefore it is excluded from the image comparison.