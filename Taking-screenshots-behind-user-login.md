## Overview
Trakr provides limited, experimental capability for taking a webpage screenshots behind a user login. This is useful if the URLs, web pages you are trying to test requires a user login. Please note that this is different from [Basic authentication](https://github.com/makehero/Trakr/wiki/Basic-authentication-support).

## User login support
User login feature is currently available for the following website platforms, we look to add support for more platforms in the future. Please let us know if you need user login support for a particular website platform.

* Drupal 7.x
* Drupal 8.x
* Wordpress 4.x

Also please be aware that the user login support only works for **STANDARD** login screens for these systems. If you have a customized user login system for those systems the user login feature might not work! Example of customized user login system includes:

* 2 factor authentication
* Social login (facebook, google) only
* Single-sign-on (SSO)

We look to provide more robust support for customized user login system in the future.

An example of a standard Drupal 8.x login screen might look like below:

![Standard Drupal 8 login screen](https://raw.githubusercontent.com/makehero/Trakr/master/assets/d8_login_standard.png)

## Set up user login in your project

Setting up user login under your project is pretty easy, just go to the "Environments" tab and select from one of the supported website type:

![Configure login type](https://raw.githubusercontent.com/makehero/Trakr/master/assets/login_config.gif)

Now whenever you are creating a new screenshot collection, the platform will prompt you to enter username/password for the website environment:

![Create screenshot collection](https://raw.githubusercontent.com/makehero/Trakr/master/assets/create_screenshot.gif)



