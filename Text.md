# Text Message
Text is the most basic form of communication. Text messages are ideal for conveying information that does not require visuals. you can send a simple message with some action replies. 

1. Click on **Browse** to upload a data file that has mobile numbers.
   * Check in the **Remove Duplicate Numbers** check box to exclude the duplicated contacts from the data file.
   * Enable [**Exclusion list**](https://github.com/saiprasad7437/Karix-RCS/wiki/Advansed#exclusion-list) to remove the specific groups from the Data file.
1. Enter the **Campaign Name**.
1. Choose the type of message you want to send.
1. Enter the **Message Conten**t in the text box.
1. Choose Action Replies from the dropdown, and click on Add 
1. Enable send SMS to fallback contacts if you want to send a fallback SMS for users who do not have an RCS-supported. 
1. Choose the **Agent Sender ID** from the drop-down.
1. Click on Save campaign or schedule campaign or send now or cancel.
   * To save the campaign, click on **Save Campaign**.
   * To schedule the campaign: Click **schedule campaign**.
   * To send the campaign: Click on **Send now**.
   * To Cancel the campaign: click on **Cancel**.
>:memo: **Note**: SMS Sender ID and Send Option (Fallback SMS) are available when the user enables Send SMS to fallback contacts option.

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-2/2%20text%20mesage%20edi.png)
![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-2/2%20text%20mesage%202%20ed.png)

## Exclusion list
An exclusion list is used to specify which contacts are not to consider when sending your RCS campaign. This option ensures that you send a clean, targeted, and relevant Sensible campaign.
1. Enable the **Exclusion list** option, you will see the below screen.

   ![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/Picture2.png)

1. Click on the **Select Group** and select the groups from the pop-up you want to exclude. 

   ![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/Picture3.png)

## Action Replies
Action replies guide users through conversations by leveraging the native functionality of their devices. Your agent can suggest that users 
* [Quick Replies](#Quick-Replies)
* Dial a Number
* Open a URL
* Create a calendar event

_**Note:**_ _user can send up to eight Action Replies in a single message._

## Quick Replies

Quick Replies allow you to get message recipient input by sending buttons in a message. When a quick reply is tapped, the value of the button is sent in the conversation, and the Messenger Platform sends a message event to your webhook.
1. Choose the Quick Replies from the dropdown.
![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/4%20quick%20replies%20mark.png)
1. Click on ADD.

  ![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/4%20quick%20replies%20pop%20up%20mark.png)

You will see below screen

Click the edit icon, and a pop-up window will appear, where you can fill in the details of the Quick Reply.

1. Enter the Text.
1. Enter Post Back Data.
1. Click on Save.