## Background
Recent Synology NAS devices include a service called [Synology Chat](https://www.synology.com/en-us/knowledgebase/DSM/help/Chat/chat_desc). This service is meant as a private chat portal similar to Slack. It uses a [webhook system](https://www.synology.com/en-us/knowledgebase/DSM/help/Chat/chat_integration) similar to Slack and the Emby.Notification.Slack plugin can work with Synology Chat out of the box.

## Emby Plugin Settings
* *Slack Incoming Webhook URI* - use the Synology webhook value
* *Message Channel* - **ignored** The Synology webhook controls the destination channel
* *Emoji* - **ignored** Uses the author icon defined in the Synology webhook.
* *Slack Username* - **ignored** Uses the author name defined in the Synology webhook

**Additional Information:**
https://originwww.synology.com/en-us/knowledgebase/DSM/tutorial/Collaboration/How_to_configure_webhooks_and_slash_commands_in_Chat_Integration

