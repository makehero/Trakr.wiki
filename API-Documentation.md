# RESTful APIs

There are a number of API methods available to interact with Trakr. We are continuing to develop the API to make it as flexible as possible to fit all needs.

## Access the API

In order to access the API, you will need to generate an API key which you can find on your user account page.  API endpoints are available through various request methods below.

## API endpoints

When you access each of the API method, please make sure you include your API key (x-api-key) in the request header in order to authenticate yourself. The response for the API will be a JSON message that looks like:

`{"status": "status_message", "result": "message or result set"}`

There are only two status message:
* success
* error

If the API returns data, it will be encapsulated in the "result" element.

### Retrieve the status of a screenshot collection or comparison
This API call will provide the status of a screenshot collection or comparison and let the caller know if the task is complete (or in progress) and in case of the comparison, the amount of difference found.

**Endpoint:** /api/v1/status/[id] 

**Request method:** GET

**Method arguments:**
* id (required) - the numeric id of the screenshot collection or comparison

**Example:**
`curl --header 'x-api-key: cf160643934c3628fc736f7f6f124f35' --request GET https://app.trakr.tech/api/v1/status/1234`

***

### Get all comparisons for a project
This API call will retrieve all of the comparisons for a project and some high-level information

**Endpoint:** /api/v1/project/[id]/get_comparisons 

**Request method:** GET/POST

**Method arguments:**
* id (required) - the numeric id of the project. 

**Example:**
`curl --header 'x-api-key: cf160643934c3628fc736f7f6f124f35' --request GET https://app.trakr.tech/api/v1/project/41/get_comparisons`

**Example result**
`{"status":"success","result":[{"id":112,"score":100,"progress":{"done":"1","total":"1"}},{"id":114,"score":100,"progress":{"done":"1","total":"1"}},{"id":117,"score":100,"progress":{"done":"1","total":"1"}}]}`

The result set is a nested JSON with the following attributes:
* id - the comparison id
* score - relative score (based on 100) of items changed in that comparison, for example, if there are 10 items and 8 had changes detected, the score will be 80.
* progress - the number of items in the comparison and the overall status 

***

### Delete an object in Trakr
This API call will delete an object in Trakr

**Endpoint:** /api/v1/delete/[object_type]/[id]

**Request method:** GET

**Method arguments:**
* object_type (required) - The type of object. the value can be: screenshot, comparison, project
* id (required) - the numeric id of the object.

**Example:**
`curl --header 'x-api-key: cf160643934c3628fc736f7f6f124f35' --request GET https://app.trakr.tech/api/v1/delete/screenshot/123`

***

### Create a new screenshot collection
This API call will create a screenshot collection in an existing project on the platform. The API caller user must be the owner of the project or have access to create screenshot collection in the project.

**Endpoint:** /api/v1/project/[id]/screenshot 

**Request method:** POST

