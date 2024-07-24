BASIC COMMANDS OF TERMINAL
Head command in cli:

It is used to view what is inside the txt file in first 10 lines (default).

First of all create a file using cat >> filename.txt:

![Screenshot at 2024-07-16 09-59-31 (copy)](https://github.com/user-attachments/assets/4815781d-9484-4a35-a316-35a403f8bfd5)


    after creating a file with 50 lines.
    now start using head command:

![Screenshot at 2024-07-16 10-02-37](https://github.com/user-attachments/assets/9a1a5d2d-33ef-4b24-ab16-9370cdb72c86)


    it will basically list first 10 lines of the file (default).
    if we want to list 10 or more lines with head command we use head -20 filename.txt:

![Screenshot at 2024-07-17 13-20-04](https://github.com/user-attachments/assets/43801f74-14db-473a-8018-7aa83d158620)


    i need 20 lines so i had used -20 as a tag to mention 20 lines.

Tail command in CLI:

    As we have already created a file.
    Use tail command using that file:

![Screenshot at 2024-07-17 13-22-27](https://github.com/user-attachments/assets/aa0bfa8e-8ecf-4b5e-9252-eecbf11fcf3c)


    If we want to list 10 or more lines with tail command we use tail -20 filename.txt:

![Screenshot at 2024-07-17 13-23-27](https://github.com/user-attachments/assets/fda7024b-11bb-4365-a88e-d534c09e5115)

Ps command :

    ps command is used to list the running process.

![Screenshot at 2024-07-16 09-54-47 (copy)](https://github.com/user-attachments/assets/f275ea03-7dcd-48ce-b83a-32f5e30dcc2e)


* ps aux:

![Screenshot at 2024-07-16 09-55-03 (copy)](https://github.com/user-attachments/assets/a4658ea5-cc9d-4af2-9759-99440aa1fea3)


    user - The user who involved the process
    PID - The process id
    %CPU - The percent of CPU this process is using.
    %MEM - The percent of memory this processing.
    command - The name of the command that start the process.

Find command:

*find /etc -type f -name apache2:

![Screenshot at 2024-07-16 09-56-41 (copy)](https://github.com/user-attachments/assets/31959404-0682-4c33-beb8-259abc36f401)

whereis command:

    whereis filename - used to find the path of the file.

![Screenshot at 2024-07-16 09-55-45 (copy)](https://github.com/user-attachments/assets/06d5c66c-4e74-4f31-8a5f-b5dd9bbfd09e)


file permissions commands:

*chmod u+rwx,g+rwx,o+rwx filename.txt

![Screenshot at 2024-07-17 13-30-43](https://github.com/user-attachments/assets/a2296e6e-4737-4d80-a892-5af3960eaa21)


    chmod - The chmod command allows you to change the permissions on a file.

    u - The file owner.

    g - The users who are members of the group.

    o - All other users.

    r - The directory’s contents can be shown.

    w - The directory’s contents can be altered.
    x - executable file.
#NMAP TOOLS: 
                          
                        Nmap (“Network Mapper”) is an open source tool for network exploration and security auditing. It was designed to rapidly scan large networks, although it works fine against single hosts. 
 
AGGRESSIVE SCANNING: 
 
The -A option in nmap (Network Mapper) is used to enable a set of advanced and aggressive scanning options to get more detailed information about the target. Specifically, nmap -A 

![Screenshot at 2024-07-19 00-50-18](https://github.com/user-attachments/assets/cddc1bb1-e398-4a5f-92f0-f523eb3826f5)

OS DETECTION: 
 
The -O option in nmap is used to enable OS detection, which attempts to determine the operating system running on the target device

   
![Screenshot at 2024-07-19 00-51-23](https://github.com/user-attachments/assets/1e4e38cf-e93b-46da-b8e4-42198609ace0)

