Trakr provides the ability to take screenshots of websites with "basic authentication"

## What is basic authentication

Basic authentication is the simplest way a server can implement access controls for web pages or other resources without the need for cookies, session identifiers, or login pages. It simply uses standard authentication fields in the HTTP header to perform authentication check.

## How do I know if the website I'm taking screenshots uses basic authentication?

Normally, if you are accessing a web resource that requires basic authentication, the browser will prompt you with the something that may look like:

![Chrome](https://raw.githubusercontent.com/makehero/Trakr/master/assets/chrome_prompt.png)

![Firefox](https://raw.githubusercontent.com/makehero/Trakr/master/assets/firefox_prompt.png)

## Common scenarios for basic authentication

1. A website in development or staging environment where users need access without the site being crawled by search engines or other prying eyes.

2. Internal (low importance) resources that need to be accessible by a group of people.

## Configure basic authentication in Trakr

Under project settings >> environments you will find "basic authentication" which allows you to enter the authentication credentials for the given environment. 

![Basic Authentication](https://raw.githubusercontent.com/makehero/Trakr/master/assets/basic_authentication.png)

## Common misconfiguration 

If you attempt to take a screenshot of a website that requires basic authentication but does not supply it in your project settings, you may see a screenshot that looks like the following:
 
![Access denied](https://raw.githubusercontent.com/makehero/Trakr/master/assets/basic_auth_denied.png)
