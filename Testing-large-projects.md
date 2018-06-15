## Overview

While Trakr can be used to create large screenshot collections (hundreds of URLs), it is worth considering to only configure key pages/URL for your projects to limit your usage.

When you create a large screenshot collection, Trakr creates multiple concurrent connections to the website. The more URLs you have in a project, the more connections Trakr will make in order to complete the screenshot collection as fast as possible. In this case please:

1. Make sure the target website can handle the amount of traffic.
2. Run the screenshot collection in an off-business hour.

Otherwise running the screenshot collection can be seen as a DDOS or similar security breach. Below are a couple of things that can help mitigate this.

### Limit number of concurrent connections

You can toggle "**Use single process**" under advanced settings in the project in order to limit the concurrent connections. However, this will take significantly more time to complete the screenshot collection.

![Single process](https://raw.githubusercontent.com/makehero/Trakr/master/assets/single_process.png)

### Configure user agent string

Under advanced settings, you can also specify the bot string for Trakr. This can be used by the system administrators as well as data analyst to identify site traffic from Trakr.

![Bot string](https://raw.githubusercontent.com/makehero/Trakr/master/assets/bot_string.png)