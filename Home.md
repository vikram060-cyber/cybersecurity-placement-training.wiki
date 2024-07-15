Welcome to the cybersecurity-placement-training !
Wireshark HTTP Packet Capturing:


    Open the Wireshark using Terminal or Application:

![Screenshot at 2024-07-15 05-21-07](https://github.com/user-attachments/assets/0b5f4ebc-491e-4269-81bc-8fb422bdb235)

wireshark

For GUI version please follow the steps:

    Open Application the left top corner

    Pentesting > Sniffing & Spoofing > Wireshark.

    Open the vulnerable website for example : testfire.net

![Screenshot at 2024-07-15 05-27-41](https://github.com/user-attachments/assets/b6f1a412-c0ae-438c-a924-97efefa80f2b)

    Now start capture the packets using wireshark by clicking on the interface:


![Screenshot at 2024-07-15 12-57-05](https://github.com/user-attachments/assets/42b0f86f-07ba-4784-8e40-8dbb883b6675)

![Screenshot at 2024-07-15 05-20-53](https://github.com/user-attachments/assets/06823d48-6f08-4998-8943-3a051493d2a1)


    Now enter the id and password in the login page:
![Screenshot at 2024-07-15 05-27-41](https://github.com/user-attachments/assets/2c4f020e-5a3c-41bb-8844-fb004d07b345)

website

    After entering the password and look at the captured packets by wireshark:
        Now enter the code on the search bar to get the "POST" packets

            http.request.method=="POST"

captured 1

    Look at the http protocol line and select it:
        By the right bottom corner we might see a big box with many details in it
        Scroll down and get the uid & passwd names.
![Screenshot at 2024-07-15 05-27-09](https://github.com/user-attachments/assets/edc05db9-1983-4eb1-ba55-84b6f4b70acd)

THANKYOU FOR VISITING OUR GITHUB PAGE