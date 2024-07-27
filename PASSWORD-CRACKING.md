#Password cracking using john tool:

First create a Zip file and set a password :

![Screenshot 2024-07-27 124146](https://github.com/user-attachments/assets/9dc5ad05-c89d-4fcf-a284-b4d45e92df61)

Drag and drop into Linux in Desktop:

![Screenshot 2024-07-27 123921](https://github.com/user-attachments/assets/2018ea31-fcd7-483e-b2e4-e6232b521d3d)

Using the command "Zip2john filename.zip>zip _hash.txt" to covert zip file into Hash file: 

![Screenshot 2024-07-27 123907](https://github.com/user-attachments/assets/7bb6f5d0-1f7f-4df2-baa2-2a43f1bdd422)


To crack the password using john command "john -show zip_hash.txt" Another command john --format=zip zip_hash.txt:

![Screenshot 2024-07-27 123511](https://github.com/user-attachments/assets/1747727d-fed3-40a8-91da-b82c543f0f75)

