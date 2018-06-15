## Overview
Under project settings >> advanced you will find a section for **"Screenshot modification"** This guide will use a live example to explain the options for "Crop element".

![Crop element](https://raw.githubusercontent.com/makehero/Trakr/master/assets/crop_element.png)

## To start
We have created a project to capture the screenshot on the contact page of a website as you can see below. However, on this screenshot, we really wanted to focus on testing and monitoring just the contact form and ignore everything else on the page in order to minimize the false positives on the page.

![Contact page](https://raw.githubusercontent.com/makehero/Trakr/master/assets/contact_page.png)

### Find the element you would like to crop
In order to find the element that you want to crop, you can use the "Inspect elements" feature on google chrome/firefox or other web browsers to find the element's CSS class or ID in order for us. 

In this case, the CSS class of the contact form is "**.marketo-contact**", let's put that value into the configuration:

![Crop element (value)](https://raw.githubusercontent.com/makehero/Trakr/master/assets/crop_element_value.png)

### Create screenshot collection
Now when you create screenshot collecitons, it automatically crops the screenshot to the element you have specified.

![Cropped form](https://raw.githubusercontent.com/makehero/Trakr/master/assets/cropped_contact_form.png)