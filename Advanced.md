# Exclusion list
An exclusion list is used to specify which contacts are not to consider when sending your RCS campaign. This option ensures that you send a clean, targeted, and relevant Sensible campaign.
1. Enable the **Exclusion list** option, you will see the below screen.

   ![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/Picture2.png)

1. Click on the **Select Group** and select the groups from the pop-up you want to exclude. 

   ![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/Picture3.png)

# Action Replies
Action replies guide users through conversations by leveraging the native functionality of their devices. Your agent can suggest that users 
* [Quick Replies](#Quick-Replies)
* [Dial a Number](#Dial-Number)
* [Open a URL](#Open-URL)
* [Create a calendar event](#Calendar)

>:memo:**Note:** You can send up to eight Action Replies in a single message

## Quick Replies

Quick Replies allow you to get message recipient input by sending buttons in a message. When a quick reply is tapped, the value of the button is sent in the conversation, and the Messenger Platform sends a message event to your webhook.
1. Choose the **Quick Replies** from the dropdown.
1. Click on **ADD**.

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/4%20quick%20replies%20markkk.png)

You will see below screen

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/4%20quick%20replies.png)

Click the edit icon, Then a pop-up window will appear, where you can fill in the details of the Quick Reply.

1. Enter the **Text**.
1. Enter **Post Back Data**.
1. Click on **Save**.

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/4%20quick%20replies%20pop%20up%20mark.png)

## Dial Number
The Dial action guides the user to dial a phone number that your agent specifies.
1. Choose the Dial Number from dropdown
1. Click on ADD

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/5%20dial%20number%20mark.png)

You will see below screen

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/5%20dial%20number%201.png)

Click the edit icon, and a pop-up window will appear, where you can fill in the details of the Dial Number.
1. Enter the **Post Back Data**
1. Enter the **Fallback URL**
1. Enter the **Text**
1. Enter the **Phone Number**
1. Click on **Save**

>:memo:**Note:** Phone numbers need to include a leading +, the country code but should not include separators. For example, +91XXXXXXXXX

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/5%20dial%20number%20pop%20up%20mark.png)

## Open URL
The Open URL action opens the user's web browser to the specified URL. 
1. Choose the Open URL from the dropdown
1. Click on ADD

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/7%20URL%20mark%20up.png)

You will see below screen

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/7%20URL%201.png)

Click the edit icon, and a pop-up window will appear, where you can fill in the details of the Open URL.
1. Enter the **Post Back Data**
1. Enter the **Text**
1. Enter the **URL**
1. Click on the **Save**

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/7%20URL%20popup%20mark.png)

## Calendar
The Calendar event action opens the user's calendar app and begins to create a new event with the specified information.
1. Choose the **Calendar** from the dropdown
1. Click on **ADD**

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/6%20caleder%20mark%20up.png)

You will see below screen

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/6%20caleder%201.png)

Click the edit icon, and a pop-up window will appear, where you can fill in the details of the Calendar.
1. Enter the **Post Back Data**
1. Enter the **Fallback URL**
1. Enter the **Text**
1. Enter the **Title**
1. Choose the **Calendar Data Range**
1. Enter the **Description**
1. Click on **Save**

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/6%20caleder%20popup%20mark.png)

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/6%20caleder%20popup%201%20mark.png)

# Fall back SMS settings
Fallback SMS allows brands to send standard messages to users who do not have an RCS-supported phone or messaging app.

1. If the brands want to send Fall back SMS, first they have to enable send SMS to fallback contacts option
1. Click on the browse and select the DLT registered template

    ![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/8%20fallback%20popup.png)
1. Choose the SMS Sender ID from the dropdown
1. Select Send Now from Send Option dropdown to send SMS immediately or the brand can schedule the campaign with the Schedule later option
    * To schedule the campaign, Select the Schedule later from Send Option drop down and Select the Schedule Date & time as shown below

      ![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/8%20fallback%201.png)

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/8%20fallback%20mark.png)