**Method arguments:**
* id (required) - the numeric id of the project.
* environment (optional) - the project (website) environment, accepted values are: production|staging|development. If this is not passed int it will default to the production environment. This argument is passed in as part of the POST data.
* title (optional) - Specify the screenshot collection title.
* username (optional) - Enter the username associated with this website environment if applicable. [(Learn more)](https://github.com/makehero/Trakr/wiki/Taking-screenshots-behind-user-login)
* password (optional) - Enter the password associated with this website environment if applicable. [(Learn more)](https://github.com/makehero/Trakr/wiki/Taking-screenshots-behind-user-login)

**Special note**

If you have configured the project environment with user login, then the username and password arguments become required in the API call.


**Example:**
`curl --header 'x-api-key: cf160643934c3628fc736f7f6f124f35' --request POST https://app.trakr.tech/api/v1/project/41/screenshot --data '{"environment":"production", "title": "post update (July 30)"}'`

***

### Compare with the last screenshot collection (In the same environment)
This API call will create a new screenshot collection (in the specified environment) and then compare with the last screenshot collection created in the project. If there is no previous screenshot collection in the project, it will simply create a new screenshot collection.

**Endpoint:** /api/v1/project/[id]/compare_self 

**Request method:** POST

**Method arguments:**
* id (required) - the numeric id of the project. 
* environment (optional) - the project (website) environment, accepted values are: production|staging|development. If this is not passed int it will default to the production environment. This argument is passed in as part of the POST data.
* username (optional) - Enter the username associated with this website environment if applicable. [(Learn more)](https://github.com/makehero/Trakr/wiki/Taking-screenshots-behind-user-login)
* password (optional) - Enter the password associated with this website environment if applicable. [(Learn more)](https://github.com/makehero/Trakr/wiki/Taking-screenshots-behind-user-login)

**Special note**

If you have configured the project environment with user login, then the username and password arguments become required in the API call.

**Example:**
`curl --header 'x-api-key: cf160643934c3628fc736f7f6f124f35' --request POST https://app.trakr.tech/api/v1/project/41/compare_self --data '{"environment":"development"}'`


***

### Compare between 2 pre-defined environments (For example, production vs. staging)
This API call will compare the latest screenshot collections in the given environments. If there is no screenshot collection available, it will create them first.

**Endpoint:** /api/v1/project/[id]/compare_environments 

**Request method:** POST

**Method arguments:**
* id (required) - the numeric id of the project. 
* environment1 (required) - the project (website) environment, accepted values are: production|staging|development.This argument is passed in as part of the POST data.
* environment2 (required) - the project (website) environment, accepted values are: production|staging|development.This argument is passed in as part of the POST data.
* username1 (optional) - Enter the username associated with this project environment1 if applicable. [(Learn more)](https://github.com/makehero/Trakr/wiki/Taking-screenshots-behind-user-login)
* password1 (optional) - Enter the password associated with this project environment1 if applicable. [(Learn more)](https://github.com/makehero/Trakr/wiki/Taking-screenshots-behind-user-login)
* username2 (optional) - Enter the username associated with this website environment2 if applicable. [(Learn more)](https://github.com/makehero/Trakr/wiki/Taking-screenshots-behind-user-login)
* password2 (optional) - Enter the password associated with this website environment2 if applicable. [(Learn more)](https://github.com/makehero/Trakr/wiki/Taking-screenshots-behind-user-login)

**Special note**

If you have configured the one of the project environment with user login, then the username(1 or 2) and password(1 or 2) arguments become required in the API call.

**Example:**
`curl --header 'x-api-key: cf160643934c3628fc736f7f6f124f35' --request POST https://app.trakr.tech/api/v1/project/41/compare_environments --data '{"environment1":"production", "environment2":"staging"}'`

***

### Perform a quick comparison
This API call will quickly perform comparisons for 2 URLs. This method is useful when you are trying to compare between different "build" in a continuous integration, continuous deployment environment.Please note that your custom environment **SHOULD** contain the same path/URIs as your other environments setup on the project.

**Endpoint:** /api/v1/project/[id]/compare_custom 

**Request method:** POST

**Method arguments:**
* id (required) - the numeric id of the project. 
* url1 (required) - A valid URL (base URL), for example (https://build154.example.com). This argument is passed in as part of the POST data.
* url2 (required) - A valid URL (base URL), for example (https://build155.example.com). This argument is passed in as part of the POST data.
* comparison_name (optional) - Name of the comparison. This argument is passed in as part of the POST data

**Example:**
`curl --header 'x-api-key: cf160643934c3628fc736f7f6f124f35' --request POST https://app.trakr.tech/api/v1/project/41/compare_custom --data '{"url1": "https://build154.example.com", "url2": "https://build155.example.com"}'`

**Example result**
`{"status":"success","result":{"message":"Task of comparing https:\/\/build154.example.com and https:\/\/build155.example.com has started","url":"https:\/\/app.trakr.tech\/comparisons\/c-mar-3-2018-golf-vs-c-mar-3-2018-victor","id":"127"}}`

The result set is a JSON with the following attributes
* id - the comparison id
* url - URL to view the comparison

***

### Create a new project
This call will create a new project on Trakr

**Endpoint:** /api/v1/project

**Request method:** POST

**Method arguments:**
Arguments for this method needs to be passed in a nested JSON, which will be denoted with sub-list below:

* production
  * url (required) - The base URL for the project (in its production/live environment), e.g. http://www.example.com (no trailing slash)
  * username - If the URL has basic authentication (.htpasswd), the associated username
  * password - If the URL has basic authentication (.htpasswd), the associated password
* uris (required) - a nested list of URIs (e.g. /contact), you must supply at least one URI
  * [uri1]
  * [uri2]
  * [uri3]
  * ...
* title - Title of the project (if not given, the URL of the production environment will be used)
* staging
  * url - The base URL for the staging environment
  * username - If the URL has basic authentication (.htpasswd), the associated username
  * password - If the URL has basic authentication (.htpasswd), the associated password
* development
  * url - The base URL for the staging environment
  * username - If the URL has basic authentication (.htpasswd), the associated username
  * password - If the URL has basic authentication (.htpasswd), the associated password
* schedule 
  * interval - interval to take a screenshot collection in the project in days, for example, "1" will take a screenshot collection every day, max value is 14.
  * comparison - if the system should create a comparison after taking the screenshot collection (0 or 1)
* notification
  * emails - a nested list of email addresses to receive notifications when new screenshot/comparisons are complete in the project
    * [email 1]
    * [email 2]
    * [email 3]
    * ...

**Example:**
`curl --header 'x-api-key: cf160643934c3628fc736f7f6f124f35' --request POST https://app.trakr.tech/api/v1/project/ --data '{"production":{"url":"https:\/\/www.w3.org"},"staging":{"url":"https:\/\/staging.w3.org","username":"test","password":"123456"},"uris":["\/","\/standards","\/participate\/"],"title":"W3C website","schedule":{"interval":1,"comparison":1},"notification":{"emails":["john@email.com","jane@email.com"]}}'`