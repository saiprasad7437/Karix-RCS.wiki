# About Karix
Karix is a global mobile engagement provider with more than 18 years of mobile CRM experience. Our SaaS, cloud-based technology enables brands to intelligently personalize mobile communications for the omnichannel consumer, across marketing and customer care interactions. Our best-in-class platform powers billions of mobile messages monthly across channels including SMS, voice, push, social, and social messaging apps (OTT) through a single campaign management tool and a robust set of open APIs. We serve 800+ enterprises and are a trusted connection for over 550 carriers across the globe.

# Overview
The purpose of this document is to guide the user about all specifications for gaining access to the RCS Campaign product.
# Pre-Requisites 
**User should:**
* have login credential from Karix 
* have the Google Messages app, and it must be set as the default messaging in your handset.
  
# What is RCS?
Rich Communication Services (RCS) is a communication protocol aimed at replacing SMS messages with a text-message system that is richer and can transmit in-call multimedia. Karix Mobile has partnered with Google and Reliance Jio Info COMM and is RCS ready. With RCS, enterprises can now provide a rich app experience on a messaging interface without customers needing to download your app.
# Login page
From your browser open [https://www.unicel.in/lounge/sign_in.php](https://ind01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.unicel.in%2Flounge%2Fsign_in.php&data=05%7C01%7CSai.Boreddy%40tanla.com%7C43e8cfaa4d2a4cdab8b508da276c0fec%7Cab758891bfde44ba8f4d49ed229d9156%7C0%7C0%7C637865642375046666%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=D2Ik0Fdw30kK%2FJWEA9gnTVXA2147zTa9eEyi69p2leg%3D&reserved=0), to access all Karix products. 

**Lounge Credentials:**
Enter your username and password to sign in provided by Karix.

**SSO Authentication:**
SSO is Single Sign-On, we support SSO through Active Directory (AD). This will help you log in via your domain email IDs instead of logging in with Karix credentials.

>:memo:**Note:** Your email id must be validated with AD to access our portal

![starting ](https://github.com/saiprasad7437/Karix-RCS/blob/main/Picture1.png)

# The lounge page
After successful login, it takes you to the LOUNGE - a one-stop-shop where you can have access to all your Karix subscribed products at one place and make a request for additional subscriptions on the same page as well. 
On the lounge page, you see two types of applications
* Your applications – the applications which have subscribed.

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/1%20lounge%20page%201.png)
![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/1%20lounge%20page%202.png)
---
* Other applications – the applications to which you are not subscribed.
  * Customers can show interest in a product by clicking the Get it Now button. One of our salespeople will contact the customer and understand about business needs.
![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/1%20lounge%20page%203.png)

# Launch RCS GUI
To Launch the **RCS GUI** product, click on the **Launch Now** button under the RCS GUI section as shown below.

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/1%20lounge%20page%202%20mark.png)

You will be directed to the screen as shown below. On that screen, you will see actions based on the permissions/privileges assigned to the respective account:


![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-1/2%20home%20page%20mark%202.png)

RCS campaign can allow you to send the below campaigns:
* [Text Message](#Text-Message)
* [Media Message](#Media-Message)
* Rich Card
* Rich Card Carousal
# Text Message
Text is the most basic form of communication. Text messages are ideal for conveying information that does not require visuals. you can send a simple message with some action replies. 

1. Click on **Browse** to upload a data file that has mobile numbers.
   * Check in the **Remove Duplicate Numbers** check box to exclude the duplicated contacts from the data file.
   * Enable [**Exclusion list**](https://github.com/saiprasad7437/Karix-RCS/wiki/additonal#exclusion-list) to remove the specific groups from the Data file.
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

# Media Message
A media Message is advanced to a text message. You can send either image or video message with some action replies. 
1. Click on **Browse** to upload a data file that has mobile numbers.
   * Check in the **Remove Duplicate Numbers** check box to exclude the duplicated contacts from the data file.
   * Enable the **Exclusion list** to remove the specific groups from the Data file.
1. Enter the **Campaign Name**.
1. Select type of the message you want to send.
1. Select the **Media type**.
1. Enter or paste the **URL** of the media (image or video)
   * Click on the **PREVIEW** to show the preview of the media
1. Choose Action Replies from the dropdown, and click on Add 
1. Enable send SMS to fallback contacts if you want to send a fallback SMS for users who do not have an RCS-supported. 
1. Choose the **Agent Sender ID** from the drop-down.
1. Click on Save campaign or schedule campaign or send now or cancel.
    * To save the campaign, click on **Save Campaign**.
    * To schedule the campaign: Click **schedule campaign**.
    * To send the campaign: Click on **Send now**.
    * To Cancel the campaign: click on **Cancel**.
>:memo: **Note:** SMS Sender ID and Send Option (Fallback SMS) are available when the user enables Send SMS to fallback contacts option.

![](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-2/4%20media%20message%20ed.png)
![media](https://github.com/saiprasad7437/Karix-RCS/blob/main/images/D-2/4%20media%20message%201%20ed.png)


