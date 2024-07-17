# PAYLOAD INJECTION USING BURPSUITE :

    First of all open the Burpsuite using Terminal or Applications:

![Screenshot at 2024-07-17 00-26-50](https://github.com/user-attachments/assets/3b49fd0c-3199-474c-8d22-66b4b07f4516)


For GUI version please follow the steps:

    Open the Application from the top left corner.

    Pentesting > Web application analysis > Web application proxies > Burpsuite CE.

    Open the vulnerable website, for example: testfire.net

![Screenshot at 2024-07-15 05-14-16](https://github.com/user-attachments/assets/60ee355d-1d5d-4c84-85a3-6f7ca0527eff)


    Open the browser and search xss payload github && open first website:

![Screenshot at 2024-07-15 05-14-03](https://github.com/user-attachments/assets/8df72c5e-e645-4f78-ae4e-14fc5c8d62e3)


Download the tool using git clone command using CLI.

    Enter the credentials and load the page (check whether the intercept is on )
    Burpsuite will intercept the process and capture the details:


![Screenshot at 2024-07-15 05-13-08](https://github.com/user-attachments/assets/b4dd0c6c-bcbf-444b-aa0a-4029e9a2f682)

    Send the request to intruder
![Screenshot at 2024-07-17 00-42-47](https://github.com/user-attachments/assets/8adee6a2-3e1e-4b19-b079-a88bd658859d)




click on the payload option at the top:

![Screenshot at 2024-07-17 00-48-19](https://github.com/user-attachments/assets/950b0261-88b9-4c8d-9a1c-05eed3512f41)


In the payload settings using load option and select payload from the files:

![Screenshot at 2024-07-15 05-12-48](https://github.com/user-attachments/assets/13d25cd7-4835-45b0-aad7-91b216c67b63)


And upload the payload:

Uploading payloadupload.png…

After uploading click the start attack on the top right corner:

![Screenshot at 2024-07-17 00-49-25](https://github.com/user-attachments/assets/aade09d4-e581-42c6-8b6c-a03ca00bfb55)


It started injecting the payload.

Thats it, we have learned inject a payload in a http website using Burpsuite.