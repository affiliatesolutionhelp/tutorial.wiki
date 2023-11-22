# How to detect duplicate message using content based check?
This guide provides step-by-step instructions on how to detect duplicate messages using content-based checks. It includes details on how to set up the necessary settings and provides examples of possible duplicate input messages. The guide also mentions that the feature is in beta version and offers a solution if it is not working. Viewing this guide would be helpful for anyone looking to implement a duplicate message detection system.

1\. Login into Affiliate Solution Website

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/eeda2989-ab71-4408-93ff-e53a6cf31e2f/screenshot.jpeg?tl_px=0,0&br_px=859,481&force_format=png&width=860&wat_scale=76&wat=1&wat_opacity=0.7&wat_gravity=northwest&wat_url=https://colony-recorder.s3.us-west-1.amazonaws.com/images/watermarks/FB923C_standard.png&wat_pad=113,212)


2\. Click On settings menu

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/bf1d7fee-e989-472b-a408-d2f07a1252ee/screenshot.jpeg?tl_px=0,557&br_px=859,1038&force_format=png&width=860&wat_scale=76&wat=1&wat_opacity=0.7&wat_gravity=northwest&wat_url=https://colony-recorder.s3.us-west-1.amazonaws.com/images/watermarks/FB923C_standard.png&wat_pad=126,212)


3\. Click "Post Settings" Menu

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/e569b05e-e98e-490c-8bd8-b7cafb8f704c/screenshot.jpeg?tl_px=0,599&br_px=859,1080&force_format=png&width=860&wat_scale=76&wat=1&wat_opacity=0.7&wat_gravity=northwest&wat_url=https://colony-recorder.s3.us-west-1.amazonaws.com/images/watermarks/FB923C_standard.png&wat_pad=114,260)


4\. Add number "**Duplicate deal time interval (Message content based check) in minutes (enter value in numbers only) e.g. 15 [[\*"]]** in text box

For example: 50

It mean system will examine the most recent deals posted within the last 50 minutes.

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/a40f4a07-cc81-491e-a11c-f7796ff68398/screenshot.jpeg?tl_px=1080,204&br_px=1940,685&force_format=png&width=860&wat_scale=76&wat=1&wat_opacity=0.7&wat_gravity=northwest&wat_url=https://colony-recorder.s3.us-west-1.amazonaws.com/images/watermarks/FB923C_standard.png&wat_pad=402,212)


5\. Click "Save" button

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/131b68a5-cb80-4fc2-b2cc-bdef322b0d77/screenshot.jpeg?tl_px=0,599&br_px=859,1080&force_format=png&width=860&wat_scale=76&wat=1&wat_opacity=0.7&wat_gravity=northwest&wat_url=https://colony-recorder.s3.us-west-1.amazonaws.com/images/watermarks/FB923C_standard.png&wat_pad=267,296)


6\. Restart your private bot (If you are using)

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/703e02ec-dc7e-405a-856a-ec541adefce6/screenshot.jpeg?tl_px=0,332&br_px=859,813&force_format=png&width=860&wat_scale=76&wat=1&wat_opacity=0.7&wat_gravity=northwest&wat_url=https://colony-recorder.s3.us-west-1.amazonaws.com/images/watermarks/FB923C_standard.png&wat_pad=390,212)


7\. Go to your Telegram Application\
Send restart command to restart Express Bot (If you are using)

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/3532d712-b817-4ef2-8e73-7d37d919aff9/user_cropped_screenshot.jpeg?tl_px=0,0&br_px=559,172&force_format=png&width=860&wat_scale=76&wat=1&wat_opacity=0.7&wat_gravity=northwest&wat_url=https://colony-recorder.s3.us-west-1.amazonaws.com/images/watermarks/FB923C_standard.png&wat_pad=561,190)


8\. To confirm the effectiveness of the duplicate deal check, let's input a message that has already been posted. Possible duplicate input messages could include:

1. Myntra: Men's Winterwear Starts @349.
2. Men's Winterwear Starts Rs. 349.
3. Myntra - Men's Winterwear Starting from @349.
4. Myntra: Men's Winterwear Starts ₹ 349.

 

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/ac61a258-d42d-43d1-ac9f-8e8ddb3a6aad/user_cropped_screenshot.jpeg?tl_px=0,0&br_px=552,469&force_format=png&width=860)


9\. Let's check another message\
\
Men's Winterwear Starts Rs. 349.

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/1f83bde3-cbdb-4587-a24b-69ec069b6229/user_cropped_screenshot.jpeg?tl_px=0,0&br_px=620,296&force_format=png&width=688)


10\. Let's check another message\
\
Myntra - Men's Winterwear Starting from @349.

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/0d08e81a-ccdf-4820-a2d3-b391d4a9904c/user_cropped_screenshot.jpeg?tl_px=0,0&br_px=837,321&force_format=png&width=860)


11\. Let's check another message\
\
Myntra : Men's Winterwear Starts ₹ 349

![](https://ajeuwbhvhr.cloudimg.io/colony-recorder.s3.amazonaws.com/files/2023-11-22/eae35ffe-3027-41d6-837e-2d674be3e957/user_cropped_screenshot.jpeg?tl_px=0,0&br_px=716,303&force_format=png&width=764)


**Alert: This feature is in beta version, if it is not working for you, please copy paste your messages in our help bot**