Trakr can be configured to provide SLACK notification (http://www.slack.com). This is useful if you use SLACK as one of the primary channels for internal communication as well as receiving release/deployment notifications. 

In order for SLACK to receive notifications from Trakr, you must first set up a webhook on SLACK. 

You can create a new webhook by accessing https://my.slack.com/services/new/incoming-webhook

(In order to setup webhook on SLACK, you must have administrative access on the particular SLACK account, otherwise, you might receive a permission denied screen)

![Example SLACK configuration](https://raw.githubusercontent.com/makehero/Trakr/master/assets/slack_config.png)

Once you have set up this incoming webhook, copy the "Webhook URL" and paste it into the "Slack webhook URL" under the project settings >> Notifications in Trakr

![SLACK notification](https://raw.githubusercontent.com/makehero/Trakr/master/assets/slack_notification.png)

To test whether the SLACK notification is working properly, make sure you have checked "Receive notifications for the completed screenshots"
